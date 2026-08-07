# Realtime Collaboration — Dictionary

**authoritative state** — the version of the data that the server (or a designated leader) treats as the source of truth. When a client's local view disagrees with it, the client is expected to converge to the authoritative state, not the other way around.

**awareness** — the class of ephemeral, non-persisted signals shared between collaborators about what they're doing right now: presence, cursor position, selection, typing status. Distinct from the actual document content — losing awareness state on disconnect is fine; losing document content is not.

**broadcast** — sending one message to every member of a group (a room, channel, or all connected clients) at once, as opposed to sending it to a single recipient.

**catch-up delta log** — a server-held ordered list of changes since some point in time, used to bring a reconnecting client up to date by replaying just what it missed instead of resending the whole document.

**channel** — a named stream of messages that clients subscribe to; often used interchangeably with "topic" or "room" depending on the framework, though some systems distinguish channel (a routing address) from room (a channel plus membership/presence semantics).

**coalescing** — merging several rapid updates into one before sending, so that (for example) ten mouse-move events in 50ms become a single "moved to (x,y)" message instead of ten separate ones.

**connect-time auth** — authorization/authentication checked once, at the moment a client establishes its realtime connection (e.g., validating a token during the WebSocket handshake). Cheap, but stale the instant permissions change afterward.

**conflict resolution** — the general problem of reconciling two or more edits that touched the same data concurrently, so all participants end up agreeing on a single result. Covers the LWW/OT/CRDT strategies below.

**convergence** — the property that, after all pending edits from all participants have been applied (in whatever order they arrive), every replica ends up in the same final state.

**CRDT (conflict-free replicated data type)** — a data structure designed so that concurrent edits from different replicas can be merged automatically and always converge to the same result, regardless of the order operations arrive in, without needing a central server to sequence them. Trades some memory/metadata overhead (e.g., tombstones) for that guarantee.

**ephemeral state** — state that only matters while a session is live and is not persisted or recoverable after — presence, cursor position, "who's typing." If the server restarts, ephemeral state is simply gone and rebuilt from scratch as clients rejoin.

**fan-out** — delivering a single event to many subscribers. The core scaling challenge of realtime systems: one edit in a busy document may need to be pushed to hundreds of open connections.

**fan-out amplification** — the multiplying effect where a small amount of write traffic produces a much larger amount of read/delivery traffic, because each write must be broadcast to every subscriber of that room/topic. A hot room with 10,000 watchers turns 1 edit into 10,000 outbound messages.

**forced teardown** — the server unilaterally closing a client's connection, typically because its authorization was revoked mid-session and it can no longer be allowed to receive further updates.

**heartbeat** — a small periodic message (client→server or both directions) sent purely to prove the connection is still alive, independent of any real data being exchanged.

**hot room** — a room/channel with an unusually large number of subscribers or unusually high update volume, which can overload a single server process or shard if not specifically load-balanced for.

**idempotent replay** — designing delta/catch-up messages so that applying the same one twice (which can happen during reconnect/resync) produces the same result as applying it once, rather than double-applying an edit.

**in-flight buffer** — the client-side holding area for edits that have been sent to the server but not yet acknowledged — needed so the client can roll them back or rebase them if the server's response says something unexpected happened.

**intention preservation** — the goal, in conflict resolution (especially OT), that when two edits are merged, each edit still has the effect its author intended, even though the document changed underneath it (e.g., an insert at position 5 should still land in the "same" conceptual spot even if someone else inserted text before position 5 first).

**interpolation** — smoothing a value (typically a live cursor or avatar position) between the last known real update and the next one, so movement appears continuous on screen even though updates only arrive periodically.

**join event** — the message broadcast (or the internal event fired) when a participant enters a room/channel, used to update everyone else's presence list.

**last-seen** — a timestamp recording the last time a participant was known to be active, used to show "away" status or to detect that a participant has gone silent even before their liveness timeout fully expires.

**last-write-wins (LWW)** — the simplest conflict resolution strategy: when two edits touch the same piece of data, the one with the later timestamp (or later arrival) simply overwrites the other. Simple to implement, but silently discards the losing edit — no merge, no intention preservation.

**leave event** — the message broadcast (or internal event fired) when a participant disconnects or explicitly exits a room/channel, used to update everyone else's presence list.

**liveness timeout** — the duration after which, having missed expected heartbeats, the server (or peer) decides a connection is dead and tears down its associated state (presence, room membership) even if no explicit disconnect was received.

**live cursor** — a visual representation of another participant's cursor or pointer position, kept up to date via a stream of position updates (typically throttled/coalesced/interpolated for smoothness).

**local echo** — immediately showing a user's own action in the UI the instant they perform it, without waiting for the server to confirm it — the visual counterpart of an optimistic update.

**local view** — the copy of the state a given client currently has rendered on screen, which may be temporarily ahead of (optimistic edits) or behind (before resync) the authoritative state.

**local-first** — an architecture philosophy where the client treats its local copy of the data as primary — reads and writes happen locally first, instantly — and syncing with the server/other peers happens in the background, rather than the client being a thin view onto server state.

**offline sync** — the process of reconciling changes a client made while completely disconnected with the server's state once connectivity returns, distinct from reconnect/resync in that the gap may be long and the client kept accepting local writes the whole time.

**operational transformation (OT)** — a conflict resolution technique where each incoming operation is mathematically transformed against operations that happened concurrently before it, so that it can still be applied correctly on top of the current state. Requires a central server to establish a canonical order of operations; historically used by Google Docs.

**optimistic update** — applying a user's edit to the local view immediately, before the server has confirmed it, on the assumption it will succeed — traded for a rollback/reconciliation step if it doesn't.

**pending vs confirmed** — the two-state lifecycle of an optimistic edit: "pending" means sent but not yet acknowledged by the server; "confirmed" means the server has accepted it and it's now part of authoritative state.

**per-document authorization** — checking a user's permission (read/write/comment) against a specific document, not just "is this user logged in" — meaning every subscription and every incoming edit to that document needs its own authorization check, not just a one-time login check.

**permission leak** — a bug class where a client keeps receiving updates for a document/room after their access to it should have been revoked, because the server only checked authorization at connect time (or subscribe time) and never re-checked it.

**persistent session** — a client identity/state that survives across individual connection drops — so that when the underlying WebSocket reconnects, it's recognized as "the same session resuming" rather than a brand-new anonymous connection.

**presence** — the live list of who is currently in a room/document and their status (active, idle, viewing which section), maintained via join/leave events and heartbeats/liveness timeouts.

**pub/sub backplane** — the messaging infrastructure (e.g., Redis pub/sub, Kafka, NATS) that lets multiple server processes fan out events to each other, so a message published by whichever server a client is connected to reaches clients connected to other servers too.

**queued mutations** — edits a client makes while offline or disconnected, held locally in order, waiting to be sent to the server once connectivity is restored.

**rebase** — replaying a client's pending local edits on top of a newer authoritative state (after that state changed from something else, e.g., another user's edit or a server correction), analogous to a git rebase.

**reconnect** — the act of re-establishing a dropped connection; the term for the mechanical retry, as opposed to "state resync," which is what happens with the data once reconnected.

**rollback** — undoing an optimistic local edit because the server rejected it or reconciliation determined it shouldn't have been applied, reverting the local view to match authoritative state.

**room** — a logical grouping of connections/participants who share updates with each other, usually scoped to one document or one collaborative session.

**selection sharing** — broadcasting which range of content (text, cells, objects) another participant currently has selected/highlighted, similar to live cursors but for a range rather than a point.

**sequence number** — a monotonically increasing counter attached to messages/operations so that receivers can detect gaps, ordering, and duplicates — essential for both conflict resolution and idempotent replay during resync.

**server reconciliation** — the process by which the server's response to a client's optimistic edit (accept, reject, or transform) is merged back into that client's local view, resolving the pending edit to confirmed, rejected, or transformed.

**session resume** — reconnecting in a way that reattaches to the same persistent session (same identity, same pending state) rather than starting over as a fresh connection.

**sharding by room** — a scaling technique where different rooms/documents are assigned to different servers/processes, so no single server has to handle fan-out for every room in the system.

**snapshot** — a full copy of a document's state at a point in time, used as a baseline that a catch-up delta log can be replayed on top of, rather than replaying every change since the document was created.

**soft state** — state the system can reconstruct or safely lose without corrupting anything, typically synonymous with ephemeral state (presence, cursors) as opposed to durably persisted document content.

**state resync** — bringing a reconnected client's local view back in line with authoritative state, either via a catch-up delta log (if the gap was short) or a fresh snapshot (if the gap was too long or too many changes happened).

**sticky session** — routing a client's requests/connection consistently to the same backend server instance (e.g., via load balancer affinity), often needed so realtime connections and their in-memory state stay on one process.

**subscription** — a client's registered interest in updates for a particular room/document/topic, tracked so the server knows who to include in fan-out.

**subscription registry** — the server-side bookkeeping structure that tracks which clients are subscribed to which rooms/topics, consulted on every fan-out to determine delivery targets.

**subscription vs query** — the distinction between asking for data once (a query, request/response) and asking to be kept updated about data going forward (a subscription, ongoing push) — a realtime system needs both, since the initial load is usually a query and updates thereafter are a subscription.

**sync boundary** — the point separating "changes that happened while offline/disconnected, now needing reconciliation" from "changes that happen going forward, live" — where offline sync logic hands off to normal realtime flow.

**throttling** — limiting how often updates are sent (e.g., "at most every 50ms") regardless of how fast the underlying events occur, to cap bandwidth/render load — as opposed to coalescing, which merges the skipped updates rather than just dropping them.

**tombstone** — a marker left behind for a deleted item instead of actually removing it, so that other replicas (which may not have seen the delete yet) don't accidentally resurrect it when merging — a standard mechanism CRDTs use to keep deletes conflict-free.

**topic** — the name/key used to route pub/sub messages to the right subscribers; often the underlying primitive that rooms/channels are built on top of.

**typing indicator** — an ephemeral presence signal showing that a participant is currently composing input, typically debounced/timed-out so it disappears if the participant stops typing without explicit notification.

**unicast** — sending a message to exactly one specific recipient, as opposed to broadcasting it to a whole room.

**version vector** — a data structure (one counter per replica/client) attached to state, used to determine causal ordering and detect concurrent vs. sequential edits across replicas — a common building block for both resync logic and CRDTs.

**buy vs build** — the recurring decision of whether to adopt an existing realtime platform (e.g., a managed pub/sub or CRDT-sync service) versus building the presence/fan-out/reconciliation stack in-house; usually justified by build only when the collaboration model is unusual enough that off-the-shelf semantics don't fit, or when the vendor's cost/lock-in outweighs the integration savings.
