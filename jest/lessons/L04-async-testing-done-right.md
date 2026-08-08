# Async Testing Done Right
> **The silent green lie**: A forgotten `await` or `return` lets Jest mark an async test as passing before your assertion ever runs.

**Tier:** Novice  ·  **Lesson handle:** Write a test for an async function that fetches data, first reproduce the silent-false-pass bug by dropping the `await`, then fix it and add `expect.assertions()` so the bug can never recur unnoticed.

---

## Intuition

Imagine you hire a fact-checker to review a news article before publication. You hand them the article, they nod, and five seconds later they say "Looks good." You publish. Later you find out the fact-checker fell asleep the moment you handed over the article — they never read a single word, but they woke up and gave the thumbs-up anyway.

That is precisely what happens when you write an async Jest test incorrectly. Jest runs the test function, the function kicks off a promise or an async operation, and then — because there is no signal telling Jest to *wait* — Jest sees the function return, considers it done, calls it a pass, and moves on. Your `expect()` call runs later, in the void, after the test suite has already scored the test as green. Or worse, it throws an unhandled rejection that appears in a completely different test's output.

The assertion never ran. The test passed. You have zero confidence.

The good news: once you see this failure mode clearly, the fixes are simple and mechanical. There are only a handful of correct patterns for async testing, and once you internalize them you will never write a silently-false test again. The `expect.assertions()` guard adds one more layer of protection — it is a tripwire that detonates if your test exits without executing the number of assertions you promised.

---

## What's Actually Happening

### How Jest decides a test is done

Jest calls your test function and inspects the return value. There are exactly two outcomes:

1. The function returns `undefined` (or any non-thenable). Jest considers the test synchronously complete. Any promise you created inside the function is now floating free — no one is watching it.
2. The function returns a **Promise** (anything with a `.then` method). Jest attaches its own `.then` and `.catch` handlers to that promise and waits for it to settle before scoring the test.

This is the entire mechanism. It does not matter whether you used `async/await`, raw promises, or callbacks converted to promises. What matters is: **did you hand Jest a promise to watch?**

```mermaid
flowchart TD
    A["Test function returns"] --> B{"Return value has<br/>a .then method?"}
    B -->|No| C["Jest scores the test immediately<br/>(any pending promise is left unwatched)"]
    B -->|Yes| D["Jest attaches its own<br/>.then / .catch and waits"]
    D --> E{"Promise settles"}
    E -->|Resolves| F["Test passes"]
    E -->|Rejects| G["Test fails"]
```
*How Jest decides whether to wait — the branch that matters is whether your test function's return value is a thenable.*

When you use `async function`, the function automatically returns a promise. When you `await` inside it, the function pauses and the promise it returned stays pending — Jest keeps waiting. The moment your function falls off the end or hits a `return`, the async function's promise settles, and Jest scores the test.

### Where the silent pass comes from

```js
// BROKEN — do not do this
test('fetches a user', () => {
  fetchUser(1).then(user => {
    expect(user.name).toBe('Alice');
  });
  // The function returns undefined here.
  // Jest scores this as passed immediately.
  // The .then callback runs later, in the ether.
});
```

The `.then` callback *will* run, but Jest is already gone. If the `expect` inside throws, it becomes an unhandled promise rejection. Depending on your Node version and Jest configuration it may print a scary warning in the console, or it may surface as a failure in the *next* test, or it may just disappear. In no case will it correctly fail *this* test.

### The assertion-count safety net

`expect.assertions(n)` tells Jest: "By the time this test finishes, exactly `n` assertions must have run. If not, fail the test." You put it at the top of the test body. If your async code is accidentally bypassed — due to a missing `await`, a rejected promise that swallowed the `.then`, or a conditional branch that short-circuits — Jest will catch the under-count and fail loudly.

`expect.hasAssertions()` is a looser version: "At least one assertion must have run." It is useful when you are not sure of the exact count but you know the test is meaningless if zero assertions ran.

Neither of these calls *fixes* the problem on its own — they are alarms, not solutions. The fix is always one of the correct async patterns described below. But the alarm means you cannot accidentally slip back into the broken pattern without the test turning red.

---

## The Workflow (copy this)

Use this procedure every time you write a test for async code.

**Step 1 — Identify what the async operation returns.**
Is it a Promise? An async function? A callback-based API you need to wrap? Know this before you write a single line of the test.

**Step 2 — Choose one of the three correct patterns** (described in detail in the next section). Pick the one that reads most clearly for the situation. Do not mix patterns inside a single test.

**Step 3 — Add `expect.assertions(n)` as the very first line of the test body.**
Count how many `expect()` calls your test contains and put that number in. If you are not sure, use `expect.hasAssertions()` as a placeholder and come back to pin the exact count once the test is written.

**Step 4 — Run the test in isolation** (`jest --testNamePattern "your test name"`) and confirm it is green.

**Step 5 — Deliberately break it** to verify the assertion actually ran. Change the expected value to something wrong, rerun, and confirm the test turns red with a useful diff. A test that cannot be made to fail is not a test.

**Step 6 — Restore the correct expectation and commit.**

---

## Produce the Artifact

### The subject under test

Create a file `src/api.js`. This is the module you will test. It wraps `fetch` (or in Node, a similar HTTP call) behind a thin helper. For testing purposes you will use a plain promise so you do not need a network:

```js
// src/api.js

/**
 * Simulates fetching a user from a remote API.
 * Returns a Promise that resolves to a user object.
 */
function fetchUser(id) {
  return new Promise((resolve, reject) => {
    // Simulate network latency with setTimeout.
    // In real code this would be fetch(), axios(), etc.
    setTimeout(() => {
      if (id === 1) {
        resolve({ id: 1, name: 'Alice', role: 'admin' });
      } else if (id === 999) {
        reject(new Error('User not found'));
      } else {
        resolve({ id, name: 'Unknown', role: 'user' });
      }
    }, 50);
  });
}

module.exports = { fetchUser };
```

### Part A — Reproduce the silent false pass (the broken version)

Create `src/api.test.js` and write this broken test first. **Run it. Watch it pass.** Understand why this is dangerous.

```js
// src/api.test.js  (BROKEN VERSION — for learning only)
const { fetchUser } = require('./api');

test('BROKEN: fetches a user by id (silent false pass demo)', () => {
  // No await, no return. Jest will not wait.
  fetchUser(1).then(user => {
    // This assertion runs after Jest has already scored the test green.
    // Change 'Alice' to 'WRONG_NAME' — the test will STILL pass. That is the bug.
    expect(user.name).toBe('Alice');
  });
});
```

Run it:
```
npx jest api.test
```

The output will be green. Now change `'Alice'` to `'WRONG_NAME'` inside the `.then` callback and run again. It is still green. That is the proof of the bug. A test that cannot be made to fail is a lie.

### Part B — The three correct patterns

Now rewrite the test file with all three correct approaches. Each one is valid; use whichever reads most naturally for your situation.

```js
// src/api.test.js  (CORRECT VERSION)
const { fetchUser } = require('./api');

// ─── Pattern 1: Return the promise ───────────────────────────────────────────
//
// You stay in a plain (non-async) test function.
// The key: you RETURN the promise so Jest can attach its own .then/.catch.
// Using the .resolves / .rejects matchers chains the assertion into the same
// promise chain, so the return value is a promise that settles only after
// the assertion runs.

test('pattern 1 — return the promise with .resolves', () => {
  expect.assertions(1);                          // safety rail: exactly 1 assertion must run
  return expect(fetchUser(1)).resolves.toMatchObject({ name: 'Alice' });
});

test('pattern 1 — return the promise (manual .then)', () => {
  expect.assertions(1);
  return fetchUser(1).then(user => {
    expect(user.name).toBe('Alice');
  });
});

// ─── Pattern 2: async / await ────────────────────────────────────────────────
//
// Mark the test function async and await the result.
// The async function automatically returns a promise that Jest will watch.
// This is the most readable pattern for most cases.

test('pattern 2 — async/await', async () => {
  expect.assertions(1);
  const user = await fetchUser(1);
  expect(user.name).toBe('Alice');
});

test('pattern 2 — multiple assertions, async/await', async () => {
  expect.assertions(2);                          // two expect() calls below
  const user = await fetchUser(1);
  expect(user.id).toBe(1);
  expect(user.role).toBe('admin');
});

// ─── Pattern 3: Testing rejection ────────────────────────────────────────────
//
// When your code is SUPPOSED to throw or reject, you must assert on that too.
// Two sub-patterns: .rejects matcher, or try/catch with async/await.

test('pattern 3a — rejected promise with .rejects', async () => {
  expect.assertions(1);
  await expect(fetchUser(999)).rejects.toThrow('User not found');
});

test('pattern 3b — rejected promise with try/catch', async () => {
  expect.assertions(1);
  try {
    await fetchUser(999);
  } catch (err) {
    expect(err.message).toBe('User not found');
  }
  // Without expect.assertions(1) above, if fetchUser(999) somehow resolved
  // instead of rejecting, the catch block would never run and this test
  // would pass silently with zero assertions. The assertion count catches it.
});
```

### Part C — The assertion count as a living document

Add a test that shows `expect.hasAssertions()` in action for situations where the exact count varies:

```js
test('hasAssertions — catches zero-assertion tests', async () => {
  // Use this when the exact count is hard to predict (e.g., conditional logic).
  // At minimum, SOMETHING must have asserted.
  expect.hasAssertions();

  const users = await Promise.all([fetchUser(1), fetchUser(2)]);
  users.forEach(user => {
    expect(user).toHaveProperty('id');
  });
  // Two assertions ran. hasAssertions() is satisfied.
});
```

### Verifying the safety rail works

To confirm `expect.assertions(n)` is actually doing its job, temporarily comment out the `await` in pattern 2:

```js
test('pattern 2 — async/await', async () => {
  expect.assertions(1);
  const user = fetchUser(1);         // <-- forgot await
  expect(user.name).toBe('Alice');   // user is a Promise, not an object
  // user.name is undefined; 'Alice' !== undefined → this assertion FAILS
  // AND the expect.assertions(1) count is satisfied (1 did run)
  // So you get a real failure, not a silent pass.
});
```

In this particular case the forgotten `await` produces a real failure because `user.name` is `undefined` and `toBe('Alice')` catches it. But the example below shows where `expect.assertions` saves you when the assertion *would* have silently passed anyway:

```js
test('demonstrates why expect.assertions matters', async () => {
  expect.assertions(1);

  const result = await fetchUser(1);

  if (result.role === 'superadmin') {
    // This branch never runs for id=1, role is 'admin'
    expect(result.name).toBe('Alice');
  }
  // Without expect.assertions(1), this test passes with zero assertions.
  // With it, Jest fails: "Expected 1 assertions to be called but received 0."
});
```

Run that test and you will see:

```
● demonstrates why expect.assertions matters

  expect.assertions(1)

  Expected one assertion to be called but received zero assertion calls.
```

That is exactly the safety rail doing its job.

---

## Pitfalls

### Pitfall 1: Forgetting `return` with raw promises in a non-async test

**Broken:**
```js
test('forgot return', () => {
  fetchUser(1).then(user => {
    expect(user.name).toBe('Alice');
  });
  // Returns undefined. Jest does not wait.
});
```

**Fixed:**
```js
test('fixed with return', () => {
  expect.assertions(1);
  return fetchUser(1).then(user => {
    expect(user.name).toBe('Alice');
  });
});
```

The rule: in a synchronous test function, if you create a promise, you must `return` it.

---

### Pitfall 2: Forgetting `await` in an async test

**Broken:**
```js
test('forgot await', async () => {
  const user = fetchUser(1);    // user is a Promise, not a user object
  expect(user.name).toBe('Alice');  // undefined !== 'Alice' → FAILS but for wrong reason
});
```

This one actually does fail — `user.name` is `undefined` — so it is less dangerous than pitfall 1. But the error message is confusing: you will see `Expected: "Alice", Received: undefined` rather than anything about async. The fix is to add `await`.

The subtler version of this pitfall appears with `.resolves`:

**Broken:**
```js
test('forgot await with resolves', async () => {
  expect.assertions(1);
  expect(fetchUser(1)).resolves.toMatchObject({ name: 'Alice' });
  // No await. The assertion is queued but the test function ends first.
  // expect.assertions(1) fires: "Expected 1 assertion, received 0."
});
```

**Fixed:**
```js
test('fixed — await the resolves chain', async () => {
  expect.assertions(1);
  await expect(fetchUser(1)).resolves.toMatchObject({ name: 'Alice' });
});
```

When you use `.resolves` or `.rejects`, the entire `expect(...).resolves.matcher(...)` expression is itself a promise. You must `await` it (or `return` it in a non-async test).

---

### Pitfall 3: Swallowed rejections making a failure look like a pass

**Broken:**
```js
test('swallowed rejection', () => {
  expect.assertions(1);
  fetchUser(999)
    .then(user => {
      expect(user.name).toBe('???');  // Never runs — fetchUser(999) rejects
    });
  // No .catch. The rejection is swallowed.
  // expect.assertions(1) fires after the test ends with 0 assertions: FAILS.
  // Good — the safety rail caught it. But the error message is cryptic.
});
```

The fix is to either handle rejection explicitly or use `.rejects`:

```js
test('fixed — handle rejection', async () => {
  expect.assertions(1);
  await expect(fetchUser(999)).rejects.toThrow('User not found');
});
```

---

### Pitfall 4: Mixing `return` and `async` in the same test

```js
// This works but is confusing — pick one style.
test('mixed style', async () => {
  expect.assertions(1);
  return expect(fetchUser(1)).resolves.toMatchObject({ name: 'Alice' });
  // The return here is redundant — async functions already return a promise.
  // It does not break anything, but it signals confusion to readers.
});
```

Pick one pattern per test and be consistent. `async/await` is usually the clearest.

---

### Pitfall 5: `expect.assertions` count is wrong

```js
test('wrong assertion count', async () => {
  expect.assertions(3);           // You said 3
  const user = await fetchUser(1);
  expect(user.name).toBe('Alice'); // Only 1 assertion actually runs
  // Jest fails: "Expected 3 assertions to be called but received 1."
});
```

This is a good failure — it tells you the test is wrong. Update the count to match reality, or add the missing assertions. Never just change the count to make the error go away without understanding why it was wrong.

---

### Pitfall 6: Using `expect.assertions` in a `beforeEach`

`expect.assertions` and `expect.hasAssertions` apply to the *current test*. If you put them in `beforeEach`, they apply to each test that follows, which is usually not what you want. They belong inside individual test bodies.

---

### Pitfall 7: Not testing the rejection path at all

A common mistake is to test only the happy path:

```js
test('fetches user successfully', async () => {
  expect.assertions(1);
  const user = await fetchUser(1);
  expect(user.name).toBe('Alice');
});

// No test for fetchUser(999) → rejection path is untested
```

Error paths are often where real bugs live. Always write at least one test for the failure/rejection case of any async function that can fail.

---

## Terms Used

**Promise** — A JavaScript object representing a value that may not be available yet. Has three states: pending, fulfilled (resolved), or rejected. The async operation completes by settling the promise one way or the other.

**async function** — A function declared with the `async` keyword. It always returns a Promise. Inside it, you can use `await` to pause execution until another Promise settles.

**await** — A keyword used inside `async` functions. It pauses the current function until the awaited Promise settles, then returns the resolved value (or throws if the promise rejected).

**.resolves** — A Jest matcher modifier. `expect(promise).resolves.toBe(value)` asserts that the promise resolves to the given value. The expression itself returns a Promise that must be awaited or returned.

**.rejects** — A Jest matcher modifier. `expect(promise).rejects.toThrow(msg)` asserts that the promise rejects with a matching error. Must be awaited or returned.

**expect.assertions(n)** — A Jest call that registers a requirement: exactly `n` assertions must run before the test completes. If the count is not met, the test fails. Acts as a safety rail against silently-skipped async assertions.

**expect.hasAssertions()** — A looser version of `expect.assertions`. Requires at least one assertion to have run by the time the test completes.

**false pass / silent pass** — A test that reports green even though the assertion never executed. The most dangerous failure mode in async testing because it gives false confidence.

**unhandled promise rejection** — A Promise that rejects with no `.catch` handler attached. In modern Node and Jest configurations this surfaces as a warning or a test failure in an unexpected place.

**assertion count** — The number of `expect()` calls that actually ran during a test. Declared up front with `expect.assertions(n)` and verified by Jest at the end of the test.

**thenable** — Any object with a `.then` method. Jest checks whether your test function's return value is thenable to decide whether to wait. A native Promise is a thenable; `undefined` is not.

---

## Going Deeper

### What to study after this lesson

**Fake timers (L06)** — The `fetchUser` function above uses `setTimeout` to simulate latency. In a real suite you would not want to wait 50 ms per test. Jest's fake timer API (`jest.useFakeTimers()`) lets you control the clock and advance it manually, making time-dependent async code run instantly. That is the subject of Lesson 6.

**Mock modules (L05, L06)** — The `fetchUser` function in production calls `fetch` or `axios`. In a real test you would mock the HTTP call so tests do not hit the network. Lesson 5 introduces spies and mock functions; Lesson 6 shows how to mock entire modules including `node-fetch` and `axios`.

**Concurrent assertions** — All the patterns above test one async operation at a time. `Promise.all`, `Promise.race`, and `Promise.allSettled` are common in production code. The rules are the same — you must `await` the outer `Promise.all(...)` — but the assertion count becomes more important as you assert across multiple results.

**Error boundaries in async code** — When you call `await` without a `try/catch` and the promise rejects, the error propagates out of the async test function as a rejection. Jest catches it and marks the test as failed with the thrown error. This is correct behavior, but it means a test that hits an *unexpected* rejection also fails correctly. Do not confuse "test failed because of an unexpected rejection" with "test failed because of a deliberate `.rejects` assertion."

### Bridge to the next rung

Lesson 5 moves from testing your own async code in isolation to controlling the *collaborators* your code calls — functions, modules, and external services you do not own. You will use `jest.fn()`, spies, and `mockReturnValue` to replace real implementations with controlled fakes, so you can test how your code *behaves* given specific return values without triggering real side effects. The discipline you learned here — writing tests that can actually fail when something goes wrong — is the exact same discipline you will need there: a mock that is never called is as useless as an assertion that never runs.
