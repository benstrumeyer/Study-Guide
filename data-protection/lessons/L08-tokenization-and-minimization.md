# L08 — Tokenization and Data Minimization

## Intuition

Every lesson so far in this guide has been about protecting a copy of sensitive data wherever it happens to live — encrypt the disk, encrypt the wire, encrypt the field, rotate the key. Tokenization asks a different, more radical question: does this system need to hold a copy of the sensitive data at all?

Think about a coat check at a theater. You could hand your coat to the usher and trust them to guard it carefully — lock the coat room, install cameras, vet the staff (that's encryption: protect the valuable thing in place, and trust a control to keep it safe). Or you could hand your coat to the coat check, and instead get back a numbered claim ticket that means nothing to anyone else. If a pickpocket lifts the ticket out of your bag, they get a piece of paper with a number on it. They can't wear it, sell it, or use it to claim anyone's coat but yours, and only at that one counter. The coat itself never left the coat room, and the coat room is the only place in the whole building anyone needs to harden.

That claim ticket is a token. It has no mathematical relationship to the coat — you cannot derive "gray wool overcoat, size 42" from the number "4471" no matter how hard you study it. Compare that to encryption: ciphertext *is* a mathematical function of the plaintext and the key. If you have the key, the ciphertext gives up the plaintext deterministically, every time, by design — that's what makes it reversible. A token, done correctly, has no such derivation. Its meaning exists only as a row in a lookup table (or as output of a keyed transform) sitting in one deliberately narrow, hardened system. Steal the token from anywhere else in the world, and you have a claim ticket to a coat room you can't reach.

This is why tokenization is filed under "data minimization" rather than "stronger encryption." It doesn't make the copy of the sensitive data harder to break — it removes the copy from every system except the one that was designed from the ground up to hold it. Every other system in your architecture — the app database, the analytics warehouse, the logs, the backups, the BI dashboards — stops being a place where the sensitive value can leak, not because it's better defended, but because it was never there. And because it was never there, that system usually stops being a system an auditor needs to inspect. That compliance-scope shrinkage isn't a side benefit bolted on afterward — it's the direct, mechanical consequence of minimization, and it's often the reason tokenization gets funded when "better encryption" doesn't.

It's worth being precise about why this is a genuinely different move from everything in L02–L07, not just a fancier version of it. Envelope encryption (L04) answers "how do I protect this copy of the data, in this system, well enough that a breach of the system doesn't mean a breach of the data." Tokenization answers a prior question: "does this system need a copy of the data at all, or does it just need something that behaves like one — something it can store, index, join on, and pass around, without that thing ever being useful outside the one place designed to reverse it?" Most systems, once you actually ask, only need the second thing. A customer-support tool doesn't need the real SSN to pull up an account; it needs a stable value that reliably identifies "this SSN" without being "this SSN." An analytics warehouse computing churn by payment method doesn't need the real PAN; it needs to know two transactions used the same card. Once you notice how rarely the *real* value is actually required outside one or two systems, tokenization stops looking like an exotic PCI-specific technique and starts looking like the default you should reach for before reaching for field-level encryption at all.

## What's actually happening

**Tokenization** replaces a sensitive value with a surrogate — the token — that carries no exploitable mathematical relationship to the original value on its own. Reversing a token back to the real value (**detokenization**) requires access to a specific, separate system: either a lookup table (a **token vault**) or a keyed algorithm that only the token-issuing system controls. The defining property is that possessing the token, by itself, tells an attacker nothing. Possessing ciphertext plus the key tells an attacker everything. That's the whole distinction in one sentence.

There are two structurally different ways to build this.

**Vaulted tokenization.** A dedicated service — the token vault — holds a mapping table: `token ↔ real_value`, generated using a random or pseudorandom value with no derivable relationship to the input. Every other system stores only the token. To get the real value back, a system has to make an authenticated network call to the vault and ask it to detokenize a specific token; the vault enforces its own access control, logging, and rate limiting on that call. The real value never leaves the vault except across that one narrow, auditable interface. This is how most PCI tokenization products (Braintree, Stripe, TokenEx, a self-hosted HSM-backed vault) actually work.

**Vaultless tokenization**, most commonly implemented as **format-preserving encryption (FPE)** — NIST modes FF1 or FF3-1 built on AES — derives the token algorithmically from the real value and a secret key, with no lookup table anywhere. The output is deterministic (same input, same key → same token, every time) and preserves the format of the original (a 16-digit card number tokenizes to another 16-digit string that passes a Luhn check, an SSN to another 9-digit string), which is valuable when downstream systems have hard-coded format validation you don't want to touch. Detokenization is just running the algorithm in reverse with the key — there's no vault to call, no network hop, no lookup latency, and it scales horizontally with zero shared state.

Here's the part worth being honest about: vaultless tokenization is, structurally, a form of deterministic encryption wearing a token-shaped costume. The "no vault" property is real and genuinely useful for scale, but the security boundary hasn't disappeared — it's moved entirely onto the key. Whoever holds the FPE key can regenerate every original value from every token instantly, with no vault breach required, no audit trail beyond whatever you bolted onto key access, and no ability to selectively revoke one record's exposure without re-keying the whole dataset. A vault breach requires exfiltrating a database *and* getting through the vault's access controls on the way. A key breach for vaultless tokenization requires exfiltrating one key. Treat the FPE key with exactly the paranoia you'd give a KEK in L07 — because that's what it functionally is.

| | Vaulted | Vaultless (FPE) |
|---|---|---|
| Reversal mechanism | Network call to vault, vault enforces access control | Local decrypt with the key, no network call |
| Token-to-value relationship | None (random/sequential, no derivation possible) | Deterministic function of value + key |
| Format preservation | Whatever the vault is built to return (often arbitrary) | Native strength — this is FPE's whole purpose |
| Scalability | Bounded by vault throughput/availability; adds a hop | Scales horizontally, no shared state, no added latency |
| Single point of compromise | The vault database + its access controls | The FPE key (holds it, regenerates everything) |
| Selective revocation | Delete one row → that record is permanently unrecoverable | Not possible per-record; only full re-key |
| Operational burden | Run and harden a highly-available service | Run key management (already-solved territory from L04/L07) |
| Best fit | High-value fields (PANs, SSNs) where a hard perimeter matters more than latency | High-volume, format-constrained fields needing speed and no added infrastructure |

Both approaches share a property that's easy to miss: neither one, by itself, guarantees the token is *useless* to an attacker in every sense. A vaulted token that's issued sequentially or predictably (`tok_000001`, `tok_000002`) leaks metadata — enrollment order, approximate account age, relative volume — even though it can't be reversed to the PAN. A vaultless FPE token, being deterministic, leaks *equality*: two systems can tell that two transactions used the same card without either one knowing what the card number is, which is sometimes exactly what you want (fraud correlation) and sometimes a re-identification risk you didn't sign up for (see Pitfalls). "Can't be reversed" and "leaks nothing at all" are not the same claim, and conflating them is a common source of false confidence in a tokenization design review.

**Tokenization vs. encryption vs. masking vs. pseudonymization** — four words people use interchangeably that mean structurally different things:

- **Encryption** (L02–L07): reversible via a key, and the ciphertext is a direct mathematical function of the plaintext. A system storing ciphertext is still, in most compliance frameworks, considered to be *storing the regulated data* — PCI-DSS in particular does not reduce audit scope just because the PAN column is encrypted; the system holding that column is still in scope because it holds a reversible copy.
- **Tokenization**: reversible only through a deliberately separate system or a specific key never exposed to the token holder. This separation of "holds the surrogate" from "can reverse the surrogate" is exactly what lets a system fall out of regulatory scope for the underlying value, discussed below.
- **Masking**: irreversibly (usually) obscuring *part* of a value for display — `4111 •••• •••• 1234` — while the full value still exists, unmasked, somewhere in storage. Masking is a UI/display control, not a storage security control. "We mask card numbers on screen" says nothing about what's sitting in the database behind that screen.
- **Pseudonymization**: GDPR's term (Art. 4(5)) for replacing identifying fields with a pseudonym that can only be re-linked to the individual using additional information kept separately — which is, architecturally, the exact same pattern as tokenization. The GDPR-specific wrinkle: pseudonymized data is still legally "personal data" under GDPR, because it remains re-identifiable in principle, which distinguishes it sharply from **anonymization** (irreversible removal of identifying capability — no key, no vault, no way back, and once genuinely anonymized, GDPR no longer applies to it at all). Tokenization is a pseudonymization technique, not an anonymization technique — never describe a tokenized dataset as "anonymized" in a legal or compliance document.

A quick decision table for which of the four to reach for on a given field:

| Need | Reach for |
|---|---|
| Field must be fully unusable outside one hardened system, and reversible when legitimately needed | Tokenization (vaulted or vaultless) |
| Field just needs to be hidden from casual view on a screen, real value still needed in storage | Masking |
| Field must remain "personal data" under GDPR but be re-linkable only via separately-held key material | Pseudonymization (in practice, built the same way as tokenization) |
| Field must permanently stop being personal data at all, including for GDPR purposes | Anonymization (a much stronger, statistical guarantee — k-anonymity, differential privacy — out of scope for this lesson) |
| Field needs strong-but-simple protection in place, with the value's own system remaining in scope | Field-level encryption (L05), not tokenization |

**Compliance-scope reduction** is the mechanical payoff, and PCI-DSS is the cleanest worked example of how it actually functions. Under the PCI Council's tokenization guidance, if a system stores, processes, or transmits only tokens — and cannot, on its own, reverse a token back to the PAN — that system can be removed from full PCI-DSS scope (typically dropping from a full SAQ D assessment to a lighter SAQ A or SAQ A-EP, depending on how card capture is architected). The token vault itself absorbs essentially all of the PCI-DSS burden: quarterly ASV scans, strict network segmentation, background-checked personnel, key-management controls, annual on-site assessment. Every other system that used to touch the PAN — the app database, its read replicas, the nightly backups, the log pipeline, the analytics warehouse, the customer-support tool where an agent looks up an order — sheds that burden entirely, because none of them can produce a real card number even under full compromise. The same mechanism generalizes past PCI: tokenizing SSNs shrinks the set of systems in scope for state breach-notification laws and internal access reviews; tokenizing health identifiers shrinks the set of systems that need HIPAA-grade audit logging. Fewer systems holding the reversible value means fewer systems anyone has to defend, encrypt-at-rest-audit, background-check staff for, or notify regulators about when something goes wrong.

## The workflow

1. **Map every system that currently touches the raw sensitive value.** This is the same hop-by-hop exercise as L01 — app DB, replicas, backups, logs, analytics warehouse, support tooling, CSV exports someone runs monthly. Assume the map is longer than anyone remembers.

2. **Separate "needs the real value" from "needs a stable reference to it."** Usually only one or two systems in the whole map actually need the raw value to function — the payment processor that must submit the real PAN to the card network, the underwriter that must run a real SSN through a credit bureau. Everyone else — billing history, customer support lookup, analytics cohorts, fraud scoring on transaction patterns — only ever needs *something that reliably identifies this customer's card/SSN*, not the value itself.

3. **Choose vaulted or vaultless** using the table above: reach for vaulted when you want a hard, auditable perimeter and the ability to destroy one record's recoverability outright; reach for vaultless/FPE when you need format compatibility with legacy validation, horizontal scale, and no added network hop, and you're prepared to treat the FPE key with KEK-grade rigor.

4. **Stand up the tokenization boundary as its own hardened system**, scoped IAM narrowly to the handful of callers that legitimately need to tokenize or detokenize, with every detokenize call logged and rate-limited.

5. **Tokenize as close to the point of capture as possible.** The earlier the raw value is converted to a token, the smaller the set of systems that ever touch it. The gold-standard pattern for card data is tokenizing inside a hosted iframe/SDK supplied by the processor, so the raw PAN never even reaches your servers — your backend only ever sees the token.

6. **Propagate tokens everywhere downstream** — app DB columns, logs, search indexes, the data warehouse — so the surrogate, not the real value, is what gets replicated, backed up, and queried.

7. **Re-scope every system that now only holds tokens.** For each one, formally move it out of the sensitive-data inventory and out of whatever compliance framework's audit list it used to sit on, and write down why (it cannot reverse a token to the real value on its own).

8. **Verify the boundary holds under compromise.** Confirm no downstream system's credentials can call the vault/key at scale — rate-limit and alert on bulk detokenization, because a token vault that will detokenize anything an authenticated caller asks for has just quietly reintroduced the same single-point-of-failure a leaked encryption key would create.

9. **Design deletion and erasure requests around the vault, not the downstream copies.** A GDPR/CCPA right-to-erasure request for a tokenized field is answered by deleting the vault row (or, for FPE, is structurally impossible to answer per-record — another reason vaulted often wins for personal data specifically). Downstream systems holding only the now-orphaned token don't need to be touched at all, because the token was never personal data on its own once the vault entry is gone.

10. **Watch for token sprawl across vendors.** A payment processor token, a separate fraud-vendor token, and an internal vault token for the same underlying card number are common in real systems that layer several third-party services. Each one is a legitimate minimization boundary on its own, but track which token belongs to which vault — conflating them, or building logic that assumes "a token" is interchangeable across vendors, reintroduces exactly the confusion tokenization was supposed to eliminate.

## Produce the artifact

**System**: PulseBill, a subscription billing service. Today, `billing.card_number` stores the customer's PAN as ciphertext, envelope-encrypted per L04 (DEK per row, KEK in KMS) directly in the primary Postgres database, replicated to a read replica, backed up nightly to S3, and periodically pulled into the analytics warehouse for churn/LTV modeling.

Before, the real PAN exists — reversibly — in five places:

```
Checkout form --(1)--> ECS app server --(2)--> Postgres primary --(3)--> read replica
                                                       |
                                                      (4) nightly pg_dump
                                                       v                --(5)--> analytics warehouse
                                                  S3 backup bucket           (nightly ETL pull)
```

Every one of those five boxes is a full PCI-DSS SAQ D system today: encrypted, yes (per L04), but still holding a reversible copy, still requiring quarterly ASV scans, network segmentation, and background-checked access.

**Redesign**: switch the field from encrypted-in-place to vaulted tokenization.

Before:

```sql
-- billing.subscriptions
id           uuid
customer_id  uuid
card_number  bytea   -- AES-256-GCM ciphertext, DEK wrapped by KMS KEK
card_last4   text    -- for display, redundant with the encrypted value
status       text
```

After:

```sql
-- billing.subscriptions
id           uuid
customer_id  uuid
card_token   text    -- e.g. "tok_9f3a7c21e8b4", opaque, meaningless outside the vault
card_last4   text    -- unchanged; vault returns this as non-sensitive metadata at tokenize time
status       text
```

```python
# Point of capture — card data goes straight from the client to the vault's
# hosted field, and PulseBill's own backend never receives the raw PAN.
token_response = card_vault.tokenize(hosted_field_session_id)
subscription.card_token = token_response.token       # "tok_9f3a7c21e8b4"
subscription.card_last4 = token_response.last4        # "1234", safe to store/display

# Charging a subscription — the only call in the whole system that ever
# causes the real PAN to exist in memory anywhere, and it happens inside
# the vault/processor boundary, not inside PulseBill.
charge = payment_processor.charge(
    token=subscription.card_token,   # processor detokenizes on its side, PulseBill never does
    amount=plan.price,
)
```

I'm choosing **vaulted** here over vaultless/FPE for one deliberate reason: PulseBill's downstream systems (support tooling, analytics warehouse, logs) have no legacy dependency on the card number's 16-digit format — nothing in the system ever validates or displays the token as if it were a real PAN — so FPE's main advantage (format compatibility) buys nothing, while its main cost (an AES key that can regenerate every customer's PAN if it leaks) is pure downside. A vaulted token also lets support permanently and individually revoke a single customer's stored card by deleting one vault row, with zero effect on anyone else's data or any need to re-key the dataset — closer in spirit to the crypto-shredding pattern from L07, but without even needing a key at all.

**Compliance-scope justification**: Before this change, `billing.subscriptions` — and every replica, backup, and warehouse copy derived from it — stored a reversible copy of the PAN and sat fully in PCI-DSS scope as SAQ D systems: quarterly ASV vulnerability scans, annual on-site assessment, strict network segmentation, background checks on anyone with DB access, and breach-notification exposure if any of those copies were ever compromised. After this change, none of those systems can produce a real card number under any level of compromise — a stolen backup, a leaked replica credential, or a full read of the analytics warehouse yields nothing but opaque tokens.

| System | Before | After | Why |
|---|---|---|---|
| Postgres primary | SAQ D | Out of PCI scope | Column holds `card_token` only, no reversal capability |
| Read replica | SAQ D | Out of PCI scope | Replicates only the token column |
| Nightly S3 backup | SAQ D | Out of PCI scope | Backup of a database that never held a reversible PAN |
| Analytics warehouse | SAQ D | Out of PCI scope | ETL pulls the token; churn/LTV joins work fine on a stable opaque ID |
| Checkout flow / PulseBill backend | SAQ D | SAQ A-EP | Still initiates checkout and redirects to a hosted field, but never receives the raw PAN |
| Payment processor's vault | N/A (didn't exist) | Full PCI Level 1 (theirs) | Absorbs the entire reversible-PAN burden; already certified as part of the vendor relationship |

That drops four internal systems out of PCI-DSS scope entirely and reduces PulseBill's own assessment from SAQ D to SAQ A-EP. Support engineers, analysts, and on-call SREs who used to require PCI-relevant access reviews because their systems held reversible card data no longer need them, because the systems they touch structurally cannot produce a PAN — the audit conversation moves from "prove every one of these five systems is hardened" to "prove none of these five systems can reverse a token, and point to the processor's own PCI attestation for the one system that can."

That redesigned schema, the capture/charge flow, the data-flow diagrams, and the scope table above — naming exactly which systems fall out of scope and why the token can't be reversed by anyone but the vault — is the artifact.

## Pitfalls

**Calling vaultless FPE "not encryption" and assuming it's automatically out of compliance scope.** Auditors look at whether the *system in question* can reverse the value, not at what the transform is called. If the FPE key is reachable from the same system that stores the tokens, that system can reconstruct every real value and stays fully in scope — you've relabeled ciphertext as a "token" without changing the actual risk boundary.

**Turning the token vault into the new single point of failure without hardening it accordingly.** A vault that will detokenize any token an authenticated caller presents, with no rate limit and no anomaly detection, has recreated the exact blast radius of a leaked master encryption key — just with a network hop in front of it. The vault deserves at least the scrutiny of a KMS root key.

**Confusing masking with removing the data.** "We only show the last four digits in the UI" says nothing about what's stored. A masked *display* sitting on top of a fully reversible stored value is not a minimization control at all — the real PAN is still one query away.

**Believing tokenization eliminates all obligations.** The point of initial capture — wherever the raw value first arrives before being tokenized — is still fully in scope for whatever regulation covers it. Build your own card-entry form instead of using a processor-hosted field, and your servers are back to SAQ D territory even if everything downstream only ever sees tokens.

**Treating a token as a harmless, universal identifier.** If the same customer's card always tokenizes to the same token everywhere it's used (common with vaulted systems for consistency), that token becomes a stable cross-system correlation key — usable to link a customer's activity across contexts without ever exposing the PAN. This is the tokenization analogue of GDPR's re-identification risk for pseudonymized data, and it needs its own access-control thinking, not an assumption that "it's just a token, it's safe."

**Format-preserving tokens getting mistaken for real values by downstream validation.** A token that passes a Luhn check and looks exactly like a card number can slip past logic that expects "this field is definitely a real PAN," occasionally causing a token to get sent somewhere — a legacy batch job, a partner API — that expected an actual card number and silently fails or, worse, silently succeeds against test infrastructure.

**Skipping rate limits and audit logging on detokenization.** Every detokenize call should be logged with caller identity and reason, and bulk detokenization should be an alertable event. Without this, a single compromised service credential with detokenize permission can walk the entire vault, and you've lost the entire point of the architecture.

**Only ever thinking of tokenization as "a payments thing."** The pattern — remove the raw identifier from every system that doesn't strictly need it, replace it with a surrogate reversible in exactly one hardened place — applies just as well to SSNs, health record identifiers, and any other regulated field, not just card numbers. Scoping this narrowly to PCI is a missed opportunity to shrink audit surface everywhere else classification (L10) flags a field as sensitive.

**Leaving the raw value in logs, error reports, or stack traces despite tokenizing the database.** Tokenizing the storage layer does nothing about a request-logging middleware that captured the raw PAN on the way in, before tokenization happened, or an exception handler that dumps the full request payload to an error tracker on a validation failure. The tokenization boundary has to be drawn at the earliest point the raw value enters any process, not just at the database write.

**Under-provisioning entropy or uniqueness checks on token generation.** A vault issuing tokens from too small a keyspace, or without a uniqueness constraint, risks collisions — two different real values mapped to (or capable of colliding with) the same token, which is a correctness bug that's also a security bug: it can let one customer's detokenize request return another customer's data.

**Assuming the vault vendor's PCI attestation transfers automatically to you.** Using a PCI Level 1-certified tokenization vendor reduces your own scope, but you still have to correctly implement the integration (hosted fields, not custom capture forms; no logging of the raw value in the brief window before it reaches the vendor) for that scope reduction to actually apply. A vendor's certification covers their systems, not your mistakes in front of them.

## Terms used

- **Tokenization** — replacing a sensitive value with a surrogate that carries no exploitable relationship to the original outside a specific reversal system.
- **Token** — the surrogate value itself; meaningless to any system except the one authorized to detokenize it.
- **Token vault** — the dedicated, hardened service holding the `token ↔ real value` mapping and enforcing access control on detokenization.
- **Vaultless tokenization / format-preserving encryption (FPE)** — deriving a token algorithmically from the value plus a secret key (NIST FF1/FF3-1), preserving the original's format, with no lookup table required.
- **Detokenization** — reversing a token back to its real value, via a vault call or a keyed decrypt.
- **Masking** — irreversibly obscuring part of a value for display while the full value remains stored elsewhere; a UI control, not a storage security control.
- **Pseudonymization** — GDPR's term for replacing identifiers with values re-linkable only via separately held information; architecturally identical to tokenization, and still legally "personal data" under GDPR.
- **Anonymization** — irreversible removal of identifying capability; unlike pseudonymization, data that's genuinely anonymized falls outside GDPR entirely.
- **PCI-DSS scope / SAQ (Self-Assessment Questionnaire)** — the set of systems subject to PCI-DSS controls, and the tiered questionnaire (A, A-EP, D, etc.) reflecting how much of the cardholder-data environment a merchant actually touches.
- **Data minimization** — the principle of not holding a copy of sensitive data at all in systems that don't strictly need it, rather than protecting every copy in place.
- **Blast radius** — how much sensitive data a single compromised credential, host, or copy exposes; tokenization's core payoff is shrinking this to nearly zero for every system except the vault.
- **Luhn check** — the checksum algorithm real card numbers satisfy; format-preserving tokens are often built to satisfy it too, so downstream validation logic doesn't need to change.
- **Linkage / re-identification attack** — inferring a real identity or value by correlating a stable surrogate (a deterministic token or pseudonym) across multiple contexts, even without ever reversing it directly.
- **HSM (hardware security module)** — the tamper-resistant hardware a token vault or FPE key manager typically relies on to generate and guard the key material that the entire vault's security ultimately reduces to.

## Going deeper

**Next in this guide**:
- [L07 — Key Rotation and Lifecycle Management](./L07-key-rotation-and-lifecycle.md): crypto-shredding by destroying a key is the encryption-side analogue of deleting one vault row — compare the two deletion mechanisms directly.
- [L09 — Encryption in Use and the Limits of the Model](./L09-encryption-in-use.md): tokenization narrows blast radius at rest and in transit, but the system that actually charges the card still has to hold the real PAN in memory for a moment — this lesson's honest limit.
- [L10 — The Architect — An Org-Wide Data Protection Program](./L10-org-wide-data-protection-program.md): data classification is what decides which fields get the tokenization treatment versus field-level encryption versus no special handling at all.

**Earlier in this guide**:
- [L01 — Where Data Actually Lives — Rest, Transit, and Use](./L01-rest-transit-and-use.md): "blast radius" and the multi-copy problem this lesson's minimization approach directly attacks.
- [L04 — Envelope Encryption and KMS for Application Data](./L04-envelope-encryption-and-kms.md): the pattern tokenization is often compared against and sometimes layered with (a token vault's own storage is itself typically envelope-encrypted).
- [L06 — Secrets vs Keys — Two Objects, Two Lifecycles](./L06-secrets-vs-keys.md): the credentials a service uses to call the token vault are secrets in exactly the sense L06 defines, and need the same revocation discipline.

**Existing corpus**:
- `../privacy-compliance-law/_index.md` — PCI-DSS tokenization guidance and GDPR's pseudonymization/anonymization distinction in full regulatory detail.
- `../secrets-management/_index.md` — protecting the token vault's own API credentials and the FPE key, which are exactly as sensitive as the data they guard.
- `../threat-modeling/_index.md` — modeling the token vault itself as a high-value target, including the bulk-detokenization abuse case.
- `../database-internals/_index.md` — how a token vault's storage layer is typically built (often HSM-backed) to survive being the one remaining system in full compliance scope.
- `../aws/_index.md` — managed tokenization and payment cryptography services as an alternative to self-hosting a vault.
