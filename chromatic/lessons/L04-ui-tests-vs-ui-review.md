# UI Tests vs UI Review
> Two workflows, one Chromatic build: an automated guard against accidents, and a human sign-off on things you meant to change.

**Tier:** intermediate  |  **Lesson handle:** ui-tests-vs-ui-review

## Intuition

Picture a shipping warehouse with two separate checkpoints.

The first checkpoint is a **scale**. Every box that goes out gets weighed against the box that went out last time. If the weight doesn't match, an alarm goes off — nobody looks at *why* the box changed, the scale doesn't know or care whether you meant to add something to it. It just flags "this doesn't match what shipped before." That's **UI Tests**. Every commit, on every branch, gets weighed against its own last-known-good weight (the baseline). Deviation = flag. It's mechanical, it's fast, and it runs on things a computer can check without understanding intent: does this look the same, does this button still respond to a click, does this page still pass an accessibility scan.

The second checkpoint is a **customs inspector reviewing a shipment manifest change**. Someone filed paperwork saying "this shipment is different from the last approved shipment *of this type* — here's what changed and why." A human reads the diff, decides whether the change is acceptable, and signs off. That's **UI Review**. It's not comparing you to your own last commit — it's comparing the final state of your pull request to the version of the world it branched off from, so a reviewer can look at everything that changed since divergence and make a judgment call.

The scale answers "did anything move that I didn't expect?" The inspector answers "do I, a human with context, approve of everything that moved?" Both are useful. They are not the same question, and they don't even compare against the same reference point — which is exactly where people get tripped up.

## What's actually happening

### UI Tests: guarding against the unintentional

UI Tests are Chromatic's automated regression suite, and they run on every build regardless of branch. The comparison is always:

```
current build  vs.  the story's own last-accepted baseline
```

That's it — no branch topology, no PR awareness baked into the *comparison itself*. Each story on each branch tracks its own baseline (the last snapshot a human accepted for that story, on that branch — more on branch mechanics below), and every new build for that story gets diffed against it.

UI Tests bundle three kinds of checks under one roof:

- **Visual tests** — pixel-level comparison: layout shifts, font substitutions, color drift, spacing regressions. This is the classic "screenshot diff" most people think of when they hear "Chromatic."
- **Interaction tests** — Storybook play functions that simulate a user: click a button, type into a field, hover a tooltip, drag a slider. Chromatic runs these and captures snapshots of the resulting states, so a regression in *behavior* (not just appearance) shows up as a diff too.
- **Accessibility tests** — axe-core violations surfaced as part of the same test run, so an accessibility regression is caught by the same guard rail as a visual one.

The unifying idea: UI Tests exist to catch things **nobody meant to happen**. A shared button component gets refactored and a padding value silently changes on twelve unrelated screens — that's the failure mode UI Tests are built for. Nobody is "reviewing" this in the human sense yet; the system is just telling you "something moved, look at it."

### UI Review: getting humans to sign off on intent

UI Review answers a different question: *given everything that changed on this PR, does a human approve of it?* The comparison point is different on purpose:

```
latest commit on the PR branch  vs.  the merge base
```

The **merge base** is the shared ancestor commit between the PR branch and its target branch (typically `main`). This matters because it means UI Review shows you the **cumulative** diff for the whole PR — every visual change introduced by every commit on the branch, from the moment it diverged, collapsed into one review — not a commit-by-commit trickle.

UI Review mechanics:

- You **assign reviewers** to the PR's Chromatic build.
- Reviewers can **request changes**, and Chromatic tracks those requests as a checklist against the build.
- The review only **passes once every assigned reviewer has approved** — it's a gate, not a suggestion.

This is designed for the moment in your workflow where a human needs to look at an intentional redesign, a new component, a deliberately changed color palette — and say "yes, ship it" — with a full paper trail of who signed off and what they flagged along the way.

```mermaid
flowchart LR
    subgraph "UI Tests — every build"
        A[Current build] -->|diff vs| B[Story's own baseline]
        B --> C{Match?}
        C -->|No| D[Flag: accept or deny]
        C -->|Yes| E[Pass]
    end
    subgraph "UI Review — PR-level, later"
        F[Latest commit on PR branch] -->|diff vs| G[Merge base with target branch]
        G --> H[Reviewers assigned]
        H --> I{All approved?}
        I -->|No| J[Blocked / change requests]
        I -->|Yes| K[Review passes]
    end
```
*UI Tests compare a build to its own history; UI Review compares a whole PR's-worth of change to where it branched off.*

### Why conflating the two is the most common mistake

Almost every point of confusion people have with Chromatic traces back to mixing up these two reference points. Here's the tell:

| Symptom | Which workflow you're actually confused about | What's really going on |
|---|---|---|
| "Why does my PR show changes that aren't mine?" | UI Review | You're looking at the merge-base diff, which includes *everything* that changed on the branch since it diverged — including other people's commits already merged into your branch, or changes from stories you never touched but that share a decorator/theme. It is not a "my commit only" view. |
| "Why is my baseline stale / my UI Tests keep failing on things I didn't touch?" | UI Tests | Your branch's baseline hasn't been reconciled with the branch it's based on (see Git ancestry below), or someone accepted a change on `main` that your branch's baseline never absorbed. This is a baseline-propagation problem, not a review-workflow problem. |
| "I approved everything but the PR still shows as failing." | Mixing the two | UI Tests can still be red (an actual unintentional visual regression) even if UI Review is fully approved — they're independent gates. Passing one doesn't pass the other. |
| "Do I need reviewers to sign off before merging, ever?" | Sequencing | Only if you've turned on UI Review. Teams that only use UI Tests never see a reviewer-approval gate at all. |

> **Common misconception:** "UI Review is just Chromatic's PR comment /  approval feature — same thing as UI Tests, just shown on the PR." No. UI Tests can be green (nothing unintentionally broke) while UI Review is still pending (nobody has signed off on the intentional changes yet), and vice versa — a human could approve a PR's UI Review while UI Tests still shows unresolved diffs from an unrelated regression. They are two separate passes over two separate comparisons.

### Chromatic's own sequencing guidance: don't turn both on at once

Chromatic's documented recommendation is to **adopt UI Review later** — after baselines have been approved and UI Tests are consistently green. The reasoning follows directly from the mental model above: UI Review is a *cumulative, human-judgment* layer sitting on top of a foundation of *trusted, mechanically-verified* baselines. If your baselines are still noisy — flaky stories, an unmigrated design system, half-accepted diffs everywhere — turning on UI Review just means humans are now signing off on a mess that the automated layer hasn't stabilized yet. Get the scale calibrated first. Bring in the inspector once the scale can be trusted.

### Baselines are per-branch, reconciled through Git ancestry

Baselines aren't global — they're tracked **per branch**, and Chromatic reconciles them by walking Git history. In the common case, a feature branch inherits its parent's accepted baselines when it forks off, so if `main` already has approved baselines, a fresh feature branch starts from those, and only *new* diffs introduced on the feature branch need attention.

The diagnostic habit this should train in you: if a long-lived branch suddenly shows a *wall* of diffs — dozens of stories, all flagged, none of them things anyone touched — your first hypothesis should be **ancestry, not rendering**. Something has desynced the branch's lineage from where its baselines were established: it's gone stale relative to `main`, it was rebased or force-pushed in a way that confused the ancestry walk, or it forked before a large batch of legitimate changes landed on `main` and never picked them up. Chasing this as if it were a font-rendering bug or a flaky animation will waste hours. Chasing it as "why did this branch's baseline lineage diverge" gets you to the fix — usually merging/rebasing the branch against its target so the ancestry (and therefore the baseline set) reconciles again.

> **Be honest about the limit of certainty here:** the merge-base comparison model for UI Review is solid and documented. The exact mechanics of *baseline propagation* across a merge, a squash-merge, or a rebase — precisely which snapshots survive, get re-parented, or get invalidated — is the kind of detail that changes with product iteration. If you're debugging a specific ancestry-looking wall of diffs, verify the current propagation behavior against Chromatic's current docs rather than assuming the intuition above is exhaustive.

## The workflow (copy this)

A sane rollout, in order:

1. **Turn on UI Tests only.** Every build snapshots every story and diffs it against that story's baseline on that branch.
2. **Establish baselines.** Run builds on `main`, accept the current state of everything as correct. This is your calibrated zero point.
3. **Work through PRs using accept/deny only.** No reviewers, no checklist — just "does this diff represent a bug (deny) or a deliberate change (accept)."
4. **Once UI Tests are consistently green** (diffs are rare, and when they appear they're real, intentional, or quickly triaged) — **turn on UI Review.**
5. **Assign reviewers** to PRs that need sign-off (typically anything touching shared components, design-system primitives, or user-facing screens).
6. **Reviewers approve or request changes** against the merge-base diff; the review checklist tracks open requests.
7. **Merge once both gates are satisfied**: UI Tests green (no unresolved unintentional diffs) *and* UI Review approved (every assigned reviewer signed off).

## Produce the artifact

You don't configure "UI Tests" as a distinct CLI invocation — it's just what running Chromatic does by default. The artifact worth having is the CI script and the mental checklist for reading a PR's Chromatic status.

`package.json`:
```json
{
  "scripts": {
    "chromatic": "chromatic --exit-zero-on-changes"
  }
}
```

A CI step (conceptual — verify the actual GitHub Action `uses:` line against Chromatic's current docs before wiring this up for real):
```yaml
- name: Run Chromatic
  run: npx chromatic --project-token=${{ secrets.CHROMATIC_PROJECT_TOKEN }} --exit-zero-on-changes
```

On a linked GitHub repo, this produces PR status checks — commonly something like "UI Tests" and "Storybook Publish" — with an additional "UI Review" check appearing once that feature is enabled. Branch protection rules can make these checks blocking.

The other artifact is a one-paragraph team note pinned wherever your PR template lives:

```markdown
## Chromatic status on this PR
- **UI Tests red?** Something changed that nobody meant to change (or a real
  intentional change nobody's accepted yet). Open the diff, accept or deny
  each story individually.
- **UI Review pending?** A human needs to look at the *whole* diff since this
  branch forked from main and approve it. This is separate from UI Tests
  being green.
- **Seeing changes you didn't make?** That's UI Review's merge-base diff
  doing its job — it shows everything since divergence, not just your commits.
```

## Pitfalls

- **Treating a red UI Review as a bug report.** It isn't. UI Review existing at all means someone has to look at intentional changes and approve them — a "failing" UI Review just means nobody's clicked approve yet, not that something's broken.
- **Enabling UI Review before baselines are trustworthy.** If UI Tests are still noisy, UI Review becomes "reviewers rubber-stamping a pile of noise," which trains people to stop reading diffs carefully — the opposite of what the feature is for.
- **Assuming UI Review is per-commit.** It's cumulative from the merge base. A reviewer looking at a PR on its fifth commit is looking at the sum of all five commits' visual changes, not just the fifth commit's delta.
- **Diagnosing an ancestry problem as a rendering problem.** A wall of unrelated diffs on a long-lived branch is very rarely "Chromatic is broken" — it's almost always "this branch's baseline lineage has drifted from where you think it has." Rebase/merge against the target branch before you start hunting for CSS bugs.
- **Forgetting the two gates are independent.** All reviewers approving UI Review does not clear a genuine visual regression sitting unresolved in UI Tests, and vice versa.
- **Onboarding a new teammate straight into UI Review.** Throwing someone new into "assign reviewers, track change requests, get every approval" before they've built an intuition for what a normal accept/deny diff even looks like is a recipe for them either rubber-stamping everything or blocking on things that don't matter.

## Terms used

- **Baseline** — the last snapshot a human accepted for a given story (on a given branch); the reference point UI Tests diff against.
- **Merge base** — the shared ancestor commit between a PR branch and its target branch; the reference point UI Review diffs against.
- **Play function** — a Storybook function that runs on render to simulate user interaction (click, type, hover, drag), enabling interaction testing.
- **axe-core** — the accessibility rules engine Chromatic uses to surface a11y violations as part of UI Tests.
- **Change request** — a reviewer's flagged objection during UI Review, tracked as an item on that PR build's checklist.
- **Ancestry / lineage** — the Git history relationship Chromatic uses to figure out which baseline a branch should inherit and reconcile against.

## Going deeper

- [First build and the baseline](./L02-first-build-and-the-baseline.md) — what a baseline actually is before you start reasoning about how branches inherit it.
- [Accept, deny, and the anatomy of a diff](./L03-accept-deny-and-the-diff.md) — the mechanics you should be fluent in before UI Review ever enters the picture.
- [CI integration and PR gates](./L05-ci-and-pr-gates.md) — how UI Tests and UI Review actually surface as blocking checks on a real PR.
- [testing-strategy guide](../../testing-strategy/_index.md) — for the broader question of where visual regression testing sits relative to unit/integration/e2e in a test pyramid.
- [github-actions guide](../../github-actions/_index.md) — for wiring any of this into a real CI pipeline correctly.

## Check yourself

<details>
<summary>Try to answer before expanding</summary>

1. What does UI Tests compare the current build against? What does UI Review compare the latest commit against?
2. A teammate says "my PR's UI Review shows a dozen changes I never touched — is Chromatic broken?" What's actually happening, and why?
3. Name the three categories of checks bundled under UI Tests.
4. What are the three concrete review mechanics UI Review provides (beyond just "look at a diff")?
5. Why does Chromatic recommend turning on UI Review *after* UI Tests are green, rather than from day one?
6. A long-lived branch suddenly shows dozens of unrelated diffs. What should you suspect first, and why is that the right first suspicion?
7. Can UI Review be fully approved while UI Tests is still red? What does that combination actually mean?
8. If you're onboarding a new teammate to Chromatic, which workflow do you have them learn first, and why?

</details>

## TL;DR

UI Tests are the automated scale: every build vs. its own baseline, catching things nobody meant to change, covering visual/interaction/accessibility diffs. UI Review is the human customs inspector: latest PR commit vs. the merge base, with assigned reviewers, tracked change requests, and a full-approval gate — for things people *meant* to change and need sign-off on. Conflating the two — expecting UI Review to show only "your" changes, or treating it as a bug tracker — is the most common mistake. Turn on UI Review only after UI Tests are calibrated and green. Baselines live per-branch and reconcile through Git ancestry, so a branch drowning in unrelated diffs is almost always a lineage problem, not a rendering bug.
