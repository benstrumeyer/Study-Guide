---
title: "WebSockets — Debugging at Staff Level"
tags: [websockets, networking, real-time, study-guide, debugging]
---

# WebSockets: Debugging at Staff Level

> How a persistent, stateful, full-duplex connection breaks — and the ordered, evidence-preserving moves that corner each failure before it takes the fleet down.

Debugging WebSockets is unlike debugging HTTP because the thing you're debugging *persists*. There is no fresh request to re-run, no clean status code, no stateless retry that reproduces the bug. The connection you need to understand died three minutes ago, and it took its state with it. Worse, the two peers can hold contradictory beliefs — client thinks it's connected, server thinks so too, and the network between them severed the link without telling either. This playbook is about turning that fog into an ordered investigation.

## How this layer fails

The characteristic failure modes cluster into a handful of families. Naming them is half the battle, because each has a different first move.

- **Handshake never completes.** The client never reaches `OPEN`. The `101 Switching Protocols` upgrade was refused or mangled somewhere in the path — a proxy that didn't forward `Upgrade` and `Connection` and treated the request as ordinary HTTP (you get a `200` or `400` instead of `101`), a mixed-content block on `ws://` from an `https://` page, a TLS validation failure, or an origin/auth rejection. Nothing flows because nothing was ever born.
- **Silent death (the half-open connection).** The socket looks open on both ends but is actually severed. A NAT device, firewall, or intermediary dropped the underlying TCP state without a close handshake, so neither peer got a close frame. This is the signature of `1006` (abnormal closure — no close frame was exchanged) and it is the most confusing failure in the domain because *everything looks fine* until you try to send.
- **Idle-timeout culling.** Connections drop after a suspiciously regular interval — 60, 120, 300 seconds. A load balancer, API gateway, or reverse proxy in the path has an idle-connection timeout, and any connection that doesn't send traffic within that window gets reset regardless of TCP state. The regularity of the interval is the fingerprint.
- **Backpressure / slow-consumer blowup.** Memory climbs without bound. The server writes to clients faster than their networks can drain, OS and application send buffers fill, and unconditional `send()` calls pile data up until the process dies (the mechanism in [backpressure](./lessons/L07-backpressure-flow-control.md)). This is invisible with fast test clients and vicious with real mobile ones.
- **Reconnect storms / thundering herd.** A node restarts or a network blip drops thousands of connections at once; they all reconnect *simultaneously* because the client backoff lacks jitter, and the synchronized retry wave overwhelms the surviving nodes, dropping more connections, feeding the storm.
- **Fan-out routing failures.** In a horizontally scaled system, a message for a user on node A never reaches that user because their socket actually lives on node B and the pub/sub backplane routing is broken, stale, or racing a reconnection (see [scaling & fan-out](./lessons/L09-scaling-fanout-reconnection.md)).
- **Resync gaps.** A client reconnects but silently misses messages sent during the disconnect window — the sequence-number replay, snapshot-plus-delta, or cursor mechanism has an off-by-one or a race, and the user sees stale or missing state with no error anywhere.
- **Compression pathologies.** `permessage-deflate` turns a CPU or memory problem you didn't know you had into an outage — context-takeover state bloating memory per connection, decompression bombs, or CPU saturation on a payload mix that doesn't compress well.

## The triage sequence

The first fifteen minutes have a fixed order, and the order is not arbitrary — each step narrows the space so the next one is cheap.

**First: read the close-code distribution.** Before anything else, look at how connections are *ending*. The close code is the single richest signal this domain offers, and it partitions the whole problem space in one glance. A spike in `1006` means connections are being severed *underneath* the protocol — no close frame was ever exchanged — which points immediately at the network path: an intermediary timeout, a drain failure, a NAT drop. A spike in `1001` (going away) points at server restarts or deploys. `1008`/`1009` mean you're tripping your own policy or size caps. `1011` means the server threw. `1000` means clean, intentional closure — if you're seeing a problem and the codes are all `1000`, the connections aren't the issue; look at application logic. You read this first because it tells you *which of the failure families above you're in* before you've spent any effort.

**Second: establish scope.** Open the fleet metrics and ask: is this one client, one node, or everyone? The connection count, churn rate, and reconnect rate curves answer it. Fleet-wide-and-sudden points at the shared path — a load balancer, a backplane, a deploy. One node points at that host. One client points at that client's network or code. This step is second because it decides *where you'll point every subsequent tool* — there is no sense capturing packets on a host that isn't involved.

**Third: correlate with change.** Line up the onset against your deploy and infra-change timeline. WebSocket failures correlate with change far more often than with organic load, because the fragile parts — proxy upgrade forwarding, idle timeouts, drain configuration, heartbeat intervals — are all *configuration* that a deploy or an LB change can silently break. If the onset snaps to a deploy boundary, you may already have your answer, and you should be weighing rollback before root-cause (see the last section).

Only after those three — which cost minutes and no code — do you descend into per-connection instruments.

## Localizing the fault

The whole game is cutting the search space in half. WebSockets give you several clean bisections:

- **Handshake vs. established.** Does `101` complete? Run `curl -v` against the URL. If the upgrade never succeeds, the entire post-handshake world — framing, heartbeats, backpressure — is irrelevant; you're debugging the birth. If `101` succeeds and the connection dies later, you've eliminated the handshake entirely.
- **Path bisection: bypass the front door.** Connect a CLI client (`websocat`) directly to an internal app node, skipping the public load balancer and layer-7 proxy. Works direct but fails through the front door → the fault is in the intermediary (upgrade stripping, idle timeout, drain). Fails both ways → the app itself. This one comparison collapses "is it the network or the server?" instantly.
- **Client vs. server: the known-good control.** Point that same CLI client at the exact endpoint your browser uses. CLI succeeds where the browser fails → the bug is in your client-side code (reconnection, framing, auth handling) or in a browser-only gate like the origin check or a mixed-content block. Both fail → the server is in scope. Remember the CLI carries no cookies and no `Origin`, which is precisely why it clears those layers.
- **Single-node pinning.** In a scaled system, pin a test client to one node (via the sticky-session mechanism or by addressing it directly) and reproduce there. A bug that vanishes when pinned but appears across the fleet is a *fan-out or routing* bug, not a per-connection one — it only exists in the space *between* nodes.
- **Time bisection on close codes.** Graph the close-code mix over time and find the inflection point. The moment `1000`s turn into `1006`s is the moment something in the path changed; align it with your change log.

## The hard bugs

A few failures earn nightmare status because they hide, lie, or cascade. Here's how a staff engineer corners each.

**The half-open heisenbug.** Works perfectly on your LAN, dies mysteriously behind NAT after a period of idle. The connection is severed by an intermediary that never sends a close frame, so both peers keep believing they're connected until the next write hangs. You corner it by *proving* it rather than inferring: capture on both ends simultaneously and show one side sending frames that produce no ACKs. Then you fix the class, not the instance — an application-layer heartbeat (ping/pong from [heartbeats & close](./lessons/L05-heartbeats-close-compression.md)) that detects the dead peer within N missed pongs and forces a real close, tuned below every idle timeout in the path. TCP keepalive won't save you; it operates far too slowly.

**`1006` everywhere with silent server logs.** Connections drop en masse, the client sees abnormal closure, and the server logs *nothing* — because the server never got a close frame; an intermediary killed the socket and the app only learns when its next write fails. The classic root cause is a proxy or gateway idle timeout set *below* your heartbeat interval, so idle connections die on schedule. You corner it by matching the drop interval to the timeouts you enumerated (you did enumerate them — see [tools, setup section](./tools.md)) and closing the gap: heartbeat faster than the tightest timeout.

**The reconnect-storm cascade.** A single node dies, its clients reconnect in a synchronized wave because their backoff has no jitter, the wave overwhelms the surviving nodes, *their* connections drop, and now you have a self-feeding meltdown that outlives the original trigger. This is the bug where root-causing is the wrong instinct — you stabilize first (below). You corner the *cause* afterward: the client reconnection must use exponential backoff *with random jitter* (`base * 2^attempt + random`), which is non-negotiable at scale precisely because it de-synchronizes the herd.

**The prod-only slow-consumer leak.** Memory grows steadily in production and never reproduces in load tests. The reason is brutal and specific: your load generators are fast clients on fast localhost links that drain instantly, so send buffers never back up — while real users on congested mobile networks drain slowly, filling buffers the test never exercised. You corner it by reproducing the *condition*, not the traffic: deliberately throttle a test client's read rate, watch send-queue depth climb in `ss`, and confirm memory tracks it. The fix is a backpressure policy — pause on high watermark, coalesce, or shed the slow client and let it resync.

**The cross-node fan-out race.** A user reports a "lost message." It reproduces one time in a thousand. What happened: the user reconnected and landed on a *different* node mid-publish, so the message fanned out to their old node's now-dead socket and the new node's subscription wasn't wired up yet. This is a genuine distributed-systems race, and you corner it not with a debugger but with *sequence numbers*: give every message an ordinal, have the client detect the gap on reconnect, and have the server replay from the last acknowledged offset. The race still happens; the sequence gap makes it *detectable and recoverable* instead of a silent phantom.

**The token-TTL synchronized drop.** At a clock-aligned moment, a large fraction of connections drop simultaneously. The cause is credential expiry: long-lived connections whose tokens all minted around the same time hit their TTL boundary together and get force-closed en masse (see [auth, proxies & timeouts](./lessons/L08-auth-proxies-timeouts.md)). You corner it by correlating the drop time with token issuance plus TTL — the alignment is the proof — and fix it with in-band re-authentication: a message type that refreshes the credential without dropping the socket, so expiry never severs a live connection.

## False trails

Some symptoms in this domain reliably point people at the wrong cause. Knowing them saves hours.

- **"The server is dropping connections."** Usually it isn't — an intermediary is, and the server never even sees a close frame. The `1006`-with-silent-server-logs pattern is the tell. Chasing the server code here is wasted effort; the fault is in the path.
- **"It's a memory leak."** Steady memory growth under fan-out is frequently *not* a leak but legitimate per-connection buffering backing up under slow consumers, or `permessage-deflate` context-takeover state. A heap snapshot that shows buffers, not orphaned objects, redirects you from hunting a leak to fixing backpressure.
- **"The load test passed, so we're fine."** The most expensive false trail in the domain. Fast localhost clients hide every backpressure and slow-consumer failure. A green load test is *not* evidence of production safety unless it deliberately models slow readers.
- **"It works in `websocat`/`curl` but not the browser — the socket is broken."** Almost never the socket. The CLI carries no cookies and no `Origin` header, so it sails past exactly the CSWSH origin-allowlist and cookie-auth gates that block the browser — and browsers block mixed-content `ws://` that a CLI ignores. The delta *is* the diagnosis: look at origin, cookies, and mixed content, not framing.
- **"CPU is high because message volume is high."** Frequently it's `permessage-deflate` compression cost, not raw throughput. Check whether compression was negotiated before you scale out compute; disabling it on a poorly-compressing payload mix can erase the problem.
- **"Reconnects are spiking, the clients are buggy."** The spike is often a *symptom* of a server-side instability (a flapping node, a drain misfire) that's dropping connections, not a client defect. Rising reconnect rate points at stability; chase the drops, not the retries.

## When to stop debugging

There is a moment — and a staff engineer recognizes it — when continuing to root-cause is negligent, because the system is actively degrading users and stabilization must come first. The judgment is: *if the failure is spreading or a storm is self-feeding, mitigate before you understand.*

**Rollback-first when onset snaps to a change.** If the close-code inflection aligns with a deploy or an infra change, roll back before diagnosing. WebSocket failures are disproportionately configuration failures — a proxy that stopped forwarding `Upgrade`, a drain grace period that got dropped, a heartbeat interval that changed — and configuration rolls back cleanly. You can root-cause the reverted change at leisure once users are safe.

**Mitigate-first in a reconnect storm.** A self-feeding herd will not wait for you to find the trigger. Stabilize it: shed load, stagger reconnections, raise backoff and inject jitter (server-hinted if your client honors it), and let the surviving nodes recover before you go hunting for the node that died first. Root-causing a storm while it rages just adds you to the casualty list.

**Preserve evidence while you stabilize — because restarting destroys it.** This is the part that separates a clean incident from a repeat one. Before you restart the leaking process, take the heap snapshot; the restart erases the one artifact that proves whether it was a leak or a buffer backup. Before connections churn away, snapshot the close-code distribution and the per-connection buffer depths. Grab a targeted packet capture of one identified failing connection *while it's still failing*. The stateful nature of this layer means the evidence lives only as long as the connection does — mitigate in a way that photographs the crime scene on the way out, or you'll be back here next week with the same fog.

## See also
- [Tools: the instrument panel](./tools.md) — the instruments this playbook reaches for
- [Concepts ladder](./concepts.md) — the underlying model, rung by rung
- [Backend performance](../backend-performance/_index.md) — tail latency, buffers, and profiling under load
- [Event-driven architecture](../event-driven-architecture/_index.md) — the backplane and fan-out patterns behind scaled WebSockets
- [Queueing theory & capacity planning](../queueing-theory-capacity-planning/_index.md) — buffer sizing and the math of storms
