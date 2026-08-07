# Realtime Collaboration — The Route Up

> Ten rungs from "what is a shared room" to architect-level judgment about multi-user correctness. The **transport** — how a WebSocket or WebRTC data channel actually moves bytes — lives in the websockets/networking guides; this ladder is the **product layer above the socket**: presence, live cursors, subscriptions and fan-out, optimistic edits, conflict resolution, reconnect and resync, per-document authorization, scaling, and offline sync. The load-bearing scenario the whole ladder builds toward: *a client drops for 30 seconds inside a tunnel, then rejoins with correct, converged state.* Canon: Kleppmann on CRDTs and local-first software; the operational-transform and Yjs/Automerge literature.

Each rung assumes only the rungs below it. Read the lesson, produce the artifact, self-check against the rubric, then climb.

---

## Rung 1 — The Shared Room
**Cluster:** what realtime collaboration is and how it differs from request/response; the shift from a stateless call you hang up to a persistent **session** you stay inside; the **room** (a.k.a. channel/topic) as the unit of "who and what is grouped together"; the server holds **authoritative state**, each client holds a **local view** that can lag; broadcast (tell everyone in the room) vs unicast (tell one client); why every hard problem later is a consequence of many views of one shared truth drifting apart.

**Handle:** *Request/response is a phone call you hang up; collaboration is a room you stay in — and everyone in the room is looking at their own slightly-stale copy of the same whiteboard.*

Lesson: [L01 — The Shared Room](./lessons/L01-the-shared-room.md)

## Rung 2 — Presence
**Cluster:** presence as the simplest shared state — *who is currently here*; join and leave events; **soft/ephemeral state** that expires vs durable state that persists; **heartbeats** and liveness timeouts; why a silent disconnect (dead socket, dead battery) needs a timeout to be noticed at all; last-seen; presence as data that is only ever approximately true.

**Handle:** *Presence is a guest list written in pencil — it's only true until the next heartbeat fails to arrive.*

Lesson: [L02 — Presence: Who Is Here](./lessons/L02-presence.md)

## Rung 3 — Awareness
**Cluster:** live cursors, text selections, typing indicators — high-frequency **ephemeral awareness** signals; broadcasting them to the room; **throttling and coalescing** (you don't send every mouse pixel — you send the latest at a capped rate); client-side **interpolation** to smooth motion; why awareness data is deliberately **lossy and never persisted**; the awareness channel as separate from the document-edit channel.

**Handle:** *Awareness is gossip, not record — send it fast, send it lossy, and never write it down.*

Lesson: [L03 — Live Cursors and Awareness](./lessons/L03-live-cursors-awareness.md)

## Rung 4 — Fan-out
**Cluster:** **subscriptions** — a client registers interest in a room/document once and the server remembers to push it every future update; the **subscription registry** (who is watching what) as the core server-side data structure; **fan-out** — one incoming change becomes N outgoing messages; the difference between a subscription (standing, push) and a query (one-shot, pull); routing a message to exactly the right set of sockets; fan-out amplification as the cost that scaling later must pay.

**Handle:** *A subscription is a standing query that pushes — you register your interest once, and the server takes on the duty of telling you every time.*

Lesson: [L04 — Subscriptions and Fan-out](./lessons/L04-subscriptions-and-fanout.md)

## Rung 5 — Optimistic Edits
**Cluster:** why good collaborative UX **applies the edit locally the instant you make it** instead of waiting for the server; local echo; the **pending vs confirmed** distinction; the in-flight buffer of unacknowledged edits; per-client sequence numbers so the server can acknowledge specific edits; **rollback / rebase** when the server rejects or reorders; the round-trip you're hiding and why hiding it is a promise you must sometimes take back.

**Handle:** *Act first, apologize later — paint the edit on screen instantly, but keep a copy in the pending drawer in case the server disagrees.*

Lesson: [L05 — Optimistic Local Edits and Reconciliation](./lessons/L05-optimistic-edits-reconciliation.md)

## Rung 6 — Making Edits Converge
**Cluster:** the core conflict — two people change the same thing at the same time, and every view must end up identical (**convergence**) while respecting what each user meant (**intention preservation**); the three qualitative families — **Last-Write-Wins** (a timestamp/version decides; dead simple, silently discards the loser), **Operational Transformation** (rewrite each operation against the concurrent operations it didn't know about; needs a central authority; correct but notoriously hard), and **CRDTs** (data structures engineered so any order of merges reaches the same result; no central referee required, at the cost of metadata); why "just use a lock" defeats the point of collaboration.

**Handle:** *Three ways to settle a tie: flip a coin (last-write-wins), hire a referee who rewrites the moves so they fit (OT), or use pieces shaped so they physically can't collide (CRDT).*

Lesson: [L06 — Conflict Resolution: LWW vs OT vs CRDT](./lessons/L06-conflict-resolution.md)

## Rung 7 — Closing the Gap
**Cluster:** the headline scenario — the socket drops for 30 seconds and comes back, and the client's screen is now **stale**; reconnect is not "reopen the socket," it is **"what did I miss, and how do I catch up before I trust my view?"**; detecting the gap with **version/sequence numbers**; the two resync strategies — replay a **catch-up delta log** from the last-seen version, or fetch a **fresh snapshot** and rebase your pending edits onto it; server-side buffering vs unbounded history (and when the gap is too big to replay, so you snapshot instead); **idempotent replay** so re-delivered edits don't double-apply; session resume vs a clean rejoin.

**Handle:** *Reconnecting isn't reopening the socket — it's answering "what did I miss?" and closing the gap before you let the user believe the screen.*

Lesson: [L07 — Reconnect and State Resync](./lessons/L07-reconnect-and-resync.md)

## Rung 8 — Live Authorization
**Cluster:** authorization inside a **long-lived** session, where the connection outlives the check that opened it; **per-document / per-room** read and write rules, not just "is this user logged in"; checking authz on **subscribe AND on every mutation**, because permissions change mid-session; **mid-session revocation** — kicking a viewer, downgrading an editor to read-only, closing a doc — and forcibly tearing down their subscription; why connect-time auth alone is a leak; how fan-out and presence can leak data past a permission boundary if the filter is in the wrong place.

**Handle:** *A subscription outlives the permission that opened it — so re-check on every message, and keep a hand on the door you can slam mid-session.*

Lesson: [L08 — Per-Document Authorization](./lessons/L08-per-document-authorization.md)

## Rung 9 — Fan-out at Scale
**Cluster:** why one process can't hold every connection, and what breaks when you add a second server — two users in the **same room** land on **different nodes** and can't hear each other; the **pub/sub backplane** (Redis, NATS, a message bus) that lets every node publish into and subscribe from one shared pipe; **rooms/channels as the sharding unit**; **sticky sessions** and connection affinity; the **hot-room** problem (one document with 10k viewers) and fan-out amplification; presence and awareness at scale (expiry, gossip, why you can't keep a global consistent list cheaply).

**Handle:** *Two users in one room on two servers can't hear each other — you need a backplane so every node shouts into, and listens to, the same pipe.*

Lesson: [L09 — Scaling Fan-out: Pub/Sub, Rooms, Sharding](./lessons/L09-scaling-fanout.md)

## Rung 10 — Offline and Judgment
**Cluster:** true **offline** as the limit case of reconnect — not a 30-second blip but hours or days; **local-first** architecture; a durable **local store** and a **queue of unsynced mutations**; why CRDTs are the natural offline enabler (they merge without a central referee, which is exactly what an offline client lacks); **tombstones** for deletes that must survive a merge; conflict at the **sync boundary** when a long-offline client returns; and the architect's judgment layer — when last-write-wins is genuinely enough vs when you must pay for CRDT, when realtime is overkill and polling or a refresh button is the honest answer, **buy vs build** (Liveblocks, Yjs, Automerge, ElectricSQL, PartyKit qualitatively), and reviewing a collaborative design for the classic defects (connect-time-only auth, non-idempotent replay, unbounded catch-up buffers, presence leaks, LWW where users will lose real work).

**Handle:** *Offline is just a reconnect that lasted a week — and the architect's real skill is knowing when to pay for that, and when a refresh button is the honest, correct answer.*

Lesson: [L10 — Offline, Sync, and Architect Judgment](./lessons/L10-offline-sync-and-judgment.md)
