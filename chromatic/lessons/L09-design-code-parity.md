# Chromatic as design/code parity
> Once the built UI is published, versioned, and diffed on every PR, it becomes the artifact of record — and Figma-vs-shipped drift becomes a decision with a diff attached.

**Tier:** advanced  |  **Lesson handle:** design-code-parity

## Intuition

Think about how design review normally works. A designer opens Figma, looks at a frame, and says "looks good" or "the spacing's off." Then an engineer builds the thing, and somewhere between the Figma frame and the deployed component, a dozen small decisions get made that nobody reviews: what happens when the string is too long, what the button looks like with no icon, what the dropdown does when there are zero items, what the whole thing looks like in dark mode at 320px wide. The Figma frame never had opinions about any of that, because Figma frames are static and finite. The shipped component is neither.

Chromatic's whole pitch, once you strip away the CI-gate mechanics you learned in earlier lessons, comes down to one reframe: **stop reviewing the picture of the UI, start reviewing the UI.** When Chromatic builds your Storybook and publishes it, what a designer clicks into isn't a screenshot and isn't a Figma frame that an engineer eyeballed once — it's the actual compiled component, running in a real browser, with real fonts, real CSS cascade, real focus states, real event handlers. You can click the button. You can open the dropdown. You can tab through it. This is the same object that's about to ship to production, because it's literally built from the same source.

That single fact — the review artifact and the shipping artifact are the same artifact — is what makes "design/code parity" a meaningful phrase instead of a vibe. Parity isn't something you assert in a standup ("yeah it matches Figma"). It's something you can point at: here's the published story, here's the diff against last week's baseline, here's exactly which pixels moved and on which commit.

> **Common misconception:** "We have design/code parity because Chromatic passed." Chromatic passing means the render is *stable* — it matches its own baseline. It says nothing about whether that baseline ever matched the Figma file. Parity with the design system is a human judgment that happens *at* the diff, not a judgment the diff replaces.

## What's actually happening

Walk through the mechanics from earlier lessons, but now read them through a design lens instead of a QA lens.

**UI Tests** (L04) are the automated regression guard — they catch *unintentional* drift. A developer changes a shared mixin, twelve components shift by 2px, UI Tests flags all twelve, someone accepts or denies. That's necessary but it isn't design review. Nobody with design judgment needs to look at "this shadow got 1px darker because of a token change we already approved."

**UI Review** is different. It's built for *intentional* changes — the ones where a human made a deliberate call and another human needs to bless it before merge. Concretely, UI Review:

- Diffs the latest commit on the PR branch against the **merge base** (the shared ancestor with the target branch) — so what a reviewer sees is "everything that changed on this branch," not just the latest commit's delta.
- Lets you **assign reviewers** — specific people, which for a design-parity workflow means specific designers, not "whoever's free."
- Tracks a **change-request checklist** — reviewers can flag individual stories as needing changes, and those flags persist as actionable items rather than a one-shot approve/reject.
- **Requires all assigned reviewers to approve** before the review passes as a whole.

That last point is the mechanism that actually puts a designer *inside* the merge path instead of *next to* it. Compare two setups:

```
Setup A (FYI notification):
  PR opens -> Slack message "hey design, check this out" -> designer looks
  whenever they get to it -> merge happens regardless -> feedback (if any)
  arrives as a follow-up ticket after the fact.

Setup B (UI Review as gate):
  PR opens -> Chromatic build runs -> designer is an ASSIGNED reviewer on
  UI Review -> "UI Review" check shows pending -> branch protection rule
  requires it -> merge is BLOCKED until the designer approves or all
  flagged items are resolved.
```

Setup A is what almost every team defaults to without realizing it, because it feels lower-friction. Setup B is what "design/code parity" actually requires, because Setup A has no consequence for merging past a designer's objection — the objection just becomes noise in a channel. Chromatic's own guidance, worth taking at face value, is to bring UI Review in *after* UI Tests are green and baselines are settled — i.e., don't make a designer wade through incidental pixel noise; hand them a clean, stable render to react to.

```mermaid
flowchart LR
    A[PR opened] --> B[Chromatic build: publish Storybook]
    B --> C[UI Tests: compare to baseline]
    C -->|regressions found| D[Developer accepts/denies]
    D --> C
    C -->|green| E[UI Review: diff vs merge base]
    E --> F[Assigned designer reviews]
    F -->|change requested| G[Checklist item logged]
    G --> H[Developer fixes, re-pushes]
    H --> E
    F -->|all reviewers approve| I[Merge unblocked]
```
*UI Tests catches accidental drift; UI Review is the human gate for intentional changes — and only the second one needs a designer.*

### Drift as a decision, not an argument

Here's the part that actually changes how teams behave. Before this workflow exists, "the component doesn't match Figma" is a *claim* — someone has to notice it, someone has to believe it, and then someone has to relitigate whose version is right, usually in a meeting, usually from memory. After this workflow exists, it's a *diff*. The rendered story sits next to its prior baseline (and implicitly, next to whatever the design file says it should look like), and the artifact itself contains the exact pixels that changed.

That collapses the argument into two branches, and only two:

1. **The code is wrong** — the component drifted from what was designed/approved. Someone denies the change in UI Tests, or requests changes in UI Review, and a developer fixes the component.
2. **The file is wrong** — the design evolved (or was always aspirational) and the shipped version is actually the correct, current truth. Someone accepts the change, and — this is the step teams skip — the Figma file gets updated to match, closing the loop instead of leaving a permanently-stale reference.

Nobody needs to *remember* which one happened three sprints ago, because the diff and the accept/deny decision are attached to a commit, forever. That's the load-bearing idea in this lesson: the tool doesn't resolve the disagreement, but it forces the disagreement to be resolved as a discrete, attributable act instead of left to rot as ambient uncertainty about "does the app actually look like the Figma anymore."

## The workflow (copy this)

A concrete design-token change, walked end to end, because this is the canonical case where parity review earns its keep.

**1. The change.** A designer decides `color.border.default` should go from `#D1D5DB` to `#C4C9D0` — a small, "invisible" contrast tweak.

```ts
// tokens.ts
export const colorBorderDefault = '#C4C9D0'; // was #D1D5DB
```

**2. Push and let Chromatic build.** Every story that consumes that token — directly or through a component that consumes it — gets a new snapshot.

```json
// package.json
{
  "scripts": {
    "chromatic": "chromatic --exit-zero-on-changes"
  }
}
```

```yaml
# CI env (conceptually — see L05 for the full workflow)
CHROMATIC_PROJECT_TOKEN: ${{ secrets.CHROMATIC_PROJECT_TOKEN }}
```

**3. Read the blast radius off the diff list, not off memory.** Chromatic's changed-story list for this build is the *actual* set of affected components — Button, Card, Input, Modal, Table, and eleven others that all use that border token. This is where the design conversation gets interesting: some of those are the whole point of the change (Button, Card — every bordered surface should get the subtler border). Others are probably **collateral damage** — a one-off component that was styled with that token by accident, or a component where the subtler border now fails a contrast requirement it was riding right at the edge of before.

**4. Separate intended cascade from collateral damage.** This is a judgment call, and it's exactly the call a designer is positioned to make and an engineer usually isn't:

- Intended: Button, Card, Input, Modal, Tooltip — yes, all borders should shift together, that's the whole point of a shared token.
- Collateral: a legacy `DataGridCell` that hardcoded a check against the *old* hex value in a conditional (`if (borderColor === '#D1D5DB')`) for some unrelated state logic — the visual diff here isn't "the design changed," it's "a latent bug got exposed."

**5. Narrate it in the review, not just accept/deny it.** A UI Review comment that says "these 14 are the token cascade, expected — approving. `DataGridCell` looks like it broke on the color check, flagging as change-requested, not a design issue" is the entire value of this lesson in one sentence. It's the designer doing triage *with the evidence in front of them*, not relitigating from a screenshot a week later.

**6. Accept the intended baselines, deny nothing on this token itself, file a follow-up on `DataGridCell`.** The design file and the shipped UI are now provably in sync for this change, and there's a paper trail for the one place they aren't yet.

## Produce the artifact

Story coverage is the ceiling on how good this review can ever be — Chromatic can only diff states you actually snapshot, so if you never wrote a story for a state, drift in that state is invisible to design review no matter how disciplined your process is. Treat this list as a design requirement, not a QA nice-to-have:

```ts
// Button.stories.ts
import type { Meta, StoryObj } from '@storybook/react'; // or angular/vue/etc per your renderer
import { Button } from './Button';

const meta: Meta<typeof Button> = {
  component: Button,
};
export default meta;
type Story = StoryObj<typeof Button>;

export const Default: Story = {
  args: { label: 'Save changes' },
};

export const Loading: Story = {
  args: { label: 'Save changes', isLoading: true },
};

export const Empty: Story = {
  args: { label: '' }, // icon-only / no-label state
};

export const ErrorState: Story = {
  args: { label: 'Save changes', hasError: true },
};

export const LongLabel: Story = {
  args: { label: 'Save changes to the quarterly compliance report and notify all stakeholders' },
};

export const Internationalized: Story = {
  args: { label: 'ファイルを保存する' }, // non-Latin script exercises font fallback + width
};

export const OverflowContainer: Story = {
  args: { label: 'Save' },
  decorators: [(StoryFn) => `<div style="width: 40px; overflow: hidden;">${StoryFn()}</div>`],
};
```

Pair that with dark-theme and viewport coverage using modes (see L08 for the full mechanics), because a token or contrast regression that only shows up in dark mode or at a narrow viewport is exactly the kind of thing a Figma-only review process never catches:

```ts
// .storybook/modes.ts
export const allModes = {
  'light desktop': { theme: 'light', viewport: 'large' },
  'dark desktop': { theme: 'dark', viewport: 'large' },
  'light mobile': { theme: 'light', viewport: 'small' },
} as const;
```

```ts
// Button.stories.ts (project- or component-level)
export default {
  component: Button,
  parameters: { chromatic: { modes: allModes } },
} satisfies Meta<typeof Button>;
```

A design review against `Default` alone tells a designer almost nothing about parity. A design review against `Default`, `Loading`, `Empty`, `ErrorState`, `LongLabel`, `Internationalized`, `OverflowContainer`, each in light and dark, is a review that can actually catch the things that quietly rot: a loading spinner that doesn't recolor for dark theme, an error border that vanishes at low contrast, a long label that clips instead of wrapping.

## Pitfalls

- **Treating UI Review as an FYI.** If nobody is an assigned reviewer and nothing blocks merge on approval, you have a notification, not a review — the PR merges whether the designer looked or not, and "design/code parity" becomes a slogan with no enforcement behind it.
- **Skipping straight to UI Review without stable UI Tests.** Chromatic's own guidance is to bring designers in once baselines are approved and UI Tests are green — otherwise a designer is stuck wading through accidental noise (a shared mixin shift, a font-loading flake) mixed in with the intentional change they're actually there to judge.
- **Confusing "accepted" with "correct."** Accepting a snapshot as the new baseline means "this is what we're now comparing future builds to." It does not mean a design judgment was made — someone could accept a regression by clicking through too fast. The checklist and reviewer-approval requirement in UI Review exist specifically to put a human judgment in that step; accept/deny alone (the UI Tests mechanism) doesn't carry that weight.
- **Under-snapshotting states designers actually care about.** Empty states, loading states, long-string overflow, RTL/i18n, and dark theme are exactly the states most likely to be missing from story files, and exactly the states most likely to visibly break. A parity review that only ever sees the happy-path story isn't reviewing much.
- **Using deny for stylistic nitpicks.** Reserve deny (and change-requested items) for genuine regressions. If every minor preference gets flagged as a blocking change, the signal degrades and the whole team starts rubber-stamping through review fatigue — which defeats the point of gating merge on it in the first place.
- **Renaming a mode and losing history.** Modes get independent baselines keyed on the mode *name* — rename `'dark desktop'` to `'dark-desktop'` and you've silently created a brand-new, baseline-less mode. A designer reviewing that build will see everything under the new mode name flagged as a fresh "change," which is noise, not signal.
- **Believing the tool adjudicates taste.** It doesn't, and the next section says this plainly.

## Terms used

- **Snapshot** — a pixel-perfect capture of one story, in one browser, at one viewport, in one mode.
- **Baseline** — the last snapshot for a given story/mode that a human accepted; the thing new snapshots are diffed against.
- **UI Tests** — Chromatic's automated regression workflow: catches unintentional visual, interaction, and accessibility differences against baseline.
- **UI Review** — Chromatic's human collaboration workflow: diffs the PR branch's latest commit against the merge base, uses assigned reviewers and a change-request checklist, and requires all assigned reviewers to approve.
- **Merge base** — the shared git ancestor of a PR branch and its target branch; what UI Review diffs against.
- **Mode** — a named combination of Storybook globals (theme, viewport, locale, etc.) that a story is snapshotted under, each with its own independent baseline.
- **Change-request checklist** — the mechanism inside UI Review for tracking specific flagged stories as needing changes before approval.

## Going deeper

- The aesthetic judgment itself — spacing scales, type systems, color semantics, component API shape — lives in [design-systems](../../design-systems/_index.md), not in Chromatic. Chromatic tells you *what moved*; design-systems thinking tells you *what should be true*.
- Visual craft judgment — the "does this actually look good" layer that a pixel diff can't evaluate — belongs in [ui-visual-design](../../ui-visual-design/_index.md).
- The feel of the interaction itself (not just its static appearance) is covered in [interface-craft](../../interface-craft/_index.md).
- Accessibility review is a related but distinct axis: UI Tests can surface axe-core violations as part of a build, but a11y *quality* — is this actually usable with a screen reader, is the focus order sane — is not something a pixel diff evaluates. See [accessibility](../../accessibility/_index.md) for that whole discipline in its own right.

<details>
<summary>## Check yourself</summary>

- What does Chromatic actually publish — and why does that matter more than "a screenshot" or "a Figma frame"?
- Name the three concrete mechanisms that make UI Review a merge *gate* rather than a notification.
- A render and a design file disagree. What are the only two resolutions, and why does the diff matter for both of them?
- Why is story coverage a *design* concern and not just a testing-hygiene concern? Give three states that, if unsnapshotted, would hide real drift from a designer.
- Walk through a token change end to end: what do you look at first, and how do you tell "intended cascade" from "collateral damage"?
- What's the actual difference between "Chromatic passed" and "this matches the design"?
- Name two review-hygiene habits that keep a designer's signal from degrading into rubber-stamping.

</details>

## TL;DR

Chromatic publishes the real, built, interactive component — not a picture of it — so design review happens against the thing that will actually ship. UI Review turns that into an enforceable gate: assigned reviewers, a change-request checklist, and required approval before merge — the difference between a designer being *inside* the merge path and merely being cc'd on it. When the render and the design file disagree, the diff forces a decision — change the code or change the file — instead of leaving drift as ambient uncertainty. That review is only as good as your story coverage, so empty/error/loading/overflow/long-string/i18n/dark-theme states are a design requirement, not a testing afterthought. And the honest limit stands no matter how well you run this: Chromatic tells you the render moved, never that the design was wrong. Parity is a conversation the tool hosts and structures — it is not a check the tool performs for you.
