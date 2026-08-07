# accept, deny, and the anatomy of a diff
> Master the accept/deny loop that everything else is built on, and the idea people most often get wrong: accepting is a write to the baseline, not dismissing a notification.

**Tier:** beginner  |  **Lesson handle:** accept-deny-diff

## Intuition

Picture a court stenographer. Every single thing said in the room gets typed up and filed as "the official record." Nobody types up their own opinion of what happened — they type the literal transcript, and once it's filed, that transcript *is* the record every future session gets compared against.

Chromatic's accept button is the gavel that says "let the new transcript stand as the official record." Deny is the objection that says "that's not what should have been said — strike it, and go fix whatever caused it to be said." There is no third option where you glance at the page, shrug, and move on without the record changing. Silence isn't neutral here — if you don't act, the build just sits there unresolved, and if you *do* act by clicking accept without really reading the diff, you've just told the court reporter "yes, file that," whether or not it's actually correct.

This is the part almost everyone gets wrong the first week they use a visual regression tool: they treat "accept" as roughly equivalent to closing a toast notification — "yeah yeah, fine, next." It is not. It is a permanent write. The new pixels become the thing every future commit is measured against, forever, until someone accepts something different. Get comfortable with that weight before you touch the button.

## What's actually happening

Chromatic's whole model rests on one relationship: **snapshot vs. baseline**.

- A **snapshot** is a pixel-perfect capture of one story, rendered in a cloud browser, for one browser/viewport/mode combination, on this particular build.
- The **baseline** is the last snapshot for that exact story (and browser/viewport/mode) that a human explicitly accepted.
- When a new build runs, Chromatic renders a fresh snapshot for every story and diffs it, pixel by pixel, against the current baseline.
- If the pixels match: no action needed, the story is green.
- If the pixels differ: that story surfaces as a **change**, and a human must resolve it one of two ways:
  - **Accept** — the new snapshot officially becomes the new baseline. Every future build compares against *this* going forward. The old baseline is retired.
  - **Deny** — the new snapshot is rejected as a regression. The old baseline stays the baseline. The build is marked as having an unresolved/rejected change, which should block the PR from merging until it's fixed.

That's the entire mental model. There's no "acknowledge but don't update," no "snooze," no "mark as known issue" that leaves the baseline alone but silences the warning forever. Every change is a fork in the road: either the new pixels are what "correct" looks like now (accept — baseline moves), or they aren't (deny — baseline holds, code needs fixing).

```mermaid
flowchart LR
    A[Build runs] --> B[Snapshot captured per story]
    B --> C{Diff vs. baseline}
    C -->|No pixel difference| D[Green — no action]
    C -->|Pixels differ| E{Human reviews the diff}
    E -->|Intended change| F[Accept]
    E -->|Unintended regression| G[Deny]
    E -->|Flaky/noisy story| H[Fix the story — never accept the noise]
    F --> I[New snapshot becomes baseline]
    G --> J[Old baseline stays; fix the code]
    H --> K[Story stabilized, rerun build]
```
*Caption: every changed story forks into exactly two legal destinations — a new baseline, or a fix. There is no third path.*

Why does this matter so much more than it sounds like it should? Because the baseline is not a display of "the current design" — it's the *definition of correct* that the tool uses to police every future commit. If you accept something you didn't actually check, you haven't dismissed a warning. You have taught the system that broken thing is now what "right" looks like. The next hundred builds will silently agree with you, because from Chromatic's point of view, nothing is wrong — the diff matches the baseline you just approved.

> **Common misconception:** "Accepting a change just clears the notification so my PR can merge." No — accepting *redefines correctness*. The pixels you just approved are now the standard every future build is graded against. If they contained a bug, that bug is now invisible to the tool, because the tool's job is to detect *deviation from baseline*, not deviation from some platonic notion of "good design." A baseline with a bug baked in will never turn red for that bug again — only for a *different* bug on top of it.

### Reading a diff like an engineer, not a screenshot browser

The single biggest efficiency and accuracy gain in this whole workflow is learning to stop eyeballing two full-page screenshots side by side and instead **locate the changed region first**.

Chromatic's diff view highlights the pixels that actually changed — typically an overlay or bounding box on the render showing exactly where the delta is. Your job, in order:

1. **Find the highlighted region.** Don't scan the whole page top to bottom. Go straight to where the tool says something moved.
2. **Name what changed.** Is it a color? A font weight? A spacing shift? An element that appeared or disappeared? Say it in one sentence before you do anything else — "the button's left padding grew by about 8px" is a sentence; "hm, looks different" is not.
3. **Cross-reference against the commit's intent.** Open the PR, the commit message, or just your own memory of what you were building. Does the named change match what the commit was supposed to do?
   - Working on a padding fix and you see padding change in exactly the component you touched → matches intent.
   - Working on a padding fix and you see a font size shift in an unrelated component three levels down the tree → does *not* match intent, and deserves suspicion regardless of whether it "looks fine."
4. **Only after you've named the change and checked it against intent** do you decide accept or deny.

This is the difference between *reviewing* a diff and *glancing* at one. Glancing at two nearly-identical screenshots and concluding "looks the same to me" is exactly how 2px regressions and off-by-one color shifts sail through into production. The highlighted-region-first habit is what makes visual review actually catch things instead of becoming theater.

### The triage taxonomy

Every changed story you look at falls into exactly one of three buckets. Get fast at sorting into these three and the rest of the workflow takes care of itself.

| Bucket | What it looks like | What you do |
|---|---|---|
| **Intended change** | The diff matches what the commit set out to do. You changed the button color; the button is a different color. | **Accept.** New render becomes baseline. |
| **Unintended regression** | The diff shows something the commit didn't mean to touch, or broke something it did mean to touch. Padding you didn't ask for. A layout that collapsed. Text that overflows now. | **Deny**, then go fix the code that caused it. Old baseline is preserved so nothing is lost. |
| **Noise / flake** | The diff is real pixels but has nothing to do with your code — an animated spinner caught mid-frame, a timestamp rendering "3 minutes ago" vs. "4 minutes ago," antialiasing jitter, a font that hasn't finished loading. | **Fix the story**, never accept the noise. Freeze the animation, mock the clock, wait for fonts. Covered in depth in [L07](./L07-killing-flake.md). |

That third bucket deserves a hard rule of its own: **never accept noise just to make the red build go away.** It's tempting — the diff looks harmless, the deadline is close, and clicking accept takes two seconds. But accepting noise does two bad things at once. First, it teaches the team that red builds are normal and safe to wave through, which erodes the only thing that makes this tool valuable — trust that a genuine diff means a genuine change. Second, if the noise is nondeterministic (a spinner caught at a random frame, say), the *next* build might catch a *different* random frame, which will show up as yet another diff against the baseline you just accepted — and now you're chasing phantom regressions in a story that was never actually broken. The fix is almost always at the story level: freeze time, mock random data, disable CSS transitions during capture, wait for a `loaded` state before snapshotting. That's a rung up the ladder (see [L07](./L07-killing-flake.md)) but the instinct to reach for it belongs here, on lesson three, because "is this noise?" is a question you'll ask on nearly every build you triage.

### Why mass-accepting is the one habit that ruins everything

There is a button (or a bulk-select-and-accept flow) that will let you accept every changed story in a build in one click. It exists for a legitimate reason — a designer might genuinely intend twelve components to shift at once during a rebrand, and reviewing twelve diffs one at a time when you already know they're all the intended rebrand is wasted effort.

But used as a reflex — "the build's been red for two days, let's just clear it" — mass-accepting is how visual regression tooling quietly stops doing its job. Here's the mechanism:

1. A build has 40 changed stories. Two are the feature you meant to ship. Thirty-eight are unrelated noise, or worse, unrelated regressions from a bad merge.
2. Someone under deadline pressure selects all 40 and hits accept without opening a single diff.
3. All 40 new renders — including the 38 nobody looked at — become the new baselines.
4. From this point forward, those 38 regressions are invisible. They're not "pending." They're not "known issues." They are, as far as Chromatic is concerned, *correct*, because that's literally the definition of a baseline.
5. The bug ships. Nobody finds it until a user reports it, at which point there's no red build pointing at it — the tool said everything was fine, because everything matched the (silently corrupted) baseline.

This is what "laundering regressions into baselines" means, and it's the single fastest way to make a team stop trusting — and eventually stop using — visual regression testing altogether. A tool that cries wolf is bad. A tool that's been *taught* to stop crying wolf on a real wolf is worse, because it looks exactly as healthy as a tool that's actually working.

The rule of thumb: if you didn't open it, you can't accept it. Every accepted story should have had a human look at the highlighted region and match it against intent — even if that look takes four seconds because the change is obviously the padding tweak from the commit you just wrote. Fast review is fine. Skipped review is not.

### Baselines are per-branch, not a global blessing

One more thing worth internalizing at the "anatomy of a diff" level, because it changes how much weight you put on any single accept: **baselines are tracked per branch**, reconciled through Git ancestry. Accepting a change on `feature/new-nav` updates the baseline *for that branch's lineage* — it is not a global proclamation that ripples out and re-baselines `main` or every other feature branch in flight. What happens when that branch merges, and how baselines propagate on merge, is its own topic — covered in [L04](./L04-ui-tests-vs-ui-review.md) — but for now, the important mental adjustment is: accepting on a feature branch is a local decision about that branch's future comparisons, not a company-wide declaration that the new look is canon everywhere.

### Communicating a denial

When you deny a change, the next step is a conversation with whoever wrote the code — and how you phrase that conversation matters more than it seems like it should.

The lazy version: "Chromatic's red on your PR." That's a status report, not information. It tells the author nothing about *what* broke, forces them to go dig through the diff themselves, and — worse — frames the tool as the adversary ("ugh, Chromatic again") rather than framing the actual regression as the thing to fix. It also trains authors to treat red builds as something to get past rather than something to understand, which is exactly the mindset that leads to reflexive mass-accepting down the line.

The useful version describes what visually broke, in plain language, the same sentence you built in step 2 of "reading a diff" above:

- "The submit button lost its top margin — it's now flush against the input above it."
- "The nav dropdown's z-index dropped below the modal overlay, so it's rendering underneath now."
- "Card titles are wrapping to two lines at the tablet viewport — looks like the width got tightened."

Notice none of these mention Chromatic by name. They describe a visual fact about the product. That's deliberate: the tool is the messenger, not the message. If the author knows exactly what to look at, they can go straight to the fix instead of re-deriving your triage work from scratch.

### More than pixels

It's worth flagging early, even though the mechanics come later, that "the diff" you're triaging on a UI Tests build isn't always a pixel delta. Chromatic's UI Tests bundle three kinds of checks into the same accept/deny loop:

- **Visual changes** — the pixel diffs this lesson has focused on: layout, color, fonts, spacing.
- **Interaction tests** — play functions that simulate a user clicking, typing, hovering, or dragging through a component, verifying the component behaves correctly, not just that it looks right.
- **Accessibility checks** — automated axe-core scans that surface violations like missing labels or insufficient contrast.

All three can turn a build red, and all three go through the same accept/deny mental model conceptually — though the exact mechanics of test-vs-review and where each check type surfaces is the subject of the next lesson. For now, just don't assume "no pixels changed" means "nothing's wrong with this build." A story can be pixel-identical to its baseline and still fail because a play function threw, or because axe flagged a new contrast violation.

## The workflow (copy this)

A concrete run-through, story by story, for a build that came back with changes:

1. **Open the build.** You'll see a list of stories with changes, usually grouped by component.
2. **Click into the first changed story.** Don't skim the list first trying to predict which ones matter — open each one.
3. **Find the highlighted diff region.** Let the tool point you at the pixels, don't hunt the whole frame yourself.
4. **Name the change in one sentence.** "The card's border-radius went from 4px to 8px."
5. **Check it against intent.** Does this match what the commit/PR set out to do?
6. **Triage into one of three buckets:**
   - Matches intent → **Accept**.
   - Doesn't match intent, looks like a real regression → **Deny**, note what broke, go fix the code.
   - Looks like noise (timestamps, animation frames, random data) → don't accept, don't deny yet — flag the story for a stability fix (see [L07](./L07-killing-flake.md)).
7. **Repeat for every changed story in the build.** No batch-accepting until every story has had its own pass.
8. **If anything was denied,** push a fix, let a new build run, and re-triage only the stories that changed again.
9. **Once every story is accepted or resolved,** the build goes green and the PR can move forward.

## Produce the artifact

You don't need a real Chromatic project to practice the reading skill — you need a diff to read. Here's a minimal Storybook story plus a "before/after" pair you can use to rehearse steps 3–6 of the workflow above, imagining the highlighted region Chromatic would show you.

```ts
// Button.stories.ts
import type { Meta, StoryObj } from '@storybook/angular';
import { ButtonComponent } from './button.component';

const meta: Meta<ButtonComponent> = {
  component: ButtonComponent,
  title: 'Components/Button',
};
export default meta;

type Story = StoryObj<ButtonComponent>;

export const Primary: Story = {
  args: { label: 'Save', variant: 'primary' },
};
```

Before (baseline), the button's CSS:

```css
.btn-primary {
  padding: 8px 16px;
  border-radius: 4px;
  background: #2563eb;
}
```

After (this build), a PR meant to "increase button tap target size":

```css
.btn-primary {
  padding: 12px 20px;
  border-radius: 4px;
  background: #1d4ed8; /* <- unintended: this line wasn't part of the ticket */
}
```

Walk it through the taxonomy yourself before reading the answer: the padding increase is the intended change — the PR was about tap target size, and padding grew, so that part of the diff matches intent and should be accepted. But `background: #1d4ed8` is a color shift nobody asked for. That's the unintended-regression bucket: deny, and go find out why the background color moved (a shared variable got edited by mistake, most likely) rather than accept it because "it's close enough" or "it still looks like a button." This is exactly the kind of two-changes-in-one-diff situation where locating the changed region carefully — not just glancing at "yep, still a blue button" — is what catches the second, unintended change riding along with the first.

## Pitfalls

- **Treating accept as "dismiss."** It's a permanent baseline write, not a notification clear. Once accepted, that regression (if it was one) is invisible to every future build.
- **Mass-accepting an unreviewed build.** The fastest way to launder real regressions into permanent baselines. If you didn't open the diff, don't accept it.
- **Eyeballing the whole frame instead of the highlighted region.** You'll miss small, real changes and waste time re-scanning things that didn't move. Let the tool point you at the delta first.
- **Accepting noise to make the build green.** Fix the story (freeze animations, mock the clock, wait for fonts/loading states) instead. An accepted flake becomes tomorrow's false positive, or worse, tomorrow's baked-in bug.
- **Denying without explaining what broke.** "Chromatic's red" sends the author back to square one. Describe the visual fact, not the tool's status.
- **Assuming an accept on a feature branch re-baselines everything else.** It doesn't — baselines are per-branch, reconciled through Git history. See [L04](./L04-ui-tests-vs-ui-review.md) for what happens at merge time.
- **Assuming "no pixel diff" means "nothing to check."** Interaction tests and accessibility checks can fail a story that looks pixel-identical to baseline.

## Terms used

- **Snapshot** — a pixel-perfect capture of one story, for one browser/viewport/mode, on a specific build.
- **Baseline** — the last snapshot for a given story (and browser/viewport/mode) that a human explicitly accepted; what every new snapshot is diffed against.
- **Change** — a story whose new snapshot differs from its current baseline; requires a human accept or deny.
- **Accept** — marks the new snapshot as the new baseline going forward.
- **Deny** — rejects the new snapshot as a regression; the old baseline is preserved, and the underlying code needs fixing.
- **Flake / noise** — a diff caused by nondeterministic rendering (animation timing, live clocks, random data) rather than an actual code change; the fix is at the story level, not the accept/deny decision.
- **Play function** — code attached to a story that simulates user interaction (click, type, hover, drag) as part of an interaction test.
- **axe / accessibility check** — an automated scan (via axe-core) for accessibility violations, surfaced in the same build alongside visual and interaction results.

## Going deeper

- [L04 — UI Tests vs. UI Review](./L04-ui-tests-vs-ui-review.md) — where accept/deny sits relative to the separate PR-review layer, and what merging a branch does to its baselines.
- [L07 — killing flake at the story level](./L07-killing-flake.md) — the concrete techniques (freezing animations, mocking time, waiting for load states) for turning noisy stories into stable ones so you never have to choose between "accept the flake" and "block the PR forever."
- [testing-library guide](../../testing-library/_index.md) — for the interaction-test side of what a play function actually simulates.
- [accessibility guide](../../accessibility/_index.md) — for what the axe-core checks surfaced in a build are actually evaluating.

## Check yourself

<details>
<summary>Try to answer from memory before expanding</summary>

1. What does clicking "accept" actually do to the system's state — not what does it look like it does?
2. Why is mass-accepting a build you haven't reviewed more dangerous than just leaving it red?
3. When reading a diff, what should you look at first — the whole frame, or something else? Why?
4. Sort these into the three-bucket taxonomy: (a) a spinner caught at a different animation frame than baseline, (b) a button's copy changed from "Submit" to "Save" as the PR intended, (c) a sidebar's width shrank by 20px with no related ticket.
5. If you deny a change, what happens to the old baseline?
6. Why is "Chromatic's red on your PR" a bad way to communicate a denial? What should you say instead?
7. Does accepting a change on a feature branch update the baseline everyone else sees on `main`?
8. Name one non-pixel thing that can turn a UI Tests build red.

**Answers:** 1. It permanently replaces the baseline for that story/browser/viewport/mode with the new snapshot — every future build compares against it from now on. 2. Because unreviewed regressions get silently written into the baseline and become invisible — a red build is at least honest that something needs a look; a wrongly-accepted build looks perfectly healthy while hiding a real bug. 3. The highlighted diff region the tool points you to, not the whole frame — it's faster and it's how you catch small real changes that eyeballing a full screenshot misses. 4. (a) noise/flake — fix the story, don't accept or deny yet; (b) intended change — accept; (c) unintended regression — deny and fix the code. 5. It's preserved unchanged — nothing is lost, the denied snapshot just doesn't replace it. 6. It reports tool status instead of the actual visual fact, forcing the author to redo your triage; say what visually broke instead (e.g., "the button lost its top margin"). 7. No — baselines are tracked per branch via Git ancestry; a feature-branch accept isn't a global blessing. 8. A failing interaction test (play function) or an accessibility (axe) violation — either can fail a build with zero pixel difference.

</details>

## TL;DR

Every changed story is a fork: **accept** permanently makes the new render the baseline everything is judged against from now on, or **deny** rejects it as a regression while the old baseline holds. Read diffs by locating the highlighted changed region first, naming the change, and checking it against the commit's intent — then sort into intended (accept), regression (deny and fix), or noise (fix the story, never accept it). Never mass-accept a build you haven't actually reviewed — that's how real regressions get laundered into permanent baselines. Baselines live per branch, not globally. When you deny, tell the author what visually broke, not that "the tool is red." And remember UI Tests cover interactions and accessibility too, not just pixels — a build can fail with nothing visually different at all.
