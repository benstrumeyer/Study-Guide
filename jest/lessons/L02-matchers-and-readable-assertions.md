# Matchers and Readable Assertions

> **The right matcher is a failure message, not a boolean**: every matcher you choose is a bet on how clearly Jest will explain the breakage when the code is wrong.

**Tier:** Beginner  ·  **Lesson handle:** Take a suite full of `toBe(true)` assertions and rewrite each to the most specific matcher, then deliberately break the code to confirm every failure message now reads like a sentence a teammate could debug from.

---

## Intuition

Imagine you hire a code reviewer who has exactly one feedback mode: thumbs up or thumbs down. No explanation, no diff, no line number. The PR failed — good luck figuring out why.

That is what `expect(someCheck).toBe(true)` does to your test suite. Jest runs the assertion, the value is `false`, and it prints something like:

```
Expected: true
Received: false
```

That is the thumbs-down reviewer. Zero useful information.

Now imagine the reviewer says: "The array you returned has 3 elements, but I expected 5. The values at index 2 and 3 are missing." That is what `toHaveLength(5)` or `toEqual([...])` prints. The failure message *is the diagnosis*. You read it once, you know what to fix, you move on.

This is the whole point of Jest's matcher library. Every matcher encodes *what kind of thing* you are asserting, and because Jest knows what kind of thing it is, it can render a diff that matches that shape. Equality assertions get object diffs. Length assertions show the actual length. Regex assertions show the string that did not match.

The skill this lesson builds is the habit of reaching for the *most specific* matcher rather than the most generic one. Not because specificity is a style preference — because specificity is what makes your test suite debuggable at 2 am when the CI is red and you need to know what broke in thirty seconds.

---

## What's actually happening

### How Jest matchers work under the hood

When you write `expect(value)`, Jest wraps `value` in an object called an **expectation**. The expectation has no knowledge of what check you want yet — it is just a carrier.

When you chain `.toBe(expected)` (or any other matcher), Jest calls a function that receives both the actual value (from `expect`) and the expected value (from the matcher call). That function:

1. Evaluates the pass/fail condition.
2. Returns two things: a boolean (`pass`) and a `message` function that generates the failure string.

If `pass` is `false` (or `true` when `.not` is in the chain), Jest calls `message()` and throws an error with that string. That error is what you see in the terminal.

This means the failure message is not an afterthought — every matcher author had to write it explicitly. The reason `toBe(true)` gives you a useless message is that the only truthful thing it can say is "I expected `true` and got `false`." The reason `toHaveLength(5)` gives you a useful message is that it knows to print the actual length alongside the expected length.

### The three equality matchers and why they are different

This is the area that trips up the most beginners, so it deserves a precise explanation.

**`toBe`** uses JavaScript's `Object.is()` comparison. `Object.is` is like `===` with two edge-case fixes: `Object.is(NaN, NaN)` is `true` (unlike `===`), and `Object.is(-0, +0)` is `false` (unlike `===`). The critical point: `Object.is` compares *references* for objects and arrays, not contents.

```js
const a = { x: 1 };
const b = { x: 1 };

expect(a).toBe(a);  // passes — same reference
expect(a).toBe(b);  // FAILS — different references, even though contents match
```

Use `toBe` for primitives: numbers, strings, booleans, `null`, `undefined`. Never use it to compare objects or arrays unless you literally want to assert that two variables point to the same object in memory.

**`toEqual`** performs a *deep equality* check. It recursively walks both values and compares each field. Crucially, `toEqual` ignores `undefined` properties in objects and ignores `undefined` items in arrays (sparse arrays).

```js
expect({ a: 1, b: undefined }).toEqual({ a: 1 });  // PASSES — undefined is ignored
expect([1, , 3]).toEqual([1, undefined, 3]);         // PASSES — sparse holes ignored
```

**`toStrictEqual`** performs the same deep walk but *does not* ignore `undefined`. It also checks that the objects have the same prototype (so a plain object and a class instance with identical fields are not equal). This is almost always what you want when asserting on data structures.

```js
expect({ a: 1, b: undefined }).toStrictEqual({ a: 1 });  // FAILS — b is present but undefined
expect([1, , 3]).toStrictEqual([1, undefined, 3]);         // FAILS — sparse hole vs explicit undefined
```

The practical rule: use `toBe` for primitives, use `toStrictEqual` for objects and arrays (it is the stricter, safer default), and reach for `toEqual` only when you have a specific reason to be lenient about `undefined`.

### The `.not` modifier

Every matcher can be negated by inserting `.not` between the expectation and the matcher:

```js
expect(result).not.toBeNull();
expect(items).not.toHaveLength(0);
expect(name).not.toMatch(/^admin/);
```

`.not` flips the `pass` boolean and swaps which `message` function is used (matchers provide separate messages for the positive and negative cases). Use `.not` liberally — it is often the most expressive way to assert that a guard or validation worked.

---

## The matcher families

### Equality

| Matcher | Use for |
|---|---|
| `toBe(value)` | Primitives; same-reference checks |
| `toEqual(value)` | Deep equality, lenient about `undefined` |
| `toStrictEqual(value)` | Deep equality, strict about `undefined` and prototype |

```js
// Primitives
expect(add(2, 3)).toBe(5);
expect(getGreeting()).toBe('Hello, world');

// Objects and arrays — use toStrictEqual by default
expect(parseConfig('{}'))
  .toStrictEqual({ host: 'localhost', port: 3000 });

expect(getIds([a, b, c])).toStrictEqual([1, 2, 3]);
```

### Truthiness

These matchers exist because JavaScript has six falsy values (`false`, `0`, `''`, `null`, `undefined`, `NaN`) and treating them as interchangeable is usually a bug.

| Matcher | Passes when actual is… |
|---|---|
| `toBeTruthy()` | Any truthy value |
| `toBeFalsy()` | Any falsy value |
| `toBeNull()` | Exactly `null` |
| `toBeUndefined()` | Exactly `undefined` |
| `toBeDefined()` | Anything except `undefined` |

```js
// Bad — hides what the actual value is
expect(getUser(99)).toBeFalsy();

// Good — the failure message now prints the actual returned value
expect(getUser(99)).toBeNull();

// Asserting optional fields exist
expect(response.headers['content-type']).toBeDefined();
```

The failure message difference between `toBeFalsy()` and `toBeNull()` is dramatic. `toBeFalsy` failing tells you the value was truthy — fine. `toBeNull` failing tells you exactly what the non-null value was. Every time you use a specific truthiness matcher, you are writing down what *shape* of falsy/truthy you expect.

### Numbers

| Matcher | Use for |
|---|---|
| `toBeGreaterThan(n)` | Strict greater-than |
| `toBeGreaterThanOrEqual(n)` | Greater-than or equal |
| `toBeLessThan(n)` | Strict less-than |
| `toBeLessThanOrEqual(n)` | Less-than or equal |
| `toBeCloseTo(n, digits?)` | Floating-point near-equality |

The floating-point one deserves an example. Do not do this:

```js
expect(0.1 + 0.2).toBe(0.3);   // FAILS — floating-point representation
```

Do this instead:

```js
expect(0.1 + 0.2).toBeCloseTo(0.3, 5);  // passes — checks to 5 decimal places
```

`toBeCloseTo` checks that the difference between actual and expected is less than `10^(-digits) / 2`. The default for `digits` is `2` (two decimal places). Verify the current docs for exact semantics; the key point is that floating-point arithmetic is not exact and you need a tolerance-based comparison.

```js
// Testing a score clamp
expect(clampScore(110)).toBeLessThanOrEqual(100);
expect(clampScore(-5)).toBeGreaterThanOrEqual(0);
```

### Strings and regular expressions

| Matcher | Use for |
|---|---|
| `toMatch(string)` | String contains a substring |
| `toMatch(regex)` | String matches a regular expression |

```js
expect(errorMessage).toMatch('not found');
expect(slug).toMatch(/^[a-z0-9-]+$/);
expect(url).toMatch(/^https:\/\//);
```

When the assertion fails, Jest prints the actual string and the pattern you were matching against. This is vastly more useful than `toBe(true)` wrapping `someString.includes('not found')`.

### Collections: arrays and iterables

| Matcher | Use for |
|---|---|
| `toContain(item)` | Array/iterable contains a value (uses `Object.is`) |
| `toContainEqual(item)` | Array contains an item matching deep equality |
| `toHaveLength(n)` | Array, string, or object with `.length` has that length |

```js
const roles = getRolesForUser(admin);

// Primitives in arrays
expect(roles).toContain('admin');

// Object membership
expect(getUsers()).toContainEqual({ id: 1, name: 'Alice' });

// Length
expect(getPaginatedResults(page: 1, perPage: 10)).toHaveLength(10);
```

Note the difference between `toContain` and `toContainEqual`. If you are looking for an object inside an array, `toContain` will fail because it uses reference equality (`Object.is`). You want `toContainEqual`, which does a deep equality walk.

### Objects and nested properties

| Matcher | Use for |
|---|---|
| `toHaveProperty(keyPath, value?)` | Object has a property at the given path, optionally with a specific value |

The key path can be a dot-delimited string or an array of keys for deeply nested structures:

```js
const response = {
  status: 200,
  body: {
    user: { id: 42, name: 'Alice' }
  }
};

expect(response).toHaveProperty('status', 200);
expect(response).toHaveProperty('body.user.name', 'Alice');
expect(response).toHaveProperty(['body', 'user', 'id'], 42);

// Just checking existence, no value assertion
expect(response).toHaveProperty('body.user');
```

The failure message names the full key path and shows you what value was actually there (or that the key didn't exist at all). This is dramatically more useful than manually drilling into the object with `toBe`.

### Exceptions

When you want to assert that a function *throws*, you must wrap the call in an arrow function. Jest needs to *call* the function itself so it can catch what gets thrown.

| Matcher | Use for |
|---|---|
| `toThrow()` | Function throws anything |
| `toThrow(string)` | Error message contains the string |
| `toThrow(regex)` | Error message matches the regex |
| `toThrow(ErrorClass)` | Function throws an instance of that class |

```js
// WRONG — Jest evaluates divide(1, 0) before toThrow can catch it
expect(divide(1, 0)).toThrow();

// CORRECT — wrap in arrow function
expect(() => divide(1, 0)).toThrow();
expect(() => divide(1, 0)).toThrow('Division by zero');
expect(() => divide(1, 0)).toThrow(/division/i);
expect(() => divide(1, 0)).toThrow(RangeError);
```

The most specific form is to combine class and message:

```js
expect(() => parseJson('}{bad'))
  .toThrow(SyntaxError);
```

If you need to assert on properties of the thrown error beyond the message, catch it manually:

```js
let thrown;
try {
  riskyOperation();
} catch (err) {
  thrown = err;
}
expect(thrown).toBeInstanceOf(AppError);
expect(thrown.code).toBe('AUTH_REQUIRED');
```

---

## The workflow (copy this)

Here is the exact process for upgrading a suite full of weak assertions to specific ones.

**1. Identify every `toBe(true)` and `toBe(false)` in the file.**

```bash
grep -n "toBe(true)\|toBe(false)" src/__tests__/myModule.test.js
```

**2. For each one, read the expression inside `expect(...)` and ask: what *kind* of value am I checking?**

- Is it a primitive number/string/boolean directly? Keep `toBe`.
- Is it a boolean result of `.includes()`, `.has()`, `Array.isArray()`, etc.? Replace with a specific matcher.
- Is it the result of `!== null`, `!== undefined`? Replace with `toBeNull` or `toBeDefined`.

**3. Replace with the most specific matcher from this decision tree:**

```
What does the expression inside expect() return?
├─ An array, and I'm checking .includes(x)    → toContain(x) or toContainEqual(x)
├─ An array, and I'm checking .length === n   → toHaveLength(n)
├─ An object, and I'm checking .hasOwnProperty → toHaveProperty(key)
├─ A string, and I'm checking .includes(s)    → toMatch(s)
├─ A string, and I'm checking a regex         → toMatch(regex)
├─ null / undefined check                     → toBeNull() / toBeUndefined() / toBeDefined()
├─ A number comparison                        → toBeGreaterThan / toBeLessThan / etc.
└─ An object/array full equality              → toStrictEqual(expected)
```

**4. Run the tests. They should still all pass.**

**5. Deliberately break one piece of code** — change a return value, flip a condition, corrupt a string — and read the failure message. Can a teammate understand what went wrong without opening the source file? If yes, the matcher is doing its job.

**6. Revert the deliberate break.**

**7. Repeat steps 5–6 for each changed assertion.**

---

## Produce the artifact

Start with this file. It has a working implementation and a test suite full of weak assertions. Your job is to rewrite every weak assertion to the most specific matcher.

```js
// mathUtils.js — the code under test
export function add(a, b) { return a + b; }
export function divide(a, b) {
  if (b === 0) throw new RangeError('Division by zero');
  return a / b;
}
export function clamp(value, min, max) {
  return Math.min(Math.max(value, min), max);
}
export function summarize(items) {
  return {
    count: items.length,
    total: items.reduce((s, x) => s + x, 0),
    tags: ['summary', 'generated'],
  };
}
export function findAdmin(users) {
  return users.find(u => u.role === 'admin') ?? null;
}
```

```js
// mathUtils.test.js — START: all assertions are weak
import { add, divide, clamp, summarize, findAdmin } from './mathUtils';

test('add returns correct sum', () => {
  expect(add(2, 3) === 5).toBe(true);
});

test('divide throws on zero', () => {
  expect(() => divide(1, 0)).toBe(true);  // this actually won't even work
});

test('clamp stays in range', () => {
  expect(clamp(200, 0, 100) <= 100).toBe(true);
  expect(clamp(-50, 0, 100) >= 0).toBe(true);
});

test('summarize returns correct shape', () => {
  const result = summarize([10, 20, 30]);
  expect(result.count === 3).toBe(true);
  expect(result.total === 60).toBe(true);
  expect(result.tags.includes('summary')).toBe(true);
  expect(result.tags.length === 2).toBe(true);
});

test('findAdmin returns null when no admin', () => {
  const users = [{ id: 1, role: 'user' }, { id: 2, role: 'user' }];
  expect(findAdmin(users) === null).toBe(true);
});

test('findAdmin returns admin user', () => {
  const users = [{ id: 1, role: 'user' }, { id: 2, role: 'admin' }];
  expect(findAdmin(users) !== null).toBe(true);
  expect(findAdmin(users).role === 'admin').toBe(true);
});
```

**Your target: the rewritten suite**

```js
// mathUtils.test.js — GOAL: specific matchers
import { add, divide, clamp, summarize, findAdmin } from './mathUtils';

test('add returns correct sum', () => {
  expect(add(2, 3)).toBe(5);           // primitive: toBe is correct
});

test('divide throws on zero', () => {
  expect(() => divide(1, 0)).toThrow(RangeError);
  expect(() => divide(1, 0)).toThrow('Division by zero');
});

test('clamp stays in range', () => {
  expect(clamp(200, 0, 100)).toBeLessThanOrEqual(100);
  expect(clamp(-50, 0, 100)).toBeGreaterThanOrEqual(0);
});

test('summarize returns correct shape', () => {
  const result = summarize([10, 20, 30]);
  expect(result).toHaveProperty('count', 3);
  expect(result).toHaveProperty('total', 60);
  expect(result.tags).toContain('summary');
  expect(result.tags).toHaveLength(2);
});

test('findAdmin returns null when no admin', () => {
  const users = [{ id: 1, role: 'user' }, { id: 2, role: 'user' }];
  expect(findAdmin(users)).toBeNull();
});

test('findAdmin returns admin user', () => {
  const users = [{ id: 1, role: 'user' }, { id: 2, role: 'admin' }];
  expect(findAdmin(users)).not.toBeNull();
  expect(findAdmin(users)).toHaveProperty('role', 'admin');
  // or more completely:
  expect(findAdmin(users)).toStrictEqual({ id: 2, role: 'admin' });
});
```

**Now break the code to verify the messages.** In `mathUtils.js`, change:

```js
// Break 1: wrong sum
export function add(a, b) { return a + b + 1; }
```

Old failure: `Expected: true / Received: false`

New failure: `Expected: 5 / Received: 6`

```js
// Break 2: wrong count in summarize
export function summarize(items) {
  return {
    count: items.length + 1,  // bug
    total: items.reduce((s, x) => s + x, 0),
    tags: ['summary', 'generated'],
  };
}
```

Old failure: `Expected: true / Received: false`

New failure (with `toHaveProperty('count', 3)`):
```
Expected the object:
  {"count": 4, "tags": [...], "total": 60}
to have a property:
  "count"
with value:
  3
Received:
  4
```

You can see the entire object, the path you checked, the expected value, and the actual value — all in one failure message. That is what you are aiming for.

---

## Pitfalls

### Pitfall 1: Using `toBe` for objects or arrays

```js
// FAILS — object reference mismatch
expect(parseUser('{"id":1}')).toBe({ id: 1 });

// Fix
expect(parseUser('{"id":1}')).toStrictEqual({ id: 1 });
```

The test seems like it should work, and the failure message ("Received: Object { id: 1 }, Expected: Object { id: 1 }") is confusing because the values look identical. The issue is that `toBe` is comparing memory addresses, not contents. Use `toStrictEqual` whenever the value is an object or array.

### Pitfall 2: `toContain` for objects in arrays

```js
const users = [{ id: 1, name: 'Alice' }, { id: 2, name: 'Bob' }];

// FAILS — toContain uses Object.is (reference equality)
expect(users).toContain({ id: 1, name: 'Alice' });

// Fix — toContainEqual uses deep equality
expect(users).toContainEqual({ id: 1, name: 'Alice' });
```

If the object you are looking for was not pulled out of the array (i.e., it is a fresh object literal), `toContain` will always fail. Only use `toContain` for primitives.

### Pitfall 3: Forgetting the arrow function with `toThrow`

```js
// WRONG — divide(1, 0) is evaluated immediately and throws before Jest can catch it
expect(divide(1, 0)).toThrow();

// CORRECT
expect(() => divide(1, 0)).toThrow();
```

This mistake produces an uncaught error rather than a test failure, which is confusing. If you see an unexpected error during a test that you expected to pass, check whether you forgot the arrow function wrapper.

### Pitfall 4: `toEqual` silently passing for missing `undefined` properties

```js
function getConfig() {
  return { host: 'localhost', timeout: undefined };
}

// PASSES with toEqual — undefined is ignored
expect(getConfig()).toEqual({ host: 'localhost' });

// FAILS with toStrictEqual — undefined property is detected
expect(getConfig()).toStrictEqual({ host: 'localhost' });
```

If your function is supposed to return a specific shape and you want to detect unexpected or missing properties, use `toStrictEqual`. The lenient behavior of `toEqual` is sometimes what you want (ignoring optional fields), but it should be a deliberate choice, not the accidental default.

### Pitfall 5: `.not.toBeDefined()` vs `.toBeUndefined()`

These two are logically equivalent, but `.toBeUndefined()` is more readable — prefer it when you mean exactly that.

```js
// Works but reads awkwardly
expect(result.missingField).not.toBeDefined();

// Clearer
expect(result.missingField).toBeUndefined();
```

### Pitfall 6: Asserting too broadly with `toBeTruthy` / `toBeFalsy`

```js
// Passes for any truthy string — even an error message you didn't expect
expect(getDisplayName(user)).toBeTruthy();

// Better — asserts the actual expected value
expect(getDisplayName(user)).toBe('Alice Smith');
```

`toBeTruthy` is fine when you genuinely only care that *something* exists, not what it is. But if you know what the value should be, say so. A test that passes for the wrong value is worse than no test.

### Pitfall 7: Floating-point equality with `toBe`

```js
// FAILS — 0.30000000000000004 !== 0.3
expect(0.1 + 0.2).toBe(0.3);

// Fix
expect(0.1 + 0.2).toBeCloseTo(0.3);
```

Any time you compute a floating-point result and assert its exact value, use `toBeCloseTo`. The `digits` argument lets you control the precision. Check the current Jest docs for default behavior.

---

## Terms used

**Matcher** — A method chained after `expect(value)` that defines what assertion to run and how to format the failure message. Examples: `toBe`, `toEqual`, `toHaveLength`.

**Expectation** — The object returned by `expect(value)`. It wraps the actual value and provides access to all matchers (and `.not`).

**`Object.is()`** — JavaScript's stricter equality check used by `toBe`. Equivalent to `===` except it handles `NaN === NaN` (true) and `-0 === +0` (false) correctly.

**Deep equality** — A comparison that recursively checks every nested property and element, rather than comparing object references. Used by `toEqual` and `toStrictEqual`.

**`toEqual`** — Deep equality matcher that ignores `undefined` properties and sparse array holes.

**`toStrictEqual`** — Deep equality matcher that treats `undefined` properties as distinct and checks prototype chains. The stricter, safer default for objects and arrays.

**`.not` modifier** — Inserted between the expectation and the matcher to invert the assertion. Every matcher supports it.

**`toContain`** — Checks for array/iterable membership using reference equality (`Object.is`). Use for primitives.

**`toContainEqual`** — Checks for array/iterable membership using deep equality. Use for objects.

**`toHaveProperty(keyPath, value?)`** — Asserts an object has a property at a given key path, optionally with a specific value. Supports dot notation and array-of-keys for nesting.

**`toThrow`** — Asserts that a wrapped function call throws. Requires the call to be wrapped in an arrow function so Jest can catch the error.

**`toBeCloseTo`** — Floating-point near-equality check with configurable decimal precision.

**Failure message** — The human-readable output Jest prints when an assertion fails. The quality of this message is the primary reason to choose one matcher over another.

---

## Going deeper

You now have a vocabulary of matchers that covers the large majority of assertions you will write. The next pressure you will feel is organizing many tests into a coherent file — grouping related tests, sharing setup code, and making sure one test's side effects do not corrupt another test's state.

That is **L03: Structuring Suites and Lifecycle Hooks**. It introduces `describe` blocks for grouping, and `beforeEach` / `afterEach` / `beforeAll` / `afterAll` for fixtures — the tools that turn a flat list of tests into a readable, isolated suite where any test can run alone and still pass.

Before moving on, make sure you can do the following from memory:

- Explain why `toBe` fails for object comparison and which matcher to use instead.
- Name the difference between `toEqual` and `toStrictEqual` in one sentence.
- Write the correct wrapper syntax for `toThrow`.
- Pick the right matcher for: array membership of an object, nested property check, floating-point result, exception type.

If those feel solid, you are ready for L03.
