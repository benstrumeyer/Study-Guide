# Running Storybook as a governed product
> Coverage, ownership, CI enforcement, Chromatic as the visual guard, snapshot cost control, and the honest budget argument.

**Tier:** Master  |  **Lesson handle:** storybook-governed-product

## Intuition

Every other lesson in this guide treats Storybook as a workbench — a place where one developer, alone, writes one story, for one component, right now. This lesson treats Storybook as a *piece of infrastructure that other people depend on without watching it happen*. That's a different problem shape entirely.

Think about the difference between a personal toolbox and a shop floor. A toolbox works as long as you, personally, keep your tools where you expect them. A shop floor works only if there's a rule about where the wrenches live, someone whose job it is to enforce the rule, and a consequence when someone leaves a wrench on the ground and the next person trips on it. Storybook-as-a-workbench is the toolbox. Storybook-as-a-governed-product is the shop floor: it has an owner, it has a "meaningful states are documented" rule, it has a machine (CI) that checks the rule was followed, and it has a second machine (Chromatic) that checks nobody accidentally moved something that was supposed to stay put.

The uncomfortable truth this lesson leads with: most of that machinery costs real money and real attention, and a decent fraction of teams that adopt it would have been better off not bothering. So this isn't a lesson in "how to maximize Storybook tooling." It's a lesson in how the tooling actually works, so you can make an honest, non-hand-wavy call about whether your team should be running it, and if so, how to run it without setting money on fire.

## What's actually happening

### Coverage: the thing everyone means differently

"Storybook coverage" sounds like it should be a single number — like test coverage — but it's actually three separate, half-independent questions, and teams that don't separate them end up either gaming a vanity metric or arguing past each other in retros.

**1. Which components have stories at all?** This is the crudest cut: count of components with at least one `.stories.tsx` file divided by count of components. It's mechanically easy to compute (walk the component directory, walk the stories directory, diff the lists) and it's the number people put on a dashboard. It is also nearly useless on its own — a component with one trivial default-props story "has coverage" by this metric and tells you nothing about whether that story is worth anything.

**2. Which *meaningful states* are represented?** This is the number that actually matters and the one that resists automation. A `Button` component "has a story," but does it have a story for `disabled`, for `loading`, for the icon-only variant, for the destructive-variant-plus-disabled combination that support keeps filing bugs about? A `DataTable` "has a story," but does it have one for the empty state, the error state, the 1-row state, and the 500-row virtualized state? Meaningful-state coverage is a judgment call made by a human who understands the component's actual failure modes, not a count a script can produce.

**3. Which gaps are actually load-bearing?** Not every uncovered state matters equally. A missing story for a rarely-used decorative prop combination is a shrug. A missing story for the error state of the checkout `PaymentForm` — the state most likely to appear in a demo, in a screenshot in a support ticket, or in a screen reader audit — is a real gap. Governance means writing down, deliberately, which components carry enough blast radius that their coverage gaps are not optional. That list is short. It should be short. If it isn't short, it isn't actually a rule, it's an aspiration everyone quietly ignores.

Put those three together into a written policy, something like:

```markdown
## Storybook coverage policy

MUST have stories (enforced in code review, checked in onboarding):
- Every component exported from `src/components/` (the public design-system surface)
- Every component with more than one visual state driven by props (loading/error/empty/disabled)
- Every component that appears in the checkout, auth, or onboarding flows

SHOULD have stories (encouraged, not blocking):
- Internal layout/utility components used by fewer than 3 screens

Not required:
- One-off page compositions that aren't reused
```

Notice the policy doesn't say "100% coverage." A defensible governance rule names the load-bearing tier explicitly and is honest that the rest is optional. A policy that claims everything must be covered either isn't enforced (worse than no policy — it trains people to ignore the rule) or is enforced at the cost of a lot of low-value busywork stories for components nobody will ever look at in isolation.

> **Common misconception:** "Storybook coverage" is a single percentage you can compute like line-coverage from a test runner. It isn't — "has a story" (mechanical), "has the meaningful states" (judgment), and "the gap that matters" (triage) are three different questions, and only the first one is automatable.

### CI enforcement: what a red build should and shouldn't gate

Wiring Storybook into CI is mechanically simple — the same `build-storybook`-equivalent command you'd run locally, run in a CI job, failing the job (and therefore the PR check) on a non-zero exit code. The part people get wrong isn't the wiring, it's deciding what a *red* Storybook build is allowed to mean.

A broken Storybook build should block a PR when it means: a story file doesn't compile, an import is broken, a `meta`/`Story` type doesn't satisfy its component's prop types, or the build tool can't bundle the preview. Those are all real defects — code that doesn't build is code that doesn't build, full stop, and there's no principled argument for merging it.

A broken Storybook build should **not** be the gate for: whether a component's visual output changed, whether a new component needs more stories, or whether an existing story's assertions in a play function still pass. Those are different failure classes with different tools — visual regression is Chromatic's job (next section), interaction assertions are the play-function/test-runner's job (see [play functions, interaction tests, and the test runner](./L08-play-functions-and-interaction-tests.md)), and "needs more stories" is a review-conversation, not a machine gate, because "enough stories" isn't a boolean a CI job can decide.

The failure mode to watch for is a red Storybook-build check that everyone has learned means "something, who knows, re-run it" — at that point the gate has stopped doing its job and people click "merge anyway" without reading why it failed. Keep the *build* gate narrow (does it compile and bundle) and let the *visual* and *interaction* gates be separate, clearly labeled checks, so a red X on a PR tells the reviewer which of three very different things actually broke.

```mermaid
flowchart LR
    PR[PR opened] --> Build[Storybook build job]
    Build -->|compiles| Chromatic[Chromatic: UI Tests]
    Build -->|fails to compile| Red1[Block: fix the code]
    Chromatic -->|no visual diff| Green[All checks green]
    Chromatic -->|visual diff found| Review[Human: accept or deny]
    Review -->|accept| Green
    Review -->|deny, real regression| Red2[Block: fix the component]
```
*Three distinct gates on one PR — a build failure, a visual diff, and a human accept/deny decision — each with a different owner and a different meaning.*

### Chromatic: the visual guard, set up correctly

Chromatic is the tool most teams reach for to make "did this PR change how anything looks" a machine-checkable question instead of a "did anyone happen to notice" question. Getting it wired up correctly is a small number of concrete, verifiable steps.

The package is exactly `chromatic`, currently at version **18.1.0**. Install it as a dev dependency:

```bash
npm install --save-dev chromatic
```

Run it — locally, or from CI — with:

```bash
npx chromatic --project-token <token>
```

In CI, the token is a secret, never a literal in the workflow file — set `CHROMATIC_PROJECT_TOKEN` as a repository/CI secret and reference it as an environment variable rather than pasting it into a config file. A typical `package.json` script wraps the flag set your CI job actually needs:

```json
{
  "scripts": {
    "chromatic": "chromatic --exit-zero-on-changes"
  }
}
```

`--exit-zero-on-changes` is the flag that keeps a visual *diff* from being conflated with a build *failure* — Chromatic still reports the diff as a check on the PR (and can still gate merge through GitHub branch protection on that specific check), but the CI job itself exits 0 so "there's a change to review" doesn't get treated identically to "the pipeline is broken." That distinction matters for exactly the reason the CI section above insists on separating gates: a visual diff is often *intentional* (you redesigned the button), and a job that hard-fails on every intentional change trains people to stop trusting red builds.

On a linked GitHub repository, Chromatic automatically posts PR status checks — "UI Tests" and "Storybook Publish," plus "UI Review" if you've enabled it — and those checks can be made blocking through ordinary GitHub branch protection rules, the same mechanism you'd use for any other required check.

I'm not going to hand you a GitHub Actions `uses:` line here — the action name and version tag for Chromatic's official GitHub Action are things I can't currently verify, and a fabricated version tag in a workflow file is exactly the kind of thing that silently breaks a pipeline months later. Check `chromatic.com/docs/github-actions/` for the current, correct action reference when you wire this up.

### The snapshot/baseline model

Chromatic's mental model is worth internalizing precisely, because half the confusion people have about Chromatic ("why did it flag 40 changes for a one-line CSS fix," "why does it keep asking me to review things I already reviewed") traces back to not having this model straight.

Every story, in every browser Chromatic is configured to test, at every viewport, under every **mode** (more on modes below), gets rendered and captured as a pixel-perfect image — a **snapshot**. That snapshot is compared against its **baseline**: the *last snapshot for that exact story/browser/viewport/mode combination that a human explicitly accepted.* Not "the previous commit's snapshot" — the last one a person looked at and said yes.

When a new snapshot differs from its baseline, that's a **change**, and a human has exactly two verdicts available:

- **Accept** — the new render *becomes* the baseline going forward. This is the verdict for "yes, I meant to change this."
- **Deny** — the render is flagged as a regression. The old baseline stays the baseline. This is the verdict for "no, this broke."

Baselines are tracked **per branch** and reconciled through Git ancestry — which is what lets Chromatic understand that your feature branch's baseline should inherit from what was already accepted on `main`, rather than treating every new branch as starting from a blank slate.

```mermaid
sequenceDiagram
    participant Dev as Developer
    participant CI as CI job
    participant Chr as Chromatic
    participant Rev as Human reviewer
    Dev->>CI: open PR
    CI->>Chr: npx chromatic --project-token ...
    Chr->>Chr: render every story, capture snapshots
    Chr->>Chr: diff each snapshot vs its accepted baseline
    Chr-->>Rev: surfaces changes needing a verdict
    Rev->>Chr: accept (new baseline) or deny (regression)
    Chr-->>CI: UI Tests check status
```
*A snapshot is only ever compared against the last human-accepted baseline — never against "whatever the previous commit happened to render."*

### UI Tests vs. UI Review — the pair everyone conflates

This is, per Chromatic's own framing, the single most commonly confused distinction in the whole tool, and it's worth being pedantic about because the two solve different problems for different audiences at different points in the cycle.

**UI Tests** are the automated regression guard. They exist to catch *unintentional* breakage — the CSS change that fixed one component and silently broke a neighbor, the dependency bump that shifted font rendering, the refactor that dropped an `aria-label`. UI Tests compare the current build against the *stored baseline* and cover three kinds of change: visual (layout, color, font), interaction (play functions simulating click/type/hover/drag — the same mechanism covered in [play functions, interaction tests, and the test runner](./L08-play-functions-and-interaction-tests.md)), and accessibility (axe-core violations). UI Tests are a machine talking to a baseline. No reviewer assignment, no discussion — just "did this drift from what was already approved."

**UI Review** is a different layer entirely: a human collaboration workflow for *intentional* changes, built for the case where the answer to "did this change" is "yes, on purpose, and I want a teammate to look at it before merge." UI Review diffs the latest commit on the PR branch against the **merge base** — the shared ancestor commit between the PR branch and its target branch — not against whatever the accepted baseline happens to be. It supports assigning specific reviewers, tracks change requests as a checklist, and requires every assigned reviewer to approve before the review passes.

The practical reason to keep these mentally (and operationally) separate: UI Tests is asking "did anything drift that nobody meant to change," which is a question you want answered on *every* PR, automatically, with no human bottleneck when nothing drifted. UI Review is asking "does this intentional visual change look right to the people who care," which is a *design/product* conversation, not a regression check, and forcing every intentional change through a full multi-reviewer approval flow is a good way to make people resent the tool.

Chromatic's own guidance reflects that ordering: adopt UI Review only *after* baselines are already approved and UI Tests are green. Turning on UI Review before your baselines are trustworthy means your human reviewers are approving diffs against a moving, unverified target — busywork dressed up as rigor.

| | UI Tests | UI Review |
|---|---|---|
| Catches | unintentional regressions | reviews intentional changes |
| Compares against | last accepted baseline | PR branch's merge base |
| Who acts | automated pass/fail, occasional accept/deny | assigned human reviewers |
| Covers | visual + interaction + accessibility | visual diff + change-request checklist |
| Adopt when | from day one | after baselines are clean and UI Tests are green |

> **Common misconception:** "UI Review" is not a fancier name for the same accept/deny flow as UI Tests. UI Tests protects a stored baseline from *drift*; UI Review is a PR-scoped, reviewer-assigned conversation about a *deliberate* change, diffed against the merge base rather than the baseline.

### TurboSnap: controlling what you pay for

Chromatic bills per snapshot, and a naive setup — every story, every browser, every viewport, every mode, on every single commit — gets expensive fast on an active repo. **TurboSnap** is the mechanism for not paying to re-render stories nothing could have touched.

TurboSnap works by analyzing **Git history plus your bundler's dependency graph** (Webpack or Vite — whichever builds your Storybook) to figure out, for a given commit, which story files are *actually reachable* from the files that changed. Stories in that reachable set get freshly **captured**. Stories outside it get **copied forward** from the existing baseline instead of re-rendered from scratch.

Turn it on with the `--only-changed` CLI flag, or `onlyChanged` in `chromatic.config.json`.

The billing distinction is the entire point of the feature: a captured snapshot bills as **1**; a copied (TurboSnap-skipped) snapshot bills as **0.2**. So a change that only touches one leaf component, in a repo with a thousand stories, can turn a thousand-snapshot bill into roughly "the handful of stories that import that component, at full price, plus everything else at a fifth of the price."

TurboSnap isn't unconditionally safe to trust, though — certain kinds of changes invalidate its entire premise (that only the traced dependency graph matters), and Chromatic falls back to a **full rebuild** — every story captured fresh, no copies — when any of these happen:

- Storybook configuration changes
- any file **imported by `preview.js`** changes
- static folder contents change
- `package.json` changes **without a valid lockfile** present
- files named by `--externals` change
- `--force-rebuild` is passed explicitly
- the underlying infrastructure is upgraded
- a new browser is added to the test matrix

That `preview.js` trigger is worth calling out specifically because it's the one teams trip over without realizing why their "small" PRs keep triggering full rebuilds: if your global decorators are imported into `preview.js` from a barrel file (an `index.ts` that re-exports half your codebase), *any* change anywhere in that barrel's transitive imports looks, to TurboSnap, like a change to a file `preview.js` imports — which forces a full rebuild every time, defeating the entire optimization. The documented tuning advice is exactly this: audit `preview.js` for over-broad imports, and keep your lockfile present and in sync with `package.json` (a mismatch there is one of the explicit full-rebuild triggers, not just a "nice to have").

Two related flags worth knowing alongside `--only-changed`: `--untraced` excludes specific files from TurboSnap's dependency tracing entirely (useful for files that technically import something but never actually change what renders), and `--externals` declares assets that live outside the bundle graph so TurboSnap knows to watch them directly rather than assuming they're covered by tracing.

### Modes: one story, many configurations

A single story — say, `Button.Primary` — often needs to be verified under more than one *global* condition: light theme and dark theme, desktop viewport and mobile viewport, LTR and RTL. Re-writing the story four times (`PrimaryLight`, `PrimaryDark`, `PrimaryMobile`...) duplicates the story just to vary context that has nothing to do with the story's own args. **Modes** solve this by letting one story render multiple ways without being duplicated.

Modes are built on the same two mechanisms this guide has already covered — Storybook **globals** and **decorators** that read those globals (see [decorators, parameters, and global context](./L05-decorators-parameters-and-globals.md)) — so a "dark desktop" mode is just a named bundle of global values (`theme: 'dark'`, `viewport: 'large'`) that your existing theme/viewport decorators already know how to respond to. Nothing new to build; you're naming combinations of context you already wired up.

Convention is to centralize the mode definitions in `.storybook/modes.ts`:

```ts
// .storybook/modes.ts
export const allModes = {
  'dark desktop': { theme: 'dark', viewport: 'large' },
  'light mobile': { theme: 'light', viewport: 'small' },
} as const;
```

...and apply them via `parameters: { chromatic: { modes: {...} } }`, at whichever level makes sense — the whole project (`preview.ts`), a single component's `meta`, or one specific story:

```ts
import { allModes } from '../.storybook/modes';

// Project-wide, in preview.ts:
export const parameters = {
  chromatic: { modes: { 'light mobile': allModes['light mobile'] } },
};

// Component-level override/addition, in Button.stories.ts:
const meta: Meta<ButtonComponent> = {
  component: ButtonComponent,
  parameters: {
    chromatic: { modes: { 'dark desktop': allModes['dark desktop'] } },
  },
};
```

The important behavioral detail: modes set at project, component, and story level **stack and merge** rather than one level overriding the others — a story doesn't have to redeclare a mode its component already applies; it inherits it and can add more on top.

Two consequences worth planning for before you turn modes on:

1. **Each active mode multiplies snapshot count for that story.** A story tested under three modes bills as (up to) three snapshots instead of one, every time it's captured fresh. Modes are a real, direct cost lever — turn on the ones that catch real bugs (a component that visibly breaks in dark mode is worth the extra snapshot), not every combination that's merely possible.

2. **Baselines are keyed on the mode's *name* alone**, independent of the other modes. Rename `'dark desktop'` to `'dark - desktop'` and Chromatic has no way to know that's the same mode under a new label — it treats it as a brand-new mode with no history, orphaning the old baseline (which now sits unused) and starting a fresh one from scratch that needs to be re-accepted. Treat mode names as a stable identifier, not a cosmetic label — renaming one is a breaking change to your baseline history, even though nothing about the actual visual configuration changed.

> **Common misconception:** renaming a mode is "just relabeling." Because Chromatic keys baselines on the mode name string, a rename silently orphans the old baseline and forces a fresh, unreviewed baseline to be established for the "new" mode — treat mode names the way you'd treat a database primary key, not a display string.

### CLI flags and config surface, at a glance

Beyond what's already been introduced above, the flags worth having memorized:

- `--only-changed` — TurboSnap (also settable as `onlyChanged` in config)
- `--exit-zero-on-changes` — don't fail the CI job merely because visual diffs exist; let the PR check carry that signal instead
- `--auto-accept-changes` — automatically accept all changes on the branch this runs against, typically wired to `main` only, so that merging to `main` establishes the new baseline without a human clicking accept on every story
- `--build-script-name` — point Chromatic at a non-default build script if your `package.json` doesn't use the conventional name
- `--storybook-build-dir` — skip Chromatic's own build step and upload a Storybook you already built (useful when your CI already produces a static build as an artifact)
- `--only-story-names` — restrict a run to specific stories, handy for a targeted re-check
- `--skip` — skip the Chromatic build entirely under some condition (e.g., docs-only PRs)
- `--externals` — declare files outside the bundle graph that TurboSnap should still watch
- `--untraced` — exclude files from TurboSnap's dependency tracing

Configuration can live in CLI flags, or in a `chromatic.config.json` at the project root — with one gotcha worth remembering so you don't waste ten minutes wondering why a flag "isn't working" in the config file: **the config file uses camelCase keys, while the CLI flags themselves are kebab-case.** `--only-changed` on the command line is `onlyChanged` in `chromatic.config.json`; `--exit-zero-on-changes` is `exitZeroOnChanges`.

```json
{
  "onlyChanged": true,
  "exitZeroOnChanges": true
}
```

### The budget argument, made honestly, in both directions

Everything above this point assumes the governance stack is worth running. It's worth stating plainly when that assumption holds and when it doesn't, because "just adopt best practices" is not an argument — it's a way of avoiding one.

**Storybook-as-a-governed-product earns its cost when most of these are true:**

- More than a handful of engineers touch the same shared component set, so an undocumented state or an unreviewed visual change can land without the person who'd notice ever seeing the PR.
- The component library is consumed by teams or products that aren't in the room when a change is made — the blast radius of a silent regression is bigger than "the person who broke it also fixes it that afternoon."
- Visual regressions have actually happened and cost real time (a shipped bug, a support ticket, a demo that broke) — not hypothetically could happen, but have, at least once, recognizably.
- The design system changes often enough that "did anything drift" is a live, recurring question rather than a one-time setup event.
- There's someone willing to actually own it — triage denials, keep the coverage policy alive, answer "why is this check red" — because ungoverned governance tooling decays into ignored red checks within a few months.

**Adopting it is waste, or premature, when most of these are true instead:**

- A small team (a handful of people, or fewer) where everyone touching shared components already reviews each other's PRs closely enough that a visual regression would be caught by a human anyway.
- A component library that's genuinely stable — low churn, few new components per month — where the marginal defect TurboSnap/Chromatic would catch is rare enough that the setup and per-PR review time costs more than the bugs it prevents.
- No one is willing to be the owner. A visual-regression tool with nobody triaging its findings is worse than no tool — it trains the team to treat red checks as noise, which bleeds into how they treat *other* red checks too.
- The team is pre-product-market-fit and the component surface itself is still churning wholesale week to week — Chromatic baselines against a target that's about to be thrown away anyway are wasted review cycles, and the honest move is to wait until the surface has settled enough that "did this change" is a meaningful question.
- The actual cost driver is Chromatic's per-snapshot billing at a scale where TurboSnap and mode discipline can't bring it under what the tool is worth to the team — this is a real, computable number, not a vibe, and it's worth actually running before committing.

The honest version of this argument isn't "Storybook governance is good" or "Storybook governance is overhead" — it's that the crossover point is real, team-specific, and moves over time as the team and component library grow. A five-person team standing up a new product should probably skip most of this lesson's machinery entirely and revisit once the component library and headcount have grown enough that a silent regression becomes plausible rather than theoretical.

## The workflow (copy this)

A concrete, ordered path for taking a Storybook instance from "exists" to "governed":

1. **Write the coverage policy first, before touching any tooling.** Name the MUST-have-stories tier explicitly (public design-system components, anything with meaningful state, anything in a high-risk flow) and the SHOULD tier. Put it somewhere discoverable — a `CONTRIBUTING.md` section or the guide-root [rubric](../rubric.md)-style doc for your own team.
2. **Wire the plain build into CI first, alone.** A job that runs your Storybook build command and fails the job on non-zero exit. Get this green and boring before adding anything else — it establishes "the build compiles" as a trustworthy, narrow signal.
3. **Install and configure Chromatic.** `npm install --save-dev chromatic`, add the `chromatic` script with `--exit-zero-on-changes`, set `CHROMATIC_PROJECT_TOKEN` as a CI secret, and get one clean run establishing baselines for every existing story.
4. **Turn on TurboSnap immediately, not later.** Add `--only-changed`. There's no reason to pay full-snapshot prices while you're still deciding whether the tool earns its keep — TurboSnap has no functional downside once your `preview.js` imports are clean.
5. **Audit `preview.js` for barrel-file decorator imports** before you trust TurboSnap's savings — this is the single most common reason TurboSnap "isn't working" for a team that enabled it correctly.
6. **Get UI Tests green and every real baseline accepted** before layering anything else on. This means going through the initial flood of changes when you first enable Chromatic and deliberately accepting or denying each one — don't leave a backlog of unreviewed diffs sitting there, because it trains the team to ignore the "changes found" state as noise.
7. **Only then, turn on UI Review**, and only for the subset of the team (or the subset of components) where a design/product sign-off step actually adds value — assign real reviewers, not everyone.
8. **Introduce modes deliberately, one at a time**, starting with the split that catches real bugs (dark/light is a common first one), watching the snapshot-count impact before adding a second axis (viewport, RTL) on top.
9. **Name an owner.** A person (or rotating role) responsible for: triaging denied changes, keeping the coverage policy from silently drifting into "nobody follows this," and being the point of escalation when a PR's Chromatic check is legitimately confusing.
10. **Revisit the budget argument (below) quarterly**, not once. Team size, component churn rate, and design-change frequency all shift the answer.

## Produce the artifact

A minimal but real governance bundle for a team adopting this:

```markdown
<!-- CONTRIBUTING.md excerpt -->
## Storybook & Chromatic

**Coverage policy:** see "Storybook coverage policy" above. New components
in `src/components/` must ship with a story covering default, disabled,
and error states (where applicable) before merge review will approve.

**CI gates on this PR:**
- `storybook build` — must compile. Red here = your code doesn't build.
- `UI Tests` (Chromatic) — visual/interaction/a11y regression vs. accepted
  baseline. Red here = something you didn't mean to change, changed.
- `UI Review` (Chromatic, design-system components only) — a design
  reviewer must approve visual changes to shared components before merge.

**Owner:** @design-systems-team — pings for stuck Chromatic reviews.
```

```json
// chromatic.config.json
{
  "onlyChanged": true,
  "exitZeroOnChanges": true
}
```

```json
// package.json (relevant script)
{
  "scripts": {
    "chromatic": "chromatic --exit-zero-on-changes"
  }
}
```

```ts
// .storybook/modes.ts
export const allModes = {
  'dark desktop': { theme: 'dark', viewport: 'large' },
  'light mobile': { theme: 'light', viewport: 'small' },
} as const;
```

That's the whole governance surface: a written policy, a CI job, a Chromatic config, a script, and (if you're using them) a modes file. Everything else in this lesson is judgment about *how* to use those five artifacts well.

## Pitfalls

- **Treating "has a story" as coverage.** A component with one trivial story counts the same as a component with every meaningful state covered, by the mechanical metric — which makes the metric actively misleading if it's the only number leadership sees.
- **Making the Storybook build gate do too much.** If a compile-only build check is also expected to catch visual regressions or missing states, it will fail to catch most of what people expect it to catch, and "green" will give false confidence.
- **Skipping `--exit-zero-on-changes` and then being surprised CI "fails" on every intentional redesign.** Without it, a deliberate, wanted visual change looks identical in CI to an actual defect, and teams either start ignoring red Chromatic checks or stop redesigning things.
- **Turning on UI Review before baselines are clean.** Assigned human reviewers end up approving diffs against a baseline nobody has verified is even correct yet — expensive theater, not quality control.
- **Importing global decorators from barrel files in `preview.js`.** This is the single most common way teams accidentally disable TurboSnap's savings without realizing it, because every change anywhere in the barrel's transitive closure looks like a `preview.js`-affecting change.
- **Committing `package.json` changes with a stale or missing lockfile.** This is an explicit TurboSnap full-rebuild trigger, not just bad hygiene — a routine dependency bump PR can silently balloon in Chromatic cost if the lockfile isn't kept in sync.
- **Renaming a mode as a "cosmetic" cleanup.** Because baselines are keyed on the mode name, this orphans history and forces a fresh, unreviewed baseline — treat the name as an identifier, document it, don't casually tidy it.
- **Turning on every possible mode combination "to be thorough."** Each active mode multiplies snapshot cost for that story on every capture; add modes because a specific class of bug shows up there, not because the axis exists.
- **No named owner.** A visual-regression tool with an ownerless backlog of pending review diffs degrades into a wall of red checks everyone learns to click past — which is worse than not having the tool.
- **Adopting the whole stack because a blog post said to, without doing the budget math below.** Chromatic, TurboSnap tuning, modes, and UI Review all cost setup time and ongoing attention; a two-person team with a stable design system may not be running a net-positive tradeoff.

## Terms used

- **Coverage** — in this lesson, a deliberately three-part idea: which components have stories, which meaningful states those stories represent, and which of the gaps are load-bearing enough to require fixing.
- **Snapshot** — a single rendered capture of one story, in one browser, at one viewport, under one mode, produced by a Chromatic run.
- **Baseline** — the last snapshot for a given story/browser/viewport/mode combination that a human explicitly accepted; new snapshots are diffed against this, not against the previous commit.
- **Accept / Deny** — the two verdicts a human can give a detected visual change: accept makes the new render the baseline; deny flags it as a regression and leaves the old baseline in place.
- **UI Tests** — Chromatic's automated regression layer: visual, interaction, and accessibility checks against the stored baseline, aimed at catching unintentional change.
- **UI Review** — Chromatic's human collaboration layer for intentional changes: diffs the PR branch's latest commit against the merge base, with assigned reviewers and a change-request checklist.
- **Merge base** — the shared ancestor commit between a PR branch and its target branch; what UI Review diffs against, as distinct from a UI Test's baseline.
- **TurboSnap** — Chromatic's optimization that uses Git history plus the bundler's dependency graph to capture snapshots only for stories actually affected by a change, copying the rest forward from baseline at reduced cost.
- **Mode** — a named bundle of Storybook global values (theme, viewport, locale, etc.) applied via `parameters: { chromatic: { modes: {...} } }`, letting one story be snapshotted under multiple configurations without duplicating the story.
- **`chromatic.config.json`** — an alternative to CLI flags for Chromatic configuration, using camelCase keys where the CLI equivalents are kebab-case.

## Going deeper

- [play functions, interaction tests, and the test runner](./L08-play-functions-and-interaction-tests.md) — the interaction-test mechanism that UI Tests' "interaction" category is built on.
- [decorators, parameters, and global context](./L05-decorators-parameters-and-globals.md) — the globals-plus-decorators mechanism that modes are built on top of.
- [inheriting and upgrading a drifted Storybook](./L09-inheriting-and-upgrading-a-drifted-storybook.md) — what happens when the coverage/CI/Chromatic machinery in this lesson wasn't maintained and you're the one who inherits it.
- [Testing strategy](../../testing-strategy/_index.md) — where visual regression and CI-gated checks fit into a broader test-strategy picture beyond just Storybook.
- [Testing in CI](../../testing-in-ci/_index.md) — general principles for what a CI gate should and shouldn't be responsible for, which this lesson applies specifically to Storybook and Chromatic.
- [GitHub Actions](../../github-actions/_index.md) — for wiring any of this into an actual GitHub Actions workflow (including finding the current, correct Chromatic action reference this lesson deliberately didn't guess at).

## Check yourself

<details>
<summary>Free-recall prompts — answer before expanding</summary>

1. Name the three different questions "Storybook coverage" can mean, and say which one is mechanically automatable and which two require human judgment.
2. A PR's Storybook build passes, but a component's colors clearly shifted. Explain why the build check being green doesn't tell you anything about that — what check would have caught it instead?
3. What exact npm package and version is Chromatic's CLI, and what's the install command?
4. Define "baseline" precisely. What specifically is a new snapshot compared against — the previous commit's render, or something else?
5. A teammate says "I don't get why we need both UI Tests and UI Review, isn't that the same accept/deny thing twice?" Correct them — what does each one actually compare against, and who acts on each?
6. What's the billing difference between a captured snapshot and a TurboSnap-copied snapshot?
7. Name at least four of the documented conditions that force a full rebuild even with TurboSnap enabled.
8. Why can importing global decorators from a barrel file in `preview.js` quietly defeat TurboSnap?
9. What are modes built on top of (two existing Storybook mechanisms), and where are they conventionally defined?
10. Someone renames a Chromatic mode from `'dark desktop'` to `'dark - desktop'` as a "cleanup." What actually happens to that mode's baseline, and why?
11. What's the difference between the `--exit-zero-on-changes` CLI flag and its `chromatic.config.json` equivalent key name — and why does that flag exist at all?
12. Give one concrete team situation where adopting the full governance stack in this lesson (coverage policy + CI gate + Chromatic + TurboSnap + modes + UI Review) would be a net loss, and say why.

</details>

## TL;DR

Coverage isn't one number — it's "has a story" (automatable), "has the meaningful states" (judgment), and "which gaps are load-bearing" (triage), and only a written policy naming the MUST-have tier makes the third one real. Wire Storybook's build into CI as a narrow gate — it should fail on code that doesn't compile, not stand in for visual or interaction regression, which are Chromatic's and the test-runner's jobs respectively. Chromatic is the package `chromatic` (18.1.0), installed as a dev dependency and run via `npx chromatic --project-token`, with the token as a CI secret and `--exit-zero-on-changes` keeping visual diffs from masquerading as build failures. Every snapshot is compared against the last human-**accept**ed baseline, tracked per branch — never against "whatever the last commit rendered." Keep **UI Tests** (automated, baseline-diffed, catches unintentional drift) and **UI Review** (human, merge-base-diffed, reviews intentional change) conceptually and operationally separate, and adopt UI Review only once baselines are clean and UI Tests are green. Control cost with **TurboSnap** (`--only-changed`; captured snapshots bill 1, copied ones bill 0.2) but know its full-rebuild triggers — especially `preview.js` imports and lockfile drift. **Modes** let one story render under multiple global configurations, stack across levels instead of overriding, and key their baselines on the mode *name* — renaming one orphans its history. Name an owner, write the policy down, and revisit whether any of this is worth its cost every quarter rather than assuming the answer once and never checking again.
