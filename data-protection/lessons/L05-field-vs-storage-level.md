# L05 — Field-Level vs Storage-Level Encryption

## Intuition

Storage-level encryption is a locked warehouse. Steal the building, break in through the loading dock, walk off with a hard drive — you get nothing but ciphertext. But once you're standing inside with a valid badge (a live connection to the running database), every box on every shelf is wide open. The warehouse doesn't know or care which boxes hold birthday cards and which hold medical records; it protects the building, not the contents.

Field-level encryption is putting specific boxes in their own safe, inside the warehouse. Now even someone with a badge — a DBA running `SELECT *`, an attacker who got read access through a SQL injection bug, a leaked backup restored onto attacker-controlled hardware — sees a locked box where the SSN column used to be. They need a second, independent key to open it, and that key deliberately does not live in the warehouse.

That's the whole trade-off in one sentence: **storage-level encryption defends against someone stealing the disk; field-level encryption defends against someone who is already inside the application's normal query path.** Almost every real breach in the last decade — leaked DB dumps, SQL injection, an over-permissioned analytics account, a compromised app server with a live DB connection — happens *inside* the warehouse, which is exactly the scenario storage-level (TDE) encryption was never designed to stop. But field-level encryption isn't free: the moment a column is encrypted client-side, the database can no longer look inside it, and every `WHERE`, `ORDER BY`, `LIKE`, `JOIN`, and index you were relying on for that column either breaks outright or has to be rebuilt on top of the ciphertext through a side channel. This lesson is about making that granularity decision column by column, on purpose, instead of discovering the trade-off in production.

Quick-reference before the mechanism, because this is the table people actually reach for mid-design-review:

| | Storage-level (TDE) | Field-level (application) |
|---|---|---|
| Stops disk/backup/snapshot theft | yes | yes (incidentally) |
| Stops a live DB compromise (SQLi, leaked dump, over-permissioned reader) | no | yes, for encrypted columns |
| Key location | inside the DB engine's trust boundary | outside it — app/KMS only |
| Query/index/join/sort on the field | fully preserved | broken or narrowed, per the deterministic/randomized choice |
| Protected as data flows to replicas/CDC/warehouse/logs | no — plaintext past the primary | yes — stays ciphertext everywhere |
| Rotation cost | cheap (key-wrap swap) | expensive if deterministic/blind-indexed (re-encrypt + re-index every row) |
| Performance overhead | negligible, engine-native | per-field encrypt/decrypt in app, plus KMS calls for DEK unwrap unless cached |

## What's actually happening

**Storage-level (transparent) encryption** sits below the application entirely. Full-disk encryption, cloud object-store server-side encryption, and database TDE (Transparent Data Encryption — SQL Server, Oracle, and similar) all encrypt *pages* or *blocks* on their way to and from physical media. The database engine holds the key, decrypts pages into its buffer cache on read, and the application issues completely ordinary SQL against completely ordinary plaintext values in memory. Every index, every `WHERE` clause, every join works exactly as if encryption didn't exist, because from the query engine's point of view it doesn't — decryption happens one layer below the query planner. The threat this stops: someone walks off with a physical disk, a VM snapshot, or an unencrypted backup file. The threat this does **not** stop: anyone who can get the database engine itself to hand back rows — a live SQL connection, a SQL injection vulnerability, a compromised application server using its normal DB credentials, an internal user with broad read access, or a backup restored with the app's own decryption key still attached to it. TDE's key protects the *media*; it does nothing once the engine is willing to decrypt for you.

**Field-level (application-level) encryption** moves the encrypt/decrypt boundary up into the application, or into a client-side driver layer that runs before a query ever leaves the app process. The value for a specific column is encrypted in application memory, using a key the database itself never has access to (see [[L04-envelope-encryption-and-kms.md|L04]] for where that key comes from), and only the resulting ciphertext is sent to the database. The database stores, indexes (or fails to index), and returns bytes it cannot interpret. Now a DB-only compromise — SQL injection, a leaked dump, a nosy DBA, a misconfigured read replica exposed to the internet — yields unreadable blobs for that column, because the attacker has database access but not application/KMS access. The two credentials are in genuinely separate trust domains. This is the entire value proposition of field-level encryption: it narrows the blast radius of a database compromise down to "everything except the fields we bothered to encrypt," at the cost of the database no longer being able to do anything useful with those fields.

**Deterministic vs. randomized ciphertext** is the knob that decides how much of that cost you pay, per field.

- **Deterministic encryption**: the same plaintext always produces the same ciphertext (e.g., AES-SIV, or AES-GCM with a nonce derived from the plaintext itself rather than randomly generated). This means you *can* put a unique constraint on the ciphertext column, do an equality `WHERE email_enc = ?` lookup, and even build a B-tree index on it that works exactly like it would on plaintext. The cost: it leaks equality. Anyone with read access to the raw ciphertext — even without the key — can see which rows share the same underlying value, and can run frequency analysis against it (two patients share a ciphertext in the `diagnosis` column → they very likely share a diagnosis, without ever decrypting anything).
- **Randomized (probabilistic) encryption**: the same plaintext produces a different ciphertext every single time, because a fresh random IV/nonce is mixed in (standard AES-GCM with a random nonce). This is semantically secure — ciphertexts leak nothing about equality, ordering, or frequency — but it is now useless to the database for anything except "give me the row I already know the primary key for." No equality search, no index, no sort, no join, no `LIKE`.

The practical resolution most real systems land on is a **blind index**: encrypt the actual stored value with randomized encryption (maximum security for the payload), and separately compute a deterministic, one-way, keyed token — usually `HMAC-SHA256(index_key, normalize(plaintext))` — stored in a sibling column purely for equality lookup. The blind index still leaks equality (two rows with the same HMAC share the same underlying value), but it never leaks the value itself, and the payload column stays fully randomized. This is the pattern behind tools like CipherSweet, MongoDB Client-Side Field Level Encryption's equality queries, and most hand-rolled "encrypted-searchable" columns in production systems.

## The workflow

Work through this per-column, not per-table — granularity decisions don't generalize across a schema.

1. **Classify the column.** Is it PII, PHI, PCI, a credential, or genuinely non-sensitive (a status enum, a timestamp, a foreign key)? If it carries no regulatory or privacy weight, storage-level TDE is sufficient and you stop here — don't encrypt what doesn't need it, since every field-level column adds real operational cost (see Pitfalls).
2. **Name the query pattern the application actually needs on this column, today, not hypothetically.** Exact-match lookup (login by email)? Range query or sort (filter appointments by date)? Substring/prefix search (autocomplete by name)? Aggregation (`GROUP BY state`)? Or is it write-and-retrieve-by-id only, never filtered or sorted on its own value (free-text clinical notes, a stored SSN that's only ever pulled for one specific patient's record)?
3. **Pick granularity from the answer to (2):**
   - No query need beyond retrieval-by-owner → **field-level, randomized.** Maximum protection, zero query cost because you were never querying on it anyway.
   - Exact-match / uniqueness need → **field-level, randomized payload + deterministic blind index** for the lookup path. Don't reach for plain deterministic encryption of the payload column itself when a blind index gets you the same lookup capability with a smaller leakage surface.
   - Range, sort, partial-match, or aggregate need → this is usually a sign the field should stay **storage-level only**, because field-level encryption fundamentally cannot support these operations without either (a) building a parallel unencrypted index of *derived, less-sensitive* values (e.g., store `birth_year` in the clear for age-bracket reporting while `date_of_birth` itself is encrypted), or (b) decrypting into the application and doing the operation there, which doesn't scale past small result sets. Say this trade-off out loud to the team rather than discovering it during an incident.
4. **Decide where the encrypt/decrypt boundary actually lives.** "Field-level encryption" is only as strong as where the key touches. True application-layer encryption happens in app code (or an app-adjacent client driver) *before* the value is ever serialized into a SQL statement — the DB process never sees the key. Native "column encryption" features that run key material through the database engine itself (Postgres `pgcrypto`'s `pgp_sym_encrypt(value, key)`, MySQL `AES_ENCRYPT()`) are field-*shaped* but not field-level *secure*, because anyone with SQL access and the key argument in the same statement (or in a stored proc, or in the query log) can decrypt inline. Genuine client-side field encryption — SQL Server Always Encrypted, MongoDB CSFLE/Queryable Encryption, or hand-rolled app-layer crypto — is the only version that survives a DBA or SQL-injection-level compromise.
5. **Trace the column downstream.** Storage-level-only fields are plaintext the instant they leave the primary's encrypted disk: read replicas, CDC streams (Debezium/Kafka), ETL into a data warehouse, ORM query logs with bind-parameter values, and APM traces all see plaintext. Field-level ciphertext stays opaque through every one of those hops, because it was never plaintext to begin with past the app boundary. This is often the deciding factor for "does this field really need to be field-level," independent of the DB-compromise threat model.
6. **Write down exactly what breaks.** For every field-level column, state which SQL capabilities are gone: no partial match (`LIKE '%x%'`), no range predicates (`<`, `>`, `BETWEEN`) on randomized fields, no `ORDER BY` on randomized fields, no case-insensitive match without a separate normalized blind index, no full-text search, no aggregate functions, no joins on randomized values. This list is the actual deliverable engineers downstream need — not "email is encrypted," but "email is encrypted; you can look it up by exact match via `email_bidx`, you cannot `LIKE` it, and a case-difference in the input will miss the blind index unless you normalize first."

## Produce the artifact

Real schema: a telehealth scheduling app's `patients` table. For each column, the granularity decision, the deterministic-vs-randomized call, and exactly what breaks.

| Column | Sensitivity | Decision | Det. / Rand. | What breaks |
|---|---|---|---|---|
| `id` (UUID PK) | none | storage-level only | — | nothing |
| `clinic_id` (FK) | none | storage-level only | — | nothing; needed for tenant joins/scoping |
| `created_at`, `updated_at` | none | storage-level only | — | nothing |
| `appointment_status` (enum) | none | storage-level only | — | nothing |
| `email` | PII, login credential | field-level | randomized payload + deterministic blind index (`email_bidx = HMAC(idx_key, lower(email))`) | no `LIKE`/prefix search, no case variance without normalization at write time; equality lookup and the `UNIQUE` constraint move onto `email_bidx`, not the ciphertext column |
| `phone_number` | PII | field-level | randomized payload + deterministic blind index | same as email — exact lookup only via `phone_bidx`; no partial-number search for support agents (must retrieve by patient id instead) |
| `full_name` | PII | field-level | randomized | no autocomplete/prefix search, no `ORDER BY` alphabetical; name-search UX has to move to an app-side cache or a separate tokenized search index that never stores the raw name either |
| `date_of_birth` | PII, small value domain | field-level | deterministic blind index only (payload randomized) | no range query (can't ask "patients aged 40–50" directly); flagged as high-leakage-risk even as a blind index because the value domain is ~36,500 possibilities — see Pitfalls |
| `ssn` | PII, high sensitivity | field-level | randomized, **no blind index** | no lookup by SSN at all; retrieved only by patient id during specific verification flows, decrypted on demand and never logged |
| `insurance_member_id` | PII | field-level | randomized payload + deterministic blind index | exact-match lookup via blind index only; no partial match |
| `diagnosis_notes` (free text) | PHI | field-level | randomized | no search of any kind in the DB; if clinicians need to search notes, that requires a separate encrypted-search subsystem (out of scope here — see [[L09-encryption-in-use.md|L09]] for why "search encrypted text" is mostly not solved) |
| `address_street` | PII | field-level | randomized | no search; display-only, decrypted per-record |
| `address_city`, `address_state`, `address_zip` | low sensitivity, used for reporting | storage-level only | — | none by design — kept plaintext specifically so `GROUP BY state` and regional reporting keep working; the trade-off (city/state/zip are less individually identifying than name+DOB+SSN) is accepted and documented, not accidental |
| `payment_card_last4` | display-only fragment | storage-level only | — | nothing; the actual PAN is never stored here — tokenized by the payment processor (see [[L08-tokenization-and-minimization.md|L08]]) |

Migration sketch for the `email` decision, showing the blind-index pattern concretely:

```sql
ALTER TABLE patients
  ADD COLUMN email_enc    bytea NOT NULL,   -- randomized AES-GCM ciphertext, app-encrypted
  ADD COLUMN email_bidx   bytea NOT NULL;   -- HMAC-SHA256(idx_key, lower(email)), app-computed

CREATE UNIQUE INDEX patients_email_bidx_uq ON patients (email_bidx);
-- Lookup path the app actually uses:
--   SELECT * FROM patients WHERE email_bidx = hmac(idx_key, lower(:input_email));
--   then decrypt email_enc in the app and confirm it matches, defense-in-depth
--   against an HMAC collision or key confusion.
```

Application-side pseudocode for the write path:

```python
def store_patient_email(email: str, dek: bytes, idx_key: bytes) -> tuple[bytes, bytes]:
    normalized = email.strip().lower()
    ciphertext = aes_gcm_encrypt(dek, plaintext=email, nonce=random_bytes(12))  # randomized
    blind_index = hmac_sha256(idx_key, normalized)                             # deterministic, one-way
    return ciphertext, blind_index
```

The artifact's real deliverable is the table above plus one sentence per row justifying the call — that sentence is what a future engineer reads before they try to add a `LIKE '%gmail.com%'` filter on `email_enc` and can't figure out why it silently returns nothing.

## Pitfalls

- **Deterministic (or blind-indexed) encryption on a small value domain is nearly as bad as plaintext.** `date_of_birth` has roughly 36,500 possible values across a century. An attacker with DB-only access (no key) can't decrypt, but if they can also get a single confirmed plaintext→ciphertext pair — from one leaked record, a public data source, or their own test account — frequency analysis and known-plaintext attacks against the deterministic token get meaningfully easier as the domain shrinks. Flag low-cardinality fields explicitly rather than blind-indexing them by default.
- **Putting the key next to the data it protects.** Field-level encryption only works if the key lives in a genuinely separate trust boundary from the database — a KMS the app calls, not a config table in the same database, and not a KMS grant that's as broad as the DB's own read grant. If whoever can read the DB can also fetch the key, you've built storage-level encryption with extra steps (see [[L04-envelope-encryption-and-kms.md|L04]]).
- **Discovering the query break in production, not in design.** A team encrypts `full_name` field-level, ships it, and a week later product asks for name autocomplete. Panic-driven fixes are almost always worse than the alternative would have been (a dedicated search index that never stores the raw value, built up front). Naming the broken capability in the artifact *before* shipping is the entire point of step 6 in the workflow.
- **Mistaking DB-native "encryption functions" for application-layer security.** `pgcrypto`'s `pgp_sym_encrypt(col, key)` run inside a SQL statement means the key passed through the SQL layer — into the query planner, potentially into `pg_stat_statements`, into slow-query logs, into any replication stream that ships statements rather than rows. It is field-*shaped* encryption, not field-level *security*, unless the encrypt/decrypt genuinely never crosses into the database process. Always Encrypted (SQL Server) and CSFLE (MongoDB) are correct references for what "the DB never has the key" actually looks like.
- **Forgetting the fields fan out.** Storage-level-only protection stops at the primary's disk. The same plaintext flows unencrypted into read replicas, CDC/Kafka pipelines, warehouse ETL jobs, and — very commonly missed — ORM/driver query logs that record bind parameter values at INFO or DEBUG level. Field-level ciphertext is the only thing that survives all of those hops unchanged, which is often the real deciding factor, independent of the DB-compromise threat model.
- **Treating a blind index as leak-free.** A blind index still allows `COUNT(*) ... GROUP BY email_bidx` — an attacker with read-only DB access, no key at all, can still learn "these 40 rows share a value" without ever decrypting anything. State this residual leakage in the artifact instead of presenting blind indexes as a solved problem.
- **Underestimating rotation cost.** Rotating a TDE/storage-level key is usually a key-wrap operation the engine does under the hood in seconds. Rotating a field-level key on a deterministically indexed column means recomputing every blind index and re-encrypting every row — a live, often multi-hour migration. The queryability win at write time is paid back at rotation time (forward link to [[L07-key-rotation-and-lifecycle.md|L07]]).
- **Field-level-encrypting a value that another table joins against.** If `insurance_member_id` were also stored as a foreign-key-like reference in a `claims` table, encrypting it randomized in one table and leaving it plaintext (or independently re-encrypted, with a fresh nonce, so the ciphertext differs) in the other silently breaks the join — the values were logically equal but are no longer byte-equal anywhere. Cross-table joins on a sensitive value require either the same deterministic blind index computed identically on both sides, or moving the join key itself to a non-sensitive surrogate (a UUID) and keeping the sensitive value out of the join path entirely — the better fix in most schemas.
- **Ignoring the KMS round trip.** Every field-level encrypt/decrypt that isn't served from a cached DEK means a network call to the KMS in the request path. Teams either eat the latency (fine for a login lookup, bad for a report that touches 50,000 encrypted notes) or cache the unwrapped DEK in app memory — which is the correct fix, but it reopens part of the exposure window field-level encryption was trying to close: a compromised app process now holds live key material, not just a KMS credential. Cache lifetime is a real security decision, not just a performance tuning knob (forward link to [[L07-key-rotation-and-lifecycle.md|L07]] for how long is defensible).

## Terms used

- **Storage-level (transparent) encryption** — encryption applied below the query engine (disk, TDE, object-store SSE); application code is unaware it exists.
- **Field-level / application-level encryption** — encryption applied to specific column values before they reach the database, using a key the database never holds.
- **Deterministic encryption** — same plaintext always yields the same ciphertext; enables equality search and uniqueness constraints, leaks equality/frequency.
- **Randomized (probabilistic) encryption** — same plaintext yields different ciphertext each time via a random nonce/IV; semantically secure, unqueryable by the DB.
- **Blind index** — a deterministic, one-way, keyed token (typically HMAC) stored alongside a randomized ciphertext payload, used purely to support equality lookup without weakening the payload's own encryption.
- **Semantic security** — the property that ciphertexts reveal nothing about the plaintext, including whether two ciphertexts encrypt the same value (what randomized encryption provides and deterministic encryption gives up).
- **AAD (additional authenticated data)** — context (e.g., table name, row id) bound into an authenticated ciphertext so it can't be silently copied into a different row/column and still decrypt.
- **Always Encrypted / Client-Side Field Level Encryption (CSFLE)** — driver-level field encryption features (SQL Server, MongoDB) where the key never reaches the database server process, as opposed to server-side functions like `pgcrypto` that run inside the DB.
- **Format-preserving encryption (FPE)** — encryption whose ciphertext has the same shape as the plaintext (e.g., a 16-digit "card number" that's still 16 digits); a specialized tool, more often used for tokenization than general field protection — see [[L08-tokenization-and-minimization.md|L08]].

## Going deeper

- [[L01-rest-transit-and-use.md|L01]] for the threat-model frame this whole granularity call sits inside — field-level and storage-level are both "at rest" answers to different attackers.
- [[L04-envelope-encryption-and-kms.md|L04]] for where the field-level key actually comes from (DEK/KEK, KMS) and why it must live outside the DB's trust boundary.
- [[L07-key-rotation-and-lifecycle.md|L07]] for the rotation cost this lesson's Pitfalls section flags — deterministic/blind-indexed fields are the expensive case.
- [[L08-tokenization-and-minimization.md|L08]] for the next step past field-level encryption: removing the sensitive value from the database's blast radius entirely instead of protecting it in place (this is what actually happens to card PANs — see the `payment_card_last4` row in the artifact).
- [[L09-encryption-in-use.md|L09]] for the honest state of "searching encrypted data" beyond blind indexes — structured/queryable encryption schemes (e.g., MongoDB Queryable Encryption) push the boundary but come with real, narrow limits, not a general solution.
- `../postgresql/_index.md` for `pgcrypto` specifics and why native SQL-layer encryption functions don't meet the field-level bar on their own.
- `../mongodb/_index.md` for CSFLE/Queryable Encryption as a concrete driver-side implementation of the randomized-payload-plus-blind-index pattern.
- `../secrets-management/_index.md` for how the DEK/idx_key used in this lesson's code samples is itself stored, accessed, and audited.
- `../privacy-compliance-law/_index.md` for how HIPAA's "minimum necessary" standard and PCI-DSS's cardholder-data scoping rules turn directly into the column-by-column classification pass in step 1 of the workflow.
- `../threat-modeling/_index.md` for the general practice of naming the attacker before choosing a control, which is the exact move this lesson makes for encryption granularity specifically.
