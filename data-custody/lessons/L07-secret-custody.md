# Secret Custody — The Keys Are Data Too

> A production credential is not a convenience you keep handy. It is sensitive data in its own right, and it gets the same custody discipline as the rows it unlocks — because in practical terms, it *is* every one of those rows.

**Tier:** Advanced
**Lesson handle:** Run a secret custody drill that ends in an actually-performed, timed rotation — not a tabletop exercise, a real revoke-and-reissue against a real system.

## TL;DR

- The credential is data. If you wouldn't leave a CSV of patient records on your laptop, don't leave a production connection string there either — same object, different encoding.
- A production secret never comes to rest on a laptop: not in `.env`, not in a saved DBeaver/Postico connection profile, not in shell history, not in a synced password-manager note. It is checked out for a task, scoped to that task, and it expires.
- Rotation is a calendar routine, not an incident response. An org that has only ever rotated a secret while on fire has never actually proven the rotation path works, and will discover the broken downstream dependency at the worst possible moment.
- The critical correction: **deleting a secret from git history does not invalidate it.** `git filter-repo` / BFG plus a force-push scrubs the string from the repo. It does nothing to the credential, which is still valid at the issuing system and is already in the hands of anyone who cloned or scraped it before the scrub.
- Correct order, always: **rotate first** (revoke, reissue, confirm the old value is dead), **history cleanup second**. History cleanup with a live secret still behind it is theater.
- Storage mechanics — vaults, KMS, secret injection at deploy time — belong to [secrets-management](../../secrets-management/_index.md). This lesson is the posture you hold *around* those mechanics: how a secret behaves as it moves through your hands.

## Intuition

Ben has handled PHI at a telehealth company. Picture the instinct that's probably already automatic there: you don't screenshot a patient chart into Slack, you don't leave an export sitting in Downloads, you don't email a spreadsheet of DOBs to yourself "just to work on it tonight." That instinct exists because the *data* is recognized as sensitive the moment you look at it.

Now picture the credential that opens the connection to that same database. It's a string of characters — it doesn't look like a patient. It looks like config. And that's exactly the failure: engineers who would never leave a PHI export on a laptop will paste a production connection string into a `.env` file, into a saved DBeaver profile, into a Slack DM to a teammate who's stuck, without the same flinch — because the credential doesn't *look* like the data it protects.

But functionally, the credential *is* the data, amplified. A CSV export is a static, bounded copy of some rows. A live production credential is a standing, renewable, unbounded claim on *all* the rows, for as long as it stays valid — and it comes with write access the export never had. If custody of the rows matters, custody of the key that opens all the rows at once matters at least as much, arguably more, because one leaked credential is a bigger blast radius than one leaked export.

In a regulated-finance context this gets sharper still: a leaked production DB credential for a wealth-management platform isn't "some rows leaked," it's "every account balance, every dependent, every transaction, for every client, indefinitely, until someone notices and rotates." The secret is the master copy of the exposure.

## What's actually happening

Three separate failure modes hide under "we handle secrets fine," and they need to be told apart because each has a different fix.

**1. Secrets at rest on developer machines.** A `.env` file with a production `DATABASE_URL`. A saved connection profile in a GUI client with the password box checked "remember." A credential typed into a terminal and now sitting in `~/.bash_history` or `~/.zsh_history` forever, readable by anything with disk access. A password manager entry synced across every device you own, "notes" field containing the prod Mongo URI because it was faster than looking it up. None of these are attacks. They're just where credentials go to retire, quietly, on hardware that isn't scoped, isn't audited, and isn't yours to keep forever.

**2. Secrets committed to source control.** Not usually deliberate — a config file gets committed before the `.gitignore` catches it, a debugging session leaves a hardcoded connection string that gets pushed "temporarily," a CI script embeds a token inline instead of pulling it from a vault. The moment it's pushed, it exists in every clone, every fork, every mirror, and every automated scraper that harvests public GitHub pushes in near-real-time. This is the failure mode this lesson spends the most time on, because the *wrong intuition about how to fix it* is widespread and actively dangerous.

**3. Secrets that never rotate.** Not a moment of exposure — a slow accumulation of risk. The API key issued three years ago for a one-off migration script, still valid, still able to authenticate, and nobody remembers it exists let alone whether it should still work. Rotation as a practice atrophies precisely because nothing bad happens *until* it does — the day someone leaves the team, the day a key does leak, the day an audit asks "when did you last rotate this" and the honest answer is "we've never had to."

All three modes share the same underlying gap: the secret is being treated as configuration — a value you set once and stop thinking about — instead of as custody — something you hold actively, on a clock, with an expectation that you'll eventually have to prove you handled it correctly.

## The principle, stated precisely

**A credential is held on loan, for a task, for a bounded time, and its validity is something you actively maintain — not something you assume persists until proven otherwise.**

What this rules out, directly:

- Standing personal credentials for production systems that never expire and never get checked out per-task.
- Any production secret persisted on a developer laptop in a form that survives past the task it was needed for — `.env` files, saved GUI connection profiles, shell history, notes apps, screenshots.
- Treating "we've never rotated this" as evidence rotation isn't needed, rather than as evidence the rotation path is untested.
- Treating history-scrubbing (BFG, `git filter-repo`, force-push) as a remediation for a leaked secret. It is repo hygiene. It is not incident response.
- Rotating only reactively, in response to a suspected leak, with no rehearsed, working procedure for doing it calmly.

## The workflow (copy this)

**When you need a production credential for a task:**

1. Check it out — from the vault, the secrets manager, the break-glass process — scoped to the narrowest role that does the job (read-only if you're reading, scoped to one schema/tenant if that's all the task touches; see [L04](./L04-manage-blast-radius.md) for the blast-radius reasoning behind this).
2. Use it for the task. Do not persist it anywhere outside the tool that's actively using it — no copy-paste into a notes file "in case I need it again," no saved connection profile with the password box checked.
3. When the task ends, the credential either expires on its own (short TTL, ideally) or you explicitly release/revoke it. Don't rely on memory to "remember to remove it later."
4. If a GUI client is involved (DBeaver, Postico, TablePlus, MongoDB Compass), use its connection-without-persisted-password mode, or a throwaway profile you delete when the task is done — not a permanently saved profile with prod credentials sitting in its config file on disk.

**On a calendar, independent of any incident:**

1. Rotation is scheduled — quarterly, monthly, whatever cadence the secret's risk profile justifies — the same way a backup-restore drill is scheduled ([L03](./L03-every-operation-is-reversible.md)).
2. The rotation run: reissue the credential at the source system, deploy the new value to everything that needs it, confirm every consumer picked it up successfully, then revoke the old value.
3. Record the run: what rotated, when, who ran it, what broke (if anything) when the old value went dead. A rotation that silently breaks a downstream job you didn't know depended on the old key is exactly the failure the drill exists to surface *on a Tuesday*, not during an actual incident.

**If a secret is discovered in git history or leaked some other way:**

```
1. ROTATE FIRST
   - Revoke the exposed credential at the issuing system (DB user password,
     API key, service account token — wherever it's actually verified).
   - Issue a new credential.
   - Confirm the old value now fails authentication. Test it — don't assume.
   - Deploy the new value to every legitimate consumer, confirm each one works.

2. THEN clean up the artifact
   - Scrub the string from git history (BFG / git filter-repo) if it matters
     for other reasons (compliance record, repo hygiene, avoiding re-alerting
     scanners) — but understand this step protects nothing by itself.
   - Force-push, notify collaborators they need to re-clone.

3. THEN investigate exposure
   - How long was it live in the exposed location.
   - Who could plausibly have had access (public repo => assume scraped;
     private repo => bounded by collaborator list, but don't assume zero risk).
   - Whether this triggers incident-response / breach-notification review
     (see the "when it goes wrong" lesson, L09, and incident-response).
```

Step 1 is the only step that changes the actual risk. Steps 2 and 3 are important, but they are cleanup and investigation, not containment.

```mermaid
flowchart LR
    A[Secret found in<br/>git history / leak] --> B{Rotate at<br/>issuing system}
    B --> C[Confirm old value<br/>now rejected]
    C --> D[Deploy new value<br/>to all consumers]
    D --> E[Scrub history<br/>BFG / filter-repo]
    E --> F[Force-push,<br/>notify collaborators]
    F --> G[Investigate exposure<br/>window & scope]

    style B fill:#7c3aed,color:#fff
    style C fill:#7c3aed,color:#fff
```
*Rotation (purple) is the only step that neutralizes the leak — everything after it is cleanup and investigation.*

## How you prove you held it

A principle nobody can check is decoration. Here's what "we practice secret custody" looks like as an artifact rather than a claim:

- **A CI job that fails the build on a detected secret**, not a Slack message someone might read. Gitleaks or TruffleHog wired into pre-commit hooks and CI, and a record of what it caught.

```bash
# Gitleaks: scan the working tree and fail non-zero on any finding
gitleaks detect --source . --no-git -v

# TruffleHog: scan full git history for *verified* live secrets
# (verified means it actually checked the credential against the
# live API/service, not just pattern-matched a shape)
trufflehog git file://. --only-verified
```

- **A rotation log** — a short, dated record: secret rotated, system, operator, timestamp, and confirmation that the old value was tested and rejected. Not a ticket that says "rotated the key" with no evidence attached — the entry should include *how* you confirmed the old value was dead (a failed auth attempt against it, logged).
- **A query or dashboard showing time-since-last-rotation** per credential class, so "we rotate regularly" is a number you can pull up, not a belief.
- **GitHub's native secret scanning alerts** (and for registered token types, its partner auto-revocation) as a second, independent layer — worth having even with Gitleaks/TruffleHog in CI, because it catches what slips past pre-commit hooks on a stray push.
- **A grep of developer machines' actual state** during a periodic audit — not accusatory, just factual: does anyone have a `.env` with a prod value in it, a saved GUI profile with a password field populated, a password-manager note with a raw connection string. This is the check that catches failure mode #1, which none of the git-focused tooling above ever sees.

## Produce the artifact

Run a secret custody drill on a real (non-critical, or intentionally low-stakes) credential you actually have authority to rotate — a personal API key, a dev/staging DB user, a service account token for a side project. Do the real thing, not a simulation:

1. Identify the credential and everywhere it's currently used.
2. Reissue it at the source system.
3. Deploy the new value everywhere it's needed.
4. Revoke the old value.
5. **Actually attempt to authenticate with the old value** and confirm it fails.
6. Time the whole thing, start to finish.
7. Write down what broke, if anything, and why — a config file you forgot, a cached connection pool that needed a restart, a downstream job that failed until it picked up the new secret.

The write-up is the artifact. If step 5 or step 7 surfaces nothing — no old-value-still-works surprise, no forgotten consumer — that's a real result worth recording, not a wasted drill. If it *does* surface something, you've just found, on a low-stakes credential and on your own schedule, exactly the kind of gap that would otherwise surface on a production credential during an actual incident.

## Pitfalls

- **Treating a `.gitignore`d `.env` as safe because it's not tracked.** It's still a plaintext production credential sitting on a laptop, readable by any process or person with disk access, backed up by whatever backs up that laptop, and gone the moment the laptop is lost or the disk imaged.
- **Saved GUI connection profiles.** DBeaver, TablePlus, and similar tools happily persist a password to disk (often in a config file, sometimes weakly obfuscated rather than encrypted) when the "save password" box is checked — which is the default click. That file is now a standing secret store nobody's auditing.
- **Shell history.** Typing a connection string with an embedded password directly on a command line puts it in `.bash_history` / `.zsh_history` in plaintext, often synced or backed up, for as long as that history file exists.
- **Password-manager notes as a dumping ground.** A password manager is built and audited for credential storage in its intended fields — but a free-text "notes" field holding a raw production connection string, synced across every device tied to the account, bypasses whatever access controls the manager's structured vault entries might have.
- **Rotating credentials but not touching the consumers.** Reissuing a secret at the source and not confirming every downstream service picked up the new value means the old value is dead, but so is the pipeline that still has the old value cached.
- **Believing history-scrubbing worked because the string is gone from `git log`.** The scrub changed the repo. It changed nothing about the credential's validity at the system that actually checks it.
- **Skipping the rotation drill because "nothing's on fire."** That's precisely the condition under which the drill is cheap. Waiting until something *is* on fire is choosing to learn the rotation path's gaps under the worst possible time pressure.

## Common misconception

> "We force-pushed a scrubbed history after BFG ran, so the leaked key is handled."

No. BFG (or `git filter-repo`) rewrites *your repository's* history. The credential itself — the actual password, API key, or token — is unaffected; it's still sitting valid at whatever system authenticates it (the database, the API provider, the cloud account), and it's already in the possession of anyone who cloned the repo, forked it, or ran an automated scraper against it before the scrub happened. Public GitHub pushes are actively scraped for exactly this pattern, often within minutes — GitGuardian's 2026 report cites roughly 29 million hardcoded secrets pushed to public GitHub in 2025 alone (a 34% year-over-year increase), and found that 64% of secrets that were valid back in 2022 are *still* unrevoked today. That second number is the real story: the industry's gap isn't detection — scanners catch plenty — it's rotation. Finding a leaked secret and not rotating it is functionally the same as not finding it at all.

> "It's fine, the repo is private."

A private repo bounds the *known* audience, it doesn't bound it to zero, and it says nothing about whether the credential was already scraped by a CI log, a build artifact, a fork made before it went private, or a departed collaborator's still-valid local clone. Rotate on discovery regardless of repo visibility; visibility changes your exposure estimate, not your remediation step.

## Check yourself

<details>
<summary>1. A teammate finds a production API key committed three months ago, buried a dozen commits back. What's the first action, and why does order matter here?</summary>

Rotate the key at the issuing system first — revoke the old value, issue a new one, confirm the old value now fails, deploy the new value to consumers. History cleanup (BFG/filter-repo, force-push) comes after. Order matters because the exposure risk lives at the issuing system, not in the git history — scrubbing history first while the old key is still valid protects nothing; anyone who already has the old key still has a working credential.
</details>

<details>
<summary>2. Why isn't a `.gitignore`'d `.env` file containing a production DB password an acceptable place to keep it?</summary>

`.gitignore` only keeps it out of the *repository*. The file still exists in plaintext on the developer's disk, gets swept up in whatever backs up that machine, is readable by anything with local disk or process access, and survives indefinitely with no expiration and no audit trail — none of which is true of a properly checked-out, scoped, expiring credential from a secrets manager.
</details>

<details>
<summary>3. An org has never had a documented secret-rotation incident. Is that evidence rotation is unnecessary, or evidence of something else?</summary>

Evidence of something else — most likely that the rotation path has never been exercised at all, which means nobody actually knows whether it works: whether every consumer would correctly pick up a new value, how long a full rotation takes, or what breaks silently along the way. Untested rotation is a hypothesis, exactly like an unrestored backup (see L03) — the absence of an incident proves nothing about whether the mechanism functions.
</details>

<details>
<summary>4. Why does the checkable artifact for rotation need to include confirming the *old* value fails, not just that the *new* value works?</summary>

Because the risk being managed is the old, potentially-exposed value staying valid. If the new value works but nobody actually tested the old value against the issuing system, the "rotation" may have just added a second working credential alongside the first — leaving the actual exposure (the compromised or leaked one) completely live. Confirming the old value now rejects authentication is the only check that proves the exposure was actually closed.
</details>

<details>
<summary>5. What's the difference between what Gitleaks/TruffleHog catch and what a manual laptop audit catches, and why do you need both?</summary>

Gitleaks and TruffleHog scan git repositories and history — they catch secrets that made it into commits, tracked or historical. They see nothing about a `.env` file that was `.gitignore`'d, a saved GUI connection profile, shell history, or a password-manager note — none of which ever touch git. A periodic manual (or scripted) check of developer machines' actual filesystem/config state is the only thing that catches the "never committed, just sitting on the laptop" failure mode, which is arguably the more common one in practice.
</details>

<details>
<summary>6. A rotation drill on a low-stakes credential surfaces that one downstream job silently kept using the old cached value for an hour after rotation. Was the drill a failure?</summary>

No — this is the drill succeeding at its actual purpose. It found a real gap (a consumer that caches credentials and doesn't reload promptly) on a low-stakes secret, on a schedule you controlled, instead of on a production credential during a live incident where that same gap would have meant the "revoked" secret kept authenticating for an hour past when everyone assumed it was dead.
</details>

## Terms used

See [../dictionary.md](../dictionary.md) for definitions of: credential rotation, secret scanning, blast radius, checked-out access, standing access, break-glass access, TTL (time-to-live), verified secret.

## Going deeper

- [secrets-management](../../secrets-management/_index.md) — the storage mechanics this lesson deliberately doesn't re-teach: vaults, KMS, injection at deploy time, encryption of secrets at rest.
- [L04-manage-blast-radius.md](./L04-manage-blast-radius.md) — scoped, time-bounded credentials as a blast-radius control; the reasoning behind "checked out for a task" here.
- [L03-every-operation-is-reversible.md](./L03-every-operation-is-reversible.md) — the restore-drill discipline this lesson's rotation drill is modeled on; an untested backup and an untested rotation path are the same category of false confidence.
- [L09-when-it-goes-wrong.md](./L09-when-it-goes-wrong.md) — what happens after a leaked secret turns out to have been used; containment, disclosure clocks, and why quiet remediation is not an option.
- [incident-response](../../incident-response/_index.md) — the handling process once a credential exposure is treated as an incident rather than a routine finding.
- [cicd-pipelines](../../cicd-pipelines/_index.md) — where secret-scanning gates (Gitleaks/TruffleHog in CI) actually get wired in as an enforced step rather than a suggestion.
- [supply-chain-security](../../supply-chain-security/_index.md) — the broader risk surface of third-party tokens and service credentials beyond the ones you personally hold.
