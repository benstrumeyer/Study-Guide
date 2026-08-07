# Your Machine Is an Environment

> Your laptop already has installed software, running daemons, network reach, and standing credentials. The only thing it's missing, compared to a "real" environment, is change control and monitoring — which means when it's wrong, nobody notices until the damage is done.

**Tier:** Novice
**Lesson handle:** dev-tooling-hygiene/L03-your-machine-is-an-environment

## TL;DR

You already think in terms of "environments" — dev, staging, prod, the droplet. Each one has a boundary, a purpose, and (ideally) a blast radius you can reason about. Your laptop is also an environment. It runs services, holds keys, and — thanks to Tailscale and Cloudflare tunnels — can reach production as easily as your terminal can reach `localhost`. The difference is that nobody wrote a runbook for it, nothing audits changes to it, and no one gets paged when it does something wrong. That's not a reason to lock it down like a bank vault. It's a reason to ask one specific question about it: **if this machine did something stupid right now — a bad `rm`, a leaked key, a runaway script — what's the actual radius of the damage?** Shrinking that radius is mostly free. You do it once, not every day.

## Intuition

Think about how you already reason about the droplet. You know what's running on it (Caddy, the tunnel, whatever services), you know what it can reach (the internet, other boxes on the Tailscale net), and you know what happens if it gets compromised or you fat-finger a command on it — because you've thought about that, at least a little, since it's "production."

Now apply the same lens to the machine you're typing on right now. It has:

- **Installed software** — Node, pnpm, Claude Code, browsers with saved sessions, whatever CLIs you `npm install -g`'d eighteen months ago and forgot about.
- **Running daemons** — Docker Desktop, background sync tools, the Cloudflare tunnel client if you run one locally, maybe a local dev server still bound from yesterday.
- **Network reach** — not just "the internet." Tailscale puts this machine on the same private network as your droplet. A tunnel puts a public hostname in front of something running here. Reach isn't bounded by "am I on the same LAN" anymore; it's bounded by which auth tokens and configs happen to be sitting in `~/.ssh`, `~/.config`, and your shell history.
- **Standing credentials** — SSH keys, API tokens, maybe a database connection string you pasted into a `.env` file eight months ago and never rotated.

The laptop is a superset of "an environment with no change control." Every other environment you touch got that way because someone decided it needed guardrails. Your laptop never got that conversation — it just accumulated capability, silently, one `npm install -g` and one saved SSH key at a time.

This isn't an argument for treating your laptop like a hardened prod box. It's an argument for asking a cheaper, sharper question than "is my laptop secure":

```mermaid
flowchart LR
    A["Is my laptop secure?"] -->|vague, unanswerable, invites security theater| X[" "]
    B["What's the blast radius if this machine is wrong right now?"] -->|concrete, answerable, actionable| Y["Specific things to shrink"]
```
*"Secure" is a mood. "Blast radius" is a number you can actually reduce.*

## What's actually happening

The reason this matters now, specifically for you, is that your setup already collapses the distance between "my laptop" and "my production infrastructure":

- **Tailscale** puts this machine on the same private mesh as the droplet. If your laptop is compromised or an agent runs something unintended, the network boundary that used to protect the droplet from "random machines on the internet" doesn't apply — this machine is already inside.
- **Cloudflare tunnels** mean things running on this laptop can be reachable from the public internet without you ever opening a router port. That's fantastic for iterating fast. It also means "local" stopped being a synonym for "isolated" a while ago.
- **The droplet itself** is one `ssh` command away, and if that command doesn't need a password prompt or a hardware key touch, the distance between "I am editing a file on my laptop" and "I am typing directly into production" is exactly the width of a terminal tab switch.

None of this is a mistake — it's the setup that lets you move fast solo, and it's the right setup for that. The point isn't "undo Tailscale" or "stop using tunnels." The point is: because reach is this wide, the *local* box is no longer a small blast radius by default. It has to be made small on purpose, in a couple of cheap places, or it's carrying prod-adjacent risk without anyone (including you) having decided that on purpose.

## The workflow (copy this)

You're not building a security program. You're doing a once-per-setup pass, then a light habit that costs seconds per day.

**Once, when you set up or revisit a machine:**

1. **Inventory what can reach what.** Open your SSH config (`~/.ssh/config`) and your cloud CLI configs (`~/.aws`, or wherever your droplet/DO tokens live) and just look. Which keys let this machine into production without a second factor? Which ones are scoped to a single droplet vs. an account-wide token?
2. **Separate keys by blast radius, not by project.** One SSH key for "read-only / low-stakes" boxes, a different one for anything that can touch prod data or billing. This costs you one extra `ssh-keygen` and one `IdentityFile` line per host in `~/.ssh/config` — not a new workflow.
3. **Give risky work its own terminal profile.** A distinct terminal profile (different shell config, different color, whatever makes it visually obvious) for sessions where you intend to touch the droplet or run an agent with elevated permissions, versus your everyday coding profile. The point isn't ceremony — it's that your fingers and eyes get a signal: *this window is different* before you paste something you'd regret pasting into the wrong tab.
4. **Make sure backups aren't something this machine can delete.** If your only backup of something that matters lives in a folder this same laptop can `rm -rf`, it isn't a backup — it's a second copy of the same single point of failure. Push it somewhere this machine only has *append* or *read* access to (a git remote, an S3 bucket with versioning, the droplet itself if the laptop's credentials to it are read-only).

**Ongoing, per session (seconds, not minutes):**

5. Before you fire off an agentic Claude Code session with broad permissions, glance at which terminal profile / directory you're in. Is this the "can reach prod" tab or the "just editing" tab?
6. When you're about to run something with real reach (deploy, migrate, touch the droplet), ask the blast-radius question once: *if this command or this agent goes sideways right now, what does it take out?* If the honest answer is "nothing that isn't already backed up or reversible," proceed at full speed — that's the whole point of doing steps 1-4 up front.

## The cheap substitute

| Risky default | What it costs you later | Cheap substitute | What it costs you now |
|---|---|---|---|
| One SSH key used for every host, including the droplet | A single leaked key is a skeleton key to everything | A second key scoped to "anything that touches prod-adjacent stuff" | One `ssh-keygen -t ed25519 -f ~/.ssh/id_prod` and a `Host` block in `~/.ssh/config` |
| Same terminal window/profile for casual edits and droplet work | No visual signal before you paste/run something in the wrong context | A distinct profile (color, prompt, or even just a dedicated terminal tab you name) for prod-reaching sessions | A few minutes once, in your terminal app's profile settings |
| Backups living in the same folder tree the laptop can `rm -rf` | "Backup" that dies with the same mistake it was meant to protect against | Push backups somewhere this machine can only append/read to (git remote, versioned bucket, the droplet) | One `git push` or `rclone`/`rsync` habit, already a command you know |
| Long-lived cloud/db credentials sitting unscoped in `~/.aws` or a `.env` forever | Any compromise of the laptop is a compromise of whatever those credentials touch | Scope tokens narrowly per project/purpose when you create them (this is a `dev-tooling-hygiene/L04-credential-hygiene-at-the-keyboard.md` habit, flagged here because it's the same root cause) | Same effort as creating a broad token — narrower scope isn't more work to set up |
| Local dev server / tunnel left running and forgotten | A stale service becomes an unmonitored, unpatched entry point reachable from wherever the tunnel points | Kill tunnels and local servers you're not actively using; treat "what's currently listening" as a thing worth a 10-second check occasionally | `Get-NetTCPConnection -State Listen` or checking your Cloudflare tunnel dashboard, once in a while |

The throughline: none of these substitutes slow down your actual work. They're setup-time decisions, not per-commit ceremony.

## Produce the artifact

A short, living checklist — put it wherever you keep personal notes (or as a comment at the top of your `~/.ssh/config`). This is the actual deliverable of this lesson: a 5-line personal standard, not a policy document.

```text
# Laptop blast-radius checklist (revisit when adding a new key/tunnel/service)
[ ] Prod-reaching SSH key is separate from everyday keys (~/.ssh/id_prod vs id_ed25519)
[ ] Terminal profile for droplet/agent-with-broad-permissions work is visually distinct
[ ] Anything I'd call "the backup" lives somewhere this laptop can't delete it from
[ ] `Get-NetTCPConnection -State Listen` / tunnel dashboard checked — nothing stale exposed
[ ] Cloud/db tokens on this machine are scoped to what I'm actually using them for
```

And a concrete one-time check you can run right now to see what's actually reachable:

```powershell
# What's currently listening on this machine
Get-NetTCPConnection -State Listen | Select-Object LocalAddress, LocalPort, OwningProcess

# What SSH identities exist and which hosts use which
Get-Content ~/.ssh/config
```

Run those two, look at the output honestly, and you have a real answer to "what's my blast radius right now" instead of a guess.

## What this costs you

Setting up a second SSH key and a distinct terminal profile costs you maybe fifteen minutes, once. Checking `Get-NetTCPConnection` occasionally costs you ten seconds when you remember to do it. None of this adds a step to your daily loop — you're not adding a confirmation dialog to every git push, you're front-loading a couple of structural decisions so that the fast path stays fast *and* narrow.

Where this is genuinely not worth it: a disposable prototype repo you'll delete in a week, running entirely local with no tunnel and no droplet connection. There's no blast radius to shrink because there's no reach to begin with. The habit is worth building on your daily-driver machine and your droplet-adjacent workflows — not on every throwaway `npx create-*` experiment.

## Pitfalls

- **Treating this as "harden the laptop like a server."** You're not installing a firewall appliance or disabling your own admin rights. The target is a short list of separations, not a lockdown.
- **Confusing "many keys" with "safe."** A second SSH key that lives in the same unencrypted folder, gets loaded into the same `ssh-agent`, and gets used from the same terminal profile as everything else buys you almost nothing. The separation has to actually change what a single mistake can reach.
- **Forgetting that agent sessions inherit your blast radius.** An agentic Claude Code session running in a directory with prod-reaching SSH keys and a Tailscale-connected network stack has exactly the reach you have, at agent speed. This is the direct link to how you scope agent permissions — see the agentic workflow lesson below — but the underlying fact is a machine fact, not an agent-permissions fact: the agent can only reach what the machine can reach.
- **Doing the inventory once and never again.** Every new tunnel, every new global CLI install, every new SSH key you generate for a new service is a small addition to blast radius. It doesn't need a ceremony each time — just don't let six months pass without a two-minute glance at what's listening and what keys exist.

## Common misconception

> "My laptop is behind my home network / it's not exposed to the internet, so it doesn't need this kind of thinking."

Tailscale and Cloudflare tunnels exist specifically to make that sentence false on purpose, because it's useful to make it false. That's not a criticism of using them — it's the reason the "is my laptop secure" framing (which implicitly means "is it exposed to randoms on the internet") stopped being the right question. The right question is about reach *you deliberately created*, not reach an attacker has to find.

> "If I keep everything on one machine I trust, I don't need separate keys or profiles — I'm the only one using it."

Trusting yourself isn't the risk being managed here. The risk is a single mistake (a bad command, a compromised dependency, a misfired agent action, a script you copy-pasted from somewhere) having the widest possible reach because nothing narrowed it in advance. Separation protects you from *yourself on a bad day*, not from a hypothetical other user.

## Check yourself

<details>
<summary>1. What's the actual difference between your laptop and "an environment," in the sense the term is used for dev/staging/prod?</summary>
Nothing structural — it has software, daemons, network reach, and credentials just like they do. The difference is that dev/staging/prod typically have change control and monitoring around them, and your laptop doesn't. It's an environment that nobody is watching.
</details>

<details>
<summary>2. Why doesn't "is my laptop on my home network" answer the reach question anymore?</summary>
Because Tailscale puts it on the same private mesh as your droplet, and Cloudflare tunnels can expose something running on it to the public internet without any router configuration. Local network boundaries stopped being the boundary that matters once you deliberately punched holes through them for convenience.
</details>

<details>
<summary>3. Give one example of a "cheap now, expensive later" habit from this lesson, and say why it's cheap now specifically.</summary>
A separate SSH key for prod-adjacent hosts. It's cheap now because it's one `ssh-keygen` and one config block — no change to your daily workflow. It's expensive to retrofit later because by then you have to audit every place the shared key is loaded and rotate it under whatever pressure caused you to notice the problem.
</details>

<details>
<summary>4. Why is a second SSH key that lives in the same ssh-agent, used from the same terminal profile, not actually a meaningful separation?</summary>
Because the separation needs to change what a single mistake or compromise can reach. If both keys are loaded into the same agent and used interchangeably from the same context, a mistake in that context still has full reach — the second key is decorative, not a boundary.
</details>

<details>
<summary>5. An agentic Claude Code session is running in a directory on your laptop with broad permissions. What determines its actual blast radius?</summary>
The machine's blast radius, not the agent's. The agent can only reach what the laptop it's running on can reach — the same SSH keys, the same Tailscale network membership, the same tunnels. Scoping the agent's permissions matters, but it operates inside whatever ceiling the machine itself sets.
</details>

<details>
<summary>6. When is it *not* worth doing this checklist for a project?</summary>
When the project has no real reach — a disposable local prototype with no droplet connection, no tunnel, no prod-adjacent credentials. There's no blast radius to shrink because nothing extends beyond the machine. The habit earns its keep on your daily-driver setup and anything touching the droplet, not on every throwaway experiment.
</details>

## Terms used

See [../dictionary.md](../dictionary.md) for: blast radius, tunnel, mesh network, credential scope, terminal profile.

## Going deeper

- [./L02-the-yolo-catalogue.md](./L02-the-yolo-catalogue.md) — the specific skip-the-check affordances (agent bypass flags, `--force`, disabled TLS, `sudo`) that widen this same blast radius one keystroke at a time.
- [./L04-credential-hygiene-at-the-keyboard.md](./L04-credential-hygiene-at-the-keyboard.md) — where credentials specifically accumulate on this machine and how to keep the accident case boring.
- [./L05-agentic-workflow-hygiene.md](./L05-agentic-workflow-hygiene.md) — once you've narrowed what the machine can reach, this is how you narrow what an agent running on it is allowed to do with that reach.
- [../../production-access-discipline/_index.md](../../production-access-discipline/_index.md) — the human-side counterpart: how you're allowed to reach production, independent of what your machine is technically capable of.
- [../../secrets-management/_index.md](../../secrets-management/_index.md) — the deeper treatment of credential storage and rotation, beyond the "don't let one machine hold the skeleton key" framing here.
