# L07 — Key Rotation and Lifecycle Management

## Intuition

Think of a landlord who owns a 500-unit apartment building. Each unit has its own lock (a data-encryption key, one per tenant). The building's master key system — the thing a locksmith uses to cut all those unit keys — is itself protected behind one very well-guarded master key (a key-encryption key). When a tenant moves out, the landlord doesn't demolish the building or re-key every other unit. He re-keys *that one lock*, or simpler still, just throws away the only copy of that unit's key and changes the deadbolt. The building stands; the other 499 tenants never notice.

That's the whole chapter in one image. A key is not a fact you assert once ("we encrypt data") — it's a physical object with a birth, a working life, a retirement, and a death, and the *way* you manage that lifecycle determines whether rotation is a Tuesday-afternoon non-event or a multi-week fire drill, and whether "delete this customer's data" is a single `DELETE` statement or a doomed grep through petabytes of backups.

Lesson 6 drew the line between secrets (revoked) and keys (rotated). This lesson is what "rotated" actually means in practice: the stages a key moves through, how long it should live at each stage, what happens to the data under it when you move it along, and the one trick — crypto-shredding — that turns "destroy a key" into "delete data" without touching the data at all.

## What's actually happening

A cryptographic key is just a sequence of bits with a formally defined scope of legitimate use. Nothing about it is inherently permanent — deleting it is trivial (it's data, like any other data). What's hard is *deciding when it's safe to delete it*, and that's what lifecycle management formalizes. NIST SP 800-57 codifies this as a state machine so that "safe to delete" isn't a judgment call made under pressure during an incident.

**The six stages, in order:**

1. **Generate** — key material is created (ideally in an HSM or KMS, never by hand, never from a weak PRNG) but not yet trusted for real traffic. Pre-flight: is the algorithm/length still approved? Is it tagged with an owner, a purpose, a crypto-period?
2. **Activate** — the key is approved and distributed to whatever will use it. It can now be used to *encrypt and decrypt*.
3. **Use** — the operational phase. This is where a key spends most of its life: actively wrapping new DEKs, actively encrypting new records, actively decrypting reads.
4. **Deprecate** — the key is retired from new encryption but must still decrypt data that was written under it. This is the load-bearing stage that everyone underestimates: a key doesn't go from "in use" to "gone," it goes from "read-write" to "read-only," and it can sit here for a long time if you're doing lazy re-encryption (below).
5. **Archive** — the key is pulled out of the live path entirely (offline, cold storage, HSM export under seal, or "disabled" in your KMS) but retained because compliance, legal hold, disaster recovery, or an old backup snapshot might still need it. Nothing reads or writes with an archived key in normal operation — it only comes back out under an explicit recovery procedure.
6. **Destroy** — the key material is irrecoverably wiped. Any ciphertext still depending on it becomes permanently unrecoverable, forever. This is the only truly irreversible stage in the whole lifecycle.

If you've read NIST SP 800-57 directly, you'll see it collapses this into four coarser states — *pre-operational*, *operational*, *post-operational*, and *destroyed* — with generate/activate folding into pre-operational→operational, use/deprecate both living inside operational (split by whether the key still does new encryption), and archive sitting inside post-operational. The six-stage version used here is the practitioner's expansion of that model: it's the same state machine, just broken out at the granularity that actually maps to distinct operational decisions (a key in "deprecate" needs different monitoring and different access controls than a key in "archive," even though NIST files both under the same umbrella term). Use whichever granularity your compliance framework asks for — the underlying discipline doesn't change.

Why bother with a separate **archive** stage instead of going straight from deprecate to destroy? Because "nothing currently decrypts with this key" and "it is safe to permanently destroy this key" are different claims. A backup snapshot taken six months ago might still be sitting in cold storage, encrypted under a key you deprecated five months ago. If you destroy that key the moment live traffic stops using it, that backup becomes silently unrecoverable — and you won't find out until the day you actually need to restore from it. Archive is the deliberate pause that exists specifically to let backup retention windows, legal holds, and audit requirements run out *before* you take the irreversible step.

**Crypto-period** is the span of time a specific key is authorized for the *originator-usage* function (encrypting new data) — NIST also distinguishes a separate, usually longer, *recipient-usage* period (decrypting old data), which is exactly the "deprecate" stage above. Crypto-period isn't a security theater number, it's a real cost-benefit line:

- Longer crypto-period → more ciphertext accumulates under one key, which means (a) a bigger blast radius if that key is ever compromised, and (b) more cryptanalytic material an attacker could theoretically stockpile against a single key.
- Shorter crypto-period → more rotation events, and rotation is one of the more common self-inflicted outage causes in production systems (bugs in key-lookup code, missed re-wrap jobs, cache invalidation gaps).

The reason a **KEK** (key-encryption key) and a **DEK** (data-encryption key) get *different* rotation cadences isn't arbitrary — it falls straight out of blast radius. A KEK in an envelope-encryption scheme (see L04) might protect the wrapped copies of *every tenant's* DEK, so its crypto-period is short and its rotation is tightly governed. A DEK protects one tenant's or one record's worth of data, so its blast radius is already small by design — rotating it on a fixed calendar buys little, and most mature setups only rotate a DEK *reactively* (suspected compromise, algorithm deprecation, tenant offboarding) rather than proactively.

There's a subtlety that trips people up in managed clouds: **AWS KMS "automatic key rotation"** on a symmetric customer-managed key does not change the key's ARN and does not require you to re-wrap anything. AWS internally versions the backing key material and transparently picks the right version to decrypt old ciphertext while encrypting new ciphertext with the newest version. From your application's point of view, nothing changed — this is *managed rotation*. Contrast this with rotating a **DEK you own** (a row in your own database) or a **self-managed KEK** (Vault Transit, an on-prem HSM) — there, rotation mints a brand-new key identifier, and *you* are responsible for tracking which ciphertext was wrapped under which key version and orchestrating the re-wrap. This is *identifier rotation*, and it's where all the operational complexity in this lesson actually lives.

Crypto-periods aren't one universal number — they track how exposed a key is and how expensive rotating it is:

| Key type | Typical crypto-period | Why |
|---|---|---|
| TLS leaf certificate (see L02) | 90 days (Let's Encrypt default) to 1 year | Cheap to reissue, fully automatable, short exposure window matters more than convenience |
| Root/intermediate CA key | 5–20 years | Rotation means re-distributing trust anchors to every client on earth — deliberately rare and heavily ceremonial |
| Database TDE / storage-engine key | ~1 year | Protects an entire database's data-at-rest; moderate blast radius, moderate rotation cost |
| KMS-managed KEK (envelope encryption) | 1 year (often automatic/transparent) | High blast radius, but managed rotation makes the cost near zero, so the period can stay conservative |
| Per-tenant / per-record DEK | Event-driven, not calendar | Blast radius is already tiny by design; proactive rotation adds cost without proportional benefit |

The pattern: the more data or trust a single key concentrates, the shorter its calendar crypto-period *should* be — except when the platform makes rotation free (managed KMS rotation), in which case a longer nominal period is fine because the real protection comes from destroying old versions on a schedule, not from the calendar number itself.

## The workflow

A generic rotation runbook, whether you're rotating a KEK or a DEK:

1. **Classify the key.** What's its blast radius — one record, one tenant, one service, or the whole fleet? This sets its governance tier and crypto-period. A root KEK gets quarterly review and dual-control destroy; a per-tenant DEK gets none of that ceremony.
2. **Pick the trigger.** Calendar-based (fixed interval) or event-based (something happened that invalidates the current key's trust). Most mature programs run both: a calendar backstop plus event-driven early rotation.

   | Trigger type | Examples | Typically drives |
   |---|---|---|
   | Calendar | Annual crypto-period expiry, quarterly compliance-mandated review | Routine, plannable rotation — usually lazy or hybrid re-encryption |
   | Personnel event | Engineer with `Decrypt` access offboards, on-call rotation with break-glass key access ends | KEK rotation, sometimes DEK rotation for anything that engineer directly touched |
   | Compromise / suspected exposure | Leaked credential, breached host, anomalous decrypt volume in audit logs | Emergency rotation (see below) — eager wherever feasible |
   | Algorithm deprecation | NIST withdraws approval for a cipher/mode, key length falls below current guidance | Fleet-wide rotation, planned over months, high crypto-agility requirement |
   | Data-subject event | Tenant offboards, GDPR erasure request, contract termination | Crypto-shredding the specific DEK — not a rotation at all, a destroy |
3. **Mint the new key version and activate it for encryption only.** The old version moves to deprecated — it can still decrypt, it just stops being handed out for new writes.
4. **Choose the re-encryption strategy** — this is the actual engineering decision:

   | Strategy | How it works | Best when | Cost |
   |---|---|---|---|
   | **Eager** | Re-encrypt all existing ciphertext under the new key immediately, in one coordinated pass | Suspected compromise, regulatory deadline, small dataset | High I/O/compute spike, needs capacity planning, real outage risk if rushed |
   | **Lazy** | New key used for new writes only; old ciphertext stays under the old key until it's naturally read-modified-written | Routine calendar rotation, large datasets, no active threat | Old key must stay "live for decrypt" indefinitely — extends your attack surface and delays true destroy |
   | **Hybrid (lazy + deadline)** | Lazy by default, plus a background sweep job with a hard deadline (e.g., "fully migrated within 90 days") | Most production systems | Best of both, but needs a tracked completion metric, not just "eventually" |

5. **Track key version in the ciphertext's own metadata**, not in a side table you might forget to update. Every stored ciphertext needs to self-describe which key wrapped it, so multiple key generations can coexist safely during the transition. This is the mechanical core of **crypto-agility** — without it, lazy rotation is impossible and you're stuck doing eager rotation, in a panic, every single time.
6. **Monitor the tail.** Alert on ciphertext still pointing at a deprecated key past its migration deadline; force-touch the stragglers rather than letting the deprecated key live forever "just in case."
7. **Archive** the deprecated key once nothing live references it for decrypt, but retain it for whatever backup/DR/legal-hold window your compliance posture requires (often 30–90 days past last use, sometimes years for regulated data).
8. **Destroy**, only after the archive retention window expires and you've explicitly verified no backup, snapshot, replica, or cache still needs it. Treat destroy as data-loss-equivalent — require dual control (M-of-N approval) the same way you'd require it for `DROP DATABASE` in production.
9. **Crypto-shredding is the shortcut around all of that.** Instead of waiting out the archive/destroy timers, you jump a *DEK* straight from active/deprecated to destroyed the moment its data subject needs to be forgotten. Destroying that one small key renders every byte it ever encrypted permanently unrecoverable ciphertext — without touching the underlying data at all. That's deletion-by-proxy, and it only works because envelope encryption made the DEK small, disposable, and independently destructible in the first place.

**The special case: emergency rotation on suspected compromise.** The routine workflow above assumes you have time. A compromise doesn't give you that luxury, and the sequence inverts:

1. Revoke access first, don't wait for a clean rotation window — pull the IAM policy, disable the KMS key, or kill the Vault token *before* you've minted a replacement.
2. Mint and activate a replacement key immediately, even if downstream re-encryption will take days.
3. Force eager re-encryption on anything you can afford to touch synchronously (small/critical datasets); accept a hybrid lazy-with-short-deadline for anything too large to do all at once.
4. Treat the old key as compromised, not merely deprecated — it does not get a leisurely archive period. Once you're confident no live ciphertext still depends on it for decrypt, destroy it on an accelerated timeline, overriding the normal retention window if your provider allows it.
5. Assume any plaintext the old key ever protected may already be in the attacker's hands — rotation limits *future* exposure, it does not undo past exposure. That's an incident-response and disclosure question, not a key-management one.

## Produce the artifact

Below is a real key-rotation runbook for one KMS key in a multi-tenant SaaS: an AWS KMS customer-managed key (`tenant-data-kek`) that wraps one DEK per tenant, plus the crypto-shredding procedure that piggybacks on the same key hierarchy.

```markdown
# Key Rotation Runbook — tenant-data-kek

## Key identity
- Type: KEK (key-encryption key), AWS KMS symmetric customer-managed key
- ARN: arn:aws:kms:us-east-1:123456789012:key/8f2c...   (alias: alias/tenant-data-kek)
- Protects: ~40,000 per-tenant DEKs, stored wrapped in `tenant_keys.dek_wrapped`
- Blast radius if compromised: every tenant's data (this is the whole reason it gets
  its own review cadence, separate from any single DEK)

## Crypto-period & rotation trigger
- Calendar: AWS KMS automatic annual rotation is ENABLED on this CMK.
  - This is *managed rotation*: the key ARN never changes, AWS transparently keeps
    old backing-key-material versions available for decrypt. No application code
    changes, no re-wrap job needed for the KEK itself.
- Event-based override (triggers an immediate manual rotation regardless of calendar):
  - Any engineer with `kms:Decrypt` on this key offboards
  - Suspected compromise of any host holding an IAM role scoped to this key
  - AWS deprecates the underlying algorithm (currently AES-256-GCM — no action needed)

## Re-encryption strategy: LAZY (KEK rotation), N/A for DEKs
- Because AWS KMS automatic rotation is transparent, there is *no re-encryption
  needed at all* for KEK rotation — old DEK wrap-ciphertexts still decrypt fine
  under the versioned backing key.
- Per-tenant DEKs are NOT proactively rotated on a calendar. They rotate only on
  event: tenant requests it, suspected exposure, or the tenant offboards (see
  crypto-shredding below). This is a deliberate choice — DEK blast radius is
  already one tenant, so calendar rotation buys negligible security for real
  operational cost against ~40k keys.
- If a DEK IS rotated (compromise), strategy is HYBRID: new writes use the new
  DEK immediately; a background job re-encrypts that tenant's existing objects
  within a 14-day deadline (tenant-scoped datasets are small enough for eager-ish
  cleanup without a fleet-wide outage risk).

## Ciphertext versioning (crypto-agility)
Every stored object carries its own envelope header so old and new key
generations coexist safely mid-rotation:

    {
      "ciphertext": "base64...",
      "kek_alias": "alias/tenant-data-kek",
      "dek_id": "dek_4471_v2",
      "algo": "AES-256-GCM"
    }

Tenant DEK table:

    CREATE TABLE tenant_keys (
      tenant_id     BIGINT PRIMARY KEY,
      dek_wrapped   BYTEA       NOT NULL,   -- ciphertext of the DEK, wrapped by tenant-data-kek
      dek_version   INT         NOT NULL DEFAULT 1,
      status        TEXT        NOT NULL DEFAULT 'active', -- active | deprecated | destroyed
      created_at    TIMESTAMPTZ NOT NULL DEFAULT now(),
      destroyed_at  TIMESTAMPTZ
    );

## Worked example: crypto-shredding tenant 4471

Tenant 4471 exercises their deletion right (GDPR Art. 17 / contractual offboarding
SLA: erase within 30 days). Their data lives across an S3 bucket, a Postgres
table, and a search index — millions of records total. We do NOT touch any of
that data.

1. **Revoke access.** Disable the tenant's application-level access immediately.
2. **Mark the DEK deprecated**, not destroyed yet — this stops any in-flight
   background job from re-wrapping it and buys a short grace window in case the
   deletion request itself needs to be reversed (e.g. fraud-triggered false
   positive on the request):

       UPDATE tenant_keys SET status = 'deprecated' WHERE tenant_id = 4471;

3. **Grace/legal-hold check** (24–72h): confirm no active legal hold, no pending
   billing dispute, no fraud investigation blocking deletion.
4. **Destroy the DEK — this is the whole erasure**, executed as an actual
   destructive delete of the wrapped key material, not a soft status flag:

       UPDATE tenant_keys
       SET dek_wrapped = NULL, status = 'destroyed', destroyed_at = now()
       WHERE tenant_id = 4471;

   Note this is NOT a KMS `ScheduleKeyDeletion` call — the DEK was never a KMS
   resource, it's an opaque ciphertext blob we generated and stored ourselves.
   That means there's no mandatory 7–30 day AWS waiting period to work around;
   a single `UPDATE`/`DELETE` on our own row is instant and final. This is
   *exactly* why the shreddable unit should be a DEK you control, not the KEK.
5. **Verify no plaintext survives elsewhere.** The DEK's death only shreds the
   *primary store's* ciphertext. Explicitly check and purge:
   - Backups taken before step 4 (they still hold the old wrapped DEK — either
     wait out the backup retention window or scrub the tenant's row from the
     backup catalog per its own retention policy)
   - Search/analytics mirrors that may hold decrypted copies of fields
   - Application logs that may have captured plaintext at ingestion time
   - CDN or read-replica caches with lagged, already-decrypted content
6. **Leave the bulk ciphertext in place.** The S3 objects, Postgres rows, and
   search documents for tenant 4471 remain physically present but are now
   permanently unrecoverable random-looking bytes. A background job may
   eventually bulk-delete them for storage-cost reasons, but from a *compliance*
   standpoint, erasure was already complete the moment the DEK was destroyed
   in step 4.
7. **Audit trail.** Record who approved the deletion, when the DEK was
   destroyed, and the verification checklist result from step 5 — this is the
   evidence you show an auditor, not a screenshot of the S3 console.
```

## Pitfalls

- **Rotating the KEK but never re-wrapping/tracking old DEK ciphertext's key version.** If you eventually destroy the old KEK version outside of managed rotation (e.g., moving providers), any DEK still wrapped under it becomes permanently unreadable — an accidental, silent crypto-shred of data you meant to keep.
- **Confusing "rotate" with "protect."** Rotating a KEK on a calendar, by itself, buys you almost nothing if the old key version is still retained and still trusted for decrypt (which it normally is, during deprecate). Compliance checkboxes that just say "we rotate keys quarterly" without a real destroy-the-old-version step are rotation theater.
- **Eager re-encryption at scale without capacity planning.** Fanning out millions of `Decrypt`/`Encrypt` calls against a KMS during an incident response will hit request-rate quotas (AWS KMS has default per-second limits) and can turn a key-compromise response into a self-inflicted outage.
- **No key version in the ciphertext metadata.** Without it, lazy rotation is structurally impossible — you're forced into all-or-nothing eager rotation every time, or into keeping every historical key alive forever ("key sprawl"), which quietly grows your blast radius over the years.
- **Treating crypto-shredding as a full "right to erasure" mechanism on its own.** Destroying the DEK renders the *primary* ciphertext unrecoverable, but does nothing to plaintext copies already sitting in backups made before deletion, search/analytics mirrors, logs, or caches. Erasure workflows need an explicit fan-out checklist, not just "delete the key."
- **Forgetting the KMS destroy waiting period.** A managed CMK can't be hard-deleted instantly — AWS KMS enforces a 7–30 day `ScheduleKeyDeletion` window. If your compliance SLA needs faster erasure than that, the shreddable unit has to be a DEK you store and control yourself, not the KEK.
- **No dual control on destroy.** A single compromised credential with delete permission on a KEK can permanently destroy access to every tenant's data behind it — this is an availability/integrity risk, not just a confidentiality one, and deserves the same M-of-N approval you'd put on `DROP DATABASE` in production.
- **Rotating without a rollback plan.** If new key material turns out to be bad (bug in the wrap logic, wrong algorithm parameter) after you've already started deprecating the old key, you can end up unable to cleanly decrypt either generation. Always keep the old key fully live for decrypt until the new key has been verified against real traffic.
- **Shredding the wrong layer of the hierarchy.** Destroying a KEK to "delete" one tenant's data is like burning down the whole apartment building to evict one tenant — it takes every other tenant's DEK (and therefore every other tenant's data) down with it. Crypto-shredding only works cleanly when the unit you destroy has exactly the blast radius you intend to erase; that's why per-tenant DEKs exist in the first place.
- **Skipping the "verify decrypt" step before deprecating.** Activating a new key version and immediately deprecating the old one, without confirming the new key actually round-trips correctly against real production data, turns any latent bug in the new key path into an outage that surfaces the moment the old key's grace window closes.

## Terms used

- **Crypto-period** — the authorized lifetime of a key for encrypting new data (originator-usage); a separate, usually longer, period covers decrypting old data (recipient-usage), which maps to the deprecate stage.
- **KEK / DEK** — key-encryption key and data-encryption key, the two tiers of envelope encryption (see L04); rotation cadence differs because blast radius differs.
- **Managed rotation vs. identifier rotation** — managed rotation (e.g. AWS KMS automatic CMK rotation) keeps the same key identifier and handles old-version decrypt transparently; identifier rotation mints a new key ID and pushes re-wrap responsibility onto the application.
- **Lazy re-encryption** — new key used only for new writes; old ciphertext migrates opportunistically or via a background sweep with a deadline.
- **Eager re-encryption** — all existing ciphertext is re-encrypted under the new key immediately, in one coordinated pass.
- **Crypto-shredding** — destroying a key (typically a DEK) to render everything it encrypted permanently unrecoverable, used as a deletion mechanism instead of deleting the underlying data.
- **Crypto-agility** — a system's ability to run multiple key/algorithm generations concurrently (via versioned ciphertext metadata) and swap primitives without a rearchitect.
- **Archive vs. destroy** — archive is offline/cold retention for compliance or recovery, still reversible; destroy is the irreversible final wipe of key material.
- **Dual control / M-of-N approval** — requiring multiple independent approvers for irreversible key operations (destroy), analogous to production database safeguards.
- **NIST SP 800-57** — the standard reference for key-management lifecycle states and crypto-period guidance used throughout this lesson.

## Going deeper

- [[./L04-envelope-encryption-and-kms.md]] — the KEK/DEK split this lesson's rotation strategy is built on; re-read it if the "why does rotation cost decouple from data volume" point in this lesson didn't land, since that's purely a consequence of envelope encryption's structure.
- [[./L06-secrets-vs-keys.md]] — why keys rotate and deprecate while secrets are simply revoked; this lesson is the "rotate" half of that distinction made concrete.
- [[./L08-tokenization-and-minimization.md]] — the alternative strategy to everything in this lesson: instead of managing the lifecycle of a key that protects sensitive data in place, remove the sensitive data from the system entirely so there's no key lifecycle to manage for it.
- [[./L09-encryption-in-use.md]] — what happens to key lifecycle when computation itself needs to touch protected data; confidential computing and enclaves introduce their own attestation-bound key material with a lifecycle stricter than anything covered here.
- [[./L10-org-wide-data-protection-program.md]] — this lesson covers one key's runbook; L10 covers running this discipline consistently across every team, service, and KMS in an organization, plus the incident-response playbook for a real key compromise.
- `../secrets-management/_index.md` — the sibling discipline for credential rotation and revocation; useful for contrasting how differently that lifecycle is shaped compared to the one in this lesson.
- `../aws/_index.md` — AWS KMS mechanics referenced here in depth (automatic rotation semantics, `ScheduleKeyDeletion` waiting periods, per-second API request quotas that bite during eager re-encryption).
- `../privacy-compliance-law/_index.md` — the legal deadlines (GDPR Art. 17 right to erasure, contractual offboarding SLAs) that crypto-shredding is most often built to satisfy, and where the line is between "erased" and "still technically recoverable" in a regulator's eyes.
- `../database-internals/_index.md` — how transparent data encryption and storage-engine-level encryption interact with key rotation underneath a database, as opposed to the application-layer envelope encryption this lesson focuses on.
- Outside the corpus: NIST SP 800-57 Part 1 (key-management recommendations, the source of the lifecycle model used here), the AWS KMS documentation on automatic key rotation for customer-managed keys, and HashiCorp Vault's Transit secrets engine docs on `rotate` / `rewrap` as a self-managed alternative to a cloud KMS.
