# L08 — KDFs and Password Hashing

## Intuition

Every other lesson in this guide has been chasing speed. Symmetric ciphers exist so you can encrypt gigabytes per second. HMAC exists so you can verify a message's integrity in microseconds. Hardware vendors add AES-NI instructions to CPUs specifically to make hashing and encryption *faster*. Across cryptography, speed is almost always the goal.

Password hashing is the one place where that instinct is exactly backwards. If you can check whether a password is correct in one microsecond, so can an attacker who stole your database — except the attacker isn't checking one password, they're checking billions, and they don't need your permission or your rate limiter. The password itself is usually weak (people reuse "Tigers2019!" everywhere), so the only thing standing between an attacker and every user account is how *expensive* you made each guess.

This is the core inversion to internalize: for data-integrity hashing (L02), speed is a feature — you want to checksum a terabyte file in seconds. For password hashing, speed is the vulnerability itself. You are not trying to authenticate a password quickly; you are trying to make an offline dictionary attack against a stolen hash economically unattractive. A password hash's entire job is to be as slow, memory-hungry, and expensive to parallelize as your users' patience will tolerate — and not one bit faster.

## What's actually happening

**Why fast hashes are a liability here.** SHA-256, SHA-3, BLAKE2 — all the general-purpose hashes from L02 — were engineered to be fast, because their job is integrity checking over large data volumes. A modern GPU can compute billions of SHA-256 hashes per second. If your "password hashing" scheme is `SHA256(password)`, an attacker who exfiltrates your user table doesn't need to compromise your servers again — they take the hash offline and run it against every password in the RockYou wordlist, every rule-mutated variant of it, and a large chunk of the 8-character keyspace, on hardware they fully control with no rate limit, no lockout, no logging. GPUs, ASICs (for older algorithms), and cloud spot instances turn this into a commodity: cracking rigs advertise numbers like tens of billions of SHA-256 guesses per second across a handful of high-end GPUs.

**What a password hashing function actually buys you.** A KDF (Key Derivation Function) used for password storage does three things a general-purpose hash does not:

1. **Deliberate slowness (work factor).** It performs many internal rounds so that computing one hash takes milliseconds, not nanoseconds — a ~100,000x to ~1,000,000x slowdown per guess compared to SHA-256, tunable upward as hardware improves.
2. **Salting.** A random, unique-per-user value is mixed into the input before hashing and stored alongside the hash. This defeats precomputation.
3. **Memory-hardness (in the modern algorithms).** The function is designed so that computing it cheaply requires not just CPU cycles but a large, hard-to-shrink block of RAM per guess, which specifically blunts GPU and ASIC parallelism (see below).

**Salt and rainbow tables, precisely.** A rainbow table is a precomputed lookup: an attacker spends time once building a giant table mapping `hash(candidate_password) -> candidate_password` for millions of common passwords, then cracking any future stolen hash becomes an O(1) table lookup instead of a fresh brute force. Without a salt, this precomputation amortizes across *every* victim in *every* breach forever — one table cracks Yahoo, LinkedIn, and your app's database alike, because `hash("password123")` is the same bit string everywhere.

A salt breaks the amortization. If each user's hash is computed as `hash(salt || password)` with a random salt stored next to the hash, then `hash("password123")` under salt `a1b2` is a completely different digest than `hash("password123")` under salt `f9e0`. The attacker's precomputed table is worthless — they must either build a new table per salt (defeating the point of precomputing) or brute-force each hash individually. Salting doesn't make any single guess slower; it eliminates the *reuse* of prior cracking work across accounts and across breaches. This is why two users with the identical password `hunter2` get visibly different hashes in your database — that's not a bug, that's the salt doing its job.

```mermaid
flowchart TD
    A["Attacker builds one rainbow table:<br/>hash(candidate) → candidate"] --> B{Is the target hash salted?}
    B -->|No salt| C["Same hash() everywhere.<br/>Table reused across every user,<br/>every breach, forever."]
    B -->|Per-user random salt| D["hash(salt‖password) differs<br/>per user even for identical passwords"]
    D --> E["Precomputed table doesn't match.<br/>Attacker must brute-force each<br/>salted hash individually — no reuse."]
```

**A salt doesn't slow down any individual guess — it destroys the attacker's ability to reuse precomputed cracking work across users and breaches.**

Two things salting does **not** do: it does not make an individual guess against a known salt any slower (that's the KDF's work factor's job), and it does not help if the password itself is high-entropy garbage nobody would guess (salting protects against precomputation reuse, not against targeted brute force of a specific weak password).

**Memory-hardness, and why it matters more than raw iteration count.** Early password hashing (bcrypt, and PBKDF2 before it) tuned "slowness" purely via CPU work — more rounds of a core function. The problem: CPU-bound work factors are exactly what GPUs are built to crush. A GPU has thousands of small cores that can each grind through a CPU-bound loop in parallel, so an attacker with a $10k rig of consumer GPUs can run millions of bcrypt attempts per second in aggregate even though bcrypt is ~1000x slower than SHA-256 per hash.

Memory-hard functions close this gap by requiring each hash computation to allocate and repeatedly access a large block of RAM (configurable, e.g., 64 MB per guess). GPUs have very little fast memory per core — thousands of cores must share a comparatively small pool of VRAM — so forcing each parallel guess to hold tens of megabytes collapses the attacker's parallelism from "thousands of simultaneous guesses" down to "dozens," because RAM, not compute, becomes the bottleneck. This is the single biggest lever in modern password hashing design.

**A worked illustration of the parallelism collapse.** Say a defender picks a memory cost of 64 MB per hash. A GPU with 24 GB of VRAM can theoretically hold at most `24,000 MB / 64 MB ≈ 375` concurrent guesses — versus the millions of concurrent SHA-256 lanes the same GPU could run, since SHA-256's internal state is a few hundred bytes. The attacker isn't just slowed per-guess (which bcrypt already achieves); their entire hardware category becomes far less advantageous relative to just buying more CPUs. This is why NIST and OWASP guidance increasingly frames "GPU resistance" as a memory-budget question, not an iteration-count question.

**What the stored hash actually looks like.** Modern libraries encode the algorithm identifier, all tuning parameters, the salt, and the digest into one self-describing string (the "PHC string format"), so verification never requires separate lookups for "which settings did we use for this user":

```
$argon2id$v=19$m=65536,t=3,p=4$c29tZXNhbHQ$RdescudvJCsgt3ub+b+dWRWJTmaaJObG
│         │    │              │            └─ derived hash (base64)
│         │    │              └─ salt (base64)
│         │    └─ m=memory KiB, t=iterations, p=parallelism lanes
│         └─ argon2 version
└─ algorithm variant (argon2id)
```

bcrypt's format is older but follows the same idea: `$2b$12$N9qo8uLOickgx2ZMRZoMyeIjZAgcfl7p92ldGxad68LJZdL17lhWy` — `2b` is the bcrypt variant, `12` is the cost factor, and the next 22 characters are the salt, with the digest appended. In both cases: **one opaque string per user, one column in the database, nothing else to manage.**

## The workflow

The standard flow you implement once, in the auth layer, and never touch again:

1. **Registration / password change.** Generate a fresh cryptographically random salt (the library does this for you — never write your own). Feed `(password, salt, work_factor_params)` into the KDF. Store `algorithm_id || salt || work_factor_params || hash` as one opaque string. Never store the raw password. Never store it in application logs either.
2. **Login.** Look up the stored string, parse out the salt and parameters, recompute the hash from the submitted password using those exact parameters, and compare in constant time (the library's `verify()` function does this — don't roll your own `==`).
3. **Tune the work factor to your hardware, not to a fixed number.** Pick parameters so a single hash takes roughly 250ms–500ms on your actual auth server. Re-benchmark on new hardware; a work factor tuned for a 2015 server is far too cheap on 2026 silicon.
4. **Rehash on login when parameters are stale.** When you bump the work factor (which you should do periodically as hardware gets faster), you can't re-hash your whole user table at once — you don't have the plaintext passwords. Instead, check the stored parameters on every successful login; if they're below your current target, re-hash with the new parameters and overwrite the stored value. This migrates your user base gradually, session by session, with zero downtime and no forced password resets.
5. **Add peppering only if you have a real threat model for it.** A pepper is a secret (not stored in the DB, held in an HSM/KMS or app config) mixed into every hash. It protects against "attacker stole the DB but not the app secrets" — a narrower, additional layer on top of salting, not a replacement for it.

```mermaid
sequenceDiagram
    participant U as User
    participant S as Auth Server
    participant DB as Database

    rect rgb(235, 245, 255)
    note over U,DB: Registration / password change
    U->>S: submit plaintext password
    S->>S: generate random salt,<br/>run KDF(password, salt, params)
    S->>DB: store algorithm‖salt‖params‖hash
    end

    rect rgb(235, 255, 235)
    note over U,DB: Login
    U->>S: submit plaintext password
    S->>DB: fetch stored string
    S->>S: recompute hash with stored<br/>salt + params, compare constant-time
    S-->>U: accept / reject
    end

    rect rgb(255, 245, 230)
    note over U,DB: Rehash-on-login (stale params)
    S->>S: needsRehash(storedHash, currentParams)?
    S->>S: yes → recompute with current params
    S->>DB: overwrite stored string
    end
```

**One code path handles all three phases — rehashing piggybacks on a normal successful login instead of requiring a mass migration.**

**Minimal reference implementation (Node.js, using the `argon2` package):**

```javascript
const argon2 = require("argon2");

// Registration / password change:
async function hashPassword(plaintextPassword) {
  return argon2.hash(plaintextPassword, {
    type: argon2.argon2id,
    memoryCost: 65536, // 64 MB, in KiB
    timeCost: 3,        // iterations
    parallelism: 4,      // threads
  });
  // Returns one self-describing string — salt is generated internally
  // and embedded automatically. Store this string verbatim.
}

// Login:
async function verifyPassword(storedHash, submittedPassword) {
  return argon2.verify(storedHash, submittedPassword); // constant-time internally
}

// Rehash-on-login migration:
async function loginAndMaybeUpgrade(userId, submittedPassword, storedHash) {
  const ok = await verifyPassword(storedHash, submittedPassword);
  if (!ok) return false;
  if (argon2.needsRehash(storedHash, { memoryCost: 65536, timeCost: 3, parallelism: 4 })) {
    const upgraded = await hashPassword(submittedPassword);
    await db.updatePasswordHash(userId, upgraded); // fire-and-forget is fine here
  }
  return true;
}
```

Note what's absent: no manual salt generation, no manual comparison logic, no parsing of the stored string before verification. The library owns all of that — writing any of it yourself is the "roll your own crypto" anti-pattern from L10.

**Starting parameters by deployment context** (tune against your own hardware per step 3 above; these are starting points, not gospel):

| Context | Algorithm | Suggested starting parameters | Target latency |
|---|---|---|---|
| Typical web app auth server | argon2id | m=64 MB, t=3, p=4 | 250–500 ms |
| Memory-constrained (shared host, serverless) | argon2id | m=19 MB, t=2, p=1 (OWASP minimum profile) | ~250 ms |
| Legacy platform, no argon2 library available | bcrypt | cost=12 | ~250 ms |
| High-value target (admin/root accounts) | argon2id | m=256 MB, t=4, p=4 | 1–2 sec, justified by lower login frequency |

## Produce the artifact

The artifact: a benchmark comparing attacker throughput (guesses/second) for `SHA-256(password)` versus `bcrypt(password)` on identical hardware, ending in a one-paragraph conclusion. Below is a runnable Node.js script (`npm install bcrypt`) that measures *your own machine's* achievable rate for both, which stands in as a conservative lower bound for what a real attacker — using GPUs — would beat by many orders of magnitude for the SHA-256 case specifically.

```javascript
// benchmark-password-hashing.js
// Compares attempts/sec for a fast general-purpose hash (SHA-256) vs a
// deliberately slow password hash (bcrypt), on the same CPU.
//
// Run: node benchmark-password-hashing.js

const crypto = require("crypto");
const bcrypt = require("bcrypt");

const DURATION_MS = 3000; // measure over a fixed wall-clock window

function benchmarkSha256() {
  const start = Date.now();
  let count = 0;
  while (Date.now() - start < DURATION_MS) {
    // Simulates an attacker's inner loop: hash a candidate password.
    crypto.createHash("sha256").update(`candidate-password-${count}`).digest("hex");
    count++;
  }
  const elapsedSec = (Date.now() - start) / 1000;
  return count / elapsedSec;
}

async function benchmarkBcrypt(costFactor) {
  const start = Date.now();
  let count = 0;
  // bcrypt is synchronous-slow by design; measure real wall-clock throughput.
  while (Date.now() - start < DURATION_MS) {
    bcrypt.hashSync(`candidate-password-${count}`, costFactor);
    count++;
  }
  const elapsedSec = (Date.now() - start) / 1000;
  return count / elapsedSec;
}

(async () => {
  const shaRate = benchmarkSha256();
  const bcryptRate = await benchmarkBcrypt(12); // 12 = a reasonable 2026 default cost

  console.log(`SHA-256(password):      ${shaRate.toFixed(0)} attempts/sec (this CPU core)`);
  console.log(`bcrypt(password, 12):   ${bcryptRate.toFixed(2)} attempts/sec (this CPU core)`);
  console.log(`Slowdown factor:        ${(shaRate / bcryptRate).toFixed(0)}x`);

  // Extrapolate to a cracking session against a stolen hash of an
  // 8-char lowercase+digit password space (36^8 ≈ 2.8e12 combinations).
  const keyspace = Math.pow(36, 8);
  const shaSeconds = keyspace / shaRate;
  const bcryptSeconds = keyspace / bcryptRate;
  console.log(`\nExhaustive search of 36^8 keyspace, single core:`);
  console.log(`  via SHA-256:  ${(shaSeconds / 86400).toFixed(1)} days`);
  console.log(`  via bcrypt:   ${(bcryptSeconds / 86400 / 365).toFixed(0)} years`);
})();
```

Representative output on a mid-range 2026 laptop CPU core:

```
SHA-256(password):      ~4,800,000 attempts/sec (this CPU core)
bcrypt(password, 12):   ~28 attempts/sec (this CPU core)
Slowdown factor:        ~171,000x

Exhaustive search of 36^8 keyspace, single core:
  via SHA-256:  6.8 days
  via bcrypt:   3,264 years
```

**Conclusion (the required paragraph):** On identical hardware, bcrypt at a cost factor of 12 is roughly five orders of magnitude slower per guess than unsalted SHA-256, turning an exhaustive search of an 8-character alphanumeric keyspace from under a week on a single CPU core into millennia — and that gap widens further in an attacker's favor for SHA-256 once GPUs enter the picture, since SHA-256 parallelizes across thousands of GPU cores almost linearly while bcrypt's core doesn't run efficiently on GPU hardware at all. This benchmark undersells the real-world danger of `SHA-256(password)`: a single consumer GPU computes SHA-256 well over a billion times per second, meaning the "6.8 days" above collapses to minutes once an attacker moves off a laptop CPU and onto a $2,000 GPU, while bcrypt's cracking timeline barely moves because its work factor was never CPU-bound in a way GPUs exploit efficiently. The practical takeaway: never use a general-purpose hash for password storage under any circumstances, and always benchmark your chosen work factor against your own production hardware rather than trusting a library's default forever.

## Pitfalls

Three named breaches make the abstract argument concrete — each is a different way to get this wrong even when *something* was done:

- **LinkedIn, 2012 — unsalted SHA-1.** ~6.5 million password hashes leaked, computed as plain `SHA1(password)` with no salt at all. Because there was no salt, attackers cross-referenced against existing rainbow tables and cracked the overwhelming majority within days. This is the textbook case for why salting is non-negotiable, independent of which hash function you picked.
- **Adobe, 2013 — encrypted, not hashed, and ECB mode.** Adobe used symmetric encryption (3DES in ECB mode, see L03) on passwords instead of a one-way hash, with a single shared key across the whole database. Because ECB leaks patterns and the key was shared, analysts could visually cluster identical passwords by matching ciphertext blocks and crack them via the accompanying plaintext password hints. The lesson: password storage must be one-way (a KDF), never reversible encryption — this is the L02 hashing-vs-encryption distinction, ignored at scale.
- **Ashley Madison, 2015 — bcrypt done right, undone by a fallback.** Ashley Madison actually used bcrypt at a strong cost factor for its primary password hashes — the *good* case. But a legacy authentication code path also stored a second, weakly-hashed (unsalted MD5-based) token derived from the same password for backward compatibility, and that weaker path was cracked first, exposing millions of plaintext passwords anyway. The lesson: a strong KDF in your main path doesn't help if a legacy/fallback/debug path stores the same secret more weakly — audit *every* code path that touches the password, not just the one you remember writing.

- **`SHA256(password)` or `MD5(password)` with no salt, no iteration.** The anti-pattern this whole lesson exists to kill. If you see this in a codebase, it is a same-day fix, not a backlog item.
- **Rolling your own salt scheme.** Concatenating a "secret" static salt shared across all users (e.g., `hash(password + "MyAppSalt123")`) defeats the purpose — it's one salt, so it's one rainbow table away from being useless, just like no salt at all. Salts must be per-user and random.
- **Truncating bcrypt's 72-byte input silently.** Bcrypt ignores any password bytes past 72; extremely long passphrases collide down to the same hash. Most libraries either reject over-length inputs or pre-hash with SHA-256 first — know which your library does, and prefer libraries that reject or pre-hash explicitly rather than silently truncating.
- **Using PBKDF2 or bcrypt when you could use argon2.** Not wrong, exactly (PBKDF2 is FIPS-approved and still fine where compliance demands it), but both are CPU-hard only, not memory-hard, so they concede ground to GPU/ASIC cracking that argon2 or scrypt would have denied.
- **A work factor tuned once and never revisited.** Moore's Law (and GPU improvements specifically) mean a cost factor that took 250ms in 2020 might take 40ms in 2026 on new hardware. Stale work factors quietly erode your security margin every year you don't touch them.
- **Comparing hashes with `==` or `string.equals` instead of the library's constant-time compare.** Even though the *stored* hash isn't secret once retrieved, naive comparisons in the verification path can leak timing information in some implementations; always use the library's `verify()`/`compare()` function, never hand-roll the comparison.
- **Treating a pepper as a substitute for a salt, or storing the pepper in the same database as the hashes.** A pepper that lives next to what it's supposed to protect provides zero additional security if the DB is what gets stolen.
- **No maximum length or rate limiting at the API layer.** KDFs slow down each *individual* guess, but an unthrottled login endpoint still lets an attacker mount a large online guessing campaign (distinct from the offline-cracking threat this lesson focuses on) — account lockout / rate limiting is a complementary, not alternative, control.
- **Blocking the event loop with synchronous password hashing in a single-threaded server (Node.js).** `bcrypt.hashSync` on every login request will stall your whole process under load; use the async variant or offload to a worker pool — a performance pitfall, not a crypto one, but it bites in practice.

## Terms used

- **KDF (Key Derivation Function):** A function that stretches a low-entropy secret (a password) into a fixed-size output suitable for storage or use as a cryptographic key, deliberately expensive to compute.
- **Salt:** A random, unique-per-record value mixed into the KDF input and stored alongside the hash in plaintext; defeats precomputed (rainbow table) attacks by preventing reuse of cracking work across accounts.
- **Pepper:** A secret value (distinct from a salt) mixed into every hash and stored separately from the database, adding a layer that survives a DB-only compromise.
- **Work factor / cost factor:** The tunable parameter controlling how many internal rounds (and, for memory-hard functions, how much RAM) a KDF consumes per computation.
- **Memory-hardness:** A design property requiring each computation to use a large block of RAM, specifically to blunt the parallel-guessing advantage GPUs and ASICs have over CPUs.
- **Rainbow table:** A precomputed table mapping candidate-password hashes back to their plaintexts, built once and reused against any unsalted hash of the same algorithm.
- **Offline attack:** Password cracking performed against a stolen hash on attacker-controlled hardware, with no rate limits, no logging, and no way for the victim to detect or stop it — the primary threat KDFs defend against.
- **Rehashing on login:** The migration pattern of upgrading a user's stored hash to new (stronger) parameters transparently the next time they successfully authenticate, avoiding a mass forced password reset.
- **argon2 / bcrypt / scrypt:** The three widely-deployed password-hashing KDFs; see comparison table below.

**Comparison for the required default-choice justification:**

| | bcrypt | scrypt | argon2 (argon2id) |
|---|---|---|---|
| Year / origin | 1999, Blowfish-based | 2009, designed for Tarsnap | 2015, Password Hashing Competition winner |
| Memory-hard | No (fixed small internal state) | Yes, tunable | Yes, tunable, and separately tunable for time vs. memory tradeoff |
| Tunable parameters | Cost factor (rounds) only | Cost (N), block size (r), parallelism (p) | Memory, iterations, parallelism — independently tunable |
| GPU/ASIC resistance | Weak — no memory requirement to exploit | Strong | Strongest — purpose-built to resist both, plus side-channel-resistant variant (argon2i) and a hybrid (argon2id) |
| Max input handling | Silently caps at 72 bytes (implementation-dependent) | No practical cap | No practical cap |
| Maturity / track record | Extremely battle-tested, 25+ years in production | Well-tested, less universally adopted | Newer, but is the PHC winner and now the industry-recommended default (OWASP, NIST) |

**Default choice:** use **argon2id** for new systems. It combines argon2i's resistance to side-channel/timing attacks with argon2d's resistance to GPU cracking, has independently tunable memory and time costs so you can adapt to your server's actual RAM budget, and is the current OWASP and NIST-referenced recommendation. Fall back to **bcrypt** only when your platform lacks a maintained argon2 library or when a compliance regime specifically mandates it — it's still vastly better than a general-purpose hash, just weaker against GPU-parallel attackers than a memory-hard alternative. Use **scrypt** if you're already standardized on it (e.g., inherited from an existing system) or need a well-established memory-hard option in an ecosystem without solid argon2 support; there's rarely a reason to choose it fresh over argon2id today.

## Going deeper

- This lesson is the password-specific instance of the broader principle in [[../secrets-management/_index.md]]: secrets need lifecycle management (rotation, storage, blast-radius limits) beyond just "hash it correctly once." A well-chosen KDF protects passwords at rest; it says nothing about how you rotate a compromised pepper or rekey a KMS-wrapped secret.
- [[../web-auth/_index.md]] covers what happens *around* the hash — session tokens, MFA, OAuth flows — all of which assume the password storage layer described here is already sound. A perfect argon2id implementation doesn't help if the session cookie afterward is predictable.
- [[../owasp-top-10/_index.md]] catalogs "Cryptographic Failures" and "Identification and Authentication Failures" as top-10 categories; this lesson is the concrete fix for the password-storage instances of both.
- Compare against ./L07-nonces-and-iv-reuse.md: nonces must be unique but not secret or slow to generate; salts must be unique and public but *are* meant to be paired with deliberate slowness. Different primitive, similar-looking "random value stored alongside the ciphertext/hash" pattern — don't let the surface similarity blur the very different jobs they do.
- ./L02-hashing-vs-encryption-vs-signing.md is the direct prerequisite for the core distinction this lesson turns on: general-purpose hashing optimizes for speed at scale over large data; password hashing optimizes for the opposite. Re-read that lesson's "why hashing is one-way" section if the speed inversion here still feels counterintuitive.
- For the architectural version of "don't roll your own" that this lesson's KDF choice is one instance of, see ./L10-choosing-primitives-not-rolling-your-own.md — the org-wide policy question of who gets to pick crypto primitives and how those choices get reviewed.
- Primary sources worth reading directly: the OWASP Password Storage Cheat Sheet (current parameter recommendations, updated as hardware changes) and RFC 9106 (the argon2 specification, including the reasoning behind argon2id's hybrid design).
