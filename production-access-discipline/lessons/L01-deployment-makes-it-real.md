# Deployment Is What Makes It Real

> Code in GitHub can't delete a customer's data. The running process on your droplet can. Everything in this guide exists because that gap is real.

**Tier:** Beginner
**Lesson handle:** L01-deployment-makes-it-real

## TL;DR

- Source code, a build artifact, and a running production system are three different things with three different risk profiles — only the last one can hurt anyone.
- "Access to production" means a human or process can reach the running system: SSH in, open a DB console, call an admin API, read a secret. That's the thing this whole guide governs.
- **Blast radius** is what a credential or session can do if it's misused, right now, by anyone holding it — not what you intend to do with it.
- **Standing access** — a path that's open all the time whether or not anyone is using it — is the default failure mode. It costs you every second it exists, even the seconds nobody's looking.
- The instinct to build here: stop thinking "my laptop can reach everything, and that's convenient." Start thinking "my laptop can reach nothing, and I request a bounded path when I have a bounded reason."
- The first artifact in this guide is not a tool or a policy — it's a list. You're going to write down every way your own machine can currently touch something real.

## Intuition

You keep a spare house key under the mat. It's convenient — you never get locked out. It's also a standing, unattributed, unaudited path into your house that exists 24/7 whether you're home, asleep, on vacation, or dead. Anyone who finds it has exactly your access, and there's no log of who used it or when.

That's a `.env` file with production database credentials sitting on a developer laptop. That's a root SSH key with no passphrase, valid forever, sitting in `~/.ssh/`. That's a shared "admin" login three people know the password to. None of these things are being *used* maliciously most of the time — they're just *there*, waiting, the way the key under the mat is there. The cost isn't "someone will definitely use it." The cost is that the path exists at all, priced in every second, whether or not it's ever walked.

Now contrast that with a hotel key card. It's cut for one guest, works on exactly one door, expires at checkout, and the front desk has a timestamped log of who was issued which card for which room and when it stopped working. If a maid, a guest, and a manager all walk into 214, the hotel can tell you which one used a key and which one used a passkey override — and the passkey override itself is logged and rare. That's what a mature access layer looks like: **narrow, temporary, attributable, and revocable by design** — not because someone remembered to be careful, but because the system doesn't offer any other shape.

Ben already runs a spare-key house: a DigitalOcean droplet he SSHs into directly, Cloudflare tunnels he stood up himself, cloud accounts with passwords he knows by heart. None of that is wrong for a one-person side project — the stakes are his own. The upgrade this guide teaches is the muscle memory for when the stakes stop being only his own.

## What's actually happening

### Three different things that get flattened into "the code"

When people say "the code," they usually mean one of three distinct artifacts, and conflating them is where a lot of sloppy security thinking starts:

1. **Source** — the text in your git repository. It describes what *should* happen. It has no runtime, holds no customer data, executes nothing on its own. A leaked repo is a confidentiality problem (IP, maybe secrets accidentally committed) but by itself it does not have a blast radius against anyone's data — it has to be built and run first.
2. **Build artifact** — a compiled binary, a Docker image, a deployed static bundle. Closer to real, but still inert until something schedules it and points it at real infrastructure — real database connection strings, real API keys, real traffic.
3. **Running production system** — the artifact, executing, wired to real databases holding real customer data, real payment processors, real users depending on it right now. This is the only one of the three that can actually hurt someone. This is the thing "production access" refers to.

The reason this distinction matters for *this* guide specifically: engineers are trained from day one to secure source (code review, branch protection, secret scanning — see [`../secrets-management/_index.md`](../../secrets-management/_index.md) and [`../supply-chain-security/_index.md`](../../supply-chain-security/_index.md)) and to secure the build (CI/CD hardening — see [`../cicd-pipelines/_index.md`](../../cicd-pipelines/_index.md)). Far fewer engineers have ever been handed a rule for securing the *path a human takes to reach step 3*. That's the gap this guide fills. It's not about the application's security surface (see [`../owasp-top-10/_index.md`](../../owasp-top-10/_index.md)) or the network's security surface (see [`../networking/_index.md`](../../networking/_index.md)) — it's about **who can get in, through what door, proven how**.

### Blast radius: what the credential can do, not what you'll do with it

Blast radius is a simple question asked honestly: *if this credential, session, or key were used right now by someone other than its intended holder, what is the worst thing that happens?*

A read-only credential against a staging replica: small blast radius. A root SSH key to the box running the production database, with no MFA, no expiry, and a copy sitting in a laptop's `~/.ssh/` folder: enormous blast radius — that key can read every customer record, drop every table, and pivot to anything else reachable from that host. The credential doesn't know or care that you're a trustworthy person who'd never misuse it. It only knows what it's capable of if it leaves your control — through phishing, a stolen laptop, a compromised dependency, or you just fat-fingering the wrong command against the wrong host at 2 a.m.

This is why "I trust myself" is not a security control. Blast radius isn't a statement about your intentions; it's a statement about the credential's *capability*, full stop.

### Standing access: the cost of a path that's always open

**Standing access** is any path to production that exists continuously, independent of whether it's currently being used: a permanent SSH key, an always-valid VPN certificate, a cloud IAM user with a password that never rotates, a shared login three people remember. The alternative — what most of this guide builds toward — is access that is **requested, bounded, and expires**: you ask for a window, you get exactly the door you asked for, and when the window closes the door is gone, whether you remembered to close it or not.

Standing access is attractive because it's *convenient* — no request, no wait, no friction. That convenience is exactly its cost. A standing path is a target 24 hours a day: it can be phished, socially engineered, found in a leaked laptop backup, or just misused on a bad night, and it will still be sitting there open the next morning whether anyone touched it or not. A bounded path only exists for the minutes it's needed, so there's a vastly smaller window in which any of that can happen, and a paper trail (who requested it, for what, for how long) attached every time it does.

None of this claims that request-and-expire access is *free* — every gate you build is friction someone will feel, and friction that's slower than the workaround gets routed around (this recurs at [`L09`](./L09-operating-without-standing-access.md) and [`L10`](./L10-designing-the-regime.md)). The point of this lesson is only that the friction is *buying something real*: a shrinking of the window and a paper trail, not busywork for its own sake.

### Why this gets treated as a security boundary at all

If application code is going to have bugs (it always will), and infrastructure is going to have misconfigurations (it always will), the access layer is the thing standing between "a mistake happened" and "a mistake happened *and* an unaccountable number of people or unrevoked credentials could have caused or worsened it." A hardened access layer doesn't prevent every incident — it bounds *who could have caused it* and *how fast the door can be shut*. That's a genuinely different, and cheaper-to-maintain-forever, kind of security investment than most people expect: harden the path once, and it pays out for years, in contrast to application-level security which needs continuous attention as the app itself keeps changing (see [`../defense-in-depth/_index.md`](../../defense-in-depth/_index.md) for how these layers stack).

```mermaid
flowchart LR
    A["Source<br/>(git repo)"] -->|build| B["Build artifact<br/>(image / binary)"]
    B -->|deploy| C["Running production system<br/>(real data, real users)"]
    D["Your laptop"] -.->|"today: direct, standing"| C
    D -.->|"target: requested, bounded, expiring"| E["Access layer<br/>(the seam you harden once)"]
    E --> C
    style C fill:#7a2e2e,color:#fff
    style D fill:#2e4a7a,color:#fff
    style E fill:#3a6b3a,color:#fff
```
*Only the running system carries real blast radius — and today, your laptop is the shortest path to it.*

## The workflow (copy this)

This lesson's job is to get you from "I've never written this down" to "I have a complete, honest list of every way my machine currently reaches something real." Do these in order.

1. **List every host you can SSH into.**
   ```bash
   # Check your SSH config and known_hosts for every remote you've ever touched
   cat ~/.ssh/config
   cat ~/.ssh/known_hosts | awk '{print $1}' | sort -u
   ```
   For each one: is it production, staging, or genuinely disposable? Write down which.

2. **List every long-lived key sitting on disk.**
   ```bash
   ls -la ~/.ssh/
   # Any private key with no passphrase and no expiry is a standing credential
   ```
   Note the age of each key. A key you generated two years ago and have never rotated is exactly the "spare key under the mat" from the Intuition section.

3. **List every tunnel and mesh network your machine is a member of.**
   ```bash
   tailscale status
   # or, for Cloudflare tunnels you've configured:
   cloudflared tunnel list
   ```
   Each entry is a standing path from this laptop into something. Note what's on the other end of each.

4. **List every cloud account session and access key.**
   ```bash
   aws configure list
   cat ~/.aws/credentials   # note: just reading this shows you what's sitting there in plaintext
   az account show
   ```
   Anything in `~/.aws/credentials` as a static access key (not an SSO-brokered temporary session) is standing access by definition — this gets addressed head-on in [`L05`](./L05-short-lived-everything.md).

5. **List every database your machine can reach directly, and how.**
   Check for connection strings in shell history, `.env` files, or app config that point at anything other than `localhost`:
   ```bash
   grep -ril "DATABASE_URL\|CONNECTION_STRING" ~/repos --include="*.env*"
   ```
   For each hit, note: does this point at production? Is the credential a full read/write superuser, or something scoped?

6. **For every item above, write down three things**: what it can reach, what it can *do* there (read-only? admin? root?), and whether it expires on its own or persists until you manually revoke it.

That list — not a diagram, not a tool, not a policy doc — is the actual surface this entire guide exists to shrink. Every later lesson in this guide (identity, the access layer, short-lived credentials, JIT, audit) is a specific technique for taking one row off that list, or turning a standing row into a bounded one.

## Produce the artifact

Build **your own access inventory** — a single markdown table, checked in wherever you keep your own notes (or start it as a page in your paperstack). One row per path you found in the workflow above:

| Path | Reaches | Privilege level | Standing or bounded? | Credential location | Notes |
|---|---|---|---|---|---|
| SSH `ssh root@203.0.113.42` | droplet `app-01` | root, full disk | Standing (key never expires) | `~/.ssh/id_ed25519`, no passphrase | Direct prod SSH — flagged in L02 |
| Tailscale | droplet, home network | full network member | Standing | Tailscale device auth | — |
| `~/.aws/credentials` | AWS account | full IAM user perms | Standing | plaintext on disk | Static key, no rotation |
| `DATABASE_URL` in local `.env` | production Postgres | superuser read/write | Standing | plaintext `.env` file | — |

Do this honestly, including the embarrassing rows. This table is not for anyone else yet — it's the baseline you'll diff against at the end of [`L10`](./L10-designing-the-regime.md), when you write the one-page access policy and can point at exactly which rows got closed.

## Pitfalls

- **"It's just my own droplet, who cares."** — The tell: reasoning about risk from your identity ("I'm trustworthy") instead of the credential's capability (what happens if this specific key leaves your control). Scale doesn't change the shape of the mistake, only its cost when it lands.
- **Treating "I have a password manager" as equivalent to "this access is bounded."** — The tell: a strong, well-stored password is still a standing credential if it never expires and works forever once entered. Strength and duration are different axes; see [`../secrets-management/_index.md`](../../secrets-management/_index.md) for storage, but duration is this guide's problem.
- **Skipping the inventory because "I already basically know what I have access to."** — The tell: when asked to actually write it down, people routinely find a forgotten tunnel, an old key, or a `.env` they didn't remember copying to a second machine. The list is the exercise; a mental model of the list is not the same artifact.
- **Confusing "the repo is private" with "production is secure."** — The tell: conflating source-level confidentiality (who can read the GitHub repo) with runtime blast radius (who can reach the running system). A private repo with a public, unauthenticated admin endpoint is still wide open.
- **Assuming this is a "big company" problem.** — The tell: waiting for headcount or a compliance mandate before building any of this. The access layer is cheapest to build small, before there are five people's worth of standing habits to unwind.

## Common misconception

> "If my code is reviewed and my repo is private, my production system is secure."

Code review and repo privacy protect the *source*. They say nothing about who can SSH into the box running that code, who holds the database credential, or whether that credential expires. A perfectly reviewed, perfectly private codebase can still be one leaked `.env` file away from a full data breach — because the breach doesn't happen at the source layer, it happens at the access layer, and that's a separate thing to secure on purpose.

> "Production access is a policy problem for security teams, not something I build myself."

At one-person or small-team scale, there is no separate security team — the engineer running the droplet *is* the access layer, whether or not they've named it that. Waiting for someone else to formalize this means running with zero access discipline in the meantime. The discipline is buildable solo, starting today, on infrastructure you already own.

## Check yourself

<details>
<summary>1. Why doesn't a leaked GitHub repo, by itself, have a "blast radius" against customer data?</summary>

Because source code is inert — it describes behavior but isn't running anywhere. It has to be built and deployed against real infrastructure (real database, real API keys, real traffic) before it can act on anything. The blast radius exists at the running-system layer, not the source layer, even though a leaked repo can still be a serious confidentiality or IP problem.
</details>

<details>
<summary>2. You have an SSH key that's five years old, has no passphrase, and you've never rotated it. Is this standing access or bounded access, and why does the distinction matter?</summary>

Standing access — it works forever, for anyone who obtains it, with no expiry and no request step. It matters because the cost of a standing credential is priced in continuously (every day it exists is a day it could be stolen or misused) versus a bounded credential, which only carries risk for the narrow window it's valid.
</details>

<details>
<summary>3. A teammate says "I trust myself, I'd never misuse this admin key." Why doesn't that answer the blast-radius question?</summary>

Blast radius is a question about what the *credential* can do if it ends up in the wrong hands — through phishing, a stolen device, a compromised dependency, or simple human error — not a question about the holder's intentions. Trustworthiness doesn't shrink what the key is capable of once it leaves the trusted person's control.
</details>

<details>
<summary>4. Why is the access layer described as something you "harden once and benefit from for years," in contrast to application security?</summary>

Application code changes constantly, so its security surface needs continuous re-review as features ship. The access layer — who can reach production, through what path, proven how — is comparatively stable infrastructure. Getting it right (identity-based, short-lived, bounded) pays out passively for years, rather than requiring the same ongoing vigilance application code does.
</details>

<details>
<summary>5. What's the actual deliverable of this lesson, and why is it a list instead of a diagram or a tool?</summary>

A personal access inventory: every SSH host, key, tunnel, cloud session, and database connection your own machine can currently reach, with its privilege level and whether it's standing or bounded. It's a list rather than a diagram because the goal is completeness and honesty about what exists today — every later lesson in this guide is a technique for removing or bounding one row of that exact list.
</details>

## Terms used

- Blast radius — [`../dictionary.md`](../dictionary.md)
- Standing access — [`../dictionary.md`](../dictionary.md)
- Build artifact — [`../dictionary.md`](../dictionary.md)
- Access layer — [`../dictionary.md`](../dictionary.md)
- Bounded access — [`../dictionary.md`](../dictionary.md)

## Going deeper

- Next in this guide: [`L02-red-flags-catalogued.md`](./L02-red-flags-catalogued.md) — turn the inventory you just built into a named list of red flags, and kill one this week.
- Where credentials should actually live once you stop keeping them on your laptop: [`../secrets-management/_index.md`](../../secrets-management/_index.md)
- What "production" means as an environment, distinct from the path used to reach it: [`../environments/_index.md`](../../environments/_index.md)
- How to change production safely once you're allowed near it: [`../processes/safe-change/_index.md`](../../processes/safe-change/_index.md)
- The layered-defense idea that this guide's single seam fits into: [`../defense-in-depth/_index.md`](../../defense-in-depth/_index.md)
