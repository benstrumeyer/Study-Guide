# Semantic Token Layers and Aliasing

> **Re-skinning should mean rebinding aliases, not touching components**: the three-tier token architecture separates raw values, role-based meaning, and component-scoped overrides so that an entire theme swap is purely a data change.

**Tier:** Novice  ·  **Lesson handle:** A flat primitive set refactored into a three-tier architecture covering all token categories, with a written rule for what earns a semantic alias.

---

## Intuition

Imagine you are painting a house. In your garage you have fifty paint cans, each labeled with a precise color code: `crimson-deep-2`, `slate-mid-4`, `white-warm-1`. Those are your primitives — raw, accurate, exhaustive. You know exactly what pigment is in each can.

Now imagine handing those can labels to the painters working on different rooms and telling them to figure it out. One painter uses `crimson-deep-2` for the front door. Another uses it for a warning stripe in the hallway. A third uses it for a holiday decoration in the den. The color code is identical, but the *intent* is wildly different in each room, and nobody wrote it down.

Next year, the homeowner decides to go with a cooler palette. You have to call every painter and ask: "Which rooms did you use `crimson-deep-2` in, and did you mean it as a warning, a brand accent, or holiday decoration?" Half of them have left the project. The institutional knowledge is gone.

Semantic tokens are the solution to this. Instead of handing painters raw can labels, you post a chart on the wall:

- **wall-color** → `slate-mid-4`
- **trim-color** → `white-warm-1`
- **danger-accent** → `crimson-deep-2`

Now each painter picks up the instruction "paint the walls `wall-color`" without ever looking at a can label. When the homeowner switches palettes, you walk up to the chart and change three lines. Every painted room in the house updates correctly because everyone was pointing at the chart, not at the cans.

That chart is your semantic token layer. The can codes are primitives. The chart entries are aliases. The house is your product. The rooms are your components.

---

## What's actually happening

### The three tiers, defined precisely

A mature token architecture has three tiers. Each has a distinct job, and the boundaries between them are where the system's power lives.

**Tier 1 — Primitive tokens**

Primitives are the complete, exhaustive, value-named inventory of every raw design decision your system can make. They are named after what they *are*, not what they *do*. `red-600`, `space-400`, `font-size-300`, `radius-200`, `shadow-md`, `duration-200`, `ease-out`. They don't reference other tokens. They point at a final value: a hex code, a pixel measurement, a millisecond count.

The primitive tier is allowed to be large. A well-maintained color primitive set might have ten hues times ten steps each — a hundred color tokens. That is fine. Primitives are an internal inventory. Consumers should almost never reference them directly.

**Tier 2 — Semantic tokens**

Semantic tokens are named after what they *mean* in the interface. `color-background-danger`, `color-text-primary`, `space-inset-md`, `radius-interactive`, `duration-modal-entrance`. Each one points at a primitive. The semantic token does not hold a value; it holds a *reference*.

This is the aliasing tier. It is the seam along which theming happens. When you want to support a dark mode, you do not touch a single component. You create a second set of semantic alias bindings where `color-background-danger` might point at `red-500` instead of `red-600`, and the entire product re-renders correctly because every component consumes the semantic token, not the primitive.

The semantic tier is the most important tier to get right. It is where you commit to a vocabulary of intent.

**Tier 3 — Component tokens**

Component tokens are optional and scoped to a specific component. `button-background-primary`, `modal-border-radius`, `input-border-color-focus`. They point at semantic tokens (not primitives directly, as a rule). They exist when a component needs to be customizable at a granularity finer than the semantic tier allows — typically when you're building a white-label system where partners want to restyle individual components without affecting the global semantic palette.

Component tokens are a surgical tool. They are not the default. Most components in most systems do not need a dedicated component token tier; they read directly from semantics and are done.

### Why the indirection is worth it

An indirection layer costs you something. Every alias is another layer of abstraction a newcomer must trace through. You must acknowledge this honestly: the three-tier architecture is not free.

What you get in return is the ability to change the meaning of a visual property everywhere it appears, simultaneously, without touching component code. This is the theming seam. You change one alias binding. Every component that referred to that semantic token updates. Every platform that consumed that token — web, iOS, Android, print — updates from the same source.

The tradeoff is worth it specifically in three situations: (a) you need more than one theme, (b) you need dark mode or density modes, or (c) you want to communicate intent in the token name itself so engineers don't have to guess what `red-600` means in context. In any of those cases, the indirection pays for itself many times over.

If you have a single-brand, single-mode, small-team product and you are still in rapid experimentation, a two-tier architecture (primitives plus a thin semantic layer for color only) may be entirely appropriate. Don't build all three tiers on principle alone.

### Naming by role, not value

The single most important discipline in semantic token naming is: **the name must describe the role, never the value.**

`color-text-primary` is a good semantic name. It tells you where to use it (text), what role (primary — most prominent, highest contrast). It could point at `gray-900` in light mode and `gray-100` in dark mode. The name remains true in both cases.

`color-gray-900` is not a semantic name. It is a primitive leaked into the semantic tier. If you flip to dark mode and gray-900 is now on a dark background, the name is a lie.

`color-dark-text` is not a semantic name either. It encodes a value adjective ("dark") instead of a role. Dark relative to what? In dark mode, is dark text still valid? You'll end up with tokens whose names actively mislead you.

The role-naming rule also kills hardcoded references. When an engineer types `color: #1a1a2e` directly into a component stylesheet, they have bypassed the entire system. When they type `color: token(color-text-primary)` they have expressed intent and left the system free to manage the value. Hardcoded values are the primary source of drift between design and code. Semantic naming, enforced consistently, eliminates the temptation because the token name is more readable than the hex code.

### Full category coverage

A common mistake when building the semantic tier is to stop at color. Color is the most visible category and gets the most attention — but a system that has semantic color tokens and hardcoded `8px` border radii is still only half-baked. Every category that can vary by theme or by mode needs semantic coverage.

Here is the complete inventory of categories and the judgment calls each requires.

**Color**

The widest category. Typical role buckets: background (surface, page, sunken, overlay, danger, warning, success, info), foreground/text (primary, secondary, disabled, inverse, danger, warning, success, link), border (default, focus, danger), interactive (fill, hover, pressed, disabled). Cover all semantic states explicitly. Do not leave "warning text color" as a use-of-primitive guess.

**Typography**

Font family, font size, font weight, line height, letter spacing all need semantic names if they vary by context. `font-size-body`, `font-size-heading-lg`, `font-weight-emphasis`, `line-height-reading`. The primitive type scale might be `font-size-300`, `font-size-400`, etc. Semantic tokens express the *role* those sizes play.

**Spacing**

The most-used category after color. Primitives are a scale: `space-100`, `space-200`, `space-400`. Semantic tokens name the inset, gap, or stack role: `space-inset-sm` (padding inside a container), `space-stack-md` (vertical gap between stacked elements), `space-inline-lg` (horizontal gap). Whether you need this full semantic coverage for spacing depends on your system's variability; many teams keep a single primitive scale and reference it consistently without aliasing. Make the call based on whether spacing roles change across modes.

**Sizing (width/height)**

Interactive target sizes, icon sizes, avatar sizes. `size-icon-sm`, `size-icon-md`, `size-control-height-md`. These often map directly to spacing primitives at the primitive tier, but semantic naming communicates purpose.

**Border radius**

`radius-sm`, `radius-md`, `radius-lg`, `radius-full` as primitives. Semantic aliases: `radius-interactive` (buttons, inputs), `radius-card`, `radius-overlay` (modals, drawers). This category is one where theming has real value — a design language can shift from sharp to rounded by rebinding four aliases.

**Border width**

`border-width-thin`, `border-width-medium` as primitives. Often promoted directly to semantics as `border-width-default`, `border-width-focus`. Rarely needs a deep semantic layer, but should not be hardcoded.

**Elevation and shadow**

Shadow primitives: `shadow-sm`, `shadow-md`, `shadow-lg` (expressing a CSS box-shadow value). Semantic tokens: `elevation-card`, `elevation-dropdown`, `elevation-modal`. These communicate stacking intent and ensure consistent layering across the product.

**Z-index**

A frequently forgotten category. Z-index values hardcoded in components are a collision waiting to happen. Primitive tokens: `z-index-10`, `z-index-20`, etc. Semantic tokens: `z-index-dropdown`, `z-index-modal`, `z-index-toast`, `z-index-overlay`. Every team has experienced a tooltip appearing behind a modal because two components raced for z-index supremacy using magic numbers. A semantic z-index system ends that permanently.

**Motion: duration and easing**

Duration primitives: `duration-100` (very fast, ~100ms), `duration-200`, `duration-400` (visible, deliberate). Easing primitives: `ease-in`, `ease-out`, `ease-in-out`, `ease-spring`. These are genuinely primitive — they name a physical value or curve.

Semantic motion tokens communicate *when* an animation happens and at what weight: `duration-fade-short` (a quick UI response), `duration-modal-entrance` (a deliberate overlay appearing), `duration-skeleton-pulse` (a looping ambient animation). Easing lives at the primitive tier in most systems because the curve itself is the concept. But some systems define semantic easing tokens to pair duration and easing together as a single motion concept.

Motion tokens are also where reduced-motion behavior lives. A semantic token `duration-modal-entrance` can resolve to `0ms` when the user's operating system preference is `prefers-reduced-motion: reduce`. This is one of the most powerful things a token system can do for accessibility — bake the accommodation into the data layer so no component author has to remember to check the preference.

### Which categories live at which tier

Not every category needs all three tiers equally.

Easing curves are almost always primitives only. They name a physics concept. You rarely need a semantic alias for `ease-out` because the primitive name already communicates intent clearly. The exception: if your brand has a signature easing curve that must be applied to all interactive elements and you want to swap it in a rebrand, a semantic `easing-interactive` alias earns its keep.

Z-index is purely semantic (or even component-tier) in practice. Raw integers are not useful as primitives because their meaning is entirely relational. You want named layers, not numbers.

Color needs all three tiers most urgently. The primitive-to-semantic indirection is where color theming lives.

Typography often needs two tiers (primitive scale + semantic role names) but rarely a full component tier except in white-label systems.

Spacing and sizing are often kept at one or two tiers depending on variability. If your spacing scale does not change across modes, semantic aliasing of spacing adds friction without a corresponding benefit.

### The earns-an-alias rule

Write this rule down, literally, and add it to your system's contribution guidelines:

> A semantic alias earns its place if the indirection buys at least one of: (1) theming — the value changes across themes or modes, (2) reuse — multiple components share one named role and would otherwise reference the same primitive in parallel, (3) clarity — the role name communicates intent that the primitive value cannot.

If none of those three conditions are met, the alias is just a longer name for the same thing. It adds cognitive load without return. A semantic token that is a strict one-to-one rename of a primitive — `color-background-white` pointing forever and unconditionally at `white-100` — is not adding a theming seam, it is adding noise. Delete it or generalize it.

The flip side is also true: if you have a concept that clearly changes across modes (background color in dark mode) or is shared by many components (the default interactive focus color), it absolutely must be a semantic token. The rule cuts both ways.

### The spectrum: two-tier minimal to over-engineered four-plus tiers

No architecture is universally correct. The right depth depends on your system's scope.

**Two-tier minimal** — Primitives plus a single semantic color layer. Everything else (spacing, motion, radius) lives at the primitive tier and is referenced directly. This is appropriate for small, single-brand systems early in their lifecycle. It is fast to build, easy to understand, and gets you most of the benefit for color theming. The cost: you cannot theme non-color properties easily.

**Three-tier standard** — The full architecture described in this lesson. Primitives, semantics covering all categories, optional component tokens for high-variability components. The right choice for a design system serving multiple products, brands, or modes.

**Four-plus tiers** — A fourth tier sits between semantic and component tokens, usually called a "pattern tier" or "density tier." In practice, this is usually unnecessary and becomes a maze. If you find yourself reaching for a fourth tier, interrogate whether the semantic layer is doing its job. Over-aliasing creates indirection chains so long that engineers can no longer trace a token back to its final value without a tool.

---

## The workflow (copy this)

Follow these steps in order when refactoring a flat primitive set into a three-tier architecture.

**Step 1: Audit all current primitive usage.**

Pull every raw value currently hardcoded in your component stylesheets or used as flat token references. Group identical values together. You will often find that `#1a1a2e` appears eighty times in twelve different contexts, most of them unlabeled.

**Step 2: Group usages by role.**

For each cluster of identical values, ask: what is the *purpose* of this value in each usage? Is it always "the primary text color"? Sometimes "the card border color" and sometimes "the icon color"? Separate usages that share a value but serve different roles. They will need different semantic tokens even if they point at the same primitive today — because in a future theme they may diverge.

**Step 3: Name the semantic tokens.**

Using the naming-by-role discipline, write a semantic name for each identified role. Follow a consistent taxonomy: `category-role-variant` or `category-subcategory-state`. Examples: `color-background-danger`, `color-text-secondary`, `space-inset-sm`, `radius-card`, `z-index-modal`, `duration-tooltip-enter`.

**Step 4: Write the alias bindings.**

For each semantic token, write the primitive it points at. Keep this mapping in a structured format — JSON, YAML, or whatever your token transformation tooling consumes. Be explicit: every semantic token gets exactly one primitive as its value in each theme/mode.

**Step 5: Identify component tokens (if needed).**

Review your component inventory. Which components have style properties that partners or product teams need to override at a granularity below the semantic tier? Create component tokens sparingly, only for those properties, pointing at semantics.

**Step 6: Rewrite consumers.**

Update every component stylesheet to reference semantic tokens instead of primitives or hardcoded values. This is the migration step. Run it component by component, not all at once. Verify visually as you go.

**Step 7: Write and publish the alias rule.**

Document the rule for what earns a semantic alias and put it in your contribution guidelines. Every future token addition must pass this rule before it ships.

**Step 8: Set up enforcement.**

Add a lint rule or CI check that flags any component referencing a primitive token directly (outside of the semantic layer definition file itself). The primitives file is read-only to components. This enforcement keeps the architecture honest over time.

---

## Produce the artifact

Your deliverable is two things in one: a structured token file demonstrating the three-tier architecture across all categories, and a written alias rule. Here is a template covering all categories. Fill in your own values.

```yaml
# ─────────────────────────────────────────────────────────
# TIER 1 — PRIMITIVE TOKENS
# Named by value. Never referenced directly by components.
# ─────────────────────────────────────────────────────────

primitives:

  color:
    red:
      100: "#fff0f0"
      300: "#ffaaaa"
      600: "#d63031"
      700: "#b52828"
    blue:
      100: "#e8f4fd"
      400: "#4a9fde"
      600: "#2176ae"
    gray:
      0:   "#ffffff"
      100: "#f5f5f5"
      200: "#e0e0e0"
      500: "#9e9e9e"
      700: "#424242"
      900: "#1a1a1a"
    green:
      600: "#2d8a4e"

  font-size:
    100: "0.75rem"   # 12px
    200: "0.875rem"  # 14px
    300: "1rem"      # 16px
    400: "1.25rem"   # 20px
    500: "1.5rem"    # 24px
    600: "2rem"      # 32px

  font-weight:
    regular: 400
    medium:  500
    semibold: 600
    bold:    700

  line-height:
    tight:  1.2
    normal: 1.5
    loose:  1.75

  space:
    50:  "0.25rem"  # 4px
    100: "0.5rem"   # 8px
    200: "1rem"     # 16px
    300: "1.5rem"   # 24px
    400: "2rem"     # 32px
    600: "3rem"     # 48px

  radius:
    none:   "0"
    sm:     "0.25rem"
    md:     "0.5rem"
    lg:     "1rem"
    full:   "9999px"

  border-width:
    thin:   "1px"
    medium: "2px"
    thick:  "4px"

  shadow:
    sm:  "0 1px 2px rgba(0,0,0,0.08)"
    md:  "0 4px 8px rgba(0,0,0,0.12)"
    lg:  "0 12px 24px rgba(0,0,0,0.16)"
    xl:  "0 24px 48px rgba(0,0,0,0.20)"

  duration:
    50:  "50ms"
    100: "100ms"
    200: "200ms"
    300: "300ms"
    500: "500ms"

  easing:
    linear:     "linear"
    ease-in:    "cubic-bezier(0.4, 0, 1, 1)"
    ease-out:   "cubic-bezier(0, 0, 0.2, 1)"
    ease-in-out:"cubic-bezier(0.4, 0, 0.2, 1)"


# ─────────────────────────────────────────────────────────
# TIER 2 — SEMANTIC TOKENS
# Named by role. These are the tokens components consume.
# Each entry is an alias pointing at a primitive.
# ─────────────────────────────────────────────────────────

semantic:

  # COLOR — background
  color-background-page:          "{primitives.color.gray.0}"
  color-background-surface:       "{primitives.color.gray.100}"
  color-background-sunken:        "{primitives.color.gray.200}"
  color-background-overlay:       "rgba(0,0,0,0.48)"
  color-background-danger:        "{primitives.color.red.100}"
  color-background-success:       "#f0faf4"    # inline primitive acceptable for one-off
  color-background-info:          "{primitives.color.blue.100}"

  # COLOR — foreground / text
  color-text-primary:             "{primitives.color.gray.900}"
  color-text-secondary:           "{primitives.color.gray.700}"
  color-text-disabled:            "{primitives.color.gray.500}"
  color-text-inverse:             "{primitives.color.gray.0}"
  color-text-danger:              "{primitives.color.red.700}"
  color-text-link:                "{primitives.color.blue.600}"
  color-text-success:             "{primitives.color.green.600}"

  # COLOR — border
  color-border-default:           "{primitives.color.gray.200}"
  color-border-focus:             "{primitives.color.blue.600}"
  color-border-danger:            "{primitives.color.red.600}"

  # COLOR — interactive
  color-interactive-fill:         "{primitives.color.blue.600}"
  color-interactive-fill-hover:   "{primitives.color.blue.400}"
  color-interactive-fill-disabled:"{primitives.color.gray.200}"

  # TYPOGRAPHY
  font-size-body-sm:              "{primitives.font-size.100}"
  font-size-body-md:              "{primitives.font-size.300}"
  font-size-heading-sm:           "{primitives.font-size.400}"
  font-size-heading-md:           "{primitives.font-size.500}"
  font-size-heading-lg:           "{primitives.font-size.600}"
  font-weight-body:               "{primitives.font-weight.regular}"
  font-weight-emphasis:           "{primitives.font-weight.semibold}"
  font-weight-heading:            "{primitives.font-weight.bold}"
  line-height-reading:            "{primitives.line-height.normal}"
  line-height-heading:            "{primitives.line-height.tight}"

  # SPACING
  space-inset-sm:                 "{primitives.space.100}"
  space-inset-md:                 "{primitives.space.200}"
  space-inset-lg:                 "{primitives.space.300}"
  space-stack-sm:                 "{primitives.space.100}"
  space-stack-md:                 "{primitives.space.200}"
  space-stack-lg:                 "{primitives.space.400}"
  space-inline-sm:                "{primitives.space.50}"
  space-inline-md:                "{primitives.space.100}"

  # SIZING
  size-icon-sm:                   "1rem"
  size-icon-md:                   "1.5rem"
  size-control-height-sm:         "2rem"
  size-control-height-md:         "2.5rem"
  size-control-height-lg:         "3rem"

  # BORDER RADIUS
  radius-interactive:             "{primitives.radius.md}"
  radius-card:                    "{primitives.radius.lg}"
  radius-overlay:                 "{primitives.radius.lg}"
  radius-badge:                   "{primitives.radius.full}"

  # BORDER WIDTH
  border-width-default:           "{primitives.border-width.thin}"
  border-width-focus:             "{primitives.border-width.medium}"

  # ELEVATION
  elevation-card:                 "{primitives.shadow.sm}"
  elevation-dropdown:             "{primitives.shadow.md}"
  elevation-modal:                "{primitives.shadow.xl}"

  # Z-INDEX
  z-index-base:                   0
  z-index-raised:                 100
  z-index-dropdown:               200
  z-index-sticky:                 300
  z-index-overlay:                400
  z-index-modal:                  500
  z-index-toast:                  600
  z-index-tooltip:                700

  # MOTION
  duration-instant:               "{primitives.duration.50}"
  duration-quick:                 "{primitives.duration.100}"
  duration-moderate:              "{primitives.duration.200}"
  duration-deliberate:            "{primitives.duration.300}"
  duration-modal-entrance:        "{primitives.duration.300}"
  duration-tooltip-enter:         "{primitives.duration.100}"
  duration-skeleton-pulse:        "{primitives.duration.500}"
  easing-interactive:             "{primitives.easing.ease-out}"
  easing-entrance:                "{primitives.easing.ease-out}"
  easing-exit:                    "{primitives.easing.ease-in}"


# ─────────────────────────────────────────────────────────
# TIER 3 — COMPONENT TOKENS (example: Button only)
# Named by component + role. Points at semantics, not
# primitives. Sparse by design — only where needed.
# ─────────────────────────────────────────────────────────

components:
  button:
    background-primary:           "{semantic.color-interactive-fill}"
    background-primary-hover:     "{semantic.color-interactive-fill-hover}"
    background-primary-disabled:  "{semantic.color-interactive-fill-disabled}"
    text-primary:                 "{semantic.color-text-inverse}"
    border-radius:                "{semantic.radius-interactive}"
    height-md:                    "{semantic.size-control-height-md}"
    padding-inline:               "{semantic.space-inset-md}"
```

---

### Written alias rule (copy this into your contribution guide)

```markdown
## The Alias Rule

A new semantic token earns its place only if the indirection buys at least
one of the following:

1. **Theming** — the value is expected to differ across themes or modes
   (light/dark, brand A/brand B, density comfortable/compact).

2. **Reuse** — multiple unrelated components share this role and would
   otherwise reference the same primitive in parallel, creating a change
   amplification problem.

3. **Clarity** — the role name communicates intent that the primitive value
   cannot. `color-text-danger` says more than `red-600` in a component
   consuming it.

If none of these conditions apply, do not add a semantic alias. A 1:1
rename of a primitive ("color-background-white" → white-0, unchanged
across all modes) is noise, not a token.

Components MUST reference semantic tokens, not primitives directly.
Component tokens are opt-in and require explicit justification in the PR.
```

---

## Pitfalls

**Pitfall 1: Semantic tokens that are just renamed primitives**

The tell: you have `color-background-white` that maps to `white-100` in every theme, every mode, with no variation ever planned. The name changed but the indirection bought nothing.

Fix: Delete it and have components reference the primitive directly, or generalize the alias to a role that could actually vary: `color-background-page` — which *could* become a very dark gray in dark mode. The role name reveals intent; the value-name disguises it.

**Pitfall 2: Missing categories — forgetting motion and z-index**

The tell: Your token file has forty-seven color semantics and zero motion or z-index entries. Engineers are writing `transition: opacity 200ms ease-out` and `z-index: 9999` directly in component files.

Fix: Add `duration-*` and `easing-*` semantic tokens up front, even if the first system is light-mode only. Add named z-index layers. These are cheap to add early and very expensive to retrofit into a mature codebase.

**Pitfall 3: Over-aliasing — a semantic token for every primitive**

The tell: Your semantic file has 400 entries and more than half of them are never shared across components. `color-icon-chevron-right-in-navigation-header-hover` is not a semantic token; it is a component token at best.

Fix: Apply the alias rule ruthlessly. A semantic token is a *shared, role-named* concept. If only one component uses it and the name encodes that component's identity, move it to the component token tier or eliminate it.

**Pitfall 4: Component tokens for everything**

The tell: Every component has its own tier-3 token file. `card-background`, `card-text-primary`, `card-border-radius` — all pointing at semantics, all with no theming differentiation from the semantic layer. You have doubled the token count with no benefit.

Fix: Default to having components consume semantics directly. Add component tokens only when a consuming team needs to override a specific component's styling independently of the global semantic palette — typically in white-label or partner-customization contexts.

**Pitfall 5: Circular or ambiguous role names**

The tell: You have both `color-text-default` and `color-text-primary` and nobody can agree which to use for body text. Or you have `color-background-1` and `color-background-2` because the original author didn't commit to named roles.

Fix: Define your role vocabulary in writing before creating tokens. Establish clear definitions: `primary` = highest hierarchy/contrast, `secondary` = supporting, `tertiary` = decorative or low-emphasis. Enforce these definitions in review. Ambiguous names cause just as much drift as hardcoded values.

**Pitfall 6: Treating the three-tier architecture as a rule rather than a tool**

The tell: Your system is one product, one brand, one mode, and you're building a full three-tier architecture with 60 component tokens on week two, because "that's how design systems are done."

Fix: Start minimal. Build the primitive tier completely. Add semantic aliasing for color immediately, because dark mode or brand variance is almost always coming. Add semantic aliasing for other categories when the theming need materializes. Add component tokens only when a specific partner-customization need arises. Let the architecture grow in response to actual requirements, not anticipated ones.

---

## Terms used

- **Design token** — a named design decision stored as platform-agnostic data instead of a hardcoded value, so one source feeds every platform.

- **Primitive token (global token)** — the raw, value-named tier of tokens (`blue-500`, `space-200`): a flat, exhaustive palette of colors, type, spacing, radii, elevation, and motion.

- **Semantic token (alias token)** — a token named for its role (`color-background-danger`) that points at a primitive, forming the seam along which theming happens.

- **Component token** — the optional third tier, scoped to a specific component, that points at semantic tokens and exists for fine-grained partner or product-team customization.

- **Three-tier token architecture** — the structure primitive → semantic → component that separates raw values, role-based meaning, and component-scoped overrides.

- **Aliasing** — pointing one token at another (semantic at primitive) so re-skinning means rebinding aliases rather than editing component code.

- **Token transformation** — converting one structured token source into per-platform outputs (CSS custom properties, iOS, Android, JSON).

- **Color ramp** — a graduated scale of a hue (e.g. `blue-100` through `blue-900`) used as primitive color values.

- **Type scale** — the set of font sizes (and related line-heights and weights) defined as tokens.

- **Spacing scale** — the set of spacing increments defined as tokens, often numeric or t-shirt sized.

- **Elevation** — the visual depth of a surface, expressed through shadow tokens.

- **Motion tokens** — duration and easing values that standardize animation across the system and can encode reduced-motion behavior.

- **Drift** — the slow divergence between design intent and shipped code, or between two teams solving the same problem differently; semantic naming reduces drift by making intent legible.

- **Reduced motion** — the user preference to minimize animation, respected through motion tokens that can resolve to zero duration when the preference is active.

---

## Going deeper

**Read:** The design token specification work happening in the W3C Design Tokens Community Group (search the public GitHub) describes a formal format for expressing tokens, aliases, and composite types — understanding the direction of standardization is worth an hour.

**Practice:** Take an existing stylesheet in your codebase (pick something mid-sized: a card or a form field) and trace every raw value back to either a primitive or a hardcoded literal. Categorize each one by role. Write the semantic alias for each. Count how many of them collapse into shared semantic tokens versus needing unique ones. The ratio will tell you how much aliasing your codebase is missing.

**Practice:** Write your alias rule in a single paragraph and show it to a colleague who works on the system. Ask them to apply it to five proposed token additions. Where they disagree with your judgments, you've found an ambiguity in the rule — refine it until the rule produces consistent decisions without a conversation.

**Bridge to Rung 4 — Theming and Modes:** You have now built the seam. Rung 4 uses it. A theme is nothing more than a second (or third, or twentieth) set of semantic alias bindings that points the same semantic token names at different primitives. A mode — dark, high-contrast, compact — is a variant within a theme. The next lesson covers how to structure those alternate bindings, the runtime-versus-build-time delivery tradeoff, and the flash-of-wrong-theme problem that appears in server-rendered applications when the token bindings arrive a frame too late.
