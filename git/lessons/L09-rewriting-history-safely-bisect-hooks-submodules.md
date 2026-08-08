# Rewriting History Safely, Plus Bisect, Hooks, and Submodules

> **Power tools with manners**: rewrite history without breaking teammates, hunt regressions to a single commit, automate quality gates, and vendor other repos with clear eyes.

**Tier:** Expert  ·  **Lesson handle:** Use `git bisect` to pin a bug to a single introducing commit on a seeded history, install a hook that enforces one project rule, and write a short decision memo comparing submodules vs. subtrees for one concrete vendoring scenario — plus demonstrate a safe rewrite using `push --force-with-lease`.

---

## Intuition

Imagine your commit history as a published newspaper archive. Once a newspaper is in the library, you can't quietly swap a page without the librarian noticing — and anyone who already photocopied that page has a version that no longer matches yours. That is exactly the social contract of a shared branch: history is a public record, and rewriting it unilaterally breaks everyone else's copies.

But every journalist has a draft room. Before the edition ships, you can rearrange paragraphs, pull a bad story, or correct a byline. That is what rewriting history on a *private* or *pre-review* branch is: editorial work in the draft room, not revisionism in the archive.

This rung teaches four tools for the draft room and the production floor:

1. **Safe history rewriting** — the mechanics of amend, filter-based rewriting, and the social rule that makes it safe: `--force-with-lease` instead of raw `--force`.
2. **Bisect** — a binary search over your commit history that narrows thousands of commits to exactly one introducing commit in logarithmic time, automatically.
3. **Hooks** — scripts Git calls at specific moments (pre-commit, pre-push, commit-msg, post-receive …) that automate quality enforcement so it cannot be forgotten.
4. **Submodules vs. subtrees** — two strategies for embedding one repository inside another, each with a distinct tradeoff between coupling and autonomy.

Together these fill the gap between "I can use Git day-to-day" and "I can shape, guard, and compose Git repositories at a professional level."

---

## What's Actually Happening

### Rewriting History: What Changes and What Doesn't

Every Git commit is immutable. Its SHA-1 (or SHA-256 in newer repositories) is a hash of its content plus its parent hash, author, message, and tree. Change *anything* and you get a new object with a new hash.

"Rewriting history" means creating a parallel chain of new commits and moving a ref (branch pointer) to the tip of that chain. The old commits are not deleted immediately — they still exist in the object store and in the reflog — but they are no longer reachable from any branch, so Git will eventually garbage-collect them.

This is why rewriting a shared branch is disruptive: your teammate pulled commit `abc123` and their local branch points to it. You rewrite to `def456`. Now when they `git pull`, Git sees diverged histories and either refuses (if they have local commits) or fast-forwards into chaos.

**The team contract for safe rewrites:**

- Rewrite only commits that no colleague has fetched. In practice: commits on a branch that has not yet been force-pushed to shared infrastructure, or a branch under an explicit "rebase before merge" policy.
- When you must force-push, use `--force-with-lease` rather than `--force`. The difference is explained below.
- Communicate. A Slack message ("rebasing `feature/auth` now, pull fresh after") costs ten seconds and prevents an hour of confusion.

### `git commit --amend`

The simplest rewrite: replace the most recent commit with a new one that has a different message, different author, or a different tree (by staging changes before amending).

```bash
# Fix the commit message on the last commit
git commit --amend -m "feat: add JWT validation with expiry check"

# Add a forgotten file to the last commit without changing the message
git add src/auth/token.js
git commit --amend --no-edit
```

Because `--amend` produces a new commit object (new hash), the old commit still lives in the reflog but is no longer the branch tip. If you have already pushed, you will need a force-push. If you haven't pushed yet, amend freely.

### Filter-Based Rewriting: `git filter-repo`

When you need to rewrite many commits — remove a file that was committed by mistake, strip a secret that shouldn't be in history, rename a directory across the entire tree — you need a tool that replays every commit through a transformation.

The modern, recommended tool is **`git filter-repo`** (a third-party script that has largely replaced the built-in `git filter-branch`). It is faster, safer, and harder to misuse. Install it separately (check the project's documentation for the current install method).

Common example — scrub a file from all history:

```bash
git filter-repo --path secrets.env --invert-paths
```

This rewrites every commit in the repository, producing entirely new hashes. After running it, every existing clone is now diverged. You must:

1. Force-push (with lease is less useful here since all hashes change — coordinate with the team first).
2. Ask every teammate to re-clone or carefully re-base their local branches.
3. Rotate any secrets that were exposed. History rewriting is not a substitute for credential rotation.

### `--force-with-lease` vs. `--force`

`git push --force` says: "overwrite the remote branch with my local one, no matter what." If a teammate pushed two commits since your last fetch, you silently destroy their work.

`git push --force-with-lease` says: "overwrite the remote branch only if it still points to the commit I last fetched." It checks your local remote-tracking ref (`origin/feature-branch`) against the actual remote. If someone else pushed in the meantime, the push is rejected and you must fetch first.

```bash
# Safe: fails if someone else pushed since your last fetch
git push --force-with-lease origin feature/auth

# Dangerous: overwrites whatever is there
git push --force origin feature/auth   # use only when you are certain no one else has pushed
```

There is one subtle trap: if you ran `git fetch` recently, your remote-tracking ref is up to date, so `--force-with-lease` will "succeed" even if it's overwriting someone else's work. The lease is only as strong as your most recent fetch. The social layer — talking to teammates — is still required.

### `git bisect`: Binary Search Over History

You have a test suite. A test that passed six weeks ago fails today. There are 400 commits between then and now. `git bisect` finds the exact introducing commit in roughly log₂(400) ≈ 9 steps.

**How it works internally:** bisect maintains a list of commits in the ancestry graph between the known-good and known-bad endpoints. At each step it checkouts the midpoint, you run your test (or let a script do it), and you mark it good or bad. The interval halves. After enough steps, bisect reports the first bad commit.

```bash
# Start a bisect session
git bisect start

# Mark the current state (tip) as bad
git bisect bad

# Mark a known-good commit (a tag, a hash, a relative ref)
git bisect good v2.3.0

# Git checks out the midpoint commit.
# Run your test. Then tell Git the result:
git bisect good    # or:
git bisect bad

# Repeat until Git prints:
# "abc1234 is the first bad commit"

# End the session and return to your original HEAD
git bisect reset
```

**Automating bisect with a script:**

```bash
git bisect start
git bisect bad HEAD
git bisect good v2.3.0

# Provide a script that exits 0 for good, non-zero for bad
git bisect run ./scripts/test-the-thing.sh

# Git will run the script at each midpoint automatically
git bisect reset
```

The script can be anything: `npm test`, `pytest tests/auth_test.py`, a shell one-liner that `grep`s a log file. As long as the exit code is 0 for "good" and non-zero for "bad," bisect handles the rest.

```mermaid
flowchart TD
    Start["git bisect start<br/>git bisect bad HEAD<br/>git bisect good v2.3.0"] --> Checkout["Git checks out the midpoint commit"]
    Checkout --> Run["Run the test<br/>(manually, or via bisect run script)"]
    Run --> Q{"Exit code?"}
    Q -- "0, good" --> MarkGood["git bisect good"]
    Q -- "non-zero, bad" --> MarkBad["git bisect bad"]
    MarkGood --> Q2{"Interval narrowed<br/>to one commit?"}
    MarkBad --> Q2
    Q2 -- No --> Checkout
    Q2 -- Yes --> Report["Git reports the first bad commit"]
    Report --> Reset["git bisect reset"]
```
*Each round halves the candidate range, so 400 commits resolve to one culprit in about nine rounds.*

**One requirement:** the test must be deterministic. Flaky tests will mark commits inconsistently and produce a wrong answer.

**What bisect can't find:** a commit where the bug was introduced as a latent defect and only manifests under a race condition or specific data. Bisect is only as good as your test.

### Hooks: Scripts at the Git Lifecycle Moments

Git hooks are executable scripts (any language, though shell is most portable) that live in `.git/hooks/`. Git calls them at specific moments. If a hook exits non-zero, Git aborts the operation (for most hooks).

**Client-side hooks** (run on the developer's machine):

| Hook | Fires | Common use |
|---|---|---|
| `pre-commit` | Before the commit is created | Lint, format check, secret detection |
| `commit-msg` | After the message is written | Enforce conventional commit format |
| `prepare-commit-msg` | Before the editor opens | Pre-populate message templates |
| `pre-push` | Before `git push` sends data | Run tests, block direct push to main |
| `post-commit` | After commit is created | Notifications (non-blocking) |
| `post-checkout` | After `git checkout` | Set up environment, install deps |

**Server-side hooks** (run on the remote, like GitHub Actions can substitute for some of these):

| Hook | Fires | Common use |
|---|---|---|
| `pre-receive` | Before any ref is updated | Reject force-pushes to protected branches |
| `update` | Before each ref is updated | Per-branch policies |
| `post-receive` | After all refs are updated | Deploy, notify CI |

**Installing a client-side hook:**

```bash
# The hook file must be executable and have no extension
nano .git/hooks/pre-commit
chmod +x .git/hooks/pre-commit
```

Example `pre-commit` hook that blocks commits with `console.log` left in JavaScript files:

```bash
#!/bin/sh
# Block commits that contain console.log in .js files

if git diff --cached --name-only | grep '\.js$' | xargs grep -l 'console\.log' 2>/dev/null; then
  echo "ERROR: Remove console.log statements before committing."
  exit 1
fi

exit 0
```

**The shareability problem:** `.git/hooks/` is not tracked by Git, so hooks don't travel with the repository. Two common solutions:

1. **Commit hooks to a directory** (e.g., `./hooks/` or `.githooks/`) and tell Git to look there:
   ```bash
   git config core.hooksPath .githooks
   ```
   Now the directory is tracked and the config line can be set in a setup script or documented in the README.

2. **Use a hook manager** like Husky (JavaScript ecosystem) or pre-commit (Python-oriented but language-agnostic). These install hooks automatically when developers run the setup step, and the configuration is checked in. Consult each tool's current documentation for the exact setup — the APIs evolve.

**Bypassing hooks:** `git commit --no-verify` skips `pre-commit` and `commit-msg`. This is legitimate in emergencies (broken hook, hotfix urgency) but should never be the default. If your hook causes so much friction that people bypass it routinely, the hook is miscalibrated — either it's too slow, too strict, or checking the wrong thing.

### Submodules vs. Subtrees: Vendoring Another Repository

When your project depends on another repository's source code directly — not a published package, but a raw repo — you have two built-in Git strategies.

#### Git Submodules

A submodule is a pointer: your repository stores a reference to a specific commit in a foreign repository, plus the remote URL. The foreign repo is checked out into a subdirectory but remains an entirely separate Git repository.

```bash
# Add a submodule
git submodule add https://github.com/org/libfoo.git vendor/libfoo

# This creates:
# .gitmodules  — config file listing submodule URLs
# vendor/libfoo/  — directory with its own .git/
```

The `.gitmodules` file itself is plain INI text, tracked like any other file in the repo:

```ini
[submodule "vendor/libfoo"]
	path = vendor/libfoo
	url = https://github.com/org/libfoo.git
	branch = main
```

```bash
# After cloning a repo with submodules, others must run:
git submodule update --init --recursive
```

To update a submodule to a newer commit:

```bash
cd vendor/libfoo
git fetch
git checkout v2.1.0   # pin to the version you want
cd ../..
git add vendor/libfoo
git commit -m "chore: update libfoo to v2.1.0"
```

**Submodule characteristics:**

- The parent repo stores only a commit hash, not the code. The submodule directory is a "gitlink" tree entry pointing at a foreign repo + commit.
- Each developer must explicitly initialize and update submodules. `git clone` alone is not enough.
- The foreign repo retains its full Git identity: you can commit inside it, push to it, run its own workflows.
- Updating the pinned version is a deliberate, explicit action — a conscious upgrade decision.
- Forgetting to push the submodule's commits before pushing the parent is a common footgun: your teammates get a parent that references an unreachable commit.

#### Git Subtrees

A subtree merge imports another repository's history directly into a subdirectory of your repository. The code becomes part of your repo's history.

```bash
# Add the remote once
git remote add libfoo https://github.com/org/libfoo.git
git fetch libfoo

# Merge the foreign repo's history under a prefix
git subtree add --prefix=vendor/libfoo libfoo main --squash
```

The `--squash` flag condenses the foreign repo's history into a single merge commit rather than importing every commit. Without it, `git log` on your repo shows the entire history of the foreign project inline, which is usually noisy.

To pull in upstream updates later:

```bash
git subtree pull --prefix=vendor/libfoo libfoo main --squash
```

**Subtree characteristics:**

- The code lives directly in your repository. `git clone` gives everyone everything, no extra steps.
- Contributors don't need to know it came from another repo at all.
- Contributing changes back upstream requires `git subtree push`, which is possible but awkward.
- The vendor code can drift from upstream — you make changes locally without the discipline of a separate repo.
- History can become noisy if `--squash` is not used.

#### The Decision Memo

Here is the tradeoff matrix in plain language:

| Dimension | Submodule | Subtree |
|---|---|---|
| Onboarding | Requires extra init step | Just `git clone` |
| Upstream coupling | Tight — explicit pin, easy to update | Loose — easy to drift |
| Contributing back | Easy — it's a separate repo | Awkward — requires `git subtree push` |
| History clarity | Parent repo stays clean | Can pollute history without `--squash` |
| Forgetting to push sub | Breaks teammates' builds | Not possible — it's all one repo |
| Monorepo suitability | Poor | Good |

**When to choose submodules:** The foreign code is actively maintained upstream, you care about pinning versions deliberately, and you have infrastructure (CI scripts, a clone command in your README) that handles the init step. Game engines, firmware SDKs, and shared internal libraries across teams fit this shape.

**When to choose subtrees:** Developer simplicity matters more than bidirectional sync. The vendored code is unlikely to be contributed back, or you don't expect to track upstream closely. A single-team monorepo that absorbs a helper library fits this shape.

**A third option worth knowing:** Many modern ecosystems have package managers (npm, cargo, pip, Go modules) that handle vendoring better than either Git strategy for published packages. Use Git submodules or subtrees only when a package manager genuinely isn't an option.

---

## The Workflow (Copy This)

### Part A: Seeded History + Bisect

```bash
# 1. Create a test repo and seed it with a regression
mkdir bisect-demo && cd bisect-demo
git init

# Create a simple script that "passes" initially
cat > check.sh << 'EOF'
#!/bin/sh
# Returns 0 if the magic number is 42, 1 otherwise
value=$(cat number.txt)
[ "$value" = "42" ]
EOF
chmod +x check.sh

# Seed commits: correct → incorrect somewhere in the middle
echo 42 > number.txt && git add . && git commit -m "init: number is 42"
git commit --allow-empty -m "refactor: tidy up constants"
git commit --allow-empty -m "feat: add logging"
echo 43 > number.txt && git add . && git commit -m "feat: adjust number for performance"
git commit --allow-empty -m "chore: update README"
git commit --allow-empty -m "fix: typo in docs"

# 2. Run bisect
git bisect start
git bisect bad HEAD
git bisect good HEAD~5   # or use the hash of the first commit

# 3. Let Git binary-search automatically
git bisect run ./check.sh

# 4. Observe the output — Git names the first bad commit

# 5. Clean up
git bisect reset
```

### Part B: Install a commit-msg Hook

```bash
# Enforce that commit messages start with a type prefix:
# feat|fix|chore|docs|refactor|test|style|perf

mkdir -p .githooks
cat > .githooks/commit-msg << 'EOF'
#!/bin/sh
msg=$(cat "$1")
pattern="^(feat|fix|chore|docs|refactor|test|style|perf)(\(.+\))?: .+"

if ! echo "$msg" | grep -qE "$pattern"; then
  echo "ERROR: Commit message must start with a type prefix."
  echo "       Example: feat: add login endpoint"
  echo "       Allowed types: feat fix chore docs refactor test style perf"
  exit 1
fi
EOF
chmod +x .githooks/commit-msg

# Tell Git to use this directory for hooks
git config core.hooksPath .githooks

# Add and commit the hooks directory so teammates get it
git add .githooks
git commit -m "chore: add commit-msg hook for conventional commits"

# Test it — this should fail:
git commit --allow-empty -m "updated the thing"

# Test it — this should succeed:
git commit --allow-empty -m "chore: updated the thing"
```

### Part C: Safe Force-Push After a Rebase

```bash
# Suppose you have a feature branch that you just rebased
git checkout feature/auth
git rebase main

# Now push safely — fails if someone else pushed since your last fetch
git push --force-with-lease origin feature/auth

# If it fails with "stale info", fetch and decide:
git fetch origin
# Either their commits were accidental and you overwrite (rare),
# or you need to incorporate their changes first.
```

### Part D: Vendoring Decision Memo (Write This Down)

For any real project where you need to vendor a dependency, write one paragraph:

> **Scenario:** [What the foreign repo is]
> **Team size:** [How many people touch it]
> **Update frequency:** [How often you expect to pull upstream changes]
> **Bidirectional needs:** [Will you contribute changes back?]
> **Decision:** submodule | subtree | package manager
> **Rationale:** [One or two sentences]

---

## Produce the Artifact

### Artifact 1: Bisect Session Transcript

Run the seeded history from Part A. Capture the output of `git bisect run`. Paste the terminal transcript. The key line will look like:

```
abc1234 is the first bad commit
commit abc1234
Author: ...
Date:   ...

    feat: adjust number for performance
```

That output is your artifact — the proof that bisect identified the introducing commit.

### Artifact 2: Working commit-msg Hook

Your `.githooks/commit-msg` file from Part B, plus evidence it works: two screenshots or terminal outputs — one failed attempt and one successful commit.

### Artifact 3: Vendoring Decision Memo

Fill in the template from Part D for a real or plausible scenario. Example:

> **Scenario:** Our web app depends on an internal design-system repo (`company/ds-tokens`) maintained by the design team. We need the source files to generate CSS at build time, not a published npm package.
> **Team size:** Our team (5 engineers) consumes it; the design team (3 people) maintains it.
> **Update frequency:** Roughly once per month when the design team cuts a new token release.
> **Bidirectional needs:** No — we only consume, never modify the token source.
> **Decision:** Git submodule, pinned to tagged releases.
> **Rationale:** Explicit version pinning matches our monthly cadence and makes "what version are we on" visible in the commit history. The design team owns the canonical source; we have no need to push changes back. We'll add `git submodule update --init` to our setup script to handle the extra init step.

### Artifact 4: Safe Force-Push

Run an interactive rebase on a local branch (`git rebase -i HEAD~3`), change one commit message, then execute `git push --force-with-lease origin <branch>`. Capture the push output. If the push succeeds without incident, that's the artifact. If it fails (because the remote diverged), capture that too — it's evidence the lease is working.

---

## Pitfalls

### Pitfall 1: Amending a commit that was already pushed

**Symptom:** You `git push` after `--amend` and get "rejected: non-fast-forward."

**Fix:** If this is your own branch and no one else has pulled it, `--force-with-lease` is appropriate. If colleagues have pulled it, apologize, undo the amend (`git reflog` to find the pre-amend hash, `git reset --hard <hash>`), and make a new commit instead.

**Rule:** Once a commit is on a shared branch that others are actively working from, treat it as immutable.

### Pitfall 2: `git filter-repo` without a backup

**Symptom:** You run a history rewrite and realize you destroyed something you needed.

**Fix:** Always make a backup branch or a full clone before running any filter operation.

```bash
git branch backup/pre-filter-rewrite
# Then run filter-repo on your main branch
```

Or clone the whole repo to a temporary directory:

```bash
cp -r myrepo myrepo-backup
```

### Pitfall 3: `--force-with-lease` with a stale fetch

**Symptom:** You ran `git fetch` an hour ago. Your lease check passes. But a teammate pushed 30 minutes ago. You overwrite their commits.

**Fix:** Fetch immediately before force-pushing.

```bash
git fetch origin && git push --force-with-lease origin feature/auth
```

Making these two commands a habit (or a shell alias) closes the window.

### Pitfall 4: Bisect left in a detached HEAD

**Symptom:** You forget to run `git bisect reset` after a session. You're on a detached HEAD pointing at some bisect midpoint. Commits made here are not on any branch.

**Fix:** `git bisect reset` returns you to the branch you were on before `git bisect start`. Always run it. If you forget and make commits in detached HEAD, use `git branch recovery <hash>` to save them before running `git checkout`.

### Pitfall 5: Bisect with a flaky test

**Symptom:** `git bisect run` finishes but points to a commit that obviously didn't introduce the bug, or bisect gets confused and fails.

**Fix:** Your test must be deterministic. For network-dependent or timing-dependent tests, write a synthetic test that exercises only the invariant you care about, not the full system. A good bisect test is a unit test or a simple property check.

### Pitfall 6: Submodule commit not pushed before parent commit

**Symptom:** Teammate clones the repo, runs `git submodule update --init`, and gets a "repository not found" or "object not found" error referencing a hash in the submodule.

**Fix:** Always push the submodule's branch before committing the updated pointer in the parent repo. Add a `pre-push` hook to the parent that checks:

```bash
#!/bin/sh
# Verify all submodule commits exist on their remotes
git submodule foreach 'git push' && exit 0
echo "ERROR: Push submodule changes before pushing the parent." && exit 1
```

### Pitfall 7: Hooks not shared with the team

**Symptom:** Your pre-commit hook catches issues on your machine but teammates commit bad code freely because they never had the hook installed.

**Fix:** Commit hooks to a tracked directory and set `core.hooksPath`. Document the setup step in your contributing guide. If the team is JavaScript-heavy, a hook manager that runs on `npm install` is more ergonomic.

### Pitfall 8: Subtree drift makes upstream sync painful

**Symptom:** You added local modifications to vendored subtree code over months. Now you try to pull an upstream update and get dozens of conflicts.

**Fix:** Treat vendored subtree code as read-only. If you need to patch it, file an issue upstream or fork properly. If you've already drifted, reconcile conflicts carefully — the subtree approach gave you autonomy but now you pay the debt. Going forward, use the package manager if one exists, or switch to a submodule with a fork you control.

### Pitfall 9: Using `--force` out of habit

**Symptom:** You type `--force` because you've always typed it and it's shorter.

**Fix:** Add a shell alias:

```bash
alias gplf='git push --force-with-lease'
```

There are almost no situations where `--force-with-lease` is wrong but `--force` is needed. Train the muscle memory.

### Pitfall 10: filter-repo doesn't fix already-rotated forks

**Symptom:** You removed a secret from history with `filter-repo`, but a GitHub fork still has the old history. The secret is still exposed.

**Fix:** History rewriting only removes the secret from repositories you control and update. Rotate the credential immediately and treat it as compromised. Rewriting history is about preventing future exposure from code clones — it is never a substitute for credential rotation when the exposure window has already occurred.

---

## Terms Used

**`git commit --amend`** — Replace the most recent commit with a new object incorporating staged changes or a new message. Produces a new hash; requires a force-push if the original was already pushed.

**`git filter-repo`** — A third-party tool for rewriting every commit in a repository according to a transformation rule. The recommended replacement for the older `git filter-branch`.

**`--force-with-lease`** — A push flag that refuses to overwrite the remote if it has moved since your last fetch, protecting against accidental destruction of teammates' commits.

**`--force` / `-f`** — A push flag that overwrites the remote branch unconditionally. Dangerous on shared branches; should be replaced by `--force-with-lease` in nearly all situations.

**`git bisect`** — An interactive binary-search session that narrows a regression to the single introducing commit by checking out midpoints and asking you (or a script) to classify each as good or bad.

**`git bisect run <script>`** — The automated form of bisect; runs the given script at each midpoint and uses its exit code as the good/bad signal.

**Hook** — An executable script in `.git/hooks/` (or a configured alternative directory) that Git calls at a specific lifecycle moment. Client-side hooks run locally; server-side hooks run on the remote.

**`pre-commit` hook** — A client-side hook that runs before a commit is recorded. If it exits non-zero, the commit is aborted.

**`commit-msg` hook** — A client-side hook that runs after the commit message is written (or supplied with `-m`). Receives the path to the message file as its first argument. Useful for enforcing message format conventions.

**`pre-push` hook** — A client-side hook that runs before `git push` transmits data. Useful for running a fast test suite or blocking direct pushes to protected branches from the local machine.

**`post-receive` hook** — A server-side hook that runs after the remote has accepted all pushed refs. Commonly used to trigger deployments or notify CI systems.

**`core.hooksPath`** — A Git configuration key that redirects hook lookup from `.git/hooks/` to a custom directory. Allows hooks to be committed to the repository.

**`--no-verify`** — A flag on `git commit` and `git push` that bypasses `pre-commit`, `commit-msg`, and `pre-push` hooks. Legitimate in emergencies; dangerous as a habit.

**Submodule** — A Git mechanism that stores a reference (remote URL + commit hash) to a foreign repository inside a subdirectory of the parent repository. Code is not copied; the foreign repo is checked out separately.

**`.gitmodules`** — The tracked configuration file listing submodule names, paths, and remote URLs.

**`git submodule update --init --recursive`** — The command developers must run after cloning a repo with submodules to actually populate the submodule directories.

**Subtree (git subtree)** — A strategy that imports another repository's content (and optionally its history) directly into a subdirectory of your repository. The code becomes part of your repo's history.

**`--squash` (subtree)** — A flag on `git subtree add` and `git subtree pull` that condenses the foreign repo's history into a single merge commit rather than importing every individual commit.

**Gitlink** — The internal Git tree entry type used to represent a submodule. It stores the submodule's commit hash, not a file tree.

**Garbage collection (`git gc`)** — The Git process that physically removes unreachable objects (commits with no refs pointing to them) from the object store. Unreachable commits are safe for a period defined by the `gc.reflogExpire` configuration before GC removes them.

---

## Going Deeper

### What to Study Next

**Interactive rebase as a prerequisite review:** This lesson assumed you can run `git rebase -i` to squash, reorder, and edit commits (covered in L07). If `--force-with-lease` feels uncomfortable, revisit L07's section on rebase mechanics — the "what gets rewritten and why" section there is the foundation.

**Reflog as your safety net:** If a force-push goes wrong and you lose commits, L08 is the rescue rung. The reflog captures every HEAD movement, including the pre-rewrite state, so recovery is almost always possible.

**Advanced hook tooling:** Hook managers like Husky, lefthook, and pre-commit each have their own configuration schemas. Consult their current documentation rather than relying on any cached summary — the APIs evolve rapidly. The concepts in this lesson are stable; the specific YAML keys are not.

**`git notes`:** A lesser-known mechanism for attaching metadata to commits without rewriting them. Useful for adding CI results, code review annotations, or deployment records to historical commits without changing their hashes.

**BFG Repo Cleaner:** An alternative to `git filter-repo` focused specifically on removing large files and sensitive data. Faster for simple cases, less flexible for complex transformations. Worth knowing by name; read its current documentation before choosing it over `filter-repo`.

**Signing commits and tags:** `git commit -S` and `git tag -s` use GPG (or SSH keys in newer Git versions) to cryptographically sign Git objects. Relevant when you need to verify that commits on a shared branch weren't tampered with after the fact — a companion concern to history rewriting.

### Bridge to L10

This rung gave you the power to reshape, guard, and compose repositories. L10 — the capstone — zooms out from individual Git operations to team-level architecture: how should a ten-person team structure its branches, what merge policy makes history legible for archaeology, and when is trunk-based development better than long-lived feature branches? The commands are the same; the decisions become organizational rather than technical.
