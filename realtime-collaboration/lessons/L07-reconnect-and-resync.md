# Reconnect and State Resync
> The 30-second-outage scenario: detect the gap, choose delta or snapshot, rebase what was pending, and never let replay double-apply an edit.

**Tier:** 7/10 - Closing the Gap | **Lesson handle:** `reconnect-and-resync`

## Intuition

Someone is editing a shared document on a train. The train enters a tunnel. For 30 seconds their socket is dead — not gracefully closed, just gone, the way TCP connections die when the underlying network vanishes without sending a FIN. The tunnel ends. The socket reconnects.

Now the client and the server each have a story to tell, and the stories don't match. The client's story: "here is what I had when we lost each other, and here are the three edits I made in the tunnel that I don't know if you got." The server's story: "here is everything that happened while you were gone, from four other people editing the same document." Reconnect and resync is the protocol for reconciling those two stories into one without losing anyone's work and without applying anything twice.

This is the lesson where the room (Lesson 1), the optimistic edit buffer (Lesson 5), and the sequence-number machinery all get called on to do the thing they were built for. If you skipped straight here: you need a persistent room with authoritative state, and you need clients that already track pending vs confirmed edits with sequence numbers, or resync has nothing to hook into.

> **Common misconception:** "The client just needs to reconnect the WebSocket and things pick back up." A new socket is a new socket. It has no memory of what happened on the old one. Reconnecting the transport is the easy 5% of this problem — resync is the other 95%, and it happens entirely at the application layer, not the transport layer.

## What's actually happening

Three separate problems get bundled under "reconnect," and conflating them is where most implementations go wrong.

**Problem 1: Detecting that a gap happened at all.** TCP doesn't reliably tell you a connection died — it can sit "open" for minutes with no data flowing while the actual network path is gone, especially through NAT and mobile carrier gateways. This is why Lesson 2's heartbeat mechanism matters here too: a missed heartbeat (or the `onclose`/`onerror` event when the browser finally notices) is your signal to stop trusting local state as current.

**Problem 2: Closing the gap in server state.** Every mutation to shared state should carry a monotonically increasing version number — a single global counter per document, or per room, incremented once per accepted mutation. The client remembers the last version number it had confirmed before the drop. On reconnect, it sends that number back: "I was at version 47." The server compares it to the current version (say, 52) and now knows exactly what the client is missing: versions 48 through 52.

**Problem 3: Closing the gap in client state.** The client didn't just fall behind — it may also have made edits *during* the outage that the server never received. Those live in the optimistic pending buffer from Lesson 5. Resync has to reconcile three sets at once: the client's last-known-confirmed state, the server's authoritative changes made in the meantime, and the client's own unsent pending edits.

The version number is the linchpin of the whole mechanism. Without it, the server has no cheap way to answer "what did this client miss" — it would have to either resend everything (wasteful) or trust the client's account of what it has (unsafe). With it, "what did you miss" becomes a single comparison and a bounded query.

```mermaid
sequenceDiagram
    participant C as Client
    participant S as Server (authoritative, v=52)
    Note over C,S: Connected, client synced at v=47
    C--xS: Connection drops (tunnel)
    Note over C: Client keeps editing locally<br/>pending buffer grows (2 unsent ops)
    Note over S: Server keeps accepting edits<br/>from other clients, v47 to v52
    C->>S: Reconnect + Hello(lastVersion=47, clientId=abc)
    alt Gap is small and history retained
        S->>C: Delta(ops 48..52)
        C->>C: Apply ops 48-52 to base state
        C->>C: Rebase pending ops on top, resend
    else Gap too large / history evicted
        S->>C: Snapshot(state, version=52)
        C->>C: Discard stale base, adopt snapshot
        C->>C: Rebase pending ops on top, resend
    end
    S->>C: Ack pending ops (now versions 53, 54)
    Note over C,S: Client and server converged at v=54
```
**Takeaway: reconnect always ends the same way — client tells server its last version, server replies with either a delta or a snapshot, and only then does the client re-send what it was holding.**

### Delta replay vs. snapshot: the actual decision

This is a cost tradeoff, not a philosophical one. A delta is cheap to send when the gap is small, but the server has to have kept the history to replay it from. A snapshot is always correct and simple, but it can be expensive to compute and transfer for a large document, and it throws away the efficiency of only sending what changed.

| | Delta replay | Full snapshot |
|---|---|---|
| **When it's viable** | Server retained a bounded history/log covering the missed versions | Always — it's the fallback of last resort |
| **Cost** | Small: proportional to gap size | Large: proportional to document size, regardless of gap size |
| **Server-side requirement** | Must buffer recent operations (ring buffer, log with retention window) | None beyond "can reconstruct current state" |
| **Fails when** | Gap exceeds retention window, or history was compacted/evicted | Never — but wasteful for a 2-second gap on a 500-page document |
| **Typical policy** | Use if `currentVersion - clientVersion <= retentionWindow` | Use otherwise, or as fallback when delta lookup fails |

The retention window is a real capacity-planning decision: keep the last N operations, or the last T minutes of operations, per document. Size it around your expected worst-case outage (a 30-second tunnel, a laptop-sleep resume) rather than trying to cover arbitrarily long absences — past some point, a snapshot is simply cheaper and simpler than an ever-growing log, and a client that's been gone for an hour has probably lost so much shared context that a fresh snapshot is the right mental model anyway.

```mermaid
flowchart TD
    A["Client reconnects with lastVersion=v"] --> B{"Server has v in retained history?"}
    B -- "Yes, gap is small" --> C["Send delta: ops v+1..current"]
    B -- "No: evicted or gap too large" --> D["Send full snapshot at current version"]
    C --> E["Client applies delta ops in order to its base state"]
    D --> F["Client discards stale base, adopts snapshot wholesale"]
    E --> G["Client rebases pending buffer on new base, resends"]
    F --> G
```
**Takeaway: the branch point is entirely about whether history covering the gap still exists on the server — everything downstream is identical either way.**

### Rebasing pending edits

This is where Lesson 5's optimistic buffer earns its keep. The client's pending buffer holds edits it applied locally but never got confirmed — some may have been sent right before the drop and lost in flight, some were made entirely offline during the outage. After the client has the new base state (via delta or snapshot), it doesn't just throw pending edits away — it reapplies them on top of the new base and resends them to the server, exactly as if they were fresh optimistic edits. The server treats them like any other incoming mutation: validate, accept or reject, assign the next version number, broadcast.

The word "rebase" here means the same thing it means in `git rebase` — replaying your changes onto a new starting point rather than trying to merge two diverging histories. For structured text edits this might mean transforming operation positions (an insert at position 10 might now need to land at position 14 because someone else inserted 4 characters before it — this is literally what Operational Transformation, previewed in Lesson 6, exists to do). For coarser-grained state (a Kanban card's status field) it might just mean "reapply the field-level write and let last-write-wins or the CRDT merge rule sort it out."

## The workflow (copy this)

1. **Detect the gap.** On `onclose`/`onerror`, or after N missed heartbeats, stop treating local state as live. Freeze the pending buffer — don't discard it. Show the user a "reconnecting" state rather than silently continuing to accept edits as if nothing happened.
2. **Reconnect the transport.** New WebSocket, exponential backoff with jitter on repeated failures. This is plumbing — it's Lesson 1's territory, not this lesson's.
3. **Send a resync handshake, not a bare reconnect.** The first application-level message on the new socket must include the client's last confirmed version number (and document/room id, and client id). Don't wait for the server to ask.
4. **Server decides delta vs. snapshot** based on whether it retained history covering the gap, and replies accordingly.
5. **Client applies the catch-up state first**, *before* touching its pending buffer. Order matters: the base must be current before anything is rebased onto it.
6. **Client rebases and resends pending edits** on top of the new base, tagged so the server can deduplicate (see idempotency below).
7. **Server processes rebased edits normally** — same validation, same conflict-resolution path (Lesson 6) as any live edit — and assigns them fresh version numbers.
8. **Client reconciles**: pending items get promoted to confirmed as acks arrive, same mechanism as Lesson 5's steady-state reconciliation. Only now does the UI leave the "reconnecting" state.
9. **Re-establish presence and subscriptions** (Lessons 2 and 4) — these were torn down with the old socket and don't come back for free just because the transport reconnected.

## Produce the artifact

Design the resync handshake for a document-editing room, on paper, answering each of these concretely — this is the artifact, write it down:

- **What does the client send on reconnect?** Specify the exact message shape: document id, last confirmed version, client id, and how the pending buffer is represented (a list of ops? a single squashed diff?).
- **What does "retained history" mean on your server?** Pick a concrete retention policy — e.g., "last 500 operations per document" or "last 10 minutes" — and state what happens at the boundary: does the server serve a delta for version 490 out of a 500-op window, or does it round down to a safety margin?
- **What triggers the snapshot fallback**, precisely? Not found in log, gap exceeds a size threshold, document was compacted — enumerate the conditions.
- **How do you make replay idempotent?** Assign every client-originated operation a client-generated unique id at creation time (not at send time — it must survive being resent after reconnect). The server keeps a short-lived dedup table of recently-processed op ids per client and drops repeats instead of double-applying them.
- **What does the user see during resync?** A spinner, a "reconnecting" banner, a diff highlight of what changed while they were away? Silence is the wrong answer — someone editing on a train wants to know their edits are safe.

Sketch the state machine your client's connection goes through: `connected -> disconnected -> reconnecting -> resyncing -> connected`. Name the entry and exit condition for each state.

```mermaid
stateDiagram-v2
    [*] --> Connected
    Connected --> Disconnected: socket closed / heartbeat timeout
    Disconnected --> Reconnecting: backoff timer fires
    Reconnecting --> Disconnected: connect attempt fails
    Reconnecting --> Resyncing: socket open, handshake sent
    Resyncing --> Connected: delta/snapshot applied,\npending rebased and acked
    Connected --> [*]
```
**Takeaway: "connected" isn't one state — a client is only safe to treat as live again after resyncing, not the moment the socket opens.**

## Pitfalls

- **Treating socket-open as sync-complete.** The single most common bug: the UI comes out of "reconnecting" the instant `onopen` fires, before the version handshake has completed. The user sees a document that looks current but is actually still on stale local state for another few hundred milliseconds — long enough for them to make an edit that gets silently mis-based.
- **No idempotency key on pending edits, so reconnect double-applies them.** If the original send actually succeeded right before the drop (the ack just never arrived) and the client resends the same edit blind after reconnect, the server applies it twice — an insert happens twice, a counter increments twice. The fix is always the same: a client-generated op id created at edit time, checked against a server-side dedup table, not "assume the send failed just because we didn't hear back."
- **No retention window, so every gap is a full snapshot.** Works, but wastes bandwidth on the common case (a 5-second wifi blip) to handle the rare case (a genuine 30-second tunnel). Size a real retention window instead of defaulting to "always snapshot."
- **Rebasing before applying the catch-up state.** Order matters. If you replay pending edits against your stale base and only then apply the server's delta, your rebase math is against the wrong starting point.
- **Version number scoped wrong.** A single global counter across the entire server tells you nothing useful about one document's gap — scope the version counter per document (or per room), the same unit Lesson 9 will shard on.
- **Forgetting presence and subscriptions come back separately.** The transport reconnecting doesn't re-subscribe the client to the room or re-announce its presence — those were state that lived on the old socket and must be explicitly redone after resync, not assumed to survive.
- **Unbounded reconnect retries hammering the server.** A tunnel that lasts longer than expected, or a server that's actually down, turns naive immediate-retry reconnect logic into a thundering herd. Exponential backoff with jitter is not optional polish here.

## Terms used

- **Version number** — a monotonically increasing counter, scoped per document or room, incremented once per accepted mutation; the basis for the client and server to agree on how far apart they are.
- **Delta / catch-up delta** — the sequence of operations between the client's last known version and the server's current version, replayed to bring the client current without resending the whole document.
- **Snapshot** — the full current state at a given version, sent wholesale instead of a delta, used when history covering the gap isn't available or the gap is too large to make delta replay worthwhile.
- **Retention window** — how much recent history (by count or by time) the server keeps around specifically to serve deltas; a capacity-planning decision, not a fixed protocol requirement.
- **Rebase** — reapplying a client's pending (unsent or unconfirmed) edits on top of a newly-adopted base state, rather than discarding them or naively concatenating two diverging histories.
- **Idempotent replay** — the property that resending the same operation twice (because the client couldn't tell if the first send succeeded) has the same effect as sending it once, achieved via a client-generated operation id and a server-side dedup check.
- **Pending buffer** — from Lesson 5: the client-side record of edits applied locally but not yet confirmed by the server; the thing that has to survive a disconnect intact and get rebased on reconnect.

## Going deeper

- Look at how your actual realtime backend (whatever you use — Socket.IO, a raw WebSocket service, a CRDT-based sync engine like Yjs's provider protocol) exposes reconnect and resume. Most production libraries have already solved delta-vs-snapshot and idempotency; read their docs for the specific handshake shape rather than reinventing it, and compare it against the workflow above.
- Read up on how offline-first sync engines (the subject of Lesson 10) generalize this exact mechanism to arbitrarily long "outages" — a 30-second tunnel and a week offline on a plane are the same problem at different scale, and the local-first literature treats reconnect as the trivial case of sync.
- If you work with git day to day, sit with the parallel deliberately: `git fetch` (get the delta of what you're missing) + `git rebase` (replay your local commits on top) is structurally the same operation this lesson describes, just for source code instead of live documents.

## Check yourself

1. Why isn't a bare "socket reconnected" event sufficient to consider the client back in sync?
2. What single piece of state does the client need to send the server on reconnect, and why does it make the delta-vs-snapshot decision possible?
3. A client made 3 local edits during a 30-second outage. Walk through what happens to them from disconnect through full resync.
4. Why can the same edit arrive at the server twice after a reconnect, and what mechanism prevents it from being applied twice?
5. What determines whether the server sends a delta or a full snapshot, and why isn't "always send a snapshot, it's simpler" a good default?

<details><summary>Answers</summary>

1. A reconnected socket is a blank transport with no memory of prior state — it says nothing about what state the client and server actually hold, whether they've diverged, or by how much. Sync only happens after an explicit application-level handshake exchanges version numbers and reconciles state.
2. The client's last confirmed version number. Comparing it to the server's current version tells the server exactly what the client is missing, which is what makes the delta-vs-snapshot choice possible in the first place — without it the server has no cheap way to know the size of the gap.
3. They sit in the pending buffer, untouched, for the duration of the outage (not discarded). On reconnect, the client first applies the server's catch-up state (delta or snapshot) to get current, then rebases all 3 pending edits on top of that new base, then resends them tagged with their original client-generated ids. The server validates and applies each through normal mutation handling, assigning new version numbers, and the client promotes them from pending to confirmed as acks arrive.
4. It happens when an edit was actually sent and accepted by the server right before the connection dropped, but the acknowledgment never made it back to the client — the client can't distinguish "never arrived" from "arrived but ack was lost," so on reconnect it resends anything still marked pending. A client-generated operation id plus a server-side dedup check catches the duplicate and drops it instead of applying it twice.
5. Whether the server retained enough history to cover the gap, and how large the gap is relative to that retained history (its retention window). Always-snapshot is simple but wastes bandwidth on the common case — most reconnects are short blips where a small delta is far cheaper than resending an entire large document.

</details>

## TL;DR

- Reconnecting the transport (new WebSocket) and resyncing application state are two different problems — a socket reopening tells you nothing about whether state has converged.
- A per-document/per-room monotonic version number is what lets client and server agree on the size of the gap; the client sends its last known version on reconnect.
- Server replies with a **delta** (replay of missed operations) if it retained enough history to cover the gap, or a **snapshot** (full current state) otherwise — delta is cheap but requires a bounded retention window; snapshot always works but costs more.
- The client's pending buffer (from optimistic edits, Lesson 5) must survive the outage intact, then get **rebased** on top of the newly-adopted base state and resent — never discarded, never applied against a stale base.
- **Idempotent replay** — a client-generated op id checked against a server-side dedup table — is what makes it safe to resend an edit whose original ack may have simply been lost, without risking a double-apply.
- Model the client connection as an explicit state machine (`connected -> disconnected -> reconnecting -> resyncing -> connected`); only leave "reconnecting" UI once resync — not just socket-open — has completed.
- Presence and subscriptions don't come back automatically with the transport; they were tied to the old socket and must be explicitly re-established after resync.
- Size the retention window around your realistic worst-case outage, not an unbounded past — beyond that point a snapshot is the right tool, not a bigger log.
