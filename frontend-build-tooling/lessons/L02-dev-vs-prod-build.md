# Dev server vs prod build

> `vite dev` and `vite build` look like the same tool but do fundamentally different things to your code — understanding why prevents a whole class of "works in dev, breaks in prod" bugs.

## Intuition

Think of a chef who runs a test kitchen during development and a commercial factory for production.

In the **test kitchen** (`vite dev`) everything is made to order: a diner asks for a dish, the kitchen preps exactly that dish, right now. Nothing is batch-prepared in advance. Startup is instant; any change to a recipe takes effect on the very next order.

In the **factory** (`vite build`) everything is optimised for shipping at scale: ingredients are consolidated, redundant steps are cut, every container gets a unique batch number for traceability, and the final product is wrapped tight to survive transit. It takes longer to set up, but the output is fast and efficient at the destination.

## What's actually happening

### vite dev — native ESM served directly

When you run `vite dev`, Vite starts an HTTP server but does **not bundle your code**. Instead it relies on **native ES modules** — a feature modern browsers have had since 2018. Every `import` statement in your source files becomes a live HTTP request. The browser resolves the module graph itself, requesting each file as needed.

Vite does two lightweight things per request:
1. **Transforms** TypeScript/JSX to plain JS on the fly (using esbuild, which is extremely fast).
2. **Injects HMR (Hot Module Replacement)** code so changed modules refresh in the browser without a full reload.

Nothing is concatenated, minified, or hashed. Startup is near-instant because the work is deferred until a file is actually requested.

**Pre-bundling exception:** Vite *does* pre-bundle third-party dependencies (your `node_modules`) into single ESM files using esbuild. This is because many npm packages still use CommonJS, and shipping 300 files for React would slow the browser down. This happens once on first start and is cached.

### vite build — Rollup bundles everything

When you run `vite build`, Vite hands control to **Rollup** — a module bundler that reads your entry point (`index.html` → `main.tsx`), follows every `import`, and builds a complete dependency graph. Rollup then:

1. **Tree-shakes** — removes any exported symbol that nothing in your app imports.
2. **Code-splits** — breaks the graph into chunks (e.g. vendor libs vs your code, or per-route lazy chunks).
3. **Minifies** — esbuild (default) or Terser compress every identifier and strip whitespace.
4. **Hashes** — each output file gets a content hash in its name (`index-Bx9KqN2a.js`) so browsers can cache it forever and only bust the cache when content actually changes.

Output lands in `dist/`. That folder is what you deploy — a static file server, CDN, or S3 bucket.

### Env modes and import.meta.env

Vite injects a set of variables into every file at build time. In the browser you access them via `import.meta.env`:

| Variable | dev | build |
|---|---|---|
| `MODE` | `"development"` | `"production"` |
| `DEV` | `true` | `false` |
| `PROD` | `false` | `true` |
| `VITE_*` | from `.env.development` | from `.env.production` |

In a production build Rollup sees `import.meta.env.DEV === false` as a constant. Any code guarded by `if (import.meta.env.DEV)` is **dead code** and gets removed entirely — so debug panels, verbose logging, and development-only mock APIs never ship.

## Walkthrough

The PoC steps through six phases that differ between the two modes. Use the **mode toggle** to switch between `vite dev` and `vite build` and see both answers for each phase.

**Phase 1 — Server start.** Dev starts instantly; build takes seconds because Rollup must walk the full graph.

**Phase 2 — Module delivery.** In dev, the browser makes one HTTP request per file. Open the Network panel in DevTools on a real Vite dev server and you'll see dozens of requests — `App.tsx`, `Button.tsx`, `utils.ts`, each served individually. In build, Rollup merges them into a handful of chunks.

**Phase 3 — Asset hashing.** Dev uses plain names so the dev server's `Cache-Control: no-store` always fetches fresh. Build appends a content hash so CDN `Cache-Control: max-age=31536000` is safe — a hash mismatch forces a fresh fetch.

**Phase 4 — Env vars.** Switch to `vite build` on this phase and watch `import.meta.env.DEV` flip to `false`, with the note that Rollup will eliminate any code branch that depends on it. This is the most common source of "works in dev, breaks in prod" surprises — a `console.log` or mock API that only exists because it was behind `if (import.meta.env.DEV)`.

**Phase 5 — Minification.** Dev preserves names and whitespace for debuggability. Build compresses identifiers to single letters and drops all whitespace.

**Phase 6 — Source maps.** Dev always includes inline source maps so DevTools shows your TypeScript. Build ships with `sourcemap: false` by default; set `"hidden"` to get Sentry-compatible maps without exposing them publicly.

The accordion in the left panel lets you click any phase directly to compare both answers side by side.

## Tools

- **Vite** — the build tool this PoC models; `vite dev` runs the dev server, `vite build` triggers the Rollup pipeline. Use `vite preview` to serve the `dist/` folder locally and verify the prod build before deploying.
- **Rollup** — the module bundler Vite uses under the hood for production; it does the tree-shaking, code-splitting, and chunk assembly. Reach for Rollup directly when you need a library build (no HTML entry).
- **esbuild** — the Go-based JS/TS transformer Vite uses for both on-the-fly dev transforms and production minification; responsible for Vite's fast cold starts.
- **import.meta.env** — Vite's env injection API; use `VITE_`-prefixed variables in `.env`, `.env.development`, `.env.production` to inject values that are baked in at build time (not fetched at runtime).
- **Chrome DevTools → Network panel** — in dev mode, watch individual module requests come in; note the waterfall of ESM imports. In prod (served via `vite preview`), compare: far fewer requests, hashed filenames, larger individual files.
- **Chrome DevTools → Sources panel** — in dev, every original `.tsx` file is navigable thanks to inline source maps. In prod with `sourcemap: false`, you see minified output; with `"hidden"` maps, Sentry can symbolicate crash reports server-side.
- **`rollup-plugin-visualizer`** (or `vite-bundle-visualizer`)  — generates an interactive treemap of your production bundle; use it to spot which dependencies dominate your output and whether tree-shaking is working.
- **`vite build --mode staging`** — runs the production build pipeline but reads `.env.staging`; useful for build artefacts that target a non-production backend while still being minified and optimised.
