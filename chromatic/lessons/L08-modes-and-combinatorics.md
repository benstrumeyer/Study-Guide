# Modes, themes, viewports, locales
> Snapshot one story under many global configurations, and design the matrix deliberately instead of letting it multiply.

**Tier:** advanced  |  **Lesson handle:** modes-and-combinatorics

## Intuition

Picture a single story — say `Button.Primary` — as a photograph subject. Up to now, in this guide, you've been taking one photo of it: whatever the default lighting, whatever the default backdrop, whatever the default lens the camera happens to have loaded. That's a single snapshot per story per browser per viewport, and it's been enough to catch pixel regressions.

But real products don't render under one configuration. They render in dark mode and light mode. They render at 375px and at 1440px. They render in English and in German (where the same label is 40% longer and might wrap). A component that looks perfect in light-desktop-English can silently break in dark-mobile-German — wrong contrast ratio, overflowing text, a layout that only holds together at one breakpoint. Assertion-based tests don't catch this because nothing *threw an error*; the button still rendered, it just rendered ugly or unreadable. This is exactly the category of bug this whole guide exists for (see [L01](./L01-the-gap-assertions-cannot-see.md)), just multiplied across a grid of configurations instead of caught at a single one.

**Modes** are Chromatic's answer: take the same photograph, but shoot it multiple times, once per configuration, and diff each configuration against its own history independently. Not a new camera — the same camera, the same story — just more film.

## What's actually happening

Here's the thing to internalize first, because it's the fact most likely to be garbled in secondhand explanations: **modes are not a Chromatic-only concept bolted onto Storybook from outside.** They are built entirely on two things Storybook already has:

1. **Globals** — Storybook's mechanism for values that apply across all stories (or are overridden per-story), exposed as toolbar controls in the Storybook UI. Story globals give you per-story theme/viewport/locale context.
2. **Decorators that read those globals** — a wrapper component that looks at the current global value (`theme`, `locale`, `viewport`, whatever you've named it) and renders the story inside the right provider, wrapper div, or CSS class.

This is the *exact same mechanism* that `@storybook/addon-themes` uses to give you a theme-switcher toolbar button, and that i18n addons use to give you a locale-switcher. Chromatic doesn't invent a parallel rendering pipeline — it just says "instead of rendering this story once with whatever the globals happen to default to, render it once per named combination of global values I give you, and treat each rendering as its own thing to track."

That last clause — "treat each rendering as its own thing to track" — is the part that's actually new, and it's where the interesting design questions live.

```mermaid
flowchart LR
    A[Story: Button.Primary] --> B{Storybook globals}
    B -->|theme=dark, viewport=large| C[Decorator renders<br/>dark-theme wrapper]
    B -->|theme=light, viewport=small| D[Decorator renders<br/>light-theme wrapper]
    C --> E[Chromatic snapshot:<br/>'dark desktop']
    D --> F[Chromatic snapshot:<br/>'light mobile']
    E --> G[Independent baseline<br/>+ independent approval]
    F --> H[Independent baseline<br/>+ independent approval]
```
*One story, two globals-driven renders, two separately-tracked snapshots.*

> **Common misconception:** "Modes are a Chromatic feature that themes my components." No — Chromatic doesn't theme anything. Your decorator (built on `@storybook/addon-themes` or your own custom decorator reading globals) does the theming. Chromatic's contribution is purely the *matrix bookkeeping*: naming each combination, rendering it, and tracking its baseline separately. If your decorator doesn't actually respond to the `theme` global, setting a Chromatic mode for `theme: 'dark'` will just re-render the same light-mode pixels twice and tell you nothing.

## The workflow (copy this)

### 1. Define the modes in one place

The convention is a dedicated `.storybook/modes.ts` file exporting a single `allModes` object, marked `as const` so the values stay literal types instead of widening to `string`:

```ts
// .storybook/modes.ts
export const allModes = {
  'dark desktop': { theme: 'dark', viewport: 'large' },
  'light mobile': { theme: 'light', viewport: 'small' },
} as const;
```

Each key is the **mode name** — a human-readable label that shows up in the Chromatic UI as its own tracked "column" for every story it's applied to. Each value is a bag of global names to global values. The names (`theme`, `viewport`) have to correspond to globals your `preview.ts` actually declares via `globalTypes`, and that your decorators actually read — Chromatic doesn't validate that a global does anything, it just sets it before rendering.

### 2. Apply modes at the level that matches their scope

You attach modes via `parameters.chromatic.modes`, and — this is the part worth slowing down for — you can attach them at **three different levels**, and Storybook's normal parameter-inheritance rules apply.

**Project level**, in `.storybook/preview.ts` — applies to every story in the whole Storybook:

```ts
// .storybook/preview.ts
import { allModes } from './modes';

export default {
  parameters: {
    chromatic: {
      modes: {
        'light desktop': allModes['light mobile'], // pick whichever subset makes sense as the default
      },
    },
  },
};
```

**Component level**, in a story file's `meta` — applies to every story in that file:

```ts
// Button.stories.ts
import { allModes } from '../.storybook/modes';

export default {
  component: Button,
  parameters: {
    chromatic: {
      modes: {
        'dark desktop': allModes['dark desktop'],
        'light mobile': allModes['light mobile'],
      },
    },
  },
};
```

**Story level** — applies to just that one story:

```ts
export const Danger: Story = {
  parameters: {
    chromatic: {
      modes: {
        'high contrast': { theme: 'high-contrast' },
      },
    },
  },
};
```

### 3. Understand that modes stack, they don't override

If you've used Storybook parameters generally, your instinct is probably "story parameters override component parameters override project parameters — last one wins." **Modes break that pattern on purpose.** Modes at different levels **merge into a combined set**, they don't replace each other.

Worked example — walk the inheritance for the `Danger` story above, assuming the project- and component-level configs shown earlier:

| Level | Modes contributed |
|---|---|
| Project (`preview.ts`) | `light desktop` |
| Component (`Button.stories.ts` meta) | `dark desktop`, `light mobile` |
| Story (`Danger`) | `high contrast` |
| **Effective set for `Danger`** | `light desktop` + `dark desktop` + `light mobile` + `high contrast` = **4 modes** |

Every other story in that same file that doesn't add its own story-level modes still gets 3 (project + component), not just its own. If two levels happen to define a mode with the **same name**, the more specific level's *value* wins for that name — but the *set of names* is still the union across all three levels. Nothing you configure at the story level silently drops what the component or project level configured; you're always adding, never replacing, unless you reuse an identical mode name.

### 4. Name modes like you'd name a database primary key

Here's the fact that turns "modes" from a convenience feature into something you have to be careful with: **each mode has its own independent baseline and its own independent approval, keyed on the mode name alone.**

That means Chromatic doesn't think of `'dark desktop'` as "the dark-desktop rendering of whatever story this is attached to, whose history I derive by re-deriving the config." It thinks of it as: a mode literally named `'dark desktop'`, with a chain of accepted snapshots under that name. If you go back to `modes.ts` next sprint and rename it to `'dark large'` because that reads better —

```ts
export const allModes = {
  'dark large': { theme: 'dark', viewport: 'large' }, // renamed from 'dark desktop'
  ...
};
```

— Chromatic has no idea `'dark large'` is "the same thing, just renamed." As far as baseline tracking is concerned, `'dark desktop'` had an approved history and now has none of its stories exercising it anymore (it just vanishes from future builds), and `'dark large'` is a **brand-new mode with no baseline at all** — meaning the very first build after the rename will show every single story under that mode as a fresh, first-time "new snapshot," not a diff. If your CI gate treats new-snapshot count as noise-worthy or requires someone to click through approvals, a rename can generate a wall of "changes" that are actually just baseline reset, and a reviewer skimming through them fast enough could accidentally rubber-stamp an actual regression sitting in the middle of that stack.

Treat mode names as **stable identifiers**, the same discipline you'd apply to a URL slug or a database primary key. If you must rename for clarity, do it deliberately, and expect (and warn your team about) an approval pass to re-baseline the renamed mode.

### 5. Do the arithmetic

Modes multiply the snapshot count for every story they're attached to, and this connects directly to the budget conversation from [L06](./L06-turbosnap-and-the-snapshot-budget.md). The formula is:

```
snapshots for one story  =  1 (the render)
                          ×  number of active modes on that story
                          ×  number of browsers Chromatic captures in
```

And project-wide:

```
total snapshots per build  =  Σ over all stories of (modes on that story × browsers)
```

Concretely: say you have 200 stories, you've attached a 4-mode set (`dark desktop`, `dark mobile`, `light desktop`, `light mobile`) at the *project* level so it silently applies everywhere, and Chromatic is capturing in 1 browser. That's not 200 snapshots per build — it's:

```
200 stories × 4 modes × 1 browser = 800 snapshots per build
```

Add a locale axis — English, German, Japanese — as a *fifth* dimension crossed with the other four, and you've quadrupled again before you've touched a second browser:

```
200 stories × 4 modes × 3 locales × 1 browser = 2,400 snapshots per build
```

This is the arithmetic that quietly blows through a TurboSnap-optimized budget. TurboSnap (L06) narrows *which stories* get captured on a given commit; modes multiply *how many snapshots each surviving story produces*. The two interact multiplicatively, not independently — a commit that TurboSnap correctly narrows down to 10 changed stories is still 10 × (mode count) × (browser count) snapshots, not 10.

### 6. Design the matrix — don't let it accrete

Given that arithmetic, the wrong default is "attach the full mode set at the project level and let every story inherit all of it." That's how a 4× multiplier turns into a 12× multiplier turns into a bill nobody signed off on, one addon install and one well-meaning "let's also check locales" at a time.

The right default is a **stated decision, per component, about which cells in the matrix earn their keep**:

- **Full matrix** (all themes × all viewports × maybe locale) for the handful of components where the matrix cells are genuinely likely to diverge: a responsive nav bar, a design-token-driven `Card` or `Button` that every theme touches, a layout primitive like a grid or a modal that reflows at breakpoints.
- **One mode** (or the plain default, no `chromatic.modes` at all) for everything else — a tooltip, an icon-only button, a static footer link — where a theme swap only recolors a CSS variable and a viewport swap doesn't change the layout at all.

Write the rationale down next to the config, the same way you'd write down why a test is skipped:

```ts
// Card.stories.ts
export default {
  component: Card,
  parameters: {
    chromatic: {
      // Full matrix: Card sits on every themed surface in the product and its
      // grid layout is the thing most likely to break at 'small' viewport.
      modes: {
        'dark desktop': allModes['dark desktop'],
        'dark mobile': allModes['dark mobile'],
        'light desktop': allModes['light desktop'],
        'light mobile': allModes['light mobile'],
      },
    },
  },
};

// TooltipIcon.stories.ts
export default {
  component: TooltipIcon,
  // No chromatic.modes override — single default render is enough; the icon
  // doesn't reflow and its color token is the only thing theme touches, which
  // Card's full-matrix coverage already exercises for that same token.
};
```

That comment is the deliverable as much as the config is — six months from now, someone auditing snapshot spend needs to be able to tell "deliberate coverage decision" apart from "somebody copy-pasted the full matrix everywhere because it seemed thorough."

### 7. Remember the Storybook-side dependency

None of this works without two things living on the Storybook side, not the Chromatic side:

- **Story globals** (the per-story theme/viewport/locale context) have to actually exist and actually be read by a decorator. If nobody's wired a decorator to the `theme` global, setting `chromatic.modes` values for `theme` changes nothing about what renders — you'll pay for extra snapshots that are pixel-identical to each other.
- **`@storybook/addon-themes` remains a separate install** in current Storybook — it is not bundled the way some earlier "essentials"-era addons were. If you want the toolbar-driven theme switching and the conventional theme decorator that addon provides, you install it explicitly; don't assume a fresh Storybook scaffold gives it to you for free.

## Produce the artifact

A minimal, working three-file cut of this pattern:

```ts
// .storybook/modes.ts
export const allModes = {
  'dark desktop': { theme: 'dark', viewport: 'large' },
  'light mobile': { theme: 'light', viewport: 'small' },
} as const;
```

```ts
// .storybook/preview.ts
import type { Preview } from '@storybook/your-framework';

const preview: Preview = {
  globalTypes: {
    theme: {
      description: 'Global theme for components',
      toolbar: {
        items: [
          { value: 'light', title: 'Light' },
          { value: 'dark', title: 'Dark' },
        ],
      },
    },
  },
  initialGlobals: {
    theme: 'light',
  },
  // No project-level chromatic.modes here — this team decided coverage
  // is opted into per-component, not inherited by default.
};

export default preview;
```

```ts
// NavBar.stories.ts
import type { Meta, StoryObj } from '@storybook/your-framework';
import { allModes } from '../.storybook/modes';
import { NavBar } from './NavBar';

const meta: Meta<typeof NavBar> = {
  component: NavBar,
  parameters: {
    // Full matrix: NavBar is the one component every theme AND every
    // breakpoint visibly reflows.
    chromatic: {
      modes: {
        'dark desktop': allModes['dark desktop'],
        'light mobile': allModes['light mobile'],
      },
    },
  },
};
export default meta;

type Story = StoryObj<typeof meta>;
export const Default: Story = {};
```

Running this through `npx chromatic --project-token <token>` produces, for `NavBar.Default`, two independently-tracked snapshot rows in the Chromatic build UI — `dark desktop` and `light mobile` — each with its own history. Every other story in the project that doesn't set `chromatic.modes` renders once, under whatever `initialGlobals` says (`theme: 'light'` here), same as before this lesson.

## Pitfalls

- **Renaming a mode and expecting continuity.** Covered above, worth repeating as a pitfall in its own right: a rename is a new mode, full stop. Baselines don't follow the label.
- **Attaching the full mode set at the project level "to be safe."** This is the single fastest way to blow a snapshot budget — every story in the project inherits it, including the ones where no cell in the matrix could plausibly differ.
- **Forgetting that modes stack.** If you're debugging "why is this story generating 6 snapshots when I only configured 2 at the story level," check the component meta and the project preview — they're adding, not being overridden.
- **Setting a mode for a global your decorators don't read.** You'll get real, billed snapshots that are visually identical to your default render — paying the multiplier with none of the coverage benefit.
- **Crossing every axis by default.** Theme × viewport × locale as one combinatorial mode set for a component where, say, locale never actually changes that component's layout is spend without signal. Cross axes deliberately, per component, not as a template you paste everywhere.
- **Treating "one mode" as "no coverage."** For low-risk components, a single default render (no `chromatic.modes` at all, or one deliberately chosen mode) is a legitimate, stated decision — not a gap to be filled in later. The point of this lesson is calibration, not maximization.

## Terms used

- **Mode** — a named combination of Storybook global values that Chromatic renders and tracks as its own snapshot lineage, independent of any other mode on the same story.
- **Global (Storybook)** — a value that applies across stories (or is overridden per-story) and is typically exposed as a toolbar control; the mechanism modes are built on.
- **Story globals** — the per-story theme/viewport/locale context that lets an individual story override the ambient global values.
- **Decorator** — a wrapper Storybook renders a story inside of; in the modes context, the decorator is what actually reads a global (like `theme`) and does something visible with it (like applying a CSS class or context provider).
- **`allModes`** — the conventional name for the exported object in `.storybook/modes.ts` enumerating named mode configurations for reuse across story files.
- **Stacking / merging** — the rule that `chromatic.modes` at project, component, and story level combine into a union rather than the story level overriding the others.
- **Baseline** — the last accepted snapshot for a given story-and-mode combination; modes each carry their own, keyed on mode name.
- **`@storybook/addon-themes`** — the separate-install Storybook addon conventionally used to provide the theme-switching decorator and toolbar item that modes rely on for a `theme` global.

## Going deeper

- [L06 — TurboSnap and the snapshot budget](./L06-turbosnap-and-the-snapshot-budget.md) — the budget math this lesson's multiplier feeds into.
- [L03 — Accept, deny, and the anatomy of a diff](./L03-accept-deny-and-the-diff.md) — what accepting/denying looks like when you're doing it per-mode, not just per-story.
- [L07 — Killing flake at the story level](./L07-killing-flake.md) — relevant once a mode's decorator introduces its own source of nondeterminism (e.g. a theme transition animation).
- [design-systems guide](../../design-systems/_index.md) — for the token-and-theme architecture decisions that determine which components actually need full-matrix mode coverage.

## Check yourself

<details>
<summary>Try to answer before expanding.</summary>

1. What two pre-existing Storybook mechanisms are modes built on top of? Why does that matter when a mode "does nothing"?
2. You configure `chromatic.modes` with 2 entries in `preview.ts`, 2 more (one same-named, one new) in a component's `meta`, and 1 more at a single story. How many effective modes does that one story get, and which value wins for the name that appears at both levels?
3. Why does renaming a mode key in `modes.ts` cause a wave of "new" snapshots instead of quiet continuity?
4. A team has 300 stories, wants a 3-theme × 2-viewport matrix applied everywhere, capturing in 2 browsers. What's the per-build snapshot count, and what's the one config decision most likely to bring that number down without losing real coverage?
5. Give one concrete example of a component that deserves the full matrix and one that doesn't, and state the rationale for each.

</details>

## TL;DR

Modes let a single story be snapshotted under several named global configurations (theme, viewport, locale, etc.), built on ordinary Storybook globals plus decorators — not a separate rendering system. Define them once in `.storybook/modes.ts` as `allModes`, apply via `parameters.chromatic.modes` at project, component, and/or story level, and remember those levels **stack** into a union rather than overriding each other. Each mode carries its own baseline and approval keyed on its name alone, so renaming a mode orphans history and forces a re-baseline. Every mode you activate multiplies that story's snapshot count, and that multiplier feeds straight into the L06 snapshot budget — so the deliverable isn't "add modes," it's a stated, per-component decision about which cells in the theme × viewport × locale matrix are worth capturing, and a clear default (usually a single mode) for everything else.
