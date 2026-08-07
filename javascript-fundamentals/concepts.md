# JavaScript Fundamentals — Concepts

This is the route up. One section per lesson, each with a **Cluster** (the family of ideas it
belongs to) and a **Handle** (the one sentence you carry forward), plus why that lesson sits
where it does in the order.

Related: [Rubric — what each level can do](./rubric.md) · [Debugging](./debug.md) · [Tools](./tools.md) · [High-level lesson](./high-level-lesson.md)

---

## The shape of the ladder

The ten lessons are not ten topics. They are four clusters stacked so that each one is only
answerable once the one below it is settled.

```mermaid
flowchart TD
    subgraph C1["Cluster 1 — Values and functions"]
        L1["L01 Data transforms<br/>primitives vs references"]
        L2["L02 Closures<br/>captured environments"]
        L3["L03 Prototypes<br/>delegated lookup, explicit this"]
    end
    subgraph C2["Cluster 2 — Time and sequence"]
        L4["L04 Event loop<br/>one thread, two queues"]
        L5["L05 Iteration and laziness<br/>pull-driven sequences"]
    end
    subgraph C3["Cluster 3 — The engine underneath"]
        L6["L06 Hoisting, TDZ, Proxy<br/>what the engine knows first"]
        L7["L07 Hidden classes and ICs<br/>how reads get fast"]
        L8["L08 Memory and AST<br/>how values die, how source is data"]
    end
    subgraph C4["Cluster 4 — Authoring for others"]
        L9["L09 Runtime-agnostic lib<br/>contracts and budgets"]
        L10["L10 TC39 pipeline<br/>shipping ahead of the engine"]
    end
    L1 --> L2 --> L3 --> L4 --> L5 --> L6 --> L7 --> L8 --> L9 --> L10
```

Cluster 1 answers *what a value is and where it lives*. Cluster 2 answers *when code runs*.
Cluster 3 answers *what the engine is doing while it runs*. Cluster 4 answers *how to hand any
of this to someone else without breaking them*.

---

## L01 — [Data-transform playground](./lessons/L01-data-transform-playground.md)

**Cluster:** Values and functions
**Handle:** Some values you copy, some values you point at — and every transform that respects
that distinction returns something new instead of changing what everyone else is holding.

**Why first.** Every later lesson depends on knowing whether two names refer to the same object.
Closures capture references. Prototypes *are* shared objects. Hidden classes are properties of an
object identity. Memory leaks are references you forgot you held. If "assignment copied it" and
"assignment aliased it" still feel the same, none of that is learnable.

The lesson pairs the primitive/reference split with `filter` / `map` / `reduce` deliberately:
those three methods are the everyday place the distinction bites, because a shallow `{...obj}`
spread inside a `map` looks like a copy and only is one at the top level. Coercion and the falsy
set come along here too, since a filter predicate that returns a raw value is a coercion in
disguise.

---

## L02 — [Functions & closures](./lessons/L02-functions-closures.md)

**Cluster:** Values and functions
**Handle:** A function is a value that carries a live link to the scope it was born in, and that
link is where private state that survives between calls actually lives.

**Why here.** L01 established that a reference keeps an object reachable. A closure is exactly
that fact applied to a variable environment: the captured link is why the garbage collector
cannot reclaim those variables, and why the state persists. Building `memoize`, `once`, and
`debounce` by hand makes the invisible backpack observable — the cache, the flag, the timer
handle are all just captured variables.

This lesson also draws the line that trips people later: `this` is set by the call site, not by
capture. Naming that separation now is what makes L03 tractable.

```mermaid
sequenceDiagram
    participant Caller
    participant Wrapper as debounced wrapper
    participant Closure as captured "timer"
    participant Fn as original fn
    Caller->>Wrapper: call (keystroke 1)
    Wrapper->>Closure: read timer, clear it
    Wrapper->>Closure: store new timer handle
    Caller->>Wrapper: call (keystroke 2)
    Wrapper->>Closure: clear the pending timer
    Wrapper->>Closure: store a fresh handle
    Note over Closure: the handle outlives every call,<br/>because the wrapper captured it
    Closure-->>Fn: timer finally elapses, fn runs once
```

---

## L03 — [Objects & prototypes](./lessons/L03-objects-prototypes.md)

**Cluster:** Values and functions
**Handle:** Objects do not copy behavior, they delegate lookup up a chain of other objects — and
`this` is whatever the call site says it is unless you lock it in.

**Why after closures.** `bind` is the bridge. Its returned function is itself a closure over the
original function and the locked context, so L02 has to land before `bind` reads as anything but
magic. And the delegation model only makes sense once you accept that the methods on the chain
are *the same shared objects*, not per-instance copies — the L01 reference lesson again, one
level deeper.

This closes Cluster 1: after L03 you can say, for any expression, which object is being read,
which object the read resolves against, and which object is `this`.

```mermaid
flowchart LR
    inst["dog instance<br/>own: name, breed"] --> dp["DogProto<br/>speak (override), fetch"]
    dp --> ap["AnimalProto<br/>speak"]
    ap --> op["Object.prototype"]
    op --> nul["null"]
    style inst fill:#2f6f4f,color:#fff
    style dp fill:#5b4b8a,color:#fff
    style ap fill:#5b4b8a,color:#fff
    style op fill:#5b4b8a,color:#fff
```

---

## L04 — [Event-loop simulator](./lessons/L04-event-loop-simulator.md)

**Cluster:** Time and sequence
**Handle:** One thread, one stack, two queues with fixed priority — drain every microtask before
touching the next macrotask, and surprising output orders stop being surprising.

**Why the cluster turns here.** Cluster 1 was entirely about values at rest. Nothing in it
explains *when* a callback runs. And the callbacks in question are the ones you just learned to
build: a debounced handler is a timer callback, a memoized async result is a promise
continuation. L04 is the first lesson where the answer is a schedule rather than a structure.

It also has to precede laziness. A generator suspends and resumes; an async generator suspends
across an `await`. Both are unreadable if "the stack empties, then the loop acts" isn't already
in place.

```mermaid
flowchart TD
    S["Run synchronous code<br/>on the call stack"] --> E{"Stack empty?"}
    E -- no --> S
    E -- yes --> M["Drain the microtask queue<br/>completely, including<br/>microtasks it schedules"]
    M --> T{"Any macrotask<br/>waiting?"}
    T -- yes --> ONE["Take exactly ONE macrotask<br/>(setTimeout, I/O, UI event)"]
    ONE --> M
    T -- no --> IDLE["Idle, wait for work"]
    IDLE --> T
```

---

## L05 — [Iteration & laziness](./lessons/L05-iterators-generators.md)

**Cluster:** Time and sequence
**Handle:** A generator is a function that pauses mid-body and keeps its frame, which turns a
sequence from something you build into something you pull one value at a time.

**Why here.** This is the synthesis of both clusters so far. The suspended frame is a closure
over its own locals (L02). The pull chain is `for…of` delegating backward through wrappers, a
demand relationship rather than a data structure (L01). And `async function*` with
`for await…of` is the event loop (L04) wearing sequential syntax.

The protocol itself — iterable has `[Symbol.iterator]()`, iterator has `.next()` returning
`{ value, done }` — is load-bearing much later: L09's library accepts any `Iterable<T>` precisely
because it was written against this contract instead of against `Array`.

---

## L06 — [Hoisting, TDZ & Proxy Reactive State](./lessons/L06-proxy-reactive-state.md)

**Cluster:** The engine underneath
**Handle:** Before a line runs, the engine already knows every name in the scope — and once you
can intercept a property write, reactivity stops being framework magic.

**Why the pivot to the engine happens here.** Hoisting and the TDZ are the first place where the
right mental model is "what did the engine do in a pass you never see." The key correction —
`let` and `const` *are* hoisted, they are just deliberately unreadable until their line, which is
why the error says "before initialization" — is only meaningful if you accept there is a phase
before execution. That acceptance is what L07 needs.

Proxy is in the same lesson because it is the other half of the same idea from the other side:
instead of the engine doing something invisible to your code, your code inserts itself into
something the engine does. The `set` trap plus `Reflect.set` plus a subscriber set *is* a
reactive store, and it needs L01 (mutation through a shared reference) and L03 (property access
as an interceptable operation) underneath it. `===` versus `Object.is` rides along because a
reactive system has to decide when a value truly changed.

---

## L07 — [Engine model: inline caches & hidden classes](./lessons/L07-ic-hidden-classes.md)

**Cluster:** The engine underneath
**Handle:** V8 secretly classifies every object by its property layout, and whether a read is one
machine instruction or a hash lookup depends on whether that classification stays stable.

**Why after L06.** L06 taught that the engine prepares things before and around your code. L07 is
the strongest version of that claim: `{ x: 1, y: 2 }` is not a hash table, it is an object with a
shape descriptor, and the property-read site in your source carries its own cache of the shapes
it has seen. The monomorphic / polymorphic / megamorphic ladder and the Ignition → TurboFan →
deopt cycle are unreachable without the "there is a layer below your syntax" move L06 makes.

It also depends on L01 in a way that only becomes visible here: the shape-transition trap —
adding a property after construction produces a different hidden class than declaring it upfront —
is a statement about object identity, not about values.

---

## L08 — [Memory & AST explorer](./lessons/L08-memory-leak-ast.md)

**Cluster:** The engine underneath
**Handle:** Objects live exactly as long as something strong can reach them, and your source code
is itself a tree of typed nodes you can walk and rewrite.

**Why these two halves share a lesson.** Both are "the thing you thought was opaque is actually a
data structure you can inspect." Memory: reachability from roots, with `Map` holding keys
strongly and `WeakMap` holding them weakly — the difference between a cache that leaks silently
and one that cleans itself up. Source: an ESTree-shaped tree where a codemod visits
`VariableDeclaration` nodes and flips a `kind` field, which is how real transforms and
auto-fixers work.

**Why now.** The leak half needs L02's closures and L01's references to even be statable — a leak
is a reference you forgot. The AST half is the direct prerequisite for L10, where the same
parse → traverse → mutate → print pipeline is what lets you use syntax the engine doesn't have
yet. This lesson is the hinge between understanding the runtime and building tools that act on
code.

```mermaid
flowchart LR
    src["Source text"] --> parse["Parse"]
    parse --> ast["AST<br/>typed nodes: VariableDeclaration,<br/>VariableDeclarator, Identifier"]
    ast --> visit["Traverse with a visitor<br/>match only the node types you care about"]
    visit --> mut["Mutate matching nodes<br/>e.g. set kind to const"]
    mut --> gen["Generate"]
    gen --> out["New source text"]
    ast -.-> note["Everything unmatched<br/>passes through unchanged"]
```

---

## L09 — [Runtime-agnostic micro-lib](./lessons/L09-runtime-agnostic-lib.md)

**Cluster:** Authoring for others
**Handle:** A library is three promises — it runs wherever it lands, its types are a contract
that fails loudly when broken, and its speed is a number you can defend.

**Why this is the payoff lesson.** Almost everything below it becomes a design constraint here.
Writing `chunk` against the iteration protocol instead of `Array` is L05 cashed in. Retry's
closure over attempt state is L02. Benchmarking honestly — warm up so the JIT settles, report a
median so a GC pause doesn't skew it, keep a hand-rolled baseline — only makes sense if you
believe L07 and L08 about what the engine is doing to your loop.

The genuinely new material is *contract thinking*: overloads so a return type threads through
composition without a cast, compile-time `Expect<Equal<A, B>>` assertions that catch an API
regression with no test runner and no runtime bytes, and checking what you actually publish
before you publish it.

---

## L10 — [TC39 Proposal Pipeline](./lessons/L10-tc39-proposal-pipeline.md)

**Cluster:** Authoring for others
**Handle:** New language features arrive through a public staged process, and you can use them
early via exactly two mechanisms — a shim for new built-ins, a transform for new syntax — as long
as you also know when to delete them.

**Why last.** It is the only lesson whose subject is a *decision* rather than a mechanism, and it
composes the two halves of L08's tooling insight with L09's authoring stance. A shim is ordinary
JavaScript implementing a proposed built-in, so it needs the whole runtime model to write —
lazy operator chains, subscription lifecycles, teardown that actually tears down. A transform is
a parse → tree → generate visitor, which is L08's codemod pointed at syntax the parser cannot
lex yet.

The stage-to-policy mapping is the real content: what a stage guarantees decides whether you may
ship it, whether you hand-roll or take a maintained polyfill, and when the shim becomes dead code
because the engine caught up. That last move — removing your own work once the platform arrives —
is the habit the whole ladder was building toward.

---

## Reading the ladder backward

If you are diagnosing a gap rather than learning forward, the dependencies run like this:

```mermaid
flowchart BT
    L10["L10 shim vs transform"] --> L08["L08 AST as data"]
    L10 --> L09["L09 authoring contracts"]
    L09 --> L05["L05 iteration protocol"]
    L09 --> L07["L07 honest benchmarking"]
    L08 --> L02["L02 closures hold references"]
    L07 --> L06["L06 a layer below your syntax"]
    L06 --> L03["L03 property access is an operation"]
    L05 --> L04["L04 when code runs"]
    L04 --> L02
    L03 --> L01["L01 values vs references"]
    L02 --> L01
```

A confusion at any node is usually a missing node beneath it. Chase the arrows down before
re-reading the lesson you got stuck in.
