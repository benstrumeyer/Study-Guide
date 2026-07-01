---
title: "Vite — Frontend Build Tool: Dictionary"
tags: [vite, build-tools, frontend, dictionary]
updated: 2026-06-13
---

# Vite — Frontend Build Tool: Dictionary

Exhaustive, alphabetically sorted glossary of every term of art in the Vite ecosystem. Verified against Vite 6/7/8 docs and the emerging Rolldown/Oxc toolchain as of June 2026. Where exact numbers would drift, behavior is described qualitatively — check the current official docs for precise defaults.

---

## A

**apply (plugin option)**
A plugin property that restricts when a plugin runs: `'build'` (production build only), `'serve'` (dev server only), or a function `(config, { command }) => boolean` for conditional logic. Without `apply`, a plugin runs in both modes.

**assetsInlineLimit**
A `build` config option (in bytes) controlling when small static assets get base64-inlined into the output JavaScript instead of emitted as separate files. Assets below the threshold are inlined to reduce round-trips; assets at or above it become hashed file references. Ignored in library mode (all assets are always inlined there).

**assetsInclude**
A config option specifying additional file extensions or patterns that Vite should treat as static assets (returning a URL when imported). Useful for uncommon binary types not in Vite's built-in asset list.

---

## B

**base path**
The `base` config option — the public URL root at which the app is served or deployed (e.g. `'/my-app/'` or `'https://cdn.example.com/'`). Vite rewrites all asset references and import paths to be relative to this base at build time.

**build.cssCodeSplit**
When `true` (default), CSS imported by async JS chunks is extracted into its own file and fetched alongside the chunk. Setting it to `false` collects all CSS into one file injected via the entry point.

**build.lib**
See **library mode**.

**build.minify**
Controls which minifier is used on production output. Historically accepted `'esbuild'` or `'terser'`; in Vite 8 with Rolldown the default minifier is Rolldown's built-in Oxc-powered minifier. `false` disables minification entirely.

**build.rollupOptions**
A passthrough of Rollup/Rolldown configuration merged into Vite's internal bundler config. Accepts `input`, `output`, `external`, `plugins`, `manualChunks`, and every other Rollup option. In Vite 8 this goes to Rolldown via a compatibility layer.

**build.target**
The JS/browser targets for the production bundle (e.g. `'es2020'`, `['chrome87', 'firefox78']`). Vite (via esbuild or Oxc) transpiles syntax to match; features not natively available in targets are polyfilled or lowered. Does not affect dev-server transforms.

---

## C

**chunk**
A discrete output file produced by the bundler. Entry chunks correspond to your HTML entry points; dynamic chunks are created from dynamic imports; vendor chunks group shared dependencies (see **manualChunks**). Each chunk gets a content-hash in its filename for cache-busting.

**CJS / CommonJS**
The module format used by Node.js (`require` / `module.exports`). Browsers cannot execute CJS natively. During **dependency pre-bundling**, Vite converts CJS packages to ESM so the browser can consume them. See also **CommonJS interop**.

**code splitting**
The practice of breaking the output into multiple chunks loaded on demand instead of one monolithic bundle. Vite splits automatically at every `import()` call; additional splits can be forced via `build.rollupOptions.output.manualChunks`.

**CommonJS interop**
The translation layer between CJS packages and ES module consumers. During pre-bundling, esbuild (Vite ≤7) or Oxc/Rolldown (Vite 8) rewrites CJS exports so named imports like `import { debounce } from 'lodash'` work correctly even though lodash ships as CJS.

**configResolved hook**
A Vite-only plugin hook called after the fully resolved config object is finalized. Plugins use it to read the final config state without being able to change it. Useful for storing config references or emitting warnings.

**configurePreviewServer**
A Vite plugin hook analogous to `configureServer` but for the **preview server** (the `vite preview` command). Lets plugins inject middleware or hooks into the static-file serving layer used to preview production builds locally.

**configureServer**
A Vite plugin hook that receives the `ViteDevServer` instance. Used to attach custom middleware, tap into the file-system watcher, access the WebSocket server, or extend the dev server's HTTP routing. Runs before Vite's own internal middleware.

**create-vite**
The official scaffolding CLI (`npm create vite@latest`). Prompts for a framework (React, Vue, Svelte, etc.) and variant (TypeScript or plain JS), then generates a starter project with a minimal `vite.config` and `package.json`. Equivalent to `npm init vite`.

**CSS Modules**
A scoping mechanism where CSS class names are locally scoped to the importing component. In Vite, any file ending in `.module.css` (or `.module.scss`, `.module.less`, etc.) is treated as a CSS Module. Importing it returns a JS object mapping original class names to hashed, unique class names. Configurable via `css.modules`.

---

## D

**define replacement**
The `define` config option performs static string replacement of global identifiers at build time. Keys are bare identifiers (e.g. `__APP_VERSION__`); values are JSON-serializable strings that get substituted verbatim. Unlike `import.meta.env`, `define` replacements also apply to dependencies.

**dependency pre-bundling**
A one-time startup step where Vite bundles bare-specifier imports from `node_modules` into single ESM files, cached in `node_modules/.vite`. This serves two purposes: (1) converting CJS/UMD packages to ESM, and (2) collapsing packages with many internal modules (like `lodash-es`) into one file to avoid **request waterfall** problems. The output is served with strong HTTP caching.

**dev server**
The development HTTP server started by `vite` (or `vite dev`). It serves files via **native ESM** with **on-demand transform** — no bundle step runs before the browser can load the first module. It provides **HMR**, **dependency pre-bundling**, and middleware extensibility. Under the hood it is a Node.js HTTP server (using Connect).

**dynamic import**
A standard JavaScript expression (`import('./module.js')`) that loads a module asynchronously at runtime. Vite treats every dynamic import as a **code splitting** boundary, emitting a separate chunk for the imported subtree. The returned value is a Promise resolving to the module namespace object.

---

## E

**enforce (plugin option)**
A plugin property — `'pre'` or `'post'` — that shifts its position in the plugin execution order relative to Vite's core plugins. `'pre'` plugins run before Vite's built-in transform; `'post'` plugins run after. Without `enforce`, a plugin slots in the middle (after `'pre'`, before `'post'`).

**Environment API**
A first-class API introduced in Vite 6 that formalises the concept of isolated execution environments (e.g. `client`, `ssr`, `edge`). Each environment has its own module graph, plugin pipeline, and runner. Framework authors use it to provide dev experiences that closely mirror production topology — for example, running the server render in a separate worker from the browser preview. Most single-SPA users never interact with it directly.

**esbuild**
A Go-based JS/TS bundler and minifier used by Vite ≤7 for: (1) **dependency pre-bundling**, and (2) transpiling TypeScript and JSX in the dev server. In Vite 8, esbuild is replaced by **Oxc** (for transforms) and **Rolldown** (for bundling). `esbuild` options can still be passed via the `esbuild` config key to control JSX, target, and other transform settings in Vite 7 and below.

**ES modules (ESM)**
The standardised JavaScript module system (`import` / `export`). Browsers natively execute ESM over HTTP without a bundler. Vite's dev server exploits this: it serves each source file as its own ESM response, transforming only what the browser requests.

**externalized peer deps**
Dependencies declared as `external` in `rollupOptions` (or Vite's internals for SSR) are not bundled — they are left as bare `import` statements in the output, expecting the host environment to supply them. In **library mode** you typically externalize `react`, `vue`, etc. so consumers don't get a second copy.

---

## F

**Fast Refresh**
The React-specific HMR strategy implemented by `@vitejs/plugin-react` (using `react-refresh`). Unlike plain module replacement, Fast Refresh preserves component local state across edits — it re-renders only the changed component subtree without unmounting. It requires components to be in isolated modules (hooks/components not mixed with non-React exports).

---

## G

**glob import** — see **import.meta.glob**.

---

## H

**handleHotUpdate / hotUpdate**
Plugin hooks for intercepting HMR file-change events. `handleHotUpdate` (Vite ≤5 name) receives a `HmrContext` with the changed file, the affected modules, the server, and a timestamp. Returning a filtered module array overrides which modules get hot-updated. In Vite 6+ the preferred name is `hotUpdate`, which additionally receives environment context. Used for custom HMR logic such as invalidating a cache or sending custom WebSocket events.

**HMR (Hot Module Replacement)**
A dev-server feature that updates only the changed module (and its dependents) in the browser without a full page reload. Vite's HMR is near-instant because it sends a small WebSocket message pointing the browser to the changed file; the browser re-imports just that module. Component state can be preserved if the module opts in via `import.meta.hot.accept`.

**hot accept** — see **import.meta.hot.accept**.

**hot dispose** — see **import.meta.hot.dispose**.

---

## I

**import.meta.env**
A special object injected by Vite at build time containing environment variables. Always includes `MODE` (the current mode string), `BASE_URL` (the resolved base path), `DEV` (boolean), and `PROD` (boolean). User-defined variables with a `VITE_` prefix from `.env` files are also exposed here. Accessing non-`VITE_`-prefixed variables returns `undefined` in the browser bundle for security.

**import.meta.glob**
A Vite-specific static analysis function for bulk-importing many modules matching a glob pattern. Example: `const mods = import.meta.glob('./dir/*.ts')` returns an object of lazy dynamic imports keyed by path. Pass `{ eager: true }` for synchronous import of all matches. Supports query options like `{ as: 'raw' }`.

**import.meta.hot**
The HMR client API object injected by Vite into every module during development. It provides `accept`, `dispose`, `prune`, `invalidate`, `data`, and event-listener methods. In production builds, dead-code elimination strips all `import.meta.hot` branches away (they evaluate to `undefined`).

**import.meta.hot.accept**
Registers a callback to be called when the module (or a listed dependency) is hot-updated. Called with zero args: the module accepts its own updates. Called with a dependency path and callback: the module reacts to changes in that dep without reloading itself. Multiple deps can be listed as an array.

**import.meta.hot.data**
A plain object that persists across HMR updates of the same module. Plugins and modules write values onto it in `dispose` callbacks; the next version of the module reads them back on load. Useful for preserving WebSocket connections, timers, or accumulated state across hot swaps. Re-assigning `data` itself is not supported — mutate its properties instead.

**import.meta.hot.dispose**
Registers a cleanup callback invoked just before the current module version is replaced. Receives the `data` object so state can be passed forward. Use it to tear down subscriptions, cancel timers, or remove DOM nodes created by the outgoing module.

**import.meta.url**
A standard ESM meta-property holding the fully resolved URL of the current module. Vite passes it through unchanged in dev (the browser resolves it natively) and rewrites it during production builds to the correct hashed asset URL. Commonly used to construct asset URLs: `new URL('./sprite.png', import.meta.url)`.

---

## L

**library mode**
A `build.lib` configuration that makes Vite build a distributable library instead of a web app. You supply an entry point, a global name (for UMD), and output formats. Vite skips HTML processing and emits only JS (and CSS) files. Peer dependencies should be externalized via `rollupOptions.external`.

**load hook**
A Rollup/Vite plugin hook called after `resolveId` to supply module source code programmatically. Return a string (or `{ code, map }`) to provide the module; return `null` to let the next plugin handle it. Essential for **virtual modules**.

**loadEnv**
A Vite helper function (`import { loadEnv } from 'vite'`) that reads `.env` files for a given mode and directory. Used inside `vite.config` when you need env variables during config resolution itself (before `import.meta.env` exists). Returns a plain object of variable names to string values.

---

## M

**manualChunks**
A `build.rollupOptions.output.manualChunks` option controlling which modules land in which output chunk. Accepts an object mapping chunk names to arrays of module IDs, or a function `(id) => chunkName | undefined`. Typical use: grouping all `node_modules` into a `vendor` chunk for long-term caching.

**middleware mode**
A `server.middlewareMode` config option that starts Vite's dev server without binding to its own HTTP port. Instead, Vite exports `vite.middlewares` — a Connect-compatible middleware stack — for you to mount inside an existing Express/Fastify/Koa server. Essential for SSR setups where the app's own server handles routing.

**mode**
A string label (`'development'`, `'production'`, or any custom value) passed via `--mode` flag or config. Controls which `.env` files load (`.env.development`, `.env.production`, etc.), the value of `import.meta.env.MODE`, and whether `import.meta.env.DEV` / `PROD` are true. The dev server defaults to `'development'`; `vite build` defaults to `'production'`.

**ModuleRunner**
An API introduced in Vite 6 (replacing `server.ssrLoadModule`) for executing modules in a potentially separate process or runtime. A `ModuleRunner` processes code through Vite's plugin pipeline and evaluates it in its target environment. `moduleRunner.import(url)` is the new idiomatic way to server-side-render a module.

**module graph**
Vite's in-memory map of all modules the dev server has transformed, their inter-dependencies, and their HMR boundaries. When a file changes, Vite walks the module graph to find all affected modules and determine the minimal HMR update payload. Accessible in plugins via `server.moduleGraph`.

**modulepreload**
An HTML feature (`<link rel="modulepreload">`) that instructs browsers to fetch and parse JS modules before they are imported, eliminating latency for known dependencies. Vite automatically injects `modulepreload` link tags for entry chunks and their statically known imports at build time. Controlled via `build.modulePreload`.

---

## N

**native ESM**
ES modules loaded directly by the browser over HTTP without bundling. Vite's dev server exploits native ESM: each source file is an independent HTTP response; the browser drives module discovery by following `import` statements. No bundle graph is constructed during development — only requested files are transformed.

**node_modules/.vite**
The on-disk cache directory for **dependency pre-bundling** output. Contains esbuild-optimized (Vite ≤7) or Rolldown-optimized (Vite 8) ESM builds of all pre-bundled packages, plus a metadata JSON tracking which deps were bundled and with what options. Served with strong HTTP cache headers (`max-age=31536000, immutable`). Delete it (or run `vite --force`) to force re-bundling.

---

## O

**on-demand transform**
Vite's dev-server strategy of transforming each file only when the browser first requests it, not upfront. TypeScript is compiled, JSX is transformed, and CSS is processed only for modules the browser imports. This makes cold-start and file-change response times nearly constant regardless of project size.

**optimizeDeps**
The config namespace governing **dependency pre-bundling** behaviour. Key options: `include` (force-add deps to bundling even if not auto-detected), `exclude` (skip bundling a dep), `force` (invalidate cache on startup), and `entries` (override where Vite scans for imports). Useful when a dependency is generated by a plugin transform and not discoverable by static scan.

**output formats**
The JS module format(s) emitted by a build. In **library mode**, common choices are `'es'` (ESM, `.js`/`.mjs`), `'cjs'` (CommonJS, `.cjs`), and `'umd'` (Universal Module Definition, works in browsers via global or AMD). `'iife'` is available for standalone browser scripts. Default library formats are `['es', 'umd']` for a single entry, or `['es', 'cjs']` for multiple entries. Regular app builds always emit `'es'` chunks.

**Oxc**
A Rust-based JavaScript/TypeScript toolchain (parser, resolver, transformer, linter, minifier) developed by VoidZero. In Vite 8, Oxc replaces esbuild for source transforms in the dev server and for minification in production builds. It is significantly faster than esbuild and shares the same team and governance as Rolldown.

---

## P

**plugin API**
Vite's extension interface, which is a superset of Rollup's plugin API. A Vite plugin is a plain object (or a factory function returning one) with a `name` property and optional hook functions. Vite plugins run in both dev and build unless restricted by `apply`. Universal Rollup hooks work in both contexts; Vite-specific hooks (like `configureServer`, `transformIndexHtml`) only fire in the appropriate context.

**PostCSS**
A CSS post-processing tool driven by plugins (autoprefixer, nesting, custom media, etc.). Vite automatically picks up any `postcss.config.js` (or `postcss.config.cjs`, or a `postcss` key in `package.json`) in the project root and runs PostCSS on every CSS file it processes. No additional Vite config is required for basic PostCSS integration.

**preview server**
The server started by `vite preview`. It statically serves the `dist/` folder produced by `vite build`, giving an accurate local preview of the production bundle without a full deployment. Not intended for production use. Configurable via `preview.*` config options; extensible via the `configurePreviewServer` plugin hook.

**production build**
The output of `vite build`. Vite uses Rollup (Vite ≤7) or Rolldown (Vite 8) to bundle all application code into optimised, tree-shaken, minified, code-split output files in the `dist/` directory. Unlike the dev server, the production build is a true bundle with full static analysis.

**publicDir**
A directory (default `public/`) whose contents are copied verbatim into the `dist/` root at build time, without hashing or transformation. Files here are served at the root URL path during development. Use it for files that must keep exact names (e.g. `robots.txt`, `favicon.ico`).

---

## Q

**query suffix**
URL query parameters appended to an import path to request a non-default representation of an asset:
- `?raw` — returns the file contents as a plain string.
- `?url` — returns the resolved public URL of the asset (useful for files outside the normal asset pipeline).
- `?worker` — imports the file as a Web Worker constructor; `?sharedworker` does the same for `SharedWorker`.
- `?inline` — forces a small asset to be base64-inlined regardless of `assetsInlineLimit`.
- `?no-inline` — prevents inlining even if the asset is below the limit.

Example: `import workerUrl from './heavy.js?worker'`.

---

## R

**request waterfall**
The performance problem that occurs when a browser must fetch module A, discover it imports B, fetch B, discover it imports C, and so on — each round-trip sequential. Vite mitigates this in dev with **dependency pre-bundling** (collapsing many small dep files into one) and in production by injecting **modulepreload** hints so the browser fetches the entire import graph in parallel.

**resolve.alias**
A config option mapping import path prefixes to actual filesystem paths. Example: `{ '@': '/src' }` makes `import Foo from '@/components/Foo'` resolve to `src/components/Foo`. Aliases apply in JS imports, CSS `@import`, and HTML `src` attributes. Vite also accepts the Rollup `resolve.alias` array format for pattern-based aliases.

**resolveId hook**
A Rollup/Vite plugin hook that intercepts module resolution. Given an import specifier and its importer, return a resolved string ID (or `null` to defer). Essential for **virtual modules** (returning an id that no real file matches) and for remapping imports to alternative paths.

**rolldown-vite**
A transitional npm package that runs Vite 7's feature set but with Rolldown as the underlying bundler instead of Rollup/esbuild. Intended as an intermediate migration step: swap `vite` for `rolldown-vite` in `package.json` to test Rolldown compatibility before upgrading to Vite 8. Rolldown reached Release Candidate status in January 2026.

**Rolldown**
A Rust-based JavaScript bundler developed by VoidZero, designed as a drop-in replacement for Rollup with a compatible plugin API. Uses **Oxc** internally for parsing, transformation, and minification. Rolldown is reported to be substantially faster than Rollup for large projects. Vite 8 ships with Rolldown as the default bundler for both dev (pre-bundling) and production builds, replacing the previous esbuild + Rollup split.

**rollupOptions compatibility layer**
In Vite 8 / rolldown-vite, `build.rollupOptions` is still accepted and its options are translated into the equivalent Rolldown configuration. Most Rollup plugin APIs work without changes through a compatibility shim; advanced plugin features using internal Rollup context APIs may require updates. The goal is near-complete Rollup plugin compatibility.

**Rollup**
A JavaScript bundler that Vite ≤7 uses for production builds. Known for excellent tree-shaking and a clean plugin API. Vite's plugin system extends Rollup's, so most Rollup plugins work in Vite. In Vite 8, Rolldown replaces Rollup, but the plugin API remains compatible.

---

## S

**SSR (Server-Side Rendering)**
A mode where Vite transforms and executes your application code in Node.js (or another server runtime) to render HTML, instead of (or in addition to) shipping it to a browser. Vite has dedicated SSR support: the dev server can load SSR modules on demand, and the production build can emit SSR-targeted bundles alongside the client bundle.

**ssr.noExternal**
An SSR config option listing packages that should be bundled into the SSR build rather than `require`'d from `node_modules` at runtime. Useful for packages that ship only ESM (which Node.js CJS `require` cannot load) or that contain Vite-specific syntax that needs transformation.

**ssrLoadModule**
The legacy Vite API (`server.ssrLoadModule(url)`) for importing a module through the SSR plugin pipeline during development. Deprecated in Vite 6 in favour of **ModuleRunner** / `moduleRunner.import(url)`. Still works in Vite 6/7 for backward compatibility but will eventually be removed.

---

## T

**transform hook**
A Rollup/Vite plugin hook that receives module source code and returns transformed code (and optionally a source map). The return value is chained: each plugin's output becomes the next plugin's input. In Vite's dev server, transforms run lazily on the first browser request for a module.

**transformIndexHtml**
A Vite-specific plugin hook for modifying the HTML entry point(s). Receives the HTML string and can return a modified string or an array of descriptor objects that inject `<script>`, `<link>`, or other tags at specific positions (e.g. `head-prepend`, `body`). Runs in both dev and build. Example use: injecting a Content Security Policy meta tag.

**tree-shaking**
Dead-code elimination performed by the bundler at build time. The bundler traces which exports are actually imported across the module graph and drops unused exports. Vite's production build (via Rollup or Rolldown) applies tree-shaking automatically. Requires ES module syntax — CJS packages cannot be tree-shaken at the consumer level.

---

## U

**universal hooks**
Plugin hooks that behave identically in both the Vite dev server and the Rollup/Rolldown production build. These are standard Rollup hooks: `resolveId`, `load`, `transform`, `buildStart`, `buildEnd`, `moduleParsed`, `renderChunk`, `generateBundle`, etc. Contrast with Vite-specific hooks (`configureServer`, `transformIndexHtml`) that only fire in the appropriate context.

---

## V

**virtual module**
A module that exists only in a plugin's logic — it has no corresponding file on disk. Convention: name it with a `virtual:` prefix (e.g. `virtual:my-data`), then in the plugin prefix the resolved id with `\0` (the null byte) to prevent other plugins from trying to resolve it as a real file. Example: a plugin that exposes the current git commit hash as `import hash from 'virtual:git-hash'`.

**vite.config**
The project's Vite configuration file. Vite auto-discovers `vite.config.js`, `vite.config.ts`, `vite.config.mjs`, or `vite.config.cjs` in the project root. Export a config object, a `defineConfig`-wrapped object, or an async factory function. Receives `command` (`'serve'` or `'build'`) and `mode` as arguments when exported as a function.

**VITE_ prefix**
The required prefix for environment variable names defined in `.env` files to be exposed to client-side code via `import.meta.env`. Variables without this prefix are loaded by Vite internally but are intentionally not forwarded to the browser bundle, preventing accidental secret leakage. Example: `VITE_API_URL=https://api.example.com` becomes `import.meta.env.VITE_API_URL`.

**Vite**
A frontend build tool and dev server created by Evan You (creator of Vue.js). In development, it serves source files as **native ESM** with **on-demand transform** for near-instant startup and sub-millisecond HMR. For production, it bundles with **Rollup** (Vite ≤7) or **Rolldown** (Vite 8) for optimised, tree-shaken output. The name means "fast" in French.

---

## W

**webpack migration**
The process of moving a webpack-based project to Vite. Common pain points: webpack-specific syntax (`require.context`, `process.env` injections, loader syntax in imports) does not exist in Vite. `require.context` is replaced by **import.meta.glob**. `process.env.NODE_ENV` is typically handled via `define` or `import.meta.env.MODE`. Most webpack loaders have equivalent Vite plugins. Aliases defined in `webpackConfig.resolve.alias` move to `resolve.alias`.

**`?worker` / `?sharedworker`** — see **query suffix**.

---

## X / Y / Z

*(No established Vite terms of art begin with X, Y, or Z as of Vite 8.)*

---

*Sources: [Vite 6.0 release announcement](https://vite.dev/blog/announcing-vite6) · [Vite 8 Beta: The Rolldown-powered Vite](https://vite.dev/blog/announcing-vite8-beta) · [Environment API docs](https://vite.dev/guide/api-environment) · [HMR API docs](https://vite.dev/guide/api-hmr) · [Plugin API docs](https://vite.dev/guide/api-plugin) · [Dependency Pre-Bundling docs](https://vite.dev/guide/dep-pre-bundling) · [Static Asset Handling docs](https://vite.dev/guide/assets) · [SSR docs](https://vite.dev/guide/ssr) · [Build docs](https://vite.dev/guide/build) · [VoidZero January 2026 recap](https://voidzero.dev/posts/whats-new-jan-2026)*
