# @babel/preset-env, Targets, and Browserslist
> **Compile only what you need**: declare your target environments and let preset-env include exactly the transforms those environments require — nothing more.

**Tier:** Intermediate  ·  **Lesson handle:** Configure preset-env against two different browserslist queries and diff the emitted output for the same source file, showing which transforms appear and disappear as targets change.

---

## Intuition

Imagine you are packing a suitcase for a trip. If you don't know where you're going, you pack everything — thick coats, swimwear, formal shoes, hiking boots. The bag is enormous. But the moment you know the destination, you can pack exactly the right clothes. Visiting a beach resort in July? Leave the coats at home.

That is precisely the job `@babel/preset-env` does. Before it existed, developers picked transforms by hand, usually erring on the side of including too many. The result: every project shipped ES5 output to every environment, even modern Chrome, which didn't need any of it. Babel was doing unnecessary work, the output was bigger than it needed to be, and perfectly capable browsers were being served a downgraded experience.

`@babel/preset-env` flips the model. Instead of "compile everything down," you declare a set of **target environments** — browsers, Node versions, or abstract environment names — and the preset consults a compatibility data table to figure out which JavaScript features those targets already understand natively. Only the features they can't handle get transformed. Features they already support pass through untouched.

The analogy extends further: the "destination" (your targets) can be expressed loosely or precisely. "Last 2 versions of any major browser" is a loose, always-evolving destination. "Chrome 58, Firefox 57, IE 11" is a precise, pinned one. Getting this declaration right is the core skill this lesson builds.

---

## What's actually happening

### The compatibility data table

`@babel/preset-env` does not contain hardcoded logic like "arrow functions need to be compiled for browsers older than X." Instead, it relies on a package called `@babel/compat-data`, which is generated from the [MDN browser compatibility data](https://developer.mozilla.org/en-US/docs/MDN/Writing_guidelines/Page_structures/Compatibility_tables) and the [kangax compatibility table](https://kangax.github.io/compat-table/es6/). This table maps every JavaScript syntax feature and built-in to the minimum browser and Node version that supports it natively.

When you run Babel with `@babel/preset-env`, the preset:

1. Resolves your targets into a concrete set of environment versions (e.g., Chrome 121, Firefox 122, Safari 17).
2. Looks up each of those versions in `@babel/compat-data`.
3. For each feature, asks: "Does every environment in my target set natively support this?" If yes, the corresponding transform is skipped. If any environment in the set lacks support, the transform is included.
4. Returns the minimal plugin list that satisfies all targets.

The critical word is **every**. If you target Chrome 121 and IE 11, and IE 11 lacks arrow function support, arrow functions will be transformed — even though Chrome 121 doesn't need it. The weakest link determines what gets compiled.

### How targets are specified — and the precedence chain

There are several places you can declare targets, and they are evaluated in a specific order of precedence:

**1. The `targets` option inside `@babel/preset-env` itself (highest precedence)**

```json
// babel.config.json
{
  "presets": [
    ["@babel/preset-env", {
      "targets": "> 0.5%, last 2 versions, Firefox ESR, not dead"
    }]
  ]
}
```

**2. A top-level `targets` key in `babel.config.json` (Babel 7.13+)**

```json
{
  "targets": "> 0.5%, last 2 versions, not dead",
  "presets": ["@babel/preset-env"]
}
```

When you use the top-level `targets` key, preset-env picks it up automatically and you do not need to repeat it inside the preset options.

**3. A `.browserslistrc` file in the project root**

```
# .browserslistrc
> 0.5%
last 2 versions
Firefox ESR
not dead
```

**4. A `browserslist` key in `package.json`**

```json
{
  "browserslist": ["> 0.5%", "last 2 versions", "Firefox ESR", "not dead"]
}
```

Options 3 and 4 are shared across the entire toolchain. Autoprefixer, PostCSS, ESLint's browser environment, and other tools all read from the same source. This is the most common real-world setup: one canonical declaration, all tools in sync.

**Precedence rule:** If `targets` is set inside the preset options or at the top-level Babel config, Babel uses it directly and does **not** consult the browserslist config files. If neither is set, Babel falls back to browserslist resolution. The practical implication: if you have a `.browserslistrc` but also set `targets` in your Babel config, the file is ignored for Babel's purposes — which can cause surprising drift between what Babel compiles and what other tools target.

### What a browserslist query actually means

A browserslist query is a declarative filter over a population of browser versions, evaluated against real-world usage statistics (sourced from caniuse.com's usage data). The query language has four basic classes of selectors:

- **Usage-based**: `> 0.5%` — browsers with more than 0.5% global usage share
- **Recency-based**: `last 2 versions` — the last 2 releases of each major browser
- **Named**: `Firefox ESR`, `IE 11`, `node 18` — specific named versions or release channels
- **Status-based**: `not dead` — exclude browsers with no official support or updates in the last 24 months

Queries compose with implicit AND for lines and explicit `not` negation. You can verify exactly which versions a query resolves to by running:

```bash
npx browserslist "> 0.5%, last 2 versions, not dead"
```

This outputs the concrete version list. Run this before assuming your query does what you think it does — the resolved set changes over time as new browser versions are released and old ones drop below usage thresholds.

### Targeting Node

For server-side code, you often want to target Node rather than browsers. The `targets` option accepts a `node` key:

```json
{
  "presets": [
    ["@babel/preset-env", {
      "targets": { "node": "current" }
    }]
  ]
}
```

`"current"` means "the Node version running this Babel process right now." This is extremely useful in test suites run with Jest or similar: you want to use whatever Node version your CI has without maintaining a separate config. The result is typically very few transforms, since recent Node versions support almost all modern syntax natively.

You can also pin a specific version: `{ "node": "18" }` or `{ "node": "20.5" }`.

### The `esmodules` target shortcut

```json
{
  "presets": [
    ["@babel/preset-env", {
      "targets": { "esmodules": true }
    }]
  ]
}
```

Setting `esmodules: true` targets browsers that support ES modules natively (the `<script type="module">` boundary). This is a useful shortcut when you know your output will only be loaded as ES modules in modern browsers — it allows significantly less transformation, since module-supporting browsers also support most ES2015+ syntax.

This target is commonly used in a **differential serving** setup: build two bundles, one for modern browsers (`esmodules: true`) and one for legacy browsers. Serve the right one based on the client. We won't cover differential serving in detail here, but understanding `esmodules` is the entry point to that pattern.

### How tightening vs. loosening targets changes output

The mental model to build is directional:

- **Looser targets** (more diverse browser versions, older minimums) → more transforms → larger output → broader compatibility
- **Tighter targets** (fewer, newer browser versions) → fewer transforms → smaller output → narrower compatibility

"Loose" and "tight" don't refer to syntax — they refer to how demanding or lenient you are about which browsers must be supported.

---

## The workflow (copy this)

This walkthrough has you compile the same source file against two very different target sets, inspect the output, then verify the query resolution with the browserslist CLI.

### Step 0: Prerequisites

You need Node installed. All package installs are local to a scratch directory.

```bash
mkdir babel-targets-demo && cd babel-targets-demo
npm init -y
npm install --save-dev @babel/core @babel/cli @babel/preset-env browserslist
```

### Step 1: Write a source file that exercises several transforms

Create `src/app.js`:

```js
// src/app.js

// Arrow functions (ES2015)
const double = x => x * 2;

// Rest parameters (ES2015)
function sum(...args) {
  return args.reduce((a, b) => a + b, 0);
}

// Object shorthand + computed property names (ES2015)
const key = 'name';
const person = { [key]: 'Ada', greet() { return `Hello, ${this.name}`; } };

// Destructuring (ES2015)
const { name, ...rest } = person;

// Optional chaining (ES2020)
const street = person?.address?.street;

// Nullish coalescing (ES2020)
const display = name ?? 'Anonymous';

// Async/await (ES2017)
async function fetchData(url) {
  const response = await fetch(url);
  return response.json();
}

export { double, sum, person, street, display, fetchData };
```

This file deliberately uses syntax from several ES versions so you can see which transforms appear and disappear.

### Step 2: Create a config for the modern (tight) target set

Create `babel.modern.config.json`:

```json
{
  "presets": [
    ["@babel/preset-env", {
      "targets": "last 2 Chrome versions, last 2 Firefox versions, last 2 Safari versions",
      "modules": false
    }]
  ]
}
```

`"modules": false` tells preset-env not to transform ES module syntax (`import`/`export`) — we want to see the syntax transforms, not module wrapping.

### Step 3: Create a config for the legacy (loose) target set

Create `babel.legacy.config.json`:

```json
{
  "presets": [
    ["@babel/preset-env", {
      "targets": "> 0.5%, last 2 versions, IE 11",
      "modules": false
    }]
  ]
}
```

Including IE 11 forces the legacy set to cover a browser that supports almost nothing from ES2015+.

### Step 4: Compile against both targets

```bash
npx babel src/app.js --config-file ./babel.modern.config.json --out-file dist/app.modern.js
npx babel src/app.js --config-file ./babel.legacy.config.json --out-file dist/app.legacy.js
```

### Step 5: Diff the outputs

```bash
diff dist/app.modern.js dist/app.legacy.js
```

Or open both files side-by-side in your editor.

### Step 6: Verify query resolution with the browserslist CLI

```bash
npx browserslist "last 2 Chrome versions, last 2 Firefox versions, last 2 Safari versions"
npx browserslist "> 0.5%, last 2 versions, IE 11"
```

Read through the version lists. Every entry is an environment Babel must serve. Notice how the legacy list includes IE 11, older Edge versions, and older mobile browsers that the modern list excludes entirely.

---

## Produce the artifact

After running the steps above, your `dist/` folder should contain two files. Here is an annotated sketch of what to look for (your exact output will depend on the package versions installed when you run this):

**`dist/app.modern.js` — tight targets**

```js
// Arrow functions: likely KEPT (modern browsers support them)
const double = x => x * 2;

// Rest params: likely KEPT
function sum(...args) {
  return args.reduce((a, b) => a + b, 0);
}

// Object shorthand + computed properties: likely KEPT
const key = 'name';
const person = { [key]: 'Ada', greet() { return `Hello, ${this.name}`; } };

// Destructuring: likely KEPT
const { name, ...rest } = person;

// Optional chaining: likely KEPT (modern browsers support ES2020)
const street = person?.address?.street;

// Nullish coalescing: likely KEPT
const display = name ?? 'Anonymous';

// Async/await: likely KEPT
async function fetchData(url) {
  const response = await fetch(url);
  return response.json();
}

export { double, sum, person, street, display, fetchData };
```

In a modern-only target, the file passes through almost unchanged. Babel is doing very little work because your targets already understand the source.

**`dist/app.legacy.js` — loose targets (IE 11 included)**

```js
"use strict";

// Arrow functions: TRANSFORMED to function expressions
var double = function double(x) { return x * 2; };

// Rest params: TRANSFORMED
function sum() {
  for (var _len = arguments.length, args = new Array(_len), _key = 0; _key < _len; _key++) {
    args[_key] = arguments[_key];
  }
  return args.reduce(function(a, b) { return a + b; }, 0);
}

// Template literal: TRANSFORMED to string concatenation
// Computed property: TRANSFORMED with helper
// Object shorthand methods: TRANSFORMED

// Destructuring: TRANSFORMED with variable assignments
var _person = person, name = _person.name, rest = _objectWithoutProperties(_person, ["name"]);

// Optional chaining: TRANSFORMED to ternary/null checks
var street = (_person$address = person.address) === null || _person$address === void 0
  ? void 0 : _person$address.street;

// Nullish coalescing: TRANSFORMED to logical OR with null check
var display = name !== null && name !== void 0 ? name : 'Anonymous';

// Async/await: TRANSFORMED to regenerator-based state machine
// (requires regenerator-runtime polyfill at runtime)
function fetchData(_x) { return _fetchData.apply(this, arguments); }
function _fetchData(_x) {
  return _asyncToGenerator(function*() { /* ... regenerator state machine ... */ })
    .apply(this, arguments);
}
```

The legacy output is substantially longer — more variables, helper function calls (`_objectWithoutProperties`, `_asyncToGenerator`), and the `"use strict"` directive added at the top. This is the concrete cost of supporting old environments.

**What to note in the diff:**

- Syntax that modern browsers support natively (optional chaining, nullish coalescing, arrow functions) passes through in the modern build but gets desugared in the legacy build.
- Async/await is especially dramatic: the legacy transform produces a regenerator-based state machine that requires a separate runtime (`regenerator-runtime`).
- The legacy build is significantly more bytes, and the added code also runs slower because it uses `arguments` objects and generator infrastructure instead of native async.

### Add a `.browserslistrc` and observe the override

Now create a `.browserslistrc` file at the project root:

```
last 2 versions
not dead
```

Then create a `babel.config.json` (no explicit targets):

```json
{
  "presets": [
    ["@babel/preset-env", { "modules": false }]
  ]
}
```

Run:

```bash
npx babel src/app.js --out-file dist/app.browserslistrc.js
npx browserslist
```

Babel picks up the `.browserslistrc` automatically. The second command (no arguments) shows you exactly which versions Babel is targeting. Compare `dist/app.browserslistrc.js` to both earlier outputs — it should land somewhere in between, since `last 2 versions` without IE 11 is a modern-leaning but not ultra-modern set.

---

## Pitfalls

### Pitfall 1: Not knowing what your query actually resolves to

**Mistake:** Writing `last 2 versions` and assuming it means "modern browsers only."

**Reality:** `last 2 versions` includes the last 2 versions of every browser tracked by caniuse — including browsers with tiny market share, older mobile browsers, and browsers you may not have tested.

**Fix:** Always run `npx browserslist "your query here"` and read the full version list. If you see something unexpected (e.g., an old Samsung Internet version), decide whether you actually need to support it.

### Pitfall 2: Forgetting that targets control syntax transforms only, not polyfills

**Mistake:** Setting tight targets and assuming your code will therefore work in old browsers.

**Reality:** `@babel/preset-env`'s transforms handle syntax (things the parser chokes on). New built-ins — `Promise`, `Array.prototype.flatMap`, `Object.assign`, `fetch` — are not syntax; they are runtime values. They require polyfills, not transforms. Even if preset-env transforms all your syntax, a call to `Promise.allSettled()` will throw a `TypeError` in IE 11 because IE 11 doesn't have `Promise.allSettled` anywhere.

**Fix:** Use the `useBuiltIns` option (covered in L06) to also inject polyfills based on your targets. But understand this is a separate concern from syntax transforms.

### Pitfall 3: Conflicting target declarations

**Mistake:** Having a `.browserslistrc` for one set of environments and a `targets` option in the Babel config for a different set.

**Reality:** The `targets` option (or top-level `targets` in Babel config) takes precedence over `.browserslistrc`. If they disagree, other tools like Autoprefixer will use the `.browserslistrc` set while Babel uses its own — now you have two different browser targets in one project, which is confusing and error-prone.

**Fix:** Use a single source of truth. Put your target declaration in `.browserslistrc` or `package.json browserslist`, and do not set `targets` in the Babel config. All tools will then share the same target set.

### Pitfall 4: Using `"targets": {}` (empty object) thinking it means "no targets needed"

**Mistake:** Setting `targets: {}` and assuming Babel will figure out a sensible default.

**Reality:** An empty targets object means "no environments to support" — Babel interprets this as "compile everything." The output is maximally downleveled ES5, equivalent to having no targets at all. This is almost never what you want from a modern project.

**Fix:** Explicitly declare your targets. If you really want ES5 output everywhere, write that intentionally: `{ "ie": "11" }` or a browserslist query that includes old IE.

### Pitfall 5: Assuming `"node": "current"` is safe in production builds

**Mistake:** Using `targets: { node: "current" }` in your production Babel config.

**Reality:** `"current"` resolves to whichever Node version runs the Babel build process — typically your dev machine or CI container. If your production servers run a different Node version (older), the emitted code may use syntax that production Node doesn't support.

**Fix:** Pin a specific Node version that matches your production environment: `{ "node": "18" }`. Use `"current"` only in test-runner configs where Babel runs and executes code in the same environment.

### Pitfall 6: Setting targets too loosely and ignoring bundle size

**Mistake:** Including `IE 11` in targets because "some enterprise users might still use it" without measuring how many.

**Reality:** IE 11 forces an enormous number of transforms — arrow functions, template literals, destructuring, rest/spread, async/await (via regenerator), optional chaining, nullish coalescing, and more. The resulting bundle can be two to three times larger than the ES2015+ equivalent, and the regenerator runtime for async/await is alone several kilobytes. Modern browsers pay the cost for IE 11 compatibility they don't need.

**Fix:** Measure actual IE 11 usage in your analytics. If it's below your acceptable threshold, drop it. If you must support it, consider differential serving: a modern bundle for capable browsers, a legacy bundle for the rest.

### Pitfall 7: Forgetting `modules: false` when using a bundler

**Mistake:** Letting preset-env transform ES modules to CommonJS (`require`/`exports`) when your output will be processed by Webpack or Rollup.

**Reality:** Bundlers like Webpack and Rollup understand ES modules natively and use the static `import`/`export` graph for tree-shaking. If Babel converts them to CommonJS first, the bundler sees CommonJS and cannot tree-shake — you may end up including dead code in your final bundle.

**Fix:** Set `"modules": false` in preset-env when your code will be consumed by a bundler. Let the bundler handle module resolution and format transformation.

---

## Terms used

**`@babel/preset-env`**
The official Babel preset that selects transforms based on declared target environments rather than requiring you to list individual plugins.

**`@babel/compat-data`**
The package that ships the compatibility table mapping JavaScript features to minimum browser/Node versions that support them natively. preset-env consults this table to decide which transforms to include.

**browserslist**
A standard for declaring browser targets as queries. The browserslist package resolves queries to concrete version lists. Adopted by Babel, Autoprefixer, PostCSS, ESLint, and others as a shared target format.

**browserslist query**
A string expression (or array of expressions) describing a set of browsers using selectors like `last 2 versions`, `> 0.5%`, `not dead`, or specific names like `IE 11`.

**`.browserslistrc`**
A config file at the project root that browserslist tools read by default. Serves as a single source of truth for all tools in the project.

**`targets` option**
The preset-env (or top-level Babel config) option that specifies target environments directly. When set, it takes precedence over any browserslist config files.

**`modules` option**
A preset-env option controlling whether ES module syntax (`import`/`export`) is transformed. Set to `false` when a downstream bundler will handle modules. Other values include `"commonjs"`, `"amd"`, `"umd"`, `"systemjs"`, and `"auto"`.

**`esmodules` target**
A shorthand target (`targets: { esmodules: true }`) that selects browsers supporting native ES modules. Produces minimal output, since module-supporting browsers also support most ES2015+ syntax.

**`"node": "current"`**
A target shorthand meaning "the Node version executing the Babel build right now." Safe for test configs; use a pinned version for production.

**compat-data query**
The internal lookup preset-env performs against `@babel/compat-data` to determine which plugins to include for a given target set.

**differential serving**
A deployment strategy that builds two bundles — one for modern browsers (fewer transforms, smaller) and one for legacy browsers (more transforms, larger) — and serves each client the appropriate bundle.

**`"use strict"` injection**
A side effect of certain transforms: when Babel converts ES modules or applies certain ES2015+ transforms to CommonJS output, it adds `"use strict"` at the top of the emitted file.

**regenerator runtime**
A runtime library required when async/await is transformed for environments that don't support it natively. The transform alone is not sufficient — the runtime must be present in the bundle or loaded globally.

---

## Going deeper

### Verify your understanding

After completing the artifact exercise, try these extensions:

1. **Add a single old mobile browser to your modern query** — e.g., `last 2 Chrome versions, last 2 Firefox versions, last 2 Safari versions, Samsung Internet 15`. Run `npx browserslist` to see the new addition, then recompile and look for any new transforms that appeared. This gives you intuition for how one weak-link target drags in transforms.

2. **Try `node: "current"` vs. `node: "18"`** — compile `src/app.js` against each and compare. On a modern Node installation, `"current"` may leave async/await untouched; `node: "18"` should behave similarly, but verify by checking the Node 18 release notes on what ES features were supported.

3. **Use the `debug` option** — add `"debug": true` to your preset-env config and recompile. Babel will log to the console which plugins were included for which targets. This is invaluable for diagnosing unexpected output.

```json
["@babel/preset-env", {
  "targets": "last 2 versions, IE 11",
  "modules": false,
  "debug": true
}]
```

4. **Deliberately drop IE 11 and measure** — compile once with IE 11, once without. Count the lines, or run `wc -c` on both output files to see the byte difference. Put a number to what IE 11 support costs.

### What you have now vs. what's still missing

At this point you can control syntax output with surgical precision. But there is a gap: even with perfectly targeted transforms, calls to built-ins your old target doesn't have (`Promise`, `fetch`, `Array.from`, `Object.entries`) will fail at runtime. Syntax compilation and runtime polyfilling are two separate problems — and combining them without care leads to either bloated bundles or subtle runtime failures.

**The next rung (L06)** addresses exactly this: polyfills, `core-js`, the `useBuiltIns` option, and why the distinction between syntax transforms and runtime polyfills is the single most clarifying concept in the entire Babel ecosystem. Once you understand L06, you will be able to look at any "I transpiled but it still breaks" bug and immediately diagnose whether it is a syntax problem (preset-env's territory) or a runtime problem (polyfill's territory).
