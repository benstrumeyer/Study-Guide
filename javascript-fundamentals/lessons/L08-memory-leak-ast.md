# Memory & AST explorer

> How JavaScript objects live and die in memory — and how a codemod walks the parse tree to transform source code the same way your editor's "rename symbol" does.

## Intuition

**Memory half.** Imagine a cloakroom where you hand in your coat (an object) and get a ticket (a reference). A `Map` is like a second attendant who *also* keeps a copy of your coat number. Even after you throw away your ticket, that attendant's copy means the coat can never be retrieved or discarded. A `WeakMap` is an attendant who writes your number in pencil: the moment *you* discard your ticket, they erase their note too — the coat can finally be collected.

**AST half.** Every JavaScript file is really just a tree of labeled boxes: "this is a `VariableDeclaration` with `kind: "var"` containing a `VariableDeclarator` named `x` whose initializer is `42`". A codemod is a program that opens every `VariableDeclaration` box, checks whether the `kind` label reads `"var"`, and if so relabels it `"const"`. It never searches text — it navigates the tree. That's why it handles edge cases that a regex rewrite misses.

## What's actually happening

### Memory lifecycle and GC

JavaScript is garbage-collected: the engine periodically finds objects that are no longer reachable from any root (global, stack frame, closure) and frees them. "Reachable" means there is *some* strong reference keeping them alive.

- **`Map<object, V>`** — the Map holds a **strong reference** to every key. If you store DOM nodes or user-object instances as keys and forget to call `map.delete(key)` when you're done, those objects can never be reclaimed even if every other part of the program has forgotten about them. This is the classic listener/cache leak.
- **`WeakMap<object, V>`** — holds only a **weak reference** to the key. The GC is free to collect the key (and its associated value disappears automatically) the moment no strong reference to that key exists anywhere else. You cannot iterate a WeakMap or ask its size — that's the trade-off for automatic cleanup.
- **`WeakRef<T>`** — lets you hold a weak reference to *any* object and dereference it with `.deref()` (returns `undefined` if already collected). Useful for caches where a stale miss is acceptable.
- **`FinalizationRegistry`** — registers a callback that fires *after* a target object is collected. It is not guaranteed to fire immediately or at all (the spec allows it), but in practice V8 and SpiderMonkey do fire it — useful for debugging and for releasing external (non-GC) resources.

### The AST and codemods

Parsing turns text into an **Abstract Syntax Tree** (AST): a JavaScript object graph where every construct in the language is a typed node. The standard shape is the [ESTree spec](https://github.com/estree/estree); Babel extends it slightly.

A **codemod** is a script that:
1. **Parses** the source into an AST (Babel's `@babel/parser`, acorn, etc.).
2. **Traverses** the tree — typically with a visitor pattern: "call this function whenever you see a `VariableDeclaration` node".
3. **Mutates** matching nodes (change `node.kind` from `"var"` to `"const"`).
4. **Prints** the modified AST back to source using a code generator (`@babel/generator`) that preserves formatting where possible.

This is exactly how Babel plugins work, how ESLint applies `--fix`, and how `jscodeshift` bulk-migrates thousands of files. The visitor pattern means you only touch the nodes you care about — the rest of the tree passes through unchanged.

## Walkthrough

The demo has two tabs.

### Tab 1 — Memory Leak & WeakMap

**Map (leaks) mode.** Every "Add item" creates a plain object `{ id }` as a cache key, calls `map.set(key, payload)`, and adds the item to the UI list. When you hit the trash icon, the item is removed from the UI array — but the `Map` entry is deliberately **not** deleted (simulating a real bug: you forgot to clean up). The red counter shows the Map size growing past the visible item count. Every removed item is a leaked object: the Map holds a reference the GC cannot break.

**WeakMap (safe) mode.** Same flow, but the cache is a `WeakMap`. When you remove an item, the `keyRefs` map (which held the last strong reference) drops it. Now nothing strong-references the key object, so the GC is free to collect it. A `FinalizationRegistry` callback fires asynchronously and logs the reclamation event in the green log panel. Note: GC is non-deterministic — the log may appear seconds later, or you may need to trigger GC manually in DevTools.

**Key insight:** the bug in Map mode is invisible in the UI. The list looks fine. The leak is only visible through a heap snapshot or by watching the Map's `.size` — exactly the situation that bites production apps.

### Tab 2 — AST / Codemod

**Before view.** Shows three `var` declarations. Below the code, every parsed `VariableDeclaration` node is shown as a collapsible tree entry. Click one to expand it and see its `kind`, `id.name`, and `init` fields — the exact shape `@babel/parser` would produce.

**After (transformed) view.** The codemod has walked the node list and set `kind: "const"` on every node where `kind === "var"`. The re-printed code shows `const` highlighted in green. The AST panel updates to match: every `kind` now reads `"const"`. This is the before/after diff you'd see running `jscodeshift` on a real file.

**What a real Babel plugin looks like:**
```js
// babel-plugin-var-to-const.js
export default function() {
  return {
    visitor: {
      VariableDeclaration(path) {
        if (path.node.kind === 'var') {
          path.node.kind = 'const';
        }
      },
    },
  };
}
```
The PoC's hand-rolled parser produces the same logical tree — just without Babel's full grammar.

## Tools

- **`WeakMap`** — a built-in JS collection with weak keys; use it whenever you need to associate data with an object but must not prevent GC (event listener metadata, per-instance caches, private class fields polyfill).
- **`WeakRef`** — hold a weak pointer to an object and dereference it on demand; use for optional caches where a miss is acceptable rather than a leak.
- **`FinalizationRegistry`** — register a cleanup callback that fires after an object is reclaimed; use for releasing external (C++/WASM/native) resources tied to a JS object, or for debugging leak fixes.
- **`Map` vs `WeakMap`** — Map is enumerable and sized, suitable for data you *own*; WeakMap is non-enumerable and auto-cleaning, suitable for metadata keyed on objects you *don't own*.
- **Chrome DevTools → Memory panel** — take heap snapshots before and after a suspected leak; sort by "Retained size" to find objects keeping large subgraphs alive; compare two snapshots to see what was allocated but not freed.
- **DevTools → Memory → Allocation timeline** — records every allocation over time; spikes that never come down are leaks.
- **`@babel/parser`** — parses JavaScript/TypeScript source into an ESTree-compatible AST; use it as the first step of any codemod or static analysis tool.
- **`@babel/traverse`** — visitor-pattern tree walker; call it with a map of node-type → handler function; the canonical way to navigate and mutate a Babel AST.
- **`@babel/generator`** — prints a (possibly modified) Babel AST back to source code; preserves comments and formatting where possible.
- **`jscodeshift`** — Facebook's codemod runner that wraps `@babel/parser` + `@babel/traverse`; run it over thousands of files with `--dry` first to preview changes without writing.
- **AST Explorer (`astexplorer.net`)** — paste any JS/TS/CSS source and see the live AST; indispensable when writing a codemod — use it to find the exact node type and field names to target.
- **ESLint rules with `--fix`** — each auto-fixable ESLint rule is a lightweight codemod; study their source to learn visitor patterns for common transforms.
