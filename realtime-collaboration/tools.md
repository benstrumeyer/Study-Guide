# Realtime Collaboration: Tools

> The staff engineer's instrument panel for the product layer above the socket — the handful of instruments that let you *see* presence, fan-out, pending buffers, version gaps, and merge state, so a bug that lives across five clients and three servers stops being invisible.

Most of the pain in realtime collaboration is that the interesting state is *distributed and ephemeral*: it lives in five browser tabs, one or more server processes, and a pub/sub backplane, and half of it (presence, cursors, in-flight edits) is gone the instant you look away. You cannot debug what you cannot see. The whole point of this page is the instruments that make the invisible legible — and the staff move of putting them in place *before* the incident, because an outage at 2am is not the time to start adding sequence numbers to your log lines.

This is not the transport toolbox. Packet-level socket forensics — why a WebSocket handshake failed, TLS, QUIC, NAT rebinding — lives in [../tcp-tls-quic/_index.md](../tcp-tls-quic/_index.md). Everything here assumes the bytes move; the question is whether the *shared truth* stays converged.

---

## The toolbox at a glance

| Tool | What question it answers | When to reach for it |
|------|--------------------------|----------------------|
| **Browser WS frame inspector** (DevTools Network → the socket → Messages) | "What did *this* client actually send and receive, in order?" | First move for any single-client symptom: a missing update, a duplicated edit, a cursor that froze. |
| **Multi-client harness** (2–4 real tabs/profiles side by side) | "Do all views converge, or does one drift?" | Any convergence, presence, or fan-out bug — the failure only exists *across* clients, so you must watch several at once. |
| **Structured server logs keyed by room + version + clientId** | "What order did the server accept things in, and who missed what?" | The authoritative-side account — reconstructing the true sequence the clients are arguing about. |
| **Version / sequence-number instrumentation** | "Where exactly did two replicas diverge?" | Convergence and resync bugs — the version number *is* the coordinate system you bisect in. |
| **Pub/sub backplane introspection** (e.g. Redis `MONITOR` / subscriber counts / channel stats) | "Did the event cross the node boundary?" | Multi-server 'works on one box, breaks on two' bugs. |
| **State-dump / snapshot diff** | "Do the client's document and the server's authoritative copy actually match, byte for byte?" | The moment you *suspect* divergence but the UI looks fine — you compare the real state, not the render. |
| **Network-condition simulator** (offline toggle, latency/throttle, forced socket close) | "What happens across the drop?" | Reproducing reconnect, resync, and offline bugs on demand instead of waiting for a real tunnel. |
| **Fan-out / connection metrics** (subscribers per room, outbound msgs/sec, heartbeat miss rate) | "Is a room hot, is fan-out amplifying, are we shedding connections?" | Scale symptoms, hot rooms, and the slow-burn 'it gets laggy around 3pm' class. |

---

## Core tools, deeply

### The browser WebSocket frame inspector

**What it is.** Every mainstream browser's dev tools let you select a live WebSocket connection and watch the individual messages stream past in both directions, timestamped and in order. It is the single most under-used instrument in this domain, because most engineers stop at "is the socket green" and never open the message list.

**How a staff engineer actually uses it.** Not to confirm the socket is up — to *read the conversation*. You are looking for the shape of the protocol, not one frame: Did the client send the optimistic edit and then receive an acknowledgment carrying a version number? Did a `join` go out but no presence snapshot come back? When the cursor froze, did outbound awareness frames *stop* (client-side throttle stuck) or did they keep going with no inbound echo (fan-out dropped them)? The direction and *absence* of frames is the signal. A staff engineer reads the pending-vs-confirmed lifecycle right off the wire: edit out, ack in, or edit out and silence — and silence localizes the fault to the server before you ever open a server log.

**One power move.** Line up the frame inspector on *two* clients at once and reproduce the bug. The instant you can say "Client A's edit left the building at 10:04:03.115 and Client B never received a corresponding broadcast," you have cut the problem cleanly in half: it is a server-side fan-out or routing fault, not a client render bug. That single observation saves hours.

**Its blind spot.** It shows you *one client's* wire, nothing else. It cannot tell you *why* the server didn't broadcast — whether the subscription registry lost the entry, an authz re-check silently dropped the message, or the event never crossed the pub/sub backplane to the node B was on. It sees the edge of the system, never the middle.

### The multi-client harness

**What it is.** Two to four real, independent clients — separate browser profiles or windows, ideally with distinct identities — arranged so you can watch them all at once. Not automation; *observation surface*. The cheapest, most honest instrument in the domain.

**How a staff engineer actually uses it.** Convergence is defined as "every replica ends in the same state," so a convergence bug is *definitionally invisible* from a single client. You keep a two-up (or four-up) layout as your default working posture whenever you touch conflict resolution, presence, or fan-out. You drive an edit on A and watch whether B, C, and D land identically — and critically, whether they land identically *in the same final state* or merely *look* similar. Staff engineers deliberately make the clients *unequal*: one on a throttled connection, one about to be disconnected, one idle — because the bugs live in the asymmetry, not the happy path where everyone is fast and online.

**One power move.** The interleave test: make A and B edit the *same* location *concurrently* (as close to simultaneously as your hands allow, or scripted with a paused server), then let them settle. If the two screens disagree after settling, you have reproduced a convergence defect on demand — the hardest class of bug in this guide, now standing still in front of you.

**Its blind spot.** It shows you outcomes, not mechanism. The harness tells you *that* B diverged from A; it cannot tell you whether the cause was a bad OT transform, an LWW timestamp tie, a lost delta, or a non-idempotent replay. It is the alarm, not the diagnosis.

### Structured server logs keyed by room, version, and clientId

**What it is.** Server-side log lines that always carry the coordinates that matter in this domain: which room, which authoritative version number the mutation produced, which client originated it, and which clients it fanned out to. Plain "error" logs are nearly useless here; *keyed* logs are the authoritative narrator.

**How a staff engineer actually uses it.** When two clients tell contradictory stories about "what happened," the server log is the tie-breaker — it holds the one true order in which mutations were accepted. You filter to a single room and read the version numbers as a spine: 47, 48, 49… if they jump 47 → 49 with no 48, you have found a lost mutation. If the same version appears twice, you have found a double-accept. The keyed log turns "the document is wrong" into "version 48 was accepted from client abc but never fanned out to client def," which is an address, not a mystery.

**One power move.** Log the fan-out *targets*, not just the accept. The difference between "server accepted edit v48" and "server accepted v48 and pushed it to sockets [A, C] — but not B, who was subscribed" is the difference between a two-hour hunt and a one-line answer about why B is stale.

**Its blind spot.** The server log is authoritative-side only. It cannot see what the client *did* with a delta it received — whether it applied it, dropped it, double-applied it during a messy reconnect, or rebased its pending buffer wrong. Client-side application bugs are invisible from here; that is what the frame inspector and state-dump are for.

### Version / sequence-number instrumentation

**What it is.** Not a separate tool so much as an *instrument you build into the protocol*: the monotonic version number on every mutation and the per-client sequence numbers on in-flight edits, surfaced everywhere you can see them — in frames, in logs, in a debug overlay on the client. In this domain the version number is not bookkeeping; it is the *coordinate system* you navigate divergence in.

**How a staff engineer actually uses it.** Every hard question in reconnect, resync, and convergence reduces to comparing numbers. "What did this client miss?" → compare its last-confirmed version to the server's current. "Did this edit get double-applied?" → look for the same sequence number applied twice. "Are these two replicas actually diverged or just momentarily behind?" → compare version vectors. A staff engineer insists these numbers be *visible* — a debug overlay showing "local v51, confirmed v49, 2 pending" turns an abstract sync bug into a glance.

**One power move.** Put the client's view of `(lastConfirmedVersion, pendingCount, serverVersion)` in an always-on debug HUD behind a flag. When a user reports "my edit disappeared," the first question — did it ever get confirmed, or is it stuck pending forever — is answered before you touch a log.

**Its blind spot.** Numbers tell you *where* two states diverged, never *why*. A version gap says "you missed 48–52"; it is silent on whether that was a dropped broadcast, a backplane partition, or an authz filter quietly eating the client's messages.

### Pub/sub backplane introspection

**What it is.** The observability surface of whatever message bus stitches your server processes together — subscriber counts per channel, published-message throughput, and live monitoring facilities (Redis, for instance, exposes a `MONITOR` stream and channel/subscriber inspection commands; other buses expose analogous stats). Describe the capability, reach for whatever your bus actually provides.

**How a staff engineer actually uses it.** The backplane is the prime suspect the moment a bug is *node-dependent* — works when both clients happen to land on the same server, breaks when they split. You verify the boundary crossing directly: was the event published to the channel at all? Does the channel have the subscriber count you'd expect (one per server process holding a member of that room)? A subscriber count of one when two nodes should be listening is a smoking gun for the classic "two users in one room on two servers can't hear each other" failure.

**One power move.** Before touching code, prove which side of the backplane the message died on: publish shows up in the monitor but no delivery → a subscribing-node problem; publish never shows up → the originating node never forwarded it. That single split saves you from debugging the wrong process.

**Its blind spot.** The backplane sees channels and messages, not *meaning*. It cannot tell you that the message crossed fine but the receiving node then failed an authz re-check, or fanned it to a stale socket set. It confirms transport across nodes, nothing about what each node did next.

### State-dump / snapshot diff

**What it is.** A way to pull the *actual* document state out of a client and out of the server and compare them directly — not the rendered UI, the underlying data (the CRDT/OT document, the ordered op log, whatever your model is).

**How a staff engineer actually uses it.** The UI lies. Two documents can render identically and be structurally different (different tombstones, different pending ops, a hidden divergence that will surface on the next edit). When you suspect convergence trouble, you dump both states and diff them. This is the only instrument that answers "are they *really* the same" rather than "do they *look* the same," and in CRDT/OT work that distinction is everything.

**One power move.** Capture the state-dump at the *moment of the frozen bug*, before you reload anything — a reload re-fetches a fresh snapshot and *destroys the evidence*, healing the symptom while erasing the cause. The dump preserves the corrupt state for autopsy.

**Its blind spot.** A single dump is a photograph, not a movie. It shows the divergence exists but not the sequence of operations that produced it — you still need the ordered logs to replay the path into the broken state.

### Network-condition simulator

**What it is.** The instruments that let you *manufacture* the adverse conditions this whole guide is about: the browser's offline toggle and latency/throughput throttling, and the ability to forcibly kill a socket. The tunnel, on demand.

**How a staff engineer actually uses it.** The headline scenario — drop for 30 seconds, rejoin converged — is untestable if you wait for real bad networks. You reproduce it deliberately: flip a client offline, make edits in the dark, flip it back, and watch resync run. You throttle one client to expose the pending-buffer and interpolation behavior that only shows under latency. Reliably reproducing the failure is 90% of fixing it; this tool is what makes reconnect/offline bugs reproducible instead of anecdotal.

**One power move.** Test the *asymmetric* drop: take a client offline, then make *server-side* edits from another client during the gap, then bring the first back. This forces the delta-vs-snapshot decision and the rebase-your-pending-onto-newer-state path — the exact code that is hardest to get right and least exercised by naive testing.

**Its blind spot.** A simulated offline is clean — a deliberate, instantaneous cut. Real network death is messy: half-open sockets that TCP keeps "open" for minutes, partial sends, carrier NAT timeouts. The simulator reproduces the *logical* gap faithfully but not the *detection* problem (Lesson 7's Problem 1), where the hard part is noticing the connection died at all.

### Fan-out / connection metrics

**What it is.** The aggregate counters that turn scale from a feeling into a number: subscribers per room, outbound messages per second, connection count per node, heartbeat-miss / liveness-timeout rate, and the ratio between inbound edits and outbound deliveries (your fan-out amplification factor).

**How a staff engineer actually uses it.** Scale bugs are slow and statistical, not a clean stack trace. You watch the ratios. A room whose subscriber count is an order of magnitude above the rest is a hot room forming before it takes a node down. A rising heartbeat-miss rate means you are shedding connections — and every shed connection becomes a reconnect/resync storm moments later. The amplification factor (deliveries ÷ edits) tells you exactly how much a single write is costing you across the fleet.

**One power move.** Alert on the *distribution* of subscribers-per-room, not the average. The average hides the one document with 10,000 watchers inside a sea of two-person rooms; the max, or the p99, is the number that predicts your next hot-room incident.

**Its blind spot.** Metrics tell you a room is hot or connections are dropping; they never tell you *why this room* or *why now*. A viral share link, a bot, a retry storm from a broken client — the counter shows the shape of the pain, never its origin story.

---

## Choosing under pressure

Which instrument you reach for *first* depends on the shape of the symptom. The common situations and their opening move:

- **"One user's edit vanished / didn't show up for others."** Open the **frame inspector** on the originating client first. Did the edit leave? If it never left, it is a client bug. If it left and got acked, jump to **server logs keyed by version** to see whether it was accepted and fanned out. This ordering — client wire, then server accept, then fan-out targets — walks the edit's path and localizes the drop to one hop.

- **"Two screens disagree after concurrent edits."** This is convergence. Reach for the **multi-client harness** to reproduce it standing still, then the **state-dump diff** to confirm the divergence is real (not just a render lag), then the **ordered op logs** to replay how they got there. Do not touch the merge code until the dump proves the states actually differ.

- **"Works on my machine / one server, breaks in production / at scale."** Suspect the node boundary. Go straight to **pub/sub backplane introspection** and **connection metrics**: are the two clients on different nodes, did the event cross the backplane, is a room hot? The single-box environment cannot reproduce a cross-node bug, so stop debugging locally and look at the fleet.

- **"Comes back wrong / duplicated / stale after a network blip."** This is reconnect/resync. Use the **network-condition simulator** to reproduce the drop deterministically, watch the **frame inspector** for the reconnect handshake and the delta-or-snapshot response, and check **version-number instrumentation** for the gap the client reported. The bug is almost always in what happens *after* the socket comes back, not in the socket.

---

## Setup that pays rent

The staff move is that none of the above gets installed *during* the incident. You instrument the system while it is calm, because the failures in this domain are ephemeral, distributed, and non-reproducible after the fact — reload the page to "check" and you have destroyed the evidence. What you configure before you need it:

- **Version and sequence numbers on every mutation and log line, from day one.** They are the coordinate system for the entire guide. Retrofitting them mid-incident is impossible — the mutations you need to trace already happened, unnumbered. This is the single highest-leverage thing to have in place.

- **A client-side debug HUD behind a flag** showing `(localVersion, confirmedVersion, pendingCount, connectionState)`. When a user reports a sync problem, this answers the first three questions before you open any tool — and users can screenshot it for you.

- **Structured, room-keyed server logs that record fan-out targets, not just accepts.** The difference between "accepted v48" and "accepted v48, delivered to [A,C], not B" is pre-decided at logging time. You cannot recover the delivery set after the fact.

- **A retained catch-up delta log with a known, bounded horizon.** Not only does this serve real reconnects — it is also your *replay instrument* for debugging. If you keep the last N versions, you can reconstruct the exact path into a broken state. Decide the horizon deliberately: too short and reconnects fall back to full snapshots; unbounded and it becomes its own outage.

- **Fan-out and heartbeat metrics wired to alerts on the distribution, not the mean.** The hot room and the connection-shedding storm both announce themselves in the tail of the distribution minutes before they take a node down — but only if the meter is already running.

- **A standing multi-client + network-simulator harness in your dev setup.** Make "two unequal clients across a simulated drop" your *default* posture for any change in this domain, not a special ritual you assemble when something breaks. The bugs live in the asymmetry; if your normal workflow only ever exercises one fast, online client, you will ship the asymmetric bugs and discover them in production.

---

See also: [./concepts.md](./concepts.md) for the ten-rung ladder these instruments serve, [./debug.md](./debug.md) for the playbook that wields them, and the [reconnect and resync lesson](./lessons/L07-reconnect-and-resync.md) where version numbers and the network simulator earn their keep.
