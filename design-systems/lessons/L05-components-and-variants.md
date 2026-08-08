# L05 — Components and Variants

> **A component is a public API first, markup second.** The implementation details are yours to change; the contract is your consumers' to rely on.

**Tier:** Intermediate  ·  **Lesson handle:** Two or three components — at least one primitive and one composition — built with a variants-engine API, full interaction states, token-only styling, and a written rule for what does and does not earn a place in the system.

---

## Intuition

Picture a vending machine in the break room. It has a small, labeled set of buttons on the front: B4 for chips, C2 for a granola bar, a size selector for small or large. You press the buttons, you get your snack. You have no idea what's happening inside — what motors are turning, how the inventory is tracked, which shelf it came from. The interface is clean and predictable. The internals are entirely hidden.

Now imagine if the vending machine exposed its internals. A panel of 40 unlabeled switches. Half of them do nothing. Flip the wrong combination and you get a bag stuck on the coil, or worse, two bags fall and you've taken someone else's chips. The machine still works, technically, but everyone who uses it has to carry around a mental model of the machinery. Some people give up and just bring lunch from home.

A component in a design system is the first machine, not the second. The prop surface is the button panel: small, obvious, labeled, with a predictable mapping from input to output. The JSX tree, the class names, the token lookups, the ARIA attributes, the event handlers — all of that is the machinery hidden behind the door. Your consumer should never need to reach inside. When they do, it's a signal that your API has a gap, not that they should be given more access.

This intuition runs deeper than it first appears. The moment a consumer reaches past your API — adding a one-off `className`, manually overriding a CSS custom property at the call site, passing an arbitrary `style` prop to patch a gap — you have lost the ability to change the internals safely. They have coupled themselves to your implementation. The vending machine's door is now propped open, and any rearrangement of the shelves will break their workflow.

The discipline of building components well is, at its core, the discipline of designing the button panel before you wire up the machinery. Start with the API. Write it down. Ask what the narrowest, most complete set of labeled buttons is. Only then start building what's behind the door.

---

## What's actually happening

### The prop surface: small and deliberate

When you design a component's public API, the question is not "what might someone someday want to configure?" That question leads to 40 unlabeled switches. The question is: "what are the genuine, exhaustive variants and states this component must express, and what is the minimum set of props that covers all of them?"

In practice, a well-designed primitive component usually exposes a handful of semantic props:

- **`variant`** — the visual and/or semantic role (e.g., `primary`, `secondary`, `destructive`, `ghost`). This is the most important prop. It names a distinct communicative purpose, not a style.
- **`size`** — when genuine size differences exist in the design language (e.g., `sm`, `md`, `lg`). Not every component needs this.
- **`state` or discrete state booleans** — but handled carefully (more on this below).
- **Standard HTML passthrough** — forwarding native attributes like `type`, `aria-label`, `data-*`, `onClick`, etc., so consumers are not blocked by your API from doing normal things.

What the prop surface must not become is a mechanism for arbitrary visual customization. Props like `backgroundColor`, `borderRadius`, `paddingX`, or `textColor` are a sign that you are exposing the internals. They invite call-site CSS in disguise. They couple consumers to visual implementation details that should be owned entirely by the token layer and the variants engine. If a consumer genuinely needs a visual variation that none of your variants cover, the right answer is either to add a named variant to the system or to acknowledge that what they need is product-specific and does not belong in the system.

This is a hard line to hold. Engineers are accustomed to utility-first CSS, where you mix arbitrary values freely, and it feels constraining to be told "no, you may only pick from these four variants." The constraint is the feature. It is how the system maintains consistency. Every time you open a gap in the prop surface that allows arbitrary styling, you create a potential drift point. The audit a year later will reveal seventeen different shades of button background that nobody intended.

### Classification: primitives, compositions, and patterns

Not all components are the same kind of thing, and conflating them leads to bad placement decisions.

**Primitive components** are atomic building blocks. They represent one distinct UI element and generally do not contain other system components as children — or if they do, only in tightly constrained ways. Button, Input, Checkbox, Radio, Badge, Avatar, Tooltip, Spinner — these are primitives. They are the vocabulary of the design language. Every other thing in the system is assembled from them.

**Compositions** are components built by assembling primitives. A Card is a composition: it contains a surface, perhaps an Avatar, some typographic tokens, maybe a Button. A Modal is a composition: it contains a backdrop, a container, a header, a close button, and a footer region. A Menu is a composition of a trigger (often a Button), an overlay, and a list of items. Compositions represent reusable, meaningful combinations that appear across many product surfaces in the same shape.

**Patterns** are reusable solutions that combine components — and often product-specific content and state — into a complete flow or screen region. A confirmation dialog pattern, an empty-state pattern, an inline-edit pattern. Patterns are often documented as guidance rather than shipped as a single component, because they frequently need product customization at their interior.

The classification matters for two reasons. First, primitives belong in the system almost by definition — they are the atoms. Compositions earn a place in the system when the same shape appears across many surfaces with no meaningful variation. Patterns are often better documented than packaged. Second, the classification guides how you design the API: primitives tend to have tight, closed APIs; compositions need thoughtful slot and composition APIs to allow interior customization without sacrificing the outer contract.

### The over-inclusion danger

The most common mistake made by design systems that gain early momentum is pulling in too many components too fast. A component that is product-specific — one team's billing form layout, one product's hero banner structure — gets added to the system because it seemed reusable at the time. It ends up owned by the system team, blocking them from evolving it, yet the one product team that uses it is reluctant to give it up.

The problem compounds over time. A bloated system is a slow system to upgrade. Every product team's surface depends on every component, so when you make a change, the blast radius is enormous. Teams start pinning to old versions. Adoption diverges. The system becomes the thing everyone complains about but nobody updates.

The question that earns a component a place in the system is not "could this be reused?" It is: **"is this already being solved in three or more places with drift between them, and is the pattern stable enough to have a clear canonical shape?"** Three independent implementations with visible drift is evidence of real convergence value. One team's creative interpretation of a layout is not.

This question should be written down — literally, as a one-paragraph rule in your contribution docs — and applied consistently. When in doubt, the answer is: stay product-local. The system can always pull something up later when the evidence is clear. It cannot easily push things back out.

### Variant modeling: a variants engine over a nest of booleans

The naive approach to component variants is a pile of boolean props: `isPrimary`, `isSecondary`, `isDestructive`, `isSmall`, `isLarge`, `isLoading`, `isDisabled`, `isFullWidth`. This is how most component libraries start, and it is a trap.

Boolean prop explosion has two failure modes. The first is combinatorial impossibility: if you have five booleans that each independently toggle some style, you have 32 possible combinations, and most of them are either meaningless or visually broken. Nobody sat down and designed `isPrimary + isSecondary + isDestructive + isSmall + isLoading = true`. What does that even render? The second failure mode is that booleans provide no exhaustiveness guarantee. A new engineer on your team adds `isOutlined` as a quick fix, it never gets reviewed for token alignment, and you now have a variant that exists in code but not in the design file and does not follow the semantic token structure.

A variants engine solves both problems by making variant modeling **declarative and exhaustive**. Instead of booleans, you define a schema: a `variant` prop accepts exactly `primary | secondary | destructive | ghost`. A `size` prop accepts exactly `sm | md | lg`. Compound variants — style rules that only apply when two specific prop values are combined — are explicit, not implicit. The engine generates the class names or style objects from this schema at build time or definition time, and any combination not in the schema is simply not possible to express.

The specific implementation — whether you use a class-variance-authority-style recipe, a CSS-in-JS approach, Tailwind's `cva` function, or a bespoke object mapping — matters less than the structural discipline. A `cva`-style schema for a Button looks like this:

```typescript
import { cva } from "class-variance-authority";

const button = cva("btn", {
  variants: {
    variant: { primary: "btn-primary", secondary: "btn-secondary", ghost: "btn-ghost" },
    size: { sm: "btn-sm", md: "btn-md", lg: "btn-lg" },
  },
  defaultVariants: { variant: "primary", size: "md" },
});

// button({ variant: "primary", size: "lg" }) -> "btn btn-primary btn-lg"
```

Every combination the schema does not declare is simply not a value `variant` or `size` can take — TypeScript rejects it before the component ever renders. What matters is:

1. Every variant is named and documented, not inferred from booleans.
2. The variant-to-token mapping is explicit and reviewable, not scattered through conditional logic.
3. Adding a new variant requires touching the schema, which makes it visible in code review.
4. Impossible combinations are either not expressible or produce a clear default, not a visual accident.

The resulting code is more readable, more auditable, and more honest about what the component actually supports.

### Interaction states: all of them, all token-driven

A component that handles only the happy-path visual state is not production-ready. Every interactive component must address the full set of interaction states, and every one of those states must be expressed through tokens, not hardcoded values.

**Hover** — the lightest touch of feedback; typically a subtle background or border shift. Token: the semantic hover variant of whichever color role the component uses (e.g., `color-background-primary-hover`).

**Focus** — indicates that the element has keyboard or programmatic focus. This is not the same as `focus-visible`. You may suppress the focus ring on click in many design systems, but you must never suppress it entirely.

**Focus-visible** — the state the browser applies when the element was focused via keyboard navigation rather than a mouse click. This is the state where the visible focus indicator must appear, and its visibility is not optional — it is a WCAG requirement. The token here is typically a dedicated `color-focus-ring` semantic token, often the same value across all interactive components for consistency.

**Active** — the pressed state, when the mouse button or touch is held down. Typically a slightly deeper or shifted color versus hover. Easy to skip; noticeable in feel when present.

**Disabled** — the state where the component is not interactive. Disabled components need a consistent visual treatment (reduced opacity is common, though not sufficient alone) and must remove themselves from tab order. The key pitfall: `disabled` buttons in HTML lose their event handlers but also lose their ARIA role context in some edge cases; test carefully.

**Loading** — when a component is awaiting an async result. This is the most commonly forgotten state. A Button that triggers an API call needs a loading state that blocks double-submission, communicates that work is in progress, and does not flash confusingly. This often means disabling the button during load, showing a spinner or label change, and maintaining consistent size so the layout does not jump.

Every one of these states must be expressed through semantic tokens, not hardcoded hex values or opacity constants. If your focus ring is `#0077ff` hardcoded and your theme swaps to a product with a green focus ring, you will have to hunt that value down manually. If it is a `color-focus-ring` token, the theme swap handles it.

### Controlled vs uncontrolled: the explicit decision

Any component that manages internal state — an open/closed menu, a checked checkbox, a filled text input — faces a fundamental API design question: does the consumer own the state (controlled) or does the component own the state (uncontrolled)?

This is not primarily a React question, though React's model is the most explicit about it. It is a question about who is responsible for what.

A **controlled** component accepts a value prop and an onChange handler. It renders exactly what the consumer tells it to. It has no internal state for the value. The consumer is fully in charge: they can validate, transform, persist, or derive the value however they need. The tradeoff is that every consumer must wire up state management.

An **uncontrolled** component manages its own state internally. The consumer can optionally provide a `defaultValue` to set the initial state, but after that, the component is on its own. The consumer can read the final value when they need it (via a ref and the DOM, or via a callback), but they do not drive the render cycle. The tradeoff is less flexibility: the consumer cannot programmatically reset, correct, or validate on every keystroke without fighting the component.

The important thing is to **make this decision explicitly and document it**. The worst outcome is a component that is nominally controlled but has internal state that sometimes overrides the value prop, leading to flickering or surprising behavior when the consumer tries to reset. Pick a model, implement it cleanly, and document it clearly in the component's API reference. For form inputs, offering both modes (via a `defaultValue` prop for uncontrolled and a `value` + `onChange` pair for controlled) is the idiomatic web platform choice, and it serves the widest range of consumers.

### Headless + styled: separating behavior from appearance

The hardest part of building accessible interactive components from scratch is not the styling. It is the behavior: keyboard navigation, focus management, ARIA attributes, dismissal logic, scroll lock, portal rendering for overlays, touch handling for mobile. A dropdown menu alone has a non-trivial behavior contract — arrow keys, Home/End, type-ahead search, escape to close, focus return, correct `role` and `aria-expanded` attributes, submenu behavior.

Getting this right is a significant engineering investment, and it is an area where handcrafted implementations frequently have subtle bugs that only appear during screen reader testing or keyboard-only navigation. The observation that motivated the headless component ecosystem is that **behavior and accessibility are the hard, stable part; styling is the easy, variable part**. Most teams have the ratio backwards — they think styling is the work and behavior is a checklist.

A headless (unstyled) primitive library supplies correct behavior and accessibility with zero styling. The component renders with all the right ARIA attributes, keyboard event handlers, focus management, and accessibility semantics, but it has no visual opinions at all. Your design system wraps it in a thin styled layer that applies your tokens, your variant classes, your visual treatment — and inherits the behavior for free.

The spectrum of approaches looks like this:

**Bespoke styled component** — you own the full stack, behavior included. Maximum control, maximum maintenance burden. Appropriate for simple primitives (a Button does not have complex behavior). Risky for complex interactive components (a combobox, a date picker, a rich tooltip) where the behavior surface is large and accessibility requirements are demanding.

**Variants-engine component** — you still own the full stack, but the style-to-token mapping is driven by a declarative schema rather than imperative conditionals. This is the right approach for most primitives and many compositions.

**Headless primitive + thin styled layer** — you delegate behavior to a library that has already solved keyboard navigation and accessibility, and you focus entirely on the visual contract. This is the right reach for complex interactive components, especially any component that manages overlays, focus traps, or complex keyboard interaction patterns.

The decision is not all-or-nothing. A design system can use bespoke styled components for simple primitives and headless primitives for complex interactive components. The key is being deliberate about where you are on this spectrum and why — and documenting that decision so future contributors do not blindly reinvent complex behavior when a solid foundation already exists.

---

## The workflow (copy this)

1. **Write the API first, on paper.** Before opening your editor, write down the component's name, its props, the allowed values for each prop, and a one-sentence description of each variant. Ask: "Is this the narrowest set of props that covers all genuine use cases, with no gaps?" Get design review on this spec before writing code.

2. **Classify the component.** Primitive, composition, or pattern? Does it earn a place in the system (three-or-more diverging implementations, stable shape)? Write the justification in the API spec doc.

3. **Choose your variants approach.** For most components, a variants engine (recipe/cva-style) is the right default. For simple stateless components with one or two variants, a plain object mapping is fine. Avoid conditional chains of ternaries and booleans.

4. **Wire every style to a token.** Open your semantic token map. Every color, spacing, radius, shadow, and typography value the component uses should trace to a semantic token. If you find yourself writing a raw hex value, a hardcoded pixel size, or an arbitrary opacity, stop and find or create the right token.

5. **Cover all interaction states explicitly.** Go through the checklist: hover, focus, focus-visible, active, disabled, loading. Write styles for each. For disabled and loading states, also handle the behavioral aspect — remove from tab order, block double-submission.

6. **Make the controlled/uncontrolled decision.** Decide explicitly. Implement cleanly. Document it in the API reference.

7. **Decide on the behavior ownership model.** For simple components, own the full stack. For complex interactive components, evaluate whether a headless primitive is the right foundation.

8. **Write the inclusion rule for your contribution docs.** A single paragraph: what evidence does a component need to be promoted to the system, and who reviews that decision?

9. **Test across states and tokens.** Render every variant at every interaction state. Switch to a different theme (even a mock one) and confirm that every value shifts correctly through tokens. Test keyboard navigation and screen reader output for any interactive component.

10. **Document alongside the code.** Every component gets: what it is and when to use it, when not to use it, every prop and its allowed values, live examples of each variant and state. This is the foundation for Rung 6.

---

## Produce the artifact

The deliverable is a **Component API spec + variants map** written for at least two components — one primitive and one composition. The spec lives beside the component code. Here is the template:

```markdown
# Component: [Name]

**Classification:** Primitive | Composition | Pattern
**System placement:** System | Product-local
**Justification:** [One sentence: why this earns a system slot, or why it stays product-local]

---

## API

| Prop | Type | Values | Default | Description |
|------|------|--------|---------|-------------|
| variant | string | primary \| secondary \| destructive \| ghost | primary | Visual and semantic role |
| size | string | sm \| md \| lg | md | Size scale |
| disabled | boolean | true \| false | false | Removes from interaction; applies disabled visual state |
| loading | boolean | true \| false | false | Blocks interaction; shows loading indicator |
| [other props] | | | | |

**State ownership:** Controlled | Uncontrolled | Both (with defaultValue)
**Behavior model:** Bespoke | Variants engine | Headless + styled layer

---

## Variants map

| variant | size | Token: background | Token: text | Token: border | Notes |
|---------|------|------------------|-------------|---------------|-------|
| primary | md | color-bg-primary | color-text-on-primary | none | Default |
| primary | sm | color-bg-primary | color-text-on-primary | none | Smaller padding via space-100 |
| secondary | md | color-bg-secondary | color-text-primary | color-border-default | |
| destructive | md | color-bg-danger | color-text-on-danger | none | |
| ghost | md | transparent | color-text-primary | none | Hover shows color-bg-subtle |

---

## Interaction state tokens

| State | Token used | Notes |
|-------|-----------|-------|
| hover | color-bg-[variant]-hover | Per-variant hover token |
| focus | — | Outline removed on click (focus-visible only) |
| focus-visible | color-focus-ring | Consistent across all interactive components |
| active | color-bg-[variant]-active | |
| disabled | color-bg-disabled, color-text-disabled | opacity-disabled applied to content |
| loading | Same as disabled visual | Spinner replaces or overlays label |

---

## Controlled / uncontrolled notes

[For stateful components: document the decision, the props involved, and the reset behavior.]

---

## Inclusion rule (to be added to contribution docs)

A component earns a system slot when:
1. Three or more independent product implementations exist with measurable visual or behavioral drift.
2. The canonical shape is stable — no open design questions about structure.
3. The system team or a designated reviewer has approved the API spec before implementation begins.

If fewer than three implementations exist, build product-local and revisit when evidence accumulates.
```

Write this for your Button (primitive) and your Card (composition) before writing a line of implementation code. If both specs fit neatly on one page, your API is probably well-scoped. If either spec is sprawling, look for the props you are trying to include speculatively and remove them.

---

## Pitfalls

**Pitfall 1: Boolean prop explosion**
The tell: your component has five or more boolean props that control styling — `isPrimary`, `isOutlined`, `isDanger`, `isSmall`, `isCompact`. Nobody audited the combinations. Some of them render broken UIs.
Fix: Collapse all visual variant booleans into a single typed `variant` prop. Collapse size variants into a single typed `size` prop. Use a variants engine to define the mapping exhaustively. Delete the booleans.

**Pitfall 2: Ad-hoc CSS at call sites**
The tell: consumers are routinely adding `className="!bg-red-500"` or `style={{ marginTop: '6px' }}` to your components to patch gaps in the API.
Fix: Treat each of these as a bug report. Either the token layer is missing a value, the variant set is incomplete, or the spacing/layout API on the component needs to support what they need. Resolve it in the system, not at the call site. If you allow a `className` escape hatch, document its intended use narrowly.

**Pitfall 3: Missing focus-visible / disabled / loading states**
The tell: your component looks great in the design mockup but falls apart under keyboard navigation; pressing Tab and then Space shows a broken focus state. Or the button submits twice because there is no loading state.
Fix: Make a checklist of all six interaction states and treat it as a hard requirement before a component ships. Write a Storybook story (or equivalent) for each state so they are permanently visible and reviewable.

**Pitfall 4: Styling with primitive tokens instead of semantic tokens**
The tell: your Button uses `color-blue-600` directly as its background. When the design system adds a dark mode, the Button does not respond because `color-blue-600` has no dark-mode binding.
Fix: Every style value in a component must point at a semantic token (`color-bg-primary`), never directly at a primitive token. The semantic layer is the seam for theming. Skipping it collapses the three-tier architecture.

**Pitfall 5: Product-specific components in the system**
The tell: your system ships a `BillingPlanCard` or a `UserProfileHero` — components used on exactly one product surface. When that surface evolves, the component becomes a maintenance burden and nobody can change it without negotiating.
Fix: Apply the inclusion rule strictly. Product-specific components stay product-local. If a pattern is genuinely reusable, it emerges from evidence across multiple surfaces — you do not decide in advance that it will be reused.

**Pitfall 6: Reinventing accessible interactive behavior from scratch**
The tell: your design system ships a custom dropdown menu or a combobox written entirely in-house. Three months later, a screen reader audit reveals that arrow key navigation, `aria-activedescendant`, and focus-on-open are all broken in subtle ways. The fix involves a multi-week rewrite.
Fix: For any component with complex keyboard and ARIA requirements — menus, comboboxes, date pickers, dialogs, tree views — seriously evaluate whether a headless primitive library provides a correct foundation. The behavior layer of interactive components is where bespoke implementations consistently underestimate the scope. Inheriting correct behavior from a battle-tested headless layer and wrapping it in your token-driven styles is almost always cheaper over time than owning the full behavior stack yourself.

---

## Terms used

- **Component API** — the public prop surface of a component (variant, size, state) that maps to token-driven styles and hides internals.
- **Variant** — a named visual or behavioral version of a component (primary/secondary, sm/md/lg) modeled declaratively rather than via boolean prop sprawl.
- **Variants engine** — a recipe or class-variance-style mapping (or framework equivalent) that declares the relationship between props and styles exhaustively.
- **Primitive component** — an atomic building-block component such as Button, Input, or Checkbox.
- **Composition** — a component built from primitives, such as a Card, Modal, or Menu.
- **Pattern** — a reusable solution combining components into a flow, such as a confirmation or empty-state pattern.
- **Headless (unstyled) primitive** — a component that supplies correct behavior and accessibility with no styling, wrapped by a thin styled layer.
- **Controlled vs uncontrolled** — whether a component's state is owned by the consumer (controlled) or managed internally (uncontrolled), an explicit API decision.
- **Interaction state** — a visual state a component must handle: hover, focus, focus-visible, active, disabled, loading.
- **Semantic token (alias token)** — a token named for its role (color-background-danger) that points at a primitive, forming the seam along which theming happens.
- **Component token** — the optional third tier of token, scoped to a specific component, that points at semantic tokens.
- **Drift** — the slow divergence between design intent and shipped code, or between two teams solving the same problem differently.
- **Inclusion bar** — the standard a request must clear to become a system component rather than staying product-local.
- **Bypass** — when teams route around the system rather than consume it; a diagnostic signal of friction, gaps, or lost trust.
- **Accessibility (a11y)** — the property of being usable by people with disabilities; baked into system components so every consumer inherits it.
- **Focus management** — controlling keyboard focus correctly, especially for overlays, menus, and dialogs.
- **ARIA** — accessibility attributes used only where native HTML semantics genuinely fall short.
- **Semantics (native)** — using correct HTML elements so assistive technology understands a component before any ARIA is added.

---

## Going deeper

**Read:** Before Rung 6, look at any component library you admire — open source or internal — and read the documentation page for one complex component (a combobox, a date picker, a dialog). Count how many interaction states are covered, how the controlled/uncontrolled decision is documented, and whether the inclusion rationale is anywhere visible. You will immediately see the gap between "shipped a component" and "shipped a component with a defensible API and complete documentation."

**Practice:** Take a component you have built before — a card, a button group, a modal — and write the API spec and variants map using the template from this lesson. If you find yourself adding more than six props, audit which of them are truly variant-level decisions and which are implementation details that should be hidden.

**Bridge to Rung 6:** A component with a clean API and complete interaction states is half the work. The other half is whether your consumers can discover it, understand it, and trust it enough to use it instead of rolling their own. That is the problem of documentation, live examples, and adoption — which is exactly what Rung 6 covers. The API spec you wrote in this lesson becomes the skeleton of the API reference page. The variants map becomes the matrix of Storybook stories. The inclusion rule becomes the contribution guideline that tells teams whether to build here or product-side. Nothing you did in this lesson is wasted; Rung 6 builds on it directly.
