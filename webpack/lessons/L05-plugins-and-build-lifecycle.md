# Plugins and the Build Lifecycle (Tapable Hooks)
> **Plugins are the whole-build layer**: while loaders transform individual files, plugins reach into the compilation lifecycle and reshape everything else.

**Tier:** Intermediate  ·  **Lesson handle:** Replace a hand-maintained `index.html` and inline env handling with `HtmlWebpackPlugin`, `MiniCssExtractPlugin`, and `DefinePlugin` — then write a ten-line custom plugin that taps a real compilation hook and logs every emitted asset.

---

## Intuition

Picture a car assembly line. Loaders are the workers at individual stations — one paints a door, one welds a panel, one installs a window. They operate on a single part at a time, in isolation.

Plugins are the factory managers. They don't touch individual parts directly. Instead, they stand at control booths wired into the intercom system and listen for announcements: "Line started." "Body frame is complete." "Quality check beginning." "Car rolling off the end." When a manager hears an announcement they care about, they lean in and do something — record a timestamp, reroute a part, generate a shipping manifest, flash a warning light.

Webpack's intercom system is called **Tapable**. The compilation is the assembly line. Plugins tap hooks on that line to do their work at precisely the right moment.

This is why plugins feel mysterious when you first use them — you paste in a `new HtmlWebpackPlugin(...)` and something magic happens. But it isn't magic: that plugin is quietly listening for the moment webpack finishes emitting assets, then generating an HTML file that references them. Once you can see the hooks, the magic dissolves.

And once the magic dissolves, you can write your own.

---

## What's Actually Happening

### The Compiler and the Compilation

When you run webpack, two big objects come to life:

**The Compiler** is the long-lived orchestrator. It is created once per webpack process and represents the entire configured webpack environment — your `webpack.config.js` settings, your plugins, your environment. If you run `webpack --watch`, the same compiler persists across every rebuild. Think of it as the factory itself.

**The Compilation** is created fresh for every build (or every rebuild in watch mode). It holds the current build's module graph, chunk graph, emitted assets, errors, and warnings. It is the current run of the assembly line — it exists, does its work, and its outputs are the build artifacts.

Plugins almost always interact with both:
- They hook into the **compiler** at registration time (the `apply` method runs once).
- Their callbacks receive a **compilation** object to read or modify the current build.

### Tapable: The Hook System

Webpack uses a library called **Tapable** (developed alongside webpack, often shipped with it) to implement its event/hook system. You don't import Tapable directly when writing a simple plugin — you just call `.tap()` on hooks that already exist on the compiler or compilation objects.

There are several hook types, but the three you'll encounter most often are:

| Hook type | Behavior |
|---|---|
| `SyncHook` | Subscribers run synchronously in registration order; return values are ignored |
| `AsyncSeriesHook` | Subscribers run asynchronously, one after another; each must call a callback or return a promise before the next runs |
| `AsyncParallelHook` | Subscribers run asynchronously and concurrently |

To tap a sync hook:
```js
compiler.hooks.done.tap('MyPlugin', (stats) => {
  console.log('Build finished!');
});
```

To tap an async hook (callback style):
```js
compiler.hooks.emit.tapAsync('MyPlugin', (compilation, callback) => {
  // do something async
  callback();
});
```

To tap an async hook (promise style):
```js
compiler.hooks.emit.tapPromise('MyPlugin', (compilation) => {
  return Promise.resolve(); // resolve when done
});
```

The string you pass as the first argument (`'MyPlugin'`) is just a label used in error messages and debugging — it has no functional effect, but keep it meaningful.

### Key Lifecycle Hooks

These are the hooks you'll most often encounter or read about. The full list is long — check the official webpack documentation for the exhaustive reference. Here are the most load-bearing ones:

**On the Compiler:**
- `compiler.hooks.environment` — very early; environment is being prepared
- `compiler.hooks.entryOption` — entry options have been processed
- `compiler.hooks.beforeRun` — just before a build run starts
- `compiler.hooks.run` — build run is starting
- `compiler.hooks.compilation` — a new compilation is being created (fired every rebuild in watch mode); this is where most plugins inject themselves into the compilation
- `compiler.hooks.emit` — assets are about to be written to disk; **this is the last moment you can modify the output**
- `compiler.hooks.afterEmit` — assets have been written; safe for side effects like notifications
- `compiler.hooks.done` — stats object is ready; everything is complete

**On the Compilation:**
- `compilation.hooks.buildModule` — a module is about to be built
- `compilation.hooks.succeedModule` — a module was built successfully
- `compilation.hooks.finishModules` — all modules have been built
- `compilation.hooks.seal` — module graph is being sealed (no more modules can be added)
- `compilation.hooks.afterSeal` — graph is sealed; chunk graph is about to be built
- `compilation.hooks.processAssets` — assets are being processed/generated; this is the recommended modern hook for generating or transforming output files

```mermaid
flowchart TD
    A["compiler.hooks.environment"] --> B["compiler.hooks.entryOption"]
    B --> C["compiler.hooks.beforeRun"]
    C --> D["compiler.hooks.run"]
    D --> E["compiler.hooks.compilation<br/>(new Compilation created)"]
    E --> F["compilation.hooks.buildModule<br/>(per module)"]
    F --> G["compilation.hooks.succeedModule"]
    G --> H["compilation.hooks.finishModules"]
    H --> I["compilation.hooks.seal"]
    I --> J["compilation.hooks.afterSeal"]
    J --> K["compilation.hooks.processAssets"]
    K --> L["compiler.hooks.emit"]
    L --> M["compiler.hooks.afterEmit"]
    M --> N["compiler.hooks.done"]
```
*The order a plugin can rely on when it taps compiler and compilation hooks across one build.*

### The Plugin Contract

Every webpack plugin must be either:
1. A class (or constructor function) with an `apply(compiler)` method, or
2. A plain object with an `apply(compiler)` method

The `apply` method is called exactly once by webpack when the plugin is registered. It receives the compiler, and from that point the plugin uses `.tap()` calls to subscribe to hooks — the callbacks run at the appropriate moment during the build.

```js
class MyPlugin {
  apply(compiler) {
    compiler.hooks.done.tap('MyPlugin', (stats) => {
      // runs after every completed build
    });
  }
}
```

This is the entire plugin shape. Everything else is what you do inside the callback.

### Loaders vs. Plugins — The Precise Distinction

Now you can state this cleanly:

- **Loaders** operate at the **module** level. They are transformations applied to the source code of a single file as webpack processes it into a module. They run during the "build module" phase.
- **Plugins** operate at the **compilation** level. They tap into lifecycle hooks to inspect or modify the build graph, chunk graph, or output assets. They can do things no loader can: generate new files from scratch, merge chunks, inject HTML, set global constants, analyze the whole asset manifest.

If your need is "transform this file's contents," use a loader. If your need is "do something that requires knowledge of the entire build," use a plugin.

---

## The Workflow (Copy This)

We'll start from a project that has a manually maintained `index.html`, CSS bundled into JS (style-loader), and environment flags hardcoded in source. We'll replace all three problems with plugins, then write a tiny custom plugin to prove you can.

**Prerequisites:** You've completed L03 (loaders) and have a working webpack config with CSS handled by `css-loader` + `style-loader`. Node.js and npm are installed.

### Step 1 — Install the Plugins

```bash
npm install --save-dev html-webpack-plugin mini-css-extract-plugin
```

`DefinePlugin` ships with webpack itself — no separate install needed.

### Step 2 — Baseline Project Structure

Assume this starting layout:

```
project/
  src/
    index.js
    styles.css
  public/
    index.html        ← hand-maintained, referencing a hardcoded bundle name
  webpack.config.js
  package.json
```

The hand-maintained `public/index.html` probably looks something like this:

```html
<!DOCTYPE html>
<html>
  <head>
    <title>My App</title>
    <link rel="stylesheet" href="main.css">
  </head>
  <body>
    <div id="root"></div>
    <script src="main.bundle.js"></script>
  </body>
</html>
```

The problem: if you turn on content hashing (L08 topic), the bundle filename becomes `main.a3f9c2.bundle.js` — and your hand-maintained HTML is immediately wrong. You have to update it manually every build. `HtmlWebpackPlugin` fixes this by generating the HTML automatically after the build, injecting whatever asset filenames were actually produced.

### Step 3 — Wire Up HtmlWebpackPlugin

```js
// webpack.config.js
const HtmlWebpackPlugin = require('html-webpack-plugin');

module.exports = {
  entry: './src/index.js',
  output: {
    filename: '[name].[contenthash].js',
    path: __dirname + '/dist',
    clean: true,
  },
  mode: 'development',
  plugins: [
    new HtmlWebpackPlugin({
      template: './public/index.html',  // use your existing HTML as a template
      title: 'My App',
    }),
  ],
};
```

Now delete (or stop shipping) the `<script>` tag from `public/index.html`. `HtmlWebpackPlugin` will inject the correct `<script>` tags for whatever chunks were emitted. You keep `public/index.html` as a template for the non-dynamic parts (meta tags, fonts, the `<div id="root">`), and the plugin handles the rest.

After running `webpack`, look in `dist/index.html`. You'll see it was generated with the correct hashed bundle filenames automatically.

### Step 4 — Replace style-loader with MiniCssExtractPlugin

`style-loader` injects CSS into the DOM at runtime via `<style>` tags. This is fine for development but undesirable for production — a real `.css` file can be cached independently by the browser, loaded in parallel with JS, and applied before JavaScript runs (avoiding a flash of unstyled content).

`MiniCssExtractPlugin` replaces `style-loader` in the loader chain:

```js
const HtmlWebpackPlugin = require('html-webpack-plugin');
const MiniCssExtractPlugin = require('mini-css-extract-plugin');

module.exports = {
  entry: './src/index.js',
  output: {
    filename: '[name].[contenthash].js',
    path: __dirname + '/dist',
    clean: true,
  },
  mode: 'production',
  module: {
    rules: [
      {
        test: /\.css$/,
        use: [
          MiniCssExtractPlugin.loader,  // replaces style-loader
          'css-loader',
        ],
      },
    ],
  },
  plugins: [
    new HtmlWebpackPlugin({
      template: './public/index.html',
    }),
    new MiniCssExtractPlugin({
      filename: '[name].[contenthash].css',
    }),
  ],
};
```

Two things to notice:
1. `MiniCssExtractPlugin` appears in **two** places: once as a loader (`MiniCssExtractPlugin.loader`) and once as a plugin (`new MiniCssExtractPlugin(...)`). The loader does the per-file extraction; the plugin does the whole-build assembly of extracted CSS into a real output file. This is the clearest example of a plugin that wraps a loader.
2. `HtmlWebpackPlugin` will also inject a `<link rel="stylesheet">` tag pointing at the generated CSS file — automatically, correctly hashed.

### Step 5 — Inject Environment Constants with DefinePlugin

Say your source code has this:

```js
// src/index.js
if (process.env.NODE_ENV === 'production') {
  console.log('Running in production');
}
```

At runtime in the browser, `process.env.NODE_ENV` doesn't exist — there's no Node.js `process` object. Without webpack doing something about it, this throws a ReferenceError. The conventional approach is to let webpack do a **compile-time string replacement**: every occurrence of `process.env.NODE_ENV` in the source gets replaced with the literal string `"production"` (or whatever you configure) before minification. Minifiers can then eliminate dead branches like `if ("production" === "production")` entirely.

`DefinePlugin` does this replacement:

```js
const webpack = require('webpack');

module.exports = {
  // ...
  plugins: [
    new HtmlWebpackPlugin({ template: './public/index.html' }),
    new MiniCssExtractPlugin({ filename: '[name].[contenthash].css' }),
    new webpack.DefinePlugin({
      'process.env.NODE_ENV': JSON.stringify('production'),
      'process.env.API_URL': JSON.stringify('https://api.example.com'),
      __DEV__: JSON.stringify(false),
    }),
  ],
};
```

Important: the values must be valid JS expressions, not plain strings. `JSON.stringify('production')` produces `'"production"'` — the string with its quotes included — so the replacement becomes `"production"` in the source. If you wrote `'production'` without `JSON.stringify`, the replacement would be the bare identifier `production`, which is a ReferenceError.

When `mode: 'production'` is set in your config, webpack internally runs `DefinePlugin` with `process.env.NODE_ENV: '"production"'` automatically. You still want explicit `DefinePlugin` calls for your own custom constants like `API_URL` or feature flags.

### Step 6 — Write a Custom Plugin

This is where understanding crystallizes into ownership. Here's a ten-line plugin that taps the `afterEmit` hook and logs every file that was written to disk:

```js
// plugins/AssetLogPlugin.js
class AssetLogPlugin {
  apply(compiler) {
    compiler.hooks.afterEmit.tap('AssetLogPlugin', (compilation) => {
      const assets = Object.keys(compilation.assets);
      console.log('\n--- Emitted Assets ---');
      assets.forEach((name) => {
        const size = compilation.assets[name].size();
        console.log(`  ${name}  (${(size / 1024).toFixed(1)} kB)`);
      });
      console.log('----------------------\n');
    });
  }
}

module.exports = AssetLogPlugin;
```

Wire it in:

```js
const AssetLogPlugin = require('./plugins/AssetLogPlugin');

module.exports = {
  // ...
  plugins: [
    new HtmlWebpackPlugin({ template: './public/index.html' }),
    new MiniCssExtractPlugin({ filename: '[name].[contenthash].css' }),
    new webpack.DefinePlugin({ 'process.env.NODE_ENV': JSON.stringify('production') }),
    new AssetLogPlugin(),
  ],
};
```

Run `webpack`. After the build, you'll see something like:

```
--- Emitted Assets ---
  main.a3f9c2.js  (42.3 kB)
  main.b7d1e8.css  (3.1 kB)
  index.html  (0.6 kB)
----------------------
```

This is real. You tapped a real lifecycle hook. The `compilation.assets` object is the actual manifest of what webpack emitted. You now understand the mechanism, not just the incantation.

---

## Produce the Artifact

Here is the complete `webpack.config.js` for this lesson, annotated:

```js
// webpack.config.js
const path = require('path');
const webpack = require('webpack');
const HtmlWebpackPlugin = require('html-webpack-plugin');
const MiniCssExtractPlugin = require('mini-css-extract-plugin');
const AssetLogPlugin = require('./plugins/AssetLogPlugin');

const isProd = process.env.NODE_ENV === 'production';

module.exports = {
  entry: './src/index.js',

  output: {
    filename: isProd ? '[name].[contenthash].js' : '[name].js',
    path: path.resolve(__dirname, 'dist'),
    clean: true,
  },

  mode: isProd ? 'production' : 'development',

  module: {
    rules: [
      {
        test: /\.css$/,
        use: [
          // In production: extract to a real .css file.
          // In development: inject via <style> tags for speed.
          isProd ? MiniCssExtractPlugin.loader : 'style-loader',
          'css-loader',
        ],
      },
    ],
  },

  plugins: [
    // Generate index.html with injected script/link tags.
    new HtmlWebpackPlugin({
      template: './public/index.html',
      title: 'My App',
    }),

    // Extract CSS into a real file (production only).
    ...(isProd
      ? [new MiniCssExtractPlugin({ filename: '[name].[contenthash].css' })]
      : []),

    // Bake environment constants into the bundle at compile time.
    new webpack.DefinePlugin({
      'process.env.NODE_ENV': JSON.stringify(process.env.NODE_ENV || 'development'),
      'process.env.API_URL': JSON.stringify(
        isProd ? 'https://api.example.com' : 'http://localhost:3001'
      ),
    }),

    // Our custom plugin — log every emitted asset.
    new AssetLogPlugin(),
  ],
};
```

And the custom plugin in full:

```js
// plugins/AssetLogPlugin.js
class AssetLogPlugin {
  apply(compiler) {
    compiler.hooks.afterEmit.tap('AssetLogPlugin', (compilation) => {
      const assets = Object.keys(compilation.assets);
      console.log('\n--- Emitted Assets ---');
      assets.forEach((name) => {
        const size = compilation.assets[name].size();
        console.log(`  ${name}  (${(size / 1024).toFixed(1)} kB)`);
      });
      console.log('----------------------\n');
    });
  }
}

module.exports = AssetLogPlugin;
```

Your `public/index.html` template should now look like this — no hardcoded script or link tags:

```html
<!DOCTYPE html>
<html lang="en">
  <head>
    <meta charset="UTF-8" />
    <meta name="viewport" content="width=device-width, initial-scale=1.0" />
    <title><%= htmlWebpackPlugin.options.title %></title>
  </head>
  <body>
    <div id="root"></div>
    <!-- HtmlWebpackPlugin injects <script> and <link> tags here -->
  </body>
</html>
```

The `<%= htmlWebpackPlugin.options.title %>` syntax is EJS templating, which `HtmlWebpackPlugin` supports in the template file. It reads the `title` option you passed to the plugin and injects it.

---

## Pitfalls

### Pitfall 1: Using style-loader and MiniCssExtractPlugin.loader together

**Symptom:** Build error — "style-loader and mini-css-extract-plugin cannot be used together."

**Cause:** Both claim to handle the final step of CSS loading, and they conflict. `MiniCssExtractPlugin.loader` writes CSS to a file; `style-loader` injects it into the DOM at runtime. They solve the same problem differently.

**Fix:** Use one or the other. The canonical pattern (shown above) is `style-loader` in development, `MiniCssExtractPlugin.loader` in production:

```js
use: [
  isProd ? MiniCssExtractPlugin.loader : 'style-loader',
  'css-loader',
],
```

### Pitfall 2: DefinePlugin values without JSON.stringify

**Symptom:** `ReferenceError: production is not defined` at runtime, or your condition is never true.

**Cause:** DefinePlugin does a literal text substitution. If you write `'process.env.NODE_ENV': 'production'`, the substitution places the bare token `production` in your code — which the JavaScript parser reads as an identifier, not a string.

**Fix:** Always wrap string values in `JSON.stringify`:

```js
// Wrong:
'process.env.NODE_ENV': 'production'

// Correct:
'process.env.NODE_ENV': JSON.stringify('production')
// This substitutes the literal text: "production"  (with the quotes)
```

For booleans and numbers, no wrapping is needed: `__FEATURE_FLAG__: true` works directly.

### Pitfall 3: Forgetting MiniCssExtractPlugin in the plugins array

**Symptom:** Build succeeds, but no `.css` file appears in `dist/`. Your CSS seems to vanish.

**Cause:** `MiniCssExtractPlugin.loader` (the loader) does the per-module extraction, but something must collect those extracted CSS chunks and write them to disk. That is the job of `new MiniCssExtractPlugin(...)` in the plugins array. Without the plugin, the extracted CSS has nowhere to go.

**Fix:** Always register both:

```js
module: {
  rules: [{ test: /\.css$/, use: [MiniCssExtractPlugin.loader, 'css-loader'] }]
},
plugins: [
  new MiniCssExtractPlugin({ filename: '[name].css' })
]
```

### Pitfall 4: HtmlWebpackPlugin template not found

**Symptom:** `Error: Child compilation failed: Module not found: Error: Can't resolve './public/index.html'`.

**Cause:** The `template` path is resolved relative to the webpack config file. If you move your config or your template, the relative path breaks.

**Fix:** Use `path.resolve` to build an absolute path:

```js
new HtmlWebpackPlugin({
  template: path.resolve(__dirname, 'public', 'index.html'),
})
```

### Pitfall 5: Tapping hooks that fire at the wrong time

**Symptom:** Your custom plugin's callback runs but `compilation.assets` is empty, or the assets it lists are not the final ones.

**Cause:** You tapped a hook that fires before assets are finalized. For example, `compilation.hooks.processAssets` runs while assets are still being generated; if you tap it to read final output, you may read a partial state.

**Fix:** Choose the right hook for your intent:
- Want to **add or modify assets**: use `compilation.hooks.processAssets` with the correct stage constant (see webpack docs for `Compilation.PROCESS_ASSETS_STAGE_*`).
- Want to **read the final asset list after writing to disk**: use `compiler.hooks.afterEmit`.
- Want to **read stats after everything**: use `compiler.hooks.done`.

### Pitfall 6: The apply method is async but you used tap instead of tapAsync

**Symptom:** Your plugin does asynchronous work (a file read, a network call) but the build completes before it finishes, so your side effects never happen or you see "callback was already called" errors.

**Cause:** `.tap()` is synchronous. If you do async work inside a `.tap()` callback and don't block the hook, webpack moves on without waiting.

**Fix:** Use `.tapAsync()` (with a `callback` argument) or `.tapPromise()` (returning a promise) on async hooks:

```js
// Correct for async work:
compiler.hooks.afterEmit.tapPromise('MyPlugin', async (compilation) => {
  await someAsyncOperation();
});
```

Not all hooks support async tapping — sync hooks are always sync. The webpack docs list which type each hook is.

---

## Terms Used

**Tapable**
The hook library webpack uses internally to implement its event system. Provides hook types like `SyncHook`, `AsyncSeriesHook`, and `AsyncParallelHook`. Plugins use `.tap()`, `.tapAsync()`, or `.tapPromise()` to subscribe to these hooks.

**Compiler**
The long-lived webpack object representing the entire configured build environment. Created once per webpack process. Exposes hooks for the outer build lifecycle (`run`, `emit`, `done`, etc.).

**Compilation**
Created fresh for every build (or rebuild in watch mode). Represents the current run's module graph, chunk graph, and output assets. Exposes hooks for the inner build lifecycle (`buildModule`, `seal`, `processAssets`, etc.).

**Plugin**
A class or object with an `apply(compiler)` method. Registered in the `plugins` array of `webpack.config.js`. Its `apply` method is called once at startup; it taps hooks to run code at specific points in the build.

**apply method**
The single required method on every webpack plugin. Receives the compiler instance. This is where all `.tap()` calls are made.

**HtmlWebpackPlugin**
A community plugin that generates an `index.html` (or any HTML file) in the output directory after a build, automatically injecting `<script>` and `<link>` tags for all emitted bundles. Eliminates manually maintained HTML that goes stale when bundle filenames change.

**MiniCssExtractPlugin**
Extracts CSS that was imported through JS (via `css-loader`) into real standalone `.css` files rather than injecting it into the DOM via `<style>` tags. Requires both a loader (`MiniCssExtractPlugin.loader`, replacing `style-loader`) and a plugin entry. Preferred for production builds.

**DefinePlugin**
A built-in webpack plugin that performs compile-time string substitution — replacing specified identifiers (like `process.env.NODE_ENV`) with literal values before the bundle is emitted. Enables dead-code elimination by minifiers and provides a safe way to inject environment-specific constants into browser bundles.

**Hook**
A named slot in the build lifecycle that plugins can subscribe to. When webpack reaches that point in the build, it calls all subscribers of that hook in order. Hooks are exposed as properties on the compiler and compilation objects (e.g., `compiler.hooks.done`, `compilation.hooks.processAssets`).

**tap / tapAsync / tapPromise**
The three methods used to subscribe a callback to a hook. `tap` is for synchronous work; `tapAsync` is for callback-based async work; `tapPromise` is for promise-based async work.

**processAssets hook**
The recommended modern hook on the compilation for generating or modifying output assets. Comes with stage constants (`PROCESS_ASSETS_STAGE_ADDITIONAL`, `PROCESS_ASSETS_STAGE_OPTIMIZE`, etc.) that let you declare when in the asset-processing sequence your plugin runs.

**EJS templating**
The templating syntax (`<%= ... %>`) that `HtmlWebpackPlugin` supports inside its HTML template files. Lets you inject plugin options (like the page title) or access the plugin's data directly in the template.

---

## Going Deeper

You now own the plugin layer. The next natural questions are:

**Go further with plugins:**
- Read the official webpack plugin API documentation — it lists every hook on the compiler and compilation with their types and when they fire. It is the authoritative reference for anything you want to do that a community plugin doesn't already cover.
- Explore `compilation.hooks.processAssets` in depth. It's the modern, stage-aware replacement for the older `emit` hook for asset generation, and most new plugins use it. The stage constants (`Compilation.PROCESS_ASSETS_STAGE_*`) give you fine-grained ordering control.
- Study a real plugin's source code. `HtmlWebpackPlugin` is open source and relatively readable — tracing how it hooks into `afterEmit` and reads `compilation.getAssets()` will deepen your mental model faster than any tutorial.

**Adjacent topics:**
- **Webpack's own internals are plugins:** `JavascriptModulesPlugin`, `EntryPlugin`, `SplitChunksPlugin` — open the webpack source and you'll find that the entire system is built this way. This is why webpack is so extensible.
- **Loader options:** Some loaders accept plugin-like configuration. `css-loader` with `modules: true` enables CSS Modules — a feature that blurs the loader/plugin line but stays firmly in loader territory.

**Next rung — L06: Code Splitting, Chunks, and Dynamic Imports**

Now that you understand how the build lifecycle works and what emits assets, you're ready to control *which* assets get emitted and when. L06 moves from one-bundle thinking to deliberate chunk architecture — the three splitting strategies, `import()` dynamic imports, and how to make your initial page load lean while deferring expensive code until it's needed.
