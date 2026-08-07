# Frontend Build Tooling

## The ladder

1. [Module graph explorer](./lessons/L01-module-graph-explorer.md) — A bundler is a graph walk from entry points through resolve, transform, chunk, minify and emit.
2. [Dev server vs prod build](./lessons/L02-dev-vs-prod-build.md) — The dev server serves native ESM unbundled while the prod build hands the graph to Rollup, and build-time env constants delete dev-only branches.
3. [Code splitting & tree-shaking](./lessons/L03-code-splitting-tree-shaking.md) — Dynamic imports cut the graph into on-demand chunks, and static ESM analysis drops dead exports unless CJS, missing sideEffects, or a CJS barrel defeats it.
4. [CSS pipeline](./lessons/L04-css-pipeline.md) — Utility CSS, CSS Modules and runtime CSS-in-JS priced against each other at build time and per render.
5. [Source maps & polyfills](./lessons/L05-source-maps-polyfills.md) — Four source-map modes ranked by what they expose, plus core-js/preset-env/browserslist making browser support a bundle-size decision.
6. [Bundler comparison](./lessons/L06-bundler-comparison.md) — Vite, webpack, esbuild, Rollup, Turbopack and Rspack compared on dev speed, prod optimization, config complexity, ecosystem and HMR.
7. [Rendering-mode explorer](./lessons/L07-rendering-mode-explorer.md) — CSR, SSG, SSR and streaming SSR as four positions on when HTML is produced, measured by TTFB and LCP.
8. [Custom Plugins & Module Federation](./lessons/L08-custom-plugins-federation.md) — The five Rollup hooks that make a bundler programmable, plus runtime module federation where host and remote are joined by a URL.
9. [Org build platform](./lessons/L09-shared-config-presets.md) — Shared config presets per package type, a hash-keyed remote build cache, and a size-budget gate that fails CI.
10. [Islands & partial hydration](./lessons/L10-islands-partial-hydration.md) — Static HTML by default with per-island hydration strategies, resumability, and choosing an architecture by content-to-interactivity ratio.

## Reference

- [Rubric](./rubric.md) — rate yourself
- [Concepts](./concepts.md) — the route up
- [Dictionary](./dictionary.md) — every term
