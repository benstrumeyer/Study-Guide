# Cryptographic Hashing and Passwords

> A crypto hash is a one-way street with no U-turns: trivial to drive down, computationally hopeless to drive back up — and for passwords you deliberately pour speed bumps across the road.

**Tier:** 5/10 - The Unforgeable | **Lesson handle:** `L05-cryptographic-hashing-and-passwords`

## Intuition

Every hash you've built so far had one job: spread keys evenly so a table stays fast. Speed was the whole point — the faster you can compute `hash(key)`, the faster your dictionary. xxHash is celebrated precisely because it churns through gigabytes per second per core. Nobody cared whether an attacker could *reverse* the hash, because there was no attacker. The keys were your own program's data.

Cryptographic hashing throws that world away and adds an adversary. Now the question isn't "does this spread evenly?" — a crypto hash does that too, but almost incidentally — the question is: *can someone with the output figure out the input, or manufacture a second input that produces the same output?* A non-cryptographic hash makes no promise there. Given an xxHash digest, a motivated attacker can find an input that produces it in about the time it takes to read this sentence, because xxHash was never designed to stop them. A cryptographic hash promises that the same task would take longer than the age of the universe on all the hardware humanity owns.

That promise is the entire product. When you download a Linux ISO and check its SHA-256 against the one on the website, you're trusting that nobody could have altered the file *and* kept the digest identical. When git names a commit by its hash, it's trusting that nobody can forge a different history under the same name. When a certificate authority signs a certificate, it signs a *hash* of the certificate, trusting that no attacker can produce a malicious certificate with the same hash. Break the hash and every one of those systems quietly fails.

Then there's the password twist, which inverts everything. For integrity checking you want the hash *fast* — you're hashing a whole ISO and want the answer now. For passwords you want the hash **deliberately, painfully slow**, because the attacker's move after a database breach is to guess billions of candidate passwords and hash each one looking for a match. A fast hash is a gift to that attacker. The right password hash is engineered to be slow and memory-hungry on purpose, so that "guess a billion passwords" becomes "buy a data center and wait." This is the one place in all of computing where making your code slower is the correct, expert move — and getting it wrong is one of the most common serious security bugs in production software.

## What's actually happening

### The three resistances

"Cryptographic" is not a vibe; it's three specific, testable properties. Name a hash function H that maps arbitrary input to a fixed-size digest. H is cryptographically strong if it resists all three of these attacks:

**Preimage resistance (one-wayness).** Given a digest `d`, it's computationally infeasible to find *any* input `m` such that `H(m) = d`. This is the "one-way street" property. You can go input → digest instantly; you cannot go digest → input. This is what protects a stored hash: even holding the digest, an attacker can't invert it back to the original message.

**Second-preimage resistance.** Given a *specific* input `m1`, it's infeasible to find a *different* input `m2` (with `m2 ≠ m1`) such that `H(m1) = H(m2)`. The attacker is handed one message and challenged to find a second one that collides with it. This is what protects a signed document: an attacker can't take your signed contract and craft a *different* contract with the same hash, which would let them transplant your signature onto it.

**Collision resistance.** It's infeasible to find *any* two distinct inputs `m1` and `m2` with `H(m1) = H(m2)`. Here the attacker gets to choose *both* messages — a much easier job, and therefore a much stronger property to demand. Collision resistance implies second-preimage resistance but not the reverse.

```mermaid
flowchart TD
    A["Given a digest d,<br/>find any m with H(m)=d"] --> A2[Preimage resistance]
    B["Given m1,<br/>find m2 ≠ m1 with H(m2)=H(m1)"] --> B2[Second-preimage resistance]
    C["Find ANY m1 ≠ m2<br/>with H(m1)=H(m2)"] --> C2[Collision resistance]
    A2 -.->|hardest to break| D[Strong crypto hash]
    B2 -.-> D
    C2 -.->|easiest to break| D
```

**The three resistances rank by how much freedom the attacker has: fixed digest (hardest to break), fixed first message, or free choice of both (easiest).**

The ranking matters because the easiest attack — finding *any* collision — is the one the birthday paradox accelerates, and it's the property that falls first when a hash function starts to crack.

### The birthday paradox halves your security

Here is the counterintuitive fact that governs every collision estimate. In a room of just 23 people, there's better than even odds that two share a birthday. Not that someone shares *your* birthday — that needs about 253 people — but that *some* pair among them matches. The number is shockingly small because you're not checking against one fixed date; you're checking every pair against every other pair, and the number of pairs grows quadratically.

The same math attacks collision resistance. A hash with an `n`-bit output has `2^n` possible digests. To find a *preimage* — a match against one specific target — an attacker expects to try on the order of `2^n` inputs. But to find *any collision*, they only need to try on the order of `2^(n/2)` inputs before the accumulating pairs make a match likely. The square root of the search space. That exponent halving is why a 256-bit hash gives you roughly 128 bits of *collision* security, not 256. When you hear "SHA-256 gives 128-bit collision resistance," this is why. The birthday bound is not a weakness in the hash — it's a hard ceiling set by the output size, and it's why modern hashes use outputs of 256 bits and up: you want the *halved* number to still be astronomically large.

> **Common misconception:** "SHA-256 has 256 bits of security." For *preimage* resistance, roughly yes. For *collision* resistance, no — it's about 128 bits, because of the birthday bound. Whenever someone quotes a hash's security level, the first question is *against which attack?* The two numbers differ by a factor-of-two exponent, which is the difference between "secure forever" and "broken."

### Why MD5 and SHA-1 are cautionary tales

MD5 produces a 128-bit digest, so its birthday bound is a mere `2^64` — and `2^64` operations moved from "unthinkable" to "a weekend on a workstation" as hardware improved. But MD5 didn't just erode to its birthday bound; cryptographers found *structural* weaknesses that produce collisions far faster than the birthday attack, to the point where MD5 collisions can now be generated essentially instantly. SHA-1 (160-bit) followed the same arc: theoretical weaknesses, then a publicly demonstrated collision of two distinct PDF files with the same SHA-1 digest. The lesson isn't "128 or 160 bits was too few" alone — it's that cryptographic hashes have a *lifecycle*. They are believed strong, they show cracks, and eventually they fall, and a system that hard-codes one hash forever inherits that decay. (Rung 10 covers how to migrate a live system off a dying hash.) The working rule today: reach for the **SHA-2 family** (SHA-256, SHA-512) or **SHA-3** for general-purpose cryptographic hashing, and treat MD5 and SHA-1 as *non-cryptographic* checksums at best — fine for catching accidental corruption, useless against an adversary.

### Checksums and integrity

The plainest use of a crypto hash is integrity: proving a blob of bytes hasn't changed. Publish `H(file)` alongside the file. Anyone can recompute the hash of what they downloaded and compare. If a single bit flipped — corruption in transit, or deliberate tampering — avalanche (from rung 2) guarantees the recomputed digest looks completely different, and the mismatch is obvious.

But note the trust boundary carefully. A bare published hash only protects against *accidental* corruption unless the hash itself arrives over a trusted channel. If an attacker can alter the file, they can usually alter the hash listed next to it too. Integrity against a real adversary needs the hash to be *authenticated* — either delivered over a channel the attacker can't touch, or combined with a secret. That's what HMAC provides.

### HMAC in one paragraph

A raw hash proves *what* the data is, not *who* sent it — anyone can compute `H(message)`. **HMAC** (Hash-based Message Authentication Code) folds a **secret key** into the hashing so that only someone holding the key can produce or verify the tag. You compute `HMAC(key, message)` and send it alongside the message; the receiver, who also holds the key, recomputes it and checks for a match. An attacker who tampers with the message can't produce a matching tag because they don't have the key. Crucially, HMAC is a specific *construction* — it hashes the key and message together in a particular nested pattern (roughly, hash the key-mixed message, then hash that result with the key again) rather than the naive `H(key + message)`, precisely because that naive concatenation is vulnerable to length-extension attacks against SHA-2-style hashes. The takeaway: for keyed integrity, use the vetted HMAC construction, never a hand-rolled `hash(secret + data)`.

### Passwords: the deliberate speed bump

Now the inversion. A password store faces a specific threat: **the database gets breached.** Assume it *will* — the whole design goal of password hashing is to make a stolen password database as useless as possible to the thief. Walk through why the obvious approaches fail.

**Storing plaintext passwords** is catastrophic: the breach hands the attacker every password directly, and since people reuse passwords, it hands them accounts on other sites too.

**Storing `SHA-256(password)`** feels safer — it's one-way, right? But it fails for two reasons. First, it's *fast*: SHA-256 is engineered for speed, so an attacker with the stolen digests can compute billions of guesses per second on a GPU, running through dictionaries and common passwords. Preimage resistance says they can't *invert* the hash algebraically, but they don't need to — they just *guess and hash* until a digest matches. Second, without a salt, identical passwords produce identical hashes, so an attacker can precompute a giant table of `hash → password` once (a **rainbow table**) and then crack any number of databases by lookup, and can instantly see which users share a password.

Two fixes, applied together, define password hashing done right:

**Salt** — a unique random value generated per password and stored alongside the hash. You hash `salt + password` instead of `password`. Now identical passwords produce *different* stored hashes (because the salts differ), which destroys rainbow tables outright — a precomputed table is useless because it didn't include your specific random salt — and hides the fact that two users chose the same password. The salt is not a secret; it can sit in plaintext in the database. Its only job is to be *unique*, forcing the attacker to crack every password individually instead of all at once.

**Deliberate slowness (work factor)** — use a hash function specifically *designed* to be slow, with a tunable cost parameter. Where SHA-256 is a sprint, a password hash is engineered to take a meaningful fraction of a second per evaluation. That's invisible to a legitimate login (one hash, once) but devastating to an attacker who needs billions of them. And because the cost is a *tunable parameter*, you can dial it upward every few years as hardware gets faster, keeping the per-guess cost roughly constant against Moore's law.

The purpose-built password hashing functions:

- **bcrypt** — based on the Blowfish cipher, with a cost factor that sets how many rounds of internal key setup to run. Battle-tested, widely available, decades in production. Its main limitation is that it isn't strongly *memory-hard*.
- **scrypt** — deliberately **memory-hard**: it forces the hasher to use a large, tunable amount of memory, not just CPU time. This matters because attackers use GPUs and custom ASIC hardware that pack thousands of cheap compute cores but have limited fast memory. A memory-hard function denies them their advantage — you can't parallelize your way out if each guess needs a big chunk of RAM.
- **Argon2** — winner of the Password Hashing Competition and the modern default recommendation. It's memory-hard like scrypt, with separately tunable **memory**, **time (iterations)**, and **parallelism** parameters, letting you tune the cost precisely to your hardware. The **Argon2id** variant is the general-purpose choice, blending defenses against both GPU cracking and side-channel attacks.

```mermaid
flowchart TD
    A[user submits password] --> B{stored how?}
    B -->|plaintext| C["breach = total loss"]
    B -->|"SHA-256(pw)"| D["fast + no salt<br/>GPU + rainbow tables crack it"]
    B -->|"SHA-256(salt+pw)"| E["salted but still FAST<br/>GPU brute-force still wins"]
    B -->|"bcrypt / scrypt / Argon2id<br/>(salted + slow + memory-hard)"| F["breach = attacker must<br/>crack each password<br/>slowly, one at a time"]
    F -.->|correct| G[✓ done right]
```

**Every rung of this ladder except the last one is wrong: passwords need a salt AND deliberate slowness AND ideally memory-hardness — all three, not one.**

The deep dive on full authentication flows — session tokens, password reset, credential stuffing, multi-factor — lives in the web-auth guide. This rung's scope is the *hashing* choice at the center of it: never a plain fast hash, always a salted, slow, memory-hard, purpose-built function.

## The workflow (copy this)

When a hash touches a security boundary, run this checklist before writing code:

1. **Name the adversary.** Who controls the input, and what do they gain by breaking the hash? If there's no adversary (internal dictionary keys), you don't need a crypto hash at all — use the fast one from rung 2 and move on.
2. **Classify the job.** Integrity/fingerprinting, keyed authentication, or password storage? These need three *different* tools, and mixing them up is the core mistake.
3. **For integrity** → SHA-256 (or SHA-3). Publish or transmit the digest over a channel the attacker can't tamper with; if you can't guarantee that channel, you need authentication, not a bare hash.
4. **For keyed authentication** → HMAC with SHA-256 and a secret key. Never hand-roll `hash(secret + message)`.
5. **For passwords** → Argon2id (first choice) or bcrypt (solid, widely available). Never a raw SHA/MD5, salted or not. Use the library's built-in salt generation; don't invent your own scheme.
6. **Pick parameters, then verify them on your hardware.** For Argon2, set memory/time/parallelism; for bcrypt, set the cost factor. Measure actual wall-clock time per hash on your production-class hardware and tune until a single hash costs a noticeable fraction of a second — slow enough to hurt an attacker, fast enough that logins feel instant.
7. **Plan the upgrade path.** Store the algorithm and parameters *alongside* each hash (the standard bcrypt/Argon2 encoded string does this for you), so you can raise the cost factor or migrate algorithms later without a flag day.

## Produce the artifact

Write a one-page "hash decision record" for one real place your system (or a system you know) hashes something. Fill in exactly these fields:

- **Location:** where in the code/system the hash is computed.
- **Adversary:** who controls the input and what they win by breaking it (or "none — internal data").
- **Job:** integrity / keyed-auth / password / table-placement.
- **Function chosen:** the specific algorithm.
- **Why not the alternatives:** one sentence rejecting each wrong tool (e.g., "not SHA-256 because it's fast and this is a password").
- **Parameters and measured cost:** for a password hash, the cost setting and the measured milliseconds per hash on your hardware.
- **Upgrade plan:** how you'd raise the cost or change algorithm in two years.

If you can fill every field without hand-waving, you understand this rung. The field that people fumble is "why not the alternatives" — being able to say precisely *why* salted SHA-256 is still wrong for a password is the whole lesson.

## Pitfalls

- **Using a fast hash for passwords.** `SHA-256(password)`, even salted, is a serious vulnerability, not a design. Fast is exactly wrong here. Reach for bcrypt/scrypt/Argon2id.
- **Omitting the salt, or reusing one salt globally.** A single shared salt still lets an attacker crack all identical passwords together and precompute against that one salt. Salts must be unique *per password*, and randomly generated.
- **Treating the salt as a secret.** It isn't one — it lives in plaintext next to the hash. Its job is uniqueness, not secrecy. (The *secret* you might add on top is a separate concept, sometimes called a pepper, held outside the database.)
- **Hand-rolling keyed integrity as `hash(secret + message)`.** Vulnerable to length-extension against SHA-2-family hashes. Use the standard HMAC construction.
- **Quoting one security number for a hash.** "256-bit secure" conflates preimage (~256-bit) with collision (~128-bit) resistance. Always ask *against which attack.*
- **Still using MD5 or SHA-1 for anything adversarial.** Both have practical collisions. Acceptable only as non-adversarial checksums against accidental corruption.
- **Trusting a published hash over an untrusted channel.** If the attacker can change the file, they can usually change the hash beside it. Integrity against an adversary needs an authenticated channel or a key.
- **Hard-coding a hash with no upgrade path.** Hashes have a lifecycle; a system that can't change its hash inherits that hash's eventual death.

## Terms used

- **Digest / hash value** — the fixed-size output of a hash function.
- **Preimage resistance** — infeasible to find any input producing a given digest (one-wayness).
- **Second-preimage resistance** — given one input, infeasible to find a different input with the same digest.
- **Collision resistance** — infeasible to find any two distinct inputs with the same digest.
- **Birthday bound** — the ~`2^(n/2)` effort to find a collision in an `n`-bit hash, half the exponent of a preimage search.
- **Salt** — a unique, non-secret, random per-password value hashed together with the password to defeat rainbow tables and hide reuse.
- **Rainbow table** — a precomputed `hash → input` lookup table that salting renders useless.
- **Work factor / cost parameter** — a tunable knob making a password hash deliberately slow, raisable over time.
- **Memory-hard** — a function that requires a large amount of memory per evaluation, denying GPU/ASIC attackers their parallelism advantage.
- **HMAC** — a keyed hash construction proving both integrity and authenticity of a message.
- **Pepper** — an optional site-wide secret, stored outside the database, added on top of per-password salting.

## Going deeper

- The SHA-2 and SHA-3 families are the current general-purpose cryptographic hashes; SHA-3 uses a different internal design (a sponge construction) than SHA-2, giving the ecosystem a structurally independent backup should SHA-2 ever weaken.
- Argon2 came out of the Password Hashing Competition, a public multi-year effort to settle on a modern password hash the way SHA-3 was chosen by open competition — a good model for how the field vets cryptographic primitives rather than trusting any single designer.
- The general theme connecting this rung to rung 9 (Merkle trees): once a hash is *unforgeable*, you can use it as the true *name* of data — and building structures out of those names gives you tamper-evident histories, content-addressed storage, and efficient proofs. Cryptographic strength is the foundation that makes all of that trustworthy.
- Web-auth guide: the full authentication lifecycle (sessions, reset flows, MFA, credential stuffing) that surrounds the password-hashing choice covered here.

## Check yourself

1. Why does a 256-bit hash provide only about 128 bits of *collision* resistance, and why doesn't that same halving apply to preimage resistance?
2. A colleague stores `SHA-256(salt + password)` with a unique random salt per user. The salt fixes one problem but leaves a serious one. What's the remaining vulnerability, and what should they use instead?
3. What is a salt's actual job, and why is it fine to store it in plaintext right next to the hash?
4. Why is HMAC preferred over simply computing `hash(secret_key + message)` for authenticating a message?
5. You need to verify a downloaded file wasn't tampered with by an active attacker. Why is publishing `SHA-256(file)` next to the download link, by itself, insufficient?

<details><summary>Answers</summary>

1. The **birthday paradox**: finding *any* collision means checking all pairs of computed digests against each other, so a match becomes likely after only ~`2^(n/2)` inputs — the square root of the space. Preimage attacks must match one *fixed* target digest, with no pairwise acceleration, so they still take ~`2^n`. Hence 256-bit → ~128-bit collision but ~256-bit preimage security.
2. SHA-256 is **fast**, so even with unique salts an attacker with the stolen hashes can brute-force billions of guesses per second on a GPU. Salt defeats rainbow tables and hides reuse but does nothing about speed. Use a purpose-built slow, memory-hard function: **Argon2id** (or bcrypt/scrypt).
3. A salt's job is to be **unique per password** so identical passwords hash differently — this destroys precomputed rainbow tables and forces the attacker to crack each password individually, and it hides which users share a password. It needs uniqueness, not secrecy, so plaintext storage next to the hash is fine.
4. Naive `hash(secret + message)` on SHA-2-family hashes is vulnerable to **length-extension attacks**, where an attacker can append data and compute a valid tag for the extended message without knowing the key. HMAC's specific nested construction is designed to resist this.
5. Because if the attacker can tamper with the file, they can usually also alter the **published hash** sitting beside it. A bare hash only catches *accidental* corruption unless it arrives over a channel the attacker can't touch; integrity against an active adversary needs an **authenticated** hash (HMAC with a shared key, or a signature over the digest).

</details>

## TL;DR

- A cryptographic hash adds an **adversary**: it must resist **preimage** (invert a digest), **second-preimage** (match a given input), and **collision** (match any two inputs) attacks — properties a fast hash like xxHash never promises.
- The **birthday bound** halves collision security: an `n`-bit hash gives ~`n/2`-bit collision resistance, which is why modern hashes are 256+ bits and why MD5/SHA-1 fell.
- Use **SHA-256/SHA-3** for integrity, **HMAC** (never `hash(secret+msg)`) for keyed authentication.
- **Passwords invert the speed goal**: you want the hash *slow*. `SHA-256(password)` — even salted — is a vulnerability because it's fast enough to brute-force.
- Password hashing done right = **unique random salt** + **deliberate slowness** + **memory-hardness**, via **Argon2id** (first choice) or bcrypt/scrypt.
- A **salt** defeats rainbow tables and hides reuse; it needs uniqueness, not secrecy, and lives in plaintext next to the hash.
- Always ask *against which attack* when someone quotes a hash's security level, and always leave an **upgrade path** — hashes have a lifecycle and eventually die.
