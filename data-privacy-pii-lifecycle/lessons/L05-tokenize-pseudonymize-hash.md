# L05 — De-identify: Tokenize, Pseudonymize, Hash

One-line: Choose and implement the right de-identification technique for a sensitive field, and document how (and whether) it can be reversed.

## Intuition

Picture three ways to handle a coat at a busy restaurant. The coat check gives you a numbered ticket — the coat itself never leaves the back room, and the *only* way to get it back is to hand the ticket to the attendant, who looks up the matching hook. That's **tokenization**: the real value is stored somewhere else entirely, and a random surrogate stands in for it everywhere else. The ticket number carries no information about the coat.

Now picture a hotel that runs every guest's name through the same scrambling formula to generate a room-key ID — same guest, same trip, always gets the same scrambled ID, so the front desk can look up "is this the person in room 402" without printing the guest's real name on the key card. That's **pseudonymization**: a deterministic function, not a random substitute, and it's reversible *if you hold the function's secret key*.

Now picture a shredder. Once the coat goes through it, there is no ticket, no lookup, no way back — you get confetti that happens to always look the same for the same coat, but you can never turn confetti back into a coat. That's **hashing** done right: a one-way function.

The mistake nearly everyone makes is treating these three things as interchangeable "PII scramblers." They are not. They sit on a spectrum of *reversibility* and answer three completely different questions:

- Tokenization: "Can *someone* get the original back, through a controlled side channel?" — Yes, via the vault.
- Pseudonymization: "Can the *key holder* get the original back, using math?" — Yes, via the secret key.
- Hashing: "Can *anyone*, ever, get the original back?" — No, not even you, not even with the algorithm in hand.
- Encryption (the fourth technique, often confused with the other three): "Can an *authorized party with the key* get the original back, byte for byte?" — Yes, that's its entire purpose.

Picking the wrong one is a silent failure. Hash an SSN without a secret key and you've built something that *looks* de-identified in a code review but falls to a script that tries all one billion nine-digit combinations in under a minute. This lesson is about knowing which tool answers which question, and writing that answer down before you ship.

## What's actually happening

At a mechanical level, all four techniques replace a sensitive value `V` with a substitute `V'`. What differs is the relationship between `V` and `V'`, who can compute it, and who can invert it.

**1. Tokenization** — `V'` is a randomly generated surrogate (a UUID, a format-preserving random string, a sequential ID) with **no mathematical relationship** to `V`. The mapping `V ↔ V'` lives in a separate system — the token vault — usually a small, heavily access-controlled database. Reversal ("detokenization") is a *lookup*, not a computation. If the vault is destroyed, the mapping is gone forever, even though the algorithm that created `V'` is trivial. This is why vaults get backed up like crown jewels and tokens themselves are worthless outside the vault's trust boundary — a stolen token database full of random UUIDs, without the vault, is meaningless.

**2. Pseudonymization** — `V'` is computed from `V` via a **keyed, deterministic function**, almost always HMAC (e.g., `HMAC-SHA256(secret_key, ssn)`). Same input + same key = same output, every time, which is the whole point: it preserves joinability (two records with the same real SSN pseudonymize to the same value, so you can still `GROUP BY` or `JOIN` on it) without a lookup table. Reversal isn't a database query — under GDPR Article 4(5) and NIST SP 800-122, pseudonymized data is explicitly still "capable of being attributed to a specific data subject... by the use of additional information," which is a polite way of saying: if you hold the key, or if you can brute-force low-entropy input space, you can re-derive who's who. Pseudonymized data is **still personal data** under GDPR — this trips up almost every team that assumes pseudonymizing satisfies anonymization requirements.

**3. Hashing** — `V'` is computed from `V` via a **one-way function** (SHA-256, bcrypt, etc.) with no secret. Mathematically irreversible: you cannot derive `V` from `V'` by inverting the function. But "irreversible" and "unguessable" are different properties. If the input space is small (an SSN has ~1 billion possibilities; a US phone number has ~10 billion; a date of birth has ~30,000), an attacker doesn't invert the hash — they *recompute* it for every possible input and check for a match. This is a **rainbow table / brute-force attack**, and on commodity hardware it takes seconds to minutes for SSN-sized input spaces. A bare `SHA256(ssn)` with no salt or secret is *not* de-identification for regulatory purposes — it's an easily reversed obfuscation that will fail an audit and fail a breach post-mortem.

**4. Encryption** — `V'` = `Encrypt(key, V)`, explicitly designed to be reversed by `Decrypt(key, V')`. It's the right tool when downstream systems eventually need the *real* value back (e.g., a payment processor that must submit the actual card number to a card network), not when you're trying to break the link between value and identity. Encryption doesn't de-identify — it just locks the identifying value in a box. Confusing "encrypted at rest" with "de-identified" is a common audit finding: the DBA with column access still sees plaintext SSNs the moment the app decrypts them for display.

### Decision table

| Technique | Reversible? | By whom? | Preserves joinability across records? | Typical use |
|---|---|---|---|---|
| Tokenization | Yes, via vault lookup | Whoever has vault access + policy approval | No (random token per value, or per-vault mapping) | Payment card numbers (PCI scope reduction), SSNs shown to CS reps on request |
| Pseudonymization (keyed HMAC) | Yes, via secret key + brute-force resistance from key secrecy | Whoever holds the HMAC key | Yes — same input always maps to same output | Analytics joins across tables/vendors without exposing raw identifiers |
| Hashing (unsalted/unkeyed) | No algorithmically, but guessable for low-entropy input | Anyone who can brute-force the input space | Yes | **Do not use alone for PII** — acceptable only for high-entropy secrets (API keys, passwords with per-value salt) |
| Hashing (keyed, i.e., HMAC) | Same as pseudonymization | Same as pseudonymization | Yes | This *is* pseudonymization — the line between "hashing" and "pseudonymization" is exactly whether a secret key is involved |
| Encryption (AES-256-GCM) | Yes, by design | Whoever holds the decryption key | N/A (ciphertext is typically non-deterministic, so no) | Values that must be recoverable byte-for-byte for legitimate business use |

The one-sentence rule that resolves 90% of "which one do I use" arguments: **if the field needs to come back in full for someone's job, tokenize or encrypt it; if the field just needs to be consistently comparable without being readable, pseudonymize it with a keyed function; never hash low-entropy PII without a secret key.**

### Worked example: why "hashed" doesn't mean "safe"

This is the demo worth running once so the risk stops being abstract. Compare an unkeyed hash to a keyed one for the same SSN:

```python
import hashlib, hmac, time

ssn = "123-45-6789"
normalized = ssn.replace("-", "")

# (A) Unkeyed hash — looks de-identified, isn't.
leaked_hash = hashlib.sha256(normalized.encode()).hexdigest()

# An attacker with just this hash recovers the SSN by brute force:
start = time.time()
for area in range(1000):
    for group in range(100):
        for serial in range(10000):
            candidate = f"{area:03d}{group:02d}{serial:04d}"
            if hashlib.sha256(candidate.encode()).hexdigest() == leaked_hash:
                print(f"Recovered: {candidate} in {time.time() - start:.1f}s")
                break
# On a laptop, this finishes in well under a minute — the full 9-digit
# space is only ~1 billion combinations, trivial for a hash with no salt/key.

# (B) Keyed hash (HMAC) — this is pseudonymization, and it's what you want.
secret_key = b"32-byte-secret-lives-in-a-KMS-not-here"
pseudonym = hmac.new(secret_key, normalized.encode(), hashlib.sha256).hexdigest()
# An attacker with only `pseudonym` cannot brute-force the SSN space at all —
# they'd have to guess `secret_key` too, which (if it's a real 256-bit key
# from a KMS) is computationally infeasible.
```

The only difference between (A) and (B) is one secret argument — but it's the entire difference between "this data is de-identified" and "this data is trivially re-identifiable." This is also, mechanically, the exact difference between "hashing" and "pseudonymization": pseudonymization *is* keyed hashing (or an equivalent keyed transform); unkeyed hashing of low-entropy PII is neither.

## The workflow

1. **Start from the classification (L01).** Confirm the field is a direct identifier or a sensitive quasi-identifier, not something that doesn't need this treatment at all. De-identifying a field nobody queries or displays is wasted engineering effort.

2. **Ask three requirement questions before picking a technique:**
   - *Does any downstream consumer need the original value back, in full?* (Yes → tokenization or encryption. No → pseudonymization or hashing.)
   - *Do you need the same input to always produce the same output, so records can be joined or deduplicated without exposing the raw value?* (Yes → tokenization with a stable per-value mapping, or pseudonymization. No → tokenization with per-occurrence randomness is fine, or hashing with per-value salt if there's no join requirement at all.)
   - *Does the field need to remain partially visible for a legitimate operational reason* (e.g., customer service needs to confirm "last 4 of SSN")? (Yes → format-preserving tokenization that keeps some characters live, with the rest tokenized.)

3. **Pick the technique from the decision table above** and write the answer down before writing code — this becomes the artifact.

4. **If tokenization:**
   - Design the vault as an isolated service/database, ideally in a separate account or trust boundary from the application data store, so a breach of the app DB (full of tokens) doesn't also compromise the vault (the only place tokens resolve to real values).
   - Decide token format: random UUIDv4 (simplest, safest) vs. format-preserving (e.g., a token that's still 9 digits so it doesn't break downstream SSN-shaped validation — use a vetted FPE library, never hand-rolled).
   - Decide whether the mapping is per-value (same SSN always tokenizes to the same token, useful for joins but creates a token-level quasi-identifier) or per-occurrence (a fresh random token every time the value is written, which minimizes linkability but multiplies vault rows).

5. **If pseudonymization:**
   - Use `HMAC-SHA256(secret_key, normalized_value)`. Normalize first (strip dashes/spaces from an SSN, lowercase an email) so the same real-world value always hashes identically regardless of formatting.
   - The secret key lives in a KMS/secrets manager, never in application code or config files (see the `secrets-management` guide). Rotate it on a schedule; understand that rotation breaks the join-ability of anything pseudonymized under the old key unless you version the key and keep old keys available for historical lookups only.
   - Version the key so old and new pseudonyms are both resolvable during a rotation window:

     ```python
     def pseudonymize(value, key_version, key_ring):
         key = key_ring.get(key_version)          # fetched from KMS, cached briefly
         normalized = normalize(value)
         digest = hmac.new(key, normalized.encode(), hashlib.sha256).hexdigest()
         return f"v{key_version}:{digest}"          # tag the output with the key version used
     ```

     Tagging the output with `key_version` means a query-time join can tell "these two pseudonyms were computed under different keys and won't match even if the underlying value is the same" — without that tag, a silent key rotation looks like a data-quality bug six months later.

6. **If hashing:** confirm you are not hashing PII at all — you're hashing something high-entropy (an API key, a password with a unique per-record salt via bcrypt/argon2). If someone proposes hashing an SSN, phone number, or DOB with a bare, unkeyed hash, stop them: that's pseudonymization without the secret, i.e., broken.

7. **If encryption:** use envelope encryption — a data encryption key (DEK) generated per record or per batch, itself encrypted by a key-encryption key (KEK) held in a managed KMS (AWS KMS, GCP Cloud KMS, HashiCorp Vault). Never store the DEK next to the ciphertext without wrapping it. Use an authenticated mode (AES-256-GCM), not raw AES-CBC.

8. **Define the reversal path explicitly**, even if the answer is "there is no reversal path." Who can request detokenization/decryption? What approval is required? Is every reversal logged with a requester identity, a reason code, and a timestamp? (This becomes an input to L08's access-gating and audit logging.)

9. **Define key/vault ownership and rotation.** Name the team, name the rotation cadence, name what happens to old ciphertext/tokens when a key rotates (usually: re-encrypt in place during rotation, or keep old keys retrievable in a versioned key ring).

10. **Write the design doc** (the artifact) before implementation, and get it reviewed by whoever owns the threat model for this system.

## Produce the artifact

**Artifact: a one-page de-identification design doc for a single sensitive field.** Below is the template, filled in for a concrete example — an SSN field collected during account verification.

```markdown
# De-identification Design: `users.ssn`

## Field
- Table/column: `users.ssn`
- Classification (per L01): Direct identifier, sensitive category (SSN)
- Current form: 9-digit string, stored plaintext in `users` table

## Requirement answers
- Needs original value back in full? YES — compliance team must be able to
  produce the real SSN during a 1099 tax filing dispute, and CS must be able
  to confirm "last 4" during identity verification calls.
- Needs stable join key across records? NO — we do not currently join on SSN
  anywhere in analytics; if that changes, revisit.
- Needs partial visibility? YES — last 4 digits shown in CS tooling.

## Technique chosen: Tokenization (format-preserving, per-value)
Reasoning: full reversibility is a hard requirement (tax filing), which rules
out hashing and pseudonymization. Tokenization isolates the real value in a
vault outside the app's blast radius, which encryption alone does not do
(app DB would still hold ciphertext + a path to the key).

## Vault design
- Separate DB/service: `pii-vault` (own AWS account, own IAM boundary)
- Schema:

  CREATE TABLE ssn_vault (
    token           UUID PRIMARY KEY,
    ciphertext      BYTEA NOT NULL,       -- SSN, AES-256-GCM encrypted at rest
    last_four       CHAR(4) NOT NULL,     -- kept for CS lookup, not reversible to full SSN alone
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    created_by_svc  TEXT NOT NULL
  );

  CREATE UNIQUE INDEX ON ssn_vault (token);

- `users.ssn` is replaced with `users.ssn_token UUID REFERENCES ssn_vault(token)`
  (a foreign key that only resolves inside the vault's own trust boundary —
  the app DB never gets vault read access, only the tokenization service does).

## Tokenization flow (pseudocode)

  function tokenizeSSN(rawSSN, requestingService):
      normalized = stripNonDigits(rawSSN)
      assert len(normalized) == 9
      token = uuidv4()
      ciphertext = kmsEncrypt(vaultDEK, normalized)
      vault.insert(token, ciphertext, normalized[-4:], requestingService)
      return token   # this is what gets stored in users.ssn_token

  function detokenizeSSN(token, requestingUser, reasonCode):
      requireApproval(requestingUser, "ssn_reversal", reasonCode)  # L08 gate
      row = vault.lookup(token)
      plaintext = kmsDecrypt(vaultDEK, row.ciphertext)
      auditLog.write(requestingUser, token, reasonCode, now())      # L08/L09 trail
      return plaintext

## Reversibility
- YES, via `detokenizeSSN`.
- Gated behind: role = `compliance-officer` OR `verified-cs-agent`, AND a
  reason code from a fixed enum (`tax_filing_dispute`, `identity_verification`).
- Every reversal call writes an immutable audit row (who, when, why, which token).
- `last_four` is stored unencrypted in the vault row for the common CS case
  so CS tooling never needs to call `detokenizeSSN` for that path at all.

## Key/vault ownership
- Vault service owned by: Platform Security team
- KMS key (`vaultDEK`'s KEK): AWS KMS, key alias `pii-vault-ssn-kek`,
  rotates automatically every 365 days (KMS-managed rotation)
- Vault DB access: two people (Security team lead, on-call security engineer),
  break-glass access logged and alerted
- App-side services: no vault DB credentials, only call the tokenization
  service's API over mTLS

## What this does NOT protect against
- A compromised `pii-vault` service credential can call `detokenizeSSN` within
  its granted reason codes — this is a controlled risk, not eliminated risk.
- `last_four` alone is a quasi-identifier when combined with other fields
  (see L01) — treat CS tooling access to it as sensitive too.
```

That's the artifact: concrete, field-specific, names an owner, states the reversal path (or explicitly states there isn't one), and is short enough that someone reviewing it in five minutes understands exactly what happens to this one column.

## Pitfalls

- **Unsalted, unkeyed hashing of low-entropy PII.** `SHA256(ssn)` is brute-forced in well under a minute on a laptop GPU because the input space is ~1 billion values. This is the single most common de-identification mistake in real codebases — it passes code review because "it's hashed" sounds safe.
- **Confusing masking with tokenization.** Masking (`***-**-1234`, covered in L04) is a *display-time* transform with no stored mapping — it's one-way and meant for UI/logs. Tokenization is a *storage-time* transform with a real mapping in a vault. Using masked output as if it were a reversible token (or vice versa) breaks either the privacy guarantee or the business workflow.
- **One key/salt for everything.** If every table uses the same HMAC secret or the same encryption key, a single key compromise de-anonymizes the entire dataset at once. Scope keys per data domain (payments, identity, health) so blast radius is contained.
- **Deterministic pseudonymization used everywhere "for consistency."** A stable pseudonym that appears in five different datasets *becomes* a new quasi-identifier — an attacker with access to two of those datasets can now link records across them via the pseudonym itself, even without ever learning the real value. Only use deterministic pseudonyms where the join requirement genuinely justifies the linkability risk; default to random, per-occurrence tokens otherwise.
- **Token vault as a single point of failure with no backup/replication plan.** If the vault dies and wasn't backed up, every tokenized record becomes permanently orphaned — not a security incident, but a data-loss incident that's just as bad for the business.
- **No audit trail on detokenization/decryption calls.** A reversal path with no logging is a silent backdoor. If you can't answer "who un-tokenized this SSN and why, six months ago," you don't actually have a governed de-identification system — you have obfuscation with extra steps.
- **Token vault living in the same database/trust boundary as the tokenized data.** If an attacker who compromises the app DB can also reach the vault, tokenization bought you nothing over just encrypting the column directly — the entire point of a vault is a *separate* blast radius.
- **Rolling your own format-preserving encryption.** FPE (needed when a token must still "look like" an SSN or credit card number for downstream validation) is deceptively hard to get right; naive implementations leak information through length, character distribution, or partial collisions. Use a vetted library (e.g., an FF3-1 implementation) or vendor tokenization product, never a hand-rolled substitution cipher.
- **No key-rotation plan, or a rotation plan that silently breaks old data.** Rotating an HMAC key without versioning it makes every previously-pseudonymized value permanently unjoinable to newly-pseudonymized values, and rotating an encryption KEK without re-wrapping old DEKs can strand old ciphertext. Decide up front: version keys, and know which key was active for which record.
- **Treating pseudonymized data as "anonymized" for compliance purposes.** Under GDPR, pseudonymized data is still personal data in scope for the regulation (Recital 26, Article 4(5)) precisely because it's reversible with additional information (the key). Only irreversible, unlinkable anonymization takes data fully out of scope — and true anonymization is a much higher, statistical bar (see `privacy-compliance-law`) than any single technique in this lesson achieves alone.

## Terms used

- **Tokenization** — replacing a sensitive value with a random surrogate (token) that has no computable relationship to the original; reversible only via a lookup in a separate vault.
- **Token vault** — the isolated store (database/service) that holds the token-to-original-value mapping; the only place detokenization can happen.
- **Format-preserving encryption (FPE)** — encryption/tokenization that produces output matching the original's format (length, character set) so downstream systems that expect e.g. a 9-digit string keep working.
- **Pseudonymization** — replacing a value with the output of a deterministic, keyed function (typically HMAC) of that value; reversible by whoever holds the key (or by brute force, if the input space is small).
- **Hashing (unkeyed)** — a one-way function (SHA-256, etc.) with no secret; mathematically irreversible but vulnerable to brute-force/dictionary attacks on low-entropy inputs.
- **HMAC (Hash-based Message Authentication Code)** — a keyed hash function; identical to "hashing" mechanically but requires a secret key, which is exactly what turns a guessable hash into a proper pseudonymization function.
- **Salt** — a random value mixed into a hash input to make each hash unique even for identical inputs (defeats precomputed rainbow tables, but doesn't defeat brute force on a single value if the salt is known/stored alongside the hash, which it usually is).
- **Pepper** — like a salt, but kept secret (not stored alongside the hash) — functionally converts a hash into a keyed function, i.e., closer to pseudonymization.
- **Rainbow table / brute-force attack** — recomputing a hash for every plausible input value and checking for a match, effective when the input space is small (SSNs, phone numbers, DOBs).
- **Encryption** — a reversible transform requiring a key to decrypt; unlike tokenization/pseudonymization, the goal is to recover the exact original value for legitimate use, not to break linkability.
- **Envelope encryption** — encrypting data with a per-record/per-batch data encryption key (DEK), then encrypting that DEK with a master key-encryption key (KEK) held in a KMS; limits how much data a single exposed key can decrypt.
- **KMS (Key Management Service)** — a managed service (AWS KMS, GCP Cloud KMS, HashiCorp Vault) for generating, storing, rotating, and auditing access to encryption keys, so keys never live in application code.
- **Reversibility** — whether, and by whom, a de-identified value can be turned back into its original form; the central design question this lesson trains you to answer explicitly for every field.
- **Detokenization** — the act of looking up a token in the vault to retrieve the original value; should always be gated and audited.
- **Quasi-identifier (via linkability)** — a value that isn't sensitive on its own but, when consistently reproducible (like a deterministic pseudonym), lets an attacker correlate records across datasets — see L01.

## Going deeper

- L01 (`./L01-spot-the-pii-in-a-schema.md`) is the prerequisite: you can't choose a de-identification technique for a field before you've classified it as a direct identifier, quasi-identifier, or sensitive category.
- L04 (`./L04-keep-pii-out-of-logs.md`) covers masking — the display-time cousin of the storage-time techniques in this lesson; know the boundary between the two.
- L06 (`./L06-retention-as-ttl.md`) and L07 (`./L07-the-erasure-cascade.md`) both need to know, for every de-identified field, whether "deleting" it means dropping a token-vault row (fast, clean) or finding every place a pseudonym/hash was copied downstream (harder, because pseudonyms proliferate exactly because they're joinable).
- L08 (`./L08-gate-access-to-pii.md`) is where the reversal path you defined here (who can detokenize, what approval, what gets logged) actually gets implemented as an access-control and audit-logging system.
- L09 (`./L09-serve-a-dsar-end-to-end.md`) will need to detokenize/decrypt this exact field when a data subject exercises their access right — the design doc you write here is the reference for how that lookup happens.
- `secrets-management` — how the HMAC keys, DEKs, and KEKs from this lesson are actually stored, rotated, and accessed at runtime.
- `database-internals` — for understanding how a token vault's isolation (separate database, separate credentials) actually holds up against common attack paths like SQL injection or backup exfiltration.
- `authorization` — the access-control model that should gate every `detokenizeSSN`-style call.
- `privacy-compliance-law` — for the regulatory line between pseudonymization (still personal data) and true anonymization (out of scope), and for sector rules (e.g., PCI DSS's specific tokenization requirements for card data).
- `threat-modeling` — before finalizing a vault design, model what happens if the app DB is breached (should reveal only meaningless tokens) versus if the vault itself is breached (should require a separate, harder attack path).
- NIST SP 800-122 ("Guide to Protecting the Confidentiality of PII") and GDPR Article 4(5)/Recital 26 are the two most commonly cited external references when a design doc like the one above gets audited — worth reading once, not memorizing.
