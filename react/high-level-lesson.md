# React — From Components to Architecture: A Ten-Level Mini-Course

React is a small idea with large consequences: describe what the UI should look like right now, and let the library figure out how to make the screen match. This course climbs from that first idea — a component is a function that returns a description — all the way to architecting production apps where some components never touch the browser at all. By Level 10 you will be able to: read and reason about compiled JSX, build stateful interactive UIs with the right hook for each job, know exactly when NOT to reach for an effect, diagnose reconciliation and re-render bugs with the mental model of a framework author, architect state across a real app, keep a heavy UI responsive with concurrent rendering, and design a full Server-Components-based app with mutations, streaming, and tests. Verified against React 19 / React 19.2 and React Compiler 1.0 (stable, October 2025) — this changes fast, so where the material hedges ("check current docs"), that hedge is preserved intentionally.

**How to use this lesson:** Read it top to bottom once, out loud if you like — each level builds on the last. Then use it as a spoken-Q&A companion: ask "why does X happen," "quiz me on level N," or "give me a harder example of Y" and reason from the concepts and mental models below, not from memorized syntax (verify exact API shapes at react.dev before shipping).

## The 10-Level Map

| Level | Tier | Capability |
|---|---|---|
| 1 | Beginner | JSX and the Component Model — read JSX as compiled function calls describing UI |
| 2 | Beginner | Props and Composition — pass data down, compose UI from children |
| 3 | Novice | State, Events, and useState — local memory that drives re-renders |
| 4 | Novice | Effects and the Outside World — synchronize with systems beyond React |
| 5 | Intermediate | The Hooks Toolkit and Rules of Hooks — the right hook for each job, and why call order matters |
| 6 | Intermediate | When NOT to Use an Effect — the most common React anti-pattern, eliminated |
| 7 | Advanced | Reconciliation, Keys, and the Compiler — how React actually renders |
| 8 | Advanced | State Architecture — Context, co-location, server vs. client state |
| 9 | Expert | Concurrency, Suspense, Performance at Scale — responsive UIs under load |
| 10 | Master | Server Components and Full-App Architecture — own the whole rendering pipeline |

---

## Level 1 — [Beginner] JSX and the Component Model

**Capability:** Explain that JSX is not HTML but compiles to `jsx()`/`jsxs()` factory calls producing plain-object React elements; know a component is a function from props to a UI description.

**Cluster:** what a component is; JSX as description, not HTML; elements vs. components; the single-root rule and Fragments; expressions in braces; conditional and list rendering; the mental model that a component is a function returning a UI description; why JSX compiles to `jsx()` factory calls.

**Teaching:**

Think of yourself as an architect handing blueprints to a construction crew, not swinging a hammer. Every time requirements change, you produce a fresh, complete blueprint; the crew (React) figures out the *minimum* real work needed to match it. That is the whole paradigm shift from imperative DOM manipulation (`document.createElement`, `.appendChild`) to declarative UI: you describe the desired output, not the steps to get there.

JSX *looks* like HTML but is syntactic sugar your build tool (Babel/SWC/TypeScript) transforms before the browser ever sees it. Since React 17's automatic JSX runtime, `<div className="card">{children}</div>` compiles to calls like `jsx("div", { className: "card", children })` — pulled automatically from `react/jsx-runtime`, which is why you no longer need `import React` in every file. `jsx()` is used for a single/dynamic child, `jsxs()` for multiple static children. The output of these calls is a **React element**: a plain JS object with a `type` (a string tag or a component function), a `props` object, and internal bookkeeping — *not* a live DOM node. Seeing this compiled form dissolves a class of "magic": JSX is a function call, and a component is just a function that receives one `props` object and returns an element (or `null`).

The capital-letter convention (`<ProfileCard />` vs `<div />`) is the *only* signal the compiler uses to decide whether `type` should be the literal string `"div"` or the function reference `ProfileCard`. Get it backwards and React either renders an unknown HTML tag or throws at runtime.

When React renders, it starts at a root, calls the function, gets an element, recurses into nested components, and builds an in-memory **element tree** (colloquially "virtual DOM," though the React team prefers "element tree"). It diffs this against what's on screen and applies the minimal real DOM changes — the mechanism you'll dissect in Level 7.

Because a JS function can only return one value, every component must return **exactly one root element** — the single-root rule. Wrapping siblings in a spurious `<div>` risks breaking CSS layout (flex/grid); the correct fix is a **Fragment** (`<Fragment>` or shorthand `<>...</>`), which groups children with zero DOM footprint. The long form is required only when you need a `key` on the fragment itself (relevant once you render lists of fragments).

Because JSX braces `{}` drop back into plain JavaScript *expression* mode (not statement mode — `if` doesn't work inside them), conditional rendering uses ternaries (`cond ? <A/> : <B/>`), logical AND (`cond && <A/>`), or early returns for complex branching. Watch the classic `&&` gotcha: if the left side is the number `0` (a falsy *value*, not `false`), React renders the literal `0` on screen — coerce to boolean (`count > 0 && ...`) to avoid it. List rendering uses `.map()` to transform an array of data into an array of elements; every mapped item needs a `key` prop — a stable, unique identifier (a database ID, never an array index for reorderable lists) that React's reconciler (not your component — `key` isn't accessible as `props.key`) uses to track identity across renders. You'll see exactly why index-as-key breaks in Level 7.

Two more idioms worth internalizing here because they trip up newcomers reflexively: `class` and `for` are reserved JS words, so JSX uses `className` and `htmlFor` instead, mapping back to the real HTML attributes at render time.

**Prove it:** Build a static profile-card page from three nested components you write yourself — header, body, footer — passing nothing but using conditional rendering and a mapped list. You should be able to explain, line by line, what each piece of JSX compiles to (paste it into the Babel REPL and read the output).

---

## Level 2 — [Beginner] Props and Composition

**Capability:** Pass data via props, never mutate them, use `children` to compose flexible components, and know why one-way data flow keeps apps traceable.

**Cluster:** passing data down via props; props as read-only; default and destructured props; `children` as a prop; composition over configuration; lifting shared UI into reusable components; one-way data flow. Why mutating props is forbidden, and what "data flows down" actually buys you.

**Teaching:**

Picture a rubber stamp: the stamp's shape is the component; the ink and paper are props — different every press, same structural template. Now imagine the stamp has a cut-out window where you can insert any extra design before pressing — that's `children`. The component owns its outer structure; the caller owns what fills the window. This is **composition**: build complex UIs by nesting well-shaped pieces, rather than by adding an ever-growing `variant`/`type` configuration string to one component. React's own guidance: prefer composition over configuration.

Mechanically, when React calls your component, it passes one argument — a plain object built from the JSX attributes at the call site (`<Card title="Hi" />` → `{ title: "Hi" }`). You can access it as `props.title` or, far more commonly, destructure immediately (`function Card({ title, badge = null, children })`), which doubles as visible documentation of the component's interface. Default values use ordinary ES6 default-parameter syntax; they apply whenever a prop is omitted *or* explicitly passed as `undefined` (not for `false`, `""`, or `null` — those are real values). Note: `Component.defaultProps` on function components is deprecated in React 19 — use the destructure defaults instead.

`children` is not special syntax — it's just the prop name React automatically populates with whatever JSX sits between a component's open and close tags. It can be a single element, a string, an array, or nothing; for the vast majority of components you just render `{children}` and trust React to handle any of those shapes (introspecting into it, e.g. via `React.Children`, is an advanced, rarely-needed pattern).

Props are **read-only by contract** — not enforced at the language level in every case, but violating it collapses React's core assumption that "same props in → same output out." If a component could freely mutate its props, memoization would be meaningless and bugs would be untraceable across the tree. If a component needs to talk back to its parent, it does so through a **callback prop** — a function the parent passes down that the child calls — which is the seed of state management in Level 3.

Sometimes one `children` slot isn't enough (you need a header slot *and* a footer slot) — pass JSX as a **named element prop** (a.k.a. slot prop): `<Card footer={<button>Join</button>}>...</Card>`. This is completely valid; you're passing JSX as data.

One-way data flow — data down through props, events up through callback props — is the feature, not a limitation. It means every bug can be traced *upward* to whoever owns the data; there's no ambient mutation to hunt for. The spread operator (`{...rest}`) forwards unclaimed props to a child element, handy for wrapper components but opaque if overused. When a prop is passed through several layers of components that don't themselves use it, that's **prop drilling** — not automatically wrong, but a signal that Context (Level 8) may eventually help.

**Prove it:** Refactor the Level-1 page into a generic, reusable `Card` component that accepts a `title`, body content via `children`, and an optional `badge` prop, then render three different cards from one component. Nothing hardcoded — everything configurable comes through props.

---

## Level 3 — [Novice] State, Events, and useState

**Capability:** Manage local state with `useState`, build controlled inputs, understand that setting state schedules a re-render rather than mutating synchronously, and write immutable updates.

**Cluster:** local component state with `useState`; event handlers; controlled inputs; state-driven re-rendering; immutable updates (replace, never mutate); updater functions for state derived from previous state; lifting state up; state vs. props. Why setting state schedules a render rather than changing the screen synchronously.

**Teaching:**

A plain function has no memory between calls. `useState` punches a hole in that: it gives a component a persistent memory slot that survives across re-renders. `const [value, setValue] = useState(initial)` — `initial` is used only on the very first render; `value` is a frozen **snapshot** for *this* render; `setValue` schedules an update. React stores these slots in call order, indexed to the component instance — which is why hooks must be called unconditionally, in the same order, every render (the full mechanism is in Level 5).

The single most common beginner confusion: `setValue(42); console.log(value)` still logs the *old* value. `value` is a regular variable captured by this render's function invocation; calling the setter doesn't retroactively change it — it tells React "next render, hand this component a new snapshot." The re-render happens after the current handler finishes. Multiple `setState` calls inside one event handler (or, since React 18, inside `setTimeout`/promise callbacks too) are **batched** into a single re-render — automatic, and generally what you want.

When new state derives from old state, use the **functional updater form**: `setCount(prev => prev + 1)`. Calling `setCount(count + 1)` three times in a row all reads the *same* stale snapshot and nets +1, not +3; the functional form enqueues transformations that React applies in sequence against the latest queued value, correctly netting +3. Rule of thumb: functional form when the new value derives from the old; plain form when you're replacing wholesale (e.g. text typed into an input).

React decides whether to re-render by comparing new state to old via `Object.is` — reference comparison for objects/arrays, not deep equality. Mutating an array or object in place and calling the setter with the *same reference* means React sees no change and skips the re-render (or renders and shows the same value) — the single most common source of React bugs. Always replace: `setItems([...items, newItem])`, `{ ...todo, completed: true }`, never `items.push(...)` or `todo.completed = true`.

A **controlled input** binds `value` to state and `onChange` to a setter, making React's state the single source of truth that the DOM element merely reflects (`<input value={text} onChange={e => setText(e.target.value)} />`). Contrast with **uncontrolled inputs**, which keep their own value in the DOM (read via a ref).

Where should state live? At the **lowest common ancestor** of every component that needs to read or change it. If only one component needs it, keep it local. If a parent and child both need it, **lift it up** to the parent and pass it down via props plus callback props — this preserves one-way data flow (data down, events up).

Event handlers are camelCase props (`onClick`, `onChange`, `onSubmit`) receiving a **synthetic event** — React's cross-browser wrapper with the familiar `.target`, `.preventDefault()` interface. Watch the classic mistake: `onClick={handleDelete(id)}` calls the function immediately during render (wrong); `onClick={() => handleDelete(id)}` defers it to the click (right).

**Prove it:** Build a working to-do list — add, toggle-complete, delete items — with a controlled text input. State lives in the right place (lifted to the list parent), updates are immutable, and you use the functional updater form (`setItems(prev => ...)`) wherever new state depends on old.

---

## Level 4 — [Novice] Effects and Synchronizing with the Outside World

**Capability:** Reach for `useEffect` specifically to synchronize with external systems, always with a correct dependency array and cleanup, and handle async race conditions.

**Cluster:** `useEffect` for synchronizing with external systems (network, subscriptions, timers, non-React widgets); the dependency array; cleanup functions; why effects run after render; empty vs. populated vs. omitted dependency array; Strict Mode's deliberate double-invocation in development; fetching data in an effect and handling race conditions with cleanup.

**Teaching:**

Picture managing a stadium's digital scoreboard: your job is to match whatever the *official* source says — you don't invent scores, you synchronize with an external source. That's `useEffect`'s entire purpose. React's render is a pure description phase; effects are the designated door out to the messy real world — network calls, subscriptions, timers, third-party widgets, direct DOM manipulation. If an effect touches nothing outside React, it's almost always misplaced (the full catalogue of that is Level 6).

The render-then-effect cycle matters: React (1) calls your component to get JSX, (2) diffs/reconciles, (3) commits DOM changes, and *only then* fires effects — after paint, not during render. `useEffect(setup, dependencies)`: an **omitted** array runs after every render (almost always wrong — risks infinite loops if the effect sets state); an **empty array `[]`** runs once, on mount; a **populated array** re-runs whenever any listed value changed (compared via `Object.is`). This is not a "lifecycle" — it's a reactive subscription to a declared set of values, which is why lying to the array (omitting a value the effect actually reads) produces stale-data bugs the `react-hooks/exhaustive-deps` ESLint rule exists to catch.

The setup function can return a **cleanup function**, which React calls before re-running the effect (dependency changed) and on unmount — its job is to undo whatever setup did (unsubscribe, clear a timer, abort a fetch).

In development, `<React.StrictMode>` deliberately double-invokes every component: mount → cleanup → mount again. This is a stress test preparing for future features that legitimately mount/unmount without a visible flash; the rule of thumb is the user should be unable to tell whether setup ran once or ran through the full cycle. If double-invoke breaks your app, your cleanup is missing or wrong — it never runs in production.

The canonical race-condition fix for fetching in an effect is `AbortController`: create a controller, pass `controller.signal` to `fetch`, and return `() => controller.abort()` as cleanup. When a dependency changes mid-flight, the stale request is cancelled before its response can overwrite fresher data; the `AbortError` name must be explicitly ignored in your `.catch`, or you'll show spurious errors on every legitimate cancellation. Effects must be **synchronous** — an `async` function passed directly to `useEffect` returns a Promise, not a valid cleanup, and React warns; define an inner `async function` and call it immediately instead.

**Prove it:** Wire the to-do app to a fake API: load items on mount, show a loading state, and cancel or ignore a stale request when dependencies (a filter selector) change — demonstrate the race condition and prove your cleanup prevents it (e.g., by making one filter deliberately slower and switching filters mid-flight).

---

## Level 5 — [Intermediate] The Hooks Toolkit and the Rules of Hooks

**Capability:** Pick the right hook for each class of problem, and explain precisely why hooks must be called unconditionally in the same order every render.

**Cluster:** `useRef` (mutable boxes and DOM access); `useReducer` (state machines and complex transitions); `useContext` (reading shared values); `useMemo`/`useCallback` (referential stability); the Rules of Hooks and why they exist (hooks are positional). How `useState` is really `useReducer` underneath.

**Teaching:**

Picture a theatre cloakroom attendant with no name tags — just numbered tickets issued in arrival order. React tracks hooks the same way: an internal linked list of "hook cells," walked from the top on every render, matching each hook *call* to the *next cell in sequence* — by position, never by name. If a guest skips the cloakroom on some nights (a hook wrapped in `if`), every subsequent ticket shifts to the wrong coat — every hook *after* a conditional one gets misaligned, silently corrupting unrelated state. This is not a style preference; it is the mechanical consequence of a positional data structure. Hence the **two Rules of Hooks**: (1) call hooks only at the top level — never inside `if`/`for`/nested functions/after an early `return`; (2) call hooks only from function components or custom hooks. `eslint-plugin-react-hooks` enforces both statically.

`useState(initial)` is, in the actual React source, `useReducer(basicStateReducer, initial)` where the built-in reducer is `(state, action) => typeof action === 'function' ? action(state) : action` — which is exactly why `setState(prev => prev + 1)` works: you're dispatching a function as the action into a reducer you didn't have to write. Once internalized, `useReducer` stops feeling like a different tool — it's `useState` with a reducer you author instead of the default one. Reach for `useReducer` when state has several sub-values that change together, when the next state depends non-trivially on the previous, or when you want update logic extracted into a pure, testable function outside the component.

`useRef(initial)` creates `{ current: initial }` once and returns the *same object* every render — React is entirely unaware of mutations to `.current`; writing to it never triggers a re-render. Two legitimate uses: holding a DOM node (via the `ref` prop) and holding any mutable value that must survive re-renders without causing them (interval IDs, previous values). Reading `ref.current` *during render* is undefined-ish behavior (`null` on first render, stale afterward) — only read refs in effects, handlers, or other post-render callbacks.

`useContext(MyContext)` subscribes to the nearest `<MyContext.Provider>` above it; when the provider's `value` *reference* changes, every subscriber re-renders — it's a pure distribution mechanism, not a replacement for `useState`/`useReducer`, which still must own and update the value somewhere.

`useMemo(fn, deps)` caches the *return value* of `fn`, recomputing only when `deps` change; `useCallback(fn, deps)` is literally `useMemo(() => fn, deps)` — it caches the function reference itself. Both exist because JavaScript's `===` compares objects/functions by reference, not value, and React leans on `===` everywhere (effect deps, `React.memo` prop checks, other hooks' deps). Their two real jobs: give `React.memo`-wrapped children a stable prop so they can bail out of re-rendering, and stabilize a value used as a dependency elsewhere. **Critical 2025 caveat:** the React Compiler (stable v1.0, October 2025) statically proves which values change between renders and inserts the equivalent memoization automatically — on a Compiler-enabled project you should generally stop hand-writing `useMemo`/`useCallback` for performance and reserve them for genuine semantic needs (a stable ref an external API requires). Also remember: `dispatch` from `useReducer` and the setter from `useState` are *guaranteed stable* across renders — you never need to list them in a dependency array.

**Prove it:** Rewrite the to-do app's state with `useReducer` (actions: `add`/`toggle`/`delete`/`clear`), add a `useRef` to auto-focus the input on mount, and articulate exactly why a hook inside an `if`-statement breaks React.

---

## Level 6 — [Intermediate] When NOT to Use an Effect

**Capability:** Recognize React's most common anti-pattern — reaching for `useEffect` where render-time computation or an event handler would do — and eliminate it.

**Cluster:** deriving values during render instead of syncing to state; transforming data without an effect; handling user events in event handlers (not effects); resetting state with a `key`; the effect-chain trap; distinguishing "reacting to a render" vs. "reacting to an event"; recognizing effects that exist only to copy props/state into other state.

**Teaching:**

Imagine hiring a plumber to fix one leak, and because they have spare time, they also rewire your doorbell and repaint the hallway — the job's "done," but you've introduced three new things that can break, unasked. `useEffect` is that plumber: it will do whatever you tell it, and beginners chronically over-hire it for anything that should "run after something changes," rather than reserving it for genuine external synchronization. The real rule, straight from the React team: **effects are for synchronizing with things outside React** (browser APIs, WebSockets, timers, third-party widgets, network). If there's no external system, you probably don't need an effect.

The cost of an unnecessary effect is concrete: an extra render (effects fire after paint, so setting state inside one causes a visible flicker or stale-then-corrected flash), stale-closure risk via the dependency-array contract, and logic three steps removed from the click that actually triggered it. Apply the **external-system test** before writing any effect: "if I removed this, would my component lose sync with something outside React's tree?" If no, you don't need it.

Six concrete failure patterns, each with the derived fix:

1. **Derived state** — an effect that copies `firstName + lastName` into a `fullName` state variable is redundant; compute `const fullName = firstName + ' ' + lastName` inline during render. If genuinely expensive, wrap in `useMemo` — still render-time, not an effect.
2. **Copying props into state** — `useEffect(() => setName(user.name), [user])` produces a visible flash of the wrong value before the effect corrects it. If you never need to edit it locally, just render `user.name` directly. If you need an editable local copy, initialize `useState(user.name)` once (it reads the prop only at mount) — and if it must reset when the identity changes, use the key-reset pattern (see #4).
3. **Event-only logic disguised as an effect** — code that watches a `submitted` flag to fire an analytics call "works," but only because that flag is only ever set by one event; if it were set for any other reason, the analytics call would fire spuriously. Move the logic directly into the event handler that caused it.
4. **Resetting state on prop change (the key pattern)** — instead of `useEffect(() => setBio(''), [profileId])` (which flashes stale data before wiping it), put `key={profileId}` on the child component. Changing `key` makes React unmount the old instance and mount a fresh one — `useState('')` runs again from scratch, no effect, no stale flash. This is the canonical solution for "reset everything when a controlling identity changes."
5. **The effect chain trap** — Effect A sets state S1, which triggers Effect B, which sets S2, which triggers Effect C. Each hop is an extra render, and the whole chain is fragile and hard to trace. Ask what event started the chain and move all the logic into that one handler. (Exception: chains are legitimate when each step is an independent synchronization with an external system, e.g., fetch A then fetch B using A's result.)
6. **Transforming data before render** — filtering/mapping an array into a second state variable via an effect is unnecessary; compute the transformed array inline (memoize with `useMemo` only if profiling shows it's expensive).

After a thorough audit, exactly **two categories of effect legitimately survive**: synchronizing with an external system (WebSocket connect/disconnect, `document.title`, a media player's `.play()`) and fetching data (though in production, a library like TanStack Query is preferred over a raw effect+fetch, because it also handles caching, deduplication, and race conditions a hand-rolled effect does not).

**Prove it:** Audit the to-do app (plus a deliberately over-effected example) and delete every unnecessary effect — converting derived state to render-time computation, moving event logic into handlers — until only true external-synchronization effects remain, and you can justify each survivor.

---

## Level 7 — [Advanced] The Rendering Model: Reconciliation, Keys, and the Compiler

**Capability:** Explain render vs. commit phases, diagnose re-render and key bugs, and know what the React Compiler automates.

**Cluster:** render phase vs. commit phase; diffing/reconciliation; why React re-renders children when a parent renders; the role and rules of keys; batching; bailout conditions; `React.memo` and referential equality; what React Compiler v1.0 changes about manual `useMemo`/`useCallback`.

**Teaching:**

React's work splits into two phases whose conflation causes most confusion. The **render phase** is pure computation: React calls your component functions, builds the new element tree, and diffs it against the previous one — no DOM is touched, and because it's pure, React can pause, restart, or discard this work (the foundation of concurrency in Level 9; Strict Mode deliberately double-invokes render functions in dev to catch violations of this purity). The **commit phase** applies the computed diff to the real DOM, runs `useLayoutEffect` synchronously, then schedules `useEffect` asynchronously after paint — and it cannot be interrupted.

**Reconciliation** is the diffing itself, and it trades theoretical completeness for speed via four heuristics: (1) same element type at the same tree position → update in place, DOM node and state survive; (2) different type at the same position → destroy and recreate, all state lost (swapping `<input>` for `<textarea>` always resets, even mid-tree); (3) a list of children *without* keys is identified by array position — prepend one item and React thinks every subsequent item's props changed, reassigning uncontrolled state (typed text, scroll position) to the wrong DOM node; (4) a supplied `key` gives React stable identity independent of position, so a reordered `<li key="alice">` is still recognized as Alice's row, and any local state travels with it correctly. This is the mechanism behind the classic **index-key bug**: type into a row's input, reorder the list, and (with `key={index}`) the text stays glued to the position, not the item.

**Why children re-render when parents do:** by default, a re-rendering component calls every child function again — this is the *definition* of re-render, not a bug, and it's cheap because it's just JavaScript function calls (the expensive part, DOM mutation, is filtered out by reconciliation). For genuinely expensive subtrees, React offers **bailout** mechanisms: `React.memo` skips re-rendering a wrapped component when its props pass a shallow `===` check; `useMemo`/`useCallback` stabilize object/function references so `memo` checks can actually pass (an inline `{}` or `() => {}` literal is a *new* reference every render, silently defeating `memo`); and `useState`/`useReducer` bail out automatically if you set a value `Object.is`-equal to the current one. Since React 18, **all** state updates are automatically batched (event handlers, `setTimeout`, promises alike) into one re-render — `flushSync` is the rare escape hatch to force a synchronous commit.

Keys, precisely: must be **stable** (derived from data, not `Math.random()`/`Date.now()` generated at render time — a fresh random key every render causes full unmount/remount, discarding all state, which is worse than no key), **unique among siblings** (not globally), **not accessible as `props.key`** (pass the ID again as a separate named prop if the component needs it), and usable **outside lists** as a deliberate "reset trick" — `<Profile key={userId} />` forces a full remount whenever `userId` changes, a cleaner alternative to a state-resetting effect (Level 6's pattern 4).

The **React Compiler** (v1.0, stable October 2025) is a build-time Babel/SWC plugin that statically proves which values change between renders and inserts the equivalent of `React.memo`/`useMemo`/`useCallback` automatically — battle-tested at Meta before public release, compatible with React 17+. It doesn't fix genuinely broken code: components that violate the Rules of Hooks, mutate state directly, or read mutable refs during render get opted out of optimization (visible in DevTools) rather than silently mis-optimized. On a Compiler-enabled codebase, stop hand-writing memoization for performance; reserve `useMemo`/`useCallback` for cases where you need a stable reference for reasons the Compiler can't infer (an external API contract). On non-Compiler projects, the discipline remains **measure first, then memoize** — the React DevTools Profiler's flamegraph (bar width = render time, gray = bailout, color intensity = cost) and its "why did this render?" panel are the tools for finding real targets, not blind `useMemo` everywhere (which itself has comparison overhead).

**Prove it:** Diagnose and fix a list that loses input focus and corrupts state on reorder (classic index-key bug), then use the DevTools Profiler to identify and eliminate one wasteful re-render — and explain whether the Compiler would have handled it automatically.

---

## Level 8 — [Advanced] State Architecture: Context, Co-location, and Tradeoffs

**Capability:** Make principled decisions about where each piece of state lives across a real, multi-screen app, and manage Context's re-render cost.

**Cluster:** local vs. lifted vs. global state; co-location; the cost of Context (every consumer re-renders on value change) and mitigations (splitting contexts, memoizing values, stable references); server-state vs. client-state as distinct categories; Context vs. reducer-store vs. external libraries (Zustand/Jotai/Redux-Toolkit for client state, TanStack Query for server state) without dogma; `forwardRef`/`useImperativeHandle` for DOM access as a last resort.

**Teaching:**

Picture an open-plan office: at three people, shouting across the room works fine. At fifty, every announcement — donuts or fire drill — reaches every desk whether they care or not, and productivity collapses. State has the same pathology as an app grows, so every piece needs an "address" matching how widely it truly needs to be heard: a **whisper** (local `useState` in one component), a **team channel** (lifted to the nearest common ancestor), a **company broadcast** (Context — cost scales with subscriber count), or an **external service** (server state, managed outside the React tree entirely).

**Context's re-render contract is intentional, not a bug:** `React.createContext` + `Provider` means every time the `value` prop changes *by reference*, React re-renders **every** component that calls `useContext`/`use()` on that context — regardless of which slice of the value they actually read. A composite object literal (`{ count, setCount, theme, setTheme }`) is a *new reference every render of the Provider*, so every consumer re-renders on every Provider render — the classic **re-render storm**. React 19's `use()` hook is a more flexible read API than `useContext` (callable conditionally, after early returns) but shares identical re-render semantics — it's a DX improvement, not a performance fix.

**Co-location is the first line of defense**, before reaching for Context at all: if only one component reads/writes a value, keep it local; if two siblings need it, lift only to their nearest common ancestor; only go to Context when that ancestor is far away or the consumer lives in a library/slot you don't control. Draw the tree, find the nearest common ancestor, and treat anything above it as over-lifting.

A mature app has **four state categories**, each with a natural home: **local UI state** (one component cares → `useState` there), **shared UI state** (a few components → lifted state, or Context only if the ancestor is genuinely distant), **global environment state** (theme, locale, auth — rarely changes → Context, split by update frequency), and **server state** (remote, fetched, cache-and-staleness-bearing data → a dedicated library, never plain `useState`). Moving server state out of a client store is usually the single biggest win in a real refactor — most "global state" in a Redux store turns out to be cached API responses that belong in **TanStack Query**, which handles deduplication, background revalidation (stale-while-revalidate), cache invalidation, optimistic updates, and retry — none of which a hand-rolled `useState`+`useEffect` fetch does correctly.

**Mitigating Context's cost:** split one large context into several by update frequency (a rarely-changing `ThemeContext` separate from a frequently-changing `NotificationsContext`) so consumers subscribe only to what they need; wrap Provider values in `useMemo` so the reference stays stable until its actual inputs change (forgetting this `useMemo` is the most common reason a "split context" refactor shows no measurable improvement); and pair `useReducer` with **separate State and Dispatch contexts** — since `dispatch` is guaranteed stable, components that only dispatch (never read state) can subscribe to `DispatchContext` alone and never re-render on state changes.

When splitting-and-memoizing still isn't enough (verified by the Profiler, not by "Context is slow" folklore), **external stores** let consumers *select* a slice and re-render only when that slice changes — the key architectural difference from Context's all-or-nothing broadcast. **Zustand** is the lightest option (`useStore(selector)` outside the React tree); **Jotai** takes an atomic approach good for many independently-moving parts (spreadsheets, editors); **Redux Toolkit** remains justified for large multi-team apps needing strict action-logging, time-travel debugging, and formal async middleware. Choose based on access pattern, not habit.

`useRef` remains the imperative escape hatch — mutations to `.current` never trigger renders, used for DOM node access and for values that must survive renders without causing them. In React 19, `ref` can be passed as a plain prop, making `forwardRef` largely unnecessary for simple forwarding; `forwardRef` still matters when paired with `useImperativeHandle`, which lets a child expose a **minimal custom API** (`{ play, pause }`) instead of leaking the full DOM node — reaching for refs where state and events would do is almost always the wrong call.

**Prove it:** Take a multi-screen app with prop-drilling and state sprawl, produce a written state map (what's local, lifted, contextual, server-state), and refactor accordingly — splitting one bloated context to kill a re-render storm, justifying every placement decision.

---

## Level 9 — [Expert] Concurrency, Suspense, and Performance at Scale

**Capability:** Use React's concurrent toolkit to keep a heavy UI responsive: mark non-urgent updates, defer expensive derived values, and declare loading/error states with Suspense and error boundaries.

**Cluster:** `useTransition`; `useDeferredValue`; Suspense for declarative loading boundaries; error boundaries paired with Suspense; the `use()` API for reading promises and context (including conditional/loop calls, unique among hooks); code-splitting with `lazy`/Suspense; large-list virtualization.

**Teaching:**

Picture a restaurant kitchen mid-rush with two queues, orders and prep: the chef doesn't finish a vegetable slice mid-stroke when a ticket arrives — prep is set aside, the order handled, prep resumes. Before React 18, the renderer was a single-threaded cook who wouldn't look up: a slow render blocked everything, keystrokes queued, the UI froze. **Concurrent rendering** (default since React 18) introduces an internal **lane** priority system: some updates are urgent (typing, clicks), some non-urgent (re-filtering 50,000 rows), and React can interrupt, abandon, and restart low-priority render work in favor of high-priority work arriving mid-flight. Crucially, this priority is **opt-in and explicit** — you declare it, React never guesses.

`useTransition()` returns `[isPending, startTransition]`. Wrapping a `setState` call in `startTransition` marks it non-urgent: React begins the render but will abandon and restart it if a higher-priority update (another keystroke) arrives before it finishes — the user's own input is never delayed by the expensive work it triggered. `isPending` lets you show a subtle "updating…" indicator on the *old*, still-visible UI rather than a full spinner. React 19 lets `startTransition` accept an **async** callback, keeping `isPending` true across the whole fetch-then-setState sequence without a manually managed loading flag.

`useDeferredValue(value)` is the value-level complement: hand it a rapidly-changing value, get back a version that lags slightly behind, letting a downstream expensive consumer render off the critical path. Use it when you *don't* control the setter (the expensive consumer is deep in the tree, `startTransition` can't be threaded to the source); when you do control the setter, `useTransition` there is cleaner. Compare `deferredValue !== liveValue` to dim stale results visually while the fresh render prepares.

`<Suspense fallback={<Spinner/>}>` catches children that "suspend" — signal they're not ready by throwing a Promise (the mechanism underlying `React.lazy` and `use()`) — and shows the fallback until the promise resolves, then swaps in real content. A boundary waits for **all** its suspending children before clearing the fallback; nest boundaries for finer-grained loading granularity (an outer coarse fallback, inner precise spinners), because a single app-wide Suspense means every fast section waits on the slowest one. Transitions interact with Suspense to avoid a jarring fallback flash: a transition that *would* trigger a fallback instead holds the old UI a moment longer while the new one finishes. Suspense only handles the pending state — **error boundaries** (a class component with `getDerivedStateFromError`/`componentDidCatch`, or the `react-error-boundary` library — React ships no built-in) catch rejections and render failures propagating past a boundary, and the two should always be paired: `<ErrorBoundary><Suspense>...</Suspense></ErrorBoundary>`.

`use()` (React 19) reads a Promise or Context value *during render* — `use(promise)` suspends the component while pending, resumes with the resolved value, and routes a rejection to the nearest error boundary; `use(SomeContext)` behaves like `useContext`. Its defining, unique trait: **it can be called conditionally** — after an early return, inside a loop — because it's a render-time API, not a positional hook, so the Rules of Hooks don't apply to it. One sharp caveat: the Promise passed to `use()` must be **stable across renders** — constructing `new Promise(...)` inline during render creates a fresh promise every attempt, causing an infinite suspend loop; cache promises by key (in a `Map`, a data library, or `useMemo`) outside the render body.

`React.lazy(() => import('./Panel'))` produces a component that suspends while its chunk loads — the standard way to code-split rarely-needed UI (route-level splitting is the lowest-effort win) so the initial bundle stays small.

No amount of concurrency fixes a DOM with 50,000 real nodes — that's **virtualization/windowing** (`react-window`, TanStack Virtual): render only the currently-visible rows, keeping the DOM small regardless of dataset size; it pairs naturally with transitions (transitions debounce the filtering, virtualization bounds the render cost of what's visible). Keys remain load-bearing even in virtualized lists — wrong keys still cause unnecessary unmount/remount.

The **React Profiler** (DevTools tab, or the programmatic `<Profiler id onRender>` component) is ground truth for whether any of this is actually helping: it shows render duration per commit and lets you confirm keystroke commits stay short while the deferred/transitioned work appears as a separate, later commit bar rather than blocking the input.

**Prove it:** Build a search-over-large-dataset screen that stays responsive: wrap the filtering update in a transition, use `useDeferredValue` for the expensive results list, add a Suspense boundary with an error-boundary fallback for a lazily-loaded detail panel, and demonstrate via the Profiler that typing never blocks.

---

## Level 10 — [Master] Server Components and Full-App Architecture

**Capability:** Architect a production app end to end — deciding server vs. client for every component, wiring mutations through Server Functions with optimistic UI, streaming with Suspense, and testing behaviorally.

**Cluster:** React Server Components (server-only, zero client bundle, direct data/secret access) vs. Client Components (`'use client'` boundary); how the two compose; Server Functions (`'use server'`, formerly "Server Actions"); the form/action hooks (`useActionState`, `useFormStatus`, `useOptimistic`); streaming and Suspense on the server; the rendering spectrum (static/server/streaming/client); framework integration (Next.js App Router); testing philosophy (behavior over implementation, async/Suspense utilities).

**Teaching:**

Picture a newspaper's composing room: it does the heavy labor — pulling archives, typesetting — before the finished page ever reaches your doorstep; you receive the artifact, not the machinery. **React Server Components (RSC)** work identically: they run only on the server, can `await` a database or read secrets directly, and their code is *erased entirely* from the client bundle — zero JS shipped for that component. **Client Components** (marked `'use client'`) are the interactive inserts — anything needing state, effects, event handlers, or browser APIs. The unlocking insight: **Server and Client Components are not competing, they compose** — a Server Component is typically the outer shell that fetches and structures data, a Client Component the inner interactive leaf. The second insight: **`'use client'` marks a module-system boundary, not a per-component flag** — every file that imports a `'use client'` file, and every file *those* files import, becomes client territory.

The **composition rule** has a hard direction: a Server Component *can* render a Client Component as a child (the framework handles the seam); a Client Component *cannot import* a Server Component directly — but it *can* receive one as a `children` or named prop, since that's just an already-rendered React element being passed as data (the "slot" pattern), letting a large server-rendered subtree live inside an interactive client shell without the client file ever importing server code.

**Server Functions** (`'use server'`, the current canonical term for what's still often called "Server Actions" in the wild) are async functions the framework wires as an RPC channel: call them from a Client Component like a normal function; the framework serializes arguments, runs the function server-side, returns the result. Convention: signature `(prevState, formData) => newState` when paired with `useActionState`, and finish a mutation by calling something like `revalidatePath`/`revalidateTag` so the framework's cache serves fresh data on the next render — forgetting this is a classic "mutation succeeded but UI shows stale data" bug. Put Server Functions in their own `'use server'` file so the implementation (and any DB client or secret it touches) is structurally impossible to bundle into client code, even by accident.

Three **action hooks** (React 19, stable) replace the old manual `useState`+loading-boolean+`onSubmit` ceremony: **`useActionState(action, initialState)`** returns `[state, formAction, isPending]` — `state` is the action's last return value, `formAction` wires directly to `<form action={formAction}>`. **`useFormStatus()`** (imported from `react-dom`, not `react`) — callable from any descendant *inside* the form — exposes `{ pending }` without prop drilling, but only works when that form's action really is a Server Function; a plain JS `onSubmit` handler leaves `pending` permanently false. **`useOptimistic(realState, updateFn)`** returns `[optimisticState, addOptimistic]`: call `addOptimistic(draft)` immediately on submission to show a speculative result before the round-trip confirms; when the real state arrives (or the action throws), the optimistic overlay is discarded automatically. Always wrap the optimistic-update-plus-action-call pair inside `startTransition` — `useOptimistic` is a concurrent feature and needs that scheduling context to behave correctly.

**Streaming**: on the server, a `<Suspense>` boundary wrapping an `async` Server Component triggers chunked HTML delivery — the shell (everything outside the boundary) flushes immediately for a fast time-to-first-byte, and the resolved content streams in as a subsequent chunk once the awaited data arrives, with no client-side loading flag or `useEffect` fetch required. This is the server-side analog of client Suspense from Level 9, and the same "granularity" tradeoff applies: one boundary per page ships fast but blocks all content on the slowest piece; one boundary per widget lets fast sections appear immediately.

The **rendering spectrum** a real app composes across: **static** (build-time, for content that never varies per request — marketing pages), **server-rendered/dynamic** (personalized, auth-gated, per-request data), **streaming** (slow data dependencies — shell now, fill in later), and **client** (genuinely interactive widgets that can't be described statically). Next.js routes default to dynamic when they touch dynamic APIs (cookies, headers, searchParams) and static otherwise; Partial Prerendering is an evolving feature letting one route mix a static shell with dynamic streaming holes — check current docs for its stability.

**Testing** follows React Testing Library's philosophy — assert on what a user would observe (queries by role, label text) over implementation details, which makes tests resilient to refactors. Server Components (`async` functions returning JSX) cannot be rendered in RTL's jsdom environment; instead, test their data-fetching logic as plain async unit tests, test Client Components with RTL while mocking the Server Function they call, and reserve full round-trip verification (streaming, optimistic UI, the server/client seam together) for an end-to-end tool like Playwright.

The architectural discipline that ties the level together is the **Architecture Decision Record**: for every `'use client'` boundary and every Server Function, write down *why it's there* and *what would break if it moved* — placing the boundary as low in the tree as possible (keeping the maximum surface server-rendered) and justifying each choice against the alternatives you rejected.

**Prove it:** Design and document the architecture for a real feature in an RSC-capable framework: decide server vs. client for each component, implement one mutation as a Server Function with optimistic UI via `useOptimistic`, stream the page with Suspense, write behavior-focused tests for both a Client Component and the Server Function, and produce an ADR explaining every boundary.

---

## Glossary

**Action** — A function passed to forms/transitions performing async work; React 19 integrates Actions with `<form>`, `useActionState`, `useOptimistic`, `useTransition`.

**Architecture Decision Record (ADR)** — A short doc capturing an architectural choice: context, options considered, rationale.

**Automatic batching** — See Batching.

**Bailout** — React skipping a re-render because it can prove the output is unchanged (`React.memo` with identical props, same-value `setState`).

**Batching** — Grouping multiple `setState` calls in one event/async context into a single re-render. Automatic and universal since React 18.

**Children** — The special `props.children` value holding whatever JSX was nested inside a component's tags.

**Cleanup function** — Optional function returned from a `useEffect` callback; runs before re-running the effect or on unmount.

**Client Component** — A component opting into client interactivity via `'use client'`; bundled and shipped to the browser; can use state, effects, browser APIs.

**Code splitting (lazy)** — Splitting a bundle into on-demand chunks; `React.lazy(() => import(...))` + `<Suspense>`.

**Commit phase** — The synchronous phase applying the diff to the real DOM, running `useLayoutEffect` then scheduling `useEffect`.

**Component** — A function accepting props and returning React elements.

**Composition** — Building UIs by nesting simple components rather than configuring one component via flags.

**Concurrent rendering** — React 18+'s ability to prepare, interrupt, and abandon in-progress renders by priority.

**Context Provider** — Produced by `createContext()`; makes a value available to descendants via `useContext`/`use()`; changing `value` re-renders all consumers.

**Controlled component** — A form element whose value is driven by React state (`value` + `onChange`).

**Custom hook** — A function starting with `use` that calls other hooks, sharing stateful logic across components.

**Dependency array** — The array telling `useEffect`/`useMemo`/`useCallback` when to re-run; compared via `Object.is`.

**Derived state** — A value computable from other state/props; should be computed during render, not stored and effect-synced.

**Diffing** — The algorithm comparing previous/current element trees to find minimal DOM changes.

**Element** — A plain object describing a UI node (`type`, `props`); what JSX compiles to; not a live DOM node.

**Error boundary** — A class component (`getDerivedStateFromError`/`componentDidCatch`) catching render-time errors in its subtree.

**Fiber** — React's internal reconciliation unit enabling incremental, interruptible rendering.

**forwardRef** — Wraps a function component so it can receive a `ref`; largely unnecessary in React 19 (ref is a plain prop) except alongside `useImperativeHandle`.

**Fragment** — `<>...</>` groups children with zero DOM footprint.

**Hooks** — Functions starting with `use` letting function components access React features; callable only at top level, unconditionally.

**Hydration** — Attaching event listeners/state to already-present server-rendered HTML.

**Immutable update** — Creating new object/array references instead of mutating; required because React compares state by reference.

**JSX** — Syntax extension compiling to `jsx()`/`jsxs()` calls; not HTML.

**Key** — A stable, unique-among-siblings prop giving React identity for list items across renders; not accessible as `props.key`.

**Lifting state up** — Moving state to the closest common ancestor of components that need to share it.

**List virtualization** — Rendering only visible list items (`react-window`, TanStack Virtual) to keep the DOM small.

**Memoization** — Caching a computation/reference/output; `useMemo`, `useCallback`, `React.memo`; largely automated by React Compiler.

**One-way data flow** — Data down via props, events up via callbacks; no child mutates a parent's state.

**Portal** — `ReactDOM.createPortal` renders children into a different DOM node while keeping them in the React tree.

**Prop drilling** — Passing a prop through layers that don't use it, just to reach a deep consumer.

**Props** — Read-only inputs to a component.

**React Compiler** — Build-time plugin (v1.0, stable Oct 2025) auto-inserting memoization; requires Rules of React compliance.

**React Testing Library (RTL)** — Renders into jsdom, queries by role/label/text; tests behavior over implementation.

**React.memo** — HOC skipping re-render when props pass shallow equality.

**Reconciliation** — Comparing previous/new element trees to compute minimal host mutations; uses `key` for list identity.

**Re-render** — A fresh invocation of a component function triggered by state/prop/context change.

**Re-render storm** — Excessive cascading re-renders, often from new object/array references created every render.

**Referential equality** — `===` comparison by memory reference; new literals are never equal even with identical contents.

**Render phase** — The pure phase calling component functions and diffing; interruptible, no side effects.

**Render prop** — A component accepting a function prop it calls to produce output; largely superseded by hooks.

**Rules of Hooks** — (1) top-level calls only; (2) only from function components/custom hooks. Enforced by `eslint-plugin-react-hooks`.

**Server Action / Server Function** — An async function marked `'use server'`, callable from client code via RPC; "Server Function" is the current canonical term.

**Server Component (RSC)** — Runs only on the server; zero client bundle cost; can `await` data and access secrets directly; no hooks/browser APIs.

**Server state vs. client state** — Remote, cache-and-staleness-bearing data (TanStack Query et al.) vs. purely local UI state.

**State** — A component's private, render-persisting memory; declared with `useState`/`useReducer`.

**Strict Mode** — Dev-only wrapper double-invoking renders/effects to surface missing cleanup; no production effect.

**Streaming SSR** — Sending HTML incrementally as it's produced; `<Suspense>` boundaries are streaming checkpoints.

**Suspense** — Catches children that throw a Promise; shows `fallback` until resolved.

**Tree** — The hierarchical element/component structure; React maintains "current" and "work-in-progress" trees during reconciliation.

**Uncontrolled component** — A form element managing its own DOM-resident value, read via ref.

**`use()` API** — Reads a Promise or Context during render; uniquely callable conditionally/in loops, unlike hooks.

**`use client` / `use server` directives** — Module-boundary markers for client bundling and server-only functions respectively.

**`useActionState`** — Manages `[state, dispatch, isPending]` for an async Action.

**`useCallback`** — Memoizes a function reference across renders.

**`useContext`** — Reads the nearest matching Provider's value; re-renders on any reference change.

**`useDeferredValue`** — Returns a lagging copy of a fast-changing value for off-critical-path rendering.

**`useEffect`** — Synchronizes with external systems after commit; supports cleanup via dependency array changes.

**`useFormStatus`** — Returns `{ pending, data, method, action }` for the nearest enclosing form (from `react-dom`).

**`useImperativeHandle`** — Customizes what a `ref` exposes, used with `forwardRef`/ref-as-prop.

**`useLayoutEffect`** — Like `useEffect` but fires synchronously before paint; for layout reads.

**`useMemo`** — Memoizes a computed value across renders.

**`useOptimistic`** — Applies a speculative UI update immediately, reverted/confirmed when the real action resolves.

**`useReducer`** — Manages state via a pure `(state, action) => newState` function; `useState` is implemented on top of it.

**`useRef`** — Returns a stable mutable `{ current }` box; mutations don't trigger re-renders.

**`useTransition`** — Returns `[isPending, startTransition]` to mark a state update non-urgent and interruptible.

**`useState`** — Adds local state; returns `[value, setter]`; setter can take a value or an updater function.

**Virtual DOM** — Colloquial term for React's in-memory element tree, diffed before real DOM writes.

**Work loop** — React's interruptible internal scheduler processing Fiber units, yielding to the browser between units in concurrent mode.

---

*Verify fast-moving details — especially the Compiler's exact config surface, `use()` edge cases, and the Server Functions API surface — against [react.dev](https://react.dev) before relying on them in production. These areas evolved significantly through 2024–2026 and continue to move.*
