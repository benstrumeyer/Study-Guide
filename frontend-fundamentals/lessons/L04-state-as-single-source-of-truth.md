# State as the Single Source of Truth

> **The core mental move**: keep one authoritative copy of each fact, and treat everything on screen as a *derivation* of it. The same fact stored in two places is a bug waiting to happen.

**Tier:** Novice  ·  **Lesson handle:** Take a small feature (a filtered, sorted list with a "select all" checkbox). Identify the *minimal* source state and list everything that should be *derived* rather than stored. Point out one piece of state that, if duplicated, would be a classic source of drift bugs.

---

## Intuition

In Rung 1 we saw the central tension of frontend work: your *data* (JavaScript values) and your *DOM* (what's on screen) are two separate things, and nothing keeps them in sync by default. This rung is about the discipline that tames that tension — and it's the single most important conceptual habit in modern UI development.

The discipline is: **designate one authoritative copy of each piece of state — the "source of truth" — and make everything else a derivation of it.** The number shown on screen isn't a separate fact you update; it's *derived* from the `count` variable. The "3 items selected" label isn't tracked independently; it's *computed* from which items are selected. The filtered list isn't a stored array you maintain alongside the full array; it's *derived* by filtering the full array whenever you need it.

Why does this matter so much? Because the alternative — storing the same fact in multiple places — creates the most common and most maddening category of UI bug: **drift**. You update the data but forget one of the places that displays it, and now the screen contradicts itself: the cart says "2 items" in the header but shows 3 in the list; you logged out but the avatar still shows; the checkbox is checked but the row isn't highlighted. Every one of these is two copies of one truth that fell out of sync. The single-source-of-truth discipline makes drift *structurally impossible*: if there's only one copy, there's nothing to drift from.

This is also exactly *why declarative frameworks exist* (Rung 5). They're machines built to automate "keep the screen derived from the state." But the discipline is yours to get right — a framework can't save you if you store the same fact in three pieces of state.

---

## What's Actually Happening

### Source state vs derived state

Draw a hard line between two kinds of values:
- **Source state** is a fact that can't be computed from anything else you have — it's an input, an authoritative truth. "The list of todos." "Which filter the user picked." "Whether the menu is open."
- **Derived state** is anything you can *compute* from source state. "The filtered todos" (= todos + filter). "The count of incomplete todos." "Whether the 'select all' box should appear checked" (= are all items selected?).

The rule: **store source state; compute derived state on demand; never store what you can derive.** Each stored copy of a derivable value is a copy you now have to remember to update in lockstep — and the one you forget is your next bug.

### Why derived-but-stored is the trap

Suppose you store both `todos` and a separate `incompleteCount`. Now every code path that changes a todo's completed status must *also* update `incompleteCount`. Add a new path (a bulk "mark all done" button) and forget to update the count, and the count is wrong — silently, until a user notices the header says "5 left" over an empty list. The bug isn't in the new feature; it's in the *duplication* that made the new feature responsible for maintaining a second copy. Had `incompleteCount` been *derived* (`todos.filter(t => !t.done).length`, computed where displayed), it would be correct automatically, by construction, no matter how the todos changed.

```mermaid
flowchart TD
    A["Todo marked complete"] --> B["Update todos array"]
    B --> C["Update incompleteCount too"]
    D["New feature: mark all done"] --> E["Update todos array"]
    E -.->|"forgot to update count"| F["incompleteCount stays stale"]
    C --> G["Count correct"]
    F --> H["Header shows 5 left, list is empty"]
```

*A second code path that changes `todos` but never learned to update `incompleteCount` — the duplication, not the new feature, is the bug.*

### Minimal state: find the smallest set of facts

Good UI state design is largely the search for the *minimal* source state — the smallest set of independent facts from which everything visible can be derived. For each candidate piece of state, ask: "can I compute this from other state I already have?" If yes, it's derived — don't store it. This minimization is powerful: less stored state means fewer things to keep in sync, fewer invalid combinations, and a smaller surface for bugs. The classic example: don't store both `isOpen: boolean` and `buttonLabel: 'Open'|'Close'` — the label is derived from `isOpen`. Storing both lets them contradict.

### The UI as a pure function of state

The ideal the whole stack pushes toward: `UI = f(state)`. The screen is a *pure function* of the source state — give it the same state, you get the same UI. Under this model you never "update the UI" directly; you update the *state*, and the UI is re-derived. This eliminates a whole class of bugs because there's no longer any imperative "now also change this DOM node" step to forget (Rung 1's manual sync). It also makes the UI predictable and testable: to test what the user sees, you just supply state and check the output, no DOM choreography required. Declarative frameworks (Rung 5) implement exactly this: you write `f`, you mutate `state`, they handle re-deriving the DOM efficiently.

### Where state lives is a separate question (preview)

Identifying the source of truth is step one. *Where* that source lives — in a component, lifted to a shared parent (Rung 7), in a global store, in the URL, or as a server cache (Rung 6) — is a further decision this guide returns to. For now the point is upstream of all of those: whatever its home, each fact should have *exactly one* authoritative home, and the rest should derive from it.

### A note on caching/memoization

"Never store derived state" has one principled exception: *performance*. If deriving something is expensive and happens often, you may *cache* the derived result — but caching is explicitly "a copy that must be invalidated when its inputs change," and it's understood as an optimization with a cost (the invalidation problem — SE-fundamentals Rung 2's leaky abstraction, and Rung 6's server cache). Memoization tools (compute-if-inputs-changed) give you the speed of storing without the drift risk, *because the cache is derived from the source and recomputed when the source changes* — it's still single-source-of-truth, just with a computed-value cache in front. The bug is storing a derived value as if it were *itself* a source of truth, updated independently.

---

## The Workflow (copy this)

When designing the state for any feature:

**Step 1: List every fact the UI displays or depends on.** Everything visible or behavioral: the items, the filter, the counts, the labels, the highlights, the open/closed bits.

**Step 2: For each, ask "can I compute this from other state?"** If yes, mark it *derived*. If no — it's an independent input — mark it *source*.

```mermaid
flowchart TD
    A["Fact the UI depends on"] --> B{"Can I compute it from other state I already have?"}
    B -->|"Yes"| C["Derived state<br/>compute on demand, don't store"]
    B -->|"No"| D["Source state<br/>store it"]
```

*Step 2's test, run on every fact: computable means derive it, irreducible means store it.*

**Step 3: Keep only the source state.** That's your minimal state. Everything marked derived is computed where it's used (or via a memoized selector if expensive), never stored as an independent value.

**Step 4: Check for hidden duplication.** Look for any two pieces of source state that encode the same fact in different forms (`isOpen` + `label`, `items` + `count`, `selectedIds` + `allSelected`). Collapse each pair to one source + a derivation.

**Step 5: Express the UI as `f(state)`.** Confirm that, given your source state, every visible thing can be produced by a function of it — no "and also separately we set this DOM bit."

**Step 6: Decide where each source fact lives** (component / lifted / global / URL / server cache) — the subject of later rungs — keeping each fact to one home.

---

## Produce the Artifact

The artifact is a **source-vs-derived breakdown** of a feature. Worked example: a filtered, sorted task list with a "select all" checkbox.

**Everything the UI shows/depends on:**
- the full list of tasks
- the current text filter
- the current sort order
- the visible (filtered + sorted) list
- which tasks are selected
- the "select all" checkbox state (checked / unchecked / indeterminate)
- the "N selected" label
- whether the "delete selected" button is enabled

**Classified:**

| Fact | Kind | Why |
|------|------|-----|
| `tasks` (the full array) | **Source** | Authoritative input; can't be derived. |
| `filterText` | **Source** | A user input; independent fact. |
| `sortOrder` | **Source** | A user choice; independent fact. |
| `selectedIds` (a Set) | **Source** | User selections; independent — *but see the trap below.* |
| visible list | **Derived** | = `tasks` filtered by `filterText`, sorted by `sortOrder`. Compute on render. |
| "select all" state | **Derived** | = compare `selectedIds` against the *visible* list: all visible selected → checked; none → unchecked; some → indeterminate. |
| "N selected" label | **Derived** | = `selectedIds.size`. |
| delete button enabled | **Derived** | = `selectedIds.size > 0`. |

**Minimal source state:** just `tasks`, `filterText`, `sortOrder`, `selectedIds`. Everything else is computed.

**The classic drift trap (the deliverable's key point):** the tempting mistake is to store the **"select all" checkbox state as its own boolean** (`allSelected: true/false`), updated when you click the header checkbox. This duplicates a fact that's really derived from `selectedIds` + the visible list. The drift bug writes itself: click "select all" (`allSelected = true`), then *deselect one row* — you update `selectedIds` but forget to recompute `allSelected`, so the header checkbox stays checked while a row is unchecked. The UI now contradicts itself. Derive the checkbox state from `selectedIds` instead and the contradiction is impossible — it's *always* a true reflection of the selections, including the "indeterminate" middle state that a lone boolean can't even represent.

```mermaid
sequenceDiagram
    participant User
    participant selectedIds
    participant allSelected as "allSelected (stored boolean)"
    User->>selectedIds: Click select all
    selectedIds->>selectedIds: add all visible ids
    User->>allSelected: set true
    User->>selectedIds: Deselect one row
    selectedIds->>selectedIds: remove that id
    Note over allSelected: never recomputed, still true
    Note over selectedIds,allSelected: header checkbox checked, row unchecked, contradiction
```

*`allSelected` was written once and never updated again — deriving it from `selectedIds` instead makes the contradiction impossible.*

**Bonus trap:** storing the `visible` list as a second state array alongside `tasks`. Then editing a task updates `tasks` but the stale `visible` array still shows the old text. Derive it.

---

## Pitfalls

### Pitfall 1: Storing what you can compute

Keeping counts, filtered lists, labels, or flags as independent state creates copies you must hand-sync. The fix: derive them; store only irreducible source facts.

### Pitfall 2: Two pieces of state encoding one fact

`isOpen` + `label`, `items` + `count`, `selectedIds` + `allSelected` — each pair can contradict. The fix: one source + a derivation.

### Pitfall 3: Copying props into state

Initializing local state from a prop and then updating them independently duplicates the truth (the prop and the copy drift). The fix: derive from the prop, or lift the state so there's one owner (Rung 7).

### Pitfall 4: Caching without invalidation

Storing a derived value "for performance" without recomputing it when inputs change reintroduces drift. The fix: use real memoization (recompute when inputs change) rather than a manually-maintained copy.

### Pitfall 5: Over-minimizing into unreadable derivations

Deriving everything through five layers of computation can hurt clarity. The fix: derive, but name intermediate derivations clearly (Rung 1) so the computation reads well.

---

## Terms Used

- **Source of truth** — the single authoritative copy of a fact; everything else derives from it.
- **Source state** — an independent input fact that can't be computed from other state.
- **Derived state** — a value computable from source state; should be computed, not stored.
- **State drift** — bugs from one fact stored in multiple places falling out of sync.
- **Minimal state** — the smallest set of source facts from which all visible state can be derived.
- **`UI = f(state)`** — the model of the screen as a pure function of source state.
- **Memoization** — caching a derived value and recomputing it when its inputs change; single-source-of-truth-safe performance.
- **Indeterminate state** — a third checkbox state (some-but-not-all) that a lone boolean can't represent; a tell that the value should be derived.

---

## Going Deeper

**What to read next:**

- The React docs' "Choosing the State Structure" / "Thinking in React" — the clearest practical guide to finding minimal state and avoiding duplication (the principles are framework-agnostic).
- Redux's "Deriving Data with Selectors" and the Reselect docs — the canonical treatment of computing (and memoizing) derived state without storing it.
- Search "derived state is a code smell" (Kent C. Dodds) for the anti-pattern stated sharply.

**Practice:**

Open a component you've written and label every piece of its state *source* or *derived*. Every "derived" one that's actually *stored* is a latent drift bug — convert it to a computed value and watch a class of "why is this out of sync?" bugs become impossible.

**Bridge to Rung 5:**

If the UI is `f(state)`, something has to *run* `f` and update the DOM whenever state changes — efficiently, without the wholesale rebuilds of Rung 1. That "something" is the declarative runtime, and how it figures out the minimal DOM changes (reconciliation) is the next rung — the idea that ties the single source of truth to the costly tree from where we started.
