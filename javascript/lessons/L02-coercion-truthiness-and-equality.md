# L02 — Coercion, Truthiness, and Equality
> **Predict, don't memorize**: every surprising JavaScript comparison follows a deterministic algorithm you can trace step by step.

**Tier:** Beginner  ·  **Lesson handle:** Produce an annotated equality table for a dozen famously confusing comparisons, explaining each via the spec's coercion steps, plus a rule for when `==` is genuinely safe to use.

---

## Intuition

Imagine a very eager translator at a meeting between two people who speak different languages. When one person says "three" and the other writes the numeral `3`, the translator decides on your behalf that these are the same thing and quietly converts one before the comparison happens. Sometimes the translation is sensible. Sometimes it produces something absurd because the translator follows a rigid rulebook, not common sense.

JavaScript's `==` operator is that translator. It does not refuse to compare mismatched types — it converts one or both values using a specific, published algorithm, then compares the results. The conversions are not random. They are mechanical steps defined in the ECMAScript specification. Once you know the rulebook, every result becomes predictable.

`===` is a different person at that meeting: a strict referee who immediately rules "not equal" the moment the two values have different types, without attempting any translation at all.

The most important insight of this rung: **the spec's coercion steps are short, deterministic, and learnable**. You do not need to memorize trivia. You need to internalize four or five conversion rules and one comparison algorithm, and the trivia falls out automatically.

---

## What's actually happening

### The primitive types and their conversions

JavaScript has six primitive types: `number`, `string`, `boolean`, `bigint`, `symbol`, and `undefined`/`null` (the latter two each having only one value). When the engine needs to convert between them it uses a small set of internal operations. The spec names them with capital letters; we will use those names throughout.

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

Every value not on that list is truthy. This includes `"0"`, `"false"`, `[]`, `{}`, and `new Boolean(false)`. The list is the entire specification of ToBoolean. There are no edge cases beyond these eight.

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

**ToPrimitive** converts an object to a primitive. It calls the object's `[Symbol.toPrimitive]` method if present; otherwise it tries `valueOf()` and then `toString()` in that order (for numeric hint) or `toString()` then `valueOf()` (for string hint). Plain objects return `"[object Object]"` from `toString()` and themselves from `valueOf()`, so ToPrimitive on a plain object produces `"[object Object]"`. Arrays return their contents joined by commas: `[1,2]` → `"1,2"`, `[]` → `""`.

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

"Retry" means feed the result back through step 1 from the top. The algorithm is recursive (via tail calls), but never infinite — every retry converts at least one side closer to a primitive.

### Strict Equality (`===`)

Strict equality does not coerce. The rules:
- Different types → `false`, always.
- `NaN === NaN` → `false` (this is the one "weird" rule — NaN is not equal to itself by spec design, matching IEEE 754).
- `-0 === +0` → `true` (strict equality cannot distinguish signed zeros).
- Otherwise: same type, same value → `true`.

### `Object.is`

`Object.is(a, b)` is strict equality with two patches:
- `Object.is(NaN, NaN)` → `true`
- `Object.is(-0, +0)` → `false`

It is the correct tool when you need to know "are these the *exact same* value including sign and NaN identity." `Array.prototype.includes` and `Map`/`Set` key lookup use `Object.is` semantics internally (called SameValueZero, which treats `-0` and `+0` as equal but still handles NaN correctly).

### The `+` operator's dual personality

`+` is overloaded: it is both numeric addition and string concatenation. The rule:

1. Call ToPrimitive on both operands (with no hint, so valueOf is tried first).
2. If either result is a string, convert the other to a string and concatenate.
3. Otherwise, convert both to numbers and add.

This is why `1 + "2"` → `"12"` (string wins) but `1 - "2"` → `-1` (subtraction has no string mode, so ToNumber runs on both sides).

### Nullish (`??`) vs. logical-OR (`||`) defaults

Both are used to supply fallback values, but they test different things:

- `a || b` returns `b` when `a` is *falsy*. This swallows `0`, `""`, and `false` as well as `null`/`undefined`.
- `a ?? b` returns `b` only when `a` is `null` or `undefined`. It preserves `0`, `""`, and `false`.

```js
const count = userInput || 10;   // Bug: count is 10 when userInput is 0
const count = userInput ?? 10;   // Correct: count is 10 only when userInput is null/undefined
```

Prefer `??` whenever you are supplying a default for a value that might legitimately be `0`, `""`, or `false`.

---

## The workflow (copy this)

Use this process any time you encounter a `==` comparison you cannot immediately evaluate in your head:

1. **Write down both sides with their types.** `[] == ![]` → left is object (`[]`), right is... what? Evaluate the right side first: `![]`. `ToBoolean([])` — is `[]` on the falsy list? No. So `![]` → `!true` → `false`. Now you have `[] == false`.

2. **Apply the algorithm step by step.**
   - Types differ (object vs. boolean). Go to step 4: convert the boolean to a number. `ToNumber(false)` → `0`. Now you have `[] == 0`.
   - Types differ (object vs. number). Go to step 5: convert the object with ToPrimitive. `ToPrimitive([])` → `[].toString()` → `""`. Now you have `"" == 0`.
   - Types differ (string vs. number). Go to step 3: convert the string to a number. `ToNumber("")` → `0`. Now you have `0 == 0`.
   - Types match (number vs. number). Strict comparison: `0 === 0` → `true`.

3. **Verify against your intuition.** Does the result surprise you? If yes, write it in your table with the chain of steps. Seeing the chain kills the surprise permanently.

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
  // Returns true when == and === would give the same result,
  // meaning == introduces no surprise coercions here.
  if (x === null || x === undefined) return true;   // null/undefined only == each other
  if (typeof x === typeof y) return true;            // same type: no coercion happens
  return false;                                      // mixed types: coercion will run
}
```

This function captures the narrow cases where `==` is genuinely safe:
- Comparing against `null` or `undefined` intentionally (the idiomatic null-check `x == null` catches both `null` and `undefined` in one expression).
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

**ToBoolean** — Internal spec operation that converts any value to a boolean via the falsy whitelist. Not the same as `!!` or `Boolean()` in behavior (they produce the same result, but ToBoolean is the name of the spec's operation).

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
