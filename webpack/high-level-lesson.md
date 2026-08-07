# Webpack — Module Bundler: The Complete Ladder

Webpack is a static module bundler for JavaScript applications. Point it at an entry file, and it walks every `import`/`require` it finds, builds a complete dependency graph, and emits optimized bundles a browser can load. This lesson takes you from "why does this tool even exist" up to "I can architect a multi-team build system and decide whether webpack is even the right tool" — ten levels, each building strictly on the one before.

By the end of Level 10 you'll be able to: explain webpack's core mental model and vocabulary; write and reason about a full config from scratch; wire up loaders and plugins (and know the difference); trace any "Module not found" error by hand; split a monolith into on-demand chunks; make tree-shaking actually work (and know why it silently fails); architect output for indefinite CDN caching; own the dev server / HMR / source-map inner loop; and make an informed, data-backed call between webpack, Module Federation, and alternatives like Vite.

**How to use this lesson:** Read it top to bottom once — each level's "Teaching" section is the real content, and the "Prove it" line is a hands-on exercise you can actually do to lock in the concept. Then use me (in this chat) to quiz you, work through the exercises verbally, or dig into any concept that didn't stick. Ask "why" a lot — the mechanisms matter more than the option names, which shift between webpack versions (verify exact names/defaults against current docs when it matters for real work).

## The 10-Level Map

| Level | Tier | Capability |
|---|---|---|
| 1 | Beginner | Explain why bundlers exist and what a dependency graph is |
| 2 | Beginner | Write `entry`/`output`/`mode` config from scratch |
| 3 | Novice | Wire loaders as a per-file transform pipeline |
| 4 | Novice | Trace webpack's module resolution algorithm by hand |
| 5 | Intermediate | Use plugins and Tapable hooks to operate on the whole build |
| 6 | Intermediate | Split a bundle into chunks with dynamic imports |
| 7 | Advanced | Make tree-shaking reliable via the sideEffects contract |
| 8 | Advanced | Architect output for long-term, content-hashed caching |
| 9 | Expert | Own the dev server, HMR, and source-map tradeoffs |
| 10 | Master | Design Module Federation and make the build-tool call |

---

## Level 1 · Why a Bundler Exists and the Mental Model

**Capability:** Articulate the historical browser problem (no native module resolution, waterfall of HTTP requests, global-scope collisions) and explain webpack's dependency graph as a walk from an entry point that stitches every `import` into a directed graph, emitted as one or more browser-loadable files. Distinguish webpack from a task runner (Gulp) and from a transpiler used alone (Babel).

**Concept cluster:** module, bundle, asset, entry point, dependency graph, build-time vs runtime, bundler vs task runner vs transpiler.

**Teaching**

Before ES Modules were viable in browsers, shipping a multi-file JS app meant a stack of `<script>` tags with implicit ordering dependencies. If file B used a variable defined in file A, A's `<script>` tag had to appear first — get the order wrong and you got `undefined is not a function` cascades. Worse, every top-level variable in every file landed in the shared global `window` scope; two libraries both naming something `utils` meant one silently clobbered the other. Debugging that was miserable, and each `<script>` tag was also a separate blocking HTTP request.

A bundler is the coordinator that never goes on vacation. Webpack starts at one **entry point** (typically `src/index.js`), parses it for every `import`/`require`, resolves each to a real file on disk, recursively parses those files too, and keeps going until every reachable file has been visited. The result is the **dependency graph** — a directed graph where every module is a node and every import is an edge. This graph is the single idea underlying everything else webpack does: code splitting, tree-shaking, caching, chunk optimization are all just different things you ask webpack to do *with* that graph.

Once the graph is built, webpack assigns each module an internal ID and emits a **bundle**: one file (or several, with splitting) containing every module's code wrapped in a small runtime. That runtime provides each module its own function scope (no more global collisions) and a registry so a module executes exactly once even if multiple other modules import it. The browser loads this bundle with a single `<script>` tag — no ordering anxiety, no runtime module loader needed, no global pollution.

The three-way distinction that trips people up:
- **Transpiler** (Babel, tsc): one file in, one file out. Transforms *syntax* only — doesn't know or care about your dependency graph, doesn't concatenate anything.
- **Task runner** (Gulp, Grunt): a scripting harness that sequences arbitrary steps. No built-in understanding of modules; it can *invoke* a bundler as one step but has no graph awareness itself.
- **Bundler** (webpack, Rollup, esbuild): graph-aware. Starts at an entry, resolves imports, builds the graph, emits optimized output. May invoke a transpiler internally (webpack does this via loaders — Level 3) but its defining trait is that it understands module relationships.

In real projects all three are often composed: a task runner orchestrates the pipeline, the bundler handles the graph and output, and a transpiler is invoked by the bundler per file. Knowing which tool owns which concern is what makes debugging fast instead of guesswork.

**Prove it:** Take a folder of three hand-written `<script>` tags with implicit ordering dependencies, install `webpack` + `webpack-cli`, add a single entry point, and produce one working `bundle.js` loaded by one `<script>` tag — then explain in plain English what webpack did to those three files.

---

## Level 2 · Entry, Output, Mode, and the Shape of a Config

**Capability:** Write a `webpack.config.js` from scratch and explain every key you touch. Know the three forms of `entry`, what `output.path`/`filename`/`publicPath`/`clean` each do, and what `mode` silently toggles.

**Concept cluster:** `webpack.config.js` as a plain module export, `entry` (string/array/named-object forms), `output.path`/`filename`/`publicPath`/`clean`, `mode` (`development`/`production`/`none`), CLI-flag ↔ config-key mapping, `context`.

**Teaching**

`webpack.config.js` is not magic incantation — it's a plain JS object (or a function returning one) that `require()`s cleanly and merges with webpack's defaults. Everything past the first three keys is additive.

**`entry`** has three shapes with genuinely different effects. A single string (`entry: './src/index.js'`) produces one output chunk. An array (`entry: ['./src/polyfills.js', './src/index.js']`) concatenates multiple files into *one* chunk — useful for polyfills that must run first, but it does **not** create multiple bundles, a common misconception. A named object (`entry: { app: './src/app.js', admin: './src/admin.js' }`) is the powerful form: each key is an independent entry producing its own output chunk, and that key name flows into the output filename via the `[name]` placeholder — this is how multi-page apps get one bundle per page.

**`output`** is the shipping dock. `output.path` must be an *absolute* path — the idiomatic construction is `path.resolve(__dirname, 'dist')`, because `__dirname` (a Node CommonJS built-in) always points at the directory containing the config file, making the result correct regardless of where you invoke webpack from. `output.filename` is a naming template; with multiple named entries it must include `[name]` or every entry collides trying to write the same file. `output.publicPath` is conceptually different from `path` — it's not about where files land on disk, it's the URL prefix the *runtime* prepends when constructing URLs for chunks it loads lazily in the browser; get it wrong and lazy chunks 404. `output.clean: true` wipes the output directory before each build, preventing stale files from lingering after you rename or remove an entry (this superseded the older `CleanWebpackPlugin`).

**`mode`** is a single string that flips a large bundle of internal defaults at once. `'development'` disables minification, sets `process.env.NODE_ENV` to `'development'`, enables fast/readable source maps, and skips expensive optimizations like tree-shaking because build speed matters more than output size while you're iterating. `'production'` enables minification (via Terser), sets `NODE_ENV` to `'production'` (which lets libraries like React strip dev warnings), turns on tree-shaking and scope hoisting (module concatenation), and defaults to a separate, slower, higher-fidelity source map. `'none'` applies no defaults at all — rarely what you want. Critically: if you omit `mode`, webpack warns and falls back to `'production'`, which can silently hand you minified, hard-to-read local builds. Always set it explicitly.

Every config key has a CLI equivalent (`entry` ↔ `--entry`, `output.path` ↔ `--output-path`, `mode` ↔ `--mode`), and CLI flags override the config file. This is useful in practice: commit `mode: 'development'` for a fast local default, and let CI pass `--mode production` without touching the file. The config can also export a function `(env, argv) => ({...})`, letting one file branch on how it's invoked instead of maintaining separate dev/prod files (though the separate-files-merged-with-`webpack-merge` pattern is also common at scale). One more option worth knowing exists even though you rarely touch it: `context`, the base directory webpack uses to resolve relative `entry` paths (defaults to your current working directory).

**Prove it:** Convert a CLI-flag-driven build into a checked-in `webpack.config.js` with two named entries emitting two bundles into a clean `dist/`, set `mode` explicitly, and demonstrate the difference in output between development and production mode for the same source.

---

## Level 3 · Loaders: the Per-File Transform Pipeline

**Capability:** Know that webpack natively understands only JS and JSON; everything else needs a loader. Write a `module.rules` entry with `test`/`use`/`exclude`, and understand that loader chains execute right-to-left. State the loader/plugin boundary precisely.

**Concept cluster:** `module.rules`, `test`/`use`/`exclude`, loader chain execution order, `css-loader` + `style-loader`, asset modules (`asset/resource`, `asset/inline`, `asset/source`, `asset`) replacing `file-loader`/`url-loader`, `enforce: 'pre'`/`'post'`, `oneOf`, the loader/plugin boundary.

**Teaching**

A **loader** is a Node function: it receives a file's source (string or buffer) and returns transformed source. That's the entire contract — no magic. You register loaders via `module.rules`, where each rule's `test` (usually a regex matched against the *resolved absolute path*, not your import string) determines which files it applies to, and `use` lists the loader(s) to run.

The single most counter-intuitive fact about loaders: when `use` is an array, loaders run **right-to-left** (equivalently, bottom-to-top as written). Webpack borrowed this from functional composition — `use: ['style-loader', 'css-loader']` means `style-loader(css-loader(rawSource))`, so `css-loader` (last in the array) runs *first*. This isn't arbitrary; it mirrors data flow. `css-loader` parses raw CSS text, resolves `@import`/`url()` references as webpack dependencies, and returns a JS module exporting the CSS as a string — it does **not** touch the DOM. `style-loader` then takes that JS module and wraps it in code that creates a `<style>` element and injects it at runtime. Reverse the order and `style-loader` receives raw CSS text instead of a JS module, and the build fails with a "cannot be used as a final loader" error — which is exactly the failure the right-to-left rule predicts. The critical invariant: whatever runs *last* in the chain (i.e., is listed *first* in the array) must return valid JavaScript, since that's what feeds webpack's parser.

Webpack 5 replaced the old `file-loader`/`url-loader`/`raw-loader` trio with built-in **asset modules** — no npm install required, declared via `type` instead of `use`: `asset/resource` copies the file to output and returns its URL; `asset/inline` inlines it as a base64 data URI; `asset/source` returns raw text; `asset` auto-picks resource-vs-inline by a size threshold. Mixing `use` and `type` on the same rule is invalid.

`enforce: 'pre'`/`'post'` push a rule's loaders to run before or after all normal-phase loaders — the classic use is `source-map-loader` needing to see third-party inline maps before anything else mangles the source. `oneOf` groups sub-rules and stops at the first match (like a switch statement), which matters because by default webpack applies **every** matching rule to a file, not just the first.

The sharp boundary to internalize: **a loader transforms one file's source and knows nothing about the rest of the module graph; a plugin (Level 5) operates on the whole compilation.** If you ever want a "loader" that needs to know about other files or affect output filenames, you've hit that boundary — that work belongs in a plugin. `MiniCssExtractPlugin` is the clearest illustration of the split: it ships both `MiniCssExtractPlugin.loader` (per-file extraction, lives in `use`) and `new MiniCssExtractPlugin(...)` (whole-build assembly into a real `.css` file, lives in `plugins`).

**Prove it:** Build a config that imports a CSS file and an image directly from JS — wire `css-loader` + `style-loader` as a chain, use built-in asset modules for the image, and prove you understand chain order by predicting then verifying what breaks if you reverse the two CSS loaders.

---

## Level 4 · The Module Resolution Algorithm

**Capability:** Predict how webpack resolves any import string to a file on disk. Diagnose "Module not found" errors by tracing the resolution steps rather than guessing.

**Concept cluster:** relative/absolute/bare specifiers, `resolve.alias` (and exact `$` aliases), `resolve.extensions`, `resolve.modules`, directory resolution via `package.json` `mainFields`/`mainFiles`, node_modules walk-up, the `exports` field and condition names, `resolve.symlinks`, bridging TypeScript `paths`.

**Teaching**

Every import string is exactly one of three shapes, and webpack picks a strategy based on which: **relative** (`./foo`, `../foo`) resolves against the importing file's directory; **absolute** (`/foo` or a drive letter) is taken literally; **bare** (`react`, `@myorg/shared`) triggers a `node_modules` walk-up.

The algorithm, in order:

1. **Alias check.** `resolve.alias` is a map from prefix strings to absolute paths, checked before anything else — `{ '@components': path.resolve(__dirname, 'src/components') }` rewrites `@components/Button` to an absolute path before any directory walk begins. Aliases values must be `path.resolve`'d — a relative string in an alias value gets treated as a bare specifier and looked up in `node_modules`, which is wrong. An alias key ending in `$` (an *exact* alias) only matches the import string exactly, not as a prefix — useful for forcing a single import name to one target without catching subpaths like `react/jsx-runtime`.

2. **File check.** Try the candidate path exactly; if that fails, append each extension in `resolve.extensions` (default roughly `['.js', '.json', '.wasm']`) in order and retry. Order matters: if both `format.ts` and `format.js` exist and `.ts` is listed first, TypeScript wins. Missing your file's extension from this list is the single most common Level-4 "Module not found" — the fix is adding `.ts`/`.tsx` (before `.js`).

3. **Directory check.** If the candidate is a directory, webpack first checks for `package.json` and reads fields in the order given by `resolve.mainFields` (browser targets typically prefer `['browser', 'module', 'main']`) — first field present wins. If no `package.json` or no matching field, it falls back to `resolve.mainFiles` (default `['index']`) tried against `resolve.extensions`.

4. **node_modules walk-up (bare specifiers only).** Webpack walks *up* from the importing file's directory, checking `node_modules/<package>` at each level up to the filesystem root — this is what makes monorepos and nested installs work. `resolve.modules` (default `['node_modules']`) controls which directory names get this treatment; adding `src` here lets bare imports resolve against your source tree, but this is "magical" compared to explicit aliases and generally discouraged.

5. **The `exports` field.** Once the package directory is found, modern packages define `exports` in `package.json` — a map from public subpaths to files, keyed further by **condition names** (`import`, `require`, `browser`, `node`, `types`, etc.) matched against `resolve.conditionNames`. Crucially, `exports` acts as an **allowlist**: if a subpath isn't listed, webpack refuses to resolve it even if the file physically exists on disk — this is deliberate package encapsulation, not a bug to work around with hacks.

`resolve.symlinks` (default `true`) resolves symlinks to their real path before resolution begins; in monorepos using `npm link`/workspaces this can cause the same package (e.g., React) to resolve to two different real paths depending on which symlink chain you followed, causing subtle "two copies of React" bugs — fixed either by an explicit alias forcing all imports to one physical copy, or by `resolve.symlinks: false` if your workspace manager already dedupes.

TypeScript's own `paths` (in `tsconfig.json`) is a completely separate system from `resolve.alias` — `tsc` type-checks using its resolver, webpack bundles using its own. If `tsc` compiles clean but webpack says "Module not found," this mismatch is almost always why. Bridge them either by manually mirroring every entry in both files, or with `tsconfig-paths-webpack-plugin`, which reads `tsconfig.json` and registers the paths as webpack aliases automatically.

**Prove it:** Diagnose and fix a real `Module not found` chain — add an alias to eliminate `../../../` import noise, set `resolve.extensions` so `.ts`/`.tsx` imports work without explicit extensions, and trace by hand how webpack resolves one bare-package import through `node_modules` and the package's `exports` field.

---

## Level 5 · Plugins and the Build Lifecycle (Tapable Hooks)

**Capability:** Explain the loader/plugin distinction from first principles. Know the Compiler vs Compilation objects, the Tapable hook system, and write a working custom plugin.

**Concept cluster:** Compiler vs Compilation, Tapable (`SyncHook`, `AsyncSeriesHook`, `AsyncParallelHook`), `tap`/`tapAsync`/`tapPromise`, key lifecycle hooks (`compilation`, `emit`, `afterEmit`, `done`, `processAssets`), the plugin contract (`apply(compiler)`), `HtmlWebpackPlugin`, `MiniCssExtractPlugin`, `DefinePlugin`.

**Teaching**

Two objects come to life when webpack runs. The **Compiler** is the long-lived orchestrator, created once per webpack process — it represents your entire configured environment and persists across rebuilds in watch mode. The **Compilation** is created fresh per build pass — it holds the current build's module graph, chunk graph, assets, errors, and warnings. Plugins register on the compiler once (via `apply`) but their callbacks usually receive and act on the current compilation.

Webpack's internal event system is **Tapable** — think of it as an intercom system for an assembly line. Hooks are named slots on the compiler/compilation; plugins subscribe with `.tap()` (synchronous), `.tapAsync()` (callback-style async), or `.tapPromise()` (promise-style async). Using `.tap()` for genuinely async work is a real pitfall: webpack moves on without waiting, and your side effects silently never complete or race.

Load-bearing hooks worth knowing by name: on the **compiler**, `compilation` (fired when a new compilation starts — most plugins inject themselves here), `emit` (assets are about to be written — the last moment to modify output via the older API), `afterEmit` (assets are on disk — safe for read-only side effects like logging), and `done` (stats are ready, everything complete). On the **compilation**, `processAssets` is the modern, stage-aware recommended hook for generating or transforming output assets (with `Compilation.PROCESS_ASSETS_STAGE_*` constants controlling ordering).

The plugin contract is minimal: any class or object with an `apply(compiler)` method. Webpack calls `apply` once at registration; from there, all the real work happens inside `.tap()` callbacks fired at the right lifecycle moment. A ten-line custom plugin — tap `afterEmit`, iterate `compilation.assets`, log filenames and sizes — is real, working code, not a toy; it's the same mechanism `HtmlWebpackPlugin` uses internally.

Now the loader/plugin boundary can be stated precisely: **loaders operate at the module level** (single file's source, during the build-module phase, no visibility into the rest of the graph); **plugins operate at the compilation level** (whole module/chunk graph, can generate new files from scratch, merge chunks, inject HTML, set global constants).

Three essential plugins, understood mechanically rather than as incantations:

- **`HtmlWebpackPlugin`** generates an HTML file and auto-injects `<script>`/`<link>` tags for whatever was actually emitted — critical once filenames are hashed (Level 8), since hand-maintained HTML referencing a fixed bundle name breaks the moment the hash changes. It supports EJS templating (`<%= htmlWebpackPlugin.options.title %>`) so you keep a template for static parts and let the plugin handle the dynamic asset references.
- **`MiniCssExtractPlugin`** writes CSS to real `.css` files instead of injecting `<style>` tags at runtime (which `style-loader` does). It requires **both** a loader entry (`MiniCssExtractPlugin.loader`, replacing `style-loader` in `use`) and a plugin entry (`new MiniCssExtractPlugin(...)` in `plugins`) — forgetting either half means either no CSS extraction happens at all, or the extracted CSS has nowhere to be written. `style-loader` and `MiniCssExtractPlugin.loader` cannot both handle the same rule; the standard pattern is `style-loader` in dev (faster, HMR-friendly), `MiniCssExtractPlugin.loader` in production.
- **`DefinePlugin`** does compile-time textual substitution — `process.env.NODE_ENV` doesn't exist as a runtime object in a browser bundle, so webpack literally replaces every occurrence of that identifier string with a literal value before minification, letting Terser then dead-strip unreachable branches like `if ("production" === "production")`. Values must be `JSON.stringify`'d: writing the bare string `'production'` (no `JSON.stringify`) substitutes the *identifier* `production` into your code, causing a `ReferenceError`. Setting `mode: 'production'` already runs `DefinePlugin` internally for `NODE_ENV`; you still add your own `DefinePlugin` calls for custom constants like feature flags or API URLs.

Nearly everything webpack does internally — asset processing, chunk splitting, minification — is itself implemented as a plugin tapping its own hooks. This is why webpack is so extensible: you're using the same extension mechanism the core team uses.

**Prove it:** Replace a hand-maintained `index.html` and inline env handling with `HtmlWebpackPlugin` auto-injecting bundles, `MiniCssExtractPlugin` emitting a real `.css` file, and `DefinePlugin` baking in an environment flag — then write a ten-line custom plugin that taps a compilation hook and logs every emitted asset.

---

## Level 6 · Code Splitting, Chunks, and Dynamic Imports

**Capability:** Explain all three splitting mechanisms, know the three chunk types, and use magic comments correctly.

**Concept cluster:** chunk types (entry, async, runtime), dynamic `import()`, multiple entry points, `SplitChunksPlugin`/`optimization.splitChunks`/`cacheGroups`, magic comments (`webpackChunkName`, `webpackPrefetch`, `webpackPreload`, `webpackMode`), route-based vs vendor splitting, `optimization.runtimeChunk`.

**Teaching**

A single bundle containing every route's code regardless of what the user actually visits wastes bandwidth and delays interactivity. Webpack gives you three tools, and knowing which to reach for is the actual skill.

**Multiple entry points** are coarse and manual — genuinely separate build graphs (e.g., `app` and `admin`), best for multi-page apps where pages share almost nothing. If both entries import `lodash`, it duplicates in both unless you also add `splitChunks`.

**Dynamic `import()`** is the primary lever and the one you'll use constantly. It's a TC39 language feature, not webpack-specific — `import('./HeavyChart')` returns a Promise resolving to the module namespace object. When webpack's parser sees it, it pulls every module reachable from that import into a new **async chunk** file, replaces the call site with `__webpack_require__.e(chunkId)` (webpack's chunk loader, which injects a `<script>` tag and returns a Promise), and chains your `.then()`/`await` onto that. The module doesn't exist on the network until the line actually executes. A common mistake: forgetting `await`/`.then()` leaves you holding the Promise object itself, not the module — calling a method on it throws. Another: passing a *variable* expression like `` import(`./routes/${name}`) `` still works, but webpack creates a "context module" bundling every file matching the pattern into one (or, with `webpackMode: "lazy"`, one-per-match) chunk — narrow the expression and use magic comments if you want clean per-route chunks.

**`SplitChunksPlugin`** (`optimization.splitChunks`) runs after the initial chunk graph exists and extracts modules that appear in *multiple* chunks into a shared chunk, avoiding duplication — the canonical use is a `vendors` cache group matching `node_modules` so third-party code (which changes rarely) gets isolated for long-lived caching. A sharp default-behavior pitfall: `splitChunks.chunks` defaults to `'async'`, meaning it only splits async chunks — shared code imported *statically* into two separate entry points won't be extracted unless you set `chunks: 'all'`.

**Magic comments** are webpack-specific annotations parsed out of the `import()` string argument: `webpackChunkName: "name"` gives the async chunk a readable filename instead of an opaque numeric ID; `webpackPrefetch: true` emits `<link rel="prefetch">` (low-priority hint, fetched during browser idle time, for something the user will *probably* need soon — e.g. the next likely route); `webpackPreload: true` emits `<link rel="preload">` (high-priority, fetched in parallel with the current chunk, for something the *current* render genuinely needs immediately). Confusing the two is a real performance foot-gun — overusing preload just re-creates the "download everything up front" problem splitting was meant to solve.

The three **chunk types**: **entry chunks** come directly from your `entry` config and load immediately; **async chunks** come from dynamic imports and load on demand; the **runtime chunk** is webpack's own bootstrap — the module registry, `__webpack_require__`, and the chunk-loading protocol (including the manifest mapping chunk names to their current hashed filenames). By default the runtime is embedded in your entry chunk, which creates a caching problem addressed properly in Level 8: `optimization.runtimeChunk: 'single'` extracts it into its own tiny file so the runtime's inevitable churn (it changes whenever *any* chunk's filename changes) doesn't invalidate the cache for your actual application or vendor code.

When you convert a synchronous import to a dynamic one, there's now a real time window between "user triggered this" and "chunk loaded" — always add a loading state (spinner, disabled button) for that window; never ship a dynamic import without one.

**Prove it:** Take an app that ships everything in one bundle and split it: lazy-load a heavy route or modal with dynamic `import()`, extract shared vendor code via `splitChunks`, name the chunks with magic comments, and confirm in the network panel that the heavy code only loads on demand.

---

## Level 7 · Tree-Shaking and the sideEffects Contract

**Capability:** Explain tree-shaking end-to-end including why it silently fails, and correctly configure the `sideEffects` field.

**Concept cluster:** static ESM vs dynamic CommonJS, `usedExports`, the Terser handoff, `sideEffects` field (boolean and array forms), barrel files, the full elimination-requirement chain, dual CJS/ESM packages.

**Teaching**

Tree-shaking drops exports that are imported nowhere in the final graph — but this only works because ESM `import`/`export` is *static by design*: the spec forbids computed top-level import paths, so webpack can parse `import { formatDate } from './utils'` without executing anything and record exactly which bindings are used, building a used-exports set across the whole graph. CommonJS `require()` is fundamentally *dynamic* — `require('./utils')[condition ? 'a' : 'b']` cannot be resolved without running the code, so webpack must conservatively assume everything from a CJS module is live. This is why a library shipped only as CJS, or your own ESM source pushed through a transpiler configured to output CJS, kills tree-shaking outright.

The elimination happens in **two separate steps**, and missing either one is the single most common "tree-shaking isn't working" support ticket. Step one: with `optimization.usedExports: true` (default in `mode: 'production'`), webpack *annotates* each export as used or unused — unused ones get a comment like `/* unused harmony export formatPhone */` in the intermediate output. Step two: the **minifier** (Terser, by default in production) reads those annotations and physically deletes the dead code during minification. If you build with `optimization.minimize: false` to inspect intermediate output, you will see the dead function's body still sitting there next to its "unused" comment — that is *correct*, not broken; it proves marking worked and confirms deletion is minification's job, not webpack's own.

Even when an export is provably unused, webpack cannot drop the *entire file* it lives in unless it also knows the file has no import-time side effects — global mutations, prototype patches, CSS injection, `window.x = true` at module scope. The `sideEffects` field in `package.json` is the author's (or your own) contract to the bundler about this: `"sideEffects": false` declares every file in the package pure, safe to drop entirely if none of its exports are consumed; an array of globs (`["*.css", "./src/polyfills.js"]`) whitelists specific files that *do* have side effects and must always be kept. Get the array wrong — omit a file that genuinely mutates global state — and webpack will delete code you actually needed, a subtler and nastier bug than dead code surviving. CSS imports are the canonical side-effect exception: `import './theme.css'` has no consumed export, so a package-wide `sideEffects: false` will delete the stylesheet entirely unless CSS globs are explicitly whitelisted.

**Re-export barrel files** are the classic real-world tree-shaking killer. A library `index.js` that does `export { a } from './a'; export { b } from './b'; ...` forces webpack to prove every re-export is safe to drop — and without a correct `sideEffects` declaration on that library, it can't, so importing one function pulls in the whole barrel. The fix for your own code is either avoiding large barrels or declaring `sideEffects: false`/correct array; for third-party libraries, importing from a specific submodule path (`my-library/src/formatDate` instead of `my-library`) bypasses the barrel entirely if the library ships individual files.

The full chain that must hold, end to end, for one dead export to actually disappear: source written as ESM → webpack still sees ESM at bundle time (not converted to CJS by Babel's `@babel/preset-env` unless you set `modules: false`, or by TypeScript's `tsconfig.json` unless `module` is `ESNext`/similar) → `usedExports: true` → the minifier actually runs → `sideEffects` is correctly declared → no barrel obstruction. Break any one link and dead code ships. Modern dual-published libraries solve the CJS-for-Node/ESM-for-bundlers tension via the `exports` field's `import`/`require` condition names (Level 4) — webpack resolves the `import` condition and gets a tree-shakeable ESM build.

**Prove it:** Demonstrate tree-shaking working and then failing — build a util module where one unused export is dropped, then break it by routing through a CommonJS transpile or a mislabeled `sideEffects`, inspect the output to confirm the dead code survived, and fix it by correcting the `sideEffects` declaration and module format.

---

## Level 8 · Caching, Hashing, and Long-Term Cacheability

**Capability:** Architect an output strategy for maximum browser/CDN cache reuse without stale-cache bugs, and prove correctness after a single-file change.

**Concept cluster:** `[hash]`/`[chunkhash]`/`[contenthash]`, `optimization.moduleIds: 'deterministic'` and `optimization.chunkIds: 'deterministic'`, `optimization.runtimeChunk` as cache-poison quarantine, `cache: { type: 'filesystem' }` and `buildDependencies`.

**Teaching**

A CDN caches by URL. If your file is always named `main.js`, updates never get served without manual cache-busting tricks. The fix is content-based fingerprinting baked into the filename itself, so the URL *is* the version: when content changes, the hash changes, the filename changes, and the CDN naturally cache-misses only on what actually changed — everyone else worldwide keeps serving the old, still-valid file from cache.

Three hash tokens exist and only one is usually correct. **`[hash]`** (or `[fullhash]`) hashes the *entire compilation* — every output file shares one value, so changing anything busts everything. This is the "chaotic librarian who renumbers every book when one new book arrives" failure mode; essentially never right for production. **`[chunkhash]`** hashes a specific chunk including whatever's embedded in it — better, but the webpack runtime bootstrap is typically embedded in chunks, and the runtime changes whenever *any* chunk's filename changes (because it carries the manifest mapping chunk names to filenames), so a vendor chunk using `[chunkhash]` can still change hash despite zero vendor code changing. **`[contenthash]`** hashes only the module content the chunk contains, computed *after* the runtime has been extracted separately — this is the one immune to that runtime-churn poisoning, and it's the correct default for both JS and CSS (`MiniCssExtractPlugin` uses it the same way) in production.

Module and chunk **IDs** are a second, less obvious source of cache poisoning. Historically, IDs were assigned by discovery order — small integers handed out as webpack encounters modules. Add one new import anywhere and every module discovered afterward can get a new ID, which changes the bundle bytes for chunks that reference those IDs, which changes their hash, even though their actual logic didn't change. `optimization.moduleIds: 'deterministic'` and `optimization.chunkIds: 'deterministic'` fix this by deriving each ID from a stable hash of the module's own relative path rather than discovery order — adding a dependency anywhere else in the tree no longer ripples. (Development typically prefers `'named'` instead — longer but human-readable for debugging.)

The runtime chunk is the third and most important piece to quarantine. It contains the module registry, `__webpack_require__`, and — critically — the chunk manifest (chunk name → current hashed filename). Every build that changes *any* chunk's filename also changes this manifest, which changes the runtime's own bytes and hash. If the runtime is embedded in your vendor bundle (webpack's default unless configured otherwise), your vendor chunk's hash changes on nearly every build regardless of whether vendor code changed at all. `optimization.runtimeChunk: 'single'` extracts the runtime into its own dedicated tiny file — it will churn every build (that's fine, it's a few KB), while your actual app and vendor chunks now hold genuinely stable hashes tied only to their own content.

The causal chain worth memorizing: a source file changes → that module's chunk content hash changes → that chunk's filename changes → the runtime's manifest changes → the runtime chunk's own hash and filename change. Everything else — unrelated app chunks, the vendor chunk, CSS files — keeps its exact filename, and the CDN cache for all of it survives untouched. This is the provable end state: edit one non-vendor source file, rebuild, and only that chunk's filename plus the runtime's filename should differ; vendor and unrelated chunks must be byte-identical filenames to before.

Separate from all of this is webpack 5's **filesystem build cache** (`cache: { type: 'filesystem' }`) — this is a *build-time* concept, not browser caching, and the two systems never interact. It serializes the compilation graph to disk (by default `node_modules/.cache/webpack`) so the next run can skip re-parsing and re-transforming unchanged modules, giving dramatically faster warm rebuilds both locally and in CI (if the cache directory is restored between CI runs). The cache key already includes the webpack version and a hash of your config object, so version/config changes auto-invalidate — but files your config *reads at load time* (a `.env` file passed into `DefinePlugin`, say) are invisible to that automatic tracking unless you list them in `cache.buildDependencies`, alongside the near-universal `config: [__filename]` entry that busts the cache whenever the config file itself changes.

One more real pitfall: `[contenthash]` breaks HMR's module-URL stability, so it should only be enabled for `mode: 'production'` — development builds should use plain `[name].js`.

**Prove it:** Set up content-hashed filenames, pin deterministic chunk/module IDs, and extract the runtime chunk — then prove correctness: change one source module, rebuild, and show that only that chunk's hash changed while vendor and unrelated chunk hashes stayed identical.

---

## Level 9 · Dev Server, HMR, and Source Maps

**Capability:** Understand the full development inner loop — memory-served dev server, the HMR protocol mechanically, why React needs Fast Refresh specifically, and how to choose a `devtool` setting deliberately for dev vs production.

**Concept cluster:** `webpack-dev-server` (memory-served, WebSocket-notified), `devServer.proxy`, HMR protocol (`module.hot.accept`, acceptance boundary, HMR fallback), React Fast Refresh, the `devtool` spectrum (`eval` → `source-map`, `cheap`/`module`/`hidden`/`nosources` qualifiers).

**Teaching**

`webpack-dev-server` wraps webpack's watch mode inside an HTTP server, but the essential difference from `webpack --watch` plus serving `dist/` yourself is that it **never writes to disk** — compiled assets live in memory via `webpack-dev-middleware`, which is faster because it skips the filesystem round-trip on every rebuild. A WebSocket connection to the browser carries rebuild *notifications only* (`hash`, `ok`, `errors` messages) — the actual patch payloads are fetched over plain HTTP, not pushed over the socket.

**HMR is a protocol, not a vague feature.** After a rebuild: webpack generates a manifest (`[hash].hot-update.json` — which modules changed) and one or more patch files (`[hash].[chunkId].hot-update.js` — the new module factory functions). The browser's HMR runtime fetches both, then walks *up* the module dependency graph from the changed module looking for the nearest ancestor that called `module.hot.accept()` — that ancestor is the **acceptance boundary**. It installs the new factory functions into the module registry, then fires the accept callback so application code can react (e.g., `require()` the fresh version and re-render). If the walk reaches the root with no acceptance boundary found, HMR gives up silently and performs a **full page reload** — you'll see a flash but no error message, which is a common source of "HMR just isn't working" confusion when really no module ever called `accept`.

Raw `module.hot.accept` is not sufficient for React specifically, because of component state. If HMR naively swaps in a new component function, React sees an unmount/remount and destroys the fiber tree — all `useState` is gone, barely better than a full reload. **React Fast Refresh** solves this differently: it uses React's internal APIs to re-register the new component definitions *without* unmounting the tree, then force-renders using the *existing* component instances, preserving state. It only resets state when the hook shape genuinely changed in an unsafe way (added/removed/reordered `useState`/`useReducer` calls) — that reset is correct behavior, not a bug. Fast Refresh requires **two** pieces working together: `react-refresh/babel` (a Babel plugin instrumenting components at compile time) and `@pmmmwh/react-refresh-webpack-plugin` (the webpack plugin wiring the runtime into HMR) — either alone does nothing. Every other framework has its own equivalent (`vue-loader`, `svelte-hmr`); always reach for the framework's official plugin rather than hand-writing `module.hot.accept` inside component files. Also always guard manual `module.hot.accept()` calls with `if (module.hot)`, since `module.hot` is `undefined` in production builds — an unguarded call throws at runtime.

`devServer.proxy` solves the CORS pain of a dev server on one port and a backend API on another: it forwards matching request paths (e.g. `/api`) to the backend under the hood (via `http-proxy-middleware`), so the browser sees everything as same-origin. `changeOrigin: true` rewrites the `Host` header to match the target, which matters if your backend validates that header.

**Source maps** are a completely separate concern controlled by the single `devtool` option, whose string value composably encodes three independent axes: type (`eval`/`source-map`/etc.), granularity (full line+column vs `cheap` = line-only), and attachment (separate `.map` file vs `inline` data URL vs `eval`-wrapped). The archetypes worth knowing cold: **`eval`** is fastest (no real map, just a `sourceURL` comment — column info wrong, no original source shown) and useful only as a speed baseline. **`eval-cheap-module-source-map`** is the recommended development sweet spot — `cheap` drops column accuracy (fine for 95% of debugging), `module` ensures the map points to your *pre-loader* source (real TypeScript/JSX, not Babel output — omitting `module` is a real pitfall that leaves you staring at transpiled code in DevTools), and `eval` keeps rebuilds fast. **`source-map`** generates a full-fidelity separate `.map` file — slow to generate, appropriate when full accuracy matters more than speed. **`hidden-source-map`** is the production gold standard: it generates the `.map` file but omits the `//# sourceMappingURL=` comment, so browsers never auto-load it (end users see only minified output in DevTools) while you can still upload the map to an error tracker like Sentry for real stack traces. **`nosources-source-map`** includes filenames/line numbers but not source content — readable stack traces without letting an attacker reconstruct your source from a leaked map. Shipping plain `source-map` to production (with the sourceMappingURL comment intact and the map file publicly hosted) is a real, embarrassing leak — original source becomes visible in any visitor's DevTools.

The rebuild-speed intuition: `eval`-based variants skip most of the generation cost because the browser's own JS engine resolves the `sourceURL` heuristic itself, which is why they're dramatically faster to rebuild than `source-map` variants — appropriate for the tight inner development loop, inappropriate for a one-time production build where you can afford to spend the time.

**Prove it:** Stand up a dev server with API proxying and working HMR that preserves component state on edit (not a full reload), then choose and justify a `devtool` setting for development and a different one for production, explaining the rebuild-speed and source-exposure tradeoff behind each choice.

---

## Level 10 · Module Federation, Bundle Analysis, and Choosing Your Tool

**Capability:** Design a Module Federation host/remote architecture with correct shared-dependency negotiation. Read bundle analyzer output and stats to attribute size/time to root causes. Make and defend a webpack-vs-alternatives tool decision with real criteria.

**Concept cluster:** Module Federation (host/remote, `remoteEntry.js`, shared scope, singleton negotiation, eager vs lazy sharing), `webpack-bundle-analyzer` and `stats.json`, build-time performance levers, the build-tool landscape (esbuild, Vite, Rollup, Turbopack), `performance.hints` budgets.

**Teaching**

**Module Federation**, built into webpack 5, lets independently deployed webpack builds share code *at runtime* instead of at build time. A **remote** exposes named modules via `ModuleFederationPlugin`'s `exposes` config and emits a manifest file (conventionally `remoteEntry.js`) describing what it exposes and which shared dependencies it already loaded. A **host** declares that remote under `remotes` (syntax: `localAlias: 'remoteName@url'`) and can then `import('remote/Button')` as if it were a local dynamic import — same `__webpack_require__` machinery as Level 6's dynamic imports, extended across a network/deployment boundary.

The mechanism that makes this safe rather than chaotic is the **shared scope**: a runtime singleton object holding version-negotiated module instances. Both host and remote declare `shared: { react: { singleton: true, requiredVersion: ... } }`; at runtime the Federation runtime picks the highest version satisfying every constraint and places one instance in the shared scope for everyone to use. `singleton: true` is essential for React and anything context-based, because two physical copies of React means two separate hook-state systems — a classic "Invalid hook call" symptom, diagnosable in the browser console via `window.__webpack_share_scopes__.default.react` showing two version entries. Without `singleton: true`, incompatible versions can both load silently.

**Eager vs lazy sharing** matters for bundle size: by default shared modules are lazy (populated after an async boundary), but `eager: true` includes the module in the initial chunk, removing the async-boundary requirement at the cost of size. The convention is `eager: true` only on the **host** (which owns the page and needs React ready before anything else) and `eager: false` on remotes (which delegate to the host's already-loaded copy) — setting `eager: true` on *both* sides defeats the size benefit of sharing at all, since both bundles then pay for their own copy even though the runtime contract still resolves to one winner. A related structural requirement: Federation needs an async boundary before any shared module executes, which is why the standard pattern splits `index.js` (a bare `import('./bootstrap')`) from `bootstrap.js` (the real entry, which imports React etc.) — skipping this produces a "Shared module is not available for eager consumption" runtime error. In production, `output.publicPath: 'auto'` (rather than a hardcoded `http://localhost:3001/`) lets a remote's URL be inferred from wherever it's actually deployed.

**`webpack-bundle-analyzer`** reads the `stats.json` object webpack can emit (`--profile --json` or `stats: { all: true }` in config) and renders an interactive treemap where rectangle area is proportional to a module's size. Reading it methodically means asking, in order: what's the single biggest rectangle, and is that expected? Are there duplicate rectangles for the same package at different node_modules paths (a real duplication, not shared)? Is anything sitting in the *initial* chunk that should have been lazy (an accidental static import defeating your Level-6 splitting)? Are locale bundles or similar heavy transitive dependencies present when you only need one locale? A genuinely important nuance: the analyzer toggles between **parsed** size (what the browser must parse/JIT — relevant to execution time on weak devices) and **gzipped** size (what travels over the wire — relevant to load time and Lighthouse); a large parsed-size win can be a much smaller real-world win if the code compressed well, so check both before declaring victory.

Build-*time* performance has separate levers from build-*output* size: webpack's in-memory module graph cache plus the Level-8 filesystem cache speed up rebuilds; `thread-loader` parallelizes expensive per-file work like `babel-loader` across worker threads; `SpeedMeasurePlugin` wraps your config and reports per-loader/per-plugin timing so you can find the actual slowest step rather than guessing. `performance.hints` (with `maxAssetSize`/`maxEntrypointSize`) lets you set size budgets that warn or error in CI, catching bundle-bloat regressions before they ship.

The **repeatable optimization loop** this whole level trains: measure (analyzer + stats) → identify the actual root cause (not the first plausible guess) → apply one targeted fix (split a heavy vendor into its own cache group, switch a monolithic `import _ from 'lodash'` to a cherry-picked `import debounce from 'lodash/debounce'`, add `singleton: true` to fix a duplicated Federation shared dep) → re-measure and record the before/after numbers as your "optimization receipt."

Finally, the strategic tool-selection judgment. **esbuild** (Go-based) is 10–100x faster than webpack for straight transpile-and-bundle, at the cost of plugin extensibility, limited code-splitting, and no Module Federation — its real role in the ecosystem is as an *engine* inside other tools. **Vite** isn't really a bundler itself: in development it serves native ES modules directly (esbuild only for transforms, no bundle step at all — hence near-instant dev-server startup regardless of app size), but in *production* it uses Rollup, inheriting Rollup's clean tree-shaking. It has no first-class Module Federation (a community plugin exists — verify maturity before betting production on it). **Rollup** is the bundler webpack's own library-output quality aspires to — excellent ESM/CJS output and tree-shaking, the right default for publishing a library, but missing webpack's full application feature set (complex splitting, Federation, HMR). **Turbopack** (Rust, Vercel) is webpack's spiritual successor and the default Next.js dev bundler as of recent releases, but wasn't yet stable for arbitrary configs at last check — worth watching, not yet a default recommendation. The honest framing is never "webpack is old, migrate" — it's a genuine tradeoff table: does the project need Module Federation (webpack-native, still weak elsewhere)? Is dev-server startup time the actual bottleneck (Vite wins clearly)? How many custom loaders exist with no equivalent elsewhere (a real, inventoriable migration cost — `grep -r "rule\|loader" webpack.config.js` before ever committing to a migration)? A one-page decision memo with a weighted criteria table (Module Federation support, dev-server speed, build-output quality, ecosystem depth, migration cost, team familiarity) backed by real measured numbers is what separates operating a build from owning it.

**Prove it:** Profile a slow, bloated production build with the analyzer and stats, land a measured optimization (split a heavy dependency or fix a duplicated shared lib), stand up a minimal host/remote Module Federation pair sharing a singleton dependency, and write a one-page decision memo recommending webpack-stay vs migrate-to-Vite for a given project with explicit reasoning.

---

## Glossary

**Asset** — Any file webpack processes and emits: JS, CSS, images, fonts, JSON, WASM.

**Asset Modules** — Built-in webpack 5 mechanism (`asset/resource`, `asset/inline`, `asset/source`, `asset`) replacing `url-loader`/`file-loader`/`raw-loader`, no install required.

**Babel-loader** — Pipes JS files through Babel for syntax transpilation (JSX, TS via preset, modern syntax → older targets).

**Bare Specifier** — An import path that's neither relative nor absolute (`import React from 'react'`); triggers `node_modules` resolution.

**Barrel File** — An `index.js` re-exporting multiple sibling modules; can defeat tree-shaking without a correct `sideEffects` declaration.

**Bundle** — The final output file(s) webpack emits after resolving, transforming, and concatenating modules.

**Cache Invalidation** — Detecting that a cached result is stale and must be recomputed; for the filesystem build cache, tied to config/content hashes and `buildDependencies`, not time.

**Chunk** — A discrete unit of build output. Entry chunks (from `entry`), async chunks (from dynamic `import()`), runtime chunk (bootstrap).

**Chunkhash** — Hash of a specific chunk's serialized content including any embedded runtime; superseded by `contenthash` for isolation from runtime churn.

**Code Splitting** — Dividing the app into multiple chunks so only needed code loads initially; three mechanisms: multiple entries, `SplitChunksPlugin`, dynamic `import()`.

**Compilation** — The object representing one build pass: module graph, dependency graph, chunk graph, emitted assets for that pass.

**Compiler** — The long-lived top-level webpack object created from config; manages the overall build lifecycle across (possibly many) compilations.

**Contenthash** — Hash computed from a chunk's actual module content only, independent of the runtime; correct choice for long-term caching of JS and CSS.

**CSS-loader** — Interprets `@import`/`url()` in CSS, returns CSS as a JS string; does not inject into the DOM.

**Dead-code Elimination** — Removing proven-unreachable/unused code; requires both `usedExports` marking and minifier deletion.

**DefinePlugin** — Built-in plugin doing compile-time textual substitution (e.g., `process.env.NODE_ENV`); values must be `JSON.stringify`'d.

**Dependency Graph** — The directed graph webpack builds by following every import from the entry point; determines bundle contents and evaluation order.

**Deterministic ModuleIds** — `optimization.moduleIds: 'deterministic'`; stable content-derived IDs instead of order-sensitive sequential ones.

**Devtool** — The config key controlling source map generation; a composable string (`eval`, `cheap`, `module`, `inline`, `hidden`, `nosources`, `source-map`).

**Dynamic Import** — `import()` expression; a split point creating a separate async chunk fetched at runtime.

**Entry Point** — The module(s) where webpack starts building the dependency graph.

**esbuild** — Go-based bundler/minifier, extremely fast; used as an engine inside other tools (e.g., Vite's dev transforms).

**ESM vs CommonJS** — Static (`import`/`export`, tree-shakeable) vs dynamic (`require`/`module.exports`, opaque to static analysis) module systems.

**Exports Field** — `package.json` field mapping subpaths/condition names to files; acts as an allowlist, takes precedence over `main`/`module`.

**Hot Module Replacement (HMR)** — Dev-mode patching of running code without a full reload, via WebSocket notification + HTTP-fetched patch files + `module.hot.accept` boundaries.

**HtmlWebpackPlugin** — Generates HTML with auto-injected, correctly-hashed `<script>`/`<link>` tags.

**Lifecycle Hook** — A named Tapable event on Compiler/Compilation that plugins subscribe to.

**Loader** — A per-file transform function configured in `module.rules`; chains execute right-to-left.

**Long-term Caching** — Content-hashed filenames + stable chunk boundaries + isolated runtime + deterministic IDs, enabling far-future `Cache-Control` headers.

**Magic Comments** — `webpackChunkName`, `webpackPrefetch`, `webpackPreload`, `webpackMode` — inline annotations inside `import()` controlling chunk behavior.

**Mainfields** — `resolve.mainFields`; ordered list of `package.json` fields tried for a package's main entry.

**Micro-frontend** — Independently deployed frontend apps composed at runtime; Module Federation is webpack's mechanism for this.

**MiniCssExtractPlugin** — Extracts CSS into real files (loader + plugin required); preferred over `style-loader` in production.

**Mode** — `development`/`production`/`none`; toggles a large bundle of built-in optimization defaults.

**Module** — The fundamental graph unit; every processed file becomes one.

**Module Federation** — Webpack 5 feature letting separately built/deployed bundles share modules at runtime with negotiated shared dependencies.

**Module Resolution** — The algorithm converting an import string to an absolute file path (aliases → extensions → node_modules walk-up → exports field).

**module.hot.accept** — HMR API registering an acceptance boundary and optional update callback.

**module.rules** — Config array mapping `test` patterns to loaders/asset-module types.

**Node_modules Resolution** — Walking up the directory tree checking `node_modules/<package>` at each level for bare specifiers.

**Output** — Config describing where/how webpack writes emitted assets (`path`, `filename`, `chunkFilename`, `publicPath`, `clean`).

**Performance Budget** — `performance.maxAssetSize`/`maxEntrypointSize` config warning/erroring on size regressions.

**Persistent Filesystem Cache** — `cache: { type: 'filesystem' }`; serializes the build graph to disk between runs for faster incremental rebuilds.

**Plugin** — An object/class with `apply(compiler)` that taps Tapable hooks to act on the whole compilation.

**Prefetch / Preload** — `<link rel="prefetch">` (low-priority, likely-needed-soon) vs `<link rel="preload">` (high-priority, needed-now) resource hints via magic comments.

**Proxy** — `devServer.proxy`; forwards dev-server request paths to a backend, avoiding CORS.

**PublicPath** — The URL prefix the runtime prepends when constructing asset URLs; distinct from `output.path` (a filesystem location).

**React Fast Refresh** — React-specific HMR preserving component state; requires both a Babel plugin and a webpack plugin.

**Remote / Host (Module Federation)** — Remote exposes modules; host consumes them at runtime. An app can be both.

**Resolve.alias** — Maps import prefixes to absolute paths; checked before all other resolution steps.

**Resolve.extensions** — Ordered extension list tried when an import omits an extension.

**Resolve.modules** — Directories searched for bare-specifier packages (default `['node_modules']`).

**Rollup** — Library-focused bundler with excellent ESM output and tree-shaking; underlies Vite's production build.

**Runtime Chunk** — The extracted webpack bootstrap (module registry, `__webpack_require__`, chunk manifest); isolating it prevents its churn from poisoning other chunk hashes.

**Shared Dependencies (Module Federation)** — Modules in `ModuleFederationPlugin`'s `shared` field, version-negotiated to load once across federated apps.

**SideEffects** — `package.json` field declaring which files are safe to drop when unused (`false` = all; array = whitelist of exceptions).

**Singleton Dependency (Module Federation)** — A shared dependency configured `singleton: true`; only one instance may exist across the page.

**Source Map** — File/blob mapping compiled output positions back to original source, controlled via `devtool`.

**SplitChunksPlugin** — `optimization.splitChunks`; automatically extracts shared modules into separate chunks via `cacheGroups`.

**Stats** — Webpack's detailed post-build metadata object (modules, chunks, assets, timings, warnings) — the raw data behind bundle-analyzer.

**Style-loader** — Injects CSS (as a JS string from `css-loader`) into the DOM via `<style>` tags at runtime; dev-only, not for production.

**Tapable** — The hook/event-emitter library underlying webpack's plugin system (`SyncHook`, `AsyncSeriesHook`, `AsyncParallelHook`).

**Terser** — Production-mode JS minifier; physically removes dead code marked by tree-shaking's `usedExports` pass.

**Tree-shaking** — Static removal of unused ESM exports; requires static syntax, `usedExports`, minification, and correct `sideEffects`.

**UsedExports** — The optimization marking which exports are referenced anywhere in the bundle; the first (marking) phase of tree-shaking.

**Vendor Chunk** — A chunk isolating third-party `node_modules` code for independent, long-lived caching.

**Vite** — Native-ESM dev server (esbuild-powered) + Rollup production builds; fast dev startup, weaker Module Federation support than webpack.

**Webpack-bundle-analyzer** — Treemap visualization of bundle contents from webpack's stats output.

**Webpack-dev-server** — Memory-served dev HTTP server with HMR and proxy support; never writes to disk during development.
