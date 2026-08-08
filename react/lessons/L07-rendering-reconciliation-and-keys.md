# The Rendering Model: Reconciliation, Keys, and the Compiler
> **Inside the black box**: React's render cycle, diffing algorithm, and how the Compiler turns manual memoization into a build-time default.

**Tier:** Advanced  ·  **Lesson handle:** Diagnose and fix a list that loses input focus and corrupts state on reorder (a classic index-key bug), then use the React DevTools Profiler to identify and eliminate one wasteful re-render — explaining whether the Compiler would have handled it for you.

---

## Intuition

Imagine you are a stage director responsible for resetting a theatre between acts. You have two options. Option A: tear the stage down to bare concrete and rebuild every prop, every light, every costume rack from scratch before the audience files back in. Option B: walk through with the previous act's blueprint in one hand and the next act's blueprint in the other, and only move or swap what actually changed.

React chose option B, and it called this process **reconciliation**.

Every time something changes — state, props, context — React does not reach into the browser DOM and surgically update a few attributes. It re-runs your component functions, producing a fresh description of what the UI should look like. That description is called the **virtual DOM** (or more precisely, the React element tree). React then compares this new description against the previous one, computes a minimal diff, and issues the minimum number of real DOM operations needed to bring the browser in sync. That comparison-and-commit dance is reconciliation.

This design gives you a beautiful programming model: write components as pure functions of state, and let React handle the DOM. But it also introduces behaviors that surprise developers who have not looked inside the box:

- Why does a parent re-rendering make every child re-render even if their props did not change?
- Why does my text input lose its value when I sort a list?
- Why does `React.memo` sometimes help and sometimes do nothing?
- What does the React Compiler actually remove from your plate?

This lesson opens the box.

---

## What's Actually Happening

### The Two Phases: Render and Commit

React's work happens in two distinct phases, and conflating them causes a lot of confusion.

**The render phase** is pure computation. React calls your component functions (and re-calls them when things change), builds the new element tree, and diffs it against the previous tree. No DOM is touched during this phase. Because the render phase is pure, React can pause, restart, or throw away work in this phase — which is the foundation of concurrent features (covered in L09).

**The commit phase** is when React actually applies changes to the DOM. It runs effects from `useLayoutEffect` synchronously after DOM mutations, then schedules `useEffect` callbacks asynchronously after the browser has painted. The commit phase cannot be interrupted.

This is why the rule "don't produce side effects in the render body" exists: the render phase may run more than once for a single committed output. React 18's Strict Mode intentionally double-invokes component functions in development to surface violations of this assumption.

```mermaid
flowchart TD
    A["State, props, or context changes"] --> B["Render phase<br/>(pure, interruptible)"]
    B --> C["Call component functions again"]
    C --> D["Build new element tree"]
    D --> E["Diff against previous tree"]
    E --> F["Commit phase<br/>(cannot be interrupted)"]
    F --> G["Apply DOM mutations"]
    G --> H["Run useLayoutEffect synchronously"]
    H --> I["Browser paints"]
    I --> J["Schedule useEffect callbacks"]
```
*No DOM is touched until the commit phase begins.*

### Reconciliation: The Diffing Rules

When React diffs the previous element tree against the new one, it uses a small set of heuristics that trade theoretical completeness for practical speed. Understanding these rules is the key to predicting behavior.

**Rule 1: Same type at the same position — update in place.**
If the previous tree had `<Button>` at position 0 and the new tree has `<Button>` at position 0, React reuses the existing DOM node and component instance, updating only changed attributes and props. The component's state survives.

**Rule 2: Different type at the same position — destroy and recreate.**
If the previous tree had `<Button>` at position 0 and the new tree has `<span>` at position 0, React unmounts `<Button>` (running its cleanup effects), removes its DOM node, and mounts a fresh `<span>`. All state is lost.

This means swapping `<input>` for `<textarea>` always resets input state, even if you move content around the element. It also explains a subtle gotcha: if you conditionally render a component with an early-return `if/else`, the positions in the tree can shift, triggering unexpected unmounts.

**Rule 3: Lists without keys use index-based identity.**
When React encounters a list of children with no `key` prop, it identifies each item by its position in the array. Item 0 is item 0, item 1 is item 1. If you insert an item at position 0, everything shifts: React now thinks item 0 changed (because its props differ from the previous item 0), item 1 changed, and so on — even though conceptually you just prepended one element. React updates every row in the DOM, preserving DOM nodes but assigning new data to them. Any uncontrolled state inside those rows (text typed into an `<input>`, scroll position, animation state) stays attached to the DOM node and is now associated with the wrong data. This is the index-key bug.

**Rule 4: Keys give items stable identity.**
When you supply a `key` prop, React uses it instead of position to match elements across renders. `<li key="alice">` in the new tree is the same element as `<li key="alice">` in the previous tree, regardless of where it moved in the array. React can now correctly track that Alice's row moved to a new position rather than that "position 3 changed content." The DOM node follows the identity, so uncontrolled state stays with the right item.

```mermaid
flowchart TD
    A["Same position in previous vs new tree"] --> B{"Same element type?"}
    B -- No --> C["Destroy old, mount new<br/>(all state lost)"]
    B -- Yes --> D{"Has a key prop?"}
    D -- No --> E["Match by index<br/>(index-key bug risk)"]
    D -- Yes --> F["Match by key<br/>(stable identity)"]
    F --> G["Update in place, state survives"]
    E --> H["Update in place by position,<br/>state may attach to wrong item"]
```
*Type and key together decide whether React reuses a DOM node or throws it away.*

### Why Children Re-render When Parents Do

This is the single most common source of "React is slow" complaints, and the mechanism is simple: **by default, when a component re-renders, every child function is called again.**

This is not a bug. It is the definition of re-rendering: React calls your function to get a new description of what the UI should look like. The render phase produces descriptions cheaply (it is just JavaScript function calls). The expensive part — DOM operations — is avoided by reconciliation. So re-rendering is not the same as repainting.

However, for components that are genuinely expensive to compute — deep trees, heavy calculations, large lists — you want to skip re-rendering when the output would be identical. That is where memoization enters.

### Bailout Conditions: When React Skips Re-rendering

React will skip calling a component function (bail out) under specific conditions:

1. **`React.memo`**: A higher-order component that wraps a function component. If the parent re-renders but the wrapped component's props pass a shallow equality check, React skips the render. Shallow equality means each prop must be `===` to its previous value. Because functions and objects are recreated on every parent render, any function or object prop passed directly will cause `React.memo` to fail its check — you need `useCallback` and `useMemo` on those values for `memo` to actually help.

2. **`useMemo`**: Memoizes the return value of a computation. React calls the factory function only when the dependencies change.

3. **`useCallback`**: Memoizes a function reference. Equivalent to `useMemo(() => fn, deps)`. The primary use is to stabilize callback props so that child components wrapped in `React.memo` see a stable reference.

4. **`useState` and `useReducer` same-value bail-out**: If you call a state setter with a value that is `Object.is`-equal to the current state, React bails out without re-rendering (after a brief internal check).

### Batching: Multiple State Updates, One Render

Since React 18, all state updates are **automatically batched** regardless of where they originate — event handlers, `setTimeout`, `Promise` callbacks, native event listeners. Before React 18, only updates inside React synthetic event handlers were batched; updates inside `setTimeout` or async callbacks triggered a separate render per `setState` call.

Automatic batching means:

```js
setTimeout(() => {
  setCount(c => c + 1);
  setFlag(f => !f);
  // React 18+: one re-render, not two
}, 1000);
```

If you ever need to opt out of batching (rare), `flushSync` from `react-dom` forces a synchronous commit mid-batch. This is an escape hatch, not a normal tool.

### React.memo and Referential Equality in Practice

Consider this pattern:

```jsx
function Parent() {
  const [count, setCount] = useState(0);

  const handleClick = () => {
    console.log('clicked');
  };

  return (
    <>
      <button onClick={() => setCount(c => c + 1)}>Increment</button>
      <ExpensiveChild onClick={handleClick} />
    </>
  );
}

const ExpensiveChild = React.memo(function ExpensiveChild({ onClick }) {
  console.log('ExpensiveChild rendered');
  return <button onClick={onClick}>Do work</button>;
});
```

Every time `count` changes and `Parent` re-renders, `handleClick` is a new function object. `React.memo` compares the new `onClick` prop to the previous one with `===`, sees `false`, and renders `ExpensiveChild` anyway. The `memo` did nothing.

Fix: stabilize the reference with `useCallback`.

```jsx
const handleClick = useCallback(() => {
  console.log('clicked');
}, []); // empty deps — function never changes
```

Now `ExpensiveChild` bails out correctly.

This dance — `memo` + `useCallback` + `useMemo` — is what the React Compiler eliminates.

### Keys: Rules and Failure Modes

**The key must be stable.** A key derived from the item's content or a database ID is stable. A key generated with `Math.random()` or `Date.now()` is not — React sees a new key on every render and unmounts/remounts the element, discarding all state. This is far worse than no key at all.

**The key must be unique among siblings.** Keys do not need to be globally unique, only unique within a sibling list.

**Never use array index as a key for lists that can reorder, filter, or prepend.** The index-as-key pattern is sometimes safe (static, append-only lists that never reorder), but it is never safer than a real ID. Default to real IDs.

**Keys are not props.** You cannot read `props.key` inside a component. If you need the ID inside the component, pass it as a separate prop.

**Keys can be used outside of lists.** You can put a `key` on any element to force React to treat a new value as a completely different component instance. This is the "reset trick": `<Profile key={userId} />` — when `userId` changes, React destroys the old `Profile` and mounts a fresh one, resetting all its state. This is cleaner than a `useEffect` that resets state in response to a prop.

### The React Compiler (v1.0, stable October 2025)

The React Compiler is a build-time Babel/SWC plugin that analyzes your component and hook code and automatically inserts memoization — the equivalent of `React.memo`, `useMemo`, and `useCallback` — wherever it would be safe and beneficial. It went stable as **v1.0 in October 2025**, having been battle-tested in production at Meta (including the Meta Quest Store) before the public release.

**What it does:** The Compiler proves, statically, which values in your component change between renders and which do not. It then emits code that caches those stable values, exactly as if you had manually written `useCallback` and `useMemo` throughout. You do not need to annotate your code or change your programming model.

**What it does not do:** It does not fix genuinely incorrect code. If your component violates the Rules of Hooks, reads mutable refs during render, or mutates state directly, the Compiler will either refuse to optimize that file or produce incorrect output. The Compiler opts specific components out of optimization when it cannot prove safety. You can inspect which components were optimized in the React DevTools.

```mermaid
flowchart TD
    A["Build-time: Compiler analyzes component"] --> B{"Follows Rules of React?<br/>(pure render, stable hook order, immutable state)"}
    B -- Yes --> C["Insert memoization automatically<br/>(memo / useMemo / useCallback equivalent)"]
    B -- No --> D["Opt component out of optimization<br/>(or produce incorrect output)"]
```
*The Compiler's silence on a component is itself a signal something violates the Rules of React.*

**Prerequisites:** Your code must follow the Rules of React (immutable state, pure render functions, stable hook call order). The Compiler enforces these rules more strictly than the runtime — code that "worked" in production despite violations may fail Compiler analysis.

**Setup for common environments (check current docs for exact versions):**

For Next.js:
```js
// next.config.js
module.exports = {
  reactCompiler: true,
};
```

For Vite (as of Vite 8 / @vitejs/plugin-react v6, which dropped Babel in favor of oxc):
```js
// vite.config.js
import react, { reactCompilerPreset } from '@vitejs/plugin-react';
import babel from '@rolldown/plugin-babel';

export default defineConfig({
  plugins: [
    react(),
    babel({ presets: [reactCompilerPreset()] }),
  ],
});
```

Install:
```
npm install --save-dev --save-exact babel-plugin-react-compiler@latest
```

> Always check the [React Compiler docs](https://react.dev/learn/react-compiler) for the current recommended setup — the integration path changes as Vite and Next.js major versions evolve.

**What this means for manual memoization:** On Compiler-enabled projects, you should stop writing `useMemo`, `useCallback`, and `React.memo` for performance reasons. The Compiler handles it more accurately than humans do (it never forgets a dep, never over-memoizes). Reserve those hooks for semantic needs: `useCallback` when a stable ref is required by an external API, `useMemo` when you need referential stability for a downstream `useEffect` dependency.

On projects that have not yet adopted the Compiler, manual memoization remains the tool. The key discipline is: **measure first, then memoize.** Blind `useMemo` everywhere adds overhead (dependency comparison cost) and cognitive load without guaranteed benefit.

---

## The Workflow (Copy This)

### Part A: Diagnose and Fix the Index-Key Bug

1. **Build the broken list.** Create a component that renders a list of items, each with an `<input>` for a label. Use `key={index}` (or no key). Type something into one of the inputs.

2. **Trigger the bug.** Add a "Reverse" button that reverses the array order. Click it with text typed in an input. Observe that the text stays in the same DOM position instead of following the item.

3. **Open React DevTools → Components tab.** Hover over the list items. Notice that React cannot tell you "this is the Alice component" — it just sees "item at index N."

4. **Fix the key.** Replace `key={index}` with `key={item.id}` (or another stable, unique identifier per item). Reverse again. Confirm the input text follows the correct item.

5. **Verify in DevTools.** After the fix, React correctly tracks items by identity. The input state stays with the right item through any reorder.

### Part B: Profile and Eliminate a Wasteful Re-render

1. **Open React DevTools → Profiler tab.** Click the record button (circle icon).

2. **Trigger an interaction** — click a button, type in an input, anything that causes state to change.

3. **Stop recording.** The Profiler shows a flamegraph. Each bar is a component. Width represents render time. Gray means React skipped it (bailed out). Color (yellow → red) means it rendered and took longer.

4. **Click a colored bar.** The right panel shows "Why did this render?" — possible reasons: props changed, state changed, parent rendered, hooks changed.

5. **Identify the wasteful render.** Look for a leaf component that rendered because "parent rendered" despite its own props not changing. This is a candidate for memoization.

6. **Apply the fix:**
   - Wrap the component in `React.memo`.
   - Stabilize any callback props passed to it with `useCallback` in the parent.
   - Stabilize any object props with `useMemo` in the parent.

7. **Record again.** Confirm the component now shows gray (skipped) in the flamegraph.

8. **Ask: would the Compiler have handled this?** If the component and its parent follow the Rules of React, yes — the Compiler would have inserted exactly these optimizations automatically. If the Compiler is available for your project, enable it and remove the manual `memo`/`useCallback`/`useMemo` you just added; the Compiler's version is more accurate.

---

## Produce the Artifact

### Artifact 1: The Index-Key Bug (Build This)

```jsx
import { useState } from 'react';

// Buggy version — uses index as key
function TodoListBuggy() {
  const [items, setItems] = useState([
    { id: 1, label: 'Buy groceries' },
    { id: 2, label: 'Walk the dog' },
    { id: 3, label: 'Write tests' },
  ]);

  const reverse = () => setItems(prev => [...prev].reverse());

  return (
    <div>
      <button onClick={reverse}>Reverse order</button>
      <ul>
        {items.map((item, index) => (
          // BUG: key={index} ties DOM node to position, not identity
          <li key={index}>
            <span>{item.label}</span>
            {/* Type something here, then click Reverse */}
            <input placeholder="type a note..." />
          </li>
        ))}
      </ul>
    </div>
  );
}

// Fixed version — uses stable item ID as key
function TodoListFixed() {
  const [items, setItems] = useState([
    { id: 1, label: 'Buy groceries' },
    { id: 2, label: 'Walk the dog' },
    { id: 3, label: 'Write tests' },
  ]);

  const reverse = () => setItems(prev => [...prev].reverse());

  return (
    <div>
      <button onClick={reverse}>Reverse order</button>
      <ul>
        {items.map((item) => (
          // FIXED: key={item.id} ties DOM node to the item's identity
          <li key={item.id}>
            <span>{item.label}</span>
            <input placeholder="type a note..." />
          </li>
        ))}
      </ul>
    </div>
  );
}
```

**Exercise:** Mount `TodoListBuggy`. Type "remember to..." into the first input. Click Reverse. The text stays at the top. Now mount `TodoListFixed` and repeat. The text follows its item.

### Artifact 2: Memoization Anatomy (Study This)

```jsx
import { useState, useCallback, useMemo, memo } from 'react';

// A child component doing "expensive" work
const ExpensiveList = memo(function ExpensiveList({ items, onDelete }) {
  console.log('[ExpensiveList] rendered');
  return (
    <ul>
      {items.map(item => (
        <li key={item.id}>
          {item.name}
          <button onClick={() => onDelete(item.id)}>Delete</button>
        </li>
      ))}
    </ul>
  );
});

function Parent() {
  const [count, setCount] = useState(0);
  const [items, setItems] = useState([
    { id: 1, name: 'Alpha' },
    { id: 2, name: 'Beta' },
  ]);

  // Without useCallback, this is a new function on every render.
  // ExpensiveList would re-render on every count increment even though
  // its data hasn't changed.
  const handleDelete = useCallback((id) => {
    setItems(prev => prev.filter(item => item.id !== id));
  }, []); // stable — only depends on the setter, which is itself stable

  // Without useMemo, this derived value recomputes on every render.
  const sortedItems = useMemo(
    () => [...items].sort((a, b) => a.name.localeCompare(b.name)),
    [items]
  );

  return (
    <div>
      <p>Count: {count}</p>
      <button onClick={() => setCount(c => c + 1)}>
        Increment (should NOT re-render list)
      </button>
      <ExpensiveList items={sortedItems} onDelete={handleDelete} />
    </div>
  );
}
```

**With the React Compiler enabled:** Delete the `memo()` wrap, the `useCallback`, and the `useMemo`. The Compiler inserts equivalent optimizations at build time. Watch the Profiler — `ExpensiveList` still bails out on count increments.

### Artifact 3: The Key Reset Trick

```jsx
// Use a key to reset all child state when a logical entity changes.
// No useEffect needed to "clear the form" when userId changes.
function UserProfile({ userId }) {
  return <ProfileForm key={userId} userId={userId} />;
}

function ProfileForm({ userId }) {
  const [bio, setBio] = useState('');
  // When userId changes, React destroys this instance entirely
  // and mounts a fresh one — bio resets to '' automatically.
  return (
    <textarea
      value={bio}
      onChange={e => setBio(e.target.value)}
      placeholder={`Bio for user ${userId}`}
    />
  );
}
```

---

## Pitfalls

### 1. Using array index as key for mutable lists

**Symptom:** Inputs retain wrong values after sort/filter/reorder. Animations play on the wrong item. State appears to jump between rows.

**Fix:** Use a stable, unique identifier per item (`item.id`, a UUID). Index is only safe for append-only, never-reordered, never-filtered lists — and even then, a real ID is safer.

---

### 2. Generating keys with `Math.random()` or timestamps

**Symptom:** Every render, all items flicker. Inputs lose focus. Animations restart.

**Root cause:** A new random key means React sees a new element, unmounts the old, and mounts a fresh one — every render.

**Fix:** Generate the ID once when the data is created (on server, in reducer initial state, etc.), not during render.

---

### 3. Assuming `React.memo` works without stabilizing prop references

**Symptom:** You wrap a component in `memo`, but the Profiler still shows it rendering on every parent update.

**Root cause:** An inline object (`style={{ color: 'red' }}`) or inline function (`onClick={() => …}`) is a new reference on every render. Shallow equality fails.

**Fix:** Either move the object/function outside the component (if static), or use `useMemo`/`useCallback` to stabilize the reference. Alternatively, enable the React Compiler — it handles this automatically.

---

### 4. Memoizing everything preemptively

**Symptom:** Every component is wrapped in `memo`. Every callback has `useCallback`. Performance is no better and code is harder to read.

**Root cause:** `useMemo` and `useCallback` have overhead (dependency comparison, cache storage). They are only profitable when the avoided work is more expensive than the comparison.

**Fix:** Profile first. Memoize only what the profiler identifies as a problem. Or enable the React Compiler and remove manual memoization entirely — the Compiler applies it more precisely.

---

### 5. Putting a key on the wrong element to reset state

**Symptom:** You want to reset state in a child when a parent prop changes, so you add `useEffect` to explicitly call setters. This is L06's anti-pattern.

**Fix:** Put a `key` on the child. When the key changes, React unmounts the old instance and mounts a fresh one. No effect needed.

```jsx
// Anti-pattern
function Child({ userId }) {
  const [bio, setBio] = useState('');
  useEffect(() => {
    setBio(''); // fighting React
  }, [userId]);
  // ...
}

// Better: let React handle it
<Child key={userId} userId={userId} />
```

---

### 6. Expecting the React Compiler to fix incorrect code

**Symptom:** You enable the Compiler and see warnings about components being skipped, or behavior changes unexpectedly.

**Root cause:** The Compiler requires the Rules of React to be followed. Mutating state directly, reading mutable refs during render, or producing side effects in render bodies will cause the Compiler to refuse to optimize those components (or, in some edge cases, produce incorrect output).

**Fix:** Fix the underlying code violation. The Compiler's refusal is the correct signal that the code was wrong before the Compiler arrived.

---

### 7. Confusing the render phase with the commit phase

**Symptom:** You are surprised that `console.log` in a component body fires twice in development (Strict Mode), or that your "side effect" in the render body runs before the DOM updates.

**Fix:** Remember: the render phase is pure computation that may run multiple times. Put side effects only in `useEffect` (after commit) or `useLayoutEffect` (synchronously after commit, before paint). Never in the render body.

---

## Terms Used

**Render phase** — The pure, interruptible phase where React calls component functions and builds the new element tree. No DOM mutations occur here.

**Commit phase** — The phase where React applies the computed diff to the DOM, runs `useLayoutEffect` synchronously, then schedules `useEffect` asynchronously. Cannot be interrupted.

**Reconciliation** — The process of diffing the previous element tree against the new one to determine the minimum set of DOM operations needed.

**Virtual DOM** — React's in-memory description of the UI (the element tree), as distinct from the actual browser DOM. Reconciliation compares two virtual DOM snapshots.

**Key** — A special React prop (not accessible as `props.key`) that gives a list element a stable identity across renders, allowing React to match the correct DOM node regardless of position.

**Stable key** — A key derived from data that does not change (a database ID, a UUID). Contrast with unstable keys (random numbers, array indices in mutable lists).

**Index-key bug** — The class of bugs that arise from using array index as a key: uncontrolled state attaches to the wrong DOM node after reorder, filter, or insertion.

**React.memo** — A higher-order component that wraps a function component and bails out of re-rendering if all props pass a shallow equality check.

**Shallow equality** — Each value in the new props is `===` to the corresponding value in the previous props. Objects and functions compare by reference, not content.

**useCallback** — A hook that memoizes a function reference, returning the same function object between renders as long as dependencies are unchanged. Primarily used to stabilize callbacks passed to `memo`-wrapped children.

**useMemo** — A hook that memoizes a computed value, re-running the factory only when dependencies change. Used to avoid expensive recalculations and to stabilize object references.

**Bailout** — React's term for skipping the render of a component because it can prove the output would be the same (via `React.memo`, same-value state, etc.).

**Batching** — React's behavior of grouping multiple state updates triggered close together into a single re-render. Since React 18, batching is automatic across all contexts (event handlers, `setTimeout`, promises).

**React Compiler** — A build-time Babel/SWC plugin (stable v1.0, October 2025) that statically analyzes component and hook code and inserts memoization automatically, replacing the need for manual `React.memo`, `useMemo`, and `useCallback` in performance-critical paths.

**Flamegraph** — The visualization in the React DevTools Profiler that shows a component tree laid out horizontally, with bar width representing render time and color intensity indicating relative cost.

**"Why did this render?"** — The React DevTools Profiler tooltip that explains why a specific component rendered: props changed, state changed, parent rendered, or a hook changed.

**Key reset trick** — Deliberately changing a component's `key` to force React to unmount the old instance and mount a fresh one, resetting all state without a `useEffect`.

**`flushSync`** — A `react-dom` escape hatch that forces a synchronous commit, opting out of automatic batching for a specific block of state updates. Use sparingly.

---

## Going Deeper

**React DevTools Profiler:** Install the React DevTools browser extension and spend 30 minutes profiling a real interaction in your own app. The flamegraph will immediately surface components you did not know were re-rendering. Pay attention to "Why did this render?" — props changed vs. parent rendered vs. hooks changed are three distinct problems with different fixes.

**The React Compiler docs:** Read the [React Compiler reference](https://react.dev/learn/react-compiler) — specifically the section on which components the Compiler opts out of optimizing and why. This tells you exactly which code patterns to eliminate from your codebase.

**Concurrent features:** Now that you understand the render phase, you are ready for L09 — Concurrency, Suspense, and Performance at Scale. The concurrent scheduler is built on top of the render/commit split you just learned: it can interrupt and restart the render phase for low-priority work while keeping the commit phase atomic. Suspense and `useTransition` make sense the moment you know that "interrupting a render" is safe precisely because the render phase has no side effects.
