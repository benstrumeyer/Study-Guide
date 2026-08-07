# TurboSnap and the snapshot budget
> Cut cost and wall-clock with TurboSnap, then learn the harder skill — knowing exactly when it silently falls back to a full rebuild.

**Tier:** intermediate  |  **Lesson handle:** turbosnap-budget

## Intuition

Imagine a warehouse that photographs every product on the shelf every single day, just in case something changed overnight. That's what Chromatic does by default: every story, every browser, every viewport, every mode, snapshotted fresh on every build. It's thorough. It's also wasteful, because most nights nothing moved on most shelves.

TurboSnap is the warehouse manager who says: "Let's check the delivery log first. If nothing came in for aisle 7, don't re-photograph aisle 7 — just re-use yesterday's photo." That's the whole idea. Chromatic looks at what actually changed in your commit, figures out which stories could possibly be affected, snapshots only those, and copies the rest forward from the last approved baseline.

The catch — and this is the part that separates people who use TurboSnap from people who understand it — is that "the delivery log" isn't always clean. Sometimes something changed that the manager can't cleanly attribute to one aisle. A new store-wide policy. A change to the loading dock everyone uses. When that happens, the only safe move is to re-photograph the whole warehouse. TurboSnap has a specific, checkable list of situations where it makes exactly that call: a full rebuild. If you don't know that list, TurboSnap looks "broken" — you added --only-changed, and yet CI shows the same duration and the same 1.0-per-snapshot billing as before. It isn't broken. It's being careful. This lesson is about reading its caution correctly instead of fighting it.

## What's actually happening

TurboSnap is enabled with a flag: `--only-changed` on the CLI, or `onlyChanged: true` in `chromatic.config.json`. Flip it on and Chromatic stops treating every build as "snapshot everything." Instead, for each commit it does two things:

1. **Reads Git history** to find what files actually changed between this commit and the last one Chromatic has a baseline for.
2. **Walks the bundler's dependency graph** — Webpack's or Vite's, whichever builds your Storybook — to trace, from each story file, everything that story file imports, transitively.

If a changed file is *not* reachable from a given story's import trace, TurboSnap concludes that story's rendered output could not possibly have been affected by this commit. So instead of capturing a fresh render in a cloud browser, it **copies the existing snapshot from the baseline build** and reuses it as this commit's result for that story.

That's the entire mechanism: Git diff tells you *what* changed, the dependency graph tells you *who could care*. Stories that nobody who changed anything could affect get a copy-paste instead of a photo shoot.

```mermaid
flowchart TD
    A[Commit pushed] --> B[Git diff vs last baseline commit]
    B --> C[Walk Webpack/Vite dependency graph from each story]
    C --> D{Is a changed file reachable from this story's imports?}
    D -->|Yes| E[Capture new snapshot in cloud browser]
    D -->|No| F[Copy snapshot from baseline]
    E --> G[Bills 1.0 snapshot]
    F --> H[Bills 0.2 snapshot]
```
*TurboSnap's decision per story: trace reachability, then capture or copy.*

### The billing asymmetry — this is why you'd bother

A captured snapshot — the story was actually re-rendered and re-photographed in a real browser — bills as **1 snapshot**. A copied TurboSnap result — the story was skipped and its last baseline image reused — bills as **0.2 of a snapshot**. That 5x discount is the entire financial case for TurboSnap. It's also the lever you can use to *predict*, before you ever run a build, roughly how much a given change is going to save you.

Ask yourself: of all the stories in this Storybook, how many are actually reachable from what I changed?

- **You tweaked a leaf component's CSS** — a `Button` used in 40 stories across the app, but you only touched `Button.module.css` and nothing else. TurboSnap traces from every story back through its imports; only stories that import `Button` (directly or transitively) get recaptured. If `Button` is used in 40 of your 500 stories, you just paid roughly `40 × 1.0 + 460 × 0.2 = 40 + 92 = 132` "billed snapshots" instead of `500 × 1.0 = 500`. That's a real, large saving — this is the case TurboSnap is built for.
- **You bumped a dependency in `package.json`** (with the lockfile updated correctly) that half your components import, or you touched a truly shared utility (a design-system primitive, a global hook, a base layout component) — now hundreds of stories trace back to that one changed file. TurboSnap still runs, but nearly everything gets recaptured anyway, so you're paying close to the full 500 × 1.0 regardless. The optimization didn't fail; the change genuinely touched almost everything, so there was nothing to save.
- **Broad refactors** — renaming a widely-imported type, restructuring a shared context provider, touching a top-level layout — behave the same way: wide blast radius in the dependency graph means TurboSnap correctly recaptures almost everything.

So the mental model to carry forward: **TurboSnap's savings scale inversely with how many stories transitively depend on what you changed.** Small, leaf-level changes save a lot. Deep, shared, foundational changes save little — not because TurboSnap is broken, but because the honest answer really is "yes, this could affect nearly everything."

> **Common misconception:** "TurboSnap didn't save me anything, so it must not be working." Often the truer statement is "this commit's dependency graph really does touch nearly every story," and a full-cost build is the *correct*, honest result — not a TurboSnap failure. Before assuming breakage, ask what you changed and how many stories import it, not just what percentage got copied.

### The "up to ~80%" figure — treat it as marketing, not a promise

Chromatic's own materials describe TurboSnap as capable of reducing snapshot usage by **up to ~80%**. Notice the framing: "up to." That's a ceiling observed somewhere, under some mix of narrow, leaf-level changes, in some repo. It is not a guarantee about your repository, your team's commit patterns, or your component architecture. A team that mostly ships small, isolated component tweaks might regularly land near that number. A team whose day-to-day work touches shared design-system primitives, global state, or app-wide layout will see much less, build to build.

Quote the figure to set expectations honestly — "Chromatic's docs describe up to ~80% snapshot reduction" — but never restate it as "you'll save 80%" for a specific reader's repo, and never invent a more precise number of your own. If someone asks "how much will TurboSnap save us," the correct answer is "it depends on how localized your changes are — let's look at a few recent commits' dependency graphs," not a number pulled from marketing copy.

## The workflow (copy this)

**1. Enable it.**

CLI flag:
```bash
npx chromatic --project-token <token> --only-changed
```

Or in `chromatic.config.json` (camelCase, since config-file keys mirror CLI flags in camelCase form):
```json
{
  "projectToken": "<token>",
  "onlyChanged": true
}
```

**2. Keep your lockfile present and in sync.** This isn't optional housekeeping — a missing or out-of-sync lockfile is one of the documented full-rebuild triggers (see below), and it's a *silent* one: nobody flags a PR for "forgot to commit `package-lock.json`," but Chromatic will quietly treat every such build as a full rebuild, and your bill won't explain why.

**3. Audit `preview.js` for barrel imports before you rely on savings.** (Full example below.) A single badly-scoped import here can invalidate every story in the project, every time, regardless of how targeted your actual change was.

**4. When a build costs more than you expected, run this checklist against it** rather than assuming TurboSnap "isn't working":

- Did `package.json` change without a valid, committed lockfile update?
- Did Storybook configuration change (`.storybook/main.*`, `.storybook/preview.*`)?
- Did any file **imported by `preview.js`** change — including transitively, through a barrel?
- Did anything in the static assets folder change?
- Did any file named by `--externals` change?
- Was `--force-rebuild` passed (intentionally or by a copy-pasted CI step)?
- Was Chromatic's own infrastructure upgraded recently (out of your control, but worth checking their status/changelog before assuming your config broke)?
- Was a new browser added to your project's test matrix?

Any one of these — confirmed — explains a full rebuild without anything being wrong with your TurboSnap setup.

**5. Scope the trace deliberately, don't just react to surprises.** Use `--untraced` to tell Chromatic "don't follow this file into the dependency graph even if something imports it" — useful for files that change often but never affect rendered output (e.g., a changelog markdown file that happens to sit in a traced folder). Use `--externals` to declare assets that exist outside the bundler's graph entirely (e.g., a font file or image referenced by URL rather than import) so changes to them are tracked and trigger rebuilds correctly even though the bundler itself never "sees" them as a dependency.

## Produce the artifact

Do this audit once, concretely, on a real project:

1. Open `.storybook/preview.js` (or `.ts`). List every top-level import.
2. For each import, ask: is this a single file, or a barrel (an `index.ts` that re-exports many things)?
3. If you find a barrel import used just to pull in one decorator or one theme provider, replace it with a direct import path. Example:

```ts
// preview.js — BEFORE
// This barrel re-exports dozens of unrelated components and utilities.
import { ThemeDecorator } from '../src/components'; 
export const decorators = [ThemeDecorator];
```

```ts
// preview.js — AFTER
// Import only the one file that defines the decorator.
import { ThemeDecorator } from '../src/components/ThemeDecorator';
export const decorators = [ThemeDecorator];
```

Why this matters mechanically: TurboSnap's dependency trace starts from `preview.js` too (it's part of "any file imported by preview.js changed" — the trigger runs in both directions: changes *to* files preview.js imports invalidate everything, precisely *because* preview.js's import graph is global to every story). When `preview.js` imports a barrel, the bundler's dependency graph now shows `preview.js` transitively depending on *every file the barrel re-exports* — even ones no story actually uses. Change any one of those unrelated files, and TurboSnap correctly (by its own logic) concludes "something reachable from the global config changed," and invalidates every story in the project. The fix isn't a TurboSnap setting — it's tightening the import so the graph reflects what's actually used.

4. Write down, in your own project's terms, one sentence answering: "For a typical PR here, is our change footprint closer to 'one Button's CSS' or 'a shared layout primitive'?" That sentence is the honest, project-specific replacement for quoting the 80% figure.

## Pitfalls

- **Assuming --only-changed is free once enabled.** It still requires clean Git history and a working dependency graph. On a shallow CI clone (common default in many CI providers) Chromatic may not have enough Git history to compute the diff correctly — check your CI checkout depth if TurboSnap behaves unpredictably.
- **Blaming TurboSnap for a "surprise" full rebuild without running the checklist.** Nine times out of ten it's the lockfile, the preview.js barrel, or a `--force-rebuild` left in a copy-pasted CI script.
- **Over-using `--untraced` to chase savings.** Excluding a file from tracing means Chromatic will never rebuild stories because that file changed, even if it turns out the file *does* affect rendering. Every `--untraced` entry is a bet that "this file cannot affect visual output," and if that bet is wrong, real regressions ship silently — copied forward from a now-stale baseline instead of ever being re-examined. Treat `--untraced` as a scalpel, applied file-by-file with a reason you could defend in a PR review, not a blanket performance knob.
- **Treating `--externals` and `--untraced` as the same thing.** `--externals` is for telling Chromatic about assets outside the bundler graph so it *can* correctly track them; `--untraced` is for telling it to stop tracking something inside the graph. Reach for the wrong one and you either miss real invalidations or falsely include unrelated files in every trace.
- **Quoting "up to 80%" as a commitment to stakeholders.** It's the ceiling from Chromatic's own framing, not a floor and not your repo's number.

## Terms used

- **TurboSnap** — Chromatic's optimization that captures snapshots only for stories reachable, via Git diff + bundler dependency graph, from a commit's changed files; unaffected stories are copied forward from baseline.
- **`--only-changed` / `onlyChanged`** — the flag/config key that enables TurboSnap.
- **Captured snapshot** — a story actually re-rendered and photographed in a cloud browser this build. Bills 1.0.
- **Copied snapshot** — a story's prior baseline image reused as-is for this build because TurboSnap judged it unaffected. Bills 0.2.
- **Full rebuild** — TurboSnap's fallback mode: every story is captured fresh, as if `--only-changed` weren't set, triggered by any of the documented conditions (config change, lockfile drift, preview.js-reachable change, static asset change, `--externals`-named file change, `--force-rebuild`, infra upgrade, new browser).
- **`--untraced`** — excludes named files from dependency tracing entirely; changes to them never trigger a rebuild via the graph.
- **`--externals`** — declares files outside the bundler's own dependency graph (assets not reached via `import`) so Chromatic still tracks changes to them correctly.
- **Barrel file** — an `index.ts`-style module that re-exports many other modules; importing from a barrel pulls the whole re-export surface into any dependency trace that touches it.

## Going deeper

TurboSnap's cost/wall-clock trade is one input into a bigger allocation problem: your snapshot budget isn't just a dollar figure, it's money, CI wall-clock, and reviewer attention all being spent from the same pool. Governing that allocation across a whole team and product — deciding which projects get aggressive modes, which get lean TurboSnap-first configs, and who owns the trade-offs — is the subject of [Governing visual QA across a team and product](./L10-governing-visual-qa.md). For how snapshot count multiplies before TurboSnap even gets a say, see [Modes, themes, viewports, locales](./L08-modes-and-combinatorics.md). For how these builds plug into CI and what gates on them, see [CI integration and PR gates](./L05-ci-and-pr-gates.md).

If your CI's shallow-clone depth is causing TurboSnap's Git diff step to misbehave, that's a CI configuration question worth cross-referencing against [github-actions](../../github-actions/_index.md) or [testing-in-ci](../../testing-in-ci/_index.md) for how checkout depth and caching are generally handled in your pipeline.

## Check yourself

<details>
<summary>Try to answer before expanding</summary>

1. What two sources of information does TurboSnap combine to decide which stories to recapture?
2. A captured snapshot bills X, a copied one bills Y. What are X and Y?
3. Name four of the eight documented full-rebuild triggers.
4. Why does a barrel import in `preview.js` invalidate every story, when a barrel import inside one component's own file would not?
5. Is "up to ~80%" a number you can promise a specific team for their next release? Why or why not?
6. What's the difference between what `--untraced` removes from the trace versus what `--externals` adds to it?
7. Why would a broad refactor across a shared layout component save little via TurboSnap even with `--only-changed` correctly enabled?

</details>

## TL;DR

TurboSnap (`--only-changed` / `onlyChanged`) uses Git diff plus the Webpack/Vite dependency graph to recapture only stories actually reachable from what changed, copying the rest from baseline at 0.2 of a snapshot's cost versus 1.0 for a real capture. Savings scale with how localized your change is — leaf components save big, shared/foundational changes save little — and "up to ~80%" is Chromatic's ceiling, not your repo's promise. A specific checklist of triggers (lockfile drift, config changes, anything reachable from `preview.js`, static folder changes, `--externals`-named files, `--force-rebuild`, infra upgrades, new browsers) explains every full rebuild; run it before assuming TurboSnap is broken. Audit `preview.js` for barrel imports, keep lockfiles honest, and use `--untraced`/`--externals` deliberately, not as blanket savings knobs — every exclusion is a bet against missing a real regression.
