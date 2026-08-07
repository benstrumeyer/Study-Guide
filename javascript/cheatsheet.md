# JavaScript Cheatsheet

## The one screen

```js
// ---- the event loop, in order ----
// 1. run one macrotask (script, setTimeout, I/O, event handler)
// 2. drain the ENTIRE microtask queue (promises, queueMicrotask, MutationObserver)
// 3. maybe render (rAF runs just before paint)
// 4. repeat
console.log(1); setTimeout(()=>console.log(4)); Promise.resolve().then(()=>console.log(3)); console.log(2)
// 1 2 3 4  — sync first, then ALL microtasks, then the timer
// Node extra: process.nextTick drains before promise microtasks.

// ---- closures ----
// A function keeps a live reference to the scope it was CREATED in, not called in.
for (var i=0;i<3;i++) setTimeout(()=>console.log(i))   // 3 3 3  (one shared binding)
for (let i=0;i<3;i++) setTimeout(()=>console.log(i))   // 0 1 2  (new binding per iteration)

// ---- this ----
obj.fn()            // this = obj              (call-site decides)
fn()                // this = undefined (strict) / globalThis
new Fn()            // this = the new object
fn.call/apply/bind  // this = what you pass
() => {}            // NO own this — inherits from enclosing scope. Never a method.

// ---- scope & hoisting ----
var   // function-scoped, hoisted, initialised undefined
let/const // block-scoped, hoisted but in the TDZ until the declaration runs

// ---- equality ----
0 == "0"    // true   — == coerces
0 === "0"   // false  — always prefer ===
NaN === NaN // false  — use Object.is / Number.isNaN
null == undefined  // true;  null === undefined // false
// Falsy, the complete list: false 0 -0 0n "" null undefined NaN

// ---- prototypes ----
// Lookup walks obj -> Object.getPrototypeOf(obj) -> ... -> null
class A { greet(){} }   // greet lives on A.prototype, shared by all instances

// ---- async ----
await Promise.all([a,b])        // all, fails fast
await Promise.allSettled([a,b]) // never rejects; inspect status
for await (const x of stream) {}
try { await f() } catch (e) {}  // await needs try/catch, not .catch
```

**Three answers that separate senior from junior:** a closure is a function *plus* its captured scope, and it keeps that scope alive (a leak source); `this` is decided by the *call site*, not where the function was written; and microtasks drain **completely** between macrotasks, which is why a promise chain can starve a timer.

---

*Full reference below.*

## Types & values

```js
typeof undefined // "undefined"      typeof null      // "object"  (historic bug)
typeof 0/""/true // "number"/"string"/"boolean"
typeof (()=>{})  // "function"       typeof Symbol()  // "symbol"
typeof 1n        // "bigint"         Array.isArray([]) // true
```

Primitives are copied by value: `string number boolean null undefined symbol bigint`. Everything else is a reference.

## Coercion rules worth memorising

| Expression | Result | Why |
|---|---|---|
| `"5" + 1` | `"51"` | `+` prefers string concat |
| `"5" - 1` | `4` | other operators coerce to number |
| `[] + {}` | `"[object Object]"` | both → primitive → string |
| `[] == false` | `true` | both → `0` |
| `null >= 0` | `true` | relational coerces; `null == 0` is `false` |

## Scope, hoisting, TDZ

```js
console.log(a) // undefined — var is hoisted and initialised
var a = 1
console.log(b) // ReferenceError — let is hoisted but in the TDZ
let b = 1
```

Function declarations hoist entirely; function *expressions* do not.

## Closures — the practical cases

```js
function counter(){ let n=0; return () => ++n }     // private state
const once = (f) => { let done=false, r; return (...a)=> done ? r : (done=true, r=f(...a)) }
// Leak: a closure holding a big object keeps it alive for as long as the function is reachable.
```

## `this` — the five rules, in priority order

1. `new Fn()` → the new object
2. `fn.call(x)` / `.apply(x)` / `.bind(x)` → `x`
3. `obj.fn()` → `obj`
4. plain `fn()` → `undefined` in strict mode, `globalThis` otherwise
5. arrow → lexical; ignores all of the above

Losing `this` is almost always case 3 collapsing to case 4: `const f = obj.fn; f()`.

## Objects & prototypes

```js
Object.create(proto)            Object.getPrototypeOf(o)
Object.keys/values/entries(o)   Object.freeze(o)     // shallow
Object.assign({}, a, b)         structuredClone(o)   // deep, handles cycles
const {a, ...rest} = obj        const merged = {...a, ...b}
obj?.deep?.value ?? fallback
```

`class` is prototype sugar. Methods live on `.prototype`; fields declared in the class body are per-instance.

## Arrays & iteration

```js
map filter reduce find findIndex some every flat flatMap
at(-1)  includes  sort((a,b)=>a-b)   // sort is in-place and lexicographic by default!
toSorted toReversed toSpliced with    // non-mutating versions
Object.groupBy(items, x => x.kind)
```

`for...of` iterates values; `for...in` iterates enumerable **keys including inherited ones** — rarely what you want.

## The event loop, in full

```
macrotask → drain ALL microtasks → (rAF → style → layout → paint) → next macrotask
```

- **Macrotasks:** script evaluation, `setTimeout`/`setInterval`, I/O, UI events, `setImmediate` (Node)
- **Microtasks:** `.then/.catch/.finally`, `await` continuations, `queueMicrotask`, `MutationObserver`
- **Node phases:** timers → pending → poll → check (`setImmediate`) → close; `process.nextTick` drains before promise microtasks in every phase
- A microtask that queues another microtask **blocks rendering forever** — that's the starvation bug

## Promises & async

```js
Promise.all      // all resolve, or first rejection
Promise.allSettled // never rejects
Promise.race     // first to settle (resolve OR reject)
Promise.any      // first to RESOLVE; AggregateError if all reject
```

`async` functions always return a promise. A `throw` inside becomes a rejection. An unawaited promise that rejects is an unhandled rejection — in Node that terminates the process by default.

## Modules

```js
import x, {y as z} from "./m.js"     export default x; export {y}
const m = await import("./m.js")     // dynamic, returns a promise
```

ESM is static, hoisted, always strict, and live-bound (the importer sees updated values). CJS `require` is dynamic and copies at import time.

## Errors & robustness

```js
class AppError extends Error { constructor(m, opts){ super(m, opts); this.name="AppError" } }
throw new AppError("failed", { cause: original })
try {} catch {} finally {}          // optional catch binding
```

## Gotchas that show up in interviews

- `sort()` without a comparator sorts as **strings**: `[10,9,1].sort()` → `[1,10,9]`.
- `setTimeout(fn, 0)` is not "immediately" — it's after the current task *and* all microtasks.
- `typeof null === "object"`, and `NaN !== NaN`.
- Array holes: `[,,].length` is 2, and `map` skips holes.
- `arguments` doesn't exist in arrow functions; use rest params.
- Object keys are strings or symbols — `obj[1]` and `obj["1"]` are the same key.
