# Realtime Collaboration — Rate Yourself 1-10

> Read each level top to bottom. Your level is the **highest one where every descriptor is true without looking anything up**. Be honest — the ladder only works if you start on the right rung. This guide covers the **product layer above the socket** (presence, edits, conflict, resync, scale); the raw transport — WebSocket frames, WebRTC, heartbeat protocols — lives in the networking guides.

## Level 1 — The Shared Room
- You can explain how a persistent collaborative session differs from a request/response call, and why "the server hangs up" is the wrong mental model for it.
- You can describe a room/channel as the unit that groups who and what is shared, and say why the server holds authoritative state while each client holds a possibly-stale local view.
- You can name one real product (a doc editor, a design tool, a chat) and point at which parts are "shared room" and which are just normal pages.

## Level 2 — Presence
- You can explain presence as the simplest piece of shared state and sketch how join and leave events update a "who is here" list.
- You can explain why a heartbeat plus a timeout is needed to notice a silent disconnect (dead battery, dropped tunnel) that never sends a clean "leave."
- You can say why presence is soft, expiring state rather than durable data, and what "last-seen" buys you.

## Level 3 — Awareness
- You can distinguish awareness signals (cursors, selections, typing indicators) from document edits, and explain why awareness is broadcast on a separate, lossy channel.
- You can explain why you throttle and coalesce cursor updates instead of sending every pixel, and roughly what rate is sane.
- You can say why awareness data is deliberately never persisted, and what client-side interpolation is doing when a remote cursor glides smoothly.

## Level 4 — Fan-out
- You can explain what a subscription is and how it differs from a one-shot query — register interest once, receive every future update.
- You can describe the server-side subscription registry (who is watching what) and how one incoming change fans out to N outgoing messages.
- You can explain fan-out amplification and why a room with many subscribers is the cost that scaling will later have to pay.

## Level 5 — Optimistic Edits
- You can explain why collaborative UX applies an edit locally *before* the server confirms it, and what round-trip that optimism is hiding.
- You can describe the pending-vs-confirmed model: an in-flight buffer of unacknowledged edits, per-client sequence numbers, and server acknowledgements.
- You can walk through what happens when the server rejects or reorders an optimistic edit — rollback or rebase — and why you kept a copy specifically for that case.

## Level 6 — Making Edits Converge
- You can define convergence (all views end identical) and intention preservation (each user's meaning survives), and say why a lock defeats the purpose of collaboration.
- You can contrast Last-Write-Wins, Operational Transformation, and CRDTs *qualitatively* — what each does, that OT needs a central authority and CRDTs don't, and the price each pays (LWW loses data, OT is hard to get right, CRDTs carry metadata).
- You can look at a real feature (a shared counter, a text doc, a kanban board) and argue which conflict strategy fits, without hand-waving "we'll just merge it."

## Level 7 — Closing the Gap
- You can explain why reconnecting is not just reopening the socket, and frame it as "what did I miss, and how do I catch up before trusting my screen?"
- You can walk the full 30-second-outage scenario: detect the gap with version/sequence numbers, then either replay a catch-up delta from the last-seen version or fetch a fresh snapshot and rebase pending edits onto it.
- You can say when the gap is too large to replay (buffer exhausted) so you must snapshot instead, and why replay must be idempotent so re-delivered edits don't double-apply.

## Level 8 — Live Authorization
- You can explain why connect-time authentication alone is insufficient in a long-lived session, and where the check has to also live (on subscribe *and* on every mutation).
- You can design mid-session revocation — downgrade an editor to read-only, kick a viewer, close a document — and forcibly tear down the affected subscription rather than waiting for the next reconnect.
- You can spot where fan-out or presence would leak data past a permission boundary if the authorization filter sat in the wrong place.

## Level 9 — Fan-out at Scale
- You can explain exactly what breaks when you add a second server: two users in the same room on different nodes can't hear each other.
- You can describe a pub/sub backplane (Redis, NATS, a bus) as the fix — every node publishes into and subscribes from one shared pipe — and explain rooms/channels as the sharding unit and sticky sessions as connection affinity.
- You can reason about a hot room (one document, thousands of viewers), fan-out amplification, and why a globally consistent presence list gets expensive at scale.

## Level 10 — Offline and Judgment
- You can frame true offline as the limit case of reconnect (a blip that lasted a week), and describe local-first design: a durable local store, a queue of unsynced mutations, tombstones for deletes, and why CRDTs are the natural offline enabler.
- You can exercise architect judgment about *when not to*: when last-write-wins is genuinely enough, when realtime is overkill and polling or a refresh button is the honest answer, and roughly what buying (Liveblocks, Yjs, Automerge, ElectricSQL, PartyKit) gets you over building.
- You can review a collaborative design and find the classic defects from the diagram alone: connect-time-only auth, non-idempotent replay, unbounded catch-up buffers, presence leaks, and last-write-wins placed where users will silently lose real work.
