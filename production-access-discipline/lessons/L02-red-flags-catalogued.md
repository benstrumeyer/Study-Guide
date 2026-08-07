# The Red Flags, Catalogued

> If you're SSH-ing straight into prod, that's a red flag. If your creds to the prod DB are sitting on your machine, that's a red flag. This lesson names the whole family of them, and what to build instead of "be more careful."

**Tier:** Novice
**Lesson handle:** production-access-discipline/lessons/L02-red-flags-catalogued.md

## TL;DR

- Six habits mark an unmanaged access regime: direct SSH into prod, prod DB creds on a laptop, a shared admin account, a long-lived personal access token, a `.env` full of production values, and a VPN whose only decision is in-or-out.
- Every one of them feels reasonable in the moment — that's exactly why they spread. Each is a local optimization (save ten minutes today) that produces a systemic cost (an unbounded, unattributable, unrevocable path into your running system) discovered only during an incident.
- "Be more careful" is not a fix, because none of these habits fail from carelessness. They fail from *structure* — a credential that never expires, an identity that isn't a person, a network decision that's binary. Careful people using a broken structure still get burned.
- The fix for each is structural too: something that expires, something that names a person, something that's brokered rather than possessed.
- This lesson is a catalogue, not the full cure — the actual replacements (identity, the access layer, short-lived credentials, JIT) each get their own lesson later in this guide. Read this one to learn to *recognize* the smell.
- You will find at least one of these on your own droplet. That's not a confession, it's the starting condition every engineer who owns infrastructure shares — this guide exists to move you off it.

## Intuition

Picture a building where the front door has one master key. Every employee, every contractor, every past employee who never turned theirs in — all holding a copy of the exact same key, cut from the exact same blank, opening the exact same lock.

Now something goes missing from the building. Security pulls the log. The log says: "the front door opened at 3:14 AM." That's all it says. It can't say who, because the key doesn't know who's holding it — it only knows it fits the lock. To find out who was in the building, you now need alibis, camera footage, guesswork. The key itself gave you nothing.

That's what a shared admin account, a static SSH key, a `.env` full of prod values, and a long-lived token all have in common: they are all master keys. They open the door. They don't say who opened it, and they never stop opening it until someone remembers to change the lock — which, since it's a master key everyone shares, means coordinating a rekey across every person who was ever handed a copy. Nobody does that on a Tuesday, so it doesn't get done.

The fix a serious access regime reaches for is not a *better* master key. It's replacing the master key with a badge reader: something issued to one named person, valid for a window, logged on every use, and revocable individually without touching anyone else's access. Every red flag below is a master key. Every replacement is a badge reader.

## What's actually happening

### Red flag 1 — SSH-ing straight into production

**Why it feels reasonable:** it's one command, it's the tool you already know, and it's *fast*. `ssh deploy@prod-host` gets you a shell in two seconds. Compare that to whatever the "proper" path costs — a request, a broker, a session that expires — and the direct route wins on every axis except the one that matters.

**What it actually costs:** the connection terminates at a human's terminal with no intermediary that knows anything about the session other than "an SSH connection happened, authenticated with this key." There's no per-command record beyond what the shell history on that box happens to keep (which the person with the shell can also edit or clear). If the key that got you in is ever used from somewhere you didn't authorize — a stolen laptop, a compromised CI runner that had the same key baked in — the path from "attacker" to "root shell on the database host" is exactly as short as yours. You built the shortcut for yourself; it's a shortcut for whoever else gets the key too.

**Structural replacement:** there should be no route from a laptop to a production shell at all. Access goes through a broker — a bastion at minimum, an identity-aware proxy properly — that authenticates the human, authorizes the specific action, issues a short-lived credential, and records the session. That's the entire subject of [L04 — The Access Layer](./L04-the-access-layer.md) and [L05 — Short-Lived Everything](./L05-short-lived-everything.md); this lesson just needs you to recognize that a working `ssh` command straight to a prod hostname is the smell, not a convenience.

### Red flag 2 — prod DB credentials sitting on your machine

**Why it feels reasonable:** you needed to check one row, one time, to debug something. Pulling the connection string into a local `psql` or a GUI client (TablePlus, DBeaver, Azure Data Studio) is the fastest way to look. So you save it. Now it's saved forever, because nobody goes back to delete a saved connection.

**What it actually costs:** a database credential on a laptop is now subject to every risk the laptop carries — disk theft, malware, a misconfigured backup tool that syncs `~/.config` to a personal cloud account, a screen-share where the connection panel is visible for half a second. And it's *primary* access: most local DB clients don't distinguish read from write, so "I just wanted to look" and "I can drop the table" are the same credential. Worse, it's usually a credential that was never scoped to you — it's the same connection string three other people also have saved locally, which means revoking it because your laptop was compromised means rotating it for everyone.

**Structural replacement:** humans should reach production data through a read-only path with a short statement timeout, ideally against a replica rather than the primary — never a raw primary connection string held locally. That pattern is built out fully in [L09 — Operating Without Standing Access](./L09-operating-without-standing-access.md); the credential-lifetime half of it is in [L05 — Short-Lived Everything](./L05-short-lived-everything.md). For now: if you can open your DB client right now and connect to prod without requesting anything, that's the flag.

### Red flag 3 — a shared admin account

**Why it feels reasonable:** setting up individual accounts for every person and every service is *work* — IAM users, SSH keypairs, permission sets, onboarding steps. One shared `admin` login (or one shared root droplet password, or one shared cloud console login) is one thing to remember and zero things to provision per new person.

**What it actually costs:** this is the master-key problem stated directly. A shared account has no way to answer "who did this" — every action taken through it is attributed to the account, not the person typing. When someone leaves the team, the account either still works for them (nobody rotated the password) or gets rotated and now everyone else has to be told the new one out of band, usually over Slack, usually in plaintext. Both outcomes are bad, and there's no third option with a shared account — the structure doesn't support "remove this one person's access" as an operation, only "change the shared secret for everyone."

**Structural replacement:** every human identity that can act on production is a named account, ideally behind SSO, ideally with MFA, and privileged actions are attributable to that name in an audit log. This is the entire subject of [L03 — Identity Before Access](./L03-identity-before-access.md) — read it next if this is the flag you're carrying.

### Red flag 4 — a long-lived personal access token

**Why it feels reasonable:** a GitHub PAT, a cloud API key, a CI service token — you generate it once, paste it into a script or a CI secret, and it works forever. No expiry to fight with, no refresh flow to build. It's the "set it and forget it" option, and "forget it" is doing a lot of work in that sentence.

**What it actually costs:** a token with no expiry is a token that, once leaked — committed to a repo, logged by an overly verbose script, pasted into the wrong Slack channel — stays valid until someone notices and manually revokes it. Long-lived tokens are the single most common thing security scanners find in public repos precisely because they're the kind of credential nobody thinks to rotate; there's no forcing function. And because they're usually scoped broadly (easier to generate one token with everything than to scope five narrow ones), a single leaked token often grants far more than the one task it was created for.

**Structural replacement:** short TTLs by default, scoped to the minimum the task needs, with an expectation that tokens get regenerated rather than reused indefinitely. The mechanism — SSH certificate authorities, session-bound role assumption, dynamic secrets — is the whole subject of [L05 — Short-Lived Everything](./L05-short-lived-everything.md); storage and rotation of the secrets themselves is covered in [secrets-management](../../secrets-management/_index.md), which this lesson deliberately doesn't re-teach.

### Red flag 5 — a `.env` file holding production values

**Why it feels reasonable:** your app already reads config from `.env` locally. Pointing that same file at the production database, the production API keys, the production everything, means your local dev environment now behaves exactly like prod — which is genuinely useful for reproducing a bug. It's the path of least resistance, and it *works*.

**What it actually costs:** now the boundary between "my laptop" and "production" is a single file with no access control beyond your OS file permissions, frequently sitting in a project directory that gets tarred up for a backup, dragged into a zip to send a teammate "the whole project," or accidentally `git add -A`'d in a moment of hurry despite a `.gitignore` entry that only works if nobody ever creates `.env.local` or `.env.backup` alongside it. The values inside are usually the same DB credentials and API keys from red flags 2 and 4 — this is often just where those two other red flags physically live.

**Structural replacement:** local development points at local or staging resources, full stop. If a production value must be reachable for legitimate debugging, it comes from the same brokered, short-lived path everything else does — not a plaintext file that outlives the reason it was created. Where and how secrets should actually be stored and injected is the full subject of [secrets-management](../../secrets-management/_index.md); the distinction between environments that should never share credentials is covered in [environments](../../environments/_index.md).

### Red flag 6 — a VPN whose only decision is in-or-out

**Why it feels reasonable:** a VPN is the classic "secure the perimeter" model, and it's genuinely simple to reason about: connect, and you're inside the trusted network; don't connect, and you're not. One decision, one gate, done.

**What it actually costs:** the VPN's authorization model is binary — it decides whether you're *on the network*, not whether you're allowed to do the specific thing you're about to do. Once connected, a compromised VPN credential (phished, reused from a breached password list, stolen via malware) grants the same broad network reach any legitimate employee has, and lateral movement from there is a network-routing problem, not an authorization problem — because the VPN already decided "trusted" the moment you connected. Full coverage of why VPN-as-perimeter is considered obsolete, and what identity-aware access replaces it with, is in [L04 — The Access Layer](./L04-the-access-layer.md) and [L07 — Network-Level Security You Should Be Conscious Of](./L07-network-level-defence.md); a related but distinct topic — WireGuard mesh networking as Ben already uses it — is in [tailscale](../../tailscale/_index.md).

### The pattern underneath all six

```mermaid
flowchart LR
    A["Feels reasonable:\nfast, familiar, works today"] --> B["Habit spreads:\neveryone does the\nquick version"]
    B --> C["No expiry / no name /\nno bounded scope\nbuilt in"]
    C --> D["Discovered during\nan incident, not\nduring code review"]
    D --> E["Structural fix:\nsomething that expires,\nnames a person,\nis brokered"]
```
*Every red flag follows the same arc — a shortcut nobody meant to make permanent, found by an incident instead of a review.*

Notice what all six have in common: none of them are caused by a bad person doing a bad thing. They're caused by a reasonable person doing the fast thing, repeatedly, in a structure that never forces reconsideration. That's why "be more careful" doesn't work as a fix — carefulness is a property of a person on a given day, and these habits fail on a day nobody was thinking about them at all. A structural fix — something that expires on its own, something that requires a name to exist, something that has to be requested rather than already sitting there — doesn't depend on anyone remembering to be careful. It fails safe by default.

## The workflow (copy this)

Use this as a five-minute self-audit, run against your own stack right now.

1. **Check for direct SSH to anything you'd call production.**
   ```bash
   grep -riE "Host (prod|production)" ~/.ssh/config
   history | grep -E "ssh .*@(prod|production|198\.199\.)"
   ```
   If either returns a hit, you have red flag 1.

2. **Check for saved DB connections pointed at production.**
   Open your DB client of choice and look at saved connections. If any connection string contains a production hostname or the production database name, you have red flag 2 — right now, without opening a ticket or asking anyone.

3. **Check for shared accounts.**
   Ask: "if I got hit by a bus tomorrow, would anyone need to change a password that other people also use?" If yes, you have red flag 3.

4. **Audit token expiry.**
   ```bash
   gh auth token 2>/dev/null && gh api /user  # confirm which token is active
   ```
   Then check your token settings pages (GitHub → Settings → Developer settings → Personal access tokens; your cloud provider's IAM console) for any token with "No expiration" or an expiry more than 90 days out.

5. **Grep for `.env` files with production-looking values.**
   ```bash
   grep -rlE "prod|production" --include=".env*" ~/repos 2>/dev/null
   ```
   Then open the hits and check whether the values are real production credentials, not just the word "production" in a comment.

6. **Check what your VPN or tunnel actually decides.**
   If connecting grants you reach to *everything* on the private network rather than to the one specific service you needed, that's red flag 6, even if the tool itself (Tailscale, WireGuard) is a fine one — the flag is the all-or-nothing ACL, not the tool.

## Produce the artifact

Build a **Red Flag Scorecard** for your own stack: a short markdown table, one row per red flag, with three columns — *Present? (yes/no)*, *Where exactly* (the file, the account, the saved connection), and *Kill date* (a real date, not "soon"). Example:

| Red flag | Present? | Where exactly | Kill date |
|---|---|---|---|
| Direct SSH to prod | Yes | `~/.ssh/config` host `prod-droplet`, key `id_ed25519_do` | this week |
| DB creds on laptop | Yes | TablePlus saved connection "prod-pg" | this week |
| Shared admin account | No | — | — |
| Long-lived PAT | Yes | GitHub PAT "deploy-script", no expiry, scope `repo` (full) | this week |
| `.env` with prod values | Yes | `repos/panelops/.env` — real DO API token | this week |
| VPN/tunnel all-or-nothing | Yes | Cloudflare tunnel routes all of LAN, not scoped per-service | later — needs L04 |

Pick the row with the nearest kill date and actually close it before moving to L03. This guide is going to keep handing you replacement mechanisms — the scorecard is what makes sure the replacements land somewhere real instead of staying theoretical.

## Pitfalls

- **Treating this as a one-time cleanup instead of a standing check.** The tell: you did the audit once, six months ago, and haven't looked since. New tokens, new saved connections, and new `.env` files accumulate at the same rate they always did — the habits that created the first ones are still active until you replace the structure, not just the instance.
- **Fixing the instance but not the habit.** The tell: you delete the saved DB connection, then reach for "just one more quick check" next week and recreate it. Deleting today's copy of a red flag without building the replacement path (L04/L05/L09) guarantees a new copy shows up.
- **Assuming "small team" or "it's just my side project" exempts you.** The tell: reasoning "this is fine at my scale." The habits are exactly as dangerous at one engineer and one droplet as at a thousand-person org — what changes with scale is only how many people share the blast radius, not whether the blast radius exists.
- **Confusing "I rotated the credential" with "I fixed the red flag."** The tell: you generate a new PAT with the same no-expiry setting. Rotation without a structural change (an actual TTL, an actual broker) just resets the clock on the same problem.
- **Scoping the audit to servers and forgetting SaaS admin panels.** The tell: you checked SSH and DBs but never asked whether your Cloudflare, DigitalOcean, or GitHub org owner login is itself a shared or unexpiring credential — those consoles are production too.

## Common misconception

> "These are compliance checkboxes for big companies with auditors. On my own project, I *am* the auditor, so it doesn't matter."

The audit is not what makes these dangerous — the audit only makes them *visible*. A leaked long-lived token, a stolen laptop with saved prod DB creds, a shared password nobody remembers to rotate: all of these hurt exactly as much on a one-person project as inside a regulated org. The org just has a formal process that forces the discovery before an incident does; without one, you find out the same way everyone eventually does — during the incident, when it's expensive.

> "SSH-ing into my own droplet is different, because it's *my* droplet."

Ownership of the box doesn't change what the key does once it leaves your control — a stolen laptop, a compromised dependency in a script that reads `~/.ssh`, or a backup tool that syncs your SSH directory somewhere you didn't intend all bypass "it's my droplet" entirely. The risk isn't about permission to access the box; it's about how much reaches an attacker the moment any one credential is compromised.

## Check yourself

<details><summary>Q1: Why doesn't "just be more careful" fix any of these six red flags?</summary>

Because none of them fail from a moment of carelessness by an otherwise-diligent person — they fail from a structure that has no expiry, no name, and no bounded scope built in. A careful person using a shared account, a static key, or a no-expiry token is still exposed the day their laptop is stolen or their credential leaks, regardless of how careful they were being. The fix has to change the structure (something that expires, something that's named, something that's brokered) because carefulness isn't a property the structure can rely on.
</details>

<details><summary>Q2: What do a shared admin account and a `.env` file with production values have in common, structurally?</summary>

Both are master keys — a single credential that grants broad access, is shared or copied across contexts, has no built-in expiry, and can't answer "who used this" on its own. The shared account fails to attribute an action to a person; the `.env` file fails to bound where a credential can travel. Both require a coordinated, manual rotation across everyone who holds a copy when something goes wrong, which is exactly why neither gets rotated in practice.
</details>

<details><summary>Q3: Why is a long-lived personal access token more dangerous than the same token with a 90-day expiry, even if neither ever leaks?</summary>

Because "even if it never leaks" isn't the risk model — the risk model is "when it eventually does leak, how long is the window of exposure and how much has to happen manually to close it?" A no-expiry token stays valid until a human notices and revokes it, which could be months. A 90-day token bounds the exposure window automatically, with no human action required, even if nobody ever notices the leak at all.
</details>

<details><summary>Q4: A VPN gets you "in," then your production database is reachable to anyone else also connected. What's the actual authorization gap here?</summary>

The VPN's decision is binary — connected or not — and stops there. It doesn't ask "is this specific identity allowed to reach this specific database for this specific purpose right now." Once inside, reachability is a network-routing fact, not an authorization decision, so a single compromised VPN credential grants the same broad reach as any legitimate connected user, and containing it becomes a network segmentation problem after the fact instead of an access decision made up front.
</details>

<details><summary>Q5: You just deleted a saved production DB connection from your local client. Have you actually closed the red flag?</summary>

No — you've removed one instance of it. The underlying habit (reaching for a live primary connection whenever you want to check something) is still active, and without a replacement path (a read-only console against a replica, a short statement timeout, a brokered session) the same saved connection reappears the next time you need to "just check one row." Closing the red flag means the replacement path exists and is the path you'd actually reach for next time, not just that today's saved connection is gone.
</details>

## Terms used

- Blast radius → [../dictionary.md](../dictionary.md)
- Standing access → [../dictionary.md](../dictionary.md)
- Bastion / access broker → [../dictionary.md](../dictionary.md)
- Short-lived credential / TTL → [../dictionary.md](../dictionary.md)
- Break-glass account → [../dictionary.md](../dictionary.md)
- Identity-aware proxy → [../dictionary.md](../dictionary.md)

## Going deeper

- [L01 — Deployment Is What Makes It Real](./L01-deployment-makes-it-real.md) — if you haven't inventoried every path from your laptop to production yet, that comes before this catalogue means much.
- [L03 — Identity Before Access](./L03-identity-before-access.md) — the direct fix for red flag 3 (shared accounts) and the foundation everything after it builds on.
- [L04 — The Access Layer](./L04-the-access-layer.md) — the direct fix for red flags 1 and 6 (direct SSH, all-or-nothing VPN).
- [L05 — Short-Lived Everything](./L05-short-lived-everything.md) — the direct fix for red flags 2 and 4 (standing DB creds, no-expiry tokens).
- [secrets-management](../../secrets-management/_index.md) — where credentials should actually live instead of a `.env` file (red flag 5); this guide doesn't re-teach storage, only the access path to it.
- [environments](../../environments/_index.md) — why local, staging, and production should never share credentials in the first place.
