# L03 — Symmetric Crypto and Block Cipher Modes

One-line: AES is fast and shared-key, but the mode of operation (ECB/CBC/CTR/GCM) decides whether it's actually safe.

## Intuition

AES is a block cipher: it's a keyed shuffle that scrambles exactly 16 bytes at a time. Give it the same 16 bytes and the same key twice, and it produces the same 16 scrambled bytes twice — every time, deterministically. That's not a bug in AES, it's the definition of a block cipher. AES-128, AES-192, AES-256 are all, by themselves, just very good permutations of a fixed-size box.

Real data is never exactly 16 bytes. A JPEG is megabytes. A JSON payload is a few hundred bytes. A log stream never ends. So every practical use of AES needs a *mode of operation*: a recipe for chaining many block-cipher calls together to cover arbitrary-length data. The mode is doing at least as much security work as the cipher itself. This is the part almost every tutorial glosses over, and it's the part that actually breaks in production: `AES.encrypt(data, key)` is not a complete API call — mode, IV/nonce, and (for most modes) integrity are all separate decisions you're making whether you realize it or not, and the wrong combination of those decisions produces ciphertext that "looks encrypted" while leaking exactly the information you were trying to hide.

The canonical demonstration is a picture. Take the Linux mascot — Tux the penguin, or any bitmap with big flat colored regions — and encrypt it under AES-ECB. Render the encrypted bytes back as pixels. You still see the penguin. Fuzzy, recolored, but unmistakably a penguin. That single image is the most effective crypto pedagogy artifact in existence, and it's the artifact for this lesson.

## What's actually happening

### Why ECB leaks structure

ECB (Electronic Codebook) is the "no mode" mode: split the plaintext into 16-byte blocks, encrypt each block independently with the same key, concatenate the results.

```
C1 = E(K, P1)
C2 = E(K, P2)
C3 = E(K, P3)
...
```

There's no chaining, no randomization, nothing that ties block N to block N-1. So identical plaintext blocks *always* produce identical ciphertext blocks. In a bitmap, a large region of solid background color is dozens of repeated 16-byte plaintext blocks in a row. ECB maps every one of those identical blocks to the identical ciphertext block. The pixel *values* are scrambled — you can't recover the original RGB — but the pixel *pattern* survives perfectly, because "same input block -> same output block" preserves edges, boundaries, and repetition structure. That's the ECB penguin: confidentiality of content, zero confidentiality of structure.

This isn't a bitmap-specific quirk. Any structured data with repetition — database rows with a shared prefix, fixed-format records, padded fields, whitespace-heavy JSON — leaks the same way under ECB. It's why ECB is the one mode you should treat as a bug report if you find it in a codebase, not a design choice to review.

### CBC: chaining fixes the pattern, at a cost

CBC (Cipher Block Chaining) XORs each plaintext block with the *previous ciphertext block* before encrypting, so identical plaintext blocks produce different ciphertext as long as what precedes them differs:

```
C1 = E(K, P1 XOR IV)
C2 = E(K, P2 XOR C1)
C3 = E(K, P3 XOR C2)
```

The IV (initialization vector) seeds the first block so that encrypting the same plaintext twice with the same key still produces different ciphertext, provided the IV differs. Encrypt that same bitmap under CBC and the penguin disappears into uniform noise — that's the visual payoff of this lesson's lab.

CBC's costs:
- **Sequential by construction.** Encryption of block N needs ciphertext N-1, so you can't parallelize encryption across blocks (decryption *can* be parallelized, since every ciphertext block is already available).
- **Error propagation.** Flip a bit in ciphertext block Cn during transit or storage, and on decryption block Pn comes out completely garbled (because Cn feeds the block cipher), *and* Pn+1 gets exactly that same bit flipped in a predictable position (because Cn also gets XORed into Pn+1's decryption) — one garbled block plus one precisely-corrupted block. That precise, attacker-controlled corruption is the basis of CBC bit-flipping attacks against unauthenticated CBC.
- **Needs padding.** Plaintext must be padded to a multiple of the block size (PKCS#7 is standard), which opens the door to padding oracle attacks if a padding-validation failure is distinguishable from other failures (see Pitfalls).
- **No integrity.** CBC says nothing about whether the ciphertext was tampered with. An attacker can flip ciphertext bits and CBC will happily decrypt to *different, attacker-influenced* plaintext with no error. CBC alone answers confidentiality only — never ship it without a separate MAC (see L05, L06).

### CTR: turn a block cipher into a stream cipher

CTR (Counter) mode doesn't encrypt the plaintext at all. It encrypts a counter (nonce concatenated with a block counter), and XORs that keystream against the plaintext:

```
keystream_i = E(K, nonce || counter_i)
Ci = Pi XOR keystream_i
```

Because the keystream for block N doesn't depend on block N-1's ciphertext or plaintext, every block's keystream can be computed independently — full parallelism, in either direction, and you can seek to and decrypt block 12,000 of a file without touching blocks 0-11,999. It also needs no padding, since it's a stream cipher: plaintext of any length just gets XORed with a keystream of the same length. This is exactly what you want for random-access file encryption, disk encryption, and high-throughput streaming.

Costs:
- **No integrity**, same as CBC — CTR is confidentiality-only. Flipping a ciphertext bit flips the corresponding plaintext bit predictably (worse than CBC's propagation in some ways — it's a clean, surgical single-bit flip with no adjacent-block corruption to reveal that tampering happened).
- **Catastrophic nonce reuse.** If you ever encrypt two different messages with the same key and the same nonce/counter start, the two keystreams are identical, and XOR-ing the two ciphertexts together cancels the keystream out entirely: `C1 XOR C2 = P1 XOR P2`. That's classic two-time-pad breakage, and with enough reused-nonce ciphertext pairs (or known plaintext) it's often fully recoverable. Nonce management for CTR is not optional bookkeeping — it's the whole security model (see L07).

### GCM: CTR plus integrity, bundled

GCM (Galois/Counter Mode) is CTR-mode encryption plus a Galois-field-based MAC (GMAC) computed over the ciphertext and any associated data, producing a single authentication tag alongside the ciphertext. It's the standard AEAD (Authenticated Encryption with Associated Data) construction paired with AES — see L06 for the general AEAD concept.

```
(C, tag) = AES-GCM-Encrypt(K, nonce, plaintext, associated_data)
```

On decrypt, the tag is recomputed and compared; if it doesn't match, GCM refuses to hand back any plaintext at all — no "decrypt now, validate later," no partial output. That single property closes off CBC bit-flipping and CTR bit-flipping in one move: tampered ciphertext simply fails, full stop.

GCM inherits CTR's parallelism (encryption and the tag computation are both parallelizable) and its no-padding streaming friendliness, plus it adds authenticated *associated data* — plaintext-visible metadata (like a header, a version byte, or a routing key) that gets covered by the integrity tag without being encrypted. That's the "AD" in AEAD, and it's exactly what you want for envelope structures where some fields must stay in the clear but still can't be tampered with.

GCM's one sharp edge, and it's sharper than CBC's or plain CTR's: **nonce reuse under GCM doesn't just break confidentiality (like CTR), it can break authentication too** — repeated-nonce GCM ciphertexts can leak the authentication subkey and let an attacker forge valid tags for arbitrary messages. Because of this, the standard 96-bit (12-byte) GCM nonce is usually generated randomly per message and the birthday-bound math means you should not encrypt more than roughly 2^32 messages under one key with random 96-bit nonces before rotating (see L07 for the counting).

### Worked example: what nonce reuse actually hands an attacker

This is worth doing with real bytes once, because "catastrophic" is an easy word to skim past. Suppose a service encrypts two different short messages under CTR (or GCM's CTR core) with the same key and, due to a bug, the same nonce:

```
P1 = "TRANSFER:1000"
P2 = "TRANSFER:9999"
keystream = E(K, nonce || 0)   # identical for both, since key and nonce match

C1 = P1 XOR keystream
C2 = P2 XOR keystream
```

An attacker who intercepts both `C1` and `C2` doesn't need the key at all:

```
C1 XOR C2 = (P1 XOR keystream) XOR (P2 XOR keystream) = P1 XOR P2
```

The keystream cancels out completely. `P1 XOR P2` alone is often enough to recover both plaintexts if the attacker knows or can guess the format of one of them (here, the shared `"TRANSFER:"` prefix cancels to zero, immediately confirming the structure and isolating the two numeric fields for a trivial guess-and-check). This is exactly the classical two-time-pad break, and it's the reason nonce management gets its own lesson (L07) instead of being a footnote here — the failure requires no cryptanalysis, only two ciphertexts and an XOR.

### Mapping modes back to the three guarantees

L01 draws the line between confidentiality, integrity, and authenticity as three separate guarantees you buy separately. Modes make that abstract point concrete: ECB, CBC, and CTR are confidentiality-only primitives — full stop. None of them tell the receiver anything about whether the bytes they're decrypting are the bytes that were originally encrypted. GCM is the first mode in this lesson that buys you a second guarantee (integrity of the ciphertext, and authenticity if the key is genuinely known only to the legitimate sender) bundled into the same call. That's the entire reason "just use GCM" is defensible advice rather than a glib oversimplification: it's not that GCM is "more secure AES," it's that it collapses two of L01's three guarantees into one API call instead of leaving you to compose them (and get the composition order wrong) yourself.

### Side-by-side

| Property | ECB | CBC | CTR | GCM |
|---|---|---|---|---|
| Leaks plaintext patterns | Yes — identical blocks -> identical ciphertext | No | No | No |
| Needs padding | Yes | Yes (PKCS#7) | No (stream) | No (stream) |
| Parallel encrypt | Yes (meaningless, since it's insecure) | No | Yes | Yes |
| Parallel decrypt | Yes | Yes | Yes | Yes |
| Random access / seek | Yes | No (need prior block) | Yes | Yes |
| Error propagation | Single block only, no cascade | 1 corrupted block + 1 precisely bit-flipped block | Single bit flips predictably, no cascade | Any tamper -> whole message rejected |
| Built-in integrity | No | No | No | Yes (GMAC tag) |
| Vulnerable to bit-flipping tampering | N/A (already broken) | Yes | Yes | No — tag rejects it |
| Catastrophic failure mode | Structure leaks always | IV reuse leaks first-block XOR relationship | Nonce reuse -> full plaintext XOR recoverable | Nonce reuse -> confidentiality *and* forgeable tags |
| Should you use it | Never | Only with a separate MAC, and only if you have a specific reason not to use an AEAD | Confidentiality-only edge cases, or as GCM's inner mode | Default choice for new work |

## The workflow

1. **Rule out ECB immediately.** If you see `AES/ECB/...` (Java), `MODE_ECB` (Python `pycryptodome`), or a "default" AES call with no mode specified in a language whose library defaults to ECB (some do), treat it as a defect, not a style choice.
2. **Default to an AEAD mode (GCM, or ChaCha20-Poly1305 if you're avoiding AES for platform/performance reasons).** Don't start from CBC or raw CTR and bolt on a MAC yourself unless you have a specific, understood reason (e.g., FIPS-mode CBC-HMAC pinned by a compliance requirement, or a hardware/library constraint that forces it). Rolling your own AEAD-equivalent out of CBC + HMAC-SHA256 (as TLS's old cipher suites did, and as some encrypted cookie/session libraries still do) is workable but strictly more places to get the composition order wrong — see L05 and L10 on Encrypt-then-MAC vs MAC-then-Encrypt.
3. **Generate a fresh nonce/IV per encryption, never per key.** For GCM: 96-bit random nonce via a CSPRNG (`os.urandom`, `crypto.randomBytes`), or a strictly-monotonic counter if you can guarantee no restarts/replicas duplicate it. For CBC: 128-bit random IV via CSPRNG, every single call. Never derive it from a counter you don't fully control, never reuse across key rotations without also rotating the counter.
4. **Decide what workload you're encrypting and let that pick CBC vs CTR/GCM vs neither.**
   - *Bulk file encryption, at rest, whole file available up front:* AES-GCM (or AES-256-GCM). You want the integrity tag, and you may want random access for large files later.
   - *Streaming / unknown total length / low-memory device:* CTR-family (GCM is CTR + tag, so still GCM) — you can encrypt and emit blocks as they arrive without buffering the whole message, and you're not stuck computing padding at the end.
   - *Very large files needing random-access reads (like an encrypted disk image or a video file you seek into):* CTR or GCM in chunked form (many real systems split into fixed-size chunks, each independently GCM-encrypted and tagged, because a single GCM tag can't validate a byte-range read from the middle of a multi-GB blob) — see L06 for chunked-AEAD framing.
   - *Legacy interop or compliance-pinned CBC-HMAC:* fine, but pair it with HMAC-SHA-256 over the ciphertext (Encrypt-then-MAC), verify the MAC in constant time before touching the ciphertext, and never surface distinguishable errors for MAC failure vs padding failure.
5. **Never hand-roll the composition.** Use your language's AEAD primitive as a single call (`cryptography.hazmat.primitives.ciphers.aead.AESGCM`, Node's `crypto.createCipheriv('aes-256-gcm', ...)` with `.getAuthTag()`, Go's `cipher.NewGCM`), not `cipher-mode` + `hmac` glued together by hand, unless you're the one team in the org whose job is exactly that composition.
6. **Verify before trusting.** On decrypt, treat tag/MAC verification failure as "reject the entire message," with no partial plaintext ever returned to the caller and no distinct error message that reveals *why* it failed.

### Quick reference: calling the right API per language

| Language / library | AEAD call to reach for | What to avoid |
|---|---|---|
| Python (`cryptography`) | `AESGCM(key).encrypt(nonce, data, aad)` | `Cipher(algorithms.AES(key), modes.ECB())`, hand-rolled CBC+HMAC |
| Node.js (`crypto`) | `createCipheriv('aes-256-gcm', key, nonce)` + `.getAuthTag()` | `createCipheriv('aes-256-ecb', ...)`, forgetting to check `.getAuthTag()` on decrypt |
| Go | `cipher.NewGCM(block)` | Composing `cipher.NewCBCEncrypter` with a separate `hmac` package unless required for interop |
| Java | `Cipher.getInstance("AES/GCM/NoPadding")` | `Cipher.getInstance("AES")` (silently resolves to ECB on many providers) |
| .NET | `AesGcm` class (`System.Security.Cryptography`) | `Aes.Create()` left at its default `CipherMode.CBC` with no paired HMAC |

## Produce the artifact

**Lab: encrypt the same bitmap under ECB and CBC/GCM, visually compare, explain what's leaking.**

Minimal Python using `cryptography` (or swap in `pycryptodome`, same idea):

```python
from cryptography.hazmat.primitives.ciphers import Cipher, algorithms, modes
from cryptography.hazmat.primitives.ciphers.aead import AESGCM
import os
from PIL import Image

key = os.urandom(32)  # AES-256 key

def load_bmp_pixels(path):
    img = Image.open(path).convert("RGB")
    return img, img.tobytes()

def encrypt_ecb(data, key):
    # pad to 16-byte multiple for demo purposes; ECB has no integrity, don't ship this
    pad_len = 16 - (len(data) % 16)
    data += bytes([pad_len]) * pad_len
    cipher = Cipher(algorithms.AES(key), modes.ECB())
    enc = cipher.encryptor()
    return enc.update(data) + enc.finalize()

def encrypt_cbc(data, key, iv):
    pad_len = 16 - (len(data) % 16)
    data += bytes([pad_len]) * pad_len
    cipher = Cipher(algorithms.AES(key), modes.CBC(iv))
    enc = cipher.encryptor()
    return enc.update(data) + enc.finalize()

def encrypt_gcm(data, key, nonce):
    aesgcm = AESGCM(key)
    return aesgcm.encrypt(nonce, data, associated_data=None)  # returns ciphertext || tag

img, raw = load_bmp_pixels("tux.bmp")

ecb_out = encrypt_ecb(raw, key)[:len(raw)]          # truncate padding for pixel remap
cbc_out = encrypt_cbc(raw, key, os.urandom(16))[:len(raw)]
gcm_out = encrypt_gcm(raw, key, os.urandom(12))[:len(raw)]  # drop trailing 16-byte tag for the image remap

for name, blob in [("ecb", ecb_out), ("cbc", cbc_out), ("gcm", gcm_out)]:
    Image.frombytes("RGB", img.size, blob[:len(raw)]).save(f"tux_{name}.bmp")
```

Steps:
1. Find (or make) a bitmap with large flat-color regions — the classic ECB penguin, a simple logo, or even a screenshot with solid background. Must be an uncompressed/raw format (BMP or raw pixel buffer) — a compressed format like PNG or JPEG already randomizes the byte layout before encryption even touches it, and the demo won't show anything.
2. Run all three encryptions over the *raw pixel bytes*, not the file including headers (or encrypt the whole file and just re-view the ciphertext bytes as raw pixels of the same width/height afterward — either works for the visual).
3. Re-render each ciphertext as an image of the same dimensions.
4. Look at the three outputs side by side: ECB output should still show the outline/silhouette of the original image in ciphertext-colored blocks; CBC and GCM output should look like uniform static with zero recognizable structure.
5. Write two paragraphs:
   - **Paragraph 1 (what's leaking and why):** name the mechanism — ECB encrypts identical 16-byte plaintext blocks to identical ciphertext blocks with no chaining or randomization, so repeated structure in the plaintext (flat color regions) is preserved 1:1 in the ciphertext, even though the actual color values are unrecoverable without the key. State plainly: ECB provides confidentiality of *values* but not of *structure*, and structure alone is often enough to identify content (this is the same failure class as leaking that two database rows share a prefix, or that two API payloads are identical).
   - **Paragraph 2 (why CBC/GCM don't leak it):** explain that CBC's chaining (XOR with previous ciphertext block) and a random IV mean identical plaintext blocks produce different ciphertext depending on what precedes them and which IV was used, destroying the block-to-block correlation; GCM does the same via its keystream (nonce + counter, never repeating the same keystream block for two different messages) and additionally would catch any tampering with an authentication tag that ECB and raw CBC have no equivalent of. Name which one you'd actually ship (GCM) and why (integrity + no padding oracle + parallelism), tying back to the workload-based mode choice from the workflow section.

Save the three output bitmaps plus the two-paragraph writeup as the artifact.

## Pitfalls

- **ECB as a "temporary" default.** Some libraries and legacy codebases silently default to ECB when a mode isn't specified (older Java `Cipher.getInstance("AES")` resolves to `AES/ECB/PKCS5Padding` on many providers). Always specify the mode explicitly and grep for bare `"AES"` cipher strings in review.
- **Padding oracle attacks on CBC.** If a system decrypts CBC ciphertext and returns a *different, distinguishable* error for "padding was invalid" versus "padding was valid but the data was garbage" (different HTTP status, different timing, different error message), an attacker can use that oracle to decrypt the entire ciphertext byte-by-byte without the key — this is exactly how the 2010 ASP.NET padding oracle and 2014 POODLE (SSLv3 CBC padding) attacks worked. Fix: use an AEAD (padding oracle can't exist without padding) or, if stuck with CBC, verify the MAC *before* attempting to unpad, and return one generic error for any failure.
- **Nonce/IV reuse — the single most common real-world break.** Hardcoding an IV to all-zeros "because it's just for testing" and shipping it; reusing a GCM nonce across key rotations because the counter got reset; deriving nonces from a timestamp with insufficient resolution under high throughput. Any of these silently destroys the security guarantee with no error at encrypt time — it only shows up when someone has two ciphertexts to compare. Covered in depth in L07; the short version is: random 96-bit nonces for GCM, and track a hard rotation limit.
- **CBC/CTR without a MAC, but the developer thinks "encrypted" implies "tamper-proof."** It doesn't. Confidentiality-only modes give zero guarantee that the ciphertext you're decrypting is the ciphertext that was originally produced. This is the single most common conceptual gap between "I encrypted it" and "it's actually safe" — see L01 for why confidentiality and integrity are separate guarantees you buy separately unless you explicitly choose an AEAD.
- **Rolling a custom AEAD by concatenating IV + ciphertext + a naive MAC over the plaintext instead of the ciphertext (MAC-then-Encrypt instead of Encrypt-then-MAC).** This has repeatedly produced padding-oracle-adjacent vulnerabilities in the wild (the "Lucky 13" family of attacks against TLS's CBC-HMAC construction). Prefer a vetted AEAD over composing your own; if you must compose, Encrypt-then-MAC over the full ciphertext (including IV) is the only composition order considered safe today.
- **ECB used "just for this one field" because full-file semantics don't apply (e.g., encrypting individual database column values with a single fixed key and no IV per row).** This is ECB in disguise: identical plaintext values (a common status flag, a repeated foreign key, a common name) still produce identical ciphertext, letting an attacker infer equality relationships across rows without decrypting anything. Same failure mode as the ECB penguin, just at row-column granularity instead of pixel granularity.
- **Assuming AES-256 is "more secure" than AES-128 in a way that matters for these mode failures.** Key size does nothing to fix a mode problem — a broken mode with a 256-bit key is still broken. Don't let key-size theater substitute for mode correctness in a review.
- **Encrypting a multi-gigabyte file as one single GCM operation.** GCM's authentication tag covers the whole ciphertext as one unit, so decryption can't release *any* plaintext until the entire tag is verified — meaning the whole file has to be buffered and fully received before the first verified byte comes out. For large files or streams, use fixed-size chunking with a per-chunk nonce and tag (each chunk independently AEAD-encrypted, with chunk index bound into the nonce or associated data to prevent chunk reordering/truncation) rather than one GCM call over the entire blob.

## Terms used

- **Block cipher** — a keyed permutation over fixed-size blocks (AES: 128-bit / 16-byte blocks), deterministic for a given key and input block.
- **Mode of operation** — the algorithm for applying a block cipher across data longer than one block (ECB, CBC, CTR, GCM, and others like XTS for disk encryption).
- **IV (initialization vector)** — a per-message value that seeds a mode like CBC so identical plaintexts don't produce identical ciphertexts; must be unpredictable/random and never reused with the same key in CBC.
- **Nonce** — "number used once"; the CTR/GCM equivalent of an IV, combined with an internal counter to generate a unique keystream per message. Reuse is catastrophic (see L07).
- **Keystream** — the pseudorandom byte sequence a stream-cipher-style mode (CTR, GCM's CTR core) generates from the key and nonce, XORed against plaintext to produce ciphertext.
- **PKCS#7 padding** — the standard scheme for padding plaintext to a multiple of the block size before block-cipher modes like CBC that require full blocks.
- **AEAD (Authenticated Encryption with Associated Data)** — a mode family (GCM, ChaCha20-Poly1305) that produces ciphertext plus an authentication tag in one operation, covering both confidentiality and integrity, and optionally authenticating unencrypted metadata (associated data). Full treatment in L06.
- **GMAC / authentication tag** — the Galois-field MAC component GCM computes alongside CTR encryption; a fixed-size (typically 128-bit) value appended to the ciphertext that decryption must verify before releasing any plaintext.
- **Bit-flipping attack** — tampering with ciphertext bits to produce a predictable, attacker-chosen change in the decrypted plaintext, possible against any mode (CBC, CTR) that lacks integrity protection.
- **Padding oracle** — a system that leaks (via error message, status code, or timing) whether decrypted CBC padding was valid, letting an attacker decrypt ciphertext without the key through repeated queries.
- **ECB penguin** — shorthand name for the classic demonstration image showing that ECB-encrypted bitmaps retain the visual structure of the plaintext.

## Going deeper

- NIST SP 800-38A (modes of operation: ECB, CBC, CFB, OFB, CTR) and SP 800-38D (GCM) — the normative specifications behind everything in this lesson.
- The original ECB penguin image and writeups (search "ECB penguin Tux") are worth having pinned as the go-to explainer when you need to justify a mode-rejection in code review to someone non-cryptographic.
- Filippo Valsorda's and Matthew Green's blog posts on nonce-reuse and AES-GCM misuse are the sharpest treatments of *why* GCM's nonce discipline is stricter than people expect, and are worth reading before you design any high-throughput GCM key-rotation scheme.
- `../tls/_index.md` — TLS's cipher suite negotiation is literally "which symmetric mode do both sides support," and TLS 1.3's removal of CBC cipher suites in favor of AEAD-only is a direct, standards-body-level endorsement of everything argued in this lesson.
- `../secrets-management/_index.md` — where the *key* behind all of this actually lives, how it's rotated, and how a mode choice interacts with envelope encryption (L11 in this guide covers the crossover).
- `../owasp-top-10/_index.md` — cryptographic failures (A02:2021) is the OWASP category this entire lesson maps to; worth cross-referencing for how mode misuse shows up in real audit findings.
- Next: **L04 — Asymmetric Crypto and Key Exchange** (`./L04-asymmetric-crypto-and-key-exchange.md`) covers how the *key* that AES uses in this lesson gets safely exchanged between two parties who've never met. Also see **L05 — MACs and HMAC** (`./L05-macs-and-hmac.md`) for the integrity primitive CBC and raw CTR are missing, and **L06 — Authenticated Encryption (AEAD)** (`./L06-authenticated-encryption-aead.md`) for the full formal treatment of what GCM is actually doing.
