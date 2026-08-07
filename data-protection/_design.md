# Design — Data Protection

- **Slug:** data-protection
- **Cluster:** security
- **Scope:** TLS, encryption at rest, envelope encryption, KMS, key rotation and lifecycle, tokenization, field-level vs storage-level, secrets vs keys.

## Concepts Ladder

1. The three states of data (at rest / in transit / in use) as a threat-model frame, not a checkbox; "encrypted" only means something once you name the state and the attacker.
2. Encryption in transit: the TLS handshake, certificate chain of trust, mTLS for service-to-service, and where transit silently goes unencrypted (internal hops, LB termination points).
3. Encryption at rest: full-disk encryption, transparent data encryption (TDE), object-store server-side encryption — what media-theft protection actually covers and what it doesn't (app-layer compromise).
4. Envelope encryption generalized from secrets to bulk data: data-encryption-key (DEK) per record/tenant/file, key-encryption-key (KEK) in a KMS, customer-managed vs provider-managed keys, BYOK/HYOK.
5. Granularity: storage-level (transparent) vs field-level (application) encryption, deterministic vs randomized ciphertext, and the queryability/searchability cost of protecting data at the field.
6. Secrets vs keys as two different objects with two different lifecycles: a secret proves identity/access and gets revoked; a key protects data and gets rotated/deprecated.
7. Key lifecycle management: generate/activate/use/deprecate/archive/destroy, crypto-period, DEK vs KEK rotation strategy, lazy vs eager re-encryption, crypto-shredding as a deletion mechanism, crypto-agility.
8. Tokenization and data minimization: removing sensitive data from a system's blast radius entirely (vaulted vs vaultless/format-preserving) instead of just encrypting it in place, and the resulting compliance-scope reduction.
9. Encryption in use and its honest limits: confidential computing, TEEs/enclaves, homomorphic encryption — where the "protect data while computing on it" promise is real today, where it's marketing, and the underlying limit that the running app must decrypt to use the data.
10. Architecting an org-wide data protection program: data classification mapped to controls, centralized key governance across teams, compliance mapping (PCI-DSS/HIPAA/GDPR), crypto-agility roadmap, and key-compromise incident response.

## Lesson Table

| # | Title | One-line |
|---|---|---|
| L01 | Where Data Actually Lives — Rest, Transit, and Use | Establishes the three-state threat model so "is this encrypted?" becomes a precise, per-state, per-attacker question instead of a yes/no. |
| L02 | TLS and Encryption in Transit | The TLS handshake, certificate chain of trust, and mTLS — and the honest audit of where an org's traffic quietly travels in plaintext internally. |
| L03 | Encryption at Rest — Disk, Database, and Object Storage | What full-disk encryption, transparent data encryption, and object-store SSE actually defend against (media theft) and what they never touched (app-layer or credential compromise). |
| L04 | Envelope Encryption and KMS for Application Data | Generalizes the envelope-encryption pattern from single secrets to bulk application data — DEK-per-record, KMS as the org's key authority, and the customer-managed-key decision. |
| L05 | Field-Level vs Storage-Level Encryption | The granularity trade-off between transparent storage-level encryption and application-level field encryption, and what each does and doesn't buy against a compromised app or DB read. |
| L06 | Secrets vs Keys — Two Objects, Two Lifecycles | A secret proves identity or access and gets revoked when compromised; a cryptographic key protects data and gets rotated or deprecated — conflating the two lifecycles is where designs quietly break. |
| L07 | Key Rotation and Lifecycle Management | The full key lifecycle — generate, activate, use, deprecate, archive, destroy — plus rotation strategy for DEKs vs KEKs and crypto-shredding as a deletion mechanism. |
| L08 | Tokenization and Data Minimization | Tokenization removes sensitive data from a system's blast radius entirely instead of encrypting it in place — vaulted vs vaultless — and shrinks compliance scope as a side effect. |
| L09 | Encryption in Use and the Limits of the Model | Confidential computing, TEEs, and homomorphic encryption promise to protect data while it's being computed on — this lesson is honest about where that's real today and where it's still marketing. |
| L10 | The Architect — An Org-Wide Data Protection Program | Data classification mapped to controls, centralized key governance across teams, compliance mapping, a crypto-agility roadmap, and a rehearsed key-compromise incident response — the staff-level system view. |

## Rubric Dimensions

1. Three-state threat modeling — can precisely name what protects data at rest, in transit, and in use, and what each control does not cover.
2. TLS/mTLS and transport security design, including certificate trust and termination-point awareness.
3. At-rest encryption mechanics (FDE/TDE/SSE) and honest scoping of what media-level encryption actually defends against.
4. Envelope encryption and KMS architecture applied to application data (not just secrets).
5. Field-level vs storage-level granularity judgment, including the searchability/performance cost of field encryption.
6. Secrets-vs-keys lifecycle separation — knows when to revoke vs when to rotate/deprecate.
7. Key lifecycle and rotation design: crypto-period, re-encryption strategy, crypto-shredding, crypto-agility.
8. Tokenization design and its use as a compliance-scope-reduction tool, not just an encryption substitute.
9. Encryption-in-use literacy — can separate genuine confidential-computing value from marketing claims.
10. Compliance mapping — translates PCI-DSS/HIPAA/GDPR requirements into concrete technical controls.
11. Org-wide key governance — designs cross-team key ownership, custody, and key-compromise incident response.
12. Cost/performance trade-off judgment across competing protection mechanisms for the same data.

## Crosslinks

Existing corpus guides this guide assumes or points to:

- secrets-management
- owasp-top-10
- web-auth
- privacy-compliance-law
- threat-modeling
- postgresql
- mongodb
- aws
- networking
- database-internals
- security-headers
