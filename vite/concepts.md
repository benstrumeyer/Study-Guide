---
title: "Vite — Frontend Build Tool: CONCEPTS Ladder"
tags: [vite, frontend, build-tools, concepts]
---

# Vite — Frontend Build Tool: CONCEPTS Ladder

Vite is a frontend build tool that does two distinct things: it runs an instant dev server powered by native ES modules, and it bundles your code for production using a high-performance Rust-based bundler. As of Vite 8 (released March 2026), that bundler is Rolldown (replacing Rollup) paired with the Oxc transformer (replacing esbuild's transform step), delivering dramatically faster builds while preserving near-full plugin compatibility. The ten rungs below take you from zero to the internals that framework authors need.

---

## Rung 1 — [Beginner] Scaffold and Run Your First Vite App

**Cluster:** What Vite is and the two things it does; `create-vite` scaffolding and templates; the dev server vs the production build as two distinct modes; project anatomy (`index.html` as the entry point, `src/`, `public/`); the npm scripts `dev` / `build` / `preview`; running and viewing the app in a browser.

Run `npm create vite@latest`, pick a framework template (React, Vue, Svelte, Vanilla, etc.), then `npm run dev` to see Hot Module Replacement live in the browser. When you're ready to ship, `npm run build` produces an optimized output in `dist/`, and `npm run preview` lets you serve that output locally to verify it before deploying. The key insight to nail early: `dev` never produces a bundle at all — it serves your source over HTTP and transforms files on demand, while `build` bundles and minifies everything into a static artifact meant for a CDN.

**Handle:** Scaffold a project with `npm create vite@latest`, pick a framework template, run `npm run dev` to see HMR live, then `npm run build` and `npm run preview` to serve the built output — and articulate in one sentence why dev and build behave differently.

---

## Rung 2 — [Beginner] Why the Dev Server Is Instant: Native ESM

**Cluster:** Why old bundlers (webpack) got slow as apps grew; the native ES modules model the browser supports; serving source files over HTTP as ESM with no upfront bundle; on-demand, per-request transform of only the modules the browser actually requests; the difference between bundle-then-serve and serve-then-transform-on-demand.

Webpack-era tools bundle your entire app before the dev server can respond to a single request — a cost that grows linearly (or worse) with app size. Vite flips the model: it starts the server immediately and lets the browser drive module loading via native `<script type="module">` and dynamic imports, then intercepts each HTTP request to transform just that one file (TypeScript → JS, JSX → JS, etc.) before handing it back. Because startup requires transforming zero files upfront, cold-start time stays roughly constant no matter how large the codebase gets.

**Handle:** Open the browser Network tab on a running dev server, watch individual module requests stream in as ESM, navigate to a route and observe new modules load on demand — then explain why startup time stays flat as the codebase grows.

---

## Rung 3 — [Novice] Dependency Pre-Bundling and the Cache

**Cluster:** Why `node_modules` deps are handled differently from your source; CommonJS-to-ESM conversion; collapsing packages with hundreds of internal modules into few requests to avoid a request waterfall; the pre-bundling step (Rolldown/Oxc in Vite 8) and the `node_modules/.vite` cache; `optimizeDeps` include/exclude; cache invalidation and the `--force` flag; reading the optimize step in dev logs.

Third-party packages in `node_modules` are special: many still ship CommonJS (which browsers cannot load as ESM), and some packages like `lodash-es` consist of hundreds of tiny files that would create a waterfall of HTTP requests. Vite pre-bundles these dependencies at first startup — converting CJS to ESM and merging many small modules into one — then caches the results in `node_modules/.vite`. When you add a CommonJS-only package you'll see the pre-bundle step run in the terminal; the `optimizeDeps.include` and `optimizeDeps.exclude` config options let you control what gets pulled into that cache, and passing `--force` to `vite dev` discards the cache and re-runs the step from scratch.

**Handle:** Add a CommonJS-only dependency, observe the pre-bundle / optimize step and the `node_modules/.vite` cache, then use `optimizeDeps.include` / `exclude` (and a forced re-optimize) to deliberately control what gets pre-bundled and verify the change in the Network tab.

---

## Rung 4 — [Novice] Config, Modes, and Environment Variables

**Cluster:** The `vite.config.js`/`.ts` file and `defineConfig`; conditional config via the function form (`command`, `mode`); `root`, `base`, `publicDir`, `resolve.alias`; modes (`development` / `production` / custom) and the `--mode` flag; `.env` file loading order and the `VITE_` prefix rule for client exposure; `import.meta.env` vs `process.env`; `loadEnv`; static replacement of `define`.

`vite.config.ts` is where all project-level configuration lives; wrapping your config object in `defineConfig()` gives you TypeScript intellisense for free. You can export a function instead of an object to receive `{ command, mode }` and return different config per situation — handy for dev-only source maps or prod-only CDN base paths. Environment variables are loaded from `.env`, `.env.[mode]`, and `.env.[mode].local` files in priority order; only variables prefixed `VITE_` are statically replaced and exposed on `import.meta.env` in client code, which is how Vite prevents you from accidentally leaking secrets.

**Handle:** Write a `vite.config.ts` with a `resolve` alias and a custom mode, create `.env` / `.env.production` / `.env.staging` files, expose a `VITE_`-prefixed variable through `import.meta.env`, and prove that non-prefixed secrets never reach the client bundle.

---

## Rung 5 — [Intermediate] Assets, CSS, and Static Handling

**Cluster:** Importing assets as URLs; the `public/` directory vs imported assets and when each is hashed; the `assetsInlineLimit` threshold for inlining small files as base64; CSS handling out of the box (PostCSS, CSS Modules via `*.module.css`, preprocessors like Sass); `?url`, `?raw`, `?inline`, and `?worker` query suffixes; `import.meta.glob` for bulk imports; `new URL(..., import.meta.url)` for asset references.

Importing an image or font directly in JavaScript (`import logo from './logo.svg'`) gives you back a hashed URL that Vite manages — your asset is fingerprinted for long-lived caching and emitted to the build output. Files dropped in `public/` bypass this system entirely: they are copied verbatim without hashing, so use `public/` only for assets that must have a fixed URL (favicons, robots.txt). CSS Modules are opt-in with a `.module.css` filename; Sass and Less work after installing the preprocessor package with no extra config. Vite's query-suffix system (`?raw`, `?url`, `?worker`, `?inline`) lets you import the same file in different ways for different use cases, and `import.meta.glob('./dir/**/*.ts')` lazy-loads an entire directory of modules in one expression.

**Handle:** Import an image and observe its hashed output URL, drop a file in `public/` to see it pass through unhashed, use a CSS Module plus a `?raw` and a `?url` import, and load a folder of files with `import.meta.glob` — then explain when to use `public/` vs an import.

---

## Rung 6 — [Intermediate] The Production Build and Code Splitting

**Cluster:** Why production still bundles instead of shipping raw ESM (request waterfalls, compression, tree-shaking); the bundler under `build` (Rolldown in Vite 8); build options (`outDir`, `sourcemap`, `target`, `minify`); automatic code splitting and `dynamic import()` for route-level chunks; `manualChunks` / advanced chunk control; the vendor-chunk strategy; preload/modulepreload injection; reading the build output and chunk sizes; bundle analysis.

Even though native ESM works in all modern browsers, shipping thousands of unbundled source files to production would mean thousands of HTTP round-trips and no cross-module tree-shaking. The production build — powered by Rolldown in Vite 8 — solves this by bundling, minifying (via Oxc), and tree-shaking your code into a small set of hashed chunks. Any `import()` call you write becomes an automatic split point, letting each route load only its own chunk on demand; you can further control chunk assignment with `build.rollupOptions.output.manualChunks` to isolate vendor code into a separately cacheable file. Vite also injects `<link rel="modulepreload">` tags so the browser prefetches adjacent chunks before they're needed.

**Handle:** Convert a route to a `dynamic import()` to produce a separate chunk, configure chunk-splitting (`manualChunks` or Rolldown's chunk controls) to isolate vendor code, run the build, and read the emitted chunk map to confirm the split and explain why it improves load.

---

## Rung 7 — [Advanced] The Plugin API and Lifecycle

**Cluster:** Plugins as a Rollup-compatible interface plus Vite-specific extensions; the universal build hooks (`resolveId`, `load`, `transform`, `buildStart`/`buildEnd`); Vite-only hooks (`config`, `configResolved`, `configureServer`, `transformIndexHtml`); ordering with `enforce: 'pre' | 'post'` and `apply: 'build' | 'serve'`; virtual modules and the `\0` convention; plugin context utilities; where each hook sits in the dev vs build pipeline.

A Vite plugin is a plain object (or factory function returning one) with hook methods. The universal hooks — `resolveId`, `load`, `transform` — run in both dev and build because Rolldown implements the same interface as Rollup; Vite-specific hooks like `configureServer` (inject dev-server middleware) and `transformIndexHtml` (rewrite `index.html`) only apply in the context where they make sense. Virtual modules let a plugin synthesize a file that doesn't exist on disk: you intercept a special module ID in `resolveId`, prefix it with `\0` to mark it private, and return synthetic content in `load`. The `enforce: 'pre'` and `enforce: 'post'` flags control where your plugin sits relative to Vite's own built-in transforms, and `apply: 'build' | 'serve'` restricts a plugin to one mode entirely.

**Handle:** Author a small plugin that resolves and loads a virtual module, transforms a custom file type, injects a tag via `transformIndexHtml`, and uses `enforce` + `apply` to control ordering and phase — then trace each hook to its point in the dev and build pipelines.

---

## Rung 8 — [Advanced] Mastering HMR and the Hot-Update Pipeline

**Cluster:** How HMR works over the WebSocket channel and the module graph; what makes a module hot-updatable vs triggering a full reload; the `import.meta.hot` client API (`accept`, `accept` with deps, `dispose`, `prune`, `invalidate`, `data`, custom events via `on`/`off`/`send`); framework HMR boundaries (React Fast Refresh, Vue) vs plain modules; the `hotUpdate` plugin hook to customize update propagation; debugging why an edit forces a full page reload.

When you save a file the Vite dev server re-transforms it, walks the module graph to find every importer, and sends a WebSocket message describing what changed. If a module in the chain has called `import.meta.hot.accept()`, the update stops there and the module replaces itself in place — preserving the rest of the page. If no module in the chain accepts the update, Vite falls back to a full page reload. The `dispose` callback lets you clean up side effects (timers, event listeners, WebSocket connections) before the old module instance is discarded, while `prune` fires when a module is removed from the graph entirely. The `hotUpdate` plugin hook (introduced in Vite 6, stable in Vite 8) runs per-environment and lets plugins intercept the update event, filter affected modules, or emit custom client events via `import.meta.hot.send` / `import.meta.hot.on`.

**Handle:** Add `import.meta.hot.accept` with a `dispose` handler to a hand-written module so its state survives edits, send a custom HMR event from a plugin's `hotUpdate` hook and handle it on the client, and diagnose one case where an edit forces a full reload instead of a hot swap.

---

## Rung 9 — [Expert] SSR, Library Mode, and Multi-Target Builds

**Cluster:** Server-side rendering with Vite: middleware-mode dev server, the server/client module graphs, transforming server modules, and the move from `server.ssrLoadModule` toward the ModuleRunner / Environment API (with `future.removeSsrLoadModule` to surface deprecations); `ssr.noExternal` / `ssr.external`; library mode (`build.lib`) for shipping packages — entry points, formats (`es`/`umd`/`cjs`), externalizing peer deps, and emitting types; choosing app vs library output.

In SSR mode Vite runs the dev server with `server.middlewareMode: true` so you can drop it into an Express or Hono server; it maintains separate module graphs for the client and the server so HMR still works for both. The legacy `server.ssrLoadModule(url)` API is deprecated — replaced by `moduleRunner.import(url)`, which is the Environment API's way of loading a module and can run the runner in a separate thread or process. Setting `future.removeSsrLoadModule: 'warn'` in your config surfaces all remaining usages so you can migrate before the next major breaks them. Library mode (`build.lib`) is a completely different output target: instead of an HTML-driven app bundle it emits `es`, `cjs`, or `umd` files suitable for publishing to npm, with peer dependencies externalized via `rollupOptions.external`.

**Handle:** Build the same code two ways: stand up a middleware-mode SSR dev server that renders on the server and hydrates on the client, then reconfigure `build.lib` to ship it as a distributable library with externalized peer deps and multiple output formats.

---

## Rung 10 — [Master] Architecting Builds: Environment API and Webpack Migration

**Cluster:** The Environment API as the unified model behind dev, build, SSR, and edge/worker runtimes (multiple named environments, per-environment plugins, ModuleRunner running in separate threads/processes) — primarily for framework and tooling authors; the Vite 8 consolidation onto Rolldown/Oxc and the `rolldown-vite` gradual-migration path plus the auto-converting `rollupOptions`/`esbuildOptions` compatibility layer; migrating a webpack project to Vite — mapping loaders to plugins/built-ins, dev-server and proxy config, env conventions, dynamic-import globbing in place of `require.context`, and CommonJS interop pitfalls.

The Environment API is Vite's unified internal model: every runtime target (client, SSR, edge worker, Cloudflare Pages, etc.) is a named `Environment` instance with its own module graph, plugin list, and associated `ModuleRunner`. This is primarily a framework-author API — if you're building Nuxt, Remix, SolidStart, or a custom SSR framework on top of Vite, the Environment API is how you describe and coordinate multiple runtimes in a single dev session. At the bundler level, Vite 8 completed the consolidation onto Rolldown and Oxc: existing `rollupOptions` and `esbuildOptions` config is auto-converted by a compatibility layer, and the `rolldown-vite` npm package offers a drop-in migration target for teams that want to adopt Rolldown incrementally before upgrading Vite itself. Migrating a webpack project involves mapping loaders to Vite plugins or built-in handling (CSS, assets, TypeScript all work without config), replacing `require.context` with `import.meta.glob`, porting `devServer.proxy` to `server.proxy`, and carefully handling any remaining CommonJS interop that Rolldown's compatibility mode doesn't resolve automatically.

**Handle:** Migrate a non-trivial webpack app to Vite end to end — map loaders/plugins, port dev-server proxy and env handling, replace `require.context` with `import.meta.glob` — and sketch a multi-environment build (e.g. client + SSR/edge) using the Environment API, explaining the Rolldown consolidation and the `rolldown-vite` migration path.
