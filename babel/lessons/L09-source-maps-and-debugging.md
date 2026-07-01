# Source Maps and Debugging Transformed Code
> **Keeping generated code debuggable**: A source map is the contract between the code that runs and the code you wrote — without it, production debugging is archaeology.

**Tier:** Expert  ·  **Lesson handle:** Produce a build with high-fidelity source maps, load it in browser devtools (or Node with maps enabled), set a breakpoint, and confirm it lands on the original source line; then deliberately break fidelity by writing a transform that drops location info and show the breakpoint drifting — explaining the mechanism in terms of the `mappings` field.

---

## Intuition

Imagine you write a novel in English, then hire a translator to produce a French edition. The translator doesn't just swap words — they restructure sentences, split paragraphs, combine clauses. Now imagine the French edition goes to press, gets a critical review, and the editor circles paragraph 7 on page 142 and says "this passage makes no sense." You need to find where that passage came from in the English original — but the translator left no margin notes.

That is exactly what happens when Babel transforms your source. The code the browser or Node runtime executes is the French edition. The error the runtime throws — `TypeError at line 1, column 4823` — is the critic's circle mark. Without anything linking the two, you are reading column 4823 of minified output trying to remember what you wrote.

A **source map** is the translator's margin notes. It is a structured file that says, for every character position in the generated output, "this came from line N, column M of original file F." When devtools load a source map, they can present you the original file with the breakpoint sitting exactly where you intended.

The beautiful part: source maps are optional and external. They don't change the generated code's behavior at all. The only footprint in the generated file is a single comment at the bottom — `//# sourceMappingURL=...` — that tells the browser where to fetch the map. If you omit that comment (or your server withholds the `.map` file), the code runs identically; it just becomes harder to debug.

That optionality is also what makes source maps easy to get wrong. Babel can emit them, but every subsequent tool in the chain — a bundler, a minifier, a second Babel transform — either composes the maps correctly or silently discards them. And your own plugin code, if it builds new AST nodes carelessly, can degrade the map before Babel even writes it out.

---

## What's Actually Happening

### The Source Map Spec

A `.map` file is a JSON document. The fields you need to understand:

```json
{
  "version": 3,
  "sources": ["../src/greet.js"],
  "sourcesContent": ["export function greet(name) {\n  return `Hello, ${name}`;\n}\n"],
  "names": ["greet", "name"],
  "mappings": "AAAA,SAASA,MAAMC,MACZ,OAAO,UAAUA,KAAKC"
}
```

**`version`** — Always `3`. The Source Map format has been at version 3 for a long time; treat anything else as an error.

**`sources`** — An array of paths (relative to the map file) for the original source files. A single Babel-transformed file normally has exactly one entry. A bundled file has many.

**`sourcesContent`** — Optional array, parallel to `sources`, containing the raw text of each source file. When this is present, devtools can show you original source even if it isn't served on your server. For local dev this is convenient; for production it means shipping your entire source to anyone who opens devtools. More on this tradeoff in Pitfalls.

**`names`** — An array of original identifiers. Minifiers rename variables (`userName` → `a`); the map records the original names here so devtools can display them in scope panels.

**`mappings`** — This is the heart of the format and the part most people never look at directly. It is a string of Base64 VLQ-encoded numbers, organized into groups separated by `;` (semicolons represent line breaks in the generated output) and `,` (commas separate segments on the same generated line).

### VLQ Encoding in Plain English

Each segment in `mappings` encodes up to five numbers:

1. Generated column (relative to the previous segment's column on this line, or absolute at line start)
2. Source file index (index into `sources` array, relative to previous)
3. Original line (relative to previous)
4. Original column (relative to previous)
5. Names index (relative to previous, optional)

Every number is encoded as Base64 VLQ — a variable-length encoding where each character carries 5 bits plus a continuation flag. The relative deltas keep most numbers small, which keeps the encoding compact.

You rarely need to decode this by hand. Tools like `source-map` (the npm package) and browser devtools do it for you. But understanding that `mappings` is a dense array of position-pair records is essential — because when a mapping is missing, or points to the wrong place, that is the smoking gun when a breakpoint drifts.

### How Babel Emits Source Maps

Babel's code generator (`@babel/generator`) tracks location as it emits each token. When it writes an identifier, it notes which AST node produced that token and what `loc` (location object) that node carries. The `loc` object is just `{ start: { line, column }, end: { line, column } }` referencing the **original** source — as parsed from the input file.

At the end of generation, Babel passes all of those position pairs through the `source-map` package to produce the `mappings` string.

The `sourceMaps` option on Babel controls what happens next:

| Value | Effect |
|-------|--------|
| `false` (default) | No map generated |
| `true` | Map written to a separate `.map` file alongside the output |
| `"inline"` | Map embedded in the output file as a `data:` URI comment |
| `"both"` | Map written to file AND embedded inline |

The link from generated file to map is the comment Babel appends:

```js
//# sourceMappingURL=greet.js.map
```

For inline maps:

```js
//# sourceMappingURL=data:application/json;charset=utf-8;base64,eyJ2ZXJzaW9uIj...
```

Devtools look for this comment. If it's absent, no map is loaded regardless of whether a `.map` file sits next to the output.

### Location on AST Nodes

Every node that `@babel/parser` produces carries a `loc` property and `start`/`end` byte offsets, all pointing into the original source. As transforms run, those values persist on any node that was merely visited and unchanged — the generator can emit accurate map entries for them.

The danger is **synthesized nodes** — nodes your plugin creates from scratch with `t.identifier("foo")` or `t.callExpression(...)`. Unless you explicitly copy `loc` from an existing node, the synthesized node has `loc: null`. The generator sees null and emits a segment with no source position. That segment is a hole in the map.

If the hole covers a small portion of unimportant helper code, nobody notices. If it covers an entire function body because a transform rewrote a class into a constructor function and forgot to carry the original class's loc, every breakpoint inside that function drifts to line 0 or the nearest upstream anchor — the classic "my breakpoint lands three lines above where I put it" experience.

### Map Composition Across the Tool Chain

Babel is rarely the last tool in the chain. A typical pipeline:

```
Original source (.ts or .jsx)
        ↓ Babel  →  transformed.js + transformed.js.map  (map 1)
        ↓ Bundler (webpack/Rollup/esbuild)  →  bundle.js + bundle.js.map  (map 2)
        ↓ Minifier (Terser)  →  bundle.min.js + bundle.min.js.map  (map 3)
```

Map 3 says "generated column X came from bundle.js column Y." Map 2 says "bundle.js column Y came from transformed.js line L column M." Map 1 says "transformed.js line L column M came from original.ts line A column B."

To get a breakpoint that lands on `original.ts line A`, devtools must compose all three maps. The composition is: look up the position in map 3, find the intermediate position, look that up in map 2, find the next intermediate, look that up in map 1, arrive at original source.

This composition works only when each tool in the chain both **consumes** incoming maps and **merges** them into its outgoing map — rather than discarding the incoming map and mapping only to its own input. Tools differ in whether they do this correctly:

- **Webpack** with `devtool: 'source-map'` or similar: reads Babel's maps and composes. The exact composition quality depends on the `devtool` setting.
- **Rollup**: reads and composes maps from its input files by default.
- **esbuild**: reads and composes maps; known to be fast and usually accurate.
- **Terser** (called by webpack or Rollup for minification): accepts an input source map and produces a composed output. You must pass the input map explicitly; if you forget, Terser maps back only to its own (already-minified) input.

When composition breaks — a tool discards the chain — the best you get in devtools is the intermediate representation, not original source. That is the "I can see the bundled output but not my TypeScript" failure mode.

### Node.js and `--enable-source-maps`

In Node.js, source maps for stack traces are opt-in. Without any flags, Node prints generated-code line numbers in error stacks. With `--enable-source-maps` (available since Node 12), Node reads source maps alongside its modules and translates stack frame positions back to original source automatically. You see `at greet (src/greet.ts:3:5)` instead of `at greet (dist/greet.js:1:847)`.

Most modern Node test runners (Jest, Vitest) enable source map support internally by default. When running a plain `node` script you need to pass the flag explicitly, or use a wrapper like `ts-node` or `tsx` that handles it.

---

## The Workflow (Copy This)

### Part 1: Produce a High-Fidelity Build

**1. Set up the project.**

```
my-debug-demo/
├── src/
│   └── greet.js
├── dist/
├── babel.config.json
└── package.json
```

`src/greet.js`:

```js
export function greet(name) {
  const message = `Hello, ${name}!`;
  console.log(message);
  return message;
}

greet("World");
```

`babel.config.json`:

```json
{
  "presets": [
    ["@babel/preset-env", {
      "targets": { "node": "current" }
    }]
  ],
  "sourceMaps": true,
  "sourceRoot": "../src/"
}
```

**2. Install and build.**

```bash
npm install --save-dev @babel/core @babel/cli @babel/preset-env
npx babel src --out-dir dist
```

You should now have `dist/greet.js` and `dist/greet.js.map`.

**3. Inspect the map.**

Open `dist/greet.js.map`. Confirm the `sources` array points back to your original file, and that `sourcesContent` is present (Babel includes it by default when `sourceMaps` is enabled). If you want to omit `sourcesContent` for a leaner map, add `"sourceMap": { "excludeSources": true }` — but then original source must be served separately for devtools to show it.

**4. Verify the link.**

Open `dist/greet.js` and confirm the last line reads:

```
//# sourceMappingURL=greet.js.map
```

**5. Test in Node with source maps enabled.**

Add a deliberate error to `src/greet.js` — say, call an undefined function — rebuild, then run:

```bash
node --enable-source-maps dist/greet.js
```

The stack trace should cite `src/greet.js` and the original line number. If it cites `dist/greet.js`, the map is not being found or read — check that the `.map` file is in the same directory as the `.js` file and that the `sourceMappingURL` comment is present.

**6. Test in browser devtools (optional but recommended).**

Serve the `dist/` directory with any static server (`npx serve dist`), open the browser, open devtools Sources panel. You should see `src/greet.js` listed under the sources tree (devtools fetches and displays the original via the map). Set a breakpoint there, reload — the breakpoint should pause on the original line.

---

### Part 2: Deliberately Break Fidelity

This is the diagnostic half of the lesson. You will write a trivial Babel plugin that synthesizes a new node without carrying location info, watch the map degrade, and then fix it.

**7. Create a plugin that wraps every string literal in a call.**

`plugins/wrap-strings.js`:

```js
module.exports = function ({ types: t }) {
  return {
    visitor: {
      StringLiteral(path) {
        // BAD: synthesized node with no loc
        const wrapped = t.callExpression(
          t.identifier("__wrap"),
          [path.node]
        );
        path.replaceWith(wrapped);
      }
    }
  };
};
```

Add it to `babel.config.json`:

```json
{
  "plugins": ["./plugins/wrap-strings"],
  "presets": [
    ["@babel/preset-env", { "targets": { "node": "current" } }]
  ],
  "sourceMaps": true
}
```

Rebuild and open `dist/greet.js.map`. Look at the `mappings` field — you will see gaps (fewer segments) around positions that correspond to the wrapped call expressions. In devtools, breakpoints set inside string-heavy expressions will land on wrong lines or jump to the nearest anchored statement.

**8. Fix fidelity by inheriting location.**

```js
module.exports = function ({ types: t }) {
  return {
    visitor: {
      StringLiteral(path) {
        // GOOD: inherit loc from the node being replaced
        const wrapped = t.callExpression(
          t.identifier("__wrap"),
          [path.node]
        );
        wrapped.loc = path.node.loc;           // carry original position
        wrapped.start = path.node.start;
        wrapped.end = path.node.end;
        path.replaceWith(wrapped);
      }
    }
  };
};
```

Rebuild. The `mappings` field now has segments for the call expressions, and breakpoints stabilize.

The canonical way to do this in plugins is `t.inherits(newNode, originalNode)`, which copies `loc`, `start`, `end`, and `extra` in one call:

```js
const wrapped = t.inherits(
  t.callExpression(t.identifier("__wrap"), [path.node]),
  path.node
);
path.replaceWith(wrapped);
```

---

### Part 3: Compose Maps Across Tools

**9. Add a bundler step.**

Install webpack minimally:

```bash
npm install --save-dev webpack webpack-cli
```

`webpack.config.js`:

```js
const path = require("path");

module.exports = {
  entry: "./dist/greet.js",
  output: {
    filename: "bundle.js",
    path: path.resolve(__dirname, "bundle")
  },
  devtool: "source-map",   // compose with Babel's map
  mode: "production"
};
```

```bash
npx webpack
```

Open `bundle/bundle.js.map`. The `sources` array should reference `src/greet.js` — not `dist/greet.js` — if composition worked. If it references `dist/greet.js`, webpack read Babel's map but did not fully compose it; try `devtool: "source-map"` (full, separate map) rather than `"cheap-source-map"` which loses column information and breaks composition fidelity.

---

## Produce the Artifact

By the end of this lesson you should have produced:

**`dist/greet.js.map`** — a valid Source Map v3 file with accurate `mappings` from Babel's output back to `src/greet.js`, verifiable by opening `dist/greet.js` in browser devtools and confirming breakpoints land on original lines.

**`plugins/wrap-strings.js`** — two versions: one that synthesizes nodes without `loc` (demonstrating drift) and one that uses `t.inherits` (demonstrating recovery). The difference should be visible by diffing the `mappings` strings in two separate builds.

**`bundle/bundle.js.map`** — a composed map where `sources` resolves all the way back to `src/greet.js`, not to the intermediate `dist/` output.

A readable summary of your `dist/greet.js.map` decoded with the `source-map` npm package:

```js
const { SourceMapConsumer } = require("source-map");
const fs = require("fs");

const rawMap = JSON.parse(fs.readFileSync("dist/greet.js.map", "utf8"));

SourceMapConsumer.with(rawMap, null, consumer => {
  // Ask: what original position does generated line 3, column 0 map to?
  const pos = consumer.originalPositionFor({ line: 3, column: 0 });
  console.log(pos);
  // { source: '../src/greet.js', line: 2, column: 2, name: 'message' }
});
```

Run this, confirm the output makes sense against your source file, and paste the result as a comment at the top of `dist/greet.js.map`. That is your proof-of-fidelity artifact.

---

## Pitfalls

### Pitfall 1: `sourcesContent` Ships Your Source to Everyone

**Symptom:** Open devtools on your production site and see your full TypeScript/ES2025 source in the Sources panel — including comments, internal variable names, business logic.

**Cause:** `sourcesContent` embeds the raw text of every original file in the map. Any visitor to your site who opens devtools can read it.

**Fix:** Two strategies. First, simply omit `sourcesContent` (configure your toolchain to exclude it) and serve `.map` files only from internal networks or on-demand via an error-tracking service like Sentry. Second, set your CDN or server to return `404` on `*.map` requests in production — the browser only fetches the map if it can find the `sourceMappingURL` comment AND successfully fetch the URL. The comment is harmless if the map isn't served.

The `sourcesContent`-free approach means devtools shows the sources list but displays "Source not available" for files it can't fetch. Error-tracking services solve this by accepting map uploads at deploy time, storing them securely, and using them server-side to symbolicate stack traces without ever serving maps to browsers.

### Pitfall 2: The Map File Is Served But Ignored

**Symptom:** `dist/greet.js.map` exists. Devtools says "Source map detected" but breakpoints still land in generated code.

**Cause (a):** The `sourceMappingURL` comment at the bottom of `dist/greet.js` has a wrong relative path. If Babel's `--out-dir` puts the file one level deeper than expected, the relative path in the comment points nowhere.

**Fix:** Check the comment manually. It should be a path relative to the generated `.js` file's location, pointing to the `.map` file. Adjust Babel's `sourceRoot` config or use an absolute URL if your setup is unusual.

**Cause (b):** Your server sets `Content-Type` incorrectly for `.map` files (e.g., serving them as `text/plain`). Some browsers reject maps with wrong MIME types.

**Fix:** Ensure your server maps `.map` extensions to `application/json`.

**Cause (c):** The map is for the wrong output. You edited source, rebuilt only partially, and the `.map` file is stale relative to the `.js` file. Line counts differ and devtools detects the mismatch.

**Fix:** Clean builds. In a `Makefile` or npm script: `rm -rf dist && babel src --out-dir dist`.

### Pitfall 3: Breakpoints Drift After the Plugin Transform

**Symptom:** You add a Babel plugin. Breakpoints that used to work now land one or several lines away from where you set them.

**Cause:** Your plugin (or a plugin in a preset you added) synthesizes AST nodes without inheriting `loc` from the original node. The generated code for those nodes has no source mapping, so the nearest upstream mapped node becomes the anchor for everything until the next mapped node.

**Fix:** Audit every `t.xxxExpression(...)` or `t.xxxStatement(...)` call in your plugin. For any node that replaces an existing node, call `t.inherits(newNode, originalNode)` or manually set `newNode.loc = originalNode.loc`. For helper nodes that have no meaningful original position (e.g., a runtime import you are injecting), it is acceptable to leave loc null — they are usually at the top of the file where they cause minimal drift.

A quick diagnostic: compare `mappings` string length before and after adding the plugin. A significant shortening means you lost segments — the plugin is discarding location info.

### Pitfall 4: Composition Breaks at the Minifier Step

**Symptom:** Maps work fine through webpack but break after Terser minification. Devtools shows minified variable names and wrong line numbers, even though a `.map` file exists.

**Cause:** Terser was invoked without the input source map, so it generated a new map from its own input (the bundled but unminified code) instead of composing with the existing map.

**Fix:** When invoking Terser programmatically, pass `sourceMap: { content: existingMapString }`. When using Terser via webpack, set `devtool: "source-map"` in webpack config (not `"cheap-*"` variants) and ensure `TerserPlugin` is configured with `sourceMap: true`. The exact option names vary by plugin version — consult the current docs.

### Pitfall 5: `inline` Maps in Production

**Symptom:** Build time is fast, map is always "attached," but your JavaScript file is enormous.

**Cause:** `sourceMaps: "inline"` embeds the entire map as a base64 `data:` URI in every output file. For a large codebase, the map can easily be larger than the code itself.

**Fix:** Use `sourceMaps: true` (separate files) for all environments. Use `"inline"` only if you have a specific reason — e.g., a Jest transform where the file is consumed in memory and a separate file would complicate the setup. Never use `"both"` in production; it wastes bytes for no benefit.

### Pitfall 6: Node Stack Traces Still Show Generated Lines

**Symptom:** You are running Node in production with maps available, but error monitoring shows generated-code positions.

**Cause:** `--enable-source-maps` was not passed to the Node process, or the process is running an older Node version (pre-12) that doesn't support the flag.

**Fix:** Add `--enable-source-maps` to whatever invokes Node (your `Dockerfile CMD`, your `pm2` config, your systemd service file). Alternatively, install the `source-map-support` npm package and call `require("source-map-support").install()` at the very top of your entry point — this works on older Node versions via a monkey-patch to `Error.prepareStackTrace`.

---

## Terms Used

**Source Map (v3)** — A JSON file that encodes, for every position in generated output, the corresponding position in the original source. Version 3 is the current standard.

**`mappings`** — The dense, Base64 VLQ-encoded string inside a source map that stores all position-pair records. Semicolons delimit generated lines; commas delimit segments within a line.

**VLQ (Variable-Length Quantity)** — An encoding scheme that represents integers of arbitrary size using a small number of characters. Source maps use Base64 VLQ to keep the `mappings` field compact.

**Segment** — One unit within `mappings`, encoding up to five relative numbers: generated column, source index, original line, original column, names index.

**`sourcesContent`** — Optional field in a source map that embeds the raw text of every original file, allowing devtools to show source without a network fetch. A security/privacy consideration in production.

**`sourceMappingURL`** — The comment (`//# sourceMappingURL=...`) at the bottom of a generated file that tells devtools where to find the source map.

**`sourceMaps` option** — Babel configuration controlling map emission: `false`, `true` (separate file), `"inline"`, or `"both"`.

**Map composition** — The process of chaining multiple source maps from successive tools (Babel → bundler → minifier) so the final map points back to the original source, not an intermediate.

**Synthesized node** — An AST node created in a plugin using `@babel/types` factory functions, not parsed from source. Synthesized nodes have `loc: null` by default and produce unmapped segments in the output.

**`t.inherits(newNode, originalNode)`** — A `@babel/types` helper that copies location metadata (`loc`, `start`, `end`) from one node to another, preserving source mapping fidelity.

**`--enable-source-maps`** — A Node.js runtime flag (available since Node 12) that causes Node to read source maps and translate stack frame positions before printing.

**`source-map-support`** — An npm package that polyfills source-map-aware stack traces for older Node versions by patching `Error.prepareStackTrace`.

**`SourceMapConsumer`** — The main class in the `source-map` npm package, used to programmatically query a map: given a generated position, return the original position (and vice versa with `generatedPositionFor`).

**`sourceRoot`** — A field in the map (and a Babel config option) that prepends a path to every entry in `sources`, useful when you want to express sources relative to a project root rather than the map file.

---

## Going Deeper

### Decode a Map Yourself

Install the `source-map` package and write a small script that loads your generated map and calls `consumer.eachMapping(callback)`. Print every mapping. You will see exactly how many source positions are covered — and where the holes are. This is the single most effective debugging tool for "why does my breakpoint drift."

### Audit a Plugin's Location Hygiene

After writing any non-trivial Babel plugin, run your build with and without the plugin, then diff the `mappings` string lengths. A shortening proportional to what your plugin touches is acceptable. A massive shortening is a signal to audit every `t.xxx()` call for missing `t.inherits` calls.

### Sentry and Server-Side Symbolication

For production applications that can't serve maps publicly, study how Sentry's source map upload workflow operates. You push maps to Sentry at deploy time; when an error arrives, Sentry's servers look up the map and translate the stack trace before displaying it. This is the standard pattern for keeping source maps private while maintaining debuggable production error reports. The Sentry docs walk through the webpack plugin and the CLI upload tool.

### The `devtool` Matrix in Webpack

Webpack exposes a `devtool` option with over a dozen possible values (`"eval"`, `"cheap-module-source-map"`, `"source-map"`, etc.). Each trades build speed against map quality and composition fidelity. Read the webpack devtool documentation table in full — it will clarify why `"eval"` is fastest for dev (no real map, just `eval` with URLs) but useless for production symbolication, and why only `"source-map"` produces a fully composable separate-file map.

### Bridge to Rung 10

You have now seen Babel from the inside out: what it transforms, how it transforms it, how to extend it with plugins, and how to keep the output debuggable through source maps. The one question left is architectural: when should you use Babel at all, versus swc, esbuild, or pure tsc? Rung 10 treats Babel as one component in a larger toolchain decision, giving you the axes to evaluate — speed, plugin ecosystem, type-awareness, maintenance burden — and the criteria to decide when Babel earns its place and when a lighter tool is the right call.
