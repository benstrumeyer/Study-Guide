# The Hooks Toolkit and the Rules of Hooks
> **Decision framework, not API list**: every hook exists to solve one specific class of problem — knowing which class you are in is the skill.

**Tier:** Intermediate  ·  **Lesson handle:** Rewrite the to-do app's state with `useReducer` (actions: add / toggle / delete / clear), add a `useRef` to auto-focus the input on mount, and articulate exactly why a hook inside an `if`-statement breaks React.

---

## Intuition

Picture a cloakroom attendant at a theatre. Every night, before the show, each guest hands in a coat. The attendant has no name tags — she simply notes *ticket 1, ticket 2, ticket 3* in the order guests arrive and hangs the coats on numbered hooks. When the show ends, she returns each coat by ticket number, not by the guest's name.

This is exactly how React tracks your hooks. React does not know that hook number three is called `useReducer` or that hook number five is called `useRef`. It knows only that on hook slot 3 it stored a reducer, and on slot 5 it stored a ref object. As long as every render calls the same hooks in the same order, the mapping is stable and everything works perfectly.

Now imagine a guest tries to skip the cloakroom on cold nights but use it on warm nights. The attendant still writes down ticket numbers sequentially. On a warm night she writes tickets 1–5. On a cold night that guest skips, so she writes only tickets 1–4 — but the coats in slots 4 and 5 now belong to different guests than they did before. Every coat from slot 4 onward gets returned to the wrong person.

That is what happens when you put a hook inside an `if`-statement: every hook *after* the conditional one gets misaligned. React returns the wrong piece of state to the wrong hook call. The bug may not surface immediately; it surfaces as mysterious, impossible-to-reproduce corruption of unrelated state.

```mermaid
flowchart TD
    subgraph WarmNight["Every render calls all four hooks"]
        W1["cell 0: useState name"] --> W2["cell 1: useState todos"] --> W3["cell 2: useRef"] --> W4["cell 3: useMemo"]
    end
    subgraph ColdNight["A render skips one hook inside if"]
        C1["cell 0: useState name"] --> C2["cell 1: useRef -- was todos!"] --> C3["cell 2: useMemo -- was ref!"]
    end
```
*Skipping a hook doesn't remove a cell, it shifts every cell after it to the wrong slot.*

The Rules of Hooks are not arbitrary style guidelines. They are the logical consequence of how hooks work internally.

---

## What's actually happening

### The hook linked list

React maintains an internal data structure — a linked list of "hook cells" — attached to each component fiber. On the very first render, React creates the list in the order that hooks are called:

```
cell[0] → { memoizedState: "Ben", queue: ..., next: → }
cell[1] → { memoizedState: [todos], dispatch: ..., next: → }
cell[2] → { memoizedState: { current: null }, next: → }
cell[3] → { memoizedState: computedValue, next: null }
```

On every subsequent render, React *walks this list from the top*, matching each hook call to the next cell in sequence. It does not use hook names. It does not use variable names. Position is identity.

### `useState` is `useReducer` with a default reducer

This is not a metaphor — it is literally true in the React source. `useState(initialValue)` is implemented as `useReducer(basicStateReducer, initialValue)`, where `basicStateReducer` is:

```js
function basicStateReducer(state, action) {
  return typeof action === 'function' ? action(state) : action;
}
```

That is why `setState(prev => prev + 1)` works — you are literally dispatching a function as the action and the built-in reducer handles it. Once you understand this, `useReducer` stops feeling like a "different" thing. It is just `useState` with a reducer you choose instead of the default one.

### `useRef` — a box that lives outside the render cycle

`useRef(initialValue)` creates `{ current: initialValue }` on the first render and returns the same object on every subsequent render. React has no awareness of mutations to `.current`. When you write `ref.current = 42`, nothing tells React to re-render. This is the defining characteristic: refs are escape hatches to mutable world that React does not track.

There are two legitimate uses:
1. **Holding a DOM node.** Pass `ref` to a JSX element's `ref` prop; React will set `ref.current` to the DOM node after mount and to `null` before unmount.
2. **Holding any mutable value** you want to survive re-renders without causing them — interval IDs, previous prop values, animation frame handles, etc.

### `useContext` — reading a channel

`useContext(MyContext)` subscribes the component to the nearest `<MyContext.Provider value={...}>` above it in the tree. When the provider's `value` reference changes, every component that called `useContext(MyContext)` re-renders. The key word is *reference* — if you pass a new object literal on every parent render, every consumer re-renders even if the logical data is unchanged.

`useContext` is purely a read mechanism. It does not replace state; it distributes state. You still need `useState` or `useReducer` somewhere to own and update the value.

```mermaid
sequenceDiagram
    participant P as Provider
    participant R as React
    participant C1 as Consumer A
    participant C2 as Consumer B
    P->>R: re-render, value = new object literal
    R->>R: compare new value to previous by reference
    R->>C1: re-render, reference changed
    R->>C2: re-render, reference changed
```
*A new object literal on every render forces every consumer to re-render, even if the logical data is unchanged.*

### `useMemo` and `useCallback` — referential stability

JavaScript's `===` compares objects and functions by reference, not by value. `{ a: 1 } === { a: 1 }` is `false`. This matters because React uses `===` everywhere it compares dependencies — in `useEffect` dependency arrays, in `React.memo` prop checks, and inside other hooks' dependency arrays.

**`useMemo(fn, deps)`** runs `fn()` on the first render, stores the result, and on subsequent renders returns the cached result *unless* one of the `deps` values changed. Use it when:
- A computation is genuinely expensive (sorting/filtering large arrays, heavy math)
- You need a stable object/array reference as a dependency in another hook

**`useCallback(fn, deps)`** is `useMemo(() => fn, deps)` — it caches the *function itself* rather than the function's return value. Use it when:
- Passing a callback to a `React.memo`-wrapped child (to prevent that child from re-rendering because the callback reference changed)
- Including a callback in a `useEffect` dependency array

**Critical caveat:** The React Compiler (stable since October 2025, v1.0) automatically inserts memoization at build time by analyzing data flow and mutability. If your project runs the compiler, you rarely need to write `useMemo` or `useCallback` by hand — the compiler does it more precisely than human intuition. Check whether your project has the compiler enabled before reaching for these hooks manually.

### The two Rules of Hooks

**Rule 1: Only call hooks at the top level.** Never inside `if`, `for`, `while`, nested functions, or after an early `return`. They must execute unconditionally on every render call.

**Rule 2: Only call hooks from React functions.** That means function components and custom hooks. Never from plain utility functions, class component methods, or event handlers defined outside React.

The `eslint-plugin-react-hooks` package (included in most React toolchains) enforces both rules statically and will catch violations before they reach the browser.

---

## The workflow (copy this)

Use this decision tree whenever you reach for a hook:

```
What problem am I solving?
│
├─ I need reactive data that, when changed, should re-render the UI
│   ├─ One or two simple values → useState
│   └─ Multiple related values OR complex transitions → useReducer
│
├─ I need to reach outside the render cycle
│   ├─ Store a DOM node reference → useRef (attach to JSX ref prop)
│   └─ Store any mutable value without triggering renders → useRef
│
├─ I need to read a value provided by an ancestor → useContext
│
├─ I need referential stability
│   ├─ Expensive computed value → useMemo
│   └─ Stable function identity → useCallback
│
└─ I need to synchronize with something outside React → useEffect (L04)
```

```mermaid
flowchart TD
    Start["What problem am I solving?"] --> Q1{"Need reactive data that re-renders the UI?"}
    Q1 -->|"one or two simple values"| UseState["useState"]
    Q1 -->|"multiple related values or complex transitions"| UseReducer["useReducer"]
    Start --> Q2{"Need to reach outside the render cycle?"}
    Q2 -->|"store a DOM node"| UseRef1["useRef (ref prop)"]
    Q2 -->|"store a mutable value, no render"| UseRef2["useRef"]
    Start --> Q3{"Need to read a value from an ancestor?"}
    Q3 -->|"yes"| UseContext["useContext"]
    Start --> Q4{"Need referential stability?"}
    Q4 -->|"expensive computed value"| UseMemo["useMemo"]
    Q4 -->|"stable function identity"| UseCallback["useCallback"]
    Start --> Q5{"Need to synchronize with something outside React?"}
    Q5 -->|"yes"| UseEffect["useEffect (L04)"]
```
*Same decision tree as above, as a picture rather than indented text.*

**When to pick `useReducer` over `useState`:**
- State has more than two or three related sub-values that always change together
- The next state depends on the previous state in non-trivial ways
- You want to move update logic out of the component body for testing or clarity
- Multiple actions can mutate the same slice of state

---

## Produce the artifact

Rewrite the to-do app from Lesson 3 (which used `useState` for the list) to use `useReducer`, and add a `useRef` to auto-focus the input field on mount.

### Step 1 — Define your state shape and action types

```js
// The single source of truth for the whole list
const initialState = {
  todos: [],
  nextId: 1,
};

// Action types as constants prevent typo bugs
const ADD    = 'ADD';
const TOGGLE = 'TOGGLE';
const DELETE  = 'DELETE';
const CLEAR  = 'CLEAR';
```

### Step 2 — Write the reducer (pure function, no side effects)

```js
function todoReducer(state, action) {
  switch (action.type) {
    case ADD: {
      return {
        ...state,
        todos: [
          ...state.todos,
          { id: state.nextId, text: action.text, done: false },
        ],
        nextId: state.nextId + 1,
      };
    }
    case TOGGLE: {
      return {
        ...state,
        todos: state.todos.map(todo =>
          todo.id === action.id ? { ...todo, done: !todo.done } : todo
        ),
      };
    }
    case DELETE: {
      return {
        ...state,
        todos: state.todos.filter(todo => todo.id !== action.id),
      };
    }
    case CLEAR: {
      return { ...state, todos: [] };
    }
    default:
      return state;
  }
}
```

Notice: every case returns a *new* state object. The reducer never mutates `state` directly. This is the same immutability discipline from `useState` — it just lives in one place now.

### Step 3 — Wire `useReducer` and `useRef` into the component

```js
import { useReducer, useRef, useEffect } from 'react';

function TodoApp() {
  const [state, dispatch] = useReducer(todoReducer, initialState);
  const inputRef = useRef(null);

  // Auto-focus the input when the component mounts.
  // The ref is null until after the first render; useEffect fires after paint.
  useEffect(() => {
    inputRef.current?.focus();
  }, []); // empty array → runs once on mount only

  function handleAdd(e) {
    e.preventDefault();
    const text = inputRef.current.value.trim();
    if (!text) return;
    dispatch({ type: ADD, text });
    inputRef.current.value = '';
  }

  return (
    <div>
      <form onSubmit={handleAdd}>
        <input ref={inputRef} placeholder="New todo…" />
        <button type="submit">Add</button>
      </form>

      <ul>
        {state.todos.map(todo => (
          <li key={todo.id}>
            <input
              type="checkbox"
              checked={todo.done}
              onChange={() => dispatch({ type: TOGGLE, id: todo.id })}
            />
            <span style={{ textDecoration: todo.done ? 'line-through' : 'none' }}>
              {todo.text}
            </span>
            <button onClick={() => dispatch({ type: DELETE, id: todo.id })}>
              ✕
            </button>
          </li>
        ))}
      </ul>

      {state.todos.length > 0 && (
        <button onClick={() => dispatch({ type: CLEAR })}>
          Clear all
        </button>
      )}
    </div>
  );
}
```

### Step 4 — Articulate what just happened

Write the answers to these questions in a comment at the top of the file:

1. How many hook cells does React create for `TodoApp`? In what order?
2. What would happen if the `useEffect` that calls `focus()` were wrapped in `if (state.todos.length === 0) { useEffect(...) }`?
3. Why does dispatching `{ type: TOGGLE, id: 99 }` when no todo has `id: 99` produce no visible change, but still triggers a re-render?

*(Answer to #3: `todoReducer` returns a new `todos` array via `.map()` regardless — the reference changes, so React re-renders. A more optimized reducer would check whether anything actually changed before allocating a new array. This is the kind of micro-optimization the React Compiler handles automatically.)*

### Step 5 — Add a `useCallback` and observe when it matters

```js
// Without useCallback: handleAdd is a new function reference every render.
// With useCallback: React returns the same function object if deps haven't changed.
const handleAdd = useCallback((e) => {
  e.preventDefault();
  const text = inputRef.current.value.trim();
  if (!text) return;
  dispatch({ type: ADD, text });
  inputRef.current.value = '';
}, []);  // dispatch is stable — React guarantees dispatch never changes identity
```

Then wrap a hypothetical child with `React.memo` and observe (via React DevTools "why did this render?") that it no longer re-renders because of `handleAdd`. If you have the React Compiler enabled, skip this step — the compiler makes it unnecessary.

---

## Pitfalls

### 1. Mutating state inside the reducer

```js
// WRONG — mutates state directly
case TOGGLE: {
  state.todos[0].done = true;  // ← mutation
  return state;                // same reference → React bails, nothing updates
}

// RIGHT — new reference for every change
case TOGGLE: {
  return {
    ...state,
    todos: state.todos.map(t => t.id === action.id ? { ...t, done: !t.done } : t),
  };
}
```

React uses `Object.is` (a strict reference check) to decide whether state changed. If you return the same object you mutated, React sees no change and skips the re-render.

### 2. Reading `ref.current` during render

```js
// WRONG — reading ref during render is undefined behavior
function BadComponent() {
  const ref = useRef(null);
  const width = ref.current?.offsetWidth;  // ref.current is null on first render

  return <div ref={ref}>{width}px wide</div>;
}
```

`ref.current` is `null` until React has committed the DOM. Reads during render are either `null` (first render) or stale (subsequent renders, before paint). Read refs only inside effects, event handlers, or other post-render callbacks.

### 3. A hook inside a condition

```js
// WRONG — React's linked list walks in order every render
function Form({ isEditing }) {
  const [name, setName] = useState('');

  if (isEditing) {
    const [draft, setDraft] = useState(name);  // ← conditional hook, violates Rule 1
  }

  // When isEditing flips from true to false, hook slot 2 disappears.
  // Every hook below it in the file is now reading from the wrong cell.
}

// RIGHT — always call the hook; gate its use with the condition
function Form({ isEditing }) {
  const [name, setName] = useState('');
  const [draft, setDraft] = useState(name);  // always called

  // Use `draft` only when isEditing is true
}
```

### 4. Creating a new context value object on every render

```js
// WRONG — new object reference every render → all consumers re-render every render
function Provider({ children }) {
  const [user, setUser] = useState(null);
  return (
    <UserContext.Provider value={{ user, setUser }}>
      {children}
    </UserContext.Provider>
  );
}

// RIGHT — memoize the value object
function Provider({ children }) {
  const [user, setUser] = useState(null);
  const value = useMemo(() => ({ user, setUser }), [user]);
  return (
    <UserContext.Provider value={value}>
      {children}
    </UserContext.Provider>
  );
}
```

This is one of the few places where `useMemo` pays for itself consistently, because the cost of unnecessary context re-renders often outweighs the memoization overhead.

### 5. Over-memoizing with `useMemo` / `useCallback`

```js
// Pointless — the computation is trivial; memoization costs more than just running it
const doubled = useMemo(() => count * 2, [count]);

// Also pointless — the component isn't memoized, so the stable callback buys nothing
const handleClick = useCallback(() => setCount(c => c + 1), []);
```

`useMemo` and `useCallback` have overhead: React stores the previous arguments, runs a comparison on every render, and maintains the cached value. For cheap computations or non-memoized children, you pay the cost without getting the benefit. Profile first; memoize second.

### 6. Forgetting that `dispatch` is always stable

```js
// This dependency array is over-specified — dispatch never changes identity
useEffect(() => {
  dispatch({ type: CLEAR });
}, [dispatch]);  // dispatch is stable; this is harmless but misleading

// Cleaner — dispatch does not need to be listed
useEffect(() => {
  dispatch({ type: CLEAR });
}, []);
```

React guarantees that the `dispatch` function returned by `useReducer` (and the `setState` function from `useState`) has a stable identity — it is the same function reference across every render. You do not need to include it in dependency arrays, though ESLint's exhaustive-deps rule may warn you if you do not. The warning is safe to suppress in this case or you can just include it harmlessly.

---

## Terms used

**Hook cell** — an internal record in React's linked list that stores the memoized state and metadata for one hook call. Cells are identified by their position, not their name.

**Linked list** — the data structure React uses to store all hook state for a component. It is walked in order on every render, making call order identity.

**Reducer** — a pure function `(state, action) => newState` that centralizes state transition logic. Must not mutate its arguments and must always return a new state value.

**Action** — a plain object (by strong convention) with a `type` field describing what happened. May carry additional payload fields. Example: `{ type: 'TOGGLE', id: 3 }`.

**Dispatch** — the function returned by `useReducer` that you call with an action to trigger a state transition. React guarantees its reference identity is stable across renders.

**Ref** — the `{ current: value }` object returned by `useRef`. Mutations to `.current` do not schedule a re-render. Useful for DOM nodes and any mutable value React should not track.

**Referential equality** — JavaScript's `===` applied to objects and functions compares memory address, not contents. Two separately created `{}` objects are never `===` equal even if they have identical keys and values.

**`useMemo`** — caches the *result* of a function call across renders, recomputing only when dependencies change.

**`useCallback`** — caches a *function reference* across renders, returning the same function object when dependencies have not changed. Equivalent to `useMemo(() => fn, deps)`.

**`useContext`** — subscribes a component to the nearest matching `Context.Provider` and re-renders whenever the provider's `value` reference changes.

**Rules of Hooks** — two constraints enforced by convention and by ESLint: (1) call hooks only at the top level of a React function; (2) call hooks only from React function components or custom hooks.

**React Compiler** — a build-time Babel plugin (stable v1.0, October 2025) that analyzes React code and automatically inserts `useMemo`/`useCallback`-equivalent optimizations wherever they are beneficial, reducing the need for manual memoization.

**`Object.is`** — the equality algorithm React uses for state comparison. Like `===` for most values but handles edge cases like `NaN === NaN` (true) and `+0 === -0` (false) differently.

---

## Going deeper

You now have a complete mental model of the hook family: what each hook tracks, why call order is non-negotiable, and how to choose the right tool for each class of problem.

The natural next question is: *I understand hooks — but am I over-using them?* The hardest-won intermediate skill is realizing that most `useEffect` calls can be eliminated entirely by computing during render or moving logic into event handlers. That is the subject of **Lesson 6: When NOT to Use an Effect** — the rung that separates intermediate from advanced React.

---

*Sources consulted for factual grounding: [react.dev/reference/react/useReducer](https://react.dev/reference/react/useReducer), [react.dev/reference/react/useRef](https://react.dev/reference/react/useRef), [react.dev/reference/rules](https://react.dev/reference/rules), [react.dev/blog/2025/10/07/react-compiler-1](https://react.dev/blog/2025/10/07/react-compiler-1)*
