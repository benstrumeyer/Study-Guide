# Writing a Plugin: The Visitor Pattern
> **From user to author**: implement a verified, scope-aware Babel plugin using the visitor pattern, path manipulation, and @babel/types builders.

**Tier:** Advanced  ·  **Lesson handle:** Write a small but real Babel plugin — one that strips `console.*` calls in production — using path manipulation and `@babel/types` builders, tested with `@babel/core`'s `transformSync` over input/output fixtures so the transform is verified, not just hand-waved.

---

## Intuition

Picture a team of surgeons operating on a patient, except the patient is your source code turned into a tree, and each surgeon specializes in exactly one kind of tissue. The first surgeon handles only liver cells; the second, only kidney cells. Neither surgeon roams around looking for work — they sit still, and the hospital (Babel's traversal engine) walks the patient past each one in the correct order. When a surgeon sees their tissue type, they act. When they don't, the patient glides past untouched.

That is the visitor pattern. Your plugin says: "When you walk past a `CallExpression` node, call this function." Babel's traverser does the walking. Your function does the surgery — inspecting, replacing, or removing the node it receives.

The subtlety that trips most first-time plugin authors is confusing the *node* with the *path*. A node is raw data: it knows its type, its children, maybe its source location. A path is the node in context: it knows its parent, its siblings, the scope it lives in, and it carries the methods — `replaceWith`, `remove`, `insertBefore`, `skip` — that let you mutate the tree safely without breaking the traverser's bookkeeping. You never mutate nodes directly. You always go through the path.

Here is the concrete thing you will build: a plugin called `babel-plugin-strip-console`. It removes every `console.log(...)`, `console.warn(...)`, `console.error(...)`, and any other `console.*` call from your source, leaving the rest of the file untouched. It is small enough to fit in one screen, real enough to be useful in a production build pipeline, and it exercises every concept this lesson covers.

---

## What's actually happening

### The plugin shape

A Babel plugin is a function that receives the `@babel/core` API object and returns a plain object with a `visitor` property:

```js
module.exports = function myPlugin(api) {
  return {
    visitor: {
      // node-type handlers go here
    },
  };
};
```

The `api` object gives you references to `@babel/types` (as `api.types` or conventionally destructured as `t`), the current Babel version, and utility helpers. Most plugins destructure it immediately:

```js
module.exports = function({ types: t }) {
  return {
    visitor: { /* ... */ },
  };
};
```

### The traversal and the visitor

When Babel traverses the AST, it visits every node twice: once on the way *in* (entering the subtree rooted at that node) and once on the way *out* (after all children have been visited). By default, a bare function in your visitor is the `enter` handler:

```js
visitor: {
  CallExpression(path) { /* fires on enter */ }
}
```

You can be explicit using object notation:

```js
visitor: {
  CallExpression: {
    enter(path) { /* fires before children */ },
    exit(path)  { /* fires after all children */ },
  }
}
```

**Why does `exit` matter?** If your transform produces new nodes and you handle them in `enter`, you risk re-visiting nodes you just created — an infinite-loop hazard. Handling in `exit` means children have already been transformed; your newly inserted nodes won't be re-traversed by that same visitor pass unless you explicitly call `path.traverse` again. For the strip-console plugin, `enter` is fine because we are only removing nodes, never inserting ones that need further transformation.

### The path abstraction

A `NodePath` (the object your handler receives) carries:

| Property / method | What it gives you |
|---|---|
| `path.node` | The raw AST node |
| `path.parent` | The raw parent node |
| `path.parentPath` | The parent's path (full context) |
| `path.scope` | The lexical scope object; knows every binding visible here |
| `path.replaceWith(node)` | Swap this node for another; path stays valid |
| `path.replaceWithMultiple([...])` | Swap for multiple statements |
| `path.remove()` | Detach this node from the tree |
| `path.insertBefore(node)` | Inject a sibling before |
| `path.insertAfter(node)` | Inject a sibling after |
| `path.skip()` | Tell the traverser not to descend into children of this node |
| `path.stop()` | Halt the entire traversal immediately |
| `path.get('callee')` | Get the child path at a named property |
| `path.isCallExpression()` | Type guard (returns boolean) |

You should never do `path.node.type = 'Something'` or mutate `path.node` properties by hand unless `@babel/types` has no builder for what you need. Always prefer the path API.

### @babel/types: validated node construction

`@babel/types` (aliased as `t` throughout Babel's ecosystem) serves two purposes:

1. **Builders** — factory functions that produce correctly shaped AST nodes: `t.identifier('x')`, `t.callExpression(callee, args)`, `t.stringLiteral('hello')`. Each builder validates its arguments and throws a readable error if you pass the wrong shape, which is far better than a cryptic crash during code generation.

2. **Type guards** — boolean predicates that check node shapes: `t.isIdentifier(node)`, `t.isMemberExpression(node, { computed: false })`. The second argument is an optional shape-check: every property you pass must match. These are the right tool for narrowing inside a visitor handler.

For the strip-console plugin, you need two guards:
- `t.isMemberExpression(node)` — to verify the callee is `something.something`
- `t.isIdentifier(node, { name: 'console' })` — to verify the object is literally `console`

### Scope and binding awareness

The `path.scope` object is Babel's model of the lexical scope chain. It knows every binding introduced in the current scope and every outer scope. You need it whenever you:

- **Rename an identifier** — instead of blindly replacing every occurrence of `x`, call `path.scope.rename('x', 'newName')`. Babel tracks all references and renames them consistently without touching unrelated `x` identifiers in sibling scopes.
- **Generate a fresh name** — `path.scope.generateUidIdentifier('temp')` returns an `Identifier` node whose name is guaranteed unique within this file.
- **Check whether a binding is used** — `path.scope.getBinding('myVar')` returns a `Binding` object; `.referenced` tells you if any reference to it exists.

For strip-console, scope awareness is light: we are removing nodes, not renaming things. But any plugin that introduces new variable declarations must use `generateUidIdentifier` to avoid shadowing a name the user already uses.

### State and plugin options

Your visitor handlers receive a second argument, `state`:

```js
visitor: {
  CallExpression(path, state) {
    const opts = state.opts; // plugin options object
  }
}
```

`state.opts` is the options object the user passed in the config. For a plugin configured as:

```json
["./strip-console", { "strip": ["log", "warn"] }]
```

`state.opts` would be `{ strip: ["log", "warn"] }`. This lets you make behavior configurable without hardcoding.

`state.file` gives you the current `BabelFile`, useful for emitting warnings or reading file metadata.

### Idempotency and the re-traversal hazard

A transform is **idempotent** if running it twice produces the same result as running it once. This is a practical safety property: Babel pipelines sometimes run the same file through multiple passes, and a non-idempotent transform creates subtle bugs.

The re-traversal hazard is related: if you create a node inside a visitor and that new node matches one of your visitor's keys, Babel will call your visitor on the new node too, which might create another new node, and so on forever. The defenses are:

- Use `exit` instead of `enter` when your transform creates children — by `exit` time, children are already processed.
- Call `path.skip()` on a replacement node you just inserted if you know it shouldn't be further transformed.
- Never call `path.traverse` with the same visitor inside that visitor's own handler.

---

## The workflow (copy this)

**1. Scaffold the project**

```
mkdir babel-plugin-strip-console
cd babel-plugin-strip-console
npm init -y
npm install --save-dev @babel/core @babel/types
```

Your plugin itself has zero runtime dependencies (the plugin file is a plain Node module). `@babel/core` and `@babel/types` are devDependencies because they are only needed during transformation.

**2. Write the plugin**

Create `index.js` at the package root (this is what `main` points to in `package.json`).

**3. Write the test harness**

Create `__tests__/strip-console.test.js`. Use `@babel/core`'s `transformSync` to feed known input strings through your plugin and assert the output matches expected strings. This is the fixture pattern: input/output pairs that make regressions immediately visible.

Install a test runner — Jest works well because `@babel/core` is already in the dependency graph and Jest's transform pipeline is a natural fit:

```
npm install --save-dev jest
```

Add to `package.json`:
```json
"scripts": {
  "test": "jest"
}
```

**4. Run tests in watch mode while you develop**

```
npx jest --watch
```

Red, green, refactor. The test output shows exactly what Babel emitted versus what you expected. No guessing.

**5. Verify edge cases manually**

For any case that feels ambiguous — what if `console` is shadowed by a local variable? what if the call is used as an argument? — write a specific fixture test. Do not rely on intuition.

**6. Add the plugin to a real config**

Once your tests pass, install the plugin in another project:

```
npm install --save-dev ../babel-plugin-strip-console
```

Or use `require` directly in `babel.config.js`:

```js
module.exports = {
  plugins: [require('./babel-plugin-strip-console')],
};
```

---

## Produce the artifact

### The plugin: `index.js`

```js
/**
 * babel-plugin-strip-console
 *
 * Removes console.* call expression statements from the AST.
 * Configurable via options.methods (default: all methods).
 *
 * Example config:
 *   ["./index.js", { "methods": ["log", "warn"] }]
 */
module.exports = function stripConsolePlugin({ types: t }) {
  /**
   * Returns true if `node` looks like `console.someMethod`.
   * We check:
   *   1. callee is a MemberExpression (not computed, i.e. dot notation)
   *   2. the object of the MemberExpression is the identifier `console`
   *   3. the property is an Identifier (i.e. a real method name, not a variable)
   */
  function isConsoleCall(node, allowedMethods) {
    if (!t.isCallExpression(node)) return false;

    const callee = node.callee;
    if (!t.isMemberExpression(callee, { computed: false })) return false;
    if (!t.isIdentifier(callee.object, { name: 'console' })) return false;
    if (!t.isIdentifier(callee.property)) return false;

    // If the caller restricts to specific methods, check membership.
    if (allowedMethods && allowedMethods.length > 0) {
      return allowedMethods.includes(callee.property.name);
    }

    // No restriction — strip every console.* call.
    return true;
  }

  return {
    name: 'strip-console', // appears in error messages and stack traces

    visitor: {
      /**
       * We visit ExpressionStatement rather than CallExpression so that we
       * remove the entire statement — including the trailing semicolon —
       * rather than leaving behind a naked expression with no content.
       *
       * Visiting ExpressionStatement also makes it easier to handle the
       * edge case of console calls used as the expression in a comma
       * sequence or as an argument to another call (we deliberately do NOT
       * strip those, because the return value might matter — see Pitfalls).
       */
      ExpressionStatement(path, state) {
        const methods = state.opts && state.opts.methods
          ? state.opts.methods
          : null; // null means "all methods"

        if (isConsoleCall(path.node.expression, methods)) {
          path.remove();
        }
      },
    },
  };
};
```

### The test file: `__tests__/strip-console.test.js`

```js
const { transformSync } = require('@babel/core');
const plugin = require('../index');

/**
 * Thin helper: runs the plugin on `input` and returns the trimmed output.
 * Pass `opts` to simulate plugin options.
 */
function transform(input, opts = {}) {
  const result = transformSync(input, {
    plugins: [[plugin, opts]],
    // We do not need any preset — the plugin stands alone.
    // configFile: false prevents Babel from picking up a project-level config.
    configFile: false,
  });
  return result.code.trim();
}

// ─── Basic removal ────────────────────────────────────────────────────────────

test('removes console.log', () => {
  const input = `
    const x = 1;
    console.log('hello');
    const y = 2;
  `;
  const output = transform(input);
  expect(output).not.toContain('console.log');
  expect(output).toContain('const x = 1');
  expect(output).toContain('const y = 2');
});

test('removes console.warn', () => {
  const input = `console.warn('oops');`;
  expect(transform(input)).toBe('');
});

test('removes console.error', () => {
  const input = `console.error(new Error('boom'));`;
  expect(transform(input)).toBe('');
});

test('removes all console.* methods by default', () => {
  const input = `
    console.log('a');
    console.warn('b');
    console.error('c');
    console.info('d');
    console.debug('e');
  `;
  expect(transform(input)).toBe('');
});

// ─── Options: restrict to specific methods ────────────────────────────────────

test('only removes listed methods when options.methods is set', () => {
  const input = `
    console.log('remove me');
    console.warn('keep me');
  `;
  const output = transform(input, { methods: ['log'] });
  expect(output).not.toContain('console.log');
  expect(output).toContain('console.warn');
});

// ─── Edge cases: should NOT strip ─────────────────────────────────────────────

test('does NOT strip console call used as a function argument', () => {
  // The return value of console.log is `undefined`, but the author put it
  // inside another call — removing it would change the argument count.
  // Our ExpressionStatement visitor only fires on top-level expression
  // statements, so this is preserved.
  const input = `doSomething(console.log('x'));`;
  const output = transform(input);
  expect(output).toContain('console.log');
});

test('does NOT strip console call used in a variable declaration', () => {
  // Pathological but valid: `const x = console.log(42);`
  // The result is undefined, but removing it would drop the declaration.
  const input = `const x = console.log(42);`;
  const output = transform(input);
  expect(output).toContain('console.log');
});

test('preserves unrelated code', () => {
  const input = `
    function greet(name) {
      return 'Hello, ' + name;
    }
    console.log(greet('world'));
    module.exports = greet;
  `;
  const output = transform(input);
  expect(output).toContain('function greet');
  expect(output).toContain('module.exports = greet');
  expect(output).not.toContain('console.log');
});

// ─── Shadow safety ────────────────────────────────────────────────────────────

test('strips even when console is called with no arguments', () => {
  const input = `console.log();`;
  expect(transform(input)).toBe('');
});

test('does not crash on nested console calls (inner is not a statement)', () => {
  // The outer console.log call is a statement — it will be removed.
  // The inner call is an argument, so it is preserved by our design.
  // Either way, we should not crash.
  const input = `console.log(console.log('inner'));`;
  expect(() => transform(input)).not.toThrow();
});
```

Run the suite:

```
npx jest
```

All tests should be green immediately. If any fail, the Jest diff will show you exactly what was emitted versus expected — no guessing.

### Extending the plugin: scope-aware rename example

To illustrate scope and binding awareness, here is a separate, self-contained example — a plugin that renames every `foo` identifier to a unique name so it cannot collide with anything else in the file:

```js
// babel-plugin-rename-foo (illustrative — not part of strip-console)
module.exports = function({ types: t }) {
  return {
    visitor: {
      Program(path) {
        // generateUidIdentifier guarantees the name is unique in this file.
        const uid = path.scope.generateUidIdentifier('foo');
        // scope.rename traverses all references and renames them consistently.
        path.scope.rename('foo', uid.name);
      },
    },
  };
};
```

Notice that `scope.rename` is called on the `Program` path so it has access to the entire file's scope. Calling it on a narrower path would only rename bindings visible within that subtree — useful for intentionally scoped transforms.

### Using `enter` vs `exit`: a worked comparison

Suppose you are writing a plugin that wraps every `console.log` call in an `if (process.env.NODE_ENV !== 'production')` guard instead of removing it. The replacement node is an `IfStatement` containing the original `ExpressionStatement`. If you visit `ExpressionStatement` in `enter` mode and replace the node, Babel descends into your new `IfStatement`'s body — which contains another `ExpressionStatement` wrapping a `console.log` — and fires your handler again. Infinite loop.

The fix: use `exit` so that by the time your handler fires, children have already been processed and won't be re-visited by this pass. Or, after replacing, call `path.skip()` on the replacement path to tell Babel not to descend into it.

```js
ExpressionStatement: {
  exit(path, state) {
    if (!isConsoleCall(path.node.expression, null)) return;

    // Build: if (process.env.NODE_ENV !== 'production') { <original>; }
    const guard = t.ifStatement(
      t.binaryExpression(
        '!==',
        t.memberExpression(
          t.memberExpression(t.identifier('process'), t.identifier('env')),
          t.identifier('NODE_ENV')
        ),
        t.stringLiteral('production')
      ),
      t.blockStatement([path.node]) // reuse the existing node
    );
    path.replaceWith(guard);
    // path.skip() here would also work as an alternative to using `exit`.
  },
},
```

---

## Pitfalls

### 1. Mutating `path.node` directly instead of using path methods

**Mistake:**
```js
path.node.type = 'Identifier';
path.node.name = 'undefined';
```

**Problem:** You bypass Babel's internal bookkeeping. The traverser has already catalogued this node's type; changing the type underneath it does not update the traversal stack, scope bindings, or code generator hints. You will get silent corruption or a crash during code generation.

**Fix:** Use `path.replaceWith(t.identifier('undefined'))`. The path API notifies the traverser that the node was replaced, updates references, and keeps things consistent.

---

### 2. Visiting `CallExpression` instead of `ExpressionStatement` for removal

**Mistake:**
```js
visitor: {
  CallExpression(path) {
    if (isConsoleCall(path.node, null)) path.remove();
  }
}
```

**Problem:** `CallExpression` can appear anywhere — as a statement, as an argument, inside a ternary, as the right side of an assignment. If you blindly remove the `CallExpression` node from inside a `VariableDeclarator`, you leave behind `const x = ;` — a syntax error.

**Fix:** Visit `ExpressionStatement` and check whether its `.expression` is a console call. This limits removal to cases where the call is the entire statement, which is the only safe case.

---

### 3. Forgetting `configFile: false` in tests

**Mistake:**
```js
transformSync(input, { plugins: [myPlugin] });
```

**Problem:** Babel will search up the directory tree for a `babel.config.js` or `.babelrc`. If your test runner happens to live inside a project that has such a file, extra transforms run silently. Your tests might pass locally and fail in CI because the project config differs.

**Fix:**
```js
transformSync(input, {
  plugins: [myPlugin],
  configFile: false,
  babelrc: false,
});
```

This locks the transform to exactly what you specified.

---

### 4. Checking `node.name === 'console'` instead of using a type guard

**Mistake:**
```js
if (callee.object.name === 'console') { ... }
```

**Problem:** If `callee.object` is not an `Identifier` — for example, it is a `MemberExpression` like `window.console` — then `.name` is `undefined`, and `undefined === 'console'` is `false`. That is actually fine for this case, but accessing `.name` on node types that do not have it is a code smell. Worse, if the node is `null` (which Babel sometimes produces for synthetic nodes), you get a `TypeError`.

**Fix:**
```js
if (t.isIdentifier(callee.object, { name: 'console' })) { ... }
```

`t.isIdentifier` first checks the node type, then checks that every property in the second argument matches. It is null-safe and self-documenting.

---

### 5. Not guarding against a locally shadowed `console`

**Consider:**
```js
function silence() {
  const console = { log: () => {} }; // mocked console
  console.log('this is not the real console');
}
```

Your plugin as written will strip `console.log('this is not the real console')` even though `console` here is a local mock, not the global. Whether that is correct behavior depends on your use case, but you should make the decision deliberately.

**Fix if you want to be scope-safe:**
```js
ExpressionStatement(path, state) {
  if (!isConsoleCall(path.node.expression, null)) return;

  // Check whether `console` resolves to a local binding in this scope.
  const binding = path.scope.getBinding('console');
  if (binding) {
    // `console` is locally declared — leave it alone.
    return;
  }

  path.remove();
},
```

`getBinding` returns `null` (or `undefined`) if the name is not declared in any reachable scope, which means it must be a global — the real `console`.

---

### 6. Generating new identifier names with string concatenation

**Mistake:**
```js
const tempName = '_temp' + Math.random();
const id = t.identifier(tempName);
```

**Problem:** Random suffixes are ugly, non-deterministic (bad for caching and source maps), and not guaranteed unique across all identifiers in the file.

**Fix:**
```js
const id = path.scope.generateUidIdentifier('temp');
// → Identifier with name like `_temp`, `_temp2`, `_temp3`, etc.
// guaranteed unique within the file
```

---

### 7. Re-traversing nodes you just created (infinite loop)

**Mistake:**
```js
visitor: {
  Identifier(path) {
    if (path.node.name === 'foo') {
      path.replaceWith(t.identifier('foo')); // same name, "fresh" node
    }
  }
}
```

**Problem:** You replace the node with a new `Identifier` named `foo`. Babel sees a new node where the old one was and re-enters the visitor for it. It matches `name === 'foo'`. It replaces. Repeat forever.

**Fix:** Check before replacing. In this case, the fix is obvious — do not replace an identifier with itself. In general, add a guard that detects "this node was already processed" by checking some property you set, or use `path.skip()` after replacing, or restructure to use `exit`.

---

## Terms used

**Visitor pattern**
A design pattern where a data structure (here, the AST) is walked by a traverser, and your code registers handlers per node type. Your code sits still; the traverser moves the data past it.

**NodePath (path)**
Babel's wrapper around a raw AST node that adds parent links, scope information, and the mutation API (`replaceWith`, `remove`, etc.). Always prefer path methods over direct node mutation.

**@babel/types (t)**
The package providing validated AST node builders (`t.identifier(...)`, `t.callExpression(...)`) and type-guard predicates (`t.isIdentifier(...)`, `t.isMemberExpression(...)`).

**enter / exit**
The two moments at which Babel can invoke your visitor handler for a given node: `enter` fires before children are visited; `exit` fires after all children have been visited.

**ExpressionStatement**
An AST node that wraps a bare expression used as a statement — e.g., `console.log('x');`. The expression is at `.expression`. Visiting this node type (rather than `CallExpression`) lets you safely remove the whole statement.

**MemberExpression**
An AST node representing property access: `object.property` (non-computed) or `object[property]` (computed). `console.log` is a non-computed `MemberExpression`.

**scope.getBinding(name)**
Returns the `Binding` object for a name if it is declared in any scope reachable from the current path, or `null`/`undefined` if the name is a global.

**scope.generateUidIdentifier(hint)**
Returns an `Identifier` node whose `.name` is guaranteed unique within the current file, using `hint` as a readable prefix.

**scope.rename(oldName, newName)**
Traverses all references to `oldName` within the scope and renames them consistently, without touching identifiers of the same name in unrelated scopes.

**idempotent transform**
A transform where applying it twice produces the same output as applying it once. A desirable property for any Babel plugin to avoid compounding errors in multi-pass pipelines.

**re-traversal hazard**
The infinite-loop risk that arises when a plugin creates a new node matching one of its own visitor keys, causing the visitor to fire on the new node, which creates another new node, and so on.

**state**
The second argument to every visitor handler. `state.opts` contains the plugin options object; `state.file` contains the current `BabelFile`.

**configFile: false / babelrc: false**
Options passed to `transformSync` in tests to prevent Babel from loading project-level config files, ensuring the test is isolated.

**fixture testing**
A testing approach where you define pairs of input and expected output strings and assert that your transform converts one to the other exactly. Preferred over snapshot testing for plugin development because the expected output is explicit and reviewable.

---

## Going deeper

**What to study next**

- **@babel/helper-plugin-utils** — a thin wrapper that validates your plugin signature and gives better error messages when a plugin is misconfigured. Worth adopting as a best practice for any plugin you publish.
- **@babel/traverse** — the standalone traversal package. Reading its source makes the path API click completely; you will see exactly how `replaceWith` notifies the traversal queue.
- **Macro patterns** — `babel-plugin-macros` lets you write Babel transforms that are invoked by explicit import rather than being applied globally, which is a safer pattern for library authors.
- **Testing with `babel-plugin-tester`** — a community utility that makes fixture-based testing even more ergonomic than raw `transformSync`, supporting snapshot comparison and inline fixtures.
- **AST Explorer** (astexplorer.net) — set the transform to Babel and the plugin pane to "your own plugin." You can prototype and iterate on a visitor in the browser with live AST and output panels side by side.

**Bridge to rung 9 — Source Maps and Debugging Transformed Code**

You can now write a plugin that transforms the tree. But once Babel emits the transformed code, the line numbers no longer match your original source. A stack trace pointing to line 47 of the bundle is useless — it should point to line 12 of your original file. Rung 9 explains what source maps encode, how Babel produces them, how downstream tools compose them, and — critically — why careless node-building inside plugins silently corrupts them. When you use `t.identifier('x')` without copying the original node's source location, you are throwing away the map information for that node. Rung 9 shows you what that looks like in a debugger and how to fix it.
