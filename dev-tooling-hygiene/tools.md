---
title: Dev Tooling Hygiene — Tools
---

# Dev Tooling Hygiene — Tools

This is a reference, not a lesson. If you want the argument for why any of this is worth doing, start at
[L01](./lessons/L01-hygiene-is-an-economic-argument.md). This page exists so that when you're mid-task and think
"what was that flag again," you land here instead of re-deriving it.

Scope reminder: this page is about what runs on *your* machine, with what authority, and what that trains into your
fingers. For reviewing what an agent wrote, see
[../hardening-ai-generated-code/_index.md](../hardening-ai-generated-code/_index.md). For org-level agent governance,
see [../processes/mcp-agent-governance/_index.md](../processes/mcp-agent-governance/_index.md). For the human path
into production systems, see
[../production-access-discipline/_index.md](../production-access-discipline/_index.md).

## Toolbox at a glance

| Tool / mechanism | What it's for | Free today | Pays off at cutover |
|---|---|---|---|
| Claude Code permission modes (manual/acceptEdits/plan/auto/dontAsk/bypass) | Controlling what an agent can do without asking | Pick a mode above bypass as your daily driver | Orgs disable bypass outright; allow-rule fluency transfers |
| `permissions.allow`/`.deny`/`.ask` in settings.json | Scoping exactly which commands skip prompts | A few minutes writing the list once | Same mechanism orgs use for managed policy |
| Protected paths | Stops auto-approval from touching `.git`, `.claude`, hooks, shell rc files | Free — it's already on | Matches how orgs fence CI/agent config |
| Git worktrees | Parallel branches without stashing | One extra directory per task | Standard move once you can't `git reset --hard` casually |
| `git reflog` | Local undo after a bad reset/force-push | Free, automatic | Doesn't survive a fresh clone — know its limits now |
| `--force-with-lease` | Force-push that checks the remote didn't move | Same keystrokes as `--force` | Required reflex once you share branches |
| Pre-commit hooks (lint, format, secret scan) | Catch mistakes before they're committed | ~10 min setup per repo | Orgs make these mandatory and CI-enforced |
| direnv / `.env` + `.env.example` | Per-project env vars without polluting your shell | One file per repo | Matches how teams keep prod creds out of laptops |
| OS keychain / credential helper | Storing secrets outside plaintext files | Built into the OS already | Standard expectation once creds are shared/rotated |
| Gitleaks (pre-commit/local) | Catching secrets before they leave your machine | One `pre-commit` hook | Same tool orgs run in CI |
| Devcontainers / mise / Nix / Devbox | Reproducible environments | A README section is often enough solo | Required once "works on my machine" isn't good enough |
| Container/VM as agent sandbox | Safe place to run `bypassPermissions` | One Docker/WSL2 setup | Non-negotiable once bypass isn't allowed bare-metal |
| Shell history hygiene | Not leaking secrets typed inline | Habit of using files/env vars, not inline flags | Matches audit expectations |
| Dry-run flags (`--dry-run`, `rsync -n`, `terraform plan`) | Seeing the blast radius before committing to it | Free, same command shape | Exactly what change-control processes require anyway |

## The core tools, deeply

### Claude Code permission settings and command allowlists

Six modes exist, and the useful mental model is a spectrum from "ask about everything" to "ask about nothing,"
with the middle occupied by *scoped* automation rather than a binary toggle:

```mermaid
flowchart LR
    A["manual (default)\nread-only, everything else prompts"] --> B["acceptEdits\nauto-approves edits + common\nfilesystem ops in-dir only"]
    B --> C["plan\nread-only investigation,\napprove before writing"]
    B --> D["auto\nclassifier reviews every action\nbefore it runs"]
    D --> E["bypassPermissions\nskips essentially everything\n— container/VM only"]
    F["dontAsk\nauto-deny unless allowlisted\n(CI-shaped)"]
```
*Six modes, not two — the middle is where the daily-driver habit should live.*

The mode you want as a daily driver is **auto** (classifier-mediated) or a well-configured **acceptEdits**, not
**bypassPermissions**. Auto still runs everything without prompting you, but a separate model reviews each action
first and blocks scope escalation, unrecognized infra, or anything that looks like it's following instructions
injected from a file or web page you had Claude read. That's a materially different risk profile than bypass, which
skips the check entirely and is explicitly documented as being for isolated environments only — containers or VMs,
not your daily laptop.

The transferable habit either way is **allowlisting specific commands, not disabling the check**. In
`.claude/settings.json` (project) or `~/.claude/settings.json` (user):

```json
{
  "permissions": {
    "allow": [
      "Bash(npm run *)",
      "Bash(pnpm *)",
      "Bash(git status)",
      "Bash(git diff*)"
    ],
    "ask": [
      "Bash(git push *)"
    ],
    "deny": [
      "Bash(rm -rf *)"
    ]
  }
}
```

`deny` always beats `allow`. `ask` rules are content-scoped — they force a prompt even in auto mode or under
sandboxed auto-allow, which is exactly what you want for the handful of commands you never want to run silently
(a force-push, a prod deploy script) even when everything else is flowing.

**Power move:** write the allowlist once per project type (you'll reuse it across most solo repos — see
the `fewer-permission-prompts` skill for scanning your own transcripts to build it),
and put `defaultMode: "auto"` in your **user** settings, not project settings — Claude Code specifically ignores
`defaultMode: "auto"` set at the project level, precisely so a repo can't grant itself autonomy. That's worth
knowing: it means the "auto mode is on" decision has to be a deliberate choice you made about your own machine, not
something a cloned repo did to you.

**Blind spot:** protected paths (`.git`, `.claude`, `.husky`, `.gitconfig`, shell rc files, `.npmrc`, `.mcp.json`,
and similar) can never be auto-approved for writes in any mode except bypass — and this check runs *before* your
allow rules are even evaluated. If you've allowlisted something and it's still prompting you, check whether it's
touching a protected path before assuming your config is broken.

### Git worktrees

A worktree gives you a second working directory checked out to a different branch, sharing the same `.git`
history — no stashing, no context-switching your one directory between "the feature I'm doing" and "the urgent
thing that just came up."

```bash
git worktree add ../myrepo-hotfix hotfix/urgent-thing
```

**Power move:** use a worktree any time you want to let an agent run semi-unattended on one branch while you keep
working in the main one — it means an agent going sideways can only make a mess in its own directory, and reviewing
its output means diffing an isolated tree rather than untangling it from your own in-flight changes.

**Blind spot:** worktrees share the same `.git` object store. They isolate the working directory, not the
repository — a `git worktree remove --force` or a bad `git gc` can still affect the whole repo.

### Git reflog

Every ref update (commits, resets, checkouts, branch moves) gets recorded locally, so `git reflog` is your undo
button after a bad `reset --hard` or an accidental force-push:

```bash
git reflog                      # find the commit sha from before the mistake
git reset --hard <sha>          # or git cherry-pick / git branch <name> <sha>
```

**Power move:** this is why "commit early, commit often" is a reversibility play, not a neatness one — an
uncommitted change has nothing for the reflog to catch.

**Blind spot:** the reflog is local-machine-only, with an expiry (roughly 90 days for reachable commits, 30 for
unreachable ones), and it does not exist at all on a fresh clone. If you only ever had a commit on a machine you've
since wiped, or the change lived on a remote you never fetched, the reflog can't help you. It's a safety net for
mistakes on *this* machine, not a backup strategy.

### `--force-with-lease`

Refuses to force-push if the remote ref moved since your last fetch — protecting you from clobbering someone else's
push (including a past-you working from another machine, or an agent that pushed while you weren't looking):

```bash
git push --force-with-lease
```

Same keystrokes as `--force`, strictly more information. There's no reason to default to plain `--force` once this
is in your fingers.

**Power move:** make it the reflexive spelling of "force push" — muscle memory costs nothing to redirect now, and
costs a bad afternoon to redirect later.

**Blind spot:** running `git fetch` immediately before the push updates your view of the remote and can silently
defeat the protection — the lease check compares against what you last fetched, and a just-run fetch may have just
absorbed the very change you were trying to guard against.

### Pre-commit hooks

Local hooks that run before a commit lands — lint, format, type-check, secret scan. Anything that should never make
it into history at all belongs here rather than in CI, where it's already too late to stop the leak (the secret is
in the pushed history even if the CI job fails after).

**Power move:** a pre-commit hook running Gitleaks is a five-minute setup that means a `.env` value pasted into the
wrong file gets caught before `git push`, not after.

**Blind spot:** `--no-verify` skips these entirely, and it will feel reasonable exactly when you're rushing — which
is precisely when you're most likely to need the hook. It's a legitimate escape hatch for a hook that's wrong or
broken, not a default habit. If you're reaching for it often, the hook is miscalibrated — fix the hook, don't
routine the bypass.

### direnv / environment management

Per-project environment variables that load automatically on `cd` and unload on leaving, instead of a growing pile
of `export` lines in your shell profile that apply everywhere whether you meant them to or not.

**Power move:** pair a checked-in `.env.example` (documenting the shape) with a gitignored `.env` (holding the
actual values) so a fresh clone tells you exactly what it needs without you having to remember.

**Blind spot:** direnv trusts `.envrc` files by default requiring an explicit `direnv allow` — that step exists
because an untrusted `.envrc` can run arbitrary shell on `cd`. Don't `direnv allow` a repo you haven't looked at,
agent-generated or otherwise.

### Keychains and credential helpers

OS-level secret storage (macOS Keychain, Windows Credential Manager, `git-credential-manager`) instead of a token
sitting in a plaintext file or a shell history line.

**Power move:** `git credential-manager` (or the platform equivalent) means your git host token never has to exist
as a string you can `cat`.

**Blind spot:** a credential helper protects the secret at rest — it does nothing about a process reading it and
logging it, or an agent transcript capturing it because you pasted it inline instead of letting the helper supply
it.

### Secret scanning

Gitleaks locally (pre-commit or ad hoc), something heavier on a schedule if the repo warrants it, platform push
protection as a backstop:

```bash
gitleaks detect --source . -v          # scan current tree + history
gitleaks protect --staged -v           # scan just what's about to be committed
```

**Power move:** for a solo repo, Gitleaks as a pre-commit hook plus relying on your git host's push protection is a
reasonable full setup — you don't need TruffleHog's live-verification tier or a SaaS scanner until there's a team
or a compliance requirement asking for it.

**Blind spot:** these scan for *patterns* (`AKIA...`, `sk-...`, private-key headers). A secret with no recognizable
shape — an internal API token, a plain password — slides through unless you've added a custom rule for it.

### Devcontainers or equivalent

A checked-in environment definition so "works on my machine" doesn't quietly become an undocumented dependency.
Four live options as of 2026, none ranked over the others: `.devcontainer/devcontainer.json` (Docker-backed, the
default if you're VS Code-centric), `mise`/`asdf` (lightweight version pinning via a tool-versions file, plenty for
a single-language stack), Nix flakes (deepest reproducibility, steepest curve), Devbox (Nix's guarantees with a
gentler CLI).

**Power move:** for most solo repos, a bootstrap section in the README (exact node version, exact global CLIs, the
one env var that has to be set) gets you 90% of the value with none of the tooling overhead. Reach for the heavier
options when you're juggling several stacks at once or the environment needs to be byte-for-byte reproducible.

**Blind spot:** a devcontainer or flake documents the environment but doesn't enforce anyone actually uses it — it's
only as good as the habit of opening the repo *through* it.

### Containers/VMs as agent sandboxes

The sanctioned home for `bypassPermissions`: an environment where "skip every check" only threatens things you can
throw away. Claude Code's own sandboxed Bash tool (macOS via Seatbelt, no install needed; Linux/WSL2 via
bubblewrap — native Windows isn't supported, so this means running under WSL2) is a separate, lighter-weight layer
from full containerization: it restricts filesystem writes to the working directory plus a session temp dir and
requires explicit allowlisting before network access to a new domain, without you needing to stand up Docker at
all.

**Power move:** if you want to actually run an agent unattended and let it move fast without a check on every
command, do it inside WSL2 or a container/VM with no path back to anything you'd mind losing — a disposable
clone of the repo, not your main working directory.

**Blind spot:** the sandbox's escape hatch (`dangerouslyDisableSandbox`) exists for commands that genuinely can't
run sandboxed — but every use of it routes back through the normal permission/classifier flow, so it's not itself
a bypass. Don't confuse "sandbox declined to run this" with "this needs bypass mode" — it usually means the command
needs a different scoped exception, not the whole check turned off.

### Shell history hygiene

Anything typed as a literal argument on the command line — a token, a password — lands in `.bash_history` or
`.zsh_history` in plaintext, often synced or backed up without you thinking about it.

**Power move:** if a command needs a secret, source it from an env var or a credential helper (`$(command)`
substitution, an env file) rather than typing the literal value inline — same number of keystrokes, and the history
line reads `--token $GH_TOKEN` instead of the token itself.

**Blind spot:** history-avoidance habits don't help if the secret still shows up in a `.env` you `cat`, an agent
transcript, or a CI log that echoes the environment — see
[../secrets-management/_index.md](../secrets-management/_index.md) for the fuller map of where credentials
accumulate.

### Dry-run flags across common CLIs

The pattern repeats everywhere once you look for it: `terraform plan` before `apply`, `rsync -n` before the real
sync, `git clean -n` before `git clean -fd`, a `SELECT` with the exact `WHERE` clause before turning it into a
`DELETE`.

```sql
-- run this first, read the row count
SELECT id FROM sessions WHERE created_at < now() - interval '90 days';
-- only then, same WHERE clause, verbatim
DELETE FROM sessions WHERE created_at < now() - interval '90 days';
```

**Power move:** treat "is there a preview flag" as a reflex question before any command with `rm`, `drop`,
`delete`, `force`, or `overwrite` energy — it costs one extra invocation and tells you the blast radius before
you're committed to it.

**Blind spot:** a dry run only validates the command *as written* — if the real invocation differs (a variable
substitution that resolves differently, a `LIMIT` you forgot to carry over), the preview told you nothing about
what actually ran.

## Choosing under pressure

**"I need to do something destructive right now — what's the sanctioned sequence?"**

```mermaid
flowchart TD
    Q["About to run something\nirreversible"] --> R{Is there a\ndry-run / preview\nform of this command?}
    R -->|yes| S["Run the preview first.\nRead the actual output."]
    R -->|no| T{Can you scope the\nblast radius first?}
    T -->|yes, e.g. a query| U["Run the read-only version\n(SELECT before DELETE,\ngit diff before push --force)"]
    T -->|no| V["Make sure the reversible\nfallback exists BEFORE you act\n(commit exists, branch exists,\nbackup exists)"]
    S --> W["Execute for real"]
    U --> W
    V --> W
    W --> X["Verify the result —\nread the output, check\nthe specific thing you\nclaimed would be true"]
```
*Same sequence whether it's a DB delete, a force-push, or an agent running unattended — preview, scope, confirm the fallback exists, act, verify.*

Concretely, in order:
1. **Is there a preview flag?** Use it. Read the output, don't just check it ran.
2. **Can you scope it down first?** Run the `SELECT` before the `DELETE`, the `git diff` before the force-push, the
   `--dry-run` before the real `rsync`.
3. **Does a reversible fallback already exist?** A commit to reflog back to, a branch you haven't touched, a backup
   that isn't sitting on the same machine you're about to run the command on.
4. **Act.**
5. **Verify** — not "it should have worked," but the specific thing you'd tell someone else you checked. See
   [L07](./lessons/L07-the-verification-habit.md).

If any of steps 1-3 come back empty-handed (no preview, no way to scope it, no fallback), that's the signal to slow
down for real — not because the command is scary, but because you have no way back from it if you're wrong.

## Setup that pays rent

Concrete, one-time configuration for Ben's actual stack — Claude Code, a DigitalOcean droplet, Cloudflare tunnels,
Tailscale, git worktrees, pnpm.

**1. User-level Claude Code settings** (`~/.claude/settings.json`) — auto mode as default, scoped allowlist, hard
denies on the handful of commands that should always prompt regardless of mode:

```json
{
  "permissions": {
    "defaultMode": "auto",
    "allow": [
      "Bash(pnpm *)",
      "Bash(git status)",
      "Bash(git diff*)",
      "Bash(git log*)"
    ],
    "ask": [
      "Bash(git push --force*)",
      "Bash(ssh *)"
    ],
    "deny": [
      "Bash(rm -rf /*)"
    ]
  }
}
```
(`defaultMode: "auto"` has to live here — user settings — not in a project's `.claude/settings.json`, which Claude
Code ignores specifically to stop a repo from granting itself autonomy.)

**2. Worktree as the default for anything agent-driven.** Before letting Claude Code run a multi-step change
semi-unattended: `git worktree add ../<repo>-<task> <branch>`, point the session at that directory. Costs one
command; means a runaway agent's blast radius is a directory you can delete, not your main tree. See
[../git-workflow/_index.md](../git-workflow/_index.md) for the fuller branching workflow this slots into.

**3. Gitleaks pre-commit hook**, once per repo:

```bash
gitleaks detect --source . -v     # confirm history is currently clean
# then wire it as a pre-commit hook via your existing hook manager (husky, pre-commit, or a plain .git/hooks/pre-commit script)
```

**4. Scoped non-prod credentials as the default.** For the droplet and any Cloudflare-tunneled service: local dev
points at a non-production database/API by default, so the accident case (a leaked local `.env`, an agent reading
the wrong file) is boring instead of load-bearing. The habit: a project's default `.env.example` should never
resolve to prod without a deliberate, separate step to point it there. See
[../secrets-management/_index.md](../secrets-management/_index.md) for the deeper treatment of where creds
accumulate and how to scan for them, and [L04](./lessons/L04-credential-hygiene-at-the-keyboard.md) for the "make
prod credentials something you cannot casually possess" framing.

**5. Tailscale/tunnel access stays separate from prod SSH keys.** Tailscale and a Cloudflare tunnel get you *network
reach* to the droplet; they shouldn't also be the thing that hands you a standing prod credential. Keep the key
that lets you SSH in distinct from anything a tunnel or a script might have cached — so "my laptop can reach the
droplet" and "my laptop can destroy what's on the droplet" stay two different facts. See
[L03](./lessons/L03-your-machine-is-an-environment.md) for the blast-radius framing this comes from.

None of this is a demand to slow down — it's front-loading a few minutes of setup so the fast path and the safe
path are the same path, which is the whole argument of this guide.

## See also

- [./lessons/L01-hygiene-is-an-economic-argument.md](./lessons/L01-hygiene-is-an-economic-argument.md) — why this
  is an economic argument, not a moral one
- [./lessons/L02-the-yolo-catalogue.md](./lessons/L02-the-yolo-catalogue.md) — the full family of skip-the-check
  affordances and their scoped substitutes
- [./lessons/L05-agentic-workflow-hygiene.md](./lessons/L05-agentic-workflow-hygiene.md) — permission modes, sandboxing,
  and reviewing an agent's actions
- [./lessons/L06-reversibility-at-the-keyboard.md](./lessons/L06-reversibility-at-the-keyboard.md) — reversibility as
  a speed feature, in depth
- [../hardening-ai-generated-code/_index.md](../hardening-ai-generated-code/_index.md) — reviewing what an agent
  produced, distinct from what authority it ran with
- [../processes/mcp-agent-governance/_index.md](../processes/mcp-agent-governance/_index.md) — governing agents at
  the org level, distinct from personal habits
- [../production-access-discipline/_index.md](../production-access-discipline/_index.md) — the human path into
  production systems
- [../secrets-management/_index.md](../secrets-management/_index.md) — where credentials accumulate and how to
  manage them systematically
- [../git-workflow/_index.md](../git-workflow/_index.md) — the branching and worktree workflow this setup slots into
- [../environments/_index.md](../environments/_index.md) — environment separation beyond the single-machine scope
  of this guide
