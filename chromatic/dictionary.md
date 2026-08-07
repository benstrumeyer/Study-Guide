# Dictionary

> Every term you'll meet across this guide's 10 rungs, plain-English, with where it actually shows up.

## Core Chromatic concepts

**Snapshot** — A pixel-perfect capture of one story, rendered in a cloud browser, for one combination of browser × viewport × mode. Chromatic takes one every build. Shows up in: [L01](./lessons/L01-the-gap-assertions-cannot-see.md), [L02](./lessons/L02-first-build-and-the-baseline.md).

**Baseline** — The last snapshot for a given story (and mode) that a human accepted. Every new snapshot is diffed against it. Baselines are tracked per branch and reconciled through Git ancestry. Shows up in: [L02](./lessons/L02-first-build-and-the-baseline.md), [L03](./lessons/L03-accept-deny-and-the-diff.md), [L08](./lessons/L08-modes-and-combinatorics.md).

**Diff** — What Chromatic shows when a new snapshot differs from its baseline: a pixel-level visual comparison, usually with an overlay/toggle view highlighting changed regions. Shows up in: [L03](./lessons/L03-accept-deny-and-the-diff.md).

**Accept** — The reviewer action that promotes the new snapshot to be the new baseline, i.e. "yes, this change is intentional." Shows up in: [L03](./lessons/L03-accept-deny-and-the-diff.md).

**Deny** — The reviewer action that flags a diff as an unintended regression rather than accepting it as the new baseline. Shows up in: [L03](./lessons/L03-accept-deny-and-the-diff.md).

**Build** — One invocation of `npx chromatic` (locally or in CI): Storybook gets built, every story is snapshotted, and the results are compared against baselines. Shows up in: [L02](./lessons/L02-first-build-and-the-baseline.md), [L05](./lessons/L05-ci-and-pr-gates.md).

**UI Tests** — The automated regression-guard workflow: compares the current build to stored baselines to catch *unintentional* changes. Covers visual diffs, interaction tests (play functions), and accessibility tests (axe-core). Shows up in: [L04](./lessons/L04-ui-tests-vs-ui-review.md).

**UI Review** — The human collaboration workflow for *intentional* changes before merge: diffs the latest PR-branch commit against the merge base, assigns reviewers, tracks change requests as a checklist, requires all assigned reviewers to approve. Adopted later in the cycle than UI Tests. Shows up in: [L04](./lessons/L04-ui-tests-vs-ui-review.md), [L09](./lessons/L09-design-code-parity.md).

**Merge base** — The shared Git ancestor of a PR branch and its target branch; what UI Review diffs the PR's latest commit against. Shows up in: [L04](./lessons/L04-ui-tests-vs-ui-review.md).

**Change request** — A reviewer's flagged objection during UI Review, tracked as a checklist item that must be resolved before the review passes. Shows up in: [L04](./lessons/L04-ui-tests-vs-ui-review.md).

## TurboSnap and performance

**TurboSnap** — An optimization that reads Git history plus the bundler dependency graph to figure out which story files a commit actually affects, capturing new snapshots only for those and copying the rest from baseline. Enabled via `--only-changed`. Shows up in: [L06](./lessons/L06-turbosnap-and-the-snapshot-budget.md).

**Snapshot budget** — The practical ceiling on how many snapshots a team can afford per build/month, driven by billing (captured snapshots cost more than copied ones) and by how many modes/viewports multiply each story. Shows up in: [L06](./lessons/L06-turbosnap-and-the-snapshot-budget.md).

**Full rebuild (TurboSnap fallback)** — What happens when TurboSnap can't safely trace changes — e.g. `package.json` changes without a matching lockfile, Storybook config changes, a file imported by `preview.js` changes, static folder contents change, `--force-rebuild` is passed, or infrastructure/browser versions change. Every story gets freshly captured. Shows up in: [L06](./lessons/L06-turbosnap-and-the-snapshot-budget.md).

**`--untraced`** — CLI flag that excludes specific files from TurboSnap's dependency tracing, so changes to them don't trigger over-invalidation. Shows up in: [L06](./lessons/L06-turbosnap-and-the-snapshot-budget.md).

**`--externals`** — CLI flag that declares non-bundled assets Chromatic should still watch for changes (e.g. static files not seen by the bundler graph). Shows up in: [L06](./lessons/L06-turbosnap-and-the-snapshot-budget.md).

**Barrel file over-invalidation** — The failure mode where a global decorator is imported from a barrel file re-exporting many modules, so touching any of them looks (to TurboSnap) like touching `preview.js`, forcing unnecessary full rebuilds. Shows up in: [L06](./lessons/L06-turbosnap-and-the-snapshot-budget.md).

## Flake

**Flake (visual flake)** — A snapshot that differs from its baseline for reasons unrelated to a real UI change: animation timing, network-dependent content, font loading races, non-deterministic data. Produces false-positive diffs that erode trust in UI Tests. Shows up in: [L07](./lessons/L07-killing-flake.md).

**SteadySnap** — A Chromatic feature aimed at reducing flake by stabilizing rendering: tracking browser activity, freezing dynamic content, and using burst capture before snapshotting. Shows up in: [L07](./lessons/L07-killing-flake.md).

**Deterministic story** — A story authored so it renders the same pixels every time: fixed mock data, disabled/frozen animations, no live timestamps or randomness. The main defense against flake at the story level. Shows up in: [L07](./lessons/L07-killing-flake.md).

## Modes, themes, and combinatorics

**Mode** — A named global configuration (e.g. a theme + viewport pairing) that one story can be snapshotted under, built on Storybook globals plus decorators that read them. Defined by convention in `.storybook/modes.ts` and applied via `parameters: { chromatic: { modes: {...} } }`. Shows up in: [L08](./lessons/L08-modes-and-combinatorics.md).

**Global (Storybook global)** — A piece of Storybook-wide state (like `theme` or `locale`) that decorators can read to change how a story renders, independent of that story's own args. The mechanism modes, theme addons, and i18n addons are all built on. Shows up in: [L08](./lessons/L08-modes-and-combinatorics.md).

**Viewport** — A configured screen-size preset a story can be rendered at; one axis commonly combined into modes (e.g. "large" vs "small"). Shows up in: [L08](./lessons/L08-modes-and-combinatorics.md).

**Mode stacking** — Modes defined at project, component, and story level merge together rather than one level overriding another. Shows up in: [L08](./lessons/L08-modes-and-combinatorics.md).

**Combinatorial explosion (snapshot multiplication)** — Each additional active mode multiplies the snapshot count for every story it applies to, which is why modes must be chosen deliberately against the snapshot budget. Shows up in: [L06](./lessons/L06-turbosnap-and-the-snapshot-budget.md), [L08](./lessons/L08-modes-and-combinatorics.md).

**Mode-orphaned baseline** — What happens if a mode is renamed: since baselines are keyed on the mode name alone, the old name's approval history is abandoned and a fresh baseline has to be built from scratch. Shows up in: [L08](./lessons/L08-modes-and-combinatorics.md).

## CI and process

**PR gate / status check** — A required check (e.g. "UI Tests", "Storybook Publish", "UI Review") that a linked GitHub repo posts on every build; can be made blocking via branch protection rules. Shows up in: [L05](./lessons/L05-ci-and-pr-gates.md).

**`CHROMATIC_PROJECT_TOKEN`** — The secret identifying which Chromatic project a CI build reports to; set once in the CI provider's secrets store. Shows up in: [L05](./lessons/L05-ci-and-pr-gates.md).

**`--exit-zero-on-changes`** — CLI flag so a build doesn't fail CI merely because visual diffs exist (as opposed to a true build/infra error) — diffs still need review, they just don't block the pipeline outright. Shows up in: [L05](./lessons/L05-ci-and-pr-gates.md).

**`--auto-accept-changes`** — CLI flag that auto-approves diffs as the new baseline on a given branch, typically `main`, since anything merged to main is presumed intentional. Shows up in: [L05](./lessons/L05-ci-and-pr-gates.md).

**Branch protection rule** — A GitHub repo setting that makes a status check (like "UI Tests") mandatory before a PR can merge. Shows up in: [L05](./lessons/L05-ci-and-pr-gates.md), [L10](./lessons/L10-governing-visual-qa.md).

**`chromatic.config.json`** — Optional project-root config file for Chromatic settings, using camelCase keys (as opposed to the CLI's kebab-case flags). Shows up in: [L05](./lessons/L05-ci-and-pr-gates.md).

**Dry run (`--dry-run`)** — Runs the Chromatic pipeline without publishing results, useful for checking what a build would do before committing to it. Shows up in: [L05](./lessons/L05-ci-and-pr-gates.md).

## Storybook fundamentals (as context for Chromatic)

**Story** — A single, named rendering of a component in a specific state (a given set of args); the atomic unit Chromatic snapshots. Shows up in: [L01](./lessons/L01-the-gap-assertions-cannot-see.md), [L02](./lessons/L02-first-build-and-the-baseline.md).

**CSF (Component Story Format)** — The file format for writing stories: a default-exported `meta` object plus named story exports. CSF3 is the current stable form; "CSF Factories" (`defineMain`/`definePreview`) is a newer, Preview-status, React-first alternative — not yet GA for Angular. Shows up in: [L02](./lessons/L02-first-build-and-the-baseline.md).

**Args** — The props/inputs a story is rendered with; changing args re-renders the story, which is what lets one component definition produce many distinct stories/snapshots. Shows up in: [L01](./lessons/L01-the-gap-assertions-cannot-see.md), [L08](./lessons/L08-modes-and-combinatorics.md).

**Play function** — Code attached to a story that simulates user interaction (click, type, hover, drag) after render, used by UI Tests' interaction-testing layer. Shows up in: [L04](./lessons/L04-ui-tests-vs-ui-review.md), [L07](./lessons/L07-killing-flake.md).

**Decorator** — A wrapper function that supplies surrounding context (providers, layout, theme) around a story's render. Modes are implemented via decorators reading globals. Shows up in: [L08](./lessons/L08-modes-and-combinatorics.md).

**`.storybook/preview.ts`** — Global Storybook config: `parameters`, `decorators`, `globalTypes`, `initialGlobals`, `tags`. Anything imported here is watched closely by TurboSnap, since a change here invalidates broadly. Shows up in: [L06](./lessons/L06-turbosnap-and-the-snapshot-budget.md).

**Accessibility test (axe-core)** — An automated check for accessibility violations, run as part of UI Tests alongside visual and interaction tests. Shows up in: [L04](./lessons/L04-ui-tests-vs-ui-review.md).

## Design/code parity and governance

**Design/code parity** — The practice of using Chromatic's visual diffs to verify that shipped UI actually matches design intent, not just that it matches its own prior baseline — extending review beyond "did anything change" to "does this match the design." Shows up in: [L09](./lessons/L09-design-code-parity.md).

**Reviewer assignment** — In UI Review, the explicit list of people who must approve a PR's visual diffs before the review workflow passes. Shows up in: [L04](./lessons/L04-ui-tests-vs-ui-review.md), [L09](./lessons/L09-design-code-parity.md).

**Visual QA governance** — Team- and product-level policy for how visual regression testing is owned, scaled, and enforced: who triages diffs, what's blocking vs advisory, how snapshot budget is allocated across teams, and how the practice is kept from rotting as the product grows. Shows up in: [L10](./lessons/L10-governing-visual-qa.md).

**Snapshot ownership** — Governance question of who is responsible for triaging a given story's diffs — usually whoever owns the component, not whoever happened to touch the PR. Shows up in: [L10](./lessons/L10-governing-visual-qa.md).
