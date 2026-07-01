# Entry, Output, Mode, and the Shape of a Config

> **The config file is the build**: everything webpack does flows from three load-bearing keys — entry, output, and mode.

**Tier:** Beginner  ·  **Lesson handle:** Convert a CLI-flag-driven build into a checked-in `webpack.config.js` with two named entries emitting two bundles into a clean `dist/`, set mode explicitly, and demonstrate the difference in output between development and production mode for the same source.

---

## Intuition

Imagine you are a postal sorting facility manager. Every morning a truck arrives carrying packages (your source files). Your job is to:

1. Know **where packages enter** — the receiving dock (entry).
2. Know **where finished parcels leave** — the shipping dock (output).
3. Know **what level of care to apply** — overnight rush vs. economy ground (mode).

Without a written operations manual, every worker has to be verbally briefed each shift. That verbal briefing is the CLI flag approach: `webpack --entry ./src/index.js --output-path ./dist --mode production`. It works once, but it is fragile. Nobody can read it later, it cannot be committed to version control, and each flag has to be remembered and re-typed.

A `webpack.config.js` is the written operations manual. It lives in the repository alongside the code it describes. Open it and you can immediately answer: what goes in, what comes out, and under what conditions. Every member of the team — and every CI server — reads the same document and produces the same build.

That is the whole mental shift this lesson is after. The config file is not magic incantation. It is a plain JavaScript object that externalizes the decisions you would otherwise pass as flags.

---

## What's actually happening

### The config file is just a module export

When webpack runs, it looks for `webpack.config.js` (or a path you specify with `--config`) in the current working directory. It `require()`s that file. The file must export either a plain object or a function that returns one. Webpack then merges what you exported with its own defaults and proceeds.

```js
// webpack.config.js — the minimal possible config
const path = require('path');

module.exports = {
  entry: './src/index.js',
  output: {
    path: path.resolve(__dirname, 'dist'),
    filename: 'bundle.js',
  },
  mode: 'development',
};
```

That is it. Three keys. Everything else in a real config is additive.

### `entry` — the front door

Entry tells webpack where to start building the dependency graph. It accepts three forms:

**Single string** — one entry, one output chunk:
```js
entry: './src/index.js'
```

**Array of strings** — multiple files, merged into one chunk (useful for polyfills that must run first):
```js
entry: ['./src/polyfills.js', './src/index.js']
```

**Object (named entries)** — the most powerful form. Each key becomes an independent entry point that produces its own output chunk. This is how you build a multi-page application where each page has its own JavaScript bundle:
```js
entry: {
  app: './src/app.js',
  admin: './src/admin.js',
}
```

When you use the named-object form, the keys (`app`, `admin`) flow into the output filename template via the `[name]` placeholder. That is the link between entry names and output filenames.

### `output` — the shipping dock

Output tells webpack where to write the bundles it creates and what to call them.

**`output.path`** — the absolute filesystem path to the directory where bundles land. This must be an absolute path. Relative paths are not accepted. The idiomatic way to construct it:

```js
path: path.resolve(__dirname, 'dist')
```

`__dirname` is a Node.js built-in that gives you the absolute path to the directory containing `webpack.config.js`. `path.resolve` joins it with `'dist'`. The result is always absolute, always correct, no matter where in the filesystem you run webpack from.

**`output.filename`** — the name template for each output file. For a single entry, a literal string like `'bundle.js'` works. For multiple entries, you need a template with `[name]`:

```js
filename: '[name].bundle.js'
```

With named entries `app` and `admin`, this produces `app.bundle.js` and `admin.bundle.js`. Other available placeholders include `[contenthash]` (covered in L08), which changes the filename when the file's content changes.

**`output.publicPath`** — the URL prefix that the browser uses to fetch chunks at runtime. This is not about where files land on disk; it is about how the runtime constructs URLs when it needs to load additional chunks lazily. If you are deploying to `https://example.com/assets/`, set `publicPath: '/assets/'`. If it is wrong, lazy-loaded chunks 404. For local development you can often omit it or set `'auto'`.

**`output.clean`** — a boolean (or object). When `true`, webpack deletes the output directory before each build. This prevents stale files from lingering in `dist/` when you rename or remove an entry:

```js
output: {
  clean: true,
}
```

Before this option existed, the common pattern was to use the `CleanWebpackPlugin`. Now `clean: true` covers the typical case directly.

### `mode` — the operating speed

Mode is a single string — `'development'`, `'production'`, or `'none'` — that acts as a preset switch. Setting it changes a large collection of internal defaults in one declaration.

**`mode: 'development'`** optimizes for developer experience:
- Bundles are **not minified**. Output is readable JavaScript.
- `process.env.NODE_ENV` is set to `'development'` inside your bundle.
- Source maps are enabled by default (cheap, fast, inline maps).
- Webpack prints friendly error messages.
- Tree-shaking and other expensive optimizations are disabled (build speed matters more than bundle size during development).

**`mode: 'production'`** optimizes for end users:
- Bundles are **minified** (via TerserPlugin by default).
- `process.env.NODE_ENV` is set to `'production'`, which tells libraries like React to strip their development warnings and switch to faster code paths.
- Tree-shaking is enabled — unused exports are removed.
- Module concatenation ("scope hoisting") is enabled, reducing bundle size and improving runtime performance.
- Source maps default to `'source-map'` (a separate file, not inlined), or you must configure them explicitly.

**`mode: 'none'`** applies no defaults. Webpack does only what you explicitly configure. This is occasionally useful for debugging or for very specialized builds, but it is not a beginner tool.

The practical takeaway: always set mode explicitly. If you omit it, webpack warns you and falls back to `'production'`, which may surprise you in local development with minified output.

### CLI flags vs. config file — the relationship

Every config key has a CLI equivalent, and they can be mixed. `--mode production` on the command line overrides the `mode` key in your config file. This is actually useful: commit `mode: 'development'` in the config (so local builds are fast by default) and let your CI pipeline pass `--mode production` without modifying the file.

The full mapping is in the webpack docs, but the common ones are:

| Config key | CLI flag |
|---|---|
| `entry` | `--entry` |
| `output.path` | `--output-path` |
| `output.filename` | `--output-filename` |
| `mode` | `--mode` |

The config file wins for anything complex (multiple entries, path templates, plugins). CLI flags win for one-off overrides without touching the file.

### The `context` option

There is one more option worth naming even though you rarely set it explicitly: `context`. It is the base directory webpack uses to resolve relative paths in `entry`. By default it is the directory from which you run webpack (the current working directory). Most projects never change this. But if you ever see a build error like "entry module not found" when paths look right, `context` is the first place to investigate.

---

## The workflow (copy this)

This procedure converts a CLI-flag workflow into a committed config file with two named entries.

**Preconditions:** Node.js installed, project initialized with `npm init -y`, webpack and webpack-cli installed (`npm install --save-dev webpack webpack-cli`).

**1. Create your source files.**

```
my-project/
  src/
    app.js
    admin.js
  package.json
```

Put something minimal in each:

```js
// src/app.js
console.log('app entry loaded');
```

```js
// src/admin.js
console.log('admin entry loaded');
```

**2. Confirm the CLI-flag build works (baseline).**

Run this once to establish the baseline:

```bash
npx webpack --entry ./src/app.js --output-path ./dist --output-filename app.bundle.js --mode development
```

You should see a `dist/app.bundle.js` appear. Verify it is readable, unminified JavaScript.

**3. Create `webpack.config.js` at the project root.**

```js
const path = require('path');

module.exports = {
  entry: {
    app: './src/app.js',
    admin: './src/admin.js',
  },
  output: {
    path: path.resolve(__dirname, 'dist'),
    filename: '[name].bundle.js',
    clean: true,
  },
  mode: 'development',
};
```

**4. Run webpack with no flags.**

```bash
npx webpack
```

You should see two files emitted: `dist/app.bundle.js` and `dist/admin.bundle.js`.

**5. Open `dist/app.bundle.js` in your editor.**

In development mode, the bundle is readable. You can find your `console.log('app entry loaded')` string near the bottom. The surrounding infrastructure is webpack's runtime — the module registry that wires everything together. Note how unminified it is; every function name and variable is intact.

**6. Switch to production mode and compare.**

Change the config temporarily:

```js
mode: 'production',
```

Run `npx webpack` again. Open `dist/app.bundle.js` again. It is now one dense line (or a handful). Variable names are single letters. The `console.log` call may still be there (webpack does not remove `console.log` by default — that requires explicit configuration), but everything around it is compressed.

**7. Switch back to development mode and commit the config.**

Restore `mode: 'development'`, then commit `webpack.config.js`. The file is now the source of truth. CI can override mode at the CLI level without touching this file.

**8. Add a build script to `package.json`.**

```json
"scripts": {
  "build": "webpack --mode production",
  "build:dev": "webpack"
}
```

`npm run build` produces the production artifact. `npm run build:dev` uses the config's development mode. This pattern — config file sets the safe local default, script overrides for production — is standard in the ecosystem.

---

## Produce the artifact

This is the config file you should be able to write from memory by the end of this lesson. Fill in the blanks as an exercise before reading the completed version.

### Skeleton (fill in)

```js
const path = require('___');          // Node built-in for path manipulation

module.exports = {
  entry: {
    ___: './src/___.js',              // first named entry
    ___: './src/___.js',              // second named entry
  },
  output: {
    path: path.resolve(___, '___'),   // absolute path to output dir
    filename: '___',                  // template referencing entry name
    clean: ___,                       // wipe dist before each build?
  },
  mode: '___',                        // 'development' | 'production' | 'none'
};
```

### Completed version

```js
const path = require('path');

module.exports = {
  entry: {
    app: './src/app.js',
    admin: './src/admin.js',
  },
  output: {
    path: path.resolve(__dirname, 'dist'),
    filename: '[name].bundle.js',
    clean: true,
  },
  mode: 'development',
};
```

### What the build emits

```
dist/
  app.bundle.js      ← graph rooted at src/app.js
  admin.bundle.js    ← graph rooted at src/admin.js
```

Each bundle is fully independent. They share no runtime code at this stage (chunk splitting and shared runtimes are L06 territory).

### Verifying mode differences

Run this pair of commands and compare file sizes in your terminal:

```bash
# Development build
npx webpack --mode development
ls -lh dist/

# Production build
npx webpack --mode production
ls -lh dist/
```

For even a trivial source file the production bundle should be noticeably smaller. For real application code the difference is dramatic — often 60–80% reduction in file size purely from minification, before tree-shaking is considered.

You can also check `process.env.NODE_ENV` inside the bundle:

```bash
grep -c 'NODE_ENV' dist/app.bundle.js
```

In development mode the string `NODE_ENV` appears in the injected `DefinePlugin` substitution. In production mode it has already been inlined and the dead branches pruned, so the string may appear fewer times or not at all, depending on how much your code branches on it.

---

## Pitfalls

### Pitfall 1: Relative path in `output.path`

**Symptom:** Build succeeds but files appear in an unexpected location, or webpack throws `output.path needs to be an absolute path`.

**Wrong:**
```js
output: {
  path: './dist',   // relative — do not do this
}
```

**Right:**
```js
output: {
  path: path.resolve(__dirname, 'dist'),
}
```

`path.resolve(__dirname, 'dist')` always produces an absolute path rooted at the config file's directory. This is robust regardless of where you invoke webpack from.

---

### Pitfall 2: Forgetting `[name]` with multiple entries

**Symptom:** Only one bundle appears in `dist/` instead of two, or webpack throws a conflict error about multiple chunks writing to the same file.

**Wrong:**
```js
entry: { app: './src/app.js', admin: './src/admin.js' },
output: { filename: 'bundle.js' },   // both entries try to write 'bundle.js'
```

**Right:**
```js
output: { filename: '[name].bundle.js' },
```

When you have multiple entry points, `filename` must include `[name]` (or another unique placeholder like `[id]`) so each chunk gets a distinct filename.

---

### Pitfall 3: Omitting `mode` and getting surprised by production defaults

**Symptom:** Local builds are minified and hard to read; source maps are not inline; build is slow.

**Cause:** webpack defaults to `'production'` when `mode` is absent, and prints a warning you may have ignored.

**Fix:** Always set `mode` explicitly in your config. Commit it as `'development'` for local flow, and override with `--mode production` in CI.

---

### Pitfall 4: Stale files in `dist/` after renaming an entry

**Symptom:** You rename `admin.js` to `dashboard.js` and update the entry key, but `admin.bundle.js` keeps appearing in `dist/` alongside the new `dashboard.bundle.js`.

**Cause:** Webpack only writes the files it produces. It does not delete files from previous runs unless told to.

**Fix:** Set `output.clean: true`. Now each build starts from a clean slate.

---

### Pitfall 5: Treating the array entry form as multiple chunks

**Symptom:** You use `entry: ['./src/polyfills.js', './src/index.js']` expecting two output files, but only one appears.

**Cause:** The array form concatenates multiple files into a single chunk. It does not create multiple chunks. If you want multiple independent bundles, use the object form.

**Array = one bundle, concatenated sources:**
```js
entry: ['./src/polyfills.js', './src/index.js']
// → produces one bundle containing both files
```

**Object = multiple independent bundles:**
```js
entry: {
  polyfills: './src/polyfills.js',
  app: './src/index.js',
}
// → produces polyfills.bundle.js and app.bundle.js
```

---

### Pitfall 6: `__dirname` is unavailable or wrong

**Symptom:** `path.resolve(__dirname, 'dist')` resolves to an unexpected directory.

**Cause:** `__dirname` is a CommonJS feature. It always refers to the directory containing the file where it is written. If you move your config to a subdirectory (e.g., `config/webpack.config.js`) without updating the path, `__dirname` changes.

**Fix:** After moving a config file, update `path.resolve(__dirname, '../dist')` (or however many levels up you need) so the output path still lands at the project root.

---

### Pitfall 7: Config file not found when running `npx webpack`

**Symptom:** Webpack complains it cannot find a config or falls back to CLI defaults.

**Cause:** Webpack looks for `webpack.config.js` in the current working directory. If you run webpack from a different directory, it will not find the file.

**Fix:** Always run webpack from the project root (where `package.json` lives), or pass the config path explicitly: `npx webpack --config path/to/webpack.config.js`.

---

## Terms used

**entry**
The starting point(s) of webpack's dependency graph. Webpack begins crawling `import` and `require` statements from these files. Accepts a string (single), array (merged single chunk), or object (named multiple chunks).

**named entry**
An entry point specified as a key in the entry object. The key becomes the chunk name and flows into filename templates via `[name]`.

**output**
The configuration object that tells webpack where to write bundles (`path`), what to name them (`filename`), what URL prefix to use at runtime (`publicPath`), and whether to clear old files (`clean`).

**`output.path`**
The absolute filesystem directory where webpack writes output files. Must be an absolute path; construct it with `path.resolve(__dirname, 'dist')`.

**`output.filename`**
A template string for naming output bundles. Literal (`'bundle.js'`) or templated (`'[name].bundle.js'`). The `[name]` token is replaced with the entry's key name.

**`output.publicPath`**
The URL base that webpack's runtime prepends when constructing URLs for dynamically loaded chunks. This is a browser-side concept, not a filesystem path.

**`output.clean`**
When `true`, webpack deletes the output directory before emitting new files. Prevents stale bundles from accumulating across builds.

**mode**
A single string (`'development'`, `'production'`, or `'none'`) that activates a preset bundle of internal optimizations. Setting it explicitly is required; omitting it triggers a warning and falls back to `'production'`.

**`mode: 'development'`**
Disables minification, enables readable source maps, sets `NODE_ENV` to `'development'`. Prioritizes fast builds and readable output.

**`mode: 'production'`**
Enables minification (Terser), tree-shaking, scope hoisting, and sets `NODE_ENV` to `'production'`. Prioritizes small, fast output for end users.

**`__dirname`**
A Node.js CommonJS built-in that evaluates to the absolute path of the directory containing the current file. The idiomatic anchor for constructing absolute paths in webpack configs.

**`path.resolve()`**
A Node.js `path` module function that joins path segments and always returns an absolute path. `path.resolve(__dirname, 'dist')` is the standard pattern for `output.path`.

**`[name]` placeholder**
A webpack filename template token replaced at build time with the entry's key name. Required in `output.filename` whenever there are multiple named entries.

**context**
The base directory webpack uses to resolve relative paths in `entry`. Defaults to the current working directory. Rarely changed explicitly.

**CLI flag**
A command-line argument passed directly to webpack (e.g., `--mode production`). CLI flags override the corresponding config file values, making them useful for CI overrides without modifying the committed config.

---

## Going deeper

### The mode internals are worth reading once

Webpack's source ships a file that defines exactly which internal plugins and options each mode activates. When you set `mode: 'production'`, webpack calls `WebpackOptionsApply` and enables TerserPlugin, ModuleConcatenationPlugin, and several others. Reading this source once — search for `WebpackOptionsDefaulter` or `WebpackOptionsApply` in the webpack repository — demystifies why production builds behave differently. You do not need to memorize it; you need to know it exists so you can look it up when production builds surprise you.

### Multi-page vs. single-page entry strategy

Multi-entry configs (one entry per page) are the right model for traditional multi-page applications. Each page loads only its own bundle. For single-page applications (SPAs), a single entry is typical, with code splitting used to defer loading of route-specific code — that is L06. The entry/output shape you learned here is the foundation; L06 adds the splitting layer on top.

### `output.publicPath: 'auto'`

Setting `publicPath: 'auto'` tells webpack to infer the public path from the document's URL at runtime. This is convenient for projects deployed at different sub-paths without rebuilding. Understand the manual form first; then `auto` will make sense as a shortcut.

### Configuration as a function

The config can export a function instead of an object:

```js
module.exports = (env, argv) => {
  return {
    mode: argv.mode || 'development',
    // ...
  };
};
```

The `argv` object contains the parsed CLI flags, and `env` contains variables passed with `--env`. This pattern lets you write one config that behaves differently based on how it is invoked — without separate files for dev and prod. It is idiomatic for teams that want a single source-of-truth config.

### Environment-specific config files

An alternative to the function pattern is separate files merged with `webpack-merge`:

```
webpack.common.js   ← shared config
webpack.dev.js      ← merges common + dev-specific
webpack.prod.js     ← merges common + prod-specific
```

`webpack-merge` does a deep merge that is smarter than `Object.assign`. This pattern is common in large teams where dev and prod configs diverge significantly. It is not necessary for most projects starting out.

---

**Bridge to L03:** You now know how to tell webpack what to process and where to put it. But webpack only speaks JavaScript natively — it cannot ingest CSS, images, or TypeScript without help. Loaders are the translation layer. L03 covers how loaders work as a per-file transform pipeline, why they run right-to-left, and how to wire them through `module.rules`.
