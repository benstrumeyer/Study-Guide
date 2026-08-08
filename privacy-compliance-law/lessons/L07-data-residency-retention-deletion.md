# L07 — Data Residency, Cross-Border Transfer, Retention & Deletion

> **The geography and time problem**: data-protection law cares not just about what you do with data, but where it sits, where it moves, and how long you keep it — and all three have architectural implications that are cheaper to design in than to retrofit.

**Tier:** Intermediate · **Lesson handle:** A transfer-and-residency map plus a retention-and-deletion schedule for one product.

---

## Intuition

A research platform stores EU panelist data in an AWS PostgreSQL database in eu-west-1 (Ireland). The engineering team considers this GDPR-compliant. But:

- The application logging system (Datadog) is US-based and ingests log lines that include panelist IDs and IP addresses. Those log lines are EU personal data, and they are being transferred to the US every second.
- The analytics warehouse (Snowflake) is configured in us-east-1 by default. Query results containing EU participant data are being stored in the US.
- The ML training pipeline runs on a US-based GPU cluster and pulls from the EU database. Training data — personal data — is being transferred to the US every training run.
- S3 backups of the EU database are configured with cross-region replication to us-east-1 for disaster recovery.

```mermaid
flowchart TD
    DB["EU PostgreSQL<br/>(eu-west-1, Ireland)"]
    DB -->|"log lines w/ panelist IDs, IPs"| DD["Datadog<br/>(US)"]
    DB -->|"query results w/ participant data"| SF["Snowflake<br/>(us-east-1)"]
    DB -->|"training data, every run"| ML["GPU training cluster<br/>(US)"]
    DB -->|"cross-region replication"| S3["S3 backups<br/>(us-east-1)"]

    style DB fill:#e8f4ea,stroke:#2e7d32
    style DD fill:#fdeaea,stroke:#c62828
    style SF fill:#fdeaea,stroke:#c62828
    style ML fill:#fdeaea,stroke:#c62828
    style S3 fill:#fdeaea,stroke:#c62828
```
*One database with an EU region setting, four invisible transfers to the US — none of them covered by an SCC.*

Four data flows, each involving transfer of EU personal data to the US, none visible from looking at the production database's AWS region setting. None had an SCC in the contract. The data map said "stored in EU." The reality was not.

---

## What's Actually Happening

### Cross-border transfer restrictions

GDPR Chapter V restricts transfers of EU personal data to countries outside the EU/EEA unless:

1. **Adequacy decision**: the destination country has been deemed adequate by the European Commission. As of 2025: UK (Data Bridge), Japan, South Korea, Canada (partial), Argentina, Israel, and others. The US has the EU-US Data Privacy Framework (DPF), but only for certified US organizations — and the framework has been politically contested (Privacy Shield was struck down in 2020; DPF was challenged and is under ongoing review).

2. **Standard Contractual Clauses (SCCs)**: the 2021 SCCs approved by the European Commission, incorporated verbatim into the contract with the receiving entity. SCCs require a Transfer Impact Assessment (TIA) to assess whether the destination country's law undermines the SCCs' protections. The TIA must be documented.

3. **Binding Corporate Rules (BCRs)**: for intra-group transfers within a multinational company. Expensive to establish; approved by a lead DPA.

4. **Other derogations (Article 49)**: explicit consent (for occasional transfers), performance of a contract, vital interests, public register. Article 49 derogations are narrow and not intended for systematic commercial transfers.

```mermaid
flowchart TD
    Q1{"Is the destination<br/>country adequate?"}
    Q1 -->|Yes| OK["No additional mechanism needed"]
    Q1 -->|No| Q2{"Intra-group transfer<br/>within one company?"}
    Q2 -->|Yes| BCR["Binding Corporate Rules<br/>(expensive, lead-DPA approved)"]
    Q2 -->|No| Q3{"Occasional transfer,<br/>consent/contract basis?"}
    Q3 -->|Yes| A49["Article 49 derogation<br/>(narrow, not for systematic transfers)"]
    Q3 -->|No| SCC["Standard Contractual Clauses<br/>+ Transfer Impact Assessment"]
```
*For most commercial vendor relationships, this decision tree ends at SCCs.*

For most commercial products, the mechanism is SCCs in the vendor contract. The practical checklist:
- Every vendor that receives EU personal data and is based in a non-adequate country must have SCCs in the contract.
- Log aggregation (Datadog, Splunk), analytics (Snowflake, BigQuery in US regions), ML platforms (AWS SageMaker in US regions), email delivery (SendGrid, Mailchimp) — all need SCCs if they receive EU personal data.

### What "transfer" means technically

A transfer occurs when personal data is accessed, processed, or stored by an entity in a non-adequate third country. This includes:
- An API call from an EU system to a US system that sends EU personal data in the payload.
- A logging system that ingests lines containing EU personal data and stores them in a US region.
- A remote engineering team member in the US accessing the EU production database.
- A backup copy stored in a US region.
- An ML training job that pulls EU data to a US compute cluster, even if the trained model is returned to the EU.

Remote access by employees is a transfer. This was clarified in post-Schrems-II guidance. If your US-based engineering team has direct database access to the EU database, that access is a transfer. Mitigations: pseudonymize the data before US engineers can query it, or ensure SCCs are in place between the EU entity and the US entity (including intra-company).

### Data residency vs. transfer restrictions

Residency requirements say data must be *stored* in a specific geography. Transfer restrictions govern *movement*. They are related but distinct.

Hard residency requirements (separate from GDPR):
- **Russia's Federal Law 242-FZ**: Russian citizens' personal data must be stored in Russia.
- **China's PIPL**: personal data of Chinese citizens must be stored in China unless a security assessment or standard contract is used for cross-border transfer.
- **India's DPDPA (2023)**: restrictions on cross-border data flows, with government able to block transfers to specific countries.
- **Healthcare in Germany**: patient data must be stored in Germany (for certain use cases).
- **Financial sector**: various jurisdictions require financial data to be stored locally.

For a global panel company: if you want to operate in Russia, China, or India, you need a localized data store for those participants, separate from the global infrastructure.

Engineering: "stored in region X" means the primary database, the write-ahead log, in-region replicas, backups, and any processing that stores output. It does not necessarily mean the application servers must be in the region — but any data that leaves the region for processing must return and not be retained outside.

### Retention: how long is too long

GDPR's storage limitation principle (Article 5(1)(e)) requires data to be kept "no longer than is necessary" for the stated purpose. This is not self-implementing. You must:

1. **Define a retention period for each data category** at design time. Not "until no longer needed" — a specific period: "panelist profile: duration of active account plus 1 year post-deletion request," "survey responses: 3 years for research validity," "event logs: 90 days," "IP addresses: 30 days."

2. **Implement automated enforcement.** Manual deletion is not reliable. Retention must be enforced by automated jobs: a nightly job that deletes rows older than the retention period, an anonymization job that strips identifiers from old records while retaining the aggregate data, a lifecycle policy on S3 buckets.

3. **Handle legal-hold overrides.** Certain data must be retained for legal compliance even after the privacy retention period: tax records (typically 7 years in the UK, varies by jurisdiction), legal dispute holds, fraud investigation records. The system must be able to place a legal hold on specific data that overrides the automated deletion.

4. **Address backups explicitly.** Backups are the most common retention gap. If you delete a user from the primary database but the backup from 30 days ago still contains them, and you restore the backup for DR, the deleted user reappears. Options: (a) maintain a deletion log and replay it after any backup restore, (b) set backup retention periods shorter than the primary retention periods, (c) use backup encryption and key deletion (crypto-shredding) to make old backups unintelligible.

```mermaid
sequenceDiagram
    participant U as User
    participant P as Primary DB
    participant B as Backup (30 days old)
    participant O as Ops team

    U->>P: Deletion request, user erased
    Note over B: Backup from before the request<br/>still contains the user
    O->>B: Restore backup for disaster recovery
    B->>P: Restore overwrites primary
    Note over P: Deleted user reappears
```
*Without a deletion log to replay, or shorter backup retention, a DR restore silently undoes the erasure.*

### Deletion: what "complete" actually means

When a data subject exercises the right to erasure, deletion must be complete. The complete deletion map for a typical SaaS product:

| Data store | How to delete |
|---|---|
| Primary database | Hard delete or pseudonymize row |
| Database replicas | Replication propagates the delete |
| Read cache (Redis) | Flush affected keys; TTL may be sufficient |
| Event log / time-series DB | Delete events by user ID; validate |
| Analytics warehouse | Delete user rows; re-aggregate if needed |
| ML training dataset | Remove user from training data; note: trained models may retain information about the user |
| Search index (Elasticsearch) | Delete indexed documents |
| Object storage (S3, GCS) | Delete user-keyed objects; update lifecycle policies |
| Backup tapes / cold storage | Crypto-shredding, deletion log, or expiry |
| Third-party processors | Request deletion from each; get written confirmation |
| Email delivery logs | Delete or anonymize user identifiers |
| Support ticket system | Anonymize tickets mentioning the user |

Crypto-shredding: encrypt data with a per-user key, then delete the key. The ciphertext is retained but is unintelligible. Useful for backups where byte-level deletion is impractical. Must be documented and the key-deletion must be verifiable.

### The model-training problem

If a user's data was included in ML model training, deleting the user from the training set does not automatically remove their influence from the trained model. In practice, for most models the individual influence is negligible and not recoverable. GDPR regulators have generally accepted that a trained model does not need to be retrained when a user is deleted, if:
- The training data is deleted,
- The model was trained on a large and diverse dataset (individual influence is minimal),
- The model is not used to generate outputs specific to the individual.

This is an evolving area. If your model can be queried in a way that reveals individual training data (membership inference attacks), you have a residual privacy problem regardless of source data deletion.

---

## The Workflow

**Step 1: Map all cross-border data flows.**
For every data flow that sends EU personal data outside the EU/EEA: identify the destination country, check whether it is adequate, check whether SCCs are in the vendor contract, and check whether a TIA has been done. Document gaps.

**Step 2: Audit logging and analytics destinations.**
Log aggregation and analytics are the most common sources of undocumented cross-border transfers. Check: where do your logs go? Which region is your analytics warehouse in? What does your error-reporting service (Sentry, Rollbar) store and where?

**Step 3: Define retention periods per data category.**
For each data store in your data map, define the retention period. Implement automated enforcement. Test it.

**Step 4: Build the deletion checklist.**
For each data store in your data map, document how to delete a user's data. Test the full deletion path end-to-end. Build a DSAR/deletion orchestration service that runs all steps and confirms completion.

**Step 5: Address backup retention.**
Document backup retention periods. Implement either: a deletion log replayed post-restore, shorter backup retention than primary retention, or crypto-shredding for data that must be retained in backups.

---

## Produce the Artifact

**Part A: Transfer and residency map**

```markdown
## Cross-Border Transfer Map: [Product]

| Data flow | Destination country | Adequate? | Mechanism in place | TIA done? | Gap? |
|---|---|---|---|---|---|
| Primary DB | Ireland (EU) | N/A (EU) | N/A | N/A | No |
| Datadog logs | US | No (DPF — check certification) | SCC in Datadog DPA | Pending | Partially |
| Snowflake warehouse | US | No | SCC in Snowflake contract | No | YES |
| ML training (SageMaker) | US | No | No mechanism | No | YES — High |
| S3 cross-region backup | US (us-east-1) | No | No | No | YES |
```

**Part B: Retention and deletion schedule**

```markdown
## Retention Schedule: [Product]

| Data category | Store | Retention period | Deletion method | Automated? | Legal-hold override? |
|---|---|---|---|---|---|
| Panelist profile | users table | Account life + 1 yr | Hard delete | No — needed | Tax records retained |
| Survey responses | responses table | 3 years | Anonymize (remove user_id) | No | Research hold possible |
| Event logs | events table | 90 days | Delete rows by created_at | Partial (cron job) | No |
| IP addresses | event logs | 30 days | Null out ip field | No | No |
| Backups | S3 | 30 days | S3 lifecycle expiry | Yes | No |
```

---

## Pitfalls

**Pitfall 1: Checking the database region but not the logging pipeline.**
The database is in Ireland. The logs that contain panelist IDs are in Datadog US. The logs are a transfer. Check where every system that touches personal data sends its output.

**Pitfall 2: Relying on the vendor's Privacy Shield certification (now obsolete).**
Privacy Shield was invalidated by the Schrems II decision in 2020. If your contracts reference Privacy Shield as the transfer mechanism, they are void. The replacement is the EU-US Data Privacy Framework (DPF), but it requires re-certification and is subject to ongoing legal challenge. SCCs remain the most durable mechanism.

**Pitfall 3: Assuming "we delete the user" means deletion is complete.**
Deleting from the users table while leaving data in event logs, analytics, ML feature stores, backups, and third-party systems is not deletion. Test your deletion end-to-end.

**Pitfall 4: Undefined retention periods.**
"We'll delete it when we no longer need it" is not a retention policy. Regulators and auditors want a defined period. "Indefinite" is not compliant with storage limitation. Define a period for every data category, even if the period is long.

**Pitfall 5: Not testing the deletion flow.**
A deletion flow that was built once and never tested will fail when you need it. Backup restoration, schema changes, and new data stores will break deletion paths over time. Include deletion-flow tests in your compliance test suite.

---

## Terms Used

- **SCCs (Standard Contractual Clauses)**: The EC-approved contractual mechanism for transferring EU personal data to non-adequate third countries.
- **TIA (Transfer Impact Assessment)**: The analysis of whether the destination country's law undermines the SCCs' protections, required post-Schrems-II.
- **Adequacy decision**: EC finding that a non-EU country provides equivalent protection. Transfers to adequate countries need no additional mechanism.
- **Data residency**: The requirement to store data in a specific geographic location.
- **Storage limitation**: GDPR principle requiring data to be kept no longer than necessary for its stated purpose.
- **Crypto-shredding**: Encrypting data with a per-user key, then deleting the key, making the data unintelligible. Used for deletion from backups.
- **Deletion log**: A record of all deletion events that can be replayed after a backup restore to re-delete data that was deleted from the primary store.
- **Legal hold**: An override of the standard retention policy to preserve data relevant to litigation or regulatory investigation.

---

## Going Deeper

**Read:** GDPR Chapter V (Articles 44–49) on international transfers. The EDPB recommendations 01/2020 on measures supplementing transfer tools (the TIA guidance).

**Read:** The 2021 SCCs themselves — they are structured as a modular document with four different sets of clauses for different transfer scenarios (C2C, C2P, P2P, P2C).

**Practice:** Run the cross-border transfer map for one product. Find at least one undocumented transfer (logging pipeline, analytics warehouse, ML infrastructure). Assess whether an SCC is in the vendor contract.

**Bridge to L08 — DPAs, Sub-Processors & Vendor Obligations:**
Every cross-border transfer and every vendor that receives personal data needs a contract. L08 covers what that contract (the DPA) must contain, how to manage the sub-processor chain, and how to build vendor onboarding that makes compliance the default rather than the exception.
