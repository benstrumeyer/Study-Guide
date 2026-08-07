# What Is a Hash

> A hash function turns any input into a small, fixed-size number, deterministically — and because there are infinitely many inputs and finitely many outputs, collisions are a law of nature, not a bug.

**Tier:** 1/10 - The Fingerprint | **Lesson handle:** `L01-what-is-a-hash`

## Intuition

Think about a fingerprint. Your whole body — trillions of cells, decades of history — gets summarized by a smudge of ridges smaller than a postage stamp. The fingerprint doesn't *contain* you. You can't reconstruct a person from a fingerprint. But it's astonishingly good at two jobs: telling people apart, and recognizing the same person twice. Press your thumb on the pad today and again next year, and you get the same pattern. That's the whole promise: **small, stable, and (almost) unique**.

A hash is a fingerprint for data.

Feed a hash function anything — the string `"hello"`, a 4 GB movie file, an empty string, the complete works of Shakespeare — and it hands back a fixed-size number. Not "roughly fixed-size." Exactly fixed. A 64-bit hash function returns a 64-bit number whether the input was one byte or one terabyte. And it's **deterministic**: the same input produces the same output, every single time, on any machine running the same function. Hash `"hello"` a billion times, you get the same number a billion times.

Why is this useful? Because comparing and organizing small fixed-size numbers is cheap, while comparing and organizing big variable-size blobs is expensive. If I want to know "have I seen this 4 GB file before?", comparing 4 GB against every file I've stored is agony. But if I've kept a fingerprint of every file, I compare one small number against a list of small numbers — and only on a fingerprint match do I bother checking the actual bytes.

And here's the first superpower, the one this entire guide is built on: **a hash can tell you where to put something.** If I have an array of 10 slots and a key like `"alice"`, I can hash the key, take the result modulo 10, and land on a slot number between 0 and 9. Every time I hash `"alice"`, I land on the *same* slot. So I can store Alice's data there, and later — with no searching, no scanning, no sorted order — jump straight back to it. That's the seed of the hash table, and of nearly everything else in this ladder.

But fingerprints have a catch, and it's the second idea you must internalize on this rung. There are more people on Earth than there are meaningfully distinct fingerprint patterns a smudged sensor can distinguish — so at some scale, two different people will produce prints the sensor can't tell apart. Hashes have the same problem, and it's provable: there are *infinitely many* possible inputs and only *finitely many* outputs of a fixed size. Two different inputs **must** eventually share an output. This is called a **collision**, and it is mathematically inevitable. Not rare-if-you're-careful. Not a sign of a bad function. Inevitable. The entire craft of hashing — everything in rungs 2 through 10 — is about living gracefully with that fact.

## What's actually happening

### The contract

A hash function `h` is any function with this shape:

```
h : arbitrary-length input  →  fixed-length output
```

with one non-negotiable property:

- **Deterministic.** `h(x)` always returns the same value for the same `x`. No randomness at call time, no dependence on the clock, the machine, or the phase of the moon. (Some hash functions take a *seed* — an extra parameter that changes the mapping — but for a fixed seed, they're still deterministic. Seeds are a rung 2 topic.)

That's it. That's the whole definition. Everything else — spreading outputs evenly, resisting attackers, being fast — is a *quality* of a hash function, not part of the definition. A function that returns `0` for every input is a legitimate (and legitimately terrible) hash function. Keep the definition and the quality bar separate in your head; it makes the rest of the guide much cleaner.

The output goes by several names you'll see used interchangeably:

- **Hash value** or just **hash** — the number itself.
- **Digest** — same thing, common in cryptographic contexts ("SHA-256 digest"). The metaphor: the function *digested* a big meal of input down to a small residue.
- **Hash code** — common in programming-language APIs (Java's `hashCode()`, Python's `hash()`).
- **Fingerprint** or **checksum** — same idea, emphasizing the "identify/verify" use case.

Typical output sizes: 32 or 64 bits for general-purpose hashing inside programs (fits in a machine word, cheap to compare), 256 bits for cryptographic work (SHA-256's digest is 256 bits — that's the "256"). A 256-bit digest is usually displayed as 64 hexadecimal characters.

### A toy hash function, so nothing is magic

Here is a genuinely ancient and simple approach, close in spirit to what early textbook hash functions did. Treat the input as a sequence of bytes, and fold them together:

```python
def toy_hash(data: bytes) -> int:
    h = 17                     # arbitrary starting value
    for byte in data:
        h = (h * 31 + byte) % (2**32)   # mix in each byte, stay within 32 bits
    return h
```

Walk through `toy_hash(b"hi")`:

1. Start: `h = 17`
2. Mix in `'h'` (byte value 104): `h = 17 * 31 + 104 = 631`
3. Mix in `'i'` (byte value 105): `h = 631 * 31 + 105 = 19666`
4. Result: `19666` — a 32-bit number, no matter how long the input was.

Notice what the loop structure gives you:

- **Fixed-size output**: `h` is always reduced modulo 2³², so it never grows past 32 bits, even if you feed it a novel.
- **Determinism**: same bytes in, same arithmetic, same number out.
- **Every byte matters**: change any input byte and the arithmetic changes from that point on, so the output (usually) changes.
- **Order matters**: `"ab"` and `"ba"` mix the same bytes in different orders and produce different values — good, because those are different strings.

Multiplying by 31 and adding is essentially the string-hashing scheme popularized by early Java and countless textbooks. It's a *real* hash function — deterministic, fixed output — and by modern standards a mediocre one (its outputs aren't spread as evenly as they could be, and an adversary can craft collisions on demand). What makes a hash *good* — uniformity, avalanche — is exactly rung 2's subject. Today's job is only the contract.

### The one-way nature (a first taste)

Look at the toy function again. Given the output `19666`, could you recover the input `"hi"`? Not really — the modulo operation throws information away every iteration. Infinitely many inputs map to `19666`; the output doesn't remember which one produced it. Hashing is **lossy compression down to a fixed size with no decompression**. This is a feature: you never planned to reconstruct the input from the fingerprint, only to compare fingerprints.

(For the toy function, a determined person could still *find some* input producing `19666` fairly easily. Making that search computationally hopeless is what "cryptographic" means, and it costs real CPU. That's rung 5. For now: hashes summarize, they don't encrypt, and hashing is not reversible in the way encryption is.)

### Superpower zero: `hash(key) % buckets`

Here is the move that turns fingerprints into the fastest data structure in your standard library.

Say you're building a phone book with an array of `N = 8` slots (call them **buckets**, numbered 0–7). For each person's name:

```
slot = hash(name) % 8
```

The `%` (modulo) maps the huge hash value onto the small range `0..7`. Determinism does the rest: `"alice"` hashes to the same value every time, so `hash("alice") % 8` is the same slot every time. Store Alice's number in that slot. When someone asks for Alice's number later, recompute the slot and jump straight there. **No search. No scanning. No sorted order. One arithmetic step, one array access.**

```mermaid
flowchart TD
    A["key: 'alice'"] --> H["hash('alice') = 3735928559"]
    B["key: 'bob'"] --> H2["hash('bob') = 1122334455"]
    C["key: 'carol'"] --> H3["hash('carol') = 987654407"]
    H --> M["3735928559 % 8 = 7"]
    H2 --> M2["1122334455 % 8 = 7"]
    H3 --> M3["987654407 % 8 = 3"]
    M --> S7["bucket 7"]
    M2 --> S7
    M3 --> S3["bucket 3"]
    subgraph Array of 8 buckets
        S0["0"] ~~~ S1["1"] ~~~ S2["2"] ~~~ S3 ~~~ S4["4"] ~~~ S5["5"] ~~~ S6["6"] ~~~ S7
    end
```

**Hash then modulo turns any key into an array index — and note that alice and bob just landed in the same bucket, which is your first collision in the wild.**

That diagram is honest on purpose: with 8 buckets and 3 keys, two keys sharing a bucket is not bad luck, it's the expected texture of hashing. What you *do* when two keys want the same bucket — chain them, probe onward, resize — is rungs 3 and 4. This rung's job is for you to believe, in your bones, that it *will* happen and *must* be planned for.

### Why collisions are inevitable: the pigeonhole principle

The pigeonhole principle is almost embarrassingly simple: **if you put more pigeons into fewer holes, some hole holds at least two pigeons.** Ten pigeons, nine holes — done, no cleverness required.

Now count the pigeons and holes for a hash function:

- **Holes (outputs):** a 64-bit hash has exactly 2⁶⁴ possible outputs. Enormous — about 1.8 × 10¹⁹ — but *finite*.
- **Pigeons (inputs):** all possible byte strings. Just the strings of length 9 bytes alone number 2⁷² — already more than 2⁶⁴. And inputs can be any length, so the input set is infinite.

Infinitely many pigeons, finitely many holes. Therefore some hole holds not just two pigeons but *infinitely many*. Every possible hash value has infinitely many inputs that map to it. Collisions aren't a defect of any particular function — they are forced by arithmetic before you've written a single line of the function. A "collision-free hash function" for arbitrary inputs is a logical impossibility, like a "largest integer."

Two consequences you should carry forward:

1. **Equal hashes do not imply equal inputs.** `h(x) == h(y)` means "maybe the same, worth checking," never "definitely the same." Any correct system that dedupes or looks up by hash either verifies the actual bytes on a fingerprint match, or uses a hash so large and so well-made that a collision is less likely than cosmic-ray-induced hardware error — and *that* engineering judgment (when is "astronomically unlikely" good enough?) is a running theme through rungs 5 and 9.
2. **Unequal hashes DO imply unequal inputs.** This direction is ironclad, courtesy of determinism: if the inputs were the same, the hashes would have been the same. Fast "definitely different" is often the whole value proposition — it's how rsync skips unchanged files and how a bloom filter (rung 6) says "definitely not here."

That asymmetry — *no* is certain, *yes* is probabilistic — is worth tattooing somewhere. It comes back on nearly every rung of this ladder.

```mermaid
flowchart TD
    Q["h(x) == h(y) ?"] -->|No| DIFF["x ≠ y. GUARANTEED.<br/>Determinism: same input would have<br/>given the same hash."]
    Q -->|Yes| MAYBE["x MAYBE equals y.<br/>Pigeonhole: different inputs<br/>can share a hash."]
    MAYBE --> V["Need certainty? Compare the<br/>actual bytes (or use a crypto-grade<br/>hash and accept negligible risk - rung 5)"]
```

**The decision rule of hashing: a hash mismatch proves difference; a hash match only licenses a closer look.**

### How likely is a collision, roughly?

You don't need the math yet (the *birthday paradox* gets its proper treatment in rung 5), but you need the qualitative shape, because it surprises everyone:

- With a tiny output space — like 8 buckets — collisions show up almost immediately. You saw one in the diagram with just 3 keys.
- With a huge output space — 2⁶⁴ or 2²⁵⁶ — a *specific* collision ("find another input that hashes like this one") is wildly unlikely by accident.
- But "*any two* of my n items collide" happens far sooner than intuition suggests, because the number of *pairs* of items grows roughly with n². In a room of people, a *shared* birthday among *some* pair appears with surprisingly few people, even though matching *your* birthday specifically stays unlikely.

The practical takeaway at this rung: collision frequency depends on how big the output space is *relative to how many things you're hashing*, and hashing a lot of things makes some collision somewhere arrive much sooner than "one in 2⁶⁴" folklore suggests. Precise numbers: rung 5.

> **Common misconception:** "A collision means the hash function is broken or badly written." No. Collisions are guaranteed by the pigeonhole principle for *every* hash function that accepts arbitrary-length input — including SHA-256, including whatever is state-of-the-art the year you read this. The quality question is never *whether* collisions exist (they do, infinitely many), but whether they're **spread out evenly** (rung 2), whether your data structure **handles them gracefully** (rungs 3–4), and whether an adversary can **manufacture them on demand** (rungs 4–5). When your hash table has two keys in one bucket, nothing has gone wrong. When your code *assumes* that can't happen — that's when something has gone wrong.

> **Common misconception (bonus):** "Hashing is a kind of encryption." It isn't. Encryption is a two-way door — anyone with the key can decrypt and recover the exact original. Hashing is a wood chipper — the output is small, fixed-size, and there is no "unhash," because the information simply isn't in there anymore. If you ever hear "we decrypt the hash," reach for your skepticism.

### Where you've already met hashes today

You've used hash functions dozens of times before lunch without noticing:

- **Your language's dictionary/map.** Python's `dict`, JavaScript's `Map` and object property lookup, Java's `HashMap`, C#'s `Dictionary`, Go's `map` — all `hash(key) % buckets` machines under the hood (rung 3 opens them up).
- **`git status` being fast, and commit IDs at all.** Git names every file snapshot and commit by the hash of its content (rung 9).
- **Download pages that list a "SHA-256 checksum."** Hash the file you downloaded; if your digest matches the published one, the bytes arrived intact.
- **"This password is incorrect."** The site never stored your password — it stored a (specially prepared) hash and compares hashes at login (rung 5).
- **Deduplication.** Cloud storage noticing that the file you "uploaded" already exists and finishing instantly.

One idea. It's everywhere.

## The workflow (copy this)

When you meet — or reach for — a hash in the wild, run this checklist. It's the rung-1 version of a discipline you'll deepen all the way up the ladder.

1. **Name the input and the output size.** What exactly is being hashed (which bytes? is `"5"` the string or the number 5?), and how many bits come out? Ambiguity about *what bytes go in* is a classic source of "same data, different hash" bugs — e.g., the same text encoded as UTF-8 vs UTF-16 hashes differently, because the bytes differ.
2. **Verify determinism across the boundary that matters.** Same process? Same machine? Across machines and years? Anything that must be stable across processes or time must use an explicitly specified function — not a language's built-in `hash()`, which several languages deliberately randomize per process (you'll learn exactly why in rung 4). Rule of thumb: language built-ins are for *in-memory, this-process* use only; anything persisted or sent over a network needs a named, versioned algorithm.
3. **Ask the collision question out loud: "What happens here when two different inputs share a hash?"** There is always an answer — "we compare the actual keys," "we chain in a bucket," "we accept a one-in-2¹²⁸ risk and document it" — and if nobody can state it, you've found a latent bug.
4. **Check the direction of your inference.** Are you using hash *mismatch* to prove difference (always safe), or hash *match* to conclude sameness (needs either byte verification or an explicit, justified risk acceptance)?
5. **Only then worry about quality and speed.** Which function, how uniform, how fast, keyed or not — those are real questions, and they're rungs 2, 4, and 5. Asking them before the four questions above is premature.

## Produce the artifact

Build the fingerprint intuition with your own hands — this takes ten minutes and permanently demystifies the topic.

Write a small script (any language) that does the following. A Python sketch:

```python
def toy_hash(data: bytes) -> int:
    h = 17
    for byte in data:
        h = (h * 31 + byte) % (2**32)
    return h

# 1. Determinism: hash the same input 5 times. Confirm identical output.
for _ in range(5):
    print(toy_hash(b"alice"))

# 2. Fixed size: hash "", "a", and "a" * 1_000_000.
#    Confirm every output fits in 32 bits regardless of input length.
for s in [b"", b"a", b"a" * 1_000_000]:
    print(len(s), toy_hash(s))

# 3. Sensitivity: hash "alice" and "alicf". Note the outputs differ.
print(toy_hash(b"alice"), toy_hash(b"alicf"))

# 4. Bucketing: map 20 names into 8 buckets with toy_hash(name) % 8.
#    Print the bucket contents. LOOK at which buckets got 2+ names.
buckets = [[] for _ in range(8)]
names = [f"user{i}".encode() for i in range(20)]
for n in names:
    buckets[toy_hash(n) % 8].append(n)
for i, b in enumerate(buckets):
    print(i, b)

# 5. Force a collision: with 20 names in 8 buckets, pigeonhole says
#    some bucket MUST hold 3+. Verify it did. Say out loud: "not a bug."
```

Then two closing observations to write down (a comment in the script is fine):

- Count how many buckets are empty vs crowded. Even a decent hash won't spread 20 items *perfectly* across 8 buckets — randomness is lumpy. (Whether the lumpiness is "fair dice" lumpy or "loaded dice" lumpy is precisely rung 2's uniformity question.)
- Try `toy_hash(b"Ab")` and `toy_hash(b"BB")` — with the multiply-by-31 scheme these two particular strings collide at the full 32-bit hash level (this is the classic Java `"Ab"`/`"BB"` collision: 65·31+98 = 66·31+66 = 2113). You've now *manufactured* a collision by hand, which is the visceral proof that they're not exotic.

**Success criterion:** you can predict, before running it, (a) that all five runs in step 1 print the same number, (b) that step 2's outputs are all the same size, and (c) that step 4 *must* have at least one bucket with 3+ names — and you can explain (c) by counting pigeons and holes.

## Pitfalls

- **Treating `h(x) == h(y)` as proof that `x == y`.** The single most common hashing bug in the wild. Dedup systems that drop distinct files, caches that serve the wrong entry. A match is an invitation to verify, not a verdict — unless you've *explicitly* decided a crypto-grade hash's collision odds are acceptable and written that decision down.
- **Persisting or transmitting a language built-in hash.** Python's `hash()` for strings differs between processes by design (seeded per run — the rationale is rung 4's HashDoS story); other runtimes make similar moves or simply don't promise stability across versions. If a hash crosses a process, machine, or version boundary, use a named algorithm with a spec.
- **Hashing "the value" without pinning down the bytes.** `hash("café")` depends on the text encoding; hashing a JSON object depends on key order and whitespace unless you canonicalize first. Same *logical* value, different *bytes*, different hash. Decide the byte representation explicitly.
- **Assuming a big output space means you'll never see any collision.** Per-pair odds and whole-dataset odds are different beasts; the birthday effect makes "some collision among my n items" arrive much sooner than 1-in-2⁶⁴ intuition suggests. Qualitatively: more items, quadratically more pairs.
- **Believing you can recover input from a hash ("decrypt the hash").** The information is gone — the modulo threw it away byte by byte. What attackers actually do is *guess-and-check*: hash candidate inputs until one matches. Making guess-and-check expensive is the password-hashing story of rung 5.
- **Confusing "hash function" with "good hash function."** Returning the first 4 bytes of the input (padded) is a hash function. So is "length of input mod 256." Both meet the contract; both are dreadful at spreading. The contract is rung 1; the craft is rung 2.

## Terms used

| Term | Meaning |
|---|---|
| **Hash function** | A deterministic function mapping arbitrary-length input to fixed-length output. |
| **Hash / hash value / hash code** | The fixed-size output for a given input. |
| **Digest** | Same as hash value; the usual word in cryptographic contexts (e.g., "SHA-256 digest"). |
| **Deterministic** | Same input always yields the same output (for a fixed function/seed). |
| **Collision** | Two different inputs producing the same hash value. Inevitable for arbitrary-length inputs. |
| **Pigeonhole principle** | If you place more items than containers, some container holds at least two items. The proof that collisions must exist. |
| **Bucket** | One slot of an array that keys are mapped into via `hash(key) % number_of_buckets`. |
| **Modulo (`%`)** | Remainder after division; folds a huge hash value into a small index range `0..N-1`. |
| **Checksum** | A hash used to detect accidental corruption of data in transit or at rest. |
| **Seed** | An extra parameter some hash functions take that changes the input→output mapping; fixed seed keeps determinism. (Details: rung 2.) |

## Going deeper

- **Knuth, *The Art of Computer Programming*, Volume 3: Sorting and Searching**, §6.4 "Hashing" — the canon. Knuth treats hashing as a *search* technique, which is the historically correct framing: the question was always "how do I find my record fast?" Dense, but the opening pages of 6.4 are readable now, at rung 1.
- Your own language's documentation for its hash primitive (`hash()` in Python, `hashCode()` in Java, `GetHashCode()` in C#): read specifically what stability it does and does *not* promise across processes and versions. The disclaimers are the education.
- Next rung (**L02 — Anatomy of a Good Hash**) picks up the question this lesson deliberately left dangling: the toy function meets the contract, so why would nobody ship it? Uniformity, avalanche, seeds, and the crypto/non-crypto split.
- If curiosity is burning about the "one-way" property, the fuller story — preimage resistance and friends — is rung 5. Resist the jump; rungs 3 and 4 build machinery you'll need there.

## Check yourself

1. State the two defining properties of a hash function (the contract, not the quality bar).
2. Using the pigeonhole principle, prove in two sentences that every hash function with fixed-size output must have collisions.
3. Your dedup system finds two files with identical 64-bit hashes. What may you safely conclude, and what must you do before deleting one of them? What if the hashes had *differed*?
4. Why does `hash(key) % 8` always send a given key to the same bucket, and which two properties of the setup does that rely on?
5. A teammate proposes storing Python's built-in `hash(username)` in the database to look users up later. Name two distinct problems with this plan.

<details><summary>Answers</summary>

1. (a) It maps input of any length to output of a fixed length; (b) it is deterministic — the same input always produces the same output.
2. A fixed-size output of n bits has exactly 2ⁿ possible values — finite. The set of possible inputs (all byte strings of any length) is infinite. Mapping infinitely many inputs onto finitely many outputs forces at least two (in fact infinitely many) inputs to share an output.
3. Matching hashes mean the files are *possibly* identical — you must compare the actual bytes (or use a crypto-grade hash with an explicit, documented acceptance of the residual risk) before deleting. If the hashes had differed, determinism guarantees the files are different — no byte comparison needed. Mismatch is proof; match is a lead.
4. Determinism makes `hash(key)` the same number every time, and `% 8` is a fixed arithmetic operation on that number — so the composite is deterministic too. It relies on the hash function being deterministic and on the bucket count staying the same (change the 8 and almost everything moves — a problem rung 8 exists to solve).
5. First, Python's string `hash()` is randomized per process by design, so the stored values won't match what a future process computes — lookups break. Second, even with a stable function, treating hash equality as identity invites collision bugs; usernames should be looked up by the username itself (or by a named, specified hash with a collision plan).

</details>

## TL;DR

- A hash function maps **any-length input to fixed-length output, deterministically**. That's the entire contract.
- The output is a **fingerprint**: it identifies data cheaply but does not contain it — there is no "unhashing."
- `hash(key) % buckets` converts any key into an **array index**, the same index every time: the seed of the hash table and half of this guide.
- **Pigeonhole principle:** infinite inputs, finite outputs ⇒ collisions are mathematically inevitable for every hash function ever made.
- Therefore: **hash mismatch proves inputs differ; hash match only means "maybe the same — verify."** No is certain, yes is probabilistic.
- Some collision among *many* items arrives far sooner than the huge output space suggests (birthday effect — quantified in rung 5).
- Language built-in hashes are for in-process use; anything **persisted or transmitted** needs a named, stable algorithm.
- Pin down the exact **bytes** being hashed (encoding, canonicalization) or "identical" data will hash differently.
- Collisions in your bucket array are normal texture, not bugs; *handling* them is rungs 3–4, *shaping* them is rung 2, *weaponizing and defending* them is rungs 4–5.
