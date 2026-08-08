# Dev Server, HMR, and Source Maps
> **Own the inner loop**: The reader controls every millisecond of the edit-to-browser feedback cycle — server config, hot swapping, and source-map strategy.

**Tier:** Expert  ·  **Lesson handle:** Stand up a dev server with API proxying and working HMR that preserves component state on edit (not a full reload), then choose and justify a `devtool` setting for development and a different one for production, explaining the rebuild-speed and source-exposure tradeoff behind each choice.

---

## Intuition

Picture a darkroom. Every time a photographer wants to see their photo they expose the paper, develop it in chemical baths, fix it, rinse it, and hang it to dry. The result is perfect — a finished print — but the feedback loop is thirty minutes long. Now picture a Polaroid: shake it for sixty seconds and you have a decent preview. The trade-off is explicit: less fidelity, radically faster iteration.

Webpack in watch mode is the darkroom. Every save triggers a full re-bundle, the browser reloads from disk, and your React component's accordion is collapsed back to its initial state. You've lost where you were.

`webpack-dev-server` with Hot Module Replacement is the Polaroid. When you save a file:

1. Webpack rebuilds only the changed module and its dependents (an incremental compile, not a full one).
2. The dev server pushes a tiny patch message over a persistent WebSocket connection to the browser.
3. The HMR runtime inside the page fetches that patch, surgically replaces the old module in memory, and calls the module's own update handler — without navigating away.
4. Your accordion stays open. Your form field still has text in it. The app is alive, just with the new code stitched in.

Source maps are a separate but related idea. Webpack's output is a dense, mangled bundle. When an error is thrown, the browser's stack trace points into that bundle — a line like `bundle.js:1:84729` — which is completely useless for debugging. A source map is a side-channel file (or an inline blob) that the browser's DevTools use to translate that cryptic coordinate back to your original source file and line number. You never look at the source map directly; the browser consumes it silently.

```json
{
  "version": 3,
  "sources": ["webpack://my-app/./src/Counter.js"],
  "sourcesContent": ["import React, { useState } from 'react';\n..."],
  "names": ["useState", "Counter"],
  "mappings": "AAAA,SAASA,QAAT,GAAoB;..."
}
```

The tension in both areas is the same: fidelity costs time, and time is developer experience. This lesson teaches you to navigate that tension deliberately.

---

## What's actually happening

### webpack-dev-server: serving from memory

`webpack-dev-server` (often abbreviated `wds`) wraps webpack's watch mode inside an HTTP server. The critical difference from just running `webpack --watch` and serving the `dist/` folder yourself is that `wds` never writes files to disk at all. The compiled assets live in memory (via `webpack-dev-middleware`), which avoids the filesystem round-trip on every rebuild and makes asset serving faster.

When you run `npx webpack serve`, the following chain starts up:

1. An Express-based HTTP server binds to a port (default `3000` or `8080` depending on version — verify the current default in the docs).
2. A WebSocket server attaches to the same port (or a separate one in some configs).
3. Webpack starts in watch mode. Every time a rebuild completes, `webpack-dev-server` sends a `hash` message and then an `ok` (or `errors`) message over the WebSocket to every connected browser tab.
4. The HMR client runtime in each tab receives those messages and decides what to do: apply a hot update or fall back to a full reload.

The dev server also injects two small scripts into your bundle automatically: the WebSocket client and the HMR runtime. You don't have to add them manually.

#### The proxy

A constant pain in frontend development is CORS. Your webpack dev server runs on port 3000; your API server runs on port 8080. The browser blocks cross-origin requests to `localhost:8080` from `localhost:3000`. The conventional fix is a **proxy**: the dev server forwards any request matching a path prefix to the real backend, and the browser sees everything come from the same origin.

```
Browser → localhost:3000/api/users
         ↓ (dev server rewrites and proxies)
         localhost:8080/api/users
```

This is configured under `devServer.proxy` and is powered by `http-proxy-middleware` under the hood.

### Hot Module Replacement: the protocol

HMR is not magic applied uniformly to all modules. It is a protocol. Here is exactly what happens after a rebuild:

1. Webpack generates two files per changed chunk: a **manifest** (`[hash].hot-update.json`) listing which modules changed, and one or more **patch files** (`[hash].[chunkId].hot-update.js`) containing the new module factory functions.
2. The browser's HMR runtime fetches both via standard HTTP GET requests (not via the WebSocket — the WebSocket only carries the notification; the payload comes over HTTP).
3. The runtime walks up the module dependency graph from the changed module, looking for the nearest ancestor that has called `module.hot.accept()`. That ancestor is the **acceptance boundary**.
4. The runtime calls the new factory functions to replace the old modules in the internal module registry.
5. It then calls the `accept` callback, giving the application code a chance to react (e.g., re-render with the new module's exports).

If the runtime walks all the way to the root without finding an acceptance boundary, it gives up and performs a **full page reload**. This is the HMR fallback, and it happens silently — you'll notice the page flashes, but you won't get an error.

```mermaid
sequenceDiagram
    participant Dev as Developer
    participant WDS as webpack-dev-server
    participant WS as WebSocket
    participant Browser as HMR runtime (browser)

    Dev->>WDS: save a file
    WDS->>WDS: incremental rebuild of changed module
    WDS->>WS: push hash and ok notification
    WS->>Browser: notify build is ready
    Browser->>WDS: GET [hash].hot-update.json (manifest)
    Browser->>WDS: GET [hash].[chunkId].hot-update.js (patch)
    Browser->>Browser: walk graph to nearest module.hot.accept boundary
    Browser->>Browser: swap module, call accept callback
```
*The notification travels over the WebSocket; the actual patch payload travels over plain HTTP.*

#### `module.hot.accept` and its signature

```js
// Accept updates to this module itself
module.hot.accept();

// Accept updates to a specific dependency, with a callback
module.hot.accept('./math', () => {
  // re-run anything that depended on ./math
  console.log('math updated, re-initializing...');
  const { add } = require('./math'); // require the fresh version
  updateUI(add);
});

// Accept updates to multiple dependencies
module.hot.accept(['./a', './b'], () => { ... });
```

The callback receives the *old* exports of the accepted modules as its argument (in some configurations). The fresh modules are already installed in the registry when the callback fires, so a bare `require()` inside it gets the new version.

#### Why framework integrations exist: React Fast Refresh

Writing `module.hot.accept` by hand works for vanilla JS, but it is not sufficient for React. The reason is component state.

Consider a React component that holds local state (a `useState` hook). When HMR naively replaces the module, it installs a brand-new component function. React, seeing an unmount and remount, destroys the old fiber tree and creates a new one — all state is gone. That's only marginally better than a full reload.

**React Fast Refresh** (the mechanism behind `@pmmmwh/react-refresh-webpack-plugin`) works differently. It uses React's internal APIs to:

1. Re-register the new component definitions with the React runtime without unmounting the component tree.
2. Force a re-render using the existing component instances — so state is preserved.
3. Gracefully reset state only when the hook calls change in a way that would make it unsafe to preserve (e.g., you added a new `useState` call that the old instance never had).

The result: you change the background color in a CSS-in-JS component, the color updates, and the dropdown you had open stays open. Fast Refresh is the industry standard for React HMR; the raw `module.hot.accept` approach does not give you this.

For Vue, `vue-loader` handles hot reloading internally. For Svelte, `svelte-hmr` fills the same role. Every major framework has a comparable solution — always reach for the framework-specific plugin rather than writing `module.hot.accept` in your React component files.

### Source maps: the devtool spectrum

Webpack exposes source-map configuration through a single option: `devtool`. Its value is a string that encodes three independent decisions:

| Decision | Options |
|---|---|
| **Type** | `source-map`, `eval`, `cheap`, `inline`, `hidden`, `nosources` |
| **Granularity** | full (line + column) vs `cheap` (line only) |
| **Attachment** | separate `.map` file vs `inline` data URL vs `eval` wrapping |

These options combine into composable strings like `cheap-module-source-map` or `eval-cheap-module-source-map`. The naming is dense but systematic.

#### The key archetypes

**`eval`** — Fastest. Each module is wrapped in an `eval()` call with a `//# sourceURL=` comment that tells DevTools what to call it. There is no actual source map; column information is wrong and original source is not shown. Useful only as a baseline benchmark.

**`eval-source-map`** — Each module is wrapped in `eval()` with a full inline source map embedded in the data URL. Slower initial build than `eval`, but column-accurate and shows original source. A reasonable choice for development teams that value accuracy over raw speed.

**`eval-cheap-module-source-map`** — The recommended development sweet spot for most projects. `cheap` drops column information (lines only), which meaningfully speeds up source-map generation. `module` means the map points into the original source before loaders ran (so you see your TypeScript or JSX, not the Babel output). `eval` keeps everything in-memory without a separate file. Rebuilds are fast; you see your real source.

**`source-map`** — Generates a separate `bundle.js.map` file alongside the bundle. Full line+column accuracy. Slowest to generate. Appropriate for production builds where you want post-deployment debugging capability without exposing source to end users (the map file is hosted separately, gated behind access control, or fed only to an error-tracking service like Sentry).

**`hidden-source-map`** — Same as `source-map` but the `//# sourceMappingURL=` comment is omitted from the bundle. Browser DevTools will not load the map automatically. Error tracking services that accept map file uploads (Sentry, Datadog, Rollbar) can still use it — you upload the map at deploy time. End users in DevTools see only the minified output. This is the production gold standard when you care about both debuggability and source security.

**`nosources-source-map`** — Generates a map that includes file names and line numbers but not the actual source content. Stack traces in error monitors are human-readable (they name your file and line) but an attacker who gets the `.map` file cannot reconstruct your source code. A middle ground between full maps and no maps.

**`cheap-module-source-map`** — Like `eval-cheap-module-source-map` but writes a separate file. Used in CI or staging where you want persistent map files for incident debugging but are not running a browser locally.

**`false` / `(none)`** — No source map at all. Maximum production bundle size reduction. Appropriate only when you have no post-production debugging mechanism and source exposure is a serious concern.

#### The rebuild-speed intuition

The performance cost of source maps comes from two places:

- **Generation**: computing the mapping from output byte offsets back to source positions.
- **Attachment**: whether the map is inlined (larger JS assets, but one fewer HTTP request) or external (smaller JS, but an extra network round-trip on first load).

`eval`-based maps skip the generation step almost entirely because the browser's JS engine resolves the `sourceURL` heuristic itself. That is why `eval-*` variants rebuild dramatically faster than `source-map` variants, making them appropriate for the inner development loop.

The column-granularity dimension matters less for rebuild speed and more for debugging quality. Losing column information (`cheap`) means click-to-source in DevTools lands you on the right line but not the exact character — which is almost always sufficient for debugging.

---

## The workflow (copy this)

### Prerequisites

You should have a project with an existing `webpack.config.js` from earlier lessons. This workflow adds dev server, HMR, and source-map configuration to it.

**1. Install dependencies**

```bash
npm install --save-dev webpack-dev-server
# For React HMR (skip if not using React):
npm install --save-dev @pmmmwh/react-refresh-webpack-plugin react-refresh
```

Verify the current package names and versions in the official docs before running this — package names occasionally move between major releases.

**2. Add the dev server script to `package.json`**

```json
{
  "scripts": {
    "start": "webpack serve --config webpack.dev.js",
    "build": "webpack --config webpack.prod.js"
  }
}
```

Using separate config files for dev and prod is a strong convention. Merge them with `webpack-merge` if you have a large shared base.

**3. Create `webpack.dev.js`**

```js
const path = require('path');
const HtmlWebpackPlugin = require('html-webpack-plugin');
const ReactRefreshWebpackPlugin = require('@pmmmwh/react-refresh-webpack-plugin');

module.exports = {
  mode: 'development',

  // Step 4 explains this choice
  devtool: 'eval-cheap-module-source-map',

  entry: './src/index.js',

  output: {
    filename: '[name].js',
    // In dev, publicPath must match what the dev server serves from.
    // 'auto' resolves correctly in most setups.
    publicPath: 'auto',
  },

  devServer: {
    // Step 5 explains each option
    static: {
      directory: path.join(__dirname, 'public'),
    },
    hot: true,
    port: 3000,
    open: true,
    historyApiFallback: true, // needed for client-side routing
    proxy: [
      {
        context: ['/api'],
        target: 'http://localhost:8080',
        changeOrigin: true,
      },
    ],
  },

  module: {
    rules: [
      {
        test: /\.[jt]sx?$/,
        exclude: /node_modules/,
        use: {
          loader: 'babel-loader',
          options: {
            // Step 6: React Refresh Babel plugin enables Fast Refresh
            plugins: [
              process.env.NODE_ENV !== 'production' && 'react-refresh/babel',
            ].filter(Boolean),
          },
        },
      },
      {
        test: /\.css$/,
        use: ['style-loader', 'css-loader'],
      },
    ],
  },

  plugins: [
    new HtmlWebpackPlugin({ template: './public/index.html' }),
    // Step 6: this plugin coordinates with the Babel plugin above
    new ReactRefreshWebpackPlugin(),
  ],
};
```

**4. Choose your `devtool`**

For development, start with `eval-cheap-module-source-map`. If you find line-level accuracy insufficient (rare), switch to `eval-source-map` and accept the slower rebuild. If your team has a very large codebase and rebuild speed is the bottleneck, try `eval` and accept the loss of original-source mapping.

For production (`webpack.prod.js`), use one of:
- `hidden-source-map` — if you upload maps to an error-tracking service.
- `nosources-source-map` — if you want readable stack traces in your monitor without the ability to reconstruct source.
- `false` — if source exposure is a hard security requirement and you have no post-production debugging workflow.

**5. Understand each `devServer` option**

- `static.directory` — tells the dev server where to serve static files that are not part of the webpack build (favicons, robots.txt, etc.).
- `hot: true` — enables HMR. Without this, webpack uses live reload (full page refresh on every change).
- `historyApiFallback: true` — returns `index.html` for any 404. Essential for React Router and other client-side routers so that refreshing a deep URL doesn't 404.
- `proxy` — routes any request starting with `/api` to your backend. `changeOrigin: true` rewrites the `Host` header so the backend does not see `localhost:3000` as the origin (important for backends that check the Host header). The proxy config format changed between major `webpack-dev-server` versions; verify the current syntax in the docs.

**6. Enable React Fast Refresh**

The two-part setup is deliberate:
- `react-refresh/babel` (the Babel plugin) instruments each React component during compilation with the hooks Fast Refresh needs.
- `ReactRefreshWebpackPlugin` (the webpack plugin) injects the Fast Refresh runtime into the bundle and wires it to the HMR machinery.

Both are required. Either one alone does nothing useful.

Guard the Babel plugin behind a `process.env.NODE_ENV !== 'production'` check (as shown above) so it is never included in production bundles — it adds instrumentation code that should not ship.

**7. Run and verify**

```bash
npm start
```

The browser should open automatically. Make a change to a React component — change some text or a style. Observe:
- The browser does **not** do a full page reload (the URL does not flash, no spinner).
- The change appears immediately.
- Any state you had (open modal, typed text) is preserved.

If you see a full reload instead of a hot update, the next section explains why.

---

## Produce the artifact

Below is a self-contained project layout and the complete configuration files. This is a React project; adapt the Babel and React-specific parts for your own stack.

### Directory structure

```
my-project/
  public/
    index.html
  src/
    index.js
    App.js
    Counter.js
  webpack.dev.js
  webpack.prod.js
  babel.config.json
  package.json
```

### `public/index.html`

```html
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <title>HMR Demo</title>
</head>
<body>
  <div id="root"></div>
</body>
</html>
```

### `src/index.js`

```js
import React from 'react';
import { createRoot } from 'react-dom/client';
import App from './App';

const root = createRoot(document.getElementById('root'));
root.render(<App />);
```

### `src/App.js`

```jsx
import React from 'react';
import Counter from './Counter';

export default function App() {
  return (
    <div>
      <h1>HMR Demo — edit me and watch</h1>
      <Counter />
    </div>
  );
}
```

### `src/Counter.js`

```jsx
import React, { useState } from 'react';

export default function Counter() {
  const [count, setCount] = useState(0);

  return (
    <div>
      <p>Count: {count}</p>
      <button onClick={() => setCount(c => c + 1)}>Increment</button>
    </div>
  );
}
```

Click the button a few times so the count is non-zero. Then edit the label text in `Counter.js`. With Fast Refresh working correctly, the count will **not** reset. That is the proof.

### `babel.config.json`

```json
{
  "presets": [
    "@babel/preset-env",
    ["@babel/preset-react", { "runtime": "automatic" }]
  ],
  "plugins": []
}
```

The React Refresh Babel plugin is added programmatically in `webpack.dev.js` (see the `babel-loader` options above) rather than here, so it is not accidentally included in production builds.

### `webpack.prod.js`

```js
const path = require('path');
const HtmlWebpackPlugin = require('html-webpack-plugin');
const MiniCssExtractPlugin = require('mini-css-extract-plugin');

module.exports = {
  mode: 'production',

  // Use hidden-source-map for production:
  // - Generates a .map file for upload to your error tracker
  // - Does NOT append sourceMappingURL to the bundle
  // - End users in DevTools see only minified output
  devtool: 'hidden-source-map',

  entry: './src/index.js',

  output: {
    filename: '[name].[contenthash].js',
    path: path.resolve(__dirname, 'dist'),
    clean: true,
  },

  module: {
    rules: [
      {
        test: /\.[jt]sx?$/,
        exclude: /node_modules/,
        use: 'babel-loader',
      },
      {
        test: /\.css$/,
        use: [MiniCssExtractPlugin.loader, 'css-loader'],
      },
    ],
  },

  plugins: [
    new HtmlWebpackPlugin({ template: './public/index.html' }),
    new MiniCssExtractPlugin({ filename: '[name].[contenthash].css' }),
  ],
};
```

---

## Pitfalls

### HMR silently falls back to full reload

**Symptom:** The browser flashes and reloads completely instead of hot-updating. You may see a console message like `[HMR] Falling back to page reload.`

**Cause:** No acceptance boundary was found. Either no module in the graph called `module.hot.accept()`, or a module higher in the graph rejected the update.

**Fix:** For React, ensure both `react-refresh/babel` and `ReactRefreshWebpackPlugin` are installed and configured. For non-React code, add explicit `module.hot.accept()` calls at the appropriate boundary. For other frameworks, install and configure the framework's official HMR plugin.

---

### "module.hot is undefined" in production

**Symptom:** A runtime error in production: `Cannot read property 'accept' of undefined`.

**Cause:** `module.hot` is only defined when HMR is enabled. In production builds, webpack replaces the HMR runtime with a stub and `module.hot` is `undefined`.

**Fix:** Always guard `module.hot` calls:

```js
if (module.hot) {
  module.hot.accept('./someModule', () => { ... });
}
```

Framework HMR plugins handle this guard for you inside framework component files. The pattern is mainly relevant when you write `module.hot.accept` manually.

---

### Source maps point to Babel output, not original source

**Symptom:** Click-to-source in DevTools opens a file that shows transpiled JavaScript (no JSX, no TypeScript) rather than your original source.

**Cause:** You are using a `cheap-*` devtool variant without the `module` qualifier. Without `module`, the map points to the post-loader output. With `module`, it points to the pre-loader input.

**Fix:** Add `module` to the devtool string:

```
// Wrong:  'eval-cheap-source-map'
// Right:  'eval-cheap-module-source-map'
```

The `module` qualifier tells webpack to use each loader's own `sourceRoot` to chain source maps all the way back to the original file.

---

### Proxy returns 404 or loops

**Symptom:** Requests to `/api/*` return HTML (your `index.html`) instead of JSON, or the proxy seems to loop.

**Causes and fixes:**

1. **`historyApiFallback` intercepts before the proxy** — In some webpack-dev-server versions, `historyApiFallback` runs before the proxy and catches the 404 from a misconfigured proxy target, returning `index.html`. Ensure your backend is actually running on the target port.
2. **Missing `context` array** — The proxy must be configured as an array of objects with a `context` field in newer `webpack-dev-server` versions. The old object-key syntax was deprecated. Verify the current format in the docs.
3. **`changeOrigin: false` when backend checks Host** — If your backend validates the `Host` header, set `changeOrigin: true`.

---

### Fast Refresh resets state when it should not

**Symptom:** Fast Refresh is working (no full reload) but component state resets on every save.

**Cause:** Fast Refresh cannot preserve state when the hook shape of a component changes. If you add, remove, or reorder `useState`/`useReducer` calls, Fast Refresh must reset state for that component — this is correct and safe behavior, not a bug.

**Also common:** A component is defined inside another function (a render function or higher-order component). Fast Refresh can only preserve state for components that are stable module-level exports. Anonymous components defined inline are re-created fresh on each update.

**Fix:** Move components to stable module-level definitions. Accept that hook-shape changes will reset state — they should, because the old state shape is incompatible with the new hooks.

---

### Source maps are shipping to production users

**Symptom:** You can see your original TypeScript or JSX in a production site's DevTools Sources panel.

**Cause:** You used `source-map` in production config instead of `hidden-source-map`. The `//# sourceMappingURL=` comment at the bottom of your bundle tells browsers where to fetch the map, and the server is serving it publicly.

**Fix:** Switch to `hidden-source-map` in production. Host the `.map` files on a private bucket or feed them to your error tracker; do not serve them from the same public CDN as your bundles.

---

### Dev server is not picking up config changes

**Symptom:** You change `webpack.dev.js` and restart, but the behavior does not change — proxy rules are ignored, HMR does not activate, etc.

**Cause:** You have a separate `webpack.config.js` that is being loaded by default, and your `start` script does not explicitly specify `--config webpack.dev.js`.

**Fix:** Always pass the config file explicitly:

```bash
webpack serve --config webpack.dev.js
```

Or set it in your `package.json` scripts (as shown in the workflow).

---

## Terms used

**webpack-dev-server (wds)** — A development HTTP server that runs webpack in watch mode and serves compiled assets from memory. Distinct from `webpack --watch`, which writes to disk.

**webpack-dev-middleware** — The underlying Express middleware that holds webpack output in memory and intercepts HTTP requests for bundle assets. `webpack-dev-server` uses this internally; you can also use it directly in a custom Express server.

**Hot Module Replacement (HMR)** — A protocol by which the webpack dev server pushes incremental module updates to the browser, which applies them without a full page reload. Requires explicit acceptance boundaries in module code (or framework integrations).

**HMR runtime** — A small JavaScript runtime injected into the browser bundle that receives update notifications, fetches patch files, and orchestrates module replacement.

**Acceptance boundary** — A module that calls `module.hot.accept()`. The HMR runtime stops propagating an update at the nearest ancestor acceptance boundary and calls its callback.

**HMR fallback** — When no acceptance boundary is found, the HMR runtime performs a full page reload. Also triggered when the runtime encounters an error during module replacement.

**React Fast Refresh** — A React-specific HMR mechanism that uses internal React APIs to re-register updated component definitions without unmounting the component tree, preserving component state across edits.

**`module.hot.accept()`** — The API call that registers a module (or a specific dependency) as an acceptance boundary and optionally provides a callback to run after the hot update is applied.

**WebSocket (in wds)** — The persistent connection between `webpack-dev-server` and the browser client. Used only for notification messages (`hash`, `ok`, `errors`). Actual patch payloads are fetched over regular HTTP.

**Source map** — A JSON-formatted side-channel file that encodes a mapping from positions in compiled/bundled output back to positions in original source files. Consumed by browser DevTools and error-tracking services.

**`devtool`** — The webpack config option that controls source-map generation. Its string value encodes type, granularity, and attachment method.

**`eval` (devtool)** — Wraps each module in a JavaScript `eval()` call and appends a `//# sourceURL=` comment. No actual source map is generated; fastest rebuild, worst fidelity.

**`cheap` (devtool qualifier)** — Drops column-level mapping and uses line-level mapping only. Speeds up source-map generation; sufficient for most debugging tasks.

**`module` (devtool qualifier)** — Instructs webpack to chain loader-generated source maps so the final map points to the original pre-loader source (e.g., TypeScript or JSX) rather than the post-loader output.

**`inline` (devtool qualifier)** — Embeds the source map as a base64 data URL inside the bundle file itself, rather than generating a separate `.map` file.

**`hidden-source-map`** — Generates a separate `.map` file but does not append the `//# sourceMappingURL=` comment to the bundle, preventing browsers from loading the map automatically. Standard for production source-map strategies.

**`nosources-source-map`** — Generates a map that includes file names and line numbers but omits the original source content. Stack traces are human-readable without allowing source reconstruction.

**`http-proxy-middleware`** — The Node library used internally by `webpack-dev-server` to forward matched requests to a backend target. Configured via `devServer.proxy`.

**`changeOrigin`** — A proxy option that rewrites the `Host` HTTP header to match the target's host. Prevents backends from rejecting requests based on an unexpected `Host` value.

**`historyApiFallback`** — A `devServer` option that returns `index.html` for any request that results in a 404, enabling client-side router navigation without server-side routing configuration.

---

## Going deeper

You have now closed the inner-loop chapter: the dev server delivers instant feedback, HMR applies surgical updates that preserve state, proxying bridges the CORS gap to your backend, and source-map strategy is a deliberate tradeoff rather than a default you inherited. There is no more guesswork in the development experience.

**What to study next:**

- **`webpack-dev-server` advanced options** — HTTPS support (`devServer.server: 'https'`), custom headers, `onBeforeSetupMiddleware`/`setupMiddlewares` for injecting custom Express routes, and `client` options for configuring the WebSocket URL in containerized or tunneled environments.
- **Custom HMR boundaries in non-framework code** — If you maintain a vanilla JS or Web Components library, study the full `module.hot` API: `dispose` handlers for cleanup, `data` for passing state across hot boundaries, and `decline` to opt a module out of HMR entirely.
- **Source map security in depth** — Sentry's source map upload workflow, `@sentry/webpack-plugin`, and how to verify that `.map` files are not publicly reachable after deployment.
- **Persistent build caching with source maps** — Understand how `cache: { type: 'filesystem' }` interacts with source-map generation. In large codebases, the filesystem cache dramatically accelerates incremental rebuilds even for `source-map` devtool settings that are otherwise slow.

**Bridge to Lesson 10 (Module Federation, Bundle Analysis, and Choosing Your Tool):** You have mastered the single-webpack-project lifecycle from entry to output to dev loop. Lesson 10 zooms out to the architectural level: Module Federation lets independently deployed applications share code at runtime across bundle boundaries — a fundamentally different topology — and the bundle analyzer gives you the data-driven evidence to justify optimization decisions and, ultimately, to evaluate whether webpack is still the right tool for your project at all.
