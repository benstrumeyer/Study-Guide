# Merkle Trees and Content Addressing
> Hash the leaves, hash the hashes, and one small root pins gigabytes of data — enabling log-time proofs, free deduplication, and tamper-evidence you can verify without trusting the sender.

**Tier:** 9/10 - The Tree of Truth | **Lesson handle:** `L09-merkle-trees-and-content-addressing`

## Intuition

By rung 5 you learned that a cryptographic hash is a seal: if `SHA-256(file)` matches, the file is byte-for-byte what it was when the hash was taken. That already gives you integrity for *one* blob. But real systems don't hold one blob — they hold a million files, a database with a billion rows, a repository with twenty years of commits. Two problems appear at that scale:

1. **Verification cost.** If your only tool is "hash the whole thing," then checking whether *anything* changed means re-hashing *everything*. And proving that one specific item is included means shipping the entire dataset to the verifier.
2. **Localization.** A flat hash tells you *that* something changed, never *where*. Two replicas with one differing row out of a billion would have to compare the whole billion to find it.

The Merkle tree fixes both with one move: **hash hierarchically**. Hash each item (the leaves). Then hash pairs of those hashes together into parent hashes. Keep going until you have a single hash at the top — the **Merkle root**. Now:

- The root still seals everything, transitively. Flip one bit in any leaf and the change cascades up: that leaf's hash changes, so its parent's hash changes, and so on to the root. The seal shatters visibly.
- But because the sealing is *structured*, you can prove membership of one leaf with only the hashes along its path to the root — about log₂(n) hashes instead of n items. For a million leaves that's roughly 20 hashes, not a million.
- And two parties can *diff* their datasets by comparing roots, then descending only into the subtrees whose hashes disagree — binary search over the data itself.

The guide's handle for this rung says it exactly: **a Merkle root is a wax seal over a filing cabinet — break any page anywhere inside and the seal visibly shatters, and you can prove one page belongs without opening every drawer.**

Content addressing is the same insight rotated ninety degrees. Instead of using the hash to *check* a thing you fetched by name, you make the hash *be* the name. `store[SHA-256(bytes)] = bytes`. Now names can't lie: whatever you get back under that name either hashes to the name or it's corrupt, no trust in the storage layer required. Identical content gets identical names, so deduplication happens automatically. And since content under a given name can never legitimately change (changing the bytes changes the name), everything is immutable and infinitely cacheable. Git, IPFS, Docker layer storage, Nix, and every artifact store worth its salt are built on this.

Merkle trees and content addressing are the same idea at two zoom levels: content addressing names *one* blob by its hash; a Merkle structure names a *graph* of blobs by hashes that reference other hashes, so the top name transitively seals the whole graph.

## What's actually happening

### Building the tree

Take n data blocks. The construction:

1. Hash each block with a cryptographic hash (this rung assumes rung 5: collision resistance is load-bearing here — a non-crypto hash like xxHash would let an attacker forge a different leaf with the same hash, silently breaking the seal). These are the **leaf hashes**.
2. Concatenate adjacent pairs of hashes and hash the concatenation: `parent = H(left || right)`. If a level has an odd count, implementations either promote the odd node up a level or duplicate it — the choice matters for interoperability (Bitcoin duplicates; other systems promote), so a real spec must pin it down.
3. Repeat until one hash remains: the **Merkle root**.

```mermaid
graph TD
    ROOT["Root = H(H01 ‖ H23)"] --> H01["H01 = H(H0 ‖ H1)"]
    ROOT --> H23["H23 = H(H2 ‖ H3)"]
    H01 --> H0["H0 = H(block A)"]
    H01 --> H1["H1 = H(block B)"]
    H23 --> H2["H2 = H(block C)"]
    H23 --> H3["H3 = H(block D)"]
    H0 --> A["block A"]
    H1 --> B["block B"]
    H2 --> C["block C"]
    H3 --> D["block D"]

    style ROOT fill:#8b0000,color:#fff
```
**Every internal node seals its whole subtree, so the single root transitively seals all four blocks — change any byte anywhere and the root changes.**

### Merkle proofs: membership in log n

Suppose a verifier holds only the root (32 bytes, obtained from somewhere trusted — a signed release note, a blockchain header, a gossiped digest). A prover wants to convince the verifier that block C is in the tree. The prover sends:

- block C itself
- H3 (the sibling of C's leaf hash)
- H01 (the sibling of C's parent)

The verifier recomputes: `H2' = H(C)`, then `H23' = H(H2' || H3)`, then `Root' = H(H01 || H23')`, and checks `Root' == Root`. Three hashes of received data, compared against 32 trusted bytes, prove membership in a 4-leaf tree. In general the proof is one sibling hash per level: **O(log n) hashes** for n leaves. A billion-leaf tree needs a proof of about 30 hashes — roughly a kilobyte to prove one item out of a billion.

Why can't the prover cheat? To make a fake block C* verify, the prover would need `H(C*) ≠ H(C)` to somehow hash up to the same root — which requires finding a collision somewhere along the path. Collision resistance (rung 5) says that's computationally hopeless. The proof's security is exactly the hash function's security. One structural caveat real designs handle: the verifier must not confuse leaf hashes with internal-node hashes, or a clever prover can present an internal node as a "leaf" (a second-preimage trick). The standard fix, used by Certificate Transparency's RFC 6962 tree, is domain separation — prefix a `0x00` byte before hashing leaves and `0x01` before hashing internal nodes, so the two can never collide with each other.

### Anti-entropy: diffing two replicas

Two database replicas each build a Merkle tree over the same key range (Cassandra and DynamoDB-style stores do exactly this during repair). To synchronize:

```mermaid
sequenceDiagram
    participant A as Replica A
    participant B as Replica B
    A->>B: my root = 0x9f3a...
    B->>A: mismatch — my root = 0x1c07...
    A->>B: children of root: left=0x77e2, right=0x4bd1
    B->>A: left matches, right differs — send right's children
    A->>B: right children: 0xaa01, 0x35fc
    B->>A: 0xaa01 differs — that's key range [m..r]
    A->>B: leaf hashes for [m..r]
    B->>A: key "pumpkin" differs — send me that row
    A->>B: row for "pumpkin"
    Note over A,B: One row repaired after exchanging ~log(n) hashes,<br/>not a full dataset scan
```
**Root comparison answers "are we identical?" in one round trip; descending only into mismatched subtrees localizes the difference in O(log n) exchanges.**

If the roots match, the replicas are (up to collision resistance) identical — the comparison is done after exchanging 32 bytes. If not, each mismatching level halves the search space, like binary search but over data content. This is why the pattern is called **anti-entropy**: it cheaply detects and repairs divergence that crept in through missed writes, without streaming entire datasets past each other.

### Content-addressed storage (CAS)

A content-addressed store exposes essentially two operations:

- `put(bytes) -> hash` — store bytes, return their hash as the key.
- `get(hash) -> bytes` — return bytes, which the *client* verifies by re-hashing.

Three properties fall out for free:

1. **Integrity without trust.** The client can verify every `get` locally. The storage backend, the CDN, the mirror in another country — none of them need to be honest, only available. Corruption and tampering are both detected by the same check.
2. **Deduplication.** `put` the same bytes twice, get the same key, store one copy. Systems that chunk large files (backup tools, Docker image layers) dedupe at chunk granularity across all users of the store.
3. **Immutability and cacheability.** The content behind a hash can never change, so caches never need invalidation logic for CAS objects — cache forever, evict only for space. (Compare rung 3-4's hash tables, where the whole game was handling mutation; here mutation is defined away.)

The cost is equally structural: **you lose mutable names**. Nothing in a pure CAS can mean "the latest version." Every real content-addressed system therefore adds a thin mutable layer of human-friendly pointers on top — and that layer is where trust and access control concentrate.

### The canonical example: git's object model

Git is a content-addressed store (under `.git/objects/`) plus a Merkle DAG plus a tiny mutable pointer layer (refs). The object types:

- **blob** — file contents, stored under the hash of those contents. Two identical files in different directories, or across the entire history, are one blob.
- **tree** — a directory listing: (mode, name, hash) entries pointing at blobs and other trees. Its own hash therefore changes if any file or subdirectory anywhere beneath it changes.
- **commit** — metadata (author, message, timestamp) plus the hash of the root tree plus the hash(es) of parent commit(s).

```mermaid
graph TD
    REF["ref: main (mutable pointer)"] --> C2
    C2["commit 9e1f...<br/>tree: 5ba2, parent: 41c7"] --> T2["tree 5ba2 (root dir)"]
    C2 --> C1["commit 41c7...<br/>tree: 88d0, parent: ..."]
    T2 --> B1["blob a1b2 — README.md"]
    T2 --> T3["tree c3d4 — src/"]
    T3 --> B2["blob e5f6 — main.py"]
    C1 --> T1["tree 88d0 (old root dir)"]
    T1 --> B1

    style REF fill:#1e5631,color:#fff
    style C2 fill:#8b0000,color:#fff
```
**A commit hash transitively seals the entire tree of files and the entire chain of ancestor commits; the only mutable thing in git is the ref pointing at a commit.**

Because a commit references its parent *by hash*, and that parent references *its* parent by hash, a single commit hash seals all of history behind it. You cannot alter a file in a commit from three years ago without changing that commit's tree hash, hence that commit's hash, hence every descendant commit's hash — which is exactly why "rewriting history" in git means minting entirely new commits and force-moving the ref. When two people compare a 40-character commit hash and it matches, they have compared their complete histories. That's a Merkle proof of equality, done in one glance. (Note git's structure is a DAG, not a strict binary tree — merges give commits two parents, trees have arbitrary fan-out. "Merkle tree" colloquially covers any hash-linked structure where parents hash their children.)

Git historically used SHA-1 here, which is why the SHAttered collision attack (2017, the first public SHA-1 collision) mattered: a collision is precisely the thing that lets two different objects share a name in a CAS. Git added collision-detection hardening and built a SHA-256 object-format migration path — a live illustration of rung 10's "how do I change my mind later" question.

### Certificate transparency

Certificate Transparency (CT) logs are the highest-stakes public Merkle deployment. The problem: any of the world's certificate authorities can issue a certificate for any domain, and a compromised or coerced CA could issue a rogue certificate for `google.com` that nobody notices. CT's fix: require every issued certificate to be appended to public, append-only logs, structured as Merkle trees (RFC 6962). The tree structure enables two proof types:

- **Inclusion proof**: log n hashes proving a specific certificate is in the log — so a browser can demand evidence that the cert it's being shown is publicly recorded, where the domain owner's monitoring can find it.
- **Consistency proof**: a compact proof that the tree with today's root is an *append-only extension* of the tree with last week's root — the log operator hasn't retroactively deleted or altered entries. This is the part flat hashing simply cannot do: it proves a relationship between two versions of a dataset without replaying either.

The design lesson generalizes: Merkle trees let you build systems that are **verifiable rather than trusted**. Auditors keep the log honest with hash comparisons instead of privileged access.

### When each shape applies

| You need | Reach for | Why |
|---|---|---|
| Verify one downloaded blob | Plain hash digest | No structure needed; publish the digest over a trusted channel |
| Prove one item belongs to a big set, cheaply | Merkle tree + inclusion proof | O(log n) proof vs shipping the set |
| Find where two replicas differ | Merkle tree diff (anti-entropy) | O(log n) descent vs full scan |
| Dedup + integrity + immutable caching | Content-addressed storage | The name *is* the check |
| Prove a log wasn't retroactively edited | Append-only Merkle log (CT-style) | Consistency proofs between roots |
| Probabilistic "is it maybe there" in RAM | Bloom filter (rung 6) | Different problem: approximate membership, no proofs, no adversary |

**Match the tool to the question: digests answer "is this blob intact," trees answer "is this item in the set / where do we differ," CAS answers "what is this thing's true name."**

> **Common misconception:** "The Merkle root is stored with the data, so I can verify the data against it." No — a root stored *alongside* the data proves nothing, because whoever tampered with the data can recompute and overwrite the root in the same motion. The root's power comes entirely from arriving via a channel the attacker doesn't control: a GPG-signed release, a TLS-served digest from the vendor's own site, a blockchain header, a value you wrote down yesterday. Merkle structures *compress* trust — from "trust these gigabytes" down to "trust these 32 bytes" — they do not *create* it. Deciding how those 32 bytes get to the verifier trustworthily is the actual design problem, and it's outside the tree.

## The workflow (copy this)

When a design smells like it wants hash-structured integrity, walk this sequence:

1. **Name the verifier and the trust anchor.** Who checks, and what small trusted value do they start with? If you can't identify a trustworthy channel for the root/name, stop — the tree adds machinery, not security.
2. **Pick the question being answered.** Whole-blob intact → flat digest. Membership proofs → Merkle tree. Replica diff → Merkle tree over key ranges. Storage naming/dedup → CAS. Append-only audit → CT-style log with consistency proofs.
3. **Choose the hash from the crypto family.** SHA-256 is the boring, correct default. Never a non-crypto hash: the entire construction assumes an adversary cannot find collisions. (Threat rule from rung 10 applies: if inputs are attacker-influenced and something breaks on collision — and here everything breaks on collision — the hash must be cryptographic.)
4. **Pin the encoding.** Exactly what bytes go into each hash: leaf serialization, child-hash concatenation order, odd-node rule, and domain-separation prefixes for leaf vs internal nodes. Two implementations that disagree on any of these compute different roots over identical data. Write it down like a wire protocol, because it is one.
5. **Decide chunking (for CAS/large blobs).** Whole-file hashing is simplest; fixed-size chunks enable partial fetch and dedup; content-defined chunking (splitting at boundaries derived from the data itself) keeps dedup working when bytes are inserted mid-file, at the cost of complexity. Choose the simplest one that meets the dedup/partial-access requirement.
6. **Design the mutable pointer layer.** Content addresses are immutable, but users need "latest." Add explicit refs/tags/manifests that map human names to hashes — and recognize that authenticating *this layer* (signing refs, access-controlling updates) is where the remaining trust lives.
7. **Plan the hash migration before you need it.** Prefix or version your address format from day one so a future hash change (the git SHA-1 lesson) is an upgrade, not an excavation.

## Produce the artifact

Build a working Merkle tree with inclusion proofs — about 60 lines of Python, no dependencies. This is the artifact: run it, break a leaf, watch the proof fail.

```python
import hashlib

def h(data: bytes) -> bytes:
    return hashlib.sha256(data).digest()

# Domain separation: leaves and internal nodes must never collide.
def leaf_hash(data: bytes) -> bytes:
    return h(b"\x00" + data)

def node_hash(left: bytes, right: bytes) -> bytes:
    return h(b"\x01" + left + right)

def build_tree(blocks: list[bytes]) -> list[list[bytes]]:
    """Returns levels[0]=leaf hashes ... levels[-1]=[root]."""
    assert blocks, "empty tree undefined here"
    levels = [[leaf_hash(b) for b in blocks]]
    while len(levels[-1]) > 1:
        cur, nxt = levels[-1], []
        for i in range(0, len(cur), 2):
            if i + 1 < len(cur):
                nxt.append(node_hash(cur[i], cur[i + 1]))
            else:
                nxt.append(cur[i])          # odd node: promote
        levels.append(nxt)
    return levels

def prove(levels: list[list[bytes]], index: int) -> list[tuple[bytes, str]]:
    """Sibling hashes bottom-up, each tagged 'L' or 'R' (sibling's side)."""
    proof = []
    for level in levels[:-1]:
        sib = index ^ 1                     # sibling flips the low bit
        if sib < len(level):
            side = "L" if sib < index else "R"
            proof.append((level[sib], side))
        index //= 2
    return proof

def verify(root: bytes, block: bytes, proof: list[tuple[bytes, str]]) -> bool:
    acc = leaf_hash(block)
    for sib, side in proof:
        acc = node_hash(sib, acc) if side == "L" else node_hash(acc, sib)
    return acc == root

blocks = [f"block-{i}".encode() for i in range(9)]   # 9 = odd sizes exercised
levels = build_tree(blocks)
root = levels[-1][0]

for i, blk in enumerate(blocks):
    assert verify(root, blk, prove(levels, i)), i
print("all inclusion proofs verify; root =", root.hex()[:16], "...")

# Tamper: proof for block 3 must NOT verify a forged block 3.
assert not verify(root, b"block-3-EVIL", prove(levels, 3))
print("forged block correctly rejected")

# Locality: change one block, see how few internal hashes change.
blocks2 = blocks.copy()
blocks2[3] = b"block-3-changed"
levels2 = build_tree(blocks2)
changed = sum(a != b for lvl, lvl2 in zip(levels, levels2) for a, b in zip(lvl, lvl2))
total = sum(len(lvl) for lvl in levels)
print(f"one leaf edit changed {changed} of {total} hashes (the root path only)")
```

Run it. Then extend it in whichever direction matches your interest: (a) a toy CAS — a dict keyed by `leaf_hash`, with `get` verifying on read; (b) the anti-entropy game — build trees over two dicts differing in one key and count the comparisons your descent needs; (c) a consistency proof between the 9-block tree and a 12-block extension of it. Any one of these cements the rung.

## Pitfalls

- **Using a non-cryptographic hash.** xxHash-based "Merkle trees" are fine for accidental-corruption detection on data no adversary touches (some storage systems do this deliberately), but they provide zero tamper-evidence. If the threat model includes an adversary, collisions are findable and the seal is theater.
- **Missing domain separation.** Hashing leaves and internal nodes the same way lets an attacker present a 64-byte internal node as a "leaf," yielding bogus inclusion proofs. Prefix bytes (RFC 6962's `0x00`/`0x01`) cost nothing; omitting them is a known CVE pattern in real implementations.
- **Trusting a root that traveled with the data.** Covered in the misconception above — the root must arrive out-of-band or signed. A checksum file sitting in the same directory as the download, served by the same mirror, verifies nothing against tampering (only against transfer corruption).
- **Unpinned tree-shape rules.** Odd-node handling, concatenation order, leaf serialization: any ambiguity means two correct implementations disagree on the root. Treat the tree definition as a frozen wire format.
- **Forgetting the mutable layer is the weak point.** Attackers who can't forge content can still move pointers: serving an *old, genuinely-signed* vulnerable version is a freshness attack, not an integrity attack. CAS gives you authenticity of content, not currency of pointer — add expiry/signatures/monitoring on refs.
- **Hashing huge files as single blobs.** Kills partial fetch, resumable transfer, and dedup granularity. Chunk first, Merkle the chunks (this is how BitTorrent verifies pieces independently and how backup tools dedup across versions).
- **Assuming immutability means garbage-free.** In a CAS nothing overwrites, so unreferenced objects accumulate. You need reachability-based GC from the ref layer (git's `gc` walking from refs is the model) — plan it, because "disk is full of orphaned blobs" is the classic CAS operational surprise.

## Terms used

- **Merkle tree** — a tree where each leaf is the hash of a data block and each internal node is the hash of its children's hashes; the root seals all leaves.
- **Merkle root** — the single top hash; 32 bytes (for SHA-256) that transitively commit to the entire dataset.
- **Inclusion (Merkle) proof** — the sibling hashes along one leaf's path to the root; lets a verifier holding only the root confirm the leaf's membership in O(log n).
- **Consistency proof** — a compact proof that one Merkle tree is an append-only extension of an earlier one (Certificate Transparency's second proof type).
- **Anti-entropy** — replica-repair by comparing Merkle roots and descending into mismatched subtrees to localize and fix divergence.
- **Content-addressed storage (CAS)** — storage where the key for a blob is the hash of its bytes; names are self-verifying and content is immutable.
- **Merkle DAG** — the generalization to directed acyclic graphs of hash-linked objects (git commits/trees/blobs; IPFS objects).
- **Domain separation** — distinct hash-input prefixes for different node types so leaves and internal nodes can never be confused.
- **Content-defined chunking** — splitting a stream at boundaries computed from content (not fixed offsets), so insertions shift few chunk boundaries and dedup survives edits.
- **Ref / pointer layer** — the thin mutable mapping from human names to content hashes (git branches, image tags); the locus of remaining trust in a CAS system.

## Going deeper

- Ralph Merkle's original construction appears in his 1979 dissertation and the 1987 paper "A Digital Signature Based on a Conventional Encryption Function" — the tree was invented to make many one-time signatures verifiable from one public value.
- RFC 6962 (Certificate Transparency) — the most readable production Merkle spec: leaf/node domain separation, inclusion proofs, consistency proofs, all with worked structure.
- The *Pro Git* book, chapter "Git Internals — Git Objects" — build blobs, trees, and commits by hand with `git hash-object` and `git cat-file`; the fastest route from theory to fingertips.
- The Dynamo paper (DeCandia et al., 2007) — Section 4.7 covers Merkle-tree anti-entropy between replicas; Cassandra's repair inherits the design.
- IPFS docs on Merkle DAGs and CIDs — content addressing generalized to a global namespace, including multihash-prefixed addresses (their answer to the hash-migration problem).
- Rung 10 next: with tables, sketches, rings, and trees all in hand, the final rung is pure judgment — which structure, under whose threat model, with what migration path.

## Check yourself

1. A verifier holds a trusted 32-byte Merkle root for a tree of one million leaves. Roughly how much data must a prover send to prove one leaf is included, and what property of the hash function makes the proof unforgeable?
2. Why can two git users compare a single commit hash and conclude their entire repository histories are identical?
3. Two database replicas hold a billion keys each, one key differs. Sketch how Merkle-tree anti-entropy finds it, and give the rough number of hash-exchange rounds.
4. Your team proposes storing each file's Merkle root in the same database row as the file, "so we can verify integrity." What's wrong, and what would fix it?
5. In a content-addressed store, what class of attack remains possible even though no attacker can forge content under a given hash?

<details><summary>Answers</summary>

1. About log₂(1,000,000) ≈ 20 sibling hashes plus the leaf itself — roughly a kilobyte. Unforgeability rests on collision resistance: forging a different leaf that verifies would require finding a hash collision somewhere on the path to the root.
2. A commit hash covers the commit's metadata, its root tree hash, and its parent commit hash(es). Each of those in turn hashes *their* children, recursively, so the commit hash transitively commits to every file and every ancestor commit. Equal hashes → (up to collision resistance) equal histories.
3. Each replica builds a Merkle tree over its key range. They compare roots (differ), then compare the children of the mismatched node, descending only into subtrees whose hashes disagree. Each round halves the candidate range, so about log₂(10⁹) ≈ 30 rounds of small hash exchanges localize the single divergent key — no full scan.
4. An attacker (or bug) that can alter the file can recompute and overwrite the adjacent root in the same operation, so verification passes trivially. The root must be anchored outside the attacker's reach: signed, stored in a separately-controlled system, or delivered out-of-band. The tree compresses trust to 32 bytes; those bytes still need a trustworthy channel.
5. Freshness/rollback attacks on the mutable pointer layer: serving an old-but-genuine object (e.g., a previously signed vulnerable release) or moving a ref to point somewhere stale. Content authenticity is guaranteed; pointer currency is not — refs need their own signing, expiry, or monitoring.

</details>

## TL;DR

- Hash the leaves, hash the hashes: one Merkle root transitively seals arbitrarily large datasets into 32 bytes.
- Inclusion proofs cost O(log n) sibling hashes — prove one item out of a billion with ~30 hashes.
- Anti-entropy repair: compare roots, descend only into mismatched subtrees; divergence is localized in log rounds, not full scans.
- Content addressing makes the hash the *name*: self-verifying fetches, automatic dedup, immutable infinitely-cacheable objects.
- Git = CAS + Merkle DAG + mutable refs; a commit hash seals all files and all history behind it.
- Certificate Transparency adds consistency proofs: cryptographic evidence a log is append-only between two roots.
- The hash must be cryptographic (SHA-256 default) — the whole construction dies if collisions are findable.
- Domain-separate leaf vs internal hashes, and pin every encoding rule; the tree definition is a wire format.
- The root only compresses trust — it must reach the verifier via a channel the attacker doesn't control.
- Immutable content still needs a mutable name layer (refs/tags), and that layer is where the remaining trust and the freshness attacks live.
