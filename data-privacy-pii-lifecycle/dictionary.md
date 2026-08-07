# Data Privacy & PII Lifecycle — Dictionary

Every term used across the ten lessons, defined in plain English.

---

- **Anonymization vs de-identification**: Anonymization removes identifying information so thoroughly that re-identification is not reasonably possible even with additional data, and once done it typically falls outside privacy-regulation scope entirely. De-identification is a broader, often reversible family of techniques (masking, pseudonymization, tokenization) that reduces identifiability without necessarily guaranteeing it can never be reversed.

- **Audit log**: An append-only record of who accessed or modified a piece of data, when, and (ideally) why — the mechanism that turns "we control access to PII" into a provable, after-the-fact claim. For PII specifically, audit logs typically capture the actor, the field or record accessed, the purpose, and a timestamp.

- **Consent (opt-in / opt-out / withdrawal)**: The user's affirmative or implied permission for a specific processing purpose, which needs to be captured, versioned, and revocable rather than treated as a one-time signup checkbox. Opt-in requires explicit affirmative action before processing; opt-out assumes consent until the user declines; withdrawal must propagate to every system still relying on that consent.

- **Data breach notification**: The legal and operational obligation to inform affected individuals and/or regulators within a defined window after a confirmed exposure of personal data. It's the forcing function that makes incident response and data mapping non-optional — you can't notify accurately about data you can't locate.

- **Data lifecycle**: The full path personal data travels from collection through use, storage, transformation, and eventual deletion or archival. Framing privacy work around the lifecycle (rather than a single snapshot in time) is what makes retention, erasure, and consent withdrawal all solvable with the same underlying model.

- **Data mapping / data inventory**: The practice and artifact of tracing where every category of personal data lives and flows — primary databases, caches, logs, analytics pipelines, backups, and vendors — so that retention, erasure, and DSAR requests have something concrete to act on. Without a current data map, "delete everything" is a promise no one can verify.

- **Data minimization**: The principle of collecting and retaining only the personal data a stated purpose actually requires, rather than gathering extra fields because they might be useful someday. It directly shrinks the blast radius of every later control — less collected data means less to protect, log-scrub, retain, and eventually erase.

- **Data portability**: The right (and corresponding technical capability) for a user to receive their personal data in a structured, commonly used, machine-readable format, and in some regimes to have it transmitted directly to another provider. It's one of the standard fulfillment types a DSAR workflow has to support alongside access and deletion.

- **Direct identifier**: A data field that uniquely identifies a specific individual on its own, such as a full name, email address, government ID number, or phone number. Direct identifiers are the easiest category to classify and usually carry the strictest handling requirements.

- **DPA (Data Processing Agreement)**: A contract between a data controller and a data processor (or sub-processor) that defines how personal data may be processed, what security and retention obligations apply, and how breaches or sub-processing changes are reported. DPAs are the legal backbone that lets vendor and sub-processor governance be enforced rather than assumed.

- **DPIA (Data Protection Impact Assessment)**: A structured risk assessment run before launching a feature or system that processes personal data at meaningful scale or sensitivity, evaluating necessity, proportionality, and mitigations. Treating a DPIA as a gate — required before certain features ship — is the mechanism that turns "privacy by design" from a slogan into an enforced process step.

- **DSAR (Data Subject Access Request)**: A formal request from an individual to exercise their rights over their own data — commonly access, portability, rectification, or deletion — which an organization must fulfill within a defined SLA. Serving a DSAR correctly requires orchestrating the data map, de-identification, erasure cascade, and access controls into a single workflow.

- **Encryption at rest**: Protecting stored data by encrypting it on disk, in the database, or in object storage, so that someone with raw storage access (but not the decryption key) cannot read it. It's one tool in the de-identification and protection toolbox, distinct from tokenization or pseudonymization, and it doesn't by itself satisfy minimization or retention requirements.

- **Erasure cascade**: The dependency-ordered sequence of deletions required to actually remove a user's PII from every system it touches — primary database, caches, search indexes, analytics, backups, and vendors — without breaking referential integrity or legitimate audit/legal-hold needs. Designing the cascade correctly is what separates "we deleted the user row" from "we honored the erasure request."

- **Field-level access control**: Authorization enforced at the granularity of an individual data field rather than a whole record or table, so that a role can, for example, read a user's shipping address without being able to read their SSN. It's the mechanism that makes least privilege actually precise instead of an all-or-nothing table grant.

- **Hashing (salted / keyed) vs encryption**: Hashing is a one-way transformation useful for verifying a value (like a password) without storing it in reversible form; salting and keying (HMAC) defend against precomputed lookup-table attacks. Encryption, by contrast, is deliberately reversible by anyone holding the key — the two serve different purposes and choosing the wrong one either makes data impossible to recover when it should be, or trivially reversible when it shouldn't be.

- **Lawful basis**: The specific legal justification (consent, contract necessity, legal obligation, legitimate interest, etc.) that permits an organization to process a given piece of personal data for a given purpose. Every processing activity on the data map should be traceable to one lawful basis, and consent is only one of several possible bases.

- **Least privilege**: The principle that any person or service should have the minimum level of access to PII necessary to do their job, and no more. Applied rigorously, it turns "who can see this data" from an implicit assumption into a deliberately scoped, auditable grant.

- **PII (Personally Identifiable Information)**: Any data that can identify a specific individual, either directly (a name, email) or indirectly in combination with other data (a birthdate plus zip code). It's the umbrella category that every other term in this guide — classification, mapping, consent, de-identification, erasure — exists to manage.

- **PII scrubbing / redaction**: The practice of stripping, masking, or replacing personal data before it's written to a log, trace, error report, or telemetry event, so that operational tooling never becomes an unintended second copy of sensitive data. Redaction filters are typically implemented as allowlists (only known-safe fields pass through) or pattern-based scrubbers (regexes catching common PII shapes).

- **Privacy by design**: The practice of building privacy controls (minimization, consent, retention, access control) into a system's architecture from the start, rather than bolting them on after a feature ships or an incident occurs. Operationally, it's enforced through gates like DPIAs and design-doc review, not just good intentions.

- **Pseudonymization**: Replacing an identifying value with a consistent artificial identifier while keeping the mapping back to the real value recoverable, typically stored separately from the pseudonymized data itself. It reduces direct identifiability and re-identification risk without destroying the ability to link records belonging to the same individual.

- **Purpose limitation**: The requirement that personal data collected for one stated purpose not be repurposed for an unrelated use without new lawful basis or consent. It's the enforcement partner to data minimization — minimization limits what's collected, purpose limitation limits what collected data can be used for.

- **Quasi-identifier**: A data field that doesn't identify someone on its own but can re-identify them when combined with other quasi-identifiers or external data — birthdate, zip code, and gender together are a classic re-identifying combination. Quasi-identifiers are easy to underestimate because each field looks harmless in isolation.

- **Referential integrity vs privacy tension**: The conflict between a database's need to keep foreign-key relationships and historical records consistent, and a privacy requirement to fully remove a user's data. Erasure cascades and tombstoning exist specifically to resolve this tension without either breaking the data model or leaving PII behind.

- **Retention policy**: A rule, typically expressed per data category, defining how long personal data may be kept before it must be deleted or archived. A retention policy only has teeth once it's mapped to an enforced technical mechanism — otherwise it's a paragraph of legal text no system actually obeys.

- **Right to erasure / right to be forgotten**: The individual's right to have their personal data deleted by an organization, subject to limited exceptions (such as legal holds or fraud-prevention needs). Fulfilling it in practice requires the erasure cascade — deleting from every system on the data map, not just the primary record.

- **Sensitive category data**: A subset of PII singled out for stricter handling because of the harm its exposure could cause — health information, biometric data, sexual orientation, religious belief, and similar categories. Sensitive category data typically demands a higher lawful-basis bar and tighter access controls than ordinary PII.

- **Sub-processor**: A vendor or third party that a data processor engages to further process personal data on the controller's behalf — for example, an email-delivery service processing user emails on behalf of the primary application. Sub-processors extend the data map (and every retention/erasure/access obligation) past the org's own systems, which is why they must be tracked under a DPA.

- **System of record**: The single authoritative source for a given piece of data when the same value is copied or derived into multiple systems (a cache, a data warehouse, a search index). Identifying the system of record for each PII element is what makes an erasure cascade or a correction request resolvable instead of ambiguous.

- **Tokenization**: Replacing a sensitive value with a non-sensitive substitute token that carries no exploitable meaning on its own, with the real value held only in a separate, tightly access-controlled token vault (or derivable via a reversible scheme). Unlike encryption, which keeps the sensitive value present but unreadable, tokenization removes it from most of the system's footprint entirely.

- **Token vault**: The tightly access-controlled store that holds the mapping between a token and its original sensitive value in a vaulted tokenization scheme. The vault is the single point where reversal is possible, which makes it the natural place to concentrate access control, audit logging, and key management for that data class.

- **Tombstoning**: Replacing a deleted record with a minimal marker (a "tombstone") that preserves the fact something existed and its identifier — for referential integrity or audit purposes — without retaining the actual personal data. It's a common way to resolve the referential-integrity-vs-privacy tension: the row stays, but the PII inside it doesn't.

- **TTL (time-to-live)**: A mechanism, often built into a database or storage system, that automatically expires and removes a record after a defined duration has elapsed. TTLs are how a written retention policy gets converted into something that actually runs — a scheduled job or storage rule enforcing the policy instead of relying on someone remembering to clean up manually.
