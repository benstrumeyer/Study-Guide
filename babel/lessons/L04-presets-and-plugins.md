# Presets and Plugins: How Transforms Are Packaged
> **The building blocks, demystified**: A plugin is a single transform; a preset is an ordered, shareable bundle of them — and the order is not arbitrary.

**Tier:** Novice  ·  **Lesson handle:** Build a config that combines two transform plugins plus a preset, deliberately arrange them so ordering matters, and demonstrate via before/after output that reordering changes the result.

---

## Intuition

Imagine you are editing a manuscript. You hand it to a team of editors, each with a specialty: one fixes passive voice, one removes em-dashes, one rewrites British spelling to American. The editors work in sequence — the manuscript passes through each desk one at a time. The order matters: if the passive-voice editor runs after the spelling editor has already renamed words, the passive-voice rules might not recognize the newly rewritten phrases.

Now imagine you hire a managing editor whose entire job is to coordinate a known-good ordering of those specialists. You hand the manuscript to the manager, and the manager routes it through the specialists in the right order without you having to spell it out. That manager is a **preset**.

Babel works the same way. Each **plugin** is one editor: it visits the AST, finds the node types it cares about, and rewrites them. A **preset** is a curated list of plugins shipped together so you do not have to assemble the list yourself every time. But underneath, a preset is still just plugins, run in a deterministic order.

The single most useful thing to internalize from this lesson: **you can always expand a preset into its constituent plugins and reason about what happens at each step.** Presets are a convenience, not a black box.

---

## What's actually happening

### Plugins: the unit of transformation

A plugin is a JavaScript module that exports a factory function. When Babel loads it, the factory receives the `@babel/core` API object and returns a plain object with a `visitor` property. The visitor is a map from AST node type names to handler functions. During the transform phase (phase two of the three-phase pipeline from L03), Babel walks the AST and, for each node it encounters, fires the handlers from every loaded plugin whose visitor declares interest in that node type.

Because every plugin operates on the same AST — passed sequentially from one to the next — a plugin can consume output that a prior plugin produced. This is the composability that makes the system powerful.

There are two families of plugin:

**Syntax plugins** teach the parser (Babel's `@babel/parser`, formerly "babylon") to accept syntax it would otherwise reject. They do not rewrite anything; they just flip a parser flag. You need one when you want to parse JSX without also transforming it, for instance. The package naming convention is `@babel/plugin-syntax-*`.

**Transform plugins** actually rewrite AST nodes. They almost always include (or auto-enable) their matching syntax plugin, because you cannot transform what you cannot parse. The convention is `@babel/plugin-transform-*` or `@babel/plugin-proposal-*` (the latter for stage-3-and-below proposals, though the naming conventions have evolved — check current docs).

### Presets: ordered collections of plugins

A preset module exports a factory function that returns an object with a `plugins` array (and optionally a `presets` array for nesting). When Babel processes your config, it "explodes" every preset into its plugin list and merges them with any top-level plugins you declared directly.

Presets can also declare their own presets, creating a tree. Babel flattens that tree according to strict ordering rules.

### The ordering rules — memorize these

This is where nearly every "why did my output change?" debugging session begins.

**Rule 1: Plugins run before presets.**

If your config has both `plugins` and `presets` arrays, every plugin in the `plugins` array runs first, in the order listed. Only after all plugins have run does Babel begin iterating over presets.

**Rule 2: Plugins run first-to-last.**

Within the `plugins` array, index 0 runs before index 1, which runs before index 2, and so on. Left-to-right, top-to-bottom, as written.

**Rule 3: Presets run last-to-first (reverse order).**

Within the `presets` array, Babel processes the *last* entry first. This surprises almost everyone the first time they see it. The reason is historical: when presets were introduced, the community had already established the convention that "more specific goes last" (e.g., `@babel/preset-env` at index 0, a framework-specific preset at index 1). Reversing the iteration order means the more specific preset runs first and produces output that the more general preset can then process. If you add a new preset at the end, it runs before everything else.

Written out as a mnemonic:

```
plugins:  [A, B, C]  →  A runs, then B, then C
presets:  [X, Y, Z]  →  Z runs, then Y, then X
```

And the full order when both arrays are present:

```
plugins A → B → C → preset-Z's plugins → preset-Y's plugins → preset-X's plugins
```

### The tuple form for passing options

Every entry in `plugins` or `presets` can be either:

- A bare string (or require reference): `"@babel/plugin-transform-arrow-functions"`
- A two-element array (the **tuple form**): `["@babel/plugin-transform-arrow-functions", { spec: true }]`

The second element of the tuple is the options object passed to that specific plugin or preset. This is the *only* way to pass options to an individual plugin or preset in a `.babelrc`/`babel.config.json`. Attempting to pass options any other way (e.g., as a sibling key in the config) has no effect.

```json
{
  "plugins": [
    "@babel/plugin-transform-arrow-functions",
    ["@babel/plugin-transform-class-properties", { "loose": true }]
  ]
}
```

When a preset accepts options (like `@babel/preset-env` does, extensively), the same tuple form applies:

```json
{
  "presets": [
    ["@babel/preset-env", { "targets": "> 0.5%, last 2 versions" }]
  ]
}
```

### Composability and locality

Each plugin's effect is local to the nodes it visits. One plugin cannot reach into another plugin's internal state. They communicate only through the shared AST — a plugin produces a new tree shape, and subsequent plugins see that new shape. This makes the system safe to compose: plugins do not need to know about each other, only about the node types they produce and consume.

There is one exception worth knowing: plugins that share a **plugin pass** (a single Babel invocation) can communicate through a shared `state` object passed to visitor handlers. But this is an advanced pattern — L08 covers it when you write a plugin yourself.

---

## The workflow (copy this)

This procedure builds a concrete config where ordering is observable. You will use three publicly available transform plugins (no preset yet), then add a preset, and watch how the order changes the output.

**Prerequisites:** Node.js installed, a directory with `package.json` created via `npm init -y`.

### Step 1 — Install Babel core and the plugins you will use

```bash
npm install --save-dev @babel/core @babel/cli \
  @babel/plugin-transform-arrow-functions \
  @babel/plugin-transform-parameters \
  @babel/plugin-transform-template-literals
```

These three plugins all target real ES2015+ syntax that Babel can downlevel, which makes the before/after output easy to read.

### Step 2 — Write the input file

Create `src/index.js`:

```js
// src/index.js

// Arrow function with a default parameter and a template literal in the body
const greet = (name = "world") => `Hello, ${name}!`;

// Arrow function that references another arrow function
const shout = (name = "world") => greet(name).toUpperCase();

console.log(shout());
console.log(shout("Babel"));
```

This file exercises all three transforms at once:
- Arrow functions (`=>`) — handled by `plugin-transform-arrow-functions`
- Default parameters (`name = "world"`) — handled by `plugin-transform-parameters`
- Template literals (`` `Hello, ${name}!` ``) — handled by `plugin-transform-template-literals`

### Step 3 — Run with a single plugin to see a partial transform

Create `babel.config.json`:

```json
{
  "plugins": ["@babel/plugin-transform-template-literals"]
}
```

Run:

```bash
npx babel src/index.js
```

You will see template literals replaced with string concatenation, but arrow functions and default parameters remain. This isolates what one plugin does.

### Step 4 — Add all three plugins in a deliberate order

Update `babel.config.json`:

```json
{
  "plugins": [
    "@babel/plugin-transform-arrow-functions",
    "@babel/plugin-transform-parameters",
    "@babel/plugin-transform-template-literals"
  ]
}
```

Run again. The output should be fully ES5-compatible: no arrows, no default params, no template strings. Save this output somewhere (redirect to a file: `npx babel src/index.js > out-normal.js`).

### Step 5 — Reorder and observe

Now swap the arrow-function and template-literal plugins:

```json
{
  "plugins": [
    "@babel/plugin-transform-template-literals",
    "@babel/plugin-transform-arrow-functions",
    "@babel/plugin-transform-parameters"
  ]
}
```

Run again and diff the outputs. For these three plugins the final result will likely be functionally identical — all three produce correct ES5 either way — because their output nodes do not overlap. This is the happy case.

### Step 6 — Construct a scenario where order visibly matters

Now swap to a case where order *does* change output. Use the `loose` option on arrow-function transform as a proxy for a config difference — but more illustratively, use a plugin that produces output another plugin must then process.

Consider: `@babel/plugin-transform-class-properties` (install it: `npm install --save-dev @babel/plugin-transform-class-properties`) applied alongside `@babel/plugin-transform-classes`. Class properties must be converted to constructor assignments *before* the class-to-function transform runs, because the class-to-function transform needs to see the constructor to hoist the assignments into it.

Create `src/cls.js`:

```js
class Counter {
  count = 0;

  increment() {
    this.count += 1;
  }
}
```

Try config A (wrong order — class transform before class-properties):

```json
{
  "plugins": [
    "@babel/plugin-transform-classes",
    "@babel/plugin-transform-class-properties"
  ]
}
```

```bash
npx babel src/cls.js > out-wrong.js
```

Try config B (correct order — class-properties first):

```json
{
  "plugins": [
    "@babel/plugin-transform-class-properties",
    "@babel/plugin-transform-classes"
  ]
}
```

```bash
npx babel src/cls.js > out-correct.js
```

Diff the two outputs. In config A, the class plugin runs first, converts the class to a function, and by the time class-properties runs the class node is gone — it has nothing to process, and `count = 0` may be left as an expression statement at the wrong scope or dropped. In config B, class-properties runs first and folds `count = 0` into the constructor, then the class plugin converts the whole thing to a function cleanly.

This is the ordering rule made tangible: **plugins that produce input for other plugins must run first.**

### Step 7 — Wrap those plugins in a minimal preset and observe preset ordering

Create a local preset file `my-preset.js`:

```js
// my-preset.js
module.exports = function () {
  return {
    plugins: [
      "@babel/plugin-transform-class-properties",
      "@babel/plugin-transform-classes",
    ],
  };
};
```

Now reference it from config:

```json
{
  "presets": ["./my-preset.js"]
}
```

Run on `src/cls.js`. The output should match config B from step 6 — the preset's internal plugin order is respected exactly as written (first-to-last within a preset's own plugin list).

Now add a second preset and watch reverse-order iteration:

```json
{
  "presets": [
    ["./my-preset.js"],
    "@babel/preset-env"
  ]
}
```

Because presets run last-to-first, `@babel/preset-env` runs first, then your custom preset. For this input that is fine. But if you had a preset that depended on the output of `@babel/preset-env`, you would need to put it *before* `@babel/preset-env` in the array (so it runs after, given the reversal).

---

## Produce the artifact

Here is a complete, annotated `babel.config.json` that demonstrates every concept from this lesson. Fill in your own project's details where indicated.

```json
{
  "plugins": [
    // Bare string: no options needed
    "@babel/plugin-transform-arrow-functions",

    // Tuple form: plugin name + options object
    ["@babel/plugin-transform-class-properties", { "loose": false }],

    // Another tuple: template literals with the default spec behavior
    ["@babel/plugin-transform-template-literals", { "loose": false }]
  ],

  "presets": [
    // Tuple form for a preset with options
    // This runs LAST among presets (index 0 = last to execute, given reversal)
    ["@babel/preset-env", {
      "targets": "> 0.5%, last 2 versions, not dead",
      "useBuiltIns": false
    }],

    // This preset runs FIRST (index 1 = first to execute under reversal)
    // A hypothetical framework preset that produces output preset-env then processes
    // "./my-framework-preset.js"
  ]
}
```

Accompanying `src/demo.js` to compile and inspect:

```js
// src/demo.js — exercises every transform in the config above
class Animal {
  name = "unknown";

  constructor(name) {
    this.name = name;
  }

  speak = () => `${this.name} makes a noise.`;
}

class Dog extends Animal {
  speak = () => `${this.name} barks.`;
}

const d = new Dog("Rex");
console.log(d.speak());
```

Compile it:

```bash
npx babel src/demo.js --out-file dist/demo.js
```

Open `dist/demo.js` and trace which plugin handled each rewrite:
- No more `=>` — arrow-function plugin
- `name = "unknown"` hoisted into constructor — class-properties plugin
- No more backtick strings — template-literal plugin
- The overall class shape may be further lowered depending on your targets

---

## Pitfalls

### Pitfall 1: Assuming presets run top-to-bottom

**Mistake:** You put `@babel/preset-react` before `@babel/preset-env` expecting React's JSX transform to run first.

```json
{
  "presets": ["@babel/preset-react", "@babel/preset-env"]
}
```

**What happens:** Because presets reverse, `@babel/preset-env` runs first, then `@babel/preset-react`. For most projects this is actually fine — but if you add a custom preset after `@babel/preset-env` expecting it to post-process env's output, it will instead pre-process input before env sees it.

**Fix:** Internalize the mnemonic. When you need preset B to run before preset A, place B after A in the array. "Later in array = earlier to execute."

---

### Pitfall 2: Passing options outside the tuple form

**Mistake:**

```json
{
  "plugins": ["@babel/plugin-transform-arrow-functions"],
  "spec": true
}
```

**What happens:** `spec` is silently ignored. Babel does not merge top-level config keys into plugin options.

**Fix:** Always use the tuple:

```json
{
  "plugins": [
    ["@babel/plugin-transform-arrow-functions", { "spec": true }]
  ]
}
```

---

### Pitfall 3: Using a transform plugin when you only need a syntax plugin

**Mistake:** You are writing a Babel plugin yourself (L08) and you need to *read* JSX nodes but not transform them. You install `@babel/plugin-transform-react-jsx` and now your plugin's output goes through JSX-to-`React.createElement` conversion even though you did not want that.

**What happens:** The transform runs and rewrites the tree before your visitor sees the original JSX nodes (or after — depending on order — it may see nodes your code did not expect).

**Fix:** Use the corresponding syntax plugin (`@babel/plugin-syntax-jsx`) which only tells the parser to accept JSX tokens. No rewriting occurs.

---

### Pitfall 4: Installing a plugin that a preset already includes

**Mistake:** You install `@babel/plugin-transform-arrow-functions` manually and also use `@babel/preset-env` with targets that include browsers requiring that transform.

**What happens:** The plugin runs twice — once from your `plugins` array (before presets) and once from inside `preset-env`. The second pass is a no-op because the first already rewrote the nodes, so functionally it is fine. But it wastes time and signals a config hygiene problem.

**Fix:** Audit what a preset includes before adding explicit plugins. For `@babel/preset-env`, the `debug: true` option (covered in L05) prints every plugin it activates.

---

### Pitfall 5: Forgetting that a transform plugin auto-enables its syntax plugin

**Mistake:** You add `@babel/plugin-syntax-class-properties` to parse class fields, and *also* add `@babel/plugin-transform-class-properties` to transform them. You think both are required.

**What happens:** No error, but you have an unnecessary entry. The transform plugin already enables the syntax plugin internally.

**Fix:** When using a transform plugin, you do not need the corresponding syntax plugin. Only reach for a bare syntax plugin when you want to parse but explicitly not transform — for example, when writing a linter or a custom AST analysis tool.

---

### Pitfall 6: Ordering plugins incorrectly so a dependent transform sees the wrong node type

This is the hardest pitfall because it is often silent — the output compiles, it runs, but it is structurally different from what a correct ordering would produce.

**Mistake:** You rely on plugin B consuming the output of plugin A, but you list B before A.

**Fix:** Think about the data flow in the AST. Ask: "What node type does plugin B expect to see? Does plugin A produce that node type or consume it?" If A produces what B needs, A must come first (lower index in the `plugins` array).

---

## Terms used

**Plugin**
A Babel module that exports a visitor-based transform. The unit of transformation. Operates on AST nodes and rewrites them during the transform phase.

**Preset**
A curated, shareable collection of plugins (and optionally other presets) packaged as a single installable module. A convenience layer — under the hood it is still just plugins.

**Syntax plugin**
A plugin whose sole job is to tell `@babel/parser` to accept a new syntax token or grammar rule. It does not rewrite anything. Naming convention: `@babel/plugin-syntax-*`.

**Transform plugin**
A plugin that actually rewrites AST nodes from one shape to another. Usually auto-enables its matching syntax plugin. Naming convention: `@babel/plugin-transform-*` or `@babel/plugin-proposal-*`.

**Tuple form**
The two-element array notation for specifying a plugin or preset with options: `["plugin-name", { optionKey: value }]`. The only correct way to pass options to an individual plugin or preset inside a Babel config file.

**Plugin ordering (first-to-last)**
Within the `plugins` array, Babel applies plugins in the order they are listed, from index 0 to the last index.

**Preset ordering (last-to-first)**
Within the `presets` array, Babel processes presets in reverse order — the last entry in the array runs first.

**Plugin pass**
A single invocation of Babel's transform phase across all plugins on one file. Plugins within the same pass share a `state` object if they choose to communicate through it.

**Composability**
The property that each plugin's effect is self-contained and operates only on the shared AST. Plugins do not need to know about each other; they communicate only through the tree shape they produce and consume.

**Loose mode**
A per-plugin option (where supported) that trades spec-compliant correctness for simpler, smaller output. Always verify whether a plugin supports `loose` before relying on it; behavior varies by plugin.

---

## Going deeper

Now that you understand how transforms are packaged and ordered, the natural question is: which plugins should I even include? For most projects targeting a spread of browser versions, the answer is `@babel/preset-env` — and the real skill is *configuring its targets* so it only includes the plugins your users actually need.

**L05: @babel/preset-env, Targets, and Browserslist** shows you how `preset-env` uses a browserslist query to determine which plugins to activate, how tightening targets shrinks output, and how to audit exactly which transforms fired on a given build. The ordering knowledge from this lesson is the prerequisite: once you know that `preset-env` is just a managed list of plugins that follows the same ordering rules you just learned, its configuration options stop feeling magic and start feeling mechanical.

Before moving on, cement this lesson by doing one manual experiment: run `npx babel --version` to confirm your install, pick any two of the three plugins from Step 4, and try both orderings on a file that uses both syntaxes. Confirm that for those two plugins, either order produces equivalent output. Then swap to the class/class-properties pair from Step 6 and reproduce the ordering difference. Once you have *seen* the difference in a terminal window, the rules will not slip from memory.
