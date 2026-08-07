# Bundler comparison

> Six bundlers — Vite, webpack, esbuild, Rollup, Turbopack, Rspack — each built on different tradeoffs; picking the wrong one costs your team months of pain.

## Intuition

Think of bundlers as kitchens. Every kitchen takes the same raw ingredients (your source files) and plates the same final dish (a browser-ready output). The difference is *how* the kitchen is run:

- **esbuild / Turbopack** are tiny, ruthlessly efficient short-order kitchens — one chef, high-speed gas burner (Go or Rust). They plate fast but don't do fancy reductions.
- **webpack** is a professional catering operation — slow to staff up, but every possible dietary requirement is covered by some plugin. The complexity is the cost.
- **Vite** is a hybrid: a native-ESM snack bar for development (no cooking required — serve ingredients straight from the shelf) and a Rollup fine-dining kitchen for production.
- **Rollup** is a specialist pastry kitchen — exquisite tree-shaking output, perfect for libraries, but you won't run a full restaurant from it.
- **Rspack** is the same catering operation as webpack but rebuilt with a Rust engine — same menu, faster kitchen.

## What's actually happening

Every bundler does two conceptually separate jobs: **dev serving** and **prod building**. The tools have taken very different positions on each.

### Dev serving

The old approach (webpack): bundle all your modules into one giant CJS file on disk, watch for changes, re-bundle, push to the browser. This scales poorly — every change touches the whole bundle.

Vite's insight: the browser already understands ES modules. In dev, Vite skips bundling entirely and serves each module as a separate file over HTTP. HMR only invalidates the changed module's boundary. Cold start goes from seconds to milliseconds, independent of project size.

esbuild and Turbopack bundle, but in a language (Go / Rust) that is 10–100× faster than Node.js for CPU-bound work — so even a full bundle completes in tens of milliseconds.

### Prod building

Dev-server speed doesn't matter in production; every byte that reaches the user does. Prod builds need:

- **Tree-shaking** — dead code elimination. Requires static ESM imports; CJS `require()` defeats it. Rollup invented this; Vite inherits it. webpack does it too but CJS leakage is a common failure mode.
- **Code splitting** — lazy-loaded chunks so the user only downloads what they need for the current route. Every mature bundler supports dynamic `import()`.
- **Minification** — Rollup uses terser by default; Vite uses esbuild for minification (fast); webpack can use both; esbuild's own minifier is the fastest.
- **Chunk hashing** — stable cache-busting filenames. All bundlers produce `[hash]` in filenames.

### Module formats

| Bundler | Dev format | Prod format |
|---------|-----------|------------|
| Vite | Native ESM (unbundled) | Rollup ESM chunks |
| webpack | CommonJS bundle | Optimized CJS/ESM chunks |
| esbuild | ESM or CJS bundle | ESM / CJS (limited splitting) |
| Rollup | ESM | ESM / CJS / UMD |
| Turbopack | Incremental ESM graph | ESM chunks (maturing) |
| Rspack | webpack-compat CJS | webpack-compat chunks |

### When to pick each

- **Vite** — new React/Vue/Svelte app, or anything that is not a legacy webpack codebase. Best DX by far.
- **webpack** — you have an existing webpack config with hundreds of plugins and loaders you cannot replace, or you need Module Federation v1.
- **esbuild** — building a library or CLI tool; or as the pre-bundler/minifier inside another build system (this is exactly how Vite uses it).
- **Rollup** — publishing an npm library. Best tree-shaking, cleanest ESM output, multiple format targets in one config.
- **Turbopack** — you are fully committed to Next.js and want the fastest possible HMR on large apps.
- **Rspack** — you have an existing webpack app and want 5–10× faster builds without rewriting your config.

## Walkthrough

The demo lets you pick any two bundlers and compare them across four views.

**Axes** — five dimensions plotted as horizontal bars: dev-server speed, prod optimization quality, config complexity (lower = simpler), ecosystem size, and HMR speed. Hover a row to highlight both bundlers' scores simultaneously. This is the primary decision surface: most teams should start with the axes that matter for their project before looking at any other metric.

**Bundle analyzer** — a simulated chunk breakdown for a medium React app (5 routes, 3 lazy chunks). Each file is shown as a proportional bar so you can see the output shape: webpack and Rspack produce named vendor chunks, esbuild produces a single file (no splitting), Rollup produces content-hashed filenames. Total bundle size is comparable across all bundlers — the difference is structure, not raw size.

**Build timing** — cold-start times for the same hypothetical app. esbuild and Turbopack are in the tens-to-low-hundreds of milliseconds; webpack sits at 8s+ cold. The head-to-head multiplier at the bottom makes the gap concrete. These are representative figures — real numbers depend on your machine and project size.

**Detail** — implementation language, module format used in dev and prod, and a curated strengths/weaknesses list. "Written in Rust/Go" matters because the JS engine GC and single-thread ceiling cap every webpack and Rollup build; Rust and Go don't have either constraint.

Swap the two bundlers at any point with the "Swap" button to flip the comparison.

## Tools

- **`vite build --report`** — generates a rollup-plugin-visualizer treemap; use it to find which dependency is eating your bundle and why tree-shaking failed.
- **`webpack-bundle-analyzer`** — interactive zoomable treemap of every module inside each webpack chunk; run it with `npx webpack-bundle-analyzer stats.json` on a stats file produced with `--profile --json`.
- **`esbuild --metafile=meta.json` + `bundle-buddy`** — esbuild's metafile records every input → output mapping; paste it into `esbuild.github.io/analyze` for a visual treemap.
- **`rollup-plugin-visualizer`** — same concept for Rollup (and Vite, which reuses it via `vite-plugin-visualizer`).
- **Chrome DevTools → Network panel** — the ground truth for what actually loads in the browser; filter by JS/CSS and sort by size to find unexpectedly large chunks. Use Coverage (Cmd+Shift+P → "Show Coverage") to see what percentage of each chunk is actually executed.
- **`source-map-explorer`** — pass any `.js` + its `.map` file to get a treemap of which original source contributes which bytes; bundler-agnostic and essential for diagnosing "why is this chunk so big?"
- **`bundlesize` / `size-limit`** — CI tools that fail the build when a chunk exceeds a declared budget; catches regressions before they ship.
- **`turbopack --profile` / Next.js trace viewer** — Turbopack emits `.ndjson` traces compatible with Chrome's tracing UI; shows exactly where build time is spent across the incremental graph.
- **`rspack --profile`** — produces a webpack-compatible stats JSON; load it in `webpack-bundle-analyzer` for the same treemap workflow you already know from webpack.
