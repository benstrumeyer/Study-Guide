# Rung 3 — Pull Requests as the Integration Gate: Reviewable Units of Work

> **The PR is a contract, not a formality**: every line entering shared history passed through human eyes and automated checks — but only if the unit of work was small enough to actually read.

**Tier:** Novice  ·  **Lesson handle:** A large-feature decomposition plan that splits one unreviewable PR into a sequence of small, independently-reviewable and shippable PRs, with a one-line rationale per split and the merge order.

---

## Intuition

Imagine you are a peer reviewer for an academic journal. A researcher submits a paper: eight focused pages, a clear abstract, a methods section you can follow, and a conclusion that maps back to the claims. You read it over a long lunch. You find a methodological flaw in section three and a citation that needs updating. You write useful comments. The paper gets better.

Now imagine a different researcher submits a 400-page manuscript. Same journal, same process. Nominally you are supposed to review it. You skim the abstract. You read the first chapter closely, skim the middle, and glance at the conclusion. You send back two vague comments. You approve it because you have four other papers in your queue, because you cannot hold four hundred pages in your head simultaneously, and because somewhere around page two hundred you stopped believing you could catch anything meaningful anyway. The 400-page manuscript ships with its flaws intact — not because reviewers are lazy, but because cognition has hard limits.

A pull request is peer review for code. The same cognitive physics apply. A reviewer can hold maybe two or three hundred lines of change in their working memory at once — enough to trace the logic, notice the edge case, ask the question that catches the bug. When a PR reaches a thousand lines of diff, the reviewer's brain crosses a threshold. The review stops being intellectual engagement and starts being a scroll. The "LGTM" that comes back is not an endorsement; it is a surrender. The bugs ride through.

This is not a criticism of reviewers. It is a structural observation. The size of the unit of work is the dominant variable in review quality, and it is entirely within the author's control. Everything else — how the description is written, how feedback is handled, what CI checks run — matters, but it all operates in the shadow of that one lever. Small PR, real review. Big PR, rubber stamp.

The pull request (or merge request, as GitLab calls it) is now the near-universal gate through which code enters a shared branch. It is the mechanism by which a team imposes two checks before integration: human review and automated CI. Understanding how it works mechanically, and why size dominates its effectiveness, is the core skill of this rung.

---

## What's actually happening

### The PR as gate: human review plus CI before code enters shared history

A pull request is a proposal. You are saying: "I have made changes on this branch. I would like those changes to enter this other branch. Before they do, I am asking for review." The platform — GitHub, GitLab, Bitbucket, Azure DevOps — gives reviewers a structured interface for reading your diff, leaving comments, and ultimately approving or blocking the merge.

The gate has two sides. The human side is review: one or more teammates read the diff, ask questions, suggest changes, and eventually approve. The automated side is CI: a pipeline runs tests, linters, type checkers, security scanners, and whatever else the team has configured. Only when both sides are satisfied does the merge happen.

```mermaid
flowchart TD
    A[PR opened] --> B{"Human review approved?"}
    A --> C{"CI checks passed?"}
    B -- yes --> D{"Both sides satisfied?"}
    C -- yes --> D
    D -- yes --> E[Merge into base branch]
    D -- no --> F[Blocked, more work needed]
```
*The merge happens only when both the human side and the automated side agree.*

This gate exists independent of what branching model the team uses. A team following Git-Flow has feature branches and release branches and hotfix branches — but every one of those merges can go through a PR. A team doing trunk-based development merges short-lived branches directly to trunk — through a PR. A team with no formal branching model at all, just "everyone branches off main," uses PRs. The PR is not a branching strategy; it is an integration mechanism that sits on top of whatever branching strategy the team has chosen. You will study branching strategies properly at Rung 6. For now, understand that whatever shape the branches take, the PR is the door.

One important nuance: the CI gate is only as good as what it checks. A green build means the automated checks passed. It does not mean the code is correct — it means the tests that exist did not fail. A PR gate with no tests is a gate with no lock. Building the habit of keeping CI green is valuable precisely because CI only pays off when you trust it, and you only trust it when it is always green.

### Base branch, head branch, and the merge-base diff

Every PR involves two branches. The **base branch** is where you want your changes to land — typically `main`, `master`, `develop`, or some integration branch. The **head branch** is the branch carrying your changes — the one you created and pushed.

When a platform renders your PR's diff, it does not simply show you "everything on the head branch." It shows you the changes introduced by the head branch relative to the point where it diverged from the base branch. That divergence point is called the **merge base** — the most recent commit that both branches share in their ancestry.

This matters for a reason that will become very concrete at Rung 4. Imagine your base branch is `main`. You branched off on Monday. It is now Thursday. Since Monday, three other developers have merged work into `main`. The merge base is still Monday's commit. Your diff looks clean — it shows only your changes, computed against the Monday state of the codebase.

```mermaid
sequenceDiagram
    participant Main as main
    participant You as your branch
    Main->>You: Monday, branch created (merge base)
    Note over Main: Three developers merge in, Tuesday through Thursday
    You->>Main: Thursday, diff shown relative to Monday's merge base
```
*The diff looks clean because it is computed against Monday, not against what main actually looks like now.*

But if one of those three developers changed a file you also changed, or introduced a behavior your code depends on, the diff is showing you a fiction: it looks like your changes stand alone, but they will be integrated on top of Thursday's `main`, not Monday's. The risk of conflict — or worse, a silent semantic clash — is real. The platform cannot resolve this for you. Keeping your branch current by regularly bringing in what has landed on main keeps the merge base close to the present and the diff honest. That is the subject of Rung 4. For now, simply notice that the diff you see is always relative to a merge base, and that merge base drifts further from reality the longer your branch lives.

### Why size dominates: the review-quality cliff

There is a rough empirical shape to code review effectiveness as PR size increases, and while the exact numbers vary by team and codebase, the shape is consistent: quality stays reasonably high for small diffs, then falls off sharply once the diff crosses a size threshold that reviewers cannot hold in their heads. The falloff is not gradual. It is a cliff. Below it, reviewers catch real issues. Above it, they predominantly scan for obvious errors and approve.

The mechanism is simple. Code review requires the reviewer to build a mental model of what the code does, compare it to what it should do, and identify discrepancies. Building that mental model takes working memory. Working memory is limited. A 150-line PR changes a bounded region of the codebase. A reviewer can trace every path, notice every edge case, and ask meaningful questions. A 2,000-line PR changes dozens of files across multiple subsystems. No reviewer can hold all of that simultaneously. They focus on what they can understand and approve the rest on faith.

Beyond raw line count, structural complexity matters as much as size. A 500-line PR that introduces one new isolated module is easier to review than a 200-line PR that threads a change through twenty existing files. What reviewers are actually trying to hold in their heads is the scope of change, not just the quantity of text. A well-scoped PR — one that does one logical thing — is reviewable even when it is moderately long. A poorly-scoped PR — one that mixes refactoring with behavior change with dependency upgrades — is hard to review even when it is small, because the reviewer cannot tell what is intentional and what is side-effect.

The practical implication is that the author bears most of the responsibility for review quality. A reviewer cannot make a 3,000-line PR reviewable by being more diligent. The author can make it reviewable by splitting it.

### The description supplies context the diff can't

A diff shows what changed. It cannot show why. It cannot tell the reviewer what alternatives you considered and rejected, what the risk surface is, what they should test manually, or what ticket this work closes. The PR description is where that context lives.

A description-less PR forces the reviewer to reverse-engineer intent from code, which is slow, error-prone, and annoying. An "lgtm" comment on a description-less PR is often not laziness — it is the reviewer covering for the fact that without context, there is nothing meaningful to say.

A good description has a few components. It states what the change does, briefly, in plain language. It explains why — what problem is being solved, or what ticket this closes. It identifies where the risk is: "the migration in `db/migrate/20240510` is irreversible; test on staging before merging." It tells the reviewer how to test: "spin up locally, create an account, and verify that the email confirmation arrives." It notes any known gaps: "I punted on error handling for the edge case in `PaymentService`; that is tracked in #412."

None of this needs to be long. A well-scoped, well-named PR with a description that answers "why" in three sentences and notes the risk in one is immeasurably better than the same code with a blank description field.

### Responding to feedback: conversation chronology vs. clean final history

When a reviewer leaves a comment on your PR, you have a choice about how to address it. The straightforward approach is to make the fix as a new commit on your branch. The conversation thread in the PR interface shows the comment, the new commit, and the reviewer's eventual approval. The chronology is preserved. Anyone reading the PR history after the fact can see what was asked, what changed, and why. This is particularly valuable on teams where PRs function as lightweight decision records.

The alternative is to use `git commit --amend` or interactive rebase to fold the fix into the original commit and force-push the branch. This produces a cleaner final history — the merged commit looks like the fix was there from the start — but it has a cost: any comment threads that referred to specific lines in the original commit are now orphaned, pointing at code that no longer exists. Reviewers who had started to follow the conversation must re-orient.

Whether to prefer clean history or preserved conversation is genuinely team-dependent. Some teams value a pristine commit history in main above all else. Others prefer to see the review conversation intact. Many teams resolve this tension with a third option: **squash-on-merge**. When the platform squashes all the commits in a PR into a single commit at merge time, the intra-PR commit history becomes moot. It never enters the main branch. So the author can commit freely during review — fix, address comment, fix, address another comment — without anyone caring about the intermediate state, because all of those commits will be collapsed into one before they land. If your team uses squash-on-merge, use follow-up commits during review without guilt. If your team prefers rebase-and-merge or a plain merge commit, check what the convention is before force-pushing mid-review.

---

## The workflow (copy this)

1. **Scope before you branch.** Before writing a line of code, ask: "What is the smallest shippable unit here?" If the answer is one coherent change, proceed. If the answer is "there are really three separate changes here," plan three PRs. The PR is easier to scope before you write the code than after.

2. **Branch off the current base.** Create your branch off the latest commit on the integration branch (usually `main`). This gives you the most recent merge base and minimizes the drift problem.

3. **Make atomic, well-named commits as you go.** Even if the team uses squash-on-merge, you benefit from clear commits during development because they help you track your own work and write the PR description later.

4. **Open the PR with a description.** Use the template in the artifact section below. At minimum: what, why, risk, how to test. Link the ticket. If the PR is not ready for review, open it as a **draft PR** — most platforms support this; it signals "I want CI to run and I want a place to track this, but don't review yet."

5. **Check CI before requesting review.** If CI is failing on your own branch, fix it before asking humans to spend time on the PR. A failing CI is a signal the code is not ready; reviewers seeing a red build will (rightly) wait.

6. **Request review explicitly.** Most platforms let you assign reviewers. Do it. "I opened the PR" is not the same as "I asked someone to review it."

7. **Respond to every comment.** Even if you are not making the requested change, acknowledge it. "Good catch, fixed in the follow-up commit" or "I considered this — left a note explaining why I went the other way" are both valid responses. Silence is not.

8. **Keep CI green throughout.** If your base branch has moved and now conflicts with your branch, or if a newly-merged change breaks your tests, resolve this promptly. A PR that sits with a broken CI is a PR that stalls.

9. **Merge per team policy.** Check whether the team uses squash-merge, rebase-and-merge, or merge commits. Follow the policy; consistency in how history is written is the point of having a policy.

10. **Delete the branch after merge.** Most platforms offer this automatically. A merged branch is a historical artifact; leaving it around clutters the branch list and confuses future developers about whether it is active.

---

## Produce the artifact

### PR description template

```markdown
## What

<!-- One paragraph: what does this PR change? Write for someone who hasn't been
     following the ticket. -->

## Why

<!-- Why is this change being made? Link the ticket: Closes #123 -->

## Approach

<!-- Brief note on approach if non-obvious, or alternatives you considered. -->

## Risk

<!-- What could go wrong? What is irreversible? What requires care during deploy?
     If low-risk, say "Low — covered by unit tests." -->

## How to test

<!-- Step-by-step manual verification. Or: "Covered by automated tests; run
     `npm test` locally." -->

## Checklist

- [ ] Tests added or updated
- [ ] CI passing
- [ ] No unrelated changes in this PR
- [ ] Ticket linked
```

---

### Large-feature decomposition plan template

When you are facing a feature that is too large to review as one PR, write a decomposition plan before you branch. The plan has three columns: the PR, a one-line rationale for why this is a separate unit, and any dependencies (what must merge before this can open).

```
Feature: [Name of the feature]
Ticket: #[ticket number]

PR  | Description                                  | Rationale                                      | Depends on
----|----------------------------------------------|------------------------------------------------|------------
1   | Add the data model and migration              | Schema change is independently reviewable and  | —
    |                                               | shippable; nothing else works without it.      |
    |                                               |                                                |
2   | Add the service layer (no UI)                 | Business logic can be reviewed in isolation    | PR 1
    |                                               | and covered by unit tests before UI exists.    |
    |                                               |                                                |
3   | Add the API endpoint                          | Contract can be reviewed and tested with curl  | PR 2
    |                                               | before the frontend is built.                  |
    |                                               |                                                |
4   | Add the frontend component (behind flag)      | UI work is large enough to warrant its own     | PR 3
    |                                               | review; flag lets it ship dark.                |
    |                                               |                                                |
5   | Remove the flag and wire up the full flow     | Final integration PR; small because all the    | PR 4
    |                                               | pieces were already reviewed.                  |

Merge order: 1 → 2 → 3 → 4 → 5
Each PR is independently shippable to production at its merge point.
```

```mermaid
flowchart LR
    P1["PR 1: data model + migration"] --> P2["PR 2: service layer"]
    P2 --> P3["PR 3: API endpoint"]
    P3 --> P4["PR 4: frontend, behind flag"]
    P4 --> P5["PR 5: remove flag, wire up flow"]
```
*Each PR is independently shippable at the point it merges, not just at the end of the chain.*

Fill this plan in before you write code. Adjust the number of rows to fit the feature — there is nothing magic about five. The discipline is in asking, for each row: "Could this ship to production without the rows that follow it, without breaking anything?" If yes, it is a genuine split. If no, rethink the boundary.

---

## Pitfalls

**Pitfall 1: The unreviewable mega-PR**
The tell: your PR has more than roughly 500 lines of diff across more than a handful of files, and the description says something like "implements the new billing system." Reviewers approve it in under ten minutes without a single substantive comment.
Fix: decompose before you code, not after. Writing a decomposition plan as the first artifact of any feature larger than a day's work prevents this. If you have already written a mega-PR, the fix is to split it — which is painful but still worth doing. Most of the time you can cherry-pick or rework the commits into a sequence of smaller branches.

**Pitfall 2: The empty description**
The tell: the description field contains "see title" or is completely blank. Reviewers leave comments asking basic questions about what the PR does or why.
Fix: treat the description as a required artifact, not optional boilerplate. Even two sentences — "This adds email validation to the registration form. Closes #88." — is vastly better than nothing. Blank descriptions signal to reviewers that the author did not think the review was worth their time; reviewers respond in kind.

**Pitfall 3: Mixing refactor and behavior change in one PR**
The tell: your PR renames a module, reorganizes some files, and also adds a new feature. The diff is a wall of green and red in which the actual new behavior is buried. Reviewers cannot tell what is a rename, what is a restructure, and what is new logic.
Fix: refactor-then-feature in sequence. A pure refactoring PR — one that changes no behavior, only structure — is trivially reviewable because the reviewer's only question is "does this change any behavior?" A feature PR on top of a clean refactor is easy to review because there is no noise. Mixed PRs are hard to review because there is no clean signal.

**Pitfall 4: Stacking unrelated changes**
The tell: your PR adds a new feature and also fixes a pre-existing bug you noticed while working, and also upgrades a dependency that was bothering you. Three separate concerns, one PR.
Fix: separate unrelated changes into separate PRs. The bug fix might be urgent and should ship fast — it cannot if it is trapped in a feature PR still awaiting review. The dependency upgrade might introduce a risk worth discussing on its own merits. Bundling them together slows all three down and makes each harder to reason about.

**Pitfall 5: Ignoring or arguing with review comments**
The tell: a reviewer leaves a substantive comment. The author does not respond, or responds with "this is fine as-is" without explanation, or argues at length in the comments rather than making a change and explaining the rationale.
Fix: every comment deserves a reply. "Fixed in the latest commit" is a reply. "I considered this and decided against it because X; happy to discuss" is a reply. Silence or dismissal corrodes the review culture. Even when you disagree, acknowledge the comment and explain your reasoning. That explanation often belongs as a code comment anyway — future readers have the same question the reviewer did.

**Pitfall 6: Force-pushing mid-review and orphaning comment threads**
The tell: a reviewer leaves comments on specific lines. You amend your commits and force-push. The reviewer's comments now point at lines that no longer exist in the same form. They have to re-read the whole diff to find what they were commenting on.
Fix: during active review, add new commits rather than rewriting history. Save the rebase-and-clean-up for after approval, or rely on squash-on-merge to clean up for you at merge time. If your team absolutely requires a clean history and you must rebase, communicate to reviewers before you force-push and be prepared to re-request review on the new version.

---

## Terms used

- **Pull request / merge request** — A proposal to merge one branch (the head branch) into another (the base branch), submitted through a platform interface that enables human review and CI checks before the merge happens. GitHub and Bitbucket call it a pull request; GitLab calls it a merge request. They are the same concept.

- **Base branch** — The branch a PR targets; the branch into which the head branch's commits will be merged if the PR is approved. Typically `main`, `master`, or an integration branch.

- **Head branch** — The branch carrying the proposed changes; the branch the author created and pushed. The diff is computed as: what the head branch introduces relative to the merge base.

- **Merge base** — The most recent common ancestor commit of the base branch and the head branch. The PR diff shows changes on the head branch since this point. As the base branch accumulates new commits, the merge base grows stale.

- **Code review** — The process of a teammate reading a proposed change before it merges, with the goal of catching bugs, improving readability, sharing knowledge, and enforcing standards.

- **LGTM** — "Looks good to me." Shorthand approval in a review comment. When earned by genuine review of a small, well-described PR, it carries weight. When applied reflexively to a large, opaque PR, it is a rubber stamp.

- **CI gate** — The automated pipeline (continuous integration) that runs against a PR — tests, linters, type checks, security scans, etc. — and must pass before merge is allowed. A required CI gate is a status check enforced by the platform.

- **Draft PR** — A PR marked as not-yet-ready-for-review. CI runs, the PR is visible, comments are welcome, but it signals to teammates that formal review has not been requested yet.

- **Stacked PRs** — A pattern in which multiple PRs are opened in a dependency chain: PR 2 is based on PR 1's branch, PR 3 is based on PR 2's branch. Allows parallel review of a sequence of dependent changes. Requires care when any PR in the stack is revised, as subsequent PRs must be rebased.

- **CODEOWNERS** — A file (typically `.github/CODEOWNERS` or similar) that maps paths in the repository to one or more required reviewers. When a PR touches a path with a CODEOWNERS entry, the corresponding owners are automatically added as required reviewers. You will see this more at Rung 10 when discussing guardrails.

- **Squash-merge / squash-on-merge** — A merge strategy in which all commits on the head branch are collapsed into a single new commit before it lands on the base branch. Makes the intra-PR commit history irrelevant to the main branch's history; the author can commit freely during review without polluting the permanent record.

---

## Going deeper

**Read:**
- Look up writing on the "small PR culture" at companies like Google and Meta. Both have published on their internal review tooling and the philosophy behind it — the core insight, across very different codebases and review tools, is the same: small units enable real review.
- Search for writing on "stacked diffs" and tools like Graphite or the older Phabricator workflow. These are systems built explicitly around the idea that a feature should arrive as a sequence of small, reviewable patches — each one landing before the next is reviewed. The workflow is more demanding to manage but produces dramatically cleaner review history.

**Practice:**
- Take the next feature you are about to implement and write a decomposition plan before you branch. Even if you end up merging it all as one PR because the feature is genuinely small, the discipline of asking "what is the smallest shippable unit here?" reshapes how you design code. Features that are easy to split are often features that are well-designed.
- On your next PR, fill out the description template fully, including the risk and how-to-test sections. Notice whether you get different kinds of review comments.

**Bridge to Rung 4 — Keeping a Branch Current:**
A PR's branch doesn't sit still while it waits for review. Your teammates keep merging work into the base branch. The merge base grows stale. The diff starts to lie — showing your changes against a state of the codebase that no longer exists. Conflicts accumulate. The risk of a silent semantic clash rises.

Rung 4 addresses this directly: how to bring your branch back into sync with a moving base branch, and what the two main strategies — rebasing onto the new base, or merging the base into your branch — each do to the shape of history and why the choice matters. The skill you built here (open small, reviewable PRs) and the skill you will build at Rung 4 (keep those PRs current) are the two hands of branch hygiene. One controls the scope of the change; the other controls how long it drifts.
