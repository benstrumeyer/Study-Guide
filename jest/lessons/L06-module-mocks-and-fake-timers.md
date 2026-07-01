# Module Mocks and Fake Timers
> **Control the graph and the clock**: Replace whole modules at the boundary and advance time without sleeping — so your tests are instant, deterministic, and side-effect-free.

**Tier:** Intermediate  ·  **Lesson handle:** Replace a network module with a manual `__mocks__` implementation, then test a debounced function using fake timers — advancing the clock instead of sleeping — so the test runs instantly and deterministically.

---

## Intuition

Imagine you are rehearsing a play. You have a scene where a character phones the fire brigade, and another scene where you need to show the passage of three hours in thirty seconds of stage time.

You do not actually call the fire brigade during rehearsal. You cast a fellow actor to answer a phone offstage — someone who says the right lines on cue, reliably, every take. That is a **module mock**: a stand-in that speaks the same interface as the real thing but is under your total control.

And you do not wait three real hours for the sunrise scene. The stage manager advances the lighting rig in one lever pull. That is **fake timers**: the clock is a variable you own, not a river you swim against.

These two techniques — controlling the module graph and controlling the clock — eliminate the two biggest sources of slow, flaky tests:

1. **Real I/O** (network calls, file reads, database queries) that makes tests slow and dependent on external state.
2. **Real time** (`setTimeout`, `setInterval`, `Date.now()`) that makes tests either slow (sleeping the real duration) or untestable (the callback fires at an unpredictable moment).

Once you own both of these, the world your code runs in during tests is a stage you built. You decide what happens, when it happens, and what gets returned.

---

## What's Actually Happening

### How `jest.mock()` Works: Hoisting

When you write:

```js
jest.mock('./api-client');
```

Jest does not simply run that line when execution reaches it. It **hoists** the call to the top of the file — before any `import` or `require` statements — using a Babel transform (or Jest's own SWC transform). This is not a JavaScript language feature; it is a compile-time rewrite that Jest performs on your test file.

The practical consequence: `jest.mock()` calls are always in effect before your imports resolve. This means you can write:

```js
import { fetchUser } from './api-client'; // this already gets the mock
jest.mock('./api-client');
```

and it works, even though the `jest.mock()` line appears below the import. Under the hood, by the time the module loader runs, the mock registration is already in place.

**Why this matters:** If you try to use a variable from the module scope inside `jest.mock()` factory, you will hit the hoisting wall:

```js
const myFake = jest.fn(); // defined at module scope
jest.mock('./api-client', () => ({
  fetchUser: myFake, // ReferenceError: myFake is not defined yet at hoist time
}));
```

The factory runs at hoist time, before `myFake` is initialized. The fix: prefix the variable name with `mock` — Jest makes an exception for identifiers starting with `mock`:

```js
const mockFetchUser = jest.fn();
jest.mock('./api-client', () => ({
  fetchUser: mockFetchUser, // allowed because name starts with "mock"
}));
```

### The Module Registry

Jest maintains an internal module registry — a cache of resolved modules — separately per test file. When you call `jest.mock('some-module')`, Jest registers a replacement in that registry. Every subsequent `require`/`import` of that module within the same test file gets the mock version, not the real one. Other test files are unaffected because each file runs in its own isolated module registry (a separate Node.js VM context).

This isolation is why you do not need to undo `jest.mock()` calls between test files. It is automatically isolated. But within a file, mock state (call counts, recorded arguments) persists between tests unless you reset it — which is why `jest.clearAllMocks()` in `afterEach` is essential discipline (covered in L05; assumed here).

### automock vs. Manual Mocks

**automock** (`jest.mock('some-module')` with no factory): Jest inspects the real module, replaces every exported function with `jest.fn()`, and every exported class with an auto-mocked version. Values (strings, numbers, objects) are preserved. This is fast to write but gives you mocks with no behavior — every function returns `undefined` by default.

**Manual mocks** (`__mocks__` directory): You create a file at `__mocks__/some-module.js` (for `node_modules` packages) or alongside the source file at `src/__mocks__/api-client.js` (for relative imports). Jest will automatically use this file whenever `jest.mock('some-module')` (or `jest.mock('./api-client')`) is called, rather than auto-generating a mock. Manual mocks let you craft realistic behavior: return sensible test data, simulate error paths, etc.

For modules in `node_modules`, the `__mocks__` directory must sit at the project root (next to `node_modules`). For relative paths, the `__mocks__` directory must be a sibling of the module being mocked.

### Partial Mocks with `requireActual`

Sometimes you only want to mock one or two exports from a module and keep the rest real. Use `jest.requireActual` inside the factory:

```js
jest.mock('./utils', () => ({
  ...jest.requireActual('./utils'), // bring in the real implementations
  formatDate: jest.fn(() => '2024-01-01'), // override just this one
}));
```

This is the cleanest pattern for utility modules where you want to stub a single side-effectful function while keeping the rest of the module's pure logic intact.

### ESM vs. CommonJS

CommonJS (CJS) modules — the `require`/`module.exports` style — work seamlessly with `jest.mock()` because Jest can intercept the `require` call in the module registry.

ES Modules (ESM) — `import`/`export` — are a different story. The ESM spec defines module bindings as **live bindings** that are read-only from the outside. Jest cannot rewrite them the same way. The solutions, in order of preference:

1. **Transform to CJS for the test run** (the default with Babel/Jest): Most projects using Babel transform ESM to CJS during the test run. `jest.mock()` works as expected. This is the most common setup and the path of least resistance.
2. **`jest.unstable_mockModule()`** (native ESM, experimental): For projects using `"type": "module"` in `package.json` and running Jest without Babel transformation, Jest offers an experimental ESM-aware mock API. It is async and must be awaited. Check the current Jest docs for the latest status — this API is evolving rapidly.
3. **Dependency injection**: Refactor the code under test to accept collaborators as parameters or via a constructor. This sidesteps the mocking mechanism entirely and is often the cleanest long-term design.

For this lesson, we assume the common Babel-transformed CJS environment. Always check your project's Jest config (`transform` key in `jest.config.js`) to confirm.

### Fake Timers: The Clock as a Variable

`jest.useFakeTimers()` replaces the global timer functions — `setTimeout`, `setInterval`, `clearTimeout`, `clearInterval`, `setImmediate`, `clearImmediate` — and optionally `Date` — with Jest-controlled fakes. The real system clock is no longer consulted. Instead, Jest maintains an internal virtual clock that only advances when you explicitly tell it to.

Key advancing methods:

- `jest.advanceTimersByTime(ms)`: Move the virtual clock forward by exactly `ms` milliseconds, firing any timers whose deadlines fall within that window.
- `jest.runAllTimers()`: Fire every pending timer immediately, including timers scheduled by other timers. Useful for simple cases but can cause infinite loops if a timer reschedules itself (like a polling `setInterval`).
- `jest.runOnlyPendingTimers()`: Fire only the timers that are currently scheduled, but not any timers those fire schedules in turn. Safe for recursive scheduling.
- `jest.advanceTimersByTimeAsync(ms)`: Like `advanceTimersByTime` but async — use this when the timers themselves contain `await` expressions.

`jest.useRealTimers()` restores the originals. Always call this in `afterEach` (or `afterAll`) if you enable fake timers inside a suite, or use the `{ doNotFake: [...] }` option to selectively fake only some globals.

**Faking `Date`**: By default, `jest.useFakeTimers()` also replaces `Date` so that `Date.now()` and `new Date()` return a value tied to the virtual clock. You can set an explicit starting point:

```js
jest.useFakeTimers({ now: new Date('2024-06-01T00:00:00Z') });
```

This makes time-stamp assertions fully deterministic.

---

## The Workflow (Copy This)

### Part A: Replace a Network Module

**Step 1 — Identify the dependency boundary.**
Find the module your code under test imports for I/O (network, file system, database). You want to mock it at the module level so nothing from that import ever reaches the network.

**Step 2 — Create a `__mocks__` directory.**
For a relative import like `import { fetchUser } from './api-client'`, create `src/__mocks__/api-client.js` (or `.ts`) alongside `src/api-client.js`.

**Step 3 — Write the manual mock.**
The mock file should export the same shape as the real module. Make each function a `jest.fn()` with a sensible default implementation:

```js
// src/__mocks__/api-client.js
export const fetchUser = jest.fn().mockResolvedValue({
  id: 'u1',
  name: 'Ada Lovelace',
  email: 'ada@example.com',
});

export const createUser = jest.fn().mockResolvedValue({ id: 'u2' });
```

**Step 4 — Activate the mock in your test file.**
Call `jest.mock('./api-client')` at the top of your test file (it will be hoisted automatically):

```js
import { fetchUser } from './api-client';
jest.mock('./api-client');
```

**Step 5 — Override per-test as needed.**
The default behavior from `__mocks__` applies to all tests. For a specific test, override with `mockResolvedValueOnce` or `mockRejectedValueOnce`:

```js
it('handles a missing user', async () => {
  fetchUser.mockRejectedValueOnce(new Error('404 Not Found'));
  // ...
});
```

**Step 6 — Reset between tests.**
In `afterEach`, call `jest.clearAllMocks()` to zero out call counts and recorded arguments without removing the mock implementation:

```js
afterEach(() => {
  jest.clearAllMocks();
});
```

---

### Part B: Test Time-Dependent Code with Fake Timers

**Step 1 — Enable fake timers in `beforeEach`.**

```js
beforeEach(() => {
  jest.useFakeTimers();
});

afterEach(() => {
  jest.useRealTimers();
});
```

**Step 2 — Call the code that schedules a timer.**
Your code under test calls `setTimeout` or uses a debounce/throttle utility. Because timers are faked, nothing fires yet.

**Step 3 — Advance the clock.**
Use `jest.advanceTimersByTime(ms)` to move the virtual clock forward just enough to trigger the timer:

```js
jest.advanceTimersByTime(300); // fire anything scheduled within 300 ms
```

**Step 4 — Assert the outcome.**
The callback has now fired synchronously (from your test's perspective). Assert on whatever the callback was supposed to do.

**Step 5 — Test the "not yet" case.**
Advance by less than the threshold to confirm the callback has not fired:

```js
jest.advanceTimersByTime(199); // below the 200 ms debounce threshold
expect(mockCallback).not.toHaveBeenCalled();
```

---

## Produce the Artifact

Here is a complete, runnable example. The scenario: a `UserCard` module fetches user data on mount, and a `SearchBar` module debounces the search input. We mock the network module and fake the timer.

### Directory structure

```
src/
  api-client.js          ← the real module (never runs in tests)
  __mocks__/
    api-client.js        ← our manual mock
  user-service.js        ← module under test (uses api-client)
  debounce.js            ← tiny debounce utility
  __tests__/
    user-service.test.js
    debounce.test.js
```

### `src/api-client.js` (the real module — do not edit for tests)

```js
// src/api-client.js
export async function fetchUser(id) {
  const res = await fetch(`/api/users/${id}`);
  if (!res.ok) throw new Error(`HTTP ${res.status}`);
  return res.json();
}

export async function createUser(data) {
  const res = await fetch('/api/users', {
    method: 'POST',
    body: JSON.stringify(data),
  });
  return res.json();
}
```

### `src/__mocks__/api-client.js` (the manual mock)

```js
// src/__mocks__/api-client.js

// Default success responses. Tests can override with mockResolvedValueOnce.
export const fetchUser = jest.fn().mockResolvedValue({
  id: 'u1',
  name: 'Ada Lovelace',
  email: 'ada@example.com',
  role: 'admin',
});

export const createUser = jest.fn().mockResolvedValue({
  id: 'u2',
  name: 'Grace Hopper',
});
```

### `src/user-service.js` (module under test)

```js
// src/user-service.js
import { fetchUser, createUser } from './api-client';

export async function loadUserProfile(id) {
  const user = await fetchUser(id);
  return {
    displayName: user.name,
    email: user.email,
    isAdmin: user.role === 'admin',
  };
}

export async function registerUser(name, email) {
  if (!name || !email) throw new Error('Name and email are required');
  return createUser({ name, email });
}
```

### `src/__tests__/user-service.test.js`

```js
// src/__tests__/user-service.test.js
import { fetchUser, createUser } from '../api-client';
import { loadUserProfile, registerUser } from '../user-service';

// Activate the mock — Jest hoists this before the imports above resolve.
jest.mock('../api-client');

afterEach(() => {
  jest.clearAllMocks();
});

describe('loadUserProfile', () => {
  it('returns a shaped profile from the API response', async () => {
    // The __mocks__ default returns Ada Lovelace with role 'admin'
    const profile = await loadUserProfile('u1');

    expect(profile).toEqual({
      displayName: 'Ada Lovelace',
      email: 'ada@example.com',
      isAdmin: true,
    });
    expect(fetchUser).toHaveBeenCalledWith('u1');
    expect(fetchUser).toHaveBeenCalledTimes(1);
  });

  it('marks non-admin users correctly', async () => {
    fetchUser.mockResolvedValueOnce({
      id: 'u3',
      name: 'Charles Babbage',
      email: 'charles@example.com',
      role: 'viewer', // not admin
    });

    const profile = await loadUserProfile('u3');
    expect(profile.isAdmin).toBe(false);
  });

  it('propagates API errors to the caller', async () => {
    fetchUser.mockRejectedValueOnce(new Error('404 Not Found'));
    await expect(loadUserProfile('missing')).rejects.toThrow('404 Not Found');
  });
});

describe('registerUser', () => {
  it('throws immediately if name is missing — no API call made', async () => {
    await expect(registerUser('', 'test@example.com')).rejects.toThrow(
      'Name and email are required'
    );
    expect(createUser).not.toHaveBeenCalled();
  });

  it('calls createUser with the correct payload', async () => {
    await registerUser('Grace Hopper', 'grace@example.com');
    expect(createUser).toHaveBeenCalledWith({
      name: 'Grace Hopper',
      email: 'grace@example.com',
    });
  });
});
```

### `src/debounce.js` (the utility under test)

```js
// src/debounce.js
export function debounce(fn, delayMs) {
  let timer = null;
  return function (...args) {
    clearTimeout(timer);
    timer = setTimeout(() => fn(...args), delayMs);
  };
}
```

### `src/__tests__/debounce.test.js`

```js
// src/__tests__/debounce.test.js
import { debounce } from '../debounce';

describe('debounce', () => {
  beforeEach(() => {
    jest.useFakeTimers();
  });

  afterEach(() => {
    jest.useRealTimers();
    jest.clearAllMocks();
  });

  it('does not invoke the callback immediately', () => {
    const callback = jest.fn();
    const debounced = debounce(callback, 200);

    debounced('hello');

    // Clock has not advanced at all — callback must not have fired.
    expect(callback).not.toHaveBeenCalled();
  });

  it('invokes the callback after the delay elapses', () => {
    const callback = jest.fn();
    const debounced = debounce(callback, 200);

    debounced('hello');
    jest.advanceTimersByTime(200);

    expect(callback).toHaveBeenCalledTimes(1);
    expect(callback).toHaveBeenCalledWith('hello');
  });

  it('does not fire if the delay has not fully elapsed', () => {
    const callback = jest.fn();
    const debounced = debounce(callback, 200);

    debounced('hello');
    jest.advanceTimersByTime(199); // one millisecond short

    expect(callback).not.toHaveBeenCalled();
  });

  it('resets the timer on each call (trailing-edge behavior)', () => {
    const callback = jest.fn();
    const debounced = debounce(callback, 200);

    debounced('first');
    jest.advanceTimersByTime(100); // halfway through
    debounced('second');           // reset the clock
    jest.advanceTimersByTime(100); // only 100 ms past the second call

    // Should not have fired yet — the second call restarted the 200 ms window
    expect(callback).not.toHaveBeenCalled();

    jest.advanceTimersByTime(100); // now 200 ms past the second call
    expect(callback).toHaveBeenCalledTimes(1);
    expect(callback).toHaveBeenCalledWith('second');
  });

  it('fires once for a rapid burst of calls', () => {
    const callback = jest.fn();
    const debounced = debounce(callback, 300);

    // Simulate a user typing quickly
    debounced('a');
    jest.advanceTimersByTime(50);
    debounced('ab');
    jest.advanceTimersByTime(50);
    debounced('abc');
    jest.advanceTimersByTime(50);
    debounced('abcd');

    // Now let the debounce window expire
    jest.advanceTimersByTime(300);

    expect(callback).toHaveBeenCalledTimes(1);
    expect(callback).toHaveBeenCalledWith('abcd');
  });
});
```

### Bonus: Partial Mock with `requireActual`

If you have a utilities module where you only want to stub `getCurrentTimestamp` but keep the rest real:

```js
// src/__tests__/report-generator.test.js
jest.mock('../utils', () => ({
  ...jest.requireActual('../utils'),   // keep formatCurrency, parseDate, etc.
  getCurrentTimestamp: jest.fn(() => 1_700_000_000_000), // deterministic
}));

import { generateReport } from '../report-generator';

it('stamps the report with the mocked timestamp', () => {
  const report = generateReport({ title: 'Q4' });
  expect(report.generatedAt).toBe(1_700_000_000_000);
});
```

---

## Pitfalls

### 1. Trying to use a scope variable in the factory — and hitting a ReferenceError

**Mistake:**
```js
const fakeResponse = { id: 1 };
jest.mock('./api', () => ({
  fetchData: jest.fn().mockResolvedValue(fakeResponse), // ReferenceError
}));
```

**Why it fails:** The factory is hoisted before `fakeResponse` is initialized.

**Fix:** Prefix the variable with `mock`, or define the value inside the factory:
```js
const mockFakeResponse = { id: 1 }; // "mock" prefix gets a hoisting exception
jest.mock('./api', () => ({
  fetchData: jest.fn().mockResolvedValue(mockFakeResponse),
}));
```
Or just inline it:
```js
jest.mock('./api', () => ({
  fetchData: jest.fn().mockResolvedValue({ id: 1 }),
}));
```

---

### 2. Forgetting `jest.useFakeTimers()` and watching the test pass vacuously

**Mistake:** You call `jest.advanceTimersByTime(300)` without first calling `jest.useFakeTimers()`. The real timers are in effect, so `advanceTimersByTime` is a no-op (or throws a confusing error). Your callback has not fired, your assertion on `not.toHaveBeenCalled` passes for the wrong reason.

**Fix:** Always pair fake timer setup in `beforeEach` with teardown in `afterEach`:
```js
beforeEach(() => jest.useFakeTimers());
afterEach(() => jest.useRealTimers());
```

---

### 3. Using `runAllTimers()` with a self-rescheduling timer

**Mistake:** Your polling function does `setInterval` or reschedules itself inside `setTimeout`. Calling `jest.runAllTimers()` tries to fire all timers including the newly scheduled ones — and enters an infinite loop, hanging the test runner.

**Fix:** Use `jest.runOnlyPendingTimers()` for recursive/polling timers. It fires only what is currently in the queue, not what gets added during that firing:
```js
jest.runOnlyPendingTimers(); // safe for setInterval or self-rescheduling
```

---

### 4. Not resetting mock state between tests

**Mistake:** Test A calls `fetchUser`, which is recorded. Test B checks `fetchUser.mock.calls.length` expecting 1 — but it shows 2, because Test A's call is still in the call log.

**Fix:** Call `jest.clearAllMocks()` in `afterEach`. If you want to also reset the implementation to `jest.fn()` (no behavior), use `jest.resetAllMocks()`. If you want to fully restore any spied-on real implementations, use `jest.restoreAllMocks()`.

| Method | Clears calls/instances | Resets implementation | Restores originals |
|---|---|---|---|
| `clearAllMocks` | Yes | No | No |
| `resetAllMocks` | Yes | Yes | No |
| `restoreAllMocks` | Yes | Yes | Yes (spies only) |

---

### 5. Forgetting that `__mocks__` for node_modules lives at the project root

**Mistake:** You create `src/__mocks__/axios.js` to mock the `axios` package and it is never picked up.

**Why:** For modules in `node_modules`, the `__mocks__` directory must be at the **project root** (the same level as `node_modules`), not inside `src`. Jest does not walk up the directory tree looking for it.

**Fix:**
```
project-root/
  __mocks__/
    axios.js        ← here, not inside src/
  node_modules/
  src/
```

For relative paths (`./api-client`), the `__mocks__` directory is a sibling of the source file, which is usually inside `src`.

---

### 6. Mocking a default export incorrectly

**Mistake:**
```js
// Trying to mock a module with a default export
jest.mock('./logger', () => jest.fn()); // this makes the whole module a function
```

If `logger.js` exports `export default class Logger { ... }`, the mock needs to match that shape.

**Fix:** Use the `__esModule: true` marker in the factory so Jest treats the export correctly:
```js
jest.mock('./logger', () => ({
  __esModule: true,
  default: jest.fn().mockImplementation(() => ({
    log: jest.fn(),
    error: jest.fn(),
  })),
}));
```

---

### 7. Mixing `async` callbacks with fake timers without the async advance method

**Mistake:** A timer callback contains `await` inside it. You call `jest.advanceTimersByTime()` (the synchronous version), but the awaited promise never resolves because the microtask queue is not flushed properly.

**Fix:** Use `jest.advanceTimersByTimeAsync(ms)` (available in recent Jest versions — check the docs), or manually flush with `await Promise.resolve()` after advancing the clock. When in doubt, check the Jest release notes for async timer support.

---

## Terms Used

**automock**
Jest's automatic mock generation: when you call `jest.mock('some-module')` with no factory, Jest inspects the real module and replaces every function with `jest.fn()`. Values are not mocked — only functions.

**hoisting**
The compile-time rewrite Jest applies to `jest.mock()` calls: they are moved to the top of the file before any imports, so the mock is registered before the module loader resolves any `import` statements.

**manual mock**
A hand-crafted file placed in a `__mocks__` directory that Jest uses as the replacement for a module when `jest.mock()` is activated. Gives full control over behavior, unlike automock.

**`__mocks__` directory**
A specially named directory that Jest recognizes for manual mocks. For relative imports, it is a sibling of the source file. For `node_modules` packages, it lives at the project root.

**`jest.requireActual`**
A Jest utility that bypasses the mock registry and returns the real module. Used inside a factory to create partial mocks.

**`__esModule: true`**
A marker added to the factory object to tell Jest that the module uses ES Module semantics (default exports, named exports). Without it, default exports may be treated as CommonJS `module.exports`.

**fake timers**
Jest's replacement of the global timer functions (`setTimeout`, `setInterval`, `Date`, etc.) with an internally controlled virtual clock. Time only advances when you explicitly command it to.

**`jest.useFakeTimers()`**
Enables fake timers for the current test context. Accepts an options object to configure which globals to fake and what the initial `Date` value should be.

**`jest.useRealTimers()`**
Restores the real system timer globals. Call in `afterEach` to avoid timer state leaking between test files or suites.

**`jest.advanceTimersByTime(ms)`**
Moves the virtual clock forward by `ms` milliseconds, synchronously firing all timers whose deadlines fall within that window.

**`jest.runAllTimers()`**
Fires all currently pending timers immediately, including any timers those callbacks schedule. Dangerous with self-rescheduling timers.

**`jest.runOnlyPendingTimers()`**
Fires only the timers currently in the queue, not any that are scheduled during the firing. Safe for polling loops.

**`jest.clearAllMocks()`**
Resets all mock call history (`.mock.calls`, `.mock.instances`, `.mock.results`) without changing the mock's implementation.

**`jest.resetAllMocks()`**
Does everything `clearAllMocks` does, and also resets mock implementations to `jest.fn()` (returning `undefined`).

**`jest.restoreAllMocks()`**
Does everything `resetAllMocks` does, and also restores any `jest.spyOn` spies to their original (real) implementations.

**live binding (ESM)**
The ESM specification's rule that imported bindings are read-only references to the exporting module's memory slot. This makes ESM modules harder to mock than CommonJS, because Jest cannot simply swap the value in the registry.

**debounce**
A technique that delays invoking a function until after a given idle period has elapsed since the last call. Commonly used for search inputs, resize handlers, and autosave.

---

## Going Deeper

This lesson gave you full control over the module graph and the clock. The natural next frontier is output that is hard to assert with individual `expect` calls: large rendered trees, serialized structures, or complex object shapes that would require dozens of property assertions. That is where **snapshots** come in — and where the risk of a false-green test culture begins.

**What to study next:**

- **Snapshot testing (`toMatchSnapshot`, `toMatchInlineSnapshot`)** — when a serialized diff is useful and when it becomes a liability. Rung 7 covers this, including how to keep snapshots small and when to delete them rather than blindly update them.
- **`jest.spyOn` with module mocking** — sometimes you want a real implementation most of the time, and only want to observe or intercept it. Spies on module exports complement the full replacement approach from this lesson.
- **Timer mocking with `Date` precision** — explore the `now` option to `useFakeTimers` for tests that assert on timestamp values, and `jest.setSystemTime()` for advancing the Date independently of firing timers.
- **ESM native mocking** — if your project is migrating away from Babel transforms toward native ESM (Node `"type": "module"`), read the current Jest docs on `jest.unstable_mockModule`. The API is stabilizing rapidly.

> **Bridge to rung 7:** You now write tests that run instantly and control every collaborator. The next challenge is not speed or isolation — it is the danger of tests that pass without actually checking anything useful. Snapshot testing sits right at that edge: powerful when disciplined, a false-confidence trap when misused.
