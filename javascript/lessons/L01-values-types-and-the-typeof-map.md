# L01 — Values, Types, and the typeof Map

> **The vocabulary layer**: Before you can reason about JavaScript behavior, you need an accurate map of what kinds of things exist in the language and what the engine actually knows about them.

**Tier:** Beginner  ·  **Lesson handle:** Build a `classifyValue(x)` helper that returns an accurate category string for any input — correctly distinguishing `null`, arrays, and functions from plain objects — and a one-page cheat sheet of every `typeof` result with its gotchas annotated.

---

## Intuition

Imagine you are a postal worker sorting packages. Every package gets a handling label: "fragile," "liquid," "documents." Drop a box labeled "documents" and nothing breaks. Drop one labeled "fragile" and you have a problem.

JavaScript values are the packages. Types are the labels. The catch: the built-in labeling machine — `typeof` — was designed in the first ten days of the language and shipped with a few misprints that can never be corrected, because the web depends on them. Trust it blindly and you will occasionally route a package wrong.

The core mental model has two shelves:

- **Primitives shelf**: values that are data. They sit still. When you copy one, you get a true copy. There are seven kinds.
- **Objects shelf**: values that are containers. They live at an address. When you copy one, you copy the address, not the contents.

Everything in JavaScript is one or the other. The confusion comes from two facts: primitives can temporarily pretend to be objects (autoboxing), and `typeof` does not always tell you which shelf something is on.

---

## What's Actually Happening

### The Seven Primitives

JavaScript defines exactly seven primitive types. Memorize this list; it does not change.

**`string`** — A sequence of UTF-16 code units. Every string literal, template literal, and `String()` call produces a primitive string. Strings are immutable: `"hello"[0] = "H"` silently does nothing in non-strict mode and throws in strict mode.

```js
typeof "hello"        // "string"
typeof ``             // "string"
typeof String(42)     // "string"  ← note: String() without new gives a primitive
```

**`number`** — A 64-bit IEEE 754 double-precision float. This single type covers integers, decimals, `Infinity`, `-Infinity`, and `NaN`. There are no separate integer and float types; everything is a double. Consequences of this will matter deeply in L10 (memory and the runtime model), but note it now: `0.1 + 0.2 !== 0.3`.

```js
typeof 42             // "number"
typeof 3.14           // "number"
typeof NaN            // "number"   ← NaN is a number. This is correct and maddening.
typeof Infinity       // "number"
```

**`boolean`** — Either `true` or `false`. That is the entire type.

```js
typeof true           // "boolean"
typeof false          // "boolean"
```

**`undefined`** — A variable that has been declared but never assigned holds `undefined`. A function with no `return` statement returns `undefined`. Accessing a missing object property yields `undefined`. It is the language's way of saying "this slot exists but has nothing in it."

```js
typeof undefined      // "undefined"
let x;
typeof x              // "undefined"
typeof notDeclaredAtAll  // "undefined"  ← this is the one safe use of typeof on unknown names
```

**`null`** — The deliberate absence of a value. Where `undefined` means "not yet set," `null` means "intentionally empty." The distinction is semantic convention, not enforced by the engine.

```js
typeof null           // "object"   ← THE LIE. null is a primitive, not an object.
```

This is the most famous bug in JavaScript. In the original implementation, values were stored as tagged pointers, and the type tag for objects was `000`. `null` was represented as a null pointer — all zeros — so `typeof` read its tag as `000` and reported `"object"`. The mistake was recognized almost immediately but could not be fixed without breaking existing pages. The wart is permanent. You must work around it.

**`symbol`** — A guaranteed-unique value used as a property key that cannot collide with any other key, including string keys. Created by calling `Symbol()` (not `new Symbol()`). Symbols are the mechanism behind well-known behaviors like making objects iterable (L06 covers this in depth).

```js
const id = Symbol("id")
typeof id             // "symbol"
Symbol("id") === Symbol("id")  // false — every call produces a unique value
```

**`bigint`** — An integer of arbitrary precision. Created with an `n` suffix on a literal or by calling `BigInt()`. Exists because `number` cannot represent integers beyond `Number.MAX_SAFE_INTEGER` (2^53 − 1, i.e. `9007199254740991`) exactly. You cannot mix `bigint` and `number` in arithmetic without explicit conversion.

```js
typeof 42n                        // "bigint"
typeof BigInt("9007199254740993") // "bigint"  ← pass big values as strings —
                                  // a number literal that large already lost precision
```

> **Common misconception:** `BigInt(9007199254740993)` gives you that exact integer. It does not — the *number literal* is rounded to `9007199254740992` before `BigInt` ever sees it. Use an `n` literal or a string for values above `Number.MAX_SAFE_INTEGER`.

### Objects

Everything that is not a primitive is an object. This includes plain objects, arrays, functions, dates, regular expressions, Maps, Sets, Promises, and class instances. All of them live at a heap address. Assigning one to a variable gives you a reference — a pointer — to that address, not a copy of the contents.

```js
const a = { x: 1 }
const b = a         // b holds the same address as a
b.x = 99
console.log(a.x)    // 99 — same object
```

Contrast with primitives:

```js
let a = "hello"
let b = a           // b holds a copy of the value
b = "world"
console.log(a)      // "hello" — unchanged
```

```mermaid
graph TD
    subgraph Primitives["Primitive assignment: b = a"]
        A1["a: 'hello'"] 
        B1["b: 'hello' (independent copy)"]
    end
    subgraph Objects["Object assignment: b = a"]
        A2["a: ref ──►"] --> H["heap: { x: 1 }"]
        B2["b: ref ──►"] --> H
    end
```

**Copying a primitive duplicates the value; copying an object duplicates only the pointer, so both variables see the same heap data.**

This is the entire difference between value semantics and reference semantics. It determines how function arguments behave, how equality works between complex values, and where "why did my object change" bugs come from.

### What `typeof` Actually Returns

`typeof` always returns one of eight strings. Here is the complete map:

| Expression | `typeof` result | Notes |
|---|---|---|
| `typeof "hi"` | `"string"` | |
| `typeof 42` | `"number"` | includes NaN, Infinity |
| `typeof true` | `"boolean"` | |
| `typeof undefined` | `"undefined"` | |
| `typeof null` | `"object"` | historical bug — null is a primitive |
| `typeof Symbol()` | `"symbol"` | |
| `typeof 42n` | `"bigint"` | |
| `typeof {}` | `"object"` | plain object |
| `typeof []` | `"object"` | arrays are objects |
| `typeof new Date()` | `"object"` | all object instances |
| `typeof function(){}` | `"function"` | functions get a special tag |
| `typeof (() => {})` | `"function"` | arrow functions too |
| `typeof class Foo{}` | `"function"` | classes are syntactic sugar over functions |

The standout entries:

- `null` returns `"object"` — the only primitive that does.
- Functions return `"function"` — they are objects, but `typeof` gives them their own tag.
- Arrays, dates, regex, Maps, Sets — all return `"object"`. `typeof` alone cannot distinguish them from a plain `{}`.

> **Common misconception:** `typeof x === "object"` means x is a plain object. It actually matches `null`, arrays, dates, regexes, Maps, Sets, and every other non-function object. Two extra checks are always required: rule out `null`, then use `Array.isArray` / `instanceof` for specific kinds.

### Distinguishing Objects from Each Other

Once `typeof` says `"object"` or `"function"`, you need other tools to go further.

**`Array.isArray(x)`** — The reliable way to detect arrays. Works correctly across iframe boundaries where `instanceof` breaks.

```js
Array.isArray([])           // true
Array.isArray({})           // false
Array.isArray(new Array())  // true
```

**`Object.prototype.toString.call(x)`** — The nuclear option. Every built-in type has an internal tag that this method exposes as a string like `"[object Array]"`, `"[object Date]"`, `"[object Null]"`, `"[object Undefined]"`. Verbose but unambiguous.

```js
Object.prototype.toString.call(null)      // "[object Null]"
Object.prototype.toString.call([])        // "[object Array]"
Object.prototype.toString.call(new Date())// "[object Date]"
Object.prototype.toString.call(/regex/)   // "[object RegExp]"
```

**`instanceof`** — Tests whether a constructor's `prototype` appears in the value's prototype chain. Works for custom classes. Unreliable across iframes (different realms have different `Array` constructors) and useless on primitives.

```js
[] instanceof Array       // true
({}) instanceof Object    // true  (parens keep {} from parsing as a block)
"hi" instanceof String    // false — primitive strings are not String instances
```

**`x === null`** — The only reliable null check. Use it.

### Wrapper Objects and Autoboxing

You can write `"hello".toUpperCase()` even though string primitives are not objects. How?

The engine temporarily wraps the primitive in its corresponding wrapper object (`String`, `Number`, `Boolean`) for the duration of the property access, then discards the wrapper. This is called autoboxing. You never see the wrapper; it evaporates immediately.

```js
"hello".toUpperCase();    // "HELLO" — autoboxed to String, method called, wrapper discarded
(42).toFixed(2);          // "42.00" — autoboxed to Number

// You can create wrapper objects explicitly, but don't:
const s = new String("hello")
typeof s                  // "object" — not "string"!
s === "hello"             // false — object vs primitive
```

Creating wrapper objects with `new` is almost always a mistake: they break `typeof` and comparisons. `String("hello")` *without* `new` is fine — it returns a primitive.

### Value Semantics vs. Reference Semantics in Practice

A function that modifies an object argument mutates the caller's object:

```js
function zeroOut(obj) {
  obj.x = 0
}

const point = { x: 5, y: 10 }
zeroOut(point)
console.log(point.x)   // 0 — the original was mutated
```

The same pattern with a primitive:

```js
function zeroOut(n) {
  n = 0
}

let count = 5
zeroOut(count)
console.log(count)   // 5 — the original was unaffected
```

The function received a copy of the value; reassigning the local `n` has no effect on `count`. This distinction is fundamental to designing functions that either mutate in place or return new values.

> **Common misconception:** "JavaScript passes objects by reference." Not quite — it passes *references by value*. Mutating `obj.x` inside a function changes the caller's object, but reassigning the parameter (`obj = {}`) does **not** change the caller's variable. If it were true pass-by-reference, it would.

Equality is also affected. Two objects are equal only if they refer to the same address:

```js
({ x: 1 }) === ({ x: 1 })   // false — two different addresses
const a = { x: 1 }
a === a                     // true — same address
```

---

## The Workflow (Copy This)

When you encounter an unknown value and need to know what it is, follow this decision tree in order:

1. **Check for `null` first.** `x === null` — if true, stop. Do not use `typeof` for this.
2. **Call `typeof x`.** If the result is anything other than `"object"` or `"function"`, you have your answer — the result is directly meaningful for all primitives except null.
3. **If `typeof` returned `"function"`, it is callable.** It may also be a class; for most purposes, knowing it is callable is enough.
4. **If `typeof` returned `"object"`, drill down:**
   a. `Array.isArray(x)` — if true, it is an array.
   b. Check other specific types with `instanceof` or `Object.prototype.toString.call(x)`.
   c. Otherwise, treat it as a plain object.

```mermaid
flowchart TD
    A[unknown value x] --> B{x === null?}
    B -- yes --> N["'null'"]
    B -- no --> C{typeof x}
    C -- "string / number / boolean /<br/>undefined / symbol / bigint" --> P[primitive — typeof is the answer]
    C -- "'function'" --> F[callable — function or class]
    C -- "'object'" --> D{Array.isArray?}
    D -- yes --> AR[array]
    D -- no --> E{"instanceof Date / RegExp /<br/>Map / Set ...?"}
    E -- yes --> S[that specific type]
    E -- no --> O[plain object]
```

**Null check first, then trust `typeof` for primitives and functions, then drill into `"object"` with `Array.isArray` and `instanceof`.**

Write this tree once as `classifyValue` and call it everywhere instead of scattering ad-hoc `typeof` checks.

---

## Produce the Artifact

### Part 1: `classifyValue(x)`

Fill in the function below. The goal: given any value, return a plain English category string. Handle every edge case discussed above.

```js
function classifyValue(x) {
  // Step 1: null must be caught before typeof, because typeof null === "object"
  if (x === null) return "null";

  const t = typeof x;

  // Step 2: all primitives except null are handled accurately by typeof
  if (t === "string")    return "string";
  if (t === "number")    return Number.isNaN(x) ? "NaN" : "number";
  if (t === "boolean")   return "boolean";
  if (t === "undefined") return "undefined";
  if (t === "symbol")    return "symbol";
  if (t === "bigint")    return "bigint";

  // Step 3: functions are objects but callable — distinguish them
  if (t === "function")  return "function";

  // Step 4: t === "object" from here on — drill into the specific type
  if (Array.isArray(x))  return "array";

  // Optional: add more specific object types you care about
  if (x instanceof Date)   return "date";
  if (x instanceof RegExp) return "regexp";
  if (x instanceof Map)    return "map";
  if (x instanceof Set)    return "set";

  // Fallback: plain object or unknown object type
  return "object";
}
```

**Test it against every tricky case:**

```js
console.log(classifyValue(null))           // "null"
console.log(classifyValue(undefined))      // "undefined"
console.log(classifyValue(NaN))            // "NaN"
console.log(classifyValue(42))             // "number"
console.log(classifyValue(42n))            // "bigint"
console.log(classifyValue("hello"))        // "string"
console.log(classifyValue(true))           // "boolean"
console.log(classifyValue(Symbol("id")))   // "symbol"
console.log(classifyValue([1, 2, 3]))      // "array"
console.log(classifyValue({}))             // "object"
console.log(classifyValue(function(){}))   // "function"
console.log(classifyValue(() => {}))       // "function"
console.log(classifyValue(class Foo{}))    // "function"
console.log(classifyValue(new Date()))     // "date"
console.log(classifyValue(/pattern/))      // "regexp"
console.log(classifyValue(new Map()))      // "map"
console.log(classifyValue(new Set()))      // "set"
console.log(classifyValue(new String("x"))) // "object" — wrapper object, not primitive string
```

Confirm every line matches the expected output comment before moving on.

### Part 2: The `typeof` Cheat Sheet

Keep this somewhere you will see it. The annotations matter as much as the values.

```
TYPEOF CHEAT SHEET — complete reference with gotchas
=====================================================

Value                          typeof result   Notes
─────────────────────────────  ──────────────  ────────────────────────────────────────────
"hello"                        "string"
``                             "string"        template literals are strings
String(42)                     "string"        ← primitive, not wrapper object
new String("hi")               "object"        ← wrapper object! typeof lies here

42                             "number"
3.14                           "number"
NaN                            "number"        ← NaN IS a number type (name means Not-a-Number)
Infinity                       "number"
-Infinity                      "number"
Number("abc")                  "number"        ← this value IS NaN; typeof still "number"

true / false                   "boolean"

undefined                      "undefined"
let x; x                       "undefined"     declared but unassigned
notDeclared                    ReferenceError  ← accessing an undeclared name throws
typeof notDeclared             "undefined"     ← but typeof on undeclared name is SAFE

null                           "object"        ← THE BUG. null is a primitive.
                                               Use x === null to check for null.

Symbol()                       "symbol"
Symbol.iterator                "symbol"        well-known symbols are still symbols

42n                            "bigint"
BigInt("9007199254740993")     "bigint"        pass big values as strings or n-literals

{}                             "object"
[]                             "object"        ← arrays are objects; use Array.isArray()
new Date()                     "object"
/regex/                        "object"
new Map()                      "object"
new Set()                      "object"
new Error()                    "object"
Object.create(null)            "object"        null-prototype object, still an object

function(){}                   "function"      ← special case; functions ARE objects
() => {}                       "function"      arrow functions too
class Foo {}                   "function"      ← classes are sugar over functions
async function(){}             "function"
function*(){}                  "function"      generator function

SUMMARY OF GOTCHAS:
  1. typeof null === "object"          — it should be "null"; use === null instead
  2. typeof NaN === "number"           — NaN is a number-type value; use Number.isNaN()
  3. typeof [] === "object"            — arrays are objects; use Array.isArray()
  4. typeof function(){} === "function"— functions are objects but get a special tag
  5. typeof new String("x") === "object" — wrapper objects are objects, not primitives
  6. typeof undeclaredVar === "undefined" — safe, does NOT throw; but "undefined"
     does not prove the variable exists
```

---

## Pitfalls

### Pitfall 1: Trusting `typeof null`

**Mistake:**
```js
function isObject(x) {
  return typeof x === "object";
}
isObject(null)  // true — wrong!
```

**Fix:** Always check null before or alongside the typeof check:
```js
function isObject(x) {
  return x !== null && typeof x === "object";
}
isObject(null)  // false — correct
```

### Pitfall 2: Treating `NaN` as a non-number

**Mistake:**
```js
const result = Number("abc");  // NaN
if (typeof result === "number") {
  doMath(result);  // this runs, then explodes inside doMath
}
```

**Fix:** Check for NaN explicitly using `Number.isNaN()`, not the global `isNaN()` (which coerces its argument first):
```js
const result = Number("abc");
if (typeof result === "number" && !Number.isNaN(result)) {
  doMath(result);
}

// Or just:
if (Number.isNaN(result)) {
  handleBadInput();
}
```

> **Common misconception:** the global `isNaN()` tells you whether a value is NaN. It coerces first — `isNaN("hello")` is `true` because `Number("hello")` is NaN. `Number.isNaN(x)` returns `true` only if `x` is actually the `NaN` value; it is the one to use.

### Pitfall 3: Using `typeof` to detect arrays

**Mistake:**
```js
function processItems(items) {
  if (typeof items === "object") {
    items.forEach(...)  // crashes if items is null or a plain object
  }
}
```

**Fix:**
```js
function processItems(items) {
  if (Array.isArray(items)) {
    items.forEach(...)
  }
}
```

### Pitfall 4: Creating wrapper objects with `new`

**Mistake:**
```js
const flag = new Boolean(false);
if (flag) {
  console.log("this runs!");  // it does — objects are truthy, even Boolean(false)
}
```

**Fix:** Never use `new` with `String`, `Number`, or `Boolean`. Use them as plain functions for explicit coercion if needed:
```js
const asString = String(42);   // "42" — primitive
const asNumber = Number("42"); // 42  — primitive
const flag = false;            // just use the literal
```

### Pitfall 5: Comparing objects by value

**Mistake:**
```js
const a = { id: 1 };
const b = { id: 1 };
if (a === b) {
  // this never runs — different addresses
}
```

**Fix:** There is no built-in deep-equality operator in JavaScript. Your options:
- Compare specific properties: `a.id === b.id`
- Use `JSON.stringify(a) === JSON.stringify(b)` (fragile — key order, functions, undefined values all cause issues)
- Use a proper deep-equal library for complex cases
- For arrays with primitive elements, compare length then individual elements

### Pitfall 6: Accessing a property on `null` or `undefined`

**Mistake:**
```js
function getCity(user) {
  return user.address.city;  // throws if user is null, or if user.address is undefined
}
```

**Fix (modern):** Use optional chaining, introduced specifically for this problem:
```js
function getCity(user) {
  return user?.address?.city;  // returns undefined instead of throwing
}
```

Understanding that `null` and `undefined` are distinct non-values — and that neither is an object — is what makes this error predictable rather than mysterious.

---

## Terms Used

**Primitive** — A value that is not an object. Primitives are immutable, compared by value, and copied by value. The seven primitives are: `string`, `number`, `boolean`, `null`, `undefined`, `symbol`, `bigint`.

**Object** — Any value that is not a primitive. Objects are mutable, compared by reference, and "copied" by reference (the address is copied, not the contents). Arrays, functions, dates, Maps, Sets, and plain `{}` objects are all objects.

**Value semantics** — The behavior where assigning or passing a variable gives the recipient a true copy of the data. All primitives have value semantics.

**Reference semantics** — The behavior where assigning or passing a variable gives the recipient a pointer to the same underlying data. All objects have reference semantics.

**`typeof`** — A unary operator that returns a string describing the rough type of a value. Returns one of: `"string"`, `"number"`, `"boolean"`, `"undefined"`, `"symbol"`, `"bigint"`, `"object"`, `"function"`. Notably returns `"object"` for `null` and `"function"` for callable objects.

**The `typeof null` bug** — A historical implementation artifact where `typeof null` returns `"object"` instead of `"null"`. It is permanent. Work around it with `x === null`.

**`NaN`** — A value of type `number` that represents the result of an arithmetic operation that cannot produce a meaningful number (e.g., `0/0`, `Number("abc")`). `NaN !== NaN` — it is the only value in JavaScript not equal to itself. Use `Number.isNaN()` to detect it.

**Autoboxing** — The engine's temporary wrapping of a primitive in its corresponding wrapper object (`String`, `Number`, `Boolean`) when a property or method is accessed on the primitive. The wrapper is discarded immediately after the access.

**Wrapper object** — An object created by calling `new String(...)`, `new Number(...)`, or `new Boolean(...)`. Rarely intentional. Has `typeof === "object"` and behaves unexpectedly in comparisons. Avoid.

**`Array.isArray(x)`** — The correct way to test whether a value is an array. More reliable than `instanceof Array` across execution contexts.

**`Object.prototype.toString.call(x)`** — Produces a string like `"[object Array]"` or `"[object Null]"` that reveals the internal type tag of any value. Verbose but unambiguous.

**`instanceof`** — Tests whether a constructor's `prototype` is in the value's prototype chain. Works for custom classes; unreliable across iframes.

**Optional chaining (`?.`)** — Syntax that short-circuits property access to `undefined` if the left-hand side is `null` or `undefined`, instead of throwing a TypeError.

---

## Going Deeper

The natural next question after "what are these values" is "how does JavaScript compare and convert between them?" The `==` operator and truthiness checks are built on a coercion algorithm that processes the exact types you learned here. Every surprising comparison — `0 == ""`, `null == undefined`, `[] == false` — has a mechanical explanation rooted in the type system this lesson established.

**L02 — Coercion, Truthiness, and Equality** picks up here: it takes the seven primitives and two value categories you now know, runs them through the Abstract Equality Comparison algorithm, and turns every mocked JavaScript comparison into a predictable result you can derive rather than memorize.

Before moving on, confirm you can do all of the following without looking at notes:

- [ ] List all seven primitive types from memory
- [ ] State what `typeof null` returns and why it is wrong
- [ ] State what `typeof NaN` returns and how to actually detect NaN
- [ ] Explain why `typeof []` is not useful for detecting arrays
- [ ] Explain why `{} === {}` is `false`
- [ ] Write `classifyValue` from scratch and have it pass all the test cases above

---

## Check yourself

1. Name the seven primitive types. Which one does `typeof` misreport, what does it report, and why?
2. What is the difference between `isNaN("hello")` and `Number.isNaN("hello")`, and which should you use?
3. A function receives an object and reassigns its parameter: `function f(obj) { obj = { x: 1 } }`. Does the caller's object change? What if the function had instead done `obj.x = 1`?
4. Why does `typeof` alone fail to distinguish an array from a plain object, and what is the correct array check?
5. What does `new String("hi") === "hi"` evaluate to, and why is `new` with primitive constructors a trap?

<details><summary>Answers</summary>

1. `string`, `number`, `boolean`, `undefined`, `null`, `symbol`, `bigint`. `typeof null` reports `"object"` — a permanent bug from the original tagged-pointer implementation, where null's all-zero representation matched the object type tag. Check null with `x === null`.
2. `isNaN` coerces first, so `isNaN("hello")` is `true` (because `Number("hello")` is NaN). `Number.isNaN` returns `true` only for the actual `NaN` value, so `Number.isNaN("hello")` is `false`. Use `Number.isNaN`.
3. Reassigning the parameter does nothing to the caller — the reference itself was passed by value, so `obj` just points somewhere new locally. `obj.x = 1` *would* mutate the caller's object, because both references point to the same heap address.
4. Arrays are objects, so `typeof [] === "object"` — the same as `{}`, `new Date()`, etc. Use `Array.isArray(x)`, which also works across iframe/realm boundaries where `instanceof Array` fails.
5. `false`. `new String("hi")` creates a wrapper *object*; `===` between an object and a primitive is false. Wrapper objects also break `typeof` (it reports `"object"`) and truthiness (`new Boolean(false)` is truthy). Never use `new` with `String`/`Number`/`Boolean`.

</details>

## TL;DR

- Every JavaScript value is either a **primitive** (copied by value: `string`, `number`, `boolean`, `undefined`, `null`, `symbol`, `bigint`) or an **object** (copied by reference).
- `typeof` returns one of eight strings and is reliable for every primitive **except `null`**, which returns `"object"` — a permanent historical bug. Check null with `x === null`, always first.
- `typeof NaN === "number"`; detect NaN with `Number.isNaN()`, never the coercing global `isNaN()`.
- All non-function objects — arrays, dates, regexes, Maps, Sets — report `"object"`. Use `Array.isArray()` for arrays; `instanceof` or `Object.prototype.toString.call(x)` for the rest.
- Functions (including arrows and classes) report `"function"`.
- Autoboxing lets primitives borrow methods (`"hi".toUpperCase()`); never create wrappers yourself with `new String/Number/Boolean`.
- Objects compare by address: `({x:1}) === ({x:1})` is `false`; there is no built-in deep equality.
- References are passed **by value**: mutating a parameter's properties affects the caller; reassigning the parameter does not.
- Classification order: `null` check → `typeof` → `Array.isArray` → `instanceof` → fall back to `"object"` — that is `classifyValue`.
