# Anti-Patterns, Flakiness, and Reading Failures
> **Hard-won judgment**: Recognise the ten most common Testing Library mistakes on sight, fix each in one move, and read the library's error output like a map rather than noise.

**Tier:** Expert  ·  **Lesson handle:** Take a small suite riddled with anti-patterns (test-id queries, `querySelector`, a missing `await`, an assertion inside `waitFor`) and refactor each to the idiomatic form, leaving a short note per fix on the failure it would have caused. Optionally wire up the Testing Library ESLint plugin and make the suite pass clean.

---

## Intuition

Imagine you hired a building inspector who checks whether the scaffolding is still standing rather than whether the finished walls are square. The scaffolding will come down — that is the plan — and every one of their reports will be wrong the moment the real work is done.

That is exactly what an anti-pattern test does. It reaches past the user-facing surface of the component — the roles, the visible text, the accessible names — and grabs onto scaffolding: a `data-testid` that was only there as a convenience, a CSS class that changed in a rename, a selector that works only because elements happen to nest in a particular order. The test passes today. The scaffolding comes down during a routine refactor that changes nothing a user would notice. The test turns red and you spend thirty minutes proving the app is still fine.

Flakiness is the same problem with a time dimension. A test that passes on your machine but fails in CI, or passes nine times and fails the tenth, is one that depends on ordering, timing, or leftover state — none of which the user cares about, all of which is scaffolding.

This lesson builds a mental catalogue. We will start with a component and a suite that is riddled with every common mistake, then refactor each one with a note explaining the failure it would eventually have caused. At the end we wire up the ESLint plugin that catches most of these mistakes before the test even runs.

---

## What's actually happening

### Why tests grow anti-patterns

Anti-patterns enter a suite through three doors.

**Speed.** `data-testid` is faster to type than figuring out the right role and accessible name. `container.querySelector('.submit-btn')` is faster than reading the priority ladder. These are short-term shortcuts that compound into long-term maintenance debt.

**Unfamiliarity with async.** JavaScript's event loop is not obvious. A developer who does not know that `userEvent` methods return promises, or that state updates after a fetch need `findBy`, will eventually write a test that asserts before the component has finished responding. The test passes — once, by accident, on a fast machine — and gets committed.

**Copying examples without understanding.** `act()` appears in React's own documentation and in many older tutorials. Developers wrap things in it defensively to silence warnings without understanding what the warning actually means. The wrapping hides the symptom without fixing the underlying problem.

### The mechanism of flakiness

A flaky test has a hidden dependency. The usual suspects:

- **Timing**: a `waitFor` whose retry window is just barely long enough on a developer's machine but not in CI under load.
- **Order**: a test that relies on module-level state left behind by a previous test — a mock that was not reset, a timer that was not cleared, a global variable that was mutated.
- **Non-determinism inside `waitFor`**: putting side effects (state mutations, API calls) inside the `waitFor` callback causes them to run multiple times, because `waitFor` retries the entire callback until it stops throwing. If the side effect succeeds on the first run but the assertion fails, the side effect runs again on the second retry, now triggering a double-fetch or a state collision.

### How Testing Library's error output works

When a query fails, Testing Library prints:

1. **The query that failed** — `Unable to find an accessible element with the role "button" and name "Submit"`.
2. **The full rendered DOM** — a formatted HTML tree of everything currently mounted.

The DOM printout is the most valuable part. It tells you exactly what is in the document at the moment the query ran. If you expected a button and the DOM shows a `<div>` with no role, you know the problem is in the markup. If the button is there but its text is slightly different from what you queried, you can see the mismatch. If the DOM is empty, the component did not render.

Reading the error output first — before reaching for `screen.debug()` — is almost always enough to diagnose the problem.

---

## The workflow (copy this)

1. **Run the suite and capture the first failure.** Do not fix everything at once. Fix the loudest failure, re-run, fix the next.
2. **Read the printed DOM before touching any code.** Identify whether the element is missing, present-but-wrong, or present-but-not-yet-rendered.
3. **Classify the anti-pattern** using the catalogue below. Each has a one-move fix.
4. **Apply the fix and state what failure it prevented.** This is not just documentation hygiene — naming the failure you prevented is the mental act that makes the lesson stick.
5. **Run `eslint` with the Testing Library plugin** to catch anything you missed. Treat lint errors as failures.
6. **Verify the suite is stable** by running it three times in a row. A test that passes once but sometimes fails is not fixed.

---

## Produce the artifact

Below is the component under test, followed by the anti-pattern-riddled suite, followed by the fully refactored suite with a fix note on every change.

### The component: `LoginForm`

```tsx
// LoginForm.tsx
import { useState } from 'react';

interface Props {
  onSuccess: (user: { name: string }) => void;
}

export function LoginForm({ onSuccess }: Props) {
  const [email, setEmail] = useState('');
  const [password, setPassword] = useState('');
  const [error, setError] = useState<string | null>(null);
  const [loading, setLoading] = useState(false);

  async function handleSubmit(e: React.FormEvent) {
    e.preventDefault();
    setLoading(true);
    setError(null);

    try {
      const res = await fetch('/api/login', {
        method: 'POST',
        body: JSON.stringify({ email, password }),
        headers: { 'Content-Type': 'application/json' },
      });

      if (!res.ok) {
        const { message } = await res.json();
        setError(message);
      } else {
        const user = await res.json();
        onSuccess(user);
      }
    } finally {
      setLoading(false);
    }
  }

  return (
    <form onSubmit={handleSubmit} aria-label="Login">
      <label htmlFor="email">Email</label>
      <input
        id="email"
        type="email"
        value={email}
        onChange={(e) => setEmail(e.target.value)}
      />

      <label htmlFor="password">Password</label>
      <input
        id="password"
        type="password"
        value={password}
        onChange={(e) => setPassword(e.target.value)}
      />

      <button type="submit" disabled={loading}>
        {loading ? 'Signing in…' : 'Sign in'}
      </button>

      {error && (
        <p role="alert" data-testid="login-error">
          {error}
        </p>
      )}
    </form>
  );
}
```

---

### The anti-pattern suite (before)

Read through this carefully. Count the problems before you read the refactored version.

```tsx
// LoginForm.anti-pattern.test.tsx
import { render, screen, fireEvent, waitFor, act } from '@testing-library/react';
import userEvent from '@testing-library/user-event';
import { LoginForm } from './LoginForm';

// Anti-pattern A: no mock for fetch — tests will hit the real network
//                 or fail unpredictably depending on the environment.

const noop = jest.fn();

test('renders the form', () => {
  const { container } = render(<LoginForm onSuccess={noop} />);

  // Anti-pattern B: container.querySelector — bypasses the accessibility layer.
  const emailInput = container.querySelector('#email');
  const passwordInput = container.querySelector('#password');
  const submitBtn = container.querySelector('button[type="submit"]');

  expect(emailInput).toBeInTheDocument();
  expect(passwordInput).toBeInTheDocument();
  expect(submitBtn).toBeInTheDocument();
});

test('allows typing into fields', () => {
  render(<LoginForm onSuccess={noop} />);

  // Anti-pattern C: fireEvent instead of userEvent for realistic typing.
  fireEvent.change(screen.getByTestId('email-input'), {
    target: { value: 'user@example.com' },
  });

  // Anti-pattern D: getByTestId as the primary query strategy.
  // Note: the component doesn't even have data-testid="email-input",
  // so this test fails silently for the wrong reason.
  expect(screen.getByTestId('email-input')).toHaveValue('user@example.com');
});

test('shows loading state while submitting', async () => {
  render(<LoginForm onSuccess={noop} />);

  // Anti-pattern E: missing await on userEvent — the click is not awaited,
  // so the assertion runs before the state update.
  userEvent.click(screen.getByText('Sign in'));

  expect(screen.getByText('Signing in…')).toBeInTheDocument();
});

test('shows error on failed login', async () => {
  // Anti-pattern A revisited: still no fetch mock.
  render(<LoginForm onSuccess={noop} />);

  await userEvent.type(screen.getByLabelText('Email'), 'bad@example.com');
  await userEvent.type(screen.getByLabelText('Password'), 'wrongpass');
  await userEvent.click(screen.getByRole('button', { name: 'Sign in' }));

  // Anti-pattern F: assertion inside waitFor alongside other assertions.
  // If the first assertion passes but the second fails, waitFor will retry,
  // potentially triggering side effects again.
  await waitFor(() => {
    expect(screen.getByTestId('login-error')).toBeInTheDocument();
    expect(screen.getByTestId('login-error')).toHaveTextContent('Invalid credentials');
  });
});

test('calls onSuccess on good login', async () => {
  render(<LoginForm onSuccess={noop} />);

  await userEvent.type(screen.getByLabelText('Email'), 'user@example.com');
  await userEvent.type(screen.getByLabelText('Password'), 'correctpass');

  // Anti-pattern G: unnecessary act() wrapper around an already-awaited userEvent.
  await act(async () => {
    await userEvent.click(screen.getByRole('button', { name: 'Sign in' }));
  });

  // Anti-pattern H: asserting on implementation detail — noop.mock.calls[0][0]
  // is fine, but the test below also checks internal call count, coupling
  // the test to how many times the mock happened to be called.
  expect(noop.mock.calls.length).toBe(1);
  await waitFor(() => {
    expect(noop).toHaveBeenCalledWith({ name: 'Test User' });
  });
});

test('error disappears after correcting credentials', async () => {
  // Anti-pattern I: leaky state — noop is declared at module scope and never
  // reset between tests. call counts accumulate across the file.
  render(<LoginForm onSuccess={noop} />);
  // ... rest of test elided
});
```

---

### The refactored suite (after)

Every change is annotated inline. Read the fix notes — they are the lesson.

```tsx
// LoginForm.test.tsx
import { render, screen, waitFor } from '@testing-library/react';
import userEvent from '@testing-library/user-event';
// FIX (Anti-pattern A): Import a network-interception library.
// msw (Mock Service Worker) is the idiomatic choice for React projects.
// It intercepts at the network level, so the component's fetch call
// goes through real headers, real JSON parsing, and real error paths.
import { http, HttpResponse } from 'msw';
import { setupServer } from 'msw/node';
import { LoginForm } from './LoginForm';

// FIX (Anti-pattern A): Define a server that intercepts /api/login.
// The default handler returns a success response. Individual tests
// that need error paths override it with server.use().
const server = setupServer(
  http.post('/api/login', () =>
    HttpResponse.json({ name: 'Test User' })
  )
);

beforeAll(() => server.listen());
// FIX (Anti-pattern I): Reset handlers after every test so overrides
// from one test cannot bleed into the next.
afterEach(() => {
  server.resetHandlers();
  // If onSuccess were declared at module scope we would also call
  // jest.clearAllMocks() here. It is now declared per-test instead (see below).
});
afterAll(() => server.close());

// Helper: creates a fresh mock per test, avoiding shared mutable state.
function setup() {
  const onSuccess = jest.fn();
  const user = userEvent.setup();
  render(<LoginForm onSuccess={onSuccess} />);
  return { onSuccess, user };
}

test('renders the form fields and submit button', () => {
  setup();

  // FIX (Anti-pattern B): Replace container.querySelector with role/label queries.
  // These queries verify the element is accessible, not merely present in the DOM.
  // A <div> with no role would pass querySelector but fail getByRole, catching
  // markup regressions that matter to screen-reader users.
  expect(screen.getByLabelText('Email')).toBeInTheDocument();
  expect(screen.getByLabelText('Password')).toBeInTheDocument();
  expect(screen.getByRole('button', { name: 'Sign in' })).toBeInTheDocument();
});

test('allows typing into fields', async () => {
  const { user } = setup();

  // FIX (Anti-pattern C + D): Use userEvent (realistic typing) and query by label.
  // fireEvent.change fires only the change event — it does not fire keydown,
  // keypress, keyup, beforeinput, or input, all of which real users trigger.
  // Components with onKeyDown handlers or input masks will behave differently
  // under fireEvent than under a real browser, giving false confidence.
  // getByLabelText ties the query to the label element, which also verifies
  // the htmlFor / id wiring is correct — a real accessibility requirement.
  await user.type(screen.getByLabelText('Email'), 'user@example.com');
  expect(screen.getByLabelText('Email')).toHaveValue('user@example.com');
});

test('shows loading state while the request is in-flight', async () => {
  // Slow down the mock so the loading state is observable.
  server.use(
    http.post('/api/login', async () => {
      await new Promise((r) => setTimeout(r, 100));
      return HttpResponse.json({ name: 'Test User' });
    })
  );

  const { user } = setup();

  // FIX (Anti-pattern E): Await the userEvent call.
  // userEvent methods in v14+ return a promise. Without await, the click
  // dispatches but the test's assertion runs synchronously before React
  // has processed the event and scheduled a re-render. The test passes
  // by coincidence when the machine is slow enough that the microtask
  // queue flushes before the assertion, and fails on fast CI runners.
  await user.click(screen.getByRole('button', { name: 'Sign in' }));

  // Now safe to assert the loading state was shown at some point.
  // Because we slowed the request, the button text transitions to 'Signing in…'
  // synchronously after the click, before the response arrives.
  expect(screen.getByRole('button', { name: 'Signing in…' })).toBeDisabled();
});

test('shows an error message on failed login', async () => {
  // Override the default success handler with a 401 error.
  server.use(
    http.post('/api/login', () =>
      HttpResponse.json({ message: 'Invalid credentials' }, { status: 401 })
    )
  );

  const { user } = setup();

  await user.type(screen.getByLabelText('Email'), 'bad@example.com');
  await user.type(screen.getByLabelText('Password'), 'wrongpass');
  await user.click(screen.getByRole('button', { name: 'Sign in' }));

  // FIX (Anti-pattern F): Use findBy instead of waitFor + assertion cluster.
  // findBy is syntactic sugar for waitFor(() => getBy(...)) but with a single,
  // clean assertion. Putting multiple assertions inside one waitFor callback
  // causes the entire callback — including any side effects it contains — to
  // re-run on each retry. If the first assertion passes but the second fails,
  // the callback retries, potentially double-triggering API calls or state
  // mutations. Keep waitFor callbacks to a single assertion, or use findBy.
  const errorMessage = await screen.findByRole('alert');
  expect(errorMessage).toHaveTextContent('Invalid credentials');

  // FIX (Anti-pattern D continued): The component renders role="alert" on the
  // error paragraph. We query by role instead of by data-testid. This verifies
  // that screen-reader users will actually hear the announcement.
});

test('calls onSuccess with the user object on successful login', async () => {
  const { user, onSuccess } = setup();

  await user.type(screen.getByLabelText('Email'), 'user@example.com');
  await user.type(screen.getByLabelText('Password'), 'correctpass');

  // FIX (Anti-pattern G): Remove the act() wrapper.
  // userEvent.setup() already wraps every interaction in act() internally.
  // Adding another layer does not help and signals to the reader that something
  // unusual is happening — a false alarm that degrades code legibility.
  // When you see act() in test code, ask: is this silencing a real warning,
  // or is it cargo-culted from an old tutorial?
  await user.click(screen.getByRole('button', { name: 'Sign in' }));

  // FIX (Anti-pattern H): Assert on observable outcomes, not call counts.
  // expect(mock.mock.calls.length).toBe(1) is fragile if the component ever
  // calls onSuccess in a useEffect that fires twice in React Strict Mode.
  // toHaveBeenCalledWith asserts the meaningful thing: what data was delivered.
  await waitFor(() => {
    expect(onSuccess).toHaveBeenCalledWith({ name: 'Test User' });
  });
});

test('error disappears when the user corrects credentials and resubmits', async () => {
  // First request: fail.
  server.use(
    http.post('/api/login', () =>
      HttpResponse.json({ message: 'Invalid credentials' }, { status: 401 }),
      { once: true }
    )
  );
  // Second request (after once handler exhausts): succeeds via default handler.

  const { user, onSuccess } = setup();

  await user.type(screen.getByLabelText('Email'), 'user@example.com');
  await user.type(screen.getByLabelText('Password'), 'wrongpass');
  await user.click(screen.getByRole('button', { name: 'Sign in' }));

  await screen.findByRole('alert'); // error is shown

  // Clear the password field and retype the correct one.
  await user.clear(screen.getByLabelText('Password'));
  await user.type(screen.getByLabelText('Password'), 'correctpass');
  await user.click(screen.getByRole('button', { name: 'Sign in' }));

  // Assert the error is gone. queryBy (not getBy) is correct here:
  // we expect absence, and getBy would throw if the element is missing,
  // making the assertion tautologically pass before the async removal completes.
  await waitFor(() => {
    expect(screen.queryByRole('alert')).not.toBeInTheDocument();
  });

  expect(onSuccess).toHaveBeenCalledWith({ name: 'Test User' });
});
```

---

## The anti-pattern catalogue

Work through these one by one. Each entry states the pattern, the symptom it produces, and the one-move fix.

### 1. `getByTestId` as the default query

**Pattern.** Every query reaches for `data-testid`. Elements have test IDs added to them during development purely to make tests easier to write.

**Symptom.** Tests pass through refactors that break real users. A `<button>` that loses its accessible name (a common regression) will still have its `data-testid`. The test stays green. A screen-reader user loses access to the button. Nobody finds out until a user reports it.

The other symptom: `data-testid` couples tests to internal naming conventions. When an element is renamed or split, every `getByTestId` for it breaks — not because the feature broke, but because a developer changed a private label.

**Fix.** Use `getByRole` with `{ name: '...' }` as the default. Demote `getByTestId` to the last resort, used only for elements that genuinely have no accessible role or label and where adding one is not possible.

---

### 2. `container.querySelector` and direct DOM traversal

**Pattern.** The test destructures `{ container }` from `render()` and uses `container.querySelector('.some-class')` or `container.children[0]` to navigate the DOM.

**Symptom.** The query couples to CSS classes, DOM depth, or element order — all of which change during styling refactors that have no user-facing effect. The test breaks; the developer spends time updating selectors instead of fixing real bugs.

CSS classes in particular are dangerous because many tools (CSS Modules, Tailwind, styled-components) generate hashed or utility class names that change without notice. A selector that works today is silently invalidated tomorrow.

**Fix.** Always go through `screen`. If you cannot find the element with `screen`, the problem is either the query strategy (try a different role or label) or the markup (add an accessible name). Either way, fixing it improves the real product.

---

### 3. `fireEvent` instead of `userEvent` for interaction

**Pattern.** The test fires `fireEvent.click(button)` or `fireEvent.change(input, { target: { value: '...' } })` to simulate user input.

**Symptom.** `fireEvent` dispatches exactly one synthetic event. A real user click dispatches `pointerover`, `pointerenter`, `mouseover`, `mouseenter`, `pointermove`, `mousemove`, `pointerdown`, `mousedown`, `focus`, `pointerup`, `mouseup`, `click` — and that is before any `keydown`/`keyup` cycle if the user pressed Enter. Components with hover states, focus rings, or input masks behave differently under `fireEvent` than under a real browser. The test passes but the component fails in production.

**Fix.** Use `userEvent.setup()` at the top of the test (or `beforeEach`) and call `user.click()`, `user.type()`, `user.clear()`, etc. Always `await` these calls — they return promises.

---

### 4. Missing `await` on `userEvent` calls

**Pattern.** `userEvent.click(button)` without `await`.

**Symptom.** This is the most common source of intermittent test failures. The click dispatches but React's state update has not been processed yet when the assertion runs. On a slow machine, the microtask queue flushes fast enough that the test accidentally passes. On a fast machine or in CI, it fails. The failure is intermittent, making it hard to reproduce and even harder to diagnose.

**Fix.** Always `await` every `userEvent` method call. Lint rule `testing-library/no-await-sync-events` will catch `await` on methods that do not return promises (the wrong direction), but the missing-await direction requires discipline or code review. Consider enabling `@typescript-eslint/no-floating-promises` to catch un-awaited promise returns generally.

---

### 5. Multiple assertions inside a single `waitFor` callback

**Pattern.**
```tsx
await waitFor(() => {
  expect(a).toBeInTheDocument();
  expect(b).toHaveTextContent('...');
});
```

**Symptom.** `waitFor` retries the entire callback on each interval until all assertions pass or the timeout expires. If `a` passes but `b` fails, the callback re-runs. Any side effect inside the callback — a mock call, a state mutation — executes again. In practice this causes double-API-calls, double-renders, and assertion failures that only appear when the timing is slightly off.

**Fix.** One of two moves: use `findBy` when you want to wait for an element to appear (it is `waitFor(() => getBy(...))` with a cleaner API), or split into multiple `waitFor` calls with a single assertion each. Prefer `findBy` for the element-appearance case.

---

### 6. Unnecessary `act()` wrappers

**Pattern.** `act()` is wrapped around an already-awaited `userEvent` call, or around a `render` call that does not trigger async state updates.

**Symptom.** The test does not break — `act()` wrapping something that is already wrapped in `act()` is redundant but not harmful. The real damage is cognitive: readers assume `act()` is there for a reason. They start copying the pattern. Eventually a test wraps an already-working async chain in `act()` and the extra layer hides a real warning about an un-wrapped update somewhere else in the component tree.

The other symptom: `act()` is sometimes used to suppress a warning without understanding it. The warning says "an update to X inside a test was not wrapped in act()." The correct response is to find the state update and ensure the test awaits it properly. Wrapping in `act()` can silence the warning while leaving the underlying race condition in place.

**Fix.** Remove `act()` from every location where it wraps an awaited `userEvent` call. Treat any remaining `act()` in a test as a code smell requiring a comment explaining why it is there.

---

### 7. Asserting absence with `getBy`

**Pattern.**
```tsx
expect(screen.getByRole('alert')).not.toBeInTheDocument();
```

**Symptom.** `getBy` throws immediately if the element is not found — before `toBeInTheDocument` even runs. The error message is "Unable to find an accessible element…" rather than a helpful assertion failure. The test technically passes (because the thrown error is caught by the test runner as a failure, not because the assertion ran), but the failure output is confusing.

More dangerously: if the element is present but `getBy` throws for a different reason (wrong role name, typo), the test appears to "pass" in the sense that the exception matches what the developer expected — but it is testing the wrong thing.

**Fix.** Use `queryBy` when asserting absence. `queryBy` returns `null` if nothing matches, allowing `.not.toBeInTheDocument()` to be the thing that fails.

---

### 8. Leaky state between tests

**Pattern.** A mock function is declared at module scope and never reset between tests. Or a test sets a value on `window` or `localStorage` and does not clean it up. Or an MSW handler is added in one test and never removed.

**Symptom.** Tests pass in isolation but fail when run together. The failure is usually a call count that is off by one, or a state that should have been empty but is not. The failure is also order-dependent, meaning it disappears when you run a single file but appears when you run the full suite — the classic CI-only failure.

**Fix.** Three-part solution:
- Declare mocks inside `beforeEach` or inside each test, not at module scope.
- Call `jest.clearAllMocks()` or `jest.resetAllMocks()` in `afterEach`.
- Use `server.resetHandlers()` after each test when using MSW.

---

### 9. Brittle exact-text matching on dynamic or localised strings

**Pattern.**
```tsx
expect(screen.getByText('Showing 1–10 of 247 results')).toBeInTheDocument();
```

**Symptom.** The test breaks when the total count changes (because a new fixture was added), when the locale changes hyphen style, or when a designer changes "Showing" to "Displaying". None of these changes affect whether the feature works correctly for users.

**Fix.** Match the stable, meaningful part of the text using a partial match or a regex:
```tsx
expect(screen.getByText(/247 results/i)).toBeInTheDocument();
```
Or query by role and assert only the role's presence, not the full label text.

---

### 10. Asserting on implementation details (call counts, internal state)

**Pattern.** `expect(mock.mock.calls.length).toBe(1)`. Or accessing `component.state()` (in Enzyme-era code). Or asserting that a particular function was called with a particular internal data structure.

**Symptom.** React Strict Mode calls effects twice in development. A refactor that correctly memoises a callback may change the call count without changing the user-facing outcome. The test breaks; the feature is fine.

**Fix.** Assert on the user-visible result of the call, not the count. `toHaveBeenCalledWith({ name: 'Test User' })` asserts that the right data reached the right boundary. That is the meaningful thing.

---

## Wiring up the ESLint plugin

Install once; prevent regressions forever.

```bash
npm install --save-dev eslint-plugin-testing-library eslint-plugin-jest-dom
```

In your ESLint config (flat config style — check the plugin's current docs for the exact shape, as config formats change):

```js
// eslint.config.js (flat config)
import testingLibrary from 'eslint-plugin-testing-library';
import jestDom from 'eslint-plugin-jest-dom';

export default [
  // ... your other config
  {
    files: ['**/*.test.{ts,tsx,js,jsx}'],
    plugins: {
      'testing-library': testingLibrary,
      'jest-dom': jestDom,
    },
    rules: {
      ...testingLibrary.configs.react.rules,
      ...jestDom.configs.recommended.rules,

      // Enforce role/label over test-id
      'testing-library/no-node-access': 'error',
      'testing-library/prefer-screen-queries': 'error',
      'testing-library/no-container': 'error',

      // Enforce awaiting async utilities
      'testing-library/await-async-utils': 'error',
      'testing-library/await-async-queries': 'error',
      'testing-library/no-unnecessary-act': 'warn',

      // Enforce absence assertions use queryBy
      'testing-library/prefer-presence-queries': 'error',
    },
  },
];
```

After wiring this in, running `eslint` on the anti-pattern suite before refactoring will flag:

- `no-node-access` on `container.querySelector`
- `no-container` on destructuring `container` from `render`
- `await-async-queries` on un-awaited `findBy` calls
- `no-unnecessary-act` on the wrapping act
- `prefer-presence-queries` if `queryBy` is used where `getBy` was intended (and vice versa)

This is the lint-and-fix loop: write a test, run lint, fix violations, re-run tests. The plugin encodes the priority ladder and async rules mechanically, so the discipline does not depend on everyone having read the documentation.

---

## Reading Testing Library's error output

When a query fails, the output looks like this:

```
TestingLibraryElementError: Unable to find an accessible element with the role
"button" and name "Sign in"

Ignored nodes: comments, <script />, <style />
Here are the accessible roles:

  heading:

    Name "Login":
    <form
      aria-label="Login"
    />

  textbox:

    Name "Email":
    <input
      id="email"
      type="email"
      value=""
    />

    Name "Password":
    <input
      id="password"
      type="password"
      value=""
    />

  button:

    Name "Signing in…":
    <button
      disabled=""
      type="submit"
    />
```

Notice what this output tells you: there IS a button, but its name is "Signing in…" not "Sign in". The component is in loading state — the test clicked the button, the request started, and then the assertion ran before the request finished. The fix is `await screen.findByRole('button', { name: 'Sign in' })` to wait for loading to complete, or to structure the test to assert on the loading state and then wait for completion.

The roles listing also shows you every queryable role in the document. When you are unsure what role an element has, read this output and it tells you exactly.

### Using `screen.debug()` strategically

`screen.debug()` prints the same DOM as the error output, but on demand. Use it when:

- The test is passing but you suspect it is testing the wrong element.
- You want to see what is rendered at a specific moment during the test.
- The error output is truncated and you need the full tree.

Limit output to a subtree by passing an element: `screen.debug(screen.getByRole('form'))`. Do not leave `screen.debug()` calls in committed code — treat them as temporary `console.log` equivalents.

### The `logRoles` helper

Testing Library exports a `logRoles` function that accepts a DOM element and prints every accessible role it contains. It is the same information as the error output, but available at any point during a test:

```tsx
import { logRoles } from '@testing-library/dom';

test('debug accessible roles', () => {
  const { container } = render(<LoginForm onSuccess={() => {}} />);
  logRoles(container); // prints all roles to the console
});
```

Use this when you are writing a query for the first time and are unsure what role and name the element exposes.

---

## Diagnosing a flaky test systematically

When a test fails intermittently, run this protocol:

1. **Run the test in isolation** (`--testNamePattern` or `.only`). If it still flakes, the problem is within the test itself (a timing issue or a non-deterministic mock). If it stops flaking, the problem is cross-test pollution.

2. **Check for shared mutable state** at module scope. Mock functions, module-level variables, `localStorage`, `window` properties. Reset everything in `afterEach`.

3. **Check for missing awaits.** Add `await` to every `userEvent` call and every `findBy` query. A missing `await` is the single most common cause of intermittent failures.

4. **Check `waitFor` callbacks for side effects.** If there is any state mutation, API call, or mock call inside a `waitFor` callback, move it out. The callback should contain only assertions.

5. **Run the test three times in a row** (`--repeat` or a shell loop). Flakiness that appears only occasionally requires many runs to surface. If it fails on run 3 but not on run 1 or 2, you have not fixed it yet.

6. **Check for timer interactions.** Components that use `setTimeout` or `setInterval` need `jest.useFakeTimers()` and explicit `jest.runAllTimers()` calls, or they can leave async callbacks firing into the next test.

---

## Pitfalls

**Pitfall: Replacing `getByTestId` everywhere at once without verifying the component's accessibility.**
When you demote a `data-testid` query to `getByRole`, the test may fail because the element has no ARIA role at all — it is a `<div>` or a `<span>` used semantically. The temptation is to add another `data-testid` or to use `getByText`. The correct fix is to add the right semantic element or explicit role to the markup. This is more work upfront but it genuinely improves the component.

**Pitfall: `userEvent.setup()` called inside a `waitFor` callback.**
`userEvent.setup()` creates a new user-event instance with its own clipboard, pointer, and keyboard state. It should be called once per test, not inside an assertion loop.

**Pitfall: Using `findBy` for elements that are present synchronously.**
`findBy` always waits at least one tick before resolving, even if the element is immediately in the DOM. For synchronous assertions, `getBy` is both correct and slightly faster. `findBy` is for elements that appear asynchronously.

**Pitfall: Forgetting `server.resetHandlers()` when using MSW.**
If a test overrides a handler with `server.use()` and the test fails before the `afterEach` cleanup, the override persists into the next test. Always place `server.resetHandlers()` in `afterEach`, not in `afterAll`.

**Pitfall: Treating the ESLint plugin as a replacement for understanding.**
The plugin catches mechanical violations but not semantic ones. A test that queries by role with the wrong name, or that asserts a passing condition that cannot ever fail, will pass the linter and still give false confidence. The catalogue of anti-patterns here is the understanding layer; the linter is the enforcement layer. Both are required.

---

## Terms used

**anti-pattern** — A recurring approach that appears to work but produces a specific class of failure or maintenance problem over time.

**flaky test** — A test that passes and fails non-deterministically without any change to the code under test, typically due to timing, ordering, or shared mutable state.

**`container.querySelector`** — Direct DOM access via a CSS selector, bypassing the `screen` abstraction and the accessibility layer.

**`fireEvent`** — Testing Library's low-level event dispatcher that fires a single synthetic event. Contrast with `userEvent`, which dispatches the full sequence of events a real user interaction produces.

**`userEvent.setup()`** — The factory that creates a configured `userEvent` instance in v14+. Each call creates an independent instance with its own pointer and keyboard state.

**leaky state** — State from one test that persists into a subsequent test, causing failures that depend on test execution order.

**`waitFor` callback** — The function passed to `waitFor` that Testing Library retries on each interval. It should contain only assertions, never side effects.

**`logRoles`** — A Testing Library utility that prints every accessible role and name in a DOM subtree, identical to the information in the error output.

**`eslint-plugin-testing-library`** — The official ESLint plugin that enforces Testing Library's idiomatic usage rules mechanically, at lint time.

**`eslint-plugin-jest-dom`** — The companion ESLint plugin that enforces idiomatic use of `@testing-library/jest-dom` matchers (e.g., preferring `toBeInTheDocument()` over `toBeTruthy()`).

**MSW (Mock Service Worker)** — A library that intercepts HTTP requests at the network level using a Service Worker in browsers and Node's `http` module interceptor in tests. The idiomatic replacement for mocking `fetch` or `axios` directly.

**`server.resetHandlers()`** — The MSW method that removes all runtime handler overrides added via `server.use()`, restoring the baseline handler set defined at setup time.

---

## Going deeper

The anti-patterns in this lesson all stem from the same root: reaching inside the implementation instead of observing the user-facing surface. Each fix moved the test closer to something a human would actually do.

**Study next:**

- **MSW documentation** (mswjs.io): the full handler API, `once` handlers, response composition, and the browser integration for development-mode mocking alongside tests.
- **`@testing-library/user-event` changelog for v14`**: the switch from synchronous to asynchronous methods is documented in the migration guide; understanding why the API changed cements the underlying model.
- **`eslint-plugin-testing-library` rule reference**: read each rule's rationale. The rules are short; the rationale paragraphs are the lesson.
- **React Strict Mode and double-invocation**: understand which lifecycle methods and effects React intentionally calls twice in development, so you can write tests that are stable under Strict Mode rather than fighting it.

**Bridge to L10 — Architecting a Maintainable, Framework-Agnostic Suite:**
Once you can reliably write and fix a single test, the next challenge is scale: how do you ensure that a team of eight engineers writing hundreds of tests all follow the same conventions? L10 answers this by moving from individual tests to the harnesses, shared render utilities, boundary decisions, and lint configurations that make the user-centric philosophy automatic rather than voluntary.
