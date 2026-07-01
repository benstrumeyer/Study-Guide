# Your First Test and the expect() Loop
> **Red, green, done**: a test is just code that calls your code and checks the answer — Jest's job is to find it, run it, and tell you clearly what happened.

**Tier:** Beginner  ·  **Lesson handle:** Write a `sum.test.js` that imports a real function, asserts its output with `expect().toBe()`, runs `jest`, makes it fail on purpose, then makes it pass — and can explain every line of the terminal output.

---

## Intuition

Imagine you work at a bakery and you've just baked a new loaf of bread. Before you put it on the shelf you do a quick check: squeeze it, smell it, slice it, and taste a corner. If it passes all four checks you're confident it's ready. If even one check fails — the crust is too soft, the crumb is gummy — you know something went wrong in the oven, not in the display case.

A unit test is exactly that quality-check ritual, written in code.

Your function is the loaf. The test file is the checklist. `expect()` is the moment you squeeze and taste. Jest is the kitchen manager who walks around running every checklist in the building and gives you a summary at the end: how many loaves passed, how many failed, and for every failure, *exactly* which check failed and what the loaf actually tasted like.

The most important thing to internalize right now: **a test is not magic**. It's just JavaScript. It calls your function, captures the return value, and uses Jest's `expect()` helper to compare it against what you said the answer should be. If the comparison is true, the test passes. If it's false, the test fails and Jest prints a diff showing the gap between what you expected and what you got.

That's the whole loop. You write a test. You run it. The terminal tells you exactly what happened. You fix your code (or your test) until the terminal shows green. Then you move on.

This feedback loop — write assertion, run, read output, fix, run again — is called the **red-green cycle**. "Red" means a failing test (most terminals show the word `FAIL` in red). "Green" means a passing test. The discipline is: always start red (so you know the test can actually detect a failure), then make it green.

---

## What's Actually Happening

### The test runner's job

When you run `jest` from the command line, Jest does the following in sequence:

1. **Finds test files.** By default it looks for files that match `**/__tests__/**/*.js` or `**/*.test.js` or `**/*.spec.js`. You don't have to configure anything for simple projects — just name your file `something.test.js` and Jest will find it.

2. **Requires each file.** Jest runs each test file in its own isolated Node.js environment (a "worker"). That isolation means a crashed test or a mutated global in one file doesn't bleed into another.

3. **Registers test blocks.** When Jest requires your file, it executes it. Every time your file calls `test()` or `it()` (they're identical — `it` is just an alias that reads more like English), Jest records the test's description and callback. It doesn't run the callbacks yet; it just builds a list.

4. **Runs the callbacks.** After collecting all registered tests, Jest runs each callback. Inside the callback your code runs, `expect()` is called, and if any matcher throws an error the test is marked as failing.

5. **Reports.** Jest prints a summary — one line per file, one dot or `✓`/`✗` per test, and a detailed diff for anything that failed.

### The `expect()` sentence

Every assertion in Jest follows the same grammar:

```
expect( actual ).matcher( expected )
```

- **`actual`** is what your code produced — the return value of the function you're testing.
- **`matcher`** is a method on the object `expect()` returns. It embodies a specific comparison rule.
- **`expected`** is what you said the answer should be.

When the matcher's comparison is true, the assertion is silent (nothing happens, test continues). When it's false, the matcher throws a `JestAssertionError`. Jest catches that error, marks the test as failed, and stores the error message so it can print a nice diff later.

### `toBe` vs `toEqual` for this lesson

You'll hear about many matchers over this curriculum. For this first lesson, the one you care about is `toBe`.

`toBe` uses JavaScript's `===` operator under the hood. That means:

- `expect(2 + 2).toBe(4)` — passes, because `4 === 4`.
- `expect('hello').toBe('hello')` — passes, because same primitive value.
- `expect({a: 1}).toBe({a: 1})` — **fails**, because two different object literals are not the same reference, even if they look identical.

For objects and arrays, use `toEqual`, which does a deep structural comparison. But for numbers, strings, and booleans — the primitives you'll deal with in your first few tests — `toBe` is exactly right and produces the clearest error messages.

### What a failing test actually throws

When `toBe` fails, Jest prints something like:

```
● sum › adds two positive numbers

  expect(received).toBe(expected)

  Expected: 5
  Received: 4
```

This diff is the single most useful thing Jest does. You don't have to `console.log` anywhere, you don't have to mentally trace values — the test output *tells you* the gap. "I said 5 should come out. 4 came out instead." That's why the right matcher matters even at this beginner stage: a bad matcher produces a confusing diff. A good matcher produces a readable one.

---

## The Workflow (copy this)

Follow these steps exactly, in order, the first time you use Jest. Every step has a verification.

**Step 1 — Create a project folder and initialize npm.**

```bash
mkdir jest-first-test
cd jest-first-test
npm init -y
```

Verify: `package.json` now exists in the folder.

**Step 2 — Install Jest as a dev dependency.**

```bash
npm install --save-dev jest
```

Verify: `node_modules/jest` exists and `package.json` shows `"jest"` under `devDependencies`. Check the Jest docs or npm page for the current stable version if you need a specific one — version numbers move and this guide stays qualitative on purpose.

**Step 3 — Add the test script to `package.json`.**

Open `package.json`. Find the `"scripts"` section and set:

```json
"scripts": {
  "test": "jest"
}
```

Verify: running `npm test` from the terminal should now invoke Jest. (It will complain there are no tests yet — that's fine.)

**Step 4 — Write the function you're going to test.**

Create `sum.js`:

```js
function sum(a, b) {
  return a + b;
}

module.exports = sum;
```

Nothing special here. This is the "loaf of bread." It's just a function.

**Step 5 — Write the test file.**

Create `sum.test.js`:

```js
const sum = require('./sum');

test('adds two positive numbers', () => {
  expect(sum(2, 3)).toBe(5);
});
```

Read this line by line:

- `require('./sum')` — import the function you wrote. The test file and the source file are both just JavaScript. You import things the same way you always do.
- `test('adds two positive numbers', () => { ... })` — register a test. The first argument is a human-readable description. The second is the callback Jest will run. Nothing runs yet at this point.
- `expect(sum(2, 3))` — call your function with inputs `2` and `3`, then hand the return value to `expect()`.
- `.toBe(5)` — assert that the return value is exactly `5`.

**Step 6 — Run Jest and read the green output.**

```bash
npm test
```

You should see something like:

```
PASS  ./sum.test.js
  ✓ adds two positive numbers (3 ms)

Test Suites: 1 passed, 1 total
Tests:       1 passed, 1 total
```

The word `PASS` appears in green. The check mark next to the description confirms the specific assertion passed. The summary line at the bottom gives you totals.

**Step 7 — Make the test fail on purpose.**

This is the most important step that beginners skip. You need to verify that your test *can* detect a failure. If a test always passes no matter what your code does, it's not a test — it's theater.

Edit `sum.js` to return the wrong answer:

```js
function sum(a, b) {
  return a + b + 1; // intentionally wrong
}
```

Run `npm test` again. You should see:

```
FAIL  ./sum.test.js
  ✕ adds two positive numbers

  ● adds two positive numbers

    expect(received).toBe(expected)

    Expected: 5
    Received: 6

      3 | test('adds two positive numbers', () => {
      4 |   expect(sum(2, 3)).toBe(5);
        |                     ^
      5 | });
```

Read this output carefully:
- `FAIL` in red — this file has at least one failing test.
- `✕ adds two positive numbers` — the specific test that failed.
- `Expected: 5 / Received: 6` — the diff. You said 5, you got 6.
- The code excerpt with the `^` arrow — the exact line where the assertion is.

This is your terminal saying: "Something broke. Here's exactly what and where."

**Step 8 — Fix the function and go green.**

Restore `sum.js`:

```js
function sum(a, b) {
  return a + b;
}
```

Run `npm test`. Green again. You've completed one full red-green cycle.

---

## Produce the Artifact

Here is the complete, minimal working artifact for this lesson. You should be able to type these two files from memory after reading this lesson once.

**`sum.js`** — the function under test:

```js
function sum(a, b) {
  return a + b;
}

module.exports = sum;
```

**`sum.test.js`** — the test file:

```js
const sum = require('./sum');

test('adds two positive numbers', () => {
  expect(sum(2, 3)).toBe(5);
});

test('adds a negative and a positive', () => {
  expect(sum(-1, 4)).toBe(3);
});

test('adds two zeros', () => {
  expect(sum(0, 0)).toBe(0);
});
```

Three tests — three distinct behaviors. Each one is independent: a different input, a different expected output, a different human-readable description. Any one of these can run alone, in any order, and give you a correct answer.

Expected output when all pass:

```
PASS  ./sum.test.js
  ✓ adds two positive numbers (2 ms)
  ✓ adds a negative and a positive
  ✓ adds two zeros

Test Suites: 1 passed, 1 total
Tests:       3 passed, 3 total
```

Now try making *one* test fail by breaking the function with a specific off-by-one error. Notice that Jest reports *which specific test* failed. The other two remain green. That's test isolation working as intended: each test checks one thing, so a failure pinpoints one behavior.

---

## Pitfalls

### Pitfall 1: Forgetting to export the function

**Symptom:** `TypeError: sum is not a function` when you run the test.

**Cause:** You wrote the function in `sum.js` but forgot `module.exports = sum`. The `require` call in the test file returns an empty object `{}`, not your function.

**Fix:** Always end your source file with `module.exports = theFunctionName` (or `module.exports = { theFunctionName }` if you're exporting multiple things). Check the require line in the test: `const sum = require('./sum')` — if `sum` is not a function, the export is missing.

---

### Pitfall 2: Using `toBe` on objects or arrays

**Symptom:** Your test fails even though the output looks correct.

**Example:**
```js
expect(getUser()).toBe({ name: 'Alice' }); // always fails
```

**Cause:** `toBe` uses `===`. Two object literals are never `===` even if they have identical contents — they are different objects in memory.

**Fix:** Use `toEqual` for objects and arrays. `toEqual` walks the structure recursively and compares values:

```js
expect(getUser()).toEqual({ name: 'Alice' }); // correct
```

You'll learn the full matcher menu in L02. For now: `toBe` for primitives (numbers, strings, booleans), `toEqual` for everything else.

---

### Pitfall 3: Skipping the intentional failure step

**Symptom:** You write a test, it passes immediately, and you move on — but the test was actually testing the wrong thing all along.

**Example:**
```js
test('returns the correct sum', () => {
  const result = sum(2, 3);
  // forgot to actually assert anything
  expect(result); // this does nothing — always passes
});
```

**Cause:** `expect(result)` with no chained matcher is a no-op. Jest doesn't yell at you — it just passes the test because no assertion ever threw.

**Fix:** Always chain a matcher. `expect(result).toBe(5)`. And always break your function deliberately before trusting the test is real.

---

### Pitfall 4: Wrong file path in require

**Symptom:** `Cannot find module './sum' from 'sum.test.js'`

**Cause:** The path string in `require('./sum')` is relative to the test file, not to the project root. If `sum.test.js` and `sum.js` are in different directories, the path will be wrong.

**Fix:** For this lesson, keep both files in the same directory. The `./sum` path means "in the same folder as this test file." If you move files into subfolders later, update the path to match.

---

### Pitfall 5: Running `node sum.test.js` instead of `jest`

**Symptom:** `ReferenceError: test is not defined` or `ReferenceError: expect is not defined`.

**Cause:** `test` and `expect` are globals that Jest injects when it runs your test file. If you run the file directly with `node`, those globals don't exist.

**Fix:** Always run tests through Jest: `npm test` or `npx jest`. Never `node sum.test.js`.

---

### Pitfall 6: The test description is vague

**Symptom:** A failing test says `✕ test 1` and you have no idea what broke.

**Cause:** You wrote `test('test 1', ...)` or `test('it works', ...)` — descriptions that say nothing about the behavior being tested.

**Fix:** Describe the behavior, not the test's existence. Good: `'returns the sum of two positive integers'`. Bad: `'sum test'`. When a test fails at 2 AM, the description is the first clue you have.

---

## Terms Used

**Test runner**
A program that finds test files, executes them, and reports results. Jest is the test runner in this guide.

**Test file**
A JavaScript file that contains one or more test blocks. Jest identifies these by filename pattern (`.test.js`, `.spec.js`, or files inside `__tests__/`).

**`test()` / `it()`**
The Jest global function used to register one test. Takes a description string and a callback. `it` is an alias for `test` — they're interchangeable. Many developers prefer `it('returns 5', ...)` because it reads like an English sentence.

**`expect(actual)`**
Jest's assertion starter. Wraps the actual value your code produced and returns a special object (the "expectation") with matcher methods attached to it.

**Matcher**
A method on the expectation object that defines the comparison rule. Examples: `toBe`, `toEqual`, `toBeTruthy`. If the comparison fails, the matcher throws and Jest records a failure.

**`toBe(expected)`**
A matcher that uses `===` to compare the actual value to the expected value. Correct for primitives (numbers, strings, booleans). Not suitable for objects or arrays.

**`toEqual(expected)`**
A matcher that recursively compares the structure and values of objects and arrays. Use this instead of `toBe` when the actual value is not a primitive.

**Red-green cycle**
The discipline of writing a test that fails first (red), then writing just enough code to make it pass (green). Starting red proves the test is capable of detecting the failure you care about.

**Diff**
The part of Jest's failure output that shows the gap between what was expected and what was received. Reading the diff is the primary skill in debugging a failing test.

**Dev dependency**
A package listed under `devDependencies` in `package.json`. Dev dependencies are used during development and testing but not shipped with the production application. Jest is always a dev dependency.

**Worker / isolated environment**
Jest runs each test file in its own Node.js context so that state (globals, module caches) in one file cannot affect another. This is the mechanism behind test isolation.

---

## Going Deeper

You now know how to write a test, run it, read the output, and complete a red-green cycle. That's the core skill this entire curriculum builds on.

Three things to do before moving on:

1. Add two more edge-case tests to `sum.test.js` — what happens with very large numbers? What happens if one input is a float like `0.1 + 0.2`? Run them and read the output carefully. (You may be surprised by the float one.)

2. Deliberately break the function in three different ways — wrong operator, off-by-one, returns a constant — and read each diff. Practice reading diffs until they feel like plain English.

3. Look at the Jest documentation's "Getting Started" page to confirm the install steps match the current version. Package ecosystems move; this guide teaches concepts that outlast versions.

**Bridge to L02 — Matchers and Readable Assertions:**  
You've used `toBe` and glimpsed `toEqual`. But Jest ships with dozens of matchers — for truthiness, array membership, string patterns, thrown errors, and more. The next lesson maps each *assertion intent* to the matcher that expresses it most clearly, and explains why the right matcher is about the *quality of the failure message*, not just whether the test passes or fails.
