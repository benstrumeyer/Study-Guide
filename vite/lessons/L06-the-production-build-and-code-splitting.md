# The Production Build and Code Splitting
> **Bundling for the browser**: why shipping raw ESM to production is a trap, and how Vite's build pipeline splits your code into cache-friendly chunks

**Tier:** Intermediate  ·  **Lesson handle:** Convert a route to a dynamic `import()` to produce a separate chunk, configure chunk-splitting (`codeSplitting` groups under Rolldown) to isolate vendor code, run the build, and read the emitted chunk map to confirm the split and explain why it improves load.

---

## Intuition

Picture a shipping warehouse. During the day, workers run around grabbing individual items to fill orders — that is Vite's dev server: one file at a time, served on demand, fast because nothing waits for the whole warehouse to be inventoried first. But when a cargo ship arrives to export goods, no sensible logistics manager loads ten thousand loose items one by one through a narrow gangway. They palletize: group items, shrink-wrap the pallets, weigh and label them, and stack them in a hold where a crane can lift whole pallets at once. That is what a production build does.

The dev server's "one file on demand" model works because the browser and the local server are both on your machine — latency is effectively zero and request overhead is negligible. Over a real network, each HTTP/2 request still costs round-trip time plus TCP congestion-window ramp-up, and there is a practical limit on how many parallel requests a browser will actually pipeline before they queue up. A React app with hundreds of source files, each importing two or three others, becomes a waterfall of hundreds of round trips. On a phone on LTE that is several seconds of white screen.

Bundling collapses the waterfall. It also enables two things that are impossible on raw source: **tree-shaking** (dead-code elimination across the whole graph, because the bundler sees every import) and **minification** (rename every variable to one character; the bundler knows nothing external references them by name). A minified, tree-shaken, gzipped bundle that takes 400 ms to load beats a beautiful zero-config dev experience that takes 4 seconds on a mobile network every time.

So Vite wears two hats on purpose: a native-ESM dev server that skips bundling entirely, and a full bundler for production. Understanding that split — and why each choice is correct for its context — is the mental model this lesson builds on.

---

## What's actually happening

### The bundler: Rollup historically, Rolldown in Vite 8

Vite has always used a real bundler for `vite build`. In versions through Vite 7, that bundler was **Rollup**, a mature JavaScript bundler well-regarded for tree-shaking and its plugin API. Pre-bundling of dependencies used **esbuild** (a separate, fast Rust/Go tool) to handle the CJS-to-ESM conversion described in L03.

**Vite 8 (released March 2026)** replaced both Rollup and esbuild with **Rolldown**, a single Rust-based bundler. Rolldown is designed to be API-compatible with Rollup's plugin interface while being dramatically faster — real-world reports show build times shrinking from tens of seconds to low single digits on large codebases. Rolldown is maintained by the VoidZero team (the same people behind Vite) and powers both the production bundler and the dependency pre-bundler in Vite 8.

The practical consequence for you: in Vite 7 and earlier you reached the bundler via `build.rollupOptions`. In Vite 8 that key is **deprecated** and you use `build.rolldownOptions` instead. The `manualChunks` property inside `output` (both object and function forms) is gone in Vite 8; the replacement is `build.rolldownOptions.output.codeSplitting`.

Always verify exact API names and defaults against the current [Vite docs](https://vite.dev/config/build-options) and [Rolldown docs](https://rolldown.rs/) — these moved quickly through 2025-2026.

### Why a production build still exists even though ESM is native

Modern browsers all support `<script type="module">` and dynamic `import()`. You could, in principle, ship source. In practice:

1. **Request waterfalls.** A deep import graph causes sequential fetches: browser fetches `main.js`, discovers it imports `router.js`, fetches that, discovers it imports five more modules, fetches those... each step blocks on the previous. A bundler computes the whole graph ahead of time and flattens it.
2. **No tree-shaking on the wire.** Without a build step, you ship entire modules even if you use one function from them. Tree-shaking requires static analysis of the full import graph, which only the bundler has.
3. **Minification requires renaming.** Renaming `unusedHelperFormatDate` to `a` is safe only if you know no external code references it by that name. The bundler knows this; the browser does not.
4. **Compression is more effective on concatenated code.** gzip finds repeated patterns across a large file more effectively than across many small files, so a bundle compresses better than the same code fragmented.

### The chunk model

A **chunk** is one output JS file. The bundler produces multiple chunks when:

- **Dynamic imports** (`import('./SomePage')`) create a natural split point — the bundler will produce a separate chunk for anything only reachable through a dynamic import.
- **Code splitting configuration** tells the bundler to group certain modules together into a named chunk regardless of whether they are statically or dynamically imported.

At runtime, when the browser encounters a dynamic `import('./SomePage')`, it triggers a real network fetch for that chunk — the browser only pays for it when it is needed.

### Automatic code splitting via dynamic import

The simplest and most semantically correct way to split your code is to use `import()` at call sites where you actually defer loading:

```js
// router.js — lazy-loading a route
const AboutPage = () => import('./pages/About.jsx')
```

The bundler sees this, recognizes that `About.jsx` and its transitive dependencies are only needed when `AboutPage` is called, and emits them into a separate chunk. No configuration required. This is called **automatic** or **entry-point-driven** code splitting.

### Manual chunk grouping with `codeSplitting` (Vite 8 / Rolldown)

Automatic splitting handles routes perfectly, but it does not know about your caching strategy. Consider: your app's source code changes with every deploy, but `react`, `react-dom`, and your UI library are locked to a specific version for weeks or months. If they all land in one chunk, every deploy invalidates the browser's cache for your vendor libraries too.

The solution is a **vendor chunk**: a separate output file containing only third-party dependencies. Because its content is stable between deploys, browsers can serve it from cache even after you push new app code. Only your app code chunk changes, and it is typically much smaller than the vendor libraries.

In Vite 8 / Rolldown, you achieve this with `codeSplitting.groups`:

```js
// vite.config.js
import { defineConfig } from 'vite'

export default defineConfig({
  build: {
    rolldownOptions: {
      output: {
        codeSplitting: {
          groups: [
            {
              name: 'vendor',
              test: /node_modules/,
              priority: 10,
            },
          ],
        },
      },
    },
  },
})
```

Each group object accepts:
- `name` — the chunk filename stem (e.g. `vendor` → `vendor-[hash].js`)
- `test` — a RegExp matched against each module's file path
- `priority` — when a module matches multiple groups, higher priority wins
- `minSize` / `maxSize` — size thresholds; Rolldown will further split a group if the matched content exceeds `maxSize` (this is a target, not a hard limit — a single large module may still produce a chunk above `maxSize`)

> **Note:** Always check the [Rolldown codeSplitting docs](https://rolldown.rs/in-depth/manual-code-splitting) for the current field list. The API was stabilizing through early 2026.

### Minification

In Vite 8, JS minification defaults to **Oxc Minifier** (`build.minify: 'oxc'`), which is substantially faster than esbuild or Terser. CSS minification defaults to **Lightning CSS**. You can override either:

```js
build: {
  minify: 'terser',        // if you need Terser-specific options
  cssMinify: 'esbuild',    // or 'lightningcss' (default)
}
```

Set `minify: false` to disable minification entirely — useful when you need readable output to debug a build problem.

### Source maps

```js
build: {
  sourcemap: true,      // separate .map files alongside each chunk
  sourcemap: 'inline',  // base64-encoded, appended to each chunk
  sourcemap: 'hidden',  // separate files, but no //# sourceMappingURL comment
}
```

`hidden` is the right choice when you want source maps for error tracking services (Sentry, Datadog) without exposing them to end users via the browser DevTools.

### build.target

```js
build: {
  target: 'baseline-widely-available', // default; targets Chrome 111+, Edge 111+, Firefox 114+, Safari 16.4+
  target: 'esnext',                    // minimal transpilation, assumes cutting-edge browsers
  target: 'es2015',                    // widest compatibility; lowest supported target
}
```

`baseline-widely-available` is computed from the Baseline Widely Available snapshot dated 2026-01-01. Verify current browser list in the Vite docs — the exact browsers may shift between Vite major versions.

### Modulepreload injection

When the bundler emits a chunk that is imported by another chunk, Vite automatically injects `<link rel="modulepreload">` tags into `index.html` for all **statically known** chunk dependencies. This tells the browser to fetch those chunks eagerly, in parallel, before it has even parsed and executed the entry chunk — eliminating the otherwise inevitable sequential fetch chain.

For dynamic imports (the ones that become lazy chunks), Vite generates a small preload-dispatch wrapper: when your code calls `import('./About')`, Vite's generated runtime also fires off `modulepreload` requests for everything `About`'s chunk statically imports, so those arrive before the browser needs them.

A **modulepreload polyfill** is injected by default into each `index.html` entry to support browsers that lack the `modulepreload` attribute. You can disable it:

```js
build: {
  modulePreload: { polyfill: false }
}
```

Only do this if you are confident your target browsers all support `modulepreload` natively, or if you have measured the polyfill as a problem.

### Reading the build output

When you run `vite build`, the terminal prints a chunk map:

```
dist/assets/index-BkXmO9.js       142.30 kB │ gzip: 45.10 kB
dist/assets/vendor-DqLmN7.js      312.50 kB │ gzip: 98.40 kB
dist/assets/About-CvJkP2.js         8.20 kB │ gzip:  3.10 kB
dist/assets/Contact-EwRpQ8.js       5.60 kB │ gzip:  2.20 kB
dist/assets/index-BHlKp1.css       14.20 kB │ gzip:  3.80 kB
```

Each row is one emitted file. Reading this output:

- The hash suffix (the random-looking string before `.js`) is derived from the chunk's content. If the chunk content does not change between builds, the hash does not change, and the browser's cache entry stays valid.
- `index-xxx.js` is typically the entry chunk — your `main.js` and everything it statically imports that was not pulled into another group.
- `vendor-xxx.js` is your vendor group — stable between deploys.
- `About-xxx.js` and `Contact-xxx.js` are lazy route chunks — loaded only when the user navigates to those routes.
- The gzip column matters more than the raw size column: that is what travels over the wire. A 300 kB vendor chunk that gzips to 95 kB is a very different user experience than one that gzips to 200 kB.

Vite emits a warning when any uncompressed chunk exceeds `build.chunkSizeWarningLimit` (default: 500 kB). This is a signal, not an error — but treat it seriously on mobile.

---

## The workflow (copy this)

**Goal:** Introduce a lazy route, isolate vendor libraries into a stable chunk, build, and verify the chunk map.

1. **Scaffold or open an existing Vite app** with at least two "page" components. If starting fresh:
   ```bash
   npm create vite@latest splitting-demo -- --template react
   cd splitting-demo
   npm install
   ```

2. **Create two page components** if they do not exist:
   ```bash
   # src/pages/Home.jsx
   # src/pages/About.jsx
   ```

3. **Make the router use dynamic imports** so each page is a lazy chunk:
   ```js
   // src/App.jsx
   import { lazy, Suspense } from 'react'
   const Home  = lazy(() => import('./pages/Home'))
   const About = lazy(() => import('./pages/About'))

   export default function App() {
     const path = window.location.pathname
     return (
       <Suspense fallback={<p>Loading…</p>}>
         {path === '/about' ? <About /> : <Home />}
       </Suspense>
     )
   }
   ```

4. **Configure chunk splitting** in `vite.config.js`:
   ```js
   import { defineConfig } from 'vite'
   import react from '@vitejs/plugin-react'

   export default defineConfig({
     plugins: [react()],
     build: {
       sourcemap: true,
       rolldownOptions: {
         output: {
           codeSplitting: {
             groups: [
               {
                 name: 'vendor',
                 test: /node_modules/,
                 priority: 10,
               },
             ],
           },
         },
       },
     },
   })
   ```

   > **Vite 7 users:** Use `build.rollupOptions.output.manualChunks` instead. See the Pitfalls section for the Vite 7 equivalent.

5. **Run the production build:**
   ```bash
   npm run build
   ```

6. **Read the chunk map** printed to the terminal. Confirm you see:
   - An `index-[hash].js` (entry chunk)
   - A `vendor-[hash].js` (vendor group)
   - A `Home-[hash].js` and `About-[hash].js` (lazy route chunks)

7. **Preview the production build** and open DevTools → Network:
   ```bash
   npm run preview
   ```
   Navigate to `/` — confirm that only `index-xxx.js`, `vendor-xxx.js`, and `Home-xxx.js` are fetched. Navigate to `/about` — confirm that `About-xxx.js` is fetched on demand, not on initial load.

8. **Simulate a code change:** Edit `Home.jsx`, rebuild, and note that `index-xxx.js` changes hash but `vendor-xxx.js` does not. That is the caching win.

---

## Produce the artifact

Below is the complete `vite.config.js` for this lesson's setup. Fill in the `groups` array to match your project's actual dependency structure.

```js
// vite.config.js
import { defineConfig } from 'vite'
import react from '@vitejs/plugin-react'

export default defineConfig({
  plugins: [react()],

  build: {
    // Emit separate source map files (do not expose in production; use 'hidden' instead)
    sourcemap: 'hidden',

    // Warn when any uncompressed chunk exceeds this (kB)
    chunkSizeWarningLimit: 500,

    rolldownOptions: {
      output: {
        codeSplitting: {
          // Global minimum chunk size in bytes before Rolldown merges small chunks.
          // Tune based on your network target; check Rolldown docs for current default.
          // minSize: 20_000,

          groups: [
            // Vendor: all node_modules — stable between deploys, long cache TTL
            {
              name: 'vendor',
              test: /node_modules/,
              priority: 10,
            },

            // Example: split a large UI library into its own chunk
            // {
            //   name: 'ui',
            //   test: /node_modules\/@mui/,
            //   priority: 20,   // higher than vendor so it matches first
            // },
          ],
        },
      },
    },
  },
})
```

And the lazy route wiring:

```js
// src/App.jsx — route-level code splitting with React.lazy
import { lazy, Suspense } from 'react'

// Each lazy() call becomes a separate chunk in the build output.
// The browser will not fetch these files until the Suspense boundary renders.
const Home    = lazy(() => import('./pages/Home'))
const About   = lazy(() => import('./pages/About'))
const Contact = lazy(() => import('./pages/Contact'))

export default function App() {
  const path = window.location.pathname

  let Page
  if (path === '/about')   Page = About
  else if (path === '/contact') Page = Contact
  else                     Page = Home

  return (
    <Suspense fallback={<div>Loading page…</div>}>
      <Page />
    </Suspense>
  )
}
```

Expected build output (exact hashes and sizes will differ):

```
dist/assets/index-BkXmO9.js       28.40 kB │ gzip:  9.80 kB
dist/assets/vendor-DqLmN7.js     142.10 kB │ gzip: 45.60 kB
dist/assets/Home-CvJkP2.js         1.80 kB │ gzip:  0.90 kB
dist/assets/About-EwRpQ8.js        1.20 kB │ gzip:  0.70 kB
dist/assets/Contact-FxSpR3.js      0.90 kB │ gzip:  0.60 kB
dist/assets/index-BHlKp1.css       3.40 kB │ gzip:  1.20 kB
```

The `vendor-xxx.js` hash should remain stable across rebuilds as long as you do not update your dependencies.

---

## Pitfalls

### Using `rollupOptions` in Vite 8

**Symptom:** You copy a config from a tutorial that uses `build.rollupOptions`, and Vite emits a deprecation warning or the option has no effect.

**Fix:** Replace `build.rollupOptions` with `build.rolldownOptions`. In Vite 8, `rollupOptions` is deprecated and will eventually be removed. The shape of the options object is similar but not identical — `output.manualChunks` is gone; use `output.codeSplitting.groups` instead.

---

### Using `manualChunks` in Vite 8

**Symptom:** Your `vite.config.js` has `output.manualChunks: { vendor: ['react', 'react-dom'] }` and Vite 8 throws an error or ignores it.

**Fix:** The object form of `manualChunks` was removed in Vite 8. Migrate to `codeSplitting.groups`:

```js
// Vite 7 (still valid if you have not upgraded)
build: {
  rollupOptions: {
    output: {
      manualChunks: {
        vendor: ['react', 'react-dom'],
      },
    },
  },
}

// Vite 8 equivalent
build: {
  rolldownOptions: {
    output: {
      codeSplitting: {
        groups: [
          {
            name: 'vendor',
            test: /node_modules[\\/](?:react|react-dom|scheduler)/,
            priority: 10,
          },
        ],
      },
    },
  },
}
```

---

### Vendor chunk invalidating on every deploy

**Symptom:** You added a vendor group but its hash changes on every build even when you did not update dependencies.

**Cause:** Something that changes with every build (a timestamp, a build ID, or a frequently changing module) leaked into the vendor chunk because its import graph touches it.

**Fix:** Audit what modules your `test` regex is matching. Use `console.log` or a build analyzer (see the Going Deeper section) to inspect which modules end up in each chunk. Make your group's `test` regex more specific so it only captures true third-party dependencies.

---

### Dynamic import routes not appearing as separate chunks

**Symptom:** You wrote `import('./pages/About')` but the build output shows no separate `About-xxx.js`.

**Cause 1:** The import is inside a function that is itself statically reachable and gets inlined. Check whether the dynamic import is truly dynamic (inside a callback or conditional) versus immediately invoked.

**Cause 2:** The module is very small and Rolldown's `minSize` threshold merged it into the entry chunk. Try building with `--debug` or inspect via a bundle analyzer. You can lower `codeSplitting.minSize` (or set it to `0`) to force every dynamic import to produce its own chunk.

**Cause 3:** You are using a router that pre-imports everything as a static import and wraps it in its own abstraction. Verify your router's lazy-loading pattern matches the framework's documented approach.

---

### All code ending up in a single chunk

**Symptom:** The build output shows only one JS file, no matter what you configure.

**Cause:** Setting `codeSplitting: false` (or `build.rolldownOptions.output.codeSplitting: false`) tells Rolldown to inline all dynamic imports. This is useful for very specific scenarios (certain embedding contexts) but almost never what you want for an app.

**Fix:** Remove the `false` override, or set it back to `true` (the default).

---

### `chunkSizeWarningLimit` warning but build succeeds

**Symptom:** Terminal shows "chunk exceeds the configured limit" but the build output looks fine.

**Clarification:** This is a warning, not an error. The build succeeds. The warning is telling you that the named chunk, uncompressed, is large enough that it may block the browser's main thread while parsing. For most apps, the gzip size matters more than the raw size. Still, investigate: either increase `chunkSizeWarningLimit` if you are comfortable with the chunk size, or split the chunk further.

---

### Source maps in the wrong place

**Symptom:** You set `sourcemap: true` and users can see your original source in DevTools.

**Fix:** Use `sourcemap: 'hidden'` for production builds. Separate `.map` files are emitted (upload them to your error tracker), but no `//# sourceMappingURL` comment points to them, so browsers will not load them. Only use `sourcemap: true` in staging or internal builds.

---

## Terms used

**Chunk** — One output JavaScript file produced by the bundler. An app can produce many chunks; the browser fetches each chunk at most once per content hash.

**Content hash** — A short fingerprint of a chunk's content, embedded in the filename (e.g. `vendor-DqLmN7.js`). Unchanged content → unchanged hash → browser cache hit.

**Tree-shaking** — Dead-code elimination. The bundler removes exports that are never imported anywhere in the reachable module graph. Only possible with static `import`/`export` syntax.

**Dynamic import** — `import('./Module')`, which returns a Promise. The bundler turns this into a lazy chunk boundary; the browser fetches the chunk on demand.

**Code splitting** — The bundler's mechanism for producing multiple output chunks, either automatically (from dynamic import boundaries) or manually (from `codeSplitting.groups` configuration).

**Vendor chunk** — A chunk containing only third-party libraries from `node_modules`. Stable between deploys, enabling long cache TTLs.

**`codeSplitting.groups`** — Rolldown's replacement for Rollup's `manualChunks`. An array of objects that map module paths (via `test` regex) to named output chunks.

**Rolldown** — The Rust-based bundler that replaced both Rollup and esbuild in Vite 8. It powers both the production build and dependency pre-bundling in a single engine.

**Rollup** — The JavaScript bundler that powered Vite's production builds in versions 1–7. Its plugin API influenced Rolldown's design.

**`modulepreload`** — A `<link>` rel value that tells the browser to fetch and compile a JS module before it is imported. Vite injects these automatically for statically known chunk dependencies.

**Modulepreload polyfill** — A small runtime injected by Vite into `index.html` that implements `modulepreload` behavior for browsers that do not natively support the attribute. Enabled by default.

**`build.target`** — The browser compatibility level the bundler targets when transpiling syntax. Defaults to `'baseline-widely-available'` in Vite 8 (Chrome 111+, Edge 111+, Firefox 114+, Safari 16.4+).

**`sourcemap: 'hidden'`** — Emit source map files but suppress the in-bundle comment that would expose them to browser DevTools. Use for production error-tracking without exposing source.

**`chunkSizeWarningLimit`** — A threshold (default 500 kB, uncompressed) above which Vite warns that a chunk may be too large for good parse performance.

---

## Going deeper

### Bundle analysis

Reading the terminal's chunk map gives you sizes and names. For a visual breakdown of which modules live inside which chunk and how much space each takes, use a bundle analyzer. The most popular option for Vite is `rollup-plugin-visualizer`:

```bash
npm install --save-dev rollup-plugin-visualizer
```

```js
import { defineConfig } from 'vite'
import { visualizer } from 'rollup-plugin-visualizer'

export default defineConfig({
  plugins: [
    visualizer({ open: true }),  // opens a treemap in your browser after build
  ],
})
```

Run `vite build` and the treemap opens automatically. You will immediately see which node_modules dominate, whether there is unexpected duplication across chunks, and where to focus your splitting efforts.

### Preloading strategy

The default `modulePreload` behavior covers statically known dependencies. For more control — for example, preloading a chunk when the user hovers a link, before they click it — you can programmatically trigger preloading with `import()` wrapped in a hover handler:

```js
button.addEventListener('mouseenter', () => {
  // Fire the fetch early; when the user clicks, the chunk is already cached
  import('./pages/HeavyPage')
})
button.addEventListener('click', () => {
  navigate('/heavy')
})
```

This pattern is sometimes called "prefetch on hover" and is well-suited to navigation-heavy SPAs.

### Rolldown's `codeSplitting` beyond groups

The `codeSplitting` field also accepts:
- `true` — the default; Rolldown decides how to split automatically based on dynamic import boundaries.
- `false` — disables all code splitting; everything is inlined into one bundle (rarely useful for apps).
- An object with `groups` — what this lesson used: manual grouping layered on top of automatic splitting.

Check the [Rolldown manual code splitting docs](https://rolldown.rs/in-depth/manual-code-splitting) for `minSize`, `maxSize`, and `includeDependenciesRecursively` — these give you fine-grained control over how large or small each group's output chunk will be.

### What comes next

L07 covers **the Plugin API and its lifecycle**: how Vite hooks (`resolveId`, `load`, `transform`, `buildStart`, `generateBundle`) wire into the shared dev/build pipeline, and how to write a plugin that works correctly in both contexts. The foundation you built here — understanding that the dev server and the production bundler are two different engines running the same plugin hooks — makes the hook ordering in L07 click into place immediately.
