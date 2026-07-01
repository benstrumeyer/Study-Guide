# Structuring Suites and Lifecycle Hooks
> **Test independence is the only guarantee that matters**: organize tests so any one of them can run alone, in any order, and still tell the truth.

**Tier:** Novice  ·  **Lesson handle:** Refactor a flat file of repetitive tests into describe blocks with hooks and a test.each table, then prove isolation by reordering tests and confirming none depend on a sibling's leftover state.

---

## Intuition

Picture a professional kitchen. Every cook starts their shift with a clean station — fresh cutting board, sanitized knives, restocked mise en place. They don't rely on whoever worked the morning shift having left things in a particular state, and they don't leave a mess that forces the evening shift to compensate. Every shift is self-contained. That is exactly what a well-structured test suite looks like.

When you first write tests, the natural impulse is to pile them all into one file with names like `test("works")` and `test("also works")`. It feels fast. Then the suite grows. Tests start sharing a variable that one of them mutates. A new test passes locally but fails in CI because it runs in a different order. You spend forty minutes tracking down the problem, only to discover that `test #7` was depending on the side-effect produced by `test #4`. This is the plague that `describe` blocks, lifecycle hooks, and fresh fixtures are designed to prevent.

The mental model to internalize: **a test is a closed story**. It begins with a world that it builds itself, performs exactly one action, and asserts on the outcome. It does not assume the world was left in any particular state by anyone else, and it cleans up whatever it touched so the next story can start fresh.

Structure is what makes closure possible. `describe` is the chapter heading. Hooks are the opening and closing paragraphs of each chapter. Fresh fixtures are the guarantee that the chapter's world is its own.

---

## What's actually happening

### describe blocks: grouping with a scope

`describe(label, fn)` does two concrete things. First, it creates a named scope in the test report — the label becomes a prefix on every test inside, so failures read like `Cart > addItem > throws when quantity is negative` instead of `throws when quantity is negative`. Second, and more importantly, it creates a **scope for lifecycle hooks**. A `beforeEach` defined inside a `describe` block runs only for tests in that block, not for tests outside it or in sibling blocks.

Nesting is valid and common. An outer `describe("Cart")` might contain an inner `describe("when empty")` and another `describe("when items exist")`. The outer hooks run first, then the inner hooks — a predictable, layered initialization sequence. This lets you share expensive setup at the outer level while adding specifics at the inner level.

### The four lifecycle hooks

| Hook | When it runs | Best for |
|---|---|---|
| `beforeAll(fn)` | Once before all tests in the current scope | One-time expensive setup: open a DB connection, compile a schema, build a large immutable fixture |
| `afterAll(fn)` | Once after all tests in the current scope | Matching teardown for beforeAll: close a DB connection, delete a temp directory |
| `beforeEach(fn)` | Before every individual test in the current scope | Creating a fresh copy of mutable state, resetting mocks |
| `afterEach(fn)` | After every individual test in the current scope | Cleanup that must happen regardless of whether the test passed or failed |

The execution order when hooks are nested deserves a precise example. Given:

```
describe("outer", () => {
  beforeAll(() => console.log("outer beforeAll"));
  beforeEach(() => console.log("outer beforeEach"));
  afterEach(() => console.log("outer afterEach"));
  afterAll(() => console.log("outer afterAll"));

  test("A", () => console.log("test A"));

  describe("inner", () => {
    beforeAll(() => console.log("inner beforeAll"));
    beforeEach(() => console.log("inner beforeEach"));
    afterEach(() => console.log("inner afterEach"));
    afterAll(() => console.log("inner afterAll"));

    test("B", () => console.log("test B"));
  });
});
```

The output is:

```
outer beforeAll
outer beforeEach
test A
outer afterEach
inner beforeAll
outer beforeEach   ← outer hooks still fire for inner tests
inner beforeEach
test B
inner afterEach
outer afterEach
inner afterAll
outer afterAll
```

Two things to note: outer `beforeEach`/`afterEach` fire for tests in inner `describe` blocks too — the scope is additive, not exclusive. And `beforeAll`/`afterAll` are bracketed around the entire group they belong to, not interleaved with individual tests.

### Shared state: the enemy of isolation

Shared mutable state is the root cause of order-dependent tests. Consider:

```js
// FRAGILE — shared mutable reference
let cart;
beforeAll(() => {
  cart = new Cart();
});

test("starts empty", () => {
  expect(cart.items).toHaveLength(0);
});

test("add item increases count", () => {
  cart.addItem({ id: 1, name: "Widget" });
  expect(cart.items).toHaveLength(1);
});

test("starts empty again", () => {
  expect(cart.items).toHaveLength(0); // FAILS if run after the previous test
});
```

The third test implicitly depends on the cart being reset. If `test #2` runs first — which is the default, but CI environments or `--randomize` can change this — `test #3` fails. The fix is to stop sharing state and instead build it fresh per test:

```js
// ISOLATED — fresh instance every time
let cart;
beforeEach(() => {
  cart = new Cart();
});
```

`beforeEach` costs a tiny bit of initialization time per test. That cost is almost always worth paying. The cases where `beforeAll` is the right choice are when the setup is genuinely expensive (think: seeding a test database, compiling a large grammar) and the test group uses it read-only.

### test.only, test.skip, and test.todo

These are surgical scalpels for working on a suite:

- `test.only("label", fn)` — runs only this test (and any other `.only` tests) in the file. Alias: `fit`. Useful for drilling into one failing test without the noise of the rest.
- `test.skip("label", fn)` — marks the test as skipped. It appears in the report as pending but does not run. Alias: `xit`. Use when a test is legitimately blocked (waiting on an API that doesn't exist yet) or when you want to document a known failure without letting it block the suite.
- `test.todo("label")` — similar to skip, but signals intent: this test needs to be written. No callback; its presence in the report is a reminder.

`describe.only` and `describe.skip` apply these behaviors at the block level. Be careful: committing a `test.only` to CI means every other test in that file is silently skipped. Many teams configure a lint rule (`jest/no-focused-tests`) to catch this.

### test.each: table-driven tests

Repetitive tests that differ only in their input/output pairs are a sign you need `test.each`. It takes a table (an array of arrays, or an array of objects) and a test factory function, and generates one test per row. The label can interpolate the row values using `%s`, `%i`, `%d`, or destructured object keys with `$key` notation.

```js
test.each([
  [1, 2, 3],
  [0, 0, 0],
  [-1, 1, 0],
  [100, -50, 50],
])("add(%i, %i) === %i", (a, b, expected) => {
  expect(add(a, b)).toBe(expected);
});
```

Each row becomes its own test with a generated name: `add(1, 2) === 3`, `add(0, 0) === 0`, and so on. When one row fails, the report identifies exactly which inputs caused the failure. The object form is often more readable for complex shapes:

```js
test.each([
  { input: "hello", expected: "HELLO" },
  { input: "world", expected: "WORLD" },
  { input: "",      expected: "" },
])("toUpperCase('$input') === '$expected'", ({ input, expected }) => {
  expect(toUpperCase(input)).toBe(expected);
});
```

`describe.each` exists for cases where an entire group of tests needs to be repeated across a set of configurations — for example, running the same suite against multiple database adapters.

### The AAA shape

Every well-written test body has three phases. Writing them as explicit comment blocks is good discipline until the pattern becomes automatic:

```js
test("addItem increases cart total", () => {
  // Arrange
  const cart = new Cart();
  const item = { id: 42, name: "Widget", price: 9.99 };

  // Act
  cart.addItem(item);

  // Assert
  expect(cart.total).toBeCloseTo(9.99);
});
```

**Arrange** builds the world — creates objects, sets up preconditions, provides inputs. This is also where you call your `beforeEach` setup if any of it can move into the hook. **Act** is the single call to the code under test. **Assert** is the one (or few, closely related) `expect()` calls. When a test has multiple Acts or multiple unrelated Assert groups, it's trying to test too many things at once. Split it.

---

## The workflow (copy this)

Use this procedure whenever you have a flat file of repetitive tests that need organizing:

**1. Audit the flat file for natural groupings.**
Read every test label. Group them mentally: tests that cover the same function, the same class method, the same user story, or the same edge category belong together. Each group becomes a `describe` block.

**2. Create the describe skeleton.**
Write the `describe` blocks with labels that complete the sentence: "Given [this context], when [this action], then [this outcome]." Labels at the top level are usually the module or class name. Inner labels are the method or scenario.

**3. Extract shared setup into hooks.**
For each `describe` block, look at what every test in the block sets up in its first lines. If it's the same pattern, lift it into a `beforeEach`. Use `let` to declare the variable in the `describe` scope, assign it in `beforeEach`. Verify you're assigning a fresh instance each time — do not assign a variable in `beforeAll` and then mutate it.

**4. Add teardown only when needed.**
If your setup allocates resources that persist (timers, file handles, network connections, Jest mock state), add a matching `afterEach` or `afterAll` to clean them up. `jest.clearAllMocks()` in a global `afterEach` is a common pattern for mock hygiene; check whether your project's `jest.config` already configures `clearMocks: true` before adding it manually.

**5. Convert repetitive tests to test.each tables.**
Find any cluster of tests that differ only in input and expected output. Collapse them into a single `test.each`. Verify that the generated test names clearly identify each case.

**6. Prove isolation.**
Run the suite with `--randomize` (if your Jest version supports it) or manually reorder two tests that share a describe block. If any test fails, you have hidden order dependence — hunt down the shared mutable state.

**7. Use .only and .skip deliberately, never permanently.**
When drilling into a failure, use `test.only` freely. Before committing, remove all `.only` calls. Use `test.skip` only when it represents a known, tracked gap that is intentional. Use `test.todo` to plant a flag for tests you intend to write.

---

## Produce the artifact

Here is a before/after pair. The before is a flat file with repetitive tests and shared mutable state. The after applies every concept from this lesson.

### Before (flat, fragile)

```js
// cart.test.js — BEFORE
const { Cart } = require("./cart");

let cart = new Cart(); // shared across ALL tests — mutation leaks

test("new cart has zero items", () => {
  expect(cart.items).toHaveLength(0);
});

test("new cart has zero total", () => {
  expect(cart.total).toBe(0);
});

test("addItem adds the item", () => {
  cart.addItem({ id: 1, name: "Widget", price: 9.99 });
  expect(cart.items).toHaveLength(1);
});

test("addItem increases total", () => {
  cart.addItem({ id: 1, name: "Widget", price: 9.99 });
  expect(cart.total).toBeCloseTo(9.99);
});

test("addItem with quantity 2 sets total to 19.98", () => {
  cart.addItem({ id: 1, name: "Widget", price: 9.99 }, 2);
  expect(cart.total).toBeCloseTo(19.98);
});

test("removeItem removes the item", () => {
  cart.addItem({ id: 1, name: "Widget", price: 9.99 });
  cart.removeItem(1);
  expect(cart.items).toHaveLength(0);
});

test("removeItem on missing id does nothing", () => {
  cart.removeItem(999);
  expect(cart.items).toHaveLength(0);
});

test("clear empties the cart", () => {
  cart.addItem({ id: 1, name: "Widget", price: 9.99 });
  cart.clear();
  expect(cart.items).toHaveLength(0);
});

test("total for price 5 and qty 1 is 5", () => {
  expect(new Cart().addItem({ id: 2, name: "Gadget", price: 5 }, 1).total).toBe(5);
});

test("total for price 5 and qty 3 is 15", () => {
  expect(new Cart().addItem({ id: 2, name: "Gadget", price: 5 }, 3).total).toBe(15);
});

test("total for price 10 and qty 2 is 20", () => {
  expect(new Cart().addItem({ id: 2, name: "Gadget", price: 10 }, 2).total).toBe(20);
});
```

Problems: `cart` is shared and mutated, so tests are order-dependent. The total-calculation tests are copy-pasted with only the numbers changing. Test names don't form a hierarchy.

### After (structured, isolated)

```js
// cart.test.js — AFTER
const { Cart } = require("./cart");

// Shared item fixture — plain data, immutable, safe to reuse
const WIDGET = { id: 1, name: "Widget", price: 9.99 };

describe("Cart", () => {
  // Fresh instance before every test in this block and all nested blocks
  let cart;
  beforeEach(() => {
    cart = new Cart();
  });

  // No afterEach needed — Cart is in-memory, garbage collected automatically

  describe("initial state", () => {
    test("has zero items", () => {
      // Arrange: handled by beforeEach
      // Act: none — we're asserting on the initial state
      // Assert
      expect(cart.items).toHaveLength(0);
    });

    test("has zero total", () => {
      expect(cart.total).toBe(0);
    });
  });

  describe("addItem", () => {
    test("adds the item to the items list", () => {
      // Arrange: cart is already fresh from beforeEach
      // Act
      cart.addItem(WIDGET);
      // Assert
      expect(cart.items).toHaveLength(1);
      expect(cart.items[0]).toEqual(expect.objectContaining({ id: 1 }));
    });

    test("throws when quantity is less than 1", () => {
      expect(() => cart.addItem(WIDGET, 0)).toThrow("Quantity must be at least 1");
    });

    // Table-driven: all the "price × quantity = total" cases in one place
    test.each([
      { price: 5,    qty: 1, expected: 5    },
      { price: 5,    qty: 3, expected: 15   },
      { price: 10,   qty: 2, expected: 20   },
      { price: 9.99, qty: 1, expected: 9.99 },
      { price: 9.99, qty: 2, expected: 19.98 },
    ])("sets total to $expected when price=$price and qty=$qty", ({ price, qty, expected }) => {
      // Arrange
      const item = { id: 99, name: "Test Item", price };
      // Act
      cart.addItem(item, qty);
      // Assert
      expect(cart.total).toBeCloseTo(expected);
    });
  });

  describe("removeItem", () => {
    // Inner beforeEach runs AFTER outer beforeEach — cart already exists and is empty
    // We add an item here so removeItem tests start with a populated cart
    beforeEach(() => {
      cart.addItem(WIDGET);
    });

    test("removes the item by id", () => {
      cart.removeItem(WIDGET.id);
      expect(cart.items).toHaveLength(0);
    });

    test("does nothing when the id is not found", () => {
      cart.removeItem(999);
      expect(cart.items).toHaveLength(1); // WIDGET is still there
    });
  });

  describe("clear", () => {
    test("empties a cart that has items", () => {
      cart.addItem(WIDGET);
      cart.clear();
      expect(cart.items).toHaveLength(0);
      expect(cart.total).toBe(0);
    });

    test("is a no-op on an already-empty cart", () => {
      expect(() => cart.clear()).not.toThrow();
      expect(cart.items).toHaveLength(0);
    });
  });
});
```

Now run the suite in reverse order (or shuffle with `--randomize`). Every test passes independently because `beforeEach` builds a fresh `Cart` before each one. No test's outcome depends on whether another test ran or what it did.

---

## Pitfalls

### Pitfall 1: Assigning a shared object once in beforeAll, then mutating it in tests

```js
// WRONG
let user;
beforeAll(() => {
  user = { name: "Alice", role: "admin" };
});

test("renders name", () => {
  expect(render(user).name).toBe("Alice");
});

test("demote sets role to guest", () => {
  user.role = "guest"; // mutates the shared object
  expect(demote(user).role).toBe("guest");
});

test("admin can delete", () => {
  expect(canDelete(user)).toBe(true); // FAILS — user.role is now "guest"
});
```

**Fix:** Use `beforeEach` to assign a fresh object each time, or use `Object.freeze` on any fixture you deliberately want to be immutable so the mutation throws immediately instead of silently corrupting later tests.

```js
beforeEach(() => {
  user = { name: "Alice", role: "admin" };
});
```

### Pitfall 2: Calling beforeEach at the wrong nesting level

A `beforeEach` defined in the top level of a `describe` runs for all tests in that block, including deeply nested ones. A common mistake is defining setup at the top level when it should be scoped to an inner block, then discovering it interferes with tests in a sibling block.

**Fix:** Define hooks at the smallest scope that needs them. If only the "removeItem" tests need a pre-populated cart, put that `beforeEach` inside the `describe("removeItem")` block, not at the top level.

### Pitfall 3: Leaking afterAll cleanup into a sibling describe

`afterAll` in a `describe` block runs after all tests in that block complete. If your `afterAll` cleans something that a sibling `describe` was relying on, you'll get order-dependent failures depending on which `describe` block runs first.

**Fix:** Each `describe` block should own and clean up only the resources it created. Do not use `afterAll` in one block to clean resources set up by another.

### Pitfall 4: Committing test.only or describe.only

`test.only` focuses a single test. It also silently skips every other test in the file. In CI, this means your test coverage drops to almost zero for that file, but the run still reports green.

**Fix:** Most linters for Jest include a `jest/no-focused-tests` rule. Enable it. Also review your CI pipeline: some teams run `grep -r 'test.only\|fit(' __tests__` as a pre-push hook to catch this.

### Pitfall 5: Over-relying on beforeAll for state that tests modify

`beforeAll` is appropriate for setup that is genuinely expensive AND the test group uses it read-only. If any test modifies the shared state, `beforeAll` is the wrong choice, and the tests will interfere with each other.

A heuristic: if you can't answer "yes" to both questions — "Is this setup slow?" and "Will no test mutate this?" — use `beforeEach`.

### Pitfall 6: Writing tests without the AAA structure leads to unclear failures

A test like this is hard to debug when it fails:

```js
test("checkout flow", () => {
  const cart = new Cart();
  cart.addItem({ id: 1, price: 10 });
  const order = checkout(cart, { promoCode: "SAVE10" });
  expect(order.subtotal).toBe(10);
  cart.addItem({ id: 2, price: 20 });
  const order2 = checkout(cart, {});
  expect(order2.subtotal).toBe(30);
  expect(order2.discount).toBe(0);
});
```

This test has two Acts and mixed concerns. When `order2.subtotal` fails, is the bug in `addItem` or in `checkout`?

**Fix:** Split into two tests, each with one Act. Use the AAA comment headers until the shape is natural.

### Pitfall 7: test.each rows that are not self-describing

```js
// Hard to read on failure
test.each([
  [1, 2, 3],
  [0, 0, 0],
])("%s + %s = %s", (a, b, c) => expect(add(a, b)).toBe(c));
```

The label `"1 + 2 = 3"` is fine, but when you have six rows and they look like `"0 + 0 = 0"` in the failure report, it can be hard to find which row failed if the console truncates the output.

**Fix:** Use the object form with `$key` interpolation. The test name becomes `"add when a=1, b=2, expected=3"` or similar — more grep-friendly and readable in CI logs.

---

## Terms used

**describe block** — A named scope created by `describe(label, fn)` that groups related tests and provides a boundary for lifecycle hooks. Nesting is allowed.

**lifecycle hook** — A function (`beforeAll`, `afterAll`, `beforeEach`, `afterEach`) that Jest calls automatically at defined points in the test lifecycle. Hooks defined inside a `describe` block apply only to tests within that scope.

**beforeAll / afterAll** — Hooks that run once per `describe` scope, before or after all tests in that block. Appropriate for expensive, immutable setup.

**beforeEach / afterEach** — Hooks that run before or after every individual test in their scope. The standard choice for creating fresh fixtures and resetting shared state.

**test isolation** — The property that a test produces the same result regardless of which other tests ran before it, or whether any other tests ran at all. Isolation is the goal; lifecycle hooks and fresh fixtures are the mechanism.

**shared mutable state** — A variable or object shared across multiple tests that one or more tests can modify. The primary cause of order-dependent, non-isolated tests.

**fixture** — The starting state or object a test needs to operate on. A fresh fixture is one built anew for each test, typically in `beforeEach`.

**test.only / fit** — A modifier that causes Jest to run only the marked test(s) in a file, skipping all others. For debugging; never commit.

**test.skip / xit** — A modifier that tells Jest to skip the marked test. The test appears in the report as pending.

**test.todo** — A marker for a test that is planned but not yet written. Takes a label only, no callback.

**test.each** — A function that generates a parametrized set of tests from a data table. Each row produces one test with its own name and its own pass/fail status.

**describe.each** — Like `test.each`, but for an entire `describe` block — useful for running the same test group against multiple configurations.

**AAA (Arrange-Act-Assert)** — A structural pattern for test bodies: first build the world (Arrange), then invoke the code under test (Act), then verify the outcome (Assert). Keeps tests focused and failures easy to diagnose.

**test suite** — The entire collection of tests in a file, or more broadly all tests in a project. A well-structured suite is one where tests can run in any order without affecting each other's results.

---

## Going deeper

### What to study next

- **The failure mode this lesson is designed to prevent** — order-dependent tests — becomes much harder to spot when the shared state is a mock or a fake timer rather than a plain JavaScript object. Lesson L05 (Mocks, Spies, and the mockReturn Family) covers mock state specifically: how Jest tracks call history on a mock, and why that history must be reset between tests. The pattern is the same as here — `beforeEach` or `clearMocks: true` in config — but the symptom when you forget it is subtler: your assertion on `.mock.calls` includes calls from a test that ran three slots earlier.

- **The async dimension** — Lesson L04 (Async Testing Done Right) tackles a related isolation problem: a test that resolves its promise after the test body has already returned. The lifecycle hooks you learned here still apply — `beforeEach` can set up the async resource and `afterEach` can tear it down — but the hook itself must either return a Promise or use `async/await` for Jest to wait on it. That's the first thing to internalize when you move from synchronous fixtures to asynchronous ones.

### The bridge to L04

You now know how to organize a suite so that tests don't bleed into each other through shared mutable state. The next failure mode is subtler: a test that appears to pass because the assertion code never actually ran. When you call asynchronous code — a `fetch`, a `setTimeout`, a database query — and forget to tell Jest to wait for it, Jest grades the test before the assertion fires. The test is green. It is also completely uninformative. Lesson L04 teaches you to close that loop: the correct async patterns (`async/await`, returning a Promise, the `done` callback) and the assertion-count safety rail that catches the case where you got it wrong.
