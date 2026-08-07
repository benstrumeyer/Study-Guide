# Killing flake at the story level
> Make snapshots deterministic so diffs are believable — fixing the story, never accepting the noise.

**Tier:** advanced  |  **Lesson handle:** killing-flake

## Intuition

Imagine a security camera pointed at a doorway. Every night it snaps a photo at exactly midnight, and every morning someone compares last night's photo to tonight's. If the door is exactly the same, no photo, no fuss. If someone painted the door red, the comparison flags it — good, that's the point of the camera.

Now imagine the camera has a slightly-broken shutter that sometimes fires a half-second early and catches a moth mid-flight in front of the lens. Every few nights there's a blurry moth-shaped smudge in the photo, at a different position each time, and the door underneath is completely unchanged. The person reviewing the diff can't tell "moth" from "someone actually changed the door" just by looking. After the third night in a row of moth-smudges, they stop looking closely and just click "accept" without really checking. Two weeks later someone repaints the door a different color, the diff shows up looking exactly like every other moth-night, and it sails through.

That's flake in visual regression testing. Chromatic's whole value proposition is "if the pixels changed, something happened, and a human should look." A **flaky snapshot** breaks that contract — the pixels changed for reasons that have nothing to do with your code. The fix is never to make the human look harder or to click faster. The fix is to remove the moth: make the story render the exact same pixels every single time, so that when a diff does appear, it is trustworthy by construction.

This lesson is about finding and removing every source of non-determinism in a story's rendered output — the six usual suspects — and about knowing the one case where the "fix" isn't the story at all, it's the component.

## What's actually happening

Chromatic's snapshot model, which you met in earlier lessons, rests on one assumption: **the same code, rendered the same way, produces the same pixels.** A story is supposed to be a pure function from `args` (and global context — theme, viewport, mode) to rendered DOM. Given that assumption, a pixel diff is *evidence* — it means either the code changed, or the args changed, or the global context changed. Nothing else.

Flake violates the assumption. It introduces a hidden extra input to the "function" — wall-clock time, a random seed, network latency, whether a font finished downloading before the headless browser took its screenshot — that isn't controlled by the story at all. The rendered output becomes a function of *when* Chromatic happened to press the shutter, not just of *what* the code says.

### The six usual suspects, as an ordered diagnostic

When a story is flaky, walk this list in order — cheapest and most common problems first:

```mermaid
flowchart TD
    A[Snapshot is flaky] --> B{Text/layout shifts<br/>slightly each run?}
    B -->|yes| C[1. Font loading]
    B -->|no| D{Blur/pixelation<br/>in images?}
    D -->|yes| E[2. Image loading]
    D -->|no| F{Element mid-motion,<br/>partial opacity/position?}
    F -->|yes| G[3. Animation/transition]
    F -->|no| H{Timestamp or<br/>relative date text?}
    H -->|yes| I[4. new Date]
    H -->|no| J{Different content<br/>each run, no time pattern?}
    J -->|yes| K[5. Math.random]
    J -->|no| L{Spinner, empty state,<br/>or error banner sometimes?}
    L -->|yes| M[6. Un-stubbed network]
    L -->|no| N[Not one of the six —<br/>investigate the component itself]
```
*Diagnostic order for chasing down a flaky snapshot — cheapest, most common causes first.*

**1. Font loading.** A webfont (Google Fonts, a self-hosted `.woff2`, whatever) doesn't arrive instantly. The browser first paints with a fallback system font — different metrics: different character widths, different line heights — then swaps to the real font once it downloads. If Chromatic's headless browser captures the screenshot *during* that window, you get a snapshot with the fallback font's slightly-wider or slightly-narrower text, which pushes wrapped lines, button widths, and container heights around by a few pixels. Run after run, the swap lands at a different, unpredictable moment relative to the shutter, so the diff is different every time. It looks exactly like a layout regression — nobody would guess "font" from the diff image alone.

**2. Image loading.** Same shape of problem, different asset. An `<img>` tag with a real or slow-resolving `src` may still be loading, or partially loaded and progressively rendering (common with JPEGs), or replaced by a broken-image icon if the request hasn't resolved when the shot is taken. Every capture might catch the image at a different stage of "in."

**3. Animation and transition.** If a component has a CSS transition, a mount animation, a modal that fades in, or a JS-driven animation loop, the *time from render to when Chromatic snaps the screenshot* determines what the pixels look like: fully invisible, half-faded, fully settled — or somewhere on an easing curve that never lands on the same intermediate value twice. Two builds of the identical code can each get an arbitrary point along that curve, and the diff between two arbitrary points looks like constant, meaningless noise.

**4. `new Date()`.** Anything that renders "today," a relative timestamp ("3 minutes ago"), a countdown, or the current year will differ from one CI run to the next simply because time moved on between them. This one is sneaky because it's not really *random* — it's *deterministic but tied to wall-clock time*, which for testing purposes is exactly as bad as randomness, since the story wasn't asked to hold time still.

**5. `Math.random()`.** Anything that shuffles list order, picks a random avatar/color/placeholder, generates a random ID that gets rendered visibly, or drives a randomized animation seed will differ across renders for no other reason than the RNG fired differently.

**6. Un-stubbed network.** If a story fetches from a real endpoint — even a fast, reliable one — the rendered result depends on how long that request takes to resolve relative to the capture, whether the loading state, the success state, or (on a bad day) an error state gets captured, and what the live data actually contained at the moment of the request. A live service is the least controllable dependency you can put in a story, because you don't own its behavior *or* its timing.

### Fonts in depth: why "just wait for the font" isn't the fix, determinism is

The instinct is to add a `setTimeout` or a "wait for fonts" hook and hope the font has loaded by the time the shot fires. That's still racing the clock — it just narrows the window rather than closing it. The actual fix is to make the font state deterministic *before* capture, not probabilistically likely:

- **Preload the font** so the browser fetches it as an eager, blocking-priority resource rather than discovering it lazily while painting the story:

```html
<!-- .storybook/preview-head.html -->
<link
  rel="preload"
  href="/fonts/inter-var.woff2"
  as="font"
  type="font/woff2"
  crossorigin
/>
```

  `.storybook/preview-head.html` is loaded into every story's document head, so this applies globally rather than per-story.

- **Self-host the font** instead of pulling it from a third-party CDN at story-render time — one less network round trip whose timing you don't control, and one less external dependency that can be slow or briefly unavailable when Chromatic's crawler happens to hit it.

- Combine that with CSS that avoids `font-display: swap`'s two-stage paint for anything you're snapshotting — you want the browser to either wait for the real font or fall back to a metrically-similar font, not silently repaint mid-story. (The exact `font-display` value to use is a per-project call; the point is to pick a strategy that yields one deterministic layout, not "whichever one finishes first this run.")

> **Common misconception:** "The diff shows text shifted by two pixels, so a layout dependency must have changed." Two-pixel text shifts with no code change anywhere near typography are the single most common flake fingerprint, and they are font-swap timing almost every time. Check font loading before you go spelunking through the component for a "hidden" layout bug that isn't there.

### Animation and transitions in depth: land in a settled state

A story exists to answer "what does this look like," not "what does this look like at t=340ms into a 400ms ease-out." If a component transitions in on mount, the story needs to force it into its *end* state before Chromatic's shutter fires, or the capture is sampling an arbitrary, non-reproducible instant.

Concretely, that usually means one of:

- Disabling the animation/transition entirely for the story (a prop, a class, or a decorator that sets a "reduced motion" flag the component already respects for accessibility — many components already have this hook because of `prefers-reduced-motion` support, which doubles nicely as your test hook).
- Using a `play` function (interaction testing, covered elsewhere in this guide) to drive the component past the transition and *then* let Chromatic capture — e.g., open the modal, wait for the transition's `transitionend`, then let the snapshot happen.
- For JS-driven animation loops (canvas, WebGL, physics-based motion), pausing the loop at a fixed, known frame for the story rather than letting it free-run.

The common thread: the story should describe a *state*, not a *moment in an ongoing process*. If a design genuinely has multiple meaningful states (closed → opening → open), those are two or three separate stories, each pinned to one settled state — not one story that happens to get caught wherever it happens to be.

### Time and randomness in depth: freeze the clock, seed the dice

The fix for both `new Date()` and `Math.random()` is the same shape: **make the nondeterministic input itself deterministic, at the story or decorator level**, so the rendered output goes back to being a pure function of `args`.

For time, that typically means faking the clock before the component renders — for example with a decorator that installs a fixed-time fake clock (Sinon's `useFakeTimers`, or your test tool's equivalent) for the duration of the story:

```ts
// Button.stories.ts (illustrative shape — check your test tool's current API)
import { useEffect } from 'react';
import { install } from '@sinonjs/fake-timers';

const withFrozenClock = (Story: any) => {
  useEffect(() => {
    const clock = install({ now: new Date('2024-01-01T00:00:00Z') });
    return () => clock.uninstall();
  }, []);
  return Story();
};

export const RelativeTimestamp = {
  decorators: [withFrozenClock],
};
```

For randomness, seed it (use a seeded PRNG instead of `Math.random()` in the code path the story exercises) or stub it outright at the story/decorator level so a call to the random function always returns the same value during a snapshot. Either way, the goal is the same: by the time the story renders, "now" and "random" are fixed constants as far as the component is concerned, not live sources of entropy.

### Network in depth: stub it in the story, don't hope the mock server is fast

A story that talks to a real backend — even a fast, "reliable" staging API — has signed up for two uncontrolled variables: the network's timing (does the spinner or the loaded content get captured?) and the network's content (did someone change the seed data since the last snapshot?). Both make the snapshot a function of something outside your codebase.

The fix is to stub or mock the request at the story level, so the response — and its timing — is authored as part of the story itself, exactly like `args`:

```ts
export const UserProfileLoaded: Story = {
  parameters: {
    mockData: {
      '/api/user/42': { name: 'Ada Lovelace', role: 'Engineer' },
    },
  },
};
```

(The exact mocking mechanism — a network-intercept addon, MSW, a fetch wrapper you control — is a project-level choice; the invariant that matters for Chromatic is that the story's args-plus-mock fully determine what gets rendered, with no live request in the path.) If you want to intentionally snapshot a *loading* state or an *error* state, make those their own explicit stories with a mock that resolves never, or a mock that rejects — don't rely on a live request happening to be slow or happening to fail on the day Chromatic runs.

### The diagnostic distinction: flaky snapshot vs. genuinely nondeterministic component

Everything above assumes the underlying component is fine and the *story* is letting an external variable leak in. That's the common case, and the fix lives entirely in the story/decorator layer — you never touch the component's logic to fix it.

But sometimes the component itself renders differently on every mount even with fixed args, fixed globals, and no external inputs at all — e.g., it generates its own random ID internally with no way to inject one, it reads `Date.now()` deep inside a memoized calculation with no seam to freeze it from outside, or it has an actual race condition in its own effects that produces different DOM depending on scheduling. In that case, no amount of story-level stubbing can fix it, because the nondeterminism is baked into the component's own code, not into how the story exercises it.

The diagnostic question is simple: **can I make this story deterministic using only story/decorator/mock-level tools (freeze time, stub network, force a settled state, preload fonts), or does making it deterministic require changing the component's source?** If it's the former, it's a story-hygiene fix — you're not touching the component. If it's the latter, it's a code fix — the component needs an injectable clock, an injectable ID generator, or a real bug fix for a race condition, and Chromatic has done its job by surfacing that the component's own behavior is unstable.

> **Common misconception:** "This story is flaky, so Chromatic is unreliable here — I'll just deny-then-reaccept until it settles, or set it to skip." Denying a flake at random doesn't fix anything, and skipping the story removes coverage rather than removing the actual nondeterminism. Every flake has one of the six causes (or a genuine component bug); find which one it is and remove it.

### The compounding cost of ignoring this

Flake is not merely an annoyance for one PR. It has two compounding costs across the whole workflow:

1. **It trains reviewers to mass-accept.** If a reviewer sees the same three stories produce "random" moth-smudge diffs every single build, they learn — correctly, given the evidence they're shown — that diffs on those stories are noise. They start clicking "accept all" without inspecting each one closely. That erases the entire value built up in the earlier rungs of this guide: the gap that pixel diffs catch that assertions can't (L01), the discipline of a clean baseline (L02), the careful accept/deny habit (L03), the UI Tests vs. UI Review split (L04), and the CI gating that makes all of this matter on every PR (L05). A trained-to-mass-accept reviewer defeats every one of those, because the gate is only as good as the human decision behind it, and flake corrodes that decision.

2. **It defeats TurboSnap's copy path.** From L06: TurboSnap copies a story's previous snapshot forward as a "turbosnap" (billed at a fraction of a full capture) when the story's files haven't changed. A story that's flaky at the pixel level never stabilizes into "no visual difference from baseline" — every build looks like a new diff against the last one, so it can never cleanly settle into being copied forward the way an unaffected, stable story would. Practically, an unstable story keeps re-capturing (or keeps generating diffs to review) far more than a deterministic one would, working against the exact snapshot-budget savings TurboSnap exists to deliver.

Killing flake, in other words, isn't hygiene for its own sake — it's what keeps the entire pixel-diffing bet (assertions can't see this, but a diff can) actually cashable.

### What Chromatic itself ships toward this problem

You should know these exist, but treat them as "go read the current docs," not as fully specified behavior to memorize — this area moves and the specifics below are deliberately left vague because they aren't verified against a fixed version:

- **SteadySnap** — a flake-reduction feature described on Chromatic's docs as stabilizing rendering by tracking browser activity, freezing dynamic content, and using burst capture. It's a real, named feature worth looking up when you're fighting flake, but don't assume anything about whether it's on by default, opt-in, or configured through a particular key — check the current docs page before you tell a teammate how it behaves.
- A dedicated **flake-filter** docs page also exists. Again — look it up rather than guessing at its mechanics.

These features exist precisely because the six-suspects list above is a known, common failure mode across the whole Chromatic user base, not something specific to any one team's stories. But they are infrastructure that reduces the *symptom*; they don't replace doing the diagnostic work in this lesson, because a component with genuine nondeterminism still needs a code fix no matter how good the platform's stabilization gets.

## The workflow (copy this)

1. **Reproduce locally first.** Run the story in Storybook directly (not through Chromatic) several times, or use your test runner to render it repeatedly. If you can already see the output differ locally, you've confirmed it's not a Chromatic-infrastructure quirk — it's really in the story or component.
2. **Walk the six suspects in order** (see the diagnostic diagram above): fonts → images → animation/transition → `new Date()` → `Math.random()` → network. Cheapest and most common first.
3. **For each suspect that applies, apply the matching fix at the story/decorator level:**
   - Fonts → preload in `.storybook/preview-head.html`, self-host, avoid a two-stage font swap.
   - Images → ensure `src` resolves to a fast, local, or mocked asset; wait for `onLoad` before considering the story "ready" if your tooling supports a ready-signal.
   - Animation/transition → force a settled end-state via prop/class/decorator, or drive past it with a `play` function.
   - `new Date()` → freeze the clock with a decorator for that story.
   - `Math.random()` → stub or seed it for that story.
   - Network → mock the request and its data at the story level; never let a live request into a snapshot.
4. **Re-run and diff against itself.** Render the story repeatedly (locally, or via a few throwaway Chromatic builds) and confirm the output is now byte-for-byte identical each time.
5. **If it's still nondeterministic after all six fixes**, stop treating it as a story problem. Trace the nondeterminism into the component: look for internal, non-injectable use of `Date.now()`, `Math.random()`, unseeded IDs, or scheduling races in effects. That's a code fix, not a story fix — file it and treat the flaky snapshot as a real bug report, not noise to suppress.
6. **Never "fix" flake by denying-then-reaccepting repeatedly, or by skipping the story.** Both remove signal without removing the cause.

## Produce the artifact

A worked example: a `Toast` component that shows a relative timestamp, fades in on mount, and previously fetched its message from a live endpoint.

**Before — flaky on three counts (time, animation, network):**

```tsx
// Toast.stories.tsx (BEFORE)
import type { Meta, StoryObj } from '@storybook/react';
import { Toast } from './Toast';

const meta: Meta<typeof Toast> = { component: Toast };
export default meta;
type Story = StoryObj<typeof Toast>;

export const Default: Story = {
  args: {
    // Toast internally calls `new Date()` to render "just now" / "2m ago"
    // Toast internally fetches `/api/latest-message` on mount
    // Toast fades in over 300ms via CSS transition on mount
  },
};
```

**After — all three suspects removed at the story/decorator level:**

```tsx
// Toast.stories.tsx (AFTER)
import type { Meta, StoryObj } from '@storybook/react';
import { install } from '@sinonjs/fake-timers';
import { useEffect } from 'react';
import { Toast } from './Toast';

const withFrozenClock = (StoryFn: any) => {
  useEffect(() => {
    const clock = install({ now: new Date('2024-01-01T00:00:00Z') });
    return () => clock.uninstall();
  }, []);
  return StoryFn();
};

const meta: Meta<typeof Toast> = {
  component: Toast,
  decorators: [withFrozenClock],
  parameters: {
    // Stub the network call so the message is fixed, story-authored data
    mockData: {
      '/api/latest-message': { message: 'Changes saved.', createdAt: '2024-01-01T00:00:00Z' },
    },
  },
};
export default meta;
type Story = StoryObj<typeof Toast>;

export const Default: Story = {
  args: {
    // Force the settled, post-transition state instead of letting Chromatic
    // catch an arbitrary point mid-fade
    reduceMotion: true,
  },
};
```

```html
<!-- .storybook/preview-head.html -->
<link rel="preload" href="/fonts/inter-var.woff2" as="font" type="font/woff2" crossorigin>
```

Every source of "different pixels, same code" has now been pinned: the clock is frozen so the relative timestamp is constant, the network response is mocked so the message text is constant, `reduceMotion` forces the settled end-state so no transition frame is ever captured mid-flight, and the font is preloaded so text metrics don't shift between a fallback and swapped-in webfont. What Chromatic captures now is a pure function of `args` — exactly the assumption the whole tool depends on.

## Pitfalls

- **Papering over flake with `--auto-accept-changes` on the affected branch.** That doesn't fix determinism, it just silences the review — the next *real* regression on that story will auto-accept right along with the noise.
- **"Waiting a bit longer" instead of forcing a state.** A longer `setTimeout` before capture narrows the flaky window but doesn't close it; CI machines are variable-speed, and "usually long enough" becomes "occasionally not long enough" again under load.
- **Fixing time or randomness globally in a way that breaks other tests.** A global monkey-patch of `Date` or `Math.random` across your whole test suite can have side effects far outside the one flaky story. Prefer scoping the fix to the decorator/story, not to a global override that outlives the render.
- **Treating a component-level race condition as a "just flaky, add it to the skip list" problem.** If the component genuinely renders different DOM on identical inputs across mounts, that's very likely to bite users too, not just your snapshot tool — Chromatic caught something real.
- **Assuming SteadySnap or the flake-filter will make the six-suspects diagnostic unnecessary.** They reduce symptoms at the infrastructure layer; they are not a substitute for making a given story's render actually deterministic, and you should still fix the root cause you can identify.
- **Forgetting that a mocked network call still needs to be *complete* enough to render the real DOM shape.** A half-stubbed response that leaves some field `undefined` can trigger a different conditional render branch than production data would — that's not flake, but it is a related "story doesn't represent reality" trap worth watching for while you're in this code.

## Terms used

- **Flaky snapshot** — a story whose captured pixels differ between runs despite no change to the code being tested; caused by an uncontrolled external input leaking into the render (time, randomness, network, font/image loading, animation timing).
- **Genuinely nondeterministic component** — a component that renders different output on repeated mounts even with fixed args and no external variables, because the nondeterminism is inside its own logic (unseeded ID generation, internal unfrozen clock reads, a real scheduling race). Requires a code fix, not a story fix.
- **Settled state** — the end-state of an animation or transition, after all motion has completed; the state a story should capture instead of an arbitrary in-between frame.
- **Freeze the clock** — replacing the real system clock with a fixed, fake one for the duration of a story's render so any `Date`-derived output is constant.
- **Seed / stub randomness** — forcing a random-number source to return a fixed, known value (or a reproducible sequence) during a story so random-derived output is constant.
- **`.storybook/preview-head.html`** — a Storybook config file whose contents are injected into the `<head>` of every story's rendered document; used here to preload fonts.
- **SteadySnap** — a named Chromatic flake-reduction feature (stabilizes rendering via activity-tracking, dynamic-content freezing, and burst capture); check current docs for exact behavior.
- **Flake-filter** — a separate Chromatic docs page/feature addressing flake; check current docs for exact behavior.

## Going deeper

- [L01 — the gap assertions cannot see](./L01-the-gap-assertions-cannot-see.md) — why pixel diffs matter enough to be worth this effort to keep clean.
- [L02 — first build and the baseline](./L02-first-build-and-the-baseline.md) — what a baseline is and why a flaky story can never cleanly earn one.
- [L03 — accept, deny, and the anatomy of a diff](./L03-accept-deny-and-the-diff.md) — the review habit flake corrodes when reviewers learn to mass-accept.
- [L06 — TurboSnap and the snapshot budget](./L06-turbosnap-and-the-snapshot-budget.md) — why a story that never stabilizes never earns the cheap "copied" snapshot.
- For interaction-driven ways to land a component in a settled state (`play` functions), see the [testing-library guide](../../testing-library/_index.md).
- For broader test-flake concepts and quarantine strategies outside of visual testing, see the [testing-strategy guide](../../testing-strategy/_index.md) and the [testing-in-ci guide](../../testing-in-ci/_index.md).

## Check yourself

<details>
<summary>Try to answer from memory before expanding.</summary>

1. Name the six usual suspects for a flaky snapshot, in the order you'd check them.
2. Why does a late-swapping webfont cause a layout-shaped diff, and what's the actual fix (not "wait longer")?
3. What's wrong with capturing a snapshot mid-transition, and how do you land a story in a settled state instead?
4. What's the difference between "freeze the clock" and "just don't render a date"? Why is freezing usually the better fix?
5. Why does stubbing network at the story level matter even if the real endpoint is fast and "basically always works"?
6. What is the precise distinction between a flaky snapshot and a genuinely nondeterministic component — and why does that distinction determine whether you touch the story or the component's source?
7. Name the two compounding costs of leaving flake unfixed, and connect each one to an earlier lesson in this guide.
8. What does Chromatic ship toward this problem, and why should you look up its current behavior rather than assume specifics?

</details>

## TL;DR

A story is supposed to be a pure function of its args — same code, same render, every time — and Chromatic's whole diff-review contract depends on that being true. Flake breaks it by letting an uncontrolled input (font-swap timing, image loading, animation/transition timing, `new Date()`, `Math.random()`, or a live network call) leak into the rendered pixels. Walk the six suspects in that order, and fix each one at the story/decorator level: preload fonts instead of hoping they arrive in time, force animations into a settled end-state, freeze the clock, seed or stub randomness, and mock network requests so the response and its timing are story-authored. If a story is still nondeterministic after all six fixes, the nondeterminism lives in the component itself — that's a code fix, not a story fix. Left unaddressed, flake trains reviewers to mass-accept (erasing the value of L01-L06) and defeats TurboSnap's cheap copy-path (undermining L06's snapshot-budget savings). Chromatic ships its own mitigations — SteadySnap and a flake-filter feature — worth looking up in current docs, but they don't replace doing this diagnostic work yourself.
