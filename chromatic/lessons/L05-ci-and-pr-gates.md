# CI integration and PR gates
> Turn Chromatic into a required check that blocks bad merges without becoming the thing the team routes around.

**Tier:** intermediate  |  **Lesson handle:** ci-and-pr-gates

## Intuition

Think about a bouncer at a club door. A bouncer who checks IDs but has no authority to actually stop anyone from entering is just furniture — a nice ritual, but the door stays open no matter what he says. That's Chromatic running in CI without branch protection: it dutifully posts a status, the status says "changes detected," and the PR merges anyway because nothing is actually reading that status as a gate.

Now imagine the opposite failure: a bouncer who slams the door shut every single time someone's hair looks slightly different than their ID photo. Nobody gets in. Eventually the regulars start sneaking in through the kitchen. That's Chromatic with `--auto-accept-changes` misapplied everywhere, or a gate so trigger-happy that engineers add `[skip ci]` to their commit messages just to get merged. The tool becomes theater, then it becomes an obstacle, then it becomes ignored.

The lesson here is about building the middle path: a bouncer with real authority (branch protection turns advisory checks into blocking ones) who only turns people away for the right reason (the exit code doesn't fail on mere pixel diffs — a human decides), and who knows to wave through certain doors automatically (main branch auto-accepts, since main is the source of truth for what "correct" looks like).

## What's actually happening

There are three moving parts that people conflate, and untangling them is most of this lesson:

**1. The CLI exit code.** When you run `chromatic` in a CI job, it's a process like any other — it exits 0 (success) or non-zero (failure). By default, if Chromatic finds visual changes compared to baseline, that counts as "this build has changes," and depending on flags that can make the process exit non-zero. If your CI step treats a non-zero exit as a failed job, then *any* visual change at all — intentional or not — turns the whole CI run red.

**2. The GitHub status checks.** Separately from the CLI's own exit code, if your Chromatic project is linked to a GitHub repo, every build Chromatic runs posts one or more commit statuses directly to GitHub: "UI Tests," "Storybook Publish," and "UI Review" if you have that workflow enabled. These show up in the PR's checks list just like any other CI job.

**3. Branch protection.** GitHub lets you mark specific status checks as *required* on a branch (typically main). A check that isn't required is advisory — it shows up, might even show red, but the merge button stays green and clickable. A check that *is* required blocks the merge button until it passes.

The mistake people make is assuming step 1 and step 2 are the same gate. They're not. You can have the CLI never fail your CI job (via `--exit-zero-on-changes`) while still having "UI Tests" show as a failing, *required* GitHub check that blocks the merge — because the GitHub check's pass/fail state is determined by whether Chromatic's stories still match baseline, not by whether the CLI process exited 0.

This is the whole point of `--exit-zero-on-changes`: it decouples "did the build run successfully" from "were there differences to review." Without it, a legitimate, intentional visual change (you redesigned a button) makes your entire pipeline job fail — same as a compile error — and someone has to re-run CI or dig through logs to realize nothing is actually broken, it's just waiting for a decision. With it, the CLI process succeeds every time (assuming Storybook built and stories rendered), and the *decision* of whether changes are acceptable moves to the PR status check, where it belongs — visible in the PR UI, sitting there for a human (or `--auto-accept-changes` on specific branches) to resolve.

```mermaid
flowchart LR
    A[chromatic CLI runs in CI] -->|exits 0 always, with --exit-zero-on-changes| B[CI job: green]
    A --> C[Build result posted to Chromatic]
    C --> D["UI Tests" status check on GitHub]
    C --> E["Storybook Publish" status check]
    C --> F["'UI Review' status check (if enabled)"]
    D -->|required by branch protection| G{Merge button}
    E -->|required| G
    F -->|required, if enabled| G
    G -->|all required checks green| H[Merge allowed]
    G -->|any required check pending/red| I[Merge blocked]
```
*The CLI exit code and the PR gate are two different mechanisms — branch protection is what actually blocks the merge.*

> **Common misconception:** "I added `chromatic` to my CI pipeline, so bad UI changes can't get merged now." Not true on its own. Two more things have to be true: the repo has to be linked so Chromatic posts GitHub status checks, *and* someone has to go into GitHub branch protection settings and mark "UI Tests" (and optionally "UI Review") as required checks. Skip either step and Chromatic is just a build log nobody reads.

## The workflow (copy this)

**Setup shape**, piece by piece:

1. **Secret.** Add `CHROMATIC_PROJECT_TOKEN` as a secret in your CI provider (a GitHub Actions repo/org secret, or the equivalent in your provider). Never commit the token to the repo — it identifies which Chromatic project builds get attributed to, and anyone with it can push builds under your project.

2. **Dependency.** Keep `chromatic` in `devDependencies`, pinned like any other tool:

```json
{
  "devDependencies": {
    "chromatic": "18.1.0"
  }
}
```

3. **Script.** Add a script that wraps the CLI with the flags your gate strategy needs:

```json
{
  "scripts": {
    "chromatic": "chromatic --exit-zero-on-changes"
  }
}
```

4. **CI job.** This is where I have to be honest about a boundary: I am not going to hand you a `uses:` line for a GitHub Actions step from memory. The action name and its current major version tag change over time, and printing a stale one from training data is exactly the kind of quiet inaccuracy that burns people weeks later when the action doesn't exist or behaves differently than documented. Go read **Chromatic's current CI docs** (chromatic.com/docs/github-actions) and copy the exact `uses:` line from there. What I *can* tell you with confidence is the shape the job needs, because this part doesn't drift:

```yaml
# .github/workflows/chromatic.yml — shape only, not verified against current docs
name: Chromatic
on: push
jobs:
  chromatic:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
        with:
          fetch-depth: 0   # full git history — Chromatic needs it to find baselines

      - uses: actions/setup-node@v4
        with:
          node-version: 20

      - run: npm ci

      # ↓ replace this step with Chromatic's official action, per current docs
      - name: Run Chromatic
        run: npm run chromatic -- --project-token=${{ secrets.CHROMATIC_PROJECT_TOKEN }}
```

The two things that must not drift regardless of which exact action you use: **full git history** (`fetch-depth: 0` — Chromatic diffs against ancestor commits to find the right baseline and to power TurboSnap, and a shallow checkout breaks that), and the **token passed as a secret**, never inlined.

5. **Branch protection.** In the GitHub repo settings, under branch protection rules for `main` (or whatever your merge target is), add "UI Tests" (and "UI Review" if you're using that workflow — see [L04](./L04-ui-tests-vs-ui-review.md)) to the required status checks list. This is the step that actually converts an advisory check into a blocking one. Nothing about the Chromatic config does this — it's pure GitHub repo configuration.

**The main-branch auto-accept.** Once `main` is your source of truth, every future PR's baseline should be "whatever is currently on main," not "whatever a reviewer manually accepted three merges ago." The standard move is to auto-accept changes when Chromatic runs specifically on `main`, scoped by branch:

```json
{
  "scripts": {
    "chromatic": "chromatic --exit-zero-on-changes",
    "chromatic:main": "chromatic --auto-accept-changes=main"
  }
}
```

Or conditionally in the workflow, running the plain script on feature branches and the auto-accept variant only when the ref is main. The reasoning: by the time code lands on main, it already went through PR review (code review plus, ideally, UI Tests/UI Review). Re-litigating the same diffs against main's own baseline update serves no one — there's no reviewer sitting there to click accept, so unresolved diffs just pile up as a permanently pending status. Auto-accepting on main says "we already decided this was fine when we merged the PR; the baseline should simply move forward."

Applying `--auto-accept-changes` broadly — across all branches, or without a branch scope at all — is the failure mode described in the summary: it means *every* diff, on *every* branch, gets waved through automatically. At that point Chromatic stops being a review gate and becomes a screenshot archive: it faithfully records what things looked like at each commit, but no comparison ever produces a decision that blocks anything. You lose the entire point of the tool while still paying for the snapshots.

## Produce the artifact

A stalled or red PR gate has exactly three possible root causes, and they call for three different fixes. Diagnosing which one you're in is the actual day-to-day skill here — don't guess, look at what phase the build is stuck in.

**Phase A — awaiting snapshot capture.** The Chromatic build itself hasn't finished — it's still building Storybook, spinning up cloud browsers, or capturing snapshots. The "Storybook Publish" check (and "UI Tests") will show as *pending*, not failed. Fix: wait, or check the Chromatic build log for an actual infrastructure failure (build script error, Storybook failing to start, a story throwing on render). This is a build-health problem, not a review problem.

```mermaid
flowchart TD
    Start[PR check is not green] --> Q1{Which phase?}
    Q1 -->|"Storybook Publish" pending| A[Awaiting snapshot capture]
    Q1 -->|"UI Tests" shows diffs, build finished| B[Awaiting human accept/deny]
    Q1 -->|"UI Review" pending, build finished| C[Awaiting assigned reviewers]
    A --> A1[Check Chromatic build log for build/story errors]
    B --> B1[Open the build, accept intended diffs or fix a regression]
    C --> C1[Ping/reassign reviewers, or reduce the reviewer list]
```
*Three different stalls, three different fixes — read the phase before you act.*

**Phase B — awaiting human accept/deny.** The build finished; Chromatic found visual differences against baseline; "UI Tests" is sitting red (or the review portion of it is) because nobody has looked at the diffs yet. Fix: someone opens the Chromatic build, reviews each changed story, and accepts (this is the new baseline) or denies (this is a regression, go fix the code) each one. This is the normal, expected steady state for a PR that touches UI — it's not broken, it's waiting on a decision.

**Phase C — awaiting assigned reviewers.** This only applies if UI Review is enabled (see [L04](./L04-ui-tests-vs-ui-review.md)). The build and the diff-accept step might both be clean, but "UI Review" stays pending because specific people were assigned as reviewers and haven't approved yet — UI Review requires *all* assigned reviewers to sign off. Fix: check who's assigned, ping them, or reassign if someone's out. This is a people problem, not a tooling problem, and mistaking it for Phase A or B wastes time re-running builds that are already fine.

**Escape hatches for surfaces that shouldn't gate.** Not every branch or every story needs to hold up a merge. Two flags exist specifically for this:

- `--skip` — skip running Chromatic entirely for a given condition (commonly wired to skip on certain branch patterns, like automated dependency-bump branches or docs-only branches where no component code changed).
- `--only-story-names` — narrow a run to a subset of stories by name pattern, useful when you want a fast/cheap gating run on a subset (e.g., only stories under active development) rather than the full suite, or when certain stories are known-flaky and excluded until fixed (see [L07](./L07-killing-flake.md) for the deeper flake-elimination path — `--only-story-names` is a blunt short-term exclusion, not a fix).

Use both sparingly. Every `--skip` is a branch pattern where visual regressions can sneak through unreviewed; every permanent `--only-story-names` narrowing is a surface nobody is protecting. They're valid pressure-release valves, not defaults.

## Pitfalls

- **Treating the CLI exit code as the gate.** If you don't add `--exit-zero-on-changes`, an intentional UI change (a deliberate redesign) fails your CI job the same way a broken build does. Engineers learn to associate "Chromatic failed" with "ignore it, it's probably just changes," which is exactly the muscle memory that lets a *real* regression slip through unnoticed too.

- **Forgetting branch protection entirely.** Adding Chromatic to CI without marking "UI Tests" as a required check in GitHub branch protection means the check is purely advisory — visible, sometimes red, but the merge button never cares. This is the single most common way teams end up saying "we have Chromatic" while having zero actual enforcement.

- **Applying `--auto-accept-changes` outside of main.** Scope it to the branch that represents ground truth. Anywhere else, it silently deletes the review step and converts every build into an accepted baseline regardless of whether anyone looked at it.

- **Shallow checkout.** If your CI checkout doesn't fetch full history (`fetch-depth: 0` in GitHub Actions terms), Chromatic can't reliably walk Git ancestry to find the right baseline commit, which produces confusing "everything is new" builds or broken TurboSnap comparisons (see [L06](./L06-turbosnap-and-the-snapshot-budget.md)).

- **Misdiagnosing a stalled gate.** Re-running a build over and over because "UI Tests" is still pending, when the real problem is Phase C (a reviewer hasn't approved UI Review), wastes CI minutes and doesn't fix anything. Check *which* phase you're in before you act.

- **Using `--skip` as a permanent patch for flaky branches.** It's meant for branches or surfaces that genuinely shouldn't gate (docs-only changes, generated branches), not as a way to make a chronically-flaky test suite stop bothering you. That's a symptom to fix at the story level (see [L07](./L07-killing-flake.md)), not to route around.

## Terms used

- **Status check** — a pass/fail/pending indicator posted to a specific commit, visible in GitHub's PR UI, that CI tools (including Chromatic) use to report build results.
- **Required status check** — a branch protection setting that makes a specific status check block the merge button until it passes.
- **Exit code** — the numeric result a command-line process returns on completion; 0 conventionally means success, non-zero means failure. CI systems use this to decide whether a job passed.
- **`--exit-zero-on-changes`** — a Chromatic CLI flag that keeps the exit code at 0 even when visual changes are detected, so the CLI's own success/failure signal reflects build health, not review status.
- **`--auto-accept-changes`** — a Chromatic CLI flag that automatically accepts all detected visual changes as the new baseline for the branch it runs on, skipping human review for that run.
- **Merge base** — the shared ancestor commit between a PR branch and its target branch; relevant to how comparisons and reviews are scoped (see [L04](./L04-ui-tests-vs-ui-review.md)).
- **`--skip`** — a Chromatic CLI flag/config option to bypass running Chromatic under a given condition (e.g., a branch pattern).
- **`--only-story-names`** — a Chromatic CLI flag to restrict a run to a subset of stories matching a name pattern.

## Going deeper

- [L04 — UI Tests vs UI Review](./L04-ui-tests-vs-ui-review.md) — the two workflows whose statuses actually get gated here.
- [L06 — TurboSnap and the snapshot budget](./L06-turbosnap-and-the-snapshot-budget.md) — why full git history in CI checkout matters beyond just baselines.
- [L07 — killing flake at the story level](./L07-killing-flake.md) — the real fix for stories that make people reach for `--skip`.
- [../github-actions/_index.md](../../github-actions/_index.md) — general GitHub Actions workflow mechanics, secrets, and job configuration.
- [../testing-in-ci/_index.md](../../testing-in-ci/_index.md) — how a visual-regression gate fits alongside other required checks in a CI pipeline.

## Check yourself

<details>
<summary>Try to answer before expanding</summary>

1. What's the difference between the Chromatic CLI's exit code and a GitHub PR status check — why can one be green while the other is red?
2. What does `--exit-zero-on-changes` actually change about how Chromatic behaves? What does it *not* change?
3. Why does marking "UI Tests" as required in GitHub branch protection matter, given that Chromatic already posts that status automatically?
4. Why is `--auto-accept-changes` usually scoped to main only, and what breaks if you apply it to every branch?
5. A PR's "UI Tests" check has been sitting pending for 20 minutes. Name the three possible phases it could be stuck in, and how you'd tell them apart.
6. When is `--skip` an appropriate tool, and when is it a sign you're avoiding a problem you should actually fix?

</details>

## TL;DR

Chromatic's CLI exit code and GitHub's PR status checks are two separate mechanisms — `--exit-zero-on-changes` keeps the CLI green so intentional changes don't look like build failures, while the actual blocking power comes from marking "UI Tests" (and optionally "UI Review") as required checks in branch protection. Scope `--auto-accept-changes` to main only, since applying it everywhere turns the tool into an unreviewed screenshot archive. When a gate stalls, diagnose which phase it's in — capture, human accept/deny, or reviewer approval — because each has a different fix. Use `--skip` and `--only-story-names` as narrow, deliberate exceptions, not defaults, and always confirm the exact GitHub Actions `uses:` line against Chromatic's current docs rather than trusting a remembered one.
