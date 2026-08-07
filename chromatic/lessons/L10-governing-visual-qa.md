# Governing visual QA across a team and product
> Own the policy — what blocks, who accepts, what the budget buys, and where not to use visual regression at all.

**Tier:** architect  |  **Lesson handle:** governing-visual-qa

## Intuition

Every lesson before this one taught you how to operate a piece of the machine: baseline a story, read a diff, wire a gate, cut a TurboSnap bill, kill a flaky animation, tame a mode matrix, catch design drift. Those are all *mechanic* skills. This lesson is about being the person who decides how the machine is allowed to run.

Think of a visual regression setup like a building's fire code. Individually, sprinklers, exit signs, and alarm tests are simple devices anyone can install. But someone has to decide: which violations shut the building down today versus get a 30-day notice, who is allowed to sign off that a fix is adequate, what the inspection budget buys this year, and what happens when a tenant disputes a citation. Nobody argues with the sprinkler. People argue with the *policy* — and if there is no written policy, they argue with whoever happens to be standing there, which is exhausting and unfair to that person.

The architect-tier job is to write that policy down, allocate the budget across the resources that are actually scarce, notice when a healthy practice has quietly degraded into theater, and know when to simply say "not here."

## What's actually happening

Chromatic (and any visual-regression tool) sits inside a larger governance surface: your CI system enforces branch protection, your Storybook config determines what's even snapshotted, your team's calendar determines who's available to review a diff at 4:58pm on a Friday. None of that is visible in a single CLI flag. It becomes visible only when you write it down as policy and put it where new hires and disputing engineers can find it.

Three failure modes show up in teams that skip this step:

1. **Silent tribal knowledge.** Only one senior engineer knows that `main` runs with `--auto-accept-changes` and that PR checks are advisory, not required. New hires don't learn this until they've already been burned by a false sense of security.
2. **Under-budgeting attention.** Teams track the Chromatic invoice (money) and sometimes the CI minutes (wall-clock), but never write down how many diffs per week is a *reasonable* ask of a reviewer's judgment. The result is either reviewer burnout or reviewer numbness — and numbness is how real regressions get through.
3. **No off-ramp.** Nobody wrote down that visual regression is inappropriate for the canvas-based chart playground, so it gets bolted on anyway, generates constant noise, and gives the whole tool a bad name internally — "Chromatic is always red, we ignore it" — which poisons trust in the parts of the suite where it's actually earning its keep.

Governing visual QA well means treating all three of these as first-class engineering deliverables: a policy document, a budget with three line items, and an explicit scope boundary.

## The workflow (copy this)

### Step 1 — Write the actual policy document

This is not a suggestion to "have a conversation about it." Write a markdown file, check it into the repo (e.g. `docs/visual-qa-policy.md`), and treat it as source of truth that PRs can cite. At minimum it must answer:

- **What blocks merge vs. what is advisory.** Chromatic posts multiple checks — Storybook Publish, UI Tests, and (if enabled) UI Review. Decide, explicitly, which of these branch protection actually requires. A common shape: UI Tests required (nothing merges with a pending/denied visual diff), UI Review advisory during a ramp-up period and required once the team trusts the workflow.
- **Who is permitted to accept a baseline.** Not "anyone with CI access" by default — that's how rubber-stamping starts. Name the role: the PR author may accept diffs that are clearly and only their own intentional change; anything ambiguous requires the component's design or engineering owner.
- **What runs on `main`, and whether `--auto-accept-changes` is on.** This is the fact new engineers most need told to them directly, because it inverts the mental model. If `main` auto-accepts, then merging a PR *is* the acceptance — there is no second look after merge, so all the real scrutiny has to happen in the PR ("UI Review" or manual accept), not after. If `main` does NOT auto-accept, someone has to know they'll walk into an unreviewed backlog of diffs on `main` and who owns clearing it.
- **The escalation path for a disputed denial.** Someone will eventually deny a diff the author is certain is correct (or vice versa). Write down who breaks the tie — a design lead, a rotating "visual QA owner," whatever fits your org — before the first argument happens, not during it.

A minimal real version of this document:

```markdown
# Visual QA Policy — Storefront Repo

## Gates
- "UI Tests" check: REQUIRED on all PRs targeting main.
- "UI Review" check: ADVISORY for now (target: required by Q4).
- "Storybook Publish": informational only, never blocks.

## main branch
- Runs with --auto-accept-changes: YES.
  Merging a PR is the final acceptance. There is no cleanup pass after merge.

## Who can accept
- PR author may accept diffs confined to files they changed, when the diff
  visibly matches the PR's stated intent.
- Cross-component or design-token diffs require sign-off from the design-systems
  owner (#design-systems-oncall) before accept.

## Escalation
- Disputed deny -> tag @design-systems-oncall in the PR thread.
  They have final say within 1 business day. No re-running the build to
  "try again" without their sign-off.
```

### Step 2 — Allocate the snapshot budget across three resources, not one

Most teams write down a dollar figure and stop. That's one-third of the budget. The three resources are:

| Resource | What spends it | What happens when you overspend |
|---|---|---|
| **Money** | Snapshots captured (1 unit) + TurboSnap copies (0.2 unit) per build, per mode, per viewport | Invoice surprise, someone caps the plan mid-quarter |
| **Wall-clock** | Build + capture + render time, multiplied by every mode/viewport combo | Slow CI, engineers start merging before the check finishes |
| **Reviewer attention** | Every diff a human has to actually look at and judge | **Rubber-stamping** (see Step 4) — the failure teams don't see coming |

Money and wall-clock get budgeted because they show up on a dashboard somewhere — a bill, a CI timer. Reviewer attention doesn't show up on any dashboard, so it's the one teams forget, and it's the one whose overspend is most dangerous: an exhausted invoice just costs money, but an exhausted reviewer approves a real regression.

Budget it explicitly. A workable exercise: count how many stories exist, multiply by average active modes (from [L08](./L08-modes-and-combinatorics.md)), and ask "if every one of these changed today, could our reviewers actually look at each diff for the ~10-20 seconds it takes to catch a subtle regression, in the time we have before this needs to merge?" If the honest answer is no, the fix is not "review faster" — it's Step 4: shrink the number of diffs a human ever has to see.

```mermaid
flowchart LR
    A[Snapshot budget] --> B[Money: $/snapshot]
    A --> C[Wall-clock: CI minutes]
    A --> D[Reviewer attention: diffs a human judges]
    D --> E{Forgotten in most teams' budgets}
```
*The snapshot budget has three line items — most policies only track the first two.*

### Step 3 — Place visual regression correctly in the overall test suite

Visual regression is not the whole quality strategy, and claiming it is erodes trust in the whole suite. State the boundary in the policy document too:

- **Unit tests** own pure logic and pure function correctness — no rendering involved.
- **Component tests** (interaction/play-function level) own "does clicking this button call this handler, does this input update this state" — behavior, not pixels.
- **Integration and end-to-end tests** own "does the real flow across real pages work" — see [../integration-e2e-testing/_index.md](../../integration-e2e-testing/_index.md) for where that boundary sits and how it composes with component-level checks.
- **Visual regression** owns exactly one thing none of the above can: "did the rendered pixels change in a way nobody intended," across the mode matrix you've decided matters ([L08](./L08-modes-and-combinatorics.md)), and "did we build what design actually approved" ([L09](./L09-design-code-parity.md)).

Your overall test strategy — how these layers compose, what "done" means for a feature, how much of each layer is proportionate to risk — belongs in [../testing-strategy/_index.md](../../testing-strategy/_index.md), not restated here. Don't let a visual-QA policy quietly become the whole testing policy; link out instead of duplicating.

### Step 4 — Name the rubber-stamping failure mode, and fix it structurally

> **Common misconception:** "Our reviewers just need to be more careful" is *not* a fix for rubber-stamping. It's a wish, and wishes don't survive a Friday-afternoon backlog of 40 diffs.

**Rubber-stamping** is what happens when the number of diffs presented to a human exceeds what a human can meaningfully evaluate, and the human's only available move is to click Accept on all of them to unblock their own PR. It is not a character flaw. It is the predictable output of a system that asks for more attention than it has budgeted (Step 2). The fix is never "ask people to try harder" — that's treating a system problem as a discipline problem, and it never sticks. The fixes are structural, and you've already learned all three:

1. **Shrink the mode matrix** ([L08](./L08-modes-and-combinatorics.md)). If a story runs in 8 modes, a single unintentional CSS change produces 8 diffs that all say the same thing. Collapse redundant modes so one real change produces roughly one diff, not eight copies of it.
2. **Eliminate flake** ([L07](./L07-killing-flake.md)). Every flaky story that "sometimes diffs for no reason" trains reviewers that diffs are noise, and that training generalizes — they get faster at dismissing the real ones too. A flake-free suite is what makes every diff worth actually looking at.
3. **Delete gratuitous near-duplicate stories.** Not every prop permutation needs its own story if two stories would produce visually identical output. Fewer, more intentional stories means fewer diffs competing for the same reviewer-minutes, and each surviving diff carries more signal.

The throughline: rubber-stamping is a symptom that your snapshot budget (Step 2) is over its reviewer-attention line item. Don't patch the symptom with a policy memo asking for vigilance — patch the budget.

### Step 5 — Onboard a new repo end to end, in this order

When a new repo adopts Chromatic, sequence matters — doing these out of order produces a noisy, untrustworthy setup that then requires a redo. Here's the order and *why* each step depends on the one before it:

1. **Publish.** Get a green Storybook build into Chromatic first, with no gating and no expectations. You need to see that stories render before you can judge anything about them.
2. **Establish and approve baselines.** Every story needs one accepted snapshot before "did anything change" is a meaningful question. Doing this before wiring the gate means the team isn't asked to review a gate that's still 100% new-story noise.
3. **Wire the gate.** Only once baselines exist does "UI Tests" as a required check mean anything — before this, every build would show every story as a firstcapture and the check would be meaningless noise, teaching people to ignore it (see Step 4).
4. **Enable TurboSnap** ([L06](./L06-turbosnap-and-the-snapshot-budget.md)). Do this after the gate is stable, not before — TurboSnap changes *which* stories get captured based on the dependency graph, and you want to be confident the baseline set is trustworthy before you start trusting a diffing shortcut on top of it.
5. **Add modes** ([L08](./L08-modes-and-combinatorics.md)). Modes multiply snapshot count. Add them only once the budget (Step 2) and TurboSnap savings are both understood, so you can predict the cost of each mode you turn on instead of discovering it on next month's invoice.
6. **Adopt UI Review** ([L04](./L04-ui-tests-vs-ui-review.md)) **last.** Chromatic's own guidance is to bring in the human collaboration layer only "once baselines have been approved and UI Tests are green" — asking reviewers to approve intentional design changes on top of a still-noisy, still-failing automated gate just relocates the rubber-stamping problem earlier in the pipeline.

```mermaid
flowchart TD
    P[1. Publish] --> B[2. Establish + approve baselines]
    B --> G[3. Wire the required gate]
    G --> T[4. Enable TurboSnap]
    T --> M[5. Add modes]
    M --> R[6. Adopt UI Review]
```
*Each step assumes the trust built by the one before it — reordering produces noise instead of signal.*

## Produce the artifact

Ship two artifacts, not one:

**1. The policy document** (Step 1's markdown file), checked into the repo, linked from the PR template or CONTRIBUTING guide so it's discoverable without tribal knowledge.

**2. A repo-local runbook for onboarding, ownership handoff, and currency**, e.g. `docs/visual-qa-runbook.md`:

```markdown
# Visual QA Runbook — Storefront Repo

## What a new maintainer must be able to do, unaided
- [ ] Rotate the CHROMATIC_PROJECT_TOKEN and update the CI secret
- [ ] Read .storybook/modes.ts and explain what each mode is for
- [ ] Find and edit the chromatic.config.json (or package.json script) that
      controls --only-changed, --exit-zero-on-changes, --auto-accept-changes
- [ ] Locate the mode registry and know which modes are load-bearing vs. legacy
- [ ] Find this repo's accept policy (docs/visual-qa-policy.md) and the
      escalation contact

## Required docs living in this repo (not in someone's head)
- Token setup instructions (where the secret lives, who can rotate it)
- The Chromatic config file, committed, with comments explaining non-default flags
- The mode registry (.storybook/modes.ts) with a one-line reason per mode
- The accept policy (docs/visual-qa-policy.md)

## Keeping this current
- Storybook and Chromatic both ship frequently. Before assuming last year's
  config still applies, re-read:
  - Storybook's current migration notes for the installed major version
  - The Chromatic CLI's current flag reference
  - This repo's CI docs — see [../testing-in-ci/_index.md](../../testing-in-ci/_index.md)
    and [../quality-assurance/_index.md](../../quality-assurance/_index.md)
- Concretely: Storybook 10.x is ESM-only with a Node 20/22 floor. A config that
  assumed CommonJS or an older Node version will not silently keep working —
  it will fail the next time someone touches CI infrastructure. Don't trust a
  config just because it hasn't been edited; check it against current docs on
  a schedule (e.g. every major Storybook bump).
```

Ownership handoff is not "share the credentials." It's the checklist above, verified by having the incoming maintainer actually walk through each item once while the outgoing owner watches.

## Pitfalls

- **Writing the policy in someone's head instead of in the repo.** If the answer to "does main auto-accept?" lives in one engineer's memory, it isn't policy, it's a single point of failure.
- **Budgeting money and CI time but never reviewer attention.** This is the direct cause of rubber-stamping (Step 4) and it's the single most common gap in real teams' setups.
- **Trying to fix rubber-stamping with a memo.** "Please review more carefully" does not survive contact with a 40-diff Friday backlog. Fix the structural cause: mode matrix size, flake, duplicate stories.
- **Turning on UI Review before UI Tests is green and baselines are trusted.** This just moves the noise into a human-facing review queue earlier, and burns trust in the tool before it's had a chance to prove itself.
- **Claiming visual regression owns the whole test strategy.** It owns pixel-level unintentional change and design/code parity — nothing about business logic, nothing about full user flows. Over-claiming here makes the eventual gaps (a logic bug visual regression was never going to catch) look like a tool failure instead of a scope failure.
- **Applying visual regression to surfaces where it doesn't fit and calling it a retreat to skip it.** Highly dynamic canvas/video/data-driven surfaces will produce diffs on every run regardless of intent — the pixels are *supposed* to differ frame to frame. Fast-churning prototypes will burn through baselines faster than anyone can review them. In both cases the snapshot cost genuinely exceeds the regression risk it buys you. Writing "we deliberately do not run Chromatic against the live chart canvas, because its pixels are expected to differ every render" in the policy document is a scoping decision, not a gap in rigor.
- **Trusting a config that "worked last year."** Storybook and Chromatic both ship real changes on a real cadence — the ESM-only cutover in Storybook 10.0 and its Node 20.19+/22.12+ floor is a concrete example of a change that will break an untouched config the next time infrastructure moves, not because anyone edited it wrong, but because the ground under it moved. Build the habit of checking current docs, not just checking that CI is currently green.
- **Letting the escalation path be "whoever's online."** A disputed denial needs a named owner or rotation, decided before the dispute, or it becomes a political argument instead of a two-minute lookup.

## Terms used

- **Policy document** — the written, checked-in source of truth for what blocks merge, who can accept, what runs on `main`, and how disputes resolve. Not tribal knowledge.
- **Auto-accept-changes** — a Chromatic mode (typically applied on `main`) where new snapshots become the baseline automatically, with no human accept step. Inverts where scrutiny has to happen: if `main` auto-accepts, the PR review *is* the only review that ever occurs.
- **Reviewer attention** — the third, most-often-forgotten line item in a snapshot budget: the finite amount of meaningful human judgment available to look at diffs, distinct from money (snapshot cost) and wall-clock (CI time).
- **Rubber-stamping** — the failure mode where diff volume exceeds reviewable attention, so humans approve without truly evaluating. A systems problem with structural fixes (shrink modes, kill flake, cut duplicate stories), not a discipline problem.
- **Ownership handoff** — the explicit checklist and documentation a new maintainer needs to operate a repo's visual QA setup unaided, verified by walkthrough, not just credential-sharing.
- **Scope boundary** — the explicit statement of what visual regression owns (pixel-level unintentional change, design/code parity) versus what belongs to other test layers, so the tool isn't blamed for gaps it was never meant to cover.

## Going deeper

- [L08 — modes, themes, viewports, locales](./L08-modes-and-combinatorics.md) — the mode matrix you shrink to fix rubber-stamping and to make the snapshot budget predictable.
- [L07 — killing flake at the story level](./L07-killing-flake.md) — the structural fix that keeps every diff worth a reviewer's trust.
- [L06 — TurboSnap and the snapshot budget](./L06-turbosnap-and-the-snapshot-budget.md) — the money/wall-clock side of the budget this lesson adds reviewer attention to.
- [L04 — UI Tests vs UI Review](./L04-ui-tests-vs-ui-review.md) — the two workflows the policy document has to say who owns and when to turn on.
- [L09 — Chromatic as design/code parity](./L09-design-code-parity.md) — the other half of what visual regression owns, alongside regression-catching.
- [../testing-strategy/_index.md](../../testing-strategy/_index.md) — where visual regression's scope boundary connects to the overall test pyramid.
- [../integration-e2e-testing/_index.md](../../integration-e2e-testing/_index.md) — the layer that owns full-flow correctness, which visual regression does not attempt.
- [../testing-in-ci/_index.md](../../testing-in-ci/_index.md) — general CI gating patterns this policy's gate wiring builds on.
- [../quality-assurance/_index.md](../../quality-assurance/_index.md) — the broader QA process this policy document should sit inside of.

<details>
<summary>## Check yourself</summary>

- What's the difference between a check being "advisory" and "required" on a PR, and where should that distinction be written down?
- If `main` runs with `--auto-accept-changes`, when does real scrutiny of a visual change actually have to happen — before or after merge? Why does that matter for how you design the PR-time review?
- Name the three resources in a snapshot budget. Which one is most often left out, and what's the concrete failure that results from leaving it out?
- What is rubber-stamping, and why doesn't "ask reviewers to be more careful" fix it? Name the three structural fixes instead.
- Put these in the correct onboarding order and explain one dependency between adjacent steps: enable TurboSnap, wire the gate, adopt UI Review, publish, add modes, establish baselines.
- Give an example of a surface where you'd deliberately choose not to run visual regression, and explain why that's a scoping decision rather than a gap in rigor.
- What does visual regression own that unit, component, and e2e tests cannot catch — and what does it *not* own that those layers do?
- What must a new maintainer be able to do unaided, and what documents must exist in the repo for that to be possible?
- Why is "the config worked last year" not sufficient grounds for trusting it today, using Storybook 10's ESM-only change as the concrete example?

</details>

## TL;DR

Governing visual QA means writing an actual policy (what blocks, who accepts, what runs on `main`, how disputes escalate), budgeting three resources explicitly — money, wall-clock, and the one teams forget, reviewer attention — and fixing rubber-stamping structurally (shrink modes, kill flake, cut duplicate stories) rather than by asking people to try harder. Visual regression owns pixel-level unintentional change and design/code parity, not the whole test strategy — say so and defer to the test-strategy and e2e guides rather than over-claiming. Onboard new repos in order (publish, baseline, gate, TurboSnap, modes, UI Review) because each step's trust depends on the last. Document ownership so a new maintainer can operate unaided, know when *not* to use visual regression at all, and keep the habit of re-checking current docs rather than trusting a config that merely hasn't broken yet.
