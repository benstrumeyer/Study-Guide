# Tree-Shaking and the sideEffects Contract
> **Dead code that ships is a contract you broke**: understand why tree-shaking fails before you trust it to work.

**Tier:** Advanced  ·  **Lesson handle:** Demonstrate tree-shaking working and then failing — build a util module where one unused export is dropped, then break it by routing through a CommonJS transpile or a mislabeled `sideEffects` field, inspect the output to confirm dead code survived, and fix it.

---

## Intuition

Picture a library book you checked out because it contains one recipe. The book has 400 pages. You tore out the one recipe and left the rest on the shelf — you didn't carry 400 pages home just because the recipe lived inside one of them.

Tree-shaking is webpack doing exactly that for your code. You `import { formatDate } from './utils'`. The `utils` module also exports `formatPhone`, `formatCurrency`, and fifteen other functions. Tree-shaking means only `formatDate` ends up in your bundle. The other fifteen stay on the shelf.

But here is the thing most developers miss: the book analogy breaks down the moment those "other pages" have a side effect — say, a sticky note falls out and triggers a fire alarm when removed. If webpack cannot *prove* the pages are inert, it has to carry them anyway. That is the entire game. Tree-shaking is not a feature you toggle on. It is a guarantee you must earn by writing code in a shape that makes dead-code provable.

The two requirements are:
1. **Static ESM imports and exports** — webpack has to know at build time, without executing code, which bindings are used.
2. **A `sideEffects` contract** — the module author (or you) must declare that unused files are safe to drop.

When either requirement is missing, dead code ships.

---

## What's Actually Happening

### Static ESM vs. Dynamic CommonJS

JavaScript has two module systems. CommonJS (the `require`/`module.exports` system Node.js made popular) is *dynamic*. You can write:

```js
const name = condition ? 'formatDate' : 'formatPhone';
const fn = require('./utils')[name];
```

No static analyzer can know which export is used without running the code. Webpack has to assume *everything* is live.

ESM (`import`/`export`) is *static by design*. The spec forbids computed import paths (at the top-level `import` statement level). So:

```js
import { formatDate } from './utils';
```

Webpack can parse this without running it and record: "this file uses `formatDate` from `./utils`." That record, built across the whole dependency graph, is called the **used-exports set**.

### usedExports and the Terser handoff

When you set `mode: 'production'` (or explicitly set `optimization.usedExports: true`), webpack does two things:

1. **Marks exports.** After building the module graph, webpack annotates each export with whether it is referenced anywhere in the bundle. Unused exports get a comment in the intermediate output like `/* unused harmony export formatPhone */`.

2. **Passes the annotated output to Terser.** Webpack itself does not delete the dead code — it marks it. The minifier (Terser, by default in production mode) sees the `/* unused harmony export */` annotations and removes the function bodies and declarations because they are now unreachable. Without the minifier running, those annotations exist in the output but the code is still there.

This is the most important thing to internalize: **tree-shaking requires both `usedExports: true` AND minification.** Run a production build without minification and you will see the dead export stubs still present (just annotated). This surprises developers who inspect non-minified output and conclude tree-shaking "isn't working."

### The sideEffects contract

Even if webpack knows an export is unused, it cannot drop the *entire module file* unless it knows executing that file has no side effects. Consider:

```js
// analytics.js
export function track(event) { ... }

// this line runs on import, even if `track` is never called:
window.__analytics_loaded = true;
```

If your app imports `track` somewhere but a different bundle entry never imports it at all, webpack could in theory skip loading `analytics.js` entirely. But if it does, `window.__analytics_loaded` never gets set — a real side effect that changes program behavior.

The `sideEffects` field in `package.json` is your declaration to webpack about which files are safe to skip when their exports go unused:

```json
{
  "name": "my-utils",
  "sideEffects": false
}
```

`false` means: "every file in this package is pure — no file has side effects. If an import from this package is unused, drop the whole file."

You can also be surgical:

```json
{
  "sideEffects": ["./src/polyfills.js", "*.css"]
}
```

This says: drop everything *except* those globs. CSS imports are the canonical example of files that are side-effectful by nature — they inject styles into the page with no explicit export being consumed.

### The full elimination chain

For an unused export to be eliminated, *all* of the following must be true:

| Requirement | What breaks it |
|---|---|
| Source is written as ESM | Babel/TypeScript compiling to CJS |
| Webpack sees ESM at bundle time | `@babel/preset-env` with `modules: 'commonjs'` |
| `usedExports: true` | Not in production mode, not set manually |
| Minifier runs | `optimization.minimize: false` |
| `sideEffects: false` (or correct array) | Missing field, or incorrect array |
| No re-export barrel obstructs | Barrel exports that prevent per-binding tracking |

If even one link in that chain breaks, the dead code ships.

---

## The Workflow (copy this)

### Step 1 — Baseline: get tree-shaking working

Create the project structure:

```
tree-shake-demo/
  src/
    utils.js
    index.js
  package.json
  webpack.config.js
```

**`src/utils.js`** — a pure utility module with two exports, only one of which your app will use:

```js
// ESM exports — static and analyzable
export function formatDate(ts) {
  return new Date(ts).toISOString().slice(0, 10);
}

export function formatPhone(digits) {
  // Deliberately large so it's visible in the bundle if it leaks
  const cleaned = String(digits).replace(/\D/g, '');
  return `(${cleaned.slice(0,3)}) ${cleaned.slice(3,6)}-${cleaned.slice(6)}`;
}
```

**`src/index.js`** — only import one of the two:

```js
import { formatDate } from './utils';

console.log(formatDate(Date.now()));
```

**`package.json`** — declare the package as side-effect-free:

```json
{
  "name": "tree-shake-demo",
  "version": "1.0.0",
  "sideEffects": false,
  "scripts": {
    "build": "webpack"
  }
}
```

**`webpack.config.js`**:

```js
const path = require('path');

module.exports = {
  mode: 'production',
  entry: './src/index.js',
  output: {
    path: path.resolve(__dirname, 'dist'),
    filename: 'bundle.js',
    clean: true,
  },
};
```

Run the build:

```bash
npm install --save-dev webpack webpack-cli
npm run build
```

### Step 2 — Verify elimination

Open `dist/bundle.js` and search for `formatPhone`. It should not appear. The string `"formatPhone"` or the logic inside it (the regex, the slice calls) will be absent. Only `formatDate` survives.

If you want to see the intermediate state before minification, temporarily add:

```js
optimization: {
  usedExports: true,
  minimize: false,  // leave annotations but don't delete
}
```

Rebuild and search the output. You will see:

```js
/* unused harmony export formatPhone */
```

alongside `formatPhone`'s body still present. That is webpack's annotation. Terser is what removes the body. Re-enable minification and the body is gone.

### Step 3 — Break it: CommonJS transpilation

Now simulate the most common real-world failure. Install Babel and configure it to compile ESM to CommonJS (the historical default):

```bash
npm install --save-dev babel-loader @babel/core @babel/preset-env
```

**`babel.config.json`** — the dangerous config:

```json
{
  "presets": [
    ["@babel/preset-env", {
      "targets": "last 2 Chrome versions",
      "modules": "commonjs"
    }]
  ]
}
```

Add a loader to `webpack.config.js`:

```js
module: {
  rules: [
    {
      test: /\.js$/,
      use: 'babel-loader',
      exclude: /node_modules/,
    }
  ]
}
```

Rebuild. Now search `dist/bundle.js` for `formatPhone`. It is back. Babel converted your ESM `export` statements into `module.exports` assignments before webpack even saw the file. Webpack received CommonJS — dynamic, opaque — and had to assume both exports were live.

### Step 4 — Fix the CommonJS break

Change `"modules": "commonjs"` to `"modules": false` in your Babel config:

```json
{
  "presets": [
    ["@babel/preset-env", {
      "targets": "last 2 Chrome versions",
      "modules": false
    }]
  ]
}
```

`modules: false` tells Babel: "leave the `import`/`export` syntax alone — webpack will handle module transformation." Rebuild. `formatPhone` is gone again.

### Step 5 — Break it: wrong sideEffects declaration

Remove `"sideEffects": false` from `package.json` entirely (or set it to `true`). Rebuild.

Depending on what you are importing and how webpack's module concatenation works, you may see the dead export survive. The clearest way to observe this is to add a *re-exporting barrel*:

**`src/barrel.js`**:

```js
export { formatDate } from './utils';
export { formatPhone } from './utils';
```

Change `src/index.js` to import from the barrel:

```js
import { formatDate } from './barrel';
console.log(formatDate(Date.now()));
```

Without `sideEffects: false`, webpack cannot prove that importing (but not using) `formatPhone` from the barrel is harmless. It keeps the barrel's full re-export, pulling in both functions.

### Step 6 — Fix the sideEffects declaration

Restore `"sideEffects": false` in `package.json`. Rebuild. The barrel no longer forces both exports into the bundle.

### Step 7 — CSS side effects (the canonical exception)

Add a CSS import to your project:

```bash
npm install --save-dev css-loader style-loader
```

**`src/theme.css`** — a stylesheet:

```css
body { background: #1a1a2e; color: #eee; }
```

Import it in `index.js`:

```js
import './theme.css';
import { formatDate } from './utils';
console.log(formatDate(Date.now()));
```

If your `package.json` says `"sideEffects": false`, webpack might drop `theme.css` because nothing *consumes* an export from it. Fix this by listing CSS explicitly:

```json
{
  "sideEffects": ["*.css"]
}
```

Now webpack knows CSS files are side-effectful (they inject styles) and will not shake them away, while still treating all `.js` files as pure.

---

## Produce the Artifact

After completing the workflow, your project should produce a `dist/bundle.js` that:

1. Contains `formatDate` logic.
2. Contains no `formatPhone` logic or string.
3. Contains no references to `barrel.js` beyond what is needed to inline the used export.

Your `package.json` should look like this when done correctly:

```json
{
  "name": "tree-shake-demo",
  "version": "1.0.0",
  "sideEffects": ["*.css"],
  "scripts": {
    "build": "webpack"
  },
  "devDependencies": {
    "@babel/core": "...",
    "@babel/preset-env": "...",
    "babel-loader": "...",
    "css-loader": "...",
    "style-loader": "...",
    "webpack": "...",
    "webpack-cli": "..."
  }
}
```

Your `babel.config.json` must have `"modules": false`.

Your `webpack.config.js` should be in `mode: 'production'` with no explicit `minimize: false`.

**Verification checklist:**

- [ ] `formatPhone` string absent from `dist/bundle.js`
- [ ] `formatDate` present in `dist/bundle.js`
- [ ] CSS styles applied when bundle runs in browser
- [ ] Reintroducing `"modules": "commonjs"` in Babel config causes `formatPhone` to reappear (confirms you understand the break)
- [ ] Removing `"sideEffects"` from `package.json` with the barrel setup causes `formatPhone` to reappear (confirms the contract is doing work)

---

## Pitfalls

### Pitfall 1 — Babel compiling ESM to CJS

**Symptom:** Dead code survives in production builds. You're certain you have tree-shaking configured. The bundle is suspiciously large.

**Why it happens:** `@babel/preset-env` historically defaulted to `"modules": "commonjs"` to ensure broad compatibility. Many tutorials and boilerplates copy this default without realizing it disables tree-shaking entirely.

**Fix:** Set `"modules": false` in `@babel/preset-env` options. Let webpack handle module syntax. Same applies to TypeScript: in `tsconfig.json`, set `"module": "ESNext"` (or `"ES2015"` / `"ES2020"`) rather than `"CommonJS"` when your bundler is webpack.

```json
// tsconfig.json — correct for webpack
{
  "compilerOptions": {
    "module": "ESNext",
    "moduleResolution": "bundler"
  }
}
```

---

### Pitfall 2 — Re-export barrel files

**Symptom:** You import one function from a large utility library. The entire library ends up in your bundle.

**Why it happens:** Many libraries ship an `index.js` that re-exports everything:

```js
// index.js (the barrel)
export { a } from './a';
export { b } from './b';
export { c } from './c';
// ... 80 more
```

When webpack encounters this, it has to analyze each re-export to determine liveness. If the library does not declare `"sideEffects": false`, webpack cannot prove it is safe to drop files `b.js`, `c.js`, etc. even when only `a` is consumed. The whole barrel gets included.

**Fix (for your own code):** Either avoid barrel files for large modules, or declare `"sideEffects": false`. If you must use a barrel, webpack's module concatenation (scope hoisting) will still inline the used bindings — but only if the sideEffects contract is correct.

**Fix (for third-party libraries):** Use path imports instead of barrel imports:

```js
// Instead of:
import { formatDate } from 'my-library';

// Import from the specific module file:
import { formatDate } from 'my-library/src/formatDate';
```

This bypasses the barrel entirely. Check whether the library publishes individual module files — many modern libraries do.

---

### Pitfall 3 — `sideEffects: false` dropping CSS

**Symptom:** Styles vanish from your app in production. Works in development. The CSS was imported via a bare import with no named exports.

**Why it happens:** `"sideEffects": false` tells webpack that *all* files in the package are pure. A bare `import './theme.css'` has no export — webpack sees it as an unused module and eliminates it.

**Fix:** List CSS (and other asset files with real side effects) explicitly in the `sideEffects` array:

```json
{
  "sideEffects": ["**/*.css", "**/*.scss", "./src/polyfills.js"]
}
```

Glob patterns work. This is the most common configuration in component libraries that bundle styles alongside components.

---

### Pitfall 4 — Inspecting non-minified output and concluding tree-shaking is broken

**Symptom:** You build with `optimization.minimize: false` for debugging, search the output for a function you expect to be dead, and find it still there with `/* unused harmony export */` comments.

**Why it happens:** The comment is webpack's signal to Terser. Without the minifier, the code is annotated but not deleted. The two-step process (mark then delete) requires both steps.

**Fix:** Either trust that minification will finish the job in your real production build, or build with `minimize: true` when auditing for dead code. The presence of `/* unused harmony export */` in a non-minified build is actually *correct behavior* — it proves webpack is marking the dead code successfully.

---

### Pitfall 5 — Library ships only CJS, no ESM build

**Symptom:** A dependency's dead exports always survive regardless of your config.

**Why it happens:** The library was published before ESM became standard, or the author only ships a CJS build (`"main": "dist/index.js"` in their `package.json` with no `"module"` or `"exports"` field pointing to an ESM build).

**Diagnosis:** Check the library's `package.json` for a `"module"` or `"exports"` field that points to `.mjs` or ESM files. If only `"main"` exists and the file uses `require`/`module.exports`, the library is CJS-only.

**Fix options:**
- Find an alternative library that ships ESM.
- Use path imports to specific files if the library ships them.
- Accept the dead-code overhead for that dependency.
- Open an issue or PR with the library to add an ESM build.

Modern libraries ship a dual build: a CJS build for Node.js and an ESM build for bundlers, distinguished by the `"exports"` field:

```json
{
  "exports": {
    ".": {
      "import": "./dist/index.mjs",
      "require": "./dist/index.cjs"
    }
  }
}
```

Webpack resolves the `"import"` condition when bundling ESM, enabling tree-shaking. Verify this pattern when evaluating new dependencies.

---

### Pitfall 6 — Dynamic imports inside a shaken module

**Symptom:** You expect a function to be dead, but it survives because it contains a dynamic `import()` that webpack cannot analyze.

**Why it happens:** Dynamic `import()` creates a new chunk (see L06). If a dead export contains a dynamic import, webpack is conservative — it may preserve the export to be safe, because the dynamic import might have side effects depending on context.

**Fix:** Keep dynamic imports at the call site (where code is actually executed), not inside utility functions that might be statically unused. If you have a utility like:

```js
export async function loadHeavyFeature() {
  const module = await import('./heavy');
  return module.run();
}
```

This is fine as long as `loadHeavyFeature` itself is either used or successfully shaken. The dynamic import only executes if the function is called.

---

## Terms Used

**Tree-shaking**
The process of statically analyzing import/export relationships across the module graph and removing exports that are never consumed. The term comes from the mental image of shaking a dependency tree until dead leaves fall off.

**Static ESM**
ECMAScript Modules with `import`/`export` syntax whose bindings are determined at parse time, without executing the code. Contrasted with dynamic CommonJS `require()` calls.

**usedExports**
A webpack optimization option (`optimization.usedExports: true`, enabled by default in `mode: 'production'`) that annotates each module's exports with whether they are referenced in the bundle. This is the first step; the minifier performs the actual deletion.

**Terser**
The JavaScript minifier webpack uses by default in production mode. It reads webpack's `/* unused harmony export */` annotations and removes the corresponding dead code during the minification pass.

**sideEffects**
A `package.json` field that is a contract from the module author to bundlers. `false` means no file in the package has side effects — bundlers may drop any file whose exports are unused. An array lists specific files or globs that *do* have side effects and must not be dropped.

**Side effect (in module terms)**
Any observable behavior that occurs when a module is imported, regardless of whether any of its exports are used. Examples: registering globals, patching prototypes, injecting CSS, logging to the console on load.

**Barrel file (re-export barrel)**
An `index.js` that consolidates and re-exports from many sub-modules. Convenient for consumers (`import { x, y } from 'library'`) but can obstruct tree-shaking if the `sideEffects` contract is not declared.

**usedExports annotation**
The comment `/* unused harmony export functionName */` that webpack inserts into intermediate output to mark a dead export for the minifier. Visible in non-minified production builds; absent (along with the dead code) in minified builds.

**Scope hoisting (module concatenation)**
A related optimization (`optimization.concatenateModules`, enabled in production) that merges ESM modules into a single scope to reduce function call overhead and improve minification. Scope hoisting works best when all modules in a chain are ESM and have `sideEffects: false`.

**`modules: false` (Babel)**
The `@babel/preset-env` option that instructs Babel to leave ESM `import`/`export` syntax untouched, delegating module transformation to the bundler. Required for webpack tree-shaking to work when Babel is in the pipeline.

**Dual CJS/ESM package**
A library that ships two builds — one in CommonJS format (for Node.js tooling) and one in ESM format (for bundlers that can tree-shake it) — distinguished via the `"exports"` field in `package.json`.

---

## Going Deeper

Tree-shaking is fundamentally about information: giving webpack enough static, provable information to make safe eliminations. The next rung of the ladder takes a different angle on the same build graph — instead of asking "what can I drop?", it asks "what must I re-build, and what can I reuse?"

**To study next:**

- **webpack's `exports` info API** — webpack exposes a programmatic API for inspecting which exports are used in a module. Useful for writing plugins that react to dead code.
- **`webpack-bundle-analyzer`** — visualize your output chunks as a treemap. Use this after configuring tree-shaking to confirm that suspected dead code is actually absent. Seeing is believing.
- **The `exports` field in `package.json`** — the modern standard for declaring both CJS and ESM entry points in a dual-build library. Understanding this is essential if you publish packages that others need to tree-shake.
- **Rollup's approach** — Rollup pioneered tree-shaking for libraries and remains the preferred bundler for library authors specifically because its graph analysis is more aggressive than webpack's for library use cases. Understanding the tradeoffs between the two tools sharpens your intuition for both.

**Bridge to L08 (Caching, Hashing, and Long-Term Cacheability):**
Once you know which code belongs in your bundle, the next question is how to serve it efficiently over time. L08 covers how webpack assigns content-based hashes to output files so that CDNs can cache bundles forever — and only bust that cache when the *content* actually changes. The graph you have been building in your head (entry → module → chunk → output file) gains a new dimension: the hash fingerprint that determines whether a browser re-downloads a file at all.
