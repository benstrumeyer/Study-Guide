# SSR, Library Mode, and Multi-Target Builds
> **Two non-app modes**: Stand up a middleware-mode SSR dev server, then reconfigure the same code as a distributable library with externalized peers and multiple output formats.

**Tier:** Expert  ·  **Lesson handle:** Build the same code two ways: stand up a middleware-mode SSR dev server that renders on the server and hydrates on the client, then reconfigure `build.lib` to ship it as a distributable library with externalized peer deps and multiple output formats.

---

## Intuition

Every lesson up to here used Vite in its default "app mode": you get an `index.html` entry point, a dev server that serves that HTML, and a production build that outputs a self-contained bundle you can deploy to a static host.

But Vite is really a platform. Underneath the app-mode experience are two other operating modes that professional engineers reach for constantly:

**SSR mode** — your Node.js server (Express, Fastify, whatever you prefer) owns the HTTP lifecycle. Vite steps back and acts purely as a module transformer. When a request arrives, your server asks Vite to load the right module, calls its `render()` function, and streams the resulting HTML. Vite's dev server is still running — handling HMR, serving assets — but it is nested *inside* your server as a piece of middleware, not sitting in front of it.

Think of it like a restaurant kitchen versus a food truck. App mode is a food truck: it handles the whole customer experience end to end. Middleware mode is a professional kitchen module that a full restaurant (your Node server) calls on for specific tasks: "I need the soup rendered right now."

**Library mode** — instead of shipping an application, you are shipping a reusable package. The output is not an `index.html` plus chunks but a set of `.js` files in multiple module formats (`es`, `cjs`, `umd`) that consumers will install from npm. Vite switches from building a closure-wrapped app to building a transparent package with a real public API. Peer dependencies like React or Vue must not be bundled; they are listed as `external` so the consumer's app provides them.

The fascinating part of this lesson is that the *same source code* — a React component that renders a widget — can be treated both ways. You can build it as an SSR dev server to develop it, then configure `build.lib` to ship it to npm. Same component, two configurations, two completely different production artifacts.

---

## What's Actually Happening

### The Two Module Graphs

In app mode, Vite maintains one module graph: every file your client-side code imports. In SSR, there are two graphs that coexist during development:

- **Client graph** — modules the browser will run, transformed with browser targets, HMR injected.
- **Server graph** — modules Node.js will run directly, transformed differently (no HMR injection, CommonJS interop, no browser-specific transforms).

These graphs are managed through Vite's **Environment API**, introduced formally in Vite 6. Every environment (`client`, `ssr`, and any custom ones you define) has its own module graph, its own set of plugins that apply to it, and its own **ModuleRunner** — an object that knows how to `import()` a URL by processing it through that environment's transform pipeline.

When you call `vite.ssrLoadModule('/src/entry-server.tsx')` in a legacy setup, Vite resolves the module through the `ssr` environment's graph. This API still works but is **deprecated as of Vite 6**. The replacement is the `ModuleRunner` API. You access the SSR runner via `server.environments.ssr.runner` and call `runner.import(url)` instead.

To surface deprecated `ssrLoadModule` calls in your codebase without removing them yet, add this to your `vite.config.ts`:

```ts
export default defineConfig({
  future: {
    removeSsrLoadModule: 'warn',
  },
})
```

This flag turns every `ssrLoadModule` call into a console warning so you can locate and migrate them.

### Middleware Mode

When you set `server.middlewareMode: true` and `appType: 'custom'`, Vite:

1. Does **not** serve `index.html` on its own — you own that response.
2. Still serves assets, transformed source files, and the HMR WebSocket.
3. Exposes a `vite.middlewares` Connect app you mount into your own server.

Your server's route handler calls `runner.import('/src/entry-server.tsx')` to get the server-side `render()` function, calls it with the incoming URL, and sends back the resulting HTML with the appropriate `<script>` tags for client-side hydration.

### SSR Externalization: `ssr.noExternal` and `ssr.external`

When Vite processes a module for the SSR environment, it has to decide: should this dependency be *externalized* (loaded by Node's native `require`/`import` directly) or *internalized* (run through Vite's transform pipeline)?

The default is smart: most npm packages are externalized because Node can handle them natively and it is faster. But some packages ship untranspiled modern syntax or use Vite-specific features (like `import.meta.glob`). These must go through Vite's pipeline.

- **`ssr.noExternal`** — force these packages through Vite's transform. Examples: component libraries that ship raw TypeScript, packages with CSS imports.
- **`ssr.external`** — explicitly externalize these, even if they are linked workspace packages (which Vite internalizes by default to give them HMR).

The two options can coexist. If a package appears in both, `noExternal` wins.

### Library Mode: What Changes in the Build

In library mode (`build.lib`), Rollup (or Rolldown in Vite 8+, check current docs) receives different instructions:

- The **entry** is a JS/TS file, not `index.html`. There is no concept of an HTML shell.
- The **output** is one or more module format files (`.es.js`, `.cjs`, `.umd.js`), not a hashed chunk tree for caching.
- **Peer dependencies** are marked `external` — they appear as `import` statements in the output, pointing at `react`, `vue`, etc., which the consumer supplies.
- There are **no asset inlining thresholds** applied the same way; the output is meant to be further processed by the consumer's bundler.
- CSS is handled separately — emitted as a standalone `.css` file rather than injected via JavaScript.

The `build.lib.formats` array controls which module formats are emitted. Common choices:

| Format | When to use |
|--------|-------------|
| `es` | Modern bundlers (webpack, Vite, Rollup) — always include this |
| `cjs` | Node.js consumers and older toolchains |
| `umd` | CDN / `<script>` tag usage — requires `name` to be set |
| `iife` | Self-executing script tags, similar to UMD but no module system detection |

For a modern npm library, `['es', 'cjs']` is the typical default when you have a single entry. If you also need `umd`, you must set `build.lib.name` (the global variable name for non-module environments).

### The `fileName` Function

The `fileName` option controls output filenames. As a function it receives `(format, entryName)`:

```ts
fileName: (format, entryName) => `${entryName}.${format}.js`
```

This keeps output predictable and makes the `package.json` `exports` map straightforward to write.

---

## The Workflow (Copy This)

### Part 1 — SSR Middleware Dev Server

**Step 1 — Scaffold**

```bash
npm create vite@latest my-ssr-app -- --template react-ts
cd my-ssr-app
npm install
npm install express
```

**Step 2 — Split your entry points**

Rename `src/main.tsx` → `src/entry-client.tsx` and create `src/entry-server.tsx`.

`src/entry-client.tsx` handles hydration:

```tsx
import { hydrateRoot } from 'react-dom/client'
import App from './App'

hydrateRoot(document.getElementById('root')!, <App />)
```

`src/entry-server.tsx` exports a `render` function:

```tsx
import { renderToString } from 'react-dom/server'
import App from './App'

export function render(_url: string): string {
  return renderToString(<App />)
}
```

**Step 3 — Create the dev server**

Create `server.ts` at the project root:

```ts
import express from 'express'
import { createServer as createViteServer } from 'vite'
import { fileURLToPath } from 'url'
import path from 'path'
import fs from 'fs'

const __dirname = path.dirname(fileURLToPath(import.meta.url))

async function main() {
  const app = express()

  // Create Vite in middleware mode
  const vite = await createViteServer({
    server: { middlewareMode: true },
    appType: 'custom',       // Vite won't try to serve index.html itself
  })

  // Mount Vite's own middlewares (asset serving, HMR WebSocket, etc.)
  app.use(vite.middlewares)

  app.use('*', async (req, res, next) => {
    const url = req.originalUrl
    try {
      // 1. Read the index.html template and let Vite inject HMR / module-preload
      let template = fs.readFileSync(
        path.resolve(__dirname, 'index.html'),
        'utf-8'
      )
      template = await vite.transformIndexHtml(url, template)

      // 2. Load the server entry through the SSR environment
      //    Modern API (Vite 6+): use the ModuleRunner
      const runner = vite.environments.ssr.runner
      const { render } = await runner.import('/src/entry-server.tsx')

      // 3. Render the app to an HTML string
      const appHtml = render(url)

      // 4. Splice it into the template
      const html = template.replace('<!--ssr-outlet-->', appHtml)
      res.status(200).set({ 'Content-Type': 'text/html' }).end(html)
    } catch (e) {
      // Let Vite fix the stack trace so it points at your source, not compiled output
      vite.ssrFixStacktrace(e as Error)
      next(e)
    }
  })

  app.listen(5173, () => {
    console.log('SSR dev server: http://localhost:5173')
  })
}

main()
```

**Step 4 — Update `index.html`**

Add the SSR outlet comment and point the client script at the client entry:

```html
<body>
  <div id="root"><!--ssr-outlet--></div>
  <script type="module" src="/src/entry-client.tsx"></script>
</body>
```

**Step 5 — Run it**

```bash
# Run with tsx or ts-node so Node can handle TypeScript directly
npx tsx server.ts
```

Open `http://localhost:5173`. View source — you will see the rendered HTML from the server, not a blank `<div id="root"></div>`. The React component is hydrated on the client, and HMR still works.

**Step 6 — Add the future deprecation warning**

Add this to `vite.config.ts` so you'll catch any legacy `ssrLoadModule` usage:

```ts
import { defineConfig } from 'vite'
import react from '@vitejs/plugin-react'

export default defineConfig({
  plugins: [react()],
  future: {
    removeSsrLoadModule: 'warn',
  },
})
```

**Step 7 — Production SSR build**

```bash
# Build the client bundle
vite build --outDir dist/client

# Build the server entry
vite build --ssr src/entry-server.tsx --outDir dist/server
```

The server build outputs a Node-compatible module at `dist/server/entry-server.js`. Your production server swaps `runner.import()` for a static `import()` of that file.

---

### Part 2 — Library Mode

**Step 1 — Create a library entry**

Suppose `src/App.tsx` contains a `<Widget />` component you want to ship. Create `src/index.ts` as your library's public API:

```ts
export { default as Widget } from './App'
export type { WidgetProps } from './App'
```

**Step 2 — Configure `vite.config.ts` for library mode**

```ts
import { defineConfig } from 'vite'
import react from '@vitejs/plugin-react'
import { resolve } from 'path'

export default defineConfig({
  plugins: [react()],
  build: {
    lib: {
      entry: resolve(__dirname, 'src/index.ts'),
      name: 'MyWidget',               // required for UMD/IIFE global name
      formats: ['es', 'cjs', 'umd'],
      fileName: (format) => `my-widget.${format}.js`,
    },
    rollupOptions: {
      // Externalize peer deps — never bundle them into the library
      external: ['react', 'react-dom', 'react/jsx-runtime'],
      output: {
        // Map externalized deps to globals for UMD consumers
        globals: {
          react: 'React',
          'react-dom': 'ReactDOM',
          'react/jsx-runtime': 'ReactJSXRuntime',
        },
      },
    },
  },
})
```

**Step 3 — Build**

```bash
vite build
```

Vite emits three files in `dist/`:

```
dist/
  my-widget.es.js       ← for bundlers (Vite, webpack, Rollup)
  my-widget.cjs.js      ← for Node / older toolchains
  my-widget.umd.js      ← for CDN <script> tags
  style.css             ← any CSS the component imports
```

**Step 4 — Wire up `package.json`**

```json
{
  "name": "my-widget",
  "version": "1.0.0",
  "main": "./dist/my-widget.cjs.js",
  "module": "./dist/my-widget.es.js",
  "exports": {
    ".": {
      "import": "./dist/my-widget.es.js",
      "require": "./dist/my-widget.cjs.js"
    }
  },
  "peerDependencies": {
    "react": ">=17",
    "react-dom": ">=17"
  },
  "files": ["dist"]
}
```

**Step 5 — Emit TypeScript declarations (optional but professional)**

Install `vite-plugin-dts`:

```bash
npm install -D vite-plugin-dts
```

Add it to your config:

```ts
import dts from 'vite-plugin-dts'

export default defineConfig({
  plugins: [
    react(),
    dts({ rollupTypes: true }),  // collapses declarations into one .d.ts
  ],
  build: { /* same as above */ },
})
```

After `vite build`, you get `dist/my-widget.d.ts`. Add `"types": "./dist/my-widget.d.ts"` to `package.json`.

---

## Produce the Artifact

Below is the complete two-file skeleton for a project that supports both SSR dev and library distribution. Use it as your starting point.

**`vite.config.ts` — toggleable via environment variable:**

```ts
import { defineConfig } from 'vite'
import react from '@vitejs/plugin-react'
import { resolve } from 'path'
import dts from 'vite-plugin-dts'

const isLibrary = process.env.BUILD_MODE === 'lib'

export default defineConfig({
  plugins: [
    react(),
    ...(isLibrary ? [dts({ rollupTypes: true })] : []),
  ],

  // Enable deprecation warnings for legacy SSR API
  future: {
    removeSsrLoadModule: 'warn',
  },

  ...(isLibrary
    ? {
        build: {
          lib: {
            entry: resolve(__dirname, 'src/index.ts'),
            name: 'MyWidget',
            formats: ['es', 'cjs', 'umd'],
            fileName: (format) => `my-widget.${format}.js`,
          },
          rollupOptions: {
            external: ['react', 'react-dom', 'react/jsx-runtime'],
            output: {
              globals: {
                react: 'React',
                'react-dom': 'ReactDOM',
                'react/jsx-runtime': 'ReactJSXRuntime',
              },
            },
          },
        },
      }
    : {}),
})
```

**`server.ts` — the SSR middleware dev server (unchanged from the workflow above).**

**`package.json` scripts:**

```json
{
  "scripts": {
    "dev:ssr": "tsx server.ts",
    "build:client": "vite build --outDir dist/client",
    "build:server": "vite build --ssr src/entry-server.tsx --outDir dist/server",
    "build:lib": "BUILD_MODE=lib vite build"
  }
}
```

One codebase, three build targets: SSR client bundle, SSR server bundle, and npm library.

---

## Pitfalls

### 1. Forgetting `appType: 'custom'`

**Symptom:** Vite still serves `index.html` for unknown routes, so your Express catch-all never fires, or you get double rendering.

**Fix:** Always pair `middlewareMode: true` with `appType: 'custom'`. The `appType` option specifically disables Vite's built-in HTML serving.

```ts
const vite = await createViteServer({
  server: { middlewareMode: true },
  appType: 'custom',    // ← do not forget this
})
```

---

### 2. Using `ssrLoadModule` and not knowing it is deprecated

**Symptom:** Works fine but you see runtime warnings in Vite 6+ when `future.removeSsrLoadModule: 'warn'` is set.

**Fix:** Migrate to `vite.environments.ssr.runner.import(url)`. The old API only works in-process and cannot handle custom environments running in worker threads. Check the current Vite docs for the latest `ModuleRunner` API surface.

---

### 3. Bundling peer dependencies into the library

**Symptom:** Your built library is enormous (React is inside the `.es.js` file). Consumers get two copies of React and see hooks errors at runtime ("rendered more hooks than during the previous render").

**Fix:** Every peer dependency — and their sub-imports like `react/jsx-runtime` — must appear in `rollupOptions.external`. Also list them in `package.json` under `peerDependencies`, not `dependencies`.

```ts
external: ['react', 'react-dom', 'react/jsx-runtime'],
```

---

### 4. Forgetting `globals` for UMD output

**Symptom:** UMD build throws `ReferenceError: React is not defined` when loaded via a `<script>` tag.

**Fix:** For every externalized dep, provide the global variable name it exposes on `window`:

```ts
output: {
  globals: {
    react: 'React',
    'react-dom': 'ReactDOM',
  },
}
```

Without this, Rollup cannot rewrite the `import` into a global reference, and the UMD wrapper breaks.

---

### 5. CSS not being consumed by library users

**Symptom:** Library users install your package, import the component, and there are no styles. The component renders unstyled.

**Fix:** Vite emits CSS to a separate `dist/style.css`. You must document that consumers should import it:

```ts
import 'my-widget/dist/style.css'
```

Or, configure CSS-in-JS or CSS Modules in a way that works without a separate import step. A common pattern is to instruct consumers via README, or to inject styles programmatically. There is no automatic injection in library mode by default.

---

### 6. SSR module leaks state between requests

**Symptom:** One user's request data bleeds into another user's rendered output.

**Fix:** Module-level state in server-rendered code is shared across all requests in the same process, because Node's module cache keeps the same module instance alive. Never store per-request data in module scope. Pass state through function arguments or use request-scoped context (like React's server context).

---

### 7. Stack traces pointing at compiled output instead of source

**Symptom:** SSR errors show line numbers in dist files, not your source.

**Fix:** Call `vite.ssrFixStacktrace(error)` in your error handler before passing it to `next()`:

```ts
} catch (e) {
  vite.ssrFixStacktrace(e as Error)
  next(e)
}
```

This rewrites the stack trace using source maps so you see the real file and line in development.

---

### 8. `ssr.noExternal` omitted for packages that use Vite features

**Symptom:** A dependency that uses `import.meta.glob` or ships raw TypeScript throws a syntax error at runtime when Vite externalizes it (because Node cannot parse those constructs natively).

**Fix:** Add the package to `ssr.noExternal` so Vite transforms it before Node runs it:

```ts
export default defineConfig({
  ssr: {
    noExternal: ['my-fancy-ui-kit'],
  },
})
```

---

## Terms Used

**Middleware mode** — A Vite server configuration (`server.middlewareMode: true`) where Vite acts as an Express/Connect middleware rather than a standalone HTTP server. Your own server handles routing; Vite handles transforms and HMR.

**`appType: 'custom'`** — Tells Vite not to serve `index.html` automatically. Required when using middleware mode so your server's catch-all route is reached.

**SSR environment** — The second module graph Vite maintains in parallel with the client graph. Modules here are transformed for Node.js execution: no HMR injection, CJS interop enabled, different target.

**`ssrLoadModule`** — Legacy API on the Vite dev server for loading a URL through the SSR module graph. Deprecated in Vite 6 in favor of the ModuleRunner API. Set `future.removeSsrLoadModule: 'warn'` to surface usages.

**ModuleRunner** — The Vite 6+ object associated with each environment that can `import(url)` a module after running it through that environment's transform pipeline. Accessed via `server.environments.<name>.runner`.

**`future.removeSsrLoadModule`** — A Vite config option that emits deprecation warnings for `ssrLoadModule` calls. Helps you migrate to ModuleRunner before the API is removed in a future major.

**`ssr.noExternal`** — SSR config list of npm packages that must be processed by Vite's transform pipeline before Node runs them (e.g., packages that ship raw TypeScript or use `import.meta`).

**`ssr.external`** — SSR config list of packages to externalize even if they are linked workspace packages (which Vite would otherwise internalize for HMR support).

**Library mode** — A Vite build configuration (`build.lib`) that produces a distributable npm package instead of an application. Output is module files (ES/CJS/UMD), not an HTML-linked chunk tree.

**`build.lib`** — The configuration object that activates library mode. Requires `entry` (a JS/TS file), accepts `name`, `formats`, and `fileName`.

**`build.lib.formats`** — Array controlling which module format files are emitted: `'es'` (ES modules), `'cjs'` (CommonJS), `'umd'` (Universal Module Definition), `'iife'` (Immediately Invoked Function Expression).

**`rollupOptions.external`** — Tells Rollup (or Rolldown) which imports to leave as-is rather than bundling. Used to externalize peer dependencies in library builds.

**`rollupOptions.output.globals`** — Maps externalized module IDs to the global variable name used by UMD and IIFE output when the dependency is loaded via `<script>` tag.

**`vite-plugin-dts`** — A community plugin that generates TypeScript declaration files (`.d.ts`) during a library build, making your package properly typed for consumers.

**`ssrFixStacktrace`** — A Vite dev server method that rewrites error stack traces using SSR source maps, pointing errors at your source files rather than compiled output.

**Environment API** — The Vite 6 formal model for multiple named build/runtime environments (`client`, `ssr`, and custom ones). Each has its own module graph, plugin pipeline, and ModuleRunner. The foundation for future SSR and edge-runtime support. Check current docs for the full API surface.

---

## Going Deeper

From here, three directions are worth pursuing:

**The full Environment API** — This lesson scratched the surface of `vite.environments`. The Environment API lets you define completely custom environments — imagine a `worker` environment for Cloudflare Workers, or an `edge` environment targeting Deno Deploy. Each environment can run in a different thread, process, or even a remote runtime. Read `vite.dev/guide/api-environment` and the framework-author guide alongside it.

**Streaming SSR** — This lesson used `renderToString`, which blocks until the entire tree is rendered. React 18's `renderToPipeableStream` and `renderToReadableStream` stream the HTML as it renders, unlocking Suspense boundaries for true streaming SSR. The Vite SSR setup is identical; only the `render()` function body changes.

**Monorepo library distribution** — In large codebases, library mode is paired with TypeScript project references, changesets for versioning, and a package manager workspace. The `vite-plugin-dts` `rollupTypes: true` flag is especially important here — it collapses all internal type files into one public `.d.ts` that ships cleanly.

**Rung 10 preview** — The next lesson operates at the architectural level: migrating a real webpack project to Vite (mapping loaders to the plugin/asset system, `require.context` to `import.meta.glob`) and designing multi-target builds with the full Environment API. Where this lesson showed you Vite's non-app modes, rung 10 shows you how to reason about them at scale — choosing the right environment per target and understanding the Rolldown/Oxc consolidation that changes the performance profile of every build.
