# Module Federation, Bundle Analysis, and Choosing Your Tool
> **Architect-level ownership**: profile, optimize, federate, and decide — you now own the build.

**Tier:** Master  ·  **Lesson handle:** Profile a slow, bloated production build with the analyzer and stats, land a measured optimization (split a heavy dependency or fix a duplicated shared lib), stand up a minimal host/remote Module Federation pair sharing a singleton dependency, and write a one-page decision memo recommending webpack-stay vs migrate-to-Vite for a given project with explicit reasoning.

---

## Intuition

Imagine a large city. For years the city grew organically — one monolithic downtown, every business crammed into the same district, every delivery truck fighting the same traffic. Then the city hired an architect. The architect did three things.

First, she walked the city with a heat map: where is space being wasted? Which buildings are duplicated? She found three separate post offices on the same block. That's your bundle analyzer — a visual accounting of exactly what shipped and why.

Second, she redesigned the city into districts. Each district (micro-frontend) governs itself, has its own deployment schedule, and shares common infrastructure (the water mains, the electrical grid) rather than running separate utilities per block. That's Module Federation — independently deployed JavaScript applications sharing code at runtime over a contract, not a build-time dependency.

Third, when a developer asked "should we use webpack or Vite for our new greenfield micro-service?", the architect didn't reach for habit. She pulled out a decision matrix: team size, existing ecosystem, federation requirements, bundle complexity. She gave a considered recommendation backed by data. That's what this lesson trains.

By the end of this lesson you will be the architect, not the construction worker.

---

## What's Actually Happening

### Module Federation internals

Module Federation, introduced in webpack 5, is a plugin that makes webpack emit not just a bundle but a *manifest* — a JSON file called `remoteEntry.js` (by convention) that describes what the remote exposes and which shared dependencies it has already loaded. A host application fetches this manifest at runtime, reads the exposed module map, and loads individual chunks on demand via `__webpack_require__` — the same machinery that drives dynamic imports (L6), extended to cross-application boundaries.

The critical mechanism is the **shared scope**: a runtime singleton object that holds version-negotiated module instances. When both host and remote list `react` as shared, the Federation runtime walks a negotiation algorithm:

1. Each application advertises the versions it brought to the scope.
2. The runtime picks the highest version that satisfies all requiredVersion constraints.
3. That single instance is placed in the shared scope and both applications use it.

If negotiation fails (incompatible version ranges, or `singleton: true` violated), webpack either throws a runtime error or falls back to loading a second copy — depending on your `strictVersion` setting. A duplicated React at runtime is a classic Federation foot-gun.

```mermaid
sequenceDiagram
    participant Host
    participant Remote
    participant Scope as Shared scope

    Host->>Scope: advertise react singleton, requiredVersion
    Remote->>Scope: advertise react singleton, requiredVersion
    Scope->>Scope: pick highest version satisfying all ranges
    Host->>Scope: request react instance
    Scope-->>Host: return negotiated singleton
    Remote->>Scope: request react instance
    Scope-->>Remote: return the same negotiated singleton
```
*Both applications negotiate against the shared scope, not against each other directly.*

**Eager vs lazy sharing.** By default, shared modules are lazy — the shared scope is populated after the async boundary that fetches the remote. If you set `eager: true`, the module is included in the initial chunk, which eliminates the async boundary at the cost of bundle size. For `react` in an app that cannot tolerate a flash of the async shell, `eager: true` on the host is common.

**Versioning and the singleton contract.** `singleton: true` tells the runtime "there must be exactly one instance of this module across the entire page, regardless of version conflicts." Without it, two incompatible versions will both load. With it, the runtime will use one — but if the versions are incompatible, it prints a console warning and uses the higher one, which may break the lower consumer. Knowing when to set `singleton: true` (React, React DOM, any context-based library) versus leaving it off (utility libraries that tolerate multiple instances) is an architect-level judgment call.

### webpack-bundle-analyzer and build stats

`webpack-bundle-analyzer` is a plugin that reads the stats object webpack emits after every build and renders an interactive treemap. Each rectangle is a module; its area is proportional to its parsed (or gzipped) size. The colors group modules by chunk.

The underlying data is `stats.json`, which webpack produces via `--json` or `stats: { all: true }` in config. The stats object is a deep record of every module, every chunk, every asset, every reason a module was included (its "issuer path"). The analyzer is just a viewer — you can also `jq` the stats file directly for scripted audits.

```json
{
  "modules": [
    {
      "name": "./src/utils/format.js",
      "size": 1204,
      "chunks": ["main"],
      "reasons": [
        { "moduleName": "./src/index.js", "type": "harmony side effect evaluation" }
      ]
    }
  ]
}
```

Key things the analyzer reveals that are invisible from `ls -la dist/`:

- **Duplicate modules** — the same package appearing at two different paths (node_modules/A/node_modules/lodash and node_modules/lodash) means both copies shipped.
- **Unexpectedly large transitive dependencies** — you imported one tiny utility and it pulled in a 300 kB moment.js locale bundle.
- **Unshaken barrel exports** — a `import { one } from 'big-library'` that pulled in the entire library because the barrel is not ESM-clean (see L7).
- **Mis-attributed chunks** — a module you expected in a lazy chunk appearing in the initial bundle, betraying a static import somewhere.

### Build-time performance

webpack's speed story has two tracks:

**Incremental builds (dev):** webpack's internal module graph cache keeps rebuilt modules in memory. Persistent filesystem caching (`cache: { type: 'filesystem' }`, covered in L8) makes cold restarts fast by writing the serialized graph to `.webpack-cache/`. HMR (L9) means only the hot path gets re-evaluated.

**Production build speed:** The main levers are thread-loader (parallelizes expensive loaders like babel-loader across worker threads), TerserPlugin's parallel option, and avoiding unnecessary work (e.g., don't run type-checking in the webpack process — offload to `tsc --noEmit` in CI).

Build time budgets matter at scale. A 3-minute CI build is a 3-minute feedback loop. Profiling with `--profile` flag or the `SpeedMeasurePlugin` lets you attribute time to specific loaders and plugins, the same way the analyzer attributes size.

### The build-tool landscape

Understanding why you'd choose something other than webpack requires a clear model of what alternatives are actually optimizing:

**esbuild** is a Go-based bundler that is 10–100x faster than webpack for a straight transpile-and-bundle job. It achieves this by using Go's concurrency, a simpler IR, and no plugin extensibility at the cost of webpack's richness. It has limited code-splitting, no Module Federation, and a young plugin ecosystem. Its role in the ecosystem is as an engine inside other tools (Vite uses it for development transforms; some use it for production library builds).

**Vite** is not a bundler per se — it's a dev server and build tool. In development it serves ES modules directly via native browser ESM with esbuild for transforms — no bundle step at all, so dev server startup is near-instant regardless of app size. In production it uses Rollup (not esbuild) for the actual bundle, meaning it gets Rollup's excellent tree-shaking and code-splitting but not esbuild's raw speed. Vite is optimized for the "standard React/Vue/Svelte SPA" case and has grown a rich plugin ecosystem. It does not natively support Module Federation (though the `@originjs/vite-plugin-federation` community plugin exists — verify its maturity before relying on it for production).

**Rollup** is the bundler webpack's output quality aspires to for library code. It produces extremely clean ESM and CJS output, with excellent tree-shaking. It is the right default for publishing a library that consumers will further bundle. For applications it lacks webpack's full feature set (complex code splitting, Module Federation, HMR).

**Turbopack** (Rust, from Vercel) is webpack's spiritual successor, built by some of the same authors. As of the knowledge cutoff it is the default dev bundler in Next.js but not yet stable for arbitrary configurations. Watch it — it may change the calculus.

The strategic choice is not "webpack is old, Vite is new, migrate." It is a deliberate tradeoff analysis covered in the workflow below.

---

## The Workflow (copy this)

### Phase 1: Profile the build

**Step 1 — Generate stats.**

```bash
npx webpack --config webpack.prod.js --profile --json > stats.json
```

Or add to config:

```js
// webpack.prod.js
module.exports = {
  // ...
  stats: { all: true },
};
```

**Step 2 — Install and wire the analyzer.**

```bash
npm install --save-dev webpack-bundle-analyzer
```

```js
// webpack.prod.js
const { BundleAnalyzerPlugin } = require('webpack-bundle-analyzer');

module.exports = {
  plugins: [
    new BundleAnalyzerPlugin({
      analyzerMode: 'static',         // writes report.html instead of opening a server
      reportFilename: 'bundle-report.html',
      openAnalyzer: false,
      generateStatsFile: true,        // also writes stats.json
      statsFilename: 'stats.json',
    }),
  ],
};
```

Run the build. Open `dist/bundle-report.html`.

**Step 3 — Read the treemap methodically.**

Ask yourself in order:

1. What is the biggest single rectangle? Is it expected?
2. Are there duplicate rectangles with the same name at different paths? (duplicated deps)
3. Is anything in the initial chunk that should be lazy? (accidental static imports of heavy routes)
4. Are locale files, moment.js, or date-fns locale bundles present when you only need one locale?

**Step 4 — Profile build time.**

```bash
npm install --save-dev speed-measure-webpack-plugin
```

```js
// webpack.prod.js
const SpeedMeasurePlugin = require('speed-measure-webpack-plugin');
const smp = new SpeedMeasurePlugin();

module.exports = smp.wrap({
  // ... your config
});
```

The output prints per-loader and per-plugin timing. Find the slowest single item.

---

### Phase 2: Land a measured optimization

Pick the highest-impact finding. Common fixes:

**Fix A — Split a heavy vendor.**

If `lodash` (200 kB+) appears monolithically in your initial chunk:

```js
// webpack.prod.js
optimization: {
  splitChunks: {
    cacheGroups: {
      lodash: {
        test: /[\\/]node_modules[\\/]lodash[\\/]/,
        name: 'vendor-lodash',
        chunks: 'all',
        priority: 20,
      },
    },
  },
},
```

Then verify via analyzer that `vendor-lodash` is now a separate chunk and the initial chunk shrank.

**Fix B — Replace monolithic import with named import or lighter alternative.**

If `import _ from 'lodash'` caused 200 kB, switch to `import debounce from 'lodash/debounce'` (cherry-pick) or replace with a native implementation.

**Fix C — Fix a duplicated shared dep in Federation.**

If the analyzer shows `react` in both the host initial chunk and a remote chunk:

```js
// In both host and remote webpack configs
shared: {
  react: { singleton: true, requiredVersion: deps.react },
  'react-dom': { singleton: true, requiredVersion: deps['react-dom'] },
},
```

Re-run the build. The remote's `react` rectangle should disappear — it now delegates to the host's shared scope at runtime.

**Measure before and after** — record initial JS kB (parsed and gzipped) from the report, and build time from speed-measure output. Write these numbers down. That is your optimization receipt.

---

### Phase 3: Stand up a Module Federation pair

This is the minimum viable Federation setup: one host, one remote, one shared singleton.

**Project structure:**

```
mf-demo/
  host/        # shell application
  remote/      # independently built micro-frontend
```

**Remote (`remote/webpack.config.js`):**

```js
const { ModuleFederationPlugin } = require('webpack').container;
const deps = require('./package.json').dependencies;

module.exports = {
  mode: 'development',
  entry: './src/index.js',   // bootstrap for standalone dev
  output: {
    filename: 'remoteEntry.js',
    publicPath: 'http://localhost:3001/',  // must be absolute; host fetches from here
    uniqueName: 'remote',
  },
  plugins: [
    new ModuleFederationPlugin({
      name: 'remote',
      filename: 'remoteEntry.js',
      exposes: {
        './Button': './src/Button',   // exposes src/Button.js as remote/Button
      },
      shared: {
        react: { singleton: true, requiredVersion: deps.react, eager: false },
        'react-dom': { singleton: true, requiredVersion: deps['react-dom'], eager: false },
      },
    }),
  ],
  // ... devServer on port 3001
};
```

**Host (`host/webpack.config.js`):**

```js
const { ModuleFederationPlugin } = require('webpack').container;
const deps = require('./package.json').dependencies;

module.exports = {
  mode: 'development',
  entry: './src/bootstrap.js',  // see bootstrap pattern below
  output: {
    publicPath: 'http://localhost:3000/',
    uniqueName: 'host',
  },
  plugins: [
    new ModuleFederationPlugin({
      name: 'host',
      remotes: {
        remote: 'remote@http://localhost:3001/remoteEntry.js',
        // syntax: localAlias: 'remoteName@url'
      },
      shared: {
        react: { singleton: true, requiredVersion: deps.react, eager: true },
        'react-dom': { singleton: true, requiredVersion: deps['react-dom'], eager: true },
      },
    }),
  ],
  // ... devServer on port 3000
};
```

**Why `bootstrap.js`?** Federation requires an async boundary before the host imports any shared module. Without it, the shared scope is not yet initialized when the module runs. The standard fix is a two-file entry:

```js
// src/index.js  (the actual entry webpack sees)
import('./bootstrap');  // dynamic import creates the async boundary
```

```js
// src/bootstrap.js  (the real app start)
import React from 'react';
import ReactDOM from 'react-dom';
import App from './App';
ReactDOM.render(<App />, document.getElementById('root'));
```

**Consuming the remote in the host:**

```js
// src/App.js
import React, { Suspense } from 'react';
const RemoteButton = React.lazy(() => import('remote/Button'));

export default function App() {
  return (
    <Suspense fallback="Loading remote...">
      <RemoteButton label="Click me" />
    </Suspense>
  );
}
```

**Verify it works:**

1. Start the remote dev server (`cd remote && npx webpack serve`).
2. Start the host dev server (`cd host && npx webpack serve`).
3. Open `http://localhost:3000`. The Button renders from `localhost:3001`.
4. Open browser DevTools > Network. You should see a request to `http://localhost:3001/remoteEntry.js` and then to the chunk containing Button.
5. Open DevTools > Sources. Find `react` — it should appear only once in the shared scope, loaded by the host (because host used `eager: true`).

---

### Phase 4: Write the decision memo

Use this template. Fill in your project's real data.

```
BUILD TOOL DECISION MEMO
Project: [name]
Date: [date]
Author: [you]
Recommendation: STAY ON WEBPACK / MIGRATE TO VITE  (strike one)

CONTEXT
- App type: SPA / MPA / micro-frontend shell / library
- Team size: N engineers
- Existing config complexity: [loaders/plugins count, custom loaders, etc.]
- CI build time: Xs cold, Xs warm
- Dev server startup: Xs
- Module Federation in use: YES / NO

CRITERIA EVALUATION

| Criterion                  | Weight | webpack score | Vite score | Notes                          |
|---------------------------|--------|---------------|------------|-------------------------------|
| Module Federation support | HIGH   | 5/5           | 2/5        | MF is webpack-native           |
| Dev server startup speed  | HIGH   | 2/5           | 5/5        | Vite is near-instant           |
| Build output quality      | MED    | 4/5           | 4/5        | Both excellent for SPAs        |
| Loader/plugin ecosystem   | MED    | 5/5           | 4/5        | webpack has more               |
| Migration cost            | MED    | n/a           | [estimate] | Custom loaders need rewrites   |
| Team familiarity          | LOW    | [score]       | [score]    |                                |
| Long-term maintenance     | LOW    | 4/5           | 5/5        | Vite growing; webpack stable   |

DECISION RATIONALE
[2–4 sentences: key deciding factors, what you'd revisit if circumstances change]

RISKS / MITIGATIONS
- [Risk 1]: [Mitigation]
- [Risk 2]: [Mitigation]
```

A memo like this is what distinguishes an engineer who operates a build from one who owns it.

---

## Produce the Artifact

Below is the complete working skeleton you should be able to run end to end.

### Directory layout

```
mf-demo/
├── remote/
│   ├── package.json
│   ├── webpack.config.js
│   └── src/
│       ├── index.js        (dynamic import of bootstrap)
│       ├── bootstrap.js    (renders standalone dev shell)
│       └── Button.js       (the exposed component)
├── host/
│   ├── package.json
│   ├── webpack.config.js
│   └── src/
│       ├── index.js        (dynamic import of bootstrap)
│       ├── bootstrap.js    (renders host app)
│       └── App.js          (consumes remote/Button)
```

### `remote/src/Button.js`

```js
import React from 'react';

export default function Button({ label }) {
  return (
    <button style={{ padding: '8px 16px', background: '#0070f3', color: '#fff', border: 'none' }}>
      {label}
    </button>
  );
}
```

### `remote/src/bootstrap.js` (standalone shell for isolated dev)

```js
import React from 'react';
import ReactDOM from 'react-dom';
import Button from './Button';

ReactDOM.render(<Button label="Remote standalone" />, document.getElementById('root'));
```

### `host/src/App.js`

```js
import React, { Suspense } from 'react';
const RemoteButton = React.lazy(() => import('remote/Button'));

export default function App() {
  return (
    <div style={{ fontFamily: 'sans-serif', padding: 32 }}>
      <h1>Host App</h1>
      <Suspense fallback={<span>Loading remote button...</span>}>
        <RemoteButton label="From Remote" />
      </Suspense>
    </div>
  );
}
```

### `host/src/bootstrap.js`

```js
import React from 'react';
import ReactDOM from 'react-dom';
import App from './App';

ReactDOM.render(<App />, document.getElementById('root'));
```

### `host/src/index.js` and `remote/src/index.js` (identical)

```js
import('./bootstrap');
```

### The analyzer addition (add to host's production config)

```js
const { BundleAnalyzerPlugin } = require('webpack-bundle-analyzer');

// inside plugins array:
new BundleAnalyzerPlugin({
  analyzerMode: 'static',
  reportFilename: '../bundle-report.html',
  openAnalyzer: false,
  generateStatsFile: true,
  statsFilename: '../stats.json',
}),
```

Run `npx webpack --config webpack.prod.js` in host. Open `bundle-report.html`. Confirm:

- `react` and `react-dom` appear as shared chunks, not duplicated in both host and remote output.
- `remote/Button` appears as a separate async chunk, not inlined into the initial bundle.
- The initial JS is small — it is just the host shell and the async boundary.

---

## Pitfalls

### Pitfall 1: Forgetting the async boundary (bootstrap pattern)

**Symptom:** `Shared module is not available for eager consumption` error at runtime.

**Why it happens:** The host's entry point imports React synchronously. When webpack initializes the module, the shared scope hasn't been populated yet because the Federation runtime is itself async. The import happens before the negotiation completes.

**Fix:** Always use the `index.js → bootstrap.js` two-file pattern. The dynamic `import('./bootstrap')` creates the async boundary that lets Federation initialize first.

---

### Pitfall 2: Version mismatch causing duplicate React

**Symptom:** React hooks throw "Invalid hook call" errors. The host and remote both render but hooks don't work across the boundary.

**Why it happens:** Two copies of React are on the page. React's hook system uses module-level state — if there are two instances, hooks from one are invisible to the other.

**Diagnosis:** In the browser console, run:
```js
window.__webpack_share_scopes__.default.react
```
If you see two entries under different versions, you have a duplicate.

**Fix:** Ensure `singleton: true` on React in both host and remote. Align versions in both `package.json` files so the `requiredVersion` ranges overlap. Run `npm ls react` in both projects to verify the installed version.

---

### Pitfall 3: hardcoded localhost `publicPath` breaks production

**Symptom:** The remote loads fine in development but the host cannot find `remoteEntry.js` in production.

**Why it happens:** `output.publicPath: 'http://localhost:3001/'` is baked into the emitted host bundle. In production the remote lives at a real URL.

**Fix:** Use a dynamic public path. In the remote's webpack config:

```js
output: {
  publicPath: 'auto',  // webpack 5 feature; reads the script's own URL at runtime
},
```

Or set it programmatically before the remote's entry runs:

```js
// remote/src/index.js  (before the dynamic import)
__webpack_public_path__ = window.REMOTE_URL || 'http://localhost:3001/';
import('./bootstrap');
```

---

### Pitfall 4: The analyzer shows "parsed" size but you care about gzipped size

**Symptom:** You celebrate cutting 200 kB from the parsed bundle, but your Lighthouse score barely moves.

**Why it happens:** Parsed size is what the browser parses and JIT-compiles. Gzipped size is what travels over the wire. Text-heavy bundles compress very well; a 200 kB cut in parsed size may be only 40 kB over the wire.

**Fix:** In the analyzer, toggle the "Stat", "Parsed", and "Gzipped" size views (the radio buttons at the top right of the report). Make optimization decisions on the metric your user actually experiences — for initial load, that's gzipped. For parse/execution time on low-powered devices, parsed size is what matters. Check both.

---

### Pitfall 5: Migrating to Vite and losing a critical webpack loader

**Symptom:** After switching to Vite, a custom webpack loader for `.proto` files (or a similar non-standard asset) has no equivalent Vite plugin.

**Why it happens:** Webpack's loader ecosystem is extensive and some loaders have no Vite equivalent. The migration estimate failed to inventory all loaders.

**Fix:** Before committing to a Vite migration, run `grep -r "rule\|loader" webpack.config.js` and list every loader in use. For each, verify a Vite plugin exists and is maintained. Blockers become line items in the migration cost column of your decision memo.

---

### Pitfall 6: `eager: true` on shared modules in the remote defeats code splitting

**Symptom:** The remote's initial chunk is large because React is bundled in despite being shared.

**Why it happens:** `eager: true` means "include this in the initial chunk synchronously." If both host and remote set `eager: true` on React, both bundles include React — the sharing contract still works at runtime (one wins), but both pay the bundle size cost.

**Fix:** Only the host should set `eager: true` (because the host is the page owner and needs React before the async boundary). Remotes should use the default `eager: false`. The remote delegates to the host's already-loaded React at runtime without paying size cost.

---

## Terms Used

**Module Federation** — A webpack 5 plugin that enables independently deployed builds to share JavaScript modules at runtime via a contract-based manifest, enabling micro-frontend architectures.

**remoteEntry.js** — The manifest file emitted by a Federation remote. It describes what the remote exposes and which shared dependencies it has loaded. The host fetches this file at runtime.

**shared scope** — A runtime singleton object managed by the Federation runtime that holds version-negotiated module instances shared across the host and all remotes on the page.

**singleton (Federation)** — A shared module option (`singleton: true`) that enforces only one instance of the module may exist in the shared scope across the entire page, regardless of version conflicts. Required for React and context-dependent libraries.

**requiredVersion** — A semver range string in the Federation `shared` config that declares what version of a shared module this build was compiled against. The runtime uses it during negotiation.

**eager (Federation)** — A shared module option that includes the shared module in the initial chunk rather than in an async chunk, eliminating the async boundary requirement at the cost of bundle size.

**bootstrap pattern** — A two-file entry point pattern (`index.js` dynamically imports `bootstrap.js`) that creates the async boundary Federation needs to initialize the shared scope before any shared modules execute.

**webpack-bundle-analyzer** — A plugin that reads webpack's stats output and renders an interactive treemap where each rectangle's area is proportional to the module's size.

**stats.json** — The full build metadata object webpack can emit, containing every module, chunk, asset, and dependency reason. The raw data underlying bundle-analyzer and scriptable audits.

**SpeedMeasurePlugin** — A webpack plugin that wraps the config and times each loader and plugin, identifying the slowest steps in the build pipeline.

**parsed size** — The size of the JavaScript after decompression — what the browser must parse and compile. Relevant to execution time on low-powered devices.

**gzipped size** — The over-the-wire size after compression. Relevant to network transfer time and Lighthouse performance scores.

**esbuild** — A Go-based JavaScript/TypeScript bundler and transpiler that achieves 10–100x speed gains over webpack for basic transforms. Used as an engine inside Vite's dev server.

**Vite** — A frontend build tool that uses native browser ESM and esbuild for near-instant dev server startup, and Rollup for production builds. Optimized for standard SPAs.

**Rollup** — A module bundler optimized for library output, producing clean ESM and CJS with excellent tree-shaking. The production bundler underlying Vite.

**Turbopack** — A Rust-based incremental bundler built by Vercel, positioned as webpack's successor. Integrated into Next.js dev server; verify current stability before adopting.

**publicPath: 'auto'** — A webpack 5 output option that infers the public path from the URL of the currently executing script, enabling portable remote deployments without hardcoding URLs.

---

## Going Deeper

You have now walked the full webpack ladder. The natural next studies branch in two directions.

**If you stay in the webpack/Federation world:** Read the official Module Federation examples repository (module-federation/module-federation-examples on GitHub) — it covers dynamic remotes (URL decided at runtime), federated type safety with TypeScript, and server-side rendering with Federation. Then study the `@module-federation/enhanced` runtime library, which adds type-safety and dynamic remote registration beyond what the base plugin provides.

**If you are evaluating alternatives:** The Vite documentation's "Why Vite" page is an honest comparison written by the authors. Pair it with the Rollup documentation's plugin API — understanding Rollup plugins helps you evaluate whether Vite's plugin ecosystem covers your actual needs. For Turbopack, track the Next.js release notes as the primary source of truth on stability.

**The meta-skill this lesson gave you:** Every tool you'll encounter for the rest of your career — bundler, compiler, test runner, container — has the same three axes: profile it to find the real problem, fix the real problem with data in hand, and evaluate alternatives against your actual constraints rather than industry fashion. The webpack expertise is the practice ground. The method is the prize.

> This is the top of the ladder. You do not merely operate a build anymore — you own it.
