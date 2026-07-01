# Mocks, Spies, and the mockReturn Family
> **Direct control over collaborators**: Fake return values, observe calls, and restore originals — without touching the module graph.

**Tier:** Intermediate  ·  **Lesson handle:** Inject a mock dependency into a unit under test, assert it was called with the right arguments, stub its return value, then restore the original — and articulate why you spied instead of replacing the module wholesale.

---

## Intuition

Imagine you are testing a bank teller at a window. The teller's job is simple: receive a request, call the vault, and hand you back the money. You want to verify the teller did their job correctly — but you do not actually want the vault to open. The real vault is slow, it requires a physical key, and it has side effects (actual money leaves the building).

So you hire a **stand-in vault** for the test. The stand-in looks identical to the real vault from the teller's perspective. When the teller calls `vault.withdraw(100)`, the stand-in intercepts that call, records that it happened, and hands back a fake stack of bills you told it to return in advance. Your test then asks two questions:

1. Did the teller call the vault with the right amount?
2. Did the teller hand the customer what the vault gave back?

That is the entire mental model of mocking in Jest. The **unit under test** (the teller) is real code. Its **collaborators** (the vault) are replaced with controlled stand-ins that you can interrogate afterward.

The critical discipline — which separates good mock usage from brittle test suites — is knowing *what question to ask*. You care that the teller called `vault.withdraw` with `100`. You do not care that the teller held the phone with their left hand. Assert on the observable contract between collaborators, not on internal mechanics.

---

## What's actually happening

### jest.fn() — the primitive

Every mock in Jest is, at its core, a `jest.fn()`. It is a function that:

- Does nothing by default (returns `undefined`).
- Records every call made to it: the arguments, the `this` context, and the return value.
- Exposes that recording on its `.mock` property.
- Accepts configuration calls that change what it returns or how it behaves.

```js
const mockFn = jest.fn();
mockFn('hello', 42);
mockFn('world');

console.log(mockFn.mock.calls);
// [['hello', 42], ['world']]

console.log(mockFn.mock.results);
// [{ type: 'return', value: undefined }, { type: 'return', value: undefined }]
```

The `.mock` property is a plain object that Jest keeps updated on every invocation. It has three key arrays:

| Array | What it holds |
|---|---|
| `mock.calls` | One entry per call; each entry is the array of arguments |
| `mock.results` | One entry per call; `{ type, value }` where type is `'return'`, `'throw'`, or `'incomplete'` |
| `mock.instances` | The `this` value for each call (relevant when mocking constructors) |

### Controlling behavior: the mockReturn family

A mock that always returns `undefined` is useful for spying, but usually you need it to return something meaningful so the unit under test can proceed. The mockReturn family gives you precise control.

**`mockReturnValue(value)`** — returns the same value every time:

```js
const getUser = jest.fn().mockReturnValue({ id: 1, name: 'Alice' });

getUser(); // { id: 1, name: 'Alice' }
getUser(); // { id: 1, name: 'Alice' }
```

**`mockReturnValueOnce(value)`** — returns that value exactly once, then falls through to the next registered value (or `undefined`):

```js
const getRandom = jest.fn()
  .mockReturnValueOnce(7)
  .mockReturnValueOnce(13)
  .mockReturnValue(0); // default after the queue is exhausted

getRandom(); // 7
getRandom(); // 13
getRandom(); // 0
getRandom(); // 0
```

This is the tool to reach for when your unit calls the same collaborator multiple times in one execution path and each call should produce a different result.

**`mockResolvedValue(value)`** — equivalent to `mockReturnValue(Promise.resolve(value))`. Use this whenever the collaborator is async:

```js
const fetchUser = jest.fn().mockResolvedValue({ id: 1, name: 'Alice' });

const result = await fetchUser(1);
// { id: 1, name: 'Alice' }
```

**`mockRejectedValue(error)`** — makes the mock return a rejected promise, which is how you test error branches in async code:

```js
const fetchUser = jest.fn().mockRejectedValue(new Error('Network error'));
```

**`mockImplementation(fn)`** — replaces the mock's body with a real function. Use this when the return value depends on the arguments:

```js
const add = jest.fn().mockImplementation((a, b) => a + b);
add(2, 3); // 5
```

**`mockImplementationOnce(fn)`** — same as `mockReturnValueOnce` but for implementations. Pairs well with `mockImplementation` as the fallback default.

### jest.spyOn() — watching a real method

`jest.fn()` creates a brand-new function from scratch. But sometimes the collaborator already exists as a method on an object and you want to *wrap* it — observe calls and optionally override behavior — without fully replacing it.

That is `jest.spyOn(object, methodName)`. It:

1. Reads the original method off the object.
2. Replaces it with a `jest.fn()` that delegates to the original by default.
3. Returns that mock function so you can configure and inspect it.

```js
const calculator = {
  multiply: (a, b) => a * b,
};

const spy = jest.spyOn(calculator, 'multiply');

calculator.multiply(3, 4); // 12 — original still runs
expect(spy).toHaveBeenCalledWith(3, 4); // passes
```

Notice: the original method still ran. The spy is a wrapper, not a replacement. If you also want to change the return value, chain the same mockReturn calls onto the spy:

```js
const spy = jest.spyOn(calculator, 'multiply').mockReturnValue(99);
calculator.multiply(3, 4); // 99 — original does NOT run
```

**Restoring the original** is the key discipline. After the test, you call `spy.mockRestore()`. This puts the original method back on the object. If you forget, the spy leaks into the next test.

### Assertion matchers for mocks

Jest ships matchers specifically for mock functions:

```js
expect(mockFn).toHaveBeenCalled();
expect(mockFn).toHaveBeenCalledTimes(3);
expect(mockFn).toHaveBeenCalledWith('hello', 42);
expect(mockFn).toHaveBeenLastCalledWith('world');
expect(mockFn).toHaveBeenNthCalledWith(2, 'second call arg');
```

`toHaveBeenCalledWith` does a deep equality check on each argument using the same algorithm as `toEqual`. You can use `expect.any(String)` and similar asymmetric matchers inside it:

```js
expect(mockFn).toHaveBeenCalledWith(expect.any(Number), 'fixed-string');
```

### Clearing, resetting, and restoring

These three operations are distinct and commonly confused:

| Operation | What it does | When to use |
|---|---|---|
| `mockFn.mockClear()` | Clears `.mock.calls`, `.mock.results`, `.mock.instances` — resets the call history | Between tests when you reuse the same mock and don't want prior calls to pollute the next assertion |
| `mockFn.mockReset()` | Does everything `mockClear` does, plus removes any configured return values or implementations — the mock goes back to returning `undefined` | When you want to reconfigure the mock from scratch in a new test |
| `mockFn.mockRestore()` | Does everything `mockReset` does, plus restores the original implementation (only works on spies created with `jest.spyOn`) | At the end of any test that used `jest.spyOn` |

You can also configure Jest to run these automatically via `clearMocks`, `resetMocks`, and `restoreMocks` flags in `jest.config.js`. Each flag makes Jest run the corresponding operation on all mocks between every test. If you enable `restoreMocks: true`, you do not need to manually call `spy.mockRestore()` — but you also cannot lean on a spy surviving across tests.

Prefer `restoreMocks: true` in your config as a project-wide default. It is the most defensive setting and prevents the largest class of "why is this test failing when I run the suite but not in isolation?" bugs.

---

## The workflow (copy this)

This is the mechanical sequence for using a mock or spy correctly. Do it in this order every time.

**1. Identify the collaborator.**
Look at the unit under test. Which functions does it call that it does not own? Those are the collaborators that may need to be controlled or observed.

**2. Decide: spy or replace?**
- If the method already exists on an object and you want to observe it (and optionally stub it), use `jest.spyOn`.
- If you are injecting a dependency through a parameter or a constructor, create a `jest.fn()` and pass it in.
- If you need to replace a whole module's export, use `jest.mock()` (that is L06 territory — stay on this rung for now).

**3. Configure the return value before calling the unit.**
Set up `mockReturnValue` / `mockResolvedValue` / `mockImplementation` before the code under test runs. The mock needs to know what to return when the unit calls it.

**4. Execute the unit under test.**
Call the function or method you are actually testing.

**5. Assert on outputs first, interactions second.**
Check the return value or state change the unit produced. Then — only if the call itself is part of the contract — assert that the mock was called correctly using `toHaveBeenCalledWith`.

**6. Restore / clean up.**
If you used `jest.spyOn` without `restoreMocks: true` in your config, call `spy.mockRestore()` in `afterEach`.

---

## Produce the artifact

Here is a complete, working example you can drop into a project and run with `npx jest`.

### The module under test

```js
// src/orderService.js

/**
 * Places an order and notifies the user.
 * @param {object} cart - { userId, items, total }
 * @param {function} saveOrder - async fn(order) => savedOrder
 * @param {function} sendEmail - async fn(userId, message) => void
 */
async function placeOrder(cart, saveOrder, sendEmail) {
  if (cart.total <= 0) {
    throw new Error('Cart total must be positive');
  }

  const saved = await saveOrder({
    userId: cart.userId,
    items: cart.items,
    total: cart.total,
    placedAt: new Date().toISOString(),
  });

  await sendEmail(
    cart.userId,
    `Your order #${saved.id} for $${cart.total} has been placed.`
  );

  return saved;
}

module.exports = { placeOrder };
```

### The test file

```js
// src/orderService.test.js
const { placeOrder } = require('./orderService');

describe('placeOrder', () => {
  let mockSaveOrder;
  let mockSendEmail;

  beforeEach(() => {
    // Fresh mock functions before every test.
    // No shared state bleeds between tests.
    mockSaveOrder = jest.fn();
    mockSendEmail = jest.fn();
  });

  // No afterEach needed here — we created jest.fn() directly (not spies),
  // and beforeEach gives us fresh ones. If we had used jest.spyOn we would
  // add afterEach(() => jest.restoreAllMocks()).

  describe('happy path', () => {
    it('saves the order and returns it', async () => {
      // Arrange: stub saveOrder to resolve with a saved record.
      const savedOrder = { id: 'abc-123', userId: 7, items: ['book'], total: 29 };
      mockSaveOrder.mockResolvedValue(savedOrder);
      mockSendEmail.mockResolvedValue(undefined);

      const cart = { userId: 7, items: ['book'], total: 29 };

      // Act
      const result = await placeOrder(cart, mockSaveOrder, mockSendEmail);

      // Assert — output first
      expect(result).toEqual(savedOrder);
    });

    it('saves the order with the correct shape', async () => {
      mockSaveOrder.mockResolvedValue({ id: 'abc-123', userId: 7, items: ['book'], total: 29 });
      mockSendEmail.mockResolvedValue(undefined);

      const cart = { userId: 7, items: ['book'], total: 29 };
      await placeOrder(cart, mockSaveOrder, mockSendEmail);

      // Assert — interaction: was saveOrder called with the right data?
      expect(mockSaveOrder).toHaveBeenCalledTimes(1);
      expect(mockSaveOrder).toHaveBeenCalledWith(
        expect.objectContaining({
          userId: 7,
          items: ['book'],
          total: 29,
          // placedAt is dynamic; use asymmetric matcher so the test isn't brittle
          placedAt: expect.any(String),
        })
      );
    });

    it('sends a confirmation email with the order id and total', async () => {
      mockSaveOrder.mockResolvedValue({ id: 'abc-123', userId: 7, items: ['book'], total: 29 });
      mockSendEmail.mockResolvedValue(undefined);

      const cart = { userId: 7, items: ['book'], total: 29 };
      await placeOrder(cart, mockSaveOrder, mockSendEmail);

      expect(mockSendEmail).toHaveBeenCalledTimes(1);
      expect(mockSendEmail).toHaveBeenCalledWith(
        7,
        'Your order #abc-123 for $29 has been placed.'
      );
    });
  });

  describe('error path', () => {
    it('throws when cart total is zero or negative', async () => {
      const cart = { userId: 7, items: ['book'], total: 0 };

      await expect(placeOrder(cart, mockSaveOrder, mockSendEmail))
        .rejects.toThrow('Cart total must be positive');

      // Neither collaborator should have been called
      expect(mockSaveOrder).not.toHaveBeenCalled();
      expect(mockSendEmail).not.toHaveBeenCalled();
    });

    it('propagates errors from saveOrder without calling sendEmail', async () => {
      mockSaveOrder.mockRejectedValue(new Error('DB connection lost'));

      const cart = { userId: 7, items: ['book'], total: 29 };

      await expect(placeOrder(cart, mockSaveOrder, mockSendEmail))
        .rejects.toThrow('DB connection lost');

      expect(mockSendEmail).not.toHaveBeenCalled();
    });
  });
});
```

### The spy variant — observing a method on an existing object

Here is the same pattern but with `jest.spyOn`, which is appropriate when the collaborator is a method on an imported object (like a logger or a metrics client) rather than a passed-in function:

```js
// src/metrics.js
const metrics = {
  increment(key) {
    // real implementation: sends to a metrics server
    console.log(`metrics: increment ${key}`);
  },
};
module.exports = metrics;
```

```js
// src/someService.test.js
const metrics = require('./metrics');
const { doSomething } = require('./someService'); // uses metrics internally

describe('doSomething', () => {
  let incrementSpy;

  beforeEach(() => {
    // Replace metrics.increment with a spy — original is paused
    incrementSpy = jest.spyOn(metrics, 'increment').mockImplementation(() => {});
  });

  afterEach(() => {
    // Put the original back
    incrementSpy.mockRestore();
  });

  it('increments the right metric key', () => {
    doSomething();
    expect(incrementSpy).toHaveBeenCalledWith('something.done');
  });
});
```

---

## Pitfalls

### Pitfall 1: Asserting on the wrong level of detail

**The mistake:**
```js
expect(mockSaveOrder).toHaveBeenCalledWith({
  userId: 7,
  items: ['book'],
  total: 29,
  placedAt: '2026-06-13T10:00:00.000Z', // hardcoded timestamp
});
```

This test breaks every time you run it at a different millisecond — which is every time.

**The fix:**
Use asymmetric matchers for parts of the contract you cannot control:
```js
expect(mockSaveOrder).toHaveBeenCalledWith(
  expect.objectContaining({
    userId: 7,
    placedAt: expect.any(String),
  })
);
```

---

### Pitfall 2: Forgetting to configure the mock before the unit runs

**The mistake:**
```js
it('returns the saved order', async () => {
  const result = await placeOrder(cart, mockSaveOrder, mockSendEmail);
  mockSaveOrder.mockResolvedValue({ id: 'abc-123' }); // too late — already called
  expect(result).toEqual({ id: 'abc-123' });
});
```

The unit already ran and `mockSaveOrder` resolved with `undefined`.

**The fix:**
Always set up return values *before* calling the unit under test. Arrange, Act, Assert — in that order.

---

### Pitfall 3: Forgetting to restore spies

**The mistake:**
```js
it('spies on multiply', () => {
  jest.spyOn(calculator, 'multiply').mockReturnValue(99);
  // ... test body
  // no restore call
});

it('multiply works normally', () => {
  expect(calculator.multiply(3, 4)).toBe(12); // FAILS — spy is still active, returns 99
});
```

**The fix:**
Either call `spy.mockRestore()` in `afterEach`, or set `restoreMocks: true` in `jest.config.js`. With the config flag, Jest restores all spies automatically between every test.

---

### Pitfall 4: Using mockReset when you only needed mockClear

**The mistake:**
```js
beforeEach(() => {
  mockSaveOrder.mockReset(); // wipes the mockResolvedValue you set up outside beforeEach
});
```

`mockReset` removes configured return values. If you configured the mock once at describe scope and want to keep that configuration but just reset the call history, use `mockClear` instead.

**The fix:**
Know which tool you need:
- `mockClear` — wipe call history only.
- `mockReset` — wipe call history AND return value configuration.
- `mockRestore` — wipe everything AND put the original back (spies only).

---

### Pitfall 5: Asserting on mock.calls directly when a matcher exists

**The mistake:**
```js
expect(mockSaveOrder.mock.calls[0][0].userId).toBe(7);
```

This is fragile. If the function signature changes — say a new first argument is inserted — your index breaks silently.

**The fix:**
Use `toHaveBeenCalledWith` with `expect.objectContaining` so Jest prints a readable diff on failure and the assertion is not coupled to argument position:

```js
expect(mockSaveOrder).toHaveBeenCalledWith(
  expect.objectContaining({ userId: 7 })
);
```

Reading `mock.calls` directly is fine for debugging in a REPL or a `console.log`. Avoid it in assertion lines.

---

### Pitfall 6: Over-asserting on every call

**The mistake:**
```js
it('places the order', async () => {
  await placeOrder(cart, mockSaveOrder, mockSendEmail);

  // Asserting on every internal call in sequence
  expect(mockSaveOrder).toHaveBeenCalledTimes(1);
  expect(mockSaveOrder).toHaveBeenCalledWith(/* ... */);
  expect(mockSendEmail).toHaveBeenCalledTimes(1);
  expect(mockSendEmail).toHaveBeenCalledWith(/* ... */);
  expect(mockSaveOrder.mock.calls[0][0].placedAt).toBeDefined();
  expect(mockSendEmail.mock.calls[0][1]).toContain('abc-123');
});
```

Now refactoring the internals — even improvements — breaks this test. It has become a transcript of the implementation, not a description of the contract.

**The fix:**
One test, one concern. Write separate, small tests. In each test, assert only what is directly relevant to the scenario that test describes. If a test is called "sends a confirmation email," it should assert on the email call. It should not also verify the save call's shape unless that shape affects the email.

---

### Pitfall 7: Expecting a non-spy mock to be restorable

**The mistake:**
```js
const mockFn = jest.fn().mockReturnValue(42);
// ... test ...
mockFn.mockRestore(); // TypeError or silently does nothing
```

`mockRestore` only works on spies created with `jest.spyOn`. Plain `jest.fn()` calls have no "original" to restore. Calling `mockRestore` on them does nothing useful.

**The fix:**
Use `mockReset` to clear a plain `jest.fn()`. Use `mockRestore` only on the return value of `jest.spyOn`.

---

## Terms used

**`jest.fn()`**
The primitive mock function factory. Creates a new function that records all calls made to it and has no behavior by default (returns `undefined`). Every mock in Jest is fundamentally a `jest.fn()`.

**mock / mock function**
A stand-in for a real collaborator that records calls and can be configured to return predetermined values. Distinct from a "stub" (return value only) or a "spy" (wrapping a real function) in classical terminology, though Jest's `jest.fn()` can serve all three roles.

**spy / jest.spyOn()**
A mock that wraps a real method on an existing object. It preserves the original implementation and delegates to it unless you explicitly override behavior. Created with `jest.spyOn(object, 'methodName')`. The original is restored by calling `spy.mockRestore()`.

**`.mock` property**
The metadata object on every mock function. Contains `calls` (array of argument arrays), `results` (array of `{type, value}` objects), and `instances` (array of `this` values). Updated automatically on every invocation.

**`mockReturnValue(value)`**
Configures a mock to always return `value`. The simplest return stub.

**`mockReturnValueOnce(value)`**
Configures a mock to return `value` exactly once, then fall through to the next configured value or `undefined`.

**`mockResolvedValue(value)`**
Shorthand for `mockReturnValue(Promise.resolve(value))`. Use for mocking async collaborators.

**`mockRejectedValue(error)`**
Shorthand for `mockReturnValue(Promise.reject(error))`. Use to simulate async errors.

**`mockImplementation(fn)`**
Replaces the mock's body with the provided function. The mock records calls and then delegates to `fn`. Use when the return value depends on the arguments.

**`mockClear()`**
Resets `.mock.calls`, `.mock.results`, and `.mock.instances` to empty arrays. Does not change configured return values or implementations.

**`mockReset()`**
Does everything `mockClear` does, plus removes all configured return values and implementations. The mock returns `undefined` again.

**`mockRestore()`**
Does everything `mockReset` does, plus puts the original method back on the object. Only effective on spies; has no effect on plain `jest.fn()` calls.

**`toHaveBeenCalledWith(...args)`**
Jest matcher that asserts a mock was called at least once with the given arguments. Uses deep equality; supports asymmetric matchers like `expect.any()` and `expect.objectContaining()`.

**`toHaveBeenCalledTimes(n)`**
Jest matcher that asserts a mock was called exactly `n` times.

**`clearMocks` / `resetMocks` / `restoreMocks`**
Boolean flags in `jest.config.js` that tell Jest to automatically run `mockClear`, `mockReset`, or `mockRestore` on all mocks between every test in the suite.

**asymmetric matcher**
A Jest helper like `expect.any(Type)`, `expect.objectContaining({})`, or `expect.stringContaining('')` that matches a family of values rather than one exact value. Used inside `toHaveBeenCalledWith` to avoid brittle exact-value assertions.

**unit under test**
The specific function, class, or module whose behavior a test is verifying. Everything else — its dependencies — is a collaborator.

**collaborator**
Any function or service that the unit under test calls but does not own. Collaborators are the things you mock.

---

## Going deeper

You now have full control over individual functions and object methods. The next layer of complexity is the **module graph**: what happens when the unit under test `require`s or `import`s a module and calls its exports directly — with no injection seam in sight. That is where `jest.mock()` lives, and it comes with a set of tricky rules about **hoisting** and **ESM** that can burn you badly if you do not understand the mechanics first.

**Next rung — L06: Module Mocks and Fake Timers.** You will learn to replace an entire module's exports for the duration of a test file, understand why `jest.mock()` calls float to the top of the file even when you write them in the middle, and discover how to make time-sensitive code (debounces, retries, timeouts) run instantly in a test by replacing the clock rather than sleeping on it.
