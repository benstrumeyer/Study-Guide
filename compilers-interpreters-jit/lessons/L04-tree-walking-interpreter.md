# The Tree-Walking Interpreter
> Evaluate the AST directly with a recursive eval, environments for scope, and closures that capture their birth environment — then see precisely why this elegant design is slow.

**Tier:** 4/10 - Interpreter Author | **Lesson handle:** `tree-walking-interpreter`

In lesson 3 you built a parser that turns tokens into an AST. That tree is not a description of a program — it *is* the program, in structural form. This lesson makes it run. No bytecode, no VM, no machine code: we walk the tree and compute as we go. This is the simplest complete strategy for executing a language, it's the one Nystrom's *Crafting Interpreters* spends its entire first half on (jlox), and it's the conceptual ancestor of every fancier technique in rungs 5-10. You cannot understand what bytecode buys you (lesson 5) until you've felt what tree-walking costs.

## Intuition

Imagine you're a bureaucrat executing a company policy document. The policy is a nested outline: section 3 says "compute the bonus as defined in subsection 3.2, then apply the cap from subsection 3.4." You don't read the document left to right like prose — you *traverse* it. To resolve section 3 you must first recurse into 3.2, get an answer, carry it back up, recurse into 3.4, and combine. Every nested clause is a sub-errand; you finish the outer errand only after all the inner ones report back.

That's a tree-walking interpreter: **the AST is the outline, and `eval` is the bureaucrat**. Evaluating `(1 + 2) * 3` means visiting the `*` node, which cannot answer until it visits the `+` node, which cannot answer until it visits `1` and `2`. Answers flow *up* the tree; the recursion order *is* the evaluation order.

Now add the second character: the bureaucrat carries a **rolodex of name-to-value bindings** — the environment. When the policy says "the bonus," the bureaucrat looks up "bonus" in the rolodex. When execution enters a new block or function, the bureaucrat starts a fresh page in the rolodex that is stapled on top of the old one: new names go on the new page, but lookups fall through to the pages underneath. That stapling — a chain of environments, each pointing to its parent — is the entire mechanism behind scope, shadowing, and closures.

And the punchline for closures: when a function is created, the bureaucrat photographs *which rolodex was open at that moment* and staples the photo to the function. When the function is later called — maybe from a completely different office — it reopens *that* rolodex, not the caller's. A closure is just a function value that remembers its birth environment.

## What's actually happening

### eval: one big recursive dispatch

The core of a tree-walker is a single recursive function — call it `evaluate(node, env)` — that switches on the node's type and returns a value. Every case is a small, honest rule:

```js
// Values in our tiny language: numbers, booleans, strings, null, functions.
function evaluate(node, env) {
  switch (node.type) {
    case "NumberLiteral": return node.value;
    case "StringLiteral": return node.value;
    case "BooleanLiteral": return node.value;

    case "Identifier":     return env.get(node.name);

    case "Binary": {
      const left  = evaluate(node.left,  env);   // recurse
      const right = evaluate(node.right, env);   // recurse
      switch (node.op) {
        case "+": return left + right;
        case "-": return left - right;
        case "*": return left * right;
        case "/": return left / right;
        case "<": return left < right;
        case "==": return left === right;
      }
    }

    case "If": {
      if (isTruthy(evaluate(node.condition, env))) {
        return evaluate(node.thenBranch, env);
      } else if (node.elseBranch) {
        return evaluate(node.elseBranch, env);
      }
      return null;
    }
    // ... more cases below
  }
}
```

Notice what's *not* here: no instruction pointer, no explicit stack, no "next statement" bookkeeping. The **host language's call stack is the interpreter's control state**. When `evaluate` recurses into `node.left`, the pending `Binary` case sits in a JavaScript stack frame waiting. Your language's evaluation order is inherited directly from the host's recursion order. This is why a tree-walker is so short to write — you're borrowing the host's control machinery for free — and it's also why deep recursion in the *interpreted* program can blow the *host's* stack. (Nystrom's jlox has exactly this property.)

Two kinds of tree nodes get treated differently, and it's worth being crisp about it:

- **Expressions** produce a value: `1 + 2`, `f(x)`, `a < b`.
- **Statements** produce an effect: `let x = 5;`, `print x;`, `while (...) {...}`. They evaluate to nothing (or a unit/null value) but mutate the environment or the world.

In Crafting Interpreters this split shows up as two visitor interfaces (`Expr` vs `Stmt`); in a dynamically typed host you can fold both into one `evaluate`, but keep the conceptual line sharp — it matters again in lesson 5 when statements compile to instructions that leave nothing on the VM stack.

### Environments: scope as a linked chain of maps

An environment is a map from names to values plus a pointer to an enclosing environment:

```js
class Environment {
  constructor(parent = null) {
    this.vars = new Map();
    this.parent = parent;
  }
  define(name, value) {           // `let x = ...` — always in THIS scope
    this.vars.set(name, value);
  }
  get(name) {                     // walk outward until found
    if (this.vars.has(name)) return this.vars.get(name);
    if (this.parent) return this.parent.get(name);
    throw new RuntimeError(`Undefined variable '${name}'.`);
  }
  assign(name, value) {           // `x = ...` — must already exist somewhere
    if (this.vars.has(name)) { this.vars.set(name, value); return; }
    if (this.parent) { this.parent.assign(name, value); return; }
    throw new RuntimeError(`Undefined variable '${name}'.`);
  }
}
```

Three deliberate design choices are hiding in those 20 lines:

1. **`define` vs `assign` are different operations.** `let x = 1;` creates a binding in the *current* scope even if an outer `x` exists — that's shadowing. `x = 1;` walks outward to find an *existing* binding and mutates it. Languages that conflate these (pre-`"use strict"` JavaScript silently creating globals on assignment) are widely regretted.
2. **Lookup is a chain walk.** `get` is O(depth of scope nesting), and each hop is a hash-map probe. Remember this; it's one of the named costs in the "why slow" section.
3. **A block creates a child environment.** Evaluating `{ ... }` builds `new Environment(current)`, runs the statements inside it, and discards it after. Inner `let`s vanish when the block ends; outer names remain visible the whole time.

```js
case "Block": {
  const inner = new Environment(env);
  for (const stmt of node.statements) evaluate(stmt, inner);
  return null;
}
case "Let": {
  env.define(node.name, evaluate(node.initializer, env));
  return null;
}
case "Assign": {
  const value = evaluate(node.value, env);
  env.assign(node.name, value);
  return value;
}
case "While": {
  while (isTruthy(evaluate(node.condition, env))) {
    evaluate(node.body, env);
  }
  return null;
}
```

Note the `While` case: the interpreted loop is implemented *by a host-language loop*. Again — borrowed machinery.

The chain structure is the whole story of lexical scope, so look at it once as a picture:

```mermaid
graph TD
  G["Global env<br/>makeCounter → &lt;fn&gt;<br/>c → &lt;fn tick&gt;"]
  M["makeCounter call env<br/>count → 2"]
  T["tick call env<br/>(empty)"]
  T -- parent --> M
  M -- parent --> G
  CL["closure value 'tick'<br/>code: count = count + 1"]
  CL -. captured env .-> M
```

**Every name lookup walks parent pointers outward, and a closure is a function value holding a private pointer into this chain.**

### Closures: functions that carry their birth environment

Here is the single most important mechanism in this lesson. A function *declaration* evaluates to a function *value*, and that value stores two things: the code (the AST of parameters and body) and **the environment that was current at declaration time**:

```js
case "Function": {                       // fn name(params) { body }
  const fnValue = {
    kind: "function",
    params: node.params,
    body: node.body,
    closure: env,                        // <-- capture happens HERE
  };
  if (node.name) env.define(node.name, fnValue);
  return fnValue;
}

case "Call": {
  const callee = evaluate(node.callee, env);
  const args = node.args.map(a => evaluate(a, env));
  if (callee.kind !== "function") throw new RuntimeError("Not callable.");
  if (args.length !== callee.params.length)
    throw new RuntimeError(`Expected ${callee.params.length} args, got ${args.length}.`);

  const callEnv = new Environment(callee.closure);   // <-- NOT `env`!
  callee.params.forEach((p, i) => callEnv.define(p, args[i]));
  try {
    evaluate(callee.body, callEnv);
    return null;
  } catch (e) {
    if (e instanceof ReturnSignal) return e.value;   // unwind to here
    throw e;
  }
}
```

The load-bearing line is `new Environment(callee.closure)`. The call's environment is a child of the environment **where the function was defined**, not where it was called. That one choice gives you lexical (static) scope. Chain to `env` instead — the caller's environment — and you get *dynamic scope*, where a function sees whatever variables its caller happens to have. Early Lisps did this by accident of implementation; Scheme's insistence on lexical scope (which SICP inherits and champions) is one of the field's decisive corrections.

Watch it work:

```
fn makeCounter() {
  let count = 0;
  fn tick() { count = count + 1; return count; }
  return tick;
}
let c = makeCounter();
c();  // 1
c();  // 2
```

When `makeCounter` runs, a call environment is created holding `count → 0`. `tick` is declared inside it, so `tick.closure` points at that environment. `makeCounter` returns and its stack frame is gone — but the *environment object* survives, because `tick` holds a reference to it. Each `c()` creates a fresh call env whose parent is that captured env, finds `count` one hop up, and mutates it. The counter's state lives in a heap-allocated environment that outlived the call that created it. **In a tree-walker, closures fall out of two decisions: environments are heap objects, and functions capture a pointer to one.** No extra mechanism needed.

Also note the `ReturnSignal` trick: `return` deep inside nested blocks needs to unwind to the nearest call boundary, and the cheapest honest way in a tree-walker is to throw a sentinel exception and catch it in `Call`. Crafting Interpreters does exactly this in jlox. It's not a hack; it's using the host's stack-unwinding for your language's control flow — the same borrowing pattern as before.

### The metacircular view: eval and apply

Step back and squint at what you built, because SICP (chapter 4) gives it a beautiful shape. There are really only two functions:

- **eval(expression, environment)** — dispatch on the expression's form. Literals are themselves; variables are looked up; special forms (`if`, `let`, `fn`) follow their own rules; and a call form evaluates the operator and operands, then hands off to—
- **apply(function, arguments)** — extend the function's captured environment with parameter bindings, then **eval the body in that new environment**.

Eval calls apply for every function call; apply calls eval to run the body. The pair recurses in mutual embrace, and *that loop is the interpreter*. Everything else — the environment class, the value representations, the error handling — is supporting cast.

```mermaid
sequenceDiagram
    participant E as eval
    participant A as apply
    participant Env as Environment chain
    E->>Env: look up operator (e.g. "tick")
    Env-->>E: function value {body, closure}
    E->>E: eval each argument
    E->>A: apply(fnValue, argValues)
    A->>Env: new Environment(parent = fnValue.closure)
    A->>Env: bind params to args
    A->>E: eval(body, callEnv)
    Note over E,A: recursion — the body's calls<br/>re-enter this same loop
    E-->>A: ReturnSignal(value)
    A-->>E: return value to the call site
```

**The eval/apply handshake — eval dispatches on syntax, apply extends the closure's environment and re-enters eval — is the entire engine.**

SICP's version is *metacircular*: a Scheme interpreter written in Scheme, where the tower gets philosophically interesting (the host's `eval` is itself the same shape as the one you're writing). You don't need the full metacircular construction for this rung — but you should recognize that your `evaluate` + your `Call` case *are* eval and apply, and that this two-function skeleton is the common ancestor of every interpreter you'll ever read.

> **Common misconception:** "A closure copies the values of the variables it uses." No — it captures a **reference to the environment**, not a snapshot of values. That's why two closures created in the same scope share mutations (`makeCounter` returning both `tick` and `peek` would show them agreeing), and why the classic loop bug exists: create three closures inside a loop that shares one environment for the loop variable, and all three see the *final* value. JavaScript's `var`-in-a-loop bug and the reason `let` per-iteration bindings fixed it is exactly this distinction, playing out in a real engine.

### Why tree-walking is slow — the honest itemized bill

A tree-walker is typically slower than a bytecode VM for the same language, often by a large integer factor, and slower than optimized native code by orders of magnitude. (Nystrom reports his C bytecode VM, clox, dramatically outperforming the Java tree-walker jlox; exact ratios depend on workload and hosts, so treat any single number you see with lesson-10 suspicion.) The costs are specific and worth naming individually, because lessons 5-8 are, one by one, the antidotes:

1. **Pointer-chasing kills locality.** AST nodes are individually heap-allocated objects scattered across memory. Walking the tree means following child pointers to unpredictable addresses — cache miss after cache miss. A bytecode VM replaces the tree with a *flat, dense array of instructions* read sequentially, which is what caches and prefetchers are built for. (Lesson 5's headline.)
2. **Dispatch overhead per node.** Every single node visit pays for a switch on node type (or a virtual method call in the visitor pattern). Evaluating `1 + 2` costs three dispatches plus recursion bookkeeping for what native code does in one add instruction. The *work per unit of overhead* is tiny.
3. **Host-stack recursion instead of a flat loop.** Each node visit is a real host function call: frame setup, argument passing, return handling. A VM's dispatch loop is one function running a tight loop — no per-node call overhead, and your language's recursion depth stops being hostage to the host's stack limit.
4. **Environment lookups are hash probes on a chain.** Every variable read walks parent pointers doing map lookups keyed by *string name*, every time, even though the variable's location never changes after parsing. A VM resolves locals to *array slot indices* at compile time — a lookup becomes `stack[base + 2]`. (And lesson 8's inline caches are the same idea applied to object properties.)
5. **Everything re-derived, nothing remembered.** The tree-walker re-inspects the same nodes and re-decides the same types on every loop iteration. It learns nothing from execution. Tiered JITs (lessons 6-7) exist precisely because *remembering what you observed* — types, hot paths, shapes — is where the big wins live.

```mermaid
flowchart TD
    A["evaluate(node)"] --> B{switch node.type}
    B -->|Binary| C["evaluate(left)<br/>host call + pointer chase"]
    C --> D["evaluate(right)<br/>host call + pointer chase"]
    D --> E["dispatch on op"]
    B -->|Identifier| F["env.get(name)<br/>hash probe × chain depth"]
    B -->|Call| G["alloc new Environment<br/>bind params<br/>evaluate(body)"]
    C -.->|cache miss| X[(scattered heap)]
    D -.->|cache miss| X
    F -.->|string hashing| X
```

**Every box is per-node overhead paid on every execution — the flat-bytecode loop of lesson 5 deletes the pointer chases and host calls; slot-indexed locals delete the hash probes.**

So why does anyone ship a tree-walker? Because it's *correct, small, and fast to build* — the perfect reference implementation, DSL engine, or config-language evaluator. Early Ruby (pre-1.9, "MRI") was a tree-walking interpreter powering enormous production systems; Ruby 1.9 moved to a bytecode VM (YARV) for the reasons itemized above. Speed is a feature you buy when the language earns it.

## The workflow (copy this)

The order matters: each step is testable before the next exists.

1. **Define your value domain.** Decide what runtime values exist (numbers, booleans, strings, null, functions) and how truthiness works (e.g., Lox's rule: `false` and `nil` are falsey, everything else truthy). Write `isTruthy` and an `equals`. → *verify:* unit-test these two functions alone.
2. **Evaluate expressions, no variables.** Literals, grouping, unary, binary. Wire a REPL: read a line, lex, parse, evaluate, print. → *verify:* `(1 + 2) * 3` prints `9`; `1 + 2 * 3` prints `7` (precedence from lesson 3 survives evaluation).
3. **Add runtime errors.** A `RuntimeError` type carrying the offending token/position; catch it at the REPL top level. Adding a number to a boolean should report a clean error with a location, not crash the host. → *verify:* `1 + true` produces one friendly line.
4. **Add the Environment class and statements.** `let`, `assign`, `print`, expression statements. Global scope only. → *verify:* `let a = 1; a = a + 1; print a;` prints `2`; assigning to an undeclared name errors.
5. **Add blocks and nesting.** `Block` creates a child environment. → *verify:* the shadowing gauntlet — an inner `let a` that shadows, prints, and disappears when the block ends.
6. **Add control flow.** `if`/`else`, `while`, logical `and`/`or` with short-circuit (evaluate the right side only when needed — this is a semantic requirement, not an optimization). → *verify:* a `while` loop counts to 10; `false and explode()` does not call `explode`.
7. **Add functions and returns.** Function values capturing `env`, the `Call` case chaining to `callee.closure`, arity checking, `ReturnSignal`. → *verify:* recursive `fib(10)` returns `55` — recursion exercises call envs, returns, and arithmetic at once.
8. **Prove closures.** Run `makeCounter`. If `c()` prints `1` then `2`, your environments are heap-lived and capture works. If it prints `1` then `1`, you're creating the call env from the wrong parent or copying instead of referencing. → *verify:* the counter counts.
9. **Only then, measure.** Time `fib(25)` or a million-iteration loop in your interpreter vs. the host language directly. Don't record the ratio as a truth about interpreters (lesson 10 will explain why); record it as a *felt cost* you'll compare against your own lesson-5 VM on the same programs.

## Produce the artifact

**Build the tree-walking evaluator for the tiny language you've been growing since lesson 2, and prove the rung with a closure demo and a written slowness audit.**

Requirements:

1. `evaluate(node, env)` covering: literals, unary/binary operators, grouping, variable declaration/read/assignment, blocks, `if`/`else`, `while`, logical operators with short-circuit, function declarations, calls with arity checking, `return`, and a `print` statement.
2. An `Environment` class with `define` / `get` / `assign` and parent chaining, plus runtime errors that carry source positions from your lesson-2 tokens.
3. A REPL and a file-runner mode.
4. **The acceptance suite** — commit these as test programs with expected output:
   - `fib.tiny` — recursive Fibonacci, `fib(10)` → `55`.
   - `counter.tiny` — `makeCounter`; two calls print `1`, `2`.
   - `shadow.tiny` — three nesting levels of `let a`, printing at each level on the way in and out, demonstrating shadowing and restoration.
   - `scope-capture.tiny` — the discriminator: declare `let a = "outer";`, define `fn show() { print a; }` , call `show()`, then *inside a new block* declare `let a = "inner";` and call `show()` again. A lexically scoped interpreter prints `outer` twice. If yours prints `inner` the second time, you've built dynamic scope by accident — the `Call` case is chaining to the caller's `env` instead of `callee.closure`. This one test catches the single most common tree-walker bug.
5. **A slowness audit** (half a page, in the repo's README): run one loop-heavy program under your interpreter, then walk your own code and mark the five cost centers from this lesson — where the pointer chases happen, where the dispatches are, where hash lookups occur per iteration. This audit becomes your before-picture for lesson 5.

Done means: all four test programs produce their expected output, `scope-capture.tiny` prints `outer` twice, and the audit names concrete lines in your own source.

## Pitfalls

- **Chaining the call environment to the caller instead of the closure.** The dynamic-scope bug. It passes every test that doesn't specifically discriminate — recursion works, counters *often* work — and then breaks bizarrely when a function is called from a scope with clashing names. `scope-capture.tiny` exists to catch it.
- **One environment per function instead of per call.** If you create the parameter environment once when the function is *defined*, recursive calls stomp each other's arguments and `fib` returns garbage. Every call gets a fresh `new Environment(callee.closure)`.
- **Forgetting that blocks need their own environment.** Skipping the child env for `Block` makes inner `let`s leak outward; shadowing then *overwrites* instead of shadowing, and the outer variable is corrupted after the block exits.
- **Evaluating both sides of `and`/`or` before deciding.** Treating logical operators like arithmetic ones evaluates the right operand unconditionally, breaking short-circuit semantics — `x != null and x.field` now crashes on null. Special-case them in `evaluate`; they cannot be ordinary binary ops.
- **Letting host exceptions leak as your error story.** A bad program should yield *your* runtime error with *your* source position, not a host stack trace. Distinguish your `RuntimeError` (catch at the REPL) from genuine interpreter bugs (let those crash loudly — they're yours to fix).
- **Using the return-exception for more than returns.** The `ReturnSignal` throw must be caught *only* by the `Call` case. If a generic `catch` in your `Block` or loop handling swallows it, `return` inside a loop silently stops working.
- **Premature optimization of the tree-walker.** Caching environment lookups, interning names, flattening hot nodes — you're now hand-building a worse version of lesson 5. Keep the tree-walker simple and correct; it's about to become your *reference implementation* for validating the bytecode VM's behavior.

## Terms used

- **Tree-walking interpreter** — an interpreter that executes a program by recursively traversing its AST, computing each node's result directly.
- **Environment** — a runtime map from variable names to values, with a pointer to an enclosing (parent) environment.
- **Environment chain / scope chain** — the linked sequence of environments walked outward during name lookup.
- **Shadowing** — an inner-scope binding with the same name as an outer one, hiding it for the inner scope's duration.
- **Lexical (static) scope** — name resolution determined by where code is *written*; a function sees the environment of its definition site.
- **Dynamic scope** — name resolution determined by who *calls*; a function sees its caller's variables. Almost always a bug in modern language design.
- **Closure** — a function value paired with a reference to the environment where it was created.
- **eval/apply** — SICP's two mutually recursive halves of an interpreter: eval dispatches on expression form; apply binds arguments in an extended environment and evals the body.
- **Metacircular evaluator** — an interpreter for a language written in that same language (SICP ch. 4's Scheme-in-Scheme).
- **Special form** — a syntactic construct (like `if` or `and`) whose subexpressions are *not* all evaluated eagerly; it has its own evaluation rule.
- **Truthiness** — the language's rule for which values count as true in a condition.
- **Arity** — the number of arguments a function expects; checked at call time in dynamic languages.
- **Locality (cache locality)** — how tightly memory accesses cluster; sequential access is fast, pointer-chasing scattered heap objects is slow.

## Going deeper

- **Robert Nystrom, *Crafting Interpreters*** — Part II (jlox, Java): the chapters "Evaluating Expressions," "Statements and State," "Functions," and "Resolving and Binding." That last chapter adds a *resolver pass* that computes each variable's scope distance at parse time — a taste of lesson 5's compile-time thinking, and his fix for a subtle closure/mutation edge case worth reading even if your tiny language dodges it.
- **Abelson & Sussman, *Structure and Interpretation of Computer Programs*, chapter 4** — the metacircular evaluator. Read 4.1 for eval/apply in its purest form; skim 4.1.5's "data as programs" discussion for the philosophical payoff.
- **Nystrom's "Baby's First Garbage Collector"** (blog post) — your closures keep environments alive; in a host with GC you got memory management for free. This post shows what you'd owe in a non-GC host.
- **Ruby YARV history** — Koichi Sasada's work replacing Ruby's tree-walker with a bytecode VM in Ruby 1.9 is the best-documented real-world case of exactly the lesson-4-to-lesson-5 transition you're about to make.

## Check yourself

1. When `evaluate` handles a function call, which environment does the new call environment take as its parent — and what scoping discipline results if you pick the other option?
2. Explain, mechanism by mechanism, why `makeCounter`'s counter keeps counting after `makeCounter` has returned. What object survives, and who keeps it alive?
3. What is the difference between `define` and `assign` in the Environment class, and what language misfeature results from conflating them?
4. Name at least three distinct reasons tree-walking is slow, and for each, say which later rung of this ladder addresses it.
5. In SICP's terms, which parts of your interpreter are "eval" and which are "apply," and how do they recurse into each other?

<details><summary>Answers</summary>

1. The parent must be `callee.closure` — the environment captured when the function was **defined**. That gives lexical scope: the function sees the variables of its definition site. Chaining to the caller's `env` instead gives dynamic scope, where the function sees whatever its caller has in scope — name clashes at call sites silently change behavior.
2. When `makeCounter` runs, its call creates an Environment holding `count`. `tick` is defined inside it, so the function value stores a reference to that environment (`closure`). When `makeCounter` returns, its host stack frame dies, but the Environment is a heap object kept alive by `tick`'s reference (and `tick` is kept alive by the variable `c`). Each call to `c()` makes a fresh call env whose parent is the captured one; `count = count + 1` walks one hop up and mutates the shared, surviving binding.
3. `define` creates a new binding in the *current* environment (enabling shadowing); `assign` walks the chain to find an *existing* binding and mutates it, erroring if none exists. Conflating them means assignment to an undeclared name silently creates a variable (classically: a global) — sloppy-mode JavaScript's most notorious footgun.
4. (a) Pointer-chasing scattered AST nodes wrecks cache locality — lesson 5's flat bytecode array fixes it. (b) Per-node dispatch and host-function-call overhead — lesson 5's single dispatch loop fixes it. (c) Variable lookup as string-keyed hash probes along a chain — compile-time slot indices (lesson 5) and, for object properties, inline caches (lesson 8) fix it. (d) Nothing is learned from execution — profiling, type feedback, and tiered compilation (lessons 6-7) fix it.
5. Eval is the big `evaluate` switch: it dispatches on node type, handles literals/variables/special forms, and evaluates operator and arguments at a call site. Apply is the body of the `Call` case: given a function value and argument values, it extends the function's captured environment with parameter bindings and calls eval on the body. Eval invokes apply at every call; apply invokes eval to run the body — the mutual recursion is the interpreter's engine.

</details>

## TL;DR

- A tree-walker executes the AST directly: one recursive `evaluate(node, env)` dispatching on node type; answers flow up the tree; the host's call stack is your control state.
- Environments are heap-allocated maps chained by parent pointers; blocks and calls push child environments; name lookup walks the chain outward.
- `define` creates in the current scope (shadowing); `assign` mutates an existing binding found by chain walk — keep them distinct.
- Closures = function value + reference to its **definition-site** environment. The call env's parent is `callee.closure`, never the caller's env — that one line is lexical vs. dynamic scope.
- Closures capture the environment by *reference*, not values by copy — shared mutation and the classic loop-variable bug both follow from this.
- `return` unwinds via a sentinel exception caught only at the `Call` boundary; short-circuit `and`/`or` are special forms, not ordinary binary ops.
- Your `evaluate` + `Call` case are SICP's eval and apply — two mutually recursive functions that *are* the interpreter.
- Tree-walking is slow for named reasons: pointer-chasing (no locality), per-node dispatch, host-call overhead, string-keyed chained lookups, and zero learning from execution — lessons 5-8 fix these one by one.
- It's still the right tool for reference implementations, DSLs, and configs: smallest correct interpreter you can build.
- Artifact: full evaluator + `fib` / `counter` / `shadow` / `scope-capture` test programs (the last one catches accidental dynamic scope) + a written slowness audit of your own code.
