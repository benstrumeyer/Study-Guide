# L10 — The Architect — An Org-Wide Data Protection Program

## Intuition

Every lesson before this one answers a version of the same question for one layer: "how do I protect this specific thing, at this specific hop?" TLS for the wire (L02), TDE for the disk (L03), envelope encryption for application data (L04), tokenization for the highest-risk fields (L08). Any senior engineer can answer that question well for their own service.

The architect's job is different, and it's not "know more crypto." It's: with forty teams, each making that same good local decision independently, does the company as a whole actually know what data it has, what protects each kind, who can turn a key, and what happens in the first hour after a key leaks? Almost always the honest answer is no — not because any single decision was wrong, but because nobody owns the *shape* of all the decisions together. One team encrypts SSNs at the field level. Another team, storing the exact same SSN in a support-ticket system, doesn't, because nobody told them SSN was a regulated field or gave them a KEK to use. A third team generates its own AES key in application code and commits it to a `.env` file because provisioning access to the real KMS took two sprints of ticket-routing. Every individual decision can be locally defensible and the aggregate can still be indefensible.

Think of it like city building codes versus a single architect's blueprint. A blueprint says "this room gets a fire-rated door." Building code says "every room of this occupancy class, in every building in this city, gets a fire-rated door of this rating, inspected on this schedule, with this response plan if one fails." L01 through L09 are blueprints — good, correct answers to a local design problem. This lesson is the code: a classification scheme that says which rooms need which door, a permitting system (key governance) that makes sure doors are actually installed correctly and consistently across every building, a mapping to the actual legal codes (PCI/HIPAA/GDPR) the city enforces, a plan for updating the code as materials improve (crypto-agility), and a fire drill (incident response) rehearsed before the real fire.

Nothing in this lesson is a new cryptographic primitive. It's the missing management layer that turns nine correct point solutions into one coherent, auditable program — the thing a staff or principal engineer is actually accountable for that an IC on a single team isn't.

## What's actually happening

An org-wide data protection program has five moving parts, and they compose in order — each one is close to meaningless without the one before it.

**1. Data classification** is a small, finite set of tiers, defined by objective, checkable criteria — not by vibes ("this feels sensitive"). A workable scheme has 3-4 tiers, no more; more than that and nobody applies it consistently. A typical scheme:

| Tier | Definition | Examples |
|---|---|---|
| **Public** | Fine if it leaks; no confidentiality requirement | Marketing site content, public API docs, published pricing |
| **Internal** | Not for the public, but low individual harm if exposed | Internal wikis, non-identifying usage metrics, org charts |
| **Confidential** | Identifies or materially affects a specific person or the business if exposed | Customer name/email/address, contract terms, financials pre-earnings |
| **Restricted** | Regulated, or causes serious harm to a person if exposed | SSNs, health records (PHI), card numbers (PAN), auth credentials, biometric data |

The classification has to attach to *data*, not to *systems* — the same database can hold Internal rows and Restricted rows in different columns, and treating the whole system as one tier is how you end up either over-controlling everything (friction, "classification fatigue," teams working around the process) or under-controlling the one column that actually mattered.

**2. Classification-to-control mapping** is the table that turns a tier into a concrete, buildable requirement — the direct payoff of L02 through L09. Without this table, classification is a label with no teeth: a field gets tagged "Restricted" in a spreadsheet and nothing about how it's stored changes.

**3. Centralized key governance** is what makes the control mapping *actually true in production* instead of true in forty independent, inconsistent implementations. This is the part most orgs skip, and it's the part a staff engineer is specifically on the hook for: one KMS/HSM root of trust, a defined key hierarchy that domain teams plug into instead of rolling their own, consistent access control (IAM roles, not shared secrets — see L06), and centralized audit logging of every key operation.

**4. Compliance mapping** takes the classification-and-control system you already built for security reasons and shows, line by line, which regulatory requirement (PCI-DSS, HIPAA, GDPR, and whatever else applies — SOC 2, state privacy laws) each control satisfies. Done in this order, compliance is a *report* generated from a real system. Done backwards — starting from a compliance questionnaire and building controls to answer specific audit questions — you get security theater: controls that satisfy the letter of a question without closing the actual risk (see the false-safe-harbor pitfall below).

**5. Crypto-agility and incident response** are the two things that make the program durable instead of a one-time project. Crypto-agility is the ability to change an algorithm, key size, or key without a company-wide code migration — because every cryptographic scheme in use today has a shelf life, and "our JWT library still hardcodes HS256 from 2019" is a normal, common finding at a five-year-old company. Incident response is the rehearsed plan for the day a key *is* compromised — which, unlike "if," is a *when* at sufficient scale, and the difference between an hour-long contained incident and a six-month breach investigation is almost entirely about whether the runbook existed and was rehearsed before it was needed.

## The workflow

1. **Inventory the data.** Not from a wiki page — from the actual systems: database schema dumps, S3 bucket contents, data-flow diagrams built the way L01's workflow builds them, third-party subprocessor lists. You cannot classify data you don't know exists; "shadow" data stores (a team's own DynamoDB table nobody told security about) are where the worst gaps live.

2. **Define the classification tiers with objective criteria**, not per-team judgment calls. "Would a person be harmed if this specific field leaked, and does a named regulation cover it?" is a criterion. "Feels important" is not. Publish the scheme with explicit examples for each tier so a new engineer can self-classify a new field correctly without asking security every time.

3. **Classify every dataset against the scheme, with the business/data owner, not just engineering.** The data owner (the team or role accountable for a dataset's purpose) makes the classification call; security reviews it. This step is where most programs stall — it's unglamorous, cross-team, and easy to defer. Make it a required step in the "new data store" checklist (step 9) so it can't be skipped after launch.

4. **Build the tier-to-control mapping** (transit, at-rest, field-level, tokenization, logging, retention — see the artifact below) as a single company-wide table. One table, one owner, versioned like code.

5. **Design the centralized key hierarchy and governance model**: one root of trust, domain-scoped keys provisioned through a standard process (ideally self-service via a Terraform module or internal platform tool, not a ticket queue), IAM-scoped access per service, and audit logging shipped to a place security actually watches.

6. **Map the classification-and-control system to each applicable regulation**, requirement by requirement, and mark every gap explicitly — "satisfied," "partially satisfied, see remediation ticket," or "not yet addressed." A compliance mapping with no gaps listed either means the review wasn't thorough or the org is smaller than it looks.

7. **Build the crypto-agility roadmap**: inventory every algorithm, key size, and hashing scheme actually in use (not what the docs claim — grep the code), flag anything deprecated or weak, and put dates on migrations. Store algorithm/key-version metadata alongside ciphertext (per L07) so future migrations don't require touching every consumer at once.

8. **Write the key-compromise incident response runbook and rehearse it.** A runbook nobody has run through a tabletop exercise is a document, not a capability — the first real incident is the worst possible time to discover the runbook assumes an IAM permission nobody actually has.

9. **Make classification and key provisioning gates in the new-service lifecycle**, not one-time retrofits. A "new data store" or "new service" checklist item — "what classification tier does this data get, and which KEK does it use?" — is the only way the program survives org growth instead of decaying back into forty independent decisions within a year.

## Produce the artifact

**System, continuing from L01's Northwind Clinic**: what started as a simple telehealth intake app has grown. Northwind now (a) stores PHI — SSNs, diagnoses, visit notes — for US patients, (b) takes credit card payments directly for patients without insurance, and (c) has opened teleconsults to EU patients. That's HIPAA, PCI-DSS, and GDPR simultaneously — a realistic staff-level scope, not a toy example.

**A. Classification scheme** (the tiers table above, applied):

| Tier | Northwind examples |
|---|---|
| Public | Marketing site, published clinician bios |
| Internal | Internal ops dashboards, aggregate appointment-volume metrics |
| Confidential | Patient name/email/address, appointment history, clinician notes on non-clinical scheduling |
| Restricted | SSN, diagnosis/visit notes (PHI), card number (PAN), login credentials |

**B. Classification-to-control mapping:**

| Tier | Transit | At rest | Field-level | Tokenization | Access logging | Retention / erasure |
|---|---|---|---|---|---|---|
| Public | TLS (integrity, not confidentiality) | none required | no | no | no | standard |
| Internal | TLS 1.2+ | disk/TDE (L03) | no | no | no | standard |
| Confidential | TLS 1.2+, mTLS between internal services | TDE + provider-managed KEK | no (unless queried rarely) | no | access logged, reviewed monthly | defined retention window |
| Restricted | TLS 1.3 only, mTLS mandatory | TDE + **customer/domain-managed KEK** | **yes** — envelope-encrypted per record (L04, L05) | **PAN: yes, always** — never touches Northwind's DB (L08) | **every read logged**, alerted on bulk access | short retention; **crypto-shredding** on erasure request (L07) |

The PAN row is the load-bearing decision in this table: rather than encrypting card numbers in place, Northwind tokenizes at intake through its payment processor's vault, so the real PAN never lands in Northwind's database at all. That single design choice — data minimization over encryption, per L08 — removes Northwind's own systems from PCI-DSS's cardholder-data-environment (CDE) scope almost entirely, which is a bigger compliance and risk win than any encryption scheme could deliver on its own.

**C. Cross-team key governance model:**

- **Root of trust**: one KMS account owned by the central Security/Platform team. No product team has console access to it.
- **Domain KEKs**: each functional domain gets its own KEK, provisioned by a self-service Terraform module against the central KMS, scoped by IAM policy to that domain's services only — `clinical-kek` (PHI), `identity-kek` (auth/credentials), `billing-kek` (non-PAN billing metadata; the PAN itself is out of scope per the tokenization decision above). No team shares a KEK with another team, and no team hand-rolls its own encryption library (this is precisely the anti-pattern L06 warns about — a "key" that's really just a secret nobody governs).
- **DEKs**: generated per patient record (clinical), per tenant (billing), wrapped by the owning domain's KEK, never persisted unwrapped — standard envelope encryption per L04.
- **Access**: IAM roles scoped per *service*, not per person, with encryption-context binding so a decrypt call for one tenant's DEK can't be replayed against another's:

```json
{
  "Effect": "Allow",
  "Principal": { "AWS": "arn:aws:iam::111122223333:role/clinical-api-service" },
  "Action": ["kms:Decrypt", "kms:GenerateDataKey"],
  "Resource": "arn:aws:kms:us-east-1:111122223333:key/clinical-kek-id",
  "Condition": {
    "StringEquals": { "kms:EncryptionContext:domain": "clinical" }
  }
}
```

- **Ownership (RACI)**: Central Security is *Responsible* for KMS infrastructure, key policy templates, and rotation-cadence enforcement. Each domain team is *Accountable* for what gets encrypted under its KEK and for correct classification of its own data. The business data owner is *Accountable* for the initial classification call. Central Security is *Consulted* on every new KEK provisioning request. Every team is *Informed* via a company-wide key inventory dashboard (which KEKs exist, who owns them, last rotation date, active DEK count) that anyone can query but only Security can modify.

**D. Compliance mapping:**

| Regulation | Data covered | Core requirement | How Northwind satisfies it | Known gap |
|---|---|---|---|---|
| **PCI-DSS** | PAN | Req 3: render PAN unreadable at rest; Req 4: encrypt transmission over public networks; Req 3.6/3.7: documented key-management procedures | PAN never stored — tokenized at intake, CDE scope reduced to the payment page only (L08) | none by design; annual SAQ still required to confirm the tokenization boundary hasn't eroded |
| **HIPAA** | SSN, diagnosis, visit notes (PHI) | Security Rule 164.312(a)(2)(iv) encryption, 164.312(e) transmission security; encryption with a NIST-approved algorithm and uncompromised keys qualifies for the *breach-notification safe harbor* | Field-level encryption on SSN/diagnosis columns under `clinical-kek` (L05); TLS 1.3 in transit; BAAs signed with all subprocessors | **Open gap, carried over from L01**: error-logging middleware still captures raw request bodies containing PHI into a third-party APM with no BAA scope for that data path — this alone would forfeit the safe harbor if that log store were breached, regardless of how good the database encryption is |
| **GDPR** | EU patient personal data | Article 32: encryption/pseudonymization as an "appropriate technical measure"; Article 17 right to erasure; Article 33: 72-hour breach notification | Encryption at rest and in transit for EU tenant data; **crypto-shredding** used to satisfy erasure requests by destroying the patient's DEK rather than hunting down every physical copy (including backups) | Erasure via crypto-shredding is only as granular as the DEK boundary — confirmed here as per-patient, not per-table, which is what makes single-patient erasure possible without touching other patients' data |

The HIPAA gap is deliberately left in this table rather than hidden: a compliance mapping that shows zero gaps on a live system almost never survived contact with an actual audit. Naming the gap, with an owner and a ticket, is the artifact doing its job.

**E. Crypto-agility roadmap:**

| Component | Current state | Why it needs to move | Target | Timeline |
|---|---|---|---|---|
| Field-level encryption library | Custom AES-256-CBC wrapper, no auth tag | No integrity check — vulnerable to padding-oracle-style tampering | AES-256-GCM via the standard envelope-encryption library (L04) | Q2 — urgent |
| TLS minimum version | TLS 1.2 permitted | 1.2 still allows some CBC-mode cipher suites | TLS 1.3 only, all external and internal endpoints | Q3 |
| Password hashing | bcrypt, cost factor 10 (set in 2019) | Cost factor hasn't kept pace with hardware; distinct from data-encryption keys per L06 but same agility discipline applies | Argon2id, tuned to current hardware | Q4 |
| Ciphertext versioning | None — ciphertext format assumes current algorithm forever | Any future algorithm or key-size change requires a synchronized, risky cutover across every reader | Store an algorithm/key-version tag alongside every ciphertext (L07's lazy-rotation pattern) | Q3, prerequisite for everything after it |
| Post-quantum readiness | None | Long-retention health records (PHI can require 6-10+ year retention) are exposed to "harvest now, decrypt later" even if today's TLS is unbreakable today | Inventory long-retention Restricted data; pilot hybrid key exchange (X25519 + a NIST PQC KEM) on the highest-retention path | 2027, exploratory |

**F. Key-compromise incident response runbook** (rehearsed quarterly as a tabletop exercise, rotating which KEK is assumed compromised):

1. **Detect (0-15 min)** — SIEM alert fires on anomalous KMS `Decrypt` volume, an unfamiliar principal using a domain KEK, or a credential-leak scanner hit (e.g., a KMS-adjacent IAM key found in a public repo). On-call security engineer is paged.
2. **Contain (15-60 min)** — Immediately deny further `Decrypt`/`GenerateDataKey` calls on the affected KEK via key policy, revoke the compromised IAM credential, and snapshot the relevant CloudTrail/KMS usage logs before they age out, for forensics.
3. **Assess blast radius (1-4 hrs)** — Query KMS usage logs by encryption context to enumerate every DEK the compromised KEK ever wrapped, cross-reference against the classification and tenant/patient mapping, and determine the actual exposure window (first anomalous use to containment) — this is only fast if the per-tenant DEK boundary from section C exists; without it, "blast radius" is "the entire domain," which is the whole argument for domain-scoped KEKs over one company-wide KEK.
4. **Remediate (4-24 hrs)** — Provision a new KEK, re-encrypt affected DEKs under it (lazy re-encryption on next read is acceptable for Confidential-tier data; eager re-encryption is mandatory for Restricted-tier, per L07's rotation strategies), and force re-authentication for every service account that touched the compromised key.
5. **Notify (parallel with remediation — the regulatory clock starts at detection, not containment)** — Legal/compliance determines whether GDPR's 72-hour, HIPAA's 60-day, or applicable state-law breach-notification thresholds are triggered, based on the exposure assessment from step 3, and drafts the required notifications.
6. **Post-mortem (within 1 week)** — Blameless review; check whether a tighter crypto-period (L07) or stricter encryption-context binding would have shrunk the blast radius; update the runbook; schedule the next rehearsal.

The six numbered sections above (A-F) — scheme, mapping, key governance model with a real access policy, compliance table with gaps named, agility roadmap with dates, and a phased incident runbook — **are the artifact**: the org-level one-pager a staff engineer would actually hand to a new team lead, an auditor, or a VP asking "are we protecting customer data?"

## Pitfalls

**Classification with no enforcement teeth.** A spreadsheet that says "SSN = Restricted" changes nothing if nothing checks that a new microservice storing SSNs actually used the Restricted-tier controls before shipping. Classification only matters wired into the new-service checklist (workflow step 9) and, ideally, into automated scanning (e.g., a CI check or a data-discovery tool flagging PII-shaped columns without the expected KEK).

**Decentralized, ad-hoc key management.** Every team standing up its own KMS key, or worse, its own hand-rolled encryption with a key in an environment variable, is the single most common reason an org-wide program fails to actually be org-wide. It's also usually not malicious — it's what happens when the central path (this lesson's section C) doesn't exist yet or takes six sprint-weeks to provision, so teams route around it.

**Treating the compliance mapping as the source of truth instead of a report generated from it.** Building controls backwards from a specific audit question ("does encryption at rest satisfy this checkbox?") produces exactly the false-safe-harbor gap in the HIPAA row above: technically-true answers that don't close the actual risk. Compliance should read off the classification-and-control system, never drive its design.

**No crypto-agility, discovered only when a migration is forced.** A ciphertext format with no version tag, or a JWT library with the algorithm hardcoded, turns "we should move off this weak scheme" into a company-wide synchronized cutover under time pressure — usually after a CVE or an auditor finding, not before.

**A key-compromise runbook that's never been rehearsed.** The gap between "we have a document" and "we have a capability" only shows up during a tabletop exercise — missing IAM permissions, an on-call rotation that doesn't actually include anyone who can approve a KEK rotation, a legal team that's never seen the notification thresholds before. Find these in a drill, not during a real incident.

**Overclassifying everything as Restricted.** Feels safer, isn't. It produces classification fatigue (engineers stop trusting or applying the labels), overloads the Restricted-tier controls with data that didn't need them, and makes the KEKs that actually matter harder to monitor because they're drowning in low-value traffic.

**One company-wide KEK "for simplicity."** A single root key wrapping every DEK in the company means every compromise assessment (runbook step 3) has a blast radius of "everything," and every team's access requirements get OR'd together onto one key policy. Domain-scoped KEKs cost more setup and are worth it specifically because they bound the blast radius and let per-domain access control actually mean something.

**Confusing "compliant" with "secure."** PCI-DSS, HIPAA, and GDPR are floors, negotiated by committees years ago, not ceilings. A program built to exactly satisfy the compliance mapping and nothing more will pass an audit and still miss the log-pipeline-style gaps that L01 through L09 spend their entire depth on. The compliance mapping is the last section of this artifact for a reason — it's a report on a program, not the program's design goal.

## Terms used

- **Data classification tier** — a small, finite category (e.g., Public/Internal/Confidential/Restricted) assigned to a dataset based on objective harm/regulatory criteria, driving which controls apply.
- **Data owner / data steward** — the accountable role (usually the owning product/business team, not engineering alone) who makes the classification call for a dataset.
- **Key hierarchy** — the layered structure of a root of trust, domain/service-scoped KEKs beneath it, and per-record/per-tenant DEKs beneath those (generalizing L04's envelope encryption to an org-wide model).
- **Domain-scoped key** — a KEK whose access is limited by IAM policy to one functional area's services, bounding the blast radius of any single credential compromise.
- **Encryption context** — key-value metadata (e.g., `tenant_id`) bound to a KMS encrypt/decrypt call so a captured ciphertext or credential can't be replayed against a different tenant's data.
- **Crypto-agility** — the ability to change an algorithm, key size, or key without a synchronized, all-at-once migration across every consumer, usually achieved by versioning ciphertext metadata (L07).
- **CDE (cardholder data environment)** — the PCI-DSS-defined scope of systems that store, process, or transmit cardholder data; minimizing this scope (via tokenization, L08) is usually cheaper than securing it.
- **Safe harbor (HIPAA)** — the provision exempting a breach from mandatory notification if the exposed PHI was encrypted with a NIST-approved algorithm and the keys were not also compromised.
- **Article 32 / Article 17 (GDPR)** — the requirements for "appropriate technical measures" (encryption/pseudonymization) and the right to erasure, respectively; crypto-shredding (L07) is a recognized way to satisfy Article 17 without physically locating every copy.
- **RACI** — Responsible/Accountable/Consulted/Informed, a lightweight model for assigning cross-team ownership of the key governance program itself.
- **Tabletop exercise** — a rehearsed, simulated walkthrough of an incident runbook without a real incident, used to find gaps in the plan before they're found by an actual breach.
- **Blast radius** — how much data a single compromised key, credential, or copy exposes; the primary variable a key hierarchy and classification scheme are designed to minimize.

## Going deeper

**This lesson closes the loop on the whole guide** — it's the system view that L01 through L09 build toward:
- [L01 — Where Data Actually Lives — Rest, Transit, and Use](./L01-rest-transit-and-use.md): the per-field threat model this lesson generalizes into a company-wide classification scheme.
- [L02 — TLS and Encryption in Transit](./L02-tls-in-transit.md) and [L03 — Encryption at Rest](./L03-encryption-at-rest.md): the concrete controls behind the "Transit" and "At rest" columns of the control-mapping table.
- [L04 — Envelope Encryption and KMS for Application Data](./L04-envelope-encryption-and-kms.md): the KEK/DEK pattern this lesson scales from one application to a cross-team key hierarchy.
- [L05 — Field-Level vs Storage-Level Encryption](./L05-field-vs-storage-level.md): what backs the "Field-level" column for Restricted-tier data.
- [L06 — Secrets vs Keys — Two Objects, Two Lifecycles](./L06-secrets-vs-keys.md): why IAM-role-scoped key access, not shared secrets, is non-negotiable in the governance model.
- [L07 — Key Rotation and Lifecycle Management](./L07-key-rotation-and-lifecycle.md): the rotation strategy and crypto-shredding mechanism behind both the crypto-agility roadmap and the GDPR erasure row.
- [L08 — Tokenization and Data Minimization](./L08-tokenization-and-minimization.md): the reasoning behind removing PAN from scope entirely rather than encrypting it in place.
- [L09 — Encryption in Use and the Limits of the Model](./L09-encryption-in-use.md): the honest caveat that even a well-governed program still decrypts data into memory to use it — this lesson governs keys and classification, it doesn't close that gap.

**Existing corpus**:
- `../privacy-compliance-law/_index.md` — the deeper legal detail behind the PCI-DSS/HIPAA/GDPR mapping in this lesson's artifact; this lesson maps controls to regulation, that guide covers the regulation itself.
- `../secrets-management/_index.md` — for the credential/access-control half of the key governance model (how services authenticate to reach the KMS in the first place).
- `../threat-modeling/_index.md` — the general method behind naming attackers and blast radius, applied here at the org level instead of the single-field level from L01.
- `../aws/_index.md` — for KMS-specific mechanics (key policies, grants, encryption context) referenced in the key governance section.
- `../owasp-top-10/_index.md` — cryptographic failures and broken access control as the vulnerability classes this entire program exists to prevent at scale.
- `../postgresql/_index.md` and `../mongodb/_index.md` — where classification tiers actually attach to schema (column-level for Postgres, field-level for MongoDB documents).
- `../networking/_index.md` and `../security-headers/_index.md` — the transit-layer enforcement mechanics behind the "Transit" column holding true across every service, not just the public edge.
