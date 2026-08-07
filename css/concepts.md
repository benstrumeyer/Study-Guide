# CSS — Concepts

The route up this guide's ten lessons, and **why the order is what it is**.

Each section gives a **Cluster** (the group of ideas that lesson actually teaches) and a
**Handle** (the one sentence to hold onto — the thing that makes the rest recoverable). The
ladder is not ten unrelated topics; it is four arcs stacked on each other.

Related: [rubric](./rubric.md) · [reference](./documentation.md) · [tools](./tools.md) ·
[debug](./debug.md) · [high-level lesson](./high-level-lesson.md)

---

## The shape of the ladder

```mermaid
flowchart TD
  subgraph A["Arc 1 — Space (L1-L2)"]
    L1["L1 Box model &amp; flexbox<br/>one axis, plus the cascade"]
    L2["L2 Grid layout<br/>two axes at once"]
  end
  subgraph B["Arc 2 — Indirection (L3-L4)"]
    L3["L3 Custom properties, @layer, :has()"]
    L4["L4 Container queries"]
  end
  subgraph C["Arc 3 — Motion &amp; the machine (L5-L8)"]
    L5["L5 FLIP list animation"]
    L6["L6 oklch color"]
    L7["L7 View Transitions"]
    L8["L8 Rendering &amp; jank"]
  end
  subgraph D["Arc 4 — Systems (L9-L10)"]
    L9["L9 Token pipeline"]
    L10["L10 Multi-brand distribution"]
  end

  L1 --> L2 --> L3 --> L4 --> L5 --> L6 --> L7 --> L8 --> L9 --> L10

  L1 -. "specificity is what @layer replaces" .-> L3
  L5 -. "FLIP is what the browser does for you" .-> L7
  L6 -. "color-mix + oklch generate the shades" .-> L10
  L8 -. "explains why L5 and L7 are cheap" .-> L5
```

The arcs answer four escalating questions: **how does space get divided** (L1–L2), **how do I
stop hardcoding decisions** (L3–L4), **how does the browser actually draw and move things**
(L5–L8), and **how does all of this survive at organization scale** (L9–L10).

---

## L1 — Box model & flexbox
[lessons/L01-box-model-flexbox.md](./lessons/L01-box-model-flexbox.md)

**Cluster:** the box model (content / padding / border / margin), `box-sizing`, margin collapse,
the flex container's two axes with `justify-content` and `align-items`, and the cascade's
conflict-resolution order — origin and importance, then specificity as a four-column score, then
source order.

**Handle:** *Every layout question is "how big is this box, which rule wins, and how do siblings
share the leftover space."*

**Why first:** nothing above this level is safe without it. Grid tracks distribute leftover
space, so you need to know what a box's size includes before `fr` means anything. And the
specificity score introduced here is the exact problem `@layer` exists to solve at L3 — you
can't appreciate the fix until you can compute the score by hand and feel where it goes wrong.
This is also the level where the debugging reflex starts: read the Styles panel's struck-through
declarations instead of escalating with `!important`.

---

## L2 — Grid layout
[lessons/L02-grid-layout.md](./lessons/L02-grid-layout.md)

**Cluster:** tracks and the `fr` unit, `grid-template-areas` as a named layout map,
auto-placement, `gap`, line numbers as the lower-level primitive, and the `minmax(0, 1fr)`
overflow fix.

**Handle:** *Describe the structure once on the parent; children say where they live by name.*

**Why here:** flexbox is one-dimensional, so it teaches axis thinking cleanly with one variable.
Grid then adds the second dimension without any new mental model — same "container decides,
children participate" shape, now in two directions. Crucially, grid is where layout stops
depending on the viewport at all: the layout is defined by the track structure, not by
breakpoints bolted on afterward. That reframing is what makes container queries at L4 feel like
the obvious next step rather than an exotic feature.

```mermaid
flowchart LR
  Q1{"How many axes<br/>does this layout need?"}
  Q1 -->|One| F["Flexbox (L1)<br/>toolbar, nav, centering"]
  Q1 -->|Two| G["Grid (L2)<br/>page shell, dashboard"]
  G --> Q2{"Track overflowing<br/>from a wide child?"}
  Q2 -->|Yes| M["minmax(0, 1fr)"]
  Q2 -->|No| OK["Ship it"]
  F --> Q3{"Unexpected gap<br/>between blocks?"}
  Q3 -->|Yes| C["Margin collapse (L1)<br/>never happens in flex or grid children"]
  Q3 -->|No| OK
```

---

## L3 — Custom properties, `@layer`, and modern selectors
[lessons/L03-custom-props-theming.md](./lessons/L03-custom-props-theming.md)

**Cluster:** `--token` / `var()` as real cascading, inheriting properties; scoped token
overrides; `@layer` as an ordering that sits above source order and beneath origin, with
unlayered rules outranking every layer; `:has()` as the first parent selector; `:is()` vs
`:where()` specificity; logical properties.

**Handle:** *Name the decision once, then control which group of rules wins — instead of
out-specifying anyone.*

**Why here:** this is the first level of indirection, and it lands right after L1–L2 for two
reasons. First, it directly resolves the L1 pain: specificity fights get replaced with an
explicit chapter order. Second, tokens introduced here are load-bearing for the rest of the
ladder — L6 derives colors from them, L9 stacks three tiers of them, L10 distributes them across
platforms. Learning `var()` as "just a variable" is enough for now; L9 turns it into a contract.

```mermaid
flowchart TD
  R["Two rules set the same property.<br/>Which one paints?"]
  R --> O{"Different origin,<br/>or !important involved?"}
  O -->|Yes| OW["Origin and importance decide.<br/>Stop here."]
  O -->|No| LY{"Are they in cascade layers?"}
  LY -->|"One is unlayered"| UN["Unlayered wins,<br/>regardless of specificity."]
  LY -->|"Both layered, different layers"| LO["Later layer in the<br/>@layer order wins."]
  LY -->|"Same layer, or no layers"| SP{"Specificity tuple<br/>(inline, IDs, classes, elements)"}
  SP -->|Different| HI["Higher tuple wins,<br/>compared left to right."]
  SP -->|"Exact tie"| SO["Last rule in<br/>source order wins."]
```

That diagram is the whole of L1's cascade plus L3's layer step, in one place. It is the single
most useful thing to be able to redraw from memory.

---

## L4 — Container queries
[lessons/L04-container-queries.md](./lessons/L04-container-queries.md)

**Cluster:** `container-type: inline-size`, `container-name`, the `@container` at-rule, why
`inline-size` beats `size`, the containment side effect, the descendants-only direction rule,
nested containers, and `cq` units.

**Handle:** *The component asks how wide its own slot is — the window is irrelevant.*

**Why here:** L2 taught that layout should come from structure rather than breakpoints; L3
taught that decisions should be named once and reused. L4 is where those two ideas meet at the
component boundary. A component that reads the viewport can't be moved; a component that reads
its container can be dropped anywhere. This is also the level that makes the design-system arc
(L9–L10) plausible at all — a distributed component library only works if its components are
context-independent.

The mechanism is worth holding precisely, because it explains the containment side effect:

```mermaid
sequenceDiagram
  participant P as Page layout
  participant C as Container element
  participant Q as At-container rules
  participant K as Child component
  P->>C: assign the slot's width
  Note over C: containment means the container<br/>is NOT sized by its children
  C->>Q: publish computed inline size
  Q->>K: apply the matching size branch
  K-->>C: render at the chosen layout
  Note over C,K: no JavaScript, no ResizeObserver,<br/>no viewport reading anywhere
```

Read the containment rule off that diagram: if children could size the container, the size the
query needs wouldn't exist yet when the query runs.

---

## L5 — FLIP list-reorder animation
[lessons/L05-flip-list-animation.md](./lessons/L05-flip-list-animation.md)

**Cluster:** main thread vs compositor thread, the four FLIP steps, `getBoundingClientRect()`,
`useLayoutEffect` as the after-commit-before-paint slot, `requestAnimationFrame` separating
Invert from Play, and `will-change` as a deliberate layer-promotion hint with a GPU-memory cost.

**Handle:** *Move the element instantly, then lie about where it was with a transform — the only
thing actually animating is the cheapest property the browser has.*

**Why here:** L1–L4 were all about the static frame. L5 is the first time the *cost* of a CSS
choice becomes the point rather than a footnote. It is deliberately placed before the two levels
that depend on it: L7's View Transitions is the browser performing this same technique on your
behalf, and L8 is the full theory of the thread split that FLIP is exploiting. Doing FLIP by
hand first is what makes L7 read as convenience rather than magic.

---

## L6 — Modern color: oklch
[lessons/L06-oklch-color-system.md](./lessons/L06-oklch-color-system.md)

**Cluster:** the `oklch(L C H)` axes, why hsl's lightness label misrepresents perceived
brightness across hues, `color-mix(in oklch, …)` for tints and shades, relative color syntax
deriving a variant from a token, `display: subgrid`, and `@supports` feature detection.

**Handle:** *In oklch, equal lightness numbers mean equal perceived lightness — so a palette can
be generated instead of hand-picked.*

**Why here:** it needs L3's custom properties (relative color syntax operates on a token) and
it feeds L9–L10 (a brand ships one hue, and the scale is derived at build or paint time). It
sits mid-ladder rather than early because generating a palette is only worth automating once
you have somewhere to put the tokens. The subgrid material rides along because the palette
demo needs swatch and label rows to share column tracks — a concrete reason to learn it rather
than an abstract one.

---

## L7 — View Transitions & scroll-driven animation
[lessons/L07-view-transitions.md](./lessons/L07-view-transitions.md)

**Cluster:** `document.startViewTransition(callback)` and its six-step lifecycle,
`view-transition-name` pairing, root group vs named groups, the
`::view-transition-old()` / `::view-transition-new()` pseudo-elements as customization surface,
the per-frame name-uniqueness constraint, passive scroll listeners for progress, and
capability-based progressive enhancement.

**Handle:** *Hand the browser two states and a name; it does the FLIP work you did by hand at
L5.*

**Why here:** strictly after L5. The API's default behavior is described in terms of the
technique you already implemented, so the whole level collapses into "same idea, browser-owned,
plus a CSS customization surface." The progressive-enhancement pattern — feature-detect, and
run the identical callback synchronously when the API is absent — is also the first time the
guide asks you to ship something whose motion is optional but whose behavior is not.

---

## L8 — Rendering & jank prediction
[lessons/L08-rendering-jank-lab.md](./lessons/L08-rendering-jank-lab.md)

**Cluster:** the layout dirty bit and forced synchronous flush, batching reads before writes,
stacking contexts and their surprising triggers, Block Formatting Contexts, the containing block
for absolutely positioned elements, compositor-only vs paint-triggering properties, and the
zero-runtime vs runtime CSS-in-JS cost model.

**Handle:** *Reading layout after writing style forces the browser to finish the work early —
and which CSS property you pick decides which thread does the work at all.*

**Why here:** this is the theory chapter, placed *after* three levels of practice on purpose.
L5 and L7 both work by staying on the compositor; L8 finally explains the machine that makes
that true, and adds the failure modes those levels didn't need — thrash, stacking contexts,
BFCs, containing blocks. It also converts the guide's debugging advice from tips into
predictions: once you know what dirties layout, you can predict jank before recording a trace.

```mermaid
flowchart TD
  W["JS writes a geometry property<br/>(width, padding, font-size)"] --> D["Layout dirty bit set"]
  D --> R{"Does JS now read a<br/>layout property?"}
  R -->|"Yes — offsetWidth, getBoundingClientRect, scrollTop"| FL["Forced synchronous flush:<br/>style + layout run now"]
  R -->|No| L["Layout runs once,<br/>at the normal frame boundary"]
  FL --> LOOP{"Inside a loop?"}
  LOOP -->|Yes| BAD["N flushes — layout thrash"]
  LOOP -->|No| OK1["One extra flush, tolerable"]
  BAD --> FIX["Fix: batch all reads,<br/>then all writes"]
  FIX --> L
  L --> CH{"Which property changed?"}
  CH -->|"transform / opacity"| COMP["Compositor thread only —<br/>no layout, no paint"]
  CH -->|"box-shadow, background, color, filter"| PT["Paint on the CPU"]
```

---

## L9 — The token pipeline
[lessons/L09-token-pipeline.md](./lessons/L09-token-pipeline.md)

**Cluster:** the three tiers — primitives (the only literal values), semantic aliases (intent),
component slots (local reinterpretation); the never-reference-a-primitive constraint; the
`--<tier>-<category>-<variant>` naming pattern; `@layer` pairing so token defaults sit below
component rules; and debugging a re-theme by walking the `var()` chain.

**Handle:** *Three levels of reference turn variables into a contract: change one primitive,
and everything downstream re-themes without a component edit.*

**Why here:** it is L3's custom properties, promoted from convenience to architecture — which is
why it can't come earlier, and why nothing new about the CSS mechanism is introduced. What's new
is the *discipline*. The tier constraint is the load-bearing rule, and the reason it's worth the
ceremony only becomes visible at L10, when a second brand shows up.

```mermaid
flowchart LR
  P["Tier 1 — Primitives<br/>--primitive-primary500: hex"] --> S["Tier 2 — Semantic<br/>--color-brand: var(primitive)"]
  S --> C["Tier 3 — Component slots<br/>--btn-bg: var(--color-brand)"]
  C --> U["Component rule<br/>background: var(--btn-bg)"]
  X["Component reaching<br/>straight for a primitive"] -.->|"breaks the brand swap"| U
  B1["Brand A values"] --> P
  B2["Brand B values"] --> P
  classDef bad stroke-dasharray: 4 3
  class X bad
```

The dashed edge is the whole governance story in one line: it works, it looks harmless, and it
is exactly what fails when a second brand arrives.

---

## L10 — Multi-brand token distribution
[lessons/L10-multi-brand-tokens.md](./lessons/L10-multi-brand-tokens.md)

**Cluster:** one token source of truth; Style Dictionary's transforms (normalize a value for a
target) and format templates (emit the file shape); web CSS custom properties vs a React Native
JS object with no cascade; a CI build so generated files are never hand-edited; governance —
versioned dependency, reviewed semantic diffs, deprecation cycle for renames; Figma-side token
sync; per-brand verification in a component workbench; and deriving tints with
`color-mix()` + `oklch`.

**Handle:** *Same names, same meanings, different shapes — the transform pipeline is the only
thing that knows the shape.*

**Why last:** it is the only level where every earlier arc is simultaneously load-bearing.
Components must be context-independent (L4) or they can't be redistributed. The color scale is
generated, not hand-authored (L6). Cascade precedence between token defaults and component rules
is deliberate (L3, L9). And the governance rules only make sense once you've felt the tier
constraint from the inside (L9). Nothing here is a new CSS feature — it is the organizational
consequence of everything below it.

---

## If you get stuck

The [rubric](./rubric.md) has a "stuck between N and N+1" line per level — those are written as
observable symptoms, not feelings, so use them to locate yourself rather than guessing.
For symptom-first troubleshooting go to [debug](./debug.md); for the instruments named
throughout these lessons go to [tools](./tools.md).
