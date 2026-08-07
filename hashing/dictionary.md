---
tags: [hashing, data-structures, distributed-systems, security, dictionary]
---

# Hashing — Dictionary

Every technical term used in the CONCEPTS ladder and its lessons, defined in plain English. Alphabetized.

**anti-entropy repair** — A background process in distributed databases where replicas compare Merkle tree roots and descend only into subtrees whose hashes differ, so they sync just the data that actually diverged instead of everything.

**Argon2** — A modern password-hashing function that is deliberately slow and memory-hard, making large-scale password cracking expensive even on GPUs. Winner of the Password Hashing Competition and the current default recommendation.

**avalanche effect** — The property that flipping a single bit of the input changes roughly half the bits of the output. It's what makes similar inputs produce wildly different hashes.

**bcrypt** — A deliberately slow password-hashing function with a built-in salt and a tunable cost factor, designed so hashing gets slower as hardware gets faster. Older than Argon2 but still respectable.

**birthday paradox** — The counterintuitive fact that collisions among random values become likely after only about the square root of the number of possible values. For hashes, it means an n-bit hash gives only n/2 bits of collision resistance.

**bloom filter** — A compact probabilistic set: a bit array plus k hash functions that answers membership queries with "definitely not present" or "maybe present." False positives are possible; false negatives are not.

**bucket** — One slot in a hash table's underlying array. A key's hash determines which bucket it belongs to.

**checksum** — A small hash-like value computed over data to detect accidental corruption in transit or at rest. Detects mistakes, not malice — an attacker can recompute a plain checksum after tampering.

**clustering (primary clustering)** — In linear probing, the tendency of occupied slots to form long contiguous runs, because any key hashing into a run must probe to its end. Clusters grow and merge, degrading performance.

**collision** — Two different inputs producing the same hash output. Inevitable by the pigeonhole principle whenever inputs outnumber possible outputs.

**collision resistance** — The cryptographic property that it is computationally infeasible to find *any* two inputs with the same hash. The strongest of the three classic hash-security properties, and the first to fall when a hash weakens.

**consistent hashing** — A sharding scheme (Karger et al.) that places both keys and nodes on a conceptual ring; each key belongs to the next node clockwise. Adding or removing a node moves only about 1/N of the keys instead of nearly all of them.

**content-addressed storage** — Storing data under a name that *is* the hash of its bytes. Identical content dedupes automatically, any corruption changes the name, and cached copies can be trusted forever.

**count-min sketch** — A grid of counters indexed by independent hash functions, used to estimate item frequencies in a stream. You read the minimum across rows; errors are always overestimates, never undercounts.

**counting bloom filter** — A bloom filter variant that replaces each bit with a small counter, making deletion possible at the cost of several times more memory.

**cryptographic hash function** — A hash function designed so that reversing it or finding collisions is computationally infeasible (preimage, second-preimage, and collision resistance). SHA-2 is the workhorse example.

**digest** — The output of a hash function; the fixed-size fingerprint itself. "SHA-256 digest" means the 256-bit result.

**double hashing** — An open-addressing scheme where a second hash function determines the probe step size, so different keys that collide follow different probe sequences. Avoids the clustering of linear probing.

**false positive rate** — For a bloom filter, the probability that the filter says "maybe present" for an item that was never added. Tunable by trading off bits per element and number of hash functions.

**hash function** — A deterministic function that maps input of any size to a fixed-size output. The single idea underneath every structure in this guide.

**hash table** — A data structure that uses a hash function to map keys to array buckets, giving expected O(1) lookup, insert, and delete. What your language's dict/map/HashMap is.

**HashDoS** — A denial-of-service attack where an attacker submits keys crafted to all collide, degrading a hash table from O(1) to O(n) per operation. Defeated by keyed, per-process-seeded hashing (SipHash).

**heavy hitters** — The items in a stream whose frequency exceeds some threshold — the "top-k most common" problem. A classic use case for count-min sketch.

**HMAC** — A construction that combines a cryptographic hash with a secret key to produce a message authentication code, proving both integrity and that the sender knew the key. Safe against length-extension issues that naive hash(key + message) suffers.

**HyperLogLog** — A sketch that estimates the number of *distinct* elements in a stream using a few kilobytes, by tracking the maximum run of leading zero bits seen in hashed values. Third sibling to bloom filters and count-min sketch.

**linear probing** — The simplest open-addressing strategy: on collision, try the next slot, then the next, until a free one is found. Cache-friendly but prone to primary clustering.

**load factor** — The ratio of stored entries to buckets in a hash table. The table's health metric: as it rises, collisions and probe lengths grow, so tables resize when it crosses a threshold.

**MD5** — A once-standard cryptographic hash that is now thoroughly broken for collision resistance — attackers can manufacture colliding inputs cheaply. The canonical cautionary tale; fine for nothing security-related.

**memory-hard function** — A function designed to require large amounts of RAM to compute, so that specialized cracking hardware (GPUs, ASICs) gains little advantage over ordinary machines. Argon2 is the standard example.

**Merkle proof** — A proof that one leaf belongs to a Merkle tree, consisting of the sibling hashes along the path from leaf to root — O(log n) hashes instead of the whole dataset.

**Merkle tree** — A tree where each leaf is a hash of data and each internal node is a hash of its children, so a single root hash pins the entire contents. Change any byte anywhere and the root changes.

**mod-N sharding** — Assigning a key to a machine via `hash(key) % N`. Simple, but changing N remaps almost every key — the problem consistent hashing exists to solve.

**non-cryptographic hash function** — A hash function optimized for speed and distribution quality rather than resistance to attackers. Fine for hash tables and checksumming trusted data; wrong whenever an adversary controls inputs.

**open addressing** — A collision strategy where all entries live directly in the table array; on collision you probe other slots by some rule (linear, quadratic, double hashing) until you find room.

**pigeonhole principle** — If you put more items into fewer boxes, some box holds at least two. It's the one-line proof that hash collisions are mathematically inevitable, not an implementation flaw.

**preimage resistance** — The property that given a hash output, it is computationally infeasible to find *any* input that produces it. The "one-way street" of one-way functions.

**quadratic probing** — Open addressing where probe offsets grow quadratically (1, 4, 9, ...), spreading colliding keys out and reducing the primary clustering of linear probing.

**rehash** — Rebuilding a hash table into a new, larger array by recomputing every key's bucket. Happens when the load factor crosses its threshold; expensive per event but amortized O(1) per insert.

**rendezvous hashing (highest-random-weight)** — A sharding scheme where each key is scored against every node via `hash(key, node)` and assigned to the highest scorer. Same minimal-movement property as consistent hashing, no ring or virtual nodes needed.

**Robin Hood hashing** — An open-addressing refinement that, on insert, lets a key steal the slot of an existing entry that is closer to its home bucket ("rich"), evening out probe distances across the table.

**salt** — A random value stored alongside a password hash and mixed into the hashing, so identical passwords hash differently and precomputed cracking tables (rainbow tables) are useless.

**second-preimage resistance** — Given a specific input, the infeasibility of finding a *different* input with the same hash. Distinct from collision resistance, where the attacker gets to choose both inputs.

**seed** — An extra value mixed into a hash function so the same key hashes differently across seeds. Per-process random seeds are how languages defend hash tables against HashDoS.

**separate chaining** — A collision strategy where each bucket holds a linked list (or small array) of all entries that hashed there. Simple, tolerant of high load factors, but pointer-chasing hurts cache performance.

**SHA-2** — The current-standard family of cryptographic hash functions (SHA-256, SHA-512). Unbroken, ubiquitous, and the right default when you need a cryptographic hash — but never on its own for passwords.

**sharding** — Splitting data or load across multiple machines, typically by hashing a key to pick the machine. The problem that consistent and rendezvous hashing solve well and mod-N solves badly.

**SipHash** — A fast *keyed* hash function designed for hash tables that face attacker-controlled input. With a secret per-process key, attackers can't predict collisions — the standard HashDoS defense in modern language runtimes.

**tombstone** — A marker left in an open-addressing table when an entry is deleted, so probe sequences that passed through the slot still find keys beyond it. Accumulated tombstones degrade the table until a rehash cleans them out.

**uniformity** — The property that a hash function spreads outputs evenly across its range, so no bucket is systematically favored. With uniformity, expected chain and probe lengths stay short.

**virtual nodes (vnodes)** — Placing each physical machine at many points on a consistent-hashing ring instead of one, smoothing out load imbalance and letting heterogeneous machines take proportional shares.

**xxHash** — A very fast non-cryptographic hash function, popular for checksumming and hash tables over trusted input. Unkeyed, so not a HashDoS defense — that's SipHash's job.
