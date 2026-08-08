Realtime Collaboration. Everything, in order.

This is every file in this folder joined into one continuous read, in the order to walk through it. Nothing has been removed except code blocks, tables and diagrams, which do not read aloud. The original files are unchanged. Source links are below; the spoken text starts after them.

Source files in order:

1. [Index](https://github.com/benstrumeyer/Study-Guide/blob/main/realtime-collaboration/_index.md)
2. [Rubric](https://github.com/benstrumeyer/Study-Guide/blob/main/realtime-collaboration/rubric.md)
3. [Concepts](https://github.com/benstrumeyer/Study-Guide/blob/main/realtime-collaboration/concepts.md)
4. [High Level Lesson](https://github.com/benstrumeyer/Study-Guide/blob/main/realtime-collaboration/high-level-lesson.md)
5. [The Shared Room](https://github.com/benstrumeyer/Study-Guide/blob/main/realtime-collaboration/lessons/L01-the-shared-room.md)
6. [Presence](https://github.com/benstrumeyer/Study-Guide/blob/main/realtime-collaboration/lessons/L02-presence.md)
7. [Live Cursors Awareness](https://github.com/benstrumeyer/Study-Guide/blob/main/realtime-collaboration/lessons/L03-live-cursors-awareness.md)
8. [Subscriptions And Fanout](https://github.com/benstrumeyer/Study-Guide/blob/main/realtime-collaboration/lessons/L04-subscriptions-and-fanout.md)
9. [Optimistic Edits Reconciliation](https://github.com/benstrumeyer/Study-Guide/blob/main/realtime-collaboration/lessons/L05-optimistic-edits-reconciliation.md)
10. [Conflict Resolution](https://github.com/benstrumeyer/Study-Guide/blob/main/realtime-collaboration/lessons/L06-conflict-resolution.md)
11. [Reconnect And Resync](https://github.com/benstrumeyer/Study-Guide/blob/main/realtime-collaboration/lessons/L07-reconnect-and-resync.md)
12. [Per Document Authorization](https://github.com/benstrumeyer/Study-Guide/blob/main/realtime-collaboration/lessons/L08-per-document-authorization.md)
13. [Scaling Fanout](https://github.com/benstrumeyer/Study-Guide/blob/main/realtime-collaboration/lessons/L09-scaling-fanout.md)
14. [Offline Sync And Judgment](https://github.com/benstrumeyer/Study-Guide/blob/main/realtime-collaboration/lessons/L10-offline-sync-and-judgment.md)
15. [Debug](https://github.com/benstrumeyer/Study-Guide/blob/main/realtime-collaboration/debug.md)
16. [Tools](https://github.com/benstrumeyer/Study-Guide/blob/main/realtime-collaboration/tools.md)
17. [Dictionary](https://github.com/benstrumeyer/Study-Guide/blob/main/realtime-collaboration/dictionary.md)


Part 1. Index.

Realtime Collaboration.
The product layer above WebSockets/WebRTC.

A 10 rung ladder from beginner to mastery.
Rate yourself
The route up (concepts)
Dictionary
High level lesson (mobile mini course)

Lessons.


Part 2. Rubric.

Realtime Collaboration, Rate Yourself 1 10.
Read each level top to bottom. Your level is the highest one where every descriptor is true without looking anything up. Be honest, the ladder only works if you start on the right rung. This guide covers the product layer above the socket (presence, edits, conflict, resync, scale); the raw transport, WebSocket frames, WebRTC, heartbeat protocols, lives in the networking guides.

Level 1, The Shared Room.
You can explain how a persistent collaborative session differs from a request/response call, and why "the server hangs up" is the wrong mental model for it.
You can describe a room/channel as the unit that groups who and what is shared, and say why the server holds authoritative state while each client holds a possibly stale local view.
You can name one real product (a doc editor, a design tool, a chat) and point at which parts are "shared room" and which are just normal pages.

Level 2, Presence.
You can explain presence as the simplest piece of shared state and sketch how join and leave events update a "who is here" list.
You can explain why a heartbeat plus a timeout is needed to notice a silent disconnect (dead battery, dropped tunnel) that never sends a clean "leave."
You can say why presence is soft, expiring state rather than durable data, and what "last seen" buys you.

Level 3, Awareness.
You can distinguish awareness signals (cursors, selections, typing indicators) from document edits, and explain why awareness is broadcast on a separate, lossy channel.
You can explain why you throttle and coalesce cursor updates instead of sending every pixel, and roughly what rate is sane.
You can say why awareness data is deliberately never persisted, and what client side interpolation is doing when a remote cursor glides smoothly.

Level 4, Fan out.
You can explain what a subscription is and how it differs from a one shot query, register interest once, receive every future update.
You can describe the server side subscription registry (who is watching what) and how one incoming change fans out to N outgoing messages.
You can explain fan out amplification and why a room with many subscribers is the cost that scaling will later have to pay.

Level 5, Optimistic Edits.
You can explain why collaborative UX applies an edit locally before the server confirms it, and what round trip that optimism is hiding.
You can describe the pending vs confirmed model: an in flight buffer of unacknowledged edits, per client sequence numbers, and server acknowledgements.
You can walk through what happens when the server rejects or reorders an optimistic edit, rollback or rebase, and why you kept a copy specifically for that case.

Level 6, Making Edits Converge.
You can define convergence (all views end identical) and intention preservation (each user's meaning survives), and say why a lock defeats the purpose of collaboration.
You can contrast Last Write Wins, Operational Transformation, and CRDTs qualitatively, what each does, that OT needs a central authority and CRDTs don't, and the price each pays (LWW loses data, OT is hard to get right, CRDTs carry metadata).
You can look at a real feature (a shared counter, a text doc, a kanban board) and argue which conflict strategy fits, without hand waving "we'll just merge it."

Level 7, Closing the Gap.
You can explain why reconnecting is not just reopening the socket, and frame it as "what did I miss, and how do I catch up before trusting my screen?"
You can walk the full 30 second outage scenario: detect the gap with version/sequence numbers, then either replay a catch up delta from the last seen version or fetch a fresh snapshot and rebase pending edits onto it.
You can say when the gap is too large to replay (buffer exhausted) so you must snapshot instead, and why replay must be idempotent so re delivered edits don't double apply.

Level 8, Live Authorization.
You can explain why connect time authentication alone is insufficient in a long lived session, and where the check has to also live (on subscribe and on every mutation).
You can design mid session revocation, downgrade an editor to read only, kick a viewer, close a document, and forcibly tear down the affected subscription rather than waiting for the next reconnect.
You can spot where fan out or presence would leak data past a permission boundary if the authorization filter sat in the wrong place.

Level 9, Fan out at Scale.
You can explain exactly what breaks when you add a second server: two users in the same room on different nodes can't hear each other.
You can describe a pub/sub backplane (Redis, NATS, a bus) as the fix, every node publishes into and subscribes from one shared pipe, and explain rooms/channels as the sharding unit and sticky sessions as connection affinity.
You can reason about a hot room (one document, thousands of viewers), fan out amplification, and why a globally consistent presence list gets expensive at scale.

Level 10, Offline and Judgment.
You can frame true offline as the limit case of reconnect (a blip that lasted a week), and describe local first design: a durable local store, a queue of unsynced mutations, tombstones for deletes, and why CRDTs are the natural offline enabler.
You can exercise architect judgment about when not to: when last write wins is genuinely enough, when realtime is overkill and polling or a refresh button is the honest answer, and roughly what buying (Liveblocks, Yjs, Automerge, ElectricSQL, PartyKit) gets you over building.
You can review a collaborative design and find the classic defects from the diagram alone: connect time only auth, non idempotent replay, unbounded catch up buffers, presence leaks, and last write wins placed where users will silently lose real work.


Part 3. Concepts.

Realtime Collaboration, The Route Up.
Ten rungs from "what is a shared room" to architect level judgment about multi user correctness. The transport, how a WebSocket or WebRTC data channel actually moves bytes, lives in the websockets/networking guides; this ladder is the product layer above the socket: presence, live cursors, subscriptions and fan out, optimistic edits, conflict resolution, reconnect and resync, per document authorization, scaling, and offline sync. The load bearing scenario the whole ladder builds toward: a client drops for 30 seconds inside a tunnel, then rejoins with correct, converged state. Canon: Kleppmann on CRDTs and local first software; the operational transform and Yjs/Automerge literature.

Each rung assumes only the rungs below it. Read the lesson, produce the artifact, self check against the rubric, then climb.

Rung 1, The Shared Room.

Cluster: what realtime collaboration is and how it differs from request/response; the shift from a stateless call you hang up to a persistent session you stay inside; the room (a.k.a. channel/topic) as the unit of "who and what is grouped together"; the server holds authoritative state, each client holds a local view that can lag; broadcast (tell everyone in the room) vs unicast (tell one client); why every hard problem later is a consequence of many views of one shared truth drifting apart.

Handle: Request/response is a phone call you hang up; collaboration is a room you stay in, and everyone in the room is looking at their own slightly stale copy of the same whiteboard.

Lesson: L01, The Shared Room

Rung 2, Presence.

Cluster: presence as the simplest shared state, who is currently here; join and leave events; soft/ephemeral state that expires vs durable state that persists; heartbeats and liveness timeouts; why a silent disconnect (dead socket, dead battery) needs a timeout to be noticed at all; last seen; presence as data that is only ever approximately true.

Handle: Presence is a guest list written in pencil, it's only true until the next heartbeat fails to arrive.

Lesson: L02, Presence: Who Is Here

Rung 3, Awareness.

Cluster: live cursors, text selections, typing indicators, high frequency ephemeral awareness signals; broadcasting them to the room; throttling and coalescing (you don't send every mouse pixel, you send the latest at a capped rate); client side interpolation to smooth motion; why awareness data is deliberately lossy and never persisted; the awareness channel as separate from the document edit channel.

Handle: Awareness is gossip, not record, send it fast, send it lossy, and never write it down.

Lesson: L03, Live Cursors and Awareness

Rung 4, Fan out.

Cluster: subscriptions, a client registers interest in a room/document once and the server remembers to push it every future update; the subscription registry (who is watching what) as the core server side data structure; fan out, one incoming change becomes N outgoing messages; the difference between a subscription (standing, push) and a query (one shot, pull); routing a message to exactly the right set of sockets; fan out amplification as the cost that scaling later must pay.

Handle: A subscription is a standing query that pushes, you register your interest once, and the server takes on the duty of telling you every time.

Lesson: L04, Subscriptions and Fan out

Rung 5, Optimistic Edits.

Cluster: why good collaborative UX applies the edit locally the instant you make it instead of waiting for the server; local echo; the pending vs confirmed distinction; the in flight buffer of unacknowledged edits; per client sequence numbers so the server can acknowledge specific edits; rollback / rebase when the server rejects or reorders; the round trip you're hiding and why hiding it is a promise you must sometimes take back.

Handle: Act first, apologize later, paint the edit on screen instantly, but keep a copy in the pending drawer in case the server disagrees.

Lesson: L05, Optimistic Local Edits and Reconciliation

Rung 6, Making Edits Converge.

Cluster: the core conflict, two people change the same thing at the same time, and every view must end up identical (convergence) while respecting what each user meant (intention preservation); the three qualitative families, Last Write Wins (a timestamp/version decides; dead simple, silently discards the loser), Operational Transformation (rewrite each operation against the concurrent operations it didn't know about; needs a central authority; correct but notoriously hard), and CRDTs (data structures engineered so any order of merges reaches the same result; no central referee required, at the cost of metadata); why "just use a lock" defeats the point of collaboration.

Handle: Three ways to settle a tie: flip a coin (last write wins), hire a referee who rewrites the moves so they fit (OT), or use pieces shaped so they physically can't collide (CRDT).

Lesson: L06, Conflict Resolution: LWW vs OT vs CRDT

Rung 7, Closing the Gap.

Cluster: the headline scenario, the socket drops for 30 seconds and comes back, and the client's screen is now stale; reconnect is not "reopen the socket," it is "what did I miss, and how do I catch up before I trust my view?"; detecting the gap with version/sequence numbers; the two resync strategies, replay a catch up delta log from the last seen version, or fetch a fresh snapshot and rebase your pending edits onto it; server side buffering vs unbounded history (and when the gap is too big to replay, so you snapshot instead); idempotent replay so re delivered edits don't double apply; session resume vs a clean rejoin.

Handle: Reconnecting isn't reopening the socket, it's answering "what did I miss?" and closing the gap before you let the user believe the screen.

Lesson: L07, Reconnect and State Resync

Rung 8, Live Authorization.

Cluster: authorization inside a long lived session, where the connection outlives the check that opened it; per document / per room read and write rules, not just "is this user logged in"; checking authz on subscribe AND on every mutation, because permissions change mid session; mid session revocation, kicking a viewer, downgrading an editor to read only, closing a doc, and forcibly tearing down their subscription; why connect time auth alone is a leak; how fan out and presence can leak data past a permission boundary if the filter is in the wrong place.

Handle: A subscription outlives the permission that opened it, so re check on every message, and keep a hand on the door you can slam mid session.

Lesson: L08, Per Document Authorization

Rung 9, Fan out at Scale.

Cluster: why one process can't hold every connection, and what breaks when you add a second server, two users in the same room land on different nodes and can't hear each other; the pub/sub backplane (Redis, NATS, a message bus) that lets every node publish into and subscribe from one shared pipe; rooms/channels as the sharding unit; sticky sessions and connection affinity; the hot room problem (one document with 10k viewers) and fan out amplification; presence and awareness at scale (expiry, gossip, why you can't keep a global consistent list cheaply).

Handle: Two users in one room on two servers can't hear each other, you need a backplane so every node shouts into, and listens to, the same pipe.

Lesson: L09, Scaling Fan out: Pub/Sub, Rooms, Sharding

Rung 10, Offline and Judgment.

Cluster: true offline as the limit case of reconnect, not a 30 second blip but hours or days; local first architecture; a durable local store and a queue of unsynced mutations; why CRDTs are the natural offline enabler (they merge without a central referee, which is exactly what an offline client lacks); tombstones for deletes that must survive a merge; conflict at the sync boundary when a long offline client returns; and the architect's judgment layer, when last write wins is genuinely enough vs when you must pay for CRDT, when realtime is overkill and polling or a refresh button is the honest answer, buy vs build (Liveblocks, Yjs, Automerge, ElectricSQL, PartyKit qualitatively), and reviewing a collaborative design for the classic defects (connect time only auth, non idempotent replay, unbounded catch up buffers, presence leaks, LWW where users will lose real work).

Handle: Offline is just a reconnect that lasted a week, and the architect's real skill is knowing when to pay for that, and when a refresh button is the honest, correct answer.

Lesson: L10, Offline, Sync, and Architect Judgment


Part 4. High Level Lesson.

Realtime Collaboration, The High Level Lesson.
One self contained mini course covering the full ten rung ladder: from "what is a shared room" to architect level judgment about multi user correctness. This is the product layer above the socket, presence, live cursors, subscriptions and fan out, optimistic edits, conflict resolution, reconnect and resync, per document authorization, scaling, and offline sync. It does not cover how a WebSocket or WebRTC data channel physically moves bytes; that's the transport layer underneath everything here. The scenario the whole thing builds toward, and the one to keep testing your understanding against as you read: a client drops for 30 seconds inside a tunnel, then rejoins with correct, converged state. By the end you should be able to explain, out loud, why every one of the ten ideas below is a necessary consequence of one fact, many people are looking at copies of the same shared truth, and those copies drift.

This is built for voice Q&A. Read a Part, then try to explain its Handle back in your own words before moving on. Each Part is self contained enough to argue about on its own, but the parts build on each other in order, Part 6 assumes you understand Part 5, Part 10 assumes everything before it.

Part 1, The Shared Room: Sessions, Rooms, and Authoritative State.

Handle: Request/response is a phone call you hang up; collaboration is a room you stay in, and everyone in the room is looking at their own slightly stale copy of the same whiteboard.

The mechanism.

Start with the thing collaboration is not: a normal web request. When you load a page or hit an API, the server does not remember you exist between calls. Each request is self contained, it carries whatever identity or context it needs, gets processed against the database, and the response goes back. The server holds no open commitment to you. It doesn't track "Ben is currently looking at document 42." It answers "GET document 42" and forgets you the moment the response is sent. This statelessness is a feature, not an oversight, it's exactly why REST APIs scale so easily behind a load balancer. Any server can answer any request because no server needs to remember anything about you beyond what's already in the database.

That model has a hole in it the size of collaboration itself: if two people are looking at the same document, request/response gives the server no way to proactively tell person B that person A just changed something. B's browser has no idea until B happens to ask again. You could paper over this with polling, B's browser asks "anything new?" every couple seconds, but that's not collaboration, it's a slow motion imitation of it, and it collapses the moment you need sub second responsiveness: a live cursor, a typing indicator, an instant edit landing on someone else's screen.

Realtime collaboration replaces the transaction with a session, a long lived, typically bidirectional connection (a WebSocket in most product stacks, sometimes a WebRTC data channel for peer to peer cases) that the server can push through at any time, not just in reply to something you asked. The server now holds an ongoing, stateful commitment: "this socket belongs to Ben, who is inside document 42, and I will push him anything that changes in document 42 until this socket closes." That commitment is what makes pushing possible in the first place. It's a genuinely different contract than HTTP, the socket isn't "a slightly longer request," it's infrastructure for an open ended stream of pushes in both directions, and it forces the server to hold per connection state, which is exactly the kind of statefulness plain REST goes out of its way to avoid.

Once the server is holding state about who's connected, the next question is state about what. The answer is almost always a room, a named scope grouping together everyone who cares about the same slice of the world. Call it a document, a board, a channel, a game lobby, a session ID; the name is a product decision, the shape is always the same: a room has an identity, a set of currently connected members, and, this is the part people skip, a piece of authoritative state that belongs to the room itself, not to any one member. Rooms exist because fan out (Part 4) needs a scope. If the server just sprayed every event to every open socket on the service, that's neither efficient nor correct. A room is the boundary that makes "who hears about this change" a well posed question instead of a broadcast to everyone mess.

Here's the piece that trips up engineers coming from stateless CRUD backgrounds most often: in a collaborative room, the server holds a canonical version of whatever's being shared, document content, board state, whatever, and that version is correct by construction. Not "probably correct." Correct because it's the thing every client's copy is trying to converge toward, and any client copy that disagrees with it is, by definition, the wrong one. This resolves an ambiguity request/response never has to face: what happens when two people disagree about the current state, simultaneously, in real time? In REST this rarely surfaces explicitly, each request just overwrites whatever it addresses, and "last write wins" happens silently at the database layer with no ongoing shared mental model to violate. In a room, two people are simultaneously looking at the same authoritative state and can take conflicting actions against it at the same instant. Someone has to be the referee, and it's the server, not because the server is smarter, but because it's the one place every change passes through, so it's the only place with full visibility into what happened, in what order, from everyone. (How the server actually referees, LWW, OT, or CRDT, is Part 6's problem. Right now you just need to know that whichever strategy gets picked, it's implemented server side, and clients reconcile to it, never the other way.)

If the server holds the one true copy, what does the client hold? A copy, always a copy, and always potentially stale, for a purely physical reason: information takes nonzero time to travel. Between the instant something changes on the server and the instant a given client hears about it, latency and processing time pass, and during that window the client's local view is, technically, wrong; it just doesn't know it yet. Most of the time this is invisible because the window is tiny and nothing conflicting happens inside it. But invisible most of the time is not the same as nonexistent, and the entire discipline of realtime engineering is about handling the moments where staleness becomes visible: a slow network, a throttled background tab, a connection that dies for 30 seconds in a tunnel. Every later Part in this course, presence, awareness, optimistic edits, conflict resolution, reconnect, authorization, scaling, offline, is a refinement of one of exactly four ideas: session (the standing connection), room (the scope), authoritative state (the one true copy), or the stale client view that has to actively be reconciled to it.

Worked example.

A shared to do list, editable by up to eight people at once, no cursors, no rich text, just add/check/delete items. The room is. Authoritative state is a JSON array of items held server side. The join contract: when a client connects and asks to join, the server sends back the full current list plus a room level version number (say, ). The client renders from that snapshot. From then on, every add/check/delete a client makes goes to the server first (conceptually, Part 5 will complicate this with optimism), the server applies it, bumps the version, and pushes the delta to every other member of the room. If Priya checks off "buy milk" while Ben is mid typing a new item, Ben's screen updates the instant the server's push arrives, he doesn't have to refresh, and he never had to ask.

Self quiz.
Why can't plain HTTP push a change from one client to another without the second client asking again?
A client has been sitting in a background tab for 40 seconds while the laptop slept. In this Part's vocabulary, what's happened to its relationship to the room's authoritative state?
Why does the server, specifically, have to be the one holding authoritative state, rather than whichever client happens to be first or fastest?

Part 2, Presence: Who Is Here.

Handle: Presence is a guest list written in pencil, it's only true until the next heartbeat fails to arrive.

The mechanism.

Presence is the simplest possible piece of shared state a room can hold: a list of who is currently here. It sounds trivial, surely you just add someone to a list when they connect and remove them when they disconnect?, but "disconnect" is doing an enormous amount of quiet work in that sentence, and almost all of the real difficulty in presence lives inside it.

A clean disconnect is easy: the client closes the socket gracefully, sends a close frame, the server catches the event and removes them from the room's presence list, broadcasts a "left" event to everyone else. That's the join/leave lifecycle working exactly as designed: join event on connect and subscribe, leave event on graceful close, and every other room member gets pushed both.

The problem is that most real disconnects aren't clean. A phone loses signal mid tunnel. A laptop's lid closes without warning the app. A tab gets force quit. A battery dies. In every one of these cases, no close frame is ever sent, the socket just goes silent. From the server's point of view, silence is ambiguous: is this person still here and just not saying anything for a while, or are they gone and the connection is a corpse the server hasn't noticed yet? TCP itself doesn't reliably resolve this, a connection can sit "open" for a long time with no data flowing while the underlying network path is actually dead, especially across NAT and mobile carrier gateways. Nothing about the transport tells you, promptly, that the other end is gone.

The fix is heartbeats: a small periodic ping the client sends (or the server sends and expects a pong back), on a fixed interval, every 15 or 30 seconds is typical. The server tracks the last seen timestamp for each connection, and if too many heartbeat intervals pass without one, it declares the connection dead and fires the leave event itself, even though no close frame ever arrived. This is a liveness timeout, and choosing its length is a real tradeoff: too short, and someone with a momentarily slow network gets falsely marked as gone (a flicker that's annoying and, worse, can trigger downstream cleanup, see Part 8, that shouldn't have fired yet); too long, and a genuinely gone user lingers in the presence list, showing as "here" to everyone else when they very much are not.

This is why presence has to be understood as soft, expiring data, categorically different from the authoritative document state in Part 1. Presence is never a hard fact you can persist and trust, it's a claim with a shelf life, continuously reasserted by heartbeats and continuously at risk of going stale the instant the heartbeats stop. A well designed presence system treats "is online" as "was seen within the timeout window," not as a durable boolean you write once and believe forever. Products that show a green dot next to a user's name are, underneath, running this exact heartbeat and timeout loop, and the green dot is always approximately true, accurate as of the last heartbeat, uncertain for however long the timeout window allows before the next one is due.

A related, gentler idea is last seen: instead of a binary here/gone, keep a timestamp of the last confirmed heartbeat and let the UI show "active 2 minutes ago" for users who've dropped out of the strict presence window but whose absence isn't worth a hard "left" event yet. This softens the false positive problem at the UI layer without changing the underlying mechanism.

Worked example.

Eight people are in the to do list room from Part 1. Each client sends a heartbeat every 20 seconds. The server marks anyone as "away" after 45 seconds of silence (a bit over two missed heartbeats, to tolerate one dropped packet) and fully removes them from presence, broadcasting a "left" event, after 90 seconds. Priya's train enters a tunnel. Her heartbeats stop. At 45 seconds, everyone else's screen shows her as "away", a soft, non committal signal. At 90 seconds, if she still hasn't reconnected, she's removed from the presence list entirely and a "left" event fires. When her train exits the tunnel and her socket reconnects (Part 7's job), she rejoins presence with a fresh "joined" event, the server doesn't try to distinguish "still the same session, briefly quiet" from "genuinely new session," because at the presence layer, it doesn't need to.

Self quiz.
Why can't the server rely on TCP or the socket library alone to tell it a client has disconnected?
What's the difference between a "leave" event triggered by a close frame and one triggered by a heartbeat timeout, and why does the server need both paths?
Why is it a mistake to treat a presence "online" flag as durable, trustworthy data rather than a claim with an expiry?

Part 3, Live Cursors and Awareness.

Handle: Awareness is gossip, not record, send it fast, send it lossy, and never write it down.

The mechanism.

Presence answers "who is here." Awareness answers a faster, noisier question: "what is each of them doing, right now, in fine grained detail", where their cursor is, what they've selected, whether they're currently typing. This is a different category of data from anything in Parts 1, 2, and conflating it with document state or presence is where a lot of naive implementations go wrong.

The defining property of awareness data is that it's high frequency and ephemeral. A cursor can move dozens of times a second as someone drags across a page. If you broadcast every single mouse move event to every other client in the room, verbatim, at native frequency, you generate an enormous amount of network traffic for information that's worthless the instant it's superseded by the next position, nobody cares where your cursor was 40 milliseconds ago, they only care where it is now. This is fundamentally unlike a document edit, where every single insert and delete matters and has to be preserved. A dropped or superseded cursor position is a complete non event. Nothing is lost, because the very next update fully supersedes it.

That property licenses two techniques that would be actively wrong if applied to document edits: throttling and coalescing. Throttling means you don't send every raw event, you cap the outgoing rate (say, at most one cursor update every 50ms per client) and simply drop anything that happens faster than that. Coalescing means that when multiple updates queue up before the next send slot, you don't send all of them, you send only the most recent, because it's the only one that still matters. Together these mean a client dragging its cursor rapidly across the screen might generate 60 raw position events per second internally, but only 20 actually go out over the wire, and the receiving clients never notice the difference, because.interpolation. On the receiving end, rather than snapping a remote cursor instantly to each new position it hears about (which looks jittery and robotic at a throttled update rate), the client animates smoothly from the last known position to the new one over the interval between updates. This is purely a rendering trick, it doesn't change what data is sent, it changes how the receiving client visually presents sparse, throttled updates as continuous motion. The combination of throttle on send and interpolate on receive is what makes a live cursor feel fluid even though the actual network traffic behind it is a fraction of the raw input rate.

The other defining property, just as important: awareness data is never persisted. It doesn't belong in the document's history, it doesn't get saved to a database, and it doesn't participate in undo/redo. If everyone disconnects and reconnects, cursors and typing indicators start from nothing, there's no "last known cursor position" anyone needs to restore, because a cursor position from before a reconnect has no meaning after it. This is a sharp, useful contrast with authoritative document state from Part 1, which absolutely must persist and must be resyncable after a drop (Part 7). Awareness and document state are different enough in their persistence, frequency, and loss tolerance requirements that production systems almost always route them over separate logical channels, sometimes literally separate WebSocket connections or message types, so that a burst of cursor traffic can never delay or crowd out a document edit that actually needs reliable, ordered, persisted delivery.

Worked example.

Four people are editing a shared whiteboard. Each client's mouse fires position events at up to 120Hz while dragging. Each client throttles its own outgoing awareness broadcasts to one every 50ms (20Hz) and coalesces, if three raw positions occur within one 50ms window, only the last is sent. The awareness message itself is tiny and self contained, no version number, no ordering guarantee needed, because a stale awareness message that arrives late is simply overwritten by the next one seconds later. On the receiving side, each client interpolates the other three cursors smoothly between the sparse updates it receives, so all four participants see fluid cursor motion from everyone despite only 20 messages per second per person crossing the wire. If one client's connection briefly hiccups and drops two awareness updates, nothing is lost that matters, the next update simply replaces the gap, invisibly.

Self quiz.
Why is it correct, not sloppy, for an awareness system to deliberately drop some cursor position updates?
What does throttling do differently from coalescing, and why do most awareness systems need both?
Why should awareness (cursors, typing indicators) travel on a logically separate channel from document edits, rather than sharing one stream?

Part 4, Subscriptions and Fan out.

Handle: A subscription is a standing query that pushes, you register your interest once, and the server takes on the duty of telling you every time.

The mechanism.

Everything in Parts 1, 3 assumed the server "just pushes" updates to room members. Part 4 is about the actual server side machinery that makes that true: subscriptions and fan out.

A subscription is the opposite of a query. A query is one shot and pull based: you ask "what's the current state," you get an answer, the relationship ends there, that's what a plain HTTP GET is. A subscription is standing and push based: you register your interest once ("I want to know about changes to document 42"), and the server takes on an ongoing obligation to notify you every time something relevant happens, without you asking again. This is the concrete mechanism underneath the abstract "the server pushes updates" language from Part 1, a client doesn't magically start receiving updates just by having an open socket; it has to explicitly subscribe to the room or document it cares about, and the server has to record that subscription somewhere.

That "somewhere" is the subscription registry, the core server side data structure of this whole layer. Conceptually it's a mapping from room/document identifiers to the set of connections currently subscribed to them. When a client joins a room (Part 1), an entry gets added to this registry. When they leave or disconnect (Part 2), the entry gets removed. Every other mechanism in this course that depends on "the server tells everyone in the room" is, underneath, a lookup into this registry followed by a loop over the results.

Fan out is what happens when a change occurs: one incoming mutation (Priya adds a to do item) becomes N outgoing messages (a push to every other member currently subscribed to that room). The registry answers "who needs to hear about this," and fan out is the act of actually sending it to each of them. This is where the cost of the whole architecture starts to become visible, a single change to a document with 10,000 concurrent viewers means one write turns into 10,000 individual pushes. Part 9 picks this exact problem up at scale; for now, the important idea is just that fan out amplification is real and proportional to room size, and every design decision about room granularity (one giant room vs many small rooms) is implicitly a decision about how much fan out amplification you're signing up for.

It's worth being explicit about why subscriptions, not repeated queries, are the right primitive here at all. You could imagine a world where clients just poll, ask "anything new?" every second, and that does technically work, in the same slow motion imitation sense mentioned in Part 1. But polling pays a fixed cost per client per interval regardless of whether anything changed, and it caps your responsiveness at the polling interval no matter how fast the actual event was. A subscription inverts the cost: it's free (beyond holding the registry entry) when nothing is happening, and it fires the instant something does. This inversion, paying for events, not for time, is the entire reason the push model exists, and it's why every rung of this ladder from here on assumes a working subscription/fan out layer underneath it.

Worked example.

The to do list room from Part 1 has eight subscribed sockets in the registry under. Ben checks off an item. The server: (1) validates and applies the mutation to authoritative state, (2) bumps the room's version number, (3) looks up in the subscription registry and gets back the seven other sockets (excluding Ben's own, which already has local optimistic state, Part 5), (4) sends each of those seven sockets a small delta message. Each of those seven clients applies the delta to their local view without needing to re fetch the whole list. If a ninth client is connected to the service but hasn't joined this particular room (browsing a list of documents, say), it's not in the registry entry for this room and receives nothing, connected is not the same as subscribed.

Self quiz.
What's the structural difference between a query and a subscription, and why does that difference matter for how "pushed updates" actually get delivered?
What is the subscription registry, concretely, and what two lifecycle events (from earlier Parts) update it?
Why does fan out amplification scale with room size, and why does that matter for how you'd design room granularity?

Part 5, Optimistic Local Edits and Reconciliation.

Handle: Act first, apologize later, paint the edit on screen instantly, but keep a copy in the pending drawer in case the server disagrees.

The mechanism.

Here's a UX problem every realtime product has to solve: if you require a client to wait for a server round trip before showing an edit, every keystroke or click feels laggy, even on a fast connection, 100, 200ms of visible delay between "I typed a character" and "I see the character" is enough to feel wrong to a human, even though it's fast by network standards. The fix products actually ship is to apply the edit locally, instantly, before the server has said anything at all, and only reconcile afterward. This is optimistic editing, and it's the mechanism that makes collaborative apps feel as responsive as single player ones despite constantly talking to a server in the background.

The core insight from Part 1 makes this dangerous if done naively: the client was never authoritative. Applying an edit locally and treating it as final are two different claims, and an optimistic system has to actively track the difference between them rather than collapsing the two. This is the pending vs. confirmed distinction. When a user makes an edit, the client:
Applies it immediately to its local rendered view (so the UI updates with zero perceived delay).
Adds it to an in flight buffer, a list of edits that have been applied locally but not yet acknowledged by the server.
Sends it to the server, tagged with a client generated sequence number (or a unique op ID) that lets the server later say precisely which edit it's acknowledging.
Waits for the server's response. On success, the edit moves from pending to confirmed and drops out of the in flight buffer. On rejection or reordering, the client has to roll back or rebase.

The sequence number (or op ID) matters more than it looks like it should. Without a way to name a specific edit, the server's acknowledgment is ambiguous, "your edit succeeded" is meaningless if the client has three unconfirmed edits in flight and doesn't know which one just got confirmed. Tagging every optimistic edit at creation time (not at send time, because a retry after a dropped connection has to reuse the same ID, not generate a new one) is what makes "confirm edit number 7 specifically" possible, and it's also the exact mechanism Part 7 depends on for safe replay after a reconnect.

Rollback is the blunt force response to a rejected edit: the server says no (maybe a permission check failed, maybe a validation rule was violated), and the client simply undoes the local optimistic change, returning the UI to what it looked like before the edit was attempted, ideally with some indication to the user about why, rather than a silent revert that looks like a bug.

Rebase is the more common and more interesting response, and it's what happens not when an edit is rejected outright but when the server accepts it in a different context than the client assumed, for instance, other edits landed in between that shift what "apply this edit" now means. Rebasing means reapplying the pending edit on top of the new, updated base state rather than assuming the world stood still while the edit was in flight. This is the same word, and largely the same idea, as, replaying your local changes onto a new starting point instead of naively concatenating two diverging histories. Part 7 (reconnect) leans on this exact mechanism, scaled up to a whole buffer of pending edits after a connection drop, and Part 6 (conflict resolution) supplies the actual algorithm, LWW, OT, or CRDT, that determines what "reapply on top of a shifted base" concretely means for a given kind of data.

What optimistic editing is, at bottom, is a promise the UI makes on credit: "trust that this worked" is displayed before it's actually confirmed, and the whole design of pending buffers, sequence numbers, and rebase logic exists to make sure that promise can be honestly kept, or honestly retracted, without ever leaving the user staring at a UI state that silently diverged from what the server actually holds.

Worked example.

Ben types "Buy milk" into a new to do item. The instant he hits enter, the client: renders the new item in the list (optimistic apply), assigns it a client generated ID, adds to the in flight buffer, and sends it to the server tagged with. 150ms later, the server responds: accepted, real ID, version 114. The client finds in its pending buffer, swaps the temporary ID for the real one, marks it confirmed, and removes it from the in flight buffer. Ben never saw a loading spinner. Now imagine instead the server rejects it, say, the list has a max item cap and this would exceed it. The client finds in the pending buffer, removes the item from the rendered list (rollback), and shows a small "couldn't add, list is full" toast. Either way, the user's perception of "instant" was honest, because the system was tracking, invisibly, exactly how uncertain that instant update really was.

Self quiz.
Why is applying an edit "locally, instantly" different from treating that edit as final, and what data structure exists specifically to preserve that difference?
Why does the sequence number/op ID need to be generated at edit creation time rather than at send time?
What's the difference between rollback and rebase as responses to a server disagreeing with a pending edit?

Part 6, Conflict Resolution: LWW vs OT vs CRDT.

Handle: Three ways to settle a tie: flip a coin (last write wins), hire a referee who rewrites the moves so they fit (OT), or use pieces shaped so they physically can't collide (CRDT).

The mechanism.

Part 5 assumed edits are basically serialized, a client's optimistic edit gets accepted or rejected, and life goes on. But realtime collaboration's whole premise is that turns don't exist. Two people can be typing into the same paragraph right now, on different connections, with different latencies, neither one waiting for the other's keystroke to land first. The question this Part answers: given two edits that were both made against the same starting state, without either author having seen the other's edit, how does the system produce one final state everyone converges to, without needlessly destroying either person's work?

The crucial definitional move: "concurrent" here does not mean "happened at the same clock time." It means neither author had seen the other edit when they made theirs. Two edits made a full second apart are still concurrent if the second author's client hadn't yet received the first edit when they made theirs. Two edits made in the same millisecond aren't concurrent at all if one author had already seen the other's change applied before making theirs, that's just very fast sequential editing, and it needs no special handling. Concurrency, in this sense, is what breaks the naive assumption every simple merge relies on: that there's an unambiguous "before" and "after."

And the goal you're actually engineering for is convergence, not "nothing was ever lost" and not "the merge is exactly what a human would have chosen." Convergence just means: every client, regardless of what order it happened to receive the edits in, ends up displaying the identical final state. That's a weaker, more achievable bar, and the three families below trade off which additional guarantee (beyond bare convergence) they give you, at what cost.

Last write wins (LWW) resolves conflict by deleting information. Attach a timestamp or monotonic version to each write; when two writes touch the same field, the higher one wins outright and the other is silently discarded, as if it never happened. This is trivial to implement, no merge logic at all, and it's exactly right for data where only the most recent value has any meaning: a presence flag (Part 2), a cursor color, a "currently typing" indicator. It's exactly wrong for anything where the earlier write still carried content worth keeping, two people rewriting different words in the same paragraph, where LWW at the paragraph level throws one person's entire contribution away with no trace.

Operational transformation (OT) resolves conflict by rewriting operations to account for what happened concurrently. Instead of sending "the document is now X," clients send operations, "insert 'the' at position 12," "delete 3 characters at position 40." When the server receives an operation authored against an older document version than it currently holds, it doesn't reject it, it transforms it: adjusts its position/parameters against every operation that landed in between, so applying the transformed version produces what the author intended, just shifted to account for the intervening changes. This is what Google Docs popularized, and it preserves both authors' intent, but the transform functions are notoriously hard to get exactly right. Every pair of operation types (insert insert, insert delete, delete delete, and so on) needs a provably correct transform function, and a subtle bug in even one of them causes documents to silently diverge across clients in ways that are brutal to reproduce. OT also generally needs a central server as the ordering authority, it doesn't extend cleanly to peer to peer or offline first setups, because the whole mechanism assumes there's always something reachable to sequence operations against.

CRDTs (conflict free replicated data types) resolve conflict by making the data structure itself commutative, designed so that any order of applying the same set of concurrent operations produces the same final state, with no central arbiter required at all. The classic trick for text: never actually delete or reorder characters. Each character gets a unique, stable identifier (often a fractional position plus the author's client ID), and "deleting" just marks a character invisible, a tombstone, rather than removing it from the underlying structure. Concurrent inserts near the same position get ordered deterministically by their IDs, so every replica converges on the same visible text without ever needing to ask a server what order things happened in. This is what makes CRDTs the natural fit for offline first and peer to peer collaboration (Part 10 depends on this directly), a client can edit locally, go offline for hours, and merge back in later with a mathematical guarantee of convergence. The cost: CRDTs carry more metadata than the visible content (tombstones and position IDs accumulate and need periodic garbage collection), and reasoning about why a CRDT document ended up in a particular state is less intuitive than replaying a linear log of operations.

The three families are qualitatively different tools, not points on one difficulty spectrum, and picking wrong doesn't just make your code harder, it silently loses users' work in a way nobody notices until someone complains their paragraph vanished. The single most important practical move is to classify per field, not per app: most real products need all three strategies somewhere. Ephemeral, single author, only latest matters state (presence, cursor position, typing flags) wants LWW. Structured text or rich documents where multiple people type concurrently want OT or a CRDT. Independent fields on a shared record edited by different people (one edits the title, another the description) often need no conflict handling at all, because true concurrent edits to the same field are rare enough that plain LWW, routed by field path, is fine.

Worked example.

A shared document body: user A inserts the word "urgent" at position 10; user B, concurrently (neither saw the other's edit), deletes characters 5 through 8. Both started from the same base version. Under LWW at the paragraph level, whichever edit's timestamp is later wins outright and the other is thrown away entirely, if B's delete landed later, A's insert of "urgent" simply vanishes with no trace. Under OT, the server transforms B's delete operation against A's insert (and vice versa for other clients): since A inserted 6 characters before position 10, and B's delete targets positions 5, 8 (before the insert point), the delete's position doesn't need to shift, but a client applying A's insert after already having B's delete needs A's insert position adjusted to account for the 4 characters B removed. Both edits survive, transformed to still mean what their authors intended. Under a CRDT, each character already has a stable position ID independent of numeric offsets, A's insert and B's delete both reference character IDs, not raw positions, so there's no transform step needed at all; the deleted characters get tombstoned, the inserted ones get placed by their IDs, and every replica converges to the same visible text with both edits intact, by construction rather than by a special cased algorithm.

Self quiz.
Why does "concurrent" in this Part mean "neither author had seen the other's edit," rather than "happened at the same clock time"?
A presence field gets written from two of the same user's devices within the same second. Which strategy fits, and why is choosing it not underengineering?
Why does OT generally require a reachable central server, in a way CRDTs don't?

Part 7, Reconnect and State Resync.

Handle: Reconnecting isn't reopening the socket, it's answering "what did I miss?" and closing the gap before you let the user believe the screen.

The mechanism.

This is the headline scenario the whole course points at: someone's editing on a train, the train enters a tunnel, the socket dies silently, not a graceful close, just gone, the way connections die when the underlying network vanishes without sending a close frame. Thirty seconds later the tunnel ends and the socket reconnects. Now the client and the server each have a story to tell, and the stories don't match. The client's story: "here's what I had when we lost each other, and here are the edits I made in the tunnel that I don't know landed." The server's story: "here's everything that happened while you were gone, including edits from other people." Reconnect and resync is the protocol for reconciling those two stories into one, without losing anyone's work and without applying anything twice.

Three genuinely separate problems get bundled under the single word "reconnect," and conflating them is where most implementations go wrong.

Problem one: detecting that a gap happened at all. As Part 2 noted, TCP doesn't reliably tell you a connection died, it can sit nominally "open" for minutes with no data flowing while the actual path is gone. This is why heartbeats matter here too: a missed heartbeat, or the eventual close/error event, is the signal to stop trusting local state as current and to freeze, not discard, the pending edit buffer from Part 5.

Problem two: closing the gap in server state. Every mutation to shared state carries a monotonically increasing version number, scoped per room or document (a single global counter across the whole server tells you nothing useful about one document's specific gap). The client remembers the last version it had confirmed before the drop. On reconnect, its very first message on the new socket sends that number back: "I was at version 47." The server compares it to its current version (say, 52) and now knows precisely what's missing: versions 48 through 52. This version number is the linchpin of the entire mechanism, without it, the server has no cheap way to answer "what did this client miss." It would either have to resend everything (wasteful) or trust the client's account of what it already has (unsafe, and generally wrong).

Problem three: closing the gap in client state. The client didn't just fall behind passively, it may have kept making edits during the outage, edits the server never received. Those live in Part 5's optimistic pending buffer. Resync has to reconcile three things at once: the client's last known confirmed state, the server's authoritative changes made in the meantime, and the client's own unsent pending edits.

The server's reply is one of two shapes, and the choice between them is a cost tradeoff, not a philosophical one. A delta, the sequence of operations between the client's last version and the server's current one, is cheap to send when the gap is small, but only works if the server retained history covering it (a retention window: the last N operations, or the last T minutes, per document, sized around your realistic worst case outage). A snapshot, the full current state, sent wholesale, is always correct and always available, but its cost is proportional to document size regardless of how small the actual gap was, which makes it wasteful for a two second wifi blip on a large document. The typical policy: use delta if, fall back to snapshot otherwise, including when the gap exceeds retention or the log's been compacted.

Once the client has its new base state, via delta or snapshot, applied before touching anything else, because order matters, it doesn't discard its pending buffer. It rebases: reapplies each pending edit on top of the new base and resends it to the server, exactly as if it were a fresh optimistic edit. The server treats each one like any normal incoming mutation: validate, accept or reject, assign the next version, broadcast. For structured text this might literally be an OT transform against everything that happened during the outage; for coarser state it might just be "reapply the field write, let LWW or CRDT merge logic sort it out", Part 6 supplies the actual algorithm this step needs.

The other property this step absolutely requires is idempotent replay: applying the same operation twice must produce the same result as applying it once. Here's why this matters concretely, an edit can genuinely have been sent and accepted by the server right before the drop, with only the acknowledgment lost in the outage. The client can't tell "never arrived" apart from "arrived, but the ack got lost," so on reconnect it will resend anything still marked pending, including edits the server already has. Without a client generated operation ID, created at edit time (not resend time, so it survives being resent unchanged) and checked against a short lived server side dedup table, that resend double applies, an insert happens twice, a counter increments twice, silently.

A useful way to hold the whole thing in your head is as an explicit connection state machine. The single most common bug in real implementations is collapsing "reconnecting" and "resyncing" into one state, treating the socket coming back open (onopen firing) as equivalent to the client being safe to trust again. It isn't. A client is only safe to treat as live once the version handshake has completed and pending edits have been rebased and resent, not the instant the transport reconnects.

Worked example.

Priya is at version 47 when her train enters the tunnel. She keeps editing locally; two edits queue in her pending buffer, tagged and. Meanwhile the server accepts edits from three other people, advancing to version 52. The tunnel ends. Priya's client opens a new socket and immediately sends, not waiting to be asked. The server checks its retention window: 47 to 52 is well within it, so it replies with a delta: the five operations spanning 48 through 52. Priya's client applies those five in order to her stale base, arriving at a base that now matches the server's version 52. Only now does it rebase and on top of that new base and resend them, still tagged with their original IDs. The server processes them normally, assigning versions 53 and 54, and pushes acks back. Priya's UI leaves its "reconnecting" indicator only once those acks land, not when the socket first reopened, and not when the delta first arrived, but only after her own pending work has been confirmed on top of everyone else's.

Self quiz.
Why isn't a bare "socket reconnected" event sufficient grounds to consider a client back in sync?
What single piece of client state makes the delta vs snapshot decision possible at all, and why?
An edit could arrive at the server twice after a reconnect even though the client only meant to send it once. How does that happen, and what specifically prevents it from being applied twice?

Part 8, Per Document Authorization.

Handle: A subscription outlives the permission that opened it, so re check on every message, and keep a hand on the door you can slam mid session.

The mechanism.

Ordinary web authorization is comfortably simple: a request arrives, you check whether this user is allowed to do this thing, and you answer once, per request. Collaborative sessions break that simplicity in a specific way, the connection is long lived, but the permission that let it open in the first place is not guaranteed to still be true five minutes, or five hours, later. A user's access to a document can be revoked, downgraded, or expire while their socket is still open and subscribed to it. Authorization at connect time answers a question ("can this user open this session") that stops being the relevant question the moment anything about their access changes mid session.

This means authorization inside a room has to be checked at (at least) two distinct points, not one. First, on subscribe, when a client asks to join a specific room or document, verify they're allowed to see it before adding them to the subscription registry from Part 4. This is the obvious check, analogous to normal request time authorization, and it's the one most implementations remember. Second, and much more often missed, on every mutation, every single edit a subscribed client sends has to be re checked against their current permission, not the permission they had when they joined. A user who had edit access when they subscribed an hour ago might have been downgraded to read only ten minutes ago; if the server only checked authorization at subscribe time, that downgrade is meaningless until they happen to reconnect, which could be never.

The sharper, harder problem is mid session revocation: someone with active edit access gets kicked from a document, or a document owner sets it to read only for everyone but themselves, or a workspace admin removes a user's access entirely, all while that user's socket is still open, still subscribed, still receiving pushes. Connect time only authorization has no mechanism for this at all; the socket just keeps working exactly as it did before, because nothing ever told it to stop. A correct system needs an explicit forced teardown path: when a permission change happens, the server has to actively find every subscription associated with the now revoked access and tear it down, remove the entry from the subscription registry, close or downgrade the socket, and push an explicit "you no longer have access" message so the client's UI can react honestly instead of just silently stopping receiving updates and looking broken.

There's a specific failure mode worth naming explicitly, because it's the one that turns an authorization bug into a data leak rather than just a UX glitch: fan out and presence leaking data past a permission boundary. If the filter that decides "who's allowed to see this update" lives in the wrong place, say, fan out just pushes to everyone in the subscription registry for a room, and authorization is only checked when the client first joined, then a user whose access was revoked five minutes ago but whose socket hasn't been forcibly torn down yet is still receiving every subsequent edit, in full, over the wire. The client side UI might hide it, but the data already left the server and reached a client it shouldn't have. This is why the fan out step itself (or the mutation acceptance step immediately before it) is the right place for the "is this still an authorized recipient" check to live, not just the join handshake, the check has to be re evaluated at the moment of every send, not cached from the moment of subscribe.

Presence has its own smaller version of this leak: if presence broadcasts "who's currently viewing this document" to everyone subscribed, and a viewer's access gets revoked without their presence entry being cleaned up, other legitimate viewers keep seeing a name in the presence list for someone who, technically, shouldn't even know the document exists anymore. It's a smaller leak than full content, but it's the same underlying bug, permission state and subscription state drifting apart because nothing re synchronizes them on change.

Worked example.

Ben is editing a shared document with edit access. Ten minutes into his session, the document owner revokes his access entirely (removes him from the sharing list). The server's permission change handler does three things: (1) looks up every active subscription tied to Ben's user ID and this document ID in the subscription registry, (2) removes those entries so future fan out no longer reaches him, and (3) pushes an explicit AccessRevoked message down Ben's still open socket before optionally closing it, so his client can show "you no longer have access to this document" instead of just silently going stale. If Ben's client had a pending optimistic edit in flight (Part 5) at the moment of revocation, the server rejects it on arrival, because the mutation time check, not just the stale subscribe time check, catches it, and Ben's client rolls it back rather than showing an edit that will never actually be reflected in the shared document.

Self quiz.
Why is checking authorization only at subscribe time insufficient for a long lived collaborative session?
What two things does a correct "forced teardown" need to do when a user's access is revoked mid session?
Describe concretely how a fan out implementation with authorization checked only at subscribe time could leak document content to a user whose access was already revoked.

Part 9, Scaling Fan out: Pub/Sub, Rooms, and Sharding.

Handle: Two users in one room on two servers can't hear each other, you need a backplane so every node shouts into, and listens to, the same pipe.

The mechanism.

Everything so far quietly assumed one server process holds every connection and every room. That assumption is fine for a small product and breaks the instant you need more capacity than one process (or one machine) can hold. The moment you add a second server node behind a load balancer, a very specific new failure appears: two users in the same room can land on different nodes, and, with nothing else added, they simply can't hear each other. Node A holds User 1's socket and its own in memory subscription registry; Node B holds User 2's socket and a completely separate in memory registry. When User 1 makes an edit, Node A's fan out loop only knows about the sockets it holds. User 2, sitting on Node B, never hears about it, because the change never left Node A's process.

The fix is a pub/sub backplane, a shared messaging layer (Redis pub/sub, NATS, Kafka, or similar) that every server node both publishes into and subscribes from. Instead of a node's fan out logic looping only over its own local sockets, the flow becomes: a mutation lands on whichever node happens to hold the originating socket, that node publishes the change to the backplane under the room's topic, and every node subscribed to that topic (specifically, every node currently holding at least one socket subscribed to that room) receives it and fans it out to its own local sockets. The backplane is what turns "one process's local broadcast" into "every process's shared broadcast," and it's the single piece of infrastructure that makes horizontal scaling of a stateful, session based system possible at all.

Rooms are the natural sharding unit for this whole problem, and it's worth noticing why: because fan out only ever needs to reach members of the same room, you never actually need global knowledge across your whole user base, you only need every node that holds a socket for room X to also be subscribed to room X's topic on the backplane. This means the backplane's fan out cost scales with room membership, not with total connected users across the service, which is exactly the property that made rooms the right abstraction back in Part 1.

A related, separate concept is sticky sessions, routing a given client's reconnect attempts back to the same server node it was previously connected to, when that's advantageous (e.g., the node is holding some cheap to reuse local cache for that session). This is an optimization, not a correctness requirement, precisely because the pub/sub backplane already makes cross node communication correct regardless of which node a client lands on. Don't confuse "sticky sessions are a nice to have for locality" with "sticky sessions are required for correctness", they're not; the backplane is what's required for correctness.

The scaling story has a specific pathology worth naming: the hot room, one document or channel with an unusually large number of concurrent viewers (a company all hands doc, a viral shared board). A hot room breaks the assumption baked into "rooms are the sharding unit" a little, because fan out amplification (Part 4) for that one room can dwarf everything else in the system: a single edit to a 10,000 viewer room means 10,000 individual pushes have to go out, potentially spread across many server nodes, all sourced from one publish on the backplane. Systems that expect to encounter hot rooms often need specific handling for them, more aggressive batching of updates, read only fast paths for viewers who never mutate, or in extreme cases splitting a hot room's fan out across dedicated infrastructure separate from the general pool.

Presence and awareness (Parts 2 and 3) have their own scaling wrinkle worth flagging separately: because they're inherently soft, expiring, and never persisted, you generally can't (and shouldn't try to) maintain one perfectly consistent global presence list across every node cheaply, the cost of keeping a strongly consistent list in sync across nodes fights against the entire "presence is soft and approximately true anyway" premise from Part 2. Most systems instead let presence/awareness ride the same pub/sub backplane as regular fan out, accepting the same brief propagation delay everything else on the backplane has, rather than engineering a separate, stronger consistency mechanism just for who's currently here data that was never meant to be strongly consistent in the first place.

Worked example.

A document editing service runs three server nodes behind a load balancer, backed by a Redis pub/sub backplane. Room currently has five subscribed clients: two on Node A, two on Node B, one on Node C. Node A's client makes an edit. Node A validates and applies it against authoritative state (held, say, in a shared database, not in any one node's memory), then publishes to the Redis channel for. All three nodes are subscribed to that channel because each currently holds at least one local socket for that room. Node A, Node B, and Node C each receive the publish and fan it out to their own local sockets subscribed to, Node A pushes to its other local client, Node B pushes to both of its clients, Node C pushes to its one client. The originating client already has the edit applied optimistically (Part 5) and simply receives its own acknowledgment. Total: one publish, three nodes reached, five clients ultimately updated, none of which required any node to know, in advance, which other nodes held sockets for this room.

Self quiz.
Why does adding a second server node break fan out correctness, and what specific piece of infrastructure fixes it?
Why are rooms a natural sharding unit for a pub/sub backplane, in terms of what a node actually needs to subscribe to?
Why is presence usually allowed to ride the same backplane and accept the same propagation delay as regular document updates, rather than being engineered for stronger consistency?

Part 10, Offline, Sync, and Architect Judgment.

Handle: Offline is just a reconnect that lasted a week, and the architect's real skill is knowing when to pay for that, and when a refresh button is the honest, correct answer.

The mechanism.

Part 7 handled a 30 second tunnel outage: reconnect, diff version numbers, replay a delta or fetch a snapshot, rebase pending edits. The client was offline briefly, but both sides expected the reunion and the gap was small enough to bound cheaply. True offline breaks that assumption in three ways at once. The gap isn't bounded at 30 seconds, it could be a subway tunnel, or it could be three days in a cabin with no signal, and the system has no way to know in advance which. The client can't just buffer and wait for reconnection; a person is actively using the app with zero network right now, and it has to keep working, which means every mutation has to apply locally with essentially zero server round trip, not merely optimistically pending like Part 5, but confidently final until proven otherwise, because "proven otherwise" might not arrive for days. And the reconciliation problem multiplies rather than just growing: instead of one client rejoining after a short gap, you might have three people who each edited the same document offline for a day, all reconnecting within the same minute.

So offline isn't a new problem in kind, it's Part 7's reconnect problem stretched to its breaking point, which forces you to actually use Part 6's full conflict resolution machinery instead of getting away with something as simple as LWW.

Local first storage is the architectural shift that makes true offline possible. A merely optimistic client (Part 5) still treats the server as the source of truth it's racing to confirm against, the pending buffer is a temporary, in memory holding area, and everything assumes reconnection within seconds. A client built for real offline instead treats its own local store, an on device database (IndexedDB, SQLite, a CRDT document store), as authoritative for the user's own experience: reads and writes go there with no network involved, full stop. The server becomes a sync target the local store reconciles with whenever it happens to be reachable, not a gate the local store waits on. Optimistic with reconciliation says "assume yes, correct if wrong, and do it fast because the correction will land in seconds"; local first says "the local copy simply is the document, and syncing is a background concern that might not resolve for a long time."

That shift requires a durable outbox queue in place of Part 5's in memory pending buffer. Every offline write goes into an ordered queue that survives app restarts and device reboots, because offline might outlast the browser tab or even the device being turned off and back on. When connectivity returns, the queue drains in order, and every queued mutation needs the same idempotent replay guarantee Part 7 required: if a send was interrupted mid flight and the client can't tell whether the server got it, resending must be safe, because applying it twice must not double the effect.

Deletion is the sharp edge of offline sync specifically. Imagine client A deletes a document while offline, and client B, independently, also offline, edits that same document. When both reconnect, what happens? If deletion just removes the record outright, there's nothing left to merge B's edit against: either B's edit silently resurrects a document A believed gone, or B's edit is silently dropped with no explanation to B. Tombstones fix this by turning deletion into a write rather than an erasure: mark the record deleted, with its own timestamp/version, and keep it around instead of removing it. Now deletion participates in conflict resolution exactly like any other edit, a later edit can "win" over a tombstone (effectively undeleting), or the tombstone can win and the edit is discarded, but either way it's a resolvable conflict instead of data silently vanishing. The tradeoff: tombstones accumulate and eventually need garbage collection, once you're confident no client is still holding a view old enough to need them.

This is exactly where Part 6's three conflict families stop being equally viable. OT's transform math is defined relative to the server's total order of operations, it fundamentally assumes a reachable central authority to sequence operations against, which is precisely what's missing for a client that's been disconnected for a day. LWW technically still functions offline (every write has a timestamp, latest wins on reconnect), but it silently discards whichever offline client happens to lose that timestamp race, tolerable for a presence flag, unacceptable for a full day of someone's real document edits. CRDTs are the strategy that doesn't need a reachable authority to do its job: any two states, merged in any order, converge to the same result, which is exactly the guarantee needed when clients might reconnect in any order, in any combination, after any length of gap. This isn't a coincidence, CRDTs were largely developed specifically for this problem, and it's why they're the standard mechanism underneath local first software.

And now the closing, most senior level idea of the whole ladder: everything above, local first stores, durable queues, tombstone bookkeeping, a merge strategy that actually converges, a pub/sub backplane, presence heartbeats, awareness throttling, is real, ongoing engineering cost. It's not free to build, and it's not free to operate. A working senior instinct is to ask, before building any of it, whether the product genuinely needs it, and if so, whether to build it or buy it. Three questions drive that call, in order:

First: does this feature actually need live, simultaneous visibility into others' changes, or is "last save wins, refresh to see updates" honestly good enough? A shared settings page two admins might both touch within the same week doesn't need presence, cursors, or CRDTs, it needs a version check on save and a "someone else changed this, reload?" prompt. That's request/response with an optimistic concurrency check, not a realtime session at all. A large fraction of features described internally as "needs to be realtime" don't actually have the underlying requirement that justifies this entire ladder.

Second, if realtime is genuinely required: build or buy? Presence, awareness, fan out, and even CRDT sync are now well served by managed platforms, hosted sync engines, realtime backends as a service, managed pub/sub. Building your own room server, subscription registry, and reconnect/resync pipeline from scratch is a multi month investment that only pays off if realtime collaboration is close to the product's actual differentiator, or if there's a hard requirement (data residency, a conflict model no vendor supports, cost at a specific scale) a vendor genuinely can't meet. If collaboration is a supporting feature rather than the product itself, buying is usually correct, trading a recurring bill for months of engineering time and an ongoing on call burden is a good trade far more often than engineers instinctively assume.

Third, if it needs to be built: does it need to go all the way to full offline and CRDTs, or does "optimistic edits plus reconnect/resync" (Parts 5 and 7) already cover the real usage pattern? Full local first storage with CRDT merge is expensive relative to "gracefully survive brief network drops." Most products with realtime collaboration never need true offline editing, they need to survive spotty coffee shop wifi, which Part 7's reconnect and resync pattern already fully covers. Reach for tombstones and CRDT merge only when users genuinely go offline for extended stretches and keep working while they're gone, field technicians, air gapped environments, deliberate offline by design travel scenarios, not speculatively, "in case someone goes offline" someday.

One last, easy to miss caution: a CRDT's convergence guarantee is not the same thing as correctness. "Converges" means every replica ends up in the same state, full stop, it says nothing about whether that state is what any user actually wanted. Two people independently reordering the same list while both offline will converge to some single order when they reconnect; it may not be either person's intended order. CRDTs remove the "diverged forever" failure mode. They do not remove the "the user is surprised and unhappy with the result" failure mode, and treating "it converges" as "it's correct" is a real, subtle mistake.

Worked example.

A shared whiteboard tool where teams sketch diagrams together. Requirement check: does it need live simultaneous visibility? Yes, sketching together means seeing strokes appear as they happen, which is the core value proposition, not an add on. Does it need true offline editing? Depends on the actual users: if this is an office collaboration tool used on reliable wifi, the answer is no, occasional wifi hiccups are exactly Part 7's territory, and optimistic edits plus reconnect/resync (Parts 5 and 7) fully cover it. If instead this tool targets field teams sketching diagrams at remote job sites with no signal for hours, the answer flips to yes, and the design has to include local first storage, a durable outbox, tombstones for deleted shapes, and CRDT based merge for concurrent stroke edits. The single most expensive component either way is the conflict strategy for concurrent edits to the same shape (Part 6), if that cost, combined with the offline requirement, is more than the team wants to own, that's exactly the signal to walk back up to the build vs buy question and seriously evaluate a managed CRDT sync platform instead of hand building the whole stack.

Self quiz.
Why doesn't OT work well for true offline editing, even though it works fine for Part 7's short outage reconnect case?
What specific problem does a tombstone solve that a plain delete doesn't?
A product manager says "we need CRDTs for our comments feature." What two questions from this Part's judgment framework would you ask before agreeing to build them?
Why is a CRDT's "converges" guarantee not the same as "correct" or "what the user wanted"?

Closing the loop.

Walk back through the scenario the whole course was built around: a client drops for 30 seconds inside a tunnel, then rejoins with correct, converged state. By now you should be able to narrate the whole thing end to end, the client was in a room with authoritative state it held a stale copy of (Part 1); its presence entry ages out via missed heartbeats while it's gone (Part 2); its awareness signals simply stop and need no special handling because they were never persisted (Part 3); its subscription stays registered, so fan out is waiting to resume the moment it's back (Part 4); its optimistic edits during the outage sit safely in a pending buffer, tagged with sequence numbers (Part 5); when it reconnects, the server has to decide how to make its edits converge with everyone else's, using whichever of LWW, OT, or CRDT the field in question calls for (Part 6); the actual reconnect handshake compares version numbers, replays a delta or ships a snapshot, and rebases the pending buffer idempotently on top (Part 7); every one of those messages gets re checked against the client's current permissions, not its permissions from when it first joined (Part 8); if this is a large scale product, all of this is happening through a pub/sub backplane so it doesn't matter which server node the client happens to land on (Part 9); and if the outage had been three days instead of thirty seconds, every one of those mechanisms would still apply, just stretched to their limit, which is exactly when an architect has to ask whether any of this was worth building in the first place (Part 10).

That's the ladder. Ten ideas, one underlying fact: many people, many copies, one truth, and a gap between them that never fully closes, only ever gets managed well or managed badly.


Part 5. The Shared Room.

The Shared Room: Sessions, Rooms, and Authoritative State.
A collaborative session isn't a series of requests, it's a standing membership in a place where the server's copy of the truth outranks yours.

Tier: 1/10 The Shared Room Lesson handle:

Intuition.

Think about the difference between ordering food through a delivery app and being seated at a table with three friends sharing a plate of appetizers.

The delivery app is request/response. You open the app, it shows you a menu (a snapshot, true as of the moment it loaded), you place an order, the server processes it, and you get a confirmation. If your friend orders something five seconds later, your app doesn't know. Nothing pushes to you. If you want to know what's happening, you refresh and ask again. Every interaction is a self contained transaction: request in, response out, connection can close, no memory required between calls.

The shared table is different. You're not "requesting" the appetizer plate, you're sitting at it, continuously, for as long as the meal lasts. When your friend takes the last dumpling, you don't have to ask the waiter for an update, you see it happen, because you're present in the same room as the thing you're sharing. Nobody re explains the state of the plate to you each time something changes; you're just there, and changes land on you automatically. And critically: if you turn to talk to someone at the next table for thirty seconds, the plate keeps changing without you. When you turn back, your mental picture of "what's on the plate" is stale, and you have to reconcile it against what's actually there, not by re deriving it from scratch, but by noticing what's different.

That's the entire shape of this guide, compressed into a metaphor: a room you stay inside, a server that owns the truth about what's on the table, and clients whose local picture of that truth is always a little bit behind and needs actively reconciling. Every lesson after this one is a refinement of one part of that picture, how you detect who's at the table (Presence), how you see their hands moving (Awareness), how the waiter tells every table about a new dish (Fan out), how you speak before the waiter confirms you can (Optimistic Edits), how two people reaching for the same dumpling get resolved (Conflict Resolution), how you catch up after stepping away (Reconnect), who's even allowed at this table (Authorization), how the restaurant handles ten thousand tables (Scaling), and what happens if you leave the restaurant entirely (Offline).

This lesson is about the room itself, before any of those mechanics exist. If you don't have a firm mental model of "session, room, authoritative state, stale client copy," every later lesson will feel like a grab bag of unrelated tricks instead of variations on one theme.

What's actually happening.

Request/response has no memory of you.

In a stateless HTTP world, the server doesn't know you exist between requests. Each request carries everything needed to process it (cookies, tokens, whatever), the server does its work against the database, and the response goes back. The server holds no open ended commitment to you. It doesn't track "Ben is currently looking at document 42." It processes "GET document 42" and forgets you the instant the response is sent. Scaling this is easy specifically because there's nothing to hold, any server behind a load balancer can answer any request, because no server needs to remember anything about you from request to request beyond what's in the database.

This model is why REST APIs are simple to reason about and scale. It's also why it's the wrong tool for collaboration. If two people are editing the same document, request/response gives you no way for server side changes to reach a client that isn't currently asking. Person A saves an edit; person B's browser has no idea until B happens to make another request. You could hack around this with polling, B's browser asks "anything new?" every two seconds, but that's not collaboration, that's a slow motion approximation of it built entirely out of unrelated requests, and it falls apart the moment you need sub second responsiveness (a cursor, a live typing indicator) instead of eventual freshness.

A session is a standing relationship, not a transaction.

A realtime collaborative session flips the model. Instead of many independent requests, the client opens one long lived connection, typically a WebSocket, sometimes WebRTC data channels for peer to peer cases, and that connection is the relationship. The server now has an ongoing, stateful commitment: "this socket belongs to Ben, who is inside document 42, and I will push him anything that changes in document 42 until this socket closes." That commitment is what makes pushing possible. The server doesn't wait to be asked. It has a live channel and it uses it.

This is a genuinely different contract than HTTP. The socket is not "a slightly longer lived request." It's infrastructure for an open ended series of pushes in both directions, and the server now has to hold state about who is on the other end of this specific socket, which is exactly the kind of statefulness that plain REST goes out of its way to avoid.

The room is the unit of "who hears what".

Once you accept that the server holds per connection state, the next question is: state about what? The answer is almost always a room, a named scope that groups together everyone interested in the same slice of the world. "Room" is the generic word; in your product it might be called a document, a board, a channel, a game lobby, a session ID. The name doesn't matter. What matters is the shape: a room has an identity, a set of currently connected members, and (this is the part people skip) a piece of authoritative state that belongs to the room, not to any individual member.

Rooms exist because fan out needs a scope. If the server just sprayed every event to every open socket, that would neither be efficient nor correct, the whole point of a room is that changes to document 42 only need to reach the clients currently subscribed to document 42, not every client connected to the whole service. You'll go much deeper on the fan out mechanics in a later lesson; for now the important idea is just that "room" is the boundary that makes fan out a well posed problem instead of a broadcast to everyone mess.

Authoritative state: the server's copy is the only one that counts.

Here's the part that trips people up most often, especially if they've spent their career on stateless CRUD APIs. In a collaborative room, the server holds a canonical version of whatever is being shared, the document content, the game board, the shared cursor positions, whatever it is, and that version is defined to be correct by construction. Not "probably correct." Not "correct if nothing went wrong." Correct because the server's copy is what everyone's client is trying to converge toward, and any client copy that disagrees with it is, by definition, the one that's wrong.

This matters because it resolves an ambiguity that request/response never has to face: what happens when two people disagree about the current state? In REST, this rarely comes up explicitly, because each request just overwrites whatever it addresses and the "last write" silently wins at the database layer, there's no ongoing shared mental model to violate. In a room, two clients are simultaneously looking at the same authoritative state and may take conflicting local actions against it. Someone has to be the referee. That's the server. Not because the server is smarter, but because it's the one place all changes must pass through, so it's the only place with visibility into everything that happened, in what order, from everyone.

Notice this doesn't yet tell you how the server merges conflicting edits, that's the job of the Conflict Resolution lesson later in this ladder (LWW vs OT vs CRDT). Right now you just need the organizing principle underneath all three of those strategies: whichever strategy you pick, it's implemented by the server (or a server trusted algorithm) producing one true sequence of authoritative state, and clients reconciling to it, never the other way around.

Clients hold a stale, local view, always.

If the server holds the one true copy, what does the client hold? A copy. Always a copy, and always potentially stale, for a very physical reason: information takes time to travel. Between the moment something changes on the server and the moment a notification of that change reaches a given client, nonzero time passes, network latency, processing time, queuing. During that window, the client's local view is, technically, wrong. It just doesn't know it yet.

Most of the time this staleness is invisible, because the window is small (tens to low hundreds of milliseconds) and nothing conflicting happens inside it. But "usually invisible" is not the same as "doesn't exist," and the entire discipline of building a good realtime product is about handling the moments where the staleness does become visible: a slow network, a background tab that got throttled, a connection that drops entirely for thirty seconds while someone walks through a building with bad WiFi. Lesson 7 in this ladder is built entirely around that exact scenario, detecting the gap and catching a stale client back up to authoritative truth. Everything about resync, replay, and rebasing is downstream of this one fact: the client's copy is a cached, aging snapshot, not a live mirror, and the system has to actively work to keep the gap small and to close it when it widens.

There's a second, subtler consequence: because the client's copy is only a copy, the client's local actions (typing a character, moving a cursor, dragging a token) are provisional until the server has seen them and folded them into authoritative state. That provisional ness is exactly what Lesson 5 (Optimistic Edits) is about, applying an edit locally before confirmation, so the UI feels instant, while quietly tracking that the edit hasn't actually landed yet. You don't need to implement that yet. You just need to see why it's necessary: because the client was never authoritative to begin with, "apply it locally" and "it's now true" are two different claims, and conflating them is where a lot of realtime bugs are born.

Putting the three pieces together.

So the full picture, stripped to its essentials:
Session, a standing, stateful connection between one client and the server, replacing the fire and forget nature of a request.
Room, the scope that groups sessions with shared interest, and the boundary that fan out operates within.
Authoritative state, the one true copy, held server side, that all client copies are trying to track.
Stale client view, the necessary, permanent condition of every client, because information takes time to travel, and which the system must actively narrow rather than assume away.

Every later lesson in this ladder either adds detail to the room (presence, awareness), adds detail to how changes reach clients (fan out, scaling), adds detail to how clients cope with staleness (optimistic edits, reconnect, offline), or adds detail to how conflicting truths get merged into one authoritative state (conflict resolution) and who's allowed to see it in the first place (authorization). None of it makes sense without this rung underneath it.

Both clients start from a server issued snapshot, then only ever receive deltas, they never independently decide what's true.
Common misconception: "The client and server are peers keeping their state in sync with each other." They're not peers. The server is authoritative; the client is a cache. This isn't a minor semantic point, it determines who wins when they disagree (the server, always, in the room based model this guide covers), and it's why every reconciliation mechanic in this ladder flows in one direction: client copies bend toward server truth, never the reverse. (Note: this framing applies to server authoritative rooms, the dominant real world pattern this guide teaches. Fully peer to peer CRDT systems with no server of record are a different topology, mentioned briefly in Lesson 6 and Lesson 10, where "authoritative" is defined differently.)

Why this isn't just "a WebSocket with extra steps".

It's worth being explicit about what a raw WebSocket does not give you, because the gap is exactly the product layer this whole guide covers. A WebSocket gives you a persistent, bidirectional, ordered byte stream between one client and one server process. That's the transport. It does not give you:
The concept of a room, or any notion of "which other connections care about the same thing I do."
Any definition of what "authoritative state" even is for your domain, that's an application level decision you make, not something the protocol provides.
Any mechanism for tracking who is present, resyncing after a drop, or resolving conflicting edits.

All of that is built on top of the raw connection, at the application layer, by you (or by a framework that's made these decisions for you, like a CRDT library or a realtime BaaS). The rest of this ladder is that application layer, rung by rung. This lesson is the foundation those rungs sit on: accept that you're building a stateful room with one source of truth, and everything else follows as engineering consequences of that acceptance.

The workflow (copy this).

This is the design conversation to have, with yourself or a team, before writing any realtime code, whenever you're building a new collaborative feature.
Name the room's scope. What is the unit of "shared interest"? A single document? A workspace? A game match? Write down the identifier scheme (e.g., ) before writing any connection code.
Decide what "authoritative state" means for this room. What's the actual data structure the server owns? A JSON blob? A CRDT document? A relational row plus a version counter? This decision ripples into every later lesson (especially conflict resolution), so write it down explicitly rather than letting it emerge accidentally from whatever the first feature needed.
Decide the join contract. When a client connects and asks to join a room, what does the server send back? At minimum: the current authoritative state (or enough of it to render), plus some notion of "version" or "sequence number" the client can use later to detect gaps (this sets up Lesson 7, don't skip the version number even if you don't need reconnect logic yet).
Decide the leave contract. What happens to server held state about this connection when it disconnects, cleanly (client closes) or uncleanly (network dies, no close frame)? You don't need heartbeats and presence timeouts yet (that's Lesson 2), but you do need to know: does the room's authoritative state change at all when someone leaves, or is it purely a membership question?
Decide who besides the sender hears about a change, and how. Not the wire format yet, just the shape: does every room member get every change (simple fan out, fine for small rooms) or is there filtering (only some fields, only some members)? This is a preview of Lesson 4; you're just making sure the room design doesn't foreclose it.
Write down, in one sentence, what a stale client is allowed to do. Can it render read only stale data with no indication? Must it show a "reconnecting" indicator past some staleness threshold? Can it keep accepting local edits while stale (optimistic), or must it block input? This single sentence is the seed of your reconnect and optimistic edit UX, and it's much cheaper to decide now than to retrofit later.

Produce the artifact.

Write a one page Room Contract for a collaborative feature you're building or considering (or the following worked example, if you don't have one on hand: a shared to do list, editable by up to 8 people at once, no cursors or rich text, just add/check/delete items). It should answer, in your own words, no more than half a page each:
Room identity & scope: What identifies a room? What does it mean for two clients to be "in the same room"?
Authoritative state shape: What data structure lives on the server as the single source of truth? Sketch it (a small JSON shape or a class outline is fine).
Join contract: What does the server send on join, and what does the client do with it before it's allowed to render?
Staleness policy: One sentence, what's a stale client allowed to do before it's caught up?

Producing this now, before any of the later lessons add mechanics, forces you to notice gaps early. If you can't answer "what's the authoritative state shape" in one sentence, that's a sign the feature isn't scoped yet, not a sign you should skip ahead to conflict resolution and hope it works out.

Pitfalls.
Treating the WebSocket connection itself as the state. The connection is transport. The room and its authoritative state must be modeled independently of any single socket, because sockets die and reconnect but the room's identity and state should survive that. If your "room" only exists as an in memory list attached to a socket handler, you have no way to resync a reconnecting client, you've conflated the pipe with the water flowing through it.
Letting the client be authoritative "just for now." It's tempting, especially early in a build, to have the client compute the true state and just tell the server about it ("save this whole document"). This works fine solo. It silently breaks the instant a second person joins, because now there are two clients each convinced they're authoritative, and nothing arbitrates between them. Decide authority direction from day one, even for single user features you expect to become collaborative later.
Confusing "connected" with "in a room." A client can hold an open socket without having joined any room scoped state (e.g., mid authentication, or browsing a document list before opening one). Don't assume socket open implies room member; model the join/leave as an explicit action distinct from connect/disconnect, or your presence and fan out logic (later lessons) will have off by one membership bugs.
No version or sequence number on the initial snapshot. If the join response doesn't include some marker of "this state is current as of X," you have no cheap way to detect, later, whether a reconnecting client missed anything. Retrofitting a version number after the fact usually means a breaking change to every client. Put it in from the start even if you don't use it yet.
Assuming staleness is rare enough to ignore. On a good connection, the client is stale for milliseconds and it never matters. The bugs that actually reach production come from the tail: someone's laptop sleeps, a corporate VPN hiccups, a phone goes through a tunnel. If your design has no explicit answer for "what does the UI do when the client is stale for 30 seconds," you don't have a finished design, you have a demo that only works on fast, stable WiFi.

Terms used.
Session, a standing, stateful connection between a specific client and the server, typically backed by a WebSocket or similar, that persists across multiple exchanges rather than being torn down after one request.
Room, a named scope grouping together the sessions that share interest in the same piece of state; the unit fan out operates within.
Authoritative state, the server held, canonical version of the shared data for a room; the copy all clients are trying to converge toward, and the one that wins in any disagreement.
Client local state / stale view, the client's cached copy of authoritative state, which is correct as of some point in the past and ages continuously until refreshed by a new update from the server.
Snapshot, a full copy of current authoritative state, sent to a client (typically on join, or after a large gap) as opposed to an incremental delta.
Delta / update, an incremental change pushed to clients after the initial snapshot, describing what changed rather than resending the whole state.
Join / leave contract, the explicit protocol for entering and exiting a room's membership, distinct from the underlying connection opening or closing.
Version / sequence number, a monotonically increasing marker attached to authoritative state or to updates, used later (Lesson 7) to detect how far behind a reconnecting client has fallen.

Going deeper.
Read the WebSocket protocol basics (RFC 6455 overview, or any solid summary) if you've never worked below a library abstraction, understanding that it's a raw, ordered, bidirectional frame stream (not "HTTP but pushy") clarifies why everything described in this lesson (rooms, authoritative state, join contracts) is something you build, not something the protocol gives you for free.
Look at how one real product documents its room model, for example, how a collaborative editor or a multiplayer game engine describes "joining a session" in its own docs. Notice how much of their public API surface is really just formalized versions of the join contract and staleness policy this lesson asked you to write down.
Sit with the client/server asymmetry until it's boring. A good exercise: for any collaborative app you use daily (a shared doc, a group chat, a multiplayer game), try to guess what its authoritative state shape probably is, just from watching how it behaves when you go offline and come back. This is genuinely good practice for the judgment this whole ladder is building toward.

Check yourself.
Why can't request/response (plain HTTP) push a change from one client to another without the second client asking again?
What's the difference between a "connection" and a "room," and why does conflating them cause bugs?
Why must the server, and not any client, hold the authoritative copy of shared state in a collaborative room?
A client has been open in a background tab for 40 seconds while its laptop was asleep. In terms of this lesson's vocabulary, what has happened to its relationship with the room's authoritative state?
Why should the initial join response include a version/sequence marker even if you have no reconnect logic yet?

Answers
HTTP is stateless and transactional, the server doesn't hold an open channel to any client between requests, so it has no way to proactively notify one client of something that happened as a result of another client's separate, unrelated request. There's no persistent session for the server to push through.
A connection is the transport level link (e.g., an open WebSocket) between one client and the server. A room is an application level scope that groups together the connections currently interested in the same shared state. A client can be connected without being in any room (or between rooms), so treating "socket is open" as equivalent to "client is a room member" produces incorrect membership and fan out logic.
Because multiple clients can take conflicting actions against the same shared state at effectively the same time, and something has to arbitrate what "really" happened and in what order. The server is the only party that sees all changes from all clients, so it's the only place that can serve as a consistent referee; if two clients were each allowed to consider themselves authoritative, there would be no way to reconcile their disagreement.
Its local copy of the room's authoritative state has become stale, it may have missed however many changes happened during the 40 seconds, and the gap between its local view and the server's true state has grown without the client's ownn knowledge. It needs some mechanism (covered in Lesson 7) to detect that gap and reconcile.
Without a version/sequence marker, a client that reconnects after a gap has no cheap way to tell the server "here's what I last knew" or for the server to tell "how far behind is this client." Retrofitting that marker later typically requires changing every client's join/reconnect logic, so it's much cheaper to include it from the very first version of the join contract even before any reconnect handling exists.

TL;DR.
Realtime collaboration replaces stateless request/response with a session: a standing, stateful connection the server can push through at any time, not just in reply to a request.
A room is the scope that groups sessions sharing interest in the same state, it's the boundary fan out operates within, and it's distinct from the raw connection itself.
The server holds authoritative state, the one true copy of what's shared. Client copies are never authoritative; they're caches that bend toward the server's truth, not the reverse.
Every client's local view is stale by construction, because information takes nonzero time to travel, this is normal, not a bug, and the whole discipline of realtime engineering is about keeping that staleness small and closing it when it widens.
Design the join contract (what does joining a room hand you, including a version marker) and the staleness policy (what can a stale client do) before writing connection code, retrofitting either is expensive.
Everything later in this ladder, presence, awareness, fan out, optimistic edits, conflict resolution, reconnect, authorization, scaling, offline, is a refinement of one of these four ideas: session, room, authoritative state, or the stale client view that has to be reconciled to it.


Part 6. Presence.

Presence: Who Is Here.
The simplest shared state a realtime system carries, and the first place you learn that "current" is a promise, not a fact.

Tier: 2/10 Presence Lesson handle: presence

Intuition.

You open a shared document and see three little avatars in the corner: Maya, Devon, and a name less gray circle labeled "Guest." That row of avatars is presence, the answer to "who is here right now." It looks trivial. It is not trivial, and the ways it's not trivial are exactly what this lesson is about.

Presence feels like it should be a simple boolean per user: online or offline. But there is no reliable signal for "offline." A network can vanish mid packet with no goodbye. A laptop can go to sleep. A phone can lose signal in an elevator. None of these send a polite "I'm leaving" message on the way out. So a presence system can never actually know who is here, it can only know who it heard from recently, and infer that silence past a threshold means gone. Presence is a room's best current guess, refreshed on a clock, always slightly stale, and it is the first place in this ladder where you have to design for absence of information as a first class case, not an edge case.

The room from Lesson 1 gave you a place where the server holds authoritative state and clients hold stale local views. Presence is the first piece of state you'll put in that room, and it teaches the pattern every later lesson reuses: join events, a heartbeat to detect silent failure, a timeout that turns silence into an inferred leave, and a broadcast that tells everyone else the room's guest list just changed.

What's actually happening.

Three ideas, layered:

1. Presence is a set, not a stream. At any instant, the room has a current membership, a set of user id, connection id, optional metadata like cursor color or status. Clients don't want the history of who joined and left over the last hour; they want the set right now, plus deltas as it changes. So a presence system usually does two things: (a) on join, send the full current set to the new client so it doesn't have to reconstruct history, and (b) after that, send incremental join/leave events to everyone, including the new client. This full snapshot then deltas pattern reappears in Lesson 7 (reconnect and resync) at a much larger scale, presence is the small, low stakes place you meet it first.

2. Leaving has two flavors: graceful and silent. A graceful leave is a message: the client closes its tab cleanly, or the WebSocket sends a close frame, and the server can broadcast a leave event immediately. A silent leave is everything else, a killed process, a dead Wi Fi radio, a phone that goes into a tunnel. The server gets no message at all. This is the entire reason heartbeats exist. Without them, a silently disconnected user stays "present" forever, because the server has no mechanism to notice their absence.

3. Heartbeats convert silence into a decision. A heartbeat is a small periodic signal, either the client pinging the server ("I'm still here") or the server pinging the client and expecting a pong. The server tracks a last seen timestamp per connection. A background sweep (or a per connection timer) checks: has it been longer than the timeout since last seen? If yes, the server decides, unilaterally, without confirmation from the client, that this user has left, evicts them from the room's membership set, and broadcasts a leave event. This is an inference, not a fact. The client might reconnect ten seconds later having missed nothing except a network blip, and now shows up as a fresh join. That flicker, leave then immediately rejoin, is a normal, expected artifact of presence systems, not a bug to chase.

This is why presence data is called soft state: it decays if not refreshed. Contrast this with the room's authoritative document content (hard state, durable, doesn't expire on its own). Presence entries carry an implicit expiry baked into the heartbeat timeout. If you've touched Redis TTLs or DNS caching, this is the same shape of idea: data that is correct only until proven stale, refreshed by continued activity rather than stored forever.
Common misconception: "If the WebSocket is open, the user is present." A TCP/WebSocket connection can look open at the OS level for a long time after the actual network path has died, routers drop state, mobile radios sleep, NAT tables expire silent connections without telling either end. You cannot rely on the transport's own connection state to mean "the human is here." You need an application level heartbeat that actively confirms liveness, because the transport will lie to you by omission.

The workflow (copy this).

This is the shape you implement whenever you build presence, whatever the transport:
Define the presence record. Minimal. Keep it in memory (a map keyed by room, then by connectionId) for a single process prototype; Lesson 9 covers what changes when this has to live in a shared backplane across multiple servers.
On connect/subscribe to a room: insert the presence record, broadcast a join event to everyone else in the room, and send the full current membership set back to the new client.
Start a heartbeat. Client sends a small ping on an interval (e.g., every 15s), or the server pings and the client must pong. Every heartbeat received updates lastSeenAt for that connection.
Run a timeout sweep. On an interval (e.g., every 10s), scan for connections where (e.g., 30 45s, comfortably more than one missed heartbeat, so a single dropped packet doesn't cause a false eviction). Evict them.
On graceful disconnect (close frame received) or timeout eviction: remove the presence record and broadcast a leave event to the rest of the room.
On reconnect: treat it as a fresh join. Don't try to silently "resume" the old presence record, the gap already happened, and pretending it didn't is how you get ghost entries that never clean up.

The server never asks permission to declare someone gone, it infers absence from silence, on its own clock, and that inference is the whole mechanism.

Produce the artifact.

Build a minimal presence tracker, no framework, no real sockets required, just the state machine, so the timeout logic is unambiguous in your head before you wire it to a transport.

Write a small module (any language) with:
An in memory store, inserts the record, returns the current membership list for that room (simulating the "snapshot to new client" step), updates lastSeenAt to now; no ops (or errors) if the connection isn't known, explicit graceful removal, scans all records, evicts and returns the list of that timed out
A tiny driver script that simulates: two users join a room, one sends heartbeats on schedule, the other stops sending heartbeats halfway through, you advance a fake clock past the timeout, and you assert the silent one gets evicted while the active one doesn't.

Success criteria: running the driver prints a join for both users, then, after the simulated timeout window, exactly one leave event for the silent user, with the heartbeating user still present. Then simulate the silent user reconnecting and confirm they show up as a new join, not a resumed session, that's the detail most first attempts get wrong, because it's tempting to try to "restore" the old record instead of treating reconnection as a clean new join.

Pitfalls.
Timeout too aggressive. A 5 second timeout with a 5 second heartbeat interval means one dropped packet evicts a fully present user. Pick a timeout that's at least 2 3x the heartbeat interval so a single missed beat doesn't cause a false leave.
Timeout too lax. A 5 minute timeout means a user who closed their laptop lid shows as present for 5 minutes, confusing everyone else in the room ("why is Devon's cursor frozen"). Presence is a UX signal, staleness has a real cost on the other end, not just a theoretical one.
Forgetting the full snapshot on join step. If a new client only gets future deltas and never the current set, they see an empty room even when three people are already in it. This is the single most common presence bug.
Treating a reconnect as a "resume." Trying to preserve the old connection's state across a gap (rather than doing a clean join) leads to duplicate or ghost entries, especially if the old timeout sweep hasn't fired yet when the new connection arrives. Simplest fix: always evict then rejoin, never patch in place.
No sweep at all, only reactive checks. If eviction only happens when someone tries to message the dead connection, a silently disconnected user can sit in the "present" list indefinitely with nothing ever triggering the check. You need a proactive interval sweep, not just a lazy check on use.
Broadcasting the heartbeat itself as a presence event. Heartbeats are plumbing, not content, don't send a join shaped message every 15 seconds to the whole room. Broadcast only on actual join/leave transitions, or you'll flood the room with noise (this is the same principle Lesson 3 leans on harder for cursor data).
Conflating presence with authorization. Being present in a room's member list is not the same as being allowed in that room. Presence tracks who's connected; it doesn't replace the access check (Lesson 8) that should have happened before the connection was accepted at all.

Terms used.
Presence, the tracked set of who is currently active in a room; soft, inferred, always slightly stale.
Heartbeat, a small periodic liveness signal (ping/pong) used to detect silent disconnects.
Timeout / eviction, the server's decision, based on elapsed time since the last heartbeat, to treat a connection as gone.
Soft state, data that is only valid until refreshed, and decays (expires) without active renewal, as opposed to durable/authoritative state.
Join / leave event, the delta messages broadcast to a room when membership changes.
Full snapshot, the complete current state sent to a client on join, so it doesn't need history to reconstruct "now."
Silent disconnect, a connection loss with no graceful close signal (dead network, killed process, sleeping device).
Graceful disconnect, a connection loss where the client explicitly signals it's leaving (close frame, explicit leave message).

Going deeper.
Compare heartbeat interval choice across real systems you've used: chat apps often show "online" within seconds of a tab close but take much longer to mark someone "away" after silence, that asymmetry (fast graceful leave, slow inferred leave) is a deliberate UX tradeoff, not an oversight.
Look at how WebSocket ping/pong frames work at the protocol level (RFC 6455) versus an application level heartbeat message, some systems use the built in ping/pong, others roll their own on top because they want the heartbeat payload to carry more than liveness (e.g., last seen document version).
Think about what happens to presence during a scaled deployment with multiple server processes (Lesson 9 territory): the in memory map from this lesson only works because everything's on one process. The moment a room's members are spread across two servers, "the current membership set" has to live somewhere both servers can see it.
Consider mobile specific heartbeat costs: a phone waking up every 15 seconds to send a heartbeat drains battery and radio budget faster than a desktop tab. Production systems often lengthen intervals or piggyback heartbeats on other traffic for mobile clients, a real cost that pure desktop thinking misses.

Check yourself.
Why can't a server just watch for the WebSocket to close in order to detect that a user left?
Because a connection can die silently, a dead network path, a sleeping device, a dropped NAT mapping, without ever sending a close frame. The transport can appear open at the OS level long after the user is actually gone, so an application level heartbeat is needed to actively confirm liveness rather than passively wait for a close signal.
What two things must happen when a new client joins a room's presence, and why are both necessary?
The client must receive a full snapshot of the current membership set (so it immediately knows who's already there), and the rest of the room must receive an incremental join event about the new client (so their existing views update). Without the snapshot, new clients see an empty room; without the broadcast, existing clients never learn about the newcomer.
Why should the timeout threshold be meaningfully longer than the heartbeat interval, rather than equal to it?
If they're equal (or close), a single dropped packet or brief network hiccup will cause a false eviction of a user who is actually still present, causing flicker and false leave/rejoin events. A threshold of roughly 2 3x the heartbeat interval tolerates one missed beat without misreading it as a disconnect.
A user's connection times out and gets evicted, then reconnects 10 seconds later. Should the server try to restore their old presence record, or treat it as a new join?
Treat it as a new join. Trying to resume the old record in place risks duplicate or ghost entries (especially if the timeout sweep and the reconnect race each other), and the gap already happened regardless of how short it was. Clean evict then rejoin is simpler and avoids that whole class of bugs.
Why is presence called "soft state," and what's the durable state contrast?
Presence is soft because it's inferred and decays without active renewal, it's only correct as of the last heartbeat, and a sweep can silently reclassify it. This contrasts with a room's authoritative document content (hard/durable state), which persists correctly until explicitly changed, with no timeout or expiry built in.

TL;DR.
Presence is the room's best current guess at "who is here," not a guaranteed fact, it is soft state that decays without renewal.
A connection can die silently (no close frame), heartbeats exist specifically to detect this, since the transport alone can't be trusted to report absence.
The server infers a leave by timeout: no heartbeat within a threshold means evict and broadcast, without confirmation from the client.
Set the timeout to roughly 2 3x the heartbeat interval so one missed beat doesn't cause a false eviction.
New clients need a full membership snapshot on join, plus incremental join/leave deltas afterward, both are required, neither substitutes for the other.
Reconnection after a timeout should be treated as a fresh join, never a silent resume of the old record.
Heartbeats are plumbing, don't broadcast them to the room as if they were content; only broadcast actual join/leave transitions.
Presence tells you who's connected, not who's authorized, it is not an access control mechanism.
The leave then rejoin flicker after a brief network blip is expected behavior, not a bug.


Part 7. Live Cursors Awareness.

Live Cursors and Awareness.
The cheap, throwaway signals that make a shared room feel alive, and why they must never touch the same pipe as real data.

Tier: 3/10 Awareness Lesson handle:

Intuition.

You already built the room (Lesson 1) and you already know who's in it (Lesson 2, presence). Now someone moves their mouse across a shared document, and half a second later a little colored cursor with their name on it glides across your screen too. That's awareness.

Here's the thing that trips people up: it feels like it should be the same kind of update as the document content itself. Someone changes something, everyone else finds out, isn't that what Lesson 4's fan out is for? No. Awareness data is a different animal, and treating it like document data is the single most common mistake in this rung.

Think of the difference between a memo and a wave. A memo, "the paragraph now says X", has to arrive. It has to arrive in order. It has to arrive exactly once, or the document ends up wrong. If a memo is lost, you resend it, because a lost memo means a wrong document forever.

A wave, someone's hand moving side to side, "hi, I'm here, look over here", doesn't have to arrive. If you miss one wave because you looked away, you just see the next one and update your mental picture. Nobody resends a wave. Nobody keeps a log of every wave ever thrown. The wave that matters is the most recent one; all the ones before it are worthless the instant a newer one exists.

Cursor positions, text selections, "so and so is typing," a hovered cell in a spreadsheet, a paintbrush's current color, these are all waves. They are high frequency (a mouse can generate 60+ position updates a second), ephemeral (only the latest value matters, older values are immediately garbage), and lossy tolerant (dropping some of them causes zero data damage, the recipient just sees slightly less smooth motion).

That combination of properties, frequent, only latest matters, safe to drop, is what makes awareness a fundamentally different engineering problem than the reconciled, ordered, persisted document state from the rest of this ladder. Solve it with different tools: a separate channel, throttling, coalescing, and client side interpolation to hide the gaps. Get this rung wrong and one of two things happens, you either flood your authoritative document pipe with garbage that doesn't need guarantees, or you try to guarantee delivery for cursor positions and pay a latency and infrastructure tax for reliability nobody asked for.

What's actually happening.

Why cursors can't ride the document channel.

Your document update channel (whatever carries edits, in Lesson 4's fan out and Lesson 5's optimistic edit machinery) is built for correctness. It probably has, or will grow: ordering guarantees, acknowledgment, retry on drop, a sequence number so the client can detect and fill gaps, maybe persistence so a reconnecting client can replay history. All of that machinery costs something, bandwidth, server memory to buffer un acked messages, latency while waiting for acks, and none of it is needed for a cursor position that will be stale and irrelevant in 200 milliseconds anyway.

Worse, if you push 60 cursor position messages a second down a channel built to guarantee ordered, retried delivery, you can start starving or delaying the actual document edits behind a backlog of cursor noise, especially over a constrained connection. So the first architectural decision of this rung is: awareness data gets its own channel, separate from the document/mutation channel, with its own (much weaker) delivery contract. On plain WebSockets that might just mean a different message type field and a client side router that treats differently from from the moment it's parsed, never buffering it, never acking it, always overwriting rather than queueing. On WebRTC it might genuinely be a different data channel, e.g. an unreliable/unordered RTCDataChannel for awareness sitting next to a reliable one for document ops.
Common misconception: "It's all going over the same WebSocket anyway, so it's the same channel." The transport can be shared; the contract cannot be. What makes something a "separate channel" in this lesson's sense isn't the wire, it's the promise attached to the message. No ordering guarantee, no retry, no ack, no persistence, always overwrite with latest. You can implement that logically over one physical WebSocket by just handling messages differently at both ends. The separation that matters is architectural, not necessarily physical.

Throttling: don't send every mouse move.

A mouse firing mousemove events can generate far more updates per second than any human needs to see, and definitely more than you should ship over a network for every remote peer. If you're in a room with 20 people and each broadcasts 60 positions/sec, that's 1200 messages/sec of pure cursor chatter fanning out to everyone, that's the thing that actually falls over first in a naive implementation, not the document logic.

The fix is throttling at the source: cap how often you emit an update, regardless of how often the local input event fires. A typical approach is time based throttling, sample the current cursor position at a fixed interval (something on the order of tens of milliseconds, tuned to feel responsive without flooding the pipe) and send that, discarding the intermediate positions entirely. This is different from debouncing, which waits for movement to stop before sending, that would make cursors look laggy and jumpy since you'd only ever see the final resting position after a pause. Throttling keeps a steady trickle of in motion updates so the receiving side has enough data points to animate a smooth path.

Coalescing: collapse redundant updates before they're sent.

Throttling controls rate. Coalescing controls redundancy, if multiple awareness signals accumulate before the next send window (say the throttle window is 50ms but the cursor moved three times and the selection also changed in that window), you don't send three separate messages. You collapse them into one message carrying the latest state of everything that changed: current cursor position, current selection range, current typing indicator flag. The receiver only ever needs "what is true right now" for this peer's awareness state, never a history of intermediate states. This is the same instinct as coalescing keystroke or resize events in UI programming, applied to network messages instead of DOM events.

A clean way to think about it: awareness state per user is a small mutable record, and every broadcast is a full or partial snapshot of that record, keyed by user ID, with a last write wins semantic by field. There is no operation log for awareness. There is only "the current value," constantly overwritten.

Interpolation: smoothing gaps on the receiving end.

Even with throttling, you're typically sending cursor updates at a much lower rate than screens redraw (a browser repaints far faster than, say, a 15 30Hz cursor update rate). If you just snap the rendered cursor to each new position as it arrives, it looks jerky, a series of teleports rather than motion. The standard fix is client side interpolation: when a new position arrives, don't jump to it immediately. Animate from the last known position to the new one over roughly the time gap you expect until the next update, so the motion looks continuous even though the underlying data is sparse.

This is the same idea used for remote player movement in real time multiplayer games (dead reckoning / entity interpolation) applied to cursors: the network gives you sparse ground truth samples: keyframes; the client's job is to make the space between keyframes look natural. Some implementations go further with a short buffer that deliberately renders slightly in the past (so it always has two real samples to interpolate between rather than extrapolating into the unknown), but for cursors the stakes of getting this slightly wrong are low, worst case a cursor looks a little floaty for a moment.

Never persisted.

Presence (Lesson 2) already established that "who's here" is soft, expiring, reconstructible state, never the system of record. Awareness data is even more disposable: it is not even worth storing for the duration of the session, let alone across sessions. Nobody needs to know that a user's cursor was at coordinate (412, 88) three minutes ago. There's no audit trail, no replay, no "what did their selection look like at 2:14pm" query. If you find yourself writing cursor positions to a database, or even holding more than the single latest value per user in server memory, stop, that's a sign you've drifted from awareness into treating ephemeral data like durable data, which brings back all the cost this rung is designed to avoid.

The server's job for awareness, in the simplest architectures, isn't even to store anything meaningfully, it's to receive an update from one client and immediately fan it out to the others in the room, discarding it the moment the next update for that user arrives. Some implementations don't even hold state server side at all beyond "the last message per user, so a newly joining client can see current cursors", everything else is pure relay.

Awareness is a relay of overwritable snapshots, not a delivery guaranteed log, drops just get superseded by the next tick.

How this differs from the rungs on either side.
Fan out (Lesson 4) is about registering interest once and reliably receiving every future document update, durable, ordered enough to matter, one to N. Awareness reuses the "one client's update reaches N others" shape but throws away every durability guarantee, because losing a cursor update costs nothing.
Optimistic edits and reconciliation (Lesson 5) exist because document edits must eventually agree with the server's authoritative state, there's a "correct" answer to reconcile toward. Awareness has no authoritative state to reconcile with. There's no rollback for a cursor position; whatever arrived last simply is the current truth, until superseded.

The workflow (copy this).
Separate the contract, not necessarily the wire. Tag awareness messages distinctly ( or similar) from mutation/document messages so both ends can route and handle them differently, no ack, no retry, no ordering guarantee, always overwrite.
Throttle at the source. Pick an emit interval (not a debounce), sample and send at a fixed cadence regardless of how fast the underlying input events fire. Tune it by feel: too slow looks laggy, too fast wastes bandwidth for no visible smoothness gain.
Coalesce before sending. Maintain one small local "my current awareness state" record (cursor, selection, typing flag, whatever your product needs). Each throttled tick sends the current snapshot of that whole record, not a queue of individual changes.
Keep server side state minimal and overwrite only. The server (or relay) holds at most "the latest awareness snapshot per user in this room", enough to hand to a newly joined client, and nothing more. No history, no persistence, no queue.
Fan out best effort. Broadcast to the room without acknowledgment tracking. A client that misses a message just receives the next, newer one.
Interpolate on receipt. Don't snap the remote cursor/selection to each new sample. Animate from the last rendered position toward the new one over roughly the expected inter update interval.
Clean up on leave. When a user's presence expires or they explicitly leave (Lesson 2's territory), remove their awareness state and tell the room to stop rendering their cursor, an orphaned cursor frozen mid screen is a visible bug, not a cosmetic one.
Never write it to durable storage. If you catch yourself adding a table or a log for cursor positions, that's a signal you've mis scoped the rung.

Produce the artifact.

Design (on paper or in a short doc, no need to build it) the awareness slice for a shared document editor room:
Message shape. Write the JSON shape of one awareness broadcast message, including the fields that distinguish it from a document op message (e.g., a type discriminator, userId, cursor, selection, typingUntil, a timestamp, not a boolean, to auto expire it like presence's heartbeat).
Throttle + coalesce numbers. State your chosen throttle interval and justify it in one sentence (tradeoff between perceived smoothness and message volume). State what "coalesce" means concretely for your message shape, which fields get merged, and what "latest wins" means when two local changes (cursor moved, then selection changed) land in the same window.
Server responsibility, one paragraph. Describe exactly what the server holds in memory per room (should be: a map of, nothing more) and what it does on receipt of a new one (overwrite + fan out).
Interpolation sketch. One paragraph describing what the receiving client does between samples, what it animates, over what duration, and what happens if no new sample arrives before the animation would have finished (does it hold at the last position, or keep drifting, and why holding is almost always correct here).
A one sentence teardown rule. What triggers removing a user's awareness state from every other client's screen (tie this explicitly to Lesson 2's presence timeout/leave event, awareness teardown should ride on presence teardown, not invent its own).

Keep the whole artifact to roughly half a page. The point is proving you can draw the boundary between "guaranteed, ordered, persisted" and "best effort, latest wins, disposable" and apply it concretely, not writing production code.

Pitfalls.
Sending every raw input event. Broadcasting on every mousemove (or every keystroke for a typing indicator) without throttling is the single fastest way to make a collaboration feature the reason your fan out falls over, especially as room size grows, the traffic is O(users²) in the worst case (everyone broadcasting to everyone).
Debounce instead of throttle. Debouncing cursor updates (wait until movement stops, then send) produces cursors that only ever appear at rest, arriving late and looking teleported rather than smoothly tracking motion. You want a steady sample rate during motion, not a single sample after motion.
Treating awareness as reliable. Adding acks, retries, or sequence number gap filling to cursor messages is solving a problem that doesn't exist (a dropped cursor update causes no lasting harm) while adding real latency and complexity that does exist.
Persisting or logging awareness state. Writing cursor positions to a database, including them in an audit log, or holding more than the latest snapshot per user server side. This data has no value after the next update supersedes it.
Forgetting to interpolate. Snapping the remote cursor straight to each new sample without any animation makes the feature look broken even when the underlying network behavior is perfectly correct, this is a pure rendering layer miss, easy to overlook because the data pipeline "works."
Orphaned cursors on disconnect. Not tying awareness cleanup to presence leave/timeout (Lesson 2) leaves a ghost cursor frozen on everyone else's screen after a user closes their laptop mid session, a small bug that reads as a big trust problem ("wait, is that person still watching me?").
Mixing awareness and document channels under load. Even if you've logically tagged message types, if they still compete for the same send buffer or the same backpressure budget under a slow connection, a cursor flood can still delay a real edit. If you see this happening, it's a sign the "separate channel" needs to become more physically real (separate socket, separate WebRTC data channel, or at minimum a priority queue that always drains document ops first).
Assuming presence and awareness are the same feature. They're adjacent but distinct: presence answers "who is here" (Lesson 2, low frequency, join/leave/heartbeat); awareness answers "what is this specific present person doing right now, in fine grained detail" (this lesson, high frequency, continuous). Awareness data is scoped to a present user but is not itself presence data.

Terms used.
Awareness, the category of high frequency, ephemeral, per user signals shared during a session (cursor position, selection, typing state) that convey "what I'm doing right now" rather than durable content.
Lossy channel, a delivery path with no guarantee that every message arrives; acceptable here because only the newest value ever matters.
Throttling, capping the rate at which updates are emitted to a fixed interval, sampling the current state at each tick regardless of how fast the underlying input fires.
Debouncing, (contrasted, not used here) waiting for input to stop before emitting, which produces late, resting only updates rather than a smooth in motion trickle.
Coalescing, merging multiple pending local changes into a single outgoing snapshot instead of sending one message per change.
Interpolation, client side animation that fills the visual gap between two received samples, so sparse network updates render as smooth motion.
Last write wins (for awareness), the newest snapshot for a given user simply replaces the previous one; there's no merge logic because there's no notion of "conflicting" cursor positions.
Typing indicator, a specific, common awareness signal ("so and so is typing"), usually itself time bounded (auto expires a few seconds after the last keystroke) so it doesn't stick on screen forever if a client vanishes without sending an explicit "stopped typing" signal.

Going deeper.
Look at how CRDT based collaboration libraries (the ones you'll meet properly in Lesson 6) typically ship an awareness protocol as an explicitly separate module from their document sync protocol, that split in real, widely used implementations is the clearest evidence that this is a load bearing architectural boundary and not a simplification invented for this lesson.
If you use WebRTC rather than WebSockets for your document channel, read up on the difference between reliable/ordered and unreliable/unordered RTCDataChannel configurations, awareness is close to the textbook use case for the unreliable/unordered mode, the same category of tradeoff games make for player position updates over UDP like channels.
Entity interpolation and dead reckoning in real time multiplayer games are a deep, well studied cousin of this problem, a mouse cursor is a much lower stakes version of "smoothly render a remote entity's position from sparse network samples."

Check yourself.
Why can't cursor position updates safely share the same delivery guarantees (ordering, retry, ack) as document edits, what would go wrong if they did, and what would go wrong if document edits borrowed cursor style best effort delivery instead?
What's the practical difference between throttling and debouncing, and why does one produce smooth looking remote cursors while the other produces laggy, teleporting ones?
A teammate proposes storing the last hour of cursor positions in the database "in case we want a replay feature someday." Using this lesson's framing, what's wrong with that proposal as a default behavior, and under what different framing might logging positions actually become reasonable?
Why does a newly joined client need the server to hold at least the latest awareness snapshot per user, even though awareness is otherwise described as never persisted?
What real bug appears on other clients' screens if awareness teardown isn't tied to presence leave/timeout, and why is that bug worse for trust than it looks technically?

Answers
Document edits need to be correct forever, a lost edit means a permanently wrong document, so it's worth the cost of guarantees. A lost cursor update costs nothing because it's immediately superseded by the next one. If document edits used best effort delivery, edits could be silently lost and documents could permanently diverge between clients. If cursor updates used document grade guarantees, you'd pay ack/retry/ordering overhead and possibly delay real edits behind a backlog of movement data, for zero durability benefit.
Throttling samples and sends at a fixed cadence during activity, so the receiver gets a steady trickle of in motion positions to animate between. Debouncing waits for activity to stop before sending, so the receiver only ever sees where the cursor ended up, arriving late and appearing to "teleport" to its resting spot rather than glide there.
Storing history contradicts the core property of awareness data: only the latest value has any value, and there's no notion of "what was true a moment ago" worth keeping. Default behavior should discard superseded values immediately, both to respect that principle and to avoid unbounded storage growth from high frequency, low value data. It could become reasonable only under a completely different framing, e.g., a deliberate, product scoped "session replay" or analytics feature with its own retention policy, sampling rate, and privacy consideration, at which point it's no longer "awareness," it's a new, explicitly durable feature built on top of the same raw signal.
Persistence and "server holds a value" aren't quite the same thing. The server keeping the single latest snapshot per user is just enough state to answer "what's true right now" for someone who wasn't in the room a moment ago, it's not a history, not a log, and it gets overwritten on the very next update. That's consistent with "never persisted" (no durable storage, no history) while still being useful in memory relay state.
A cursor frozen at whatever position it was in when the user disconnected, appearing to hover indefinitely on other users' screens. It's worse than a technical glitch because it misleads people about who's actually watching or present, a frozen cursor can make someone feel observed by a person who already left, which is a trust and privacy problem dressed up as a UI bug.

TL;DR.
Awareness (cursors, selections, typing indicators) is high frequency, ephemeral, and safe to drop, treat it nothing like document data.
Give awareness its own message contract: no ordering guarantee, no ack, no retry, always overwrite with the latest value.
Throttle at the source (fixed interval sampling), never debounce (wait for stop), debouncing produces laggy, teleporting cursors.
Coalesce multiple local changes into one outgoing snapshot per throttle tick instead of one message per change.
Server side state for awareness should be at most "latest snapshot per user in this room", never a history, never durable storage.
Interpolate on the receiving end to turn sparse samples into smooth looking motion.
Tie awareness teardown to presence leave/timeout (Lesson 2) so disconnected users don't leave ghost cursors on screen.
The architectural boundary that matters is guaranteed and durable (document channel) vs. best effort and disposable (awareness channel), get that split right and the rest of this rung is implementation detail.


Part 8. Subscriptions And Fanout.

Subscriptions and Fan out.
A client says "tell me about X" once, and the server pushes every future change to X without being asked again.

Tier: 4/10 Fan out Lesson handle:

Intuition.

Think about the difference between calling a friend every ten minutes to ask "anything new?" and giving them your number so they text you the moment something happens. The first is polling. The second is a subscription. Almost every realtime feature you've touched so far in this ladder, presence in Lesson 2, cursors in Lesson 3, assumed the client was already "in the room" and updates just. arrived. This lesson is about the mechanism that makes that assumption true: how a client registers interest in something once, how the server remembers who's interested in what, and how one change gets pushed out to every interested party without the server doing a full table scan of its connection list on every write.

The word "subscription" gets used loosely in industry, so let's be precise about what it means here: a subscription is a standing registration, client says "notify me about topic T", after which the server pushes matching events to that client for as long as the subscription is alive, with no further request needed. This is different from a request (client asks once, gets one answer) and different from a poll (client asks repeatedly on a timer). A subscription is the thing that turns a request/response API into a live one.

This lesson also introduces the piece of server side state that everything downstream in this ladder depends on: the subscription registry, the data structure mapping "topic" to "set of interested sockets." Reconnect/resync (Lesson 7), per document authorization (Lesson 8), and scaling fan out across processes (Lesson 9) are all, underneath, registry problems. Get the registry model right here and those lessons will feel like natural extensions instead of new concepts.

What's actually happening.

Recall from Lesson 1 that a room is a persistent session with a server holding authoritative state and clients holding possibly stale local views. A room is actually a special case of something more general: a topic. A topic is just a name for "a stream of updates about one thing", it might be a whole room, or it might be much narrower: one document, one field within a document, one user's presence, one query's result set. The room from Lesson 1 is the topic granularity you get almost for free (one room = one topic). Real products usually need finer granularity than that, and that's where fan out design gets interesting.

The registry. At its simplest, the registry is a map from topic key to a set of subscriber handles (socket IDs, or connection objects, or whatever your transport uses as an identity):

When a client subscribes to, the server adds that client's connection ID to. When something changes about document 42, the server looks up, gets the set of subscribers, and sends the update to each one. When the client unsubscribes or disconnects, the server removes it from every set it was in, this cleanup step is where presence leaks (Lesson 8) and stale broadcast targets come from if you get it wrong.

Note the registry is usually indexed the other direction too, connection ID to set of topics, so that on disconnect you can find and clean up every subscription that connection held, instead of scanning every topic looking for it.

Both maps must be kept in sync. This dual index pattern (topic becomes subscribers, subscriber becomes topics) is the backbone of almost every realtime server you'll build or read the source of.

Subscribe is not query. This is the conceptual crux of the lesson, worth sitting with. A query asks "what is the current value of X?" and gets one answer. A subscription asks "register me for updates about X" and, separately, usually also wants "what is the current value of X right now?" so it isn't starting from nothing. Products almost always need both, but they are two different operations with two different failure modes, and conflating them is a common design mistake.

The reason to separate them explicitly: if you build "subscribe" as just "a query that happens to also open a channel," you tend to forget the registry cleanup, forget to handle duplicate subscribes, and forget that a subscription needs an initial state snapshot plus an update stream, not just one or the other. Treat subscribe as its own primitive with its own lifecycle: request becomes initial snapshot becomes stream of deltas becomes unsubscribe/disconnect cleanup.

Fan out mechanics. "Fan out" is the industry term for one event turning into N outbound messages. The naive version is a loop:

This is correct and, for a single process handling a few thousand connections, often good enough, don't reach for anything fancier until you've measured that this loop is actually your bottleneck. The things that make fan out expensive at scale are (a) very large subscriber sets per topic (a "hot" broadcast topic with tens of thousands of subscribers), (b) very high per topic update rates (cursor style churn, though Lesson 3 pushed that onto a separate lossy channel specifically to protect this path), and (c) needing to reach subscribers connected to a different server process, which this single process loop cannot do at all. That last problem is the entire subject of Lesson 9; for this lesson, assume one process, one in memory registry, and focus on getting the subscribe/unsubscribe/broadcast contract right, because that contract doesn't change when you scale it out, only the implementation of broadcast does.

Topic granularity is a design decision, not a default. Should "subscribe to document 42" really deliver every change to document 42 to every subscriber, even changes to fields they don't render? Often yes, for simplicity, let the client filter client side. But for large aggregate objects (a big shared spreadsheet, a large document with many independent sections) subscribing at document granularity means every subscriber receives every edit anywhere in the document, which is wasted bandwidth and wasted client side reconciliation work. The alternative is finer grained topics  with clients subscribing to only the ranges currently in view. This is a real tradeoff: coarse topics are simpler to implement and reason about (one registry entry, no need to reconcile overlapping subscriptions); fine topics reduce fan out volume but multiply the number of registry entries and require the client to manage subscribe/unsubscribe as its viewport changes (subscribing to new sections on scroll, unsubscribing from ones that leave view). Most products should start coarse and split a topic only when they can show the fan out volume actually matters.

The workflow (copy this).

This is the sequence for implementing a subscription based feature, in order:
Name your topics. Decide the granularity up front: room level, document level, or finer. Write down the topic key format (e.g. ) before writing any registry code, this is a schema decision, not an implementation detail, and changing it later means migrating every client's subscribe call.
Build the dual indexed registry. and. Both directions, from day one, retrofitting the reverse index after you already have a cleanup bug is painful.
Implement subscribe as snapshot + stream. On subscribe: (a) authorize (can this client see this topic?, full treatment in Lesson 8, but even a stub check belongs here from the start), (b) add to both registry maps, (c) send the current state as an initial message, (d) from that point on, the client also receives every future broadcast to that topic. Steps (c) and (d) must not race, see Pitfalls.
Implement unsubscribe and disconnect cleanup as one code path. An explicit "unsubscribe" message and an abrupt socket close should call the same cleanup function. If they're separate implementations, one of them will drift and leak.
Implement broadcast as registry lookup + send loop. Keep this function dumb on purpose, it should not know anything about business logic, authorization, or conflict resolution. It just delivers a message to a set of connections. Business logic decides when to call it and what to put in the message.
Decide what "the message" contains. A full new state? A delta/diff? This interacts hard with Lesson 5 (optimistic edits use sequence numbers on deltas) and Lesson 6 (CRDTs vs OT change what a "delta" even looks like), for this lesson, just be deliberate: don't silently start sending full snapshots on every change because it's easier, if your data is large, without acknowledging that's a bandwidth decision.
Test the fan out count, not just correctness. Subscribe 3+ fake clients to the same topic, fire one change, assert all 3 (and only those 3) received it, and that a 4th unsubscribed/never subscribed client did not.

Produce the artifact.

Build a minimal in memory pub/sub registry and prove fan out works with a concrete test, in whatever language you're using for this ladder. Requirements:
A Registry with, (for disconnect), and.
Internally maintain both the and maps, and keep them consistent through every operation.
A fake "send" function that just appends to a log instead of touching a real socket, so the test is pure and fast.
A test that: subscribes A and B to, subscribes C to, broadcasts a change to, and asserts the send log contains exactly A and B, not C, and not any connection that was subscribed and then explicitly unsubscribed before the broadcast.
A second test that calls (simulating B's disconnect) and confirms a subsequent broadcast to reaches only A.

This artifact, a working dual indexed registry with passing fan out tests, is the thing to keep and extend as you move through the rest of this ladder; Lessons 7 9 all build directly on top of it.

One subscribe registers a client for every future update to that topic, unsubscribe (or disconnect) must remove it from both index directions or the leak becomes a phantom broadcast target.

Pitfalls.
Common misconception: "Subscribing to a topic is basically the same as making a request for it, I'll just handle it in my normal request handler." No. A request completes and its handler returns. A subscription creates state (a registry entry) that outlives the handler and must be explicitly torn down later, possibly by a different event (disconnect) that has nothing to do with the original handler. If your mental model doesn't include "this creates a long lived server side object I am responsible for destroying," you will leak registry entries.
The snapshot/stream race. Between "fetch current state to send as the initial snapshot" and "add this connection to the registry," if a broadcast happens in that gap, the client either misses it (registered too late) or gets it twice (registered before the snapshot was read, then the snapshot itself already includes the change, then the broadcast arrives too). The fix is ordering: add to the registry first, then read and send the snapshot, a duplicate delivered after a snapshot that already contains it should be a harmless no op if your update application logic is idempotent (a real requirement, and one Lesson 7 leans on hard for replay after reconnect). If your client side apply logic isn't idempotent, this race will eventually produce a corrupted local state, rarely, under load, the kind of bug that shows up in production and never in dev.
Forgetting the reverse index, then leaking on disconnect. If cleanup on disconnect requires scanning every topic's subscriber set looking for the departed connection, it's easy to skip that scan under time pressure ("it's rare, it'll get garbage collected eventually", it won't, not from an in memory Set) and the registry accumulates dead connection IDs forever. Symptom: broadcast starts throwing on sends to closed sockets, or silently succeeding into the void, and nobody notices until the subscriber count metric looks impossibly high.
Conflating "subscribed" with "authorized." Just because a connection is in doesn't mean it's still allowed to see document 42, permissions can change mid session. This lesson deliberately stubs authorization as a single check at subscribe time; Lesson 8 is entirely about why that's not sufficient on its own and what "revoke mid session" requires.
Broadcasting to a set while iterating and mutating it. If a message handler triggered by delivery can itself call unsubscribe (e.g., an error handler that tears down a bad connection), and you're iterating the subscriber Set directly, you can hit a mutate while iterating bug depending on your language's iterator semantics. Snapshot the subscriber list (e.g. ) before looping to send.
One giant topic when you needed several small ones (or vice versa). Over coarse topics waste bandwidth on updates nobody asked to see; over fine topics create registry bookkeeping overhead and subscribe/unsubscribe churn as viewports move. There's no universal right answer, but it must be a deliberate choice at design time, not something that falls out of "whatever was easiest to code first."
Treating fan out as "loop and send" forever without a growth plan. The single process loop is correct and fine for a long time. The mistake isn't using it, it's not knowing where its ceiling is, so scaling becomes a fire drill instead of a planned migration to the pub/sub backplane in Lesson 9.

Terms used.
Topic, a named stream of updates about one thing; the unit of subscription. Granularity is a design choice (room level, document level, field level).
Subscription registry, server side data structure mapping topics to their current subscribers (and, in the reverse direction, subscribers to their current topics).
Fan out, the act of delivering one event to N subscribers; also used loosely to mean "the whole subscribe becomes broadcast pipeline."
Subscribe / Unsubscribe, the operations that add/remove a connection from a topic's subscriber set.
Snapshot, the current full state of a topic, sent once at subscribe time so the client isn't starting from nothing before the delta stream begins.
Delta, an incremental change message broadcast to a topic's subscribers, as opposed to a full snapshot.
Idempotent apply, client side update logic that produces the same result whether a given delta is applied once or more than once; required for safe snapshot/stream race handling and for replay in Lesson 7.
Backplane, (forward reference, Lesson 9) the cross process message bus that lets fan out work when subscribers are spread across multiple server processes.

Going deeper.
Look at how a production realtime product documents its subscription model publicly, for example, search for how Ably, Pusher, or Supabase Realtime describe "channels" and "presence channels" in their own docs. You'll see the same topic/registry/fan out shape under different vocabulary; note especially how each one draws the line between "channel" (their word for topic) granularity and cost.
Read about the "publish subscribe" pattern in general (not realtime specific), it predates WebSockets by decades and shows up in message queues (e.g. the general pub/sub concept behind systems like Redis Pub/Sub or Kafka topics). Understanding it outside the browser context makes it clear that subscriptions and fan out is a distributed systems pattern, not a web trick.
If you use GraphQL anywhere, look at how GraphQL subscriptions are specified versus queries and mutations, it's a clean, formalized version of exactly the query vs subscription distinction this lesson draws informally.

Check yourself.
Why is "subscribe" not just "a request that also opens a socket"? What server side responsibility does treating it that way cause you to forget?
Describe the snapshot/stream race in your own words. What ordering avoids it, and what client side property makes the remaining edge case harmless?
Why does the registry need to be indexed in both directions (topic becomes subscribers and subscriber becomes topics)? What breaks if you only have one direction?
What's the tradeoff between a coarse topic (whole document) and a fine topic (a section of a document)? Name one cost of each.
In the artifact test, why does the test explicitly check that a non subscribed or unsubscribed client did NOT receive the broadcast, not just that subscribed clients did?

Answers
A request's handler completes and returns, there's nothing left to manage. A subscribe call creates a long lived registry entry that must later be torn down by a different event (explicit unsubscribe, or disconnect) that the original handler doesn't control. Treating it as "just a request" causes you to forget the cleanup path entirely, leading to leaked registry entries.
Between reading the current state (to send as the initial snapshot) and adding the connection to the registry, a broadcast could happen and either be missed or double delivered. Adding to the registry before reading and sending the snapshot avoids the missed case; the remaining double delivery case is harmless only if applying the same delta twice on the client produces the same result (idempotent apply).
The reverse index (subscriber becomes topics) lets disconnect cleanup find every topic a given connection was subscribed to without scanning every topic's subscriber set. Without it, cleanup on disconnect is O(number of topics) or gets skipped for being "too expensive," and dead connection IDs accumulate in subscriber sets forever.
Coarse topics (whole document) are simpler, one registry entry, no viewport driven subscribe/unsubscribe churn, but every subscriber receives every change anywhere in the document, even parts they don't care about, wasting bandwidth and client reconciliation work. Fine topics (per section) cut wasted delivery but multiply registry entries and require the client to actively manage subscriptions as its view changes.
Because fan out correctness has two failure directions: under delivery (a real subscriber misses an update) and over delivery (a message reaches someone who shouldn't get it, a correctness and, later, an authorization/privacy problem per Lesson 8). Only checking that subscribed clients received the message would miss bugs where the registry accidentally broadcasts to everyone regardless of subscription state.

TL;DR.
A subscription is a standing registration ("notify me about T") that persists until explicitly ended, fundamentally different from a query (one request, one answer, no lasting server state).
The subscription registry is a dual indexed map: topic becomes subscribers and subscriber becomes topics. Build both directions from the start; retrofitting the reverse index later is where leaks come from.
Subscribe = authorize becomes register in the registry becomes send an initial snapshot becomes then receive the ongoing delta stream. Register before snapshotting to avoid the race.
Fan out is just "look up the topic's subscriber set, send to each", keep this function dumb; business logic decides when to call it.
Unsubscribe and disconnect must share one cleanup code path, divergent implementations drift and leak.
Topic granularity (whole room vs. one document vs. one field) is a deliberate cost tradeoff between bandwidth/relevance and registry/bookkeeping overhead, not a default to fall into.
A single process "loop and send" fan out is correct and fine until measured otherwise; cross process fan out is a separate problem, covered in Lesson 9.
Idempotent client side delta application is a small investment here that pays off repeatedly, this lesson's race, and Lesson 7's reconnect replay, both lean on it.


Part 9. Optimistic Edits Reconciliation.

Optimistic Local Edits and Reconciliation.
Apply the edit locally before the server has even heard about it, then be ready to unwind that guess if the server disagrees.

Tier: 5/10 Optimistic Edits Lesson handle:

Intuition.

You type a character in a shared document. If your client waited for a server round trip before showing that character on screen, every keystroke would feel like typing through mud, 50, 100, 200 milliseconds of lag between finger and pixel. Nobody would use the product.

So clients cheat, in a disciplined way: they apply the edit to their own local view immediately, before the server has confirmed anything. The screen updates instantly. Meanwhile, in the background, the edit is sent to the server as a request. The server is the one place that holds the real, authoritative sequence of events, recall from Lesson 1 that the room's state lives on the server, and every client's local copy is just a cached, possibly stale view of it. When the server's answer comes back, the client has to reconcile: either the guess matches what the server did (great, nothing visible changes) or it doesn't (the client has to fix its local state to match reality, ideally without the user noticing a jarring flicker).

This is the same shape as optimistic UI you may have already used in ordinary request/response apps, liking a post, adding an item to a cart, where you flip the button to "liked" before the POST resolves and roll it back on failure. Realtime collaboration just does it continuously, for a stream of edits instead of one off actions, and has to handle other people's confirmed edits landing in between yours.

What's actually happening.

Three ideas do all the work here: the pending buffer, sequence numbers, and reconciliation.

The pending buffer. The client keeps a list of edits it has applied locally but that the server hasn't yet confirmed. Each entry knows what it changed and (often) how to undo it. This buffer is the client's memory of "things I've promised are true but haven't been vouched for yet."

Sequence numbers. Every edit a client sends is tagged with a number that increases monotonically, either a per client sequence number, a document version the client thought it was editing against, or both. The server uses this to know exactly which edit an acknowledgment refers to, and to detect whether the client's view of the document was stale when it made the edit. Without a sequence number, an ack just says "I did something", with one, it says "I did edit number 47, which you sent when you thought the document was at version 12."

Reconciliation. When the server's response arrives, the client walks its pending buffer forward: drop anything now confirmed, and for anything rejected or superseded, decide whether to roll it back, retry it, or rebase it on top of newer server state. This is the part that's easy to get catastrophically wrong, because "just re render from the server's version" sounds simple but throws away every optimistic edit the user made after the one being reconciled, causing visible flicker or lost keystrokes.

Here's the shape of one edit's life:

Takeaway: the user never waits for the arrow going right to left, the local render happens on the top edge, the network round trip is a background confirmation.

The interesting case is when the server doesn't just say "yes." Maybe another client's edit landed first, maybe the edit fails authorization (Lesson 8 covers that in depth), or maybe the server transforms the edit into something slightly different to make it converge with concurrent changes (that's Lesson 6's territory, OT and CRDTs). Whatever the reason, the client has to reconcile its buffer against a server response that doesn't match its guess.

A flowchart of the reconciliation decision:

Takeaway: "the server disagreed" is not one case, rebase, rollback, and transform and continue are three different repairs for three different failures.

Why does this even come up? Because between the moment a client's edit left the wire and the moment the server processed it, the server's authoritative state may have moved, another client's edit landed first. The server has to decide what "the client's edit" means against the current state, not the stale state the client thought it was editing. That's the whole reason baseVersion (or an equivalent) travels with the edit: it tells the server "I computed this edit believing the document looked like version 12." If the server is still at version 12, trivial, apply and bump to 13. If the server has moved to version 14 because someone else edited first, the server (or, in simpler designs, the client on rebase) has to reconcile the edit against the newer state.
Common misconception: "Optimistic UI just means show a spinner free update and fix it later if the server says no." That's true for a single fire and forget action like a like button. In collaborative editing it's not enough, because edits don't arrive in isolation, there's a whole in flight buffer of them, arriving and confirming out of order, and a rollback of edit number 47 has to correctly interact with edits number 48 and number 49 that were applied on top of it locally. Reconciliation isn't "did this one thing work," it's "replay my entire pending queue against whatever the server just told me is true."

Why sequence numbers, specifically.

It's tempting to think you could match server acks to pending edits by content diffing, or by timestamp, or by just trusting arrival order. All three break:
Content diffing fails when two edits produce the same result (e.g., two different deletes of the same character), you can't tell which ack belongs to which pending entry.
Timestamps are unreliable across machines with clock skew, and ties happen.
Arrival order breaks the moment you have any retry logic, since a retried edit can arrive after a later one was sent.

A monotonically increasing sequence number, assigned by the client for its own outbound edits, sidesteps all of this: the server's ack always says exactly which sequence number it's acknowledging, so the client does an O(1) or O(log n) lookup into its pending buffer, no guessing.

Sequence numbers also make idempotent replay possible, which matters more once you get to Lesson 7 (reconnect and resync), if a client resends an edit because it wasn't sure the first send made it, the server can recognize "I already applied seq 47" and skip re applying it, rather than double counting a duplicate.

Reconciliation strategies compared.

Not every app needs the same amount of reconciliation sophistication. What you build depends on what "the server disagrees" typically means for your data.

You don't need OT or CRDTs to have solid optimistic editing, plenty of production apps get away with "rollback on reject" because true conflicts (two people editing the exact same field at the exact same moment) are rare enough that a visible correction is tolerable. Reach for rebase the pending queue or full transform based merging only when conflict frequency or edit granularity (character by character, not field by field) makes rollbacks feel bad. That judgment call is worth naming explicitly rather than defaulting to the fanciest option.

The workflow (copy this).

This is the shape of the client side machinery, independent of language or framework:
Assign a local sequence number to every outbound edit. Increment a per client counter (or a per document counter) each time the user makes a change. This is separate from the document's version number, the sequence number identifies this client's edit stream, the version number identifies the document's state.
Apply the edit to local state immediately, and record it in the pending buffer. The buffer entry should hold: the edit itself, its sequence number, what document version it was computed against, and (if you're doing rollback rather than rebase) enough information to invert it.
Send the edit to the server asynchronously, tagged with its sequence number and base version. Don't block the UI thread on this.
On the server, validate against current authoritative state. Check the base version the client claims. If it matches current state, apply directly and bump the version. If it doesn't, decide (per your chosen strategy) whether to reject, transform, or merge.
Send an ack (or reject, or transformed result) back to the client, tagged with the same sequence number.
On the client, use the sequence number to find the matching pending buffer entry.
If confirmed as sent: remove it from the buffer, done, no visible change.
If rejected: roll back that entry's local effect, then replay every later entry in the buffer that depended on it (if any), and surface feedback to the user.
If transformed: replace the local optimistic result with the server's authoritative result, then rebase every later pending entry on top of it.
Handle out of order acks. Network delivery isn't guaranteed to preserve order. The buffer lookup by sequence number (not by position) is what makes this safe, an ack for seq 45 arriving after seq 46 should still resolve seq 45 correctly.
Bound the pending buffer. Decide what happens if the server never acks, a timeout that triggers a resync (this leans directly into Lesson 7's reconnect flow) rather than an unbounded, silently growing buffer.

Produce the artifact.

Design (don't fully implement, pseudocode/diagram is enough) the pending buffer data structure and reconciliation logic for a shared todo list app where each edit is one of: add item, toggle item, delete item, rename item.

Your artifact should include:
The pending buffer entry shape. What fields does one entry need? (sequence number, base version, the edit itself, an inverse operation if you're doing rollback, a status.)
A sequence diagram or written trace of this scenario: client applies optimistically at version 12. Before the ack arrives, the user also does (still against the optimistic local state). Then the server responds that toggle item was rejected because item 7 was deleted by another user in version 13. Walk through exactly what the client does to its buffer and its rendered state, including what happens to the now orphaned rename item on a deleted item.
One paragraph stating which reconciliation strategy (from the table above) you'd choose for this app and why, todo list conflicts are relatively rare and low stakes compared to text editing, so justify your pick against that.

This forces you to hit the genuinely hard part of reconciliation: a rejection isn't just "undo one thing," it can invalidate edits that were built on top of it.

Pitfalls.
Treating the ack as "just a 200 OK." If you don't tag it with a sequence number, you can't tell which pending edit it confirms, especially once retries or rapid edits are in flight.
Rebasing only the rejected edit, not the ones that came after it. If edit number 48 assumed edit number 47 succeeded, and number 47 gets rolled back, number 48's premise is now wrong too. You have to walk forward through the buffer, not just patch the one entry.
Rendering server truth by wholesale replacing local state. If a naive client just does "on any server message, re render everything from server state," it silently discards every optimistic edit still in the pending buffer that the server hasn't caught up to yet, the user's last few keystrokes vanish. Reconciliation must merge server truth with still pending local edits, not overwrite them.
Unbounded pending buffers. If the server never acks (dropped connection, crashed process), and there's no timeout or cap, the buffer grows forever and the client has no signal to trigger a resync. Pair this with Lesson 7's reconnect logic.
Assuming optimistic edits are free of authorization checks. A client can apply an edit locally that the server will reject for permission reasons. The optimism is a UX choice, not a security boundary, always validate server side (Lesson 8).
Conflating the document version with the client's sequence number. They answer different questions ("what state was I editing against" vs "which of my edits is this"). Using one variable for both leads to confusing bugs when multiple clients are involved.
Silent rollbacks with no user feedback. If an edit is rejected and reverted with zero UI signal, the user is left staring at a document that changed for no visible reason. Even a subtle toast or flash beats silence.

Terms used.
Optimistic edit, applying a change to local state before server confirmation, on the assumption it will usually succeed.
Pending buffer (also "in flight buffer"), the client side list of edits that have been applied locally but not yet confirmed by the server.
Sequence number, a monotonically increasing identifier the client assigns to its own outbound edits, used to match server acks back to pending buffer entries regardless of arrival order.
Base version, the document version number a client believed to be current when it computed an edit; sent alongside the edit so the server can detect staleness.
Acknowledgment (ack), the server's confirmation that a specific sequence numbered edit was applied as sent.
Reconciliation, the client side process of updating the pending buffer and rendered state in response to a server response, whether that response confirms, rejects, or transforms the edit.
Rollback, undoing a local optimistic edit because the server rejected it.
Rebase, reapplying still pending local edits on top of a newer authoritative server state, rather than discarding them.
Idempotent replay, designing edit application so that applying the same sequence numbered edit twice has the same effect as applying it once, which makes retries and resync safe.

Going deeper.
Compare this lesson's sequence number and buffer pattern to how offline first mobile apps queue mutations for later sync, Lesson 10 treats offline as the limit case of "the round trip never comes back," so the same buffer machinery reappears there with a much longer window.
Read up on how real world collaborative editors (the public engineering writeups from products like Google Docs or Figma) describe their client side "local first, server confirms" loop, the vocabulary differs (some call the pending buffer a "history," some call sequence numbers "revision IDs") but the shape is the same three part pattern from this lesson.
The rebase strategy in this lesson is a simplified, single client centric cousin of what full Operational Transformation does across all clients simultaneously, Lesson 6 will make that connection explicit.

Check yourself.
Why isn't a plain "success/failure" ack enough, why does the client need a sequence number specifically?
A client has three edits in its pending buffer: seq 10, 11, 12. The server rejects seq 10. What's wrong with just removing seq 10 from the buffer and leaving 11 and 12 alone?
What's the difference between a document's version number and a client's sequence number? Why can't you use one field for both?
Why is optimistic local editing not a substitute for server side authorization checks?
Name one scenario where "rollback on reject" is an acceptable reconciliation strategy, and one where it would feel broken to users. What's the distinguishing factor?

Answers
A plain ack tells you something succeeded, but not which pending edit it corresponds to, especially once multiple edits are in flight, acks can arrive out of order, or edits can be retried. The sequence number lets the client do an exact lookup into the pending buffer regardless of arrival order.
Edits 11 and 12 may have been computed assuming edit 10 succeeded (e.g., they reference an item that seq 10 was supposed to create, or a state that seq 10 was supposed to produce). Simply dropping seq 10 without re evaluating 11 and 12 can leave the client applying edits against a premise that's no longer true, you have to walk forward and rebase or invalidate them too.
The document version describes the authoritative state of the shared data itself ("what does the document look like right now"). The sequence number identifies one client's individual outbound edit stream ("which edit of mine is this"). Conflating them breaks down as soon as more than one client is editing, since every client needs its own sequence numbering but they all share one document version.
Optimistic application is purely a client side UX technique to avoid latency, it says nothing about whether the edit is actually allowed. The server must independently validate every edit against current permissions, because a malicious or out of date client could apply (and submit) an edit it has no right to make.
Acceptable: a todo list rename or a document title change, where conflicts are rare, low stakes, and a visible "that didn't save, try again" is a tolerable interruption. Broken: character by character text editing in a busy shared document, where conflicts are frequent and a visible rollback would erase or garble recently typed text, there, rebasing or transforming is needed instead of a blunt rollback. The distinguishing factor is conflict frequency and edit granularity.

TL;DR.
Optimistic editing applies changes to local state instantly, before the server confirms, to avoid round trip latency in the UI.
The pending buffer tracks edits applied locally but not yet confirmed by the server.
Sequence numbers (distinct from the document's version number) let the client match server responses back to the correct pending buffer entry, even out of order.
The base version sent with each edit tells the server what state the client thought it was editing against, enabling staleness detection.
Reconciliation on server disagreement isn't one action, it's rollback (undo and inform), rebase (reapply pending edits on new base state), or transform and continue (apply the server's adjusted result), chosen per failure type.
A rejection can invalidate later pending edits that depended on it, reconciliation must walk the whole buffer forward, not patch one entry in isolation.
Choose your reconciliation strategy based on conflict frequency and stakes: simple rollback is fine for coarse, rare conflict actions; rebasing or transformation is needed for fine grained, high concurrency editing.
Optimistic application is a UX layer only, it never replaces server side authorization checks.
Idempotent replay (safe to apply the same sequence numbered edit twice) is what makes retries and later reconnect/resync safe, this connects directly to Lesson 7.


Part 10. Conflict Resolution.

Conflict Resolution: LWW vs OT vs CRDT.
Two people edit the same sentence at the same instant, this is how you make their edits converge without losing either person's intention.

Tier: 6/10 Making Edits Converge Lesson handle:

Intuition.

Rung 5 gave you a client that edits optimistically and reconciles with the server when it disagrees. That works cleanly when edits are serialized, one client's change lands, the server accepts or rejects it, the next client's change waits its turn. But realtime collaboration's whole premise is that turns don't exist. Two people are typing into the same paragraph right now, on different connections, with different latencies, and neither one is waiting for the other's keystroke to land before sending their own.

So the question this lesson answers is narrow and concrete: given two edits that were both made against the same starting state, without either author seeing the other's edit first, how does the system produce one final state that both authors would recognize as "what we both meant," or at least not lose data from?

There are exactly three qualitatively different answers in production use: throw one edit away (last write wins), transform each edit against the other so both apply in a consistent order (operational transformation), or design the data structure so that concurrent edits cannot conflict by construction (CRDTs). This lesson is about telling these three apart, knowing what each one costs, and knowing which one a given field or document type actually needs, most systems don't need all three, and some need none, because the earlier rungs (locking a field, or just accepting that last edit wins on a whole document) are already fine for their use case.

What's actually happening.

The core problem is concurrency, not network delay. Two edits are "concurrent" not because they happened at the same clock time but because neither edit's author had seen the other edit when they made theirs. Edit A and edit B both start from state S. If they'd been serialized, B's author saw A applied, then made B, there'd be no conflict to resolve, just a normal edit. Concurrency is what breaks the assumption every naive merge relies on: that there's an unambiguous "before" and "after."

Convergence is the property you're actually engineering for. It doesn't mean "no data was ever momentarily inconsistent", it means every client, no matter what order it received the edits in, ends up displaying the exact same final state. That's a weaker and more achievable goal than "nothing was ever lost" or "the merge is what a human would have done." Different strategies trade off which weaker guarantee they give you.

Last write wins (LWW) resolves conflict by deleting information. Attach a timestamp (or a monotonic version number) to each write. When two writes touch the same field, the one with the higher timestamp wins outright; the other is discarded, silently, as if it never happened. This is trivial to implement, requires no merge logic, and is exactly right for data where only the most recent value has meaning, a user's current cursor color, a "typing" flag, a presence status. It is exactly wrong for anything where the earlier edit still carried intent worth preserving, two people each rewriting different words in the same paragraph, where LWW at the paragraph or document level throws one person's entire contribution away.

Operational transformation (OT) resolves conflict by rewriting operations to account for what happened concurrently. Instead of sending "the document is now X," clients send operations, "insert 'the' at position 12," "delete 3 characters at position 40." When the server receives an operation that was authored against an older version of the document than it currently holds, it doesn't reject it, it transforms the operation: adjusts its position/parameters against every operation that landed in between, so that applying the transformed operation produces the result the author intended, just shifted to account for what else happened. This is what Google Docs popularized. It preserves both authors' intent, but the transform functions are notoriously hard to get right, for every pair of operation types (insert insert, insert delete, delete delete, and so on) you need a transform function that's provably correct, and a subtle bug in one of these functions causes documents to silently diverge across clients in a way that's brutal to reproduce and debug. OT also generally requires a central server to be the arbiter of operation order, it doesn't extend cleanly to fully peer to peer or offline first setups.

CRDTs (conflict free replicated data types) resolve conflict by making the data structure itself commutative. Instead of "apply operations in the right order," a CRDT is designed so that any order of applying the same set of operations produces the same final state, merges are mathematically guaranteed to converge, no central arbiter required. The classic trick for text is to never actually delete or reorder characters: each character gets a unique, stable identifier (often derived from a fractional position plus the author's client ID), and "deleting" a character just marks it invisible (a tombstone) rather than removing it from the underlying structure. Concurrent inserts near the same position get ordered deterministically by their IDs, so every replica converges on the same visible text without needing to talk to a server to agree on ordering. This is what makes CRDTs the natural fit for offline first and peer to peer collaboration (rung 10 picks this up), a client can apply its own edits locally, go offline for hours, and merge back in later with a guarantee that it converges. The cost: CRDTs carry more metadata than the visible content (every tombstone and every character's position ID lives forever, or needs periodic garbage collection), and reasoning about why a CRDT based document ended up in a particular state is less intuitive than replaying a linear operation log.

All three families are qualitatively different tools, not points on one difficulty spectrum. LWW discards; OT transforms against a server ordered history; CRDTs make ordering irrelevant by construction. Picking wrong doesn't just make your code harder, it silently loses users' work in a way that's hard to notice until someone complains their paragraph vanished.

Takeaway: the choice isn't "which is best", it's "what does this specific data actually need to preserve, and who's allowed to be the referee."
Common misconception: "CRDTs are strictly better than OT, so just always use a CRDT." They solve a harder problem (no central arbiter needed) at a real cost (metadata bloat, harder to reason about state, and, for some CRDT designs, weaker guarantees about preserving formatting intent across complex concurrent structural edits). A centralized app with a reliable server and no offline requirement often gets simpler, smaller footprint convergence out of OT than out of a CRDT. The "best" one is the one that matches your actual topology (centralized vs. offline/peer to peer) and your actual data shape (a flag vs. free text vs. a tree).
Common misconception: "LWW conflict resolution means the app is broken or naive." LWW is the correct choice for a large fraction of realtime state, anything ephemeral or single valued where only the latest write has meaning. The mistake isn't using LWW, it's using LWW on data where earlier writes carried irreplaceable content.

The workflow (copy this).

This is the decision process for choosing and implementing a convergence strategy for a given piece of collaborative state, not a recipe for building an OT or CRDT engine from scratch (both are worth building once for the learning, never worth hand rolling for production).
Classify the data, not the app. A single collaborative app usually has several kinds of state, each needing a different strategy. Don't pick one strategy for "the whole product."
Ephemeral, single author, only latest matters (presence, cursor position, "is typing") becomes LWW, and often you don't even need a timestamp comparison, just always take the newest message, because rungs 2 3 already throttle/coalesce this data.
Structured text or rich documents where multiple people type concurrently and every character matters becomes OT or CRDT.
Independent fields on a shared record edited by different people (one person edits the title, another edits the description) becomes often no conflict resolution is needed at all; route by field path and let each field's last write stand, because true concurrent edits to the same field are rare enough to handle with plain LWW.
Check whether you actually have a central server that's always in the loop. If yes, and offline editing isn't a requirement, OT is a legitimate choice and is often what an existing library already gives you. If clients need to keep editing while disconnected and reconcile later, that pulls you toward CRDTs, OT's transform logic assumes a server is available to establish the canonical order.
Never write your own OT transform functions or your own CRDT text type for production. Both have decades of subtle correctness research behind them (OT's transform functions need to satisfy specific mathematical properties across every operation type pair; CRDT text types have known families like RGA and Yjs's structure with real trade offs already worked out). Use an established library. Your job is integrating it, feeding it your operations, wiring its output to your render layer, persisting its state, not reimplementing its convergence core.
Decide what "the document" persists as. With OT, you typically persist snapshots plus (for a while) the operation log needed for late joining clients to catch up. With CRDTs, you persist the CRDT's internal state (which is usually larger than the visible content, because of tombstones and position metadata), plan storage and snapshot/compaction accordingly from day one, not after storage blows up.
Test convergence directly, not just "the UI looks right." Simulate two clients editing concurrently against the same base state, apply the edits in both possible orders (A then B and B then A) on separate simulated replicas, and assert the two replicas end up byte identical. This is the one property that distinguishes "works in my demo" from "actually convergent", divergence bugs are invisible until two specific edits interleave in a specific order in production.

Produce the artifact.

Write a one page decision doc titled "Convergence Strategy: your collaborative document type " with three sections:
Field inventory. List every piece of state your app synchronizes in real time (presence, cursors, document body, metadata fields, comments, etc.) and tag each one LWW / OT / CRDT / "no conflict handling needed" with one sentence of justification per row, using the classification step above.
The worked scenario. Pick your single most contentious field (usually the main document body) and write out, concretely, what happens when two users make concurrent edits to it: user A inserts a word at position 10, user B deletes characters 5 8, both starting from the same base version. Trace what each strategy would produce as the final result, and state in one sentence why your chosen strategy is the one that preserves both users' intent (or explain why it's acceptable that it doesn't, if you chose LWW there deliberately).
The library, not the algorithm. Name the actual library you'd reach for (or that your stack already includes) for your chosen strategy, and one sentence on what it persists (operation log vs. CRDT state) so the next rung's reconnect/resync design has something concrete to work against.

This artifact is the thing you'd actually bring into a design review, it forces you to have made the classification decision per field instead of reaching for one algorithm reflexively for the whole app.

Pitfalls.
Applying one strategy to the whole document instead of per field. A settings panel with ten independent fields doesn't need OT because one of those fields is free text, classify per field, not per screen.
Choosing OT because it sounds more sophisticated than LWW. Sophistication isn't the goal; matching the data's actual need is. If only the latest value of a field is ever meaningful, OT is pure overhead.
Hand rolling transform functions "just for inserts and deletes, how hard can it be." The insert insert case alone has a subtle tie breaking requirement (what breaks the tie when two inserts land at the exact same position) that's easy to get inconsistent across clients, and an inconsistency here doesn't crash anything, it just makes two users' screens silently disagree forever.
Forgetting that CRDT tombstones and position IDs need a lifecycle. A CRDT document that's been edited for months without compaction can carry far more dead metadata than live content; treat compaction as a real design decision, not an afterthought.
Testing convergence only by clicking around a live demo. Real divergence bugs surface only in specific interleavings across specific edit types, you need a deterministic replay test that applies the same operation set in different orders and diffs the results, not manual QA.
Conflating "conflict resolution" with "reconnect/resync." This lesson is about concurrent edits made while both parties are (from their own point of view) live. What happens when a client comes back after being offline for 30 seconds, replaying a queue of edits against a document that moved on without it, is rung 7's problem; the convergence strategy you pick here is what rung 7's catch up logic has to work with.

Terms used.
Concurrent edits, two edits neither of which was made with knowledge of the other, regardless of wall clock proximity.
Convergence, the guarantee that all clients end up displaying the identical final state, regardless of the order operations arrived in.
Last write wins (LWW), resolve conflicting writes by keeping the one with the later timestamp/version and discarding the other.
Operational transformation (OT), resolve conflicting operations by rewriting ("transforming") each one against concurrent operations so both can be applied in sequence with intent preserved; typically requires a central server as the ordering authority.
CRDT (conflict free replicated data type), a data structure designed so that applying the same set of concurrent operations in any order always converges to the same result, without needing a central arbiter.
Tombstone, a marker left in place of deleted data (rather than actually removing it) so that concurrent operations referencing the deleted content can still be resolved consistently.
Transform function, in OT, the function that adjusts one operation's parameters (e.g., position) to account for another operation that was applied concurrently.
Operation log, the ordered sequence of individual edits (inserts, deletes) as opposed to document snapshots; what OT systems typically replay for catch up.

Going deeper.
Look up Yjs and Automerge as the two most widely used production CRDT libraries for collaborative text/JSON and compare how each represents position and handles tombstone garbage collection, the differences are a good concrete anchor for the abstract tradeoffs above.
Look up the Jupiter paper or any writeup of Google Wave's OT implementation for the historical case study on how hard correct transform functions are to get right at scale, and why later systems increasingly moved toward CRDTs for anything without a guaranteed always available server.
If you want the theory underneath CRDT convergence, look up strong eventual consistency, the formal property CRDTs are designed to satisfy, and how it differs from the weaker "eventual consistency" you may know from distributed databases.

Check yourself.
Why does "concurrent" in this lesson mean "neither edit's author had seen the other," rather than "happened at the same clock time"?
A presence field  gets updated by the same user from two different devices within the same second. Which strategy fits, and why is it not underengineering?
What specific problem does OT's transform function solve that a plain "just apply both operations in received order" approach doesn't?
Why do CRDTs typically need tombstones instead of actually deleting content, and what's the ongoing cost of that choice?
Your app has a reliable central server and no offline requirement. Give one legitimate reason you might still choose a CRDT over OT for the main document body anyway.

Answers
Because the actual failure mode is about causal knowledge, not timing, an edit made a full second after another one is still "concurrent" with it if the second author's client hadn't yet received the first edit. Two edits made at literally the same millisecond but where B's author had already seen A applied are not concurrent at all; that's just sequential editing with very low latency.
LWW fits, only the latest presence value has meaning, and discarding the earlier, now stale update loses nothing. Using OT or a CRDT here would be overengineering: there's no "content" in an earlier presence write worth preserving once a newer one exists.
Applying both operations in received order without transformation means the second operation's position/parameters were computed against a document state that no longer exists once the first operation has been applied, e.g., a delete at position 40 might now be deleting the wrong characters because an insert earlier in the document shifted everything after it. The transform function adjusts the second operation's parameters to account for that shift so it still targets what its author intended.
Because concurrent operations elsewhere in the document may still reference a deleted item's position/identity to determine their own placement; actually removing it breaks that reference. The cost is that tombstones and position metadata accumulate indefinitely unless the system does periodic compaction/garbage collection, so a long lived document can carry substantially more stored data than its visible content.
Even with a reliable central server, you might still want the client side simplicity of never needing to talk to the server to determine correct ordering (useful for reducing latency sensitive round trips), or you might want a codebase wide consistent story for how concurrency is handled if other parts of the same app do need offline/peer to peer support, reusing one convergence mechanism everywhere instead of maintaining both OT and CRDT logic.

TL;DR.
Classify per field, not per app, most products need all three strategies somewhere.
"Concurrent" means neither author saw the other's edit, not "same clock time."
Never hand roll OT transform functions or a CRDT text type for production, use an established library and integrate it.
Convergence bugs are invisible in manual testing; write a deterministic replay test that applies the same edits in both possible orders and diffs the results.
This lesson covers making concurrent live edits converge, what happens after a dropped connection and a stale client rejoins is rung 7 (Reconnect and State Resync), which builds directly on whichever strategy you pick here.


Part 11. Reconnect And Resync.

Reconnect and State Resync.
The 30 second outage scenario: detect the gap, choose delta or snapshot, rebase what was pending, and never let replay double apply an edit.

Tier: 7/10 Closing the Gap Lesson handle:

Intuition.

Someone is editing a shared document on a train. The train enters a tunnel. For 30 seconds their socket is dead, not gracefully closed, just gone, the way TCP connections die when the underlying network vanishes without sending a FIN. The tunnel ends. The socket reconnects.

Now the client and the server each have a story to tell, and the stories don't match. The client's story: "here is what I had when we lost each other, and here are the three edits I made in the tunnel that I don't know if you got." The server's story: "here is everything that happened while you were gone, from four other people editing the same document." Reconnect and resync is the protocol for reconciling those two stories into one without losing anyone's work and without applying anything twice.

This is the lesson where the room (Lesson 1), the optimistic edit buffer (Lesson 5), and the sequence number machinery all get called on to do the thing they were built for. If you skipped straight here: you need a persistent room with authoritative state, and you need clients that already track pending vs confirmed edits with sequence numbers, or resync has nothing to hook into.
Common misconception: "The client just needs to reconnect the WebSocket and things pick back up." A new socket is a new socket. It has no memory of what happened on the old one. Reconnecting the transport is the easy 5% of this problem, resync is the other 95%, and it happens entirely at the application layer, not the transport layer.

What's actually happening.

Three separate problems get bundled under "reconnect," and conflating them is where most implementations go wrong.

Problem 1: Detecting that a gap happened at all. TCP doesn't reliably tell you a connection died, it can sit "open" for minutes with no data flowing while the actual network path is gone, especially through NAT and mobile carrier gateways. This is why Lesson 2's heartbeat mechanism matters here too: a missed heartbeat (or the onclose/onerror event when the browser finally notices) is your signal to stop trusting local state as current.

Problem 2: Closing the gap in server state. Every mutation to shared state should carry a monotonically increasing version number, a single global counter per document, or per room, incremented once per accepted mutation. The client remembers the last version number it had confirmed before the drop. On reconnect, it sends that number back: "I was at version 47." The server compares it to the current version (say, 52) and now knows exactly what the client is missing: versions 48 through 52.

Problem 3: Closing the gap in client state. The client didn't just fall behind, it may also have made edits during the outage that the server never received. Those live in the optimistic pending buffer from Lesson 5. Resync has to reconcile three sets at once: the client's last known confirmed state, the server's authoritative changes made in the meantime, and the client's own unsent pending edits.

The version number is the linchpin of the whole mechanism. Without it, the server has no cheap way to answer "what did this client miss", it would have to either resend everything (wasteful) or trust the client's account of what it has (unsafe). With it, "what did you miss" becomes a single comparison and a bounded query.

Takeaway: reconnect always ends the same way, client tells server its last version, server replies with either a delta or a snapshot, and only then does the client re send what it was holding.

Delta replay vs. snapshot: the actual decision.

This is a cost tradeoff, not a philosophical one. A delta is cheap to send when the gap is small, but the server has to have kept the history to replay it from. A snapshot is always correct and simple, but it can be expensive to compute and transfer for a large document, and it throws away the efficiency of only sending what changed.

The retention window is a real capacity planning decision: keep the last N operations, or the last T minutes of operations, per document. Size it around your expected worst case outage (a 30 second tunnel, a laptop sleep resume) rather than trying to cover arbitrarily long absences, past some point, a snapshot is simply cheaper and simpler than an ever growing log, and a client that's been gone for an hour has probably lost so much shared context that a fresh snapshot is the right mental model anyway.

Takeaway: the branch point is entirely about whether history covering the gap still exists on the server, everything downstream is identical either way.

Rebasing pending edits.

This is where Lesson 5's optimistic buffer earns its keep. The client's pending buffer holds edits it applied locally but never got confirmed, some may have been sent right before the drop and lost in flight, some were made entirely offline during the outage. After the client has the new base state (via delta or snapshot), it doesn't just throw pending edits away, it reapplies them on top of the new base and resends them to the server, exactly as if they were fresh optimistic edits. The server treats them like any other incoming mutation: validate, accept or reject, assign the next version number, broadcast.

The word "rebase" here means the same thing it means in, replaying your changes onto a new starting point rather than trying to merge two diverging histories. For structured text edits this might mean transforming operation positions (an insert at position 10 might now need to land at position 14 because someone else inserted 4 characters before it, this is literally what Operational Transformation, previewed in Lesson 6, exists to do). For coarser grained state (a Kanban card's status field) it might just mean "reapply the field level write and let last write wins or the CRDT merge rule sort it out."

The workflow (copy this).
Detect the gap. On onclose/onerror, or after N missed heartbeats, stop treating local state as live. Freeze the pending buffer, don't discard it. Show the user a "reconnecting" state rather than silently continuing to accept edits as if nothing happened.
Reconnect the transport. New WebSocket, exponential backoff with jitter on repeated failures. This is plumbing, it's Lesson 1's territory, not this lesson's.
Send a resync handshake, not a bare reconnect. The first application level message on the new socket must include the client's last confirmed version number (and document/room id, and client id). Don't wait for the server to ask.
Server decides delta vs. snapshot based on whether it retained history covering the gap, and replies accordingly.
Client applies the catch up state first, before touching its pending buffer. Order matters: the base must be current before anything is rebased onto it.
Client rebases and resends pending edits on top of the new base, tagged so the server can deduplicate (see idempotency below).
Server processes rebased edits normally, same validation, same conflict resolution path (Lesson 6) as any live edit, and assigns them fresh version numbers.
Client reconciles: pending items get promoted to confirmed as acks arrive, same mechanism as Lesson 5's steady state reconciliation. Only now does the UI leave the "reconnecting" state.
Re establish presence and subscriptions (Lessons 2 and 4), these were torn down with the old socket and don't come back for free just because the transport reconnected.

Produce the artifact.

Design the resync handshake for a document editing room, on paper, answering each of these concretely, this is the artifact, write it down:
What does the client send on reconnect? Specify the exact message shape: document id, last confirmed version, client id, and how the pending buffer is represented (a list of ops? a single squashed diff?).
What does "retained history" mean on your server? Pick a concrete retention policy, e.g., "last 500 operations per document" or "last 10 minutes", and state what happens at the boundary: does the server serve a delta for version 490 out of a 500 op window, or does it round down to a safety margin?
What triggers the snapshot fallback, precisely? Not found in log, gap exceeds a size threshold, document was compacted, enumerate the conditions.
How do you make replay idempotent? Assign every client originated operation a client generated unique id at creation time (not at send time, it must survive being resent after reconnect). The server keeps a short lived dedup table of recently processed op ids per client and drops repeats instead of double applying them.
What does the user see during resync? A spinner, a "reconnecting" banner, a diff highlight of what changed while they were away? Silence is the wrong answer, someone editing on a train wants to know their edits are safe.

Sketch the state machine your client's connection goes through. Name the entry and exit condition for each state.

Takeaway: "connected" isn't one state, a client is only safe to treat as live again after resyncing, not the moment the socket opens.

Pitfalls.
Treating socket open as sync complete. The single most common bug: the UI comes out of "reconnecting" the instant onopen fires, before the version handshake has completed. The user sees a document that looks current but is actually still on stale local state for another few hundred milliseconds, long enough for them to make an edit that gets silently mis based.
No idempotency key on pending edits, so reconnect double applies them. If the original send actually succeeded right before the drop (the ack just never arrived) and the client resends the same edit blind after reconnect, the server applies it twice, an insert happens twice, a counter increments twice. The fix is always the same: a client generated op id created at edit time, checked against a server side dedup table, not "assume the send failed just because we didn't hear back."
No retention window, so every gap is a full snapshot. Works, but wastes bandwidth on the common case (a 5 second wifi blip) to handle the rare case (a genuine 30 second tunnel). Size a real retention window instead of defaulting to "always snapshot."
Rebasing before applying the catch up state. Order matters. If you replay pending edits against your stale base and only then apply the server's delta, your rebase math is against the wrong starting point.
Version number scoped wrong. A single global counter across the entire server tells you nothing useful about one document's gap, scope the version counter per document (or per room), the same unit Lesson 9 will shard on.
Forgetting presence and subscriptions come back separately. The transport reconnecting doesn't re subscribe the client to the room or re announce its presence, those were state that lived on the old socket and must be explicitly redone after resync, not assumed to survive.
Unbounded reconnect retries hammering the server. A tunnel that lasts longer than expected, or a server that's actually down, turns naive immediate retry reconnect logic into a thundering herd. Exponential backoff with jitter is not optional polish here.

Terms used.
Version number, a monotonically increasing counter, scoped per document or room, incremented once per accepted mutation; the basis for the client and server to agree on how far apart they are.
Delta / catch up delta, the sequence of operations between the client's last known version and the server's current version, replayed to bring the client current without resending the whole document.
Snapshot, the full current state at a given version, sent wholesale instead of a delta, used when history covering the gap isn't available or the gap is too large to make delta replay worthwhile.
Retention window, how much recent history (by count or by time) the server keeps around specifically to serve deltas; a capacity planning decision, not a fixed protocol requirement.
Rebase, reapplying a client's pending (unsent or unconfirmed) edits on top of a newly adopted base state, rather than discarding them or naively concatenating two diverging histories.
Idempotent replay, the property that resending the same operation twice (because the client couldn't tell if the first send succeeded) has the same effect as sending it once, achieved via a client generated operation id and a server side dedup check.
Pending buffer, from Lesson 5: the client side record of edits applied locally but not yet confirmed by the server; the thing that has to survive a disconnect intact and get rebased on reconnect.

Going deeper.
Look at how your actual realtime backend (whatever you use, Socket.IO, a raw WebSocket service, a CRDT based sync engine like Yjs's provider protocol) exposes reconnect and resume. Most production libraries have already solved delta vs snapshot and idempotency; read their docs for the specific handshake shape rather than reinventing it, and compare it against the workflow above.
Read up on how offline first sync engines (the subject of Lesson 10) generalize this exact mechanism to arbitrarily long "outages", a 30 second tunnel and a week offline on a plane are the same problem at different scale, and the local first literature treats reconnect as the trivial case of sync.
If you work with git day to day, sit with the parallel deliberately: (get the delta of what you're missing) + (replay your local commits on top) is structurally the same operation this lesson describes, just for source code instead of live documents.

Check yourself.
Why isn't a bare "socket reconnected" event sufficient to consider the client back in sync?
What single piece of state does the client need to send the server on reconnect, and why does it make the delta vs snapshot decision possible?
A client made 3 local edits during a 30 second outage. Walk through what happens to them from disconnect through full resync.
Why can the same edit arrive at the server twice after a reconnect, and what mechanism prevents it from being applied twice?
What determines whether the server sends a delta or a full snapshot, and why isn't "always send a snapshot, it's simpler" a good default?

Answers
A reconnected socket is a blank transport with no memory of prior state, it says nothing about what state the client and server actually hold, whether they've diverged, or by how much. Sync only happens after an explicit application level handshake exchanges version numbers and reconciles state.
The client's last confirmed version number. Comparing it to the server's current version tells the server exactly what the client is missing, which is what makes the delta vs snapshot choice possible in the first place, without it the server has no cheap way to know the size of the gap.
They sit in the pending buffer, untouched, for the duration of the outage (not discarded). On reconnect, the client first applies the server's catch up state (delta or snapshot) to get current, then rebases all 3 pending edits on top of that new base, then resends them tagged with their original client generated ids. The server validates and applies each through normal mutation handling, assigning new version numbers, and the client promotes them from pending to confirmed as acks arrive.
It happens when an edit was actually sent and accepted by the server right before the connection dropped, but the acknowledgment never made it back to the client, the client can't distinguish "never arrived" from "arrived but ack was lost," so on reconnect it resends anything still marked pending. A client generated operation id plus a server side dedup check catches the duplicate and drops it instead of applying it twice.
Whether the server retained enough history to cover the gap, and how large the gap is relative to that retained history (its retention window). Always snapshot is simple but wastes bandwidth on the common case, most reconnects are short blips where a small delta is far cheaper than resending an entire large document.

TL;DR.
Reconnecting the transport (new WebSocket) and resyncing application state are two different problems, a socket reopening tells you nothing about whether state has converged.
A per document/per room monotonic version number is what lets client and server agree on the size of the gap; the client sends its last known version on reconnect.
Server replies with a delta (replay of missed operations) if it retained enough history to cover the gap, or a snapshot (full current state) otherwise, delta is cheap but requires a bounded retention window; snapshot always works but costs more.
The client's pending buffer (from optimistic edits, Lesson 5) must survive the outage intact, then get rebased on top of the newly adopted base state and resent, never discarded, never applied against a stale base.
Idempotent replay, a client generated op id checked against a server side dedup table, is what makes it safe to resend an edit whose original ack may have simply been lost, without risking a double apply.
Model the client connection as an explicit state machine; only leave "reconnecting" UI once resync, not just socket open, has completed.
Presence and subscriptions don't come back automatically with the transport; they were tied to the old socket and must be explicitly re established after resync.
Size the retention window around your realistic worst case outage, not an unbounded past, beyond that point a snapshot is the right tool, not a bigger log.


Part 12. Per Document Authorization.

Per Document Authorization.
A permission check is not a gate you pass once, in a long lived session it's a claim that decays the instant anything about the world changes.

Tier: 8/10 Live Authorization Lesson handle:

Intuition.

In a normal REST API, authorization is a doorman. A request arrives, the doorman checks the badge, the request either enters or gets turned away. The check and the access happen at the same instant, so a badge that was valid when checked is still valid for the ten milliseconds it takes to serve the response. Request/response authorization can afford to be lazy about time because there isn't much time involved.

A realtime collaborative session breaks that assumption completely. A client doesn't make one request, it opens a subscription and then sits inside it for minutes or hours, receiving a stream of pushes it never explicitly asked for one at a time. The "badge check" at connect time tells you nothing about whether that badge is still valid five minutes later when the document owner revokes the collaborator's access, or the workspace admin removes them from the team, or their share link expires. The doorman checked the badge at the door, but the badge holder is still in the building, and the building keeps whispering everything that happens inside it directly into their ear via the fan out mechanism from Tier 4.

So per document authorization in a realtime system is really two different problems wearing one name:
Gate checking, the ordinary thing: does this actor have permission to do this action right now? Checked on subscribe, checked on every mutation.
Revocation, the thing REST never has to think hard about: when permission that was granted is taken away mid session, how does the system notice, and how does it unwind everything that permission already caused, the open subscription, the presence entry, the cursor broadcasts, the pending optimistic edits sitting in someone's buffer?

Get only the first one right and you've built a system that's secure at the door and leaky forever after, a fired employee can keep watching the confidential doc update in realtime for as long as their tab stays open, because nobody ever told the socket that the person on the other end lost their badge.

What's actually happening.

Two checkpoints, not one.

Every mutating action in a collaborative session actually needs an authorization check at two distinct checkpoints, and conflating them is the single most common mistake:
On subscribe, when the client asks to join the room / open the channel for a document. This is a coarse check: can this identity see this document at all? It gates whether the subscription is created and whether the server starts fanning updates to this socket.
On every mutation, when a specific write arrives over that already open channel. This is a fine grained check, and it has to be repeated per write because the subscribe time check is now stale the moment it finishes running. A viewer only collaborator might be subscribed (they can see the doc) but not authorized to mutate it (they can't edit it). If you only check at subscribe time, every read only guest becomes a de facto editor the instant they send a manufactured edit message.

This is different from stateless APIs specifically because the subscription is long lived and the mutation is not the same event as the connection. In REST, "can this token GET /doc/42" and "can this token PATCH /doc/42" are usually two separate HTTP requests, each carrying its own auth header, so you'd never think to skip the check on one of them. In a socket based session, the connection itself often carries the auth context (a cookie or token exchanged once at handshake), and it's tempting to treat that handshake as authorization for everything that flows over the pipe afterward. That temptation is the vulnerability. The pipe is authenticated (you know who is talking) but each message still needs to be independently authorized (you know what they're allowed to do).
Common misconception: "I checked permissions when the socket connected, so everything sent over that socket afterward is already authorized." Connection time auth proves identity, not standing authorization for every subsequent action, and it definitely doesn't survive a permission change that happens after the handshake.

Mid session revocation: the part REST doesn't have.

The harder half of this lesson is what happens when authorization that was valid becomes invalid while the session is still open. Concretely: Alice shares a document with Bob. Bob subscribes, joins presence, starts editing. Thirty seconds later Alice removes Bob's access. What is supposed to happen to:
Bob's open subscription (should it keep receiving updates)?
Bob's presence entry (should other viewers still see "Bob is here")?
Bob's cursor broadcasts (should they still show up for other editors)?
Bob's in flight optimistic edits (the ones from Tier 5, sitting in his local pending buffer, sent but not yet acknowledged)?

None of this resolves itself. A permission revocation is a row changing in a permissions table somewhere; it has zero natural connection to a socket sitting in a connection pool three services away. Something has to actively notice the revocation and go find every live session that depended on it, then tear each one down. This is fundamentally a fan out problem in reverse: instead of fanning a document change out to N subscribers, you're fanning an authorization change out to find and kill N sessions.

The mechanism is usually: authorization changes get published to the same kind of pub/sub backplane used for document fan out (Tier 9), tagged by document ID and possibly by user ID. Every server process holding a live connection for that document listens for revocation events the same way it listens for content changes. When one arrives, it doesn't apply it as a document edit, it walks its local connection table, finds any socket belonging to the now unauthorized user for that document, and forcibly closes it (or downgrades it, if the new permission is "was editor, now viewer" rather than "no access at all").

A revocation is a second fan out event, it has to reach every server holding a live connection for that user and document, not just the database row.

Three things have to unwind together, and it's easy to handle one and forget the others:
The subscription itself. Stop pushing document changes to this socket. This is the headline item and the one everyone remembers.
Presence. Tier 2 established presence as soft, expiring, approximately true state. A revoked user's presence entry is now actively wrong, not just stale, other clients think Bob is watching a document he can no longer see. The presence entry needs to be explicitly removed, not left to expire on its normal heartbeat timeout, because "eventually wrong" is a worse property here than usual, you're leaking the fact that a specific document exists and that Bob was looking at it, to everyone still in the room.
In flight optimistic edits. If Bob had pending edits in his local buffer when revocation landed, the server must reject them (not silently drop, the client needs to know why its edit vanished) rather than half applying them because the reconciliation logic in Tier 5 doesn't know anything about authorization state.

Forgetting any one of these is what "authorization leak" means in practice for this tier: not a broken door, but a door that closes while a window stays open.

Where the check actually has to live.

A design smell to watch for: authorization logic that lives only in the API layer that handles the initial subscribe request, with the actual mutation handling code (often deep in whatever module applies operations to documents) trusting that "if a message got this far, it must be fine." In a realtime system the mutation handler is usually the most performance sensitive, most frequently executed piece of code in the whole system, every single keystroke or cursor move passes through it, which makes it exactly the place engineers are tempted to skip a permission check to save a database round trip. That temptation has to be resisted, or the check needs to be made cheap enough that skipping it is never worth it (cached permission lookups scoped to the room, invalidated on the same revocation event described above, rather than a live query per keystroke).

Subscribe time and mutation time checks are separate gates; revocation is a third path that reaches in and tears down state the first two already created.

Cost of getting this right.

None of this is free, and the judgment call every architect faces is how paranoid to be about it:

There's no universally correct row to pick, a two person personal project tool can reasonably skip active revocation and rely on "close the tab and it eventually times out." A tool handling legal documents, health records, or anything where "who could see this and when" matters for compliance cannot skip it. The mistake is not choosing deliberately, building subscribe time only auth by default because it's what a request/response mental model produces naturally, without ever asking whether mid session revocation matters for this product.

The workflow (copy this).
Identify every mutation path into the document, not just the obvious "edit" message type. Comments, reactions, metadata changes, permission changes themselves, anything that writes.
Add a subscribe time check: on join, look up the caller's permission level for this document; if none, refuse the subscription outright (no room entry, no presence entry created).
Add a mutation time check on every write path, keyed off the same permission lookup, cached per (user, document) pair for the life of the session and invalidated by the revocation event in step 5, never trust "they already subscribed" as proof of write access.
Distinguish permission levels explicitly (e.g., viewer vs. editor vs. owner) rather than a single boolean, since the subscribe check and mutation check often need different answers for the same user.
Publish authorization changes onto the fan out backplane, tagged by document and user, the same infrastructure used for content changes (Tier 9), so every server holding a relevant connection hears about it without polling.
On receiving a revocation event, walk local connections for that (user, document) pair and: close or downgrade the subscription, remove the presence entry explicitly (don't wait for heartbeat timeout), and reject any pending optimistic edits from that user with an explicit reason.
Tell the client why, not just that the connection dropped, a client that can't distinguish "network blip, please reconnect" from "you no longer have access, don't reconnect" will loop forever trying to rejoin a room it's banned from.

Produce the artifact.

Sketch, for one real document type in your system, the authorization matrix and the teardown checklist:

Permission matrix, one row per permission level, one column per action:

Revocation teardown checklist, for your actual system, list every piece of state a session accumulates that has to be found and removed when access is pulled: subscription entry, presence entry, cursor broadcast eligibility, pending edit buffer, any cached permission entry itself (so a stale cache doesn't keep granting access after the source of truth changed). If you can't name where each of these lives in your architecture, that's the gap this lesson is pointing at.

Pitfalls.
Checking only at subscribe time. The single most common gap, treats a long lived session like a one shot request and lets any subscribed socket send arbitrary mutations.
Trusting the socket's original auth forever. Connection time authentication proves who is talking, not that their permissions are still current five minutes into the session.
Revoking access in the database without telling any live session about it. The permission row is correct; every open socket is now lying about it until it happens to reconnect.
Killing the subscription but leaving the presence entry. Other clients keep seeing "Bob is here" for a document Bob can no longer open, a quiet information leak about who had access and when.
Killing the subscription but not rejecting pending optimistic edits. The client's local reconciliation logic (Tier 5) doesn't know about the revocation and may retry the edit, or worse, silently apply it locally with no server ever confirming or denying it.
Re checking permissions on every mutation with a live database query. Correct in principle, ruinous for latency at keystroke frequency, cache the permission per session and invalidate the cache via the same revocation event, don't query fresh every time.
No reason code on forced disconnect. A client that sees a closed socket and doesn't know whether to reconnect will either loop forever against a room it's banned from, or give up on a connection that was just a transient drop.
Downgrade treated the same as revoke. Editor demoted to viewer isn't "kick them out", it's "keep the subscription, stop accepting their mutations, tell the client its permission level changed." Handling every permission change as a hard disconnect is simpler to write and worse for the user.

Terms used.
Gate checking, an authorization check performed at a specific checkpoint (subscribe or mutation) to decide whether to allow an action.
Revocation, the act of removing a previously granted permission while a session that depended on it may still be open.
Forced teardown, the process of actively closing a subscription and cleaning up its associated state (presence, cursor eligibility, pending edits) in response to a revocation, rather than waiting for the client to disconnect naturally.
Fan out leak, a case where a subscription, presence entry, or broadcast channel keeps delivering data to a recipient whose authorization to receive it has already been withdrawn.
Permission cache invalidation, refreshing a per session cached permission lookup in response to an authorization change event, instead of querying the source of truth on every action.
Reason code, a machine readable explanation attached to a forced disconnect (e.g., access revoked vs. network error) telling the client whether reconnecting makes sense.

Going deeper.
Look at how your subscription/fan out backplane (Tier 9's pub/sub layer) can be reused for authorization change events, so revocation doesn't need a separate delivery mechanism.
Consider how permission downgrades (editor to viewer) should be represented differently from full revocation in your protocol, a single access denied message conflates two situations with different client side responses.
Think about the audit trail: for regulated data, "who could see this document and for how long after their access was removed" is often a compliance question, not just a technical one, the gap between revocation in the database and teardown on every socket is exactly the window an audit will ask about.

Check yourself.
Why is checking authorization only at subscribe time insufficient for a long lived collaborative session, even though it would be sufficient for a single REST request?
A collaborator's access is revoked while they have unsent optimistic edits sitting in their local pending buffer. What should happen to those edits, and why can't the reconciliation logic from Tier 5 handle this on its own?
Name three distinct pieces of session state (beyond the subscription itself) that a revocation needs to tear down, and explain what goes wrong if each is left standing.
Why does forcibly closing a socket on revocation need a reason code, rather than just closing it?
What's the tradeoff between checking permissions with a live database query on every mutation versus a cached per session permission that's invalidated by revocation events?

Answers
A REST request's auth check and the action happen at essentially the same instant, so a valid at check time badge is still valid when it's used. A subscription is long lived, the permission checked at subscribe time can become stale seconds or hours later if access is revoked, while the session and its fan out keep running as if nothing changed.
The server should reject them explicitly and tell the client why, rather than silently dropping or half applying them. Tier 5's reconciliation logic assumes edits will eventually be confirmed or rejected on content grounds (conflicts, stale versions), it has no concept of "the author is no longer allowed to write here," so authorization has to intercept the edit before it reaches ordinary reconciliation.
Presence entry (leaving it up shows a revoked user as still present, leaking who had access), cursor/awareness broadcast eligibility (keeps showing their live cursor to others), and cached permission entries (a stale cache can keep granting access to future mutations after the source of truth changed). Each one left standing is a form of continued access or information leak despite the "official" revocation.
Without a reason code the client can't distinguish a transient network drop (where reconnecting is the right move) from an intentional access revocation (where reconnecting will just get refused again, or worse, loop forever hammering a room it's banned from).
A live query per mutation is always correct but adds a database round trip at keystroke frequency, which is too slow for high frequency collaborative editing. A cached per session permission is fast but can go stale, it's only safe if it's actively invalidated by the same revocation event used for forced teardown, not left to expire on its own schedule.

TL;DR.
Authorization in a realtime session needs two checkpoints: on subscribe (coarse, can they see it) and on every mutation (fine grained, can they write it right now).
Connection time authentication proves identity, not standing authorization for everything sent over that connection afterward.
Revocation is authorization's version of fan out: a permission change has to actively reach every live session that depended on it, usually via the same pub/sub backplane used for content updates.
Forced teardown on revocation means closing the subscription, dropping the presence entry, stopping cursor broadcasts, and rejecting pending optimistic edits, all four, not just the subscription.
Presence left standing after revocation is an information leak: it shows a revoked user is still "here" on a document they can no longer see.
Cache permission checks per session for mutation time speed, and invalidate that cache via the revocation event, don't hit the database on every keystroke.
Always attach a reason code to a forced disconnect so the client knows whether to reconnect or give up.
Downgrades (editor to viewer) aren't the same as revocation, decide deliberately whether to keep the subscription alive with reduced rights or tear it down entirely.
How aggressively you implement mid session revocation is a real judgment call tied to the sensitivity of the data, casual shared docs can tolerate "eventually," regulated data usually can't.


Part 13. Scaling Fanout.

Scaling Fan out: Pub/Sub, Rooms, and Sharding.
One process can hold thousands of sockets, but not everyone in a room, a pub/sub backplane is what lets them hear each other anyway.

Tier: 9/10 Fan out at Scale Lesson handle:

Intuition.

Go back to Lesson 4's fan out model: a client subscribes, the server keeps a registry of who wants what, and one change gets pushed to every interested socket. That model quietly assumed something you never said out loud, that the registry, and every socket in it, lives in the same process. One list, one loop, one.

That assumption is fine until it isn't. A single process can hold a lot of open WebSocket connections, tens of thousands is routine. It cannot hold all of them, and even if it could, you wouldn't want it to: one process is one restart away from every connected user going dark at once. So you run more than one. Now user A is connected to node 1, user B is connected to node 2, they're both in the same document room, and A makes an edit. Node 1 knows about A. Node 1 has never heard of B. The fan out loop that used to be a single in memory iteration now has to cross a process boundary it didn't know existed.

This is the whole lesson in one sentence: fan out only works within a process's own memory, so scaling past one process means rebuilding fan out on top of a message bus that every process can talk to. Everything else, rooms, sticky sessions, hot room mitigation, is detail on top of that one structural fact.

What's actually happening.

Picture the single process world first, because it's the mental model everyone starts with and it's correct right up until it isn't.

One process, one subscriber map, no cross process problem, until traffic outgrows a single box.

The moment you add a second node, the in memory subscriber map stops being the whole truth. Node 1's map only knows about sockets attached to node 1. If you don't do anything about it, an edit from a client on node 1 will silently never reach a client on node 2 who is looking at the exact same document. Nobody gets an error. The message just doesn't go anywhere. This is the failure mode you're defending against, and it's insidious because it works perfectly in dev (one process, one node) and breaks only once you deploy more than one instance, which is usually the first time anyone thinks about scaling at all.

The fix is a pub/sub backplane: a message bus that every application node subscribes to, sitting between your app processes. Redis Pub/Sub, NATS, Kafka, a cloud provider's managed pub/sub, the specific product doesn't matter for this lesson; what matters is the shape. When a mutation happens on any node, that node doesn't just fan out to its own local sockets, it publishes the event to the backplane, on a channel keyed by room. Every node has previously subscribed to the channels for the rooms it currently has local clients in. The backplane redelivers the event to all subscribed nodes, and each node then does its own local fan out to whichever of its own sockets are in that room.

Every mutation gets a local fan out and a backplane publish, the backplane is what lets nodes hear about rooms they don't personally hold sockets for.

Notice the shape: local fan out didn't go away. Lesson 4's registry and loop is still exactly how a node delivers to its own sockets. Pub/sub doesn't replace that, it's a second, outer layer that keeps every node's local registry in sync with what's happening on every other node. Each node is doing two things now: publish every local mutation to the bus, and subscribe to the bus for rooms it has local interest in, then fan out locally on receipt.

Rooms as the unit of subscription. This is why "room" as a concept (from Lesson 1) turns out to matter for scaling, not just for organizing state. If your pub/sub channel granularity is "everything", one global firehose, every node has to filter every message to figure out if it cares, which burns CPU and bandwidth on messages nobody local wants. If the channel granularity is "one channel per room," a node only subscribes to the channels for rooms it actually has clients in right now, and unsubscribes when the last local client leaves that room. This is why rooms are called the sharding unit: the room is the natural boundary at which interest is scoped, so it's also the natural boundary at which subscription (and later, placement) is scoped.

Sticky sessions. WebSockets are stateful, long lived TCP connections, unlike a stateless HTTP request, a socket can't be freely load balanced to a different backend on every message, because the backend holds in memory state about that connection (which room it's in, what it's authorized for, its sequence numbers from Lesson 5). So the load balancer needs session affinity: once a client's WebSocket handshake lands on node 3, every message on that same connection stays on node 3 for the connection's lifetime. This is usually done by hashing something stable about the client (a session cookie, a client ID) to pick the node, or by having the load balancer remember the mapping. Sticky sessions solve placement of a connection; they do nothing for cross node delivery, that's still the backplane's job. The two mechanisms are often confused because they show up together, but they solve different problems: stickiness answers "which node does this socket live on," pub/sub answers "how does an update reach sockets on other nodes."

Hot rooms. Sharding by room works well when interest is roughly evenly spread across rooms. It breaks down when one room gets far more traffic or far more concurrent clients than the rest, a viral shared document, a company wide meeting, a launch day announcement thread. A hot room can concentrate enough connections and enough message volume that it overwhelms a single node's fan out loop or a single pub/sub channel's throughput, even though the rest of the system is nowhere near capacity. The mitigations are qualitatively distinct approaches with real tradeoffs, not a single trick:
Fan out tree / relay layer, instead of the origin node publishing directly to every subscriber node, insert an intermediate layer of relay nodes that each hold a slice of subscribers, so no single node's socket list grows unbounded. Trades simplicity for a bound on per node fan out.
Read replicas of hot state, for read heavy hot rooms, replicate the room's current state to multiple nodes so reads don't all funnel through one place, at the cost of extra replication lag to reason about.
Splitting the room itself, if the room's content is partitionable (e.g., different document sections, different sub channels), shard it further so "the room" is no longer a single indivisible unit. Only works if the product semantics tolerate it.
Just accepting the ceiling, for some products, capping room size or degrading gracefully (e.g., switching a huge room to lower frequency updates) is more honest than building relay infrastructure for a rare case.

None of these are free, and a system without a hot room story is fine until the one time a room goes viral, which is exactly when you can least afford it to be down.
Common misconception: "Pub/sub replaces the subscriber registry from Lesson 4." It doesn't, it wraps it. Each node still keeps its own local, in memory registry of its own sockets and does the fast local fan out loop exactly as before. Pub/sub only solves the problem of getting a mutation from the node that received it to the other nodes that also have interested sockets. If you rip out local fan out and route every single delivery through the backplane, including delivery to sockets on the same node, you've added a network hop and a serialization round trip to the cheapest, most latency sensitive path in the system for no reason.

The workflow (copy this).

When you're standing up fan out that needs to survive more than one process, work through it in this order:
Confirm rooms are already your subscription boundary. If Lesson 4's registry is keyed by room (not "give me everything" or "give me this one document field"), you're set up correctly for sharding. If it isn't, fix that first, retrofitting room scoped subscriptions after adding pub/sub is strictly harder.
Pick a pub/sub transport and decide what "at least once" means for you. Most pub/sub backplanes (Redis Pub/Sub especially) do not guarantee delivery, a node that's briefly disconnected from the bus can miss a publish with no recovery, which is a different failure than the reconnect and resync problem from Lesson 7 and needs its own answer (durable log like Kafka, or accept the loss and lean on periodic resync).
On every node, subscribe to a pub/sub channel per room the node has at least one local socket in. Subscribe when the first local client joins a room; unsubscribe when the last local client leaves. Don't subscribe to channels for rooms with zero local interest, that's the whole point of scoping by room.
On mutation, do local fan out and backplane publish as two separate, both mandatory steps. Local fan out serves your own sockets with minimum latency. The publish is what makes other nodes aware. Neither one substitutes for the other.
On backplane receipt, treat it exactly like a local mutation for fan out purposes, same local registry loop from Lesson 4, just triggered by an inbound bus message instead of an inbound client message. Guard against re publishing what you just received (a node shouldn't re broadcast a message it got from the bus back onto the bus, or you get an infinite loop).
Configure the load balancer for sticky sessions on the WebSocket upgrade path, and keep authorization/session state either sticky local or in a shared store the sticky node can read, don't assume every node can serve every connection interchangeably.
Instrument room size and per room message rate, and decide your hot room policy before you need it, relay layer, splitting, or an accepted ceiling. Whichever you pick, write down the number where it kicks in.

Produce the artifact.

Draw the deployment topology for a realtime feature you're building or maintaining, showing: N app nodes, the pub/sub backplane between them, the load balancer with sticky sessions in front, and at least two rooms with clients split across nodes to make the cross node case explicit (not everyone in the same room on the same node, that hides the whole problem). Annotate one arrow as "local fan out" and one as "backplane publish" so the two mechanisms are visually distinct. Then write one paragraph: what is your hot room mitigation, and at what room size or message rate does it activate? If you don't have one yet, write "no mitigation, accepted ceiling of N concurrent clients per room" so the gap is a documented decision, not a silent gap.

Pitfalls.
Building and testing only against a single node. Everything about fan out works in local dev with one process. The cross node bug only exists once you run two instances, which means it's invisible until staging or production, test with at least two app instances behind the same load balancer before calling fan out done.
Forgetting to unsubscribe from empty rooms. If a node never unsubscribes from a room's channel after its last local client leaves, it keeps paying the cost of receiving and discarding messages for rooms it has no one to deliver to, a slow bandwidth and CPU leak that scales with total rooms ever visited, not rooms currently active.
Treating pub/sub delivery as reliable when the chosen transport isn't. Redis Pub/Sub, in particular, drops messages published while a subscriber is disconnected, there's no queue, no replay. If a node bounces for even a second, it misses whatever was published during that window, with no error and no signal. Know your transport's guarantee, and if it's fire and forget, lean on your Lesson 7 resync path as the safety net rather than assuming pub/sub alone is durable.
Conflating sticky sessions with data consistency. Sticky sessions guarantee a connection stays on one node; they don't guarantee that node has the freshest room state, especially right after a client reconnects and might get routed to a different node than before. Don't use "it's sticky" as an excuse to skip the resync logic from Lesson 7.
No hot room plan until a room actually goes hot. The room that blows up traffic wise is rarely the one you load tested. Decide the mitigation and the threshold in advance; deciding it live, during an incident, on the room your biggest customer is currently in, is the worst possible time.
Re broadcasting bus messages back onto the bus. If the code path that handles an inbound pub/sub message doesn't distinguish it from a locally originated mutation, you can accidentally publish it again, creating duplicate delivery or, worse, an amplifying loop across nodes.

Terms used.
Pub/sub backplane, a message bus (Redis Pub/Sub, NATS, Kafka, a managed cloud pub/sub service) that sits between application nodes so a publish on one node is delivered to every other subscribed node, independent of any client connection.
Fan out, from Lesson 4: delivering one update to every locally connected socket interested in it, via an in memory subscriber loop.
Room, from Lesson 1: the unit of shared state and, in this lesson, the unit of pub/sub subscription and sharding, a node subscribes to a room's channel only while it has local sockets in that room.
Sticky sessions (session affinity), a load balancer policy that pins a given client connection to the same backend node for the connection's lifetime, required because WebSocket connections carry in memory state that isn't portable between nodes on every message.
Sharding, splitting total load across multiple nodes by a key (here, room) so no single node has to hold every connection or handle every message.
Hot room, a room whose traffic or connection count is disproportionately larger than typical rooms, capable of overwhelming a single node or channel even when aggregate system load is fine.
At least once / at most once delivery, whether a pub/sub transport guarantees a message reaches every current subscriber (durable log semantics) or can silently drop it for a temporarily disconnected subscriber (fire and forget semantics, e.g. plain Redis Pub/Sub).

Going deeper.
Look up how Redis Pub/Sub's delivery guarantees differ from Redis Streams, and why some realtime systems layer a durable log underneath plain pub/sub specifically to survive node restarts.
Read how collaborative editors that publish their fan out architecture (search for "presence sharding" or "room sharding websocket" write ups from companies running large realtime products) describe their hot room mitigations, the specific numbers will vary by product, but the shape of the tradeoffs (relay layers vs. splitting vs. accepted ceilings) recurs.
Compare a broker based backplane (Redis, NATS) against a peer to peer gossip approach between app nodes, and consider why almost nobody picks gossip for this, the operational simplicity of a central bus usually wins until you're at a scale most teams never reach.

Check yourself.
A client on node 1 edits a document. A different client, in the same room, is connected to node 2. Trace every hop the update takes to reach the second client.
Why can't you just make every pub/sub channel "everything, no room scoping" and filter client side on each node? What does that cost you?
What specific problem do sticky sessions solve, and what problem do they not solve that people sometimes assume they do?
Your pub/sub transport is fire and forget (like plain Redis Pub/Sub) and a node's connection to the bus blips for two seconds during a burst of edits. What actually happens to those edits from that node's local clients' perspective, and what mechanism from an earlier lesson is your safety net?
Name two structurally different ways to mitigate a hot room, and one situation where "accept a ceiling" is the more honest answer than either.

Answers
Node 1 receives the edit, applies it, fans it out locally to any of its own sockets in that room, and publishes the event to the backplane on the room's channel. Node 2, having previously subscribed to that channel because it has a local client in the room, receives the publish and fans it out locally to its own sockets, including the second client.
You'd deliver every message to every node regardless of local interest, forcing each node to receive, deserialize, and filter traffic for rooms it has no clients in, wasted bandwidth and CPU that scales with total system traffic instead of the node's actual local interest, and it gets worse as you add more rooms and more nodes.
Sticky sessions solve where a given connection is served from, pinning it to one node so that node's in memory per connection state stays valid. They do not solve cross node message delivery (that's pub/sub's job) and they don't guarantee the node a client lands on has the freshest state, especially after a reconnect.
Any edits published during that two second gap are silently dropped for that node, no error, no retry, nothing arrives. The safety net is the reconnect/resync mechanism from Lesson 7: version numbers and a catch up fetch let the node (and its clients) detect they're behind and pull a fresh snapshot or delta rather than relying on pub/sub having delivered everything.
Two structurally different mitigations: (a) inserting a relay/fan out tree layer so no single node's subscriber list grows unbounded, and (b) splitting the room's content into shardable sub units if the product semantics allow it. "Accept a ceiling" is more honest when the hot room case is rare enough, or the product tolerant enough of degraded behavior at extreme size, that building relay infrastructure would cost more engineering effort than the scenario justifies, better to cap and communicate the limit than build unused machinery.

TL;DR.
One process's in memory fan out only reaches sockets on that process, scaling past one node means an update from node 1 will never silently reach node 2's clients unless you build a bridge.
The bridge is a pub/sub backplane: every mutation gets a local fan out (fast, in memory, unchanged from Lesson 4) and a publish to the bus; other nodes receive the publish and do their own local fan out.
Rooms are the sharding unit, nodes subscribe to a room's channel only while they have local clients in it, keeping the backplane traffic scoped to actual interest instead of a global firehose.
Sticky sessions pin a connection to one node for its lifetime (required because WebSocket state is in memory and per node), this is a separate mechanism from pub/sub and solves a different problem (placement, not delivery).
Know your pub/sub transport's delivery guarantee, fire and forget transports (plain Redis Pub/Sub) can silently drop messages during a brief disconnect; the Lesson 7 resync path is your safety net, not an optional extra.
Hot rooms break the "shard evenly by room" assumption, plan a mitigation (relay layer, state splitting, or an accepted ceiling) before one goes viral, not during the incident.
Test fan out with at least two app instances before calling it done, the cross node bug is invisible in single process dev and staging setups that only ever run one node.


Part 14. Offline Sync And Judgment.

Offline, Sync, and Architect Judgment.
Offline is a reconnect gap with no upper bound, and the point where you must decide whether to build any of this at all.

Tier: 10/10 Offline and Judgment Lesson handle:

Intuition.

Every lesson in this ladder up to now assumed the gap was short. Lesson 7 handled a 30 second tunnel outage: reconnect, diff versions, replay or resnapshot, rebase pending edits. The client was offline for a little while, but it knew it, the server knew it, and both sides expected the reunion.

Offline breaks that assumption in three ways at once. The gap isn't 30 seconds, it's unbounded, could be a subway tunnel, could be three days in a cabin with no signal. The client can't just buffer and wait; a person is using the app right now with no network, and it has to work anyway, which means every mutation has to apply locally with zero server round trip, not just optimistically pending confirmation like lesson 5, but confidently final until proven otherwise. And the reconciliation problem multiplies: instead of one client rejoining after a short gap, you might have three people who each edited the same document offline for a day, and now all three come back online within the same minute.

So offline isn't a new problem. It's the reconnect problem (lesson 7) stretched to its breaking point, forcing you to actually use the conflict resolution machinery from lesson 6 instead of getting away with LWW. And underneath all of that sits the real subject of this closing lesson: most of what you've learned in this ladder is expensive to build and operate. The last section is about knowing when to pay that cost, when to buy it off a vendor, and when to not build realtime at all.

What's actually happening.

Offline as reconnect with the timer removed. In lesson 7, "detect the gap" meant comparing a last known version number against the server's current version on reconnect. Offline doesn't change that mechanism, it changes the shape of what happened during the gap. In a 30 second outage, the client almost certainly made zero or one edits. After a day offline, the client may have made hundreds, across multiple documents, while the server (and other collaborators) made hundreds more. The catch up delta from lesson 7 might now be enormous, or the server might reasonably refuse to keep a delta log going back that far and force a full resnapshot instead. The judgment call, replay delta vs. fetch snapshot, that lesson 7 introduced as an optimization now becomes closer to a hard requirement past some outage length.

Local first storage. A client that's merely optimistic (lesson 5) still treats the server as the source of truth it's racing to confirm against. A client built for offline treats its own local store as authoritative for the user's own experience, reads and writes go to a local database (IndexedDB, SQLite, a CRDT document store) with no network involved, full stop. The server becomes a sync target the local store reconciles with when it can, not a gate the local store waits on. This is the architectural shift: optimistic with reconciliation says "assume yes, correct if wrong"; local first says "the local copy simply is the document, and syncing is a background concern."

Queued mutations. Every offline write goes into a durable, ordered outbox on the client, not just an in memory in flight buffer (lesson 5's pending list lived in memory and assumed reconnection within seconds). This queue has to survive app restarts and device reboots, because "offline" might outlast the browser tab. When connectivity returns, the queue drains in order, and each queued mutation needs the same idempotency guarantee lesson 7 required for replayed deltas: if the client sends a mutation twice because a send was interrupted mid flight, applying it twice must not double apply the effect.

Tombstones. Deletion is the sharp edge of offline sync. If client A deletes a document while offline, and client B edits that same document while also offline, what happens when both reconnect? If deletion just removes the record, there's nothing left to merge against, B's edit resurrects a document A thought was gone, or B's edit is silently dropped with no explanation. Tombstones solve this by turning delete into a write: instead of removing the record, you mark it deleted (with a timestamp/version) and keep it around. Now deletion participates in conflict resolution like any other edit, a later edit can "win" over a tombstone (undeleting), or the tombstone can win and the edit is discarded, but either way it's a resolvable conflict instead of data silently vanishing. The cost is that tombstones accumulate and need eventual garbage collection once you're confident no client is still holding a stale pre tombstone view.

CRDTs as the offline enabler. Lesson 6 introduced CRDTs as one of three qualitative families for making concurrent edits converge, alongside LWW and OT. Here's why CRDTs specifically matter for offline: OT's transformation math is defined relative to the server's total order of operations, it assumes a central authority is available to sequence operations as they arrive, which is exactly what's missing for a client that's been disconnected for a day. LWW technically still works offline (every write carries a timestamp, latest wins), but it silently discards whichever offline client loses the timestamp race, fine for a presence flag, unacceptable for a day of someone's document edits. CRDTs are designed to merge correctly without a central sequencer: any two states, merged in any order, converge to the same result, which is precisely the guarantee you need when clients might reconnect in any order, any combination, after any gap length. That's not a coincidence, CRDTs were largely developed for this problem. They're not free (metadata overhead, and "converges" doesn't always mean "converges to what the user wanted", see the pitfalls below), but they're the family that doesn't require a reachable authority to do its job.

Takeaway: offline is reconnect (lesson 7) with an unbounded gap, which forces snapshot and merge instead of simple delta replay, and makes CRDT style convergence the only family that doesn't need a reachable authority to do it.

The judgment layer. Everything above costs engineering time and ongoing operational complexity: a local first store, a durable queue, tombstone bookkeeping, a merge strategy that actually converges, a pub/sub backplane for fan out at scale (lesson 9), presence heartbeats, awareness throttling. None of it is free, and a working senior/staff level instinct is to ask, before building any of it, whether the product actually needs it, and if it does, whether you should build it or buy it.

Three questions drive that call:
Do multiple people need to see each other's changes live, or is "last save wins, refresh to see updates" good enough? A shared settings page that two admins might both edit within the same week doesn't need presence, cursors, or CRDTs, it needs a version check on save and a "someone else changed this, reload?" prompt. That's request/response with an optimistic concurrency check, not a realtime session at all. Realtime infrastructure solves a problem, concurrent, simultaneous, visible collaboration, that a lot of "collaborative" features don't actually have.
If it does need realtime, does it need to be built, or can it be bought? Presence, awareness, fan out, and even CRDT sync are now well served by managed platforms (sync engines, realtime backends as a service, hosted pub/sub). Building your own room server, subscription registry, and reconnect/resync pipeline is a multi month investment that only pays off if realtime collaboration is close to your product's core differentiator, or if you have requirements (data residency, offline guarantees, cost at your specific scale, a conflict model the vendor doesn't support) that a vendor genuinely can't meet. If collaboration is a supporting feature, not the product, buying is usually the right call, you're trading a recurring bill for months of engineering time and an ongoing on call burden.
If it needs to be built, does it need to go all the way to CRDTs and offline first, or does "optimistic edits + reconnect resync" (lessons 5 and 7) cover the real usage pattern? Full offline support with local first storage and CRDT merge is expensive relative to "handle brief network drops gracefully." Most products with realtime collaboration never need true offline editing, they need to survive a spotty coffee shop wifi connection, which lesson 7's reconnect and resync pattern already covers. Reach for tombstones and CRDT merge only when users genuinely go offline for extended periods and keep editing while they're gone, field work, travel, intermittent connectivity by design, not just "the wifi hiccuped."

Takeaway: most "collaborative" features don't need the full stack, walk the tree from "do we need realtime at all" down to "do we need true offline" before writing a room server.
Common misconception: "We have real time features, so we need CRDTs." CRDTs solve one specific problem, convergent merging without a reachable authority, and they cost real complexity (merge semantics that are hard to reason about, metadata overhead that grows with history, and edge cases where "converges" doesn't mean "converges to what any user actually wanted"). If your gaps are always short (lesson 7's reconnect and resync territory) and a central server is always reachable to sequence operations, OT or even careful LWW is simpler and cheaper. Reach for CRDTs when the authority genuinely isn't reachable, true offline, not by default.

The workflow (copy this).

This is the decision workflow for the judgment call, followed by the technical workflow for whichever tier you land on.

1. Scope the actual collaboration requirement. Ask: does a user need to see someone else's change while both are actively present, or is eventual consistency (reload and it's updated) acceptable? Write this down as a requirement, not an assumption, "it'd be nice to see cursors" is not the same requirement as "traders need to see each other's order changes within 200ms."

2. If realtime is required, size the build vs buy decision. List what you'd need: presence (lesson 2), awareness (lesson 3), fan out (lesson 4), optimistic edits (lesson 5), a conflict strategy (lesson 6), reconnect/resync (lesson 7), authorization (lesson 8), scaled fan out (lesson 9). Check whether a managed platform covers your conflict model, your latency needs, and your compliance/residency constraints. If yes, and collaboration isn't your product's differentiator, buy.

3. If building, default to optimistic edits + reconnect/resync (lessons 5 and 7), not full offline. This covers flaky connections, tab sleep, tunnel outages, the overwhelming majority of "the network dropped" cases, with the LWW or OT machinery from lesson 6, whichever fits your data model.

4. Only add local first storage, queued mutations, tombstones, and CRDT merge if users genuinely edit while disconnected for extended periods. Confirm this with actual usage data or a hard product requirement (field techs, offline first mobile, air gapped environments), don't build it speculatively "in case someone goes offline."

5. If you do build offline support, design the tombstone and garbage collection policy up front, not after the first "deleted item came back from the dead" bug report. Decide: how long do tombstones live, what triggers cleanup, and what happens to a client that's been offline longer than the tombstone retention window (it should be forced into the snapshot path from lesson 7, not a delta replay that's missing tombstones it needs).

Produce the artifact.

Produce a one page build/buy/skip decision brief for a hypothetical feature: a shared whiteboard tool where teams sketch diagrams together. Structure it as:
Requirement statement: does this need live simultaneous visibility (yes, sketching together requires seeing strokes as they happen), and does it need true offline editing (decide and justify, do whiteboard users realistically sketch for hours with zero connectivity, or is this a wifi hiccup case)?
Tier selection: walk the second flowchart above and land on one of: request/response, buy managed realtime, build to reconnect/resync, or build to full offline+CRDT. State which box you land in and why, referencing the specific requirement that pushed you there.
If build, list the lesson by lesson components required (presence for who's in the room, awareness for live strokes, fan out for broadcasting to the room, optimistic edits for the drawer's own strokes, a conflict strategy for simultaneous strokes on the same shape, reconnect/resync for drops, authorization for who can edit vs. view, scaled fan out if you expect large rooms).
Cost callout: name the one or two components that would be the most expensive to build correctly (for a whiteboard, this is almost always the conflict strategy for shared shapes) and state whether that pushes you back toward buying instead.

This exercises the actual skill this lesson teaches: not implementing CRDTs, but deciding whether you need to.

Pitfalls.
Building full offline support because "realtime" was in the requirements doc. Realtime and offline are different problems. A feature can need live presence and cursors (people editing together, right now, always connected) without ever needing a client to function with zero network for hours. Confirm which one you actually have before reaching for local first storage.
Treating CRDTs as a drop in replacement for "we didn't think about conflicts." CRDTs guarantee mathematical convergence, all replicas end up in the same state, not that the converged state is what any user intended. Two people independently reordering a list offline will converge to some order; it may not be either person's order. CRDTs remove the "diverged forever" failure mode, not the "surprised the user" failure mode.
Deleting instead of tombstoning, then being surprised when offline edits resurrect deleted data or vanish silently. If delete just removes the row, there's no conflict to resolve, the last sync wins by accident, not by design, and it's frequently the wrong accident.
Letting the outbox queue grow unbounded with no idempotency key. A queued mutation that gets retried after a partial send (connection dropped mid request, client isn't sure if the server got it) must be safe to apply twice. Without an idempotency key per mutation, a offline user's edit can silently double apply on reconnect, the same failure mode lesson 7 warned about for delta replay, but now with a much longer window for it to bite.
Skipping the "do we even need this" question because the technology is interesting. This whole ladder is a lot of infrastructure. Presence heartbeats, awareness throttling, subscription registries, pub/sub backplanes, CRDT merge logic, all of it is justified by a specific product requirement (people need to see each other working, live) and unjustified without one. The most common real world mistake in this space isn't a bad conflict resolution algorithm, it's building any of this for a feature that only needed "reload to see updates."
Buying a managed sync platform without checking its conflict model against your data. Not every vendor CRDT implementation handles every data shape (nested structures, rich text, relational references between documents) equally well. Verify against your actual data model before committing, the same way you'd verify a database's consistency guarantees before betting your application on them.

Terms used.
Local first store, a client side database that is the primary source of truth for the user's own view, with server sync as a background concern rather than a blocking dependency.
Outbox queue, a durable, ordered list of mutations made while offline, persisted so it survives restarts, drained to the server on reconnect.
Tombstone, a deletion recorded as a marked deleted write (with timestamp/version) instead of a removed record, so deletion can participate in conflict resolution instead of silently erasing data other clients might still reference.
Idempotent replay, applying the same mutation or delta twice produces the same result as applying it once; required for safely retrying queued mutations or replayed deltas after an uncertain send.
CRDT (Conflict free Replicated Data Type), a data structure whose merge operation is designed to converge to the same state regardless of the order replicas are merged in, without needing a reachable central authority to sequence operations (introduced qualitatively in lesson 6; here, the specific property, no authority needed convergence, is why it fits offline).
Build vs. buy, the decision of whether to implement a capability in house or adopt a vendor/managed platform, weighed against how close that capability is to the product's core differentiator and what a vendor can or can't guarantee.

Going deeper.
Revisit lesson 6 (Conflict Resolution: LWW vs OT vs CRDT) for the qualitative tradeoffs between the three families, this lesson assumes that comparison and applies it specifically to the offline case.
Revisit lesson 7 (Reconnect and State Resync), offline is that lesson's scenario with the outage duration and concurrent edit count both turned up, and the delta vs snapshot decision point is the same decision point, just more frequently forced toward snapshot.
Look into how sync engines and local first frameworks in the wild (search for "local first software," a term coined in a well known Ink & Switch essay) frame the tradeoffs, the ideas in this lesson (local first storage, outbox queues, tombstones, CRDT merge) are a distillation of that broader body of work, not a from scratch invention.
If you pursue the build path for real, research a specific CRDT library's documentation for how it represents your actual data shape (text, JSON like structures, ordered lists) before assuming "CRDT" is a single interchangeable technique, the concrete data structures differ a lot by shape.

Check yourself.
Why doesn't OT (operational transformation) work well for true offline editing, even though it works fine for lesson 7's short outage reconnect case?
What specific problem do tombstones solve that a plain delete doesn't?
A product manager says "we need CRDTs for our comments feature." What two questions from this lesson's judgment framework would you ask before agreeing to build them?
What's the difference between the "optimistic edits + reconnect/resync" tier and the "full offline" tier, and what single fact about actual user behavior should decide which one you build?
Why is "converges" (a CRDT's guarantee) not the same as "correct" or "what the user wanted"?

Answers
OT's transformation math operates relative to the server's total order of operations, it needs a reachable central authority to sequence operations as they arrive so concurrent edits can be transformed against each other correctly. A client offline for an extended period has no access to that authority while editing, so there's nothing to transform against until it reconnects, and by then the transformation problem has grown to cover everything that happened during the whole gap, which is exactly the scale OT wasn't designed for. CRDTs, by contrast, are built to merge correctly without needing that authority available at edit time.
A plain delete removes the record, so there's nothing left for a conflicting concurrent edit to merge against, the result is either silent data resurrection (an offline edit brings back a deleted document) or silent data loss (the delete wins with no explanation). A tombstone keeps a marked deleted record around so the deletion is a resolvable write that participates in conflict resolution like any other edit, instead of an operation that erases the possibility of resolution.
(1) Does this feature actually need live, simultaneous visibility into others' changes, or would "reload to see updates" be acceptable, i.e., do we need realtime at all? (2) If realtime is genuinely needed, do users actually edit comments while disconnected for extended periods, or is this really just a flaky connection case that optimistic edits plus reconnect/resync already covers without CRDTs?
Optimistic edits + reconnect/resync applies edits locally and reconciles with the server on short gaps (dropped wifi, sleeping tab), relying on a reachable server to sequence and resolve most of the time. Full offline adds a local first store, a durable outbox queue, tombstones, and CRDT merge so the app keeps working correctly with zero server contact for extended periods. The deciding fact is whether users genuinely keep working with no connectivity at all for a meaningful stretch of time, not whether the network is sometimes unreliable.
A CRDT's merge guarantee only promises that all replicas end up in the same state regardless of merge order, it says nothing about whether that resulting state matches any user's intent. Two people offline reordering the same list, or editing overlapping structure, will converge to some single state, but that state can still surprise or frustrate a user even though the system behaved "correctly" by the CRDT's own definition.

TL;DR.
Offline is lesson 7's reconnect scenario with the gap made unbounded: instead of a short delta, you may need a full snapshot merge, and concurrent offline edits from multiple clients become common instead of rare.
Local first storage treats the client's own database as authoritative for the user's experience; the server becomes a background sync target, not a blocking gate.
Queued mutations need to be durable (survive restarts) and idempotent (safe to replay), the same requirement lesson 7 placed on delta replay, now over a much longer window.
Tombstones turn deletion into a resolvable write instead of an erasure, so offline deletes and offline edits can be merged instead of silently conflicting.
CRDTs matter for offline specifically because they converge without needing a reachable central authority, the property OT depends on and true offline can't guarantee.
CRDT convergence guarantees replicas agree, not that the agreed state matches user intent, don't treat "converges" as "correct."
The judgment layer matters more than the mechanics: most "collaborative" features don't need live simultaneous visibility at all, most that do don't need true offline, and most that need offline should still ask build vs buy before writing a sync engine from scratch.
Default build target: optimistic edits + reconnect/resync (lessons 5 and 7). Escalate to local first + tombstones + CRDTs only on confirmed extended disconnection usage, not speculatively.
Buy managed realtime/sync platforms when collaboration is a supporting feature, not the product's differentiator, verify the vendor's conflict model against your actual data shape first.
The most common real world mistake in this space is building presence, awareness, fan out, or CRDT machinery for a feature that only ever needed "reload to see updates."


Part 15. Debug.

Realtime Collaboration: Debugging at Staff Level.
How the product layer above the socket actually breaks, the failure taxonomy, the first fifteen minutes triage order, how to bisect a bug that lives across five clients and three servers, the classic nightmares (convergence heisenbugs, double apply on reconnect, permission leaks, hot rooms), the false trails that send people chasing the wrong hop, and when a staff engineer stops root causing and stabilizes instead.

Debugging here is unlike debugging a request/response service, and the difference is the whole game. A normal bug is reproducible and local: one request, one stack trace, one machine. A realtime collaboration bug is emergent and distributed: it only exists because several views of one shared truth drifted apart, so it lives in the gaps between processes, five browser tabs, one or more server nodes, and a pub/sub backplane, and much of the evidence (presence, cursors, in flight edits) evaporates the instant you disturb it. The instinct that serves you everywhere else, "reload and see", is actively harmful here, because a reload re fetches a fresh snapshot and heals the symptom while destroying the cause.

This page is about diagnosing that class of failure. It assumes the transport works, if the socket itself won't open or dies at the TLS layer, that is./tcp tls quic/ index.md, not this. Everything here is about the shared truth going wrong while the bytes flow fine.

How this layer fails.

The characteristic failure modes of this domain, each a direct consequence of many views of one truth drifting apart:
Divergence (broken convergence). Two clients edited concurrently and ended in different final states. The cardinal sin, the one property the whole conflict resolution rung exists to guarantee, quietly violated. Often invisible until the next edit surfaces the structural mismatch.
Lost updates. A mutation was accepted by the server but never reached some subscriber (dropped in fan out, lost across the backplane, filtered by a mis placed authz check). One client's version number has a hole in it; their view is permanently stale until a resync papers over it.
Double apply / duplication. The opposite of a lost update: an edit applied twice. Almost always a reconnect/resync bug where a re delivered delta wasn't idempotent, the client applied ops 48, 52, reconnected messily, and applied 50, 52 again. Text doubles, list items duplicate, a counter jumps.
Ghost / stuck presence. A user who left is still shown as present, or a user who is present never appeared. A silent disconnect (dead battery, tunnel) that no heartbeat timeout caught, or a leave event that never fanned out. Presence is approximately true by design, but "approximately" has failure modes.
Frozen or teleporting awareness. Cursors that stop moving (stuck client side throttle, or the awareness channel silently dropped) or jump discontinuously (broken interpolation, or coalescing that dropped the intermediate points that mattered).
Stuck pending edits. An optimistic edit that shows locally but is never confirmed, the ack never came, the in flight buffer never drained. The user believes their work is saved; it exists only in one tab's memory, one crash away from gone.
Permission leaks. A client keeps receiving updates for a document after its access should have been revoked, because authorization was checked only at connect or subscribe time and never re checked on the ongoing stream. A correctness bug that is also a security bug.
Fan out overload / hot rooms. A single room with too many subscribers or too high an edit rate turning one write into thousands of outbound messages, saturating a node. Slow, statistical, and it takes down neighbors sharing the process.
Split brain across nodes. Two users in the same room land on different server processes and simply cannot hear each other, because the event never crossed the pub/sub backplane. "Works with two people, breaks with three" when the third happened to route elsewhere.

The triage sequence, the first fifteen minutes.

Order matters, and it matters because of how evidence decays and how the layers stack. Do these in sequence:

1. Freeze the evidence before you touch anything. The very first move, before reloading, before "let me just refresh and see", is to capture the broken state. Dump the client document state, screenshot the debug HUD (local/confirmed version, pending count), leave the frame inspector open. This is first because it is the one step that is irreversible if skipped: reload the page and the snapshot re fetch cures the symptom and buries the cause forever. Staff engineers treat a live repro like a crime scene.

2. Establish scope: one client or many? Is the symptom visible on a single client, or do multiple clients disagree? This single bit cuts the entire problem space in half. One client wrong while others are correct becomes a client side application or render bug (stuck pending, bad rebase, frozen throttle). Multiple clients each self consistent but disagreeing becomes a convergence or fan out bug that lives on the server or in the merge. You cannot know which half you're in until you look at more than one client, which is why the multi client harness is your default posture.

3. Read the version numbers. With scope established, look at the coordinate system. Does the affected client have a gap in its version sequence (lost update) or a repeat (double apply)? Is a pending edit stuck at a version that never advances (stuck pending)? This is third because it converts a vague symptom ("it's wrong") into a precise address ("client is stuck at v47, server is at v52"), and that address is what everything after it bisects.

4. Walk the edit's path, one hop at a time. Now trace a single affected mutation along its journey: left the origin client (frame inspector) becomes accepted by the server (keyed log) becomes fanned out to the right targets (log the delivery set) becomes crossed the backplane if targets were on another node (backplane monitor) becomes arrived at the destination client (its frame inspector) becomes applied correctly (its state dump). The fault is at exactly one hop, and this walk finds which. You do it after the version numbers tell you which mutation to trace, walking every message is hopeless; walking the one with the gap is fast.

The logic of the order: preserve what decays first, then narrow scope so you're debugging the right side, then get a coordinate to aim at, then follow that coordinate through the system. Skip step 1 and you lose the bug. Skip step 2 and you debug the client when the fault is on the server. Skip step 3 and step 4 has nothing to aim at.

Localizing the fault, bisection in a distributed, ephemeral system.

You cannot set a breakpoint across five clients and three nodes. Bisection here means cutting the system, the timeline, or the population in half, not the call stack.

Bisect the topology (the hop walk). The edit's journey is a chain of hops (origin client becomes server accept becomes fan out becomes backplane becomes destination node becomes destination client becomes apply). Each hop either passed the mutation on faithfully or dropped/corrupted it. Check the middle hop first, did the event cross the backplane?, and you eliminate half the chain in one observation. This is the highest leverage cut in the domain: "the message reached the server but never crossed to node B" instantly excludes both the origin client and all the client apply logic.

Bisect the population (same node test). For any "breaks at scale / in prod" bug, force two clients onto the same server process (or run a single node locally). If the bug vanishes, it lives in the cross node path, the backplane, sharding, or sticky session routing. If it persists on one node, the backplane is innocent and the fault is in the core room/fan out logic. This one test cleaves the entire "distributed" dimension away or confirms it, and it is often the fastest possible triage for a scale symptom.

Bisect the timeline (version replay). If you retained a catch up delta log, you have the ordered history of mutations. Replay them onto a fresh base and watch which version number first produces the divergence. The document was fine at v40 and wrong at v52, binary search the replay: apply through v46, check; through v49, check. The single op that first breaks convergence is your defect, isolated from the thousands that were fine.

Bisect the channel. Realtime systems run parallel channels, document edits, presence, awareness, often independently. When something is wrong, ask which channel: is the document diverged, or only the cursors? A frozen cursor with correct text localizes instantly to the awareness path and exonerates the entire edit/merge machinery. Conflating the channels is how people debug the merge algorithm for an hour over what turns out to be a stuck throttle.

The hard bugs.

The classic nightmares of this domain, and how a staff engineer corners each.

The convergence heisenbug. Two clients occasionally end in different states after concurrent edits, but only sometimes, only under specific interleavings, and never when you slow down to watch. It is timing dependent, so observation perturbs it out of existence. Cornering it: stop trying to catch it live and make it deterministic. Pause the server (or a proxy) so you can hold client A's op and release client B's first, hand building the exact concurrent interleaving. Reproduce it standing still with the multi client harness, then capture both state dumps at the moment of divergence and diff the underlying structure, not the render. The heisenbug becomes a static diff the instant you stop chasing it in real time.

Double apply on messy reconnect. After a flaky reconnect, an edit appears twice. The killer detail is that it is reconnect path specific, the happy path is flawless, so it survives all your normal testing and only bites real users on real bad networks. Cornering it: reproduce the messy reconnect deliberately with the network simulator, not a clean offline/online toggle but a drop while an ack was in flight, so the client is unsure whether the server got its edit. That ambiguity is the whole bug. Then verify every delta application is idempotent by sequence number: applying the same op twice must be a no op. If your replay keys on anything other than a stable sequence/version identity, this bug is latent and waiting.

The permission leak that survives revocation. You revoke a user's access, but their open session keeps streaming updates because authorization was a connect time (or subscribe time) check and the live fan out never re checks. It is a nightmare because it is invisible in normal use, the revoked user sees data, nobody else sees a problem, and it is a security incident, not just a bug. Cornering it: test the mid session transition explicitly. Subscribe a client, then revoke its access from another session while the first stays connected, and confirm two things, the ongoing stream stops, and the connection is torn down. Audit where the authz filter lives: if it runs only on subscribe and not on each mutation's fan out, the leak is structural. This is the bug that connect time auth alone can never not have.

The hot room that takes down its neighbors. One document goes viral, thousands of watchers on a single room, and one write becomes thousands of outbound messages, saturating the node. The cruelty is collateral: every other room that happened to share that process degrades too, so the symptom ("random rooms are laggy") points nowhere near the actual culprit. Cornering it: watch the distribution of subscribers per room, not the average, the average drowns the outlier. The p99 or max room size is the number that fingers the hot room. The fix is architectural (dedicated handling, sharding the room, decoupling fan out), but diagnosis starts with looking at the tail instead of the mean.

The silent split brain. Add a second server and some pairs of users in the same room can't see each other, specifically the pairs that routed to different nodes. It is intermittent by routing, so it reproduces for some users and not others and looks like flakiness. Cornering it: the same node bisection above is decisive, force the two clients onto one process and watch the bug vanish, proving the backplane is the culprit, then check the backplane's subscriber count for that room (should be one per node holding a member; if it's one when two nodes are involved, a node never subscribed) and confirm publishes actually cross.

False trails.

Symptoms in this domain that reliably point people at the wrong cause:
"The socket keeps dropping, that's the bug." The socket dropping is usually normal, networks are flaky and reconnect is expected. The bug is almost never the drop; it is what happens after reconnect (resync, rebase, idempotency). Chasing socket stability when the real defect is a non idempotent replay wastes days at the transport layer for an application layer bug.
"Reload fixes it, so it's a client rendering bug." Reload fixes everything in this domain, because it re fetches a clean snapshot, that tells you nothing about the cause and, worse, it means every "fix" you test is really just the reload. A stale view from a lost server side broadcast also "fixes on reload." The reload is a symptom eraser, not a diagnostic.
"The merge algorithm is wrong." When two screens disagree, engineers reflexively suspect the OT/CRDT merge, the most intimidating code in the system. But divergence far more often comes from a lost update (fan out drop) or a double apply (bad reconnect) than from the merge math itself. Suspecting the merge first sends you deep into the hardest code over a bug that lives in a dropped message. Confirm the two clients actually received the same set of ops before you ever question how they merged them.
"Presence is broken." A user shown as online who left looks like a presence system failure, but it is usually just the liveness timeout not having fired yet, presence is designed to be approximately true, and "wrong for 30 seconds" is often within spec, not a bug. Chasing a determinism you were never promised.
"It's slow, we need more servers." Latency in a realtime system often traces to fan out amplification in one hot room, not to insufficient capacity. Adding servers without addressing the amplification can even make it worse (more backplane traffic). The mean vs tail confusion is the trap: capacity looks fine on average while one room is on fire.
"The user's network is bad, not our problem." Sometimes true, but "bad network" is also exactly the condition your reconnect/resync/offline code exists to handle correctly. If a flaky network produces lost work or duplicated edits, the network exposed a real defect in your gap closing logic. Blaming the network is how genuine resync bugs get closed as "won't fix."

When to stop debugging.

There is a moment when continuing to root cause is the wrong call, and recognizing it is a staff level skill. The trigger: users are actively losing or corrupting real work, divergence is spreading, a hot room is degrading a whole node, a permission leak is exposing data right now. When the harm is ongoing and compounding, you stop hunting the cause and stabilize, because every minute spent root causing a live incident is a minute the damage widens.

Mitigate first moves, roughly in order of reach for them:
Roll back the deploy that introduced it, if the timeline points at a recent change. The fastest path to "the bleeding stops" is usually returning to the last known good version, and it is almost always the right first move when a specific release correlates with the onset.
Shed the hot room, isolate or rate limit the one document melting a node, to protect the other rooms sharing that process. Sacrificing one room's realtime ness to save the fleet is a good trade under fire.
Kill the leaking session, force tear down the connections receiving data they shouldn't, the instant a permission leak is confirmed, before you understand why the re check failed. Containment precedes diagnosis for a security shaped bug.
Fall back to a degraded but correct mode, drop optimistic edits to server confirmed only, or replace live sync with a refresh button, trading the magic for correctness. A slower, honest experience beats a fast one that loses work.

Critically, a staff engineer stabilizes while preserving evidence, because the incident is the best repro you will ever get and healing it blindly means it returns. Before you roll back or reload: capture the state dumps, the version numbers, the relevant log window, and the delta log slice covering the incident. The delta log is especially precious, it lets you replay the exact path into the broken state after you've stabilized, so you can root cause on your own schedule instead of under fire. The discipline is: contain the harm, bank the evidence, then investigate. Stabilizing without capturing is how the same incident recurs next week with no more clues than the first time.

See also./tools.md, the instruments this playbook wields: frame inspector, multi client harness, keyed logs, version instrumentation, backplane introspection, state dumps, network simulator, fan out metrics./concepts.md, the ten rung ladder these failures map onto; every hard bug here is a violation of a property some rung was built to guarantee./lessons/L07 reconnect and resync.md, the reconnect scenario where double apply and rebase bugs live./lessons/L06 conflict resolution.md, LWW/OT/CRDT, the source of convergence heisenbugs./distributed systems/ index.md, the split brain, node boundary, and partition reasoning underneath the scaling failures./optimistic ui and undo/ index.md, the pending/confirmed and rollback machinery whose bugs surface here as stuck pending edits./multiplayer game networking/ index.md, the same shared truth drift problems in the harder realtime game setting.


Part 16. Tools.

Realtime Collaboration: Tools.
The staff engineer's instrument panel for the product layer above the socket, the handful of instruments that let you see presence, fan out, pending buffers, version gaps, and merge state, so a bug that lives across five clients and three servers stops being invisible.

Most of the pain in realtime collaboration is that the interesting state is distributed and ephemeral: it lives in five browser tabs, one or more server processes, and a pub/sub backplane, and half of it (presence, cursors, in flight edits) is gone the instant you look away. You cannot debug what you cannot see. The whole point of this page is the instruments that make the invisible legible, and the staff move of putting them in place before the incident, because an outage at 2am is not the time to start adding sequence numbers to your log lines.

This is not the transport toolbox. Packet level socket forensics, why a WebSocket handshake failed, TLS, QUIC, NAT rebinding, lives in./tcp tls quic/ index.md. Everything here assumes the bytes move; the question is whether the shared truth stays converged.

The toolbox at a glance.

Core tools, deeply.

The browser WebSocket frame inspector.

What it is. Every mainstream browser's dev tools let you select a live WebSocket connection and watch the individual messages stream past in both directions, timestamped and in order. It is the single most under used instrument in this domain, because most engineers stop at "is the socket green" and never open the message list.

How a staff engineer actually uses it. Not to confirm the socket is up, to read the conversation. You are looking for the shape of the protocol, not one frame: Did the client send the optimistic edit and then receive an acknowledgment carrying a version number? Did a join go out but no presence snapshot come back? When the cursor froze, did outbound awareness frames stop (client side throttle stuck) or did they keep going with no inbound echo (fan out dropped them)? The direction and absence of frames is the signal. A staff engineer reads the pending vs confirmed lifecycle right off the wire: edit out, ack in, or edit out and silence, and silence localizes the fault to the server before you ever open a server log.

One power move. Line up the frame inspector on two clients at once and reproduce the bug. The instant you can say "Client A's edit left the building at 10:04:03.115 and Client B never received a corresponding broadcast," you have cut the problem cleanly in half: it is a server side fan out or routing fault, not a client render bug. That single observation saves hours.

Its blind spot. It shows you one client's wire, nothing else. It cannot tell you why the server didn't broadcast, whether the subscription registry lost the entry, an authz re check silently dropped the message, or the event never crossed the pub/sub backplane to the node B was on. It sees the edge of the system, never the middle.

The multi client harness.

What it is. Two to four real, independent clients, separate browser profiles or windows, ideally with distinct identities, arranged so you can watch them all at once. Not automation; observation surface. The cheapest, most honest instrument in the domain.

How a staff engineer actually uses it. Convergence is defined as "every replica ends in the same state," so a convergence bug is definitionally invisible from a single client. You keep a two up (or four up) layout as your default working posture whenever you touch conflict resolution, presence, or fan out. You drive an edit on A and watch whether B, C, and D land identically, and critically, whether they land identically in the same final state or merely look similar. Staff engineers deliberately make the clients unequal: one on a throttled connection, one about to be disconnected, one idle, because the bugs live in the asymmetry, not the happy path where everyone is fast and online.

One power move. The interleave test: make A and B edit the same location concurrently (as close to simultaneously as your hands allow, or scripted with a paused server), then let them settle. If the two screens disagree after settling, you have reproduced a convergence defect on demand, the hardest class of bug in this guide, now standing still in front of you.

Its blind spot. It shows you outcomes, not mechanism. The harness tells you that B diverged from A; it cannot tell you whether the cause was a bad OT transform, an LWW timestamp tie, a lost delta, or a non idempotent replay. It is the alarm, not the diagnosis.

Structured server logs keyed by room, version, and clientId.

What it is. Server side log lines that always carry the coordinates that matter in this domain: which room, which authoritative version number the mutation produced, which client originated it, and which clients it fanned out to. Plain "error" logs are nearly useless here; keyed logs are the authoritative narrator.

How a staff engineer actually uses it. When two clients tell contradictory stories about "what happened," the server log is the tie breaker, it holds the one true order in which mutations were accepted. You filter to a single room and read the version numbers as a spine: 47, 48, 49. if they jump 47 becomes 49 with no 48, you have found a lost mutation. If the same version appears twice, you have found a double accept. The keyed log turns "the document is wrong" into "version 48 was accepted from client abc but never fanned out to client def," which is an address, not a mystery.

One power move. Log the fan out targets, not just the accept. The difference between "server accepted edit v48" and "server accepted v48 and pushed it to sockets A, C, but not B, who was subscribed" is the difference between a two hour hunt and a one line answer about why B is stale.

Its blind spot. The server log is authoritative side only. It cannot see what the client did with a delta it received, whether it applied it, dropped it, double applied it during a messy reconnect, or rebased its pending buffer wrong. Client side application bugs are invisible from here; that is what the frame inspector and state dump are for.

Version / sequence number instrumentation.

What it is. Not a separate tool so much as an instrument you build into the protocol: the monotonic version number on every mutation and the per client sequence numbers on in flight edits, surfaced everywhere you can see them, in frames, in logs, in a debug overlay on the client. In this domain the version number is not bookkeeping; it is the coordinate system you navigate divergence in.

How a staff engineer actually uses it. Every hard question in reconnect, resync, and convergence reduces to comparing numbers. "What did this client miss?" becomes compare its last confirmed version to the server's current. "Did this edit get double applied?" becomes look for the same sequence number applied twice. "Are these two replicas actually diverged or just momentarily behind?" becomes compare version vectors. A staff engineer insists these numbers be visible, a debug overlay showing "local v51, confirmed v49, 2 pending" turns an abstract sync bug into a glance.

One power move. Put the client's view of in an always on debug HUD behind a flag. When a user reports "my edit disappeared," the first question, did it ever get confirmed, or is it stuck pending forever, is answered before you touch a log.

Its blind spot. Numbers tell you where two states diverged, never why. A version gap says "you missed 48, 52"; it is silent on whether that was a dropped broadcast, a backplane partition, or an authz filter quietly eating the client's messages.

Pub/sub backplane introspection.

What it is. The observability surface of whatever message bus stitches your server processes together, subscriber counts per channel, published message throughput, and live monitoring facilities (Redis, for instance, exposes a MONITOR stream and channel/subscriber inspection commands; other buses expose analogous stats). Describe the capability, reach for whatever your bus actually provides.

How a staff engineer actually uses it. The backplane is the prime suspect the moment a bug is node dependent, works when both clients happen to land on the same server, breaks when they split. You verify the boundary crossing directly: was the event published to the channel at all? Does the channel have the subscriber count you'd expect (one per server process holding a member of that room)? A subscriber count of one when two nodes should be listening is a smoking gun for the classic "two users in one room on two servers can't hear each other" failure.

One power move. Before touching code, prove which side of the backplane the message died on: publish shows up in the monitor but no delivery becomes a subscribing node problem; publish never shows up becomes the originating node never forwarded it. That single split saves you from debugging the wrong process.

Its blind spot. The backplane sees channels and messages, not meaning. It cannot tell you that the message crossed fine but the receiving node then failed an authz re check, or fanned it to a stale socket set. It confirms transport across nodes, nothing about what each node did next.

State dump / snapshot diff.

What it is. A way to pull the actual document state out of a client and out of the server and compare them directly, not the rendered UI, the underlying data (the CRDT/OT document, the ordered op log, whatever your model is).

How a staff engineer actually uses it. The UI lies. Two documents can render identically and be structurally different (different tombstones, different pending ops, a hidden divergence that will surface on the next edit). When you suspect convergence trouble, you dump both states and diff them. This is the only instrument that answers "are they really the same" rather than "do they look the same," and in CRDT/OT work that distinction is everything.

One power move. Capture the state dump at the moment of the frozen bug, before you reload anything, a reload re fetches a fresh snapshot and destroys the evidence, healing the symptom while erasing the cause. The dump preserves the corrupt state for autopsy.

Its blind spot. A single dump is a photograph, not a movie. It shows the divergence exists but not the sequence of operations that produced it, you still need the ordered logs to replay the path into the broken state.

Network condition simulator.

What it is. The instruments that let you manufacture the adverse conditions this whole guide is about: the browser's offline toggle and latency/throughput throttling, and the ability to forcibly kill a socket. The tunnel, on demand.

How a staff engineer actually uses it. The headline scenario, drop for 30 seconds, rejoin converged, is untestable if you wait for real bad networks. You reproduce it deliberately: flip a client offline, make edits in the dark, flip it back, and watch resync run. You throttle one client to expose the pending buffer and interpolation behavior that only shows under latency. Reliably reproducing the failure is 90% of fixing it; this tool is what makes reconnect/offline bugs reproducible instead of anecdotal.

One power move. Test the asymmetric drop: take a client offline, then make server side edits from another client during the gap, then bring the first back. This forces the delta vs snapshot decision and the rebase your pending onto newer state path, the exact code that is hardest to get right and least exercised by naive testing.

Its blind spot. A simulated offline is clean, a deliberate, instantaneous cut. Real network death is messy: half open sockets that TCP keeps "open" for minutes, partial sends, carrier NAT timeouts. The simulator reproduces the logical gap faithfully but not the detection problem (Lesson 7's Problem 1), where the hard part is noticing the connection died at all.

Fan out / connection metrics.

What it is. The aggregate counters that turn scale from a feeling into a number: subscribers per room, outbound messages per second, connection count per node, heartbeat miss / liveness timeout rate, and the ratio between inbound edits and outbound deliveries (your fan out amplification factor).

How a staff engineer actually uses it. Scale bugs are slow and statistical, not a clean stack trace. You watch the ratios. A room whose subscriber count is an order of magnitude above the rest is a hot room forming before it takes a node down. A rising heartbeat miss rate means you are shedding connections, and every shed connection becomes a reconnect/resync storm moments later. The amplification factor (deliveries ÷ edits) tells you exactly how much a single write is costing you across the fleet.

One power move. Alert on the distribution of subscribers per room, not the average. The average hides the one document with 10,000 watchers inside a sea of two person rooms; the max, or the p99, is the number that predicts your next hot room incident.

Its blind spot. Metrics tell you a room is hot or connections are dropping; they never tell you why this room or why now. A viral share link, a bot, a retry storm from a broken client, the counter shows the shape of the pain, never its origin story.

Choosing under pressure.

Which instrument you reach for first depends on the shape of the symptom. The common situations and their opening move:
"One user's edit vanished / didn't show up for others." Open the frame inspector on the originating client first. Did the edit leave? If it never left, it is a client bug. If it left and got acked, jump to server logs keyed by version to see whether it was accepted and fanned out. This ordering, client wire, then server accept, then fan out targets, walks the edit's path and localizes the drop to one hop.
"Two screens disagree after concurrent edits." This is convergence. Reach for the multi client harness to reproduce it standing still, then the state dump diff to confirm the divergence is real (not just a render lag), then the ordered op logs to replay how they got there. Do not touch the merge code until the dump proves the states actually differ.
"Works on my machine / one server, breaks in production / at scale." Suspect the node boundary. Go straight to pub/sub backplane introspection and connection metrics: are the two clients on different nodes, did the event cross the backplane, is a room hot? The single box environment cannot reproduce a cross node bug, so stop debugging locally and look at the fleet.
"Comes back wrong / duplicated / stale after a network blip." This is reconnect/resync. Use the network condition simulator to reproduce the drop deterministically, watch the frame inspector for the reconnect handshake and the delta or snapshot response, and check version number instrumentation for the gap the client reported. The bug is almost always in what happens after the socket comes back, not in the socket.

Setup that pays rent.

The staff move is that none of the above gets installed during the incident. You instrument the system while it is calm, because the failures in this domain are ephemeral, distributed, and non reproducible after the fact, reload the page to "check" and you have destroyed the evidence. What you configure before you need it:
Version and sequence numbers on every mutation and log line, from day one. They are the coordinate system for the entire guide. Retrofitting them mid incident is impossible, the mutations you need to trace already happened, unnumbered. This is the single highest leverage thing to have in place.
A client side debug HUD behind a flag showing. When a user reports a sync problem, this answers the first three questions before you open any tool, and users can screenshot it for you.
Structured, room keyed server logs that record fan out targets, not just accepts. The difference between "accepted v48" and "accepted v48, delivered to A,C, not B" is pre decided at logging time. You cannot recover the delivery set after the fact.
A retained catch up delta log with a known, bounded horizon. Not only does this serve real reconnects, it is also your replay instrument for debugging. If you keep the last N versions, you can reconstruct the exact path into a broken state. Decide the horizon deliberately: too short and reconnects fall back to full snapshots; unbounded and it becomes its own outage.
Fan out and heartbeat metrics wired to alerts on the distribution, not the mean. The hot room and the connection shedding storm both announce themselves in the tail of the distribution minutes before they take a node down, but only if the meter is already running.
A standing multi client + network simulator harness in your dev setup. Make "two unequal clients across a simulated drop" your default posture for any change in this domain, not a special ritual you assemble when something breaks. The bugs live in the asymmetry; if your normal workflow only ever exercises one fast, online client, you will ship the asymmetric bugs and discover them in production.

See also./concepts.md for the ten rung ladder these instruments serve./debug.md for the playbook that wields them, and the reconnect and resync lesson where version numbers and the network simulator earn their keep.


Part 17. Dictionary.

Realtime Collaboration, Dictionary.

authoritative state, the version of the data that the server (or a designated leader) treats as the source of truth. When a client's local view disagrees with it, the client is expected to converge to the authoritative state, not the other way around.

awareness, the class of ephemeral, non persisted signals shared between collaborators about what they're doing right now: presence, cursor position, selection, typing status. Distinct from the actual document content, losing awareness state on disconnect is fine; losing document content is not.

broadcast, sending one message to every member of a group (a room, channel, or all connected clients) at once, as opposed to sending it to a single recipient.

catch up delta log, a server held ordered list of changes since some point in time, used to bring a reconnecting client up to date by replaying just what it missed instead of resending the whole document.

channel, a named stream of messages that clients subscribe to; often used interchangeably with "topic" or "room" depending on the framework, though some systems distinguish channel (a routing address) from room (a channel plus membership/presence semantics).

coalescing, merging several rapid updates into one before sending, so that (for example) ten mouse move events in 50ms become a single "moved to (x,y)" message instead of ten separate ones.

connect time auth, authorization/authentication checked once, at the moment a client establishes its realtime connection (e.g., validating a token during the WebSocket handshake). Cheap, but stale the instant permissions change afterward.

conflict resolution, the general problem of reconciling two or more edits that touched the same data concurrently, so all participants end up agreeing on a single result. Covers the LWW/OT/CRDT strategies below.

convergence, the property that, after all pending edits from all participants have been applied (in whatever order they arrive), every replica ends up in the same final state.

CRDT (conflict free replicated data type), a data structure designed so that concurrent edits from different replicas can be merged automatically and always converge to the same result, regardless of the order operations arrive in, without needing a central server to sequence them. Trades some memory/metadata overhead (e.g., tombstones) for that guarantee.

ephemeral state, state that only matters while a session is live and is not persisted or recoverable after, presence, cursor position, "who's typing." If the server restarts, ephemeral state is simply gone and rebuilt from scratch as clients rejoin.

fan out, delivering a single event to many subscribers. The core scaling challenge of realtime systems: one edit in a busy document may need to be pushed to hundreds of open connections.

fan out amplification, the multiplying effect where a small amount of write traffic produces a much larger amount of read/delivery traffic, because each write must be broadcast to every subscriber of that room/topic. A hot room with 10,000 watchers turns 1 edit into 10,000 outbound messages.

forced teardown, the server unilaterally closing a client's connection, typically because its authorization was revoked mid session and it can no longer be allowed to receive further updates.

heartbeat, a small periodic message (client becomes server or both directions) sent purely to prove the connection is still alive, independent of any real data being exchanged.

hot room, a room/channel with an unusually large number of subscribers or unusually high update volume, which can overload a single server process or shard if not specifically load balanced for.

idempotent replay, designing delta/catch up messages so that applying the same one twice (which can happen during reconnect/resync) produces the same result as applying it once, rather than double applying an edit.

in flight buffer, the client side holding area for edits that have been sent to the server but not yet acknowledged, needed so the client can roll them back or rebase them if the server's response says something unexpected happened.

intention preservation, the goal, in conflict resolution (especially OT), that when two edits are merged, each edit still has the effect its author intended, even though the document changed underneath it (e.g., an insert at position 5 should still land in the "same" conceptual spot even if someone else inserted text before position 5 first).

interpolation, smoothing a value (typically a live cursor or avatar position) between the last known real update and the next one, so movement appears continuous on screen even though updates only arrive periodically.

join event, the message broadcast (or the internal event fired) when a participant enters a room/channel, used to update everyone else's presence list.

last seen, a timestamp recording the last time a participant was known to be active, used to show "away" status or to detect that a participant has gone silent even before their liveness timeout fully expires.

last write wins (LWW), the simplest conflict resolution strategy: when two edits touch the same piece of data, the one with the later timestamp (or later arrival) simply overwrites the other. Simple to implement, but silently discards the losing edit, no merge, no intention preservation.

leave event, the message broadcast (or internal event fired) when a participant disconnects or explicitly exits a room/channel, used to update everyone else's presence list.

liveness timeout, the duration after which, having missed expected heartbeats, the server (or peer) decides a connection is dead and tears down its associated state (presence, room membership) even if no explicit disconnect was received.

live cursor, a visual representation of another participant's cursor or pointer position, kept up to date via a stream of position updates (typically throttled/coalesced/interpolated for smoothness).

local echo, immediately showing a user's own action in the UI the instant they perform it, without waiting for the server to confirm it, the visual counterpart of an optimistic update.

local view, the copy of the state a given client currently has rendered on screen, which may be temporarily ahead of (optimistic edits) or behind (before resync) the authoritative state.

local first, an architecture philosophy where the client treats its local copy of the data as primary, reads and writes happen locally first, instantly, and syncing with the server/other peers happens in the background, rather than the client being a thin view onto server state.

offline sync, the process of reconciling changes a client made while completely disconnected with the server's state once connectivity returns, distinct from reconnect/resync in that the gap may be long and the client kept accepting local writes the whole time.

operational transformation (OT), a conflict resolution technique where each incoming operation is mathematically transformed against operations that happened concurrently before it, so that it can still be applied correctly on top of the current state. Requires a central server to establish a canonical order of operations; historically used by Google Docs.

optimistic update, applying a user's edit to the local view immediately, before the server has confirmed it, on the assumption it will succeed, traded for a rollback/reconciliation step if it doesn't.

pending vs confirmed, the two state lifecycle of an optimistic edit: "pending" means sent but not yet acknowledged by the server; "confirmed" means the server has accepted it and it's now part of authoritative state.

per document authorization, checking a user's permission (read/write/comment) against a specific document, not just "is this user logged in", meaning every subscription and every incoming edit to that document needs its own authorization check, not just a one time login check.

permission leak, a bug class where a client keeps receiving updates for a document/room after their access to it should have been revoked, because the server only checked authorization at connect time (or subscribe time) and never re checked it.

persistent session, a client identity/state that survives across individual connection drops, so that when the underlying WebSocket reconnects, it's recognized as "the same session resuming" rather than a brand new anonymous connection.

presence, the live list of who is currently in a room/document and their status (active, idle, viewing which section), maintained via join/leave events and heartbeats/liveness timeouts.

pub/sub backplane, the messaging infrastructure (e.g., Redis pub/sub, Kafka, NATS) that lets multiple server processes fan out events to each other, so a message published by whichever server a client is connected to reaches clients connected to other servers too.

queued mutations, edits a client makes while offline or disconnected, held locally in order, waiting to be sent to the server once connectivity is restored.

rebase, replaying a client's pending local edits on top of a newer authoritative state (after that state changed from something else, e.g., another user's edit or a server correction), analogous to a git rebase.

reconnect, the act of re establishing a dropped connection; the term for the mechanical retry, as opposed to "state resync," which is what happens with the data once reconnected.

rollback, undoing an optimistic local edit because the server rejected it or reconciliation determined it shouldn't have been applied, reverting the local view to match authoritative state.

room, a logical grouping of connections/participants who share updates with each other, usually scoped to one document or one collaborative session.

selection sharing, broadcasting which range of content (text, cells, objects) another participant currently has selected/highlighted, similar to live cursors but for a range rather than a point.

sequence number, a monotonically increasing counter attached to messages/operations so that receivers can detect gaps, ordering, and duplicates, essential for both conflict resolution and idempotent replay during resync.

server reconciliation, the process by which the server's response to a client's optimistic edit (accept, reject, or transform) is merged back into that client's local view, resolving the pending edit to confirmed, rejected, or transformed.

session resume, reconnecting in a way that reattaches to the same persistent session (same identity, same pending state) rather than starting over as a fresh connection.

sharding by room, a scaling technique where different rooms/documents are assigned to different servers/processes, so no single server has to handle fan out for every room in the system.

snapshot, a full copy of a document's state at a point in time, used as a baseline that a catch up delta log can be replayed on top of, rather than replaying every change since the document was created.

soft state, state the system can reconstruct or safely lose without corrupting anything, typically synonymous with ephemeral state (presence, cursors) as opposed to durably persisted document content.

state resync, bringing a reconnected client's local view back in line with authoritative state, either via a catch up delta log (if the gap was short) or a fresh snapshot (if the gap was too long or too many changes happened).

sticky session, routing a client's requests/connection consistently to the same backend server instance (e.g., via load balancer affinity), often needed so realtime connections and their in memory state stay on one process.

subscription, a client's registered interest in updates for a particular room/document/topic, tracked so the server knows who to include in fan out.

subscription registry, the server side bookkeeping structure that tracks which clients are subscribed to which rooms/topics, consulted on every fan out to determine delivery targets.

subscription vs query, the distinction between asking for data once (a query, request/response) and asking to be kept updated about data going forward (a subscription, ongoing push), a realtime system needs both, since the initial load is usually a query and updates thereafter are a subscription.

sync boundary, the point separating "changes that happened while offline/disconnected, now needing reconciliation" from "changes that happen going forward, live", where offline sync logic hands off to normal realtime flow.

throttling, limiting how often updates are sent (e.g., "at most every 50ms") regardless of how fast the underlying events occur, to cap bandwidth/render load, as opposed to coalescing, which merges the skipped updates rather than just dropping them.

tombstone, a marker left behind for a deleted item instead of actually removing it, so that other replicas (which may not have seen the delete yet) don't accidentally resurrect it when merging, a standard mechanism CRDTs use to keep deletes conflict free.

topic, the name/key used to route pub/sub messages to the right subscribers; often the underlying primitive that rooms/channels are built on top of.

typing indicator, an ephemeral presence signal showing that a participant is currently composing input, typically debounced/timed out so it disappears if the participant stops typing without explicit notification.

unicast, sending a message to exactly one specific recipient, as opposed to broadcasting it to a whole room.

version vector, a data structure (one counter per replica/client) attached to state, used to determine causal ordering and detect concurrent vs. sequential edits across replicas, a common building block for both resync logic and CRDTs.

buy vs build, the recurring decision of whether to adopt an existing realtime platform (e.g., a managed pub/sub or CRDT sync service) versus building the presence/fan out/reconciliation stack in house; usually justified by build only when the collaboration model is unusual enough that off the shelf semantics don't fit, or when the vendor's cost/lock in outweighs the integration savings.
