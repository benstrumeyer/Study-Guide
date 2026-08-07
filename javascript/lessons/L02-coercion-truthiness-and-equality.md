# L02 — Coercion, Truthiness, and Equality
> **Predict, don't memorize**: every surprising JavaScript comparison follows a deterministic algorithm you can trace step by step.

**Tier:** Beginner  ·  **Lesson handle:** Produce an annotated equality table for a dozen famously confusing comparisons, explaining each via the spec's coercion steps, plus a rule for when `==` is genuinely safe to use.

---

## Intuition

Imagine an eager translator at a meeting. When one person says "three" and the other writes the numeral `3`, the translator quietly converts one before the comparison happens — following a rigid rulebook, not common sense. Sometimes the translation is sensible; sometimes it's absurd.

JavaScript's `==` operator is that translator. It does not refuse to compare mismatched types — it converts one or both values using a specific, published algorithm in the ECMAScript specification, then compares the results. `===` is a strict referee instead: it rules "not equal" the moment the two values have different types, with no translation at all.

The most important insight of this rung: **the spec's coercion steps are short, deterministic, and learnable**. Internalize four or five conversion rules and one comparison algorithm, and the trivia falls out automatically.

---

## What's actually happening

### The primitive types and their conversions

JavaScript has seven primitive types: `string`, `number`, `bigint`, `boolean`, `symbol`, `undefined`, and `null` (the last two each have exactly one value). When the engine needs to convert between them it uses a small set of internal operations. The spec names them with capital letters; we will use those names throughout.

**ToBoolean** converts any value to a boolean. The rule is a whitelist of exactly eight *falsy* values — everything else is truthy:

| Falsy values |
|---|
| `false` |
| `0` |
| `-0` |
| `0n` (BigInt zero) |
| `""` (empty string) |
| `null` |
| `undefined` |
| `NaN` |

Every value not on that list is truthy — including `"0"`, `"false"`, `[]`, `{}`, and `new Boolean(false)`. The list is the entire specification of ToBoolean; there are no other edge cases.

> **Common misconception:** "`[] == false` is `true`, so `[]` must be falsy." No — `[]` is truthy (`if ([])` runs its branch). `==` never uses ToBoolean; it coerces through numbers and strings, which is a completely separate path from truthiness.

**ToNumber** converts a value to a number:

- `true` → `1`, `false` → `0`
- `null` → `0`
- `undefined` → `NaN`
- A string is parsed as a numeric literal after stripping leading/trailing whitespace. `""` → `0`. `"  3 "` → `3`. `"hello"` → `NaN`. `"0x1F"` → `31` (hex). `"1_000"` → `NaN` (numeric separators are not parsed here).
- An object triggers `ToPrimitive` first (see below).

**ToString** converts a value to a string:

- `null` → `"null"`, `undefined` → `"undefined"`
- `true` → `"true"`, `false` → `"false"`
- Numbers convert to their decimal representation with a few special forms: `0` → `"0"`, `-0` → `"0"` (note: `-0` loses its sign), `Infinity` → `"Infinity"`, `NaN` → `"NaN"`.
- An object triggers `ToPrimitive` first.

**ToPrimitive** converts an object to a primitive. It calls the object's `[Symbol.toPrimitive]` method if present; otherwise it tries `valueOf()` then `toString()` (numeric hint) or `toString()` then `valueOf()` (string hint). Plain objects return themselves from `valueOf()` and `"[object Object]"` from `toString()`, so ToPrimitive on a plain object produces `"[object Object]"`. Arrays return their contents joined by commas: `[1,2]` → `"1,2"`, `[]` → `""`.

### The Abstract Equality Comparison (`==`)

The full algorithm from the spec is roughly this (simplified slightly for readability):

```
AbstractEqualityComparison(x, y):
  1. If Type(x) === Type(y): use strict equality (===), return.
  2. If x is null and y is undefined (or vice versa): return true.
  3. If one is a number and the other is a string: convert the string to a number, retry.
  4. If one is a boolean: convert the boolean to a number, retry.
  5. If one is an object and the other is string/number/symbol: convert the object with ToPrimitive, retry.
  6. Otherwise: return false.
```

"Retry" means feed the result back through step 1 from the top. The algorithm loops, but never forever — every retry converts at least one side closer to a matching primitive.

```mermaid
flowchart TD
    A["x == y"] --> B{Same type?}
    B -- yes --> C["Return === result"]
    B -- no --> D{"null vs undefined?"}
    D -- yes --> E[true]
    D -- no --> F{"number vs string?"}
    F -- yes --> G["ToNumber(the string)"]
    F -- no --> H{"Either side a boolean?"}
    H -- yes --> I["ToNumber(the boolean)"]
    H -- no --> J{"object vs primitive?"}
    J -- yes --> K["ToPrimitive(the object)"]
    J -- no --> L[false]
    G --> B
    I --> B
    K --> B
```

**Takeaway: `==` is a loop — convert one side, re-enter at the top, and repeat until the types match or a terminal rule fires.**

### Strict Equality (`===`)

Strict equality does not coerce. The rules:
- Different types → `false`, always.
- `NaN === NaN` → `false` (the one "weird" rule — NaN is not equal to itself, matching IEEE 754).
- `-0 === +0` → `true` (strict equality cannot distinguish signed zeros).
- Otherwise: same type, same value → `true`.

### `Object.is`

`Object.is(a, b)` is strict equality with two patches:
- `Object.is(NaN, NaN)` → `true`
- `Object.is(-0, +0)` → `false`

It is the correct tool when you need to know "are these the *exact same* value, including sign and NaN identity." A close cousin, **SameValueZero**, handles NaN like `Object.is` but treats `-0` and `+0` as equal; it is what `Array.prototype.includes` and `Map`/`Set` key lookup use internally.

### The `+` operator's dual personality

`+` is overloaded: numeric addition and string concatenation. The rule:

1. Call ToPrimitive on both operands (with no hint, so valueOf is tried first).
2. If either result is a string, convert the other to a string and concatenate.
3. Otherwise, convert both to numbers and add.

This is why `1 + "2"` → `"12"` (string wins) but `1 - "2"` → `-1` (subtraction has no string mode, so ToNumber runs on both sides).

### Nullish (`??`) vs. logical-OR (`||`) defaults

Both supply fallback values, but they test different things:

- `a || b` returns `b` when `a` is *falsy*. This swallows `0`, `""`, and `false` as well as `null`/`undefined`.
- `a ?? b` returns `b` only when `a` is `null` or `undefined`. It preserves `0`, `""`, and `false`.

```js
const count = userInput || 10;   // Bug: count is 10 when userInput is 0
const count = userInput ?? 10;   // Correct: count is 10 only when userInput is null/undefined
```

Prefer `??` whenever the value might legitimately be `0`, `""`, or `false`.

```mermaid
flowchart TD
    S["Comparing or defaulting?"] --> Q1{"Checking for<br/>null OR undefined?"}
    Q1 -- yes --> NU["x == null"]
    Q1 -- no --> Q2{"NaN identity or<br/>-0 sign matters?"}
    Q2 -- yes --> OI["Object.is(x, y)"]
    Q2 -- no --> Q3{"Supplying a default?"}
    Q3 -- yes --> NC["x ?? fallback"]
    Q3 -- no --> SE["x === y"]
```

**Takeaway: `===` is the default; `== null`, `Object.is`, and `??` each earn their place only for one specific job.**

---

## The workflow (copy this)

Use this process any time you encounter a `==` comparison you cannot immediately evaluate in your head:

1. **Write down both sides with their types.** `[] == ![]` → left is object (`[]`), right is... what? Evaluate the right side first: `![]`. `ToBoolean([])` — is `[]` on the falsy list? No. So `![]` → `!true` → `false`. Now you have `[] == false`.

2. **Apply the algorithm step by step.**
   - Types differ (object vs. boolean). Go to step 4: convert the boolean to a number. `ToNumber(false)` → `0`. Now you have `[] == 0`.
   - Types differ (object vs. number). Go to step 5: convert the object with ToPrimitive. `ToPrimitive([])` → `[].toString()` → `""`. Now you have `"" == 0`.
   - Types differ (string vs. number). Go to step 3: convert the string to a number. `ToNumber("")` → `0`. Now you have `0 == 0`.
   - Types match (number vs. number). Strict comparison: `0 === 0` → `true`.

3. **Verify against your intuition.** If the result surprises you, write it in your table with the chain of steps. Seeing the chain kills the surprise permanently.

4. **Decide whether to use `===` instead.** In almost all production code, the answer is yes. See the pitfalls section for the narrow exceptions.

---

## Produce the artifact

Work through each row in the table below. The "steps" column is partially filled in as a model; complete any that are blank and verify the result in a browser console or Node REPL.

```
┌────────────────────────┬────────┬──────────────────────────────────────────────────────────────────────┐
│ Expression             │ Result │ Coercion chain                                                       │
├────────────────────────┼────────┼──────────────────────────────────────────────────────────────────────┤
│ [] == ![]              │ true   │ ![] → false (ToBoolean([]) is true, negated)                         │
│                        │        │ [] == false → step4: false→0 → [] == 0                               │
│                        │        │ step5: ToPrimitive([])→"" → "" == 0                                  │
│                        │        │ step3: ToNumber("")→0 → 0 == 0 → true                                │
├────────────────────────┼────────┼──────────────────────────────────────────────────────────────────────┤
│ "" == 0                │ true   │ step3: ToNumber("")→0 → 0 == 0 → true                                │
├────────────────────────┼────────┼──────────────────────────────────────────────────────────────────────┤
│ null == undefined      │ true   │ step2: the spec explicitly defines this pair as equal                 │
├────────────────────────┼────────┼──────────────────────────────────────────────────────────────────────┤
│ null == 0              │ false  │ null only == undefined (step2 doesn't apply; step6: false)            │
├────────────────────────┼────────┼──────────────────────────────────────────────────────────────────────┤
│ null == false          │ false  │ same: null is not in any coercion path except step2                   │
├────────────────────────┼────────┼──────────────────────────────────────────────────────────────────────┤
│ NaN === NaN            │ false  │ strict: NaN is not equal to itself (IEEE 754)                         │
├────────────────────────┼────────┼──────────────────────────────────────────────────────────────────────┤
│ NaN == NaN             │ false  │ step1: same type (number), falls to ===, same result                  │
├────────────────────────┼────────┼──────────────────────────────────────────────────────────────────────┤
│ -0 === +0              │ true   │ strict cannot distinguish signed zeros                                 │
├────────────────────────┼────────┼──────────────────────────────────────────────────────────────────────┤
│ Object.is(-0, +0)      │ false  │ Object.is patches === to distinguish signed zeros                     │
├────────────────────────┼────────┼──────────────────────────────────────────────────────────────────────┤
│ false == ""            │ true   │ step4: false→0 → 0 == ""                                              │
│                        │        │ step3: ToNumber("")→0 → 0 == 0 → true                                 │
├────────────────────────┼────────┼──────────────────────────────────────────────────────────────────────┤
│ false == "0"           │ true   │ step4: false→0 → 0 == "0"                                             │
│                        │        │ step3: ToNumber("0")→0 → 0 == 0 → true                                │
├────────────────────────┼────────┼──────────────────────────────────────────────────────────────────────┤
│ "" == "0"              │ false  │ step1: both strings → === → "" !== "0" → false                        │
├────────────────────────┼────────┼──────────────────────────────────────────────────────────────────────┤
│ [0] == 0               │ true   │ step5: ToPrimitive([0])→[0].toString()→"0" → "0" == 0                 │
│                        │        │ step3: ToNumber("0")→0 → 0 == 0 → true                                │
├────────────────────────┼────────┼──────────────────────────────────────────────────────────────────────┤
│ [1,2] == "1,2"         │ true   │ step5: ToPrimitive([1,2])→"1,2" → "1,2" == "1,2" → true              │
├────────────────────────┼────────┼──────────────────────────────────────────────────────────────────────┤
│ {} == "[object Object]"│ true   │ step5: ToPrimitive({})→"[object Object]" → strings match → true      │
└────────────────────────┴────────┴──────────────────────────────────────────────────────────────────────┘
```

**Your extension task:** add four more rows using values you encounter in your own code. For each, write the full chain before confirming in the REPL.

After the table, write the following function from memory and annotate each line:

```js
function isSafe(x, y) {
  // Returns true when == carries no surprise coercions here:
  // either you're doing the intentional null/undefined check,
  // or the types match so == behaves exactly like ===.
  if (x === null || x === undefined) return true;   // idiomatic nullish check territory
  if (typeof x === typeof y) return true;            // same type: no coercion happens
  return false;                                      // mixed types: coercion will run
}
```

This captures the narrow cases where `==` is genuinely safe:
- Comparing against `null` or `undefined` intentionally (the idiomatic null-check `x == null` catches both in one expression).
- Comparing values of the same type (type match means `==` falls through to `===` immediately).

---

## Pitfalls

### Pitfall 1: Assuming `==` and `===` are close enough most of the time

**The mistake:**
```js
if (userAge == "18") { ... }   // Works today, breaks when userAge becomes null
```
When `userAge` is `null`, `null == "18"` is `false` (correctly), but `null == 0` is also `false` even though `ToNumber(null)` is `0`. The unpredictability compounds as the codebase grows.

**The fix:** Use `===` by default. Reserve `==` for the one idiomatic case: `x == null` to check for both null and undefined simultaneously.

```js
// Idiomatic and safe:
if (value == null) {
  // value is null or undefined
}

// All other comparisons: use ===
if (userAge === 18) { ... }
```

### Pitfall 2: Using `||` for default values on numeric or boolean data

**The mistake:**
```js
function setVolume(level) {
  const vol = level || 50;   // Intended: default to 50 if not provided
  audio.volume = vol;
}
setVolume(0);   // vol is 50, not 0 — bug!
```
`0` is falsy. `||` cannot distinguish "not provided" from "provided as zero."

**The fix:** Use `??` when the default should only apply to `null`/`undefined`:
```js
const vol = level ?? 50;   // 0 is preserved; only null/undefined triggers the default
```

### Pitfall 3: Using `typeof x === "null"` or similar

**The mistake:**
```js
if (typeof x === "null") { ... }   // Never true: typeof null is "object"
```
`typeof null === "object"` is a historical bug in JavaScript that cannot be fixed without breaking the web. It has been in every version of the language.

**The fix:**
```js
if (x === null) { ... }            // Explicit identity check
if (x == null) { ... }             // Catches both null and undefined
```

### Pitfall 4: Testing for NaN with `===`

**The mistake:**
```js
if (result === NaN) { ... }   // Always false — NaN !== NaN
```

**The fix:** Use `Number.isNaN()` (not the older `isNaN()`, which coerces its argument first):
```js
Number.isNaN(NaN)          // true
Number.isNaN("hello")      // false (no coercion)
isNaN("hello")             // true (coerces "hello" to NaN first — often not what you want)
```
Or use `Object.is(result, NaN)`.

### Pitfall 5: Assuming ToBoolean follows ToNumber

**The mistake:**
```js
// "If ToNumber('') is 0, and ToBoolean(0) is false,
//  then ToBoolean('') must go through 0 first."
```
Wrong. ToBoolean is a direct lookup against the falsy list — it does not convert to a number first. `""` is directly on the falsy list. `"0"` is not on the list, so it is truthy even though `ToNumber("0")` is `0`, which is falsy. These are independent operations.

```js
Boolean("")    // false — empty string is on the falsy list
Boolean("0")   // true  — non-empty string, not on the list
Number("")     // 0
Number("0")    // 0
Boolean(Number(""))   // false — but this is NOT how if("") works
```

### Pitfall 6: Forgetting that `+` prefers strings, `-` does not

**The mistake:**
```js
const a = "3";
const b = 2;
console.log(a + b);   // "32" — string concatenation
console.log(a - b);   // 1   — numeric subtraction
```

**The fix:** When you want numeric addition and one operand might be a string, convert explicitly:
```js
console.log(Number(a) + b);   // 5
console.log(+a + b);          // 5  — unary + coerces to number
```

---

## Terms used

**Abstract Equality Comparison** — The algorithm the spec uses for `==`. Allows type coercion before comparing. Defined as a recursive procedure that retries after conversion.

**Strict Equality** — The algorithm for `===`. No type coercion; different types are always unequal. Has two quirks: `NaN !== NaN` and `-0 === +0`.

**Object.is** — A function that performs "Same Value" comparison: like `===` but `NaN` equals `NaN` and `-0` does not equal `+0`.

**SameValueZero** — The comparison used by `Array.prototype.includes` and `Map`/`Set` keys: like `Object.is` for NaN, but `-0` and `+0` are equal.

**ToBoolean** — Internal spec operation that converts any value to a boolean via the falsy whitelist. `!!x` and `Boolean(x)` produce the same result; ToBoolean is the spec's name for the operation.

**ToNumber** — Internal spec operation that converts any value to a number. Key conversions: `null` → `0`, `undefined` → `NaN`, `""` → `0`, non-numeric strings → `NaN`.

**ToString** — Internal spec operation that converts any value to a string. Note: `-0` converts to `"0"`, losing sign.

**ToPrimitive** — Internal spec operation that converts an object to a primitive by calling `[Symbol.toPrimitive]`, then `valueOf()`, then `toString()`, depending on the hint.

**Falsy** — A value for which ToBoolean returns `false`. The complete list: `false`, `0`, `-0`, `0n`, `""`, `null`, `undefined`, `NaN`.

**Truthy** — Any value not in the falsy list.

**Nullish** — A value that is either `null` or `undefined`. The `??` operator (nullish coalescing) tests for nullishness, not falsiness.

**Nullish coalescing (`??`)** — Returns the right operand only when the left operand is `null` or `undefined`. Preserves `0`, `""`, and `false` as legitimate values.

**Logical OR (`||`)** — Returns the right operand when the left operand is falsy. Often misused as a default-value operator when the left value could legitimately be `0` or `""`.

**Coercion** — Automatic type conversion performed by the engine without an explicit cast from the programmer. Can be implicit (triggered by an operator) or explicit (triggered by calling `Number()`, `String()`, `Boolean()`).

**IEEE 754** — The floating-point standard that JavaScript's number type implements. The source of behaviors like `NaN !== NaN` and `-0`.

---

## Going deeper

**To solidify this rung:** read the ECMAScript specification section on Abstract Equality Comparison directly. It is shorter than you expect — a single page of numbered steps. Tracing a few examples against the actual spec text transforms your understanding from "I read about this" to "I can derive it."

**What to study next:** Now that you know where names live (values) and how they interact (coercion), rung 3 asks where *identifiers* live and when they become accessible. Scope, hoisting, and the Temporal Dead Zone explain why a `var` declaration in the middle of a function can be read at the top (as `undefined`) but a `let` in the same position throws a `ReferenceError` — and why that distinction matters every time you write a loop.

---

## Check yourself

1. List all eight falsy values from memory. Is `"false"` on the list? Is `[]`?
2. Trace `[0] == false` step by step through the abstract equality algorithm. What is the result?
3. Why is `null == 0` false even though `ToNumber(null)` is `0`?
4. Your function receives a volume `level` that may be `0` or may be missing. Which operator do you use to default it to `50`, and why not the other one?
5. What does `Object.is` change relative to `===`, and which built-ins use SameValueZero instead?

<details><summary>Answers</summary>

1. `false`, `0`, `-0`, `0n`, `""`, `null`, `undefined`, `NaN`. `"false"` and `[]` are NOT on the list — both are truthy.
2. `true`. Step 4: `false` → `0`, giving `[0] == 0`. Step 5: `ToPrimitive([0])` → `"0"`, giving `"0" == 0`. Step 3: `ToNumber("0")` → `0`, giving `0 == 0` → `true`.
3. The algorithm never applies ToNumber to `null`. `null` matches only step 2 (`null == undefined`); against anything else it falls to step 6 and returns `false`.
4. Use `??` (`level ?? 50`). `||` treats `0` as falsy and would replace a legitimate volume of `0` with `50`.
5. `Object.is` makes `NaN` equal itself and distinguishes `-0` from `+0`. `Array.prototype.includes` and `Map`/`Set` key lookup use SameValueZero: NaN equals NaN, but `-0` equals `+0`.

</details>

---

## TL;DR

- **Truthiness is a whitelist:** exactly eight falsy values (`false`, `0`, `-0`, `0n`, `""`, `null`, `undefined`, `NaN`); everything else — including `"0"`, `"false"`, `[]`, `{}` — is truthy.
- **`==` is deterministic, not random:** same types → `===`; `null`/`undefined` pair → true; string vs number → ToNumber the string; boolean anywhere → ToNumber it; object vs primitive → ToPrimitive; then loop.
- **`===` never coerces**; its only quirks are `NaN !== NaN` and `-0 === +0`.
- **`Object.is`** patches both quirks; `includes` and `Map`/`Set` use SameValueZero (NaN matches, zeros equal).
- **`+` prefers strings** (either side a string → concatenation); `-`, `*`, `/` always go numeric.
- **`||` swallows all falsy values; `??` only `null`/`undefined`** — use `??` for defaults on data that can be `0`, `""`, or `false`.
- **`typeof null` is `"object"`** — a permanent historical bug; check with `x === null` or `x == null`.
- **Check NaN with `Number.isNaN()`**, never `=== NaN`, and avoid global `isNaN()` (it coerces first).
- **Rule for `==`:** use `===` everywhere except the one idiom `x == null` (catches null and undefined together).
