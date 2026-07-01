# The Recovery Runbook a Non-Technical Owner Can Trust

> Synthesis: a tested, owned, legible plan that turns disaster from a panic into a procedure — and proves to the owner that her data and integrations have a known way back.

**Tier:** Master · **Lesson handle:** A complete DR runbook for at least two Tier-0 systems, reviewed and signed off by a non-technical stakeholder, with drill results attached

---

## Intuition

Imagine handing the keys to your house to a neighbor before you leave for two weeks. You do not hand them a box of spare keys, a sticky note that says "the lock is the one on the left," and a hope that they figure it out. You hand them a single laminated card: which key opens which door, where the fuse box is, what number to call if the boiler trips, and the one thing they must never do. The card is not for you — it is written so that a competent person who has never set foot in your house can act without freezing.

A DR runbook is that laminated card for your data and integrations. Everything built in the previous nine lessons — tiering, RPO/RTO targets, PITR windows, 3-2-1 placement, immutable offsite copies, restore drills, the schema/code pairing trap, blast-radius containment — is only as valuable as the moment someone needs it and can find, read, and trust a single document that tells them exactly what to do. The runbook is the artifact that converts nine good engineering habits into one operational guarantee. **A backup you have never restored is not a backup — it is a hope; disaster recovery is the discipline of deciding in advance how much you can afford to lose and how fast you must be back, then proving — by tested restore — that you can actually get the panel's data and integrations back before the day you have to.**

---

## What's actually happening

### Why the runbook is a people problem, not a technology problem

By the time you reach a real disaster — a ransomware event, a mass-delete from a misconfigured webhook, a PITR needed at 2 a.m. on a Saturday — the people executing recovery are operating under stress, time pressure, and incomplete information. The engineer who built the backup system may be unavailable. The person holding vendor credentials may be the one who triggered the incident. The operations owner is on the phone with leadership asking for an ETA she cannot give because nobody wrote one down.

The runbook solves a cognitive load problem. Under stress, human working memory collapses. People skip steps. They restore the wrong version. They bring up the application against an un-migrated schema. They forget to reconnect the incentives webhook before telling the research team the system is live — and participant payments fail silently for six hours. A runbook is a checklist in the surgical sense: not an insult to competence, but an acknowledgment that competence under pressure needs a scaffold.

For Interpret's situation specifically, the runbook is also a compliance and trust artifact. The Good Entertainment Group panel is built on consented, verified human participants. Their PII — demographics, behavioral profiles, biometric video consent records — cannot be re-collected. If that data is lost and the runbook does not exist, the loss is permanent and the trust relationship with participants is broken. The operations owner who manages those vendor relationships and that data estate needs to be able to read the runbook and answer "yes" to three questions: Is there a named person who owns this? Is there a documented way back for every system I care about? Has someone actually proven it works? If she cannot answer yes to all three, the program does not exist in any meaningful sense — it is a set of technical artifacts that nobody can use.

### The five-phase loop and what each phase requires

Every restore, whether from a scheduled drill or a live incident, moves through five phases. Each phase has a defined entry condition, a set of required decisions or actions, and an exit criterion that must be met before the next phase begins.

**DETECT** is the trigger. Something corrupted, something missing, someone reported a discrepancy, or the calendar says it is drill day. Detection is only useful if it routes to a named person with authority to act. An alert that fires into a shared Slack channel with no on-call rotation is not detection — it is noise. A monitor that emails a ticketing queue with no SLA is not detection. Detection requires a named recipient, a severity classification, and a maximum time-to-acknowledge.

**DECIDE** is the most underestimated phase. Before touching anything: which tier is this system? What is the agreed RPO? What is the agreed RTO? Is this a full restore or a PITR? If PITR, what is the target timestamp and has it been confirmed against the WAL retention window? What is the correct application code version to pair with the data version being restored? Who has authority to authorize the restore? This phase should take minutes, not hours, but skipping it causes most restore failures.

**RESTORE** is the mechanical execution. Pull from the correct location — not the local snapshot if the local environment is compromised, the immutable offsite copy. Rebuild in isolation. Do not restore directly into production. Apply schema migrations to match the code version being used. Reconnect integrations in the correct order (the CRM hub before satellites, not the reverse). Log every action with timestamps.

**VERIFY** is what separates a real restore from a claimed restore. Spot-check row counts against known baselines. Confirm PITR landed at the correct boundary. Run the integration smoke tests — does the incentives API respond? Does the survey tool receive a webhook? Does the behavior-profiling satellite sync? Ask a member of the research team to run a representative query. Measure the elapsed time from DETECT to VERIFY-passed: that is your actual RTO, and it must be recorded against the target.

**RESUME** is the cutover and re-announcement. Switch traffic. Re-enable scheduled jobs. Confirm satellite integrations are live and bidirectional. Notify the operations owner. Open a post-mortem or drill debrief — even if this was a scheduled drill — because the written record of what was hard, what was slow, and what the runbook missed is how the runbook improves.

```mermaid
flowchart TD
    A["DETECT\n(corruption, loss, or drill trigger)"] --> B["DECIDE\nTier? RPO/RTO? PITR or full?\nCode+data version pairing?\nAuthorization confirmed?"]
    B --> C["RESTORE\nPull from immutable offsite\nBuild in isolation\nApply schema migrations\nReconnect integrations in order"]
    C --> D["VERIFY\nRow counts, PITR boundary\nIntegration smoke tests\nResearch-team query\nMeasure actual RTO vs target"]
    D -->|"VERIFY fails"| B
    D -->|"VERIFY passes"| E["RESUME\nCut over to production\nRe-enable jobs + satellites\nNotify owner\nPost-mortem / drill debrief"]
    E --> F["Update runbook\nwith drill date + RTO result"]
    F -.->|"Next drill cycle"| A
```
*The DR restore loop: five named phases with a feedback edge from VERIFY back to DECIDE when validation fails, ensuring no premature cutover.*

### What the runbook document must contain

A runbook is not a wiki page full of background reading. It is an operational checklist. For each Tier-0 system it must contain exactly:

- **System name and owner:** the person whose name is on it, with a backup contact
- **Tier classification and rationale:** one sentence explaining why this is Tier-0
- **RPO target:** expressed in wall-clock time ("4 hours") and what it means in data terms ("at most 4 hours of participant profile updates lost")
- **RTO target:** expressed in wall-clock time ("2 hours") and what clock starts the count ("from the moment the on-call engineer acknowledges the alert")
- **Backup location(s):** exact storage bucket or vault path, not "the cloud backup"
- **Credential source:** where the decryption keys and storage credentials live — ideally a secrets manager entry name, never a password pasted into the document
- **PITR window:** how far back PITR can reach and where the WAL is stored
- **Code/data pairing rule:** where to find the schema migration history, how to identify the correct application version for a given database snapshot
- **Restore procedure:** numbered steps, not prose
- **Verification checklist:** specific things to check, not "make sure it works"
- **Integration reconnect order:** which satellite must come up before which, and what confirms each is live
- **Drill history:** a table of the last N drills — date, scenario, actual RTO achieved, who ran it, what failed or was slow
- **Last-passed date:** prominently displayed at the top, so the operations owner can see at a glance how stale the proof is

### The code/data pairing rule — the trap that bites late

Lesson 8 of this series established the schema/code trap: restoring the database to a past state does not automatically restore the application to the version that understood that schema. The runbook must solve this explicitly. The solution is a documented mapping — ideally a table in the runbook or a reference to a tagged release in the application repository — that says: "For a database restore to any point before migration M-247 was applied, deploy application tag v3.1.2 or earlier." This rule must be tested in every drill, not just noted in the document. A runbook that documents the rule but has never exercised it is a hope, not a proof.

### Making the runbook legible to the non-technical owner

Technical runbooks fail their most important audience: the person who has to authorize action, communicate with leadership and participants, and decide when the system is safe to resume research operations. She does not need to understand WAL replay. She needs to be able to answer three questions from a single page:

1. Who owns this right now, and how do I reach them?
2. What is the worst-case data loss and recovery time for the panel database, and has that been tested?
3. What do I tell research teams while we are recovering?

The runbook should have a one-page executive summary at the top that answers those three questions in plain language. The technical detail lives below it. The operations owner should be able to sign the summary page, which is how the runbook becomes an organizational commitment rather than an engineering side project.

---

## The workflow (copy this)

**Phase 0 — Inventory before you write**
List every system the research team depends on. Assign each a tier (0, 1, 2) based on: would a 24-hour loss of this system halt a live study or lose participant PII? Tier-0 means yes to either. Do this with the operations owner in the room — she knows which tools have active studies running.

**Phase 1 — Establish targets per system**
For each Tier-0 system, agree on RPO and RTO with the operations owner. Write the numbers down and get sign-off. These are organizational decisions, not engineering decisions. Engineering's job is to tell her what is technically feasible and what it costs to achieve it.

**Phase 2 — Document backup locations and credentials**
For each Tier-0 system: confirm where the backup lives (bucket path, vault name), confirm the retention period matches the RPO target, confirm the PITR window is within the agreed RPO, and confirm decryption credentials are in the secrets manager and the runbook references the key name — not the key value.

**Phase 3 — Write the restore procedure as numbered steps**
Walk through a restore mentally, or better, actually do one in a staging environment while writing the steps. Every decision point that required you to stop and think is a step that needs to be explicit in the runbook. Steps must be specific enough that a competent engineer who did not build the system can execute them without calling you.

**Phase 4 — Write the verification checklist**
List the specific things that must be true before you call a restore successful: row counts, known-good query results, integration endpoint responses, webhook delivery confirmation, research-team sign-off. Each item must be binary — pass or fail — not qualitative.

**Phase 5 — Run the first drill and record the result**
Execute the restore procedure against a non-production copy of the data. Time every phase. Record what was unclear, what was slow, what required improvisation. Update the runbook with those corrections. Record the drill date, who ran it, and the actual RTO achieved.

**Phase 6 — Present the summary page to the operations owner**
Walk her through the one-page summary. Ask her to confirm that the RPO/RTO numbers match her operational tolerance. Ask her to confirm she knows how to reach the named owner. Get her signature or written acknowledgment. Set the next drill date on the calendar before you leave the meeting.

**Phase 7 — Repeat on cadence**
Every Tier-0 system gets a drill at least quarterly. After every drill, the "last-passed date" and "actual RTO" fields in the runbook are updated. If a drill fails or exceeds the RTO target, a corrective action is opened before the next one is scheduled.

---

## Produce the artifact

A complete DR runbook covering at least two Tier-0 systems in Interpret's estate (for example: the GEG panel database and the CRM-hub integration layer). The document must include:

- A one-page executive summary the operations owner can read and sign
- Per-system sections with all required fields (RPO, RTO, backup location, credential reference, PITR window, code/data pairing rule, restore procedure as numbered steps, verification checklist, integration reconnect order)
- A drill history table with at least one recorded drill per system (run it against staging; document date, scenario, actual RTO, findings)
- The "last-passed date" displayed prominently at the top of each system section
- Written sign-off from a non-technical stakeholder that the summary is legible and the targets are agreed

Present the summary page to your interviewer as if she is the operations owner. Be prepared to point to the drill history and say: "This is when we last tested it, this is how long it actually took, and this is what we fixed afterward."

---

## Pitfalls

**The runbook that lives only in a developer's head.** The most common failure mode. The engineer who built the backup system is the only person who knows where the keys are, what the restore command is, and which schema migration to check. When that engineer is unavailable — vacation, incident fatigue, sudden departure — the runbook does not exist. Every critical piece of information must be in the document, findable by someone who was not in the room when the system was built.

**Credentials embedded in the document.** A runbook stored in a shared wiki or Notion page with actual passwords or API keys in it is a security incident waiting to happen. The document should reference a secrets-manager entry by name. The credentials themselves live in the vault, access-controlled separately from the runbook.

**Drill scenarios that are too easy.** Drilling a clean restore of a healthy database to a staging environment is useful exactly once — when you first confirm the mechanism works. After that, drills must introduce realistic complications: restore from the offsite copy (not the local snapshot), restore to a PITR timestamp that requires partial WAL replay, simulate a scenario where the primary backup location is unavailable. If every drill passes trivially, the drill is not testing what will actually happen.

**RTO measured from "we started restoring" instead of "we detected the incident."** The clock starts at detection. If detection takes four hours and restore takes two, the RTO is six hours, not two. The runbook must define exactly when the clock starts, and every drill must measure from that point.

**Forgetting satellite reconnect order.** After a full restore of the CRM hub, the satellite integrations — incentives/payments, behavior-profile sync, survey tools — must be reconnected in the correct dependency order. Reconnecting the incentives webhook before the participant identity records are confirmed in the restored database results in payment events that cannot be matched to participants. The runbook must specify the reconnect sequence explicitly.

**Treating the runbook as a one-time artifact.** Systems change. Schemas migrate. Vendors update their APIs. A runbook written eighteen months ago for a system that has been through four major releases is dangerous — it describes a system that no longer exists. The runbook is a living document. Every release that touches a Tier-0 system should include a runbook review step.

**No ownership for the runbook itself.** If the runbook has no named owner, it gets stale. Assign ownership explicitly — not to a team, to a person — with a calendar reminder to review it before every quarterly drill.

---

## Terms used

**DR runbook:** A documented, step-by-step procedure for detecting, deciding, restoring, verifying, and resuming after a data loss or system failure event, covering a specific system or set of systems.

**Drill:** A scheduled, deliberate execution of the restore procedure against non-production data, intended to validate that the runbook is correct, the backups are accessible, and the RTO target can be met.

**Executive summary (runbook):** A one-page, plain-language section of the runbook written for a non-technical operations owner, answering: who owns this, what are the worst-case targets, and have those targets been proven.

**Immutable offsite copy:** A backup stored in a location physically and logically separated from the primary environment, with write-once protections that prevent modification or deletion by the same credentials that could compromise the primary.

**Integration reconnect order:** The documented sequence in which satellite systems (incentives, survey tools, behavior-profile sync, etc.) must be re-attached to the primary system after a restore, to prevent data mismatches or silent failures.

**Last-passed date:** The date of the most recent successful restore drill for a given system, displayed prominently in the runbook so staleness is immediately visible.

**Named owner:** The specific individual (not a team or role) responsible for maintaining the runbook, executing drills, and being reachable during an incident for the system in question.

**PITR window:** The farthest-back point to which a point-in-time recovery can be performed, determined by WAL retention policy and base backup frequency.

**RPO (Recovery Point Objective):** The maximum amount of data loss, measured in time, that the organization has agreed is acceptable for a given system.

**RTO (Recovery Time Objective):** The maximum elapsed time from incident detection to the system being verified as restored and available, agreed in advance for a given system.

**Schema/code pairing rule:** The documented mapping between database schema versions (migration checkpoints) and the application code versions that are compatible with those schemas, required to avoid restoring a database into an application that cannot read it correctly.

**Tier-0 system:** A system whose loss for 24 hours would halt a live research study or result in PII data loss; the highest-priority class for backup frequency, RTO target, and runbook coverage.

---

## Going deeper

Everything in this lesson synthesizes the nine rungs that preceded it. To fully own the artifact produced here, a practitioner should be able to speak fluently to every component the runbook references:

- **Backup mechanics (L01, L04):** Know the difference between a snapshot, a WAL-based backup, and replication — because the runbook's "backup location" field must specify which type it is referencing and what its guarantees are.
- **RPO/RTO target-setting (L02, L03):** Be able to explain to the operations owner why the numbers are what they are and what it would cost (technically and financially) to halve the RTO for the panel database.
- **PITR (L05):** Be able to walk through a PITR restore at the command line — or in the managed-database console — during a drill, including confirming that the WAL sequence reached the target timestamp.
- **3-2-1 and immutability (L06):** Be able to show the operations owner where the offsite immutable copy lives, how long it is retained, and how you would reach it if the primary cloud account were compromised.
- **Restore drill rigor (L07):** Be able to cite the last drill result from memory — date, scenario, actual RTO, what was hard — because that is the question most likely to come in an operational review.
- **Schema/code pairing (L08):** Be able to produce the migration-to-release mapping table from the application repository and explain how you verified it during the last drill.
- **Blast radius (L09):** Be able to explain what happens to the runbook if the ransomware scenario is real — specifically, confirm that the offsite immutable copy is accessible from a clean environment using credentials that were not exposed in the incident.

The test of mastery is not whether the runbook exists. It is whether a competent person who did not write it can pick it up at 2 a.m. with no context, execute it under stress, and bring the panel's data and integrations back within the agreed time. That is the guarantee the operations owner needs. That is the guarantee the word "reliable" actually means. Secure the way back before you take the risk — and prove, on a calendar, that the way back still works.
