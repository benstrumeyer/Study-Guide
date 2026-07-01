# Frontend Fundamentals — Dictionary

> Every term used across the ladder, in plain English. Grouped loosely by where it first appears.

## The document (Rung 1)
- **DOM (Document Object Model)** — the browser's live, in-memory tree of nodes representing the page; mutating it changes what's shown.
- **Node / element** — a single item in the DOM tree (an element like `<div>`, or text); the unit you create, move, or remove.
- **Parsing** — the browser turning HTML text into the DOM tree (and CSS text into the CSSOM).
- **`innerHTML` vs node API** — replacing a subtree by re-parsing an HTML string vs surgically creating/appending individual nodes (cheaper, preserves untouched nodes).

## The render pipeline (Rung 2)
- **CSSOM** — the parsed model of CSS rules the browser combines with the DOM to compute styles.
- **Layout (reflow)** — computing the geometry (size/position) of every box; expensive, and re-triggered by geometric changes.
- **Paint** — filling in pixels (colors, text, shadows) for the laid-out boxes.
- **Composite** — assembling painted layers onto the screen, often on the GPU; `transform`/`opacity` changes can be done here alone.
- **Layout thrashing** — forcing repeated layout by interleaving DOM reads and writes in a loop; a common jank cause.
- **Critical rendering path** — the sequence of steps from receiving HTML/CSS/JS to first pixels; optimizing it speeds first paint.

## The event loop (Rung 3)
- **Main thread** — the single thread that runs your JS *and* layout/paint/event handling; if it's busy, the page can't respond or render.
- **Event loop** — the cycle of running a task to completion, draining microtasks, optionally rendering, and repeating.
- **Task (macrotask)** — a unit of work like a timer callback or an event handler; one runs fully before the next.
- **Microtask** — a higher-priority callback (promise `.then`, `await` continuation) drained completely after each task, before rendering.
- **Blocking** — long synchronous JS that prevents rendering and input until it finishes (the page "freezes").
- **Async ≠ parallel** — async work resumes later on the *same* thread; it doesn't run simultaneously (that's Web Workers).

## State (Rung 4)
- **Source of truth** — the single authoritative copy of a piece of state; everything else derives from it.
- **Derived state** — values computed from source state (a filtered list); should be computed, not stored, to avoid drift.
- **State drift** — bugs from the same fact stored in two places that fall out of sync.
- **Minimal state** — the smallest set of facts from which everything else on screen can be derived.

## Declarative UI (Rung 5)
- **Imperative UI** — code that says *how* to mutate the DOM step by step.
- **Declarative UI** — code that describes *what* the UI should be for the current state; the runtime computes the mutations.
- **Reconciliation** — the runtime diffing the desired UI against the current DOM and applying only the differences.
- **Virtual DOM** — an in-memory description of the desired UI that some frameworks diff to compute minimal real-DOM changes.
- **Key / identity** — a stable per-item identifier that lets the runtime match items across renders and move (not recreate) nodes.
- **Re-render** — recomputing a component's desired output when its state/inputs change.

## Data flow (Rung 6)
- **Server state / server cache** — data owned by a server, fetched into the client, that can be stale and needs caching/revalidation.
- **Client state** — ephemeral UI state owned by the client (is a menu open, a form's draft value).
- **Loading / error / empty states** — the non-happy UI states every async read can be in.
- **Optimistic update** — updating the UI immediately as if a mutation succeeded, then reconciling with the server result.
- **Stale-while-revalidate** — showing cached data instantly while refetching fresh data in the background.
- **Invalidation** — marking cached data as out of date so it's refetched.

## Components (Rung 7)
- **Component** — the frontend's module: a reusable unit of UI with its own contract (props) and possibly state.
- **Props** — the inputs/interface of a component; its contract with parents.
- **Container vs presentational** — components that own state/orchestrate vs components that purely render what they're given.
- **Composition** — building UI by nesting components and passing children/slots, rather than configuring one component with many flags.
- **Lifting state** — moving shared state up to the lowest common owner of the components that need it.
- **Prop drilling** — passing data through many intermediate components that don't use it; a coupling smell.

## Performance (Rung 8)
- **Actual performance** — measurable work: bytes, parse/execute time, render cost, blocking, layout thrashing.
- **Perceived performance** — how fast it *feels*: responsiveness, progressive reveal, immediate feedback.
- **Core Web Vitals** — Google's user-centric metrics: LCP (largest contentful paint), INP (interaction to next paint), CLS (cumulative layout shift).
- **Code splitting** — breaking the JS bundle so only what's needed now is loaded; defers the rest.
- **Skeleton** — a placeholder shaped like the coming content, perceived as faster than a spinner.
- **Hydration** — attaching client JS/behavior to server-rendered HTML so it becomes interactive.

## Accessibility (Rung 9)
- **Semantics** — the meaning a native element carries (a `<button>` is a button) that browsers and assistive tech rely on.
- **Assistive technology (AT)** — tools like screen readers that consume the page's semantics to convey it non-visually.
- **ARIA** — attributes that add roles/states/properties where native semantics are missing; a supplement, not a replacement, for the right element.
- **Focus management** — deliberately controlling which element is focused (e.g., moving focus into an opened dialog).
- **Keyboard operability** — every interactive control usable without a mouse.
- **`prefers-reduced-motion`** — a user preference that UIs should honor by reducing animation.

## Architecture (Rung 10)
- **Rendering strategy** — where/when HTML is produced: client-side (CSR), server-side (SSR), static (SSG), or streamed.
- **Design system** — a governed library of reusable, consistent, accessible components and tokens shared across teams.
- **State architecture** — the deliberate placement of each kind of state (local, shared, server-cache, URL).
- **URL as state** — storing shareable/bookmarkable state (filters, page) in the URL rather than only in memory.
- **Micro-frontends** — splitting a frontend into independently deployable pieces owned by different teams.
- **Conway's Law** — systems tend to mirror the communication structure of the teams that build them.
