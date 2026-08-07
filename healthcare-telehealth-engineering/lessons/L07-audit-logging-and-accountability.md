# Audit Logging and Accountability
> Recording who touched what PHI, when, in a log nobody can quietly edit — and actually reading it.

**Tier:** 7/10 - Intermediate | **Lesson handle:** `audit-logging-and-accountability`

> This lesson is education, not legal or compliance advice. It explains engineering concepts common in HIPAA-adjacent systems. For a specific determination about your system's obligations, work with qualified counsel and a compliance professional.

## Intuition

Picture a hospital records room from forty years ago. Every folder had a sign-out card stapled inside the front cover. Anyone who pulled the folder wrote their name, the date, and what they took it for. The card didn't stop anyone from reading a folder they shouldn't have — but it made the act visible. If a patient later asked "who has looked at my file," someone could answer. If a clerk started pulling their neighbor's chart out of curiosity, the pattern of sign-outs would eventually give them away.

Audit logging is that sign-out card, rebuilt for software. Every time your system reads, creates, modifies, or exports a record containing PHI, something needs to write down who did it, when, and what they touched. Access controls (the previous lesson) decide who is *allowed* to open the door. Audit logging is the separate, distinct discipline of recording who actually *walked through* it — including the people who were allowed to and shouldn't have looked anyway.

The two things engineers routinely conflate — and that this lesson keeps separate — are the **audit log** (an internal record of system access, built for security investigation and snooping detection) and the **accounting of disclosures** (a patient-facing record of certain external disclosures of their PHI, built to answer the patient's own "who has my data" question). They serve different audiences, retain different data, and satisfy different obligations. Confusing them is one of the more common design mistakes in this space.

## What's actually happening

**Why logging exists as its own safeguard.** Access control answers "can this user reach this record." Audit logging answers a harder, retrospective question: "given that thousands of authorized people *could* reach this record, who actually did, and was that appropriate." A hospital employee with legitimate role-based access to the EHR is still not supposed to look up a celebrity patient, an ex-partner, or a coworker out of curiosity. Access control cannot stop that — the lookup is technically permitted. Only a log, paired with someone reviewing it, can catch it after the fact. This is sometimes called detecting "snooping," and it is one of the most common real-world PHI privacy failures precisely because it routes around every preventive control you built.

**What belongs in an audit event.** At minimum, a useful PHI audit record captures: which authenticated identity performed the action (the unique user ID from the access-control lesson, not a shared account), what action was taken (view, create, update, delete, export, print), which record or patient was the subject, when it happened (a trustworthy timestamp), and from where (originating system, IP address, or device where feasible). Some teams add the business justification — a reason code entered at time of access, especially for break-glass emergency access — which turns the log from a bare fact trail into something a reviewer can actually evaluate without chasing down the person later.

**Tamper-evidence, not just storage.** A log an administrator can quietly edit or delete is worth very little as evidence of what happened, and it undermines its own purpose — if the person snooping also has database access, they can erase their own trail. "Tamper-evident" does not necessarily mean cryptographically exotic; it means the ordinary write paths of your application cannot alter or delete existing entries, and any change to the log is itself detectable. Common patterns: append-only storage or an append-only table with no UPDATE/DELETE grants for application roles, write-once log destinations, hash chaining between entries, or shipping logs to a separate system that the primary application's credentials cannot reach. The goal is that an investigator can trust the log even when investigating someone who had elevated access to the system the log describes.

**Logs that nobody reads are theater.** Collecting audit events satisfies exactly nothing on its own. The distinct, easy-to-skip requirement is *review* — someone, on some cadence, actually looking at access patterns for anomalies: a user accessing an unusual volume of records, accessing records for patients with no apparent relationship to their role, or accessing a record right after that patient made local news. This is why "audit logging" as an engineering deliverable is incomplete without a review process attached — a dashboard, a periodic report, or alerting rules that flag the patterns above. Building the pipe without anyone downstream is the single most common way logging programs fail in practice.

**Accounting of disclosures is a different obligation entirely.** Separately from the internal audit log, patients generally have a right to receive a list of certain disclosures of their PHI to outside parties — for example, disclosures made without their authorization for purposes other than treatment, payment, or routine healthcare operations, or disclosures required by law. This "accounting of disclosures" is patient-facing: it's an answer to the patient's question "who outside my care team has gotten my information and why." It typically does *not* need to include routine internal system access by your own workforce doing their jobs, and it typically does *not* need to include disclosures the patient already authorized. Because the two logs have different purposes, different audiences, and different content requirements, most systems keep them as genuinely separate data models rather than trying to derive one from the other after the fact — bolting an accounting-of-disclosures report onto raw access logs after launch is a common and painful retrofit.

**Where this connects to the wider system.** Audit logging is one of the technical safeguards under the Security Rule's umbrella (Lesson 3) and it is the enforcement mechanism that makes minimum-necessary (Lesson 2) and access control (Lesson 6) meaningful in practice — a policy nobody checks is a policy in name only. It also feeds directly into breach response (Lesson 9): when you need to determine what was accessed and by whom during an incident, the audit log is usually the only source of truth you have.

```mermaid
sequenceDiagram
    participant U as Clinician (user)
    participant App as Application
    participant DB as PHI datastore
    participant Log as Audit log store (append-only)
    participant Rev as Reviewer / security team

    U->>App: Request patient record
    App->>DB: Read PHI
    DB-->>App: Record data
    App->>Log: Write audit event (who, what, when, action)
    App-->>U: Return record
    Note over Log: Entries cannot be edited or deleted by app credentials
    Rev->>Log: Periodic review query (anomaly patterns)
    Log-->>Rev: Access history for analysis
```

**Every PHI read triggers a log write before the response ever reaches the user, and that log is reviewed on a separate path the app itself cannot alter.**

> **Common misconception:** "We have logging enabled, so we're covered." Enabling framework-level or infrastructure logging (a web server access log, a generic database query log) is not the same as PHI audit logging. Those logs usually lack the patient-record-level granularity ("who viewed *this* patient's chart"), can often be modified by the same administrators being audited, and nobody is asked to look at them for snooping patterns. Audit logging as a safeguard means purpose-built, tamper-evident, patient-record-level events that someone actually reviews — not "logs exist somewhere."

## The workflow (copy this)

1. **Identify every PHI access path.** Enumerate every place your application reads, writes, exports, prints, or transmits PHI — API endpoints, admin tools, background jobs, reporting/BI queries, support tooling. Anything that touches PHI is a candidate audit point.
2. **Define the event schema up front.** Fix the fields every audit event must carry: actor (unique user ID), action, subject (patient/record ID), timestamp, source/origin, and optionally a reason code. Do this before writing the logging code so every event path is consistent.
3. **Write audit events at the access layer, not scattered in business logic.** Centralize logging in the data-access layer or middleware so no code path can read PHI without triggering a log entry. Scattering log calls across feature code guarantees someone eventually forgets one.
4. **Make the log append-only by construction.** Use a datastore or table where the application's normal credentials cannot UPDATE or DELETE existing rows — a separate write-only role, a managed append-only log service, or a physically separate system.
5. **Separate the audit log from the accounting-of-disclosures record.** Design them as two data models from day one: the audit log captures all internal access for security review; the disclosure accounting captures the specific external, non-routine disclosures a patient is entitled to see. Don't plan to generate one from the other later.
6. **Build (or buy) a review mechanism, not just storage.** Decide who reviews access patterns, how often, and what counts as an anomaly worth investigating. Even a simple periodic report beats an unread firehose.
7. **Test that tampering is actually detected.** Attempt to edit or delete a log entry using your normal application/admin credentials during testing. If it succeeds, your log isn't tamper-evident yet.
8. **Confirm retention meets your obligations.** Audit logs and disclosure accountings both typically need to be retained for a period of years, not weeks — verify your log storage's retention and archival plan matches, and doesn't quietly rotate out old data.

## Produce the artifact

Write a one-page **Audit Logging Design Note** for a hypothetical feature (or a real one you're working on) that reads or writes PHI. Include:

1. **Event schema** — the exact fields your audit events will carry (actor, action, subject, timestamp, source, reason code if used).
2. **Access-path inventory** — a short list of every code path in this feature that touches PHI, and confirmation each one triggers a log write.
3. **Tamper-evidence mechanism** — one sentence naming the specific mechanism (append-only table with restricted grants, separate log system, hash chaining, etc.) and why the application's own credentials can't defeat it.
4. **Review plan** — who looks at this log, how often, and what pattern would make them investigate.
5. **Accounting-of-disclosures note** — one sentence stating whether this feature creates any disclosure that would need to appear in a patient's accounting of disclosures, separate from the audit log, and why or why not.

This is a design artifact, not a legal filing — the goal is to prove you can reason about the four moving pieces (event content, tamper-evidence, review, and the disclosure-accounting distinction) for a concrete feature.

## Pitfalls

- **Logging the access but not the subject.** An event that says "Dr. Smith viewed a patient record" without recording *which* patient is useless for detecting snooping. The subject/patient ID is not optional.
- **Shared or service accounts writing PHI events under one identity.** If ten support staff share a login, your log says "support" accessed the record, not who. This defeats the entire purpose — see Lesson 6 on unique user identification.
- **Letting admins edit the audit table.** If the same database role that runs your application (or a superuser admin) can UPDATE or DELETE audit rows, the log cannot be trusted during an investigation of that very admin.
- **Building the pipe, skipping the review.** Shipping logs to a SIEM or a table and calling it done. Without a person or an alerting rule actually looking for anomalous access patterns, snooping goes undetected regardless of how complete the log is.
- **Treating the audit log and the accounting of disclosures as the same artifact.** Trying to answer a patient's "who saw my records" request by dumping raw internal access logs (which include routine treatment access they didn't ask about and doesn't include the specific external disclosures they're entitled to) is both over-sharing internal detail and under-serving the actual right.
- **Logging PHI content into the log itself.** An audit event should identify *that* a record was accessed and roughly what action occurred — it generally should not embed the clinical content of that record as free text. A verbose log with PHI content in it is itself a new PHI store that needs its own safeguards, potentially undermining minimum-necessary.
- **No plan for log volume or retention.** High-traffic systems generate enormous audit volumes. Discovering during an actual incident that logs were rotated out after 30 days because nobody set retention policy is a bad day.
- **Forgetting export and print as access events.** Viewing on screen isn't the only access that matters — exports, downloads, print jobs, and API-to-third-party transfers are often the highest-risk actions and need to be logged at least as carefully as reads.

## Terms used

- **Audit log** — an internal, tamper-evident record of who accessed, created, modified, or deleted PHI in a system, and when, used for security review and investigation.
- **Snooping** — a workforce member using otherwise-authorized system access to view PHI outside any legitimate work reason (e.g., looking up a coworker's or celebrity's chart out of curiosity).
- **Tamper-evident** — a property of a log where any alteration or deletion of existing entries is either prevented or detectable, so the log can be trusted as evidence after the fact.
- **Append-only** — a storage pattern where new records can be added but existing records cannot be modified or removed through normal write paths.
- **Accounting of disclosures** — a patient-facing right to receive a list of certain disclosures of their PHI made to outside parties, distinct from and narrower than an internal audit log.
- **Break-glass access** — emergency access granted outside normal role restrictions (introduced in Lesson 6), which specifically depends on audit logging plus review to be trustworthy — the log is what makes "emergency override, reviewed after the fact" a legitimate control rather than a loophole.
- **Reason code** — an optional field captured at time of access recording the stated business justification, most valuable for break-glass or otherwise unusual access.
- **SIEM** — Security Information and Event Management; a class of tools commonly used to centralize, search, and alert on logs including audit logs, though it is a supporting tool, not a requirement.

## Going deeper

- Review how your current cloud provider or database offers native audit logging features (for example, database-level audit trails or managed append-only log storage) and whether they meet the tamper-evidence bar of "the application's own credentials cannot alter entries," rather than assuming a checkbox feature is sufficient.
- Look at how your organization currently distinguishes (or fails to distinguish) between general system logs and PHI-specific audit events — many teams discover on close inspection that what they call an "audit log" is really just a debug log that happens to sometimes mention a patient ID.
- If you work somewhere with an existing accounting-of-disclosures process, ask how it's actually generated today — manually, from a dedicated table, or (a common technical-debt pattern) by someone grepping through general logs when a request comes in. That gap is worth knowing about before you're the one asked to close it.

## Check yourself

1. What is the key difference in purpose between an internal audit log and a patient's accounting of disclosures?
2. Why can't access control alone catch a case of workforce snooping?
3. Name two concrete ways to make an audit log tamper-evident.
4. Why is "we have logging enabled" often not actually sufficient as a PHI audit control?
5. Why is embedding clinical content directly into audit log entries a mistake?

<details><summary>Answers</summary>

1. The audit log is an internal security record of all system access (who did what, when) used to detect misuse like snooping; the accounting of disclosures is a narrower, patient-facing record answering the patient's own question about certain external, non-routine disclosures of their PHI. They have different audiences, different content, and different obligations.
2. Access control only determines whether a user is *permitted* to reach a record — a workforce member with a legitimate role often has technical access to records they have no work reason to view. Only a reviewed audit trail can catch that the access happened and flag it as inappropriate after the fact.
3. Any two of: storing logs in an append-only table/service where application credentials lack UPDATE/DELETE grants; hash-chaining entries so alteration is detectable; shipping logs to a separate system the primary application can't reach; write-once storage.
4. Because generic infrastructure or framework logs usually lack patient-record-level granularity, can often be edited by the same administrators being audited, and — critically — nobody is tasked with actually reviewing them for anomalous access patterns. Logging without review doesn't catch snooping.
5. Because the log itself becomes a new store of PHI content that needs its own safeguards (encryption, access control, minimum-necessary), and it works against minimum-necessary by spreading clinical detail into a system (often broadly readable by security/IT staff) that doesn't need it to serve its purpose.

</details>

## TL;DR

- Audit logging records who accessed, created, modified, or deleted PHI, when, and how — it's the safeguard that catches misuse *after* access control has already let someone in.
- A useful audit event captures actor (unique user ID), action, subject/patient, timestamp, and source — not just "someone did something."
- Tamper-evidence matters: if the credentials that access PHI can also edit the log, the log can't be trusted to investigate those same credentials.
- Logging without review is theater — someone or something must actually look at access patterns for anomalies like snooping.
- The audit log and the accounting of disclosures are distinct obligations with different audiences and content — design them as separate data models, don't derive one from the other after launch.
- Break-glass emergency access depends on logging plus review to be a legitimate control rather than a loophole.
- Don't embed PHI clinical content directly in log entries — the log itself then becomes a new thing to protect.
- Plan retention and volume for audit data deliberately; don't let default log rotation quietly delete records you're expected to keep.
