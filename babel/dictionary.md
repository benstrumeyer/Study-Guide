# Babel — JavaScript Compiler: Dictionary

> Exhaustive, alphabetically sorted glossary of Babel terms of art.
> Entries are 1–3 sentences; inline examples appear where they clarify meaning.
> Version-specific limits and pricing are intentionally omitted — verify current docs.

---

## @babel/cli

The official command-line interface package for Babel. It exposes the `babel` (or `npx babel`) command, letting you compile files or directories from a terminal without writing a Node script. Commonly used in `package.json` `scripts` during development or in CI pipelines.

---

## @babel/core

The heart of the Babel toolchain — the package that orchestrates parsing, traversal, and code generation. All programmatic Babel APIs (`transformSync`, `transformAsync`, `transformFile`, etc.) live here. Other tools (webpack loaders, Jest transformers, etc.) depend on `@babel/core` and delegate work to it.

---

## @babel/generator

The package that serialates an AST back into JavaScript source text. It walks the AST and prints each node type according to its formatting rules, optionally emitting a source map. You rarely call it directly; `@babel/core` calls it for you at the end of every transform pipeline.

---

## @babel/parser

Babel's JavaScript parser (formerly known as Babylon), forked from Acorn. It reads raw source text and produces an AST in a superset of the ESTree spec, with Babel-specific extensions for Flow, TypeScript, JSX, decorators, and more. You can enable non-standard syntax via parser plugins passed in the options object.

---

## @babel/plugin-transform-runtime

A plugin that rewrites code to import helpers and polyfills from `@babel/runtime` instead of inlining them in every file. This reduces bundle size when many files would otherwise each contain copies of the same helper function. It also avoids patching global built-ins, preventing global pollution.

---

## @babel/preset-env

The canonical "smart" preset that automatically determines which transforms and polyfills a codebase needs based on a declared set of browser/Node targets. It consults compat-data tables to decide which ES features are already supported natively and skips unnecessary transforms. Without explicit targets it defaults to transpiling everything to ES5, which is often more conservative than needed.

---

## @babel/preset-react

The preset for transforming JSX syntax and React-specific features. It bundles the JSX transform plugin and, depending on the `runtime` option, either the classic or automatic runtime. Commonly paired with `@babel/preset-env` in React project configurations.

---

## @babel/preset-typescript

The preset that strips TypeScript type annotations so Babel can compile `.ts` and `.tsx` files. It performs type erasure only — it does not type-check; run `tsc --noEmit` separately for type safety. Because type checking is skipped, compilation is very fast.

---

## @babel/runtime

A runtime helper library installed as a production dependency when using `@babel/plugin-transform-runtime`. It contains shared helper functions (e.g., `_classCallCheck`, `_extends`) and, optionally, polyfill wrappers that the plugin rewrites your code to import. This avoids duplicating helpers inline across every compiled file.

---

## @babel/traverse

The package that walks an AST, visiting each node according to registered visitor functions. It manages the traversal order (depth-first), tracks the current path and scope, and exposes mutation APIs so plugins can insert, remove, or replace nodes. Most of the actual transform logic in Babel plugins lives in visitors called by `@babel/traverse`.

---

## @babel/types

A utility library that provides type-checking predicates (`t.isIdentifier(node)`), builder functions (`t.identifier("foo")`), and assertion helpers for every AST node type Babel understands. Plugins use it to safely construct or validate nodes without manually assembling plain objects. It also ships structural equality helpers and node cloning utilities.

---

## abstract syntax tree (AST)

A tree-shaped data structure that represents the grammatical structure of source code without retaining every character of the original text (e.g., whitespace, comments are usually separate or discarded). Each node in the tree corresponds to a syntactic construct — a function declaration, an identifier, a binary expression, etc. Babel's entire pipeline — parse → traverse → generate — operates on this representation.

---

## automatic runtime (JSX)

A JSX transform mode, introduced in React 17+, in which the compiler automatically imports the JSX factory (`jsx`, `jsxs`, `Fragment`) from `react/jsx-runtime` without requiring `import React from 'react'` at the top of every file. Enabled in `@babel/preset-react` by setting `{ "runtime": "automatic" }`. Contrast with classic runtime.

---

## babel-loader

A webpack loader that integrates Babel into the webpack compilation pipeline. When webpack encounters a `.js` or `.ts` file, `babel-loader` hands it off to `@babel/core`, applies the configured plugins/presets, and returns the transformed source to webpack. Options can be passed inline in `webpack.config.js` or deferred to a `babel.config.json` / `.babelrc`.

---

## babel.config.json

A project-wide Babel configuration file placed at the repository root. Unlike `.babelrc`, it applies to all files in the project, including those inside `node_modules` if explicitly targeted, making it the right choice for monorepos and for tools like Jest that compile files outside the source tree. Supports `.js`, `.cjs`, and `.mjs` variants for dynamic config.

---

## .babelrc

A file-relative Babel configuration (also `.babelrc.json`, `.babelrc.js`). Babel searches upward from the file being compiled and stops at the first package boundary (`package.json`), so it only applies to files within the same package. Preferred for library authors who want their config isolated from the consuming application.

---

## binding

In the context of Babel's scope analysis, a binding is the recorded association between an identifier name and the declaration that introduces it (variable, function parameter, import specifier, etc.). A `Binding` object tracks whether the identifier is a `const`, `let`, `var`, or function; how many times it is referenced; and all the `NodePath`s that reference it. Plugins use binding data to safely rename variables or detect unused declarations.

---

## browserslist

A widely-adopted query syntax and configuration format (`.browserslistrc` or the `browserslist` key in `package.json`) for declaring which browsers and Node versions a project targets. `@babel/preset-env` reads browserslist queries (e.g., `"> 0.5%, last 2 versions, not dead"`) to decide which transforms to apply. Many other tools (Autoprefixer, ESLint, etc.) share the same browserslist config.

---

## classic runtime (JSX)

The original JSX transform mode where every JSX expression is compiled to a `React.createElement(...)` call. This requires `import React from 'react'` (or equivalent) to be present in every file using JSX, because the compiled output references `React` directly. Enabled in `@babel/preset-react` with `{ "runtime": "classic" }`, which is the historical default.

---

## code generation

See **@babel/generator**. The final stage in Babel's three-stage pipeline (parse → traverse/transform → generate) where the mutated AST is printed back to JavaScript source text, optionally with a source map.

---

## compat data

The dataset (published as `@babel/compat-data`) that records which JavaScript features are natively supported by which browser and Node versions. `@babel/preset-env` queries this table at build time to determine which transforms are redundant for the declared targets and can be skipped. Keeping `@babel/preset-env` up to date pulls in the latest compat data.

---

## const enum

A TypeScript construct that inlines enum member values at compile time, replacing all usages with their literal values and emitting no runtime object. Babel's type-erasure approach cannot safely handle `const enum` across files (it only sees one file at a time), so by default Babel treats `const enum` like a regular `enum`. Use `babel-plugin-const-enum` or compile with `tsc` if you need true inlining.

---

## core-js

The most comprehensive JavaScript standard-library polyfill collection, covering ES5 through the latest proposals. `@babel/preset-env` uses core-js (v2 or v3, configurable) to inject polyfills for missing built-ins (`Promise`, `Array.from`, `Object.assign`, etc.) when the `useBuiltIns` option is set. Always pin the major version in your config to avoid unexpected behavior changes.

---

## decorators

A Stage 3 (as of mid-2020s) JavaScript proposal for annotating classes, methods, and accessors with `@decorator` syntax. Babel supports decorators via `@babel/plugin-proposal-decorators` (now `@babel/plugin-transform-decorators`). There are two historically significant decorator specs — the legacy TypeScript/Babel spec and the newer TC39 spec — so the plugin's `version` option must match the spec your codebase targets.

---

## downleveling

The process of converting modern JavaScript syntax into older, more widely supported syntax. For example, transforming ES2022 class fields into ES5 constructor-based property assignments is downleveling. Babel is primarily a downleveling tool; it does not add type checking or optimize performance.

---

## enter / exit

The two visit hooks available for each node type in a Babel visitor. `enter` is called when the traversal first reaches a node (before visiting its children); `exit` is called after all children have been visited. Most plugins use `enter` (which is the default when you provide just a function); `exit` is useful when a transformation depends on children already being processed.

---

## entry mode (`useBuiltIns: "entry"`)

A polyfill injection strategy for `@babel/preset-env` in which Babel replaces a single top-level `import "core-js"` (or `import "core-js/stable"`) statement with individual imports for every polyfill the target environments are missing, regardless of whether your code uses those features. This gives complete coverage but may include unnecessary polyfills. See also usage mode.

---

## esbuild

An extremely fast JavaScript/TypeScript bundler and transpiler written in Go. Like Babel, it can strip TypeScript types and transform JSX, but it does not support the full Babel plugin ecosystem. Projects needing Babel-specific transforms (custom plugins, certain proposals) cannot rely on esbuild alone; Vite uses esbuild for initial transforms and Rollup/Rolldown for bundling.

---

## ESTree

A community-standard specification for the shape of JavaScript AST nodes, originally derived from Mozilla's SpiderMonkey parser API. Most JavaScript parsers (Acorn, Espree, Babel parser) produce ESTree-compatible ASTs, though Babel extends ESTree with additional node types for JSX, Flow, TypeScript, and newer proposals. Interoperability between tools is easier when they share the ESTree baseline.

---

## fixtures

A testing pattern used in Babel's own plugin test suite where each test case is a directory containing an `input.js` file (source to transform) and an `output.js` file (expected result). The test runner compiles `input.js` with the plugin under test and asserts the output matches `output.js`. This pattern makes it easy to see exactly what a transform does and to update expected output by re-running with an update flag.

---

## global pollution

The side effect of polyfills that modify built-in prototypes or global objects (e.g., `Array.prototype.includes = ...`) in a way that affects all code running in the same environment. This can cause conflicts if the polyfill and a third-party library disagree on behavior. `@babel/plugin-transform-runtime` with `corejs` option mitigates global pollution by importing ponyfills (non-mutating wrappers) instead.

---

## helpers

Small utility functions that Babel emits to support transformed syntax — for example, `_classCallCheck`, `_inherits`, or `_objectSpread`. Without `@babel/plugin-transform-runtime`, Babel inlines a copy of each helper at the top of every file that needs it, bloating bundles. With the plugin, each file instead imports the helper from `@babel/runtime`, sharing a single copy across the bundle.

---

## isolatedModules

A TypeScript compiler option (`"isolatedModules": true` in `tsconfig.json`) that restricts code to patterns that can be safely compiled one file at a time without cross-file type information. Babel's TypeScript compilation is inherently single-file, so enabling this option in `tsconfig.json` ensures you catch patterns that would break Babel (e.g., re-exporting a type without the `type` keyword). It is the recommended pairing for Babel + TypeScript projects.

---

## mappings

The dense, base64 VLQ-encoded string inside a source map's `mappings` field that records the correspondence between positions in generated output and positions in original source files. Each segment of the string encodes a generated column, source file index, original line, original column, and optionally a names index. Decoding `mappings` is how debuggers reconstruct which original line a generated line came from.

---

## minification

The process of reducing JavaScript file size by removing whitespace, shortening identifiers, eliminating dead code, and applying other size-reducing transforms. Babel itself does not minify by default; dedicated tools like Terser or esbuild are used for that. Some Babel plugins (e.g., `babel-plugin-minify`) add minification transforms, but they are less battle-tested than standalone minifiers.

---

## node (AST node)

A single element in an Abstract Syntax Tree, represented as a plain JavaScript object with at least a `type` string field (e.g., `"Identifier"`, `"FunctionDeclaration"`, `"BinaryExpression"`). Nodes contain child fields that may hold other nodes, arrays of nodes, or primitive values. The full set of node shapes Babel recognizes is documented in `@babel/types`.

---

## NodePath (path)

A wrapper object created by `@babel/traverse` that pairs an AST node with its traversal context — its parent node, parent path, the key it lives under, and the current scope. Paths expose mutation methods (`path.replaceWith()`, `path.remove()`, `path.insertBefore()`) and traversal helpers (`path.get()`, `path.find()`), making them the primary API surface plugins interact with rather than raw nodes.

---

## plugin

The fundamental extension unit in Babel. A plugin is a JavaScript function that returns an object with a `visitor` property (and optionally `pre`/`post` hooks and a `name`). Babel applies plugins in order; each plugin can inspect and mutate the AST during traversal. Plugins are more granular than presets — a preset is typically a curated collection of plugins.

---

## polyfill

Code that implements a JavaScript built-in (e.g., `Promise`, `Symbol`, `Array.prototype.flat`) in environments where it is not natively available. Unlike syntax transforms, polyfills run at runtime and patch the environment. Babel itself handles syntax; polyfilling built-ins requires a separate library like core-js and is wired in via `@babel/preset-env`'s `useBuiltIns` option.

---

## preset

A shareable, named collection of Babel plugins (and sometimes parser plugins and configuration defaults) bundled as a single npm package. Presets let projects opt into a curated transformation set with one config entry rather than listing every plugin individually. Examples: `@babel/preset-env`, `@babel/preset-react`, `@babel/preset-typescript`. Presets are applied in reverse order in the config array.

---

## React.createElement

The runtime function that Classic JSX compiles down to. `<MyComponent foo="bar" />` becomes `React.createElement(MyComponent, { foo: "bar" })`. This is why classic-runtime JSX required React to be in scope. The automatic runtime replaces this with the `jsx`/`jsxs` imports and removes the need to reference `React` directly.

---

## scope

In Babel's traversal model, a `Scope` object attached to each `NodePath` that models lexical scoping for the current position in the AST. It tracks all `Binding`s visible from that scope, provides helpers for generating unique identifier names (`scope.generateUid()`), and lets plugins query or rename variables without accidentally colliding with other identifiers. Scope objects form a linked-list chain mirroring the nesting of lexical scopes in the source.

---

## source map

A JSON file (or inline data URL) that maps positions in generated/minified output back to positions in the original source. Browsers and debuggers use source maps to show original code in stack traces and breakpoints. Babel generates standard v3 source maps; the format is defined by the Source Map Specification maintained by the TC39 source-map working group.

---

## sourceMappingURL

A comment appended to the bottom of a generated file that tells the browser or debugger where to find the source map. It looks like `//# sourceMappingURL=bundle.js.map` for an external file, or `//# sourceMappingURL=data:application/json;base64,...` for an inline source map. Build tools write this comment automatically when source map generation is enabled.

---

## sourcesContent

An optional field in a source map JSON object that embeds the full text of each original source file directly inside the map. When present, debuggers can display original source code without fetching the originals from a server. Babel can be configured to include or exclude `sourcesContent` depending on the use case.

---

## source-to-source compiler

A compiler whose input and output are both source code in a high-level language, as opposed to native machine code or bytecode. Babel is a source-to-source compiler: it reads JavaScript (or TypeScript/JSX) text and outputs JavaScript text. Also called a transpiler.

---

## swc

A Rust-based JavaScript/TypeScript compiler designed as a fast drop-in replacement for Babel. It supports most common Babel transforms and is significantly faster due to native execution. The trade-off is that swc does not support the full Babel plugin API (plugins must be written in Rust or via a limited JavaScript plugin interface), so projects with custom Babel plugins may not be able to migrate directly.

---

## syntax plugin

A Babel plugin that only enables a parser feature so that Babel can parse unfamiliar syntax without throwing an error, but does not actually transform that syntax. For example, `@babel/plugin-syntax-decorators` lets Babel parse decorator syntax so that other plugins can then act on those nodes. Transform plugins usually automatically enable their corresponding syntax plugin.

---

## targets

The set of browser versions, Node versions, or other environments a project is compiled for, declared in `@babel/preset-env` config or in a browserslist config. Babel uses targets to determine which modern syntax is already supported natively (and thus doesn't need transformation) and which requires downleveling. Example: `{ "targets": { "chrome": "90", "firefox": "88" } }`.

---

## tokenization

The first sub-step inside parsing, where raw source text is broken into a flat sequence of tokens — keywords, identifiers, operators, string literals, punctuation, etc. — before the parser builds the AST from those tokens. Babel's parser handles tokenization internally; you rarely interact with tokens directly unless writing a custom parser plugin.

---

## transform plugin

A Babel plugin that both enables a syntax parser feature and provides visitor logic to rewrite that syntax into something else. For example, `@babel/plugin-transform-arrow-functions` enables arrow-function syntax parsing and rewrites each arrow function into a regular `function` expression. Most of the transforms in `@babel/preset-env` are composed of individual transform plugins.

---

## transformSync

A synchronous API on `@babel/core` that accepts source code (as a string) plus options, runs the full parse → traverse → generate pipeline, and returns an object containing `{ code, map, ast }`. Used in Node scripts, custom build tooling, and test utilities. `transformAsync` is the Promise-based equivalent; `transformFile` / `transformFileAsync` accept file paths.

---

## transpiler

Informal synonym for source-to-source compiler. In the JavaScript ecosystem "transpiler" is used specifically for tools that convert between language dialects or syntax versions — e.g., ES2022 to ES5, TypeScript to JavaScript, JSX to plain JS. Babel is the canonical JavaScript transpiler, though swc and esbuild cover overlapping territory.

---

## tree-shaking

A dead-code elimination technique performed by bundlers (Rollup, webpack, esbuild) that removes exported module members that are never imported anywhere in the dependency graph. Babel itself does not tree-shake; it operates file-by-file. However, Babel's output must preserve ES module `import`/`export` syntax (rather than converting to CommonJS) for bundlers to perform tree-shaking. Setting `@babel/preset-env`'s `modules` option to `false` preserves ESM syntax.

---

## tsc

The TypeScript compiler CLI. Unlike Babel, `tsc` performs full type checking in addition to emitting JavaScript. In projects that use Babel for compilation speed, `tsc --noEmit` is run separately (often in CI) purely for type checking. See also isolatedModules.

---

## tuple options form

A pattern in Babel config arrays where a plugin or preset is specified as a two-element array `[pluginName, optionsObject]` instead of a bare string. For example, `["@babel/preset-env", { "targets": "> 0.5%" }]`. The options object is passed to the plugin/preset factory function. A three-element form `[name, options, name-string]` is also valid and lets you apply the same plugin twice with different options by giving each instance a unique name.

---

## type erasure

The approach `@babel/preset-typescript` takes to handling TypeScript: it simply removes all type annotations, `interface` declarations, `type` aliases, and other type-only constructs from the source, leaving behind valid JavaScript. No type checking is performed. This is fast but means type errors will not cause compilation to fail — a separate `tsc` invocation is required for that.

---

## usage mode (`useBuiltIns: "usage"`)

A polyfill injection strategy for `@babel/preset-env` in which Babel statically analyzes each file and injects only the specific core-js imports needed for the built-ins actually used in that file, limited to what the target environments are missing. This produces smaller bundles than entry mode because unused polyfills are never included. It is a best-effort static analysis, not a guarantee of completeness.

---

## visitor pattern

A design pattern where logic is separated from the data structure it operates on by providing a "visitor" object whose methods are dispatched based on the type of each node visited. In Babel, a visitor is a plain object mapping AST node type names to handler functions: `{ Identifier(path) { ... }, FunctionDeclaration: { enter(path) {}, exit(path) {} } }`. `@babel/traverse` calls the appropriate handler as it walks the AST.

---

## VLQ encoding (Variable-Length Quantity)

A base64-encoded, variable-width integer format used in the `mappings` field of source maps. Each segment is a sequence of base64 characters encoding signed integers of arbitrary magnitude, using continuation bits to span multiple characters. Babel's source map emitter encodes positions in VLQ; consumers (browsers, tools) decode VLQ to reconstruct the original-to-generated position mapping.

---

*This dictionary reflects the Babel ecosystem as understood through training data up to mid-2025. Always cross-reference with the official Babel documentation at [babeljs.io](https://babeljs.io) for the current state of any API, plugin, or option.*
