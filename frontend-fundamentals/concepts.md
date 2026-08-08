# Frontend Fundamentals — The Mental Models Beneath the Framework

A guided ladder from the browser's raw machinery to architecting a UI at scale. Each rung names a concept cluster, orients you, and gives a concrete handle — a small deliverable that forces the thinking. Work them in order. The throughline: a frontend is a *projection of state onto a screen that a human can change*, and everything here is about controlling that projection. Nothing is tied to React, Vue, or any framework — these are the ideas the frameworks are built on top of, the ones that stay true when you switch.

---

## Rung 1 — [Beginner] The Document and the DOM

**Cluster: What the browser actually builds and mutates**

Before frameworks, there is the document. The browser parses HTML into the DOM — a live tree of nodes that *is* the page. Everything visual is a consequence of that tree plus its styles. "Updating the UI" always means, underneath every abstraction, mutating that tree. The DOM is also the slow part: it's a large, stateful, browser-owned structure, and touching it has costs that frameworks spend enormous effort minimizing. Understanding that the DOM is the real, mutable thing — and that your framework's job is to keep it in sync with your data — demystifies everything above it.

**Handle:** With no framework, write a tiny page that renders a list from a JavaScript array and adds an item on button click — first by setting `innerHTML` (blowing away and rebuilding the tree), then by creating and appending a single node. Write two sentences on the difference in what the browser had to do.

---

## Rung 2 — [Beginner] The Render Pipeline

**Cluster: How pixels actually get on screen**

The browser turns the DOM and CSS into pixels through a pipeline: parse → build the DOM and CSSOM → layout (compute every box's geometry) → paint (fill in pixels) → composite (assemble layers onto the screen). Changing different things re-triggers different amounts of this pipeline: changing geometry forces *layout* (reflow, expensive); changing color forces *paint*; changing transform/opacity can be handled by the *compositor* alone (cheap). Why some UIs feel buttery and others janky is almost always a story about which stage you're forcing the browser to redo, and how often.

```mermaid
flowchart TD
    A["Change geometry<br/>(e.g. top, left, width)"] --> B[Layout / Reflow]
    B --> C[Paint]
    C --> D[Composite]
    E["Change color<br/>(e.g. background)"] --> C
    F["Change transform / opacity"] --> D
```
*Geometry changes force the whole pipeline; transform and opacity changes skip straight to the compositor.*

**Handle:** Take a simple animation done by animating `top`/`left` (which forces layout every frame) and rewrite it to animate `transform: translate` (compositor-only). Describe which pipeline stages each version triggers per frame and why one can hold 60fps while the other drops frames.

---

## Rung 3 — [Novice] The Client Event Loop

**Cluster: Why the UI freezes, and how async really works**

The browser runs your JavaScript on a single main thread that *also* does layout, paint, and event handling. That thread runs an event loop: pull a task, run it to completion, drain the microtask queue, maybe render, repeat. Two consequences dominate frontend life: (1) any long-running synchronous JS *blocks rendering and input* — the page freezes — because the thread can't paint while it's busy; and (2) async (promises, `await`, timers, fetch) doesn't mean parallel — it means "resume later on the same thread." Mastering the order of tasks, microtasks, and render frames is what lets you keep an interface responsive.

```mermaid
flowchart TD
    A[Run current task to completion] --> B[Drain microtask queue]
    B --> C{"More microtasks queued<br/>during drain?"}
    C -->|Yes| B
    C -->|No| D["Maybe render a frame<br/>(layout, paint)"]
    D --> E[Pull next task from queue]
    E --> A
```
*Every microtask, including ones queued by other microtasks, drains before the browser gets a chance to render a frame.*

**Handle:** Predict the exact output order of a snippet mixing `console.log`, `setTimeout(…, 0)`, `Promise.resolve().then()`, and an `await`. Run it, reconcile any surprises, and write the rule you derived for task vs microtask ordering. Then identify one place in real code where a long synchronous loop would jank the UI, and how you'd break it up.

---

## Rung 4 — [Novice] State as the Single Source of Truth

**Cluster: Where the truth lives, and deriving the rest**

The central idea of modern UI: keep one authoritative copy of state, and treat what's on screen as a *derivation* of it, not a second copy you hand-sync. Bugs explode when the same fact lives in two places (the variable says logged-in, the DOM still shows "Sign in") and they drift. The discipline is to identify the *minimal* source state, derive everything else (don't store what you can compute), and make the UI a pure function of that state. This rung is the conceptual heart of why declarative frameworks exist — they automate the "keep the screen in sync with the truth" job you'd otherwise do by hand.

**Handle:** Take a small feature (e.g., a filtered, sorted list with a "select all" checkbox). Identify the *minimal* source state and list everything that should be *derived* rather than stored. Point out one piece of state that, if duplicated, would be a classic source of drift bugs.

---

## Rung 5 — [Intermediate] Declarative UI and Reconciliation

**Cluster: Describing UI as a function of state**

Imperative UI says *how* to mutate the DOM step by step ("find this node, change its text, toggle that class"). Declarative UI says *what* the UI should look like for the current state ("given state S, the screen is this"), and a runtime figures out the minimal DOM mutations to get there. That runtime job — diffing the desired output against the current DOM and applying only the differences — is *reconciliation* (the virtual-DOM diff, or a compiler's dependency tracking). Understanding reconciliation explains keys, why identity matters, why "derive don't mutate," and where re-render performance problems come from — across every framework that uses the idea.

```mermaid
flowchart TD
    subgraph Before["Before reorder"]
        B0["index 0: Row A<br/>(input focused)"]
        B1["index 1: Row B"]
    end
    subgraph After["After reorder, keyed by index"]
        A0["index 0: Row B<br/>(inherits the focus!)"]
        A1["index 1: Row A"]
    end
    B0 -.->|"same key: 0"| A0
    B1 -.->|"same key: 1"| A1
```
*The runtime matches nodes by key, not by identity, so with index keys the focus state jumps to whichever row now sits at index 0.*

**Handle:** Explain, for a list that reorders, why a stable `key`/identity per item lets the runtime *move* nodes instead of destroying and recreating them — and construct a concrete case where using the array index as the key produces a visible bug (e.g., a focused input or checkbox state attaching to the wrong row).

---

## Rung 6 — [Intermediate] Data Flow and Server State

**Cluster: The async truth that lives somewhere else**

Most real UIs are windows onto state that lives on a server. That changes the problem: the truth is *remote, asynchronous, and can be stale*. "Server state" behaves differently from local UI state — it needs fetching, loading and error representations, caching, invalidation, and reconciliation with optimistic local changes. Conflating the two (storing server data in the same place and way as a toggle's on/off) is a major source of frontend complexity. The mature model separates *server cache* (fetched, cached, revalidated) from *client state* (ephemeral UI like "is this menu open"), and treats every fetch as a small distributed-systems problem with a happy path *and* loading/error/stale paths.

```mermaid
flowchart TD
    Fetch[Fetch triggered] --> Loading[Loading]
    Loading -->|"success, empty result"| Empty[Empty]
    Loading -->|"success, has data"| HasData[Has data]
    Loading -->|failure| Error[Error]
    HasData -->|"data ages out"| Stale[Stale]
    Stale -->|revalidate| Refetching[Refetching]
    Refetching -->|success| HasData
    Refetching -->|failure| Error
```
*A screen backed by server state has to represent all of these, not just "has data."*

**Handle:** For one screen that loads remote data, enumerate every state it can be in beyond "has data": loading, empty, error, refetching, and stale-while-revalidating. Sketch what the UI shows in each. Then identify which of its state is genuinely *server cache* vs genuinely *client* state, and why mixing them would hurt.

---

## Rung 7 — [Advanced] Component Design and Composition

**Cluster: Drawing boundaries in a UI**

Components are the frontend's modules, so coupling and cohesion (SE-fundamentals Rung 3) apply directly. The recurring skills: separating components that *hold state and orchestrate* from components that just *render what they're given* (container/presentational, or "smart/dumb"); designing a component's props as its interface/contract (SE-fundamentals Rung 5); composing behavior by nesting and passing children rather than building god-components with thirty props; and lifting state to the lowest common owner rather than scattering or globalizing it. Good component design is what keeps a UI codebase changeable as it grows; bad component design is why one is terrifying to touch.

**Handle:** Take a bloated component (many responsibilities, many props, fetching + state + rendering tangled). Redraw its boundaries: which part should own state, which should be a pure presentational child, what the prop contract of each becomes. Note one prop that was really a "control flag" (SE Rung 3 control coupling) and how composition removes it.

---

## Rung 8 — [Advanced] Perceived vs Actual Performance

**Cluster: Fast, and feeling fast — two different problems**

Frontend performance has two faces. *Actual* performance is measurable work: bytes shipped, JS parsed and executed, the cost of renders, layout thrashing (Rung 2), main-thread blocking (Rung 3). *Perceived* performance is how fast it *feels*: time to first meaningful paint, responsiveness to input, the absence of jank, skeletons instead of spinners, optimistic updates that respond instantly. They're related but distinct — a technically fast app can feel slow (blank screen then everything at once) and a technically heavier app can feel instant (progressive reveal, immediate feedback). The toolkit: measure with the right instruments (Core Web Vitals, flame charts), reduce the JS that blocks the main thread, split and defer what isn't needed now, and design the *waiting experience* deliberately.

**Handle:** For a slow interaction, separate the actual-performance levers (bundle size, render cost, blocking work, layout thrashing) from the perceived-performance levers (optimistic update, skeleton, prioritizing the visible, deferring offscreen work). Propose one fix from each column and predict its effect on a specific metric (e.g., INP, LCP).

---

## Rung 9 — [Expert] Accessibility and the Platform Contract

**Cluster: The UI as something everyone can operate**

The web platform comes with a contract: native elements carry built-in semantics (a `<button>` is focusable, announces itself to a screen reader, fires on Enter/Space, works without a mouse) that assistive technology and the browser rely on. Accessibility is mostly the discipline of *honoring that contract* rather than re-inventing it — using the right element, preserving keyboard operability and focus management, conveying state through proper semantics/ARIA, and respecting user preferences (reduced motion, contrast). It's an expert rung not because the APIs are hard but because doing it well requires understanding the platform's machinery deeply enough to know when you're breaking a contract the rest of the stack depends on — and it makes you a better engineer because it forces precise thinking about what a component *is*, not just how it looks.

**Handle:** Take a custom control built from `<div>`s (e.g., a fake dropdown or toggle). List every part of the platform contract it broke (focusability, keyboard operation, role/state announcement, the `<label>` association). Rebuild it on the right native elements / ARIA so it works by keyboard and screen reader, and note what you got "for free" by honoring the platform.

---

## Rung 10 — [Master] Scaling a UI Codebase

**Cluster: Frontend architecture as a system of decisions**

The capstone composes everything below into choices that hold up across many engineers and years. Rendering strategy (client vs server vs static vs streaming) is an architecture decision with real tradeoffs (frontend-architecture-tradeoffs covers this terrain). A design system / component library turns ad-hoc components into a governed, consistent, accessible vocabulary — raising cohesion and reuse across teams. State architecture decides what's local, what's shared, what's server cache, and what's URL state, so the app doesn't collapse into global-state spaghetti. Module and ownership boundaries (and sometimes micro-frontends) decide how teams work without colliding (Conway's Law). Mastery is making these cohere — a rendering choice, a state model, and a component architecture that reinforce rather than fight each other — and defending the whole to skeptical peers.

**Handle:** For a non-trivial app, write a one-page frontend architecture sketch: the rendering strategy and why; the state model (local / shared / server-cache / URL) and where each kind lives; the component/design-system boundary; and the team-ownership seams. Call out one place where two choices could conflict and how you reconciled them.
