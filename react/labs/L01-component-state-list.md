# Components, props, JSX & useState

> React is a one-way data machine: state lives at the top, flows down as props, and changes travel back up as function calls — every visible thing on screen is a pure consequence of that state.

## Intuition

Think of a whiteboard (the state) that one manager (the `Demo` component) controls. Workers (child components) can *read* what's written — that's **props**. When a worker needs to change something, they can't touch the whiteboard themselves; they shout up to the manager ("hey, add this task!") — that's a **callback**. The manager erases and rewrites, and everyone who was looking at the whiteboard instantly sees the update.

That one rule — **data flows down, events flow up** — is React's entire mental model. Everything else (hooks, context, server components) is built on top of it.

## What's actually happening

**JSX** is sugar for `React.createElement(...)` calls. It looks like HTML but it's JavaScript: `<TaskRow task={t} />` compiles to a function call that returns a description of what to render — not a real DOM node, just a plain object. React builds a virtual tree from these objects and updates only the real DOM nodes that changed.

**`useState`** is a hook that connects a variable to React's rendering engine. When you call `setTasks(newArray)`, React schedules a re-render, runs your component function again with the new value, diffs the result against the previous virtual tree, and patches only what changed. The key insight: calling `setTasks` with the *same array reference* (mutating in place) won't trigger a re-render, because React compares by reference. You always hand back a new array.

**Props** are the read-only inputs to a component — a plain object React passes as the first argument when it calls your function. A component cannot modify its own props.

**Lists & keys**: when you render an array of elements with `.map()`, each element needs a `key` prop that is stable and unique *within the list*. Keys let React identify which items were added, moved, or removed between renders. Without them, React diffs by position — removing item 0 makes everything shift, and React re-creates the wrong DOM nodes. With stable id keys, it surgically removes only the deleted item's node.

**Controlled inputs**: an `<input value={value} onChange={...} />` is *controlled* — React owns the displayed value, and every keystroke fires `onChange` to update state. If you omit `onChange`, the input becomes read-only. An *uncontrolled* input lets the DOM manage the value itself (via `ref`).

## Walkthrough

The PoC has four components, each illustrating one idea.

**`Demo`** — the root. It owns the single `tasks: Task[]` array in `useState`. Nothing else owns or duplicates this data. Every handler (`addTask`, `toggleTask`, `removeTask`) produces a new array and passes it to `setTasks`, triggering a re-render.

**`AddForm`** — owns exactly one piece of local state: the current input string. It's a *controlled* form: the `<input>` always shows `value` from state, and every keystroke calls `setValue`. On submit it calls the `onAdd` prop (a callback to `Demo`) and resets itself to `''`. Notice that `AddForm` does not touch the task list at all — it just reports what the user typed. The parent decides what to do with it.

**`TaskRow`** — owns no state. It receives a single `task` object plus two callbacks. It renders the task's text with a strikethrough when `done`, and fires `onToggle` or `onRemove` when the user clicks. The `key={task.id}` on the `<li>` in the parent (the `id` is stable and unique) means React will animate the exact removed item out, not shuffle others around.

**`Summary`** — pure display. No state, no callbacks. Receives `tasks` and derives counts with `.filter` and `.length`. This is *derived state* — the counts are never stored in `useState` because they're always computable from the array. Storing them separately would mean keeping two things in sync, which is where bugs live.

The **mini props inspector** at the top renders `JSON.stringify(tasks.map(...))` live so you can see the raw state object update as you interact — not just the visual result.

**Edge cases covered:** the submit button is `disabled` when the input is empty or whitespace-only (guarded by `value.trim()`), preventing blank tasks. The empty-list state shows a placeholder. The `AnimatePresence` wrapper from Framer Motion lets items animate out — without it, React would remove the DOM node instantly and there'd be nothing to animate.

## Tools

- **React** — the library. Every component is a plain function; the framework calls it on each render and manages the DOM delta. Use React DevTools to inspect the component tree and each component's current props and state.
- **React DevTools (browser extension)** — the indispensable companion: inspect the component tree, see live props/state on any node, highlight re-renders in real time (Components panel → gear → "Highlight updates when components render"). Use it whenever you're not sure why something re-rendered.
- **`useState`** — the hook that opts a value into React's render cycle. Use it for any piece of UI state that, when changed, should produce a new render.
- **Framer Motion (`motion.*`, `AnimatePresence`)** — wraps DOM elements with declarative enter/exit/layout animations. `AnimatePresence` is needed for *exit* animations because React normally removes the DOM node before you can animate it.
- **Lucide React** — a tree-shakeable SVG icon library; each icon is a React component.
- **Chrome DevTools → Elements panel** — inspect real DOM nodes after React renders; useful to see which nodes React actually touched (they flash in the inspector when updated). Use when an animation or style is wrong.
- **Chrome DevTools → Console** — log state and props directly; `console.log(tasks)` inside the component body prints on every render, which is a fast way to verify state shape.
