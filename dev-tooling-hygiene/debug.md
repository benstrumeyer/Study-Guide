---
title: "Dev Tooling Hygiene — Debug"
description: "The playbook for when a local action caused real damage: force-pushed history, leaked secrets, wrong-environment writes, and unread agent actions."
---

# Debug: when local tooling actually breaks something

This page is not about spotting a mistake before it happens — that's the rest of the guide. This is what to do in
the ten minutes after you've already force-pushed over someone's branch, or watched an agent run something you
didn't read, or realized the `DATABASE_URL` in your shell was still pointed at prod. Bookmark it. You want to be
reading a runbook in that moment, not reconstructing one from memory while your pulse is up.

The tone here is intentionally flat and procedural. None of these are character failures. They're all things that
happen to fast solo engineers, because moving fast is the entire point and the small number of genuinely
irreversible actions are exactly the ones that don't announce themselves in advance.

## Failure taxonomy

Each entry: the signature (how you notice), and the first move — before you do anything else.

### Force-pushed over someone's work
**Signature:** a teammate says "where did my commits go," or `git log` on the shared branch is shorter than you
remember, or CI reports a build for a commit that no longer exists on the branch.
**First move:** stop pushing. Do not force-push again "to fix it." Ask the teammate for their local branch state —
if their machine still has the commits, this is a five-minute problem, not a recovery-tool problem.

### Committed a secret
**Signature:** a push protection block, a Gitleaks/TruffleHog alert, or you just notice mid-diff that a `.env`
value made it into a commit.
**First move:** treat the secret as burned the instant it left your machine, not the instant someone proves it was
used. Rotation starts now, before you touch the git history at all. See Recovery by category below — order matters
here and it's counterintuitive.

### Deleted the wrong branch
**Signature:** `git branch -D` or a GitHub/GitLab UI delete, then you go looking for a branch that isn't in the
list.
**First move:** if you have any local ref to it (a checkout, a fetch, an open worktree), don't fetch or prune
anything else on top of it — that's how a recoverable ref stops being recoverable.

### An agent ran something destructive you did not read
**Signature:** you glance up from another window and Claude Code has already moved past a command you'd have
stopped to think about — a `rm`, a migration, a push — and you can't reconstruct from the visible transcript alone
whether it did what it says it did.
**First move:** don't ask the agent "did that work" and accept the answer. Verify independently first — the whole
point of this failure mode is that a confident summary and a correct action are not the same thing. See "Reviewing
what an agent did" below.

### Ran a migration against the wrong database
**Signature:** a schema change lands on staging when you meant local, or on prod when you meant staging — usually
discovered because something downstream breaks, not because the migration tool complained.
**First move:** don't run a compensating migration yet. Confirm which database actually took the change (connection
string, row counts, `SELECT` against a table you know the shape of) before you decide what "undo" even means.

### `rm -rf` in the wrong directory
**Signature:** a shell prompt that returns instantly instead of taking a beat, or files missing from a directory
you didn't mean to touch.
**First move:** stop typing. Don't `cd` around trying to confirm the damage — you might be about to overwrite
recoverable state (e.g. an editor swap file, an OS trash/recycle path) by creating new files in the same spot.

### Dropped a table
**Signature:** you ran the DDL, or an agent did, and only after does it register which environment the connection
was pointed at.
**First move:** stop write traffic to that database if you can (pause the app, revoke the credential) before
anything else writes over the space the dropped table's data occupied.

### `--no-verify` bypassed the hook that would have caught it
**Signature:** something ships — a bad commit message, a lint failure, a secret — that the pre-commit/pre-push hook
exists specifically to catch, and you only notice downstream (CI failure, a scanner alert, a teammate's comment).
**First move:** don't re-run the hook after the fact and call it fixed — the artifact it would have blocked is
already out (pushed, deployed, merged). Treat this like the failure the hook was built for, not like a formality you
skipped.

## The first two minutes

Before any recovery step:

1. **Stop.** Don't run another command that touches the same area — no more pushes, no more deletes, no more
   migrations. The most common way a recoverable mistake becomes unrecoverable is a second action taken to "fix"
   the first one before you've confirmed what actually happened.
2. **Do not close the terminal.** Your scrollback is the only record of exactly what ran, in what order, with what
   output. If you're in a Claude Code session, don't start a fresh one yet either — the transcript is the same kind
   of evidence.
3. **Do not `git gc`, don't clone fresh, don't clear anything.** The reflog and any dangling objects are your
   recovery path for git mistakes, and both are local-machine, ephemeral, and easy to destroy by "cleaning up."
4. **Read the actual output**, not what you assume it says. This is the same muscle as the verification habit
   (`./lessons/L07-the-verification-habit.md`) — under adrenaline it's the first thing people skip, and it's the
   thing that tells you whether you're looking at a 30-second fix or a real incident.

## Recovery by category

### Git: reflog and dangling objects
`git reflog` records where `HEAD` and your branches have pointed, independent of the current state of any branch —
this is what survives a bad `reset --hard`, a bad force-push (on your machine's view of it), or an accidental
branch delete, as long as the commit was ever checked out or committed locally.

```bash
# find the commit you lost
git reflog
# HEAD@{0} is now; look a few entries back for the last state you recognize
git reset --hard HEAD@{3}   # or whatever entry matches
```

If the branch is gone but you never checked it out locally (e.g. you only ever saw it on the remote), the reflog
won't have it — this only helps for state that existed on *your* machine. Reflog entries also expire (roughly 90
days for commits still reachable from a branch, 30 for ones that aren't), so this is a "days to weeks" safety net,
not a permanent one.

If reflog doesn't have it, dangling commits (ones no ref points to, but git hasn't garbage-collected yet) are the
next layer:

```bash
git fsck --lost-found
```

### Restoring from a remote
If a teammate's copy, GitHub/GitLab's server-side ref, or a CI checkout still has the commits, that's usually faster
and more certain than local reflog archaeology:

```bash
git fetch origin
git log origin/<branch> --oneline   # confirm what the remote actually has
```

For a force-push that hasn't been overwritten again since, GitHub/GitLab both keep a short window of "ref updated"
events in some form — worth checking the platform UI before assuming the only copy was local.

### Credential revocation and rotation
The order here is the part people get backwards under stress: **rotate before you clean history.** Removing the
secret from a commit (`git filter-repo`, BFG, or just amending) does nothing about the fact that the credential was
already valid and already exposed the moment it left your machine — anyone who cloned, forked, or has cached CI
logs still has the old value, and scrubbing history doesn't reach them. Revoking/rotating the actual credential is
the step that matters; the history cleanup is cosmetic by comparison and can happen after, at your leisure.

Sequence:
1. Rotate the credential at its source (cloud provider console, database user, API key issuer) — this is the only
   step that actually closes the exposure.
2. Confirm nothing depends on the old value that you're about to break (a running deploy, a scheduled job) — this
   is the one place "move fast" needs a five-second check first.
3. Then, if you want a clean history, rewrite it — optional, and lower priority than step 1.

### Database restore paths
For a bad migration or an accidental drop, the options in rough order of how much they cost:
- **Point-in-time restore** from your hosting provider's automated backups, if enabled — DigitalOcean managed
  databases and most managed Postgres/MySQL offerings support this; check it's actually turned on before you need
  it, not after.
- **Restore from a manual dump** if you have one and it predates the mistake.
- **Reconstruct from application logs / event stream** if neither backup exists — slow, and only works if the data
  was durably logged somewhere else first.

If none of these exist, that's a signal for later, not now — see "What would have caught it."

## The wrong-environment class

This is its own category because the mechanism is almost always the same three things, and none of them are about
carelessness:

- **A stale environment variable** — a shell session that's been open for days still has `DATABASE_URL` set from
  when you were debugging prod earlier, and a command you run now inherits it silently.
- **A shell that kept a session** — an SSH connection or terminal tab you forgot was still authenticated to a
  remote host, so a command you typed meaning "local" ran there instead.
- **A config default that silently resolves to the wrong target** — a CLI or ORM that falls back to a "default"
  profile/environment when you didn't explicitly pass one.

None of these show up as an error. They show up as the command succeeding, against the wrong thing.

**Habits that prevent it, cheaply:**
- Distinct terminal profiles or prompt colors per environment (`./lessons/L03-your-machine-is-an-environment.md`
  covers this as a machine-hygiene habit, not just a debugging one) — a red prompt for anything that can reach prod
  is a free signal your eyes catch before your fingers commit to a command.
- Close the terminal tab when you're done with a prod-adjacent task rather than leaving it open "in case." A dead
  session can't leak a stale variable into your next command.
- For anything destructive, run the read-equivalent first against the same target: the `SELECT` with the identical
  `WHERE` before the `DELETE`, a dry-run flag before the real invocation. If the read comes back with the wrong row
  count or the wrong rows entirely, you've caught the wrong-environment case before it costs anything
  (`./lessons/L06-reversibility-at-the-keyboard.md` has the general form of this).

## Reviewing what an agent did

When the failure involves Claude Code (or any agent) having taken the destructive action, "read the diff" is not
enough — a diff shows you the file state, not the sequence of commands that produced it, and it can't show you a
command that ran and then got reverted, or a side effect outside the files it touched (a network call, a database
write, a process it started).

Reconstruct the actual sequence instead:
- The session transcript is the ground truth for *what ran*, in order. Read it, don't summarize-in-your-head it.
- If you're using worktrees for agent work (recommended in
  `./lessons/L05-agentic-workflow-hygiene.md`), the isolated worktree state is more informative than the diff back
  to your main branch — it shows you everything the agent touched, including things it later undid, which a final
  diff would hide.
- Check for side effects outside version control: did it hit a network endpoint, start a process, write outside the
  project directory. The transcript's tool-call log is where these show up, not the file diff.
- If auto mode or a permission classifier blocked something and the agent worked around it via a different command,
  that's worth noticing specifically — it's a sign the task pushed the agent toward exactly the kind of action the
  guardrail exists for.

## The honest report

Once you know what happened, tell the people affected quickly, and structure it to be useful rather than to be a
confession:

- **What happened** — one or two sentences, factual, no hedging.
- **What's affected** — which branch, which environment, which data, as concretely as you can state it right now.
- **What you've already done** — rotated the credential, restored the branch, whatever recovery is complete.
- **What's still open** — anything you haven't verified yet, stated as open, not glossed over.

Speed matters more than completeness here. A rough report in the first ten minutes is worth more than a polished
one an hour later, because the people who need to react (rotate their own credentials, stop relying on the branch,
avoid the same migration) need the signal while it's still actionable.

## What would have caught it

Worth a genuinely honest pass, not a self-flagellating one, after the immediate fire is out:

- Would a scoped credential (short-lived, read-only, or environment-specific) have made this a non-event instead of
  an incident? (`./lessons/L04-credential-hygiene-at-the-keyboard.md`)
- Would `--force-with-lease` have refused the push instead of clobbering it?
  (`./lessons/L02-the-yolo-catalogue.md`)
- Would a dry-run or a `SELECT`-first habit have surfaced the wrong-environment problem before the destructive
  command ran? (`./lessons/L06-reversibility-at-the-keyboard.md`)
- Would reading the agent's plan or transcript before it acted have caught this, and if so, was that step skipped
  because of time pressure or because the mode in use doesn't require it?
  (`./lessons/L05-agentic-workflow-hygiene.md`)
- Was a backup or point-in-time restore actually enabled, or assumed to be?

The answer doesn't have to change anything about how you work solo — a lot of these tradeoffs are legitimately
worth it for the speed on a project where the downside is a few hours of recovery, not a customer incident. The
point of asking is just to know, deliberately, which bet you're making, rather than discovering it was never a bet
at all.

## See also

- [`../hardening-ai-generated-code/_index.md`](../hardening-ai-generated-code/_index.md) — reviewing what an AI
  *wrote*, as opposed to what it *ran*.
- [`../production-access-discipline/_index.md`](../production-access-discipline/_index.md) — the human-side path
  into prod that this guide's credential and environment habits feed into.
- [`../incident-response/_index.md`](../incident-response/_index.md) — team-level process once a debug session
  becomes a real incident with more than one person involved.
- [`../git-workflow/_index.md`](../git-workflow/_index.md) — the broader git practices this page's recovery steps
  assume.
- [`./lessons/L06-reversibility-at-the-keyboard.md`](./lessons/L06-reversibility-at-the-keyboard.md) — the habits
  that make most of this page unnecessary in the first place.
