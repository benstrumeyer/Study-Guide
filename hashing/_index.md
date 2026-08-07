# Hashing

> From "turn anything into a number" to architecting whole systems around it — collisions, tables, sketches, rings, and trees, one rung at a time.

- [Rubric](./rubric.md)
- [Concepts](./concepts.md)
- [Dictionary](./dictionary.md)
- [High-Level Lesson](./high-level-lesson.md)

## Lessons

| # | Lesson | What you get |
|---|--------|--------------|
| 1 | [What Is a Hash](./lessons/L01-what-is-a-hash.md) | Any input to a fixed-size number, deterministically — and why collisions are a law of nature, not a bug. |
| 2 | [Anatomy of a Good Hash](./lessons/L02-anatomy-of-a-good-hash.md) | Uniformity and avalanche, plus the crypto/non-crypto split that tells you which function you're allowed to use where. |
| 3 | [Hash Tables and Chaining](./lessons/L03-hash-tables-and-chaining.md) | Turn a hash into an array index for expected O(1) lookup, with chaining as the honest answer to collisions. |
| 4 | [Open Addressing and HashDoS](./lessons/L04-open-addressing-and-hashdos.md) | Probing, resizing, and keeping the hash secret so an attacker can't stampede every key onto one slot. |
| 5 | [Cryptographic Hashing and Passwords](./lessons/L05-cryptographic-hashing-and-passwords.md) | One-way functions, and why password hashing deliberately adds speed bumps. |
| 6 | [Bloom Filters](./lessons/L06-bloom-filters.md) | "Definitely not here" or "maybe here" in constant space — trading certainty for memory and winning big. |
| 7 | [Count-Min Sketch](./lessons/L07-count-min-sketch.md) | Frequency counts over unbounded streams in fixed space, with error as a knob you set at construction. |
| 8 | [Consistent and Rendezvous Hashing](./lessons/L08-consistent-and-rendezvous-hashing.md) | Why `hash(key) % N` reshuffles everything when machines change — and the schemes that move only the keys that must move. |
| 9 | [Merkle Trees and Content Addressing](./lessons/L09-merkle-trees-and-content-addressing.md) | One small root pins gigabytes: log-time proofs, free deduplication, tamper-evidence without trust. |
| 10 | [Hashing in System Design](./lessons/L10-hashing-in-system-design.md) | The architect's questions: who controls the input, what breaks on a collision, and how do you change your mind later. |
