# Style Recalc and the Layout Tree
> Selector matching turns the DOM + CSSOM into one computed style per element, the layout tree quietly diverges from the DOM, and invalidation sets are how the browser avoids redoing all of it every time you touch a class.

**Tier:** 3/10 - Stylist | **Lesson handle:** `style-recalc-layout-tree`

## Intuition

Imagine a costume department for a play with ten thousand actors. The script (your DOM) says who exists and where they stand in the family tree. The wardrobe manual (your CSSOM) is a stack of rules like "everyone in Act 2 wears blue" and "the third child of any innkeeper gets a hat."

Style recalc is the fitting session: for every actor, the department figures out *exactly one final outfit* — every property resolved, no "maybes," no conflicting instructions left. That final outfit is the **computed style**.

Two things make this department fast rather than hopeless:

1. **They don't read the whole manual for every actor.** The rules are pre-sorted into bins — "rules that mention a hat," "rules that mention innkeepers" — so each actor only tries on rules that could plausibly apply.
2. **When the script changes, they don't refit everyone.** If one actor changes their name tag from `guest` to `vip`, the department has already worked out, ahead of time, *which other actors could possibly be affected by that specific change* — and only those get called back for a fitting.

And here's the twist most people miss: the cast list that goes to the *stage crew* (layout) is not the cast list in the script. Actors marked "does not appear" (`display: none`) are cut entirely. Some costumes conjure extra actors that were never in the script (`::before`, `::after`, list bullets, anonymous wrapper boxes). The stage crew works from this second, diverged list — the **layout tree** — not the DOM.

## What's actually happening

### The inputs: DOM and CSSOM meet

From Lesson 2 you have two trees: the DOM (document structure) and the CSSOM (every stylesheet parsed into rules). Neither alone says what anything looks like. Style recalc — the **Style** step in the pipeline — is the join operation: for each element, find every rule whose selector matches it, resolve the conflicts, fill in the gaps, and emit a `ComputedStyle` object: a complete value for *every* CSS property, whether your stylesheets mentioned it or not.

That "every property" part is worth pausing on. The computed style for a plain `<span>` with no CSS at all still contains a resolved value for `color`, `font-size`, `transform`, `contain`, all of it — from initial values, inheritance, and the UA stylesheet. Style recalc's job is to remove all ambiguity so that later stages (layout, paint) never have to consult a stylesheet again.

### Selector matching, right to left

Given a selector like:

```css
.sidebar nav li a.active { color: crimson; }
```

it's tempting to picture the browser walking left to right: find `.sidebar`, then descend to `nav`, and so on. Engines do the opposite. Matching starts from the **rightmost (key) selector** — `a.active` — against the element being styled, then walks *up* the element's ancestors checking `li`, `nav`, `.sidebar` in turn.

Why right to left? Because the question being asked is per-element: "which rules apply to *this* element?" Most rules fail immediately at the key selector — this element is a `<div>`, not an `a.active`, so the rule is discarded in one comparison without ever touching ancestors. Left-to-right matching would instead answer "which elements does this rule select?", which would mean traversing subtrees per rule.

On top of that, engines index rules into hash-bucket maps keyed by the rightmost selector: rules keyed by ID, by class, by tag name, by attribute, and a leftover bucket. When styling an element, the engine only pulls the buckets relevant to that element's own id/classes/tag — so an element with class `btn` never even *looks at* the thousands of rules whose key selector is some other class. This bucketing is why raw stylesheet size matters less than people fear, and why the shape of your *rightmost* selector matters more than the left side.

### Cascade, inheritance, computed value

The matched rules for an element then go through the cascade, in this order of decreasing precedence (for normal, non-`!important` declarations):

1. **Origin and importance** — transition/animation values, then `!important` in UA styles beat `!important` in user styles beat `!important` in author styles; for normal declarations the order flips (author beats user beats UA). Cascade layers (`@layer`) slot in within the author origin.
2. **Specificity** — the (id, class/attribute/pseudo-class, type/pseudo-element) triple.
3. **Source order** — later wins.

Properties no rule set are filled by **inheritance** (inherited properties like `color` and `font-family` copy the parent's computed value) or the property's **initial value**. Finally, relative values are resolved as far as they can be without layout: `em` becomes a pixel length using the parent's computed font size, keywords like `bold` become `700`. Values that genuinely depend on geometry — percentages of a containing block whose size isn't known yet — stay as-is; they become **used values** during layout, not here. That boundary is exactly the boundary between the Style and Layout pipeline stages.

Engines also dedupe aggressively: siblings that match the same rules and inherit the same parent style **share** a computed style object rather than storing two identical copies. A thousand identical list items is closer to one style computation plus 999 cheap shares. (This is one reason uniform lists are cheap and "every row slightly different via inline styles" is not.)

### The layout tree: the DOM's estranged sibling

Once computed styles exist, the engine builds (or patches) the **layout tree** (historically "render tree"; in Blink the nodes are `LayoutObject`s). It is generated *from* the DOM plus computed styles, but it is not the DOM:

| DOM | Layout tree |
|---|---|
| `display: none` element and its subtree | **Absent entirely** — no layout object is created |
| `visibility: hidden` element | **Present** — it occupies space; it's skipped at paint, not at layout |
| `<head>`, `<script>`, `<meta>` | Absent (no boxes) |
| `::before` / `::after` with `content` | **Present** — real boxes with no DOM element behind them |
| `display: contents` element | The element's own box vanishes; its children are promoted in its place |
| Text directly inside a block that also has block children | Wrapped in **anonymous block boxes** the DOM never sees |
| One `<li>` | Can be multiple objects: the principal box plus a `::marker` box |

So the mapping is not one-to-one in either direction: DOM nodes with no box, boxes with no DOM node, and single elements producing several boxes.

RenderingNG (Chrome's current architecture, shipped via LayoutNG) sharpens this further: layout consumes the layout tree and produces an **immutable fragment tree** as output — but that's Lesson 4's territory. For this rung, the key fact is that *the layout tree is the real input to layout*, and reasoning about "what will reflow" in terms of raw DOM nodes will mislead you exactly at the rows in the table above.

```mermaid
graph TD
    subgraph DOM
        HTML[html] --> HEAD[head]
        HTML --> BODY[body]
        HEAD --> SCRIPT[script]
        BODY --> D1["div (display:none)"]
        BODY --> D2["div.card"]
        D1 --> P0[p]
        D2 --> P1["p (::before in CSS)"]
        D2 --> TXT["bare text"]
    end
    subgraph LayoutTree["Layout tree"]
        LB[LayoutBlock body] --> LC[LayoutBlock div.card]
        LC --> LP[LayoutBlock p]
        LP --> LPB["Layout object for ::before"]
        LC --> ANON["anonymous block"] --> LT[LayoutText]
    end
    HTML -.->|"+ computed styles"| LB
```

**The layout tree drops `display:none` subtrees and non-visual nodes, and adds pseudo-element and anonymous boxes the DOM never contained.**

### Invalidation: the reason your page doesn't melt

Naively, any mutation — a class toggled, an element inserted, `:hover` starting — could change which selectors match *anything*, so the safe answer is "recompute style for the whole document." Browsers used to be closer to that than you'd like. Modern engines avoid it with **style invalidation**, and Blink's mechanism is worth knowing by name: **invalidation sets**.

The idea: when stylesheets are parsed, the engine analyzes each selector and precomputes, per class/id/attribute/pseudo-class, a compact answer to the question *"if this feature changes on some element, whose style could that possibly affect?"* For `.sidebar nav a { ... }`, the invalidation set for class `sidebar` records "descendants that are `a` elements (and `nav` elements on the path) may be affected." Then at runtime, mutations happen in two phases:

1. **Marking (invalidation):** when you toggle `.sidebar` on an element, the engine looks up the invalidation sets for `sidebar` and marks the matching descendants (and, for sibling combinators, relevant siblings) as needing recalc. It does *not* compute any styles yet — mutations are batched.
2. **Recalc:** at the next style update (typically once per frame, before layout — or earlier if you force it; see Lesson 8), the engine walks only the dirty subtrees and recomputes styles there, diffing old vs. new computed style to decide what downstream work (layout? paint? nothing?) each change actually requires.

Two structural consequences:

- **Scope is determined by your selectors, not your intentions.** Toggle a class on `<body>` and if any selector's invalidation set for that class says "all descendants" (e.g. `body.dark *`, or heavy use of `:not()`/`:where()` with broad right-hand sides), you've bought a whole-document recalc for a one-element change.
- **Descendant invalidation is coarse by design.** Invalidation sets over-approximate: they may mark elements whose style turns out unchanged (recalc then confirms no change), but they must never under-approximate. Cheap, slightly-pessimistic marking beats exact-but-expensive analysis.

There's a sibling problem too: selectors like `:nth-child()`, `~`, and `+` mean inserting or removing one element can invalidate *siblings after it*, not just descendants. This is why prepending rows into a long `:nth-child(odd)`-striped table costs more style work than appending.

```mermaid
flowchart TD
    M["Mutation: class/attribute/pseudo-class change,\nnode inserted or removed"] --> LK["Look up precomputed invalidation sets\nfor the changed feature"]
    LK --> SELF["Marks self only?"]
    SELF -- yes --> DS[Mark this element dirty]
    SELF -- no --> DESC["Mark described descendants /\nsiblings dirty"]
    DS --> BATCH["Batched: nothing computed yet"]
    DESC --> BATCH
    BATCH --> WHEN{"Next style update\n(per frame) or forced read?"}
    WHEN --> RC["Recalc: recompute styles for dirty\nsubtrees only, diff old vs new"]
    RC --> DIFF{"Diff result per element"}
    DIFF -- geometry property changed --> L["Mark layout tree dirty → Layout"]
    DIFF -- visual-only change --> P["Needs paint only"]
    DIFF -- no effective change --> N["Stop — nothing downstream"]
```

**A mutation only *marks* elements via precomputed invalidation sets; the actual recalc runs later, scoped to dirty subtrees, and its style diff decides whether layout or paint follows.**

> **Common misconception:** "Changing a class recomputes style immediately, and only for that one element." Both halves are wrong. Nothing is recomputed at mutation time — the element is only *marked*, and recalc runs batched at the next style update (or synchronously if your JS forces it by reading a layout-dependent property). And the blast radius isn't "that one element" — it's whatever the invalidation sets for that class name say, which is a function of every selector in your stylesheets that mentions the class. One toggle can dirty three elements or thirty thousand.

### Where you see this in a trace

In a Chrome DevTools Performance recording, this stage appears as purple **Recalculate Style** blocks. Each one reports **"Elements affected"** — that number is the invalidation scope made visible. A well-scoped toggle shows tens of elements; a stylesheet whose selectors force document-wide invalidation shows a count near your total element count. Enabling the "Selector stats" (CSS selector statistics) option additionally attributes recalc time to individual selectors — slow ones are usually those whose key selector is broad (`*`, bare tag) with expensive left-hand context, or heavy `:has()` usage, which by nature inverts the matching direction and forces the engine to consider ancestors when descendants change.

## The workflow (copy this)

When a Performance trace shows fat **Recalculate Style** blocks, work this sequence:

1. **Read "Elements affected" first.** In the trace, click the Recalculate Style block and check the affected-element count against how many elements you *believe* your change touches. A 100× mismatch means an invalidation problem, not a "CSS is slow" problem.
2. **Find the triggering mutation.** The trace links style recalcs to their initiators (the script that mutated class/attribute/DOM). Identify exactly which class/attribute change fired it.
3. **Audit every selector mentioning that feature.** Grep your CSS for the class/attribute name. For each selector, ask: *if this feature changes on element X, what does this selector force the engine to reconsider?* `X.foo` → just X. `.foo .bar` → X's descendants. `.foo ~ .item` → X's later siblings. `body.foo ...` → potentially everything.
4. **Narrow the key selector or move the class down.** Two standard fixes: (a) rewrite so the toggled class sits on (or near) the elements that actually change, instead of a distant ancestor; (b) make the rightmost compound specific (a class) rather than `*` or a bare tag under a toggled ancestor.
5. **Re-record and compare.** Same interaction, new trace: affected-element count and recalc duration should both drop. If duration is high while affected count is low, switch to Selector Stats — you have a per-match-cost problem (complex `:has()`, deep `:not()` chains) rather than a scope problem.
6. **Check the layout-tree edge cases before concluding.** If "hidden" content is still costing you: confirm whether it's `display: none` (out of the layout tree, layout-free) or `visibility: hidden` / opacity 0 / off-screen (still fully in the layout tree, still laid out). This single check resolves a surprising fraction of "why is my closed drawer expensive" mysteries.

## Produce the artifact

**Build an invalidation-scope demo and capture the before/after trace.** One HTML file, two buttons, same visual result, wildly different recalc cost:

1. Create a page with ~5,000 nodes (a script that appends 5,000 `<div class="row"><span>…</span></div>` is fine).
2. Stylesheet A (the trap): `body.compact .row span { font-weight: 700; }` plus a button that toggles `compact` on `<body>`.
3. Stylesheet B (the fix): `.row.compact-row span { font-weight: 700; }` plus a button that toggles `compact-row` on **one** row.
4. Record a Performance trace for each button press. For each, screenshot the **Recalculate Style** block and note (a) duration, (b) "Elements affected."
5. Then extend the demo: give one row `display: none` and another `visibility: hidden`, toggle the body class again, and check which of the two still shows up in style/layout cost.
6. Deliverable: the HTML file plus a short markdown note pairing each trace screenshot with one sentence explaining the affected-element count *in terms of invalidation sets*. If you can predict the counts before recording — and be roughly right — the rung is yours.

## Pitfalls

- **Blaming stylesheet size instead of selector shape.** Because of rule bucketing by key selector, 10,000 well-bucketed rules can be cheaper per element than 200 rules whose rightmost compound is `*` or a bare `div`. Measure with Selector Stats before deleting CSS "for performance."
- **Toggling state classes on `html`/`body` for theming without checking blast radius.** `body.dark` themes are fine *if* the selectors under them are tight; combined with broad descendant selectors they turn every theme flip into a full-document recalc. (Custom properties help: flipping a variable's value invalidates elements that *use* it, and often much less than structural selector churn — but a variable consumed by thousands of elements still recalcs thousands of elements.)
- **Confusing `display: none` with `visibility: hidden`.** The first removes the subtree from the layout tree (no layout cost while hidden, but a full subtree style/layout/paint build when shown). The second keeps the boxes in the layout tree, fully laid out, just not painted. Each is the right tool for a different job; swapping them "because they look the same" moves cost around invisibly.
- **Forgetting sibling invalidation.** `:nth-child`, `+`, `~`, and (newly) `:has()` mean structural mutations invalidate elements you never touched. Inserting at the top of a striped list restyles the whole list; that's correct behavior, not a browser bug.
- **Reasoning about layout from the DOM.** Pseudo-elements, anonymous boxes, `display: contents`, and markers all mean the tree that layout walks isn't the tree your JS walks. When DevTools' Layout panel or a reflow cost doesn't match your DOM mental model, the divergence rows in the table above are the first suspects.
- **Treating recalc as instantaneous because mutations are batched.** Batching helps only if you *let* the batch happen. A layout-dependent read (`offsetHeight`, `getComputedStyle(...).width` in many cases) after a mutation forces style (and possibly layout) synchronously — the forced-sync-layout trap formally covered in Lessons 8-9.

## Terms used

- **Computed style** — the fully resolved value of every CSS property for one element, produced by style recalc; geometry-dependent resolution is deferred to used values at layout.
- **Cascade** — the algorithm ordering competing declarations by origin/importance, specificity, and source order.
- **Specificity** — the (id, class/attr/pseudo-class, type) weight triple used within one cascade origin.
- **Key selector** — the rightmost compound of a selector; the entry point for right-to-left matching and rule bucketing.
- **Rule bucketing** — indexing rules by their key selector (id/class/tag/attribute maps) so each element only tests plausibly-matching rules.
- **Layout tree** — the tree of layout objects (boxes) built from DOM + computed styles; input to layout. Excludes `display:none`, includes pseudo-element and anonymous boxes.
- **Anonymous box** — a layout-tree box with no DOM element behind it, generated to satisfy box-model rules (e.g. wrapping bare text next to block children).
- **Invalidation set** — Blink's precomputed per-feature (class/id/attribute/pseudo-class) description of which elements *could* be affected if that feature changes; used to mark minimal dirty subtrees.
- **Style recalc (Recalculate Style)** — the batched pass that recomputes computed styles for dirty subtrees and diffs them to schedule downstream layout/paint.
- **`display: contents`** — the element generates no box of its own; its children participate in layout as if promoted to its parent.

## Going deeper

- **"Inside look at modern web browser," part 3 (Mariko Kosaka, Chrome developer blog)** — the canonical narrative walk from DOM+CSSOM through style to layout trees, with the pipeline framing this guide follows.
- **Chrome RenderingNG architecture docs (developer.chrome.com, Chris Harrelson et al.)** — "RenderingNG architecture" and "Key data structures" describe computed styles, the layout tree, and the immutable fragment tree as they exist in current Chrome.
- **Blink documentation in the Chromium source tree** — `renderer/core/css/style-invalidation.md` ("Style Invalidation in Blink") is the primary source on invalidation sets; the sibling doc on style recalc covers the marking/recalc split.
- **web.dev, "Reduce the scope and complexity of style calculations" (Paul Lewis)** — the applied companion: measuring Recalculate Style, affected-element counts, and selector cost in DevTools.
- **CSS Cascading and Inheritance spec (CSS Cascade, W3C)** — the normative definition of cascade origins, layers, specificity, and the specified→computed→used value chain.

## Check yourself

1. Why do engines match selectors right-to-left, and what data structure makes most rules free to reject?
2. Name four ways the layout tree differs structurally from the DOM.
3. You toggle one class on `<body>` and DevTools reports 18,000 elements affected in Recalculate Style. Explain the mechanism that decided that number, and the two standard fixes.
4. What's the difference between the *marking* phase and the *recalc* phase of style invalidation, and when does each run?
5. `display: none` vs `visibility: hidden`: which one still pays layout cost while hidden, and which one pays a large one-time cost when revealed? Why?

<details><summary>Answers</summary>

1. Matching is per-element ("which rules apply to me?"), and most rules fail at the rightmost (key) selector in one comparison, before any ancestor walking. Rule bucketing — hash maps of rules keyed by the key selector's id/class/tag/attribute — means the element never even tests rules whose key selector it can't match.
2. Any four of: `display:none` subtrees are absent; non-visual elements (`head`, `script`) have no boxes; `::before`/`::after`/`::marker` create boxes with no DOM node; anonymous boxes wrap bare text mixed with blocks; `display:contents` removes an element's own box and promotes its children; one element can produce multiple layout objects.
3. Invalidation sets: at stylesheet parse time the engine precomputed, for that class name, which descendants/siblings could be affected by selectors mentioning it — evidently selectors like `body.x <broad thing>` cover most of the document. Fixes: move the toggled class onto (or near) the elements that actually change, and/or tighten the key selectors under the toggled ancestor so the invalidation set describes fewer elements.
4. Marking runs at mutation time: look up invalidation sets for the changed feature and flag possibly-affected elements dirty — no styles computed. Recalc runs batched at the next style update before layout (or synchronously if JS forces a layout-dependent read): recompute styles for dirty subtrees only and diff to schedule layout/paint.
5. `visibility: hidden` stays in the layout tree, so it's laid out on every relevant reflow while hidden but is cheap to reveal. `display: none` is absent from the layout tree — zero layout cost while hidden — but revealing it must build styles, layout objects, and paint for the whole subtree at once.

</details>

## TL;DR

- Style recalc joins DOM + CSSOM into one **computed style per element**: every property resolved via cascade (origin → specificity → source order), inheritance, and initial values.
- Matching runs **right-to-left from the key selector**, over **bucketed rules**, so most rules cost one failed comparison; your rightmost compound matters more than stylesheet size.
- Geometry-dependent values (percentages needing a containing block) are *not* resolved here — that's the Style/Layout boundary.
- The **layout tree ≠ DOM**: `display:none` gone, `visibility:hidden` present, pseudo-elements and anonymous boxes added, `display:contents` boxes removed.
- Mutations don't recompute anything — they **mark** dirty elements via precomputed **invalidation sets**; recalc runs batched per frame over dirty subtrees, and the style diff decides whether layout/paint follows.
- Blast radius of a class toggle = union of what every selector mentioning that class implies; `body.x *`-shaped selectors turn one toggle into a document-wide recalc.
- Sibling combinators and `:nth-child` mean inserting one node can restyle siblings you never touched.
- Debug loop: **Recalculate Style block → "Elements affected" → grep selectors for the toggled feature → tighten key selector or relocate the class → re-trace**; use Selector Stats when duration is high but scope is small.
