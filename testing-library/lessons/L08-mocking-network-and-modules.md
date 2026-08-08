# Mocking the Right Layer: Network, Modules, and Boundaries
> **Mock at the edge, not the middle**: Intercepting requests at the network boundary keeps your tests honest about the full code path from component to wire.

**Tier:** Advanced  ·  **Lesson handle:** Convert a test that mocks an internal fetch hook into one that mocks responses at the network boundary instead, covering both a success and an error/empty state. Verify the component renders the real branch for each, and articulate why this catches more regressions than the hook mock did.

---

## Intuition

Picture a restaurant kitchen. The dining room is the UI. The chef (your data-fetching hook) takes orders and produces plates (data). The supplier (the network) delivers raw ingredients (API responses).

If you want to test that the kitchen correctly handles a shortage of tomatoes, you have two options:

1. **Mock the chef** — tell the test "pretend the chef produced no tomatoes." The food arrives correctly plated, but you never verify that the chef actually knows how to deal with a shortage, reads the inventory correctly, or handles the supplier's error message. The chef's logic runs zero lines of real code.

2. **Mock the supplier** — intercept the delivery truck before it reaches the back door and swap out the tomatoes for an apologetic note. Now the chef runs their full real code path: they call the supplier, receive the bad news, and have to figure out what to serve. Your test sees the real behavior of every layer between the door and the dining room.

This is the central claim of this lesson: **mock at the true edge of your system, not inside it.** When your application fetches data over HTTP, the true edge is the network. Intercepting there means your hook, your state management, your error handling, and your component's rendering logic all run for real. Mocking the hook instead skips all of that and turns your test into a thin assertion about your mock — not about your code.

The dominant tool for network-layer interception in JavaScript tests is **Mock Service Worker (MSW)**. It works by installing a request handler (in Node tests, an HTTP interceptor; in the browser, a Service Worker) that sits between your code and the real network. Your application code never knows the difference — it calls `fetch` or `axios` or any other HTTP client exactly as it would in production, and MSW silently intercepts and returns whatever response you configured.

---

## What's Actually Happening

### The problem with hook-level mocks

Consider a component that displays a list of users:

```tsx
// UserList.tsx
import { useUsers } from './hooks/useUsers';

export function UserList() {
  const { users, loading, error } = useUsers();

  if (loading) return <p>Loading...</p>;
  if (error) return <p role="alert">Failed to load users.</p>;
  if (users.length === 0) return <p>No users found.</p>;

  return (
    <ul>
      {users.map(u => (
        <li key={u.id}>{u.name}</li>
      ))}
    </ul>
  );
}
```

The naive test mocks the hook directly:

```tsx
// UserList.test.tsx — the WRONG approach
import { useUsers } from './hooks/useUsers';

jest.mock('./hooks/useUsers');

test('renders users', () => {
  (useUsers as jest.Mock).mockReturnValue({
    users: [{ id: 1, name: 'Alice' }],
    loading: false,
    error: null,
  });

  render(<UserList />);
  expect(screen.getByText('Alice')).toBeInTheDocument();
});
```

This test passes. But notice what it does **not** verify:

- Whether `useUsers` actually calls `fetch` correctly (correct URL, correct method, correct headers).
- Whether the hook correctly parses the JSON response shape that the real API returns.
- Whether your component's `loading` branch renders while the request is in flight.
- Whether an HTTP 500 from the server flows through the hook and surfaces as an `error` state that the component displays.

If you rename `useUsers` to `useUserList`, the mock breaks instantly even if behavior is identical. If the API changes its response shape and your hook fails to adapt, this test never catches it — the mock bypasses the hook entirely.

Every one of those is a regression a real user would experience. None of them are caught by the hook mock.

### What MSW does differently

When you use MSW, the call chain runs for real:

```
UserList renders
  → calls useUsers()
    → useUsers calls fetch('/api/users')
      → MSW intercepts the request
        → MSW returns { users: [{ id: 1, name: 'Alice' }] }
      → fetch resolves with that response
    → useUsers parses JSON, updates state
  → UserList re-renders with real data
→ Your assertion sees the final DOM
```

Every layer of your own code executes. The only thing that doesn't run is the real network. That is the correct boundary to mock, because the real network is external infrastructure you do not own.

```mermaid
sequenceDiagram
  participant Test
  participant UserList
  participant useUsers as useUsers hook
  participant MSW
  Test->>UserList: render()
  UserList->>useUsers: call hook
  useUsers->>MSW: fetch('/api/users')
  MSW-->>useUsers: mocked JSON response
  useUsers-->>UserList: users, loading, error
  UserList-->>Test: re-renders with real data
```
*Only the box labeled MSW is fake — every arrow above it is real application code running for real.*

### MSW architecture in tests

MSW exposes a `setupServer` function (from `msw/node`) that you configure with **request handlers**. Each handler matches a method + URL pattern and returns a mocked response. You set up a server once per test file, start it before all tests, reset handlers between tests (so one test's overrides do not bleed into the next), and close it after all tests.

```ts
import { setupServer } from 'msw/node';
import { http, HttpResponse } from 'msw';

const server = setupServer(
  http.get('/api/users', () => {
    return HttpResponse.json([{ id: 1, name: 'Alice' }]);
  })
);

beforeAll(() => server.listen());
afterEach(() => server.resetHandlers());
afterAll(() => server.close());
```

The `http` namespace provides method-specific handler factories (`http.get`, `http.post`, `http.put`, etc.). `HttpResponse` is the modern MSW API for constructing responses — check the current MSW docs for the exact version you are using, as the API has evolved across major versions.

### Module mocks: where they are legitimate

Not everything is a network call. Some true boundaries are module-level:

- **Browser APIs** that do not exist in jsdom: `window.matchMedia`, `IntersectionObserver`, `ResizeObserver`, `navigator.clipboard`.
- **Third-party SDKs** that make their own network calls or operate through side effects: analytics libraries, payment SDKs, auth providers.
- **Timer-dependent behavior**: components that rely on `setTimeout`, `setInterval`, or `Date.now()`.
- **File system / OS APIs** in server-side code.

For these, `jest.mock()` or `vi.mock()` at the module level is the right tool — not because it is convenient, but because the module **is** the boundary. You do not own the browser's `IntersectionObserver` implementation. Mocking it is correct.

The rule is: **mock what you do not own, at the point where your code hands off to something external.** For HTTP, that point is the network wire. For browser APIs, that point is the global. For timer behavior, that point is the timer API itself.

### Fake timers and async interactions

When a component has time-dependent behavior — a debounced search input, a polling interval, a toast that auto-dismisses — you need fake timers. With Vitest or Jest, you can call `vi.useFakeTimers()` / `jest.useFakeTimers()` to replace the real timer functions with synchronous stubs you can advance manually.

The tricky part is that fake timers and async Testing Library queries can conflict. If your component awaits a Promise (like a fetch) and you advance fake timers, you may need to flush microtasks explicitly. The pattern:

```ts
vi.useFakeTimers();

// After triggering an action that starts a timer:
await act(async () => {
  vi.advanceTimersByTime(3000);
});

// Now assert the timer's effect
expect(screen.queryByRole('alert')).not.toBeInTheDocument();

vi.useRealTimers();
```

Wrap timer advancement in `act` when the advancement will trigger React state updates. This is one of the few places where reaching for `act` directly is correct — you are explicitly controlling time.

---

## The Workflow (copy this)

This is the step-by-step process for migrating a hook-level mock to a network-level mock, and writing coverage for success, error, and empty states.

**1. Install and configure MSW.**

```bash
npm install --save-dev msw
```

Create a shared server setup file your tests import:

```ts
// src/test/server.ts
import { setupServer } from 'msw/node';
import { http, HttpResponse } from 'msw';

// Default handlers — the "happy path" that most tests assume
export const handlers = [
  http.get('/api/users', () => {
    return HttpResponse.json([
      { id: 1, name: 'Alice' },
      { id: 2, name: 'Bob' },
    ]);
  }),
];

export const server = setupServer(...handlers);
```

In your test setup file (configured in `jest.config.js` / `vitest.config.ts` as `setupFilesAfterFramework`):

```ts
// src/test/setup.ts
import { server } from './server';

beforeAll(() => server.listen({ onUnhandledRequest: 'error' }));
afterEach(() => server.resetHandlers());
afterAll(() => server.close());
```

Setting `onUnhandledRequest: 'error'` turns accidental real network calls into test failures rather than silent hangs. This is strongly recommended.

**2. Delete the hook mock.**

Remove the `jest.mock('./hooks/useUsers')` call and any `mockReturnValue` setup. The hook will now run for real.

**3. Write the success-state test.**

```tsx
import { render, screen } from '@testing-library/react';
import { UserList } from './UserList';

test('renders the list of users on success', async () => {
  render(<UserList />);

  // Loading state first
  expect(screen.getByText('Loading...')).toBeInTheDocument();

  // Wait for the async fetch to complete and the list to appear
  expect(await screen.findByRole('list')).toBeInTheDocument();
  expect(screen.getByText('Alice')).toBeInTheDocument();
  expect(screen.getByText('Bob')).toBeInTheDocument();
});
```

Note `findByRole` (the async variant from rung 4 and 6) — this awaits the element appearing after the network mock resolves.

**4. Write the error-state test using a one-off handler override.**

```tsx
import { http, HttpResponse } from 'msw';
import { server } from '../test/server';

test('shows an error message when the request fails', async () => {
  // Override just for this test — resetHandlers() will clean this up
  server.use(
    http.get('/api/users', () => {
      return new HttpResponse(null, { status: 500 });
    })
  );

  render(<UserList />);

  const alert = await screen.findByRole('alert');
  expect(alert).toHaveTextContent('Failed to load users.');
});
```

`server.use()` inside a test adds a one-time handler that takes precedence over the defaults. Because `resetHandlers()` runs in `afterEach`, the override is gone before the next test.

**5. Write the empty-state test.**

```tsx
test('shows a "no users" message when the list is empty', async () => {
  server.use(
    http.get('/api/users', () => {
      return HttpResponse.json([]);
    })
  );

  render(<UserList />);

  expect(await screen.findByText('No users found.')).toBeInTheDocument();
  expect(screen.queryByRole('list')).not.toBeInTheDocument();
});
```

**6. Articulate what you gained.**

After the migration, write a comment (or just say it aloud) explaining what each test now proves that the hook mock didn't:

- The success test proves `useUsers` calls the right URL, parses the response, and gives the component real data to render.
- The error test proves the component's error branch actually fires when the server returns a non-OK status — not just when a mock returns `{ error: true }`.
- The empty test proves the component correctly distinguishes "zero results" from "still loading."

---

## Produce the Artifact

Here is a complete, working test file you can adapt to your own project. It assumes a `UserList` component like the one above, with a `useUsers` hook that calls `fetch('/api/users')`.

```tsx
// UserList.test.tsx
import { render, screen } from '@testing-library/react';
import { http, HttpResponse } from 'msw';
import { server } from '../test/server';
import { UserList } from './UserList';

// No jest.mock() anywhere. The hook runs for real.

describe('UserList', () => {
  test('shows a loading indicator while the request is in flight', () => {
    render(<UserList />);
    // Synchronously check: the request hasn't resolved yet
    expect(screen.getByText('Loading...')).toBeInTheDocument();
  });

  test('renders the user list after a successful fetch', async () => {
    render(<UserList />);

    // findBy* awaits the DOM update after the mock resolves
    const list = await screen.findByRole('list');
    expect(list).toBeInTheDocument();

    const items = screen.getAllByRole('listitem');
    expect(items).toHaveLength(2);
    expect(items[0]).toHaveTextContent('Alice');
    expect(items[1]).toHaveTextContent('Bob');
  });

  test('renders an accessible error alert when the server returns 500', async () => {
    server.use(
      http.get('/api/users', () => {
        return new HttpResponse(null, { status: 500 });
      })
    );

    render(<UserList />);

    const alert = await screen.findByRole('alert');
    expect(alert).toHaveTextContent('Failed to load users.');

    // The list must not appear alongside the error
    expect(screen.queryByRole('list')).not.toBeInTheDocument();
  });

  test('renders an empty state when the API returns an empty array', async () => {
    server.use(
      http.get('/api/users', () => {
        return HttpResponse.json([]);
      })
    );

    render(<UserList />);

    expect(await screen.findByText('No users found.')).toBeInTheDocument();
    expect(screen.queryByRole('list')).not.toBeInTheDocument();
  });
});
```

And the shared server file, for completeness:

```ts
// src/test/server.ts
import { setupServer } from 'msw/node';
import { http, HttpResponse } from 'msw';

export const handlers = [
  http.get('/api/users', () => {
    return HttpResponse.json([
      { id: 1, name: 'Alice' },
      { id: 2, name: 'Bob' },
    ]);
  }),
];

export const server = setupServer(...handlers);
```

```ts
// src/test/setup.ts  (referenced in vitest.config.ts / jest.config.js)
import '@testing-library/jest-dom';
import { server } from './server';

beforeAll(() => server.listen({ onUnhandledRequest: 'error' }));
afterEach(() => server.resetHandlers());
afterAll(() => server.close());
```

---

## Pitfalls

### Pitfall 1: Forgetting `resetHandlers()` in `afterEach`

**Symptom:** An error-state test works in isolation but causes the next test to also see an error, or vice versa.

**Why it happens:** `server.use()` adds a handler that persists until manually removed. If `resetHandlers()` is not called between tests, overrides bleed across.

**Fix:** Put `afterEach(() => server.resetHandlers())` in your global setup file, not in individual test files. It should be automatic.

---

### Pitfall 2: Using `onUnhandledRequest: 'warn'` instead of `'error'`

**Symptom:** A component silently makes a real network call during tests. The test either hangs, or passes with a warning nobody notices.

**Why it happens:** `'warn'` is the MSW default for ergonomics during development. In a CI test suite, silent warnings hide real problems.

**Fix:** Use `onUnhandledRequest: 'error'` in your test setup. Every unhandled request becomes a test failure, forcing you to add a handler or fix a typo in the URL.

---

### Pitfall 3: Mocking the hook because the URL is dynamic or hard to intercept

**Symptom:** The URL includes a user ID (`/api/users/42`) and the test author doesn't know how to match it, so they fall back to mocking the hook.

**Fix:** MSW supports URL path parameters:

```ts
http.get('/api/users/:id', ({ params }) => {
  return HttpResponse.json({ id: params.id, name: 'Alice' });
});
```

And wildcards, regex patterns, and query parameters. The full matching API is in the MSW docs. Dynamic URLs are not a reason to abandon network-level mocking.

---

### Pitfall 4: Not awaiting the async result — asserting before the fetch resolves

**Symptom:** The test asserts `getByText('Alice')` synchronously and gets "unable to find element." The element does appear later, but the assertion already ran.

**Why it happens:** The mock is asynchronous (even a fast in-memory mock resolves on the next microtask tick). Synchronous `getBy*` queries see the pre-fetch DOM.

**Fix:** Use `findBy*` for elements that appear after an async operation:

```ts
expect(await screen.findByText('Alice')).toBeInTheDocument();
```

This is the `findBy` lesson from rung 6 — it's especially important once your data comes from a real (mocked) network call rather than a synchronous mock return value.

---

### Pitfall 5: Mocking module-level functions that call `fetch` internally

**Symptom:** You mock `apiClient.getUsers` directly, bypassing the request entirely.

**Why it happens:** It feels safer to control the exact return value from your own API client module. The test is fast and deterministic.

**Why it's still wrong:** The test no longer exercises the HTTP client configuration (base URL, auth headers, timeout settings). If the API client is misconfigured for a new environment, your tests won't catch it.

**Fix:** Only mock at the module level when the module truly represents an external boundary (a third-party SDK, a browser global). For your own API client wrappers, let them run — mock the network underneath them.

---

### Pitfall 6: Over-mocking third-party SDKs

**Symptom:** You mock the entire `@stripe/stripe-js` module, then assert that `stripe.createPaymentMethod` was called with the right arguments. The test passes. The actual payment form never renders.

**Why it's a trap:** You are now testing that you called a mock correctly. If Stripe's real API signature changes, or your initialization is wrong, or the form submits with a missing field, none of it is caught.

**Better approach:** Let the Stripe SDK load (or use MSW to intercept its API calls if it communicates over HTTP). Test what the user sees — "the success confirmation appears after submitting valid card details" — not "the SDK method was called."

Only fully mock a third-party SDK when it has unavoidable side effects in a test environment (like trying to initialize hardware) or when it is genuinely impossible to intercept its network calls.

---

### Pitfall 7: Fake timers conflicting with `findBy*` queries

**Symptom:** A `findByText` call times out even though the component does eventually render the expected text. The test hangs for the full timeout period before failing.

**Why it happens:** `findBy*` uses `waitFor` under the hood, which uses real `setTimeout` for its polling intervals. If you have installed fake timers and haven't advanced them, `waitFor` never ticks forward.

**Fix:** Either advance fake timers inside an `act` call before your `findBy*`, or — if the timer behavior you're testing is separate from the async data fetch — use real timers for the fetch assertions and only install fake timers for the timer-specific assertions.

Alternatively, configure your fake timer implementation to not fake `Promise` resolution — check your test runner's docs for options like `{ shouldAdvanceTime: false }` or similar knobs.

---

### Pitfall 8: Using `jest.mock()` for your own data-fetching hooks

**Symptom:** `jest.mock('./hooks/useUsers')` appears at the top of the test file, and all tests in the file are passing but none of them test real behavior.

**Why it happens:** It is the first thing most tutorials show, because it is simple to set up.

**Fix:** Delete it. If your test environment is configured correctly with MSW, your hooks will work as-is. If they do not work (e.g., because `fetch` is not available in jsdom), add a polyfill (`whatwg-fetch` or configure the test environment) rather than mocking the hook.

---

## Terms Used

**Mock Service Worker (MSW)**
A library that intercepts HTTP requests at the network level in both browser (via Service Worker) and Node.js (via HTTP interceptor) environments. Your application code calls `fetch` or any HTTP client normally; MSW intercepts before the request leaves the process.

**Request handler**
An MSW-specific term for a function that matches a method + URL pattern and returns a mock response. Defined with `http.get(url, resolver)`, `http.post(url, resolver)`, etc.

**`server.use()`**
The MSW API for adding one-off handlers inside a test. These handlers take precedence over the default handlers configured with `setupServer()`. After `server.resetHandlers()`, they are removed.

**`server.resetHandlers()`**
Removes any handlers added via `server.use()` during a test, restoring the server to its default handler set. Should be called in `afterEach`.

**`onUnhandledRequest`**
An option passed to `server.listen()` that controls what happens when a request is made that no handler matches. Setting it to `'error'` turns unhandled requests into hard failures.

**Network boundary**
The point where your application code hands off a request to infrastructure you do not own or control — in practice, where `fetch` or an equivalent HTTP client sends bytes over a socket. This is the correct layer at which to mock HTTP-dependent behavior.

**Hook-level mock**
A test strategy that replaces a data-fetching hook's implementation entirely (via `jest.mock`), bypassing all of the hook's real logic. Contrasted with network-level mocking.

**Fake timers**
A test utility (`jest.useFakeTimers()` / `vi.useFakeTimers()`) that replaces the real timer functions (`setTimeout`, `setInterval`, `Date.now`) with synchronous stubs that you advance manually. Used to test time-dependent behavior without waiting real wall-clock time.

**Path parameters**
In MSW route patterns, placeholders like `:id` in `/api/users/:id` that match any value in that segment and expose it via the `params` object in the handler resolver.

**`HttpResponse`**
The MSW utility for constructing mock HTTP responses, including status codes, headers, and body content. The exact API depends on the MSW major version — always check current docs.

**Microtask queue**
The JavaScript runtime queue that processes resolved Promises. Even an immediately-resolving mock response goes through the microtask queue, which is why assertions about post-fetch DOM state must be asynchronous.

---

## Going Deeper

### The question to keep asking

After every test you write, ask: "What layer am I mocking, and is that layer a true boundary I do not own?" If the answer is "I'm mocking my own hook" or "I'm mocking my own API client," push the mock outward until it sits at the network or the browser global — whichever is the real edge.

### Related concepts to study

**MSW browser integration:** The same handlers you write for Node tests can run in the browser via a Service Worker. This means you can use MSW to build a fully functional mock API for local development — same setup, same handlers, zero extra work. The MSW docs walk through the service worker registration process.

**Response composition:** Real APIs return different shapes for different query parameters, different users, or different application states. MSW handlers have access to the full request (URL, headers, body) so you can write conditional responses within a single handler rather than adding a new handler per test case.

**Testing authenticated routes:** If your API requires an `Authorization` header, your tests can assert that the header is present by inspecting `request.headers` inside the handler resolver and returning a 401 if it is missing. This tests your auth layer for real.

**Integration tests vs. unit tests:** The testing pyramid argument (many unit tests, few integration tests) was shaped by the cost of integration tests in older stacks. With MSW, the cost of a network-level test is nearly the same as a hook-level mock test. That changes the economics — you can afford to default to integration-level coverage for data-fetching components.

**`server.use()` for in-test state changes:** Some tests need to verify that a component re-fetches after user action (like a "Retry" button). You can call `server.use()` mid-test to change what the server returns, trigger the action, and assert the new state.

### Bridge to rung 9

You now know where to draw the mock boundary and how to write tests that cover real code paths. Rung 9 turns that knowledge into diagnostic skill: what do brittle or flaky tests look like in practice, how do you read Testing Library's error output to find the root cause, and what lint rules prevent regressions to bad habits? The anti-patterns you avoided in this lesson become a recognizable catalogue in the next.
