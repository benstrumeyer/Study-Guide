# Component Design and Composition

> **The core mental move**: components are the frontend's modules, so coupling and cohesion govern them. Separate the parts that *own state and orchestrate* from the parts that *just render*, design props as a contract, and build behavior by composing small pieces — not by configuring god-components with thirty props.

**Tier:** Advanced  ·  **Lesson handle:** Take a bloated component (many responsibilities, many props, fetching + state + rendering tangled). Redraw its boundaries: which part owns state, which is a pure presentational child, what each one's prop contract becomes. Note one prop that was really a control flag and how composition removes it.

---

## Intuition

Everything in SE-fundamentals Rung 3 (coupling and cohesion) applies to components, because **components are just the frontend's modules.** A component has an inside (its state, its markup, its logic) and an outside (its props — its interface). The same forces that make any module good or bad make components good or bad: a component with high cohesion does one clear job; a component with low coupling depends on little and is easy to move and reuse. "This component is a nightmare to change" is, almost always, the same complaint as "this module has low cohesion and high coupling" — just wearing a UI costume.

What makes component design feel like its own skill is the specific *shapes* that recur in UIs and the specific *tools* (props, children, state-lifting) you compose with. A handful of patterns come up constantly: the split between components that *think* (hold state, fetch, orchestrate — Rung 6's server state often lives here) and components that *show* (take data via props and render it); designing props as a clean contract (SE-fundamentals Rung 5) rather than an ever-growing pile of flags; composing via *children* and *slots* so a component is open to content it didn't anticipate; and lifting state to exactly the right owner so it's neither scattered nor needlessly global.

Get these right and a UI codebase stays changeable as it grows to hundreds of components and many engineers. Get them wrong — god-components doing everything, props multiplying to configure every variation, state flung into a global store because passing it was annoying — and the codebase becomes the thing everyone's afraid to touch. This rung is coupling/cohesion, made concrete for the frontend.

---

## What's Actually Happening

### Container vs presentational: separating "think" from "show"

A durable distinction (variously called container/presentational, smart/dumb, or stateful/pure):
- **Presentational components** take everything they need as props and just *render* — they hold no business state, do no fetching, have no idea where their data came from. A `<UserCard user={...} onMessage={...} />` that displays a user and calls a callback. They're trivially reusable, trivially testable (props in, markup out — SE Rung 7's pure functions), and don't care about your data layer.
- **Container/stateful components** own state, fetch data (Rung 6), wire things together, and pass data down to presentational children. They're the "thinking" layer.

The value of the split is that it concentrates the volatile, hard-to-test parts (state, effects, data fetching) in a few orchestrating components and keeps the bulk of your UI as pure, reusable, testable rendering. It's literally SE-fundamentals Rung 7 (push I/O to the edges, keep a pure core) applied to the component tree. The split needn't be dogmatic — modern hooks let a component do both — but the *instinct* to separate "what data and logic" from "how it looks" is what keeps components cohesive.

### Props are the component's contract

A component's props are its interface (SE-fundamentals Rung 5), and they deserve the same care: design them from the *caller's* perspective, make the common case easy and misuse hard, and keep the surface small. Signs the contract is degrading:
- **Too many props** (a dozen+), especially many booleans — a cohesion smell. The component is probably doing several jobs that want to be separate components.
- **Control-flag props** — booleans/enums that switch the component's *internal behavior or rendering mode* (`<Button isPrimary isLarge withIcon iconLeft loading outlined>`). These are SE-fundamentals Rung 3's *control coupling* in UI form: the caller must know the component's internal modes, and the component becomes a tangle of conditionals serving every variant.
- **Props that are never used together** — a sign two different components are crammed into one (interface segregation, SE Rung 9).

### Composition over configuration

The frontend's version of "composition over inheritance" (SE-fundamentals Rung 9) is **composition over configuration**: instead of one component with many flags to cover every variation, build small pieces and *compose* them, passing content via children/slots. Compare:

- *Configuration (flag soup):* `<Dialog title="…" body="…" showCancel cancelText="…" showConfirm confirmText="…" confirmColor="red" icon="warning" />` — every new need adds a prop; the component grows conditionals forever.
- *Composition:* `<Dialog>` exposes structural slots and you *compose* what goes in them: `<Dialog><Dialog.Title>…</Dialog.Title><Dialog.Body>…</Dialog.Body><Dialog.Footer><Button>Cancel</Button><Button variant="danger">Delete</Button></Dialog.Footer></Dialog>`. The dialog owns layout/behavior (focus trap, backdrop); the caller composes arbitrary content. New needs require *no new props* — you just put different children in. This is dramatically more flexible and keeps each piece cohesive.

Passing components/elements as children (or render props, or slots) is the key move that converts a rigid configurable box into a flexible container.

### Lifting state to the right owner

When two components need the same state, it must live in their **lowest common ancestor** — "lift state up" to the nearest component that contains both, and pass it down. Put it too low and siblings can't share it; put it too high (or in a global store) needlessly and you've created coupling — now a far-away component is entangled with this state, and everything in between may have to pass it through (**prop drilling**). The discipline: state lives at the *lowest* point that can serve all its consumers. Reach for context/global stores not by default but when prop-drilling depth or genuinely cross-cutting state (theme, current user, server cache — Rung 6) justifies it. Reflexively globalizing state is the frontend's version of shared-mutable-global coupling (SE-fundamentals Rung 3).

### Prop drilling vs context vs global — a coupling spectrum

These are points on a coupling/locality tradeoff:
- **Prop drilling** keeps data flow explicit and traceable but couples intermediate components to data they don't use (passing it through).
- **Context / dependency injection** lets deep consumers read shared state without threading it through every level — good for genuinely cross-cutting concerns, but overuse hides data flow and can cause broad re-renders.
- **Global store** is the loosest — anything can read/write — which is powerful and dangerous (the global-state coupling trap). 
The skill is matching the mechanism to how truly shared the state is, rather than defaulting to the most global option because it's convenient.

```mermaid
flowchart LR
    A["Prop drilling<br/>(explicit, but threads data through components that don't use it)"] --> B["Context / DI<br/>(deep consumers read directly)"] --> C["Global store<br/>(anything can read or write)"]
```

*Locality is tightest on the left; coupling gets looser moving right.*

---

## The Workflow (copy this)

To design or fix component structure:

**Step 1: Name each component's one job.** If you can't state a component's responsibility in one phrase, it's likely low-cohesion and wants splitting (SE Rung 3).

**Step 2: Separate think from show.** Identify which components should own state/fetch/orchestrate and which should be pure presentational (props in, markup out). Push state and effects toward a few containers; keep the leaves pure.

**Step 3: Audit the props as a contract.** Too many props? Many booleans? Control flags switching internal modes? Props never used together? Each is a smell — split the component or replace flags with composition.

**Step 4: Replace configuration with composition.** Where a component has flags to cover variations, expose slots/children and let callers compose content instead. New variations should need new *children*, not new *props*.

**Step 5: Place state at the lowest common owner.** For each piece of state, find the lowest component containing all its consumers and put it there. Don't globalize for convenience; reach for context/store only when sharing breadth or drilling depth justifies it.

**Step 6: Check coupling of the result.** Each component should depend on little and be understandable/reusable on its own. A presentational component shouldn't know about your API; a container shouldn't hard-code presentation it could delegate.

---

## Produce the Artifact

The artifact is a **boundary redraw** of a bloated component. Worked example: a `<UserDashboard>` that does everything.

**Before (the god-component):** `<UserDashboard userId={id} />` internally: fetches the user, fetches their posts, holds `isEditing`, holds the edit-form draft, holds which tab is active, renders the header, the tabs, the post list, the edit form, *and* an empty/loading/error state — ~400 lines, fetching + state + presentation tangled. Its only prop is `userId`, but inside it's a knot, and it can't be tested without mocking the whole data layer (SE Rung 7), reused anywhere, or changed without fear.

**Redrawn boundaries:**

- **`<UserDashboardContainer userId>`** — *container/think.* Owns the server-cache reads (Rung 6: `user` and `posts` queries, with their loading/empty/error states) and the genuinely-shared client state (active tab). Orchestrates; renders little itself. Passes plain data down.
- **`<DashboardLayout header tabs content>`** — *presentational.* Pure structural composition via slots; knows nothing about users or fetching. Arranges whatever it's given.
- **`<UserHeader user onEdit>`** — *presentational.* Props in, markup out; trivially testable and reusable.
- **`<PostList posts>`** — *presentational.* Renders posts (including its own empty state for "no posts"); doesn't fetch.
- **`<EditProfileForm user onSave onCancel>`** — *presentational + local state.* Owns *only* its own draft state (genuinely local, lives at the lowest owner — the form). Calls `onSave` with the result; doesn't know how saving works.

```mermaid
flowchart TD
    A["UserDashboardContainer<br/>(owns state, fetches)"] --> B["DashboardLayout<br/>(structural slots)"]
    B --> C["UserHeader<br/>(user, onEdit)"]
    B --> D["PostList<br/>(posts)"]
    B --> E["EditProfileForm<br/>(user, onSave, onCancel)"]
```

*The container owns state and fetching; every component below it just renders what it's given.*

**The prop contracts now:** each leaf takes the minimal data it renders plus callbacks for actions. `<UserHeader>`'s contract is "give me a user and an onEdit; I show the header." That's a clean interface (SE Rung 5), testable with a fake user object and no mocks.

**The control-flag prop that composition removed (the deliverable's key point):** the original had `<UserDashboard ... mode="edit" | "view" />` (or an internal `isEditing` flag) that switched the whole component between rendering the profile and rendering the edit form — a **control flag** (SE Rung 3 control coupling): callers/internals had to know the "edit mode" exists and the component branched on it. With composition, there's no `mode` flag at all: the container simply *composes a different child* — it renders `<UserHeader>` normally and, when editing, renders `<EditProfileForm>` into the same content slot. The "mode" became *which component you compose*, not a flag a mega-component interprets. The conditional moved from inside a god-component (hidden, coupled) to an explicit composition choice in the container (visible, decoupled), and each rendered piece stays cohesive and independently testable.

```mermaid
flowchart TD
    subgraph Before["Before: control-flag prop"]
        M["UserDashboard<br/>mode='edit' | 'view'"] -->|"mode=view"| V["renders profile"]
        M -->|"mode=edit"| E["renders edit form"]
    end
    subgraph After["After: composition"]
        Ctr["Container"] -->|"editing=false"| H["compose UserHeader"]
        Ctr -->|"editing=true"| F["compose EditProfileForm"]
    end
```

*The conditional moves from a hidden internal flag to a visible composition choice in the container.*

**Result:** ~400 tangled lines become one thin container plus four pure, reusable, individually-testable presentational components — lower coupling, higher cohesion, changeable without fear. Pure SE-fundamentals Rung 3, realized in components.

---

## Pitfalls

### Pitfall 1: God-components

One component that fetches, holds all state, and renders everything is low-cohesion and untestable. The fix: split think from show; one job per component.

### Pitfall 2: Prop explosion / boolean flags

A dozen props, especially many booleans switching internal modes, is control coupling and a cohesion smell. The fix: split the component and/or replace flags with composition (slots/children).

### Pitfall 3: Configuration instead of composition

Adding a prop for every variation grows endless internal conditionals. The fix: expose structural slots and let callers compose content; new needs = new children, not new props.

### Pitfall 4: Reflexive global state

Throwing state into a global store/context because passing props is tedious creates broad coupling and surprise re-renders. The fix: place state at the lowest common owner; globalize only genuinely cross-cutting state.

### Pitfall 5: Prop drilling everything

Threading data through many uninterested intermediaries couples them to data they don't use. The fix: lift to the right level; use context for genuinely shared, cross-cutting values — a middle of the spectrum, chosen deliberately.

### Pitfall 6: Presentational components that know too much

A "dumb" component that reaches into the API or global store loses its reusability and testability. The fix: keep leaves pure — data and callbacks in via props only.

---

## Terms Used

- **Component** — the frontend's module: a UI unit with an inside (state/markup/logic) and an outside (props).
- **Presentational (dumb/pure) component** — renders from props only; no state/fetching; trivially reusable and testable.
- **Container (smart/stateful) component** — owns state, fetches, orchestrates, and passes data to presentational children.
- **Props** — a component's inputs and interface; its contract with parents (SE Rung 5).
- **Composition** — building UI by nesting and passing children/slots, rather than configuring one component with flags.
- **Control-flag prop** — a boolean/enum switching a component's internal mode; UI form of control coupling (SE Rung 3).
- **Lifting state** — moving shared state to the lowest common ancestor of its consumers.
- **Prop drilling** — passing data through intermediate components that don't use it; a coupling smell.
- **Context / global store** — mechanisms for sharing state without drilling; powerful but loosen coupling, so used deliberately.

---

## Going Deeper

**What to read next:**

- The React docs: "Thinking in React," "Sharing State Between Components" (lifting state), and "Passing Props to a Component" — framework-specific but the structural lessons are universal.
- Dan Abramov, "Presentational and Container Components" (and his later note softening it) — the origin and the nuance; read both.
- Kent C. Dodds, "Prop Drilling" and "Application State Management" — the clearest treatment of the drilling/context/global spectrum.

**Practice:**

Find your largest component. Write its responsibilities as a list (SE Rung 3). If it's more than one, draw the container/presentational split and the new prop contracts on paper before coding. Then find one boolean prop that switches a rendering mode and try to eliminate it with composition — it's the fastest way to feel the difference.

**Bridge to Rung 8:**

Well-structured components keep a codebase changeable — but do they keep it *fast*, and does "fast" even mean what you think? The next rung separates the two faces of frontend performance: the measurable work (bytes, renders, layout) and the felt experience (responsiveness, progressive reveal) — related, but solved with different levers.
