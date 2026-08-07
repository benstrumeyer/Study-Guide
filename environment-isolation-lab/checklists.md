---
title: Deploy Checklists
---

# Deploy Checklists

These are the artifact this lab is for — copy them into a real file next to your Worker (or into
your team's runbook) and adapt the specifics. Every line is a checkbox. If an item doesn't apply to
your setup, delete it — don't leave unchecked noise. This file is produced during
[L08 — Checklists, and Rollback as a Button](./lessons/L08-checklists-and-rollback.md); the
narrative and the commands behind each item live there. The conceptual "why do environments exist"
material lives in [../environments/_index.md](../environments/_index.md); the broader process ladder
is in [../processes/environments-and-deploys/_index.md](../processes/environments-and-deploys/_index.md).

Every checklist below assumes the two-Worker lab topology from L01-L03: a top-level Worker and an
`[env.production]` block, deployed as two physically separate Workers with their own URLs, bindings,
secrets, and logs.

---

## Pre-deploy

Run this before every deploy to production, no exceptions for "small" changes — small changes are
exactly the ones that skip review and break things.

- [ ] Tests pass locally and in CI (whatever suite this Worker has)
- [ ] The exact artifact being deployed is identified — a version id from `wrangler versions upload`
      output, or a commit SHA if you're deploying straight from source
- [ ] That same artifact was already deployed to staging and exercised there
- [ ] `wrangler deploy --dry-run` (or the versions-based equivalent) runs clean with no errors
- [ ] Rollback target is known and written down: the current production version id, from
      `wrangler versions list` or `wrangler deployments list`
- [ ] Rollback trigger is written down (see [Rollback](#rollback) below) — decide the "abort"
      condition now, not during the incident
- [ ] Any new bindings (KV, D1, R2, DO, queues) this deploy depends on already exist in the
      production `[env.production]` block, not just top-level — bindings do not inherit
- [ ] Any new secret this deploy depends on has already been set on the production environment
      (`wrangler secret put <KEY> --env production`), separately from staging's value
- [ ] Someone who can act is actually around — not "on call in theory," genuinely reachable for the
      next hour
- [ ] Deploy window is sane — not the last five minutes before you're offline, not directly before
      a weekend if this is a solo lab

**Adapt:** for a real team, add "PR approved by a second person" and "changelog entry drafted."
For this lab (solo, low stakes), the version-identity and rollback-target items are the ones that
actually matter — don't skip those two even in a lab.

---

## Deploy

The single most common catastrophic slip is deploying the right code to the wrong environment.
Every step below exists to make that mistake visible before it's irreversible.

- [ ] State out loud (or in the terminal, as a comment) which environment you are targeting:
      staging or production — by name, not by assumption
- [ ] Confirm the Wrangler config has the environment block you expect: open the file and look
      for `[env.production]` (or `env.production` in jsonc), don't rely on memory
- [ ] Run `wrangler whoami` and confirm the account shown is the one you think it is
- [ ] Deploy staging first, always, even if the change was already tested there in a branch:
      `wrangler deploy` (top-level = staging in this lab's convention)
- [ ] Verify staging responds correctly (curl the URL, check the expected output) before touching
      production
- [ ] Deploy production explicitly with `--env production`:
      `wrangler deploy --env production`
- [ ] Read the deploy output — confirm the Worker name printed is the `-production` suffixed one,
      not the bare name
- [ ] If using the versions/promote flow: confirm the version id being promoted to production via
      `wrangler versions deploy --version-id <ID>` is the exact same version id that was verified
      in staging — not a rebuild
- [ ] If this deploy adds a new cron or route trigger and you're on a versions-upload flow, run
      `wrangler triggers deploy` deliberately — it is not automatic

**Adapt:** if your pipeline auto-deploys staging on every merge, this checklist starts at "deploy
production explicitly." Never adapt away the "confirm which environment" step — that's the one
line every real incident report has skipped.

---

## Post-deploy verification

Checking beats assuming. Every item here is something you look at, not something you believe.

- [ ] Hit the production URL directly and confirm a real response (not just a 200 — check the
      actual body/behavior changed as expected)
- [ ] Run `wrangler tail --env production` (or `wrangler tail <worker-name-production>`) for a
      minute and watch for errors on real traffic
- [ ] Check `wrangler deployments status` (or the dashboard) to confirm 100% of production traffic
      is on the new version, not split unexpectedly
- [ ] Confirm the specific signal that says "this deploy worked" — decide what that signal is
      before deploying (a log line, a response field, a metric) and check it explicitly
- [ ] Confirm staging is unaffected by the production deploy (different Worker, different URL —
      curl it, see it hasn't changed)
- [ ] If the deploy touched a binding or secret, exercise the code path that uses it rather than
      trusting the config diff
- [ ] Note the wall-clock time the deploy went live, for the incident/rollback record

**Adapt:** for a Worker with no meaningful state, this list is quick. For one that touches KV/D1,
add "spot-check a real row" to the list.

---

## Rollback

The rollback trigger must be decided **before** the deploy starts, in Pre-deploy above — this
section is what you do once that trigger fires. Whoever calls it doesn't need permission to act;
they need to already know these steps.

- [ ] Trigger fired: state which one (error rate, failed health check, wrong behavior confirmed) —
      write it down as it happens, not after
- [ ] Anyone can call rollback who is currently on the deploy — don't wait for the person who
      deployed if they've stepped away
- [ ] Run `wrangler rollback` (no version id) to flip 100% of traffic to the immediately-previous
      version — or `wrangler rollback <VERSION_ID>` to target a specific known-good version
- [ ] Confirm the rollback landed: hit the production URL again, confirm old behavior is back
- [ ] Check `wrangler deployments status` to confirm the traffic split is 100% on the rolled-back
      version, not partial
- [ ] Decide what to do about data written since the deploy went live:
  - [ ] If the new version wrote in a new/incompatible schema or format, identify exactly which
        writes are affected (by timestamp, by version tag if you have one)
  - [ ] Confirm whether the rolled-back code can still read that data safely, or whether it needs
        a migration/cleanup pass
  - [ ] If data needs correction, do that as its own deliberate step — not blended into the panic
        of the rollback itself
- [ ] Record the wall-clock time from trigger to "confirmed rolled back" — this is the number you
      improve over time
- [ ] Write a short note: what broke, what the trigger was, how long rollback took

**Do this on a calm afternoon, not just when things break:** rehearse a real rollback against
production at least once and time it. An untested rollback path is a plan, not a capability — this
is the L08 exercise, not optional reading. Cross-link:
[../zero-downtime-operations/_index.md](../zero-downtime-operations/_index.md).

---

## First deploy of a new service

One-time setup, done once per new Worker/service, distinct from every regular deploy after it.

- [ ] `wrangler whoami` confirms the account you're scaffolding into
- [ ] Config format chosen deliberately (wrangler.jsonc or .toml) and noted in the repo
- [ ] Wrangler version recorded (`wrangler --version`) — don't assume, don't hardcode elsewhere
- [ ] Top-level name and `[env.production]` block both defined, confirming the two resulting Worker
      names (`<name>` and `<name>-production`) are what you expect
- [ ] Every binding this service needs (KV, D1, R2, DO, queues) is declared **inside both** the
      top-level block and the `[env.production]` block, each pointing at separate underlying
      resources — not shared ids
- [ ] Every secret this service needs is set on both environments separately, with different
      values (`wrangler secret put <KEY>` and `wrangler secret put <KEY> --env production`)
- [ ] Durable Object migrations block present if any DO class is in use
- [ ] Deploy staging, deploy production, curl both, confirm two distinct URLs/Worker names in the
      dashboard
- [ ] Coupling inventory written for this service (see
      [L03 — What Isolation Actually Means](./lessons/L03-what-isolation-means.md))
- [ ] Deploy token scoped for this service's CI, following [Access request](#access-request) below
- [ ] This checklist file itself copied into the new service's repo and adapted

**Adapt:** most of this is a one-time cost. Once done, subsequent deploys use the regular
[Deploy](#deploy) checklist above, not this one.

---

## Access request

What to state when asking for production access, and what happens when the window closes.

- [ ] State the specific action you need to take (deploy, read a secret's existence, view logs) —
      not a blanket "give me production access"
- [ ] State the specific permission group needed (e.g. `Account · Workers Scripts · Edit`), scoped
      to the single account, not the broad "Edit Cloudflare Workers" template
- [ ] State the time window the access is needed for
- [ ] State who is granting it and who can revoke it
- [ ] Confirm the token/access was actually scoped as requested, not broader "just in case" — read
      the token's permission list back before using it
- [ ] When the window closes: the access is actually revoked, not left active "for convenience" —
      check it's gone, don't just assume the reminder fired
- [ ] If the access was a CI token: confirm it can't reach anything beyond the single environment
      it was minted for (see [L05](./lessons/L05-trace-the-access-chain.md) for how to prove this
      with a deliberately under-scoped token)

**Cross-link:** [../production-access-discipline/_index.md](../production-access-discipline/_index.md)
for the full policy version of this; this is the practiced-until-boring lab version.

---

## Data move

Custody checklist before moving data between systems or environments (e.g. copying a record from
production into staging for debugging — the single most common hole in otherwise-good isolation).

- [ ] Source data is preserved untouched — this is a copy operation, never a move-and-delete
- [ ] The copy is reversible: you can identify and delete exactly what you copied, and nothing else
- [ ] Blast radius is bounded before you start: you know exactly which rows/keys/objects will be
      touched, not "everything matching roughly this pattern"
- [ ] The copy target is confirmed by name before writing (which KV namespace id, which D1
      database id) — re-check it's the staging one, not production
- [ ] Sensitive fields are stripped or anonymized before the copy lands anywhere less trusted
- [ ] The copy is verified after landing — read it back from the destination, don't assume the
      write succeeded
- [ ] The copy has an expiry or a follow-up reminder to delete it — temporary debugging data doesn't
      get to become permanent staging fixtures by default
- [ ] If this was a "just this once, point staging at prod" request: it was refused, and the actual
      need (a debugging session) was solved a structural way instead (an anonymized snapshot, a
      read replica scoped to staging) — not by temporarily bridging the two environments

**Cross-link:** [../data-custody/_index.md](../data-custody/_index.md) for the general policy;
[L10 — Scaling the Pattern](./lessons/L10-scaling-the-pattern.md) for why "point staging at prod for
a debugging session" is the most common hole in an otherwise-good isolation setup.

---

## Environment isolation audit

Run this periodically (e.g. quarterly, or after any new binding/service is added) — isolation
erodes silently as people add "just one shared thing."

- [ ] Re-open the coupling inventory from L03 and re-check every line, not just the new ones
- [ ] For each binding type in use (KV, D1, R2, DO, queues, hyperdrive): confirm production and
      staging still point at different underlying resource ids — diff the config file's
      top-level block against its `[env.production]` block
- [ ] Confirm no new shared secret was introduced — list secret keys per environment
      (`wrangler secret list --env production` vs the staging equivalent) and confirm the key sets
      and values are independently managed
- [ ] Confirm no new service binding points staging at production or vice versa
- [ ] Re-attempt one crossing test from [L09 — Prove It](./lessons/L09-prove-it.md) (write via
      staging, read via production) and confirm it still fails the way it should
- [ ] Confirm the deploy token(s) in CI are still scoped to what they need, not broadened over time
- [ ] Confirm the "accepted with reason" lines (shared account, shared billing, shared token
      surface) are still accurate and still accepted, not silently expanded
- [ ] Date and sign this audit pass, however informally, so the next one has a baseline

**Cross-link:** [../secrets-management/_index.md](../secrets-management/_index.md),
[../threat-modeling/_index.md](../threat-modeling/_index.md).

---

## Incident

The first fifteen minutes, when something in production is wrong right now.

- [ ] State what's actually observed (the symptom), not a guess at the cause
- [ ] Confirm which environment is actually affected — check the URL/Worker name you're looking at,
      don't assume
- [ ] Check `wrangler tail --env production` for errors in real time
- [ ] Check `wrangler deployments status` — is this a fresh deploy, or has it been broken longer?
- [ ] Decide: is this a rollback situation? If yes, go straight to [Rollback](#rollback) above —
      don't debug in place while production stays broken
- [ ] If not an obvious rollback (e.g. an upstream dependency, not the deploy itself): identify the
      specific external system involved
- [ ] Announce status somewhere durable (a channel, a note) even if it's just you — future-you
      needs the timeline
- [ ] Do not make untested changes directly to production to "try something" — every action taken
      during an incident should be one you could also do calmly

**Cross-link:** [../incident-response/_index.md](../incident-response/_index.md) for the full
process; this is the pocket version scoped to this lab's two-Worker setup.

---

## Pre-mortem questions

Ask these before anything risky (a first deploy, a schema change, a migration, a new binding) —
short enough to actually ask every time.

- [ ] What is the specific thing that would make this a bad idea, and have I checked for it?
- [ ] If this breaks, what is the blast radius — one environment, or could it somehow reach both?
- [ ] Is there a mechanism (not a habit) that keeps this change from touching production if I only
      meant to touch staging?
- [ ] What's the rollback for this specific change, and do I already know how to run it?
- [ ] Who else needs to know this is happening, and have I told them?
- [ ] Am I about to do this because it's late/I'm tired/I want it done — and would I make the same
      call on a calm afternoon?

---

## How to use these

- Copy the section you need into your own runbook or repo — don't keep this whole file open as a
  reference during a live deploy, pull just the checklist that applies.
- Adapt freely: delete items that don't apply to your setup, add the one or two that are specific
  to your service. A checklist that doesn't match reality gets skipped, and a skipped checklist is
  worse than no checklist — it creates false confidence that something was checked.
- Keep each list short enough to actually run every time. If Pre-deploy grows past what you'll
  really do before a Tuesday-afternoon patch, split it into "always" and "for risky changes only."
- The two items that matter most across every list here: know which environment you're touching,
  and know your rollback target before you need it. If you keep only two disciplines from this
  whole file, keep those.
- Revisit this file itself after your first real incident or your first real rollback — add
  whatever step would have caught it sooner.

---

## See also

- [../environments/_index.md](../environments/_index.md) — conceptual guide to what environments are
- [../processes/environments-and-deploys/_index.md](../processes/environments-and-deploys/_index.md) — the process ladder this lab makes concrete
- [../release-management/_index.md](../release-management/_index.md)
- [../cicd-pipelines/_index.md](../cicd-pipelines/_index.md)
- [../zero-downtime-operations/_index.md](../zero-downtime-operations/_index.md)
- [../secrets-management/_index.md](../secrets-management/_index.md)
- [../production-access-discipline/_index.md](../production-access-discipline/_index.md)
- [../data-custody/_index.md](../data-custody/_index.md)
- [../incident-response/_index.md](../incident-response/_index.md)
- [../threat-modeling/_index.md](../threat-modeling/_index.md)
- [./lessons/L08-checklists-and-rollback.md](./lessons/L08-checklists-and-rollback.md) — where these checklists are built and the rollback rehearsed
- [./lessons/L09-prove-it.md](./lessons/L09-prove-it.md) — the adversarial pass these checklists assume you've run at least once
