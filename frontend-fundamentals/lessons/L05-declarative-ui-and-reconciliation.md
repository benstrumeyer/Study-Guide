# Declarative UI and Reconciliation

> **The core mental move**: instead of telling the DOM *how* to change step by step, describe *what* the UI should be for the current state and let a runtime compute the minimal changes. That diff-and-apply step is reconciliation — and it explains keys, identity, and most re-render bugs.

**Tier:** Intermediate  ·  **Lesson handle:** Explain, for a list that reorders, why stable per-item identity lets the runtime *move* nodes instead of destroying and recreating them — and construct a concrete case where using the array index as the key produces a visible bug (a focused input or checkbox attaching to the wrong row).

---

## Intuition

Rung 1 left us with a problem: updating the DOM by hand means finding each node and mutating it (tedious, error-prone), while rebuilding everything with `innerHTML` is convenient but destroys node state and does far too much work. Rung 4 gave us the goal: `UI = f(state)` — describe the whole UI as a function of state, mutate state, never touch the DOM directly. But that goal seems to demand the wasteful option: if you re-run `f` and get a whole new description of the UI, don't you have to rebuild the whole DOM?

The resolution — the central trick of every modern frontend framework — is **reconciliation**. You write the convenient thing (describe the entire UI for the current state), and the runtime does the efficient thing (figure out the *minimal* set of DOM mutations that turn the current tree into the described one). You get Version A's convenience with Version B's efficiency (Rung 1). The runtime diffs "what the DOM is now" against "what you said it should be" and applies only the differences.

This single idea — *declare the target, let the runtime find the delta* — is worth more than any specific framework's API, because every framework implements some version of it (virtual-DOM diffing in React, compiled reactivity in Svelte, fine-grained signals in Solid). Once you understand reconciliation, a pile of otherwise-arbitrary rules suddenly make sense: why lists need keys, why identity matters, why "derive don't mutate," why your input mysteriously lost focus, why a component re-rendered when you didn't expect. They're all consequences of how the runtime matches your description to existing nodes.

---

## What's Actually Happening

### Imperative vs declarative

**Imperative** UI code issues commands: "find the counter span, set its text to 5; find the button, disable it; add a `.active` class to row 3." You specify the *sequence of mutations*. The problem: you must correctly handle every transition between every pair of states, and the number of transitions explodes. Miss one and the UI drifts (Rung 4).

**Declarative** UI code describes the destination: "for this state, the counter shows 5, the button is disabled, row 3 is active." You specify *what the UI is*, not how to get there. The runtime is responsible for getting the DOM from wherever it is to that description. You write one function of state instead of N² transition handlers. This is strictly easier to reason about and is why the industry moved to it.

### Reconciliation: diffing the description against reality

When state changes, the runtime re-runs your description function, producing a new *desired* tree (in React, a tree of virtual-DOM elements — plain objects describing what should be). It then **reconciles**: walks the new desired tree against the previous one (or the real DOM), and for each node decides — is this the same element as before (just update its changed attributes/text), a new element (create and insert), or a gone element (remove)? The output is a minimal list of real DOM operations. The expensive real-DOM work (Rung 1) is thus limited to what actually changed, even though you described the whole UI.

Different frameworks compute the delta differently — React diffs a virtual DOM at render time; Svelte compiles your description into targeted update code ahead of time; Solid/signals track exactly which DOM bits depend on which state and update only those. The *strategy* differs, but the *contract* is identical: you declare, it finds and applies the minimal change.

```mermaid
flowchart TD
    A["State changes"] --> B["Re-run description function"]
    B --> C["New desired tree"]
    C --> D{"Reconcile against previous tree"}
    D --> E["Same node: update attrs/text"]
    D --> F["New node: create and insert"]
    D --> G["Missing node: remove"]
    E --> H["Minimal DOM operations"]
    F --> H
    G --> H
```
*You describe the whole tree; reconciliation finds the delta and applies only that.*

### Matching is the crux — and it needs identity

The heart of reconciliation is *matching*: for each node in the new description, which node in the old one is "the same node, changed"? For a fixed structure this is easy — match by position. But for **lists** that can reorder, insert, or remove items, position is ambiguous. If the old list was `[A, B, C]` and the new one is `[B, C]`, did the first item (A) get its content changed to B and the last removed? Or was A removed and B, C kept? Both produce the right final text, but they do *wildly* different DOM work and — critically — treat *node state* differently.

This is what **keys** solve. A key is a stable identifier you attach to each list item that tells the runtime "this DOM node corresponds to *this* data item, wherever it moves." With keys, the runtime can see that B and C are the *same items* as before (just shifted) and **move** their existing nodes rather than destroy and recreate — preserving the nodes and all their invisible state (focus, input values, scroll, animation, component instance state).

### Why index-as-key is a bug factory

Using the array index as the key (`key={i}`) defeats the entire purpose, because the index describes a *position*, not an *item*. When the list reorders or an item is inserted/removed at the front, the indices stay `0,1,2…` but now point at *different data*. The runtime, trusting the key, thinks "item with key 0 is still here" and *reuses* the node — but the data behind position 0 is now a different item. So the node's preserved state (a half-typed input, a checked checkbox, focus) stays put while the *content* shifts underneath it. Result: you delete the first row and the second row's checkbox is now checked; you reorder and the text you typed jumps to the wrong row. The node state attached to position 0 and the data that *should* live there have diverged. A stable, data-derived key (`key={item.id}`) fixes it: the key follows the item, so node and data move together.

### "Derive, don't mutate" is a reconciliation requirement

Many frameworks detect "did this change?" by comparing references (did this object/array identity change?). If you *mutate* state in place (`array.push(x)`, `obj.field = y`) the reference is the same, so the runtime may conclude "nothing changed" and skip re-rendering — the screen goes stale. This is why immutable updates (create a new array/object) are the norm: a new reference signals "this changed," letting reconciliation notice and re-derive. It ties straight back to Rung 4: state is the source of truth, and you update it by producing new values, not mutating old ones, so the runtime can see the change.

### Re-render ≠ re-paint

A subtle but important point: when a framework "re-renders," it re-runs your description function and reconciles — it does *not* necessarily touch the real DOM. If the new description matches the old, reconciliation produces *zero* DOM mutations. So "this component re-rendered" is cheap-ish (running a function + a diff) and is not the same as "the browser repainted" (Rung 2). Performance work (Rung 8) distinguishes wasteful re-renders (running the function too often) from actual DOM/layout cost. Understanding reconciliation is what lets you tell them apart.

---

## The Workflow (copy this)

To reason declaratively and avoid reconciliation bugs:

**Step 1: Describe, don't command.** Write the UI as a function of state — "for this state, here's the whole tree" — rather than a sequence of DOM mutations. Let state changes drive it.

**Step 2: Give list items stable identity.** Key every dynamic list by something *intrinsic and stable to the data* (a database id, a uuid) — never the array index for lists that can reorder, insert, or filter.

**Step 3: Update state immutably.** Produce new arrays/objects rather than mutating in place, so reference-based change detection sees the change and reconciliation runs.

**Step 4: When node state misbehaves, suspect identity.** Lost focus, a checkbox on the wrong row, animation restarting, component state bleeding across items — these are reconciliation matching things up wrong. Check your keys first.

**Step 5: Distinguish re-render from re-paint.** Before optimizing, determine whether the cost is re-running render functions (reconciliation) or actual DOM/layout (Rung 2) — they have different fixes.

---

## Produce the Artifact

The artifact is an **identity explanation + a concrete index-key bug.**

**Why stable identity enables "move" not "recreate":** Consider a reorderable list rendering an `<input>` per row. Old order `[Ada(id=1), Bo(id=2), Cy(id=3)]`; user drags Cy to the top → new order `[Cy(3), Ada(1), Bo(2)]`.

- **With `key={item.id}`:** the runtime matches by id. It sees keys `3,1,2` are the *same three items* as before, just reordered, so it **moves** the existing DOM nodes (and their inputs, with whatever text was typed, and focus) into the new order. Three node *moves*, zero destroy/create. Every row's input keeps its value and focus, because the node followed its data.
- **Without keys / with `key={index}`:** the runtime matches by position. Position 0 was "Ada's row," now it's "Cy's row" — same key (0), so it *reuses* Ada's node and just rewrites its content to Cy. It does this down the list: it never moves anything, it rewrites three nodes in place. The DOM nodes stayed put while the data slid through them.

```mermaid
flowchart TD
    subgraph Keyed["key = item.id"]
        K1["Old order: Ada(1), Bo(2), Cy(3)"] --> K2["New order: Cy(3), Ada(1), Bo(2)"]
        K2 --> K3["Matched by id: 3, 1, 2 are the same items"]
        K3 --> K4["Move 3 existing nodes, inputs and focus preserved"]
    end
    subgraph Indexed["key = index"]
        I1["Old order: Ada(1), Bo(2), Cy(3)"] --> I2["New order: Cy(3), Ada(1), Bo(2)"]
        I2 --> I3["Matched by position: 0, 1, 2"]
        I3 --> I4["Rewrite content of 3 existing nodes in place"]
    end
```
*Same reorder, opposite outcome: identity produces moves, position produces rewrites.*

**The concrete visible bug:** Render a todo list with a checkbox per row, keyed by index:
```jsx
{todos.map((todo, i) => (
  <li key={i}>                 {/* BUG: index as key */}
    <input type="checkbox" /> {todo.text}
  </li>
))}
```
The checkbox's checked state is *DOM node state*, not in your data. Steps:
1. List is `[Buy milk, Walk dog, Pay rent]` (keys 0,1,2).
2. User checks the box on **"Walk dog"** (the node at position 1 is now checked).
3. User deletes the first item, "Buy milk." Data is now `[Walk dog, Pay rent]`, re-keyed `0,1`.
4. Reconciliation by index: key 0's node (previously "Buy milk," *unchecked*) is reused, its text rewritten to "Walk dog." Key 1's node (previously "Walk dog," ***checked***) is reused, its text rewritten to "Pay rent."
5. **Result:** the check mark that the user put on "Walk dog" is now sitting on "Pay rent." The node state stayed at position 1 while the data moved up. A user just had the wrong item checked by deleting an unrelated row.

```mermaid
flowchart TD
    S1["List: Buy milk(0), Walk dog(1), Pay rent(2)"] --> S2["User checks the box on Walk dog, node at position 1 is checked"]
    S2 --> S3["User deletes Buy milk"]
    S3 --> S4["Data becomes: Walk dog(0), Pay rent(1)"]
    S4 --> S5{"Reconcile by index"}
    S5 --> S6["Key 0 node reused, text rewritten to Walk dog, stays unchecked"]
    S5 --> S7["Key 1 node reused, text rewritten to Pay rent, stays checked"]
    S7 --> S8["Bug: the checkmark ends up on Pay rent, not Walk dog"]
```
*The checked state never moved with the data, because index keys never told it to.*

**The fix** is one character of intent: `key={todo.id}`. Now key follows item: when "Buy milk" is deleted, the runtime removes *its* node, and "Walk dog"'s node (still checked, correctly) moves up with its data. The deliverable's whole point: the bug isn't random — it's the exact, predictable consequence of telling reconciliation that position is identity when it isn't.

---

## Pitfalls

### Pitfall 1: Index as key on dynamic lists

Using the array index for lists that reorder/insert/remove attaches node state to positions, not items — producing wrong-row focus/checkbox/input bugs. The fix: key by a stable, data-intrinsic id.

### Pitfall 2: Mutating state in place

`push`/`splice`/field assignment keeps the same reference, so reference-based change detection skips the update and the UI goes stale. The fix: update immutably (new array/object).

### Pitfall 3: Thinking declaratively but reaching into the DOM

Manually mutating DOM that the framework also controls fights reconciliation — the runtime overwrites or conflicts with your change. The fix: drive everything through state; use escape hatches (refs) only for things outside the framework's model (focus, measurement, third-party libs).

### Pitfall 4: Confusing re-render with re-paint

Assuming every re-render is expensive DOM work leads to premature optimization. The fix: a re-render that reconciles to no changes does no DOM work; profile before optimizing (Rung 8).

### Pitfall 5: Unstable keys from data

Keying by something that changes (an array position, a value that's edited, `Math.random()`) breaks matching just like index keys. The fix: keys must be stable across renders for the same logical item.

---

## Terms Used

- **Imperative UI** — code that issues step-by-step DOM mutation commands.
- **Declarative UI** — code that describes the UI for the current state; the runtime computes the mutations.
- **Reconciliation** — diffing the new desired UI against the previous/real DOM and applying the minimal changes.
- **Virtual DOM** — an in-memory object tree describing the desired UI, diffed to find the delta (one reconciliation strategy).
- **Key / identity** — a stable per-item id letting the runtime match items across renders and move (not recreate) nodes.
- **Node state** — invisible per-node state (focus, input value, checked, scroll, animation, component instance state) preserved when a node is reused, lost when recreated.
- **Immutable update** — producing a new value rather than mutating, so reference comparison detects the change.
- **Re-render vs re-paint** — re-running the render/diff (cheap-ish) vs the browser actually repainting (Rung 2).

---

## Going Deeper

**What to read next:**

- The React docs: "Preserving and Resetting State" and "Rendering Lists" (the keys section) — the clearest explanation of identity-driven matching, with the exact bug above.
- Rich Harris, "Virtual DOM is pure overhead" — a provocative counterpoint arguing for compiled reactivity (Svelte); reading it clarifies that reconciliation is a *problem*, and the virtual DOM is just one *solution*.
- Search "fine-grained reactivity" / SolidJS docs — a third strategy (signals) for the same declare-and-update contract; seeing three approaches cements that the idea is bigger than any framework.

**Practice:**

Build a reorderable list of rows each containing a text input, once with `key={index}` and once with `key={item.id}`. Type into a few inputs, then reorder. Watch the typed text follow the wrong rows in the index version and the right rows in the id version. The bug becomes unforgettable once you've seen it move.

**Bridge to Rung 6:**

So far the state driving `f(state)` has been local and synchronous. But most real UIs derive from data that lives on a *server* — asynchronous, cacheable, and able to be stale. The next rung is about that fundamentally different kind of state and the loading/error/stale realities of fetching it.
