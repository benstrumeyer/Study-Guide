# React — From Components to Architecture: Dictionary

> Alphabetically sorted glossary of every term of art across the React ecosystem.
> Verified against react.dev as of React 19 / React 19.2 (June 2026).

---

## A

**Action**
A function passed to form elements or transition APIs that performs an asynchronous operation (network request, mutation) and returns a result. React 19 integrates Actions with `<form>` elements, `useActionState`, `useOptimistic`, and `useTransition` so that pending state, optimistic updates, and error handling all compose cleanly around a single async function.

**Architecture Decision Record (ADR)**
A short document that captures a significant architectural choice — the context forcing the decision, the options considered, and the rationale for what was chosen. In React projects ADRs typically live in `/docs/decisions/` and record choices such as state-management library selection, RSC adoption, or routing strategy. They are write-once and append-only so the reasoning stays visible as the codebase evolves.

**Automatic batching**
See *Batching*.

---

## B

**Bailout**
React's term for skipping a re-render. A component "bails out" when React determines its output cannot have changed — for example, when `React.memo` sees identical props (by referential equality), or when a `useState` setter is called with the same value as the current state. Bailout saves the cost of diffing and committing.

**Batching**
The process of grouping multiple `setState` calls triggered in the same event into a single re-render. React 18 introduced *automatic batching*, which extends this behaviour to async callbacks, `setTimeout`, and native event handlers — previously only synthetic React events were batched. Reduces unnecessary renders.

---

## C

**Children**
The special `props.children` value that holds whatever JSX was nested between a component's opening and closing tags. Can be a single element, an array of elements, a string, `null`, or a render function (see *Render prop*). React provides utilities like `React.Children.map` for iterating over children, though direct composition is usually preferred.

**Cleanup function**
A function optionally returned from a `useEffect` (or `useLayoutEffect`) callback. React calls it before the component unmounts and before re-running the effect when dependencies change, allowing subscriptions, timers, or event listeners to be torn down. React 19 also allows ref callbacks to return a cleanup function that runs on unmount.

**Client Component**
In the React Server Components model, any component that opts into client-side interactivity by placing `'use client'` at the top of its file (or by being imported into a file that does). Client Components are bundled and sent to the browser; they can use state, effects, browser APIs, and event handlers. They may receive Server Components as `children` props but cannot import Server Components directly.

**Code splitting (lazy)**
The practice of splitting an application's JavaScript bundle into smaller chunks that are loaded on demand rather than all at once. In React, `React.lazy()` accepts a dynamic `import()` call and returns a component that suspends until the chunk is ready; it must be wrapped in `<Suspense>` to display a fallback during the load. Example: `const Chart = React.lazy(() => import('./Chart'))`.

**Commit phase**
The second phase of a React render cycle. After the render phase produces a description of the new UI, the commit phase applies that description to the real DOM (or native host), calls `ref` assignments, and fires lifecycle effects (`useLayoutEffect`, then `useEffect`). The commit phase is synchronous and cannot be interrupted. See also *Render phase*.

**Component**
The fundamental unit of a React application — a function that accepts props and returns React elements describing a piece of UI. Components are composable, reusable, and independently renderable. In modern React, all components are functions; class components still work but are considered legacy.

**Composition**
Structuring UIs by nesting and combining simpler components rather than by inheritance. React strongly favours composition: a "container" component can accept arbitrary `children` or render-prop functions, enabling flexible layouts without tight coupling.

**Concurrent rendering**
A rendering model introduced in React 18 that allows React to prepare multiple versions of the UI simultaneously and interrupt, pause, or abandon in-progress renders. This enables features like `useTransition`, `useDeferredValue`, and `Suspense` with streaming. Concurrent rendering requires opt-in via `ReactDOM.createRoot` (the legacy `ReactDOM.render` uses the old synchronous model).

**Context Provider**
A component produced by `React.createContext()` and accessed as `MyContext.Provider`. It wraps a subtree and makes a value available to any descendant that calls `useContext(MyContext)`, without passing the value through intermediate component props. When the Provider's `value` prop changes, all consuming descendants re-render.

**Controlled component**
A form element whose value is driven entirely by React state. The element's `value` (or `checked`) prop is bound to state, and changes are handled via `onChange` callbacks that call `setState`. This makes the component's value always in sync with the React state tree. Contrast with *Uncontrolled component*.

**Custom hook**
A plain JavaScript function whose name starts with `use` and that calls one or more built-in React hooks. Custom hooks let you extract and share stateful logic between components without changing component structure. Example: `useWindowSize` that returns the current viewport dimensions using `useState` and `useEffect`.

---

## D

**Dependency array**
The second argument to `useEffect`, `useMemo`, `useCallback`, and related hooks — an array of values that React compares between renders to decide whether to re-run the hook. An empty array (`[]`) means run once on mount. Omitting it means run after every render. Stale closures result from listing too few dependencies; excessive re-runs result from listing unstable references.

**Derived state**
State that can be computed from other state or props rather than stored independently. Storing derived values in `useState` leads to synchronisation bugs; instead, compute them inline during render. Example: `const fullName = firstName + ' ' + lastName` needs no separate state variable.

**Diffing**
The algorithm React uses during reconciliation to compare the previous and current element trees and determine the minimal set of DOM mutations required. React diffs element types first: if the type changes, the old subtree is destroyed; if it stays the same, only changed props are updated. The `key` prop helps React identify list items across diffs. See also *Reconciliation*.

---

## E

**Element**
A plain JavaScript object describing a node in the UI tree — its type (string tag name or component function), props, and children. Elements are lightweight and immutable; they are what JSX compiles to. Components return elements; React uses them to build and update the real DOM. An element is a *description*, not a live DOM node.

**Error boundary**
A class component that implements `static getDerivedStateFromError()` and/or `componentDidCatch()` to catch JavaScript errors thrown anywhere in its child tree during rendering, in lifecycle methods, and in constructors. When an error is caught, the error boundary can render a fallback UI instead of crashing the whole tree. In React 19, function-component error boundaries are proposed but not yet stable — class components remain the standard mechanism. Errors thrown in event handlers are not caught by error boundaries; use `try/catch` there.

---

## F

**Fiber**
React's internal reconciliation unit — an object that represents a single component instance in the work-in-progress tree. The Fiber architecture (introduced in React 16) enables incremental rendering by breaking work into units that can be paused, prioritised, and resumed. Fibers are an implementation detail not exposed in the public API.

**forwardRef**
A utility that wraps a function component so it can receive a `ref` from a parent and attach it to a DOM node or expose it via `useImperativeHandle`. In React 19, `ref` is available as a plain prop, making `forwardRef` unnecessary; it is retained for backward compatibility but will be deprecated in a future release.

**Fragment**
A React built-in (`<React.Fragment>` or the shorthand `<>…</>`) that groups multiple children without adding an extra DOM node. Useful when a component must return multiple siblings. The long form `<React.Fragment key={id}>` supports the `key` prop for keyed lists.

---

## H

**Hooks**
Functions whose names start with `use` that let function components tap into React features — state, effects, context, refs, and more. Hooks may only be called at the top level of a function component or another hook; they cannot be called conditionally or inside loops. See *Rules of Hooks*.

**Hydration**
The process by which React attaches event listeners and reactive logic to server-rendered HTML already present in the browser, making it fully interactive without re-rendering from scratch. In React 19, React replays missed interactions (e.g., form submissions) during hydration so users who interact before hydration completes do not lose their actions. Mismatch between server and client renders produces hydration errors. See also *Streaming SSR*.

---

## I

**Immutable update**
The practice of never directly mutating state objects or arrays; instead, creating new references with the desired changes. Necessary because React compares state by reference: `setState(prev => [...prev, newItem])` triggers a re-render, while `prev.push(newItem)` and `setState(prev)` does not. Libraries like Immer make immutable updates ergonomic by allowing draft-style mutations that are translated into new objects behind the scenes.

---

## J

**JSX**
A syntax extension for JavaScript that looks like HTML and compiles to `React.createElement()` calls (or the modern JSX transform's `_jsx()` calls). JSX is not valid JavaScript on its own — it requires a compiler step (Babel, SWC, or the TypeScript compiler). Curly braces `{}` embed JavaScript expressions inside JSX. JSX is optional; React can be used with plain `createElement` calls, but JSX is almost universally preferred for readability.

---

## K

**Key**
A special string (or number) prop that React uses to identify list items across renders. Keys must be unique among siblings. When an item's key matches a key from the previous render, React reuses its component instance and state; when a key is new or removed, React mounts/unmounts the corresponding component. Using array indices as keys causes subtle bugs when list order changes; stable, unique IDs are preferred.

---

## L

**Lifting state up**
A pattern for sharing state between sibling components by moving that state into their closest common ancestor and passing it down as props. The ancestor becomes the single source of truth, and children communicate changes via callback props. It is the fundamental React data-sharing pattern before reaching for context or external state managers.

**List virtualization**
A performance technique that renders only the visible portion of a large list, mounting and unmounting (or recycling) items as the user scrolls. Libraries like `react-window` and `react-virtual` implement this pattern, reducing DOM node count and paint time for lists with thousands of items.

---

## M

**Memoization**
Caching the result of an expensive computation or component render and returning the cached value when inputs have not changed. React provides `useMemo` (memoize a value), `useCallback` (memoize a function reference), and `React.memo` (memoize a component's output). The React Compiler automates most manual memoization as of its v1.0 release (October 2025). See also *React Compiler*.

---

## O

**One-way data flow**
React's core data model: data flows downward from parent to child through props, and events flow upward through callback functions. No child can directly mutate a parent's state. This unidirectional pattern makes data relationships predictable and bugs traceable.

---

## P

**Portal**
A React feature (`ReactDOM.createPortal(children, domNode)`) that renders children into a different DOM node than the one the component is mounted in — typically used for modals, tooltips, and overlays that need to escape an ancestor's `overflow: hidden` or `z-index` context. The portal's children still live in the React tree for context and event purposes.

**Prop drilling**
The pattern (and its associated pain) of passing props through multiple layers of intermediate components that do not use those props themselves, just to get data to a deeply nested consumer. Solutions include Context, component composition (passing components as props), or external state managers. Prop drilling is not inherently wrong for shallow trees but becomes a maintenance problem at depth.

**Props**
The read-only inputs to a React component — a plain JavaScript object containing all attributes passed to the component in JSX. Components must not modify their own props. Separating props (external interface) from state (internal memory) is the foundation of React's component model.

---

## R

**React Compiler**
A build-time tool (formerly "React Forget") that statically analyses React component code and automatically inserts the equivalent of `memo`, `useMemo`, and `useCallback` where it is safe to do so. This eliminates most manual memoization while preserving correct semantics. React Compiler v1.0 was released in October 2025; it is compatible with React 17 and above. When the compiler is active, hand-written memoization is largely redundant.

**React Testing Library (RTL)**
A testing utility that renders components into a real (jsdom) or simulated DOM and provides queries that find elements the way a user would — by role, label text, placeholder, or visible text. RTL encourages testing behaviour over implementation details (avoiding querying by component internals), making tests more resilient to refactors.

**React.memo**
A higher-order component that wraps a function component and skips re-rendering if its props have not changed (compared by shallow reference equality). Equivalent to `PureComponent` for function components. Accepts an optional custom comparison function as a second argument. With the React Compiler, explicit `React.memo` wrapping is largely automatic.

**Reconciliation**
The process by which React compares the previous element tree with the newly returned element tree and determines what changes to apply to the host environment. React uses a heuristic O(n) algorithm rather than a fully general tree diff: it compares elements of the same type at the same position, and uses `key` props to match list items. See also *Diffing*, *Fiber*.

**Re-render**
A new invocation of a component function triggered by a state change, a prop change, or a context value change. Re-renders are how React keeps the UI in sync with state. React does not directly mutate the DOM on every re-render; it diffs the new output against the old and applies only the delta. See also *Bailout*, *Batching*.

**Re-render storm**
A performance pathology where a state or context change triggers an excessive cascade of unnecessary re-renders, often because context values are new object or array references on every render, or because a parent re-renders many children that individually call expensive effects. Remedies include memoizing context values, splitting contexts, and using `React.memo` or the React Compiler.

**Referential equality**
JavaScript's default comparison for objects and functions: two values are equal only if they point to the exact same memory reference (`===`). React relies on referential equality when comparing dependency arrays and props in `useMemo`, `useCallback`, and `React.memo`. Creating a new object or function literal on every render creates a new reference even if the contents are identical, defeating memoization.

**Render phase**
The first phase of a React render cycle, where React calls component functions to produce new element trees. The render phase is pure (no side effects) and may be interrupted or restarted in concurrent mode. See also *Commit phase*.

**Render prop**
A pattern where a component accepts a function as a prop and calls that function to produce its rendered output, passing internal data as arguments. Enabled flexible code reuse before hooks. Example: `<List render={item => <Row item={item} />} />`. Largely superseded by custom hooks but still used in some cases (e.g., `react-hook-form`'s `Controller`).

**Rules of Hooks**
Two constraints enforced by React (and the `eslint-plugin-react-hooks` linter): (1) Only call hooks at the top level — not inside conditionals, loops, or nested functions. (2) Only call hooks from React function components or custom hooks — not from plain JavaScript functions. These rules ensure hook call order is stable across renders, which is how React associates each hook call with its internal slot.

---

## S

**Server Action**
The older term for a *Server Function* callable from client code. As of 2024 the React team renamed the concept to "Server Functions" to distinguish between those called from Server Components and those called from Client Components, but the term "Server Action" remains common in frameworks like Next.js.

**Server Component (RSC)**
A component that runs exclusively on the server (or at build time) and never ships its code to the browser. Server Components can directly access databases, file systems, and server-only APIs, and can `await` async data without `useEffect`. They cannot use state, effects, or browser APIs. Server Components are stable in React 19 and are the default in frameworks like Next.js App Router.

**Server Function**
An `async` function marked with `'use server'` that executes on the server but can be called from Client Components. When called from a Client Component, the browser sends a serialised request to the server, the function runs there, and the result (or thrown error) is returned. Enables mutations and form actions without manual API routes.

**Server state vs. client state**
A conceptual distinction between data that lives on the server (fetched from a database or API, cached, and synchronised) and data that is purely local to the browser session (UI toggles, form input, modal open/closed). React Server Components model server state as async data fetched during render; libraries like TanStack Query manage the caching and synchronisation of server state in Client Components.

**State**
A component's private memory — data that persists across renders and triggers a re-render when updated. State is local and encapsulated; it cannot be read or changed by other components unless explicitly exposed through props or context. In function components, state is managed with the `useState` or `useReducer` hooks.

**Strict Mode**
A development-only wrapper (`<React.StrictMode>`) that activates additional checks and intentionally double-invokes render functions and effects to help detect side effects, deprecated APIs, and unexpected mutations. Strict Mode has no effect in production builds.

**Streaming SSR**
A server-side rendering technique where HTML is sent to the browser incrementally as it is produced, rather than waiting for the entire page to be ready. React uses `renderToPipeableStream` (Node.js) or `renderToReadableStream` (edge runtimes) to stream HTML, allowing the browser to display content and load scripts sooner. `<Suspense>` boundaries act as streaming checkpoints: React flushes the fallback immediately, then streams the real content when it resolves.

**Suspense**
A built-in React component (`<Suspense fallback={…}>`) that catches "suspended" children — components that have signalled they are not yet ready to render (by throwing a Promise or using `React.lazy`). Suspense renders the `fallback` while waiting and swaps in the real content when it resolves. In React 19, when a component suspends, React immediately commits the fallback without waiting for sibling trees, improving perceived performance. Suspense works with `React.lazy`, data libraries that integrate with it, and Server Components.

---

## T

**Tree**
The hierarchical structure of React elements and components that represents the UI. React maintains two trees internally during reconciliation: the "current" tree (what's on screen) and the "work-in-progress" tree (what's being computed). After the commit phase the work-in-progress tree becomes the current tree.

---

## U

**`use()` API**
A React API (stable in React 19) that reads the value of a resource — either a `Promise` or a Context — inside a component. Unlike hooks, `use()` can be called conditionally and inside loops. When passed a Promise, it integrates with Suspense: the component suspends until the Promise resolves. When passed a Context object, it reads the current context value (equivalent to `useContext` but callable anywhere).

**`use client` directive**
A string literal `'use client'` placed at the very top of a file that marks all exports from that file as Client Components (or client-side entry points). The React bundler uses this to determine the client/server split. Any component that uses state, effects, or browser APIs must be in a `'use client'` file or a file imported by one.

**`use server` directive**
A string literal `'use server'` placed at the top of an async function or an entire file to mark the function(s) as Server Functions. When called from a Client Component, the runtime serialises the arguments, executes the function on the server, and returns the serialised result. Server Functions are the foundation of Server Actions and form mutation patterns in RSC-capable frameworks.

**`useActionState`**
A hook that wraps an async Action function and returns `[state, dispatch, isPending]`. It manages the pending state, the last result, and error handling for that action. Similar to `useReducer` but designed for async side effects triggered by user actions such as form submissions. Defined in `react` (not `react-dom`).

**`useCallback`**
A hook that memoizes a function reference, returning the same function object across renders as long as its dependencies have not changed. Useful when passing callbacks to memoized child components or including functions in effect dependency arrays. With the React Compiler, explicit `useCallback` is largely automated.

**`useContext`**
A hook that reads the current value of a React context. The component re-renders whenever the nearest `Provider` above it updates its `value`. Replaces the legacy Context consumer render prop pattern.

**`useDeferredValue`**
A hook that accepts a value and returns a "deferred" copy that lags behind the original during high-priority renders. React processes urgent updates (e.g., typing) immediately and schedules the deferred re-render at lower priority, making the UI feel responsive. The deferred render is interruptible — if a newer value arrives, React abandons the in-progress deferred render and restarts.

**`useEffect`**
A hook for synchronising a component with an external system — network requests, subscriptions, timers, or direct DOM manipulation. The callback runs after the commit phase. Dependencies control when it re-runs; returning a cleanup function handles teardown. Avoid `useEffect` for deriving state from props or for event handling; prefer `useLayoutEffect` when synchronous DOM measurements are required.

**`useFormStatus`**
A React DOM hook (imported from `react-dom`) that returns `{ pending, data, method, action }` describing the status of the nearest enclosing `<form>` submission. Useful for disabling submit buttons or showing loading indicators in design-system components that do not own the form element directly.

**`useImperativeHandle`**
A hook that customises what value is exposed on a `ref` attached to a component, used in conjunction with `forwardRef` (React 18 and earlier) or the `ref` prop (React 19). Allows a component to expose a limited imperative API — e.g., `{ focus, scrollTo }` — without leaking its full DOM node.

**`useLayoutEffect`**
A hook with the same signature as `useEffect` but fires synchronously after DOM mutations are applied and before the browser paints. Use it when you need to read layout (e.g., element dimensions) and synchronously re-render before the user sees anything. On the server it degrades to `useEffect` semantics.

**`useMemo`**
A hook that memoizes the result of an expensive computation, recomputing it only when listed dependencies change. Returns the cached value on subsequent renders. Should be used for genuinely expensive calculations — not as a default optimisation. The React Compiler handles most memoization automatically.

**`useOptimistic`**
A hook that lets a component display an optimistic (immediately assumed-successful) version of state while an async operation is pending. Accepts the current state and an update function; returns `[optimisticState, addOptimistic]`. When the operation completes (or fails), the real state takes over. Example: showing a message as "Sent" immediately, then confirming or reverting.

**`useReducer`**
A hook that manages complex or multi-step state with a reducer function — `(state, action) => newState` — identical in spirit to Redux reducers. Returns `[state, dispatch]`. Preferred over `useState` when the next state depends on the previous state in non-trivial ways, or when multiple related state values must update together.

**`useRef`**
A hook that returns a mutable container `{ current: value }` whose mutations do not trigger re-renders. Two main uses: (1) holding a reference to a DOM node or child component instance; (2) storing a mutable value that should persist across renders without causing them — e.g., timers, previous prop values, or flags.

**`useTransition`**
A hook that returns `[isPending, startTransition]`. Wrapping a state update in `startTransition` marks it as a non-urgent transition; React can interrupt or defer it in favour of more urgent updates (e.g., user input). `isPending` is `true` while the transition is in progress, allowing a loading indicator without a full Suspense fallback. In React 19, `startTransition` can accept async functions (Actions), managing pending state automatically.

**`useState`**
The most common hook for adding local state to a function component. Returns `[currentValue, setter]`. Calling `setter` with a new value schedules a re-render. The setter can accept a value or an updater function `prev => next` (preferred when the new value depends on the old one). Initial state can be a value or a lazy initialiser function.

**Uncontrolled component**
A form element that maintains its own value in the DOM rather than in React state. Accessed via `ref` using `ref.current.value`. Simpler for one-off reads (e.g., a single submit handler) but harder to validate, synchronise, or pre-fill from state. Contrast with *Controlled component*.

---

## V

**Virtual DOM**
A colloquial term for the in-memory tree of React elements that React maintains and diffs before touching the real DOM. "Virtual DOM" is not an official React term, but the concept underlies reconciliation: React works against a lightweight JavaScript representation of the UI, computes the minimal diff, and applies it to the actual browser DOM in the commit phase. In React Native, the same model targets native host views instead of DOM nodes.

---

## W

**Work loop**
React's internal scheduler loop that processes Fiber work units. In concurrent mode the work loop is interruptible: React can yield to the browser between units of work, enabling smooth frames even during heavy tree updates.
