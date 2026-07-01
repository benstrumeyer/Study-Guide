# The Restore Drill — The Only Test That Counts

> An untested backup is Schrödinger's backup — both working and broken until you actually restore it, and a live outage is the worst possible time to find out which.

**Tier:** Advanced · **Lesson handle:** A completed restore drill log — dated, signed off, recording validity, elapsed time, data gap, and a functional verification checklist for one system (e.g., the GEG panel database or the incentives integration), run against an isolated copy, never production.

---

## Intuition

Picture a fire-drill at an office building. The point is not to confirm that the building exists. The point is to find out, under controlled conditions, whether the exits are actually unlocked, whether people know which stairwell to use, and how long the whole building takes to empty. If you only ever plan the drill on paper and never run it, you will discover on the day of the actual fire that the stairwell door is stuck, nobody remembers the assembly point, and the whole exercise takes forty minutes instead of three.

A backup restore drill is exactly that fire-drill — run in advance, on purpose, so the surprises happen when the stakes are low. The backup files sitting in your storage bucket are the floor plan hanging on the wall. They look fine. They are probably fine. But "probably fine" is not a professional standard when what is inside those files is a research panel of consented, verified human participants whose records your clients depend on, whose PII you are legally responsible for, and whose consent history you may need to produce in a regulatory inquiry. "Probably fine" is what you say before you know. After a successful drill, you can say something much stronger: "We restored this system in full in two hours and forty minutes on the fifteenth of last month, and here is the log."

The discipline is not glamorous. The drill is often tedious. But the moment an actual incident lands — a bad migration wipes a schema, a webhook loop double-deletes participant records, a vendor credential is compromised and someone runs a mass-update — the drill becomes the single most valuable thing you have ever done, because you already know the path back.

---

## What's actually happening

**Backups fail silently for boring reasons, not dramatic ones.**

This is the fact that surprises most people. They imagine backup failure as a dramatic event: the storage bucket gets corrupted, the cloud vendor goes dark. In practice, backup failures are mundane. A nightly dump job starts throwing an authentication error because a service account password rotated — and nobody reads the alert email because it goes to a shared inbox that nobody monitors. The job has been silently failing for six weeks. The most recent valid backup is forty-two days old. You discover this at 11 PM on the night you need to restore.

Or the dump succeeded but it excluded a schema. The job was configured when the database had four schemas; someone added a fifth for a new survey integration; the dump command was never updated. The restore completes, the command exits zero, and then someone notices that three months of panel profile updates are simply not there.

Or the encryption key that protects the offsite backup lives in a secrets manager that the on-call engineer does not have access to, because the access policy was set up by someone who left the company.

None of these are exotic. All of them are discovered during drills, which is the correct place to discover them.

**A drill measures four distinct things.**

First: validity. Did the restore complete at all? Did the restore command actually produce a functional database, or did it error partway through, or silently restore an empty shell?

Second: duration. How long did the full process take, from "we have decided to restore" to "the system is available"? This number must be compared against your RTO. If your RTO for the panel database is two hours and the drill took nine, you have a gap — and you need to know that now, not during the incident.

Third: data gap. What is the timestamp of the most recent record in the restored database? How far behind is that from the moment the "disaster" was simulated? That gap must be compared against your RPO. If your RPO is four hours and the gap is thirty-one hours because a job was silently failing, you have a gap — and again, you need to know that now.

Fourth: functional verification. This is the one most drills skip, and it is the most important. Functional verification means: does the restored system actually work? Can the research team log in and query their panel? Do the foreign keys between participant records and their consent events hold? Can the incentive integration reconnect and make a test API call? Can the survey tool find the panel profiles it expects to reference? The restore command exiting zero is a necessary condition, not a sufficient one. A database can be structurally present and referentially broken at the same time — for example, if the backup was taken mid-migration, or if the backup excludes indexes and triggers that the application depends on.

In the Interpret context, functional verification might mean: spin up a read-only replica from the restore, point a staging instance of the CRM hub at it, and confirm that a test panel member's profile loads correctly with their correct consent flags and their correct payment history. That is the bar. Not "pg\_restore exited 0." Actual queries against real data returning correct results.

**The human path is part of the drill.**

Technical steps are only half the story. The other half is the human choreography: who holds the decryption key, and can they be reached at 2 AM? Who has permission to spin up the isolated restore environment? Who authorizes the decision to restore from a given backup versus a more recent one? Who communicates to the research team that data from the last N hours may be missing?

If the answer to any of these is "whoever happens to be on call figures it out," that is what the drill must expose. The drill should rehearse the human steps explicitly — not just "run the restore script" but "Sarah calls the on-call engineer, who retrieves the key from the secrets manager, who spins up the isolated environment, who notifies the research team lead." Names, roles, access, communication paths. Because on the day of the actual incident, the cognitive load is already high. People make mistakes under pressure. A rehearsed choreography with known owners is far more reliable than improvised heroism.

**Cadence and the last-passed date.**

A drill has two properties that matter for governance: a cadence (how often it is run) and a last-passed date (when it most recently succeeded). An undrilled backup tier — a tier for which the last-passed date is blank, or older than two cadence cycles — is operationally equivalent to a backup tier you do not have. You cannot claim it as part of your recovery posture if you have never confirmed it works.

A reasonable minimum cadence for a production tier holding PII: quarterly. For a tier holding participant consent records with COPPA exposure: consider monthly. The cadence should be documented, the results logged, and the log should be accessible to the operations owner — not buried in an engineer's notebook.

---

## The workflow (copy this)

**Before the drill:**

1. Pick one system per drill cycle. Do not try to drill everything at once. Pick the highest-consequence system first (the panel database, then the consent records, then the incentives integration, and so on down the priority list).
2. Confirm you have a backup from within the last RPO window. Note its timestamp.
3. Identify the isolated restore target — a separate database instance, a separate cloud project, something that cannot touch production data. Document where it is. Confirm access.
4. Identify every human who needs to participate: who runs the restore, who holds the decryption key, who performs functional verification, who signs off on the log.
5. Set a clock. The RTO clock starts when you decide to restore.

**During the drill:**

6. Retrieve the backup. Confirm the file hash or integrity check before starting. (A corrupted backup that passes no integrity check will waste hours.)
7. Run the restore command against the isolated target. Record the start time.
8. When the command completes, record the end time. Note whether it succeeded, errored, or produced warnings.
9. Identify the timestamp of the most recent record in the restored database. Calculate the data gap against the simulated incident time.
10. Run functional verification: connect the restored database to a staging application, run a defined checklist of queries and integration calls, and record pass/fail for each item.
11. Record total elapsed time. Compare against RTO. Compare data gap against RPO.

**After the drill:**

12. Tear down the isolated restore environment. (Leaving a copy of PII in an ad-hoc environment with unclear access controls is itself a risk.)
13. Write the drill log: date, system, backup timestamp used, restore duration, data gap, functional verification results, pass/fail against RTO and RPO, any gaps discovered, and who signed off.
14. If gaps were found (duration exceeded RTO, data gap exceeded RPO, functional verification failed), open tracked remediation items. Do not let them disappear into a verbal note.
15. File the drill log somewhere the operations owner can find it — not only in an engineer's inbox.

---

## Produce the artifact

Run a restore drill for one system (the GEG panel database or the incentives integration are good candidates if this is for the Interpret context). Produce a drill log containing:

- Date and time of the drill
- System drilled
- Backup timestamp used (and its age at drill time)
- Isolated restore environment used (instance name or identifier, confirming it is not production)
- Restore start time and end time (total elapsed duration)
- Most recent record timestamp in restored system; calculated data gap
- Functional verification checklist: at minimum five specific checks (example: "participant record for test ID 10042 returns correct consent flag," "incentive integration reconnects and returns HTTP 200 on test call," "foreign key between participant and payment history holds for test record")
- Pass/fail for each check
- Overall pass/fail against RTO and RPO targets
- Names of who participated (runner, verifier, sign-off)
- Any gaps or failures found, with remediation items opened

If you cannot run a live drill yet, produce the drill runbook instead: the step-by-step procedure document that a new engineer could follow without prior knowledge, including where the backups live, how to retrieve the decryption key, how to spin up the isolated environment, and the exact restore commands to run. Then schedule the live drill and record it as pending.

---

## Pitfalls

**Drilling against production.** This is the cardinal sin. The isolated environment is non-negotiable. Restoring over a live production database — even in a "we'll be careful" scenario — risks data loss, partial overwrites, and reference corruption in a system that was previously healthy. Always restore to a separate, isolated target.

**Declaring success when the command exits zero.** The restore command completing without error means the files were processed. It does not mean the data is correct, the indexes are valid, the foreign keys hold, or the application can use the result. Functional verification is not optional.

**Skipping the clock.** Many teams run restores without timing them. Then when asked "does this meet our two-hour RTO?", the honest answer is "we don't know." Time the drill. Record the time. Compare it to the target.

**Drilling only the happy path.** A drill that uses last night's clean backup in a perfect environment is useful but incomplete. At least occasionally, drill with a backup from a week ago (simulating a recent failure you didn't catch), or drill with a team member who has not done it before, or drill during off-hours when the usual person is unavailable. The goal is to find the surprises before the incident does.

**Leaving the isolated copy up.** A restore creates a full copy of production data, including PII. Leaving that copy running in an ad-hoc environment after the drill is over creates an access-control and compliance risk. Tear it down, confirm it is gone, and note the teardown in the drill log.

**Never updating the drill runbook.** The backup configuration changes. The database schema grows. New schemas are added for new integrations. If the drill runbook is not updated when these changes happen, it will be wrong when you need it most. Treat the runbook as a living document; assign someone ownership of keeping it current.

**Confusing "we have backups" with "we can recover."** These are two different claims. Having backups means copies exist. Being able to recover means you have proven you can turn those copies back into a running system within your RTO, with a data gap within your RPO, and that the resulting system actually works. The drill is what closes the gap between these two claims.

---

## Terms used

**Restore drill:** A planned, structured exercise in which a backup is retrieved and used to rebuild a system in an isolated environment, for the purpose of validating that the backup works, measuring recovery time, measuring data gap, and verifying that the restored system functions correctly.

**Validity:** Whether a backup can be successfully restored at all — the basic check that the files are intact, the encryption key is available, and the restore process completes without error.

**Functional verification:** The set of checks run against a restored system to confirm it actually works — application queries return correct data, integrations can reconnect, referential integrity holds. Distinct from and more demanding than a simple "restore command succeeded" check.

**RTO (Recovery Time Objective):** The maximum time allowed to restore a system to operation after a failure. If the drill takes longer than the RTO, the drill has revealed a gap that must be addressed.

**RPO (Recovery Point Objective):** The maximum acceptable age of recovered data — how much data loss, measured in time, is tolerable. If the data gap in the restored system exceeds the RPO, the drill has revealed a gap.

**Data gap:** In the context of a drill, the difference between the timestamp of the most recent record in the restored system and the simulated incident time. This is the measured RPO of the backup used.

**Drill log:** The written record of a restore drill, capturing date, system, elapsed time, data gap, functional verification results, pass/fail against targets, and sign-off. The artifact that turns a drill from an informal exercise into a governed record.

**Last-passed date:** The most recent date on which a restore drill for a given system completed successfully. An undrilled backup tier has no last-passed date, which is treated as equivalent to having no backup for that tier.

**Isolated restore environment:** A separate database instance or compute environment, completely disconnected from production, where a restore is performed during a drill. Prevents any risk of overwriting or corrupting live data.

**Drill runbook:** A step-by-step procedure document for performing a restore, including credential locations, restore commands, verification steps, and escalation paths. Designed to be followed by someone who has not done it before.

---

## Going deeper

The restore drill is where the abstractions of earlier rungs become real. Your RPO and RTO targets (Rung 2) are only meaningful if you have measured them in practice; the drill is the measurement. Your backup tier configuration (Rung 4) only matters if the output of that configuration can actually be used to restore; the drill is the proof. Your PITR setup (Rung 5) only provides a time-machine if someone has actually wound the clock back and confirmed the result is correct; the drill is that confirmation.

For a system like the GEG panel database — holding PII, consent records, COPPA-adjacent participant data, and the history of every payment made to every research participant — the drill is not a technical nicety. It is the operational foundation that allows the operations owner to say, with evidence, that the data is protected and recoverable. Not "we believe our backups work." "We restored from backup on this date, it took this long, this is what we verified, and here is the log."

The next rung (R8) will complicate this picture: restoring the data is not the same as restoring the behavior. If the application that reads the database has moved forward — schema migrations applied, code deployed that expects new columns or dropped old ones — then a database restore can produce a working database that a broken application cannot use. But that problem is only discoverable if you have first mastered the restore drill itself. The drill gets you to a working database. Rung 8 asks what happens when the application disagrees with what "working" means.

For now, the goal is the log. Run the drill. Time it. Verify it functions. Write it down. File it somewhere the operations owner can find it. Repeat on cadence. That is the discipline.
