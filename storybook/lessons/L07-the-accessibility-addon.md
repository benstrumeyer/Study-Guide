# The accessibility addon
> Running axe-core inside stories to find, scope, and prove a11y failures — including the states nobody manually navigates to.

**Tier:** Intermediate  |  **Lesson handle:** a11y-addon

## Intuition

Think about how most teams actually check accessibility today: someone opens the app, tabs through the visible screen, maybe runs a browser extension once before a big release, and calls it done. That catches the happy path. It does not catch the disabled button that has no accessible name, the modal that traps nothing when you open it, or the validation error that flashes on screen but is invisible to a screen reader because it isn't wired to the input it describes. Nobody manually navigates to "the form after I submit it with bad data" during a casual pass. They navigate to the form as it loads.

Storybook already isolates every state of every component as its own addressable story — the empty state, the error state, the loading state, the disabled state. That isolation is exactly the lever you need for accessibility testing, because axe-core (the audit engine most a11y tooling is built on) doesn't care whether a DOM tree came from a "real" page or a story canvas. It just scans whatever's there and reports violations against WCAG-derived rules. If your story *is* the error state, axe scans the error state. You get a violation for the un-labeled error message the moment you write the story that renders it — not months later when a user files a support ticket.

This is the promise of `@storybook/addon-a11y`: turn every story you already wrote into a checkpoint, and make the invisible states — the ones only your code renders and no human casually clicks through to — enforceable rather than aspirational.

## What's actually happening

**It's a separate install.** Despite Storybook 9/10 folding a long list of former "essentials" addons into core (actions, controls, viewport, backgrounds, and others), `@storybook/addon-a11y` was **not** one of them. It remains its own package, versioned in lockstep with the rest of Storybook at **10.5.5**. If you scaffold a fresh project and don't see a11y results, this is almost always why — nobody ran the install.

```bash
npm install --save-dev @storybook/addon-a11y
```

Then register it like any other addon, in `.storybook/main.ts`:

```ts
// .storybook/main.ts
import type { StorybookConfig } from '@storybook/angular';

const config: StorybookConfig = {
  stories: ['../src/**/*.stories.@(ts|tsx)'],
  addons: [
    '@storybook/addon-a11y',
    // ...your other addons
  ],
  framework: { name: '@storybook/angular', options: {} },
};

export default config;
```

Once it's wired in, every story gets a new "Accessibility" panel next to Controls and Actions. Open a story, open that panel, and axe-core runs against the rendered canvas automatically.

**Reading the violations panel — don't stop at the headline.** The panel groups results into roughly three buckets: violations, passes, and incomplete (things axe couldn't fully determine). The bucket that matters is violations, and each one carries three pieces of information you need to actually act on it:

1. **The rule ID** — a stable axe-core identifier like `button-name`, `color-contrast`, `label`, or `aria-hidden-focus`. This is the thing you google, the thing you put in a ticket title, and the thing you use to check whether a rule should ever be suppressed project-wide.
2. **The impact level** — axe classifies violations as `minor`, `moderate`, `serious`, or `critical`. This is your triage signal. A `critical` `button-name` violation on a submit button blocks a screen reader user from completing the core task. A `minor` violation is worth a ticket, not a blocked PR.
3. **The offending node** — axe gives you the actual DOM node (often as a CSS selector or serialized HTML snippet) that failed the rule. This is what turns "accessibility is bad somewhere in this component" into "line 34 of `chip.component.html`, the `<button>` that never got an `aria-label` when `icon-only` is true."

The workflow that actually improves code is: read the rule ID, note the impact, then **map the offending node back to the template** that produced it. If the panel says `button-name` failed on `<button class="chip-remove">`, you go to the component's template, find that button, and ask why it has no text content and no `aria-label`/`aria-labelledby`. The fix is almost always small once you've located it — the addon's job is locating it, not guessing the fix for you.

**The v9 API changes — know these exactly, because old blog posts and Stack Overflow answers will mislead you.** Storybook 9 changed the shape of the `a11y` parameter in a way that breaks copy-pasted config from older tutorials:

- The **`manual` parameter was removed**. In older versions you could set `parameters.a11y.manual = true` on a story to stop it from auto-running in the panel and instead run only via the test runner. That flag is gone.
- The **`element` parameter was replaced by `context`**, which is axe-core's own **Context API** shape — the same object axe's `run()` function accepts natively for scoping. If you previously wrote `parameters.a11y.element = '#my-subtree'`, that key no longer does anything; you write `parameters.a11y.context` instead (shown below).
- A new **`globals.a11y.manual`** was added. This moves the "don't auto-run" switch from a per-story `parameters` flag to Storybook's **globals** system — the same mechanism that drives things like theme or viewport switching across a whole session. Practically: you can now flip a global toolbar/UI control to pause automatic a11y runs across the board (useful when you're mid-refactor and don't want a wall of red), rather than annotating individual stories.

If you see `parameters.a11y.manual` or `parameters.a11y.element` in something you're reading, it's stale v8-and-earlier documentation. On 10.5.5, the current shapes are `parameters.a11y.context` and `globals.a11y.manual`.

**Scoping a scan with `context`.** By default, axe scans the whole rendered story canvas. That's usually right — you want to know about everything your component put on screen. But sometimes the canvas legitimately contains more than "the component under test": a wrapping decorator that adds page chrome, a third-party widget you don't own, or a large composite story that intentionally renders several unrelated things side by side for a documentation page. Scanning all of that either drowns your real violations in noise or reports on code you can't fix.

That's what `context` is for — it's axe-core's own Context API, so it accepts the same shapes axe itself does: a CSS selector, an element, or an include/exclude object.

```ts
export const WithThirdPartyWidget: Story = {
  parameters: {
    a11y: {
      // Only scan the component's own subtree, not the decorator chrome around it
      context: '#widget-under-test',
    },
  },
};
```

or, to include one region and explicitly exclude another:

```ts
parameters: {
  a11y: {
    context: {
      include: ['.card'],
      exclude: ['.card .third-party-embed'],
    },
  },
},
```

The judgment call is: scope down when the extra DOM in the canvas is *not yours to fix* or is *not part of what the story is demonstrating*. Don't scope down just because a violation is inconvenient — that's the failure mode covered next.

**The isolation false-positive class — the single most important judgment skill in this lesson.** A story renders a component in isolation, by design. That's the whole value of Storybook. But it means a story frequently lacks things a real page provides "for free": a `<html lang="en">` on the document, a single `<h1>` establishing the top of the heading hierarchy, a `<main>` landmark, surrounding nav landmarks that make an `<h3>` inside the story make sense as a heading level three rather than an orphan.

So when the panel reports something like "heading levels should only increase by one" or "document should have one main landmark," you have to ask a real question before doing anything: **is this a genuine defect in the component, or is it purely an artifact of the story rendering the component with no page around it?**

- If a `<Card>` component's internal heading is an `<h3>` because the design system always nests cards two levels under a page's `<h1>`, and the *story* renders the card alone, axe will flag the heading jump from nothing to `<h3>`. That's a false positive created by isolation, not a component bug. Options: add a decorator that wraps the story in a minimal representative structure (a fake `<h1>`+`<h2>` shell), or accept the violation for that one rule on that one story with a documented reason.
- If a `<Modal>` component genuinely never moves focus into itself and never returns focus to the trigger on close, that is not a story artifact — that's a real defect a screen reader or keyboard user will hit in production, and the story is doing its job by exposing it in an environment with no other page furniture to hide it.

The undisciplined shortcut is to blanket-disable whichever rule is complaining — page in `parameters.a11y.config.rules` with `{ id: 'landmark-one-main', enabled: false }` at the project level and never think about it again. That silences real defects in every other story alongside the false positives you meant to suppress. The disciplined version is per-story, per-rule, and documented:

```ts
export const CardAlone: Story = {
  parameters: {
    a11y: {
      config: {
        rules: [
          {
            // This story renders the card with no page <h1>/<h2> above it.
            // The h3 is correct in real usage; this is an isolation artifact, not a defect.
            id: 'heading-order',
            selector: '*',
            enabled: false,
          },
        ],
      },
    },
  },
};
```

> **Common misconception:** "A red violation in the a11y panel means the component is broken." Not always — it might mean the *story* is missing page-level context the component assumes exists. The skill isn't reacting to red; it's telling the two situations apart and only suppressing the one that's genuinely not the component's fault.

**Authoring stories whose entire purpose is to expose a failure.** Once you accept that isolation is a feature, the natural next move is to deliberately write stories for the states most likely to hide accessibility bugs — states a manual click-through almost never reaches:

```ts
export const ErrorNotAnnounced: Story = {
  args: {
    hasError: true,
    errorMessage: 'Email is required',
  },
  // This story exists to prove the error text is (or isn't) wired to the input
  // via aria-describedby. Check the a11y panel for the "aria-input-field-name"
  // / label-related rule after this renders.
};

export const ModalNoFocusTrap: Story = {
  args: { open: true },
  // Exposes whether focus moves into the dialog on open.
};

export const DisabledIconOnlyButton: Story = {
  args: { icon: 'trash', disabled: true, label: undefined },
  // No visible text, no aria-label passed — exposes button-name violations.
};
```

Each of these stories is a deliberate trap, not an accident. You write `DisabledIconOnlyButton` specifically because "disabled + icon-only + no label" is a combination someone will eventually ship. Then you fix the component (add a required `aria-label` prop, wire the error message's `id` into the input's `aria-describedby`, move focus on modal open) and **re-run the exact same story** to prove the violation is gone — the story doesn't change, only the component under it does. That before/after on one fixed story is the actual proof artifact; it's stronger than a general "we ran axe and it's green" claim because it shows the specific failure class being closed.

```mermaid
flowchart LR
    A[Write story for a failure state] --> B[axe-core scans the canvas]
    B --> C{Violation reported?}
    C -- yes, isolation artifact --> D[Scope with context or disable rule, documented]
    C -- yes, real component bug --> E[Fix component source]
    E --> F[Re-run same story]
    F --> C
    C -- no --> G[Story now proves the fix]
```
*A violation is either an isolation artifact to scope away, or a real bug to fix and re-prove on the same story.*

**Honest limits — say this out loud to your team, don't let the panel imply more than it delivers.** Axe-core is a static-and-structural checker. It's excellent at catching missing labels, bad contrast ratios, incorrect ARIA usage, and structural landmark/heading problems. It cannot tell you:

- Whether keyboard **tab order** is sane and every interactive element is actually reachable and operable via keyboard alone — that requires you or the test runner to actually traverse the component with a keyboard.
- Whether a screen reader **announces** state changes in a sensible, non-confusing order — axe can tell you an ARIA live region exists or that markup is valid, not whether the resulting spoken experience makes sense to a real screen reader user.
- Whether visual **focus indicators** are perceivable enough in practice, or whether motion/animation causes real discomfort.
- General **usability** for assistive technology users — axe is a floor, not a substitute for testing with real screen readers (VoiceOver, NVDA, JAWS) and real keyboard-only navigation.

Treat a green a11y panel as "no known structural violations," not "accessible." It buys you the automatable slice of accessibility bugs; the rest still needs a deliberate manual keyboard pass and at least one screen-reader pass before you call a component accessible.

**Connecting forward.** This addon running locally in the panel is the same axe-core engine that Chromatic's **UI Tests** run in CI once you've wired Storybook into that pipeline — UI Tests cover exactly three things: visual regressions, interaction (play function) results, and accessibility violations, all compared against approved baselines on every build. What you're learning here — reading a violation down to rule/impact/node, scoping with `context`, and telling isolation artifacts apart from real bugs — is the exact judgment you'll need when the same failures show up as a CI status check instead of a local panel.

## The workflow (copy this)

1. Install the addon explicitly — it is not bundled:
   ```bash
   npm install --save-dev @storybook/addon-a11y
   ```
2. Register it in `.storybook/main.ts`'s `addons` array.
3. Open any story, click the **Accessibility** panel, and read the **violations** tab.
4. For each violation, note: rule ID, impact level, offending node/selector.
5. Map the offending node back to the component's template/source.
6. Ask: is this violation caused by the *story's* lack of page structure (isolation artifact), or is it owned by the *component*?
   - Isolation artifact → scope with `parameters.a11y.context`, or disable the specific rule for that specific story with a comment explaining why.
   - Component bug → fix the source.
7. If you fixed the source, re-run the same story and confirm the violation is gone from the panel.
8. For the failure states nobody clicks through to manually (disabled+no-label, error-not-announced, modal-no-focus), write a dedicated story per state so the scan runs on it automatically, forever, without anyone remembering to check it by hand.
9. Never let axe be the only check — schedule a manual keyboard traversal and a screen-reader pass for anything the panel can't evaluate.

## Produce the artifact

Take one component you already have stories for (or write a small one) and produce these concrete files:

```ts
// button.stories.ts
import type { Meta, StoryObj } from '@storybook/angular';
import { ButtonComponent } from './button.component';

const meta: Meta<ButtonComponent> = {
  component: ButtonComponent,
};
export default meta;
type Story = StoryObj<ButtonComponent>;

// 1. A deliberate failure-state story
export const IconOnlyDisabledNoLabel: Story = {
  args: {
    icon: 'trash',
    disabled: true,
    label: undefined,
  },
};

// 2. The fixed version, same shape, to diff against in the panel
export const IconOnlyDisabledWithLabel: Story = {
  args: {
    icon: 'trash',
    disabled: true,
    label: 'Delete item',
  },
};

// 3. A scoped scan example, with the reasoning documented inline
export const InsideThirdPartyWrapper: Story = {
  decorators: [
    (story) => ({
      template: `<div class="vendor-chrome"><div id="under-test">${story().template}</div></div>`,
    }),
  ],
  parameters: {
    a11y: {
      // vendor-chrome is not ours to fix; scan only our subtree
      context: '#under-test',
    },
  },
};
```

Run Storybook, open all three stories, and confirm in the panel: (1) shows a `button-name` violation at `serious` or `critical` impact, (2) shows zero violations for that rule, (3) shows the scan is scoped and not reporting on `.vendor-chrome`. That side-by-side is the artifact — screenshot or note the before/after violation count for the pair in (1)/(2) as your proof of fix.

## Pitfalls

- **Installing nothing and wondering why there's no panel.** `@storybook/addon-a11y` is not part of core or essentials in 9.x/10.x — it must be installed and added to `addons` explicitly.
- **Copying `parameters.a11y.manual` or `.element` from old tutorials.** Both were removed/replaced in v9. Use `globals.a11y.manual` to pause auto-running, and `parameters.a11y.context` (axe's Context API shape) to scope a scan.
- **Blanket-disabling a rule project-wide** because one story's isolation artifact tripped it. That silences the same rule everywhere, including on stories where it's a real bug. Disable per-story, per-rule, with a one-line comment saying why.
- **Treating a green panel as "fully accessible."** Axe cannot evaluate real keyboard traversal quality or how a screen reader actually announces things. It's a floor, not a certification.
- **Never writing failure-state stories.** If every story you author is the happy path, the addon only ever tells you the happy path is fine — which nobody doubted. The value is in stories built specifically to expose the disabled/error/modal-without-focus states.
- **Scoping down `context` reflexively to make a violation disappear**, rather than asking first whether the extra DOM in scope is legitimately not yours to fix. Scoping should shrink noise, not hide real defects.

## Terms used

- **axe-core** — the open-source accessibility rules engine that scans rendered DOM and reports WCAG-mapped violations; it's the engine under `@storybook/addon-a11y` and under Chromatic's accessibility checks.
- **Violation / impact / node** — the three parts of an axe result: which rule failed, how severe (`minor`/`moderate`/`serious`/`critical`), and which specific DOM element failed it.
- **Context API** — axe-core's own mechanism for scoping a scan to part of the page, via a selector or an include/exclude object; Storybook's `parameters.a11y.context` passes directly into it.
- **Isolation artifact** — a violation that exists only because a story renders a component alone, without the page-level structure (landmarks, heading hierarchy, `lang`) that would normally surround it in production.
- **Landmark** — an ARIA/HTML region role (`main`, `nav`, `banner`, etc.) that lets assistive tech users jump directly to a page section instead of reading linearly.
- **Focus management** — deliberately moving keyboard focus (e.g., into a modal on open, back to the trigger on close) so keyboard/screen-reader users aren't stranded.

## Going deeper

- [decorators, parameters, and global context](./L05-decorators-parameters-and-globals.md) — the mechanism (`parameters`, `globals`) that `a11y.context` and `globals.a11y.manual` build on.
- [play functions, interaction tests, and the test runner](./L08-play-functions-and-interaction-tests.md) — the sibling automated check that, alongside this one, feeds Chromatic's UI Tests.
- [running Storybook as a governed product](./L10-storybook-as-a-governed-product.md) — where a11y checks stop being a local panel and become an enforced CI gate.
- [the accessibility guide](../../accessibility/_index.md) — the deeper, addon-independent treatment of accessibility principles this lesson assumes.

## Check yourself

<details>
<summary>Try to answer before expanding</summary>

1. Why isn't the accessibility addon just always present in a fresh Storybook install?
2. A story reports a `heading-order` violation. What question do you ask before deciding whether to suppress it?
3. What changed about the `manual` and `element` a11y parameters in Storybook 9, and where did their replacements land?
4. When is scoping a scan with `context` the right call, and when is it a red flag that you're hiding a real bug?
5. Name two things axe-core cannot tell you, even with a fully green violations panel.
6. Why write a story like `DisabledIconOnlyButton` on purpose, instead of only writing stories for valid, expected usage?

</details>

## TL;DR

`@storybook/addon-a11y` is a separate install (10.5.5) that runs axe-core against every story's rendered canvas. Read violations down to rule ID, impact, and offending node, then trace the node back to source. In v9+, `manual` and `element` were replaced by `globals.a11y.manual` and `parameters.a11y.context` (axe's own Context API) — use `context` to scope a scan to a subtree when the rest of the canvas isn't yours to fix. The hardest skill is telling isolation false positives (missing page-level landmarks/headings the story never had) apart from real component defects, and handling each deliberately instead of disabling rules wholesale. Write stories whose entire purpose is exposing failure states — unlabeled disabled controls, unassociated error messages, unmanaged modal focus — then re-run them after a fix as your proof. Axe can't catch everything: keyboard traversal and screen-reader experience still need manual passes. This same engine, running the same checks, is one of the three pillars (visual, interaction, accessibility) of Chromatic's UI Tests once this moves into CI.
