# L06 — Consent Management — Versioned Ledgers, Withdrawal-First

> **The consent engineering problem**: consent is not a one-time event — it is a long-lived relationship between a user and a processing purpose that can change, be withdrawn, and must be provable on demand years later.

**Tier:** Novice · **Lesson handle:** A consent-ledger schema and withdrawal-propagation diagram for one product.

---

## Intuition

A panel company collects consent at signup: "I agree to have my gaming behavior used for academic research." Six months later, the legal team decides the consent text needs to be updated — a new data category (streaming platform IDs) is being collected. They update the consent form. Now: which panelists have consented under which version? Did any panelist consent under v1 but not re-consent under v2? If a panelist withdraws consent today, which processing activities must stop? If the panelist completes a DSAR and asks "what did I consent to and when," can you answer?

Without a consent ledger, the answers to all these questions are: "We think they consented, because they're in the database." That is not a legally defensible position. Under GDPR, the burden of proof is on the controller to demonstrate that consent was obtained. Under COPPA, you need to demonstrate that parental consent was verifiable. Under CCPA, you need to demonstrate opt-in for sensitive PI and for minors.

A consent ledger is the engineering system that makes these questions answerable. It is not a feature; it is infrastructure.

---

## What's Actually Happening

### What a consent event is

A consent event is a timestamped, immutable record of a data subject's agreement (or disagreement) to a specific processing purpose, presented in a specific form, at a specific moment. The core fields:

- **Subject identifier**: user ID, or a pre-signup identifier if consent is collected before account creation.
- **Purpose**: exactly what processing activity the consent covers. Not "research" — "use of gaming session data (platform IDs, session hours, genre preferences) for academic research published by partnered universities."
- **Consent text version**: the exact text (or a hash of it, with the full text stored separately) that was presented.
- **Mechanism**: how consent was given — checkbox on web signup form, in-app prompt, SMS confirmation, parental consent form.
- **Timestamp**: when consent was given, in UTC.
- **IP address / device ID**: contextual evidence that this was a real human interaction.
- **Action**: consent granted, consent withdrawn, consent re-granted (after withdrawal).
- **Actor**: for parental consent, whether it was the subject or the parent acting.

```mermaid
stateDiagram-v2
    [*] --> NotConsented
    NotConsented --> Consented: action = granted
    Consented --> Withdrawn: action = withdrawn
    Withdrawn --> Consented: action = re_granted
    Consented --> [*]
```
*Every transition is logged as a new append-only event for the (user, purpose) pair — never an update to the previous one.*

### Versioning consent text

The consent text changes over time. Version 1 says "gaming behavior." Version 2 adds "streaming platform IDs." Version 3 adds a new research partner. Each version must be stored permanently. Each consent event links to the version in force at the time of consent. You must be able to reconstruct: "This user consented under v1 on 2023-06-01. We updated to v2 on 2023-09-15. They were prompted to re-consent and accepted v2 on 2023-09-20."

When consent text changes materially — adding a new purpose, a new data category, a new recipient — existing consent under the old version does not carry over to the new purpose. You must re-obtain consent for the new element. If the user does not re-consent, they remain consented to the old purposes only, or you must stop the processing they haven't re-consented to.

### Withdrawal-first design

"Easy to withdraw as to give" is the GDPR standard. This has a specific technical meaning: the withdrawal path must be no more steps, no more friction, and no more hidden than the consent path. If consent is given with one click, withdrawal must be achievable with one click. If consent is given at signup, withdrawal must be available in the account settings without requiring a support ticket.

But the harder requirement is what happens after withdrawal. Withdrawal must propagate to every system that was processing on the basis of that consent:

- **Primary database**: stop including this user in processing activities based on the withdrawn consent.
- **Analytics pipelines**: ensure the user's data is not included in new processing runs.
- **ML training pipelines**: do not include this user's data in future training batches.
- **Third-party processors**: notify processors that are processing this user's data on the basis of the now-withdrawn consent. They must stop.
- **Data already processed**: data collected and processed before withdrawal does not need to be erased unless erasure is also requested — but future processing must stop.

The consent ledger is the source of truth that all processing systems read. When a system asks "should I process data for user X?", it queries the consent ledger for the relevant purpose and acts accordingly. The alternative — each system maintaining its own consent flag — leads to inconsistency under withdrawal.

### Granularity: purpose-by-purpose consent

GDPR requires that consent be specific to a purpose. You cannot bundle "academic research" and "commercial analytics" into a single consent and then use it for both. Each distinct purpose needs its own consent record and its own withdrawal mechanism. This means your consent ledger must be purpose-addressable: a query for "is user X consented to purpose Y" must return a definitive answer.

In practice: define a consent purpose taxonomy — a finite list of processing purposes in your system, each with a stable identifier. The consent ledger stores consent events keyed by (user_id, purpose_id, version_id). Withdrawal is by purpose, not by a blanket "withdraw all consent" that may not be what the user wants.

### The CMP (Consent Management Platform) question

For cookie consent and web analytics, third-party CMPs (OneTrust, Cookiebot, Usercentrics, Osano) handle the UI and store the consent. These are fine for cookie consent. But they are not a substitute for a consent ledger for your product's substantive data processing. A CMP typically tracks "cookie preferences" (analytics cookies on/off, marketing cookies on/off) and sets consent signals via IAB's Transparency and Consent Framework (TCF). It does not track consent to your platform's research processing activities, COPPA parental consent, or the specific-purpose consent required under GDPR for your data processing.

The architecture: CMP handles web cookie consent and signals downstream ad tech. Your internal consent ledger handles product-level processing consent, DSAR queries, withdrawal propagation, and parental consent records.

### DSAR integration

When a DSAR arrives, the consent ledger is one of the required data sources: the response must include what the user has consented to and what they have withdrawn. The ledger must be queryable by user ID and must return the full history of consent events, not just the current state.

---

## The Workflow

**Step 1: Define the purpose taxonomy.**
List all distinct processing purposes in your product. Assign each a stable, versioned identifier (`purpose.research.academic.v1`, `purpose.analytics.internal.v1`). These are the axes of your consent ledger.

**Step 2: Version your consent text.**
Store each version of the consent text permanently. Include: the full text, the effective date, the purposes covered, the data categories covered, and the recipients.

**Step 3: Implement the consent ledger.**
Immutable log of consent events. Schema (minimum):
- `id`, `user_id`, `purpose_id`, `text_version_id`, `action` (granted/withdrawn), `mechanism`, `timestamp`, `ip_address`, `actor_type` (self/parent).

**Step 4: Wire processing systems to the ledger.**
Every system that processes personal data based on consent must query the ledger before processing. Build a `ConsentService.isConsented(userId, purposeId)` function that all pipelines call. Cache with a TTL that keeps it fast but ensures withdrawals propagate within a defined time window (e.g., 15 minutes).

**Step 5: Implement withdrawal UI.**
Account settings: list all purposes the user has consented to, each with a "withdraw" button. Withdrawal is one click, with a confirmation dialog that explains what will stop. Log the withdrawal event in the ledger. Trigger propagation to processing systems.

**Step 6: Implement re-consent prompts.**
When consent text is updated materially, prompt affected users to re-consent. Log the outcome. Handle the case where the user dismisses without re-consenting: treat as non-consented for the new purposes.

---

## Produce the Artifact

**Part A: Consent ledger schema**

```sql
-- Consent text versions (immutable)
CREATE TABLE consent_text_versions (
  id UUID PRIMARY KEY,
  purpose_id VARCHAR(100) NOT NULL, -- e.g. 'research.academic.v1'
  version INTEGER NOT NULL,
  text_hash VARCHAR(64) NOT NULL, -- SHA-256 of full text
  full_text TEXT NOT NULL,
  effective_date TIMESTAMPTZ NOT NULL,
  created_at TIMESTAMPTZ DEFAULT NOW()
);

-- Consent events (append-only, never updated or deleted)
CREATE TABLE consent_events (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  user_id UUID NOT NULL REFERENCES users(id),
  purpose_id VARCHAR(100) NOT NULL,
  text_version_id UUID NOT NULL REFERENCES consent_text_versions(id),
  action VARCHAR(20) NOT NULL CHECK (action IN ('granted', 'withdrawn', 're_granted')),
  mechanism VARCHAR(50) NOT NULL, -- 'web_signup', 'in_app_prompt', 'parental_form'
  actor_type VARCHAR(20) NOT NULL DEFAULT 'self', -- 'self', 'parent'
  actor_metadata JSONB, -- parent email for COPPA, device ID, etc.
  ip_address INET,
  user_agent TEXT,
  created_at TIMESTAMPTZ NOT NULL DEFAULT NOW()
);

-- Materialized current consent state (derived, not authoritative)
CREATE MATERIALIZED VIEW current_consent AS
SELECT DISTINCT ON (user_id, purpose_id)
  user_id, purpose_id, action, text_version_id, created_at
FROM consent_events
ORDER BY user_id, purpose_id, created_at DESC;
```

```mermaid
erDiagram
    USERS ||--o{ CONSENT_EVENTS : "has"
    CONSENT_TEXT_VERSIONS ||--o{ CONSENT_EVENTS : "referenced by"
    CONSENT_TEXT_VERSIONS {
        uuid id PK
        string purpose_id
        int version
        string text_hash
        text full_text
        timestamptz effective_date
    }
    CONSENT_EVENTS {
        uuid id PK
        uuid user_id FK
        string purpose_id
        uuid text_version_id FK
        string action
        string mechanism
        string actor_type
        timestamptz created_at
    }
```
*`current_consent` isn't its own entity — it's a materialized view of the latest `consent_events` row per (user_id, purpose_id).*

**Part B: Withdrawal propagation diagram**

```
User clicks "Withdraw consent" for purpose_id='research.academic'
  ↓
ConsentService.withdraw(userId, purposeId)
  ↓
Insert consent_events row: action='withdrawn'
  ↓
Invalidate cache for (userId, purposeId)
  ↓
Publish ConsentWithdrawn event to event bus
  ├── analytics-pipeline: subscriber marks user as excluded for purpose
  ├── ml-training-pipeline: subscriber adds user to exclusion list
  ├── third-party-processor-notifier: calls processor API to revoke user's processing
  └── email-service: stops research-study communications to this user
  ↓
ConsentService.isConsented(userId, 'research.academic') now returns false
```

```mermaid
sequenceDiagram
    participant U as User
    participant CS as ConsentService
    participant L as Consent Ledger
    participant B as Event Bus
    participant A as Analytics Pipeline
    participant M as ML Training Pipeline
    participant TP as Third-Party Processor
    participant E as Email Service

    U->>CS: withdraw(userId, "research.academic")
    CS->>L: insert consent_events row, action=withdrawn
    CS->>CS: invalidate cache
    CS->>B: publish ConsentWithdrawn
    B->>A: exclude user from purpose
    B->>M: add user to exclusion list
    B->>TP: revoke processing via processor API
    B->>E: stop research-study emails
    U->>CS: isConsented(userId, "research.academic")
    CS-->>U: false
```
*One write to the ledger fans out to every downstream system via the event bus — no system polls the ledger directly.*

---

## Pitfalls

**Pitfall 1: Treating consent as a boolean field on the user record.**
`users.consent_given = true/false` is not a consent ledger. It does not record what was consented to, which version, when, or through what mechanism. It cannot answer a DSAR. It does not support multiple purposes. It is deleted when the user record is deleted, removing the proof of consent.

**Pitfall 2: Soft-deleting consent events.**
Consent events must be append-only. Do not update or delete rows to reflect withdrawal — instead, add a new withdrawal event. The history must be preserved to answer: "Did you have consent at the time you processed this data?" If the consent row is deleted, you cannot answer that question.

**Pitfall 3: Withdrawal not propagating to downstream systems.**
Recording the withdrawal in the ledger is necessary but not sufficient. If the ML training pipeline still has a nightly job that includes all users in the `users` table, withdrawing consent does not stop the pipeline from processing that user. Every pipeline that processes consent-dependent data must be wired to the ledger.

**Pitfall 4: One-consent-covers-all design.**
A single "I agree to all research" consent that covers ten different processing activities cannot be selectively withdrawn. When the user wants to stop being in the commercial analytics study but continue in the academic research study, they cannot. Design at least one consent per distinct purpose.

**Pitfall 5: Re-consent not triggered on material changes.**
Updating the consent text without re-prompting users and recording new consent means you are processing under the old consent text while presenting new privacy terms. This is a misrepresentation. Track what each user consented to by version, and prompt re-consent when the purpose or data categories change materially.

---

## Terms Used

- **Consent ledger**: The system of record for consent events. Immutable, append-only, queryable by user and purpose.
- **Purpose taxonomy**: The defined list of processing purposes in a system, each with a stable identifier, that the consent ledger is keyed against.
- **Consent text version**: An immutable snapshot of the specific text presented to a user at the time of consent, including purpose description, data categories, and recipients.
- **Withdrawal propagation**: The process by which a withdrawal event in the consent ledger causes all downstream processing systems to stop processing the data subject's data for that purpose.
- **CMP (Consent Management Platform)**: A third-party tool for managing cookie/web tracking consent. Handles the web consent UI and TCF signals; not a substitute for a product-level consent ledger.
- **IAB TCF**: Interactive Advertising Bureau's Transparency and Consent Framework. The standard for signaling cookie consent to ad-tech partners.
- **Re-consent**: The process of re-obtaining consent when the consent text changes materially. Required when a new purpose, data category, or recipient is added.

---

## Going Deeper

**Read:** GDPR Articles 7 (conditions for consent) and 4(11) (definition of consent). The EDPB Guidelines 05/2020 on consent are the most detailed practical guidance available.

**Practice:** Review your current consent implementation. Does it store the consent text version? Does it record withdrawal events? Is withdrawal wired to downstream processing systems? Find the first gap and fix it.

**See also:** [../authorization/_index.md](../../authorization/_index.md) for how access control and consent interact at the API level.

**Bridge to L07 — Data Residency, Retention & Deletion:**
Consent withdrawal stops future processing but does not necessarily require deletion of historical data. Retention and deletion have their own framework: storage limitation (GDPR Article 5(1)(e)), the right to erasure (Article 17), and the architectural challenge of complete deletion across all data stores. L07 addresses where data can live, how long, and how to delete it completely.
