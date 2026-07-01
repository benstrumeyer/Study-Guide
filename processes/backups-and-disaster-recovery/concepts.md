# Backups & Disaster Recovery — RPO/RTO, Tested Restores & Point-in-Time Recovery

Disaster recovery is not a technical nicety — it is the discipline of deciding, in advance, how much your organization can afford to lose and how fast it must be back, then proving those promises hold by actually restoring data before the day you are forced to. **A backup you have never restored is not a backup — it's a hope; disaster recovery is the discipline of deciding in advance how much you can afford to lose and how fast you must be back, then proving — by tested restore — that you can actually get the panel's data and integrations back before the day you have to.** For an operation like Interpret's Good Entertainment Group panel — where data is real people's consented, verified, sometimes COPPA-protected identities and behavioral history — the cost of getting this wrong is not an inconvenience but an irreversible breach of trust and a regulatory exposure. Every rung in this ladder tightens the chain from "we think we're covered" to "we can prove it."

```mermaid
flowchart TD
    A[Disaster Strikes] --> B{What kind?}
    B -->|Hardware / availability| C[Replication saves you]
    B -->|Quick accidental change| D[Snapshot saves you]
    B -->|Mass delete / ransomware / account loss| E[Independent Backup saves you]
    E --> F{How much lost?}
    F -->|Measured by RPO| G[Backup frequency drives this]
    F -->|Measured by RTO| H[Restore tooling + drills drive this]
    G & H --> I[Per-system Tier 0 / 1 / 2 targets]
    I --> J[PITR: rewind to the second before]
    J --> K[3-2-1 + Immutable + Offsite layout]
    K --> L[Tested Restore Drill]
    L --> M[Schema + Code pairing on restore]
    M --> N[Blast radius design: air-gap + least privilege]
    N --> O[Recovery Runbook the owner can trust]
```

*The full DR chain: from the type of disaster, through the right protection mechanism, to the tested runbook that proves it works.*

---

## Rung 1 — Beginner: Backups, Snapshots, and Replication Are Not the Same Thing

**Cluster: Three words people use interchangeably that protect against three different disasters**

Think of a backup as a photograph: it captures the entire room at a moment in time, is stored somewhere independent, and can be taken out weeks later to reconstruct what was there. A snapshot is a bookmark in the same book you are reading — it marks where you were so you can flip back quickly, but if the book itself is destroyed, the bookmark is gone with it. Replication is a second person sitting beside you, writing down every word the instant you do — so if your pen runs dry the second person keeps the record, but if you write a mistake both of you write the same mistake in lockstep. These three mechanisms protect against three non-overlapping disasters: hardware failure (replication handles it), quick human error where the storage survives (snapshot handles it), and anything that destroys or compromises the storage account or tenant itself (only an independent backup handles it).

Grounding this in Interpret's estate matters urgently. The Supabase/Postgres panel database that holds consented GEG participant records likely has read-replica replication for availability and daily snapshots for quick rollback — but neither of those survives the scenario that actually keeps operations leaders awake: an AI-generated sync job that mass-deletes participant rows because of a mis-mapped field, or a compromised SaaS account whose attacker wipes the project. The replica faithfully replicated the delete in milliseconds. The snapshot lived in the same project that was just wiped. Only a separately held, independently stored backup — written to a different account, different provider, different trust boundary — survives that. "We have replication" is the single most dangerous false comfort in a fragmented SaaS glue-stack, because it sounds like safety while covering only the narrowest class of failures.

**Handle:** Produce a one-page table for a system you know. Three rows (Backup / Snapshot / Replication), three columns (What it is, What disaster it protects against, What disaster it does NOT protect against). Fill every cell with a concrete, system-specific answer, not generic definitions.

---

## Rung 2 — Beginner: RPO and RTO — How Much Can You Lose, How Fast Must You Be Back

**Cluster: The two numbers that turn "do we have backups" into an answerable question**

RPO — Recovery Point Objective — is the maximum amount of data loss, measured in time, that your organization can accept. Picture a timeline: incident is detected at 14:00, last confirmed good backup was taken at 13:00. Up to one hour of panel survey responses, participant profile updates, and consent records are gone — that gap is your RPO exposure. If one hour of loss is tolerable, your backup frequency is correctly sized. If even ten minutes of participant consent records being unrecoverable would be a regulatory problem, your RPO must shrink to ten minutes and your backup strategy must change to match. RTO — Recovery Time Objective — is the maximum acceptable time between the incident being declared and the system being functional again. Back online at 16:00 means the research teams were dark for two hours; if two hours breaks a panel wave or a scheduled incentive run, the RTO is too loose. Crucially, both numbers are business decisions, not technical defaults — they belong to the operations owner and the research leadership, not to the engineer who happened to configure the backup job.

RPO directly drives backup frequency: a one-hour RPO demands at least hourly capture of all changes, which for a transactional Postgres database points straight toward write-ahead log streaming (covered in Rung 4 and 5) rather than nightly dump files. RTO directly drives your restore tooling and how often you rehearse it — a two-hour RTO is meaningless if your restore procedure has never been tested and nobody knows where the credentials are. Tighter numbers cost more in storage, compute, and engineering time, which is precisely why they must be set deliberately per system rather than applied as a blanket company policy. The two numbers together form a contract: backup frequency is the promise, restore rehearsal is the proof.

**Handle:** Write proposed RPO and RTO for two named systems in an organization you know, plus one sentence each justifying the number in terms of who is concretely harmed by loss or downtime at that scale — name a person, a team, or a compliance obligation, not a vague "the business."

---

## Rung 3 — Novice: Choosing RPO/RTO Per System, Not Per Company

**Cluster: Tiering systems by how much their loss actually hurts**

The rookie move is one blanket backup policy across everything. The incentive-payments ledger recording who was paid for panel participation, the CRM's master store of consented PII with COPPA exposure for minors, and a cache of survey tool UI styling preferences do not warrant the same RPO/RTO — one is money and legal accountability, one is the most sensitive regulated data in the estate, and one is cosmetic and fully rebuildable from a config file. A useful mental model is three tiers. Tier 0: irreplaceable and/or regulatory — panel PII, consent records, payment ledgers, biometric video consent chains. These get the tightest RPO (minutes to near-zero) and the tightest RTO (hours, not days), because loss is unrecoverable and the harm is to real humans and to Interpret's legal standing. Tier 1: important and painful to lose but survivable — aggregated survey response data, project metadata, integration configuration. Tier 2: rebuildable from an authoritative source — a satellite tool's local cache of data that lives authoritatively somewhere else, a derived report, a formatting preference.

The critical nuance in a glue-stack estate is identifying the system of record for each fact. In Interpret's architecture, participant profile data might exist in the CRM (system of record), be synced to a survey tool (Tier 2 copy there, rebuildable by re-syncing), and also appear in a behavior-profiling satellite (also Tier 2, derived). But if the CRM backup fails and the CRM is lost, those satellite copies are orphaned and stale — so Tier 0 protection must go on the CRM, not on the satellites. The danger with AI-generated glue code is that it often writes authoritative mutations into places nobody designated as a system of record: a Lovable-built sync job might update a payment status only in the incentive-payments tool and never write back to the CRM, silently making the satellite the only source of truth for that fact. Tiering forces the question "where does this fact live, and is that place protected at the right level?"

**Handle:** Produce a tiering table classifying four to six named data assets from a real or realistic system into Tier 0, 1, or 2, with the RPO/RTO each tier gets, the designated system of record for each, and a one-sentence note on whether a satellite copy exists and whether it is rebuildable if the source is lost.

---

## Rung 4 — Novice: Backup Tiers — Full, Incremental, Differential, and the WAL

**Cluster: How copies are actually taken so they're affordable and frequent enough**

Three classical backup shapes trade storage cost against restore complexity. A full backup copies every byte — imagine photographing every object in the room: slow, large, but the restore is simple because you only need one file. An incremental backup copies only what changed since the last backup of any kind (the last full or the last incremental): imagine photographing only what moved since the previous shot. Small and fast to take, but to restore Wednesday you must replay Monday's full, then Tuesday's incremental, then Wednesday's — a chain where one corrupt or missing link breaks the whole restore. A differential backup copies everything that changed since the last full: you always replay exactly two files (the last full plus the current differential), which is simpler to restore than incrementals but larger to store. A common practical schedule is a weekly full with daily or even hourly incrementals on top, accepting longer restore chains in exchange for more frequent coverage.

The write-ahead log (WAL) is the mechanism that makes near-zero RPO achievable for transactional databases like Postgres. Every change to the database is written to the WAL before it is applied to the data files — it is the database's own internal journal of every insert, update, and delete, in order, with timestamps. A base backup captures the data files at a point in time; streaming the WAL continuously after that base backup means you can reconstruct the database to almost any moment by replaying the log up to that instant. This is the foundation of Point-in-Time Recovery, covered in Rung 5. One operational warning: a long incremental chain is fragile. If any link in the chain is corrupt or missing, every restore that depends on it fails silently — you only discover this during a real incident. The discipline of periodic full backups and tested restores (Rung 7) exists precisely to catch this before the moment of crisis.

**Handle:** Diagram a concrete backup schedule for one Tier-0 system — for example, a weekly full with daily incrementals and continuous WAL streaming — and write out the restore steps that schedule implies, in the order a human would actually execute them, naming any dependencies between steps.

---

## Rung 5 — Intermediate: Point-in-Time Recovery — Rewinding to the Second Before the Mistake

**Cluster: Base backup plus replayed log equals a time machine**

Point-in-Time Recovery (PITR) works like this: restore the most recent base backup — a full snapshot of the database files — then feed the WAL archive forward and instruct it to stop at a specific moment in time. The database replays every committed transaction in sequence and halts exactly where you tell it. This gives you a time machine whose granularity is the transaction, not the backup schedule. The scenario PITR is built for is not "the server died" — replication handles that — but "a script ran at 14:32 and corrupted or deleted data, and kept running for three hours before anyone noticed." A nightly dump gives you yesterday; PITR gives you 14:31:59. For Interpret's panel — where a mis-configured AI-generated sync job could rewrite participant eligibility flags or zero out payment records across thousands of rows — the ability to rewind to the second before the bad transaction is the difference between a recoverable incident and a catastrophic one.

Managed Postgres environments like Supabase typically expose PITR within a configurable retention window: you can rewind to any point in the last N days, where N is a setting you choose and pay for. This window is finite and matters enormously. The failure mode is silent corruption that hides longer than the window: a slowly propagating data error introduced three weeks ago that nobody notices until today, when the retention window is only seven days. Seven-day retention means the earliest clean restore point is also corrupted, and PITR cannot save you. The practical design question is: "What is the longest we could plausibly run before detecting a data quality problem?" — and the retention window must exceed that lag. It is also worth distinguishing physical from logical backups. Physical backups capture the actual database file bytes and are what enables second-level PITR replay. Logical backups (a pg_dump of SQL statements or row data) are portable and readable but cannot support sub-day point-in-time rewind. Both have their place, but PITR requires the physical path.

**Handle:** Write the exact PITR recovery play for one realistic corruption scenario tied to a system you know — name the corruption event, the target recovery timestamp and how you would determine it, the retention window required to make it possible, and one sentence on what would have been unrecoverable if the retention window had been shorter than the detection lag.

---

## Rung 6 — Intermediate: 3-2-1, Retention, and Immutable/Offsite Copies

**Cluster: Where the copies live so one bad day can't take them all**

The 3-2-1 rule is the minimum survivability layout: three copies of the data, on two different storage media or services, with at least one copy offsite — meaning in a different physical location or cloud account than the primary. The logic is fault-domain isolation. A single cloud account compromise, a single data center outage, or a single SaaS vendor going dark must not be able to reach all three copies at once. For Interpret's estate, "offsite" must mean a genuinely separate trust boundary: a different cloud provider account, different credentials, different identity — not a second bucket in the same AWS account that a compromised IAM key can also delete, and not a second Supabase project under the same billing email that a compromised login can also wipe. If every backup for the GEG panel lives inside the same SaaS tenant that was just breached, you have one copy wearing a trench coat.

Retention is the policy governing how long each backup tier is kept: daily backups for thirty days, weekly backups for six months, monthly backups for a year is a common tiered schedule. The critical design constraint is that retention must outlive your detection lag. A slow PII leak introduced into the panel database thirty-five days ago is invisible if your retention is thirty days — your oldest clean restore is also compromised. Immutability closes the final gap: a write-once, object-locked (sometimes called WORM) copy that cannot be modified or deleted even by a user with full storage credentials. Cloud object stores offer this via object lock policies; once set, the backup cannot be touched until the lock period expires, regardless of who has the access keys. An immutable offsite copy is the one that survives ransomware, a disgruntled insider, and a buggy cleanup script with admin credentials. It is the backup you can always get back to.

**Handle:** Map a real or realistic backup layout against the 3-2-1 rule — name all three copies, identify the two storage types or accounts, confirm which is offsite, state the retention schedule for each tier, and specify which copy is immutable, how immutability is enforced, and why that copy is outside the blast radius of a primary account compromise.

---

## Rung 7 — Advanced: The Restore Drill — The Only Test That Counts

**Cluster: Proving the way back works before you bet the panel on it**

An untested backup is Schrödinger's backup: it is simultaneously working and broken until you actually restore it, and you do not want to collapse that wavefunction during a real outage with research leadership watching. Backups fail silently for mundane reasons that accumulate invisibly: the backup job has been erroring for three weeks and the alert email went to a shared inbox nobody reads; the pg_dump excluded a schema that was added last month; the encryption key that protects the backup archive was rotated and the reference was never updated; the restore process that was estimated to take two hours actually takes nine, which is seven hours past your RTO. The only proof that none of these failures have occurred is a periodic restore drill: take a real backup, restore it to an isolated environment that mirrors production, and measure what you get.

A rigorous drill answers four distinct questions, not one. Validity: did the restore complete without errors, and is the data actually present and intact? RTO measurement: how long did the complete restore take, wall-clock time from "start" to "functioning system" — does it meet the target? RPO measurement: what is the timestamp of the most recent data in the restored system, and how far is that from when the backup was taken — does it meet the target? Functional verification: does the restored system actually work — can the integration credentials reconnect, do the foreign-key relationships between tables hold, can a research team run a real query against their panel segment and get correct results? The last check catches the class of failures that purely technical restore verification misses: a structurally complete database that is logically incoherent. Drills must also rehearse the human steps alongside the technical ones: who has the encryption key, who has the storage credentials, who authorizes the restore, who declares it complete. Discovering that the person who knows the restore procedure is on vacation is a finding, not a catastrophe — but only if you discover it during a drill.

**Handle:** Write a restore-drill procedure for one Tier-0 system. Include: the trigger cadence (how often the drill runs and who owns it), the isolated environment setup, the four success checks (validity, measured RTO, measured RPO, functional verification) with specific pass/fail criteria for each, and the sign-off record format that proves the drill was completed and what it found.

---

## Rung 8 — Advanced: Restoring Data Is Not Restoring Behavior — The Schema/Code Trap

**Cluster: Why rolling the database back can break the app that reads it**

Here is the trap that catches even experienced engineers: data and the code that reads it evolve together. A database schema migration might drop a column, change an enum's allowed values, split a table, or re-type a field from string to integer. Once that migration runs, the application code is updated to match the new shape. If you now restore last week's database under this week's application, the application tries to read columns that no longer exist in the old schema, or writes values the old schema cannot accept. If you try to run the old application against the current database after a partial rollback, the mismatches compound. In either direction, you can produce corruption that is subtler and harder to detect than the original incident — writes that appear to succeed but silently lose data, queries that return wrong results without erroring.

The discipline is to treat the unit of recovery as the code-and-data pair, not the database alone. Before any risky schema migration, the checklist is: take a snapshot, confirm the current codebase version, and verify that you can restore both together to a working state. When you execute a restore, ask: "Which application version pairs with the schema version I am restoring to?" Some migrations are irreversible by design — a column was dropped and a month of writes have gone into the new layout. In those cases, the safe recovery path is roll-forward-with-a-fix: deploy a corrective patch that repairs the data in place rather than trying to rewind. This principle extends to Interpret's AI-generated glue code: a webhook handler, a sync job, and a satellite SaaS tool each have their own assumptions about field names, types, and presence. Rolling back the Supabase database to yesterday's schema but leaving today's webhook handler running against it will silently desync every satellite that has already processed the new shape. "Secure the way back before you take the risk" means: before you run any migration that cannot be cleanly reversed, confirm the restore path for code plus data together.

**Handle:** Walk through one specific risky schema migration — describe the change, the forward-only constraint it creates, and the rollback plan. Explicitly state which application code version pairs with the restored data version, name one integration or satellite tool that would break on a naive data-only rollback, and describe how you would detect that breakage.

---

## Rung 9 — Expert: Blast Radius — Ransomware, Mass Delete, and the Air-Gapped Way Back

**Cluster: Designing backups to survive an adversary or a script with your credentials**

The disaster planning most organizations do is built around accidents and hardware failure. The disaster that actually ends companies is an adversary — or a runaway automated process with broad credentials — that can reach and destroy not just the primary data but the backups as well. Ransomware that encrypts the database and then walks the same credentials to the backup bucket and encrypts that too leaves you with nothing. A compromised OAuth token for an AI-generated sync agent that has write access to the primary store and read-delete access to the snapshot store achieves the same outcome without a human attacker. In Interpret's estate, where AI-generated glue code is explicitly part of the architecture, the risk is concrete: a Lovable- or Claude-generated agent with a service account key that was provisioned with "just enough access to do its job" and "just a bit extra for debugging" can become the vector that wipes the panel participant records and the copies meant to recover them. Replication and same-tenant snapshots offer zero protection here because they are inside the blast radius by definition.

The defense requires overlapping controls at different trust boundaries. Immutable, object-locked copies enforce write-once at the storage layer: even an authenticated attacker with the storage admin key cannot delete or modify a locked object before its retention period expires — the lock is enforced by the storage service itself, not by access control alone. An air-gapped offsite copy on a completely separate account, separate provider, and separate credential set is unreachable from the primary tenant even if that tenant is fully compromised. Least-privilege for every automated process means the sync job that reads participant profiles cannot touch the backup bucket at all — the credential it holds does not include that permission, so a compromised token cannot pivot to the backups. The PanelOps human-approval gate is the final layer: no destructive or participant-facing action executes without a human reviewing and confirming it, so a single compromised token cannot initiate a mass delete of consented PII records and run to completion unattended. For GEG data specifically — COPPA-exposed minor identities and biometric video consent chains — an unrecoverable loss is not an outage: it is a regulatory event and a human harm to real participants.

**Handle:** Map the blast radius of a realistic compromise scenario — name which copies survive and which are destroyed. Then specify the immutable + air-gapped + least-privilege design that guarantees at least one surviving, restorable copy of Tier-0 PII regardless of what the attacker reaches, and state the trust boundary that separates the surviving copy from the blast zone.

---

## Rung 10 — Master: The Recovery Runbook a Non-Technical Owner Can Trust

**Cluster: Synthesis — a tested, owned, legible plan that turns disaster into a procedure**

Everything in the preceding rungs converges into a single deliverable: a disaster-recovery runbook that any competent person can execute under stress, without improvising. The runbook for each covered system specifies the RPO and RTO targets with their business justification; the location and access path for each backup tier (primary, offsite, immutable); the PITR window and the procedure for selecting a recovery timestamp; the code version that pairs with a database restore and the check that confirms the pairing is correct; the detect-decide-restore-verify-resume sequence with named owners for each step; the restore-drill cadence and the date the drill last passed; and the escalation path if the primary owner is unavailable. Critically, the runbook must be legible to a non-technical operations owner: she should be able to read it and understand, without decoding jargon, that if a satellite integration desyncs or the panel database is corrupted, there is a named human responsible, a known path back, a proven time-to-recover, and an immutable copy outside the blast radius. If she reads it and is left with "but what if that doesn't work," the runbook is not done.

The executive defense for this investment is simple and must be stated plainly. Interpret's moat is the Good Entertainment Group: a verified, consented, managed human panel built over years of recruitment, relationship, and trust. You cannot re-collect a participant's consented history. You cannot rebuild the trust of a panel member whose identity data was lost or leaked. You cannot retroactively obtain consent from a minor whose data was unrecoverably corrupted. A research agency that cannot protect and recover its panel data is not a research agency — it is a liability. Disaster recovery is not IT overhead; it is the insurance that protects the moat. The one sentence the operations owner must be able to believe — "I won't make your integrations and your data my mess; I build for reliability, I change things safely, and when something breaks I own it and make it un-break-able" — is proved by a specific, auditable evidence trail: every Tier-0 system has a current RPO/RTO on record, a restore drill with a passing date, an immutable offsite copy confirmed outside the blast radius, and a runbook with a named owner. The through-line of this entire program — secure the way back before you take the risk — applies to every migration, every new integration, every AI-generated glue deployment. The runbook is how that discipline becomes an institution rather than a personal habit.

**Handle:** Produce an end-to-end DR runbook dossier for one non-trivial system. It must include: the RPO and RTO with business justification; the full backup/PITR/retention/immutability layout mapped against 3-2-1; the detect-decide-restore-verify-resume procedure with a named owner per step and an estimated time per step; the restore-drill cadence and last-passed date format; the code-and-data pairing rule for restores; and a three-to-four paragraph plain-English executive summary written for a skeptical non-technical owner explaining what is protected, how it is protected, what happens when something goes wrong, and how you know the plan works.
