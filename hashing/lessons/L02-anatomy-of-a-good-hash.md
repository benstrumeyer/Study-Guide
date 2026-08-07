# Anatomy of a Good Hash
> Uniformity and avalanche separate a real hash from a lookup gimmick — and the crypto/non-crypto split tells you which function you're allowed to use where.

**Tier:** 2/10 - The Good Hash | **Lesson handle:** `anatomy-of-a-good-hash`

## Intuition

Rung 1 established what a hash *is*: arbitrary input in, fixed-size digest out, deterministically, with collisions guaranteed by the pigeonhole principle. This rung asks the next question: given that every hash function collides, what makes one hash function *good* and another one garbage?

The handle for this rung: **a good hash is a blender, not a filing cabinet.** A filing cabinet preserves structure — similar things end up near each other, and you can look at a drawer and reason about what's inside. That's exactly what you do *not* want from a hash. You want a blender: throw in `"user_1041"` and `"user_1042"` — two inputs that differ by a single character — and the two smoothies that come out should look nothing alike. No trace of the inputs' similarity should survive.

Why? Because everything you build on top of a hash (tables, filters, sketches, shard rings — the whole rest of this ladder) assumes the outputs behave like uniform random numbers. Real-world keys are brutally non-random: sequential user IDs, URLs sharing a common prefix, timestamps that differ only in the last few digits, file paths under the same directory. If the hash lets that structure leak through to the output, your "random" bucket assignments cluster, your O(1) table degrades toward O(n), and your evenly-sharded fleet develops one server on fire and nine idle.

There's a second axis to "good," and it's the one that costs people security incidents: **who is choosing your inputs, and are they hostile?** A hash that's statistically beautiful can still be trivially reverse-engineered by an attacker who wants to *manufacture* collisions on purpose. That's why hash functions come in two families with two different contracts — non-cryptographic (fast, statistically good, no promises against an adversary) and cryptographic (computationally infeasible to invert or collide, at real CPU cost) — plus a crucial hybrid in the middle (keyed fast hashes like SipHash). Picking the wrong family is one of the most common hash-related bugs in production systems, and this lesson gives you the decision rule.

## What's actually happening

### Property 1: Uniformity

Uniformity means: over the inputs you actually feed it, the hash's outputs spread evenly across the whole output space. If you hash a million keys into 64-bit digests and then take those digests mod 1,024 buckets, every bucket should end up with roughly a thousand keys — not because your keys were random, but because the hash *made them look* random.

The failure mode is easy to picture with a deliberately bad hash. Suppose you "hash" a string by summing its character codes:

```python
def bad_hash(s):
    return sum(ord(c) for c in s)
```

This is deterministic and fixed-size, so it technically meets Rung 1's definition of a hash. But:

- `"abc"`, `"acb"`, `"bac"`, `"bca"`, `"cab"`, `"cba"` all hash to the same value. Every anagram collides.
- Short strings only produce small sums, so the output space is not remotely uniform — most of the 64-bit range is unreachable.
- Similar inputs give similar outputs: `"user_1041"` and `"user_1042"` differ by exactly 1. Feed a range of sequential IDs through this and mod by a bucket count, and you get long runs of keys marching through consecutive buckets — structure straight from input to output, the filing cabinet in action.

Formally, the standard the field aims for is called **statistical closeness to a random oracle**: for the purposes of bucket placement, the hash's outputs should be indistinguishable from values drawn uniformly at random. No practical hash *is* a random oracle, but good ones pass extensive statistical batteries — the best-known being the **SMHasher** test suite (originally by Austin Appleby, author of MurmurHash), which hammers candidate functions with sequential keys, sparse keys, keys differing in one bit, all-zero-padded keys, and so on, looking for any detectable output bias.

One important subtlety: uniformity is a property of the hash *and* the input distribution together. A hash can be uniform over random inputs and biased over your inputs. That's why the tests specifically target pathological-but-realistic input families (sequential integers, shared prefixes) — those are what production keys actually look like.

### Property 2: Avalanche

Avalanche is uniformity's sharper, more testable cousin, and it's the property that operationalizes "blender." The **strict avalanche criterion** says: flip any single bit of the input, and every bit of the output should flip with probability 1/2, independently. Change one character of a string, and on average half of the output bits change — and *which* half is unpredictable.

Why is this the right test? Because it directly attacks the filing-cabinet failure. If some output bit is insensitive to some input bit (flips with probability far from 1/2), then inputs that differ only in that input bit are correlated in the output — structure leaks through. Avalanche demands that *every* input bit influences *every* output bit, thoroughly and symmetrically.

Mechanically, how do real hash functions achieve avalanche? By iterating rounds of **mixing**: multiply by carefully chosen odd constants (multiplication propagates low bits upward through carries), XOR the value with a shifted copy of itself (propagates bits downward), rotate, add, repeat. No single operation avalanches — multiplication alone never lets high bits affect low bits; XOR-shift alone is linear and reversible in a way attackers love. It's the *composition* of several rounds that leaves every output bit a tangled function of every input bit. This is why hash function internals all look like the same alphabet soup of `*`, `^`, `>>`, `<<<` with magic constants: those constants are chosen (often by search) precisely to maximize measured avalanche.

```mermaid
flowchart TD
    A["Input: ...0010110 (one bit flipped vs. sibling input)"] --> R1["Round 1: multiply + xor-shift\n~a few output bits differ"]
    R1 --> R2["Round 2: rotate + multiply\ndifference spreads to many bits"]
    R2 --> R3["Round 3: final mix\n~half of ALL bits differ, positions unpredictable"]
    R3 --> OUT["Digest: statistically unrelated to sibling's digest"]
```

**One flipped input bit gets amplified round by round until roughly half the output bits differ — that cascade is avalanche, and it's why the mixing rounds exist.**

You can *measure* avalanche yourself, which makes this the rare hash property you can verify empirically rather than take on faith — the workflow section below does exactly that.

### Property 3: A seed

Most quality non-cryptographic hashes take a **seed** (an extra integer parameter) alongside the input. Same input + same seed → same digest; same input + different seed → an unrelated digest. Three reasons seeds matter:

1. **Independent hash functions on demand.** Bloom filters (Rung 6) and count-min sketch (Rung 7) need *k* different hash functions. With a seeded hash you don't need k algorithms — one algorithm, k seeds.
2. **Defense against accidental pathology.** If your key distribution happens to interact badly with one seed, another seed gives you a fresh draw.
3. **Defense against *deliberate* pathology — with a huge caveat.** If the seed is secret and random per process, an attacker can't precompute colliding keys offline... *unless* the hash is weak enough that the seed's effect can be canceled or recovered from observed behavior. For fast hashes not designed as keyed primitives, that's often the case — MurmurHash-family functions had published seed-independent collision techniques, which is exactly what motivated SipHash. A seed slot is not a security guarantee; the function has to be designed for a hostile setting. That distinction is the bridge to the two-family split, and the full HashDoS story is Rung 4's.

### The two families and their contracts

**Family 1: Non-cryptographic hashes.** Contract: statistically excellent (uniformity, avalanche, passes SMHasher) and *extremely fast* — the good ones process input at a substantial fraction of memory bandwidth. No promise whatsoever against an adversary: a motivated attacker with the algorithm (and often even with a secret seed) can construct colliding inputs. Canonical modern example: **xxHash** (Yann Collet), a family (XXH32/XXH64/XXH3) built for raw speed with strong statistical quality. Use for: hash tables over trusted keys, checksums against *accidental* corruption, partitioning, dedup heuristics, anything hot-path where inputs aren't attacker-controlled.

**Family 2: Cryptographic hashes.** Contract: three hardness guarantees — given a digest you can't find *any* preimage (preimage resistance), given an input you can't find a different input with the same digest (second-preimage resistance), and you can't find *any* colliding pair at all (collision resistance). (Rung 5 unpacks these formally, plus the birthday bound.) Canonical example: **SHA-2** (SHA-256/SHA-512), standardized by NIST, unbroken, everywhere — TLS certificates, git's successor hashing, package integrity, blockchain. The cost: far slower than xxHash-class functions, because those guarantees demand many more mixing rounds. Use for: integrity against *tampering*, content addressing (Rung 9), signatures, anywhere a forged collision means an attacker wins something.

**The hybrid: keyed fast hashes.** **SipHash** (Jean-Philippe Aumasson and Daniel J. Bernstein, 2012) sits deliberately between the families. It's a **keyed pseudorandom function**: it takes a 128-bit secret key, and its security claim is that an attacker *who doesn't know the key* cannot predict outputs or construct collisions — while staying fast enough (optimized for short inputs) to live inside a hash table's hot path. It is *not* a general-purpose cryptographic hash (its 64-bit output is too small for collision resistance against an attacker who *sees* digests — birthday bound, Rung 5), and it's slower than xxHash. It solves exactly one problem, brilliantly: hash tables whose keys come from the network. This is why Python, Ruby, Rust, and others adopted SipHash (with a per-process random key) as their default string hash — the full attack it prevents is Rung 4's HashDoS story.

| | xxHash-class (non-crypto) | SipHash (keyed) | SHA-2 (cryptographic) |
|---|---|---|---|
| Speed | Fastest | Fast on short inputs | Slowest of the three |
| Statistical quality | Excellent | Excellent | Excellent |
| Safe vs adversarial inputs | No | Yes, while key stays secret | Yes, unconditionally |
| Needs a secret key | No (seed optional) | Yes — security *is* the key | No |
| Typical digest size | 32/64/128 bits | 64 bits (also 128) | 256/512 bits |
| Home turf | Hash tables (trusted keys), checksums, partitioning | Hash tables with untrusted keys (language runtimes) | Integrity vs tampering, signatures, content addressing |

**Three tools, three contracts: speed with no adversary, speed with a secret key, or full cryptographic hardness — never substitute one for another.**

### MD5: the cautionary tale

MD5 (Ron Rivest, 1992) was a *cryptographic* hash — 128-bit digest, deployed everywhere: certificates, file integrity, password storage. In 2004, Xiaoyun Wang and colleagues demonstrated practical collisions — two different inputs, same MD5 digest, computable in reasonable time. The attack improved rapidly; within a few years collisions were computable in seconds on commodity hardware, and researchers demonstrated a rogue certificate authority built on MD5 **chosen-prefix collisions** (two *meaningfully different* documents, both attacker-shaped, colliding). In 2012, the Flame espionage malware used an MD5 chosen-prefix collision to forge a code-signing certificate that chained to Microsoft, letting it masquerade as legitimately signed Windows software.

Three lessons to extract:

1. **Cryptographic status is a claim about current knowledge, not a permanent property.** MD5 didn't change; cryptanalysis did. SHA-1 followed the same arc (practical collision demonstrated publicly in 2017 — the SHAttered attack). Designs must assume today's hash may be tomorrow's MD5, which is why "how do I migrate off this hash later" is an architect-level question (Rung 10).
2. **Broken-for-collisions is not broken-for-everything — but you should retire it anyway.** MD5's collision resistance is destroyed; its preimage resistance is still not practically broken. That nuance is real but useless in practice: nobody reviewing your design should have to reason about *which* property of a broken hash you're depending on.
3. **The failure mode is silent.** An MD5-based system keeps working perfectly on honest inputs forever. The break only manifests when an adversary shows up with a manufactured collision — which is exactly when you can least afford it.

### The decision rule

```mermaid
flowchart TD
    Q1{"Can an adversary choose or\ninfluence the inputs?"} -->|No| Q2{"Does a collision merely cost\nperformance, not correctness\nor security?"}
    Q1 -->|Yes| Q3{"What breaks if the adversary\nmanufactures a collision?"}
    Q2 -->|Yes| FAST["Non-crypto hash\n(xxHash-class)\nfastest option"]
    Q2 -->|No| CRYPTO["Cryptographic hash\n(SHA-2 family)"]
    Q3 -->|"Performance only\n(e.g. hash-table slowdown)"| KEYED["Keyed hash\n(SipHash + secret random key)"]
    Q3 -->|"Integrity / identity / money\n(forgery wins something)"| CRYPTO
    CRYPTO --> PW{"Is the input a password?"}
    PW -->|Yes| SLOW["Neither! Deliberately slow,\nsalted, memory-hard KDF\n(bcrypt / Argon2 — Rung 5)"]
    PW -->|No| DONE["SHA-2 is correct"]
```

**Two questions — who controls the inputs, and what breaks on collision — pick the family; passwords are the special case where even SHA-2 is wrong.**

That last branch deserves one sentence now (Rung 5 owns the full story): passwords need a hash that is deliberately *slow* and salted (bcrypt, Argon2), because the attack there is brute-force guessing, and a fast hash — even a perfect cryptographic one — is a gift to the attacker.

> **Common misconception:** "SHA-256 is the *highest quality* hash, so using it everywhere is the safe default." Wrong on both counts. Statistically, a good non-crypto hash spreads keys just as uniformly as SHA-256 — cryptographic hardness buys you resistance to *adversaries*, not better bucket distribution. And it isn't costless: SHA-256 in a hash table's hot path burns CPU for a guarantee the workload may not need, while SHA-256 for *passwords* is actively insecure because it's fast. "Cryptographic" is a contract about attackers, not a quality tier — match the contract to the threat, don't max it out.

> **Common misconception:** "My hash takes a seed, so attackers can't hit me with collisions." A seed parameter is not a security design. For hashes not built as keyed PRFs, researchers have repeatedly found seed-independent collisions or seed-recovery techniques — the seed shuffles the deck but the deck is face-up. Only a function *designed* for hostile inputs under a secret key (SipHash being the standard choice) carries that guarantee.

## The workflow (copy this)

When you pick (or audit) a hash function for a system, walk these steps:

1. **Name the inputs and the adversary.** Write one sentence: "Keys are ___, produced by ___, and an attacker can/cannot influence them." If keys arrive from the network (query params, JSON fields, usernames, file uploads), the answer is *can*.
2. **Name the collision blast radius.** Second sentence: "If two keys collide, the consequence is ___." Slower lookups? Wrong cache entry served? Forged artifact accepted as genuine? This determines whether collisions are a performance problem or a security problem.
3. **Apply the decision rule.** Trusted inputs + performance-only blast radius → xxHash-class. Untrusted inputs + performance-only blast radius → SipHash with a per-process random key. Any integrity/identity blast radius → SHA-2. Passwords → bcrypt/Argon2 (Rung 5).
4. **Check the platform default before rolling your own.** Your language's built-in dict/map hash is usually already SipHash-with-random-key or equivalent — that's the safe default for step 3's middle case. Only reach for an explicit library (xxHash etc.) when profiling shows the hash itself is hot *and* step 1 said inputs are trusted.
5. **Verify statistical quality empirically if you're doing anything custom.** If you wrote or chose an unusual hash (or you're combining fields into a key by hand), run an avalanche test and a bucket-distribution test against *your real key shapes* — sequential IDs, common prefixes. The artifact below is exactly this harness.
6. **Write down the exit plan.** One line in the design doc: "If this hash is weakened/broken, we migrate by ___." For a hash table that's trivial (rehash on deploy); for anything persisted or content-addressed it is not (Rung 9 and Rung 10).

## Produce the artifact

Build a small **hash quality harness** and use it to convict `bad_hash` and acquit a real mixer. This is the one worked example of the lesson — done properly, it makes avalanche and uniformity things you've *measured*, not memorized.

Save as `hash_quality.py` (standard library only):

```python
import random
import statistics

# --- Candidate 1: the filing cabinet ---
def bad_hash(data: bytes, seed: int = 0) -> int:
    return (sum(data) + seed) & 0xFFFFFFFFFFFFFFFF

# --- Candidate 2: a real mixer (splitmix64 finalizer over the bytes) ---
# Small, public-domain-style construction; NOT crypto — a stand-in for
# the xxHash class so the harness needs no third-party install.
def mix_hash(data: bytes, seed: int = 0) -> int:
    M = 0xFFFFFFFFFFFFFFFF
    h = (seed ^ 0x9E3779B97F4A7C15) & M
    for b in data:
        h = (h + b) & M
        h = (h * 0xBF58476D1CE4E5B9) & M
        h ^= h >> 27
    # final avalanche rounds
    h = (h * 0x94D049BB133111EB) & M
    h ^= h >> 31
    h = (h * 0xBF58476D1CE4E5B9) & M
    h ^= h >> 28
    return h

# --- Test 1: avalanche ---
# Flip each input bit; each output bit should flip ~50% of the time.
def avalanche(hash_fn, trials=200, key_len=16):
    rates = []
    for _ in range(trials):
        data = bytearray(random.randbytes(key_len))
        base = hash_fn(bytes(data))
        for byte_i in range(key_len):
            for bit_i in range(8):
                data[byte_i] ^= 1 << bit_i
                flipped = hash_fn(bytes(data))
                data[byte_i] ^= 1 << bit_i
                diff = base ^ flipped
                rates.append(bin(diff).count("1") / 64)
    return statistics.mean(rates)  # ideal: 0.50

# --- Test 2: uniformity on REALISTIC keys ---
# Sequential IDs into 1024 buckets; report max/mean bucket load.
def bucket_skew(hash_fn, n=100_000, buckets=1024):
    counts = [0] * buckets
    for i in range(n):
        key = f"user_{i}".encode()
        counts[hash_fn(key) % buckets] += 1
    return max(counts) / (n / buckets)  # ideal: close to 1.0

for name, fn in [("bad_hash", bad_hash), ("mix_hash", mix_hash)]:
    print(f"{name:9s} avalanche={avalanche(fn):.3f} (ideal 0.500) "
          f"max/mean bucket load={bucket_skew(fn):.2f} (ideal ~1.1)")
```

Run it and interpret:

- **`bad_hash`** will show an avalanche fraction far below 0.5 (flipping one input bit changes the sum by a power of two — only a handful of output bits ever move), and a catastrophic bucket skew on sequential keys: the sums of `user_0 ... user_99999` occupy a narrow band, so a small subset of the 1,024 buckets receives all the keys while most stay empty.
- **`mix_hash`** should land near 0.500 avalanche and a max/mean bucket load close to 1 (small fluctuation above 1.0 is expected — that's ordinary random variation, not a defect).

Then extend the harness with one adversarial exercise: write a function that *constructs* 100 distinct strings all colliding under `bad_hash` (anagrams, or balanced character substitutions like replacing `ab` with `ba`), and confirm they land in one bucket. Constructing collisions by hand against a weak hash — feeling how *easy* it is when structure leaks through — is the visceral setup for Rung 4's HashDoS.

**Definition of done:** harness runs; you can state the two measured numbers for each candidate and explain *why* `bad_hash` fails each test; you have a working 100-string collision generator against `bad_hash`.

## Pitfalls

- **Using a fast non-crypto hash on attacker-controlled keys.** The classic setup for HashDoS (Rung 4). The fix is not "add a seed" — it's a keyed hash designed for it (SipHash) or your language's default, which almost certainly already is one.
- **Using a cryptographic hash where nothing is adversarial.** Not a security bug, but you pay heavy CPU for a guarantee you don't need — it matters in hot paths like hash tables, partitioners, and dedup scans over large data.
- **Using any fast hash — including SHA-256 — for passwords.** Fast is the enemy for password storage. bcrypt/Argon2, salted. Rung 5.
- **Still deploying MD5 or SHA-1 "because it's just a checksum."** Against accidental corruption they still work — but so does xxHash, faster. The moment anyone might *tamper*, they're broken, and the boundary between "checksum" and "integrity check" shifts under systems over time. New designs: never.
- **Judging a hash by eyeballing a few outputs.** Output that "looks random" proves nothing; bias hides in correlations. Trust measured avalanche and bucket-distribution tests on your real key shapes (or a hash's published SMHasher record), not vibes.
- **Truncating digests without re-checking collision math.** Taking the low 16 bits of a 64-bit hash gives you a 16-bit hash — collisions get exponentially more likely as you shrink the space (birthday effect, formalized in Rung 5). Truncation is legal (bucket indexing *is* truncation via mod) but the collision rate is set by the bits you keep.
- **Hand-rolling a mixer for production.** The splitmix-style mixer in the artifact is for learning. Real deployments use audited, SMHasher-vetted functions — the magic constants and round counts in xxHash/SipHash embody testing you don't want to redo.

## Terms used

- **Uniformity** — outputs spread evenly across the output space for the actual input distribution; the property that keeps buckets balanced.
- **Avalanche (strict avalanche criterion)** — flipping any one input bit flips each output bit with probability ~1/2; the measurable form of "blender, not filing cabinet."
- **Mixing / finalizer** — the multiply/xor-shift/rotate rounds inside a hash that spread each input bit's influence across all output bits.
- **Seed** — extra parameter selecting one member of a hash family; enables k independent hashes and fresh draws, but is *not* by itself an adversarial defense.
- **Non-cryptographic hash** — fast, statistically strong, no guarantees against deliberate collision construction (e.g. xxHash).
- **Cryptographic hash** — preimage-, second-preimage-, and collision-resistant by design (e.g. SHA-2); formal definitions in Rung 5.
- **Keyed hash / PRF (pseudorandom function)** — hash whose security holds while a secret key stays secret (e.g. SipHash); the right tool for hash tables over untrusted keys.
- **SipHash** — Aumasson–Bernstein keyed hash optimized for short inputs; default string hash in several major language runtimes.
- **xxHash** — Yann Collet's speed-focused non-cryptographic hash family (XXH32/64/XXH3).
- **SHA-2** — NIST-standardized cryptographic hash family (SHA-256, SHA-512); current unbroken workhorse.
- **MD5 / SHA-1** — formerly cryptographic hashes with practical collision attacks demonstrated (2004 and 2017 respectively); unacceptable wherever tampering matters.
- **Chosen-prefix collision** — stronger attack where both colliding inputs are attacker-shaped around chosen distinct prefixes; what made MD5 forgeries operationally devastating.
- **SMHasher** — the de facto statistical test battery for non-cryptographic hash quality.

## Going deeper

- Knuth, *TAOCP* Volume 3, §6.4 — the canonical treatment of what makes hash functions good for searching, including the multiplicative method that underlies modern mixers.
- Aumasson & Bernstein, *SipHash: a fast short-input PRF* (2012) — short, readable; the design rationale is exactly this lesson's threat model made rigorous.
- The SMHasher repository (Appleby's original and the maintained community forks) — read what the tests check; it's a checklist of every way hashes fail.
- Wang et al.'s MD5 collision papers (2004) and Stevens et al.'s SHAttered SHA-1 collision (2017) — skim for the arc: theoretical weakness → practical collision → operational forgery.
- xxHash documentation (Yann Collet) — a working engineer's view of the speed/quality frontier, including why XXH3 exists.
- Rung 4 of this guide picks up seeds-as-defense where this lesson leaves off (HashDoS in full); Rung 5 formalizes the cryptographic properties and covers passwords properly.

## Check yourself

1. Your hash table's keys are sequential order IDs (`order_100001`, `order_100002`, ...). Why does this input shape stress *uniformity* specifically, and which measured property predicts whether a candidate hash handles it?
2. State the strict avalanche criterion precisely. What does it mean if flipping input bit 3 flips output bit 40 only 10% of the time?
3. Place each workload with the right family and justify in one sentence: (a) deduplicating chunks in a backup tool's local cache, (b) a web framework's per-request query-parameter map, (c) verifying a downloaded package hasn't been tampered with, (d) storing user passwords.
4. Your colleague says: "We seeded MurmurHash with a random value at startup, so we're safe from attacker-constructed collisions." What's the flaw in that reasoning, and what's the standard fix?
5. MD5's collision resistance is broken but its preimage resistance is not practically broken. Why do we retire it everywhere anyway?

<details><summary>Answers</summary>

1. Sequential IDs are maximally structured input — nearly identical strings differing in trailing digits. A hash with poor mixing lets that structure survive into the output, so consecutive keys cluster into nearby buckets. Measured avalanche predicts this: if every input-bit flip flips ~half the output bits unpredictably, trailing-digit changes produce unrelated digests and the buckets balance.
2. Flipping any single input bit should flip each output bit with probability 1/2, independently. A 10% flip rate for that (input, output) bit pair means the output bit is largely insensitive to that input bit — inputs differing in bit 3 stay correlated in the output, i.e. structure leaks through and the function fails avalanche.
3. (a) xxHash-class non-crypto — inputs are your own data, collisions cost only a redundant comparison, speed dominates. (b) SipHash with a secret per-process key (i.e., the language default) — keys come from the network, so an adversary can aim for collisions. (c) SHA-2 — the threat is deliberate tampering, so you need collision/second-preimage resistance. (d) None of the above — bcrypt/Argon2 with salts, because password attacks are brute-force guessing and the defense is deliberate slowness.
4. A seed parameter only helps if the attacker can't cancel or recover it, and hashes not designed as keyed PRFs frequently admit seed-independent collision constructions or seed recovery — the seed shuffles a face-up deck. The fix is a hash designed for secret-key security on short inputs: SipHash with a random per-process key.
5. Three reasons: the property split is too subtle to police in real systems (someone *will* rely on the broken property); cryptanalysis only improves, so a partially broken hash is on a one-way slide; and equally good unbroken alternatives (SHA-2) exist, so the risk buys nothing. Designs should also assume any hash may eventually break and keep migration cheap.

</details>

## TL;DR

- Two statistical properties define a good hash: **uniformity** (outputs spread evenly over *your* key distribution) and **avalanche** (any one input bit flip flips ~half the output bits, unpredictably).
- Real keys are structured (sequential IDs, shared prefixes); the hash's mixing rounds (multiply, xor-shift, rotate) exist to destroy that structure — blender, not filing cabinet.
- Avalanche is measurable: flip bits, count output-bit flips, expect ~0.50 — you built that harness in this lesson.
- **Seeds** give you families of independent hashes (needed later for Bloom filters/sketches) but are *not* an adversarial defense unless the function was designed as a keyed PRF.
- Three tools, three contracts: **xxHash-class** (fastest, trusted inputs only), **SipHash + secret key** (untrusted keys in hash tables — what modern language runtimes use), **SHA-2** (integrity against tampering, at CPU cost).
- Cryptographic hardness is a contract about attackers, not a quality tier — SHA-256 doesn't spread keys "better," and for passwords its speed makes it actively wrong (bcrypt/Argon2; Rung 5).
- **MD5** is the cautionary tale: cryptographic status decays (2004 collisions → forged certificates → Flame malware, 2012); SHA-1 followed (2017). Plan the exit before you need it.
- The decision rule is two questions: *who controls the inputs* and *what breaks on a collision* — performance-only vs integrity/identity picks the family.
