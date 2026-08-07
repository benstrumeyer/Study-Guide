# The Shared Room: Sessions, Rooms, and Authoritative State
> A collaborative session isn't a series of requests — it's a standing membership in a place where the server's copy of the truth outranks yours.

**Tier:** 1/10 - The Shared Room | **Lesson handle:** `the-shared-room`

## Intuition

Think about the difference between ordering food through a delivery app and being seated at a table with three friends sharing a plate of appetizers.

The delivery app is request/response. You open the app, it shows you a menu (a snapshot, true as of the moment it loaded), you place an order, the server processes it, and you get a confirmation. If your friend orders something five seconds later, your app doesn't know. Nothing pushes to you. If you want to know what's happening, you refresh and ask again. Every interaction is a self-contained transaction: request in, response out, connection can close, no memory required between calls.

The shared table is different. You're not "requesting" the appetizer plate — you're sitting at it, continuously, for as long as the meal lasts. When your friend takes the last dumpling, you don't have to ask the waiter for an update — you *see* it happen, because you're present in the same room as the thing you're sharing. Nobody re-explains the state of the plate to you each time something changes; you're just there, and changes land on you automatically. And critically: if you turn to talk to someone at the next table for thirty seconds, the plate keeps changing without you. When you turn back, your mental picture of "what's on the plate" is stale, and you have to reconcile it against what's actually there — not by re-deriving it from scratch, but by noticing what's different.

That's the entire shape of this guide, compressed into a metaphor: **a room you stay inside, a server that owns the truth about what's on the table, and clients whose local picture of that truth is always a little bit behind and needs actively reconciling.** Every lesson after this one is a refinement of one part of that picture — how you detect who's at the table (Presence), how you see their hands moving (Awareness), how the waiter tells every table about a new dish (Fan-out), how you speak before the waiter confirms you can (Optimistic Edits), how two people reaching for the same dumpling get resolved (Conflict Resolution), how you catch up after stepping away (Reconnect), who's even allowed at this table (Authorization), how the restaurant handles ten thousand tables (Scaling), and what happens if you leave the restaurant entirely (Offline).

This lesson is about the room itself, before any of those mechanics exist. If you don't have a firm mental model of "session, room, authoritative state, stale client copy," every later lesson will feel like a grab-bag of unrelated tricks instead of variations on one theme.

## What's actually happening

### Request/response has no memory of you

In a stateless HTTP world, the server doesn't know you exist between requests. Each request carries everything needed to process it (cookies, tokens, whatever), the server does its work against the database, and the response goes back. The server holds no open-ended commitment to you. It doesn't track "Ben is currently looking at document 42." It processes "GET document 42" and forgets you the instant the response is sent. Scaling this is easy specifically *because* there's nothing to hold — any server behind a load balancer can answer any request, because no server needs to remember anything about you from request to request beyond what's in the database.

This model is why REST APIs are simple to reason about and scale. It's also why it's the wrong tool for collaboration. If two people are editing the same document, request/response gives you no way for server-side changes to reach a client that isn't currently asking. Person A saves an edit; person B's browser has no idea until B happens to make another request. You could hack around this with polling — B's browser asks "anything new?" every two seconds — but that's not collaboration, that's a slow-motion approximation of it built entirely out of unrelated requests, and it falls apart the moment you need sub-second responsiveness (a cursor, a live typing indicator) instead of eventual freshness.

### A session is a standing relationship, not a transaction

A realtime collaborative session flips the model. Instead of many independent requests, the client opens one long-lived connection — typically a WebSocket, sometimes WebRTC data channels for peer-to-peer cases — and that connection *is* the relationship. The server now has an ongoing, stateful commitment: "this socket belongs to Ben, who is inside document 42, and I will push him anything that changes in document 42 until this socket closes." That commitment is what makes pushing possible. The server doesn't wait to be asked. It has a live channel and it uses it.

This is a genuinely different contract than HTTP. The socket is not "a slightly longer-lived request." It's infrastructure for an open-ended series of pushes in both directions, and the server now has to hold state about *who is on the other end of this specific socket* — which is exactly the kind of statefulness that plain REST goes out of its way to avoid.

### The room is the unit of "who hears what"

Once you accept that the server holds per-connection state, the next question is: state about *what*? The answer is almost always a room — a named scope that groups together everyone interested in the same slice of the world. "Room" is the generic word; in your product it might be called a document, a board, a channel, a game lobby, a session ID. The name doesn't matter. What matters is the shape: a room has an identity, a set of currently-connected members, and (this is the part people skip) a piece of authoritative state that belongs to the room, not to any individual member.

Rooms exist because fan-out needs a scope. If the server just sprayed every event to every open socket, that would neither be efficient nor correct — the whole point of a room is that changes to document 42 only need to reach the clients currently subscribed to document 42, not every client connected to the whole service. You'll go much deeper on the fan-out mechanics in a later lesson; for now the important idea is just that "room" is the boundary that makes fan-out a well-posed problem instead of a broadcast-to-everyone mess.

### Authoritative state: the server's copy is the only one that counts

Here's the part that trips people up most often, especially if they've spent their career on stateless CRUD APIs. In a collaborative room, the server holds a canonical version of whatever is being shared — the document content, the game board, the shared cursor positions, whatever it is — and that version is defined to be correct *by construction*. Not "probably correct." Not "correct if nothing went wrong." Correct because the server's copy is what everyone's client is trying to converge toward, and any client copy that disagrees with it is, by definition, the one that's wrong.

This matters because it resolves an ambiguity that request/response never has to face: what happens when two people disagree about the current state? In REST, this rarely comes up explicitly, because each request just overwrites whatever it addresses and the "last write" silently wins at the database layer — there's no ongoing shared mental model to violate. In a room, two clients are *simultaneously* looking at the same authoritative state and may take conflicting local actions against it. Someone has to be the referee. That's the server. Not because the server is smarter, but because it's the one place all changes must pass through, so it's the only place with visibility into everything that happened, in what order, from everyone.

Notice this doesn't yet tell you *how* the server merges conflicting edits — that's the job of the Conflict Resolution lesson later in this ladder (LWW vs OT vs CRDT). Right now you just need the organizing principle underneath all three of those strategies: whichever strategy you pick, it's implemented by the server (or a server-trusted algorithm) producing one true sequence of authoritative state, and clients reconciling to it — never the other way around.

### Clients hold a stale, local view — always

If the server holds the one true copy, what does the client hold? A copy. Always a copy, and always potentially stale, for a very physical reason: information takes time to travel. Between the moment something changes on the server and the moment a notification of that change reaches a given client, nonzero time passes — network latency, processing time, queuing. During that window, the client's local view is, technically, wrong. It just doesn't know it yet.

Most of the time this staleness is invisible, because the window is small (tens to low-hundreds of milliseconds) and nothing conflicting happens inside it. But "usually invisible" is not the same as "doesn't exist," and the entire discipline of building a good realtime product is about handling the moments where the staleness *does* become visible: a slow network, a background tab that got throttled, a connection that drops entirely for thirty seconds while someone walks through a building with bad WiFi. Lesson 7 in this ladder is built entirely around that exact scenario — detecting the gap and catching a stale client back up to authoritative truth. Everything about resync, replay, and rebasing is downstream of this one fact: **the client's copy is a cached, aging snapshot, not a live mirror**, and the system has to actively work to keep the gap small and to close it when it widens.

There's a second, subtler consequence: because the client's copy is only a copy, the client's *local actions* (typing a character, moving a cursor, dragging a token) are provisional until the server has seen them and folded them into authoritative state. That provisional-ness is exactly what Lesson 5 (Optimistic Edits) is about — applying an edit locally before confirmation, so the UI feels instant, while quietly tracking that the edit hasn't actually landed yet. You don't need to implement that yet. You just need to see *why* it's necessary: because the client was never authoritative to begin with, "apply it locally" and "it's now true" are two different claims, and conflating them is where a lot of realtime bugs are born.

### Putting the three pieces together

So the full picture, stripped to its essentials:

- **Session** — a standing, stateful connection between one client and the server, replacing the fire-and-forget nature of a request.
- **Room** — the scope that groups sessions with shared interest, and the boundary that fan-out operates within.
- **Authoritative state** — the one true copy, held server-side, that all client copies are trying to track.
- **Stale client view** — the necessary, permanent condition of every client, because information takes time to travel, and which the system must actively narrow rather than assume away.

Every later lesson in this ladder either adds detail to the room (presence, awareness), adds detail to how changes reach clients (fan-out, scaling), adds detail to how clients cope with staleness (optimistic edits, reconnect, offline), or adds detail to how conflicting truths get merged into one authoritative state (conflict resolution) and who's allowed to see it in the first place (authorization). None of it makes sense without this rung underneath it.

```mermaid
sequenceDiagram
    participant A as Client A (Ben)
    participant S as Server (Room 42, authoritative state)
    participant B as Client B (Priya)

    A->>S: Connect, join room 42
    S-->>A: Current authoritative state (snapshot)
    B->>S: Connect, join room 42
    S-->>B: Current authoritative state (snapshot)

    Note over A,B: Both now hold LOCAL COPIES of state as-of join time

    A->>S: Change: set title to "Q3 Plan"
    S->>S: Apply change, state is now new truth
    S-->>A: Ack
    S-->>B: Push: title changed to "Q3 Plan"

    Note over B: B's copy was stale for one round trip,<br/>now reconciled to match server
```
**Both clients start from a server-issued snapshot, then only ever receive deltas — they never independently decide what's true.**

> **Common misconception:** "The client and server are peers keeping their state in sync with each other." They're not peers. The server is authoritative; the client is a cache. This isn't a minor semantic point — it determines who wins when they disagree (the server, always, in the room-based model this guide covers), and it's why every reconciliation mechanic in this ladder flows in one direction: client copies bend toward server truth, never the reverse. (Note: this framing applies to server-authoritative rooms — the dominant real-world pattern this guide teaches. Fully peer-to-peer CRDT systems with no server of record are a different topology, mentioned briefly in Lesson 6 and Lesson 10, where "authoritative" is defined differently.)

### Why this isn't just "a WebSocket with extra steps"

It's worth being explicit about what a raw WebSocket does *not* give you, because the gap is exactly the product layer this whole guide covers. A WebSocket gives you a persistent, bidirectional, ordered byte stream between one client and one server process. That's the transport. It does not give you:

- The concept of a room, or any notion of "which other connections care about the same thing I do."
- Any definition of what "authoritative state" even is for your domain — that's an application-level decision you make, not something the protocol provides.
- Any mechanism for tracking who is present, resyncing after a drop, or resolving conflicting edits.

All of that is built *on top of* the raw connection, at the application layer, by you (or by a framework that's made these decisions for you, like a CRDT library or a realtime BaaS). The rest of this ladder is that application layer, rung by rung. This lesson is the foundation those rungs sit on: accept that you're building a stateful room with one source of truth, and everything else follows as engineering consequences of that acceptance.

## The workflow (copy this)

This is the design conversation to have — with yourself or a team — before writing any realtime code, whenever you're building a new collaborative feature.

1. **Name the room's scope.** What is the unit of "shared interest"? A single document? A workspace? A game match? Write down the identifier scheme (e.g., `room:doc:{docId}`) before writing any connection code.
2. **Decide what "authoritative state" means for this room.** What's the actual data structure the server owns? A JSON blob? A CRDT document? A relational row plus a version counter? This decision ripples into every later lesson (especially conflict resolution), so write it down explicitly rather than letting it emerge accidentally from whatever the first feature needed.
3. **Decide the join contract.** When a client connects and asks to join a room, what does the server send back? At minimum: the current authoritative state (or enough of it to render), plus some notion of "version" or "sequence number" the client can use later to detect gaps (this sets up Lesson 7 — don't skip the version number even if you don't need reconnect logic yet).
4. **Decide the leave contract.** What happens to server-held state about this connection when it disconnects — cleanly (client closes) or uncleanly (network dies, no close frame)? You don't need heartbeats and presence timeouts yet (that's Lesson 2), but you do need to know: does the room's authoritative state change at all when someone leaves, or is it purely a membership question?
5. **Decide who besides the sender hears about a change, and how.** Not the wire format yet — just the shape: does every room member get every change (simple fan-out, fine for small rooms) or is there filtering (only some fields, only some members)? This is a preview of Lesson 4; you're just making sure the room design doesn't foreclose it.
6. **Write down, in one sentence, what a stale client is allowed to do.** Can it render read-only stale data with no indication? Must it show a "reconnecting" indicator past some staleness threshold? Can it keep accepting local edits while stale (optimistic), or must it block input? This single sentence is the seed of your reconnect and optimistic-edit UX, and it's much cheaper to decide now than to retrofit later.

## Produce the artifact

Write a one-page **Room Contract** for a collaborative feature you're building or considering (or the following worked example, if you don't have one on hand: a shared to-do list, editable by up to 8 people at once, no cursors or rich text — just add/check/delete items). It should answer, in your own words, no more than half a page each:

- **Room identity & scope:** What identifies a room? What does it mean for two clients to be "in the same room"?
- **Authoritative state shape:** What data structure lives on the server as the single source of truth? Sketch it (a small JSON shape or a class outline is fine).
- **Join contract:** What does the server send on join, and what does the client do with it before it's allowed to render?
- **Staleness policy:** One sentence — what's a stale client allowed to do before it's caught up?

Producing this now, before any of the later lessons add mechanics, forces you to notice gaps early. If you can't answer "what's the authoritative state shape" in one sentence, that's a sign the feature isn't scoped yet — not a sign you should skip ahead to conflict resolution and hope it works out.

## Pitfalls

- **Treating the WebSocket connection itself as the state.** The connection is transport. The room and its authoritative state must be modeled independently of any single socket, because sockets die and reconnect but the room's identity and state should survive that. If your "room" only exists as an in-memory list attached to a socket handler, you have no way to resync a reconnecting client — you've conflated the pipe with the water flowing through it.
- **Letting the client be authoritative "just for now."** It's tempting, especially early in a build, to have the client compute the true state and just tell the server about it ("save this whole document"). This works fine solo. It silently breaks the instant a second person joins, because now there are two clients each convinced they're authoritative, and nothing arbitrates between them. Decide authority direction from day one, even for single-user features you expect to become collaborative later.
- **Confusing "connected" with "in a room."** A client can hold an open socket without having joined any room-scoped state (e.g., mid-authentication, or browsing a document list before opening one). Don't assume socket-open implies room-member; model the join/leave as an explicit action distinct from connect/disconnect, or your presence and fan-out logic (later lessons) will have off-by-one membership bugs.
- **No version or sequence number on the initial snapshot.** If the join response doesn't include some marker of "this state is current as of X," you have no cheap way to detect, later, whether a reconnecting client missed anything. Retrofitting a version number after the fact usually means a breaking change to every client. Put it in from the start even if you don't use it yet.
- **Assuming staleness is rare enough to ignore.** On a good connection, the client is stale for milliseconds and it never matters. The bugs that actually reach production come from the tail: someone's laptop sleeps, a corporate VPN hiccups, a phone goes through a tunnel. If your design has no explicit answer for "what does the UI do when the client is stale for 30 seconds," you don't have a finished design — you have a demo that only works on fast, stable WiFi.

## Terms used

- **Session** — a standing, stateful connection between a specific client and the server, typically backed by a WebSocket or similar, that persists across multiple exchanges rather than being torn down after one request.
- **Room** — a named scope grouping together the sessions that share interest in the same piece of state; the unit fan-out operates within.
- **Authoritative state** — the server-held, canonical version of the shared data for a room; the copy all clients are trying to converge toward, and the one that wins in any disagreement.
- **Client-local state / stale view** — the client's cached copy of authoritative state, which is correct as of some point in the past and ages continuously until refreshed by a new update from the server.
- **Snapshot** — a full copy of current authoritative state, sent to a client (typically on join, or after a large gap) as opposed to an incremental delta.
- **Delta / update** — an incremental change pushed to clients after the initial snapshot, describing what changed rather than resending the whole state.
- **Join / leave contract** — the explicit protocol for entering and exiting a room's membership, distinct from the underlying connection opening or closing.
- **Version / sequence number** — a monotonically increasing marker attached to authoritative state or to updates, used later (Lesson 7) to detect how far behind a reconnecting client has fallen.

## Going deeper

- **Read the WebSocket protocol basics** (RFC 6455 overview, or any solid summary) if you've never worked below a library abstraction — understanding that it's a raw, ordered, bidirectional frame stream (not "HTTP but pushy") clarifies why *everything* described in this lesson (rooms, authoritative state, join contracts) is something you build, not something the protocol gives you for free.
- **Look at how one real product documents its room model** — for example, how a collaborative editor or a multiplayer game engine describes "joining a session" in its own docs. Notice how much of their public API surface is really just formalized versions of the join contract and staleness policy this lesson asked you to write down.
- **Sit with the client/server asymmetry until it's boring.** A good exercise: for any collaborative app you use daily (a shared doc, a group chat, a multiplayer game), try to guess what its authoritative state shape probably is, just from watching how it behaves when you go offline and come back. This is genuinely good practice for the judgment this whole ladder is building toward.

## Check yourself

1. Why can't request/response (plain HTTP) push a change from one client to another without the second client asking again?
2. What's the difference between a "connection" and a "room," and why does conflating them cause bugs?
3. Why must the server, and not any client, hold the authoritative copy of shared state in a collaborative room?
4. A client has been open in a background tab for 40 seconds while its laptop was asleep. In terms of this lesson's vocabulary, what has happened to its relationship with the room's authoritative state?
5. Why should the initial join response include a version/sequence marker even if you have no reconnect logic yet?

<details><summary>Answers</summary>

1. HTTP is stateless and transactional — the server doesn't hold an open channel to any client between requests, so it has no way to proactively notify one client of something that happened as a result of another client's separate, unrelated request. There's no persistent session for the server to push through.
2. A connection is the transport-level link (e.g., an open WebSocket) between one client and the server. A room is an application-level scope that groups together the connections currently interested in the same shared state. A client can be connected without being in any room (or between rooms), so treating "socket is open" as equivalent to "client is a room member" produces incorrect membership and fan-out logic.
3. Because multiple clients can take conflicting actions against the same shared state at effectively the same time, and something has to arbitrate what "really" happened and in what order. The server is the only party that sees all changes from all clients, so it's the only place that can serve as a consistent referee; if two clients were each allowed to consider themselves authoritative, there would be no way to reconcile their disagreement.
4. Its local copy of the room's authoritative state has become stale — it may have missed however many changes happened during the 40 seconds — and the gap between its local view and the server's true state has grown without the client's ownn knowledge. It needs some mechanism (covered in Lesson 7) to detect that gap and reconcile.
5. Without a version/sequence marker, a client that reconnects after a gap has no cheap way to tell the server "here's what I last knew" or for the server to tell "how far behind is this client." Retrofitting that marker later typically requires changing every client's join/reconnect logic, so it's much cheaper to include it from the very first version of the join contract even before any reconnect handling exists.

</details>

## TL;DR

- Realtime collaboration replaces stateless request/response with a **session**: a standing, stateful connection the server can push through at any time, not just in reply to a request.
- A **room** is the scope that groups sessions sharing interest in the same state — it's the boundary fan-out operates within, and it's distinct from the raw connection itself.
- The server holds **authoritative state** — the one true copy of what's shared. Client copies are never authoritative; they're caches that bend toward the server's truth, not the reverse.
- Every client's local view is **stale by construction**, because information takes nonzero time to travel — this is normal, not a bug, and the whole discipline of realtime engineering is about keeping that staleness small and closing it when it widens.
- Design the **join contract** (what does joining a room hand you, including a version marker) and the **staleness policy** (what can a stale client do) before writing connection code — retrofitting either is expensive.
- Everything later in this ladder — presence, awareness, fan-out, optimistic edits, conflict resolution, reconnect, authorization, scaling, offline — is a refinement of one of these four ideas: session, room, authoritative state, or the stale client view that has to be reconciled to it.
