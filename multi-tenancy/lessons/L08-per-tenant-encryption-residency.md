# Per-Tenant Encryption and Data Residency
> When "isolated" isn't enough — some tenants need cryptographic proof their data never left a boundary, and a guaranteed way to make it unreadable forever.

**Tier:** 8/10 - Per-Tenant Encryption and Data Residency | **Lesson handle:** `per-tenant-encryption-residency`

## Intuition

Every rung so far has been about *where* a tenant's data lives relative to other tenants' data: same row, same schema, same database, same server. This lesson is about two different questions that only show up once a big enough customer asks them:

1. "Can you *prove* that even your own engineers can't read our data?" — per-tenant and customer-managed encryption.
2. "Can you *prove* our data and the compute that touches it never leave Germany / Canada / the EU?" — data residency.

Neither of these is a natural consequence of good multi-tenant architecture. You can have a flawless `tenant_id` scoping story, airtight RLS, and a beautifully isolated silo tenant, and still fail both questions — because isolation between tenants and control over *where and under what keys* a single tenant's data sits are orthogonal concerns. A silo tenant on a single-region database still has all its data readable by any engineer with database credentials, and still physically sits wherever you put that database.

This is the lesson where multi-tenancy stops being purely an engineering isolation problem and starts being a compliance and trust problem with engineering consequences. The asks come from specific sources — enterprise procurement, GDPR/data-residency law, healthcare (HIPAA), finance, government contracts — and they show up as line items in a security questionnaire or an RFP, not as a bug report. Get this wrong and you don't get a support ticket, you get disqualified from the deal before anyone even talks to you.

The two techniques that answer these asks:

- **Per-tenant / customer-managed encryption keys (CMK)**, which give you (a) blast-radius containment if one key is compromised, and (b) a deletion mechanism — crypto-shredding — that doesn't require you to physically find and erase every copy of a tenant's data.
- **Data residency**, which pins a tenant's data (and often its compute) to a specific geographic or jurisdictional boundary, satisfying laws and contracts that require it.

## What's actually happening

### Why encryption-at-rest alone doesn't satisfy anyone

Every reputable cloud database already encrypts data at rest with a platform-managed key. That satisfies almost no enterprise security questionnaire beyond the first checkbox, because it doesn't answer the actual fear: *"if your database is compromised, or a rogue employee with prod access decides to look, is our data still safe?"*

Platform-managed encryption at rest protects against exactly one scenario: someone stealing the physical disk. It does nothing against a compromised application, a leaked database credential, or an internal actor with legitimate access — because the same system that encrypts the data also holds the key and decrypts it transparently on every read. The key and the data are, functionally, in the same trust boundary.

What enterprise buyers actually want is a stronger claim: a key *they* control, that you cannot use without their key being present, and that they can revoke.

### Per-tenant keys: what problem they solve and what they don't

The idea is simple to state: instead of one encryption key for the whole database, each tenant gets its own key (or key hierarchy), and only records belonging to that tenant are encrypted or decrypted with it.

This buys you two distinct things, and it's worth separating them because they get conflated constantly:

**1. Blast radius containment.** If one tenant's key is ever compromised (leaked, brute-forced, exfiltrated alongside a breach), only that tenant's data is exposed — not the whole database. This is a genuine, meaningful security property. Compare it to a single shared key: compromise that key and every tenant's data is readable, even if your `tenant_id` row-scoping was flawless. Per-tenant keys turn a company-wide breach into a single-customer incident.

**2. Crypto-shredding for deletion.** This is the bigger practical win and it's covered in its own section below — deleting a tenant's encryption key renders their data permanently unreadable without having to hunt down every physical copy, backup, and replica.

What per-tenant keys do **not** buy you: isolation from other tenants at the application or database layer. Keys are orthogonal to the isolation ladder. You can layer per-tenant encryption on top of shared tables (encrypt each row's sensitive columns with a key selected by `tenant_id`), on top of schema-per-tenant, or on top of database-per-tenant. It's a cross-cutting concern, not a rung.

A common trap: teams build per-tenant encryption and believe they've solved isolation. They haven't — a query missing a `WHERE tenant_id = ?` clause still leaks rows across tenants; it just leaks *encrypted* rows, which (depending on what layer decrypts them and when) may or may not actually protect anything. If your application layer holds the decryption key in memory and decrypts transparently on every read regardless of which tenant is asking, per-tenant encryption gives you zero protection against a scoping bug. The value only shows up if key selection is itself gated by verified tenant context — which puts you right back to Lesson 4's trusted-context problem, just one layer down.

### Key hierarchies: envelope encryption

Nobody hands out a raw, unique AES key per tenant and re-encrypts every value directly with it — key rotation and management at that granularity is unworkable. The standard pattern is **envelope encryption**, a two-level hierarchy:

- A **data encryption key (DEK)** actually encrypts the tenant's data. DEKs are cheap to generate, can be rotated per-table or per-time-period, and are themselves small enough to store encrypted alongside the data they protect.
- A **key encryption key (KEK)** — held in a key management service (KMS) — encrypts (wraps) the DEK. The KEK never leaves the KMS; every operation that needs to decrypt a DEK calls out to the KMS, which enforces access policy, logs the call, and can revoke access.

To read a tenant's encrypted field: fetch the wrapped DEK, call the KMS to unwrap it (using the tenant's KEK), use the unwrapped DEK to decrypt the field, then discard the plaintext DEK from memory. To write: generate or fetch the DEK, encrypt the field, store the ciphertext plus the wrapped DEK.

This is what makes "one key per tenant" operationally tractable: you're really managing one KEK per tenant in the KMS (a much smaller, much better-audited surface) while DEKs multiply freely underneath it.

```mermaid
flowchart TD
    A[Tenant data write] --> B{DEK exists for this record set?}
    B -->|No| C[Generate new DEK]
    B -->|Yes| D[Fetch wrapped DEK]
    C --> E[KMS wraps DEK with tenant's KEK]
    D --> F[KMS unwraps DEK with tenant's KEK]
    E --> G[Encrypt data with DEK]
    F --> G
    G --> H[Store ciphertext + wrapped DEK]
    F --> I[Every unwrap call is authorized + logged by KMS]
```
**Only the KMS ever touches a raw KEK; the application only ever handles DEKs, and only transiently.**

### Customer-managed keys (CMK / BYOK)

The strongest version of this story is when the *tenant* — not you — holds the KEK, typically in their own cloud account's KMS (AWS KMS, Google Cloud KMS, Azure Key Vault). This is usually called **customer-managed keys (CMK)** or **bring your own key (BYOK)**.

Why this matters to enterprise buyers specifically: it moves the trust boundary. With a vendor-managed key, the vendor can technically always decrypt the data (they hold both DEK and KEK infrastructure) — the customer is trusting the vendor's *policy*, not a technical barrier. With CMK, the customer's KMS logs and can refuse every unwrap request. If the customer revokes your access to their KMS key, your application immediately loses the ability to decrypt their data — not eventually, not after a data-deletion request works its way through a queue, but on the next API call. This gives the customer a real, self-service kill switch, which is precisely what makes CMK a checkbox on so many enterprise and government procurement forms.

The operational cost is real: every decrypt now depends on a network call to infrastructure you don't control, in an account you don't own, that the customer can misconfigure, rate-limit, or accidentally lock you out of. You need to handle KMS unavailability, permission drift, and key rotation events as first-class failure modes, not edge cases — because when the customer's KMS call fails, their entire tenant's read/write path fails with it.

> **Common misconception:** "We encrypt everything at rest, so we already support customer-managed keys." Encryption at rest with a platform key and encryption with a customer-controlled key are different trust models, not different settings of the same feature. The first protects against disk theft; the second gives the customer a functioning kill switch over their own data. Enterprise security reviewers ask specifically which one you have, and conflating them in a sales conversation is how you lose credibility mid-deal.

### Crypto-shredding: deletion without deletion

Here's the underrated payoff of per-tenant keys. Actually deleting a tenant's data — every row, every backup, every replica, every search index entry, every cache, every log line that captured a payload — is extraordinarily hard to do completely and *provably*. Backups in particular are often immutable for a retention window; you cannot selectively edit a nightly snapshot to remove one tenant's rows.

**Crypto-shredding** sidesteps this: if every byte of a tenant's data was encrypted with a key unique to that tenant, and you destroy that key, the data is permanently unreadable — everywhere it exists, including old backups you can't otherwise touch — without needing to physically locate and erase each copy. Destroying one small key object achieves the same practical outcome as finding and wiping every replica of potentially terabytes of data.

This is why per-tenant encryption is introduced in the same breath as "compliance-driven isolation": it's frequently *the* mechanism that makes a "delete all our data within 30 days" contractual clause achievable at all, especially for a system with immutable backups or a data lake that isn't easily mutated.

Two caveats that matter in practice:

- Crypto-shredding proves the data is unreadable, not that the ciphertext bytes are gone. If a contract or regulation requires physical erasure of bytes (not just unreadability), you still need a separate purge process — crypto-shredding buys you time and a strong interim guarantee, it doesn't replace an eventual real delete.
- It only shreds what was actually encrypted with that key. Any tenant data that leaked into a shared structure encrypted with a different key — a shared search index, an analytics warehouse, an error-tracking tool that captured request payloads — survives the shred untouched. This is the same lesson from Tenant-Scoped Everything (Lesson 6) recurring at the crypto layer: if your key scoping doesn't cover a subsystem, that subsystem is a gap in your deletion guarantee, not just your isolation guarantee.

### Data residency: pinning data and compute to a jurisdiction

Data residency is a different axis entirely: not "who can decrypt this" but "which physical/legal jurisdiction is this data allowed to sit in, and where is it allowed to be processed."

Drivers are concrete and external, not architectural preferences:

- **Law**: GDPR doesn't strictly forbid moving EU personal data elsewhere, but it imposes real constraints (adequacy decisions, standard contractual clauses) that many customers would rather avoid entirely by just keeping data in-region. Other jurisdictions (parts of finance, government, health, and several countries' data-protection regimes) go further and mandate in-country storage or processing for specific categories of data.
- **Contract**: a large customer's own compliance obligations get contractually pushed down onto you — "customer data must remain in the EU" as a clause in the MSA.
- **Sales**: residency guarantees are sometimes the deciding factor in a competitive enterprise deal, independent of any specific legal requirement.

Residency has two distinct scopes that are easy to conflate:

1. **Data-at-rest residency** — the tenant's database, backups, object storage, and search indexes physically live in the required region.
2. **Data-in-processing residency** — the application servers, background job workers, and any third-party APIs (LLM calls, email providers, analytics) that *touch* the tenant's data while processing a request are also confined to the region. This is the one teams miss: it's easy to pin a database to `eu-west-1` and forget that a background job worker in `us-east-1` still reads from it, or that an error-tracking SDK ships stack traces (which may contain payload data) to a US-based vendor.

Data-in-processing residency is materially harder than data-at-rest residency, because it means your entire request path — not just your storage layer — needs region-awareness: routing, worker pools, and even which third-party integrations are permitted, all keyed off which region a tenant is pinned to.

```mermaid
flowchart TD
    Req[Incoming request] --> Ctx[Resolve tenant + tenant.region]
    Ctx --> Route{Region check}
    Route -->|EU tenant| EUStack[Route to EU app servers,\nEU database, EU job workers,\nEU-only third-party APIs]
    Route -->|US tenant| USStack[Route to US app servers,\nUS database, US job workers]
    EUStack --> EUOnly[No fallback to US region\non EU-stack failure]
```
**Residency has to be enforced at every hop a request takes, not just at the database — a US fallback path on EU-stack failure silently breaks the guarantee.**

The architectural cost of real data-in-processing residency is high — it usually means a genuinely regionalized deployment (separate app-server fleets, separate job queues, separate vendor configuration per region), not a flag on a database connection string. This is exactly why it's grouped in this lesson under "compliance-driven isolation" rather than under the isolation ladder in Lesson 3: it's not chosen for cost or blast-radius reasons, it's chosen because a specific tenant's contract or a specific law requires it, and the bill for it is paid in deployment complexity, not just infrastructure spend.

| Concern | Encryption (per-tenant / CMK) | Data residency |
|---|---|---|
| Question it answers | "Can you read our data without our permission?" | "Where does our data physically sit and get processed?" |
| Primary driver | Security posture, breach containment, deletion guarantee | Law (GDPR, sector regs) and contract |
| Cost to implement | Key management infrastructure (KMS, envelope encryption), added latency per decrypt | Full regional deployment topology, region-aware routing |
| Failure mode if wrong | Cross-tenant or unauthorized read; failed deletion (data survives "delete") | Regulatory violation, breached contract clause |
| Granularity | Per-tenant (key) | Per-tenant (region assignment) |
| Orthogonal to isolation ladder? | Yes — layers on top of any rung | Yes — but usually forces database-per-tenant or similar per region |

### How residency interacts with the isolation ladder

A tenant that requires strict data residency effectively forces at least a schema-per-tenant or database-per-tenant posture *within that region* — because a shared, single-region table can't selectively keep one tenant's rows in Frankfurt and another's in Virginia. In practice, residency requirements are one of the most common real-world reasons a team ends up supporting multiple isolation levels simultaneously (recall Lesson 3): most tenants stay on the cheap shared-table rung, but the subset with residency or CMK requirements get pushed to their own schema or database, physically located in their required region. That migration — moving a specific tenant to a different isolation level and/or region without downtime — is exactly the subject of the next lesson.

## The workflow (copy this)

A practical sequence for adding per-tenant encryption and/or residency to an existing multi-tenant system, assuming you're retrofitting rather than starting greenfield:

1. **Classify what actually needs protecting.** Not every column needs per-tenant encryption — apply it to genuinely sensitive fields (PII, health data, financial data, free-text content) rather than blanket-encrypting every table, which multiplies KMS calls and latency for no benefit on, say, a `created_at` timestamp.
2. **Choose your key model per requirement tier.** Decide, per tenant tier or per contractual requirement, whether they get: platform-managed encryption (default), vendor-managed per-tenant keys (mid-tier compliance ask), or customer-managed keys / BYOK (top-tier enterprise ask). Don't build CMK for every tenant by default — it's expensive and most tenants don't need it.
3. **Stand up envelope encryption.** Pick a KMS (cloud-native ones are the default choice — they're already where your infrastructure lives). Wire DEK generation, wrapping, and unwrapping into your data-access layer, ideally at the same enforced layer that already does tenant scoping (Lesson 5) — key selection should be driven by the same trusted tenant context, not a second, separately-fallible lookup.
4. **Build the crypto-shred path as part of offboarding, not as an afterthought.** When a tenant is deleted, destroying their DEK/KEK must be a tracked, verifiable step in the same lifecycle process covered in the next lesson — not a manual "someone remembers to revoke the key" step.
5. **Inventory every place a tenant's data physically or transiently lands.** Database, backups, search index, cache, object storage, logs, error trackers, analytics pipelines, third-party API calls (this is the same inventory from Lesson 6 — reuse it). For residency, every entry on that list needs a region answer. For encryption, every entry needs a "does this bypass our key" answer.
6. **Implement region-aware routing if residency is required.** Tenant context (Lesson 4) needs to carry a region field; routing, job dispatch, and third-party vendor selection all need to branch on it, with no silent fallback to a different region on failure.
7. **Get this audited, not just tested.** For CMK and residency claims specifically, enterprise customers and regulators expect a paper trail — SOC 2 reports, penetration test results, or a formal audit — not just "we wrote tests." Testing proves it works today; audits are what the customer actually asks for.

## Produce the artifact

Write a **one-page "Encryption & Residency Decision Matrix"** for your system (real or the one you're studying), covering:

1. **Tiers**: define 2-3 tenant tiers (e.g., Standard, Enterprise, Regulated) and what encryption model each gets (platform-managed / vendor per-tenant key / CMK).
2. **Key hierarchy diagram**: sketch your envelope encryption flow — what's the DEK, what's the KEK, where does the KMS live, and who (you or the customer) controls the KEK at each tier.
3. **Crypto-shred trigger**: name the exact event that destroys a tenant's key (offboarding step, specific API call, specific person/role who can trigger it) and what "verified" looks like — a log entry, an audit record, a customer-visible confirmation.
4. **Residency inventory**: a table listing every subsystem that touches tenant data (mirror Lesson 6's list) with a column for "region-pinned? yes/no" and, for "no," a one-line justification for why that's acceptable.
5. **One gap you'd have today** if an enterprise prospect asked for CMK or EU residency tomorrow — the honest answer, not the aspirational one.

This artifact is deliberately the shape of what actually gets asked for in a security questionnaire or RFP — writing it forces you to discover the gaps before a prospect's security team does.

## Pitfalls

- **Treating platform-managed encryption-at-rest as equivalent to per-tenant or customer-managed keys.** They answer different threat models; conflating them in a security questionnaire response is a credibility problem, not just an inaccuracy.
- **Application-layer decryption that ignores tenant context.** If your app holds a key and decrypts on any read regardless of which tenant is asking, per-tenant encryption provides zero protection against a scoping bug — the value only exists if key selection is gated by the same trusted tenant context as everything else.
- **Believing crypto-shredding equals physical deletion.** It makes data unreadable; if a contract or law demands byte-level erasure, you still owe a separate purge. Don't overstate what crypto-shredding proves.
- **Forgetting subsystems when computing the crypto-shred blast radius.** Data copied into a shared search index, analytics warehouse, or logging pipeline under a different key survives the shred untouched — exactly the Tenant-Scoped Everything gap, recurring at the crypto layer.
- **Pinning the database to a region and calling residency done.** Background workers, third-party API calls (especially LLM providers, email, analytics, and error trackers), and any cross-region fallback path routinely leak data out of the required region while the database itself stays compliant.
- **Building CMK/BYOK for every tenant by default.** It adds real latency (a KMS round-trip on every decrypt) and real failure modes (customer misconfigures or revokes access, and their whole tenant goes down). Reserve it for the tier that actually needs it and contracted for it.
- **No tested plan for KMS unavailability.** When a customer's own KMS is unreachable or a key is accidentally revoked, that tenant's read/write path fails. Decide in advance whether that's a hard failure (correct, arguably) or whether you need graceful degradation — and test it, don't discover it during an incident.
- **Silent cross-region fallback on outage.** A well-intentioned "if EU region is down, serve from US as a fallback" breaks a residency guarantee the instant it fires, often invisibly, because the system stays "up" from the user's perspective while violating the contract underneath.
- **Assuming residency requirements only affect storage.** Processing residency (which region the compute touches the data in) is usually the harder, more expensive half, and it's the half most commonly missed.

## Terms used

- **Envelope encryption**: a two-level key scheme where a data encryption key (DEK) encrypts the actual data, and a key encryption key (KEK) — held in a KMS — encrypts the DEK, so the KEK itself never has to leave secure key-management infrastructure.
- **DEK (data encryption key)**: the key that directly encrypts tenant data; cheap to generate and rotate.
- **KEK (key encryption key)**: the key that wraps/unwraps DEKs; typically long-lived, stored and used only inside a KMS.
- **KMS (key management service)**: infrastructure (often cloud-provider-native) that stores KEKs, enforces access policy on unwrap requests, and logs every access.
- **CMK / BYOK (customer-managed key / bring your own key)**: a model where the tenant, not the vendor, holds the KEK (usually in their own cloud account), giving them a real, self-service revocation kill switch.
- **Crypto-shredding**: rendering data permanently unreadable by destroying the encryption key that protects it, instead of (or in addition to) physically deleting every copy of the data.
- **Data residency**: the requirement that a tenant's data, and sometimes the compute that processes it, remain within a specific geographic or legal jurisdiction.
- **Data-in-processing residency**: the (harder) requirement that the servers and third-party services actually touching a tenant's data during processing — not just where it's stored — stay within the required region.
- **Blast radius**: the scope of what's exposed if a specific security control fails — per-tenant keys shrink the blast radius of a key compromise from "every tenant" to "one tenant."

## Going deeper

- Look up your cloud provider's envelope-encryption and KMS documentation (AWS KMS, Google Cloud KMS, Azure Key Vault) for the exact API shape of wrap/unwrap calls and their audit-logging guarantees — the concepts here are provider-agnostic but the implementation details (grant models, key policies, cross-account access for CMK) are provider-specific and worth reading firsthand rather than trusting a summary.
- Read GDPR's actual text on international data transfers (Chapter V) rather than secondhand summaries — the legal requirement is more nuanced than a blanket "EU data must stay in the EU," and knowing the real mechanism (adequacy decisions, standard contractual clauses) will make you a better engineering partner to your compliance team.
- Look into how major SaaS vendors document their "data residency" and "customer-managed encryption keys" enterprise tiers publicly — these are usually described in security/trust-center pages and give a good sense of how this is packaged as a product tier, not just a technical feature.
- Study SOC 2 and ISO 27001 at a high level to understand what an auditor actually checks for encryption key management — it will clarify why "we wrote a test for it" doesn't satisfy an enterprise security review the way an auditable process does.

## Check yourself

1. Why does encryption-at-rest with a platform-managed key fail to satisfy most enterprise security questionnaires, even though the data genuinely is encrypted?
2. What two distinct benefits do per-tenant encryption keys provide, and why is it a mistake to assume they also provide tenant isolation at the application layer?
3. Explain crypto-shredding in one sentence, and name one thing it does *not* guarantee.
4. Why is data-in-processing residency harder to achieve than data-at-rest residency? Give a concrete example of a subsystem that's easy to forget.
5. Why does a strict data-residency requirement usually force a tenant onto a higher rung of the isolation ladder (schema- or database-per-tenant), even if that tenant would otherwise be fine on shared tables?

<details><summary>Answers</summary>

1. Because it protects against only one threat — physical disk theft — and does nothing against a compromised application, a leaked credential, or an internal actor with legitimate database access. The key and the data are effectively in the same trust boundary, so the vendor can always decrypt; the customer is trusting policy, not a technical barrier. Enterprise reviewers are asking about that stronger threat model, not "is it encrypted at all."
2. (a) Blast-radius containment — if one tenant's key is compromised, only that tenant's data is exposed, not the whole database; (b) crypto-shredding — deleting a tenant's key makes their data unreadable everywhere without physically finding and erasing every copy. It's a mistake to assume isolation because keys are orthogonal to isolation: a query missing its tenant filter still leaks rows across tenants, and if the application transparently decrypts on any read regardless of who's asking, per-tenant keys add no protection against that bug.
3. Crypto-shredding is destroying a tenant's unique encryption key so their data becomes permanently unreadable everywhere, including places you couldn't otherwise easily erase (like immutable backups). It does not guarantee the ciphertext bytes themselves are physically deleted — if a contract or law demands actual byte erasure, a separate purge process is still required.
4. Because processing residency requires every piece of compute that touches the data — application servers, background job workers, third-party API calls — to also be confined to the region, not just the storage layer. It's easy to pin a database to a region and forget that a background worker in another region reads from it, or that an error-tracking/logging SDK ships payload data to a vendor outside the required region.
5. Because a single shared table in one region can't selectively keep one tenant's rows in one jurisdiction and another tenant's rows in a different one — residency requires a physical location per tenant, which a shared table can't express. So the tenant with the residency requirement gets moved to their own schema or database, physically located in the required region, while other tenants stay on the cheaper shared rung.

</details>

## TL;DR

- Isolation (the ladder) and encryption/residency are orthogonal: you can have great tenant isolation and still fail a security questionnaire on encryption control or residency.
- Platform-managed encryption-at-rest ≠ per-tenant keys ≠ customer-managed keys (CMK/BYOK) — each answers a progressively stronger version of "can you read our data without permission," and enterprise buyers usually want the strongest one.
- Envelope encryption (DEK encrypts data, KEK in a KMS wraps the DEK) is the standard, tractable way to manage per-tenant keys at scale.
- CMK/BYOK moves the KEK into the customer's own KMS, giving them a real, self-service revocation kill switch — at the cost of your app now depending on infrastructure you don't control.
- Per-tenant encryption only protects against scoping bugs if key selection is gated by the same trusted tenant context as everything else — it's not a substitute for correct row-level scoping.
- Crypto-shredding (destroying a tenant's key) is often the only practical way to honor a "delete our data" clause against immutable backups — but it proves unreadability, not byte-level erasure.
- Data residency has two scopes: data-at-rest (where it's stored) and data-in-processing (where it's computed on) — the second is harder and far more commonly forgotten.
- A strict residency requirement usually forces that tenant onto a higher isolation rung (schema- or database-per-tenant) even if the rest of your base stays on shared tables.
- Don't build CMK or full residency for every tenant by default — reserve it for the tier that's actually contracted for it; it adds latency and new failure modes.
- These features get validated by security questionnaires, audits (SOC 2, ISO 27001), and contracts — not just your own test suite, so build the auditable trail alongside the mechanism.
