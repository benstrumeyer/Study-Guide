# Running Babel: CLI, Config Files, and the Build Loop

> **From playground to pipeline**: Configure Babel from scratch, understand which config file wins and why, and wire a repeatable `npm run build` that compiles a whole directory.

**Tier:** Beginner  ·  **Lesson handle:** Stand up a minimal project with `package.json`, a `babel.config.json`, and an npm `"build"` script that compiles a `src/` directory to `dist/`. Demonstrate the difference in resolution behavior between `babel.config.json` and `.babelrc` by adding a nested folder with its own override.

---

## Intuition

Imagine you have a folder of documents written in British English and you need to hand them to someone who only reads American English. You hire a translator. The translator does not staple your documents together, does not decide in what order they get read, and does not deliver them anywhere — they just convert each page one at a time, in place, and hand it back. Someone else assembles the packet and mails it.

Babel is that translator.

It reads a JavaScript file, rewrites it into a version a target environment can understand, and writes the result to disk. That's it. It does not bundle your files into one output. It does not resolve `import` statements across files. It does not start a dev server. Those jobs belong to Webpack, Vite, Rollup, or whatever orchestrator you wire in. Babel's job is narrow: transform one file, write one file.

The other half of the mental model is about instructions. When the translator sits down with a document, they need to know: which dialect are we targeting? Are there any house-style rules? Do we override anything for documents that come from the legal department versus the marketing team?

That's your config file. Babel reads it before touching any source. Everything — which plugins run, which syntax gets downleveled, which directories are treated differently — lives in that config.

Understanding these two things (Babel transforms files; config drives transforms) lets you build a real project without surprises.

---

## What's Actually Happening

### The packages involved

A working Babel setup always has at least two packages:

**`@babel/core`** is the compiler engine. It exposes the API that parses a file into an AST, runs transforms, and serializes the result back to JavaScript. You almost never call it directly; other tools call it on your behalf.

**`@babel/cli`** is the command-line interface that wraps `@babel/core`. It gives you the `babel` command, handles globbing source files, writes output to a destination directory, and optionally watches for changes. When you run `babel src/ --out-dir dist/`, the CLI is doing the orchestration — walking `src/`, handing each file to `@babel/core`, and writing the output into `dist/`.

Nothing else is strictly required to run Babel. You will almost certainly add presets and plugins (L03 and L04 cover those), but the CLI and core are the minimum.

### Config file formats and when they load

Babel supports two distinct config-resolution strategies, implemented through different file types. This is the most confusing part of Babel for beginners, and it has a concrete technical reason.

**`babel.config.json` — project-wide config (root-level)**

When Babel processes a file, it first looks for a `babel.config.json` (or `babel.config.js`, `.cjs`, `.mjs`) at the **project root** — the directory that contains your `package.json`. It does not walk up the tree looking for it; it expects it there. Once found, it applies to **every file Babel compiles in that project**, including files inside `node_modules` if you explicitly tell Babel to compile them. This is the config format recommended for monorepo roots and for most application builds.

The key rule: `babel.config.json` is loaded once, at the root, and its scope is the entire project.

**`.babelrc` / `.babelrc.json` — file-relative config (per-package)**

When Babel compiles a file, it also walks **up the directory tree from that file** looking for a `.babelrc` or `.babelrc.json`. It keeps walking up until it either finds one or hits a `package.json` boundary (the nearest directory that contains a `package.json` stops the search — Babel calls this a "package boundary"). If a `.babelrc` is found, its config is merged on top of any root config.

The key rule: `.babelrc` is scoped to the package it lives in and applies only to files within that package. A `.babelrc` in `packages/ui/` does not affect files in `packages/server/`.

```mermaid
flowchart TD
    A["Babel is about to compile a file"] --> B["Check current directory<br/>for .babelrc / .babelrc.json"]
    B --> C{"Found here?"}
    C -->|Yes| D["Merge onto the root<br/>babel.config.json and stop walking"]
    C -->|No| E{"Does this directory<br/>contain a package.json?"}
    E -->|Yes| F["Stop: package boundary reached<br/>(no .babelrc applies)"]
    E -->|No| G["Move up one directory"]
    G --> B
```
*File-relative `.babelrc` resolution: Babel walks up from the file until it finds a `.babelrc` or hits a `package.json` boundary, whichever comes first.*

**Why both exist**

In a simple single-package app, the difference barely matters. But in a monorepo with multiple packages, `babel.config.json` at the root sets shared defaults, and each package's `.babelrc` adds or overrides rules specific to that package — without one package's rules bleeding into another.

In practice for single-package apps: use `babel.config.json`. It's simpler, unambiguous, and the Babel docs explicitly recommend it for application projects.

### Config file formats: JSON vs JS

Both `babel.config.json` and `.babelrc.json` are static JSON. They cannot contain logic or dynamic values.

If you need conditional config (e.g., different presets in test vs. production), use the `.js` variants: `babel.config.js` or `.babelrc.js`. These export a function or object and can reference `process.env.NODE_ENV` or any other runtime value. The tradeoff is that JS configs are not cacheable by some build tools the same way static JSON configs are; for most projects this does not matter.

### What the config actually contains

A Babel config has three primary sections:

```json
{
  "presets": [],
  "plugins": [],
  "env": {}
}
```

- **`presets`** — ordered lists of bundled transforms. `@babel/preset-env` is the most common. (Presets run last-to-first in the array; this is covered in L04.)
- **`plugins`** — individual transforms. Run first-to-last, before presets.
- **`env`** — config overrides keyed by `NODE_ENV` value, merged into the base config when the environment matches.

Both presets and plugins can receive options using the **tuple form**: instead of a bare string `"@babel/preset-env"`, you write a two-element array `["@babel/preset-env", { "targets": "> 0.5%" }]`. The second element is the options object. This pattern comes up constantly.

### Running Babel vs. running it through a bundler

When you run `babel src/ --out-dir dist/` directly, the CLI compiles every matching file independently. The output in `dist/` mirrors the directory structure of `src/`. `import` statements in the compiled files are left as-is (or converted to `require` if you configure that) — Babel does not follow them.

When Babel runs inside Webpack via `babel-loader`, or inside Vite/Rollup via their respective plugins, the bundler drives the compilation. It resolves the module graph first, then passes each file's source through Babel, then bundles the results. Babel still only sees one file at a time; the bundler is the orchestrator. The config Babel reads is the same — `babel.config.json` at the project root — regardless of whether you're running the CLI or a bundler loader.

This means your `babel.config.json` is a single source of truth. Write it once; it works the same in your `npm run build` CLI command, your Webpack dev server, and your Jest transform.

---

## The Workflow (copy this)

Work through these steps in order. By the end you will have a working build loop and will have seen both config resolution behaviors with your own eyes.

### Step 1 — Initialize a project

```bash
mkdir babel-sandbox && cd babel-sandbox
npm init -y
```

This creates `package.json`. Keep it open; you'll add a `"build"` script in a moment.

### Step 2 — Install the required packages

```bash
npm install --save-dev @babel/core @babel/cli @babel/preset-env
```

`@babel/preset-env` is included now so the config does something visible. (You will study it in depth in L05; for now treat it as "the preset that downtranspiles modern JS to older JS.")

### Step 3 — Create the source file

```
mkdir src
```

Create `src/index.js`:

```javascript
// src/index.js
const greet = (name) => `Hello, ${name}!`;

async function main() {
  const result = await Promise.resolve(greet("Babel"));
  console.log(result);
}

main();
```

This uses arrow functions, template literals, and `async/await` — all syntax that older environments may not support.

### Step 4 — Create `babel.config.json` at the project root

```json
{
  "presets": [
    [
      "@babel/preset-env",
      {
        "targets": "last 2 Chrome versions"
      }
    ]
  ]
}
```

The tuple form `["@babel/preset-env", { ... }]` passes options to the preset. With `"targets": "last 2 Chrome versions"`, Babel will only transform syntax that the last two major Chrome releases do not support. Since modern Chrome supports everything in that file, the output should look nearly identical to the input — but the config works.

To see more transforms fire, change `targets` to something older:

```json
"targets": "IE 11"
```

Now Babel will convert arrow functions, template literals, and `async/await` into ES5 equivalents. Try both and compare.

### Step 5 — Add the build script to `package.json`

Open `package.json` and add a `"scripts"` entry:

```json
{
  "scripts": {
    "build": "babel src --out-dir dist",
    "build:watch": "babel src --out-dir dist --watch"
  }
}
```

`--out-dir dist` tells the CLI to mirror the `src/` tree under `dist/`. The `--watch` flag is optional but essential for an iterative development loop — it recompiles any file the moment you save it.

### Step 6 — Run the build

```bash
npm run build
```

You should see output like:

```
Successfully compiled 1 file with Babel (NNNms).
```

Open `dist/index.js`. Compare it to `src/index.js`. With `last 2 Chrome versions`, the output is mostly unchanged. With `IE 11`, you'll see `async/await` replaced by a regenerator-based state machine, arrow functions replaced by `function`, and template literals replaced by string concatenation.

### Step 7 — Demonstrate `.babelrc` resolution with a nested package

Now you will add a subdirectory with its own `.babelrc` and watch Babel load a different config for files inside it.

```bash
mkdir -p src/legacy
```

Create `src/legacy/old-module.js`:

```javascript
// src/legacy/old-module.js
const add = (a, b) => a + b;
export default add;
```

Create `src/legacy/.babelrc.json`:

```json
{
  "presets": [
    [
      "@babel/preset-env",
      {
        "targets": "IE 11",
        "modules": "commonjs"
      }
    ]
  ]
}
```

This overrides the target and forces CommonJS module output for everything in `src/legacy/`.

Run the build again:

```bash
npm run build
```

Now open `dist/legacy/old-module.js`. You will see the arrow function converted and the `export default` replaced by `module.exports`. Meanwhile, `dist/index.js` still reflects the root config (modern Chrome targeting).

This is file-relative resolution in action. The `.babelrc.json` in `src/legacy/` applies to files rooted in that directory; it merges on top of `babel.config.json` for those files, and only those files.

**Important caveat:** `.babelrc` resolution stops at a `package.json` boundary. Because `src/legacy/` does not contain its own `package.json`, Babel will find and apply its `.babelrc.json`. If you moved `src/legacy/` into a separate package (its own `package.json`), the `.babelrc.json` would still apply — but now it's unambiguously scoped to that package.

### Step 8 — Verify the build is repeatable

Delete `dist/` and re-run:

```bash
rm -rf dist
npm run build
```

Both files should re-appear. This confirms you have a clean, repeatable build loop — not a one-time compilation.

---

## Produce the Artifact

Below is the complete minimal project structure. Use this as your reference skeleton.

```
babel-sandbox/
├── package.json
├── babel.config.json
└── src/
    ├── index.js
    └── legacy/
        ├── .babelrc.json
        └── old-module.js
```

**`package.json`** (relevant sections):

```json
{
  "name": "babel-sandbox",
  "version": "1.0.0",
  "private": true,
  "scripts": {
    "build": "babel src --out-dir dist",
    "build:watch": "babel src --out-dir dist --watch"
  },
  "devDependencies": {
    "@babel/cli": "...",
    "@babel/core": "...",
    "@babel/preset-env": "..."
  }
}
```

**`babel.config.json`** (root):

```json
{
  "presets": [
    [
      "@babel/preset-env",
      {
        "targets": "last 2 Chrome versions"
      }
    ]
  ]
}
```

**`src/index.js`**:

```javascript
const greet = (name) => `Hello, ${name}!`;

async function main() {
  const result = await Promise.resolve(greet("Babel"));
  console.log(result);
}

main();
```

**`src/legacy/.babelrc.json`**:

```json
{
  "presets": [
    [
      "@babel/preset-env",
      {
        "targets": "IE 11",
        "modules": "commonjs"
      }
    ]
  ]
}
```

**`src/legacy/old-module.js`**:

```javascript
const add = (a, b) => a + b;
export default add;
```

After running `npm run build`, you should have a `dist/` directory that mirrors this structure with compiled output.

---

## Pitfalls

### Pitfall 1 — Installing `@babel/core` but forgetting `@babel/cli`

**Symptom:** Running `babel` gives a "command not found" error even though `@babel/core` is installed.

**Why:** `@babel/core` is the compiler API. The `babel` CLI command comes from `@babel/cli`. They are separate packages for a reason — tools like Webpack use `@babel/core` directly without needing the CLI.

**Fix:** `npm install --save-dev @babel/cli`. If you want to run it without a script, use `npx babel` to resolve it from `node_modules/.bin/`.

---

### Pitfall 2 — Babel runs but the output looks identical to the input

**Symptom:** `dist/index.js` looks exactly like `src/index.js`. No transforms fired.

**Why:** Two common causes. First, the `targets` you specified already support all the syntax in your file — modern Chrome understands arrow functions natively, so there's nothing to transform. Second, you may not have any presets or plugins configured — a Babel config with empty `presets` and `plugins` arrays is valid but does nothing.

**Fix:** Change `targets` to something older (`"IE 11"` or `"last 5 years"`) and re-run. If the output still doesn't change, double-check that your preset is actually listed in `babel.config.json` and that the file was saved.

---

### Pitfall 3 — Using `.babelrc` instead of `babel.config.json` at the project root, then wondering why it doesn't apply to all files

**Symptom:** A `.babelrc` at the project root applies to most files but silently skips files in some subdirectories, or fails to apply at all to files being compiled from `node_modules`.

**Why:** `.babelrc` is file-relative and stops at `package.json` boundaries. A `.babelrc` at the root applies to files relative to it, but only within the same package. Certain tooling setups can also place files outside the "root" directory, causing `.babelrc` to be ignored.

**Fix:** For project-wide config, use `babel.config.json`. Move your config there and delete the `.babelrc`. The Babel docs are unambiguous on this: for application-level config, `babel.config.json` is the right choice.

---

### Pitfall 4 — Passing options to a preset without the tuple form

**Symptom:** You write `"presets": ["@babel/preset-env", { "targets": "IE 11" }]` and get an error or the options are silently ignored.

**Why:** An array of presets is not `[preset, options]` — it's `[preset1, preset2, ...]`. Babel interprets each element as a separate preset. The `{ "targets": "IE 11" }` object is not a valid preset name, so Babel throws or ignores it.

**Fix:** Wrap the preset and its options in a nested array (the tuple form): `[["@babel/preset-env", { "targets": "IE 11" }]]`. Each preset that needs options becomes a two-element inner array.

---

### Pitfall 5 — Expecting Babel to bundle or resolve imports

**Symptom:** You compile `src/` to `dist/`, run `node dist/index.js`, and get an error like `Cannot use import statement in a module` or `Module not found`.

**Why:** Babel transformed the syntax in each file independently. If your source used ES module syntax (`import/export`) and you didn't configure a `modules` option to convert it, the output still has `import/export`. Node may not handle that without additional setup. And if your code imports a file that Babel didn't compile (because it's in `node_modules` or outside `src/`), the resolved path points to source that Babel never touched.

**Fix:** To run compiled output with Node directly, add `"modules": "commonjs"` to your `@babel/preset-env` options — this converts `import/export` to `require/module.exports`. For production, use a bundler (Webpack, Rollup, Vite) to resolve the module graph; Babel runs as a transform step inside the bundler, not before it.

---

### Pitfall 6 — `.babelrc` not applying because of a `package.json` boundary you forgot about

**Symptom:** You added a `.babelrc.json` to a subdirectory, ran the build, but the subdirectory's files are compiled with the root config instead of the local one.

**Why:** If the subdirectory (or any directory between it and the root) contains a `package.json`, Babel's file-relative resolution stops there. It treats that directory as a separate package boundary and does not continue walking up to find `.babelrc` files from parent packages.

**Fix:** Either remove the `package.json` from the intermediate directory (if it's not really a separate package), or switch to using the `overrides` key in your root `babel.config.json` to target specific path patterns:

```json
{
  "presets": [["@babel/preset-env", { "targets": "last 2 Chrome versions" }]],
  "overrides": [
    {
      "test": "./src/legacy/**",
      "presets": [["@babel/preset-env", { "targets": "IE 11", "modules": "commonjs" }]]
    }
  ]
}
```

The `overrides` approach lives entirely in `babel.config.json` and avoids the file-relative resolution model altogether.

---

### Pitfall 7 — Watching with `--watch` but forgetting it doesn't clean `dist/`

**Symptom:** You delete a file from `src/`, but its compiled counterpart lingers in `dist/`.

**Why:** The `--watch` flag recompiles files when they change or are added. It does not watch for deletions and does not clean up stale output.

**Fix:** For a full clean build before releasing, always run `rm -rf dist && npm run build` (or the Windows equivalent: `rmdir /s /q dist && npm run build`). Some projects add a `"prebuild"` script to `package.json` that deletes `dist/` automatically before `build` runs.

---

## Terms Used

**`@babel/core`**
The Babel compiler package. Exposes the programmatic API for parsing, transforming, and generating JavaScript. Does not provide a CLI command on its own.

**`@babel/cli`**
The command-line interface for Babel. Provides the `babel` command, handles file walking, output directory creation, and optional file watching. Calls `@babel/core` under the hood.

**`@babel/preset-env`**
A preset that bundles a large set of syntax transforms, selectively applying only those needed for your declared target environments. Introduced here; studied in depth in L05.

**`babel.config.json`**
A project-wide Babel config file that lives at the project root (next to `package.json`). Applies to all files compiled in the project regardless of their directory. The recommended format for single-package applications and monorepo roots.

**`.babelrc` / `.babelrc.json`**
A file-relative Babel config. Applies to files in the same directory and below, but stops resolution at `package.json` boundaries. Useful for per-package overrides in monorepos.

**project root**
The directory Babel considers the anchor for project-wide config resolution. Babel looks for `babel.config.json` here. By default this is the directory containing `package.json`.

**package boundary**
Any directory containing a `package.json`. Babel's file-relative `.babelrc` resolution stops walking up when it hits one.

**tuple form**
The two-element array syntax `[pluginOrPresetName, optionsObject]` used to pass options to a Babel plugin or preset inside a config array. Example: `["@babel/preset-env", { "targets": "IE 11" }]`.

**`--out-dir`**
A `@babel/cli` flag that specifies the output directory. Babel mirrors the source directory structure inside it.

**`--watch`**
A `@babel/cli` flag that keeps the process running and recompiles files whenever they change on disk.

**`overrides`**
A `babel.config.json` key that lets you apply config sections conditionally to files matching specific path patterns, without relying on `.babelrc` file-relative resolution.

**`modules`**
An option to `@babel/preset-env` controlling how ES module syntax (`import`/`export`) is transformed. Setting it to `"commonjs"` converts to `require`/`module.exports`; setting it to `false` leaves module syntax untouched (useful when a bundler will handle modules).

---

## Going Deeper

### What to study next

**Understand what Babel is actually doing to your code.** When you change `targets` to `IE 11` and see `async/await` become a 50-line regenerator state machine, it is natural to wonder: how does Babel know what to replace it with? The answer is the AST and the three-phase pipeline. L03 walks you through that mechanism: parsing source into a tree, running visitors over the tree, and printing the result back to text. Once you have seen the AST, plugins and presets (L04) become obvious rather than magical.

**Experiment with the Babel REPL.** Before diving into L03, spend fifteen minutes at [babeljs.io/repl](https://babeljs.io/repl). Paste your `src/index.js`, toggle `@babel/preset-env` on, and switch targets from "modern" to "IE 11". Watch the output panel change in real time. This builds intuition for the transform-per-syntax model before you look at the underlying data structure.

**Read the Babel docs on config file types.** The official documentation page "Config Files" is short and precise. It uses the terms "project-wide" and "file-relative" in the same way this lesson does, and it lists the full set of supported filenames (`babel.config.js`, `.babelrc`, `.babelrc.js`, etc.) along with their loading rules. Verify the current behavior against docs before relying on specifics in production.

### Bridge to L03

L02 treated the pipeline as a black box: source in, compiled source out. L03 opens that box. You will learn that Babel's intermediate representation is a tree of plain JavaScript objects — the AST — and that every transform in every plugin and preset is simply a function that walks that tree and rewrites nodes. Understanding the tree is the foundation for understanding why Babel can transform syntax reliably when text-manipulation tools like regex cannot.
