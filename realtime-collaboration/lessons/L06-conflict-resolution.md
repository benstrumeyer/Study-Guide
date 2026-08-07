# Conflict Resolution: LWW vs OT vs CRDT
> Two people edit the same sentence at the same instant — this is how you make their edits converge without losing either person's intention.

**Tier:** 6/10 - Making Edits Converge | **Lesson handle:** `conflict-resolution`

## Intuition

Rung 5 gave you a client that edits optimistically and reconciles with the server when it disagrees. That works cleanly when edits are serialized — one client's change lands, the server accepts or rejects it, the next client's change waits its turn. But realtime collaboration's whole premise is that turns don't exist. Two people are typing into the same paragraph right now, on different connections, with different latencies, and neither one is waiting for the other's keystroke to land before sending their own.

So the question this lesson answers is narrow and concrete: given two edits that were both made against the same starting state, without either author seeing the other's edit first, how does the system produce one final state that both authors would recognize as "what we both meant," or at least not lose data from?

There are exactly three qualitatively different answers in production use: throw one edit away (last-write-wins), transform each edit against the other so both apply in a consistent order (operational transformation), or design the data structure so that concurrent edits *cannot* conflict by construction (CRDTs). This lesson is about telling these three apart, knowing what each one costs, and knowing which one a given field or document type actually needs — most systems don't need all three, and some need none, because the earlier rungs (locking a field, or just accepting that last edit wins on a whole document) are already fine for their use case.

## What's actually happening

**The core problem is concurrency, not network delay.** Two edits are "concurrent" not because they happened at the same clock time but because neither edit's author had seen the other edit when they made theirs. Edit A and edit B both start from state S. If they'd been serialized — B's author saw A applied, then made B — there'd be no conflict to resolve, just a normal edit. Concurrency is what breaks the assumption every naive merge relies on: that there's an unambiguous "before" and "after."

**Convergence is the property you're actually engineering for.** It doesn't mean "no data was ever momentarily inconsistent" — it means every client, no matter what order it received the edits in, ends up displaying the exact same final state. That's a weaker and more achievable goal than "nothing was ever lost" or "the merge is what a human would have done." Different strategies trade off *which* weaker guarantee they give you.

**Last-write-wins (LWW) resolves conflict by deleting information.** Attach a timestamp (or a monotonic version number) to each write. When two writes touch the same field, the one with the higher timestamp wins outright; the other is discarded, silently, as if it never happened. This is trivial to implement, requires no merge logic, and is *exactly right* for data where only the most-recent value has meaning — a user's current cursor color, a "typing" flag, a presence status. It is *exactly wrong* for anything where the earlier edit still carried intent worth preserving — two people each rewriting different words in the same paragraph, where LWW at the paragraph or document level throws one person's entire contribution away.

**Operational transformation (OT) resolves conflict by rewriting operations to account for what happened concurrently.** Instead of sending "the document is now X," clients send *operations* — "insert 'the' at position 12," "delete 3 characters at position 40." When the server receives an operation that was authored against an older version of the document than it currently holds, it doesn't reject it — it *transforms* the operation: adjusts its position/parameters against every operation that landed in between, so that applying the transformed operation produces the result the author intended, just shifted to account for what else happened. This is what Google Docs popularized. It preserves both authors' intent, but the transform functions are notoriously hard to get right — for every pair of operation types (insert-insert, insert-delete, delete-delete, and so on) you need a transform function that's provably correct, and a subtle bug in one of these functions causes documents to silently diverge across clients in a way that's brutal to reproduce and debug. OT also generally requires a central server to be the arbiter of operation order — it doesn't extend cleanly to fully peer-to-peer or offline-first setups.

**CRDTs (conflict-free replicated data types) resolve conflict by making the data structure itself commutative.** Instead of "apply operations in the right order," a CRDT is designed so that *any* order of applying the same set of operations produces the same final state — merges are mathematically guaranteed to converge, no central arbiter required. The classic trick for text is to never actually delete or reorder characters: each character gets a unique, stable identifier (often derived from a fractional position plus the author's client ID), and "deleting" a character just marks it invisible (a tombstone) rather than removing it from the underlying structure. Concurrent inserts near the same position get ordered deterministically by their IDs, so every replica converges on the same visible text without needing to talk to a server to agree on ordering. This is what makes CRDTs the natural fit for offline-first and peer-to-peer collaboration (rung 10 picks this up) — a client can apply its own edits locally, go offline for hours, and merge back in later with a guarantee that it converges. The cost: CRDTs carry more metadata than the visible content (every tombstone and every character's position ID lives forever, or needs periodic garbage collection), and reasoning about *why* a CRDT-based document ended up in a particular state is less intuitive than replaying a linear operation log.

**All three families are qualitatively different tools, not points on one difficulty spectrum.** LWW discards; OT transforms against a server-ordered history; CRDTs make ordering irrelevant by construction. Picking wrong doesn't just make your code harder — it silently loses users' work in a way that's hard to notice until someone complains their paragraph vanished.

```mermaid
flowchart TD
    A["Two concurrent edits arrive\ntargeting the same state"] --> B{"Does losing one edit\nentirely destroy intent?"}
    B -->|"No — only the latest value\never mattered (presence, cursor color)"| C["LWW: keep newer timestamp,\ndiscard the other"]
    B -->|"Yes — both edits carry content\nworth preserving"| D{"Do you control a central\nserver as the ordering authority?"}
    D -->|"Yes, and edits are\nfine-grained operations"| E["OT: transform each op\nagainst concurrent ops"]
    D -->|"No — offline / peer-to-peer,\nor you want structural guarantees"| F["CRDT: design data structure\nso merges always converge"]
```
**Takeaway: the choice isn't "which is best" — it's "what does this specific data actually need to preserve, and who's allowed to be the referee."**

> **Common misconception:** "CRDTs are strictly better than OT, so just always use a CRDT." They solve a harder problem (no central arbiter needed) at a real cost (metadata bloat, harder-to-reason-about state, and — for some CRDT designs — weaker guarantees about preserving formatting intent across complex concurrent structural edits). A centralized app with a reliable server and no offline requirement often gets simpler, smaller-footprint convergence out of OT than out of a CRDT. The "best" one is the one that matches your actual topology (centralized vs. offline/peer-to-peer) and your actual data shape (a flag vs. free text vs. a tree).

> **Common misconception:** "LWW conflict resolution means the app is broken or naive." LWW is the *correct* choice for a large fraction of realtime state — anything ephemeral or single-valued where only the latest write has meaning. The mistake isn't using LWW, it's using LWW on data where earlier writes carried irreplaceable content.

## The workflow (copy this)

This is the decision process for choosing and implementing a convergence strategy for a given piece of collaborative state — not a recipe for building an OT or CRDT engine from scratch (both are worth building once for the learning, never worth hand-rolling for production).

1. **Classify the data, not the app.** A single collaborative app usually has several kinds of state, each needing a different strategy. Don't pick one strategy for "the whole product."
   - Ephemeral, single-author, only-latest-matters (presence, cursor position, "is typing") → LWW, and often you don't even need a timestamp comparison — just always take the newest message, because rungs 2-3 already throttle/coalesce this data.
   - Structured text or rich documents where multiple people type concurrently and every character matters → OT or CRDT.
   - Independent fields on a shared record edited by different people (one person edits the title, another edits the description) → often no conflict resolution is needed at all; route by field path and let each field's last write stand, because true concurrent edits to the *same* field are rare enough to handle with plain LWW.

2. **Check whether you actually have a central server that's always in the loop.** If yes, and offline editing isn't a requirement, OT is a legitimate choice and is often what an existing library already gives you. If clients need to keep editing while disconnected and reconcile later, that pulls you toward CRDTs — OT's transform logic assumes a server is available to establish the canonical order.

3. **Never write your own OT transform functions or your own CRDT text type for production.** Both have decades of subtle correctness research behind them (OT's transform functions need to satisfy specific mathematical properties across every operation-type pair; CRDT text types have known families like RGA and Yjs's structure with real trade-offs already worked out). Use an established library. Your job is integrating it — feeding it your operations, wiring its output to your render layer, persisting its state — not reimplementing its convergence core.

4. **Decide what "the document" persists as.** With OT, you typically persist snapshots plus (for a while) the operation log needed for late-joining clients to catch up. With CRDTs, you persist the CRDT's internal state (which is usually larger than the visible content, because of tombstones and position metadata) — plan storage and snapshot/compaction accordingly from day one, not after storage blows up.

5. **Test convergence directly, not just "the UI looks right."** Simulate two clients editing concurrently against the same base state, apply the edits in both possible orders (A-then-B and B-then-A) on separate simulated replicas, and assert the two replicas end up byte-identical. This is the one property that distinguishes "works in my demo" from "actually convergent" — divergence bugs are invisible until two specific edits interleave in a specific order in production.

## Produce the artifact

Write a one-page decision doc titled **"Convergence Strategy: [your collaborative document type]"** with three sections:

1. **Field inventory.** List every piece of state your app synchronizes in real time (presence, cursors, document body, metadata fields, comments, etc.) and tag each one LWW / OT / CRDT / "no conflict handling needed" with one sentence of justification per row, using the classification step above.

2. **The worked scenario.** Pick your single most contentious field (usually the main document body) and write out, concretely, what happens when two users make concurrent edits to it: user A inserts a word at position 10, user B deletes characters 5-8, both starting from the same base version. Trace what each strategy would produce as the final result, and state in one sentence *why* your chosen strategy is the one that preserves both users' intent (or explain why it's acceptable that it doesn't, if you chose LWW there deliberately).

3. **The library, not the algorithm.** Name the actual library you'd reach for (or that your stack already includes) for your chosen strategy, and one sentence on what it persists (operation log vs. CRDT state) so the next rung's reconnect/resync design has something concrete to work against.

This artifact is the thing you'd actually bring into a design review — it forces you to have made the classification decision per-field instead of reaching for one algorithm reflexively for the whole app.

## Pitfalls

- **Applying one strategy to the whole document instead of per-field.** A settings panel with ten independent fields doesn't need OT because one of those fields is free text — classify per field, not per screen.
- **Choosing OT because it sounds more sophisticated than LWW.** Sophistication isn't the goal; matching the data's actual need is. If only the latest value of a field is ever meaningful, OT is pure overhead.
- **Hand-rolling transform functions "just for inserts and deletes, how hard can it be."** The insert-insert case alone has a subtle tie-breaking requirement (what breaks the tie when two inserts land at the exact same position) that's easy to get inconsistent across clients — and an inconsistency here doesn't crash anything, it just makes two users' screens silently disagree forever.
- **Forgetting that CRDT tombstones and position IDs need a lifecycle.** A CRDT document that's been edited for months without compaction can carry far more dead metadata than live content; treat compaction as a real design decision, not an afterthought.
- **Testing convergence only by clicking around a live demo.** Real divergence bugs surface only in specific interleavings across specific edit types — you need a deterministic replay test that applies the same operation set in different orders and diffs the results, not manual QA.
- **Conflating "conflict resolution" with "reconnect/resync."** This lesson is about concurrent edits made while both parties are (from their own point of view) live. What happens when a client comes back after being offline for 30 seconds — replaying a queue of edits against a document that moved on without it — is rung 7's problem; the convergence *strategy* you pick here is what rung 7's catch-up logic has to work with.

## Terms used

- **Concurrent edits** — two edits neither of which was made with knowledge of the other, regardless of wall-clock proximity.
- **Convergence** — the guarantee that all clients end up displaying the identical final state, regardless of the order operations arrived in.
- **Last-write-wins (LWW)** — resolve conflicting writes by keeping the one with the later timestamp/version and discarding the other.
- **Operational transformation (OT)** — resolve conflicting operations by rewriting ("transforming") each one against concurrent operations so both can be applied in sequence with intent preserved; typically requires a central server as the ordering authority.
- **CRDT (conflict-free replicated data type)** — a data structure designed so that applying the same set of concurrent operations in any order always converges to the same result, without needing a central arbiter.
- **Tombstone** — a marker left in place of deleted data (rather than actually removing it) so that concurrent operations referencing the deleted content can still be resolved consistently.
- **Transform function** — in OT, the function that adjusts one operation's parameters (e.g., position) to account for another operation that was applied concurrently.
- **Operation log** — the ordered sequence of individual edits (inserts, deletes) as opposed to document snapshots; what OT systems typically replay for catch-up.

## Going deeper

- Look up **Yjs** and **Automerge** as the two most widely used production CRDT libraries for collaborative text/JSON and compare how each represents position and handles tombstone garbage collection — the differences are a good concrete anchor for the abstract tradeoffs above.
- Look up the **Jupiter** paper or any writeup of **Google Wave's OT implementation** for the historical case study on how hard correct transform functions are to get right at scale, and why later systems increasingly moved toward CRDTs for anything without a guaranteed-always-available server.
- If you want the theory underneath CRDT convergence, look up **strong eventual consistency** — the formal property CRDTs are designed to satisfy, and how it differs from the weaker "eventual consistency" you may know from distributed databases.

## Check yourself

1. Why does "concurrent" in this lesson mean "neither edit's author had seen the other," rather than "happened at the same clock time"?
2. A presence field (`{status: "online" | "away"}`) gets updated by the same user from two different devices within the same second. Which strategy fits, and why is it *not* underengineering?
3. What specific problem does OT's transform function solve that a plain "just apply both operations in received order" approach doesn't?
4. Why do CRDTs typically need tombstones instead of actually deleting content, and what's the ongoing cost of that choice?
5. Your app has a reliable central server and no offline requirement. Give one legitimate reason you might still choose a CRDT over OT for the main document body anyway.

<details><summary>Answers</summary>

1. Because the actual failure mode is about causal knowledge, not timing — an edit made a full second after another one is still "concurrent" with it if the second author's client hadn't yet received the first edit. Two edits made at literally the same millisecond but where B's author had already seen A applied are not concurrent at all; that's just sequential editing with very low latency.
2. LWW fits — only the latest presence value has meaning, and discarding the earlier, now-stale update loses nothing. Using OT or a CRDT here would be overengineering: there's no "content" in an earlier presence write worth preserving once a newer one exists.
3. Applying both operations in received order without transformation means the second operation's position/parameters were computed against a document state that no longer exists once the first operation has been applied — e.g., a delete at position 40 might now be deleting the wrong characters because an insert earlier in the document shifted everything after it. The transform function adjusts the second operation's parameters to account for that shift so it still targets what its author intended.
4. Because concurrent operations elsewhere in the document may still reference a deleted item's position/identity to determine their own placement; actually removing it breaks that reference. The cost is that tombstones and position metadata accumulate indefinitely unless the system does periodic compaction/garbage collection, so a long-lived document can carry substantially more stored data than its visible content.
5. Even with a reliable central server, you might still want the client-side simplicity of never needing to talk to the server to determine correct ordering (useful for reducing latency-sensitive round trips), or you might want a codebase-wide consistent story for how concurrency is handled if other parts of the same app do need offline/peer-to-peer support — reusing one convergence mechanism everywhere instead of maintaining both OT and CRDT logic.

</details>

## TL;DR

| Strategy | What it does | Best for | Cost |
|---|---|---|---|
| **LWW** | Keeps the newer write, discards the other | Ephemeral/single-valued state: presence, cursor color, "typing" flags | Loses the earlier write's content entirely — fine only when that content had no lasting value |
| **OT** | Transforms each concurrent operation against the others so intent is preserved when applied in sequence | Structured text/documents with a reliable central server as ordering authority | Transform functions are hard to prove correct; subtle bugs cause silent divergence; doesn't extend cleanly to offline/peer-to-peer |
| **CRDT** | Designs the data structure so any order of applying the same operations converges to the same result | Offline-first or peer-to-peer collaboration; no guaranteed central arbiter | More metadata than visible content (tombstones, position IDs); needs a compaction story; less intuitive to debug |

- Classify **per field**, not per app — most products need all three strategies somewhere.
- "Concurrent" means neither author saw the other's edit, not "same clock time."
- Never hand-roll OT transform functions or a CRDT text type for production — use an established library and integrate it.
- Convergence bugs are invisible in manual testing; write a deterministic replay test that applies the same edits in both possible orders and diffs the results.
- This lesson covers making concurrent *live* edits converge — what happens after a dropped connection and a stale client rejoins is rung 7 (Reconnect and State Resync), which builds directly on whichever strategy you pick here.
