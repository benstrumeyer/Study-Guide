# Team Workflows and Repository Architecture
> **History is a communication artifact**: the right branching model, merge policy, and guardrails depend on your team — not on what the internet argues is "correct."

**Tier:** Master  ·  **Lesson handle:** Author a one-page Git workflow standard for a team: the chosen branching model with its rationale, the integration/merge policy and why, the recovery playbook pointing at the reflog/force-with-lease practices from earlier rungs, and the guardrails (protected branches, required checks) — defensible against the obvious objections.

---

## Intuition

Imagine a newspaper with no editorial process. Every reporter pushes their article directly to the front page at any hour, in any format, with whatever headline they feel like. The individual articles might be excellent. But a reader who opens the paper on Tuesday cannot tell which stories are breaking news, which are corrections, and which were meant for a different section. The archive is useless because nothing is organized by intent.

A Git repository without a workflow is that newspaper. Each commit might be perfectly crafted. But a new engineer trying to understand "why did we build it this way?" or an on-call engineer trying to answer "what changed between last week's deploy and tonight's incident?" will find noise instead of signal.

The capstone insight of this curriculum is that **Git's history is read as often as it is written.** Every merge strategy, every branch naming convention, every CI gate you put in place is a choice about how that history reads six months from now, by someone who wasn't in the room. The "correct" workflow is the one that makes future reading easiest for your specific team under your specific constraints — not the one with the most conference talks about it.

This lesson gives you the vocabulary and the reasoning to make that choice consciously, write it down, and defend it.

---

## What's Actually Happening

### The Three Variables That Drive Every Workflow Decision

Before comparing models, name the three variables that actually determine the right answer:

**1. Team size and coordination cost.**
Three engineers who sit together can talk through conflicts in real time. Thirty engineers distributed across time zones cannot. The model that works for three people will collapse at thirty: too many simultaneous branches, too many long-lived divergences, too many merge conflicts that arrive as surprises. Conversely, the model that handles thirty people can feel like bureaucratic overhead for three.

**2. Release cadence.**
A team that deploys many times per day needs main to always be releasable — no half-finished features, no long-lived stabilization branches. A team that ships a mobile app once per quarter to an app store needs a release branch to receive patches while the next version is in development. These are genuinely different problems.

**3. Review culture.**
Some teams treat every commit to main as sacred and want a linear, curated history where each merge represents a reviewed, intentional unit of work. Others optimize for speed and accept that history will be messy as long as the code is correct. Both are defensible; they require different policies.

Get these three variables wrong and you'll borrow a model that solves someone else's problem.

---

### Model A: Trunk-Based Development (TBD)

In trunk-based development, every engineer integrates to a single shared branch — conventionally called `main` or `trunk` — at least once per day, usually via a short-lived feature branch (hours to a day or two at most) or direct commits for tiny changes. There are no long-lived feature branches.

**The structural guarantee TBD makes:** integration conflicts are discovered small. If your branch diverges from trunk for two hours and you integrate, you have two hours of divergence to reconcile. If you wait two weeks, you have two weeks. The longer the divergence, the harder the conflict — this is not a linear relationship. TBD buys down conflict severity by shortening the integration window.

**The technique that makes TBD work for large features:** *feature flags* (also called feature toggles). Incomplete feature code ships to main behind a flag that is off in production. The flag is flipped when the feature is ready. This means a branch stays short-lived even when the feature takes months, because "ship code" and "activate feature" are decoupled.

**When TBD fits well:**
- Continuous deployment pipelines (deploy on every green main commit)
- Teams with strong automated test coverage that make the CI gate trustworthy
- Small-to-medium teams (roughly under fifty engineers) with good communication norms
- Products where every day of delay has a real cost

**The objection you will hear:** "But if everyone pushes to main, one broken commit breaks everyone." The answer is: yes, which is why CI gates and feature flags are non-negotiable parts of TBD. You accept some coordination cost (keeping main green is a shared responsibility) in exchange for eliminating long merge conflicts. If your CI is slow or your test coverage is weak, TBD will hurt you. Fix those first.

---

### Model B: Feature Branch + Pull Request (GitHub Flow style)

In this model, each unit of work lives on a named branch. When the work is complete, a pull request (PR) opens against main. CI runs; reviewers comment; the author iterates; a reviewer approves; and the branch integrates. Main is only ever touched through this gate.

This is the dominant model in open source and in many product companies because it maps naturally to code review: every change has a corresponding review artifact (the PR) with discussion, iteration, and an explicit approval.

**The structural guarantee this model makes:** main is only ever changed through a human approval gate. No commit lands on main without review. This matters enormously for teams with large surfaces, compliance requirements, or a culture that treats production deployments as significant events.

**The risk this model accumulates:** the longer a PR lives, the larger the divergence from main, and the harder the eventual merge. Teams that open PRs and leave them open for days or weeks end up with the same problem TBD was designed to eliminate. Feature branch + PR works well when the team disciplines itself to keep branches short: open a PR within a day, merge within a day or two of opening.

**When feature branch + PR fits well:**
- Open source projects where contributors are strangers and every change needs review
- Teams with compliance or audit requirements (every change needs a traceable approval)
- Slower-cadence products where "reviewed before it lands" is more important than "lands quickly"
- Teams that ship less frequently and can afford slightly longer branch lifetimes

---

### Model C: Gitflow and Release Branches

Gitflow (popularized by Vincent Driessen) adds a `develop` branch as the integration target, a set of `feature/*` branches that merge into `develop`, `release/*` branches cut from `develop` for stabilization, `hotfix/*` branches cut from `main` for production patches, and `main` representing only production-ready state.

This model was designed for versioned software with scheduled releases — desktop applications, embedded systems, libraries that must support multiple active versions simultaneously. The release branch exists precisely to absorb last-minute fixes while `develop` continues moving forward with the next version's features.

**When Gitflow fits well:**
- Libraries or SDKs that must maintain multiple concurrent release lines (v1.x patches alongside v2.x development)
- Mobile apps where releases go through external review (App Store) and simultaneous hotfixing is a real operational need
- Enterprise software with quarterly or annual release cycles

**The caution:** Gitflow is frequently cargo-culted onto web services and SaaS products that deploy continuously. For a product that deploys to one server whenever CI passes, Gitflow adds coordination overhead (`develop` + `release` branch merges) that provides no benefit. The `develop` branch's only purpose in that context is to slow things down.

---

### The Merge Policy: How Branches Land

The branching model tells you where branches live. The merge policy tells you how they die — how they integrate into the main line. This is the choice most teams make carelessly and regret later.

**Option 1: Merge commit (--no-ff)**

```
git merge --no-ff feature/login-redesign
```

A merge commit has two parents. The DAG records exactly when the branch integrated and which commits came from it. The history is true: it preserves the full story of parallel development. `git log --graph` shows the branch topology.

The tradeoff: the graph can become visually noisy, especially if many short-lived branches integrated in a short window. But "noisy graph" is often overstated as a problem — `git log --merges` filters to only merge commits, and `git log --first-parent` shows only the main-line commits, hiding branch topology. These are tools, not workarounds.

Use merge commits when: you want to be able to answer "what was in this batch of changes?" by examining one merge commit, or when you need to revert an entire feature by reverting one commit.

**Option 2: Rebase and fast-forward (linear history)**

```
git rebase main feature/login-redesign
git checkout main
git merge --ff-only feature/login-redesign
```

The commits from the feature branch are replanted on top of current main, one by one, and then main fast-forwards. The resulting history is a straight line: no branch topology visible.

This is aesthetically clean and makes `git bisect` straightforward because every commit on main is self-contained and independently revertable. The tradeoff is that it rewrites SHAs: the commits on the integrated branch now have different hashes than they did during review (because the parent changed). This is fine — the old SHAs existed on a branch that is now deleted — but it means you cannot use the SHA from a PR description to find the exact commit on main after a rebase-merge.

Use linear/rebase when: your team values a clean `git log` that reads like a changelog and you are comfortable with the SHA rewrite implication.

**Option 3: Squash merge**

```
git merge --squash feature/login-redesign
git commit -m "feat: login redesign (#142)"
```

All commits from the feature branch are collapsed into one new commit on main. The branch's internal history — the "fix typo", "WIP", "address review comment" commits — is discarded. Main sees one atomic commit per feature.

This is the policy that produces the cleanest main-line history but discards the most information. The intermediate commits (which often document the reasoning for specific decisions) are gone unless the branch is preserved somewhere.

Use squash when: your team's branch-level commits are genuinely noisy (work-in-progress commits, typo fixes, "address review" commits) and the individual commits are not meaningful on their own. Teams with strong commit hygiene discipline often find squash unnecessary; teams without it often find squash liberating.

**You must pick one and enforce it.** The worst histories are the ones where different PRs landed with different policies: some as merge commits, some squashed, some rebased. The reader cannot develop a mental model for what a unit of history means.

---

### Protected Branches and CI Gates

Protected branches are the enforcement mechanism for your policy. On most Git platforms (GitHub, GitLab, Bitbucket), you can configure a branch to:

- **Require a passing CI status** before any merge is allowed. If the test suite fails, the merge button is disabled.
- **Require one or more approvals** from designated reviewers before merge.
- **Disallow force pushes.** After a commit is on main, it cannot be rewritten. This protects history integrity.
- **Disallow direct pushes.** All changes must go through the PR process; no one can bypass review by pushing directly.

On GitHub, this policy is a real API resource, not just a checkbox — it can be read and set programmatically:

```json
{
  "required_status_checks": {
    "strict": true,
    "contexts": ["ci/tests", "ci/lint"]
  },
  "enforce_admins": true,
  "required_pull_request_reviews": {
    "required_approving_review_count": 1,
    "dismiss_stale_reviews": true
  },
  "restrictions": null,
  "allow_force_pushes": false,
  "allow_deletions": false
}
```

These are not suggestions. They are the difference between a policy and a wish. A workflow document that says "we always review before merging" but does not enforce it via branch protection will erode under deadline pressure. Someone will push directly to main "just this once" for a hotfix and it will happen again and again.

**Required status checks** deserve a specific call-out. The CI gate is your automated reviewer. It should:
- Run the full test suite
- Run linters and formatters (so reviewers spend time on logic, not style)
- Run any security scanning your stack requires
- Ideally enforce a test-coverage floor (though be careful with coverage-floor ratchets on legacy codebases — set a minimum and raise it deliberately)

The gate should be fast enough that engineers do not go do other work while waiting and lose context. If CI takes forty minutes, engineers will batch up changes to amortize the wait, which creates larger PRs, which creates worse review. Invest in CI speed as a workflow investment, not just an infrastructure investment.

---

### Commit Hygiene as a Team Constraint

Individual commit quality was covered in rung 2. At team scale, you need a *convention* so that every commit reads the same way, regardless of who wrote it.

**Conventional Commits** (conventionalcommits.org — verify the current spec) is a lightweight standard:

```
<type>(<scope>): <short description>

[optional body]

[optional footers: BREAKING CHANGE, Closes #123]
```

Where `type` is one of: `feat`, `fix`, `docs`, `style`, `refactor`, `test`, `chore`, `perf`, `ci`, and so on.

The payoff is that commit history becomes machine-readable. Tools can automatically generate changelogs by filtering `feat:` and `fix:` commits. Semantic versioning can be automated: a `feat:` bumps the minor version; a `BREAKING CHANGE:` footer bumps the major. This is not theoretical — several release automation tools build on this.

Enforcing the convention requires a commit-msg hook (covered in rung 9). Add it to the repository so it runs for every team member on clone:

```
# .git/hooks/commit-msg (or via a hook management tool like Husky or Lefthook)
# Validate that the message matches the Conventional Commits pattern
```

Hook management tools (Husky for Node ecosystems, Lefthook for polyglot repos — verify current options) make hooks shareable without manual `.git/hooks` file management.

---

### The Recovery Playbook for Teams

Rungs 8 and 9 covered individual recovery. At team scale, two additional constraints apply.

**Force-with-lease, never force-push to shared branches.**

From rung 9: `git push --force-with-lease` fails if the remote has commits you have not fetched. This prevents overwriting a colleague's push. `git push --force` does not check — it overwrites blindly.

The rule is simple: `--force` is banned on any branch that another engineer might be watching. `--force-with-lease` is allowed on your own feature branches (which you own). Neither should ever touch `main` in normal operation. Branch protection's "disallow force pushes" setting enforces this for `main` at the platform level.

**The reflog is local; communicate before deleting shared branches.**

The reflog (rung 8) records every HEAD move on your local clone. It does not exist on the remote. If you `git push --force` and overwrite commits on a shared branch, those commits are not in your teammates' reflogs — they are in theirs, if they had fetched them. Recovery from a botched force-push to a shared branch requires:
1. Someone who had fetched the commits before the force-push checks their local reflog
2. They recover the commits and push them back

This is recoverable but disruptive. The reason to ban force-push to shared branches is not "it's impossible to undo" — it is "the recovery requires coordination and wastes everyone's time."

**The incident recovery script:**

When someone reports "I think I lost commits" or "main looks wrong," follow this sequence:

```bash
# 1. Do NOT panic-push anything yet.

# 2. On the affected machine, check the reflog for the last known-good SHA
git reflog --date=iso | head -30

# 3. Identify the SHA before the bad state
git show <good-sha> --stat

# 4. Create a recovery branch from the good SHA — do NOT reset main yet
git checkout -b recovery/<date>-incident <good-sha>

# 5. Get a second pair of eyes to confirm the recovery branch looks right
# git log recovery/<date>-incident

# 6. With confirmation, reset the shared branch (or open a PR from recovery branch)
# Never do this alone under pressure
git push origin recovery/<date>-incident
```

The recovery branch approach is safer than `git reset --hard main <good-sha>` because it creates a new artifact to inspect before making any destructive move. Under pressure, people get the SHA wrong. The extra step costs two minutes and saves hours.

---

## The Workflow (Copy This)

This procedure takes you from "our team has no explicit workflow" to "we have a written, enforced policy." Work through it in order. Steps 1-3 are discovery; steps 4-7 are decision and documentation; steps 8-10 are enforcement.

**1. Audit the current state.**

Before proposing any change, understand what is actually happening:

```bash
# How many active branches exist right now?
git branch -r | wc -l

# How old are the oldest branches? (approximate — looks at last commit date)
git for-each-ref --sort=committerdate refs/remotes/ \
  --format='%(committerdate:short) %(refname:short)' | head -20

# What does the merge history look like? Merge commits or linear?
git log --oneline --graph --merges origin/main | head -30

# How long do branches typically live before merging?
# (Manual inspection, or use a platform API / analytics tool)
```

Write down: typical branch lifetime, whether history is linear or graph-shaped, whether CI is currently blocking merges, and whether direct pushes to main are happening.

**2. Interview the team (even if the team is two people).**

Ask each person:
- What is the most frustrating thing about how we currently use Git?
- Have you ever lost work or caused a problem by accident? What happened?
- When you look at `git log`, does it tell you a useful story?

The answers tell you which problem to solve. "I never know if main is safe to deploy" points toward stricter CI gates. "Merge conflicts are killing us" points toward shorter branch lifetimes or TBD. "I can't understand the history" points toward commit hygiene or squash policy.

**3. Identify your three variables.**

Write down, explicitly:
- Team size: ___
- Release cadence: ___ (per day / per week / per sprint / per quarter)
- Review culture: ___ (speed-first or review-first)

Then choose your primary model: TBD, Feature Branch + PR, or Gitflow/release branches.

**4. Choose your merge policy.**

Given your model:
- TBD → lean toward squash or rebase (keeps the main line readable at high commit frequency)
- Feature Branch + PR (daily-ish merges) → merge commit or squash, team preference
- Gitflow → merge commit (the topology is information you want to preserve)

Write down the policy in one sentence: "We always squash-merge feature branches to main."

**5. Draft your commit convention.**

Adopt Conventional Commits or a simpler in-house convention. Write down the allowed `type` prefixes and one example each. If you adopt Conventional Commits, decide whether you will automate changelog generation (more payoff, more setup).

**6. Set up branch protection on main (and develop, if Gitflow).**

On your Git platform:
- Require PR before merging
- Require at least one reviewer approval (two for teams over twenty engineers)
- Require status checks to pass (list the specific check names)
- Disallow force pushes
- Optionally: require branches to be up to date before merge (prevents "the branch was green in isolation but fails against current main")

**7. Write the one-page workflow standard.**

The artifact is in the next section. Fill it in from your decisions above.

**8. Add commit-msg hook.**

Add a `commit-msg` hook to the repository that validates against your convention. Use a hook manager so it is automatically installed on clone.

**9. Run a team retrospective after thirty days.**

Check:
- Are direct pushes to main still happening? (Check the audit trail on the platform)
- Are PRs staying short (under three days open)?
- Is CI green more often than not?
- Is the history readable?

Adjust policy as needed. The workflow document should be a living document, not a monument.

**10. Document the recovery playbook.**

In the same document, or linked from it: write down the exact commands for the three most common accidents: force-push recovery (section above), accidental commit to main (reset + PR), and deleted branch recovery (`git reflog` on the machine that had the branch). Engineers will read this under stress. Be specific.

---

## Produce the Artifact

Below is the one-page workflow standard template. Copy it, fill in the bracketed sections, and commit it to the repository (conventionally at `CONTRIBUTING.md` or `docs/workflow.md`). The rationale sections are load-bearing — they explain *why* so that a new engineer who disagrees can engage with the reasoning rather than feeling like the rules are arbitrary.

---

```markdown
# [Team Name] Git Workflow Standard
_Last updated: [date] · Owner: [role or person]_

## Branching Model: [Trunk-Based Development / Feature Branch / Gitflow]

**What we do:** [One sentence description: "All work integrates to main via short-lived
feature branches, open for no more than two days, merged through a PR."]

**Why:** [Two to four sentences. Example: "We deploy multiple times per day. Long-lived
branches cause merge conflicts that slow deployment. Keeping branches short forces us
to break work into small, independently deployable units, which also improves review
quality."]

**Branch naming:** `[type]/[short-description]` — e.g., `feat/login-redesign`,
`fix/null-pointer-on-logout`, `chore/upgrade-node-18`.

**Branch lifetime target:** [e.g., "Open a PR within one day of starting work.
Merge within two days of opening the PR. Branches older than five days are stale
and the author should flag a blocker."]

---

## Merge Policy: [Squash / Rebase + FF / Merge Commit]

**What we do:** [One sentence. "We squash-merge all feature branches to main."]

**Why:** [Two to four sentences. Example: "Individual commits on a feature branch
often include work-in-progress and typo-fix commits that are not meaningful at the
main-line level. Squashing produces one commit per feature on main, which makes
git log readable as a changelog and makes revert straightforward. The branch itself
is preserved in the PR for full commit history if needed."]

**Commit message format (on main):** We use Conventional Commits:
`type(scope): description` where type is one of:
`feat`, `fix`, `docs`, `refactor`, `test`, `chore`, `perf`, `ci`.

Example: `feat(auth): add OAuth2 login with Google (#142)`

The commit message on a squash-merge is the PR title. **PR titles must follow
the Conventional Commits format.** The PR title linter enforces this.

---

## Integration Guardrails

**Protected branches:** `main` [and `develop` if Gitflow]
- No direct pushes (all changes via PR)
- No force pushes
- Required approvals: [N]
- Required status checks: [list exact check names, e.g., "ci/tests", "ci/lint"]
- Branch must be up to date before merge: [yes/no + rationale]

**CI gate contract:**
Our CI must pass before any merge. CI runs: [list: unit tests, integration tests,
linter, security scan, etc.]. CI target time: [e.g., "under ten minutes"]. If CI
is taking longer, alert [role] — slow CI is a workflow problem, not just
an infrastructure problem.

---

## Recovery Playbook

**Accidental commit to main (direct push before protection was set up, or
exception granted):**
```bash
# Immediately create a branch from the current state so the work is not lost
git checkout -b recovery/accidental-main-commit
git push origin recovery/accidental-main-commit

# Reset main to before the accidental commit (requires force-with-lease)
git checkout main
git reset --hard HEAD~1        # or to the specific SHA before the accident
git push --force-with-lease origin main

# Open a PR from the recovery branch through normal process
```

**Lost work after a reset or rebase:**
```bash
# Check your local reflog for the pre-reset SHA
git reflog --date=iso | head -20
git checkout -b recovery/lost-work <sha-from-reflog>
git push origin recovery/lost-work
# Then open a PR or cherry-pick as needed
```

**Branch deleted before merge:**
```bash
# On the machine that last had the branch
git reflog --date=iso | grep "checkout: moving from your-branch-name"
# Find the last SHA on that branch, then recover it
git checkout -b recovery/deleted-branch <sha>
git push origin recovery/deleted-branch
```

**Corrupted force-push to a shared branch:**
1. Stop. Do not push anything else.
2. Find a teammate who had fetched the branch before the force-push.
3. Have them: `git checkout -b recovery/force-push-incident <good-sha>`
   and push the recovery branch.
4. With two people confirming the recovery branch is correct, reset the branch.
5. File an incident note so we learn from it.

All recovery operations on shared branches require a second pair of eyes. No solo
hero recovery under pressure.

---

## Common Objections and Responses

**"This is too much process for a small team."**
The branch protection and CI gate take an afternoon to set up. After that, they run
automatically. The process cost is in the setup, not the ongoing operation.

**"We need to move fast; PRs slow us down."**
PRs slow down large, infrequent integrations. Small, frequent PRs with focused
changes are reviewed in minutes, not hours. The goal is not fewer PRs — it is
smaller PRs. If reviews are taking days, that is a culture problem, not a process
problem.

**"Squash loses history."**
The full commit history is preserved in the PR on the platform. Main's history
becomes a summary — one commit per feature — which is what engineers actually
read when triaging a bug or understanding why something changed. Both levels of
history are accessible; they are just separated.

**"Rewriting history with rebase is dangerous."**
On your own feature branch, which no other engineer is building on top of, rebase
is safe. On shared branches, we do not rebase. The rule is: rebase your own branches
before they merge; never rebase after they merge.

---

## Contact

Questions about this policy: [channel or person].
Exceptions (temporary direct push to main, etc.): must be approved by [role]
and documented in [location] within 24 hours.
```

---

## Pitfalls

**Pitfall 1: Choosing a model based on what you've read, not what your team needs.**

Trunk-based development is correct for many continuous-delivery teams. It is also frequently cargo-culted onto teams that are not ready for it — teams with slow CI, weak test coverage, or a culture that has not bought in to feature flags. The result is main being broken often, confidence eroding, and engineers working around the policy with longer-lived branches anyway. Diagnose your team's actual bottleneck before choosing.

*Fix:* Answer the three variables (team size, cadence, review culture) explicitly before deciding. Choose the model that addresses your biggest pain point.

**Pitfall 2: Writing a policy and not enforcing it with tooling.**

"We agreed to always squash-merge" that is not enforced by platform settings will be violated the first time someone is in a hurry. The violation will be defended as an exception, and the exception will become a precedent.

*Fix:* Whatever the policy document says, it must be enforced by branch protection settings and status checks. Policy without enforcement is aspiration.

**Pitfall 3: Setting CI gates but not investing in CI speed.**

A required status check that takes forty-five minutes does not prevent engineers from merging bad code — it just delays them, so they context-switch to other work, forget what they were doing, and write lower-quality review comments on the follow-up. Slow CI also creates pressure to skip it or to find workarounds.

*Fix:* Treat CI speed as a first-class engineering investment. Parallelize where possible. Cache aggressively. Set a target time (ten minutes is a reasonable starting aspiration for most codebases) and alert when it drifts above it.

**Pitfall 4: Squash-merging and then wondering why `git bisect` finds unhelpful commits.**

Squash merging produces atomic commits per feature on main, which is good. But if features are large, each squash commit can represent days of work and hundreds of lines. When `git bisect` lands on that commit, "which line introduced the bug" requires inspecting the entire PR. This erodes the utility of bisect.

*Fix:* The real solution is smaller features, not a different merge policy. If your features are too large to bisect comfortably, that is a signal to break them down. Squash-merge is not the problem; large work units are.

**Pitfall 5: Having a recovery playbook but not practicing it.**

A recovery document that nobody has read under calm conditions will not be followed under crisis conditions. Engineers will panic-push, overwriting more history, making recovery harder.

*Fix:* Run a recovery drill once per quarter. Pick a non-critical branch, deliberately lose some commits, and have a junior engineer follow the playbook to recover them. The drill takes thirty minutes and makes the playbook real.

**Pitfall 6: Treating the workflow document as immutable.**

The document you write today is based on your team's current size, tooling, and culture. All three will change. A workflow frozen at startup size will not serve a team that has grown tenfold. A workflow designed for quarterly releases will not serve a team that moves to continuous deployment.

*Fix:* Schedule a workflow retrospective every six months (put it on the calendar). The retrospective asks: what is the most painful thing about how we use Git right now? Then update the document.

**Pitfall 7: Protecting main but leaving release branches unprotected.**

If you use a release-branch model and the release branches are unprotected, hotfixes and last-minute changes can bypass review. The release branch is, for a moment, your production-bound artifact — it deserves the same scrutiny as main.

*Fix:* Apply branch protection to all branches that represent a deployable state: main, release/*, and develop if using Gitflow.

---

## Terms Used

**trunk-based development (TBD):** A branching model where all engineers integrate to a single shared branch (trunk/main) via short-lived branches, typically within a day. Designed to minimize merge conflict accumulation.

**feature flag / feature toggle:** A configuration switch (usually checked at runtime) that enables or disables a feature without a code deployment. Allows incomplete feature code to exist in main without being active in production.

**merge commit:** A commit with two parents, produced by `git merge --no-ff`. Records the topology of branch development in the DAG.

**squash merge:** An integration strategy where all commits from a branch are collapsed into one new commit on the target branch. Produces a clean linear main but discards intermediate commit history.

**rebase + fast-forward:** An integration strategy where branch commits are replanted on top of current main (rewriting SHAs), then main fast-forwards. Produces a linear history without a merge commit.

**protected branch:** A branch configured at the platform level (GitHub, GitLab, etc.) to require PR, CI, and/or approval before any merge, and to disallow direct or force pushes.

**required status check:** A CI result (test suite, linter, security scan) that must pass before a merge is allowed. Enforced by the platform, not by convention.

**Conventional Commits:** A specification for commit message format that structures messages as `type(scope): description`, enabling automated changelog generation and semantic version bumping.

**hook manager:** A tool (Husky, Lefthook, and others — verify current options) that manages Git hooks as part of the repository, automatically installing them for all team members on clone.

**force-with-lease:** A push flag (`--force-with-lease`) that overwrites a remote branch only if it matches the state you last fetched, preventing accidental overwrite of a colleague's commits.

**Gitflow:** A branching model using long-lived `main`, `develop`, `release/*`, `feature/*`, and `hotfix/*` branches, designed for versioned software with scheduled release cycles.

**GitHub Flow:** An informal name for a simplified model using only main and short-lived feature branches integrated via PR, appropriate for continuous deployment.

**linear history:** A commit graph where every commit on main has exactly one parent — no merge commits visible. Produced by rebase + fast-forward or squash merging.

**DAG (directed acyclic graph):** The underlying data structure of Git history. Commits point to parents; the graph is directed (parent → child is not bidirectional) and acyclic (no commit is its own ancestor). Introduced in rung 4.

**reflog:** A local log of every HEAD movement in your clone. The safety net for recovery operations. Not replicated to the remote. Covered in rung 8.

---

## Going Deeper

**What to study next:**

- **Platform-specific features:** GitHub, GitLab, and Bitbucket each have specific implementations of branch protection, merge queue, auto-merge, and CODEOWNERS files. Read your platform's current documentation — these features evolve quickly.

- **Merge queues:** Some platforms offer a merge queue that serializes PRs and runs CI against the merged result before updating main. This solves the "branch was green in isolation, fails against current main" problem without requiring "branch must be up to date" (which causes rebase churn). If your team hits this problem frequently, investigate merge queues.

- **Semantic release automation:** Tools that read Conventional Commits from your history and automatically compute version numbers, generate changelogs, and publish releases. Once your commit convention is enforced, this is a natural next step.

- **Monorepo tooling:** Large organizations often consolidate multiple services into a single repository (monorepo). Tools like Nx, Turborepo, Bazel, and others (verify current landscape) add build-system awareness to the Git model — running CI only for the packages affected by a given PR. The Git model is the same; the CI configuration is more complex.

- **DORA metrics:** The DevOps Research and Assessment metrics (deployment frequency, lead time for changes, change failure rate, time to restore service) give you a quantitative way to measure whether your workflow is actually improving or harming delivery. If you want to make the case to leadership that your workflow changes are working, learn to measure these.

**Bridge to what comes after this curriculum:**

You have now traveled from "what is a commit?" to "how does a staff engineer set version-control policy for a team?" The next domain is not Git-specific: it is the broader craft of platform engineering — CI/CD pipeline design, infrastructure as code, deployment strategies (blue-green, canary, feature flags at the infrastructure level), and the observability practices that make frequent deployment safe. Git is the foundation; the building on top of it is a delivery platform. The same principle applies: understand the model deeply, then design the system from first principles for your specific team's constraints.

---

_This lesson is part of the "Git — Version Control Deeply" series. Previous: [L09 — Rewriting History Safely, Plus Bisect, Hooks, and Submodules](./L09-rewriting-history-safely-bisect-hooks-submodules.md)._
