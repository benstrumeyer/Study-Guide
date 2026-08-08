# Effects and Synchronizing with the Outside World

> **Synchronization, not lifecycle**: an effect is how React reaches out and touches the world beyond its own render tree — and cleans up when it's done.

**Tier:** Novice  ·  **Lesson handle:** Wire the to-do app to a fake API: load items on mount, show a loading state, and cancel/ignore a stale request when dependencies change — proving your cleanup function prevents a race condition you can demonstrate.

---

## Intuition

Imagine you manage a digital scoreboard for a sports stadium. Your job is simple: whatever the official scoreboard says, the big screen must match it. You don't invent scores; you synchronize with an external source.

That is exactly what `useEffect` does.

React's job is to produce a description of the UI from the current state and props. Everything inside a component body — including state updates and JSX — belongs to that pure description phase. But your app also needs to *reach outside*: fetch data from a server, subscribe to a WebSocket, start a timer, focus a DOM input, tell a third-party mapping library where to pan the camera. None of those things are descriptions. They are interactions with systems that live outside React's control.

`useEffect` is the designated door between React's pure render world and the messy real world outside.

Here is the core mental model, stated plainly:

> **An effect says: "After React has updated the DOM to match the current state, run this code to synchronize the outside world."**

Two corollaries follow immediately:

1. Effects run *after* the render is committed to the screen, not *during* it.
2. Every effect should know how to *undo itself* — to return the outside world to a neutral state — so that the next render can synchronize from scratch if it needs to.

If you ever find yourself writing an effect that doesn't touch anything outside React (no fetch, no subscription, no DOM ref, no timer), that is almost always a sign the code belongs somewhere else. We will drill into that in L06.

---

## What's Actually Happening

### The render-then-effect cycle

When a component renders, React does three things in order:

1. Calls the component function, producing a new description of the UI (JSX).
2. Compares the new description to the previous one (reconciliation — covered in depth in L07).
3. Commits any DOM changes. *Only after this* does React fire effects.

```mermaid
sequenceDiagram
    participant C as Component function
    participant R as React
    participant D as DOM
    participant E as Effect

    C->>R: Return JSX (description)
    R->>R: Reconcile with previous tree
    R->>D: Commit DOM changes
    D-->>R: Committed
    R->>E: Fire effect
```

*Effects fire only after the DOM commit, never during render.*

This order matters. If an effect modifies state — triggering a re-render — the user sees the first render's DOM briefly before the re-render. That is intentional for non-urgent synchronization (use `useLayoutEffect` only if you need DOM measurements before paint; that is a narrow, advanced case).

### The dependency array

`useEffect` takes two arguments: a setup function, and an optional dependency array.

```js
useEffect(setup, dependencies)
```

The dependency array controls *when* the effect re-runs:

| Dependency array | Effect fires… |
|---|---|
| Omitted | After *every* render (almost always wrong) |
| `[]` (empty) | Once, after the component first mounts |
| `[a, b]` | After mount, and after any render where `a` or `b` changed |

React compares each dependency using `Object.is` (essentially `===`). If every value in the array is the same as the previous render, the effect is skipped. If any value changed, the previous effect's cleanup runs first, then the new setup runs.

This comparison-then-run cycle is the key mechanism. It is not a "lifecycle." It is a reactive subscription to a set of values.

### The cleanup function

The setup function can return a *cleanup function*. React calls that cleanup:

- Before running the effect again (because a dependency changed).
- When the component unmounts.

```js
useEffect(() => {
  // setup: synchronize with the outside world
  const subscription = someExternalAPI.subscribe(handler);

  return () => {
    // cleanup: undo the synchronization
    subscription.unsubscribe();
  };
}, [handler]);
```

If there is no cleanup to do (rare for real effects), you can omit the return value.

### Why Strict Mode runs effects twice

In development, when your app is wrapped in `<React.StrictMode>`, React intentionally mounts every component twice in rapid succession:

1. Mount → run setup
2. Unmount → run cleanup
3. Mount again → run setup

```mermaid
sequenceDiagram
    participant R as React (Strict Mode)
    participant Setup as Setup function
    participant Cleanup as Cleanup function

    R->>Setup: Mount, run setup
    R->>Cleanup: Unmount, run cleanup
    R->>Setup: Mount again, run setup
```

*The double-invoke is development-only, designed to surface missing or broken cleanup immediately.*

This deliberate double-invoke is a stress test. React 18 introduced it to prepare for future features (like the "Offscreen" API) that will legitimately mount and unmount components without the user seeing a flash. If your effect doesn't clean up properly, the double-invoke will expose it immediately in development — before it becomes a subtle production bug.

The rule of thumb from the React team: **the user should be unable to tell whether setup ran once or ran through a setup → cleanup → setup cycle.** If your effect leaves observable side effects after that sequence that differ from a single run, your cleanup is incomplete.

In production, effects run exactly once per dependency change. The double-invoke is development-only.

### The AbortController pattern for data fetching

Fetching inside an effect is the most common use case and also the most common source of race conditions. Here is the scenario:

- The user types "re" into a search box.
- An effect fires and starts a fetch for `?q=re`.
- The user quickly types "react".
- A new effect fires and starts a fetch for `?q=react`.
- The `?q=react` response arrives first (network is nondeterministic).
- Then the `?q=re` response arrives — stale, slow, wrong — and overwrites the correct result.

```mermaid
sequenceDiagram
    participant U as User
    participant Re as Effect fetch "?q=re"
    participant React as Effect fetch "?q=react"
    participant S as setItems

    U->>Re: Type "re"
    U->>React: Type "react"
    React-->>S: Response arrives first, sets correct data
    Re-->>S: Stale response arrives late, overwrites with wrong data
```

*Without cancellation, the slower earlier request can win the race and clobber the correct result.*

This is a classic race condition. The fix: use `AbortController` to cancel the previous fetch in the cleanup function.

```js
useEffect(() => {
  const controller = new AbortController();

  fetch(`/api/items?q=${query}`, { signal: controller.signal })
    .then(res => res.json())
    .then(data => setItems(data))
    .catch(err => {
      if (err.name === 'AbortError') return; // expected; ignore
      setError(err.message);
    });

  return () => controller.abort(); // cancel on re-run or unmount
}, [query]);
```

When the dependency `query` changes, React calls the cleanup (`controller.abort()`), which cancels the in-flight request. The `AbortError` is caught and silently ignored. The new effect then fires a fresh request with the updated query. The stale response never reaches `setItems`.

---

## The Workflow (copy this)

Here is the step-by-step process for wiring any external system to a React component with `useEffect`.

**1. Identify what you're synchronizing with.**
Name the external system explicitly before writing any code. "I'm synchronizing with the `/api/todos` endpoint, reading items when the component mounts."

**2. Write the setup function.**
Start with just the synchronization code — the fetch, the subscription, the timer. Don't worry about cleanup yet.

```js
useEffect(() => {
  fetch('/api/todos')
    .then(r => r.json())
    .then(data => setTodos(data));
}, []);
```

**3. Identify what cleanup is needed.**
Ask: "If this effect runs and then immediately has to run again, what would be broken?" A fetch in flight? A timer still ticking? A subscription still emitting? Each of those needs a cleanup.

**4. Add the cleanup return.**
Return the undo function. For fetches, return `controller.abort()`. For subscriptions, return `subscription.unsubscribe()`. For timers, return `clearTimeout(id)`.

**5. Fill in the dependency array.**
List every reactive value the effect reads: props, state, context values, variables derived from them. If you need the ESLint `react-hooks/exhaustive-deps` rule (and you should have it enabled), it will catch omissions.

**6. Handle loading and error states in component state.**
Add `loading` and `error` fields to your state so the UI can reflect what the effect is doing.

**7. Test cleanup manually.**
In development with Strict Mode, watch the network panel. You should see two requests fired and one immediately cancelled. If both complete and write to state, your cleanup is missing.

---

## Produce the Artifact

Here is the full to-do app wired to a fake API. It demonstrates:

- Loading state while the fetch is in flight
- A simulated `fetchTodos` function with a configurable artificial delay
- `AbortController` cleanup to prevent the race condition
- A "filter" selector that changes a dependency and triggers a fresh fetch, making the race condition demonstrable and the cleanup verifiable

```jsx
// fakeTodosApi.js
// A fake API that returns filtered todos after a delay.
// Pass a signal to respect AbortController cancellation.
export function fetchTodos(filter, signal) {
  const allTodos = [
    { id: 1, text: 'Learn React basics', done: true },
    { id: 2, text: 'Understand useEffect', done: false },
    { id: 3, text: 'Build something real', done: false },
    { id: 4, text: 'Study the dependency array', done: true },
  ];

  return new Promise((resolve, reject) => {
    // Simulate network latency: 'all' is slow so you can beat it with a filter change
    const delay = filter === 'all' ? 1200 : 400;

    const timer = setTimeout(() => {
      const result =
        filter === 'all'
          ? allTodos
          : allTodos.filter(t => (filter === 'done' ? t.done : !t.done));
      resolve(result);
    }, delay);

    // Honour AbortController: if the signal fires, reject with AbortError
    signal.addEventListener('abort', () => {
      clearTimeout(timer);
      reject(new DOMException('Aborted', 'AbortError'));
    });
  });
}
```

```jsx
// TodoApp.jsx
import { useState, useEffect } from 'react';
import { fetchTodos } from './fakeTodosApi';

export default function TodoApp() {
  const [filter, setFilter] = useState('all');
  const [todos, setTodos] = useState([]);
  const [loading, setLoading] = useState(true);
  const [error, setError] = useState(null);

  useEffect(() => {
    // Step 1: Create an AbortController for this effect run
    const controller = new AbortController();

    // Step 2: Enter loading state before the async work begins
    setLoading(true);
    setError(null);

    // Step 3: Kick off the fetch, passing the signal
    fetchTodos(filter, controller.signal)
      .then(data => {
        setTodos(data);
        setLoading(false);
      })
      .catch(err => {
        if (err.name === 'AbortError') {
          // This is expected when the filter changes mid-flight.
          // Do NOT call setLoading(false) or setError here —
          // the NEW effect will manage its own loading state.
          return;
        }
        setError(err.message);
        setLoading(false);
      });

    // Step 4: Return the cleanup function.
    // React calls this before running the effect again (filter changed)
    // and when the component unmounts.
    return () => {
      controller.abort();
    };
  }, [filter]); // Step 5: filter is the only dependency

  return (
    <div style={{ fontFamily: 'sans-serif', maxWidth: 480, margin: '2rem auto' }}>
      <h1>My Todos</h1>

      {/* Filter controls — changing filter triggers a new fetch */}
      <div style={{ marginBottom: '1rem', display: 'flex', gap: '0.5rem' }}>
        {['all', 'done', 'pending'].map(f => (
          <button
            key={f}
            onClick={() => setFilter(f)}
            style={{
              fontWeight: filter === f ? 'bold' : 'normal',
              padding: '0.25rem 0.75rem',
            }}
          >
            {f}
          </button>
        ))}
      </div>

      {/* Status display */}
      {loading && <p style={{ color: '#888' }}>Loading {filter} todos…</p>}
      {error && <p style={{ color: 'red' }}>Error: {error}</p>}

      {/* Todo list */}
      {!loading && !error && (
        <ul style={{ listStyle: 'none', padding: 0 }}>
          {todos.length === 0 && <li style={{ color: '#aaa' }}>No todos found.</li>}
          {todos.map(todo => (
            <li
              key={todo.id}
              style={{
                padding: '0.5rem 0',
                borderBottom: '1px solid #eee',
                textDecoration: todo.done ? 'line-through' : 'none',
                color: todo.done ? '#aaa' : '#222',
              }}
            >
              {todo.text}
            </li>
          ))}
        </ul>
      )}

      {/* Race condition demo instructions */}
      <details style={{ marginTop: '2rem', fontSize: '0.85rem', color: '#666' }}>
        <summary>How to see the race condition (and the fix)</summary>
        <ol style={{ lineHeight: 1.8 }}>
          <li>Open the Network tab in DevTools.</li>
          <li>Click <strong>all</strong> (slow: 1200 ms delay).</li>
          <li>Immediately click <strong>done</strong> (fast: 400 ms delay).</li>
          <li>
            <strong>Without cleanup:</strong> the "done" list would appear briefly,
            then get overwritten by the stale "all" response — wrong data wins.
          </li>
          <li>
            <strong>With cleanup (this code):</strong> the "all" request is aborted.
            Only the "done" response reaches state. Correct data wins.
          </li>
          <li>In Strict Mode, the first request is also aborted on mount — one cancelled request in the network tab is expected and correct.</li>
        </ol>
      </details>
    </div>
  );
}
```

**How to run this:**

```bash
npm create vite@latest todo-effect-demo -- --template react
cd todo-effect-demo
# Copy TodoApp.jsx and fakeTodosApi.js into src/
# In src/main.jsx, render <TodoApp /> inside <React.StrictMode>
npm run dev
```

Open the browser, open the Network tab filtered to Fetch/XHR. Click between filter buttons quickly. In Strict Mode you will see the initial double-mount: two "fetch" calls, the first immediately cancelled. When you rapidly switch filters, the same pattern: the slow request is cancelled, only the fast correct one completes.

---

## Pitfalls

### 1. Omitting the dependency array entirely

```js
// Bug: runs after every render, including renders triggered by the effect itself
useEffect(() => {
  setCount(count + 1); // infinite loop
});
```

**Fix:** Always include the dependency array. If you genuinely need to run after every render (rare), omit it consciously and document why.

---

### 2. Lying to the dependency array

```js
// Bug: reads `userId` but omits it from deps — stale data
useEffect(() => {
  fetch(`/api/user/${userId}`).then(/* ... */);
}, []); // eslint-disable-line react-hooks/exhaustive-deps ← the lie
```

When `userId` changes, the effect does not re-run, so you are showing old data. The ESLint rule exists precisely to catch this. Do not disable it; fix the effect.

**Fix:** Add all reactive values to the array. If an effect runs too often as a result, that is a design smell: the value may not need to be reactive, or you may need `useCallback`/`useMemo` to stabilize it.

---

### 3. Not handling AbortError in the catch

```js
.catch(err => {
  setError(err.message); // sets an error message even when the fetch was intentionally cancelled
});
```

When `controller.abort()` is called, the fetch rejects with a `DOMException` whose `name` is `'AbortError'`. If you do not check for this, you will show a spurious error to the user every time the filter changes.

**Fix:**

```js
.catch(err => {
  if (err.name === 'AbortError') return;
  setError(err.message);
});
```

---

### 4. Setting state in cleanup after unmount (old pattern confusion)

In class components, people checked `isMounted` before calling `setState`. In hooks-based React, the `AbortController` pattern makes this unnecessary: if you abort the request in cleanup, the `.then()` callback is never reached and no state is set. No `isMounted` flag needed.

---

### 5. Treating useEffect as componentDidMount

Beginners often write:

```js
useEffect(() => {
  loadData();
}, []); // "just like componentDidMount"
```

This works, but the framing is wrong. `componentDidMount` is a lifecycle event. `useEffect` with `[]` is a synchronization with zero dependencies — it happens to run once because nothing can change to re-trigger it. The framing matters when Strict Mode surprises you with a double-run, or when a future refactor adds a dependency.

---

### 6. Async setup functions

```js
// Bug: async functions return a Promise, not a cleanup function
useEffect(async () => {
  const data = await fetchSomething();
  setData(data);
}, []);
// React will warn: effect callbacks are synchronous to prevent races.
```

React expects the setup function to return either `undefined` or a cleanup function — not a Promise. An `async` function always returns a Promise.

**Fix:** Define the async work inside the effect and call it immediately:

```js
useEffect(() => {
  async function load() {
    const data = await fetchSomething();
    setData(data);
  }
  load();
  // If you need cleanup, use AbortController and pass the signal to fetchSomething
}, []);
```

---

### 7. Missing cleanup for timers and subscriptions

```js
useEffect(() => {
  const id = setInterval(() => setCount(c => c + 1), 1000);
  // Bug: forgot to return cleanup
}, []);
// In Strict Mode: two intervals are created, one is never cleared → ticks twice as fast
```

**Fix:**

```js
useEffect(() => {
  const id = setInterval(() => setCount(c => c + 1), 1000);
  return () => clearInterval(id);
}, []);
```

---

## Terms Used

**Effect**
Code that synchronizes a component with something outside React's render tree: network, subscriptions, DOM APIs, timers, third-party libraries.

**Setup function**
The function passed as the first argument to `useEffect`. It runs after React commits the render to the DOM.

**Cleanup function**
The optional function returned from the setup function. React calls it before re-running the effect and on unmount. Its job is to undo whatever the setup did.

**Dependency array**
The optional second argument to `useEffect`. An array of reactive values the effect reads. React uses `Object.is` comparison to decide whether to re-run the effect.

**Mount / Unmount**
Mount: the component appears in the tree for the first time. Unmount: it is removed. Effects with `[]` run once on mount and clean up on unmount.

**Strict Mode**
`<React.StrictMode>` is a wrapper that enables development-only checks. In React 18+, it deliberately mounts, unmounts, and remounts components to verify that effects clean up correctly. No production impact.

**AbortController / AbortSignal**
A browser API that lets you cancel asynchronous operations (like `fetch`) in a coordinated way. Pass `controller.signal` to `fetch`, then call `controller.abort()` in the cleanup function to cancel the in-flight request.

**AbortError**
The `DOMException` thrown when an aborted `fetch` rejects. Its `name` property is `'AbortError'`. Always check for this in your `.catch()` handler to distinguish intentional cancellation from real errors.

**Race condition**
A bug where the outcome depends on the unpredictable ordering of asynchronous events. In data fetching: a slow earlier request overwrites the result of a fast later request because the slow one arrives last.

**`Object.is` comparison**
The equality algorithm React uses when comparing dependencies. Behaves like `===` except that `Object.is(NaN, NaN)` is `true` and `Object.is(+0, -0)` is `false`. Practically: primitive values compare by value; objects and arrays compare by reference.

---

## Going Deeper

**Practice first:** Extend the to-do app with a debounced search input. Add a text field; update a `query` state variable on every keystroke. Wire an effect to fetch against that query. Watch what happens in the network tab without debouncing (a request per keystroke). Now add a `setTimeout` in the effect and a `clearTimeout` in the cleanup — that *is* debounce, implemented as a cleanup pattern.

**Read next:** The official React docs page "Synchronizing with Effects" (react.dev) walks through several case studies and explicitly frames effects as synchronization, not lifecycle. Follow it with "You Might Not Need an Effect" — the document that this curriculum turns into L06.

**Concept to sit with:** Every value an effect reads is either in the dependency array or is stable (a setter from `useState`, a ref). If you find yourself wanting to break that rule — "I need to read `userId` but I don't want to re-run when it changes" — that is almost always a sign of a design problem. The dependency array is not a throttle; it is a declaration of truth.

**Bridge to L05 — The Hooks Toolkit:** Now that you have seen two hooks in depth (`useState` from L03, `useEffect` here), you are ready to survey the whole family. L05 maps every standard hook to the class of problem it solves and gives you the decision tree for choosing among them — anchored by the insight that makes the Rules of Hooks non-negotiable: hooks are identified by their *call order*, not by a name or key.
