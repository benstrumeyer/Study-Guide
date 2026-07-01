# Webpack — Module Bundler: Dictionary

> Exhaustive, alphabetically sorted glossary of Webpack terms of art. Definitions are plain-language; brief examples are included where they clarify usage. Version-specific limits and default values shift across major releases — always verify against the current Webpack docs.

---

## A

**Asset**
Any file that Webpack processes and emits as part of the build output — JavaScript, CSS, images, fonts, JSON, WASM, etc. In modern Webpack, "asset" often specifically refers to non-JS/CSS resources handled by the built-in asset module types rather than by third-party loaders.

**Asset Modules**
A built-in mechanism (introduced to replace `url-loader`, `file-loader`, and `raw-loader`) that handles non-JavaScript resources without extra packages. The four types are `asset/resource` (emit as a separate file), `asset/inline` (inline as a data URI), `asset/source` (inject raw source text), and `asset` (automatic choice between resource and inline based on a size threshold).

---

## B

**Babel-loader**
A Webpack loader that pipes JavaScript files through Babel, transpiling modern or non-standard syntax (JSX, TypeScript via `@babel/preset-typescript`, optional chaining, decorators, etc.) into a target syntax that the runtime environment supports. Configuration lives in `babel.config.js` / `.babelrc` or inline in `module.rules`.

**Bare Specifier**
An import path that is neither relative (`./foo`) nor absolute (`/foo`) — e.g., `import React from 'react'`. Webpack resolves bare specifiers by searching `node_modules` directories (configurable via `resolve.modules`) using the rules described in node_modules resolution.

**Barrel File**
A module (often `index.js`) that re-exports multiple symbols from sibling files in a directory so consumers can import from one path. Barrel files can defeat tree-shaking when they aggregate both used and unused exports from non-pure modules; keeping them side-effect-free and marking packages accordingly mitigates the problem.

**Bundle**
The final file (or set of files) emitted by Webpack after it has resolved, transformed, and concatenated all modules. In a simple configuration there is one bundle; with code splitting there are multiple. "Bundle" is often used informally to mean any output file, including chunks.

---

## C

**Cache Invalidation**
The process by which Webpack detects that a previously cached result is stale and must be recomputed. The persistent filesystem cache stores a snapshot of file contents, timestamps, and build metadata; any change to a watched input invalidates the relevant cache entries. Incorrect `cache.buildDependencies` settings can cause stale cache hits — always include config files as build dependencies.

**Chunk**
A discrete unit of output produced during bundling. The initial chunk contains the entry point module(s) and their synchronous dependencies; async chunks are created for dynamic imports. Multiple chunks may share a runtime; some chunks are never directly loaded by the browser (they are merged or inlined).

**Chunkhash**
A hash value derived from the contents of a specific chunk. Using `[chunkhash]` in output filenames gives each chunk a unique fingerprint that changes only when that chunk's content changes, enabling fine-grained long-term caching. Superseded in many cases by `[contenthash]`, which is more stable across chunk graph changes.

**Code Splitting**
The practice of dividing the application into multiple output chunks so that only the code needed for the current page or interaction is loaded initially. Webpack supports three mechanisms: multiple entry points, the `SplitChunksPlugin`, and dynamic `import()`.

**Compilation**
The object that represents a single build pass inside the Compiler. It holds the module graph, the dependency graph, the chunk graph, and the set of emitted assets for that pass. Plugins hook into compilation lifecycle events to inspect or mutate these data structures during a build.

**Compiler**
The top-level Webpack object created from a configuration object. It manages the overall build lifecycle — reading config, initialising plugins, kicking off compilations, and writing output. In watch mode the same Compiler instance runs repeated Compilations as files change.

**Contenthash**
A hash computed from the final content of an output file (after all transformations). Unlike `[chunkhash]`, `[contenthash]` remains stable even when the chunk graph is restructured but the file's actual bytes do not change. Recommended for long-term caching of CSS extracted with `MiniCssExtractPlugin` and for JavaScript output files.

**CSS-loader**
A Webpack loader that interprets `@import` and `url()` in CSS files, resolving them as Webpack dependencies and returning the CSS as a JavaScript string. It does not inject the CSS into the DOM; that is left to `style-loader` or `MiniCssExtractPlugin`.

---

## D

**Dead-code Elimination**
The compiler step that removes code proven to be unreachable or unused. In Webpack's production pipeline, tree-shaking (via `usedExports` analysis) marks unused exports, and then the Terser minifier physically removes the dead code from the output. Both steps are necessary for effective elimination.

**DefinePlugin**
A built-in Webpack plugin that performs compile-time search-and-replace on source code. Useful for injecting environment values (e.g., `process.env.NODE_ENV`) that allow the minifier to constant-fold branches and dead-strip unreachable code. Values must be JSON-stringified strings: `new webpack.DefinePlugin({ 'process.env.NODE_ENV': JSON.stringify('production') })`.

**Dependency Graph**
The directed graph Webpack builds by starting at the entry point and recursively following every `import`, `require`, or other module reference. Each node is a module; each edge is a dependency. The complete graph determines which modules are included in the bundle and in what order.

**Deterministic ModuleIds**
A Webpack option (`optimization.moduleIds: 'deterministic'`) that assigns stable, content-derived numeric IDs to modules rather than sequential IDs. Sequential IDs shift whenever any module is added or removed, busting unrelated content hashes; deterministic IDs are stable across builds as long as the module's identity does not change, which is important for long-term caching.

**Devtool**
The Webpack configuration key that controls source map generation. The value is a string combining keywords such as `eval`, `source-map`, `cheap`, `module`, and `inline` in various combinations (e.g., `'cheap-module-source-map'`). Each combination represents a different trade-off between build speed, rebuild speed, and source map quality. Verify the exact supported strings in current docs, as the list evolves.

**Dynamic Import**
The ECMAScript `import()` expression (a function-like syntax that returns a Promise). Webpack treats each `import()` call as a split point and creates a separate async chunk for the imported module and its exclusive dependencies. Example: `const { Chart } = await import('./chart.js')`.

---

## E

**Entry Point**
The module (or modules) at which Webpack starts building the dependency graph. Specified via the `entry` config key as a string, array, or object. An object entry creates multiple independent dependency graphs (multi-page applications); an array entry bundles multiple files into one chunk.

**esbuild**
A JavaScript/TypeScript bundler and minifier written in Go, noted for extreme speed. Webpack can delegate transpilation to esbuild via `esbuild-loader` and minification via `EsbuildPlugin`, dramatically cutting build times versus Babel and Terser at the cost of some Babel-plugin ecosystem compatibility.

**ESM vs CommonJS**
The two dominant JavaScript module systems. ESM (`import`/`export`) has a static structure that enables tree-shaking; CommonJS (`require`/`module.exports`) is dynamic and generally opaque to static analysis. Webpack can consume both, but tree-shaking is most effective for ESM modules. Packages distributed as CommonJS are treated as side-effectful opaque blobs unless explicitly annotated otherwise.

**Exports Field**
A field in a package's `package.json` that maps package entry point specifiers to actual file paths, allowing packages to expose multiple entry points, restrict deep imports, and provide separate ESM/CJS/browser/Node.js variants. Webpack respects the `exports` field (and falls back to `main`/`module` for older packages) when resolving bare specifiers.

---

## H

**Hot Module Replacement (HMR)**
A development-mode feature that patches running application code in the browser without a full page reload. Webpack's dev server pushes an incremental update over a WebSocket; the HMR runtime swaps the changed module and runs module-level accept handlers. State can be preserved across updates when frameworks or custom handlers manage it correctly.

**HtmlWebpackPlugin**
A widely used third-party plugin that generates an HTML file and automatically injects `<script>` and `<link>` tags for all emitted chunks. Supports templates (EJS by default) for customising the document structure. Handles hashed filenames automatically, which is its primary value over hand-authored HTML.

---

## L

**Lifecycle Hook**
A named event exposed on the Compiler or Compilation (via Tapable) at which plugins can register callbacks. Examples: `compiler.hooks.emit` fires before assets are written to disk; `compilation.hooks.optimizeChunks` fires during the chunk optimisation phase. Plugins use hooks to observe or mutate the build at precise moments.

**Loader**
A transform function that converts a non-JavaScript resource (or JavaScript that needs transpilation) into a module that Webpack can process. A loader receives file content as input and returns JavaScript (or, for chaining, an intermediate representation). Loaders are configured in `module.rules` and can be composed into a loader chain.

**Loader Chain**
A sequence of loaders applied to a single file, executed right-to-left (last loader in the array runs first). Each loader receives the output of the previous loader as input. For example, `['style-loader', 'css-loader', 'sass-loader']` runs `sass-loader` first (SCSS → CSS), then `css-loader` (CSS → JS string), then `style-loader` (JS string → DOM injection).

**Long-term Caching**
A deployment strategy where output filenames include a content hash so that unchanged files can be served with far-future `Cache-Control` headers. Webpack supports this through `[contenthash]` in output filenames, `SplitChunksPlugin` for stable chunk boundaries, `runtimeChunk` for isolating the manifest, and `deterministic` module/chunk IDs.

---

## M

**Magic Comments**
Special inline comments inside a dynamic `import()` expression that Webpack interprets as configuration. Examples: `/* webpackChunkName: "my-chunk" */` names the chunk; `/* webpackPrefetch: true */` emits a `<link rel="prefetch">` hint; `/* webpackPreload: true */` emits a `<link rel="preload">` hint; `/* webpackMode: "eager" */` disables code splitting for that import.

**Mainfields**
The `resolve.mainFields` config array that lists which `package.json` fields Webpack tries when resolving a package's main entry point. Common values include `browser`, `module`, and `main`. The order matters: Webpack tries them in sequence and uses the first one present. Targeting browsers typically puts `browser` first to pick browser-specific builds; targeting Node puts `main` first.

**Micro-frontend**
An architectural pattern where independently deployed frontend applications are composed into a single user interface at runtime. Webpack's Module Federation is the primary mechanism for implementing micro-frontends in Webpack-based stacks, allowing each app to expose and consume modules across deployment boundaries.

**MiniCssExtractPlugin**
A plugin that extracts CSS from JavaScript bundles into separate `.css` files, enabling parallel loading and proper browser caching of stylesheets. Used in production as an alternative to `style-loader`, which injects CSS into the DOM via `<style>` tags at runtime. Requires pairing `MiniCssExtractPlugin.loader` in `module.rules` instead of `style-loader`.

**Mode (development / production)**
A top-level config key (`mode: 'development'` or `mode: 'production'`) that toggles a set of built-in optimisations and defaults. Production mode enables minification, tree-shaking, scope hoisting, and deterministic IDs; development mode enables readable module names, faster source maps, and HMR-friendly defaults. A third value, `none`, disables all defaults.

**Module**
The fundamental unit of the Webpack dependency graph. Every file that Webpack processes — a `.js`, `.css`, `.png`, `.wasm`, etc. — becomes a module. Webpack wraps each module in a function (in non-ESM output) that provides a local `require`/`exports` scope and registers it in the runtime module registry.

**Module Federation**
A Webpack feature (built in to Webpack 5) that lets separately built and deployed Webpack bundles expose and consume modules from each other at runtime over a network. The host application loads remote entry files and can import federated modules as if they were local, with shared dependency negotiation happening automatically.

**Module Resolution**
The algorithm Webpack uses to turn an import path into an absolute file path. It checks `resolve.alias`, then tries extensions from `resolve.extensions`, then applies the node_modules resolution algorithm. Custom resolvers can be added via plugins.

**module.hot.accept**
The HMR API call that registers a handler for when a module (or its dependencies) is replaced. `module.hot.accept('./foo', callback)` tells the HMR runtime to accept updates to `./foo` and run `callback` after the new version is applied. Without an accept handler, an update bubbles up the module graph until it either finds one or triggers a full page reload.

**module.rules**
The Webpack configuration array where loaders are matched to files via `test` (regex), `include`/`exclude` (path filters), `use` (loader list), and related fields. Each rule object describes which files to transform and how. Rules are evaluated for every module Webpack encounters; multiple rules can match the same file.

---

## N

**Node_modules Resolution**
The algorithm (derived from Node.js) that resolves bare specifiers by walking up the directory tree looking for a `node_modules` folder containing a package matching the specifier, then consulting `package.json` fields (`exports`, `main`, `module`, `browser`) to find the entry file. Controlled in Webpack via `resolve.modules` (directories to search) and `resolve.mainFields`.

---

## O

**Output**
The configuration object (and the resulting files on disk) that describes where and how Webpack writes its emitted assets. Key sub-keys include `output.path` (absolute directory), `output.filename` (JS chunk naming pattern), `output.chunkFilename` (async chunk naming pattern), `output.publicPath`, and `output.clean` (whether to wipe the directory before each build).

---

## P

**Performance Budget**
Configuration under `performance` that instructs Webpack to emit warnings or errors when output assets or entry points exceed specified size thresholds. Useful as a guardrail against accidental bundle bloat. The thresholds are in bytes; check current defaults in the docs.

**Persistent Filesystem Cache**
A Webpack 5 feature (`cache: { type: 'filesystem' }`) that serialises the in-memory build cache to disk between runs. Subsequent builds can deserialise cached module and chunk data, skipping re-parsing and re-transformation of unchanged modules. Dramatically reduces cold-start times on large projects after the first build.

**Plugin**
An object (or class instance) with an `apply(compiler)` method that Webpack calls during initialisation. Plugins hook into the Compiler and Compilation lifecycle via Tapable hooks to implement features that span the entire build — asset emission, bundle analysis, HTML injection, environment variable injection, etc. Unlike loaders (which transform individual files), plugins can interact with the full build graph.

**Prefetch / Preload**
Browser resource hints injected by Webpack via magic comments in dynamic imports. `webpackPrefetch: true` emits `<link rel="prefetch">` — a low-priority hint that the resource may be needed in a future navigation. `webpackPreload: true` emits `<link rel="preload">` — a higher-priority hint that the resource is needed during the current navigation. Misusing preload can harm performance by competing with critical resources.

**Proxy**
A `webpack-dev-server` feature that forwards certain request paths from the dev server to a backend API server, avoiding CORS issues during development. Configured under `devServer.proxy`; uses `http-proxy-middleware` internally. Example: proxying `/api` to `http://localhost:3001`.

**PublicPath**
The URL prefix prepended to all asset URLs emitted into HTML, CSS, and JavaScript at build time. Set via `output.publicPath`. For a CDN deployment you might set it to `'https://cdn.example.com/assets/'`; for a sub-path deployment, `'/app/'`. Can be set to `'auto'` to let the runtime determine it dynamically.

---

## R

**React Fast Refresh**
A React-specific HMR implementation that preserves component state across hot updates and correctly handles hooks. It replaces the older React Hot Loader approach. In Webpack projects, it is wired up via `react-refresh/babel` (Babel plugin) and `@pmmmwh/react-refresh-webpack-plugin` (Webpack plugin) working together.

**Remote / Host (Module Federation)**
In Module Federation, a **host** is the application that consumes modules from one or more **remotes**. A remote is any separately built Webpack application that exposes modules via its `ModuleFederationPlugin` configuration. A single app can be both a host and a remote simultaneously.

**Resolve.alias**
A `resolve` sub-key that maps import path prefixes to absolute filesystem paths, enabling short import paths and easy mocking. Example: `{ '@': path.resolve(__dirname, 'src') }` allows `import Foo from '@/components/Foo'` from anywhere in the project.

**Resolve.extensions**
An array of file extensions that Webpack tries in order when an import omits the extension. Default includes `.js`, `.json`, and (in TypeScript projects) `.ts`, `.tsx`. Keeping this list short improves resolution performance.

**Resolve.modules**
An array of directories Webpack searches when resolving bare specifiers. Defaults to `['node_modules']`. Adding `src` to this array allows writing `import Foo from 'components/Foo'` without a leading `./`, though this can cause confusion and is generally discouraged.

**Rollup**
A JavaScript bundler focused on producing clean, flat ESM output with excellent tree-shaking. Often used to bundle libraries. Webpack is more commonly used for applications. Rollup's scope-hoisting and ESM-first design influenced Webpack's own scope hoisting (`optimization.concatenateModules`) and ESM output support.

**Runtime Chunk**
The small piece of Webpack boilerplate that manages the module registry, chunk loading logic, and inter-chunk communication. By default it is embedded in the main entry chunk. Setting `optimization.runtimeChunk: 'single'` extracts it into its own file, which is important for long-term caching: the runtime changes whenever any chunk's filename changes, so isolating it prevents those changes from invalidating unrelated chunks.

---

## S

**Shared Dependencies (Module Federation)**
Modules declared in the `shared` field of `ModuleFederationPlugin` that multiple federated applications agree to load only once. Webpack negotiates which version to use at runtime (respecting semver ranges), preventing duplicated copies of React, React-DOM, etc. A dependency declared as a singleton will throw if version negotiation would result in two different versions being loaded.

**SideEffects**
A `package.json` field (and a Webpack `module.rules` option) that tells Webpack which files in a package are side-effect-free (i.e., safe to omit if none of their exports are used). `"sideEffects": false` marks the entire package as safe. An array of glob strings whitelists specific files that do have side effects (e.g., global CSS imports). Incorrect annotations can cause Webpack to incorrectly delete code that is needed.

**Singleton Dependency (Module Federation)**
A shared dependency in Module Federation configured with `singleton: true`, meaning only one instance of it may exist across all federated apps in the page. If version negotiation would require loading two different versions, Webpack emits a warning (or error) and uses one version for all consumers. Essential for libraries like React that break if instantiated twice.

**Source Map**
A file (or inline data blob) that maps positions in generated/minified output back to the original source files, enabling browser DevTools to display and debug original code. Controlled in Webpack via the `devtool` option. Different presets trade off map quality, build speed, and file size.

**SplitChunksPlugin**
A built-in Webpack plugin (configured under `optimization.splitChunks`) that automatically extracts shared modules into separate chunks to avoid duplication across entry points or async chunks. Highly configurable via `chunks`, `minSize`, `minChunks`, `cacheGroups`, and other options. Replaces the older `CommonsChunkPlugin` from Webpack 3.

**Stats**
The detailed build information object that Webpack produces after each compilation. Contains module counts, chunk names, asset sizes, timings, warnings, errors, and the full module graph. Accessible via the `stats` CLI flag, the Node.js API callback, or `webpack-bundle-analyzer`. Configurable to control verbosity (`stats: 'minimal'`, `stats: 'verbose'`, etc.).

**Style-loader**
A Webpack loader that injects CSS (received as a JavaScript string from `css-loader`) into the DOM by creating `<style>` elements at runtime. Convenient in development but not suitable for production, where extracted `.css` files (`MiniCssExtractPlugin`) are preferred for caching and parallel loading.

---

## T

**Tapable**
The event-emitter library at the core of Webpack's plugin system. It provides a set of hook classes (`SyncHook`, `AsyncSeriesHook`, `AsyncParallelHook`, etc.) that the Compiler and Compilation use to broadcast lifecycle events. Plugins call `hook.tap()`, `hook.tapAsync()`, or `hook.tapPromise()` to register listeners. Understanding Tapable is essential for writing non-trivial Webpack plugins.

**Terser**
A JavaScript minifier (fork of UglifyJS) used by Webpack in production mode to compress and mangle output JavaScript. It removes whitespace, shortens variable names, and eliminates dead code identified by tree-shaking. Configured via `optimization.minimizer` with `TerserPlugin`. Can also be replaced with `EsbuildPlugin` for faster (though sometimes less optimal) minification.

**Tree-shaking**
Static analysis that removes unused exports from ESM modules before the final bundle is emitted. Webpack marks exports as "used" or "unused" based on import statements (via `optimization.usedExports`), then the minifier physically removes the unused code. Requires ESM syntax (not CommonJS) and accurate `sideEffects` annotations to be effective.

---

## U

**UsedExports**
The Webpack optimisation (`optimization.usedExports: true`, enabled by default in production) that analyses which exports of each module are actually imported elsewhere. Unused exports are annotated with a comment (`/* unused harmony export */`) so the minifier can remove them. This is the first phase of tree-shaking; physical removal happens in the minifier.

---

## V

**Vendor Chunk**
A chunk (commonly named `vendors`) that contains third-party dependencies extracted from `node_modules`. Splitting vendor code into its own chunk means it changes infrequently and can be cached by browsers independently of application code. Created by configuring a `cacheGroups` entry in `SplitChunksPlugin` that matches `node_modules`.

**Vite**
A build tool that uses native ES module imports in development (no bundling, instant server start) and Rollup for production builds. Offers a dramatically faster dev-server experience than Webpack-dev-server for most projects. Not a drop-in replacement for Webpack — plugin ecosystems, config APIs, and some advanced features (e.g., Module Federation) differ. Webpack remains more flexible for complex enterprise setups.

---

## W

**Webpack-bundle-analyzer**
A third-party plugin that generates an interactive treemap visualisation of bundle contents, showing which modules occupy the most space. Invaluable for identifying bloated dependencies, duplicate packages, and missed tree-shaking opportunities. Run as a one-off with `ANALYZE=true` env var or always as a plugin in a separate stats-only build.

**Webpack-dev-server**
A development HTTP server (separate npm package) that serves Webpack output from memory, watches for file changes, and supports HMR and proxy features. Does not write files to disk during development. Configuration lives under the `devServer` key in `webpack.config.js`.

---
