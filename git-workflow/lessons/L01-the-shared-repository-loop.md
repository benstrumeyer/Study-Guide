# Lesson 1 — The Shared Repository Loop: Pull, Commit, Push Without Stepping on Anyone

> **The remote is not a backup**: it is a shared meeting point where two independent histories must be explicitly reconciled before either one can move forward.

**Tier:** Beginner  ·  **Lesson handle:** Simulate a two-person collision — clone a repo twice, push from clone A, commit in clone B, watch B's push get rejected, narrate B's ahead/behind/diverged state, then reconcile without losing either commit.

---

## Intuition

Picture a document that three colleagues need to write together. There are two fundamentally different ways to manage that.

**The email-and-Word-file approach:** Alice writes a draft, emails it to Bob. Bob edits it, emails it back. Meanwhile, Carol asked Alice for the draft too, made her own edits, and emailed *that* back. Now Alice has two inboxes, two diverged files, and a Saturday afternoon of manually patching one document back together — hoping she doesn't accidentally overwrite something. Every person has their own private copy, and reconciliation is a manual, error-prone ceremony that happens at the end.

**The shared-Google-Doc approach:** There is one canonical document in the cloud. Everyone sees the same thing. If Bob and Carol type in the same paragraph at the same time, Google Docs resolves the conflict live, character by character, and both edits survive. Reconciliation is continuous and mostly invisible.

Git is neither of these, and that is exactly the point. The *remote repository* is the shared document — there is one canonical history that everyone treats as truth. But Git does *not* reconcile changes automatically in real time. Instead, it forces you to reconcile explicitly, on your own machine, before your changes are allowed to enter the shared history. That is not a bug; it is the design. Automatic real-time merging works fine for prose but would silently corrupt code. You need to understand what you're combining before you combine it.

So the mental model is: the remote is the shared Google Doc, but every time you want to push a change into it, Git first asks you to download the current state, reconcile any differences on your own machine, prove you haven't lost any history, and *then* it will accept your update.

This reconciliation requirement is why pushes get rejected. It is why `git fetch` exists as a separate command from `git pull`. It is why there is a concept called a "remote-tracking branch." And it is the thread that every other lesson in this guide pulls on. Understand this loop, and almost everything else in Git becomes an instance of it.

---

## What's actually happening

### A remote is just another repo's refs, named

When you run `git clone <url>`, Git copies the entire repository history to your machine and sets up a *remote* — a named pointer to the URL you cloned from. By convention the first remote is called `origin`. That name is completely arbitrary; you could rename it to anything. "Origin" is just a tradition that means "the place this repo came from."

A remote is not magical. It is a small entry in `.git/config` that records a name, a URL, and a set of *refspecs* that describe how remote branch names map to local names. When you interact with `origin`, Git is simply opening a network connection to that URL, speaking the Git protocol, and exchanging objects.

You can have multiple remotes. A fork-based open-source workflow typically has `origin` pointing to your fork and `upstream` pointing to the original project. Both are just named URLs. Neither is inherently authoritative — the "canonical" one is purely a social agreement among the team.

### Remote-tracking branches are your last-fetched snapshot, read-only

After a clone, your local repo contains not just your branches (`main`, `feature-x`, etc.) but also a parallel set of *remote-tracking branches*: `origin/main`, `origin/feature-x`, and so on. These are stored under `.git/refs/remotes/origin/`.

Remote-tracking branches are snapshots. They represent what Git last heard from the remote, the last time you communicated with it. They are *not* live connections. If your colleague pushes three commits to `main` on the remote right now, your `origin/main` does not update automatically. It still points at the same commit it did when you last ran `git fetch` or `git pull`.

This is a crucial distinction that trips up beginners constantly. When you run `git log origin/main`, you are looking at a cached snapshot. It could be hours or days stale. The remote could have moved significantly since then.

Remote-tracking branches are also read-only in a practical sense. You never directly commit to `origin/main`. You can check it out in a detached state, you can inspect it, you can diff against it — but it only updates in one way: by fetching from the remote.

### Fetch downloads and updates origin/* without touching your work

`git fetch origin` opens a connection to `origin`, asks "what do you have that I don't?", downloads any new objects (commits, trees, blobs), and then updates all your remote-tracking branches to point at the new tips. That is all it does. It does not touch your working tree. It does not touch your local `main`. It does not create a merge commit. It does not rebase anything.

This makes `git fetch` the safe way to see reality. You can run it at any time, on any branch, and nothing in your working directory will change. Afterward, you look at the gap between where you are and where the remote is, and you decide what to do.

`git pull` is, by default, shorthand for `git fetch` followed by an automatic integration step — historically a merge, though this default varies by Git version and configuration. The integration step is convenient but it hides what is happening, and it makes decisions on your behalf. Many experienced developers prefer to `git fetch` and then explicitly choose how to integrate, rather than letting `git pull` decide for them.

The distinction matters especially when you're diverged. If you run `git pull` while diverged, Git will automatically create a merge commit that records the reconciliation. That merge commit might be exactly what you want — or it might be clutter in a team that prefers linear history. `git fetch` gives you the information; the decision about how to integrate stays with you.

### Why a push gets rejected: the non-fast-forward case

When you run `git push origin main`, you are asking the remote to advance its `main` pointer from wherever it currently sits to your commit. The remote will only do this if the operation is a *fast-forward* — meaning your commit is a direct descendant of the remote's current tip. In other words: the remote's history is a strict prefix of your history.

If the remote's `main` has moved since your last fetch — because someone else pushed — then your commit is *not* a direct descendant of the remote's current tip. Your histories have diverged. The remote refuses to advance its pointer to your commit, because doing so would silently discard the commits that someone else pushed. The remote has no idea whether you've seen those commits. The safest assumption is that you haven't, so it rejects the push with a message along the lines of:

```
 ! [rejected]        main -> main (non-fast-forward)
hint: Updates were rejected because the remote contains work that you do
hint: not have locally.
```

This rejection is a safety feature. The remote is saying: "I have commits you don't have. Go get them, reconcile, and try again." It is not an error. It is exactly the right behavior. The fix is not to force-push — that would discard your colleague's commits. The fix is to fetch, integrate, and then push the combined result.

```mermaid
sequenceDiagram
    participant Local as Your local main
    participant Remote as origin/main

    Note over Remote: A colleague already pushed
    Local->>Remote: git push origin main
    Remote-->>Local: rejected (non-fast-forward)
    Note over Local: Your commit is not a descendant<br/>of the remote's current tip
```

*The remote refuses to advance because your history and its history have already diverged.*

### Ahead/behind/diverged: reading your position on the spectrum

After you fetch, `git status` gives you a one-line summary of your relationship to the remote-tracking branch. Understanding this line tells you exactly what to do next.

**"Your branch is up to date with 'origin/main'."** Your local `main` and `origin/main` point at the same commit. There is nothing to integrate. You may push freely.

**"Your branch is ahead of 'origin/main' by N commits."** You have N commits that the remote doesn't have, and the remote has nothing you don't have. The remote's history is a strict prefix of yours. A push will fast-forward the remote and will be accepted without drama.

**"Your branch is behind 'origin/main' by N commits."** The remote has N commits you don't have, and you have nothing that the remote doesn't have. You haven't committed anything new. You need to integrate those remote commits — pull, rebase, or merge — before you have anything worth pushing.

**"Your branch and 'origin/main' have diverged, and have M and N different commits each, respectively."** Both you and the remote have commits the other doesn't have. This is the full collision scenario. You must fetch (if you haven't), integrate the remote's commits into your history, and only then push. The push will succeed as a fast-forward of the newly merged or rebased result.

Diverged is not a disaster. It is the normal, expected state when two people are working in the same repo. The workflow below walks you through it step by step.

```mermaid
flowchart TD
    A["git fetch origin"] --> B["git status"]
    B --> C{"Your branch is..."}
    C -->|"up to date"| D["push freely"]
    C -->|"ahead by N"| D
    C -->|"behind by N"| E["integrate remote's commits<br/>(rebase or merge)"]
    C -->|"diverged (M and N)"| E
    E --> F["git push origin main"]
```

*Only two of the four positions let you push immediately, the other two require integrating first.*

---

## The workflow (copy this)

This is the everyday loop. Follow it every time you're about to push.

1. **Fetch to see reality.**

   ```bash
   git fetch origin
   ```

   This downloads any new commits from the remote and updates `origin/main` (and any other remote-tracking branches) to their current state. Your working tree is untouched.

2. **Read your position.**

   ```bash
   git status
   ```

   Read the "Your branch is..." line. This tells you whether you're up to date, ahead, behind, or diverged.

   You can also see the commits you have that the remote doesn't, and vice versa:

   ```bash
   git log origin/main..HEAD          # commits you have, remote doesn't
   git log HEAD..origin/main          # commits remote has, you don't
   ```

3. **If you are behind or diverged, integrate the remote's commits.**

   Choose one of:

   ```bash
   git rebase origin/main             # preferred on most trunk-based teams
   # or
   git merge origin/main              # creates a merge commit; explicit but noisy
   ```

   If conflicts arise during the rebase or merge, Git will pause and tell you which files have conflicts. Open the files, resolve the markers, `git add` the resolved files, then continue:

   ```bash
   git rebase --continue              # after resolving conflicts in a rebase
   # or
   git merge --continue               # after resolving conflicts in a merge
   ```

   Rung 4 covers the rebase-vs-merge trade-off in depth. For now, either works.

4. **Make your changes, stage, and commit.**

   ```bash
   git add <files>
   git commit -m "your message here"
   ```

   Or, if you already committed before fetching (the diverged scenario), you've already done this step — your commits exist locally, you just integrated the remote's commits on top of or below them in step 3.

5. **Push.**

   ```bash
   git push origin main
   ```

   Because you integrated in step 3, your local `main` is now a direct descendant of `origin/main`. The push fast-forwards the remote. Accepted.

6. **If the push is still rejected:** you raced someone. Someone else pushed between your fetch and your push. Go back to step 1. This is uncommon but normal. The loop is cheap to run again.

**What to absolutely not do when push is rejected:** do not run `git push --force`. On a shared branch, force-pushing replaces the remote's history with yours, destroying commits your colleagues pushed. Other people's local repos will be in a broken, inconsistent state. This is one of the genuinely catastrophic mistakes in Git. The fix for a rejected push is always to integrate, never to force.

---

## Produce the artifact

Below is the two-clone collision walkthrough — a fenced command sequence you can run on any machine to see the whole scenario play out in your own terminal — followed by a cheat-sheet you can keep open while you work.

```mermaid
sequenceDiagram
    participant Alice as Clone A (Alice)
    participant Remote as origin
    participant Bob as Clone B (Bob)

    Alice->>Remote: push, Add Alice's notes
    Remote-->>Bob: clone (has Alice's first commit)
    Alice->>Remote: push, Expand Alice's notes
    Bob->>Bob: commit, Add Bob's notes (no fetch)
    Bob->>Remote: push origin main
    Remote-->>Bob: rejected (non-fast-forward)
    Bob->>Remote: fetch origin
    Bob->>Bob: rebase origin/main
    Bob->>Remote: push origin main
    Remote-->>Bob: accepted (fast-forward)
```

*Bob's push fails because he never fetched Alice's second commit, fetching and rebasing puts him back on a fast-forward path.*

### Two-clone collision walkthrough

```bash
# ── SETUP: create a bare remote on your local machine ──────────────────────
mkdir /tmp/shared-remote
cd /tmp/shared-remote
git init --bare
# A bare repo is just the .git directory, no working tree. Perfect for simulating a remote.

# ── PERSON A: clone and make the first commit ───────────────────────────────
cd /tmp
git clone /tmp/shared-remote clone-a
cd /tmp/clone-a
echo "Hello from Alice" > notes.txt
git add notes.txt
git commit -m "Add Alice's notes"
git push origin main
# Push succeeds: remote was empty, so this is trivially a fast-forward.

# ── PERSON B: clone (after Alice pushed) ────────────────────────────────────
cd /tmp
git clone /tmp/shared-remote clone-b
cd /tmp/clone-b
# clone-b now has Alice's commit. origin/main and main both point at it.

# ── PERSON A: make another commit (simulating concurrent work) ──────────────
cd /tmp/clone-a
echo "Alice's second thought" >> notes.txt
git add notes.txt
git commit -m "Expand Alice's notes"
git push origin main
# Push succeeds again: still a fast-forward from A's perspective.

# ── PERSON B: make a commit WITHOUT fetching first ──────────────────────────
cd /tmp/clone-b
echo "Hello from Bob" >> notes.txt
git add notes.txt
git commit -m "Add Bob's notes"
# Bob has committed. His local main is one ahead of where origin/main was
# when he cloned — but he has NOT fetched, so he doesn't know Alice pushed again.

# Try to push:
git push origin main
# OUTPUT (roughly):
#  ! [rejected]  main -> main (non-fast-forward)
# hint: Updates were rejected because the remote contains work that you do
# hint: not have locally.

# ── DIAGNOSE: read Bob's position ───────────────────────────────────────────
git fetch origin
git status
# "Your branch and 'origin/main' have diverged,
#  and have 1 and 1 different commits each, respectively."

git log --oneline origin/main..HEAD
# b3c1a42 Add Bob's notes          ← Bob's commit (remote doesn't have this)

git log --oneline HEAD..origin/main
# f7e9d01 Expand Alice's notes     ← Alice's commit (Bob doesn't have this yet)

# ── RECONCILE: integrate Alice's commit into Bob's history ─────────────────
git rebase origin/main
# Git replays Bob's commit on top of Alice's second commit.
# If notes.txt has conflicting changes, Git will pause here:
#   CONFLICT (content): Merge conflict in notes.txt
#   error: could not apply b3c1a42... Add Bob's notes
# Resolve conflicts in notes.txt, then:
#   git add notes.txt
#   git rebase --continue

# After successful rebase:
git log --oneline
# <new hash>   Add Bob's notes         ← Bob's commit, now on top of Alice's
# f7e9d01      Expand Alice's notes    ← Alice's commit
# a1b2c3d      Add Alice's notes       ← original commit

git status
# "Your branch is ahead of 'origin/main' by 1 commit."
# Bob is now strictly ahead. Fast-forward push will be accepted.

git push origin main
# Everything. Done. No history lost. No overwriting. Both commits survive.
```

### Shared repo loop cheat-sheet

```
╔══════════════════════════════════════════════════════════════════╗
║          THE SHARED REPOSITORY LOOP  (keep this open)           ║
╠══════════════════════════════════════════════════════════════════╣
║  1. FETCH              git fetch origin                          ║
║     See reality. Updates origin/* without touching your work.   ║
║                                                                  ║
║  2. READ YOUR POSITION  git status                               ║
║     up to date  → push freely                                    ║
║     ahead       → push freely (fast-forward)                    ║
║     behind      → integrate, then push                          ║
║     diverged    → integrate, then push                          ║
║                                                                  ║
║  3. IF BEHIND / DIVERGED, INTEGRATE                              ║
║     git rebase origin/main   (preferred for linear history)     ║
║     git merge origin/main    (explicit, creates merge commit)   ║
║                                                                  ║
║  4. RESOLVE CONFLICTS (if any)                                   ║
║     Edit conflicted files → git add <file> → continue           ║
║     git rebase --continue   OR   git merge --continue            ║
║                                                                  ║
║  5. COMMIT your changes (if not already committed)               ║
║     git add <files> && git commit -m "message"                  ║
║                                                                  ║
║  6. PUSH                git push origin main                     ║
║     If rejected again: someone raced you. Go back to step 1.    ║
╠══════════════════════════════════════════════════════════════════╣
║  INSPECT                                                         ║
║  Your commits the remote lacks: git log origin/main..HEAD        ║
║  Remote commits you lack:       git log HEAD..origin/main        ║
║  Full picture:                  git log --oneline --graph --all  ║
╠══════════════════════════════════════════════════════════════════╣
║  NEVER on a shared branch:  git push --force                     ║
║  This discards your colleagues' commits. Catastrophic.           ║
╚══════════════════════════════════════════════════════════════════╝
```

---

## Pitfalls

**Pitfall 1: Blind `git pull` creating surprise merge commits**

The tell: you run `git pull`, it silently succeeds, but `git log` now shows a merge commit with the message "Merge branch 'main' of ..." that you never consciously created. It appears in code review. Your teammates wonder what you were merging and why.

Fix: get in the habit of `git fetch` followed by an explicit `git rebase origin/main` or `git merge origin/main`. You can also configure Git to always rebase on pull: `git config --global pull.rebase true`. This makes `git pull` behave as `fetch` + `rebase` rather than `fetch` + `merge`. Either way, you're making a conscious choice rather than accepting whatever the default happens to be.

**Pitfall 2: Force-pushing a shared branch to "fix" a rejected push**

The tell: push is rejected, you Google the error, you find a StackOverflow answer suggesting `git push --force`, you run it, push succeeds. The next morning your colleague messages you: "why does my repo say I'm 3 commits behind on main, and when I fetch and look at the log those commits are gone?"

Fix: never force-push `main`, `master`, `develop`, or any branch that more than one person has checked out. The correct response to a non-fast-forward rejection is always to fetch and integrate. If you legitimately need to overwrite shared history (extremely rare, treated in rung 9), use `git push --force-with-lease` after coordinating with the whole team, and never on a protected branch.

**Pitfall 3: Confusing fetch with pull**

The tell: a colleague says "did you pull the latest?" and you say "yes" — but you actually only ran `git fetch`. Your local `main` still points at the old commit. You're now coding against stale data without realizing it.

Fix: understand the distinction firmly. `git fetch` updates your remote-tracking branches (`origin/main`) but does not move your local `main`. You still need to rebase or merge to bring your local branch up to the new tip. After a fetch, `git status` is your friend: it tells you exactly how far behind you are and prompts the next action.

**Pitfall 4: Not fetching before assuming you're up to date**

The tell: you look at `git status` and see "Your branch is up to date with 'origin/main'." You feel confident to push. But the "up to date" message is based on the last-fetched snapshot of `origin/main` — which might be an hour old. The remote could have moved. You push, and it's rejected because someone else pushed in that window.

Fix: treat `git status`'s "up to date" message as "up to date as of my last fetch." Always fetch just before you push, especially if you've been working for a while. The fetch is cheap — it downloads only new objects. Running it often costs almost nothing.

**Pitfall 5: Committing on the wrong branch and then pushing**

The tell: you meant to create a feature branch, but you forgot. You committed directly to `main`, pushed, and now code that wasn't reviewed is on the shared integration branch. Or worse: you committed to someone else's feature branch.

Fix: before you commit, run `git branch` or check the prompt in your terminal (most developer prompts display the current branch). It takes two seconds. Establish a habit: `git status` before every `git add`, every time. If you already committed to the wrong branch, `git reset HEAD~1` (before pushing) will undo the commit and leave your changes staged. Create the right branch, then commit there.

**Pitfall 6: Treating `origin/main` as an editable branch**

The tell: you run `git checkout origin/main` and Git puts you in "detached HEAD" state. You make some commits. Then you try to push and nothing happens, or things go very wrong when you try to get back to your actual `main`.

Fix: `origin/main` is a remote-tracking reference, not a local branch. It is read-only in any practical sense — it only moves when you fetch. If you want to work from the remote's current state, checkout your local `main` and fetch (or use `git checkout -b new-branch origin/main` to create a new local branch starting from that snapshot). Never commit into detached HEAD with the intention of pushing to `origin/main` directly.

---

## Terms used

- **Remote**: a named reference to another Git repository, stored as a URL in `.git/config`. The most common remote is called `origin`. You can have multiple remotes.

- **Origin**: the conventional name for the primary remote — usually the server you cloned from. Not magical; just a name by convention.

- **Remote-tracking branch**: a local read-only reference that records the last-known state of a branch on a remote. Named `<remote>/<branch>`, e.g., `origin/main`. Only updated by `git fetch` (or `git pull`). Never directly committed to.

- **Upstream**: in the context of a local branch, the remote-tracking branch that the local branch is configured to track. When you run `git push` or `git pull` without arguments, Git uses the upstream to know where to push to or pull from. Often set automatically when you clone or when you push with `-u`.

- **Fetch**: `git fetch <remote>` — downloads new objects from the remote and updates remote-tracking branches. Does not touch the working tree or local branches. Safe to run at any time.

- **Pull**: `git pull` — shorthand for `git fetch` followed by an integration step (merge by default, or rebase if configured). Convenient but makes choices on your behalf; understanding what it does under the hood is important.

- **Push**: `git push <remote> <branch>` — sends local commits to the remote and asks the remote to advance its branch pointer. Rejected if the operation would be a non-fast-forward.

- **Fast-forward**: an advance of a branch pointer where the new commit is a direct descendant of the current tip. No new merge commit is created. The simplest possible history advancement. A push to a remote is accepted as a fast-forward when the remote's tip is an ancestor of your commit.

- **Non-fast-forward rejection**: the error you see when a push is rejected because the remote's branch has commits your local branch doesn't have. The remote refuses to overwrite those commits. The fix is to fetch and integrate, not to force-push.

- **Ahead/behind/diverged**: the three relative states of a local branch compared to its remote-tracking counterpart. *Ahead*: you have commits the remote lacks. *Behind*: the remote has commits you lack. *Diverged*: both sides have commits the other lacks — you've both moved independently since the last common ancestor.

- **Working tree**: the files on disk in your local repository that you actually edit. Distinct from the staging area (index) and from Git's object store. `git fetch` never modifies the working tree.

---

## Going deeper

**Read:**
- Git's documentation on tracking branches (`git help remote` and `git help branch`, the `--set-upstream-to` flag) explains how local branches know which remote-tracking branch to compare against.
- The `push.default` configuration option controls what `git push` pushes when you don't specify a branch. The `simple` value (current default) only pushes the current branch to its upstream. Understanding this prevents surprising pushes to the wrong branch.

**Practice:**
- Configure `pull.rebase true` globally: `git config --global pull.rebase true`. Then run through the two-clone collision walkthrough again. Notice that `git pull` now does a rebase instead of a merge. Observe the log shape afterward.
- Try the walkthrough a second time and intentionally create a conflict: have both clones modify the same line in `notes.txt` before reconciling. Follow the conflict markers, resolve, continue the rebase, and push. Conflicts at this scale are trivial — the goal is to make the mechanical process automatic.
- After reconciling, run `git log --oneline --graph --all` to see the full picture of both histories and how they were combined.

**Bridge to rung 2:** Now that you can reliably move commits into and out of the shared repo without stepping on anyone, the next question becomes: what does a *good* commit look like once it's in there? Every commit you push is a permanent message to your teammates and to your future self. Rung 2 — "The Commit as a Message to Strangers" — covers atomic commits, the imperative subject line convention, and the discipline of staging partial changes with `git add -p` so that each commit represents exactly one logical change. The shared repository loop gets commits into the remote; good commit hygiene makes those commits useful once they're there.
