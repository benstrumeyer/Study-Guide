# Frontend Build Tooling: The Mini-Course

Every modern frontend app you ship goes through a machine that turns your source files into what the browser actually loads. This lesson is that machine, fully disassembled: how bundlers build a graph of your code, what changes between "dev" and "production," how bytes get cut before they reach the user, how CSS and legacy-browser support are handled, how different bundlers compare, how rendering itself can happen at different times and places, how the pipeline becomes programmable and shareable across teams, and how the newest architectures (islands, resumability) rethink hydration itself.

By the end of Level 10 you'll be able to: explain what a bundler actually does step by step; reason correctly about why "it worked in dev but broke in prod"; make deliberate tradeoffs about code-splitting, tree-shaking, CSS strategy, browser support, and rendering mode; compare bundlers on real engineering axes instead of hype; write a Rollup/Vite plugin and reason about module federation; design an org-wide shared build platform with caching and budgets; and choose between full hydration, streaming, and islands/resumability for a given product.

**How to use this lesson:** Read it top to bottom once, then use it as the fixed reference for our voice conversation — ask me to go deeper on any level, quiz you, or work through a scenario. Nothing outside this file is required.

## The 10-Level Map

| Level | Topic | Capability |
|---|---|---|
| 1 | Module graph explorer | Explain how a bundler discovers, resolves, transforms, chunks, and emits code from entry points |
| 2 | Dev server vs prod build | Explain why `vite dev` and `vite build` behave completely differently, and predict dev/prod divergence bugs |
| 3 | Code splitting & tree-shaking | Deliberately shrink what ships: split by route, eliminate dead code, diagnose why tree-shaking fails |
| 4 | CSS pipeline | Choose between Tailwind, CSS Modules, and CSS-in-JS with real build-time/runtime cost tradeoffs |
| 5 | Source maps & polyfills | Ship debuggable prod errors safely and support old browsers without shipping unneeded adapters |
| 6 | Bundler comparison | Pick the right bundler (Vite/webpack/esbuild/Rollup/Turbopack/Rspack) for a given project's constraints |
| 7 | Rendering-mode explorer | Choose CSR/SSG/SSR/Streaming SSR based on TTFB/LCP tradeoffs for a given page |
| 8 | Custom plugins & module federation | Write bundler plugins and design micro-frontend architectures that share code at runtime |
| 9 | Shared config presets | Design an org-wide build platform: shared presets, remote caching, and CI budget gates |
| 10 | Islands & partial hydration | Architect pages that ship near-zero JS by default and hydrate only what's interactive |

---

## Level 1 — Module graph explorer

**Capability:** Explain how a bundler discovers, resolves, transforms, chunks, and emits code from entry points.

**Concepts in this level's cluster:** entry points, resolution, transform, chunking, emit, the module graph as a directed acyclic graph.

### Teaching

A bundler is a graph algorithm wearing a compiler's clothes. Start from one or more **entry points** — in Vite, these are listed under `build.rollupOptions.input` in `vite.config.ts` (e.g. `home: 'pages/home.html'`). Vite hands these to **Rollup**, its production bundler, which walks outward.

**Resolution** means: for every file, parse its `import`/`require` statements and turn each specifier into a real path on disk. `import './utils/format'` resolves to an absolute file path; a bare specifier like `'axios'` resolves inside `node_modules/`. This walk is recursive — resolve a file, discover its imports, resolve those, repeat until no new files appear. The result is a **module graph**: a directed acyclic graph where nodes are files and edges are import statements. It's acyclic in the sense the bundler treats it as such for chunking purposes — each file is visited once even if reached from multiple importers (no duplicate processing).

**Transform** is the conversion step applied per-module: TypeScript → JavaScript, JSX → `React.createElement(...)` calls, modern syntax → whatever the target browsers understand. Vite uses `esbuild` for this because it's written in Go and is dramatically faster than JS-based transformers like Babel; Rollup then does the graph-aware bundling on the transformed output.

**Chunking** is the decision of how many output files to produce. Naively, everything could go into one file, but that means a visitor to `/about` downloads code that only `/home` needs. Rollup's chunk-splitting groups entry-specific code into per-entry chunks and pulls modules that are genuinely shared across multiple entries into a common "shared" chunk. Vendor code from `node_modules` is typically split out further since it changes far less often than your own code — separating it maximizes long-term cache hits.

**Emit** is the final write: each chunk gets minified (whitespace and identifiers compressed) and **content-hashed** — the filename (`home-3f2a8b.js`) changes only when the file's content changes. This is what makes aggressive, effectively-infinite browser caching safe: the browser can cache a hashed file forever because a content change always produces a new filename, forcing a fresh fetch only when needed. Vite also rewrites the HTML entry files so `<script src>` points at the correct hashed output names.

Walking through a concrete 3-page app makes the graph tangible: three entry points (home, about, contact), shared utilities (`format.js` used by home+about, `api.js` used by home+contact and itself importing `axios`, `validate.js` used only by contact), and one vendor module (`axios`). The bundler resolves each entry, discovers shared nodes only once, and ends with 7 nodes / 6 edges. Because `format.js`, `api.js`, and `validate.js` are each reachable from more than one entry (directly or transitively), they land in a shared chunk; `axios` becomes its own vendor chunk; each page gets an entry chunk with only its unique code. Five files total reach `dist/`.

Key tools to know for this level: **Vite** (`defineConfig`, `build.rollupOptions.input`), **Rollup** (the underlying bundler doing resolution/chunking/emit), **esbuild** (the fast Go-based transformer), `rollup-plugin-visualizer`/`vite-bundle-visualizer` (a sunburst/treemap of the actual bundle — open `dist/stats.html` whenever a bundle feels unexpectedly large), Chrome DevTools Network panel (verify chunking and caching — look for `304 Not Modified`), Sources panel (browse original source via source maps), and `vite preview` (serve `dist/` locally to test the production build).

**Prove it:** Given a small multi-entry app's import graph, hand-trace the resolution order, identify which modules land in shared vs vendor vs per-entry chunks, and predict the final file list emitted to `dist/`.

---

## Level 2 — Dev server vs prod build

**Capability:** Explain why `vite dev` and `vite build` behave completely differently, and predict dev/prod divergence bugs.

**Concepts in this level's cluster:** native ESM serving, dependency pre-bundling, HMR, tree-shaking/code-splitting/minification/hashing at build time, `import.meta.env` and dead-code elimination, source map defaults per mode.

### Teaching

`vite dev` and `vite build` are not the same tool running in two speeds — they do fundamentally different things to your code, and knowing why prevents a whole class of "works in dev, breaks in prod" bugs.

**`vite dev`** does not bundle your code at all. It serves your source over an HTTP server and relies on the fact that modern browsers (since 2018) support **native ES modules** — every `import` statement becomes a live HTTP request, and the browser itself resolves the module graph by requesting files as needed. Per request, Vite only does two lightweight things: transforms TS/JSX to plain JS on the fly via esbuild, and injects **HMR (Hot Module Replacement)** code so a changed module refreshes in the browser without a full page reload. Nothing is concatenated, minified, or hashed, so startup is near-instant — work is deferred until a file is actually requested. The one exception: Vite *does* pre-bundle third-party `node_modules` dependencies into single ESM files via esbuild, once, on first start, because many npm packages still ship CommonJS and serving 300 separate files for something like React would be slow.

**`vite build`** hands control to Rollup, which reads your entry point, follows every import, and builds the complete module graph (same mechanism as Level 1), then: **tree-shakes** (removes exports nothing imports), **code-splits** (chunks for vendor vs app code, or per-route lazy chunks), **minifies** (esbuild by default, or Terser), and **hashes** each output filename for cache-busting. The output lands in `dist/` — that's what you actually deploy.

**Env modes** matter here too: Vite injects variables accessible via `import.meta.env`. `MODE`/`DEV`/`PROD` differ between dev and build, and `VITE_`-prefixed vars are read from `.env.development` vs `.env.production`. The critical mechanism: in a production build, Rollup sees `import.meta.env.DEV === false` as a **compile-time constant**, so any code behind `if (import.meta.env.DEV)` becomes unreachable dead code and gets eliminated entirely. This is exactly how debug panels, verbose logging, and dev-only mock APIs disappear from production — and it's also the single most common source of "it worked locally" surprises, because a feature that depends on dev-only code silently vanishes in prod rather than erroring.

Six concrete phases where dev and build diverge: (1) server start — dev is instant, build takes seconds because Rollup walks the full graph; (2) module delivery — dev makes one HTTP request per file (visible as dozens of Network-panel entries), build merges into a handful of chunks; (3) asset hashing — dev uses plain names with `Cache-Control: no-store` so it always fetches fresh, build appends content hashes so a CDN can set `Cache-Control: max-age=31536000` safely; (4) env vars — flipping `DEV` to `false` in build triggers dead-code elimination of dev-only branches; (5) minification — dev preserves names/whitespace for debuggability, build compresses to single-letter identifiers; (6) source maps — dev always includes inline maps, build defaults to `sourcemap: false` (set `"hidden"` for Sentry-compatible maps that aren't publicly exposed).

Tools: **Vite** (`vite dev`, `vite build`, `vite preview` to serve `dist/` locally before deploying), **Rollup** (the prod-mode bundler; reach for it directly for library builds with no HTML entry), **esbuild** (fast dev transforms and prod minification), `import.meta.env` (Vite's env injection API), Chrome DevTools Network/Sources panels (compare request waterfalls and source visibility between modes), `rollup-plugin-visualizer`/`vite-bundle-visualizer` (treemap of the prod bundle), and `vite build --mode staging` (runs the full prod pipeline but reads `.env.staging` — minified/optimized output pointed at a non-prod backend).

**Prove it:** Take a snippet with an `if (import.meta.env.DEV)`-guarded block, and correctly predict whether it survives in a `vite build` output, plus name which of the six phases (server start, delivery, hashing, env vars, minification, source maps) would reveal that in DevTools.

---

## Level 3 — Code splitting & tree-shaking

**Capability:** Deliberately shrink what ships: split code by route/demand, eliminate dead code, and diagnose why tree-shaking silently fails.

**Concepts in this level's cluster:** static vs dynamic imports, `React.lazy`/`Suspense`, static analysis of ESM bindings, dead code elimination, the three tree-shaking killers (CJS, missing `sideEffects: false`, CJS-tainted re-exports), pure ESM barrels.

### Teaching

Two separate techniques shrink browser downloads, and it's worth keeping them conceptually distinct even though they're often discussed together.

**Code splitting** cuts the module graph at boundaries you choose. A **static `import`** at the top of a file always ends up bundled with its importer (or folded into a shared chunk). A **dynamic `import('./Dashboard')`** tells the bundler: emit this as its own separate file, fetched on demand rather than upfront. `React.lazy(() => import('./Dashboard'))` is the React-ergonomic wrapper — it pairs a dynamic import with a `Suspense` boundary so the UI can render a fallback while the chunk streams in. The payoff: your initial HTML+JS payload only contains what's needed for the first paint; each route's chunk is fetched only when the user actually navigates there. You can watch this happen literally in the Network tab — chunks arrive on demand, not at page load.

**Tree-shaking** is a different mechanism: static analysis of `import`/`export` bindings to build a reachability graph — which exports does any entry point actually use? — and delete anything unreachable (dead code). This only works because ESM import/export bindings are resolvable at **parse time**, not runtime.

Three things defeat tree-shaking, and this is the practically important part:
1. **CommonJS (`require`/`module.exports`)** — `require()` is a plain function call whose argument could theoretically be computed at runtime, so the bundler cannot statically prove what a given `require` loads. It has to assume "everything," and keeps the whole module.
2. **Missing `"sideEffects": false` in `package.json`** — without this flag, the bundler must conservatively assume every module might mutate globals, inject CSS, or otherwise do meaningful work purely by being imported (a "side effect"), so it can't safely drop an unused export.
3. **Indirect re-exports that pass through CJS at any point** — even if your own code is pure ESM, if a barrel `index.js` inside a dependency uses `require` internally, that whole barrel becomes opaque to the bundler.

Importantly, **pure ESM barrels are fine** — `export * from './date.js'` is still statically traceable by Rollup/Vite, so a well-authored ESM barrel doesn't defeat tree-shaking; it's specifically the CJS boundary that does.

The demo makes the size delta visceral across four scenarios: a direct ESM import of one function ships 0.4 KB; a pure-ESM barrel re-export ships the same 0.4 KB (barrels aren't inherently bad); a CJS barrel that only exposes the same one function via `require` balloons to 4.8 KB because the bundler can't trace it and keeps everything — this is the exact scenario you hit when importing "one thing" from a big library and the bundle barely shrinks; and a package missing `sideEffects: false` keeps everything even with pure ESM syntax, because the bundler can't prove there's nothing to lose by dropping it.

Tools: **Vite** (configure `build.rollupOptions.output.manualChunks` to override automatic chunk boundaries), **Rollup** (pioneered JS tree-shaking; prefer it directly for library authoring since it emits cleaner ESM), `React.lazy()`/`Suspense` (React's code-split component API), dynamic `import()` (the native JS on-demand loading mechanism, bundler-agnostic), `"sideEffects": false` in `package.json` (the flag library authors must set so consumers actually benefit from tree-shaking — omit it and every consumer pays for code they never call), Chrome DevTools Network panel (filter JS, check the Initiator column for the dynamic-import call site) and Coverage panel (red/unused bytes = code-splitting opportunities), `vite build --report`/`rollup-plugin-visualizer` (treemap to find unexpectedly large modules or accidental CJS inclusion), `bundlephobia.com` (check a package's size/tree-shakeability before installing it), and `source-map-explorer` (precise byte-level attribution of a bundle-size regression to a specific source file).

**Prove it:** Given four import scenarios (ESM direct, ESM barrel, CJS barrel, missing `sideEffects: false`), predict which ones tree-shake and which balloon, and name the specific mechanism defeating each failing case.

---

## Level 4 — CSS pipeline

**Capability:** Choose between Tailwind, CSS Modules, and CSS-in-JS with real, defensible build-time/runtime cost tradeoffs.

**Concepts in this level's cluster:** PostCSS/build-time atomic CSS (Tailwind), scoped class-name hashing (CSS Modules), runtime style serialization and injection (CSS-in-JS), the dynamic-styles tradeoff, why the benchmark numbers look the way they do.

### Teaching

Three approaches solve the same problem — get CSS to the browser — but do the work at different points in time, and that timing is the whole story.

**Tailwind** runs as a **PostCSS plugin at build time**. It scans your source for class strings (`rounded-full`, `text-xs`) and emits exactly those atomic rules into one CSS file — nothing unused ships. Bundle cost per component is near zero because classes like `text-xs` are written once and shared across every component using them. Runtime cost is zero: applying styles is just a string assignment (`className = "..."`), no JS object allocation. The real downside surfaces with dynamic styles — a color computed from a JS variable rather than a known class name is awkward; you fall back to inline styles or a CSS custom property.

**CSS Modules** is a **build-time transform** performed by Vite/webpack. Each `.module.css` file is processed so every class name becomes a unique hash (`_badge_1x2y3z`); your JS imports a map object and reads `styles.badge`. The CSS ships as an ordinary static file. Bundle cost is one rule-set per component (not shared across components the way Tailwind atoms are). Runtime cost is near zero — one property lookup per element, no serialization. The downside: each component owns its own scoped file, so sharing a utility across files requires a separate shared module rather than Tailwind's global atom reuse.

**CSS-in-JS** (emotion, styled-components) accepts style objects or template literals **at runtime**. The library serializes them to a hash, checks whether that hash is already present in the document's `<style>` tag, and injects a new rule only if not; the component's `className` becomes that hash. Bundle cost includes the library itself (~12–15 kB gzipped). Runtime cost is real: object allocation plus serialization on every render for every styled element — hash-based caching deduplicates identical styles, but the serialization step still runs each time. The upside is genuine: truly dynamic styles (any JS expression becomes valid CSS) are natural here, which is the strongest reason CSS-in-JS persists despite its cost. The downside compounds at scale — in a list of 2,000 items, every render cycles the serializer, and React Server Components make this worse since runtime CSS-in-JS doesn't work server-side without special streaming support.

Why the benchmark looks the way it does: rendering 2,000 badge nodes via raw DOM manipulation (matching what React's commit phase does under the hood), Tailwind wins because `span.className = "..."` is a single string assignment, while CSS-in-JS's style assignment walks every property key — its cost scales with the number of CSS properties, not the number of elements, but that still adds up across many renders. The empirical finding: Tailwind and CSS Modules are within noise of each other (both zero-runtime), while CSS-in-JS adds measurable overhead per render. The one place CSS-in-JS legitimately wins is dynamic styles — a `color: ${brand.primaryHex}` value that isn't a known class; Tailwind/Modules force you to inline-style or use a CSS custom property for that case, while CSS-in-JS handles it natively.

Tools: **Vite/webpack** (invoke PostCSS for Tailwind and the CSS Modules transform at build time), **PostCSS** (the transform pipeline Tailwind runs through — also where you'd add autoprefixer, nesting, custom media queries), **Tailwind CSS** (zero-runtime, build-time-deduplicated utility CSS), **CSS Modules** (scoped class names via build-time transform, no runtime library), **emotion/styled-components** (runtime CSS-in-JS for genuinely dynamic styles), Rollup Bundle Analyzer/`vite-bundle-visualizer` (confirm unused Tailwind classes were purged, measure CSS-in-JS library size), Chrome DevTools Performance panel ("Recalculate Style" tasks reveal heavy CSS-in-JS render loops), Elements → Styles pane (inspect CSS Modules' hashed class names to confirm scoping), and `performance.now()` (sub-millisecond timing primitive for render-cost benchmarks, preferred over `Date.now()`).

**Prove it:** Given a component that needs a runtime-computed color, decide which of the three approaches to use and justify the choice using the bundle-cost/runtime-cost tradeoff table above.

---

## Level 5 — Source maps & polyfills

**Capability:** Ship debuggable production errors without exposing source, and support old browsers without shipping unneeded polyfills.

**Concepts in this level's cluster:** source map modes (`false`/`inline`/`true`/`hidden`), the prod-safe `hidden` pattern, `core-js`, `@babel/preset-env` with `useBuiltIns: 'usage'`, browserslist as a bundle-size decision.

### Teaching

Two invisible safety nets in a prod build, both about giving the *right* code to the *right* audience.

**Source maps** are a JSON file (`.js.map`) that VLQ-encodes a mapping from every character offset in the minified output back to a file, line, and column in the original source. There are four modes controlled by Vite's `build.sourcemap` key, each with a real tradeoff:

| Mode | How it lands | Exposed to users? | Usable by error trackers? |
|---|---|---|---|
| `false` | Not generated | No | No |
| `"inline"` | Base64 tail of the JS bundle | Yes — anyone can decode | Yes |
| `true` | Separate `.map` file, linked via `//# sourceMappingURL` | Yes — publicly served | Yes |
| `"hidden"` | Separate `.map` file, no linking comment | No — not linked | Yes, if you upload it |

The prod-safe pattern is `"hidden"`: generate the map, upload it to your error tracker (Sentry, Datadog, Rollbar all support an upload step) in CI, and never deploy it to the public CDN. This gets you real stack traces in your error tracker without ever shipping readable source to the browser.

**Polyfills** are JS implementations of native features, shipped only to browsers that actually lack them. Three pieces work together: **`core-js`** is the polyfill implementation library (you never import it manually); **`@babel/preset-env`** reads your browserslist target and, with `useBuiltIns: 'usage'` set, automatically injects exactly the `core-js` imports each file needs based on which APIs it actually calls; **browserslist** (`.browserslistrc` or the `package.json` `browserslist` field) is the query defining your target matrix — `last 2 years` vs `> 0.5%, not dead` vs `defaults, ie 11` produce very different polyfill sets. The crucial detail is `useBuiltIns: 'usage'` (not `'entry'`): it scans your actual code and injects polyfills filtered to browsers that lack those specific APIs — a tighter browserslist target directly means fewer injected polyfills and a smaller bundle.

The demo's key insight, stated plainly: choosing `last 1 year` as your browserslist target drops every polyfill in the demo set to zero overhead (all five APIs are already native in that target range); choosing `defaults, ie 11` adds all five back at roughly 9 KB. Every team's browser-support policy is therefore a bundle-size decision, not merely a feature-support decision — supporting old browsers has a quantifiable byte cost that should be weighed deliberately, not assumed for free.

Tools: **`core-js`** (the polyfill library), **`@babel/preset-env`** (transforms modern syntax and injects targeted polyfills; wired into Vite projects via `@vitejs/plugin-legacy`), **`@vitejs/plugin-legacy`** (wires Babel + core-js together and generates a `<script type="module">`/`<script nomodule>` split for genuinely old browsers), **Browserslist** (the query language consumed by `@babel/preset-env`, Autoprefixer, and others), `npx browserslist` (enumerate exactly which real browser versions your current query matches), `vite build --sourcemap hidden` (the prod-safe flag), `sentry-cli sourcemaps upload ./dist` (the CI step shipping `.map` files to Sentry for server-side re-symbolication), Chrome DevTools Sources panel (drag a `.map` file in to verify it was generated correctly) and Network panel (check whether `//# sourceMappingURL` appears at the bundle's tail — present means the map is public, absent means it's hidden), `webpack-bundle-analyzer`/`rollup-plugin-visualizer` (confirm expected polyfill entries appeared/disappeared after a browserslist change), and `source-map-explorer` (attribute unexpected bundle size to specific source files).

**Prove it:** Given a target browserslist string and a list of modern APIs your code calls, predict which polyfills get injected and estimate the KB cost — then choose a source map mode and justify it against the "publicly exposed?" question.

---

## Level 6 — Bundler comparison

**Capability:** Pick the right bundler for a given project's real constraints, not hype.

**Concepts in this level's cluster:** dev-serving vs prod-building as separate jobs, native-ESM dev serving vs full bundling, module format differences across bundlers, and the decision axes (dev speed, prod optimization quality, config complexity, ecosystem size, HMR speed).

### Teaching

Six bundlers — Vite, webpack, esbuild, Rollup, Turbopack, Rspack — split cleanly along one axis: every bundler does two conceptually separate jobs, **dev serving** and **prod building**, and they've taken very different positions on each.

**Dev serving, the old way (webpack):** bundle all modules into one giant CJS file on disk, watch for changes, re-bundle, push to the browser. This scales poorly because every change re-touches the whole bundle. **Vite's insight:** the browser already understands ES modules natively, so in dev Vite skips bundling entirely and serves each module as its own file over HTTP; HMR only invalidates the changed module's boundary. Cold start drops from seconds to milliseconds, largely independent of project size. **esbuild and Turbopack** take a different tack — they still bundle, but in a language (Go / Rust) that is 10–100× faster than Node.js for CPU-bound work, so even a full bundle completes in tens of milliseconds.

**Prod building** doesn't care about dev-server speed — every byte reaching the user matters. Mature prod builds need: **tree-shaking** (dead code elimination, requires static ESM — CJS `require()` defeats it; Rollup invented this technique and Vite inherits it, webpack supports it too but CJS leakage is a common failure there), **code splitting** (lazy chunks so users only download what the current route needs — every mature bundler supports dynamic `import()`), **minification** (Rollup defaults to terser, Vite defaults to esbuild for speed, webpack can use either, esbuild's own minifier is fastest), and **chunk hashing** (stable cache-busting filenames — universal across bundlers).

Module formats differ meaningfully by bundler and by mode:

| Bundler | Dev format | Prod format |
|---|---|---|
| Vite | Native ESM (unbundled) | Rollup ESM chunks |
| webpack | CommonJS bundle | Optimized CJS/ESM chunks |
| esbuild | ESM or CJS bundle | ESM/CJS (limited splitting) |
| Rollup | ESM | ESM/CJS/UMD |
| Turbopack | Incremental ESM graph | ESM chunks (maturing) |
| Rspack | webpack-compat CJS | webpack-compat chunks |

When to actually pick each: **Vite** for any new React/Vue/Svelte app or anything that isn't a legacy webpack codebase — best DX by a wide margin. **webpack** when you have an existing config with hundreds of plugins/loaders you can't replace, or you specifically need Module Federation v1. **esbuild** for building a library or CLI tool, or as the pre-bundler/minifier embedded inside another build system (exactly how Vite uses it internally). **Rollup** for publishing an npm library — best tree-shaking, cleanest ESM output, multiple format targets from one config. **Turbopack** if you're fully committed to Next.js and want the fastest HMR on large apps. **Rspack** if you have an existing webpack app and want 5–10× faster builds without rewriting your config.

The demo's decision framing uses five axes as the primary surface before any other metric: dev-server speed, prod optimization quality, config complexity (lower = simpler), ecosystem size, and HMR speed. A bundle-structure comparison for a representative medium React app shows total bundle size is comparable across bundlers — the real difference is chunk *structure*, not raw size (webpack/Rspack produce named vendor chunks, esbuild produces a single file with no splitting, Rollup produces content-hashed filenames). Build-timing comparisons are representative rather than exact — esbuild/Turbopack land in the tens-to-low-hundreds of milliseconds, webpack sits at 8s+ cold — actual numbers depend on machine and project size. The underlying reason Rust/Go-based tools (esbuild, Turbopack, Rspack's engine) pull ahead: the JS engine's GC and single-thread ceiling constrain every webpack/Rollup build in ways Rust and Go simply don't have.

Tools: `vite build --report` (rollup-plugin-visualizer treemap — find which dependency is eating your bundle and why tree-shaking failed), `webpack-bundle-analyzer` (interactive zoomable treemap from a stats file produced with `--profile --json`), `esbuild --metafile=meta.json` + `bundle-buddy` (esbuild's input→output mapping, visualized at esbuild.github.io/analyze), `rollup-plugin-visualizer` (same concept for Rollup/Vite), Chrome DevTools Network panel + Coverage (Cmd+Shift+P → "Show Coverage" — ground truth for what loads and how much is actually executed), `source-map-explorer` (bundler-agnostic byte attribution), `bundlesize`/`size-limit` (CI tools that fail a build when a chunk exceeds a declared budget), `turbopack --profile`/Next.js trace viewer (`.ndjson` traces compatible with Chrome's tracing UI), and `rspack --profile` (webpack-compatible stats JSON, reuse `webpack-bundle-analyzer`).

**Prove it:** Given a project's constraints (greenfield app vs. legacy webpack codebase vs. npm library vs. Next.js app committed to Turbopack), pick the correct bundler and justify it on at least two of the five axes.

---

## Level 7 — Rendering-mode explorer

**Capability:** Choose CSR, SSG, SSR, or Streaming SSR for a given page based on TTFB/LCP tradeoffs, not habit.

**Concepts in this level's cluster:** CSR, SSG, SSR, Streaming SSR, TTFB, LCP, and matching mode to content/personalization needs.

### Teaching

CSR, SSG, SSR, and Streaming SSR aren't competing religions — they're four different answers to *when* HTML is produced, *who* produces it, and *what the browser receives first*. The browser itself only cares about two measurable moments: **TTFB (Time to First Byte)** — milliseconds until the browser receives the first byte of the response — and **LCP (Largest Contentful Paint)** — milliseconds until the largest above-the-fold element is visible.

**CSR (Client-Side Rendering):** the server sends nearly-empty HTML — a `<div id="root">` and a `<script>` tag. The browser must download, parse, and *execute* the entire JS bundle before anything paints. TTFB is low (the server does nothing), but LCP is high because all the work happens client-side after that.

**SSG (Static-Site Generation):** at *deploy time*, not request time, a build tool (Vite, Next.js, Astro) runs your component tree against pre-fetched data and writes out `.html` files, pushed to a CDN. Every request hits the CDN edge and gets a complete HTML document in roughly 15ms, painting content almost immediately. The tradeoff: content is frozen as of build time.

**SSR (Server-Side Rendering):** every request hits a Node server or edge worker, which fetches data, renders the component tree to an HTML string, and returns it. The browser gets complete HTML, which is great for LCP — but TTFB is dominated by the server's slowest data fetch, because the server must finish rendering everything before sending byte one.

**Streaming SSR:** React 18's `renderToPipeableStream` plus Next.js App Router's `<Suspense>` boundaries split the response. The server flushes the shell (nav, layout, above-the-fold content) immediately, then streams each `Suspense` boundary's content as its data resolves. The browser paints the shell in roughly 60ms; slow sections arrive later without blocking the initial paint. React injects a small script that swaps placeholders for real content as it streams in.

Concretely: for CSR the gap between TTFB and LCP is huge because JS must fully execute before paint; for SSG/SSR, the HTML already contains content so parsing alone closes most of that gap.

When each wins: **CSR** — dashboards, admin tools, anything behind auth where SEO doesn't matter and personalization is the norm. **SSG** — marketing pages, blogs, docs: content changes infrequently and a global CDN matters most. **SSR** — personalized pages (user dashboards, search results) that need both fresh data and good SEO. **Streaming** — any SSR page where one slow query shouldn't block the whole page from loading.

The demo's four panels each show: a mode description; simulated TTFB/LCP badges reflecting realistic relative costs (SSG fastest TTFB, SSR highest TTFB, CSR highest LCP); a pros/cons list; an HTML-preview showing the actual document shape the browser receives (CSR: empty shell; SSG/SSR: fully populated; Streaming: shell plus a `<!--$?-->` Suspense placeholder React later replaces); and a loading timeline color-coded by phase (network/server/parse/render/interactive) making the TTFB→LCP gap visually concrete — CSR shows a long parse+execute phase, SSG shows TTFB and LCP nearly adjacent. An all-modes LCP bar chart confirms SSG wins and CSR is worst, purely from JS execution time.

Tools: **React** (`useState`, `useEffect` — mode selection, animation gating, cleanup), **Framer Motion** (`motion`, `AnimatePresence` — bar growth, timeline entry, panel transitions without hand-rolled `requestAnimationFrame`), Chrome DevTools Network panel (filter `Doc` for TTFB on the first HTML document, `JS` for bundle download time contributing to CSR's LCP gap), Performance panel (record a page load, look for the green LCP marker — the gap from the first network bar to that marker is exactly what this level models), **Lighthouse** (measured TTFB/LCP plus an Opportunities section for which rendering-mode change would help most), **WebPageTest** (multi-step waterfall; Start Render and LCP rows map directly to the timeline dots), `next build --debug` + `NEXT_ANALYZE=true` (see which pages render as static/server/edge-streamed), and React DevTools Profiler (hydration cost after SSG/SSR — useful when Time-to-Interactive is high despite good LCP).

**Prove it:** Given a page description (e.g. "personalized user dashboard with one slow API call" or "marketing landing page"), pick the correct rendering mode and justify it using the TTFB/LCP tradeoff, not just intuition.

---

## Level 8 — Custom plugins & module federation

**Capability:** Write bundler plugins that reshape the module graph at each stage, and design micro-frontend architectures that share code at runtime.

**Concepts in this level's cluster:** the Rollup/Vite plugin hook pipeline (`resolveId`, `load`, `transform`, `renderChunk`, `generateBundle`), Vite-specific hooks, module federation's build-time manifest and runtime shared-dependency negotiation, and the tree-shaking failure modes revisited in a plugin context.

### Teaching

A bundler is a programmable compiler. **Plugins are workstations along the assembly line** — each inspects a part (module), modifies it, or swaps it for something else before passing it along. Rollup (and Vite, which wraps Rollup for production) processes every module through hooks called in a fixed order:

- **`resolveId(source, importer)`** — called for every import specifier. Returning a custom id (often `\0`-prefixed for virtual modules) intercepts the specifier before the filesystem resolver runs.
- **`load(id)`** — if `resolveId` returned a custom id, this hook supplies the actual source code — the mechanism for generating virtual modules (SVG sprites, icon sets, env-var injections) that don't exist as real files.
- **`transform(code, id)`** — called with every loaded module's source; returns new code (and optionally a source map). This is the hook Babel/TypeScript/PostCSS-style plugins implement.
- **`renderChunk(code, chunk)`** — called once per output chunk after modules are bundled together — for banners, license comments, chunk-level minification passes, security audits.
- **`generateBundle(options, bundle)`** — called with the complete output bundle map; used to emit extra assets, e.g. `this.emitFile({ type: 'asset', fileName: 'manifest.json', source: JSON.stringify(manifest) })`.

Vite plugins use this same hook API plus a few Vite-specific ones: `configureServer` (add dev-server middleware), `handleHotUpdate` (custom HMR logic), and `config`/`configResolved` (mutate the resolved config before it's frozen).

**Module federation**, pioneered by webpack 5 and available for Vite/Rollup via `@originjs/vite-plugin-federation`, solves the **micro-frontend build problem**: each team deploys independently, but all their apps render inside one shell. At **build time**, a "remote" app emits a `remoteEntry.js` manifest alongside its chunks, describing what it **exposes** (e.g. `./CheckoutWidget` mapped to a specific chunk file) and what it considers **shared** (e.g. `react@18`, `react-dom@18`). At **runtime**, the host fetches each remote's `remoteEntry.js` (that URL is configured at build time, not import time), negotiates shared dependencies (if `react@18` is already loaded, remotes skip loading their own copy), and lazily loads exposed modules on demand — exactly like a dynamic `import()`, but resolving to a remote chunk rather than a local file. The critical insight: the connection between host and remote is **a URL, not a static import** — a remote can redeploy independently and the host picks up the new version without a rebuild of its own.

Tree-shaking's failure modes reappear here in a plugin-authoring context, worth restating precisely: (1) **CJS modules** defeat static analysis because `require()` is dynamic — mark pure-ESM packages with `"type": "module"` or `.mjs`; (2) **`sideEffects: true` (the default)** forces the bundler to assume every module might have observable side effects and keep it even unused, unless `package.json` explicitly says `"sideEffects": false`; (3) **barrel files** (`export * from './utils'`) are often fine with `sideEffects: false` set, but they still force the bundler to pull in the barrel module itself, making dead-code elimination harder to reason about — importing directly from the leaf file is the cleanest fix.

Walking the demo's three panels reinforces the mechanics: the Plugin Pipeline tab steps through the five hooks in order, showing what each receives and returns — `resolveId` maps a specifier to a virtual `\0`-prefixed id, `load` synthesizes source for that virtual id (no real file backs it), `transform` rewrites source before bundling. The Module Federation tab steps through four lifecycle phases (build, remote-entry-load, shared-dep-negotiation, lazy-render) — phase 3, shared-dependency negotiation, is a genuinely three-way conversation among host and remotes simultaneously. The Tree-Shaking Debug tab shows a barrel-import codebase progressing from "everything included" → "Rollup traces reachability" → fixing `sideEffects: false` (drops side-effect-free unused modules) → fixing the barrel with direct imports (drops the barrel and everything unreachable through it — the cleanest outcome).

Tools: **Rollup** (the plugin API foundation — `resolveId`/`load`/`transform`/`renderChunk`/`generateBundle` — reach for it directly for library builds or custom chunk strategies), **Vite** (adds `configureServer`/`handleHotUpdate` for dev-server middleware and HMR), **`@originjs/vite-plugin-federation`** (implements module federation for Vite/Rollup — configure `exposes`, `remotes`, `shared` in `vite.config.ts`), `rollup-plugin-visualizer` (treemap — use immediately when a bundle is larger than expected), **`@rollup/plugin-node-resolve`** (resolves npm packages from `node_modules` in standalone Rollup; configure `modulesOnly: true` to skip CJS packages that would defeat tree-shaking), `webpack-bundle-analyzer`/`source-map-explorer` (webpack-side equivalents), Chrome DevTools Network panel + Coverage tab (execution percentage per loaded file — the gap is your tree-shaking opportunity), Sources panel (step through prod-equivalent code with source maps when a bug can't reproduce locally), `ROLLUP_WATCH=true rollup -c --watch` (incremental rebuild on file change; add `--bundleConfigAsCjs` for an ESM config in a CJS project), `turbo run build --dry` (preview which Turborepo tasks would run and which are cache hits), `nx graph` (visualize the Nx project dependency graph to audit module boundaries and catch cycles), and the `--metafile` flag (esbuild) / `stats.json` (webpack) (machine-readable bundle metadata for offline analysis or CI size-budget assertions).

**Prove it:** Write out (in prose or pseudocode) the sequence of Rollup hooks that would fire for a plugin that injects a virtual `env-config` module, and separately, diagram the three-phase runtime negotiation that happens when a host app loads a remote exposing a shared React dependency.

---

## Level 9 — Shared config presets

**Capability:** Design an org-wide build platform: shared config presets, remote build caching, and CI performance-budget gates.

**Concepts in this level's cluster:** shared config presets by package type (util/lib/app), remote build cache keyed by content hash, performance budget gates as hard CI failures, topological build ordering.

### Teaching

At org scale, a build system needs three things every team agrees on: shared presets so every package builds the right way, a remote cache so unchanged packages are never rebuilt, and a size-budget gate so CI blocks a merge the instant a bundle crosses its limit.

**Shared config presets:** in a real monorepo (Turbo/Nx/Vite), each package's `vite.config.ts` (or `rollup.config.js`) is often 90% identical boilerplate. Instead of repeating it, a platform team publishes a `@org/build-config` package exporting presets per package type — **`util`** (tiny utilities imported by everything: target `esnext` since browsers handle it fine, no minification since callers will tree-shake, no source maps since there's nothing meaningful to debug in a 5-line helper), **`lib`** (reusable component libraries: dual `esm+cjs` output so both bundlers and CJS environments can consume it, type declarations, minified and source-mapped so downstream consumers get debuggable symbols), and **`app`** (deployed applications: `iife` + code splitting for direct browser consumption, minified, `sourcemap: hidden` so maps get uploaded to Sentry rather than shipped to the browser, locked to `es2019` for the legacy-browser tail). Every package's config collapses to three lines: `import { appPreset } from '@org/build-config'; export default appPreset({ ... })`.

**Remote build cache:** a key→value store where the **key** is a hash of (source files + dependencies' hashes + build config hash) — identical inputs always produce the identical key — and the **value** is the compiled artifact (JS bundle, type declarations, source maps). Before running `tsc` or Rollup for a package, the orchestrator (Turbo, Nx, Bazel) checks the remote store first. A cache hit restores the artifact in milliseconds and unblocks dependent packages; a cache miss triggers a normal build, then writes the result back to the store for next time. In a large org, a PR touching a single package can skip rebuilding the untouched 95% of the monorepo.

**Perf budget gate:** after each non-cached build, the orchestrator checks `bundleSizeKb > budgetKb → fail`. Budgets live in a shared config file checked into the repo. Exceeding a budget is a hard build error that blocks the CI job and therefore the PR merge — never silently ignored. Two legitimate outcomes: the developer splits the bundle further (code-split, move a dependency to `peerDependencies`, drop an unused library), or deliberately raises the budget through a reviewable config change that leaves an audit trail.

The demo simulates a five-package monorepo where each package depends on the previous one (`utils → design-sys → auth-lib → marketing → dashboard`), and the pipeline always runs in **topological order** — no package builds before its dependencies are ready. Toggling a package's cache badge lets you compare a cache hit (~120ms restore) against a full build (400–900ms) and see the total pipeline-time difference. Running the pipeline walks that topological order, restoring cached packages instantly and logging `[cache hit]`, or building from scratch and then checking the size budget — `dashboard` is intentionally set over budget (95kb vs. 90kb) when built fresh, and the pipeline logs `BUDGET EXCEEDED` and halts exactly as CI would. The preset inspector panel shows the exact config options a given preset (`util`/`lib`/`app`) injects for any package badge you click — the concrete proof that every package of a given type gets identical defaults. And critically: unchecking `utils`'s cache forces it to rebuild first (its hash changed), which **invalidates every downstream cache** — `design-sys` and `auth-lib` rebuild too, because their cache keys include `utils`' output hash. This is the mechanism by which cache invalidation correctly cascades through a dependency graph rather than silently serving stale downstream artifacts.

Tools: **Turborepo** (`turbo run build` walks the dependency graph topologically, checks local/remote cache — Vercel-hosted or self-hosted — and parallelizes independent tasks; good default for a zero-config remote cache atop an existing npm/yarn workspace), **Nx** (richer orchestrator with a project graph, affected-command analysis via `nx affected --target=build`, code generators, cloud remote cache — better when you want tighter scaffolding and module-boundary enforcement for large repos), **Vite** (a shared `vite.config.ts` factory function is the standard preset pattern; `vite build --watch` in library mode for live component-library iteration), **Rollup** (fine-grained `output.format` control — esm/cjs/iife — for library packages, or custom plugins), `bundlesize`/`bundlewatch`/`size-limit` (compare a bundle file's size against a config threshold, exit non-zero if exceeded — drop in as a `postbuild` script or CI step; `size-limit` can additionally simulate real gzip/brotli download time), `rollup-plugin-visualizer` (run after a failed budget gate to find the offending dependency), `webpack-bundle-analyzer` (same idea for legacy webpack migrations), Chrome DevTools Network panel (filter JS, sort by size, look for uncompressed large first-party bundles), `source-map-explorer` (works with any bundler's maps — useful when the visualizer isn't available, e.g. hidden CRA maps uploaded elsewhere), `TURBO_TOKEN`/`TURBO_TEAM` (env vars connecting `turbo run` to Vercel's hosted remote cache — set as CI secrets, `turbo login` locally, so a colleague building the same commit pulls from the shared store instead of rebuilding), and `nx affected` (given a base and head SHA, computes which packages changed transitively and runs tasks only for those — the core CI optimization letting a one-library PR skip rebuilding every unrelated app).

**Prove it:** Given the five-package dependency chain and a change to `utils`, predict exactly which downstream packages must rebuild (not just restore from cache) and why, tracing the cache-key mechanism.

---

## Level 10 — Islands & partial hydration

**Capability:** Architect pages that ship near-zero JS by default and hydrate only the interactive parts, only when needed.

**Concepts in this level's cluster:** static HTML as the default, islands and hydration directives (`client:load`/`client:visible`/`client:idle`/`client:interaction`), why this shrinks JS payload versus full hydration, resumability (Qwik), and meta-framework selection by content-to-interactivity ratio.

### Teaching

Picture a newspaper: ninety percent of it is ink on paper needing no batteries, but the crossword needs to react to your pen. Islands architecture applies that split to the web: articles, headers, footers ship as pure HTML with no JavaScript required, while a search box, a like button, a video player are **islands** — small pools of interactivity floating in a static sea. The premise is that JavaScript is not free: shipping 200kB of JS for a page where only one button does anything means the browser must parse, compile, and execute that code before the page becomes usable at all. Islands architecture asks whether you can ship exactly the JS each interactive widget needs, and defer even that until the widget is actually needed.

**Static HTML as default:** a build-time rendering step (Astro, Eleventy, Qwik City) renders every component to plain HTML strings, which reach the browser as the HTTP response — fully readable before any JS executes. Static regions are **never hydrated**; no JS file is ever fetched for them at all.

**Islands: hydration on demand.** An island is a component annotated with a hydration strategy. The build emits a separate JS bundle per island, and the browser downloads/executes that bundle only when the strategy's condition fires:

| Directive | Fires when | Cost model |
|---|---|---|
| `client:load` | Immediately after page load | Same as a traditional SPA — always pays the cost |
| `client:visible` | Element enters the viewport (IntersectionObserver) | Deferred until the user scrolls near it |
| `client:idle` | Browser goes idle (`requestIdleCallback`) | Deferred until the main thread has spare time |
| `client:interaction` | First click or focus | Deferred until the user proves they want it |

Why this matters for JS payload: a traditional React SPA ships every component's JS upfront and hydrates + reconciles the entire tree over server-rendered HTML (full hydration), regardless of whether most of that tree is static. Islands skip that reconciliation for static regions entirely — the HTML is already correct, so there's nothing to reconcile there. Only islands' bundles ever reach the client, and only when their strategy actually fires.

**Resumability (Qwik's variant)** takes this further: instead of shipping JS that re-runs component code client-side to hydrate, Qwik **serializes the app's execution state into the HTML** (via `qwikloader`). On interaction, it deserializes exactly the closure it needs — no upfront JS execution at all. The framing distinction matters: the app *resumes* where the server left off, rather than *restarting* from scratch client-side the way hydration does.

**Meta-framework selection** at the org level is fundamentally about matching architecture to your content-to-interactivity ratio: heavy interactivity everywhere (dashboards, editors) is genuinely simpler as a full SPA (e.g. Next.js with client components) — islands add complexity you don't need if almost everything is interactive anyway. Mostly content with islands of interactivity (marketing, docs, e-commerce product pages) is where Astro or a partial-hydration Vite setup wins on INP and LCP. An extreme zero-JS-by-default target points to Qwik's resumability model. Streaming + edge delivery without an islands split is what Next.js App Router, Remix, or Nuxt with React Server Components offer instead — per-component streaming without the islands packaging.

The demo simulates a real product page split into static regions (dashed borders, `0kB JS` badge, never hydrate) and interactive islands, each carrying a JS bundle size, a hydration-strategy selector, and a live/static badge. Simulating a page load runs a synthetic timeline: `+0ms` — `client:load` islands hydrate immediately; `+800ms` — `client:visible` islands hydrate as viewport scroll is detected; `+1400ms` — `client:idle` islands hydrate on the simulated idle callback; `+2000ms` — `client:interaction` islands hydrate on a simulated first click. Watching the JS budget meter climb makes the tradeoff tangible: if every island is assigned `client:interaction`, the meter stays near zero for the first two seconds — real page-load performance. Setting the two largest bundles (a 64kB analytics chart, a 48kB hero carousel) to `client:idle` or `client:interaction` means the page delivers nearly complete HTML in under 100ms while 112kB of JS never loads until the browser has spare time or the user actually acts. The most common real-world mistake the demo makes concrete: `client:load` on a below-the-fold widget forces the browser to download and parse that bundle during the critical path — put every island on `client:load` and watch the full 190kB land at `+0ms`, defeating the entire point of the architecture.

Tools: **Astro** (the canonical islands framework — the `client:*` directives above; reach for it building content-heavy sites where most regions are static), **Qwik/Qwik City** (resumability — serializes execution state into HTML so no JS executes upfront; use when you need near-zero interaction-to-first-byte on any component), **Vite** (the underlying build tool powering Astro and many islands setups; hand-roll islands in a plain Vite project with `import()` + IntersectionObserver), **Rollup/esbuild** (the bundlers under Vite emitting the per-island code-split chunks that hydration strategies load on demand), **IntersectionObserver** (the browser API behind `client:visible` — use directly for a custom hydration trigger), **`requestIdleCallback`** (the browser API behind `client:idle` — schedule low-priority hydration work without blocking user input), Chrome DevTools Network panel (filter JS, watch which island bundles load and when — the waterfall shows exactly how deferred hydration shifts load timing), Performance panel (look for "Parse HTML" completing early, then isolated "Evaluate Script" tasks per island as it hydrates — confirms the architecture is actually working), **Lighthouse** (measures LCP and INP — a well-tuned islands page should show low LCP since HTML arrives fully formed, and low INP since non-visible-widget JS never blocks the main thread during scroll), **`@astro/check`** (static type-checker for Astro components — run in CI to catch misconfigured `client:*` directives before they ship), and Bundle analyzer/`rollup-plugin-visualizer` (visualize per-island bundle sizes to find islands that are too large and should be split further or deferred more aggressively).

**Prove it:** Given a product page's component list with JS sizes (e.g. header, footer, analytics chart, hero carousel, like button), assign a hydration strategy to each and calculate the total JS loaded at `+0ms` versus the total loaded by `+2000ms`; then identify the one assignment that would be a `client:load` mistake.

---

## Glossary

- **Module graph** — the directed graph of files (nodes) connected by `import` statements (edges), built by walking recursively from entry points.
- **Entry point** — the file(s) a bundler starts building the graph from (e.g. `main.tsx`, or multiple HTML pages).
- **Resolution** — converting an import specifier into a real file path on disk (or into `node_modules`).
- **Transform** — per-module conversion (TS→JS, JSX→`React.createElement`, modern syntax→target syntax).
- **Chunking** — deciding how many output files to emit and which modules land in which one (per-entry, shared, vendor).
- **Content hash** — a filename hash derived from file content, enabling long-lived browser caching that busts only on real changes.
- **HMR (Hot Module Replacement)** — updating a changed module in the running browser app without a full page reload.
- **Dependency pre-bundling** — Vite's one-time conversion of `node_modules` packages (often CJS) into single ESM files for fast dev serving.
- **`import.meta.env`** — Vite's injected environment-variable API, differing between dev and build modes; used for build-time dead code elimination.
- **Dead code elimination** — removing code proven unreachable at build time (e.g. an `if (import.meta.env.DEV)` branch in a prod build).
- **Tree-shaking** — removing exported symbols nothing imports, based on static analysis of ESM bindings.
- **Code splitting** — cutting the module graph into separate chunks fetched on demand (typically via dynamic `import()`).
- **`sideEffects: false`** — a `package.json` flag telling the bundler no module in the package does meaningful work purely by being imported, enabling safe tree-shaking.
- **Barrel file** — an `index.js`/`index.ts` that re-exports from multiple files; safe for tree-shaking only if pure ESM all the way through.
- **Source map** — a file mapping minified/compiled output positions back to original source locations.
- **`hidden` source maps** — generated but not linked from the bundle; uploaded privately to an error tracker instead of served publicly.
- **Polyfill** — a JS implementation of a native feature shipped only to browsers lacking it.
- **`core-js`** — the polyfill implementation library used by Babel's preset-env.
- **Browserslist** — the query language/config defining a project's target browser matrix, consumed by multiple tools (Babel, Autoprefixer).
- **`useBuiltIns: 'usage'`** — a Babel preset-env setting that injects only the polyfills actually used by your code, filtered to browsers lacking them.
- **CSR / SSG / SSR / Streaming SSR** — Client-Side Rendering, Static-Site Generation, Server-Side Rendering, and streamed SSR with Suspense boundaries — four different answers to when/where HTML is produced.
- **TTFB (Time to First Byte)** — time from request to the first byte of the response.
- **LCP (Largest Contentful Paint)** — time until the largest above-the-fold element is visible.
- **Plugin hook** — a named extension point in the Rollup/Vite build pipeline (`resolveId`, `load`, `transform`, `renderChunk`, `generateBundle`).
- **Virtual module** — a module with no real file on disk, synthesized by a plugin's `resolveId`/`load` hooks (often `\0`-prefixed).
- **Module federation** — a runtime architecture where independently-built/deployed apps expose and consume modules across a network boundary, negotiating shared dependencies at runtime.
- **Remote entry (`remoteEntry.js`)** — the build-time manifest a module-federation "remote" emits describing what it exposes and shares.
- **Remote build cache** — a key→value store, keyed by a content+config hash, letting unchanged packages restore instantly instead of rebuilding.
- **Performance budget gate** — a CI check that hard-fails a build when bundle size exceeds a configured limit.
- **Topological build order** — building packages in dependency order so nothing builds before its dependencies are ready.
- **Island** — an isolated interactive component in an otherwise static page, hydrated independently of the rest of the page.
- **Hydration directive** (`client:load`/`client:visible`/`client:idle`/`client:interaction`) — the condition controlling when an island's JS bundle downloads and executes.
- **Resumability** — Qwik's model of serializing execution state into HTML so the client resumes exactly the needed closure on interaction, without re-running upfront hydration JS.
