# Instrument Panel: The Chromatic/Storybook Toolchain

This is the reach-for-it reference. Not a tutorial — a panel of dials you glance at mid-flight. If you're
new to why any of this exists, start at [the gap assertions can't see](./lessons/L01-the-gap-assertions-cannot-see.md).
Come back here once you're actually configuring things.

## Toolbox at a glance

| Tool | What it's for | When to reach for it |
|---|---|---|
| **Storybook** | Isolates a component into a story — the render surface everything else depends on | Always, first — no story, no snapshot, no review |
| **Chromatic CLI** (`chromatic`) | Builds Storybook, uploads it, renders every story in cloud browsers, diffs against baselines | Every commit that touches UI; wired into CI, not run ad hoc by hand |
| **TurboSnap** (`--only-changed`) | Uses git history + the bundler's dependency graph to snapshot only what a commit could have affected | Monorepos and large Storybooks where full-rebuild snapshot cost/time is the bottleneck |
| **Modes** (`chromatic.modes` + `.storybook/modes.ts`) | Re-renders one story under N global configs (theme, viewport, locale) and gives each its own baseline | You need "does dark mode also look right" without hand-writing a duplicate story per mode |
| **UI Tests** | The automated regression gate — new build vs. last *accepted* baseline, catches unintentional changes | Every build, unconditionally — this is your CI status check |
| **UI Review** | The human collaboration layer — latest PR commit vs. merge-base, reviewer sign-off, change-request checklist | Intentional design changes on a PR, once baselines are already green |
| **Storybook Test / `addon-vitest`** | Interaction (play functions), accessibility (axe), and component tests colocated with the story | You need behavioral or a11y assertions, not just "does it look the same" |
| **`chromatic.config.json`** | Project-level defaults for CLI flags, camelCase | Flags start repeating across local runs, CI, and teammates' muscle memory |
| **GitHub branch protection on Chromatic checks** | Makes "UI Tests" / "UI Review" checks blocking, same as any other required check | You want visual regressions to be as non-optional as a failing unit test |
| **SteadySnap** | Stabilizes rendering — freezes dynamic content, tracks browser activity, burst capture — to kill flake at capture time | Snapshots keep failing/flapping for reasons that aren't real UI changes |
| **`--externals` / `--untraced`** | Manually correct TurboSnap's dependency inference | TurboSnap is either missing real dependencies or over-invalidating on files that don't actually affect render |

## The core tools, covered deeply

### Chromatic CLI

The CLI is the whole pipeline in one invocation: build Storybook, publish it, snapshot every story in
real cloud browsers, diff against baselines, report back. `npx chromatic --project-token <token>` is the
minimum viable call; everything else is flags layered on top (`--exit-zero-on-changes`,
`--auto-accept-changes`, `--only-changed`, `--build-script-name`, `--storybook-build-dir` for pre-built
uploads, `--only-story-names` for scoping a run, `--skip`, `--dry-run`, `--zip`, `--debug`,
`--playwright`/`--cypress` for snapshotting off an E2E run instead of Storybook itself).

**Power move:** treat the CLI as two different tools wearing one binary. On `main`, run it with
`--auto-accept-changes` — nobody's reviewing a diff against a branch that's already merged, so every
snapshot on main just becomes the new baseline automatically. On feature branches, run it *without* that
flag and with `--exit-zero-on-changes`, so the build never fails CI just because pixels changed — it
fails only on infrastructure problems. The accept/deny decision moves to a human, in UI Review, where it
belongs.

**Blind spot:** `--exit-zero-on-changes` is not "ignore visual regressions." It's "don't let *unreviewed*
changes block merge." If nothing downstream (branch protection on UI Tests, a human checking UI Review)
ever forces the accept/deny decision, that flag quietly turns Chromatic into a very expensive screenshot
archive that nobody looks at. The flag is only safe in the presence of a review habit, not a substitute
for one.

### TurboSnap

TurboSnap reads two things — git history and the bundler's (Webpack or Vite) dependency graph — to figure
out which story files a given commit could possibly have touched, snapshots only those, and *copies*
baseline snapshots for everything else. Copies bill at 0.2 snapshots versus 1 for a real capture, and the
docs put realistic savings around 80% on large Storybooks. It's turned on with `--only-changed` (or
`onlyChanged` in config).

It falls back to a full rebuild — silently, no error, just more billed snapshots than you expected — when:
`package.json` changes without a matching lockfile, Storybook config changes, anything imported by
`preview.js` changes, the static folder's contents change, a file named in `--externals` changes,
`--force-rebuild` is passed, infra gets upgraded, or a new browser gets added.

**Power move:** audit `preview.js`/`preview.ts` for what it imports, specifically barrel-file decorator
imports (`import { allDecorators } from './decorators'` where that barrel re-exports twenty things).
TurboSnap treats "imported by preview.js" as global blast radius — if your global decorator file re-exports
half your design system, touching *any* piece of that half invalidates *every* story, and you've silently
turned TurboSnap off for the change that mattered.

**Blind spot:** TurboSnap's fallback triggers are not visible in a Chromatic dashboard as "TurboSnap
disabled this run" in a way most teams notice — a lockfile drift or a `preview.js` change reads as "build
was a little slower today," not "we just paid for and waited on a full rebuild." If your snapshot bill or
CI time randomly spikes, check the lockfile and `preview.js` diff before assuming Chromatic is the
problem.

### Modes

Modes let a single story get snapshotted under multiple global configurations — dark/light, mobile/desktop,
locale — without hand-authoring a duplicate story per combination. They're built on Storybook globals plus
decorators that read those globals, defined conventionally in `.storybook/modes.ts`:

```ts
export const allModes = {
  'dark desktop': { theme: 'dark', viewport: 'large' },
  'light mobile': { theme: 'light', viewport: 'small' },
} as const;
```

and applied via `parameters: { chromatic: { modes: { ... } } }` at project, component, or story level —
these merge/stack rather than override, so a project-level mode set plus a story-level addition means the
story gets both.

**Power move:** put your baseline mode matrix at the project level in `preview.ts` (theme × viewport, say)
and reserve component/story-level `modes` for the genuinely unusual case — an RTL-only component, a
component that only renders on mobile. This keeps the matrix legible: one place to look for "what
combinations do we test," with narrow, explainable exceptions layered on top instead of forty stories each
defining their own bespoke mode list.

**Blind spot:** each mode is keyed on its *name* alone, and each name carries its own independent baseline
and approval history. Rename `'dark desktop'` to `'dark large'` for a copy-edit reason and Chromatic doesn't
see a rename — it sees a brand-new mode with no baseline, and it will flag the entire rendered output as a
"new snapshot requiring approval" across every story that uses it. Mode names are load-bearing identifiers,
not labels; changing one is a migration, not a rename. Also remember modes *multiply*: adding a third
viewport to a project-level mode set multiplies snapshot count for every story that inherits it, which is
where snapshot budgets quietly go to die.

### UI Tests vs. UI Review

These are two different tools that happen to share a dashboard, and conflating them is the single most
common Chromatic mistake. **UI Tests** is the automated regression guard — it diffs the current build
against the last snapshot a human *accepted* as correct, and it covers visual diffs, interaction tests (play
functions simulating click/type/hover/drag), and accessibility tests (axe-core violations). It answers "did
anything change that nobody meant to change." **UI Review** is the human collaboration layer for
*intentional* changes before merge — it diffs the latest commit on a PR branch against the merge-base (the
shared ancestor with the target branch), lets you assign reviewers, tracks change requests as a checklist,
and requires every assigned reviewer to approve before it passes. It answers "does everyone agree this
intentional change is correct." Chromatic's own guidance is to bring UI Review in *after* UI Tests is
already green and baselines are already trustworthy — reviewing intentional changes against a backdrop of
known regressions is how review fatigue starts.

**Power move:** gate merge on UI Tests being green (or explicitly accepted), and let UI Review run in
parallel as a separate, non-blocking-at-first conversation. Trying to make both required from day one on a
team new to visual regression testing front-loads too much review burden onto people who don't yet trust
the tool; sequence it — UI Tests first, prove the signal is real, then add UI Review as the design-sign-off
layer once the noise floor is low.

**Blind spot:** UI Review comparing against the *merge-base*, not against `main`'s current tip, means a
long-lived branch can accumulate drift that UI Review never surfaces — it's only ever showing "what changed
since we forked," not "what's different from main right now." Rebase or merge `main` in periodically on
long branches, or UI Review's diff quietly stops meaning what people think it means.

### CI integration and PR gates

Wiring: `CHROMATIC_PROJECT_TOKEN` as a CI secret, `chromatic` in `devDependencies`, a package.json script
(commonly `"chromatic": "chromatic --exit-zero-on-changes"`). On a GitHub-linked project, every build posts
PR status checks automatically — "UI Tests," "Storybook Publish," and "UI Review" if enabled — and those
become blocking the moment you add them to GitHub branch protection rules.

**Power move:** this is the only place visual regression testing becomes a *habit* instead of a tool
someone remembers to run. A Chromatic build that only happens when someone thinks to run it locally
degrades within a sprint. Wire the check into branch protection the same day you turn Chromatic on — don't
wait for "once we trust it more," because trust is built by the check actually blocking bad merges, not by
running it optionally first.

**Blind spot:** blocking on "UI Tests" before your baselines are stable is how a team learns to hate visual
regression testing. If you enable branch protection on day one, before the first full baseline-accept pass,
every PR immediately shows "changes require review" for things that are actually fine — day-one noise reads
as "this tool is broken," and it takes real effort to undo that first impression later. Get to a green
baseline first (see [first build, first baseline](./lessons/L02-first-build-and-the-baseline.md)), *then*
flip branch protection on.

## Choosing under pressure

**Snapshot budget is blowing up mid-sprint.** Reach for TurboSnap first — audit `preview.js` imports and
confirm lockfiles are in sync, since fallback-to-full-rebuild is the usual silent cause. Only after that,
look at whether your mode matrix has grown (a third viewport or theme added last month multiplies every
story that inherits it).

**A build is flaky — same story, different pixels, no code change.** Don't reach for "just re-run it."
That's SteadySnap's job (freezing dynamic content, stabilizing capture) — but SteadySnap can't fix flake
that originates in the story itself (unseeded random data, uncontrolled animation, a real network call).
Check the story for those first; see
[killing flake at the story level](./lessons/L07-killing-flake.md).

**A PR has a real visual regression and a deadline.** Deny the regressed snapshot in UI Tests — that keeps
the accepted baseline correct — and separately open UI Review only once the fix lands and UI Tests is green
again. Don't try to "accept now, fix later" just to unblock a merge; that poisons the baseline for every
future diff against that story.

**You're deciding whether something needs a Storybook Test (play function / axe check) or is "just" a
Chromatic visual diff.** If the defect is "it renders wrong," that's a pixel diff — Chromatic's job. If the
defect is "it renders fine but doesn't respond to interaction correctly, or fails an a11y rule," that's
Storybook Test's job (interaction/a11y), which then *also* gets pixel-diffed by Chromatic as a side effect
of being a story. They're not competing tools; a good story often needs both. See
[UI Tests vs UI Review](./lessons/L04-ui-tests-vs-ui-review.md) for the fuller breakdown of what each layer
actually catches.

**A new teammate asks "why did Chromatic flag this — I didn't change anything visual."** Check TurboSnap's
dependency trace before assuming the tool is wrong. A shared decorator, a design-token file, or a
`preview.js` barrel import touched by an unrelated PR can ripple into stories that look untouched from the
diff alone. This is a real strength of Chromatic (it catches dependency-graph blast radius humans miss) —
but it's confusing the first time and worth explaining rather than dismissing.

## Setup that pays rent

Configuration worth doing once, up front, rather than accumulating as ad-hoc flags in CI scripts:

**`chromatic.config.json` at the project root.** Move recurring CLI flags out of the CI YAML and into
config, camelCase:

```json
{
  "projectId": "Project:xxxxxxxxxxxxxxxxxxxxxxxx",
  "onlyChanged": true,
  "exitZeroOnChanges": true
}
```

This makes local runs and CI runs behave identically by default, and it means onboarding a new contributor
doesn't require them to memorize a flag list.

**`.storybook/modes.ts` as the single source of truth for your test matrix.** Don't let mode definitions
scatter across individual story files. One file, one exported `allModes` object, applied at the project
level in `preview.ts`. See [modes, themes, viewports, locales](./lessons/L08-modes-and-combinatorics.md) for
how to design the matrix itself rather than just where to put it.

**Two-script split for main vs. branches.** Not one script with a conditional flag — two named scripts, so
the intent is legible in `package.json` itself:

```json
{
  "scripts": {
    "chromatic:branch": "chromatic --exit-zero-on-changes",
    "chromatic:main": "chromatic --auto-accept-changes"
  }
}
```

CI selects which one runs based on the branch; the two behaviors (review-gated vs. auto-baseline) never
get accidentally swapped by an edited conditional.

**Audit `preview.js`/`preview.ts` for barrel imports before TurboSnap goes live.** This is a one-time pass,
not a recurring chore: walk what `preview.js` imports, and if it pulls in a barrel file that re-exports far
more than `preview.js` actually uses, split it. This single audit is what determines whether TurboSnap
saves you 80% of snapshots or effectively does nothing, and it only needs doing once per barrel file, not
per PR.

**Branch protection, sequenced correctly.** Turn on "UI Tests" as a required check only after a full
baseline-accept pass on `main` (see
[first build, first baseline](./lessons/L02-first-build-and-the-baseline.md)). Add "UI Review" as required
later still, once UI Tests noise is near zero — per Chromatic's own guidance, UI Review belongs after
baselines are already trusted, not from day one.

**Install `@storybook/addon-a11y` and `@storybook/addon-docs` explicitly if you want them.** Since
`@storybook/addon-essentials` was dismantled, neither ships by default — docs in particular are easy to
assume you still have and then discover you don't. A one-time `npx storybook add` for each is cheaper than
discovering the gap mid-project.

For the surrounding testing landscape this toolchain sits inside, see
[testing-strategy](../testing-strategy/_index.md) and [testing-in-ci](../testing-in-ci/_index.md); for the
component-interaction layer that play functions build on, see [testing-library](../testing-library/_index.md).
