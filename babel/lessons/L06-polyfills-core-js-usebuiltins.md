# Polyfills: core-js, useBuiltIns, and the Syntax/Runtime Split

> **Transpiling syntax is only half the job**: new built-ins need runtime implementations that Babel injects from core-js — not from thin air.

**Tier:** Intermediate  ·  **Lesson handle:** For one source file using a Promise and Array.prototype.includes, produce three builds: `useBuiltIns:'entry'`, `useBuiltIns:'usage'`, and a `transform-runtime`-based build; diff what gets imported in each and write up which you'd choose for an app versus a published library, and why global pollution decides it.

---

## Intuition

Imagine you're moving into an old apartment. The building was rewired last year, so every outlet is in the right place and accepts modern three-prong plugs — great, the wiring is "transpiled." But when you plug in your dishwasher, nothing happens. The wiring is fine; the water line doesn't exist. No amount of rewiring installs plumbing.

That's the syntax/runtime split in one sentence: **Babel is the electrician, not the plumber.**

When you write `async/await`, Babel rewires that into a `Promise`-based state machine — but it assumes a `Promise` already exists in the environment. When you call `[1, 2, 3].includes(2)`, Babel does not touch that expression at all, because it's syntactically valid in any version of JavaScript. The question is whether `Array.prototype.includes` is defined at runtime in the browser your user is running.

Old browsers don't have `Promise`. They don't have `Array.prototype.includes`. They don't have `Map`, `Set`, `WeakRef`, `queueMicrotask`, `structuredClone`, or dozens of other things that newer code takes for granted. Babel — on its own, with zero polyfill configuration — does nothing about any of this. You transpile, you ship, it crashes in IE or an old Safari, and you're confused because you thought Babel handled it.

The answer is polyfills: JavaScript files that run before your code and implement missing features by patching the global environment. The leading polyfill library for this purpose is **core-js**. Babel doesn't write polyfills; it knows how to inject imports to core-js at the right spots, based on your target environments.

That injection is controlled by a single option in `@babel/preset-env`: `useBuiltIns`. Understanding the three values of that option — `false`, `'entry'`, and `'usage'` — and knowing when each one is appropriate, is the entire skill this lesson builds.

There's a second complication: **global pollution**. Classic polyfills work by modifying `Array.prototype`, `Promise`, `window.fetch`, and so on — they reach into the global environment and add or replace things. For an application you fully control, that's fine. For a library you publish to npm, it's a serious problem: your polyfill might silently override a version the consuming app deliberately chose, or conflict with another library's polyfill. Libraries need a different approach. That approach is `@babel/plugin-transform-runtime`, which replaces globals with local imports that never touch the outside world.

Let's make all of this precise.

---

## What's Actually Happening

### The two kinds of "new" in JavaScript

Every JavaScript feature you might want to use in older environments falls into one of two buckets:

**Syntax** — things the parser either understands or rejects. Arrow functions, optional chaining (`?.`), destructuring, `async/await`, class fields, nullish coalescing (`??`). If the parser doesn't understand them, it throws a `SyntaxError` before any code runs. Babel fixes these by rewriting the syntax into equivalent older forms. After the transform, the emitted code uses only syntax the old parser accepts.

**Built-ins (runtime APIs)** — things that are syntactically valid JavaScript in any version, but whose runtime implementation may or may not exist in a given environment. `Promise`, `Map`, `Set`, `Symbol`, `Array.from`, `Array.prototype.includes`, `Object.assign`, `String.prototype.padStart`, `globalThis`, and so on. Old environments don't reject these with a `SyntaxError`; they just produce `undefined` or throw a `TypeError` at runtime when you try to use them. Babel does not fix these — that's not what it does.

Polyfills fix these. They are just JavaScript: check whether the feature exists, and if not, implement it.

```js
// A hand-rolled polyfill, just to show the concept:
if (!Array.prototype.includes) {
  Array.prototype.includes = function(value) {
    return this.indexOf(value) !== -1;
  };
}
```

core-js is a comprehensive, carefully-maintained library of exactly these implementations, covering essentially every built-in added to the spec in recent years, with correct edge-case behavior.

### core-js is the polyfill; Babel is the injector

This distinction matters. Babel doesn't implement `Promise`. core-js does. Babel's job — when configured to do so — is to figure out which core-js modules your code needs and to insert the appropriate `import` or `require` statements so those implementations are loaded.

There are two versions of core-js in common use (core-js 2 and core-js 3). Version 3 covers far more of the modern spec and is what you should use for any new project. When you configure Babel, you specify `corejs: 3` (or a more specific version like `corejs: { version: 3, proposals: true }`) so that Babel knows which modules exist in the installed package and injects the right paths. Pinning the corejs version in your Babel config is not optional — if the version in your config doesn't match the package you installed, you'll get runtime errors about missing modules or silently miss polyfills.

### useBuiltIns: the three modes

#### `useBuiltIns: false` (the default)

Babel does nothing about polyfills. Zero imports are injected. This is correct when: you're handling polyfills entirely outside of Babel (e.g., loading a CDN polyfill bundle unconditionally), or you've already decided you don't need them, or you're writing a library and managing this separately.

Most people who "thought Babel was handling it" were implicitly using this mode without realizing it.

#### `useBuiltIns: 'entry'`

You place exactly one import at the top of your application entry point:

```js
import 'core-js/stable';
```

Babel's transform replaces that single import with a precise list of imports — one per needed core-js module — based on your browserslist targets. Instead of loading all of core-js, you load only the subset your targets actually require.

For example, if your target is "last 2 Chrome versions", Chrome already has `Promise` and `Map`, so those modules won't be included. If your target includes IE 11, they will.

Key properties of `entry` mode:
- The replacement happens once, at the location of your import statement.
- Every polyfill your targets might need is included, regardless of whether your code actually uses it. This is intentional: it makes the polyfill set predictable and complete for the environment.
- You must actually write that import statement in your entry file. If you forget it, Babel has nothing to replace and no polyfills are injected.
- It can produce a larger bundle than `usage` because it includes things your code doesn't use — but it's maximally safe.

#### `useBuiltIns: 'usage'`

Babel analyzes each file as it transforms it and injects only the polyfills that file actually uses. No manual import statement required in your code.

For a file that contains:

```js
const p = new Promise((resolve) => resolve(42));
const found = [1, 2, 3].includes(2);
```

Babel (targeting IE 11) would inject something like:

```js
import "core-js/modules/es.promise.js";
import "core-js/modules/es.array.includes.js";
```

at the top of that file, automatically, before the rest of the code.

Key properties of `usage` mode:
- Minimal bundle: only polyfills actually referenced in your code are included.
- Automatic: no manual import to maintain.
- Analysis is static: Babel looks at what you wrote, not what executes at runtime. If you call a utility function from a third-party library that internally uses `Map`, and your code never says `Map`, Babel won't polyfill `Map` for that. This is the primary risk of `usage` mode — it's excellent for your own code, but third-party packages may assume features exist that your targets don't have.
- You can partially mitigate the third-party risk by including `node_modules` in Babel's transform scope, though this significantly increases build time.

### Pinning the core-js version

Your Babel config must declare which version of core-js you have installed:

```js
// babel.config.js
module.exports = {
  presets: [
    [
      '@babel/preset-env',
      {
        targets: '> 0.25%, not dead',
        useBuiltIns: 'usage',
        corejs: 3,   // must match your installed package
      }
    ]
  ]
};
```

If you specify `corejs: 3` but haven't run `npm install core-js@3`, you'll get module-not-found errors at runtime. If you specify `corejs: 2` but installed version 3, you'll get the wrong import paths. Always verify both sides match.

### The global pollution problem

Every polyfill strategy described so far — whether `entry` or `usage` — works by modifying global objects. `Array.prototype.includes` is added to `Array.prototype`. `Promise` is added to `globalThis`. This is called **global patching** or **monkey-patching**.

For an application (a website, a web app, a CLI tool you control end-to-end), this is completely acceptable. You own the entire runtime, you can decide what's in it, and there's no one above you to conflict with.

For a **library** you publish to npm, it's a serious problem:

1. **Version conflicts.** Your polyfill may implement `Promise` differently than the version the app author chose. Whichever loads last wins, silently.
2. **Hidden side effects.** Consumers who import your library don't expect their global environment to be modified as a side effect. It's surprising and hard to debug.
3. **Bundler deduplication failures.** When two packages each patch `Array.prototype.includes`, deduplication can't help — both run.

The npm ecosystem norm is: **published libraries must not patch globals**. If your library needs a polyfill, consumers should control how and when it loads.

### @babel/plugin-transform-runtime: the library answer

`@babel/plugin-transform-runtime` solves both the global pollution problem and a secondary problem: Babel helper code duplication.

When Babel transforms classes, `async/await`, generators, and other complex syntax, it emits helper functions — small runtime utilities with names like `_classCallCheck`, `_asyncToGenerator`, `_objectSpread`. Without `transform-runtime`, a copy of each helper is inlined into every file that needs it. In a large project, this adds up to significant duplication.

`transform-runtime` replaces each inlined helper with an import from `@babel/runtime`:

```js
// Without transform-runtime — inlined in every file:
function _classCallCheck(instance, Constructor) { ... }

// With transform-runtime — imported once, shared:
var _classCallCheck = require("@babel/runtime/helpers/classCallCheck");
```

That's the helper-deduplication benefit. But it also handles polyfills.

When you configure `transform-runtime` with `corejs: 3`, it replaces usages of global built-ins with imports from `@babel/runtime-corejs3`:

```js
// Your source:
const p = new Promise((resolve) => resolve(42));

// After transform-runtime with corejs:3:
var _Promise = require("@babel/runtime-corejs3/core-js-stable/promise");
var p = new _Promise(function(resolve) { return resolve(42); });
```

The global `Promise` is never touched. The consumer's environment is never patched. Your library gets a working `Promise` implementation without inflicting it on anyone else.

The packages involved:
- `@babel/plugin-transform-runtime` — the Babel plugin (devDependency)
- `@babel/runtime` — the shared helpers (regular dependency, goes in your bundle)
- `@babel/runtime-corejs3` — helpers + non-global polyfill implementations (regular dependency, goes in your bundle)

Note that `@babel/runtime` and `@babel/runtime-corejs3` are runtime dependencies, not dev dependencies. They need to ship with your library or app because the transformed code imports from them.

### What core-js does NOT cover: fetch

A common misconception: people assume that if a browser API is "new," core-js polyfills it. core-js covers the **ECMAScript specification** — language built-ins like `Promise`, `Map`, `Set`, `Array.prototype.flat`, `Object.fromEntries`, `globalThis`. It does not cover Web APIs: `fetch`, `IntersectionObserver`, `ResizeObserver`, `CSS custom properties`, `WebRTC`, and so on. Those live in different polyfill packages (e.g., `whatwg-fetch` or `cross-fetch` for `fetch`). Don't expect Babel + core-js to make `fetch` available in IE 11 — you need a separate polyfill for that.

---

## The Workflow (copy this)

This workflow walks you through producing all three builds for a single source file and comparing their output.

**Prerequisites:** Node.js installed, a project directory, npm or yarn.

### Step 1: Set up the project

```bash
mkdir babel-polyfill-lab && cd babel-polyfill-lab
npm init -y
npm install --save-dev @babel/core @babel/cli @babel/preset-env
npm install --save-dev @babel/plugin-transform-runtime
npm install core-js@3
npm install @babel/runtime-corejs3
```

### Step 2: Write the source file

Create `src/index.js`:

```js
// src/index.js

// Built-in: Promise (not in IE 11, old Safari)
const p = new Promise((resolve) => {
  resolve(42);
});

// Built-in: Array.prototype.includes (not in IE 11)
const list = [1, 2, 3, 4];
const found = list.includes(3);

// Syntax: arrow functions (Babel will transform this)
const double = (x) => x * 2;

console.log(p, found, double(5));
```

This file exercises both dimensions: syntax (arrow functions) and runtime built-ins (Promise, .includes).

### Step 3: Configure browserslist targets

Create `.browserslistrc` at the project root:

```
IE 11
last 2 Chrome versions
last 2 Firefox versions
last 2 Safari versions
```

This is a deliberately wide target set. IE 11 lacks both `Promise` and `Array.prototype.includes`, so the polyfill injection will be visible.

### Step 4: Build 1 — useBuiltIns: 'entry'

Create `babel.entry.config.js`:

```js
module.exports = {
  presets: [
    [
      '@babel/preset-env',
      {
        useBuiltIns: 'entry',
        corejs: 3,
      }
    ]
  ]
};
```

Create your entry file with the import statement at the top. Modify `src/index.js` temporarily, or create `src/entry-index.js`:

```js
// src/entry-index.js
import 'core-js/stable';   // <-- Babel replaces this entire line

const p = new Promise((resolve) => {
  resolve(42);
});

const list = [1, 2, 3, 4];
const found = list.includes(3);

const double = (x) => x * 2;

console.log(p, found, double(5));
```

Run the build:

```bash
npx babel src/entry-index.js --config-file ./babel.entry.config.js --out-file dist/entry-build.js
```

Open `dist/entry-build.js`. At the top, you'll see a block of `require("core-js/modules/...")` calls — potentially dozens of them, covering every feature your targets lack, whether or not your code uses them. The `import 'core-js/stable'` line is gone, replaced by this explicit list.

### Step 5: Build 2 — useBuiltIns: 'usage'

Create `babel.usage.config.js`:

```js
module.exports = {
  presets: [
    [
      '@babel/preset-env',
      {
        useBuiltIns: 'usage',
        corejs: 3,
      }
    ]
  ]
};
```

Run the build on the original source (no manual import needed):

```bash
npx babel src/index.js --config-file ./babel.usage.config.js --out-file dist/usage-build.js
```

Open `dist/usage-build.js`. You'll see a much shorter import list at the top — likely just two entries:

```js
require("core-js/modules/es.promise.js");
require("core-js/modules/es.array.includes.js");
```

Only the two built-ins your code actually references. The arrow function was transformed syntactically but required no polyfill.

### Step 6: Build 3 — transform-runtime (library mode)

Create `babel.runtime.config.js`:

```js
module.exports = {
  presets: [
    [
      '@babel/preset-env',
      {
        // No useBuiltIns here — transform-runtime handles built-ins
      }
    ]
  ],
  plugins: [
    [
      '@babel/plugin-transform-runtime',
      {
        corejs: 3,
      }
    ]
  ]
};
```

Run the build:

```bash
npx babel src/index.js --config-file ./babel.runtime.config.js --out-file dist/runtime-build.js
```

Open `dist/runtime-build.js`. You'll see imports like:

```js
var _interopRequireDefault = require("@babel/runtime-corejs3/helpers/interopRequireDefault");
var _promise = _interopRequireDefault(require("@babel/runtime-corejs3/core-js-stable/promise"));
var _includes = _interopRequireDefault(require("@babel/runtime-corejs3/core-js-stable/instance/includes"));
```

Critically: no global patching. `Promise` is not installed on `globalThis`. `Array.prototype` is not touched. The polyfill implementations are imported as local variables and used locally in this file only.

### Step 7: Compare and decide

Make a simple comparison table in your notes:

| Mode | Import style | Scope of polyfills | Global patch? | Good for |
|------|-------------|-------------------|---------------|----------|
| `entry` | One import → replaced with full subset | Everything your targets need | Yes | Apps |
| `usage` | Auto-injected per file | Only what your code uses | Yes | Apps, fast iteration |
| `transform-runtime` | Local imports from @babel/runtime-corejs3 | Only what your code uses | No | Libraries |

---

## Produce the Artifact

Below is the complete working setup you should be able to reproduce from scratch. File tree:

```
babel-polyfill-lab/
  src/
    index.js          ← source with Promise + .includes + arrow fn
    entry-index.js    ← same, but with `import 'core-js/stable'` at top
  dist/
    entry-build.js    ← output: full target-subset polyfill list
    usage-build.js    ← output: minimal two-import polyfill list
    runtime-build.js  ← output: local imports, no global patching
  babel.entry.config.js
  babel.usage.config.js
  babel.runtime.config.js
  .browserslistrc
  package.json
```

**src/index.js** (the shared source for `usage` and `runtime` builds):

```js
const p = new Promise((resolve) => {
  resolve(42);
});

const list = [1, 2, 3, 4];
const found = list.includes(3);

const double = (x) => x * 2;

console.log(p, found, double(5));
```

**src/entry-index.js** (adds the entry import):

```js
import 'core-js/stable';

const p = new Promise((resolve) => {
  resolve(42);
});

const list = [1, 2, 3, 4];
const found = list.includes(3);

const double = (x) => x * 2;

console.log(p, found, double(5));
```

**babel.entry.config.js:**

```js
module.exports = {
  presets: [
    ['@babel/preset-env', { useBuiltIns: 'entry', corejs: 3 }]
  ]
};
```

**babel.usage.config.js:**

```js
module.exports = {
  presets: [
    ['@babel/preset-env', { useBuiltIns: 'usage', corejs: 3 }]
  ]
};
```

**babel.runtime.config.js:**

```js
module.exports = {
  presets: [
    ['@babel/preset-env', {}]
  ],
  plugins: [
    ['@babel/plugin-transform-runtime', { corejs: 3 }]
  ]
};
```

**.browserslistrc:**

```
IE 11
last 2 Chrome versions
last 2 Firefox versions
last 2 Safari versions
```

**Your written analysis (the actual deliverable):**

After running all three builds, write a short comparison — you're aiming for something like this structure:

```
Build 1 (entry): imported N polyfill modules. Includes X that my code
doesn't use. All globally patched.

Build 2 (usage): imported 2 polyfill modules — es.promise and
es.array.includes. Minimal and accurate for this file.

Build 3 (runtime): no global patches. Promise and includes are local
variables imported from @babel/runtime-corejs3.

Decision:
- App: I'd use `usage` for bundle size efficiency. `entry` is safer if
  I pull in third-party packages that use built-ins my analysis might miss.
- Library: I'd always use `transform-runtime` with corejs:3. Global
  pollution is a non-starter for a package that other people install.
  The extra @babel/runtime-corejs3 dependency is a reasonable tradeoff.
```

Completing this artifact — actually running the three builds and writing the comparison — is how you internalize the distinctions. Reading alone won't do it.

---

## Pitfalls

### Pitfall 1: Forgetting the `import 'core-js/stable'` in entry mode

**Symptom:** You set `useBuiltIns: 'entry'` and nothing changes in your output — no polyfill imports appear.

**Cause:** Babel replaces a specific import statement. If you don't write it, there's nothing to replace.

**Fix:** Add `import 'core-js/stable';` (for core-js 3) as the very first line of your application entry file. Do not add it to library files or every file — just the entry point.

### Pitfall 2: corejs version mismatch

**Symptom:** Build succeeds, but you get `Cannot find module 'core-js/modules/es.promise.js'` at runtime, or polyfills silently don't load.

**Cause:** `corejs: 3` in your Babel config but `core-js@2` installed, or vice versa. Babel generates import paths for the version you declared, not the version you installed.

**Fix:** `npm install core-js@3` and set `corejs: 3` in your config. Or pin to an exact sub-version if you need to: `corejs: { version: '3.30', proposals: false }`. Verify with `cat node_modules/core-js/package.json | grep '"version"'`.

### Pitfall 3: Using useBuiltIns in a library

**Symptom:** Users of your library report unexpected behavior in their app, or your library conflicts with their polyfill setup.

**Cause:** You used `useBuiltIns: 'usage'` or `useBuiltIns: 'entry'` in a library build. Both modes globally patch the environment. Your consumers did not consent to this.

**Fix:** Remove `useBuiltIns` from your library's Babel config. Add `@babel/plugin-transform-runtime` with `corejs: 3`. Add `@babel/runtime-corejs3` as a regular (not dev) dependency so it's available when consumers use your library.

### Pitfall 4: Thinking `usage` mode covers third-party packages

**Symptom:** Your code works in modern browsers but breaks in old ones in ways that trace to a library you're using, even though you have `useBuiltIns: 'usage'`.

**Cause:** `usage` analyzes only the files Babel processes. By default, `node_modules` is excluded from Babel's transform. If a third-party package calls `Array.prototype.flat()` internally and your target browser doesn't have it, `usage` won't inject that polyfill because Babel never analyzed that file.

**Fix (option A):** Switch to `useBuiltIns: 'entry'` so you get a complete polyfill set for your targets, regardless of which file uses what.

**Fix (option B):** Include `node_modules` in Babel's transform scope — but be aware this substantially increases build time and may break packages that aren't designed to be re-transformed.

**Fix (option C):** Manually import the specific missing polyfills at your entry point.

### Pitfall 5: fetch is not in core-js

**Symptom:** You've added core-js, your Promise and Map work fine, but `fetch` still throws in old browsers.

**Cause:** `fetch` is a Web API, not an ECMAScript built-in. core-js only covers the ECMAScript spec.

**Fix:** Add a separate `fetch` polyfill. `whatwg-fetch` and `cross-fetch` are common choices. Import it in your entry file alongside core-js.

### Pitfall 6: Using transform-runtime in an app and forgetting useBuiltIns

**Symptom:** You added `transform-runtime` to your app config (maybe for helper deduplication), but old browsers still break on built-ins.

**Cause:** `transform-runtime` and `useBuiltIns` serve different polyfill purposes and are not interchangeable in an app context. `transform-runtime` with `corejs` makes polyfills local — good for libraries. Apps want globals, and `useBuiltIns` is the lever for that.

**Fix for apps:** Use `useBuiltIns` for polyfill injection. You can still use `transform-runtime` without the `corejs` option for helper deduplication only:

```js
['@babel/plugin-transform-runtime', { corejs: false }]  // helpers only
```

### Pitfall 7: Forgetting @babel/runtime-corejs3 as a real dependency

**Symptom:** Works in development, breaks in production. Module not found errors referencing `@babel/runtime-corejs3`.

**Cause:** You added `@babel/runtime-corejs3` as a devDependency instead of a dependency.

**Fix:** `npm install @babel/runtime-corejs3` (not `--save-dev`). It's a runtime dependency — it must be available when your code executes, not just when it builds.

---

## Terms Used

**Polyfill** — A piece of JavaScript that implements a feature the current environment doesn't have, typically by patching global objects. A polyfill makes old code behave as if it were a newer environment.

**core-js** — The de facto standard polyfill library for ECMAScript built-ins. Provides implementations of `Promise`, `Map`, `Set`, `Array.prototype.flat`, and hundreds of other spec features. Does not cover Web APIs.

**built-in** — A value, function, or method that is part of the JavaScript language specification and expected to exist at runtime: `Promise`, `Map`, `Array.from`, `Object.assign`, `Symbol`, etc. Contrast with syntax, which is a grammatical feature of the language.

**syntax transform** — Babel's core capability: rewriting code that uses newer grammatical forms (arrow functions, destructuring, class fields) into equivalent older code. Does not polyfill runtime APIs.

**useBuiltIns: false** — Default. Babel injects no polyfills.

**useBuiltIns: 'entry'** — Babel replaces a single `import 'core-js/stable'` at the application entry point with the complete set of polyfill modules needed by the declared browserslist targets.

**useBuiltIns: 'usage'** — Babel analyzes each file and injects only the polyfill imports that file actually uses, based on declared targets.

**corejs** — The Babel config option that tells preset-env which version of the core-js package you have installed. Must match the installed version or imports will point to wrong paths.

**global patching / monkey-patching** — Modifying a globally-shared object (like `Array.prototype` or `globalThis.Promise`) to add or replace behavior. Fine for apps; problematic for libraries.

**@babel/plugin-transform-runtime** — A Babel plugin that replaces inlined helper functions with imports from `@babel/runtime`, and optionally replaces global built-in references with local imports from `@babel/runtime-corejs3`.

**@babel/runtime** — The package that supplies shared Babel helper implementations. A runtime (non-dev) dependency.

**@babel/runtime-corejs3** — Like `@babel/runtime` but includes non-global polyfill implementations for built-ins, used by `transform-runtime` when `corejs: 3` is set. A runtime dependency.

**helper deduplication** — The secondary benefit of `transform-runtime`: instead of inlining a copy of `_classCallCheck` in every file, a single import is used, reducing total bundle size.

**Web API** — Browser-provided APIs like `fetch`, `IntersectionObserver`, `localStorage`, `WebSocket`. Not part of the ECMAScript spec; not covered by core-js.

---

## Going Deeper

With the syntax/runtime split internalized and a working polyfill strategy for both apps and libraries, the next natural question is: what happens when you're not compiling plain JavaScript at all?

The two most common cases — JSX (React's XML-in-JS syntax) and TypeScript — both require Babel to handle syntax it didn't originally know about. JSX is transformed by Babel into function calls. TypeScript is handled by stripping types and ignoring them entirely. Each has its own preset, its own caveats, and a crucial design decision about how type checking integrates with (or rather, stays separate from) your Babel build.

**Lesson 7 — JSX and TypeScript Transforms** covers exactly this: how Babel ingests foreign syntax by erasing or rewriting it, why Babel will happily compile TypeScript without checking a single type, and how to wire a build where Babel compiles and `tsc` guards.

The single most important thing to remember as you cross that bridge: the absence of type errors in your Babel output tells you nothing about whether your TypeScript is correct. That's not a bug — it's a deliberate architectural choice. Lesson 7 explains why, and what to do about it.
