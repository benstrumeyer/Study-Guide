# The Plugin API and Lifecycle
> **Plugins are Vite's extension seam**: a thin, Rollup-compatible interface plus a handful of Vite-only hooks that let you reshape every step of both the dev server and the production build.

**Tier:** Advanced  ·  **Lesson handle:** Author a small plugin that resolves and loads a virtual module, transforms a custom file type, injects a tag via `transformIndexHtml`, and uses `enforce` + `apply` to control ordering and phase — then trace each hook to its point in the dev and build pipelines.

---

## Intuition

Think of Vite's plugin system as a **pipeline of tollbooths** on a highway. Every file that travels through Vite — whether the dev server is serving it or the production bundler is processing it — passes through a chain of booths in a fixed order. Each tollbooth is a plugin. At each booth the plugin has a narrow, well-defined decision to make: "Do I recognize this file? If so, what do I do with it?"

Some booths only exist on the "dev highway" (like the WebSocket channel booth for HMR). Others only exist on the "build highway" (like the chunk-manifest booth). Most booths sit on a shared stretch of road that both highways use. When you write a plugin, you are adding a new booth to one or more positions on that road.

The clever design is that Vite's shared hooks are **Rollup's hooks**. Rollup defined `resolveId`, `load`, and `transform` years before Vite existed. Vite adopted them wholesale for its production build (which runs Rollup/Rolldown under the hood), then wired the same hooks into its dev server's module-resolution pipeline so that one plugin can serve both highways without being written twice.

On top of Rollup's hooks, Vite adds a small set of its own hooks for things Rollup never needed: mutating the Vite config, attaching middleware to the dev server, rewriting `index.html`, and reacting to hot-module updates. These are the Vite-specific hooks.

Understanding the plugin API means understanding three things:
1. Which hooks exist, and which highway(s) they run on.
2. The `enforce` and `apply` properties, which let you cut into the ordering and phase.
3. The specific patterns for the two most important use cases: virtual modules and HTML injection.

---

## What's actually happening

### The plugin object shape

A Vite plugin is a plain JavaScript object (or a factory function that returns one) with a `name` string and zero or more hook methods:

```js
export function myPlugin() {
  return {
    name: 'my-plugin',   // required; shows up in error messages
    enforce: 'pre',      // optional: 'pre' | 'post'
    apply: 'build',      // optional: 'serve' | 'build' | a function
    // ... hooks
  }
}
```

That object is registered in `vite.config.js` under `plugins: [myPlugin()]`. Vite flattens nested arrays, so you can return an array of plugin objects from a single factory — a common pattern for plugin suites.

### Hook ordering: the full stack

When Vite collects all plugins it sorts them into this fixed sequence:

1. Alias resolution (Vite internal)
2. User plugins with `enforce: 'pre'`
3. Vite core plugins
4. User plugins with no `enforce` (the default)
5. Vite build plugins
6. User plugins with `enforce: 'post'`
7. Vite post-build plugins (minification, manifest, reporting)

Within each tier, plugins run in the order they appear in the `plugins` array. The `enforce` property does not change *when* a hook runs relative to other hooks on the same plugin — it repositions the entire plugin in the sorted stack.

### The `apply` property

By default every plugin participates in both the dev server and the production build. Setting `apply: 'serve'` restricts the plugin to the dev server; `apply: 'build'` restricts it to the build. You can also pass a function for fine-grained control:

```js
apply(config, { command, mode }) {
  // only during build when mode is 'production'
  return command === 'build' && mode === 'production'
}
```

### The universal hooks (Rollup-compatible)

These run on both highways unless the plugin is restricted by `apply`.

| Hook | When it runs | What it does |
|---|---|---|
| `options` | Before build/server start | Mutate Rollup input options |
| `buildStart` | After options, before first module | Setup, open file handles |
| `resolveId(id, importer)` | For every import statement | Decide whether to handle this import; return a module ID or null |
| `load(id)` | After resolveId, for the winning plugin | Return source code for the module |
| `transform(code, id)` | After load, in order | Mutate source code; return `{ code, map }` |
| `moduleParsed` | After a module's AST is parsed | Inspect dependencies |
| `buildEnd` | After all modules processed | Teardown |
| `closeBundle` | After output written | Final cleanup |

In the dev server, `resolveId`, `load`, and `transform` are called on demand — Vite intercepts each browser HTTP request for a module and runs that module through the chain. This is how the dev server achieves its instant startup: it never pre-processes the whole graph.

In the build, Rolldown (as of Vite 6+; check the current docs for the exact engine version in your Vite release) drives the same hooks across the full dependency graph.

### The Vite-specific hooks

These hooks only exist in Vite's extended plugin interface. Rollup will silently ignore them if the plugin is ever used with plain Rollup.

| Hook | Phase | What it does |
|---|---|---|
| `config(userConfig, env)` | Config loading | Mutate or return partial Vite config before merging |
| `configResolved(resolvedConfig)` | After config merge | Read the final resolved config; store it for use in other hooks |
| `configureServer(server)` | Dev server start | Add Connect middleware, attach listeners to the dev server |
| `configurePreviewServer(server)` | Preview server start | Same as above for `vite preview` |
| `transformIndexHtml(html, ctx)` | Per HTML file request (dev) / emit (build) | Rewrite HTML or inject tags |
| `hotUpdate(ctx)` | When a file changes in the watcher | Control HMR propagation; supersedes the older `handleHotUpdate` |

`configureServer` is particularly powerful: the `server` object it receives gives you access to `server.middlewares` (a Connect app), `server.moduleGraph`, `server.ws` (the WebSocket channel), and `server.watcher` (the chokidar instance).

### Virtual modules and the `\0` convention

A **virtual module** is a module with no corresponding file on disk. The plugin conjures its source code at resolution time. The canonical pattern:

- User-facing ID: `virtual:my-data` — a stable string the application imports.
- Internal resolved ID: `\0virtual:my-data` — the same string prefixed with the null byte character (`\0`).

The `\0` prefix is a Rollup ecosystem convention. It signals to other plugins and to Vite's internals that this is not a real file path. Vite will not try to pass it through sourcemap processing or file-watching logic, and other plugins that check for valid file paths will skip it. Always apply the prefix in `resolveId` and check for it in `load`.

### The `transform` hook and sourcemaps

When `transform` returns modified code it should also return a sourcemap so that error stack traces and browser devtools point at the original source, not the compiled output. The minimal return shape is:

```js
return { code: transformedCode, map: sourcemapObject }
```

If you are doing string replacements and do not want to compute a sourcemap, returning `{ code, map: null }` is acceptable for development but degrades the debugging experience. For production plugins, use a proper sourcemap library.

### Plugin context (`this`)

Inside any Rollup-compatible hook, `this` is the **plugin context** — an object provided by the bundler that gives you utilities:

- `this.resolve(id, importer)` — resolve an import the same way Rollup/Rolldown would, but from within a hook.
- `this.emitFile({ type: 'asset', fileName, source })` — emit a file into the build output.
- `this.error(message)` / `this.warn(message)` — report errors or warnings through Vite's logging system with proper source attribution.
- `this.getModuleInfo(id)` — inspect a module node in the graph.

Vite-specific hooks receive different context objects. `configureServer` receives the `ViteDevServer`; `transformIndexHtml` receives `{ path, filename, server, bundle }`.

---

## The workflow (copy this)

### 1. Create the plugin file

In your project root (or a `plugins/` directory), create `vite-plugin-demo.js`. Keep the factory pattern from the start — it makes accepting options easy later.

### 2. Scaffold the shape

```js
// plugins/vite-plugin-demo.js
export function demoPlugin(options = {}) {
  return {
    name: 'vite-plugin-demo',
    enforce: 'pre',   // run before Vite's core plugins
    // hooks go here
  }
}
```

### 3. Add `resolveId` + `load` for a virtual module

```js
const virtualModuleId = 'virtual:demo-config'
const resolvedVirtualModuleId = '\0' + virtualModuleId

resolveId(id) {
  if (id === virtualModuleId) {
    return resolvedVirtualModuleId
  }
},

load(id) {
  if (id === resolvedVirtualModuleId) {
    // Generate the module source dynamically
    const payload = JSON.stringify(options.data ?? { hello: 'world' })
    return `export const demoConfig = ${payload}`
  }
},
```

In your application code you can now write:

```js
import { demoConfig } from 'virtual:demo-config'
console.log(demoConfig) // { hello: 'world' }
```

### 4. Add `transform` for a custom file type

Suppose you want to handle `.demo` files — plain text files that you want to expose as a default-export string:

```js
transform(code, id) {
  if (!id.endsWith('.demo')) return null  // pass through
  const escaped = JSON.stringify(code)
  return {
    code: `export default ${escaped}`,
    map: null,
  }
},
```

Return `null` (or nothing) from `transform` when the plugin does not handle the file. Returning null tells Vite to pass the file to the next plugin in the chain.

### 5. Add `transformIndexHtml` to inject a tag

```js
transformIndexHtml: {
  order: 'pre',   // run before Vite's own HTML transforms
  handler(html) {
    return {
      html,
      tags: [
        {
          tag: 'meta',
          attrs: {
            name: 'x-demo-plugin',
            content: 'active',
          },
          injectTo: 'head',
        },
        {
          tag: 'script',
          attrs: { type: 'module', src: '/demo-runtime.js' },
          injectTo: 'body',
        },
      ],
    }
  },
},
```

`transformIndexHtml` can return:
- A string (the full rewritten HTML)
- An array of tag descriptor objects
- An object with `html` (string) and `tags` (array) — use this when you want both

Each tag descriptor has:
- `tag` — the HTML element name
- `attrs` — an object of attribute key/value pairs
- `children` — inner HTML string for elements like `<script>` with inline content
- `injectTo` — one of `'head'`, `'head-prepend'`, `'body'`, `'body-prepend'`

The `order` property on the hook object (not `enforce`) controls where this HTML hook runs relative to other `transformIndexHtml` implementations. `'pre'` means before Vite's default processing; `'post'` means after.

### 6. Register the plugin

```js
// vite.config.js
import { defineConfig } from 'vite'
import { demoPlugin } from './plugins/vite-plugin-demo.js'

export default defineConfig({
  plugins: [
    demoPlugin({ data: { env: 'production-demo' } }),
  ],
})
```

### 7. Verify in dev mode

Run `vite`. Open the browser and import from `virtual:demo-config` — you should see the injected data. Create a `.demo` file, import it, and confirm you get a string. Inspect the HTML source and confirm the injected `<meta>` and `<script>` tags appear.

### 8. Verify in build mode

Run `vite build`. Inspect `dist/index.html` for the injected tags. Inspect the JS chunks — the virtual module's code should be inlined into the consuming chunk.

---

## Produce the artifact

Here is the complete plugin file with all four features wired together and annotated:

```js
// plugins/vite-plugin-demo.js

const virtualModuleId = 'virtual:demo-config'
const resolvedVirtualModuleId = '\0' + virtualModuleId

/**
 * A demonstration plugin covering:
 *  - virtual module (resolveId + load)
 *  - custom file type transform (.demo)
 *  - HTML tag injection (transformIndexHtml)
 *  - hook ordering (enforce: 'pre', apply, transformIndexHtml order)
 *
 * @param {{ data?: Record<string, unknown> }} options
 * @returns {import('vite').Plugin}
 */
export function demoPlugin(options = {}) {
  let resolvedConfig  // stored in configResolved for use elsewhere

  return {
    name: 'vite-plugin-demo',

    // --- Ordering controls ---
    // 'pre' places this plugin before Vite's core plugins in the sorted stack.
    // Remove enforce to run at default position (after Vite core).
    enforce: 'pre',

    // 'serve' | 'build' — omit to run on both. Shown here as a reminder it exists.
    // apply: 'serve',

    // --- Vite-specific: read final config ---
    configResolved(config) {
      resolvedConfig = config
    },

    // --- Virtual module: resolveId ---
    // Called for every import in the graph. Return a non-null value to claim
    // ownership of this id; returning null passes it to the next plugin.
    resolveId(id) {
      if (id === virtualModuleId) {
        return resolvedVirtualModuleId
      }
    },

    // --- Virtual module: load ---
    // Called only after resolveId claimed the id. Generates source code from scratch.
    load(id) {
      if (id === resolvedVirtualModuleId) {
        const payload = JSON.stringify(options.data ?? { hello: 'world' })
        // A valid ES module string — Vite will run it through transform next.
        return `export const demoConfig = ${payload};`
      }
    },

    // --- Custom file type: transform ---
    // Runs after load for every module. Returning null = "not my file, pass through".
    transform(code, id) {
      if (!id.endsWith('.demo')) return null

      // Treat the raw text as a default-export string module.
      const escaped = JSON.stringify(code)
      return {
        code: `export default ${escaped};`,
        map: null,   // no sourcemap — acceptable for simple text passthrough
      }
    },

    // --- HTML injection: transformIndexHtml ---
    // Object form with `order` separates the hook's position from `enforce`.
    // enforce controls plugin position in the stack; order controls HTML hook position.
    transformIndexHtml: {
      order: 'pre',
      handler(html) {
        return {
          html,
          tags: [
            {
              tag: 'meta',
              attrs: {
                name: 'x-demo-plugin',
                content: resolvedConfig?.command ?? 'unknown',
              },
              injectTo: 'head-prepend',  // first thing in <head>
            },
            {
              tag: 'script',
              children: `console.log('[demo-plugin] active in mode: ${resolvedConfig?.mode}')`,
              injectTo: 'body',
            },
          ],
        }
      },
    },

    // --- Dev-only: optional server middleware example ---
    configureServer(server) {
      server.middlewares.use('/__demo__', (req, res) => {
        res.setHeader('Content-Type', 'application/json')
        res.end(JSON.stringify(options.data ?? {}))
      })
    },
  }
}
```

**To consume it in your app:**

```js
// src/main.js
import { demoConfig } from 'virtual:demo-config'
import rawText from './hello.demo'   // any .demo file you create

console.log('config:', demoConfig)
console.log('raw text:', rawText)
```

```
// src/hello.demo  (plain text — no extension handler existed before this plugin)
Hello from a .demo file!
```

```js
// vite.config.js
import { defineConfig } from 'vite'
import { demoPlugin } from './plugins/vite-plugin-demo.js'

export default defineConfig({
  plugins: [
    demoPlugin({
      data: { version: '1.0', feature: 'demo' },
    }),
  ],
})
```

---

## Pitfalls

### Forgetting the `\0` prefix on the resolved virtual module ID

**Symptom:** Other plugins or Vite's file-watching logic attempt to find the virtual module on disk. You see "file not found" errors, or the virtual module works once then breaks on the next file change.

**Fix:** Always return `'\0' + virtualModuleId` from `resolveId`, and check for that prefixed string in `load`. The `\0` byte is invisible in most terminals but meaningful to the tooling ecosystem — it is the agreed-upon signal that this ID is not a real path.

### Returning the wrong thing from `transform`

**Symptom:** Your transform hook seems to be called but nothing changes, or subsequent plugins see the original code.

**Fix:** `transform` must return either `null`/`undefined` (pass through), a string (new code, no sourcemap), or `{ code, map }`. Returning an object without a `code` key, or returning `undefined` after mutating a local variable, silently does nothing. Always return the `{ code, map }` shape when you have genuinely modified the source.

### Confusing `enforce` with `transformIndexHtml`'s `order`

**Symptom:** You set `enforce: 'pre'` expecting your HTML injection to run first, but it still runs after Vite's own HTML transforms.

**Fix:** `enforce` positions the plugin in the overall plugin stack (for `resolveId`, `load`, `transform`, etc.). `transformIndexHtml` has its **own** ordering system via the `order` property on the hook descriptor object. Set `order: 'pre'` on the `transformIndexHtml` object to run before Vite's HTML processing; `order: 'post'` to run after.

### Using `apply: 'serve'` when you also need build output

**Symptom:** Virtual module imports work in dev but produce "module not found" errors in the production build.

**Fix:** Remove `apply` (which defaults to both), or add a second plugin instance for the build phase. `apply: 'serve'` completely removes the plugin from the build pipeline, including `resolveId` and `load`.

### Mutating the config in `configResolved` instead of `config`

**Symptom:** Your config mutations appear to take effect but Vite warns about modification of the resolved config, or changes are ignored.

**Fix:** Use the `config` hook (which runs *before* Vite merges everything) to return a partial config object that Vite deep-merges. Use `configResolved` only to *read* the final config and store it for later use — not to write to it.

```js
// WRONG: modifying resolved config
configResolved(config) {
  config.base = '/my-prefix/'   // don't do this
}

// RIGHT: return a partial config from config()
config() {
  return { base: '/my-prefix/' }
}
```

### Not returning `null` from `transform` for unhandled files

**Symptom:** Performance degradation; files your plugin doesn't own seem to be processed slowly or incorrectly.

**Fix:** Return `null` (or `undefined`) explicitly for any file your `transform` hook does not handle. This is the "pass through" signal. If you forget and return `undefined` by falling off the end of a code path that does process the file, you will silently drop the code for that module.

### Registering `configureServer` side effects without teardown

**Symptom:** During watch mode, file changes that trigger a full server restart accumulate multiple middleware registrations or listeners.

**Fix:** `configureServer` is called once per server start. If your plugin attaches event listeners (e.g., to `server.watcher`), store and remove them in `buildEnd` or via the return-function pattern:

```js
configureServer(server) {
  const handler = (file) => { /* ... */ }
  server.watcher.on('change', handler)
  // Return a teardown function (called on server close/restart)
  return () => server.watcher.off('change', handler)
}
```

---

## Terms used

**Plugin** — A plain JavaScript object (or factory function returning one) with a `name` and hook methods, registered in `vite.config.js` under `plugins`.

**Hook** — A method on a plugin object that Vite calls at a specific point in the pipeline. Hooks are either Rollup-compatible (shared with the bundler) or Vite-specific.

**`enforce`** — Plugin property (`'pre'` | `'post'`) that repositions the entire plugin in Vite's sorted plugin stack. Omitting it places the plugin between Vite's core and build plugins.

**`apply`** — Plugin property (`'serve'` | `'build'` | function) that restricts which pipeline the plugin participates in.

**`resolveId`** — Rollup-compatible hook called for every import statement. Return a non-null string to claim ownership of an import; return null to defer to the next plugin.

**`load`** — Rollup-compatible hook called after `resolveId` for the winning plugin. Returns source code as a string (or `{ code, map }`), generating a module's content without a corresponding file on disk.

**`transform`** — Rollup-compatible hook called after `load` for every module in the graph. Receives the source code and module ID; returns modified code or null to pass through.

**Virtual module** — A module with no file on disk whose source is generated entirely inside a plugin's `load` hook. User-facing IDs use the `virtual:` prefix by convention; internally the resolved ID is prefixed with `\0`.

**`\0` convention** — The null-byte prefix prepended to a virtual module's internal resolved ID. Signals to other plugins and Vite internals that the ID is not a real file path and should not be subjected to file-system lookups.

**`transformIndexHtml`** — Vite-specific hook that receives the raw HTML string of `index.html` (and any other HTML entry points) and can return a modified HTML string or an array of tag descriptor objects to inject.

**Tag descriptor** — The object shape `{ tag, attrs, children, injectTo }` used by `transformIndexHtml` to specify an HTML element to inject and where to place it.

**`injectTo`** — Property on a tag descriptor controlling insertion point: `'head'`, `'head-prepend'`, `'body'`, or `'body-prepend'`.

**`configureServer`** — Vite-specific hook that receives the `ViteDevServer` instance, used to add Connect middleware or attach listeners to the watcher and WebSocket channel.

**`configResolved`** — Vite-specific hook that receives the fully merged, resolved Vite config after all `config` hooks have run. Use it to read — not write — the final config.

**Plugin context (`this`)** — The object bound to `this` inside Rollup-compatible hooks, providing utilities like `this.resolve()`, `this.emitFile()`, `this.error()`, and `this.warn()`.

**`order`** — The property on a `transformIndexHtml` hook descriptor (not the same as `enforce`) that controls when the HTML hook runs relative to other `transformIndexHtml` implementations: `'pre'` before Vite's transforms, `'post'` after.

**`hotUpdate`** — Vite-specific hook introduced in Vite 6 that fires when the file watcher detects a change. It is Environment API-aware and supersedes the older `handleHotUpdate`. Check current Vite docs for deprecation status.

---

## Going deeper

Now that you can write a plugin, the natural next question is: what happens inside the plugin during a file change? How does Vite decide whether a module edit results in a precise hot swap versus a full page reload — and how do you influence that decision from a plugin?

**What to study next:**

- **The `hotUpdate` hook** — this is the plugin's entry point into the HMR pipeline. It gives you the set of affected module nodes and lets you send custom WebSocket messages.
- **`import.meta.hot.accept` boundaries** — understand how the *client side* of HMR works so your plugin's server-side `hotUpdate` logic matches what the client expects.
- **`server.moduleGraph`** — the data structure that represents the live dependency graph during dev. Understanding it is prerequisite to writing meaningful `hotUpdate` logic.
- **The Environment API** (`vite.dev/guide/api-environment-plugins`) — the newer, multi-environment-aware plugin API introduced in Vite 6, relevant if you are writing plugins that need to behave differently for SSR versus client environments.

**Bridge to rung 8:** Rung 7 gave you the plugin API's full surface area. Rung 8 zooms into the HMR machinery that runs on top of it — the WebSocket channel, the module graph traversal that computes the update boundary, and the `accept`/`dispose` lifecycle that decides whether your component hot-swaps or the page reloads.
