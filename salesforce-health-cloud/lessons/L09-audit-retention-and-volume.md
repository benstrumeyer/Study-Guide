# Audit, Retention, and Operating a Clinical Org at Volume

> BAA as precondition, Shield encryption, Event Monitoring, and Field Audit Trail with FieldHistoryArchive and HistoryRetentionPolicy.

**Tier:** Advanced
**Lesson handle:** salesforce-health-cloud/L09-audit-retention-and-volume

## Intuition

Think about what a hospital does with a paper chart. The chart itself is locked in a records room — that's encryption at rest. Who's allowed to pull the chart is a badge policy — that's field-level access control. Every time someone actually opens the chart, a sign-out sheet gets a new line — that's audit logging. And the hospital doesn't keep every sign-out sheet forever in the front office; after a while, old sign-out sheets get boxed up and moved to an off-site archive, still retrievable if a lawyer asks, but no longer sitting on the desk — that's retention.

Health Cloud's compliance story is exactly this stack, built out of platform pieces that already exist for every Salesforce org, not health-specific magic. The mistake engineers make is treating "we signed a BAA" as the finish line. A BAA is the permission slip that lets PHI walk in the door. It says nothing about whether the room behind the door is locked, whether someone's watching who goes in, or whether there's a record of who touched what. Those are three separate systems you have to actually configure: Shield Platform Encryption for the lock, Event Monitoring for the watcher, and Field Audit Trail for the sign-out sheet. This lesson is about those three systems, and about the one piece — Field Audit Trail's archival behavior — that engineers reliably under-plan, because the sign-out sheet doesn't stay on the desk forever, and if you build a "what changed" screen assuming it does, that screen quietly breaks the day the data ages out.

## What's actually happening

**HIPAA is shared responsibility, not a checkbox.** Salesforce will sign a Business Associate Agreement (BAA) covering Health Cloud, and that BAA has to be in place *before* PHI enters the org — it's a precondition, not a formality you can backfill. But the BAA only establishes that Salesforce, as a vendor, accepts its share of HIPAA obligations for the platform capabilities it's attesting to. It does not mean the org is compliant the moment the BAA is signed. Whether the org is actually compliant depends on how you configure sharing, encryption, field-level security, audit logging, and retention on top of that platform — the obligations themselves (what HIPAA actually requires, the Security Rule's specific safeguards, breach notification timelines) belong to `healthcare-telehealth-engineering`, not here. What belongs here is the mapping: for each obligation category, which platform control you actually turn on to satisfy it, and where the gaps are if you don't.

**Encryption at rest is a baseline you get, not a feature you configure per field.** The underlying database is encrypted at rest as part of the platform. That's table stakes and it's not selective — it doesn't let you say "encrypt this diagnosis field but not that demographic field." If you need field-level encryption of *specific* PHI fields — the kind of granular control where a diagnosis code or a clinical note field is encrypted independently and only decrypted for authorized access — that requires **Shield Platform Encryption**, a separate licensed add-on. And Shield encryption is not free of tradeoffs: encrypted fields have real constraints on filtering, sorting, and search. You cannot treat an encrypted field the way you treat a plain one in a report filter or a SOQL `WHERE` clause the same way, and list views, some search features, and certain automation patterns behave differently against encrypted data. The lesson here isn't "always encrypt everything" — it's that encryption is a design decision with query-shape consequences, made per field, and it has to be made deliberately for the specific fields that actually carry PHI, not applied as an afterthought once the object model is built.

**Event Monitoring answers "who did what, from where, when."** This is the watcher at the door. It's the platform capability that gives you visibility into user activity — logins, record views, report exports, API calls — the access-pattern side of compliance. If an auditor or a security incident asks "did anyone outside the care team look at this patient's record, and from what location," Event Monitoring is the system built to answer that. It's a different concern from Field Audit Trail: Event Monitoring is about *access*, Field Audit Trail is about *change*. A clinical org needs both, because "who looked" and "what got edited" are different questions with different answers.

**Field Audit Trail is the piece that gets under-planned, and here's the actual lifecycle.** Plain Field History Tracking — the non-Shield baseline every org has some version of — tracks a limited number of fields per object and keeps that history for a limited time before it's just gone. Field Audit Trail, a Shield add-on, raises the ceiling to **up to 200 tracked fields per object** and, critically, changes what happens to old history: instead of disappearing, it's **archived into a big object called `FieldHistoryArchive`**.

That archival behavior is governed per object by a **`HistoryRetentionPolicy`**, and the defaults matter a lot if you don't override them: history is archived out of the standard History related list after **18 months in production** and after just **1 month in sandbox**, and once archived, that data is retained for **10 years** by default — though the retention window is configurable anywhere from **0 to 10 years per object**. The part that trips people up: once a change record is copied into `FieldHistoryArchive`, **it's removed from the object's History related list**. It isn't deleted — it's still queryable, it's still there for compliance purposes — but it is no longer sitting in the place your Lightning page layout shows by default. If you built a "what changed on this record" panel that just renders the standard History related list, that panel silently goes blind on anything older than the retention policy's cutoff, and nobody notices until an auditor or a clinician asks about a change from two years ago and the UI shows nothing.

This is why any "what changed" experience in a clinical org has to be built with the archive in mind from day one — not bolted on later when someone discovers the related list has a horizon.

**What this lesson will not do is invent numbers that weren't verified.** There is no confirmed platform limit on total records per object, no confirmed detail on how big objects behave under heavy query load, no confirmed word on whether skinny tables apply to any of this, and no confirmed throughput figures for Data 360 ingestion into a clinical org. Where a source didn't give a number, this lesson says so instead of guessing, because a made-up ceiling is worse than no ceiling — it gives you false confidence in a capacity plan that was never actually verified.

### Obligation-to-control mapping, with the gaps named

```mermaid
flowchart TD
    O1["Obligation:<br/>PHI may enter the org at all"] --> C1["Control: signed BAA<br/>(precondition, not proof of compliance)"]
    O2["Obligation:<br/>Data at rest is protected"] --> C2["Control: platform encryption at rest<br/>(baseline, all data)"]
    O3["Obligation:<br/>Specific PHI fields need<br/>stronger, selective protection"] --> C3["Control: Shield Platform Encryption<br/>(per-field, licensed add-on)"]
    O4["Obligation:<br/>Know who accessed what,<br/>from where, when"] --> C4["Control: Event Monitoring"]
    O5["Obligation:<br/>Know what changed on a record,<br/>and when"] --> C5["Control: Field History Tracking<br/>(baseline) or Field Audit Trail<br/>(Shield, up to 200 fields/object)"]
    O6["Obligation:<br/>Old change history stays<br/>retrievable, not just present"] --> C6["Control: HistoryRetentionPolicy<br/>archiving into FieldHistoryArchive"]

    C3 -. "gap:<br/>filtering/sorting/search<br/>constraints on encrypted fields<br/>not automatically solved" .-> G1["Design tradeoff,<br/>not a checkbox"]
    C1 -. "gap:<br/>BAA does not make<br/>the org compliant" .-> G2["Sharing, FLS, encryption,<br/>audit, retention still<br/>have to be configured"]
    C5 -. "gap:<br/>archived rows leave the<br/>standard History related list" .-> G3["'What changed' UI must<br/>query the archive too"]

    style G1 fill:#4a1a1a,stroke:#c0392b
    style G2 fill:#4a1a1a,stroke:#c0392b
    style G3 fill:#4a1a1a,stroke:#c0392b
```

The three red boxes are the ones worth staring at. Each one is a place where an engineer who stops at "we have the control" is still exposed. A BAA without configured sharing and FLS is a permission slip nobody used. Shield encryption without a plan for its filter/sort/search constraints is a feature nobody can query. Field Audit Trail without an archive-aware UI is history that technically exists but that nobody can see.

### The lifecycle of a single tracked field change

```mermaid
stateDiagram-v2
    [*] --> FieldChanged: User edits a tracked field
    FieldChanged --> HistoryRelatedList: Change recorded on<br/>the object's History<br/>related list

    HistoryRelatedList --> HistoryRelatedList: Stays visible here<br/>(production: up to 18 months,<br/>sandbox: up to 1 month,<br/>per HistoryRetentionPolicy)

    HistoryRelatedList --> FieldHistoryArchive: Archival job copies<br/>the record into the<br/>FieldHistoryArchive big object

    FieldHistoryArchive --> [*]: Removed from the<br/>History related list<br/>once copied

    FieldHistoryArchive --> FieldHistoryArchive: Retained per policy<br/>(default 10 years,<br/>configurable 0-10 years<br/>per object)

    FieldHistoryArchive --> Purged: Retention window elapses
    Purged --> [*]
```

Notice the branch point: the moment a change record is copied into `FieldHistoryArchive`, it disappears from the related list your page layout renders by default. That's not a bug — it's the archive doing its job — but it means the related list was never a complete picture of "everything that ever changed," only a recent window of it. Anything that needs the full picture has to go looking in both places.

### How HistoryRetentionPolicy governs the archive, per object

```mermaid
erDiagram
    HistoryRetentionPolicy ||--o{ FieldHistoryArchive : "governs archival for"
    HistoryRetentionPolicy {
        string ObjectName "which object this policy applies to"
        int ArchiveAfterMonths "default 18 in production, 1 in sandbox"
        int RetainArchivedDataYears "default 10, configurable 0-10 per object"
    }
    FieldHistoryArchive {
        string ObjectName "which object the change belongs to"
        string FieldName "which tracked field changed"
        string OldValue
        string NewValue
        datetime ChangedDate
    }
    TrackedObject ||--o{ FieldHistoryArchive : "history archived from"
    TrackedObject {
        string ObjectName "up to 200 tracked fields with Field Audit Trail"
    }
```

The relationship worth internalizing: `HistoryRetentionPolicy` isn't one global setting, it's **per object**. A `ClinicalEncounter` object and a `CareProgramEnrollee` object can have different archival timing and different retention windows. That means a "what changed" experience that spans multiple objects can't assume one uniform archive horizon — it has to check the policy for each object it's showing history from.

## The workflow (copy this)

This is the sequence for standing up the audit-and-retention layer on a clinical org, in the order the pieces actually depend on each other.

1. **Confirm the BAA is signed and covers the systems you intend to put PHI into.** Do this before any PHI-bearing record is created, not after. Treat it as a hard gate on go-live, not a paperwork item running in parallel with development.
2. **Inventory which fields actually carry PHI.** Not "which objects" — which *fields*. A `ClinicalEncounter` record might have a dozen fields and only three are PHI in the sense that matters for encryption decisions.
3. **Decide, field by field, whether platform-baseline encryption at rest is sufficient or whether the field needs Shield Platform Encryption.** For each field you put behind Shield encryption, check how your org actually queries that field today — reports, list views, SOQL filters, search — because Shield's filtering/sorting/search constraints will change how those have to work.
4. **Turn on Event Monitoring and decide who's actually watching it.** Logging access without a defined review cadence or alerting is audit theater — the data exists but nobody's looking at it until after an incident, when it's forensics instead of prevention.
5. **Decide which fields need Field Audit Trail versus plain Field History Tracking.** You have up to 200 tracked fields per object with Field Audit Trail — that's generous, but it's not infinite, so this is a real prioritization decision, not "just track everything."
6. **Set the `HistoryRetentionPolicy` per object deliberately**, don't leave every object on the default. The default (archive after 18 months production / 1 month sandbox, retain 10 years) is a reasonable starting point, but a clinical org may have regulatory or contractual retention requirements that push some objects longer or shorter within the 0–10 year configurable window.
7. **Build any "what changed" UI against both the History related list and the `FieldHistoryArchive` big object**, not just the related list. If a clinician or auditor needs to see a full change history for a record, and that record is older than the archival window, a UI that only queries the related list will show an incomplete — and silently incomplete — picture.
8. **Document the obligation-to-control mapping for your specific org**, the way the flowchart above sketches it generically. Where you have a gap — a control that exists but isn't fully configured, a field that should be encrypted but isn't yet — write it down as a known gap, not as a silent assumption someone will eventually trip over.

## Produce the artifact

Write a short internal reference doc — this is the artifact a real team would actually keep — with three sections:

**Section 1: PHI field inventory.** A table: object name, field name, is it PHI, is it Shield-encrypted, is it Field-Audit-Trail tracked. This is the thing an auditor will ask for, and it's also the thing that keeps a growing data model honest as new objects and fields get added.

**Section 2: Retention policy per object.** A table: object name, archive-after window, retention-years setting, and a one-line reason if it deviates from the 18-month/10-year defaults. This is what makes "why does this object retain history for 7 years instead of 10" answerable in thirty seconds instead of an archaeology project.

**Section 3: Known gaps.** An honest list of every place the obligation-to-control mapping isn't fully closed yet — a field that's PHI but not yet Shield-encrypted, an object with Field Audit Trail on but no one reviewing the Event Monitoring data tied to it, a "what changed" screen that still only reads the related list. This section is the point of the exercise. A compliance posture that pretends to have no gaps is less trustworthy than one that names them plainly, because named gaps get fixed and hidden ones get discovered during an incident.

## Pitfalls

- **Treating the signed BAA as proof of compliance.** It's a precondition that lets PHI enter the org legally. Whether the org's actual configuration — sharing, field-level security, encryption, audit, retention — is compliant is a completely separate and ongoing question.
- **Assuming database encryption at rest covers your field-level encryption needs.** It covers the database, uniformly. If you need a specific diagnosis or note field encrypted with its own access controls, that's Shield Platform Encryption, a distinct add-on with distinct constraints.
- **Turning on Shield Platform Encryption on a field without checking what already filters, sorts, or searches on it.** Reports, list views, and some automation can behave differently against encrypted fields. Discovering this after a report silently stops working is a bad way to find out.
- **Building a "what changed" panel that only reads the standard History related list.** The related list has a horizon — production defaults to 18 months — after which the data has moved to `FieldHistoryArchive` and the panel goes quietly, invisibly incomplete.
- **Assuming the default `HistoryRetentionPolicy` is right for every object without checking.** It's a sensible default, not a regulatory requirement. Some objects in a clinical org may need longer or shorter retention for reasons specific to that object's role.
- **Confusing Event Monitoring with Field Audit Trail.** One tells you who accessed a record; the other tells you what changed on it. A clinical org needs both, and they answer different questions in an incident review.
- **Quoting a specific record-count ceiling, a big-object query characteristic, or a Data 360 throughput number as if it were confirmed.** None of these were verified for this guide. If a capacity question comes up, say plainly that the number isn't confirmed rather than estimating one that sounds plausible.
- **Treating "we have Field Audit Trail turned on" as equivalent to "we have an audit trail."** Turning it on without deciding which fields matter, without setting retention policy deliberately, and without building UI that actually surfaces the archive, gets you a feature that's technically active and practically useless during an actual audit.

## Terms used

- **BAA (Business Associate Agreement):** the contract Salesforce signs that accepts its share of HIPAA obligations for a covered product; a precondition for PHI entering the org, not proof the org is compliant.
- **Shield Platform Encryption:** a licensed Salesforce add-on providing field-level encryption of specific fields, distinct from platform-baseline encryption at rest, with constraints on filtering, sorting, and search of encrypted fields.
- **Event Monitoring:** platform capability that logs user activity — logins, record views, exports, API calls — answering who accessed what, from where, and when.
- **Field History Tracking:** the non-Shield baseline capability for tracking changes to a limited number of fields per object, without the extended retention or archival behavior of Field Audit Trail.
- **Field Audit Trail:** a Shield add-on that extends field history tracking to up to 200 fields per object and archives aged-out history into `FieldHistoryArchive` under a configurable `HistoryRetentionPolicy`.
- **`FieldHistoryArchive`:** the big object that Field Audit Trail archives field-change history into once it ages out of the standard History related list.
- **`HistoryRetentionPolicy`:** the per-object configuration governing when field history is archived out of the related list (default 18 months production, 1 month sandbox) and how long archived data is retained (default 10 years, configurable 0–10 years).
- **Big object:** a Salesforce data storage type built for very large volumes of data, used here as the storage layer for `FieldHistoryArchive`. (No specific capacity or query-performance figures for big objects are confirmed in this guide.)

## Going deeper

- The regulatory content behind "HIPAA" — what the Security Rule actually requires, breach notification obligations, the required-versus-addressable safeguard distinction — belongs to `healthcare-telehealth-engineering`, not to this platform-focused lesson. Go there for the compliance obligations themselves.
- Shield Platform Encryption's behavior and general platform security posture, including the broader Apex user-mode-by-default change relevant to any code reading PHI, is covered in `salesforce-platform-development`.
- For how consent and care-team-based sharing shape who can even see a record in the first place — the access-control layer this audit-and-retention layer sits on top of — see [L08 Consent, PHI, and How the Sharing Model Expresses Care Relationships](./L08-consent-phi-and-sharing.md).
- For the broader question of when Health Cloud's audit and retention machinery is worth adopting versus building the same guarantees on core objects, see [L10 Health Cloud or Core Objects: Making the Call and Owning It](./L10-health-cloud-or-core-objects.md).
