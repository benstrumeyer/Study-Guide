# What Pixel Diffs Catch That Assertions Cannot
> Visual regression testing compares a whole rendered frame against a human-accepted baseline — catching the universe of unnamed things that can go wrong, at the cost of only ever seeing what you bothered to put in a story.

**Tier:** beginner  |  **Lesson handle:** the-gap-assertions-cannot-see

## Intuition

Imagine you hire two different inspectors to check a house before you buy it.

The first inspector walks in with a clipboard and a checklist: "Does the front door open? Check. Is there a working outlet in the kitchen? Check. Does the toilet flush? Check." This inspector is thorough about *exactly the things on the list* and blind to everything else. If the living room wall is painted neon green, that's not on the checklist, so it passes. If there's a hole in the ceiling that isn't near any listed item, it passes. The checklist only catches what someone thought to write down in advance.

The second inspector does something different: they take a photo of every room today, and they already have a photo of every room from the day the house passed its last inspection. They lay the two photos side by side and stare. They don't need a checklist of what might be wrong — they just need to notice that *anything* is different. A crack in the drywall. A stain on the carpet. A door that used to be open and is now closed. They don't know in advance what will have changed; they only know how to notice change itself.

Assertion-based tests — the kind you write with Testing Library or an end-to-end runner — are the first inspector. Chromatic is the second.

This distinction matters because most of the visual bugs that actually reach production are not bugs anyone could have written a checklist item for. Nobody writes a unit test that says `expect(button).not.toHaveSameColorAsBackground()`. Nobody thinks to assert `expect(modal).not.toBeClippedByOverflowHidden()`. These aren't oversights — they're structurally not the kind of thing an assertion is built to catch, because an assertion has to name its target ahead of time, and you cannot enumerate the infinite ways a rendered page can visually break.

Chromatic's whole reason for existing is to cover that gap: it doesn't ask "did the thing I predicted happen?" It asks "did the picture change at all?" and hands a human the diff to judge.

## What's actually happening

### A snapshot, precisely defined

Before anything else, pin down what a "snapshot" actually is in Chromatic's world, because the term gets used loosely elsewhere. A Chromatic snapshot is:

- **one story** — a single named export from a `.stories.ts` file, rendering one component in one configured state
- **one browser** — Chromatic renders in its own cloud browsers (typically Chrome, and whichever others your project is configured for), not in whatever browser happens to be open on your laptop
- **one viewport** — a specific width/height combination
- **one mode** — a specific combination of Storybook globals (theme, locale, and so on — modes are covered in depth in [L08](./L08-modes-and-combinatorics.md))

Multiply those axes out and you get the total snapshot count for a build: stories × browsers × viewports × modes. A component with 4 stories, tested in 1 browser, 1 viewport, and 2 modes (light/dark) produces 8 snapshots. This is worth internalizing early because it is the exact mechanism that TurboSnap and mode design later try to keep under control — every axis you add multiplies your bill and your review queue.

The critical detail hiding in "rendered in Chromatic's cloud browsers" is that **this does not happen on your machine**. When you run `npx chromatic --project-token <token>`, your Storybook gets built and uploaded, and the actual pixels are produced by Chromatic's own browser infrastructure. This is what makes the comparison trustworthy over time — if snapshots were rendered on whatever laptop happened to run the command, font rendering, GPU differences, and OS-level anti-aliasing would make "did anything change" an unanswerable question. A controlled rendering environment is what makes pixel-level comparison meaningful at all.

### Three failure surfaces, and where each one looks

Every layer of a modern frontend test suite is aimed at a different failure surface. It helps to think of them as three flashlights pointed in three different directions, none of which overlap much:

```mermaid
flowchart LR
    subgraph Unit["Component test — Testing Library"]
        A["asserts: structure & behavior\ne.g. role, text, aria-*, click handler fired"]
    end
    subgraph E2E["End-to-end test — Playwright/Cypress"]
        B["asserts: flow & text\ne.g. login succeeds, cart total is $42"]
    end
    subgraph Visual["Visual regression — Chromatic"]
        C["asserts: nothing\ncompares: whole rendered frame vs baseline"]
    end
    A -.->|blind to| D[CSS cascade collisions]
    B -.->|blind to| D
    C -->|catches| D
    D["Same-color text on background,\ndropped overflow:hidden,\nchanged design token"]
```
*Three test types looking for three different classes of failure — only one of them looks at pixels.*

Walk through what each layer is actually built to see:

**A unit/component test** (Testing Library style) asserts on structure and behavior that you named in advance:

```tsx
test('submit button is enabled when form is valid', () => {
  render(<SignupForm />);
  fireEvent.change(screen.getByLabelText('Email'), { target: { value: 'a@b.com' } });
  expect(screen.getByRole('button', { name: 'Sign up' })).toBeEnabled();
});
```

This test is airtight for what it checks: the button's disabled state as a function of form validity. It says absolutely nothing about what the button *looks like*. It will pass identically whether the button is a crisp blue call-to-action or a pale gray rectangle indistinguishable from the page background.

**An e2e test** (Playwright/Cypress style) asserts on flows and text:

```ts
await page.getByLabel('Email').fill('a@b.com');
await page.getByRole('button', { name: 'Sign up' }).click();
await expect(page.getByText('Welcome!')).toBeVisible();
```

This is a different, valuable kind of coverage — it proves the *sequence of steps* a real user takes actually works end to end, across real network calls and real routing. But "visible" here means "in the accessibility tree and not `display:none`," which is a much weaker claim than "visually distinguishable to a human eye." Text can be technically visible and still be white-on-white.

**Chromatic** asserts nothing about structure or flow. It renders the story, takes the pixels, and diffs them against the last human-accepted render of that same story. It has no opinion about *why* something changed — only *that* it did.

### The worked example: green checkmarks over a broken UI

Here is the scenario that makes this concrete, and it happens constantly in real codebases. Say a design token refactor changes a CSS custom property:

```css
/* before */
--color-surface-danger: #fdecea;
--color-text-danger: #b71c1c;

/* after a refactor that missed one file */
--color-surface-danger: #b71c1c;
--color-text-danger: #b71c1c;
```

Now render an error banner:

```tsx
function ErrorBanner({ message }: { message: string }) {
  return (
    <div role="alert" className="error-banner">
      {message}
    </div>
  );
}
```

```css
.error-banner {
  background: var(--color-surface-danger);
  color: var(--color-text-danger);
  padding: 12px;
}
```

Run the Testing Library test that was written for this component:

```tsx
test('shows the error message', () => {
  render(<ErrorBanner message="Payment failed" />);
  expect(screen.getByRole('alert')).toHaveTextContent('Payment failed');
});
```

**This test passes.** It passes before the token change and it passes after. `getByRole('alert')` finds the element — it's in the DOM, it's queryable, its `textContent` is exactly `"Payment failed"`. Every condition the assertion checks is true.

And yet the banner is now dark red text on a dark red background. A user looking at the actual rendered page sees nothing — an invisible error telling them their payment failed, silently. The element is there. The test is green. The UI is broken.

> **Common misconception:** "If the component test passes and the element is in the document, the UI is fine." Being present in the DOM and being visually legible are unrelated facts. `toBeInTheDocument()`, `toHaveTextContent()`, and even most `toBeVisible()` checks only look at DOM/CSSOM properties like `display`, `visibility`, and `opacity` — none of them compare adjacent pixel colors. A test can be 100% green while a human staring at the screen sees a blank box.

Chromatic, pointed at this same story, would flag it instantly: the rendered frame for the `Danger` variant of `ErrorBanner` no longer matches its baseline. Nobody has to have predicted "the text might become invisible" — the diff shows up because *something in the frame moved*, and a human decides whether that something was intentional.

The same shape of bug happens with a dropped `overflow: hidden` (content spills out of its container and overlaps neighboring UI, while every assertion about "the content is present" stays true) and with cascade collisions (a new global style rule outranks a component's own rule in specificity, shifting padding, borders, or alignment across dozens of components at once, none of which any single component test was written to catch, because no one writes a component test for "did some other file's CSS bleed into me").

### The structural reason: allowlist vs. denylist

Here is the underlying principle, stated as plainly as possible:

**An assertion is an allowlist of things you thought of. A pixel diff is a denylist of everything that moved.**

When you write `expect(x).toBe(y)`, you are declaring, in advance, one specific fact you expect to remain true. The test suite's total coverage is the union of every fact anyone remembered to declare. Anything outside that union — anything nobody thought to write down — is invisible to the suite by construction. This isn't a quality problem with the tests; it's what an assertion *is*. It has to name its target.

A pixel diff inverts this. It doesn't need you to name anything. It captures the entire rendered frame — every pixel, in every corner, whether or not anyone was thinking about that corner — and flags the *whole set of things that differ* from last time. You don't enumerate what might break; the tool enumerates what actually changed, and hands you the list. This is why visual regression can catch categories of bug that were never written down anywhere, by anyone, as a thing to check for.

### The inherited limitation, stated loudly

None of the above is free. Chromatic's power — whole-frame comparison — comes bundled with a hard, non-negotiable ceiling:

**Chromatic renders stories. It does not render your application. Its coverage is exactly equal to your Storybook's coverage — no more, no less.**

If a component has an error state, a loading state, an empty state, or an edge-case prop combination, and nobody has written a Storybook story that puts the component into that state, Chromatic will never see it. Not "might miss it" — *cannot* see it, structurally, because there is no story to build a snapshot from. An unstoried error state is an unsnapshotted error state, full stop.

This is the mirror image of the allowlist/denylist framing above. Within a story, Chromatic denylists everything that changes — total coverage of the frame. But *which stories exist* is itself an allowlist, written by whoever wrote the `.stories.ts` file. Visual regression testing eliminates the "did I think to assert this?" problem for a given rendered state, but it does not eliminate the earlier problem of "did I think to render this state at all?" That earlier problem is still entirely on you, and it's the single most common reason a real visual bug slips through a Chromatic-covered codebase: not because the diff engine missed it, but because nobody wrote a story for the state that broke.

### "A test failed" vs. "the picture changed"

This difference in what's being caught produces a difference in what the tool's output even *means*.

A deterministic assertion failing is unambiguous: `expect(button).toBeEnabled()` failed means the button was not enabled, full stop, no judgment call required. Red is red.

A Chromatic diff is not that. "The picture changed" is a true, neutral fact — it says nothing about whether the change was a regression or an intentional redesign. Maybe someone genuinely did want that button to go from blue to green this sprint. Maybe the padding shifted because someone shipped a deliberate spacing update. A diff is a *question*, not a *verdict*: "here is what moved — was this supposed to happen?"

That's why Chromatic's actual output is best understood as a **review queue**, not a pass/fail gate in the traditional sense. Every visual diff needs a human to look at it and click either **accept** (yes, this was intended — the new render becomes the baseline going forward) or **deny** (no, this is a regression — flag it). The mechanics of that accept/deny loop, and what a diff actually looks like when you're staring at one, is the subject of [L03](./L03-accept-deny-and-the-diff.md). For now, the important mental model is: red/green assertions tell you a fact was violated; Chromatic tells you something is different and asks you to decide whether that's good news or bad news.

### The package, so you know what you're actually installing

Everything from here forward in this guide is going to be CLI flags, config keys, and Storybook parameters layered on top of one small foundation. That foundation is a single npm package:

```bash
npm install --save-dev chromatic
```

The package name is exactly `chromatic` — not `@chromatic-com/cli`, not `chromatic-cli`, just `chromatic`. It's installed as a `devDependency`, same as `storybook` itself or your test runner, because it's a build/CI-time tool, not something your application ships with. You run it with:

```bash
npx chromatic --project-token <token>
```

That one command builds your Storybook, uploads it, and triggers the whole snapshot/compare/review pipeline described above. Nearly everything you'll learn in the rest of this guide — TurboSnap, modes, CI gates, UI Review — is expressed either as a flag to that one CLI invocation or as a `parameters.chromatic` block inside your existing Storybook config. There is no separate Chromatic-specific test-writing syntax to learn; you're writing stories the same way you already do, and pointing one CLI tool at them.

## The workflow (copy this)

This lesson is conceptual, so there's no build/review cycle to walk yet — that starts in [L02](./L02-first-build-and-the-baseline.md). But the mental checklist that should follow you into every future lesson in this guide is:

1. **Before trusting any "all green" test run, ask what surface each layer was aimed at.** Component tests: structure/behavior. E2E: flows/text. Chromatic: pixels. None of the three substitutes for the others.
2. **When a visual bug ships, ask "was there a story for that state?"** before asking anything about the diffing engine. Nine times out of ten, the answer is no, and the fix is a new story, not a Chromatic configuration change.
3. **Treat a Chromatic diff as a question, not an error.** Read it expecting to make a judgment call, not to see a stack trace.

## Produce the artifact

There's no build to run yet in this lesson (that's L02), but here's the smallest possible story that illustrates today's example, worth typing out so the shape is familiar before you see it live:

```tsx
// ErrorBanner.stories.tsx
import type { Meta, StoryObj } from '@storybook/react';
import { ErrorBanner } from './ErrorBanner';

const meta: Meta<typeof ErrorBanner> = {
  component: ErrorBanner,
};
export default meta;

type Story = StoryObj<typeof ErrorBanner>;

export const Danger: Story = {
  args: { message: 'Payment failed' },
};
```

Notice what this story does *not* contain: no assertion, no `expect`, no `screen.getByRole`. It just renders one state. That absence is the point — Chromatic supplies the "did anything change" logic; the story only has to supply the state worth watching.

## Pitfalls

- **Trusting a green Testing Library suite as proof the UI looks right.** It proves the UI *behaves* right along the specific axes someone asserted. Looks and behavior are different claims.
- **Assuming Chromatic gives you full application coverage "for free" once it's installed.** It gives you coverage of exactly the stories that exist. A component with zero stories, or with stories only for the happy path, has zero or partial visual coverage no matter how sophisticated Chromatic's diffing is.
- **Treating a visual diff like a test failure that must be "fixed" by reverting code.** Sometimes the correct action is *accept* — the change was intended. Denying every diff reflexively defeats the purpose of the review step.
- **Forgetting that snapshots render in Chromatic's cloud browsers, not your local browser.** If you're debugging "why does Chromatic show a diff I can't reproduce locally," font rendering and environment differences between your machine and Chromatic's cloud renderer are a common first suspect.

## Terms used

- **Snapshot** — one rendered capture of one story, in one browser, at one viewport, in one mode.
- **Baseline** — the last snapshot for a given story/browser/viewport/mode combination that a human accepted; new snapshots are compared against it.
- **Story** — a named export describing one state of a component, per Storybook's CSF convention; the unit Chromatic actually renders.
- **Assertion** — a specific, pre-declared expectation (`expect(x).toBe(y)`) that either holds or doesn't; the mechanism unit and e2e tests are built from.
- **Diff (visual)** — the set of pixels that differ between a new snapshot and its baseline; requires human accept/deny, not automatic pass/fail.
- **Review queue** — the mental model for Chromatic's output: a list of changes awaiting a human decision, not a binary test result.

## Going deeper

- [../testing-strategy/_index.md](../../testing-strategy/_index.md) — where visual regression sits relative to the rest of a test pyramid/trophy, and how much (or little) of your overall confidence should come from any one layer.
- [../integration-e2e-testing/_index.md](../../integration-e2e-testing/_index.md) — the flow/text-assertion layer discussed above, in full depth.
- [L02 — first build, first baseline](./L02-first-build-and-the-baseline.md) — the first time you'll actually run `chromatic` and see a baseline get created.
- [L03 — accept, deny, and the anatomy of a diff](./L03-accept-deny-and-the-diff.md) — what to do with the review queue this lesson introduced.

## Check yourself

<details>
<summary>Try to answer before expanding</summary>

1. Define a Chromatic snapshot in one sentence, naming all four axes it's scoped to.
2. Why can a Testing Library test pass on a component whose text is genuinely invisible to a human? What specifically does `toHaveTextContent` check, and what does it not check?
3. What's the difference between an "allowlist" test and a "denylist" test, and which one is Chromatic?
4. If a component has five possible states but only two of them have Storybook stories, how many of those states does Chromatic protect against regressions? Why?
5. Why is "the picture changed" fundamentally a different kind of signal than "the test failed"? What follow-up action does each one require?
6. What is the exact name of the npm package you install to use Chromatic, and what dependency category does it belong in?

</details>

## TL;DR

Assertions (unit and e2e) check a pre-declared allowlist of facts about structure, behavior, and flow — they cannot catch what nobody thought to name in advance, like a CSS collision that makes text invisible while every query still finds it in the DOM. Chromatic instead renders one story in one browser/viewport/mode as a pixel-perfect snapshot and denylists everything that differs from the last human-accepted baseline, catching the entire universe of unnamed visual breakage within a given rendered state. The catch: that coverage is capped by what states exist as stories — an unstoried error state is invisible to Chromatic no matter how good the diffing is. Because a diff means "something changed," not "something is wrong," Chromatic's output is a review queue of accept/deny decisions, not a pass/fail gate — and the whole system runs through one devDependency, the `chromatic` npm package, driven by CLI flags and Storybook parameters covered in the lessons ahead.
