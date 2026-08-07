# Debugging Playbook

Storybook debugging has a shape most people never learn on purpose: they learn it by
accumulating scar tissue, one drifted config or one silently-uninferred control at a time.
This page is the shortcut. It gives you a taxonomy of what actually breaks, a triage
sequence that finds the layer before you start guessing, and the handful of bugs that are
genuinely hard — the ones that eat a day if you don't recognize them early.

The core discipline: **Storybook bugs are almost always layer-confusion bugs.** Something
that looks like "my component is broken" is frequently "my decorator isn't wired," "my args
aren't mapped to the right input," "Compodoc never ran," or "TurboSnap copied a stale
snapshot instead of capturing a new one." The fix is fast once you know which layer you're
in. The pain comes from debugging the wrong layer for an hour first.

## Failure Taxonomy

Group failures by where they live, not by their symptom. Symptoms lie — "the button doesn't
look right" could be a CSS problem, a decorator problem, or a Chromatic baseline problem, and
those three have nothing in common as fixes.

**1. Build / config failures.** Storybook won't start, or `build-storybook` fails, or a
particular story file errors out on load. Root causes cluster around: `.storybook/main.ts` or
`preview.ts` not being valid ESM (10.x requires this — no `require`, `__dirname`, or bare
CJS), local addon paths that aren't fully resolved with `import.meta.resolve()`, a
`tsconfig.json` `moduleResolution` that doesn't support the "types" condition, or a Node
version below the floor. These fail loud, in the terminal, before you ever get to a browser —
which makes them the easiest category to triage and the one people most often try to "fix"
by guessing instead of reading the actual stack trace.

**2. Render failures.** The Storybook UI loads, the sidebar shows your story, but the canvas
is blank, shows an error boundary, or throws in the browser console. This is almost always a
missing dependency the component needs to render: an unprovided `NgModule`, a missing
standalone import, an unregistered provider, or an application-root service (routing,
animations, HTTP) that was never set up. In Angular terms: this is the `moduleMetadata` /
`applicationConfig` layer failing to supply what the component's injector needs.

**3. Args / controls failures.** The story renders, but changing a control does nothing, or
the Controls panel shows a plain text field where you expected a dropdown/boolean/enum
picker, or a control is simply missing. This is a *docgen* failure, not a component failure.
Angular's docgen is Compodoc, not react-docgen — if Compodoc isn't enabled or didn't run,
`argTypes` inference is thin by design, and you'll see this everywhere, not just on one
component.

**4. Decorator / global-context failures.** The story renders differently than you expect
depending on *where* it's viewed from — inside a doc page vs. standalone, under one theme vs.
another, in one story vs. its siblings. This is `moduleMetadata`, `applicationConfig`,
`componentWrapperDecorator`, or global/preview-level decorators applying (or failing to
apply) at the wrong level. Remember they compose: meta-level decorators wrap story-level ones,
and `applicationConfig` providers declared at story level *merge* with meta-level providers
rather than replacing them — a very common source of "why do I have this provider twice" or
conversely "why isn't my override taking effect."

**5. Docs / autodocs failures.** The Docs tab is empty, missing entirely, or shows a stale
component description. Check first whether `@storybook/addon-docs` is even installed —
since Storybook 9 it is no longer bundled inside essentials, and a missing Docs tab on a
freshly upgraded project is very often just that package never having been added back. Also
check the `tags` chain: `autodocs` must be present at the level you expect (meta, story, or
global `preview.ts`) and not overridden by `!autodocs` somewhere more specific.

**6. Interaction / play-function failures.** A play function throws, times out, or the test
runner reports a failure that doesn't reproduce when you click through the story by hand.
These are usually async timing issues (the assertion runs before the DOM settles) or a
selector that matched in isolation but not in the full render tree. Because `@storybook/test-runner`
is now superseded by the Vitest addon for Vite-powered frameworks, also check *which* runner
actually executed the failing test — debugging the wrong runner's output is a classic false
trail (see below).

**7. Accessibility-addon failures.** New a11y violations appear that "weren't there before,"
or a rule that flagged something benign gets treated as broken. Remember the v9 shape: the
old `manual` parameter is gone, replaced by `globals.a11y.manual`, and the old `element`
parameter is now `context` using axe-core's Context API. A violation appearing after an
upgrade is sometimes a real regression and sometimes just axe-core's ruleset shifting between
versions — don't assume it's your component's fault before checking which.

**8. Visual-regression / Chromatic failures.** A UI Test fails, or a snapshot looks wrong, or
a PR is stuck without the checks you expect. This category has its own sub-shape (below)
because Chromatic's snapshot/baseline/mode model introduces failure types that don't exist
in local Storybook at all: baseline drift, TurboSnap over-invalidation or under-invalidation,
and mode-name churn silently orphaning a whole line of history.

**9. Upgrade-drift failures.** Nothing is "broken" in the sense of a specific bug — the whole
project just feels wrong after jumping major versions. Deprecated manager-UI components,
renamed imports (`@storybook/test` → `storybook/test`, `@storybook/addon-actions` →
`storybook/actions`, etc.), or framework floor violations (Angular < 18 on a 9.x/10.x
Storybook) all present as a diffuse cloud of small errors rather than one clean stack trace.
Treat this as its own investigation, not a pile of unrelated bugs — see
[L09](./lessons/L09-inheriting-and-upgrading-a-drifted-storybook.md).

## The Triage Sequence

Before touching component code, walk this sequence. It's ordered so that each step rules out
an entire category cheaply, before you pay for a slower one.

1. **Does Storybook build and start at all?** If not, you're in category 1. Read the actual
   terminal error — don't skim it. ESM/CJS mismatches and unresolved paths produce specific,
   named errors; resist the urge to start deleting `node_modules` before you've read what it
   actually says.

2. **Does the story appear in the sidebar?** If a story is missing entirely, it's a `stories`
   glob problem in `main.ts`, not a component problem.

3. **Does the canvas render anything?** Open the browser console, not just the Storybook UI.
   A render failure will usually throw a real Angular error (a missing provider, an
   unresolved import) directly in the console — read that error before assuming it's a
   Storybook-specific problem. Most render failures are ordinary Angular DI errors wearing a
   Storybook costume.

4. **Does the story render correctly standalone but wrong in Docs, or vice versa?** This
   isolates decorator-level problems — something is being applied (or skipped) at one context
   but not the other. Check `moduleMetadata`/`applicationConfig` at meta vs. `preview.ts`
   level.

5. **Do Controls behave?** If a control is missing or mistyped, this is Compodoc, not your
   component's logic. Confirm `compodoc: true` is actually set on the storybook builder in
   `angular.json`, and that `compodocArgs` matches what your team expects (`-e json`, `-d .`
   at minimum). If Compodoc is off, hand-authored `argTypes` is the fallback, not a bug to
   chase.

6. **Does a play function fail in the browser but pass — or vice versa — in the CI test
   runner?** This is an environment mismatch, not a logic bug. Confirm which runner executed
   (Vitest addon vs. the older `@storybook/test-runner`) and whether both are even configured
   to run the same set of stories.

7. **Is the failure only in Chromatic, never locally?** Jump straight to the Chromatic
   sub-sequence below — don't spend time trying to reproduce a snapshot diff by eyeballing
   your local Storybook, they are not the same rendering pipeline (cloud browsers,
   deterministic viewport, frozen dynamic content).

## Localization and Bisection

Once triage tells you *which layer*, localize *which file or which recent change* inside that
layer.

**Bisect by decorator, not by component.** If a story fails only with certain decorators
applied, comment them out one at a time from the top of the stack (story-level first, then
meta-level, then `preview.ts` globals) rather than guessing which one is at fault. Because
`applicationConfig` providers merge across levels, removing the wrong one can look like it
"fixed" the bug when it actually just changed which duplicate provider won.

**Bisect by git history for config, not for component code.** A newly-broken story after a
routine PR is very often not a change to the component at all — it's a change to `preview.ts`,
`main.ts`, or a shared decorator file. Check `git log` on the `.storybook/` directory before
you check it on the component. This is doubly true for Chromatic: TurboSnap explicitly
falls back to a full rebuild when anything imported by `preview.js` changes, so a shared
decorator edit can invalidate far more snapshots than the PR's actual diff would suggest.

**Bisect Compodoc separately from Storybook.** Because `argTypes` inference is a static-analysis
step that happens before Storybook ever renders anything, a Controls regression can be caused
by a Compodoc version bump, a `tsconfig` change that narrows what Compodoc can parse, or a new
component using a pattern Compodoc can't extract (signal-based inputs are the known-risky
case here — see Hard Bugs). Test by running Compodoc's own output generation in isolation
before blaming Storybook's Controls panel.

**For Chromatic, localize by mode name and by branch, not just by story.** A snapshot failure
is scoped to one `(story, browser, viewport, mode)` tuple with its own baseline history. If a
failure appears only under one mode, check whether that mode's *name* changed recently —
renaming a mode key in `modes.ts` orphans its baseline and every subsequent snapshot will
"fail" against a baseline that no longer logically applies, even though nothing about the
component moved.

**Binary-search a drifted upgrade by config, not by feature.** When an upgrade produces a
diffuse cloud of failures, don't try to fix all of them in one pass. Revert `.storybook/`
config changes one file at a time against the new dependency versions until you find the
specific incompatibility, per [L09](./lessons/L09-inheriting-and-upgrading-a-drifted-storybook.md).

## The Hard Bugs

These are the ones that don't localize cleanly with the sequence above, because they live at
a seam between two systems (Angular's compiler and Storybook's docgen, or your local
filesystem and Chromatic's cloud renderer). Recognize them early — the time-cost is in not
recognizing them, not in fixing them once you do.

**Signal-based inputs (`input()`, `model()`, `output()`) and Compodoc.** This is an
unresolved, actively-tracked class of bug, not a misconfiguration you can fix by trying
harder. Compodoc's static analysis has documented trouble extracting type information from
Angular's newer signal-based input/output APIs, which shows up as Controls rendering a plain
string field instead of the type-appropriate control, and as awkward `StoryObj` typing over
components using them. If a component uses signal inputs and its Controls look wrong, don't
spend the day tuning `compodocArgs` — that's very likely not where the problem is. Treat it
as a known limitation and either author `argTypes` by hand for that component or track
whether your installed `@storybook/angular` / `@storybook/angular-vite` version has addressed
it, rather than assuming your setup is uniquely broken.

**`@storybook/angular` vs. `@storybook/angular-vite` import confusion.** Both packages
version in lockstep and export the same-named symbols (`moduleMetadata`, `applicationConfig`,
`Meta`, `StoryObj`), which means an import from the wrong package can compile fine, look
identical in an editor, and still behave subtly differently depending on which build pipeline
(Webpack vs. Vite/AnalogJS) is actually wired into `main.ts`. This eats time because nothing
errors — you get behavior drift with no stack trace pointing at the cause. If a project has
ever been migrated between the two, grep every story file's import specifier, not just the
config, before trusting that "everyone's on the same renderer."

**TurboSnap over-invalidation from barrel-file decorators.** If `preview.js` (or a file it
imports) pulls a global decorator from a barrel/index file that re-exports far more than the
decorator itself, TurboSnap's dependency graph treats *every* consumer of that barrel as
"affected," and a one-line decorator tweak silently triggers a full, expensive re-snapshot of
the entire project. This looks like "Chromatic is just slow" or "CI is flaky" for weeks before
anyone traces it to the import graph. The fix is import hygiene in `preview.js`, not a
Chromatic setting.

**CSF Factories on Angular, invoked too early.** The `next`-branch documentation shows Angular
CSF Factories syntax (`preview.meta()`, `meta.story()`) marked experimental. If a story file
written against that pattern gets copied into a project running the released CSF3 line, it
will fail in ways that look like ordinary syntax errors but are actually "this API surface
isn't stable/available yet for this renderer." Confirm which CSF generation a story is
actually written in before debugging it as if it were CSF3.

**Mode-name churn destroying Chromatic history silently.** Because each Chromatic mode's
baseline is keyed on the mode's *name string* alone, a seemingly cosmetic rename (`'dark
desktop'` → `'dark-desktop'`) doesn't migrate history — it starts a brand-new baseline lineage
with no prior approvals. The failure this produces — "every snapshot under this mode is now
flagged as changed" — looks exactly like a real regression across the whole component set,
and teams have burned real time re-approving snapshots that never should have needed
re-approval, before realizing the mode was renamed rather than the components changed.

**ESM-only migration debt hiding behind unrelated errors.** Storybook 10's sole breaking
change — CommonJS removed — means any leftover `require()`, `__dirname`, or CJS-only
transitive dependency in config surfaces as an error that often *looks* framework-specific
(a webpack error, a Vite error, an Angular builder error) rather than announcing itself as
"this file isn't valid ESM." When an upgrade to 10.x produces an error whose message doesn't
obviously mention modules, check for CJS leftovers before chasing the framework-specific
red herring the error message points at.

## False Trails

These are the wrong turns people take reliably enough to name.

- **Blaming the component for a docgen problem.** A missing or mistyped control is a Compodoc
  question, not a component-logic question, in the overwhelming majority of cases. Check
  Compodoc's own output before touching the component.

- **Blaming Storybook for an ordinary Angular DI error.** A blank canvas with a console error
  about a missing provider or unresolved injection token is Angular telling you the truth
  about its dependency graph. Fix the `moduleMetadata`/`applicationConfig` wiring; don't go
  looking for a Storybook bug.

- **Debugging a local reproduction of a Chromatic-only failure.** Local Storybook and
  Chromatic's cloud renderer are not the same pipeline — different browser, deterministic
  viewport, frozen dynamic content, possible font-rendering differences. A failure that only
  shows up in Chromatic is not necessarily reproducible locally, and spending an hour trying
  to force a local repro is often wasted; go straight to the Chromatic build's own diff
  viewer instead.

- **Assuming a new a11y violation is a real regression.** Rule sets in axe-core evolve between
  Storybook/addon versions. Check whether the violation is new because your markup changed or
  because the ruleset changed before treating it as a component bug.

- **Fixing the wrong test runner's failure.** With both the Vitest addon and the (superseded)
  `@storybook/test-runner` potentially present in an older project, it's easy to "fix" a play
  function against the runner that isn't the one CI actually executes. Confirm which runner
  produced the failing report first.

- **"Just re-run CI" on a flaky-looking visual diff.** Sometimes that's legitimately
  rendering flakiness Chromatic's flake-mitigation is meant to address, but it's also the
  easiest way to paper over a real TurboSnap over-invalidation or a genuine timing bug in a
  play function. Re-running should follow a hypothesis, not replace one.

- **Assuming an addon is core because it used to be.** Post-v9 consolidation moved several
  addons into core and renamed several import paths (`@storybook/test` → `storybook/test`,
  `@storybook/addon-actions` → `storybook/actions`, and others). An import error referencing
  an old path is frequently just stale documentation or a stale copy-pasted snippet, not a
  real dependency problem — check the current import path before adding back a package that
  no longer needs to be separate.

- **Treating an upgrade-drift cloud of errors as N independent bugs.** It is almost always one
  or two root causes (an ESM leftover, a deprecated manager-UI component, a raised framework
  floor) presenting as many symptoms. Investigate as one problem; see
  [L09](./lessons/L09-inheriting-and-upgrading-a-drifted-storybook.md).

## When to Stop Debugging

Some Storybook problems are not debugging problems — they're scope or documentation
problems, and pushing further with the triage sequence above wastes time. Stop and step back
when:

- **You've localized the failure to a documented, unresolved limitation** (signal inputs and
  Compodoc is the clearest current example). At that point the correct action is to hand-author
  the workaround (manual `argTypes`) or track the upstream issue, not to keep tuning your local
  config in the hope of a fix that doesn't exist yet.

- **The failure only reproduces in Chromatic's cloud renderer and never locally**, and you've
  confirmed it isn't a TurboSnap or mode-naming artifact. At that point you're debugging
  cloud-browser rendering behavior, which is Chromatic's problem surface, not your
  component's — use their diff viewer and support channel rather than continuing to guess
  locally.

- **You're several layers deep into an upgrade-drift investigation and still finding new,
  unrelated-looking errors.** This is the signal to stop patching symptoms and instead do a
  clean, deliberate migration pass against the official migration notes for the version jump,
  rather than whack-a-mole fixing errors as they surface one at a time.

- **The "bug" is actually an intentional visual change with no accepted baseline yet.** This
  isn't a bug at all — it's UI Review's job, not UI Tests'. Route it to human review and
  acceptance rather than continuing to treat it as a regression to fix in code.

- **You've confirmed the failure is version-specific and outside the verified facts you're
  working from.** If you find yourself about to assert a specific API shape, CLI flag, or
  version behavior you're not certain of, stop and check the source rather than guessing —
  the cost of a wrong guess compounds every time someone else trusts it.

## See Also

- [L09 — Inheriting and upgrading a drifted Storybook](./lessons/L09-inheriting-and-upgrading-a-drifted-storybook.md)
  for the deeper walkthrough of upgrade-drift as its own investigation.
- [L07 — The accessibility addon](./lessons/L07-the-accessibility-addon.md) for how the
  `context`/`manual` parameter shape works before you triage an a11y failure.
- [L08 — Play functions, interaction tests, and the test runner](./lessons/L08-play-functions-and-interaction-tests.md)
  for the Vitest-addon-vs-test-runner distinction referenced above.
- [testing-strategy](../testing-strategy/_index.md) for how visual, interaction, and
  accessibility testing fit together as a whole testing surface, not competing tools.
- [testing-in-ci](../testing-in-ci/_index.md) for how to keep CI-only failures (Chromatic
  checks, test-runner runs) from becoming their own category of mystery.
- [accessibility](../accessibility/_index.md) for the underlying a11y concepts the addon is
  surfacing violations against.
- [frontend-architecture-tradeoffs](../frontend-architecture-tradeoffs/_index.md) for the
  broader question of when a "Storybook problem" is actually a component-architecture
  problem wearing a Storybook costume.
