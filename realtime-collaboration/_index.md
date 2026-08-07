# Realtime Collaboration

> The product layer above WebSockets/WebRTC.

A 10-rung ladder from beginner to mastery.

- [Rate yourself](./rubric.md)
- [The route up (concepts)](./concepts.md)
- [Dictionary](./dictionary.md)
- [High-level lesson (mobile mini-course)](./high-level-lesson.md)

## Lessons

| # | Lesson | What you get |
|---|--------|--------------|
| 1 | [The Shared Room: Sessions, Rooms, and Authoritative State](./lessons/L01-the-shared-room.md) | How a persistent collaborative session differs from request/response — a room clients stay inside, a server holding authoritative state, and clients holding stale local views. |
| 2 | [Presence: Who Is Here](./lessons/L02-presence.md) | The simplest shared state — join/leave events, heartbeats and timeouts to catch silent disconnects, and presence as soft, expiring data that is only ever approximately true. |
| 3 | [Live Cursors and Awareness](./lessons/L03-live-cursors-awareness.md) | High-frequency ephemeral signals — cursors, selections, typing indicators — broadcast on a separate lossy channel, throttled and coalesced, interpolated for smoothness, and never persisted. |
| 4 | [Subscriptions and Fan-out](./lessons/L04-subscriptions-and-fanout.md) | How a client registers interest once and the server pushes every future update — the subscription registry, one change fanning out to N sockets, and subscriptions vs queries. |
| 5 | [Optimistic Local Edits and Reconciliation](./lessons/L05-optimistic-edits-reconciliation.md) | Applying edits locally the instant they happen, tracking pending vs confirmed state with an in-flight buffer and sequence numbers, and rolling back or rebasing when the server disagrees. |
| 6 | [Conflict Resolution: LWW vs OT vs CRDT](./lessons/L06-conflict-resolution.md) | Making concurrent edits converge while preserving intention — the three qualitative families of last-write-wins, operational transformation, and CRDTs, and what each one costs. |
| 7 | [Reconnect and State Resync](./lessons/L07-reconnect-and-resync.md) | The 30-second-outage scenario — detecting the gap with version numbers, then replaying a catch-up delta or fetching a fresh snapshot and rebasing pending edits, with idempotent replay. |
| 8 | [Per-Document Authorization](./lessons/L08-per-document-authorization.md) | Authorization inside a long-lived session — checking on subscribe and on every mutation, mid-session revocation and forced teardown, and closing fan-out and presence leaks. |
| 9 | [Scaling Fan-out: Pub/Sub, Rooms, and Sharding](./lessons/L09-scaling-fanout.md) | Why one process can't hold every connection — a pub/sub backplane so same-room users on different nodes can hear each other, rooms as the sharding unit, sticky sessions, and hot rooms. |
| 10 | [Offline, Sync, and Architect Judgment](./lessons/L10-offline-sync-and-judgment.md) | Offline as the limit case of reconnect — local-first stores, queued mutations, tombstones, CRDTs as the offline enabler — plus the judgment of when to buy, when to build, and when realtime is overkill. |
