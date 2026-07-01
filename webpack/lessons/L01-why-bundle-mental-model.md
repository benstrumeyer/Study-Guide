# Why a Bundler Exists and the Mental Model
> **The problem before the solution**: browsers couldn't resolve dependencies between files, so someone had to stitch them together — that job belongs to webpack.

**Tier:** Beginner  ·  **Lesson handle:** Take a folder of three hand-written `<script>` tags with implicit ordering dependencies, install webpack + webpack-cli, add a single entry, and produce one working `bundle.js` loaded by one `<script>` tag — then explain in plain English what webpack did to those three files.

---

## Intuition

Imagine you are building a house and you have hired three subcontractors: one for plumbing, one for electrical, and one for drywall. Each of them arrives with their own truck full of materials. Plumbing has to go in before drywall. Electrical has to go in before drywall too. The two of them can work somewhat in parallel, but drywall cannot start until both are done.

Now imagine the project manager goes on vacation and nobody coordinates arrivals. Drywall shows up first. They start hammering. Plumbing arrives an hour later and says "we needed to run pipes through those walls." The whole thing has to be torn apart and redone.

That is almost exactly the situation you were in when you wrote JavaScript for browsers in 2010.

You had multiple `.js` files. Each file assumed certain global variables had already been set up by the file that came before it. You had to list the `<script>` tags in precisely the right order, and if you got it wrong, the browser would try to run code that referenced things that did not exist yet, and you would get a cascade of `undefined is not a function` errors. If your project had twenty files, you had twenty `<script>` tags, each fetching a separate HTTP request, and the browser had to finish — or at least parse — each one before your app could start. Slow networks made this excruciating.

The other problem was the global scope. Every variable declared at the top level of any of those files landed in `window`. If one library called its utility function `utils` and another library also called theirs `utils`, the second one silently overwrote the first. Finding that bug was miserable.

A bundler is the project manager who comes back from vacation, reads all the blueprints, figures out the correct order, and then delivers one complete pre-assembled package to the worksite. The browser gets one file — or a small, deliberate set of files — that already has everything stitched together in the right order, with no global-scope collisions, and no guesswork.

Webpack is that project manager. You point it at your entry point (the "blueprint cover page"), it reads every `import` and `require` statement it finds, follows each one to the file it refers to, reads *that* file's imports, and keeps going until it has seen everything. It builds a directed graph of who depends on whom, figures out the correct evaluation order, and emits one (or more) bundles. The browser loads the bundle. Done.

---

## What's Actually Happening

### The problem in precise terms

A browser's JavaScript engine, when you give it a plain `<script src="app.js">`, evaluates that file in isolation. Before ES Modules were broadly supported and performant (roughly 2018–2019 and beyond), there was no native way for one script to declaratively import another and have the browser resolve that dependency automatically at page load. People either concatenated files manually, used server-side templating to inject scripts in order, or relied on AMD/CommonJS module systems that needed a runtime loader (like RequireJS) shipped to the browser.

ES Modules (`import`/`export` syntax natively in the browser) do exist now, but they come with their own set of tradeoffs in production: hundreds of round-trip requests for a large dependency graph, no support for the non-standard `require()` calls used throughout the Node.js ecosystem, and no built-in dead-code elimination or optimization. A bundler handles all of that at build time rather than asking the browser to do it at runtime.

### What webpack does, step by step

1. **Start at the entry point.** You tell webpack which file is the root of your application — the top of the dependency graph. Often this is `src/index.js`.

2. **Parse the file for dependencies.** Webpack reads the file and identifies every `import` or `require()` call. Each one is a directed edge in the graph: "this file needs that file."

3. **Resolve each dependency to a file on disk.** Given `import './math'`, webpack follows a resolution algorithm (covered in depth in L04) to find the actual file — `math.js`, `math/index.js`, etc.

4. **Recurse.** Each resolved file is itself parsed for its own dependencies. The process continues until every reachable file has been visited. The result is the **dependency graph**: a complete map of every module the application uses and how they relate.

5. **Assign each module an ID.** Internally, webpack gives each module an identifier it can reference at runtime.

6. **Emit the bundle.** Webpack writes the output — by default `dist/main.js` — which contains all the modules' code wrapped in a small runtime that handles the module system (requiring modules by ID, executing them in the right order, caching results so a module's code only runs once even if two other modules import it).

The output file is ordinary JavaScript the browser can execute with a single `<script>` tag. No runtime loader required. No ordering anxiety. No global-scope collisions, because each module's code lives inside a function scope inside the bundle wrapper.

### The dependency graph is the key idea

Everything webpack does — code splitting, tree-shaking, caching, chunk optimization — builds on the dependency graph. If you understand that webpack's fundamental job is to build and then traverse this graph, the rest of the API will make sense. Every lesson in this curriculum is really a lesson about what you can tell webpack to do *with* that graph.

### Bundler vs transpiler vs task runner

These three categories of tool get conflated constantly. Here is the precise distinction:

**Transpiler (Babel, tsc):** A transpiler takes one file in, produces one file out. It transforms the *syntax* of that file — turning ES2022 syntax into ES5, or TypeScript into plain JavaScript. It does not know or care about your dependency graph. It does not concatenate files. It does not know what `import` statements mean in terms of file resolution; it typically just leaves them alone or converts them to `require()` calls.

**Task runner (Gulp, Grunt):** A task runner is a scripting harness. You describe a sequence of steps — "take these files, run them through this function, write the result here" — and the runner executes that pipeline. It has no built-in understanding of modules or dependency graphs. It can invoke a transpiler or a bundler as one of its steps, but it has no opinions about module relationships itself.

**Bundler (webpack, Rollup, esbuild, Parcel):** A bundler understands the dependency graph. It starts from an entry, resolves imports, builds the graph, and emits output that is optimized for delivery to a runtime (the browser or Node). It may invoke transpilation internally (webpack does this via loaders, covered in L03), but the defining characteristic is graph-awareness.

In practice, many projects use all three in combination: a task runner orchestrates the overall pipeline, a bundler handles the module graph and output, and a transpiler is invoked by the bundler on each file as it processes it. Knowing which tool is responsible for which concern makes debugging enormously faster.

---

## The Workflow (Copy This)

Work through this exactly once, even if you have used webpack before. Doing it by hand from scratch burns the mental model in.

### Step 1: Set up the "before" state — the broken old way

Create a fresh directory and set up three files that simulate the pre-bundler world.

```
mkdir bundle-demo
cd bundle-demo
```

Create `math.js`:

```js
// math.js
// This has to load BEFORE app.js, or app.js blows up.
var add = function(a, b) { return a + b; };
var multiply = function(a, b) { return a * b; };
```

Create `logger.js`:

```js
// logger.js
// This has to load BEFORE app.js too.
var log = function(label, value) {
  console.log(label + ': ' + value);
};
```

Create `app.js`:

```js
// app.js
// Assumes 'add', 'multiply', and 'log' already exist on window.
var result = add(3, 4);
log('3 + 4', result);

var product = multiply(6, 7);
log('6 * 7', product);
```

Create `index.html` (the fragile version):

```html
<!DOCTYPE html>
<html>
  <head><title>Before Webpack</title></head>
  <body>
    <!-- ORDER MATTERS. Swap any two of these and app.js breaks. -->
    <script src="math.js"></script>
    <script src="logger.js"></script>
    <script src="app.js"></script>
  </body>
</html>
```

Open this in a browser. It works. Now swap `app.js` above `math.js` in the HTML and reload. You will see the error. That fragility is the problem webpack solves.

Put the HTML tags back in the correct order before moving on.

### Step 2: Convert to ES Module syntax

Webpack works with explicit imports and exports. Rewrite the three JS files to declare their dependencies explicitly rather than relying on global scope.

`math.js`:

```js
// math.js
export function add(a, b) { return a + b; }
export function multiply(a, b) { return a * b; }
```

`logger.js`:

```js
// logger.js
export function log(label, value) {
  console.log(label + ': ' + value);
}
```

`app.js`:

```js
// app.js — this is now the entry point
import { add, multiply } from './math.js';
import { log } from './logger.js';

const result = add(3, 4);
log('3 + 4', result);

const product = multiply(6, 7);
log('6 * 7', product);
```

Notice: `app.js` now *declares* what it needs. The ordering anxiety is gone — if you import from `math.js`, webpack will ensure `math.js` is processed before `app.js`'s code runs, regardless of which file you listed first.

### Step 3: Initialize a package and install webpack

```
npm init -y
npm install --save-dev webpack webpack-cli
```

This installs two packages:
- `webpack` — the core bundler
- `webpack-cli` — the command-line interface that lets you run `npx webpack`

The `--save-dev` flag records them as development dependencies, since the browser never needs them at runtime.

### Step 4: Run webpack with zero configuration

Here is the remarkable thing about webpack's defaults: if your entry file is `src/index.js`, you do not need a config file at all for the simplest case. But for this lesson, your entry file is `app.js` in the root. Tell webpack explicitly:

```
npx webpack --entry ./app.js --output-path ./dist --mode development
```

You will see output like:

```
asset main.js [size] [built]
./app.js [built]
./math.js [built]
./logger.js [built]
```

Webpack has:
1. Started at `app.js`
2. Found imports for `./math.js` and `./logger.js`
3. Resolved both to files on disk
4. Bundled all three into `dist/main.js`

### Step 5: Update index.html to use the bundle

```html
<!DOCTYPE html>
<html>
  <head><title>After Webpack</title></head>
  <body>
    <!-- One script tag. No ordering anxiety. No globals. -->
    <script src="dist/main.js"></script>
  </body>
</html>
```

Open this in a browser. Open the console. You will see:

```
3 + 4: 7
6 * 7: 42
```

### Step 6: Look inside the bundle (optional but highly recommended)

Open `dist/main.js`. In development mode, webpack emits a human-readable (though verbose) output. You will see your three modules' code wrapped in webpack's runtime scaffolding, each in its own scope, with a module registry that maps IDs to module-execution functions. This is what "bundled" means in concrete terms.

---

## Produce the Artifact

By the end of this lesson you should have a directory that looks like this:

```
bundle-demo/
  app.js            ← entry point (imports from math and logger)
  math.js           ← exports add, multiply
  logger.js         ← exports log
  index.html        ← loads dist/main.js with ONE <script> tag
  package.json      ← has webpack + webpack-cli in devDependencies
  dist/
    main.js         ← the bundle webpack emitted
```

The deliverable is `dist/main.js` being loadable in a browser with visible console output proving all three source files were correctly included.

You should also be able to answer these questions without looking anything up:

1. What happens if you delete `dist/main.js` and reload `index.html`? (The page fails — the bundle must be regenerated by running webpack again.)
2. What happens if you move `import { add } from './math.js'` from `app.js` to a fourth file and import that fourth file from `app.js`? (Webpack follows the import chain and includes the fourth file and `math.js` in the bundle automatically.)
3. What would happen if you did NOT use modules and instead kept the global-variable version — would webpack still bundle it? (Yes, but you would lose the safety guarantees. The three files would still be concatenated, but global-scope collisions would still be possible.)

---

## Pitfalls

### Pitfall 1: Running `webpack` instead of `npx webpack`

**Symptom:** `webpack: command not found` or Windows equivalent.

**Why it happens:** Webpack is installed locally (in `node_modules/.bin`), not globally. Your shell's PATH does not include `node_modules/.bin` by default.

**Fix:** Always use `npx webpack` to run the locally installed version, or add a script to `package.json`:

```json
"scripts": {
  "build": "webpack --entry ./app.js --output-path ./dist --mode development"
}
```

Then run `npm run build`. npm scripts automatically include `node_modules/.bin` in PATH.

### Pitfall 2: Forgetting `--mode` and getting a warning

**Symptom:** Webpack prints a warning: "The 'mode' option has not been set..."

**Why it happens:** Without `mode`, webpack does not know whether to optimize for readability (development) or for file size (production). It still runs, but the warning is noisy and the defaults may not be what you want.

**Fix:** Always pass `--mode development` or `--mode production`. In a later lesson (L02) you will see how to set this in a config file instead.

### Pitfall 3: Using `require()` syntax inconsistently

**Symptom:** Some imports work; others cause a "Module not found" error or a syntax error.

**Why it happens:** You have mixed `import`/`export` (ESM) syntax with `require()`/`module.exports` (CommonJS). Webpack can handle both, but it cannot parse ESM `import` inside a file that Node.js expects to treat as a script (e.g., a `.cjs` file, or a file in a package with `"type": "commonjs"` and no special config).

**Fix:** For this lesson, use only `import`/`export` throughout. When you encounter CommonJS in future lessons (from third-party packages), webpack handles the interop automatically.

### Pitfall 4: Relative import paths missing the `./`

**Symptom:** `Module not found: Error: Can't resolve 'math'`

**Why it happens:** `import { add } from 'math'` tells webpack to look in `node_modules` for a package named `math`. `import { add } from './math'` tells it to look for a file relative to the current file. Without `./`, webpack looks in entirely the wrong place.

**Fix:** Imports of your own files always need the `./` (or `../`) prefix. Only package names (things you installed from npm) skip the prefix.

### Pitfall 5: Editing source files but serving the old bundle

**Symptom:** You change `math.js`, reload the browser, but the behavior does not change.

**Why it happens:** The browser is loading `dist/main.js`, which was generated from the old source files. Webpack does not watch for changes by default; you have to re-run it.

**Fix:** Run `npx webpack --watch` (or the equivalent `--watch` flag in your npm script) to have webpack automatically rebuild whenever a source file changes. In later lessons (L09) you will learn about the dev server, which is faster and handles browser reloading automatically.

### Pitfall 6: Confusing the entry file with index.html

**Symptom:** You pass `index.html` as the entry point and get an error.

**Why it happens:** Webpack's entry is a JavaScript (or TypeScript) module, not an HTML file. It does not know how to parse HTML as a dependency graph root by default.

**Fix:** The entry is always a JS/TS file. HTML is handled separately, either by hand (as in this lesson) or by a plugin like HtmlWebpackPlugin (introduced in L02).

---

## Terms Used

**Module:** A single file (typically `.js`) that explicitly declares what it exports (makes available to other files) and what it imports (needs from other files). Before bundlers, "modules" in the browser were a convention imposed by libraries like RequireJS. With ES Modules, they are part of the language specification.

**Bundle:** The output file (or files) that webpack produces. A bundle contains the code from multiple source modules stitched together with a small runtime that handles the module system.

**Entry point:** The module where webpack begins building the dependency graph. Everything the entry imports, and everything *those* imports import, will end up in the output.

**Dependency graph:** The directed graph webpack builds by following imports from the entry. Each node is a module; each edge is an import relationship. The graph determines what gets included in the bundle and in what order modules are evaluated.

**Asset:** Any file that webpack processes or emits — JS files, but also (with the right configuration) CSS, images, fonts, etc. In webpack's vocabulary, assets are what flows through the build and lands in the output directory.

**Build time vs. runtime:** Build time is when webpack runs — on your machine or a CI server — before the browser ever sees anything. Runtime is when the browser executes the bundle. Webpack transforms your source at build time so that the browser's runtime experience is fast and safe.

**Bundler:** A tool that understands module dependencies, builds a dependency graph starting from an entry point, and emits optimized output for a target environment (usually the browser). Examples: webpack, Rollup, esbuild, Parcel.

**Transpiler:** A tool that transforms the syntax of one file at a time, without knowledge of module relationships. Examples: Babel (modern JS to older JS), TypeScript compiler (TS to JS).

**Task runner:** A scripting harness that sequences build steps. It has no built-in understanding of module graphs. Examples: Gulp, Grunt, plain npm scripts.

**`dist/`:** Short for "distribution" — the conventional name for the directory that holds webpack's output. The contents of `dist/` are what you deploy to a web server.

**`devDependencies`:** npm packages listed in `package.json` under `devDependencies` are needed during development and the build process, but not at runtime in the browser. Webpack and webpack-cli belong here.

---

## Going Deeper

### What to study next

- **The shape of `webpack.config.js`:** Right now you are passing everything on the command line (`--entry`, `--output-path`, `--mode`). As soon as your configuration has more than two or three options, you want a config file. L02 walks through `entry`, `output`, and `mode` in the config file, explains what `mode` changes under the hood, and introduces multi-entry builds.

- **What happens inside the bundle:** Open `dist/main.js` and read it carefully. You will see a pattern like `__webpack_require__` — webpack's internal module system. Understanding this output makes every other concept clearer. The official webpack documentation includes a section on "Modules" that explains the runtime in detail.

- **Why the order of `<script>` tags mattered historically:** The MDN article on JavaScript module history and the original CommonJS specification (published around 2009) are good primary sources for understanding the problem era.

- **npm and `package.json`:** If the `npm init -y` and `npm install --save-dev` steps felt like magic, spend time with the npm documentation on `package.json`. Understanding what npm does is a prerequisite for understanding the entire build toolchain.

### Bridge to L02

You just ran webpack entirely from the command line. That works, but the moment your project needs more than two or three options, the command becomes unwieldy and hard to share with teammates. L02 introduces `webpack.config.js` — the standard file where all these options live — and covers the three most important keys (`entry`, `output`, `mode`) in depth. It also shows you how `mode: 'production'` silently activates minification and other optimizations that `mode: 'development'` deliberately leaves off, and why that distinction matters from day one.
