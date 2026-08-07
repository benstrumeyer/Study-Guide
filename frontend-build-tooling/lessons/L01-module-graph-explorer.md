# Module graph explorer

> A bundler is just a graph algorithm: starting from your entry points, it follows every `import`, builds a map of every file your app needs, transforms them, and emits one or more optimised output files.

## Intuition

Imagine you're packing for a trip. You start from your suitcase (the **entry point**) and think: "I need a shirt. The shirt needs buttons. Buttons come from a shared bag." You write everything down in a list — that list is the **module graph**. Once you have the complete list you fold everything together, discard what you didn't pack, and zip the bag (the **bundle**).

A bundler does exactly this, but for JavaScript files. It starts from one or more HTML files (your pages), reads every `import` it finds, chases each import to its own file, repeats recursively until no new files appear, and then emits the result. The graph is an acyclic directed graph: nodes are files, edges are `import` statements.

## What's actually happening

**Entry points** are the roots of the graph. In a Vite multi-page app you list them in `vite.config.ts` under `build.rollupOptions.input`. Vite passes them to Rollup, its underlying bundler, at build time.

```ts
// vite.config.ts
export default defineConfig({
  build: {
    rollupOptions: {
      input: {
        home:    'pages/home.html',
        about:   'pages/about.html',
        contact: 'pages/contact.html',
      },
    },
  },
});
```

**Resolution** is the bundler reading each file, parsing its `import` / `require` statements, and resolving specifiers to real file paths on disk. `import './utils/format'` becomes `/absolute/path/to/utils/format.js`. Third-party imports like `'axios'` are resolved inside `node_modules/`.

**Transform** is the conversion step: TypeScript → JavaScript, JSX → `React.createElement(...)` calls, modern syntax → syntax the target browsers understand. Vite uses `esbuild` here for speed (Go-native), then hands the result to Rollup for the graph-aware bundling step.

**Chunking** is the bundler deciding how many output files to produce. Naive bundling would put everything in one file — but that means a visitor to `/about` downloads code only needed by `/home`. Rollup's chunk-splitting algorithm groups entry-specific code into per-entry chunks and pulls genuinely shared modules into a common "shared" chunk. Vendor code (third-party `node_modules`) is typically split further so it can be cached separately (it changes rarely).

**Emit** is the final write: each chunk is minified (whitespace and variable names compressed), content-hashed (`home-3f2a8b.js` — the hash changes only when the file content changes, enabling infinite browser caching), and written to `dist/`. Vite also rewrites the HTML files to point `<script src>` at the correct hashed filenames.

## Walkthrough

This PoC walks through a realistic three-page Vite app step by step. The app has:

- **3 entry points** — `home.js`, `about.js`, `contact.js`
- **3 shared utilities** — `format.js` (imported by home + about), `api.js` (imported by home + contact, which itself imports `axios`), `validate.js` (contact only)
- **1 vendor module** — `axios` from `node_modules/`

Stepping through the build reveals:

1. **Config phase** — Vite reads `vite.config.ts` and hands the three entry points to Rollup.
2. **Resolve: home.js** — Parser finds `import './utils/format'` and `import './utils/api'`. Both are queued. The graph now has three nodes.
3. **Resolve: format.js + api.js** — `api.js` imports `axios`, adding the vendor node. `format.js` has no imports — it's a leaf node.
4. **Resolve: about.js** — Imports `format.js`, already in the graph. No duplicate processing.
5. **Resolve: contact.js** — Imports `api.js` (already present) and `validate.js` (new node). Graph is complete: 7 nodes, 6 edges.
6. **Transform** — Every module is converted to plain JS targeting the configured `browserslist`.
7. **Bundle** — Rollup's chunk algorithm sees that `format.js`, `api.js`, and `validate.js` are each imported by more than one entry (or by a module that is). They're pulled into a `shared` chunk. `axios` is a vendor chunk. Each page gets its own entry chunk containing only that page's unique code.
8. **Emit** — Five files written to `dist/`, all minified and hashed. The total is smaller than the sum of raw sources because minification strips whitespace and renames local variables.

The module graph cards dim until the bundler discovers them, and lit cards with a ring are actively being processed. The output panel populates only when chunks are finalized — exactly when it would in a real build.

## Tools

- **Vite** — the build tool this PoC demonstrates; its `defineConfig` and `build.rollupOptions.input` are the two knobs you reach for in a multi-page setup. Use it for any greenfield frontend project; start a build with `vite build`.
- **Rollup** — Vite's underlying bundler for production; handles resolution, chunk-splitting, and emit. Reach for Rollup's config directly when you need fine-grained chunk control or a custom plugin.
- **esbuild** — the transformer Vite uses in dev and transform phases; written in Go, orders of magnitude faster than Babel for the TS→JS step. You interact with it indirectly through Vite, but know it's there when you're diagnosing transform performance.
- **`vite build --watch`** — reruns the full build on every file save; useful for library builds where you want to verify the output files, not just the dev server.
- **`rollup-plugin-visualizer`** (or `vite-bundle-visualizer`)** — generates a sunburst / treemap of your bundle by chunk and module. Open `dist/stats.html` after the build to see which modules are largest and whether shared chunks are splitting correctly. Use this whenever a bundle feels unexpectedly large.
- **Chrome DevTools → Network panel** — after opening a built app, check which `.js` files load, their sizes, and whether the browser returns `304 Not Modified` on second load (content hashes working). Essential for confirming that chunking is actually saving bandwidth.
- **Chrome DevTools → Sources panel → "Page" tree** — lets you browse the original source via source maps; shows you exactly which source file each line of the bundle came from.
- **`vite preview`** — serves the `dist/` folder locally so you can test the production build before deploying; bypasses the dev server entirely.
