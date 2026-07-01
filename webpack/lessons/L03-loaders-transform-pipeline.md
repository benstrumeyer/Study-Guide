# Loaders: the Per-File Transform Pipeline
> **One file in, transformed source out**: loaders are webpack's plugin points for every file type that isn't plain JavaScript or JSON.

**Tier:** Novice  ·  **Lesson handle:** Build a config that imports a CSS file and an image directly from JS — wire `css-loader` + `style-loader` as a chain, use built-in asset modules for the image, and prove you understand chain order by predicting then verifying what breaks if you reverse the two CSS loaders.

---

## Intuition

Picture webpack as a customs agent at an international airport. Bags written in JavaScript and JSON have the right passport — they walk straight through. Everything else — TypeScript, CSS, SCSS, PNG, SVG, WOFF — is a foreign national that needs a visa stamp before it can enter the country.

A **loader** is that visa stamp: a small Node.js function that receives the raw source of a file and returns something webpack *can* understand (JavaScript, or another intermediate form that the next loader in line will process further). You register loaders via `module.rules` in your config, each rule saying "for files matching this pattern, run this sequence of transforms."

Now extend the analogy: sometimes a single stamp isn't enough. A document might need to be *translated* first, then *notarized*, then *stamped*. That's exactly what a **loader chain** is. The file passes through each loader in sequence — but here's the twist that trips everyone up: **the chain runs right-to-left, or equivalently bottom-to-top when written as an array**. The last loader in your `use` array is the first one to touch the file.

Why? Because webpack borrowed the composition model from functional programming: `f(g(h(x)))`. The innermost function runs first. When you write `use: ['style-loader', 'css-loader']`, that means `style-loader(css-loader(rawCSSSource))`. `css-loader` runs first, `style-loader` second.

This isn't arbitrary. It reflects the *data flow*: `css-loader` parses raw CSS text and produces a JavaScript module that exports the CSS as a string (and handles `@import` and `url()` references). `style-loader` then takes *that JS module* and emits code that injects the CSS into the DOM at runtime via a `<style>` tag. The two have to happen in that order because each one's output is the next one's input. Reversing them gives `style-loader` raw CSS text — something it has no idea what to do with — and the build explodes with a cryptic error.

Once you internalize "last in the array = first to run," loader chains stop being mysterious.

---

## What's Actually Happening

### Webpack's two-phase understanding

When webpack encounters an `import` statement, it does two things:

1. **Resolve** the import to an absolute file path (that's L04's topic — the module resolution algorithm).
2. **Transform** the file at that path into something it can add to the module graph.

Phase 2 is where loaders enter. Webpack looks at the resolved file path and walks `module.rules` top-to-bottom, collecting every rule whose `test` regex matches. It then assembles those matching loaders into a pipeline and pipes the file's source through them.

### The anatomy of a rule

```js
{
  test: /\.css$/,          // which files this rule applies to
  use: [                   // the loader pipeline (right-to-left)
    'style-loader',
    'css-loader',
  ],
}
```

Each entry in `use` can be:
- A string shorthand: `'css-loader'` (no options)
- An object with options: `{ loader: 'css-loader', options: { modules: true } }`

The `test` field is almost always a regex matched against the *absolute file path*. This is important: it's not matched against the import string you wrote in your source. It's matched against the resolved, absolute path. So `/\.css$/` matches any file whose path ends in `.css`, regardless of how you imported it.

### What a loader actually is

A loader is a Node.js module that exports a function with this signature:

```js
// A minimal loader (conceptual — you rarely write these yourself)
module.exports = function myLoader(source) {
  // source: the raw string content of the matched file
  // this: a webpack-provided context object with utilities
  const transformed = doSomethingWith(source);
  return transformed; // must return a string or Buffer
};
```

That's it. No magic. It receives source text, returns transformed text. The returned text flows into the next loader's `source` parameter, or — once all loaders are done — into webpack's JS parser.

### What the final loader must return

Webpack's parser speaks JavaScript. That means the *last* loader to run (which is the *first* in your `use` array, remember) must return valid JavaScript. Every loader before it can return whatever intermediate format the next loader expects, but the pipeline as a whole must produce JS.

This is why `css-loader` alone isn't enough. `css-loader` converts CSS into a JS module, yes — but a JS module that just holds the CSS as a string and exports it. Without `style-loader`, importing a CSS file would give you a JS object containing your CSS text, doing nothing visible in the browser. `style-loader` wraps that JS module in additional code that calls `document.createElement('style')` and appends your CSS to the `<head>` at runtime.

### enforce: 'pre' and enforce: 'post'

By default, all your rules run in what webpack calls "normal" phase. But you can push a rule to run before all normal loaders (`enforce: 'pre'`) or after all of them (`enforce: 'post'`). The most common use is source map validation:

```js
{
  enforce: 'pre',
  test: /\.(js|ts)$/,
  use: 'source-map-loader',
}
```

`source-map-loader` extracts inline source maps from third-party packages *before* your other loaders touch the JS. If it ran in normal phase, another loader might mangle the source before the maps are extracted.

### Asset modules: the built-in file handler

Historically, you needed `file-loader` (copy file to output, return URL) or `url-loader` (inline small files as data URIs, fall back to file-loader for large ones) to handle images, fonts, and other binary assets. Webpack 5 replaced both with **asset modules** — a built-in mechanism that needs no npm install.

You declare them via `type` instead of `use`:

| type | behavior |
|---|---|
| `asset/resource` | Copies the file to the output directory and emits its URL (equivalent to old `file-loader`) |
| `asset/inline` | Inlines the file as a base64 data URI (equivalent to old `url-loader` with no limit) |
| `asset/source` | Returns the raw source string (equivalent to old `raw-loader`) |
| `asset` | Automatically picks `resource` or `inline` based on a size threshold (equivalent to old `url-loader` with a `limit`) |

```js
{
  test: /\.(png|jpg|gif|svg)$/,
  type: 'asset/resource',
}
```

No loader package to install. No `use` array. Just `type`. This is the modern idiomatic way to handle static assets.

### Loaders vs. plugins: the precise boundary

This gets its own lesson (L05), but here is the sharp line:

- A **loader** operates on a *single file's source text* and is invoked during the module-build phase. It knows nothing about other modules, the chunk graph, or the final output.
- A **plugin** listens on *lifecycle hooks* across the whole build — it can examine the complete module graph, modify chunks, inject files, rewrite the output manifest.

If you find yourself wanting a loader that "knows about other files" or "affects the output filename," you've hit the loader/plugin boundary. That work belongs in a plugin.

---

## The Workflow (copy this)

**Goal:** A webpack project that can `import './styles.css'` and `import logo from './logo.png'` directly from JS, and emits a working HTML page. You will deliberately break it by reversing the CSS loaders, observe the error, and fix it.

### Step 1 — Scaffold the project

```
mkdir webpack-loaders-demo
cd webpack-loaders-demo
npm init -y
npm install --save-dev webpack webpack-cli
npm install --save-dev css-loader style-loader
npm install --save-dev html-webpack-plugin
```

No `file-loader` or `url-loader` — we're using the built-in asset modules.

### Step 2 — Create the source files

```
src/
  index.js
  styles.css
  logo.png   ← any small PNG you have handy
```

`src/styles.css`:
```css
body {
  background-color: #1a1a2e;
  color: #e0e0e0;
  font-family: sans-serif;
  display: flex;
  flex-direction: column;
  align-items: center;
  padding: 2rem;
}

img {
  width: 120px;
  margin-top: 1rem;
}
```

`src/index.js`:
```js
import './styles.css';
import logo from './logo.png';

const img = document.createElement('img');
img.src = logo;   // logo is the emitted URL (e.g. "assets/logo.abc123.png")
document.body.appendChild(img);

const h1 = document.createElement('h1');
h1.textContent = 'Loaders are working!';
document.body.appendChild(h1);
```

### Step 3 — Write the config

`webpack.config.js`:
```js
const path = require('path');
const HtmlWebpackPlugin = require('html-webpack-plugin');

module.exports = {
  mode: 'development',
  entry: './src/index.js',
  output: {
    path: path.resolve(__dirname, 'dist'),
    filename: 'bundle.js',
    // Ensure asset URLs are relative, not absolute
    assetModuleFilename: 'assets/[name][ext]',
    clean: true,
  },
  module: {
    rules: [
      // Rule 1: CSS files
      {
        test: /\.css$/,
        use: [
          'style-loader',   // [0] runs SECOND — injects CSS into DOM
          'css-loader',     // [1] runs FIRST  — parses CSS, resolves @imports/url()
        ],
      },
      // Rule 2: Image assets
      {
        test: /\.(png|jpg|jpeg|gif|svg)$/i,
        type: 'asset/resource',
      },
    ],
  },
  plugins: [
    new HtmlWebpackPlugin({ title: 'Loaders Demo' }),
  ],
};
```

### Step 4 — Run the build

```
npx webpack
```

You should see output like:
```
asset bundle.js 12.3 KiB
asset assets/logo.png 4.5 KiB
asset index.html 217 bytes
```

Open `dist/index.html` in a browser. The dark background, the heading, and your logo should all appear. If they do, your loader chain is working.

### Step 5 — Break it on purpose

In `webpack.config.js`, **swap the CSS loaders**:

```js
use: [
  'css-loader',     // now [0] — webpack will try to run this LAST
  'style-loader',   // now [1] — webpack will try to run this FIRST
],
```

Run `npx webpack` again. You'll get something like:

```
ERROR in ./src/styles.css
Module build failed (from ./node_modules/style-loader/dist/cjs.js):
Error: 'style-loader' cannot be used as a final loader.
...
```

Or a similar error complaining that `style-loader` received something it doesn't understand. This is the exact failure mode the right-to-left rule predicts: `style-loader` runs first, sees raw CSS text, and panics because it expects a JS module as input.

**Restore the correct order** before continuing.

### Step 6 — Inspect what css-loader actually produces

Add a temporary rule with a custom inline loader to log what `css-loader` returns (optional but illuminating):

Actually, the easier way: set `mode: 'none'` temporarily and look at the generated bundle. Search for your CSS class names inside `dist/bundle.js`. You'll see the CSS stored as a JavaScript string. That string is what `style-loader` receives — a JS module exporting it — and wraps in DOM injection code.

After inspecting, restore `mode: 'development'`.

---

## Produce the Artifact

Here is the complete, annotated `webpack.config.js` to internalize. Read every comment before moving on.

```js
const path = require('path');
const HtmlWebpackPlugin = require('html-webpack-plugin');

module.exports = {
  mode: 'development',
  entry: './src/index.js',

  output: {
    path: path.resolve(__dirname, 'dist'),
    filename: 'bundle.js',
    // All asset modules go into dist/assets/ by default.
    // [name] = original filename without extension
    // [ext]  = original extension including the dot
    // [hash] = content hash (use this in production for cache busting)
    assetModuleFilename: 'assets/[name][ext]',
    clean: true,
  },

  module: {
    rules: [
      // ─── CSS ──────────────────────────────────────────────────────────────
      // Execution order: css-loader runs first (right), style-loader runs
      // second (left). If you reverse these, style-loader receives raw CSS
      // text and will throw. The error message mentions "final loader" or
      // "expected module" — now you know why.
      {
        test: /\.css$/,
        use: [
          'style-loader',   // 2nd: injects CSS into a <style> tag at runtime
          'css-loader',     // 1st: resolves @import + url(), returns JS module
        ],
      },

      // ─── Images ───────────────────────────────────────────────────────────
      // type: 'asset/resource' = copy to output dir, return its URL.
      // No npm package required — this is built into webpack 5.
      // The imported value in JS (e.g., `import logo from './logo.png'`)
      // will be the emitted URL string, e.g. "assets/logo.png".
      {
        test: /\.(png|jpg|jpeg|gif|svg)$/i,
        type: 'asset/resource',
      },

      // ─── Fonts (bonus — common pattern) ──────────────────────────────────
      // Same idea: asset/resource handles binary files without extra packages.
      {
        test: /\.(woff|woff2|eot|ttf|otf)$/i,
        type: 'asset/resource',
      },
    ],
  },

  plugins: [
    // Generates dist/index.html, injects a <script> tag for bundle.js.
    // Without this you'd write index.html by hand and hardcode the bundle name.
    new HtmlWebpackPlugin({ title: 'Loaders Demo' }),
  ],
};
```

The **artifact you should be able to produce from memory** after this lesson:

1. A `module.rules` array with at least one CSS rule using a two-loader chain in the correct order.
2. An asset module rule for images using `type: 'asset/resource'` with no `use` array.
3. The ability to explain, out loud, why reversing the CSS loaders causes a build failure.

---

## Pitfalls

### Pitfall 1: Reversing the loader order

**Symptom:** Build error mentioning `style-loader` cannot be used as a final loader, or something about receiving invalid content.

**Why it happens:** You wrote `use: ['css-loader', 'style-loader']` instead of the correct order.

**Fix:** Remember right-to-left. The loader closest to the *end of the array* runs *first*. `css-loader` must be last in the array so it runs first on the raw CSS. Mnemonic: "the loader that touches raw source goes at the bottom/right."

---

### Pitfall 2: Forgetting to install the loaders

**Symptom:** `Module not found: Error: Can't resolve 'css-loader'` or similar.

**Why it happens:** Loader names in `use` are just npm package names. Webpack resolves them from `node_modules`. If they aren't installed, the build fails immediately.

**Fix:**
```
npm install --save-dev css-loader style-loader
```
Asset modules (`type: 'asset/resource'`) are the exception — they're built-in and need no install.

---

### Pitfall 3: Using `file-loader` or `url-loader` in a webpack 5 project

**Symptom:** Deprecation warnings, or — worse — duplicate assets in the output because both the loader and the built-in asset module process the same file.

**Why it happens:** Many tutorials were written for webpack 4. `file-loader` and `url-loader` still exist as npm packages and still work, but webpack 5 ships asset modules that supersede them.

**Fix:** Remove `file-loader`/`url-loader` from `use` and switch to `type: 'asset/resource'`, `type: 'asset/inline'`, or `type: 'asset'` as appropriate. Check that you haven't accidentally left both a `use` array and a `type` on the same rule — that combination is invalid.

---

### Pitfall 4: `test` regex matching too broadly or too narrowly

**Symptom (too narrow):** Your CSS files don't get processed. You see raw CSS syntax errors in the bundle.

**Symptom (too broad):** Unintended files get transformed by a loader meant for something else.

**Example of a subtle bug:**
```js
test: /\.css/,      // matches "button.css.map", "styles.css.bak", etc.
test: /\.css$/,     // correct — anchored at end of path string
```

**Fix:** Always anchor the end with `$`. Test your regex against an absolute path like `/Users/ben/project/src/styles.css` — not just the short import string.

---

### Pitfall 5: Expecting style-loader to work in a Node.js / SSR context

**Symptom:** Error like `document is not defined` when running tests or SSR code that imports CSS.

**Why it happens:** `style-loader` injects CSS by calling `document.createElement('style')`. In Node.js, `document` doesn't exist.

**Fix:** For server-side rendering or test environments, replace `style-loader` with `css-loader` paired with a CSS extraction plugin (like `MiniCssExtractPlugin`), which writes CSS to a separate file rather than injecting it via JS. Or configure your test environment (e.g., Jest) to mock or ignore CSS imports entirely.

---

### Pitfall 6: Loader options passed incorrectly

**Symptom:** Options silently ignored, or build error about unexpected keys.

**Wrong:**
```js
use: ['css-loader?modules=true'],  // query string syntax — avoid this
```

**Right:**
```js
use: [
  {
    loader: 'css-loader',
    options: { modules: true },
  },
],
```

The object form is the canonical, readable, validated way. The query string syntax is a legacy shorthand that can mask typos in option names.

---

### Pitfall 7: Rule ordering when multiple rules match the same file

By default, webpack applies **all** matching rules to a file, not just the first match. If you have two rules that both match `.js` files (say, one for `babel-loader` and one for a linting loader), both will run. Their combined loader arrays are merged and executed in the standard right-to-left order.

If you want *exactly one* rule to match, use `oneOf`:

```js
module: {
  rules: [
    {
      oneOf: [
        { test: /\.module\.css$/, use: ['style-loader', { loader: 'css-loader', options: { modules: true } }] },
        { test: /\.css$/, use: ['style-loader', 'css-loader'] },
      ],
    },
  ],
},
```

`oneOf` stops at the first match, like a switch statement.

---

## Terms Used

**loader**
A Node.js function that receives a file's source text (or binary buffer) and returns transformed source text. Loaders are webpack's extension point for non-JS file types. Each loader handles one file at a time and knows nothing about the rest of the module graph.

**module.rules**
The array in `webpack.config.js` where you declare which loaders apply to which files. Webpack walks this array for every file it encounters during module building.

**test**
A field on a rule (usually a regex) matched against the absolute path of each file. Files whose paths match get processed by that rule's loaders.

**use**
The field on a rule that specifies one or more loaders. Can be a string, an object, or an array. When an array, loaders execute right-to-left.

**loader chain**
A sequence of loaders applied to a single file in series. The output of each loader is the input to the next. The final loader in the chain must return valid JavaScript.

**right-to-left execution order**
The defining characteristic of loader chains: the loader at the highest array index runs first. Equivalently, the loader listed last (or bottommost) in your `use` array runs first.

**css-loader**
An npm package that parses CSS files, resolves `@import` and `url()` references, and returns a JavaScript module exporting the CSS as a string. It does not inject styles into the DOM.

**style-loader**
An npm package that takes the JS module produced by `css-loader` and wraps it in code that creates a `<style>` DOM element and appends your CSS to the document `<head>` at runtime.

**asset modules**
A built-in webpack 5 feature (no npm install required) that handles static files like images, fonts, and other binaries. Declared via `type: 'asset/resource'`, `type: 'asset/inline'`, `type: 'asset/source'`, or `type: 'asset'`. Supersedes the old `file-loader` and `url-loader` packages.

**asset/resource**
The asset module type that copies a file to the output directory and returns its emitted URL as the import value. Equivalent to the old `file-loader`.

**asset/inline**
The asset module type that inlines a file as a base64 data URI and returns it as the import value. Equivalent to the old `url-loader` with no size limit.

**enforce: 'pre' / enforce: 'post'**
Optional fields on a rule that push its loaders to run before or after all "normal" loaders in other rules. Useful for tools like linters or source-map extractors that need to see unmodified source.

**oneOf**
A field on a rule that groups sub-rules and stops at the first match, preventing multiple rules from processing the same file.

**HtmlWebpackPlugin**
A webpack plugin that generates an `index.html` file in the output directory and automatically injects `<script>` and `<link>` tags for the emitted bundles. Not a loader — it operates on the whole build output, which is why it lives in `plugins`, not `module.rules`.

---

## Going Deeper

### babel-loader: the most important loader you didn't use here

This lesson deliberately left out `babel-loader` to keep the focus on the chain mechanism. In real projects, almost every JS file passes through Babel for transpilation (JSX, TypeScript via `@babel/preset-typescript`, or modern syntax for older browsers). The pattern is identical to what you just learned:

```js
{
  test: /\.(js|jsx|ts|tsx)$/,
  exclude: /node_modules/,
  use: {
    loader: 'babel-loader',
    options: {
      presets: ['@babel/preset-env', '@babel/preset-react'],
    },
  },
}
```

Note the `exclude: /node_modules/` — without it, webpack would try to transpile every dependency in `node_modules`, which is painfully slow and usually unnecessary. Always exclude `node_modules` from JS/TS transform rules.

### css-loader modules option

CSS Modules scope class names to the component that imports them, preventing the global-namespace collisions that plague large CSS codebases:

```js
{
  loader: 'css-loader',
  options: {
    modules: true,
    // Or for mixed usage:
    // modules: { auto: true }  — only files named *.module.css get scoped
  },
}
```

When `modules: true`, the import value is an object mapping original class names to generated unique names, rather than the CSS text itself.

### MiniCssExtractPlugin: extracting CSS to a file

`style-loader` is great for development (fast, enables HMR for CSS), but in production you usually want CSS in a separate `.css` file — it lets the browser parse styles in parallel with JS and enables more granular caching. `MiniCssExtractPlugin` replaces `style-loader`:

```js
const MiniCssExtractPlugin = require('mini-css-extract-plugin');

// In rules:
{
  test: /\.css$/,
  use: [
    MiniCssExtractPlugin.loader,  // replaces style-loader
    'css-loader',
  ],
}

// In plugins:
new MiniCssExtractPlugin({ filename: '[name].[contenthash].css' })
```

Notice that `MiniCssExtractPlugin.loader` is a loader (lives in `use`) while `new MiniCssExtractPlugin(...)` is a plugin (lives in `plugins`). The loader collects the CSS from each module; the plugin assembles and emits the final `.css` file. This split — loader for per-file work, plugin for assembly — is a perfect illustration of the loader/plugin boundary.

### SCSS/Sass

Adding Sass support is one more loader in the chain:

```
npm install --save-dev sass sass-loader
```

```js
{
  test: /\.(scss|sass)$/,
  use: [
    'style-loader',   // 3rd: inject into DOM
    'css-loader',     // 2nd: resolve imports, return JS module
    'sass-loader',    // 1st: compile Sass/SCSS to plain CSS
  ],
}
```

Three loaders, same right-to-left rule. `sass-loader` compiles SCSS to CSS, `css-loader` processes that CSS, `style-loader` injects the result.

### What's next: module resolution (L04)

You now know how webpack *transforms* files — but how does it *find* them? When you write `import './styles.css'`, how does webpack resolve that to an absolute path? What happens when the path is ambiguous? How do you set up path aliases so `import Button from '@components/Button'` works without `../../..` relative paths?

Those questions are the entire topic of L04: the module resolution algorithm. Mastering it is what lets you predict — rather than guess — which file any import statement resolves to, and configure the resolver to match your project's directory structure.

---

*Cross-references: [L02 — Entry, Output, Mode](./L02-entry-output-and-config-shape.md) · [L04 — Module Resolution Algorithm](./L04-module-resolution-algorithm.md) · [L05 — Plugins and the Build Lifecycle](./L05-plugins-and-build-lifecycle.md)*
