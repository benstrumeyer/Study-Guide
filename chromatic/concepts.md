# Chromatic — The Route Up

> Ten rungs from "what does a pixel diff even prove" to owning visual QA policy for a whole product.

This is the source of truth for the lesson set. The arc: understand what visual regression *is for*, get a baseline you trust, learn the human loop, scale it to a team, put it in CI, make it cheap, make it deterministic, make it multi-dimensional, make it a design conversation, then govern it.

Prerequisite: you should be doing (or about to do) the Storybook ladder. Chromatic snapshots stories, so **your Chromatic coverage is exactly your Storybook coverage** — every rung here assumes you can write and organize stories.

Rate yourself first at [rubric.md](./rubric.md). Vocabulary lives in [dictionary.md](./dictionary.md).

---

## Rung 1 — The gap in your test suite

**Cluster:** why visual regression exists
**Lesson:** [L01 — what pixel diffs catch that assertions cannot](./lessons/L01-the-gap-assertions-cannot-see.md)

Unlocks: the ability to say what class of bug you are buying coverage for, and to stop expecting Chromatic to be a better unit test. Unit tests assert on structure and behavior you named in advance; a visual regression tool compares *the whole rendered frame* to a previously accepted one, so it catches the failures nobody thought to assert — cascade collisions, token changes, clipped overflow, broken spacing under a font swap. It also inherits a limitation: it can only see states you turned into stories.

Comes first because every later rung is a cost paid for this specific coverage. If you can't name the coverage, you can't justify the cost.

## Rung 2 — First publish, and what a baseline actually is

**Cluster:** snapshots and baselines
**Lesson:** [L02 — first build, first baseline](./lessons/L02-first-build-and-the-baseline.md)

Unlocks: a working project, a published Storybook, and a correct mental model of the comparison unit. Install `chromatic`, run it with a project token, watch it build your Storybook, render every story in cloud browsers, and capture one snapshot per story per browser per viewport per mode. Nothing diffs on build one — those snapshots *become* the baselines. A baseline is the last snapshot a human accepted, which is a very different thing from "whatever main looks like".

Comes after rung 1 because the multiplication (stories × browsers × viewports × modes) only feels important once you know what you're buying.

## Rung 3 — Diff to decision

**Cluster:** the human review loop
**Lesson:** [L03 — accept, deny, and the anatomy of a diff](./lessons/L03-accept-deny-and-the-diff.md)

Unlocks: the loop the whole product is built around. A change surfaces; you accept it (the new render becomes the baseline) or deny it (flagged as a regression). Accept is a *write*, not a dismissal — this is the single idea most people get wrong, and it's what makes mass-accepting so corrosive.

Comes after rung 2 because you cannot review a diff until you have a baseline to diff against.

## Rung 4 — Branches, baselines, and two different workflows

**Cluster:** team-scale baselines
**Lesson:** [L04 — UI Tests vs UI Review](./lessons/L04-ui-tests-vs-ui-review.md)

Unlocks: the distinction that separates people who use Chromatic from people who fight it. **UI Tests** are the automated guard against *unintentional* change — current build vs stored baseline, covering visual, interaction (play functions), and accessibility checks. **UI Review** is the human sign-off on *intentional* change — the PR branch's latest commit vs the **merge base**, with assigned reviewers and a change-request checklist. Baselines are per-branch and reconciled through Git ancestry.

Comes after rung 3 because both workflows are built on accept/deny; you need the atom before the molecule.

## Rung 5 — Making it a required check

**Cluster:** CI and PR gates
**Lesson:** [L05 — CI integration and PR gates](./lessons/L05-ci-and-pr-gates.md)

Unlocks: visual review that actually blocks bad merges without becoming the thing everyone routes around. Token as a CI secret, `chromatic` in devDependencies, a package script, and a deliberate choice about `--exit-zero-on-changes` versus a hard failure. Linked GitHub repos post per-build status checks; branch protection is what makes them blocking. `--auto-accept-changes` on `main` and why nowhere else.

Comes after rung 4 because you must know which of the two workflows you are gating on before you gate on anything.

## Rung 6 — Paying less for the same coverage

**Cluster:** cost and wall-clock
**Lesson:** [L06 — TurboSnap and the snapshot budget](./lessons/L06-turbosnap-and-the-snapshot-budget.md)

Unlocks: a gate the team will tolerate. `--only-changed` uses Git history plus the bundler dependency graph to snapshot only affected stories and copy the rest; captured snapshots bill 1, copied ones 0.2. Then the real skill: knowing every full-rebuild trigger and auditing `preview.js` for barrel-file global decorators that quietly invalidate everything.

Comes after rung 5 because optimization without a gate is premature; once CI runs on every PR, cost and wall-clock become the binding constraint.

## Rung 7 — Determinism

**Cluster:** flake elimination
**Lesson:** [L07 — killing flake at the story level](./lessons/L07-killing-flake.md)

Unlocks: diffs people believe. Fonts, images, animation, `new Date()`, `Math.random()`, and network are the six things that make a snapshot move when the code didn't. The fix is almost always in the story, not in the accept button — a flaky suite trains reviewers to mass-accept, which silently deletes the value earned in rungs 1-6.

Comes after rung 6 because TurboSnap makes flake *more* expensive to ignore: an unstable story defeats the copy path and re-captures forever.

## Rung 8 — More than one truth per story

**Cluster:** modes and combinatorics
**Lesson:** [L08 — modes, themes, viewports, locales](./lessons/L08-modes-and-combinatorics.md)

Unlocks: multi-theme, multi-viewport, multi-locale coverage without a snapshot explosion. Modes are Storybook **globals** plus decorators that read them, conventionally declared in `.storybook/modes.ts` and applied through `parameters.chromatic.modes` at project, component, or story level — where they **stack/merge rather than override**. Each mode has independent baselines and approvals keyed on the **mode name**, so renaming one orphans its baseline.

Comes after rung 7 because every mode multiplies the snapshot count, and multiplying a flaky, expensive suite is how teams abandon the tool.

## Rung 9 — Design/code parity — LOAD-BEARING

**Cluster:** the designer's seat at the table
**Lesson:** [L09 — Chromatic as design/code parity](./lessons/L09-design-code-parity.md)

Unlocks: the thing Chromatic is actually *for* on a mature team. Once the built UI is published, versioned, and diffed on every PR, it becomes the artifact of record — and drift between Figma and shipped code stops being an argument and becomes a decision with a diff attached. UI Review's assigned reviewers and change-request checklist are the mechanism that puts a designer's approval inside the merge path. Which means your story coverage is now a *design* concern: empty, error, overflow, long-string, and dark-theme states are the states a designer needs to see. Also the honest limit — Chromatic tells you the render moved, never that the design was wrong.

Comes after rung 8 because you cannot host a design conversation until the diffs are trustworthy (rung 7) and the themes and viewports designers care about are actually captured (rung 8). Pairs with [../design-systems/_index.md](../design-systems/_index.md) and [../ui-visual-design/_index.md](../ui-visual-design/_index.md).

## Rung 10 — Governing visual QA

**Cluster:** policy and ownership
**Lesson:** [L10 — governing visual QA across a team and product](./lessons/L10-governing-visual-qa.md)

Unlocks: an owner's view. What blocks merge and what is advisory; who may accept a baseline; the snapshot budget as an allocation of money, wall-clock, *and* reviewer attention; where visual regression sits relative to the rest of the suite; and where not to use it at all. The structural fix for rubber-stamping — shrink the matrix, kill the flake, delete the gratuitous stories — rather than asking people to try harder.

Comes last because governance is only credible once you've personally felt every cost it's allocating. Read alongside [../testing-strategy/_index.md](../testing-strategy/_index.md) and [../testing-in-ci/_index.md](../testing-in-ci/_index.md).
