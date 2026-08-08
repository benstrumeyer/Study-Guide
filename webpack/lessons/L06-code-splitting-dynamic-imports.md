# Code Splitting, Chunks, and Dynamic Imports
> **One bundle is a liability**: deliberate chunk architecture makes initial load lean and defers expensive code until it is actually needed.

**Tier:** Intermediate  ·  **Lesson handle:** Take an app that ships everything in one bundle and split it — lazy-load a heavy route or modal with `import()`, extract shared vendor code via `splitChunks`, name the chunks with magic comments, and confirm in the network panel that the heavy code only loads on demand.

---

## Intuition

Picture a restaurant that prints one gigantic menu: appetizers, mains, desserts, drinks, wines by the glass, wines by the bottle, cocktails, and the full kid's menu — all on a single laminated sheet. Every table gets the whole thing, even if half the customers never look past the mains. The menu is slow to read, awkward to hold, and expensive to reprint whenever the specials change.

A smarter restaurant hands you a short card: today's four specials. If you want the wine list, the sommelier brings a separate booklet. If you want the dessert menu, it appears after the mains. You never wait for content you did not ask for.

That is exactly what code splitting does for a JavaScript application. Your app has routes, modals, heavy charting libraries, PDF renderers, admin panels — code that only certain users, in certain situations, ever trigger. Shipping all of it in one bundle means every visitor downloads and parses the admin panel, even the ones who will never become admins.

Code splitting lets you slice the bundle into pieces — **chunks** — and load each chunk exactly when and only when it is needed. The result is a shorter initial load, a faster time-to-interactive, and a build where changing one route does not bust the cache of every other route.

Webpack gives you three distinct tools for this:

1. **Multiple entry points** — explicit, upfront splitting for separate apps or pages that share almost nothing.
2. **Dynamic `import()`** — the primary lever, lazy-loading any module on demand at runtime.
3. **`SplitChunksPlugin`** — automatic extraction of shared code that multiple chunks would otherwise duplicate.

You will use all three in a real project. By the end of this lesson you will know when to reach for each one, and why.

---

## What's Actually Happening

### Chunks: the unit of output

When webpack finishes a build it does not just produce one file. It produces a set of **chunks**. Each chunk is a group of modules that will be placed into one output file (or occasionally a few, if CSS is involved). There are three fundamental chunk types:

- **Entry chunks** — the root chunk(s) created from your `entry` configuration. This is what the browser loads first. Everything reachable from `entry` that is *not* split out will live here.
- **Async chunks** — created on demand when webpack encounters a dynamic `import()`. These are separate files on disk, loaded at runtime by the webpack runtime via a `<script>` tag injection (or a `fetch` + eval, depending on the target).
- **Runtime chunk** — a small bootstrap of webpack's own machinery: the module registry, the `__webpack_require__` function, and the chunk-loading protocol. When you set `optimization.runtimeChunk: 'single'`, webpack extracts this into its own file so that changing application code does not change the runtime hash, preserving its long-lived cache entry.

### Dynamic import: what the syntax actually does

```js
// Static import — resolved at build time, always in the same chunk
import heavyChart from './HeavyChart';

// Dynamic import — resolved at build time, but emitted as a *separate* async chunk
// and fetched at *runtime* only when this line executes
const { default: heavyChart } = await import('./HeavyChart');
```

When webpack's parser sees `import('./HeavyChart')` it:

1. Pulls all modules reachable from `./HeavyChart` out of the current chunk and places them into a new async chunk file (e.g. `src_HeavyChart_js.chunk.js`).
2. Replaces the `import()` call with a call to `__webpack_require__.e(chunkId)` — webpack's internal chunk loader — which injects a `<script>` tag pointing at that file and returns a Promise.
3. Chains `.then(module => ...)` to hand you the module once the script loads.

From your code's perspective you write `await import(...)` and get a module. From the network's perspective that module does not exist until you ask for it.

```mermaid
sequenceDiagram
    participant Code as App code
    participant Runtime as webpack runtime
    participant Net as Browser network

    Code->>Runtime: import("./HeavyChart")
    Runtime->>Runtime: rewrite call as __webpack_require__.e(chunkId)
    Runtime->>Net: inject script tag for the async chunk file
    Net-->>Runtime: chunk file downloaded and executed
    Runtime-->>Code: resolve Promise with module namespace
```
*What actually happens on the wire between the `import()` call and the resolved module.*

### The three splitting mechanisms in detail

**1. Multiple entry points**

```js
// webpack.config.js
module.exports = {
  entry: {
    app: './src/app.js',
    admin: './src/admin.js',
  },
  output: {
    filename: '[name].[contenthash].js',
    path: path.resolve(__dirname, 'dist'),
  },
};
```

This produces two entry chunks: `app.[hash].js` and `admin.[hash].js`. They are completely independent build graphs. If both import `lodash`, `lodash` is duplicated in both unless you add `SplitChunksPlugin`. Multiple entries are best suited to multi-page applications (MPAs) where each page has its own HTML file and the pages share almost nothing.

**2. Dynamic `import()`**

This is the workhorse. It integrates into any framework's router, modal system, or feature flag:

```js
// Route-based lazy loading (framework-agnostic)
async function loadRoute(name) {
  const module = await import(/* webpackChunkName: "route-[request]" */ `./routes/${name}`);
  return module.default;
}

// Triggered by user action
button.addEventListener('click', async () => {
  const { renderPDF } = await import(/* webpackChunkName: "pdf-renderer" */ './pdf');
  renderPDF(document.getElementById('output'));
});
```

The comment `/* webpackChunkName: "pdf-renderer" */` is a **magic comment** — a webpack-specific annotation parsed out of the import string. Without it, webpack names async chunks by their numeric ID (e.g. `42.chunk.js`), which is illegible in the network panel.

**3. `SplitChunksPlugin`**

This plugin runs after the initial chunk graph is built and looks for modules that appear in multiple chunks. Rather than emitting duplicate copies of `react` in both `app.chunk.js` and `modal.chunk.js`, it extracts those shared modules into a third chunk that both can reference.

```js
// webpack.config.js
module.exports = {
  optimization: {
    splitChunks: {
      chunks: 'all',          // split both sync and async chunks
      minSize: 20000,         // minimum size in bytes before splitting
      cacheGroups: {
        vendors: {
          test: /[\\/]node_modules[\\/]/,
          name: 'vendors',
          chunks: 'all',
        },
      },
    },
  },
};
```

`cacheGroups` is where strategy lives. You can define multiple groups: one for `node_modules` (stable, rarely changes, long cache lifetime), one for shared internal utilities, one per-route if needed.

### Magic comments

Webpack recognizes several annotations inside `import()` string comments:

| Magic comment | Effect |
|---|---|
| `webpackChunkName: "name"` | Names the output chunk file |
| `webpackPrefetch: true` | Emits a `<link rel="prefetch">` hint — browser fetches during idle time |
| `webpackPreload: true` | Emits a `<link rel="preload">` hint — browser fetches in parallel with parent chunk |
| `webpackMode: "lazy"` | Default — separate async chunk, loaded on demand |
| `webpackMode: "eager"` | No separate chunk, module included in current chunk (disables splitting for this import) |
| `webpackMode: "lazy-once"` | One chunk for all dynamic imports matching the expression |

Prefetch vs preload is a common source of confusion:

- **Prefetch**: "I will *probably* need this soon." Browser downloads it at low priority during idle time, stores it in the cache. Use for routes the user is *likely* to navigate to next.
- **Preload**: "I need this for the *current* page." Browser fetches it at high priority in parallel with the current chunk. Use for assets the current route will definitely need immediately (e.g. a web font the current page renders).

Overusing `preload` defeats the purpose of splitting — you are just making the browser fetch everything up front again, but now with more round trips.

### The runtime chunk's role

The webpack runtime is a small piece of JavaScript that:

- Maintains the module registry (a mapping from module ID to factory function)
- Knows the URL template for async chunks
- Implements the chunk loading protocol (inject script tag, wait for `webpackJsonpCallback`, resolve the promise)

If this runtime is embedded inside your entry chunk, then every time you add or remove a module — even in a completely different chunk — the runtime changes, which changes the entry chunk's hash, which busts the browser's cache for the entire entry chunk even though its application code did not change.

Extracting it with `optimization.runtimeChunk: 'single'` (or `'multiple'` for multi-entry builds) isolates this churn into a tiny file. The runtime file changes on every build, but it is small enough that re-downloading it is nearly free. Your application code and vendor code chunks can then hold stable hashes as long as their content does not change.

---

## The Workflow (copy this)

This procedure takes you from a single monolithic bundle to a properly split build. Follow these steps sequentially.

**Step 1: Establish the baseline — measure before you split**

```bash
npm run build
# or: npx webpack --config webpack.config.js
```

Open `dist/` and look at what was emitted. You should see one large bundle (or a handful if you already had entries). Note its size. This is the "before" measurement. Keep it.

**Step 2: Enable content hashing and the runtime chunk**

Before splitting, make sure your output filenames use `[contenthash]` — otherwise you cannot verify that splitting achieves stable hashes:

```js
// webpack.config.js
const path = require('path');

module.exports = {
  mode: 'production',
  entry: './src/index.js',
  output: {
    filename: '[name].[contenthash:8].js',
    chunkFilename: '[name].[contenthash:8].chunk.js',
    path: path.resolve(__dirname, 'dist'),
    clean: true,
  },
  optimization: {
    runtimeChunk: 'single',
  },
};
```

`chunkFilename` controls the names of async (non-entry) chunks. Note the distinction from `filename`.

Build again. You should now see a small `runtime.[hash].js` file alongside your main bundle.

**Step 3: Identify the expensive module**

Look for modules that are:
- Large (charting libraries, PDF renderers, date pickers, full markdown parsers)
- Not needed on initial render (only used in modals, admin panels, settings pages, routes beyond the landing)
- Third-party and therefore very slow to re-parse on low-end devices

For this walkthrough, assume you have a heavy `./src/ReportViewer.js` that pulls in a large charting library and is only shown when the user explicitly navigates to `/reports`.

**Step 4: Replace the static import with a dynamic import**

Before:

```js
// src/router.js
import ReportViewer from './ReportViewer';

function navigate(route) {
  if (route === '/reports') {
    mount(ReportViewer);
  }
}
```

After:

```js
// src/router.js
async function navigate(route) {
  if (route === '/reports') {
    const { default: ReportViewer } = await import(
      /* webpackChunkName: "report-viewer" */
      './ReportViewer'
    );
    mount(ReportViewer);
  }
}
```

Notice:
- The `default` destructuring — dynamic import always returns the full module namespace object; `.default` gets the ES default export.
- The magic comment names the chunk `report-viewer.[hash].chunk.js` instead of a numeric ID.
- The function is now `async` (or you handle the Promise explicitly).

**Step 5: Build and inspect the output**

```bash
npx webpack --config webpack.config.js
```

`dist/` should now contain:
```
runtime.abcd1234.js          (tiny — webpack bootstrap)
main.efgh5678.js             (your application, minus ReportViewer)
report-viewer.ijkl9012.chunk.js   (emitted separately)
```

The main bundle should be noticeably smaller than the baseline. If the charting library was 200 KB of your 250 KB bundle, your main bundle might now be 50 KB.

**Step 6: Verify in the network panel**

Serve the `dist/` folder locally:

```bash
npx serve dist
# or: python -m http.server 8080 -d dist
```

Open the browser DevTools Network tab. Filter to JS. Load the page. You should see `runtime.js` and `main.js` requested — but NOT `report-viewer.chunk.js`.

Now trigger the navigation to `/reports` (click the button, navigate to the route). Watch the Network tab. `report-viewer.chunk.js` should appear, fetched on demand. This is the proof.

**Step 7: Add `SplitChunksPlugin` for vendor extraction**

If you have multiple async chunks that each depend on the same `node_modules` libraries, those libraries will be bundled into each chunk, inflating total download size. Fix this:

```js
// webpack.config.js
module.exports = {
  // ...
  optimization: {
    runtimeChunk: 'single',
    splitChunks: {
      chunks: 'all',
      cacheGroups: {
        vendors: {
          test: /[\\/]node_modules[\\/]/,
          name: 'vendors',
          chunks: 'all',
          priority: 10,
        },
      },
    },
  },
};
```

Build again. A new `vendors.[hash].js` should appear. Both your entry chunk and your async chunks will reference this shared file rather than each including their own copy.

**Step 8: Add a prefetch hint for the likely-next route**

If analytics tell you that 80% of users who visit the dashboard eventually open the report viewer, prime the cache before they click:

```js
import(
  /* webpackChunkName: "report-viewer" */
  /* webpackPrefetch: true */
  './ReportViewer'
);
```

Webpack will inject `<link rel="prefetch" href="report-viewer.chunk.js">` into the HTML during the current page load. The browser fetches it quietly in the background. When the user clicks "Reports," the chunk is already cached — the navigation feels instant.

Inspect the `<head>` of your served HTML to confirm the `<link>` tag appears.

---

## Produce the Artifact

Below is a complete, self-contained `webpack.config.js` and directory layout you can drop into a new project and run. It demonstrates all three splitting mechanisms together.

**Directory layout:**

```
project/
├── src/
│   ├── index.js          (entry point)
│   ├── router.js         (route dispatcher, uses dynamic import)
│   ├── HomePage.js       (small, always loaded)
│   ├── ReportViewer.js   (large, lazy-loaded)
│   └── utils/
│       └── format.js     (shared utility)
├── dist/                 (generated)
├── package.json
└── webpack.config.js
```

**`webpack.config.js`:**

```js
const path = require('path');
const HtmlWebpackPlugin = require('html-webpack-plugin');

module.exports = {
  mode: 'production',

  entry: {
    app: './src/index.js',
  },

  output: {
    filename: '[name].[contenthash:8].js',
    chunkFilename: '[name].[contenthash:8].chunk.js',
    path: path.resolve(__dirname, 'dist'),
    clean: true,
  },

  optimization: {
    // Extract the webpack runtime into its own file so its
    // churn does not bust the cache of application chunks.
    runtimeChunk: 'single',

    splitChunks: {
      // Apply to both synchronous and asynchronous chunks.
      chunks: 'all',

      cacheGroups: {
        // Pull all node_modules into a single stable vendors chunk.
        vendors: {
          test: /[\\/]node_modules[\\/]/,
          name: 'vendors',
          chunks: 'all',
          // Higher priority than the default group.
          priority: 10,
        },
      },
    },
  },

  plugins: [
    new HtmlWebpackPlugin({
      template: './src/index.html',
    }),
  ],
};
```

**`src/index.js`:**

```js
import { navigate } from './router';

// Simulate a client-side router responding to hash changes.
window.addEventListener('hashchange', () => {
  navigate(window.location.hash);
});

// Initial route.
navigate(window.location.hash || '#home');
```

**`src/router.js`:**

```js
import { renderHome } from './HomePage';

const appRoot = document.getElementById('app');

export async function navigate(hash) {
  appRoot.innerHTML = '';

  if (hash === '#reports') {
    // Dynamic import: ReportViewer is NOT in the initial bundle.
    // webpackChunkName gives it a readable filename.
    // webpackPrefetch would prime it during idle time — omitted here
    // to make the lazy-load obvious in the network panel.
    const { renderReports } = await import(
      /* webpackChunkName: "report-viewer" */
      './ReportViewer'
    );
    renderReports(appRoot);
  } else {
    renderHome(appRoot);
  }
}
```

**`src/HomePage.js`:**

```js
import { formatDate } from './utils/format';

export function renderHome(container) {
  container.innerHTML = `
    <h1>Dashboard</h1>
    <p>Today: ${formatDate(new Date())}</p>
    <a href="#reports">Open Reports</a>
  `;
}
```

**`src/ReportViewer.js`:**

```js
// Imagine this file imports a heavy charting library, a data-grid,
// and a PDF export utility. For demonstration we keep it minimal,
// but in a real app this is where the weight lives.
import { formatDate } from './utils/format';

export function renderReports(container) {
  container.innerHTML = `
    <h1>Reports</h1>
    <p>Generated: ${formatDate(new Date())}</p>
    <p>[Heavy chart would render here]</p>
    <a href="#home">Back</a>
  `;
}
```

**`src/utils/format.js`:**

```js
// Shared by both HomePage and ReportViewer.
// SplitChunksPlugin will decide whether to inline or extract this
// based on its size and how many chunks reference it.
export function formatDate(date) {
  return date.toLocaleDateString('en-US', {
    year: 'numeric', month: 'long', day: 'numeric',
  });
}
```

**Expected build output (approximate):**

```
dist/
  runtime.xxxxxxxx.js          ~2 KB   webpack bootstrap only
  vendors.yyyyyyyy.js          varies  any node_modules used
  app.zzzzzzzz.js              small   your entry code
  report-viewer.aaaaaaaa.chunk.js   lazy-loaded on navigation
```

Run the build with `npx webpack`, serve `dist/`, and walk through the Network panel to confirm `report-viewer.chunk.js` does not appear until you click "Open Reports."

---

## Pitfalls

**Pitfall 1: Forgetting `chunkFilename` — all async chunks named `[id].js`**

If you set `output.filename` but not `output.chunkFilename`, async chunks get numeric names like `42.js`. These are opaque in the network panel and in error reports. Always set both, and use `[name]` (populated by `webpackChunkName`) alongside `[contenthash]`.

Fix:
```js
output: {
  filename: '[name].[contenthash:8].js',
  chunkFilename: '[name].[contenthash:8].chunk.js',
}
```

**Pitfall 2: Using `webpackPreload` when you meant `webpackPrefetch`**

`preload` tells the browser to fetch the chunk at high priority alongside the current page load — effectively defeating the purpose of splitting. Use it only when the current route genuinely cannot render without the chunk (e.g. a critical font or a chunk the current view needs synchronously). For routes the user might navigate to next, use `prefetch`.

Fix: Use `webpackPrefetch: true` for "likely next" resources. Reserve `webpackPreload: true` for resources the current render path definitely needs immediately.

**Pitfall 3: Not awaiting the dynamic import — the module is undefined**

Dynamic `import()` returns a Promise. If you forget `await` (or `.then()`), you get the Promise object, not the module.

Broken:
```js
const mod = import('./HeavyChart'); // mod is a Promise, not a module
mod.renderChart();                  // TypeError: mod.renderChart is not a function
```

Fixed:
```js
const mod = await import('./HeavyChart');
mod.default.renderChart();
// or destructure: const { default: Chart } = await import('./HeavyChart');
```

**Pitfall 4: Dynamic import with a variable expression — webpack cannot split it**

```js
// Webpack cannot statically analyze this — it bundles every
// possible file matching the pattern into ONE eager chunk.
async function load(name) {
  return import(`./routes/${name}`);
}
```

Webpack does handle dynamic expressions by creating a "context module" that bundles every file matching the glob pattern, but they all end up in one chunk (or one chunk per file if you configure it). If you want per-route splitting, use magic comments with `webpackMode: "lazy"` and make sure the expression is as narrow as possible:

```js
async function load(name) {
  return import(
    /* webpackMode: "lazy" */
    /* webpackChunkName: "route-[request]" */
    `./routes/${name}`
  );
}
```

With `webpackMode: "lazy"`, webpack emits one chunk *per possible match* — one chunk per file in `./routes/`. `[request]` in the chunk name is replaced with the actual file path fragment, giving you readable names like `route-dashboard.chunk.js`.

**Pitfall 5: `splitChunks` only extracting async chunks by default**

Webpack's default `splitChunks` configuration sets `chunks: 'async'` — it only splits async chunks, not synchronous entry chunks. This means shared vendor code imported statically into two separate entry points will not be extracted unless you set `chunks: 'all'`.

Fix:
```js
optimization: {
  splitChunks: {
    chunks: 'all',  // not 'async'
  },
}
```

**Pitfall 6: Extracting shared code that is tiny — too many round trips**

`SplitChunksPlugin` respects a `minSize` option (in bytes) below which it will not create a new chunk. If you lower this aggressively, you can end up with dozens of tiny shared chunks, each requiring a separate HTTP request. For HTTP/2 this is less harmful than HTTP/1.1, but it still adds overhead. The default `minSize` is intentionally conservative. Increase it if you see many tiny shared chunks in the build output.

Fix: Leave `minSize` at the default unless you have measured a benefit from changing it. Adjust `minChunks` (how many chunks must share a module before it is extracted) if you want to control extraction frequency.

**Pitfall 7: Treating loading states as optional**

When you convert a synchronous import to an async one, there is now a time window between "user triggered the action" and "chunk loaded and module ready." During that window your UI needs to show something — a spinner, a skeleton, a disabled button — or the app will appear frozen.

```js
button.addEventListener('click', async () => {
  button.disabled = true;
  button.textContent = 'Loading...';

  const { renderPDF } = await import(/* webpackChunkName: "pdf" */ './pdf');
  renderPDF(container);

  button.disabled = false;
  button.textContent = 'Export PDF';
});
```

Never convert an import to dynamic without adding a loading state to the UI.

---

## Terms Used

**Chunk**
The unit of webpack output. A group of modules emitted into one output file. Webpack manipulates the module graph into chunks; the chunks become the files the browser loads.

**Entry chunk**
The chunk(s) produced directly from your `entry` configuration. Loaded first and synchronously by the HTML page.

**Async chunk**
A chunk produced from a dynamic `import()`. Not in the initial load — fetched at runtime by the webpack runtime when the import() is executed.

**Runtime chunk**
The webpack bootstrap code — the module registry, `__webpack_require__`, and the chunk-loading protocol. Extracted into its own file by `optimization.runtimeChunk`.

**Dynamic import (`import()`)**
A TC39 language feature (not webpack-specific) that loads a module asynchronously and returns a Promise resolving to the module namespace object. Webpack uses it as the trigger for async chunk creation.

**Magic comments**
Inline comments inside `import()` string arguments that webpack parses to control chunk behavior: naming, prefetch, preload, and lazy mode. They are webpack-specific and stripped from the output.

**`webpackChunkName`**
Magic comment that sets the `[name]` portion of the async chunk's output filename.

**`webpackPrefetch`**
Magic comment that instructs webpack to emit a `<link rel="prefetch">` hint, priming the browser cache during idle time for a resource likely to be needed soon.

**`webpackPreload`**
Magic comment that instructs webpack to emit a `<link rel="preload">` hint, telling the browser to fetch the chunk at high priority alongside the current page.

**`SplitChunksPlugin`**
A built-in webpack plugin (enabled via `optimization.splitChunks`) that analyzes the chunk graph and extracts shared modules into new shared chunks to avoid duplication.

**`cacheGroups`**
The configuration sub-object inside `splitChunks` that defines named groups of extraction rules (e.g. one rule for `node_modules`, another for shared internal utilities).

**`optimization.runtimeChunk`**
A webpack optimization option that extracts the webpack runtime into a separate file, preventing entry chunk cache invalidation when only the runtime changes.

**Vendor chunk**
An informal term for a chunk containing third-party `node_modules` code. Stable across deploys (vendor code changes infrequently), making it ideal for long-lived CDN caching.

**Route-based splitting**
The practice of emitting one async chunk per application route so that the initial page load carries only the code for the landing route.

**`chunkFilename`**
The `output` configuration key that controls the naming pattern for async (non-entry) chunk files. Distinct from `output.filename`, which controls entry chunk names.

---

## Going Deeper

**Verify elimination, not just splitting.** L07 (Tree-Shaking and the `sideEffects` Contract) asks a harder question: even within a chunk, is all the code in it actually used? A module can be in a chunk but still contain dead exports that inflate size. Tree-shaking addresses this, and it requires understanding why webpack sometimes refuses to eliminate code it looks like it should.

**Things to study now that you can split:**

- *Webpack Bundle Analyzer* (`webpack-bundle-analyzer`) — visualize every module in every chunk as a treemap. Run it against your before/after builds to confirm that the heavy library moved from the entry chunk into the async chunk and that vendors are not duplicated across chunks.
- *React.lazy / Suspense* — React's built-in wrapper around dynamic import for component-level code splitting, including declarative loading states with `<Suspense fallback={...}>`.
- *Vue Async Components / Angular lazy routes* — the same underlying mechanism expressed through each framework's router API.
- *Lighthouse "Reduce unused JavaScript"* — the audit that surfaces opportunities for splitting in a real app by measuring how much code is downloaded but not executed during the initial load.

**Bridge to L07:** Once you have split your bundle into well-named chunks, the next question is whether the code *inside* each chunk is as lean as it could be. Splitting moves modules between chunks; tree-shaking removes dead exports within them. L07 shows you why tree-shaking is more fragile than most people assume and what you need to do — both in your own code and in how you configure webpack — to make it reliable.
