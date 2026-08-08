# State, Events, and useState
> **The reactive loop**: UI is a function of state — change the state, React redraws the screen.

**Tier:** Novice  ·  **Lesson handle:** Build a working to-do list: add, toggle-complete, and delete items, with a controlled text input. State lives in the right place (lifted to the list), updates are immutable, and you use the functional updater form where it matters.

---

## Intuition

Imagine a whiteboard on the wall. Every morning your team erases it and rewrites the current project status from scratch, based on a notebook that holds the authoritative facts. Nobody tries to surgically erase one word and write another in-place — they clear the board and redraw it. The notebook is state. The whiteboard is the DOM. React is the person who does the erasing and redrawing, automatically, every time you update the notebook.

That is the entire mental model. Your component is a function that reads from the notebook (state) and returns a description of what the whiteboard should look like. When the notebook changes, React calls your function again, gets a fresh description, and updates only the parts of the whiteboard that changed.

The critical shift from beginner thinking:

- **Old model:** "I want to add an item, so I'll find the `<ul>` element and append a `<li>` to it."
- **React model:** "I want to add an item, so I'll update the list in state. React will re-render and the new `<li>` will appear automatically."

You never touch the DOM. You update state. React handles the rest.

---

## What's actually happening

### useState: giving a component memory

A plain function has no memory. Call it twice, it knows nothing about the first call. `useState` punches a hole in that rule — it gives a component a persistent slot of memory that survives across re-renders.

```js
const [value, setValue] = useState(initialValue);
```

- `value` — the current contents of the memory slot, for this render.
- `setValue` — the function you call to schedule an update.
- `initialValue` — used only on the very first render; ignored on all subsequent ones.

React stores these slots in order, indexed to the component instance. That is why hooks must always be called at the top level of a component, in the same order, every render — React uses call order to match `value` back to the right slot. (Rung 5 covers this deeply; for now, follow the rule.)

### Calling setValue does not change value — it schedules a re-render

This is the single most common source of confusion in early React. When you write:

```js
setValue(42);
console.log(value); // still the old value!
```

`value` does not change. It is a regular JavaScript variable captured by this render's function call. Setting state tells React: "next time you call this function, give me `42` back from that memory slot." The current call is already running; it keeps its snapshot. The re-render is scheduled for after the current event handler finishes.

The official React docs describe this with the phrase "state as a snapshot" — each render captures a frozen picture of state at that point in time.

```mermaid
sequenceDiagram
    participant U as User
    participant H as Event Handler
    participant R as React

    U->>H: click
    H->>R: setValue(42)
    Note over R: Update queued, not applied yet
    H->>H: console.log(value), still old snapshot
    Note over H: Handler finishes running
    R->>R: Re-render scheduled
    R-->>H: New render, value = 42
```

*Calling the setter queues a future render — it never changes the value the current call already captured.*

### Batching: multiple setState calls, one re-render

React 18 and later batch all state updates triggered within the same event handler (and in most async contexts too) into a single re-render. If you call `setA(1)` and `setB(2)` in the same click handler, React processes both before re-rendering — the component re-renders once, not twice. This is automatic and generally what you want.

### The functional updater form

If your new state depends on the previous state, pass a function instead of a value:

```js
setCount(prev => prev + 1);
```

Why does this matter? Because `value` is a snapshot. If you call `setValue(value + 1)` three times in a row in the same handler, all three reads see the same snapshot and you end up incrementing by 1, not 3. The functional form (`prev => prev + 1`) enqueues transformations — React applies them in sequence against the latest queued value, so three calls correctly increment by 3.

```mermaid
sequenceDiagram
    participant H as Handler
    participant Q as React's update queue

    H->>Q: setCount(prev => prev + 1)
    H->>Q: setCount(prev => prev + 1)
    H->>Q: setCount(prev => prev + 1)
    Note over Q: Each function applied in turn against the latest queued value
    Q-->>H: final count = start + 3
```

*The functional form chains off the queue instead of the stale snapshot, so three calls correctly add up to three.*

**Rule of thumb:** whenever the new value is calculated from the old value, use the functional updater form. For state that is completely replaced (e.g., a string typed into an input), the plain form is fine.

### Immutability: replace, never mutate

React decides whether to re-render by comparing the new state value to the old one with `Object.is`. For primitives this works automatically. For objects and arrays, React compares references — not deep contents. If you mutate an object in place, the reference stays the same, React sees no change, and the screen does not update.

```js
// WRONG — mutates the existing array, React sees no change
items.push(newItem);
setItems(items);

// RIGHT — creates a new array, React sees a different reference
setItems([...items, newItem]);
```

The same principle applies to objects: spread, don't mutate.

```js
// WRONG
todo.completed = true;

// RIGHT
{ ...todo, completed: true }
```

This is the single most common source of bugs in React. Internalize it now.

### Controlled inputs

An `<input>` element in HTML maintains its own internal state — whatever the user types is stored in the DOM. React has a different preference: let your component's state be the single source of truth, and make the DOM element reflect it.

A controlled input wires `value` to a state variable and `onChange` to a setter:

```jsx
<input
  value={text}
  onChange={e => setText(e.target.value)}
/>
```

Now the DOM input's displayed value is always exactly `text`. The user types a character, `onChange` fires, `setText` updates state, React re-renders, the input re-renders with the new value. The loop is complete and React owns the value.

```mermaid
sequenceDiagram
    participant U as User
    participant I as Input (DOM)
    participant C as Component
    participant S as State

    U->>I: types a character
    I->>C: onChange fires
    C->>S: setText(e.target.value)
    S-->>C: re-render scheduled
    C-->>I: renders with value={text}
    Note over I: Input now displays the new text
```

*The DOM never holds the truth on its own — it displays whatever state says, one loop later.*

An uncontrolled input (no `value` prop, or using `defaultValue`) is managed by the DOM. Both have uses, but controlled inputs are the standard for forms where you need to read, validate, or transform the input value.

### Where state lives: lifting state up

State should live in the lowest common ancestor of all components that need to read or change it. If only one component needs it, keep it there. If a parent and a child both need it, lift it to the parent and pass it down as props.

This is called **lifting state up**. It preserves one-way data flow: data flows down through props, user actions flow up through callback props.

```
TodoApp      ← state lives here
  ├── InputBar   ← receives onAdd callback
  └── TodoList   ← receives items + onToggle + onDelete
        └── TodoItem (×N)
```

`TodoItem` never holds its own "am I completed" state — the parent does. This makes the list the authoritative source of truth, and the items are pure display.

### Events

React event handlers are camelCase props (`onClick`, `onChange`, `onSubmit`) that accept functions. They receive a synthetic event object — a cross-browser wrapper around the native event — with the same shape as native events: `.target`, `.preventDefault()`, `.stopPropagation()`, etc.

```jsx
<button onClick={() => handleDelete(id)}>Delete</button>
```

Note the arrow function wrapper. If you wrote `onClick={handleDelete(id)}` you would call `handleDelete` immediately during render, not on click. Use an arrow function to defer the call, or define a named handler.

---

## The workflow (copy this)

Follow these steps every time you add state to a component:

1. **Identify what needs to change over time.** Only things that change and cause the UI to update need to be state. Derived values (totals, filtered lists) are computed during render, not stored.

2. **Decide where state lives.** Find the lowest common ancestor of all components that read or change it. If unsure, start lower and lift up when needed.

3. **Declare state with useState.** Pick a meaningful name, choose a sensible initial value.

4. **Wire up events.** Attach handlers to user interactions (`onClick`, `onChange`, `onSubmit`). Keep handlers in the same component that owns the state, or pass them down as props to children.

5. **Update state immutably.** For arrays: spread or filter into a new array. For objects: spread into a new object with overrides. Never mutate in place.

6. **Use the functional updater when the new value derives from the old value.** `setPrev => ...` not `setVal(val + 1)`.

7. **Read state in your JSX.** Trust React to re-render — you don't have to push the new value anywhere.

---

## Produce the artifact

Build a to-do list. The complete app has three files but you can start in one. Here is the full working implementation with all the concepts from this lesson:

```jsx
// TodoApp.jsx
import { useState } from 'react';

// ── Item shape: { id: number, text: string, completed: boolean }

function TodoItem({ todo, onToggle, onDelete }) {
  return (
    <li style={{ textDecoration: todo.completed ? 'line-through' : 'none' }}>
      <input
        type="checkbox"
        checked={todo.completed}
        onChange={() => onToggle(todo.id)}
      />
      {todo.text}
      <button onClick={() => onDelete(todo.id)}>✕</button>
    </li>
  );
}

function TodoList({ items, onToggle, onDelete }) {
  if (items.length === 0) return <p>Nothing here yet.</p>;
  return (
    <ul>
      {items.map(todo => (
        <TodoItem
          key={todo.id}
          todo={todo}
          onToggle={onToggle}
          onDelete={onDelete}
        />
      ))}
    </ul>
  );
}

export default function TodoApp() {
  // ── State lives here — the lowest common ancestor of all pieces
  const [items, setItems] = useState([]);
  const [text, setText] = useState('');

  // ── Handlers — all state mutations happen in the owner component

  function handleAdd(e) {
    e.preventDefault();
    const trimmed = text.trim();
    if (!trimmed) return;

    // Functional updater: new array derived from previous array
    setItems(prev => [
      ...prev,
      { id: Date.now(), text: trimmed, completed: false },
    ]);

    // Plain form is fine here — replacing text entirely, not deriving from it
    setText('');
  }

  function handleToggle(id) {
    setItems(prev =>
      prev.map(todo =>
        todo.id === id
          ? { ...todo, completed: !todo.completed }  // new object, not mutation
          : todo
      )
    );
  }

  function handleDelete(id) {
    setItems(prev => prev.filter(todo => todo.id !== id));
  }

  return (
    <div>
      <h1>To-Do</h1>

      {/* Controlled input — value is owned by React state */}
      <form onSubmit={handleAdd}>
        <input
          value={text}
          onChange={e => setText(e.target.value)}
          placeholder="Add a task…"
        />
        <button type="submit">Add</button>
      </form>

      <TodoList
        items={items}
        onToggle={handleToggle}
        onDelete={handleDelete}
      />
    </div>
  );
}
```

**What to notice as you read this:**

- `useState` is imported from `'react'` — that is the only import needed for state.
- `items` and `text` are both state, because they both change over time and drive the UI.
- Neither `TodoList` nor `TodoItem` holds any state — they are purely presentational. All they receive is data and callbacks.
- Every handler creates new arrays/objects rather than mutating existing ones.
- `handleAdd` and `handleToggle` both use the functional updater (`prev => ...`) because the new value is derived from the previous value.
- `setText('')` uses the plain form because it replaces the value entirely — it is not derived from the old value.
- The controlled input: `value={text}` + `onChange={e => setText(e.target.value)}`.
- `key={todo.id}` on `TodoItem` — React needs a stable, unique key to track list items across re-renders. Using array index as key is a common mistake (covered in Rung 7). Use a real ID.

**Extend it yourself:**

1. Add a "remaining tasks" count (`items.filter(t => !t.completed).length`) displayed below the list. Notice you do not need a third piece of state — it is derived.
2. Add a "Clear completed" button that filters out completed items.
3. Add an empty-state check that hides the list and shows a friendlier message.
4. Try breaking immutability deliberately — mutate `items` directly in `handleToggle` and watch the UI stop updating. Then fix it.

---

## Pitfalls

### 1. Mutating state directly

```jsx
// BUG
function handleToggle(id) {
  const todo = items.find(t => t.id === id);
  todo.completed = true;   // mutates the existing object
  setItems(items);          // same array reference — React bails out, no re-render
}

// FIX
setItems(prev => prev.map(t => t.id === id ? { ...t, completed: true } : t));
```

The symptom: you call the handler, nothing happens on screen, but the data is changing if you log it. React did a reference comparison, saw the same array, and skipped the re-render.

### 2. Reading stale state after calling setState

```jsx
// BUG
function handleDoubleIncrement() {
  setCount(count + 1); // count is still the old value
  setCount(count + 1); // reads the same old count again → only +1 net effect
}

// FIX
function handleDoubleIncrement() {
  setCount(prev => prev + 1);
  setCount(prev => prev + 1); // queued on the result of the previous updater → +2
}
```

### 3. Calling setState during render

```jsx
// BUG — causes an infinite render loop
function MyComponent() {
  const [x, setX] = useState(0);
  setX(x + 1); // called unconditionally during render → triggers render → repeat
  return <div>{x}</div>;
}
```

State updates belong in event handlers (or, carefully, in effects — covered in Rung 4). Never call a setter unconditionally at the top level of a component.

### 4. Confusing state with props

Props come from the parent and are read-only inside the component. State is owned by the component and can be changed with its setter. A common mistake is trying to "update a prop":

```jsx
// BUG — props are read-only
function Item({ label }) {
  label = 'new value'; // silently wrong — no re-render, and React may warn
}

// If you need a locally-editable version, copy it into state on mount
function Item({ initialLabel }) {
  const [label, setLabel] = useState(initialLabel);
}
```

Note: using `initialLabel` as the prop name (not `label`) signals clearly that it is only the starting value.

### 5. Forgetting to use a key on list items

```jsx
// BAD — React has no stable identity for each item
{items.map(item => <TodoItem todo={item} />)}

// GOOD
{items.map(item => <TodoItem key={item.id} todo={item} />)}
```

Without a `key`, React will warn, and toggling/deleting items may produce glitchy behavior because React cannot track which DOM node corresponds to which item. Never use array index as a key if the list can be reordered, filtered, or have items removed — use a stable, unique ID.

### 6. Initializing state from props without understanding the implication

```jsx
const [name, setName] = useState(props.initialName);
```

This copies `props.initialName` into state only on the first render. If `props.initialName` changes later, the state does NOT update automatically — the component is now "detached" from the prop. This is sometimes intentional (local edit buffer), but beginners often expect the state to track the prop. If you need state that always mirrors a prop, you either don't need state at all (just use the prop directly), or you need a `useEffect` with the prop as a dependency (Rung 4).

### 7. State update is async — don't rely on the new value immediately

```jsx
// BUG
setCount(count + 1);
console.log(count); // logs OLD value — the re-render hasn't happened yet

// If you need the new value in the same handler, compute it first
const newCount = count + 1;
setCount(newCount);
console.log(newCount); // correct
```

---

## Terms used

**State** — Data owned by a component that can change over time. Persists across re-renders of the same component instance. Declared with `useState`.

**useState** — The React hook that gives a functional component a persistent memory slot. Returns `[currentValue, setterFunction]`.

**Setter function (set function)** — The second element returned by `useState`. Calling it schedules a re-render with the new value. Does not change the current render's value.

**Re-render** — React calling your component function again to produce a new description of the UI. Triggered by a state update. React diffs the new description against the previous one and updates only the changed parts of the DOM.

**State as a snapshot** — Each render captures the value of state at that moment. Calling a setter doesn't change the captured value in the current render; it schedules a new render with a new snapshot.

**Batching** — React grouping multiple `setState` calls in the same event handler into a single re-render. Behavior in React 18+: automatic batching applies broadly, including inside `setTimeout` and `Promise` callbacks.

**Functional updater** — Passing a function `prev => next` to a setter instead of a plain value. React applies the function to the most recently queued state, enabling safe sequential updates. Required whenever the new value is derived from the previous value.

**Immutable update** — Creating a new object or array with the desired changes rather than modifying the existing one in place. Required because React uses reference equality to detect changes.

**Controlled input** — An `<input>` whose `value` prop is bound to React state and whose `onChange` handler updates that state. React owns the value; the DOM reflects it.

**Uncontrolled input** — An `<input>` that manages its own value in the DOM. React does not control its current value. Uses `defaultValue` for an initial value, and a ref to read the current value.

**Lifting state up** — Moving state from a child component to a parent (or ancestor) so that multiple children can share or be controlled by the same state.

**Event handler** — A function passed to a JSX event prop (`onClick`, `onChange`, `onSubmit`, etc.) that runs when the user interacts with the element. The natural home for state updates.

**Synthetic event** — React's cross-browser wrapper around native DOM events. Has the same interface as native events (`.target`, `.preventDefault()`, etc.) and is passed as the first argument to event handlers.

**Key prop** — A special prop (`key={...}`) on elements inside a list that gives React a stable identity for each element. Must be unique among siblings. Used by React's reconciliation algorithm to track which item is which across renders.

---

## Going deeper

You can now build any UI driven purely by user interactions and local component state. The next layer is the world outside React — network requests, timers, browser APIs, third-party libraries. These require **effects**, and the API is `useEffect`.

Rung 4 will establish the mental model: effects are not a place to run arbitrary code after render — they are a synchronization mechanism between React's render cycle and systems that live outside it. Grasping that framing early will save you from months of subtle bugs. You will also learn why React's Strict Mode deliberately runs effects twice in development, and what that reveals about your code.

Before moving on, make sure you can answer these questions without looking:

1. Why does calling `setValue(value + 1)` three times in a row only increment by 1?
2. What happens to the screen if you mutate an array in state directly and then call the setter with the same array reference?
3. What makes an input "controlled"?
4. If two sibling components both need to read and update the same piece of data, where does the state live?

If any of those give you pause, re-read the relevant section above and re-run the artifact exercise. These four concepts are load-bearing for everything that follows.
