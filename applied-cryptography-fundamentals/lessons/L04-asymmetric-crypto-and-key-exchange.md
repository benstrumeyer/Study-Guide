# L04 — Asymmetric Crypto and Key Exchange

## Intuition

Symmetric crypto (L03) has one unsolved problem baked into its name: both sides need the *same* secret key before they can talk securely. That's fine if you can walk the key over on a USB stick. It falls apart the moment two strangers need to establish a secure channel over the open internet — your browser and a server you've never touched before, in the time it takes a page to load.

Asymmetric (public-key) cryptography solves a narrower problem than people think it does. It does **not** replace symmetric encryption for bulk data — it's too slow, and it bloats ciphertext badly. What it actually solves is *rendezvous without a shared secret*: two parties who share nothing in advance can either (a) let anyone encrypt something only one specific party can read (RSA-style public-key encryption), or (b) jointly derive a shared secret over a channel an eavesdropper is fully watching, and the eavesdropper still can't compute it (Diffie-Hellman / ECDH).

Every TLS connection, every SSH session, every Signal message starts with one of these two tricks to bootstrap a symmetric key, then hands off to AES or ChaCha20 for the actual work. Asymmetric crypto is the introduction, not the marriage.

## What's actually happening

### Two different problems, two different tools

There are actually two distinct things people lump together as "asymmetric crypto," and conflating them is a common source of confusion:

1. **Public-key encryption (RSA)** — a genuine key *pair*. Whatever is encrypted with the public key can only be decrypted with the private key. One direction only. Think of the public key as a padlock you hand out to anyone, and the private key as the only key that opens it. Anyone can snap the padlock shut (encrypt); only you can open it (decrypt).

2. **Key agreement (Diffie-Hellman / ECDH)** — not encryption at all. Two parties each generate their own key pair, exchange the *public* halves, and each combines their own private key with the other party's public key to independently arrive at the *same* shared number. No ciphertext is transmitted — the secret is computed, not sent. This is the workhorse behind TLS, SSH, Signal, and WireGuard.

RSA-encrypt-the-session-key was the original TLS approach (TLS 1.0–1.2 supported it) and it's a legitimate use of public-key encryption. But it has a fatal property: if the server's private key is ever compromised — even years later — every session ever recorded and encrypted to that key can be decrypted retroactively. Diffie-Hellman variants don't have this problem when ephemeral keys are used, which is why modern TLS (1.3) *requires* (EC)DHE and dropped static RSA key exchange entirely.

### The math intuition for Diffie-Hellman (skip the group theory, keep the shape)

Classic DH works over modular exponentiation; ECC does the analogous thing over elliptic curve point multiplication. You don't need the number theory to reason about this at a staff level — you need the *asymmetry property* that makes it work:

- There's a public "mixing" operation that's cheap to compute in one direction and computationally infeasible to reverse.
- Alice picks a private number `a`, computes a public value `A = g^a mod p` (or `A = a·G` on a curve), and sends `A` to Bob.
- Bob does the same: private `b`, public `B = g^b mod p`, sends `B` to Alice.
- Alice computes `B^a mod p`. Bob computes `A^b mod p`. Both land on `g^(ab) mod p` — the same number — without either one ever transmitting `a`, `b`, or the final shared value.
- An eavesdropper who captured `A` and `B` faces the **discrete logarithm problem**: recovering `a` from `g^a mod p` (or the elliptic-curve analog, the **elliptic curve discrete logarithm problem**) is believed to be computationally infeasible for large enough parameters. That hardness assumption — not secrecy of any transmitted value — is the entire security foundation.

ECDH is the same protocol, replaced with elliptic curve point arithmetic (`curve25519` / `X25519`, `secp256r1` / `P-256`, `secp256k1`). The payoff: equivalent security to RSA at a fraction of the key size. A 256-bit ECC key is roughly as hard to break as a 3072-bit RSA key — smaller keys, faster math, smaller handshakes. This is why virtually every modern protocol (TLS 1.3, SSH, Signal, WireGuard, Noise) has standardized on ECDH/X25519 over classic DH or RSA key transport.

### Why ephemeral matters: forward secrecy

There are two flavors of DH/ECDH in practice:

| Variant | Key reuse | Forward secrecy | Where you see it |
|---|---|---|---|
| **Static DH** | Same key pair reused across sessions | No — compromise the long-term private key, decrypt every past session | Rare in modern practice |
| **Ephemeral DH/ECDH (DHE/ECDHE)** | Fresh key pair generated per session, discarded after | Yes — compromising today's key reveals nothing about yesterday's sessions | TLS 1.3 (mandatory), Signal (per-message ratchet), SSH |

Forward secrecy is the property that makes "harvest now, decrypt later" attacks against recorded traffic much harder: an attacker who records encrypted traffic today and later steals your server's long-term private key still can't decrypt yesterday's sessions, because the actual encryption key was derived from an ephemeral value that was never stored anywhere and no longer exists.

### Why hybrid: asymmetric to bootstrap, symmetric to bulk-encrypt

Never encrypt a large payload directly with RSA or run every message through fresh ECDH. Three concrete reasons:

- **Speed.** RSA-2048 decryption is on the order of 1,000x slower than AES. ECDH is faster than RSA but still orders of magnitude slower per byte than a stream cipher. Symmetric ciphers are built for throughput; asymmetric primitives are built for one-time key establishment.
- **Ciphertext expansion.** RSA encryption produces a ciphertext block the size of the RSA modulus (e.g., 256 bytes for RSA-2048) — you can't RSA-encrypt more than the modulus size minus padding overhead in one operation without a chaining scheme of your own invention, which is exactly the kind of roll-your-own mistake L10 warns against.
- **Wrong tool for the guarantee.** Asymmetric encryption buys you *key distribution without a shared secret*. It doesn't inherently buy you the streaming AEAD guarantees (nonce management, associated data, high-throughput authenticated encryption) that AES-GCM or ChaCha20-Poly1305 are purpose-built for. You want each primitive doing the job it's optimized for.

So the universal pattern — TLS, Signal, age (file encryption), SSH, WireGuard — is:

```
1. Asymmetric step (RSA-encrypt a key, or ECDH agree on a shared secret)
        -> produces raw shared key material
2. KDF step (HKDF, typically)
        -> derives one or more fixed-length symmetric keys from that raw material
3. Symmetric step (AES-GCM or ChaCha20-Poly1305)
        -> encrypts the actual bulk data using the derived key
```

This is exactly why L04 sits between L03 (symmetric ciphers) and L06 (AEAD) in this ladder — asymmetric crypto's entire job in a real system is to hand a key to step 3.

### RSA vs ECDH — when each shows up

| | RSA | ECDH / ECDHE |
|---|---|---|
| What it does | Public-key *encryption* (and signatures) | Key *agreement* — no data is encrypted |
| Key size for ~128-bit security | 3072 bits | 256 bits |
| Forward secrecy | No, unless paired with ephemeral DH separately | Yes, when keys are ephemeral (ECDHE) |
| Speed | Slow, especially decryption | Fast key generation and agreement |
| Still used for | TLS certificate *signatures*, JWT signing (RS256), legacy systems | TLS 1.3 key exchange, SSH, Signal, WireGuard |
| Quantum exposure | Broken by Shor's algorithm on a sufficiently large quantum computer | Also broken by Shor's algorithm — ECC is not "quantum safe" |

A subtlety worth flagging explicitly because it trips people up: RSA today mostly shows up for **signatures** (proving a certificate or a JWT came from who it claims — see L09), while **key exchange** in modern protocols is almost universally ECDH. Seeing "RSA" in a TLS 1.3 cipher suite name generally means RSA is authenticating the server's identity via its certificate, not doing the key exchange.

## The workflow

Walking through what actually happens when your laptop opens a TLS 1.3 connection (the canonical hybrid handshake):

1. **Client generates an ephemeral ECDH key pair** (e.g., on curve X25519) and sends the public half to the server as part of `ClientHello`.
2. **Server generates its own ephemeral ECDH key pair**, sends its public half back, along with its certificate (containing the server's long-term RSA or ECDSA *signing* key, used to prove identity — not for the key exchange itself).
3. **Client verifies the certificate chain** (L09 territory) — this is what proves the public key you just agreed on actually belongs to the server you meant to talk to, not an attacker doing a man-in-the-middle swap.
4. **Both sides independently compute the ECDH shared secret** using their own private key and the other party's public key. This never crosses the wire.
5. **Both sides run the shared secret through HKDF** (a KDF — see L08) along with handshake transcript data, deriving separate symmetric keys for client→server and server→client traffic.
6. **Both sides discard the ephemeral private keys.** This is the step that buys forward secrecy — there is nothing left to steal that would reveal this session's key.
7. **All subsequent traffic is encrypted with AES-GCM or ChaCha20-Poly1305** using the derived keys — asymmetric crypto's job is already done after step 6.

Signal's "Double Ratchet" does the same shape repeatedly and incrementally: every message (roughly) triggers a fresh ECDH exchange, so compromising one message's key doesn't expose the next message either — forward secrecy *and* "future secrecy" (post-compromise security) at message granularity, not just session granularity.

## Produce the artifact

**Sequence diagram: hybrid encryption handshake (ECDH agreement → derived symmetric key → AES-GCM payload)**

```
   Client                                              Server
     |                                                    |
     | 1. Generate ephemeral ECDH keypair (a, A=a*G)       |  1. Generate ephemeral ECDH
     |                                                    |     keypair (b, B=b*G)
     |------------------- ClientHello + A ---------------->|
     |                                                    |
     |<---------- ServerHello + B + Certificate ------------|
     |                                                    |
     | 2. Verify cert chain (L09): does the signing key    |
     |    in this cert actually belong to the intended     |
     |    server? (trust anchor -> intermediate -> leaf)   |
     |                                                    |
     | 3. Compute shared secret:   S = a*B                | 3. Compute shared secret:   S = b*A
     |    (== a*b*G == b*a*G, same value both sides)       |    (never transmitted)
     |                                                    |
     | 4. HKDF(S, transcript_hash)                         | 4. HKDF(S, transcript_hash)
     |    -> derive K_client_to_server                    |    -> derive K_client_to_server
     |    -> derive K_server_to_client                    |    -> derive K_server_to_client
     |                                                    |
     | 5. Discard a (ephemeral private key)                | 5. Discard b (ephemeral private key)
     |    ---> forward secrecy locked in <---              |    ---> forward secrecy locked in <---
     |                                                    |
     |=========== AEAD-encrypted application data =========|
     | AES-GCM(K_client_to_server, nonce_1, plaintext,     |
     |         associated_data) ------------------------->|
     |                                                    |
     |<---------- AES-GCM(K_server_to_client, nonce_1,     |
     |            plaintext, associated_data) -------------|
     |                                                    |
     |  Asymmetric crypto's job ends at step 5.            |
     |  Everything after the ==== line is L06 territory.   |
```

If you're producing this as an actual diagram (Mermaid), the shape is:

```mermaid
sequenceDiagram
    participant C as Client
    participant S as Server
    C->>C: generate ephemeral (a, A)
    S->>S: generate ephemeral (b, B)
    C->>S: ClientHello + A
    S->>C: ServerHello + B + Certificate
    C->>C: verify cert chain (L09)
    C->>C: shared secret = a*B
    S->>S: shared secret = b*A
    Note over C,S: both sides now hold the same secret,<br/>never transmitted
    C->>C: HKDF(secret) -> K_c2s, K_s2c
    S->>S: HKDF(secret) -> K_c2s, K_s2c
    C->>C: discard a (forward secrecy)
    S->>S: discard b (forward secrecy)
    C->>S: AES-GCM(K_c2s, nonce, data, AAD)
    S->>C: AES-GCM(K_s2c, nonce, data, AAD)
```

The point of the artifact: it should make visually obvious that (1) the shared secret is *computed independently on both sides*, never sent as ciphertext, (2) a KDF sits between the raw ECDH output and any key actually used to encrypt, and (3) the asymmetric machinery disappears entirely once the AEAD phase starts.

## Pitfalls

- **Using the raw ECDH output directly as an AES key.** The raw shared secret is not uniformly random and isn't the right length — it must go through a KDF (HKDF) before use as a symmetric key. Skipping this step is a subtle but real weakness.
- **RSA-encrypting bulk data directly** because "asymmetric sounds more secure." This is slow, size-limited by the modulus, and throws away the whole point of hybrid design. If you find yourself chunking a large payload into RSA-block-sized pieces, stop — that's a sign you should be generating a random AES key, encrypting the payload with it, and RSA-encrypting only the AES key.
- **Static (non-ephemeral) DH/RSA key exchange** in anything long-lived. No forward secrecy means one future key compromise unlocks the entire archive of past traffic. This is precisely why TLS 1.3 removed static RSA key exchange from the protocol entirely rather than leaving it as a discouraged option.
- **Reusing an "ephemeral" key pair across sessions.** If you generate one ECDH key pair and reuse it for every connection to save CPU, you've silently turned ECDHE back into static DH and thrown away forward secrecy while the cipher suite name still says "ephemeral."
- **Small or non-standard curve/group parameters.** Rolling a custom DH group or using deprecated curves (or the notorious case of reusing predictable/weak primes) has led to real breaks (Logjam attacked common weak 512-bit DH groups; hence the push toward vetted curves like X25519/P-256 and RFC-standardized groups). Always use library-provided, vetted curve parameters — never hand-roll a group.
- **Confusing key agreement with authentication.** ECDH alone proves nothing about *who* you just agreed a secret with — a man-in-the-middle can run ECDH with both sides separately and relay. Authentication (the certificate signature check in step 3 above, or in SSH, the known_hosts fingerprint) is a *separate* mechanism layered on top — see L09. "We did ECDH" is not "we know who we're talking to."
- **Encrypting with someone else's public key without verifying it's really theirs.** RSA/ECC public-key encryption is only as trustworthy as the binding between the key and the identity — the classic PGP failure mode of encrypting to a key you pulled off a keyserver without checking a fingerprint out-of-band.
- **Nonce/IV mistakes on the AEAD phase downstream.** Getting the asymmetric handshake perfectly right and then reusing a nonce on the AES-GCM traffic that follows destroys everything upstream bought you. See L07 — this is the single most common way a well-designed hybrid scheme is undone in practice.

## Terms used

- **Public/private key pair** — mathematically linked pair of values; operations with one can only be reversed with the other. Public key is shareable; private key never leaves its owner.
- **Diffie-Hellman (DH)** — key agreement protocol over modular exponentiation in a finite field; lets two parties compute a shared secret without transmitting it.
- **ECDH (Elliptic Curve Diffie-Hellman)** — the same agreement protocol run over elliptic curve point arithmetic instead of modular exponentiation; smaller keys, faster, same security shape.
- **Discrete logarithm problem** — the hardness assumption underlying DH: given `g` and `g^a mod p`, recovering `a` is computationally infeasible for well-chosen parameters. ECDH relies on the analogous elliptic curve discrete logarithm problem.
- **Ephemeral key** — a key pair generated fresh for one session/exchange and discarded afterward; the mechanism behind forward secrecy. Denoted by the trailing "E" in DHE / ECDHE.
- **Forward secrecy (a.k.a. perfect forward secrecy, PFS)** — property that compromise of a long-term key doesn't expose past session keys, because those session keys were derived from ephemeral values that no longer exist anywhere.
- **X25519 / P-256 / secp256k1** — specific, widely vetted elliptic curves used for ECDH (X25519, P-256) and signatures (P-256, secp256k1 in Bitcoin). Not interchangeable between use cases without checking the spec.
- **Key Derivation Function (KDF), specifically HKDF** — used here to turn raw, non-uniform ECDH output into properly formatted, independent symmetric keys. Full treatment in L08.
- **Hybrid encryption** — the general pattern of using asymmetric crypto only to establish or wrap a key, then switching to symmetric crypto (typically AEAD, L06) for the actual data.
- **RSA key transport** (legacy) — the older TLS approach of RSA-encrypting a randomly generated session key directly, rather than deriving one via DH. Lacks forward secrecy; removed in TLS 1.3.
- **Man-in-the-middle (MITM)** — an attacker positioned between two parties who can run separate key agreements with each side, relaying and potentially altering traffic, undetectable by key agreement alone without authentication.
- **Shor's algorithm** — the quantum algorithm that would efficiently solve both integer factorization (breaking RSA) and discrete logarithm problems (breaking DH/ECDH) given a sufficiently large fault-tolerant quantum computer; motivates ongoing post-quantum cryptography standardization (outside this lesson's scope, but worth knowing the term).

## Going deeper

- Diffie-Hellman's original 1976 paper ("New Directions in Cryptography") is short and surprisingly readable — worth skimming for the historical framing of the problem it solved.
- **RFC 7748** specifies Curve25519/X25519 — the curve most modern protocols (TLS 1.3, Signal, WireGuard, SSH) default to, and a good example of a curve chosen specifically to avoid the implementation pitfalls (invalid curve attacks, timing side-channels) that plagued earlier NIST curves.
- **The Logjam attack** (2015) is the canonical case study for why "ephemeral" isn't automatically safe — it exploited widespread reuse of small, common DH groups. Reading the attack writeup is a fast way to internalize why parameter choice matters as much as the protocol shape.
- Signal's **Double Ratchet Algorithm** specification is the best real-world extension of this lesson's ideas — it shows what happens when you run ECDH repeatedly, per-message, instead of once per session, and the additional guarantee (post-compromise security) that buys you.
- For the next rung in this ladder, see `./L05-macs-and-hmac.md` (integrity/authenticity without any key-exchange problem — a useful contrast to everything in this lesson) and `./L06-authenticated-encryption-aead.md` (exactly what the derived symmetric key gets used for). For the identity/trust question this lesson deliberately deferred, see `./L09-digital-signatures-and-pki.md`.
- Broader system context: `../tls/_index.md` for how this handshake fits into the full TLS stack, and `../secrets-management/_index.md` for how the long-term private keys in this lesson (server certificates, SSH host keys) get stored, rotated, and protected at rest.
