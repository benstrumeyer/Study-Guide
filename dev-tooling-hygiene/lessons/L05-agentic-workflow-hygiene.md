# Agentic Workflow Hygiene

> The permission question isn't "ask every time or skip everything" — it's six modes, an allowlist grammar, and a sandbox layer, and the one that matters most costs nothing to build.

**Tier:** Intermediate
**Lesson handle:** dev-tooling-hygiene/L05-agentic-workflow-hygiene

## TL;DR

`--dangerously-skip-permissions` isn't the only fast option anymore, and treating it as one is a stale mental model. Claude Code ships six permission modes, a separate sandboxing layer, and a rule grammar (allow/deny/ask) that lets you make broad categories of action fast without making *everything* fast. The habit worth building isn't "always confirm" — it's "scope the allow, not the check." Build allowlists now, while it's just you and a droplet, and the exact same reflex is what a security review at a new org will ask you to already have.

## Intuition

Think of permission modes as a dial with six positions, not a switch with two. On one end: everything prompts (Manual). On the other: nothing does, not even writes to `.git` (Bypass). In between there's a real middle — modes that let file edits and safe shell commands fly through while still stopping at the edges (protected paths, escalations, unrecognized infra).

The mistake isn't using bypass mode. It's using it as your *daily driver* instead of a deliberate, contained tool. A container with no internet access and bypass mode on is a fine place to let an agent run wild — that's the documented use case. A bare Windows machine with SSH keys to your droplet and bypass mode on for six weeks straight is a different thing wearing the same flag.

## What's actually happening

Six modes exist, in increasing order of autonomy:

1. **Manual** (`"default"`, alias `manual`) — reads only; everything else prompts. The floor.
2. **Edit automatically** (`"acceptEdits"`) — auto-approves file edits and common filesystem commands (`mkdir`, `rm`, `mv`, `sed`, etc.) *inside your working directory*. Protected paths and anything outside the working tree still prompt.
3. **Plan** (`"plan"`) — read-only investigation; no writes until you approve the plan.
4. **Auto** (`"auto"`) — nothing prompts, but a separate classifier model reviews every action first and blocks scope escalation, unrecognized infra, or content-injected instructions. This is Anthropic's "safer autonomy" layer — not the same thing as bypass. It falls back to prompting after repeated blocks, and a project's `.claude/settings.json` cannot turn it on for itself (has to come from your user settings or managed policy) — specifically so a repo can't grant itself autonomy.
5. **dontAsk** (`"dontAsk"`) — auto-denies anything not explicitly allowlisted. Built for CI, not for you at the keyboard.
6. **Bypass permissions** (`"bypassPermissions"`, same thing as `--dangerously-skip-permissions`) — skips essentially everything. Refuses to start as root/sudo outside a recognized sandbox. Docs are explicit: containers/VMs without internet access only.

That's the range. The middle three (acceptEdits, plan, auto) are where almost all of your daily work should live, because they let you move at bypass-adjacent speed on 90% of actions while a narrow, well-defined 10% still gets a checkpoint.

```mermaid
flowchart LR
    A[Manual\nread-only] --> B[Edit automatically\nfile edits + safe fs cmds]
    B --> C[Plan\ninvestigate, gate on approval]
    C --> D[Auto\nclassifier-mediated,\nno prompts]
    D --> E[Bypass\nno checks at all]
    style A fill:#2d5,stroke:#333
    style D fill:#fc6,stroke:#333
    style E fill:#f66,stroke:#333
```
*Five stops on the autonomy dial — E is the only one that needs a container around it.*

The mechanism that makes the middle modes work isn't "trust the mode," it's **allowlisting instead of disabling the check**. In `.claude/settings.json` (project) or `~/.claude/settings.json` (user), `permissions.allow` / `.deny` / `.ask` take patterns like `"Bash(npm run *)"` or `"Edit(src/**)"`. Deny always wins over allow. A handful of things stay non-negotiable no matter what you allow:

- **Protected paths** — `.git`, `.claude` (except worktrees), `.vscode`, `.husky`, `.gitconfig`, shell rc files, `.npmrc`, `.mcp.json`, and similar — can't be auto-approved for writes in any mode except bypass. `permissions.allow` does not override this; the protected-path check runs *before* your allow rules are even consulted.
- **Content-scoped ask rules** — you can write a rule like `Bash(git push *)` under `ask` and it forces a prompt even in auto mode or under sandboxed auto-allow. This is how you keep one specific command manual while everything else moves fast.

Both of those are the same signal, read two ways: the tool's own designers decided certain writes and certain commands are worth a forced pause *no matter how you've configured trust*. That's the threat model made visible — not vague caution, a specific list of "this category is different."

There's also a sandbox layer, separate from permission mode entirely: `/sandbox` runs Bash commands isolated (Seatbelt on macOS, bubblewrap+socat on Linux/WSL2 — native Windows isn't supported, so on your machine this means running under WSL2). Filesystem access defaults to your working dir plus a session temp dir; network access requires you to allowlist a domain on first use. Two sub-modes: auto-allow (sandboxed commands run silently, non-sandboxable ones fall back to normal prompting) or regular permissions (sandboxed but still asks). If a command can't be sandboxed, Claude can retry it with the sandbox explicitly disabled for that one call — which then goes through your normal permission flow, so it's visible, not silent.

## The workflow (copy this)

For a solo repo on your own droplet-adjacent setup, a reasonable steady state:

```jsonc
// ~/.claude/settings.json (user-level, applies across projects)
{
  "permissions": {
    "defaultMode": "acceptEdits",
    "allow": [
      "Bash(git status)",
      "Bash(git diff *)",
      "Bash(git log *)",
      "Bash(npm run *)",
      "Bash(pnpm *)",
      "Edit(**)"
    ],
    "ask": [
      "Bash(git push *)",
      "Bash(git reset --hard*)",
      "Bash(rm -rf *)"
    ],
    "deny": [
      "Edit(.env)",
      "Edit(**/id_rsa*)"
    ]
  }
}
```

Then per-project, in `.claude/settings.json`, add only what that repo actually needs beyond the baseline — a deploy script, a specific test runner. Don't reach for `defaultMode: "auto"` in a project file; it won't take effect there by design, which is your cue that it belongs one level up in a place you control across all repos, not one a repo could grant itself.

When a task genuinely warrants full autonomy — a long batch job, a sweep across many files, something you want to walk away from — the move isn't to flip your daily driver to bypass. It's to open a container or VM for that task specifically, run bypass mode there, and let it burn without touching your real credentials or your real filesystem outside that box.

## The cheap substitute

| Risky affordance | Why it's tempting | Cheap substitute |
|---|---|---|
| `--dangerously-skip-permissions` as your default launch flag | One less prompt per session, feels like "no friction" | `acceptEdits` or `auto` as default; same speed on ~90% of actions, checkpoints stay on the 10% that matter |
| Turning off the check entirely for a noisy command | The prompt is annoying every single time | An `allow` rule scoped to that exact command pattern — same zero-friction result, but scoped, so it doesn't silently cover the next command you didn't mean to bless |
| Letting an agent touch `.git`/`.mcp.json`/shell rc freely | Those files rarely need agent writes anyway | Nothing to do — this is already blocked by protected paths outside bypass mode. Free hygiene, no action required |
| Reviewing an agent's work only by reading its final diff | Feels sufficient, the diff is right there | Run the risky/exploratory chunk of work in an isolated git worktree first — you get to inspect the *process* (what it tried, what it touched, what it discarded) not just the end state, at the cost of one `git worktree add` |
| Running an agent unattended on your bare machine for a long task | Setting up a container feels like overhead for "just this once" | Spin up the container/VM once, keep a template around; after the first time it's the same one command to launch |

## Produce the artifact

The actual deliverable here is small and durable: a `~/.claude/settings.json` allowlist that matches how you actually work, plus one `ask` rule for the two or three commands you never want to auto-approve regardless of mode (a force-push, a hard reset, an `rm -rf`). Write it once. It's the thing that transfers — an org's onboarding checklist will ask "what's your default Claude Code permission mode and what's allowlisted," and "I have a scoped allowlist with explicit ask-rules on destructive git ops" is a five-second, credible answer. "I run bypass and just watch the output" is not.

For worktree-based review specifically: when a task is exploratory or you're not sure what the agent will try, use `superpowers:using-git-worktrees` (or a plain `git worktree add ../scratch-branch`) to give it an isolated copy of the repo. You review the branch's full commit history and working state before merging, not just a final `git diff`.

## What this costs you

Real cost: setting up the allowlist takes maybe twenty minutes once, and every new command category you hit will prompt once before you add it to `allow`. That's a small, front-loaded tax.

Where it's not worth it: a genuinely throwaway prototype that will never see another person or another machine, running in a sandboxed VM you'll delete tonight. Bypass mode there is exactly the documented use case — don't build ceremony around a script you're deleting in an hour.

Where it is worth it: anything touching the droplet, anything with a Cloudflare tunnel or Tailscale route to something real, anything that will still exist next month. The tax is the same twenty minutes whether you pay it now on a solo project or later while onboarding somewhere with a security team watching. Paying it now is strictly cheaper.

## Pitfalls

- **Mistaking `auto` for `bypass`.** Auto still has a classifier watching for scope escalation and injected instructions; bypass has nothing. They are not two names for the same speed.
- **Writing an `allow` rule you think covers a protected path, and being surprised it doesn't fire.** It won't — protected-path checks run first, unconditionally, outside bypass mode. This isn't a bug to route around; it's the one wall in the system that isn't configurable, on purpose.
- **Fetching immediately before relying on a safety check.** Not a permission-mode issue, but the same class of mistake: `git fetch` right before `--force-with-lease` updates your view of the remote and can quietly defeat the protection it's supposed to give you. Lease-then-fetch-then-push, not the reverse.
- **Treating a container's bypass mode as a license to reuse real credentials inside it.** The isolation is the filesystem and network boundary, not a guarantee about what secrets you handed the container on the way in.

## Common misconception

> "Skip-permissions is the only way to get real speed out of an agent."

Not since Auto mode shipped. The documented recommendation from Anthropic is Auto as the safer autonomous default, with bypass reserved for isolated containers/VMs without internet access. If your mental model is still "ask every time vs. skip everything," it's the two-mode model talking, and it's a year out of date.

> "If I allowlist broadly, I've basically recreated bypass mode anyway."

No — deny rules and protected-path enforcement still apply on top of any allow rule, and ask-rules still force prompts on the specific things you've flagged as irreversible. A broad allowlist with two or three sharp `ask` rules on destructive git ops is a materially different risk profile than bypass, even if it feels similarly fast day to day.

## Check yourself

<details><summary>What's the practical difference between Auto mode and Bypass mode?</summary>
Auto still routes every action through a classifier that blocks scope escalation, unrecognized infra, and injection-driven actions, and it falls back to prompting after repeated blocks. Bypass skips checks entirely (with the narrow exception of a few hardcoded circuit-breakers like `rm -rf /`). Auto is autonomy with a second opinion; bypass is autonomy with none.
</details>

<details><summary>You put `"Bash(rm -rf *)"` in your `allow` list. Does that let an agent freely wipe `.git`?</summary>
No. Protected-path enforcement runs before allow-rule evaluation and can't be overridden by an allow rule outside bypass mode. Your allow rule covers the shell command category; it doesn't unlock writes to a protected directory.
</details>

<details><summary>Why can't a project's own `.claude/settings.json` set `defaultMode: "auto"` for itself?</summary>
Specifically so a repo can't grant itself autonomy — a malicious or compromised project couldn't silently escalate the permission mode by shipping a settings file. It has to be set in your user-level settings or org-managed settings, i.e. somewhere the project you're operating on doesn't control.
</details>

<details><summary>You want one destructive command to always prompt no matter what mode you're in day to day. Where does that rule go?</summary>
In `permissions.ask`, with a content-scoped pattern matching that command (e.g. `"Bash(git push --force*)"`). Ask-rules force a prompt even under sandboxed auto-allow or full Auto mode — it's the one lever that overrides "fast" for a specific action you've singled out.
</details>

<details><summary>On Windows, what do you need for the sandbox layer (as opposed to permission modes) to work at all?</summary>
WSL2. Native Windows isn't supported for the bubblewrap+socat sandboxing mechanism — macOS gets Seatbelt with nothing extra to install, Linux/WSL2 needs bubblewrap and socat present.
</details>

<details><summary>An agent's final diff looks clean. Is that sufficient review for a task you ran with broad auto-approval?</summary>
Not necessarily — a clean diff doesn't show you what the agent tried and discarded, or whether it touched something outside the diff along the way. Running exploratory or higher-stakes work in an isolated worktree lets you inspect the process (commit history, intermediate states), not just the final state, before merging.
</details>

## Terms used

See [../dictionary.md](../dictionary.md) for: permission mode, protected path, allowlist/denylist/ask-rule, classifier-mediated autonomy, sandbox (Seatbelt/bubblewrap), git worktree, force-with-lease.

## Going deeper

- [../../hardening-ai-generated-code/_index.md](../../hardening-ai-generated-code/_index.md) — reviewing what an agent produced, once it exists (this lesson is about what it was allowed to do while producing it)
- [../../processes/mcp-agent-governance/_index.md](../../processes/mcp-agent-governance/_index.md) — the org-level version of this question, once agents run across a team rather than at one keyboard
- [../../git-workflow/_index.md](../../git-workflow/_index.md) — worktree mechanics and branch discipline in more depth
- [../../production-access-discipline/_index.md](../../production-access-discipline/_index.md) — the human-path equivalent of this lesson: what you're allowed to touch in prod, and with what standing authority
- [./L02-the-yolo-catalogue.md](./L02-the-yolo-catalogue.md) — the full family of skip-the-check affordances, of which permission bypass is one entry
- [./L06-reversibility-at-the-keyboard.md](./L06-reversibility-at-the-keyboard.md) — why the specific commands Auto mode blocks by default are a good proxy for "things engineers regret"
