# What Babel Is and Why It Exists

> **Source in, source out**: Babel reads JavaScript and writes JavaScript — it just writes an older dialect that more environments can understand.

**Tier:** Beginner  ·  **Lesson handle:** Take a tiny modern `.js` file (arrow function, `const`, template literal) through the Babel REPL and CLI; read the ES5 output line by line and explain every change.

---

## Intuition

Imagine you wrote a letter in contemporary English — slang, contractions, modern idioms — and need to mail it to someone who learned English from a textbook printed in 1960. They can speak the language, but they will not understand "gonna," "selfie," or "DM me." You would hire a translator to rewrite your letter in plain, formal English that the 1960 reader can parse without confusion. The meaning stays identical; only the surface form changes.

Babel is that translator, but for JavaScript.

You write JavaScript using the syntax introduced in ES2015 (ES6) and later — arrow functions, `const`, template literals, optional chaining, nullish coalescing, class fields, and everything else. Older browsers and older versions of Node.js were shipped before those features existed. They do not understand the grammar. When your script arrives in Internet Explorer 11 — or in a Node.js version that predates a particular feature — the engine throws a `SyntaxError` before it can run a single line of your code.

Babel's job is to rewrite your modern source file into an equivalent file using only syntax the target environment already speaks. No meaning is lost. No runtime behavior changes. The output is plain, boring, compatible JavaScript — the kind a browser from 2012 can parse and execute correctly.

Here is the key insight that this whole lesson is building toward:

**Babel is a source-to-source compiler.** It reads text, converts it to an internal representation, transforms that representation, and writes text back out. Input is JavaScript. Output is also JavaScript. It is not a bundler (it does not combine files). It is not a type checker (it does not validate your types). It is purely a syntax rewriter.

Hold that mental model. Everything else — presets, plugins, polyfills, source maps — is detail layered on top of it.

---

## What's Actually Happening

### The problem: JavaScript moves faster than engines do

The ECMAScript specification — the document that defines JavaScript — adds new syntax roughly once a year. Browser vendors and Node.js maintainers implement that syntax over time, but:

1. Users do not update their browsers instantly.
2. Corporate or embedded environments lock browser versions for years.
3. A new Node.js syntax feature does not exist in older Node.js LTS versions that production servers may be running.

The gap between "what the spec allows" and "what deployed engines support" can be several years wide. Babel was created to let developers write modern code today, then ship code that works across that entire range of engines.

### Babel is a transpiler

The word "transpiler" (a portmanteau of "translate" and "compiler") refers to a compiler whose target language is a different dialect of the same language rather than a lower-level language. A traditional compiler turns C into machine code. Babel turns ES2022 JavaScript into ES5 JavaScript. Both are compilers. Babel is specifically a source-to-source compiler, or transpiler.

### The critical distinction: syntax vs. built-ins

This is the single most important thing this lesson teaches, and it will clarify every confusing Babel error or unexpected runtime failure you encounter going forward.

**Syntax** is grammar. It is the set of token sequences the parser is willing to accept. Arrow functions, `const`, template literals, `class`, `async`/`await`, optional chaining (`?.`), nullish coalescing (`??`), destructuring, spread (`...`) — these are all syntax. If the engine does not recognize the grammar, it throws a `SyntaxError` before running anything.

**Built-ins** (also called "features" or "runtime APIs") are objects, methods, and functions that must already exist in the global environment at runtime. `Promise`, `Map`, `Set`, `Symbol`, `Array.prototype.includes`, `Object.assign`, `fetch`, `queueMicrotask` — these are built-ins. They are not syntax. A browser that predates `Promise` has no `SyntaxError` on `new Promise(...)` — it has a `ReferenceError` or `TypeError` at runtime because `Promise` simply is not defined.

**Babel transforms syntax. It does not supply built-ins.**

This is where beginners burn time. You configure Babel, your project compiles without errors, you open it in an old browser, and it still crashes — because you used `Array.prototype.includes` and the old browser does not have that method. That crash is not a Babel failure. Babel correctly rewrote every piece of syntax. The missing piece is a *polyfill* — a runtime library (typically `core-js`) that adds the missing built-in methods and globals before your code runs.

Think of it this way: Babel is the translator who rewrites your letter's sentence structure. A polyfill is a glossary you staple to the front of the letter that defines words the 1960 reader has never seen. Both are needed; they solve different problems.

The distinction looks like this in code:

```js
// Syntax — Babel rewrites this
const greet = (name) => `Hello, ${name}!`;

// Built-in — Babel does NOT add this
const found = [1, 2, 3].includes(2);
```

After Babel runs (targeting ES5), the first line is rewritten. The second line may appear almost unchanged in the output — Babel has no idea whether your target environment has `Array.prototype.includes`. Supplying that method is a polyfill's job. (You will learn how to configure polyfills with `@babel/preset-env` and `core-js` in Lesson 6.)

### Where Babel sits in the toolchain

A typical modern front-end build pipeline looks like this:

```
Your source files (.js, .jsx, .ts)
        |
        v
    [Babel]          <- rewrites syntax, transforms JSX, strips types
        |
        v
  Transformed .js files (ES5 or ES2015+, depending on targets)
        |
        v
  [Bundler]          <- webpack, Rollup, esbuild, Vite, etc.
     (resolves imports, combines files, tree-shakes)
        |
        v
    bundle.js
        |
        v
[Browser / Node.js]  <- executes the bundle
```

Babel almost always runs *before* the bundler, not instead of it. Many bundlers integrate Babel via a loader or plugin (e.g., `babel-loader` for webpack). Babel handles the syntax rewriting; the bundler handles module resolution, code splitting, and asset optimization.

For server-side Node.js projects, Babel may run as part of a build step that produces plain `.js` files, or it may run on-the-fly via `@babel/register` during development. The pipeline is simpler — no bundler — but the role is identical: rewrite syntax so the runtime can execute it.

---

## The Workflow (copy this)

This procedure takes you through the Babel REPL in the browser (no install needed) and then through the CLI (a real, repeatable build). Do both in order. Do not skip the REPL — reading the output side-by-side with the input is the fastest way to build the mental model.

### Part A: Babel REPL (browser, zero setup)

**Step 1.** Open [babeljs.io/repl](https://babeljs.io/repl) in your browser.

**Step 2.** In the left panel (source), paste this input:

```js
const greet = (name) => {
  return `Hello, ${name}! You have ${2 + 2} messages.`;
};

const result = greet("world");
console.log(result);
```

**Step 3.** On the left sidebar, find the **Presets** section. Enable `env`. This activates `@babel/preset-env` with default targets (broad compatibility, roughly ES5).

**Step 4.** Read the right panel (output). You will see something like:

```js
"use strict";

var greet = function greet(name) {
  return "Hello, " + name + "! You have " + (2 + 2) + " messages.";
};

var result = greet("world");
console.log(result);
```

Do not move on until you can explain every difference. The next section does this line by line.

**Step 5.** In the source panel, add this line at the bottom:

```js
const found = [1, 2, 3].includes(2);
```

Look at the output. Notice that `includes` is passed through unchanged. Babel does not touch it. This is the syntax/built-in distinction in action.

### Part B: CLI (real build)

**Step 6.** Create a new directory and initialize a Node project:

```bash
mkdir babel-intro && cd babel-intro
npm init -y
```

**Step 7.** Install Babel core, the CLI, and the env preset:

```bash
npm install --save-dev @babel/core @babel/cli @babel/preset-env
```

**Step 8.** Create a Babel config file at the project root named `babel.config.json`:

```json
{
  "presets": [
    [
      "@babel/preset-env",
      {
        "targets": "> 0.25%, not dead"
      }
    ]
  ]
}
```

The `targets` string is a Browserslist query meaning "browsers with more than 0.25% global usage that are still actively maintained." This is a reasonable default. You will learn to tune it precisely in Lesson 5.

**Step 9.** Create `src/greet.js` with the same source from Step 2 plus the `includes` line:

```js
const greet = (name) => {
  return `Hello, ${name}! You have ${2 + 2} messages.`;
};

const result = greet("world");
console.log(result);

const found = [1, 2, 3].includes(2);
console.log(found);
```

**Step 10.** Run Babel from the command line:

```bash
npx babel src --out-dir dist
```

**Step 11.** Open `dist/greet.js`. The content should match what the REPL produced. If you see the modern syntax unchanged, verify that `babel.config.json` is at the project root (not inside `src/`) and that you installed the packages in Step 7.

**Step 12.** Run the output directly with Node to confirm it executes:

```bash
node dist/greet.js
```

You should see:

```
Hello, world! You have 4 messages.
true
```

You now have a working Babel build pipeline.

---

## Produce the Artifact

Here is the annotated diff — the artifact this lesson produces. Study each change until you can explain it without reading the notes.

### Input (ES2015+)

```js
const greet = (name) => {
  return `Hello, ${name}! You have ${2 + 2} messages.`;
};

const result = greet("world");
console.log(result);
```

### Output (ES5 — what Babel writes)

```js
"use strict";

var greet = function greet(name) {
  return "Hello, " + name + "! You have " + (2 + 2) + " messages.";
};

var result = greet("world");
console.log(result);
```

### Line-by-line explanation

**`"use strict";`**

Babel adds this automatically when it transforms ES modules or when `preset-env` is configured to target environments that benefit from strict mode. Strict mode disables several JavaScript footguns (silent errors become thrown errors, `with` is forbidden, duplicate parameter names are disallowed). Older engines support strict mode via this pragma even when they do not support ES6 syntax.

**`var greet = function greet(name) { ... }`**

Two transformations happened here:

1. `const` became `var`. In ES5 there is no `const`. Block scoping — the semantic difference between `const`/`let` and `var` — is partially preserved by Babel, but the keyword itself must be `var` because that is all ES5 parsers accept.

2. The arrow function `(name) => { ... }` became a named function expression `function greet(name) { ... }`. Arrow functions do not exist in ES5. More importantly, arrow functions have a different `this` binding than regular functions — they capture `this` from the surrounding lexical scope rather than receiving a new `this` at each call site. Babel must preserve that semantic when it rewrites. In this simple case no `this` is used inside the function, so a plain `function` expression is sufficient. When `this` is used inside an arrow function, Babel typically introduces a `var _this = this;` variable in the outer scope and replaces references to `this` inside the function with `_this`. That is the transform doing the right thing — not just changing keywords, but preserving semantics.

**`"Hello, " + name + "! You have " + (2 + 2) + " messages."`**

The template literal `` `Hello, ${name}! You have ${2 + 2} messages.` `` became string concatenation with `+`. Template literals are syntax — they require an ES6 parser. ES5 only has string literals delimited by `"` or `'`. Babel evaluates the structure of the template at compile time and unrolls it into concatenation that produces the identical runtime string.

Notice that `(2 + 2)` is preserved as an expression rather than being folded to `4`. Babel is a faithful rewriter, not an optimizer. It does not evaluate expressions — that is the job of a minifier or optimizer like Terser.

**`var result = greet("world");`**

Again, `const` becomes `var`. The function call `greet("world")` is unchanged — calling a function is valid ES5 syntax; only the way `greet` was *defined* needed rewriting.

**`console.log(result);`**

Unchanged. `console.log` is a built-in. Babel does not touch it. If your target environment has no `console`, that is a separate concern (and a polyfill or shim would address it, not Babel).

---

## Pitfalls

### Pitfall 1: Forgetting that Babel does not polyfill built-ins

**Symptom:** Your code compiles cleanly but crashes at runtime with `TypeError: [something] is not a function` or `ReferenceError: Promise is not defined`.

**What happened:** You used a built-in (`Promise`, `fetch`, `Array.prototype.flat`, `Object.fromEntries`, etc.) and expected Babel to supply it.

**Fix:** Babel only rewrites syntax. To add missing built-ins, install `core-js` and configure `useBuiltIns` on `@babel/preset-env`, or import polyfills explicitly. This is covered in detail in Lesson 6. For now, recognize the error type — a runtime `TypeError`/`ReferenceError` on a known API is almost always a missing polyfill, not a Babel misconfiguration.

### Pitfall 2: Config file not found / wrong location

**Symptom:** Running `npx babel src --out-dir dist` produces output that looks identical to input — the modern syntax is not transformed.

**What happened:** Babel did not find a config file, so it ran with no transforms and echoed the source unchanged. Babel will not error on a missing config — it silently does nothing.

**Fix:** Ensure `babel.config.json` (or `.babelrc.json` for project-scoped config) is in the *project root* — the directory from which you run the `npx babel` command. `babel.config.json` is the recommended format for monorepo-safe, project-wide configuration. If you name the file `.babelrc` without the `.json` extension, make sure to use valid JSON5 syntax. You will learn the full config file resolution algorithm in Lesson 2.

### Pitfall 3: Forgetting to install `@babel/preset-env`

**Symptom:** Babel throws `Error: Cannot find module '@babel/preset-env'` when you run the CLI.

**What happened:** You referenced the preset in `babel.config.json` but did not install it as a dev dependency.

**Fix:**

```bash
npm install --save-dev @babel/preset-env
```

Each preset and plugin is a separate npm package. `@babel/core` and `@babel/cli` are the base — they provide the pipeline machinery but zero transforms. Presets and plugins are what actually rewrite the code.

### Pitfall 4: Confusing Babel with a bundler

**Symptom:** You run Babel expecting it to resolve `import` statements and produce a single bundle. Instead you get multiple files in `dist/`, and the browser errors on `import` because your browser either does not support ES modules or you are not using a module-capable server.

**What happened:** Babel transforms file by file. It does not resolve cross-file `import` paths. That is the bundler's job.

**Fix:** Use Babel inside a bundler (webpack, Rollup, Vite) via the appropriate loader or plugin, or add a bundler step after Babel. Alternatively, if you are targeting a modern Node.js environment that supports ES modules natively, you may not need Babel to transform `import` at all — configure `@babel/preset-env` with `"modules": false` to leave module syntax untouched and let the runtime handle it.

### Pitfall 5: Expecting Babel to check types

**Symptom:** You add TypeScript to your project, configure `@babel/preset-typescript`, and are surprised when Babel does not catch type errors.

**What happened:** Babel strips TypeScript syntax (type annotations, interfaces, `as` casts) without type-checking anything. It is not a TypeScript compiler. It is a syntax eraser for types.

**Fix:** Run `tsc --noEmit` (TypeScript's compiler in check-only mode) as a separate step in your build pipeline, alongside Babel. Lesson 7 covers this dual-tool setup in full.

### Pitfall 6: Running Babel on `node_modules`

**Symptom:** The Babel CLI is painfully slow, or it transforms things it should not.

**What happened:** You targeted a directory that includes `node_modules`, causing Babel to process thousands of already-compiled files.

**Fix:** Always exclude `node_modules` explicitly:

```bash
npx babel src --out-dir dist --ignore node_modules
```

Or, more commonly, configure your bundler's Babel loader to exclude `node_modules` in its `exclude` option. Most starter configs already do this; check if yours does.

---

## Terms Used

**Transpiler** — A compiler whose output is a different dialect of the same language rather than a lower-level language. Babel is a transpiler: JavaScript in, JavaScript out.

**Source-to-source compiler** — A synonym for transpiler. Emphasizes that both input and output are high-level source code rather than machine code or bytecode.

**Syntax** — The grammar of a language: the set of token sequences the parser will accept. New syntax (arrow functions, template literals, optional chaining) must be understood by the parser before any code runs. If the engine does not recognize it, a `SyntaxError` is thrown.

**Built-in** — A runtime value that must already exist in the global environment: `Promise`, `Map`, `Array.prototype.includes`, `fetch`, etc. Built-ins are not grammar — the engine can parse code that references them fine — but if they are absent, a `ReferenceError` or `TypeError` occurs at runtime.

**Polyfill** — A runtime library that provides a built-in that the host environment is missing. Polyfills patch the global environment so your code can call `Promise`, `includes`, etc. even on old engines. Babel does not supply polyfills; `core-js` is the library that does.

**`@babel/core`** — The package that implements Babel's three-phase pipeline (parse → transform → generate). It is the engine. It does nothing on its own without plugins or presets.

**`@babel/cli`** — A thin command-line wrapper around `@babel/core` that lets you run Babel against files and directories from a terminal.

**`@babel/preset-env`** — A preset (a curated collection of plugins) that automatically selects which syntax transforms to apply based on a declared list of target environments. You declare your targets; it decides which transforms are necessary.

**`babel.config.json`** — Babel's project-wide config file format. Placed at the project root, it is picked up regardless of which file or subdirectory Babel is currently processing. Preferred over `.babelrc` for most projects.

**ES5** — The ECMAScript 5 specification (published 2009), the last major version before ES2015 introduced the modern syntax everyone uses today. ES5 is widely used as the lowest-common-denominator compilation target because virtually every browser and Node.js version from the past decade understands it.

**`"use strict"`** — A directive that enables strict mode, a subset of JavaScript with fewer footguns. Babel adds this when transforming ES modules because the ES module specification requires strict mode semantics.

**Lexical `this`** — The rule for arrow functions: `this` inside an arrow function refers to the `this` of the enclosing code, captured at function creation time, not at call time. This is a semantic difference from regular functions that Babel must preserve when rewriting arrow functions to `function` expressions.

---

## Going Deeper

You now have the fundamental mental model: Babel is a source-to-source compiler that rewrites syntax but does not supply built-ins. You have seen it work in both the REPL and the CLI, and you can read the output and explain every change.

The two directions from here:

**Understand the build loop more deeply.** The CLI invocation you ran was one-shot — run it, get output, done. Real development needs a watch mode (rebuild on every save), a canonical config file, and clarity about which config file Babel will actually load when your project has nested directories or monorepo packages. That is Lesson 2: *Running Babel: CLI, Config Files, and the Build Loop*.

**Understand why Babel works the way it does.** Behind the transforms you just witnessed is a three-phase pipeline — parse, transform, generate — operating on an Abstract Syntax Tree rather than text. Lesson 3 (*The AST and the Three-Phase Pipeline*) opens that pipeline up, shows you what the AST looks like for your `greet` function, and explains why operating on a tree is categorically more correct than manipulating source text with regular expressions. Once you see the AST, the plugin and preset system (Lessons 4 and 5) will feel inevitable rather than arbitrary.

Either path is valid. If you are trying to get a project building first, go to Lesson 2. If you want to understand *why* before you configure anything more, go to Lesson 3.
