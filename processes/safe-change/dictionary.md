# Safe Change — Blast Radius, Reversibility & Rolling Back in a Glue Stack — Dictionary

Every term in this guide, defined plainly — because fuzzy vocabulary leads to fuzzy thinking at the worst possible moment.

### Audit Log

An append-only record of every action taken — who ran what, when, against which records — used for detection, forensics, and demonstrating to an auditor exactly what happened. In a PII estate like GEG, the audit log is the difference between "we think nothing leaked" and "we can prove nothing leaked."

### Baseline

The known-normal value of a health signal — the row count, queue depth, or sync frequency you measured when everything was working. Without a baseline you cannot tell whether today's number is fine or quietly catastrophic.

### Blast Radius

How far damage spreads if a change goes wrong — how many participants, integrations, and downstream records it can touch. A migration on the GEG incentives table might have a blast radius of every active participant; a config tweak to one webhook has a blast radius of one integration. Know the number before you act.

### Calibrated Friction

Safety controls placed heaviest exactly where the danger is and made invisible everywhere else. The goal is not maximum friction but correctly placed friction — a two-person review on a DROP TABLE costs almost nothing compared to what it prevents, while adding zero overhead to a safe read query.

### Canary

Exposing a change to one test participant or internal account first, watching for problems before wider rollout. A canary gives you real signal at near-zero blast radius; if the canary breaks, you halt before touching anyone else's record.

### Change Window

A deliberately chosen low-traffic, well-staffed time to do high-radius work, so a bad moment costs less. Running a bulk participant update at 2 AM Friday with no one on call is the opposite of a change window.

### COUNT-before-DELETE

Running `SELECT COUNT(*)` with your exact intended `WHERE` clause before the destructive statement, so the blast radius is a concrete number rather than a guess. If you expected 12 rows and the count says 4,000, you stop.

### Deadly Quadrant

Changes that are both wide-reaching and irreversible — the combination you must drag every change out of before executing. Wide + reversible is manageable; narrow + irreversible is recoverable; wide + irreversible is the quadrant that ends careers and breaches panels.

### Detection Time

How long a problem runs unnoticed before someone catches it. Long detection turns a small bug into a wide outage because every passing minute writes more bad data or loses more events. Detection time is part of blast radius — it multiplies the damage.

### Destroy / Replace (Infra Plan)

Keywords in a Terraform or migration plan that mean a resource will be deleted or recreated empty before the new version appears. Scan every plan for these words before applying; "replace" in an infra diff is a one-way door wearing a two-way door's clothes.

### Dry Run

Executing a change in simulate-only mode to see what it would touch without actually mutating anything. A well-implemented dry run prints every row it would change and the count — it is the cheapest possible rehearsal.

### Feature Flag

A toggle that turns a change on or off instantly without a redeploy, serving as the rollout kill switch. When a staged rollout goes wrong, a feature flag lets you halt in seconds rather than minutes; without one, rollback requires a full redeploy.

### Force-Push Class

Operations that overwrite or destroy without the normal safety nets — `git push --force`, `DROP TABLE`, `TRUNCATE`, `CASCADE DELETE`, `replace`. Each of these bypasses the ordinary safeguards and should trigger an automatic review checkpoint before execution.

### --force-with-lease

A safer variant of `git push --force` that first checks nobody else moved the branch since you last fetched, refusing if the remote changed under you. It prevents silently overwriting a teammate's commits — though it is still a force operation and requires care.

### Guard

A built-in safety check in a script — a required prod flag, an abort if the affected row count exceeds a threshold, a prompt for typed confirmation. Guards exist to catch mistakes that happen when someone runs the right script against the wrong environment.

### Halt Gate

A pre-defined metric and threshold that stops a rollout from advancing if the numbers move the wrong way. Defining the gate before the rollout removes the temptation to rationalize bad signals in the moment.

### Health Signal

A metric that actually proves an integration is working — data flowing, records written, webhooks acknowledged, queue draining. Contrasted with a vanity signal: a health signal would go red if the integration silently broke.

### Human-Approval Gate

A decline-before-execute checkpoint that shows a human the exact diff or payload of a risky action and waits for explicit approval before running it. The PanelOps model: no participant-facing or destructive action fires without a human seeing it first.

### Idempotency

A property where running an operation twice produces the same result as running it once — no double payment, no duplicate participant record, no double webhook side-effect. Idempotent operations are safe to retry; non-idempotent ones are not.

### Least Privilege

Granting an agent, script, or integration only the access it genuinely needs for the task at hand — read-only unless write is truly required, write to one table unless all tables are required. Least privilege contains blast radius before a change even begins.

### Masquerade Door

An action that looks reversible but is not. A soft delete that a purge job hard-deletes six hours later; a "rollback" that leaves orphaned rows the old code cannot read; a token "rotation" that invalidates the old credential server-side with no grace period. Masquerade doors are more dangerous than obvious one-way doors because teams skip the safety steps.

### OAuth Scope Change

Altering the permissions a token grants to an integration. A silent downgrade — removing a scope the integration depends on — can quietly stop data flowing without throwing an obvious error, making it both a masquerade door and a silent failure risk.

### One-Way Door

An action you cannot walk back: a hard delete, a sent PII export, an invalidated OAuth token, a purged queue. Once through, there is no reverse path — only forward recovery, which is slower and costlier than not going through at all.

### Orphaned Data

Rows written under a new schema or with new foreign keys that the rolled-back old code can no longer read or use correctly. Orphaned data is why a database rollback does not always undo a migration safely — the data exists but the old application cannot make sense of it.

### Premortem

A technique where, before a change, you assume it already failed catastrophically and write down how — what went wrong, what was missing, who wasn't notified. Premortems surface missing backups and masquerade doors cheaply, before the damage is real.

### Reversibility

How hard it is to return to the prior state after a change — the axis people under-weight because it is invisible until the moment you desperately need it. Reversibility should be assessed and documented before every change, not discovered during an incident.

### Rollback-First

A sequencing discipline where the snapshot or backup is step zero — secured and verified — before the risky change begins. If you cannot roll back, you do not proceed. "Rollback-first" is the operational equivalent of checking you have a parachute before jumping.

### Scoped Select

A narrow `SELECT` with the exact `WHERE` clause you plan to mutate, run first to see and count the affected rows before any mutation. It confirms your filter logic is correct and makes the blast radius visible.

### Silent Failure

A break that returns a success signal while doing nothing useful — a sync job that returns HTTP 200 but writes zero rows; a webhook that ACKs but never processes. The scariest outage in a glue stack because every alarm stays green while data quietly stops flowing.

### Snapshot

A captured copy of state — a table export, a config file backup, a deploy tag — taken before mutating so you can restore it. A snapshot that has never been tested is a rumor; see Verified Backup.

### Soft Delete

Marking a row as deleted (via a flag or timestamp) without removing it from the database. Truly reversible only if a retention window exists and no downstream purge job hard-deletes it before you need it back — otherwise it is a masquerade door.

### Staged Rollout

Releasing a change to a growing slice of the population — 1% → 10% → 50% → 100% — with a checkpoint at each stage to confirm health before advancing. Staged rollouts convert a wide blast radius into a series of narrow ones.

### Synthetic Check

A test record pushed through the entire integration estate on a schedule, designed to alert if it stalls anywhere along the path. Synthetic checks catch silent failures fast because they verify end-to-end flow, not just individual service uptime.

### Token Rotation

Replacing an OAuth or API credential with a new one. Risky because the old token may be invalidated server-side the moment the new one is issued, making this a one-way door dressed as routine maintenance — any integration still using the old token breaks immediately.

### Two-Person Rule

Requiring a second person to review the exact command or payload for any operation that is both wide-reaching and irreversible. The second reviewer is not approving the idea in the abstract; they are reading the literal statement that will run.

### Two-Way Door

An action you can reverse by walking back through it — a feature flag you can flip off, a config value you can restore, a column you can rename back. Two-way doors are safe to move through quickly; one-way and masquerade doors are not.

### Vanity Signal

A metric that feels reassuring but does not prove the integration is healthy — "deploy succeeded," "no errors logged," "webhook delivered." Vanity signals go green even when data has silently stopped flowing; health signals go red when it does.

### Verified Backup

A backup you have actually restored into a staging environment and confirmed is usable. An unverified backup is a rumor — it exists on disk, but nobody knows if it restores cleanly until the moment you need it most.
