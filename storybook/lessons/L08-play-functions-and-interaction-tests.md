# Play functions, interaction tests, and the test runner
> Turning stories into assertions with play functions, and choosing the right runner now that the Vitest addon has superseded the test runner.

**Tier:** Advanced  |  **Lesson handle:** play-functions-and-interaction-tests

## Intuition

Every story you've written so far is a diorama. It sits there rendered, looking correct, and you — a human — walk up, look at it, maybe wiggle a control, and decide "yep, that's right." That's real value. But it doesn't scale, and it doesn't run in CI at 2am when someone merges a change that breaks the delete button.

A **play function** is what happens when you hand the diorama a tiny robot arm. After the story renders, the robot arm reaches in, finds the delete button, clicks it, waits for the confirmation modal, types "yes" into a field, clicks confirm, and then checks that the item actually disappeared. If any of those steps fail, the story fails — not silently, but with a red X in the sidebar and a paused screenshot of exactly where the arm got stuck.

The important mental shift: **the story stops being just a rendering fixture and becomes a rendering fixture *and* a test**. You get both from one artifact. That's the whole pitch of interaction testing in Storybook — you're not writing a separate test file that re-mounts the component with different plumbing; you're attaching behavior directly to the same story a designer clicks through in the sidebar.

The second half of this lesson is less romantic but just as consequential: which tool actually *runs* these play functions in CI, headlessly, and reports pass/fail? For years the answer was `@storybook/test-runner`, a Playwright-based runner that opened your built Storybook in a real browser. That tool now carries an explicit **superseded** notice in its own docs. The current path is `@storybook/addon-vitest` (renamed from `@storybook/experimental-addon-test`, stabilized in Storybook 9), which runs your stories as Vitest tests instead. Picking the wrong one for your project's build tooling is an easy way to burn an afternoon, so we'll draw that decision tree out explicitly for Angular specifically, because Angular is mid-migration between two renderer packages and the "right" runner depends on which one you're on.

## What's actually happening

### The anatomy of a play function

A play function is a property on the story object, sitting right next to `args` and `render`. Storybook calls it after the story mounts, and hands it a context object containing (among other things) `canvasElement` — the DOM node the story rendered into.

```ts
import type { Meta, StoryObj } from '@storybook/angular';
import { expect, userEvent, within, fn } from 'storybook/test';
import { ConfirmDeleteButton } from './confirm-delete-button.component';

const meta: Meta<ConfirmDeleteButton> = {
  component: ConfirmDeleteButton,
};
export default meta;

type Story = StoryObj<ConfirmDeleteButton>;

export const DeletesOnConfirm: Story = {
  args: {
    onDeleted: fn(), // a spy — see below
  },
  play: async ({ canvasElement, args }) => {
    const canvas = within(canvasElement);

    await userEvent.click(canvas.getByRole('button', { name: /delete/i }));
    await userEvent.click(canvas.getByRole('button', { name: /confirm/i }));

    await expect(args.onDeleted).toHaveBeenCalled();
    await expect(canvas.queryByText(/item deleted/i)).toBeInTheDocument();
  },
};
```

Notice the shape of that recipe: **query, act, assert.**

- `within(canvasElement)` scopes your queries to *this story's* rendered DOM, not the whole document — important once you have dozens of stories mounted in a test run.
- `userEvent` fires realistic browser events (a real `click`, a real sequence of `keydown`/`keypress`/`input` for typing) rather than synthetic React/Angular-internal triggers, so your play function exercises the same event path a real user would.
- `expect` is the assertion library — jest/vitest-flavored matchers like `toBeInTheDocument`, `toHaveBeenCalled`, `toHaveTextContent`.
- `fn()` wraps a value in a spy so you can later assert it was called, and with what.

> **Common misconception:** "Play functions are Storybook's version of unit tests, so I don't need a separate test file." Not quite — see the boundary section below. Play functions test *integrated, rendered behavior through the DOM*; they are closer to component-level integration tests than to isolated unit tests of a pure function or a service.

### The current import surface — and why it moved

Every symbol above — `expect`, `userEvent`, `within`, `fn` — comes from one package: `storybook/test`. Not `@storybook/test`. That's the detail that trips people up when they're pattern-matching off a blog post or a Stack Overflow answer from 2024.

Here's the timeline you need to hold in your head: Storybook went through a broad de-scoping of its import surface where framework-agnostic testing utilities moved from the old `@storybook/*` scoped-package naming into a flatter `storybook/*` namespace (the same wave that moved `storybook/actions`, `storybook/viewport`, `storybook/highlight`, and the manager/preview/theming internals). The **old `@storybook/test` package is frozen at version 8.6.15** — it still exists on the registry, it will still resolve, but it will never receive another fix. If you `npm install @storybook/test` today in a 10.x project, you're pinning yourself to dead code that happens to still type-check.

```ts
// OLD — do not use in a current project. Frozen at 8.6.15.
import { expect, userEvent, within, fn } from '@storybook/test';

// CURRENT
import { expect, userEvent, within, fn } from 'storybook/test';
```

The mental model: `storybook/test` is not "a new competing package," it's the same functionality relocated to be a peer of the `storybook` core package rather than a separately-versioned scoped dependency. Grep your codebase for `@storybook/test` imports whenever you touch a story file — that grep alone is a fast drift detector.

### `fn()` as the Angular `@Output()` bridge

This is the piece that actually matters for Angular authors, because Angular's event model doesn't map onto React's the way it's usually explained.

In React-flavored Storybook docs, `fn()` is usually shown wrapping a callback prop — `onClick: fn()` — and you assert the prop function got called. Angular components don't take callback props; they emit through `@Output() someEvent = new EventEmitter<T>()`, and a story's `args` map onto a component's inputs *and outputs* (per the framework's own docs — args are described as "equivalent to React props, Angular inputs and outputs"). So the recipe is: wrap the arg that corresponds to the component's output binding in `fn()`, let Storybook's Angular renderer wire it up as the event handler, trigger the interaction, and assert on the spy.

```ts
export const EmitsOnDelete: Story = {
  args: {
    itemDeleted: fn(), // maps to (itemDeleted)="itemDeleted($event)" in the generated template
  },
  play: async ({ canvasElement, args }) => {
    const canvas = within(canvasElement);
    await userEvent.click(canvas.getByRole('button', { name: /delete/i }));

    await expect(args.itemDeleted).toHaveBeenCalledTimes(1);
    await expect(args.itemDeleted).toHaveBeenCalledWith(
      expect.objectContaining({ id: 42 })
    );
  },
};
```

This is the same "spy on the callback, click the thing, assert the spy" shape you'd use for a React `onDelete` prop — the only Angular-specific wrinkle is remembering that the arg you're spying on corresponds to an `@Output()`, and the value it's called with is whatever your `EventEmitter<T>().emit(payload)` passed through.

### Interactions is core now — and where to watch it happen

If you've been reading older tutorials, you may have seen a step: "install `@storybook/addon-interactions`." Skip that instruction. Interaction testing — the play function mechanism itself, and the **Interactions panel** in the Storybook UI — is **core functionality as of Storybook 9+ and remains so in 10.x**, not a separate addon you opt into. It merged into core the same way `actions`, `controls`, `viewport`, `backgrounds`, and several other former-essentials addons did.

What you get for free, with zero install: open any story with a `play` function, and Storybook's UI shows an **Interactions panel** alongside Controls, Actions, and Docs. It lists every step your play function executed — each `userEvent.click`, each `expect` — as a row. Click a row and Storybook rewinds the DOM to that exact moment in the interaction sequence, so if step 4 of 6 is where things went sideways, you're looking at the actual broken DOM state at step 4, not guessing from a stack trace. Failed steps show red with the assertion's expected-vs-actual diff inline. This is the single best debugging loop interaction testing offers — it turns "why did my test fail" from a print-statement hunt into a visual scrub bar.

```mermaid
sequenceDiagram
    participant Story as Story render
    participant Play as play() function
    participant DOM as canvasElement
    participant Panel as Interactions panel
    Story->>Play: mounted, context passed in
    Play->>DOM: userEvent.click(deleteButton)
    DOM-->>Panel: step 1 recorded
    Play->>DOM: userEvent.click(confirmButton)
    DOM-->>Panel: step 2 recorded
    Play->>DOM: expect(onDeleted).toHaveBeenCalled()
    DOM-->>Panel: step 3 recorded (pass/fail)
```
*A play function's steps stream into the Interactions panel as they execute, each one scrubbable.*

### The runner decision: Vitest addon vs. test-runner

This is the fact you cannot get from vibes — you have to know the current state of two specific packages.

**`@storybook/test-runner`** is the older mechanism. It's a Jest/Playwright-based CLI that takes your *built* Storybook (a static output directory), launches a real headless browser against it, walks every story, executes every play function, and reports pass/fail as a normal test suite — which is exactly why it plugs cleanly into any CI pipeline that already runs `jest`-shaped output. Its current published version is 0.24.4, and its own documentation now carries an explicit notice: **"the test runner has been superseded by the Vitest addon."** That's not a subtle deprecation buried in a changelog — it's stated in the docs themselves.

**`@storybook/addon-vitest`** is the current path. It was previously named `@storybook/experimental-addon-test`, and was renamed and stabilized as `@storybook/addon-vitest` in the Storybook 9 line. Instead of spinning up a separate browser-automation harness, it turns your stories into Vitest test files, running through Vitest's own runner — meaning interaction tests, unit tests, and (via `sb.mock` automocking — more below) mocked modules all live in the same test-running pipeline, the same watch mode, the same coverage report. Minimum supported Vitest is version 3; Vitest 4 became supported as of Storybook 10.

The decision tree, stated plainly:

```mermaid
flowchart TD
    A[New play-function work] --> B{Which build tooling?}
    B -->|Vite-powered framework| C[Use @storybook/addon-vitest]
    B -->|Webpack-powered framework| D{Migrating soon?}
    D -->|Yes, planning Vite move| C
    D -->|No, staying on Webpack| E["@storybook/test-runner still works, but is officially superseded — expect it to lag"]
```
*The Vitest addon is the recommended path everywhere it can run; the test-runner is the fallback, not the default.*

### What this means concretely for Angular

This is where the two-package Angular situation from earlier lessons stops being a footnote and starts being load-bearing.

- **If you're on `@storybook/angular` (the Webpack-based package)** — your Storybook build pipeline is Webpack, full stop. The Vitest addon's story-to-test transform leans on the Vite pipeline for speed and module handling; it is explicitly recommended *for Vite-powered frameworks*. On a Webpack-based Angular project you are, practically, in the `@storybook/test-runner` lane — it doesn't care what bundler built your static Storybook output, because it drives a real browser against the already-built site. Your play functions still work identically; what differs is which tool executes them in CI.
- **If you're on `@storybook/angular-vite`** — you're Vite-powered (through the AnalogJS Vite plugin), which puts you squarely in the addon-vitest lane the ecosystem is optimizing for. This is one of the concrete reasons the framework docs recommend migrating to `angular-vite` for newer Angular versions: not just faster dev-server rebuilds, but landing on the test-running path that isn't carrying a superseded notice.

Put bluntly: if you inherit a Webpack-based `@storybook/angular` repo with a healthy `@storybook/test-runner` setup already wired into CI, that is not automatically "wrong" or something to rip out today — it still functions, and the docs don't say it's been removed, only superseded. But if you're setting up interaction testing *fresh*, or scoping an upgrade, treat "which package are we on" as the fork in the road that answers "which runner do we install."

### Storybook Test, the bigger unified picture

Play functions and the runner choice are pieces of a larger story Storybook calls **Storybook Test** — a Vitest-powered testing surface introduced in v9 that treats one story as the input to three different kinds of check at once:

- **Interaction** — the play function mechanics covered above.
- **Accessibility** — axe-core violations, the same engine the accessibility addon (covered in the previous lesson) surfaces, now runnable as part of the same automated pass rather than only a manual sidebar check.
- **Visual** — Chromatic snapshot comparison sitting on top, catching pixel-level regressions interaction and a11y checks structurally cannot.

Alongside this, Storybook 9 introduced the **Test Widget** in the UI — a panel offering watch mode (tests re-run as you edit), coverage reports, and story generation/editing directly from the interface. The framing to hold onto: one story, three lenses, one Vitest-powered execution path — rather than three disconnected tools you have to wire together yourself.

### The boundary: what interaction tests catch, what they don't

This is worth being precise about, because it's easy to over- or under-invest in play functions once you have them.

**What interaction tests catch that a typical unit test does not:** they exercise your component *rendered, wired into whatever decorators and providers your story sets up, receiving real DOM events*. A unit test of an Angular service method proves the method returns the right value for given inputs — it says nothing about whether the button that's supposed to call that method actually has a click handler bound to it, whether that handler is on the right element, or whether the two Angular inputs your template depends on are still being passed through correctly after someone refactored `moduleMetadata`. Interaction tests catch wiring regressions: the disconnected click handler, the swapped label, the confirm dialog that stopped rendering because a decorator broke.

**What interaction tests do not catch:** They don't tell you the button is the wrong shade of blue, that padding drifted 4px, or that a font failed to load — visual regressions live outside the DOM-structure/assertion world interaction tests operate in, however did they render "correctly" in terms of structure and behavior. That's the province of **visual regression testing** — Chromatic, sitting as the third lens in Storybook Test above interaction and accessibility. Interaction tests also don't validate business logic in isolation the way a focused unit test of a pure function does — if your `calculateDiscount()` function has an off-by-one, a play function clicking through a checkout flow might still pass if the visible price happens to look plausible; a unit test asserting `calculateDiscount(100, 0.1) === 90` catches it directly and far faster.

The practical rule of thumb: unit tests for logic, interaction tests for "does this component's rendered behavior do what its args promise," visual regression for "does it still look right." Each catches a different shape of bug; none subsumes the others.

### Module automocking with `sb.mock`

Storybook 10.0 introduced **module automocking** via a new `sb.mock` API, explicitly modeled on Vitest's `vi.mock`. The direction it points at: instead of manually constructing fake versions of a service or HTTP client and threading them through `moduleMetadata` providers for every story that needs an isolated component, you'll be able to declare "mock this module" and have Storybook substitute it — working across both Vite and Webpack builders, and in both dev mode and static production builds.

Treat this as the mocking direction to know about, not a recipe to copy verbatim yet — the exact call signature isn't nailed down here, and getting it wrong in a lesson is worse than leaving it directional. When you reach for it in a real project, check the current `sb.mock` docs for the exact shape before writing it into a story.

## The workflow (copy this)

1. **Confirm your import source.** Every play-function file imports `expect`, `userEvent`, `within`, `fn` from `storybook/test` — never `@storybook/test`.
2. **Write the story's `args` first**, including a `fn()`-wrapped arg for any `@Output()` you intend to assert on.
3. **Scope your queries** with `within(canvasElement)` at the top of the play function — don't query the raw `document`.
4. **Drive the interaction with `userEvent`** — click, type, tab — in the same order a real user would.
5. **Assert with `expect`**, both on visible DOM state (`toBeInTheDocument`, `toHaveTextContent`) and on your `fn()` spies (`toHaveBeenCalled`, `toHaveBeenCalledWith`).
6. **Open the story in Storybook's UI and check the Interactions panel** — step through it to confirm each recorded step is what you expected before you trust the green check.
7. **Decide your runner based on your Angular package**: `@storybook/angular-vite` → install and configure `@storybook/addon-vitest` (Vitest 3+, Vitest 4 supported as of SB10). `@storybook/angular` (Webpack) → `@storybook/test-runner` remains the working option, understanding it's officially superseded and not where new investment is going.
8. **Wire the chosen runner into CI** so play functions gate merges, not just local sidebar clicks.
9. **Layer visual regression (Chromatic) on top** for the class of bug interaction tests structurally can't see — don't try to make play functions do double duty as pixel checkers.

## Produce the artifact

A CSF3 story file with a play function testing an Angular component's emitted output, using the current import surface:

```ts
// confirm-delete-button.stories.ts
import type { Meta, StoryObj } from '@storybook/angular';
import { expect, userEvent, within, fn } from 'storybook/test';
import { ConfirmDeleteButton } from './confirm-delete-button.component';

const meta: Meta<ConfirmDeleteButton> = {
  component: ConfirmDeleteButton,
  args: {
    label: 'Delete item',
  },
};
export default meta;

type Story = StoryObj<ConfirmDeleteButton>;

export const Default: Story = {};

export const DeletesOnConfirm: Story = {
  args: {
    itemDeleted: fn(),
  },
  play: async ({ canvasElement, args }) => {
    const canvas = within(canvasElement);

    await userEvent.click(canvas.getByRole('button', { name: /delete item/i }));
    await expect(canvas.getByText(/are you sure/i)).toBeInTheDocument();

    await userEvent.click(canvas.getByRole('button', { name: /confirm/i }));

    await expect(args.itemDeleted).toHaveBeenCalledTimes(1);
    await expect(canvas.queryByText(/are you sure/i)).not.toBeInTheDocument();
  },
};
```

Package-level decision recorded alongside it, in your project notes or `README`:

```md
Runner: this repo is on `@storybook/angular-vite`, so interaction tests run
through `@storybook/addon-vitest` (Vitest 3+). Do not add
`@storybook/test-runner` — it's superseded and unnecessary on a Vite-powered
framework.
```

## Pitfalls

- **Importing from `@storybook/test` instead of `storybook/test`.** It'll still resolve (frozen at 8.6.15) and mislead you into thinking everything's current when it's quietly stale.
- **Installing `@storybook/addon-interactions`.** It doesn't need installing — interactions is core in 9+/10.x. If a tutorial tells you to install it, the tutorial predates the merge.
- **Querying `document` instead of scoping with `within(canvasElement)`.** Works fine with one story mounted, breaks or gives false positives once multiple stories are on screen (e.g., during a full test-runner sweep).
- **Forgetting `await` on `userEvent` and `expect` calls.** Both are async; a play function that doesn't await its steps will report false passes because assertions run before the click has actually settled.
- **Wrapping the wrong arg in `fn()` for an Angular output.** The spy needs to be the arg name matching the `@Output()` binding, not an arbitrary prop — check what `moduleMetadata`/the component's `@Output()` name actually is before wiring the story.
- **Installing `@storybook/test-runner` by default out of habit.** Check which Angular package (`@storybook/angular` vs `@storybook/angular-vite`) you're on first; installing the test-runner on a Vite-powered project skips the tool the ecosystem is actually investing in.
- **Treating a passing interaction test as proof the UI "looks right."** It proves the DOM structure and event wiring behave as asserted — nothing about pixels, layout, or color. That's Chromatic's job.
- **Writing a play function so long it replaces your whole E2E suite.** Interaction tests are component-level, not full-flow browser tests; if a play function is orchestrating five components and three routes, it's grown past what this tool is for.

## Terms used

- **Play function** — a function attached to a story that runs after render, used to drive and assert on the story's behavior.
- **`storybook/test`** — the current package exporting `expect`, `userEvent`, `within`, `fn` for use in play functions; supersedes the frozen `@storybook/test` (8.6.15).
- **`userEvent`** — fires realistic, sequenced DOM events (click, type, tab) rather than synthetic single-event triggers.
- **`within(canvasElement)`** — scopes DOM queries to the current story's rendered subtree.
- **`fn()`** — wraps a value as a spy so a play function can assert it was called and with what arguments; used on Angular `@Output()`-bound args to assert emissions.
- **Interactions panel** — the Storybook UI panel (core, not an addon) listing and letting you scrub through each recorded play-function step.
- **`@storybook/test-runner`** — Playwright/Jest-based CLI that runs play functions against a built, static Storybook in a real headless browser; superseded per its own docs (currently 0.24.4).
- **`@storybook/addon-vitest`** — the current Vitest-powered test-running addon (renamed from `@storybook/experimental-addon-test`, stabilized in v9); recommended on Vite-powered frameworks; minimum Vitest 3, Vitest 4 supported as of Storybook 10.
- **Storybook Test** — the v9+ unified testing story spanning interaction, accessibility (axe-core), and visual (Chromatic) checks on the same story, plus the Test Widget (watch mode, coverage).
- **`sb.mock`** — Storybook 10.0's module automocking API, modeled on Vitest's `vi.mock`, working across Vite/Webpack builders and dev/static builds.

## Going deeper

- [Documentation designers and PMs actually read](./L06-documentation-autodocs-and-mdx.md) — the docs half of what a story produces, alongside the test half covered here.
- [The accessibility addon](./L07-the-accessibility-addon.md) — the axe-core lens that Storybook Test runs alongside interaction and visual checks.
- [Inheriting and upgrading a drifted Storybook](./L09-inheriting-and-upgrading-a-drifted-storybook.md) — for when you land in a repo still wired to `@storybook/test-runner` or the frozen `@storybook/test` import and have to decide whether/how to move it.
- [Running Storybook as a governed product](./L10-storybook-as-a-governed-product.md) — where CI gating on interaction tests fits into a broader ownership model.
- For Vitest fundamentals underneath the addon, see [testing-strategy](../../testing-strategy/_index.md) and [testing-in-ci](../../testing-in-ci/_index.md).
- For the DOM-querying idioms `within`/`userEvent` are built on, see [testing-library](../../testing-library/_index.md).

## Check yourself

<details>
<summary>Try to answer before expanding.</summary>

1. What three-step shape does a typical play function follow, and what do `within`, `userEvent`, and `expect` each contribute to it?
2. Why does `import { fn } from '@storybook/test'` in a fresh 10.x project count as a code smell even though it still compiles?
3. You're spying on an Angular component's output binding to assert it fired. What do you wrap it in, and where does that wrapped value need to live in the story object?
4. True or false: you need to `npm install @storybook/addon-interactions` before play functions will show up in the Storybook UI. Why or why not?
5. A repo is on `@storybook/angular` (Webpack) with a working `@storybook/test-runner` CI job. Is that setup "wrong"? What would push you toward `@storybook/addon-vitest` instead?
6. Give one bug an interaction test would catch and one it would not. What tool catches the one it misses?
7. What does `sb.mock` take its inspiration from, and what's the current honest state of what you know about its exact API?

</details>

## TL;DR

Play functions turn a story into an assertion by running after render and driving the DOM with `userEvent`, scoped with `within(canvasElement)`, checked with `expect` — all imported from `storybook/test`, not the frozen `@storybook/test`. Wrap Angular `@Output()`-bound args in `fn()` to assert emissions. Interactions is core in 9+/10.x — no addon install needed — and the Interactions panel lets you scrub through failing steps visually. For running these headlessly in CI, `@storybook/addon-vitest` (renamed from `@storybook/experimental-addon-test`, min Vitest 3, Vitest 4 supported as of SB10) is the current recommended path, especially on Vite-powered frameworks; `@storybook/test-runner` (0.24.4) still works but is explicitly superseded in its own docs. On Angular specifically: `@storybook/angular-vite` projects fit the Vitest-addon lane cleanly, while Webpack-based `@storybook/angular` projects are more naturally in test-runner territory unless mid-migration. Interaction tests catch wiring and behavior regressions that unit tests miss, but not visual ones — that's Chromatic's job, stacked as the third lens in Storybook Test alongside interaction and axe-core accessibility checks. Module automocking via `sb.mock` (10.0, modeled on `vi.mock`) is the mocking direction to watch, not yet a settled recipe.
