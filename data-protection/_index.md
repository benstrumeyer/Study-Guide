---
title: Data Protection — Encryption at Rest, in Transit, and in Use
type: index
tags: [security, encryption, study-guide]
---

# Data Protection — Encryption at Rest, in Transit, and in Use

A practical map through protecting data across its three states — at rest, in transit, and in use — from TLS and envelope encryption through KMS, key rotation, tokenization, and the honest limits of confidential computing. The goal isn't reciting "we encrypt everything"; it's naming exactly which attacker each control defeats, choosing the right granularity (storage-level vs field-level) for a given data class, and running key lifecycle and incident response like a discipline rather than an afterthought.

## Map

- [Rubric](./rubric.md)
- [Concepts](./concepts.md)
- [Dictionary](./dictionary.md)

## Lessons

1. [Where Data Actually Lives — Rest, Transit, and Use](./lessons/L01-rest-transit-and-use.md)
2. [TLS and Encryption in Transit](./lessons/L02-tls-in-transit.md)
3. [Encryption at Rest — Disk, Database, and Object Storage](./lessons/L03-encryption-at-rest.md)
4. [Envelope Encryption and KMS for Application Data](./lessons/L04-envelope-encryption-and-kms.md)
5. [Field-Level vs Storage-Level Encryption](./lessons/L05-field-vs-storage-level.md)
6. [Secrets vs Keys — Two Objects, Two Lifecycles](./lessons/L06-secrets-vs-keys.md)
7. [Key Rotation and Lifecycle Management](./lessons/L07-key-rotation-and-lifecycle.md)
8. [Tokenization and Data Minimization](./lessons/L08-tokenization-and-minimization.md)
9. [Encryption in Use and the Limits of the Model](./lessons/L09-encryption-in-use.md)
10. [The Architect — An Org-Wide Data Protection Program](./lessons/L10-org-wide-data-protection-program.md)
