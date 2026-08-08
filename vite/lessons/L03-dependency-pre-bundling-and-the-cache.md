# Dependency Pre-Bundling and the Cache
> **Two worlds, one server**: Vite handles your source and your dependencies completely differently — and for good reason.

**Tier:** Novice  ·  **Lesson handle:** Add a CommonJS-only dependency, observe the pre-bundle step and the `node_modules/.vite` cache, then use `optimizeDeps.include` / `exclude` (and a forced re-optimize) to deliberately control what gets pre-bundled and verify the change in the Network tab.

---

## Intuition

Picture a restaurant kitchen on a busy Friday night. The chef has two kinds of prep work:

1. **Mise en place** — ingredients that take a long time to prepare (stocks, sauces, brined proteins) are prepped *before* service. Nobody wants to wait forty minutes for their broth to reduce while hungry customers tap their forks.
2. **À la minute** — dishes are cooked fresh, to order, when the ticket arrives.

Vite runs the same split in your dev server. Your **source files** (the things you write) are cooked à la minute: transformed on demand, as the browser requests each module. That is what L02 was about. But your **dependencies** — the packages in `node_modules` — are your mise en place. They are prepped once, up front, before any request hits the server. The result is stored in a cache so that every subsequent cold start can skip the prep entirely.

This split is not arbitrary tidiness. It exists because `node_modules` has two structural problems that would destroy dev-server performance if left unsolved:

1. **Format mismatch.** The browser only speaks native ES modules. A huge fraction of npm packages still ship as CommonJS (`require`, `module.exports`). The browser cannot execute them at all. Someone has to convert them.
2. **Request waterfalls.** Even packages that are already ESM often split their internals across hundreds of tiny files. A classic example: `lodash-es` has over 600 internal modules. If the browser loaded those directly, it would fire 600+ sequential HTTP requests just to satisfy one `import`. Native ESM in the browser is brilliant for *your* source code — files you control, few in number — but a disaster for that kind of dependency.

Pre-bundling solves both problems in a single pass: convert to ESM, then flatten everything into one (or a few) output files per package.

---

## What's actually happening

### The optimizer and its engine

When you run `vite dev` for the first time (or after the cache is stale), Vite runs an **optimizer** before serving any requests. As of **Vite 8**, that optimizer is **Rolldown** — a Rust-based bundler that also powers the production build. Before Vite 8, esbuild was the optimizer engine. The switch to Rolldown unified the dev and production pipelines and made pre-bundling significantly faster; check the [Vite 8 announcement](https://vite.dev/blog/announcing-vite8) for exact benchmark figures.

> **Compatibility note:** `optimizeDeps.esbuildOptions` still works in Vite 8 — it is automatically converted to the equivalent `optimizeDeps.rolldownOptions` under the hood. Old config does not break; it is just translated. Check the current [migration guide](https://vite.dev/guide/migration) for any edge cases.

### Dependency discovery

Vite does a lightweight static scan of your source files to find bare imports — anything that resolves into `node_modules`. It does *not* execute your code; it just parses import statements. The discovered packages form the initial candidate list for pre-bundling.

### The pre-bundling step

For each discovered dependency Vite:

1. Resolves its entry point.
2. Recursively bundles all internal sub-modules into a single flat ESM file.
3. Wraps any CommonJS `require`/`module.exports` in an ESM adapter (Rolldown handles this; previously `@rollup/plugin-commonjs` did the job).
4. Writes the output to `node_modules/.vite/deps/`.

The resulting files have hashed query strings appended when served to the browser (`?v=abc123`). Those query strings allow Vite to cache the responses aggressively with `max-age=31536000,immutable` HTTP headers. Once your browser has seen `react.js?v=abc123`, it will not re-fetch it until the hash changes.

### The cache location

```
node_modules/
  .vite/
    deps/
      react.js
      react.js.map
      react-dom.js
      react-dom.js.map
      lodash-es.js          ← 600+ modules collapsed here
      some-cjs-package.js   ← CommonJS, now valid ESM
      _metadata.json        ← cache manifest with hashes
```

`_metadata.json` is the brain of the cache. It records what was bundled, from which versions, and under what config. A trimmed real-world shape looks like this:

```json
{
  "hash": "8f2a91c3",
  "configHash": "3d7e0b1a",
  "lockfileHash": "9c4f2e88",
  "browserHash": "a1b2c3d4",
  "optimized": {
    "react": {
      "src": "../../react/index.js",
      "file": "react.js",
      "fileHash": "e5f6a7b8",
      "needsInterop": true
    },
    "lodash-es": {
      "src": "../../lodash-es/lodash.js",
      "file": "lodash-es.js",
      "fileHash": "c9d0e1f2",
      "needsInterop": false
    }
  }
}
```

`needsInterop: true` marks a dependency that shipped as CommonJS and required the ESM adapter wrap; `false` means it was already valid ESM. Vite checks this file on every startup against a hash derived from:

- Your package manager lockfile (`package-lock.json`, `yarn.lock`, `pnpm-lock.yaml`, `bun.lock`)
- Any patches in your patches folder
- Relevant fields in `vite.config.js`
- The current value of `NODE_ENV`

If the hash matches, Vite skips the optimizer entirely and goes straight to serving. If it does not match, the cache is rebuilt. This is why installing a new package automatically triggers a re-bundle on the next `vite dev` — the lockfile changed.

### What stays unbundled

Your own source files are **never** pre-bundled. They are served as native ESM, transformed individually on request by Vite's plugin pipeline. The two worlds never cross: `node_modules` → pre-bundled; `src/` → on-demand. (Library mode and SSR bend these rules, but that is L09 territory.)

### Controlling the optimizer: `optimizeDeps`

The auto-discovery heuristic is good but not perfect. Two things can go wrong:

- A dependency is not statically discoverable (created dynamically, injected by a plugin) — Vite misses it and the browser gets a raw CJS file it cannot run.
- A package is already a lean, single-file ESM module that does not need flattening — pre-bundling it wastes time and adds an unnecessary indirection.

`optimizeDeps.include` and `optimizeDeps.exclude` let you correct both cases manually.

---

## The workflow (copy this)

Work through these steps in order. Each one produces an observable, verifiable result.

### Step 1 — Start from the scaffold

If you have not done L01, scaffold a project now:

```bash
npm create vite@latest vite-prebundle-lab -- --template vanilla
cd vite-prebundle-lab
npm install
```

### Step 2 — Install a CommonJS-only package

`moment` is a classic example: it ships CommonJS. Install it:

```bash
npm install moment
```

Start the dev server and watch the terminal output carefully:

```bash
npm run dev
```

You will see a block like:

```
Pre-bundling dependencies:
  moment
(this will be run only when your dependencies or config have changed)
```

That message is the optimizer at work. **Open `node_modules/.vite/deps/`** — you will find `moment.js` sitting there as a converted ESM file. Open it: notice the `export default` at the bottom. That was not in the original CommonJS source.

### Step 3 — Observe the Network tab

In the browser, open DevTools → Network tab, filter by JS. Reload the page. You will see:

- `moment.js?v=<hash>` — one request, one file, from the `.vite/deps` cache. The response headers include `Cache-Control: max-age=31536000,immutable`.
- Your own `main.js` — served directly from `src/`, no hash, no cache headers. A completely different treatment.

Compare what would happen without pre-bundling: `moment`'s internals reference many other CJS files. Without conversion, the browser would see `require(...)` calls it cannot handle and throw a runtime error before the first line of your code runs.

### Step 4 — Install a waterfally ESM package

```bash
npm install lodash-es
```

Stop and restart the dev server (so Vite detects the lockfile change):

```bash
# Ctrl+C, then:
npm run dev
```

The optimizer runs again. In `node_modules/.vite/deps/`, find `lodash-es.js`. It is a single file. In the Network tab, refreshing the page shows **one** request for lodash-es — not 600+. That is the waterfall elimination in action.

### Step 5 — Force exclude a package

Suppose `lodash-es` is already valid ESM and small enough that you want the browser to load it directly (to inspect its real module structure in the Network tab as an experiment). Add this to `vite.config.js`:

```js
// vite.config.js
import { defineConfig } from 'vite'

export default defineConfig({
  optimizeDeps: {
    exclude: ['lodash-es'],
  },
})
```

Now force re-optimization so Vite does not serve the stale cache:

```bash
npx vite --force
```

Open the Network tab again. You will now see individual `lodash-es` chunk requests instead of the single flat file. For a small, well-written ESM package this is fine. For lodash-es specifically, this is an experiment — in production you would want it pre-bundled.

Revert the exclude when you are done.

### Step 6 — Force include a dynamically-used package

Some packages are not statically importable — they are required inside conditional logic, loaded by a plugin, or injected into a virtual module. Vite's scanner misses them. Simulate this by removing the top-level import and importing inside a function:

```js
// main.js — dynamic import Vite cannot statically discover
document.querySelector('#app').addEventListener('click', async () => {
  const { default: moment } = await import('moment')
  document.querySelector('#app').textContent = moment().format('LLLL')
})
```

Stop the server, delete the cache manually, restart:

```bash
# Windows
rmdir /s /q node_modules\.vite

# macOS/Linux
rm -rf node_modules/.vite

npm run dev
```

Watch the terminal: `moment` may not appear in the pre-bundle list now — Vite's static scan did not see the import. When you click the button, you might see a moment where the browser requests the raw CommonJS `moment` and Vite has to do an on-the-fly conversion and trigger a page reload. This is the "dependency discovered at runtime" edge case.

Fix it by explicitly including it:

```js
// vite.config.js
export default defineConfig({
  optimizeDeps: {
    include: ['moment'],
  },
})
```

Restart with `--force`:

```bash
npx vite --force
```

Now `moment` is pre-bundled regardless of whether Vite's scanner found the import. The runtime reload disappears.

### Step 7 — Read the optimizer log deliberately

Add `DEBUG=vite:deps` before starting to see verbose optimizer output:

```bash
# macOS/Linux
DEBUG=vite:deps npm run dev

# Windows PowerShell
$env:DEBUG="vite:deps"; npm run dev
```

You will see exactly which packages were scanned, which were already cached, and which triggered a re-bundle. This is your primary debugging tool when pre-bundling behaves unexpectedly.

---

## Produce the artifact

By the end of this lesson, your `vite.config.js` should demonstrate deliberate control over the optimizer:

```js
// vite.config.js
import { defineConfig } from 'vite'

export default defineConfig({
  optimizeDeps: {
    // Force-include packages Vite's static scan cannot discover
    include: [
      'moment',           // dynamically imported; scanner misses it
    ],

    // Force-exclude packages that are already lean, single-file ESM
    // and do not need flattening (uncomment to experiment)
    // exclude: ['some-tiny-esm-package'],

    // Pass Rolldown-specific options to the optimizer (Vite 8+)
    // rolldownOptions: { ... }

    // Legacy: esbuildOptions is auto-converted in Vite 8
    // esbuildOptions: { target: 'es2020' }
  },
})
```

And you should be able to point to three things in the Network tab:

1. A pre-bundled dependency (one file, `?v=hash`, `immutable` cache header).
2. A source file (no hash, no `immutable` header, transformed on demand).
3. The before/after of `exclude`: individual module files vs. the single flat bundle.

---

## Pitfalls

### "Why does Vite reload my page mid-session?"

**Cause:** A dependency was imported at runtime that Vite had not pre-bundled. Vite detects the CommonJS (or multi-module ESM) dep, optimizes it on the fly, then reloads the page to serve the cached version.

**Fix:** Add the package to `optimizeDeps.include`. This forces pre-bundling at startup so the runtime surprise never happens.

---

### "I changed my config but Vite is still using the old pre-bundle"

**Cause:** The cache hash includes the vite config, but only certain fields. If you made a change Vite did not notice, or if you are debugging and want a guaranteed fresh start, the cache may lag.

**Fix:** Start the server with `--force`:
```bash
npx vite --force
```
Or delete `node_modules/.vite` manually. Both are equivalent; `--force` is safer because it also clears the browser-side query hash.

---

### "I excluded a CJS package and now I get a runtime error"

**Cause:** The browser cannot execute CommonJS. If you exclude a CJS-only package, Vite stops converting it and the browser receives raw `require(...)` calls.

**Fix:** Only exclude packages that are already valid ESM. When in doubt, let Vite pre-bundle it. The overhead is one-time at startup, not per-request.

---

### "The `esbuildOptions` I used in Vite 7 are gone in Vite 8"

**Cause:** Vite 8 replaced esbuild with Rolldown in the optimizer. `esbuildOptions` no longer directly applies.

**Fix:** Vite 8 automatically converts `optimizeDeps.esbuildOptions` to `optimizeDeps.rolldownOptions` for common cases. For advanced use, migrate to `optimizeDeps.rolldownOptions` explicitly. Check the [migration guide](https://vite.dev/guide/migration) for the exact mapping.

---

### "Pre-bundling is slow on first run in CI"

**Cause:** CI environments often start from a clean state with no `.vite` cache.

**Fix:** Cache the `node_modules/.vite` directory in your CI pipeline alongside `node_modules`. Because cache invalidation is tied to the lockfile hash, a cache hit on a unchanged lockfile is safe to restore. Most CI systems (GitHub Actions `actions/cache`, etc.) support this with a key derived from the lockfile.

---

### "I have a linked local package that is not pre-bundled"

**Cause:** By default, Vite does not pre-bundle packages linked via `npm link` or workspace symlinks that resolve *outside* `node_modules`. They are treated like source.

**Fix:** Add the package to `optimizeDeps.include`. This forces the optimizer to treat it as a dependency and convert it. After making changes to the linked package, restart the dev server with `--force`.

---

## Terms used

**Pre-bundling (dependency optimization)**
The step Vite runs before serving any requests, converting `node_modules` dependencies into single-file ESM modules stored in `node_modules/.vite/deps/`.

**Rolldown**
A Rust-based bundler that powers both the Vite 8 optimizer (pre-bundling) and the production build. Replaced esbuild as the optimizer in Vite 8. Check current docs for the exact version boundary.

**CommonJS (CJS)**
The module format used by Node.js historically: `require()` and `module.exports`. Not executable in the browser. Pre-bundling converts CJS to ESM so the browser can load it.

**ESM (ES Modules)**
The native browser module format: `import` / `export`. Vite's entire dev server architecture is built on native ESM.

**Request waterfall**
The performance problem where loading one module triggers cascading HTTP requests for its sub-modules, each of which must complete before the next batch starts. Pre-bundling eliminates this by flattening many modules into one file.

**`node_modules/.vite/`**
The on-disk cache directory where pre-bundled dependencies are stored. Contains the compiled JS files and `_metadata.json`, the cache manifest.

**`_metadata.json`**
The cache manifest inside `node_modules/.vite/deps/`. Records what was bundled, which versions, and a hash of the inputs (lockfile, config, NODE_ENV). Vite checks this hash on every startup.

**`optimizeDeps.include`**
A `vite.config.js` option that forces specific packages into the pre-bundle step, even if Vite's static scanner did not discover them.

**`optimizeDeps.exclude`**
A `vite.config.js` option that removes specific packages from pre-bundling, letting the browser load them as-is. Only safe for packages that are already valid, single-file ESM.

**`optimizeDeps.rolldownOptions`**
Vite 8+ option to pass Rolldown-specific configuration to the optimizer. Successor to `optimizeDeps.esbuildOptions`.

**`--force` flag**
CLI flag (`npx vite --force` or `vite dev --force`) that tells Vite to ignore the disk cache and re-run the optimizer from scratch.

**`max-age=31536000,immutable`**
The HTTP cache headers Vite sets on pre-bundled dependency responses. They tell the browser to cache the file for one year and never revalidate — safe because the URL includes a content hash that changes when the file changes.

**Static scan / dependency discovery**
Vite's lightweight parse of your source files before startup to find bare specifier imports that resolve into `node_modules`. Not execution — just AST-level import detection.

---

## Going deeper

You now understand Vite's two-world model: pre-bundled dependencies vs. on-demand source. The next rung — **L04: Config, Modes, and Environment Variables** — takes you deeper into `vite.config.js` itself. You will branch config by command and mode (`development` vs. `production`), alias paths, set the `base` for non-root deployments, and master the `VITE_` prefix as a security boundary that controls which environment variables reach the browser. Understanding that boundary is the direct continuation of understanding what Vite controls about your dependency and source graph.

To go deeper on pre-bundling specifically:

- Read the official [Dependency Pre-Bundling guide](https://vite.dev/guide/dep-pre-bundling) — the canonical source, always current.
- Read [Dep Optimization Options](https://vite.dev/config/dep-optimization-options) — the full `optimizeDeps` API surface.
- If you want to understand Rolldown itself: [rolldown.rs](https://rolldown.rs) and the [Vite 8 announcement post](https://vite.dev/blog/announcing-vite8) explain the architectural motivation for the esbuild → Rolldown switch.
- For the cache-in-CI pattern, search your CI provider's docs for caching `node_modules/.vite` alongside `node_modules` keyed on the lockfile hash.
