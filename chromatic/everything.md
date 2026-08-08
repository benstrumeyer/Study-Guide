Chromatic. Everything, in order.

This is every file in this folder joined into one continuous read, in the order to walk through it. Nothing has been removed except code blocks, tables and diagrams, which do not read aloud. The original files are unchanged. Source links are below; the spoken text starts after them.

Source files in order:

1. [Index](https://github.com/benstrumeyer/Study-Guide/blob/main/chromatic/_index.md)
2. [Rubric](https://github.com/benstrumeyer/Study-Guide/blob/main/chromatic/rubric.md)
3. [Concepts](https://github.com/benstrumeyer/Study-Guide/blob/main/chromatic/concepts.md)
4. [High Level Lesson](https://github.com/benstrumeyer/Study-Guide/blob/main/chromatic/high-level-lesson.md)
5. [The Gap Assertions Cannot See](https://github.com/benstrumeyer/Study-Guide/blob/main/chromatic/lessons/L01-the-gap-assertions-cannot-see.md)
6. [First Build And The Baseline](https://github.com/benstrumeyer/Study-Guide/blob/main/chromatic/lessons/L02-first-build-and-the-baseline.md)
7. [Accept Deny And The Diff](https://github.com/benstrumeyer/Study-Guide/blob/main/chromatic/lessons/L03-accept-deny-and-the-diff.md)
8. [Ui Tests Vs Ui Review](https://github.com/benstrumeyer/Study-Guide/blob/main/chromatic/lessons/L04-ui-tests-vs-ui-review.md)
9. [Ci And Pr Gates](https://github.com/benstrumeyer/Study-Guide/blob/main/chromatic/lessons/L05-ci-and-pr-gates.md)
10. [Turbosnap And The Snapshot Budget](https://github.com/benstrumeyer/Study-Guide/blob/main/chromatic/lessons/L06-turbosnap-and-the-snapshot-budget.md)
11. [Killing Flake](https://github.com/benstrumeyer/Study-Guide/blob/main/chromatic/lessons/L07-killing-flake.md)
12. [Modes And Combinatorics](https://github.com/benstrumeyer/Study-Guide/blob/main/chromatic/lessons/L08-modes-and-combinatorics.md)
13. [Design Code Parity](https://github.com/benstrumeyer/Study-Guide/blob/main/chromatic/lessons/L09-design-code-parity.md)
14. [Governing Visual Qa](https://github.com/benstrumeyer/Study-Guide/blob/main/chromatic/lessons/L10-governing-visual-qa.md)
15. [Debug](https://github.com/benstrumeyer/Study-Guide/blob/main/chromatic/debug.md)
16. [Tools](https://github.com/benstrumeyer/Study-Guide/blob/main/chromatic/tools.md)
17. [Dictionary](https://github.com/benstrumeyer/Study-Guide/blob/main/chromatic/dictionary.md)


Part 1. Index.

Chromatic, Visual Regression and the Design/Code Review Workflow.
Ten rungs from "what does a pixel diff even prove" to owning visual QA policy for a whole product.

Map.
Rubric (rate yourself 1 10)
Concepts ladder (the route up)
Dictionary (every term)
High level lesson (single file mini course)
Tools (instrument panel)
Debug (playbook)

Lessons.
L01: what pixel diffs catch that assertions cannot
L02: first build, first baseline
L03: accept, deny, and the anatomy of a diff
L04: UI Tests vs UI Review
L05: CI integration and PR gates
L06: TurboSnap and the snapshot budget
L07: killing flake at the story level
L08: modes, themes, viewports, locales
L09: Chromatic as design/code parity
L10: governing visual QA across a team and product


Part 2. Rubric.

Chromatic, Rate Yourself 1 10.
Find your rung: each level lists what you can actually do and what you actually know, not how you feel about it.

Read from level 1 down. Your real level is the last one where every bullet is true of you. Then start the ladder at concepts.md one rung above it.

Level 1, You know what visual regression testing is for.
You can state, in one sentence, what a snapshot is: a rendered image of one story, in one browser, at one viewport, under one mode.
You can name a class of bug that a unit test passes through silently, a CSS specificity collision, a dropped, a token change that makes text the same color as its background.
You know Chromatic renders stories, so its coverage is exactly the coverage of your Storybook, no stories for a state means no snapshots for that state.
You can distinguish "the assertion failed" (a test) from "the picture changed" (a diff that a human must judge).
You know the tool is the npm package chromatic, installed as a devDependency.

Level 2, You can publish a build and read a baseline.
You can run against a local repo and get a published Storybook URL back.
You can explain what a baseline is: the last snapshot for a given story that a human accepted, not "the last build", not "main".
You can explain why the first build has no diffs: there is nothing to compare against, so every snapshot becomes an initial baseline.
You know snapshot count = stories no browsers no viewports no modes, and can compute it for your own project before running a build.
You keep the project token out of the repo and in an environment variable / CI secret.
You know a build uploads a built Storybook, and that lets you hand Chromatic one you already built.

Level 3, You can drive the review workflow.
Given a diff, you decide accept (this render is now correct; it becomes the baseline) or deny (this is a regression), and you know accept is a write, not a dismissal.
You can find the specific region that changed in a diff rather than eyeballing the whole frame.
You can tell a real change from noise, and when you see noise you fix the story rather than accepting the diff.
You know that accepting a change on a branch does not silently bless it everywhere; baselines are tracked per branch.
You never mass accept a build you haven't looked at, and you can articulate why that habit destroys the value of the tool.
You can explain a denied change back to the author in terms of what visually broke, not "Chromatic is red".

Level 4, You can run baselines for a team.
You can explain the difference between UI Tests and UI Review without hedging: UI Tests compare a build to its stored baseline to catch unintentional change (visual, interaction/play function, and accessibility); UI Review compares the PR branch's latest commit to the merge base to get humans to sign off on intentional change.
You know UI Review supports assigned reviewers and a change request checklist, and that all assigned reviewers must approve before it passes.
You know Chromatic's own sequencing advice: adopt UI Review after baselines are approved and UI Tests are green, not on day one.
When a long lived branch shows a wall of diffs, you can diagnose it as a baseline ancestry problem rather than a rendering problem.
You can onboard a teammate to the accept/deny loop without them needing you present.

Level 5, You can make visual review a PR gate.
You can wire CHROMATIC PROJECT TOKEN as a CI secret and add a script such as.
You can explain exactly what buys you: the build still reports changes, but the CI job doesn't fail merely because diffs exist, you move the blocking decision to the status check instead of the exit code.
You know a linked GitHub repo posts per build status checks ("UI Tests", "Storybook Publish", and "UI Review" when enabled) and that branch protection is what makes them blocking.
You can justify on a specific branch (typically main, post merge) and explain the risk of using it anywhere else.
You can diagnose a stalled PR gate: is it awaiting snapshot capture, awaiting human accept, or awaiting assigned reviewers? Those have three different fixes.
You know config can live in chromatic.config.json with camelCase keys, mirroring the kebab case CLI flags.

Level 6, You can control cost and wall clock.
You can turn on TurboSnap with (or onlyChanged in config) and explain the mechanism: Git history plus the bundler dependency graph decides which stories a commit actually affects; the rest are copied from the baseline.
You know the billing asymmetry, a captured snapshot bills 1, a copied one bills 0.2, and can therefore predict when TurboSnap saves nothing.
You can recite the full rebuild triggers and check them against a build that unexpectedly ran full: package.json changed without a valid lockfile; Storybook config changed; anything imported by preview.js changed; static folder contents changed; files changed; infrastructure upgrade; new browser added.
You have audited preview.js for global decorators pulled from barrel files, and you know why that single import can invalidate every story.
You can reach for and deliberately, and state what each one removes from the dependency trace.
You know the other levers.

Level 7, You can kill flake.
Given a story that diffs on every build with no code change, you can enumerate the usual suspects in order: font loading, image loading, in flight animation/transition, and un stubbed network.
You freeze time and randomness at the story level rather than patching the diff away by accepting it.
You make fonts deterministic rather than hoping they've loaded, and you can explain why a late swapping webfont produces a metric shift that looks like a layout bug.
You stub network in the story so the snapshot never depends on a live service or a loading spinner's timing.
You can tell a flaky snapshot (same code, different pixels) from a genuinely nondeterministic component (the component itself renders differently each mount) and fix the right one.
You know Chromatic ships flake reduction machinery of its own (SteadySnap, stabilizing rendering, freezing dynamic content, burst capture) and you check the current docs before claiming how it is configured.

Level 8, You can design a mode matrix.
You can write exporting an allModes object and apply it via.
You know modes are built on Storybook globals plus decorators that read those globals, the same mechanism the theme and i18n addons use, not a separate Chromatic only concept.
You know modes applied at project, component, and story level stack/merge rather than override, and you can predict the effective set for a given story.
You know each mode carries independent baselines and independent approvals, keyed on the mode name alone, so you never casually rename a mode, because that orphans its baseline and creates a fresh one.
You can do the combinatorics out loud: themes no viewports no locales no stories, and then argue for a deliberately smaller matrix with a stated rationale for each surviving cell.
You can decide which components deserve the full matrix and which deserve one mode, instead of applying the matrix globally.

Level 9, You can run design/code parity through Chromatic.
You can set up a review loop where a designer sees the shipped component, not a screenshot, not a Figma frame, and comments on the actual diff before merge.
You use UI Review's assigned reviewer + change request checklist as the mechanism that puts a designer's approval in the merge path, rather than as an FYI notification.
You can articulate the parity direction honestly: Chromatic makes the built UI the artifact of record, so drift shows up as a decision, either the code changes or the design file does.
You write stories that represent the states a designer actually cares about (empty, error, overflow, long strings, dark theme), because a design review is only as good as the states you snapshotted.
You can run a design token change through the system and read the blast radius from the diff list, then walk a designer through which changes were intended.
You can say what Chromatic does not solve: it will not tell you the design was wrong, only that the render moved. Parity is a conversation the tool hosts, not a check it performs.
You cross reference the visual language work in./design systems/ index.md and./ui visual design/ index.md rather than treating pixel diffs as the whole of design quality.

Level 10, You govern visual QA across a product.
You can write the team's policy: what blocks merge, what is advisory, who may accept a baseline, and what happens on main.
You can defend the snapshot budget as an engineering tradeoff, cost, wall clock, and reviewer attention are all finite, and you have allocated all three deliberately.
You can place visual regression correctly against the rest of the pyramid, deferring to./testing strategy/ index.md and./integration e2e testing/ index.md instead of over claiming coverage.
You can spot and name the failure mode where reviewers accept everything, and you have a structural fix (smaller matrix, less flake, fewer gratuitous stories) rather than a scolding.
You can onboard a new repo to the whole workflow, publish, baseline, gate, TurboSnap, modes, review, and hand the ownership to someone else.
You know when not to use Chromatic on a surface, and can say so without it reading as a retreat.


Part 3. Concepts.

Chromatic, The Route Up.
Ten rungs from "what does a pixel diff even prove" to owning visual QA policy for a whole product.

This is the source of truth for the lesson set. The arc: understand what visual regression is for, get a baseline you trust, learn the human loop, scale it to a team, put it in CI, make it cheap, make it deterministic, make it multi dimensional, make it a design conversation, then govern it.

Prerequisite: you should be doing (or about to do) the Storybook ladder. Chromatic snapshots stories, so your Chromatic coverage is exactly your Storybook coverage, every rung here assumes you can write and organize stories.

Rate yourself first at rubric.md. Vocabulary lives in dictionary.md.

Rung 1, The gap in your test suite.

Cluster: why visual regression exists
Lesson: L01, what pixel diffs catch that assertions cannot

Unlocks: the ability to say what class of bug you are buying coverage for, and to stop expecting Chromatic to be a better unit test. Unit tests assert on structure and behavior you named in advance; a visual regression tool compares the whole rendered frame to a previously accepted one, so it catches the failures nobody thought to assert, cascade collisions, token changes, clipped overflow, broken spacing under a font swap. It also inherits a limitation: it can only see states you turned into stories.

Comes first because every later rung is a cost paid for this specific coverage. If you can't name the coverage, you can't justify the cost.

Rung 2, First publish, and what a baseline actually is.

Cluster: snapshots and baselines
Lesson: L02, first build, first baseline

Unlocks: a working project, a published Storybook, and a correct mental model of the comparison unit. Install chromatic, run it with a project token, watch it build your Storybook, render every story in cloud browsers, and capture one snapshot per story per browser per viewport per mode. Nothing diffs on build one, those snapshots become the baselines. A baseline is the last snapshot a human accepted, which is a very different thing from "whatever main looks like".

Comes after rung 1 because the multiplication (stories no browsers no viewports no modes) only feels important once you know what you're buying.

Rung 3, Diff to decision.

Cluster: the human review loop
Lesson: L03, accept, deny, and the anatomy of a diff

Unlocks: the loop the whole product is built around. A change surfaces; you accept it (the new render becomes the baseline) or deny it (flagged as a regression). Accept is a write, not a dismissal, this is the single idea most people get wrong, and it's what makes mass accepting so corrosive.

Comes after rung 2 because you cannot review a diff until you have a baseline to diff against.

Rung 4, Branches, baselines, and two different workflows.

Cluster: team scale baselines
Lesson: L04, UI Tests vs UI Review

Unlocks: the distinction that separates people who use Chromatic from people who fight it. UI Tests are the automated guard against unintentional change, current build vs stored baseline, covering visual, interaction (play functions), and accessibility checks. UI Review is the human sign off on intentional change, the PR branch's latest commit vs the merge base, with assigned reviewers and a change request checklist. Baselines are per branch and reconciled through Git ancestry.

Comes after rung 3 because both workflows are built on accept/deny; you need the atom before the molecule.

Rung 5, Making it a required check.

Cluster: CI and PR gates
Lesson: L05, CI integration and PR gates

Unlocks: visual review that actually blocks bad merges without becoming the thing everyone routes around. Token as a CI secret, chromatic in devDependencies, a package script, and a deliberate choice about versus a hard failure. Linked GitHub repos post per build status checks; branch protection is what makes them blocking. on main and why nowhere else.

Comes after rung 4 because you must know which of the two workflows you are gating on before you gate on anything.

Rung 6, Paying less for the same coverage.

Cluster: cost and wall clock
Lesson: L06, TurboSnap and the snapshot budget

Unlocks: a gate the team will tolerate. uses Git history plus the bundler dependency graph to snapshot only affected stories and copy the rest; captured snapshots bill 1, copied ones 0.2. Then the real skill: knowing every full rebuild trigger and auditing preview.js for barrel file global decorators that quietly invalidate everything.

Comes after rung 5 because optimization without a gate is premature; once CI runs on every PR, cost and wall clock become the binding constraint.

Rung 7, Determinism.

Cluster: flake elimination
Lesson: L07, killing flake at the story level

Unlocks: diffs people believe. Fonts, images, animation, and network are the six things that make a snapshot move when the code didn't. The fix is almost always in the story, not in the accept button, a flaky suite trains reviewers to mass accept, which silently deletes the value earned in rungs 1 6.

Comes after rung 6 because TurboSnap makes flake more expensive to ignore: an unstable story defeats the copy path and re captures forever.

Rung 8, More than one truth per story.

Cluster: modes and combinatorics
Lesson: L08, modes, themes, viewports, locales

Unlocks: multi theme, multi viewport, multi locale coverage without a snapshot explosion. Modes are Storybook globals plus decorators that read them, conventionally declared in and applied through parameters.chromatic.modes at project, component, or story level, where they stack/merge rather than override. Each mode has independent baselines and approvals keyed on the mode name, so renaming one orphans its baseline.

Comes after rung 7 because every mode multiplies the snapshot count, and multiplying a flaky, expensive suite is how teams abandon the tool.

Rung 9, Design/code parity, LOAD BEARING.

Cluster: the designer's seat at the table
Lesson: L09, Chromatic as design/code parity

Unlocks: the thing Chromatic is actually for on a mature team. Once the built UI is published, versioned, and diffed on every PR, it becomes the artifact of record, and drift between Figma and shipped code stops being an argument and becomes a decision with a diff attached. UI Review's assigned reviewers and change request checklist are the mechanism that puts a designer's approval inside the merge path. Which means your story coverage is now a design concern: empty, error, overflow, long string, and dark theme states are the states a designer needs to see. Also the honest limit, Chromatic tells you the render moved, never that the design was wrong.

Comes after rung 8 because you cannot host a design conversation until the diffs are trustworthy (rung 7) and the themes and viewports designers care about are actually captured (rung 8). Pairs with./design systems/ index.md and./ui visual design/ index.md.

Rung 10, Governing visual QA.

Cluster: policy and ownership
Lesson: L10, governing visual QA across a team and product

Unlocks: an owner's view. What blocks merge and what is advisory; who may accept a baseline; the snapshot budget as an allocation of money, wall clock, and reviewer attention; where visual regression sits relative to the rest of the suite; and where not to use it at all. The structural fix for rubber stamping, shrink the matrix, kill the flake, delete the gratuitous stories, rather than asking people to try harder.

Comes last because governance is only credible once you've personally felt every cost it's allocating. Read alongside./testing strategy/ index.md and./testing in ci/ index.md.


Part 4. High Level Lesson.

Chromatic, Visual Regression and the Design/Code Review Workflow: The Whole Ladder in One Sitting.

This is a standalone mini course. Read it top to bottom, or jump around, each section stands on its own, but they build on each other in the order below. It's meant for voice: I'll explain things the way I'd explain them out loud, and I'll keep code short and illustrative rather than exhaustive. Ask me to slow down, go deeper, or jump back at any point.

We're covering ten ideas, one per section:
What pixel diffs catch that assertions cannot
Your first build and your first baseline
Accept, deny, and the anatomy of a diff
UI Tests vs UI Review, two different jobs wearing similar clothes
CI integration and PR gates
TurboSnap and the snapshot budget
Killing flake at the story level
Modes: themes, viewports, locales, and the combinatorics problem
Chromatic as design/code parity, not just bug catching
Governing visual QA across a team and a product

Let's start with the gap.
The gap assertions cannot see.

Here's the uncomfortable truth about component testing: you can have a component with 100% line coverage, a green test suite, and a passing type checker, and it can still look completely broken in the browser. Not "broken" in the sense of throwing an error, broken in the sense of an ugly, wrong, embarrassing way that a human glancing at the screen would catch in half a second, but that no expect statement in your codebase is positioned to catch.

Think about what a typical component test actually asserts. It renders a component, maybe fires a click, and then checks things like: is this text present in the DOM? Did this callback get called? Does this element have this attribute? Those are structural assertions. They tell you the shape of the output, the right elements exist, the right handlers fired, the right props flowed through. They tell you almost nothing about the rendered appearance of that output. A button can have the correct, the correct onClick handler, and be tested six ways from Sunday, and still render with white text on a white background because someone's CSS variable resolved to the wrong value in one theme. A test suite that only checks structure will proudly report all green while that button is invisible to actual humans.

This is not a hypothetical edge case; it's the dominant category of bug that ships to production in real UI codebases. A shared component's padding changes and now sixty pages have unintended overflow. A font loading race condition means text renders in the fallback font in production but nobody notices in development where the custom font is cached warm. A CSS reset upgrade quietly changes the default line height of every tag site wide. A dependency bump to a UI library changes a shadow's blur radius by two pixels, subtle, but on close inspection every card in the design system looks slightly "off," and a design conscious PM will notice within a day of it hitting production. None of these are logic bugs. Every one of them is invisible to assert, expect, toBe, toHaveBeenCalledWith. You need something that looks at the picture, not the code path, and compares the picture against what it looked like before.

That's the entire reason visual regression testing, and specifically Chromatic, exists. The core idea is deceptively simple: render every one of your components in every one of its documented states, take an actual pixel snapshot of each one, and compare that snapshot against the last snapshot a human approved. If the pixels differ, something changed, and a human, not a test framework, gets to decide whether that change was intentional (a redesign, a fix) or accidental (a regression). The tool doesn't try to understand why the pixels changed. It just makes visual drift impossible to miss.

Notice what this implies about scope. Assertions are cheap to write once and expensive to keep exhaustive, you'd need a hand written assertion for every visual property of every component in every state to get equivalent coverage, and nobody does that, because "hover state has a 2px darker border" isn't the kind of thing engineers write unit tests for. Visual snapshots are the opposite: expensive to set up once (you need a rendering environment, a diffing algorithm, storage for baseline images, and a review workflow) but then cheap and complete going forward, because every story you already write for Storybook becomes a snapshot for free. You're not writing new tests. You're getting a second, orthogonal kind of test coverage out of documentation you were already producing.

This is also why the relationship between Storybook and Chromatic isn't incidental, it's the whole architecture. Storybook is the tool where you enumerate every state a component can be in: default, hover, disabled, error, loading, long text, empty list, dark theme. Each of those states is a "story." Chromatic's entire value proposition rests on a single move: take the stories you already wrote to document and dev against, and use them as the source of truth for what to snapshot. You don't write visual tests. You write stories, and visual test coverage falls out as a side effect. That's the gap this whole guide is about closing, and it's why the next nine sections are essentially "how do you operate this pipeline well," rather than "how do you write more assertions."

One caution worth internalizing early: visual regression is not a replacement for logic testing. It catches a different, complementary category of bug. A component that computes the wrong total but renders it in a perfectly normal looking will sail through Chromatic with zero visual diff, the pixels are identical whether the number is right or wrong. You still need. Chromatic buys you the appearance layer: layout, color, spacing, typography, iconography, responsive behavior. Keep both. They're not competing tools; they're testing different axes of correctness.
First build and the baseline.

The mechanics of getting Chromatic running are almost embarrassingly small, which is worth saying up front because the workflow that surrounds it is where the real complexity lives. The CLI package is called, simply, chromatic, current version 18.1.0 on npm. You install it as a dev dependency:

and you run it with a project token that identifies which Chromatic project (tied to your account and your specific Storybook) the build belongs to:

That single command does four things in sequence, and it's worth walking through them because understanding the pipeline demystifies almost everything that goes wrong later. First, it builds your Storybook, the same static build you'd get from running your Storybook build script locally, a folder of HTML/JS/CSS that can render every story without a dev server. Second, it uploads that build to Chromatic's cloud infrastructure. Third, cloud browsers, real, consistent, controlled browser environments, which matters enormously for pixel level comparison, because your laptop's font rendering, GPU, and OS level anti aliasing would otherwise make every diff noisy, load every story and capture a screenshot. Fourth, it compares those screenshots against whatever the tool has stored as the "correct" prior version, and reports back: which stories are new, which are unchanged, and which have visual differences.

Here's the concept that everything else in this guide hangs off of: the baseline. A baseline is, per story, the last snapshot a human explicitly accepted as correct. Not the last snapshot taken, the last one a human looked at (or that policy auto approved) and said "yes, this is what this component should look like." Every subsequent build compares its new snapshot for that story against that accepted baseline, not against the immediately preceding build. This distinction matters: if you have ten commits between two human reviews, all ten of them are being compared against the same fixed reference point, so a regression introduced in commit 3 and silently carried through commits 4 10 will still show up as a diff whenever someone finally looks, rather than getting "reset" as the new normal by unattended passage of time.

On your very first build ever, there are no baselines. Every single story is, by definition, new, there's nothing to compare it against. Chromatic's UI will show you every story and ask you to establish it as the initial baseline, essentially a mass "accept" pass. This first build is worth doing deliberately rather than rushing through, because whatever you accept here becomes the reference point for everything after, if a component was subtly wrong on day one and you rubber stamp it, that wrongness is now "correct" as far as the tool is concerned, and it'll take a human noticing later (probably by comparing against the actual design, not against Chromatic, since Chromatic will show zero diff) to fix it.

Baselines are tracked per branch, and reconciled through Git ancestry. This is the part that trips people up coming from a naive mental model of "one baseline per component." It's not one baseline for a story, it's one baseline for a story on a given branch's lineage. When you open a feature branch off main, your baselines for unchanged stories are inherited from main's accepted baselines (via the shared Git ancestor), so you're not asked to re approve every story just because you're on a new branch, only stories that actually differ from what was last accepted show up as diffs. When your feature branch merges back into main, the accepted state on the feature branch becomes the basis for main going forward. This Git aware baseline model is what lets Chromatic scale to a team working across many branches simultaneously without every developer drowning in "new baseline" prompts for components nobody touched.

Practically, here's what your day to day loop looks like once this is set up: you write or modify a component, you write or update its Storybook stories to reflect the new states, you push, CI runs (we'll get to CI specifics in section 5), and the build report tells you what changed visually. If nothing changed, you're done, the build passes silently. If something changed, a human needs to look at the diff and decide: accept (this is the intended new look, promote it to be the new baseline) or deny (this is a regression, go fix the code). That accept/deny mechanic, and the actual anatomy of what a diff looks like, is section 3.

One more foundational point: your Storybook stories are the sole determinant of coverage. If a component has five meaningfully different visual states and you've only written two stories for it, Chromatic is blind to the other three, not because of any limitation in the tool, but because there's nothing telling it those states exist. The discipline of "write a story for every state that looks meaningfully different" is not a Chromatic specific skill, it's good Storybook practice generally, but Chromatic is what makes the payoff for that discipline concrete and immediate: more stories directly means more surface area protected against regression.
Accept, deny, and the anatomy of a diff.

When a build reports a visual change on a story, Chromatic shows you, usually as an overlay or side by side, with a highlighted region marking exactly which pixels differ, the old (baseline) render next to the new render. Your job is binary: accept or deny.

Accept means: this is the change I intended, or at minimum, this is now correct, and this new render becomes the story's baseline going forward. Every future build for that story will be compared against this newly accepted version, not the old one. Accept is the right call whenever the diff reflects a deliberate change, you resized a button, you changed a color token, you added a new icon, you fixed a bug that happened to also change pixels (a misaligned label, say). Accept is also, more subtly, the right call when the "diff" is actually noise you've decided to live with, though the better move for persistent noise is to fix the underlying flakiness (see section 7) rather than to keep manually accepting the same non deterministic wobble build after build.

Deny means: this is wrong, this should not have happened, don't make this the new normal. Denying doesn't revert your code, Chromatic doesn't have write access to your source, it's not going to undo your commit. What deny actually does is register the change as a rejected regression in the Chromatic build report, which is what makes the "UI Tests" check fail on your PR (more on that gating mechanic in section 5). The fix has to happen back in your code and stories; you go make the actual change, push again, and a new build re renders and re compares.

The "anatomy of a diff" worth understanding is less about the UI chrome and more about what kinds of changes actually produce a flagged diff, because this shapes how you think about writing components and stories. A pixel diff is triggered by literally any rendered difference above Chromatic's comparison threshold: a color shift, a font substitution, a spacing change, an element that moved a few pixels, text that now wraps differently because a container got narrower, an icon that swapped, a shadow that changed opacity. It is exhaustively literal, it does not know or care why pixels differ, only that they do. This is a feature, not a limitation: it means the tool can catch categories of bug nobody thought to write an assertion for, because it isn't reasoning about intent, it's just diffing images.

The corollary is that a diff can be triggered by things that have nothing to do with your actual change, a genuinely non deterministic element (a randomly generated avatar color, a "time ago" timestamp that ticks over between builds, a CSS animation caught mid frame, a font that hasn't finished loading when the snapshot fires) will produce a diff on every single build even though your code hasn't functionally changed at all. This is what people mean by "flaky visual tests," and it's a big enough problem to warrant its own section (7). The mental model to hold onto for now: a diff is a fact about pixels, and it is up to the human, or a well designed story that eliminates non determinism at the source, to supply the judgment about whether that fact matters.

One workflow nuance: because baselines are per branch lineage (section 2), accepting a change on your feature branch doesn't retroactively change what main considers correct, that only happens once your branch merges. This means two developers working on parallel feature branches, both touching the same shared component in visually different ways, will each see their own diff against main's baseline and can each accept independently, without stepping on each other. The reconciliation of "wait, whose version is actually correct" happens at merge time as a normal code review question, Chromatic surfaces the visual conflict, it doesn't adjudicate it.

Accept/deny is the mechanism underneath both of the next section's workflows, UI Tests and UI Review use the identical accept/deny primitive, but for different purposes and at different points in the development cycle, which is exactly the distinction people most often get wrong.
UI Tests vs UI Review, two jobs, similar tools.

This is the single most commonly conflated pair of concepts in Chromatic, so it's worth being precise. They look similar, both involve diffing renders and both use accept/deny style actions, but they answer different questions, run at different times, and involve different people.

UI Tests answer the question: did anything change that shouldn't have? This is the automated regression guard, the direct execution of everything described in sections 2 and 3. It compares the current build's snapshots against each story's accepted baseline. It covers three categories of regression: visual changes (layout, fonts, colors, the pixel diff mechanic we've been discussing), interaction tests (play functions that simulate a user clicking, typing, hovering, or dragging, then checking that the resulting state is right), and accessibility tests (running axe core against the rendered story to catch a11y violations). UI Tests are meant to run on every commit, ideally as a required CI check, and their job is to catch unintentional regressions, bugs, essentially, just visual and interactive ones instead of logical ones.

UI Review answers a completely different question: given that this PR intentionally changes some UI, do the humans who need to sign off on that change actually approve of it? This is a human collaboration layer, not a regression guard. Structurally, it diffs the latest commit on your PR branch against the merge base, the shared Git ancestor of your branch and its target branch, rather than against a story's long lived accepted baseline. That's a meaningfully different comparison: UI Tests ask "did this drift from what was blessed," UI Review asks "here's everything this PR changes relative to where it branched off, please look at all of it holistically." UI Review lets you assign specific reviewers (a designer, a lead, a stakeholder), tracks their change requests as an explicit checklist, and requires all assigned reviewers to approve before the review passes. It's built for the moment where a PR represents an intentional redesign or new feature and you want deliberate design sign off, not just "no accidental regressions detected."

Chromatic's own guidance on when to use which is worth internalizing directly: adopt UI Review later in the development cycle, specifically, once baselines have already been approved and UI Tests are green. The reasoning follows directly from what each tool is for. If you turn on UI Review before your UI Tests are clean, your designer reviewers are going to be staring at a mess of accidental regressions mixed in with intentional design changes, unable to tell which is which, exactly the kind of noise that erodes trust in a review process and gets it ignored. Get the automated layer boring and green first, every diff is either accepted as intentional and baselined or fixed, and only then bring in the human design review layer, where every diff a reviewer sees really is meant to represent a deliberate, considered change worth their attention.

A useful shorthand: UI Tests are for engineers, running constantly, answering "did I break something." UI Review is for cross functional stakeholders, running at PR review time, answering "do we like this." Both use pixel diffs. Both use some flavor of accept/approve. But they're not the same gate, they don't run at the same cadence, and conflating them is how teams end up either (a) spamming designers with noise from routine dependency bumps, or (b) never getting deliberate design sign off because engineers are quietly self approving everything through the UI Tests flow alone.
CI integration and PR gates.

Running Chromatic from your local machine is fine for the very first exploratory build, but the entire point of the tool is to be a gate that runs automatically on every push, so the workflow that matters is the CI integrated one.

The setup has three pieces. First, your Chromatic project token needs to live somewhere CI can read it without it leaking into logs or a public repo, as a secret in your CI provider's secret store, referenced as an environment variable, conventionally CHROMATIC PROJECT TOKEN. Second, chromatic needs to actually be installed, it lives in devDependencies, same as any other dev tool, so CI's normal step picks it up. Third, you add a script CI can invoke, typically something like:

That flag deserves explanation because it's easy to get backwards. Without it, the Chromatic CLI process exits non zero whenever it detects any visual difference, even one that's about to be legitimately accepted by a human, which, if your CI is configured naively, would fail the whole pipeline just because something visual changed, not because anything is actually wrong. That's usually not what you want: a visual diff is information for a human to triage, not automatically a build failure. tells the CLI: report the diffs, but don't fail the process just because diffs exist, let the actual gating happen through the PR status check instead, where a human explicitly denies or leaves pending rather than the CI job auto failing on mere detection.

Which brings us to the actual gating mechanism: once your repo is linked to Chromatic (a GitHub connection, typically), every build automatically posts status checks directly on the pull request, "UI Tests," "Storybook Publish," and, if you've turned it on, "UI Review." These behave exactly like any other CI status check your team already uses, they show up in the PR's checks list, green or red or pending, and you can make any of them blocking via your normal GitHub branch protection rules, the same mechanism you'd use to require a linter or unit test suite to pass before merge. Once "UI Tests" is a required, blocking check, a PR literally cannot merge while it's carrying an unresolved (denied, or un triaged) visual regression, which is the entire payoff of everything in sections 2 4: the discipline of writing stories and reviewing diffs gets backed by a hard merge gate, the same way you'd never let a team merge with failing unit tests.

A practical operational detail worth knowing: exists for exactly the situation where you don't want humans manually re approving every diff on a specific branch, most commonly main itself, on the theory that anything landing on main already went through PR review (including, ideally, UI Review) and re litigating it at merge time is pure friction. You'd typically wire this so that PR branches require manual accept/deny (the actual review gate doing its job) while merges into main auto accept the now reviewed result as the new baseline without a second manual pass.

For pre built Storybooks, say your CI pipeline already builds Storybook as a separate step for other purposes and you don't want Chromatic to redundantly rebuild it, lets you point Chromatic at an existing build output directory instead of invoking your build script itself. And for large monorepos or slow CI environments, uploads the Storybook build as a compressed archive rather than as loose files, which can meaningfully speed up the upload step.

The overall shape to remember: Chromatic is not a separate manual step you remember to run, it's wired into the same CI pipeline and the same branch protection machinery your unit tests already use, and its job, structurally, is to be exactly as boring and automatic a gate as your test suite. The novelty is entirely in what it's gating (pixels, not just logic), not in how it's wired into your delivery pipeline.
TurboSnap and the snapshot budget.

Once Chromatic is wired into CI and running on every push, a cost problem shows up fast: every story, in every browser, in every viewport, in every mode (section 8) you've configured, is a billed snapshot. A moderately sized design system with a few hundred stories, each running in a couple of browsers, produces thousands of snapshots per build, and if every commit re renders every single one of them regardless of what actually changed, your snapshot bill scales with total surface area rather than with the size of your actual diff. That's expensive and, worse, slow: waiting on thousands of unnecessary re renders for a one line CSS tweak is a bad developer experience that erodes people's willingness to treat the check as fast feedback.

TurboSnap is the fix, and the mechanism is worth understanding rather than treating as a magic flag. It analyzes two things together: your Git history (specifically, which files actually changed in this commit relative to the last one Chromatic processed) and your bundler's dependency graph (Webpack or Vite, whichever builds your Storybook) to figure out which story files actually, transitively, depend on the files that changed. If you changed Button.tsx and nothing else, TurboSnap walks the dependency graph and determines: only stories that import Button (directly or transitively through some other component that uses it) need a fresh, real snapshot. Every other story, provably unaffected by this commit, gets its previous snapshot copied forward rather than re rendered from scratch.

This distinction between "captured" and "copied" matters for both speed and billing. A captured snapshot means Chromatic actually spun up a cloud browser, rendered the story, and diffed the pixels, that's the expensive, meaningful unit of work, billed at its normal rate. A copied snapshot, one TurboSnap determined couldn't possibly have changed, costs a fifth of a captured one (0.2 billed snapshots against 1). You enable it with the flag on the CLI (or onlyChanged if you're configuring via chromatic.config.json), and the practical effect on a typical incremental commit is exactly what you'd hope: instead of re rendering your entire Storybook, Chromatic re renders only the handful of stories your change could plausibly have touched, and the rest ride along at a fraction of the cost.

TurboSnap is deliberately conservative, though, and falls back to a full rebuild, every story gets a real, captured snapshot, no shortcuts, under a specific list of conditions where the dependency graph analysis can no longer be trusted to be complete: when package.json changes without a valid lockfile (dependency changes are otherwise untraceable); when Storybook's own configuration changes; when any file imported by preview.js changes (since that file's imports are, by construction, wired into every single story, more on why this matters in a second); when static folder contents change; when a file named by changes; when is explicitly passed; when the underlying CI infrastructure is upgraded; or when a new browser is added to the build matrix. All of these are cases where "which stories are actually affected" genuinely can't be answered by a partial dependency walk, so Chromatic correctly chooses safety (re check everything) over speed.

That preview.js fallback condition is the single most important thing to understand if you want TurboSnap to actually save you money in practice, because it's the one engineers most commonly sabotage without realizing it. preview.js is where your global decorators live, theme providers, router wrappers, i18n context, whatever wraps every story in your Storybook. If you import those decorators from a large barrel file, an index.ts that re exports dozens of unrelated things, then any change anywhere in that barrel file's transitive dependency tree looks, to TurboSnap's graph walk, like a change to preview.js itself, which triggers a full rebuild regardless of how small or unrelated the actual edit was. Chromatic's own tuning advice is explicit about this: audit preview.js for global decorators imported from barrel files, because they over invalidate and quietly defeat the entire optimization. The fix is mundane but important, import the specific decorator module directly rather than through a barrel re export, so that a change to an unrelated sibling module in that barrel doesn't look like a change to something every story depends on. Similarly, keeping your lockfile present and actually in sync with package.json (rather than, say, hand editing package.json and letting the lockfile drift until the next ) avoids tripping the "package.json changed without a valid lockfile" fallback condition unnecessarily.

Two more flags round out the picture. lets you explicitly exclude specific files from TurboSnap's dependency tracing, useful for files that technically get imported everywhere (a constants file, a types only module) but that you know, as a human, can never actually produce a visual difference, so you don't want them poisoning the graph walk into false positive full rebuilds. is the inverse case: files that affect rendering but aren't part of the bundler's tracked dependency graph at all (a font file loaded via a tag, say), declaring them lets TurboSnap correctly treat changes to them as relevant even though the bundler itself wouldn't know to.

The mental model to leave this section with: TurboSnap doesn't change what gets tested, full coverage still exists, and correctness is never sacrificed for speed, because anything genuinely uncertain triggers the safe fallback. What it changes is how much you pay and how long you wait for the 95% of commits that only touch a small, well understood slice of your component tree, which is most commits, most of the time, in a healthy codebase.
Killing flake at the story level.

A visual regression test that fails when nothing actually changed is worse than useless, it's actively corrosive, because the first few times a developer sees a false positive diff on a PR, they investigate carefully; by the tenth time, they've learned to reflexively click "accept" without really looking, and at that point you've lost the entire safety property this whole system exists to provide. Flake is not a minor annoyance in visual testing, it's the failure mode that determines whether the tool remains trusted or gets quietly ignored.

Flake in this context has a specific, mostly known set of causes, and understanding them is most of the fix. The first and most common is genuinely non deterministic rendered content: anything in a story that produces a different pixel value on every render regardless of code correctness. A "posted 3 minutes ago" timestamp that's computed relative to will read differently, sometimes even wrapping to a different string length that reflows surrounding text, depending on exactly when the snapshot fires. A randomly generated avatar color or placeholder image seeded off produces a different color or image every render. A loading spinner or CSS animation caught mid frame will differ from build to build purely based on timing, not on anything meaningful about your code. The general fix for all of these is the same: eliminate the non determinism at the story level, not by fighting the snapshot tool, mock the clock to a fixed timestamp, seed the random generator (or replace it with a fixed value) for the specific story used in visual testing, and freeze or disable animations for snapshot purposes (a style override, or pausing the animation at a known frame, works well here). The story is the input to Chromatic; if the story's own render is unstable, no amount of tooling downstream can make the comparison stable.

The second major cause is rendering environment timing: fonts that haven't finished loading yet when the snapshot fires, causing a fallback font render that differs from the intended font render on a later, "warmer" build; or a network dependent image that hasn't resolved. This is a race condition between "the browser has visually settled" and "the snapshot fires," and it's exactly the kind of thing Chromatic's own SteadySnap feature exists to address, it's described on Chromatic's docs as a flake reduction mechanism that stabilizes rendering by tracking browser activity, freezing dynamic content, and using burst capture (taking the snapshot only once the page has genuinely settled, rather than on a fixed timer). I don't have confirmed detail on its exact configuration surface or whether it's on by default versus opt in, so treat it as: a real, named mitigation that exists for this exact category of flake, worth checking the current docs for when you hit font loading or image loading flake specifically, rather than something to configure blind from memory.

The third cause, more architectural, is genuine cross browser or cross environment rendering differences that aren't really "flake" so much as legitimate variance you've chosen to test across, sub pixel font hinting differences between browser engines, for instance. This is less something to eliminate and more something to be deliberate about: decide which browsers you actually need visual parity across, and don't over broaden your test matrix into environments whose natural rendering variance you're not actually prepared to review and accept diffs for repeatedly.

The general discipline this section is really teaching is: treat every recurring, non meaningful diff as a bug in your story, not a nuisance to route around by lowering your guard on the approval step. A story that flakes is a story that isn't yet fit to be a snapshot target, fix the story (freeze the clock, seed the randomness, disable the animation, wait for the font) before you conclude the tool itself is unreliable. Teams that internalize this early end up with visual test suites that are boringly, durably green except when something real changed, which is exactly the trust property that makes an "accept/deny" human review step something people actually take seriously rather than click through on autopilot.
Modes: themes, viewports, locales, and the combinatorics problem.

So far we've talked as if each story has one canonical rendered appearance to snapshot. In reality, most non trivial design systems need a component validated under more than one global condition simultaneously, light and dark theme, desktop and mobile viewport, maybe multiple locales for internationalized text length. Modes are Chromatic's mechanism for snapshotting one story under multiple such configurations without writing a separate story for every combination.

The underlying mechanism is worth understanding because it's not Chromatic specific magic, modes are built directly on top of Storybook globals, plus decorators that read those globals and adjust the rendered output accordingly. This is exactly the same mechanism theme switcher and i18n addons already use in a normal Storybook setup: a global (say, theme) gets set to or, a decorator wrapping every story reads that global and applies the corresponding theme provider or CSS class, and the story renders differently based on that global's value, all without the story's own code needing to know or care which mode it's being rendered under.

The convention is to centralize your mode definitions in a file, something along these lines:

Each named mode is really just a bundle of global values, here, a theme global and a viewport global, combined. You then apply this to stories via the chromatic parameter, at whichever level makes sense, set at the project level (in preview.ts, applying everywhere), at the component level (in a specific story file's meta), or at the individual story level for a one off case that needs different mode coverage than its siblings.

An important, easy to miss behavior: modes stack and merge across these levels rather than override each other. If your project level config declares two modes and a specific component adds a third mode just for itself, that component gets all three, the component level declaration doesn't replace the project level set, it adds to it. This is usually what you want (broad baseline coverage everywhere, plus extra targeted coverage for components that specifically need it) but it's worth knowing explicitly, because it means mode counts can silently balloon as you add coverage at multiple levels without realizing they're additive.

Here's the part that has real operational consequences, not just conceptual ones: each active mode gets its own, fully independent baseline and its own independent approval, and that independent baseline tracking is keyed on the mode's name, the string in the example above, not on some more durable identifier. This has a sharp edge: if you rename a mode (say, tidying up to ), Chromatic has no way to know this is the "same" mode with a cosmetic rename, as far as baseline tracking is concerned, the old mode name's approval history is orphaned, and the renamed mode starts fresh with no baseline at all, meaning its very next build looks like every single story is "new" under that mode and needs re approval from scratch. Treat mode names as a stable identifier, not a cosmetic label, rename them deliberately and rarely, and expect a full re baseline pass across your whole Storybook whenever you do.

The other sharp edge is the one implied by the phrase "combinatorics problem" in this section's title: every additional active mode multiplies your snapshot count for every story it applies to. A project level config of two themes times two viewports times three locales isn't 2+2+3=7 extra renders per story, it's potentially every combination, and if you're not careful about how modes compose, this scales multiplicatively, not additively, against your total story count. Combined with section 6's discussion of snapshot budgets, this is the direct throughline between "modes" as a testing feature and "cost" as an operational reality: broad, deliberate mode coverage on your genuinely cross cutting concerns (yes, definitely snapshot your design system's primitives in both themes) paired with narrow, targeted mode coverage elsewhere (you probably don't need every internal admin tool component snapshotted across three locales) is the difference between a snapshot budget that scales sanely and one that quietly explodes as your project grows.
Chromatic as design/code parity, not just bug catching.

Everything up through section 8 frames Chromatic primarily as a regression catching tool, and that framing is correct as far as it goes, but it undersells what the tool is actually doing at a more fundamental level, which is maintaining parity between a design intention and its shipped implementation over time. This reframing matters because it changes who you think of as the audience for a Chromatic build, and it's the conceptual bridge into section 10's discussion of team wide governance.

Think about the traditional handoff problem in any product org with a separate design function. A designer produces a mock, in Figma or wherever, that represents an intention. An engineer implements that intention in code. The moment that implementation ships, the design file and the shipped code are two independent artifacts with no ongoing mechanical link between them. If a later engineer touches that component, refactors it, upgrades a dependency it relies on, "cleans up" some CSS, nothing forces a check back against the original design intention. The design file doesn't know the code changed; the code doesn't know it's drifted from the design. Parity, if it ever existed, silently decays, and the only way anyone finds out is if a human happens to notice, weeks or months later, that "this doesn't look like it used to" or "this doesn't match the design file anymore."

What Chromatic actually is, at this level of description, is a mechanical anchor against exactly that decay. The accepted baseline for a story, the thing established the moment a human looked at a rendered story and said "yes, this is right", functions as a durable, machine checkable record of "this is what we intend this to look like," and every subsequent build is automatically re verified against that record, forever, with zero ongoing manual effort required to keep noticing drift. This is the real difference between Chromatic as testing tool and Chromatic as parity mechanism: a testing tool tells you when your test suite fails. A parity mechanism tells you when the actual shipped appearance has silently diverged from what was once deliberately, humanly approved, which is a much broader and more valuable guarantee, because it catches drift that no engineer would have thought to write a test for, precisely because the drift wasn't a "bug" in any code logic sense at all.

This reframing is also exactly what explains why UI Review (section 4) exists as a separate workflow from UI Tests rather than being folded into the same accept/deny loop. UI Tests protect parity against accidental decay, the refactor that unintentionally shifted some padding. UI Review is the mechanism for updating what "correct" means in the first place, when a design genuinely changes, bringing the people who own the design intention (not just the people who own the code) into the loop at the exact moment the baseline itself is about to move. Without UI Review as a distinct step, "what does correct look like" would be a decision engineers make unilaterally every time they accept a diff in the UI Tests flow, which quietly cuts designers, PMs, and other stakeholders out of a decision that's supposed to be theirs. UI Review is what keeps design/code parity a jointly governed fact rather than a fact engineers alone get to redefine on every PR.

Practically, this reframing should change a couple of habits. First, it argues for taking the very first baseline establishing build (section 2) seriously rather than mass accepting on autopilot, that build is where "correct" gets defined for the first time, and sloppiness there means the parity mechanism is anchored to something wrong from day one. Second, it argues for genuinely inviting non engineers into the UI Review flow where your org has that capacity, rather than treating UI Review as an optional extra step engineers can skip because "it basically does what UI Tests does", it doesn't; it does a related but distinct job, protecting a different kind of correctness, for a different, broader audience.
Governing visual QA across a team and a product.

The last piece is what all of this looks like once it's not one engineer's local tool but a standing practice across a whole team, potentially across a whole product with many contributors, over a long lifespan. Governance, here, means the set of decisions and conventions a team needs to make deliberately, rather than letting them accumulate accidentally, because every mechanism described in sections 1 9 has a version of itself that works beautifully for one careful engineer and a version of itself that silently degrades once ten engineers with different habits are all pushing to the same Chromatic project.

Ownership of accept/deny. Someone has to actually be the one clicking accept or deny on flagged diffs, and left unspecified, this responsibility diffuses to nobody, diffs pile up unreviewed, CI checks sit pending, and the "gate" in section 5 stops gating anything because merges get pushed through around it out of impatience. The healthiest pattern is usually: the engineer who authored the PR that produced the diff is responsible for triaging it first (they have the most context on whether the change was intentional), with UI Review's assigned reviewer mechanism providing the second layer of sign off for anything that should have design or product input before being blessed as correct.

Story hygiene as a shared discipline, not an individual one. Section 1 established that Chromatic's coverage is entirely a function of the stories that exist, no stories, no coverage, regardless of how good the tool is. At team scale, this means "does this component have adequate stories" has to be a normal part of code review, the same way "does this have tests" already is, or coverage silently thins out over time as some contributors write thorough stories and others write the bare minimum to satisfy a linter. This is also where section 7's flake elimination discipline needs to be a team norm rather than tribal knowledge held by whoever originally set up the project, a new contributor who doesn't know to freeze the clock or seed the randomness in their new story will reintroduce flake that the rest of the team has already learned to avoid.

Deliberate, not accidental, mode and browser matrix growth. Section 8 covered how modes multiply snapshot cost combinatorially. At team scale, the risk is that this growth happens by a thousand small, individually reasonable decisions, one engineer adds a new viewport mode for their feature, another adds a new locale, a third adds a new browser to the matrix for their specific concern, and nobody is looking at the aggregate effect until a snapshot bill or a CI runtime becomes a visible problem. Treating mode matrix and browser matrix changes as something that gets discussed rather than added unilaterally is the practical governance response, not because any individual addition is wrong, but because the combinatorics mean the sum of individually reasonable additions can be unreasonable.

Where UI Review sits in your team's actual review process. Section 4 established the sequencing principle, UI Tests clean first, UI Review as the later, human facing layer. At team scale this needs to become an explicit, written convention: which PRs get UI Review at all (every UI touching PR? only ones above some size or user facing threshold?), who the assigned reviewers typically are, and what "UI Review passed" is understood to mean in your team's merge criteria alongside code review and UI Tests. Left implicit, different contributors will develop different private understandings of when design sign off is actually required, and you'll end up with some UI changes that got genuine design review and others that didn't, with no visible signal distinguishing the two after the fact.

Baseline hygiene at the organizational level. Section 2's Git ancestry baseline model handles the mechanics of branching and merging correctly on its own, but a team should still have a shared understanding of what a "clean" baseline state looks like on main, ideally, always fully accepted, with (section 5) doing the mechanical work of promoting reviewed and merged changes without requiring a redundant second manual pass. A main branch with a backlog of unreviewed or denied diffs sitting in a state nobody's resolved is a sign the gate (section 5) has been quietly bypassed somewhere, and it's worth treating that the same way you'd treat a red unit test suite left unfixed on main, as an incident, not a background fact of life.

Tie all of this back to section 1's original framing: the entire reason this apparatus exists is that pixel level correctness is a category of correctness that assertions structurally cannot see, and that humans, left to manually eyeball every deploy, reliably miss too, especially under time pressure. Every governance decision in this section is really answering the same underlying question in a different guise, who is responsible for making sure this specific, otherwise invisible category of regression doesn't reach production, and how do we know, at any given moment, whether that responsibility is actually being exercised, and a team that has thought through clear, written answers to that question is one where visual regression testing stays a trusted, load bearing part of the delivery pipeline rather than decaying, the way so much unowned tooling does, into a check people learn to click through without looking.


Part 5. The Gap Assertions Cannot See.

What Pixel Diffs Catch That Assertions Cannot.
Visual regression testing compares a whole rendered frame against a human accepted baseline, catching the universe of unnamed things that can go wrong, at the cost of only ever seeing what you bothered to put in a story.

Tier: beginner Lesson handle: the gap assertions cannot see

Intuition.

Imagine you hire two different inspectors to check a house before you buy it.

The first inspector walks in with a clipboard and a checklist: "Does the front door open? Check. Is there a working outlet in the kitchen? Check. Does the toilet flush? Check." This inspector is thorough about exactly the things on the list and blind to everything else. If the living room wall is painted neon green, that's not on the checklist, so it passes. If there's a hole in the ceiling that isn't near any listed item, it passes. The checklist only catches what someone thought to write down in advance.

The second inspector does something different: they take a photo of every room today, and they already have a photo of every room from the day the house passed its last inspection. They lay the two photos side by side and stare. They don't need a checklist of what might be wrong, they just need to notice that anything is different. A crack in the drywall. A stain on the carpet. A door that used to be open and is now closed. They don't know in advance what will have changed; they only know how to notice change itself.

Assertion based tests, the kind you write with Testing Library or an end to end runner, are the first inspector. Chromatic is the second.

This distinction matters because most of the visual bugs that actually reach production are not bugs anyone could have written a checklist item for. Nobody writes a unit test that says. Nobody thinks to assert. These aren't oversights, they're structurally not the kind of thing an assertion is built to catch, because an assertion has to name its target ahead of time, and you cannot enumerate the infinite ways a rendered page can visually break.

Chromatic's whole reason for existing is to cover that gap: it doesn't ask "did the thing I predicted happen?" It asks "did the picture change at all?" and hands a human the diff to judge.

What's actually happening.

A snapshot, precisely defined.

Before anything else, pin down what a "snapshot" actually is in Chromatic's world, because the term gets used loosely elsewhere. A Chromatic snapshot is:
one story, a single named export from a file, rendering one component in one configured state
one browser, Chromatic renders in its own cloud browsers (typically Chrome, and whichever others your project is configured for), not in whatever browser happens to be open on your laptop
one viewport, a specific width/height combination
one mode, a specific combination of Storybook globals (theme, locale, and so on, modes are covered in depth in L08)

Multiply those axes out and you get the total snapshot count for a build: stories no browsers no viewports no modes. A component with 4 stories, tested in 1 browser, 1 viewport, and 2 modes (light/dark) produces 8 snapshots. This is worth internalizing early because it is the exact mechanism that TurboSnap and mode design later try to keep under control, every axis you add multiplies your bill and your review queue.

The critical detail hiding in "rendered in Chromatic's cloud browsers" is that this does not happen on your machine. When you run, your Storybook gets built and uploaded, and the actual pixels are produced by Chromatic's own browser infrastructure. This is what makes the comparison trustworthy over time, if snapshots were rendered on whatever laptop happened to run the command, font rendering, GPU differences, and OS level anti aliasing would make "did anything change" an unanswerable question. A controlled rendering environment is what makes pixel level comparison meaningful at all.

Three failure surfaces, and where each one looks.

Every layer of a modern frontend test suite is aimed at a different failure surface. It helps to think of them as three flashlights pointed in three different directions, none of which overlap much:

Three test types looking for three different classes of failure, only one of them looks at pixels.

Walk through what each layer is actually built to see:

A unit/component test (Testing Library style) asserts on structure and behavior that you named in advance:

This test is airtight for what it checks: the button's disabled state as a function of form validity. It says absolutely nothing about what the button looks like. It will pass identically whether the button is a crisp blue call to action or a pale gray rectangle indistinguishable from the page background.

An e2e test (Playwright/Cypress style) asserts on flows and text:

This is a different, valuable kind of coverage, it proves the sequence of steps a real user takes actually works end to end, across real network calls and real routing. But "visible" here means "in the accessibility tree and not," which is a much weaker claim than "visually distinguishable to a human eye." Text can be technically visible and still be white on white.

Chromatic asserts nothing about structure or flow. It renders the story, takes the pixels, and diffs them against the last human accepted render of that same story. It has no opinion about why something changed, only that it did.

The worked example: green checkmarks over a broken UI.

Here is the scenario that makes this concrete, and it happens constantly in real codebases. Say a design token refactor changes a CSS custom property:

Now render an error banner:

Run the Testing Library test that was written for this component:

This test passes. It passes before the token change and it passes after. finds the element, it's in the DOM, it's queryable, its textContent is exactly. Every condition the assertion checks is true.

And yet the banner is now dark red text on a dark red background. A user looking at the actual rendered page sees nothing, an invisible error telling them their payment failed, silently. The element is there. The test is green. The UI is broken.
Common misconception: "If the component test passes and the element is in the document, the UI is fine." Being present in the DOM and being visually legible are unrelated facts. toBeInTheDocument, toHaveTextContent, and even most toBeVisible checks only look at DOM/CSSOM properties like display, visibility, and opacity, none of them compare adjacent pixel colors. A test can be 100% green while a human staring at the screen sees a blank box.

Chromatic, pointed at this same story, would flag it instantly: the rendered frame for the Danger variant of ErrorBanner no longer matches its baseline. Nobody has to have predicted "the text might become invisible", the diff shows up because something in the frame moved, and a human decides whether that something was intentional.

The same shape of bug happens with a dropped (content spills out of its container and overlaps neighboring UI, while every assertion about "the content is present" stays true) and with cascade collisions (a new global style rule outranks a component's own rule in specificity, shifting padding, borders, or alignment across dozens of components at once, none of which any single component test was written to catch, because no one writes a component test for "did some other file's CSS bleed into me").

The structural reason: allowlist vs. denylist.

Here is the underlying principle, stated as plainly as possible:

An assertion is an allowlist of things you thought of. A pixel diff is a denylist of everything that moved.

When you write, you are declaring, in advance, one specific fact you expect to remain true. The test suite's total coverage is the union of every fact anyone remembered to declare. Anything outside that union, anything nobody thought to write down, is invisible to the suite by construction. This isn't a quality problem with the tests; it's what an assertion is. It has to name its target.

A pixel diff inverts this. It doesn't need you to name anything. It captures the entire rendered frame, every pixel, in every corner, whether or not anyone was thinking about that corner, and flags the whole set of things that differ from last time. You don't enumerate what might break; the tool enumerates what actually changed, and hands you the list. This is why visual regression can catch categories of bug that were never written down anywhere, by anyone, as a thing to check for.

The inherited limitation, stated loudly.

None of the above is free. Chromatic's power, whole frame comparison, comes bundled with a hard, non negotiable ceiling:

Chromatic renders stories. It does not render your application. Its coverage is exactly equal to your Storybook's coverage, no more, no less.

If a component has an error state, a loading state, an empty state, or an edge case prop combination, and nobody has written a Storybook story that puts the component into that state, Chromatic will never see it. Not "might miss it", cannot see it, structurally, because there is no story to build a snapshot from. An unstoried error state is an unsnapshotted error state, full stop.

This is the mirror image of the allowlist/denylist framing above. Within a story, Chromatic denylists everything that changes, total coverage of the frame. But which stories exist is itself an allowlist, written by whoever wrote the file. Visual regression testing eliminates the "did I think to assert this?" problem for a given rendered state, but it does not eliminate the earlier problem of "did I think to render this state at all?" That earlier problem is still entirely on you, and it's the single most common reason a real visual bug slips through a Chromatic covered codebase: not because the diff engine missed it, but because nobody wrote a story for the state that broke.

"A test failed" vs. "the picture changed".

This difference in what's being caught produces a difference in what the tool's output even means.

A deterministic assertion failing is unambiguous: failed means the button was not enabled, full stop, no judgment call required. Red is red.

A Chromatic diff is not that. "The picture changed" is a true, neutral fact, it says nothing about whether the change was a regression or an intentional redesign. Maybe someone genuinely did want that button to go from blue to green this sprint. Maybe the padding shifted because someone shipped a deliberate spacing update. A diff is a question, not a verdict: "here is what moved, was this supposed to happen?"

That's why Chromatic's actual output is best understood as a review queue, not a pass/fail gate in the traditional sense. Every visual diff needs a human to look at it and click either accept (yes, this was intended, the new render becomes the baseline going forward) or deny (no, this is a regression, flag it). The mechanics of that accept/deny loop, and what a diff actually looks like when you're staring at one, is the subject of L03. For now, the important mental model is: red/green assertions tell you a fact was violated; Chromatic tells you something is different and asks you to decide whether that's good news or bad news.

The package, so you know what you're actually installing.

Everything from here forward in this guide is going to be CLI flags, config keys, and Storybook parameters layered on top of one small foundation. That foundation is a single npm package:

The package name is exactly chromatic, not, not, just chromatic. It's installed as a devDependency, same as storybook itself or your test runner, because it's a build/CI time tool, not something your application ships with. You run it with:

That one command builds your Storybook, uploads it, and triggers the whole snapshot/compare/review pipeline described above. Nearly everything you'll learn in the rest of this guide, TurboSnap, modes, CI gates, UI Review, is expressed either as a flag to that one CLI invocation or as a parameters.chromatic block inside your existing Storybook config. There is no separate Chromatic specific test writing syntax to learn; you're writing stories the same way you already do, and pointing one CLI tool at them.

The workflow (copy this).

This lesson is conceptual, so there's no build/review cycle to walk yet, that starts in L02. But the mental checklist that should follow you into every future lesson in this guide is:
Before trusting any "all green" test run, ask what surface each layer was aimed at. Component tests: structure/behavior. E2E: flows/text. Chromatic: pixels. None of the three substitutes for the others.
When a visual bug ships, ask "was there a story for that state?" before asking anything about the diffing engine. Nine times out of ten, the answer is no, and the fix is a new story, not a Chromatic configuration change.
Treat a Chromatic diff as a question, not an error. Read it expecting to make a judgment call, not to see a stack trace.

Produce the artifact.

There's no build to run yet in this lesson (that's L02), but here's the smallest possible story that illustrates today's example, worth typing out so the shape is familiar before you see it live:

Notice what this story does not contain: no assertion, no expect, no screen.getByRole. It just renders one state. That absence is the point, Chromatic supplies the "did anything change" logic; the story only has to supply the state worth watching.

Pitfalls.
Trusting a green Testing Library suite as proof the UI looks right. It proves the UI behaves right along the specific axes someone asserted. Looks and behavior are different claims.
Assuming Chromatic gives you full application coverage "for free" once it's installed. It gives you coverage of exactly the stories that exist. A component with zero stories, or with stories only for the happy path, has zero or partial visual coverage no matter how sophisticated Chromatic's diffing is.
Treating a visual diff like a test failure that must be "fixed" by reverting code. Sometimes the correct action is accept, the change was intended. Denying every diff reflexively defeats the purpose of the review step.
Forgetting that snapshots render in Chromatic's cloud browsers, not your local browser. If you're debugging "why does Chromatic show a diff I can't reproduce locally," font rendering and environment differences between your machine and Chromatic's cloud renderer are a common first suspect.

Terms used.
Snapshot, one rendered capture of one story, in one browser, at one viewport, in one mode.
Baseline, the last snapshot for a given story/browser/viewport/mode combination that a human accepted; new snapshots are compared against it.
Story, a named export describing one state of a component, per Storybook's CSF convention; the unit Chromatic actually renders.
Assertion, a specific, pre declared expectation  that either holds or doesn't; the mechanism unit and e2e tests are built from.
Diff (visual), the set of pixels that differ between a new snapshot and its baseline; requires human accept/deny, not automatic pass/fail.
Review queue, the mental model for Chromatic's output: a list of changes awaiting a human decision, not a binary test result.

Going deeper./testing strategy/ index.md, where visual regression sits relative to the rest of a test pyramid/trophy, and how much (or little) of your overall confidence should come from any one layer./integration e2e testing/ index.md, the flow/text assertion layer discussed above, in full depth.
L02, first build, first baseline, the first time you'll actually run chromatic and see a baseline get created.
L03, accept, deny, and the anatomy of a diff, what to do with the review queue this lesson introduced.

Check yourself.

Try to answer before expanding
Define a Chromatic snapshot in one sentence, naming all four axes it's scoped to.
Why can a Testing Library test pass on a component whose text is genuinely invisible to a human? What specifically does toHaveTextContent check, and what does it not check?
What's the difference between an "allowlist" test and a "denylist" test, and which one is Chromatic?
If a component has five possible states but only two of them have Storybook stories, how many of those states does Chromatic protect against regressions? Why?
Why is "the picture changed" fundamentally a different kind of signal than "the test failed"? What follow up action does each one require?
What is the exact name of the npm package you install to use Chromatic, and what dependency category does it belong in?

TL;DR.

Assertions (unit and e2e) check a pre declared allowlist of facts about structure, behavior, and flow, they cannot catch what nobody thought to name in advance, like a CSS collision that makes text invisible while every query still finds it in the DOM. Chromatic instead renders one story in one browser/viewport/mode as a pixel perfect snapshot and denylists everything that differs from the last human accepted baseline, catching the entire universe of unnamed visual breakage within a given rendered state. The catch: that coverage is capped by what states exist as stories, an unstoried error state is invisible to Chromatic no matter how good the diffing is. Because a diff means "something changed," not "something is wrong," Chromatic's output is a review queue of accept/deny decisions, not a pass/fail gate, and the whole system runs through one devDependency, the chromatic npm package, driven by CLI flags and Storybook parameters covered in the lessons ahead.


Part 6. First Build And The Baseline.

first build, first baseline.
Run a first Chromatic build end to end and internalize the comparison unit: a baseline is the last snapshot a human accepted, not the last build and not main.

Tier: beginner Lesson handle: first build and baseline

Intuition.

Imagine you hire a photographer to take a picture of every exhibit in a museum, every single day, forever. The first day they show up, they take the pictures, but there's nothing to compare them to yet. There's no "yesterday's photo of the dinosaur skeleton" to hold up next to today's. So day one isn't a comparison at all. It's just. the record. The starting point. Every photo from day one becomes the reference photo, the one all future days get compared against, until a human looks at a new photo and says "yes, that's the correct new normal" and swaps it in.

That's exactly what happens the first time you run Chromatic. It's not a test run in the sense of "pass or fail", there's no pre existing truth to measure against. Every story in your Storybook gets photographed (snapshotted) for the first time, and every one of those photos immediately becomes the baseline: the thing every future snapshot of that story will be compared to, until someone deliberately updates it.

This is the single most common source of first day confusion with Chromatic. People expect the first build to either pass or fail something. It does neither. It just. establishes the museum's first day of photographs.

What's actually happening.

When you run Chromatic, here is the literal sequence of events, in order:
It builds your Storybook. Chromatic doesn't render your app, it renders your Storybook, the same static build you'd get from running your Storybook's build script locally.
It uploads that build. The built Storybook (HTML, JS, assets, everything needed to render every story) gets pushed up to Chromatic's servers.
It publishes the build at a URL. You get a shareable link to that exact Storybook snapshot in time, useful for showing a teammate "here's what the UI looked like on this commit," independent of any diffing.
It renders every story in cloud browsers. Chromatic spins up real browsers in its own infrastructure (not your machine) and loads each story exactly the way a browser would.
It captures a snapshot per story (per browser, per viewport, per mode, more on that arithmetic below). A snapshot is a pixel accurate capture of that rendered story.

None of these five steps involve comparison yet. Comparison is a sixth, separate step: each new snapshot gets diffed against its baseline, if one exists. On your first build, none exist, so step six does nothing, silently, for every story.

Caption: the same five steps run every build, only step six's outcome changes once a baseline exists.

Why build one has zero diffs, and why that's correct.

If you've used almost any other testing tool, "zero failures" reads as a good sign, something passed. With Chromatic's first build, "zero diffs" doesn't mean anything passed a check. It means there was no prior photograph to compare against, so the concept of a diff doesn't apply yet. Every story you have, 12 stories, 200 stories, doesn't matter, gets accepted as an initial baseline automatically, because there's no meaningful alternative. You haven't reviewed anything. You've just planted the flag.

The real test of whether Chromatic is "working" starts on build two, when you make some change (or make no change at all) and run it again. That's when comparison actually happens, and that's covered in the next lesson.

Defining "baseline" precisely, and the wrong mental models to unlearn.

Here is the exact definition, and it's worth sitting with because almost every wrong intuition about Chromatic traces back to getting this wrong:
A baseline is the last snapshot for that story that a human accepted.

That's it. Not "the last build that ran." Not "whatever is on main right now." Not "the most recent screenshot, period." A human, through the UI Tests review flow (accept/deny), covered in the next lesson, has to look at a snapshot and approve it before it becomes the new baseline for that story.

Three mental models people bring in from other tools, and why each one is wrong here:
"The baseline is the latest build." Wrong, you can run Chromatic ten times in a row with an unreviewed visual change sitting in every one of those builds, and the baseline never moves. It's frozen at the last accepted snapshot, no matter how many newer, unreviewed builds pile up on top of it.
"The baseline is whatever's on main." Wrong in general, baselines are tracked and reconciled per branch via Git ancestry, and a feature branch's baseline traces back through its own history, not by magically pointing at main's current tip. ( is often used on main specifically because teams treat main as pre approved, but that's a policy choice layered on top of the mechanism, not the mechanism itself.)
"The baseline is the last green build." Wrong, "green" isn't even a concept Chromatic emits on its own for visual changes the way a test runner emits pass/fail. A build can complete successfully and still be sitting on unreviewed diffs. Completion of a build and acceptance of a snapshot are two different events.
Common misconception: "I ran Chromatic and it succeeded, so my baselines are up to date." Running Chromatic only captures new snapshots and computes diffs. It does not accept anything. Baselines only move when a human (or an explicit auto accept policy) approves a snapshot.

The workflow (copy this).

Install the CLI as a dev dependency, it's a build time tool, not something your app ships with:

Run it, pointing at your project with a token:

The token never gets typed into a command you commit, and never gets hardcoded into a script checked into source control. It identifies your Chromatic project and authorizes uploads to it, treat it like any other secret. In practice that means:
Locally, put it in an environment variable and reference that variable, or use a local file that's git ignored.
In CI, store it as a repository/CI secret (e.g., a GitHub Actions secret) and inject it as an environment variable at run time.

A minimal local invocation reading from the environment:

Chromatic's CLI actually reads CHROMATIC PROJECT TOKEN from the environment automatically, so in most real setups you don't even pass explicitly on the command line, you just make sure that environment variable is set, and run. Either form works; the point is the same: the token lives in the environment, never in a file you.

Do the arithmetic before you run it.

Every axis you snapshot across multiplies your total snapshot count. Before your first run, work out:
stories, every story in your Storybook (every named export in every file, roughly).
browsers, how many browser engines you've configured Chromatic to render in.
viewports, how many viewport sizes you're capturing per story.
modes, how many named configurations (theme no locale no whatever else) you've layered on with the modes feature (this is covered in depth in modes, themes, viewports, locales).

If your project has 80 stories, 1 browser, 1 viewport, and no modes configured yet, your first build captures roughly 80 snapshots. Add a second browser and that's 160. Add three modes on top of that and you're at 480 for the exact same 80 stories. This isn't a scare number, it's the number you should actually compute for your own project before you hit enter, because snapshot volume is what Chromatic bills against, and TurboSnap (the snapshot budget) exists specifically to keep that multiplication from running away from you on every subsequent build.

Uploading a pre built Storybook.

If your CI pipeline already builds Storybook as a separate step (common when the build is shared with other jobs, or you want to build once and reuse the artifact), you don't need Chromatic to rebuild it. Point Chromatic at the existing build directory:

If your package.json build script for Storybook isn't named the conventional, tell Chromatic which script to run instead:

Safe levers for a first run.

Two flags are worth knowing before your very first invocation, specifically because they let you rehearse without committing to a real upload or a real comparison, runs through the build/upload logic without actually publishing results the way a normal run would, letting you sanity check your setup., uploads the built Storybook as a compressed archive rather than as loose files, which is a transport level detail (useful on flaky or slow connections) and doesn't change what gets rendered or compared.

Don't read more into either flag than that, they're about how the upload happens, not about what gets snapshotted or compared.

Produce the artifact.

A first run checklist you can literally follow, in order:

And a small, real chromatic.config.json, config keys are the camelCase mirror of the CLI's kebab case flags, so becomes storybookBuildDir:

Putting the token in this file is shown here only to make the CLI flag to config key mapping concrete, in a real project you would still keep the token out of a committed config file and rely on the CHROMATIC PROJECT TOKEN environment variable instead, letting the config file hold only the non secret settings.

Pitfalls.
Expecting build one to "pass" or "fail." It does neither. Zero diffs on the first build is not a signal of correctness, it's the absence of anything to compare against.
Committing the token. Even in a private repo, a committed token is a credential leak the moment that repo is ever shared, forked, or made public. Always environment variable or CI secret.
Assuming the baseline auto updates to the latest build. It doesn't. It sits frozen at the last accepted snapshot until a human (or an explicit auto accept policy) moves it, see accept, deny, and the anatomy of a diff.
Not computing snapshot count before scaling up browsers/viewports/modes. Going from 1 browser to 3, or adding 4 modes, multiplies every single future build's cost, know the number before you configure it, not after the bill surprises you.
Rebuilding Storybook twice, once via your own CI step and again inside chromatic, when you didn't need to. If you already have a built Storybook sitting in CI, use instead of letting Chromatic build it again from scratch.

Terms used.
Snapshot, a pixel accurate capture of one rendered story, taken in a specific browser, viewport, and mode.
Baseline, the last snapshot for a given story that a human has accepted; the reference point every new snapshot of that story is compared against.
Build, one full run of Chromatic: build Storybook, upload, publish, render, snapshot (and compare, if baselines exist).
Project token, the credential that authorizes uploads to a specific Chromatic project; treated as a secret.
Mode, a named combination of global settings (theme, locale, viewport, etc.) a story is additionally snapshotted under; see modes, themes, viewports, locales.

Going deeper.
accept, deny, and the anatomy of a diff, what happens the moment a second build actually has something to compare against.
TurboSnap and the snapshot budget, how the stories no browsers no viewports no modes number gets tamed on every build after the first.
CI integration and PR gates, where the project token actually lives once this moves off your laptop and into a pipeline.

Check yourself.

Try to answer before expanding.
Why does the first Chromatic build show zero diffs, and what does "zero diffs" actually mean in that context?
Write the precise definition of "baseline." Then name one wrong mental model people substitute for it, and explain concretely why it fails.
You have 60 stories, 2 browsers, 1 viewport, and no modes configured. How many snapshots does one build capture? If you add 2 modes, what's the new number?
Where should a Chromatic project token live, locally and in CI? Where should it never live?
What's the difference between and letting Chromatic build Storybook itself, when would you reach for the former?
What do and each actually change about a run?

TL;DR.

Running builds your Storybook, uploads and publishes it, then renders and snapshots every story in cloud browsers. Build one has nothing to compare against, so every snapshot becomes an initial baseline and there are zero diffs, that's expected, not a pass signal. A baseline is precisely the last snapshot a human accepted for that story, not "the latest build" and not "whatever's on main." Before scaling up, multiply stories no browsers no viewports no modes to know what one build actually costs. Keep the project token in an env var or CI secret, never committed; use / when your build step differs from the default, and / as safe first run levers. Config can live in chromatic.config.json with camelCase keys mirroring the CLI's kebab case flags.


Part 7. Accept Deny And The Diff.

accept, deny, and the anatomy of a diff.
Master the accept/deny loop that everything else is built on, and the idea people most often get wrong: accepting is a write to the baseline, not dismissing a notification.

Tier: beginner Lesson handle: accept deny diff

Intuition.

Picture a court stenographer. Every single thing said in the room gets typed up and filed as "the official record." Nobody types up their own opinion of what happened, they type the literal transcript, and once it's filed, that transcript is the record every future session gets compared against.

Chromatic's accept button is the gavel that says "let the new transcript stand as the official record." Deny is the objection that says "that's not what should have been said, strike it, and go fix whatever caused it to be said." There is no third option where you glance at the page, shrug, and move on without the record changing. Silence isn't neutral here, if you don't act, the build just sits there unresolved, and if you do act by clicking accept without really reading the diff, you've just told the court reporter "yes, file that," whether or not it's actually correct.

This is the part almost everyone gets wrong the first week they use a visual regression tool: they treat "accept" as roughly equivalent to closing a toast notification, "yeah yeah, fine, next." It is not. It is a permanent write. The new pixels become the thing every future commit is measured against, forever, until someone accepts something different. Get comfortable with that weight before you touch the button.

What's actually happening.

Chromatic's whole model rests on one relationship: snapshot vs. baseline.
A snapshot is a pixel perfect capture of one story, rendered in a cloud browser, for one browser/viewport/mode combination, on this particular build.
The baseline is the last snapshot for that exact story (and browser/viewport/mode) that a human explicitly accepted.
When a new build runs, Chromatic renders a fresh snapshot for every story and diffs it, pixel by pixel, against the current baseline.
If the pixels match: no action needed, the story is green.
If the pixels differ: that story surfaces as a change, and a human must resolve it one of two ways:
Accept, the new snapshot officially becomes the new baseline. Every future build compares against this going forward. The old baseline is retired.
Deny, the new snapshot is rejected as a regression. The old baseline stays the baseline. The build is marked as having an unresolved/rejected change, which should block the PR from merging until it's fixed.

That's the entire mental model. There's no "acknowledge but don't update," no "snooze," no "mark as known issue" that leaves the baseline alone but silences the warning forever. Every change is a fork in the road: either the new pixels are what "correct" looks like now (accept, baseline moves), or they aren't (deny, baseline holds, code needs fixing).

Caption: every changed story forks into exactly two legal destinations, a new baseline, or a fix. There is no third path.

Why does this matter so much more than it sounds like it should? Because the baseline is not a display of "the current design", it's the definition of correct that the tool uses to police every future commit. If you accept something you didn't actually check, you haven't dismissed a warning. You have taught the system that broken thing is now what "right" looks like. The next hundred builds will silently agree with you, because from Chromatic's point of view, nothing is wrong, the diff matches the baseline you just approved.
Common misconception: "Accepting a change just clears the notification so my PR can merge." No, accepting redefines correctness. The pixels you just approved are now the standard every future build is graded against. If they contained a bug, that bug is now invisible to the tool, because the tool's job is to detect deviation from baseline, not deviation from some platonic notion of "good design." A baseline with a bug baked in will never turn red for that bug again, only for a different bug on top of it.

Reading a diff like an engineer, not a screenshot browser.

The single biggest efficiency and accuracy gain in this whole workflow is learning to stop eyeballing two full page screenshots side by side and instead locate the changed region first.

Chromatic's diff view highlights the pixels that actually changed, typically an overlay or bounding box on the render showing exactly where the delta is. Your job, in order:
Find the highlighted region. Don't scan the whole page top to bottom. Go straight to where the tool says something moved.
Name what changed. Is it a color? A font weight? A spacing shift? An element that appeared or disappeared? Say it in one sentence before you do anything else, "the button's left padding grew by about 8px" is a sentence; "hm, looks different" is not.
Cross reference against the commit's intent. Open the PR, the commit message, or just your own memory of what you were building. Does the named change match what the commit was supposed to do?
Working on a padding fix and you see padding change in exactly the component you touched becomes matches intent.
Working on a padding fix and you see a font size shift in an unrelated component three levels down the tree becomes does not match intent, and deserves suspicion regardless of whether it "looks fine."
Only after you've named the change and checked it against intent do you decide accept or deny.

This is the difference between reviewing a diff and glancing at one. Glancing at two nearly identical screenshots and concluding "looks the same to me" is exactly how 2px regressions and off by one color shifts sail through into production. The highlighted region first habit is what makes visual review actually catch things instead of becoming theater.

The triage taxonomy.

Every changed story you look at falls into exactly one of three buckets. Get fast at sorting into these three and the rest of the workflow takes care of itself.

That third bucket deserves a hard rule of its own: never accept noise just to make the red build go away. It's tempting, the diff looks harmless, the deadline is close, and clicking accept takes two seconds. But accepting noise does two bad things at once. First, it teaches the team that red builds are normal and safe to wave through, which erodes the only thing that makes this tool valuable, trust that a genuine diff means a genuine change. Second, if the noise is nondeterministic (a spinner caught at a random frame, say), the next build might catch a different random frame, which will show up as yet another diff against the baseline you just accepted, and now you're chasing phantom regressions in a story that was never actually broken. The fix is almost always at the story level: freeze time, mock random data, disable CSS transitions during capture, wait for a loaded state before snapshotting. That's a rung up the ladder (see L07) but the instinct to reach for it belongs here, on lesson three, because "is this noise?" is a question you'll ask on nearly every build you triage.

Why mass accepting is the one habit that ruins everything.

There is a button (or a bulk select and accept flow) that will let you accept every changed story in a build in one click. It exists for a legitimate reason, a designer might genuinely intend twelve components to shift at once during a rebrand, and reviewing twelve diffs one at a time when you already know they're all the intended rebrand is wasted effort.

But used as a reflex, "the build's been red for two days, let's just clear it", mass accepting is how visual regression tooling quietly stops doing its job. Here's the mechanism:
A build has 40 changed stories. Two are the feature you meant to ship. Thirty eight are unrelated noise, or worse, unrelated regressions from a bad merge.
Someone under deadline pressure selects all 40 and hits accept without opening a single diff.
All 40 new renders, including the 38 nobody looked at, become the new baselines.
From this point forward, those 38 regressions are invisible. They're not "pending." They're not "known issues." They are, as far as Chromatic is concerned, correct, because that's literally the definition of a baseline.
The bug ships. Nobody finds it until a user reports it, at which point there's no red build pointing at it, the tool said everything was fine, because everything matched the (silently corrupted) baseline.

This is what "laundering regressions into baselines" means, and it's the single fastest way to make a team stop trusting, and eventually stop using, visual regression testing altogether. A tool that cries wolf is bad. A tool that's been taught to stop crying wolf on a real wolf is worse, because it looks exactly as healthy as a tool that's actually working.

The rule of thumb: if you didn't open it, you can't accept it. Every accepted story should have had a human look at the highlighted region and match it against intent, even if that look takes four seconds because the change is obviously the padding tweak from the commit you just wrote. Fast review is fine. Skipped review is not.

Baselines are per branch, not a global blessing.

One more thing worth internalizing at the "anatomy of a diff" level, because it changes how much weight you put on any single accept: baselines are tracked per branch, reconciled through Git ancestry. Accepting a change on updates the baseline for that branch's lineage, it is not a global proclamation that ripples out and re baselines main or every other feature branch in flight. What happens when that branch merges, and how baselines propagate on merge, is its own topic, covered in L04, but for now, the important mental adjustment is: accepting on a feature branch is a local decision about that branch's future comparisons, not a company wide declaration that the new look is canon everywhere.

Communicating a denial.

When you deny a change, the next step is a conversation with whoever wrote the code, and how you phrase that conversation matters more than it seems like it should.

The lazy version: "Chromatic's red on your PR." That's a status report, not information. It tells the author nothing about what broke, forces them to go dig through the diff themselves, and, worse, frames the tool as the adversary ("ugh, Chromatic again") rather than framing the actual regression as the thing to fix. It also trains authors to treat red builds as something to get past rather than something to understand, which is exactly the mindset that leads to reflexive mass accepting down the line.

The useful version describes what visually broke, in plain language, the same sentence you built in step 2 of "reading a diff" above:
"The submit button lost its top margin, it's now flush against the input above it."
"The nav dropdown's z index dropped below the modal overlay, so it's rendering underneath now."
"Card titles are wrapping to two lines at the tablet viewport, looks like the width got tightened."

Notice none of these mention Chromatic by name. They describe a visual fact about the product. That's deliberate: the tool is the messenger, not the message. If the author knows exactly what to look at, they can go straight to the fix instead of re deriving your triage work from scratch.

More than pixels.

It's worth flagging early, even though the mechanics come later, that "the diff" you're triaging on a UI Tests build isn't always a pixel delta. Chromatic's UI Tests bundle three kinds of checks into the same accept/deny loop:
Visual changes, the pixel diffs this lesson has focused on: layout, color, fonts, spacing.
Interaction tests, play functions that simulate a user clicking, typing, hovering, or dragging through a component, verifying the component behaves correctly, not just that it looks right.
Accessibility checks, automated axe core scans that surface violations like missing labels or insufficient contrast.

All three can turn a build red, and all three go through the same accept/deny mental model conceptually, though the exact mechanics of test vs review and where each check type surfaces is the subject of the next lesson. For now, just don't assume "no pixels changed" means "nothing's wrong with this build." A story can be pixel identical to its baseline and still fail because a play function threw, or because axe flagged a new contrast violation.

The workflow (copy this).

A concrete run through, story by story, for a build that came back with changes:
Open the build. You'll see a list of stories with changes, usually grouped by component.
Click into the first changed story. Don't skim the list first trying to predict which ones matter, open each one.
Find the highlighted diff region. Let the tool point you at the pixels, don't hunt the whole frame yourself.
Name the change in one sentence. "The card's border radius went from 4px to 8px."
Check it against intent. Does this match what the commit/PR set out to do?
Triage into one of three buckets:
Matches intent becomes Accept.
Doesn't match intent, looks like a real regression becomes Deny, note what broke, go fix the code.
Looks like noise (timestamps, animation frames, random data) becomes don't accept, don't deny yet, flag the story for a stability fix (see L07).
Repeat for every changed story in the build. No batch accepting until every story has had its own pass.
If anything was denied, push a fix, let a new build run, and re triage only the stories that changed again.
Once every story is accepted or resolved, the build goes green and the PR can move forward.

Produce the artifact.

You don't need a real Chromatic project to practice the reading skill, you need a diff to read. Here's a minimal Storybook story plus a "before/after" pair you can use to rehearse steps 3, 6 of the workflow above, imagining the highlighted region Chromatic would show you.

Before (baseline), the button's CSS:

After (this build), a PR meant to "increase button tap target size":

Walk it through the taxonomy yourself before reading the answer: the padding increase is the intended change, the PR was about tap target size, and padding grew, so that part of the diff matches intent and should be accepted. But is a color shift nobody asked for. That's the unintended regression bucket: deny, and go find out why the background color moved (a shared variable got edited by mistake, most likely) rather than accept it because "it's close enough" or "it still looks like a button." This is exactly the kind of two changes in one diff situation where locating the changed region carefully, not just glancing at "yep, still a blue button", is what catches the second, unintended change riding along with the first.

Pitfalls.
Treating accept as "dismiss." It's a permanent baseline write, not a notification clear. Once accepted, that regression (if it was one) is invisible to every future build.
Mass accepting an unreviewed build. The fastest way to launder real regressions into permanent baselines. If you didn't open the diff, don't accept it.
Eyeballing the whole frame instead of the highlighted region. You'll miss small, real changes and waste time re scanning things that didn't move. Let the tool point you at the delta first.
Accepting noise to make the build green. Fix the story (freeze animations, mock the clock, wait for fonts/loading states) instead. An accepted flake becomes tomorrow's false positive, or worse, tomorrow's baked in bug.
Denying without explaining what broke. "Chromatic's red" sends the author back to square one. Describe the visual fact, not the tool's status.
Assuming an accept on a feature branch re baselines everything else. It doesn't, baselines are per branch, reconciled through Git history. See L04 for what happens at merge time.
Assuming "no pixel diff" means "nothing to check." Interaction tests and accessibility checks can fail a story that looks pixel identical to baseline.

Terms used.
Snapshot, a pixel perfect capture of one story, for one browser/viewport/mode, on a specific build.
Baseline, the last snapshot for a given story (and browser/viewport/mode) that a human explicitly accepted; what every new snapshot is diffed against.
Change, a story whose new snapshot differs from its current baseline; requires a human accept or deny.
Accept, marks the new snapshot as the new baseline going forward.
Deny, rejects the new snapshot as a regression; the old baseline is preserved, and the underlying code needs fixing.
Flake / noise, a diff caused by nondeterministic rendering (animation timing, live clocks, random data) rather than an actual code change; the fix is at the story level, not the accept/deny decision.
Play function, code attached to a story that simulates user interaction (click, type, hover, drag) as part of an interaction test.
axe / accessibility check, an automated scan (via axe core) for accessibility violations, surfaced in the same build alongside visual and interaction results.

Going deeper.
L04, UI Tests vs. UI Review, where accept/deny sits relative to the separate PR review layer, and what merging a branch does to its baselines.
L07, killing flake at the story level, the concrete techniques (freezing animations, mocking time, waiting for load states) for turning noisy stories into stable ones so you never have to choose between "accept the flake" and "block the PR forever."
testing library guide, for the interaction test side of what a play function actually simulates.
accessibility guide, for what the axe core checks surfaced in a build are actually evaluating.

Check yourself.

Try to answer from memory before expanding
What does clicking "accept" actually do to the system's state, not what does it look like it does?
Why is mass accepting a build you haven't reviewed more dangerous than just leaving it red?
When reading a diff, what should you look at first, the whole frame, or something else? Why?
Sort these into the three bucket taxonomy: (a) a spinner caught at a different animation frame than baseline, (b) a button's copy changed from "Submit" to "Save" as the PR intended, (c) a sidebar's width shrank by 20px with no related ticket.
If you deny a change, what happens to the old baseline?
Why is "Chromatic's red on your PR" a bad way to communicate a denial? What should you say instead?
Does accepting a change on a feature branch update the baseline everyone else sees on main?
Name one non pixel thing that can turn a UI Tests build red.

Answers: 1. It permanently replaces the baseline for that story/browser/viewport/mode with the new snapshot, every future build compares against it from now on. 2. Because unreviewed regressions get silently written into the baseline and become invisible, a red build is at least honest that something needs a look; a wrongly accepted build looks perfectly healthy while hiding a real bug. 3. The highlighted diff region the tool points you to, not the whole frame, it's faster and it's how you catch small real changes that eyeballing a full screenshot misses. 4. (a) noise/flake, fix the story, don't accept or deny yet; (b) intended change, accept; (c) unintended regression, deny and fix the code. 5. It's preserved unchanged, nothing is lost, the denied snapshot just doesn't replace it. 6. It reports tool status instead of the actual visual fact, forcing the author to redo your triage; say what visually broke instead (e.g., "the button lost its top margin"). 7. No, baselines are tracked per branch via Git ancestry; a feature branch accept isn't a global blessing. 8. A failing interaction test (play function) or an accessibility (axe) violation, either can fail a build with zero pixel difference.

TL;DR.

Every changed story is a fork: accept permanently makes the new render the baseline everything is judged against from now on, or deny rejects it as a regression while the old baseline holds. Read diffs by locating the highlighted changed region first, naming the change, and checking it against the commit's intent, then sort into intended (accept), regression (deny and fix), or noise (fix the story, never accept it). Never mass accept a build you haven't actually reviewed, that's how real regressions get laundered into permanent baselines. Baselines live per branch, not globally. When you deny, tell the author what visually broke, not that "the tool is red." And remember UI Tests cover interactions and accessibility too, not just pixels, a build can fail with nothing visually different at all.


Part 8. Ui Tests Vs Ui Review.

UI Tests vs UI Review.
Two workflows, one Chromatic build: an automated guard against accidents, and a human sign off on things you meant to change.

Tier: intermediate Lesson handle: ui tests vs ui review

Intuition.

Picture a shipping warehouse with two separate checkpoints.

The first checkpoint is a scale. Every box that goes out gets weighed against the box that went out last time. If the weight doesn't match, an alarm goes off, nobody looks at why the box changed, the scale doesn't know or care whether you meant to add something to it. It just flags "this doesn't match what shipped before." That's UI Tests. Every commit, on every branch, gets weighed against its own last known good weight (the baseline). Deviation = flag. It's mechanical, it's fast, and it runs on things a computer can check without understanding intent: does this look the same, does this button still respond to a click, does this page still pass an accessibility scan.

The second checkpoint is a customs inspector reviewing a shipment manifest change. Someone filed paperwork saying "this shipment is different from the last approved shipment of this type, here's what changed and why." A human reads the diff, decides whether the change is acceptable, and signs off. That's UI Review. It's not comparing you to your own last commit, it's comparing the final state of your pull request to the version of the world it branched off from, so a reviewer can look at everything that changed since divergence and make a judgment call.

The scale answers "did anything move that I didn't expect?" The inspector answers "do I, a human with context, approve of everything that moved?" Both are useful. They are not the same question, and they don't even compare against the same reference point, which is exactly where people get tripped up.

What's actually happening.

UI Tests: guarding against the unintentional.

UI Tests are Chromatic's automated regression suite, and they run on every build regardless of branch. The comparison is always:

That's it, no branch topology, no PR awareness baked into the comparison itself. Each story on each branch tracks its own baseline (the last snapshot a human accepted for that story, on that branch, more on branch mechanics below), and every new build for that story gets diffed against it.

UI Tests bundle three kinds of checks under one roof:
Visual tests, pixel level comparison: layout shifts, font substitutions, color drift, spacing regressions. This is the classic "screenshot diff" most people think of when they hear "Chromatic."
Interaction tests, Storybook play functions that simulate a user: click a button, type into a field, hover a tooltip, drag a slider. Chromatic runs these and captures snapshots of the resulting states, so a regression in behavior (not just appearance) shows up as a diff too.
Accessibility tests, axe core violations surfaced as part of the same test run, so an accessibility regression is caught by the same guard rail as a visual one.

The unifying idea: UI Tests exist to catch things nobody meant to happen. A shared button component gets refactored and a padding value silently changes on twelve unrelated screens, that's the failure mode UI Tests are built for. Nobody is "reviewing" this in the human sense yet; the system is just telling you "something moved, look at it."

UI Review: getting humans to sign off on intent.

UI Review answers a different question: given everything that changed on this PR, does a human approve of it? The comparison point is different on purpose:

The merge base is the shared ancestor commit between the PR branch and its target branch (typically main). This matters because it means UI Review shows you the cumulative diff for the whole PR, every visual change introduced by every commit on the branch, from the moment it diverged, collapsed into one review, not a commit by commit trickle.

UI Review mechanics:
You assign reviewers to the PR's Chromatic build.
Reviewers can request changes, and Chromatic tracks those requests as a checklist against the build.
The review only passes once every assigned reviewer has approved, it's a gate, not a suggestion.

This is designed for the moment in your workflow where a human needs to look at an intentional redesign, a new component, a deliberately changed color palette, and say "yes, ship it", with a full paper trail of who signed off and what they flagged along the way.

UI Tests compare a build to its own history; UI Review compares a whole PR's worth of change to where it branched off.

Why conflating the two is the most common mistake.

Almost every point of confusion people have with Chromatic traces back to mixing up these two reference points. Here's the tell:
Common misconception: "UI Review is just Chromatic's PR comment / approval feature, same thing as UI Tests, just shown on the PR." No. UI Tests can be green (nothing unintentionally broke) while UI Review is still pending (nobody has signed off on the intentional changes yet), and vice versa, a human could approve a PR's UI Review while UI Tests still shows unresolved diffs from an unrelated regression. They are two separate passes over two separate comparisons.

Chromatic's own sequencing guidance: don't turn both on at once.

Chromatic's documented recommendation is to adopt UI Review later, after baselines have been approved and UI Tests are consistently green. The reasoning follows directly from the mental model above: UI Review is a cumulative, human judgment layer sitting on top of a foundation of trusted, mechanically verified baselines. If your baselines are still noisy, flaky stories, an unmigrated design system, half accepted diffs everywhere, turning on UI Review just means humans are now signing off on a mess that the automated layer hasn't stabilized yet. Get the scale calibrated first. Bring in the inspector once the scale can be trusted.

Baselines are per branch, reconciled through Git ancestry.

Baselines aren't global, they're tracked per branch, and Chromatic reconciles them by walking Git history. In the common case, a feature branch inherits its parent's accepted baselines when it forks off, so if main already has approved baselines, a fresh feature branch starts from those, and only new diffs introduced on the feature branch need attention.

The diagnostic habit this should train in you: if a long lived branch suddenly shows a wall of diffs, dozens of stories, all flagged, none of them things anyone touched, your first hypothesis should be ancestry, not rendering. Something has desynced the branch's lineage from where its baselines were established: it's gone stale relative to main, it was rebased or force pushed in a way that confused the ancestry walk, or it forked before a large batch of legitimate changes landed on main and never picked them up. Chasing this as if it were a font rendering bug or a flaky animation will waste hours. Chasing it as "why did this branch's baseline lineage diverge" gets you to the fix, usually merging/rebasing the branch against its target so the ancestry (and therefore the baseline set) reconciles again.
Be honest about the limit of certainty here: the merge base comparison model for UI Review is solid and documented. The exact mechanics of baseline propagation across a merge, a squash merge, or a rebase, precisely which snapshots survive, get re parented, or get invalidated, is the kind of detail that changes with product iteration. If you're debugging a specific ancestry looking wall of diffs, verify the current propagation behavior against Chromatic's current docs rather than assuming the intuition above is exhaustive.

The workflow (copy this).

A sane rollout, in order:
Turn on UI Tests only. Every build snapshots every story and diffs it against that story's baseline on that branch.
Establish baselines. Run builds on main, accept the current state of everything as correct. This is your calibrated zero point.
Work through PRs using accept/deny only. No reviewers, no checklist, just "does this diff represent a bug (deny) or a deliberate change (accept)."
Once UI Tests are consistently green (diffs are rare, and when they appear they're real, intentional, or quickly triaged), turn on UI Review.
Assign reviewers to PRs that need sign off (typically anything touching shared components, design system primitives, or user facing screens).
Reviewers approve or request changes against the merge base diff; the review checklist tracks open requests.
Merge once both gates are satisfied: UI Tests green (no unresolved unintentional diffs) and UI Review approved (every assigned reviewer signed off).

Produce the artifact.

You don't configure "UI Tests" as a distinct CLI invocation, it's just what running Chromatic does by default. The artifact worth having is the CI script and the mental checklist for reading a PR's Chromatic status.

package.json:

A CI step (conceptual, verify the actual GitHub Action line against Chromatic's current docs before wiring this up for real):

On a linked GitHub repo, this produces PR status checks, commonly something like "UI Tests" and "Storybook Publish", with an additional "UI Review" check appearing once that feature is enabled. Branch protection rules can make these checks blocking.

The other artifact is a one paragraph team note pinned wherever your PR template lives:

Pitfalls.
Treating a red UI Review as a bug report. It isn't. UI Review existing at all means someone has to look at intentional changes and approve them, a "failing" UI Review just means nobody's clicked approve yet, not that something's broken.
Enabling UI Review before baselines are trustworthy. If UI Tests are still noisy, UI Review becomes "reviewers rubber stamping a pile of noise," which trains people to stop reading diffs carefully, the opposite of what the feature is for.
Assuming UI Review is per commit. It's cumulative from the merge base. A reviewer looking at a PR on its fifth commit is looking at the sum of all five commits' visual changes, not just the fifth commit's delta.
Diagnosing an ancestry problem as a rendering problem. A wall of unrelated diffs on a long lived branch is very rarely "Chromatic is broken", it's almost always "this branch's baseline lineage has drifted from where you think it has." Rebase/merge against the target branch before you start hunting for CSS bugs.
Forgetting the two gates are independent. All reviewers approving UI Review does not clear a genuine visual regression sitting unresolved in UI Tests, and vice versa.
Onboarding a new teammate straight into UI Review. Throwing someone new into "assign reviewers, track change requests, get every approval" before they've built an intuition for what a normal accept/deny diff even looks like is a recipe for them either rubber stamping everything or blocking on things that don't matter.

Terms used.
Baseline, the last snapshot a human accepted for a given story (on a given branch); the reference point UI Tests diff against.
Merge base, the shared ancestor commit between a PR branch and its target branch; the reference point UI Review diffs against.
Play function, a Storybook function that runs on render to simulate user interaction (click, type, hover, drag), enabling interaction testing.
axe core, the accessibility rules engine Chromatic uses to surface a11y violations as part of UI Tests.
Change request, a reviewer's flagged objection during UI Review, tracked as an item on that PR build's checklist.
Ancestry / lineage, the Git history relationship Chromatic uses to figure out which baseline a branch should inherit and reconcile against.

Going deeper.
First build and the baseline, what a baseline actually is before you start reasoning about how branches inherit it.
Accept, deny, and the anatomy of a diff, the mechanics you should be fluent in before UI Review ever enters the picture.
CI integration and PR gates, how UI Tests and UI Review actually surface as blocking checks on a real PR.
testing strategy guide, for the broader question of where visual regression testing sits relative to unit/integration/e2e in a test pyramid.
github actions guide, for wiring any of this into a real CI pipeline correctly.

Check yourself.

Try to answer before expanding
What does UI Tests compare the current build against? What does UI Review compare the latest commit against?
A teammate says "my PR's UI Review shows a dozen changes I never touched, is Chromatic broken?" What's actually happening, and why?
Name the three categories of checks bundled under UI Tests.
What are the three concrete review mechanics UI Review provides (beyond just "look at a diff")?
Why does Chromatic recommend turning on UI Review after UI Tests are green, rather than from day one?
A long lived branch suddenly shows dozens of unrelated diffs. What should you suspect first, and why is that the right first suspicion?
Can UI Review be fully approved while UI Tests is still red? What does that combination actually mean?
If you're onboarding a new teammate to Chromatic, which workflow do you have them learn first, and why?

TL;DR.

UI Tests are the automated scale: every build vs. its own baseline, catching things nobody meant to change, covering visual/interaction/accessibility diffs. UI Review is the human customs inspector: latest PR commit vs. the merge base, with assigned reviewers, tracked change requests, and a full approval gate, for things people meant to change and need sign off on. Conflating the two, expecting UI Review to show only "your" changes, or treating it as a bug tracker, is the most common mistake. Turn on UI Review only after UI Tests are calibrated and green. Baselines live per branch and reconcile through Git ancestry, so a branch drowning in unrelated diffs is almost always a lineage problem, not a rendering bug.


Part 9. Ci And Pr Gates.

CI integration and PR gates.
Turn Chromatic into a required check that blocks bad merges without becoming the thing the team routes around.

Tier: intermediate Lesson handle: ci and pr gates

Intuition.

Think about a bouncer at a club door. A bouncer who checks IDs but has no authority to actually stop anyone from entering is just furniture, a nice ritual, but the door stays open no matter what he says. That's Chromatic running in CI without branch protection: it dutifully posts a status, the status says "changes detected," and the PR merges anyway because nothing is actually reading that status as a gate.

Now imagine the opposite failure: a bouncer who slams the door shut every single time someone's hair looks slightly different than their ID photo. Nobody gets in. Eventually the regulars start sneaking in through the kitchen. That's Chromatic with misapplied everywhere, or a gate so trigger happy that engineers add to their commit messages just to get merged. The tool becomes theater, then it becomes an obstacle, then it becomes ignored.

The lesson here is about building the middle path: a bouncer with real authority (branch protection turns advisory checks into blocking ones) who only turns people away for the right reason (the exit code doesn't fail on mere pixel diffs, a human decides), and who knows to wave through certain doors automatically (main branch auto accepts, since main is the source of truth for what "correct" looks like).

What's actually happening.

There are three moving parts that people conflate, and untangling them is most of this lesson:

1. The CLI exit code. When you run chromatic in a CI job, it's a process like any other, it exits 0 (success) or non zero (failure). By default, if Chromatic finds visual changes compared to baseline, that counts as "this build has changes," and depending on flags that can make the process exit non zero. If your CI step treats a non zero exit as a failed job, then any visual change at all, intentional or not, turns the whole CI run red.

2. The GitHub status checks. Separately from the CLI's own exit code, if your Chromatic project is linked to a GitHub repo, every build Chromatic runs posts one or more commit statuses directly to GitHub: "UI Tests," "Storybook Publish," and "UI Review" if you have that workflow enabled. These show up in the PR's checks list just like any other CI job.

3. Branch protection. GitHub lets you mark specific status checks as required on a branch (typically main). A check that isn't required is advisory, it shows up, might even show red, but the merge button stays green and clickable. A check that is required blocks the merge button until it passes.

The mistake people make is assuming step 1 and step 2 are the same gate. They're not. You can have the CLI never fail your CI job (via ) while still having "UI Tests" show as a failing, required GitHub check that blocks the merge, because the GitHub check's pass/fail state is determined by whether Chromatic's stories still match baseline, not by whether the CLI process exited 0.

This is the whole point of: it decouples "did the build run successfully" from "were there differences to review." Without it, a legitimate, intentional visual change (you redesigned a button) makes your entire pipeline job fail, same as a compile error, and someone has to re run CI or dig through logs to realize nothing is actually broken, it's just waiting for a decision. With it, the CLI process succeeds every time (assuming Storybook built and stories rendered), and the decision of whether changes are acceptable moves to the PR status check, where it belongs, visible in the PR UI, sitting there for a human (or on specific branches) to resolve.

The CLI exit code and the PR gate are two different mechanisms, branch protection is what actually blocks the merge.
Common misconception: "I added chromatic to my CI pipeline, so bad UI changes can't get merged now." Not true on its own. Two more things have to be true: the repo has to be linked so Chromatic posts GitHub status checks, and someone has to go into GitHub branch protection settings and mark "UI Tests" (and optionally "UI Review") as required checks. Skip either step and Chromatic is just a build log nobody reads.

The workflow (copy this).

Setup shape, piece by piece:
Secret. Add CHROMATIC PROJECT TOKEN as a secret in your CI provider (a GitHub Actions repo/org secret, or the equivalent in your provider). Never commit the token to the repo, it identifies which Chromatic project builds get attributed to, and anyone with it can push builds under your project.
Dependency. Keep chromatic in devDependencies, pinned like any other tool:
Script. Add a script that wraps the CLI with the flags your gate strategy needs:
CI job. This is where I have to be honest about a boundary: I am not going to hand you a line for a GitHub Actions step from memory. The action name and its current major version tag change over time, and printing a stale one from training data is exactly the kind of quiet inaccuracy that burns people weeks later when the action doesn't exist or behaves differently than documented. Go read Chromatic's current CI docs (chromatic.com/docs/github actions) and copy the exact line from there. What I can tell you with confidence is the shape the job needs, because this part doesn't drift:

The two things that must not drift regardless of which exact action you use: full git history (, Chromatic diffs against ancestor commits to find the right baseline and to power TurboSnap, and a shallow checkout breaks that), and the token passed as a secret, never inlined.
Branch protection. In the GitHub repo settings, under branch protection rules for main (or whatever your merge target is), add "UI Tests" (and "UI Review" if you're using that workflow, see L04) to the required status checks list. This is the step that actually converts an advisory check into a blocking one. Nothing about the Chromatic config does this, it's pure GitHub repo configuration.

The main branch auto accept. Once main is your source of truth, every future PR's baseline should be "whatever is currently on main," not "whatever a reviewer manually accepted three merges ago." The standard move is to auto accept changes when Chromatic runs specifically on main, scoped by branch:

Or conditionally in the workflow, running the plain script on feature branches and the auto accept variant only when the ref is main. The reasoning: by the time code lands on main, it already went through PR review (code review plus, ideally, UI Tests/UI Review). Re litigating the same diffs against main's own baseline update serves no one, there's no reviewer sitting there to click accept, so unresolved diffs just pile up as a permanently pending status. Auto accepting on main says "we already decided this was fine when we merged the PR; the baseline should simply move forward."

Applying broadly, across all branches, or without a branch scope at all, is the failure mode described in the summary: it means every diff, on every branch, gets waved through automatically. At that point Chromatic stops being a review gate and becomes a screenshot archive: it faithfully records what things looked like at each commit, but no comparison ever produces a decision that blocks anything. You lose the entire point of the tool while still paying for the snapshots.

Produce the artifact.

A stalled or red PR gate has exactly three possible root causes, and they call for three different fixes. Diagnosing which one you're in is the actual day to day skill here, don't guess, look at what phase the build is stuck in.

Phase A, awaiting snapshot capture. The Chromatic build itself hasn't finished, it's still building Storybook, spinning up cloud browsers, or capturing snapshots. The "Storybook Publish" check (and "UI Tests") will show as pending, not failed. Fix: wait, or check the Chromatic build log for an actual infrastructure failure (build script error, Storybook failing to start, a story throwing on render). This is a build health problem, not a review problem.

Three different stalls, three different fixes, read the phase before you act.

Phase B, awaiting human accept/deny. The build finished; Chromatic found visual differences against baseline; "UI Tests" is sitting red (or the review portion of it is) because nobody has looked at the diffs yet. Fix: someone opens the Chromatic build, reviews each changed story, and accepts (this is the new baseline) or denies (this is a regression, go fix the code) each one. This is the normal, expected steady state for a PR that touches UI, it's not broken, it's waiting on a decision.

Phase C, awaiting assigned reviewers. This only applies if UI Review is enabled (see L04). The build and the diff accept step might both be clean, but "UI Review" stays pending because specific people were assigned as reviewers and haven't approved yet, UI Review requires all assigned reviewers to sign off. Fix: check who's assigned, ping them, or reassign if someone's out. This is a people problem, not a tooling problem, and mistaking it for Phase A or B wastes time re running builds that are already fine.

Escape hatches for surfaces that shouldn't gate. Not every branch or every story needs to hold up a merge. Two flags exist specifically for this, skip running Chromatic entirely for a given condition (commonly wired to skip on certain branch patterns, like automated dependency bump branches or docs only branches where no component code changed)., narrow a run to a subset of stories by name pattern, useful when you want a fast/cheap gating run on a subset (e.g., only stories under active development) rather than the full suite, or when certain stories are known flaky and excluded until fixed (see L07 for the deeper flake elimination path, is a blunt short term exclusion, not a fix).

Use both sparingly. Every is a branch pattern where visual regressions can sneak through unreviewed; every permanent narrowing is a surface nobody is protecting. They're valid pressure release valves, not defaults.

Pitfalls.
Treating the CLI exit code as the gate. If you don't add, an intentional UI change (a deliberate redesign) fails your CI job the same way a broken build does. Engineers learn to associate "Chromatic failed" with "ignore it, it's probably just changes," which is exactly the muscle memory that lets a real regression slip through unnoticed too.
Forgetting branch protection entirely. Adding Chromatic to CI without marking "UI Tests" as a required check in GitHub branch protection means the check is purely advisory, visible, sometimes red, but the merge button never cares. This is the single most common way teams end up saying "we have Chromatic" while having zero actual enforcement.
Applying outside of main. Scope it to the branch that represents ground truth. Anywhere else, it silently deletes the review step and converts every build into an accepted baseline regardless of whether anyone looked at it.
Shallow checkout. If your CI checkout doesn't fetch full history ( in GitHub Actions terms), Chromatic can't reliably walk Git ancestry to find the right baseline commit, which produces confusing "everything is new" builds or broken TurboSnap comparisons (see L06).
Misdiagnosing a stalled gate. Re running a build over and over because "UI Tests" is still pending, when the real problem is Phase C (a reviewer hasn't approved UI Review), wastes CI minutes and doesn't fix anything. Check which phase you're in before you act.
Using as a permanent patch for flaky branches. It's meant for branches or surfaces that genuinely shouldn't gate (docs only changes, generated branches), not as a way to make a chronically flaky test suite stop bothering you. That's a symptom to fix at the story level (see L07), not to route around.

Terms used.
Status check, a pass/fail/pending indicator posted to a specific commit, visible in GitHub's PR UI, that CI tools (including Chromatic) use to report build results.
Required status check, a branch protection setting that makes a specific status check block the merge button until it passes.
Exit code, the numeric result a command line process returns on completion; 0 conventionally means success, non zero means failure. CI systems use this to decide whether a job passed., a Chromatic CLI flag that keeps the exit code at 0 even when visual changes are detected, so the CLI's own success/failure signal reflects build health, not review status., a Chromatic CLI flag that automatically accepts all detected visual changes as the new baseline for the branch it runs on, skipping human review for that run.
Merge base, the shared ancestor commit between a PR branch and its target branch; relevant to how comparisons and reviews are scoped (see L04)., a Chromatic CLI flag/config option to bypass running Chromatic under a given condition (e.g., a branch pattern)., a Chromatic CLI flag to restrict a run to a subset of stories matching a name pattern.

Going deeper.
L04, UI Tests vs UI Review, the two workflows whose statuses actually get gated here.
L06, TurboSnap and the snapshot budget, why full git history in CI checkout matters beyond just baselines.
L07, killing flake at the story level, the real fix for stories that make people reach for./github actions/ index.md, general GitHub Actions workflow mechanics, secrets, and job configuration./testing in ci/ index.md, how a visual regression gate fits alongside other required checks in a CI pipeline.

Check yourself.

Try to answer before expanding
What's the difference between the Chromatic CLI's exit code and a GitHub PR status check, why can one be green while the other is red?
What does actually change about how Chromatic behaves? What does it not change?
Why does marking "UI Tests" as required in GitHub branch protection matter, given that Chromatic already posts that status automatically?
Why is usually scoped to main only, and what breaks if you apply it to every branch?
A PR's "UI Tests" check has been sitting pending for 20 minutes. Name the three possible phases it could be stuck in, and how you'd tell them apart.
When is an appropriate tool, and when is it a sign you're avoiding a problem you should actually fix?

TL;DR.

Chromatic's CLI exit code and GitHub's PR status checks are two separate mechanisms, keeps the CLI green so intentional changes don't look like build failures, while the actual blocking power comes from marking "UI Tests" (and optionally "UI Review") as required checks in branch protection. Scope to main only, since applying it everywhere turns the tool into an unreviewed screenshot archive. When a gate stalls, diagnose which phase it's in, capture, human accept/deny, or reviewer approval, because each has a different fix. Use and as narrow, deliberate exceptions, not defaults, and always confirm the exact GitHub Actions line against Chromatic's current docs rather than trusting a remembered one.


Part 10. Turbosnap And The Snapshot Budget.

TurboSnap and the snapshot budget.
Cut cost and wall clock with TurboSnap, then learn the harder skill, knowing exactly when it silently falls back to a full rebuild.

Tier: intermediate Lesson handle: turbosnap budget

Intuition.

Imagine a warehouse that photographs every product on the shelf every single day, just in case something changed overnight. That's what Chromatic does by default: every story, every browser, every viewport, every mode, snapshotted fresh on every build. It's thorough. It's also wasteful, because most nights nothing moved on most shelves.

TurboSnap is the warehouse manager who says: "Let's check the delivery log first. If nothing came in for aisle 7, don't re photograph aisle 7, just re use yesterday's photo." That's the whole idea. Chromatic looks at what actually changed in your commit, figures out which stories could possibly be affected, snapshots only those, and copies the rest forward from the last approved baseline.

The catch, and this is the part that separates people who use TurboSnap from people who understand it, is that "the delivery log" isn't always clean. Sometimes something changed that the manager can't cleanly attribute to one aisle. A new store wide policy. A change to the loading dock everyone uses. When that happens, the only safe move is to re photograph the whole warehouse. TurboSnap has a specific, checkable list of situations where it makes exactly that call: a full rebuild. If you don't know that list, TurboSnap looks "broken", you added only changed, and yet CI shows the same duration and the same 1.0 per snapshot billing as before. It isn't broken. It's being careful. This lesson is about reading its caution correctly instead of fighting it.

What's actually happening.

TurboSnap is enabled with a flag: on the CLI, or in chromatic.config.json. Flip it on and Chromatic stops treating every build as "snapshot everything." Instead, for each commit it does two things:
Reads Git history to find what files actually changed between this commit and the last one Chromatic has a baseline for.
Walks the bundler's dependency graph, Webpack's or Vite's, whichever builds your Storybook, to trace, from each story file, everything that story file imports, transitively.

If a changed file is not reachable from a given story's import trace, TurboSnap concludes that story's rendered output could not possibly have been affected by this commit. So instead of capturing a fresh render in a cloud browser, it copies the existing snapshot from the baseline build and reuses it as this commit's result for that story.

That's the entire mechanism: Git diff tells you what changed, the dependency graph tells you who could care. Stories that nobody who changed anything could affect get a copy paste instead of a photo shoot.

TurboSnap's decision per story: trace reachability, then capture or copy.

The billing asymmetry, this is why you'd bother.

A captured snapshot, the story was actually re rendered and re photographed in a real browser, bills as 1 snapshot. A copied TurboSnap result, the story was skipped and its last baseline image reused, bills as 0.2 of a snapshot. That 5x discount is the entire financial case for TurboSnap. It's also the lever you can use to predict, before you ever run a build, roughly how much a given change is going to save you.

Ask yourself: of all the stories in this Storybook, how many are actually reachable from what I changed?
You tweaked a leaf component's CSS, a Button used in 40 stories across the app, but you only touched Button.module.css and nothing else. TurboSnap traces from every story back through its imports; only stories that import Button (directly or transitively) get recaptured. If Button is used in 40 of your 500 stories, you just paid roughly "billed snapshots" instead of. That's a real, large saving, this is the case TurboSnap is built for.
You bumped a dependency in package.json (with the lockfile updated correctly) that half your components import, or you touched a truly shared utility (a design system primitive, a global hook, a base layout component), now hundreds of stories trace back to that one changed file. TurboSnap still runs, but nearly everything gets recaptured anyway, so you're paying close to the full 500 no 1.0 regardless. The optimization didn't fail; the change genuinely touched almost everything, so there was nothing to save.
Broad refactors, renaming a widely imported type, restructuring a shared context provider, touching a top level layout, behave the same way: wide blast radius in the dependency graph means TurboSnap correctly recaptures almost everything.

So the mental model to carry forward: TurboSnap's savings scale inversely with how many stories transitively depend on what you changed. Small, leaf level changes save a lot. Deep, shared, foundational changes save little, not because TurboSnap is broken, but because the honest answer really is "yes, this could affect nearly everything."
Common misconception: "TurboSnap didn't save me anything, so it must not be working." Often the truer statement is "this commit's dependency graph really does touch nearly every story," and a full cost build is the correct, honest result, not a TurboSnap failure. Before assuming breakage, ask what you changed and how many stories import it, not just what percentage got copied.

The "up to 80%" figure, treat it as marketing, not a promise.

Chromatic's own materials describe TurboSnap as capable of reducing snapshot usage by up to 80%. Notice the framing: "up to." That's a ceiling observed somewhere, under some mix of narrow, leaf level changes, in some repo. It is not a guarantee about your repository, your team's commit patterns, or your component architecture. A team that mostly ships small, isolated component tweaks might regularly land near that number. A team whose day to day work touches shared design system primitives, global state, or app wide layout will see much less, build to build.

Quote the figure to set expectations honestly, "Chromatic's docs describe up to 80% snapshot reduction", but never restate it as "you'll save 80%" for a specific reader's repo, and never invent a more precise number of your own. If someone asks "how much will TurboSnap save us," the correct answer is "it depends on how localized your changes are, let's look at a few recent commits' dependency graphs," not a number pulled from marketing copy.

The workflow (copy this).

1. Enable it.

CLI flag:

Or in chromatic.config.json (camelCase, since config file keys mirror CLI flags in camelCase form):

2. Keep your lockfile present and in sync. This isn't optional housekeeping, a missing or out of sync lockfile is one of the documented full rebuild triggers (see below), and it's a silent one: nobody flags a PR for "forgot to commit," but Chromatic will quietly treat every such build as a full rebuild, and your bill won't explain why.

3. Audit preview.js for barrel imports before you rely on savings. (Full example below.) A single badly scoped import here can invalidate every story in the project, every time, regardless of how targeted your actual change was.

4. When a build costs more than you expected, run this checklist against it rather than assuming TurboSnap "isn't working":
Did package.json change without a valid, committed lockfile update?
Did Storybook configuration change?
Did any file imported by preview.js change, including transitively, through a barrel?
Did anything in the static assets folder change?
Did any file named by change?
Was passed (intentionally or by a copy pasted CI step)?
Was Chromatic's own infrastructure upgraded recently (out of your control, but worth checking their status/changelog before assuming your config broke)?
Was a new browser added to your project's test matrix?

Any one of these, confirmed, explains a full rebuild without anything being wrong with your TurboSnap setup.

5. Scope the trace deliberately, don't just react to surprises. Use to tell Chromatic "don't follow this file into the dependency graph even if something imports it", useful for files that change often but never affect rendered output (e.g., a changelog markdown file that happens to sit in a traced folder). Use to declare assets that exist outside the bundler's graph entirely (e.g., a font file or image referenced by URL rather than import) so changes to them are tracked and trigger rebuilds correctly even though the bundler itself never "sees" them as a dependency.

Produce the artifact.

Do this audit once, concretely, on a real project:
Open (or ). List every top level import.
For each import, ask: is this a single file, or a barrel (an index.ts that re exports many things)?
If you find a barrel import used just to pull in one decorator or one theme provider, replace it with a direct import path. Example:

Why this matters mechanically: TurboSnap's dependency trace starts from preview.js too (it's part of "any file imported by preview.js changed", the trigger runs in both directions: changes to files preview.js imports invalidate everything, precisely because preview.js's import graph is global to every story). When preview.js imports a barrel, the bundler's dependency graph now shows preview.js transitively depending on every file the barrel re exports, even ones no story actually uses. Change any one of those unrelated files, and TurboSnap correctly (by its own logic) concludes "something reachable from the global config changed," and invalidates every story in the project. The fix isn't a TurboSnap setting, it's tightening the import so the graph reflects what's actually used.
Write down, in your own project's terms, one sentence answering: "For a typical PR here, is our change footprint closer to 'one Button's CSS' or 'a shared layout primitive'?" That sentence is the honest, project specific replacement for quoting the 80% figure.

Pitfalls.
Assuming only changed is free once enabled. It still requires clean Git history and a working dependency graph. On a shallow CI clone (common default in many CI providers) Chromatic may not have enough Git history to compute the diff correctly, check your CI checkout depth if TurboSnap behaves unpredictably.
Blaming TurboSnap for a "surprise" full rebuild without running the checklist. Nine times out of ten it's the lockfile, the preview.js barrel, or a left in a copy pasted CI script.
Over using to chase savings. Excluding a file from tracing means Chromatic will never rebuild stories because that file changed, even if it turns out the file does affect rendering. Every entry is a bet that "this file cannot affect visual output," and if that bet is wrong, real regressions ship silently, copied forward from a now stale baseline instead of ever being re examined. Treat as a scalpel, applied file by file with a reason you could defend in a PR review, not a blanket performance knob.
Treating and as the same thing. is for telling Chromatic about assets outside the bundler graph so it can correctly track them; is for telling it to stop tracking something inside the graph. Reach for the wrong one and you either miss real invalidations or falsely include unrelated files in every trace.
Quoting "up to 80%" as a commitment to stakeholders. It's the ceiling from Chromatic's own framing, not a floor and not your repo's number.

Terms used.
TurboSnap, Chromatic's optimization that captures snapshots only for stories reachable, via Git diff + bundler dependency graph, from a commit's changed files; unaffected stories are copied forward from baseline.
/ onlyChanged, the flag/config key that enables TurboSnap.
Captured snapshot, a story actually re rendered and photographed in a cloud browser this build. Bills 1.0.
Copied snapshot, a story's prior baseline image reused as is for this build because TurboSnap judged it unaffected. Bills 0.2.
Full rebuild, TurboSnap's fallback mode: every story is captured fresh, as if weren't set, triggered by any of the documented conditions (config change, lockfile drift, preview.js reachable change, static asset change, named file change, infra upgrade, new browser)., excludes named files from dependency tracing entirely; changes to them never trigger a rebuild via the graph., declares files outside the bundler's own dependency graph (assets not reached via import) so Chromatic still tracks changes to them correctly.
Barrel file, an index.ts style module that re exports many other modules; importing from a barrel pulls the whole re export surface into any dependency trace that touches it.

Going deeper.

TurboSnap's cost/wall clock trade is one input into a bigger allocation problem: your snapshot budget isn't just a dollar figure, it's money, CI wall clock, and reviewer attention all being spent from the same pool. Governing that allocation across a whole team and product, deciding which projects get aggressive modes, which get lean TurboSnap first configs, and who owns the trade offs, is the subject of Governing visual QA across a team and product. For how snapshot count multiplies before TurboSnap even gets a say, see Modes, themes, viewports, locales. For how these builds plug into CI and what gates on them, see CI integration and PR gates.

If your CI's shallow clone depth is causing TurboSnap's Git diff step to misbehave, that's a CI configuration question worth cross referencing against github actions or testing in ci for how checkout depth and caching are generally handled in your pipeline.

Check yourself.

Try to answer before expanding
What two sources of information does TurboSnap combine to decide which stories to recapture?
A captured snapshot bills X, a copied one bills Y. What are X and Y?
Name four of the eight documented full rebuild triggers.
Why does a barrel import in preview.js invalidate every story, when a barrel import inside one component's own file would not?
Is "up to 80%" a number you can promise a specific team for their next release? Why or why not?
What's the difference between what removes from the trace versus what adds to it?
Why would a broad refactor across a shared layout component save little via TurboSnap even with correctly enabled?

TL;DR.

TurboSnap ( / onlyChanged) uses Git diff plus the Webpack/Vite dependency graph to recapture only stories actually reachable from what changed, copying the rest from baseline at 0.2 of a snapshot's cost versus 1.0 for a real capture. Savings scale with how localized your change is, leaf components save big, shared/foundational changes save little, and "up to 80%" is Chromatic's ceiling, not your repo's promise. A specific checklist of triggers (lockfile drift, config changes, anything reachable from preview.js, static folder changes, named files, infra upgrades, new browsers) explains every full rebuild; run it before assuming TurboSnap is broken. Audit preview.js for barrel imports, keep lockfiles honest, and use / deliberately, not as blanket savings knobs, every exclusion is a bet against missing a real regression.


Part 11. Killing Flake.

Killing flake at the story level.
Make snapshots deterministic so diffs are believable, fixing the story, never accepting the noise.

Tier: advanced Lesson handle: killing flake

Intuition.

Imagine a security camera pointed at a doorway. Every night it snaps a photo at exactly midnight, and every morning someone compares last night's photo to tonight's. If the door is exactly the same, no photo, no fuss. If someone painted the door red, the comparison flags it, good, that's the point of the camera.

Now imagine the camera has a slightly broken shutter that sometimes fires a half second early and catches a moth mid flight in front of the lens. Every few nights there's a blurry moth shaped smudge in the photo, at a different position each time, and the door underneath is completely unchanged. The person reviewing the diff can't tell "moth" from "someone actually changed the door" just by looking. After the third night in a row of moth smudges, they stop looking closely and just click "accept" without really checking. Two weeks later someone repaints the door a different color, the diff shows up looking exactly like every other moth night, and it sails through.

That's flake in visual regression testing. Chromatic's whole value proposition is "if the pixels changed, something happened, and a human should look." A flaky snapshot breaks that contract, the pixels changed for reasons that have nothing to do with your code. The fix is never to make the human look harder or to click faster. The fix is to remove the moth: make the story render the exact same pixels every single time, so that when a diff does appear, it is trustworthy by construction.

This lesson is about finding and removing every source of non determinism in a story's rendered output, the six usual suspects, and about knowing the one case where the "fix" isn't the story at all, it's the component.

What's actually happening.

Chromatic's snapshot model, which you met in earlier lessons, rests on one assumption: the same code, rendered the same way, produces the same pixels. A story is supposed to be a pure function from args (and global context, theme, viewport, mode) to rendered DOM. Given that assumption, a pixel diff is evidence, it means either the code changed, or the args changed, or the global context changed. Nothing else.

Flake violates the assumption. It introduces a hidden extra input to the "function", wall clock time, a random seed, network latency, whether a font finished downloading before the headless browser took its screenshot, that isn't controlled by the story at all. The rendered output becomes a function of when Chromatic happened to press the shutter, not just of what the code says.

The six usual suspects, as an ordered diagnostic.

When a story is flaky, walk this list in order, cheapest and most common problems first:

Diagnostic order for chasing down a flaky snapshot, cheapest, most common causes first.

1. Font loading. A webfont (Google Fonts, a self hosted, whatever) doesn't arrive instantly. The browser first paints with a fallback system font, different metrics: different character widths, different line heights, then swaps to the real font once it downloads. If Chromatic's headless browser captures the screenshot during that window, you get a snapshot with the fallback font's slightly wider or slightly narrower text, which pushes wrapped lines, button widths, and container heights around by a few pixels. Run after run, the swap lands at a different, unpredictable moment relative to the shutter, so the diff is different every time. It looks exactly like a layout regression, nobody would guess "font" from the diff image alone.

2. Image loading. Same shape of problem, different asset. An tag with a real or slow resolving src may still be loading, or partially loaded and progressively rendering (common with JPEGs), or replaced by a broken image icon if the request hasn't resolved when the shot is taken. Every capture might catch the image at a different stage of "in."

3. Animation and transition. If a component has a CSS transition, a mount animation, a modal that fades in, or a JS driven animation loop, the time from render to when Chromatic snaps the screenshot determines what the pixels look like: fully invisible, half faded, fully settled, or somewhere on an easing curve that never lands on the same intermediate value twice. Two builds of the identical code can each get an arbitrary point along that curve, and the diff between two arbitrary points looks like constant, meaningless noise.

4. Anything that renders "today," a relative timestamp ("3 minutes ago"), a countdown, or the current year will differ from one CI run to the next simply because time moved on between them. This one is sneaky because it's not really random, it's deterministic but tied to wall clock time, which for testing purposes is exactly as bad as randomness, since the story wasn't asked to hold time still.

5. Anything that shuffles list order, picks a random avatar/color/placeholder, generates a random ID that gets rendered visibly, or drives a randomized animation seed will differ across renders for no other reason than the RNG fired differently.

6. Un stubbed network. If a story fetches from a real endpoint, even a fast, reliable one, the rendered result depends on how long that request takes to resolve relative to the capture, whether the loading state, the success state, or (on a bad day) an error state gets captured, and what the live data actually contained at the moment of the request. A live service is the least controllable dependency you can put in a story, because you don't own its behavior or its timing.

Fonts in depth: why "just wait for the font" isn't the fix, determinism is.

The instinct is to add a setTimeout or a "wait for fonts" hook and hope the font has loaded by the time the shot fires. That's still racing the clock, it just narrows the window rather than closing it. The actual fix is to make the font state deterministic before capture, not probabilistically likely:
Preload the font so the browser fetches it as an eager, blocking priority resource rather than discovering it lazily while painting the story:

is loaded into every story's document head, so this applies globally rather than per story.
Self host the font instead of pulling it from a third party CDN at story render time, one less network round trip whose timing you don't control, and one less external dependency that can be slow or briefly unavailable when Chromatic's crawler happens to hit it.
Combine that with CSS that avoids 's two stage paint for anything you're snapshotting, you want the browser to either wait for the real font or fall back to a metrically similar font, not silently repaint mid story. (The exact value to use is a per project call; the point is to pick a strategy that yields one deterministic layout, not "whichever one finishes first this run.")
Common misconception: "The diff shows text shifted by two pixels, so a layout dependency must have changed." Two pixel text shifts with no code change anywhere near typography are the single most common flake fingerprint, and they are font swap timing almost every time. Check font loading before you go spelunking through the component for a "hidden" layout bug that isn't there.

Animation and transitions in depth: land in a settled state.

A story exists to answer "what does this look like," not "what does this look like at t=340ms into a 400ms ease out." If a component transitions in on mount, the story needs to force it into its end state before Chromatic's shutter fires, or the capture is sampling an arbitrary, non reproducible instant.

Concretely, that usually means one of:
Disabling the animation/transition entirely for the story (a prop, a class, or a decorator that sets a "reduced motion" flag the component already respects for accessibility, many components already have this hook because of support, which doubles nicely as your test hook).
Using a play function (interaction testing, covered elsewhere in this guide) to drive the component past the transition and then let Chromatic capture, e.g., open the modal, wait for the transition's transitionend, then let the snapshot happen.
For JS driven animation loops (canvas, WebGL, physics based motion), pausing the loop at a fixed, known frame for the story rather than letting it free run.

The common thread: the story should describe a state, not a moment in an ongoing process. If a design genuinely has multiple meaningful states (closed becomes opening becomes open), those are two or three separate stories, each pinned to one settled state, not one story that happens to get caught wherever it happens to be.

Time and randomness in depth: freeze the clock, seed the dice.

The fix for both and is the same shape: make the nondeterministic input itself deterministic, at the story or decorator level, so the rendered output goes back to being a pure function of args.

For time, that typically means faking the clock before the component renders, for example with a decorator that installs a fixed time fake clock (Sinon's useFakeTimers, or your test tool's equivalent) for the duration of the story:

For randomness, seed it (use a seeded PRNG instead of in the code path the story exercises) or stub it outright at the story/decorator level so a call to the random function always returns the same value during a snapshot. Either way, the goal is the same: by the time the story renders, "now" and "random" are fixed constants as far as the component is concerned, not live sources of entropy.

Network in depth: stub it in the story, don't hope the mock server is fast.

A story that talks to a real backend, even a fast, "reliable" staging API, has signed up for two uncontrolled variables: the network's timing (does the spinner or the loaded content get captured?) and the network's content (did someone change the seed data since the last snapshot?). Both make the snapshot a function of something outside your codebase.

The fix is to stub or mock the request at the story level, so the response, and its timing, is authored as part of the story itself, exactly like args:

(The exact mocking mechanism, a network intercept addon, MSW, a fetch wrapper you control, is a project level choice; the invariant that matters for Chromatic is that the story's args plus mock fully determine what gets rendered, with no live request in the path.) If you want to intentionally snapshot a loading state or an error state, make those their own explicit stories with a mock that resolves never, or a mock that rejects, don't rely on a live request happening to be slow or happening to fail on the day Chromatic runs.

The diagnostic distinction: flaky snapshot vs. genuinely nondeterministic component.

Everything above assumes the underlying component is fine and the story is letting an external variable leak in. That's the common case, and the fix lives entirely in the story/decorator layer, you never touch the component's logic to fix it.

But sometimes the component itself renders differently on every mount even with fixed args, fixed globals, and no external inputs at all, e.g., it generates its own random ID internally with no way to inject one, it reads deep inside a memoized calculation with no seam to freeze it from outside, or it has an actual race condition in its own effects that produces different DOM depending on scheduling. In that case, no amount of story level stubbing can fix it, because the nondeterminism is baked into the component's own code, not into how the story exercises it.

The diagnostic question is simple: can I make this story deterministic using only story/decorator/mock level tools (freeze time, stub network, force a settled state, preload fonts), or does making it deterministic require changing the component's source? If it's the former, it's a story hygiene fix, you're not touching the component. If it's the latter, it's a code fix, the component needs an injectable clock, an injectable ID generator, or a real bug fix for a race condition, and Chromatic has done its job by surfacing that the component's own behavior is unstable.
Common misconception: "This story is flaky, so Chromatic is unreliable here, I'll just deny then reaccept until it settles, or set it to skip." Denying a flake at random doesn't fix anything, and skipping the story removes coverage rather than removing the actual nondeterminism. Every flake has one of the six causes (or a genuine component bug); find which one it is and remove it.

The compounding cost of ignoring this.

Flake is not merely an annoyance for one PR. It has two compounding costs across the whole workflow:
It trains reviewers to mass accept. If a reviewer sees the same three stories produce "random" moth smudge diffs every single build, they learn, correctly, given the evidence they're shown, that diffs on those stories are noise. They start clicking "accept all" without inspecting each one closely. That erases the entire value built up in the earlier rungs of this guide: the gap that pixel diffs catch that assertions can't (L01), the discipline of a clean baseline (L02), the careful accept/deny habit (L03), the UI Tests vs. UI Review split (L04), and the CI gating that makes all of this matter on every PR (L05). A trained to mass accept reviewer defeats every one of those, because the gate is only as good as the human decision behind it, and flake corrodes that decision.
It defeats TurboSnap's copy path. From L06: TurboSnap copies a story's previous snapshot forward as a "turbosnap" (billed at a fraction of a full capture) when the story's files haven't changed. A story that's flaky at the pixel level never stabilizes into "no visual difference from baseline", every build looks like a new diff against the last one, so it can never cleanly settle into being copied forward the way an unaffected, stable story would. Practically, an unstable story keeps re capturing (or keeps generating diffs to review) far more than a deterministic one would, working against the exact snapshot budget savings TurboSnap exists to deliver.

Killing flake, in other words, isn't hygiene for its own sake, it's what keeps the entire pixel diffing bet (assertions can't see this, but a diff can) actually cashable.

What Chromatic itself ships toward this problem.

You should know these exist, but treat them as "go read the current docs," not as fully specified behavior to memorize, this area moves and the specifics below are deliberately left vague because they aren't verified against a fixed version:
SteadySnap, a flake reduction feature described on Chromatic's docs as stabilizing rendering by tracking browser activity, freezing dynamic content, and using burst capture. It's a real, named feature worth looking up when you're fighting flake, but don't assume anything about whether it's on by default, opt in, or configured through a particular key, check the current docs page before you tell a teammate how it behaves.
A dedicated flake filter docs page also exists. Again, look it up rather than guessing at its mechanics.

These features exist precisely because the six suspects list above is a known, common failure mode across the whole Chromatic user base, not something specific to any one team's stories. But they are infrastructure that reduces the symptom; they don't replace doing the diagnostic work in this lesson, because a component with genuine nondeterminism still needs a code fix no matter how good the platform's stabilization gets.

The workflow (copy this).
Reproduce locally first. Run the story in Storybook directly (not through Chromatic) several times, or use your test runner to render it repeatedly. If you can already see the output differ locally, you've confirmed it's not a Chromatic infrastructure quirk, it's really in the story or component.
Walk the six suspects in order (see the diagnostic diagram above): fonts becomes images becomes animation/transition becomes becomes becomes network. Cheapest and most common first.
For each suspect that applies, apply the matching fix at the story/decorator level:
Fonts becomes preload in, self host, avoid a two stage font swap.
Images becomes ensure src resolves to a fast, local, or mocked asset; wait for onLoad before considering the story "ready" if your tooling supports a ready signal.
Animation/transition becomes force a settled end state via prop/class/decorator, or drive past it with a play function.
becomes freeze the clock with a decorator for that story.
becomes stub or seed it for that story.
Network becomes mock the request and its data at the story level; never let a live request into a snapshot.
Re run and diff against itself. Render the story repeatedly (locally, or via a few throwaway Chromatic builds) and confirm the output is now byte for byte identical each time.
If it's still nondeterministic after all six fixes, stop treating it as a story problem. Trace the nondeterminism into the component: look for internal, non injectable use of, unseeded IDs, or scheduling races in effects. That's a code fix, not a story fix, file it and treat the flaky snapshot as a real bug report, not noise to suppress.
Never "fix" flake by denying then reaccepting repeatedly, or by skipping the story. Both remove signal without removing the cause.

Produce the artifact.

A worked example: a Toast component that shows a relative timestamp, fades in on mount, and previously fetched its message from a live endpoint.

Before, flaky on three counts (time, animation, network):

After, all three suspects removed at the story/decorator level:

Every source of "different pixels, same code" has now been pinned: the clock is frozen so the relative timestamp is constant, the network response is mocked so the message text is constant, reduceMotion forces the settled end state so no transition frame is ever captured mid flight, and the font is preloaded so text metrics don't shift between a fallback and swapped in webfont. What Chromatic captures now is a pure function of args, exactly the assumption the whole tool depends on.

Pitfalls.
Papering over flake with on the affected branch. That doesn't fix determinism, it just silences the review, the next real regression on that story will auto accept right along with the noise.
"Waiting a bit longer" instead of forcing a state. A longer setTimeout before capture narrows the flaky window but doesn't close it; CI machines are variable speed, and "usually long enough" becomes "occasionally not long enough" again under load.
Fixing time or randomness globally in a way that breaks other tests. A global monkey patch of Date or Math.random across your whole test suite can have side effects far outside the one flaky story. Prefer scoping the fix to the decorator/story, not to a global override that outlives the render.
Treating a component level race condition as a "just flaky, add it to the skip list" problem. If the component genuinely renders different DOM on identical inputs across mounts, that's very likely to bite users too, not just your snapshot tool, Chromatic caught something real.
Assuming SteadySnap or the flake filter will make the six suspects diagnostic unnecessary. They reduce symptoms at the infrastructure layer; they are not a substitute for making a given story's render actually deterministic, and you should still fix the root cause you can identify.
Forgetting that a mocked network call still needs to be complete enough to render the real DOM shape. A half stubbed response that leaves some field undefined can trigger a different conditional render branch than production data would, that's not flake, but it is a related "story doesn't represent reality" trap worth watching for while you're in this code.

Terms used.
Flaky snapshot, a story whose captured pixels differ between runs despite no change to the code being tested; caused by an uncontrolled external input leaking into the render (time, randomness, network, font/image loading, animation timing).
Genuinely nondeterministic component, a component that renders different output on repeated mounts even with fixed args and no external variables, because the nondeterminism is inside its own logic (unseeded ID generation, internal unfrozen clock reads, a real scheduling race). Requires a code fix, not a story fix.
Settled state, the end state of an animation or transition, after all motion has completed; the state a story should capture instead of an arbitrary in between frame.
Freeze the clock, replacing the real system clock with a fixed, fake one for the duration of a story's render so any Date derived output is constant.
Seed / stub randomness, forcing a random number source to return a fixed, known value (or a reproducible sequence) during a story so random derived output is constant., a Storybook config file whose contents are injected into the of every story's rendered document; used here to preload fonts.
SteadySnap, a named Chromatic flake reduction feature (stabilizes rendering via activity tracking, dynamic content freezing, and burst capture); check current docs for exact behavior.
Flake filter, a separate Chromatic docs page/feature addressing flake; check current docs for exact behavior.

Going deeper.
L01, the gap assertions cannot see, why pixel diffs matter enough to be worth this effort to keep clean.
L02, first build and the baseline, what a baseline is and why a flaky story can never cleanly earn one.
L03, accept, deny, and the anatomy of a diff, the review habit flake corrodes when reviewers learn to mass accept.
L06, TurboSnap and the snapshot budget, why a story that never stabilizes never earns the cheap "copied" snapshot.
For interaction driven ways to land a component in a settled state (play functions), see the testing library guide.
For broader test flake concepts and quarantine strategies outside of visual testing, see the testing strategy guide and the testing in ci guide.

Check yourself.

Try to answer from memory before expanding.
Name the six usual suspects for a flaky snapshot, in the order you'd check them.
Why does a late swapping webfont cause a layout shaped diff, and what's the actual fix (not "wait longer")?
What's wrong with capturing a snapshot mid transition, and how do you land a story in a settled state instead?
What's the difference between "freeze the clock" and "just don't render a date"? Why is freezing usually the better fix?
Why does stubbing network at the story level matter even if the real endpoint is fast and "basically always works"?
What is the precise distinction between a flaky snapshot and a genuinely nondeterministic component, and why does that distinction determine whether you touch the story or the component's source?
Name the two compounding costs of leaving flake unfixed, and connect each one to an earlier lesson in this guide.
What does Chromatic ship toward this problem, and why should you look up its current behavior rather than assume specifics?

TL;DR.

A story is supposed to be a pure function of its args, same code, same render, every time, and Chromatic's whole diff review contract depends on that being true. Flake breaks it by letting an uncontrolled input (font swap timing, image loading, animation/transition timing, or a live network call) leak into the rendered pixels. Walk the six suspects in that order, and fix each one at the story/decorator level: preload fonts instead of hoping they arrive in time, force animations into a settled end state, freeze the clock, seed or stub randomness, and mock network requests so the response and its timing are story authored. If a story is still nondeterministic after all six fixes, the nondeterminism lives in the component itself, that's a code fix, not a story fix. Left unaddressed, flake trains reviewers to mass accept (erasing the value of L01 L06) and defeats TurboSnap's cheap copy path (undermining L06's snapshot budget savings). Chromatic ships its own mitigations, SteadySnap and a flake filter feature, worth looking up in current docs, but they don't replace doing this diagnostic work yourself.


Part 12. Modes And Combinatorics.

Modes, themes, viewports, locales.
Snapshot one story under many global configurations, and design the matrix deliberately instead of letting it multiply.

Tier: advanced Lesson handle: modes and combinatorics

Intuition.

Picture a single story, say Button.Primary, as a photograph subject. Up to now, in this guide, you've been taking one photo of it: whatever the default lighting, whatever the default backdrop, whatever the default lens the camera happens to have loaded. That's a single snapshot per story per browser per viewport, and it's been enough to catch pixel regressions.

But real products don't render under one configuration. They render in dark mode and light mode. They render at 375px and at 1440px. They render in English and in German (where the same label is 40% longer and might wrap). A component that looks perfect in light desktop English can silently break in dark mobile German, wrong contrast ratio, overflowing text, a layout that only holds together at one breakpoint. Assertion based tests don't catch this because nothing threw an error; the button still rendered, it just rendered ugly or unreadable. This is exactly the category of bug this whole guide exists for (see L01), just multiplied across a grid of configurations instead of caught at a single one.

Modes are Chromatic's answer: take the same photograph, but shoot it multiple times, once per configuration, and diff each configuration against its own history independently. Not a new camera, the same camera, the same story, just more film.

What's actually happening.

Here's the thing to internalize first, because it's the fact most likely to be garbled in secondhand explanations: modes are not a Chromatic only concept bolted onto Storybook from outside. They are built entirely on two things Storybook already has:
Globals, Storybook's mechanism for values that apply across all stories (or are overridden per story), exposed as toolbar controls in the Storybook UI. Story globals give you per story theme/viewport/locale context.
Decorators that read those globals, a wrapper component that looks at the current global value (theme, locale, viewport, whatever you've named it) and renders the story inside the right provider, wrapper div, or CSS class.

This is the exact same mechanism that uses to give you a theme switcher toolbar button, and that i18n addons use to give you a locale switcher. Chromatic doesn't invent a parallel rendering pipeline, it just says "instead of rendering this story once with whatever the globals happen to default to, render it once per named combination of global values I give you, and treat each rendering as its own thing to track."

That last clause, "treat each rendering as its own thing to track", is the part that's actually new, and it's where the interesting design questions live.

One story, two globals driven renders, two separately tracked snapshots.
Common misconception: "Modes are a Chromatic feature that themes my components." No, Chromatic doesn't theme anything. Your decorator (built on or your own custom decorator reading globals) does the theming. Chromatic's contribution is purely the matrix bookkeeping: naming each combination, rendering it, and tracking its baseline separately. If your decorator doesn't actually respond to the theme global, setting a Chromatic mode for will just re render the same light mode pixels twice and tell you nothing.

The workflow (copy this).
Define the modes in one place.

The convention is a dedicated file exporting a single allModes object, marked so the values stay literal types instead of widening to string:

Each key is the mode name, a human readable label that shows up in the Chromatic UI as its own tracked "column" for every story it's applied to. Each value is a bag of global names to global values. The names (theme, viewport) have to correspond to globals your preview.ts actually declares via globalTypes, and that your decorators actually read, Chromatic doesn't validate that a global does anything, it just sets it before rendering.
Apply modes at the level that matches their scope.

You attach modes via parameters.chromatic.modes, and, this is the part worth slowing down for, you can attach them at three different levels, and Storybook's normal parameter inheritance rules apply.

Project level, in, applies to every story in the whole Storybook:

Component level, in a story file's meta, applies to every story in that file:

Story level, applies to just that one story:
Understand that modes stack, they don't override.

If you've used Storybook parameters generally, your instinct is probably "story parameters override component parameters override project parameters, last one wins." Modes break that pattern on purpose. Modes at different levels merge into a combined set, they don't replace each other.

Worked example, walk the inheritance for the Danger story above, assuming the project and component level configs shown earlier:

Every other story in that same file that doesn't add its own story level modes still gets 3 (project + component), not just its own. If two levels happen to define a mode with the same name, the more specific level's value wins for that name, but the set of names is still the union across all three levels. Nothing you configure at the story level silently drops what the component or project level configured; you're always adding, never replacing, unless you reuse an identical mode name.
Name modes like you'd name a database primary key.

Here's the fact that turns "modes" from a convenience feature into something you have to be careful with: each mode has its own independent baseline and its own independent approval, keyed on the mode name alone.

That means Chromatic doesn't think of as "the dark desktop rendering of whatever story this is attached to, whose history I derive by re deriving the config." It thinks of it as: a mode literally named, with a chain of accepted snapshots under that name. If you go back to modes.ts next sprint and rename it to because that reads better, Chromatic has no idea is "the same thing, just renamed." As far as baseline tracking is concerned, had an approved history and now has none of its stories exercising it anymore (it just vanishes from future builds), and is a brand new mode with no baseline at all, meaning the very first build after the rename will show every single story under that mode as a fresh, first time "new snapshot," not a diff. If your CI gate treats new snapshot count as noise worthy or requires someone to click through approvals, a rename can generate a wall of "changes" that are actually just baseline reset, and a reviewer skimming through them fast enough could accidentally rubber stamp an actual regression sitting in the middle of that stack.

Treat mode names as stable identifiers, the same discipline you'd apply to a URL slug or a database primary key. If you must rename for clarity, do it deliberately, and expect (and warn your team about) an approval pass to re baseline the renamed mode.
Do the arithmetic.

Modes multiply the snapshot count for every story they're attached to, and this connects directly to the budget conversation from L06. The formula is:

And project wide:

Concretely: say you have 200 stories, you've attached a 4 mode set (, ) at the project level so it silently applies everywhere, and Chromatic is capturing in 1 browser. That's not 200 snapshots per build, it's:

Add a locale axis, English, German, Japanese, as a fifth dimension crossed with the other four, and you've quadrupled again before you've touched a second browser:

This is the arithmetic that quietly blows through a TurboSnap optimized budget. TurboSnap (L06) narrows which stories get captured on a given commit; modes multiply how many snapshots each surviving story produces. The two interact multiplicatively, not independently, a commit that TurboSnap correctly narrows down to 10 changed stories is still 10 no (mode count) no (browser count) snapshots, not 10.
Design the matrix, don't let it accrete.

Given that arithmetic, the wrong default is "attach the full mode set at the project level and let every story inherit all of it." That's how a 4 no multiplier turns into a 12 no multiplier turns into a bill nobody signed off on, one addon install and one well meaning "let's also check locales" at a time.

The right default is a stated decision, per component, about which cells in the matrix earn their keep:
Full matrix (all themes no all viewports no maybe locale) for the handful of components where the matrix cells are genuinely likely to diverge: a responsive nav bar, a design token driven Card or Button that every theme touches, a layout primitive like a grid or a modal that reflows at breakpoints.
One mode (or the plain default, no chromatic.modes at all) for everything else, a tooltip, an icon only button, a static footer link, where a theme swap only recolors a CSS variable and a viewport swap doesn't change the layout at all.

Write the rationale down next to the config, the same way you'd write down why a test is skipped:

That comment is the deliverable as much as the config is, six months from now, someone auditing snapshot spend needs to be able to tell "deliberate coverage decision" apart from "somebody copy pasted the full matrix everywhere because it seemed thorough."
Remember the Storybook side dependency.

None of this works without two things living on the Storybook side, not the Chromatic side:
Story globals (the per story theme/viewport/locale context) have to actually exist and actually be read by a decorator. If nobody's wired a decorator to the theme global, setting chromatic.modes values for theme changes nothing about what renders, you'll pay for extra snapshots that are pixel identical to each other.
remains a separate install in current Storybook, it is not bundled the way some earlier "essentials" era addons were. If you want the toolbar driven theme switching and the conventional theme decorator that addon provides, you install it explicitly; don't assume a fresh Storybook scaffold gives it to you for free.

Produce the artifact.

A minimal, working three file cut of this pattern:

Running this through produces, for NavBar.Default, two independently tracked snapshot rows in the Chromatic build UI, and, each with its own history. Every other story in the project that doesn't set chromatic.modes renders once, under whatever initialGlobals says ( here), same as before this lesson.

Pitfalls.
Renaming a mode and expecting continuity. Covered above, worth repeating as a pitfall in its own right: a rename is a new mode, full stop. Baselines don't follow the label.
Attaching the full mode set at the project level "to be safe." This is the single fastest way to blow a snapshot budget, every story in the project inherits it, including the ones where no cell in the matrix could plausibly differ.
Forgetting that modes stack. If you're debugging "why is this story generating 6 snapshots when I only configured 2 at the story level," check the component meta and the project preview, they're adding, not being overridden.
Setting a mode for a global your decorators don't read. You'll get real, billed snapshots that are visually identical to your default render, paying the multiplier with none of the coverage benefit.
Crossing every axis by default. Theme no viewport no locale as one combinatorial mode set for a component where, say, locale never actually changes that component's layout is spend without signal. Cross axes deliberately, per component, not as a template you paste everywhere.
Treating "one mode" as "no coverage." For low risk components, a single default render (no chromatic.modes at all, or one deliberately chosen mode) is a legitimate, stated decision, not a gap to be filled in later. The point of this lesson is calibration, not maximization.

Terms used.
Mode, a named combination of Storybook global values that Chromatic renders and tracks as its own snapshot lineage, independent of any other mode on the same story.
Global (Storybook), a value that applies across stories (or is overridden per story) and is typically exposed as a toolbar control; the mechanism modes are built on.
Story globals, the per story theme/viewport/locale context that lets an individual story override the ambient global values.
Decorator, a wrapper Storybook renders a story inside of; in the modes context, the decorator is what actually reads a global (like theme) and does something visible with it (like applying a CSS class or context provider).
allModes, the conventional name for the exported object in enumerating named mode configurations for reuse across story files.
Stacking / merging, the rule that chromatic.modes at project, component, and story level combine into a union rather than the story level overriding the others.
Baseline, the last accepted snapshot for a given story and mode combination; modes each carry their own, keyed on mode name., the separate install Storybook addon conventionally used to provide the theme switching decorator and toolbar item that modes rely on for a theme global.

Going deeper.
L06, TurboSnap and the snapshot budget, the budget math this lesson's multiplier feeds into.
L03, Accept, deny, and the anatomy of a diff, what accepting/denying looks like when you're doing it per mode, not just per story.
L07, Killing flake at the story level, relevant once a mode's decorator introduces its own source of nondeterminism (e.g. a theme transition animation).
design systems guide, for the token and theme architecture decisions that determine which components actually need full matrix mode coverage.

Check yourself.

Try to answer before expanding.
What two pre existing Storybook mechanisms are modes built on top of? Why does that matter when a mode "does nothing"?
You configure chromatic.modes with 2 entries in preview.ts, 2 more (one same named, one new) in a component's meta, and 1 more at a single story. How many effective modes does that one story get, and which value wins for the name that appears at both levels?
Why does renaming a mode key in modes.ts cause a wave of "new" snapshots instead of quiet continuity?
A team has 300 stories, wants a 3 theme no 2 viewport matrix applied everywhere, capturing in 2 browsers. What's the per build snapshot count, and what's the one config decision most likely to bring that number down without losing real coverage?
Give one concrete example of a component that deserves the full matrix and one that doesn't, and state the rationale for each.

TL;DR.

Modes let a single story be snapshotted under several named global configurations (theme, viewport, locale, etc.), built on ordinary Storybook globals plus decorators, not a separate rendering system. Define them once in as allModes, apply via parameters.chromatic.modes at project, component, and/or story level, and remember those levels stack into a union rather than overriding each other. Each mode carries its own baseline and approval keyed on its name alone, so renaming a mode orphans history and forces a re baseline. Every mode you activate multiplies that story's snapshot count, and that multiplier feeds straight into the L06 snapshot budget, so the deliverable isn't "add modes," it's a stated, per component decision about which cells in the theme no viewport no locale matrix are worth capturing, and a clear default (usually a single mode) for everything else.


Part 13. Design Code Parity.

Chromatic as design/code parity.
Once the built UI is published, versioned, and diffed on every PR, it becomes the artifact of record, and Figma vs shipped drift becomes a decision with a diff attached.

Tier: advanced Lesson handle: design code parity

Intuition.

Think about how design review normally works. A designer opens Figma, looks at a frame, and says "looks good" or "the spacing's off." Then an engineer builds the thing, and somewhere between the Figma frame and the deployed component, a dozen small decisions get made that nobody reviews: what happens when the string is too long, what the button looks like with no icon, what the dropdown does when there are zero items, what the whole thing looks like in dark mode at 320px wide. The Figma frame never had opinions about any of that, because Figma frames are static and finite. The shipped component is neither.

Chromatic's whole pitch, once you strip away the CI gate mechanics you learned in earlier lessons, comes down to one reframe: stop reviewing the picture of the UI, start reviewing the UI. When Chromatic builds your Storybook and publishes it, what a designer clicks into isn't a screenshot and isn't a Figma frame that an engineer eyeballed once, it's the actual compiled component, running in a real browser, with real fonts, real CSS cascade, real focus states, real event handlers. You can click the button. You can open the dropdown. You can tab through it. This is the same object that's about to ship to production, because it's literally built from the same source.

That single fact, the review artifact and the shipping artifact are the same artifact, is what makes "design/code parity" a meaningful phrase instead of a vibe. Parity isn't something you assert in a standup ("yeah it matches Figma"). It's something you can point at: here's the published story, here's the diff against last week's baseline, here's exactly which pixels moved and on which commit.
Common misconception: "We have design/code parity because Chromatic passed." Chromatic passing means the render is stable, it matches its own baseline. It says nothing about whether that baseline ever matched the Figma file. Parity with the design system is a human judgment that happens at the diff, not a judgment the diff replaces.

What's actually happening.

Walk through the mechanics from earlier lessons, but now read them through a design lens instead of a QA lens.

UI Tests (L04) are the automated regression guard, they catch unintentional drift. A developer changes a shared mixin, twelve components shift by 2px, UI Tests flags all twelve, someone accepts or denies. That's necessary but it isn't design review. Nobody with design judgment needs to look at "this shadow got 1px darker because of a token change we already approved."

UI Review is different. It's built for intentional changes, the ones where a human made a deliberate call and another human needs to bless it before merge. Concretely, UI Review:
Diffs the latest commit on the PR branch against the merge base (the shared ancestor with the target branch), so what a reviewer sees is "everything that changed on this branch," not just the latest commit's delta.
Lets you assign reviewers, specific people, which for a design parity workflow means specific designers, not "whoever's free."
Tracks a change request checklist, reviewers can flag individual stories as needing changes, and those flags persist as actionable items rather than a one shot approve/reject.
Requires all assigned reviewers to approve before the review passes as a whole.

That last point is the mechanism that actually puts a designer inside the merge path instead of next to it. Compare two setups:

Setup A is what almost every team defaults to without realizing it, because it feels lower friction. Setup B is what "design/code parity" actually requires, because Setup A has no consequence for merging past a designer's objection, the objection just becomes noise in a channel. Chromatic's own guidance, worth taking at face value, is to bring UI Review in after UI Tests are green and baselines are settled, i.e., don't make a designer wade through incidental pixel noise; hand them a clean, stable render to react to.

UI Tests catches accidental drift; UI Review is the human gate for intentional changes, and only the second one needs a designer.

Drift as a decision, not an argument.

Here's the part that actually changes how teams behave. Before this workflow exists, "the component doesn't match Figma" is a claim, someone has to notice it, someone has to believe it, and then someone has to relitigate whose version is right, usually in a meeting, usually from memory. After this workflow exists, it's a diff. The rendered story sits next to its prior baseline (and implicitly, next to whatever the design file says it should look like), and the artifact itself contains the exact pixels that changed.

That collapses the argument into two branches, and only two:
The code is wrong, the component drifted from what was designed/approved. Someone denies the change in UI Tests, or requests changes in UI Review, and a developer fixes the component.
The file is wrong, the design evolved (or was always aspirational) and the shipped version is actually the correct, current truth. Someone accepts the change, and, this is the step teams skip, the Figma file gets updated to match, closing the loop instead of leaving a permanently stale reference.

Nobody needs to remember which one happened three sprints ago, because the diff and the accept/deny decision are attached to a commit, forever. That's the load bearing idea in this lesson: the tool doesn't resolve the disagreement, but it forces the disagreement to be resolved as a discrete, attributable act instead of left to rot as ambient uncertainty about "does the app actually look like the Figma anymore."

The workflow (copy this).

A concrete design token change, walked end to end, because this is the canonical case where parity review earns its keep.

1. The change. A designer decides color.border.default should go from to, a small, "invisible" contrast tweak.

2. Push and let Chromatic build. Every story that consumes that token, directly or through a component that consumes it, gets a new snapshot.

3. Read the blast radius off the diff list, not off memory. Chromatic's changed story list for this build is the actual set of affected components, Button, Card, Input, Modal, Table, and eleven others that all use that border token. This is where the design conversation gets interesting: some of those are the whole point of the change (Button, Card, every bordered surface should get the subtler border). Others are probably collateral damage, a one off component that was styled with that token by accident, or a component where the subtler border now fails a contrast requirement it was riding right at the edge of before.

4. Separate intended cascade from collateral damage. This is a judgment call, and it's exactly the call a designer is positioned to make and an engineer usually isn't:
Intended: Button, Card, Input, Modal, Tooltip, yes, all borders should shift together, that's the whole point of a shared token.
Collateral: a legacy DataGridCell that hardcoded a check against the old hex value in a conditional  for some unrelated state logic, the visual diff here isn't "the design changed," it's "a latent bug got exposed."

5. Narrate it in the review, not just accept/deny it. A UI Review comment that says "these 14 are the token cascade, expected, approving. DataGridCell looks like it broke on the color check, flagging as change requested, not a design issue" is the entire value of this lesson in one sentence. It's the designer doing triage with the evidence in front of them, not relitigating from a screenshot a week later.

6. Accept the intended baselines, deny nothing on this token itself, file a follow up on DataGridCell. The design file and the shipped UI are now provably in sync for this change, and there's a paper trail for the one place they aren't yet.

Produce the artifact.

Story coverage is the ceiling on how good this review can ever be, Chromatic can only diff states you actually snapshot, so if you never wrote a story for a state, drift in that state is invisible to design review no matter how disciplined your process is. Treat this list as a design requirement, not a QA nice to have:

Pair that with dark theme and viewport coverage using modes (see L08 for the full mechanics), because a token or contrast regression that only shows up in dark mode or at a narrow viewport is exactly the kind of thing a Figma only review process never catches:

A design review against Default alone tells a designer almost nothing about parity. A design review against Default, Loading, Empty, ErrorState, LongLabel, Internationalized, OverflowContainer, each in light and dark, is a review that can actually catch the things that quietly rot: a loading spinner that doesn't recolor for dark theme, an error border that vanishes at low contrast, a long label that clips instead of wrapping.

Pitfalls.
Treating UI Review as an FYI. If nobody is an assigned reviewer and nothing blocks merge on approval, you have a notification, not a review, the PR merges whether the designer looked or not, and "design/code parity" becomes a slogan with no enforcement behind it.
Skipping straight to UI Review without stable UI Tests. Chromatic's own guidance is to bring designers in once baselines are approved and UI Tests are green, otherwise a designer is stuck wading through accidental noise (a shared mixin shift, a font loading flake) mixed in with the intentional change they're actually there to judge.
Confusing "accepted" with "correct." Accepting a snapshot as the new baseline means "this is what we're now comparing future builds to." It does not mean a design judgment was made, someone could accept a regression by clicking through too fast. The checklist and reviewer approval requirement in UI Review exist specifically to put a human judgment in that step; accept/deny alone (the UI Tests mechanism) doesn't carry that weight.
Under snapshotting states designers actually care about. Empty states, loading states, long string overflow, RTL/i18n, and dark theme are exactly the states most likely to be missing from story files, and exactly the states most likely to visibly break. A parity review that only ever sees the happy path story isn't reviewing much.
Using deny for stylistic nitpicks. Reserve deny (and change requested items) for genuine regressions. If every minor preference gets flagged as a blocking change, the signal degrades and the whole team starts rubber stamping through review fatigue, which defeats the point of gating merge on it in the first place.
Renaming a mode and losing history. Modes get independent baselines keyed on the mode name, rename to and you've silently created a brand new, baseline less mode. A designer reviewing that build will see everything under the new mode name flagged as a fresh "change," which is noise, not signal.
Believing the tool adjudicates taste. It doesn't, and the next section says this plainly.

Terms used.
Snapshot, a pixel perfect capture of one story, in one browser, at one viewport, in one mode.
Baseline, the last snapshot for a given story/mode that a human accepted; the thing new snapshots are diffed against.
UI Tests, Chromatic's automated regression workflow: catches unintentional visual, interaction, and accessibility differences against baseline.
UI Review, Chromatic's human collaboration workflow: diffs the PR branch's latest commit against the merge base, uses assigned reviewers and a change request checklist, and requires all assigned reviewers to approve.
Merge base, the shared git ancestor of a PR branch and its target branch; what UI Review diffs against.
Mode, a named combination of Storybook globals (theme, viewport, locale, etc.) that a story is snapshotted under, each with its own independent baseline.
Change request checklist, the mechanism inside UI Review for tracking specific flagged stories as needing changes before approval.

Going deeper.
The aesthetic judgment itself, spacing scales, type systems, color semantics, component API shape, lives in design systems, not in Chromatic. Chromatic tells you what moved; design systems thinking tells you what should be true.
Visual craft judgment, the "does this actually look good" layer that a pixel diff can't evaluate, belongs in ui visual design.
The feel of the interaction itself (not just its static appearance) is covered in interface craft.
Accessibility review is a related but distinct axis: UI Tests can surface axe core violations as part of a build, but a11y quality, is this actually usable with a screen reader, is the focus order sane, is not something a pixel diff evaluates. See accessibility for that whole discipline in its own right.

Check yourself.
What does Chromatic actually publish, and why does that matter more than "a screenshot" or "a Figma frame"?
Name the three concrete mechanisms that make UI Review a merge gate rather than a notification.
A render and a design file disagree. What are the only two resolutions, and why does the diff matter for both of them?
Why is story coverage a design concern and not just a testing hygiene concern? Give three states that, if unsnapshotted, would hide real drift from a designer.
Walk through a token change end to end: what do you look at first, and how do you tell "intended cascade" from "collateral damage"?
What's the actual difference between "Chromatic passed" and "this matches the design"?
Name two review hygiene habits that keep a designer's signal from degrading into rubber stamping.

TL;DR.

Chromatic publishes the real, built, interactive component, not a picture of it, so design review happens against the thing that will actually ship. UI Review turns that into an enforceable gate: assigned reviewers, a change request checklist, and required approval before merge, the difference between a designer being inside the merge path and merely being cc'd on it. When the render and the design file disagree, the diff forces a decision, change the code or change the file, instead of leaving drift as ambient uncertainty. That review is only as good as your story coverage, so empty/error/loading/overflow/long string/i18n/dark theme states are a design requirement, not a testing afterthought. And the honest limit stands no matter how well you run this: Chromatic tells you the render moved, never that the design was wrong. Parity is a conversation the tool hosts and structures, it is not a check the tool performs for you.


Part 14. Governing Visual Qa.

Governing visual QA across a team and product.
Own the policy, what blocks, who accepts, what the budget buys, and where not to use visual regression at all.

Tier: architect Lesson handle: governing visual qa

Intuition.

Every lesson before this one taught you how to operate a piece of the machine: baseline a story, read a diff, wire a gate, cut a TurboSnap bill, kill a flaky animation, tame a mode matrix, catch design drift. Those are all mechanic skills. This lesson is about being the person who decides how the machine is allowed to run.

Think of a visual regression setup like a building's fire code. Individually, sprinklers, exit signs, and alarm tests are simple devices anyone can install. But someone has to decide: which violations shut the building down today versus get a 30 day notice, who is allowed to sign off that a fix is adequate, what the inspection budget buys this year, and what happens when a tenant disputes a citation. Nobody argues with the sprinkler. People argue with the policy, and if there is no written policy, they argue with whoever happens to be standing there, which is exhausting and unfair to that person.

The architect tier job is to write that policy down, allocate the budget across the resources that are actually scarce, notice when a healthy practice has quietly degraded into theater, and know when to simply say "not here."

What's actually happening.

Chromatic (and any visual regression tool) sits inside a larger governance surface: your CI system enforces branch protection, your Storybook config determines what's even snapshotted, your team's calendar determines who's available to review a diff at 4:58pm on a Friday. None of that is visible in a single CLI flag. It becomes visible only when you write it down as policy and put it where new hires and disputing engineers can find it.

Three failure modes show up in teams that skip this step:
Silent tribal knowledge. Only one senior engineer knows that main runs with and that PR checks are advisory, not required. New hires don't learn this until they've already been burned by a false sense of security.
Under budgeting attention. Teams track the Chromatic invoice (money) and sometimes the CI minutes (wall clock), but never write down how many diffs per week is a reasonable ask of a reviewer's judgment. The result is either reviewer burnout or reviewer numbness, and numbness is how real regressions get through.
No off ramp. Nobody wrote down that visual regression is inappropriate for the canvas based chart playground, so it gets bolted on anyway, generates constant noise, and gives the whole tool a bad name internally, "Chromatic is always red, we ignore it", which poisons trust in the parts of the suite where it's actually earning its keep.

Governing visual QA well means treating all three of these as first class engineering deliverables: a policy document, a budget with three line items, and an explicit scope boundary.

The workflow (copy this).

Step 1, Write the actual policy document.

This is not a suggestion to "have a conversation about it." Write a markdown file, check it into the repo (e.g. ), and treat it as source of truth that PRs can cite. At minimum it must answer:
What blocks merge vs. what is advisory. Chromatic posts multiple checks, Storybook Publish, UI Tests, and (if enabled) UI Review. Decide, explicitly, which of these branch protection actually requires. A common shape: UI Tests required (nothing merges with a pending/denied visual diff), UI Review advisory during a ramp up period and required once the team trusts the workflow.
Who is permitted to accept a baseline. Not "anyone with CI access" by default, that's how rubber stamping starts. Name the role: the PR author may accept diffs that are clearly and only their own intentional change; anything ambiguous requires the component's design or engineering owner.
What runs on main, and whether is on. This is the fact new engineers most need told to them directly, because it inverts the mental model. If main auto accepts, then merging a PR is the acceptance, there is no second look after merge, so all the real scrutiny has to happen in the PR ("UI Review" or manual accept), not after. If main does NOT auto accept, someone has to know they'll walk into an unreviewed backlog of diffs on main and who owns clearing it.
The escalation path for a disputed denial. Someone will eventually deny a diff the author is certain is correct (or vice versa). Write down who breaks the tie, a design lead, a rotating "visual QA owner," whatever fits your org, before the first argument happens, not during it.

A minimal real version of this document:

Step 2, Allocate the snapshot budget across three resources, not one.

Most teams write down a dollar figure and stop. That's one third of the budget. The three resources are:

Money and wall clock get budgeted because they show up on a dashboard somewhere, a bill, a CI timer. Reviewer attention doesn't show up on any dashboard, so it's the one teams forget, and it's the one whose overspend is most dangerous: an exhausted invoice just costs money, but an exhausted reviewer approves a real regression.

Budget it explicitly. A workable exercise: count how many stories exist, multiply by average active modes (from L08), and ask "if every one of these changed today, could our reviewers actually look at each diff for the 10 20 seconds it takes to catch a subtle regression, in the time we have before this needs to merge?" If the honest answer is no, the fix is not "review faster", it's Step 4: shrink the number of diffs a human ever has to see.

The snapshot budget has three line items, most policies only track the first two.

Step 3, Place visual regression correctly in the overall test suite.

Visual regression is not the whole quality strategy, and claiming it is erodes trust in the whole suite. State the boundary in the policy document too:
Unit tests own pure logic and pure function correctness, no rendering involved.
Component tests (interaction/play function level) own "does clicking this button call this handler, does this input update this state", behavior, not pixels.
Integration and end to end tests own "does the real flow across real pages work", see./integration e2e testing/ index.md for where that boundary sits and how it composes with component level checks.
Visual regression owns exactly one thing none of the above can: "did the rendered pixels change in a way nobody intended," across the mode matrix you've decided matters (L08), and "did we build what design actually approved" (L09).

Your overall test strategy, how these layers compose, what "done" means for a feature, how much of each layer is proportionate to risk, belongs in./testing strategy/ index.md, not restated here. Don't let a visual QA policy quietly become the whole testing policy; link out instead of duplicating.

Step 4, Name the rubber stamping failure mode, and fix it structurally.
Common misconception: "Our reviewers just need to be more careful" is not a fix for rubber stamping. It's a wish, and wishes don't survive a Friday afternoon backlog of 40 diffs.

Rubber stamping is what happens when the number of diffs presented to a human exceeds what a human can meaningfully evaluate, and the human's only available move is to click Accept on all of them to unblock their own PR. It is not a character flaw. It is the predictable output of a system that asks for more attention than it has budgeted (Step 2). The fix is never "ask people to try harder", that's treating a system problem as a discipline problem, and it never sticks. The fixes are structural, and you've already learned all three:
Shrink the mode matrix (L08). If a story runs in 8 modes, a single unintentional CSS change produces 8 diffs that all say the same thing. Collapse redundant modes so one real change produces roughly one diff, not eight copies of it.
Eliminate flake (L07). Every flaky story that "sometimes diffs for no reason" trains reviewers that diffs are noise, and that training generalizes, they get faster at dismissing the real ones too. A flake free suite is what makes every diff worth actually looking at.
Delete gratuitous near duplicate stories. Not every prop permutation needs its own story if two stories would produce visually identical output. Fewer, more intentional stories means fewer diffs competing for the same reviewer minutes, and each surviving diff carries more signal.

The throughline: rubber stamping is a symptom that your snapshot budget (Step 2) is over its reviewer attention line item. Don't patch the symptom with a policy memo asking for vigilance, patch the budget.

Step 5, Onboard a new repo end to end, in this order.

When a new repo adopts Chromatic, sequence matters, doing these out of order produces a noisy, untrustworthy setup that then requires a redo. Here's the order and why each step depends on the one before it:
Publish. Get a green Storybook build into Chromatic first, with no gating and no expectations. You need to see that stories render before you can judge anything about them.
Establish and approve baselines. Every story needs one accepted snapshot before "did anything change" is a meaningful question. Doing this before wiring the gate means the team isn't asked to review a gate that's still 100% new story noise.
Wire the gate. Only once baselines exist does "UI Tests" as a required check mean anything, before this, every build would show every story as a firstcapture and the check would be meaningless noise, teaching people to ignore it (see Step 4).
Enable TurboSnap (L06). Do this after the gate is stable, not before, TurboSnap changes which stories get captured based on the dependency graph, and you want to be confident the baseline set is trustworthy before you start trusting a diffing shortcut on top of it.
Add modes (L08). Modes multiply snapshot count. Add them only once the budget (Step 2) and TurboSnap savings are both understood, so you can predict the cost of each mode you turn on instead of discovering it on next month's invoice.
Adopt UI Review (L04) last. Chromatic's own guidance is to bring in the human collaboration layer only "once baselines have been approved and UI Tests are green", asking reviewers to approve intentional design changes on top of a still noisy, still failing automated gate just relocates the rubber stamping problem earlier in the pipeline.

Each step assumes the trust built by the one before it, reordering produces noise instead of signal.

Produce the artifact.

Ship two artifacts, not one:

1. The policy document (Step 1's markdown file), checked into the repo, linked from the PR template or CONTRIBUTING guide so it's discoverable without tribal knowledge.

2. A repo local runbook for onboarding, ownership handoff, and currency, e.g.:

Ownership handoff is not "share the credentials." It's the checklist above, verified by having the incoming maintainer actually walk through each item once while the outgoing owner watches.

Pitfalls.
Writing the policy in someone's head instead of in the repo. If the answer to "does main auto accept?" lives in one engineer's memory, it isn't policy, it's a single point of failure.
Budgeting money and CI time but never reviewer attention. This is the direct cause of rubber stamping (Step 4) and it's the single most common gap in real teams' setups.
Trying to fix rubber stamping with a memo. "Please review more carefully" does not survive contact with a 40 diff Friday backlog. Fix the structural cause: mode matrix size, flake, duplicate stories.
Turning on UI Review before UI Tests is green and baselines are trusted. This just moves the noise into a human facing review queue earlier, and burns trust in the tool before it's had a chance to prove itself.
Claiming visual regression owns the whole test strategy. It owns pixel level unintentional change and design/code parity, nothing about business logic, nothing about full user flows. Over claiming here makes the eventual gaps (a logic bug visual regression was never going to catch) look like a tool failure instead of a scope failure.
Applying visual regression to surfaces where it doesn't fit and calling it a retreat to skip it. Highly dynamic canvas/video/data driven surfaces will produce diffs on every run regardless of intent, the pixels are supposed to differ frame to frame. Fast churning prototypes will burn through baselines faster than anyone can review them. In both cases the snapshot cost genuinely exceeds the regression risk it buys you. Writing "we deliberately do not run Chromatic against the live chart canvas, because its pixels are expected to differ every render" in the policy document is a scoping decision, not a gap in rigor.
Trusting a config that "worked last year." Storybook and Chromatic both ship real changes on a real cadence, the ESM only cutover in Storybook 10.0 and its Node 20.19+/22.12+ floor is a concrete example of a change that will break an untouched config the next time infrastructure moves, not because anyone edited it wrong, but because the ground under it moved. Build the habit of checking current docs, not just checking that CI is currently green.
Letting the escalation path be "whoever's online." A disputed denial needs a named owner or rotation, decided before the dispute, or it becomes a political argument instead of a two minute lookup.

Terms used.
Policy document, the written, checked in source of truth for what blocks merge, who can accept, what runs on main, and how disputes resolve. Not tribal knowledge.
Auto accept changes, a Chromatic mode (typically applied on main) where new snapshots become the baseline automatically, with no human accept step. Inverts where scrutiny has to happen: if main auto accepts, the PR review is the only review that ever occurs.
Reviewer attention, the third, most often forgotten line item in a snapshot budget: the finite amount of meaningful human judgment available to look at diffs, distinct from money (snapshot cost) and wall clock (CI time).
Rubber stamping, the failure mode where diff volume exceeds reviewable attention, so humans approve without truly evaluating. A systems problem with structural fixes (shrink modes, kill flake, cut duplicate stories), not a discipline problem.
Ownership handoff, the explicit checklist and documentation a new maintainer needs to operate a repo's visual QA setup unaided, verified by walkthrough, not just credential sharing.
Scope boundary, the explicit statement of what visual regression owns (pixel level unintentional change, design/code parity) versus what belongs to other test layers, so the tool isn't blamed for gaps it was never meant to cover.

Going deeper.
L08, modes, themes, viewports, locales, the mode matrix you shrink to fix rubber stamping and to make the snapshot budget predictable.
L07, killing flake at the story level, the structural fix that keeps every diff worth a reviewer's trust.
L06, TurboSnap and the snapshot budget, the money/wall clock side of the budget this lesson adds reviewer attention to.
L04, UI Tests vs UI Review, the two workflows the policy document has to say who owns and when to turn on.
L09, Chromatic as design/code parity, the other half of what visual regression owns, alongside regression catching./testing strategy/ index.md, where visual regression's scope boundary connects to the overall test pyramid./integration e2e testing/ index.md, the layer that owns full flow correctness, which visual regression does not attempt./testing in ci/ index.md, general CI gating patterns this policy's gate wiring builds on./quality assurance/ index.md, the broader QA process this policy document should sit inside of.

Check yourself.
What's the difference between a check being "advisory" and "required" on a PR, and where should that distinction be written down?
If main runs with, when does real scrutiny of a visual change actually have to happen, before or after merge? Why does that matter for how you design the PR time review?
Name the three resources in a snapshot budget. Which one is most often left out, and what's the concrete failure that results from leaving it out?
What is rubber stamping, and why doesn't "ask reviewers to be more careful" fix it? Name the three structural fixes instead.
Put these in the correct onboarding order and explain one dependency between adjacent steps: enable TurboSnap, wire the gate, adopt UI Review, publish, add modes, establish baselines.
Give an example of a surface where you'd deliberately choose not to run visual regression, and explain why that's a scoping decision rather than a gap in rigor.
What does visual regression own that unit, component, and e2e tests cannot catch, and what does it not own that those layers do?
What must a new maintainer be able to do unaided, and what documents must exist in the repo for that to be possible?
Why is "the config worked last year" not sufficient grounds for trusting it today, using Storybook 10's ESM only change as the concrete example?

TL;DR.

Governing visual QA means writing an actual policy (what blocks, who accepts, what runs on main, how disputes escalate), budgeting three resources explicitly, money, wall clock, and the one teams forget, reviewer attention, and fixing rubber stamping structurally (shrink modes, kill flake, cut duplicate stories) rather than by asking people to try harder. Visual regression owns pixel level unintentional change and design/code parity, not the whole test strategy, say so and defer to the test strategy and e2e guides rather than over claiming. Onboard new repos in order (publish, baseline, gate, TurboSnap, modes, UI Review) because each step's trust depends on the last. Document ownership so a new maintainer can operate unaided, know when not to use visual regression at all, and keep the habit of re checking current docs rather than trusting a config that merely hasn't broken yet.


Part 15. Debug.

Debugging Playbook: Chromatic.

This is the reference you reach for when a Chromatic build is red, a snapshot won't stabilize, TurboSnap is behaving strangely, or a diff makes no sense. It assumes you already know the mental model from L01 through L03, this file is about what to do when that model and reality disagree.

The organizing idea: almost every Chromatic "bug" is actually a bug in one of three other places, Storybook's render, your CI environment, or your own mental model of what a baseline is, showing up at Chromatic. Debugging Chromatic well means resisting the urge to treat the diff viewer as the crime scene. It's usually just where the body was found.

Failure Taxonomy.

Sort every Chromatic complaint into one of these five buckets before you touch anything. The bucket determines the whole rest of your investigation, so get this right first.

1. Rendering failures. The story never produces a usable pixel at all, a blank canvas, an error boundary, an infinite spinner, a component that throws during render. These show up as a failed or errored snapshot, not a diff. The bug is in Storybook or your component code, and Chromatic is just the messenger. Confusingly, these sometimes also show a pixel diff against the last good baseline, which tempts you to treat them as a visual regression instead of a crash.

2. True visual regressions. The component genuinely renders differently than the accepted baseline, and the difference reflects a real code or style change, a CSS rule that leaked scope, a shifted layout, a font that didn't load, a color token that changed. This is the case the whole tool exists for. The fix is in your code, not in Chromatic.

3. Flake, non deterministic rendering. The same commit, same story, same environment produces different pixels on different runs. Root causes cluster around: unseeded animation/transition timing, or date/time dependent content, font loading races, network dependent images, and third party widgets (maps, charts, video players) that render asynchronously. Flake is the single most time expensive category because it defeats the normal "look at the diff, understand the diff" workflow, the diff is real, but it doesn't mean what a real regression means. See L07 for the fixes; this file is about recognizing flake versus a true regression, which is the harder skill.

4. Baseline/branch confusion. Baselines are tracked per branch and reconciled through Git ancestry, and each mode gets independent baselines keyed on mode name alone. A large share of "why is Chromatic comparing against the wrong thing" reports are not bugs, they're a misunderstanding of which baseline a given build is being diffed against, especially after a rebase, a squash merge, or a mode rename. A renamed mode orphans its old baseline and silently starts a new one, which reads exactly like "all snapshots in this mode are suddenly failing" until you know to look for it.

5. Infrastructure and scoping failures. The build fails, times out, publishes the wrong Storybook, or snapshots the wrong set of stories, none of which has anything to do with what your components look like. Causes: a stale or missing CHROMATIC PROJECT TOKEN, a broken step upstream of Chromatic entirely, TurboSnap tracing the wrong dependency graph (see the TurboSnap section in bisection below), or a CI cache serving a stale node modules/Storybook build. Also in this bucket: UI Tests vs. UI Review confusion, a team expects a merge base diff (UI Review) but is looking at a baseline diff (UI Tests), or vice versa. If you haven't internalized the distinction, re read L04 before debugging further, because half of what looks like "Chromatic is confused" is actually "I'm looking at the wrong workflow's output."

The taxonomy matters because the fix lives in a different place for each bucket: bucket 1 and 2 are code bugs, bucket 3 is a test authoring problem, bucket 4 is a mental model problem, bucket 5 is a CI/config problem. Spending an hour reading pixel diffs for a bucket 5 problem is the single most common way to waste a debugging session on this tool.

The Triage Sequence.

Work this in order. Don't skip ahead to "read the diff" until you've ruled out the cheaper checks, a five second glance at build status catches a large fraction of reported issues before you ever open the diff viewer.
Did the build itself succeed? Check for a failed build (not just a failed check) before looking at any snapshot. A failed step, a missing project token, or a Chromatic infrastructure error produces no useful snapshots at all, everything downstream is noise until this is green.
Is this UI Tests or UI Review? Confirm which status check you're looking at. UI Tests compares against the accepted baseline (regression detection); UI Review compares the latest commit against the merge base (intentional change review). They will legitimately show different diffs for the same commit. If a teammate says "Chromatic is showing me something weird," the first question is which of the two they're looking at.
Is it one story or many? One story failing points at that component or its story file. A whole swath of unrelated stories failing at once points at something global: a preview.js decorator, a theme provider, a global CSS change, a font file, or, if it's isolated to one mode across many stories, a modes.ts config change. Global failures are diagnosed top down (check what changed in shared config); single story failures are diagnosed bottom up (check what changed in that component or story).
Is it new, or has it always been failing? Check whether the story has a prior accepted baseline at all. A story failing on its very first build isn't a regression, there is nothing to regress against yet (L02). This sounds obvious but is a frequent false alarm on new components or newly added modes, where "no baseline yet" reads identically to "regression" in a quick glance at a red check.
Re run before you dig in, but treat the re run result as data, not a fix. If the same commit produces a different result on a second run, you've just confirmed flake (bucket 3) and should stop looking for a code regression. If it reproduces identically, move to localization.
Only now, open the diff viewer. Look at the actual pixel diff. Is the shape of the change consistent with a real code change in this PR (bucket 2), or does it look like noise, anti aliasing shimmer, a shifted timestamp, a different random seed, a spinner caught mid frame (bucket 3)?

Localization and Bisection.

Once you know that something is wrong, you need to find where. Chromatic gives you two axes to bisect on: the commit axis and the story/mode axis.

Bisecting on commits. Because baselines are tracked per branch through Git ancestry, you can walk backward through the commit history of a branch and re run Chromatic (or inspect prior builds) to find the exact commit where a story's snapshot first changed. This is standard style reasoning applied to a visual property instead of a boolean test result. It is the most reliable way to answer "did I do this, or was it already broken", far more reliable than reading a diff and guessing which line of a CSS file is responsible.

Bisecting on scope with. When you suspect a specific story or a narrow set of stories, use to restrict a debug run to just those, which shortens your feedback loop dramatically versus waiting on a full snapshot run every time.

Bisecting on mode. If a failure is confined to one mode (say, but not ), the bug is almost certainly in whatever the mode toggles, a theme decorator, a CSS variable, a viewport dependent layout rule, not in the component's baseline markup. Check and the decorator that reads the corresponding global before assuming the component itself is broken. Remember modes stack across project/component/story level, so the effective mode config for a failing story might be a merge of settings from multiple files, read all of them, not just the nearest one.

Bisecting TurboSnap scope problems. If stories you expect to be captured are instead being silently copied from baseline (or vice versa, stories you didn't touch are being recaptured), the dependency graph TurboSnap built doesn't match your mental model of what changed. Concretely:
Check whether preview.js imports something broad (a barrel file, a global theme import), TurboSnap treats any file imported by preview.js as affecting every story, which over invalidates and defeats the whole optimization (L06 covers the budget mechanics; this is the debugging angle on the same fact).
Check whether package.json changed without a matching, in sync lockfile, this forces a full rebuild, which looks like "TurboSnap stopped working" but is actually TurboSnap correctly falling back.
Use to explicitly exclude files you know are irrelevant to visual output (config, docs, test only utilities) if they're incorrectly pulling stories into the traced set.
Use to declare assets that affect rendering but aren't part of the bundler graph, if changes to those files aren't triggering recaptures when they should.
on the CLI surfaces more of what TurboSnap decided and why, reach for it before guessing.

Bisecting with. When you're not sure what a given CLI invocation and config combination will actually snapshot, lets you see the plan without spending a real build against your snapshot quota, cheaper than finding out by burning billed snapshots on a misconfigured run.

The Hard Bugs.

These are the categories that eat a day if you don't recognize them early. Each one masquerades as something simpler.

"It only fails in CI." The classic. Chromatic renders in cloud browsers, so any local only source of visual truth, a system font substitution, a locally cached web font, a locale/timezone difference, a different color profile, will produce a consistent local render and an inconsistent CI one. This is not a Chromatic bug; it's an environment parity bug that Chromatic is uniquely positioned to expose, because it's the first thing in your pipeline that actually looks at pixels. Don't spend time distrusting Chromatic here, spend time finding the environment divergence.

Flake that only shows up at scale. A story with an animation, a third party widget, or async data can pass ten builds in a row and then fail once, weeks later, with no code change at all. This is bucket 3 flake with a long feedback loop, which makes it especially expensive: by the time it recurs, you've forgotten the context from the last time it happened. The fix belongs in L07 (freezing dynamic content, disabling animation, mocking time/network), and SteadySnap is a Chromatic side mitigation aimed at exactly this category, but treat any specific claim about how SteadySnap is configured as unverified until you've checked current docs; don't guess at flags for it.

Baseline drift across a rename or restructure. Renaming a component, a story, or, especially, a mode does not carry the baseline forward. Modes are keyed on mode name alone, so renamed to starts a fresh, empty baseline history, and every story under it will read as "changed" even though nothing about the rendered output moved. This is one of the more expensive hard bugs because the diff viewer shows you a real, legitimate looking pixel diff (old baseline had content, new "baseline" is the first capture) and nothing in the UI screams "this is a rename artifact, not a regression", you have to already know the mode keying rule to recognize the pattern.

The merge base moved out from under a long lived PR review. Because UI Review diffs the latest commit against the merge base of the PR branch and its target, a PR that sits open for a long time while main advances can show UI Review diffs that include changes that landed on main, not just changes made in the PR. Reviewers report "I didn't touch that component, why is it in my review", the honest answer is usually "someone else's change reached the merge base and Chromatic is including it," which is confusing right up until you remember what UI Review actually diffs against. (The precise mechanics of baseline propagation across merge/squash/rebase aren't fully documented, if this is the actual root cause of a specific confusing case, verify against current Chromatic docs rather than assuming a specific propagation rule.)

A dependency graph blind spot in TurboSnap. The nastiest version of the TurboSnap bisection problem above: a story silently stops getting fresh snapshots because the file that actually affects its render isn't reachable in the bundler's dependency graph the way you'd expect, a dynamic import, a runtime only asset reference, a CSS file loaded outside the normal import chain. The story looks "fine" (no diff, no failure) because it's being copied from baseline, but that's exactly the danger: a real visual regression can go unnoticed because TurboSnap decided, incorrectly, that the story wasn't affected. This is the one hard bug where the failure mode is silence rather than noise, which is why it eats a day, nothing is red, so nothing prompts you to look.

False Trails.

Things that look like the cause but usually aren't. Cross these off quickly rather than pulling the thread.
"The diff viewer's alignment is off." Before concluding the visual comparison itself is broken, check whether the story is actually rendering at a different size or scroll position than the baseline (a viewport/mode mismatch), which produces a diff that looks like a rendering bug but is a config mismatch.
"Chromatic is randomly flagging things that didn't change." Re check whether the story reads from, or any uncontrolled external state before assuming Chromatic's diffing algorithm is unreliable. It almost always is not; the story is.
"It works on my machine's Storybook, so the component is fine." Local Storybook and Chromatic's cloud browser render are not the same environment. Passing locally rules out nothing about fonts, locale, timezone, or network dependent assets.
"The addon must be misconfigured." Before assuming a Chromatic side or Storybook addon side misconfiguration, check the boring things first: is CHROMATIC PROJECT TOKEN actually set in this specific CI context (not just present in the repo secrets list, but reaching the job); is the build script that ran actually the one you think ran (, or a pre built dir via ); did the story you're debugging even get included by / filters from an earlier debugging pass that never got removed.
"TurboSnap must be broken" (when a full rebuild happens). A full rebuild is the correct, documented behavior in several cases, package.json changing without a synced lockfile, Storybook config changes, a preview.js imported file changing, static folder changes, an named file changing, an infra upgrade, or a new browser being added. Seeing more snapshots captured than expected is TurboSnap working as designed, not TurboSnap failing.
"The whole file must be haunted." When one story out of many in a file fails, resist rewriting the whole story file. The scope of the failure (one story vs. many) already told you the likely blast radius in the triage sequence above, don't discard that signal.

When to Stop Debugging.

Chromatic debugging has a real stopping condition, unlike some categories of bug where "keep looking" is always technically correct. Stop and change tactics when:
You've confirmed flake, and you're still trying to explain the pixel diff as a code regression. Once re running the identical commit produces a different result, further staring at that particular diff is wasted effort, the fix is in L07 (freeze the dynamic content, mock the network, disable the animation), not in explaining this specific diff.
You've confirmed the build itself failed and you're still reading pixel diffs. Fix the build first. Nothing about component appearance is diagnosable from a build that never produced a snapshot.
You're arguing about whether a diff is "real" without knowing which workflow (UI Tests vs. UI Review) produced it. Stop and establish that fact before continuing the argument, it changes what "real" even means for that diff.
You've spent real time debugging TurboSnap scope and could instead just force a full rebuild to get ground truth. (or removing for one run) gives you an unambiguous baseline for comparison. Trading a slower single run for certainty is usually the right call once you've spent more than a few minutes reasoning about the dependency graph in the abstract.
The disagreement is about design intent, not correctness. If the pixels are accurately reflecting a real, deliberate code change, and the question is "should we accept this," that is not a debugging question anymore, it's a design/product decision that belongs in UI Review with reviewers assigned, not in further technical investigation. Move it there rather than continuing to dig for a technical explanation that doesn't exist. See L09.
You've hit the edges of what's actually documented. Some behaviors here, SteadySnap's exact configuration, precise baseline propagation across merge/squash/rebase, the full addon consolidation history past Storybook 10.0, aren't nailed down in what's verifiable right now. If your investigation depends on one of these specifics, say so explicitly and go check current docs rather than debugging further against an assumption.

See Also.
L04, UI Tests vs. UI Review, the distinction that resolves a large share of "Chromatic is confused" reports.
L06, TurboSnap and the snapshot budget, the mechanics behind the TurboSnap bisection steps above.
L07, Killing flake at the story level, the fixes for everything filed under bucket 3.
L08, Modes, themes, viewports, locales, background on mode keying and stacking, relevant to the baseline drift hard bug.
concepts.md and dictionary.md, term level definitions if any vocabulary here (baseline, merge base, TurboSnap trace) is unfamiliar./testing strategy/ index.md, where visual regression testing fits among the other layers of a test strategy./testing in ci/ index.md, for CI environment parity debugging (the "it only fails in CI" hard bug above is a special case of a general CI problem)./github actions/ index.md, if the infrastructure failure you're chasing is in the CI job itself rather than in Chromatic or Storybook./frontend architecture tradeoffs/ index.md, for the broader tradeoffs around global decorators and barrel imports that show up repeatedly in the TurboSnap over invalidation trail above.


Part 16. Tools.

Instrument Panel: The Chromatic/Storybook Toolchain.

This is the reach for it reference. Not a tutorial, a panel of dials you glance at mid flight. If you're
new to why any of this exists, start at the gap assertions can't see.
Come back here once you're actually configuring things.

Toolbox at a glance.

The core tools, covered deeply.

Chromatic CLI.

The CLI is the whole pipeline in one invocation: build Storybook, publish it, snapshot every story in
real cloud browsers, diff against baselines, report back. is the
minimum viable call; everything else is flags layered on top (, for pre built
uploads, for scoping a run,
/ for snapshotting off an E2E run instead of Storybook itself).

Power move: treat the CLI as two different tools wearing one binary. On main, run it with, nobody's reviewing a diff against a branch that's already merged, so every
snapshot on main just becomes the new baseline automatically. On feature branches, run it without that
flag and with, so the build never fails CI just because pixels changed, it
fails only on infrastructure problems. The accept/deny decision moves to a human, in UI Review, where it
belongs.

Blind spot: is not "ignore visual regressions." It's "don't let unreviewed
changes block merge." If nothing downstream (branch protection on UI Tests, a human checking UI Review)
ever forces the accept/deny decision, that flag quietly turns Chromatic into a very expensive screenshot
archive that nobody looks at. The flag is only safe in the presence of a review habit, not a substitute
for one.

TurboSnap.

TurboSnap reads two things, git history and the bundler's (Webpack or Vite) dependency graph, to figure
out which story files a given commit could possibly have touched, snapshots only those, and copies
baseline snapshots for everything else. Copies bill at 0.2 snapshots versus 1 for a real capture, and the
docs put realistic savings around 80% on large Storybooks. It's turned on with (or
onlyChanged in config).

It falls back to a full rebuild, silently, no error, just more billed snapshots than you expected, when:
package.json changes without a matching lockfile, Storybook config changes, anything imported by
preview.js changes, the static folder's contents change, a file named in changes,
is passed, infra gets upgraded, or a new browser gets added.

Power move: audit preview.js/preview.ts for what it imports, specifically barrel file decorator
imports ( where that barrel re exports twenty things).
TurboSnap treats "imported by preview.js" as global blast radius, if your global decorator file re exports
half your design system, touching any piece of that half invalidates every story, and you've silently
turned TurboSnap off for the change that mattered.

Blind spot: TurboSnap's fallback triggers are not visible in a Chromatic dashboard as "TurboSnap
disabled this run" in a way most teams notice, a lockfile drift or a preview.js change reads as "build
was a little slower today," not "we just paid for and waited on a full rebuild." If your snapshot bill or
CI time randomly spikes, check the lockfile and preview.js diff before assuming Chromatic is the
problem.

Modes.

Modes let a single story get snapshotted under multiple global configurations, dark/light, mobile/desktop,
locale, without hand authoring a duplicate story per combination. They're built on Storybook globals plus
decorators that read those globals, defined conventionally in:

and applied via at project, component, or story level, these merge/stack rather than override, so a project level mode set plus a story level addition means the
story gets both.

Power move: put your baseline mode matrix at the project level in preview.ts (theme no viewport, say)
and reserve component/story level modes for the genuinely unusual case, an RTL only component, a
component that only renders on mobile. This keeps the matrix legible: one place to look for "what
combinations do we test," with narrow, explainable exceptions layered on top instead of forty stories each
defining their own bespoke mode list.

Blind spot: each mode is keyed on its name alone, and each name carries its own independent baseline
and approval history. Rename to for a copy edit reason and Chromatic doesn't
see a rename, it sees a brand new mode with no baseline, and it will flag the entire rendered output as a
"new snapshot requiring approval" across every story that uses it. Mode names are load bearing identifiers,
not labels; changing one is a migration, not a rename. Also remember modes multiply: adding a third
viewport to a project level mode set multiplies snapshot count for every story that inherits it, which is
where snapshot budgets quietly go to die.

UI Tests vs. UI Review.

These are two different tools that happen to share a dashboard, and conflating them is the single most
common Chromatic mistake. UI Tests is the automated regression guard, it diffs the current build
against the last snapshot a human accepted as correct, and it covers visual diffs, interaction tests (play
functions simulating click/type/hover/drag), and accessibility tests (axe core violations). It answers "did
anything change that nobody meant to change." UI Review is the human collaboration layer for
intentional changes before merge, it diffs the latest commit on a PR branch against the merge base (the
shared ancestor with the target branch), lets you assign reviewers, tracks change requests as a checklist,
and requires every assigned reviewer to approve before it passes. It answers "does everyone agree this
intentional change is correct." Chromatic's own guidance is to bring UI Review in after UI Tests is
already green and baselines are already trustworthy, reviewing intentional changes against a backdrop of
known regressions is how review fatigue starts.

Power move: gate merge on UI Tests being green (or explicitly accepted), and let UI Review run in
parallel as a separate, non blocking at first conversation. Trying to make both required from day one on a
team new to visual regression testing front loads too much review burden onto people who don't yet trust
the tool; sequence it, UI Tests first, prove the signal is real, then add UI Review as the design sign off
layer once the noise floor is low.

Blind spot: UI Review comparing against the merge base, not against main's current tip, means a
long lived branch can accumulate drift that UI Review never surfaces, it's only ever showing "what changed
since we forked," not "what's different from main right now." Rebase or merge main in periodically on
long branches, or UI Review's diff quietly stops meaning what people think it means.

CI integration and PR gates.

Wiring: CHROMATIC PROJECT TOKEN as a CI secret, chromatic in devDependencies, a package.json script
(commonly ). On a GitHub linked project, every build posts
PR status checks automatically, "UI Tests," "Storybook Publish," and "UI Review" if enabled, and those
become blocking the moment you add them to GitHub branch protection rules.

Power move: this is the only place visual regression testing becomes a habit instead of a tool
someone remembers to run. A Chromatic build that only happens when someone thinks to run it locally
degrades within a sprint. Wire the check into branch protection the same day you turn Chromatic on, don't
wait for "once we trust it more," because trust is built by the check actually blocking bad merges, not by
running it optionally first.

Blind spot: blocking on "UI Tests" before your baselines are stable is how a team learns to hate visual
regression testing. If you enable branch protection on day one, before the first full baseline accept pass,
every PR immediately shows "changes require review" for things that are actually fine, day one noise reads
as "this tool is broken," and it takes real effort to undo that first impression later. Get to a green
baseline first (see first build, first baseline), then
flip branch protection on.

Choosing under pressure.

Snapshot budget is blowing up mid sprint. Reach for TurboSnap first, audit preview.js imports and
confirm lockfiles are in sync, since fallback to full rebuild is the usual silent cause. Only after that,
look at whether your mode matrix has grown (a third viewport or theme added last month multiplies every
story that inherits it).

A build is flaky, same story, different pixels, no code change. Don't reach for "just re run it."
That's SteadySnap's job (freezing dynamic content, stabilizing capture), but SteadySnap can't fix flake
that originates in the story itself (unseeded random data, uncontrolled animation, a real network call).
Check the story for those first; see
killing flake at the story level.

A PR has a real visual regression and a deadline. Deny the regressed snapshot in UI Tests, that keeps
the accepted baseline correct, and separately open UI Review only once the fix lands and UI Tests is green
again. Don't try to "accept now, fix later" just to unblock a merge; that poisons the baseline for every
future diff against that story.

You're deciding whether something needs a Storybook Test (play function / axe check) or is "just" a
Chromatic visual diff. If the defect is "it renders wrong," that's a pixel diff, Chromatic's job. If the
defect is "it renders fine but doesn't respond to interaction correctly, or fails an a11y rule," that's
Storybook Test's job (interaction/a11y), which then also gets pixel diffed by Chromatic as a side effect
of being a story. They're not competing tools; a good story often needs both. See
UI Tests vs UI Review for the fuller breakdown of what each layer
actually catches.

A new teammate asks "why did Chromatic flag this, I didn't change anything visual." Check TurboSnap's
dependency trace before assuming the tool is wrong. A shared decorator, a design token file, or a
preview.js barrel import touched by an unrelated PR can ripple into stories that look untouched from the
diff alone. This is a real strength of Chromatic (it catches dependency graph blast radius humans miss), but it's confusing the first time and worth explaining rather than dismissing.

Setup that pays rent.

Configuration worth doing once, up front, rather than accumulating as ad hoc flags in CI scripts:

chromatic.config.json at the project root. Move recurring CLI flags out of the CI YAML and into
config, camelCase:

This makes local runs and CI runs behave identically by default, and it means onboarding a new contributor
doesn't require them to memorize a flag list.

as the single source of truth for your test matrix. Don't let mode definitions
scatter across individual story files. One file, one exported allModes object, applied at the project
level in preview.ts. See modes, themes, viewports, locales for
how to design the matrix itself rather than just where to put it.

Two script split for main vs. branches. Not one script with a conditional flag, two named scripts, so
the intent is legible in package.json itself:

CI selects which one runs based on the branch; the two behaviors (review gated vs. auto baseline) never
get accidentally swapped by an edited conditional.

Audit preview.js/preview.ts for barrel imports before TurboSnap goes live. This is a one time pass,
not a recurring chore: walk what preview.js imports, and if it pulls in a barrel file that re exports far
more than preview.js actually uses, split it. This single audit is what determines whether TurboSnap
saves you 80% of snapshots or effectively does nothing, and it only needs doing once per barrel file, not
per PR.

Branch protection, sequenced correctly. Turn on "UI Tests" as a required check only after a full
baseline accept pass on main (see
first build, first baseline). Add "UI Review" as required
later still, once UI Tests noise is near zero, per Chromatic's own guidance, UI Review belongs after
baselines are already trusted, not from day one.

Install and explicitly if you want them. Since
was dismantled, neither ships by default, docs in particular are easy to
assume you still have and then discover you don't. A one time for each is cheaper than
discovering the gap mid project.

For the surrounding testing landscape this toolchain sits inside, see
testing strategy and testing in ci; for the
component interaction layer that play functions build on, see testing library.


Part 17. Dictionary.

Dictionary.
Every term you'll meet across this guide's 10 rungs, plain English, with where it actually shows up.

Core Chromatic concepts.

Snapshot, A pixel perfect capture of one story, rendered in a cloud browser, for one combination of browser no viewport no mode. Chromatic takes one every build. Shows up in: L01, L02.

Baseline, The last snapshot for a given story (and mode) that a human accepted. Every new snapshot is diffed against it. Baselines are tracked per branch and reconciled through Git ancestry. Shows up in: L02, L03, L08.

Diff, What Chromatic shows when a new snapshot differs from its baseline: a pixel level visual comparison, usually with an overlay/toggle view highlighting changed regions. Shows up in: L03.

Accept, The reviewer action that promotes the new snapshot to be the new baseline, i.e. "yes, this change is intentional." Shows up in: L03.

Deny, The reviewer action that flags a diff as an unintended regression rather than accepting it as the new baseline. Shows up in: L03.

Build, One invocation of (locally or in CI): Storybook gets built, every story is snapshotted, and the results are compared against baselines. Shows up in: L02, L05.

UI Tests, The automated regression guard workflow: compares the current build to stored baselines to catch unintentional changes. Covers visual diffs, interaction tests (play functions), and accessibility tests (axe core). Shows up in: L04.

UI Review, The human collaboration workflow for intentional changes before merge: diffs the latest PR branch commit against the merge base, assigns reviewers, tracks change requests as a checklist, requires all assigned reviewers to approve. Adopted later in the cycle than UI Tests. Shows up in: L04, L09.

Merge base, The shared Git ancestor of a PR branch and its target branch; what UI Review diffs the PR's latest commit against. Shows up in: L04.

Change request, A reviewer's flagged objection during UI Review, tracked as a checklist item that must be resolved before the review passes. Shows up in: L04.

TurboSnap and performance.

TurboSnap, An optimization that reads Git history plus the bundler dependency graph to figure out which story files a commit actually affects, capturing new snapshots only for those and copying the rest from baseline. Enabled via. Shows up in: L06.

Snapshot budget, The practical ceiling on how many snapshots a team can afford per build/month, driven by billing (captured snapshots cost more than copied ones) and by how many modes/viewports multiply each story. Shows up in: L06.

Full rebuild (TurboSnap fallback), What happens when TurboSnap can't safely trace changes, e.g. package.json changes without a matching lockfile, Storybook config changes, a file imported by preview.js changes, static folder contents change, is passed, or infrastructure/browser versions change. Every story gets freshly captured. Shows up in: L06., CLI flag that excludes specific files from TurboSnap's dependency tracing, so changes to them don't trigger over invalidation. Shows up in: L06., CLI flag that declares non bundled assets Chromatic should still watch for changes (e.g. static files not seen by the bundler graph). Shows up in: L06.

Barrel file over invalidation, The failure mode where a global decorator is imported from a barrel file re exporting many modules, so touching any of them looks (to TurboSnap) like touching preview.js, forcing unnecessary full rebuilds. Shows up in: L06.

Flake.

Flake (visual flake), A snapshot that differs from its baseline for reasons unrelated to a real UI change: animation timing, network dependent content, font loading races, non deterministic data. Produces false positive diffs that erode trust in UI Tests. Shows up in: L07.

SteadySnap, A Chromatic feature aimed at reducing flake by stabilizing rendering: tracking browser activity, freezing dynamic content, and using burst capture before snapshotting. Shows up in: L07.

Deterministic story, A story authored so it renders the same pixels every time: fixed mock data, disabled/frozen animations, no live timestamps or randomness. The main defense against flake at the story level. Shows up in: L07.

Modes, themes, and combinatorics.

Mode, A named global configuration (e.g. a theme + viewport pairing) that one story can be snapshotted under, built on Storybook globals plus decorators that read them. Defined by convention in and applied via. Shows up in: L08.

Global (Storybook global), A piece of Storybook wide state (like theme or locale) that decorators can read to change how a story renders, independent of that story's own args. The mechanism modes, theme addons, and i18n addons are all built on. Shows up in: L08.

Viewport, A configured screen size preset a story can be rendered at; one axis commonly combined into modes (e.g. "large" vs "small"). Shows up in: L08.

Mode stacking, Modes defined at project, component, and story level merge together rather than one level overriding another. Shows up in: L08.

Combinatorial explosion (snapshot multiplication), Each additional active mode multiplies the snapshot count for every story it applies to, which is why modes must be chosen deliberately against the snapshot budget. Shows up in: L06, L08.

Mode orphaned baseline, What happens if a mode is renamed: since baselines are keyed on the mode name alone, the old name's approval history is abandoned and a fresh baseline has to be built from scratch. Shows up in: L08.

CI and process.

PR gate / status check, A required check (e.g. "UI Tests", "Storybook Publish", "UI Review") that a linked GitHub repo posts on every build; can be made blocking via branch protection rules. Shows up in: L05.

CHROMATIC PROJECT TOKEN, The secret identifying which Chromatic project a CI build reports to; set once in the CI provider's secrets store. Shows up in: L05., CLI flag so a build doesn't fail CI merely because visual diffs exist (as opposed to a true build/infra error), diffs still need review, they just don't block the pipeline outright. Shows up in: L05., CLI flag that auto approves diffs as the new baseline on a given branch, typically main, since anything merged to main is presumed intentional. Shows up in: L05.

Branch protection rule, A GitHub repo setting that makes a status check (like "UI Tests") mandatory before a PR can merge. Shows up in: L05, L10.

chromatic.config.json, Optional project root config file for Chromatic settings, using camelCase keys (as opposed to the CLI's kebab case flags). Shows up in: L05.

Dry run, Runs the Chromatic pipeline without publishing results, useful for checking what a build would do before committing to it. Shows up in: L05.

Storybook fundamentals (as context for Chromatic).

Story, A single, named rendering of a component in a specific state (a given set of args); the atomic unit Chromatic snapshots. Shows up in: L01, L02.

CSF (Component Story Format), The file format for writing stories: a default exported meta object plus named story exports. CSF3 is the current stable form; "CSF Factories" (defineMain/definePreview) is a newer, Preview status, React first alternative, not yet GA for Angular. Shows up in: L02.

Args, The props/inputs a story is rendered with; changing args re renders the story, which is what lets one component definition produce many distinct stories/snapshots. Shows up in: L01, L08.

Play function, Code attached to a story that simulates user interaction (click, type, hover, drag) after render, used by UI Tests' interaction testing layer. Shows up in: L04, L07.

Decorator, A wrapper function that supplies surrounding context (providers, layout, theme) around a story's render. Modes are implemented via decorators reading globals. Shows up in: L08., Global Storybook config: parameters, decorators, globalTypes, initialGlobals, tags. Anything imported here is watched closely by TurboSnap, since a change here invalidates broadly. Shows up in: L06.

Accessibility test (axe core), An automated check for accessibility violations, run as part of UI Tests alongside visual and interaction tests. Shows up in: L04.

Design/code parity and governance.

Design/code parity, The practice of using Chromatic's visual diffs to verify that shipped UI actually matches design intent, not just that it matches its own prior baseline, extending review beyond "did anything change" to "does this match the design." Shows up in: L09.

Reviewer assignment, In UI Review, the explicit list of people who must approve a PR's visual diffs before the review workflow passes. Shows up in: L04, L09.

Visual QA governance, Team and product level policy for how visual regression testing is owned, scaled, and enforced: who triages diffs, what's blocking vs advisory, how snapshot budget is allocated across teams, and how the practice is kept from rotting as the product grows. Shows up in: L10.

Snapshot ownership, Governance question of who is responsible for triaging a given story's diffs, usually whoever owns the component, not whoever happened to touch the PR. Shows up in: L10.
