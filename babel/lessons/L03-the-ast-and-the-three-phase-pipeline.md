# The AST and the Three-Phase Pipeline
> **The heart of Babel**: every transform — no matter how simple or complex — is just a walk over a tree.

**Tier:** Novice  ·  **Lesson handle:** Paste several snippets into astexplorer.net (Babel parser mode) and annotate the trees: identify Identifier, VariableDeclaration, ArrowFunctionExpression, and CallExpression nodes, and trace how one source construct maps to a subtree. Then write a script that calls @babel/parser directly and prints the top-level node types of a file.

---

## Intuition

Imagine you are a translator hired to convert a legal contract from British English to American English. You could approach this two ways.

**Option A — text manipulation:** scan the document character by character, swapping "colour" for "color," "whilst" for "while," and "the 3rd day of the month of March" for "March 3rd." This works — until you hit a sentence like `"The colour of the flag shall not change whilst negotiations are ongoing."` and your regex for "whilst" also fires inside a quoted passage you were supposed to leave alone, corrupting meaning you never intended to touch.

**Option B — structured understanding:** first, parse the contract into a structured representation — clauses, sub-clauses, defined terms, quoted passages. Then walk that structure and apply rules only to the right kinds of nodes. Quoted passages are a different node type; the rule never fires there. Precision is built in.

Babel is Option B, applied to JavaScript source code.

The **Abstract Syntax Tree (AST)** is Babel's structured representation of your code. It is a tree of nested objects, each describing one syntactic construct: a variable declaration, a function call, an identifier name. The tree captures the meaning of your code — its grammar — stripped of surface details like whitespace and comments. Once your code lives as a tree, you can walk it, inspect it, and rewrite any subtree with surgical precision. String replacement can never match that.

The three-phase pipeline is the machinery Babel uses to get code in and out of that tree:

1. **Parse** — source text → AST
2. **Transform** — AST → modified AST
3. **Generate** — modified AST → source text

Every plugin, every preset, every transform in the entire Babel ecosystem plugs into exactly one of these phases (overwhelmingly the second). Understanding the pipeline means you understand where to look when something goes wrong — and where to hook in when you want to do something new.

---

## What's Actually Happening

### Phase 1: Parse — @babel/parser

`@babel/parser` (formerly called Babylon) is the package that reads your JavaScript source and produces an AST. It is a hand-written recursive descent parser — not a tool-generated one — which gives it the flexibility to handle Babel's extended syntax surface, including JSX, TypeScript annotations, decorators, and proposals that are not yet in the ECMAScript spec.

The parser works in two internal sub-steps:

**Lexing (tokenization):** The raw character stream is broken into a flat list of *tokens* — the smallest meaningful units. The source string `const x = 42;` produces tokens roughly like:

```
Keyword("const")  Identifier("x")  Punctuator("=")  NumericLiteral(42)  Punctuator(";")
```

Tokens carry type and value but no structural relationship. They are not a tree; they are a sequence.

**Parsing:** The token stream is consumed by a grammar that recognizes how tokens combine into syntactic constructs. `const x = 42;` is a `VariableDeclaration` containing one `VariableDeclarator` whose `id` is an `Identifier` and whose `init` is a `NumericLiteral`. The parser builds these nested objects and links them into a tree rooted at a `File` node.

The result is a plain JavaScript object that you can `console.log`, serialize to JSON, or inspect at [astexplorer.net](https://astexplorer.net) (select "babel" under the parser dropdown).

**The Babel AST spec** is a superset of the ESTree spec used by tools like ESLint and Acorn. Where ESTree and Babel diverge, Babel's nodes tend to carry richer information (for example, Babel splits string literals and template literals more explicitly, and TypeScript nodes are Babel-specific).

Every node in a Babel AST shares a common shape:

```js
{
  type: "VariableDeclaration",   // the grammar rule this node represents
  start: 0,                       // character offset where this node begins
  end: 14,                        // character offset where this node ends
  loc: {                          // line/column coordinates
    start: { line: 1, column: 0 },
    end:   { line: 1, column: 14 }
  },
  // ...node-specific fields follow
}
```

The `type` field is the single most important field in any node — it is what the transform phase pattern-matches on. The `loc` (location) information is what source maps consume in phase 3.

---

### Phase 2: Transform — @babel/traverse

Once an AST exists, plugins walk it and rewrite it. `@babel/traverse` is the package that does the walking.

Traversal works via the **Visitor pattern**: you provide an object whose keys are node type names. When the traverser encounters a node whose type matches a key, it calls your function. This is called "entering" the node. When the traverser finishes with that node and all its descendants, it can call a second function called "exiting" the node.

```js
traverse(ast, {
  ArrowFunctionExpression(path) {
    // called every time the traverser enters an ArrowFunctionExpression node
  },
  VariableDeclaration: {
    enter(path) { /* entering */ },
    exit(path)  { /* exiting  */ },
  }
});
```

The argument passed to your visitor function is not the raw node — it is a **Path**. A Path is a richer wrapper that knows:

- The node itself (`path.node`)
- The parent node (`path.parent`)
- The scope chain at this location (`path.scope`)
- Methods to replace, remove, or insert nodes (`path.replaceWith(...)`, `path.remove()`, `path.insertBefore(...)`, etc.)

The scope awareness is crucial. If you are turning an arrow function into a regular `function` expression, you need to know whether `this` inside the arrow function was captured from an outer scope or not — and `path.scope` gives you that context. Regex on text gives you nothing.

**@babel/types** is the companion package that acts as the vocabulary for building and validating AST nodes. It exports a factory function for every node type in the spec:

```js
import * as t from "@babel/types";

// build a NumericLiteral node
const node = t.numericLiteral(42);

// validate: is this node an Identifier?
t.isIdentifier(someNode);  // → true or false

// assert: throws if it is not
t.assertIdentifier(someNode);
```

When a plugin needs to insert new nodes into the tree, it uses `@babel/types` factories rather than constructing raw objects by hand. This matters because factories set all required fields to valid defaults, preventing malformed nodes from reaching the generator.

---

### Phase 3: Generate — @babel/generator

After transform, the AST is walked a final time by `@babel/generator`. This package serializes the tree back into a string of JavaScript source code — printing each node type according to formatting rules baked into the generator.

The generator also emits a **source map**: a separate file (or an inline data URL) that records, for each character range in the output, which character range in the original input it came from. This mapping is what lets your browser's DevTools show you the original source when you set a breakpoint in transpiled code.

If your plugin introduces new nodes without location information, the generator cannot record a source mapping for them — a silent bug that will confuse anyone trying to debug transformed code in production. (This is covered in depth in L09.)

---

### The full picture

```
Source text
    │
    ▼
@babel/parser ──────────────────── Tokens (internal)
    │                                      │
    │                               Grammar rules
    │                                      │
    ▼                                      ▼
  AST  ──────────────────────────── File node
    │                              └── Program node
    │                                  └── [statement nodes...]
    │
    ▼
@babel/traverse + plugins
    │   (visitor functions walk and rewrite nodes)
    │
    ▼
  AST (modified)
    │
    ▼
@babel/generator
    │
    ▼
Output source text  +  source map
```

When you run `babel src/ --out-dir dist/`, this entire pipeline runs once per file. When you use `@babel/core`'s programmatic API, the same three-phase sequence executes inside `babel.transform()` or `babel.transformFile()`.

---

## The Workflow (copy this)

### Step 1: See a real AST in your browser

Open [astexplorer.net](https://astexplorer.net). In the top toolbar:

- Language: **JavaScript**
- Parser: **@babel/parser** (or "babel")

Paste the following four snippets one at a time. After each paste, the right pane shows the live AST. Use the cursor: clicking on a piece of source highlights the corresponding node in the tree, and vice versa.

**Snippet A — variable declaration:**
```js
const greeting = "hello";
```
Find: `VariableDeclaration` → `declarations[0]` → `VariableDeclarator` → `id` (an `Identifier`) and `init` (a `StringLiteral`).

**Snippet B — arrow function:**
```js
const double = (x) => x * 2;
```
Find: the `VariableDeclarator`'s `init` is an `ArrowFunctionExpression`. Its `params` array holds one `Identifier`. Its `body` — because there are no curly braces — is a `BinaryExpression`, not a `BlockStatement`.

**Snippet C — function call:**
```js
console.log("hello", 42);
```
Find: an `ExpressionStatement` wrapping a `CallExpression`. The `callee` is a `MemberExpression` (`console.log`). The `arguments` array holds a `StringLiteral` and a `NumericLiteral`.

**Snippet D — mixed:**
```js
const greet = (name) => {
  const msg = `Hello, ${name}!`;
  console.log(msg);
};
```
Find: the arrow function's `body` is now a `BlockStatement` (curly braces). Inside, a `TemplateLiteral` node with `quasis` (the static string parts) and `expressions` (the interpolated parts).

For each snippet, annotate on paper (or a text file):
- The root node type
- The path from root to the deepest interesting node
- At least one `loc` value and what it refers to in the source

### Step 2: Install the packages

```bash
mkdir babel-ast-demo && cd babel-ast-demo
npm init -y
npm install --save-dev @babel/parser @babel/traverse @babel/generator @babel/types
```

### Step 3: Write the introspection script

Create `inspect.mjs`:

```js
import { readFileSync } from "fs";
import { parse } from "@babel/parser";
import traverse from "@babel/traverse";

// Read the target file from the command line
const src = readFileSync(process.argv[2], "utf8");

// Phase 1: parse
const ast = parse(src, {
  sourceType: "module",   // handle import/export
  plugins: ["jsx"],       // enable JSX if present; safe to include always
});

// Print top-level statement types
console.log("=== Top-level node types ===");
ast.program.body.forEach((node, i) => {
  console.log(`  [${i}] ${node.type}`);
});

// Phase 2: traverse — count every node type in the file
const counts = {};
traverse.default(ast, {
  enter(path) {
    const t = path.node.type;
    counts[t] = (counts[t] ?? 0) + 1;
  },
});

console.log("\n=== All node types (count) ===");
Object.entries(counts)
  .sort((a, b) => b[1] - a[1])
  .forEach(([type, n]) => console.log(`  ${type}: ${n}`));
```

> Note: `@babel/traverse` is a CommonJS package that exposes its function as `.default` when imported from an ES module. If your environment gives you an error, either use `import traverse from "@babel/traverse"` and call `traverse.default(...)`, or rename your file to `.cjs` and use `require`.

### Step 4: Create a sample file to analyze

Create `sample.js`:

```js
import { useState } from "react";

const Counter = () => {
  const [count, setCount] = useState(0);

  const increment = () => setCount((c) => c + 1);

  return (
    <button onClick={increment}>
      Count: {count}
    </button>
  );
};

export default Counter;
```

### Step 5: Run it

```bash
node inspect.mjs sample.js
```

Expected shape of output (exact counts vary):

```
=== Top-level node types ===
  [0] ImportDeclaration
  [1] VariableDeclaration
  [2] ExportDefaultDeclaration

=== All node types (count) ===
  Identifier: 14
  ArrowFunctionExpression: 3
  CallExpression: 3
  ...
```

### Step 6: Extend the script to print one full node

Add this after the traverse:

```js
// Print the first CallExpression node in full
traverse.default(ast, {
  CallExpression(path) {
    console.log("\n=== First CallExpression ===");
    console.log(JSON.stringify(path.node, null, 2));
    path.stop(); // stop traversal after the first match
  },
});
```

Read the printed JSON and locate:
- `callee.type` and `callee.name` (or `callee.object` / `callee.property` if it is a MemberExpression)
- `arguments` array and the type of each argument
- `start`, `end`, and `loc` — find those character offsets in `sample.js`

---

## Produce the Artifact

Your deliverable is a completed annotation sheet plus a working script. Fill in this template:

```
SNIPPET ANNOTATIONS
===================

Snippet A: const greeting = "hello";
  Root: File > Program > body[0] = _______________
  id node type: _______________
  id.name: _______________
  init node type: _______________
  init.value: _______________
  loc.start of the whole declaration: line ___, col ___

Snippet B: const double = (x) => x * 2;
  init.type (the right-hand side of =): _______________
  init.params[0].type: _______________
  init.body.type (because no curly braces): _______________
  init.body.operator: _______________

Snippet C: console.log("hello", 42);
  Outermost statement type: _______________
  expression.type: _______________
  expression.callee.type: _______________
  expression.callee.object.name: _______________
  expression.callee.property.name: _______________
  expression.arguments[0].type: _______________
  expression.arguments[1].type: _______________

Snippet D: const greet = (name) => { ... };
  init.body.type: _______________  (compare with Snippet B)
  Inside body: declarations[0].init.type for the template literal: _______________
  How many quasis does the TemplateLiteral have? ___
  How many expressions? ___

SCRIPT OUTPUT
=============
Top-level node types from sample.js:
  [0]: _______________
  [1]: _______________
  [2]: _______________

Most frequent node type: _______________ (count: ___)

First CallExpression.callee.type: _______________
```

---

## Pitfalls

**Pitfall 1: Confusing tokens with nodes.**

Tokens are the lexer's output — a flat list, no structure. Nodes are the parser's output — a nested tree. You almost never work with tokens directly in Babel. If you find yourself thinking "I want to find the token for `const`," you actually want `VariableDeclaration` nodes. The tree is the interface.

*Fix:* Always start at astexplorer.net and find the node type first. Then write a visitor for that type.

---

**Pitfall 2: Forgetting that `@babel/traverse`'s default export behaves differently in ESM vs CJS.**

```js
// This may fail in ESM:
import traverse from "@babel/traverse";
traverse(ast, { ... }); // TypeError: traverse is not a function
```

*Fix:* In ESM contexts, the function lives at `.default`:

```js
import traverse from "@babel/traverse";
traverse.default(ast, { ... });
```

Or use a `.cjs` extension and `require("@babel/traverse")`.

---

**Pitfall 3: Mutating `path.node` directly instead of using `path.replaceWith()`.**

```js
// Wrong — you are mutating the node but not telling Babel the tree changed
ArrowFunctionExpression(path) {
  path.node.type = "FunctionExpression"; // this does not work
}
```

Node types are not settable properties. The AST is a structured object graph — changing a string on one node does not rewire the parent's reference or update scope bindings.

*Fix:* Use the Path API to replace nodes:

```js
import * as t from "@babel/types";

ArrowFunctionExpression(path) {
  path.replaceWith(
    t.functionExpression(null, path.node.params, path.node.body)
  );
}
```

---

**Pitfall 4: Parsing with the wrong `sourceType`.**

If your file uses `import` or `export`, you must pass `sourceType: "module"` to `@babel/parser`. The default is `"script"`, and the parser will throw a syntax error on the `import` keyword.

```js
// Wrong for ES modules:
const ast = parse(src);

// Correct:
const ast = parse(src, { sourceType: "module" });
```

If you don't know which you'll be parsing, `sourceType: "unambiguous"` tells the parser to infer the type from the presence of `import`/`export` — but be aware this heuristic can misfire on unusual files.

---

**Pitfall 5: Reading `ast.body` instead of `ast.program.body`.**

The root node from `@babel/parser` is a `File` node, not a `Program` node. The `Program` is `ast.program`. Statements live in `ast.program.body`, not `ast.body`.

```js
// Wrong:
ast.body.forEach(...); // TypeError: Cannot read properties of undefined

// Correct:
ast.program.body.forEach(...);
```

---

**Pitfall 6: Assuming arrow-function body type without checking.**

An `ArrowFunctionExpression` body can be either a `BlockStatement` (when curly braces are present) or an expression node of any type (when curly braces are absent and the body is a concise expression). Many beginners write visitors that assume one or the other, then break on the other case.

```js
// Fragile: assumes block body
ArrowFunctionExpression(path) {
  const firstStatement = path.node.body.body[0]; // crashes on concise arrows
}

// Robust: check first
ArrowFunctionExpression(path) {
  const { body } = path.node;
  if (t.isBlockStatement(body)) {
    const firstStatement = body.body[0];
    // ...
  } else {
    // body is a concise expression
    const expr = body;
    // ...
  }
}
```

---

## Terms Used

**Abstract Syntax Tree (AST)**
A tree data structure that represents the grammatical structure of source code. Each node corresponds to one syntactic construct (declaration, expression, identifier, etc.). "Abstract" because whitespace, comments, and formatting are stripped — only meaning-bearing structure remains.

**Token**
The smallest meaningful unit produced by the lexer. A token has a type (keyword, identifier, punctuator, literal, etc.) and a value. Tokens form a flat sequence, not a tree. You rarely touch them directly in Babel.

**Lexer / Tokenizer**
The component that reads raw characters and emits tokens. Inside `@babel/parser`, lexing and parsing happen in the same pass, but they are conceptually distinct sub-steps.

**Node**
One element of the AST. Has a `type` string, location metadata (`start`, `end`, `loc`), and type-specific fields (e.g., a `BinaryExpression` has `left`, `right`, and `operator`).

**@babel/parser**
The package that implements Phase 1. Reads source text, returns a `File` AST node. Formerly called Babylon.

**@babel/traverse**
The package that implements Phase 2 traversal. Walks the AST depth-first and calls your visitor functions at matching node types.

**@babel/generator**
The package that implements Phase 3. Serializes a (possibly modified) AST back to source text and optionally emits a source map.

**@babel/types**
The node vocabulary library. Exports factory functions (`t.identifier("x")`, `t.numericLiteral(42)`, etc.) and type-checking predicates (`t.isIdentifier(node)`) for every node type in the Babel AST spec.

**Visitor pattern**
A design pattern where you define handlers keyed by type, and a walker calls them automatically when it encounters matching nodes. Babel's transform API is built entirely on this pattern.

**Path**
The rich wrapper object passed to visitor functions by `@babel/traverse`. A Path knows the current node, its parent, its scope, and exposes mutation methods (`replaceWith`, `remove`, `insertBefore`, etc.).

**Scope**
The set of bindings (variable names, function names) visible at a given point in the AST. `path.scope` in `@babel/traverse` gives you this information and is essential for writing transforms that do not break variable references.

**Source map**
A file (or inline blob) that records the mapping between character ranges in the output and character ranges in the original input. Used by DevTools to show original source at runtime. Produced by `@babel/generator`.

**ESTree**
A community standard for JavaScript AST shapes, followed by tools like ESLint and Acorn. Babel's AST is a superset of ESTree, with additional node types for JSX, TypeScript, and proposals.

**`sourceType`**
A `@babel/parser` option: `"script"` (the default), `"module"` (required for `import`/`export`), or `"unambiguous"` (inferred). Getting this wrong is a very common first-time parse error.

---

## Going Deeper

**Read next:**
- The [Babel AST spec](https://github.com/babel/babel/blob/main/packages/babel-parser/ast/spec.md) — the authoritative list of every node type, its fields, and which fields are required vs. optional. Bookmark this; you will return to it every time you write a plugin.
- The [astexplorer.net source](https://github.com/fkling/astexplorer) — studying how it renders arbitrary ASTs will deepen your intuition for tree shapes.
- `@babel/types` source code — each factory function's signature tells you exactly which fields a node requires.

**Practice beyond the lesson:**
Take any JavaScript file you know well — a utility module, a React component, a config file — run it through the inspect script, and explain in plain English what every top-level node represents. Do this until reading an AST object feels as natural as reading the source.

**Bridge to the next rung:**
Now that you know what the three phases are and what the tree looks like, L04 examines *how transforms are packaged*: plugins are visitor objects, and presets are ordered collections of plugins. The ordering rules that determine which visitor runs first — and why it matters for correctness — follow directly from understanding phase 2 traversal.
