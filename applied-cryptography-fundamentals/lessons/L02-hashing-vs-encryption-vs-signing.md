# L02 — Hashing vs Encryption vs Signing

## Intuition

Three cryptographic primitives get reached for constantly, and they get swapped for each other constantly too — which is where most of the damage happens. Think of them as three different physical objects:

- **Hashing** is a paper shredder. You feed something in, you get confetti out, and there's no way to feed the confetti back in and get the original document. The shredder is also deterministic and public — anyone can buy the same shredder and shred the same document to check the confetti matches. Nobody needs a key to operate it.
- **Encryption** is a locked box with a key. Whatever you put in comes back out, unchanged, provided you have the right key. It's explicitly designed to be reversible — that's the entire point. Lose the key and the box is now indistinguishable from garbage; that's a feature, not a bug.
- **Signing** is a wax seal pressed with your personal signet ring. Anyone in the world can look at the seal and confirm "yes, this came from the ring-holder and nobody tampered with the wax after it was pressed" — but they can't press that seal themselves, because only you hold the ring. Signing doesn't hide anything (the letter under the seal is still readable); it proves origin and integrity.

The bug pattern that recurs across every codebase you'll ever review: someone needed the shredder and reached for the locked box (or vice versa), because both "sound like" security. They're not interchangeable, and the direction of the mistake tends to be catastrophic rather than cosmetic — it's usually the difference between "attacker learns nothing" and "attacker owns every account."

## What's actually happening

Pin down what each primitive mathematically guarantees, because "it looks secure" is not a spec.

**Hashing** — `H(x) = y`. One-way, deterministic, fixed-size output regardless of input size, and any single-bit change in `x` should scramble `y` completely (the avalanche effect). There is no key. There is no "decrypt." Given `y`, recovering `x` should be computationally infeasible — not because of a locked door, but because the function genuinely throws information away (a 4 GB file hashes down to 32 bytes; that's lossy by construction). Hash functions buy you **integrity**: "has this data changed since I last saw it?" They do NOT buy you confidentiality on their own, because anyone can compute `H(x)` for any guess of `x` and compare — which is exactly the attack that sinks naive password hashing (more on that below, and fully in L08).

**Encryption** — `E(k, m) = c`, `D(k, c) = m`. Reversible, and reversible *specifically* by whoever holds `k`. This is where symmetric and asymmetric fork:
- Symmetric (AES, ChaCha20): same key encrypts and decrypts. Fast, but both parties need the same secret, which creates a key-distribution problem (L03, L04).
- Asymmetric (RSA, ECC): two mathematically linked keys. In an encryption context, **encrypt with the public key, decrypt with the private key** — anyone can lock the box, only the keyholder can open it. That's confidentiality flowing toward the key owner.

**Signing** — this is the one people get backwards most often, because it inverts the asymmetric key roles. Signing is `Sign(sk, m) = σ` and `Verify(pk, m, σ) = true/false`. Here you **sign with the private key** and **verify with the public key** — the exact opposite direction from asymmetric encryption. Why the flip? Because encryption's job is "only the intended recipient can read this" (so you lock with something public, unlock with something only they have), while signing's job is "only the claimed sender could have produced this" (so you stamp with something only you have, and let everyone check it with something public). Same keypair mechanics, opposite direction of use, because the guarantee being purchased is opposite: confidentiality-toward-one-party vs. authenticity-from-one-party.

```mermaid
flowchart LR
    subgraph ENC["Asymmetric Encryption — confidentiality"]
        direction TB
        A1["Public Key (anyone)"] -- "encrypt — open" --> M1["Ciphertext"]
        M1 -- "decrypt — restricted" --> A2["Private Key (keyholder only)"]
    end
    subgraph SIG["Digital Signature — authenticity"]
        direction TB
        B1["Private Key (signer only)"] -- "sign — restricted" --> M2["Signature"]
        M2 -- "verify — open" --> B2["Public Key (anyone)"]
    end
```

**Encryption restricts the read side (only the private-key holder decrypts); signing restricts the write side (only the private-key holder signs) — mirror images of each other.**

A useful table, because this is the thing to internalize cold:

| Primitive | Reversible? | Needs a key? | Who can do the forward op? | Who can undo/verify it? | Guarantee bought |
|---|---|---|---|---|---|
| Hash | No | No | Anyone | Anyone (by recomputing) | Integrity (data unchanged) |
| Symmetric encryption | Yes | Yes (shared secret) | Anyone with `k` | Anyone with `k` | Confidentiality |
| Asymmetric encryption | Yes | Yes (keypair) | Anyone with `pk` (encrypt) | Only holder of `sk` (decrypt) | Confidentiality toward keyholder |
| Digital signature | N/A (not meant to hide data) | Yes (keypair) | Only holder of `sk` (sign) | Anyone with `pk` (verify) | Authenticity + integrity of origin |

Note the pattern: hashing has zero keys because it isn't trying to restrict anyone — it's a public, repeatable check. Encryption restricts *reading*. Signing restricts *producing*. If you remember nothing else, remember that signing restricts the write side and opens the read/verify side to everyone — which is precisely backwards from what your intuition says "a secret key" should do, and precisely why this is the most commonly botched of the three in interviews and in real code.

## The workflow

A repeatable way to pick the right primitive when you're staring at a requirement:

1. **Ask what property you actually need.** Say it out loud in guarantee-language, not primitive-language: "nobody should be able to read this in transit" (confidentiality → encryption), "I need to detect if this file was tampered with" (integrity → hash or MAC), "I need to prove this message really came from Alice" (authenticity → signature or MAC).
2. **Ask whether you ever need the original value back.** If yes, under any circumstance — you must reverse it — hashing is disqualified outright. This single question kills the "encrypt with a hash" bug before it's written. Passwords: no, you never need the plaintext back, you only need to compare — hash (properly, see L08). Credit card numbers for a "last 4 digits" display feature where support needs full recovery for a legitimate business reason: yes, reversible — encrypt.
3. **Ask whether the party checking is the same party who created it, or a third party who needs proof of origin.** If it's "did *I* (or anyone with a shared secret) produce this," a MAC/HMAC is often sufficient and cheaper (L05). If it's "can an outside party who never talked to me before verify this came from me," you need asymmetric signing plus a way to trust the public key (a certificate, L09).
4. **Ask who holds which key, and in which direction data needs to flow.** Draw it: box arrow for encryption (lock with A, unlock with B), seal arrow for signing (stamp with A, check with B). If your diagram has the private key on the "everyone can do this" side, you've built it backwards.
5. **Never combine primitives ad hoc.** "I'll hash it then XOR it then base64 it" is not a threat model, it's superstition. Reach for a named, reviewed construction (AEAD for confidentiality+integrity together, HMAC for a keyed integrity/authenticity check, a standard signature scheme). This is the seed of L10.

```mermaid
flowchart TD
    Start["What property do you need?"] --> Conf{"Confidentiality — nobody\nelse should read it?"}
    Conf -- yes --> Encrypt["Encryption\n(symmetric or asymmetric)"]
    Conf -- no --> Integ{"Need the original\nvalue back, ever?"}
    Integ -- "yes, must reverse" --> Encrypt
    Integ -- "no, compare only" --> Party{"Who checks it —\nsame party w/ shared secret,\nor an outside third party?"}
    Party -- "just detect accidental\ncorruption, no adversary" --> Hash["Plain Hash"]
    Party -- "same party / shared secret,\nmust resist forgery" --> MAC["MAC / HMAC"]
    Party -- "outside third party,\nno prior shared secret" --> Sign["Digital Signature"]
```

**Two questions — "get it back?" and "who's checking?" — route you to hash, encryption, MAC, or signature; skipping either question is how the bug class in this lesson gets written.**

## Produce the artifact

Below are **three vulnerable-vs-fixed snippets**, annotated. This is the artifact: an annotated code review identifying where a hash was used where encryption/MAC was needed, or vice versa, plus the concrete fix and *why* it's the fix (not just "use bcrypt").

---

### Snippet 1 — "Encrypting" a password instead of hashing it (and the inverse mistake, hashing something that needed to be reversible)

```python
# VULNERABLE — reversible encryption used for a value that must NEVER be reversed
import base64
from Crypto.Cipher import AES

SECRET_KEY = b"0123456789abcdef"  # 16-byte AES key, hardcoded

def store_password(password: str) -> str:
    cipher = AES.new(SECRET_KEY, AES.MODE_ECB)
    padded = password.ljust(16).encode()[:16]
    ciphertext = cipher.encrypt(padded)
    return base64.b64encode(ciphertext).decode()

def check_password(password: str, stored: str) -> bool:
    cipher = AES.new(SECRET_KEY, AES.MODE_ECB)
    padded = password.ljust(16).encode()[:16]
    return base64.b64encode(cipher.encrypt(padded)).decode() == stored
```

**Why this is broken:** two compounding mistakes. First, the design mistake — a password only ever needs to be *compared*, never *retrieved*. Reaching for encryption here means the plaintext of every user's password is recoverable by anyone who steals `SECRET_KEY`, which sits in the same codebase/config as the ciphertexts. A single key leak (a `git log`, a misconfigured S3 bucket, a compromised CI runner) decrypts every password in the database instantly — no cracking required. Second mistake stacked on top: ECB mode with truncated/padded fixed-length blocks means identical passwords produce identical ciphertext, so an attacker doesn't even need the key to see which users share a password.

```python
# FIXED — one-way KDF designed for password storage, no key to leak
import argon2

ph = argon2.PasswordHasher()  # tuned memory/time cost, unique random salt per call

def store_password(password: str) -> str:
    return ph.hash(password)  # includes algorithm, params, salt, and digest in one string

def check_password(password: str, stored: str) -> bool:
    try:
        ph.verify(stored, password)
        return True
    except argon2.exceptions.VerifyMismatchError:
        return False
```

**Why this is the fix:** Argon2 is a one-way KDF (L08) — there is no key to steal that unlocks every password at once, because there's no lock at all, only a slow, salted, memory-hard fingerprint. A database leak forces attackers into per-password brute force, and the "memory-hard" cost makes that brute force expensive even on GPUs/ASICs. The salt (baked into the output string) also kills the "identical inputs, identical outputs" leak that ECB had.

---

### Snippet 2 — Hashing a message when authenticity, not just integrity, was required

```javascript
// VULNERABLE — unkeyed hash used to "protect" a message a client can also compute
function sendPaymentRequest(amount, account) {
  const message = `${amount}:${account}`;
  const checksum = sha256(message); // no secret involved
  return { message, checksum };
}

function verifyPaymentRequest(message, checksum) {
  return sha256(message) === checksum; // anyone can recompute this
}
```

**Why this is broken:** the developer wanted "prove this request wasn't tampered with and really came from our client," but a plain hash proves neither. `sha256` takes no key, so an attacker intercepting or forging a request just recomputes `sha256(newMessage)` themselves and swaps in a new checksum that verifies perfectly. This is the classic "I used a hash where I needed authenticity" bug — the hash *does* detect accidental corruption (integrity against noise), but it does nothing against a deliberate adversary who can run the same public function you can.

```javascript
// FIXED — HMAC: a hash keyed with a secret only client and server share
const crypto = require('crypto');
const SHARED_SECRET = process.env.PAYMENT_HMAC_KEY; // loaded from secrets manager, not committed

function sendPaymentRequest(amount, account) {
  const message = `${amount}:${account}`;
  const mac = crypto.createHmac('sha256', SHARED_SECRET).update(message).digest('hex');
  return { message, mac };
}

function verifyPaymentRequest(message, mac) {
  const expected = crypto.createHmac('sha256', SHARED_SECRET).update(message).digest('hex');
  return crypto.timingSafeEqual(Buffer.from(mac), Buffer.from(expected)); // constant-time compare
}
```

**Why this is the fix:** HMAC (L05) folds a secret key into the hash construction, so producing a valid `mac` requires the key — an attacker who can read/modify the message in flight still can't forge a matching tag without `SHARED_SECRET`. Note the second, smaller fix riding along: the comparison uses `timingSafeEqual` instead of `===`, because a naive string comparison short-circuits on the first mismatched byte and leaks timing information an attacker can use to guess the correct MAC byte-by-byte. That's a real, exploitable side channel, not theoretical paranoia — it's the same class of bug as the padding oracle attacks covered in L10.

---

### Snippet 3 — Verifying with the wrong key: signature-verification built like decryption

```java
// VULNERABLE — treats signature verification as if it were asymmetric decryption
public boolean verifyLicense(byte[] licenseData, byte[] signature, PrivateKey serverPrivateKey) {
    Cipher cipher = Cipher.getInstance("RSA/ECB/PKCS1Padding");
    cipher.init(Cipher.DECRYPT_MODE, serverPrivateKey);
    byte[] recovered = cipher.doFinal(signature);
    return Arrays.equals(recovered, sha256(licenseData));
}
```

**Why this is broken:** this ships the **private key** inside the client application (a desktop license checker) so it can "decrypt" the signature — but that private key is now sitting in every user's install directory, extractable with a decompiler in minutes. Once it leaks, anyone can *sign* (not just verify) arbitrary license files, because signing and "RSA decrypt" are mechanically similar operations. The developer reused encryption's key direction (encrypt-public/decrypt-private) for a task that needed signing's key direction (sign-private/verify-public), and shipped the wrong half of the keypair to every user's machine. This is the "backwards from intuition" trap called out in the Intuition section, landing exactly where it does the most damage: server-side secrets ending up in client-side binaries.

```java
// FIXED — real signature verification, public key ships to clients, private key never leaves the server
public boolean verifyLicense(byte[] licenseData, byte[] signature, PublicKey serverPublicKey) {
    Signature verifier = Signature.getInstance("SHA256withRSA");
    verifier.initVerify(serverPublicKey);
    verifier.update(licenseData);
    return verifier.verify(signature); // true only if signed by the matching private key
}

// Server-side, run once when issuing a license, private key never leaves this process:
public byte[] issueLicense(byte[] licenseData, PrivateKey serverPrivateKey) throws Exception {
    Signature signer = Signature.getInstance("SHA256withRSA");
    signer.initSign(serverPrivateKey);
    signer.update(licenseData);
    return signer.sign();
}
```

**Why this is the fix:** `verifyLicense` now ships only `serverPublicKey` to clients — the thing that's *safe* to distribute, because possessing it only lets you check signatures, not create them. The private key stays server-side in `issueLicense`, used exactly once per license grant, and is never bundled into anything an end user's machine can decompile. This restores the correct asymmetry: sign with private (restricted), verify with public (open to everyone) — the opposite direction of "encrypt with public, decrypt with private," and the exact distinction this lesson exists to drill in.

---

**Artifact summary table** (what a reviewer should produce for each finding):

| # | Wrong primitive used | Right primitive | Root cause | Blast radius if shipped |
|---|---|---|---|---|
| 1 | Reversible encryption for passwords | Argon2/bcrypt/scrypt (KDF) | Confused "must compare" with "must retrieve" | Full plaintext password recovery on key leak |
| 2 | Unkeyed hash for request authenticity | HMAC-SHA256 | Confused integrity-against-noise with authenticity-against-adversary | Trivial request forgery |
| 3 | Asymmetric decryption for signature verify | RSA/ECDSA `Signature.verify` | Confused encryption's key direction with signing's key direction | Private key shipped client-side; forged licenses |

## Pitfalls

- **"Encrypting" a password** — the single most common instance of this bug class; see Snippet 1. If you can imagine ever needing the plaintext back, you've disqualified hashing; if you can't imagine ever needing it back, you've disqualified encryption. There is no third option where you "sort of" need it back — pick one.
- **`SHA256(password)` with no salt, no key stretching** — a hash alone is not a password hash. It's fast by design (hashing needs to be fast for file-integrity use cases), which is exactly wrong for password storage, where you want it *slow* to blunt brute force. This is L08's whole subject; flag it here as the pitfall, fix it there.
- **Using a plain hash to "sign" something** — `H(message)` published alongside the message proves nothing about origin, because anyone can compute `H` on anything. This is only integrity-against-corruption, not authenticity-against-forgery. Needs a key: HMAC (symmetric, shared secret) or a real signature (asymmetric, keypair).
- **Verifying a signature by "decrypting" it with the public key using generic RSA decrypt** — even when someone gets the direction right (public key on the verify side), reimplementing verification as raw RSA operations instead of using the language's `Signature`/`Verify` API skips padding and hash-comparison steps that prevent forgery (Bleichenbacher-style attacks). Always use the dedicated signature API, never hand-roll RSA math for this.
- **Reusing an encryption keypair for signing, or vice versa** — some algorithms (raw RSA) are flexible enough to let you do both, but mixing purposes on one keypair creates cross-protocol attacks where a valid signature can sometimes be replayed as a valid decryption oracle input. Generate separate keypairs for separate purposes.
- **Comparing hashes/HMACs with `==` or `.equals()`** — as in Snippet 2, non-constant-time comparison of secret-derived values leaks timing information. Always use a constant-time comparison function for MACs, signatures, and any secret-derived digest comparison.
- **Assuming "asymmetric" always means "encryption"** — asymmetric cryptography covers both encryption (RSA-OAEP, ECIES) and signing (RSA-PSS, ECDSA, Ed25519), and the key direction flips between the two. Don't let "it uses a public/private keypair" be the end of the analysis — ask which operation is happening.
- **Rolling a custom "encrypt-then-hash" scheme instead of using AEAD** — piecing hashing and encryption together by hand is exactly the anti-pattern L10 targets; it's easy to get the order wrong (hash-then-encrypt is not the same security property as encrypt-then-MAC) and easy to skip binding the associated data. Use a standard AEAD construction (L06) when you need confidentiality and integrity together.

## Terms used

- **Digest** — the fixed-size output of a hash function (e.g., 32 bytes for SHA-256), regardless of input size.
- **One-way function** — a function that's easy to compute forward and computationally infeasible to invert.
- **Ciphertext / plaintext** — the encrypted output / the original readable input to an encryption function.
- **Symmetric key** — a single shared secret used for both encrypting and decrypting (or both MAC-generating and MAC-verifying).
- **Keypair (public/private)** — a mathematically linked pair used in asymmetric cryptography; what each half is used *for* depends on whether you're doing encryption or signing (this lesson's core distinction).
- **MAC (Message Authentication Code)** — a keyed integrity+authenticity tag, typically built from a hash (HMAC) or a block cipher (CMAC); requires a shared secret to produce or verify.
- **Signature** — an asymmetric proof of origin, produced with a private key and checkable by anyone with the corresponding public key.
- **Salt** — random data mixed into a hash input (especially for password hashing) so identical inputs don't produce identical outputs, defeating precomputed lookup tables.
- **Key stretching** — deliberately making a hash/KDF slow and memory-intensive so brute-forcing many guesses is expensive.
- **Constant-time comparison** — a comparison routine whose execution time doesn't depend on where the first differing byte is, closing timing side channels.
- **Certificate / PKI** — the trust infrastructure that binds a public key to an identity, so "verify with this public key" can mean something to a stranger (full treatment in L09).

## Going deeper

- Cross-link forward: L05 (MACs and HMAC) formalizes Snippet 2's fix; L08 (KDFs and Password Hashing) formalizes Snippet 1's fix in depth — cost parameters, why Argon2id over Argon2i/d, migration strategies from legacy `MD5`/`SHA1` password columns; L09 (Digital Signatures and PKI) formalizes Snippet 3's fix — certificate chains, trust anchors, and what a browser padlock actually attests to.
- Cross-link back: L01 (The Three Guarantees) is the vocabulary this lesson assumes — confidentiality, integrity, authenticity — go there first if those three words aren't already crisp.
- Forward pointer: L04 (Asymmetric Crypto and Key Exchange) goes deeper on *why* the public/private roles flip between encryption and signing at the math level (trapdoor functions vs. the Fiat-Shamir-style transform behind most signature schemes) — this lesson deliberately stayed at the "which key goes where" level; L04 explains the mechanism.
- Related corpus guide: `../web-auth/_index.md` — session tokens, JWTs, and password reset flows all lean on the hash/HMAC/signature distinction from this lesson; a forged JWT is almost always this lesson's Snippet 3 mistake wearing a different hat (an app that verifies a JWT's `HS256` signature using a key an attacker can also read, or worse, accepts `alg: none`).
- Related corpus guide: `../secrets-management/_index.md` — Snippet 1 and Snippet 3 both trace back to *where the key lives*; primitive selection only holds if the key itself isn't sitting in a git repo or a client binary.
- If you want the historical scar tissue: read up on the Adobe 2013 breach (encrypted, not hashed, passwords with a shared key — millions of plaintext-recoverable passwords) and the LinkedIn 2012 breach (unsalted SHA-1 password hashes) — both are Snippet-1-shaped mistakes at real-world scale, and both are worth five minutes of reading before you touch a login form.
