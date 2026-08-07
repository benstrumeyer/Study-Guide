# Presence: Who Is Here
> The simplest shared state a realtime system carries — and the first place you learn that "current" is a promise, not a fact.

**Tier:** 2/10 - Presence | **Lesson handle:** `presence`

## Intuition

You open a shared document and see three little avatars in the corner: Maya, Devon, and a name-less gray circle labeled "Guest." That row of avatars is presence — the answer to "who is here right now." It looks trivial. It is not trivial, and the ways it's not trivial are exactly what this lesson is about.

Presence feels like it should be a simple boolean per user: online or offline. But there is no reliable signal for "offline." A network can vanish mid-packet with no goodbye. A laptop can go to sleep. A phone can lose signal in an elevator. None of these send a polite "I'm leaving" message on the way out. So a presence system can never actually know who is here — it can only know who it heard from recently, and infer that silence past a threshold means gone. Presence is a room's best current guess, refreshed on a clock, always slightly stale, and it is the first place in this ladder where you have to design for absence of information as a first-class case, not an edge case.

The room from Lesson 1 gave you a place where the server holds authoritative state and clients hold stale local views. Presence is the first piece of state you'll put in that room, and it teaches the pattern every later lesson reuses: join events, a heartbeat to detect silent failure, a timeout that turns silence into an inferred leave, and a broadcast that tells everyone else the room's guest list just changed.

## What's actually happening

Three ideas, layered:

**1. Presence is a set, not a stream.** At any instant, the room has a *current membership* — a set of {user id, connection id, optional metadata like cursor color or status}. Clients don't want the history of who joined and left over the last hour; they want the set right now, plus deltas as it changes. So a presence system usually does two things: (a) on join, send the *full current set* to the new client so it doesn't have to reconstruct history, and (b) after that, send *incremental* join/leave events to everyone, including the new client. This full-snapshot-then-deltas pattern reappears in Lesson 7 (reconnect and resync) at a much larger scale — presence is the small, low-stakes place you meet it first.

**2. Leaving has two flavors: graceful and silent.** A graceful leave is a message: the client closes its tab cleanly, or the WebSocket sends a close frame, and the server can broadcast a leave event immediately. A silent leave is everything else — a killed process, a dead Wi-Fi radio, a phone that goes into a tunnel. The server gets no message at all. This is the entire reason heartbeats exist. Without them, a silently-disconnected user stays "present" forever, because the server has no mechanism to notice their absence.

**3. Heartbeats convert silence into a decision.** A heartbeat is a small periodic signal — either the client pinging the server ("I'm still here") or the server pinging the client and expecting a pong. The server tracks a last-seen timestamp per connection. A background sweep (or a per-connection timer) checks: has it been longer than the timeout since last-seen? If yes, the server *decides* — unilaterally, without confirmation from the client — that this user has left, evicts them from the room's membership set, and broadcasts a leave event. This is an inference, not a fact. The client might reconnect ten seconds later having missed nothing except a network blip, and now shows up as a fresh join. That flicker — leave-then-immediately-rejoin — is a normal, expected artifact of presence systems, not a bug to chase.

This is why presence data is called **soft state**: it decays if not refreshed. Contrast this with the room's authoritative document content (hard state — durable, doesn't expire on its own). Presence entries carry an implicit expiry baked into the heartbeat timeout. If you've touched Redis TTLs or DNS caching, this is the same shape of idea: data that is correct only until proven stale, refreshed by continued activity rather than stored forever.

> **Common misconception:** "If the WebSocket is open, the user is present." A TCP/WebSocket connection can look open at the OS level for a long time after the actual network path has died — routers drop state, mobile radios sleep, NAT tables expire silent connections without telling either end. You cannot rely on the transport's own connection state to mean "the human is here." You need an application-level heartbeat that actively confirms liveness, because the transport will lie to you by omission.

## The workflow (copy this)

This is the shape you implement whenever you build presence, whatever the transport:

1. **Define the presence record.** Minimal: `{ userId, connectionId, joinedAt, lastSeenAt, metadata? }`. Keep it in memory (a map keyed by room, then by connectionId) for a single-process prototype; Lesson 9 covers what changes when this has to live in a shared backplane across multiple servers.
2. **On connect/subscribe to a room:** insert the presence record, broadcast a `join` event to everyone else in the room, and send the *full current membership set* back to the new client.
3. **Start a heartbeat.** Client sends a small ping on an interval (e.g., every 15s) — or the server pings and the client must pong. Every heartbeat received updates `lastSeenAt` for that connection.
4. **Run a timeout sweep.** On an interval (e.g., every 10s), scan for connections where `now - lastSeenAt > timeoutThreshold` (e.g., 30-45s — comfortably more than one missed heartbeat, so a single dropped packet doesn't cause a false eviction). Evict them.
5. **On graceful disconnect (close frame received) or timeout eviction:** remove the presence record and broadcast a `leave` event to the rest of the room.
6. **On reconnect:** treat it as a fresh join. Don't try to silently "resume" the old presence record — the gap already happened, and pretending it didn't is how you get ghost entries that never clean up.

```mermaid
sequenceDiagram
    participant A as Client A
    participant S as Server (room)
    participant B as Client B

    A->>S: connect + subscribe(roomId)
    S->>A: full presence snapshot [B]
    S-->>B: broadcast join(A)
    loop every 15s
        A->>S: heartbeat
        S->>S: update lastSeenAt[A]
    end
    Note over S: network dies silently for A
    A--xS: (heartbeats stop arriving)
    S->>S: sweep: now - lastSeenAt[A] > 30s
    S-->>B: broadcast leave(A)
    Note over A: A reconnects later
    A->>S: connect + subscribe(roomId)
    S->>A: full presence snapshot [B]
    S-->>B: broadcast join(A)
```
**The server never asks permission to declare someone gone — it infers absence from silence, on its own clock, and that inference is the whole mechanism.**

## Produce the artifact

Build a minimal presence tracker — no framework, no real sockets required, just the state machine, so the timeout logic is unambiguous in your head before you wire it to a transport.

Write a small module (any language) with:

- An in-memory store: `Map<connectionId, { userId, roomId, lastSeenAt }>`
- `join(connectionId, userId, roomId)` — inserts the record, returns the current membership list for that room (simulating the "snapshot to new client" step)
- `heartbeat(connectionId)` — updates `lastSeenAt` to now; no-ops (or errors) if the connection isn't known
- `leave(connectionId)` — explicit graceful removal
- `sweep(now, timeoutMs)` — scans all records, evicts and returns the list of `{connectionId, userId, roomId}` that timed out
- A tiny driver script that simulates: two users join a room, one sends heartbeats on schedule, the other stops sending heartbeats halfway through, you advance a fake clock past the timeout, and you assert the silent one gets evicted while the active one doesn't.

Success criteria: running the driver prints a join for both users, then — after the simulated timeout window — exactly one `leave` event for the silent user, with the heartbeating user still present. Then simulate the silent user reconnecting and confirm they show up as a *new* join, not a resumed session — that's the detail most first attempts get wrong, because it's tempting to try to "restore" the old record instead of treating reconnection as a clean new join.

## Pitfalls

- **Timeout too aggressive.** A 5-second timeout with a 5-second heartbeat interval means one dropped packet evicts a fully-present user. Pick a timeout that's at least 2-3x the heartbeat interval so a single missed beat doesn't cause a false leave.
- **Timeout too lax.** A 5-minute timeout means a user who closed their laptop lid shows as present for 5 minutes, confusing everyone else in the room ("why is Devon's cursor frozen"). Presence is a UX signal — staleness has a real cost on the other end, not just a theoretical one.
- **Forgetting the full-snapshot-on-join step.** If a new client only gets future deltas and never the current set, they see an empty room even when three people are already in it. This is the single most common presence bug.
- **Treating a reconnect as a "resume."** Trying to preserve the old connection's state across a gap (rather than doing a clean join) leads to duplicate or ghost entries, especially if the old timeout sweep hasn't fired yet when the new connection arrives. Simplest fix: always evict-then-rejoin, never patch in place.
- **No sweep at all, only reactive checks.** If eviction only happens when someone tries to message the dead connection, a silently-disconnected user can sit in the "present" list indefinitely with nothing ever triggering the check. You need a proactive interval sweep, not just a lazy check-on-use.
- **Broadcasting the heartbeat itself as a presence event.** Heartbeats are plumbing, not content — don't send a `join`-shaped message every 15 seconds to the whole room. Broadcast only on actual join/leave transitions, or you'll flood the room with noise (this is the same principle Lesson 3 leans on harder for cursor data).
- **Conflating presence with authorization.** Being present in a room's member list is not the same as being *allowed* in that room. Presence tracks who's connected; it doesn't replace the access check (Lesson 8) that should have happened before the connection was accepted at all.

## Terms used

- **Presence** — the tracked set of who is currently active in a room; soft, inferred, always slightly stale.
- **Heartbeat** — a small periodic liveness signal (ping/pong) used to detect silent disconnects.
- **Timeout / eviction** — the server's decision, based on elapsed time since the last heartbeat, to treat a connection as gone.
- **Soft state** — data that is only valid until refreshed, and decays (expires) without active renewal, as opposed to durable/authoritative state.
- **Join / leave event** — the delta messages broadcast to a room when membership changes.
- **Full snapshot** — the complete current state sent to a client on join, so it doesn't need history to reconstruct "now."
- **Silent disconnect** — a connection loss with no graceful close signal (dead network, killed process, sleeping device).
- **Graceful disconnect** — a connection loss where the client explicitly signals it's leaving (close frame, explicit leave message).

## Going deeper

- Compare heartbeat *interval* choice across real systems you've used: chat apps often show "online" within seconds of a tab close but take much longer to mark someone "away" after silence — that asymmetry (fast graceful leave, slow inferred leave) is a deliberate UX tradeoff, not an oversight.
- Look at how WebSocket ping/pong frames work at the protocol level (RFC 6455) versus an application-level heartbeat message — some systems use the built-in ping/pong, others roll their own on top because they want the heartbeat payload to carry more than liveness (e.g., last-seen document version).
- Think about what happens to presence during a *scaled* deployment with multiple server processes (Lesson 9 territory): the in-memory map from this lesson only works because everything's on one process. The moment a room's members are spread across two servers, "the current membership set" has to live somewhere both servers can see it.
- Consider mobile-specific heartbeat costs: a phone waking up every 15 seconds to send a heartbeat drains battery and radio budget faster than a desktop tab. Production systems often lengthen intervals or piggyback heartbeats on other traffic for mobile clients — a real cost that pure desktop thinking misses.

## Check yourself

<details>
<summary>1. Why can't a server just watch for the WebSocket to close in order to detect that a user left?</summary>
Because a connection can die silently — a dead network path, a sleeping device, a dropped NAT mapping — without ever sending a close frame. The transport can appear open at the OS level long after the user is actually gone, so an application-level heartbeat is needed to actively confirm liveness rather than passively wait for a close signal.
</details>

<details>
<summary>2. What two things must happen when a new client joins a room's presence, and why are both necessary?</summary>
The client must receive a full snapshot of the current membership set (so it immediately knows who's already there), and the rest of the room must receive an incremental join event about the new client (so their existing views update). Without the snapshot, new clients see an empty room; without the broadcast, existing clients never learn about the newcomer.
</details>

<details>
<summary>3. Why should the timeout threshold be meaningfully longer than the heartbeat interval, rather than equal to it?</summary>
If they're equal (or close), a single dropped packet or brief network hiccup will cause a false eviction of a user who is actually still present, causing flicker and false leave/rejoin events. A threshold of roughly 2-3x the heartbeat interval tolerates one missed beat without misreading it as a disconnect.
</details>

<details>
<summary>4. A user's connection times out and gets evicted, then reconnects 10 seconds later. Should the server try to restore their old presence record, or treat it as a new join?</summary>
Treat it as a new join. Trying to resume the old record in place risks duplicate or ghost entries (especially if the timeout sweep and the reconnect race each other), and the gap already happened regardless of how short it was. Clean evict-then-rejoin is simpler and avoids that whole class of bugs.
</details>

<details>
<summary>5. Why is presence called "soft state," and what's the durable-state contrast?</summary>
Presence is soft because it's inferred and decays without active renewal — it's only correct as of the last heartbeat, and a sweep can silently reclassify it. This contrasts with a room's authoritative document content (hard/durable state), which persists correctly until explicitly changed, with no timeout or expiry built in.
</details>

## TL;DR

- Presence is the room's best current guess at "who is here," not a guaranteed fact — it is soft state that decays without renewal.
- A connection can die silently (no close frame) — heartbeats exist specifically to detect this, since the transport alone can't be trusted to report absence.
- The server infers a leave by timeout: no heartbeat within a threshold means evict and broadcast, without confirmation from the client.
- Set the timeout to roughly 2-3x the heartbeat interval so one missed beat doesn't cause a false eviction.
- New clients need a full membership snapshot on join, plus incremental join/leave deltas afterward — both are required, neither substitutes for the other.
- Reconnection after a timeout should be treated as a fresh join, never a silent resume of the old record.
- Heartbeats are plumbing — don't broadcast them to the room as if they were content; only broadcast actual join/leave transitions.
- Presence tells you who's connected, not who's authorized — it is not an access-control mechanism.
- The leave-then-rejoin flicker after a brief network blip is expected behavior, not a bug.
