# Scope, Hoisting, and the Temporal Dead Zone

> **Names have addresses, and those addresses are assigned before a single line runs**: understanding the two-phase binding process turns every mysterious `undefined` or `ReferenceError` into an expected result.

**Tier:** Novice  ·  **Lesson handle:** Write a quiz of snippets that each log a value, predict the output (value, `undefined`, or `ReferenceError`) for every one before running, then explain each result in terms of hoisting phase and TDZ — and convert a `var`-riddled loop bug into a `let`-correct version.

---

## Intuition

Imagine you are moving into a new apartment. Before any furniture arrives, the building manager walks through every room and tapes a label to the wall wherever a piece of furniture is supposed to go. The label for the couch says "COUCH — not here yet." The label for the bed says "BED — not here yet." When moving day actually starts, the movers come and place each piece where the label says.

JavaScript does exactly this with names. Before it executes the first statement of a function (or a file), the engine scans the entire block of code and registers every name it will need — every `var`, `let`, `const`, and function declaration. This is the **binding phase**, and it happens before runtime. Then execution starts, and values get filled in as statements are reached.

The critical insight is: **the label goes up before the furniture arrives**. If you try to use the couch before moving day, what you see depends on which kind of label was taped to the wall:

- A `var` label says "COUCH — not here yet, but feel free to look; you'll see `undefined`."
- A `let` or `const` label says "BED — not here yet, and you are **forbidden** to look until the movers set it down." Trying anyway throws a `ReferenceError`.
- A function declaration label says "DINING TABLE — already fully assembled and waiting for you."

That forbidden zone between "label goes up" and "furniture arrives" is the **Temporal Dead Zone**.

---

## What's Actually Happening

### The Two Phases

When the JavaScript engine enters a new execution context — a function call, a module, or the global scope — it does two distinct passes:

**Phase 1 — Creation (the binding phase).** The engine allocates memory for every binding it finds:

- Function declarations are hoisted **completely**: the name is registered and the function object is attached immediately. You can call a function declaration before its source text appears.
- `var` declarations are hoisted with an initial value of `undefined`. The name exists from the top of its enclosing function (or global scope), but its assigned value is not filled in until the assignment statement runs.
- `let` and `const` declarations are hoisted too — the name is registered — but they are placed in the **Temporal Dead Zone**. The binding exists in memory, but any access before the declaration line throws a `ReferenceError`.

**Phase 2 — Execution.** Statements run top-to-bottom. When execution reaches a `var x = 5` line, the `5` is assigned. When it reaches a `let y = 10` line, the TDZ is lifted and `10` is stored. When it reaches a `const z = []`, the TDZ is lifted and `[]` is stored — and from that point forward, the binding cannot be reassigned (though the array itself can be mutated).

### Lexical Scope and the Scope Chain

JavaScript uses **lexical scope**: where a name is visible is determined by where it appears in the source text, not by how the code is called at runtime. Every time a pair of curly braces creates a new scope (a function body, an `if` block, a `for` loop), names declared inside are invisible outside.

When the engine looks up a name, it walks the **scope chain**: it starts in the current scope, and if it does not find the name, it moves to the enclosing scope, then its enclosing scope, all the way up to the global scope. If the name is not found anywhere, the result is a `ReferenceError` (in strict mode) or an accidental global creation (in sloppy mode with `var`-like assignment without declaration — a footgun to avoid).

```
global scope
  └── outer function scope
        └── inner function scope   ← lookup starts here
```

### `var` Lives in the Function, `let`/`const` Live in the Block

`var` ignores block boundaries. It is scoped to the nearest enclosing **function** (or the global scope if there is no enclosing function). This means a `var` declared inside an `if` block or a `for` loop leaks out of that block:

```js
function example() {
  if (true) {
    var leaky = "I escape the if block";
  }
  console.log(leaky); // "I escape the if block"
}
```

`let` and `const` are **block-scoped**: they live only inside the `{}` that contains them.

```js
function example() {
  if (true) {
    let contained = "I stay here";
  }
  console.log(contained); // ReferenceError
}
```

### Function Declarations vs Function Expressions

A **function declaration** is a statement that starts with the `function` keyword at the statement level:

```js
function greet() { return "hello"; }
```

It is fully hoisted. You can call `greet()` anywhere in the same scope, even lines above where it appears in the source.

A **function expression** assigns an anonymous (or named) function to a variable:

```js
const greet = function() { return "hello"; };
// or
const greet = () => "hello";
```

The variable follows the hoisting rules of `var`/`let`/`const` — which means calling it before the assignment either gives you `undefined` (for `var`) or a `ReferenceError` (for `let`/`const`).

### The Classic `var`-in-a-Loop Bug

This is the most common real-world consequence of `var`'s function scope:

```js
for (var i = 0; i < 3; i++) {
  setTimeout(() => console.log(i), 0);
}
// logs: 3, 3, 3
```

Why? There is only **one** `i` binding, and it lives in the enclosing function scope. The three callbacks all close over the same variable. By the time the event loop runs them, the loop has finished and `i` is `3`.

Replace `var` with `let`, and the behavior changes completely:

```js
for (let i = 0; i < 3; i++) {
  setTimeout(() => console.log(i), 0);
}
// logs: 0, 1, 2
```

`let` creates a **new binding per iteration**. Each callback closes over a distinct copy of `i`.

### The Global Object and Accidental Globals

In a browser, the global scope is the `window` object. In Node.js, it is `global`. Variables declared with `var` at the top level become properties of the global object. Variables declared with `let` or `const` at the top level do not.

Assigning to an undeclared name (without `var`/`let`/`const`) in sloppy (non-strict) mode creates a property on the global object — an **accidental global**. This is a source of hard-to-find bugs. Always use `"use strict"` or write modules (which are strict by default) to turn accidental global creation into an error.

### Shadowing

A declaration in an inner scope can **shadow** a name from an outer scope:

```js
const color = "red";

function paint() {
  const color = "blue"; // shadows the outer color
  console.log(color);   // "blue"
}

paint();
console.log(color); // "red"
```

The outer binding is not modified; it is simply unreachable from inside `paint` because the inner declaration takes precedence in scope-chain lookup.

---

## The Workflow (copy this)

Follow these steps every time you want to predict the output of a snippet involving hoisting, TDZ, or scope:

1. **Identify every scope boundary.** Mark each function body and each `{}` block. Draw a tree if it helps.
2. **Run the creation phase mentally.** For each scope in that tree:
   - Hoist function declarations fully (name + value).
   - Hoist `var` names with value `undefined`.
   - Register `let`/`const` names as TDZ (no value, access forbidden).
3. **Walk execution top-to-bottom.** At each statement:
   - At a `var x = value` line: assign `value` to `x`.
   - At a `let x = value` or `const x = value` line: lift TDZ, assign `value`.
   - At a name access: walk the scope chain. Is the name found? Is it still in TDZ? Has `var` been assigned yet?
4. **State the expected output.** For each `console.log`, the result is one of: a concrete value, `undefined` (var before assignment, or function parameter not supplied), or `ReferenceError` (TDZ access, or name not in scope chain at all).
5. **Run the code.** Compare to your prediction. Investigate every mismatch.
6. **For loop bugs specifically:** ask whether each callback or deferred function closes over a shared `var` binding or a per-iteration `let` binding.

---

## Produce the Artifact

Work through each snippet below. Before running any of them, write down your prediction: the exact value logged, `undefined`, or `ReferenceError`. Then run them in the browser console or Node.js REPL. After each one, write one or two sentences explaining the result in terms of the creation phase and TDZ.

### Snippet 1 — `var` before assignment

```js
console.log(a);
var a = 10;
console.log(a);
```

**Your prediction (first log):** ___  
**Your prediction (second log):** ___  
**Explanation:** ___

<details>
<summary>Answer</summary>

First log: `undefined`. Second log: `10`.

During the creation phase, `var a` is hoisted and initialized to `undefined`. The first `console.log` runs before the assignment statement, so it sees `undefined`. The assignment `a = 10` then runs, and the second log sees `10`.
</details>

---

### Snippet 2 — `let` before declaration

```js
console.log(b);
let b = 20;
```

**Your prediction:** ___  
**Explanation:** ___

<details>
<summary>Answer</summary>

`ReferenceError: Cannot access 'b' before initialization`.

`let b` is registered in the creation phase, but the binding is placed in the Temporal Dead Zone. Any read or write before the `let b = 20` line throws a `ReferenceError`. The TDZ is lifted only when execution reaches that line.
</details>

---

### Snippet 3 — Function declaration hoisting

```js
greet();

function greet() {
  console.log("hello");
}
```

**Your prediction:** ___  
**Explanation:** ___

<details>
<summary>Answer</summary>

`"hello"`.

Function declarations are fully hoisted — name and body — during the creation phase. By the time any code executes, `greet` already holds the complete function object, so calling it above the source text works fine.
</details>

---

### Snippet 4 — Function expression is not a declaration

```js
greet();

var greet = function() {
  console.log("hello");
};
```

**Your prediction:** ___  
**Explanation:** ___

<details>
<summary>Answer</summary>

`TypeError: greet is not a function`.

`var greet` is hoisted with the value `undefined`. At the point `greet()` is called, `greet` is `undefined`, not a function. Calling `undefined()` throws a `TypeError`, not a `ReferenceError`, because the name exists — it just does not hold a callable value.
</details>

---

### Snippet 5 — `var` leaks out of a block

```js
function run() {
  if (true) {
    var x = 5;
  }
  console.log(x);
}
run();
```

**Your prediction:** ___  
**Explanation:** ___

<details>
<summary>Answer</summary>

`5`.

`var` is function-scoped. The `if` block does not create a new scope for `var`, so `x` lives in the `run` function's scope. After the block executes, `x` holds `5` and is accessible anywhere within `run`.
</details>

---

### Snippet 6 — `let` does not leak

```js
function run() {
  if (true) {
    let y = 5;
  }
  console.log(y);
}
run();
```

**Your prediction:** ___  
**Explanation:** ___

<details>
<summary>Answer</summary>

`ReferenceError: y is not defined`.

`let` is block-scoped. `y` only exists inside the `if` block's `{}`. Outside that block, the name `y` does not exist in any scope on the chain, so looking it up throws a `ReferenceError`.
</details>

---

### Snippet 7 — Shadowing

```js
const val = "outer";

function check() {
  console.log(val);
  const val = "inner";
  console.log(val);
}

check();
```

**Your prediction (first log inside `check`):** ___  
**Your prediction (second log inside `check`):** ___  
**Explanation:** ___

<details>
<summary>Answer</summary>

First log: `ReferenceError`. Second log (never reached): `"inner"`.

This is a trap. You might expect the first `console.log(val)` inside `check` to reach the outer `const val = "outer"`, but it does not. The inner `const val` is registered in the creation phase for `check`'s scope, placing it in the TDZ for the entire function body. The first `console.log` accesses `val` while it is still in the TDZ — even though the outer `val` exists — because the inner declaration **shadows** the outer one throughout the entire inner scope, including lines above the declaration. This is one of the most surprising TDZ behaviors.
</details>

---

### Snippet 8 — The classic `var` loop bug

```js
const callbacks = [];

for (var i = 0; i < 3; i++) {
  callbacks.push(() => console.log(i));
}

callbacks.forEach(fn => fn());
```

**Your prediction:** ___  
**Explanation:** ___

<details>
<summary>Answer</summary>

`3`, `3`, `3`.

`var i` is function-scoped (or global-scoped here). There is a single `i` binding shared by all three arrow functions. By the time `forEach` runs the callbacks, the loop has completed and `i` is `3`. All three closures capture the same variable and see its final value.
</details>

---

### Snippet 9 — Fix the loop with `let`

Now rewrite Snippet 8 using `let` instead of `var`. Predict the new output, run it, and confirm.

```js
const callbacks = [];

for (let i = 0; i < 3; i++) {
  callbacks.push(() => console.log(i));
}

callbacks.forEach(fn => fn());
```

**Your prediction:** ___  
**Explanation:** ___

<details>
<summary>Answer</summary>

`0`, `1`, `2`.

`let` in a `for` loop creates a **fresh binding for each iteration**. Each arrow function closes over its own distinct copy of `i`, capturing the value at the time that iteration ran. When the callbacks execute later, each sees its own `i`: `0`, `1`, and `2` respectively.
</details>

---

### Snippet 10 — Scope chain lookup

```js
const x = "global";

function outer() {
  const x = "outer";

  function inner() {
    console.log(x);
  }

  inner();
}

outer();
```

**Your prediction:** ___  
**Explanation:** ___

<details>
<summary>Answer</summary>

`"outer"`.

When `inner` looks up `x`, it starts in its own scope (not found), then moves to `outer`'s scope (found: `"outer"`). It never reaches the global scope. This is lexical scoping in action: the lookup follows the nesting of the source text, not the call stack.
</details>

---

### Bonus — `const` TDZ with a class

```js
const instance = new MyClass();

class MyClass {
  constructor() {
    this.name = "test";
  }
}
```

**Your prediction:** ___  
**Explanation:** ___

<details>
<summary>Answer</summary>

`ReferenceError: Cannot access 'MyClass' before initialization`.

Unlike function declarations, **class declarations are not fully hoisted**. They are registered in the creation phase like `let` and `const`, and placed in the TDZ. Trying to use the class before its declaration line throws a `ReferenceError`. This surprises developers who expect classes to behave like function declarations.
</details>

---

## Pitfalls

### Pitfall 1: Mistaking `undefined` for "does not exist"

`var x` hoisted to `undefined` and a name that truly does not exist both seem like "nothing," but they are different outcomes. `var x` before assignment: `undefined`. A name never declared: `ReferenceError`. Confusing these leads to treating `undefined` as confirmation that a variable is not declared, which is false.

**Fix:** Use `typeof` to safely probe: `typeof x === "undefined"` does not throw even if `x` was never declared. For everything else, rely on proper scoping — declare variables where you use them.

### Pitfall 2: Assuming `let` and `const` are "not hoisted"

The popular shorthand "let and const are not hoisted" is false and leads to wrong mental models. They *are* registered in the creation phase. The difference is that they start in the TDZ instead of `undefined`. This distinction matters when you shadow an outer variable (see Snippet 7 above): the inner binding's TDZ covers lines that appear before the inner declaration, not just after.

**Fix:** Say "let and const are hoisted into the TDZ" rather than "not hoisted."

### Pitfall 3: Relying on function declaration hoisting across large files

Fully hoisting function declarations is a feature, but leaning on it across hundreds of lines makes code harder to read. The reader must mentally jump to find the definition.

**Fix:** Define functions before you use them, even though you are not required to. Reserve hoisting reliance for small, tightly scoped helpers.

### Pitfall 4: Using `var` in loops with callbacks or async code

Any deferred execution (setTimeout, Promises, event listeners, array methods that run later) inside a `var`-loop shares the same binding. The bug only manifests at runtime when values have already changed.

**Fix:** Default to `let` in all loops. If you need an immutable iteration variable, `const` works in `for...of` and `for...in` loops (though not in the standard `for (;;)` form where `i++` would reassign).

### Pitfall 5: Treating `const` as deep immutability

`const` prevents reassignment of the binding — you cannot point `const arr` at a different array. But you can absolutely mutate the array itself: `arr.push(1)` works fine.

**Fix:** Understand that `const` is about the binding, not the value. For deep immutability of objects, use `Object.freeze` (shallow only) or a dedicated immutability library — and know that this is a runtime concern, not a scope concern.

### Pitfall 6: Accidental globals in sloppy mode

```js
function doSomething() {
  forgotten = "I am global now"; // no var/let/const
}
doSomething();
console.log(forgotten); // "I am global now"
```

In sloppy mode, assigning to an undeclared name creates a global property. This is silent and spreads state in hard-to-track ways.

**Fix:** Always use `"use strict"` in scripts, or write ES modules (which are strict by default). Strict mode turns the silent global creation into a `ReferenceError`.

---

## Terms Used

**Lexical scope** — A scoping model where a name's visibility is determined by its position in the source text. JavaScript uses lexical scope exclusively for variable lookups (as opposed to dynamic scope, which would use the call stack).

**Scope chain** — The linked sequence of scopes the engine walks when looking up a name: current scope first, then enclosing, then its enclosing, up to the global scope.

**Execution context** — The runtime environment created when a function is called or a module is evaluated. Contains the variable environment (all bindings), the outer scope reference (for scope-chain traversal), and the `this` binding.

**Creation phase (hoisting phase)** — The first pass the engine makes over a function or module body, registering all bindings before any statement executes.

**Hoisting** — The informal name for what happens during the creation phase: names are "lifted" to the top of their scope. More precisely, bindings are created before execution, not physically moved in the source.

**Temporal Dead Zone (TDZ)** — The period between when a `let`, `const`, or class binding is created in memory (creation phase) and when the declaration line is reached during execution. Any read or write in this period throws a `ReferenceError`.

**Block scope** — Visibility limited to the `{}` block that contains the declaration. `let` and `const` are block-scoped.

**Function scope** — Visibility limited to the enclosing function. `var` is function-scoped.

**Shadowing** — Declaring a name in an inner scope that matches a name in an outer scope, making the outer binding unreachable from the inner scope. The inner declaration shadows the outer one for its entire scope, including lines before the inner declaration (due to TDZ).

**Function declaration** — A statement starting with the `function` keyword at statement position. Fully hoisted: name and body are available from the top of the scope.

**Function expression** — A function assigned to a variable or passed as a value. The binding follows the hoisting rules of `var`/`let`/`const`, not the full-hoist rules of function declarations.

**Accidental global** — A variable created by assigning to an undeclared name in sloppy mode, which silently becomes a property on the global object.

**`var`-in-a-loop bug** — The classic bug where closures created inside a `for` loop all share the same `var`-scoped counter, capturing the final value rather than the per-iteration value.

---

## Going Deeper

### What to study next

- **The specification's `Environment Record` concept.** The ECMAScript spec defines "variable environment" and "lexical environment" as distinct record types. Reading even a summary of this reveals why `var` and `let`/`const` behave differently at the language design level, rather than treating them as arbitrary rules.
- **Strict mode in depth.** MDN's strict mode article enumerates everything it changes (accidental globals, duplicate parameters, `with` statement, and more). Strict mode eliminates whole categories of the bugs this lesson covered.
- **IIFE pattern (Immediately Invoked Function Expressions).** Before block scope existed, developers wrapped code in `(function() { ... })()` to create a scope boundary and prevent `var` leakage. Understanding IIFEs shows you why `let`/`const` were so significant when introduced.
- **The `with` statement and `eval`.** Both can dynamically alter the scope chain at runtime, breaking the lexical scoping guarantee. Both are forbidden in strict mode. Understanding why they are banned deepens your intuition for why lexical scope is a feature, not a limitation.

### Bridge to the next rung

Rung 4 — **Closures and Captured State** — builds directly on everything here. A closure is what happens when a function retains a reference to the scope in which it was created, keeping those bindings alive even after the outer function has returned. Now that you know exactly what a binding is, when it is created, and where it lives in the scope chain, you have the precise foundation needed to understand which environment a closure captures and why that environment stays in memory. The `var`-loop bug you fixed in this lesson is, at its core, a closure phenomenon — and the next rung will make that completely explicit.
