# Frontend Build Tooling: Tools

> The staff engineer's instrument panel — the handful of tools that turn "the bundle is too big / dev works but prod breaks / hydration is slow" from a guessing game into a measurement, and which one to reach for first.

The build pipeline is mostly invisible until it hurts. You do not *feel* a module graph or a chunk-splitting decision the way you feel a slow query — you feel the symptom: a 2 MB bundle, a route that white-screens only in production, a page that takes three seconds to become clickable. The difference between a mid-level and a staff-level response to those symptoms is almost entirely about instruments. A mid engineer reads the diff and reasons. A staff engineer opens the right panel, reads the ground truth, and *knows*. This doc is that panel.

## The toolbox at a glance

| Tool | What question it answers | When to reach for it |
|---|---|---|
| **Bundle visualizer** (`rollup-plugin-visualizer` / `vite-bundle-visualizer` / `webpack-bundle-analyzer`) | "What is actually *in* my bundle, and which module is fat?" | The bundle is bigger than you expected, or a size budget just failed |
| **`source-map-explorer`** | "Which *source file* do these output bytes trace back to?" | You need byte-level attribution and the visualizer's chunk view is too coarse |
| **DevTools → Network** | "What files does the browser really download, in what order, and does caching work?" | Verifying chunking, lazy loading, and content-hash caching against reality |
| **DevTools → Coverage** | "How much of the code I shipped is actually executed?" | Hunting dead weight and code-splitting opportunities |
| **DevTools → Performance** | "Where does the main thread spend time between load and interactive?" | Hydration cost, CSS-in-JS render loops, slow TTI despite good LCP |
| **DevTools → Sources** | "What original line did this minified frame come from?" | Debugging a prod-only bug with a source map loaded |
| **`vite preview`** | "Does the *production build* behave the way dev did?" | Reproducing any dev/prod divergence before you deploy |
| **`npx browserslist`** | "Which real browsers does my target query actually resolve to?" | Before changing the browser-support policy — it's a bundle-size decision |
| **Lighthouse / WebPageTest** | "What are my real TTFB / LCP / INP, and which change helps most?" | Choosing or validating a rendering mode; catching a perf regression |
| **`size-limit` / `bundlesize`** | "Did this PR push a chunk over its budget?" | In CI, as a hard gate — the instrument that runs when you're not watching |
| **`bundlephobia.com`** | "What will this dependency cost me *before* I install it?" | Evaluating a package during a design decision, not after |

## Core tools, deeply

### The bundle visualizer

**What it is.** A post-build report that reads the bundle's metadata and draws a treemap or sunburst: every rectangle is a module, sized by its byte contribution, grouped by the chunk it landed in. For Vite/Rollup you wire in `rollup-plugin-visualizer` (or run `vite-bundle-visualizer`) and open `dist/stats.html`; webpack has `webpack-bundle-analyzer`; esbuild emits a `--metafile` you drop into its online analyzer.

**How a staff engineer actually uses it.** Not "run it when curious." A staff engineer reads it *diff-style*: they have a mental (or committed) baseline of the shape — vendor chunk here, per-route chunks there, one shared chunk — and they open the visualizer to find the rectangle that *shouldn't be that big*. The classic tell is a utility library (moment, lodash, a date lib, an icon set) sitting as one giant undivided block inside your app chunk instead of tree-shaken down to the three functions you called. That block is the story: it means tree-shaking failed for that module, which points you straight at [L03](./lessons/L03-code-splitting-tree-shaking.md)'s three killers.

**One power move.** When a chunk is fat, look at *where the rectangle lives* before you look at its size. A big `axios`/`react-dom` block in a dedicated **vendor** chunk is healthy — it's cached separately and changes rarely. The same bytes sitting *inside a per-route chunk* means a vendor dependency leaked into route code and will be re-downloaded on every route that imports it. Same bytes, opposite verdict, decided by which parent rectangle they nest under.

**Its blind spot.** The visualizer shows what's *in* the bundle, never what *runs*. A module can be 40 KB of the treemap and 100% dead at runtime — the visualizer will never tell you, because it only sees the static graph, not execution. For that you need Coverage. It also shows uncompressed or a single compression estimate; the byte count that matters to your user is gzip/brotli over the wire, which is Network's job.

### `source-map-explorer`

**What it is.** Given a bundle and its source map, it attributes every output byte back to the original source file that produced it — a finer grain than the visualizer's module/chunk view, and bundler-agnostic (it only needs the `.map`).

**How a staff engineer actually uses it.** This is the regression-hunting tool. A budget gate fails on a PR; the visualizer says "the app chunk grew 30 KB" but not *why*. `source-map-explorer` lets you point at the exact source file whose contribution ballooned — often a single new import in a shared module that pulled a transitive dependency into the graph. It's also the tool that still works when the visualizer plugin isn't installed, because a hidden source map uploaded to an error tracker is enough to run it offline.

**One power move.** Run it against *two* builds — before and after the change — and compare the file-level attribution. The delta names the regression's source file directly, which turns "the bundle got bigger somehow" into "this import added 22 KB," a fixable sentence.

**Its blind spot.** It's only as honest as the source map. Minified-but-mapped is fine; but if a dependency shipped without maps, its bytes collapse into an opaque blob and you lose the attribution exactly where you often need it most — inside a third-party package.

### Chrome DevTools — the four panels that matter

DevTools is not one tool; for build work it's four panels answering four different questions, and staff-level fluency is knowing which.

- **Network** is ground truth for *delivery*. Filter to JS and you see the real waterfall: how many chunks, in what order, how big **over the wire** (gzip/brotli, the number that actually reaches the user — not the visualizer's raw size). This is where you confirm three separate claims from the lessons: that code-splitting produced on-demand chunks (they appear when you navigate, not at load — check the Initiator column for the dynamic-`import()` call site), that content-hash caching works (a second load returns `304 Not Modified` on unchanged files), and that a lazy route actually deferred its bytes.
- **Coverage** (Cmd/Ctrl+Shift+P → "Show Coverage") is the antidote to the visualizer's blind spot: it colors each loaded file by how much of it *executed*. Red bytes are shipped-but-unused — your code-splitting and tree-shaking opportunity, measured rather than guessed.
- **Performance** is for the *after-load* story. Record a load and you see where the main thread goes: a long "Evaluate Script" block is hydration or a heavy bundle executing; recurring "Recalculate Style" tasks are the fingerprint of a runtime CSS-in-JS render loop from [L04](./lessons/L04-css-pipeline.md); the green LCP marker shows exactly the TTFB→paint gap that [L07](./lessons/L07-rendering-mode-explorer.md) models.
- **Sources** is where a loaded source map earns its keep: it lets you step through *original* source for a bug that only reproduces in the production build.

**One power move (Network).** Filter to `Doc` and read TTFB off the first HTML document alone — that isolates the *server's* contribution from the JS download, which is the single measurement that separates a slow-server (SSR data-fetch) problem from a fat-bundle (CSR) problem. They feel identical to a user and have opposite fixes.

**Its blind spot.** DevTools measures *your* machine on *your* network. It will happily show you a fast load that your users on a mid-tier Android over 4G never experience. For representative numbers you throttle deliberately, or you move to WebPageTest.

### `vite preview` — the dev/prod reproduction switch

**What it is.** A tiny static server that serves your built `dist/` folder exactly as a CDN would — no dev server, no HMR, no native-ESM serving.

**How a staff engineer actually uses it.** This is the first move on *any* "works in dev, breaks in prod" report, because [L02](./lessons/L02-dev-vs-prod-build.md) is emphatic that `vite dev` and `vite build` are different machines: dev serves unbundled native ESM with dev-mode env vars; build tree-shakes, minifies, hashes, and flips `import.meta.env.DEV` to `false`, deleting every dev-only branch. `vite preview` lets you reproduce the *build* machine's output locally in seconds instead of pushing to staging and waiting. If the bug reproduces under preview, it's a build-mode bug (dead-code elimination, minification, an env var); if it doesn't, it's environmental (the real server, CDN headers, an API difference).

**One power move.** Pair it with `vite build --mode staging` (or your equivalent mode): you get the full production pipeline — minified, optimized, dead-code-eliminated — pointed at a non-prod backend via `.env.staging`. That's the highest-fidelity local reproduction of prod you can get without deploying.

**Its blind spot.** It serves static files honestly, but it is *not* your production server or CDN. Anything driven by real response headers (`Cache-Control`, compression negotiation, edge redirects) or by SSR/streaming runtime behavior lives outside preview's model.

### `npx browserslist` — making a policy visible

**What it is.** Resolves your Browserslist query (`last 2 years`, `> 0.5%, not dead`, `defaults, ie 11`) into the concrete list of real browser versions it currently matches.

**How a staff engineer actually uses it.** [L05](./lessons/L05-source-maps-polyfills.md) reframes browser support as a *bundle-size* decision, not a feature decision: a wider target means `@babel/preset-env` with `useBuiltIns: 'usage'` injects more `core-js` polyfills, which is real shipped weight. Before anyone edits `.browserslistrc`, you run `npx browserslist` to see what the current query actually covers — because "support old browsers" is a vague fear and "we currently ship polyfills to Safari 12, which is 0.1% of our traffic" is a decision.

**One power move.** Run it before *and* after a proposed query change and diff the two lists against your real analytics. The teams you're actually supporting become a number, and the polyfill cost of supporting the long tail becomes a number you can weigh against it.

**Its blind spot.** It tells you which browsers the query matches, never which browsers *your users actually use*. That truth lives in your analytics, and the query is only as good as the traffic data you validated it against.

### `size-limit` / `bundlesize` — the gate that runs without you

**What it is.** A CI check that compares a built chunk against a declared threshold and exits non-zero when it's exceeded; `size-limit` can additionally simulate real gzip/brotli download time on a throttled connection.

**How a staff engineer actually uses it.** This is the [L09](./lessons/L09-shared-config-presets.md) discipline: a size regression should fail the *merge*, not get noticed three sprints later when someone profiles. You wire a budget per entry chunk into config checked into the repo, and it becomes a hard gate. The staff move is treating a budget breach as a two-outcome decision, both legitimate: either you split/trim to get back under, or you *raise the budget through a reviewed config change that leaves an audit trail* — never a silent bump.

**One power move.** Set the budget in gzipped download-time terms, not raw KB. "This chunk must download in under 1s on slow 4G" is a user-facing promise; "under 200 KB" is a proxy that drifts as compression changes.

**Its blind spot.** It gates *size*, which is not the same as *performance*. A chunk under budget that's all `client:load` islands blocking the main thread ([L10](./lessons/L10-islands-partial-hydration.md)) passes the gate and still ships a slow page. Budgets catch weight, not bad hydration strategy.

### `bundlephobia.com` — cost before commitment

**What it is.** A lookup that reports a published npm package's minified and gzipped size and whether it's tree-shakeable, without installing it.

**How a staff engineer actually uses it.** During the design conversation, not the cleanup. When someone proposes a dependency, you check its cost *and its tree-shakeability* first — because [L03](./lessons/L03-code-splitting-tree-shaking.md) shows a package that internally routes through CommonJS can't be tree-shaken, so you pay for the whole thing even if you import one function. Bundlephobia flags that before it's in your lockfile and load-bearing.

**Its blind spot.** It reports the package in isolation. It can't see that you already ship a different date library that this one duplicates, or that your bundler will dedupe a shared transitive dep. Real cost is graph-dependent; Bundlephobia is a single-node estimate.

## Choosing under pressure

Four situations cover most of what actually lands on your desk. Reach in this order:

- **"The bundle is too big / a budget just failed."** Visualizer *first* to find the fat rectangle and see which chunk it's in → `source-map-explorer` (or a before/after visualizer diff) to name the exact source file → Coverage to confirm whether the weight is even executed. Only then decide: tree-shaking fix, code-split, or drop the dependency.
- **"It works in dev but breaks in prod."** `vite preview` (or `build --mode staging`) *first* to establish whether it's a build-mode bug or an environment bug. If it reproduces under preview, it's dead-code elimination / minification / env vars — read the code behind `import.meta.env` guards. If it doesn't, stop looking at the build and look at the server, CDN headers, or API.
- **"The page is slow."** Split the question with Network first: read TTFB off the `Doc` request. High TTFB is a *server/rendering-mode* problem ([L07](./lessons/L07-rendering-mode-explorer.md)) — go to Lighthouse/WebPageTest. Low TTFB but slow-to-interactive is a *JS* problem — go to Performance for the hydration/execution block and Coverage for dead weight.
- **"Should we add this dependency / support these browsers?"** Bundlephobia for the package's cost and tree-shakeability; `npx browserslist` for what a support-policy change actually resolves to. Both are pre-decision instruments — cheap to run before you commit, expensive to skip.

## Setup that pays rent

The staff move is that the incident is not the time to add instrumentation. You configure these *before* you need them, so that when a bundle balloons or a prod-only bug lands, the ground truth is already there.

- **Wire the visualizer into every build, gated behind a flag.** `rollup-plugin-visualizer` writing `dist/stats.html` on a `--report`-style build costs nothing until you open it, and means you never have to reconstruct a build config mid-incident to see what happened.
- **Generate `hidden` source maps and upload them to your error tracker in CI.** [L05](./lessons/L05-source-maps-polyfills.md)'s prod-safe pattern: set `build.sourcemap: "hidden"`, upload the `.map` files (e.g. `sentry-cli sourcemaps upload`), and never deploy them to the public CDN. The payoff is that every production stack trace is already de-minified in Sentry when the error fires — you are not scrambling to generate maps *after* the incident, by which point the deploy that caused it may be gone.
- **Commit a Browserslist query and a size budget, and gate CI on both.** A checked-in `.browserslistrc` makes the polyfill cost reproducible and reviewable; a `size-limit`/`bundlesize` gate turns "someone will notice the bundle grew" into "CI blocks the merge the instant it does." Both are cheap to add on a green day and impossible to retrofit into a red one.
- **Establish a baseline bundle shape and write it down.** Note the expected chunks — vendor here, per-route there, one shared chunk — so the visualizer is a *diff* against a known-good shape, not a Rorschach test. Half of reading a bundle fast is knowing what it's supposed to look like.
- **For a monorepo, stand up remote caching and topological builds up front.** Turborepo (`turbo run build`) or Nx (`nx affected`, `nx graph`) with a remote cache keyed on content hashes means the day you're debugging under time pressure, an unchanged package restores in milliseconds instead of rebuilding — and `nx graph` is already there to show you the dependency edges you need to reason about ([L09](./lessons/L09-shared-config-presets.md)).

---

For the concepts these tools measure, see [the mini-course](./high-level-lesson.md); for how to *use* these instruments under fire, see [the debugging playbook](./debug.md).
