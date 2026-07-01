# Architecting Builds: Environment API and Webpack Migration
> **Think like a build architect**: migrate a real webpack project to Vite end-to-end, then design multi-environment builds with the Environment API and the Vite 8 Rolldown/Oxc unified toolchain.

**Tier:** Master  ·  **Lesson handle:** Migrate a non-trivial webpack app to Vite — map loaders/plugins, port dev-server proxy and env handling, replace `require.context` with `import.meta.glob` — and sketch a multi-environment build (client + SSR/edge) using the Environment API.

---

## Intuition

Picture a large city's water system built in the 1970s. It works — water reaches every tap — but it uses seventeen different pipe standards, three pumping stations that don't talk to each other, and a separate contractor for maintenance on each block. That's a mature webpack project: functional, but held together by a proliferation of loaders, plugins, config overrides, and tribal knowledge.

Migrating to Vite is less like "swapping the engine" and more like rebuilding the city's plumbing around a single unified standard. The pipes are smaller where they need to be, bigger where flow is high, and a single control room monitors everything. When you're done, a junior engineer can read the whole config in ten minutes.

The Environment API takes the analogy further: imagine you now need to supply not just homes (browser) but also a hospital that needs sterile water (SSR, Node.js runtime) and a field camp running on different infrastructure entirely (edge workers, Cloudflare, Deno). The old system had no concept of "different consumers with different constraints." The Environment API gives you a single blueprint that models each consumer explicitly — its own resolution rules, its own module graph, its own runner — while still being managed from one control panel.

And underneath all of it in Vite 8, there is now a single Rust-based engine — Rolldown and Oxc — doing the work that used to be split between esbuild (dev transforms, dep pre-bundling), Rollup (production bundling), and terser (minification). One engine, one pipeline, consistent behavior between dev and prod.

---

## What's Actually Happening

### The Vite 8 Rolldown/Oxc Consolidation

Before Vite 8, the build pipeline was a three-headed hydra:

| Task | Vite ≤7 tool |
|---|---|
| Dependency pre-bundling | esbuild |
| Dev-server transforms | esbuild |
| Production bundling | Rollup |
| JS minification | esbuild or terser |
| CSS minification | esbuild |

Vite 8 (released March 2026) replaced this with:

| Task | Vite 8 tool |
|---|---|
| Everything above | **Rolldown** (Rust) |
| JS parsing/transforms | **Oxc** (Rust, used by Rolldown) |
| CSS minification | **Lightning CSS** |

Rolldown is a Rust-native bundler that speaks the Rollup plugin API natively. Because Rolldown and Oxc are built by closely aligned teams, consistent behavior across dev and prod is now guaranteed by design rather than by convention.

**The compatibility layer** is the migration story's key unlock: Vite 8 automatically converts existing `rollupOptions` and `optimizeDeps.esbuildOptions` config into their Rolldown/Oxc equivalents. Most projects that worked on Vite 7 work on Vite 8 without touching the config. `optimizeDeps.esbuildOptions` is now deprecated but not removed — it silently maps to `optimizeDeps.rolldownOptions`. Check the current Vite migration guide at `vite.dev/guide/migration` for the exact deprecation timeline.

**rolldown-vite: the stepping stone.** For large or complex projects, the Vite team provides a `rolldown-vite` npm package that backports Rolldown into Vite 7 without any other Vite 8 changes. This lets you isolate "did this break because of Rolldown?" from "did this break because of Vite 8?". The two-step migration is: swap `vite` for `rolldown-vite` → fix any Rolldown-specific issues → upgrade to `vite` 8.

### The Environment API

The Environment API is the architectural centerpiece introduced in Vite 6 and stabilized in Vite 8. It formalizes a concept that was previously implicit: **different consumers of your build have different runtime constraints and need different module graphs**.

The two environments you get by default in every Vite project:

- **`client`**: Browser. Modules are transformed for ESM consumption, assets are hashed, HMR is injected via `/@vite/client`.
- **`ssr`**: Node.js server. Modules resolve with Node conditions, no HMR injection, `external` packages are not bundled.

You can add custom environments — for Cloudflare Workers, Deno, a WebWorker, a React Server Components layer — each with its own:

- **`resolve.conditions`**: What package.json `exports` conditions to honor (e.g., `"workerd"` for Cloudflare).
- **`resolve.external`**: What to leave unbundled.
- **`build.outDir`**: Where to emit artifacts.
- **Plugin pipeline**: You can restrict a plugin to run only in specific environments with `applyToEnvironment`.
- **ModuleRunner**: An object that can execute modules in the target runtime — potentially in a separate thread or Worker process — so dev-server behavior matches production as closely as possible.

Under the hood, each environment is a `BuildEnvironment` instance (for build time) or a `DevEnvironment` (for dev server), both exposing a module graph that is fully independent of the other environments' graphs. That independence is the key insight: an import that resolves to a browser shim in `client` can resolve to a full Node.js implementation in `ssr` — two different nodes in two different graphs, no collision.

**ModuleRunner and `ssrLoadModule`.** In earlier Vite versions, SSR module execution went through `server.ssrLoadModule()`. That API is now deprecated in favor of `ModuleRunner`, which can run in a separate Worker thread or even a remote process, giving you true runtime isolation during dev. The `RunnableDevEnvironment` exposes a `runner.import(url)` method that replaces `ssrLoadModule`. Check the current docs at `vite.dev/guide/api-environment-runtimes` for the exact API surface and stability notes.

### Webpack to Vite: the Conceptual Mapping

Webpack's mental model is **everything is a module, and loaders transform non-JS into JS**. Vite's mental model is **files are files; the dev server serves them as native ESM, and the bundler handles them at build time via plugins and built-in transforms**.

The mapping:

| Webpack concept | Vite equivalent |
|---|---|
| `webpack.config.js` | `vite.config.ts` |
| Entry point in config | `index.html` in project root (and `<script type="module">`) |
| `babel-loader` | Built-in esbuild/Oxc transform (or `@vitejs/plugin-legacy` for targets) |
| `ts-loader` / `awesome-typescript-loader` | Built-in TypeScript via Oxc (no config required) |
| `css-loader` + `style-loader` | Built-in CSS handling |
| `sass-loader` | Install `sass`; Vite picks it up automatically |
| `file-loader` / `url-loader` | Built-in asset handling + `assetsInlineLimit` |
| `raw-loader` | `?raw` query suffix |
| `HtmlWebpackPlugin` | `index.html` is the entry; use `@vitejs/plugin-legacy` or `vite-plugin-html` for transforms |
| `DefinePlugin` | `define` option in `vite.config.ts` |
| `ProvidePlugin` | `define` + Rolldown plugin `inject` |
| `devServer.proxy` | `server.proxy` |
| `require.context(...)` | `import.meta.glob(...)` |
| `process.env.REACT_APP_*` | `import.meta.env.VITE_*` |
| CommonJS `require()` everywhere | ESM `import` statements (with CJS interop for deps) |
| Multiple entry points via `entry: { a, b }` | `build.rollupOptions.input: { a, b }` |
| `output.publicPath` | `base` option |
| Code splitting via `SplitChunksPlugin` | `build.rollupOptions.output.manualChunks` |
| Dynamic `require()` | Dynamic `import()` |

---

## The Workflow (Copy This)

This is the procedure for migrating a non-trivial webpack application to Vite 8 and then wiring up a second environment for SSR or edge. Work through it in order; each step has a concrete verification.

### Phase 1: Audit and Scaffold

**Step 1 — Inventory your webpack config.**

List every loader and plugin in `webpack.config.js`. For each one, classify it:

- **Built-in in Vite**: CSS, Sass/Less/Stylus, TypeScript, JSON, static assets, web workers.
- **Has a direct Vite plugin**: SVG, GraphQL, Vue, React (via `@vitejs/plugin-react`).
- **Needs a Rollup-compatible plugin**: Most Rollup plugins work in Vite unchanged.
- **Needs a custom Vite plugin or workaround**: Webpack-specific transforms with no Rollup equivalent.

```
# quick inventory
grep -E "loader|plugin" webpack.config.js | sort | uniq
```

**Step 2 — Install Vite alongside webpack (don't delete webpack yet).**

```bash
npm install -D vite
# if React:
npm install -D @vitejs/plugin-react
# if Vue:
npm install -D @vitejs/plugin-vue
```

**Step 3 — Move `index.html` to the project root.**

Webpack treats `public/index.html` as a template processed by `HtmlWebpackPlugin`. Vite treats `index.html` in the root as the true entry point. Move it, remove HtmlWebpackPlugin processing tokens like `<%= htmlWebpackPlugin.options.title %>`, and add your script tag explicitly:

```html
<!-- index.html -->
<!DOCTYPE html>
<html lang="en">
  <head>
    <meta charset="UTF-8" />
    <title>My App</title>
  </head>
  <body>
    <div id="root"></div>
    <!-- Vite uses this as the module entry point -->
    <script type="module" src="/src/main.tsx"></script>
  </body>
</html>
```

**Step 4 — Write a minimal `vite.config.ts`.**

```typescript
// vite.config.ts
import { defineConfig } from 'vite'
import react from '@vitejs/plugin-react'
import path from 'path'

export default defineConfig({
  plugins: [react()],

  resolve: {
    alias: {
      // Mirror webpack's resolve.alias
      '@': path.resolve(__dirname, 'src'),
      'components': path.resolve(__dirname, 'src/components'),
    },
  },

  // Mirror webpack's output.publicPath
  base: '/',

  server: {
    port: 3000,
    // Mirror webpack-dev-server proxy
    proxy: {
      '/api': {
        target: 'http://localhost:8080',
        changeOrigin: true,
        rewrite: (path) => path.replace(/^\/api/, ''),
      },
    },
  },

  build: {
    outDir: 'dist',
    // Mirror webpack's SplitChunksPlugin for vendor chunks
    rollupOptions: {
      output: {
        manualChunks: {
          vendor: ['react', 'react-dom'],
          router: ['react-router-dom'],
        },
      },
    },
  },
})
```

**Step 5 — Run `vite dev` and look at the console errors.**

```bash
npx vite
```

Expect a first-pass error list. The most common at this stage: bare `require()` calls, missing `VITE_` prefix on env vars, unresolved `process.env` references. This is your bug list for Phase 2.

---

### Phase 2: Fix the Five Common Breaks

**Fix 1 — Environment variables.**

Webpack projects typically use `process.env.REACT_APP_*` (Create React App) or bare `process.env.MY_VAR`. Vite exposes only `VITE_`-prefixed vars at `import.meta.env.VITE_*`.

Rename your `.env` variables:
```
# Before
REACT_APP_API_URL=https://api.example.com
# After
VITE_API_URL=https://api.example.com
```

Update every reference in source:
```typescript
// Before
const url = process.env.REACT_APP_API_URL
// After
const url = import.meta.env.VITE_API_URL
```

If you have a large codebase, do a search-replace: `process.env.REACT_APP_` → `import.meta.env.VITE_`. For `process.env.NODE_ENV`, use `import.meta.env.MODE` or add a `define` shim:

```typescript
// vite.config.ts
export default defineConfig({
  define: {
    'process.env.NODE_ENV': JSON.stringify(process.env.NODE_ENV ?? 'development'),
  },
})
```

**Fix 2 — `require.context` → `import.meta.glob`.**

Webpack's `require.context` is a non-standard API for dynamic directory imports. Vite's equivalent is `import.meta.glob`.

```typescript
// Webpack — eager load all route components
const context = require.context('./routes', false, /\.tsx$/)
const routes = context.keys().map(key => context(key).default)

// Vite equivalent — eager: true gives you the same synchronous result
const modules = import.meta.glob('./routes/*.tsx', { eager: true })
const routes = Object.values(modules).map((m: any) => m.default)
```

For lazy-loaded registrations (the more common pattern):

```typescript
// Webpack — lazy
const context = require.context('./routes', false, /\.tsx$/)
// usage: const mod = await Promise.resolve(context(key))

// Vite — lazy (returns Record<string, () => Promise<module>>)
const modules = import.meta.glob('./routes/*.tsx')
// usage: const mod = await modules[key]()
```

Note that `import.meta.glob` paths must be **string literals** — no dynamic expressions. If webpack code computed the directory path at runtime, you must restructure it to use a static glob pattern.

```typescript
// This does NOT work — glob path must be a literal:
const dir = getDirectory()
const mods = import.meta.glob(`${dir}/*.ts`) // Error!

// This works:
const mods = import.meta.glob('./features/**/*.ts')
```

**Fix 3 — CommonJS interop.**

Webpack handles CJS `module.exports` / `require()` transparently in application code. Vite's dev server runs native ESM, so `require()` in your own source code will throw. The fix is to convert source files to ESM. For third-party dependencies, Vite's pre-bundler (now Rolldown) handles CJS→ESM conversion automatically.

If you have a specific dep that doesn't pre-bundle cleanly, force it:

```typescript
// vite.config.ts
export default defineConfig({
  optimizeDeps: {
    include: ['some-cjs-only-package'],
  },
})
```

If a package publishes broken ESM that Rolldown can't handle:

```typescript
optimizeDeps: {
  include: ['broken-esm-package > dependency'],
}
```

**Fix 4 — Static assets and the `public/` directory.**

In webpack, `CopyWebpackPlugin` copies files from a source dir to `dist/`. In Vite, files in `public/` are copied verbatim — no hashing, no transformation. Anything else imported in JS gets hashed and optimized.

```typescript
// Webpack with file-loader
import logo from './logo.png'  // returns a URL string

// Vite — same syntax, same result; no loader needed
import logo from './logo.png'  // returns a hashed URL string

// Vite raw import (replaces raw-loader)
import svgText from './icon.svg?raw'

// Vite explicit URL import (replaces url-loader at large threshold)
import iconUrl from './icon.svg?url'
```

Move files that should not be hashed (robots.txt, favicon.ico, well-known paths) into `public/`. Move everything else into `src/assets/` and import them.

**Fix 5 — Aliases and path resolution.**

Webpack's `resolve.alias` maps cleanly to Vite's `resolve.alias`. The only gotcha: Vite aliases are prefix-matched, not just exact-matched, and you may need to use `path.resolve` to get absolute paths.

```typescript
// webpack.config.js
resolve: {
  alias: {
    '@components': path.resolve(__dirname, 'src/components'),
    'utils': path.resolve(__dirname, 'src/utils'),
  }
}

// vite.config.ts — identical semantics
resolve: {
  alias: {
    '@components': path.resolve(__dirname, 'src/components'),
    'utils': path.resolve(__dirname, 'src/utils'),
  }
}
```

If you use TypeScript path aliases in `tsconfig.json`, add the `vite-tsconfig-paths` plugin — it reads `paths` from your tsconfig so you don't duplicate them in `vite.config.ts`.

---

### Phase 3: The Rolldown Migration Path (for Large Projects)

If your project is large enough that you're not sure whether breakage comes from Rolldown or from Vite 8's other changes, use the `rolldown-vite` stepping stone:

```bash
# Step 1: swap vite for rolldown-vite (Vite 7 + Rolldown, no other Vite 8 changes)
npm remove vite
npm install -D rolldown-vite

# No other changes needed — rolldown-vite is a drop-in alias
# Your vite.config.ts import { defineConfig } from 'vite' still works
```

Run your full test suite and build. Fix any Rolldown-specific issues (these are usually around edge-case CJS interop or plugin compatibility). When the build is green:

```bash
# Step 2: upgrade to real Vite 8
npm remove rolldown-vite
npm install -D vite@^8
```

Fix any remaining issues, which are now clearly Vite 8 (not Rolldown) related.

**The compatibility layer in practice**: most `rollupOptions` just work. The auto-conversion means:

```typescript
// This still works in Vite 8 — auto-converted to Rolldown equivalents
build: {
  rollupOptions: {
    output: {
      manualChunks: { vendor: ['react', 'react-dom'] },
    },
  },
}

// This is deprecated but still works — converted to optimizeDeps.rolldownOptions
optimizeDeps: {
  esbuildOptions: {
    target: 'es2020',
  },
}
```

---

### Phase 4: Wiring Up the Environment API

Once the baseline migration is working, you can add a second environment for SSR or edge. This is the "multi-target build" design exercise.

**Step 1 — Declare environments in config.**

```typescript
// vite.config.ts
import { defineConfig } from 'vite'
import react from '@vitejs/plugin-react'

export default defineConfig({
  plugins: [react()],

  environments: {
    // The default client environment (browser)
    client: {
      build: {
        outDir: 'dist/client',
        rollupOptions: {
          input: 'index.html',
        },
      },
    },

    // SSR environment (Node.js server)
    ssr: {
      resolve: {
        // Node.js exports conditions
        conditions: ['node', 'import', 'require'],
        externalConditions: ['node', 'node-addons'],
      },
      build: {
        outDir: 'dist/server',
        rollupOptions: {
          // Entry point for the SSR bundle
          input: 'src/entry-server.tsx',
          external: ['react', 'react-dom'],
        },
        // SSR builds are CommonJS for Node.js compatibility
        ssr: true,
      },
    },

    // Edge environment (e.g. Cloudflare Workers)
    edge: {
      resolve: {
        // Cloudflare's custom condition
        conditions: ['workerd', 'worker', 'browser'],
      },
      build: {
        outDir: 'dist/edge',
        rollupOptions: {
          input: 'src/entry-edge.ts',
        },
      },
    },
  },
})
```

**Step 2 — Write the entry points.**

```typescript
// src/entry-server.tsx — runs in Node.js
import { renderToString } from 'react-dom/server'
import { App } from './App'

export async function render(url: string): Promise<string> {
  return renderToString(<App url={url} />)
}
```

```typescript
// src/entry-edge.ts — runs in Cloudflare Workers
import { renderToReadableStream } from 'react-dom/server'
import { App } from './App'

export default {
  async fetch(request: Request): Promise<Response> {
    const url = new URL(request.url)
    const stream = await renderToReadableStream(<App url={url.pathname} />)
    return new Response(stream, {
      headers: { 'Content-Type': 'text/html' },
    })
  },
}
```

**Step 3 — Build all environments.**

```bash
# Build all declared environments
vite build

# Build a specific environment
vite build --environment ssr
vite build --environment edge
```

**Step 4 — Dev-server with SSR using ModuleRunner.**

```typescript
// server.ts — Express dev server using ModuleRunner
import express from 'express'
import { createServer } from 'vite'

const app = express()

const vite = await createServer({
  server: { middlewareMode: true },
  appType: 'custom',
})

app.use(vite.middlewares)

app.get('*', async (req, res) => {
  // Access the SSR environment's module runner
  const ssrEnvironment = vite.environments.ssr

  // RunnableDevEnvironment exposes runner.import()
  // This replaces the deprecated server.ssrLoadModule()
  const { render } = await ssrEnvironment.runner.import('/src/entry-server.tsx')

  const html = await render(req.url)
  const template = await vite.transformIndexHtml(req.url, rawTemplate)
  res.send(template.replace('<!--ssr-outlet-->', html))
})
```

Note: the exact `ssrEnvironment.runner.import()` API shape is documented at `vite.dev/guide/api-environment-runtimes`. Check it — the API evolved between Vite 6 and 8 and the stability annotations matter.

---

## Produce the Artifact

Here is a complete migration reference you can keep open while migrating. Fill in the right column for your project.

```
WEBPACK → VITE MIGRATION CHECKLIST
===================================

[ ] index.html moved to project root
    → Removed HtmlWebpackPlugin tokens
    → Added <script type="module" src="/src/main.tsx">

[ ] vite.config.ts created
    → plugins: [react()] or [vue()]
    → resolve.alias mirrors webpack resolve.alias
    → base mirrors output.publicPath
    → server.port matches devServer.port
    → server.proxy mirrors devServer.proxy

[ ] Environment variables
    → Renamed REACT_APP_* / MY_* to VITE_*
    → Replaced process.env.X with import.meta.env.VITE_X
    → Added define shim for process.env.NODE_ENV if needed

[ ] require.context replaced
    → import.meta.glob('./path/**/*.ts', { eager: true })
      for synchronous module maps
    → import.meta.glob('./path/**/*.ts')
      for lazy-loaded maps

[ ] CommonJS in source converted
    → require() → import
    → module.exports → export default / named exports
    → Dependencies with CJS: added to optimizeDeps.include

[ ] Asset handling verified
    → Public files (favicon, robots.txt) in public/
    → Imported assets (images, fonts) in src/assets/
    → raw-loader usages → ?raw suffix
    → url-loader usages → ?url suffix

[ ] Loaders replaced
    → babel-loader → @vitejs/plugin-legacy (if needed for old browsers)
    → ts-loader → removed (Vite handles TS natively via Oxc)
    → sass-loader → removed (install sass only)
    → css-loader + style-loader → removed (built-in)
    → file-loader → removed (built-in)
    → svg-loader → vite-plugin-svgr or ?raw

[ ] Build verified
    → vite build runs without errors
    → vite preview serves the dist correctly
    → Chunk sizes match or improve on webpack output

[ ] (Optional) Environment API
    → environments.client configured
    → environments.ssr configured
    → environments.edge configured
    → Entry points written (entry-server.tsx, entry-edge.ts)
    → Dev server updated to use runner.import() not ssrLoadModule()
```

---

### Worked Example: SVG Loader

One of the most common migration stumbling blocks is SVGs. Webpack teams typically use `@svgr/webpack` to import SVGs as React components. Here's the Vite equivalent:

```typescript
// webpack.config.js (old)
{
  test: /\.svg$/,
  use: ['@svgr/webpack'],
}

// In React component
import Logo from './logo.svg'  // → React component
<Logo className="icon" />
```

```typescript
// vite.config.ts (new)
import svgr from 'vite-plugin-svgr'

export default defineConfig({
  plugins: [
    react(),
    svgr(), // SVG imports become React components
  ],
})

// In React component — identical syntax
import Logo from './logo.svg?react'
<Logo className="icon" />
// Note: vite-plugin-svgr v4+ uses ?react query; check plugin docs for your version
```

### Worked Example: Dynamic Route Auto-Registration

A common webpack pattern uses `require.context` to auto-register route components:

```javascript
// Webpack — auto-register all page components
const context = require.context('./pages', true, /index\.tsx$/)

const routes = context.keys().map((key) => {
  const path = key
    .replace('./', '/')
    .replace('/index.tsx', '')
    .replace(/\[(\w+)\]/, ':$1')  // [id] → :id
  return {
    path,
    component: React.lazy(() => Promise.resolve(context(key))),
  }
})
```

```typescript
// Vite — identical result, cleaner syntax
const pages = import.meta.glob('./pages/**/index.tsx')

const routes = Object.entries(pages).map(([key, loader]) => {
  const path = key
    .replace('./pages', '')
    .replace('/index.tsx', '')
    .replace(/\[(\w+)\]/, ':$1')  // [id] → :id
    || '/'
  return {
    path,
    component: React.lazy(loader as () => Promise<{ default: React.ComponentType }>),
  }
})
```

---

## Pitfalls

**Pitfall 1: `require()` in source code.**
Symptom: `require is not defined` in the browser console.
Cause: Vite's dev server is pure ESM — there is no CommonJS runtime in the browser.
Fix: Convert the file to ESM (`import`/`export`). If the `require()` is inside a try/catch for optional loading, use dynamic `import()` instead.

**Pitfall 2: `import.meta.glob` path must be a string literal.**
Symptom: Build error "Vite: glob import path must be a string literal."
Cause: You passed a variable or template literal with a runtime-computed prefix.
Fix: Hardcode the directory in the glob pattern. If you need to select from multiple directories, write multiple separate `import.meta.glob` calls and merge the results.

**Pitfall 3: Missing `VITE_` prefix causes silent `undefined`.**
Symptom: `import.meta.env.MY_VAR` is `undefined` at runtime even though `.env` defines it.
Cause: Vite strips any env var not prefixed with `VITE_` before injecting them into client code — this is a deliberate security boundary.
Fix: Rename the variable to `VITE_MY_VAR` in all `.env` files and update all references.

**Pitfall 4: `process.env` is not defined globally.**
Symptom: Third-party package throws `process is not defined`.
Cause: Unlike webpack (which polyfills `process` via `ProvidePlugin` or `node-polyfill-webpack-plugin`), Vite does not inject `process` by default.
Fix: Add a `define` shim for the specific properties the package reads, or use `vite-plugin-node-polyfills` if the package needs full Node.js globals.

```typescript
// vite.config.ts
export default defineConfig({
  define: {
    'process.env': {},
    'process.env.NODE_ENV': JSON.stringify('production'),
  },
})
```

**Pitfall 5: Public path confusion.**
Symptom: Assets 404 in production because their URLs don't match the CDN path.
Cause: Webpack's `output.publicPath` was set; Vite's `base` was left at default `/`.
Fix: Set `base` in `vite.config.ts` to match your CDN prefix (e.g., `base: 'https://cdn.example.com/assets/'`).

**Pitfall 6: SSR with `ssrLoadModule` deprecation.**
Symptom: Deprecation warnings in the console when running dev SSR.
Cause: `server.ssrLoadModule()` is deprecated in favor of the `ModuleRunner` API in the `ssr` environment.
Fix: Access `vite.environments.ssr.runner.import(url)` instead. See `vite.dev/guide/api-environment-runtimes` for the current stable API shape.

**Pitfall 7: Rolldown plugin compatibility.**
Symptom: A Rollup plugin throws an error or produces incorrect output under Vite 8.
Cause: Rolldown implements the Rollup plugin API but is not 100% identical — edge cases in hooks like `renderChunk`, `generateBundle`, or custom `resolveId` logic can differ.
Fix: Check if the plugin has a Vite 8 / Rolldown-compatible release. If not, use `rolldown-vite` to isolate whether it's a Rolldown issue, then open an issue on the plugin's repo. As a workaround, you can sometimes use the `build.rollupOptions.plugins` array to scope a problem plugin to build-time only, giving you more control.

**Pitfall 8: Forgetting `eager: true` on glob imports.**
Symptom: Route or module map is empty at runtime.
Cause: `import.meta.glob` without `{ eager: true }` returns a map of loader functions, not loaded modules. Accessing `modules[key].default` returns `undefined` because `modules[key]` is a function, not a module.
Fix: Add `{ eager: true }` to get synchronously loaded modules, or `await modules[key]()` to invoke the loader.

---

## Terms Used

**Rolldown** — A Rust-native bundler that is the sole bundler in Vite 8, replacing both esbuild (for dev transforms and dep pre-bundling) and Rollup (for production). Implements the Rollup plugin API, enabling most Rollup plugins to work without changes.

**Oxc** — A Rust-based JavaScript/TypeScript parser and transformer used internally by Rolldown. Replaces esbuild's transform step for JS/TS. Not typically configured directly by end-users.

**Lightning CSS** — A Rust-based CSS transformer and minifier, the default CSS minifier in Vite 8, replacing esbuild's CSS handling.

**rolldown-vite** — A separate npm package that ships Vite 7 with Rolldown integrated, without the other Vite 8 changes. Used as a stepping stone for large migrations: isolate Rolldown issues before taking the full Vite 8 upgrade.

**Compatibility layer** — Vite 8's internal mechanism that auto-converts existing `rollupOptions` and `optimizeDeps.esbuildOptions` configuration to their Rolldown/Oxc equivalents, allowing most projects to upgrade with zero config changes.

**Environment API** — The Vite 6+ system that models each build target (browser, Node.js SSR, edge worker) as a first-class `Environment` with its own module graph, resolve conditions, plugin pipeline, and `ModuleRunner`. Stabilized in Vite 8.

**`BuildEnvironment`** — A Vite class representing one build target (e.g., `client`, `ssr`, `edge`). Encapsulates resolve config, plugin container, and output configuration for that target.

**`DevEnvironment`** — A Vite class representing one environment during the dev server lifecycle. Has its own module graph and HMR infrastructure.

**`ModuleRunner`** / **`RunnableDevEnvironment`** — The Vite 8 mechanism for executing modules in the target runtime during dev. Replaces `server.ssrLoadModule()`. Can run in a separate Worker thread or remote process.

**`import.meta.glob`** — Vite's static import globbing API. Accepts a string literal pattern and returns either a map of lazy loader functions (default) or a map of already-loaded modules (`{ eager: true }`).

**`require.context`** — Webpack's non-standard API for dynamic directory imports. Has no equivalent in native ESM; replaced by `import.meta.glob` in Vite.

**`base`** — Vite's equivalent of webpack's `output.publicPath`. Sets the public URL prefix for all generated assets.

**CJS interop** — The mechanism by which Vite's pre-bundler (Rolldown) converts CommonJS modules to ESM so they can be consumed by the native-ESM dev server.

**`optimizeDeps.esbuildOptions`** — Deprecated in Vite 8. Previously used to pass options to esbuild during dependency pre-bundling. Now auto-converted to `optimizeDeps.rolldownOptions`.

---

## Going Deeper

**What to study next:**

- **Vite's official migration guides**: `vite.dev/guide/migration` for the v7→v8 changelog, and watch for which `esbuildOptions` / `rollupOptions` behaviors diverge in Rolldown edge cases.
- **Rolldown documentation**: `rolldown.rs` — understanding Rolldown's own plugin API and what it adds beyond Rollup's API helps you write plugins that take advantage of Vite 8 rather than merely tolerating it.
- **Environment API in-depth**: `vite.dev/guide/api-environment`, `api-environment-frameworks`, `api-environment-runtimes`, `api-environment-plugins` — four separate pages, each targeting a different audience (app authors, framework authors, runtime providers, plugin authors).
- **Cloudflare / Deno adapters**: See how framework teams like Remix and Nuxt use the Environment API to write adapters for non-Node runtimes — these are the canonical real-world examples of custom environments in production use.
- **Vite DevTools**: The integrated build analysis (ships with Vite 8) gives you module graphs, chunk maps, plugin timing, and asset reports in the browser — use it during migration to confirm that chunk shapes match or improve on webpack's output.

**Bridge to what's beyond this series:**

You've reached the top of the Vite ladder. The natural next frontier is **framework internals**: how does a meta-framework like Remix, Nuxt, or SvelteKit implement its Vite plugin? Their plugins are the most sophisticated use of the plugin lifecycle, the Environment API, and the HMR pipeline simultaneously. Reading one framework adapter from source — start with `@remix-run/vite` or `@nuxtjs/vite-builder` — is the graduate curriculum. Everything in lessons L7–L10 clicks into place when you see it all used together in anger.
