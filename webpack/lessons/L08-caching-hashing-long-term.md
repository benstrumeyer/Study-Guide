# Caching, Hashing, and Long-Term Cacheability
> **Make the browser cache work *for* you**: Design a build whose output filenames change only when their content changes — so CDNs and browsers keep caching the things that didn't change.

**Tier:** Advanced  ·  **Lesson handle:** Set up content-hashed filenames, pin deterministic chunk/module IDs, and extract the runtime chunk — then prove correctness: change one source module, rebuild, and show that only that chunk's hash changed while vendor and unrelated chunk hashes stayed identical.

---

## Intuition

Imagine a library with a physical card catalog. Every book has a unique shelf number stamped on its spine. The number doesn't describe the contents — it just says *where* to find the book without opening it. Now imagine a chaotic librarian who renumbers *every* book every time a *single* new book arrives. Readers who memorized shelf 42 walk straight to it and find an entirely different book.

That is exactly what a naive webpack build does to your CDN.

A CDN (content delivery network) caches files by URL. If your files are named `main.js`, the CDN caches that name forever — and never re-fetches even when you ship a bug fix. So you slap a query string on it: `main.js?v=2`. Better, but query strings are often ignored by edge caches. The correct answer is content-based fingerprinting in the *filename itself*: `main.a1b2c3d4.js`.

When a file's content changes, its hash changes, its filename changes, and the CDN automatically cache-misses on the new URL. Files that did *not* change keep their old filenames, and every user worldwide continues serving them from cache. No purges. No stale content. No coordinated rollouts. The filename *is* the version.

The trap: naive hashing is *infectious*. Webpack bundles aren't just your code — they contain module IDs (little integers or paths that identify each module), chunk IDs, and a small runtime bootstrap. Change one module, and the module IDs can shift, the runtime changes, and suddenly the vendor bundle's hash changed even though you didn't touch a line of `node_modules`. The CDN cache for your entire dependency tree just evaporated.

This lesson is about closing that trap. You will:

1. Choose the right hash type (`contenthash`) for maximum cache isolation.
2. Pin deterministic, stable module and chunk IDs so unrelated edits don't ripple.
3. Extract the runtime into its own tiny chunk so its inevitable churn doesn't poison your vendor hash.
4. Understand webpack's filesystem build cache so CI and local rebuilds are fast without compromising correctness.

By the end you can rebuild after a single file change and *prove* in the output filenames that only the affected chunk moved.

---

## What's Actually Happening

### The three hash types and what they cover

Webpack exposes three substitution tokens you can embed in output filenames:

**`[hash]`** (also written `[fullhash]` in newer webpack 5 docs)
This is a hash of the *entire* compilation. Every file in the build shares the same value. Change *anything* and every output filename changes. This is maximally cache-busting and almost never what you want for production. It is the equivalent of the chaotic librarian.

**`[chunkhash]`**
This is a hash of a *chunk* and everything in it. If a chunk contains your app code and also inlines the webpack runtime bootstrap, then editing one module changes the chunk's content, which changes the hash — reasonable. But chunks that *import* the changed module do *not* necessarily change, which is better than `[hash]`. The problem is that the runtime bootstrap is part of the chunk's bytes, and the runtime changes whenever module or chunk IDs shift. So a vendor chunk using `[chunkhash]` can still change even though no vendor code changed, just because a new async import elsewhere changed the runtime embedded inside.

**`[contenthash]`**
This is a hash of only the *module content* that the chunk contains, computed independently of the runtime. Webpack calculates it *after* extracting the runtime into its own artifact, so the vendor chunk's hash is immune to runtime churn. This is the correct choice for long-term caching. It is what `MiniCssExtractPlugin` uses for CSS files, and it is what you should use for JS chunks in production.

The lesson: always use `[contenthash]` in production output filenames. Keep `[name]` for readability in development where you don't need hashing at all.

### Module IDs and chunk IDs: the hidden hash poison

Every module webpack processes gets an *ID* — historically a small integer assigned in discovery order. Chunk IDs work similarly. These IDs end up embedded in the bundle output because the webpack runtime uses them as keys in its module registry. Here is the problem: IDs assigned in discovery order are inherently *position-sensitive*. Add a new import at the top of your entry file, and every module discovered after it gets a new ID. IDs ripple. Hashes ripple.

Webpack 5 introduced two configuration options that fix this:

```js
optimization: {
  moduleIds: 'deterministic',
  chunkIds: 'deterministic',
}
```

`'deterministic'` assigns IDs by hashing the module's *path* relative to the project root. A module's ID is now a stable, short hash of its own identity — independent of what else was imported or in what order. Add a new dependency anywhere in the tree and it gets its own ID; nothing else moves. Existing hashes are protected.

In development you typically use `'named'` instead, which makes IDs human-readable (great for debugging) but longer.

### The runtime chunk: the infection vector you must quarantine

The webpack runtime is a small piece of JavaScript that webpack injects into your bundles. It contains:

- The module registry (`__webpack_modules__`).
- The `require` implementation (`__webpack_require__`).
- A manifest of all chunk filenames (so async chunks can be loaded by name at runtime).

That last part is the problem. The manifest maps chunk names to their *hashed filenames*. Every time any chunk's hash changes, the manifest changes, which means the runtime changes, which means the runtime's own hash changes. If the runtime is embedded in your vendor chunk (webpack's default when you don't configure otherwise), your vendor chunk's hash changes every single build even if no vendor code changed.

```js
// Conceptual shape of the manifest embedded inside the runtime —
// maps a chunk id to the content hash that becomes part of its filename.
var chunkFilenameHashes = {
  "394": "a1b2c3d4",
  "781": "e5f6a7b8",
};
// __webpack_require__.u(chunkId) reads this map to build the URL
// it fetches whenever an async import() for that chunk runs.
```

The fix is `optimization.runtimeChunk`. Setting it to `'single'` extracts the runtime into one dedicated tiny chunk (typically `runtime.contenthash.js`). That chunk will change on every build where anything changed — but that's fine because it is tiny (a few kilobytes), loads first, and you can give it a very short or no cache TTL. All your large vendor and app chunks now have hashes that are truly stable when their content is stable.

```js
optimization: {
  runtimeChunk: 'single',   // one runtime chunk for the whole app
}
```

If you have multiple entry points, `'single'` is correct — all entry points share one runtime. If you want each entry to have its own isolated runtime (rare), use `true` or `'multiple'`.

### Putting it together: the causal chain

```
Source file changes
  → module content changes
    → contenthash of that module's chunk changes
    → that chunk's filename changes
    → the runtime manifest (chunk-name → filename map) changes
    → the runtime chunk's hash changes
    → the runtime chunk's filename changes

Everything else: unchanged hashes, unchanged filenames, CDN cache preserved.
```

With `contenthash` + deterministic IDs + extracted runtime, only two filenames change: the chunk containing the modified source, and the runtime. Every other chunk — vendor bundles, unrelated async chunks, CSS files — keeps its exact filename and stays cached by the CDN.

### Webpack's filesystem build cache

Separate from browser caching, webpack 5 has a *build-time* persistent cache that makes your *CI and local development rebuilds* dramatically faster.

```js
cache: {
  type: 'filesystem',
}
```

With `type: 'filesystem'`, webpack serializes the compilation graph to disk (by default in `node_modules/.cache/webpack`). On the next run it reads back what it can, processes only changed modules, and skips everything else. Cold builds are unchanged; warm rebuilds can be an order of magnitude faster — especially in CI where the cache directory is restored from a CI artifact store between runs.

The cache key includes:

- The webpack version.
- The configuration object hash.
- The environment (NODE_ENV, etc.) and any `cache.buildDependencies` you declare.

If any of these change, the cache is automatically invalidated. This means you do not have to manually bust the cache when you upgrade webpack or change your config — webpack notices.

One important pitfall: if your config reads external files at config-load time (e.g., reads a `.env` file and passes values into `DefinePlugin`), those files are *not* automatically tracked unless you add them to `cache.buildDependencies`:

```js
cache: {
  type: 'filesystem',
  buildDependencies: {
    config: [__filename],    // invalidate when webpack.config.js changes
    dotenv: [path.resolve(__dirname, '.env')],  // invalidate when .env changes
  },
},
```

The `config: [__filename]` entry is the most important one and is often recommended as a baseline.

### CSS and other asset hashing

The `MiniCssExtractPlugin` extracts CSS into separate files. It uses `[contenthash]` for the same reasons: CSS content changes should change the CSS file's hash, but not the JS chunks that happened to import that CSS. Configure it consistently:

```js
new MiniCssExtractPlugin({
  filename: '[name].[contenthash:8].css',
  chunkFilename: '[name].[contenthash:8].css',
}),
```

The `:8` suffix truncates the hash to 8 characters — common practice to keep filenames short while keeping collision probability negligible.

---

## The Workflow (Copy This)

This is a complete procedure. Work through it once on a real project and you will own this configuration.

**Step 1 — Start with a baseline build (no hashing)**

Run your current build and note the output filenames. Confirm that running it twice produces identical filenames (obvious) and identical file sizes. This is your baseline.

**Step 2 — Add `contenthash` to output filenames**

In `webpack.config.js`:

```js
output: {
  filename: '[name].[contenthash:8].js',
  chunkFilename: '[name].[contenthash:8].js',
  path: path.resolve(__dirname, 'dist'),
  clean: true,   // remove old hashed files on rebuild
},
```

Build. Note the filenames. Build again without changes. Confirm the hashes are identical between the two runs — if they are not, you have non-determinism to hunt down (step 6 will help).

**Step 3 — Pin deterministic IDs**

```js
optimization: {
  moduleIds: 'deterministic',
  chunkIds: 'deterministic',
},
```

**Step 4 — Extract the runtime chunk**

```js
optimization: {
  // ...existing entries
  runtimeChunk: 'single',
},
```

Build. You should now see a small `runtime.xxxxxxxx.js` file in your output. Note its hash.

**Step 5 — Add `splitChunks` for vendor isolation**

This is the complement: vendor code needs to be in its own chunk for the caching strategy to matter.

```js
optimization: {
  moduleIds: 'deterministic',
  chunkIds: 'deterministic',
  runtimeChunk: 'single',
  splitChunks: {
    cacheGroups: {
      vendor: {
        test: /[\\/]node_modules[\\/]/,
        name: 'vendors',
        chunks: 'all',
      },
    },
  },
},
```

Build. You should now see `vendors.xxxxxxxx.js` separate from `main.xxxxxxxx.js`.

**Step 6 — Prove correctness by editing one source file**

Pick any source file that is *not* in your vendor chunk (e.g., `src/utils.js`). Add a comment or change a string literal. Rebuild. Compare the before/after filenames:

- `main.xxxxxxxx.js` — hash should change (or whichever chunk contained `utils.js`).
- `vendors.xxxxxxxx.js` — hash should be **identical** to before.
- `runtime.xxxxxxxx.js` — hash will change (it updated its manifest of chunk filenames).

If vendor hash changed, check: (a) are moduleIds/chunkIds set to `deterministic`? (b) is `runtimeChunk: 'single'` set? (c) is the vendor chunk genuinely separate (confirm via `splitChunks`)?

**Step 7 — Add filesystem build cache**

```js
cache: {
  type: 'filesystem',
  buildDependencies: {
    config: [__filename],
  },
},
```

Build once (cold). Note build time. Build again unchanged. The second build should be dramatically faster. In CI, configure your cache runner to persist and restore `node_modules/.cache/webpack` between runs (or the path you configure with `cache.cacheDirectory`).

**Step 8 — Update your HTML to reference hashed filenames**

Hashed filenames are only useful if `index.html` references the correct ones. Use `HtmlWebpackPlugin` — it automatically injects the current build's filenames:

```js
new HtmlWebpackPlugin({
  template: './src/index.html',
}),
```

With `clean: true` in `output`, old hashed files are removed and the HTML always points to the fresh set.

---

## Produce the Artifact

Here is a complete production-ready `webpack.config.js` skeleton incorporating everything above. Fill in the loaders, plugins, and source-map strategy for your own project.

```js
// webpack.config.js
const path = require('path');
const HtmlWebpackPlugin = require('html-webpack-plugin');
const MiniCssExtractPlugin = require('mini-css-extract-plugin');

const isProd = process.env.NODE_ENV === 'production';

module.exports = {
  mode: isProd ? 'production' : 'development',

  entry: {
    main: './src/index.js',
  },

  output: {
    path: path.resolve(__dirname, 'dist'),
    // contenthash: stable per-chunk content hash, immune to runtime churn
    filename: isProd ? '[name].[contenthash:8].js' : '[name].js',
    chunkFilename: isProd ? '[name].[contenthash:8].js' : '[name].js',
    clean: true,
  },

  optimization: {
    // Stable IDs based on module path hash — not discovery order
    moduleIds: 'deterministic',
    chunkIds: 'deterministic',

    // Quarantine the runtime so its churn doesn't poison vendor/app hashes
    runtimeChunk: 'single',

    splitChunks: {
      cacheGroups: {
        // Everything from node_modules into a stable vendor chunk
        vendor: {
          test: /[\\/]node_modules[\\/]/,
          name: 'vendors',
          chunks: 'all',
          priority: 10,
        },
      },
    },
  },

  // Filesystem cache: fast incremental rebuilds in CI and locally
  cache: {
    type: 'filesystem',
    buildDependencies: {
      // Bust the cache if this config file changes
      config: [__filename],
    },
  },

  module: {
    rules: [
      {
        test: /\.jsx?$/,
        exclude: /node_modules/,
        use: 'babel-loader',
      },
      {
        test: /\.css$/,
        use: isProd
          ? [MiniCssExtractPlugin.loader, 'css-loader']
          : ['style-loader', 'css-loader'],
      },
      // Add more rules: images, fonts, etc.
    ],
  },

  plugins: [
    new HtmlWebpackPlugin({
      template: './src/index.html',
    }),

    isProd &&
      new MiniCssExtractPlugin({
        // contenthash here too: CSS hash independent of JS
        filename: '[name].[contenthash:8].css',
        chunkFilename: '[name].[contenthash:8].css',
      }),
  ].filter(Boolean),
};
```

**Expected output structure after a production build:**

```
dist/
  index.html                    ← references the exact hashed filenames below
  runtime.a1b2c3d4.js           ← tiny; changes every build that touches filenames
  vendors.e5f6a7b8.js           ← stable until node_modules change
  main.c9d0e1f2.js              ← stable until app source changes
  main.g3h4i5j6.css             ← stable until CSS source changes
```

**Proof exercise output (after editing `src/utils.js`):**

```
Before edit:
  runtime.a1b2c3d4.js
  vendors.e5f6a7b8.js    ← this hash must be identical after edit
  main.c9d0e1f2.js

After edit:
  runtime.k7l8m9n0.js    ← changed (manifest updated)
  vendors.e5f6a7b8.js    ← UNCHANGED — CDN cache survives
  main.p1q2r3s4.js       ← changed (content changed)
```

If you see `vendors.e5f6a7b8.js` unchanged in both rows, the configuration is correct.

---

## Pitfalls

### Pitfall 1 — Using `[hash]` instead of `[contenthash]`

**Symptom:** Every file's hash changes on every build, even when only one file changed. CDN cache is effectively never used.

**Fix:** Replace every `[hash]` in `filename` and `chunkFilename` with `[contenthash]`. Also replace it in `MiniCssExtractPlugin` if you use CSS extraction. Never use `[hash]` (full compilation hash) in production filenames.

---

### Pitfall 2 — Forgetting `runtimeChunk: 'single'`

**Symptom:** The vendor chunk's hash changes on almost every build even though you haven't touched `node_modules`.

**Root cause:** The runtime is embedded inside your initial chunk. It contains the manifest of all chunk filenames — including the app chunk's new hash. So the vendor chunk's bytes include a pointer to the changed app hash, changing the vendor chunk's own hash.

**Fix:** Add `optimization.runtimeChunk: 'single'`. Verify in the build output that a small `runtime.*.js` file now appears separately.

---

### Pitfall 3 — Non-deterministic module IDs

**Symptom:** Rebuilds without code changes produce different hashes. Or adding a new import anywhere changes hashes in unrelated chunks.

**Root cause:** `moduleIds` is not set to `'deterministic'`, so IDs are assigned by discovery order and shift when the module graph changes.

**Fix:** Set `optimization.moduleIds: 'deterministic'` and `optimization.chunkIds: 'deterministic'`. Confirm by running two consecutive identical builds and diffing the output filenames — they must be byte-for-byte identical.

---

### Pitfall 4 — Not adding `config: [__filename]` to build cache dependencies

**Symptom:** You change your webpack config (adding a new plugin, updating a loader option) but webpack serves stale cached results that ignore the change.

**Root cause:** Webpack's filesystem cache does not automatically know that your config file is an input to the build.

**Fix:**
```js
cache: {
  type: 'filesystem',
  buildDependencies: {
    config: [__filename],
  },
},
```

Add any other external files your config reads to `buildDependencies` too (`.env` files, custom plugin configs, etc.).

---

### Pitfall 5 — Hashed filenames in development

**Symptom:** Development rebuilds are slow; the output directory fills with hundreds of stale hashed files; HMR does not work properly.

**Root cause:** `contenthash` in development breaks webpack's HMR module hot-swap mechanism, which relies on stable module URLs.

**Fix:** Only enable `contenthash` in `mode: 'production'`. In development, use plain `[name].js`. The skeleton above handles this via the `isProd` ternary.

---

### Pitfall 6 — `clean: true` deleting files you need

**Symptom:** A deploy pipeline that compares old and new dist directories sees everything wiped, or a server serving static files sees a gap between old files being deleted and new ones being served.

**Root cause:** `output.clean: true` deletes all files in the output directory at the start of each build. If a deploy reads files mid-build, there is a window where the directory is empty.

**Fix:** Build to a staging directory and do an atomic swap (rename) after the build completes. Or use a CI artifact store rather than serving directly from the build directory. `clean: true` is safe for most setups — just be aware of what it does.

---

### Pitfall 7 — `splitChunks` not actually splitting vendor code

**Symptom:** The vendor chunk does not appear in the output, or `vendors.*.js` contains only a tiny amount of code while `main.*.js` is large and contains `node_modules` code.

**Root cause:** `splitChunks.cacheGroups.vendor.chunks` is `'async'` (the default) instead of `'all'`, so synchronous imports from `node_modules` in your entry chunk are not split out.

**Fix:** Set `chunks: 'all'` in the vendor cache group as shown in the skeleton. Verify with `npx webpack --profile --json > stats.json` and inspect in the webpack bundle analyzer (covered in lesson 10).

---

### Pitfall 8 — Thinking filesystem cache = browser cache

**Symptom:** Confusion about what `cache: { type: 'filesystem' }` does. Some engineers think enabling it means browsers cache better.

**Clarification:** These are two completely separate systems. Filesystem build cache speeds up *webpack's own rebuild process* by persisting the compilation graph between runs. Browser/CDN caching is controlled entirely by the output filenames (hashes) and HTTP headers (`Cache-Control`). They do not interact. Both are important; neither replaces the other.

---

## Terms Used

**contenthash**
A filename substitution token that produces a hash based solely on the module content of a chunk, computed independently of the webpack runtime and chunk manifest. The correct choice for long-term CDN caching.

**chunkhash**
A hash of an entire chunk's serialized output including any embedded runtime code. Vulnerable to runtime churn; `contenthash` is preferred.

**fullhash / hash**
A single hash of the entire compilation. Every output file shares the same value; changes on every build. Useful for development debug builds, harmful for production caching.

**runtime chunk**
A small webpack-generated JavaScript module containing the module registry, the `require` implementation, and the chunk manifest (mapping chunk names to their current hashed filenames). Extracted with `optimization.runtimeChunk`.

**chunk manifest**
The data structure embedded in the runtime that maps logical chunk names or IDs to their actual output filenames (including hashes). Updated every build that changes any filename, which is why the runtime chunk itself changes frequently.

**deterministic module IDs**
A module ID assignment strategy (`optimization.moduleIds: 'deterministic'`) that derives each module's ID from a stable hash of its relative file path rather than its discovery order. Prevents unrelated imports from shifting module IDs.

**deterministic chunk IDs**
The chunk equivalent of deterministic module IDs. Set via `optimization.chunkIds: 'deterministic'`.

**filesystem build cache**
Webpack 5's built-in persistent cache (`cache: { type: 'filesystem' }`). Serializes the compilation graph to disk between runs so subsequent builds skip unchanged modules. Unrelated to browser or CDN caching.

**buildDependencies**
The `cache.buildDependencies` option: a map of file lists whose content webpack tracks as inputs to the cache key. If any listed file changes, the filesystem cache is invalidated. Ensures config-file changes are not silently ignored.

**cache invalidation**
The process of marking a cached value stale so the next read recomputes it. In browser caching, this happens automatically when the URL (filename including hash) changes. In webpack's filesystem cache, it happens when the webpack version, config hash, or `buildDependencies` files change.

**long-term caching**
A CDN and browser caching strategy where static assets are served with very long `Cache-Control: max-age` headers (months to years) because the URL itself encodes the content version. Safe only when filenames change whenever and only when content changes.

**splitChunks**
Webpack's built-in code splitting optimization that automatically separates chunks by configurable rules (vendor code, shared code, etc.). Covered in lesson 6; essential for isolating vendor hashes in the caching strategy.

---

## Going Deeper

**The HTTP side of long-term caching.** Webpack produces the right filenames, but the CDN/browser needs the right HTTP headers to act on them. Study `Cache-Control: public, max-age=31536000, immutable` for hashed assets and `Cache-Control: no-cache` for the HTML file itself. The HTML must re-validate on every load so it can reference the latest hashed asset URLs; the assets themselves can be cached forever.

**Analyzing hash stability in real codebases.** On any project larger than a toy, run `npx webpack --json > stats.json` before and after a single source edit, then diff the `outputPath` values. The `webpack-bundle-analyzer` (lesson 10) also surfaces chunk composition. Do this once and you will immediately see whether your caching strategy is working or leaking.

**Third-party library updates.** A common question: should upgrading a single library bust only the vendor chunk or all chunks? With proper splitting, upgrading `lodash` changes `vendors.*.js` but not `main.*.js`. This is desirable — users do not re-download your app logic for a dependency update. Split further (e.g., a separate chunk per major library) if you want even more granular caching, though the HTTP/2 overhead tradeoff is worth understanding.

**Module Federation and shared modules (lesson 10).** Module Federation introduces a layer above chunk hashing: shared module negotiation at runtime between separately deployed applications. The caching strategy here is more complex — shared modules may be versioned and cached independently across micro-frontends.

**Bridge to lesson 9.** With production caching locked down, the next rung turns to the *development* experience: the dev server, hot module replacement, and source maps. You will see how the stability properties you built here (deterministic IDs, stable runtimes) interact with HMR's module hot-swap protocol — and why some of the production settings you just learned need to be turned off in development mode.
