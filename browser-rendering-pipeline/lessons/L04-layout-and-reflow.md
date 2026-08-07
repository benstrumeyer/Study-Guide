# Layout and Reflow

> Layout turns styled boxes into geometry — a size and position for every box — and because geometry is relational, one change can cascade through ancestors, siblings, and descendants before RenderingNG freezes the result into an immutable fragment tree.

**Tier:** 4/10 - Surveyor | **Lesson handle:** `layout-and-reflow`

## Intuition

Picture a land surveyor plotting a new neighborhood. The stylist (previous rung) already decided what each house should look like — two stories, brick, wide porch — but nobody has yet decided *where each house sits* or *how much land it occupies*. That's the surveyor's job: walk the whole territory and stake out exact coordinates and dimensions for every parcel.

Now notice the crucial property of this job: **parcels constrain each other**. If the house on lot 3 turns out to need a wider footprint, lot 4 shifts over, lot 5 shifts after it, and if the whole row no longer fits, the street itself gets longer — which moves every cross-street below it. The surveyor can't just re-stake one lot in isolation; a local change to size ripples outward through everything positioned relative to it.

That ripple is *reflow*. And the reason layout is the most expensive stage to re-run isn't that measuring one box is slow — it's that boxes are defined *in terms of each other*. A child's width often comes from its parent; a parent's height often comes from its children. Geometry is a system of simultaneous constraints, and the browser has to solve it every time the constraints change.

One more piece of the analogy for RenderingNG: when the modern surveyor finishes, they don't hand out a pile of scribbled field notes that anyone might edit later. They file a **sealed, read-only survey document** — the fragment tree. Anyone downstream (paint, the compositor) reads from that sealed document. Next time something changes, the surveyor produces a *new* sealed document, reusing every page that didn't change. That immutability is what makes the rest of the pipeline safe and parallelizable.

## What's actually happening

### The inputs and the output

Layout takes two inputs, both produced by earlier rungs:

1. The **layout tree** — the tree of boxes that actually generate visual output (recall from rung 3: `display: none` elements aren't in it; pseudo-elements like `::before` are; a single element can generate multiple boxes).
2. The **computed styles** attached to those boxes — `width: 50%`, `display: flex`, `font-size: 16px`, and so on.

Its output is geometry: for every box, an exact size and position. In Chromium's RenderingNG architecture this output takes a specific form — the **immutable fragment tree** — which we'll get to. But first, the algorithm.

### Layout is a constraint-solving tree walk

Conceptually, layout is a recursive walk over the layout tree. For each box, the engine runs the layout algorithm for that box's formatting context — block layout, inline layout, flex, grid, table — and each algorithm follows the same general shape:

- **Constraints flow down.** A parent hands each child a set of constraints — most importantly the available inline size (usually width, in horizontal writing modes). This is why `width: 50%` is resolvable: the parent's content width is known before the child lays out. In LayoutNG (Chromium's layout engine within RenderingNG), this is literally a "constraint space" object passed into each child's layout.
- **Sizes flow back up.** The child lays out its own content under those constraints and reports back its resulting size. A parent with `height: auto` can't know its height until every in-flow child has reported theirs. This is why block heights resolve bottom-up while widths mostly resolve top-down.
- **Position is assigned by the parent.** Once the parent knows how big each child came out, it places them — stacking blocks vertically, flowing inline content into line boxes, distributing flex items along the main axis.

That two-way flow — constraints down, sizes up — is the engine of the cascade. Change one number and you potentially invalidate both directions:

- Change a child's height → the parent's `auto` height changes → the grandparent's changes → every later sibling at every level shifts down. The change propagates **up and across**.
- Change a parent's width → every percentage width inside it, every line-wrapping decision, every flex basis resolution inside it must be redone. The change propagates **down**.

Text makes this dramatically worse than people expect. Changing a container's width doesn't just scale things — it changes *where lines wrap*, which changes how many line boxes exist, which changes the height of every text-bearing block, which propagates upward again. This is why resizing a window or animating `width` on a text-heavy container is among the most expensive things you can ask a browser to do repeatedly.

Some layout systems require multiple passes by design. Flexbox and grid frequently need a measurement pass (ask children for their intrinsic or hypothetical sizes) before the final pass (distribute space, then lay children out at their resolved sizes). `min-content` / `max-content` sizing, `aspect-ratio` interactions, and percentage heights inside flex items are all places where the engine must lay out some subtree more than once to converge on an answer. Nested deeply, these measurement passes can multiply.

```mermaid
sequenceDiagram
    participant P as Parent block (width: 600px, height: auto)
    participant A as Child A (text paragraph)
    participant B as Child B (image card)
    P->>A: constraints: available inline size = 600px
    A->>A: run inline layout, wrap text into line boxes
    A-->>P: my size: 600 x 120
    P->>B: constraints: available inline size = 600px
    B-->>P: my size: 600 x 240
    P->>P: place A at y=0, B at y=120 - my height = 360
    Note over P: If A later grows to 160 tall, B moves to y=160<br/>and P's height becomes 400 — the cascade in miniature.
```

**Caption: constraints flow down, sizes flow back up, and the parent positions children — which is exactly why one child growing moves its siblings and resizes its ancestors.**

### Containing blocks: the wiring diagram of the cascade

The formal machinery that decides *whose geometry depends on whose* is the **containing block**. Every box has one, and its percentage sizes and positioning offsets resolve against it:

- For a normal in-flow box, the containing block is (roughly) the content box of its nearest block-container ancestor.
- For `position: absolute`, it's the padding box of the nearest *positioned* ancestor (or an ancestor with certain properties — `transform`, `filter`, and some `will-change` values also capture absolutely positioned descendants).
- For `position: fixed`, it's normally the viewport — unless an ancestor has a `transform` (or similar), which quietly re-parents the fixed element's containing block to that ancestor. This surprises almost everyone the first time.

The containing block graph is the dependency graph of layout. When a box's geometry changes, the engine must revisit anything whose containing block chain runs through it. Conversely — and this is the useful direction — an `absolute` or `fixed` box is *out of flow*: it doesn't contribute to its parent's `auto` height and doesn't push siblings around. Taking a frequently-changing element out of flow is one of the classic ways to cut it out of the cascade, because its geometry changes stop propagating to in-flow neighbors.

### Reflow, dirty bits, and why the browser is lazier than you think

"Reflow" is just the traditional name (from Gecko; WebKit/Chromium people tend to say "layout") for re-running layout after something invalidated it. The engine does not re-lay-out the world on every DOM twiddle. Instead:

1. When style or content changes in a way that can affect geometry, the affected boxes are **marked dirty** (and ancestors get marked as *containing* dirty children).
2. Nothing happens yet. The engine batches.
3. At the next rendering opportunity in the frame lifecycle (rung 7's territory), the engine walks down from the root, skips clean subtrees, and re-lays-out dirty ones.

Two consequences matter enormously:

- **Layout is asynchronous by default.** You can mutate the DOM fifty times in one event handler and pay for layout once.
- **You can defeat the batching from JavaScript.** Reading a layout-dependent property — `offsetHeight`, `getBoundingClientRect()`, `scrollTop`, and friends — while layout is dirty forces the engine to run layout *right now, synchronously*, so it can hand you a correct answer. That's **forced synchronous layout**, and interleaving writes and reads turns it into layout thrashing. Rung 9 is devoted to hunting this; rung 4's job is for you to understand precisely *why* the read is expensive: the engine owes you a fresh solution to the constraint system before it can return a number.

The scope of a reflow varies. Engines work to keep it contained — that's the point of the dirty-bit machinery — but how far it spreads depends on the dependency structure you built. A dirty box inside a subtree whose *external* geometry can't change (a fixed-size, out-of-flow container, or one with `contain: layout` / `contain: size`, or `content-visibility`) can be re-laid-out without touching the rest of the document. A dirty box whose size feeds an `auto`-height chain to the root cannot. You control which of those worlds you live in by how you structure containment and sizing — which is exactly the escape-hatch toolkit rung 9 builds on this foundation.

> **Common misconception:** "Reflow always re-lays-out the entire page." No — engines dirty-mark and re-lay-out scoped subtrees, and RenderingNG aggressively caches and reuses fragments that provably couldn't have changed. The honest statement is: reflow re-lays-out *as much as your dependency structure forces it to*. An unconstrained `auto`-height chain to the root forces a lot; a size-contained subtree forces very little. The cost is a property of your CSS architecture, not a fixed tax.

### RenderingNG and the immutable fragment tree

Chromium's RenderingNG rebuild (the LayoutNG project, for this stage) changed *what layout produces*, and the change is worth understanding because it explains several modern behaviors.

Legacy layout worked by **mutating the layout tree in place**: each layout object carried its own x/y/size fields, and layout overwrote them. That design had chronic problems — intermediate states could leak out mid-layout, caching was fragile because anything might have been scribbled on, and one element having *two* geometries at once (needed for fragmentation, like multi-column or printing, where a single box is split across columns or pages) had to be bolted on awkwardly.

LayoutNG inverts this. Layout is (as much as possible) a **pure function**:

```
(node, constraint space) → fragment
```

- The **constraint space** is the parent's input: available size, and other context the child needs.
- The **fragment** is the output: an immutable object holding the resulting size, the positioned child fragments, and everything paint needs to know about this piece of the box.

The fragments form the **immutable fragment tree** — the sealed survey document from the intuition section. Immutability buys concrete things:

- **Caching that actually works.** Because a fragment can never be mutated after creation, "same node + equivalent constraint space" means the engine can *reuse the entire old fragment subtree* without descending into it. A reflow near the top of the document can splice in untouched fragment subtrees wholesale for the parts whose constraints didn't change.
- **Fragmentation as a first-class concept.** One layout box can produce *multiple* fragments — one per column, one per printed page. The name "fragment" isn't decoration; it's the design. Legacy layout struggled with this for years; NG made it the native output shape.
- **A safe handoff to the rest of the pipeline.** Paint reads the fragment tree; the commit to the compositor thread (rung 6) snapshots derived data. Nobody downstream can be surprised by a mutation, because mutation is impossible. This is a load-bearing piece of how RenderingNG isolates pipeline stages from each other.
- **Fewer bugs from partial state.** Under-invalidation bugs of the form "someone updated the height but forgot to update a cached value derived from it" structurally can't happen when the output is rebuilt-or-reused, never patched.

There's also a correctness point hiding here: the fragment tree is the browser's geometric ground truth for that frame. APIs like `getBoundingClientRect()` are answering from (an up-to-date version of) this world — which is precisely why calling them with dirty layout forces the engine to go produce a fresh fragment tree for the affected subtrees first.

```mermaid
graph TD
    subgraph Inputs
        LT[Layout tree + computed styles]
        CS[Constraint space from parent]
    end
    subgraph "LayoutNG: pure function per box"
        F["layout(node, constraints)"]
    end
    subgraph "Output: immutable fragment tree"
        R[Root fragment]
        R --> H[Header fragment - reused from cache]
        R --> M[Main fragment - rebuilt, was dirty]
        M --> P1[Paragraph fragment - rebuilt]
        M --> P2[Sidebar fragment - reused from cache]
        R --> FT[Footer fragment - reused from cache]
    end
    LT --> F
    CS --> F
    F --> R
    R --> Paint[Paint reads fragments - never mutates]
```

**Caption: LayoutNG treats layout as a pure function producing immutable fragments, so a reflow rebuilds only the dirty branches and splices cached fragment subtrees back in untouched.**

### What actually invalidates layout

Worth being precise, because rung 8 will build a full classification on top of this. Layout gets dirtied by:

- **Geometry-affecting style changes**: `width`, `height`, `padding`, `margin`, `border-width`, `font-size`, `display`, `position`, `top/left/right/bottom` (on positioned elements), `flex-*`, `gap`, and so on.
- **Content changes**: inserting/removing DOM nodes, text changes (text *is* layout — line breaking is layout work), images arriving from the network with a different size than the space reserved for them (a canonical CLS source, foreshadowing rung 10).
- **Environment changes**: viewport resize, font loading (a fallback font swapping to the web font re-measures every affected text run), scrollbars appearing or disappearing (they change the available inline size — a notorious source of full-page reflow).

And, importantly, what *doesn't*: `transform` and `opacity` changes don't touch layout at all. A `transform: translateX(200px)` moves pixels without moving *boxes* — `getBoundingClientRect()` reflects transforms, but the element's layout position, its effect on siblings, and its parent's size are all computed as if the transform weren't there. That asymmetry — visual movement without geometric consequence — is the entire basis of the "animate transforms, not layout properties" doctrine, and now you know the mechanical reason for it.

## The workflow (copy this)

When you suspect layout cost is your problem — a slow interaction, a janky resize, a long purple block in a trace — walk this procedure:

1. **Confirm it's actually layout.** Open Chrome DevTools → Performance panel → record the interaction. Look for purple **Layout** blocks in the main-thread flame chart. Click one: the summary shows how many nodes needed layout and what the invalidation root was. No meaningful purple? Your problem is another stage — stop here and don't "optimize" layout on vibes.
2. **Check for the forced-sync warning.** If the Layout block appears *inside* your JavaScript call stack (rather than after scripting, in the rendering section of the frame) and DevTools flags it as a forced reflow, some JS read geometry while layout was dirty. Note the stack — that read is your first suspect.
3. **Identify the invalidation source.** What changed? A class toggle, a style write, a DOM insertion, a font arriving? The Performance panel's layout events show the invalidated subtree; work backward to the mutation.
4. **Trace the cascade on paper.** For the changed box, answer: (a) Is it in-flow? (b) Who is its containing block? (c) Does any ancestor have `auto` sizing that depends on it? (d) Does the change alter available inline size for descendants (re-wrapping text)? This tells you the *theoretical* blast radius — then compare against the measured node count from step 1.
5. **Shrink the blast radius structurally.** In rough order of preference:
   - Can this change be expressed as `transform` instead of a geometry property? (No layout at all.)
   - Can the changing element be out-of-flow (`absolute`/`fixed`) so siblings stop caring?
   - Can its container get a fixed size (or `contain: layout size`, or `content-visibility: auto`) so the cascade stops at its boundary?
   - Can you reserve space up front (explicit dimensions, `aspect-ratio` on media) so late-arriving content doesn't reflow neighbors?
6. **Fix any read/write interleaving** you found in step 2: batch reads before writes within a task, or move reads to a point where layout is clean. (Rung 9 gives the full playbook; at this rung, just stop interleaving.)
7. **Re-record and compare.** Same interaction, same trace type. You want: fewer/smaller Layout blocks, smaller invalidated-node counts, no forced-reflow warnings. Keep the before/after numbers.

## Produce the artifact

Build **`cascade-lab.html`** — a single self-contained page that makes the layout cascade *visible and measurable*, plus a short findings note. This is the rung-4 proof: you can predict a blast radius before measuring it, then confirm it in a trace.

1. **Construct a worst-case column.** One page, two side-by-side panels (flex row), each containing the same content: ~30 stacked cards, every card `height: auto` with a paragraph of real text, all inside containers with `auto` heights chaining to the root.
2. **Panel A: naive.** A button that, on click, sets `style.height` of the *first* card to a new value 20 times in a loop, and after each write reads `document.body.offsetHeight`. (Deliberate write-read interleaving.)
3. **Panel B: structurally isolated.** Identical content, but the first card sits in a wrapper with a fixed height and `contain: layout size` (or make the mutating card `position: absolute` inside a fixed-size positioning context — your choice, justify it). Same button logic.
4. **Predict before you measure.** In an HTML comment at the top of the file, write your prediction: which panel forces sync layouts, roughly how the invalidated-node counts should differ, and *why*, in containing-block terms.
5. **Measure.** Record a Performance trace of each button press. For each: count Layout events, note nodes-needing-layout per event, and screenshot any forced-reflow warnings.
6. **Write `cascade-lab-findings.md`** (10-15 lines): your prediction, the measured numbers, where prediction and measurement diverged, and one sentence explaining the divergence using this lesson's vocabulary (containing block, dirty subtree, forced synchronous layout, fragment reuse). Keep every number qualitative-or-measured — no invented figures.

You've passed the rung when your *prediction* in step 4 was directionally right before you ever opened DevTools.

## Pitfalls

- **Treating layout as per-element cost.** Engineers estimate "I'm only changing one div, how bad can it be?" The cost is the *dependency closure* of that div — through `auto` heights, percentage widths, and text re-wrapping — not the div itself. One div at the top of an unconstrained page can be the whole page.
- **Reading geometry mid-mutation without noticing.** The read that forces sync layout is often hidden inside a helper, a library call, or a getter you didn't write. `offsetWidth` in a utility function called inside a loop is the classic. Trust the trace's forced-reflow attribution over your memory of your own code.
- **Assuming `transform` changed the box.** After `transform: scale(2)`, the element's layout size is unchanged; siblings don't move; the parent doesn't grow. Developers then "fix" overlap with margins and wonder why layout math disagrees with what they see. Transforms are post-layout, visual-only. (Corollary: an ancestor's transform silently becomes the containing block for `fixed` descendants — the other direction of the same surprise.)
- **Fighting reflow with more JavaScript instead of structure.** Debouncing and rAF-scheduling can hide a cascade problem; containment, out-of-flow positioning, fixed sizes, and reserved space *remove* it. Structure first, scheduling second.
- **Forgetting the non-JS invalidation sources.** Late images without reserved dimensions, web-font swaps, and scrollbar appearance all reflow the page with zero lines of your JavaScript involved. If traces show layout you didn't cause, look at what *arrived*, not what you wrote.
- **Over-applying `contain: size` as a magic switch.** Size containment means the box is sized as if it had no content — apply it to something that needs content-based sizing and you get clipped or zero-height boxes. Containment is a contract you must actually be able to keep, not a performance sticker.

## Terms used

- **Layout (reflow):** The pipeline stage that computes size and position for every box in the layout tree; "reflow" is the traditional name for re-running it after invalidation.
- **Constraint space:** The set of inputs (chiefly available inline size) a parent passes a child in LayoutNG so the child can lay itself out.
- **Containing block:** The ancestor box against which an element resolves percentage sizes and positioning offsets; the edges of the layout dependency graph.
- **In-flow / out-of-flow:** In-flow boxes participate in normal layout and affect siblings/ancestors; out-of-flow boxes (`absolute`, `fixed`) are positioned against their containing block without pushing in-flow content.
- **Dirty bit / invalidation:** Marking a box as needing re-layout without doing the work yet, so the engine can batch and scope the eventual layout pass.
- **Forced synchronous layout:** Layout executed immediately, inside your script, because JS read a geometry-dependent value while layout was dirty.
- **Fragment:** LayoutNG's immutable output object for one laid-out piece of a box — its size, children's positions, and paint-relevant data; one box can produce several fragments under fragmentation.
- **Immutable fragment tree:** The tree of fragments produced by a layout pass; read-only, cache-friendly, and the geometric ground truth handed to paint.
- **Fragmentation:** Splitting one box's content across multiple fragments — columns, pages — natively supported by the fragment model.
- **Intrinsic sizing (`min-content` / `max-content`):** Sizes derived from content itself, often requiring extra measurement passes in flex/grid layout.

## Going deeper

- **"RenderingNG architecture"** and **"RenderingNG data structures"** — Chris Harrelson, Chromium team, on developer.chrome.com. The authoritative description of the fragment tree, immutability, and stage isolation.
- **"Blink LayoutNG"** design documentation (Chromium project) and the developer.chrome.com LayoutNG write-up — Ian Kilpatrick and Koji Ishii's team's account of layout-as-pure-function, constraint spaces, and fragment caching.
- **"Inside look at modern web browser, part 3"** — Mariko Kosaka, developer.chrome.com. The canonical illustrated walkthrough of where layout sits between style and paint.
- **"Rendering performance"** and **"Avoid large, complex layouts and layout thrashing"** — Paul Lewis, web.dev. The practitioner's guide to layout cost, forced synchronous layout, and the pixel pipeline framing this guide uses.
- **CSS Display Module and CSS Positioned Layout specs (W3C)** — the formal definitions of box generation and containing blocks, for when you need the exact rule (e.g., which properties make an ancestor the containing block for `fixed`).
- **`csstriggers`-style property classifications** — per-property layout/paint/composite impact tables; treat as engine-era-specific reference, and verify against a trace in current Chrome (rung 8 builds this habit).

## Check yourself

1. Explain, in terms of constraint flow, why widths mostly resolve top-down but `auto` heights resolve bottom-up — and why that asymmetry is what makes a single child's height change cascade upward.
2. You read `el.offsetHeight` immediately after adding a class that changes padding. What does the engine have to do before it can return the number, and what is this pattern called?
3. What does it mean that LayoutNG fragments are immutable, and name two concrete engineering benefits Chromium gets from that immutability.
4. An element has `position: fixed`, but it's scrolling along with the page inside one section. What's the most likely cause, stated in containing-block terms?
5. Name three ways to stop a frequently-changing element's geometry changes from cascading into the rest of the document, and the mechanism by which each one severs the dependency.

<details><summary>Answers</summary>

1. Parents pass available inline size *down* as a constraint (so a child's `width: 50%` is resolvable immediately), but a parent with `height: auto` can only know its height after children report their sizes back *up*. Because heights flow upward, one child growing taller changes its parent's height, its grandparent's height, and the position of every later in-flow sibling at each level — the cascade rides the upward size flow.
2. The class change dirtied layout. To return a correct `offsetHeight`, the engine must synchronously run style recalc and layout for the affected subtrees *right now*, inside your script, instead of batching to the next frame. This is forced synchronous layout; interleaved repeatedly with writes it becomes layout thrashing.
3. A fragment is never modified after layout produces it; changes produce new fragments. Benefits (any two): reliable caching/reuse of whole untouched fragment subtrees across reflows; native support for fragmentation (one box → multiple fragments for columns/pages); a mutation-proof handoff to paint and the compositor; elimination of partial-update inconsistency bugs.
4. Some ancestor of the fixed element has a `transform` (or `filter`, or certain `will-change` values), which makes that ancestor — not the viewport — the fixed element's containing block, so the element positions and scrolls with that ancestor.
5. (a) Express the change as `transform`/`opacity` — post-layout properties, so no geometry is invalidated at all. (b) Take the element out of flow (`absolute`/`fixed`) — out-of-flow boxes don't contribute to ancestor `auto` sizing or push siblings. (c) Wrap it in a fixed-size container with `contain: layout size` (or `content-visibility`) — the containment contract guarantees the subtree's external geometry can't change, so the dirty region stops at the boundary.

</details>

## TL;DR

- Layout computes a size and position for every box; it's expensive because geometry is *relational*, not because measuring one box is slow.
- Constraints (available width) flow down; sizes (`auto` heights) flow back up; parents position children — so one change can propagate down, up, and across.
- The containing block graph is the dependency wiring: percentages and positioned offsets resolve against it, and `transform` on an ancestor silently rewires it for `fixed` descendants.
- Reflow is lazy and batched via dirty bits — until JS reads geometry (`offsetHeight`, `getBoundingClientRect()`) with layout dirty, which forces it synchronously.
- Reflow scope is a property of your CSS architecture: unconstrained `auto` chains spread it; fixed sizes, out-of-flow positioning, and `contain`/`content-visibility` fence it.
- Text is layout: width changes re-wrap lines, which re-heights blocks, which cascades upward — the hidden multiplier in "small" changes.
- LayoutNG (RenderingNG) makes layout a pure function `(node, constraints) → fragment` and outputs an **immutable fragment tree**.
- Immutability enables wholesale reuse of clean fragment subtrees, native fragmentation (one box, many fragments), and a mutation-proof handoff to paint and the compositor.
- `transform`/`opacity` never touch layout — visual movement without geometric consequence is why they're the approved animation channel.
- Fonts, late images, and scrollbars reflow pages with zero JS involved; reserve space and trace before blaming your code.
