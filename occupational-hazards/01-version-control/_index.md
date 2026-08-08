# Version Control & Source Code

> Git history is the one ledger everyone trusts — a single force-push or leaked secret rewrites or compromises work for the whole team at once. The cost of doing it right is near zero; the cost of getting it wrong is irreversible.

---

### Branch & history

- **Pushing directly to main/master** — Always push to a feature branch and open a PR; protect main with branch-protection rules so a direct push is rejected by the server, not just by habit.
- **Force-pushing a shared branch** — Use `--force-with-lease` instead of `--force`; it aborts if anyone else has pushed since your last fetch, preventing silent history rewrites.
- **`git reset --hard` before checking status** — Run `git status` and `git stash` first; `--hard` discards all uncommitted changes with no recovery path.
- **`git clean -fd` in a dirty tree** — Run `git clean -n` (dry-run) first to preview what will be deleted; untracked `.env` files are gone permanently once you drop the `-n`.
- **`git checkout .` / `git restore .`** — Same risk as `reset --hard` for tracked files; stash or commit before restoring, and scope to specific paths (`git restore path/to/file`) rather than `.`.
- **Rebasing a branch others have already pulled** — Only rebase private branches; once a branch is shared, use `git merge` to integrate upstream changes instead.
- **Amending an already-pushed commit** — Create a new fixup commit instead; amending forces a divergent history that requires a force-push on a branch others may have checked out.
- **Committing on a detached HEAD** — Before committing, run `git branch` to confirm you are on a named branch; if detached, run `git checkout -b <name>` first so the commit is reachable.
- **Long-lived feature branches** — Merge or rebase from main at least daily on active branches; the longer a branch lives, the larger the conflict surface when it finally merges.

---

### What goes into commits

- **Committing secrets, keys, or `.env` files** — Add `.env*` to `.gitignore` before the first commit; if a secret lands in history, rotate it immediately — scrubbing history does not un-expose it to anyone who already pulled or has server-side access.
- **Committing large binaries or build artifacts** — Use Git LFS or an artifact registry (S3, npm, container registry) for binaries; objects committed to `.git` are never truly removed without a full `git filter-repo` rewrite.
- **Committing generated files alongside their source** — Either commit generated files and enforce regeneration in CI (so drift is caught), or `.gitignore` them and generate on demand — never do both inconsistently.
- **Mixing unrelated changes in one commit** — One logical change per commit; `git add -p` (patch mode) lets you stage hunks selectively, keeping `git bisect` and reviews tractable.
- **`git add -A` / `git add .`** — Stage explicitly by path or use `git add -p`; broad adds sweep in debug artifacts, secrets, and editor swap files that slip past an incomplete `.gitignore`.
- **Commit messages that state the _what_, not the _why_** — Format: `<type>: <what changed>` on line 1, then a blank line, then _why_ the change was necessary; the diff already shows what changed — the message's job is to explain the reasoning.

```text
fix: dedupe idempotency check on retry path

The gateway retries webhook delivery within a 30s window and we were
charging twice. Keys off the gateway's event ID instead of our own
retry counter, which reset on every attempt.
```
*What changed on line 1, why it mattered in the body — the diff already covers the mechanics.*

---

### Repo hygiene

- **Missing `.gitignore` for OS/IDE files** — Bootstrap every repo with a `.gitignore` that covers the OS (`.DS_Store`, `Thumbs.db`), IDE (`.idea/`, `.vscode/`), language build outputs, and secrets patterns (`.env*`, `*.pem`); use `gitignore.io` as a starting template.
- **Storing config or credentials in code** — Put secrets in a secrets manager (AWS Secrets Manager, Vault, 1Password Secrets Automation) and inject via environment variables at runtime; config that varies by environment belongs in `.env` files that are `.gitignore`d, not in source.

---

## Pre-flight checklist

Use this before any operation that touches shared branches, history, or sensitive files.

- [ ] **Before pushing** — Am I on a feature branch, not main? Is the remote protected?
- [ ] **Before `--force` anything** — Use `--force-with-lease`; confirm no one else has pushed to this branch.
- [ ] **Before `reset --hard` / `restore .` / `clean -fd`** — Run `git status`; stash or commit anything you want to keep; use `-n` dry-run for `clean`.
- [ ] **Before rebasing** — Is this branch shared? If yes, merge instead.
- [ ] **Before `git add`** — Stage by path or patch (`-p`), not `.` or `-A`; run `git diff --cached` to review what's staged.
- [ ] **Before committing** — Does the diff contain any secrets, `.env` content, large binaries, or generated files that shouldn't be tracked?
- [ ] **Commit message** — Does it say _why_, not just _what_?
- [ ] **Repo init** — Is `.gitignore` in place before the first `git add`?
- [ ] **Credentials** — Are all secrets injected via environment, not hardcoded or committed?
