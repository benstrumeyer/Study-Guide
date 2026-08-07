# Vite: From First Scaffold to Build Architecture — A Complete Mini-Course

Vite is a frontend build tool with two distinct jobs bolted onto one CLI: an **instant development server** that exploits native browser ES modules instead of bundling, and a **production bundler** — historically Rollup, now (as of Vite 8, March 2026) the Rust-based **Rolldown** paired with the Rust transformer **Oxc** — that produces optimized, cache-friendly output for deployment. Every confusing thing about Vite traces back to that one seam: dev mode serves source files unbundled and transforms on demand; build mode bundles everything because the constraints of a real network are totally different from localhost.

By the end of this lesson you will be able to: scaffold and run a project and explain why dev/build differ; explain exactly why the dev server is instant; control dependency pre-bundling; write conditional config and manage environment variables safely; handle every category of static asset and CSS; configure production bundling and code splitting; write a real plugin; master the HMR pipeline down to the WebSocket message; stand up SSR and ship a library from the same codebase; and reason like a build architect about the Environment API and a webpack-to-Vite migration.

**Note on versioning:** this lesson describes Vite 8 (shipped March 2026), which replaced esbuild (dev transforms, dependency pre-bundling) and Rollup (production bundling) with a unified Rust toolchain — **Rolldown** (bundler) + **Oxc** (transformer/minifier). Rolldown is designed to be API-compatible with Rollup's plugin interface, and a compatibility layer auto-converts old `rollupOptions`/`esbuildOptions` config. Because this toolchain was still settling through early-to-mid 2026, several exact option names below carry an explicit "verify against current docs" flag — treat those as the shape of the concept, not a guaranteed-frozen API surface.

## How to use this lesson

Read top to bottom — each level assumes the previous one. When you hit a "Prove it" line, actually do it if you have five minutes; the concepts compress much better once your hands have touched them. Ask me to go deeper on any concept, run through pitfalls again, or quiz you level by level — that's what the rest of this chat is for.

## The 10-Level Map

| Level | Tier | Capability |
|---|---|---|
| 1 | Beginner | Scaffold with `create-vite`, run `dev`/`build`/`preview`, explain why they differ |
| 2 | Beginner | Explain why the dev server is instant via native ESM and on-demand transform |
| 3 | Novice | Understand and control dependency pre-bundling and the `.vite` cache |
| 4 | Novice | Write conditional `vite.config`, manage modes and `.env` files, use the `VITE_` security boundary |
| 5 | Intermediate | Handle assets, CSS, query suffixes, and bulk imports correctly |
| 6 | Intermediate | Configure the production build, code splitting, and chunk strategy |
| 7 | Advanced | Write a Vite plugin using universal and Vite-only hooks |
| 8 | Advanced | Master the full HMR lifecycle and the `hotUpdate` hook |
| 9 | Expert | Run SSR in middleware mode and ship library-mode builds |
| 10 | Master | Architect multi-environment builds and migrate a webpack app to Vite |

---

## Level 1 — Scaffold and Run Your First Vite App

**Capability:** Run `npm create vite@latest`, pick a template, explain in one sentence why Vite exists, and know that `dev`/`build`/`preview` are three distinct modes.

**Cluster:** what Vite is and the two things it does; `create-vite` scaffolding and templates; dev server vs. production build as distinct modes; project anatomy (`index.html` as entry point, `src/`, `public/`); the three npm scripts; running and viewing the app.

### Teaching

The single mental model to nail here: **`dev` never produces a bundle at all.** It serves your source over HTTP and transforms files on demand. `build` bundles and minifies everything into a static artifact meant for a CDN. Think restaurant kitchen: during service, the chef cooks à la minute — fast, fresh, exactly what's ordered, nothing pre-made. That's `npm run dev`. At close, the same kitchen shifts to meal-prep mode for a catering van — every dish assembled, boxed, ready for a venue with no kitchen of its own. That's `npm run build`. `npm run preview` is the chef tasting the boxed meal to confirm it survived packaging — it serves the real `dist/` output locally so you can sanity-check before deploying.

`create-vite` is a *separate* npm package (not bundled inside `vite` itself) invoked via `npm create vite@latest`. It knows a long list of templates (`vanilla`, `vue`, `react`, `react-swc`, `svelte`, `solid`, `qwik`, each with a `-ts` variant) and generates the thinnest possible skeleton: no routing, no state management, no CSS framework, no test harness, just `src/`, `public/`, and a near-empty `vite.config.js`. Everything else is your call.

The other genuinely architectural choice: **`index.html` is the entry point, not a JS file.** Older bundlers (webpack, Parcel, classic Rollup) started from a JS entry and discovered HTML downstream. Vite inverts this — it reads `index.html`, finds `<script type="module" src="/src/main.jsx">`, and traces the module graph outward from there. This is why `dist/index.html` after a build has its script tags rewritten to hashed, bundled assets, while during dev the same file just proxies straight through to your source, transformed live.

The three scripts, and what actually runs:

| Script | Command | What happens |
|---|---|---|
| `dev` | `vite` | Starts the native-ESM dev server with HMR |
| `build` | `vite build` | Runs Rolldown, outputs to `dist/` |
| `preview` | `vite preview` | Serves `dist/` as a static site |

While `npm run dev` runs, Vite watches your files; on save it re-transforms only the changed module and pushes an update over WebSocket so the browser swaps it in place with no full reload and no lost state (assuming the module or a framework integration like `@vitejs/plugin-react` has registered an HMR boundary — full mechanics in Level 8).

Why does production bundle at all, when the dev server proves ESM works fine unbundled? Because a real network is not a loopback interface. Hundreds of individual HTTP requests for individual modules is slow over real latency; a small number of carefully split, heavily cacheable bundles is fast. The dev server doesn't have that constraint because it's talking to localhost at effectively zero latency — this is the seam the whole rest of the course keeps returning to.

**Prove it:** Scaffold with `npm create vite@latest`, pick a template, run `npm run dev` and see HMR live, then `npm run build` and `npm run preview` — and say aloud, in one sentence, why dev and build behave differently.

---

## Level 2 — Why the Dev Server Is Instant: Native ESM

**Capability:** Explain why old bundlers got slower as apps grew, and articulate *bundle-then-serve* vs. *serve-then-transform-on-demand* without hand-waving.

**Cluster:** why webpack-era tools got slow at scale; the native ES modules model; serving source over HTTP as ESM with zero upfront bundle; on-demand per-request transform of only requested modules; the difference between the two dev-server philosophies.

### Teaching

Picture a library with 50,000 books. A traditional bundler is a librarian who photocopies every book every morning before opening, staples the whole thing into one stack, and hands the entire stack to whoever wants just chapter three of one novel. Add more books, opening time grows. Vite is a librarian who opens the doors immediately and fetches exactly the one book a patron asks for, doing any quick edits needed (TypeScript → JS, JSX → JS) on the spot.

Mechanically: modern browsers natively understand `import`/`export` — the **ES Module (ESM)** spec, standardized in ES2015, supported since roughly 2018. A `<script type="module">` tag tells the browser to fetch that file, parse its imports, and fire off further requests recursively — the browser is its own dependency resolver, no bundler required. Vite sits between the browser and the filesystem: every file the browser requests hits Vite's HTTP server (a Connect-based middleware stack), runs through the plugin pipeline (`resolveId` → `load` → `transform`), and comes back as valid plain JavaScript. The browser never sees TypeScript or JSX, but Vite never touches a file that wasn't requested.

The crucial insight: this per-request pipeline runs **only for files the browser actually asks for**. If you have 300 components and the current route mounts 12, Vite transforms 12 — the other 288 are never touched. This is why adding 30 empty files to `src/` doesn't slow dev-server startup at all: nothing is crawled upfront.

Contrast with what webpack had to do at every cold start: read the entry file, recursively crawl every `require`/`import` reachable from it, run each through configured loaders, stitch everything into an in-memory bundle, write it to a virtual filesystem, *then* start the HTTP server. Steps 1–6 happen serially every time, and the crawl touches every module even if you only open one route — cost proportional to graph size. Vite's cold start skips the graph crawl entirely; the ceiling is "bind a port and load plugin config," milliseconds regardless of project size.

Vite historically used **esbuild** — a Go-based compiler, dramatically faster than Babel because it's native-compiled and parallelized — to do these per-request syntax transforms (stripping TypeScript types, compiling JSX) during dev. In Vite 8 this transform role moves to **Oxc**, the Rust transformer that underlies Rolldown. Either way: this is a *syntax transform*, not bundling. Bundling — combining many files into fewer files — is strictly the production-build job (Rolldown), never a dev-server job.

Native ESM couldn't power a dev server like this before ~2018 for two reasons: incomplete browser support, and the **request waterfall** problem — a deep import tree means many sequential round trips, tolerable at sub-millisecond localhost latency but unusable over a real network. That's exactly why Vite scopes the unbundled approach to *development only* and switches to a real bundler for `build`.

**Prove it:** Open DevTools Network tab on a running dev server, hard-refresh, and watch a waterfall of individual `.tsx`/`.js` requests stream in — each with the plain-JS response, TypeScript already stripped. Click into a lazy route and watch a brand-new module request appear only at that moment. Then explain why startup time doesn't grow with codebase size.

---

## Level 3 — Dependency Pre-Bundling and the Cache

**Capability:** Explain why `node_modules` is treated differently from your own source, and use `optimizeDeps` to fix a missing or mis-bundled dependency.

**Cluster:** why deps get different treatment than source; CommonJS-to-ESM conversion; collapsing packages with hundreds of internal modules to avoid a request waterfall; the pre-bundling step (Rolldown/Oxc in Vite 8) and the `node_modules/.vite` cache; `optimizeDeps.include`/`exclude`; cache invalidation and `--force`; reading the optimize log.

### Teaching

Restaurant kitchen again, but now the split is *within* the kitchen: **mise en place** (stocks, sauces prepped hours ahead because nobody wants to wait forty minutes mid-service) versus **à la minute** (cooked fresh per ticket). Your own source files are à la minute — that's Level 2. Your dependencies in `node_modules` are mise en place: prepped once at startup, cached to disk, never touched again until something invalidates the cache.

This split exists because `node_modules` has two structural problems native-ESM serving can't absorb:

1. **Format mismatch** — a large fraction of npm packages still ship CommonJS (`require`/`module.exports`), which browsers cannot execute at all.
2. **Request waterfalls from micro-modules** — even valid ESM packages sometimes split internals across hundreds of tiny files (`lodash-es` has 600+). Loading those directly would mean 600+ sequential HTTP requests to satisfy a single `import`.

**Pre-bundling** solves both in one pass: Vite does a lightweight *static scan* of your source (parsing import statements, not executing code) to find bare specifiers resolving into `node_modules`. For each discovered package it resolves the entry point, recursively bundles all internal sub-modules into one flat ESM file, wraps any CJS `require`/`module.exports` in an ESM adapter, and writes the result to `node_modules/.vite/deps/`. As of Vite 8 the engine doing this is **Rolldown** (previously esbuild); the on-disk output is served with `Cache-Control: max-age=31536000,immutable` headers, keyed by a content hash in the query string (`react.js?v=abc123`) — safe because the URL changes whenever the underlying content does.

The cache's brain is `_metadata.json` inside `node_modules/.vite/deps/`. Vite checks a hash derived from your lockfile, any patches, relevant `vite.config.js` fields, and `NODE_ENV` on every startup. Hash match → skip the optimizer entirely and serve straight from cache. Hash mismatch (e.g., you installed a new package, which changes the lockfile) → automatic re-bundle.

Your own source is **never** pre-bundled — the two worlds never cross (library mode and SSR bend this rule; that's Level 9 territory).

The auto-discovery heuristic isn't perfect, and `optimizeDeps.include`/`exclude` exist to correct it in both directions:

- **`include`** forces a package into pre-bundling even if Vite's static scan missed it — common when a dependency is imported dynamically inside a conditional or injected by a plugin, so the scanner never sees a static specifier. Symptom without the fix: the page mid-session suddenly does a full reload because Vite discovered the dep at runtime, optimized it on the fly, and had to reload to serve the now-cached version.
- **`exclude`** removes a package from pre-bundling — appropriate only for packages that are already lean, single-file, valid ESM. Excluding a CJS-only package breaks it outright, since the browser then receives raw `require()` calls it can't execute.

`--force` (as in `npx vite --force`) discards the disk cache and reruns the optimizer from scratch — useful when you suspect the cache is stale in a way the hash check didn't catch, or after manually editing a linked local package (packages linked via `npm link` or workspace symlinks resolving outside `node_modules` are, by default, *not* pre-bundled — they're treated like source, and you must explicitly `include` them if you want them treated as deps).

Vite 8 keeps `optimizeDeps.esbuildOptions` working by silently converting it to `optimizeDeps.rolldownOptions` under the hood — old config doesn't break, it's translated.

**Prove it:** Install a CommonJS-only package, start the dev server, watch the "Pre-bundling dependencies" log line and find the converted file in `node_modules/.vite/deps/`. Then deliberately `exclude` a lean ESM package, force-reoptimize, and watch the Network tab flip from one flattened file to many individual module requests.

---

## Level 4 — Config, Modes, and Environment Variables

**Capability:** Write a `vite.config.ts` with `defineConfig`, branch by `command`/`mode`, and prove that only `VITE_`-prefixed variables ever reach the browser bundle.

**Cluster:** `vite.config.js`/`.ts` and `defineConfig`; conditional config via the function form (`command`, `mode`); `root`, `base`, `publicDir`, `resolve.alias`; modes (`development`/`production`/custom) and `--mode`; `.env` loading order and the `VITE_` prefix rule; `import.meta.env` vs. `process.env`; `loadEnv`; static replacement via `define`.

### Teaching

The mental model here is a customs checkpoint. Everything in your `.env` files sits on the server side of a border. A variable without a `VITE_` stamp never crosses into the browser bundle — it's available to build-time tooling (your config, plugins, server-side logic) but that's it. A variable *with* the stamp gets baked into the bundle as a literal string and is reachable at runtime via `import.meta.env.VITE_YOUR_KEY`. This is a deliberate security boundary, not a naming convention — it's exactly the kind of guardrail that has historically prevented shipping database credentials into production JS.

**`vite.config.ts`** is discovered automatically at the project root (`.js`/`.ts`/`.mjs`/`.cjs`). It runs in Node, so full Node APIs are available. `defineConfig` is literally an identity function — its only job is giving your editor/TypeScript full type information; it has zero runtime effect.

The **function form** — `defineConfig(({ command, mode, isSsrBuild, isPreview }) => ({...}))` — is how you get conditional config. `command` is `'serve'` during `vite dev` and `'build'` during `vite build`. `mode` is the active mode string. This is also the *only* way to read env vars inside the config file itself, via the exported `loadEnv(mode, cwd, prefix)` helper — pass `''` as the prefix to get every variable, including un-prefixed secrets, for build-tooling use. You cannot reference `import.meta.env` inside `vite.config.ts` directly: `.env` files load *after* the config is first evaluated (because the config can change where they live, via `envDir`/`root`).

Key options you'll set constantly:
- **`root`** — the directory Vite treats as project root (defaults to wherever `vite.config` lives).
- **`base`** — public URL root for the built output (`/my-app/` for a subpath deploy, or a full CDN URL). Rewrites all asset references at build time.
- **`publicDir`** — files here (default `public/`) are copied verbatim into `dist/`, no hashing, no transform — bypass the module pipeline entirely.
- **`resolve.alias`** — maps import prefixes to filesystem paths (`{'@': path.resolve(__dirname, './src')}`), so `import Foo from '@/components/Foo'` resolves cleanly. Always use `path.resolve` — relative-string targets are not resolved against the config file location.
- **`define`** — compile-time *textual* string replacement, not a runtime lookup. `__APP_VERSION__: JSON.stringify('1.4.2')` gets substituted literally wherever the bare identifier appears in source, even inside dependencies (unlike `import.meta.env`, which only touches your app code).

**Modes** are a named slot controlling two things: which `.env.[mode]` files load, and what `import.meta.env.MODE` reports. Built-ins are `'development'` (from `vite dev`) and `'production'` (from `vite build`); you can define arbitrary custom modes (`staging`, `qa`) via `--mode <name>`.

**`.env` loading order**, later files winning on conflict:
1. `.env` (always)
2. `.env.local` (always; gitignored, machine-local secrets)
3. `.env.[mode]` (only for that mode)
4. `.env.[mode].local` (only for that mode; gitignored)

Shell env vars already set when you run `vite` always win over any `.env` file.

`import.meta.env` always carries `MODE`, `DEV`, `PROD`, `SSR`, and `BASE_URL`, plus any `VITE_`-prefixed vars. These are **statically replaced** at build time — the bundler finds literal references to `import.meta.env.PROD` and substitutes `true`/`false` directly, which is what makes `if (import.meta.env.DEV) {...}` blocks fully dead-code-eliminated in production. The flip side: because it's a textual substitution, **dynamic access does not work** — `import.meta.env[someVariable]` cannot be resolved; you must write out the full dotted path literally.

One genuine gotcha worth internalizing explicitly: **mode is decoupled from `DEV`/`PROD`.** Running `vite build --mode staging` still sets `PROD: true`, because `PROD`/`DEV` derive from `NODE_ENV`, which the *command* (`build` vs `dev`) controls, not `--mode`. If staging genuinely needs `PROD: false`, you must set `NODE_ENV=development` explicitly in `.env.staging`; otherwise branch your own logic on `import.meta.env.MODE === 'staging'`.

`process.env` is a Node concept, not polyfilled generally in Vite's browser bundle (except `process.env.NODE_ENV` specifically, shimmed for library compatibility). Use `import.meta.env` in browser code; `process.env` remains normal in config/server code.

**Prove it:** Write a `vite.config.ts` with a `resolve` alias and a custom mode, create `.env`/`.env.production`/`.env.staging`, expose a `VITE_`-prefixed var through `import.meta.env`, and grep the built `dist/` output to prove the non-prefixed secret never appears while the prefixed one does.

---

## Level 5 — Assets, CSS, and Static Handling

**Capability:** Correctly choose between `public/` and `import` for any given asset, and use the query-suffix system deliberately.

**Cluster:** importing assets as URLs; `public/` vs. imported assets and hashing; `assetsInlineLimit`; CSS out of the box (PostCSS, CSS Modules, preprocessors); `?url`/`?raw`/`?inline`/`?worker` suffixes; `import.meta.glob`; `new URL(..., import.meta.url)`.

### Teaching

Think of Vite as a smart mail sorter between your source and the browser. Anything that passes through via `import` gets opened, fingerprinted with a content hash, and routed through an optimized pipeline — `import logo from './logo.svg'` returns a resolved URL string that, in production, becomes `dist/assets/logo-<hash>.svg`. The hash is derived purely from file bytes: unchanged content → unchanged hash → the browser's long-lived cache entry stays valid; changed content → new hash → automatic cache-bust, no manual versioning needed.

**`public/`** (configurable via `publicDir`, default `public/`) is a pass-through tray: files here are copied verbatim to the root of `dist/`, no hashing, no transform, referenced by root-absolute string paths like `"/favicon.ico"`. The critical rule: **never `import` a file from `public/`** — that routes it through the asset pipeline and produces a wrong or duplicated path. Use `public/` only for things that must keep an exact, stable filename (`robots.txt`, `favicon.ico`, files linked from outside the app entirely).

Very small imported assets get **inlined** as base64 data URLs below the `build.assetsInlineLimit` byte threshold, avoiding a separate network request for something tiny; `?inline`/`?no-inline` override this per-import regardless of size.

The **query-suffix system** is an escape hatch — a sticky note saying "don't do the default thing for this one import":
- **`?url`** — force resolution as a URL string even for file types Vite wouldn't normally treat as assets (WASM you'll `fetch()` manually, worklets).
- **`?raw`** — import file contents as a plain string, no URL, no network request, bytes embedded directly in the bundle (GLSL shaders, SVG text you'll manipulate in JS).
- **`?worker`/`?sharedworker`** — import a script as a `Worker`/`SharedWorker` constructor; can combine as `?worker&inline`.
- **`?inline`/`?no-inline`** — force or forbid base64 inlining.

**`import.meta.glob`** is a Vite-specific compile-time transform (not a web standard) expanding a glob into a map of paths → import functions. Lazy by default (`{ './a.md': () => import('./a.md') }`); `{ eager: true }` imports everything synchronously up front; `{ query: '?raw' }` or `{ import: 'default' }` refine what each entry resolves to. **Hard constraint: all pattern arguments must be string literals** — Vite performs static analysis at build time and cannot enumerate a computed/variable pattern. This silently produces wrong (usually empty) results if violated, so it's a common migration trap (see Level 10's webpack `require.context` mapping).

**`new URL('./hero.png', import.meta.url)`** is a native-ESM idiom Vite detects and rewrites at build time (hashing the referenced file), while working unmodified in dev and even outside Vite entirely — valuable when you want code portable to non-Vite environments. The limitation mirrors `import.meta.glob`: the path segment must be statically analyzable; template literals with runtime variables generally won't work reliably.

**CSS** works with zero config for the common cases: plain `.css` imports inject styles during dev and get extracted into chunked files during build. Any file named `*.module.css` is automatically a **CSS Module** — the import returns an object mapping original class names to locally-scoped generated ones (`styles.primary` → `Button_primary_3jx92`), configurable via `css.modules` (including `localsConvention: 'camelCaseOnly'` for hyphenated class names). **PostCSS** is auto-discovered from `postcss.config.js` with zero extra Vite config. **Sass/Less/Stylus** work after installing just the preprocessor package (`npm i -D sass`) — no Vite plugin required, and Vite enhances `@import` resolution so aliases and `url()` rebasing work correctly inside preprocessed files. Production CSS minification defaults to **Lightning CSS** (Rust-based). **CSS code splitting** automatically extracts CSS belonging to each async chunk into its own file loaded alongside it, preventing flash-of-unstyled-content; disable via `build.cssCodeSplit: false`.

**Decision rule, compressed:** if you reference it in source (JS/CSS), `import` it and let Vite hash/optimize it. If it must have a fixed name reachable from outside the app (or you never reference it in code at all), put it in `public/`.

**Prove it:** Import an image and watch its hashed output filename appear in `dist/assets/`; drop a file in `public/` and confirm it passes through unhashed; wire up a CSS Module plus a `?raw` and a `?url` import of the same file type; load a folder with `import.meta.glob`.

---

## Level 6 — The Production Build and Code Splitting

**Capability:** Configure chunk splitting to isolate vendor code, run a build, and read the chunk-size table to confirm and explain the improvement.

**Cluster:** why production still bundles (waterfalls, tree-shaking, compression); the bundler under `build` (Rolldown in Vite 8); build options (`outDir`, `sourcemap`, `target`, `minify`); automatic code splitting via dynamic `import()`; manual chunk control; vendor-chunk strategy; modulepreload injection; reading build output; bundle analysis.

### Teaching

Even though native ESM works everywhere, shipping thousands of unbundled files to production is a trap for four concrete reasons: (1) **request waterfalls** — sequential fetches as the browser discovers each import one at a time; (2) **no cross-file tree-shaking** without a full-graph static analysis, which only a bundler performs; (3) **minification requires renaming**, safe only when the bundler knows nothing external references a symbol by name; (4) **compression is more effective on concatenated code** — gzip finds repeated patterns better across one large file than across many fragments.

Through Vite 7 the production bundler was **Rollup**, well-regarded for tree-shaking and its plugin API; dependency pre-bundling used the separate tool **esbuild**. **Vite 8** consolidates both roles into **Rolldown**, API-compatible with Rollup's plugin interface but reportedly dramatically faster on large codebases. Practical consequence: `build.rollupOptions` is deprecated in favor of `build.rolldownOptions`, and the object/function forms of `manualChunks` are gone — replaced by `build.rolldownOptions.output.codeSplitting.groups`. (This surface moved quickly through 2025–2026; always check current Vite/Rolldown docs for exact field names.)

A **chunk** is one output JS file. Chunks are created two ways:
- **Automatically**, at every `import()` call site — `const AboutPage = () => import('./pages/About.jsx')` makes the bundler emit `About.jsx` and its transitive deps into their own chunk, fetched only when that code path executes. No config needed; this is the semantically correct default for route-level splitting.
- **Manually**, via chunk-grouping config, for caching strategy reasons the bundler can't infer on its own — most classically, a **vendor chunk**. Your app code changes every deploy; `react`/`react-dom`/your UI library are stable for weeks. If they're mixed into one chunk, every deploy invalidates the browser's cache for stable vendor code too. Isolating vendor code into its own chunk means only the (typically much smaller) app chunk changes hash on deploy.

In Vite 8/Rolldown, vendor isolation looks like:

```js
build: {
  rolldownOptions: {
    output: {
      codeSplitting: {
        groups: [
          { name: 'vendor', test: /node_modules/, priority: 10 },
        ],
      },
    },
  },
}
```

Each group takes `name` (chunk filename stem), `test` (RegExp against module path), `priority` (higher wins on multi-match), and `minSize`/`maxSize` (soft target thresholds, not hard limits). The Vite 7 equivalent used `build.rollupOptions.output.manualChunks` as an object (`{ vendor: ['react', 'react-dom'] }`) or function — still auto-converted by Vite 8's compatibility layer for most simple cases.

**Minification** defaults to the Oxc-powered minifier in Vite 8 (`build.minify: 'oxc'`), swappable to `'terser'`; CSS minification defaults to Lightning CSS. **Source maps**: `true` (separate `.map` files), `'inline'` (base64 in the chunk), or `'hidden'` (separate files with no `//# sourceMappingURL` comment — the right production choice for error-tracking services like Sentry without exposing source to end-user DevTools). **`build.target`** controls transpilation floor (default `'baseline-widely-available'`, roughly Chrome/Edge 111+, Firefox 114+, Safari 16.4+ as of the 2026-01-01 snapshot — verify current browser list).

**Modulepreload injection**: Vite automatically adds `<link rel="modulepreload">` for statically-known chunk dependencies of entry chunks, so the browser fetches them in parallel before it even needs them — eliminating the sequential-fetch chain that would otherwise occur even with bundling. For dynamic imports, Vite's generated runtime fires equivalent preload requests for the target chunk's own static dependencies at the moment the dynamic `import()` call executes. A modulepreload *polyfill* ships by default for browsers lacking native support; disable via `build.modulePreload: { polyfill: false }` only if you're certain of your target browser matrix.

Reading the terminal's chunk map after `vite build`:

```
dist/assets/index-BkXmO9.js       142.30 kB │ gzip: 45.10 kB
dist/assets/vendor-DqLmN7.js      312.50 kB │ gzip: 98.40 kB
dist/assets/About-CvJkP2.js         8.20 kB │ gzip:  3.10 kB
```

The gzip column is what matters for real-world load time. Vite warns (not errors) when an uncompressed chunk exceeds `build.chunkSizeWarningLimit` (default 500 kB) — a signal worth investigating on mobile, not an automatic failure.

**Prove it:** Convert a route to `import()`, add a `codeSplitting.groups` vendor entry, build, and confirm in the chunk map that editing app code changes the entry chunk's hash while the vendor chunk's hash stays stable.

---

## Level 7 — The Plugin API and Lifecycle

**Capability:** Write a plugin that resolves/loads a virtual module, transforms a custom file type, injects HTML via `transformIndexHtml`, and controls ordering with `enforce`/`apply`.

**Cluster:** plugins as a Rollup-compatible interface plus Vite-specific extensions; universal hooks (`resolveId`, `load`, `transform`, `buildStart`/`buildEnd`); Vite-only hooks (`config`, `configResolved`, `configureServer`, `transformIndexHtml`); ordering via `enforce`/`apply`; virtual modules and the `\0` convention; plugin context utilities; hook placement in dev vs. build.

### Teaching

Model the plugin system as a chain of tollbooths on a highway that every file travels — whether the dev server or the production bundler is driving. Some booths exist only on the "dev highway" (the WebSocket channel for HMR), some only on the "build highway" (chunk manifest generation), most sit on a shared stretch both use. A plugin adds a new booth. The clever part: Vite's shared hooks *are* Rollup's hooks — `resolveId`, `load`, `transform` were defined by Rollup long before Vite existed, and Vite wired the same hooks into its dev-server module resolution so one plugin serves both highways unmodified.

A plugin is a plain object (or factory returning one) with a `name` and hook methods, registered under `plugins: []`. Vite flattens nested arrays, so a factory can return a suite of plugins at once.

**Hook ordering** — Vite sorts all plugins into a fixed sequence: alias resolution → user plugins with `enforce: 'pre'` → Vite core plugins → user plugins with no `enforce` (default slot) → Vite build plugins → user plugins with `enforce: 'post'` → Vite post-build plugins (minify, manifest). Within a tier, plugins run in array order. `enforce` repositions the *whole plugin* in this stack — it does not reorder hooks within one plugin relative to each other.

**`apply`** restricts which pipeline a plugin runs in: `'serve'` (dev only), `'build'` (build only), or a function `(config, {command, mode}) => boolean` for finer conditions. Omitting it means both.

**Universal (Rollup-compatible) hooks** — run on both highways unless restricted by `apply`:

| Hook | When | Purpose |
|---|---|---|
| `buildStart` | before first module | setup |
| `resolveId(id, importer)` | every import | claim an ID or defer (`null`) |
| `load(id)` | after winning `resolveId` | supply source code |
| `transform(code, id)` | after `load` | mutate source, chained plugin-to-plugin |
| `buildEnd` / `closeBundle` | after processing | teardown |

In dev, `resolveId`/`load`/`transform` fire *on demand*, per browser HTTP request — this is precisely how the dev server preserves instant startup even with plugins installed. In build, Rolldown drives the same hooks across the full graph eagerly.

**Vite-only hooks** — Rollup ignores these if the plugin is ever reused outside Vite:

| Hook | Purpose |
|---|---|
| `config(userConfig, env)` | return partial config before merge |
| `configResolved(resolvedConfig)` | read (never mutate) the final merged config |
| `configureServer(server)` | attach Connect middleware, tap `server.moduleGraph`/`server.ws`/`server.watcher` |
| `transformIndexHtml(html, ctx)` | rewrite HTML or inject tag descriptors |
| `hotUpdate(ctx)` | intercept HMR propagation per environment (Level 8) |

**Virtual modules** are how a plugin synthesizes a module with no corresponding file on disk. The convention: a user-facing ID like `virtual:my-data`, resolved internally to `\0virtual:my-data` — the leading null byte (`\0`) signals to other plugins and Vite's internals "this is not a real path; skip file-watching and sourcemap-path logic for it." Always apply the prefix in `resolveId` and check for it (not the un-prefixed form) in `load`:

```js
const virtualModuleId = 'virtual:demo-config'
const resolvedVirtualModuleId = '\0' + virtualModuleId

resolveId(id) { if (id === virtualModuleId) return resolvedVirtualModuleId },
load(id) {
  if (id === resolvedVirtualModuleId) return `export const demoConfig = ${JSON.stringify(data)}`
},
```

`transform` must return `null`/`undefined` (explicit pass-through to the next plugin), a plain string (new code, no sourcemap), or `{ code, map }`. Silently returning `undefined` after actually mutating code drops it — always return the `{code, map}` shape when you genuinely transformed something.

**`transformIndexHtml`** can return a rewritten HTML string, an array of tag descriptors, or `{ html, tags }`. Each descriptor: `{ tag, attrs, children, injectTo: 'head' | 'head-prepend' | 'body' | 'body-prepend' }`. Its ordering is controlled by an `order: 'pre' | 'post'` property *on the hook descriptor itself* — a completely separate mechanism from the plugin-level `enforce`, and a very common source of confusion (`enforce: 'pre'` on the plugin does **not** make the HTML injection run first; you need `order: 'pre'` on the `transformIndexHtml` object).

Inside any Rollup-compatible hook, `this` is the **plugin context**: `this.resolve(id, importer)` resolves the way the bundler itself would; `this.emitFile({type:'asset', fileName, source})` emits an output file; `this.error`/`this.warn` report with proper source attribution; `this.getModuleInfo(id)` inspects a graph node.

**Prove it:** Author a plugin with `resolveId`+`load` for a `virtual:` module, a `transform` for a custom extension, a `transformIndexHtml` tag injection, and `enforce`/`apply` set deliberately — then trace, for each hook, exactly where it fires in dev vs. build.

---

## Level 8 — Mastering HMR and the Hot-Update Pipeline

**Capability:** Add `import.meta.hot.accept` with `dispose` so state survives edits, send a custom HMR event from a plugin, and diagnose a forced full reload.

**Cluster:** HMR over the WebSocket channel and the module graph; what makes a module hot-updatable vs. triggers a full reload; the `import.meta.hot` client API (`accept`, `dispose`, `prune`, `invalidate`, `data`, custom events); framework HMR boundaries (React Fast Refresh, Vue); the `hotUpdate` plugin hook; debugging forced full reloads.

### Teaching

Picture live theater: when an actor flubs a line, nobody evacuates and rebuilds the set — a stagehand whispers the correction and the show continues. That's HMR. A full page reload is the evacuation: all state gone, browser starts from zero. The catch: the stagehand needs to know which parts of the show can absorb a mid-scene correction. Not every module can — if its side effects are baked into the DOM or other modules' closures, silently swapping it would desync everything. The explicit signal a module gives is `import.meta.hot.accept()`: "I promise to handle my own replacement cleanly." A module that calls `accept` is an **HMR boundary** — the blast radius of any edit stops there.

Mechanically: `vite dev` opens a WebSocket connection per browser tab, maintained by the injected `/@vite/client` runtime. On save, the file watcher (chokidar) notifies Vite, which: (1) identifies the changed module's node in its in-memory **module graph**, (2) walks the `importers` edges upward looking for the nearest ancestor that declared itself a boundary, (3) if found, sends `{type: 'update', ...}` with the URLs to re-fetch, (4) if no boundary exists before the graph root (your `main.js`), sends `{type: 'full-reload'}` instead. The client then dynamically re-imports the changed module fresh via native ESM (bypassing the old in-memory copy) and invokes the registered `accept` callback.

The **module graph** (each node a `ModuleNode`, tracking importers, importees, and self-accepting status) is what makes propagation precise rather than a guess — Vite doesn't rebuild anything, it just walks edges.

Three calling forms of `accept`:
- **Self-accept**: `import.meta.hot.accept((newModule) => {...})` — the module handles its own replacement.
- **Accept one dependency**: `import.meta.hot.accept('./utils.js', (newUtils) => {...})`.
- **Accept several**: `import.meta.hot.accept(['./a.js', './b.js'], ([newA, newB]) => {...})`.

Path strings must match the import specifier *exactly as written* in source, not the resolved filesystem path — a common silent-failure mode.

`import.meta.hot.dispose(cb)` registers cleanup run *before* the new version takes over — cancel timers, remove listeners, disconnect sockets. `import.meta.hot.prune(cb)` is lighter: fires only when the module is fully removed from the graph (no longer imported by anything), not on every update.

`import.meta.hot.data` is a plain object persisting across hot swaps of the same module — the mechanism for handing state forward:

```js
let count = import.meta.hot?.data.count ?? 0
export function increment() { return ++count }
if (import.meta.hot) {
  import.meta.hot.dispose((data) => { data.count = count })  // mutate in place, never reassign
  import.meta.hot.accept()
}
```

Ordering matters: `dispose` runs *before* the new module's top-level code executes, and *before* `accept` fires — data handoff is strictly old-instance-writes, new-instance-reads, one direction.

`import.meta.hot.invalidate(msg?)` is an *action*, not a lifecycle callback — call it from inside an `accept` handler when you discover at runtime that the update can't apply cleanly; Vite propagates the invalidation to the next boundary up, or triggers a full reload if none exists.

The **`hotUpdate` plugin hook** (Vite 6+, environment-aware, superseding the older `handleHotUpdate`) lets a plugin intercept every file-change event server-side:

```js
hotUpdate({ file, server, timestamp }) {
  if (file.endsWith('.data.json')) {
    server.hot.send({ type: 'custom', event: 'data-updated', data: { file, timestamp } })
    return []  // suppress default module invalidation — must be explicit
  }
}
```

Returning `[]` suppresses the default path (your custom event takes over entirely); returning `undefined` lets Vite proceed normally; returning a filtered array changes exactly which modules get invalidated. The client receives custom events with `import.meta.hot.on('data-updated', handler)`, and can send *to* the server with `import.meta.hot.send(...)`, received via `server.hot.on(...)` — a genuine two-way channel for developer tooling.

**Framework HMR boundaries**: you rarely call `accept` yourself in React or Vue because the framework plugin does it for you. `@vitejs/plugin-react` uses **React Fast Refresh** — it wraps `.jsx`/`.tsx` files exporting *only* React components with boundary code that preserves hook state across edits without unmounting. The catch: if you add a non-component export (a plain constant, utility function) to such a file, Fast Refresh may decide the file no longer qualifies and falls back to a full component remount (state lost, though still not a full page reload). This is the most common "why did my state reset?" surprise in React+Vite projects — the fix is keeping utility code out of component files.

**Full-reload triggers, in order of frequency:** (1) no accept boundary anywhere up the chain to root; (2) a circular dependency in the update path, which Vite can't safely order; (3) a plugin's `hotUpdate` explicitly returns `{type: 'full-reload'}` (Vite itself does this for `vite.config.js` changes); (4) `invalidate()` called with no boundary above; (5) React Fast Refresh degrading on a non-component export; (6) the module isn't tracked in the graph at all (e.g., loaded via `new URL(...)` into a Worker). Listening to the built-in `vite:beforeFullReload` client event is the standard diagnostic tool for tracing which of these fired.

**Prove it:** Write a hand-rolled module with `accept`+`dispose` that survives edits, send a custom event from a `hotUpdate` hook and handle it client-side, then remove the `accept()` call and observe — and explain — the resulting full reload.

---

## Level 9 — SSR, Library Mode, and Multi-Target Builds

**Capability:** Stand up a middleware-mode SSR dev server that hydrates on the client, then reconfigure the same code as a `build.lib` distributable with externalized peers.

**Cluster:** SSR with Vite — middleware-mode dev server, separate server/client module graphs, transforming server modules; the move from `server.ssrLoadModule` to the ModuleRunner/Environment API (with `future.removeSsrLoadModule` to surface deprecations); `ssr.noExternal`/`ssr.external`; library mode (`build.lib`) — entry points, formats, externalizing peer deps, emitting types; choosing app vs. library output.

### Teaching

Every prior level used Vite in default "app mode": `index.html` entry, dev server serving that HTML, a self-contained deployable bundle. This level covers two other first-class modes professional engineers reach for constantly.

**SSR mode**: your own Node server (Express, Fastify, whatever) owns the HTTP lifecycle; Vite steps back to pure module-transformer duty, nested *inside* your server as middleware rather than sitting in front of it. Food-truck vs. professional-kitchen-module analogy: app mode is a food truck handling the whole customer experience end to end; middleware mode is a kitchen module a full restaurant calls on for one task — "render this soup right now."

In SSR, Vite maintains **two module graphs simultaneously**: a **client graph** (browser targets, HMR injected) and a **server graph** (Node-targeted transforms, no HMR injection, CJS interop enabled). These are managed through the **Environment API**, formalized in Vite 6. Each environment (`client`, `ssr`, and any custom ones) has its own module graph, its own applicable plugins, and its own **ModuleRunner** — an object that `import()`s a URL by running it through that environment's transform pipeline, potentially in a separate thread or process.

The legacy `server.ssrLoadModule(url)` still works but is **deprecated as of Vite 6** — the replacement is `server.environments.ssr.runner.import(url)`. To surface remaining legacy usage without ripping it out yet:

```ts
export default defineConfig({ future: { removeSsrLoadModule: 'warn' } })
```

**Middleware mode**: `server.middlewareMode: true` paired with `appType: 'custom'` (critical — without `appType: 'custom'`, Vite still tries to serve `index.html` itself and your catch-all route handler never fires). Vite still serves assets, transforms, and the HMR WebSocket, but exposes `vite.middlewares` — a Connect app you mount into your own server. Your route handler then reads `index.html`, calls `vite.transformIndexHtml(url, template)` to inject HMR/preload tags, calls `runner.import('/src/entry-server.tsx')` to get the server `render()` function, calls it, and splices the resulting HTML into the template before responding. `vite.ssrFixStacktrace(error)` rewrites error stack traces via source maps so dev errors point at your actual source, not compiled output — worth calling in every SSR error handler.

**Externalization**: for the SSR environment, Vite decides per-dependency whether to *externalize* (let Node's native `require`/`import` load it directly — faster, the default for most packages) or *internalize* (run it through Vite's transform pipeline first). `ssr.noExternal` forces internalization — necessary for packages shipping raw untranspiled syntax or using Vite-specific features like `import.meta.glob`, which Node can't parse natively. `ssr.external` forces externalization even for linked workspace packages (which Vite internalizes by default to give them HMR). If a package appears in both, `noExternal` wins.

A genuine SSR pitfall worth internalizing: **module-level state is shared across all requests** in the same Node process, because Node's module cache keeps one instance alive. Never store per-request data in module scope in server-rendered code — pass it through function arguments or request-scoped context, or one user's data will leak into another's response.

**Library mode** (`build.lib`) is a completely different output target: instead of an HTML-driven, hashed-chunk-tree app bundle, Vite emits raw module-format files (`.es.js`, `.cjs.js`, `.umd.js`) meant for `npm publish`. Peer dependencies (React, Vue) must be marked `external` in `rollupOptions` — never bundled, or consumers get a second copy and often break (classic symptom: "rendered more hooks than during the previous render"). For UMD/IIFE output specifically, every externalized dependency also needs a `globals` mapping (`{react: 'React'}`) so the UMD wrapper can rewrite the import into a `window` global reference — omitting this throws `ReferenceError` at script-tag load time.

`build.lib.formats` choices:

| Format | Use case |
|---|---|
| `es` | modern bundlers — nearly always include |
| `cjs` | Node consumers, older toolchains |
| `umd` | CDN `<script>` tag usage — requires `build.lib.name` set |
| `iife` | self-executing scripts, similar to UMD, no module-system detection |

CSS in library mode is emitted as a standalone `dist/style.css` rather than auto-injected via JS — consumers must explicitly `import 'my-widget/dist/style.css'`; there's no automatic injection. `vite-plugin-dts` (community plugin) generates a rolled-up `.d.ts` alongside the build for proper TypeScript support.

The genuinely striking part of this level: the *same source component* can be developed via SSR middleware mode and shipped via `build.lib` — one codebase, environment-variable-toggled config, two entirely different production artifacts.

**Prove it:** Stand up a middleware-mode SSR dev server rendering server-side and hydrating client-side, then reconfigure `build.lib` for the same component with externalized peer deps and multiple output formats.

---

## Level 10 — Architecting Builds: Environment API and Webpack Migration

**Capability:** Migrate a non-trivial webpack app end to end, and sketch a multi-environment build using the Environment API.

**Cluster:** the Environment API as the unified model behind dev, build, SSR, and edge/worker runtimes (named environments, per-environment plugins, ModuleRunner in separate threads/processes); the Vite 8 Rolldown/Oxc consolidation and the `rolldown-vite` gradual-migration path plus the auto-converting compatibility layer; migrating webpack — loaders to plugins/built-ins, dev-server proxy, env conventions, `require.context` → `import.meta.glob`, CJS interop pitfalls.

### Teaching

Picture a large city's 1970s water system: functional, but seventeen pipe standards, three pumping stations that don't talk to each other, tribal knowledge per block. That's a mature webpack project. Migrating to Vite is less "swap the engine" and more rebuilding the plumbing around one unified standard, so a junior engineer can read the whole config in ten minutes. The **Environment API** extends the analogy: now you're supplying not just homes (the browser) but a hospital needing sterile water (SSR/Node) and a field camp on different infrastructure entirely (edge workers) — the old model had no concept of differentiated consumers; the Environment API models each explicitly from one control panel.

**The Vite 8 consolidation, concretely:**

| Task | Vite ≤7 | Vite 8 |
|---|---|---|
| Dependency pre-bundling | esbuild | Rolldown |
| Dev-server transforms | esbuild | Oxc |
| Production bundling | Rollup | Rolldown |
| JS minification | esbuild/terser | Oxc |
| CSS minification | esbuild | Lightning CSS |

The **compatibility layer** is the practical unlock: Vite 8 auto-converts existing `rollupOptions` and `optimizeDeps.esbuildOptions` into Rolldown/Oxc equivalents, so most Vite-7-working projects work on Vite 8 with zero config changes. For large or uncertain migrations, **`rolldown-vite`** is a stepping-stone npm package: it backports Rolldown into Vite 7 without any other Vite 8 change, letting you isolate "did this break because of Rolldown?" from "did this break because of Vite 8?" — swap `vite`→`rolldown-vite`, fix Rolldown-specific issues, run the full suite green, *then* swap to real `vite@^8`.

**The Environment API** formalizes what was previously implicit: different consumers need different module graphs. Every project gets `client` (browser, hashed assets, HMR via `/@vite/client`) and `ssr` (Node resolve conditions, no HMR, externalized packages) by default; you can declare custom environments (`edge` for Cloudflare Workers, a WebWorker environment, an RSC layer), each configurable with its own `resolve.conditions` (which `package.json` exports conditions to honor — e.g. `"workerd"`), `resolve.external`, `build.outDir`, and a plugin pipeline scoped via `applyToEnvironment`. Each environment is backed by a `BuildEnvironment` (build-time) or `DevEnvironment` (dev-time) instance with a fully independent module graph — the same bare specifier can resolve to a browser shim in `client` and a full Node implementation in `ssr` with zero collision, because they're different nodes in different graphs entirely. `ModuleRunner`/`RunnableDevEnvironment` is the unified successor to `ssrLoadModule`, capable of running in a separate worker thread or process for true runtime isolation during dev.

**The webpack→Vite conceptual map**, the core of any real migration:

| Webpack | Vite |
|---|---|
| `webpack.config.js` | `vite.config.ts` |
| JS entry in config | `index.html` + `<script type="module">` |
| `babel-loader` | built-in Oxc/esbuild transform |
| `ts-loader` | built-in, no config |
| `css-loader`+`style-loader` | built-in |
| `sass-loader` | install `sass`, auto-detected |
| `file-loader`/`url-loader` | built-in asset handling + `assetsInlineLimit` |
| `raw-loader` | `?raw` suffix |
| `HtmlWebpackPlugin` | `index.html` is the entry directly |
| `DefinePlugin` | `define` option |
| `devServer.proxy` | `server.proxy` |
| `require.context(...)` | `import.meta.glob(...)` |
| `process.env.REACT_APP_*` | `import.meta.env.VITE_*` |
| `SplitChunksPlugin` | `codeSplitting.groups` (Vite 8) |

**The migration workflow, phase by phase:**

1. **Audit** every loader/plugin, classify as built-in / has-a-Vite-plugin / Rollup-compatible-as-is / needs-custom-work. Install Vite alongside webpack (don't delete webpack yet). Move `index.html` to project root, strip `HtmlWebpackPlugin` template tokens, add the `<script type="module">` tag explicitly.

2. **Fix the five common breaks:**
   - **Env vars**: rename `REACT_APP_*`/bare vars to `VITE_*`, replace every `process.env.X` reference with `import.meta.env.VITE_X`; shim `process.env.NODE_ENV` via `define` if a dependency reads it directly.
   - **`require.context` → `import.meta.glob`**: eager loading maps to `{ eager: true }`; lazy loading (the more common webpack pattern) maps to the default lazy form, called with `await modules[key]()`. The path argument must be a string literal in both — a computed directory string throws a build error.
   - **CommonJS interop**: `require()` in *your own* source throws in the browser (no CJS runtime there) — convert to `import`/`export`. Third-party CJS is handled automatically by pre-bundling; force-`include` a package if it doesn't pre-bundle cleanly.
   - **Static assets**: webpack's `CopyWebpackPlugin` output maps to `public/`; everything else imported in JS just works identically to before, hashed automatically, no loader needed.
   - **Aliases**: `resolve.alias` semantics map over directly; add `vite-tsconfig-paths` if you don't want to duplicate `tsconfig.json` path aliases into `vite.config.ts`.

3. **The Rolldown stepping-stone** for large projects, as described above.

4. **Wire up the Environment API** if you need multiple runtime targets — declare `environments: { client, ssr, edge }` each with their own `resolve.conditions`/`build.outDir`/entry point, build per-environment with `vite build --environment ssr`, and swap any dev-server SSR loading over to `ssrEnvironment.runner.import(url)`.

**Recurring pitfalls worth naming explicitly**: bare `require()` in source throwing "require is not defined" in the browser console; `import.meta.glob` erroring on a non-literal path; silent `undefined` from a forgotten `VITE_` prefix; third-party packages assuming a global `process` object that Vite doesn't polyfill by default (fix with a targeted `define` shim, or `vite-plugin-node-polyfills` for full Node-global needs); asset 404s from `base` left at default `/` when webpack's `output.publicPath` pointed at a CDN; and Rolldown plugin-compatibility edge cases in less-common hooks like `renderChunk`/`generateBundle` where the Rollup-API-compatibility isn't 100% identical.

**Prove it:** Migrate a real webpack app end to end using the checklist above, and separately sketch a multi-environment config (client + SSR or edge) using the Environment API, explaining the Rolldown consolidation and the `rolldown-vite` stepping-stone in your own words.

---

## Glossary

**apply (plugin option)** — Restricts a plugin to `'build'`, `'serve'`, or a conditional function. Omit to run in both.

**assetsInlineLimit** — Byte threshold below which imported assets get base64-inlined instead of emitted as separate files. Ignored in library mode (everything inlines there).

**assetsInclude** — Extends the file extensions Vite treats as static assets.

**base** — Public URL root baked into all asset references in the build output; must end in `/`.

**build.cssCodeSplit** — Whether async-chunk CSS is extracted per-chunk (default `true`) or collected into one file.

**build.lib** — Config activating library mode: entry, name, formats, fileName, instead of an HTML-driven app build.

**build.minify / build.target** — Minifier choice (Oxc by default in Vite 8) and browser compatibility floor for transpilation.

**build.rollupOptions / build.rolldownOptions** — Passthrough config merged into the bundler. Vite 8 auto-converts the former into the latter via a compatibility layer.

**chunk** — One output JS file; entry chunks correspond to HTML entries, dynamic chunks to `import()` boundaries, vendor chunks group shared deps.

**CJS / CommonJS** — Node's `require`/`module.exports` format; not browser-executable. Pre-bundling converts it to ESM.

**CommonJS interop** — The translation layer (Rolldown/Oxc in Vite 8) making CJS named imports work correctly for ESM consumers.

**code splitting** — Breaking output into multiple on-demand chunks, automatic at `import()` boundaries or manual via `codeSplitting.groups`.

**codeSplitting.groups** — Rolldown's replacement for Rollup's `manualChunks`; array of `{name, test, priority}` objects.

**configResolved / configureServer / configurePreviewServer** — Vite-only hooks: read final config; attach dev-server middleware; attach preview-server middleware.

**create-vite** — Standalone scaffolding CLI (`npm create vite@latest`), separate from `vite` itself.

**CSS Modules** — `*.module.css` files auto-scoped to locally-unique class names, exported as a name-mapping object.

**define replacement** — Static, textual, compile-time string substitution of bare identifiers, applied even inside dependencies.

**dependency pre-bundling** — One-time startup conversion + flattening of `node_modules` deps into ESM, cached in `node_modules/.vite`.

**dev server** — The `vite`/`vite dev` process: native-ESM serving, on-demand transform, no bundle step, HMR, pre-bundling.

**dynamic import** — `import('./x.js')`, a code-splitting boundary and lazy-load point.

**enforce (plugin option)** — `'pre'`/`'post'`, repositions a whole plugin in the sorted plugin stack.

**Environment API** — Vite 6+ formal model of isolated runtime targets (`client`, `ssr`, custom), each with its own module graph, plugins, and ModuleRunner.

**esbuild** — Go-based compiler; used pre-Vite-8 for dev transforms and pre-bundling. Replaced by Oxc/Rolldown in Vite 8.

**ES modules (ESM)** — `import`/`export`, standardized ES2015, natively executed by browsers over HTTP.

**externalized peer deps** — Dependencies marked `external` in a library build; left as bare imports for the consumer to supply.

**Fast Refresh** — React's state-preserving HMR strategy via `@vitejs/plugin-react`; requires component-only exports per file.

**handleHotUpdate / hotUpdate** — Plugin hooks for HMR interception; `hotUpdate` (Vite 6+, environment-aware) supersedes the older, deprecated `handleHotUpdate`.

**HMR (Hot Module Replacement)** — Swapping only changed modules into a running app via WebSocket, without a full reload.

**import.meta.env** — Build-time-populated object with `MODE`, `DEV`, `PROD`, `SSR`, `BASE_URL`, plus `VITE_`-prefixed user vars. Statically replaced; no dynamic key access.

**import.meta.glob** — Compile-time glob-to-module-map transform; pattern must be a string literal.

**import.meta.hot** — The HMR client API object (`accept`, `dispose`, `prune`, `invalidate`, `data`, `on`/`send`); `undefined` in production.

**import.meta.url** — Native ESM meta-property; Vite rewrites it to the correct hashed URL in production builds.

**library mode** — `build.lib` config producing distributable package files instead of an app bundle.

**load hook** — Plugin hook supplying module source after `resolveId`; essential for virtual modules.

**loadEnv** — Helper for reading `.env` values inside `vite.config.ts`, before `import.meta.env` exists.

**manualChunks** — Vite ≤7's chunk-grouping API (object or function); replaced by `codeSplitting.groups` in Vite 8.

**middleware mode** — `server.middlewareMode` starts Vite without its own HTTP port, exporting Connect-compatible middlewares to mount in your own server.

**mode** — String (`development`/`production`/custom) controlling which `.env.[mode]` files load and `import.meta.env.MODE`; decoupled from `DEV`/`PROD`.

**ModuleRunner** — Vite 6+ API executing modules in a target environment's runtime, possibly in a separate thread/process; replaces `server.ssrLoadModule`.

**module graph** — Vite's in-memory map of served modules and their importer/importee edges; drives HMR propagation.

**modulepreload** — `<link rel="modulepreload">`, auto-injected for known chunk dependencies to eliminate sequential fetch chains.

**native ESM** — Browser-executed ESM without a bundler; the foundation of the dev server's speed.

**node_modules/.vite** — On-disk pre-bundle cache; `_metadata.json` tracks a hash of lockfile/config/NODE_ENV for invalidation.

**on-demand transform** — Transforming a file only when the browser requests it, never speculatively.

**optimizeDeps** — Config namespace for pre-bundling: `include`, `exclude`, `force`, `entries`.

**output formats** — Library-mode module formats: `es`, `cjs`, `umd`, `iife`.

**Oxc** — Rust-based JS/TS parser/transformer/minifier (VoidZero) that replaces esbuild in Vite 8's dev transforms and minification.

**plugin API** — Vite's extension interface, a superset of Rollup's; universal hooks run both dev and build, Vite-only hooks are context-specific.

**PostCSS** — Auto-applied CSS post-processor via `postcss.config.js`, zero extra Vite config.

**preview server** — `vite preview`; statically serves `dist/` for accurate local pre-deploy verification.

**production build** — `vite build` output: bundled, tree-shaken, minified, code-split files via Rolldown (Vite 8) or Rollup (≤7).

**publicDir** — Directory (default `public/`) copied verbatim to `dist/` root, no hashing.

**query suffix** — `?raw`/`?url`/`?worker`/`?sharedworker`/`?inline`/`?no-inline` — per-import overrides of default asset handling.

**request waterfall** — Sequential-fetch performance problem from deep unbundled import chains; mitigated by pre-bundling (dev) and modulepreload (prod).

**resolve.alias** — Import-prefix-to-filesystem-path mapping; requires absolute path targets.

**resolveId hook** — Plugin hook intercepting module resolution; essential for virtual modules and import remapping.

**rolldown-vite** — Transitional package running Vite 7 with Rolldown as bundler; a migration stepping-stone before full Vite 8.

**Rolldown** — Rust-based bundler (VoidZero) that is Vite 8's unified engine for both pre-bundling and production builds; Rollup-plugin-API-compatible.

**rollupOptions compatibility layer** — Vite 8's auto-translation of `rollupOptions`/`esbuildOptions` into Rolldown/Oxc equivalents.

**Rollup** — The JS bundler Vite ≤7 used for production; influenced Rolldown's plugin API design.

**SSR (Server-Side Rendering)** — Rendering app code in Node to produce HTML; Vite maintains separate client/server module graphs for it.

**ssr.noExternal / ssr.external** — Force a dependency through Vite's transform pipeline, or force it to stay externalized/native-required.

**ssrLoadModule** — Legacy dev-time SSR module loader; deprecated in Vite 6 in favor of ModuleRunner.

**transform hook** — Plugin hook mutating source code after `load`, chained across plugins.

**transformIndexHtml** — Vite-only hook rewriting HTML entry points; has its own `order: 'pre'|'post'` separate from plugin `enforce`.

**tree-shaking** — Bundler dead-code elimination via full static-graph analysis; requires ESM syntax.

**universal hooks** — Rollup-standard hooks (`resolveId`, `load`, `transform`, `buildStart`, etc.) behaving identically in dev and build.

**virtual module** — A plugin-synthesized module with no file on disk; internal ID prefixed with `\0` by convention.

**vite.config** — Auto-discovered project config file; may export an object, a `defineConfig`-wrapped object, or a `(env) => config` function.

**VITE_ prefix** — Required prefix for `.env` variables to reach the client bundle via `import.meta.env`; the core client-exposure security boundary.

**Vite** — Frontend build tool by Evan You: native-ESM instant dev server + Rollup/Rolldown production bundler. French for "fast."

**webpack migration** — Porting a webpack project to Vite: `require.context`→`import.meta.glob`, loaders→built-ins/plugins, `devServer.proxy`→`server.proxy`, `resolve.alias` carries over directly.
