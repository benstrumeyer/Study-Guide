# Babel: The JavaScript Compiler, Ground Up to Architect-Level

Babel is a **source-to-source compiler** (a "transpiler"): it reads JavaScript (or JSX, or TypeScript) and writes JavaScript — an older, more widely-supported dialect. It exists because the ECMAScript spec adds syntax faster than browsers and Node versions actually deployed in the world catch up to it. Babel is the quiet infrastructure underneath nearly every modern JS build, and understanding it deeply means understanding source-to-source compilation, plugin-ecosystem architecture, and how toolchain choices ripple through a codebase's long-term health.

By the end of Level 10 you will be able to: explain precisely what Babel does and does not do; configure it from scratch for real projects, monorepos, and libraries; read and manipulate its AST directly; author your own plugins with the visitor pattern; reason about polyfills and bundle size; wire up JSX/TypeScript pipelines correctly; keep source maps intact through a multi-tool build chain; and make (and defend) an architect-level decision about when Babel, swc, esbuild, or tsc is the right tool for a given job.

## How to use this lesson

Each level builds strictly on the ones before it — Level 3 (the AST) is the hinge the whole rest of the guide swings on, so don't skip it even if you already "know" Babel from configuring presets by copy-paste. Read levels in order the first time; afterward, use it as a reference and jump to whichever level matches the bug or decision in front of you. Talk through the "Prove it" line at the end of each level out loud — that's the hands-on check that you actually absorbed the concept, not just recognized the words.

## The 10-Level Map

| Level | Tier | Capability |
|---|---|---|
| 1 | Beginner | Understand the core problem: modern/non-standard JS must run in environments that predate it; Babel rewrites syntax, not runtime built-ins. |
| 2 | Beginner | Set up Babel from scratch: CLI, config file types, and the project-wide vs. file-relative resolution model. |
| 3 | Novice | Understand the three-phase pipeline — parse → transform → generate — and the AST it operates on. |
| 4 | Novice | Understand the plugin/preset model and Babel's (counter-intuitive) ordering rules. |
| 5 | Intermediate | Configure `@babel/preset-env` correctly: targets, browserslist, and compat-data-driven minimal transforms. |
| 6 | Intermediate | Reason about polyfill injection end-to-end: core-js, `useBuiltIns` modes, and the app-vs-library split. |
| 7 | Advanced | Configure and troubleshoot JSX and TypeScript transforms; understand type erasure vs. type checking. |
| 8 | Advanced | Author a Babel plugin from scratch using the visitor pattern, paths, and `@babel/types`. |
| 9 | Expert | Understand source maps at a spec level and keep transformed code debuggable across a tool chain. |
| 10 | Master | Make and defend toolchain architecture decisions across Babel, swc, esbuild, and tsc. |

---

## Level 1 — What Babel Is and Why It Exists

**Capability:** You understand the core problem Babel solves and can place it in a toolchain.

**Cluster:** The core problem — modern/future JS must run in environments that haven't caught up yet.

### Teaching

JavaScript evolves through the TC39 proposal process, adding new syntax roughly once a year. But browsers and Node.js ship support for that syntax on their own schedule, and real users sit on old engine versions even longer — corporate lockdowns, embedded devices, slow upgrade cycles. The gap between "what the spec allows" and "what deployed engines support" can be years wide. Babel exists to let you write today's JavaScript and ship code that runs across that entire span of engines.

Babel is a **source-to-source compiler**, also called a transpiler: a compiler whose output is a different dialect of the *same* language rather than a lower-level language (contrast a C compiler, which outputs machine code). Input is JavaScript text; output is JavaScript text. Babel is not a bundler — it does not combine files or resolve `import` paths across a module graph. It is not a type checker. It is a syntax rewriter, full stop. Hold that mental model; everything else — presets, plugins, polyfills, source maps — is detail layered on top of it.

The single most important distinction in this entire guide, introduced right here at Level 1: **syntax vs. built-ins.**

**Syntax** is grammar — the set of token sequences the parser accepts: arrow functions, `const`/`let`, template literals, optional chaining (`?.`), nullish coalescing (`??`), destructuring, spread, class fields, `async`/`await`. If the engine's parser doesn't recognize the grammar, it throws a `SyntaxError` before running a single line. Babel's job is to rewrite this into equivalent older grammar. When it rewrites an arrow function to a regular `function` expression, it isn't just swapping keywords — arrow functions capture `this` lexically from the enclosing scope, while regular functions get a new `this` per call. Babel must preserve that semantic, typically by introducing a `var _this = this;` in the outer scope and rewriting references inside the function body to `_this`.

**Built-ins** (runtime APIs / features) are objects and methods that must already exist in the global environment at runtime: `Promise`, `Map`, `Set`, `Symbol`, `Array.prototype.includes`, `Object.assign`, `fetch`, `globalThis`. These are not grammar — the parser accepts `new Promise(...)` fine even on an ancient engine — but if the built-in isn't actually implemented, you get a `ReferenceError` or `TypeError` at *runtime*, not a syntax error at parse time.

**Babel transforms syntax. It does not supply built-ins.** This is where beginners burn hours: code compiles cleanly, ships, and then crashes in an old browser because `Array.prototype.includes` doesn't exist there. That's not a Babel bug — Babel correctly left that expression alone because it's syntactically valid in any JS version. Supplying missing built-ins is a *polyfill*'s job (core-js, wired in via `@babel/preset-env`'s `useBuiltIns` option — the whole subject of Level 6).

Babel sits early in a typical build pipeline: your source (`.js`/`.jsx`/`.ts`) → Babel (rewrites syntax, strips types, transforms JSX) → a bundler (webpack, Rollup, esbuild, Vite — resolves imports, splits chunks, tree-shakes) → the browser or Node.js executes the result. Babel almost always runs *before* the bundler, often invoked *by* the bundler via a loader/plugin (`babel-loader` for webpack, `@rollup/plugin-babel` for Rollup). Babel only ever sees and transforms one file at a time; it never resolves cross-file imports — that orchestration belongs to whatever sits above it.

**Prove it:** Take a small `.js` file with an arrow function, `const`, and a template literal. Run it through the Babel REPL, then via `@babel/cli` locally, targeting ES5. Read the output line-by-line and explain each change: why `const` becomes `var`, why the arrow function becomes a named `function` expression (and how `this` capture is preserved when relevant), why the template literal becomes string concatenation — and confirm that a call like `[1,2,3].includes(2)` passes through completely untouched, because that's a built-in, not syntax.

---

## Level 2 — Running Babel: CLI, Config Files, and the Build Loop

**Capability:** You can set up Babel from scratch and reason correctly about which config file applies where.

**Cluster:** Practical setup and the config resolution model.

### Teaching

A working Babel setup requires understanding three moving parts and their distinct roles. **`@babel/core`** is the engine — it implements the parse/transform/generate pipeline and exposes the programmatic API (`transformSync`, `transformAsync`, `transformFile`). It does *nothing* on its own; zero transforms without plugins or presets. **`@babel/cli`** is a thin wrapper that gives you the `babel` terminal command — it walks a directory, hands each file to `@babel/core`, and writes output to a destination directory (mirroring the source tree). Presets and plugins (Level 4) are what actually rewrite code.

Config file choice matters more than it looks like it should, and it's the most common source of "why isn't my config applying" confusion.

**`babel.config.json`** (or `.js`/`.cjs`/`.mjs`) is **project-wide**. Babel expects it at the project root (next to `package.json`) and does not walk up looking for it — it applies to *every* file Babel compiles in the project, including files inside `node_modules` if you explicitly ask Babel to compile them. This is the right default for monorepos, application-level configs, and anything a tool like Jest needs to apply outside the normal source tree.

**`.babelrc`** / **`.babelrc.json`** is **file-relative**. When Babel compiles a file, it walks *up* the directory tree from that file looking for a `.babelrc`, and stops the moment it hits a **package boundary** — any directory containing a `package.json`. Its scope is only the package it lives in; a `.babelrc` in `packages/ui/` never touches `packages/server/`. This is the right choice for per-package overrides in a monorepo, or for library authors who want config isolated from whatever app consumes them.

Both formats accept the same keys — `presets`, `plugins`, `overrides`, and (for `.js` variants only) dynamic logic keyed off things like `process.env.NODE_ENV`. Static `.json` configs cannot contain logic. Both presets and plugins accept options via the **tuple form**: instead of a bare string, a two-element array `["@babel/preset-env", { targets: "..." }]` — this is the *only* way to pass options to an individual plugin/preset; putting options as a sibling key elsewhere in the config is silently ignored.

Running Babel via the CLI compiles files you point it at directly, mirroring the directory structure into `--out-dir`. In a real project, a bundler more commonly invokes `@babel/core` programmatically per-module as it resolves the dependency graph (`babel-loader` for webpack, equivalent plugins for Rollup/Vite). Either way, Babel reads the *same* config file — `babel.config.json` at the root — so your config is a single source of truth across your CLI build script, your dev-server bundler, and your test runner's transform step. Babel itself never resolves modules, splits chunks, or watches files unassisted — a bare `--watch` flag recompiles changed/added files but does not clean up files deleted from source, and does not follow `import` statements to compile files outside what you pointed it at.

An `overrides` array inside `babel.config.json` lets you apply config conditionally by path pattern entirely within the root config, sidestepping `.babelrc`'s file-relative resolution model when you want a single canonical file.

**Prove it:** Stand up a minimal project — `package.json`, a `babel.config.json` with one preset, and an npm `"build"` script compiling `src/` to `dist/` via `@babel/cli`. Add a nested subdirectory with its own `.babelrc` adding an extra plugin/override. Rebuild, and show that the nested config's effect appears *only* in files under that subdirectory — demonstrating the resolution-boundary difference between project-wide and file-relative config.

---

## Level 3 — The AST and the Three-Phase Pipeline

**Capability:** You understand parse → transform → generate and can read/build AST nodes.

**Cluster:** Parse → Transform → Generate — why trees beat text manipulation.

### Teaching

Every Babel transform operates on an **Abstract Syntax Tree**, never on raw source text. Why not just use regex on the text? Because a regex that "finds arrow functions" will misfire the moment an arrow-function-looking string appears inside a string literal, a comment, or some nested syntactic context it wasn't built to distinguish — string manipulation has no concept of *meaning*, only characters. A tree, by contrast, represents the grammatical structure — each node corresponds to exactly one syntactic construct — so a transform can operate with surgical precision on only the right kind of node, wherever it appears.

The pipeline has three distinct phases, each owned by a separate package:

**Phase 1 — Parse (`@babel/parser`, formerly Babylon).** A hand-written recursive-descent parser (not tool-generated, which is what gives it the flexibility to handle JSX, TypeScript, decorators, and not-yet-standard proposals). Internally it works in two sub-steps: **tokenization/lexing** breaks raw characters into a flat sequence of tokens (keywords, identifiers, punctuators, literals — no structure, just a list), then **parsing** consumes that token stream and builds nested node objects according to grammar rules, producing a tree rooted at a `File` node (with `ast.program.body` holding the actual statements — a very common beginner mistake is reading `ast.body` instead of `ast.program.body`). Every node has a `type` string (e.g. `"ArrowFunctionExpression"`), location metadata (`start`, `end`, `loc` with line/column), and node-specific child fields. The Babel AST is a superset of the **ESTree** spec (the community-standard AST shape also used by ESLint/Acorn), extended for JSX, Flow, TypeScript, and newer proposals. You almost never touch tokens directly — the tree is the interface you work with.

**Phase 2 — Transform (`@babel/traverse`).** Walks the AST depth-first and invokes handler functions registered in a **visitor** object whose keys are node-type names. This is the **visitor pattern**: your code sits still, declaring interest in certain node types; the traverser moves the tree past your handlers and calls them when it finds a match. Crucially, the argument passed to your handler is not the raw node — it's a **Path**, a richer wrapper carrying the node itself, links to the parent node/path, **scope** information (what identifiers are bound where), and mutation methods (`path.replaceWith(...)`, `path.remove()`, `path.insertBefore(...)`). Scope awareness is what makes tree-transforms categorically safer than regex: to rewrite an arrow function correctly, you need to know whether `this` was captured from an outer scope — `path.scope` gives you exactly that, with zero equivalent in a text-based approach.

**Phase 3 — Generate (`@babel/generator`).** Serializes the (possibly mutated) tree back into source text, printing each node type per its formatting rules, and optionally emits a **source map** — a record of which output character ranges came from which input character ranges (the whole subject of Level 9). If a plugin introduces new nodes without preserving `loc`/`start`/`end` metadata, the generator has nothing to map those positions to — a silent gap that later confuses anyone debugging the transformed output.

**`@babel/types`** is the vocabulary library threading through all of this: it exports **builder** factory functions for every node type (`t.identifier("x")`, `t.callExpression(callee, args)`) that validate their arguments and produce correctly-shaped nodes, plus **type-guard predicates** (`t.isIdentifier(node)`, with an optional second argument for shape-matching) for safely checking node shapes inside a visitor. Always prefer builders over hand-assembling plain objects — a builder enforces required fields; a malformed hand-built node crashes unpredictably at code-generation time.

**Prove it:** Paste several snippets into astexplorer.net (Babel parser selected) and identify the `VariableDeclaration`, `ArrowFunctionExpression`, `Identifier`, and `CallExpression` nodes for each, tracing how one source construct maps to a subtree (note especially that an arrow function's `body` can be either a `BlockStatement`, if curly-braced, or a bare expression node otherwise — a common source of fragile visitor code). Then write a script that calls `@babel/parser` directly (with `sourceType: "module"` if the file uses `import`/`export`) and prints the `type` of every top-level statement, so you've held a real AST in code, not just in a browser tool.

---

## Level 4 — Presets and Plugins: How Transforms Are Packaged

**Capability:** You understand the plugin/preset model and its ordering rules well enough to diagnose ordering bugs.

**Cluster:** The unit of transformation and the ordering rules that trip people up.

### Teaching

A **plugin** is the atomic unit of transformation: a factory function returning an object with a `visitor` — Babel calls the corresponding handler whenever traversal hits a matching node type. A **preset** is a curated, ordered collection of plugins (and possibly nested presets) bundled for shareable distribution — `@babel/preset-env`, `@babel/preset-react`. Under the hood a preset is *just* plugins; you can always expand one into its constituent list and reason about it step by step. Presets aren't a black box, just a convenience.

There are two families of plugin. **Syntax plugins** (naming convention `@babel/plugin-syntax-*`) only teach the parser to *accept* new grammar — they enable, they don't rewrite. You'd reach for one when you want to parse a construct without transforming it (e.g., a linter that needs to read decorator syntax but shouldn't rewrite it). **Transform plugins** (`@babel/plugin-transform-*`, or `@babel/plugin-proposal-*` for lower-stage proposals — naming conventions have shifted over Babel's history, verify current docs) actually mutate the AST, and they almost always auto-enable their matching syntax plugin internally, so you never need to declare both.

Now the ordering rules — memorize these, because nearly every "why did my output change unexpectedly" debugging session starts here:

1. **Plugins run before presets**, full stop, regardless of where each is declared in the config.
2. **Within `plugins`, they run first-to-last** — index 0, then 1, then 2, exactly as written.
3. **Within `presets`, they run last-to-first** (reversed!). This surprises everyone the first time. The historical reason: the convention became "more specific goes last" (e.g. `@babel/preset-env` at index 0, a framework preset at index 1); reversing iteration means the more specific preset runs *first*, producing output the general preset can then process. Practical mnemonic: "later in the array = earlier to execute" for presets.

Written out: `plugins: [A, B, C]` → A, then B, then C. `presets: [X, Y, Z]` → Z, then Y, then X. Full order when both exist: `A → B → C → Z's plugins → Y's plugins → X's plugins`.

Why does order matter concretely? Because plugins communicate *only* through the shared AST shape they produce and consume — this is what makes the system composable (a plugin doesn't need to know anything about other plugins, only about the node types it touches) but it also means a plugin that depends on another plugin's output must be ordered after it. The canonical example: class-properties must run *before* the class-to-function transform, because the class-to-function transform needs to see the constructor in order to hoist field-initializer assignments into it; running them in the wrong order silently drops or misplaces the field initialization. (There is one escape hatch to the "plugins only communicate via the AST" rule: plugins sharing a single Babel invocation — a **plugin pass** — can also communicate through a shared `state` object passed to visitor handlers; useful, but an advanced pattern covered properly at Level 8.)

Options are always passed via the **tuple form**, `["plugin-name", { option: value }]` — this is the *only* correct way; a config key placed elsewhere is silently ignored, which is a very common early mistake.

**Prove it:** Write a config using two transform plugins plus one preset where ordering matters — e.g. `@babel/plugin-transform-class-properties` before `@babel/plugin-transform-classes` versus the reverse. Run identical source through both orderings, diff the output, and write down exactly which ordering rule (plugin-before-preset, or first-to-last within plugins) explains the observed difference.

---

## Level 5 — @babel/preset-env, Targets, and Browserslist

**Capability:** You can configure `preset-env` correctly for a real project and diagnose bundle bloat from loose targets.

**Cluster:** Compile only what your targets actually need.

### Teaching

Before `@babel/preset-env` existed, developers hand-picked individual transform plugins — tedious and error-prone, and it usually erred toward "compile everything down to ES5 always," even for modern Chrome that needed none of it. `preset-env` inverts the model entirely: you declare your **target environments**, and the preset consults a compatibility data table — `@babel/compat-data`, generated from sources like MDN and caniuse — to determine which JS features your targets *already* support natively, and includes only the transforms for the features they lack. The algorithm: resolve targets to concrete environment versions → look up each feature in compat-data → if *every* environment in your target set natively supports a feature, skip its transform; if *any* environment lacks it, include the transform. The weakest link in your target set determines what gets compiled — target Chrome 121 and IE 11 together, and IE 11's gaps mean arrow functions get transformed even though Chrome never needed it.

Targets can be declared in several places, with a strict **precedence order**: (1) the `targets` option inside `@babel/preset-env` itself — highest precedence; (2) a top-level `targets` key in `babel.config.json` (Babel 7.13+), which `preset-env` picks up automatically; (3) a `.browserslistrc` file at the project root; (4) a `browserslist` key in `package.json`. Critically: if `targets` is set via (1) or (2), Babel does **not** consult the browserslist files at all — it uses the explicit value directly. This can cause silent drift: if you have both a `.browserslistrc` (which other tools like Autoprefixer/ESLint also read) *and* an explicit `targets` in Babel config, Babel and those other tools may target different environments without any error. (Exact precedence details change over time — verify current docs.) The practical recommendation for most projects: pick *one* canonical declaration — usually `.browserslistrc` or `package.json`'s `browserslist` field — so every tool in your stack shares the same target set, and don't also set an explicit `targets` in Babel config unless you deliberately want to diverge.

A **browserslist query** is a declarative filter over real-world browser usage data (sourced from caniuse.com), composed of usage-based selectors (`> 0.5%`), recency-based (`last 2 versions`), named (`Firefox ESR`, `IE 11`, `node 18`), and status-based (`not dead` — excludes browsers with no updates in ~24 months). Queries combine with implicit AND across lines and explicit `not` negation. **Always verify what a query actually resolves to** — run `npx browserslist "your query"` and read the concrete version list; `last 2 versions` in particular resolves to the last 2 releases of *every* tracked browser, including obscure ones you probably didn't intend to support, and the resolved set drifts over time as browsers update.

You can target Node directly via `{ "node": "current" }` (the Node version running the Babel process right now — great for test runners like Jest that execute in the same environment they build for, but dangerous in production configs where the build machine's Node version may differ from the deployment target — pin an explicit version like `{ "node": "18" }` there instead) or `{ "node": "18" }`/`{ "node": "20.5" }` for a pinned version. The `esmodules: true` shortcut targets browsers with native ES-module support — since module-capable browsers also support nearly all ES2015+ syntax, this compiles to a minimal transform set, and is the entry point to **differential serving** (shipping a modern bundle plus a legacy fallback bundle, serving the right one per client).

Directional intuition to internalize: **looser targets → more transforms → bigger, slower output, broader compatibility. Tighter targets → fewer transforms → smaller output, narrower compatibility.** Including a single old target like IE 11 can force async/await into a regenerator-based state machine (requiring the separate `regenerator-runtime` library), balloon destructuring/spread into helper-function calls, and roughly double or triple output size compared to a modern-only target — a cost every modern-browser user pays even though they don't need any of it. Also remember: targets control *syntax* transforms only, never polyfills — even a perfectly-targeted build will still throw a `TypeError` calling `Promise.allSettled()` in an environment that lacks it, because that's a built-in gap, not a syntax gap (Level 6 territory). And when a bundler is downstream, set `modules: false` so ES module syntax passes through untouched — letting `preset-env` convert `import`/`export` to CommonJS first would break the bundler's ability to tree-shake.

**Prove it:** Configure `preset-env` twice against the same source file — once with a modern browserslist query, once with a legacy one including old browsers. Diff the output and note which transform plugins fire in the legacy build but not the modern one. Cross-check both queries with `npx browserslist "<query>"` to see exactly which concrete browser/version pairs each resolves to.

---

## Level 6 — Polyfills: core-js, useBuiltIns, and the Syntax/Runtime Split

**Capability:** You can reason about polyfill injection end-to-end and choose the right strategy for apps vs. libraries.

**Cluster:** Syntax transforms and runtime polyfills are different problems — know which tool to reach for.

### Teaching

Transpiling syntax is only half the gap-closing story. New built-in globals (`Promise`, `Map`, `WeakRef`) and new prototype methods (`Array.prototype.flat`, `Object.fromEntries`) simply don't exist in older engines, and no amount of syntax rewriting conjures them into existence — they need actual runtime implementations injected before your code runs. **core-js** is the comprehensive polyfill library that provides those implementations (v3 is the modern standard; covers essentially the whole ECMAScript spec through recent proposals). Babel doesn't write polyfills itself — it figures out *which* core-js modules your targets need and injects the right `import`/`require` statements. Think of it as: Babel is the electrician, core-js is the plumbing; rewiring outlets to the right shape doesn't install water lines.

You must pin a `corejs` version in your Babel config (`corejs: 3`, or more precisely `{ version: 3, proposals: true }`) to match the actually-installed `core-js` package version — a mismatch causes either wrong import paths or missing polyfills, sometimes silently.

`@babel/preset-env`'s `useBuiltIns` option controls injection strategy, with three modes:

**`false`** (the default) — Babel injects nothing. Correct only if you're handling polyfills entirely outside Babel (a CDN bundle, a deliberate decision not to need them), or you're a library deferring this to `transform-runtime` instead.

**`"entry"`** — you write exactly one `import "core-js/stable";` at your application's entry point, and Babel replaces that single line with individual imports for every polyfill module your declared targets are missing — regardless of whether your own code actually uses each one. This gives complete, predictable coverage (including third-party dependency needs you might not be aware your own code triggers) at the cost of potentially importing polyfills nothing in your bundle calls.

**`"usage"`** — Babel statically analyzes each file as it compiles it and auto-injects *only* the polyfills that file's code actually references, no manual import required. This produces the smallest bundles, but it's a best-effort *static* analysis of your own source files — it does not see into `node_modules` by default, so if a third-party dependency internally calls `Array.prototype.flat()` and your own code never mentions it, `usage` mode won't polyfill it for that dependency, and you'll get a runtime crash traceable to a package you didn't audit. (Mitigation: include `node_modules` in Babel's transform scope, at a real build-time cost, or switch to `"entry"` for guaranteed coverage.)

The **global-pollution problem** is the reason this whole picture bifurcates between apps and libraries. Every strategy above works by **monkey-patching** — literally assigning onto `Array.prototype`, `globalThis.Promise`, etc. For an application you fully own end-to-end, that's fine; there's no one above you to conflict with. For a **published library**, it's a real hazard: your polyfill might silently override a different implementation the consuming app deliberately chose (whichever loads last wins, invisibly), consumers get global side effects they never consented to just from importing your package, and duplicate-patching across dependencies can't be deduplicated by a bundler. The npm ecosystem norm is unambiguous: **published libraries must not patch globals.**

The library answer is **`@babel/plugin-transform-runtime`** paired with **`@babel/runtime-corejs3`**. This plugin solves two problems at once. First, Babel normally *inlines* small helper functions (`_classCallCheck`, `_asyncToGenerator`, `_objectSpread`) into every file that needs them — `transform-runtime` instead rewrites those into a shared `require("@babel/runtime/helpers/...")`, cutting duplication across a large project. Second — the polyfill fix — when configured with `corejs: 3`, it rewrites usages of built-ins into **local imports** from `@babel/runtime-corejs3` rather than global patches: `new Promise(...)` becomes something like `var _Promise = require("@babel/runtime-corejs3/core-js-stable/promise"); new _Promise(...)`. The global `Promise` is never touched; your consumer's environment stays untouched. Note `@babel/runtime` and `@babel/runtime-corejs3` are **runtime dependencies** (not devDependencies) — they must ship alongside your published package because the compiled code imports from them at execution time.

One more gap to remember: core-js covers only the **ECMAScript specification** — language built-ins. It does not cover **Web APIs** like `fetch`, `IntersectionObserver`, or `ResizeObserver`, which live outside the JS spec proper and require separate polyfill packages (`whatwg-fetch`, `cross-fetch`, etc.). Don't expect core-js to make `fetch` work in IE 11.

**Prove it:** Take one source file using `Promise` and `Array.prototype.includes`. Produce three builds — `useBuiltIns: "entry"`, `useBuiltIns: "usage"`, and one using `@babel/plugin-transform-runtime` with `corejs: 3` — and diff the import statements each produces. Write a short paragraph on which you'd pick for a shipped application versus a published npm library, anchored specifically in the global-pollution argument.

---

## Level 7 — JSX and TypeScript Transforms

**Capability:** You can configure and troubleshoot JSX and TypeScript transforms, and you understand exactly where Babel's responsibility ends.

**Cluster:** Babel as a syntax stripper for non-standard dialects — and what it deliberately does not do.

### Teaching

Babel's reach extends past standard JavaScript entirely — into syntax that no JS engine could ever parse on its own.

**JSX** (`<Foo bar="baz">child</Foo>`) is not valid JavaScript. When Babel's parser (with the JSX parser plugin active) hits it, it produces a `JSXElement` node — a JSX-specific subtree with an `openingElement`, `children`, and `closingElement`. `@babel/preset-react` then rewrites every `JSXElement` into a plain `CallExpression`. Two modes exist. **Classic runtime** (historical default) compiles `<div className="box">Hello</div>` to `React.createElement("div", { className: "box" }, "Hello")` — which is exactly why, pre-React-17, *every* file using JSX needed `import React from 'react'` at the top even if nothing in the file visibly referenced `React`: the compiled output referenced it. **Automatic runtime** (current default, React 17+) instead auto-inserts `import { jsx as _jsx } from "react/jsx-runtime";` and compiles to `_jsx("div", { children: "Hello", className: "box" })` — no manual React import required anywhere, ever, purely for the JSX transform's sake. Fragments (`<>...</>`) compile to `React.Fragment` calls under classic or the `Fragment` export under automatic. A `development: true` option (typically keyed off `NODE_ENV`) adds `__source`/`__self` props carrying file/line metadata, which is what powers React DevTools' "click to open in editor" and sharper error overlays.

**TypeScript** is handled by `@babel/preset-typescript`, and the concept to internalize permanently is: **Babel performs type *erasure*, not type checking.** It strips everything TypeScript-only — variable/parameter/return type annotations, `interface`/`type` declarations, type-only imports/exports, generic type parameters on calls, type assertions (`as`, angle-bracket casts), non-null assertions (`!`), access modifiers (`private`/`protected`/`readonly` — the member stays, the keyword vanishes) — leaving valid JavaScript behind, with **zero** inference, zero validation, zero awareness of whether your code is actually type-correct. A file with a glaring type error compiles through Babel cleanly and runs. This isn't a bug; it's the deliberate tradeoff that gives Babel's TypeScript handling its speed — no whole-project type graph to build, just per-file syntax stripping. A separate `tsc --noEmit` pass (or your editor's language server) is *still required* for actual type safety; skipping it means your "TypeScript" project has no enforcement mechanism at all, just decoration.

Because Babel compiles files strictly one at a time with zero cross-file context, certain TypeScript features that fundamentally require multi-file type information cannot be safely lowered: **`const enum`** (TypeScript's compiler normally inlines each member's literal value at every usage site across the whole project; Babel, seeing only one file, cannot do this — by default it treats `const enum` like a regular runtime `enum`, which can produce a `ReferenceError` if the enum's declaration lives in a file Babel didn't happen to also compile in the same pass), legacy `namespace`/`module` constructs with runtime content that merge across files, and some decorator forms (TypeScript's legacy decorator spec and the newer TC39 stage-3 spec are genuinely different, incompatible implementations, and mixing the wrong plugin version against the wrong `tsconfig` setting produces decorators that silently misbehave at runtime rather than erroring). TypeScript's own `"isolatedModules": true` compiler flag exists precisely to make this constraint visible: it makes `tsc` itself error on any pattern that would be unsafe to compile file-by-file (the most common trip: re-exporting a type without the `type` keyword — `export { Foo }` where `Foo` is a type needs to be `export type { Foo }` instead). Always enable `isolatedModules` when Babel, not `tsc`, owns emit.

Preset ordering matters here concretely, tying directly back to Level 4's reversal rule: with `presets: ["@babel/preset-env", "@babel/preset-react", "@babel/preset-typescript"]`, `preset-typescript` runs *first* (last in the array), stripping types before `preset-react` ever sees the file, before `preset-env` finally downlevels the resulting plain JS. Reverse that order and the JSX transform would choke trying to parse leftover TypeScript generics as if they were JSX attributes.

**Prove it:** Configure a project compiling `.tsx` through `@babel/preset-typescript` + `@babel/preset-react` (automatic runtime). Demonstrate two things concretely: that JSX becomes bare `jsx(...)`/`_jsx(...)` runtime calls with no `React.createElement` anywhere in the output, and that a deliberately wrong type assignment (a string where a `number`-typed field is expected) compiles cleanly through Babel — then show `tsc --noEmit` flagging that exact error. This is the whole lesson made concrete: Babel transforms, `tsc` checks; they are not substitutes for each other.

---

## Level 8 — Writing a Plugin: The Visitor Pattern

**Capability:** You can author a Babel plugin from scratch, safely and idempotently.

**Cluster:** The path abstraction, node builders, and the discipline of a safe transform.

### Teaching

A Babel plugin exports a function receiving the `@babel/core` API object (conventionally destructured as `{ types: t }`) and returning an object with a `visitor` — keys are AST node-type strings, values are handler functions Babel calls whenever traversal encounters a matching node. This is a design pattern (the "visitor pattern"): your logic sits still, keyed by type; the traverser walks the data structure past it and dispatches.

The single most important discipline: **you receive a Path, never operate on the raw node directly.** A `NodePath` wraps the node with its full traversal context — `path.node` (raw node), `path.parent`/`path.parentPath`, `path.scope` (the lexical scope model), and the mutation API: `path.replaceWith(newNode)`, `path.replaceWithMultiple([...])`, `path.remove()`, `path.insertBefore(node)`/`path.insertAfter(node)`, `path.skip()` (don't descend into this node's children), `path.stop()` (halt traversal entirely), `path.get('propertyName')` (get a child path), and type-guard shortcuts like `path.isCallExpression()`. Never do `path.node.type = "Something"` or otherwise hand-mutate node fields — this bypasses Babel's internal bookkeeping (the traversal stack, scope bindings, generator hints all silently go stale), producing corruption or a crash at code-generation time rather than a clear error where you made the mistake.

Every node type can be visited via `enter` (default when you write a bare function — fires *before* descending into children) or explicitly via `{ enter(path) {}, exit(path) {} }` (fires *after* all children have already been visited). This choice matters concretely: if your transform *replaces* a node with a new subtree containing children that would themselves match your visitor's own keys, handling in `enter` re-enters the traverser into your freshly-created nodes — a genuine **infinite-loop hazard**. Handling in `exit` sidesteps this because by then children have already been processed by this pass; alternatively, call `path.skip()` right after a replacement to explicitly tell the traverser not to descend into what you just built.

**`@babel/types`** (aliased `t`) is your node vocabulary: **builders** (`t.callExpression(callee, args)`, `t.identifier("x")`, `t.stringLiteral("hi")`) construct correctly-shaped nodes and throw a readable error if you pass a malformed shape — far better than a cryptic crash three phases later. **Type guards** (`t.isIdentifier(node)`, `t.isMemberExpression(node, { computed: false })` — the optional second argument narrows by matching every property you pass) are the right tool for narrowing inside a handler; prefer them over ad-hoc property checks like `node.name === "console"`, which crashes with a `TypeError` the moment `node` is `null` or a different shape than you assumed.

**Scope and binding awareness** matter whenever your plugin touches identifiers. `path.scope` models the lexical scope chain — every `Binding` (variable/function/import) visible from this point and every enclosing scope. Use `path.scope.rename(oldName, newName)` to rename an identifier *and every reference to it* consistently, without touching same-named identifiers living in unrelated scopes. Use `path.scope.generateUidIdentifier("hint")` whenever you need to introduce a fresh variable — it guarantees a name that cannot collide with anything already in the file (never build "unique" names via string concatenation with `Math.random()` — non-deterministic, ugly, and not actually guaranteed unique). Use `path.scope.getBinding(name)` to check whether a name resolves to a local declaration (returns a `Binding`) or is actually a global (returns `null`/`undefined`) — essential if your transform should behave differently when, say, `console` has been locally shadowed by a mock rather than referring to the real global.

Your handler's second argument is **`state`**: `state.opts` carries whatever options object the user passed via the tuple form in their config (`["./my-plugin", { methods: ["log"] }]` → `state.opts.methods === ["log"]`), and `state.file` gives access to the current `BabelFile`. This is how you make a plugin configurable rather than hardcoded.

An **idempotent** transform produces the same result whether run once or twice — a real safety property, since some pipelines run files through multiple passes. The related **re-traversal hazard**: if your handler replaces a node with a *new* node of the same type it visits, the traverser sees a "fresh" node matching its own key and calls the handler again — repeat forever. Guard by checking before replacing, using `exit` instead of `enter`, or calling `path.skip()` right after replacement.

**Prove it:** Write a plugin that removes every `console.*` call from production builds. Use `@babel/types` predicates (`t.isCallExpression`, `t.isMemberExpression(node, { computed: false })`, `t.isIdentifier(callee.object, { name: "console" })`) to precisely identify the call shape, visit `ExpressionStatement` (not `CallExpression` directly — removing a bare `CallExpression` that's actually the right-hand side of an assignment leaves a syntax error like `const x = ;`) and use `path.remove()`. Test it with `@babel/core`'s `transformSync` against explicit input/output fixture strings in a small test file (remembering `configFile: false, babelrc: false` in the test options so a stray project-level config doesn't silently pollute the test) — so you have verified, runnable evidence the transform works, not a hand-waved demo.

---

## Level 9 — Source Maps and Debugging Transformed Code

**Capability:** You understand the source map spec, Babel's emission of it, and how to keep it accurate through a tool chain.

**Cluster:** Keeping generated code debuggable across a Babel → bundler → minifier chain.

### Teaching

Compiled code is opaque without source maps — an error at "line 1, column 4823" of a bundled, minified file is meaningless without something linking it back to the line you actually wrote. A **source map** is a JSON file (a `.map`, version 3 is the standard) that encodes exactly that link. Its fields: **`sources`** (paths to original files, relative to the map — one entry for a lone Babel-transformed file, many after bundling), **`sourcesContent`** (optional, embeds the raw text of each original file so devtools can display source without a separate network fetch — a real production privacy tradeoff, covered below), **`names`** (original identifiers, so a minifier's renamed `a` can still display as `userName` in a scope panel), and the field that does all the actual work: **`mappings`**.

`mappings` is a dense string, Base64-VLQ-encoded, with `;` separating generated *lines* and `,` separating *segments* within a line. Each segment encodes up to five numbers, each relative to the previous segment (**VLQ, Variable-Length Quantity** — a compact variable-width integer encoding using continuation bits): generated column, source-file index, original line, original column, and (optionally) a names index. You will basically never hand-decode this — tools like the `source-map` npm package and browser devtools do it for you — but understanding that it's a dense array of position-pair *records* is essential, because a **missing segment** (a "hole" in the map) is the exact mechanism behind a drifting breakpoint.

Babel's generator tracks each AST node's `loc` (set by the parser from the *original* source) as it emits tokens, and feeds all those position pairs through the `source-map` package to build `mappings`. The `sourceMaps` option controls output: `false` (default, no map), `true` (separate `.map` file), `"inline"` (base64-embedded as a `//# sourceMappingURL=data:...` comment directly in the output — convenient for things like in-memory Jest transforms, but bloats the file and should essentially never be used in production), or `"both"`. The link from output file to map is the trailing `//# sourceMappingURL=...` comment — if absent, or if it points to the wrong relative path (a common cause: `--out-dir` nesting differently than expected), devtools loads no map regardless of whether a valid `.map` file happens to sit alongside the output.

Here is the concrete failure mode you must design against: every node the parser produced carries accurate `loc`/`start`/`end` pointing at the original source. But a **synthesized node** — anything your plugin builds from scratch with `t.identifier(...)`, `t.callExpression(...)` — has `loc: null` by default *unless you explicitly copy it*. The generator, seeing `null`, emits no map entry for that segment — a hole. If the hole covers a trivial helper, nobody notices; if a transform rewrites, say, an entire class into a constructor function and forgets to carry the original class's location, every breakpoint inside that function drifts to whatever the nearest upstream mapped anchor happens to be. The fix is `t.inherits(newNode, originalNode)` — a `@babel/types` helper copying `loc`, `start`, `end` (and `extra`) from one node to another in one call — or manually assigning `newNode.loc = originalNode.loc` for anything replacing an existing node. A practical diagnostic: diff the `mappings` string's length before and after adding a plugin; a shortening roughly proportional to what the plugin actually touches is fine, a dramatic shortening is a sign to audit every `t.xxxExpression()`/`t.xxxStatement()` call for a missing `inherits`.

In a real pipeline, Babel is rarely the last stage — typically Babel → bundler → minifier, each producing its own map. **Composition** means each tool both *consumes* the incoming map and *merges* it into its own outgoing map, so the final map still resolves all the way back to your original `.ts`/`.jsx`, not to some intermediate bundled-but-unminified representation. Tools vary in how faithfully they do this: webpack's `devtool: "source-map"` composes correctly (cheaper `devtool` variants like `"eval"` or `"cheap-source-map"` trade fidelity for build speed and can lose column-level accuracy needed for full composition); Rollup and esbuild generally compose by default; Terser requires you to explicitly pass the *input* source map, or it maps only back to its own (already-bundled) input rather than all the way to your original source.

In Node.js, source-mapped stack traces are opt-in: pass `--enable-source-maps` (available since Node 12) to have Node translate generated positions back to original ones in error output automatically; without it, or on older Node, use the `source-map-support` package's `require("source-map-support").install()` monkey-patch on `Error.prepareStackTrace`.

Finally, the production tradeoff worth naming explicitly: **`sourcesContent` ships your original source to anyone who opens devtools on your site.** For internal tools that's harmless; for a production application, it can expose comments, internal logic, and variable names you didn't intend to publish. The two standard mitigations: omit `sourcesContent` and serve `.map` files only privately (or have your CDN 404 them — the browser only loads a map it can actually fetch, and the harmless-if-unfetchable `sourceMappingURL` comment can stay in the shipped file), or use an error-tracking service's (e.g. Sentry's) upload-at-deploy-time workflow, which stores maps server-side and symbolicates stack traces without ever serving the map publicly.

**Prove it:** Build a project with `sourceMaps: true`. Load the output in devtools (or Node with `--enable-source-maps`), set a breakpoint, confirm it lands on the correct original line. Then write (or modify) a plugin that builds a replacement node without copying `loc`, rebuild, and show the breakpoint drift — explaining the drift specifically in terms of which `mappings` segments are now missing or point to a stale anchor.

---

## Level 10 — Babel vs. swc/esbuild/tsc: Toolchain Architecture Decisions

**Capability:** You can make and defend org-level toolchain composition decisions across these tools without tribal preference.

**Cluster:** Choosing and composing compilers at an architect level — speed, ecosystem, type-checking, and customizability as axes.

### Teaching

At this altitude the question stops being "how does Babel work" and becomes "which compiler(s) should this codebase use, and for which job." There are (at least) four genuinely distinct jobs in a modern JS/TS toolchain: **transform syntax** (JSX, TS syntax, decorators, new proposals → older/runnable JS), **check types** (statically verify values are used per their declared types), **bundle** (resolve the module graph, tree-shake, split chunks), and **emit declarations** (produce `.d.ts` files for downstream consumers). No single tool in this space does all four well, and the failure mode at this level isn't picking the "wrong" tool — it's picking by reputation ("Babel is old, swc is fast, done") instead of by explicit axis.

**The four axes**, always evaluated together:

**Speed** — wall-clock transform time, mattering most in dev inner-loop latency (save-to-reload) and CI wall time. Babel runs in JavaScript on Node, doing a full parse-transform-generate cycle per file; swc (Rust) and esbuild (Go) are native-compiled and typically an order of magnitude faster on the same hardware, with the gap widest on cold starts and large codebases. Do not trust a benchmark from a two-year-old blog post or someone else's codebase — measure your actual files on your actual hardware before deciding this axis matters.

**Ecosystem** — the depth and maturity of plugins/presets/macros already written. Babel's is the oldest and deepest: `babel-plugin-macros`, CSS-in-JS integrations (styled-components/emotion class-name injection), custom in-house AST codemods, `@babel/plugin-transform-runtime` — years of battle-tested community coverage with no real equivalent elsewhere. swc has a growing Wasm plugin story but incomplete parity; esbuild's plugin API is intentionally minimal (text-in/text-out, no AST access) because it's built for bundling speed, not fine-grained transforms.

**Type safety** — whether the tool actually type-checks. Babel doesn't. swc doesn't. esbuild doesn't. **Only `tsc` type-checks and can emit `.d.ts` declaration files.** This means any multi-tool pipeline still needs `tsc` somewhere or your TypeScript is purely decorative — checked in the editor, enforced nowhere at build time. The standard pattern: `tsc --noEmit` as a required, parallel CI gate, while a faster tool handles actual emit.

**Customizability** — how deeply you can reach into the transform process. Babel's visitor-pattern API (Level 8) gives full AST access with scope/binding/path utilities in plain JS/TS — no Rust required. swc's Wasm plugin interface reaches comparable power but demands Rust and is less mature. esbuild deliberately doesn't expose an AST at all.

**Common compositions**, all legitimate depending on context: **Babel + tsc** (classic — full plugin ecosystem, type-checking as a separate gate; tolerable build times for most codebases, sluggish for very large ones); **swc/esbuild + tsc** (modern speed-first — much faster emit, but you must first audit and verify every Babel plugin you currently depend on has a real equivalent, or is simply unneeded); **hybrid** (swc/esbuild for fast dev-server HMR, Babel retained for the production build specifically because of one plugin with no native equivalent, tsc as the CI gate — a legitimate intermediate state, whose real risk is dev/prod *behavioral divergence*: if the two tools disagree on how some transform works, you get bugs that only surface in production); and **tsc-as-emitter** (for a *published library*, where correct `.d.ts` generation matters and build-once slowness is acceptable — often paired with esbuild afterward just for a faster bundled distribution artifact).

Migration risk lives specifically in **parity gaps**, which fall into three categories worth enumerating explicitly before any migration: (1) **no equivalent exists** — `babel-plugin-macros`, in-house AST visitors, regex-based import-path rewriting, module-alias resolvers beyond what your bundler natively supports; (2) **behavioral parity gaps** — decorator semantics (legacy TypeScript/Babel spec vs. the newer TC39 stage-3 spec are genuinely different runtime behaviors — verify, don't assume), `const enum` inlining across file boundaries (a feature esbuild explicitly does not support cross-module, and neither does Babel — a real portability hazard wherever it's used), TypeScript `namespace` merging, async-generator edge cases, class-field initialization order relative to `super()`; (3) **configuration surface** — every integration point (webpack, Jest, Storybook, a custom script) that threads through your current Babel config needs its own verified equivalent in the new tool, and each has its own known-issues list to check.

The decision-record discipline, worth internalizing as a habit rather than a one-off exercise: enumerate every current Babel plugin/preset; classify each by migration risk (has a native equivalent? partial? none?); decide your type-check posture explicitly regardless of which emit tool wins (CI-only? pre-commit hook? incremental via TypeScript project references?); pilot on one contained subtree before touching the whole codebase, diffing outputs specifically for class-field order, decorator metadata, async/generator shape, and source-map offsets; run your full test suite against the new tool's actual output, not just against "it builds"; measure the real speed delta on your real codebase, because a sub-30% improvement may not be worth a migration requiring code changes; and write down what you chose, what you gave up, what would make you revisit it — an Architecture Decision Record a new hire could read and understand not just the decision but *why the axes mattered here*.

**Prove it:** Write an ADR for a realistic TypeScript + React codebase. For each of the four axes, state which tool you assign that job to and why. Name any specific Babel plugins the project currently uses that would block a clean migration to swc or esbuild, and state what you would functionally verify (not specific benchmark numbers — check current docs for those) before committing to the switch. The ADR should be legible to a new team member who needs to understand not just what was decided, but why.

---

## Glossary

**@babel/cli** — The command-line package exposing the `babel` command; wraps `@babel/core`, walks source directories, writes to an output directory.

**@babel/core** — The compiler engine: parsing, traversal, code generation, and the programmatic API (`transformSync`, etc.). Does nothing without plugins/presets.

**@babel/generator** — Serializes a (possibly mutated) AST back into source text, optionally emitting a source map.

**@babel/parser** (formerly Babylon) — Reads source text, produces the AST; a hand-written recursive-descent parser forked from Acorn, extended for JSX/TypeScript/Flow/decorators.

**@babel/plugin-transform-runtime** — Rewrites inlined helper functions and (with `corejs`) built-in usages into imports from `@babel/runtime`/`@babel/runtime-corejs3`, avoiding both code duplication and global patching. The library-safe polyfill strategy.

**@babel/preset-env** — The "smart" preset that determines needed transforms/polyfills from declared targets via compat-data, rather than requiring you to hand-pick plugins.

**@babel/preset-react** — Bundles the JSX transform; supports classic (`React.createElement`) and automatic (`jsx`/`jsxs` from `react/jsx-runtime`) runtimes.

**@babel/preset-typescript** — Strips TypeScript syntax via type erasure only; performs zero type checking.

**@babel/runtime** / **@babel/runtime-corejs3** — Runtime (not dev) dependencies supplying shared helper implementations and, for the corejs3 variant, non-global polyfill implementations, used by `transform-runtime`.

**@babel/traverse** — Walks the AST depth-first, invoking visitor handlers; manages Path/scope bookkeeping and exposes mutation APIs.

**@babel/types** — The node vocabulary: builder factories (`t.identifier(...)`) and type-guard predicates (`t.isIdentifier(...)`) for every AST node type.

**Abstract Syntax Tree (AST)** — A tree representing source code's grammatical structure, stripped of whitespace/comments; every Babel phase operates on it.

**automatic runtime (JSX)** — React 17+ JSX mode auto-importing `jsx`/`jsxs`/`Fragment` from `react/jsx-runtime`; no manual `import React` needed.

**babel-loader** — Webpack loader integrating Babel into webpack's compilation pipeline.

**babel.config.json** — Project-wide config file, root-anchored, applies to the whole project (including `node_modules` if targeted).

**.babelrc** — File-relative config, scoped to the package it lives in; resolution stops at a `package.json` boundary.

**binding** — The recorded association between an identifier name and its declaring construct, tracked by Babel's scope system.

**browserslist** — Shared query syntax/config format for declaring target browsers/Node versions, consumed by preset-env and other tools (Autoprefixer, ESLint, etc.).

**classic runtime (JSX)** — Original JSX mode compiling to `React.createElement(...)`; requires `React` in scope in every file.

**compat data** (`@babel/compat-data`) — The table mapping JS features to the minimum browser/Node versions supporting them natively; preset-env's core lookup source.

**const enum** — TypeScript construct inlining enum values at compile time; unsafe under Babel's single-file model since it requires cross-file type information.

**core-js** — The comprehensive ECMAScript built-in polyfill library; injected by preset-env via `useBuiltIns`, or non-globally via `transform-runtime`.

**decorators** — `@decorator` class/method annotation syntax; Babel supports both the legacy and newer TC39 decorator specs via distinct plugin configurations that must match your `tsconfig`.

**downleveling** — Converting modern syntax into older, equivalent syntax; Babel's primary function.

**enter / exit** — The two visitor hooks per node type; `enter` fires before children are visited, `exit` after — `exit` avoids re-traversing freshly-created child nodes.

**esbuild** — Extremely fast Go-based bundler/transpiler; strips TS and JSX but has a minimal, non-AST plugin API and no fine-grained transform capability.

**ESTree** — The community AST-shape standard (SpiderMonkey-derived) that Babel's AST is a superset of.

**global pollution / monkey-patching** — Polyfills modifying built-in prototypes/globals; acceptable for apps, a hazard for published libraries.

**isolatedModules** — A `tsconfig.json` flag restricting code to patterns safely compilable one file at a time, matching Babel's per-file TypeScript handling; the recommended pairing with Babel + TS.

**mappings** — The dense Base64-VLQ-encoded string in a source map recording generated-to-original position correspondences.

**NodePath (path)** — The traversal-context wrapper around an AST node: parent links, scope, and mutation methods (`replaceWith`, `remove`, `insertBefore`).

**plugin** — The atomic Babel transformation unit: a function returning a `visitor` object.

**polyfill** — Runtime code implementing a missing built-in; a separate concern from Babel's syntax transforms, typically supplied by core-js.

**preset** — A curated, ordered, shareable collection of plugins (and possibly nested presets).

**preset ordering (last-to-first)** — Within `presets`, the last array entry runs first — the classic Babel ordering gotcha.

**scope** — The `Scope` object attached to each path modeling lexical bindings visible at that point; enables safe renaming and unique-identifier generation.

**source map** — A JSON structure mapping generated-output positions back to original-source positions; enables debugging transformed/minified/bundled code.

**source-to-source compiler / transpiler** — A compiler whose output is a different dialect of the same source language, not machine code.

**swc** — Rust-based JS/TS compiler aiming for Babel-behavioral parity at native speed; growing but incomplete plugin ecosystem.

**syntax vs. built-in** — The foundational Level-1 distinction: syntax is grammar (Babel's job); built-ins are runtime APIs (a polyfill's job).

**syntax plugin** — A plugin that only extends the parser's accepted grammar without transforming; naming convention `@babel/plugin-syntax-*`.

**transform plugin** — A plugin that rewrites AST nodes, usually auto-enabling its matching syntax plugin; naming convention `@babel/plugin-transform-*`.

**tsc** — The TypeScript compiler; the only tool in this ecosystem that actually type-checks and can emit `.d.ts` files.

**tuple options form** — The `[name, options]` two-element array config syntax; the only way to pass options to an individual plugin/preset.

**type erasure** — `@babel/preset-typescript`'s entire approach: strip TypeScript-only syntax without checking or inferring anything.

**useBuiltIns** — preset-env's polyfill-injection option: `false` (none), `"entry"` (replace one import with the full needed set per targets), `"usage"` (auto-inject only what each file's code actually uses).

**visitor pattern** — The design pattern underlying all Babel transforms: handlers keyed by node type, dispatched by a traverser walking the tree.

**VLQ (Variable-Length Quantity)** — The variable-width integer encoding used inside a source map's `mappings` field.
