# Modules: CommonJS and ESM
> **Two module systems, one runtime**: Node ships with two incompatible but coexisting module formats — understand how Node chooses between them or you will lose hours to cryptic errors.

**Tier:** Beginner  ·  **Lesson handle:** Build a small library exposed through `package.json` `exports` that works when imported from both a CJS consumer and an ESM consumer, and explain one circular-dependency failure you deliberately triggered and fixed.

---

## Intuition

Think of a module system as a filing cabinet with strict rules about how you label and request folders.

The original cabinet — **CommonJS (CJS)** — was built by the Node community before JavaScript had any standard module syntax. You pull a drawer by calling `require('./drawer')`, and you stamp what you want to share onto `module.exports`. Everything is synchronous: the drawer is fully read before the next line of your code runs.

The newer cabinet — **ESM (ECMAScript Modules)** — is the format the JavaScript language specification standardized. You declare what you need with `import` and mark what you share with `export`. The key difference: the runtime reads the entire import graph *before* executing any code. It figures out who depends on whom — statically — and only then starts running things.

Both cabinets live in the same Node process, but they do not freely share keys, and that incompatibility is the source of most module-related confusion you will hit.

The mental model that makes everything else click:

> **CJS is synchronous and dynamic. ESM is asynchronous and static.**

CJS can `require()` anywhere — inside an `if`, inside a function, at runtime. ESM `import` declarations must be at the top level and are resolved before any code runs. That one structural difference cascades into every interop rule below.

---

## What's actually happening

### CommonJS: the original system

Under CJS, Node wraps your entire file in a function:

```js
(function(exports, require, module, __filename, __dirname) {
  // your code here
});
```

That wrapper is why `require`, `module`, `exports`, `__filename`, and `__dirname` appear to be globals in every CJS file — they are function parameters injected by Node. You were never in global scope; you were always in a module-local closure.

`require(specifier)` works like this:

1. Resolve the specifier to an absolute file path (algorithm below).
2. Check the **module cache** (`require.cache`). If already loaded, return the cached `module.exports` — no re-execution.
3. Create a new `Module` object, insert it into the cache (important: *before* execution), then execute the file.
4. Return `module.exports`.

Whatever you assign to `module.exports` is what the caller receives. The `exports` shorthand is just a reference to the same object — until you reassign `module.exports`, at which point `exports` and `module.exports` diverge and only `module.exports` matters.

```js
// math.cjs
exports.add = (a, b) => a + b;        // fine — mutating the shared object
module.exports = { add: (a, b) => a + b }; // also fine — full replacement
// BUT: exports.add = ...; module.exports = something_else; — exports.add is now lost
```

### ESM: the static graph

ESM uses a three-phase lifecycle:

1. **Construction** — Node recursively parses every `import` declaration, building the full dependency graph. No code runs. If a module is missing, Node throws here.
2. **Linking** — Node wires up the *live bindings*. Each `import { x } from './foo.js'` creates a read-only reference that points into `foo.js`'s export slot. Not a copy — a live pointer.
3. **Evaluation** — Code executes in depth-first order, leaves first.

The live-binding aspect is the most important behavioral difference from CJS. In CJS, `require()` returns a *snapshot* of `module.exports` at the moment of the call. In ESM, the imported binding reflects future mutations — if the exporting module later changes its exported value, your binding sees the new value.

```js
// counter.mjs
export let count = 0;
export function increment() { count++; }

// consumer.mjs
import { count, increment } from './counter.mjs';
console.log(count);   // 0
increment();
console.log(count);   // 1 — live binding, not a snapshot
```

> **Common misconception:** `import { count }` looks like destructuring, so learners assume it copies the value. It does not — it binds a live, read-only view of the exporting module's variable. Destructuring a `require()`d object in CJS, by contrast, *does* copy the value at that instant.

### How Node decides which system to use

```mermaid
flowchart TD
    A[Node loads a file] --> B{Extension?}
    B -->|.mjs| E[ESM]
    B -->|.cjs| C[CJS]
    B -->|.js| D{Nearest package.json<br/>has type: module?}
    D -->|yes| E
    D -->|no or type: commonjs| C
```

**The extension wins outright; `.js` defers to the nearest `package.json` `"type"` field.**

"Nearest `package.json`" means Node walks up from the file's directory until it finds one. A single repo can therefore mix packages — one subfolder with `"type": "module"`, another without — and Node respects each independently. (Recent Node versions can also sniff ESM syntax in ambiguous files, but don't rely on detection — be explicit.)

**Practical rule of thumb:** Use `.mjs`/`.cjs` when you need certainty regardless of `package.json` context. Use `"type": "module"` when you want your whole package to default to ESM.

### The resolution algorithm

When Node sees `require('./utils')` or `import './utils.js'`, it must find the actual file:

**For a relative or absolute path (`./`, `../`, `/`):**
1. Try the path as-is.
2. Try appending `.js`, `.json`, `.node` (CJS only — ESM requires explicit extensions).
3. Try treating it as a directory: look for `index.js` inside it, or check the directory's `package.json` `main` field (again, CJS only).

**For a bare specifier (e.g., `import 'lodash'`):**
1. Look in `node_modules` in the current directory.
2. Walk up to the parent directory and check its `node_modules`.
3. Continue until the filesystem root.

ESM enforces explicit file extensions for relative imports — `import './utils'` fails; you must write `import './utils.js'`. This trips up developers migrating from CJS.

### `package.json` fields: `main`, `exports`, and conditional exports

**`main`** is the legacy entry point — the file loaded when someone does `require('your-package')`. Still honored as a fallback, but it is the old way.

**`exports`** is the modern, precise replacement. It:
- Explicitly declares which paths in your package are public.
- Supports **conditional exports** — different files for different consumers.
- Makes everything not listed private — callers cannot reach internal files.

A dual CJS/ESM package uses `exports` like this:

```json
{
  "name": "my-lib",
  "exports": {
    ".": {
      "import": "./dist/index.mjs",
      "require": "./dist/index.cjs",
      "default": "./dist/index.cjs"
    },
    "./utils": {
      "import": "./dist/utils.mjs",
      "require": "./dist/utils.cjs"
    }
  }
}
```

When a CJS consumer does `require('my-lib')`, Node reads the `"require"` condition and loads `dist/index.cjs`. When an ESM consumer does `import 'my-lib'`, Node reads the `"import"` condition and loads `dist/index.mjs`. Same package, different files, zero consumer configuration.

**Subpath exports** (`"./utils"`) expose named subpaths while keeping everything else private — `import 'my-lib/internal/secret.js'` throws unless that path is listed.

### Interop: crossing the boundary

**ESM importing CJS:** Works. `import cjsThing from './legacy.cjs'` executes the CJS file and wraps its `module.exports` as the default export. Named exports are synthesized via static analysis of the CJS source, but the analysis is limited — dynamic export patterns yield only a `default` export you must destructure manually. Dynamic `import()` of CJS also works.

```js
// ESM consumer
import legacy from './legacy.cjs';         // works — module.exports becomes default
import { helper } from './legacy.cjs';    // may or may not work, depends on analysis
```

**CJS importing ESM:** Historically the hard wall. `require()` is synchronous, ESM loading is asynchronous, and older Node versions throw:

```
Error [ERR_REQUIRE_ESM]: require() of ES Module not supported.
```

The portable bridge is `import()` — dynamic import, which returns a Promise and works from CJS:

```js
// CJS consumer that needs an ESM module
async function loadEsm() {
  const { helper } = await import('./modern.mjs');
  return helper();
}
```

This forces the consuming code to be async, which ripples up the call stack — historically the main cost of ESM-only packages.

> **Common misconception:** "CJS can never `require()` an ESM module." Modern Node (v20.19+ / v22.12+) *does* support synchronous `require()` of ESM modules, as long as the ESM graph contains no top-level `await`. On older runtimes — or when the module uses top-level `await` — you still get `ERR_REQUIRE_ESM` and must use `import()`.

### Circular dependencies

A circular dependency happens when A imports B and B imports A (possibly through a chain). Both systems tolerate it; both can produce surprising results.

**CJS circles:** Because Node inserts a module into the cache *before* executing it, a circular require returns the partially-constructed `module.exports` — an empty object `{}` unless some exports were already assigned. Anything assigned later exists on the object, but consumers that destructured earlier captured stale values.

```mermaid
sequenceDiagram
    participant N as Node
    participant A as a.cjs
    participant B as b.cjs
    N->>A: execute a.cjs (cache: a = {})
    A->>B: require('./b.cjs')
    Note over B: b.cjs starts executing
    B->>A: require('./a.cjs')
    A-->>B: cached a.exports = {} (a not finished!)
    Note over B: a.value is undefined here
    B-->>A: b.exports = { value: 'B' }
    Note over A: a finishes, sets a.value = 'A' — too late for b
```

**In a CJS cycle, the second module gets whatever the first had exported at the moment of re-entry — often nothing.**

**ESM circles:** Live bindings are wired before evaluation, so circular imports are handled more gracefully in principle. But if module A *calls* an import from B while B is still initializing, the binding exists yet the value is uninitialized — a `ReferenceError` for `let`/`const` bindings, or `undefined` for hoisted cases.

The fix for both systems is the same design principle: **avoid the cycle**. Introduce a third module that both A and B import — a shared dependency that breaks the loop.

---

## The workflow (copy this)

Build the lesson artifact from scratch.

**Prerequisites:** Node installed (v18 or later recommended); `npm` available.

### 1. Create the project skeleton

```
mkdir dual-lib && cd dual-lib
npm init -y
mkdir src dist
```

### 2. Write the source module

Create `src/index.js` — pure logic, no module-system opinion yet:

```js
// src/index.js
function greet(name) {
  return `Hello, ${name}!`;
}

function shout(name) {
  return greet(name).toUpperCase();
}

module.exports = { greet, shout };
```

### 3. Create the CJS build

`src/index.js` already uses `module.exports`, so the CJS build is a straight copy:

```
cp src/index.js dist/index.cjs
```

### 4. Create the ESM build

Create `dist/index.mjs`:

```js
// dist/index.mjs
export function greet(name) {
  return `Hello, ${name}!`;
}

export function shout(name) {
  return greet(name).toUpperCase();
}
```

### 5. Wire up `package.json` exports

Edit `package.json` so both consumers find the right file:

```json
{
  "name": "dual-lib",
  "version": "1.0.0",
  "exports": {
    ".": {
      "import": "./dist/index.mjs",
      "require": "./dist/index.cjs",
      "default": "./dist/index.cjs"
    }
  }
}
```

Remove the generated `"main"` field if you want `exports` to be the sole authority (or keep `"main": "./dist/index.cjs"` for very old tools that predate `exports`).

### 6. Write a CJS consumer

Create `test-cjs.cjs` in the project root:

```js
// test-cjs.cjs
const { greet, shout } = require('.');

console.log(greet('world'));    // Hello, world!
console.log(shout('world'));    // HELLO, WORLD!
```

Run it: `node test-cjs.cjs`

### 7. Write an ESM consumer

Create `test-esm.mjs` in the project root:

```js
// test-esm.mjs
import { greet, shout } from 'dual-lib';

console.log(greet('world'));    // Hello, world!
console.log(shout('world'));    // HELLO, WORLD!
```

Note: `import 'dual-lib'` only resolves if the package is installed. Either install it locally (`npm install .` — then the bare specifier resolves through `node_modules` and reads your `exports` map), or import by path:

```js
import { greet, shout } from './dist/index.mjs';
```

Run it: `node test-esm.mjs`

### 8. Trigger a circular dependency failure

Create two files that depend on each other:

```js
// circle-a.cjs
const b = require('./circle-b.cjs');
console.log('a loaded, b.value =', b.value);
exports.value = 'A';

// circle-b.cjs
const a = require('./circle-a.cjs');
console.log('b loaded, a.value =', a.value);  // logs undefined — a not done yet
exports.value = 'B';
```

Run: `node circle-a.cjs`

Output:
```
b loaded, a.value = undefined
a loaded, b.value = B
```

`a.value` is `undefined` inside `circle-b.cjs` because `circle-a.cjs` has not finished assigning its exports when `circle-b.cjs` runs. This is the circular dependency trap.

**Fix:** Extract the shared data into a third file:

```js
// shared.cjs
exports.getValue = () => 'shared';

// circle-a-fixed.cjs
const shared = require('./shared.cjs');
const b = require('./circle-b-fixed.cjs');
// no circular chain

// circle-b-fixed.cjs
const shared = require('./shared.cjs');
// no circular chain
```

---

## Produce the artifact

The complete file tree for the finished lesson artifact. Build this and run both consumers successfully to complete the rung.

```
dual-lib/
  package.json          ← exports map wiring CJS and ESM
  dist/
    index.cjs           ← CommonJS build (module.exports)
    index.mjs           ← ESM build (export keyword)
  test-cjs.cjs          ← require('.') and log output
  test-esm.mjs          ← import from './dist/index.mjs' and log output
  circle-a.cjs          ← circular dep demo (deliberately broken)
  circle-b.cjs          ← circular dep demo (deliberately broken)
  shared.cjs            ← extracted shared value (the fix)
```

**Verification checklist:**
- [ ] `node test-cjs.cjs` prints `Hello, world!` and `HELLO, WORLD!`
- [ ] `node test-esm.mjs` prints the same
- [ ] `node circle-a.cjs` prints `a.value = undefined` (the bug)
- [ ] After the fix, no `undefined` in output

---

## Pitfalls

### 1. Forgetting `.js` extension in ESM imports

CJS lets you write `require('./utils')` and Node tries several extensions. ESM requires the full specifier.

**Broken:**
```js
import { helper } from './utils';   // ERR_MODULE_NOT_FOUND
```

**Fixed:**
```js
import { helper } from './utils.js';
```

The `.js` extension is mandatory in ESM relative imports, even when the source file is TypeScript (you write `.js` and the TypeScript compiler/bundler handles the mapping).

---

### 2. `require()` of an ESM file

```
Error [ERR_REQUIRE_ESM]: require() of ES Module ./modern.mjs not supported.
```

On older Node versions (before 20.19 / 22.12), you cannot synchronously `require()` a `.mjs` file or a `"type": "module"` `.js` file at all; on modern Node it still fails if the ESM module uses top-level `await`. The fixes:

- Upgrade Node so `require(esm)` works.
- Use dynamic `import()` and go async.
- Provide a CJS version of the same module via conditional exports.

---

### 3. `exports` vs `module.exports` confusion

```js
exports.foo = 'bar';        // OK — mutating the exports object
module.exports = { foo: 'bar' };   // OK — replacing the exports object
exports.foo = 'bar';
module.exports = { baz: 'qux' };   // PROBLEM — foo is now lost
```

> **Common misconception:** `exports` and `module.exports` are the same variable. They start as two references to one object — once you assign to `module.exports`, the `exports` shorthand is cut loose and anything stamped on it is invisible to callers.

Pick one pattern per file. The safer habit: `module.exports = { ... }` for complete object replacement.

---

### 4. Named exports from CJS do not reliably interop

When ESM does `import { helper } from './legacy.cjs'`, Node tries static analysis to synthesize named exports. This works for simple cases (`exports.helper = ...`) but fails for dynamic patterns:

```js
// legacy.cjs — dynamic pattern, named exports won't be detected
const fns = { helper: () => {} };
module.exports = fns;
```

ESM consumers must do:
```js
import legacy from './legacy.cjs';
const { helper } = legacy;
```

If you control the package, expose a proper ESM build to avoid the ambiguity.

---

### 5. `__dirname` and `__filename` do not exist in ESM

These CJS "globals" come from the module wrapper. ESM has no wrapper, so they are undefined. The ESM replacement:

```js
// ESM equivalent of __dirname
import { fileURLToPath } from 'url';
import { dirname } from 'path';

const __filename = fileURLToPath(import.meta.url);
const __dirname = dirname(__filename);
```

`import.meta.url` gives the file's URL string; `fileURLToPath` converts it to a system path.

---

### 6. Dual package hazard

When a package ships both CJS and ESM and a consumer loads both (e.g., a CJS file requires it while an ESM file imports it), Node loads two separate instances — two module objects, two state stores. Singletons and caches inside the package will not be shared.

The fix: keep stateful singletons in the CJS half and have the ESM wrapper re-export from the CJS file, or design the library as stateless. The Node.js docs have a detailed section on this hazard — read it before publishing packages.

---

### 7. `exports` map blocks deep imports

Before `exports`, users could do `require('my-lib/src/internal/helper')`. With an `exports` map, only listed paths are reachable. This is intentional — but it is a breaking change when you add `exports` to an existing package. List every path you want to remain public.

---

## Terms used

**CommonJS (CJS)** — The original Node.js module system, using `require()` and `module.exports`. Synchronous and dynamic.

**ESM (ECMAScript Modules)** — The JavaScript-standard module system, using `import`/`export`. Asynchronous and static.

**`require(specifier)`** — CJS function that synchronously loads a module by path or bare name, returning its `module.exports`.

**`module.exports`** — The object a CJS module exposes to callers. Whatever is assigned here is what `require()` returns.

**`exports`** — A shorthand reference to `module.exports`, valid until `module.exports` is reassigned.

**`import` declaration** — ESM top-level statement that declares a dependency and binds its exported names. Resolved before code executes.

**`export` keyword** — ESM statement that marks a value as part of the module's public API.

**Live binding** — ESM's import references are live: they reflect the exporting module's current value, not a copy from load time.

**Module cache** — Node's internal map from resolved file paths to already-executed module objects. Prevents re-execution on repeated `require()` calls.

**Bare specifier** — A module identifier with no path prefix, like `'lodash'` or `'path'`. Resolved through `node_modules`.

**`node_modules`** — The directory tree where npm/yarn/pnpm install third-party packages. Node walks up from the requiring file to find them.

**`"type": "module"`** — A `package.json` field that makes all `.js` files in that package's scope default to ESM.

**`.mjs` / `.cjs`** — File extensions that force ESM or CJS interpretation regardless of `package.json` `"type"`.

**`"exports"` field** — A `package.json` field that precisely maps package entry points, supports conditional exports, and makes unlisted paths private.

**Conditional exports** — Entries inside `"exports"` keyed by condition (`"import"`, `"require"`, `"node"`, `"browser"`, etc.) that let a package serve different files to different consumers.

**`"main"` field** — Legacy `package.json` entry point for CJS. Superseded by `"exports"` for modern packages.

**`import()` (dynamic import)** — A function-call form of import that returns a Promise. Works in both CJS and ESM and is the universal bridge for CJS code that needs to load ESM modules.

**`import.meta.url`** — ESM-only property containing the current module's file URL as a string.

**Circular dependency** — When module A depends on module B and B depends on A (directly or through a chain). Both systems handle it, but both produce partially-initialized values if the circle is traversed during initialization.

**Dual package hazard** — When a package exposes both CJS and ESM builds and a consumer accidentally loads both instances, creating two separate module state stores.

**Resolution algorithm** — The procedure Node uses to convert a specifier string into an absolute file path. Differs between CJS (tries multiple extensions, `index.js`) and ESM (requires explicit extensions).

---

## Check yourself

1. A CJS file destructures `const { count } = require('./counter.cjs')`, then something increments the counter's internal value. Does `count` update? What about the equivalent ESM `import { count }`?
2. Node encounters a `.js` file. Walk through how it decides CJS vs ESM.
3. In a CJS circular dependency `a → b → a`, why does `b` see `a`'s exports as an empty (or partial) object?
4. What does adding an `exports` map to `package.json` do to previously reachable deep import paths like `my-lib/src/helper.js`?
5. Your CJS code needs a function from an ESM-only package and throws `ERR_REQUIRE_ESM`. Name two ways to fix it.

<details><summary>Answers</summary>

1. In CJS, no — destructuring copies the value at require-time (a snapshot). In ESM, yes — `import { count }` is a live binding that reflects the exporting module's current value.
2. `.mjs` → always ESM; `.cjs` → always CJS. For `.js`, Node walks up to the nearest `package.json`: `"type": "module"` → ESM; otherwise (no `type` or `"type": "commonjs"`) → CJS.
3. Node inserts `a`'s module object into the cache *before* executing it. When `b` re-requires `a` mid-cycle, it gets the cached `module.exports` as it exists at that moment — only whatever `a` assigned before requiring `b`.
4. They become private and throw. Only paths explicitly listed in `exports` remain reachable — adding the map is a breaking change unless you list every public path.
5. Upgrade to Node 20.19+/22.12+ where `require(esm)` works (if the module has no top-level `await`); or switch to dynamic `import()` and make the calling code async; or use/provide a CJS build via conditional exports.

</details>

---

## Going deeper

**Practice exercises:**

1. Add a `"./utils"` subpath to your `exports` map. Create `dist/utils.mjs` and `dist/utils.cjs` with a `format(value)` function. Verify both a CJS and ESM consumer can reach it.

2. Create an ESM module that exports a counter (`let count = 0; export { count }; export function inc() { count++; }`). Import it from two different ESM files in the same process — confirm both see the same live value. Then try the equivalent in CJS and observe the difference.

3. Set up a three-way circular dependency (`a → b → c → a`) in CJS. Map exactly which exports are `undefined` and at what point in execution. Then refactor to eliminate the cycle.

4. Publish your `dual-lib` locally with `npm link`, then create a fresh directory, `npm link dual-lib`, and test `require('dual-lib')` from a `.cjs` file and `import 'dual-lib'` from a `.mjs` file.

**What to read next:**

- The Node.js documentation sections "Modules: CommonJS modules" and "Modules: ECMAScript modules" — exhaustive and updated with each Node release. The section on the dual package hazard is particularly important if you plan to publish packages.
- The `package.json` `exports` field documentation — the conditional export keys go beyond `"import"`/`"require"` to include `"browser"`, `"node"`, custom conditions, and nested conditions. Understanding these unlocks isomorphic library design.
- TypeScript's `moduleResolution: "bundler"` and `"node16"` options — TypeScript's understanding of ESM resolution is a frequent source of confusion, and the docs on `verbatimModuleSyntax` clarify why TypeScript sometimes forces `import type`.

**Bridge to L03:** Every async callback, every Promise chain, every `await` expression you write in Node depends on one deceptively simple question: *what runs next?* You have now learned how modules load and execute — L03 (Async Patterns: Callbacks, Promises, async/await) builds on that execution model to explain how Node keeps doing useful work while waiting for slow things to finish.

## TL;DR

| Question | CJS | ESM |
|---|---|---|
| Syntax | `require()` / `module.exports` | `import` / `export` |
| Loading | Synchronous, at call time | Graph parsed first, then evaluated |
| Imports are | Snapshots (value copies) | Live bindings |
| Relative extensions | Optional | Mandatory (`./utils.js`) |
| File signal | `.cjs`, or `.js` without `"type": "module"` | `.mjs`, or `.js` with `"type": "module"` |
| `__dirname` | Injected by wrapper | Derive from `import.meta.url` |

- ESM can always import CJS (`module.exports` becomes the default export; named exports are best-effort).
- CJS → ESM: `require(esm)` works on Node 20.19+/22.12+ (no top-level `await`); otherwise use async `import()`.
- `package.json` `exports` is the modern entry-point map: conditional (`import`/`require`) targets, and everything unlisted becomes private.
- Circular deps: CJS hands back partially-built exports; ESM bindings may be uninitialized. Fix both by extracting a shared third module.
- Dual-published packages risk the dual package hazard — two instances, two states.
