# L03 — GDPR Core — Lawful Basis, Data-Subject Rights & DSARs

> **The GDPR translation problem**: the regulation is written for lawyers; the obligations land on engineers — and the gap between "we have a lawful basis" and "the system actually enforces it" is where most violations occur.

**Tier:** Novice · **Lesson handle:** A lawful-basis register for one product, plus a DSAR process diagram showing the full fulfillment path from request to response.

---

## Intuition

A research platform has two kinds of EU panelists: those who signed up for general survey panels (they consented to "use of your data for research purposes") and those who signed up for a specific paid health-gaming study (they consented to "use of gaming behavioral data and self-reported health information for academic research purposes, shared with [University X]"). Six months after launch, the platform adds a new feature: automated behavioral segmentation that feeds into a B2B analytics product sold to game publishers.

The legal team says: "It's covered by our privacy policy; we have legitimate interests in improving our services." The engineer ships it.

Problem: the panelists who consented to a specific purpose (academic research) are now being processed for a new, incompatible purpose (commercial behavioral analytics). That is a purpose-limitation violation. The panelists who gave general consent — if that consent was specific enough to be valid — may not have consented to having their data sold to publishers. The "legitimate interests" basis requires a documented balancing test that was not done. And the data subjects have a right to object to processing on the legitimate-interests basis, which means the system needs an objection mechanism.

None of this required the lawyer to be wrong. The lawyer gave a general answer. The engineer needed to ask specific questions about this specific processing activity.

---

## What's Actually Happening

### The six lawful bases and when to use each

GDPR Article 6 requires that every processing activity have a lawful basis. "We have a privacy policy" is not a lawful basis. The six options:

**1. Consent (Article 6(1)(a))**
Freely given, specific, informed, unambiguous. Must be an affirmative act (not a pre-ticked box). Must be as easy to withdraw as to give. Must be granular — bundling consent for multiple unrelated purposes into one checkbox is invalid. Must be recorded. Cannot be conditioned on access to a service ("coercion" invalidates consent). When consent is the basis, processing must stop when consent is withdrawn. For special-category data, "explicit" consent is required (higher bar than standard consent).

Engineer's implication: if you rely on consent, your system must: (a) record exactly what was consented to and when, (b) stop processing when consent is withdrawn, (c) be able to prove consent on request.

**2. Contract (Article 6(1)(b))**
Necessary to perform a contract with the data subject, or to take pre-contractual steps at their request. Narrow: the processing must be genuinely necessary — not just useful — for the contract. If a panel participant signs up for paid surveys, processing their name, email, and payment details is necessary for the contract. Processing their behavioral data to train ML models is probably not necessary for the contract.

**3. Legal obligation (Article 6(1)(c))**
Necessary to comply with a legal obligation. Examples: retaining financial records for tax law, reporting requirements, mandatory data retention under criminal law. Cannot be invented — the specific legal obligation must be identified and documented.

**4. Vital interests (Article 6(1)(d))**
Necessary to protect someone's life. Intended for emergency scenarios. Almost never the right basis for a commercial product.

**5. Public task (Article 6(1)(e))**
Necessary for a task in the public interest or official authority. Applies to government bodies and certain public-interest organizations. Rarely applicable to commercial companies.

**6. Legitimate interests (Article 6(1)(f))**
The controller's (or third party's) legitimate interests, provided they are not overridden by the data subject's interests or rights. Must pass a three-part test: (a) there is a legitimate interest, (b) processing is necessary for it, (c) a balancing test shows the data subject's interests do not override. The balancing test must be documented. Cannot be used for special-category data. Cannot be used when the data subject is a child. Data subjects have the right to object to processing on this basis, and the controller must stop unless there are compelling legitimate grounds that override the objection.

Engineer's implication: if you rely on legitimate interests, you need: (a) a documented LIA (Legitimate Interests Assessment) for each processing activity, (b) an objection mechanism, (c) a system to act on objections.

```mermaid
flowchart TD
    A["Legitimate interest identified"] --> B{"Is processing<br/>necessary for it?"}
    B -->|No| X["Basis fails, use a different basis"]
    B -->|Yes| C{"Balancing test:<br/>do subject's interests override?"}
    C -->|Yes| X
    C -->|No| D["Legitimate interests basis applies"]
    D --> E["Document the LIA"]
    E --> F["Provide an objection mechanism"]
    F --> G{"Data subject objects?"}
    G -->|No| H["Continue processing"]
    G -->|Yes| I{"Compelling legitimate grounds<br/>override the objection?"}
    I -->|Yes| H
    I -->|No| J["Stop processing"]
```
*The three-part test gates entry to this basis, and the right to object can still shut processing off afterward.*

### The seven GDPR principles and their engineering translations

| GDPR Principle | Article | Engineering translation |
|---|---|---|
| Lawfulness, fairness, transparency | Art. 5(1)(a) | Every processing activity has a documented lawful basis; privacy notice is accurate |
| Purpose limitation | Art. 5(1)(b) | Data collected for purpose A cannot be used for incompatible purpose B without a new basis |
| Data minimization | Art. 5(1)(c) | Collect only fields necessary for the stated purpose; no speculative collection |
| Accuracy | Art. 5(1)(d) | Reasonable measures to keep data accurate; respond to correction requests |
| Storage limitation | Art. 5(1)(e) | Defined retention period for each data type; automated deletion |
| Integrity & confidentiality | Art. 5(1)(f) | Encryption at rest and in transit, access controls, breach response |
| Accountability | Art. 5(2) | Demonstrable compliance: ROPA, DPIAs, DPAs, consent records |

### Data-subject rights and their operational requirements

**Right of access (Art. 15) — the DSAR.** The data subject can request all personal data you hold about them, the purposes, the recipients, the retention period, the existence of automated decision-making, and a copy of the data itself. You must respond within one month (extendable to three with notice). The response must be free of charge for a first request.

**Right to rectification (Art. 16).** The data subject can request correction of inaccurate data or completion of incomplete data. One month to respond.

**Right to erasure (Art. 17) — the "right to be forgotten."** In certain circumstances (data no longer necessary, consent withdrawn, objection upheld, unlawful processing), the data subject can request deletion. Not absolute — overridden by legal obligations to retain. But where it applies, deletion must be complete across all systems including processors.

```mermaid
flowchart TD
    A["Erasure request received"] --> B{"Grounds apply?<br/>(no longer necessary, consent withdrawn,<br/>objection upheld, unlawful processing)"}
    B -->|No| C["Request denied, explain reason"]
    B -->|Yes| D{"Overridden by a legal<br/>obligation to retain?"}
    D -->|Yes| C
    D -->|No| E["Delete across all systems"]
    E --> F["Primary database"]
    E --> G["Backups"]
    E --> H["Analytics warehouse"]
    E --> I["Event logs"]
    E --> J["Processors"]
```
*Erasure is conditional twice over, and once it applies it has to fan out to every system holding the data.*

**Right to restriction (Art. 18).** The data subject can request that processing be halted (while keeping the data) in certain circumstances — while accuracy is contested, while a legitimate-interests objection is assessed. Technically: a "restricted" flag on the record, and all processing pipelines must honor it.

**Right to data portability (Art. 20).** Where processing is based on consent or contract and done by automated means, the data subject can request their data in a structured, commonly used, machine-readable format (JSON, CSV). You do not need to provide it in any specific format, but it must be machine-readable and complete.

**Right to object (Art. 21).** The data subject can object to processing on the legitimate-interests basis at any time; you must stop unless you can demonstrate compelling legitimate grounds. They can also object to processing for direct marketing; that objection is absolute.

**Rights related to automated decision-making (Art. 22).** If you make decisions based solely on automated processing that produces legal or similarly significant effects, data subjects have the right not to be subject to such decisions without human review, the right to contest the decision, and the right to explanation.

### The DSAR pipeline as an engineering problem

A DSAR arrives: "Please provide all the personal data you hold about me." The 30-day clock starts. What does your system need to do?

1. **Identity verification.** Confirm the requester is who they say they are. GDPR permits (and sometimes requires) asking for reasonable verification — but you cannot use this to delay unreasonably or to ask for more information than necessary.
2. **Scope the data.** Query across all systems for data linked to this individual. That means: primary database (user record, preferences, history), event logs (keyed by user ID or session ID), analytics warehouse, ML feature store, email delivery logs, support ticket system, and any third-party processors.
3. **Collate and format.** Compile the data into a human-readable (and for portability: machine-readable) format. Redact third-party personal data if the response would expose it.
4. **Deliver within deadline.** One month from receipt of the request. Extension to three months must be notified to the data subject within the first month.

```mermaid
sequenceDiagram
    participant Subject as Data Subject
    participant Intake
    participant Orchestrator
    participant Services as All Systems
    participant Reviewer

    Subject->>Intake: DSAR received, day 0 clock starts
    Intake->>Intake: Verify identity
    Intake->>Orchestrator: Verified request
    Orchestrator->>Services: Query each service by user ID
    Services-->>Orchestrator: Return personal data
    Orchestrator->>Orchestrator: Collate, format, redact third-party data
    Orchestrator->>Reviewer: Draft response
    Reviewer-->>Subject: Deliver response, within 30 days
```
*Each service needs its own DSAR-query interface before an orchestrator can call them all and collate the results.*

If your data is spread across multiple services with different query interfaces, each keyed by a different user identifier, the DSAR is a manual disaster. The right architecture: a consistent user ID across all services, a DSAR-query interface per service that accepts a user ID and returns all personal data, and a DSAR orchestration service that calls each interface and collates the results.

---

## The Workflow

**For each new processing activity, document:**
1. Purpose: what are we processing this data for?
2. Data categories: what personal data is involved?
3. Data subjects: who are they? EU individuals?
4. Lawful basis: which of the six? Document the reasoning.
5. Retention: how long, what triggers deletion?
6. Recipients: who receives the data, including processors?
7. Transfer mechanism: if going outside EU/EEA?

**For DSARs, implement:**
1. A request intake form or email with identity-verification step.
2. A per-service DSAR query interface (returns all data for a given user ID).
3. An orchestration layer that calls all services and collates results.
4. A response template that includes: data copy, purposes, recipients, retention periods, rights explanation.
5. A deadline tracker: 30 days from receipt, with an alert at day 20.

---

## Produce the Artifact

**Part A: Lawful-basis register.** For each processing activity in your product:

```markdown
| Processing activity | Personal data involved | Lawful basis | Basis documentation | Notes |
|---|---|---|---|---|
| Panel signup | name, email, birth year, country | Contract (necessary for paid survey service) | ToS signed at signup | |
| Behavioral analytics (internal) | session events, device ID | Legitimate interests | LIA doc: [link] | Objection mechanism needed |
| Health study processing | health_condition_flag | Explicit consent | consent_ledger.health_v2 | Separate consent from general signup |
| Tax record retention | payment details | Legal obligation | UK HMRC requirement, 7 years | Override for right to erasure |
```

**Part B: DSAR process diagram.** A flow from "request received" to "response sent" showing:
- Identity verification step
- Which services are queried
- How results are collated
- Where the 30-day deadline is tracked
- Who reviews before sending

---

## Pitfalls

**Pitfall 1: One consent checkbox for multiple purposes.**
If you present one consent for "research and analytics and marketing," the consent is invalid under GDPR because it is not specific or granular. Each material purpose needs a separate consent. This is a design constraint, not a legal nicety.

**Pitfall 2: Relying on legitimate interests without a documented LIA.**
Legitimate interests is not a free pass. Without a documented Legitimate Interests Assessment showing the balancing test, you cannot demonstrate compliance. And without an objection mechanism, you are violating the right to object.

**Pitfall 3: Treating right to erasure as deletion from the users table.**
Right to erasure requires deletion from all systems: primary database, backups, analytics warehouse, event logs, search indexes, ML training datasets, and all processors. A user deleted from the users table but still present in the event log is not erased.

**Pitfall 4: DSAR handled by manual SQL queries.**
At small scale this works. At any meaningful user count, manual DSAR fulfillment is slow, error-prone, and will miss stores. Build the DSAR query interface as infrastructure, not as a procedure.

**Pitfall 5: Confusing purpose limitation with privacy policy scope.**
A privacy policy that says "we may use your data for various purposes" does not establish a specific purpose for each processing activity. Purpose limitation requires that each activity have a stated purpose at collection time, not a catch-all clause.

---

## Terms Used

- **Lawful basis**: The GDPR legal justification for a processing activity. Must be identified and documented for every activity.
- **Legitimate Interests Assessment (LIA)**: The documented balancing test required when relying on legitimate interests as a lawful basis.
- **DSAR**: Data Subject Access Request. A data subject's request for all personal data held about them. Must be fulfilled within 30 days.
- **Purpose limitation**: Data collected for purpose A cannot be used for incompatible purpose B.
- **Right to erasure**: The data subject's right to have their personal data deleted in certain circumstances.
- **Right to object**: The data subject's right to stop processing based on legitimate interests or for direct marketing.
- **Data portability**: The right to receive personal data in a structured, machine-readable format.
- **Explicit consent**: The higher standard required for special-category data — a clear, specific, affirmative statement, not just a checkbox.

---

## Going Deeper

**Read:** GDPR Articles 6 (lawful bases), 9 (special categories), 12–23 (data-subject rights), and 5 (principles). The rights articles (15–22) are the ones that directly determine engineering requirements.

**Read:** The ICO's guidance on lawful basis, and the European Data Protection Board (EDPB) guidelines on data-subject rights — both free online and significantly more practical than the regulation text.

**Practice:** Map your current product's processing activities to lawful bases. Find at least one activity that currently has no documented basis and one that is relying on legitimate interests without a documented LIA.

**See also:** [../interpret/research-ops-app/27-compliance-regimes.md](../interpret/research-ops-app/27-compliance-regimes.md) for how these requirements land in a research-platform context.

**Bridge to L04 — CCPA/CPRA:**
GDPR is opt-in and principles-based. CCPA/CPRA is primarily opt-out and more targeted. Many organizations must satisfy both simultaneously for the same users. L04 maps the CCPA/CPRA framework and identifies where it overlaps with and diverges from GDPR — so you can build one system that satisfies both rather than two parallel compliance stacks.
