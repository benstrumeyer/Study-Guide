# L02 — The Data Taxonomy — PII, PHI, Sensitive Categories & Data Mapping

> **The classification problem**: personal data is not a single category — it is a spectrum of sensitivity, and different parts of the spectrum attract different legal obligations, different security requirements, and different default assumptions.

**Tier:** Beginner · **Lesson handle:** A data map for one service — every field classified by sensitivity tier, retention period, access controls, and downstream destinations.

---

## Intuition

Imagine a schema review for a verified gamer panel. The database has these fields: `panelist_id` (UUID), `email`, `username`, `birth_year`, `country`, `platform_ids` (Steam, Xbox, PSN), `session_hours_weekly`, `genre_preferences`, `income_bracket_self_reported`, `health_condition_flag` (set when a panelist opted into a health-gaming study), `ip_address_last_login`, `inferred_age_bucket` (ML-derived from play patterns).

A junior engineer reviews this schema and flags `email` and `health_condition_flag` as sensitive. Everything else looks fine. A senior engineer with a working data taxonomy looks at the same schema and sees:
- `email`: direct PII, obvious.
- `health_condition_flag`: special-category health data, highest protection tier, requires explicit consent under GDPR.
- `income_bracket_self_reported`: sensitive personal information under CPRA.
- `birth_year` + `inferred_age_bucket`: could identify a minor; COPPA trigger to evaluate.
- `ip_address_last_login`: personal data under GDPR (directly identifiable in many cases).
- `platform_ids`: quasi-identifier — in combination with country and play patterns, highly re-identifying.
- `inferred_age_bucket`: ML-derived personal data that does not appear in the ROPA because nobody added it to the data map.
- `panelist_id` (UUID): pseudonymous, not anonymous — the lookup table exists, so it is still personal data.

The classification gap between those two reads is where violations live.

---

## What's Actually Happening

### The three-tier sensitivity model

**Tier 1: Non-personal data.** Genuinely aggregate or anonymized data with no re-identification risk. Truly anonymized data falls outside GDPR and most other privacy frameworks. The bar for anonymization is high: not just removing names, but ensuring no combination of remaining fields can re-identify an individual. Small-group aggregates often fail this test.

**Tier 2: Personal data / PII.** Any information that identifies or could identify a natural person, directly or in combination. The GDPR definition is broader than most US engineers expect: it includes names, email addresses, phone numbers, government IDs, location data, IP addresses, cookie identifiers, pseudonymous IDs (if you hold the lookup table), and any data that in combination with other data you hold could identify someone. Under NIST SP 800-122, PII is defined similarly for US federal systems.

**Tier 3: Special-category / sensitive data.** The highest protection tier. Under GDPR Article 9, special categories are: racial or ethnic origin, political opinions, religious or philosophical beliefs, trade-union membership, genetic data, biometric data used for identification, health data, sex life or sexual orientation. Under CPRA, the equivalent list is called "sensitive personal information" and adds financial account details, government IDs, precise geolocation, and contents of personal communications. PHI (HIPAA) overlaps significantly with health data but is a US-specific legal category covering health information held by covered entities and their business associates. Special-category data requires explicit consent (GDPR) or opt-in (CPRA) — the flexible lawful-basis options do not apply.

```mermaid
flowchart TD
    F[Field] --> Q1{"Genuinely anonymized,<br/>no re-identification risk?"}
    Q1 -->|Yes| T1[Tier 1: Non-personal data]
    Q1 -->|No| Q2{"Special category?<br/>(health, biometric, race,<br/>religion, sexual orientation,<br/>political opinion, genetic data)"}
    Q2 -->|Yes| T3[Tier 3: Special-category / sensitive data]
    Q2 -->|No| T2[Tier 2: Personal data / PII]
```
*The same field walks this path field-by-field — most schema reviews stop after the first question.*

### The re-identification problem

PII is not just the fields you labeled as identifiers. It is any field, or combination of fields, that can identify a person given the other data you hold. This is the quasi-identifier problem: `birth_year` + `zip_code` + `gender` can identify 87% of the US population, as Latanya Sweeney's research showed. A panelist ID that is consistent across records is a quasi-identifier if your platform logs, session records, and survey responses all use the same ID — the behavioral trail is itself identifying.

Inferred and derived data is personal data if it relates to an identifiable person. An ML model that infers political affiliation from browsing behavior, or health status from app-usage patterns, produces personal data — and potentially special-category personal data — even if none of the input features are themselves special-category. This is one of the most common data-map gaps: the ML pipeline is not inventoried because it does not write to the user table directly.

### What a data map actually is

A data map (also called a data inventory or Record of Processing Activities, ROPA, per GDPR Article 30) is a structured catalog of every personal data processing activity in your organization. For each activity it records:

- **What data**: the categories of personal data involved, classified by sensitivity tier.
- **Whose data**: the categories of data subjects (EU users, California residents, minors, employees).
- **Why**: the purposes of processing.
- **Legal basis**: the lawful basis (GDPR) or applicable framework right (CCPA, COPPA) for the processing.
- **Where it lives**: systems, databases, services, and regions.
- **How long**: the retention period and what triggers deletion.
- **Who can access it**: internal access controls and third-party recipients.
- **Cross-border flows**: transfers to non-adequate countries and the mechanism in place.

A data map is not a one-time deliverable. It is a living system. Every new feature or service that touches personal data should update the data map. In practice, this means the data-map update is part of the feature-completion checklist, not something that happens once a year during compliance season.

### PHI as a special case

For a panel company or research platform that handles health-related survey data, health-gaming studies, or medical research panels: if you operate under a Business Associate Agreement with a covered entity (a hospital, health insurer, or healthcare clearinghouse), HIPAA applies to the health data you hold on their behalf. HIPAA's security rule requires specific safeguards (access controls, audit logs, encryption, integrity controls) and its breach notification rule has its own 60-day clock. HIPAA de-identification has a specific legal definition — either the Safe Harbor method (remove all 18 identifiers) or the Expert Determination method (a qualified statistician certifies that re-identification risk is very small). HIPAA de-identification is stricter than GDPR anonymization and different from pseudonymization.

```mermaid
flowchart TD
    Q{"Do you operate under a<br/>Business Associate Agreement<br/>with a covered entity?"}
    Q -->|Yes| H[HIPAA applies to the<br/>health data held for them]
    Q -->|No| G[HIPAA does not apply,<br/>GDPR / CPRA rules may still]
```
*The BAA, not the data itself, is what pulls a panel company under HIPAA.*

---

## The Workflow

**Step 1: List all data stores.**
Every database table, every S3 bucket, every data warehouse dataset, every event stream, every cache, every backup. Include third-party tools that receive personal data (analytics, CRM, email delivery, ML training pipelines).

**Step 2: For each store, walk the fields.**
For each field or event property: does it directly identify a person? Could it identify a person in combination with other data you hold? Is it special-category / sensitive PI? Classify each field as: Tier 1 (non-personal), Tier 2 (personal/PII), or Tier 3 (special-category / sensitive).

**Step 3: Trace the flows.**
For each data store: where does data enter from? Where does it flow to? Draw the flow graph. Pay attention to: log aggregation pipelines, analytics warehouses, ML training pipelines, third-party SDKs, event webhooks, email delivery services.

**Step 4: Map retention periods.**
For each store: how long is data kept? Is this defined explicitly or indefinitely by default? Is there an automated deletion or anonymization process, or is deletion manual?

**Step 5: Map access controls.**
Who (roles, services, third parties) can read each data store? Is this enforced technically (IAM policy, row-level security) or by convention?

**Step 6: Identify gaps.**
Any store with: no retention period, no deletion process, no SCC for EU data going cross-border, no DPA for the third party that receives it, or Tier 3 data with no explicit consent record — flag it.

```mermaid
flowchart TD
    S1[1. List all data stores] --> S2[2. Walk the fields,<br/>classify by tier]
    S2 --> S3[3. Trace the flows]
    S3 --> S4[4. Map retention periods]
    S4 --> S5[5. Map access controls]
    S5 --> S6[6. Identify gaps]
```
*Each step depends on the output of the one before it — you can't trace flows before you know the stores exist.*

---

## Produce the Artifact

Build a data map for one service. Use this structure:

```markdown
## Data Map: [Service Name]
Last updated: [date] | Owner: [team or person]

### Data Stores

| Store | Type | Sensitivity tier | Retention | Deletion automated? | Region | Third-party? |
|---|---|---|---|---|---|---|
| users table | PostgreSQL | Tier 2 (email, name) + Tier 3 (health_flag) | Until account deletion | Partial | eu-west-1 | No |
| events table | PostgreSQL | Tier 2 (panelist_id, ip) | 90 days | No | eu-west-1 | No |
| session_logs | S3 | Tier 2 (panelist_id, timestamps) | 1 year | No | us-east-1 | No |
| [analytics vendor] | SaaS | Tier 2 (user_id, behavioral) | Vendor policy | N/A | US | Yes — DPA signed? |

### Data Flows
[Diagram or prose: data enters from X, is processed by Y, flows to Z]

### Special-Category / Sensitive PI
| Field | Store | Basis for processing | Explicit consent record? |
|---|---|---|---|
| health_condition_flag | users table | Explicit consent | Yes — consent_ledger.health_study_v2 |

### Gaps
- session_logs in us-east-1: EU participant data, no SCC in AWS contract — needs review
- events table: no automated deletion, retention is indefinite in practice
- [analytics vendor]: DPA not confirmed
```

---

## Pitfalls

**Pitfall 1: Treating pseudonymous IDs as non-personal data.**
A UUID panelist ID is pseudonymous, not anonymous. If you hold the lookup table (or can reconstruct it), the UUID is personal data. Store the lookup table separately with stricter access controls, but do not exclude pseudonymous IDs from your data map.

**Pitfall 2: Forgetting derived and inferred data.**
ML inference outputs, behavioral scores, segment assignments — these are personal data if they relate to identifiable individuals. They almost never appear in data maps built by reviewing production tables, because they are written to separate analytics or ML stores. Make the ML pipeline a first-class data-map entry.

**Pitfall 3: Treating the privacy policy as the data map.**
Privacy policies are user-facing descriptions of data practices. They are not a substitute for a technical data map. A privacy policy says "we may collect location data." A data map says "precise latitude/longitude is stored in the `location_events` table in eu-west-1, retained for 30 days, accessible to the analytics team and the ‘location-service’ microservice, and sent to [vendor] under SCC dated 2024-01-15."

**Pitfall 4: One-time data-map projects.**
A data map built once for a compliance audit and never updated is worse than useless — it creates false confidence while the reality drifts. The data map must be updated as the system evolves. The only reliable way to achieve this is to make updating the data map part of the process for shipping new data-touching features, not a periodic cleanup project.

**Pitfall 5: Ignoring backup and cold storage.**
Backups are data stores. If you delete a user from your primary database but the backup restores them six months later (or if the backup is simply never purged), the deletion is not complete. Your retention policy must address backup retention explicitly.

---

## Terms Used

- **PII**: Personally identifiable information. Any data that identifies or can identify a natural person, directly or in combination.
- **PHI**: Protected health information under HIPAA. Health data held by covered entities and business associates.
- **Special-category data**: The GDPR's highest-sensitivity tier: health, biometrics, race, religion, sexual orientation, political opinions, trade-union membership, genetic data.
- **Sensitive personal information (SPI)**: CPRA's equivalent of special-category data, with some additions.
- **Pseudonymization**: Replacing direct identifiers with tokens, while keeping the key separately. Data is still personal data.
- **Anonymization**: Irreversible transformation such that no individual can be re-identified. Data is no longer personal data. High bar.
- **ROPA**: Record of Processing Activities. The GDPR Article 30 requirement for a structured data map.
- **Quasi-identifier**: A field that, alone, does not identify someone, but in combination with other fields can.
- **Data map**: The technical catalog of all personal data held, classified, with flows and retention periods documented.

---

## Going Deeper

**Read:** GDPR Articles 4 (definitions), 9 (special categories), and 30 (records of processing). Article 4(1) gives the full GDPR definition of personal data.

**Read:** Latanya Sweeney's research on re-identification from quasi-identifiers — the empirical basis for why combination risk is real.

**Practice:** Take a production schema you own. Walk every field through the three-tier classification. Find at least one field you had not previously considered personal data. Trace it through the data flow.

**Bridge to L03 — GDPR Core:**
With a data map in hand and your data classified by tier, the next question is: what legal obligation governs each processing activity? For EU participant data, that is GDPR — which requires a lawful basis for every activity, grants data subjects a set of rights you must honor, and imposes principles (purpose limitation, data minimization, storage limitation) that constrain how you design the system. L03 translates those legal requirements into engineering obligations.
