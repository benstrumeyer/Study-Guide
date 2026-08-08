React. Everything, in order.

This is every file in this folder joined into one continuous read, in the order to walk through it. Nothing has been removed except code blocks, tables and diagrams, which do not read aloud. The original files are unchanged. Source links are below; the spoken text starts after them.

Source files in order:

1. [Index](https://github.com/benstrumeyer/Study-Guide/blob/main/react/_index.md)
2. [Rubric](https://github.com/benstrumeyer/Study-Guide/blob/main/react/rubric.md)
3. [Concepts](https://github.com/benstrumeyer/Study-Guide/blob/main/react/concepts.md)
4. [High Level Lesson](https://github.com/benstrumeyer/Study-Guide/blob/main/react/high-level-lesson.md)
5. [Jsx And The Component Model](https://github.com/benstrumeyer/Study-Guide/blob/main/react/lessons/L01-jsx-and-the-component-model.md)
6. [Component State List](https://github.com/benstrumeyer/Study-Guide/blob/main/react/labs/L01-component-state-list.md)
7. [Props And Composition](https://github.com/benstrumeyer/Study-Guide/blob/main/react/lessons/L02-props-and-composition.md)
8. [Use Effect And Context](https://github.com/benstrumeyer/Study-Guide/blob/main/react/labs/L02-use-effect-and-context.md)
9. [State And Events](https://github.com/benstrumeyer/Study-Guide/blob/main/react/lessons/L03-state-and-events.md)
10. [Stale Closure Hooks](https://github.com/benstrumeyer/Study-Guide/blob/main/react/labs/L03-stale-closure-hooks.md)
11. [Effects And The Lifecycle](https://github.com/benstrumeyer/Study-Guide/blob/main/react/lessons/L04-effects-and-the-lifecycle.md)
12. [Memoization System](https://github.com/benstrumeyer/Study-Guide/blob/main/react/labs/L04-memoization-system.md)
13. [Hooks Deeply And The Rules](https://github.com/benstrumeyer/Study-Guide/blob/main/react/lessons/L05-hooks-deeply-and-the-rules.md)
14. [Server State Tanstack Query](https://github.com/benstrumeyer/Study-Guide/blob/main/react/labs/L05-server-state-tanstack-query.md)
15. [When Not To Use Effects](https://github.com/benstrumeyer/Study-Guide/blob/main/react/lessons/L06-when-not-to-use-effects.md)
16. [Suspense Deferred Value](https://github.com/benstrumeyer/Study-Guide/blob/main/react/labs/L06-suspense-deferred-value.md)
17. [Rendering Reconciliation And Keys](https://github.com/benstrumeyer/Study-Guide/blob/main/react/lessons/L07-rendering-reconciliation-and-keys.md)
18. [Compound Tabs](https://github.com/benstrumeyer/Study-Guide/blob/main/react/labs/L07-compound-tabs.md)
19. [State Architecture Context And Tradeoffs](https://github.com/benstrumeyer/Study-Guide/blob/main/react/lessons/L08-state-architecture-context-and-tradeoffs.md)
20. [Fiber Reconciler Visualizer](https://github.com/benstrumeyer/Study-Guide/blob/main/react/labs/L08-fiber-reconciler-visualizer.md)
21. [Concurrency Suspense And Performance](https://github.com/benstrumeyer/Study-Guide/blob/main/react/lessons/L09-concurrency-suspense-and-performance.md)
22. [Design System Tokens](https://github.com/benstrumeyer/Study-Guide/blob/main/react/labs/L09-design-system-tokens.md)
23. [Server Components And App Architecture](https://github.com/benstrumeyer/Study-Guide/blob/main/react/lessons/L10-server-components-and-app-architecture.md)
24. [Micro Frontend Shell](https://github.com/benstrumeyer/Study-Guide/blob/main/react/labs/L10-micro-frontend-shell.md)
25. [Cheatsheet](https://github.com/benstrumeyer/Study-Guide/blob/main/react/cheatsheet.md)
26. [Debug](https://github.com/benstrumeyer/Study-Guide/blob/main/react/debug.md)
27. [Tools](https://github.com/benstrumeyer/Study-Guide/blob/main/react/tools.md)
28. [Dictionary](https://github.com/benstrumeyer/Study-Guide/blob/main/react/dictionary.md)
29. [Documentation](https://github.com/benstrumeyer/Study-Guide/blob/main/react/documentation.md)


Part 1. Index.

React, From Components to Architecture.
A ten rung climb from "I write JSX" to "I own React's rendering model", every rung is a concept cluster plus one artifact that proves you understand it, ending where you architect apps and reason about reconciliation, concurrency, and Server Components like the framework authors do.

Map.
Rubric (rate yourself 1 10)
Concepts ladder (the route up)
Dictionary (every term)

Lessons.
L01: jsx and the component model
L02: props and composition
L03: state and events
L04: effects and the lifecycle
L05: hooks deeply and the rules
L06: when not to use effects
L07: rendering reconciliation and keys
L08: state architecture context and tradeoffs
L09: concurrency suspense and performance
L10: server components and app architecture


Part 2. Rubric.

React, From Components to Architecture: 1, 10 Self Assessment Rubric.

React rewards honesty. The gap between "I've used it" and "I understand it" is enormous, most working React developers sit somewhere around 4, 6 and underestimate how many of their bugs trace to gaps in levels 3, 6, and 7. Use this rubric to find your real floor, not your ceiling. A number only matters if you can honestly point to the anchor task in the table.

Verified against React 19 / React Compiler 1.0 (stable, October 2025). Where exact API behavior matters, check react.dev, this document describes concepts, not copy paste syntax.

Sources consulted: React Compiler v1.0 blog post React 19 hooks overview Concurrent rendering explainers Verify current API details at react.dev.


Part 3. Concepts.

React, From Components to Architecture.

React is a small idea with large consequences: describe what the UI should look like right now, and let the library figure out how to make the screen match. This ladder climbs from that first idea, a component is a function that returns a description, all the way to architecting a production app where some components never touch the browser at all. Each rung names the concept cluster, explains why it matters, and gives you a single concrete handle: the thing you can do (and explain) that proves you own the rung before stepping to the next.

Rung 1, Beginner JSX and the Component Model.

Cluster: What a component is, JSX as a description (not HTML), elements vs. components, the single root rule and Fragments, expressions in braces, conditional and list rendering, and the mental model that a component is just a function that returns a description of UI. Why JSX compiles to plain function calls (the runtime's jsx factory) and why that matters.

JSX is syntactic sugar that the build tool transforms into calls to React's jsx factory, every angle bracket is really a function call that returns a plain JavaScript object describing a node. Understanding this dissolves a class of future bugs: JSX is not HTML, it is a data structure. A component is a function from props to that data structure; React calls it, compares the result to the last result, and updates only what changed.

Handle: Build a static profile card page from three nested components you wrote yourself, header, body, footer, passing nothing but using conditional rendering and a mapped list. You can explain, line by line, what each piece of JSX becomes after compilation.

Rung 2, Beginner Props and Composition.

Cluster: Passing data down via props, props as read only, default and destructured props, children as a prop, composition over configuration, lifting shared UI into reusable components, and the one way data flow rule. Why mutating props is forbidden and what "data flows down" actually buys you.

Props are the public API of a component: a plain object the parent owns and the child reads. Making them read only is what keeps data flow predictable, if children could write back up, you would have no reliable mental model of when or why the screen changes. children is just another prop key, which means any component can act as a layout shell, accepting arbitrary UI as its content rather than encoding that content in configuration.

Handle: Refactor the rung 1 page into a generic, reusable Card component that accepts a title, body content via children, and an optional badge prop, then render three different cards from one component. Nothing is hardcoded; everything configurable comes through props.

Rung 3, Novice State, Events, and useState.

Cluster: Local component state with useState, event handlers, controlled inputs, state driven re rendering, immutable updates (replace, never mutate), updater functions for state derived from previous state, lifting state up to a common parent, and the difference between state and props. Why setting state schedules a render rather than changing the screen synchronously.

useState returns a snapshot of a value and a setter. Calling the setter does not change the variable you hold, it tells React "schedule a re render and give the component a new snapshot." This is why still shows the old value: the variable you captured is from the current render, and the new one does not exist yet. Immutable updates matter for the same reason: React uses referential equality to detect changes, so mutating in place means it never sees a difference.

Calling the setter never changes the variable you're holding, it just asks React for a future render with a new one.

Handle: Build a working to do list, add, toggle complete, and delete items, with a controlled text input. State lives in the right place (lifted to the list parent), updates are immutable, and you use the functional updater form  where the next state depends on the previous.

Rung 4, Novice Effects and Synchronizing with the Outside World.

Cluster: useEffect for synchronizing with external systems (network, subscriptions, timers, non React widgets), the dependency array, cleanup functions, why effects run after render, the meaning of an empty vs. populated vs. omitted dependency array, and Strict Mode's deliberate double invocation in development. Fetching data in an effect and handling race conditions with cleanup.

An effect is not a lifecycle hook in the classical sense, it is a synchronization mechanism. The question it answers is: "given the current state and props, what external side effect should currently be active?" The dependency array tells React when to re synchronize. Strict Mode intentionally mounts unmounts remounts every component in development to expose effects that are not properly cleaned up; if double invocation breaks your app, the cleanup function is missing or wrong.

Handle: Wire the to do app to a fake API: load items on mount, show a loading state, and cancel or ignore a stale request when dependencies change, proving your cleanup function prevents a race condition you can demonstrate (e.g., by slowing the network and rapidly changing the dependency).

Rung 5, Intermediate The Hooks Toolkit and the Rules of Hooks.

Cluster: The full core toolkit and when each applies: useRef (mutable boxes and DOM access), useReducer (state machines and complex transitions), useContext (reading shared values), useMemo/useCallback (referential stability and expensive computation), plus the Rules of Hooks (top level only, same order every render) and why they exist, hooks are positional, tied to call order. How useState is really useReducer underneath.

React stores hooks in a linked list keyed by call order. Every render must call the exact same hooks in the exact same sequence; a conditional hook would shift every subsequent hook to the wrong slot in the list, silently corrupting state. useReducer is the right tool when the next state depends on the previous state in non trivial ways or when multiple sub values move together, it makes transitions explicit and testable as pure functions. useMemo and useCallback exist to preserve referential identity across renders, not primarily to save computation.

Handle: Rewrite the to do app's state with useReducer (actions: add / toggle / delete / clear), add a useRef to auto focus the input on mount, and articulate exactly why a hook inside an if statement breaks React. You can map each hook to the problem it solves.

Rung 6, Intermediate When NOT to Use an Effect.

Cluster: The most common React anti pattern: reaching for useEffect when you shouldn't. Deriving values during render instead of syncing to state, transforming data without an effect, handling user events in event handlers (not effects), resetting state with a key, the effect chain trap, and the distinction between "reacting to a render" vs. "reacting to an event." Recognizing effects that exist only to copy props or state into other state.

If an effect's only job is to watch one piece of state and write a derived value into another piece of state, you have an effect chain: every render triggers the effect, which schedules another render, which triggers the effect again. The fix is almost always to compute the derived value inline during render, it runs synchronously, requires no cleanup, and never lags a frame behind. The rule of thumb: effects are for external systems. If there is no external system involved, there probably should not be an effect.

The effect version loops back through another render; deriving inline settles in the same pass.

Handle: Audit the to do app (plus a deliberately over effected example you construct) and delete every unnecessary effect, converting derived state to render time computation and moving event logic out of effects, until only true external synchronization effects remain. You can justify each survivor.

Rung 7, Advanced The Rendering Model: Reconciliation, Keys, and the Compiler.

Cluster: How React renders, the render phase vs. commit phase, diffing/reconciliation, why React re renders children when a parent renders, the role and rules of keys (stable identity, never index as key for reordering lists), batching, bailout conditions, React.memo and referential equality, and what the React Compiler (auto memoization, stable as of v1.0 released October 2025) changes about manual useMemo/useCallback. Reading why a component re rendered.

Reconciliation is React comparing the tree returned by this render to the tree returned by the last render. Keys give React a stable identity for list items across renders; using array index as a key for a reorderable list causes React to reuse the wrong DOM node and component instance, corrupting local state and misplacing input focus. The React Compiler (v1.0, stable, integrated with Next.js ≥ 15.3.1, Vite, and Expo) automatically inserts memoization at build time, which reduces but does not eliminate the need to understand referential equality, you still need the mental model to diagnose cases the compiler does not optimize. Check the current React Compiler docs for opt out directives and configuration specifics, as they evolve.

Same reorder, two key strategies, one preserves identity, the other silently swaps it.

Handle: Diagnose and fix a list that loses input focus and corrupts state on reorder (a classic index key bug), then use the React DevTools Profiler to identify and eliminate one wasteful re render, explaining whether the Compiler would have handled it automatically. Check current docs for the Compiler's exact stability and config story.

Rung 8, Advanced State Architecture: Context, Co location, and Tradeoffs.

Cluster: Architecting state across a real app, local vs. lifted vs. global, co locating state near where it's used, the cost of Context (every consumer re renders on value change) and how to mitigate it (splitting contexts, memoizing values, stable references), server state vs. client state as distinct categories, and the tradeoffs between Context, a reducer based store, and external libraries (Zustand/Jotai/Redux Toolkit style for client state; TanStack Query for server state) without dogma. forwardRef and useImperativeHandle for DOM access across component boundaries, and why refs are a last resort.

Context is not a performance solution, it is a convenience solution for avoiding prop drilling. Every time the context value changes, every subscribed consumer re renders, regardless of whether it uses the changed part of the value. Splitting a large context into smaller ones (one for stable values, one for frequently changing values) is the most straightforward mitigation. Server state, data that lives on a server and may be stale, has fundamentally different requirements from client state, and tools like TanStack Query exist precisely to manage cache, staleness, deduplication, and background re fetching rather than shoehorning that into useState.

Handle: Take a multi screen app with prop drilling and state sprawl, produce a written state map (what is local, what is lifted, what is contextual, what is server state), and refactor accordingly, splitting one bloated context to kill a re render storm and justifying every placement decision.

Rung 9, Expert Concurrency, Suspense, and Performance at Scale.

Cluster: React's concurrent rendering and the tools that ride on it: useTransition (marking non urgent updates so React can interrupt them), useDeferredValue (deferring expensive derived UI until the browser is idle), Suspense for declarative loading boundaries, error boundaries paired with Suspense for resilient UIs, the use API for reading promises and context, including its unique ability to be called conditionally and inside loops, unlike any other hook, code splitting with lazy/Suspense, and large list strategies (virtualization/windowing). Keeping a heavy UI responsive under load.

useTransition lets you mark a state update as non urgent: React will start rendering the update but can interrupt it if a more urgent update (like a keystroke) arrives, keeping the UI responsive. useDeferredValue defers updating a derived value until after urgent renders are committed, useful for expensive filtered lists. use, introduced in React 19, reads a Promise or context synchronously inside a component; React will throw to the nearest Suspense boundary while the Promise is pending and resume when it resolves. Critically, use can be placed inside conditionals and loops, making it uniquely flexible. Verify current API shape and behavior at react.dev before relying on edge cases.

Handle: Build a search over large dataset screen that stays responsive: wrap the filtering update in a transition, use useDeferredValue for the expensive results list, add a Suspense boundary with an error boundary fallback for a lazily loaded detail panel, and demonstrate via the Profiler that typing never blocks.

Rung 10, Master Server Components and Full App Architecture.

Cluster: Architecting a modern React app end to end, React Server Components (run only on the server, zero client bundle cost, direct data and secret access) vs. Client Components ( boundary), how the two compose (Server Components can render Client Components as children; the reverse requires passing Server Component output as children props), Server Functions (the current canonical term; directive, formerly called "Server Actions"), the form/action hooks (useActionState, useFormStatus, useOptimistic) for mutations with progressive enhancement, streaming and Suspense on the server, the rendering spectrum (static / server / streaming / client), framework integration (Next.js App Router is the primary production vehicle today), and testing the whole thing (React Testing Library philosophy: test behavior over implementation, async/Suspense utilities). Owning the full data flow and rendering strategy of a production app.

React Server Components render on the server before the client bundle is assembled, they never ship their code to the browser and can directly access databases, secrets, and the filesystem. The directive marks the boundary at which code transitions to the client bundle; everything above that boundary in the import tree is a Server Component by default. Mutations flow through Server Functions, which can be called from Client Components as async functions or wired as form action props. useActionState tracks the pending/error/result state of a Server Function call; useFormStatus exposes the pending state to child inputs within the same form; useOptimistic lets you apply an optimistic update immediately and roll it back if the function fails. These APIs are stable as of React 19, check react.dev for any surface area changes, as this area moves fast.

The only way a Server Component's output ends up inside a Client Component is via children, never a direct import.

Handle: Design and document the architecture for a real feature in an RSC capable framework: decide server vs. client for each component, implement one mutation as a Server Function with optimistic UI via useOptimistic, stream the page with Suspense, and write behavior focused tests for both a Client Component and the Server Function. Produce an architecture decision record explaining every boundary. Verify exact API names and limits against current docs before shipping.

Verify fast moving details, especially Rung 7 (Compiler config), Rung 9 (use edge cases), and Rung 10 (Server Functions surface area), against react.dev before relying on them in production code. These areas evolved significantly through 2024, 2025 and continue to move.


Part 4. High Level Lesson.

React, From Components to Architecture: A Ten Level Mini Course.

React is a small idea with large consequences: describe what the UI should look like right now, and let the library figure out how to make the screen match. This course climbs from that first idea, a component is a function that returns a description, all the way to architecting production apps where some components never touch the browser at all. By Level 10 you will be able to: read and reason about compiled JSX, build stateful interactive UIs with the right hook for each job, know exactly when NOT to reach for an effect, diagnose reconciliation and re render bugs with the mental model of a framework author, architect state across a real app, keep a heavy UI responsive with concurrent rendering, and design a full Server Components based app with mutations, streaming, and tests. Verified against React 19 / React 19.2 and React Compiler 1.0 (stable, October 2025), this changes fast, so where the material hedges ("check current docs"), that hedge is preserved intentionally.

How to use this lesson: Read it top to bottom once, out loud if you like, each level builds on the last. Then use it as a spoken Q&A companion: ask "why does X happen," "quiz me on level N," or "give me a harder example of Y" and reason from the concepts and mental models below, not from memorized syntax (verify exact API shapes at react.dev before shipping).

The 10 Level Map.

Level 1, Beginner JSX and the Component Model.

Capability: Explain that JSX is not HTML but compiles to jsx/jsxs factory calls producing plain object React elements; know a component is a function from props to a UI description.

Cluster: what a component is; JSX as description, not HTML; elements vs. components; the single root rule and Fragments; expressions in braces; conditional and list rendering; the mental model that a component is a function returning a UI description; why JSX compiles to jsx factory calls.

Teaching:

Think of yourself as an architect handing blueprints to a construction crew, not swinging a hammer. Every time requirements change, you produce a fresh, complete blueprint; the crew (React) figures out the minimum real work needed to match it. That is the whole paradigm shift from imperative DOM manipulation (document.createElement, ) to declarative UI: you describe the desired output, not the steps to get there.

JSX looks like HTML but is syntactic sugar your build tool (Babel/SWC/TypeScript) transforms before the browser ever sees it. Since React 17's automatic JSX runtime, compiles to calls like, pulled automatically from, which is why you no longer need in every file. jsx is used for a single/dynamic child, jsxs for multiple static children. The output of these calls is a React element: a plain JS object with a type (a string tag or a component function), a props object, and internal bookkeeping, not a live DOM node. Seeing this compiled form dissolves a class of "magic": JSX is a function call, and a component is just a function that receives one props object and returns an element (or null).

The capital letter convention ( vs ) is the only signal the compiler uses to decide whether type should be the literal string or the function reference ProfileCard. Get it backwards and React either renders an unknown HTML tag or throws at runtime.

When React renders, it starts at a root, calls the function, gets an element, recurses into nested components, and builds an in memory element tree (colloquially "virtual DOM," though the React team prefers "element tree"). It diffs this against what's on screen and applies the minimal real DOM changes, the mechanism you'll dissect in Level 7.

Because a JS function can only return one value, every component must return exactly one root element, the single root rule. Wrapping siblings in a spurious risks breaking CSS layout (flex/grid); the correct fix is a Fragment ( or shorthand ), which groups children with zero DOM footprint. The long form is required only when you need a key on the fragment itself (relevant once you render lists of fragments).

Because JSX braces drop back into plain JavaScript expression mode (not statement mode, if doesn't work inside them), conditional rendering uses ternaries, logical AND, or early returns for complex branching. Watch the classic gotcha: if the left side is the number (a falsy value, not false), React renders the literal on screen, coerce to boolean  to avoid it. List rendering uses to transform an array of data into an array of elements; every mapped item needs a key prop, a stable, unique identifier (a database ID, never an array index for reorderable lists) that React's reconciler (not your component, key isn't accessible as props.key) uses to track identity across renders. You'll see exactly why index as key breaks in Level 7.

Two more idioms worth internalizing here because they trip up newcomers reflexively: class and for are reserved JS words, so JSX uses className and htmlFor instead, mapping back to the real HTML attributes at render time.

Prove it: Build a static profile card page from three nested components you write yourself, header, body, footer, passing nothing but using conditional rendering and a mapped list. You should be able to explain, line by line, what each piece of JSX compiles to (paste it into the Babel REPL and read the output).

Level 2, Beginner Props and Composition.

Capability: Pass data via props, never mutate them, use children to compose flexible components, and know why one way data flow keeps apps traceable.

Cluster: passing data down via props; props as read only; default and destructured props; children as a prop; composition over configuration; lifting shared UI into reusable components; one way data flow. Why mutating props is forbidden, and what "data flows down" actually buys you.

Teaching:

Picture a rubber stamp: the stamp's shape is the component; the ink and paper are props, different every press, same structural template. Now imagine the stamp has a cut out window where you can insert any extra design before pressing, that's children. The component owns its outer structure; the caller owns what fills the window. This is composition: build complex UIs by nesting well shaped pieces, rather than by adding an ever growing variant/type configuration string to one component. React's own guidance: prefer composition over configuration.

Mechanically, when React calls your component, it passes one argument, a plain object built from the JSX attributes at the call site. You can access it as props.title or, far more commonly, destructure immediately, which doubles as visible documentation of the component's interface. Default values use ordinary ES6 default parameter syntax; they apply whenever a prop is omitted or explicitly passed as undefined (not for false, or null, those are real values). Note: Component.defaultProps on function components is deprecated in React 19, use the destructure defaults instead.

children is not special syntax, it's just the prop name React automatically populates with whatever JSX sits between a component's open and close tags. It can be a single element, a string, an array, or nothing; for the vast majority of components you just render and trust React to handle any of those shapes (introspecting into it, e.g. via React.Children, is an advanced, rarely needed pattern).

Props are read only by contract, not enforced at the language level in every case, but violating it collapses React's core assumption that "same props in becomes same output out." If a component could freely mutate its props, memoization would be meaningless and bugs would be untraceable across the tree. If a component needs to talk back to its parent, it does so through a callback prop, a function the parent passes down that the child calls, which is the seed of state management in Level 3.

Sometimes one children slot isn't enough (you need a header slot and a footer slot), pass JSX as a named element prop (a.k.a. slot prop). This is completely valid; you're passing JSX as data.

One way data flow, data down through props, events up through callback props, is the feature, not a limitation. It means every bug can be traced upward to whoever owns the data; there's no ambient mutation to hunt for. The spread operator  forwards unclaimed props to a child element, handy for wrapper components but opaque if overused. When a prop is passed through several layers of components that don't themselves use it, that's prop drilling, not automatically wrong, but a signal that Context (Level 8) may eventually help.

Prove it: Refactor the Level 1 page into a generic, reusable Card component that accepts a title, body content via children, and an optional badge prop, then render three different cards from one component. Nothing hardcoded, everything configurable comes through props.

Level 3, Novice State, Events, and useState.

Capability: Manage local state with useState, build controlled inputs, understand that setting state schedules a re render rather than mutating synchronously, and write immutable updates.

Cluster: local component state with useState; event handlers; controlled inputs; state driven re rendering; immutable updates (replace, never mutate); updater functions for state derived from previous state; lifting state up; state vs. props. Why setting state schedules a render rather than changing the screen synchronously.

Teaching:

A plain function has no memory between calls. useState punches a hole in that: it gives a component a persistent memory slot that survives across re renders., initial is used only on the very first render; value is a frozen snapshot for this render; setValue schedules an update. React stores these slots in call order, indexed to the component instance, which is why hooks must be called unconditionally, in the same order, every render (the full mechanism is in Level 5).

The single most common beginner confusion: still logs the old value. value is a regular variable captured by this render's function invocation; calling the setter doesn't retroactively change it, it tells React "next render, hand this component a new snapshot." The re render happens after the current handler finishes. Multiple setState calls inside one event handler (or, since React 18, inside setTimeout/promise callbacks too) are batched into a single re render, automatic, and generally what you want.

When new state derives from old state, use the functional updater form. Calling three times in a row all reads the same stale snapshot and nets +1, not +3; the functional form enqueues transformations that React applies in sequence against the latest queued value, correctly netting +3. Rule of thumb: functional form when the new value derives from the old; plain form when you're replacing wholesale (e.g. text typed into an input).

React decides whether to re render by comparing new state to old via Object.is, reference comparison for objects/arrays, not deep equality. Mutating an array or object in place and calling the setter with the same reference means React sees no change and skips the re render (or renders and shows the same value), the single most common source of React bugs. Always replace, never or.

A controlled input binds value to state and onChange to a setter, making React's state the single source of truth that the DOM element merely reflects. Contrast with uncontrolled inputs, which keep their own value in the DOM (read via a ref).

Where should state live? At the lowest common ancestor of every component that needs to read or change it. If only one component needs it, keep it local. If a parent and child both need it, lift it up to the parent and pass it down via props plus callback props, this preserves one way data flow (data down, events up).

Event handlers are camelCase props (onClick, onChange, onSubmit) receiving a synthetic event, React's cross browser wrapper with the familiar, interface. Watch the classic mistake: calls the function immediately during render (wrong); defers it to the click (right).

Prove it: Build a working to do list, add, toggle complete, delete items, with a controlled text input. State lives in the right place (lifted to the list parent), updates are immutable, and you use the functional updater form  wherever new state depends on old.

Level 4, Novice Effects and Synchronizing with the Outside World.

Capability: Reach for useEffect specifically to synchronize with external systems, always with a correct dependency array and cleanup, and handle async race conditions.

Cluster: useEffect for synchronizing with external systems (network, subscriptions, timers, non React widgets); the dependency array; cleanup functions; why effects run after render; empty vs. populated vs. omitted dependency array; Strict Mode's deliberate double invocation in development; fetching data in an effect and handling race conditions with cleanup.

Teaching:

Picture managing a stadium's digital scoreboard: your job is to match whatever the official source says, you don't invent scores, you synchronize with an external source. That's useEffect's entire purpose. React's render is a pure description phase; effects are the designated door out to the messy real world, network calls, subscriptions, timers, third party widgets, direct DOM manipulation. If an effect touches nothing outside React, it's almost always misplaced (the full catalogue of that is Level 6).

The render then effect cycle matters: React (1) calls your component to get JSX, (2) diffs/reconciles, (3) commits DOM changes, and only then fires effects, after paint, not during render.: an omitted array runs after every render (almost always wrong, risks infinite loops if the effect sets state); an empty array runs once, on mount; a populated array re runs whenever any listed value changed (compared via Object.is). This is not a "lifecycle", it's a reactive subscription to a declared set of values, which is why lying to the array (omitting a value the effect actually reads) produces stale data bugs the ESLint rule exists to catch.

The setup function can return a cleanup function, which React calls before re running the effect (dependency changed) and on unmount, its job is to undo whatever setup did (unsubscribe, clear a timer, abort a fetch).

In development, deliberately double invokes every component: mount becomes cleanup becomes mount again. This is a stress test preparing for future features that legitimately mount/unmount without a visible flash; the rule of thumb is the user should be unable to tell whether setup ran once or ran through the full cycle. If double invoke breaks your app, your cleanup is missing or wrong, it never runs in production.

The canonical race condition fix for fetching in an effect is AbortController: create a controller, pass controller.signal to fetch, and return as cleanup. When a dependency changes mid flight, the stale request is cancelled before its response can overwrite fresher data; the AbortError name must be explicitly ignored in your, or you'll show spurious errors on every legitimate cancellation. Effects must be synchronous, an async function passed directly to useEffect returns a Promise, not a valid cleanup, and React warns; define an inner and call it immediately instead.

Prove it: Wire the to do app to a fake API: load items on mount, show a loading state, and cancel or ignore a stale request when dependencies (a filter selector) change, demonstrate the race condition and prove your cleanup prevents it (e.g., by making one filter deliberately slower and switching filters mid flight).

Level 5, Intermediate The Hooks Toolkit and the Rules of Hooks.

Capability: Pick the right hook for each class of problem, and explain precisely why hooks must be called unconditionally in the same order every render.

Cluster: useRef (mutable boxes and DOM access); useReducer (state machines and complex transitions); useContext (reading shared values); useMemo/useCallback (referential stability); the Rules of Hooks and why they exist (hooks are positional). How useState is really useReducer underneath.

Teaching:

Picture a theatre cloakroom attendant with no name tags, just numbered tickets issued in arrival order. React tracks hooks the same way: an internal linked list of "hook cells," walked from the top on every render, matching each hook call to the next cell in sequence, by position, never by name. If a guest skips the cloakroom on some nights (a hook wrapped in if), every subsequent ticket shifts to the wrong coat, every hook after a conditional one gets misaligned, silently corrupting unrelated state. This is not a style preference; it is the mechanical consequence of a positional data structure. Hence the two Rules of Hooks: (1) call hooks only at the top level, never inside if/for/nested functions/after an early return; (2) call hooks only from function components or custom hooks. enforces both statically.

is, in the actual React source, where the built in reducer is, which is exactly why works: you're dispatching a function as the action into a reducer you didn't have to write. Once internalized, useReducer stops feeling like a different tool, it's useState with a reducer you author instead of the default one. Reach for useReducer when state has several sub values that change together, when the next state depends non trivially on the previous, or when you want update logic extracted into a pure, testable function outside the component.

creates once and returns the same object every render, React is entirely unaware of mutations to; writing to it never triggers a re render. Two legitimate uses: holding a DOM node (via the ref prop) and holding any mutable value that must survive re renders without causing them (interval IDs, previous values). Reading ref.current during render is undefined ish behavior (null on first render, stale afterward), only read refs in effects, handlers, or other post render callbacks.

subscribes to the nearest above it; when the provider's value reference changes, every subscriber re renders, it's a pure distribution mechanism, not a replacement for useState/useReducer, which still must own and update the value somewhere.

caches the return value of fn, recomputing only when deps change; is literally, it caches the function reference itself. Both exist because JavaScript's compares objects/functions by reference, not value, and React leans on everywhere (effect deps, React.memo prop checks, other hooks' deps). Their two real jobs: give React.memo wrapped children a stable prop so they can bail out of re rendering, and stabilize a value used as a dependency elsewhere. Critical 2025 caveat: the React Compiler (stable v1.0, October 2025) statically proves which values change between renders and inserts the equivalent memoization automatically, on a Compiler enabled project you should generally stop hand writing useMemo/useCallback for performance and reserve them for genuine semantic needs (a stable ref an external API requires). Also remember: dispatch from useReducer and the setter from useState are guaranteed stable across renders, you never need to list them in a dependency array.

Prove it: Rewrite the to do app's state with useReducer (actions: add/toggle/delete/clear), add a useRef to auto focus the input on mount, and articulate exactly why a hook inside an if statement breaks React.

Level 6, Intermediate When NOT to Use an Effect.

Capability: Recognize React's most common anti pattern, reaching for useEffect where render time computation or an event handler would do, and eliminate it.

Cluster: deriving values during render instead of syncing to state; transforming data without an effect; handling user events in event handlers (not effects); resetting state with a key; the effect chain trap; distinguishing "reacting to a render" vs. "reacting to an event"; recognizing effects that exist only to copy props/state into other state.

Teaching:

Imagine hiring a plumber to fix one leak, and because they have spare time, they also rewire your doorbell and repaint the hallway, the job's "done," but you've introduced three new things that can break, unasked. useEffect is that plumber: it will do whatever you tell it, and beginners chronically over hire it for anything that should "run after something changes," rather than reserving it for genuine external synchronization. The real rule, straight from the React team: effects are for synchronizing with things outside React (browser APIs, WebSockets, timers, third party widgets, network). If there's no external system, you probably don't need an effect.

The cost of an unnecessary effect is concrete: an extra render (effects fire after paint, so setting state inside one causes a visible flicker or stale then corrected flash), stale closure risk via the dependency array contract, and logic three steps removed from the click that actually triggered it. Apply the external system test before writing any effect: "if I removed this, would my component lose sync with something outside React's tree?" If no, you don't need it.

Six concrete failure patterns, each with the derived fix:
Derived state, an effect that copies into a fullName state variable is redundant; compute inline during render. If genuinely expensive, wrap in useMemo, still render time, not an effect.
Copying props into state, produces a visible flash of the wrong value before the effect corrects it. If you never need to edit it locally, just render user.name directly. If you need an editable local copy, initialize once (it reads the prop only at mount), and if it must reset when the identity changes, use the key reset pattern (see number 4).
Event only logic disguised as an effect, code that watches a submitted flag to fire an analytics call "works," but only because that flag is only ever set by one event; if it were set for any other reason, the analytics call would fire spuriously. Move the logic directly into the event handler that caused it.
Resetting state on prop change (the key pattern), instead of (which flashes stale data before wiping it), put on the child component. Changing key makes React unmount the old instance and mount a fresh one, runs again from scratch, no effect, no stale flash. This is the canonical solution for "reset everything when a controlling identity changes."
The effect chain trap, Effect A sets state S1, which triggers Effect B, which sets S2, which triggers Effect C. Each hop is an extra render, and the whole chain is fragile and hard to trace. Ask what event started the chain and move all the logic into that one handler. (Exception: chains are legitimate when each step is an independent synchronization with an external system, e.g., fetch A then fetch B using A's result.)
Transforming data before render, filtering/mapping an array into a second state variable via an effect is unnecessary; compute the transformed array inline (memoize with useMemo only if profiling shows it's expensive).

After a thorough audit, exactly two categories of effect legitimately survive: synchronizing with an external system (WebSocket connect/disconnect, document.title, a media player's ) and fetching data (though in production, a library like TanStack Query is preferred over a raw effect+fetch, because it also handles caching, deduplication, and race conditions a hand rolled effect does not).

Prove it: Audit the to do app (plus a deliberately over effected example) and delete every unnecessary effect, converting derived state to render time computation, moving event logic into handlers, until only true external synchronization effects remain, and you can justify each survivor.

Level 7, Advanced The Rendering Model: Reconciliation, Keys, and the Compiler.

Capability: Explain render vs. commit phases, diagnose re render and key bugs, and know what the React Compiler automates.

Cluster: render phase vs. commit phase; diffing/reconciliation; why React re renders children when a parent renders; the role and rules of keys; batching; bailout conditions; React.memo and referential equality; what React Compiler v1.0 changes about manual useMemo/useCallback.

Teaching:

React's work splits into two phases whose conflation causes most confusion. The render phase is pure computation: React calls your component functions, builds the new element tree, and diffs it against the previous one, no DOM is touched, and because it's pure, React can pause, restart, or discard this work (the foundation of concurrency in Level 9; Strict Mode deliberately double invokes render functions in dev to catch violations of this purity). The commit phase applies the computed diff to the real DOM, runs useLayoutEffect synchronously, then schedules useEffect asynchronously after paint, and it cannot be interrupted.

Reconciliation is the diffing itself, and it trades theoretical completeness for speed via four heuristics: (1) same element type at the same tree position becomes update in place, DOM node and state survive; (2) different type at the same position becomes destroy and recreate, all state lost (swapping for always resets, even mid tree); (3) a list of children without keys is identified by array position, prepend one item and React thinks every subsequent item's props changed, reassigning uncontrolled state (typed text, scroll position) to the wrong DOM node; (4) a supplied key gives React stable identity independent of position, so a reordered is still recognized as Alice's row, and any local state travels with it correctly. This is the mechanism behind the classic index key bug: type into a row's input, reorder the list, and (with ) the text stays glued to the position, not the item.

Why children re render when parents do: by default, a re rendering component calls every child function again, this is the definition of re render, not a bug, and it's cheap because it's just JavaScript function calls (the expensive part, DOM mutation, is filtered out by reconciliation). For genuinely expensive subtrees, React offers bailout mechanisms: React.memo skips re rendering a wrapped component when its props pass a shallow check; useMemo/useCallback stabilize object/function references so memo checks can actually pass (an inline or literal is a new reference every render, silently defeating memo); and useState/useReducer bail out automatically if you set a value Object.is equal to the current one. Since React 18, all state updates are automatically batched (event handlers, setTimeout, promises alike) into one re render, flushSync is the rare escape hatch to force a synchronous commit.

Keys, precisely: must be stable (derived from data, not / generated at render time, a fresh random key every render causes full unmount/remount, discarding all state, which is worse than no key), unique among siblings (not globally), not accessible as props.key (pass the ID again as a separate named prop if the component needs it), and usable outside lists as a deliberate "reset trick", forces a full remount whenever userId changes, a cleaner alternative to a state resetting effect (Level 6's pattern 4).

The React Compiler (v1.0, stable October 2025) is a build time Babel/SWC plugin that statically proves which values change between renders and inserts the equivalent of React.memo/useMemo/useCallback automatically, battle tested at Meta before public release, compatible with React 17+. It doesn't fix genuinely broken code: components that violate the Rules of Hooks, mutate state directly, or read mutable refs during render get opted out of optimization (visible in DevTools) rather than silently mis optimized. On a Compiler enabled codebase, stop hand writing memoization for performance; reserve useMemo/useCallback for cases where you need a stable reference for reasons the Compiler can't infer (an external API contract). On non Compiler projects, the discipline remains measure first, then memoize, the React DevTools Profiler's flamegraph (bar width = render time, gray = bailout, color intensity = cost) and its "why did this render?" panel are the tools for finding real targets, not blind useMemo everywhere (which itself has comparison overhead).

Prove it: Diagnose and fix a list that loses input focus and corrupts state on reorder (classic index key bug), then use the DevTools Profiler to identify and eliminate one wasteful re render, and explain whether the Compiler would have handled it automatically.

Level 8, Advanced State Architecture: Context, Co location, and Tradeoffs.

Capability: Make principled decisions about where each piece of state lives across a real, multi screen app, and manage Context's re render cost.

Cluster: local vs. lifted vs. global state; co location; the cost of Context (every consumer re renders on value change) and mitigations (splitting contexts, memoizing values, stable references); server state vs. client state as distinct categories; Context vs. reducer store vs. external libraries (Zustand/Jotai/Redux Toolkit for client state, TanStack Query for server state) without dogma; forwardRef/useImperativeHandle for DOM access as a last resort.

Teaching:

Picture an open plan office: at three people, shouting across the room works fine. At fifty, every announcement, donuts or fire drill, reaches every desk whether they care or not, and productivity collapses. State has the same pathology as an app grows, so every piece needs an "address" matching how widely it truly needs to be heard: a whisper (local useState in one component), a team channel (lifted to the nearest common ancestor), a company broadcast (Context, cost scales with subscriber count), or an external service (server state, managed outside the React tree entirely).

Context's re render contract is intentional, not a bug: React.createContext + Provider means every time the value prop changes by reference, React re renders every component that calls useContext/use on that context, regardless of which slice of the value they actually read. A composite object literal  is a new reference every render of the Provider, so every consumer re renders on every Provider render, the classic re render storm. React 19's use hook is a more flexible read API than useContext (callable conditionally, after early returns) but shares identical re render semantics, it's a DX improvement, not a performance fix.

Co location is the first line of defense, before reaching for Context at all: if only one component reads/writes a value, keep it local; if two siblings need it, lift only to their nearest common ancestor; only go to Context when that ancestor is far away or the consumer lives in a library/slot you don't control. Draw the tree, find the nearest common ancestor, and treat anything above it as over lifting.

A mature app has four state categories, each with a natural home: local UI state (one component cares becomes useState there), shared UI state (a few components becomes lifted state, or Context only if the ancestor is genuinely distant), global environment state (theme, locale, auth, rarely changes becomes Context, split by update frequency), and server state (remote, fetched, cache and staleness bearing data becomes a dedicated library, never plain useState). Moving server state out of a client store is usually the single biggest win in a real refactor, most "global state" in a Redux store turns out to be cached API responses that belong in TanStack Query, which handles deduplication, background revalidation (stale while revalidate), cache invalidation, optimistic updates, and retry, none of which a hand rolled useState+useEffect fetch does correctly.

Mitigating Context's cost: split one large context into several by update frequency (a rarely changing ThemeContext separate from a frequently changing NotificationsContext) so consumers subscribe only to what they need; wrap Provider values in useMemo so the reference stays stable until its actual inputs change (forgetting this useMemo is the most common reason a "split context" refactor shows no measurable improvement); and pair useReducer with separate State and Dispatch contexts, since dispatch is guaranteed stable, components that only dispatch (never read state) can subscribe to DispatchContext alone and never re render on state changes.

When splitting and memoizing still isn't enough (verified by the Profiler, not by "Context is slow" folklore), external stores let consumers select a slice and re render only when that slice changes, the key architectural difference from Context's all or nothing broadcast. Zustand is the lightest option ( outside the React tree); Jotai takes an atomic approach good for many independently moving parts (spreadsheets, editors); Redux Toolkit remains justified for large multi team apps needing strict action logging, time travel debugging, and formal async middleware. Choose based on access pattern, not habit.

useRef remains the imperative escape hatch, mutations to never trigger renders, used for DOM node access and for values that must survive renders without causing them. In React 19, ref can be passed as a plain prop, making forwardRef largely unnecessary for simple forwarding; forwardRef still matters when paired with useImperativeHandle, which lets a child expose a minimal custom API  instead of leaking the full DOM node, reaching for refs where state and events would do is almost always the wrong call.

Prove it: Take a multi screen app with prop drilling and state sprawl, produce a written state map (what's local, lifted, contextual, server state), and refactor accordingly, splitting one bloated context to kill a re render storm, justifying every placement decision.

Level 9, Expert Concurrency, Suspense, and Performance at Scale.

Capability: Use React's concurrent toolkit to keep a heavy UI responsive: mark non urgent updates, defer expensive derived values, and declare loading/error states with Suspense and error boundaries.

Cluster: useTransition; useDeferredValue; Suspense for declarative loading boundaries; error boundaries paired with Suspense; the use API for reading promises and context (including conditional/loop calls, unique among hooks); code splitting with lazy/Suspense; large list virtualization.

Teaching:

Picture a restaurant kitchen mid rush with two queues, orders and prep: the chef doesn't finish a vegetable slice mid stroke when a ticket arrives, prep is set aside, the order handled, prep resumes. Before React 18, the renderer was a single threaded cook who wouldn't look up: a slow render blocked everything, keystrokes queued, the UI froze. Concurrent rendering (default since React 18) introduces an internal lane priority system: some updates are urgent (typing, clicks), some non urgent (re filtering 50,000 rows), and React can interrupt, abandon, and restart low priority render work in favor of high priority work arriving mid flight. Crucially, this priority is opt in and explicit, you declare it, React never guesses.

useTransition returns. Wrapping a setState call in startTransition marks it non urgent: React begins the render but will abandon and restart it if a higher priority update (another keystroke) arrives before it finishes, the user's own input is never delayed by the expensive work it triggered. isPending lets you show a subtle "updating." indicator on the old, still visible UI rather than a full spinner. React 19 lets startTransition accept an async callback, keeping isPending true across the whole fetch then setState sequence without a manually managed loading flag.

is the value level complement: hand it a rapidly changing value, get back a version that lags slightly behind, letting a downstream expensive consumer render off the critical path. Use it when you don't control the setter (the expensive consumer is deep in the tree, startTransition can't be threaded to the source); when you do control the setter, useTransition there is cleaner. Compare to dim stale results visually while the fresh render prepares.

catches children that "suspend", signal they're not ready by throwing a Promise (the mechanism underlying React.lazy and use), and shows the fallback until the promise resolves, then swaps in real content. A boundary waits for all its suspending children before clearing the fallback; nest boundaries for finer grained loading granularity (an outer coarse fallback, inner precise spinners), because a single app wide Suspense means every fast section waits on the slowest one. Transitions interact with Suspense to avoid a jarring fallback flash: a transition that would trigger a fallback instead holds the old UI a moment longer while the new one finishes. Suspense only handles the pending state, error boundaries (a class component with getDerivedStateFromError/componentDidCatch, or the library, React ships no built in) catch rejections and render failures propagating past a boundary, and the two should always be paired.

use (React 19) reads a Promise or Context value during render, suspends the component while pending, resumes with the resolved value, and routes a rejection to the nearest error boundary; behaves like useContext. Its defining, unique trait: it can be called conditionally, after an early return, inside a loop, because it's a render time API, not a positional hook, so the Rules of Hooks don't apply to it. One sharp caveat: the Promise passed to use must be stable across renders, constructing inline during render creates a fresh promise every attempt, causing an infinite suspend loop; cache promises by key (in a Map, a data library, or useMemo) outside the render body.

produces a component that suspends while its chunk loads, the standard way to code split rarely needed UI (route level splitting is the lowest effort win) so the initial bundle stays small.

No amount of concurrency fixes a DOM with 50,000 real nodes, that's virtualization/windowing (, TanStack Virtual): render only the currently visible rows, keeping the DOM small regardless of dataset size; it pairs naturally with transitions (transitions debounce the filtering, virtualization bounds the render cost of what's visible). Keys remain load bearing even in virtualized lists, wrong keys still cause unnecessary unmount/remount.

The React Profiler (DevTools tab, or the programmatic component) is ground truth for whether any of this is actually helping: it shows render duration per commit and lets you confirm keystroke commits stay short while the deferred/transitioned work appears as a separate, later commit bar rather than blocking the input.

Prove it: Build a search over large dataset screen that stays responsive: wrap the filtering update in a transition, use useDeferredValue for the expensive results list, add a Suspense boundary with an error boundary fallback for a lazily loaded detail panel, and demonstrate via the Profiler that typing never blocks.

Level 10, Master Server Components and Full App Architecture.

Capability: Architect a production app end to end, deciding server vs. client for every component, wiring mutations through Server Functions with optimistic UI, streaming with Suspense, and testing behaviorally.

Cluster: React Server Components (server only, zero client bundle, direct data/secret access) vs. Client Components ( boundary); how the two compose; Server Functions (, formerly "Server Actions"); the form/action hooks (useActionState, useFormStatus, useOptimistic); streaming and Suspense on the server; the rendering spectrum (static/server/streaming/client); framework integration (Next.js App Router); testing philosophy (behavior over implementation, async/Suspense utilities).

Teaching:

Picture a newspaper's composing room: it does the heavy labor, pulling archives, typesetting, before the finished page ever reaches your doorstep; you receive the artifact, not the machinery. React Server Components (RSC) work identically: they run only on the server, can await a database or read secrets directly, and their code is erased entirely from the client bundle, zero JS shipped for that component. Client Components (marked ) are the interactive inserts, anything needing state, effects, event handlers, or browser APIs. The unlocking insight: Server and Client Components are not competing, they compose, a Server Component is typically the outer shell that fetches and structures data, a Client Component the inner interactive leaf. The second insight: marks a module system boundary, not a per component flag, every file that imports a file, and every file those files import, becomes client territory.

The composition rule has a hard direction: a Server Component can render a Client Component as a child (the framework handles the seam); a Client Component cannot import a Server Component directly, but it can receive one as a children or named prop, since that's just an already rendered React element being passed as data (the "slot" pattern), letting a large server rendered subtree live inside an interactive client shell without the client file ever importing server code.

Server Functions (, the current canonical term for what's still often called "Server Actions" in the wild) are async functions the framework wires as an RPC channel: call them from a Client Component like a normal function; the framework serializes arguments, runs the function server side, returns the result. Convention: signature when paired with useActionState, and finish a mutation by calling something like revalidatePath/revalidateTag so the framework's cache serves fresh data on the next render, forgetting this is a classic "mutation succeeded but UI shows stale data" bug. Put Server Functions in their own file so the implementation (and any DB client or secret it touches) is structurally impossible to bundle into client code, even by accident.

Three action hooks (React 19, stable) replace the old manual useState+loading boolean+onSubmit ceremony: returns, state is the action's last return value, formAction wires directly to. useFormStatus (imported from, not react), callable from any descendant inside the form, exposes without prop drilling, but only works when that form's action really is a Server Function; a plain JS onSubmit handler leaves pending permanently false. returns: call immediately on submission to show a speculative result before the round trip confirms; when the real state arrives (or the action throws), the optimistic overlay is discarded automatically. Always wrap the optimistic update plus action call pair inside startTransition, useOptimistic is a concurrent feature and needs that scheduling context to behave correctly.

Streaming: on the server, a boundary wrapping an async Server Component triggers chunked HTML delivery, the shell (everything outside the boundary) flushes immediately for a fast time to first byte, and the resolved content streams in as a subsequent chunk once the awaited data arrives, with no client side loading flag or useEffect fetch required. This is the server side analog of client Suspense from Level 9, and the same "granularity" tradeoff applies: one boundary per page ships fast but blocks all content on the slowest piece; one boundary per widget lets fast sections appear immediately.

The rendering spectrum a real app composes across: static (build time, for content that never varies per request, marketing pages), server rendered/dynamic (personalized, auth gated, per request data), streaming (slow data dependencies, shell now, fill in later), and client (genuinely interactive widgets that can't be described statically). Next.js routes default to dynamic when they touch dynamic APIs (cookies, headers, searchParams) and static otherwise; Partial Prerendering is an evolving feature letting one route mix a static shell with dynamic streaming holes, check current docs for its stability.

Testing follows React Testing Library's philosophy, assert on what a user would observe (queries by role, label text) over implementation details, which makes tests resilient to refactors. Server Components (async functions returning JSX) cannot be rendered in RTL's jsdom environment; instead, test their data fetching logic as plain async unit tests, test Client Components with RTL while mocking the Server Function they call, and reserve full round trip verification (streaming, optimistic UI, the server/client seam together) for an end to end tool like Playwright.

The architectural discipline that ties the level together is the Architecture Decision Record: for every boundary and every Server Function, write down why it's there and what would break if it moved, placing the boundary as low in the tree as possible (keeping the maximum surface server rendered) and justifying each choice against the alternatives you rejected.

Prove it: Design and document the architecture for a real feature in an RSC capable framework: decide server vs. client for each component, implement one mutation as a Server Function with optimistic UI via useOptimistic, stream the page with Suspense, write behavior focused tests for both a Client Component and the Server Function, and produce an ADR explaining every boundary.

Glossary.

Action, A function passed to forms/transitions performing async work; React 19 integrates Actions with, useActionState, useOptimistic, useTransition.

Architecture Decision Record (ADR), A short doc capturing an architectural choice: context, options considered, rationale.

Automatic batching, See Batching.

Bailout, React skipping a re render because it can prove the output is unchanged (React.memo with identical props, same value setState).

Batching, Grouping multiple setState calls in one event/async context into a single re render. Automatic and universal since React 18.

Children, The special props.children value holding whatever JSX was nested inside a component's tags.

Cleanup function, Optional function returned from a useEffect callback; runs before re running the effect or on unmount.

Client Component, A component opting into client interactivity via; bundled and shipped to the browser; can use state, effects, browser APIs.

Code splitting (lazy), Splitting a bundle into on demand chunks; +.

Commit phase, The synchronous phase applying the diff to the real DOM, running useLayoutEffect then scheduling useEffect.

Component, A function accepting props and returning React elements.

Composition, Building UIs by nesting simple components rather than configuring one component via flags.

Concurrent rendering, React 18+'s ability to prepare, interrupt, and abandon in progress renders by priority.

Context Provider, Produced by createContext; makes a value available to descendants via useContext/use; changing value re renders all consumers.

Controlled component, A form element whose value is driven by React state (value + onChange).

Custom hook, A function starting with use that calls other hooks, sharing stateful logic across components.

Dependency array, The array telling useEffect/useMemo/useCallback when to re run; compared via Object.is.

Derived state, A value computable from other state/props; should be computed during render, not stored and effect synced.

Diffing, The algorithm comparing previous/current element trees to find minimal DOM changes.

Element, A plain object describing a UI node (type, props); what JSX compiles to; not a live DOM node.

Error boundary, A class component (getDerivedStateFromError/componentDidCatch) catching render time errors in its subtree.

Fiber, React's internal reconciliation unit enabling incremental, interruptible rendering.

forwardRef, Wraps a function component so it can receive a ref; largely unnecessary in React 19 (ref is a plain prop) except alongside useImperativeHandle.

Fragment, groups children with zero DOM footprint.

Hooks, Functions starting with use letting function components access React features; callable only at top level, unconditionally.

Hydration, Attaching event listeners/state to already present server rendered HTML.

Immutable update, Creating new object/array references instead of mutating; required because React compares state by reference.

JSX, Syntax extension compiling to jsx/jsxs calls; not HTML.

Key, A stable, unique among siblings prop giving React identity for list items across renders; not accessible as props.key.

Lifting state up, Moving state to the closest common ancestor of components that need to share it.

List virtualization, Rendering only visible list items (, TanStack Virtual) to keep the DOM small.

Memoization, Caching a computation/reference/output; useMemo, useCallback, React.memo; largely automated by React Compiler.

One way data flow, Data down via props, events up via callbacks; no child mutates a parent's state.

Portal, ReactDOM.createPortal renders children into a different DOM node while keeping them in the React tree.

Prop drilling, Passing a prop through layers that don't use it, just to reach a deep consumer.

Props, Read only inputs to a component.

React Compiler, Build time plugin (v1.0, stable Oct 2025) auto inserting memoization; requires Rules of React compliance.

React Testing Library (RTL), Renders into jsdom, queries by role/label/text; tests behavior over implementation.

React.memo, HOC skipping re render when props pass shallow equality.

Reconciliation, Comparing previous/new element trees to compute minimal host mutations; uses key for list identity.

Re render, A fresh invocation of a component function triggered by state/prop/context change.

Re render storm, Excessive cascading re renders, often from new object/array references created every render.

Referential equality, comparison by memory reference; new literals are never equal even with identical contents.

Render phase, The pure phase calling component functions and diffing; interruptible, no side effects.

Render prop, A component accepting a function prop it calls to produce output; largely superseded by hooks.

Rules of Hooks, (1) top level calls only; (2) only from function components/custom hooks. Enforced by.

Server Action / Server Function, An async function marked, callable from client code via RPC; "Server Function" is the current canonical term.

Server Component (RSC), Runs only on the server; zero client bundle cost; can await data and access secrets directly; no hooks/browser APIs.

Server state vs. client state, Remote, cache and staleness bearing data (TanStack Query et al.) vs. purely local UI state.

State, A component's private, render persisting memory; declared with useState/useReducer.

Strict Mode, Dev only wrapper double invoking renders/effects to surface missing cleanup; no production effect.

Streaming SSR, Sending HTML incrementally as it's produced; boundaries are streaming checkpoints.

Suspense, Catches children that throw a Promise; shows fallback until resolved.

Tree, The hierarchical element/component structure; React maintains "current" and "work in progress" trees during reconciliation.

Uncontrolled component, A form element managing its own DOM resident value, read via ref.

use API, Reads a Promise or Context during render; uniquely callable conditionally/in loops, unlike hooks.

/ directives, Module boundary markers for client bundling and server only functions respectively.

useActionState, Manages for an async Action.

useCallback, Memoizes a function reference across renders.

useContext, Reads the nearest matching Provider's value; re renders on any reference change.

useDeferredValue, Returns a lagging copy of a fast changing value for off critical path rendering.

useEffect, Synchronizes with external systems after commit; supports cleanup via dependency array changes.

useFormStatus, Returns for the nearest enclosing form.

useImperativeHandle, Customizes what a ref exposes, used with forwardRef/ref as prop.

useLayoutEffect, Like useEffect but fires synchronously before paint; for layout reads.

useMemo, Memoizes a computed value across renders.

useOptimistic, Applies a speculative UI update immediately, reverted/confirmed when the real action resolves.

useReducer, Manages state via a pure function; useState is implemented on top of it.

useRef, Returns a stable mutable box; mutations don't trigger re renders.

useTransition, Returns to mark a state update non urgent and interruptible.

useState, Adds local state; returns; setter can take a value or an updater function.

Virtual DOM, Colloquial term for React's in memory element tree, diffed before real DOM writes.

Work loop, React's interruptible internal scheduler processing Fiber units, yielding to the browser between units in concurrent mode.

Verify fast moving details, especially the Compiler's exact config surface, use edge cases, and the Server Functions API surface, against react.dev before relying on them in production. These areas evolved significantly through 2024, 2026 and continue to move.


Part 5. Jsx And The Component Model.

JSX and the Component Model.
React is not a template engine: A React UI is a tree of plain functions returning descriptions of what the screen should look like, not instructions for manipulating the DOM.

Tier: Beginner Lesson handle: Build a static profile card page from three nested components (header, body, footer) using conditional rendering and a mapped list, then explain, line by line, what each piece of JSX compiles to.

Intuition.

Imagine you are an architect handing blueprints to a construction crew, not swinging a hammer yourself. Every time a client asks for a change, you produce a new, complete set of blueprints, the crew figures out the minimum work to make the building match the new plans.

That is exactly what React does. You write functions that return descriptions of what the UI should look like. React hands those descriptions to a highly optimized engine that figures out the minimum set of actual DOM operations needed to match your description. You are the architect. React is the crew.

The contrast with the old way of thinking is stark. With vanilla JavaScript or jQuery, you wrote imperative commands:

With React you write what you want the output to look like, and trust the framework to figure out how:

Both produce the same on screen. But only one of them, the React way, scales to thousands of UI states without turning into spaghetti.

What's Actually Happening.

JSX is syntactic sugar, not HTML.

JSX looks like HTML, but it is not. It is a syntax extension that your build toolchain (Babel, TypeScript's compiler, or the SWC based tooling inside Vite/Next.js) transforms into plain JavaScript function calls before your code ever reaches the browser.

Since React 17, the transformation uses the automatic JSX runtime, meaning you no longer need at the top of every file. The compiler inserts the necessary imports itself from. The two key functions it calls are, for elements with a single child or no children, for elements with multiple children (the s stands for "static children")

So this JSX:

compiles to something like this (you can verify at babelrepl.io or the TypeScript Playground):

Why does this matter? Because once you see the compiled output, every "magical" thing about JSX becomes obvious:
JSX is not a string. It is not injected into the DOM as HTML. It is a function call that returns a plain JavaScript object called a React element.
A React element is just a description, a lightweight object with a type (string like, or a component function), a props object, and some internal bookkeeping fields. It has no DOM node attached to it yet.
React's renderer (react dom for the browser) reads those element objects and decides what real DOM operations to perform.

JSX never touches the DOM directly, it's a function call that produces a description, which react dom later turns into real nodes.

Components are just functions.

A React component is a JavaScript function that:
Accepts a single object argument called props (you can destructure it however you like)
Returns a React element, or null if it should render nothing

That is the entire contract. No class required (though class components still work). No special registration. Just a plain function with one rule: its name must start with a capital letter so JSX can distinguish it from a built in HTML tag.

The capital/lowercase distinction is the only way the JSX compiler decides whether type should be the string or the actual function reference ProfileCard. Get it wrong, and React either looks for a nonexistent HTML tag or complains at runtime.

The element tree.

When React renders your app, it starts at a root component (typically ), calls that function, gets back a React element, then calls the functions for any nested components in that element, and so on, building a tree of elements in memory. This in memory description is sometimes called the virtual DOM (though React's team prefers "React element tree" to avoid confusion).

React then compares this tree to what is currently on screen and applies the minimum necessary changes to the real DOM. You will dive much deeper into this mechanism in Lesson 7 (Reconciliation). For now, just know: your functions return descriptions; React handles the rest.

Rendering starts at the root and calls each nested component's function, building the element tree top down.

Expressions in braces.

Anywhere inside JSX, curly braces switch from "JSX mode" back to "JavaScript expression mode". You can put any expression that produces a value:

Expressions, not statements. is not valid. Ternaries, logical operators, and function calls are all fine.

The single root rule and Fragments.

Every component must return exactly one root element. This is not arbitrary, it falls directly out of the function call model. A function can only return one value.

The naive fix is to wrap in a, but that adds a spurious DOM node that may break CSS layouts (especially flex/grid containers). The correct fix is a Fragment: a special built in component that renders its children without adding any DOM node.

Two syntaxes, identical behavior:

The shorthand compiles to, no DOM trace.

Conditional rendering.

Because JSX is just JavaScript, you use JavaScript's own conditional tools. Three patterns you will see constantly:

Ternary, choose between two things:

Logical AND, show something or nothing:

One pitfall: if isPremium is the number, React will render on screen (because is a falsy value, not false). When in doubt, coerce to boolean: or use a ternary.

Early return, complex branching:

Which conditional tool to reach for depends on how many branches you actually have.

List rendering.

To render a list, you map an array of data to an array of elements. React can render arrays, it just iterates them and renders each element in order.

The key prop is required on the outermost element of each item when rendering a list. It must be a stable, unique string or number that identifies the item, an ID from your database is ideal, and the array index is a last resort (using the index causes bugs when the list reorders). The key prop is not passed to your component; it is consumed by React's reconciler. You will understand exactly why in Lesson 7.

The Workflow (Copy This).

Use this checklist every time you build a new component from scratch.
Name the function with a capital letter. If it is a component, the name must start with an uppercase character.
Decide what it returns. Sketch the HTML structure you want. Write it as JSX, making sure there is exactly one root element (use if you need multiple siblings).
Identify dynamic data. Find every place where the output could differ based on data. Replace those spots with.
Add conditional rendering. Use a ternary for two branch conditions, for optional content, and an early return for complex branch logic.
Render lists with. Every mapped item must have a key prop. Pick stable, unique identifiers, not array indices unless the list is guaranteed never to reorder.
Compose smaller components. If part of the component's JSX is logically distinct, extract it into its own named function. Use it by name in JSX just like an HTML tag.
Read the compiled output. Paste your JSX into the Babel REPL (enable the "react" preset) and read what comes out. Every lesson concept will click faster once you have seen the underlying function calls.

Produce the Artifact.

Build a static profile card page. No props, no state, just structure, conditional rendering, and a list. Complete the skeleton below and make it run in your local Vite project (, then replace ).

Verify your understanding line by line:
Open the Babel REPL and paste ProfileHeader. Read the output. What is the type argument for? What is the type for?
What happens if you rename ProfileHeader to profileHeader (lowercase)? Try it and read the error.
Change ProfileBody's skills array to an empty array. What renders? Why?
Remove the key prop from the inside. What warning does React print in the console?
In ProfileFooter, wrap and in a, then rewrite it without the using a Fragment. Confirm neither version changes the DOM output relative to the other (inspect in DevTools).

Pitfalls.
Lowercase component name becomes treated as HTML tag.
Returning multiple root elements without a wrapper.
Statements inside JSX braces.
The gotcha with.
Missing or unstable key props in lists.
className not class, htmlFor not for.

JSX is compiled to JavaScript, and class and for are reserved keywords in JavaScript. React maps className becomes class and htmlFor becomes for in the final HTML.
Forgetting to import Fragment (long form only).

The shorthand requires no import. But if you need the long form with a key prop (for lists of fragments), you must import it:

Terms Used.

JSX, A syntax extension to JavaScript that lets you write HTML like markup inside / files. Not HTML; compiled to jsx / jsxs function calls by your build tool.

React element, A plain JavaScript object (the return value of jsx) that describes a single node in the UI tree. Has a type, props, and internal fields. Has no DOM attachment.

Component, A JavaScript function whose name starts with a capital letter, that accepts a props object and returns a React element (or null).

Automatic JSX runtime, The compilation mode (default since React 17) where the build tool automatically imports jsx / jsxs from, so you no longer need in every file.

jsx / jsxs, The factory functions from that JSX compiles to. They create React element objects. jsxs is used when the children array is static (multiple inline children); jsx for single or dynamic children.

Fragment, A built in React component ( or ) that renders its children without adding any DOM node. Used to satisfy the single root rule without polluting the DOM.

Conditional rendering, Producing different JSX output based on a condition, using JavaScript's ternary operator, or an early return.

List rendering, Transforming an array of data into an array of React elements using. Each item must have a stable, unique key prop.

key prop, A special prop (not passed to your component) that React's reconciler uses to identify which list item corresponds to which element across renders. Must be stable and unique within the list.

className, The JSX attribute that maps to HTML's class attribute. Required because class is a reserved word in JavaScript.

htmlFor, The JSX attribute that maps to HTML's for attribute on elements.

Virtual DOM / React element tree, The in memory tree of React element objects that React builds by calling your component functions. React compares this to the current DOM to determine the minimum set of real DOM changes needed.

Going Deeper.
React docs, Describing the UI: react.dev/learn/describing the ui, the official walkthrough of the concepts in this lesson, with live sandboxes.
Babel REPL: babeljs.io/repl, paste any JSX with the "react" preset enabled and read the compiled output. Build the habit of reading compiled JSX early; it will save you hours of confusion later.
Introducing the New JSX Transform (React blog): reactjs.org/blog/2020/09/22/introducing the new jsx transform.html, the authoritative explanation of why is no longer required and what the automatic runtime actually does.

Bridge to Lesson 2 (Props and Composition): Right now your three profile card components are hard coded, name, bio, and skills are defined inside the functions themselves. That means you can only ever render one fixed card. In the next lesson, you will learn to pass data into components via props, turning each component into a reusable template that can render any profile. You will also see how nesting components together, composition, lets you build complex UIs from small, focused pieces without ever copy pasting markup.


Part 6. Component State List.

Components, props, JSX & useState.
React is a one way data machine: state lives at the top, flows down as props, and changes travel back up as function calls, every visible thing on screen is a pure consequence of that state.

Intuition.

Think of a whiteboard (the state) that one manager (the Demo component) controls. Workers (child components) can read what's written, that's props. When a worker needs to change something, they can't touch the whiteboard themselves; they shout up to the manager ("hey, add this task!"), that's a callback. The manager erases and rewrites, and everyone who was looking at the whiteboard instantly sees the update.

That one rule, data flows down, events flow up, is React's entire mental model. Everything else (hooks, context, server components) is built on top of it.

What's actually happening.

JSX is sugar for calls. It looks like HTML but it's JavaScript: compiles to a function call that returns a description of what to render, not a real DOM node, just a plain object. React builds a virtual tree from these objects and updates only the real DOM nodes that changed.

useState is a hook that connects a variable to React's rendering engine. When you call, React schedules a re render, runs your component function again with the new value, diffs the result against the previous virtual tree, and patches only what changed. The key insight: calling setTasks with the same array reference (mutating in place) won't trigger a re render, because React compares by reference. You always hand back a new array.

Props are the read only inputs to a component, a plain object React passes as the first argument when it calls your function. A component cannot modify its own props.

Lists & keys: when you render an array of elements with, each element needs a key prop that is stable and unique within the list. Keys let React identify which items were added, moved, or removed between renders. Without them, React diffs by position, removing item 0 makes everything shift, and React re creates the wrong DOM nodes. With stable id keys, it surgically removes only the deleted item's node.

Controlled inputs: an is controlled, React owns the displayed value, and every keystroke fires onChange to update state. If you omit onChange, the input becomes read only. An uncontrolled input lets the DOM manage the value itself (via ref).

Walkthrough.

The PoC has four components, each illustrating one idea.

Demo, the root. It owns the single array in useState. Nothing else owns or duplicates this data. Every handler (addTask, toggleTask, removeTask) produces a new array and passes it to setTasks, triggering a re render.

AddForm, owns exactly one piece of local state: the current input string. It's a controlled form: the always shows value from state, and every keystroke calls setValue. On submit it calls the onAdd prop (a callback to Demo) and resets itself to. Notice that AddForm does not touch the task list at all, it just reports what the user typed. The parent decides what to do with it.

TaskRow, owns no state. It receives a single task object plus two callbacks. It renders the task's text with a strikethrough when done, and fires onToggle or onRemove when the user clicks. The on the in the parent (the id is stable and unique) means React will animate the exact removed item out, not shuffle others around.

Summary, pure display. No state, no callbacks. Receives tasks and derives counts with and. This is derived state, the counts are never stored in useState because they're always computable from the array. Storing them separately would mean keeping two things in sync, which is where bugs live.

The mini props inspector at the top renders live so you can see the raw state object update as you interact, not just the visual result.

Edge cases covered: the submit button is disabled when the input is empty or whitespace only (guarded by ), preventing blank tasks. The empty list state shows a placeholder. The AnimatePresence wrapper from Framer Motion lets items animate out, without it, React would remove the DOM node instantly and there'd be nothing to animate.

Tools.
React, the library. Every component is a plain function; the framework calls it on each render and manages the DOM delta. Use React DevTools to inspect the component tree and each component's current props and state.
React DevTools (browser extension), the indispensable companion: inspect the component tree, see live props/state on any node, highlight re renders in real time (Components panel becomes gear becomes "Highlight updates when components render"). Use it whenever you're not sure why something re rendered.
useState, the hook that opts a value into React's render cycle. Use it for any piece of UI state that, when changed, should produce a new render.
Framer Motion (, AnimatePresence), wraps DOM elements with declarative enter/exit/layout animations. AnimatePresence is needed for exit animations because React normally removes the DOM node before you can animate it.
Lucide React, a tree shakeable SVG icon library; each icon is a React component.
Chrome DevTools becomes Elements panel, inspect real DOM nodes after React renders; useful to see which nodes React actually touched (they flash in the inspector when updated). Use when an animation or style is wrong.
Chrome DevTools becomes Console, log state and props directly; inside the component body prints on every render, which is a fast way to verify state shape.


Part 7. Props And Composition.

Props and Composition.
Data flows down, structure flows in: Pass data from parents, compose structure with children, never mutate either.

Tier: Beginner Lesson handle: Refactor the rung 1 page into a generic, reusable Card component that accepts a title, body content via children, and an optional badge prop, then render three different cards from one component definition. Nothing hardcoded; everything configurable comes through props.

Intuition.

Picture a rubber stamp. The stamp itself is the template, the shape, the border, the ink pad mechanism. What you press it onto changes; the stamp does not. A React component with props works the same way. The component is the stamp; props are the ink color, the paper, the phrase you carve into it. You define the stamp once and press it as many times as you need, each time with different input, getting a different but structurally consistent output.

Now extend the analogy. Imagine the stamp has a window cut out in the middle, a hole where you can stick any extra design you want before pressing. That window is the children prop. The stamp's outer structure is yours to define; the interior content is the caller's business.

This is composition: building complex UIs by nesting well shaped pieces, rather than by creating slightly different copies of the same component with increasingly elaborate flags. The word matters. React's own documentation calls it out: prefer composition over configuration. A component that accepts children and a few targeted props is almost always more useful than one that accepts a variant string and a long list of internal flags.

One more thing to anchor before the mechanics: data in React flows in one direction, from parent to child, always. A parent decides what a child sees. The child cannot push data back up through props. It cannot change its own props. It receives them, uses them to build its description of the UI, and that is the end of its role. This is not a limitation; it is the feature. One way flow is what makes React apps easy to reason about. When you see a bug, you trace up the tree to find who owns the data. There is no ambient mutation to hunt for.

Props travel one way; a child that wants to affect its parent must be handed a callback instead of writing back.

What's actually happening.

Props are a plain JavaScript object.

When React calls your component function, it passes a single argument: an object whose keys are the attribute names you wrote in JSX. Given this JSX at the call site:

React constructs and passes it to Card. Inside Card, you can receive it as:

Or, far more commonly, destructure it immediately in the parameter list:

Destructuring is not React magic, it is plain ES2015 JavaScript. React does not care which form you use. Destructuring wins in practice because it makes the component's "interface" visible at a glance: every name in the destructure list is something this component expects the caller to provide.

React does the object building; destructuring in the parameter list just names what you expect to find inside it.

Default values live in the destructure.

You can give any prop a default value using JavaScript's own default parameter syntax:

If the caller does not supply badge, it will be null. If they supply, it will also be null, default values apply for both missing and explicitly undefined props. If they supply or, the default does not apply; those are real values.
React 19 note: The old Component.defaultProps static property is deprecated in React 19 and has been removed in the newer documentation as a recommended pattern. Use ES6 default parameters in your destructure instead. Check the official docs for the current canonical guidance.

children is just a prop.

When you write:

React automatically places whatever appears between the opening and closing tags into a prop called children. Inside Card, you access it exactly like any other prop:

children can be a single React element, a string, a number, an array of elements, or null/undefined (if nothing is passed between the tags). React renders all valid node types. You do not need to import anything special or opt in, the prop name children is the convention React uses automatically.

Props are read only, and here is why that matters.

React requires that components treat their props as immutable. If your component receives, you may not do. This is not enforced by a JavaScript getter/setter in all cases, React trusts you. But violating it produces the class of bugs that drove people away from AngularJS 1.x: unpredictable mutations that make it impossible to trace where a value changed.

The reason immutability buys you something: React's rendering model is built on the assumption that a component with the same props produces the same output. If a component could mutate its props, that assumption collapses. Memoization breaks. The reconciler cannot reason about what to skip. Tests become unreliable. One way, immutable data flow is what keeps the model predictable.

If a component needs to communicate back to its parent, it does so through a callback function passed as a prop, a pattern you will study in rung 3 (State, Events, and useState).

The spread operator and "prop drilling" preview.

You can forward all props to a child element with the spread operator:

collects every prop you did not explicitly destructure. The spread then forwards all of them onto. This is occasionally useful for wrapper components but can make the interface opaque, use it sparingly.

The workflow (copy this).

Follow these steps every time you extract a reusable component from repeated markup.
Find the repetition. Look for two or more JSX blocks that are structurally identical but differ only in values (text, images, classes). That is a sign a component wants to exist.
Name what varies. List every piece that differs between instances. Those become your props.
Decide: data or structure? If the variation is a value (a string, a number, a URL), it is a prop. If the variation is nested JSX (a paragraph, a list, a whole sub tree), it belongs in children, or as a named element prop if you need multiple slots.

The same question, value or structure?, routes every prop decision in the workflow.
Write the component signature. Put all your identified props in the destructure. Give sensible defaults to optional ones. Put children last if you use it.
Write the component body. Reference props by name. Render wherever nested content should appear.
Replace the original copies. Each repeated block becomes a single component call with different prop values.
Verify at a glance. Read the JSX call site. Ask: does the component's interface (its prop names) describe what the caller wants, not how the component achieves it? If the answer is yes, the abstraction is right sized.

Produce the artifact.

Below is the starting point from rung 1, a page with three hardcoded card like blocks. Your job is to extract a single Card component and replace all three blocks.

Before (rung 1 style, too much repetition).

Notice the pain: three div.card blocks, the badge logic duplicated (present/absent), and the body content structured differently in each. Adding a fourth card means copy pasting the whole block. Changing the card's border radius means editing three places.

Step 1, Extract the Card component.

Create Card.jsx in the same folder (or define it above App in the same file for now):

Line by line breakdown, destructured props. badge defaults to null so the caller can omit it without passing explicitly., conditional rendering. When badge is null (or any falsy value), React renders nothing. When it is a non empty string, React renders the badge element., whatever the caller placed between and appears here.

Step 2, Rewrite App.jsx.

The page renders identically to before, but now:
The card structure lives in exactly one place.
Changing the card layout means editing one file.
Adding a fourth card is one call.
The second card has no badge prop at all, the default null suppresses the badge element silently.
The third card passes a as children, Card does not know or care that it is a list versus a paragraph.

Step 3, Stretch: named element props for multiple slots.

Sometimes one children slot is not enough. Suppose your card needs a header area and a footer area. You can pass JSX as an explicit named prop:

This pattern is called slot props or element props. You are passing JSX as data, a completely valid thing to do. children is the implicit version; named element props are the explicit version when you need more than one slot.

Pitfalls.

Pitfall 1: Mutating props.

Fix: derive a new value; never reassign the prop variable.

The prop count is owned by the parent. Your component is a guest that reads, not a host that edits.

Pitfall 2: Forgetting that falsy values other than null/undefined render.

When count is, JavaScript short circuits to, and React renders the number as text. Use an explicit boolean comparison instead:

This trips up nearly every React developer at least once. Commit it to memory now.

Pitfall 3: Using defaultProps on function components (React 19+).

In React 19, defaultProps on function components is deprecated and will emit a warning. Use ES6 default parameters in your destructure:

Class component defaultProps still works for now, but function components should use the destructure form. Check the official React docs for the current guidance.

Pitfall 4: Deeply nested prop passing (prop drilling).

If you find yourself passing the same prop through three, four, five levels of components that do not use it themselves, only the deepest child uses it, that is "prop drilling." It is not wrong in small doses, but it signals that you may eventually want Context (rung 8) or a co location refactor. For now, just know the term; the solution comes later.

Pitfall 5: Treating children as always being a single element.

children can be a single element, an array, a string, or nothing. If you need to introspect or iterate over children, use the React.Children utility API, but that is an advanced pattern. For the vast majority of components, just render and trust React to handle whatever is passed.

Pitfall 6: Over configuring when composition would be cleaner.

When the prop list grows to describe structure rather than data, it is a sign the caller should compose children instead:

Props should configure what a component is, not how it lays itself out in every possible variation.

Terms used.

Props, The plain JavaScript object a parent passes to a child component. Short for "properties." Read only from the child's perspective.

Children prop, A special prop, automatically populated by React, containing whatever JSX appears between a component's opening and closing tags.

Destructuring, A JavaScript syntax for extracting named keys from an object into local variables. Standard ES2015, not React specific.

Default prop value, A fallback value assigned in the destructure when a caller omits a prop or passes undefined.

One way data flow, The rule that data in React moves only from parent to child via props, never the reverse. Child components cannot modify their own props.

Composition, Building UI by nesting components that each do one thing well, rather than creating a single component that handles every variant through configuration.

Slot prop / Element prop, A named prop whose value is JSX (a React element), giving callers the ability to inject structure into specific named regions of a component. children is the implicit, unnamed slot.

Prop drilling, The pattern of passing a prop through multiple intermediate components that do not use it, only to reach a deeply nested descendant that does. A signal (not yet a problem) that state architecture might eventually need revisiting.

Conditional rendering, Rendering a piece of JSX only when a condition is true. Common idioms: and.

Going deeper.

The full React documentation page Passing Props to a Component is short, precise, and worth reading cover to cover. Pay special attention to the "Forwarding props with the JSX spread syntax" section and the note on why props are immutable.

For a deeper look at composition patterns, the React docs page Thinking in React walks through the process of breaking a UI into a component hierarchy from scratch, good reinforcement of the "find the repetition" workflow above.

Bridge to rung 3: Right now your Card is stateless, it always renders the same output for the same props. But what happens when a user clicks the badge and you want to dismiss it, or expand the card? That requires local mutable memory that persists across renders: state. Rung 3 introduces useState, the reactive loop that triggers re renders, and the single most common category of beginner bugs, mutating state directly instead of replacing it.


Part 8. Use Effect And Context.

useEffect and Context.
useEffect synchronizes a component with the outside world, and its cleanup function is the part most developers skip until it burns them.

Intuition.

Think of useEffect as a post it note stuck to the door after you leave a room. React renders (paints the room), then, after the browser has drawn pixels, it reads your post it and does what it says: start a fetch, subscribe to a WebSocket, set a timer. When you leave the room (unmount or re render), React reads a second post it: the cleanup function. That note says "cancel the timer, unsubscribe the socket", undoing anything the first note started.

The two traps that catch everyone:
Forgetting the cleanup note. A fetch resolves after the component unmounts, calls setState, and React logs "state update on unmounted component", or worse, silently corrupts state in another mounted instance.
A wrong dependency array. Stale closures read old values; an empty when it shouldn't be misses re runs; a missing dep means the effect never syncs. React StrictMode catches the first trap by deliberately running effect becomes cleanup becomes effect on mount.

useContext is simpler: a single createContext call produces a context object; a Provider wraps your tree and hands down a value; any descendant calls and gets that value, no prop drilling through layers of components that don't care.

What's actually happening.

Runs after the browser commits DOM changes, never during render.
React compares deps by reference (Object.is). If any dep changed since last render, the previous cleanup runs, then fn runs again.
means "run once on mount, cleanup on unmount." No array means "run after every render" (rare; almost always a mistake).
The return value of fn is the cleanup function. Return nothing if there is nothing to clean up.

StrictMode double invoke

In development, React mounts becomes runs effect becomes runs cleanup becomes mounts again. This is intentional: it surfaces bugs where cleanup is missing. Your code must survive this cycle. If you see two log lines on first load, that is why.

useContext

creates a context. The defaultValue only matters when there is no matching Provider above the consumer. Wrap the tree in to supply a real value. Every consumer re renders when value changes (by reference). Keep the value stable (wrap in useMemo or useState) to avoid accidental re renders.

Controlled vs uncontrolled inputs

A controlled input has and onChange, React is the source of truth. Every keystroke flows: DOM event becomes onChange becomes setState becomes re render becomes updated value prop. An uncontrolled input has defaultValue (or nothing), the DOM owns the value and you read it with a ref. Controlled inputs are easier to validate, transform, and test; prefer them unless you have a good reason not to.

Walkthrough.

The PoC has four interactive sections:

Fetch on mount (+ cleanup)

On mount, useEffect starts a simulated 900ms fetch wrapped in an AbortController. When the fetch resolves, it calls setPost. The Event log below tracks every effect, cleanup, and abort event so you can watch them fire in order.
Refetch button, increments a counter in the dependency array, triggering effect becomes cleanup becomes new effect. Click it fast and the log shows "cleanup ran becomes abort" before the previous fetch resolves, preventing stale data from landing.
StrictMode trace, on first load in development, watch for the cleanup/abort pair before the real fetch resolves. That is StrictMode proving your cleanup works.

Theme via useContext

A ThemeCtx context is created at the top of the file. The root component wraps everything in. Both FetchDemo and ContextDemo call, they read theme and call toggle without receiving either as a prop. Toggle the theme and watch both sections respond.

Controlled vs uncontrolled inputs

Two inputs sit side by side. The controlled input shows its value reflected back from React state in real time, type a character and state immediately mirrors it. The uncontrolled input stores its value in the DOM; React does not know what is in it unless you read a ref. This is the entire difference: who owns the value.

Event log

The scrolling log at the bottom is the teaching surface for useEffect. Each entry is color coded: purple for effects, amber for cleanups, red for aborts, green for resolved data. The ordering, effect, then cleanup, then effect again, is exactly the StrictMode lifecycle, visible without needing DevTools.

Tools.
React, the component model; useState, useEffect, useContext, createContext, useCallback are all from react.
AbortController / AbortSignal, the standard Web API for canceling fetches and async operations; pair one with every useEffect that starts an async task so the cleanup can cancel it.
(AnimatePresence, motion.div), animates mount/unmount of the fetched result and log entries; use it when you want smooth enter/exit transitions without managing animation state manually., icon components; use for UI affordance without shipping a heavy icon font.
React DevTools (browser extension) becomes Components panel, inspect context values live: select any component and see which contexts it consumes and their current value. Use it when a context consumer is not updating as expected.
React DevTools becomes Profiler panel, record a session and see which components re rendered after a context value change; use it when a Provider value change is causing too many re renders.
Chrome DevTools becomes Sources becomes breakpoints, set a breakpoint inside a useEffect or its cleanup to confirm the execution order; use it when the log order surprises you.
Chrome DevTools becomes Network panel, watch the real browser abort a real fetch when the cleanup fires; use it to verify AbortController actually cancels the network request (you will see it as "canceled" in the status column)., the rule flags missing or incorrect dependency arrays at lint time; use it in every project to catch stale closure bugs before they reach review.


Part 9. State And Events.

State, Events, and useState.
The reactive loop: UI is a function of state, change the state, React redraws the screen.

Tier: Novice Lesson handle: Build a working to do list: add, toggle complete, and delete items, with a controlled text input. State lives in the right place (lifted to the list), updates are immutable, and you use the functional updater form where it matters.

Intuition.

Imagine a whiteboard on the wall. Every morning your team erases it and rewrites the current project status from scratch, based on a notebook that holds the authoritative facts. Nobody tries to surgically erase one word and write another in place, they clear the board and redraw it. The notebook is state. The whiteboard is the DOM. React is the person who does the erasing and redrawing, automatically, every time you update the notebook.

That is the entire mental model. Your component is a function that reads from the notebook (state) and returns a description of what the whiteboard should look like. When the notebook changes, React calls your function again, gets a fresh description, and updates only the parts of the whiteboard that changed.

The critical shift from beginner thinking:
Old model: "I want to add an item, so I'll find the element and append a to it."
React model: "I want to add an item, so I'll update the list in state. React will re render and the new will appear automatically."

You never touch the DOM. You update state. React handles the rest.

What's actually happening.

useState: giving a component memory.

A plain function has no memory. Call it twice, it knows nothing about the first call. useState punches a hole in that rule, it gives a component a persistent slot of memory that survives across re renders.
value, the current contents of the memory slot, for this render.
setValue, the function you call to schedule an update.
initialValue, used only on the very first render; ignored on all subsequent ones.

React stores these slots in order, indexed to the component instance. That is why hooks must always be called at the top level of a component, in the same order, every render, React uses call order to match value back to the right slot. (Rung 5 covers this deeply; for now, follow the rule.)

Calling setValue does not change value, it schedules a re render.

This is the single most common source of confusion in early React. When you write:

value does not change. It is a regular JavaScript variable captured by this render's function call. Setting state tells React: "next time you call this function, give me back from that memory slot." The current call is already running; it keeps its snapshot. The re render is scheduled for after the current event handler finishes.

The official React docs describe this with the phrase "state as a snapshot", each render captures a frozen picture of state at that point in time.

Calling the setter queues a future render, it never changes the value the current call already captured.

Batching: multiple setState calls, one re render.

React 18 and later batch all state updates triggered within the same event handler (and in most async contexts too) into a single re render. If you call and in the same click handler, React processes both before re rendering, the component re renders once, not twice. This is automatic and generally what you want.

The functional updater form.

If your new state depends on the previous state, pass a function instead of a value:

Why does this matter? Because value is a snapshot. If you call three times in a row in the same handler, all three reads see the same snapshot and you end up incrementing by 1, not 3. The functional form  enqueues transformations, React applies them in sequence against the latest queued value, so three calls correctly increment by 3.

The functional form chains off the queue instead of the stale snapshot, so three calls correctly add up to three.

Rule of thumb: whenever the new value is calculated from the old value, use the functional updater form. For state that is completely replaced (e.g., a string typed into an input), the plain form is fine.

Immutability: replace, never mutate.

React decides whether to re render by comparing the new state value to the old one with Object.is. For primitives this works automatically. For objects and arrays, React compares references, not deep contents. If you mutate an object in place, the reference stays the same, React sees no change, and the screen does not update.

The same principle applies to objects: spread, don't mutate.

This is the single most common source of bugs in React. Internalize it now.

Controlled inputs.

An element in HTML maintains its own internal state, whatever the user types is stored in the DOM. React has a different preference: let your component's state be the single source of truth, and make the DOM element reflect it.

A controlled input wires value to a state variable and onChange to a setter:

Now the DOM input's displayed value is always exactly text. The user types a character, onChange fires, setText updates state, React re renders, the input re renders with the new value. The loop is complete and React owns the value.

The DOM never holds the truth on its own, it displays whatever state says, one loop later.

An uncontrolled input (no value prop, or using defaultValue) is managed by the DOM. Both have uses, but controlled inputs are the standard for forms where you need to read, validate, or transform the input value.

Where state lives: lifting state up.

State should live in the lowest common ancestor of all components that need to read or change it. If only one component needs it, keep it there. If a parent and a child both need it, lift it to the parent and pass it down as props.

This is called lifting state up. It preserves one way data flow: data flows down through props, user actions flow up through callback props.

TodoItem never holds its own "am I completed" state, the parent does. This makes the list the authoritative source of truth, and the items are pure display.

Events.

React event handlers are camelCase props (onClick, onChange, onSubmit) that accept functions. They receive a synthetic event object, a cross browser wrapper around the native event, with the same shape as native events, etc.

Note the arrow function wrapper. If you wrote you would call handleDelete immediately during render, not on click. Use an arrow function to defer the call, or define a named handler.

The workflow (copy this).

Follow these steps every time you add state to a component:
Identify what needs to change over time. Only things that change and cause the UI to update need to be state. Derived values (totals, filtered lists) are computed during render, not stored.
Decide where state lives. Find the lowest common ancestor of all components that read or change it. If unsure, start lower and lift up when needed.
Declare state with useState. Pick a meaningful name, choose a sensible initial value.
Wire up events. Attach handlers to user interactions (onClick, onChange, onSubmit). Keep handlers in the same component that owns the state, or pass them down as props to children.
Update state immutably. For arrays: spread or filter into a new array. For objects: spread into a new object with overrides. Never mutate in place.
Use the functional updater when the new value derives from the old value. not.
Read state in your JSX. Trust React to re render, you don't have to push the new value anywhere.

Produce the artifact.

Build a to do list. The complete app has three files but you can start in one. Here is the full working implementation with all the concepts from this lesson:

What to notice as you read this:
useState is imported from, that is the only import needed for state.
items and text are both state, because they both change over time and drive the UI.
Neither TodoList nor TodoItem holds any state, they are purely presentational. All they receive is data and callbacks.
Every handler creates new arrays/objects rather than mutating existing ones.
handleAdd and handleToggle both use the functional updater  because the new value is derived from the previous value.
uses the plain form because it replaces the value entirely, it is not derived from the old value.
The controlled input: +.
on TodoItem, React needs a stable, unique key to track list items across re renders. Using array index as key is a common mistake (covered in Rung 7). Use a real ID.

Extend it yourself:
Add a "remaining tasks" count  displayed below the list. Notice you do not need a third piece of state, it is derived.
Add a "Clear completed" button that filters out completed items.
Add an empty state check that hides the list and shows a friendlier message.
Try breaking immutability deliberately, mutate items directly in handleToggle and watch the UI stop updating. Then fix it.

Pitfalls.
Mutating state directly.

The symptom: you call the handler, nothing happens on screen, but the data is changing if you log it. React did a reference comparison, saw the same array, and skipped the re render.
Reading stale state after calling setState.
Calling setState during render.

State updates belong in event handlers (or, carefully, in effects, covered in Rung 4). Never call a setter unconditionally at the top level of a component.
Confusing state with props.

Props come from the parent and are read only inside the component. State is owned by the component and can be changed with its setter. A common mistake is trying to "update a prop":

Note: using initialLabel as the prop name (not label) signals clearly that it is only the starting value.
Forgetting to use a key on list items.

Without a key, React will warn, and toggling/deleting items may produce glitchy behavior because React cannot track which DOM node corresponds to which item. Never use array index as a key if the list can be reordered, filtered, or have items removed, use a stable, unique ID.
Initializing state from props without understanding the implication.

This copies props.initialName into state only on the first render. If props.initialName changes later, the state does NOT update automatically, the component is now "detached" from the prop. This is sometimes intentional (local edit buffer), but beginners often expect the state to track the prop. If you need state that always mirrors a prop, you either don't need state at all (just use the prop directly), or you need a useEffect with the prop as a dependency (Rung 4).
State update is async, don't rely on the new value immediately.

Terms used.

State, Data owned by a component that can change over time. Persists across re renders of the same component instance. Declared with useState.

useState, The React hook that gives a functional component a persistent memory slot. Returns.

Setter function (set function), The second element returned by useState. Calling it schedules a re render with the new value. Does not change the current render's value.

Re render, React calling your component function again to produce a new description of the UI. Triggered by a state update. React diffs the new description against the previous one and updates only the changed parts of the DOM.

State as a snapshot, Each render captures the value of state at that moment. Calling a setter doesn't change the captured value in the current render; it schedules a new render with a new snapshot.

Batching, React grouping multiple setState calls in the same event handler into a single re render. Behavior in React 18+: automatic batching applies broadly, including inside setTimeout and Promise callbacks.

Functional updater, Passing a function to a setter instead of a plain value. React applies the function to the most recently queued state, enabling safe sequential updates. Required whenever the new value is derived from the previous value.

Immutable update, Creating a new object or array with the desired changes rather than modifying the existing one in place. Required because React uses reference equality to detect changes.

Controlled input, An whose value prop is bound to React state and whose onChange handler updates that state. React owns the value; the DOM reflects it.

Uncontrolled input, An that manages its own value in the DOM. React does not control its current value. Uses defaultValue for an initial value, and a ref to read the current value.

Lifting state up, Moving state from a child component to a parent (or ancestor) so that multiple children can share or be controlled by the same state.

Event handler, A function passed to a JSX event prop (onClick, onChange, onSubmit, etc.) that runs when the user interacts with the element. The natural home for state updates.

Synthetic event, React's cross browser wrapper around native DOM events. Has the same interface as native events (, etc.) and is passed as the first argument to event handlers.

Key prop, A special prop  on elements inside a list that gives React a stable identity for each element. Must be unique among siblings. Used by React's reconciliation algorithm to track which item is which across renders.

Going deeper.

You can now build any UI driven purely by user interactions and local component state. The next layer is the world outside React, network requests, timers, browser APIs, third party libraries. These require effects, and the API is useEffect.

Rung 4 will establish the mental model: effects are not a place to run arbitrary code after render, they are a synchronization mechanism between React's render cycle and systems that live outside it. Grasping that framing early will save you from months of subtle bugs. You will also learn why React's Strict Mode deliberately runs effects twice in development, and what that reveals about your code.

Before moving on, make sure you can answer these questions without looking:
Why does calling three times in a row only increment by 1?
What happens to the screen if you mutate an array in state directly and then call the setter with the same array reference?
What makes an input "controlled"?
If two sibling components both need to read and update the same piece of data, where does the state live?

If any of those give you pause, re read the relevant section above and re run the artifact exercise. These four concepts are load bearing for everything that follows.


Part 10. Stale Closure Hooks.

Stale closures & custom hooks.
React closures freeze the world at render time, understanding exactly what that means is the difference between effects that work and effects that lie to you.

Intuition.

Imagine you write yourself a sticky note that says "the score is 0, remind me every 30 seconds." You hand it to a robot and walk away. The score changes to 5, then 10. The robot doesn't care, it faithfully reads your note and keeps announcing "score is 0" because the note never changed.

That note is a closure. Every time React renders your component it creates a fresh snapshot of all the local variables. An effect callback captures that snapshot. If the effect doesn't re run (because the dependency array doesn't include the value), it keeps reading the old snapshot forever, a stale closure.

What's actually happening.

Closures in JavaScript are functions that close over variables in the scope where they were created. In React, every render creates new variables (count, items, etc.) and new function objects that close over them. After a render, that generation's variables are frozen; only a re render produces a new generation.

useEffect is given a callback on each render. Whether that callback replaces the previous one depends on the dependency array, effect runs once; the callback is from the first render and never replaced. Its closed over values are forever stale., effect re runs each time count changes; the new callback closes over the current count.
no array, effect re runs after every render (rarely correct).

Two escape hatches avoid re running while still reading fresh data:
Functional updater, reads the latest state from React, not from the closure.
Ref pattern, store the latest value in a ref ( in a separate effect); the interval reads ref.current instead of the closed over variable.

Derived vs stored state: if a value can be computed from existing state, computing it is always safer than storing it separately. Stored copies require manual synchronization, miss one setState call and they drift. items.length is always items.length; a separate count state is only correct if you remember to update it everywhere.

Rules of hooks, and why: hooks must be called at the top level, never inside conditions or loops. React tracks hooks by call order. If a condition skips a hook on one render, the order shifts and every subsequent hook reads the wrong slot, silent corruption. The rule isn't arbitrary taste; it's a consequence of the implementation.

Custom hooks are just functions whose names start with use. They can call other hooks, and they can encapsulate the full stateful logic, state, effects, memoization, behind a clean interface. The logic is reusable without the JSX.

useReducer replaces useState when state transitions are complex or when multiple pieces of state always update together. A reducer centralizes the logic and makes every transition explicit and testable.

Walkthrough.

The PoC has three tabs, each isolating one concept.

Tab 1, Stale closures.

Two counters, both increment via and both run setInterval to log what they see.

Buggy counter: useEffect is given. The interval callback closes over at mount time. Click several times and watch the log: it always says no matter how high the displayed count climbs. The displayed value is correct because setCount works fine; only the interval's reading of count is stale.

Fixed counter: a second useEffect syncs count into a ref on every render. The interval reads countRef.current instead of the closed over count. Because refs are mutable objects that survive renders, countRef.current is always the latest value. The dep array stays safely because nothing inside the interval's callback is a closed over primitive.

Tab 2, Derived vs stored state.

An items array and a text input. Add items with Enter or the Add button; remove the first item.

The stored count (red panel) is a useState initialized to 3 and incremented on Add. But the "Remove first" button only removes from the array, it "forgets" to decrement the count. The two pieces of state drift immediately. This is a realistic bug: it's easy to update state in the happy path and miss it in edge paths.

The derived count (green panel) is just items.length, not stored anywhere, computed on every render. It's impossible to forget because there's nothing to maintain.

Tab 3, Custom hooks.

wraps useState with a stable toggle callback built from useCallback. The stability matters: if toggle were a plain arrow function declared in render, it would be a new function object every render, breaking React.memo children that receive it as a prop.

uses useReducer to drive three states, loading, data, error, atomically. A plain multi useState version risks showing stale data while the loading flag is also true. The reducer makes every transition explicit. The effect also creates an AbortController and cancels the request on cleanup (when the URL changes or the component unmounts), preventing a response from a superseded request from clobbering the current one. Switch between post IDs quickly: the previous fetch is cancelled, never lands.

Tools.
React, useState, useEffect, useReducer, useCallback, useRef are the primitives this PoC is built on; reach for them in exactly this hierarchy before adding libraries.
useReducer, prefer over multiple useStates when state transitions have more than one branch or when several fields always change together.
useCallback / useMemo, stabilize function and object references so memoized children don't re render unnecessarily; the dep array rules are identical to useEffect.
React DevTools (browser extension), shows the component tree, each component's current state/props, and whether hooks have the values you expect; use it when a component behaves as if it's reading stale data.
React DevTools becomes Profiler panel, record an interaction to see which components re rendered, how long each took, and why (what prop/state changed); essential for diagnosing unnecessary renders caused by unstable references.
Chrome DevTools becomes Sources becomes breakpoints, step into an effect callback and inspect closure variables directly; use when the log based approach isn't enough to pinpoint exactly which snapshot is captured., the rule statically detects missing dependency array entries; this is the compiler level enforcement of the rules of hooks and catches stale closures before they reach production.
AbortController, the Web Platform primitive for cancelling fetch; always pair it with async effects that fire off network requests so that navigating away or changing params doesn't deliver stale responses.


Part 11. Effects And The Lifecycle.

Effects and Synchronizing with the Outside World.
Synchronization, not lifecycle: an effect is how React reaches out and touches the world beyond its own render tree, and cleans up when it's done.

Tier: Novice Lesson handle: Wire the to do app to a fake API: load items on mount, show a loading state, and cancel/ignore a stale request when dependencies change, proving your cleanup function prevents a race condition you can demonstrate.

Intuition.

Imagine you manage a digital scoreboard for a sports stadium. Your job is simple: whatever the official scoreboard says, the big screen must match it. You don't invent scores; you synchronize with an external source.

That is exactly what useEffect does.

React's job is to produce a description of the UI from the current state and props. Everything inside a component body, including state updates and JSX, belongs to that pure description phase. But your app also needs to reach outside: fetch data from a server, subscribe to a WebSocket, start a timer, focus a DOM input, tell a third party mapping library where to pan the camera. None of those things are descriptions. They are interactions with systems that live outside React's control.

useEffect is the designated door between React's pure render world and the messy real world outside.

Here is the core mental model, stated plainly:
An effect says: "After React has updated the DOM to match the current state, run this code to synchronize the outside world."

Two corollaries follow immediately:
Effects run after the render is committed to the screen, not during it.
Every effect should know how to undo itself, to return the outside world to a neutral state, so that the next render can synchronize from scratch if it needs to.

If you ever find yourself writing an effect that doesn't touch anything outside React (no fetch, no subscription, no DOM ref, no timer), that is almost always a sign the code belongs somewhere else. We will drill into that in L06.

What's Actually Happening.

The render then effect cycle.

When a component renders, React does three things in order:
Calls the component function, producing a new description of the UI (JSX).
Compares the new description to the previous one (reconciliation, covered in depth in L07).
Commits any DOM changes. Only after this does React fire effects.

Effects fire only after the DOM commit, never during render.

This order matters. If an effect modifies state, triggering a re render, the user sees the first render's DOM briefly before the re render. That is intentional for non urgent synchronization (use useLayoutEffect only if you need DOM measurements before paint; that is a narrow, advanced case).

The dependency array.

useEffect takes two arguments: a setup function, and an optional dependency array.

The dependency array controls when the effect re runs:

React compares each dependency using Object.is (essentially ). If every value in the array is the same as the previous render, the effect is skipped. If any value changed, the previous effect's cleanup runs first, then the new setup runs.

This comparison then run cycle is the key mechanism. It is not a "lifecycle." It is a reactive subscription to a set of values.

The cleanup function.

The setup function can return a cleanup function. React calls that cleanup:
Before running the effect again (because a dependency changed).
When the component unmounts.

If there is no cleanup to do (rare for real effects), you can omit the return value.

Why Strict Mode runs effects twice.

In development, when your app is wrapped in, React intentionally mounts every component twice in rapid succession:
Mount becomes run setup
Unmount becomes run cleanup
Mount again becomes run setup

The double invoke is development only, designed to surface missing or broken cleanup immediately.

This deliberate double invoke is a stress test. React 18 introduced it to prepare for future features (like the "Offscreen" API) that will legitimately mount and unmount components without the user seeing a flash. If your effect doesn't clean up properly, the double invoke will expose it immediately in development, before it becomes a subtle production bug.

The rule of thumb from the React team: the user should be unable to tell whether setup ran once or ran through a setup becomes cleanup becomes setup cycle. If your effect leaves observable side effects after that sequence that differ from a single run, your cleanup is incomplete.

In production, effects run exactly once per dependency change. The double invoke is development only.

The AbortController pattern for data fetching.

Fetching inside an effect is the most common use case and also the most common source of race conditions. Here is the scenario:
The user types "re" into a search box.
An effect fires and starts a fetch for.
The user quickly types "react".
A new effect fires and starts a fetch for.
The response arrives first (network is nondeterministic).
Then the response arrives, stale, slow, wrong, and overwrites the correct result.

Without cancellation, the slower earlier request can win the race and clobber the correct result.

This is a classic race condition. The fix: use AbortController to cancel the previous fetch in the cleanup function.

When the dependency query changes, React calls the cleanup, which cancels the in flight request. The AbortError is caught and silently ignored. The new effect then fires a fresh request with the updated query. The stale response never reaches setItems.

The Workflow (copy this).

Here is the step by step process for wiring any external system to a React component with useEffect.

1. Identify what you're synchronizing with.
Name the external system explicitly before writing any code. "I'm synchronizing with the endpoint, reading items when the component mounts."

2. Write the setup function.
Start with just the synchronization code, the fetch, the subscription, the timer. Don't worry about cleanup yet.

3. Identify what cleanup is needed.
Ask: "If this effect runs and then immediately has to run again, what would be broken?" A fetch in flight? A timer still ticking? A subscription still emitting? Each of those needs a cleanup.

4. Add the cleanup return.
Return the undo function. For fetches, return. For subscriptions, return. For timers, return.

5. Fill in the dependency array.
List every reactive value the effect reads: props, state, context values, variables derived from them. If you need the ESLint rule (and you should have it enabled), it will catch omissions.

6. Handle loading and error states in component state.
Add loading and error fields to your state so the UI can reflect what the effect is doing.

7. Test cleanup manually.
In development with Strict Mode, watch the network panel. You should see two requests fired and one immediately cancelled. If both complete and write to state, your cleanup is missing.

Produce the Artifact.

Here is the full to do app wired to a fake API. It demonstrates:
Loading state while the fetch is in flight
A simulated fetchTodos function with a configurable artificial delay
AbortController cleanup to prevent the race condition
A "filter" selector that changes a dependency and triggers a fresh fetch, making the race condition demonstrable and the cleanup verifiable

How to run this:

Open the browser, open the Network tab filtered to Fetch/XHR. Click between filter buttons quickly. In Strict Mode you will see the initial double mount: two "fetch" calls, the first immediately cancelled. When you rapidly switch filters, the same pattern: the slow request is cancelled, only the fast correct one completes.

Pitfalls.
Omitting the dependency array entirely.

Fix: Always include the dependency array. If you genuinely need to run after every render (rare), omit it consciously and document why.
Lying to the dependency array.

When userId changes, the effect does not re run, so you are showing old data. The ESLint rule exists precisely to catch this. Do not disable it; fix the effect.

Fix: Add all reactive values to the array. If an effect runs too often as a result, that is a design smell: the value may not need to be reactive, or you may need useCallback/useMemo to stabilize it.
Not handling AbortError in the catch.

When is called, the fetch rejects with a DOMException whose name is. If you do not check for this, you will show a spurious error to the user every time the filter changes.

Fix:
Setting state in cleanup after unmount (old pattern confusion).

In class components, people checked isMounted before calling setState. In hooks based React, the AbortController pattern makes this unnecessary: if you abort the request in cleanup, the callback is never reached and no state is set. No isMounted flag needed.
Treating useEffect as componentDidMount.

Beginners often write:

This works, but the framing is wrong. componentDidMount is a lifecycle event. useEffect with is a synchronization with zero dependencies, it happens to run once because nothing can change to re trigger it. The framing matters when Strict Mode surprises you with a double run, or when a future refactor adds a dependency.
Async setup functions.

React expects the setup function to return either undefined or a cleanup function, not a Promise. An async function always returns a Promise.

Fix: Define the async work inside the effect and call it immediately:
Missing cleanup for timers and subscriptions.

Fix:

Terms Used.

Effect
Code that synchronizes a component with something outside React's render tree: network, subscriptions, DOM APIs, timers, third party libraries.

Setup function
The function passed as the first argument to useEffect. It runs after React commits the render to the DOM.

Cleanup function
The optional function returned from the setup function. React calls it before re running the effect and on unmount. Its job is to undo whatever the setup did.

Dependency array
The optional second argument to useEffect. An array of reactive values the effect reads. React uses Object.is comparison to decide whether to re run the effect.

Mount / Unmount
Mount: the component appears in the tree for the first time. Unmount: it is removed. Effects with run once on mount and clean up on unmount.

Strict Mode
is a wrapper that enables development only checks. In React 18+, it deliberately mounts, unmounts, and remounts components to verify that effects clean up correctly. No production impact.

AbortController / AbortSignal
A browser API that lets you cancel asynchronous operations (like fetch) in a coordinated way. Pass controller.signal to fetch, then call in the cleanup function to cancel the in flight request.

AbortError
The DOMException thrown when an aborted fetch rejects. Its name property is. Always check for this in your handler to distinguish intentional cancellation from real errors.

Race condition
A bug where the outcome depends on the unpredictable ordering of asynchronous events. In data fetching: a slow earlier request overwrites the result of a fast later request because the slow one arrives last.

Object.is comparison
The equality algorithm React uses when comparing dependencies. Behaves like except that is true and is false. Practically: primitive values compare by value; objects and arrays compare by reference.

Going Deeper.

Practice first: Extend the to do app with a debounced search input. Add a text field; update a query state variable on every keystroke. Wire an effect to fetch against that query. Watch what happens in the network tab without debouncing (a request per keystroke). Now add a setTimeout in the effect and a clearTimeout in the cleanup, that is debounce, implemented as a cleanup pattern.

Read next: The official React docs page "Synchronizing with Effects" (react.dev) walks through several case studies and explicitly frames effects as synchronization, not lifecycle. Follow it with "You Might Not Need an Effect", the document that this curriculum turns into L06.

Concept to sit with: Every value an effect reads is either in the dependency array or is stable (a setter from useState, a ref). If you find yourself wanting to break that rule, "I need to read userId but I don't want to re run when it changes", that is almost always a sign of a design problem. The dependency array is not a throttle; it is a declaration of truth.

Bridge to L05, The Hooks Toolkit: Now that you have seen two hooks in depth (useState from L03, useEffect here), you are ready to survey the whole family. L05 maps every standard hook to the class of problem it solves and gives you the decision tree for choosing among them, anchored by the insight that makes the Rules of Hooks non negotiable: hooks are identified by their call order, not by a name or key.


Part 12. Memoization System.

Memoization as a system.
React re renders a component whenever its parent re renders, unless you opt out with React.memo, and only if every prop passes a referential equality check, which requires useMemo and useCallback to make objects and functions stable.

Intuition.

Imagine a whiteboard covered in sticky notes. Every time the meeting facilitator coughs (the parent re renders), an assistant erases the whole board and rewrites every note from scratch, even the ones that didn't change. That's React by default.

React.memo is a bouncer at the door: "I'll only let you rewrite a note if the content actually changed." But the bouncer checks identity, not value, he remembers the physical sticky note, not the words on it. If you hand him a brand new sticky with the same words written on it, he still lets the rewrite through. That's the referential identity trap: written twice in JavaScript produces two different objects that are each other, even though they look identical.

useCallback and useMemo are laminating machines: they keep handing back the same sticky note (same reference in memory) as long as the inputs haven't changed, so the bouncer correctly waves it through.

What's actually happening.

Re render causality. React re renders a component when its parent renders, its own state changes, or its context value changes. Without React.memo, a parent re render always cascades down.

React.memo. Wraps a component so React skips rendering it if the new props are shallowly equal to the previous props. "Shallowly equal" means each prop passes Object.is, which for objects and functions compares references, not deep values.

Referential identity. Every render call produces new object and function literals:

Even if the behavior is identical, so React.memo sees a prop "change" and re renders.

useCallback. Memoises a function across renders: returns the same function reference until the dependency array changes.

useMemo. Memoises a computed value: re runs the factory only when dependencies change, otherwise returns the cached result.

The triangle. The three APIs form a system: React.memo on the component, useCallback on function props, useMemo on derived data. Each is useless without the other two, memo with an unstable callback prop is no memo at all.

When to reach for them. These are escape hatches, not defaults. Use them when profiling shows unnecessary re renders causing visible slowness. Premature memoization adds complexity and can even hurt performance (extra equality checks on every render).

Walkthrough.

The PoC puts four components side by side, each with a render count badge that flashes red on re render:

"Bump unrelated state" increments a counter that none of the children use. Watch the render badges:
ExpensiveList and TotalDisplay re render every time, they have no protection.
MemoExpensiveList skips, its props didn't change (when useCallback is ON).
MemoTotalDisplay also runs its component function, but useMemo returns the cached total without re running reduce.

"Change multiplier", now MemoTotalDisplay actually needs to recompute. Its memo dependency changed, so reduce runs. MemoExpensiveList still skips because formatItem didn't change.

"useCallback OFF", toggle this and bump unrelated state again. MemoExpensiveList now re renders on every bump even though the behavior of formatItem is identical. The explainer bar tells you why: each render creates a new function object, so React.memo's equality check always fails. Toggle it back ON and it stops re rendering.

The log panel records each re render so you can count them across multiple interactions and compare the accumulation between the memoised and un memoised variants.

Edge cases to observe:
Memoisation is a hint, not a guarantee, React may re render a memoised component anyway (e.g., during concurrent mode pre rendering). Never rely on memo for correctness, only for performance.
Adding an unnecessary dependency to useCallback or useMemo breaks the cache, the reference changes on every render just as if you had no hook at all.
useMemo in MemoTotalDisplay doesn't prevent the component from running, it only prevents the expensive computation inside from re running. The component still renders, but the memo skips the reduce.

Tools.
React DevTools becomes Profiler tab, record a session and see exactly which components re rendered, how long each took, and why (props/state/hooks change). This is the ground truth for memoization decisions.
React DevTools becomes Components tab becomes "Highlight updates when components render", toggle this in the settings gear; components flash on every re render in the live page without needing a profile.
React.memo, wraps a component; use when the component renders often and receives the same props from a frequently updating parent.
useMemo, caches a computed value; use when the computation is expensive and the inputs change less often than the parent renders.
useCallback, caches a function reference; use when the function is passed as a prop to a memoised child or used as a dependency of another hook.
(npm), monkey patches React to log to the console whenever a component re renders with equal props; useful for hunting down missed memoization without touching every component.
Chrome DevTools becomes Performance panel, record long interactions to see React's scheduler tasks, find long tasks, and measure before/after memoization improvements in real user scenarios.
console.count / useRef render counters, the simplest way to add a re render count to any component during debugging; this PoC uses useRef counters for exactly this purpose.


Part 13. Hooks Deeply And The Rules.

The Hooks Toolkit and the Rules of Hooks.
Decision framework, not API list: every hook exists to solve one specific class of problem, knowing which class you are in is the skill.

Tier: Intermediate Lesson handle: Rewrite the to do app's state with useReducer (actions: add / toggle / delete / clear), add a useRef to auto focus the input on mount, and articulate exactly why a hook inside an if statement breaks React.

Intuition.

Picture a cloakroom attendant at a theatre. Every night, before the show, each guest hands in a coat. The attendant has no name tags, she simply notes ticket 1, ticket 2, ticket 3 in the order guests arrive and hangs the coats on numbered hooks. When the show ends, she returns each coat by ticket number, not by the guest's name.

This is exactly how React tracks your hooks. React does not know that hook number three is called useReducer or that hook number five is called useRef. It knows only that on hook slot 3 it stored a reducer, and on slot 5 it stored a ref object. As long as every render calls the same hooks in the same order, the mapping is stable and everything works perfectly.

Now imagine a guest tries to skip the cloakroom on cold nights but use it on warm nights. The attendant still writes down ticket numbers sequentially. On a warm night she writes tickets 1, 5. On a cold night that guest skips, so she writes only tickets 1, 4, but the coats in slots 4 and 5 now belong to different guests than they did before. Every coat from slot 4 onward gets returned to the wrong person.

That is what happens when you put a hook inside an if statement: every hook after the conditional one gets misaligned. React returns the wrong piece of state to the wrong hook call. The bug may not surface immediately; it surfaces as mysterious, impossible to reproduce corruption of unrelated state.

Skipping a hook doesn't remove a cell, it shifts every cell after it to the wrong slot.

The Rules of Hooks are not arbitrary style guidelines. They are the logical consequence of how hooks work internally.

What's actually happening.

The hook linked list.

React maintains an internal data structure, a linked list of "hook cells", attached to each component fiber. On the very first render, React creates the list in the order that hooks are called:

On every subsequent render, React walks this list from the top, matching each hook call to the next cell in sequence. It does not use hook names. It does not use variable names. Position is identity.

useState is useReducer with a default reducer.

This is not a metaphor, it is literally true in the React source. is implemented as, where basicStateReducer is:

That is why works, you are literally dispatching a function as the action and the built in reducer handles it. Once you understand this, useReducer stops feeling like a "different" thing. It is just useState with a reducer you choose instead of the default one.

useRef, a box that lives outside the render cycle.

creates on the first render and returns the same object on every subsequent render. React has no awareness of mutations to. When you write, nothing tells React to re render. This is the defining characteristic: refs are escape hatches to mutable world that React does not track.

There are two legitimate uses:
Holding a DOM node. Pass ref to a JSX element's ref prop; React will set ref.current to the DOM node after mount and to null before unmount.
Holding any mutable value you want to survive re renders without causing them, interval IDs, previous prop values, animation frame handles, etc.

useContext, reading a channel.

subscribes the component to the nearest above it in the tree. When the provider's value reference changes, every component that called re renders. The key word is reference, if you pass a new object literal on every parent render, every consumer re renders even if the logical data is unchanged.

useContext is purely a read mechanism. It does not replace state; it distributes state. You still need useState or useReducer somewhere to own and update the value.

A new object literal on every render forces every consumer to re render, even if the logical data is unchanged.

useMemo and useCallback, referential stability.

JavaScript's compares objects and functions by reference, not by value. is false. This matters because React uses everywhere it compares dependencies, in useEffect dependency arrays, in React.memo prop checks, and inside other hooks' dependency arrays.

runs fn on the first render, stores the result, and on subsequent renders returns the cached result unless one of the deps values changed. Use it when:
A computation is genuinely expensive (sorting/filtering large arrays, heavy math)
You need a stable object/array reference as a dependency in another hook

is, it caches the function itself rather than the function's return value. Use it when:
Passing a callback to a React.memo wrapped child (to prevent that child from re rendering because the callback reference changed)
Including a callback in a useEffect dependency array

Critical caveat: The React Compiler (stable since October 2025, v1.0) automatically inserts memoization at build time by analyzing data flow and mutability. If your project runs the compiler, you rarely need to write useMemo or useCallback by hand, the compiler does it more precisely than human intuition. Check whether your project has the compiler enabled before reaching for these hooks manually.

The two Rules of Hooks.

Rule 1: Only call hooks at the top level. Never inside if, for, while, nested functions, or after an early return. They must execute unconditionally on every render call.

Rule 2: Only call hooks from React functions. That means function components and custom hooks. Never from plain utility functions, class component methods, or event handlers defined outside React.

The package (included in most React toolchains) enforces both rules statically and will catch violations before they reach the browser.

The workflow (copy this).

Use this decision tree whenever you reach for a hook:

Same decision tree as above, as a picture rather than indented text.

When to pick useReducer over useState:
State has more than two or three related sub values that always change together
The next state depends on the previous state in non trivial ways
You want to move update logic out of the component body for testing or clarity
Multiple actions can mutate the same slice of state

Produce the artifact.

Rewrite the to do app from Lesson 3 (which used useState for the list) to use useReducer, and add a useRef to auto focus the input field on mount.

Step 1, Define your state shape and action types.

Step 2, Write the reducer (pure function, no side effects).

Notice: every case returns a new state object. The reducer never mutates state directly. This is the same immutability discipline from useState, it just lives in one place now.

Step 3, Wire useReducer and useRef into the component.

Step 4, Articulate what just happened.

Write the answers to these questions in a comment at the top of the file:
How many hook cells does React create for TodoApp? In what order?
What would happen if the useEffect that calls focus were wrapped in?
Why does dispatching when no todo has produce no visible change, but still triggers a re render?

(Answer to number 3: todoReducer returns a new todos array via regardless, the reference changes, so React re renders. A more optimized reducer would check whether anything actually changed before allocating a new array. This is the kind of micro optimization the React Compiler handles automatically.)

Step 5, Add a useCallback and observe when it matters.

Then wrap a hypothetical child with React.memo and observe (via React DevTools "why did this render?") that it no longer re renders because of handleAdd. If you have the React Compiler enabled, skip this step, the compiler makes it unnecessary.

Pitfalls.
Mutating state inside the reducer.

React uses Object.is (a strict reference check) to decide whether state changed. If you return the same object you mutated, React sees no change and skips the re render.
Reading ref.current during render.

ref.current is null until React has committed the DOM. Reads during render are either null (first render) or stale (subsequent renders, before paint). Read refs only inside effects, event handlers, or other post render callbacks.
A hook inside a condition.
Creating a new context value object on every render.

This is one of the few places where useMemo pays for itself consistently, because the cost of unnecessary context re renders often outweighs the memoization overhead.
Over memoizing with useMemo / useCallback.

useMemo and useCallback have overhead: React stores the previous arguments, runs a comparison on every render, and maintains the cached value. For cheap computations or non memoized children, you pay the cost without getting the benefit. Profile first; memoize second.
Forgetting that dispatch is always stable.

React guarantees that the dispatch function returned by useReducer (and the setState function from useState) has a stable identity, it is the same function reference across every render. You do not need to include it in dependency arrays, though ESLint's exhaustive deps rule may warn you if you do not. The warning is safe to suppress in this case or you can just include it harmlessly.

Terms used.

Hook cell, an internal record in React's linked list that stores the memoized state and metadata for one hook call. Cells are identified by their position, not their name.

Linked list, the data structure React uses to store all hook state for a component. It is walked in order on every render, making call order identity.

Reducer, a pure function that centralizes state transition logic. Must not mutate its arguments and must always return a new state value.

Action, a plain object (by strong convention) with a type field describing what happened. May carry additional payload fields. Example.

Dispatch, the function returned by useReducer that you call with an action to trigger a state transition. React guarantees its reference identity is stable across renders.

Ref, the object returned by useRef. Mutations to do not schedule a re render. Useful for DOM nodes and any mutable value React should not track.

Referential equality, JavaScript's applied to objects and functions compares memory address, not contents. Two separately created objects are never equal even if they have identical keys and values.

useMemo, caches the result of a function call across renders, recomputing only when dependencies change.

useCallback, caches a function reference across renders, returning the same function object when dependencies have not changed. Equivalent to.

useContext, subscribes a component to the nearest matching Context.Provider and re renders whenever the provider's value reference changes.

Rules of Hooks, two constraints enforced by convention and by ESLint: (1) call hooks only at the top level of a React function; (2) call hooks only from React function components or custom hooks.

React Compiler, a build time Babel plugin (stable v1.0, October 2025) that analyzes React code and automatically inserts useMemo/useCallback equivalent optimizations wherever they are beneficial, reducing the need for manual memoization.

Object.is, the equality algorithm React uses for state comparison. Like for most values but handles edge cases like (true) and (false) differently.

Going deeper.

You now have a complete mental model of the hook family: what each hook tracks, why call order is non negotiable, and how to choose the right tool for each class of problem.

The natural next question is: I understand hooks, but am I over using them? The hardest won intermediate skill is realizing that most useEffect calls can be eliminated entirely by computing during render or moving logic into event handlers. That is the subject of Lesson 6: When NOT to Use an Effect, the rung that separates intermediate from advanced React.

Sources consulted for factual grounding: react.dev/reference/react/useReducer, react.dev/reference/react/useRef, react.dev/reference/rules, react.dev/blog/2025/10/07/react compiler 1


Part 14. Server State Tanstack Query.

Server state & TanStack Query.
There are two completely different kinds of state in a React app, the kind that lives on a server and needs to be fetched, and the kind that lives only in the browser, and conflating them is the root of most async data bugs.

Intuition.

Imagine a whiteboard on the wall (the server) and a sticky note on your desk (your local UI state). You can scribble on the sticky note the moment you decide something, it's instant. But the whiteboard is authoritative; anyone else in the room can change it while you're not looking. Every time you glance at it, you might see something new.

Most apps have both. Your cart count is on the whiteboard. The text you're currently typing is on the sticky note. The sticky note has no loading state, no staleness, no conflicts. The whiteboard does, and that's where most state management libraries fail: they treat the whiteboard like a sticky note.

TanStack Query is purpose built for the whiteboard. It keeps a cache keyed by queryKey, tracks whether the data is fresh or stale, automatically re fetches in the background, and gives every mutation a structured rollback path when the server says no.

What's actually happening.

Server state vs client state.

Use TanStack Query (or SWR) for server state. Use useState/useReducer/Zustand for client state. Mixing them, storing fetched data in useState, forces you to manually solve caching, deduplication, background refresh, and race conditions that TanStack Query already handles.

The cache.

TanStack Query maintains a shared in memory cache keyed by queryKey (a serializable array). Every component that calls reads the same cached data, no prop drilling, no context boilerplate.

staleTime (default: 0) controls how long data counts as fresh. While fresh, no refetch happens even if you mount a new subscriber. Once stale, the next mount, window focus, or invalidateQueries triggers a background refetch; the old data stays visible until the new data arrives.

gcTime (default: 5 min) controls when a cache entry is garbage collected after all its subscribers unmount. Data is removed from memory only after this delay, so navigating back reuses the cache rather than showing a loading spinner.

Optimistic updates, the pattern in three moves.
onMutate, before the request fires:
Call cancelQueries so an in flight refetch won't overwrite you.
Snapshot the current cache.
Inject the optimistic item.
Return, TanStack Query passes this to onError.
onError, if the request fails:
Restore the snapshot.
The UI snaps back to what was there before. No flicker, no stale update.
onSettled, always (success or failure):
Call to trigger a real refetch, reconciling any server side side effects you can't predict locally.

This pattern is safe because setQueryData is synchronous, the cache update and the React re render happen before the network round trip, giving the user instant feedback.

Mutation lifecycle hooks summary.

Walkthrough.

The demo is a todo list backed by a fake server with configurable 500, 800ms latency.

Fetching, loads the list. The status bar shows whether the cache is fresh or stale and whether a background refetch is running. Click refetch to manually invalidate and trigger one.

Adding, type a todo and press Add (or Enter). The item appears instantly in the list with a purple "optimistic" label and 60% opacity. That's the onMutate handler writing to the cache before the server responds. When the server confirms, the label disappears and the cache is invalidated, the real server list replaces the optimistic one.

Toggling, click the circle icon. The checkbox flips immediately (optimistic). The server is called; on success the cache refreshes.

Deleting, click the trash icon. The row slides out immediately (optimistic). On success the cache refreshes.

Simulating failure, click fail next, then perform any mutation. Watch the Event log on the right, the UI updates immediately., the server rejected the request; the snapshot is restored.

The todo you thought you added or deleted reappears or disappears, exactly as if you'd never touched it.

Event log, every lifecycle hook fires a timestamped entry so you can see the exact order: optimistic update becomes server response becomes invalidation becomes refetch.

staleTime, set to 5 seconds in this demo. Click refetch, then immediately click it again, the second click does nothing because the data is still fresh. Wait 5 seconds and click again; the refetch fires.

Tools.
TanStack Query useQuery, subscribes a component to a cache key; handles loading/error states, deduplication, background refresh. Use whenever you fetch server data in React.
TanStack Query useMutation, wraps an async write operation with onMutate/onError/onSuccess/onSettled lifecycle hooks. Use for any create/update/delete call that needs optimistic UI or structured error handling.
queryClient.setQueryData, writes directly to the cache without a network call; the synchronous primitive that makes optimistic updates instant.
queryClient.cancelQueries, aborts any in flight query for a key, preventing a late server response from overwriting an optimistic update.
queryClient.invalidateQueries, marks a cache entry stale and triggers a background refetch; call in onSettled to reconcile real server state after every mutation.
TanStack Query Devtools, a browser panel showing every cache key, its state (fresh/stale/fetching), data, and observer count. Open it when data feels out of sync or refetches seem to happen too often.
React DevTools becomes Profiler, record renders to confirm that optimistic updates cause only one re render (the setQueryData call) and that the subsequent invalidation re render is minimal.
Chrome DevTools becomes Network tab, verify that cancelQueries actually aborts the in flight XHR/fetch before your mutation fires, and that onSettled triggers the reconciliation refetch exactly once.
SWR (swr), the lighter weight alternative from Vercel with the same stale while revalidate semantics and a similar mutation API; choose it for projects that want a smaller bundle or tighter Next.js integration.


Part 15. When Not To Use Effects.

When NOT to Use an Effect.
Effects are an escape hatch, not a general purpose tool: the moment you reach for useEffect, ask whether React can do the job for you during render or inside an event handler instead.

Tier: Intermediate Lesson handle: Audit the to do app (and a deliberately over effected example) and delete every unnecessary effect, converting derived state to render time computation and moving event logic out of effects, until only true external synchronization effects remain. You can justify each survivor.

Intuition.

Imagine you hire a plumber to fix a leaky pipe. The plumber shows up, fixes the pipe, and then, because they have time, rewires your doorbell, repaints the hallway, and reorganises the kitchen. The job is technically done, but you now have three extra things that can go wrong, and you have no idea what state your kitchen is in.

useEffect is that plumber. It will do what you ask, but React beginners chronically over hire it. They reach for useEffect any time they want code to "run after something changes," not because there is a genuine external system to synchronise with, but because the pattern feels familiar and it appears to work.

The real rule, straight from the React team, is:
Effects are for synchronising with things outside React. If there is no external system involved, you probably do not need an effect.

"Outside React" means: browser APIs like document.title, WebSockets, setTimeout, third party widgets, analytics SDKs. It does not mean: another piece of state, a derived value, a transformation of props, or something the user just clicked.

When you use an effect where you don't need one, you pay a predictable set of costs:
An extra render. The effect runs after the browser has already painted. Setting state inside it causes a second render, making the UI visibly flicker or showing a stale intermediate state.
Stale closure bugs. The dependency array is a contract you can violate accidentally.
Logic that is harder to trace. An event handler is easy to find, it lives next to its button. An effect that reacts to a state change triggered by an event triggered by a click is three steps removed from what actually happened.

The rest of this lesson is a catalogue of the most common "wrong uses" and the right replacement for each.

What's Actually Happening.

The lifecycle of a render.

When React calls your component function, it runs top to bottom and returns JSX. Everything that happens in that function body, including plain variable declarations, inline computations, and calls to useMemo, runs synchronously as part of the render. The result is a description of the UI.

Effects run after the description has been handed to the browser for painting. They are a deliberate trapdoor out of the reactive world, used specifically when you need to reach beyond React's control.

This timing is crucial. If the value you need is derivable from props or state, you can compute it during render, before paint, without an extra round trip, and React will use the freshest value on every render automatically. Putting that computation in an effect defers it until after paint and introduces a lifecycle gap where the value is wrong.

The effect driven path always shows a stale value first; render time computation skips this gap entirely.

React's rendering contract.

React guarantees that if the same props and state go in, the same UI comes out. Derived values computed during render participate in this guarantee automatically. Derived values stored in effect driven state break it, the state variable starts at whatever initial value you gave it, and is only corrected later, after the effect fires.

The external system test.

Before writing any useEffect, apply this test:
"If I removed this effect, would my component lose the ability to stay in sync with something that lives outside React's component tree?"

If the answer is no, you probably do not need the effect.

The external system test in one picture: no external system, no effect.

The Workflow (copy this).

Use this six step audit whenever you review or write a component:
List every useEffect in the component. Write them out.
For each effect, ask: what triggers it? (Read the dependency array.)
For each effect, ask: what does it do?
Apply the external system test. Does the work involve a browser API, a WebSocket, a third party library, a timer, or a network request? If yes, the effect may be legitimate. If no, proceed to step 5.
Classify the effect using the patterns below (derived state, event only, prop reset, chain). Apply the corresponding fix.
Delete the effect and verify that the component still produces the same visible output. If it does, the effect was unnecessary.

Produce the Artifact.

Below is a deliberately over effected to do app. Work through it and delete every unnecessary effect. The annotated solution follows.

Starting point, over effected version.

Audit, classify each effect.

Cleaned up version.

Five effects became one. The component renders faster, has no stale value windows, and the logic is easier to trace.

Pattern Deep Dives.

Pattern 1, Derived State.

Wrong

Right

fullName depends entirely on firstName and lastName, which are already in React's world. Any time either changes, React re runs the component function, and fullName is automatically fresh. The effect was just making the same computation one render later, with a stale intermediate value visible in between.

If the computation is expensive, reach for useMemo:

useMemo is still render time computation, it just skips re computation when its inputs haven't changed. It is not an effect.

Pattern 2, Copying Props into State.

Wrong

This is a specific flavour of derived state. The effect exists to copy a prop into local state. The result: on first render, name is. After the browser paints, the effect fires and sets name to user.name, causing a second render. The user briefly sees the wrong value.

Right, if you don't need to edit it:

Right, if you need local editable copy, initialise once:

If user can change externally and you need the editable copy to reset, use the key pattern (Pattern 4 below).

Pattern 3, Event Only Logic in Effects.

This is the most insidious pattern because it often "works", but it's only correct by accident.

Wrong

The code works, but only because submitted is always changed by the one user action. The analytics call belongs to the event, not to a state change. Effects that react to state that is only ever changed by one event are secretly event handlers wearing an effect costume.

Right

The distinction matters because effects run in response to renders, not events. If formData changes for an unrelated reason and causes a re render while submitted is true, the analytics event fires spuriously. Move it to the handler where it belongs.

Pattern 4, Resetting State When a Prop Changes (the Key Pattern).

Suppose you have a profile editor. When the user navigates to a different profile, you want to reset the form to the new profile's defaults.

Wrong

This causes the stale state flash again: when profileId changes, the old bio is visible until after paint, then wiped.

Right, use key

When key changes, React unmounts the old component instance and mounts a fresh one. runs again with the correct initial value. No effect needed, no stale intermediate state.

This is the canonical React solution for "reset all state when a controlling identity changes."

Pattern 5, The Effect Chain Trap.

An effect chain is when Effect A sets state S1, which triggers Effect B which sets state S2, which might trigger Effect C, and so on. Each step is an extra render. The chain is fragile, hard to trace, and almost always wrong.

Wrong

Four renders to do what one event handler could do in one.

Ask: what event originally set started? All of this was triggered by that event. Move the logic to the event handler:

Right

The exception: effect chains are legitimate when each effect is independently synchronising with an external system and each step genuinely depends on the result of the previous asynchronous operation (e.g., fetch A, then use the result to fetch B). But that case is rarer than effect chains in the wild suggest.

Pattern 6, Transforming Data Before Rendering.

Wrong

Right

If the transformation is expensive, memoize it with useMemo. But do not push it into an effect, there is no external system here.

The Two Legitimate Effect Survivors.

After the audit, two categories of effects should remain:

1. Synchronising with external systems

The browser's document.title, a WebSocket connection, a setInterval, a third party map widget, a video player's and methods, anything that lives outside React's component tree and needs to stay in step with your component's state.

2. Fetching data

A network request is an interaction with an external system (the server). This is a legitimate use of effects, though in production code, a data fetching library like React Query, SWR, or a framework like Next.js handles this more robustly, because they manage caching, deduplication, and race conditions that a raw useEffect fetch does not.

Note the cancellation flag, this is the minimal race condition guard for a raw fetch effect. This is one reason data fetching libraries are preferred.

Why This Matters for Performance.

Every unnecessary effect adds at least one extra render cycle. In a component with three chained unnecessary effects, you can have four renders for what should be one. Multiply that across a large component tree and you get janky interactions and poor Core Web Vitals scores.

More subtly, every extra state variable driven by an effect is a potential source of inconsistency. Between the moment the driving state changes and the moment the effect fires, the derived state is stale. If the component is used in Concurrent Mode (which all React 18+ apps use), React may render your component multiple times before committing, and each render will see the stale value.

Deriving values during render is not just cleaner, it's the only way to guarantee that every render is self consistent.

Pitfalls.

Pitfall 1, "But the effect works, so it's fine".

It works now, in the happy path, in development. It may silently break in concurrent rendering, during fast prop changes, or when Strict Mode double invokes effects. The absence of an observable bug is not correctness.

Fix: Apply the external system test regardless of whether the effect appears to work.

Pitfall 2, Forgetting to initialise state from props.

After removing "Effect A" (prop to state copy), beginners often leave instead of. The initial state is then wrong on first render.

Fix: Always pass the correct initial value to useState. The initializer is evaluated once, at mount, it does not need an effect.

Pitfall 3, Expensive computation directly in render (the overcorrection).

After learning "compute during render," some developers put a 50ms sort loop directly in the function body and wonder why the app is slow.

Fix: Wrap expensive render time computations in useMemo. This is still derived state, not an effect, just memoized.

Pitfall 4, Confusing "reacting to a render" with "reacting to an event".

An effect runs because the component rendered. An event handler runs because the user did something. If your logic is "when the user does X, also do Y," that logic belongs in the event handler for X, not in an effect watching state set by X.

Fix: Trace the origin. Every effect dependency was set somewhere. If all the relevant state is only ever set in one event, move the effect's logic into that event handler.

Pitfall 5, Using key too aggressively.

The key reset pattern is powerful, but if you put it on a component that has expensive setup (timers, subscriptions, large initialisation), you are paying for a full unmount/remount on every identity change.

Fix: Use key for cheap, purely presentational components. For components with expensive setup, manage the identity reset manually (reset just the fields that need resetting in the event handler).

Pitfall 6, Effect chains that are secretly legitimate.

Not every multi effect sequence is wrong. If Effect A subscribes to a WebSocket and Effect B logs analytics when the WebSocket status changes, those are two independent external system synchronisations. The fact that one's output feeds the other's dependency is incidental.

Fix: Classify each effect independently. The question is always "does this individual effect synchronise with an external system?" not "do these effects form a chain?"

Terms Used.

Derived state, A value that can be computed from existing props or state during render. It should never be stored in a separate useState variable driven by an effect.

External system, Anything outside React's component tree: browser APIs, network, timers, third party widgets, analytics SDKs. Effects are for synchronising with these.

Effect chain, A sequence of useEffect hooks where each one sets state that triggers the next. Almost always a sign that the logic belongs in a single event handler.

Key reset, Using React's key prop to unmount and remount a component with fresh state when a controlling identity changes. The canonical alternative to an effect that calls setState to reset form fields.

Render time computation, Any value derived from props/state computed synchronously inside the component function body, before the return. Always fresh, always consistent, never requires an effect.

Stale intermediate state, The brief period between a render caused by a prop/state change and the subsequent render caused by the effect that "corrects" the derived state variable. The UI shows the wrong value during this window.

useMemo, A hook that memoizes the result of a render time computation, recomputing only when specified dependencies change. Not an effect, it runs during render.

Going Deeper.

The primary source for this lesson is the official React documentation page You Might Not Need an Effect, which catalogs these patterns with full explanations and is the authoritative reference. Read it in full.

Next, study the Separating Events from Effects page, which explores the deeper question of what makes something inherently "reactive" versus inherently "event driven," and introduces useEffectEvent (an experimental API as of the time of writing, check current docs for its status).

Bridge to Lesson 7, The Rendering Model: Now that you know what triggers unnecessary renders (effect driven derived state), you are ready to understand how React decides what to re render at all. Lesson 7 opens the reconciliation black box: how the virtual DOM diff algorithm works, what key really does to component identity, and how the React Compiler is shifting manual memoization to build time, making many useMemo calls unnecessary in the same way this lesson made many effects unnecessary.


Part 16. Suspense Deferred Value.

Suspense & useDeferredValue.
React's concurrent features let you tell the renderer which updates are urgent and which can wait, so the UI stays responsive even when a slow render is in flight.

Intuition.

Imagine a restaurant that takes orders two ways: dine in (urgent, table is watching) and catering orders (non urgent, can fulfill between rushes). The kitchen never pauses the urgent dine in ticket to finish a catering run. It takes the dine in ticket first, and fits the catering work into idle moments.

useDeferredValue works the same way. Your input value is the dine in ticket, urgent, processed immediately. The filtered list is the catering order, React will rerender it when the urgent work is done, not before. The old list stays visible (slightly dimmed) until the new one is ready, instead of freezing the input.

Suspense is a different restaurant metaphor: the waiter brings you bread while your main course is being cooked. The fallback is the bread. React shows it until the async component is ready, then swaps seamlessly.

What's actually happening.

React's concurrent renderer can interrupt and resume render work. That's what makes these APIs possible.

Returns a copy of value that trails the original. React updates the urgent version synchronously (re rendering anything that reads it), then schedules the deferred version at lower priority. If a new urgent update arrives before the deferred render finishes, React throws away the deferred work and starts over with the latest deferred value. The input is never blocked.

Compared to setTimeout: useDeferredValue is cooperative with React's scheduler, it doesn't add arbitrary delay, it just yields to higher priority work. setTimeout adds real wall clock delay and can't be cancelled.

Marks a state update as non urgent. React still runs it synchronously in the same event, but if a more urgent update arrives (another keystroke) before it commits, React can interrupt and restart. useDeferredValue is startTransition for a value you don't control.

Suspense
When a component throws a Promise (via React.lazy, or a data fetching library), React walks up the tree to find the nearest boundary and renders its fallback instead. When the promise resolves, React rerenders the children. Multiple siblings can suspend simultaneously, React coordinates them to avoid a cascade of spinners.

Error boundaries
When a component throws during render (not a Promise, a real error), React looks for the nearest class component that implements getDerivedStateFromError. That component catches the error and returns new state, triggering a fallback render. componentDidCatch is for side effects (logging). Hooks cannot be error boundaries, class components only.

Renders children into domNode instead of the current DOM parent, while keeping them in the React tree. Events bubble through the React tree, not the DOM tree. Context works normally. Use it for modals, tooltips, and dropdowns that need to escape or a stacking context.

Walkthrough.

The demo has four tabs, each isolating one concept.

useDeferredValue tab

There are 2000 items. Each SlowItem burns 0.2ms of CPU on purpose, so rendering 100 filtered items costs around 20ms, enough to feel janky.
Toggle to Sync mode and type quickly. Every keystroke forces a synchronous re render of the full list before the input updates again. The input lags or freezes.
Switch to useDeferredValue mode. The input updates instantly on every keystroke. The list lags behind by at most one render cycle. The state panel shows both the urgent value (what you typed) and the deferred value (what the list is rendering). When they differ, the list dims  and shows "stale", React is working on catching up but the old results are still visible.

The key insight: tells you whether a stale render is in flight. You can use this to show a loading indicator without any async operation.

Suspense tab

Clicking "Reload" remounts the lazy component. React.lazy wraps a dynamic import, here it's faked with a 1.5s setTimeout. While the module resolves, renders the spinner. When the promise resolves, React swaps in the real component. The key prop on forces a remount so you can see the fallback repeatedly.

Error boundary tab

Toggling "throw error" makes BrokenWidget throw during render. The ErrorBoundary class component catches it via getDerivedStateFromError, stores the error in state, and renders the fallback. The rest of the app is completely unaffected, the boundary contains the damage. Clicking "Try again" calls to reset the boundary. The key on automatically resets it when the throw toggle changes.

Portal tab

The button is rendered deep inside the layout. Clicking it renders a modal via. Open DevTools becomes Elements and watch the modal appear as a direct child of, not inside the component hierarchy. Despite the DOM escape, the close button's onClick still fires correctly because React event delegation works on the React tree.

Tools.
React DevTools becomes Profiler, record an interaction and find exactly which components re rendered, how long each took, and whether a deferred render was interrupted. Essential for diagnosing jank.
React DevTools becomes Components, inspect the deferredValue in the hook list; watch it trail the real value while you type.
useDeferredValue, use when you have a value that drives an expensive render but you don't own the state setter (e.g., the value comes from a parent). If you own the setter, prefer startTransition.
startTransition, use when you own the state setter and want to mark a transition as non urgent (e.g., tab switches, page navigation).
React.lazy + Suspense, use for code split route components and data fetching boundaries. Every route boundary should be wrapped in a Suspense fallback.
ErrorBoundary, wrap each major feature section independently so one broken widget can't blank the whole page. Log errors in componentDidCatch to your error tracker.
createPortal, use for modals, tooltips, dropdowns, and any UI that must escape a stacking context or ancestor.
Chrome DevTools becomes Performance panel, record while typing in sync vs deferred mode; compare "Long tasks" (red marks). Sync mode will show 50ms+ tasks; deferred mode will show short urgent tasks followed by a deferred render.
DevTools becomes Performance Monitor, watch "Frames/sec" drop to under 30 in sync mode vs staying at 60 in deferred mode during fast typing.


Part 17. Rendering Reconciliation And Keys.

The Rendering Model: Reconciliation, Keys, and the Compiler.
Inside the black box: React's render cycle, diffing algorithm, and how the Compiler turns manual memoization into a build time default.

Tier: Advanced Lesson handle: Diagnose and fix a list that loses input focus and corrupts state on reorder (a classic index key bug), then use the React DevTools Profiler to identify and eliminate one wasteful re render, explaining whether the Compiler would have handled it for you.

Intuition.

Imagine you are a stage director responsible for resetting a theatre between acts. You have two options. Option A: tear the stage down to bare concrete and rebuild every prop, every light, every costume rack from scratch before the audience files back in. Option B: walk through with the previous act's blueprint in one hand and the next act's blueprint in the other, and only move or swap what actually changed.

React chose option B, and it called this process reconciliation.

Every time something changes, state, props, context, React does not reach into the browser DOM and surgically update a few attributes. It re runs your component functions, producing a fresh description of what the UI should look like. That description is called the virtual DOM (or more precisely, the React element tree). React then compares this new description against the previous one, computes a minimal diff, and issues the minimum number of real DOM operations needed to bring the browser in sync. That comparison and commit dance is reconciliation.

This design gives you a beautiful programming model: write components as pure functions of state, and let React handle the DOM. But it also introduces behaviors that surprise developers who have not looked inside the box:
Why does a parent re rendering make every child re render even if their props did not change?
Why does my text input lose its value when I sort a list?
Why does React.memo sometimes help and sometimes do nothing?
What does the React Compiler actually remove from your plate?

This lesson opens the box.

What's Actually Happening.

The Two Phases: Render and Commit.

React's work happens in two distinct phases, and conflating them causes a lot of confusion.

The render phase is pure computation. React calls your component functions (and re calls them when things change), builds the new element tree, and diffs it against the previous tree. No DOM is touched during this phase. Because the render phase is pure, React can pause, restart, or throw away work in this phase, which is the foundation of concurrent features (covered in L09).

The commit phase is when React actually applies changes to the DOM. It runs effects from useLayoutEffect synchronously after DOM mutations, then schedules useEffect callbacks asynchronously after the browser has painted. The commit phase cannot be interrupted.

This is why the rule "don't produce side effects in the render body" exists: the render phase may run more than once for a single committed output. React 18's Strict Mode intentionally double invokes component functions in development to surface violations of this assumption.

No DOM is touched until the commit phase begins.

Reconciliation: The Diffing Rules.

When React diffs the previous element tree against the new one, it uses a small set of heuristics that trade theoretical completeness for practical speed. Understanding these rules is the key to predicting behavior.

Rule 1: Same type at the same position, update in place.
If the previous tree had at position 0 and the new tree has at position 0, React reuses the existing DOM node and component instance, updating only changed attributes and props. The component's state survives.

Rule 2: Different type at the same position, destroy and recreate.
If the previous tree had at position 0 and the new tree has at position 0, React unmounts (running its cleanup effects), removes its DOM node, and mounts a fresh. All state is lost.

This means swapping for always resets input state, even if you move content around the element. It also explains a subtle gotcha: if you conditionally render a component with an early return, the positions in the tree can shift, triggering unexpected unmounts.

Rule 3: Lists without keys use index based identity.
When React encounters a list of children with no key prop, it identifies each item by its position in the array. Item 0 is item 0, item 1 is item 1. If you insert an item at position 0, everything shifts: React now thinks item 0 changed (because its props differ from the previous item 0), item 1 changed, and so on, even though conceptually you just prepended one element. React updates every row in the DOM, preserving DOM nodes but assigning new data to them. Any uncontrolled state inside those rows (text typed into an, scroll position, animation state) stays attached to the DOM node and is now associated with the wrong data. This is the index key bug.

Rule 4: Keys give items stable identity.
When you supply a key prop, React uses it instead of position to match elements across renders. in the new tree is the same element as in the previous tree, regardless of where it moved in the array. React can now correctly track that Alice's row moved to a new position rather than that "position 3 changed content." The DOM node follows the identity, so uncontrolled state stays with the right item.

Type and key together decide whether React reuses a DOM node or throws it away.

Why Children Re render When Parents Do.

This is the single most common source of "React is slow" complaints, and the mechanism is simple: by default, when a component re renders, every child function is called again.

This is not a bug. It is the definition of re rendering: React calls your function to get a new description of what the UI should look like. The render phase produces descriptions cheaply (it is just JavaScript function calls). The expensive part, DOM operations, is avoided by reconciliation. So re rendering is not the same as repainting.

However, for components that are genuinely expensive to compute, deep trees, heavy calculations, large lists, you want to skip re rendering when the output would be identical. That is where memoization enters.

Bailout Conditions: When React Skips Re rendering.

React will skip calling a component function (bail out) under specific conditions:
React.memo: A higher order component that wraps a function component. If the parent re renders but the wrapped component's props pass a shallow equality check, React skips the render. Shallow equality means each prop must be to its previous value. Because functions and objects are recreated on every parent render, any function or object prop passed directly will cause React.memo to fail its check, you need useCallback and useMemo on those values for memo to actually help.
useMemo: Memoizes the return value of a computation. React calls the factory function only when the dependencies change.
useCallback: Memoizes a function reference. Equivalent to. The primary use is to stabilize callback props so that child components wrapped in React.memo see a stable reference.
useState and useReducer same value bail out: If you call a state setter with a value that is Object.is equal to the current state, React bails out without re rendering (after a brief internal check).

Batching: Multiple State Updates, One Render.

Since React 18, all state updates are automatically batched regardless of where they originate, event handlers, setTimeout, Promise callbacks, native event listeners. Before React 18, only updates inside React synthetic event handlers were batched; updates inside setTimeout or async callbacks triggered a separate render per setState call.

Automatic batching means:

If you ever need to opt out of batching (rare), flushSync from forces a synchronous commit mid batch. This is an escape hatch, not a normal tool.

React.memo and Referential Equality in Practice.

Consider this pattern:

Every time count changes and Parent re renders, handleClick is a new function object. React.memo compares the new onClick prop to the previous one with, sees false, and renders ExpensiveChild anyway. The memo did nothing.

Fix: stabilize the reference with useCallback.

Now ExpensiveChild bails out correctly.

This dance, memo + useCallback + useMemo, is what the React Compiler eliminates.

Keys: Rules and Failure Modes.

The key must be stable. A key derived from the item's content or a database ID is stable. A key generated with or is not, React sees a new key on every render and unmounts/remounts the element, discarding all state. This is far worse than no key at all.

The key must be unique among siblings. Keys do not need to be globally unique, only unique within a sibling list.

Never use array index as a key for lists that can reorder, filter, or prepend. The index as key pattern is sometimes safe (static, append only lists that never reorder), but it is never safer than a real ID. Default to real IDs.

Keys are not props. You cannot read props.key inside a component. If you need the ID inside the component, pass it as a separate prop.

Keys can be used outside of lists. You can put a key on any element to force React to treat a new value as a completely different component instance. This is the "reset trick", when userId changes, React destroys the old Profile and mounts a fresh one, resetting all its state. This is cleaner than a useEffect that resets state in response to a prop.

The React Compiler (v1.0, stable October 2025).

The React Compiler is a build time Babel/SWC plugin that analyzes your component and hook code and automatically inserts memoization, the equivalent of React.memo, useMemo, and useCallback, wherever it would be safe and beneficial. It went stable as v1.0 in October 2025, having been battle tested in production at Meta (including the Meta Quest Store) before the public release.

What it does: The Compiler proves, statically, which values in your component change between renders and which do not. It then emits code that caches those stable values, exactly as if you had manually written useCallback and useMemo throughout. You do not need to annotate your code or change your programming model.

What it does not do: It does not fix genuinely incorrect code. If your component violates the Rules of Hooks, reads mutable refs during render, or mutates state directly, the Compiler will either refuse to optimize that file or produce incorrect output. The Compiler opts specific components out of optimization when it cannot prove safety. You can inspect which components were optimized in the React DevTools.

The Compiler's silence on a component is itself a signal something violates the Rules of React.

Prerequisites: Your code must follow the Rules of React (immutable state, pure render functions, stable hook call order). The Compiler enforces these rules more strictly than the runtime, code that "worked" in production despite violations may fail Compiler analysis.

Setup for common environments (check current docs for exact versions):

For Next.js:

For Vite (as of Vite 8 / @vitejs/plugin react v6, which dropped Babel in favor of oxc):

Install:
Always check the React Compiler docs for the current recommended setup, the integration path changes as Vite and Next.js major versions evolve.

What this means for manual memoization: On Compiler enabled projects, you should stop writing useMemo, useCallback, and React.memo for performance reasons. The Compiler handles it more accurately than humans do (it never forgets a dep, never over memoizes). Reserve those hooks for semantic needs: useCallback when a stable ref is required by an external API, useMemo when you need referential stability for a downstream useEffect dependency.

On projects that have not yet adopted the Compiler, manual memoization remains the tool. The key discipline is: measure first, then memoize. Blind useMemo everywhere adds overhead (dependency comparison cost) and cognitive load without guaranteed benefit.

The Workflow (Copy This).

Part A: Diagnose and Fix the Index Key Bug.
Build the broken list. Create a component that renders a list of items, each with an for a label. Use (or no key). Type something into one of the inputs.
Trigger the bug. Add a "Reverse" button that reverses the array order. Click it with text typed in an input. Observe that the text stays in the same DOM position instead of following the item.
Open React DevTools becomes Components tab. Hover over the list items. Notice that React cannot tell you "this is the Alice component", it just sees "item at index N."
Fix the key. Replace with (or another stable, unique identifier per item). Reverse again. Confirm the input text follows the correct item.
Verify in DevTools. After the fix, React correctly tracks items by identity. The input state stays with the right item through any reorder.

Part B: Profile and Eliminate a Wasteful Re render.
Open React DevTools becomes Profiler tab. Click the record button (circle icon).
Trigger an interaction, click a button, type in an input, anything that causes state to change.
Stop recording. The Profiler shows a flamegraph. Each bar is a component. Width represents render time. Gray means React skipped it (bailed out). Color (yellow becomes red) means it rendered and took longer.
Click a colored bar. The right panel shows "Why did this render?", possible reasons: props changed, state changed, parent rendered, hooks changed.
Identify the wasteful render. Look for a leaf component that rendered because "parent rendered" despite its own props not changing. This is a candidate for memoization.
Apply the fix:
Wrap the component in React.memo.
Stabilize any callback props passed to it with useCallback in the parent.
Stabilize any object props with useMemo in the parent.
Record again. Confirm the component now shows gray (skipped) in the flamegraph.
Ask: would the Compiler have handled this? If the component and its parent follow the Rules of React, yes, the Compiler would have inserted exactly these optimizations automatically. If the Compiler is available for your project, enable it and remove the manual memo/useCallback/useMemo you just added; the Compiler's version is more accurate.

Produce the Artifact.

Artifact 1: The Index Key Bug (Build This).

Exercise: Mount TodoListBuggy. Type "remember to." into the first input. Click Reverse. The text stays at the top. Now mount TodoListFixed and repeat. The text follows its item.

Artifact 2: Memoization Anatomy (Study This).

With the React Compiler enabled: Delete the memo wrap, the useCallback, and the useMemo. The Compiler inserts equivalent optimizations at build time. Watch the Profiler, ExpensiveList still bails out on count increments.

Artifact 3: The Key Reset Trick.

Pitfalls.
Using array index as key for mutable lists.

Symptom: Inputs retain wrong values after sort/filter/reorder. Animations play on the wrong item. State appears to jump between rows.

Fix: Use a stable, unique identifier per item (item.id, a UUID). Index is only safe for append only, never reordered, never filtered lists, and even then, a real ID is safer.
Generating keys with or timestamps.

Symptom: Every render, all items flicker. Inputs lose focus. Animations restart.

Root cause: A new random key means React sees a new element, unmounts the old, and mounts a fresh one, every render.

Fix: Generate the ID once when the data is created (on server, in reducer initial state, etc.), not during render.
Assuming React.memo works without stabilizing prop references.

Symptom: You wrap a component in memo, but the Profiler still shows it rendering on every parent update.

Root cause: An inline object  or inline function  is a new reference on every render. Shallow equality fails.

Fix: Either move the object/function outside the component (if static), or use useMemo/useCallback to stabilize the reference. Alternatively, enable the React Compiler, it handles this automatically.
Memoizing everything preemptively.

Symptom: Every component is wrapped in memo. Every callback has useCallback. Performance is no better and code is harder to read.

Root cause: useMemo and useCallback have overhead (dependency comparison, cache storage). They are only profitable when the avoided work is more expensive than the comparison.

Fix: Profile first. Memoize only what the profiler identifies as a problem. Or enable the React Compiler and remove manual memoization entirely, the Compiler applies it more precisely.
Putting a key on the wrong element to reset state.

Symptom: You want to reset state in a child when a parent prop changes, so you add useEffect to explicitly call setters. This is L06's anti pattern.

Fix: Put a key on the child. When the key changes, React unmounts the old instance and mounts a fresh one. No effect needed.
Expecting the React Compiler to fix incorrect code.

Symptom: You enable the Compiler and see warnings about components being skipped, or behavior changes unexpectedly.

Root cause: The Compiler requires the Rules of React to be followed. Mutating state directly, reading mutable refs during render, or producing side effects in render bodies will cause the Compiler to refuse to optimize those components (or, in some edge cases, produce incorrect output).

Fix: Fix the underlying code violation. The Compiler's refusal is the correct signal that the code was wrong before the Compiler arrived.
Confusing the render phase with the commit phase.

Symptom: You are surprised that console.log in a component body fires twice in development (Strict Mode), or that your "side effect" in the render body runs before the DOM updates.

Fix: Remember: the render phase is pure computation that may run multiple times. Put side effects only in useEffect (after commit) or useLayoutEffect (synchronously after commit, before paint). Never in the render body.

Terms Used.

Render phase, The pure, interruptible phase where React calls component functions and builds the new element tree. No DOM mutations occur here.

Commit phase, The phase where React applies the computed diff to the DOM, runs useLayoutEffect synchronously, then schedules useEffect asynchronously. Cannot be interrupted.

Reconciliation, The process of diffing the previous element tree against the new one to determine the minimum set of DOM operations needed.

Virtual DOM, React's in memory description of the UI (the element tree), as distinct from the actual browser DOM. Reconciliation compares two virtual DOM snapshots.

Key, A special React prop (not accessible as props.key) that gives a list element a stable identity across renders, allowing React to match the correct DOM node regardless of position.

Stable key, A key derived from data that does not change (a database ID, a UUID). Contrast with unstable keys (random numbers, array indices in mutable lists).

Index key bug, The class of bugs that arise from using array index as a key: uncontrolled state attaches to the wrong DOM node after reorder, filter, or insertion.

React.memo, A higher order component that wraps a function component and bails out of re rendering if all props pass a shallow equality check.

Shallow equality, Each value in the new props is to the corresponding value in the previous props. Objects and functions compare by reference, not content.

useCallback, A hook that memoizes a function reference, returning the same function object between renders as long as dependencies are unchanged. Primarily used to stabilize callbacks passed to memo wrapped children.

useMemo, A hook that memoizes a computed value, re running the factory only when dependencies change. Used to avoid expensive recalculations and to stabilize object references.

Bailout, React's term for skipping the render of a component because it can prove the output would be the same (via React.memo, same value state, etc.).

Batching, React's behavior of grouping multiple state updates triggered close together into a single re render. Since React 18, batching is automatic across all contexts (event handlers, setTimeout, promises).

React Compiler, A build time Babel/SWC plugin (stable v1.0, October 2025) that statically analyzes component and hook code and inserts memoization automatically, replacing the need for manual React.memo, useMemo, and useCallback in performance critical paths.

Flamegraph, The visualization in the React DevTools Profiler that shows a component tree laid out horizontally, with bar width representing render time and color intensity indicating relative cost.

"Why did this render?", The React DevTools Profiler tooltip that explains why a specific component rendered: props changed, state changed, parent rendered, or a hook changed.

Key reset trick, Deliberately changing a component's key to force React to unmount the old instance and mount a fresh one, resetting all state without a useEffect.

flushSync, A escape hatch that forces a synchronous commit, opting out of automatic batching for a specific block of state updates. Use sparingly.

Going Deeper.

React DevTools Profiler: Install the React DevTools browser extension and spend 30 minutes profiling a real interaction in your own app. The flamegraph will immediately surface components you did not know were re rendering. Pay attention to "Why did this render?", props changed vs. parent rendered vs. hooks changed are three distinct problems with different fixes.

The React Compiler docs: Read the React Compiler reference, specifically the section on which components the Compiler opts out of optimizing and why. This tells you exactly which code patterns to eliminate from your codebase.

Concurrent features: Now that you understand the render phase, you are ready for L09, Concurrency, Suspense, and Performance at Scale. The concurrent scheduler is built on top of the render/commit split you just learned: it can interrupt and restart the render phase for low priority work while keeping the commit phase atomic. Suspense and useTransition make sense the moment you know that "interrupting a render" is safe precisely because the render phase has no side effects.


Part 18. Compound Tabs.

Compound Tabs.
A component library primitive that separates what it does from how it looks, by sharing state through context instead of stacking props, callers get full layout control without the library growing a new prop for every use case.

Intuition.

Picture a TV remote. A config API is like a remote where every button is behind a single "actions" list you pass to the manufacturer, flexible on paper, but you can't move the volume button without calling them. A compound component API is like giving you individual buttons you snap into any layout you want. The remote still knows which button is pressed, but you decide where to put each piece.

In React terms: instead of passing a array into one big component, you get, and, each a separate element you place freely in JSX. They share a small context blob (active, setActive, baseId) so they stay in sync without any prop drilling.

What's actually happening.

Compound components are a pattern where a parent component creates a React context and a set of sub components read from it. The result looks like this:

The pieces:
(the root), calls useControllable to unify controlled and uncontrolled modes into one pair, creates a TabsContext.Provider, and renders its children verbatim. It does not care about layout.
Controlled vs uncontrolled duality, checks whether value is undefined. If yes, an internal useState owns the active tab and setActive just calls setInternal. If no, the caller owns state and setActive only calls onChange. Both callers use the same sub components. This is the same pattern used by every serious input primitive (, Radix, Headless UI).
(trigger), reads active and setActive from context; renders a button with, and an animated underline indicator when active. It does not know about panels, context is the only wire.
(content), reads active from context; short circuits and returns null when its id does not match. Nothing else: no animation, no visibility trick, just null vs children.
useId, generates a stable, collision free prefix so / pairs link the right tabs to the right panels, even when you render two on the same page.
Composition over config, the caller decides the DOM structure. Want vertical tabs? Put Tabs.List on the left. Want the panels above the tabs? Swap their order in JSX. The library does not need a prop, the caller just writes the layout.

Walkthrough.

The PoC renders two side by side instances and a pattern comparison at the bottom.

Left, uncontrolled: is passed; the component manages its own state. Click any tab, no external state changes. This is the right choice for tabs whose active state does not need to leave the component (no URL sync, no external reset).

Right, controlled: and are passed. The parent Demo component owns the active tab in its own useState. Two things become possible that the uncontrolled instance cannot do:
The external control buttons below the tab bar switch the active tab from outside the tree, proving the parent is truly in charge.
The onChange log records every onChange call so you can see that the callback fires even when you click an already active tab would not fire it (because setControlled is only called on click, not re render).

Disabled tab: the "Disabled" tab appears in both instances but cannot be activated, is set, clicks are suppressed, and it is intentionally excluded from the external buttons to show that the caller decides the disabled set.

Pattern comparison (bottom): side by side code blocks showing the config API version versus the compound component version. The config API forces the library to own the DOM structure and grow a new prop for every layout variation (showIndicator, indicatorColor, orientation). The compound API offloads layout entirely to the caller; the library only owns the state sharing wiring.

The animated indicator uses Framer Motion's layoutId on the underline span. Because every Tab within the same root shares the same layoutId (scoped by useId), Framer automatically animates the indicator sliding from the old tab to the new one without the Tabs component knowing anything about animation.

Tools.
createContext / useContext, the mechanism that lets sub components read shared state without props. Use whenever you have a tight family of components that logically belong together but are placed independently in the caller's JSX.
useId, generates a stable, server safe ID scoped to a component instance. Use for any ARIA relationship that needs unique IDs (, for/id pairs) so two instances on the same page never collide.
useState (uncontrolled) / prop callback pair (controlled), the two mode pattern. Use when building any input like primitive: always accept both modes so callers are not forced into one.
layoutId, animate a shared element (like a sliding indicator) between positions in the DOM without tracking coordinates. Use for any "active indicator moves between siblings" UI.
React DevTools becomes Components panel, inspect the context value live as you click tabs. Use it to verify active, setActive, and baseId flow correctly into each sub component.
React DevTools becomes Profiler, record interactions and check that only the active change renders re paint; compound components should not cause full tree re renders. Use when you suspect unnecessary renders from context.
axe DevTools / browser accessibility tree, verify, and are correct and linked. Use before shipping any ARIA widget.
Chrome DevTools becomes Elements becomes Accessibility panel, shows the computed accessibility name and role of any node, and whether resolves to a real element. Use when screen reader behavior is wrong but the markup looks right.


Part 19. State Architecture Context And Tradeoffs.

State Architecture: Context, Co location, and Tradeoffs.
Where does this state belong?: Elevating from "how do I share state" to "where should each piece of state live and at what cost."

Tier: Advanced Lesson handle: Take a multi screen app with prop drilling and state sprawl, produce a written state map (local / lifted / contextual / server state), then refactor, splitting one bloated context to kill a re render storm, justifying every placement decision.

Intuition.

Imagine a large open plan office. Early on, when it is just three people, everyone shouts across the room and it works fine. Then the team grows to fifty. Now every announcement, whether it is "free donuts in the kitchen" or "the fire alarm is a drill", reaches all fifty desks simultaneously, whether those people care or not. Productivity collapses.

State in a React application has exactly this pathology. When a team is small (the component tree is shallow, state is local), shouting across the room is fine. When the app grows, every piece of state needs an address that matches how widely it actually needs to be heard:
Whisper (local state): only the person next to you needs to know.
Team channel (lifted state): your immediate cluster needs it.
Company wide broadcast (context): everyone with a subscription is notified, and that notification carries a cost.
External service (server state / external store): managed by a system outside the React tree entirely.

The architectural skill this lesson develops is assigning the right "broadcast level" to every piece of state, so that changes wake up exactly the components that need them and no others.

What's Actually Happening.

The React Context re render contract.

React.createContext produces a context object with a Provider. Every time the value prop passed to that Provider changes, by reference, React walks the subtree and schedules a re render on every component that called useContext (or the new use hook) with that context, regardless of which part of the value they actually read.

This is not a bug. It is the documented, intentional contract. React has no way to know, at the Provider level, that a consumer only cares about one field of a composite value object. The entire value is compared by reference (Object.is), and if the reference changed, every consumer is notified.

The value is a new object on every render of App. Every consumer re renders. This is the re render storm.

React can't see which field a consumer reads, a changed reference wakes every subscriber, whether it cares about theme or not.

React 19 and the use hook.

React 19 introduced use as a more flexible replacement for useContext. The critical difference: use can be called conditionally (after early returns, inside loops), whereas useContext cannot. The re render semantics are identical, the entire context value change still triggers all consumers. use is a developer experience improvement, not a performance fix.

Co location: the first line of defense.

Before reaching for context, ask whether the state needs to be shared at all. Co location means placing state as close as possible to where it is actually used:
If only one component reads and sets a value, it should live in useState inside that component.
If two siblings need the same value, lift it to their nearest common ancestor, and no higher.
Only when that ancestor is far away (many layers) or unknown (the consuming component is in a library or a slot) does context become appropriate.

The practical test: draw the component tree. Find every component that reads the state. The nearest common ancestor is the ceiling. Anything above the ceiling is over lifting.

The four state categories.

A mature React application has four distinct categories of state, and each has a natural home:

Getting server state out of your client side store is often the biggest single win in a real refactor. Most "global state" in Redux stores is just cached API responses that belong in TanStack Query.

Context splitting.

When a single context holds unrelated values that change at different rates, split it. Components that only need the slow changing value (theme) should never re render when the fast changing value (notification count) changes.

Memoizing the context value.

When you cannot or do not want to split contexts, wrapping the value in useMemo keeps the reference stable across renders of the Provider, as long as its inputs have not changed:

Now a ThemeButton that consumes only ThemeContext will not re render when count changes, because themeValue's reference is stable until theme itself changes.

The useReducer + Context pattern.

For non trivial shared client state, pair useReducer with context. The reducer handles the logic; context distributes the dispatch function and the derived slices. Because dispatch is a stable reference (React guarantees this), components that only dispatch but don't read the state can consume a separate DispatchContext and will never re render due to state changes.

Splitting state from dispatch means the button that only fires actions never re renders when the count it doesn't display changes.

External stores: Zustand, Jotai, Redux Toolkit.

When Context's broadcast semantics become genuinely painful even after splitting and memoizing, external stores let consumers select slices of state and only re render when their selected slice changes. This is the key architectural difference:
Context: re renders every consumer on any value change.
External store with selector: re renders only consumers whose selected value changed.

Zustand is the lightest option, a plain JS store outside the React tree, with for fine grained subscriptions:

Jotai takes an atomic approach, small atoms of state that can be composed, derived, and subscribed to independently. Excellent for interactive UIs with many independently moving parts (spreadsheets, rich text editors, form builders).

Redux Toolkit remains the right call for large, multi team applications where strict action logging, time travel debugging, and formal middleware (async flows via RTK Query or Redux Saga) justify the structure overhead.

The key principle: choose the tool that matches the access pattern, not the one you used last time.

Server state is a separate category.

Fetched data is not client state. It lives on a server, has a staleness lifetime, can be re fetched, and is shared implicitly across components via cache key, not via React tree. Treating fetched data as client state (putting it in useState and managing loading/error manually) is the most common over engineering trap in React apps.

TanStack Query (formerly React Query) is the canonical tool for this. It handles:
Deduplication of parallel requests for the same key
Background revalidation (stale while revalidate)
Cache invalidation and optimistic updates
Automatic retry and error state

No global store needed. No manual loading state. No prop drilling of fetched data. Components that need the same key share the cache automatically.

Refs: the imperative escape hatch.

useRef gives you a mutable box whose contents do not trigger re renders. It has two distinct use cases:
Persisting a value across renders without triggering re renders: timers, interval IDs, previous values.
Accessing a DOM node directly: focus management, measuring layout, triggering animations imperatively.

In React 19, refs can be passed as regular props to function components. You no longer need forwardRef for the simple case of forwarding a ref to a DOM element:

forwardRef still has a place when you need useImperativeHandle, which lets a child expose a custom, minimal API to its parent's ref rather than the raw DOM node:

The parent receives a stable object with play and pause. The underlying DOM node's full API remains encapsulated. This is the only legitimate use case for useImperativeHandle, and a narrow one. Reaching for refs when you could use state and events is almost always the wrong call. Refs are a last resort.

The Workflow (copy this).

Use this procedure whenever you inherit or build a multi screen React app that has prop drilling or state sprawl.

1. Audit: produce a state inventory.
Walk every component in the app. For each piece of state (every useState, every prop that changes over time, every piece of data fetched from an API), write one line:

2. Classify each item into one of the four categories.
Local UI state, only one component; stay where it is.
Shared UI state, multiple components; check if lifting to nearest common ancestor is sufficient.
Global environment state, theme, locale, auth; candidate for context.
Server state, fetched from an API; belongs in TanStack Query or SWR, not client state.

Each classification question eliminates a tier, the goal is the lowest tier that still answers "who needs this."

3. Move server state out first.
This step alone frequently eliminates 60, 70% of "global state" in apps that weren't using a data fetching library. Identify every useState / useEffect pair that fetches data, and replace with useQuery.

4. Co locate what remains.
For items you classified as local, push the state down into the component that owns it. Delete the prop drilling chain.

5. Split context by update frequency.
Group the remaining shared/global state into contexts by how often they change:
Rarely (theme, locale, feature flags) becomes one context
Occasionally (auth user) becomes one context
Frequently (notification count, cart contents) becomes separate context or external store

6. Memoize Provider values.
Wrap each context's value in useMemo (for objects/arrays) or useCallback (for functions). Verify that dispatch from useReducer is not wrapped, it is already stable.

7. Profile before and after.
Use the React DevTools Profiler. Record a typical user interaction. Inspect the flame graph to confirm that components you expected to stop re rendering have in fact stopped. Numbers matter; assumptions do not.

8. Consider an external store if context still hurts.
If after splitting and memoizing you still see unnecessary re renders on fast changing state, introduce Zustand or Jotai. This is a deliberate choice, not a default.

Produce the Artifact.

Below is a skeleton for the written state map. Fill it in for your own app before touching any code. Doing this in writing forces the clarity that refactoring without a plan never achieves.

Once the map is written, the refactor becomes mechanical: move server state to queries, create the split contexts, co locate the local state, and add useMemo to Provider values. Profile to confirm.

Here is a concrete before/after for the most common fix, splitting a bloated context:

Before: one context, one re render storm

After: split contexts, memoized values

Pitfalls.

Pitfall 1: Putting server state in Context or a global store.

The most frequent mistake in React apps. Every fetched response ends up in a Redux store or a Context, with manual loading and error state alongside it. The fix is structural: treat server state as its own category. Move it to TanStack Query. Delete the loading/error boilerplate. The component tree becomes dramatically simpler.

Pitfall 2: Creating a new context value object every render.

Forgetting useMemo around a Provider value is the most common reason a "split context" refactor produces no measurable improvement.

Pitfall 3: Over lifting state.

"What if something else needs this later?" is not a reason to put state in context. Lifting state to the nearest common ancestor is often far enough. Context should be reserved for state whose nearest common ancestor is genuinely far away or is the app root itself.

Pitfall 4: Using useEffect to sync between pieces of client state.

If you find yourself writing, you are deriving state inside an effect. This creates a double render, a stale state window, and unnecessary complexity. Compute derived values during render instead:

(This was covered in depth in L06; it bears repeating here in the architecture context.)

Pitfall 5: Reaching for refs instead of state.

useRef does not trigger re renders. If the UI needs to reflect a value, that value is state, not a ref. Refs are for values the render output does not depend on (timer IDs, previous values for comparison) and for imperative DOM interactions (focus, scroll, media playback). Using a ref where state is appropriate produces a component whose UI goes stale silently.

Pitfall 6: Exposing raw DOM nodes through useImperativeHandle.

The point of useImperativeHandle is to expose a minimal, stable API, not to leak the entire DOM node. Exposing to the parent is the same as not using useImperativeHandle at all. Define exactly the methods the parent legitimately needs, and nothing more.

Pitfall 7: Choosing an external store before verifying context actually hurts.

"Context is slow" is a meme, not a law. Context with split providers and memoized values is fast enough for the vast majority of applications. Add Zustand or Jotai only after the React DevTools Profiler shows unnecessary re renders that splitting + memoizing did not fix. Reaching for a library first adds bundle weight and an abstraction layer without a confirmed benefit.

Pitfall 8: Nesting all global contexts in one massive Provider.

This is not inherently wrong, but it becomes unmaintainable at scale. Compose Providers into a single AppProviders wrapper component, or use a small utility that composes an array of providers:

Terms Used.

Co location, placing state in the component (or the nearest common ancestor) that actually uses it, rather than lifting it higher than necessary.

Context splitting, dividing a single large context into multiple smaller contexts, each covering one domain or update frequency, so consumers only subscribe to what they need.

Nearest common ancestor, the highest component in the tree that is a parent of all components that need a given piece of state; the correct lift target.

Re render storm, when a context value change propagates re renders to a large number of consumers unnecessarily, typically because the value object is recreated every render.

Server state, data that originates on a remote server, has a staleness lifetime, and should be managed by a dedicated data fetching library (TanStack Query, SWR) rather than client side state tools.

Client state, UI state that is purely local to the browser session and does not need to be persisted or fetched from a server (theme, form drafts, open/close toggles).

Selector, a function passed to an external store's hook that picks a slice of the store's state; the component only re renders when the selected slice changes.

use hook, introduced in React 19; a more flexible replacement for useContext that can be called conditionally or after early returns, while retaining the same re render semantics.

forwardRef, a React API that wraps a component to allow a parent to pass a ref prop that the child can attach to a DOM node or expose via useImperativeHandle. In React 19, simple ref forwarding no longer requires forwardRef, ref is just a prop.

useImperativeHandle, a hook that lets a child component define exactly which properties and methods are exposed on its ref, rather than exposing the raw DOM node.

Stable reference, an object or function whose identity  does not change between renders, preventing downstream consumers from re rendering due to a reference change alone.

TanStack Query, a server state management library for React that handles fetching, caching, background revalidation, deduplication, and mutation with minimal boilerplate.

Zustand, a lightweight external store for React with selector based subscriptions; consumers only re render when their selected slice changes.

Jotai, an atomic state library for React; state is broken into small atoms that components subscribe to independently.

Going Deeper.
React docs: Passing Data Deeply with Context, the authoritative walkthrough of when and how to use context, including the Provider pattern and splitting strategy. (react.dev)
React docs: Scaling Up with Reducer and Context, the official pattern for pairing useReducer with separate state and dispatch contexts for complex shared state.
TanStack Query documentation, study the queryKey design, staleTime / gcTime (formerly cacheTime) configuration, and optimistic updates. These are the levers that replace most of what people put in Redux stores.
Zustand README, the selector pattern and the subscribeWithSelector middleware, which are the practical implementation of "re render only on the slice I care about."
React DevTools Profiler, practice reading flame graphs. Every re render optimization starts with a measurement, not a guess., a community library that adds selector semantics to standard React Context, useful as a stepping stone before committing to an external store.

Bridge to L09: You now know where state lives and how to distribute it cheaply. The next rung, Concurrency, Suspense, and Performance at Scale, asks what happens when the state changes create UI work that is too expensive to finish synchronously. React's concurrency model (useTransition, useDeferredValue, Suspense) is the toolkit for keeping interfaces responsive when state updates are slow, and it plugs directly into the server state and data fetching patterns you built here.


Part 20. Fiber Reconciler Visualizer.

Fiber reconciler visualizer.
React does not touch the DOM while figuring out what changed, it works on an invisible copy of the component tree, then swaps it in all at once, and understanding exactly where that split is explains every surprising behavior from tearing to stale closures.

Intuition.

Think of a theater stage being re dressed between acts. The audience (the DOM) keeps watching act one while the crew works on act two's set pieces behind a curtain (the work in progress tree). Only when every prop is in place does the curtain drop and the swap happen, instantly, from the audience's point of view. That moment of dropping the curtain is the commit phase.

The script the crew follows is reconciliation: compare last act's notes (the current fiber tree) against the director's new vision (the result of calling your components), and produce a minimal list of scene changes. The two copies of the set existing at the same time is double buffering.

What's actually happening.

Fibers.

A fiber is an object React maintains for every node in your component tree. It stores component type, props, state, references to parent/child/sibling fibers, and the pending work to do. Each fiber has an alternate, its counterpart in the other tree. and vice versa.

Double buffering, two trees always.

React keeps two trees:
Current tree, mirrors what the user sees in the DOM right now.
Work in progress (WIP) tree, being built by the current render. When a re render starts, React clones the current fibers (cheap, only changed fields get new allocations) to create the WIP tree.

After commit, React atomically flips the root pointer: WIP becomes current. The old current is now the spare pool, recycled into WIP for the next render.

Render phase (pure, interruptible).

React walks the WIP tree depth first. For each fiber it calls your function component (or render), diffs the returned elements against the current tree's children, and builds an effect list, a linked list of fibers that need DOM mutations, ref assignments, or effect firings.

This phase is pure: it reads state and props, produces new element descriptions, but never touches the DOM. Because it is side effect free, React can:
Pause it when a higher priority update arrives.
Throw away the half built WIP tree and restart.
Eventually run parts of it off the main thread.

useTransition and useDeferredValue exploit this. They mark an update as low priority, so the render phase can be interrupted mid flight and replayed once urgent work finishes.

Commit phase (synchronous, uninterruptible).

Once the WIP tree is fully reconciled, React enters the commit phase. This runs synchronously to completion, no yielding, no interruption. It has three sub phases:
beforeMutation, snapshot DOM measurements (getSnapshotBeforeUpdate).
mutation, apply DOM insertions, updates, and deletions. Ref values are updated here.
layout, fire useLayoutEffect and componentDidMount/componentDidUpdate synchronously. At this point the DOM is updated but the browser has not painted yet.

After layout, React swaps the root pointer (WIP becomes current), then asynchronously drains passive effects (useEffect) in a future microtask/task.

Tearing.

In legacy synchronous mode, a render can never be interrupted, so all components in one render see the same store snapshot, no tearing possible. In concurrent mode, a render CAN be interrupted, then resumed. If an external store updates mid render, some components read the old value and some read the new one, tearing: the UI is internally inconsistent.

useSyncExternalStore (React 18) fixes this by forcing a synchronous re read after any interruption and restarting the render if the store changed.

RSC vs client components.

Server Components run on the server only. They have no state, no hooks, no event handlers. They output a serializable React tree (RSC payload) that the client deserializes. Because they never become fibers in the client's tree (only their output does), there is nothing to hydrate, no JS for those components ships to the browser.

Client Components are the classic React components. They ship JS, hydrate, hold state, and respond to user events. RSC and client components compose: a Server Component can render a client island ( boundary), and streaming lets the server flush the server rendered shell before slow data finishes.

Walkthrough.

The demo has three interactive panels:

Panel 1, Reconciler walkthrough.

Steps through a single setState call (counter: 0 becomes 1) as 8 exact snapshots. Each snapshot shows:
Current tree (left), the tree the DOM reflects. Nodes are green when live, dimmed when about to be superseded.
Work in progress tree (right), being reconciled. Pending nodes are grey; the active node being reconciled has a blue ring; completed nodes turn green.
Phase badge, tracks Idle becomes Render phase becomes Commit phase becomes Done.

The phase badge turning amber at step 7 marks the exact moment the commit becomes synchronous and uninterruptible. Step 8 shows the pointer swap: the WIP nodes relabel as the new current.

Use Step to advance one snapshot and predict the next state before clicking. Use Play for an automated walkthrough.

Panel 2, Tearing demo.

Walks through 5 snapshots showing:
Consistent initial state.
ComponentA reads the store at value 1 during a concurrent render.
React yields; the store updates to 2.
ComponentB reads the store, gets 2. The red "Tearing detected" banner fires.
useSyncExternalStore snapshot: React detects the change and re reads; both components agree on 2.

The key insight: tearing only happens with external stores read without useSyncExternalStore. React's own useState/useReducer are immune because they are inside the fiber, React controls when they update.

Panel 3, startTransition live demo.

A real concurrent demo: type in the input to filter 500 items. Observe the label underneath the input:
While typing, render phase in progress (deferred: ".") appears, the input (urgent) and the list (deferred) are in different phases simultaneously.
Once React commits the list, the label says committed and both values agree.

This is the two tree model in practice: the urgent update commits immediately (the input stays snappy), while the deferred WIP tree renders in the background across yielded slices.

Tools.
React (useState, useTransition, useDeferredValue), startTransition marks work as deferrable so the render phase can yield; useDeferredValue keeps a stale copy visible while the new WIP render runs in the background. Reach for these whenever a slow render is blocking a fast input.
useSyncExternalStore, the correct way to read an external store in concurrent React; ensures every component in a render sees the same snapshot. Use it (or a library that wraps it, like Zustand) whenever you integrate a non React store.
React DevTools becomes Profiler panel, records every render with commit timing broken into lanes. The flame chart shows which components re rendered and how long render vs commit took. Use it whenever you suspect unnecessary re renders or a slow commit.
React DevTools becomes Components panel, inspect fiber state, props, and hooks in the currently committed tree; toggle to see re renders in real time.
Chrome DevTools becomes Performance panel, records main thread tasks. React's concurrent renders appear as multiple short performConcurrentWorkOnRoot tasks interspersed with input/paint tasks; legacy sync renders appear as one long uninterruptible task. Use it to confirm a transition is actually yielding.
library, patches React.memo and PureComponent to log unnecessary re renders with prop diffs. Use during development when the Profiler shows a component re rendering unexpectedly.
React, double invokes render in development to surface impure renders (side effects in the render phase). If your component breaks on the second call, you have a side effect that must move to useEffect.
Chrome DevTools becomes Sources becomes async stack traces, shows the async boundary between the render phase and useEffect callbacks; use when debugging an effect that fires at an unexpected time.


Part 21. Concurrency Suspense And Performance.

Concurrency, Suspense, and Performance at Scale.
Responsive under load: React's concurrency toolkit lets you declare what is urgent, what can wait, and what is still loading, so typing never freezes, slow renders never block fast ones, and loading states are expressed in markup instead of scattered flags.

Tier: Expert Lesson handle: Build a search over large dataset screen that stays responsive: wrap the filtering update in a transition, use useDeferredValue for the expensive results list, add a Suspense boundary with an error boundary fallback for a lazily loaded detail panel, and demonstrate (via the Profiler) that typing never blocks.

Intuition.

Imagine a restaurant kitchen during a dinner rush. The head chef has two queues: one for table orders and one for prep work. When a new table order arrives, prep work gets set aside, the chef doesn't finish slicing vegetables mid stroke if a ticket just came in. Once the ticket is handled, prep resumes. The kitchen stays responsive to diners even though there is a continuous background load.

React's concurrent renderer works the same way. Before React 18, the renderer was like a single threaded cook who would not look up from a long task. A slow render would block the entire browser, keystrokes would queue, the UI would freeze, and users would notice. The concurrent renderer introduces a priority system: some updates are urgent (typing, button presses) and some are non urgent (re filtering a 50,000 row dataset, re rendering a heavy chart). React can interrupt, suspend, and resume non urgent work so that urgent work always gets through.

The key insight is that this priority is opt in and explicit. React does not guess what is urgent. You tell it, with useTransition, useDeferredValue, and Suspense, and it schedules accordingly.

Three ideas frame everything in this lesson:
Transitions, a state update you mark as non urgent. React may delay it, show stale UI a little longer, and let higher priority updates interrupt it.
Deferred values, a derived value you let lag behind its source. The heavy consumer always sees a slightly old version while React prepares the new one off the critical path.
Suspense, a declarative loading boundary. Instead of, you write and React fills in the fallback automatically when a child suspends.

These three compose. Transitions trigger Suspense boundaries to show their fallbacks. Error boundaries wrap Suspense to catch failures. React.lazy uses Suspense to load bundles on demand. The use API makes any promise suspendable from inside a component, conditionally if needed. Virtualization keeps long lists from consuming the DOM in the first place. The React Profiler tells you whether any of this is actually helping.

What's actually happening.

The concurrent renderer and interruptibility.

React's render phase (computing what the DOM should look like) has always been pure and side effect free. That purity is what makes interruptibility safe: React can stop mid render, throw away the partial work, and restart with fresh state. In legacy (synchronous) mode, React never did this, it would render to completion no matter how long it took. In concurrent mode (the default since React 18), React can pause rendering, yield to the browser's event loop, and resume later.

This is invisible to most components. Nothing in your JSX changes. The difference is that React now has a lane system internally: it assigns each update a priority and processes high priority lanes first. When a high priority update arrives while a low priority render is in progress, React abandons the low priority work, processes the urgent update, then retries the low priority work.

useTransition and startTransition.

startTransition wraps a state update to mark it as non urgent. React will start the update but allow it to be interrupted. isPending is true while the transition is in flight, you can use it to show a subtle "stale" indicator on the old UI rather than a full spinner.

In React 19, startTransition can accept an async function. React tracks the pending state across the async work, so isPending stays true until the async callback resolves. This makes it straightforward to wrap a fetch + setState sequence in a single transition without manually managing a loading flag.

What happens under the hood: React commits the urgent update (the controlled input value) immediately. Then it begins rendering the transition update (the new results list) in the background. If the user types another character before that render finishes, React abandons the in progress background render and starts fresh with the newer value. The user never experiences a lag on their keystrokes.

Typing always commits immediately; the transition render is thrown away and restarted whenever a newer keystroke arrives.

useDeferredValue.

useDeferredValue is the value level complement to useTransition. You hand it a value that changes frequently; it gives you back a version of that value that lags slightly behind. Components that consume the deferred value will re render only after React has time, without blocking the render that produced the original value.

Use useDeferredValue when you do not control the state setter, for example, when the expensive component is deep in the tree and you cannot wrap its update in startTransition at the source. If you do control the setter, useTransition at the source is cleaner.

Same goal, different vantage point: wrap the setter if you can reach it, defer the value if you can't.

The deferred value is always the same type as the original value. During the transition, the component rendering the expensive list receives the old deferred value (showing stale results) while React prepares the new render in the background. You can detect this with and apply a visual dimming effect.

Suspense.

When a child component "suspends", by throwing a Promise (the mechanism underlying React.lazy and use), React walks up the tree to find the nearest boundary and renders its fallback instead. When the promise resolves, React re renders the suspended subtree with the resolved value.

Important behavior details:
Multiple children can suspend independently. React shows the fallback until all children in the boundary are ready.
Nesting Suspense boundaries lets you control granularity: outer boundary shows a coarse fallback; inner boundaries show fine grained spinners.
Transitions interact with Suspense: if a transition update would cause a Suspense boundary to show its fallback, React instead holds the old UI until the new one is ready (or a timeout elapses), preventing the jarring fallback flash. This is the "no flicker" behavior.

Error boundaries and Suspense.

Suspense handles the loading state. ErrorBoundary handles the failure state. They are separate concepts that compose:

React does not ship a built in ErrorBoundary component, you write a class component with componentDidCatch and getDerivedStateFromError, or use a library like. The outer boundary catches both synchronous render errors and promise rejections that propagate past a Suspense boundary.

Suspense only handles the "waiting" branch; a rejection skips past it to the error boundary.

The use API.

use is a React 19 function (not technically a hook in the traditional sense) that reads a resource during render:

When use receives a pending Promise, it suspends the component. When the Promise resolves, React re renders with the resolved value. When it rejects, the nearest error boundary catches it.

The critical distinction from all other hooks: use can be called conditionally, inside if blocks, loops, and after early returns. The Rules of Hooks do not apply to it. This is intentional: use is not a hook; it is a render time API.

One critical caveat: the Promise you pass to use must be stable across renders. Creating a inline during render will cause an infinite suspend loop because React sees a new promise every time it tries to re render. Cache promises outside the component, in a data library, or via useMemo with a stable cache key.

React.lazy and code splitting.

React.lazy takes a function that returns a dynamic import and produces a lazily loaded component. On first render, the component suspends while the bundle loads. React shows the nearest Suspense fallback. Once the bundle is ready, the component renders normally.

This is the most common use of Suspense in production apps today: split expensive, rarely needed UI into separate bundles that load on demand. Route level splitting is the lowest effort win, each route is its own bundle, loaded only when navigated to.

Large lists: virtualization.

No concurrency tool fixes a DOM with 50,000 nodes. Virtualization (also called windowing) is the complementary strategy: only render the rows currently visible in the viewport. Libraries like and (TanStack Virtual) implement this pattern. The DOM stays small regardless of dataset size, and scrolling remains fluid.

Virtualization pairs naturally with transitions and deferred values: transitions handle the filtering debounce, and virtualization handles the rendering cost of the visible subset.

Keys remain critical in lists even when virtualized. Wrong keys (array index as key for a filtered/sorted list) cause React to unmount and remount components unnecessarily, destroying state and forcing expensive DOM reconciliation. See L07 for the full key identity discussion.

The React Profiler.

The React DevTools Profiler records renders, their duration, and which components re rendered in each commit. When working with concurrency, the Profiler is your ground truth: it shows you whether useTransition is actually keeping frames under budget, whether a memoized component is correctly skipping re renders, and where the heaviest render work lives.

The programmatic component is also available:

The onRender callback receives the phase ( or ), actual duration, and base duration, among other fields. Use it in development to log render costs and confirm that deferred rendering is working as expected.

The workflow (copy this).
Identify the slow render. Open React DevTools Profiler. Type in your search box. Look for the commit bar that spikes, that is the re render you need to fix.
Wrap the non urgent setter in startTransition. The state that drives the expensive list should be updated inside startTransition. The input's own controlled value should update outside it (immediately).
Add useDeferredValue at the consumer (optional, but useful when the state setter is not accessible). Pass the query down to the expensive list component as a deferred value so it can render with stale data while React prepares the new version.
Dim stale results. Inside the list component, compare. If they differ, apply a CSS opacity transition to signal that results are updating without hiding them entirely.
Lazily load the detail panel. Extract the detail panel into a separate file. Wrap its import with React.lazy. Wrap it in.
Wrap with an error boundary. Nest the Suspense boundary inside an ErrorBoundary. If the detail panel's data fetch rejects, the error boundary catches it gracefully.
Add virtualization. If the filtered results list still has hundreds of visible rows, introduce or TanStack Virtual. Measure again with the Profiler.
Verify. Profile again. Typing commits should be short (under the 16 ms frame budget). The long transition render should appear as a separate, deferrable commit bar that does not overlap with input commits.

Produce the artifact.

Below is a complete, runnable skeleton for the search over large dataset screen. Fill in the data source and styling.

What to verify:
Open React DevTools Profiler and record a typing session. Commits from keystrokes should be short (input update only). The longer "results" commit should appear as a separate bar after the keystroke commits, not simultaneous.
In the Network tab, the DetailPanel chunk should not appear until a product is selected.
Rejecting the detail fetch (e.g., by blocking the URL in DevTools) should render the error boundary fallback, not an unhandled exception.
While isPending is true, the old results list should remain visible but slightly dimmed (opacity 0.6).

Pitfalls.
Creating new promises inline during render.

Every render creates a new Promise object. React sees a new promise, suspends, the fallback shows, the new promise resolves immediately. but by then React is rendering again, creates yet another new promise, and the cycle repeats. Always stabilize the promise identity.
Putting the urgent update inside startTransition.

startTransition is for the state update whose render result can lag. The controlled input value must update synchronously or the user will see their own keystrokes delayed.
Forgetting the error boundary around Suspense.

A Suspense boundary only handles the loading state (pending promises). If the promise rejects, Suspense does not catch it, the error propagates up to the nearest error boundary. Always pair them.
Using useDeferredValue when you own the setter.

useDeferredValue is the right tool when the expensive component is deep in the tree and you cannot easily thread startTransition up to the state setter. When you control the setter (the common case), useTransition at the source is cleaner and gives you isPending.
Assuming useTransition eliminates jank without profiling.

useTransition prevents keystrokes from blocking, but if the transition render itself takes 800 ms, the UI will eventually catch up with a heavy update. The fix is not more concurrency, it is reducing the render cost itself: memoization (memo, useMemo), virtualization, or splitting the dataset. Profile first. Apply concurrency second.
Using array index as key in filtered/sorted lists.

In a search scenario where filtering changes list membership and order, index based keys cause React to treat every position as the same component, triggering unnecessary unmounts, remounts, and lost state.
Wrapping an entire app in a single Suspense boundary.

A Suspense boundary shows its fallback until every child is ready. Coarse boundaries mean fast loading parts of the UI are hidden behind the slowest child. Granular nesting lets pieces appear as they arrive.

Terms used.

Concurrent rendering, React's ability to interrupt, pause, and resume render work, enabling priority based scheduling of updates.

Transition, A state update marked as non urgent via startTransition or useTransition. React may delay its render to process higher priority updates first.

useTransition, A hook returning. isPending is true while the transition render is in progress. In React 19, the startTransition callback may be async.

useDeferredValue, A hook that accepts a rapidly changing value and returns a version that lags behind, allowing expensive consumers to re render off the critical path.

isPending, The boolean returned by useTransition indicating that a transition update is still being rendered. Used to show a "stale data" indicator rather than a full loading state.

Suspense, A React component  that renders its fallback whenever a child suspends (throws a Promise). Renders the children once all pending promises resolve.

Suspend, What a component does when it encounters unresolved async work during render. Under the hood, it throws a Promise; React catches it and renders the nearest Suspense fallback.

Error boundary, A class component (or wrapper) that catches render time errors and promise rejections propagating past Suspense, rendering a fallback UI instead of crashing.

use, A React 19 render time API (not a hook) that reads a Promise or Context during render. Unlike hooks, it can be called conditionally. When passed a pending Promise, it suspends the component.

React.lazy, A function that accepts a dynamic import and returns a lazily loaded component. The component suspends on first render while its bundle loads.

Code splitting, Dividing a JavaScript bundle into smaller chunks that load on demand. React.lazy + Suspense is the standard mechanism in React apps.

Virtualization (windowing), Rendering only the visible portion of a long list rather than all items. Keeps the DOM small regardless of dataset size. Libraries, TanStack Virtual.

React Profiler, React DevTools recording tool (and the component) that measures render timing, showing which components rendered, how long they took, and why.

Promise identity, The JavaScript object reference of a Promise. use must receive the same Promise object across renders for a given cache key; a new object triggers a fresh suspend.

startTransition, A function (from useTransition or the standalone ) that wraps a state update to mark it non urgent. In React 19, accepts async callbacks.

Going deeper.

React official docs on concurrency, covers the mental model; the individual API reference pages for useTransition, useDeferredValue, Suspense, and use cover current behavior and edge cases. Always verify against the live docs since these APIs continue to evolve.

TanStack Query and SWR, Production data libraries that manage the promise caching layer use requires. They handle deduplication, background refetching, stale while revalidate, and cache invalidation, problems you would otherwise solve by hand with Map caches.

TanStack Virtual / react window, Go to virtualization libraries for long lists. TanStack Virtual is more flexible and framework agnostic; react window is simpler and lighter for fixed height rows.

React Compiler, Introduced in L07, the compiler automates memoization. In concurrent scenarios, a correctly memoized tree means transitions have less work to interrupt and resume, reducing the perceived cost of deferred renders. Check react.dev for current compiler opt in status (it was in beta/RC as of mid 2025; verify current stable status).

Bridge to L10, Everything in this lesson runs client side. The final rung, Server Components, moves data fetching to the server entirely: components that never reach the client bundle, server actions that replace API endpoints, and streaming that pipes Suspense shaped HTML directly from the server. The concurrency and Suspense primitives you learned here are the client half of that architecture; L10 shows you the server half and how they interlock.


Part 22. Design System Tokens.

Design system architecture.
The gap between "a component library" and "a design system" is a token layer: a single source of truth that every primitive reads from, so changing a theme is one assignment, not a search and replace across ten files.

Intuition.

Think of a music streaming app that supports both a light mode and a "concert dark" skin. Every button, every input, every badge needs to change color, but you don't want to hunt through every component. So you write the colors down once in a token dictionary (a plain object or CSS custom property file), and every component reads from it. Swap the dictionary, everything updates.

That dictionary is the token layer. The components that use it are primitives. The screens that compose primitives are patterns (or apps). This three layer stack, tokens becomes primitives becomes patterns, is what "design system architecture" means.

What's actually happening.

A design system has three distinct layers, each with a single job:

1. Token layer, a framework agnostic object (or CSS custom properties file, or JSON) that names every raw value: colors by intent (brand.500, danger.700), spacing steps, border radii, font sizes, shadows. No component logic lives here. Because it's plain data, it's portable: the same object can be fed to a web app, converted to Swift UIColor, or exported as Android XML.

2. Primitive layer, the smallest useful, a11y correct UI units: Button, TextInput, Badge. Each primitive has one job and exposes a tight, composable API (variant, size, intent). Critically, primitives never hardcode a value, they read every color and spacing unit from the token layer via a context hook. This is what makes them themable without forking.

3. Pattern layer, full product screens that compose primitives. A signup form is a pattern. A notification feed is a pattern. Patterns are where product logic lives; they don't reach into tokens directly.

Accessibility is baked in at the primitive layer. TextInput links its label via useId, marks itself when an error exists, and exposes pointing to the error message. Button accepts and manages focus outline via the browser default. The pattern layer inherits all of this for free.

Theming works through React Context. A ThemeCtx.Provider wraps the whole tree and provides the resolved token set. Each primitive calls useTokens, a two line custom hook, to get the current values. When the mode flips from to, React re renders every consumer with the new token object. No prop drilling. No CSS class toggling (though CSS custom properties would also work and are more performant for large trees).

Walkthrough.

The demo is organized in four zones.

Theme toggle, the button at the top switches between light and dark modes. The swap is immediate and applies to both apps simultaneously, because both read from the same Context value.

Token explorer, below the toggle, a grid of color swatches shows the resolved token values for the active theme. Each swatch is the actual background color the primitive will use, so you can see the before/after of a theme switch in the raw values, not just the end result.

App A, Signup form uses all three primitives:
TextInput (name + email), renders a label, input, and inline error message as an accessible unit. The error state  is part of the primitive, not the form.
Button (primary + ghost variants), the "Sign up" button is disabled until both fields are valid; the "Clear" button uses the ghost variant to signal secondary action.
Badge in the subtitle shows which primitives are in use.
On successful submit, an animated success state appears via AnimatePresence. The "Start over" link resets all state.

App B, Notification feed uses the same Button and Badge primitives in a completely different composition:
Four preset buttons add notifications of different intents (success / danger / info / neutral). The feed animates items in on the right and out on the left with AnimatePresence.
Each notification row is a Badge (intent) + text + dismiss Button, assembled in the pattern layer with no new primitives required.
The feed div carries and so screen readers announce new items automatically, a11y at the pattern layer using browser semantics, not custom ARIA magic.

The key observation: both apps feel visually coherent even though they never share application level code. They share only the three primitives, and the primitives share only the token layer.

Tools.
React createContext / useContext, distributes the resolved token set to every primitive without props; use it whenever multiple components at different tree depths need the same configuration value.
useId, generates a stable, unique ID for label/input/error association; essential for accessible forms; use it instead of hand generating IDs that may collide in server rendered HTML.
Framer Motion (AnimatePresence, motion.div), handles enter/exit animations for list items and conditional sections without managing a "leaving" state manually; use it for any UI where items mount and unmount.
Lucide React, icon set with consistent sizing and support; use it for decorative icons (always add ) and icons as labels (pair with on the parent button).
React DevTools becomes Components panel, inspect the Context value in the tree to verify the right token object is reaching each primitive; use it when a primitive renders the wrong color and you suspect a Context boundary mismatch.
React DevTools becomes Profiler, record a theme toggle to confirm only the primitives re render, not the whole tree; use it to catch unnecessary renders caused by unstable context values (e.g., a new object created on every render).
axe DevTools (browser extension), automated a11y audit; run it on both apps to verify label associations, contrast ratios, and live region setup; use it as the first pass before any manual screen reader testing.
Chrome DevTools becomes Accessibility tree, shows the flattened a11y tree the browser exposes to assistive tech; use it to verify that, and are wired correctly on the rendered DOM.
Style Dictionary (npm), in a real system, converts your token JSON into CSS custom properties, iOS Swift, Android XML from one source; use it when your tokens need to cross platform boundaries.


Part 23. Server Components And App Architecture.

Server Components and Full App Architecture.
The architect's rung: Own the entire rendering model, from server only trees and mutations through streaming, concurrency, and the client boundary, and justify every seam.

Tier: Master Lesson handle: Design and document the architecture for a real feature on an RSC capable framework: decide server vs. client for each component, implement one mutation as a Server Action with optimistic UI via useOptimistic, stream the page with Suspense, and write behavior focused tests for both a Client Component and the action. Produce an architecture decision record explaining every boundary.

Intuition.

Imagine a newspaper printing plant. The composing room (server) does the heavy work: pulling stories from archives, typesetting text, laying out pages. By the time the bundle hits your doorstep, most of the labor is already done, you receive the finished artifact, not the machinery that produced it.

React Server Components (RSC) work exactly like this. The "composing room" is your server: it can reach databases directly, read secrets from environment variables, and produce a complete description of the UI. What arrives in the browser is the output, a serialized tree of component descriptions, not the JavaScript that produced it. Client Components are the interactive inserts: letters to the editor, crossword puzzles, pull out coupons, pieces that need to respond to the reader in real time.

The key insight that unlocks the whole model: Server Components and Client Components are not competing; they compose. A Server Component is the outer shell that fetches and structures data; a Client Component is the inner leaf that handles interaction. The server renders everything it can, draws a boundary at, and ships only the interactive parts as JavaScript bundles.

The second insight: the 'use client' directive marks a boundary, not a component type. Every file that imports it, and every file that imports those files, becomes client territory. It is a module system fence, not a per component flag.

What's Actually Happening.

The RSC Protocol.

When a browser requests a page, the framework (Next.js, or any RSC capable router) runs the Server Component tree on the server. This produces a special wire format, sometimes called the RSC payload, that describes the UI as a serialized tree of elements. It is not HTML (though the framework also renders HTML from it for the initial response) and it is not JavaScript source. It is React's internal representation of what the tree looks like, ready to be reconciled on the client.

Client Components appear in this payload as placeholders with their props. The browser receives the payload, bootstraps the client runtime, and hydrates, filling in the placeholders with the JavaScript bundles for those Client Components. The Server Component tree itself never ships as JavaScript. That is why RSCs have zero bundle cost: their code is erased from the client payload at build time.

The Server Component tree's code never ships, only its rendered output and the placeholders for Client Components survive the trip.

The Component Taxonomy.

The last row deserves emphasis. A Server Component can render a Client Component, the framework handles the boundary. But a Client Component cannot import a Server Component. It can, however, receive a Server Component as a prop (a React element, already rendered). This is the "slot" pattern and it is how you keep large server rendered subtrees inside an interactive client shell.

Server Actions.

A Server Action is an async function annotated with the directive (either at the top of a file, or inline). When called from the client, the framework serializes the arguments, sends them to the server over a built in RPC channel, runs the function there, and returns the result. You write it like a plain function call; the network round trip is invisible.

Several things to note:
The function signature is when used with useActionState. prevState is whatever state value you last returned; formData is the browser's native FormData object.
revalidatePath tells Next.js to invalidate the cache for a route, so the next render picks up the new data.
The function lives in its own file, which prevents the implementation from being bundled into client code even if the file is accidentally imported.

The Action Hooks (React 19).

useActionState is the primary form state hook. It replaces the old ceremony.
state, the last value returned by your action (or the initial value you pass as second argument).
formAction, a function you pass to. React wires the submission plumbing for you.
isPending, true while the action is in flight.

useFormStatus gives any component inside a form access to the form's pending state without prop drilling. It must be called in a component that is a descendant of a element whose action is a server action.

useOptimistic lets you apply a temporary, speculative UI update immediately and roll it back if the server action fails.

You call immediately on submission. The UI shows the new item instantly. When the server action resolves and the component re renders with real data, optimisticPosts snaps to the confirmed list. If the action throws, the optimistic update evaporates automatically.

The draft appears before the server has confirmed anything, and quietly disappears if the action fails.

Streaming and Suspense on the Server.

In an RSC framework, Suspense boundaries on the server trigger streaming: the framework flushes the initial HTML shell immediately, then streams chunks of HTML as each suspended subtree resolves. This means time to first byte is immediate; slow data fetches do not block the entire page.

PostList is an async Server Component that awaits a database query. The outer page HTML is sent to the browser immediately. When the query resolves, React streams the HTML as an inline that splices into the DOM. The user sees the skeleton, then the real content, without a client side loading state or a useEffect fetch.

The Rendering Spectrum.

Modern React apps do not pick one rendering mode for everything. They compose:

Next.js routes are dynamic by default when they use dynamic APIs (cookies, headers, searchParams) and static otherwise. You can opt in to Partial Prerendering (PPR, check current Next.js docs for its stability status) which lets a single route have a static shell and streaming dynamic holes.

The Workflow (Copy This).

This is the procedure for architecting any new feature in an RSC capable framework.

1. Map the data and interaction requirements.
For each piece of UI, ask two questions:
Does this component need to react to user input or read browser only APIs (localStorage, window, event handlers)?
Does this component need to fetch data or access server only resources (DB, secrets)?
Verify: nothing that answers yes to both questions exists. If it seems to, split it into a server fetcher + a client presenter.

Answering yes to both questions is the one outcome the model does not allow, so the component gets split instead.

2. Draw the component tree with boundaries annotated.
Use a simple diagram or bulleted tree. Mark each node SC (Server Component) or CC (Client Component). Mark the fence explicitly, it propagates down through all imports.

3. Identify mutations and design Server Actions.
For each user action that writes data:
Write the action in a file.
Signature.
Decide what to revalidatePath/revalidateTag after success.

4. Add optimistic updates where latency matters.
Wrap the relevant list or value in useOptimistic. Call the optimistic update before awaiting the action. The pattern:

5. Place Suspense boundaries strategically.
Wrap each async Server Component in a. Coarse boundaries (one per page) ship faster but show less content. Fine grained boundaries (one per widget) show more content faster but add complexity. Start coarse; refine when you have real performance data.

6. Write an Architecture Decision Record (ADR).
For each boundary and each Server Action, document: Why is this here? What would break if we moved it? This is the deliverable that proves mastery.

7. Write behavior focused tests.
For Client Components: React Testing Library, test what the user sees and does.
For Server Actions: unit test the function directly (it is just an async function).
For integration: use Playwright or a framework specific test harness to test the full round trip.

Produce the Artifact.

Below is a complete, working architecture for a "Post Feed with Add Post" feature. Study the structure before filling in your own domain.

Directory layout., Server Action., Route Entry (Server Component)., Async Server Component., Client Component with Optimistic UI., Client Component.

Note: useFormStatus is imported from, not react. This is intentional, check the current React docs for the exact import path., Behavior Focused Tests., Server Action Unit Tests.

Architecture Decision Record (ADR).

Pitfalls.

Pitfall 1: Importing a Server Component inside a Client Component.
This is a module system violation. The bundler will either error or silently pull the server code into the client bundle (potentially leaking secrets). The fix: pass server rendered content as a children or named prop, a React element created by the server.

Pitfall 2: Putting directly inside a Client Component file.
Inline in a file that also has does not work as you expect. Create a separate file that starts with at the top level.

Pitfall 3: Using useFormStatus outside a with a server action.
useFormStatus reads the status of the nearest ancestor form. If that form's action is a plain JS function (not a server action), the pending flag never changes. Verify the wiring: form action must be the formAction from useActionState or a direct server action reference.

Pitfall 4: Forgetting revalidatePath / revalidateTag after a mutation.
Server Actions complete without error, but the UI shows stale data. The fix is to call or at the end of a successful action. In Next.js, this tells the cache to discard the cached render for that route so the next request gets fresh data.

Pitfall 5: Overly coarse Suspense boundaries.
Wrapping the entire page in a single Suspense boundary means the fallback covers everything, and the user sees a skeleton for the full page until the slowest query resolves. Instead, place Suspense around each data dependent component independently, so fast sections appear immediately while slow ones load.

Pitfall 6: Calling useOptimistic without startTransition.
Optimistic updates are a concurrent feature. If you call addOptimisticPost outside a transition, React may not schedule it correctly relative to the pending action. Always wrap the pair, and the call, inside startTransition.

Pitfall 7: Testing Server Components with React Testing Library.
RTL renders in a jsdom environment, which does not support the RSC protocol or the async Server Component model. Do not attempt to render async Server Components in RTL. Instead:
Test the data fetching logic (your DB calls) as plain async unit tests.
Test Client Components (the interactive parts) with RTL, mocking the server action.
Test full pages end to end with Playwright or a similar tool.

Pitfall 8: Assuming useOptimistic replaces server state.
useOptimistic produces a temporary overlay. Once the action completes and the component re renders with fresh data from revalidatePath, the optimistic state is discarded. If the action fails, the overlay also disappears, but the error state from useActionState will be populated. Design your UI to handle both paths.

Terms Used.

React Server Component (RSC), A React component that runs exclusively on the server. It can await data directly, access secrets and the file system, and has zero JavaScript bundle cost on the client.

Client Component, A React component that runs in the browser (and is also SSR'd on the first request). Marked by at the top of the file. Can use hooks, event handlers, and browser APIs.

directive, A module system boundary marker. Any file with this directive at the top, and any file that imports from it, becomes client territory, bundled as JavaScript and shipped to the browser.

directive, Marks a file (or individual async function) as containing Server Actions. The implementation is never bundled into client code. Functions exported from files are callable from the client via RPC.

Server Action, An async function marked with that runs on the server and is invocable from client code. Used for mutations: creating, updating, or deleting data.

RSC Payload, The serialized wire format produced by React's server renderer. Describes the component tree as data, not JavaScript. Sent to the browser for hydration.

useActionState, A React 19 hook that manages form state for an action. Returns. The action receives.

useFormStatus, A hook (imported from ) that returns the pending state of the nearest ancestor form whose action is a Server Action. Must be called in a component inside the form.

useOptimistic, A React 19 hook that applies a temporary speculative update to a piece of state while an action is in flight. Returns.

revalidatePath, A Next.js cache invalidation function called inside Server Actions. Tells Next.js to discard the cached render for a given path so the next request fetches fresh data.

Suspense boundary (server), A element that, on the server, triggers streaming: the fallback is sent immediately, and the resolved content is streamed as a subsequent HTML chunk.

Streaming, The HTTP technique (chunked transfer) used by RSC frameworks to send the initial HTML shell immediately, then flush additional content as async components resolve.

Partial Prerendering (PPR), A Next.js experimental feature (check current docs for stability) that allows a single route to have a static shell and dynamic streaming holes, combining build time performance with runtime personalization.

Architecture Decision Record (ADR), A short document that records a significant architectural choice: what was decided, why, what alternatives were rejected, and what consequences follow.

Hydration, The process by which the client React runtime takes over a server rendered HTML page, attaching event handlers and restoring interactive state. After hydration, the page behaves as a standard client side React app.

Going Deeper.

What to study next:
Partial Prerendering, Check the Next.js documentation for its current stability status; when stable, it unifies static and streaming rendering into a single mental model.
React's use hook, Lets you read a Promise or Context inside any component, including conditionally, unlocking more flexible data access patterns than useEffect.
Caching layers in Next.js, fetch caching, Data Cache, unstable cache, and revalidateTag form a layered cache system. Understanding it prevents stale data bugs and unlocks aggressive performance optimizations.
Playwright for full stack tests, Once you have RSC pages, end to end tests are the most reliable way to verify streaming, optimistic updates, and server/client composition together.
The directive, An emerging Next.js API (verify current status in docs) for fine grained memoization of server side work, more powerful than fetch caching alone.

Bridge to what comes after this curriculum:
You have now traversed the full React stack from JSX (L1) to full app architecture (L10). The remaining frontier is the ecosystem layer: how RSC integrates with query libraries (TanStack Query's server prefetch patterns), ORMs, auth systems, and deployment platforms. Each of those is a domain unto itself, but every one of them assumes exactly the mental model you built across these ten lessons. You know how React works. Now you can evaluate any tool by asking: where does it sit in the render pipeline, and does it respect the boundaries?

Factual note: React 19 is the version that stabilized useActionState, useFormStatus, useOptimistic, and first class Server Actions support. Next.js 15 is the primary reference implementation of the App Router with these features. Always consult react.dev and nextjs.org/docs for the current API surface, this space moves quickly.


Part 24. Micro Frontend Shell.

Micro frontend shell.
A shell app that composes two independently deployed micro frontends at runtime, each team ships and versions their slice independently, and the shell brokers routing, isolation, and perf budgets.

Intuition.

Think of an airport terminal. The terminal building (the shell) owns the entrance, the departure board, and the shared Wi Fi. Each gate area (a micro frontend) is run by a different airline: they choose their own seating layout, staff, and boarding process. The terminal doesn't know or care about the airline's internals, it just says "gate B7 is now open" and steps aside. Passengers (users) move seamlessly between gates without realizing they've crossed an organizational boundary.

That's the micro frontend promise: one URL, multiple independently deployed React apps, each owned by a separate team, composed invisibly by a thin shell that handles routing and shared protocol.

What's actually happening.

The composition protocol is what turns a collection of separately deployed bundles into a single product.

Three pieces make it work:
Remote manifest, a JSON file (or Webpack/Vite Module Federation config) that the shell fetches at startup. It lists every available MFE: name, version, entry URL, and the perf budget it must satisfy. The shell trusts this manifest the way a package.json trusts npm, it's the contract.
Dynamic module loading, when the user navigates to, the shell does the equivalent of. This is a lazy, network based import. The catalog team can redeploy without the shell redeploying. Nothing is bundled together at build time, the join happens at runtime in the browser.
Shared event bus, MFEs must communicate without importing each other (that would couple them). A tiny pub/sub bus on window (or passed via React context from the shell) lets them exchange intent. Each MFE subscribes to what it cares about, ignores the rest.

Perf budgets as gates close the loop. An MFE that balloons in size degrades the whole product's loading experience, but without a formal rule, teams drift. The manifest declares budgetKb per MFE. The shell measures actual transfer size at load time and emits a event if it's exceeded. In a real CI pipeline, this check runs on every PR, a bundle size regression fails the build before it reaches production.

Isolation is what lets teams move independently. Each MFE renders inside its own React error boundary in the shell. If checkout crashes, catalog keeps working. Each MFE also owns its own router segment, the shell matches the prefix  and hands the rest to the MFE, which manages its own subroutes internally.

Walkthrough.

The demo models the full composition lifecycle without a real server.

The shell renders a navigation bar with two routes: Catalog and Checkout. It also holds the event bus log on the right, which records every protocol event in order.

The remote manifest is the MFE REGISTRY object, it declares each MFE's name, version, simulated load time, bundle size, and budget. In production this would be fetched from a manifest server; here it's inlined so the demo stays self contained.

Navigation: click Catalog or Checkout in the shell nav. The shell checks the load state for that route. If the MFE hasn't been fetched yet (idle), it simulates a dynamic import, a spinner appears for the MFE's declared load time. Once "loaded," the MFE's component mounts and the shell emits on the event bus.

Budget enforcement: the checkout MFE is deliberately over budget (82 kB against a 75 kB limit). When it loads, the shell emits before, and the viewport border turns amber to signal the violation. The budget bar below the viewport shows actual vs. budget size. Catalog is within budget and renders with a green border.

Event bus log: every event appears in the right panel, navigate, in real time, color coded by type. This is the communication backbone that real MFEs use to stay decoupled. You can see the order: the shell always fires navigate first, then (if applicable), then.

Reset clears all load state, returning every MFE to idle, so you can reload and observe the lifecycle again from scratch.

Edge cases covered:
Switching routes before a previous MFE is done loading: each MFE tracks its own phase independently, so loading states don't clobber each other.
Budget violation doesn't block mounting, it's a warning/gate signal. In CI it would be a hard stop; at runtime the shell still renders the MFE so the user isn't blocked.
Switching back to a previously loaded MFE skips the loading phase, the shell keeps the component mounted in its own error boundary and simply shows it. Real Module Federation caches the remote module the same way.

Tools.
React (state + effect), the shell uses useState for load phases per MFE and useEffect to trigger loading when a route becomes active. The MFEs themselves are ordinary React components, isolation comes from composition structure, not a special API.
Module Federation (Webpack 5 / Rsbuild / Vite Federation plugin), the production mechanism for runtime dynamic imports of separately deployed bundles. Each remote exposes an exposes map; the shell consumes them via remotes. No bundler sees across the boundary.
import (dynamic import), the native primitive Module Federation builds on. You can prototype MFE composition with plain dynamic imports before reaching for Module Federation; understand this first.
Shared event bus (window.dispatchEvent / EventTarget), how decoupled MFEs communicate without importing each other. Use a typed schema (e.g. Zod) for event payloads so teams have a typed contract.
React error boundaries, wrap each MFE mount point. If throws, the boundary catches it and renders a fallback, leaving the rest of the shell intact. Essential for production isolation.
Framer Motion, AnimatePresence with transitions between the loading spinner and the mounted MFE, making route changes feel polished without layout shift.
Bundle analyzer (source map explorer / Webpack Bundle Analyzer / Vite's ), use after every significant feature to check each MFE's actual size against its declared budget. Run as part of CI via a custom Rollup plugin or a bundlewatch check.
Chrome DevTools becomes Network panel, filter by JS to watch each remote entry chunk load on navigation. The waterfall reveals whether shared dependencies (React, etc.) are being double fetched because shared config in Module Federation is misconfigured.
Chrome DevTools becomes Application becomes Frames, inspect each MFE's iframe origin (if using iframe isolation), or check module cache state when using script tag remotes.
Lighthouse CI, set per route performance budgets as a CI gate; failing a budget on a PR blocks merge. Pair with in GitHub Actions.
Single spa / qiankun / Bit, higher level orchestration frameworks built on the same primitives. Evaluate them when the number of MFEs exceeds what a hand rolled shell can coordinate.


Part 25. Cheatsheet.

React Cheatsheet.

The one screen.

Three answers that separate senior from junior: state updates are batched and asynchronous, so read the previous value with the functional form; useMemo/useCallback are not free, they cost memory and only pay off across a memo boundary or a dep array; and most useEffect calls in real codebases shouldn't exist, because the value is derivable during render or belongs in an event handler.

Full reference below.

Rendering & reconciliation.

A render is React calling your function to get a description. Commit is when it touches the DOM. A component re renders when its state changes, its parent re renders, or its context value changes, not when props are "different" (React doesn't check unless you use memo).

Reconciliation compares by type and position. Different type becomes unmount and remount, losing all state. Same type becomes update in place. Keys tell React which item is which within a list.

Hooks reference.

Effects, the decision.

Legitimate effects: subscriptions, timers, event listeners on window, imperative widgets, analytics on mount, and syncing to localStorage.

Every effect needs cleanup if it created something. In StrictMode dev, effects run twice on mount deliberately, to surface missing cleanup.

State architecture.
Local by default. Lift only when a second component needs it.
Context for low frequency, widely read values (theme, current user, locale). Every consumer re renders when the value changes, memoise the value object.
Server state (data from an API) is not UI state: use TanStack Query / RTK Query / a loader. It needs caching, revalidation and staleness, which useState + useEffect will not give you.
URL is state too, filters, tabs and pagination usually belong in the query string.

Forms.

Controlled for validation as you type and dependent fields; uncontrolled for large or simple forms where re rendering per keystroke costs more than it's worth.

Performance, in the order you should try it.
Measure with the Profiler. Don't guess.
Fix the render count first, move state down, or lift content up as children so it isn't re created.
Then memo + useMemo at a genuine boundary. Memoising a component whose props change every render does nothing.
Virtualise long lists.
useTransition / useDeferredValue for expensive updates that shouldn't block typing.

children passed from a parent don't re render when the parent's state changes, they were created in the grandparent's render. That's the cheapest optimisation in React and it needs no memo.

Concurrency & Suspense.

React may render, pause, and resume. Renders must be pure, no mutation of props/state, no side effects during render.

Server Components (App Router).
Server Components are the default; they run only on the server, can be async, can query a DB, and ship no JS to the client.
marks a boundary, that component and its imports go to the browser.
Server Components can't use hooks, state or event handlers. Client Components can't be async.
Props crossing the boundary must be serialisable. Functions can't cross (except Server Actions).

Gotchas that show up in interviews.
Index as key silently corrupts state on reorder, the classic checkbox follows the wrong row bug.
State updates are async and batched; twice in one handler increments once.
Stale closures: an effect with captures the first render's variables forever.
useEffect runs after paint; useLayoutEffect before, use the latter only for measurement.
Mutating state doesn't re render: then is a no op, same reference.
useMemo is a hint, not a guarantee; React may discard the cache.
Conditional hooks throw, because slots are matched by call order.


Part 26. Debug.

React: Debugging at Staff Level.
React bugs are rarely where the symptom is, the wrong pixel is downstream of a stale snapshot, a broken identity, or a render you didn't know fired. This is the playbook for finding the cause fast, cornering the classic nightmares, and knowing when to stop root causing and stabilize.

The thing that makes React debugging distinct is the gap between what you see and what caused it. The screen is a projection of state at some past render, and the bug usually lives in the seam between renders, a closure that froze, an identity that changed when it shouldn't have, an effect that fired when it shouldn't have. Junior debugging chases the pixel. Staff debugging chases the render that produced it and the value that render read.

How this layer fails.

React's characteristic failure modes are not generic "it crashed" bugs. They cluster into a handful of shapes you should be able to name on sight:
Stale closures. An effect, callback, or event handler captured a value from an old render and keeps reading that frozen snapshot forever. Symptom: a counter that increments by one and sticks, a handler that always sees the first value, a "why is this old" that only happens after the second interaction. This is the single most common intermediate React bug (see rung 4, 6 in concepts).
Render storms. A component re renders far more than it should, often because a Context value changes on every keystroke, or a prop's identity is fresh on every render, cascading down an unmemoized subtree. Symptom: janky typing, a fan spinning, a Profiler full of "parent rendered."
Identity / key bugs. React reuses the wrong component instance or DOM node because keys are unstable (classic: array index as key on a reorderable list). Symptom: input focus jumps, local state attaches to the wrong row, a checkbox "moves" when you delete a sibling.
Effect chain thrash. An effect watches state A and writes derived state B, which triggers another render, which re runs the effect, a value that lags a frame behind and sometimes oscillates. Symptom: flicker, one render stale derived data, occasional infinite loops.
The over effect. An effect exists only to copy props/state into other state, or to run logic that belonged in an event handler. Symptom: double fetches, values that reset unexpectedly, behavior that breaks under StrictMode's double invocation.
Server state staleness masquerading as a component bug. The component is fine; the cache is serving stale or duplicated data. Symptom: data that's "wrong" but correct for a past moment, refetch waterfalls, spinners that resolve to old values.
Boundary failures. A throw or a suspend at the wrong seam blanks the whole app instead of one region, or a Suspense boundary you forgot puts a spinner where you didn't want one.
Hydration mismatches (in SSR/RSC apps, rung 10). Server rendered HTML disagrees with the first client render, often from reading window, or random values during render. Symptom: a console mismatch warning, content that flashes and swaps, event handlers that don't attach.

The triage sequence, the first 15 minutes.

Order matters because each step cheaply rules out a whole class before you spend expensive effort on the next.
Read the console first, actually read it. React's warnings are unusually diagnostic: key warnings name the exact list, hydration warnings name the mismatched node, the "cannot update state on unmounted component" family points straight at missing cleanup. Engineers who "don't see anything" usually didn't scroll. Thirty seconds here routinely ends the investigation.
Locate the state, not the pixel. Open React DevTools Components tab, select the misbehaving component, and read its actual props/state/context right now. Is the value already wrong in the data, or is the data right and only the render is wrong? This single fork splits every React bug into "bad state" vs. "bad rendering," and they have completely different fixes.
Ask "is this even my code?" Check the Network tab (and TanStack Query Devtools if present). If the data arriving is wrong, stale, or duplicated, stop debugging components, you have a server state or fetch bug wearing a component costume.
Reproduce under StrictMode. If the bug appears or worsens with StrictMode's double invocation, you're looking at a missing/incorrect effect cleanup or a non idempotent effect. StrictMode just made an intermittent race deterministic, a gift.
Profile the interaction, but only now. If the symptom is performance (not wrongness), record the exact gesture in the Profiler with render reasons on. Don't profile a correctness bug and don't profile "the app", profile the one gesture that hurts.

The why of this order: console and DevTools are seconds of effort and eliminate the largest classes; the network check prevents the most common wasted hour (debugging a component that was never broken); StrictMode converts nondeterminism to determinism before you try to reproduce; profiling is last because it only applies to the perf subset and is the most effort.

Localizing the fault, cutting the search space in half.
Binary search the tree with DevTools. Wrong value on screen? Select the leaf and walk up, reading props and context at each level, until you find the level where the value first goes wrong. That boundary is the bug's address. This turns "somewhere in 40 components" into "between these two levels" in a couple of clicks.
Bisect state vs. render. Edit the suspect value live in the Components panel. If fixing the state fixes the screen, your bug is upstream in how state is computed/set. If the state is already correct but the screen is wrong, your bug is in rendering/reconciliation (keys, memo bailouts, conditional JSX).
Bisect render reasons. In the Profiler, "props changed / state changed / hooks changed / parent rendered" partitions causes. "Parent rendered" on a component with unchanged props isolates you to a missing memo boundary or an unstable prop identity, you no longer need to read the whole component.
Bisect dependencies by amputation. For an effect firing wrong, temporarily hard code or remove dependencies one at a time and watch when the misbehavior stops. The dependency whose removal changes the behavior is the one carrying the stale or churning value.
Bisect the commit boundary with key. Suspect corrupted local state or a reconciliation identity bug? Force remount the subtree by changing its key. If a fresh mount fixes it, you've confirmed the bug is stale instance state, not incoming data, which points at keys, uncleaned effects, or state that should have reset.
Comment out half the providers. In provider soup apps, temporarily remove half the context/wrapper stack. If the bug vanishes, it lives in the removed half. Coarse, but it halves a tall provider tree fast.

The hard bugs.
The stale closure heisenbug. A handler reads a value that's correct on first interaction and frozen thereafter. It's a heisenbug because logging inside the handler shows the frozen value while the DevTools tree shows the current one, they disagree, which is the tell. Corner it by asking "which render created this function, and what did that render see?" The fix is almost never a bigger dependency array bolted on blindly, it's a functional updater, a ref for the latest value, or moving the logic so it reads fresh state. Reproduce it deterministically by interacting twice: the first interaction almost always works, the second reveals the freeze.
The index key reorder bug. A list using array index as key loses input focus, misattaches local state, or shows the wrong row's data after an insert/delete/reorder. It's nasty because it's invisible until the list changes order, every static demo passes. Corner it by reproducing a reorder/delete from middle, then confirm with the key remount test. The fix is a stable, data derived key; the deeper lesson is that keys are identity, not position.
The render storm that only bites at scale. Fine with ten rows, molten with a thousand, because a Context value or an inline object/callback prop churns identity on every render and every consumer re renders. It hides in dev with small data. Corner it in the Profiler: record a keystroke, watch the cascade, read "parent rendered" fanning out. The fix is architectural (rung 8): split the context into stable vs volatile halves, stabilize the prop identity, or lean on the React Compiler, then re profile to confirm the cascade collapsed, because memoization you didn't measure is superstition.
The effect chain oscillation / infinite loop. Effect writes state that its own dependencies watch, re triggering itself. At best it lags a frame and flickers; at worst it's an infinite render loop that pins a core. Corner it by drawing the state flow arrows: if any effect's write feeds back into its own dependency array, that's the loop. The fix is rung 6 orthodoxy, derive the value during render instead of syncing it through an effect. The loop and the flicker are the same bug at different severities.
The hydration mismatch (SSR/RSC). Server HTML and first client render disagree, so React discards and re renders, event handlers briefly don't work, and content flashes. It's a nightmare because it often reproduces only in the production/server build, not in the dev client. Corner it by hunting for anything read during render that differs between server and client: window/document, locale/timezone, or browser only APIs. The fix is to make render deterministic across environments and defer environment specific reads to an effect (which runs only on the client).

False trails.

These symptoms reliably point people at the wrong cause:
"StrictMode double fires my effect, so StrictMode is broken." No, the double fire revealed a missing cleanup / non idempotent effect that will bite in production under fast navigation. The alarm is not the fire. Fix the cleanup, don't disable the alarm.
"setState didn't update the value, setState is async/broken." The value you're logging is the current render's snapshot; the new one doesn't exist until the next render. This is the state model working correctly (rung 3). The bug you think you have is a mental model gap.
"The component re rendered, therefore that's my performance problem." Re rendering is cheap and normal; React re renders constantly by design. The question is never "did it re render" but "did the render + commit cost real time." Chase duration and commit count, not the mere fact of a render.
"It's slow, so I need more useMemo." Often the cost is outside React entirely, layout thrash, a long third party task, an oversized list that needs virtualization. Confirm in the Performance panel before memoizing; memoizing a cheap render buys nothing and adds complexity the Compiler was supposed to remove.
"The data on screen is wrong, so my component logic is wrong." Check the network/cache first. Server state staleness (rung 8) produces "wrong" data that is actually correct for a past moment, no amount of component debugging fixes a stale cache.
"The error boundary caught it, so the bug is in the boundary." The boundary is the messenger. The throw originated in a child during render; the boundary just told you which region. Read the captured error and component stack, not the boundary code.

When to stop debugging.

Root causing is a cost, and staff judgment is knowing when to stop paying it and stabilize instead.

Mitigate first when the bleed is user facing and the cause is deep. If a render storm is making the app unusable, an index key bug is corrupting user input, or a bad deploy introduced a regression, the correct first move is often not the root cause. It's: roll back the deploy if the bug is new since the last release (the fastest, safest mitigation you have), or ship a narrow, ugly but safe stabilizer, force remount the broken subtree with a key, gate the broken feature behind a flag, revert the one commit that changed the context shape, and root cause afterward with the pressure off. A stale but correct screen beats a fast but corrupt one.

The rollback first tell: if the bug appeared with a specific deploy and you can revert, do that before you understand it. Understanding is cheaper when nobody is being paged.

Preserve evidence while you stabilize. The failure mode of mitigation is destroying the crime scene. Before you roll back or force remount: capture a Profiler recording of the bad interaction, screenshot the DevTools tree with the wrong values visible, save the console output and any error boundary stack, and note the exact reproduction steps and the commit/deploy in play. A React heisenbug that you mitigated without capturing a Profiler trace is a bug you'll be re hunting next week from zero. Stabilize the users, but photograph the scene on your way out.

Know when it's genuinely not worth root causing now. A cosmetic double render in dev that StrictMode surfaces but that has no production symptom, a memo the Compiler will subsume, a one off hydration flash on a low traffic page during an incident, these can be ticketed, not chased. Staff judgment is spending your debugging budget on the bugs that corrupt data or block users, and consciously deferring the ones that merely offend.

See also.
Tools, the instrument panel these techniques read from
Concepts ladder, the rungs the failure modes map back to
L03: stale closure hooks, deep dive on the most common nightmare here
L04: memoization system, the render storm and identity toolkit
Debugging (general), cross domain systematic debugging discipline
Web performance, when the jank is in the browser pipeline, not React
Testing Library, reproducing these bugs as behavior focused regression tests


Part 27. Tools.

React: Tools.
The staff engineer's instrument panel for a running React app, what each instrument reads, how you actually use it under load, and what it will never tell you.

Every tool below answers a specific question about a running React tree. The junior mistake is to reach for one tool for everything (usually console.log) and squint. The staff move is to know which instrument reads which signal, so that when a render storm or a stale state bug lands, you already know which gauge to look at first, and, more importantly, you instrumented the panel before the incident.

The toolbox at a glance.

Core tools, deeply.

React DevTools, Components tab.

What it is. A live inspector for the React element tree (not the DOM tree). It shows the component hierarchy, each node's current props, state, and hooks, and every Context value flowing through a given node.

How a staff engineer actually uses it. The tutorial usage is "click a component, read its props." The real usage is tree archaeology. When a value is wrong on screen, you don't guess where it comes from, you select the misbehaving component and walk up the tree reading context and props at each level until you find the level where the value first goes wrong. That boundary is your bug's address. You also use the search/filter box to collapse the noise of provider and wrapper soup that libraries inject, so the tree reads as your architecture instead of everyone else's. Editing a prop or state value live in the panel is how you confirm a hypothesis without a code round trip: change the value, watch the screen, and you've proven causation in five seconds.

One power move. Right click a component and inspect its rendered by chain / owner. When you're staring at a component that renders three levels below where you think it lives, the owner chain tells you who actually created this element instance, which instantly resolves "why is this getting the wrong props" in a composed/children passed tree (exactly the RSC into Client Component composition from rung 10).

Blind spot. It shows you state, not history. It cannot tell you why a value became what it is, or which render set it, or that it was correct 40ms ago and got clobbered. For "how did it get this way," you need the Profiler's render reasons or a log.

React DevTools, Profiler tab.

What it is. A commit by commit recording of render work: which components rendered in each commit, how long each took, and, when enabled, the reason each one rendered.

How a staff engineer actually uses it. You record a specific interaction, not "the app." You reproduce the exact gesture that feels slow (one keystroke, one filter toggle), stop, and read the commit list. The flamegraph tells you cost distribution; the ranked view tells you the single most expensive component; but the signal you actually chase is commit count and render reason. A component that rendered on a keystroke it doesn't depend on is a broken referential equality assumption or a context that's too coarse (rung 8's re render storm). You confirm before/after every optimization here, memoization you can't measure is superstition.

One power move. Turn on "record why each component rendered." This converts the Profiler from a stopwatch into a diagnosis: it labels each render as "props changed," "state changed," "hooks changed," or "parent rendered." "Parent rendered" cascading down a subtree that took no new props is the fingerprint of a missing memo boundary or an unstable prop identity, the exact thing the React Compiler is meant to erase, so this is also how you verify whether the Compiler actually optimized a given component or bailed out.

Blind spot. It measures React's render+commit phase. It is blind to layout, paint, and non React JavaScript. A "fast" React profile with a janky screen means the cost is in the browser's rendering pipeline, and you must switch to the Performance panel.

eslint plugin react hooks.

What it is. The lint rules that enforce the Rules of Hooks (call order, top level only) and flag dependency arrays that don't match what an effect/callback actually reads.

How a staff engineer actually uses it. Not as a nag to silence, as a stale closure detector at compile time. The exhaustive deps rule is catching the single most common intermediate React bug (rung 3, 6): an effect or callback that closes over a value it forgot to list, so it reads a frozen snapshot forever. When it flags a dependency you "know" is fine, the honest response is almost never to suppress it, it's to ask why you want to lie to React about what this effect depends on. Usually the real fix is a functional updater, a ref, or moving the logic out of the effect entirely (rung 6). A staff engineer treats a disable comment on this rule as a code smell that needs a written justification.

One power move. Wire it as an error, not a warning, in CI. Warnings are invisible; a red build forces the conversation about each intentional exception at review time, which is exactly when the stale closure reasoning is cheap.

Blind spot. It reasons about syntax, not semantics. It cannot know that two different objects are deeply equal, or that a dependency is stable by construction, or that your custom hook returns a stable reference. It will both miss real staleness hidden behind indirection and flag safe code. It is a smoke detector, not a proof.

React Compiler (and its ESLint plugin).

What it is. A build time optimizer that auto inserts memoization so you rarely hand write useMemo/useCallback (rung 7). Its companion lint plugin flags code that violates the Rules of React in ways that would make auto memoization unsafe.

How a staff engineer actually uses it. You lean on the lint plugin as much as the compiler itself. When the compiler declines to optimize a component, it's telling you the component mutates during render, or reads/writes something it shouldn't, a latent bug the compiler surfaced by refusing to touch it. The staff read is: a bailout is a diagnosis of impurity, not a performance annoyance. You still keep the referential equality mental model from rung 7, because you now need it to answer "did this component actually get optimized, and if not, why not." Verify the current opt in/opt out directive and configuration surface against the React Compiler docs before relying on specifics, this area moved through 2025.

One power move. After adopting it, re run the Profiler on your worst known re render storm and confirm the cascade collapsed. If it didn't, the compiler bailed out of a node in that subtree, and the lint plugin will usually tell you which rule you broke.

Blind spot. It cannot fix architectural re renders. If a single coarse Context value changes on every keystroke, every consumer still re renders, that's semantically correct behavior, not a missing memo, and no compiler will "optimize" away a subscription you asked for. That's a rung 8 context splitting problem, not a compiler problem.

StrictMode.

What it is. A development only wrapper that intentionally double invokes renders and effect setup/cleanup to surface impurity and missing cleanup.

How a staff engineer actually uses it. As a free chaos test. The double mount unmount remount is deliberately trying to break effects that assume they run once, the exact race conditions from rung 4. If your app misbehaves only under StrictMode, you have a real bug that will eventually fire in production under fast navigation or concurrent rendering; StrictMode just made it deterministic and cheap to find. The staff discipline is to never work around StrictMode by disabling it, that's disabling the alarm because the building is on fire.

One power move. When an effect double fires and something breaks (a duplicate request, a doubled subscription, a counter that lands on 2), treat that as the cleanup function being your deliverable: write the cleanup that makes the effect idempotent, and the StrictMode symptom disappears and the production race is gone.

Blind spot. It's development only and it only exercises the failure modes it's designed to exercise (idempotency, cleanup, some deprecated patterns). A clean StrictMode run is not a proof of correctness, it's the absence of one specific class of alarm.

The browser Performance panel.

What it is. The browser's full frame profiler: scripting, rendering, layout, paint, and the main thread task timeline, with React's own User Timing marks visible inline.

How a staff engineer reaches for it. When the React Profiler says render was fast but the screen still janks, the cost is outside React, layout thrash from reading and writing the DOM in a loop, a synchronous third party script, a long task blocking the main thread. This is the tool that tells you the frame budget truth (the 16ms you have at 60fps) across the whole pipeline, not just React's slice. It's also where you confirm that useTransition/useDeferredValue (rung 9) actually kept the main thread free for input during a heavy update.

Blind spot. It's coarse about React semantics, it'll show you a long task but not that the task was "Context X re rendered 200 consumers." Pair it with the React Profiler: Performance panel for where the time is in the pipeline, React Profiler for which components caused React's slice.

Choosing under pressure.
"Wrong value on screen." Components tab first. Walk up the tree to find where the value first goes wrong. Don't profile, this is a data location problem, not a cost problem.
"Typing/scrolling is janky." React Profiler first, recording the exact gesture, with render reasons on. If React's slice is cheap but it still janks, switch to the Performance panel. Memoization comes after measurement, never before.
"Spinner never resolves / data is stale." Network tab and (if present) TanStack Query Devtools first, before you suspect a single line of your component code. Server state bugs (rung 8) masquerade as component bugs constantly.
"It only breaks sometimes / on remount." Turn StrictMode on (if it isn't) and check exhaustive deps warnings. Intermittent React bugs are overwhelmingly stale closures and missing effect cleanup (rungs 4, 6), and both tools make them deterministic.

Setup that pays rent.

The incident is not the time to add instrumentation. Configure these before you need them:
eslint plugin react hooks as a CI error. The stale closure and rules of hooks bugs are the expensive ones, and this catches them at the keyboard for free. Warnings get ignored; make it red.
StrictMode wrapping the app root in development. Turn on the race condition alarm on day one. Retrofitting it into a mature app means auditing every effect at once, which nobody has time for during a fire.
Error boundaries at meaningful seams, not just one at the root. A single top level boundary turns any throw into a blank white app. Boundaries around each major region mean a failure is localized on screen, which is also your first clue to where the throw came from, before you even open DevTools. Pair them with Suspense boundaries so loading and error states share the same architectural seams.
boundaries with an onRender handler around your two or three most performance critical subtrees, feeding a metric you can watch over time. A live DevTools session tells you about now; a logged commit duration tells you when a regression shipped last Tuesday.
React DevTools installed and expected in every engineer's browser. Trivial, but a surprising number of "I can't reproduce" threads are just someone debugging the DOM tree instead of the component tree.
TanStack Query Devtools mounted in development if you use it. Server state staleness is invisible until you can see each query's cache status; make it visible before the "why is this data old" ticket arrives.

See also: Debugging at Staff Level Concepts ladder Dictionary


Part 28. Dictionary.

React, From Components to Architecture: Dictionary.
Alphabetically sorted glossary of every term of art across the React ecosystem.
Verified against react.dev as of React 19 / React 19.2 (June 2026).

A.

Action
A function passed to form elements or transition APIs that performs an asynchronous operation (network request, mutation) and returns a result. React 19 integrates Actions with elements, useActionState, useOptimistic, and useTransition so that pending state, optimistic updates, and error handling all compose cleanly around a single async function.

Architecture Decision Record (ADR)
A short document that captures a significant architectural choice, the context forcing the decision, the options considered, and the rationale for what was chosen. In React projects ADRs typically live in and record choices such as state management library selection, RSC adoption, or routing strategy. They are write once and append only so the reasoning stays visible as the codebase evolves.

Automatic batching
See Batching.

B.

Bailout
React's term for skipping a re render. A component "bails out" when React determines its output cannot have changed, for example, when React.memo sees identical props (by referential equality), or when a useState setter is called with the same value as the current state. Bailout saves the cost of diffing and committing.

Batching
The process of grouping multiple setState calls triggered in the same event into a single re render. React 18 introduced automatic batching, which extends this behaviour to async callbacks, setTimeout, and native event handlers, previously only synthetic React events were batched. Reduces unnecessary renders.

C.

Children
The special props.children value that holds whatever JSX was nested between a component's opening and closing tags. Can be a single element, an array of elements, a string, null, or a render function (see Render prop). React provides utilities like React.Children.map for iterating over children, though direct composition is usually preferred.

Cleanup function
A function optionally returned from a useEffect (or useLayoutEffect) callback. React calls it before the component unmounts and before re running the effect when dependencies change, allowing subscriptions, timers, or event listeners to be torn down. React 19 also allows ref callbacks to return a cleanup function that runs on unmount.

Client Component
In the React Server Components model, any component that opts into client side interactivity by placing at the top of its file (or by being imported into a file that does). Client Components are bundled and sent to the browser; they can use state, effects, browser APIs, and event handlers. They may receive Server Components as children props but cannot import Server Components directly.

Code splitting (lazy)
The practice of splitting an application's JavaScript bundle into smaller chunks that are loaded on demand rather than all at once. In React, accepts a dynamic import call and returns a component that suspends until the chunk is ready; it must be wrapped in to display a fallback during the load. Example.

Commit phase
The second phase of a React render cycle. After the render phase produces a description of the new UI, the commit phase applies that description to the real DOM (or native host), calls ref assignments, and fires lifecycle effects (useLayoutEffect, then useEffect). The commit phase is synchronous and cannot be interrupted. See also Render phase.

Component
The fundamental unit of a React application, a function that accepts props and returns React elements describing a piece of UI. Components are composable, reusable, and independently renderable. In modern React, all components are functions; class components still work but are considered legacy.

Composition
Structuring UIs by nesting and combining simpler components rather than by inheritance. React strongly favours composition: a "container" component can accept arbitrary children or render prop functions, enabling flexible layouts without tight coupling.

Concurrent rendering
A rendering model introduced in React 18 that allows React to prepare multiple versions of the UI simultaneously and interrupt, pause, or abandon in progress renders. This enables features like useTransition, useDeferredValue, and Suspense with streaming. Concurrent rendering requires opt in via ReactDOM.createRoot (the legacy ReactDOM.render uses the old synchronous model).

Context Provider
A component produced by and accessed as MyContext.Provider. It wraps a subtree and makes a value available to any descendant that calls, without passing the value through intermediate component props. When the Provider's value prop changes, all consuming descendants re render.

Controlled component
A form element whose value is driven entirely by React state. The element's value (or checked) prop is bound to state, and changes are handled via onChange callbacks that call setState. This makes the component's value always in sync with the React state tree. Contrast with Uncontrolled component.

Custom hook
A plain JavaScript function whose name starts with use and that calls one or more built in React hooks. Custom hooks let you extract and share stateful logic between components without changing component structure. Example: useWindowSize that returns the current viewport dimensions using useState and useEffect.

D.

Dependency array
The second argument to useEffect, useMemo, useCallback, and related hooks, an array of values that React compares between renders to decide whether to re run the hook. An empty array  means run once on mount. Omitting it means run after every render. Stale closures result from listing too few dependencies; excessive re runs result from listing unstable references.

Derived state
State that can be computed from other state or props rather than stored independently. Storing derived values in useState leads to synchronisation bugs; instead, compute them inline during render. Example: needs no separate state variable.

Diffing
The algorithm React uses during reconciliation to compare the previous and current element trees and determine the minimal set of DOM mutations required. React diffs element types first: if the type changes, the old subtree is destroyed; if it stays the same, only changed props are updated. The key prop helps React identify list items across diffs. See also Reconciliation.

E.

Element
A plain JavaScript object describing a node in the UI tree, its type (string tag name or component function), props, and children. Elements are lightweight and immutable; they are what JSX compiles to. Components return elements; React uses them to build and update the real DOM. An element is a description, not a live DOM node.

Error boundary
A class component that implements and/or componentDidCatch to catch JavaScript errors thrown anywhere in its child tree during rendering, in lifecycle methods, and in constructors. When an error is caught, the error boundary can render a fallback UI instead of crashing the whole tree. In React 19, function component error boundaries are proposed but not yet stable, class components remain the standard mechanism. Errors thrown in event handlers are not caught by error boundaries; use there.

F.

Fiber
React's internal reconciliation unit, an object that represents a single component instance in the work in progress tree. The Fiber architecture (introduced in React 16) enables incremental rendering by breaking work into units that can be paused, prioritised, and resumed. Fibers are an implementation detail not exposed in the public API.

forwardRef
A utility that wraps a function component so it can receive a ref from a parent and attach it to a DOM node or expose it via useImperativeHandle. In React 19, ref is available as a plain prop, making forwardRef unnecessary; it is retained for backward compatibility but will be deprecated in a future release.

Fragment
A React built in ( or the shorthand ) that groups multiple children without adding an extra DOM node. Useful when a component must return multiple siblings. The long form supports the key prop for keyed lists.

H.

Hooks
Functions whose names start with use that let function components tap into React features, state, effects, context, refs, and more. Hooks may only be called at the top level of a function component or another hook; they cannot be called conditionally or inside loops. See Rules of Hooks.

Hydration
The process by which React attaches event listeners and reactive logic to server rendered HTML already present in the browser, making it fully interactive without re rendering from scratch. In React 19, React replays missed interactions (e.g., form submissions) during hydration so users who interact before hydration completes do not lose their actions. Mismatch between server and client renders produces hydration errors. See also Streaming SSR.

I.

Immutable update
The practice of never directly mutating state objects or arrays; instead, creating new references with the desired changes. Necessary because React compares state by reference: triggers a re render, while and does not. Libraries like Immer make immutable updates ergonomic by allowing draft style mutations that are translated into new objects behind the scenes.

J.

JSX
A syntax extension for JavaScript that looks like HTML and compiles to calls (or the modern JSX transform's jsx calls). JSX is not valid JavaScript on its own, it requires a compiler step (Babel, SWC, or the TypeScript compiler). Curly braces embed JavaScript expressions inside JSX. JSX is optional; React can be used with plain createElement calls, but JSX is almost universally preferred for readability.

K.

Key
A special string (or number) prop that React uses to identify list items across renders. Keys must be unique among siblings. When an item's key matches a key from the previous render, React reuses its component instance and state; when a key is new or removed, React mounts/unmounts the corresponding component. Using array indices as keys causes subtle bugs when list order changes; stable, unique IDs are preferred.

L.

Lifting state up
A pattern for sharing state between sibling components by moving that state into their closest common ancestor and passing it down as props. The ancestor becomes the single source of truth, and children communicate changes via callback props. It is the fundamental React data sharing pattern before reaching for context or external state managers.

List virtualization
A performance technique that renders only the visible portion of a large list, mounting and unmounting (or recycling) items as the user scrolls. Libraries like and implement this pattern, reducing DOM node count and paint time for lists with thousands of items.

M.

Memoization
Caching the result of an expensive computation or component render and returning the cached value when inputs have not changed. React provides useMemo (memoize a value), useCallback (memoize a function reference), and React.memo (memoize a component's output). The React Compiler automates most manual memoization as of its v1.0 release (October 2025). See also React Compiler.

O.

One way data flow
React's core data model: data flows downward from parent to child through props, and events flow upward through callback functions. No child can directly mutate a parent's state. This unidirectional pattern makes data relationships predictable and bugs traceable.

P.

Portal
A React feature  that renders children into a different DOM node than the one the component is mounted in, typically used for modals, tooltips, and overlays that need to escape an ancestor's or context. The portal's children still live in the React tree for context and event purposes.

Prop drilling
The pattern (and its associated pain) of passing props through multiple layers of intermediate components that do not use those props themselves, just to get data to a deeply nested consumer. Solutions include Context, component composition (passing components as props), or external state managers. Prop drilling is not inherently wrong for shallow trees but becomes a maintenance problem at depth.

Props
The read only inputs to a React component, a plain JavaScript object containing all attributes passed to the component in JSX. Components must not modify their own props. Separating props (external interface) from state (internal memory) is the foundation of React's component model.

R.

React Compiler
A build time tool (formerly "React Forget") that statically analyses React component code and automatically inserts the equivalent of memo, useMemo, and useCallback where it is safe to do so. This eliminates most manual memoization while preserving correct semantics. React Compiler v1.0 was released in October 2025; it is compatible with React 17 and above. When the compiler is active, hand written memoization is largely redundant.

React Testing Library (RTL)
A testing utility that renders components into a real (jsdom) or simulated DOM and provides queries that find elements the way a user would, by role, label text, placeholder, or visible text. RTL encourages testing behaviour over implementation details (avoiding querying by component internals), making tests more resilient to refactors.

React.memo
A higher order component that wraps a function component and skips re rendering if its props have not changed (compared by shallow reference equality). Equivalent to PureComponent for function components. Accepts an optional custom comparison function as a second argument. With the React Compiler, explicit React.memo wrapping is largely automatic.

Reconciliation
The process by which React compares the previous element tree with the newly returned element tree and determines what changes to apply to the host environment. React uses a heuristic O(n) algorithm rather than a fully general tree diff: it compares elements of the same type at the same position, and uses key props to match list items. See also Diffing, Fiber.

Re render
A new invocation of a component function triggered by a state change, a prop change, or a context value change. Re renders are how React keeps the UI in sync with state. React does not directly mutate the DOM on every re render; it diffs the new output against the old and applies only the delta. See also Bailout, Batching.

Re render storm
A performance pathology where a state or context change triggers an excessive cascade of unnecessary re renders, often because context values are new object or array references on every render, or because a parent re renders many children that individually call expensive effects. Remedies include memoizing context values, splitting contexts, and using React.memo or the React Compiler.

Referential equality
JavaScript's default comparison for objects and functions: two values are equal only if they point to the exact same memory reference. React relies on referential equality when comparing dependency arrays and props in useMemo, useCallback, and React.memo. Creating a new object or function literal on every render creates a new reference even if the contents are identical, defeating memoization.

Render phase
The first phase of a React render cycle, where React calls component functions to produce new element trees. The render phase is pure (no side effects) and may be interrupted or restarted in concurrent mode. See also Commit phase.

Render prop
A pattern where a component accepts a function as a prop and calls that function to produce its rendered output, passing internal data as arguments. Enabled flexible code reuse before hooks. Example. Largely superseded by custom hooks but still used in some cases (e.g., 's Controller).

Rules of Hooks
Two constraints enforced by React (and the linter): (1) Only call hooks at the top level, not inside conditionals, loops, or nested functions. (2) Only call hooks from React function components or custom hooks, not from plain JavaScript functions. These rules ensure hook call order is stable across renders, which is how React associates each hook call with its internal slot.

S.

Server Action
The older term for a Server Function callable from client code. As of 2024 the React team renamed the concept to "Server Functions" to distinguish between those called from Server Components and those called from Client Components, but the term "Server Action" remains common in frameworks like Next.js.

Server Component (RSC)
A component that runs exclusively on the server (or at build time) and never ships its code to the browser. Server Components can directly access databases, file systems, and server only APIs, and can await async data without useEffect. They cannot use state, effects, or browser APIs. Server Components are stable in React 19 and are the default in frameworks like Next.js App Router.

Server Function
An async function marked with that executes on the server but can be called from Client Components. When called from a Client Component, the browser sends a serialised request to the server, the function runs there, and the result (or thrown error) is returned. Enables mutations and form actions without manual API routes.

Server state vs. client state
A conceptual distinction between data that lives on the server (fetched from a database or API, cached, and synchronised) and data that is purely local to the browser session (UI toggles, form input, modal open/closed). React Server Components model server state as async data fetched during render; libraries like TanStack Query manage the caching and synchronisation of server state in Client Components.

State
A component's private memory, data that persists across renders and triggers a re render when updated. State is local and encapsulated; it cannot be read or changed by other components unless explicitly exposed through props or context. In function components, state is managed with the useState or useReducer hooks.

Strict Mode
A development only wrapper  that activates additional checks and intentionally double invokes render functions and effects to help detect side effects, deprecated APIs, and unexpected mutations. Strict Mode has no effect in production builds.

Streaming SSR
A server side rendering technique where HTML is sent to the browser incrementally as it is produced, rather than waiting for the entire page to be ready. React uses renderToPipeableStream (Node.js) or renderToReadableStream (edge runtimes) to stream HTML, allowing the browser to display content and load scripts sooner. boundaries act as streaming checkpoints: React flushes the fallback immediately, then streams the real content when it resolves.

Suspense
A built in React component  that catches "suspended" children, components that have signalled they are not yet ready to render (by throwing a Promise or using React.lazy). Suspense renders the fallback while waiting and swaps in the real content when it resolves. In React 19, when a component suspends, React immediately commits the fallback without waiting for sibling trees, improving perceived performance. Suspense works with React.lazy, data libraries that integrate with it, and Server Components.

T.

Tree
The hierarchical structure of React elements and components that represents the UI. React maintains two trees internally during reconciliation: the "current" tree (what's on screen) and the "work in progress" tree (what's being computed). After the commit phase the work in progress tree becomes the current tree.

U.

use API
A React API (stable in React 19) that reads the value of a resource, either a Promise or a Context, inside a component. Unlike hooks, use can be called conditionally and inside loops. When passed a Promise, it integrates with Suspense: the component suspends until the Promise resolves. When passed a Context object, it reads the current context value (equivalent to useContext but callable anywhere).

directive
A string literal placed at the very top of a file that marks all exports from that file as Client Components (or client side entry points). The React bundler uses this to determine the client/server split. Any component that uses state, effects, or browser APIs must be in a file or a file imported by one.

directive
A string literal placed at the top of an async function or an entire file to mark the function(s) as Server Functions. When called from a Client Component, the runtime serialises the arguments, executes the function on the server, and returns the serialised result. Server Functions are the foundation of Server Actions and form mutation patterns in RSC capable frameworks.

useActionState
A hook that wraps an async Action function and returns. It manages the pending state, the last result, and error handling for that action. Similar to useReducer but designed for async side effects triggered by user actions such as form submissions. Defined in react (not ).

useCallback
A hook that memoizes a function reference, returning the same function object across renders as long as its dependencies have not changed. Useful when passing callbacks to memoized child components or including functions in effect dependency arrays. With the React Compiler, explicit useCallback is largely automated.

useContext
A hook that reads the current value of a React context. The component re renders whenever the nearest Provider above it updates its value. Replaces the legacy Context consumer render prop pattern.

useDeferredValue
A hook that accepts a value and returns a "deferred" copy that lags behind the original during high priority renders. React processes urgent updates (e.g., typing) immediately and schedules the deferred re render at lower priority, making the UI feel responsive. The deferred render is interruptible, if a newer value arrives, React abandons the in progress deferred render and restarts.

useEffect
A hook for synchronising a component with an external system, network requests, subscriptions, timers, or direct DOM manipulation. The callback runs after the commit phase. Dependencies control when it re runs; returning a cleanup function handles teardown. Avoid useEffect for deriving state from props or for event handling; prefer useLayoutEffect when synchronous DOM measurements are required.

useFormStatus
A React DOM hook (imported from ) that returns describing the status of the nearest enclosing submission. Useful for disabling submit buttons or showing loading indicators in design system components that do not own the form element directly.

useImperativeHandle
A hook that customises what value is exposed on a ref attached to a component, used in conjunction with forwardRef (React 18 and earlier) or the ref prop (React 19). Allows a component to expose a limited imperative API, e.g., without leaking its full DOM node.

useLayoutEffect
A hook with the same signature as useEffect but fires synchronously after DOM mutations are applied and before the browser paints. Use it when you need to read layout (e.g., element dimensions) and synchronously re render before the user sees anything. On the server it degrades to useEffect semantics.

useMemo
A hook that memoizes the result of an expensive computation, recomputing it only when listed dependencies change. Returns the cached value on subsequent renders. Should be used for genuinely expensive calculations, not as a default optimisation. The React Compiler handles most memoization automatically.

useOptimistic
A hook that lets a component display an optimistic (immediately assumed successful) version of state while an async operation is pending. Accepts the current state and an update function; returns. When the operation completes (or fails), the real state takes over. Example: showing a message as "Sent" immediately, then confirming or reverting.

useReducer
A hook that manages complex or multi step state with a reducer function, identical in spirit to Redux reducers. Returns. Preferred over useState when the next state depends on the previous state in non trivial ways, or when multiple related state values must update together.

useRef
A hook that returns a mutable container whose mutations do not trigger re renders. Two main uses: (1) holding a reference to a DOM node or child component instance; (2) storing a mutable value that should persist across renders without causing them, e.g., timers, previous prop values, or flags.

useTransition
A hook that returns. Wrapping a state update in startTransition marks it as a non urgent transition; React can interrupt or defer it in favour of more urgent updates (e.g., user input). isPending is true while the transition is in progress, allowing a loading indicator without a full Suspense fallback. In React 19, startTransition can accept async functions (Actions), managing pending state automatically.

useState
The most common hook for adding local state to a function component. Returns. Calling setter with a new value schedules a re render. The setter can accept a value or an updater function (preferred when the new value depends on the old one). Initial state can be a value or a lazy initialiser function.

Uncontrolled component
A form element that maintains its own value in the DOM rather than in React state. Accessed via ref using ref.current.value. Simpler for one off reads (e.g., a single submit handler) but harder to validate, synchronise, or pre fill from state. Contrast with Controlled component.

V.

Virtual DOM
A colloquial term for the in memory tree of React elements that React maintains and diffs before touching the real DOM. "Virtual DOM" is not an official React term, but the concept underlies reconciliation: React works against a lightweight JavaScript representation of the UI, computes the minimal diff, and applies it to the actual browser DOM in the commit phase. In React Native, the same model targets native host views instead of DOM nodes.

W.

Work loop
React's internal scheduler loop that processes Fiber work units. In concurrent mode the work loop is interruptible: React can yield to the browser between units of work, enabling smooth frames even during heavy tree updates.


Part 29. Documentation.

React, Reference.
Original reference written to mirror the scope of this skill's lesson ladder. Authoritative source: react.dev (https://react.dev/learn) and the API reference (https://react.dev/reference/react).

JSX and the component model.

A React component is a function that takes props and returns a description of UI (a React element tree). JSX is sugar for React.createElement/jsx calls, becomes a call producing a plain object, not DOM. Components must start with a capital letter (lowercase is treated as a host/DOM tag). Rendering is declarative: you describe what the UI should look like for the current state, and React figures out the DOM operations.

Keep components pure during render: no side effects, no mutation of props/state/module variables, same inputs becomes same JSX. Side effects belong in event handlers or effects.

Props and composition.

Props are the read only inputs to a component; data flows one way, parent becomes child. Composition (passing elements via children or render props) is React's answer to most reuse problems, prefer it over inheritance, which React doesn't use. Lifting state up (moving shared state to the closest common ancestor) coordinates sibling components.

State and events.

useState returns the current value and a setter. State updates are asynchronous and batched, calling the setter schedules a re render; reading the variable immediately after still sees the old value. Use the functional updater when the next value depends on the previous, especially across multiple updates in one handler. State should be treated as immutable: replace objects/arrays, never mutate in place. Event handlers receive synthetic events; React uses delegation under the hood but the API matches the DOM.

Effects and the lifecycle.

useEffect runs after the browser paints, for synchronizing with external systems (subscriptions, network, DOM measurements, non React widgets). The dependency array controls re runs: = after mount, = when a/b change, omitted = every render. Return a cleanup function to tear down subscriptions/timers, it runs before the next effect and on unmount. In React 18+ Strict Mode, effects mount becomes unmount becomes remount in dev to surface missing cleanup.

Hooks, deeply, and the rules.

Hooks are functions starting with use that hook into React features. Two rules, enforced by lint: call hooks only at the top level (never in conditions, loops, or nested functions) and only from React functions. The reason is that React tracks hook state positionally by call order. Core hooks: useState, useReducer (for complex/related state transitions), useRef (mutable box that doesn't trigger renders; also DOM refs), useMemo/useCallback (cache values/functions across renders), useContext, useLayoutEffect (runs synchronously before paint, for measurements that must avoid flicker), useId, useTransition, useDeferredValue, and use (read a promise/context, React 19).

When NOT to use effects.

A major modern theme. Don't use effects to: transform data for rendering (compute it during render, memoize if expensive); reset state on prop change (use a key); handle user events (put logic in the handler); or sync state that could be derived. Effects are for synchronizing with systems outside React. Overusing them causes extra renders, waterfalls, and bugs.

Rendering, reconciliation, and keys.

When state changes, React re renders the component and diffs the new element tree against the previous one (reconciliation). It reuses DOM nodes where the element type matches at the same position; differing types unmount and remount. Keys give list children a stable identity across renders so React can match, reorder, and preserve their state, use stable IDs, never array indices for dynamic lists. Changing a component's key is the deliberate way to force a full remount and reset its state.

State architecture, context, and tradeoffs.

Keep state as local as possible; lift only what's shared. useContext distributes values without prop drilling but any context value change re renders all consumers, split contexts by update frequency, memoize provider values, or reach for a store (Zustand, Redux Toolkit, Jotai) when you need selectors and fine grained subscriptions. Server cache state (data from APIs) is a different problem than client UI state, use TanStack Query / RTK Query rather than stuffing it into context.

Concurrency, Suspense, and performance.

React 18's concurrent renderer can interrupt, pause, and resume rendering. useTransition marks updates as non urgent so typing stays responsive while an expensive list re renders; useDeferredValue lets a value lag behind. Suspense lets a component "wait" for async work and show a fallback, composing loading states declaratively. Performance levers: avoid unnecessary renders (React.memo, stable callbacks, state colocation), virtualize long lists, and use the React DevTools Profiler before optimizing. React 19's compiler can auto memoize, reducing manual useMemo/useCallback.

Server Components and app architecture.

React Server Components (RSC) render on the server, never ship their JS to the client, and can access server resources directly (DB, filesystem), they reduce bundle size and let you fetch data without a round trip. They interleave with Client Components, which provide interactivity and state. Server Actions  let client code invoke server functions for mutations. Frameworks (Next.js App Router) orchestrate the RSC payload, streaming, and caching. The architectural shift: think in terms of where code runs (server vs client boundary) as a first class design decision.
