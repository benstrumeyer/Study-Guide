# L10 — Choosing What to Use — and Not Rolling Your Own

## Intuition

Think about how a hospital handles medication. Nobody on staff synthesizes their own antibiotics — pharmacology is too easy to get subtly wrong, and the failure mode is a dead patient. Instead, the hospital keeps a formulary: a short list of drugs whose dosage, interactions, and side effects have been studied by thousands of people over decades, dispensed by a pharmacist who checks the prescription against known contraindications. The doctor's actual skill isn't chemistry — it's correctly diagnosing the patient and picking the right drug off that list.

Applied cryptography engineering works the same way. By the time you reach this lesson you already know what confidentiality, integrity, authenticity, AEAD, KDFs, and signatures are (L01–L09). The skill this lesson teaches is the one that actually shows up in code review and in postmortems: given a real feature request, can you diagnose which guarantees it needs, and can you resist the urge to write any cryptographic logic yourself? Almost every famous crypto breach in the last 25 years — WEP, Adobe's password vault, POODLE, Juniper's backdoored RNG, Uber's leaked S3 keys — was not a failure of math. It was a team that either invented something instead of using the formulary, or used the formulary wrong. This lesson gives you the diagnostic procedure and the list of ways teams get it wrong, so you stop being the postmortem.

## What's actually happening

Every cryptographic decision in a real system reduces to three questions, in order:

1. **What guarantee(s) does this data/message actually need?** (confidentiality, integrity, authenticity, non-repudiation, freshness — see L01)
2. **What's the trust and key-distribution shape?** Do both parties already share a secret (symmetric, fast, but requires a solved key-exchange problem), or do they not (asymmetric, slower, but the public half can be handed out freely — L04)?
3. **Given (1) and (2), which primitive *family* solves this, and which single, high-level, vetted library call implements that family with safe defaults baked in?**

The reason "vetted library" is load-bearing and not just a nice-to-have: cryptographic primitives are not Lego bricks that compose safely by intuition. Whether you encrypt-then-MAC or MAC-then-encrypt changes your security properties (only one order is provably safe — encrypt-then-MAC, which is why AEAD constructions do it for you). Whether a comparison is constant-time changes whether a network attacker can extract your MAC one byte at a time via timing. Whether an IV is unique changes whether your ciphertext leaks the plaintext outright (L07). None of this is discoverable by "seems right" reasoning under a deadline — it was discovered by cryptographers over years, and it's now encoded once, correctly, in libraries like libsodium, Google Tink, BoringSSL, and your platform's native `crypto` module or KMS SDK. Your job is to be a good diagnostician and a disciplined consumer of that formulary, not a chemist.

"Vetted" has a specific meaning here — it's not just "popular." A library earns that label when it: has been through public cryptographic review (academic or a paid audit from a firm like NCC Group or Trail of Bits), defaults to safe choices instead of exposing footguns as the easy path, is actively maintained with a CVE-response track record, and is widely enough deployed that mistakes get found by the community instead of by your customers. `libsodium`, `Tink`, and your cloud provider's KMS all clear that bar. A cipher implementation you wrote last sprint, no matter how good your reasoning, has none of that — it has exactly one reviewer (you), and cryptographic bugs are famous for looking correct to their author.

## The workflow

Run every new feature through this procedure, end to end, before writing code:

**Step 1 — Name the guarantee(s).** Say it out loud in plain English: "an attacker who reads the database should not learn the document contents" (confidentiality) plus "the app should detect if the ciphertext was tampered with" (integrity) plus "we need to know the request really came from this user's key" (authenticity). Most real features need two or three guarantees at once, which is exactly why AEAD (L06) is almost always the answer for "encrypt this data" rather than a bare cipher.

**Step 2 — Locate the data.** At rest (disk, database, object storage), in transit (network), or in use (in memory, on someone's screen)? Each has a different default toolset — TLS for transit (see corpus guide `../tls/_index.md`), AEAD + KMS for at rest, and "in use" is mostly out of scope for application-layer crypto (that's enclaves/confidential computing territory).

**Step 3 — Determine the key-distribution shape.** Is there already a shared secret between the two parties (e.g., your server and your own database — trivially yes), or do you need to hand a public key to a stranger (e.g., verifying a webhook from a third party, or a user sharing a document with another user who doesn't share a prior secret with them)? This determines symmetric vs. asymmetric, per L04.

**Step 4 — Map guarantee + shape to a primitive family**, using this table:

| Need | Shared secret already exists? | Primitive family | Canonical vetted call |
|---|---|---|---|
| Confidentiality + integrity of data at rest/in transit | Yes | AEAD | `AES-256-GCM` / `ChaCha20-Poly1305` via `crypto.subtle`, Node `crypto`, `libsodium`, or cloud KMS `Encrypt` |
| Confidentiality only is never actually the answer — always pair with integrity | — | — | — |
| Integrity/authenticity of a message, both sides share a secret | Yes | MAC / HMAC | `HMAC-SHA256` (L05) |
| Authenticity + non-repudiation, no shared secret | No | Digital signature | `Ed25519` / `ECDSA P-256` (L09) |
| Key exchange with no prior shared secret | No | Asymmetric key agreement | `X25519` (ECDH), or public-key encrypt (`libsodium` sealed boxes) |
| Deriving a strong key from a low-entropy secret (password) | N/A | Password hashing KDF | `argon2id` (L08) |
| Deriving a key from an already-high-entropy secret (another key, a shared master secret) | N/A | General KDF | `HKDF` |
| Verifying a certificate / a third party's identity | No | PKI / cert chain validation | your TLS library's built-in verifier — never hand-write chain walking (L09) |

**Step 5 — Pick the highest-level API available**, not the lowest. If your language/platform has a "just encrypt this, I don't want to think about modes" call (libsodium's `crypto_secretbox`, Tink's `Aead` primitive, your cloud KMS `Encrypt`/`Decrypt`), prefer it over hand-assembling `AES` + a mode + a MAC yourself. Every layer you assemble by hand is a layer you can get wrong.

**Step 6 — Design key management before writing code.** Where does the key live? Who/what can request a decrypt? How does it rotate? This is usually **envelope encryption**: a per-object Data Encryption Key (DEK) encrypts the actual payload, and a Key Encryption Key (KEK) held in a KMS/HSM encrypts the DEK. This bounds blast radius — compromising one DEK exposes one object, not the whole corpus, and rotating the KEK doesn't require re-encrypting every object (only re-wrapping the small DEKs). See `../secrets-management/_index.md` for the storage side of this.

**Step 7 — Define the nonce/IV strategy explicitly** (per L07): random 96-bit for GCM per-key, or a counter that's guaranteed monotonic and never reused across a process restart with the same key. Write this down; "we'll figure it out" is how nonce reuse ships.

**Step 8 — State what "verified" means end to end**, if signatures or certs are involved: which trust anchor, which chain depth, expiry check, revocation check (or explicit decision to skip revocation and why) — per L09.

**Step 9 — State the threat model boundary.** Explicitly write down what this design does *not* protect against — e.g., "this does not protect against a compromised application server with live KMS decrypt grants" or "this does not protect against a malicious admin with DB + KMS access." Nearly every production incident post-mortem includes a line like "we assumed encryption at rest protected against X, but X was never in scope." Say it up front instead.

```mermaid
flowchart TD
    A["Step 1: Name the guarantee(s)"] --> B["Step 2: Locate the data<br/>(rest / transit / use)"]
    B --> C["Step 3: Determine key-distribution shape<br/>(symmetric vs asymmetric)"]
    C --> D["Step 4: Map to primitive family<br/>(the table)"]
    D --> E["Step 5: Pick the highest-level<br/>vetted API"]
    E --> F["Step 6: Design key management<br/>(envelope encryption)"]
    F --> G["Step 7: Define nonce/IV strategy"]
    G --> H["Step 8: Define what 'verified' means"]
    H --> I["Step 9: State threat model boundary"]
    I --> J["Only now: write code"]
```

**Every step is a diagnosis, not an implementation choice — code is the last step, not the first.**

## Produce the artifact

The capstone artifact is a short design doc for a real feature. Below is a worked example for: **"Encrypt user documents at rest, and let users share links to specific documents with other users."**

---

### Design doc: Document-at-rest encryption + cross-user sharing links

**1. Requirements**
- Documents (arbitrary files, up to ~50MB) are stored in object storage.
- A document owner can generate a link that grants another user (who may not have any prior relationship with the owner) read access to one document.
- Links must be revocable and expirable.

**2. Guarantees needed**
- Confidentiality: object storage operator / a leaked bucket must not expose document contents.
- Integrity: a corrupted or tampered ciphertext must be detected, not silently served as garbage or (worse) valid-looking wrong plaintext.
- Authenticity of the *link*, not the document itself: a link should only decrypt for someone holding the exact link token; guessing/enumerating link IDs must not work.

**3. Threat model boundary (explicit, per Step 9)**
- In scope: attacker with read access to object storage only; attacker who intercepts network traffic (mitigated by TLS, out of scope for this doc); attacker who guesses/enumerates share-link URLs.
- Out of scope / not defended against: a compromised app server with live KMS decrypt permissions (it can read anything a legitimate request could); an owner who shares a valid link with someone they didn't intend to (link possession is intentionally the access control — that's the product requirement).

**4. Primitive selection**

| Decision point | Choice | Justification |
|---|---|---|
| Document encryption | AES-256-GCM (AEAD), one DEK per document | Confidentiality + integrity in a single call; avoids the MAC-then-encrypt ordering bug entirely (L06) |
| DEK protection | Envelope encryption — DEK wrapped by a per-tenant KEK in cloud KMS | Bounds blast radius; KEK never leaves the KMS/HSM; rotating KEK doesn't require re-encrypting every document |
| Nonce/IV | 96-bit random, generated fresh per encryption call via the platform CSPRNG, stored alongside ciphertext (nonces are not secret) | GCM's standard safe construction; random-per-key is fine at this volume (well under the ~2^32 encryptions-per-key birthday-bound concern; if volume grows, add a KEK-rotation trigger tied to encryption count) — see L07 |
| Sharing link | Link token = random 256-bit value, *not derived from the document ID*; server-side, the token maps (via a lookup table, not by embedding the DEK) to a time-boxed grant that lets the holder request one KMS-mediated decrypt | Confidentiality/authenticity of "who can decrypt" lives in server-side authorization, not in cryptography embedded in the URL — this is deliberately *not* a client-side crypto scheme, because that would require distributing the DEK to an unauthenticated party, which defeats envelope encryption |
| Link expiry/revocation | Grant row has `expires_at`; revocation = delete the grant row | Trivial to revoke because possession of the link alone never carried the actual key material |
| Password/passphrase anywhere? | No passwords in this feature | N/A — if added later, use argon2id per L08, never SHA-256(input) |

```mermaid
sequenceDiagram
    participant Owner
    participant App as App Server
    participant KMS
    participant Store as Object Storage
    participant Recipient

    Owner->>App: Upload document
    App->>KMS: GenerateDataKey (per-tenant KEK)
    KMS-->>App: plaintext DEK + wrapped DEK
    App->>App: Encrypt document with DEK (AES-256-GCM)
    App->>Store: Store ciphertext + wrapped DEK
    App->>App: Discard plaintext DEK from memory

    Owner->>App: Create share link (expires_at)
    App-->>Owner: Link token (random 256-bit)

    Recipient->>App: Request document via link token
    App->>App: Look up grant, check expiry
    App->>KMS: Decrypt wrapped DEK
    KMS-->>App: plaintext DEK
    App->>Store: Fetch ciphertext
    App->>App: Decrypt with DEK, verify auth tag
    App-->>Recipient: Plaintext document
    App->>App: Discard plaintext DEK
```

**The plaintext DEK never leaves the app server and never touches the link token — the link only grants a server-mediated decrypt, not the key itself.**

**5. Key management / rotation plan**
- KEKs live in cloud KMS, one per tenant, rotated automatically every 90 days by the KMS's built-in rotation (KMS keeps old key versions available so previously-wrapped DEKs still unwrap).
- DEKs are generated fresh per document at upload time via KMS `GenerateDataKey`, used once to encrypt, then the plaintext DEK is discarded from memory immediately; only the KMS-wrapped DEK is persisted alongside the ciphertext.
- No key, DEK or KEK, is ever written to application logs, environment variable dumps, or source control. (See `../secrets-management/_index.md`.)

**6. What this explicitly does NOT do**
- Does not protect against a malicious or compromised app-server process that has a live, authorized request path to KMS — that process can decrypt anything it's authorized to decrypt, by design, because the app needs to serve documents to legitimate users.
- Does not attempt client-side end-to-end encryption (owner and recipient never do a key exchange with each other) — this is a deliberate scope decision, not an oversight, and should be flagged if the product later needs "even we, the operator, cannot read it" guarantees, which is a different (harder) design.

**7. Anti-patterns explicitly avoided (cross-reference Pitfalls below)**
- No hardcoded/committed keys — all keys live in KMS, referenced by ARN/resource ID only.
- No ECB — AEAD mode only.
- No deterministic/reused nonces — fresh random 96-bit IV per encryption.
- No custom cipher construction — AES-256-GCM via the platform's vetted AEAD call, not hand-assembled AES + custom MAC.
- No padding-oracle-shaped error handling — decrypt failures return one generic "unable to decrypt" error regardless of *why* they failed (see Pitfalls).

---

A minimal code sketch backing decision #4 (Node.js, illustrating the *safe* call, not a full implementation):

```js
const crypto = require('crypto');

function encryptDocument(plaintextBuffer, dek) {
  const iv = crypto.randomBytes(12); // fresh, random, 96-bit — never reused for this dek
  const cipher = crypto.createCipheriv('aes-256-gcm', dek, iv);
  const ciphertext = Buffer.concat([cipher.update(plaintextBuffer), cipher.final()]);
  const authTag = cipher.getAuthTag(); // integrity check, bundled by the AEAD call — not hand-rolled
  return { iv, ciphertext, authTag }; // store all three; iv and authTag are not secret
}

function decryptDocument(iv, ciphertext, authTag, dek) {
  const decipher = crypto.createDecipheriv('aes-256-gcm', dek, iv);
  decipher.setAuthTag(authTag);
  try {
    return Buffer.concat([decipher.update(ciphertext), decipher.final()]); // throws if tag doesn't match
  } catch {
    throw new Error('unable to decrypt'); // one generic error — see padding-oracle pitfall below
  }
}
```

## Pitfalls

These are the recurring misuse patterns that show up in real postmortems. Each one is a shortcut around the workflow above.

**Hardcoded or committed keys.** A key gets pasted into source, a config file, or a `.env` that gets committed "just for now." Bots scan public GitHub for AWS key patterns (`AKIA...`) continuously — leaked credentials are typically found and used within minutes of a push. This is why Step 6 (key management design, before code) matters: if the key's home was never decided, "just hardcode it temporarily" becomes the path of least resistance. Fix: keys live in a secrets manager/KMS from day one; CI includes a secret-scanning pre-commit/pre-push hook. See `../secrets-management/_index.md`.

**ECB mode used because it's the default.** Many crypto libraries historically defaulted to ECB when you just asked for "AES" without specifying a mode, because it's the simplest to implement (each block encrypted independently, no chaining state). ECB doesn't hide structure — identical plaintext blocks produce identical ciphertext blocks, which is why an ECB-encrypted bitmap still visibly shows the original image (the famous "ECB penguin"). Adobe's 2013 breach encrypted ~150 million user passwords with ECB-mode 3DES instead of hashing them at all; because ECB preserves equality, researchers could cluster accounts with identical passwords just from ciphertext patterns, and password hints stored alongside made many recoverable. Fix: never select ECB; use AEAD (L06), which makes "pick a mode" not even a decision you have to make.

**Deterministic or reused nonces/IVs.** With GCM specifically, reusing a nonce under the same key doesn't just weaken confidentiality — it leaks the authentication key outright and lets an attacker forge valid ciphertexts for anything (this is Joux's "forbidden attack"). The classic historical parallel is WEP (802.11's original Wi-Fi encryption): it used RC4 with a 24-bit IV that was small enough to repeat within hours on a busy network, and combined with RC4's key-related weaknesses, this let attackers recover the network key in minutes with tools like aircrack-ng. WEP was formally deprecated by the Wi-Fi Alliance in 2004 and is the standard cautionary tale for "don't invent your own protocol, and don't get nonce-uniqueness wrong" — it's cited in nearly every security curriculum for exactly this lesson. Fix: generate IVs from a CSPRNG per encryption (or a verified-monotonic counter that survives restarts), per L07.

**Custom cipher constructions and homebrew protocols.** DVD's Content Scramble System (CSS) used a proprietary, never-publicly-reviewed stream cipher with a 40-bit effective keyspace; it was broken within days of anyone bothering to reverse-engineer it (the 1999 "DeCSS" break), because "nobody outside our team has seen this" is not the same as "secure" — it just means nobody outside your team has found the bug *yet*. A more recent and subtler variant: the 2015 discovery that Juniper Networks' ScreenOS had shipped with `Dual_EC_DRBG`, a random-number generator with a suspected NSA-inserted backdoor, plus an unauthorized modification of Juniper's own constants that let a *different* unknown party silently decrypt VPN traffic for years. That one wasn't even "we wrote our own cipher" — it was "we trusted an unvetted, weakly-reviewed randomness source," and it's why Step 5 says use the platform's CSPRNG and vetted primitive, never a bespoke or exotic one, even when it's a real NIST-published algorithm. Fix: use only widely-reviewed, widely-deployed constructions; if a security team hasn't heard of the primitive, that's a signal, not a feature.

**Padding-oracle-prone error messages.** If your decryption code returns different, distinguishable errors (or takes measurably different time) for "MAC/tag didn't match" versus "padding was malformed" versus "success," an attacker can send crafted ciphertexts and use the *pattern of error responses* to decrypt data byte-by-byte without ever knowing the key. This is exactly how POODLE (2014) broke SSL 3.0's CBC-mode padding, and how the earlier "Vaudenay padding oracle" broke numerous CBC implementations (including a well-known ASP.NET vulnerability, MS10-070) before that. The fix isn't a smarter error message — it's structural: use AEAD, which authenticates before it ever unpads, so a bad ciphertext fails one check ("tag invalid") instead of exposing multiple distinguishable failure paths. Where you must handle errors manually, return one generic message ("unable to decrypt") regardless of the internal reason, as in the code sketch above, and avoid early-return timing differences between the tag check and the padding check.

**Treating a general-purpose hash as a password KDF.** Covered in depth in L08, but worth repeating in the anti-pattern catalog because it's the single most common finding in real code review: `SHA-256(password)` (or worse, unsalted) is fast by design, which is exactly wrong for password storage — LinkedIn's 2012 breach exposed ~6.5 million unsalted SHA-1 password hashes, the majority of which were cracked within days using off-the-shelf GPU hardware. Fix: argon2id, always, with a per-user salt.

**Not validating what "verified" means, or skipping it under time pressure.** Apple's 2014 "goto fail" bug had a duplicated `goto fail;` line in the TLS handshake code that caused certificate signature verification to be skipped entirely under certain conditions — the code *looked* like it was checking, but a control-flow bug meant it accepted invalid certificates. The lesson isn't "don't write C" — it's that certificate-chain validation is exactly the kind of logic that must go through a library's tested verifier, never a hand-written chain walk, because the failure mode is silent and the code path that's wrong is easy to eyeball-approve in review (L09).

## Terms used

- **AEAD (Authenticated Encryption with Associated Data)** — a single primitive bundling confidentiality and integrity/authenticity; the default answer to "encrypt this" (L06).
- **ECB (Electronic Codebook)** — a block cipher mode that encrypts each block independently; leaks plaintext structure and should not be used.
- **Envelope encryption** — encrypting data with a per-object Data Encryption Key (DEK), then encrypting that DEK with a Key Encryption Key (KEK) held in a KMS/HSM; bounds blast radius and simplifies rotation.
- **DEK / KEK** — Data Encryption Key (encrypts the payload) / Key Encryption Key (encrypts the DEK).
- **KMS (Key Management Service)** — a managed service (or HSM) that generates, stores, and uses keys without ever exposing raw key material to the calling application.
- **Padding oracle** — a vulnerability where distinguishable error behavior (message or timing) during decryption lets an attacker recover plaintext without the key, one byte at a time.
- **Nonce / IV** — a value used once per encryption under a given key; uniqueness is a hard requirement for most modes, not a suggestion (L07).
- **Constant-time comparison** — comparing secrets (MACs, tokens) in a way that takes the same time regardless of where the first mismatch occurs, preventing timing side-channels.
- **Forbidden attack (Joux's attack)** — the specific catastrophic key-recovery attack that follows from reusing a nonce under GCM.
- **Cert chain / trust anchor** — the sequence of signatures from a leaf certificate up to a root the verifier already trusts; "verified" means this whole chain checked out, not just that a signature existed.
- **Backdoored RNG** — a random-number generator deliberately or negligently weakened so its output is predictable to an attacker who knows the backdoor (e.g., `Dual_EC_DRBG`).

## Going deeper

- NIST SP 800-38 series — the formal specifications for block cipher modes (A through D covers ECB/CBC/CTR through GCM); useful when you need to justify a mode choice to an auditor.
- OWASP Cryptographic Storage Cheat Sheet — a living, practical checklist that mirrors this lesson's decision table.
- Latacora's "Cryptographic Right Answers" (and Colin Percival's earlier version of the same essay) — the canonical short-form "just use these" list this lesson's Step 4 table is modeled on.
- libsodium docs and Google Tink docs — read the "getting started" page of each; notice how hard both make it to pick an unsafe mode by accident. That design philosophy — safe-by-default, unsafe choices require extra effort — is what "vetted library" should feel like.
- Cross-links in this guide: `./L01-three-guarantees.md`, `./L06-authenticated-encryption-aead.md`, `./L07-nonces-and-iv-reuse.md`, `./L08-kdfs-and-password-hashing.md`, `./L09-digital-signatures-and-pki.md`.
- Related corpus guides: `../secrets-management/_index.md` (where keys live operationally), `../tls/_index.md` (transit-layer application of these same choices), `../owasp-top-10/_index.md` (A02:2021 Cryptographic Failures maps directly onto this lesson's pitfall catalog), `../authorization/_index.md` (the sharing-link example above leans on authorization, not crypto, for "who can access" — worth reading to see where the boundary is).
