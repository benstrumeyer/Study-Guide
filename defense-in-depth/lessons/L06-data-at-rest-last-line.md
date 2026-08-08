# L06 — Data at Rest: The Last Line

## Intuition

Run this thought experiment on your own system: an attacker has beaten the WAF (L03), forged a valid-looking internal call past your API boundary (L04), and found a business-logic hole that lets them issue a raw query against your primary database (L05). Every layer above data storage has now failed. What do they actually walk away with?

For most systems the honest answer is: everything, in plaintext, instantly. Names, emails, SSNs, health records, payment tokens, password hashes if you're using a fast hash — all of it, readable the moment the `SELECT *` returns. That's the failure mode this lesson exists to prevent. Data at rest is the layer with no layer behind it. If it's plaintext and the attacker has a live connection, the breach is total and instantaneous — there is no L07, L08, or L09 that un-reads a row that was already returned.

Contrast that with LastPass's 2022 breach. An attacker used a stolen engineer credential to reach cloud storage and exfiltrated a full copy of customer password vaults — a worse starting position than most breaches, because they got the actual backup files, not just query access. But for users with a strong master password and a modern PBKDF2 iteration count, the vault contents were still, functionally, safe: the encryption key was derived from a secret (the master password) that never left the user's device and was never stored anywhere LastPass could hand over, even under compulsion. The attacker got ciphertext. For users on old accounts with LastPass's earlier low default iteration count, or with weak/reused master passwords, offline cracking became feasible over time, and real losses followed. Same breach, same exfiltrated blob, wildly different outcome — the difference was entirely in what the data-at-rest layer had been designed to withstand.

That's the frame for this whole lesson: **data-at-rest-as-last-line** isn't "turn on encryption because compliance says so." It's the deliberate design decision that answers one question in advance: *when every layer above this one has failed — not if, when — what does the attacker actually get?* If your honest answer today is "the plaintext," you don't have a last line. You have a filing cabinet with a very elaborate front door and no lock on the drawer.

## What's actually happening

Every layer covered so far in this guide (L02–L05) works by trying to stop the attacker from reaching the data. Data-at-rest controls are different in kind: they assume the attacker *has* reached the data — via SQL injection, a stolen credential, a misconfigured backup, a leaked snapshot, a rogue insider, a subpoena to the wrong party — and ask what's still true after that. There are two independent tools for this, and conflating them is the most common mistake in this layer:

**1. Encryption** changes what "reaching the data" means. It doesn't stop access; it makes access insufficient.

**2. Least-privilege access control at the data layer itself** limits *who and what* can reach data in the first place, even after every layer above has been bypassed — a database role is itself a trust boundary (L04's principle, re-applied one hop further in).

These stack, and you generally want both, sized differently per field. A useful way to see the layers of encryption specifically, because "we encrypt at rest" is a sentence that means at least four different things depending on which layer you mean:

| Encryption layer | What it actually protects against | What it does NOT protect against |
|---|---|---|
| **Disk/volume encryption** (LUKS, EBS encryption, encrypted EBS snapshots) | Someone stealing the physical disk, or an unauthorized party reading raw block storage/snapshots outside the running instance | Any live query through the database engine — the OS decrypts transparently for any process with filesystem access |
| **TDE — Transparent Data Encryption** (SQL Server TDE, Oracle TDE, RDS/Aurora encryption-at-rest) | Someone copying the raw database files or an unencrypted backup off disk | A valid database connection — the engine decrypts transparently for any authenticated query, same as disk encryption but scoped to the DB engine |
| **Column/field-level encryption** (pgcrypto, application-managed AES, a KMS-backed encryption library) | A user or process with `SELECT` access to the table but no access to the decryption key — including a DBA, a read replica consumer, or an attacker with valid SQL access | Nothing, if the app that holds the decryption key is itself compromised — this is the layer that survives a DB breach but not an app-tier breach |
| **Client-side / zero-knowledge encryption** (encrypt before it ever leaves the user's device, as LastPass vaults do) | The service provider itself, including its own compromised infrastructure, its own malicious insiders, and legal compulsion against the provider | Nothing, if the client device or the user's derived key (weak master password) is itself compromised |

Notice the pattern moving down that table: each layer protects against a strictly narrower set of parties, but the protection gets strictly stronger against the parties it does cover. TDE is a compliance checkbox that stops literally nobody with a database password. Column-level encryption is what stops the DBA, the read-replica pipeline, and — critically — the attacker who got in through L05's application-logic hole and is now issuing authenticated SQL. That's usually the actual threat model that matters, which is why "we have encryption at rest" (meaning TDE) gives false confidence: it answers a question nobody was asking (disk theft) and doesn't touch the one that matters (a live, authenticated, malicious query).

The second half of this layer — least-privilege data access — is the structural control (L01's vocabulary) that field-level encryption is the compensating control for. A database role scoped to `SELECT` on three columns of one table literally cannot read a fourth column or a different table; there's no code path to bypass, because the grant doesn't exist. This matters because encryption alone, without access control, just moves the single point of trust from "the network path" to "whoever holds the key" — if every service that can query the table also unconditionally holds the decryption key, you've re-created L01's single point of trust one layer down, just with extra steps.

Column grants scope *which fields* a role can see; **row-level security (RLS)** scopes *which rows*, and it matters in exactly the multi-tenant shape most SaaS systems have. Without it, "the app's DB user can read the `invoices` table" means it can read every tenant's invoices — the row-level authorization check lives entirely in application code (a `WHERE tenant_id = ?` someone has to remember to add to every query), which is the same "hope the code remembers" failure mode L01 calls out for structural vs. compensating controls. RLS moves that check into the database engine itself, so a query that omits the filter fails closed instead of leaking cross-tenant:

```sql
ALTER TABLE invoices ENABLE ROW LEVEL SECURITY;

CREATE POLICY tenant_isolation ON invoices
    USING (tenant_id = current_setting('app.current_tenant')::uuid);

-- The app sets this once per connection/session, from a value it
-- derived from the authenticated request — not from client input:
SET app.current_tenant = '3f2e...';

-- Any query issued on this connection, even a bug that forgets the
-- WHERE clause, is silently filtered to one tenant's rows by the
-- engine itself:
SELECT * FROM invoices;  -- returns only tenant 3f2e...'s rows, always
```

This is the same "structural, not compensating" property field-level encryption has: a query that should only see one tenant's rows *cannot* see another's, not because the application remembered to filter, but because the database enforces it independent of the query text. Pair RLS (which rows) with column grants (which fields) and you get a role that's scoped on both axes — which is what "least-privilege" actually means at the data layer, not just "a role that isn't superuser."

To make the "what does each attacker actually get" question concrete before you write your own artifact, here's how the controls in this lesson map onto distinct attacker positions:

| Attacker position | Disk/volume encryption only | + TDE | + column-level encryption (key in KMS) | + least-privilege role + RLS |
|---|---|---|---|---|
| Steals a physical disk or unencrypted snapshot | Blocked | Blocked | Blocked | Blocked |
| Downloads an unencrypted backup file | Exposed (files are plaintext once off the encrypted volume) | Blocked | Blocked | Blocked |
| Gets a live `SELECT *` via a superuser/god DB credential | Exposed | Exposed | Sensitive columns still ciphertext; everything else plaintext | Sensitive columns still ciphertext; row scope depends on RLS in force for that role |
| Gets a live query via a narrowly-scoped app service role (e.g., reporting) | Exposed | Exposed | Sensitive columns still ciphertext | Sensitive columns not even in the grant; other tenants' rows not visible at all |
| Compromises the one service that holds both DB creds *and* KMS decrypt permission | Exposed | Exposed | Exposed (this is the real remaining risk) | Exposed for that role's row/column scope only |

Read the bottom-right cell carefully: no combination of controls in this lesson eliminates risk entirely — it narrows the set of attacker positions that yield plaintext down to "the one service that's supposed to be able to decrypt this, compromised specifically." That's the honest ceiling for this layer, and naming it explicitly (rather than implying "we're encrypted, we're safe") is what the artifact in this lesson requires.

Finally, this lesson introduces — deliberately at low weight, because L10 owns it — the idea of **risk-based-layer-budgeting**: you do not give every field the same number of controls. Encrypting a user's display name at the column level, with a KMS round-trip on every read, is real engineering cost (query performance, indexing loss, key-rotation logistics) spent on a field that leaks essentially no risk if read. Leaving a Social Security number as a plain `varchar` because "the whole database is already behind TDE" spends zero extra effort protecting the one field where a breach is genuinely catastrophic (identity theft, regulatory fines, mandatory breach disclosure). The question this lesson's artifact forces you to answer — "what does an attacker who reaches raw disk/DB actually get?" — is precisely the question that tells you where you *underspent* and where you *overspent*. That answer is the seed of L10's full org-wide budgeting exercise.

## The workflow

**Step 1 — Classify the data, not the table.**
Sensitivity lives at the field level, not the table level. A `users` table typically has a mix: `display_name` (low sensitivity — an attacker reading it causes minor embarrassment at worst), `email` (medium — enables phishing/credential-stuffing at scale), `ssn` or `date_of_birth` (high — enables identity theft, regulated under most privacy law), `password_hash` (already a one-way transform, different problem), `payment_token` (should never be raw PAN in the first place — that's what PCI scope reduction via tokenization is for). Write this out per table before touching any control. If you can't produce this list, you can't do Step 2 correctly.

**Step 2 — Set the encryption baseline, then add field-level encryption only where the classification demands it.**
Baseline: disk/volume encryption and TDE (or your managed DB's equivalent, e.g., RDS `StorageEncrypted: true`) should be on for everything, everywhere, by default — it's cheap, it's transparent to the application, and it closes the "stolen backup" and "leaked snapshot" failure modes for free. Then layer field-level encryption *only* on the fields Step 1 flagged high-sensitivity. Don't encrypt `display_name`; do encrypt `ssn`.

**Step 3 — Design key management as a separate trust boundary from the data itself.**
The single most common failure in this whole layer is storing the key next to the ciphertext — in the same database, in an environment variable checked into the same repo as the app that queries the table, or in a config file on the same host as the DB. Use envelope encryption: a Key Encryption Key (KEK) lives in a KMS (AWS KMS, GCP Cloud KMS, HashiCorp Vault) that the database itself has zero access to; the KEK encrypts per-record or per-field Data Encryption Keys (DEKs); the DEK (or the KEK reference) is what's stored alongside the ciphertext. The database engine, and anyone with only DB credentials, can read ciphertext all day and get nothing, because decrypting requires a separate authenticated call to the KMS that the DB itself cannot make.

The KMS key policy is where you actually enforce "the database has zero access to the key" — write it explicitly rather than assuming it, because the default policy on most managed KMS offerings grants decrypt to the whole account:

```json
{
  "Sid": "AllowOnlyTaxFormServiceToDecrypt",
  "Effect": "Allow",
  "Principal": { "AWS": "arn:aws:iam::123456789012:role/tax-form-svc" },
  "Action": "kms:Decrypt",
  "Resource": "*",
  "Condition": {
    "StringEquals": { "kms:EncryptionContext:field": "customers.ssn" }
  }
}
```

The `EncryptionContext` condition is doing real work here: even a role that legitimately has `kms:Decrypt` on this key elsewhere cannot use it to decrypt a *different* field's DEK unless the encryption context matches, which stops a compromised-but-legitimate caller from using its own valid grant outside its intended scope — the same "structural, not just documented" property as a database column grant.

```mermaid
sequenceDiagram
    participant App as Tax Form Service
    participant KMS
    participant DB as Postgres

    App->>KMS: decrypt request, encryption context field=customers.ssn
    KMS-->>App: plaintext DEK, held in memory only
    App->>DB: SELECT ssn_encrypted FROM customers WHERE id = :id
    DB-->>App: ciphertext bytes
    App->>App: pgp_sym_decrypt(ciphertext, DEK)
    Note over App: DEK never persisted and never sent to the DB,<br/>discarded once this request completes
```

*Envelope encryption means the database and any caller with only DB credentials never see plaintext or the key — decrypting requires a separate, auditable round trip to the KMS.*

**Step 4 — Apply least-privilege roles at the data-access layer, scoped to the actual caller, not to "the app."**
Most systems have exactly one database credential, shared by every service, with broad `SELECT`/`INSERT`/`UPDATE` on every table — the data-layer equivalent of L01's single point of trust. Instead, scope roles to what each caller actually needs: a reporting service gets a read-only role on the columns it aggregates (not `ssn`, not `payment_token`); a support tool gets a role that can read `email` and `display_name` but not `ssn`; the one service that legitimately needs to decrypt `ssn` (say, a tax-form generator) gets its own narrowly-scoped role and its own KMS grant, distinct from every other service's.

**Step 5 — Write down what the attacker actually gets.**
This is the artifact. For each sensitivity tier from Step 1, write the sentence: "an attacker with [raw disk access / a stolen DB backup / valid SQL credentials at role X] gets [ciphertext they cannot decrypt / plaintext / nothing, table doesn't exist for that role]." This sentence is the actual security property you're claiming, and it's falsifiable — which is the entire point of writing it down instead of just enabling a checkbox.

## Produce the artifact

Build both halves. Pick one real table from your own system (or the running defense-in-depth example database) that has at least one genuinely sensitive field.

**Part 1 — a concrete data-at-rest control.** Two options; pick whichever fits your stack, or do both:

*Option A: Column-level encryption with pgcrypto (Postgres), key held outside the DB.*

```sql
-- The DB never sees the plaintext key. The app fetches the DEK from KMS
-- per-request and passes it in only for the duration of the query.
CREATE EXTENSION IF NOT EXISTS pgcrypto;

CREATE TABLE customers (
    id            uuid PRIMARY KEY DEFAULT gen_random_uuid(),
    display_name  text NOT NULL,               -- low sensitivity: plaintext
    email         text NOT NULL,                -- medium: plaintext + app-level access logging
    ssn_encrypted bytea NOT NULL,                -- high: ciphertext at rest
    created_at    timestamptz DEFAULT now()
);

-- Write path (app holds the DEK for this request only, fetched from KMS):
INSERT INTO customers (display_name, email, ssn_encrypted)
VALUES (
    'Jane Doe',
    'jane@example.com',
    pgp_sym_encrypt('123-45-6789', :dek)   -- :dek supplied by app, never persisted
);

-- Read path — requires the same DEK, fetched fresh from KMS by an
-- authorized caller. A caller without KMS access can SELECT the row
-- and get only unreadable bytes back.
SELECT display_name, email, pgp_sym_decrypt(ssn_encrypted, :dek) AS ssn
FROM customers
WHERE id = :id;
```

*Option B: A least-privilege database role scoped to one table.*

```sql
-- Reporting service: aggregates signups by day. Never needs SSN, never
-- needs write access, never needs any other table.
CREATE ROLE reporting_svc LOGIN PASSWORD :'reporting_pw';

GRANT SELECT (display_name, created_at) ON customers TO reporting_svc;
-- Note: ssn_encrypted is NOT in the column list. reporting_svc
-- physically cannot SELECT it — not "shouldn't", cannot. Attempting
-- SELECT ssn_encrypted FROM customers as reporting_svc raises
-- "permission denied for column ssn_encrypted".

REVOKE ALL ON ALL TABLES IN SCHEMA public FROM reporting_svc;
GRANT SELECT (display_name, created_at) ON customers TO reporting_svc;
```

If you're on a managed store without column-level grants (e.g., DynamoDB, Mongo), the equivalent is a separate IAM role/service account per caller, scoped via resource policy to specific fields via a projection, or split the sensitive field into a physically separate table/collection with its own, tighter access policy — the structural point is identical: the caller that doesn't need the sensitive field should have no code path to read it, not just an app-level convention not to ask for it.

**Part 2 — the written statement.** For the table you chose, fill this in for real, matching your actual controls (not aspirational ones):

```
Table: customers
Field: display_name        | Control: TDE only               | If attacker reaches raw disk: reads plaintext (accepted risk — low sensitivity)
Field: email                | Control: TDE + access logging   | If attacker reaches raw disk: reads plaintext (accepted risk — logged reads flag anomalies, L09)
Field: ssn_encrypted        | Control: TDE + pgcrypto column encryption, DEK in KMS, never persisted | If attacker reaches raw disk: gets ciphertext bytes only, undecryptable without a live, audited KMS call
Field: ssn_encrypted        | If attacker reaches DB with reporting_svc credentials: column not in grant, query fails with permission denied — never sees ciphertext or plaintext
Field: ssn_encrypted        | If attacker compromises the one service holding both DB creds AND KMS decrypt permission: gets plaintext SSN (this is the actual remaining risk — named explicitly, not hidden)
```

That last line matters as much as the encrypted ones — the point of the artifact is to be honest about where the last line still has a hole, not to declare victory. A last line that claims to stop everything without naming its own remaining weak point isn't credible.

## Pitfalls

**Mistaking TDE/disk encryption for the whole job.** "We have encryption at rest" almost always means TDE in the compliance-audit sense, and TDE stops precisely one attacker: someone who steals the physical disk or an unencrypted backup file. It does nothing against SQL injection, a stolen app credential, or an over-permissioned service account — which are the actual common breach paths. If your threat model is "attacker gets a live authenticated connection," TDE alone gives zero additional protection over having no encryption at all.

**Storing the key next to the ciphertext.** Encrypting a column and then storing the key in the same database (a `secrets` table), the same config file the app reads on boot, or the same repo as the schema migration that created the column, collapses the whole control back to plaintext-equivalent — anyone who reaches one reaches the other. The key must live in a system the data store itself has no access to.

**Encrypting fields you can't query anymore.** Field-level encryption (especially non-deterministic encryption, which you should default to) breaks `WHERE email = ?`, indexing, and joins on that column. Teams that encrypt first and discover this second often respond by weakening the encryption (deterministic mode, which leaks equality patterns) or building a parallel searchable-plaintext index that quietly defeats the point. Decide up front which fields need to be queried and which only need to be *displayed*, and only encrypt the latter with strong (non-deterministic) schemes; for fields that must be searched, consider hashing a normalized value into a separate indexed column instead of weakening the encryption itself.

**One shared "god" database credential for every service.** The most common real-world state: a single Postgres user with full read/write on every table, used by the API, the reporting job, the admin tool, and the nightly export script alike. This is L01's single point of trust, relocated to the data layer — compromise any one of those four callers and you have full database access, encryption or not (since most of those callers also need to decrypt to do their job).

**Backups with looser access control than production.** Column-level grants and KMS scoping on the live database mean nothing if the nightly backup lands in an S3 bucket with a broad IAM policy, or a snapshot gets shared for "just running some analysis." Backups and read replicas need the same field-level and role-level scoping as the primary — treat every copy of the data as a fresh trust boundary, not an extension of the one you already secured (this is the exact mechanism, incidentally, behind several real breaches involving stray unsecured backups of otherwise well-protected primaries).

**Logging or caching the plaintext right after decrypting it.** A field-level encryption control is worthless if the application logs the decrypted SSN on every request "for debugging," or an application-layer cache stores the decrypted value with a longer TTL and looser access control than the database itself. The last line has to be the last line everywhere the value travels after decryption, not just at the disk.

**Treating encryption and access control as substitutes instead of complements.** Teams often pick one: "we encrypt everything, so our DB roles are all superuser, it doesn't matter" (false — if the role can also fetch the key, encryption adds nothing) or "we have tight least-privilege roles, so we don't need field encryption" (false — a role compromise or a misconfigured grant still exposes plaintext). You want both, deliberately budgeted per field per Step 1 — not one as a substitute for the other.

**Applying uniform effort regardless of sensitivity (the risk-based-layer-budgeting failure, previewed here).** Spending the same KMS-backed, non-deterministic, key-rotated encryption on a user's theme preference as on their SSN is not extra safety — it's misallocated engineering effort that makes the genuinely sensitive fields harder to distinguish and slower to review. The Step 1 classification exists specifically so this doesn't happen; skipping it is how teams end up either over-encrypting trivial fields or, more dangerously, under-encrypting the one field that actually mattered because it looked "just like all the other columns."

**Reaching for a one-way hash when you need the value back.** Password hashing (bcrypt/argon2/scrypt) and PII encryption solve different problems and are not interchangeable. A hash is correct when you only ever need to *verify* a value (does this password match), never *retrieve* it — hashing an SSN so you can display the last four digits on a support screen simply doesn't work, because a hash can't be reversed. Teams that reach for "just hash it, hashing is secure" on a field the product actually needs to read back end up either storing the plaintext anyway "just for now," or building a parallel plaintext-adjacent lookup that defeats the hash entirely. Decide up front whether a field needs to be *verified* (hash it) or *retrieved* (encrypt it) — they're different primitives with different failure modes.

**Treating a KMS grant as permanent and unaudited.** Once a service's IAM role has `kms:Decrypt` on the right key, it's easy to leave it there indefinitely and never look again — but that grant is itself a standing trust boundary (L04's principle again), and an unaudited one is exactly the "we checked once" failure this whole guide is about. Log every decrypt call with the caller identity and reason, alert on volume anomalies (a service that normally decrypts 50 SSNs/day suddenly decrypting 50,000 is a signal, covered fully in L09), and review the grant list on a schedule — not just when a new service is provisioned.

## Terms used

- **Data-at-rest-as-last-line** — the design stance that data-storage controls are what remains true after every layer above has already failed; unlike other layers, this one doesn't stop access, it determines what access is worth once obtained.
- **Risk-based-layer-budgeting** (introduced here, owned by L10) — deliberately sizing the number and strength of controls on a field or asset to its actual sensitivity and blast radius, rather than applying uniform effort everywhere.
- **TDE (Transparent Data Encryption)** — database-engine-level encryption of files on disk; protects against physical/backup theft, decrypts transparently for any valid connection, so it does not protect against a live authenticated (or injected) query.
- **Disk/volume encryption** — encryption below the database engine, at the filesystem or block-storage layer (LUKS, EBS encryption); same protection scope and same blind spot as TDE, one layer lower.
- **Column/field-level encryption** — encrypting specific sensitive fields independently of the storage engine, so a party with query access but no decryption key gets ciphertext, not plaintext.
- **Envelope encryption** — a Key Encryption Key (KEK) held in a KMS encrypts per-record/per-field Data Encryption Keys (DEKs); the DEK or its reference travels with the ciphertext, but the KEK never leaves the KMS, so decryption requires a separate authenticated round-trip.
- **KMS (Key Management Service)** — a system (AWS KMS, GCP Cloud KMS, HashiCorp Vault) that holds keys and mediates encrypt/decrypt operations, so the key material itself is never stored alongside the data it protects.
- **Least-privilege database role** — a data-access credential scoped to only the tables/columns/operations a specific caller needs, so that compromising that caller cannot expose data it never had a grant to read.
- **Row-level security (RLS)** — database-engine-enforced filtering of which rows a role can see (e.g., only its own tenant's data), independent of whether the query text remembered to filter — the row-scope counterpart to column grants.
- **Zero-knowledge / client-side encryption** — encryption performed before data ever leaves the user's device, using a key the service provider never receives, so even the provider's own infrastructure compromise doesn't yield plaintext.
- **Deterministic vs. non-deterministic encryption** — deterministic encryption (same plaintext → same ciphertext) preserves the ability to query for equality but leaks pattern/frequency information; non-deterministic encryption is stronger but breaks direct querying, forcing a separate strategy (e.g., a hashed index column) for lookups.
- **Tokenization** — replacing a sensitive value with a non-sensitive substitute (a token) that's meaningless outside the system that issued it, commonly used to keep raw payment card numbers (PANs) out of application scope entirely rather than encrypting them in place.
- **KEK / DEK (Key Encryption Key / Data Encryption Key)** — the two-tier key structure behind envelope encryption: the DEK directly encrypts the data and travels with it (wrapped); the KEK, held only in the KMS, is what's needed to unwrap the DEK before it can be used.

## Going deeper

- Read the public post-mortems of the LastPass 2022 breach (their own incident disclosures plus independent security-researcher analysis) specifically for the split outcome between high-iteration/strong-master-password vaults and older, weaker ones — it's the clearest public case study of this lesson's central question ("what does the attacker actually get") producing two different real answers from the same exfiltration event.
- Revisit the Capital One 2019 breach from L01 through this lesson's lens: the exfiltrated S3 data was largely unencrypted with a customer-managed key and the compromised IAM role had broad `s3:GetObject` scope across buckets — read it again asking specifically "what field-level or role-level control at the data layer would have limited this to ciphertext or to a narrower bucket scope," rather than only asking what upstream layer (WAF/IAM) should have stopped the SSRF itself.
- Skim `../database-internals/_index.md` and `../postgresql/_index.md` for how TDE, row-level security, and column privileges are actually implemented under the hood — this lesson assumes the concept, those guides cover the mechanism.
- Skim `../secrets-management/_index.md` for the KMS/envelope-encryption pattern in depth, including key rotation strategy — rotating a KEK without needing to re-encrypt every DEK is the detail this lesson only gestures at.
- Skim `../privacy-compliance-law/_index.md` for how regulatory regimes (GDPR, HIPAA, state breach-notification laws) treat encrypted vs. unencrypted PII differently at the point of breach disclosure — in several regimes, a breach of properly encrypted data with the key held separately is not a reportable breach at all, which is a direct, budget-relevant consequence of doing this lesson's work correctly.
- Skim `../microservices/_index.md` and `../domain-driven-design/_index.md` for data ownership per service boundary — the least-privilege role and RLS scoping in this lesson is the data-layer expression of "each service owns its own data," and a system with clean service boundaries usually finds least-privilege roles fall out naturally, while a shared-database monolith usually finds it requires deliberate retrofitting.
- Continue to L07 (`./L07-infra-network-blast-radius.md`) for the layer that contains what a compromised credential or service can *reach* over the network, which is the complementary control to the least-privilege roles this lesson scopes at the data layer itself; and to L10 (`./L10-architect-budgeting-layers-by-risk.md`) for the full org-wide version of the risk-based-layer-budgeting question this lesson only applied to one table.
