# Async UI: findBy, waitFor, and Taming act() Warnings

> **Test the UI you ship, not a frozen snapshot of it**: async tests must wait for the DOM to reflect reality before asserting.

**Tier:** Intermediate  ·  **Lesson handle:** Test a component that fetches and renders data — assert a loading state, await the resolved content with `findBy`, then assert the loader is gone with `waitForElementToBeRemoved`. Reproduce an `act()` warning by forgetting an `await`, then fix it.

---

## Intuition

Picture a restaurant kitchen. You place an order (fire a network request), and you are given a ticket number (a loading spinner appears). At some point the kitchen calls your number, a tray of food arrives at your table (data renders), and the ticket is torn up (the spinner disappears).

If a health inspector walked in and immediately checked whether your food was sitting at the table — the instant after you ordered, before the kitchen had a chance to cook anything — they would conclude the restaurant fails to deliver food. That conclusion is wrong; the inspector just did not wait.

That is precisely what a synchronous `getBy` does when you point it at content that depends on a network request. The element is not there *yet*. The test fails for the wrong reason, or worse, it passes vacuously because it checked at the wrong moment and missed a real problem.

Testing Library's async primitives are the mechanism by which your test becomes a patient observer: it watches the DOM, waits until the expected element appears (or disappears, or satisfies some condition), and only then records a result. The inspector waits for the food, checks it properly, and gives you a verdict you can trust.

---

## What's actually happening

### The event-loop gap

React (and every other modern UI framework) does not synchronously flush all state updates in response to a single event. When a component fires `fetch()` in a `useEffect`, that request leaves the JavaScript thread. Control returns to the event loop. Eventually — after one or more microtask and macrotask boundaries — the promise resolves, state is updated, and React schedules a re-render. That re-render itself may be batched.

A synchronous test assertion runs *before* any of that settling happens. By the time you call `getByText('Alice')`, the component is still showing its loading state, because the fake network response has not yet arrived and been processed.

### How Testing Library's async helpers work

All three async helpers share the same underlying machinery: they poll the DOM on a short interval, re-running a callback each tick, until either the callback stops throwing or a timeout elapses (at which point the test fails with a useful message). The interval and timeout are configurable but the defaults are intentionally generous so that CI environments do not produce spurious failures.

**`findBy*` queries** (e.g., `findByRole`, `findByText`) are the simplest case. They wrap a `getBy*` query in that polling loop and return a promise that resolves to the element. Use them whenever you are waiting for a single element to appear.

```
findByRole('heading', { name: /welcome/i })
// equivalent to:
waitFor(() => getByRole('heading', { name: /welcome/i }))
```

**`waitFor`** accepts an arbitrary callback and retries it until it does not throw. Use it when the thing you are asserting is not simply "an element exists" — for example, when you need to check a count, a combined set of assertions, or a value inside an element.

**`waitForElementToBeRemoved`** accepts either an element reference or a callback returning an element, and resolves once that element is no longer in the document. It is the correct way to assert disappearance. Do not use `waitFor(() => expect(spinner).not.toBeInTheDocument())` — `waitForElementToBeRemoved` provides a better error message and cleaner intent.

### What `act()` actually is

React ships a testing helper called `act()`. Its contract is: "run this block of code, then flush all pending state updates and effects before returning." When you call `act()` correctly, React guarantees the DOM is stable after the call.

When state updates happen *outside* an `act()` boundary — meaning React scheduled a re-render, but nothing told the test framework to wait for it — React logs a warning:

```
Warning: An update to MyComponent inside a test was not wrapped in act(...).
```

This is not noise. It is React telling you: "the DOM you are about to assert on may not reflect all my pending work." The fix is almost never to wrap things in `act()` manually. The fix is to properly `await` the user-event calls or async queries that trigger the updates. Both `@testing-library/user-event` and all `findBy*`/`waitFor` helpers already wrap their work in `act()` internally — when you await them, you automatically satisfy React's bookkeeping.

The warning is a diagnostic: it tells you there is an unresolved async operation somewhere in your test. Hunt it down; do not suppress it.

### Fake timers and async helpers

When you use Jest's fake timers (`jest.useFakeTimers()`), the polling loop inside `waitFor` and `findBy*` stalls — because those helpers use real-time `setTimeout` internally, and fake timers intercept `setTimeout`. If you need fake timers *and* async queries in the same test, you must advance the timers manually (`jest.runAllTimers()` or `jest.advanceTimersByTime(...)`) inside a `waitFor` callback, or configure Testing Library to use fake timers explicitly (check the current docs for the `asyncWrapper` configuration option). This is an edge case; most data-fetching tests do not need fake timers at all.

---

## The workflow (copy this)

Follow this sequence every time you write an async UI test.

**1. Set up a realistic but controlled async boundary.**
Mock the network layer, not the React hook or the module. MSW (Mock Service Worker) is the idiomatic choice; a simple `jest.spyOn(global, 'fetch')` works for quick cases. Return a resolved promise that delivers the test data.

**2. Render the component.**
```js
render(<UserProfile userId="42" />);
```

**3. Assert the loading state synchronously.**
The loading indicator should be present immediately after render, before any async work completes. Use `getBy*` — no awaiting, because the spinner is there *right now*.
```js
expect(screen.getByRole('status', { name: /loading/i })).toBeInTheDocument();
// or simply:
expect(screen.getByText(/loading/i)).toBeInTheDocument();
```

**4. Await the resolved content with `findBy*`.**
Do not `waitFor` + `getBy` for a single element's appearance. `findBy*` is the one-liner:
```js
const heading = await screen.findByRole('heading', { name: /alice/i });
expect(heading).toBeInTheDocument();
```

**5. Assert the loading indicator is gone with `waitForElementToBeRemoved`.**
Grab the spinner element *before* it disappears (step 3 already found it), then pass it to `waitForElementToBeRemoved` — or pass a callback that queries for it. In practice, if `findBy*` in step 4 already succeeded, the spinner is likely already gone; the explicit removal assertion is most valuable when the spinner and the content overlap briefly.
```js
// Option A: grab element reference first, then wait
const spinner = screen.getByText(/loading/i);
await screen.findByRole('heading', { name: /alice/i });
await waitForElementToBeRemoved(spinner);

// Option B: callback form (safer if the element disappears before you grab it)
await waitForElementToBeRemoved(() => screen.queryByText(/loading/i));
```

**6. Make any remaining synchronous assertions.**
After steps 4–5, the DOM is stable. Use `getBy*` freely.
```js
expect(screen.getByText('alice@example.com')).toBeInTheDocument();
expect(screen.queryByRole('status')).not.toBeInTheDocument();
```

**Decision rule summary:**
| Situation | Tool |
|---|---|
| Waiting for a single element to appear | `findBy*` |
| Waiting for a condition or multiple assertions | `waitFor` |
| Asserting an element disappears | `waitForElementToBeRemoved` |
| Asserting absence of something that was never there | `queryBy*` (synchronous, no waiting needed) |

---

## Produce the artifact

Below is the complete worked example. The component is a `UserProfile` card that fetches a user by ID and renders their name and email, showing a loading spinner while the fetch is in flight.

### The component under test

```jsx
// UserProfile.jsx
import { useState, useEffect } from 'react';

export function UserProfile({ userId }) {
  const [user, setUser] = useState(null);
  const [loading, setLoading] = useState(true);
  const [error, setError] = useState(null);

  useEffect(() => {
    let cancelled = false;
    fetch(`/api/users/${userId}`)
      .then((res) => {
        if (!res.ok) throw new Error('Not found');
        return res.json();
      })
      .then((data) => {
        if (!cancelled) {
          setUser(data);
          setLoading(false);
        }
      })
      .catch((err) => {
        if (!cancelled) {
          setError(err.message);
          setLoading(false);
        }
      });
    return () => { cancelled = true; };
  }, [userId]);

  if (loading) return <p role="status" aria-label="Loading user">Loading…</p>;
  if (error)   return <p role="alert">{error}</p>;

  return (
    <section aria-label="User profile">
      <h1>{user.name}</h1>
      <p>{user.email}</p>
    </section>
  );
}
```

```mermaid
stateDiagram-v2
  [*] --> Loading
  Loading --> Success: fetch resolves ok
  Loading --> Error: fetch resolves not-ok or rejects
  Success --> [*]
  Error --> [*]
```
*The component is in exactly one of these states at a time — the test's job is to observe each transition, not just the final one.*

### The test file

```jsx
// UserProfile.test.jsx
import { render, screen, waitForElementToBeRemoved } from '@testing-library/react';
import { UserProfile } from './UserProfile';

// ---------------------------------------------------------------------------
// Minimal fetch mock — replace with MSW in a real project
// ---------------------------------------------------------------------------
function mockFetch(data, { ok = true, delay = 0 } = {}) {
  return jest.spyOn(global, 'fetch').mockImplementation(() =>
    new Promise((resolve) =>
      setTimeout(
        () =>
          resolve({
            ok,
            json: () => Promise.resolve(data),
          }),
        delay
      )
    )
  );
}

afterEach(() => jest.restoreAllMocks());

// ---------------------------------------------------------------------------
// Test 1: happy path — loading state → resolved content → spinner gone
// ---------------------------------------------------------------------------
test('shows a loading indicator, then renders the user profile', async () => {
  mockFetch({ name: 'Alice Nakamura', email: 'alice@example.com' });

  render(<UserProfile userId="42" />);

  // Step 3 — loading state is present synchronously
  expect(screen.getByRole('status', { name: /loading user/i })).toBeInTheDocument();

  // Step 4 — await the resolved content
  const heading = await screen.findByRole('heading', { name: /alice nakamura/i });
  expect(heading).toBeInTheDocument();
  expect(screen.getByText('alice@example.com')).toBeInTheDocument();

  // Step 5 — spinner is gone
  expect(screen.queryByRole('status')).not.toBeInTheDocument();
});

// ---------------------------------------------------------------------------
// Test 2: using waitForElementToBeRemoved explicitly
// ---------------------------------------------------------------------------
test('removes the loading indicator once data arrives', async () => {
  mockFetch({ name: 'Bob Okafor', email: 'bob@example.com' });

  render(<UserProfile userId="99" />);

  // Grab spinner reference before it disappears
  const spinner = screen.getByRole('status', { name: /loading user/i });

  // Wait for the spinner to leave the DOM
  await waitForElementToBeRemoved(spinner);

  // Now assert the resolved state
  expect(screen.getByRole('heading', { name: /bob okafor/i })).toBeInTheDocument();
});

// ---------------------------------------------------------------------------
// Test 3: error path
// ---------------------------------------------------------------------------
test('shows an error message when the fetch fails', async () => {
  mockFetch(null, { ok: false });

  render(<UserProfile userId="bad-id" />);

  const alert = await screen.findByRole('alert');
  expect(alert).toHaveTextContent(/not found/i);
});

// ---------------------------------------------------------------------------
// Test 4: WRONG — reproducing the act() warning, then fixing it
// ---------------------------------------------------------------------------

// BROKEN version — do not copy this:
// test('broken: missing await causes act() warning', () => {     // <-- no async
//   mockFetch({ name: 'Carol', email: 'carol@example.com' });
//   render(<UserProfile userId="7" />);
//   // The fetch resolves after this test function returns.
//   // React updates state in a re-render that has no act() wrapper.
//   // You will see: "Warning: An update to UserProfile inside a test
//   // was not wrapped in act(...)."
// });

// FIXED version:
test('fixed: awaiting findBy resolves the act() warning', async () => {
  mockFetch({ name: 'Carol Lindqvist', email: 'carol@example.com' });

  render(<UserProfile userId="7" />);

  // Awaiting findBy gives React time to settle the fetch-driven re-render
  // inside an act() boundary that Testing Library manages for us.
  await screen.findByRole('heading', { name: /carol lindqvist/i });

  // No act() warning — all state updates have been accounted for.
  expect(screen.getByText('carol@example.com')).toBeInTheDocument();
});
```

### Running the tests

```bash
npx jest UserProfile.test.jsx --verbose
```

Expected output — all four tests green, zero `act()` warnings in the console.

---

## Pitfalls

### Pitfall 1: Using `getBy*` for content that loads asynchronously

```js
// Wrong
const heading = screen.getByRole('heading', { name: /alice/i }); // throws immediately

// Right
const heading = await screen.findByRole('heading', { name: /alice/i });
```

`getBy*` throws synchronously if the element is not yet present. Swap it for `findBy*` and `await` the result.

---

### Pitfall 2: Putting multiple assertions inside `waitFor`

```js
// Fragile
await waitFor(() => {
  expect(screen.getByText('Alice')).toBeInTheDocument();
  expect(screen.getByText('alice@example.com')).toBeInTheDocument();
});
```

`waitFor` retries the entire callback on each tick. If the first assertion passes but the second throws, the callback is retried from scratch. This can mask partial renders or create confusing failure messages. The fix is to use `findBy*` to wait for the anchor element, then assert everything else synchronously:

```js
// Correct
await screen.findByText('Alice');
expect(screen.getByText('alice@example.com')).toBeInTheDocument();
```

A secondary rule: never perform *side effects* (calling functions, mutating state) inside a `waitFor` callback. The callback may be invoked many times.

---

### Pitfall 3: Using `waitFor` to assert absence of something that was never there

```js
// Wrong — this resolves immediately and proves nothing
await waitFor(() =>
  expect(screen.queryByText(/error/i)).not.toBeInTheDocument()
);
```

If the element never existed, this assertion passes instantly — before any async work has had a chance to introduce it. Use `waitForElementToBeRemoved` only for elements that *were* present and should leave. For elements that should never appear, wait for the positive case first, then assert absence synchronously.

```js
// Correct pattern
await screen.findByRole('heading'); // wait for success state
expect(screen.queryByText(/error/i)).not.toBeInTheDocument(); // then assert absence
```

---

### Pitfall 4: Forgetting `await` on `findBy*`

```js
// Wrong — returns a Promise<HTMLElement>, not an HTMLElement
const heading = screen.findByRole('heading'); // missing await
expect(heading).toBeInTheDocument(); // always passes — a Promise is truthy
```

This test will pass even if the element never appears, because a `Promise` object is always truthy. Always `await` `findBy*` queries. TypeScript catches this if your test functions are typed as `async` — the compiler will flag using a `Promise<HTMLElement>` where an `HTMLElement` is expected.

---

### Pitfall 5: Wrapping things in `act()` manually to silence warnings

```js
// Tempting but wrong
await act(async () => {
  render(<UserProfile userId="1" />);
  await screen.findByRole('heading');
});
```

Manually reaching for `act()` is almost never the right move. It papers over the symptom (the warning) without fixing the cause (an un-awaited async operation). When you see an `act()` warning, ask: "what async operation completes after my test function thinks it is done?" Then `await` that operation properly — either via `findBy*`, `waitFor`, or by awaiting the user-event call that triggers it.

The one legitimate case for manual `act()` is when you are testing a hook in isolation with `renderHook` and need to trigger an imperative update. Even then, `@testing-library/react`'s `act` re-export is preferred over React's raw one because it adds framework-specific flushing.

---

### Pitfall 6: Not cleaning up after fake timers

If you use `jest.useFakeTimers()` and forget to restore real timers between tests, subsequent tests that rely on `findBy*` or `waitFor` will time out — because the polling interval never fires. Always pair fake timer setup with teardown:

```js
beforeEach(() => jest.useFakeTimers());
afterEach(() => jest.useRealTimers());
```

---

### Pitfall 7: Setting a `waitFor` timeout too short

In CI, especially on slower machines or under load, the default timeout may occasionally be tight for network-heavy components. Resist the urge to set `{ timeout: 100 }` to make tests fail faster — it makes them flaky. If a component genuinely takes longer to resolve in CI, either mock more aggressively (so there is no real I/O) or increase the timeout globally in your Testing Library configuration. Never tighten timeouts as a debugging shortcut.

---

## Terms used

**`findBy*`**
An async query variant that wraps the corresponding `getBy*` query in a polling loop. Returns a `Promise<HTMLElement>` that resolves once the element appears or rejects after a timeout. Use for: "wait for this element to appear."

**`waitFor`**
An async helper that retries an arbitrary callback until it stops throwing, or rejects after a timeout. Use for: "wait until this condition is true." Do not put side effects or multiple assertions inside the callback.

**`waitForElementToBeRemoved`**
An async helper that accepts an element reference or a query callback and resolves once that element is no longer in the document. Use for: "assert this element disappears."

**`act()`**
A React testing utility that wraps a block of code and flushes all pending state updates and effects before returning. Testing Library's async helpers wrap their work in `act()` automatically; manually reaching for it is usually a sign of a missing `await`.

**`act()` warning**
A console message React emits when a state update occurs outside an `act()` boundary. It signals that the DOM may not be stable when the test's assertions run. The fix is to properly `await` the async operation that triggered the update, not to suppress the warning.

**Polling loop**
The internal mechanism shared by `findBy*` and `waitFor`. The callback is executed repeatedly on a short interval until it succeeds or the timeout elapses. The interval and timeout are configurable via Testing Library's `configure()`.

**Fake timers**
A Jest feature that replaces native timer functions (`setTimeout`, `setInterval`, etc.) with synchronous, manually-advanceable equivalents. Incompatible with Testing Library's async helpers by default; requires careful configuration if both are needed in the same test.

**Loading state**
The intermediate UI state a component renders while an async operation is in flight. Testing it synchronously (step 3 of the workflow) verifies that users always get feedback immediately, even on slow connections.

**Race condition (in tests)**
A flaky test failure caused by assertions running before the DOM has settled. Cured by using `findBy*`, `waitFor`, or `waitForElementToBeRemoved` rather than synchronous queries against async content.

---

## Going deeper

**Immediate next step — the MSW upgrade.** The fetch mock in this lesson is a minimal `jest.spyOn`. For real projects, replace it with [Mock Service Worker (MSW)](https://mswjs.io/). MSW intercepts requests at the network level (via a Service Worker in the browser, or a Node interceptor in tests) rather than replacing the `fetch` global. This means your tests exercise your actual fetch/axios/SWR/React Query code paths, not a stubbed version. A component that accidentally calls the wrong URL will fail in an MSW test but silently pass with a global `fetch` mock.

**Study next: Rung 7 — Accessibility-Driven Selectors as a Forcing Function.** You have seen throughout this lesson that async tests lean heavily on role-based queries (`findByRole`, `findByText`, etc.). The next rung explains why those queries are not just convenient — they are a structural forcing function that surfaces inaccessible markup before real users encounter it. When `findByRole('heading')` cannot find your resolved content, it often means the heading is not semantically a heading, which means screen readers cannot navigate to it either. Testing Library's query layer and the accessibility tree turn out to be the same thing viewed from different angles.
