# L04 — Multi-Leader and Leaderless Replication
> Once more than one node can accept a write, conflicts stop being failures and become a permanent design dimension: you must decide, in advance, which write wins — or how to keep both.

**Tier:** 4/10 - Many Writers | **Lesson handle:** `multi-leader-and-leaderless`

## Intuition

Everything in rungs 2 and 3 rested on one comforting fact: a single leader decides the order of writes. Every write flows through one node, so there is exactly one authoritative history, and followers merely replay it. Lag was annoying, but the *truth* was never in dispute.

This rung is about what happens when you give up that comfort — on purpose.

Why would you? Because a single leader is a single place on the planet. If your leader lives in Virginia and your user lives in Sydney, every write pays a round trip across the Pacific. If the network between Sydney and Virginia partitions, Sydney can't write *at all*, even though the Sydney datacenter is perfectly healthy. And if your "node" is a phone that goes into airplane mode, a single remote leader means the calendar app simply stops working offline.

So we let multiple nodes accept writes. Two broad shapes:

1. **Multi-leader replication** — several leaders (typically one per datacenter, or one per device), each accepting writes locally and asynchronously exchanging changes with the others.
2. **Leaderless replication** — no leader at all. Clients (or a coordinator acting on their behalf) send writes directly to several replicas, Dynamo-style.

Both buy availability and latency. Both pay the same price: **two nodes can now accept conflicting writes for the same data at the same time, and nobody was in charge of ordering them.** "Which write wins?" is no longer a bug report; it's a question your data model must answer.

The handle for this rung: *the moment two nodes can accept writes, "which write wins?" stops being a bug and becomes your data model.*

## What's actually happening

### Multi-leader replication: when it earns its complexity

Multi-leader (also called master-master or active/active) means each leader is simultaneously a leader for its local clients and a follower for the other leaders' changes. It adds real operational complexity — subtle conflict bugs, tricky interactions with autoincrement keys, triggers, and constraints — so it only makes sense in situations where a single leader genuinely can't serve:

- **Multi-datacenter operation.** One leader per datacenter. Users write to their nearest DC at local-network latency; the DCs exchange changes asynchronously in the background. A partition *between* datacenters doesn't stop writes in either one — each DC keeps operating and syncs when the link heals. Contrast the single-leader version: every write from every region crosses the WAN to the one leader DC, and an inter-DC partition takes half your users' write path down.
- **Clients with offline operation.** Your phone's calendar app is, in effect, a leader: it accepts writes while offline and syncs asynchronously when connectivity returns. Every device is a "datacenter" with an extremely unreliable link. This is multi-leader replication pushed to its extreme.
- **Collaborative editing.** Two people typing in the same document are two leaders accepting writes concurrently. Real-time collaboration is a conflict-resolution problem wearing a UI; the smaller you make the unit of change (a keystroke rather than a paragraph lock), the more concurrent and conflict-prone the writes, and the more sophisticated the merge machinery must be.

Notice the common thread: in all three, the network between writers is slow, unreliable, or intermittently absent, and forcing writes through a single distant leader would sacrifice exactly the latency or availability the product needs.

### Replication topologies

With more than two leaders, changes have to travel between them along some pattern:

- **All-to-all**: every leader sends its writes to every other leader. Most robust — no single node's failure blocks propagation between two others — but messages can arrive over different paths at different speeds, so writes may arrive at a replica in a different order than they were causally made (an update can arrive before the insert it modifies). Ordering by timestamp isn't a real fix, because clocks across nodes aren't reliably synchronized; doing this properly needs causality tracking (the version-vector idea below).
- **Circular**: each leader forwards to the next in a ring. Fewer connections, but one dead node breaks the ring until someone reconfigures it.
- **Star / tree**: one root forwards between subtrees. Same fragility at the root.

In ring and star topologies, writes pass through intermediate nodes, so replicas tag changes with the identifiers of nodes they've already passed through to avoid infinite forwarding loops.

### Write conflicts: the defining cost

The core problem, distilled: two leaders both accept a write to the same record, each acknowledges its client immediately, and only *later* — when changes are exchanged asynchronously — does anyone notice the writes conflict. Both clients were told "success." There is no take-back.

```mermaid
sequenceDiagram
    participant A as User A (DC-West)
    participant LW as Leader West
    participant LE as Leader East
    participant B as User B (DC-East)
    A->>LW: set title = "Budget v2"
    LW-->>A: OK (committed locally)
    B->>LE: set title = "Budget FINAL"
    LE-->>B: OK (committed locally)
    Note over LW,LE: async exchange, some time later
    LW->>LE: title = "Budget v2"
    LE->>LW: title = "Budget FINAL"
    Note over LW,LE: CONFLICT — both writes already acknowledged.<br/>Resolution must happen now, without either user present.
```

**Both users were told their write succeeded before either leader knew about the other's write — conflict resolution necessarily happens after the fact.**

With a single leader, the second writer would have either blocked or failed; the conflict would have been *prevented*. In multi-leader, prevention would require synchronous cross-leader coordination on every write — which throws away the entire point of having multiple leaders. So conflicts must be *detected* and *resolved* instead. Your options, roughly in ascending order of respect for your data:

**1. Avoid conflicts where possible.** Route all writes for a given record through the same leader — e.g., a user's own data always goes to their "home" datacenter. Within that record's world, replication is effectively single-leader again. This is the most practical advice in the whole area and the first thing to reach for. But it can't always be guaranteed: the home DC fails, or the user changes location, and then you're back to genuine multi-leader conflicts.

**2. Last write wins (LWW): converge by timestamp.** Give every write a timestamp; when replicas see conflicting versions, keep the one with the highest timestamp and discard the rest. Every replica applies the same rule to the same data, so they all converge to the same value — which is the property you need (convergence: all replicas must end up in the same final state). LWW is popular because it's trivially simple. It is also **silent data loss by design**: writes that were acknowledged as successful — the client was told "yes, saved" — are later thrown away, with no error, no log entry the application sees, nothing. And because the "last" in last-write-wins is decided by node clocks that are never perfectly synchronized, the discarded write isn't even reliably the earlier one. LWW is defensible when losing some concurrent writes is genuinely acceptable (e.g., a cache, or data where each key is written by only one writer). It is quietly catastrophic when users believe their saves are durable.

**3. Merge the values.** Instead of picking a winner, combine them — concatenate both titles ("Budget v2 / Budget FINAL"), take the union of two edited sets, keep both versions and flag them. This preserves data but requires the merge to make sense for the type, and a string concat rarely does.

**4. Application-level resolution.** The database detects the conflict and hands both versions to your application code — either **on write** (a conflict handler runs as soon as the conflict is detected during replication, in the background, no user present) or **on read** (the database stores all conflicting versions as siblings, and the next reader gets all of them and must resolve, like a merge conflict in version control). This is the honest option: only the application knows whether "Budget FINAL" should beat "Budget v2." It's also work you now own, and resolution code paths are notoriously under-tested because conflicts are rare in development and constant at scale.

**5. CRDTs — a nod.** Conflict-free replicated data types are data structures (counters, sets, maps, sequences) engineered so that concurrent updates *always* merge automatically and deterministically, by construction — the merge function is built into the type's mathematics rather than bolted on afterwards. They're the principled endpoint of the "merge the values" idea and the machinery under serious collaborative-editing and offline-first systems. Treat them as a pointer for now: the point at this rung is knowing they exist and *why* — because ad-hoc merge logic is hard to get right, so people built types where merge is a solved property.

> **Common misconception:** "Conflicts are an error condition — a well-built multi-leader system prevents them." No. Conflict *prevention* requires synchronous coordination between leaders on every write, which is precisely the latency/availability cost multi-leader exists to avoid. In any multi-leader or leaderless system running as designed, conflicts are *normal operation*. The design question is never "how do we stop conflicts" — it's "what happens to the losing write, and can we live with that?" If your answer is LWW, say out loud: "we will silently discard acknowledged writes," and check the room's faces.

### Leaderless replication: Dynamo style

Leaderless replication removes the leader concept entirely. Amazon's Dynamo paper popularized the design, and it lives on in Dynamo-*style* open-source systems such as Apache Cassandra and Riak (note: Amazon's DynamoDB product has a different architecture than the Dynamo paper — don't conflate them).

The mechanics:

- Data is replicated to **N** nodes (say, three).
- A client (or a coordinator node forwarding for it) sends a **write to all N replicas in parallel** and considers it successful once enough of them acknowledge.
- A **read is also sent to several replicas in parallel**, and the client may get *different* answers back — some replicas have the new value, some have an old one, because a write can succeed overall while individual replicas missed it (a node was down, or the request was lost).

That last point deserves emphasis, because it's the mental shift from everything before this rung: **a node being down does not block writes.** No failover, no promotion ceremony, no "leader election" — the write simply lands on the replicas that are up, and the missed replica catches up later. Two catch-up mechanisms exist (read repair, where stale values discovered during reads are fixed up, and anti-entropy background sync) — rung 5 treats those, along with the question of *how many* acknowledgments are enough. Here we care about a different question: with no leader ordering writes, how does anyone tell which version of a value is newest — and whether two versions even *have* a newest?

### Version vectors: concurrent vs causal

The deep issue is that "newer" is not always well-defined. Two writes can be:

- **Causally ordered**: B happened after A *and knew about A* — B read the value A wrote (or a descendant of it) before writing. B supersedes A; overwriting A is correct and loses nothing.
- **Concurrent**: neither writer knew about the other's write. Neither supersedes the other. Note that "concurrent" here is about *information flow*, not wall-clock time — two writes seconds apart are still concurrent if neither saw the other; two writes microseconds apart are causally ordered if the second read the first. Any resolution that keeps only one of two concurrent writes is discarding data.

Timestamps cannot make this distinction — they impose a total order on writes that may have no order. The tool that can is the **version vector**.

The idea, built up from one replica: the replica keeps a version number for the key, bumped on every write. When a client wants to write, it must first have read the value, and it sends back the version number it read. That tells the replica exactly what the client *knew*: the new write supersedes everything up to that version (causal — safe to overwrite) but is *concurrent* with any versions the replica assigned after it. The replica keeps concurrent versions side by side as **siblings** rather than overwriting.

With multiple replicas accepting writes, one counter isn't enough — each replica maintains its own counter, and the value carries the whole vector: one entry per replica, e.g. `{A:2, B:1, C:0}` meaning "this value reflects the first 2 writes numbered by A, the first 1 by B, none by C." Comparison is then mechanical:

```mermaid
flowchart TD
    S["Two versions of a key,<br/>with version vectors V1 and V2"] --> C{"Compare per replica:<br/>is every counter in V1 &ge; the<br/>matching counter in V2, or vice versa?"}
    C -->|"V1 &ge; V2 in every slot"| D1["V1 causally descends from V2<br/>&rarr; V1 supersedes it: keep V1, drop V2"]
    C -->|"V2 &ge; V1 in every slot"| D2["V2 supersedes V1: keep V2, drop V1"]
    C -->|"Neither dominates<br/>(V1 higher in some slots, V2 in others)"| D3["CONCURRENT writes<br/>&rarr; keep BOTH as siblings;<br/>application or merge logic resolves"]
```

**A version vector turns "which is newer?" into a per-slot comparison — and, crucially, gives you a third honest answer: neither, they're concurrent.**

Worked micro-example: `{A:2, B:1}` vs `{A:1, B:1}` — the first dominates in every slot, so it causally supersedes the second; overwrite freely. But `{A:2, B:1}` vs `{A:1, B:2}` — each is ahead in one slot. Concurrent. A system that respects your data keeps both as siblings and surfaces them; a reader later gets both, merges them (or the app does), and writes back the merged value with a vector that dominates both — collapsing the siblings.

This is what "conflict becomes your data model" means concretely: in a leaderless store used honestly, a read can return *multiple values*, and your application signs up to handle that. The classic worked example is a shopping cart: two devices concurrently add items; siblings arise; the merge is set-union, so nothing a customer added is lost. But note the wrinkle — naive union can resurrect *removed* items (one side deleted it, the other side's copy survives the union), which is why real systems record deletions as explicit markers (**tombstones**) rather than mere absence. Every one of these details is your problem the moment you chose "many writers."

### One frame for both designs

Multi-leader and leaderless look different but sit on the same tradeoff surface:

| | Single-leader (rung 2) | Multi-leader | Leaderless |
|---|---|---|---|
| Who accepts writes | One node | One node per DC / device | Any replica, client-driven |
| Write conflicts | Prevented by ordering | Detected + resolved after ack | Detected + resolved after ack |
| Ordering of writes | Total (the leader's log) | Per-leader only; cross-leader order undefined | None; causality tracked per key via version vectors |
| Node failure on write path | Failover required | Local DC unaffected; other DC's writes wait for it | No ceremony; write lands on live replicas |
| Latency for global users | WAN round trip to leader | Local-DC writes | Local writes (subject to how many acks you wait for — rung 5) |
| Typical habitat | Postgres, MySQL primary/replica | Multi-DC deployments, offline-capable apps, collaborative editors | Cassandra, Riak, Dynamo-paper lineage |

**The table's real lesson: conflict handling isn't a feature of one design — it's the tax every "many writers" design pays, and only the collection mechanism differs.**

## The workflow (copy this)

When you're evaluating (or being interviewed about) a many-writers design, walk this checklist in order:

1. **Challenge the premise.** Do you actually need multiple writers? If a single leader with read replicas meets the latency and availability requirements, stop — rungs 2–3 are vastly simpler. Multi-leader/leaderless must be *earned* by multi-region write latency, offline operation, or write availability under partition.
2. **Name the conflict domain.** For which records can two writers actually collide? Often it's narrow (shared documents yes; a user's private profile no).
3. **Avoid first.** Can you route each record's writes to one home leader and make conflicts rare-by-construction? Design that in; treat true conflicts as the exception path.
4. **Choose resolution per data type, and say the LWW sentence out loud.** For each conflict-prone field: is silent overwrite acceptable (LWW), is there a natural merge (sets, counters, max), or must the application/user decide (siblings)? If you pick LWW, explicitly state "acknowledged writes to this field can be silently discarded" and get sign-off.
5. **Decide how causality is tracked.** Timestamps (accepting clock skew and false ordering) or version vectors (accepting sibling handling in the app)? If siblings: who merges, when, and how are deletions protected (tombstones)?
6. **Trace one conflict end-to-end.** Write the sequence: two writers, both acked, changes exchanged, conflict detected *where*, resolved *by what code*, converging to *which value*, and what each original writer sees afterward. If you can't narrate this, the design isn't done.

## Produce the artifact

Build a one-page **conflict matrix** for a concrete system — do it for a real or hypothetical app you know well (a note-taking app with offline mode is ideal). A table with one row per writable field/record type:

| Field | Can conflict? (who are the two writers?) | Avoidance (home-leader routing?) | Resolution (LWW / merge / siblings) | What the losing writer experiences |
|---|---|---|---|---|
| note body | yes — same user, two devices offline | no | siblings + app merge | sees merged doc with both edits |
| note title | yes | no | LWW | may see their title replaced, silently |
| tags (set) | yes | no | merge = union + tombstones | never loses a tag they added |
| account email | barely — one user, rarely two devices | home leader = account DC | single-leader semantics | conflict ~impossible |

Then write, in two sentences under the table, the LWW confession for every row that uses it: what data gets discarded, and why that's acceptable. If you can't write the confession comfortably, change the resolution strategy. This artifact is exactly the thing to sketch on a whiteboard when a system design interview turns to multi-region writes.

## Pitfalls

- **Treating LWW as harmless because it's the default.** Several leaderless stores default to timestamp-based conflict handling. Defaults feel safe; this one silently discards acknowledged writes under concurrency, and clock skew means not even the truly-latest write reliably wins.
- **Believing timestamps establish causality.** They establish a total order over events that may be causally unrelated. Two concurrent writes get an arbitrary winner; a causally-later write can lose to an earlier one if the earlier writer's clock runs fast.
- **Confusing version vectors with wall-clock versioning.** A version vector counts *writes seen per replica*; it contains no notion of time. Its power is exactly that it can say "concurrent" where a timestamp is forced to fabricate an order.
- **Merging sets by naive union and resurrecting deleted items.** Deletion must leave a tombstone that participates in the merge, or the item you removed on one device comes back when the other device syncs.
- **Adopting multi-leader for a workload that never needed it.** If all writers are in one region and offline writes aren't a requirement, multi-leader adds conflict machinery, weird autoincrement/trigger/constraint interactions, and testing burden for nothing.
- **Assuming "no leader" means "no ordering problems."** Leaderless systems don't dodge the which-write-wins question; they relocate it into every key's version metadata and every read path.
- **Writing conflict-resolution code and never exercising it.** Conflicts are rare on a developer laptop and routine in production. If your sibling-merge path isn't tested with genuinely concurrent writes, assume it's wrong.

## Terms used

- **Multi-leader replication** — replication where several nodes accept writes, each propagating its changes to the others asynchronously (aka master-master, active/active).
- **Leaderless replication** — replication with no distinguished write node; clients send writes to multiple replicas directly (Dynamo style).
- **Replication topology** — the pattern along which multi-leader changes propagate: all-to-all, circular (ring), or star.
- **Write conflict** — two writes to the same data accepted by different nodes, neither aware of the other, both acknowledged.
- **Convergence** — the requirement that all replicas end in the same final state once they've seen the same set of writes.
- **Last write wins (LWW)** — conflict resolution that keeps the version with the highest timestamp and silently discards the rest.
- **Conflict avoidance** — routing all writes for a given record through one designated leader so conflicts can't arise for that record.
- **Siblings** — multiple concurrent versions of a value stored side by side, awaiting merge by the application or a later writer.
- **Version vector** — per-value metadata with one counter per replica, enabling the causal-vs-concurrent distinction between versions.
- **Causal (ordering)** — write B knew about write A (read it or its descendant before writing); B supersedes A.
- **Concurrent (writes)** — neither write knew about the other, regardless of wall-clock timing; neither supersedes the other.
- **Tombstone** — an explicit deletion marker kept so that merges don't resurrect removed items.
- **CRDT (conflict-free replicated data type)** — a data type whose concurrent updates merge automatically and deterministically by construction.
- **Read repair / anti-entropy** — the two catch-up mechanisms in leaderless systems (treated properly in rung 5).

## Going deeper

- Kleppmann, *Designing Data-Intensive Applications*, ch. 5 — the sections "Multi-Leader Replication" and "Leaderless Replication" are the canonical treatment this lesson compresses; the "Detecting Concurrent Writes" walkthrough (the shopping-cart example, version-number diagrams) is worth working line by line.
- DeCandia et al., "Dynamo: Amazon's Highly Available Key-value Store" (SOSP 2007) — the paper that made leaderless replication mainstream; read it for the *design reasoning* (availability over consistency for a shopping cart) as much as the mechanics.
- Shapiro et al., "Conflict-free Replicated Data Types" (2011) — the CRDT foundation paper, when the nod in this lesson becomes a genuine interest.
- Kleppmann's talks and writing on CRDTs and collaborative editing (the Automerge project) — the modern bridge from this rung to real offline-first applications.
- Next rung (L05) picks up the question this lesson deliberately deferred: *how many* replicas must acknowledge a leaderless write or answer a read for the whole scheme to hold together — quorums, and their sharp limits.

## Check yourself

1. Name the three situations where multi-leader replication earns its complexity, and state the single common thread that unites them.
2. Why can't a multi-leader system simply *prevent* write conflicts the way a single-leader system does? What would prevention cost?
3. LWW makes replicas converge — so what exactly is wrong with it? State the failure in terms of what the client was told.
4. Two versions of a key carry version vectors `{A:3, B:1}` and `{A:2, B:2}`. What is their relationship, and what should a well-behaved store do with them?
5. In a leaderless system, why is "a replica was down during the write" *not* an error — and what mental habit from single-leader systems does this break?

<details><summary>Answers</summary>

1. Multi-datacenter operation (local-latency writes, DCs survive inter-DC partitions), clients with offline operation (each device is a leader syncing later), and collaborative editing (each user's edits are concurrent local writes). Common thread: the network between writers is slow, unreliable, or intermittently absent, so forcing all writes through one distant leader would destroy the latency/availability the product requires.
2. Prevention requires ordering, and ordering requires every write to coordinate synchronously with the other leaders before acknowledging — a cross-leader (typically cross-WAN) round trip on every write. That surrenders exactly the local-latency and partition-tolerant-write benefits that justified multi-leader in the first place. So conflicts are instead detected after both writes are acknowledged, and resolved.
3. LWW discards data *silently*: both clients were told their write succeeded, then one acknowledged write is thrown away with no error. Worse, "last" is judged by node timestamps, and clock skew means the discarded write isn't even reliably the earlier one — LWW can pick a causally *older* value as the winner.
4. Neither vector dominates: A's counter is higher in the first (3 vs 2), B's is higher in the second (2 vs 1). The versions are concurrent — neither writer had seen the other's write. The store should keep both as siblings and hand both to the next reader (or a merge function); a later write that merges them carries a vector dominating both, collapsing the siblings.
5. The write is sent to all N replicas and succeeds once enough of them acknowledge; a missed replica simply catches up later (read repair / anti-entropy, rung 5). It breaks the habit of thinking a node failure on the write path demands a ceremony — failover, promotion, election. In leaderless designs there is no distinguished node whose loss matters that way.

</details>

## TL;DR

- Multi-leader = several leaders (per DC or per device) accepting writes locally, syncing asynchronously; earned only by multi-DC latency, offline clients, or collaborative editing.
- Leaderless = no leader; writes go to all N replicas in parallel, succeed with enough acks; node failure on the write path needs no failover ceremony.
- Both share the same tax: two writers can accept conflicting writes, both get acknowledged, and resolution must happen after the fact.
- Conflict avoidance (home-leader routing per record) is the first tool — it makes most records effectively single-leader.
- LWW converges by timestamp and silently discards acknowledged writes; clock skew means the loser isn't even reliably older. Use only where losing concurrent writes is explicitly acceptable.
- Better options: type-appropriate merges (union with tombstones), application-level resolution on write or on read (siblings), and CRDTs where merge is built into the data type.
- Timestamps fake an order between causally unrelated writes; version vectors (one counter per replica) distinguish "supersedes" from "concurrent" mechanically.
- Concurrent means "neither writer knew of the other," not "same instant" — the distinction is information flow, not wall-clock time.
- If a read can return siblings, handling them is part of your data model, deletions need tombstones, and the merge path needs real concurrent-write tests.
- Deferred to rung 5: how many acks/reads are enough (quorums) and the catch-up machinery (read repair, anti-entropy).
