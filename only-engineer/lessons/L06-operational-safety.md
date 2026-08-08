# Operational Safety — Reversibility, Blast Radius & Bus-Factor

> When you are the only engineer, there is no safety net — so you engineer the net into the process itself.

**Tier:** Applied · **Lesson handle:** operational-safety

---

## Intuition

Every team of ten engineers shares risk. If one person ships a bad migration, someone else might catch it in review. The blast lands on a team. You don't have that. You are the whole team. When you delete the wrong table, rotate the wrong key, or push a bad deploy on a Friday, the blast lands on you — and on the company. The CEO calls you directly. There is no senior engineer to escalate to.

This lesson is not about being perfect. It is about designing your workflow so that mistakes are recoverable, expensive operations require a deliberate pause, and the company does not go dark if you get hit by a bus — or just take a vacation.

Three principles carry everything:

| Principle | What it means |
|---|---|
| **Reversibility first** | Before writing irreversible code, build the undo path. |
| **Shrink blast radius** | Scope every dangerous operation to the smallest surface area before you run it. |
| **Distribute the bus-factor** | The company should not be held hostage to your brain or your credentials. |

---

## What's actually happening

### The irreversibility trap

Most mistakes in software are not fatal. Wrong logic is fixable. A bad UI is fixable. What kills solo engineers is conflating "hard to fix" with "impossible to fix." You start treating everything as if it needs maximum caution, burn out, and stop shipping. The discipline is not maximum caution — it is **categorizing** operations correctly.

| Category | Examples | Response |
|---|---|---|
| Trivially reversible | Code change, config flag, most deploys | Ship it. Fast rollback if needed. |
| Reversible with effort | Database schema add, new index, new table | Migrate forward-and-backward; test rollback path before applying. |
| Expensive to reverse | Data backfill over millions of rows | Stage, checkpoint, run in batches; preserve originals. |
| **Irreversible** | Hard delete, DNS cutover, key rotation without backup, billing plan change | Stop. Confirm. Double-check. Then execute. |

Your instinct should fire at the irreversible row. Everything else is a speed tradeoff.

### Blast radius

Blast radius is how much breaks when a thing goes wrong. You reduce it before you act, not after.

Before any dangerous operation ask: *"If this fails halfway through, what is the worst-case state?"* Then ask: *"Can I make that worst case smaller?"*

Common levers:

- **Scope the operation.** Run on one row / one user / one environment before all rows / all users / prod.
- **Take a snapshot first.** Even a quick `pg_dump` of a single table buys you the undo path.
- **Use a staging environment.** If you don't have one, build even a minimal one. A $5/mo clone of prod is cheaper than one incident.
- **Feature flags.** A bad feature behind a flag can be turned off in 30 seconds. A bad deploy rolled back takes minutes to hours and requires confidence that rollback is clean.

### Bus-factor: you are the risk

Bus-factor-1 is the default state of the only engineer. It is also a liability the company may not realize it has taken on. You need to name this risk explicitly — and then reduce it.

The goal is not to document everything. The goal is to document enough that:

1. A competent contractor could keep the lights on for two weeks without you.
2. You can take a real vacation without your phone going off every eight hours.
3. If you are incapacitated, leadership knows where the keys are.

This is also self-protection. If the company cannot survive without you being on-call 24/7, that is not a badge of honor — it is a trap (see lesson `boundaries` for when to name this explicitly to leadership).

---

## The workflow (copy this)

### Before any dangerous operation — the pause checklist

Run this mentally (or literally paste it into a Slack message to yourself) before any irreversible or high-blast-radius action:

```
DANGEROUS OPERATION PAUSE
==========================
Operation:        [what you are about to do]
Environment:      [prod / staging / dev]
Reversible?       [yes / no / with effort]
Blast radius:     [rows affected / services affected / users affected]

Pre-flight:
  [ ] Backup or snapshot taken
  [ ] Staged / tested on non-prod first
  [ ] Rollback plan documented (what you will do if it goes wrong)
  [ ] Timing chosen (not Friday 4pm; not during peak traffic)
  [ ] Anyone who needs to know has been notified

Green light:      [your sign-off, even if just to yourself]
```

This takes two minutes. It forces you to make the implicit explicit. If you cannot fill in "Rollback plan," you are not ready to proceed.

### Feature flags

For any significant feature or behavior change, wrap it in a flag before it ships:

```
if (featureFlags.get('new-billing-logic')) {
  // new path
} else {
  // old path
}
```

Store flags in an env var, a config table, or a lightweight service. The point is not the technology — it is the ability to turn a thing off in production without a redeploy. When you are solo, redeploys are slower and riskier because there is no one to catch a bad deploy moment.

### Migrations: always write the down migration

Every schema migration should have a rollback path, written at the time you write the up migration — not after something goes wrong.

```sql
-- up: add nullable column (safe, no default required)
ALTER TABLE users ADD COLUMN last_login_at TIMESTAMPTZ;

-- down: revert
ALTER TABLE users DROP COLUMN last_login_at;
```

For destructive migrations (dropping columns, renaming, backfilling), use the expand-contract pattern: add the new thing, migrate data, remove the old thing in a separate later migration. Never rename and remove in one step.

### Least-privilege credentials

You should not be the single holder of every production secret. This is both a security posture and a bus-factor posture.

| Credential type | What to do |
|---|---|
| Infrastructure (AWS, GCP, etc.) | Root/owner account in a shared password manager or company vault, not your personal 1Password |
| Database prod access | Your personal access should not be the only access; at minimum, break-glass credentials in a company vault |
| Third-party API keys | Stored in a secrets manager (Doppler, AWS Secrets Manager, etc.) — not in your head or a personal `.env` |
| Domain registrar / DNS | Company email as owner, not your personal email |

The pattern: any credential where the company loses access if you leave or are unavailable should be in a company-controlled vault, even if you are the only person who ever uses it.

---

## Produce the artifact

Two artifacts. Copy, adapt, and store these in your internal documentation (see lesson `documentation` for where).

### Artifact 1 — Dangerous Operations Checklist (template)

```markdown
# Dangerous Operations Checklist

Use before: hard deletes, data migrations, DNS changes, key rotations,
billing changes, dependency major upgrades, prod schema changes.

## Pre-flight
- [ ] Operation scoped to smallest viable surface (one table, one user, one region)
- [ ] Snapshot / backup taken and verified restorable
- [ ] Tested on staging or a non-prod dataset
- [ ] Rollback plan written out (step-by-step, not "just revert")
- [ ] Timing chosen: not Friday, not during peak traffic, not during a live demo
- [ ] Relevant stakeholders notified (e.g., "prod DB going read-only for 5 min at 2pm")

## During
- [ ] Running as least-privileged role possible
- [ ] Monitoring open in another tab (errors, latency, queue depth)
- [ ] Rollback steps within arm's reach (not in your head)

## After
- [ ] Verified the operation succeeded (not just that it didn't error)
- [ ] Monitoring for 15–30 min post-change
- [ ] Wrote a brief note in the ops log (date, what changed, who approved)
```

### Artifact 2 — Disaster / Bus-Factor Runbook Skeleton

```markdown
# [Company] Engineering Runbook — Bus-Factor & Disaster Recovery

**Owner:** [Your name]
**Last updated:** [Date]
**Purpose:** Enable a competent contractor to keep services running for 2 weeks
            without the primary engineer available.

---

## 1. Services map
| Service | What it does | Where it runs | Who pays for it |
|---------|-------------|---------------|----------------|
| [App]   |             |               |                |
| [DB]    |             |               |                |
| [Queue] |             |               |                |

## 2. Where the credentials are
- Infrastructure access: [vault name / location]
- Database prod: [vault name / location]
- Domain registrar: [login email / vault]
- All other secrets: [secrets manager name]

## 3. How to deploy
[Step-by-step. Assume zero context.]

## 4. How to roll back a deploy
[Step-by-step.]

## 5. How to restore the database from backup
[Step-by-step. Include how to verify the backup is good.]

## 6. Monitoring and alerting
- Where alerts go: [PagerDuty / email / Slack channel]
- How to silence a false alarm: [steps]
- How to escalate if you don't know what to do: [contact]

## 7. The three most likely incidents and how to handle them
| Incident | First action | Escalation |
|----------|-------------|------------|
| App is down / 5xx spike | | |
| DB is unreachable | | |
| A user's data looks wrong | | |

## 8. How to contact the primary engineer in an emergency
[Phone, Signal, whatever. Separate from work Slack.]
```

---

## Pitfalls

**"I'll write the runbook when things slow down."** Things never slow down. The runbook needs to exist before the incident, not after. Reserve 30 minutes per quarter to update it — calendar it.

**Treating staging as optional.** If you have no staging environment, every change is a prod experiment. Even a cheap, slightly-stale clone buys you enormous safety. The cost is almost always worth it.

**Feature flags that never get cleaned up.** Flags are a liability if left indefinitely. When a flag has been at 100% for two weeks and nothing has gone wrong, delete the dead branch. Flag rot makes the codebase harder to read and the feature impossible to reason about.

**Being the single holder of every credential "for now."** "For now" becomes "forever." When something happens to you, leadership will be locked out of the infrastructure they own. This is a risk they would likely not accept if you named it plainly — so name it, and fix it.

**The hero instinct during an incident.** When something breaks in prod, the impulse is to fix it immediately without any process. This is how you introduce a second failure while fixing the first. The pause checklist applies during incidents too, especially before any irreversible recovery action.

**Backups you've never restored from.** A backup you haven't tested is a hypothesis. Pick one weekend per quarter, restore to a throwaway environment, and confirm the data is there and the app works against it. Log the result.

---

## Terms used

| Term | Meaning |
|---|---|
| **Blast radius** | How much of the system breaks if this operation fails or goes wrong |
| **Bus-factor** | The number of people who need to be hit by a bus before the company loses critical knowledge. For you: 1. |
| **Expand-contract pattern** | A migration strategy: add new structure, migrate data, remove old structure — in separate deploys, so rollback is always possible |
| **Feature flag** | A runtime toggle that controls which code path executes, without requiring a redeploy |
| **Least privilege** | Access credentials scoped to the minimum permissions needed for the task |
| **Rollback plan** | A concrete, step-by-step procedure to revert a change if it goes wrong — written before the change is made |
| **Runbook** | A written procedure for a specific operational scenario (deploy, restore, incident response) |

---

## Going deeper

- **"Release It!" by Michael Nygard** — The canonical text on designing systems that survive production. Chapters on timeouts, circuit breakers, and bulkheads directly inform how you shrink blast radius. The stability patterns apply even to small single-engineer systems.

- **Google SRE Book (free online)** — Chapter 13 on emergency response and the concept of the "production minimum bar" are directly applicable to your situation. The blameless postmortem format is useful even when the postmortem audience is just you.

- **"Staff Engineer" by Will Larson** — The sections on operating with organizational leverage and knowing when to escalate vs. absorb risk map closely to the solo-engineer context (lesson `deciding-solo` picks this up further).

- **"The Phoenix Project" by Gene Kim et al.** — A novel, not a textbook, but the pattern of the hero engineer who becomes the bottleneck is exactly the trap this lesson is trying to help you avoid. Read it as a cautionary mirror.
