# Functions & closures

> A closure is a function bundled with the variables it was born next to — it keeps reading and writing them long after the outer function returned. That persistent private memory is the machine behind `once`, `memoize`, and `debounce`.

## Intuition

A closure is a backpack. When you create an inner function, it packs every variable it can currently see into a backpack and carries it everywhere — even after the function that made it has finished and disappeared from the call stack. Nobody else can reach inside that backpack; it's private state that survives between calls.

- **`memoize`** packs a *notebook* (a cache). Asked the same question, it reads the answer off the page instead of recomputing.
- **`once`** packs a *used/unused flag* plus the saved result. After the first run it flips the flag and just hands back what it already has.
- **`debounce`** packs a *timer handle*. Each new call cancels the previous timer and starts a fresh one — like an elevator door that resets every time someone steps in, only closing once the rush stops.

## What's actually happening

A function in JS is a value (first-class): it can be stored, passed, and returned. When a function is *created*, it captures a reference to the variable environment (lexical scope) in which it was defined — not a copy of the values, a live link. That captured environment is the closure. Because the reference keeps the environment reachable, the garbage collector cannot reclaim those variables while the closure lives, which is exactly why the state persists.

`this` is separate from closures and trips people up: a regular function's `this` is set by *how it's called* (the call site); an arrow function has no own `this` and lexically inherits it. Rest/spread (`...args`) let these wrappers accept and forward any signature transparently.

## Walkthrough

The PoC implements all three from scratch and shows the source beside a live call log, so each closure's private state is observable.

**`memoize(fn)`** — closes over `const cache = new Map()`. On each call it builds a key from the arguments (`JSON.stringify(args)`), returns the cached value on a hit, or computes once, stores, and returns on a miss. In the demo, `square` logs "computing" only on a miss: click `square(2)` twice and the second click produces *no* compute line — proof the cache (the closure's backpack) survived between calls. Caveat made visible: the key is structural, so argument *shape* matters.

**`once(fn)`** — closes over `let done = false` and `let value`. First call runs `fn`, stores the result, flips `done`; every later call short-circuits and returns the stored value. The demo's `init()` logs its "ran" line exactly once no matter how many times you click — the flag lives in the closure, not in a re-initialized local.

**`debounce(fn, ms)`** — closes over `let timer`. Each call clears the pending timer and schedules a new one `ms` in the future, so only the final call in a burst actually fires. The demo wires it to an input's `onChange`: type quickly and the "search fired" line appears once, ~500ms after you stop — the timer handle persisting across keystrokes is the whole trick.

The right-hand `CodeViewer` shows the real `utils.ts` so the abstraction and its implementation sit side by side.

## Tools

- **TypeScript (generics)** — `<A extends unknown[], R>` keeps each wrapper signature-preserving, so `memoize(fn)` is callable exactly like `fn`; use generics whenever you wrap a function and want its types to pass through.
- **`Map`** — the memoize cache; reach for it (over a plain object) when keys are dynamic and you want clean `.has`/`.get`/`.set` semantics.
- **lodash (`once`/`memoize`/`debounce`)** — the production equivalents you'd actually import; this PoC builds them by hand so you know what they do, then in real code you use lodash's battle-tested versions.
- **Chrome DevTools → Sources, "Scope" pane** — pause inside a closure on a breakpoint and the **Closure** scope literally lists the captured variables; use it to confirm what a function actually retained (and to spot leaks).
- **DevTools → Memory → heap snapshot** — closures that capture large objects keep them alive; take a snapshot and look for unexpected retainers when memory grows.
- **`console.log` of the cache** — the simplest debug: log `cache` to watch hits vs misses accumulate.

Recognizing these three in real code — caching expensive work, guarding one-time setup, taming `onChange`/`scroll`/`resize` floods — is recognizing closures at work.
