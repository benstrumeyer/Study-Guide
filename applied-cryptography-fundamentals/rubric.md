---
title: Applied Cryptography Fundamentals — Rubric
type: rubric
tags: [security, cryptography, study-guide]
---

# Rubric

Rate yourself 1-10 on each dimension. Anchors describe what each score band looks like in practice.

| Dimension | 1-3 (Novice) | 4-6 (Developing) | 7-8 (Proficient) | 9-10 (Expert) |
|---|---|---|---|---|
| Matches each scenario to the correct security property (confidentiality/integrity/authenticity) before picking a primitive | Picks a primitive by name recognition, not by the guarantee needed | Can name the three guarantees but sometimes picks the wrong primitive for the scenario | Reliably maps scenario → guarantee → primitive for common cases | Handles ambiguous or multi-guarantee scenarios without hesitation |
| Never conflates hashing, encryption, and signing in explanation or in code | Uses "encrypt" and "hash" interchangeably | Knows the definitions but occasionally mixes them up under pressure | Consistently distinguishes all three in explanation and code | Can teach the distinction and spot subtle conflations in others' code instantly |
| Selects a safe block cipher mode and can explain why ECB is disqualified | Doesn't know ECB is unsafe | Knows ECB is bad but can't explain why beyond "it leaks patterns" | Explains ECB's structural leakage and picks CBC/CTR/GCM appropriately | Compares modes on error propagation, parallelism, and integrity tradeoffs fluently |
| States and respects nonce/IV uniqueness requirements for the mode in use | Unaware nonces/IVs have requirements at all | Knows "don't reuse" as a rule but not why or which modes are strictest | Correctly applies uniqueness vs unpredictability requirements per mode | Designs nonce-generation schemes that guarantee uniqueness under real deployment constraints |
| Uses a memory-hard KDF (argon2/bcrypt/scrypt) for password storage, never a fast general-purpose hash | Would store or hash passwords with SHA-256 alone | Knows bcrypt/argon2 are "correct" but can't justify why speed is a liability | Chooses and tunes a memory-hard KDF with justified work factor | Compares argon2/bcrypt/scrypt tradeoffs and defends a default under real constraints |
| Explains HMAC's purpose and requires constant-time comparison on verification | Doesn't know what a MAC is for | Knows HMAC exists but would use `==` to compare tags | Explains HMAC's construction and always uses constant-time compare | Can explain why naive hash(key+message) is broken and HMAC isn't |
| Knows when asymmetric crypto is needed for key exchange vs when symmetric suffices | Unsure why both types of crypto exist | Knows asymmetric is "for keys" but not the performance rationale | Correctly uses asymmetric to bootstrap symmetric session keys | Explains hybrid encryption and forward secrecy tradeoffs end-to-end |
| Can trace and validate a certificate/trust chain, not just check "signature valid" | Treats "signature valid" as the whole check | Knows a chain exists but can't trace leaf→root or name failure modes | Traces a chain and checks expiry/purpose/revocation | Diagnoses real-world PKI failures (self-signed, revoked, wrong purpose) confidently |
| Recognizes crypto misuse anti-patterns during code review (hardcoded keys, reused nonces, custom constructions) | Wouldn't flag any of these in review | Flags the obvious ones (hardcoded keys) but misses subtler ones | Catches most common misuse patterns in review | Proactively audits for the full anti-pattern catalog, including padding oracles |
| Defaults to vetted libraries (libsodium, platform crypto APIs) over hand-rolled implementations | Would consider writing custom crypto | Uses libraries but sometimes for the wrong primitive or with insecure defaults | Consistently defaults to vetted libraries with sane configuration | Can justify library/API choice and cite historical hand-rolled-crypto failures |
| Designs a key management/rotation approach appropriate to the threat model and blast radius | No concept of key rotation or blast radius | Knows keys "should rotate" but no design for how | Designs reasonable rotation and envelope-encryption schemes | Tailors key management to threat model, minimizing blast radius under compromise |
| Communicates crypto tradeoffs (performance, complexity, security margin) in plain language to non-specialists | Can't explain tradeoffs without jargon | Explains tradeoffs but loses non-specialist listeners | Communicates tradeoffs clearly to a mixed technical audience | Translates crypto tradeoffs into business risk/cost language for any audience |
