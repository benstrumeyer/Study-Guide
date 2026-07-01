# Git Workflow & Trunk-Based Development — Integrating Cleanly With a Team — Dictionary

Every term used across the ten lessons of this guide, defined in plain English and sorted roughly alphabetically.

---

- **Ahead/behind/diverged**: Describes the relationship between a local branch and its remote-tracking counterpart. "Ahead" means your local branch has commits the remote does not yet have. "Behind" means the remote has commits your local branch is missing. "Diverged" means both are true simultaneously — each side has commits the other lacks, so a simple fast-forward is impossible.

- **Atomic commit**: A commit that encapsulates exactly one logical change — the smallest unit of work that is coherent on its own, leaves the codebase in a working state, and can be understood, reviewed, or reverted without touching anything else. Atomicity is what makes bisect reliable and blame meaningful.

- **Base branch**: The branch a pull request targets for merging — usually `main` or `trunk`. The base branch defines which history the new work will be appended to, and it is the reference point for generating the diff shown in the PR.

- **Binary search (in bisect)**: The algorithm `git bisect` applies to find a bad commit. Given a known-good and a known-bad commit, bisect checks out the midpoint, you mark it good or bad, and bisect halves the search space again. This means a regression hiding in thousands of commits is found in roughly a dozen steps rather than thousands.

- **Branch by abstraction**: A technique for making large, long-lived changes on trunk without a long-lived feature branch. You introduce an abstraction layer (an interface or seam) over the old code, incrementally migrate callers to the new implementation behind that seam, then remove the old code — all in small commits that land on trunk and stay green throughout.

- **Branch lifetime**: How long a branch lives before it is merged back into the integration branch. Short-lived branches (hours to a day or two) are the hallmark of trunk-based development; long-lived branches (days to weeks) characterize Git-Flow feature branches and carry higher merge-conflict risk.

- **Branch update strategy**: The choice between rebasing your branch onto the latest base branch versus merging the base branch into your branch to keep it current. Each produces different history shapes and different conflict-resolution experiences; the choice is a real trade-off, not a style preference.

- **Branching model**: The named, documented set of rules that govern how branches are created, named, merged, and deleted in a repository. Examples include Git-Flow, GitHub Flow, and trunk-based development. A branching model is a policy, not a Git feature.

- **Build-green definition of resolved**: The standard that a conflict is not truly resolved until the build (compilation, lint, and tests) passes — not merely when conflict markers are removed. Git only verifies that markers are gone; "green build" is the team's definition of correctness.

- **Canary release**: A progressive rollout strategy where a new version is deployed to a small slice of production traffic or users first, monitored for errors or regressions, and then expanded if the metrics look healthy. The name comes from the historical use of canaries in coal mines as early-warning systems.

- **Chesterton's fence**: The principle that you should not remove (or rewrite) something until you understand why it was put there. In a git context, `git blame` and the commit body of the original change are the tools you use to understand why code exists before you touch it.

- **CI gate**: An automated check — typically a continuous integration pipeline — that must pass before a pull request can be merged. A CI gate enforces the team's definition of "green" and prevents broken code from landing on the integration branch.

- **CODEOWNERS**: A file (typically `.github/CODEOWNERS` on GitHub) that maps file paths or glob patterns to the team members or groups who own them. When a PR touches an owned path, those owners are automatically added as required reviewers.

- **Commit body**: The optional text that follows the blank line after a commit's subject line. The body is where you explain *why* the change was made — the reasoning, the context, the alternatives considered — rather than describing what the diff already shows. A good body is a gift to the future reader using `git blame`.

- **Commit convention**: A team agreement on commit message format, often a named standard such as Conventional Commits (`feat:`, `fix:`, `chore:`, etc.). Conventions make changelogs automatable and history scannable at a glance.

- **Commit message**: The full text attached to a commit, consisting of a required subject line and an optional blank line followed by a body. The message is the primary human-readable record of intent in the repository's history.

- **Conflict markers**: The `<<<<<<<`, `=======`, and `>>>>>>>` delimiters Git inserts into a file when it cannot automatically merge two sets of changes. Everything between `<<<<<<<` and `=======` is your version ("ours"); everything between `=======` and `>>>>>>>` is the incoming version ("theirs"). With `diff3` style a third section shows the common ancestor ("base").

- **Continuous integration**: The practice of integrating code changes into a shared branch frequently — ideally multiple times per day — and running automated builds and tests on every integration. CI catches breakage while the context is still fresh and prevents long-lived divergence between developers.

- **Dark launch / ship dark**: Deploying code to production so that it runs (or at minimum is present in the binary) but is invisible to users because it is behind a feature flag that is off. Dark launches let you validate infrastructure, performance, or correctness in the real environment before any user ever sees the feature.

- **Deploy vs release**: Two distinct events. Deploy means putting new code onto production servers. Release means making a feature visible and available to users. Trunk-based development with feature flags decouples these: you can deploy daily while releasing only when the product is ready.

- **Develop branch**: In Git-Flow, the long-lived integration branch that sits between `main` (which tracks production releases) and individual feature branches. Feature branches merge into `develop`; `develop` merges into `main` only at release time. Not present in simpler models like GitHub Flow or trunk-based development.

- **diff3 / zdiff3 conflict style**: A Git configuration option (`merge.conflictstyle = diff3` or `zdiff3`) that adds a third section to conflict markers showing the common ancestor (base) state. Seeing what both sides started from is usually the fastest way to understand what each side intended and how to combine them correctly. `zdiff3` is a newer variant that collapses hunks that did not actually conflict.

- **Divergence**: The state where two branches (or a local branch and its remote) have each accumulated commits the other lacks, meaning their histories have forked from a common ancestor. A diverged pair cannot be reconciled with a fast-forward; it requires either a merge commit or a rebase.

- **Draft pull request**: A pull request explicitly marked as not yet ready for review or merge. Draft PRs allow early visibility, CI feedback, and async discussion without signalling that the author wants a full review. Most platforms block merging a draft without explicit promotion to "ready."

- **Experiment toggle**: A feature flag used to run A/B tests or multivariate experiments, routing different user cohorts to different code paths and measuring the outcome. Unlike release toggles, experiment toggles are designed to be short-lived and data-driven.

- **Fast-forward**: A merge that simply moves a branch pointer forward along a linear chain of commits, because the target branch has no commits that diverged from the source. No merge commit is created. A fast-forward is only possible when the base branch has not advanced since the feature branch was created (or was rebased to the tip).

- **Feature flag / feature toggle**: A conditional in code that gates a feature behind a runtime configuration value, allowing the feature to be enabled or disabled without a deployment. The term "feature flag" and "feature toggle" are used interchangeably; sub-types include release toggles, experiment toggles, ops toggles, kill switches, and permissioning toggles.

- **Fetch**: The Git operation that downloads objects and ref updates from a remote into your local repository without modifying your working tree or current branch. After a fetch, remote-tracking branches (e.g. `origin/main`) are updated; you decide separately whether to merge or rebase.

- **Flag debt**: The accumulated cost of feature flags that have outlived their intended lifespan — flags whose conditions are spread across the codebase, whose intended state (on or off) is unclear, and whose removal requires understanding a tangled history. Flag debt is technical debt of a specific kind.

- **Flag inventory**: The complete list of feature flags currently present in a codebase, along with their state, owner, and intended lifespan. Managing flag inventory is the operational discipline that prevents flag debt from accumulating invisibly.

- **Flag lifespan**: The planned duration a feature flag is expected to exist before being removed. Release toggles should be short-lived (weeks); ops toggles and kill switches may be permanent by design. Assigning a lifespan at creation time is the primary tool for keeping flag inventory clean.

- **force-with-lease**: A safer alternative to `git push --force` that rejects the push if the remote ref has been updated since your last fetch. This prevents you from accidentally overwriting commits pushed by a teammate while you were rebasing. Always prefer `--force-with-lease` over `--force` on shared branches.

- **git add -p (patch mode)**: An interactive mode that splits the working-tree changes in a file into hunks and asks you to stage, skip, or manually edit each one. Patch mode is the primary tool for crafting atomic commits from a messy working tree without discarding any work.

- **git bisect**: A Git subcommand that uses binary search to find the commit that introduced a regression. You mark a known-good and a known-bad commit; bisect checks out the midpoint for you to test; you mark it good or bad; repeat until the culprit is isolated. `bisect run <script>` automates the testing step.

- **bisect run**: An extension of `git bisect` that accepts a shell script or command as the test oracle. Git runs the script at each bisect step and uses its exit code (zero = good, non-zero = bad) to drive the search automatically, requiring no manual intervention per step.

- **git blame**: A Git command that annotates every line of a file with the commit SHA, author, and date of the last change to that line. Used primarily to find the commit (and its body) that explains *why* a line of code exists in its current form, not merely who wrote it.

- **git rerere**: "Reuse recorded resolution." When enabled (`rerere.enabled = true`), Git records how you resolved each conflict. If the same conflict recurs — common when rebasing a long-lived branch repeatedly — Git replays the recorded resolution automatically, saving repeated manual work.

- **Git-Flow**: A branching model with two permanent branches (`main` and `develop`) and three types of short-lived branches (`feature/`, `release/`, `hotfix/`). Suited to projects with discrete version releases and longer integration cycles; less suited to continuous deployment or small teams moving fast.

- **GitHub Flow**: A lightweight branching model where `main` is always deployable and all work happens on short-lived feature branches that are opened as PRs and merged directly into `main` when approved. Popularized by GitHub; simpler than Git-Flow and works well for teams deploying continuously.

- **GitLab Flow**: A branching model that extends GitHub Flow with optional environment branches (`staging`, `production`) or release branches, providing a promotion path for teams that do not deploy main directly to production on every merge.

- **Green build**: A CI pipeline run in which all required automated checks — compilation, lint, unit tests, integration tests, and any other configured steps — pass. "Green" is the team's agreed-upon threshold for a change being safe to merge.

- **Guardrails**: Platform-level or tooling-level enforcements that make workflow rules automatic rather than relying on human memory. Examples include protected branches, required status checks, CODEOWNERS, and merge policies configured in the repository host.

- **Head branch**: The branch being merged *from* in a pull request — the branch that contains the new work. Contrasted with the base branch, which is the branch being merged *into*.

- **History rewrite**: Any operation that changes commit SHAs that have already been pushed to a shared remote — rebases, amends, interactive rebases, filter-branch, or git-filter-repo runs on public commits. History rewrites on shared branches force everyone else to reconcile their local copies and should be treated as coordinated, last-resort operations.

- **Hotfix branch**: In Git-Flow, a short-lived branch cut directly from `main` (the production branch) to patch a critical bug. Hotfix branches bypass `develop` to allow fast production fixes; they are merged back into both `main` and `develop` when complete.

- **Hunk**: A contiguous block of changed lines within a diff. `git add -p` presents changes as hunks; you can stage, skip, split, or manually edit each hunk to compose precise atomic commits.

- **Imperative mood**: The grammatical form used for commit subject lines: "Add login validation," not "Added login validation" or "Adds login validation." The convention mirrors Git's own generated messages ("Merge branch …") and reads as a command applied to the codebase.

- **Integration branch**: The shared branch that all developers target with their pull requests — commonly `main`, `trunk`, or `develop`. The integration branch is the authoritative shared history; its health determines whether the team can deploy at any moment.

- **Integration frequency**: How often a developer's in-progress work is merged into the shared integration branch. High integration frequency (daily or more) is the core discipline of continuous integration and trunk-based development; low frequency is the root cause of large, painful merges.

- **Kill switch**: A feature flag whose sole purpose is to turn off a feature instantly in production if it causes an incident — no gradual rollout, no experiment, just an emergency off switch. Kill switches are typically permanent flags and should be low-latency to evaluate.

- **Linear history**: A commit graph with no merge commits — every commit is a direct ancestor of the next. Linear history is produced by rebase-and-merge or squash-merge policies. It is easier to bisect and read with `git log --oneline` but loses the parallelism information that merge commits record.

- **LGTM**: "Looks good to me." Shorthand used in pull request review comments or approvals to signal that the reviewer approves the change. In many workflows, a set number of LGTM approvals is a required gate before merge.

- **Merge**: The Git operation that combines the histories of two branches. A true merge produces a merge commit with two parents; a fast-forward merge simply moves the pointer. Merging preserves the full topology of parallel development in the commit graph.

- **Merge base**: The most recent common ancestor commit of two branches — the point at which their histories last diverged. Git uses the merge base to compute what each side changed independently, which is the foundation for three-way merge and rebase.

- **Merge commit**: A commit with two (or more) parent commits, produced by a non-fast-forward merge. Merge commits record the fact that two lines of development were joined at a specific point; they are visible in the graph as branch-and-rejoin nodes.

- **Merge conflict**: The situation where Git cannot automatically reconcile changes from two branches because both sides modified the same region of a file (or one deleted a file the other modified). Git pauses the merge and requires a human to resolve the conflict before the operation can complete.

- **Merge policy**: The rule a team enforces for how PRs are merged — merge commit, squash-merge, or rebase-and-merge. Merge policy is the primary knob controlling whether the shared branch has a linear or graph history and how granular individual commits are.

- **Mergetool**: A program or editor integration that presents the ours/base/theirs sections of a conflict side by side, letting you resolve conflicts visually rather than editing raw conflict markers. Examples include vimdiff, VS Code's merge editor, and IntelliJ's three-way diff view.

- **Migration path**: In branch-by-abstraction, the sequence of steps that moves callers from the old implementation to the new one incrementally, each step landing on trunk and staying green. Planning the migration path before starting is what keeps a large change from becoming a big-bang rewrite.

- **Monorepo**: A repository that contains multiple projects, services, or packages. Monorepos centralize history and make cross-cutting changes atomic but require more sophisticated CI and ownership tooling (such as CODEOWNERS and path-scoped CI) to stay manageable at scale.

- **Non-fast-forward rejection**: The error Git returns when you attempt to push to a remote branch whose tip has advanced beyond your local copy. Git refuses because accepting the push would silently discard the remote commits. The fix is to fetch, reconcile, and re-push.

- **Ops toggle**: A feature flag controlled by operators or on-call engineers to adjust system behavior at runtime — throttle a subsystem, disable an expensive query, or change a timeout — without a code deployment. Ops toggles are typically long-lived or permanent.

- **Origin**: The conventional name for the primary remote of a cloned repository. `origin` is set automatically by `git clone`; it is just a name, but most tooling defaults to it. A repository can have multiple remotes with different names.

- **Orphaned commit**: A commit that is no longer reachable from any branch, tag, or other ref. Orphaned commits occur after a rebase or reset moves a branch pointer. Git's garbage collector eventually deletes orphaned commits; the reflog preserves them temporarily.

- **ours / theirs**: The two sides of a conflict as Git labels them. In a merge, "ours" is the branch you are merging *into* (the current `HEAD`) and "theirs" is the branch being merged in. In a rebase, the labels swap: "ours" is the branch being rebased onto (the upstream) and "theirs" is the commit being replayed. This inversion trips up experienced developers.

- **Permissioning toggle**: A feature flag that gates a feature by user identity, role, or account attributes — showing a feature to beta users, internal staff, or specific customers while keeping it off for everyone else. Also called an entitlement flag or user-targeting flag.

- **Pickaxe (log -S/-G)**: A `git log` search mode that finds commits where the count of a given string changed (`-S`, the true pickaxe) or where a line matching a regex was added or removed (`-G`). Useful for tracing when a specific function, constant, or call site was introduced or removed across history.

- **Polyrepo**: An architecture where each service or project lives in its own repository. Polyrepos give teams independent deploy cadences and clear ownership boundaries but make cross-cutting changes more complex, requiring coordinated PRs across multiple repositories.

- **Progressive / percentage rollout**: A feature flag strategy that enables a feature for an incrementally growing percentage of users — for example, 1%, then 5%, then 25%, then 100% — monitoring health metrics at each stage before expanding. Limits blast radius if a problem emerges.

- **Protected branch**: A repository setting that restricts who can push directly to a branch and what must be true before a merge is allowed. Common protections include requiring passing CI, requiring approved reviews, and blocking force pushes. The primary guardrail for keeping the integration branch healthy.

- **Pull**: The Git operation that fetches from a remote and then immediately merges (or, with `--rebase`, rebases) the remote-tracking branch into your current branch. `git pull` is a convenience shorthand for fetch + integrate; understanding the two steps separately prevents surprises.

- **Pull request / merge request**: A platform-level object (not a Git concept) that proposes merging a head branch into a base branch, surfaces the diff for review, collects comments and approvals, and enforces CI gates before merging. GitHub and Bitbucket call it a pull request; GitLab calls it a merge request.

- **Push**: The Git operation that sends your local branch's commits to a remote, advancing the remote's ref. A push is rejected if it is non-fast-forward (the remote has commits you lack), requiring you to fetch and reconcile first.

- **Rebase**: An operation that replays a sequence of commits onto a new base commit, producing new (rewritten) commits with the same changes but different SHAs and a different parent. Rebase produces linear history and avoids merge commits but rewrites history, making it dangerous on commits already pushed to a shared branch.

- **Rebase-and-merge**: A PR merge strategy that replays the head branch's commits one by one onto the tip of the base branch and then fast-forwards, producing linear history without a merge commit. Each original commit is rewritten (new SHA) but kept individually, unlike squash-merge which collapses them into one.

- **Release branch**: In Git-Flow (and GitLab Flow), a branch cut from `develop` when a release is being stabilized. Only bug fixes are committed to the release branch; when stable, it merges into both `main` and `develop`. Absent in trunk-based development and GitHub Flow.

- **Release cadence**: How frequently a team ships software to users. Cadence is a key input to branching model choice: teams shipping multiple times per day tend toward trunk-based development; teams shipping versioned releases tend toward Git-Flow or release-branch models.

- **Release toggle**: A feature flag used to hide an in-progress or finished feature from users until the team decides to release it. Release toggles decouple deploy from release and are intended to be short-lived — removed once the feature is fully rolled out.

- **Releasable trunk**: The property that the main/trunk branch is always in a state that could be deployed to production. Releasability is the central invariant of trunk-based development; it is maintained through small batches, required CI gates, and feature flags that keep unfinished work dark.

- **Remote**: A named reference to another Git repository, typically hosted on a server. Remotes allow you to fetch from and push to other copies of the repository. The most common remote is `origin`, but a repository can reference many remotes (e.g., `upstream` for a fork's source).

- **Remote-tracking branch**: A local reference that records the last known state of a branch on a remote, named as `<remote>/<branch>` (e.g., `origin/main`). Remote-tracking branches are updated by fetch but are read-only; you do not commit directly to them.

- **Required review**: A protected branch rule requiring that one or more humans approve a pull request before it can be merged. Often combined with CODEOWNERS to ensure that the right people — not just any approver — have signed off on changes to sensitive paths.

- **Required status check**: A protected branch rule that prevents merging a pull request until a specific CI check (or set of checks) has passed. Required status checks are the automated half of the merge gate; required reviews are the human half.

- **Revert**: A Git operation that creates a *new* commit that undoes the changes introduced by a previous commit, without rewriting history. Revert is the safe way to undo work on a shared branch; it is the opposite of cherry-pick and leaves a clear audit trail.

- **Semantic conflict**: A class of problem where two changes merge cleanly at the textual level — Git produces no conflict markers — but the combined result is logically broken. For example, one branch renames a function while another adds a call to the old name; the merge succeeds but the build fails. CI is the primary defense.

- **Short-lived branch**: A branch that is opened, developed, and merged within a short window — typically hours to one or two days in trunk-based development. Short-lived branches minimize merge conflicts and integration risk by keeping divergence small.

- **Small batch**: A change sized so that it can be understood, reviewed, and merged in a single short session — typically touching one concern, one service, or one layer. Small batches are the delivery unit of trunk-based development; they are what makes daily integration tractable.

- **Squash-merge**: A PR merge strategy that collapses all commits on the head branch into a single new commit on the base branch, discarding the original commit sequence. Produces a clean linear history at the cost of losing the granular commit story of the branch.

- **Stacked PRs**: A workflow where PR B is based on PR A, which is based on PR C — forming a chain of dependent pull requests, each reviewed and merged in order. Stacked PRs allow incremental review of large changes without waiting for the entire chain to be ready, but require tooling or discipline to rebase cleanly when an earlier PR changes.

- **Staging area / index**: Git's holding area between the working tree and the commit history. Changes must be explicitly staged (added to the index) before a commit captures them. The staging area is what makes `git add -p` possible — you can stage part of your working-tree changes.

- **Subject line**: The first line of a commit message — 50 characters or fewer by convention, written in the imperative mood, with no trailing period. The subject line is what appears in `git log --oneline`, GitHub PR lists, and most tooling; it must stand alone as a self-contained summary.

- **Textual conflict**: A conflict that Git surfaces with conflict markers because both sides modified the same lines. Textual conflicts are the visible kind; they must be resolved before the merge or rebase can complete. Contrast with semantic conflicts, which are invisible to Git.

- **Trunk**: The single shared integration branch in trunk-based development — usually named `main` or `master`. All developers integrate their work here frequently; trunk is the definitive version of the codebase and must be kept releasable at all times.

- **Trunk-based development**: A branching strategy where all developers integrate into a single shared branch (trunk) at least once per day, branches are short-lived, and the trunk is kept perpetually releasable. Feature flags handle work that is not yet ready to expose to users.

- **Upstream**: In the context of a fork, the original repository that your fork was derived from — typically added as a remote named `upstream` so you can pull in changes from the source project. More loosely, "upstream" means the branch or repository that yours is derived from or tracks.

- **Working tree**: The actual files on disk that you edit — the checkout of a particular commit, plus any uncommitted modifications. The working tree is distinct from the staging area (index) and the commit history; `git status` shows the relationship among all three.
