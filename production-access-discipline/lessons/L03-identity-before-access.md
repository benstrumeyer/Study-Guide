# Identity Before Access

> Before you can decide what someone is allowed to do, you have to know, for certain, who they are. Everything else in this guide — short-lived credentials, JIT elevation, session recording — is built on top of that one fact.

**Tier:** Novice
**Lesson handle:** L03-identity-before-access

## TL;DR

- **Authentication** answers "who are you." **Authorization** answers "what are you allowed to do." You cannot have working authorization if authentication is shared or anonymous — the permission check is only as good as the identity behind it.
- A strong shared credential (root's password, one droplet SSH key everyone has, one admin token in a group chat) is still a broken access control, no matter how long or random it is. Strength of secret and quality of attribution are different axes.
- Shared credentials fail three specific ways: **can't be revoked per-person** (revoking it locks out everyone), **can't answer "who"** (a log entry says "root did X," not "Ben did X"), and **outlive offboarding** (nobody remembers to rotate it when someone leaves, so it just... doesn't get rotated).
- SSO isn't a login convenience feature — it's the single front door that makes every downstream system inherit one identity provider's notion of who's real, who's still employed, and who just got their MFA revoked.
- Human identities, service accounts, and workload identities are three different categories that get accidentally collapsed into "a login" — collapsing them is where most of the damage starts.
- On a one-person droplet the discipline still applies: named accounts, MFA where it's available, no root login, no password login, and the willingness to actually go read the auth log and confirm it says a name and not a mystery.

## Intuition

Picture two apartment buildings.

Building A has a single front door key. Everyone who's ever lived there, worked there, or fixed something there has a copy. The lock has never been rekeyed because nobody's sure who has copies anymore. When something goes missing from a unit, the building log says "the front door opened at 2:14 AM" — and that's the entire investigation. It doesn't say whose key it was, because it can't; every key is identical.

Building B has a doorman and individually-badged key fobs. Every fob is tied to one resident's name in the building's system. When someone moves out, their fob is deactivated — not reissued, not "please give it back," just switched off centrally. The log says "unit 4C's fob opened the door at 2:14 AM," and unit 4C's badge photo is right there.

Building A's lock might be an extremely well-made lock. Pick-resistant, expensive, drilled steel. It doesn't matter. The lock's strength was never the vulnerability — the fact that **the same key opens the door for everyone, forever, and the log can't tell them apart** is the vulnerability. That's the difference between a strong secret and a real identity system, and it's exactly the gap between "one root password on the droplet that you and your cousin both know" and "two named accounts, each with their own key, each showing up by name in the log."

## What's actually happening

### Authentication vs. authorization — two separate questions, one common mistake

Authentication is the proof-of-identity step: a password, a key, a fingerprint, an MFA code. Authorization is the decision step that comes after: now that I know who you are, what are you allowed to touch. The mistake that produces most bad access setups is treating these as one step — "you got in, so you must be allowed to be here." SSH's `authorized_keys` file conflates them almost by design: possessing the private key both authenticates you *and* implicitly authorizes whatever that account can do. There's no separate "who is this" step from "what can they do" step — they're fused into one file on disk.

Once you deliberately split the two questions, you can ask them independently: authentication can get stronger (MFA, short-lived certs, hardware keys) without authorization changing, and authorization can get more granular (this person can read but not write, this person can reach staging but not prod) without touching how anyone proves who they are. Splitting the two is what makes the rest of this whole guide possible — every later lesson on short-lived credentials, JIT access, and audit trails assumes authentication and authorization are separately engineered, not one fused login event.

### Three kinds of "identity" that get collapsed into one

It's worth naming these because production systems have all three, and treating them the same is a recurring source of trouble:

1. **Human identity** — a person, tied to an email, a name, an HR record if the org has one, an SSO account. Should always be individually attributable. This is what MFA protects.
2. **Service account** — a non-human identity representing an application or automated process (a CI pipeline, a cron job, a backup script). Not tied to a specific person, but should still be tied to a specific *purpose*, narrowly scoped, and ideally short-lived or rotated rather than a permanent static credential sitting in a config file.
3. **Workload identity** — the modern refinement of a service account: instead of a static credential the workload holds, the *platform* attests to what the workload is (this is pod X in cluster Y, this is instance Z in this account) and issues short-lived credentials based on that attestation, with nothing long-lived to leak. (Deeper cloud-specific mechanics of this belong in `../../kubernetes/_index.md` and `../../aws/_index.md` — not re-taught here.)

The failure mode is using a human's personal credential to authenticate a service (a deploy script that SSHes in using someone's personal key), or using a shared service-style credential for a human ("just use the deploy key to SSH in, it's easier"). Both directions blur who — or what — actually did something, and blurring that is precisely what this lesson exists to stop.

### Why a strong shared credential is still broken

Say the droplet's root password is 40 random characters, stored in a password manager, never guessed, never brute-forced. It's cryptographically excellent. It's still a broken access control, for three specific, structural reasons — not vague ones:

**It can't be revoked per-person.** If two people know it and one of them needs to lose access — they left the project, their laptop was stolen, you just don't trust them anymore — your only lever is to change the password for *everyone*, then redistribute the new one to everyone else. There is no scalpel here, only an axe. Compare that to a named account with its own key: revoke that one key, nobody else notices.

**It can't answer "who."** The auth log, the sudo log, the shell history on the box — all of it says `root`. If something breaks at 3 AM and you need to know whether it was your change or your cousin's, the logs are useless. Attribution isn't a nice-to-have for a post-incident retro; it's the entire mechanism by which "what happened" gets reconstructed instead of guessed at.

**It outlives offboarding.** This is the quiet one. A named account tied to a person naturally prompts the question "should this still exist?" when that person leaves. A shared secret prompts nothing — nobody owns the reminder to rotate it, so it just persists, known by an ever-growing and increasingly untracked set of people, for however long the system lives. This is exactly the "long-lived credential" failure mode `../secrets-management/_index.md` covers from the storage side; this lesson is naming why it's an *identity* failure, not just a storage hygiene one — the problem isn't where the secret sits, it's that no single person is tied to it.

### SSO as the single front door

Single sign-on isn't primarily a convenience feature ("I don't need six passwords"). Its real job is making every downstream system defer identity decisions to one place. When someone's employment ends, disabling their SSO account is supposed to cut off everything at once — the VPN, the cloud console, the internal wiki, the deploy tool — because all of them check with the same identity provider instead of maintaining their own separate password.

The moment a system has its own local account *outside* SSO — a database with its own user table, a server with its own local admin account, an app with a separate login — it becomes a place where offboarding can silently fail to reach. That standalone local account is invisible to whoever runs the "deactivate this person everywhere" checklist, because there is no single checklist; there's SSO's reach, and then there's every exception to it. Every exception to SSO is a door that offboarding doesn't check.

MFA on top of SSO matters for a related but distinct reason: it raises the cost of *impersonating* an identity even if the password backing it leaks. Authentication proving who you are only holds up if the thing proving it can't trivially be handed to, guessed by, or phished away from someone else.

## The workflow (copy this)

This is the droplet-scale version of "identity before access" — the same shape scales up when there's a team and an actual SSO provider, but the mechanics below are ones a single engineer can run today.

```bash
# 1. Create a named account for yourself — never operate as root day-to-day
sudo adduser ben
sudo usermod -aG sudo ben

# 2. Set up SSH key auth for the named account (do this BEFORE disabling password login)
ssh-copy-id ben@your-droplet-ip
# or manually append your public key:
mkdir -p ~/.ssh && chmod 700 ~/.ssh
# paste your public key into ~/.ssh/authorized_keys on the droplet, chmod 600 it

# 3. Confirm key-based login works for the named account before touching anything else
ssh ben@your-droplet-ip   # should log in without a password prompt

# 4. Harden sshd: no root login, no password login, key-only
sudo nano /etc/ssh/sshd_config
```

```text
# /etc/ssh/sshd_config — the three lines that matter for this lesson
PermitRootLogin no
PasswordAuthentication no
PubkeyAuthentication yes
```

```bash
# 5. Restart sshd and verify from a SEPARATE terminal before closing your current session
sudo systemctl restart sshd
ssh ben@your-droplet-ip   # test in a new window — don't close your working session yet

# 6. Confirm sudo actions land under YOUR name, not root's
sudo whoami                # returns "root" — that's expected, sudo elevates
sudo tail -n 20 /var/log/auth.log     # Debian/Ubuntu
# or: sudo journalctl -u sshd -n 20   # systemd-based logging
# look for lines like: "ben : TTY=pts/0 ; USER=root ; COMMAND=/usr/bin/whoami"
# the identity that matters is the "ben :" prefix, not the USER=root it's elevating to
```

The line to actually go find in that log is the one with your username on the left of the colon, before `USER=root`. That's the difference between "root did something" and "a named person elevated to root to do something" — same effective privilege, completely different accountability.

If there's a second person operating this box, they get their own `adduser` account and their own key. Not a shared key added to the same `authorized_keys` file for two people — a genuinely separate account, so revocation and log attribution both stay per-person.

## Produce the artifact

Build a one-page **identity inventory** for your own droplet (or any box you run) — a plain table, not a diagram, because the point here is enumeration, not flow:

| Account name | Type (human / service / workload) | Auth method | Tied to a specific person? | MFA? | Still needed? |
|---|---|---|---|---|---|
| `ben` | human | SSH key | yes — Ben | n/a at OS level | yes |
| `root` (login disabled) | — | disabled | — | — | — |
| `deploy-bot` | service | SSH key, restricted to one deploy script | no — CI pipeline | n/a | yes, scoped to one command via `authorized_keys` `command=` |
| *(any leftover account from testing)* | ? | ? | ? | ? | **no — delete it** |

For each row, the question that matters is the fourth column: can you point at exactly one person (or one clearly-scoped automated process) responsible for this credential? Any row you can't answer that for is exactly the "strong shared credential" failure this lesson describes, just wearing a different account name. Delete or reassign anything that fails the test.

## Pitfalls

- **"It's just me, so a shared account is fine."** — The tell: you're the only person today, but the account structure you build now is what a second person inherits later, usually under time pressure, usually by copying whatever's already there. Build the named-account habit while it's cheap, on a box with one user, not later under a deadline with two.
- **Confusing "hard to guess" with "properly attributed."** — The tell: reaching for a longer, more complex shared password as the fix when someone raises concerns about the root login. Complexity solves guessing attacks. It does nothing for revocation-per-person or attribution — those need a structural change (named accounts), not a stronger secret.
- **A service account that outlives its service.** — The tell: an `authorized_keys` entry or a cloud service-account key you can't confidently say what currently uses. Old deploy keys and forgotten CI credentials are exactly the "outlives offboarding" failure, just for automation instead of a person — nobody owns rotating something nobody remembers creating.
- **Treating SSO as done once it's turned on for the main login.** — The tell: a database, an admin panel, or a monitoring tool with its own separate username/password that isn't connected to the SSO provider. Every one of those is invisible to whatever process deactivates someone when they leave.
- **Verifying sudo attribution once, at setup, and never again.** — The tell: nobody has actually looked at `/var/log/auth.log` since the day `sshd_config` was hardened. Attribution you haven't confirmed recently is a claim, not a verified property of the system. (Making that log survive and get reviewed is `L08-audit-attribution-proof.md` — this lesson is about the log existing and saying a name; that one is about keeping it and reading it on a schedule.)

## Common misconception

> "Our root password is really strong, so we're fine."

Strength of secret and quality of identity are unrelated properties. A 40-character random root password shared between three people is a *worse* access control than a simple SSH key on three separate named accounts, because the shared password fails at revocation and attribution no matter how strong it is — those are structural failures, not entropy failures.

> "SSO means we don't have to think about this anymore."

SSO is only as complete as its reach. Any local account outside it — a database's own login table, a server's local admin, a SaaS tool's separate password — is a gap SSO can't see and offboarding can't reach through it. Turning SSO on is the start of the discipline, not the finish.

> "Service accounts don't need the same rigor — nobody's going to phish a cron job."

Service accounts don't get phished, but their credentials get *found* — in a repo, in a config file, in an old CI log — far more often than a human's password does, because nobody treats them with the same "don't write this down anywhere" instinct. Scoping them narrowly and rotating them matters exactly as much as it does for a human account, for a different threat.

## Check yourself

<details><summary>Q1: What's the structural difference between authentication and authorization, and why does SSH's authorized_keys file blur it?</summary>

Authentication proves who you are; authorization decides what you're allowed to do once you're known. `authorized_keys` blurs the line because possessing the private key both gets you in *and* implicitly grants whatever that account can do — there's no separate authorization check layered on top of the authentication step.
</details>

<details><summary>Q2: Name the three specific failure modes of a shared credential, even a strong one.</summary>

It can't be revoked per-person (revoking it locks out everyone). It can't answer "who" in a log (the log shows the shared account name, not an individual). It outlives offboarding (nobody owns the reminder to rotate it when someone leaves).
</details>

<details><summary>Q3: What's the actual job SSO does, beyond convenience?</summary>

It makes every downstream system defer identity decisions to a single provider, so that disabling one account (at offboarding, at compromise) cuts off access everywhere at once — as long as nothing has its own local account living outside that reach.
</details>

<details><summary>Q4: Human identity, service account, workload identity — what's the difference, and what goes wrong when they're collapsed?</summary>

Human identity is tied to a specific person; service account represents an app or automated process tied to a purpose; workload identity is the platform attesting to what a piece of infrastructure is, issuing short-lived credentials with nothing static to leak. Collapsing them looks like a deploy script using a person's personal SSH key, or a person routinely logging in through a shared "service" account — either way, attribution breaks in exactly the way this lesson is about.
</details>

<details><summary>Q5: On your own droplet, what specifically proves sudo actions are attributable to a named person, not just "root"?</summary>

A line in `/var/log/auth.log` (or the systemd journal for sshd) showing your username before `USER=root` in the sudo invocation — e.g. `ben : ... USER=root ; COMMAND=...`. `root` being the elevated user is expected; the identity that matters is the name on the left of the colon.
</details>

<details><summary>Q6: Why is "our root password is really strong" a misconception, not a mitigation?</summary>

Because the vulnerability in a shared credential isn't guessability — it's the structural inability to revoke per-person or attribute actions to an individual. A stronger password makes it harder to guess; it does nothing to fix either of those two properties.
</details>

## Terms used

- Authentication — see [../dictionary.md](../dictionary.md)
- Authorization — see [../dictionary.md](../dictionary.md)
- SSO (single sign-on) — see [../dictionary.md](../dictionary.md)
- MFA (multi-factor authentication) — see [../dictionary.md](../dictionary.md)
- Service account — see [../dictionary.md](../dictionary.md)
- Workload identity — see [../dictionary.md](../dictionary.md)
- Attribution — see [../dictionary.md](../dictionary.md)
- Offboarding — see [../dictionary.md](../dictionary.md)

## Going deeper

- Previous: [L02-red-flags-catalogued.md](./L02-red-flags-catalogued.md) — the shared-account and long-lived-credential red flags this lesson explains the identity theory behind.
- Next: [L04-the-access-layer.md](./L04-the-access-layer.md) — once identity is solid, the next question is *what path* a verified identity is allowed to take to reach production at all.
- Where credentials backing an identity should physically live: [../../secrets-management/_index.md](../../secrets-management/_index.md).
- Where "what am I authorized to do once authenticated" is covered in depth: [../../authorization/_index.md](../../authorization/_index.md).
- General web authentication mechanics (sessions, tokens, SSO protocols themselves): [../../web-auth/_index.md](../../web-auth/_index.md).
- How this same identity discipline extends to a mesh network's device identities: [../../tailscale/_index.md](../../tailscale/_index.md).
