# Offline, Sync, and Architect Judgment
> Offline is a reconnect gap with no upper bound — and the point where you must decide whether to build any of this at all.

**Tier:** 10/10 - Offline and Judgment | **Lesson handle:** `offline-sync-and-judgment`

## Intuition

Every lesson in this ladder up to now assumed the gap was short. Lesson 7 handled a 30-second tunnel outage: reconnect, diff versions, replay or resnapshot, rebase pending edits. The client was offline for a little while, but it knew it, the server knew it, and both sides expected the reunion.

Offline breaks that assumption in three ways at once. The gap isn't 30 seconds, it's unbounded — could be a subway tunnel, could be three days in a cabin with no signal. The client can't just buffer and wait; a person is using the app *right now* with no network, and it has to work anyway, which means every mutation has to apply locally with zero server round-trip, not just optimistically-pending-confirmation like lesson 5, but confidently-final-until-proven-otherwise. And the reconciliation problem multiplies: instead of one client rejoining after a short gap, you might have three people who each edited the same document offline for a day, and now all three come back online within the same minute.

So offline isn't a new problem. It's the reconnect problem (lesson 7) stretched to its breaking point, forcing you to actually use the conflict-resolution machinery from lesson 6 instead of getting away with LWW. And underneath all of that sits the real subject of this closing lesson: most of what you've learned in this ladder is expensive to build and operate. The last section is about knowing when to pay that cost, when to buy it off a vendor, and when to not build realtime at all.

## What's actually happening

**Offline as reconnect with the timer removed.** In lesson 7, "detect the gap" meant comparing a last-known version number against the server's current version on reconnect. Offline doesn't change that mechanism — it changes the *shape* of what happened during the gap. In a 30-second outage, the client almost certainly made zero or one edits. After a day offline, the client may have made hundreds, across multiple documents, while the server (and other collaborators) made hundreds more. The catch-up delta from lesson 7 might now be enormous, or the server might reasonably refuse to keep a delta log going back that far and force a full resnapshot instead. The judgment call — replay delta vs. fetch snapshot — that lesson 7 introduced as an optimization now becomes closer to a hard requirement past some outage length.

**Local-first storage.** A client that's merely optimistic (lesson 5) still treats the server as the source of truth it's racing to confirm against. A client built for offline treats its own local store as authoritative *for the user's own experience* — reads and writes go to a local database (IndexedDB, SQLite, a CRDT document store) with no network involved, full stop. The server becomes a sync target the local store reconciles with when it can, not a gate the local store waits on. This is the architectural shift: optimistic-with-reconciliation says "assume yes, correct if wrong"; local-first says "the local copy simply is the document, and syncing is a background concern."

**Queued mutations.** Every offline write goes into a durable, ordered outbox on the client — not just an in-memory in-flight buffer (lesson 5's pending list lived in memory and assumed reconnection within seconds). This queue has to survive app restarts and device reboots, because "offline" might outlast the browser tab. When connectivity returns, the queue drains in order, and each queued mutation needs the same idempotency guarantee lesson 7 required for replayed deltas: if the client sends a mutation twice because a send was interrupted mid-flight, applying it twice must not double-apply the effect.

**Tombstones.** Deletion is the sharp edge of offline sync. If client A deletes a document while offline, and client B edits that same document while *also* offline, what happens when both reconnect? If deletion just removes the record, there's nothing left to merge against — B's edit resurrects a document A thought was gone, or B's edit is silently dropped with no explanation. Tombstones solve this by turning delete into a write: instead of removing the record, you mark it deleted (with a timestamp/version) and keep it around. Now deletion participates in conflict resolution like any other edit — a later edit can "win" over a tombstone (undeleting), or the tombstone can win and the edit is discarded, but either way it's a resolvable conflict instead of data silently vanishing. The cost is that tombstones accumulate and need eventual garbage collection once you're confident no client is still holding a stale pre-tombstone view.

**CRDTs as the offline enabler.** Lesson 6 introduced CRDTs as one of three qualitative families for making concurrent edits converge, alongside LWW and OT. Here's why CRDTs specifically matter for offline: OT's transformation math is defined relative to *the server's total order of operations* — it assumes a central authority is available to sequence operations as they arrive, which is exactly what's missing for a client that's been disconnected for a day. LWW technically still works offline (every write carries a timestamp, latest wins), but it silently discards whichever offline client loses the timestamp race — fine for a presence flag, unacceptable for a day of someone's document edits. CRDTs are designed to merge correctly *without* a central sequencer: any two states, merged in any order, converge to the same result, which is precisely the guarantee you need when clients might reconnect in any order, any combination, after any gap length. That's not a coincidence — CRDTs were largely developed *for* this problem. They're not free (metadata overhead, and "converges" doesn't always mean "converges to what the user wanted" — see the pitfalls below), but they're the family that doesn't require a reachable authority to do its job.

```mermaid
flowchart TD
    A["Client goes offline"] --> B["Mutations write to local-first store + durable outbox queue"]
    B --> C{"Still offline?"}
    C -->|"yes"| B
    C -->|"reconnects"| D["Compare local version vs server version"]
    D --> E{"Gap small & delta log covers it?"}
    E -->|"yes"| F["Replay delta (lesson 7 path)"]
    E -->|"no — gap too large / concurrent offline edits"| G["Fetch snapshot + merge via CRDT / resolve tombstones"]
    F --> H["Drain outbox idempotently, rebase any still-pending local edits"]
    G --> H
    H --> I["Client and server converge"]
```
**Takeaway: offline is reconnect (lesson 7) with an unbounded gap, which forces snapshot-and-merge instead of simple delta-replay, and makes CRDT-style convergence the only family that doesn't need a reachable authority to do it.**

**The judgment layer.** Everything above costs engineering time and ongoing operational complexity: a local-first store, a durable queue, tombstone bookkeeping, a merge strategy that actually converges, a pub/sub backplane for fan-out at scale (lesson 9), presence heartbeats, awareness throttling. None of it is free, and a working senior/staff-level instinct is to ask, before building any of it, whether the product actually needs it — and if it does, whether you should build it or buy it.

Three questions drive that call:

1. **Do multiple people need to see each other's changes live, or is "last save wins, refresh to see updates" good enough?** A shared settings page that two admins might both edit within the same week doesn't need presence, cursors, or CRDTs — it needs a version check on save and a "someone else changed this, reload?" prompt. That's request/response with an optimistic-concurrency check, not a realtime session at all. Realtime infrastructure solves a problem — concurrent, simultaneous, visible collaboration — that a lot of "collaborative" features don't actually have.
2. **If it does need realtime, does it need to be *built*, or can it be *bought*?** Presence, awareness, fan-out, and even CRDT sync are now well-served by managed platforms (sync engines, realtime backends-as-a-service, hosted pub/sub). Building your own room server, subscription registry, and reconnect/resync pipeline is a multi-month investment that only pays off if realtime collaboration is close to your product's core differentiator, or if you have requirements (data residency, offline guarantees, cost at your specific scale, a conflict model the vendor doesn't support) that a vendor genuinely can't meet. If collaboration is a supporting feature, not the product, buying is usually the right call — you're trading a recurring bill for months of engineering time and an ongoing on-call burden.
3. **If it needs to be built, does it need to go all the way to CRDTs and offline-first, or does "optimistic edits + reconnect resync" (lessons 5 and 7) cover the real usage pattern?** Full offline support with local-first storage and CRDT merge is expensive relative to "handle brief network drops gracefully." Most products with realtime collaboration never need true offline editing — they need to survive a spotty coffee-shop wifi connection, which lesson 7's reconnect-and-resync pattern already covers. Reach for tombstones and CRDT merge only when users genuinely go offline for extended periods *and* keep editing while they're gone — field work, travel, intermittent connectivity by design, not just "the wifi hiccuped."

```mermaid
flowchart TD
    A["Does the feature need concurrent, simultaneous visibility into others' changes?"] -->|"no"| B["Request/response + optimistic-concurrency check. No realtime layer needed."]
    A -->|"yes"| C["Is realtime collaboration close to the product's core differentiator?"]
    C -->|"no — supporting feature"| D["Buy: managed sync engine / realtime backend / hosted pub-sub"]
    C -->|"yes — it IS the product"| E["Do users edit for extended periods with no connectivity at all?"]
    E -->|"no — just flaky wifi"| F["Build: presence + awareness + optimistic edits + reconnect/resync (lessons 2,3,5,7)"]
    E -->|"yes — real offline use"| G["Build: local-first store + queued mutations + tombstones + CRDT merge"]
```
**Takeaway: most "collaborative" features don't need the full stack — walk the tree from "do we need realtime at all" down to "do we need true offline" before writing a room server.**

> **Common misconception:** "We have real-time features, so we need CRDTs." CRDTs solve one specific problem — convergent merging without a reachable authority — and they cost real complexity (merge semantics that are hard to reason about, metadata overhead that grows with history, and edge cases where "converges" doesn't mean "converges to what any user actually wanted"). If your gaps are always short (lesson 7's reconnect-and-resync territory) and a central server is always reachable to sequence operations, OT or even careful LWW is simpler and cheaper. Reach for CRDTs when the authority genuinely isn't reachable — true offline — not by default.

## The workflow (copy this)

This is the decision workflow for the judgment call, followed by the technical workflow for whichever tier you land on.

**1. Scope the actual collaboration requirement.** Ask: does a user need to see someone else's change while both are actively present, or is eventual consistency (reload and it's updated) acceptable? Write this down as a requirement, not an assumption — "it'd be nice to see cursors" is not the same requirement as "traders need to see each other's order changes within 200ms."

**2. If realtime is required, size the build-vs-buy decision.** List what you'd need: presence (lesson 2), awareness (lesson 3), fan-out (lesson 4), optimistic edits (lesson 5), a conflict strategy (lesson 6), reconnect/resync (lesson 7), authorization (lesson 8), scaled fan-out (lesson 9). Check whether a managed platform covers your conflict model, your latency needs, and your compliance/residency constraints. If yes, and collaboration isn't your product's differentiator, buy.

**3. If building, default to optimistic edits + reconnect/resync (lessons 5 and 7), not full offline.** This covers flaky connections, tab sleep, tunnel outages — the overwhelming majority of "the network dropped" cases — with the LWW or OT machinery from lesson 6, whichever fits your data model.

**4. Only add local-first storage, queued mutations, tombstones, and CRDT merge if users genuinely edit while disconnected for extended periods.** Confirm this with actual usage data or a hard product requirement (field techs, offline-first mobile, air-gapped environments) — don't build it speculatively "in case someone goes offline."

**5. If you do build offline support, design the tombstone and garbage-collection policy up front**, not after the first "deleted item came back from the dead" bug report. Decide: how long do tombstones live, what triggers cleanup, and what happens to a client that's been offline longer than the tombstone retention window (it should be forced into the snapshot path from lesson 7, not a delta replay that's missing tombstones it needs).

## Produce the artifact

Produce a one-page **build/buy/skip decision brief** for a hypothetical feature: a shared whiteboard tool where teams sketch diagrams together. Structure it as:

- **Requirement statement**: does this need live simultaneous visibility (yes — sketching together requires seeing strokes as they happen), and does it need true offline editing (decide and justify — do whiteboard users realistically sketch for hours with zero connectivity, or is this a wifi-hiccup case)?
- **Tier selection**: walk the second flowchart above and land on one of: request/response, buy managed realtime, build to reconnect/resync, or build to full offline+CRDT. State which box you land in and why, referencing the specific requirement that pushed you there.
- **If build, list the lesson-by-lesson components required** (presence for who's in the room, awareness for live strokes, fan-out for broadcasting to the room, optimistic edits for the drawer's own strokes, a conflict strategy for simultaneous strokes on the same shape, reconnect/resync for drops, authorization for who can edit vs. view, scaled fan-out if you expect large rooms).
- **Cost callout**: name the one or two components that would be the most expensive to build correctly (for a whiteboard, this is almost always the conflict strategy for shared shapes) and state whether that pushes you back toward buying instead.

This exercises the actual skill this lesson teaches: not implementing CRDTs, but deciding whether you need to.

## Pitfalls

- **Building full offline support because "realtime" was in the requirements doc.** Realtime and offline are different problems. A feature can need live presence and cursors (people editing together, right now, always connected) without ever needing a client to function with zero network for hours. Confirm which one you actually have before reaching for local-first storage.
- **Treating CRDTs as a drop-in replacement for "we didn't think about conflicts."** CRDTs guarantee mathematical convergence — all replicas end up in the same state — not that the converged state is what any user intended. Two people independently reordering a list offline will converge to *some* order; it may not be either person's order. CRDTs remove the "diverged forever" failure mode, not the "surprised the user" failure mode.
- **Deleting instead of tombstoning, then being surprised when offline edits resurrect deleted data or vanish silently.** If delete just removes the row, there's no conflict to resolve — the last sync wins by accident, not by design, and it's frequently the wrong accident.
- **Letting the outbox queue grow unbounded with no idempotency key.** A queued mutation that gets retried after a partial send (connection dropped mid-request, client isn't sure if the server got it) must be safe to apply twice. Without an idempotency key per mutation, a offline user's edit can silently double-apply on reconnect — the same failure mode lesson 7 warned about for delta replay, but now with a much longer window for it to bite.
- **Skipping the "do we even need this" question because the technology is interesting.** This whole ladder is a lot of infrastructure. Presence heartbeats, awareness throttling, subscription registries, pub/sub backplanes, CRDT merge logic — all of it is justified by a specific product requirement (people need to see each other working, live) and unjustified without one. The most common real-world mistake in this space isn't a bad conflict-resolution algorithm — it's building any of this for a feature that only needed "reload to see updates."
- **Buying a managed sync platform without checking its conflict model against your data.** Not every vendor CRDT implementation handles every data shape (nested structures, rich text, relational references between documents) equally well. Verify against your actual data model before committing, the same way you'd verify a database's consistency guarantees before betting your application on them.

## Terms used

- **Local-first store** — a client-side database that is the primary source of truth for the user's own view, with server sync as a background concern rather than a blocking dependency.
- **Outbox queue** — a durable, ordered list of mutations made while offline, persisted so it survives restarts, drained to the server on reconnect.
- **Tombstone** — a deletion recorded as a marked-deleted write (with timestamp/version) instead of a removed record, so deletion can participate in conflict resolution instead of silently erasing data other clients might still reference.
- **Idempotent replay** — applying the same mutation or delta twice produces the same result as applying it once; required for safely retrying queued mutations or replayed deltas after an uncertain send.
- **CRDT (Conflict-free Replicated Data Type)** — a data structure whose merge operation is designed to converge to the same state regardless of the order replicas are merged in, without needing a reachable central authority to sequence operations (introduced qualitatively in lesson 6; here, the specific property — no-authority-needed convergence — is why it fits offline).
- **Build vs. buy** — the decision of whether to implement a capability in-house or adopt a vendor/managed platform, weighed against how close that capability is to the product's core differentiator and what a vendor can or can't guarantee.

## Going deeper

- Revisit lesson 6 (Conflict Resolution: LWW vs OT vs CRDT) for the qualitative tradeoffs between the three families — this lesson assumes that comparison and applies it specifically to the offline case.
- Revisit lesson 7 (Reconnect and State Resync) — offline is that lesson's scenario with the outage duration and concurrent-edit count both turned up, and the delta-vs-snapshot decision point is the same decision point, just more frequently forced toward snapshot.
- Look into how sync engines and local-first frameworks in the wild (search for "local-first software," a term coined in a well-known Ink & Switch essay) frame the tradeoffs — the ideas in this lesson (local-first storage, outbox queues, tombstones, CRDT merge) are a distillation of that broader body of work, not a from-scratch invention.
- If you pursue the build path for real, research a specific CRDT library's documentation for how it represents your actual data shape (text, JSON-like structures, ordered lists) before assuming "CRDT" is a single interchangeable technique — the concrete data structures differ a lot by shape.

## Check yourself

1. Why doesn't OT (operational transformation) work well for true offline editing, even though it works fine for lesson 7's short-outage reconnect case?
2. What specific problem do tombstones solve that a plain delete doesn't?
3. A product manager says "we need CRDTs for our comments feature." What two questions from this lesson's judgment framework would you ask before agreeing to build them?
4. What's the difference between the "optimistic edits + reconnect/resync" tier and the "full offline" tier, and what single fact about actual user behavior should decide which one you build?
5. Why is "converges" (a CRDT's guarantee) not the same as "correct" or "what the user wanted"?

<details><summary>Answers</summary>

1. OT's transformation math operates relative to the server's total order of operations — it needs a reachable central authority to sequence operations as they arrive so concurrent edits can be transformed against each other correctly. A client offline for an extended period has no access to that authority while editing, so there's nothing to transform against until it reconnects — and by then the transformation problem has grown to cover everything that happened during the whole gap, which is exactly the scale OT wasn't designed for. CRDTs, by contrast, are built to merge correctly without needing that authority available at edit time.
2. A plain delete removes the record, so there's nothing left for a conflicting concurrent edit to merge against — the result is either silent data resurrection (an offline edit brings back a deleted document) or silent data loss (the delete wins with no explanation). A tombstone keeps a marked-deleted record around so the deletion is a resolvable write that participates in conflict resolution like any other edit, instead of an operation that erases the possibility of resolution.
3. (1) Does this feature actually need live, simultaneous visibility into others' changes, or would "reload to see updates" be acceptable — i.e., do we need realtime at all? (2) If realtime is genuinely needed, do users actually edit comments while disconnected for extended periods, or is this really just a flaky-connection case that optimistic edits plus reconnect/resync already covers without CRDTs?
4. Optimistic edits + reconnect/resync applies edits locally and reconciles with the server on short gaps (dropped wifi, sleeping tab), relying on a reachable server to sequence and resolve most of the time. Full offline adds a local-first store, a durable outbox queue, tombstones, and CRDT merge so the app keeps working correctly with zero server contact for extended periods. The deciding fact is whether users genuinely keep working with no connectivity at all for a meaningful stretch of time — not whether the network is sometimes unreliable.
5. A CRDT's merge guarantee only promises that all replicas end up in the same state regardless of merge order — it says nothing about whether that resulting state matches any user's intent. Two people offline reordering the same list, or editing overlapping structure, will converge to *some* single state, but that state can still surprise or frustrate a user even though the system behaved "correctly" by the CRDT's own definition.

</details>

## TL;DR

- Offline is lesson 7's reconnect scenario with the gap made unbounded: instead of a short delta, you may need a full snapshot merge, and concurrent offline edits from multiple clients become common instead of rare.
- Local-first storage treats the client's own database as authoritative for the user's experience; the server becomes a background sync target, not a blocking gate.
- Queued mutations need to be durable (survive restarts) and idempotent (safe to replay), the same requirement lesson 7 placed on delta replay, now over a much longer window.
- Tombstones turn deletion into a resolvable write instead of an erasure, so offline deletes and offline edits can be merged instead of silently conflicting.
- CRDTs matter for offline specifically because they converge without needing a reachable central authority — the property OT depends on and true offline can't guarantee.
- CRDT convergence guarantees replicas agree, not that the agreed state matches user intent — don't treat "converges" as "correct."
- The judgment layer matters more than the mechanics: most "collaborative" features don't need live simultaneous visibility at all, most that do don't need true offline, and most that need offline should still ask build-vs-buy before writing a sync engine from scratch.
- Default build target: optimistic edits + reconnect/resync (lessons 5 and 7). Escalate to local-first + tombstones + CRDTs only on confirmed extended-disconnection usage, not speculatively.
- Buy managed realtime/sync platforms when collaboration is a supporting feature, not the product's differentiator — verify the vendor's conflict model against your actual data shape first.
- The most common real-world mistake in this space is building presence, awareness, fan-out, or CRDT machinery for a feature that only ever needed "reload to see updates."
