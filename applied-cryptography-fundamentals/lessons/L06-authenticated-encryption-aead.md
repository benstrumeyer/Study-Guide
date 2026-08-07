# L06 — Authenticated Encryption (AEAD)

## Intuition

Encryption keeps a secret. A MAC proves a message wasn't tampered with. For twenty years, the standard advice to developers was "do both" — encrypt the data, then compute a MAC over the ciphertext, then send both. That's correct advice. It's also advice that a shocking number of engineers implemented wrong, because "do both" is really "do both, in the right order, with independent keys, checking the MAC before you touch the decrypted bytes, in constant time, every single time, with no code path that skips it." That's a lot of ways to get 90% of the way there and still be exploitable.

AEAD (Authenticated Encryption with Associated Data) is the industry's answer: stop asking developers to compose two primitives correctly, and ship one primitive that does both atomically. You call `encrypt()`, you get back ciphertext-plus-tag. You call `decrypt()`, and you either get plaintext back or you get nothing — the API makes it structurally difficult to obtain unauthenticated plaintext at all. AES-GCM and ChaCha20-Poly1305 are the two AEAD constructions you'll actually use in production. Every TLS 1.3 cipher suite is an AEAD. Every modern messaging protocol (Signal, WireGuard, Noise) is built on AEAD. If you're writing new code that encrypts data at rest or in transit in 2026, and you're not using an AEAD, you need a very good reason why.

The second half of AEAD's value — the part people skip past — is Associated Data (AAD). AAD lets you cryptographically bind ciphertext to context that never gets encrypted: a user ID, a record type, a protocol version, a table name. It doesn't add confidentiality (it's sent and stored in the clear), but it means an attacker can't take ciphertext that was valid for one context and successfully replay it in another. Without AAD, a perfectly well-encrypted blob can still be moved somewhere it doesn't belong and decrypt just fine — the crypto was never wrong, the *binding* was missing.

## What's actually happening

**Why manual encrypt-then-MAC is error-prone.** There are three ways to compose encryption and a MAC, and only one is safe:

| Composition | What it does | Safe? |
|---|---|---|
| Encrypt-and-MAC | `MAC(plaintext)` alongside `Encrypt(plaintext)`, sent together | No — the MAC is computed over plaintext, so it can leak information about the plaintext (some MACs aren't designed to hide their input), and nothing stops a mix-and-match forgery in poorly built protocols |
| MAC-then-encrypt | `Encrypt(plaintext ‖ MAC(plaintext))` | No — this is the SSL/TLS CBC padding-oracle family (Vaudenay's attack, Lucky 13, POODLE). The decryptor must decrypt *before* it can check the MAC, so a malformed ciphertext gets processed (padding stripped, etc.) before authenticity is known. Every timing or error-message difference during that unauthenticated processing becomes an oracle. |
| Encrypt-then-MAC | `Ciphertext = Encrypt(plaintext)`, then `Tag = MAC(ciphertext)` | Yes — the MAC is checked *before* any decryption happens on untrusted input. If the tag doesn't match, you throw the ciphertext away without ever running the decryption algorithm on attacker-controlled bytes. |

This ordering rule is what Moxie Marlinspike named the **cryptographic doom principle**: *if you have to perform any cryptographic operation before verifying the MAC on a message, it will somehow inevitably lead to doom.* Padding-oracle attacks, CBC bit-flipping, chosen-ciphertext forgeries — nearly all of them exploit systems that decrypt (or otherwise process) before authenticating.

```mermaid
flowchart TD
    A[Ciphertext arrives] --> B{Verify tag before processing?}
    B -- "No: MAC-then-encrypt" --> C[Decrypt / strip padding on untrusted bytes]
    C --> D[Timing or error-message difference leaks info]
    D --> E[DOOM: padding-oracle / bit-flipping attack]
    B -- "Yes: Encrypt-then-MAC" --> F{Tag valid?}
    F -- No --> G[Reject — discard ciphertext, decryption never runs]
    F -- Yes --> H[Decrypt — safe, verified plaintext returned]
```

**The doom principle as a decision rule: any operation on ciphertext before the tag is checked is the one path that leads to doom — Encrypt-then-MAC closes it by rejecting before decrypting.**

Encrypt-then-MAC is the right order, but "right order" is only step one. A developer implementing it manually also has to get right: using two *independent* keys (reusing the same key for encryption and MAC-ing has broken real protocols), MAC-ing the ciphertext plus the nonce/IV plus any AAD (miss one and you've reintroduced a malleability gap), comparing tags in constant time (a naive `==` leaks timing information byte-by-byte), and doing all of this identically on every code path with no "trusted internal" shortcut. AEAD removes essentially all of these decision points. The library author made them once, correctly, and audited them. You just call one function.

**What an AEAD cipher actually computes.** AES-GCM, for example, is AES in CTR mode (for confidentiality) combined with GHASH, a polynomial MAC computed over the ciphertext *and* the AAD (for integrity/authenticity), all driven by one key and one nonce. ChaCha20-Poly1305 is the ChaCha20 stream cipher combined with the Poly1305 MAC, using a similar Encrypt-then-MAC structure internally, standardized in RFC 8439. You don't need to reimplement either — the point is that the composition (which primitive encrypts, which one authenticates, in what order, over what data) has already been designed and vetted, so you inherit that correctness by calling the API rather than reconstructing it.

**What AAD actually does.** AAD is authenticated but *not encrypted* — it travels in the clear (you have to send it alongside the ciphertext for the receiver to reconstruct the same tag) but the authentication tag is computed as if it were part of the message. Change one byte of the AAD and the tag no longer validates, even though the AAD was never hidden. This is the mechanism you use to say "this ciphertext is only valid *for this context*." Typical AAD payloads:

- A user ID or account ID (so ciphertext stolen from user A's row can't be pasted into user B's row and decrypt)
- A record type / table name (so a ciphertext for a `credit_card` field can't be replayed into a `ssn` field even with the same key)
- A protocol version or message type byte (prevents downgrade/format-confusion attacks)
- A timestamp or sequence number bucket (limits replay windows when combined with other freshness checks)

AAD is not a substitute for authorization checks at the application layer — it's a cryptographic guardrail that makes an entire class of confused-deputy and cross-context replay bugs unexploitable even if the application-layer check has a hole.

**A worked comparison.** Here's the shape of a manual "encrypt, then separately MAC" implementation next to what an AEAD call replaces it with. The manual version isn't hypothetical — this is roughly what pre-AEAD codebases (and plenty of current ones reaching for `crypto-js` or hand-rolled OpenSSL bindings) actually look like:

```
// Manual, error-prone (do NOT do this)
ciphertext = AES_CBC_Encrypt(key_enc, iv, plaintext)
tag        = HMAC_SHA256(key_mac, iv || ciphertext)   // easy to forget the iv here
send(iv, ciphertext, tag)

// on receive:
ciphertext, iv, tag = recv()
plaintext = AES_CBC_Decrypt(key_enc, iv, ciphertext)  // DOOM: decrypted before tag checked
if HMAC_SHA256(key_mac, iv || ciphertext) != tag:
    reject()
return plaintext   // by the time you reject, padding-oracle timing already leaked info
```

```
// AEAD, one call, ordering enforced by the library
ciphertext, tag = AES_256_GCM_Encrypt(key, nonce, plaintext, aad)
send(nonce, aad, ciphertext, tag)

// on receive:
nonce, aad, ciphertext, tag = recv()
plaintext = AES_256_GCM_Decrypt(key, nonce, ciphertext, tag, aad)  // throws before returning anything if tag is wrong
```

The manual version has three places a reviewer has to catch a bug (key separation, what gets MAC'd, decrypt-before-verify ordering) and the AEAD version has zero, because the library's authors already fixed all three and you can't call the decrypt function in a way that skips the check.

**A subtlety worth knowing at staff level: AEAD isn't key-committing.** Standard AES-GCM and ChaCha20-Poly1305 guarantee that a ciphertext can't be forged or tampered with *for a given key*, but they don't guarantee that a ciphertext decrypts successfully under only *one* key. In principle an attacker who controls both the ciphertext and multiple candidate keys can sometimes craft a single ciphertext+tag that verifies successfully under more than one key ("invisible salamanders," demonstrated as a practical attack against Facebook Message Franking and against password-encrypted archive formats). This matters specifically when the decryption key is derived from something the attacker partially influences — password-based encrypted backups, content-addressed storage, or any scheme where "which key was actually used" is itself a security-relevant fact you're relying on the ciphertext to prove. If that's your situation, don't assume AEAD gives you key-commitment for free — use a construction explicitly designed for it (e.g., AES-GCM-SIV variants built for commitment, or append a key-committing hash of the key into the AAD/ciphertext per current best practice). For the overwhelming majority of use cases in this lesson (encrypting a field, a session, a file) this doesn't apply — it's called out here so the boundary of AEAD's guarantee is precise, not so every team needs to act on it.

**AEAD and large payloads.** A single AEAD call operates on one message with one nonce — it isn't designed to stream-encrypt a 10 GB file in one shot (most implementations buffer the whole plaintext, and even where they don't, a single tag over gigabytes means you can't verify or start decrypting until the entire ciphertext has arrived). For large payloads, the standard pattern is **chunking**: split the plaintext into fixed-size chunks (say 64 KB each), encrypt each chunk as its own AEAD message with a nonce that's guaranteed unique per chunk (typically a counter) and AAD that includes the chunk index plus a "final chunk" flag. The chunk index in AAD stops an attacker from silently reordering or dropping chunks — swapping chunk 3 and chunk 5 changes what each chunk's AAD says, so both fail to verify. Rolling your own chunking scheme is a common place to reintroduce nonce-reuse or reordering bugs, so prefer a vetted construction: libsodium's `crypto_secretstream_*` API and the "STREAM" construction from Hoang, Reyhanitabar, Rogaway, and Vizár's 2015 paper are the two most commonly reused designs, and TLS itself chunks large records this way at the record-layer level.

## The workflow

1. **Pick the algorithm for your environment.**

   | Situation | Recommended AEAD | Why |
   |---|---|---|
   | Server/cloud, x86-64 with AES-NI (virtually all modern cloud instances) | AES-256-GCM | Hardware-accelerated AES makes GCM extremely fast and it's the most widely supported/audited option; mandatory in TLS 1.3 |
   | Mobile, embedded, or any CPU without AES hardware acceleration | ChaCha20-Poly1305 | Pure software AES is slow and timing-sensitive without AES-NI; ChaCha20 is fast and constant-time in software by design |
   | High-volume systems generating random (not counter-based) nonces, or long-lived keys encrypting many messages | XChaCha20-Poly1305 | 192-bit nonce space instead of 96-bit, making random-nonce collisions practically impossible even at huge message volumes (see L07) |
   | Legacy constrained environment needing a smaller/simpler footprint | AES-128-GCM | Acceptable if key management and nonce discipline are solid; 256-bit buys margin but 128-bit AES is not the weak link in most real breaches |

2. **Derive or generate a key.** 32 bytes for AES-256-GCM or ChaCha20-Poly1305. Never derive a key by hashing a password directly — use a KDF (L08). Store the key in a secrets manager / KMS, not in source (L10, `../secrets-management/_index.md`).

3. **Generate a fresh nonce for every single encryption call**, using a CSPRNG or a strict monotonic counter — never a timestamp, never a hardcoded value, never reused across two encryptions under the same key (L07 covers this failure mode in depth; for AEAD specifically, nonce reuse is catastrophic, not just weak — see Pitfalls).

4. **Decide what belongs in AAD.** Anything that gives the ciphertext meaning but doesn't need to be secret: the row's owner ID, the field name, a schema/version tag.

5. **Encrypt**: pass key, nonce, plaintext, AAD. The library returns ciphertext and a tag (some APIs concatenate them, some return them separately — know which your library does).

6. **Transmit or store** the nonce, the AAD (in the clear, since the receiver needs the literal bytes to reproduce the tag check), and the ciphertext+tag together. None of these three needs to be secret except the ciphertext's *plaintext* — the nonce and AAD are public by design.

7. **Decrypt**: pass the same key, the same nonce, the same AAD, and the ciphertext+tag. The library recomputes the tag internally and compares it to the one attached to the ciphertext. If it doesn't match — wrong key, tampered ciphertext, tampered AAD, wrong nonce — the call must throw/return an error and must **not** hand back partial or unauthenticated plaintext.

8. **Fail closed everywhere downstream.** Treat a decrypt failure as "this data does not exist," not as "let me log the raw bytes to see what went wrong" — logging pre-verification output defeats the entire point of authenticating before use.

```mermaid
sequenceDiagram
    participant S as Sender
    participant R as Receiver
    S->>S: Generate fresh nonce, choose AAD (user id / field / version)
    S->>S: Encrypt(key, nonce, plaintext, AAD) -> ciphertext, tag
    S->>R: Send nonce, AAD (clear), ciphertext+tag
    R->>R: Decrypt(key, nonce, ciphertext, tag, AAD)
    alt tag matches
        R->>R: Return verified plaintext
    else tag mismatch (tampered ciphertext, wrong AAD, wrong nonce, wrong key)
        R->>R: Throw / reject — no plaintext ever returned
    end
```

**Nonce and AAD travel in the clear alongside the ciphertext, but any mismatch on decrypt — wrong key, tampered bytes, or wrong context — fails closed with nothing handed back.**

## Produce the artifact

Below is a self-contained Node.js script using only the built-in `crypto` module (AES-256-GCM) — no dependencies required. It encrypts a message bound to a user ID via AAD, then deliberately flips one bit in the ciphertext and shows the decrypt call reject it. Run with `node aead_demo.js`.

```js
// aead_demo.js — AEAD (AES-256-GCM) round trip + tamper demo, Node's built-in crypto.
const crypto = require('crypto');

function aeadEncrypt(key, plaintext, aad) {
  const nonce = crypto.randomBytes(12); // 96-bit nonce, standard for GCM
  const cipher = crypto.createCipheriv('aes-256-gcm', key, nonce);
  cipher.setAAD(Buffer.from(aad));
  const ciphertext = Buffer.concat([cipher.update(plaintext, 'utf8'), cipher.final()]);
  const tag = cipher.getAuthTag(); // 16-byte (128-bit) tag
  return { nonce, ciphertext, tag };
}

function aeadDecrypt(key, nonce, ciphertext, tag, aad) {
  const decipher = crypto.createDecipheriv('aes-256-gcm', key, nonce);
  decipher.setAAD(Buffer.from(aad));
  decipher.setAuthTag(tag); // must be set BEFORE final()
  // Throws if the tag doesn't match — no plaintext is returned on failure.
  return Buffer.concat([decipher.update(ciphertext), decipher.final()]).toString('utf8');
}

const key = crypto.randomBytes(32); // normally comes from a KMS or KDF, not randomBytes at call time
const aad = 'user:42|field:ssn';    // context bound to the ciphertext, sent in the clear
const message = 'this is the secret payload';

// --- Happy path ---
const { nonce, ciphertext, tag } = aeadEncrypt(key, message, aad);
console.log('Decrypted (correct AAD + intact ciphertext):', aeadDecrypt(key, nonce, ciphertext, tag, aad));

// --- Tamper with the ciphertext: flip one bit ---
const tampered = Buffer.from(ciphertext);
tampered[0] ^= 0x01;
try {
  aeadDecrypt(key, nonce, tampered, tag, aad);
  console.log('BUG: tampered ciphertext decrypted without error');
} catch (err) {
  console.log('Tampered ciphertext correctly rejected:', err.message);
}

// --- Wrong AAD: ciphertext and tag are untouched, but context doesn't match ---
try {
  aeadDecrypt(key, nonce, ciphertext, tag, 'user:99|field:ssn');
  console.log('BUG: wrong AAD decrypted without error');
} catch (err) {
  console.log('Wrong AAD correctly rejected:', err.message);
}
```

Expected output:

```
Decrypted (correct AAD + intact ciphertext): this is the secret payload
Tampered ciphertext correctly rejected: Unsupported state or unable to authenticate data
Wrong AAD correctly rejected: Unsupported state or unable to authenticate data
```

Both failure cases throw the same generic Node error, which is itself a good sign — the API doesn't leak *why* verification failed (bad key vs. bad tag vs. bad AAD), so an attacker probing for an oracle gets no differential signal to exploit. That's a property AEAD APIs deliberately preserve; a homegrown implementation that returns different error messages for "MAC mismatch" vs. "padding invalid" is exactly the kind of oracle that broke early CBC-based TLS.

**Portability check — same exercise in Python.** If your stack is Python rather than Node, the equivalent using the `cryptography` package (the de facto standard AEAD library for Python; not stdlib, but as close to it as Python gets) is a near line-for-line translation, which is itself worth noticing — this is how consistent the AEAD interface is across ecosystems:

```python
# aead_demo.py — same round trip + tamper demo, using the `cryptography` package
from cryptography.hazmat.primitives.ciphers.aead import AESGCM
import os

key = AESGCM.generate_key(bit_length=256)
aesgcm = AESGCM(key)
nonce = os.urandom(12)
aad = b"user:42|field:ssn"
message = b"this is the secret payload"

ciphertext = aesgcm.encrypt(nonce, message, aad)  # tag is appended to ciphertext automatically
print("Decrypted:", aesgcm.decrypt(nonce, ciphertext, aad))

tampered = bytearray(ciphertext)
tampered[0] ^= 0x01
try:
    aesgcm.decrypt(nonce, bytes(tampered), aad)
    print("BUG: tampered ciphertext decrypted without error")
except Exception as e:
    print("Tampered ciphertext correctly rejected:", type(e).__name__)  # cryptography.exceptions.InvalidTag
```

Swapping `AESGCM` for `ChaCha20Poly1305` (same module, same method signatures) is the entire code change required to switch algorithms — which is exactly the point: the interface is standardized by RFC 5116, so choosing AES-GCM vs. ChaCha20-Poly1305 is a deployment-environment decision (Workflow step 1), not an API redesign.

## Pitfalls

| Failure mode | What it looks like in code/config | Consequence |
|---|---|---|
| Tag not checked | Calling low-level primitives directly (raw `EVP_DecryptUpdate` in OpenSSL's C API without the final tag-check step) or wrapping a decrypt failure in try/catch that falls through to using the plaintext anyway | Attacker-modified ciphertext is silently treated as valid; full loss of integrity while confidentiality "looks" intact |
| Tag truncation | Requesting a shortened tag (4-8 bytes instead of 16) to save space in a constrained protocol | A 32-bit tag can be forged in roughly 2^32 online attempts — feasible against a service with no rate limiting; do the forgery-probability math before truncating, never truncate by default |
| Wrong or missing AAD | Encrypting a field without binding it to the owning user/record/schema | Ciphertext copied between rows/users/tables (bulk migration bug, compromised admin panel, IDOR) decrypts cleanly because the key is shared and nothing rejects the swap |
| Nonce reuse under the same key | Deriving nonce from a non-unique source (timestamp with insufficient resolution, restarted counter, hardcoded value) | For GCM specifically: one repeated nonce can leak the authentication subkey, letting an attacker forge *arbitrary* future ciphertexts under that key (Joux's "forbidden attack") — not just weakened confidentiality on the two colliding messages. Full treatment in L07. |
| Treating AAD as secret | Putting a password, token, or PII into AAD expecting it to be hidden | AAD is sent/stored in the clear by design; anything placed there is disclosed, not protected |
| Rolling encrypt-then-MAC by hand | Composing `Encrypt()` + `HMAC()` manually "because AEAD wasn't available in this language" | Every mainstream language has an AEAD implementation in its standard or de facto standard crypto library (Node `crypto`, Python `cryptography`, Go `crypto/cipher`, Java `javax.crypto` GCM mode, Rust `ring`/`aes-gcm` crate, .NET `AesGcm`) — manual composition in 2026 is a signal to stop and swap in the AEAD API (L10) |
| Key/nonce reuse across algorithm swaps | Rotating AES-GCM → ChaCha20-Poly1305 (or the reverse) while keeping the same key material | Not automatically safe just because both endpoints are AEADs — treat a cipher change as a key rotation event |

Two real-world incident classes are worth naming so the abstract risk feels concrete. **Padding oracles** (Vaudenay 2002, generalized in POODLE against SSLv3 in 2014 and Lucky 13 against TLS's CBC suites in 2013) all exploited the MAC-then-encrypt ordering: an attacker sends crafted ciphertexts and infers plaintext bytes from whether the server's padding-check step throws an error or takes a different amount of time — a channel that exists purely because decryption happened before authentication. **Nonce-reuse forgery** was demonstrated at scale by the 2016 "Nonce-Disrespecting Adversaries" research, which found thousands of live TLS and IPsec endpoints reusing GCM nonces due to broken randomness or restart-reset counters — each one a live forbidden-attack target. Both incident classes are why TLS 1.3 dropped CBC suites entirely and why nonce management gets its own lesson (L07) rather than being a footnote here.

## Terms used

- **AEAD (Authenticated Encryption with Associated Data)** — a cipher construction providing confidentiality, integrity, and authenticity in one API call, plus the ability to authenticate (but not encrypt) extra context data.
- **AAD (Associated Data)** — data that is authenticated by the tag but transmitted/stored unencrypted; binds ciphertext to a context.
- **Nonce** — a value that must be unique per encryption under a given key (not necessarily secret or unpredictable, but unique); 96 bits for AES-GCM/ChaCha20-Poly1305, 192 bits for XChaCha20-Poly1305.
- **Authentication tag** — the fixed-size value (typically 128 bits) produced alongside the ciphertext that the decryptor recomputes and compares to detect tampering.
- **Encrypt-then-MAC** — the only safe manual composition order: encrypt first, then MAC the ciphertext; what AEAD does internally, automatically, correctly.
- **MAC-then-encrypt** — the unsafe composition order that requires decrypting before you can verify, opening padding-oracle-style attacks.
- **Cryptographic doom principle** — Moxie Marlinspike's rule: if you perform any operation on a message before verifying its MAC, you will eventually be doomed by it.
- **Forgery** — successfully producing a ciphertext (or tag) that the verifier accepts as authentic without knowing the key; the property AEAD integrity guards against.
- **Ciphertext malleability** — the property (present in non-authenticated modes like plain CTR) that lets an attacker flip bits in ciphertext to produce predictable changes in plaintext without detection; AEAD eliminates this via the tag.
- **XChaCha20-Poly1305** — an AEAD variant with an extended 192-bit nonce, used when nonces are generated randomly at high volume and the 96-bit collision risk of standard ChaCha20-Poly1305/AES-GCM is unacceptable.
- **GHASH** — the polynomial-evaluation MAC that AES-GCM uses internally to compute its authentication tag over the ciphertext and AAD.
- **Forbidden attack** — Antoine Joux's 2006 result showing that reusing a GCM nonce under one key leaks the authentication subkey, enabling forgery of arbitrary future ciphertexts under that key, not just a break of the two colliding messages.
- **AES-NI** — the x86 hardware instruction set extension that accelerates AES operations; its presence (or absence) is the main practical reason to choose AES-GCM vs. ChaCha20-Poly1305 for a given deployment target.
- **STREAM construction / chunking** — the pattern of splitting a large plaintext into per-chunk AEAD messages, each with a unique nonce and AAD that includes a chunk index, to authenticate data too large for a single AEAD call while still detecting reordering, truncation, or dropped chunks.

## Going deeper

- RFC 5116, *An Interface and Algorithms for Authenticated Encryption* — the formal AEAD interface definition that AES-GCM and ChaCha20-Poly1305 both implement.
- RFC 8439, *ChaCha20 and Poly1305 for IETF Protocols* — the ChaCha20-Poly1305 spec, including the standardized construction and test vectors.
- NIST SP 800-38D — the official GCM specification, including the nonce-collision birthday-bound analysis that justifies the "don't exceed ~2^32 random-nonce encryptions per key" guidance referenced in L07.
- Moxie Marlinspike, "The Cryptographic Doom Principle" — the essay that named the ordering failure mode this lesson opens with; still the clearest explanation of why encryption-order bugs recur across unrelated protocols.
- libsodium's `crypto_aead_*` API family — widely regarded as the best-designed high-level AEAD interface across languages via bindings; a good reference implementation to compare your language's stdlib API against.
- TLS 1.3 (RFC 8446) mandates AEAD-only cipher suites — every TLS 1.2-era non-AEAD suite (CBC-mode suites in particular) was deprecated specifically because of the manual-composition failures described above; see `../tls/_index.md` for how this plays out at the transport layer.
- Cloud KMS "encryption context" (AWS KMS, GCP Cloud KMS) is the managed-service expression of AAD — see `../secrets-management/_index.md` for how envelope encryption pipelines use it to bind wrapped data keys to the resource that owns them.
- OWASP's cryptographic-failures category (`../owasp-top-10/_index.md`, A02:2021) catalogs the real-world incidence of exactly the manual-MAC and nonce-reuse bugs this lesson addresses.
- Context binding via AAD is a narrower, cryptographic cousin of the broader access-control question covered in `../authorization/_index.md` — AAD prevents ciphertext from crossing contexts even if an authorization check is later bypassed; it is a second layer, not a replacement.
- Hoang, Reyhanitabar, Rogaway, Vizár, *Online Authenticated-Encryption and its Nonce-Reuse Misuse-Resistance* (2015) — the paper formalizing the "STREAM" chunking construction referenced above for authenticating data too large for a single AEAD call.
- Antoine Joux, *Authentication Failures in NIST version of GCM* (2006) — the original "forbidden attack" writeup showing why GCM nonce reuse is authenticity-catastrophic, not just confidentiality-weakening.
- Sibling lessons: [L05 — MACs and HMAC](./L05-macs-and-hmac.md) for the primitive AEAD replaces the manual composition of; [L07 — Nonces, IVs, and the Perils of Reuse](./L07-nonces-and-iv-reuse.md) for the full nonce-collision math; [L10 — Choosing What to Use, and Not Rolling Your Own](./L10-choosing-primitives-not-rolling-your-own.md) for where AEAD sits in the org-wide "pick a library, not a primitive" decision.
