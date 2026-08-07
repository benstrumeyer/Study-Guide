# Chromatic — Rate Yourself 1-10

> Find your rung: each level lists what you can actually do and what you actually know, not how you feel about it.

Read from level 1 down. Your real level is the **last one where every bullet is true of you**. Then start the ladder at [concepts.md](./concepts.md) one rung above it.

---

## Level 1 — You know what visual regression testing is for

- You can state, in one sentence, what a snapshot is: a rendered image of one story, in one browser, at one viewport, under one mode.
- You can name a class of bug that a unit test passes through silently — a CSS specificity collision, a dropped `overflow: hidden`, a token change that makes text the same color as its background.
- You know Chromatic renders **stories**, so its coverage is exactly the coverage of your Storybook — no stories for a state means no snapshots for that state.
- You can distinguish "the assertion failed" (a test) from "the picture changed" (a diff that a human must judge).
- You know the tool is the npm package `chromatic`, installed as a devDependency.

## Level 2 — You can publish a build and read a baseline

- You can run `npx chromatic --project-token <token>` against a local repo and get a published Storybook URL back.
- You can explain what a **baseline** is: the last snapshot for a given story that a human accepted — not "the last build", not "main".
- You can explain why the first build has no diffs: there is nothing to compare against, so every snapshot becomes an initial baseline.
- You know snapshot count = stories × browsers × viewports × modes, and can compute it for your own project before running a build.
- You keep the project token out of the repo and in an environment variable / CI secret.
- You know a build uploads a *built* Storybook, and that `--storybook-build-dir` lets you hand Chromatic one you already built.

## Level 3 — You can drive the review workflow

- Given a diff, you decide **accept** (this render is now correct; it becomes the baseline) or **deny** (this is a regression) — and you know accept is a write, not a dismissal.
- You can find the specific region that changed in a diff rather than eyeballing the whole frame.
- You can tell a *real* change from *noise*, and when you see noise you fix the story rather than accepting the diff.
- You know that accepting a change on a branch does not silently bless it everywhere; baselines are tracked per branch.
- You never mass-accept a build you haven't looked at, and you can articulate why that habit destroys the value of the tool.
- You can explain a denied change back to the author in terms of what visually broke, not "Chromatic is red".

## Level 4 — You can run baselines for a team

- You can explain the difference between **UI Tests** and **UI Review** without hedging: UI Tests compare a build to its stored baseline to catch *unintentional* change (visual, interaction/play-function, and accessibility); UI Review compares the PR branch's latest commit to the **merge base** to get humans to sign off on *intentional* change.
- You know UI Review supports assigned reviewers and a change-request checklist, and that all assigned reviewers must approve before it passes.
- You know Chromatic's own sequencing advice: adopt UI Review *after* baselines are approved and UI Tests are green — not on day one.
- When a long-lived branch shows a wall of diffs, you can diagnose it as a baseline-ancestry problem rather than a rendering problem.
- You can onboard a teammate to the accept/deny loop without them needing you present.

## Level 5 — You can make visual review a PR gate

- You can wire `CHROMATIC_PROJECT_TOKEN` as a CI secret and add a script such as `"chromatic": "chromatic --exit-zero-on-changes"`.
- You can explain exactly what `--exit-zero-on-changes` buys you: the build still reports changes, but the CI job doesn't fail merely because diffs exist — you move the blocking decision to the status check instead of the exit code.
- You know a linked GitHub repo posts per-build status checks ("UI Tests", "Storybook Publish", and "UI Review" when enabled) and that branch protection is what makes them blocking.
- You can justify `--auto-accept-changes` on a specific branch (typically `main`, post-merge) and explain the risk of using it anywhere else.
- You can diagnose a stalled PR gate: is it awaiting *snapshot capture*, awaiting *human accept*, or awaiting *assigned reviewers*? Those have three different fixes.
- You know config can live in `chromatic.config.json` with **camelCase** keys, mirroring the kebab-case CLI flags.

## Level 6 — You can control cost and wall-clock

- You can turn on TurboSnap with `--only-changed` (or `onlyChanged` in config) and explain the mechanism: Git history plus the bundler dependency graph decides which stories a commit actually affects; the rest are copied from the baseline.
- You know the billing asymmetry — a captured snapshot bills 1, a copied one bills 0.2 — and can therefore predict when TurboSnap saves nothing.
- You can recite the full-rebuild triggers and check them against a build that unexpectedly ran full: `package.json` changed without a valid lockfile; Storybook config changed; anything imported by `preview.js` changed; static folder contents changed; `--externals` files changed; `--force-rebuild`; infrastructure upgrade; new browser added.
- You have audited `preview.js` for global decorators pulled from barrel files, and you know why that single import can invalidate every story.
- You can reach for `--untraced` and `--externals` deliberately, and state what each one removes from the dependency trace.
- You know the other levers: `--only-story-names`, `--skip`, `--dry-run`, `--zip`.

## Level 7 — You can kill flake

- Given a story that diffs on every build with no code change, you can enumerate the usual suspects in order: font loading, image loading, in-flight animation/transition, `new Date()`, `Math.random()`, and un-stubbed network.
- You freeze time and randomness at the story level rather than patching the diff away by accepting it.
- You make fonts deterministic rather than hoping they've loaded — and you can explain why a late-swapping webfont produces a metric shift that looks like a layout bug.
- You stub network in the story so the snapshot never depends on a live service or a loading spinner's timing.
- You can tell a *flaky snapshot* (same code, different pixels) from a *genuinely nondeterministic component* (the component itself renders differently each mount) and fix the right one.
- You know Chromatic ships flake-reduction machinery of its own (SteadySnap — stabilizing rendering, freezing dynamic content, burst capture) and you check the current docs before claiming how it is configured.

## Level 8 — You can design a mode matrix

- You can write `.storybook/modes.ts` exporting an `allModes` object and apply it via `parameters: { chromatic: { modes: { ... } } }`.
- You know modes are built on Storybook **globals** plus decorators that read those globals — the same mechanism the theme and i18n addons use — not a separate Chromatic-only concept.
- You know modes applied at project, component, and story level **stack/merge** rather than override, and you can predict the effective set for a given story.
- You know each mode carries **independent baselines and independent approvals**, keyed on the **mode name alone** — so you never casually rename a mode, because that orphans its baseline and creates a fresh one.
- You can do the combinatorics out loud: themes × viewports × locales × stories, and then argue for a deliberately smaller matrix with a stated rationale for each surviving cell.
- You can decide which components deserve the full matrix and which deserve one mode, instead of applying the matrix globally.

## Level 9 — You can run design/code parity through Chromatic

- You can set up a review loop where a designer sees the *shipped component* — not a screenshot, not a Figma frame — and comments on the actual diff before merge.
- You use UI Review's assigned-reviewer + change-request checklist as the mechanism that puts a designer's approval in the merge path, rather than as an FYI notification.
- You can articulate the parity direction honestly: Chromatic makes the built UI the artifact of record, so drift shows up as a *decision* — either the code changes or the design file does.
- You write stories that represent the states a designer actually cares about (empty, error, overflow, long strings, dark theme), because a design review is only as good as the states you snapshotted.
- You can run a design-token change through the system and read the blast radius from the diff list, then walk a designer through which changes were intended.
- You can say what Chromatic does *not* solve: it will not tell you the design was wrong, only that the render moved. Parity is a conversation the tool hosts, not a check it performs.
- You cross-reference the visual language work in [../design-systems/_index.md](../design-systems/_index.md) and [../ui-visual-design/_index.md](../ui-visual-design/_index.md) rather than treating pixel diffs as the whole of design quality.

## Level 10 — You govern visual QA across a product

- You can write the team's policy: what blocks merge, what is advisory, who may accept a baseline, and what happens on `main`.
- You can defend the snapshot budget as an engineering tradeoff — cost, wall-clock, and reviewer attention are all finite, and you have allocated all three deliberately.
- You can place visual regression correctly against the rest of the pyramid, deferring to [../testing-strategy/_index.md](../testing-strategy/_index.md) and [../integration-e2e-testing/_index.md](../integration-e2e-testing/_index.md) instead of over-claiming coverage.
- You can spot and name the failure mode where reviewers accept everything, and you have a structural fix (smaller matrix, less flake, fewer gratuitous stories) rather than a scolding.
- You can onboard a new repo to the whole workflow — publish, baseline, gate, TurboSnap, modes, review — and hand the ownership to someone else.
- You know when *not* to use Chromatic on a surface, and can say so without it reading as a retreat.
