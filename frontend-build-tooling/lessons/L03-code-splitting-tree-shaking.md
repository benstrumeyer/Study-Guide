# Code splitting & tree-shaking

> Two bundler techniques that shrink what the browser downloads: code splitting sends only the code needed right now, and tree-shaking removes dead code that is never called — but tree-shaking has landmines.

## Intuition

**Code splitting** is like a city library that keeps popular books on the ground floor and rare ones upstairs. You only climb the stairs when you actually need a rare book — nobody carries the whole library in from the parking lot just to read one chapter.

**Tree-shaking** is like buying a Lego set and throwing away the pieces you did not use. The box (your `utils` library) contained 200 bricks; you only built a car that needed 12. Shaking out the unused 188 bricks means your finished model is lighter. But here is the trick: if the instruction manual is written in a language the factory (bundler) cannot read statically — CommonJS's `require()` is exactly that — it plays it safe and keeps all 200 bricks, even if you only needed 12.

## What's actually happening

### Code splitting

A bundler starts from an **entry point** and builds a **module graph** — every file imported by every file, recursively. Without splitting, it emits one giant JS file. Code splitting tells the bundler to cut that graph at boundaries you specify:

- **Static `import` at the top of a file** → always ends up in the same chunk as the importer (or in a shared chunk).
- **Dynamic `import('./Dashboard')`** → the bundler emits `Dashboard` as its own file, fetched on demand by the browser.
- **`React.lazy(() => import('./Dashboard'))`** wraps a dynamic import in a React-friendly `Suspense` boundary so the UI can render a fallback while the chunk loads.

The result: your initial HTML+JS payload is small. Each route's chunk is only fetched when the user navigates there. The browser's network tab shows each chunk arriving on demand — that is what "network-panel proof" means.

### Tree-shaking

Tree-shaking relies on **static analysis** of `import` / `export` statements. Because ESM syntax is resolved at **parse time** (not at runtime), the bundler can build a reachability graph: which exports are actually used by any entry? Unused exports are **dead code** and are eliminated.

Three things defeat tree-shaking:

1. **CommonJS (`require` / `module.exports`)** — `require` is a function call; which module it loads can only be known at runtime. The bundler cannot statically trace it, so it keeps everything.
2. **A missing `"sideEffects": false` in `package.json`** — without this flag, the bundler must assume every module might mutate globals, inject CSS, or do other work on import. It keeps it all to avoid breaking those side effects.
3. **Indirect re-exports that pass through CJS at any point** — even if *your* code is pure ESM, if a barrel `index.js` in a dependency uses `require`, the whole barrel is opaque.

Pure ESM barrels (`export * from './date.js'`) **are** tree-shakeable — Rollup and Vite trace re-exports statically.

## Walkthrough

The demo has two panels.

### Code splitting panel

Click a route button (`/home`, `/dashboard`, `/settings`). Each simulates navigating to a React component wrapped in `React.lazy()`. Watch the network-panel columns:

- **main bundle** is marked "loaded on page start" — it was fetched when the app first loaded.
- The route chunk starts with a zero-width bar. When you navigate, Suspense shows a fallback while the chunk is "fetching", then the bar fills green and the route renders.
- Routes you have not visited still show an empty bar and "not yet fetched" — proving the initial load never included them.
- The "Loaded so far / total" counter shows how much bandwidth the lazy approach saved on initial load.

### Tree-shaking panel

Pick any of the four scenarios to see what ends up in the bundle:

- **ESM direct import** — bundler traces `formatDate` only; the other four functions are eliminated. Bundle: 0.4 KB.
- **ESM barrel** — a pure-ESM re-export barrel is still statically traceable. Same result: 0.4 KB.
- **CJS barrel** — the barrel uses `require`. The bundler cannot trace it. All five functions are included: 4.8 KB. This is the scenario you hit when you `import { one thing } from 'some-big-library'` and notice the bundle barely shrinks.
- **Missing `sideEffects: false`** — even with ESM, the absent flag causes the bundler to treat every module as potentially side-effectful. Everything is kept.

The bundle-size bar changes colour (green = tree-shaken, red = defeated) and width to make the size delta visceral.

### Edge cases to notice

- Navigating to the same route twice does not re-fetch — the chunk is cached by the browser (and by the module registry). The bar stays full.
- "Reset" clears the loaded state to replay the waterfall from scratch.
- In a real Vite build, `vite build --report` generates a treemap you can open in a browser (`dist/stats.html`) to inspect exactly which modules landed in which chunk — the visual equivalent of this panel.

## Tools

- **Vite** — the bundler behind this PoC. Uses Rollup under the hood for prod builds. Configure `build.rollupOptions.output.manualChunks` to override automatic chunk boundaries. Use when: you need fast HMR in dev and a Rollup-quality prod bundle.
- **Rollup** — the underlying bundler Vite delegates to for production. Pioneered tree-shaking for JS. Use directly when: you are authoring a library (not an app), because it emits cleaner ESM output.
- **`React.lazy()` + `Suspense`** — the React API for code-split components. `lazy` wraps a dynamic `import()` call; `Suspense` provides the loading fallback. Use when: a component is large or route-specific and should not inflate the initial bundle.
- **dynamic `import()`** — the native JS mechanism for on-demand module loading. Works in any bundler. The bundler detects it at build time and emits a separate chunk. Use when: you want to defer any large module (a chart library, a rich-text editor, a PDF renderer).
- **`"sideEffects": false` in `package.json`** — tells the bundler that no module in this package runs code on import. Required for library authors to enable tree-shaking in consumer apps. Use when: you publish a utility library; if omitted, consumers pay for code they never call.
- **Chrome DevTools → Network panel** — filter by "JS" to see each chunk file arrive on demand; its "Initiator" column shows the dynamic import call. Use it to verify that route-splitting is actually working in production.
- **Chrome DevTools → Coverage panel** — shows the percentage of each JS file actually executed. Red (unused) bytes in your main bundle are code-splitting opportunities. Use it to find the highest-value splits.
- **`vite build --report` / `rollup-plugin-visualizer`** — generates an interactive treemap of your bundle. Use it to find unexpectedly large modules, accidental CJS inclusions, and duplicated dependencies across chunks.
- **`bundlephobia.com`** — checks a npm package's size and whether it is tree-shakeable before you install it. Use it when evaluating a new dependency.
- **`source-map-explorer`** — given a source map, breaks down exactly which source file contributed how many bytes to a bundle. More precise than treemaps when debugging a specific bundle size regression.
