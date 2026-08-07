# Custom Plugins & Module Federation

> Bundlers are programmable compilers — plugins let you reshape the module graph at every stage, and module federation lets independently-deployed builds share code at runtime without coordination.

## Intuition

Think of a bundler as a factory assembly line. Raw parts (source files) enter one end and finished products (output chunks) come out the other. **Plugins are workstations along the line** — each one can inspect a part, modify it, or swap it for something else entirely before passing it on.

Module federation adds a second idea: **the supply chain**. Instead of every factory building every part from scratch, a shared depot (the host's runtime) figures out at delivery time which supplier already loaded a shared component (like React), and the others skip their copy. One React, many teams, zero coordination meeting required.

Tree-shaking is the factory's waste-reduction program: if a part is on the shelf but no finished product ever calls for it, don't package it. The snag is that CJS modules are like opaque black boxes — the factory can't see what's inside without running them, so it keeps everything just in case. ESM modules have transparent glass fronts; the factory can see exactly which exports any product uses and discard the rest.

## What's actually happening

### Rollup/Vite plugin hooks

Rollup (and Vite, which wraps Rollup for production) processes every module through a series of **hooks** called in order:

- **`resolveId(source, importer)`** — called for every import specifier. Return a custom id (often prefixed `\0` for virtual modules) to intercept the specifier before the file system resolver runs.
- **`load(id)`** — if you returned a custom id from `resolveId`, Rollup calls this to get the actual source code. This is where you generate code for virtual modules (SVG sprites, icon sets, env-var injections).
- **`transform(code, id)`** — called with the source of every loaded module. Return new code and an optional source map. This is how Babel, TypeScript, and PostCSS plugins work — they are each a `transform` hook.
- **`renderChunk(code, chunk)`** — called once per output chunk (after modules are bundled together). Use for banners, license comments, chunk-level minification passes, or security audits.
- **`generateBundle(options, bundle)`** — called with the complete output bundle map. Emit extra assets here: `this.emitFile({ type:'asset', fileName:'manifest.json', source: JSON.stringify(manifest) })`.

A Vite plugin uses the same API plus a few Vite-specific hooks: `configureServer` (add a middleware to the dev server), `handleHotUpdate` (custom HMR logic), and `config`/`configResolved` (mutate the resolved config before it's frozen).

### Module federation

Module federation (pioneered by webpack 5, now available in Vite/Rollup via `@originjs/vite-plugin-federation`) solves **micro-frontend builds**: each team deploys independently, but they all render inside one shell.

At **build time**, a "remote" app emits a `remoteEntry.js` alongside its chunks. That file is a runtime manifest describing:
- what this remote **exposes** (`./CheckoutWidget` → `./checkout-widget.abc123.js`)
- what it considers **shared** (`react@18`, `react-dom@18`)

At **runtime**, the host:
1. Fetches each `remoteEntry.js` (the URL is configured at build time, not import time).
2. Negotiates shared dependencies: if react@18 is already loaded, remotes skip loading their own copy.
3. Lazily loads exposed modules on demand — exactly like `import()`, but resolving to the remote chunk rather than a local file.

The critical insight: the connection between host and remote is **a URL, not a static import**. The remote can be redeployed and the host picks up the new version without a rebuild.

### Tree-shaking failure modes

Tree-shaking requires static analysis of `import`/`export` bindings. It breaks when:

1. **CJS modules** — `require()` is dynamic; the bundler cannot know statically what a module exports. Mark pure ESM packages with `"type": "module"` or use `.mjs` extensions.
2. **`sideEffects: true`** (the default) — if `package.json` doesn't say `"sideEffects": false`, Rollup assumes every module has observable side effects (top-level DOM mutations, polyfills) and keeps it even if nothing imports from it.
3. **Barrel files (`index.ts`)** — a barrel that re-exports everything (`export * from './utils'`) is often fine with `sideEffects: false`, but it forces the bundler to pull in the barrel module itself, making dead-code elimination harder to reason about. The cleanest fix is importing directly from the leaf file.

## Walkthrough

The PoC has three interactive panels accessible via the tab bar:

### Plugin Pipeline tab

Steps through the five canonical Rollup hooks in order. Each step shows:
- The hook name (clickable — jump to any hook directly)
- What the hook receives (the input it is handed)
- What it returns (what the next stage sees)

The pipeline arrow shows the left-to-right flow. Click individual hook names to jump directly, or use "Next hook" / "Play" to animate the full sequence. Notice how `resolveId` maps a friendly specifier to a virtual id (`\0`-prefixed), `load` synthesizes source for that virtual id (no real file exists), and `transform` rewrites that source before bundling.

### Module Federation tab

Steps through the four lifecycle phases: build, remote-entry-load, shared-dep-negotiation, and lazy-render. The three app cards dim when they're not active in a given phase, so you can see precisely which actors are involved at each step. Phase 3 is the key one — all three apps highlight simultaneously because the shared-dep negotiation is a three-way conversation.

### Tree-Shaking Debug tab

Steps through four states of the same codebase:
1. The **starting state**: barrel import, everything included.
2. The **analysis state**: Rollup has traced the graph and now knows what's reachable.
3. **Fix 1** (`sideEffects: false`): the bundler can now drop modules with no observable side effects. `parseCSV` and `sendAnalytics` go green-to-red.
4. **Fix 2** (direct import): the barrel itself is never imported, so it and everything unreachable through it are dropped. The cleanest outcome.

Green dots = kept in bundle. Red dots = dropped (dead code eliminated).

## Tools

- **Rollup** — the bundler underlying Vite's production build. Its plugin API (`resolveId`, `load`, `transform`, `renderChunk`, `generateBundle`) is the foundation all Vite plugins extend. Use directly when you need fine-grained control over the output (library builds, custom chunk strategies).
- **Vite** — wraps Rollup for prod; adds its own plugin hooks (`configureServer`, `handleHotUpdate`) for dev-server middleware and HMR. Use Vite plugins for anything that needs to work in both dev (native ESM) and prod (Rollup) modes.
- **`@originjs/vite-plugin-federation`** — implements module federation for Vite/Rollup. Configure `exposes`, `remotes`, and `shared` in `vite.config.ts` to wire up a host/remote topology.
- **`rollup-plugin-visualizer`** — renders an interactive treemap of your bundle. Use it immediately when a bundle is larger than expected — it shows which module contributes how many bytes and exposes unintentional includes.
- **`@rollup/plugin-node-resolve`** — resolves npm packages from `node_modules`. Required in standalone Rollup; Vite bundles this behavior in. Configure `modulesOnly: true` to skip CJS packages that would defeat tree-shaking.
- **`webpack-bundle-analyzer`** / **`source-map-explorer`** — equivalent to the visualizer for webpack builds. Use `source-map-explorer` on any production build that ships source maps.
- **Chrome DevTools → Network panel** — inspect which chunks are loaded, when, and at what size. Use the "Coverage" tab (Cmd+Shift+P → "Coverage") to see what percentage of each loaded JS file is actually executed — the gap is your tree-shaking opportunity.
- **Chrome DevTools → Sources panel** — with source maps enabled, step through production-equivalent code. Use this when a prod bug can't be reproduced locally.
- **`ROLLUP_WATCH=true rollup -c --watch`** — incremental rebuild on file change. Add `--bundleConfigAsCjs` if your rollup config is ESM in a CJS project.
- **`turbo run build --dry`** — shows which Turborepo tasks would run and which are cache hits before executing. Use when diagnosing why a CI build is slower than expected or why a cached run re-ran.
- **`nx graph`** — renders the Nx project dependency graph in a browser. Use to audit module boundaries and detect cycles before they cause circular-dep build failures.
- **`--metafile` flag (esbuild)** / **`stats.json` (webpack)** — machine-readable bundle metadata. Feed to `esbuild-bundle-analyzer` or `webpack-bundle-analyzer` respectively for offline analysis or CI size-budget assertions.
