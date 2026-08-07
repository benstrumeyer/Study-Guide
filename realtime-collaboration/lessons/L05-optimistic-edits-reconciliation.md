# Optimistic Local Edits and Reconciliation
> Apply the edit locally before the server has even heard about it, then be ready to unwind that guess if the server disagrees.

**Tier:** 5/10 - Optimistic Edits | **Lesson handle:** `optimistic-edits-reconciliation`

## Intuition

You type a character in a shared document. If your client waited for a server round trip before showing that character on screen, every keystroke would feel like typing through mud — 50, 100, 200 milliseconds of lag between finger and pixel. Nobody would use the product.

So clients cheat, in a disciplined way: they apply the edit to their own local view *immediately*, before the server has confirmed anything. The screen updates instantly. Meanwhile, in the background, the edit is sent to the server as a request. The server is the one place that holds the real, authoritative sequence of events — recall from Lesson 1 that the room's state lives on the server, and every client's local copy is just a cached, possibly-stale view of it. When the server's answer comes back, the client has to reconcile: either the guess matches what the server did (great, nothing visible changes) or it doesn't (the client has to fix its local state to match reality, ideally without the user noticing a jarring flicker).

This is the same shape as optimistic UI you may have already used in ordinary request/response apps — liking a post, adding an item to a cart — where you flip the button to "liked" before the POST resolves and roll it back on failure. Realtime collaboration just does it *continuously*, for a stream of edits instead of one-off actions, and has to handle other people's confirmed edits landing in between yours.

## What's actually happening

Three ideas do all the work here: the **pending buffer**, **sequence numbers**, and **reconciliation**.

**The pending buffer.** The client keeps a list of edits it has applied locally but that the server hasn't yet confirmed. Each entry knows what it changed and (often) how to undo it. This buffer is the client's memory of "things I've promised are true but haven't been vouched for yet."

**Sequence numbers.** Every edit a client sends is tagged with a number that increases monotonically — either a per-client sequence number, a document version the client thought it was editing against, or both. The server uses this to know exactly which edit an acknowledgment refers to, and to detect whether the client's view of the document was stale when it made the edit. Without a sequence number, an ack just says "I did *something*" — with one, it says "I did *edit #47*, which you sent when you thought the document was at version 12."

**Reconciliation.** When the server's response arrives, the client walks its pending buffer forward: drop anything now confirmed, and for anything rejected or superseded, decide whether to roll it back, retry it, or rebase it on top of newer server state. This is the part that's easy to get catastrophically wrong, because "just re-render from the server's version" sounds simple but throws away every optimistic edit the user made *after* the one being reconciled, causing visible flicker or lost keystrokes.

Here's the shape of one edit's life:

```mermaid
sequenceDiagram
    participant U as User
    participant C as Client (local state)
    participant B as Pending buffer
    participant S as Server (authoritative state)

    U->>C: types "X"
    C->>C: apply edit locally (instant render)
    C->>B: push {edit, seq: 47, baseVersion: 12}
    C->>S: send edit (async)
    Note over C,U: user keeps typing, more edits queue and apply locally
    S->>S: validate against version 12
    S-->>C: ack {seq: 47, newVersion: 13}
    C->>B: mark seq 47 confirmed, remove from buffer
    Note over C: if ack matches prediction, no visible change
```

**Takeaway: the user never waits for the arrow going right to left — the local render happens on the top edge, the network round trip is a background confirmation.**

The interesting case is when the server *doesn't* just say "yes." Maybe another client's edit landed first, maybe the edit fails authorization (Lesson 8 covers that in depth), or maybe the server transforms the edit into something slightly different to make it converge with concurrent changes (that's Lesson 6's territory — OT and CRDTs). Whatever the reason, the client has to reconcile its buffer against a server response that doesn't match its guess.

A flowchart of the reconciliation decision:

```mermaid
flowchart TD
    A[Server response arrives for edit in pending buffer] --> B{Response matches\nwhat client predicted?}
    B -->|Yes, exact ack| C[Mark confirmed, remove from buffer\nNo visible change]
    B -->|No: rejected| D{Recoverable?\ne.g. stale version}
    D -->|Yes| E[Rebase: reapply pending edits\non top of fresh server state]
    D -->|No: e.g. permission denied| F[Roll back: undo local edit,\nsurface error to user]
    B -->|No: server transformed it| G[Apply server's transformed version,\nrebase remaining pending edits on it]
```

**Takeaway: "the server disagreed" is not one case — rebase, rollback, and transform-and-continue are three different repairs for three different failures.**

Why does this even come up? Because between the moment a client's edit left the wire and the moment the server processed it, the server's authoritative state may have moved — another client's edit landed first. The server has to decide what "the client's edit" means against the *current* state, not the stale state the client thought it was editing. That's the whole reason `baseVersion` (or an equivalent) travels with the edit: it tells the server "I computed this edit believing the document looked like version 12." If the server is still at version 12, trivial — apply and bump to 13. If the server has moved to version 14 because someone else edited first, the server (or, in simpler designs, the client on rebase) has to reconcile the edit against the newer state.

> **Common misconception:** "Optimistic UI just means show a spinner-free update and fix it later if the server says no." That's true for a single fire-and-forget action like a like-button. In collaborative editing it's not enough, because edits don't arrive in isolation — there's a whole in-flight buffer of them, arriving and confirming out of order, and a rollback of edit #47 has to correctly interact with edits #48 and #49 that were applied on top of it locally. Reconciliation isn't "did this one thing work," it's "replay my entire pending queue against whatever the server just told me is true."

### Why sequence numbers, specifically

It's tempting to think you could match server acks to pending edits by content diffing, or by timestamp, or by just trusting arrival order. All three break:

- **Content diffing** fails when two edits produce the same result (e.g., two different deletes of the same character) — you can't tell which ack belongs to which pending entry.
- **Timestamps** are unreliable across machines with clock skew, and ties happen.
- **Arrival order** breaks the moment you have any retry logic, since a retried edit can arrive after a later one was sent.

A monotonically increasing sequence number, assigned by the client for its own outbound edits, sidesteps all of this: the server's ack always says exactly which sequence number it's acknowledging, so the client does an O(1) or O(log n) lookup into its pending buffer, no guessing.

Sequence numbers also make **idempotent replay** possible, which matters more once you get to Lesson 7 (reconnect and resync) — if a client resends an edit because it wasn't sure the first send made it, the server can recognize "I already applied seq 47" and skip re-applying it, rather than double-counting a duplicate.

### Reconciliation strategies compared

Not every app needs the same amount of reconciliation sophistication. What you build depends on what "the server disagrees" typically means for your data.

| Strategy | What it does | Good fit when | Cost |
|---|---|---|---|
| **Trust and forget** | Apply locally, never really check the ack, just eventually re-sync on reconnect | Presence, cursors, other soft/ephemeral state (see Lessons 2–3) | Cheapest, but wrong for durable data |
| **Rollback on reject** | If server rejects, undo the local edit exactly, show an error | Rare-conflict actions: renaming a doc, deleting a row, anything where "undo and tell the user" is an acceptable UX | Simple to implement, but jarring if conflicts are common |
| **Rebase pending queue** | On any server state change, reapply the still-pending local edits on top of the new base | Text/structured editing with frequent concurrent edits from multiple users | More code, but avoids losing in-flight keystrokes |
| **Server-side transform + client rebase** | Server transforms the incoming edit against what actually happened (OT), or the data type merges automatically (CRDT), then tells the client the result | High-concurrency collaborative editing (Google-Docs-style) | Most complex; this is the subject of Lesson 6 |

You don't need OT or CRDTs to have solid optimistic editing — plenty of production apps get away with "rollback on reject" because true conflicts (two people editing the *exact* same field at the *exact* same moment) are rare enough that a visible correction is tolerable. Reach for rebase-the-pending-queue or full transform-based merging only when conflict frequency or edit granularity (character-by-character, not field-by-field) makes rollbacks feel bad. That judgment call is worth naming explicitly rather than defaulting to the fanciest option.

## The workflow (copy this)

This is the shape of the client-side machinery, independent of language or framework:

1. **Assign a local sequence number to every outbound edit.** Increment a per-client counter (or a per-document counter) each time the user makes a change. This is *separate* from the document's version number — the sequence number identifies *this client's* edit stream, the version number identifies *the document's* state.

2. **Apply the edit to local state immediately, and record it in the pending buffer.** The buffer entry should hold: the edit itself, its sequence number, what document version it was computed against, and (if you're doing rollback rather than rebase) enough information to invert it.

3. **Send the edit to the server asynchronously, tagged with its sequence number and base version.** Don't block the UI thread on this.

4. **On the server, validate against current authoritative state.** Check the base version the client claims. If it matches current state, apply directly and bump the version. If it doesn't, decide (per your chosen strategy) whether to reject, transform, or merge.

5. **Send an ack (or reject, or transformed-result) back to the client, tagged with the same sequence number.**

6. **On the client, use the sequence number to find the matching pending-buffer entry.**
   - If confirmed as sent: remove it from the buffer, done, no visible change.
   - If rejected: roll back that entry's local effect, then replay every *later* entry in the buffer that depended on it (if any), and surface feedback to the user.
   - If transformed: replace the local optimistic result with the server's authoritative result, then rebase every later pending entry on top of it.

7. **Handle out-of-order acks.** Network delivery isn't guaranteed to preserve order. The buffer lookup by sequence number (not by position) is what makes this safe — an ack for seq 45 arriving after seq 46 should still resolve seq 45 correctly.

8. **Bound the pending buffer.** Decide what happens if the server never acks — a timeout that triggers a resync (this leans directly into Lesson 7's reconnect flow) rather than an unbounded, silently-growing buffer.

## Produce the artifact

Design (don't fully implement — pseudocode/diagram is enough) the pending-buffer data structure and reconciliation logic for a shared todo-list app where each edit is one of: `add_item`, `toggle_item`, `delete_item`, `rename_item`.

Your artifact should include:

1. **The pending buffer entry shape.** What fields does one entry need? (sequence number, base version, the edit itself, an inverse operation if you're doing rollback, a status.)
2. **A sequence diagram or written trace** of this scenario: client applies `toggle_item(id=7)` optimistically at version 12. Before the ack arrives, the user also does `rename_item(id=7, "Buy milk")` (still against the optimistic local state). Then the server responds that `toggle_item` was *rejected* because item 7 was deleted by another user in version 13. Walk through exactly what the client does to its buffer and its rendered state — including what happens to the now-orphaned `rename_item` on a deleted item.
3. **One paragraph** stating which reconciliation strategy (from the table above) you'd choose for this app and why — todo-list conflicts are relatively rare and low-stakes compared to text editing, so justify your pick against that.

This forces you to hit the genuinely hard part of reconciliation: a rejection isn't just "undo one thing," it can invalidate edits that were built on top of it.

## Pitfalls

- **Treating the ack as "just a 200 OK."** If you don't tag it with a sequence number, you can't tell *which* pending edit it confirms, especially once retries or rapid edits are in flight.
- **Rebasing only the rejected edit, not the ones that came after it.** If edit #48 assumed edit #47 succeeded, and #47 gets rolled back, #48's premise is now wrong too. You have to walk forward through the buffer, not just patch the one entry.
- **Rendering server truth by wholesale replacing local state.** If a naive client just does "on any server message, re-render everything from server state," it silently discards every optimistic edit still in the pending buffer that the server hasn't caught up to yet — the user's last few keystrokes vanish. Reconciliation must merge server truth with *still-pending* local edits, not overwrite them.
- **Unbounded pending buffers.** If the server never acks (dropped connection, crashed process), and there's no timeout or cap, the buffer grows forever and the client has no signal to trigger a resync. Pair this with Lesson 7's reconnect logic.
- **Assuming optimistic edits are free of authorization checks.** A client can apply an edit locally that the server will reject for permission reasons. The optimism is a UX choice, not a security boundary — always validate server-side (Lesson 8).
- **Conflating the document version with the client's sequence number.** They answer different questions ("what state was I editing against" vs "which of *my* edits is this"). Using one variable for both leads to confusing bugs when multiple clients are involved.
- **Silent rollbacks with no user feedback.** If an edit is rejected and reverted with zero UI signal, the user is left staring at a document that changed for no visible reason. Even a subtle toast or flash beats silence.

## Terms used

- **Optimistic edit** — applying a change to local state before server confirmation, on the assumption it will usually succeed.
- **Pending buffer** (also "in-flight buffer") — the client-side list of edits that have been applied locally but not yet confirmed by the server.
- **Sequence number** — a monotonically increasing identifier the client assigns to its own outbound edits, used to match server acks back to pending-buffer entries regardless of arrival order.
- **Base version** — the document version number a client believed to be current when it computed an edit; sent alongside the edit so the server can detect staleness.
- **Acknowledgment (ack)** — the server's confirmation that a specific sequence-numbered edit was applied as sent.
- **Reconciliation** — the client-side process of updating the pending buffer and rendered state in response to a server response, whether that response confirms, rejects, or transforms the edit.
- **Rollback** — undoing a local optimistic edit because the server rejected it.
- **Rebase** — reapplying still-pending local edits on top of a newer authoritative server state, rather than discarding them.
- **Idempotent replay** — designing edit application so that applying the same sequence-numbered edit twice has the same effect as applying it once, which makes retries and resync safe.

## Going deeper

- Compare this lesson's sequence-number-and-buffer pattern to how offline-first mobile apps queue mutations for later sync — Lesson 10 treats offline as the limit case of "the round trip never comes back," so the same buffer machinery reappears there with a much longer window.
- Read up on how real-world collaborative editors (the public engineering writeups from products like Google Docs or Figma) describe their client-side "local first, server confirms" loop — the vocabulary differs (some call the pending buffer a "history," some call sequence numbers "revision IDs") but the shape is the same three-part pattern from this lesson.
- The rebase strategy in this lesson is a simplified, single-client-centric cousin of what full Operational Transformation does across *all* clients simultaneously — Lesson 6 will make that connection explicit.

## Check yourself

1. Why isn't a plain "success/failure" ack enough — why does the client need a sequence number specifically?
2. A client has three edits in its pending buffer: seq 10, 11, 12. The server rejects seq 10. What's wrong with just removing seq 10 from the buffer and leaving 11 and 12 alone?
3. What's the difference between a document's version number and a client's sequence number? Why can't you use one field for both?
4. Why is optimistic local editing not a substitute for server-side authorization checks?
5. Name one scenario where "rollback on reject" is an acceptable reconciliation strategy, and one where it would feel broken to users. What's the distinguishing factor?

<details><summary>Answers</summary>

1. A plain ack tells you *something* succeeded, but not *which* pending edit it corresponds to — especially once multiple edits are in flight, acks can arrive out of order, or edits can be retried. The sequence number lets the client do an exact lookup into the pending buffer regardless of arrival order.
2. Edits 11 and 12 may have been computed assuming edit 10 succeeded (e.g., they reference an item that seq 10 was supposed to create, or a state that seq 10 was supposed to produce). Simply dropping seq 10 without re-evaluating 11 and 12 can leave the client applying edits against a premise that's no longer true — you have to walk forward and rebase or invalidate them too.
3. The document version describes the authoritative state of the shared data itself ("what does the document look like right now"). The sequence number identifies one client's individual outbound edit stream ("which edit of mine is this"). Conflating them breaks down as soon as more than one client is editing, since every client needs its own sequence numbering but they all share one document version.
4. Optimistic application is purely a client-side UX technique to avoid latency — it says nothing about whether the edit is actually allowed. The server must independently validate every edit against current permissions, because a malicious or out-of-date client could apply (and submit) an edit it has no right to make.
5. Acceptable: a todo-list rename or a document title change, where conflicts are rare, low-stakes, and a visible "that didn't save, try again" is a tolerable interruption. Broken: character-by-character text editing in a busy shared document, where conflicts are frequent and a visible rollback would erase or garble recently typed text — there, rebasing or transforming is needed instead of a blunt rollback. The distinguishing factor is conflict frequency and edit granularity.

</details>

## TL;DR

- Optimistic editing applies changes to local state instantly, before the server confirms, to avoid round-trip latency in the UI.
- The **pending buffer** tracks edits applied locally but not yet confirmed by the server.
- **Sequence numbers** (distinct from the document's version number) let the client match server responses back to the correct pending-buffer entry, even out of order.
- The **base version** sent with each edit tells the server what state the client thought it was editing against, enabling staleness detection.
- Reconciliation on server disagreement isn't one action — it's rollback (undo and inform), rebase (reapply pending edits on new base state), or transform-and-continue (apply the server's adjusted result), chosen per failure type.
- A rejection can invalidate later pending edits that depended on it — reconciliation must walk the whole buffer forward, not patch one entry in isolation.
- Choose your reconciliation strategy based on conflict frequency and stakes: simple rollback is fine for coarse, rare-conflict actions; rebasing or transformation is needed for fine-grained, high-concurrency editing.
- Optimistic application is a UX layer only — it never replaces server-side authorization checks.
- Idempotent replay (safe to apply the same sequence-numbered edit twice) is what makes retries and later reconnect/resync safe — this connects directly to Lesson 7.
