# Debugging Playbook: Chromatic

This is the reference you reach for when a Chromatic build is red, a snapshot won't stabilize, TurboSnap is behaving strangely, or a diff makes no sense. It assumes you already know the mental model from [L01](./lessons/L01-the-gap-assertions-cannot-see.md) through [L03](./lessons/L03-accept-deny-and-the-diff.md) — this file is about what to do when that model and reality disagree.

The organizing idea: almost every Chromatic "bug" is actually a bug in one of three other places — Storybook's render, your CI environment, or your own mental model of what a baseline is — showing up *at* Chromatic. Debugging Chromatic well means resisting the urge to treat the diff viewer as the crime scene. It's usually just where the body was found.

## Failure Taxonomy

Sort every Chromatic complaint into one of these five buckets before you touch anything. The bucket determines the whole rest of your investigation, so get this right first.

**1. Rendering failures.** The story never produces a usable pixel at all — a blank canvas, an error boundary, an infinite spinner, a component that throws during `render`. These show up as a failed or errored snapshot, not a diff. The bug is in Storybook or your component code, and Chromatic is just the messenger. Confusingly, these sometimes *also* show a pixel diff against the last-good baseline, which tempts you to treat them as a visual regression instead of a crash.

**2. True visual regressions.** The component genuinely renders differently than the accepted baseline, and the difference reflects a real code or style change — a CSS rule that leaked scope, a shifted layout, a font that didn't load, a color token that changed. This is the case the whole tool exists for. The fix is in your code, not in Chromatic.

**3. Flake — non-deterministic rendering.** The *same* commit, same story, same environment produces different pixels on different runs. Root causes cluster around: unseeded animation/transition timing, `Math.random()` or date/time-dependent content, font loading races, network-dependent images, and third-party widgets (maps, charts, video players) that render asynchronously. Flake is the single most time-expensive category because it defeats the normal "look at the diff, understand the diff" workflow — the diff is real, but it doesn't mean what a real regression means. See [L07](./lessons/L07-killing-flake.md) for the fixes; this file is about *recognizing* flake versus a true regression, which is the harder skill.

**4. Baseline/branch confusion.** Baselines are tracked per branch and reconciled through Git ancestry, and each mode gets independent baselines keyed on mode name alone. A large share of "why is Chromatic comparing against the wrong thing" reports are not bugs — they're a misunderstanding of which baseline a given build is being diffed against, especially after a rebase, a squash-merge, or a mode rename. A renamed mode orphans its old baseline and silently starts a new one, which reads exactly like "all snapshots in this mode are suddenly failing" until you know to look for it.

**5. Infrastructure and scoping failures.** The build fails, times out, publishes the wrong Storybook, or snapshots the wrong set of stories — none of which has anything to do with what your components look like. Causes: a stale or missing `CHROMATIC_PROJECT_TOKEN`, a broken `build-storybook` step upstream of Chromatic entirely, TurboSnap tracing the wrong dependency graph (see the TurboSnap section in bisection below), or a CI cache serving a stale `node_modules`/Storybook build. Also in this bucket: UI Tests vs. UI Review confusion — a team expects a merge-base diff (UI Review) but is looking at a baseline diff (UI Tests), or vice versa. If you haven't internalized the distinction, re-read [L04](./lessons/L04-ui-tests-vs-ui-review.md) before debugging further, because half of what looks like "Chromatic is confused" is actually "I'm looking at the wrong workflow's output."

The taxonomy matters because the fix lives in a different place for each bucket: bucket 1 and 2 are code bugs, bucket 3 is a test-authoring problem, bucket 4 is a mental-model problem, bucket 5 is a CI/config problem. Spending an hour reading pixel diffs for a bucket-5 problem is the single most common way to waste a debugging session on this tool.

## The Triage Sequence

Work this in order. Don't skip ahead to "read the diff" until you've ruled out the cheaper checks — a five-second glance at build status catches a large fraction of reported issues before you ever open the diff viewer.

1. **Did the build itself succeed?** Check for a failed build (not just a failed check) before looking at any snapshot. A failed `build-storybook` step, a missing project token, or a Chromatic infrastructure error produces no useful snapshots at all — everything downstream is noise until this is green.

2. **Is this UI Tests or UI Review?** Confirm which status check you're looking at. UI Tests compares against the accepted baseline (regression detection); UI Review compares the latest commit against the merge base (intentional-change review). They will legitimately show different diffs for the same commit. If a teammate says "Chromatic is showing me something weird," the first question is which of the two they're looking at.

3. **Is it one story or many?** One story failing points at that component or its story file. A whole swath of unrelated stories failing at once points at something global: a `preview.js` decorator, a theme provider, a global CSS change, a font file, or — if it's isolated to one mode across many stories — a `modes.ts` config change. Global failures are diagnosed top-down (check what changed in shared config); single-story failures are diagnosed bottom-up (check what changed in that component or story).

4. **Is it new, or has it always been failing?** Check whether the story has a prior accepted baseline at all. A story failing on its very first build isn't a regression — there is nothing to regress against yet ([L02](./lessons/L02-first-build-and-the-baseline.md)). This sounds obvious but is a frequent false alarm on new components or newly-added modes, where "no baseline yet" reads identically to "regression" in a quick glance at a red check.

5. **Re-run before you dig in — but treat the re-run result as data, not a fix.** If the same commit produces a different result on a second run, you've just confirmed flake (bucket 3) and should stop looking for a code regression. If it reproduces identically, move to localization.

6. **Only now, open the diff viewer.** Look at the actual pixel diff. Is the shape of the change consistent with a real code change in this PR (bucket 2), or does it look like noise — anti-aliasing shimmer, a shifted timestamp, a different random seed, a spinner caught mid-frame (bucket 3)?

## Localization and Bisection

Once you know *that* something is wrong, you need to find *where*. Chromatic gives you two axes to bisect on: the commit axis and the story/mode axis.

**Bisecting on commits.** Because baselines are tracked per branch through Git ancestry, you can walk backward through the commit history of a branch and re-run Chromatic (or inspect prior builds) to find the exact commit where a story's snapshot first changed. This is standard `git bisect`-style reasoning applied to a visual property instead of a boolean test result. It is the most reliable way to answer "did I do this, or was it already broken" — far more reliable than reading a diff and guessing which line of a CSS file is responsible.

**Bisecting on scope with `--only-story-names`.** When you suspect a specific story or a narrow set of stories, use `--only-story-names` to restrict a debug run to just those, which shortens your feedback loop dramatically versus waiting on a full snapshot run every time.

**Bisecting on mode.** If a failure is confined to one mode (say, `dark desktop` but not `light mobile`), the bug is almost certainly in whatever the mode toggles — a theme decorator, a CSS variable, a viewport-dependent layout rule — not in the component's baseline markup. Check `.storybook/modes.ts` and the decorator that reads the corresponding global before assuming the component itself is broken. Remember modes stack across project/component/story level, so the effective mode config for a failing story might be a merge of settings from multiple files — read all of them, not just the nearest one.

**Bisecting TurboSnap scope problems.** If stories you expect to be captured are instead being silently copied from baseline (or vice versa — stories you didn't touch are being recaptured), the dependency graph TurboSnap built doesn't match your mental model of what changed. Concretely:
- Check whether `preview.js` imports something broad (a barrel file, a global theme import) — TurboSnap treats any file imported by `preview.js` as affecting *every* story, which over-invalidates and defeats the whole optimization ([L06](./lessons/L06-turbosnap-and-the-snapshot-budget.md) covers the budget mechanics; this is the debugging angle on the same fact).
- Check whether `package.json` changed without a matching, in-sync lockfile — this forces a full rebuild, which looks like "TurboSnap stopped working" but is actually TurboSnap correctly falling back.
- Use `--untraced` to explicitly exclude files you know are irrelevant to visual output (config, docs, test-only utilities) if they're incorrectly pulling stories into the traced set.
- Use `--externals` to declare assets that affect rendering but aren't part of the bundler graph, if changes to those files aren't triggering recaptures when they should.
- `--debug` on the CLI surfaces more of what TurboSnap decided and why — reach for it before guessing.

**Bisecting with `--dry-run`.** When you're not sure what a given CLI invocation and config combination will actually snapshot, `--dry-run` lets you see the plan without spending a real build against your snapshot quota — cheaper than finding out by burning billed snapshots on a misconfigured run.

## The Hard Bugs

These are the categories that eat a day if you don't recognize them early. Each one masquerades as something simpler.

**"It only fails in CI."** The classic. Chromatic renders in cloud browsers, so any local-only source of visual truth — a system font substitution, a locally-cached web font, a locale/timezone difference, a different color-profile — will produce a consistent local render and an inconsistent CI one. This is not a Chromatic bug; it's an environment-parity bug that Chromatic is uniquely positioned to expose, because it's the first thing in your pipeline that actually looks at pixels. Don't spend time distrusting Chromatic here — spend time finding the environment divergence.

**Flake that only shows up at scale.** A story with an animation, a third-party widget, or async data can pass ten builds in a row and then fail once, weeks later, with no code change at all. This is bucket 3 flake with a long feedback loop, which makes it especially expensive: by the time it recurs, you've forgotten the context from the last time it happened. The fix belongs in [L07](./lessons/L07-killing-flake.md) (freezing dynamic content, disabling animation, mocking time/network), and SteadySnap is a Chromatic-side mitigation aimed at exactly this category — but treat any specific claim about how SteadySnap is configured as unverified until you've checked current docs; don't guess at flags for it.

**Baseline drift across a rename or restructure.** Renaming a component, a story, or — especially — a mode does not carry the baseline forward. Modes are keyed on mode name alone, so `dark desktop` renamed to `dark-desktop` starts a fresh, empty baseline history, and every story under it will read as "changed" even though nothing about the rendered output moved. This is one of the more expensive hard bugs because the diff viewer shows you a real, legitimate-looking pixel diff (old baseline had content, new "baseline" is the first capture) and nothing in the UI screams "this is a rename artifact, not a regression" — you have to already know the mode-keying rule to recognize the pattern.

**The merge-base moved out from under a long-lived PR review.** Because UI Review diffs the latest commit against the merge base of the PR branch and its target, a PR that sits open for a long time while `main` advances can show UI Review diffs that include changes that landed on `main`, not just changes made in the PR. Reviewers report "I didn't touch that component, why is it in my review" — the honest answer is usually "someone else's change reached the merge base and Chromatic is including it," which is confusing right up until you remember what UI Review actually diffs against. (The precise mechanics of baseline propagation across merge/squash/rebase aren't fully documented — if this is the actual root cause of a specific confusing case, verify against current Chromatic docs rather than assuming a specific propagation rule.)

**A dependency-graph blind spot in TurboSnap.** The nastiest version of the TurboSnap bisection problem above: a story silently stops getting fresh snapshots because the file that actually affects its render isn't reachable in the bundler's dependency graph the way you'd expect — a dynamic import, a runtime-only asset reference, a CSS file loaded outside the normal import chain. The story looks "fine" (no diff, no failure) because it's being copied from baseline, but that's exactly the danger: a real visual regression can go unnoticed because TurboSnap decided, incorrectly, that the story wasn't affected. This is the one hard bug where the failure mode is silence rather than noise, which is why it eats a day — nothing is red, so nothing prompts you to look.

## False Trails

Things that look like the cause but usually aren't. Cross these off quickly rather than pulling the thread.

- **"The diff viewer's alignment is off."** Before concluding the visual comparison itself is broken, check whether the story is actually rendering at a different size or scroll position than the baseline (a viewport/mode mismatch), which produces a diff that looks like a rendering bug but is a config mismatch.
- **"Chromatic is randomly flagging things that didn't change."** Re-check whether the story reads from `Date.now()`, `Math.random()`, or any uncontrolled external state before assuming Chromatic's diffing algorithm is unreliable. It almost always is not; the story is.
- **"It works on my machine's Storybook, so the component is fine."** Local Storybook and Chromatic's cloud-browser render are not the same environment. Passing locally rules out nothing about fonts, locale, timezone, or network-dependent assets.
- **"The addon must be misconfigured."** Before assuming a Chromatic-side or Storybook-addon-side misconfiguration, check the boring things first: is `CHROMATIC_PROJECT_TOKEN` actually set in this specific CI context (not just present in the repo secrets list, but reaching the job); is the build script that ran actually the one you think ran (`--build-script-name`, or a pre-built dir via `--storybook-build-dir`); did the story you're debugging even get included by `--only-story-names`/`--skip` filters from an earlier debugging pass that never got removed.
- **"TurboSnap must be broken" (when a full rebuild happens).** A full rebuild is the *correct*, documented behavior in several cases — `package.json` changing without a synced lockfile, Storybook config changes, a `preview.js`-imported file changing, static folder changes, an `--externals`-named file changing, `--force-rebuild`, an infra upgrade, or a new browser being added. Seeing more snapshots captured than expected is TurboSnap working as designed, not TurboSnap failing.
- **"The whole file must be haunted."** When one story out of many in a file fails, resist rewriting the whole story file. The scope of the failure (one story vs. many) already told you the likely blast radius in the triage sequence above — don't discard that signal.

## When to Stop Debugging

Chromatic debugging has a real stopping condition, unlike some categories of bug where "keep looking" is always technically correct. Stop and change tactics when:

- **You've confirmed flake, and you're still trying to explain the pixel diff as a code regression.** Once re-running the identical commit produces a different result, further staring at that particular diff is wasted effort — the fix is in [L07](./lessons/L07-killing-flake.md) (freeze the dynamic content, mock the network, disable the animation), not in explaining this specific diff.
- **You've confirmed the build itself failed and you're still reading pixel diffs.** Fix the build first. Nothing about component appearance is diagnosable from a build that never produced a snapshot.
- **You're arguing about whether a diff is "real" without knowing which workflow (UI Tests vs. UI Review) produced it.** Stop and establish that fact before continuing the argument — it changes what "real" even means for that diff.
- **You've spent real time debugging TurboSnap scope and could instead just force a full rebuild to get ground truth.** `--force-rebuild` (or removing `--only-changed` for one run) gives you an unambiguous baseline for comparison. Trading a slower single run for certainty is usually the right call once you've spent more than a few minutes reasoning about the dependency graph in the abstract.
- **The disagreement is about design intent, not correctness.** If the pixels are accurately reflecting a real, deliberate code change, and the question is "should we accept this," that is not a debugging question anymore — it's a design/product decision that belongs in UI Review with reviewers assigned, not in further technical investigation. Move it there rather than continuing to dig for a technical explanation that doesn't exist. See [L09](./lessons/L09-design-code-parity.md).
- **You've hit the edges of what's actually documented.** Some behaviors here — SteadySnap's exact configuration, precise baseline propagation across merge/squash/rebase, the full addon-consolidation history past Storybook 10.0 — aren't nailed down in what's verifiable right now. If your investigation depends on one of these specifics, say so explicitly and go check current docs rather than debugging further against an assumption.

## See Also

- [L04 — UI Tests vs. UI Review](./lessons/L04-ui-tests-vs-ui-review.md) — the distinction that resolves a large share of "Chromatic is confused" reports.
- [L06 — TurboSnap and the snapshot budget](./lessons/L06-turbosnap-and-the-snapshot-budget.md) — the mechanics behind the TurboSnap bisection steps above.
- [L07 — Killing flake at the story level](./lessons/L07-killing-flake.md) — the fixes for everything filed under bucket 3.
- [L08 — Modes, themes, viewports, locales](./lessons/L08-modes-and-combinatorics.md) — background on mode keying and stacking, relevant to the baseline-drift hard bug.
- [concepts.md](./concepts.md) and [dictionary.md](./dictionary.md) — term-level definitions if any vocabulary here (baseline, merge base, TurboSnap trace) is unfamiliar.
- [../testing-strategy/_index.md](../testing-strategy/_index.md) — where visual regression testing fits among the other layers of a test strategy.
- [../testing-in-ci/_index.md](../testing-in-ci/_index.md) — for CI-environment-parity debugging (the "it only fails in CI" hard bug above is a special case of a general CI problem).
- [../github-actions/_index.md](../github-actions/_index.md) — if the infrastructure failure you're chasing is in the CI job itself rather than in Chromatic or Storybook.
- [../frontend-architecture-tradeoffs/_index.md](../frontend-architecture-tradeoffs/_index.md) — for the broader tradeoffs around global decorators and barrel imports that show up repeatedly in the TurboSnap over-invalidation trail above.
