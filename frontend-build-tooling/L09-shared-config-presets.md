# Org build platform

> A build system that every team in the org agrees on: shared config presets so every package is built the right way, a remote cache so unchanged packages are never rebuilt, and a size-budget gate so the CI pipeline blocks a merge the moment a bundle crosses its limit.

## Intuition

Imagine a factory that makes three kinds of widgets: tiny utility parts, mid-size library components, and fully-assembled app modules. Each kind needs different tooling on the line — different cutting speeds, different finishing, different inspection tolerances. If every team sets up their own jig from scratch, you get inconsistency, waste, and impossible audits.

The solution: **publish three standard jig presets** (one per widget type) and stamp them on every new line. Every new package picks the right preset, inherits the agreed defaults, and can override only what's genuinely different. That's **shared config presets**.

Now: the factory floor has fifty lines. Rebuilding every part every shift is slow. Instead, every finished part gets a **content fingerprint** (hash of source + config). Before starting a run, the line checks a central warehouse: if the fingerprint exists, it ships the stored part in seconds. That's **remote build caching**.

Finally, every finished app module goes through an **inspector that checks its weight** against the spec. Too heavy? The line halts. The widget cannot leave the floor until it's fixed. That's the **performance budget gate**.

## What's actually happening

### Shared config presets

In a real monorepo (Turbo/Nx/Vite), each package's `vite.config.ts` (or `rollup.config.js`) is often 90% the same. Instead of repeating boilerplate, the platform team publishes a `@org/build-config` package with three exported presets:

- **`util`** — tiny utilities imported by everything. Target `esnext` (browsers can handle it), no minification (callers tree-shake), no source maps (nothing to debug in a 5-line helper).
- **`lib`** — reusable component libraries. Dual `esm+cjs` output so both bundlers and CJS environments can consume it. Type declarations (`d.ts`). Minified and source-mapped so downstream gets debuggable symbols.
- **`app`** — deployed applications. `iife` + code splitting for browser consumption. Minified, `sourcemap: hidden` (maps uploaded to Sentry, not shipped to the browser). Everything locked to `es2019` for the legacy-browser tail.

Every `vite.config.ts` becomes three lines: `import { appPreset } from '@org/build-config'; export default appPreset({ ... })`.

### Remote build cache

A remote cache is a key→value store where:
- **Key** = a hash of (source files + dependencies' hashes + build config hash). Same inputs → same key.
- **Value** = the compiled artifact (JS bundle, type declarations, source maps).

Before running `tsc` or Rollup for a package, the orchestrator (Turbo, Nx, Bazel) checks the remote store. Cache hit: restore in milliseconds, mark dependent packages unblocked. Cache miss: build normally, then write the artifact to the store for the next run. In a large org, a PR that touches one package skips rebuilding the untouched 95%.

### Perf budget gate

After each non-cached build, the orchestrator runs a budget check: `bundleSizeKb > budgetKb → fail`. The budgets live in a shared config file checked into the repo. Exceeding a budget is a build error — it blocks the CI job and therefore the PR merge. Two outcomes:
1. The dev splits the bundle (code-split, move deps to `peerDependencies`, drop an unused library).
2. The dev deliberately raises the budget (requires a reviewable change in the shared config, leaving an audit trail).

The budget is never silently ignored.

## Walkthrough

The demo simulates a five-package monorepo: `utils → design-sys → auth-lib → marketing → dashboard`, where each package depends on the ones above it in that list. The pipeline always runs in topological order so no package builds before its dependencies are ready.

**Cache toggle badges** — each package row has a `cached / no cache` badge. Click it to toggle whether that package has a remote cache hit before the run. This lets you see the time difference between a hit (120ms restore) and a full build (400–900ms) and compare total pipeline times.

**Run pipeline** — click to start. The pipeline walks the topological order:
- If the package is marked cached, it restores the artifact in 120ms and logs `[cache hit]`.
- Otherwise it simulates the build at its configured duration, then checks the size budget.
- `dashboard` is intentionally over budget (95kb vs 90kb limit) when built from scratch. Watch the CI log: the pipeline logs `BUDGET EXCEEDED` and halts — exactly what CI would do.

**Preset inspector** — each package badge (`util`, `lib`, `app`) is clickable. Clicking it opens the preset inspector panel on the right, showing the exact config options that preset injects. This is the "shared" part: every package of that type gets identical defaults.

**Budget bar** — each row shows a colored progress bar (green → amber near the limit → red over). This gives you a quick visual of which packages are "dangerous" before the pipeline even runs.

**Observing the patterns:**
- Set `dashboard` to cached → the pipeline completes green in ~2.5s total.
- Uncheck `dashboard`'s cache → the pipeline hits the budget gate and blocks.
- Uncheck `utils` → it rebuilds first (its hash changed), invalidating downstream caches — `design-sys` and `auth-lib` rebuild too, because their cache key includes `utils`' output hash.

## Tools

- **Turborepo** — the most common monorepo task runner for JS/TS. `turbo run build` walks the dependency graph in topological order, checks its local or remote cache (Vercel's hosted cache or self-hosted), and parallelizes tasks that have no dependency on each other. Use it when you want a zero-config remote cache on top of an existing npm/yarn workspace.
- **Nx** — a richer monorepo orchestrator with a "project graph", affected-command analysis (`nx affected --target=build`), code generators, and a cloud remote cache. Use when you want tighter scaffolding, module-boundary enforcement, and the `nx affected` workflow for large repos.
- **Vite** — the dev server and build tool (via Rollup under the hood) used by most modern frontend projects. A shared `vite.config.ts` factory function is the standard preset pattern. Use `vite build --watch` in library mode for live component-library iteration.
- **Rollup** — the bundler Vite delegates to for production builds. Relevant directly when you need fine-grained `output.format` control (esm/cjs/iife) for library packages, or when writing a custom plugin.
- **`bundlesize` / `bundlewatch` / `size-limit`** — CLI tools that compare a bundle file's size against a config threshold and exit non-zero if exceeded. Drop them as a `postbuild` script or CI step. `size-limit` additionally runs the bundle through a real download-time simulation and can gate on gzipped or brotli size.
- **Vite bundle visualizer (`rollup-plugin-visualizer`)** — produces an interactive treemap of the bundle. Run after a failed budget gate to find which dependency is the offender. Open the HTML output in a browser; click into any rectangle to see the import chain.
- **`webpack-bundle-analyzer`** — same idea for webpack projects. Use when migrating a legacy webpack app and diagnosing why the bundle is larger than expected after migration.
- **Chrome DevTools → Network panel** — filter by JS, sort by size, look for uncompressed sizes and large first-party bundles. Use when a production page loads slowly and you suspect bundle bloat.
- **`source-map-explorer`** — takes a `.js` + `.js.map` pair and renders a treemap of what's inside a production bundle. Works with any bundler's source maps. Use when the visualizer isn't available (e.g., a CRA build with hidden maps uploaded elsewhere).
- **Turbo remote cache (`TURBO_TOKEN` + `TURBO_TEAM`)** — the environment variables that connect `turbo run` to Vercel's hosted cache. In CI, set these as secrets; locally, run `turbo login`. When a colleague runs the same build on the same commit, they pull from the shared store instead of rebuilding.
- **`nx affected`** — given a base SHA and a head SHA, Nx computes which packages have changed (transitively) and runs tasks only for those. The core CI optimization: a PR touching one library skips rebuilding every unrelated app.
