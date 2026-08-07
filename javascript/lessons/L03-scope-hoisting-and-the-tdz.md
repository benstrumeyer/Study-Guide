# Scope, Hoisting, and the Temporal Dead Zone

> **Names have addresses, and those addresses are assigned before a single line runs**: understanding the two-phase binding process turns every mysterious `undefined` or `ReferenceError` into an expected result.

**Tier:** Novice  ·  **Lesson handle:** Write a quiz of snippets that each log a value, predict the output (value, `undefined`, or `ReferenceError`) for every one before running, then explain each result in terms of hoisting phase and TDZ — and convert a `var`-riddled loop bug into a `let`-correct version.

---

## Intuition

Imagine moving into a new apartment. Before any furniture arrives, the building manager tapes a label to the wall wherever each piece will go: "COUCH — not here yet," "BED — not here yet." On moving day, the movers place each piece where its label says.

JavaScript does exactly this with names. Before executing the first statement of a function (or a file), the engine scans the code and registers every name it will need — every `var`, `let`, `const`, and function declaration. This is the **binding phase**, and it happens before runtime. Then execution starts, and values get filled in as statements are reached.

The critical insight: **the label goes up before the furniture arrives**. What you see if you look early depends on the kind of label:

- A `var` label says "not here yet, but feel free to look; you'll see `undefined`."
- A `let` or `const` label says "not here yet, and you are **forbidden** to look until the movers set it down." Trying anyway throws a `ReferenceError`.
- A function declaration label says "already fully assembled and waiting for you."

That forbidden zone between "label goes up" and "furniture arrives" is the **Temporal Dead Zone**.

---

## What's Actually Happening

### The Two Phases

When the engine enters a new execution context — a function call, a module, or the global scope — it makes two distinct passes:

**Phase 1 — Creation (the binding phase).** The engine allocates memory for every binding it finds:

- Function declarations are hoisted **completely**: name registered, function object attached. You can call one before its source text appears.
- `var` declarations are hoisted with an initial value of `undefined`. The name exists from the top of its enclosing function (or global scope); the assigned value is filled in only when the assignment statement runs.
- `let` and `const` declarations are hoisted too — the name is registered — but placed in the **Temporal Dead Zone**. The binding exists in memory, but any access before the declaration line throws a `ReferenceError`.

**Phase 2 — Execution.** Statements run top-to-bottom. At `var x = 5`, the `5` is assigned. At `let y = 10` or `const z = []`, the TDZ is lifted and the value is stored — and a `const` binding cannot be reassigned from that point (though the array itself can still be mutated).

```mermaid
flowchart TD
    A["Access a name before its declaration line"] --> B{How was it declared?}
    B -->|"function declaration"| C["Works — fully hoisted, callable"]
    B -->|"var"| D["undefined — name exists,<br/>value not assigned yet"]
    B -->|"let / const / class"| E["ReferenceError — binding is in the TDZ"]
    B -->|"never declared"| F["ReferenceError — not found<br/>anywhere on the scope chain"]
```

**The declaration keyword alone determines what an early access produces.**

> **Common misconception:** "`let` and `const` are not hoisted." They *are* hoisted — the names are registered in the creation phase — but they start in the TDZ instead of `undefined`. The distinction matters (see Snippet 7).

```mermaid
stateDiagram-v2
    [*] --> TDZ: creation phase registers the name
    TDZ --> TDZ: any read/write → ReferenceError
    TDZ --> Initialized: declaration line executes
    Initialized --> [*]: scope ends
```

**A `let`/`const`/class binding exists from the top of its scope but is untouchable until its declaration line runs.**

### Lexical Scope and the Scope Chain

JavaScript uses **lexical scope**: where a name is visible is determined by where it appears in the source text, not by how the code is called at runtime. Names declared inside a scope-creating `{}` (a function body, an `if` block, a `for` loop) are invisible outside it.

To look up a name, the engine walks the **scope chain**: current scope first, then each enclosing scope, up to the global scope. Reading a name found nowhere throws a `ReferenceError`; *assigning* to an undeclared name in sloppy mode silently creates a global (a footgun — see Pitfall 6).

```
global scope
  └── outer function scope
        └── inner function scope   ← lookup starts here
```

### `var` Lives in the Function, `let`/`const` Live in the Block

`var` ignores block boundaries. It is scoped to the nearest enclosing **function** (or the global scope), so a `var` declared inside an `if` or `for` block leaks out:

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

A **function declaration** starts with the `function` keyword at statement level:

```js
function greet() { return "hello"; }
```

It is fully hoisted: you can call `greet()` anywhere in the same scope, even above where it appears.

A **function expression** assigns a function to a variable:

```js
const greet = function() { return "hello"; };
// or
const greet = () => "hello";
```

The variable follows `var`/`let`/`const` hoisting rules — calling it before the assignment gives `undefined` (for `var`, hence a `TypeError` on the call) or a `ReferenceError` (for `let`/`const`).

### The Classic `var`-in-a-Loop Bug

The most common real-world consequence of `var`'s function scope:

```js
for (var i = 0; i < 3; i++) {
  setTimeout(() => console.log(i), 0);
}
// logs: 3, 3, 3
```

There is only **one** `i` binding, in the enclosing function scope. All three callbacks close over the same variable; by the time the event loop runs them, the loop has finished and `i` is `3`.

```js
for (let i = 0; i < 3; i++) {
  setTimeout(() => console.log(i), 0);
}
// logs: 0, 1, 2
```

`let` creates a **new binding per iteration**. Each callback closes over a distinct copy of `i`.

### The Global Object and Accidental Globals

In a browser, the global object is `window`; in Node.js, `global`. Top-level `var` declarations become properties of it; top-level `let`/`const` do not.

Assigning to an undeclared name in sloppy (non-strict) mode creates a property on the global object — an **accidental global**, a source of hard-to-find bugs. Use `"use strict"` or write ES modules (strict by default) to turn this into an error.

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

The outer binding is not modified — it is simply unreachable from inside `paint`, because the inner declaration wins in scope-chain lookup.

---

## The Workflow (copy this)

Follow these steps to predict the output of any snippet involving hoisting, TDZ, or scope:

1. **Identify every scope boundary.** Mark each function body and each `{}` block. Draw a tree if it helps.
2. **Run the creation phase mentally.** For each scope in that tree:
   - Hoist function declarations fully (name + value).
   - Hoist `var` names with value `undefined`.
   - Register `let`/`const` names as TDZ (no value, access forbidden).
3. **Walk execution top-to-bottom.** At each statement:
   - At a `var x = value` line: assign `value` to `x`.
   - At a `let x = value` or `const x = value` line: lift TDZ, assign `value`.
   - At a name access: walk the scope chain. Is the name found? Is it still in TDZ? Has `var` been assigned yet?
4. **State the expected output.** Each `console.log` yields one of: a concrete value, `undefined` (var before assignment, or missing function parameter), or `ReferenceError` (TDZ access, or name not on the scope chain at all).
5. **Run the code.** Compare to your prediction. Investigate every mismatch.
6. **For loop bugs specifically:** ask whether each callback closes over a shared `var` binding or a per-iteration `let` binding.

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

`var a` is hoisted in the creation phase and initialized to `undefined`. The first `console.log` runs before the assignment, so it sees `undefined`; after `a = 10` runs, the second log sees `10`.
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

`let b` is registered in the creation phase but placed in the TDZ. Any read or write before the `let b = 20` line throws; the TDZ lifts only when execution reaches that line.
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

Function declarations are fully hoisted — name and body — during the creation phase, so `greet` already holds the complete function object before any code executes.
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

`var greet` is hoisted with the value `undefined`. At the call site, `greet` is `undefined`, and calling `undefined()` throws a `TypeError` — not a `ReferenceError`, because the name exists; it just does not hold a callable value.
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

`var` is function-scoped. The `if` block creates no new scope for `var`, so `x` lives in `run`'s scope and is accessible anywhere within it.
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

`let` is block-scoped. `y` exists only inside the `if` block's `{}`; outside it, the name is on no scope in the chain, so lookup throws.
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

This is a trap. You might expect the first `console.log(val)` to reach the outer `const val = "outer"`, but the inner `const val` is registered in the creation phase for `check`'s entire scope, placing it in the TDZ for the whole function body. The first log accesses `val` while it is still in the TDZ — even though an outer `val` exists — because the inner declaration shadows the outer one throughout the inner scope, *including lines above the declaration*. This is one of the most surprising TDZ behaviors.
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

`var i` is a single binding shared by all three arrow functions. By the time `forEach` runs the callbacks, the loop has completed and `i` is `3`; all three closures see that final value.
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

`let` in a `for` loop creates a **fresh binding for each iteration**. Each arrow function closes over its own copy of `i`, so when the callbacks run later, each sees `0`, `1`, or `2` respectively.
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

`inner` looks up `x` starting in its own scope (not found), then `outer`'s scope (found: `"outer"`). It never reaches the global scope. Lexical scoping: the lookup follows the nesting of the source text, not the call stack.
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

Unlike function declarations, **class declarations are not fully hoisted**. They are registered like `let`/`const` and placed in the TDZ, so using the class before its declaration line throws — surprising developers who expect classes to behave like function declarations.
</details>

---

## Pitfalls

### Pitfall 1: Mistaking `undefined` for "does not exist"

`var x` hoisted to `undefined` and a name that truly does not exist are different outcomes: the former logs `undefined`, the latter throws a `ReferenceError`. Treating `undefined` as proof a variable is undeclared is false.

**Fix:** Use `typeof` to safely probe: `typeof x === "undefined"` does not throw even if `x` was never declared. Otherwise, declare variables where you use them.

### Pitfall 2: Assuming `let` and `const` are "not hoisted"

The popular shorthand is false. They *are* registered in the creation phase — they just start in the TDZ instead of `undefined`. This matters when shadowing (Snippet 7): the inner binding's TDZ covers lines *before* the inner declaration.

**Fix:** Say "let and const are hoisted into the TDZ" rather than "not hoisted."

### Pitfall 3: Relying on function declaration hoisting across large files

Full hoisting is a feature, but leaning on it across hundreds of lines forces the reader to jump around to find definitions.

**Fix:** Define functions before you use them. Reserve hoisting reliance for small, tightly scoped helpers.

### Pitfall 4: Using `var` in loops with callbacks or async code

Any deferred execution (setTimeout, Promises, event listeners) inside a `var`-loop shares one binding, and the bug only manifests at runtime after values have changed.

**Fix:** Default to `let` in all loops. `const` works as the iteration variable in `for...of` and `for...in` (though not in the standard `for (;;)` form where `i++` would reassign).

### Pitfall 5: Treating `const` as deep immutability

`const` prevents reassignment of the *binding* — you cannot point `const arr` at a different array — but `arr.push(1)` works fine.

> **Common misconception:** `const` freezes the value. It only locks the binding. For immutability of the value itself, use `Object.freeze` (shallow) or an immutability library — a runtime concern, not a scope concern.

### Pitfall 6: Accidental globals in sloppy mode

```js
function doSomething() {
  forgotten = "I am global now"; // no var/let/const
}
doSomething();
console.log(forgotten); // "I am global now"
```

In sloppy mode, assigning to an undeclared name silently creates a global property, spreading state in hard-to-track ways.

**Fix:** Always use `"use strict"` in scripts, or write ES modules (strict by default). Strict mode turns silent global creation into a `ReferenceError`.

---

## Terms Used

**Lexical scope** — A scoping model where a name's visibility is determined by its position in the source text. JavaScript uses lexical scope for variable lookups (as opposed to dynamic scope, which would use the call stack).

**Scope chain** — The linked sequence of scopes the engine walks when looking up a name: current scope first, then each enclosing scope, up to the global scope.

**Execution context** — The runtime environment created when a function is called or a module is evaluated. Contains the bindings, the outer scope reference, and the `this` binding.

**Creation phase (hoisting phase)** — The first pass the engine makes over a function or module body, registering all bindings before any statement executes.

**Hoisting** — The informal name for what happens during the creation phase: names are "lifted" to the top of their scope. More precisely, bindings are created before execution, not physically moved in the source.

**Temporal Dead Zone (TDZ)** — The period between when a `let`, `const`, or class binding is created in memory (creation phase) and when its declaration line is reached during execution. Any read or write in this period throws a `ReferenceError`.

**Block scope** — Visibility limited to the `{}` block containing the declaration. `let` and `const` are block-scoped.

**Function scope** — Visibility limited to the enclosing function. `var` is function-scoped.

**Shadowing** — Declaring a name in an inner scope that matches an outer name, making the outer binding unreachable from the inner scope — for the *entire* inner scope, including lines before the inner declaration (due to TDZ).

**Function declaration** — A statement starting with the `function` keyword at statement position. Fully hoisted: name and body available from the top of the scope.

**Function expression** — A function assigned to a variable or passed as a value. The binding follows `var`/`let`/`const` hoisting rules, not full-hoist rules.

**Accidental global** — A variable created by assigning to an undeclared name in sloppy mode, which silently becomes a property on the global object.

**`var`-in-a-loop bug** — The classic bug where closures created inside a `for` loop all share the same `var`-scoped counter, capturing the final value rather than the per-iteration value.

---

## Going Deeper

### What to study next

- **The specification's `Environment Record` concept.** The ECMAScript spec defines "variable environment" and "lexical environment" as distinct record types. Even a summary reveals why `var` and `let`/`const` differ at the language-design level, rather than by arbitrary rule.
- **Strict mode in depth.** MDN's strict mode article enumerates everything it changes (accidental globals, duplicate parameters, `with`, and more). Strict mode eliminates whole categories of the bugs this lesson covered.
- **IIFE pattern (Immediately Invoked Function Expressions).** Before block scope existed, developers wrapped code in `(function() { ... })()` to create a scope boundary and prevent `var` leakage. IIFEs show why `let`/`const` were so significant when introduced.
- **The `with` statement and `eval`.** Both can dynamically alter the scope chain at runtime, breaking the lexical scoping guarantee, and both are forbidden in strict mode. Understanding why deepens your intuition for lexical scope as a feature.

### Bridge to the next rung

Rung 4 — **Closures and Captured State** — builds directly on everything here. A closure is a function that retains a reference to the scope in which it was created, keeping those bindings alive after the outer function returns. Now that you know exactly what a binding is, when it is created, and where it lives on the scope chain, you have the foundation to understand which environment a closure captures and why it stays in memory. The `var`-loop bug you fixed here is, at its core, a closure phenomenon — the next rung makes that explicit.

---

## Check yourself

1. During the creation phase, what happens to a `var` declaration, a `let` declaration, and a function declaration, respectively?
2. Why does calling a function expression assigned with `var` before its assignment throw a `TypeError` rather than a `ReferenceError`?
3. In Snippet 7, an outer `const val` exists — so why does reading `val` at the top of the inner function throw?
4. Why does a `var` loop counter log `3, 3, 3` from deferred callbacks while `let` logs `0, 1, 2`?
5. What does `const` actually make constant, and what does it not protect?

<details>
<summary>Answers</summary>

1. `var`: name registered and initialized to `undefined`. `let`: name registered but placed in the TDZ (any access throws). Function declaration: name registered *and* the full function object attached, so it is callable immediately.
2. The name `greet` exists (hoisted `var`, value `undefined`), so lookup succeeds — but calling `undefined()` is a `TypeError`. `ReferenceError` is for names that are missing or still in the TDZ.
3. The inner `const val` is registered for `check`'s entire scope during the creation phase, shadowing the outer binding everywhere in that scope — including lines above the declaration, where it is still in the TDZ.
4. `var` creates one function-scoped binding shared by all closures, which read its final value (`3`). `let` creates a fresh binding per iteration, so each closure captures its own copy.
5. `const` prevents reassignment of the binding. It does not make the value immutable — object and array contents can still be mutated.
</details>

---

## TL;DR

- The engine runs in two phases: **creation** (register every binding) then **execution** (fill in values top-to-bottom).
- Access before the declaration line: function declaration → works; `var` → `undefined`; `let`/`const`/`class` → `ReferenceError` (TDZ); never declared → `ReferenceError`.
- `let` and `const` **are** hoisted — into the TDZ, not to `undefined`.
- `var` is function-scoped and leaks out of blocks; `let`/`const` are block-scoped.
- Function expressions follow the hoisting rules of the variable they're assigned to, not function-declaration rules.
- `var` in a loop = one shared binding (callbacks see the final value); `let` = fresh binding per iteration.
- Shadowing applies to the inner scope's *entire* body — a shadowed outer name is unreachable even above the inner declaration.
- `const` locks the binding, not the value; mutation still works.
- Sloppy-mode assignment to an undeclared name creates an accidental global — use strict mode or ES modules.
- Prediction workflow: map scopes → run creation phase mentally → walk execution → predict each log → run and compare.
