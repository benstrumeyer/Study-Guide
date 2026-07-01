# No Big-Bang: The Replayable Pipeline (Stage → Map → Encrypt → Load → Reconcile)

> Unify the estate through a checkpointed pipeline that lands raw to staging, transforms in re-runnable stages, encrypts PII before load, and keeps legacy running until reconciliation passes.

**Tier:** Intermediate · **Lesson handle:** A written pipeline spec that names each stage, its checkpoint location, its failure mode, its re-run entry point, and the quarantine rule for records that fail mapping or encryption.

---

## Intuition

Picture a moving company that offers two service tiers. The cheap tier loads everything into one truck, drives across the country, and unloads it all at once. If the truck breaks down in Kansas, your furniture is in a truck in Kansas — not in Chicago, not in Boston. The expensive tier takes a different approach: they photograph and catalog everything before it leaves (Stage), pack it into labelled, sealed boxes (Map), wrap fragile items in protective material before they go into any box (Encrypt), and only load boxes into the new house once each one passes a checklist (Load). If a box gets damaged in transit they swap it out from the catalog; nothing from the new house has to come back out to fix it. The first approach is a big-bang migration. The second is a replayable pipeline.

Interpret's GEG panel is that furniture. Six systems — a CRM hub and roughly five satellite tools covering incentives, behavioral profiling, survey delivery, customer service, and video rescreening — each store some slice of a verified participant's record. A big-bang ETL that reads all six, transforms everything in memory, and writes to a canonical store in a single pass is the cheap moving company. If it fails at row 40,000 because the incentives system returned a malformed date, you have 39,999 rows in the new store and an unknown number still in the old ones, with no clean way to know which records crossed successfully. The research team cannot trust either store. You have not migrated anything — you have split your data across two broken states.

---

## What's actually happening

**The big-bang failure mode.** A single-pass ETL is not atomic. Most databases will commit each `INSERT` individually unless you wrap the entire run in one explicit transaction — which is impractical at millions of rows because it holds locks for hours. The moment the process fails mid-run, you have a partially-written target with no checkpoint showing where it stopped. Restarting from the beginning risks double-writing rows that already landed. Restarting from "where we left off" requires that you tracked where you left off, which a big-bang script usually does not.

**Stage: touch the sources exactly once.** The first stage copies each source's export verbatim and untouched into a staging area — a separate schema, a set of flat files in object storage, or a dedicated staging database. No transformation. No normalization. No PII handling. Just raw records as the source emitted them, with a timestamp and a source label. This is your checkpoint zero. If anything goes wrong downstream, you do not go back to the live CRM or the live incentives API; you go back to staged raw. The live sources keep running research operations; you have already taken your snapshot and you will not bother them again.

**Map: normalize to canonical shape.** The second stage reads staged raw and produces canonical-shaped records in a mapping output area. This is where field names align (`survey_participant_id` from one tool and `respondent_key` from another both become `canonical_participant_id`), where date formats normalize, where missing required fields surface as mapping errors rather than silent nulls. Every record that passes gets written to a map-output checkpoint. Every record that fails gets written to a quarantine log with a structured reason code. Nothing goes directly to the canonical store from this stage. If you discover a mapping bug — say, you reversed first name and last name for records from the behavioral profiling tool — you fix the mapping logic and re-run Map against the already-staged raw. You do not re-pull from the source. You do not touch Load. You re-run one stage.

**Encrypt: field-level PII tokenization before canonical load.** The third stage reads map-output and applies field-level encryption or tokenization to PII fields before writing to an encrypt-output checkpoint. For the GEG panel this means legal name, date of birth, home address, guardian contact information, and any biometric references get tokenized or envelope-encrypted here — before they ever land in the canonical store. The canonical store sees a token or ciphertext; the key vault (or tokenization service) holds the plaintext mapping. This is not optional and it is not something you do "after the migration settles." If PII lands in the canonical store in plaintext and that store is later breached or shared more broadly than intended, the tokenization-after-the-fact step requires a second migration of the already-migrated data. Encrypt it before Load, once, as a discrete pipeline stage with its own checkpoint.

**Load: write canonical records from the encrypt-output checkpoint.** The fourth stage reads encrypt-output and writes to the canonical store. Because it is reading from a checkpoint rather than from a live transformation, it is idempotent by design: re-running Load from encrypt-output either skips already-loaded records (upsert on canonical UUID) or is safe to truncate-and-reload from the checkpoint. It does not call any source system. It does not transform anything. It only writes what the previous stages already verified.

**The quarantine branch.** After Map (and again after Encrypt), any record that cannot be cleanly handled must not be auto-loaded and must not be silently dropped. It goes to a quarantine table with a reason code, the source record verbatim, and a disposition field initialized to `PENDING`. A human — the DPO, the panel operations lead, or a designated data steward — reviews quarantined records and marks each one: `MERGE`, `EXCLUDE`, `ESCALATE`, or `LEGAL_HOLD`. Only after explicit disposition does a record leave quarantine. Records involving minors whose guardian consent chain cannot be reconstructed, or records with conflicting identity signals from two different source systems, go to quarantine by default. Auto-loading them would produce ambiguous provenance in the canonical store.

**Legacy stays authoritative until Reconcile passes.** The most dangerous moment in any migration is the window between "we turned on the new store" and "we confirmed the new store is actually correct." During that window, research teams must have a reliable place to run operations. The answer is: the legacy systems keep running. They remain the authoritative read source for anything the research team depends on. The new canonical store is read-only from the business's perspective — no production traffic, no writes from the research tooling — until reconciliation (Lesson 7) confirms the numbers match. Only then do you flip the read source. Turning off the old store on faith, before reconciliation passes, is where big-bang migrations kill data.

---

## The workflow (copy this)

```
flowchart TD
    subgraph Sources["Source Systems (live, untouched after export)"]
        CRM["CRM Hub"]
        INC["Incentives / Payments"]
        BEH["Behavior / Profile"]
        SUR["Survey Tools"]
        CS["Customer Service"]
        VID["Video Rescreening"]
    end

    subgraph Pipeline["Replayable Pipeline"]
        STAGE["Stage\n(raw verbatim copy\nper source, timestamped)"]
        MAP["Map\n(normalize to canonical shape\nfield alignment, type coercion)"]
        ENC["Encrypt\n(tokenize/encrypt PII fields\nbefore canonical store)"]
        LOAD["Load\n(upsert to canonical store\nfrom encrypt-output checkpoint)"]
        QUAR["Quarantine\n(human / DPO disposition\nPENDING → MERGE / EXCLUDE / LEGAL_HOLD)"]
    end

    subgraph Legacy["Legacy Systems (parallel, authoritative)"]
        LEG["Legacy authoritative read\n(research teams use this\nuntil Reconcile passes)"]
    end

    RECON{"Reconcile\n(row counts, ledger diffs,\nspot checks pass?)"}

    CANONICAL["Canonical Store\n(new authoritative source)"]

    CRM & INC & BEH & SUR & CS & VID --> STAGE
    STAGE --> MAP
    MAP -- "record passes mapping" --> ENC
    MAP -- "toxic / unmappable record" --> QUAR
    ENC -- "record passes encryption" --> LOAD
    ENC -- "encryption failure" --> QUAR
    LOAD --> RECON
    LEG -.-> RECON
    RECON -- "PASS" --> CANONICAL
    RECON -- "FAIL" --> MAP

    MAP -.->|"re-run from staged raw\n(fix mapping bug, replay)"| STAGE
    ENC -.->|"re-run from map-output\n(fix encryption config, replay)"| MAP

    style QUAR fill:#fff3cd,stroke:#856404
    style CANONICAL fill:#d1e7dd,stroke:#0f5132
    style RECON fill:#cfe2ff,stroke:#084298
```

*The replayable pipeline: sources touch staging once; Map, Encrypt, and Load each checkpoint their output so any stage can be re-run without re-pulling sources. Quarantine holds records that cannot be auto-loaded pending human disposition. Legacy systems remain authoritative until Reconcile passes its checks.*

---

## Produce the artifact

Write a pipeline spec document (one to two pages, plain prose or a structured table) that covers all of the following:

1. **Stage** — where does staged raw land (schema name, bucket prefix, or database)? What is the retention policy for staged raw? What source-system credentials are used and how are they scoped (read-only)?
2. **Map** — where does map-output land? What is the checkpoint key (source + record ID + export timestamp)? What constitutes a mapping failure that routes to quarantine versus a mapping warning that logs but continues?
3. **Encrypt** — which fields are tokenized or encrypted? What key vault or tokenization service is called? What does an encryption failure route to?
4. **Load** — what is the upsert key on the canonical store? Is re-running Load idempotent (and how)? What audit log entry does each Load write?
5. **Quarantine** — what table or file holds quarantined records? What are the valid disposition values? Who is authorized to mark a disposition? What SLA applies before a `PENDING` record must be escalated?
6. **Re-run entry points** — if a mapping bug is discovered after Load has already run on some records, what is the exact sequence of steps to re-run from staged raw without double-loading records that already passed?
7. **Legacy cutover gate** — what specific reconciliation checks must pass before the legacy systems are demoted from authoritative? Who signs off?

---

## Pitfalls

**Running Map and Encrypt in the same step.** It feels efficient to normalize and encrypt in one pass. The cost is that a mapping bug now requires you to re-derive encryption inputs from scratch, and if your tokenization service is rate-limited or has a cost per call, you pay that cost again. Keep them separate stages with separate checkpoints.

**Staging raw with transformations applied.** Some engineers "clean up" data during staging because it "looks wrong." The moment you do this, staged raw is no longer the source record — it is your interpretation of it. If your interpretation is wrong, you have no ground truth to replay from. Stage verbatim. Clean in Map.

**Forgetting that staged raw contains PII.** Staged raw is a copy of the live source. It contains everything the source contains, including names, dates of birth, and guardian contacts for GEG panel participants. The staging area must be access-controlled with the same rigor as the production systems. Staging is not a scratchpad visible to the whole engineering team.

**Auto-loading quarantined records under time pressure.** The research team is waiting. The temptation is to bulk-approve the quarantine queue to finish the migration. This is the scenario the quarantine branch is designed to prevent. A record in quarantine is there because a human must make a judgment call about its provenance, consent chain, or identity match. Auto-approval under time pressure is exactly how a minor's data gets loaded into a profile the COPPA consent chain does not cover.

**Turning off the legacy system before Reconcile passes.** This is the most common final-mile mistake. The migration "looks done," the canonical store has a plausible row count, and someone decommissions the legacy system to save on licensing. If Reconcile then fails — say, 3% of rows have a silently wrong field value — you have no authoritative source to compare against and no clean way to reconstruct what the correct value should have been. Legacy stays up until Reconcile passes, in writing, from the person accountable for the data.

**Not having a re-run plan for Load.** If Load is not idempotent — if re-running it would insert duplicate rows — then every pipeline failure past the Map stage requires manual cleanup of the canonical store before you can safely re-run. Design Load as an upsert (insert-or-update on canonical UUID) from day one.

---

## Terms used

**Big-bang migration** — A single-pass ETL that reads sources, transforms, and writes to target in one operation with no intermediate checkpoints, making partial failure unrecoverable without manual intervention.

**Checkpoint** — A durable intermediate output (a table, a set of files, a message queue) that captures the result of one pipeline stage so that subsequent stages can re-read it without re-running earlier stages.

**Canonical store** — The single authoritative database that holds the post-migration unified record, serving as the new source of truth once reconciliation passes.

**Encrypt-output** — The checkpoint that holds records after field-level PII tokenization or encryption has been applied, before Load writes them to the canonical store.

**Field-level encryption / tokenization** — Encrypting or replacing specific columns (name, DOB, address) rather than the entire record, so the canonical store can store and query non-sensitive fields while PII remains opaque without the key.

**Map-output** — The checkpoint that holds records after normalization to canonical shape, before encryption is applied.

**Quarantine** — A holding area for records that cannot be cleanly mapped, encrypted, or loaded, requiring explicit human or DPO disposition before any further action.

**Replayable pipeline** — A migration pipeline where each stage reads from a durable checkpoint and writes to a new durable checkpoint, so any stage can be re-run in isolation after a fix without re-pulling sources or re-running prior stages.

**Staged raw** — A verbatim, untransformed copy of the source system's export, stored in the staging area as checkpoint zero of the pipeline.

**DPO** — Data Protection Officer; the person (or designated role) responsible for compliance decisions about personal data handling, including quarantine disposition.

---

## Going deeper

The expand/contract pattern from Lesson 3 and the replayable pipeline in this lesson solve different scopes of the same problem. Expand/contract handles a single table in a live database with zero downtime. The replayable pipeline handles a multi-system estate migration where you are consolidating six sources into one canonical store — a scope where live schema tricks are insufficient.

When the pipeline runs against systems that have webhooks or change-data-capture (CDC) streams, you can design staged raw to be append-only: the initial export lands, and then a CDC consumer continues appending deltas. Map runs on the delta stream continuously, and the canonical store stays current in near-real-time. This is the architecture that makes the "legacy stays authoritative" window very short — reconciliation can run continuously, and cutover happens when the delta between legacy and canonical drops below an acceptable threshold. For a panel the size of GEG, continuous CDC migration reduces the cutover window from "we run a big job on Sunday night and pray" to "we watch a dashboard and flip a flag when the delta counter hits zero."

PanelOps's human-approval gate maps naturally onto the quarantine disposition step. A quarantined record surfaces in the PanelOps review queue with the source record, the failure reason, and the available disposition options. The panel operations lead approves or escalates. The pipeline does not proceed for that record until the approval is recorded in the audit log. This is the same pattern as the "decline-before-execute" philosophy applied to data migration: no participant-facing or destructive record action proceeds without a human in the loop. The migration is not a background job that does whatever it wants to participant data — it is a supervised process where every ambiguous record waits for a person.

The reconciliation step (Lesson 7) is the formal proof that this pipeline produced a correct canonical store. What this lesson gives you is the precondition for reconciliation: a pipeline that is clean enough, checkpointed enough, and quarantine-disciplined enough that when reconciliation runs, any discrepancy can be traced back to a specific stage, a specific record, and a specific decision — not to a black box that transformed everything at once and left no record of what it did.
