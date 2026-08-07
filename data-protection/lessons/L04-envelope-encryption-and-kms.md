# L04 — Envelope Encryption and KMS for Application Data

## Intuition

You already know the shape of this problem from [[../secrets-management/_index.md|secrets-management]]: never encrypt a secret directly with a key you use for everything, wrap a per-item key with a master key instead. This lesson is that exact pattern, generalized from "one API token" to "ten million database rows" or "every file a user ever uploads."

The reason it generalizes cleanly is that the problem is the same at any scale: you need confidentiality for data at rest ([[./L03-encryption-at-rest.md|L03]]), but you can't hand a single symmetric key to every service that touches the data, and you can't ask a remote key-management API to encrypt or decrypt the *actual bytes* of every row on every request — that's too slow, too expensive, and it means your most sensitive payload has to leave your process and cross the network on every single read.

So you split the job in two. A **data encryption key (DEK)** does the actual work — it's a plain AES key, generated locally, used to encrypt/decrypt the bytes, then either discarded or cached briefly in memory. A **key encryption key (KEK)**, which never leaves a key-management service (KMS), does nothing but wrap and unwrap DEKs. The KMS call is cheap (it's encrypting ~32 bytes, not your 4KB document), the plaintext DEK never touches disk, and — this is the part that makes it a *design* decision rather than just a cost optimization — you now get to choose the **granularity** of the DEK independently of the granularity of the KEK. One KEK in KMS can mint and wrap millions of distinct DEKs, each scoped to one record, one file, one tenant, or one table. That granularity choice is the actual engineering decision in this lesson, and it's a blast-radius decision as much as a cryptography decision.

## What's actually happening

**The envelope, concretely.** For one piece of protected data:

```
plaintext data
   → encrypted with DEK (AES-256-GCM, local, in-process)
   → ciphertext stored

DEK (plaintext, ephemeral)
   → encrypted ("wrapped") by KEK inside KMS
   → encrypted_DEK stored alongside the ciphertext
   → plaintext DEK is zeroed / discarded, never persisted
```

To decrypt later: send `encrypted_DEK` to KMS, KMS unwraps it using the KEK (which never leaves KMS), you get back the plaintext DEK, you use it locally to decrypt the ciphertext, then discard it again. The KMS API surface is exactly two calls — generate/wrap and unwrap — no matter how big the underlying data is.

**KMS as the org's key authority.** A KMS (AWS KMS, GCP Cloud KMS, Azure Key Vault, HashiCorp Vault's transit engine) is not a place you store data-encryption keys. It's the authority that:
- Holds KEKs in hardware-backed storage (HSMs) and *never* returns key material in plaintext for anything above the DEK-wrapping operation itself (a "non-exportable" key).
- Mediates every use through IAM: who can call `Encrypt`/`GenerateDataKey` (wrap) vs `Decrypt` (unwrap) vs `RotateKey`/`ScheduleKeyDeletion` (administer) are three separable permission sets.
- Logs every single use — every wrap, every unwrap, by which principal, at what time — giving you an audit trail that "we encrypted the disk" (L03) never gave you.
- Enforces key lifecycle centrally: rotation schedules, deletion holds, region policy, and (per L07, coming up) crypto-period.

That last point is why KMS earns the word "authority": it's not a library, it's an org-wide control point. Every team's app calls the *same* small set of KMS APIs against *their own* keys, and security/platform gets one place to see and revoke access, instead of forty services each rolling their own key file on disk.

**The same idea, different vendor nouns.** The pattern is identical everywhere; only the API names change, and knowing the mapping matters for reading someone else's infra code without re-deriving the concept from scratch:

| Concept | AWS KMS | GCP Cloud KMS | Azure Key Vault | HashiCorp Vault |
|---|---|---|---|---|
| The KEK object | Customer master key (CMK) | Key (in a KeyRing) | Key | Named key (transit engine) |
| "Give me a wrapped DEK" call | `GenerateDataKey` | `generateRandomBytes` + local wrap, or Cloud KMS envelope helper | `WrapKey` (bring your own DEK) | `transit/datakey/plaintext/<key>` |
| "Unwrap this DEK" call | `Decrypt` | `decrypt` | `UnwrapKey` | `transit/decrypt/<key>` |
| CMK equivalent | Customer-managed CMK (vs AWS-managed) | Customer-managed key (CMK) (vs Google-default) | Customer-managed key (vs Microsoft-managed) | All keys are customer-managed by default — Vault has no provider-managed tier |
| BYOK mechanism | Import key material (external origin) | Import job | Import (HSM-protected) | N/A — you already run Vault yourself |
| HYOK mechanism | External Key Store (XKS) | External Key Manager (EKM) | Managed HSM + external connections (limited) | N/A — Vault itself typically *is* the external/on-prem key manager other clouds call out to |

**Customer-managed key (CMK) vs provider-managed key.** When you turn on "encryption at rest" with one checkbox in RDS, S3, or Postgres TDE, the cloud almost always defaults to a **provider-managed key** — a KEK the provider generates, owns, rotates, and controls access to. You get encryption, but you have no IAM policy over that key, no audit log you can query, and no ability to revoke it independently of deleting the resource. It satisfies "is the data encrypted at rest" but not "can you prove *you* control who can decrypt it."

A **customer-managed key (CMK)** is the same mechanism, except *you* create the KMS key, *you* write the key policy (who may Encrypt, who may Decrypt, who may administer), *you* control rotation, and *you* can disable or schedule-delete it independently of the data resource. This is the difference that shows up in a compliance audit: PCI-DSS and most HIPAA BAAs don't ask "is it encrypted," they ask "who can decrypt it and can you prove that access is controlled and logged" — a provider-managed key can't answer that, a CMK can.

**BYOK and HYOK — how far "customer-managed" goes.**

| Model | Where key material is generated | Where it lives | Who can decrypt without the provider |
|---|---|---|---|
| Provider-managed key | Cloud provider | Provider's KMS | Provider only (you can't even ask) |
| Customer-managed key (CMK) | Cloud provider, on your instruction | Provider's KMS, under your policy | You, via the provider's KMS |
| BYOK (bring your own key) | Your own HSM/process, offline | Imported into provider's KMS | You, via the provider's KMS — but you generated the material, so you can also prove provenance and re-import if needed |
| HYOK (hold your own key) | Your own HSM, on-prem or third-party | **Never leaves your infrastructure** | Only you — the cloud provider calls out to *your* external key manager for every unwrap |

BYOK answers "I don't trust the provider's random number generator / I have a compliance mandate that key material must originate from our own HSM" — but once imported, the key still lives in the provider's KMS and an unwrap is still a call to their service. HYOK answers a stronger requirement — "the cloud provider must never be capable of decrypting our data even under legal compulsion to them" (AWS calls this External Key Store / XKS, GCP calls it External Key Manager). The tradeoff is real: every decrypt now has an external network hop to *your* key manager, so if your key manager has an outage, the cloud provider's compute is up but every encrypted read fails. You've traded "trust the cloud provider" for "your own infrastructure is now a single point of failure for every read," which is exactly the kind of tradeoff worth naming out loud rather than defaulting into.

## The workflow

Designing the envelope chain for a real table or bucket, in order:

1. **Classify what you're protecting and name the blast radius you're defending against.** Not "sensitive data" — a specific statement: "if one DEK is compromised, at most N records/files should be exposed" and "if the KEK is compromised, we need to be able to shut off access within X minutes." This number drives step 2.
2. **Choose DEK granularity** — per-table, per-tenant, per-record, or per-object/file. See the decision table in the artifact section; this is the central design call.
3. **Provision the CMK.** Decide provider-managed vs CMK vs BYOK/HYOK based on compliance mandate and who needs demonstrable control. Write the key policy: which IAM principal(s) can `GenerateDataKey`/`Encrypt` (writers), which can `Decrypt` (readers), which can administer (rotate, disable, delete) — these should usually be three different principals, not one. Concretely, that policy is a document, not a vague intention:

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "AllowServiceToWrapAndUnwrap",
      "Effect": "Allow",
      "Principal": { "AWS": "arn:aws:iam::111122223333:role/documents-service" },
      "Action": ["kms:GenerateDataKey", "kms:Decrypt"],
      "Resource": "*"
    },
    {
      "Sid": "AllowSecurityTeamToAdminister",
      "Effect": "Allow",
      "Principal": { "AWS": "arn:aws:iam::111122223333:role/platform-security" },
      "Action": ["kms:RotateKeyOnDemand", "kms:DisableKey", "kms:ScheduleKeyDeletion", "kms:PutKeyPolicy"],
      "Resource": "*"
    }
  ]
}
```

Note what's *absent*: no `Principal: "*"`, no wildcard admin action granted to the service role, and the batch-export or data-science role that only ever needs to *write* new documents should not appear in this policy with `kms:Decrypt` at all — see Pitfalls.
4. **Wire the write path:** app calls KMS to generate a new DEK, encrypts the payload locally, stores ciphertext + wrapped DEK together, discards the plaintext DEK.
5. **Wire the read path:** app fetches ciphertext + wrapped DEK, calls KMS to unwrap, decrypts locally, discards the plaintext DEK (or caches it briefly with a short TTL if read volume demands it — see Pitfalls).
6. **Instrument revocation.** Confirm that disabling the CMK (or removing a principal's `Decrypt` grant) actually blocks reads within your stated window, and that this is tested, not assumed.
7. **Plan rotation separately for KEK and DEK** — covered in depth in [[./L07-key-rotation-and-lifecycle.md|L07]], but the short version: KMS-side KEK rotation re-wraps automatically and needs no data touch; DEK rotation requires touching the data (lazy on next write, or an eager backfill job).

## Produce the artifact

**Scope:** a `documents` S3 bucket behind a multi-tenant SaaS product. Each tenant's users upload files (signed contracts, ID scans, case attachments) that get stored as objects and referenced from a Postgres `documents` table (`id`, `tenant_id`, `s3_key`, `uploaded_by`, `content_type`, `created_at`).

**Stated blast-radius target:** *a single compromised DEK (e.g., leaked via a logging bug, a buggy cache, or a stolen worker-process memory dump) must expose at most one document, never a whole tenant's document set and never the whole bucket.* This is the sentence the granularity choice has to satisfy.

**Granularity decision table:**

| Granularity | KMS calls (10M docs, 1 write + 1 read each) | Blast radius of one leaked DEK | Revocation granularity | Notes |
|---|---|---|---|---|
| One DEK for the whole bucket | ~2 total | Entire bucket, every tenant | All-or-nothing | Fails the target immediately — rejected |
| Per-tenant DEK | ~2 × tenant count | One tenant's entire document history | Per tenant (good) | Fails the *document*-level target — one leaked tenant DEK still exposes everything that tenant ever uploaded |
| Per-object (per-document) DEK | ~20M | Exactly one document | Per document (best) | Meets the stated target; KMS call volume is the cost |
| Per-object DEK, wrapped by a per-tenant KEK, which is itself wrapped by the org KMS CMK | ~2 (tenant KEK ops, infrequent) + local unwraps | Exactly one document | Per document, and per tenant if needed | Two-level envelope — meets target *and* controls KMS API volume |

**Chosen design: two-level envelope, per-object DEK under a per-tenant intermediate KEK, under one org CMK.**

- **Layer 1 (org authority):** one AWS KMS CMK, `alias/documents-master`, customer-managed, key policy restricts `kms:Decrypt` to the `documents-service` IAM role only and `kms:GenerateDataKey` to the same role; `kms:*` admin actions restricted to the platform-security role. This is the single point where legal/compliance/security can pull the plug on the entire feature.
- **Layer 2 (blast-radius boundary — tenant):** on tenant provisioning, generate one **tenant KEK**: call `GenerateDataKey` against `alias/documents-master`, store the wrapped tenant KEK in the `tenants` table (`tenant_id`, `wrapped_tenant_kek`), discard the plaintext immediately after using it once (see next step). This is a KMS call only once per tenant, not once per document — this is what keeps call volume sane.
- **Layer 3 (blast-radius boundary — document, the one that satisfies the stated target):** on document upload, unwrap the tenant KEK *locally in the app process* (one KMS call, cached in memory for the duration of the request only — never persisted, never logged), generate a fresh random per-document DEK locally (no KMS call — this is just `os.urandom(32)`), encrypt the file with AES-256-GCM using that DEK, wrap the DEK with the in-memory tenant KEK (local AES-KW, no network call), store `wrapped_dek` and the GCM nonce/tag in the `documents` row next to `s3_key`.

```python
# write path (pseudocode, boto3 + local AES-GCM)
tenant_kek = unwrap_tenant_kek(tenant_id)          # 1 KMS Decrypt call, per-request cache only
dek = os.urandom(32)                                # local, no KMS call
ciphertext, nonce, tag = aes_gcm_encrypt(dek, file_bytes)
wrapped_dek = aes_kw_wrap(tenant_kek, dek)          # local, no KMS call
s3.put_object(Bucket="documents", Key=s3_key, Body=ciphertext)
db.execute(
    "insert into documents (tenant_id, s3_key, wrapped_dek, nonce, tag) values (%s,%s,%s,%s,%s)",
    (tenant_id, s3_key, wrapped_dek, nonce, tag),
)
dek = None  # scrub reference; let it fall out of scope
```

The read path is the exact mirror, and matters just as much for the audit story as the write path:

```python
# read path (pseudocode)
row = db.query_one(
    "select s3_key, wrapped_dek, nonce, tag from documents where id = %s and tenant_id = %s",
    (document_id, tenant_id),
)
tenant_kek = unwrap_tenant_kek(tenant_id)           # 1 KMS Decrypt call
dek = aes_kw_unwrap(tenant_kek, row.wrapped_dek)    # local, no KMS call
ciphertext = s3.get_object(Bucket="documents", Key=row.s3_key)
plaintext = aes_gcm_decrypt(dek, ciphertext, row.nonce, row.tag)
dek = None  # discard immediately after use
```

Every unwrap of the tenant KEK is a real KMS API call, which means it shows up in the provider's audit log with the caller identity attached — this is the artifact you hand to an auditor as evidence of "who decrypted what, when," something a provider-managed key can't give you:

```json
{
  "eventName": "Decrypt",
  "eventTime": "2026-07-01T14:02:11Z",
  "userIdentity": { "arn": "arn:aws:iam::111122223333:role/documents-service" },
  "requestParameters": { "keyId": "arn:aws:kms:us-east-1:111122223333:key/documents-master" },
  "sourceIPAddress": "10.20.4.17"
}
```

A spike in `Decrypt` call volume from that role — say, 50x the daily baseline overnight — is a cheap, high-signal alert to wire up: it's one of the earliest indicators of a compromised app process attempting bulk exfiltration, and it's available for free once you're on a CMK with per-operation logging (it doesn't exist at all for a provider-managed key).

**Justification against the blast-radius target:**
- A leaked *document* DEK (e.g., a bug logs `wrapped_dek` and it happens to have been unwrapped in the same process at that moment) exposes exactly one file — the target is met exactly, not approximately.
- A leaked *tenant* KEK (compromise of the app process's memory while a tenant KEK is unwrapped in cache) exposes that tenant's documents only if the attacker also has the per-document wrapped DEKs and ciphertext — it doesn't cascade to other tenants, and doesn't cascade to the org CMK.
- The org CMK itself never leaves KMS in any form, so its "leak" scenario is really "the IAM policy is misconfigured" — a policy review problem, not a key-material problem — and revoking `kms:Decrypt` on it kills every tenant's access to every new tenant-KEK unwrap immediately, which is the deliberate all-stop lever.
- KMS call volume stays at "provision-time per tenant" instead of "per document," so this scales to millions of documents without hitting KMS rate limits or adding a network round-trip to every upload/download — the two-level envelope is what makes the fine granularity affordable.

**Rejected alternative, and why:** flat per-object DEK directly under the org CMK (row 3 in the table) meets the same blast-radius target but costs one KMS network call per upload *and* per download at scale — for a bucket serving thousands of downloads/minute, that's latency and cost with no additional security benefit over the two-level design, since the tenant KEK layer already isolates blast radius to one document.

**If this were a database table instead of a bucket:** the same three-layer chain applies to, say, a `customer_profiles` table with a sensitive `tax_id` column — the difference is only where the wrapped DEK and ciphertext live. Instead of an S3 object, the row itself carries `tax_id_ciphertext`, `tax_id_wrapped_dek`, and `tax_id_nonce` as columns, and "per-object DEK" becomes "per-row DEK" (or per-cell, if different sensitive columns in the same row need independent blast radius). The KMS/tenant-KEK/CMK hierarchy, the write/read code shape, and the justification against the blast-radius target don't change — only the storage substrate does. This is also exactly where the granularity question starts overlapping with *field-level* encryption, which is [[./L05-field-vs-storage-level.md|L05]]'s subject.

## Pitfalls

- **Logging or caching the plaintext DEK.** The entire model depends on the plaintext DEK existing only transiently in memory. A DEK that ends up in an application log, an APM trace, a Redis cache, or a core dump has silently collapsed your envelope back into "one key protects everything the log/cache/dump touches."
- **Reusing one DEK "for performance" across records that were supposed to be isolated.** This is the single most common way teams accidentally undo the granularity decision they thought they made — a cache layer or connection pool ends up sharing a DEK across requests because generating a fresh one "felt expensive," which erases the blast-radius boundary the design was built around.
- **Confusing "encrypted with KMS" with "access-controlled."** If the application's own IAM role always has `kms:Decrypt`, then an app-layer compromise (stolen session, SSRF, RCE) unwraps keys exactly as easily as a legitimate request would — KMS stops *media theft and unauthorized-principal* access, it does not stop a compromised application from reading its own data. This is the same at-rest-vs-app-layer boundary from [[./L03-encryption-at-rest.md|L03]], one level up.
- **Treating provider-managed keys as satisfying a CMK compliance requirement.** "It's encrypted at rest" and "you demonstrably control who can decrypt it" are different claims; auditors for PCI-DSS/HIPAA ask the second one.
- **Over-granularizing without a two-level envelope and hitting KMS throttling.** `GenerateDataKey`/`Decrypt` calls have account-level rate limits (thousands/sec, not unlimited); a naive per-row DEK design that calls KMS directly on every row read of a hot table will throttle under load. The fix is a KEK hierarchy (as in the artifact above) or a short-TTL in-memory DEK cache, not abandoning fine granularity.
- **Assuming KEK rotation re-encrypts your data.** Rotating the CMK in KMS produces a new key *version* and wraps future DEKs with it; DEKs already wrapped under the old version still unwrap fine (KMS keeps old versions live for exactly this reason) — but if the rotation was a response to a suspected compromise, the old key version must be explicitly retired/destroyed and every DEK it ever wrapped must be re-wrapped or the data re-encrypted. "We rotated the key" is not the same claim as "the compromised key can no longer decrypt anything." Depth in [[./L07-key-rotation-and-lifecycle.md|L07]].
- **Single-region KMS key as an availability blind spot.** If your CMK lives in one region and that region has an outage, every unwrap call fails even though your data plane (S3, DB) may be fine elsewhere — multi-region keys exist for exactly this failure mode but add key-material-sync scope to reason about.
- **Adopting HYOK for the compliance story without pricing the operational cost.** Holding your own key genuinely removes the cloud provider's ability to decrypt your data — but it also means your key manager's uptime is now a hard dependency for every read/write, including the cloud provider's own ability to serve you during an incident.
- **Treating envelope encryption as a substitute for reducing what data you hold at all.** Encrypting a field well is not the same as not having the field — data minimization and tokenization ([[./L08-tokenization-and-minimization.md|L08]]) remove data from scope entirely; envelope encryption only controls who can reveal it.
- **Granting `Decrypt` to a role that only ever needed to write.** A batch-export job, a data-science notebook role, or a backup-verification script often gets `kms:Decrypt` "just in case" during setup and never has it removed. That role is now part of the blast radius even though it never legitimately reads production plaintext — a compromised CI credential or a leaked notebook can use it to unwrap keys nobody expected it to hold. The write-only path only ever needs `GenerateDataKey`/`Encrypt`; if a job later needs to read, that's a deliberate, reviewable policy change, not a default.
- **No tested plan for what happens when the KMS call fails.** Every read and write now has a hard dependency on a network call to KMS succeeding. Teams that only test the happy path discover during a real KMS throttling event or regional blip that their retry logic is either absent (every read 500s) or unbounded (a retry storm that makes the throttling worse) — this needs the same "what's the actual failure mode" scrutiny as any other external dependency, not an assumption that "AWS is basically always up."

## Terms used

- **DEK (data encryption key)** — the key that actually encrypts the data; generated per unit of granularity (record/tenant/file), used briefly, then discarded or cached with a short TTL.
- **KEK (key encryption key)** — the key that wraps/unwraps DEKs; lives inside a KMS and (ideally) never leaves it in plaintext form.
- **Envelope encryption** — the two-layer pattern: DEK encrypts data, KEK encrypts DEK, both are stored/managed, only the KEK requires a trusted service.
- **KMS (key management service)** — the centralized service (AWS KMS, GCP Cloud KMS, Azure Key Vault, Vault transit) that holds KEKs, mediates access via IAM, and logs every key operation.
- **CMK (customer-managed key)** — a KMS key you create and control the policy/rotation/lifecycle of, as opposed to a provider-managed key the cloud creates and controls for you by default.
- **Provider-managed key** — the default key behind a one-checkbox "encrypt at rest" feature; you get confidentiality but no independent access control or audit trail over the key itself.
- **BYOK (bring your own key)** — key material generated outside the cloud provider (your own HSM) and imported into their KMS; the key still lives in their KMS after import.
- **HYOK (hold your own key)** — key material never leaves your own infrastructure; the cloud provider calls out to your external key manager for every unwrap (AWS XKS, GCP EKM).
- **Wrapping / unwrapping** — encrypting/decrypting a key (as opposed to data) with another key; the KMS-side operation.
- **Blast radius** — the scope of data exposed if one specific key is compromised; the variable that DEK granularity is chosen to control.
- **Key policy / IAM policy on a key** — the access-control document naming which principals may Encrypt/GenerateDataKey (write) vs Decrypt (read) vs administer (rotate/delete) a given KMS key.
- **HSM (hardware security module)** — tamper-resistant hardware that generates and stores key material such that it cannot be extracted in plaintext, underlying most KMS implementations.
- **Multi-region key** — a KMS key replicated across regions so unwrap calls survive a single-region outage, at the cost of key-material-sync complexity.

## Going deeper

- Siblings in this guide: this lesson assumes [[./L01-rest-transit-and-use.md|L01]]'s threat-model framing and [[./L03-encryption-at-rest.md|L03]]'s "at rest ≠ app-layer-safe" boundary. It feeds directly into [[./L05-field-vs-storage-level.md|L05]] (does the DEK protect a whole object/row, or one field?), [[./L06-secrets-vs-keys.md|L06]] (a DEK/KEK is a key, not a secret — different lifecycle), [[./L07-key-rotation-and-lifecycle.md|L07]] (rotation and crypto-shredding mechanics referenced above), [[./L08-tokenization-and-minimization.md|L08]] (removing data from the envelope's scope entirely), and [[./L10-org-wide-data-protection-program.md|L10]] (KMS key governance across many teams, not just one bucket).
- [[../secrets-management/_index.md|secrets-management]] — the single-secret version of this exact envelope pattern; read that guide first if this lesson's KMS mechanics felt unfamiliar.
- [[../aws/_index.md|aws]] — KMS key policies, `GenerateDataKey` semantics, grants vs key policies, and multi-region key replication in AWS specifically.
- [[../postgresql/_index.md|postgresql]] and [[../mongodb/_index.md|mongodb]] — how TDE/provider-managed at-rest encryption in a managed database relates to (and is not a substitute for) application-level envelope encryption of specific columns/fields.
- [[../privacy-compliance-law/_index.md|privacy-compliance-law]] — why auditors distinguish CMK from provider-managed keys, and what BYOK/HYOK are typically invoked to satisfy (data-residency and sovereign-control requirements).
- [[../threat-modeling/_index.md|threat-modeling]] — for formally stating the blast-radius target this lesson's artifact justifies against, before picking DEK granularity.
