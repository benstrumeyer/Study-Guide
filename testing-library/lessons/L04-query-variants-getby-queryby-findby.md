# Query Variants: getBy, queryBy, findBy, and the All- Forms

> **Pick the right variant or your test lies to you**: each of the six query variants has a distinct failure contract — choose wrong and you get false positives, silent misses, or confusing error messages.

**Tier:** Novice  ·  **Lesson handle:** Write three assertions against the same component — one proving presence (getBy), one proving absence (queryBy + not.toBeInTheDocument), one matching a list (getAllBy + length check) — and witness the error-message difference when getBy fails versus queryBy.

---

## Intuition

Imagine you are a hotel concierge. A guest asks you three different questions:

1. "Is the pool open?" — You walk to the pool, confirm it is open, and report back. If the pool is *closed* or *doesn't exist*, you say so loudly. Silence means success.
2. "Is the sauna closed?" — You check, and if the sauna is indeed *absent* or locked, you shrug and say "nope, not there." You do not panic.
3. "Can you find my reservation? It might take a moment to pull up." — You say "Give me a second" and wait while the system loads. Once it appears, you hand it over.

Those three modes — assert presence and throw loudly, assert absence and stay calm, wait and retry — are precisely the three query variant families in Testing Library:

- **getBy** — expect the element to be here *right now*; throw a descriptive error if it is not.
- **queryBy** — look for the element; return `null` calmly if absent; do not throw.
- **findBy** — look for the element, but wait for it to appear; return a Promise that rejects if it never shows up.

Each family also has an **All** counterpart (`getAllBy`, `queryAllBy`, `findAllBy`) that returns an array instead of a single element.

Six variants. Two axes: *how many* (one vs. all) × *what happens when the expectation isn't met* (throw, return null, wait). Master this matrix and you will never reach for the wrong tool again.

---

## What's Actually Happening

### The three-by-two matrix

```
                  Single match        Multiple matches
──────────────────────────────────────────────────────
Sync / must exist   getBy             getAllBy
Sync / may be absent queryBy          queryAllBy
Async / will appear findBy            findAllBy
```

Every query you have learned — `getByRole`, `getByLabelText`, `getByText`, etc. — is really a *query type* sitting at the intersection of a **query method** (Role, LabelText, Text, …) and a **variant** (get, query, find). The variant controls behavior on success and failure; the method controls *what* you are looking for.

### Exact failure semantics

**getBy**

- Finds zero elements → throws immediately with a detailed error message that includes the full DOM subtree.
- Finds more than one element → also throws, telling you there were multiple matches.
- Finds exactly one element → returns that element.

This makes `getBy` your default workhorse for asserting that something *is* on the screen. The loud failure is a feature: it tells you exactly what went wrong without any extra assertion.

**queryBy**

- Finds zero elements → returns `null`. No throw.
- Finds more than one element → throws (same as `getBy`).
- Finds exactly one element → returns that element.

The null return is the entire point of `queryBy`. It is the *only* variant that lets you write `expect(element).toBeNull()` or `expect(element).not.toBeInTheDocument()` without a try/catch. If you use `getBy` to assert absence and the element truly is absent, you do not get a clean assertion failure — you get an ugly thrown error that obscures what you were testing.

**findBy**

- Returns a Promise.
- Internally calls the equivalent `getBy` repeatedly (using a `MutationObserver` plus polling) until the element appears or a timeout elapses.
- Resolves with the element once found.
- Rejects with the same detailed error as `getBy` if the timeout expires.

`findBy` is the async presence assertion. It is what you reach for when an element will appear *after* a state update — a data fetch, an animation completing, a form submission response. You always `await` it.

**getAllBy / queryAllBy / findAllBy**

Same failure contracts as their single counterparts, with two differences:

- They return an *array* of matched elements instead of a single node.
- `getAllBy` and `findAllBy` throw if *zero* elements match (same loud error). `queryAllBy` returns an empty array instead.

So `queryAllBy` is the only variant that cleanly gives you a zero-length array. Every other "All" variant requires at least one match.

### How error messages differ

This is load-bearing knowledge. When `getBy` throws, the error message contains:

1. The query you ran (e.g., `getByRole('button', { name: /submit/i })`).
2. The full rendered DOM subtree at the time of failure, indented for readability.
3. A suggestion to use `screen.debug()` or the Testing Playground URL.

When `queryBy` returns `null` and you then write `expect(result).not.toBeNull()`, the failure message is a standard Jest/Vitest matcher failure — much quieter, showing just the received value (`null`) and the expected constraint. No DOM dump. This is intentional: the DOM dump is for "I expected to find X but could not locate it." When you are asserting absence, you already *know* the element is not there; you do not need the DOM tree.

Understanding this asymmetry helps you read test output like a detective, not a guessing game.

### Matching options: exact, normalizer, string/regex/function

Every query method accepts a *text matcher* as its first positional argument (or inside an options object). That matcher can be:

- A **string** — by default, a case-sensitive, full-string match. `getByText('Save')` will not match `'Save changes'`.
- A **regular expression** — case-insensitive partial match is idiomatic here. `getByText(/save/i)` matches `'Save changes'`, `'save draft'`, etc.
- A **function** — receives the full text content and the element node, returns a boolean. Maximum flexibility.

The `exact` option (default `true`) modifies string matching only. Setting `exact: false` makes a string match behave like a case-insensitive substring match — useful, but use it sparingly because it can match things you did not intend.

The `normalizer` option lets you replace the built-in text normalization (which trims and collapses whitespace). You typically do not need this unless your component has genuinely unusual whitespace handling.

```js
// string — exact by default
screen.getByText('Save');             // matches ONLY "Save"
screen.getByText('Save', { exact: false }); // matches "Save changes", "Auto-save", etc.

// regex — partial and case-insensitive idiom
screen.getByText(/save/i);

// function — total control
screen.getByText((content, element) =>
  element.tagName === 'BUTTON' && content.startsWith('Save')
);
```

---

## The Workflow (copy this)

Here is the repeatable procedure for choosing and applying the right variant. Do this until it is instinct.

**Step 1 — Ask: does this element exist in the DOM right now?**

- Yes, synchronously → start with `getBy`.
- No, it should be absent → you must use `queryBy`.
- It will appear asynchronously → use `findBy` (and `await` it).

**Step 2 — Ask: do I expect one element or many?**

- One → plain variant (`getBy`, `queryBy`, `findBy`).
- Multiple → `All` variant (`getAllBy`, `queryAllBy`, `findAllBy`).

```mermaid
flowchart TD
  A["Element you're asserting on"] --> B{"When does it exist?"}
  B -->|"Right now, synchronously"| C{"One match or many?"}
  B -->|"Should be absent"| D["queryBy / queryAllBy"]
  B -->|"Appears asynchronously"| E{"One match or many?"}
  C -->|"One"| F["getBy"]
  C -->|"Many"| G["getAllBy"]
  E -->|"One"| H["await findBy"]
  E -->|"Many"| I["await findAllBy"]
```
*Two questions — existence timing, then match count — settle every variant choice.*

**Step 3 — Write the assertion, not just the query.**

`getBy` queries are self-asserting — the throw *is* the failure. But for `queryBy`, you still need an explicit matcher:

```js
// Wrong: this query returns null but you never assert on it
const el = screen.queryByRole('alert');

// Right: make the assertion explicit
expect(screen.queryByRole('alert')).not.toBeInTheDocument();
// or equivalently:
expect(screen.queryByRole('alert')).toBeNull();
```

**Step 4 — Read the error message top-to-bottom when a test fails.**

- `TestingLibraryElementError: Unable to find an element...` — a `getBy` or `findBy` threw. The DOM dump below tells you what *was* rendered.
- A matcher failure (`Expected: null / Received: <div...>`) — a `queryBy` assertion failed. The element *was* present when you expected it not to be.
- `Error: found multiple elements with...` — your single-match query (`getBy`/`queryBy`) matched more than one node. Switch to an `All` variant or tighten the query.

**Step 5 — Resist the urge to suppress.**

Never wrap a query in `try/catch` to silence errors. Never use `queryBy` where you mean `getBy` just to avoid the throw — you will turn a meaningful test failure into a silent `null` that passes assertions incorrectly. The variant's failure mode is information.

---

## Produce the Artifact

The component under test — a small shopping cart summary:

```jsx
// CartSummary.jsx
export function CartSummary({ items, checkoutReady }) {
  return (
    <section aria-label="Cart summary">
      <h2>Your Cart</h2>
      {items.map((item) => (
        <div key={item.id} role="listitem">
          {item.name}
        </div>
      ))}
      {checkoutReady && (
        <button>Proceed to checkout</button>
      )}
      {items.length === 0 && (
        <p role="status">Your cart is empty</p>
      )}
    </section>
  );
}
```

Now write three focused assertions, each exercising a different variant:

```jsx
// CartSummary.test.jsx
import { render, screen } from '@testing-library/react';
import { CartSummary } from './CartSummary';

const SAMPLE_ITEMS = [
  { id: 1, name: 'Wireless headphones' },
  { id: 2, name: 'USB-C hub' },
  { id: 3, name: 'Mechanical keyboard' },
];

// --- Assertion 1: getBy — prove the heading exists ---
test('renders the cart heading', () => {
  render(<CartSummary items={SAMPLE_ITEMS} checkoutReady={false} />);

  // getByRole throws immediately if the heading is absent.
  // No explicit expect needed for presence — the throw IS the failure.
  const heading = screen.getByRole('heading', { name: /your cart/i });

  // But we often add a soft assertion too, for clarity in the report:
  expect(heading).toBeInTheDocument();
});

// --- Assertion 2: queryBy — prove the button is absent ---
test('does not show the checkout button when not ready', () => {
  render(<CartSummary items={SAMPLE_ITEMS} checkoutReady={false} />);

  // queryBy returns null instead of throwing — the ONLY safe way to
  // assert an element is absent.
  const checkoutButton = screen.queryByRole('button', {
    name: /proceed to checkout/i,
  });

  expect(checkoutButton).not.toBeInTheDocument();
  // Equivalent alternative: expect(checkoutButton).toBeNull();
});

// --- Assertion 3: getAllBy — prove multiple items rendered ---
test('renders all cart items', () => {
  render(<CartSummary items={SAMPLE_ITEMS} checkoutReady={false} />);

  // getAllBy returns an array; throws if zero matches.
  const listItems = screen.getAllByRole('listitem');

  expect(listItems).toHaveLength(SAMPLE_ITEMS.length); // 3
});
```

### Now break something intentionally — read the errors

Run the tests. Then make each one fail on purpose and read the output.

**Break assertion 1** — change the heading text in the component to `'Shopping Bag'`, then run:

```
TestingLibraryElementError: Unable to find an accessible element with the role "heading"
and name `/your cart/i`

Here are the accessible elements by role:

  heading:

    Name "Shopping Bag":
    <h2 />

<section
  aria-label="Cart summary"
>
  <h2>
    Shopping Bag
  </h2>
  ...
</section>
```

The full DOM dump appears. You can see *exactly* what was rendered. The error message even tells you there was a heading, just with the wrong name.

**Break assertion 2** — change `checkoutReady={false}` to `checkoutReady={true}` so the button *is* present when the test expects it absent:

```
expect(received).not.toBeInTheDocument()

Received element is in the document:
  <button>Proceed to checkout</button>
```

Notice: no DOM dump. Just a focused matcher failure. The element was found; your absence assertion was wrong. This is the quiet, targeted signal you want for an absence test.

**Break assertion 3** — render only two items but expect three:

```
expect(received).toHaveLength(expected)

Expected length: 3
Received length: 2
Received array: [<div />, <div />]
```

Again: focused, no DOM dump. You know the count was off.

Each error type is telling you something different. Internalize which variant produces which shape of output.

---

### Bonus: the queryBy-vs-getBy trap in action

This is the most common mistake novices make. Suppose you try to assert absence using `getBy`:

```js
// WRONG — do not do this
test('checkout button is absent (broken version)', () => {
  render(<CartSummary items={SAMPLE_ITEMS} checkoutReady={false} />);

  // getBy throws if not found — so when the button IS absent,
  // this line throws an error instead of cleanly failing an assertion.
  const btn = screen.getByRole('button', { name: /proceed to checkout/i });
  expect(btn).not.toBeInTheDocument(); // never reached
});
```

When you run this, you get a `TestingLibraryElementError` that looks like the *query* failed, not the *assertion*. You spend five minutes convinced your selector is wrong — but the query is fine. The element is absent as expected; you just used the wrong variant. Switch to `queryBy` and the test works correctly.

---

### Bonus: demonstrating the All- forms

```jsx
// What if zero items are passed?
test('queryAllBy returns empty array for zero items', () => {
  render(<CartSummary items={[]} checkoutReady={false} />);

  // queryAllBy never throws — safe to check length === 0
  const listItems = screen.queryAllByRole('listitem');
  expect(listItems).toHaveLength(0);
});

test('getAllBy throws on zero items', () => {
  render(<CartSummary items={[]} checkoutReady={false} />);

  // getAllBy WILL throw because there are no listitems
  expect(() => screen.getAllByRole('listitem')).toThrow();
  // (In practice you would not write this test — use queryAllBy instead)
});
```

The takeaway: `queryAllBy` is to `getAllBy` what `queryBy` is to `getBy`. For zero-count assertions, always reach for the `query` family.

---

## Pitfalls

### Pitfall 1 — Using getBy to assert absence

**The mistake:**
```js
const el = screen.getByRole('alert');
expect(el).not.toBeInTheDocument(); // never reached — getBy already threw
```

**The fix:** Use `queryBy` for any assertion involving absence.
```js
expect(screen.queryByRole('alert')).not.toBeInTheDocument();
```

**Why it matters:** With `getBy`, the throw is the failure — it is loud and produces a DOM dump. That dump is helpful when an element *should* be present but is not. When you are asserting absence, the element *correctly* is not there, so `getBy` throws for the wrong reason, producing a misleading error.

---

### Pitfall 2 — Forgetting to await findBy

**The mistake:**
```js
// findBy returns a Promise — this assertion is testing the Promise object itself, not the element
const el = screen.findByRole('status');
expect(el).toBeInTheDocument(); // passes trivially — el is a Promise, not null
```

**The fix:** Always `await` `findBy` queries.
```js
const el = await screen.findByRole('status');
expect(el).toBeInTheDocument();
```

**Why it matters:** A Promise is a truthy object. `expect(promise).toBeInTheDocument()` may not throw (depending on your matcher setup), giving you a false-green test. The element was never actually checked.

---

### Pitfall 3 — Using queryBy where you mean getBy

**The mistake:**
```js
// Typo: intended getBy but wrote queryBy
const heading = screen.queryByRole('heading', { name: /dashboard/i });
heading.click(); // TypeError: Cannot read properties of null
```

**The fix:** `getBy` for elements you expect to be present. `queryBy` only for absence assertions.

**Why it matters:** `queryBy` returns `null` silently. If the element is missing for the wrong reason (e.g., a bug in your component), you get a `TypeError` on the next line instead of a clean "element not found" error. `getBy` would have given you a precise failure with a DOM dump.

---

### Pitfall 4 — Using getAllBy when the count might be zero

**The mistake:**
```js
// getAllBy throws if count === 0
const warnings = screen.getAllByRole('alert');
expect(warnings).toHaveLength(0); // never reached — getAllBy already threw
```

**The fix:** Use `queryAllBy` when zero is a valid expected count.
```js
const warnings = screen.queryAllByRole('alert');
expect(warnings).toHaveLength(0);
```

---

### Pitfall 5 — Overly broad string matchers creating multiple matches

**The mistake:**
```js
// "Save" appears in "Save draft" AND "Save and publish" buttons
screen.getByText('Save'); // throws: found multiple elements
```

**The fix:** Use a more specific matcher — exact string, a tighter regex, or add a `name` option:
```js
screen.getByRole('button', { name: /save and publish/i });
// or use the All form and be explicit about count:
expect(screen.getAllByText(/save/i)).toHaveLength(2);
```

---

### Pitfall 6 — Using exact: false too liberally

**The mistake:**
```js
screen.getByText('Add', { exact: false });
// matches "Add to cart", "Add coupon", "Add address", "Additional info"...
```

**The fix:** Prefer a targeted regex over `exact: false`. A regex forces you to be explicit about what you are matching:
```js
screen.getByRole('button', { name: /^add to cart$/i }); // anchored, unambiguous
```

---

### Pitfall 7 — Wrapping queries in try/catch to "handle" failures

**The mistake:**
```js
let el;
try {
  el = screen.getByRole('alert');
} catch {
  el = null;
}
expect(el).toBeNull();
```

**The fix:** This is exactly what `queryBy` is for. Never suppress a Testing Library error with try/catch in test code — you lose the diagnostic information.
```js
expect(screen.queryByRole('alert')).toBeNull();
```

---

## Terms Used

**getBy**
A synchronous query variant that returns the matched element if found, or throws a `TestingLibraryElementError` with a DOM dump if zero or more than one element matches.

**queryBy**
A synchronous query variant that returns the matched element if found, or `null` if not found. Throws only when multiple matches exist. The correct choice for asserting absence.

**findBy**
An asynchronous query variant that returns a Promise. Internally polls (using `MutationObserver` and a timeout) until the element appears in the DOM or the timeout expires. Must be `await`ed. The correct choice for elements that appear after an async operation.

**getAllBy**
A synchronous query variant like `getBy` but returns an array of all matching elements. Throws if zero elements match.

**queryAllBy**
A synchronous query variant like `queryBy` but returns an array of all matching elements, or an empty array if none match. Never throws on zero results.

**findAllBy**
An asynchronous query variant like `findBy` but resolves with an array. Must be `await`ed. Throws (rejects) if zero elements are found before the timeout.

**text matcher**
The argument passed to a query method to specify what to look for. Can be a string (exact match by default), a regular expression, or a function `(content, element) => boolean`.

**exact option**
A boolean query option (default `true`) that controls whether a string text matcher requires a full, case-sensitive match (`true`) or a case-insensitive substring match (`false`).

**normalizer option**
A function option that replaces Testing Library's built-in whitespace normalization logic for a specific query call.

**TestingLibraryElementError**
The error class thrown by `getBy`/`getAllBy`/`findBy`/`findAllBy` on failure. Its message includes the rendered DOM subtree and the query that was attempted.

**not.toBeInTheDocument()**
A jest-dom matcher (from `@testing-library/jest-dom`) that asserts the given element is not present in the document. Works correctly with `null` (from `queryBy`) — it will not throw. The idiomatic way to assert absence.

**MutationObserver**
The browser API that `findBy` uses internally to watch for DOM changes, allowing it to detect when a new element appears without continuous polling.

---

## Going Deeper

You have now internalized the full variant matrix. Every future query you write will snap into place: reach for `getBy` by default, `queryBy` for absence, `findBy` for async, and the `All` forms for lists.

The natural next question is: once you have the right element in hand, how do you *do* something with it? Asserting that a button exists is useful; asserting that clicking it changes the UI is useful in a completely different way. That is the domain of the next rung.

**Rung 5 — Simulating Interaction: user-event vs fireEvent** takes everything you have learned about querying and adds the action layer. You will learn why the library provides two interaction APIs, why one of them simulates the full browser event sequence (pointer down, focus, pointer up, click, blur) and the other fires a single synthetic event — and why that difference matters enormously for tests that involve focus management, keyboard navigation, and controlled inputs.

The principle you carry forward: just as picking the wrong query variant can give you a false-passing test, picking the wrong interaction primitive can let bugs slip through that only appear in a real browser. Fidelity at every layer — querying, interacting, asserting — is what makes a test suite worth trusting.
