# Rung 10 — Designing the Workflow: Fitting Strategy, Policy, and Guardrails to the Team

> **A workflow is a designed system, not a preference**: the branching model, merge policy, conventions, and platform guardrails must be fitted to each other and to your team — then encoded in the platform so they survive the people who designed them.

**Tier:** Master  ·  **Lesson handle:** A one-page Git workflow standard for a specific team: the chosen branching model and merge policy with rationale, the commit/PR/flag conventions, the platform guardrails that encode them, and an incremental migration path from a named broken state to the target — defensible against the obvious objections.

---

## Intuition

Picture a city's building code. Nobody reads it for fun. Most contractors find it annoying. But the building code is not written for the contractor who built the original structure — it is written for the inspector who shows up fifteen years later, for the emergency crew that has to modify load-bearing walls at two in the morning, for the next owner who has no idea what the first owner did. The building code is the crystallized agreement of everyone who ever had to deal with a building that ignored it.

A Git workflow standard is exactly that. It is not written for the senior engineer who already knows the team's rules by osmosis. It is written for the new hire on day two, for the contractor who joins for six weeks, for the team that inherits the repo after a reorg, and — most pressingly — for the automated system (CI, branch protection, CODEOWNERS) that has to enforce the rules when no senior engineer is watching. A workflow that lives only in the memory of a few experienced people is not a workflow at all. It is a rumor.

The master-level skill is not knowing that trunk-based development is good or that squash-merging looks clean. Every intermediate engineer has opinions about those things. The master-level skill is knowing how to reason about the tradeoffs, how to fit them together into a coherent system for a *specific* team with *specific* constraints, how to encode that system so it enforces itself, and how to move a broken team toward it without causing a panic.

This lesson synthesizes every rung of the ladder into one design act: building a workflow from first principles, hardening it into the platform, and migrating off whatever broken state currently exists.

---

## What's actually happening

### The four coupled layers

A Git workflow is not one decision. It is four decisions that constrain each other, and they must be made in the right order because each layer depends on the one above it.

**Layer 1 — Branching model.** This is the architectural frame: how many long-lived branches exist, how long feature branches live before they integrate, and what the promotion path to production looks like. The choices covered in Rung 6 — Git-Flow, GitHub Flow, trunk-based — sit here. The branching model determines the rhythm of integration and the surface area of merge conflicts. A team that integrates weekly has a fundamentally different conflict exposure than one that integrates hourly.

**Layer 2 — Merge policy.** Once you know your branching model, you choose how work moves between branches: merge commit, rebase-and-merge, or squash-merge. This is not aesthetic. It is a decision about what history you need to be able to read, bisect, and revert later. Each option gives you something and takes something away, and the tradeoffs interact with the branching model in non-obvious ways.

**Layer 3 — Conventions.** Given the branching model and merge policy, you define the human-facing rules: what a commit message must look like (Rung 2), what a PR must contain and how large it can be (Rung 3), how feature flags are named and when they are removed (Rung 8). Conventions are the rules that humans follow voluntarily — or that they follow because the platform enforces them, which is why Layer 4 exists.

**Layer 4 — Guardrails.** Platform settings encode the agreement from Layers 1–3 so they do not depend on memory or goodwill. Protected branches, required status checks, required reviews, and CODEOWNERS are the building code's equivalent of a municipal inspector. They turn "we agreed to do this" into "the platform won't let you not do this."

The coupling matters. A team that decides to do trunk-based development (Layer 1) but picks squash-merge (Layer 2) needs to think carefully about bisect granularity (Layer 2 affects Rung 9). A team that writes a commit convention (Layer 3) but doesn't run a linter in CI (Layer 4) will watch the convention decay in six months. A team that adds required reviews (Layer 4) without defining PR size norms (Layer 3) will create a bottleneck where large PRs block on review for days. The layers are a system. You cannot optimize one in isolation.

```mermaid
flowchart TD
    L1["Layer 1 — Branching model"] --> L2["Layer 2 — Merge policy"]
    L2 --> L3["Layer 3 — Conventions"]
    L3 --> L4["Layer 4 — Guardrails"]
```
*Each layer constrains the ones below it, so the design order runs top to bottom.*

---

### Merge policy and what each choice does to history

This deserves depth because it is the most underexplored decision in most teams' workflows, and the one whose costs appear late — not at merge time, but at 11 PM when someone is trying to bisect a regression or revert a bad deploy.

**Merge commit** (`git merge --no-ff`) preserves the full topology of development. When you look at the graph with `git log --graph`, you can see every branch, every parallel track of development, every point where two streams of work met. The merge commit itself carries the authorship of both streams. This is the most faithful historical record. The cost is that the history is non-linear: `git bisect` must navigate a DAG, and `git revert` of a merge commit requires specifying a parent with `-m`, which trips up engineers who haven't done it before. In a team running Git-Flow with long-lived feature branches, merge commits are almost mandatory — without them you lose the ability to see what was in a given release branch. In a team practicing trunk-based development with short-lived branches, merge commits add topology noise with little benefit.

**Rebase-and-merge** takes the commits from the feature branch and replays them onto the tip of the integration branch, producing a linear history with no merge commit. The PR's individual commits appear in the main branch's log in sequence, as if the work had been done directly on trunk. Bisect is fast and straightforward — every commit is atomic and the history is a straight line. Revert of a single commit works exactly as expected. The cost: the replayed commits have new SHAs, so the relationship between the PR branch and the integration branch is severed after merge. If the PR branch's commits were not individually clean and green, a bisect that lands on a mid-PR commit may find a broken state. This option pairs best with strong commit hygiene (Rung 2) and a team that writes atomic commits by habit or by using `add -p`.

**Squash-merge** takes all commits from the PR and collapses them into a single commit on the integration branch. The main branch's history becomes maximally clean: one commit per logical unit of work, with a message you usually write at merge time. The cost is significant and irreversible. The intra-PR commit history — the exploratory commits, the fixup commits, the "got it working" commits — disappears from the main branch permanently (it survives on the PR branch if you don't delete it, but the branch is not the canonical history). If a regression is introduced somewhere in the middle of a large squash-merged PR, bisect will land on that squash commit and tell you "somewhere in this PR" — not "this specific change." For a PR that is small and atomic (as it should be under good conventions), this is a minor loss. For a PR that is large and complex, squash-merge makes bisect nearly useless at the granular level. Squash-merge also breaks `git blame` provenance: the author of every line in a squash commit is the person who merged, not the person who wrote each change. Teams often choose squash-merge because main "looks clean" without realizing they have traded bisect resolution for aesthetics.

The practical guide for choosing:

- Trunk-based + atomic PRs + strong commit hygiene → rebase-and-merge is the most powerful choice; squash-merge is a reasonable fallback if the team cannot maintain atomic commits.
- GitHub Flow with moderate PR size → either rebase-and-merge or squash-merge; choose based on whether you care about intra-PR bisect granularity.
- Git-Flow with long-lived feature and release branches → merge commit is usually right because it preserves the topology you need to understand what was in each release.
- Regulated environments requiring a clear audit trail of who merged what and when → merge commit with required reviews gives you the most legally defensible record.

```mermaid
flowchart TD
    Q1{"Release cadence and branch style?"}
    Q1 -->|"Trunk-based, atomic PRs, strong commit hygiene"| A["Rebase-and-merge<br/>(squash-merge as fallback)"]
    Q1 -->|"GitHub Flow, moderate PR size"| B["Rebase-and-merge or squash-merge"]
    Q1 -->|"Git-Flow, long-lived feature/release branches"| C["Merge commit"]
    Q1 -->|"Regulated, audit trail required"| D["Merge commit + required reviews"]
```
*The same factors that shaped the branching model also decide which merge policy fits.*

Whatever you choose, own the downstream effects. Document them explicitly in your workflow standard so future engineers understand why a squash commit doesn't have granular blame, or why a rebase-and-merge means the branch's SHAs don't appear in main.

---

### Conventions as shared cognitive load reduction

A convention is a decision made once so it does not have to be made again every time. Conventions are only valuable when they are consistent — a half-followed convention is worse than no convention, because it creates the illusion of clarity while actually producing noise.

**Commit format** (Rung 2) is the foundation. An imperative subject line of 72 characters or fewer, a blank line, a body explaining why the change was made and what tradeoffs were accepted. The subject line tells you what changed; the body tells you why it was safe to change it, and what the alternatives were. In a team with a semantic commit convention (like Conventional Commits), the type prefix (`feat:`, `fix:`, `chore:`) enables automated changelog generation and semantic versioning — which is worth the overhead only if the team actually uses those downstream tools. Don't adopt the format without adopting the payoff.

**PR size norms** (Rung 3) are the most powerful lever for review quality and integration speed. A PR that changes more than a few hundred lines of code is almost impossible to review well. The reviewer is context-switching across too much surface area, the review comment thread becomes a negotiation rather than a focused check, and the merge window is wide enough for the main branch to diverge significantly. The norm should be concrete: "PRs should be reviewable in under 30 minutes" is more useful than "keep PRs small" because it is testable. Stacked PRs (a sequence of dependent PRs where each builds on the previous) are a valid tool for large features that cannot be broken into independent units — but they require tooling discipline to rebase correctly as the stack shifts.

**Flag lifecycle discipline** (Rung 8) is the convention that decays fastest without enforcement. Flags that are not retired create a compounding maintenance burden: every new piece of code must be written with awareness of every live flag, and the number of reachable code paths grows exponentially with the number of simultaneously active flags. The convention must include: a maximum flag lifespan per flag type (release flags shorter than experiment flags), a process for flagging flags as stale (a linter, a dashboard, a ticket automatically opened), and explicit ownership of removal. If no one owns the removal, no one removes it.

---

### Guardrails: encoding agreement in the platform

The transition from "we agreed to do this" to "the platform enforces this" is the most important step in a workflow design, and the one most often skipped. Agreement without enforcement is aspirational documentation. The moment a team is under deadline pressure, aspirational documentation is ignored — and once ignored, it is harder to follow next time.

**Protected branches** prevent direct pushes to integration branches. On any major Git platform (GitHub, GitLab, Bitbucket), you can configure a branch as protected so that even repository administrators cannot push to it directly (or must explicitly bypass the protection with an override that is logged). This is the single most impactful guardrail: it forces all changes through the review and CI gate, with no exceptions.

**Required status checks** encode the CI gate. You specify which checks (build, test suite, linter, security scanner) must pass before a PR can be merged. This is where CI maturity becomes load-bearing: if your test suite takes 45 minutes, required checks are a bottleneck that will generate pressure to bypass them or to split work into chunks too small to be meaningful. The target is a CI gate that runs in under 10 minutes for the common case. This is not always achievable immediately — it is a goal to migrate toward, but it determines whether trunk-based development is viable.

**Required reviews** specify how many approvals a PR needs before merge, and optionally from which teams. One required review is the standard floor. Two reviews catch more issues but doubles the review queue load for reviewers. The right number depends on team size, code criticality, and regulatory requirements. A team of three engineers requiring two reviews means no one can merge without two-thirds of the team looking at every PR — which is appropriate for a safety-critical system and suffocating for a fast-moving startup feature team. Be honest about what your team can actually sustain at throughput.

**CODEOWNERS** maps paths in the repository to the GitHub teams or users who must review changes to those paths. It is a form of required review that is scoped to specific areas of the codebase rather than applied uniformly. CODEOWNERS is the right tool for cross-cutting concerns: infrastructure-as-code directories that should always be reviewed by the platform team, API contract files that should always be reviewed by the API owners, security-sensitive directories that require a security reviewer. The cost is maintenance: CODEOWNERS goes stale as ownership changes, and a stale CODEOWNERS file that assigns reviews to departed engineers is a merge blocker that no one knows how to resolve.

The guardrails, taken together, should form a coherent enforcement of the layers above them. Protected branches enforce the branching model. Required checks enforce the CI gate that makes trunk-based development viable. Required reviews enforce the PR review convention. CODEOWNERS enforces ownership of sensitive paths. If a guardrail does not correspond to a decision in Layers 1–3, ask why it exists.

---

### Fitting to real constraints

There is no universally correct workflow. There are workflows that are well-fitted to their context and workflows that are not. The most common mistake is choosing a workflow because it is fashionable — trunk-based development is currently in fashion — without asking whether the team's constraints make it viable.

**Team size** matters primarily for review bandwidth and convention compliance. A team of two or three engineers can maintain complex conventions through shared context; a team of thirty needs machine enforcement. Very large teams (hundreds of engineers) often develop sub-team workflows within a monorepo, where the top-level guardrails apply universally but team-specific CODEOWNERS create sub-workflows within paths.

**Regulatory and audit requirements** can constrain merge policy directly. Some compliance frameworks require that every change to a main branch be associated with an approved ticket, a named reviewer, and a timestamped approval. Merge commits with required reviews create a record that satisfies many of these requirements. Squash-merging with one reviewer does not necessarily. Know your compliance obligations before choosing a merge policy.

**Release cadence** is closely coupled to branching model. A team that releases once a quarter needs long-lived release branches, hardening periods, and a Git-Flow-like structure to manage cherry-picks and hotfixes across active releases. A team that deploys to production ten times a day needs trunk-based development with feature flags because any branching model with long-lived branches creates a collision course with that cadence. A team that releases weekly is in the middle: GitHub Flow (short-lived feature branches off trunk, merge to main triggers deploy) usually fits well.

**Monorepo vs. polyrepo** changes the scope of every guardrail. In a polyrepo, each repository has its own workflow, and a team owns each repository end-to-end. In a monorepo, many teams share one repository, which means CODEOWNERS becomes essential, required checks must be scoped to changed paths rather than running the entire test suite on every PR (otherwise CI costs become prohibitive), and branch naming conventions must encode team ownership. The branching model question also becomes more complex: a monorepo might run trunk-based for product code while a subdirectory of infrastructure code uses a slower review cadence.

**CI maturity** is the single most determinative factor for whether trunk-based development is viable. Trunk-based development with a slow, flaky, or untrusted CI pipeline is not trunk-based development — it is a broken trunk. Engineers stop waiting for CI, bypass the gate when under pressure, and the releasable-trunk property collapses. The investment required to make trunk-based development viable — a fast, reliable test suite, good test coverage, a linter that catches regressions before they reach review, a deploy pipeline that can roll back atomically — is substantial. A team that has not made this investment but mandates trunk-based development will experience more pain than a team that runs GitHub Flow with a slower CI gate. Acknowledge this honestly. Choose the model that fits your current CI maturity and plan a path to the one you want.

---

### Evolution over revolution: moving a team off a broken workflow

Most teams are not starting from a blank slate. They are starting from a broken workflow: a main branch that receives direct pushes, a Jira ticket that is technically a branch name, a feature branch that has been alive for four months, a flag inventory that no one has audited since the product manager who created it left the company, a CI pipeline that takes forty minutes and nobody trusts. The question is not "what is the ideal workflow?" but "how do we move from here to there without destroying productivity?"

The answer is always incremental, reversible steps. Never a big-bang migration.

A big-bang migration ("starting Monday, everyone uses trunk-based development and squash-merge and Conventional Commits") requires every engineer to change their habits simultaneously, creates a window of maximum confusion, and usually fails when the first deadline arrives and the old habits return under pressure. It also produces resentment: engineers who disagree with the new workflow have no path to raise concerns, because the decision was already made and announced.

An incremental migration looks like this: identify the single most painful failure mode in the current workflow. Fix that one thing first. Let the fix stabilize. Then identify the next most painful failure mode.

If the most painful thing is that main breaks constantly because engineers push directly to it, the first step is protecting main and requiring one passing CI check. You do not need to also change the commit convention and the flag policy and the CODEOWNERS on day one. Protect main. Watch what happens. After a sprint, the team has internalized "you cannot push to main directly." Now add the next thing.

If the most painful thing is that PRs are enormous and reviews are perfunctory because no one has time to actually read them, the first step is not to mandate small PRs — mandates without tooling create resentment. The first step is to have a conversation about what makes a reviewable PR, agree on a soft norm, and track PR size as a team metric. Once the team sees its own data, the conversation about hard norms becomes easier.

If the most painful thing is flag debt — dozens of flags with unknown owners and unknown expiry — the first step is an audit, not a deletion. Map every flag, assign a current owner, and set a review date. Delete only the flags that every stakeholder agrees are safe to delete. Build the process for cleanup before you need to use it at scale.

In each case, the migration path has these properties: it starts with diagnosis, it makes one change at a time, each change is reversible (you can un-protect a branch, you can roll back a CI requirement), and the team understands why the change is happening before it happens.

---

### Auditing an unfamiliar team cold

When you join a new team or inherit a repo, you need to diagnose the current workflow before you can improve it. The workflow's real state is not what the wiki says — it is what the graph shows.

Start with the graph: `git log --oneline --graph --all --since=3.months.ago`. This tells you how many long-lived branches exist, how frequently they integrate, what the merge commits look like, and whether the merge policy matches what the docs say. A team that claims to do trunk-based development but has feature branches with dozens of commits that are three months old is not doing trunk-based development.

Check the branch protection settings on the platform. Are there protected branches? What checks are required? Are the required checks actually running and passing, or are they consistently bypassed? A bypass history in GitHub's branch protection audit log is a sign that the guardrails are too heavy, that CI is too slow, or that the culture doesn't support the policy.

Look at CI run times and failure rates. A CI pipeline with a high flake rate (intermittently failing tests unrelated to the change under review) is a CI pipeline that engineers have learned to ignore. This is one of the most corrosive forces in a workflow: once the team learns to re-run CI until it passes rather than investigating failures, the green build loses its meaning.

Look at PR merge latency. How long does a PR sit open from creation to merge? A median latency of more than two days on a team that claims to be agile is a sign of either review bottleneck, PR size problems, or both. Look at the distribution too: a median of one day with a tail of ten days often means most PRs are fine but a small class of large or controversial PRs is rotting in the queue.

Look at flag inventory if the codebase uses flags. How many flags exist? When were they created? Are any of them older than two release cycles? Who owns them?

From these observations, you can name the specific failure modes: "merge hell" (long-lived branches with massive merge conflicts at integration time), "unreviewable PRs" (consistently large PRs that receive LGTM without real review), "stale-flag swamp" (accumulated flag debt that makes every code path conditional), "broken trunk" (main is not always green), "guardrail bypass" (the protection rules are routinely bypassed under pressure). Name the one that is costing the team the most time and start there.

---

## The workflow (copy this)

This is the design process, end to end. It is a sequence of six steps that you can apply to any team.

**Step 1: Inventory the current state.**

Run `git log --oneline --graph --all --since=3.months.ago` on the main repository. Write down: how many long-lived branches exist, the average lifetime of feature branches, how the merge commits look (merge commits, squash commits, or replayed commits?), and whether main is consistently green. Check the platform's branch protection settings. Record what is protected, what checks are required, and whether bypasses exist. List the PR size distribution from the platform's analytics. Record CI median run time and flake rate. List the flag inventory and flag ages.

**Step 2: Name the pain.**

From the inventory, identify the top one or two failure modes that are costing the team the most time or causing the most frustration. Be specific: not "our workflow is bad" but "main breaks twice a week because engineers push directly to it" or "PRs sit open for five days on average because they are too large to review efficiently." You will sequence the migration around these.

**Step 3: Choose branching model and merge policy fitted to your constraints.**

Answer these questions in order:
- What is your release cadence? (Multiple times per day → trunk-based. Weekly or faster → GitHub Flow or trunk-based. Less than weekly or multiple active releases → Git-Flow or release branches.)
- What is your current CI maturity? (Fast, trusted CI → trunk-based is viable. Slow or flaky CI → stabilize CI before mandating trunk-based.)
- Do you have regulatory or audit requirements that constrain your merge record? (If yes → merge commit with required reviews is safest.)
- Are your PRs consistently small and atomic? (If yes → rebase-and-merge maximizes bisect power. If PRs are often large → squash-merge may be acceptable but document the bisect cost.)

Write your choice with rationale. Not "we use squash-merge" but "we use squash-merge because our PRs are consistently reviewed as single logical units and we prioritize a clean main log over intra-PR bisect granularity; we accept that bisect will resolve to the PR level rather than the commit level."

**Step 4: Define conventions.**

Write the commit format rule. Write the PR size norm (in terms of review time or line count, whichever the team will track). Write the flag lifecycle policy: maximum age per flag type, ownership requirement, removal process. Write the branch naming convention if you need one. Each convention should be one sentence that a new engineer can follow without interpretation.

**Step 5: Encode guardrails.**

Translate each convention into a platform setting:
- Protect main (and any other integration branches). Block direct pushes.
- Add required status checks for the CI gate. If CI is not fast enough to be a required check yet, add it as a non-required check and set a target date for making it required as part of the migration.
- Add required review counts appropriate to team size and code criticality.
- Add CODEOWNERS for high-sensitivity paths.
- Add a commit message linter to CI if you are enforcing a commit format.
- Add PR size checks (most platforms support this via a GitHub Action or equivalent).

Document each guardrail with the reason it exists and the convention it encodes.

**Step 6: Write the migration path.**

List the current broken state by name. List the target state by name. Write the sequence of reversible steps from one to the other, ordered from highest pain to lowest. For each step: what changes, what the team needs to do differently, how you will know the step has landed (what does success look like after one sprint?), and what the rollback is if it creates more pain than it resolves.

```mermaid
flowchart TD
    S1["1. Inventory current state"] --> S2["2. Name the pain"]
    S2 --> S3["3. Choose branching model and merge policy"]
    S3 --> S4["4. Define conventions"]
    S4 --> S5["5. Encode guardrails"]
    S5 --> S6["6. Write the migration path"]
```
*Each step depends on the output of the one before it — you can't choose guardrails before conventions exist to enforce.*

---

## Produce the artifact

The one-page workflow standard. Fill this template in for your team.

```markdown
# [Team / Repository Name] — Git Workflow Standard
*Version: [date]. Owner: [name or team]. Last reviewed: [date].*

---

## Branching Model
**Model:** [Trunk-based / GitHub Flow / Git-Flow / other]
**Rationale:** [1–2 sentences: why this model for this team, fitted to release cadence and CI maturity]
**Long-lived branches:** [list: main, develop, release/*, etc. — or "main only"]
**Feature branch lifetime:** [target: e.g., "merge to trunk within 1 working day"]

---

## Merge Policy
**Policy:** [Squash-merge / Rebase-and-merge / Merge commit]
**Rationale:** [1–2 sentences: what this gives us and what we are accepting as the cost]
**Effect on bisect:** [e.g., "bisect resolves to PR granularity, not commit granularity"]
**Effect on revert:** [e.g., "revert a squash commit with `git revert <sha>`; no -m needed"]

---

## Conventions

### Commit Format
[e.g., Imperative subject ≤72 chars. Blank line. Body explains why, not what. Example:]
> feat(auth): reject tokens missing the aud claim
>
> The spec requires aud validation but the prior implementation skipped it.
> Tokens issued by third-party providers were passing unintentionally.

### PR Size Norm
[e.g., "A PR should be reviewable in 30 minutes or less. If larger, split or use stacked PRs."]

### Flag Lifecycle
[e.g., "Release flags: removed within 2 sprints of full rollout. Experiment flags: removed within 4 weeks of conclusion. Owner named in code comment. Removal ticket opened at creation."]

### Branch Naming
[e.g., "[type]/[ticket-id]-[short-description]" or "not enforced"]

---

## Platform Guardrails
| Guardrail | Setting | Reason |
|-----------|---------|--------|
| Protected branch: main | No direct push; bypass requires admin + log entry | Enforces all work through CI + review |
| Required status checks | [list check names] | Defines "green" before merge |
| Required reviews | [N] approvals; [teams] for sensitive paths | Enforces review convention |
| CODEOWNERS | [paths → teams] | Ensures high-sensitivity changes reach right reviewers |
| Commit linter | [CI step name or "not yet"] | Enforces commit format |
| PR size check | [action name or "tracked manually"] | Enforces PR size norm |

---

## Migration Path
**Current broken state:** [name it: e.g., "merge hell — feature branches live 2–4 weeks, frequent large conflicts at integration"]
**Target state:** [name it: e.g., "trunk-based with required CI gate and squash-merge"]

| Step | Change | Success signal | Rollback |
|------|--------|---------------|---------|
| 1 | Protect main; block direct push | Zero direct pushes in one sprint | Un-protect main |
| 2 | Add CI check as required | CI gate blocks at least one bad merge | Remove required check |
| 3 | Set feature branch lifetime target of 1 day | Median branch lifetime < 2 days after 2 sprints | Revert to guidance only |
| 4 | Switch merge policy to squash-merge | PRs merge without conflict; team aware of bisect cost | Revert merge policy setting |
| 5 | Add commit linter to CI | Commit format violations caught before review | Remove linter step |

---

## Objection Handling
**"Squash-merge loses history."** Yes — intra-PR commit history is not preserved on main. We accept this because [reason]. If you need that history, the PR branch is available for [N weeks] after merge.

**"Required CI slows us down."** CI must run in under [N] minutes to not be a bottleneck. Our current target is [N] minutes. If CI consistently exceeds this, we will [investment plan].

**"Small PRs are harder to write than large ones."** True. The skill of decomposing work into reviewable units is a learned one. [Link to internal guide or Rung 3 of this guide].
```

---

## Pitfalls

**Pitfall 1: Choosing a merge policy for aesthetics without owning its bisect and revert cost.**
The tell: the team picks squash-merge because "main looks clean" but has never discussed what happens when a regression bisect lands on a squash commit spanning two hundred lines of change across a dozen files.
Fix: Before finalizing merge policy, walk through a realistic bisect and revert scenario with the team. Write the bisect cost into the workflow standard explicitly: "bisect resolves to PR level, not commit level." Owning the cost means you have weighed it; it does not mean you made the wrong choice.

**Pitfall 2: Squash-merge erasing history the team silently needed.**
The tell: a month after switching to squash-merge, someone is trying to blame a line and discovers the author of every changed line in the squash commit is the person who clicked "merge," not the engineer who wrote the logic.
Fix: If blame provenance matters to your team (it often does in large codebases), this is a hard argument against squash-merge. Document the blame behavior in your workflow standard. Consider rebase-and-merge if individual commit authorship is important for your audit or review practices.

**Pitfall 3: Guardrails so heavy they route around the process.**
The tell: engineers start merging to a secondary integration branch that has no protection, or they request bypass approvals routinely because the required checks are too slow to wait for.
Fix: Every guardrail you add should be accompanied by an honest question: "Can the team sustainably operate under this constraint?" Required checks only work if CI is fast enough that waiting for them is not a daily frustration. Required reviews only work if reviewers have time to actually review. If a guardrail is consistently bypassed, the guardrail is wrong for the context — or the context needs to change (invest in CI speed, add reviewers) before the guardrail is added.

**Pitfall 4: Trunk-based development mandated without CI investment.**
The tell: a manager reads about trunk-based development and announces it at the next all-hands. Within two sprints, main is broken three times because engineers integrating frequently are integrating broken work, and the CI pipeline takes 40 minutes and has a 20% flake rate so no one waits for it.
Fix: Trunk-based development is a lagging indicator of CI maturity, not a leading one. The sequence is: invest in CI speed and reliability, then shorten branch lifetimes, then formalize trunk-based as the model. Never in the other order. If you are mandated to move to trunk-based before CI is ready, be explicit about the risk and make CI investment the first priority.

**Pitfall 5: Big-bang migration that nobody absorbs.**
The tell: the workflow standard is announced on a Friday, the new branch protection rules go live on Monday, and by Wednesday three engineers have submitted bypass requests and two have asked whether the rules apply to hotfixes.
Fix: Sequence the migration as described above — one change at a time, each reversible, with a clear success signal before the next change. Give the team a sprint to internalize each change before adding the next. The goal is behavior change, not rule addition. Rules without behavior change are noise.

**Pitfall 6: A beautiful standard that decays because it was never encoded in the platform.**
The tell: there is a lovely workflow document in Confluence or Notion with forty stars on it, and the actual repository has no branch protection, no required checks, and no CODEOWNERS.
Fix: The workflow document is a description of the platform settings. Every item in the "Conventions" section of the workflow standard should have a corresponding entry in the "Guardrails" section, even if the guardrail is currently "not yet enforced — see migration plan." The standard should be live: whenever the platform settings change, the document updates.

**Pitfall 7: Copying another company's workflow without mapping your constraints.**
The tell: "We should do what [well-known tech company] does — I read their engineering blog."
Fix: The engineering blog describes a workflow that fits that company's constraints: their team size, their CI investment, their release cadence, their regulatory environment. Your constraints are different. Use their workflow as a reference, not a template. The design process in this lesson exists precisely to produce a workflow fitted to your context, not theirs.

---

## Terms used

- **Workflow standard**: A documented and platform-encoded specification of a team's branching model, merge policy, conventions, and guardrails — the building code for collaborative development.
- **Branching model**: The architectural pattern governing how many long-lived branches exist, how long feature branches live, and how work is promoted toward production. Examples: Git-Flow, GitHub Flow, trunk-based development.
- **Merge policy**: The rule for how commits move from a feature branch to an integration branch. The three primary options are merge commit, rebase-and-merge, and squash-merge.
- **Merge commit**: A commit created by `git merge` that joins two branch tips and preserves the full topology of the development history. Requires `-m` flag when reverting.
- **Rebase-and-merge**: A merge strategy that replays the feature branch's commits onto the tip of the integration branch, producing linear history without a merge commit. The replayed commits have new SHAs.
- **Squash-merge**: A merge strategy that collapses all commits from a feature branch into a single commit on the integration branch. Produces the cleanest main log but loses intra-PR commit granularity for bisect and blame.
- **Protected branch**: A branch configured on the hosting platform to reject direct pushes and require that all changes pass through pull requests with specified checks and reviews.
- **Required status check**: A CI check (build, test, lint, etc.) that must pass before a pull request can be merged into a protected branch.
- **Required review**: A platform setting that mandates a minimum number of approvals from specified reviewers before a pull request can be merged.
- **CODEOWNERS**: A file (typically `.github/CODEOWNERS`) that maps repository paths to teams or individuals who are automatically added as required reviewers for pull requests touching those paths.
- **Monorepo**: A version control strategy where multiple projects or services share a single repository. Requires path-scoped CI, careful CODEOWNERS, and branch naming conventions that encode team ownership.
- **Polyrepo**: A version control strategy where each project or service has its own repository. Simplifies per-team workflow autonomy but complicates cross-service changes.
- **CI maturity**: The reliability, speed, and coverage of a team's continuous integration pipeline. High CI maturity (fast, trusted, low flake rate) is a prerequisite for trunk-based development. Low CI maturity makes short-branch integration painful.
- **Commit convention**: A team-agreed format for commit messages, typically specifying structure (subject line, body), mood (imperative), and optionally a type prefix (feat, fix, chore). Enforced via CI linter.
- **Migration path**: A sequenced plan for moving a team from a named broken workflow state to a named target state, using incremental and reversible steps.
- **Guardrails**: Platform-encoded settings that enforce workflow agreements automatically, without depending on human memory or goodwill. Includes protected branches, required checks, required reviews, and CODEOWNERS.

---

## Going deeper

**Read:**
- Your hosting platform's documentation on branch protection rules (GitHub's "protected branches," GitLab's "protected branches and push rules," Bitbucket's "branch restrictions"). These are the concrete levers for Layer 4. Read the full feature set — most teams use only 20% of what is available.
- The DORA research program's findings (summarized in the book *Accelerate* by Forsgren, Humble, and Kim) on the relationship between trunk-based development, short-lived branches, and software delivery performance. This is the closest the field has to empirical grounding for workflow choices. Note the constraints: the findings apply to the contexts studied, not universally.
- Paul Hammant's writing on trunk-based development at trunkbaseddevelopment.com, which is the most thorough practitioner reference for the model and its supporting practices (branch by abstraction, feature flags, ship-day cadences).

**Practice:**
- Audit your current team's repository using the cold-audit process from this lesson: graph, branch protection settings, CI metrics, PR latency, flag inventory. Write down the two most costly failure modes. Draft the first step of the migration path.
- Write a one-page workflow standard for your current team using the template from this lesson. Share it with one senior engineer and two junior engineers. The senior engineer will tell you what you got wrong about the constraints. The junior engineers will tell you what is unclear. Revise based on both.
- Run a retrospective specifically on the workflow: "What in our current Git process slowed you down last sprint?" Collect specific examples, not feelings. Map each example to a layer (branching model, merge policy, conventions, guardrails). The layer with the most examples is where to start.

**Bridge — capstone synthesis:**
This is the top rung of the ladder, and the lesson's loop-back is important: a designed workflow is not a static artifact. It is a living system that only stays alive if every earlier-rung habit is practiced by every engineer on the team. A beautiful workflow standard with protected branches and required CI means nothing if the engineers merging PRs write commit messages that say "fix stuff" (Rung 2), open PRs that are five hundred lines across fourteen files (Rung 3), or never clean up the feature flags they shipped six months ago (Rung 8). The workflow standard describes what the platform enforces; the habits of the team determine whether the platform's enforcement is sufficient or whether it is constantly fighting the current.

The highest-leverage thing a master-level practitioner can do is not design a better workflow document. It is build a team culture in which the earlier-rung habits are internalized to the point that the guardrails feel redundant — where commits are atomic not because a linter checks them but because the engineers understand why atomic commits matter for bisect (Rung 9) and blame and review quality (Rung 3). The guardrails are training wheels that encode current agreements. The goal is a team that no longer needs training wheels — and that updates the workflow standard when the training wheels can be removed.
