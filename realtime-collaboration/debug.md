# Realtime Collaboration: Debugging at Staff Level

> How the product layer above the socket actually breaks — the failure taxonomy, the first-fifteen-minutes triage order, how to bisect a bug that lives across five clients and three servers, the classic nightmares (convergence heisenbugs, double-apply on reconnect, permission leaks, hot rooms), the false trails that send people chasing the wrong hop, and when a staff engineer stops root-causing and stabilizes instead.

Debugging here is unlike debugging a request/response service, and the difference is the whole game. A normal bug is *reproducible and local*: one request, one stack trace, one machine. A realtime-collaboration bug is *emergent and distributed*: it only exists because several views of one shared truth drifted apart, so it lives in the gaps *between* processes — five browser tabs, one or more server nodes, and a pub/sub backplane — and much of the evidence (presence, cursors, in-flight edits) evaporates the instant you disturb it. The instinct that serves you everywhere else — "reload and see" — is actively harmful here, because a reload re-fetches a fresh snapshot and *heals the symptom while destroying the cause*.

This page is about diagnosing that class of failure. It assumes the transport works — if the socket itself won't open or dies at the TLS layer, that is [../tcp-tls-quic/_index.md](../tcp-tls-quic/_index.md), not this. Everything here is about the shared truth going wrong while the bytes flow fine.

---

## How this layer fails

The characteristic failure modes of this domain, each a direct consequence of many views of one truth drifting apart:

- **Divergence (broken convergence).** Two clients edited concurrently and ended in *different* final states. The cardinal sin — the one property the whole conflict-resolution rung exists to guarantee — quietly violated. Often invisible until the next edit surfaces the structural mismatch.

- **Lost updates.** A mutation was accepted by the server but never reached some subscriber (dropped in fan-out, lost across the backplane, filtered by a mis-placed authz check). One client's version number has a hole in it; their view is permanently stale until a resync papers over it.

- **Double-apply / duplication.** The *opposite* of a lost update: an edit applied twice. Almost always a reconnect/resync bug where a re-delivered delta wasn't idempotent — the client applied ops 48–52, reconnected messily, and applied 50–52 again. Text doubles, list items duplicate, a counter jumps.

- **Ghost / stuck presence.** A user who left is still shown as present, or a user who is present never appeared. A silent disconnect (dead battery, tunnel) that no heartbeat timeout caught, or a `leave` event that never fanned out. Presence is *approximately true by design* — but "approximately" has failure modes.

- **Frozen or teleporting awareness.** Cursors that stop moving (stuck client-side throttle, or the awareness channel silently dropped) or jump discontinuously (broken interpolation, or coalescing that dropped the intermediate points that mattered).

- **Stuck-pending edits.** An optimistic edit that shows locally but is *never confirmed* — the ack never came, the in-flight buffer never drained. The user believes their work is saved; it exists only in one tab's memory, one crash away from gone.

- **Permission leaks.** A client keeps receiving updates for a document after its access should have been revoked, because authorization was checked only at connect or subscribe time and never re-checked on the ongoing stream. A correctness bug that is also a *security* bug.

- **Fan-out overload / hot rooms.** A single room with too many subscribers or too high an edit rate turning one write into thousands of outbound messages, saturating a node. Slow, statistical, and it takes down neighbors sharing the process.

- **Split-brain across nodes.** Two users in the same room land on different server processes and simply cannot hear each other, because the event never crossed the pub/sub backplane. "Works with two people, breaks with three" when the third happened to route elsewhere.

---

## The triage sequence — the first fifteen minutes

Order matters, and it matters *because* of how evidence decays and how the layers stack. Do these in sequence:

**1. Freeze the evidence before you touch anything.** The very first move — before reloading, before "let me just refresh and see" — is to *capture the broken state*. Dump the client document state, screenshot the debug HUD (local/confirmed version, pending count), leave the frame inspector open. This is first because it is the one step that is *irreversible if skipped*: reload the page and the snapshot re-fetch cures the symptom and buries the cause forever. Staff engineers treat a live repro like a crime scene.

**2. Establish scope: one client or many?** Is the symptom visible on a single client, or do multiple clients disagree? This single bit cuts the entire problem space in half. One client wrong while others are correct → a *client-side* application or render bug (stuck pending, bad rebase, frozen throttle). Multiple clients each self-consistent but *disagreeing* → a *convergence or fan-out* bug that lives on the server or in the merge. You cannot know which half you're in until you look at more than one client, which is why the multi-client harness is your default posture.

**3. Read the version numbers.** With scope established, look at the coordinate system. Does the affected client have a *gap* in its version sequence (lost update) or a *repeat* (double-apply)? Is a pending edit stuck at a version that never advances (stuck-pending)? This is third because it converts a vague symptom ("it's wrong") into a precise address ("client is stuck at v47, server is at v52") — and that address is what everything after it bisects.

**4. Walk the edit's path, one hop at a time.** Now trace a single affected mutation along its journey: left the origin client (frame inspector) → accepted by the server (keyed log) → fanned out to the right targets (log the delivery set) → crossed the backplane if targets were on another node (backplane monitor) → arrived at the destination client (its frame inspector) → applied correctly (its state dump). The fault is at exactly one hop, and this walk finds which. You do it *after* the version numbers tell you *which* mutation to trace — walking every message is hopeless; walking the one with the gap is fast.

The logic of the order: preserve what decays first, then narrow scope so you're debugging the right *side*, then get a coordinate to aim at, then follow that coordinate through the system. Skip step 1 and you lose the bug. Skip step 2 and you debug the client when the fault is on the server. Skip step 3 and step 4 has nothing to aim at.

---

## Localizing the fault — bisection in a distributed, ephemeral system

You cannot set a breakpoint across five clients and three nodes. Bisection here means cutting the *system*, the *timeline*, or the *population* in half — not the call stack.

**Bisect the topology (the hop walk).** The edit's journey is a chain of hops (origin client → server accept → fan-out → backplane → destination node → destination client → apply). Each hop either passed the mutation on faithfully or dropped/corrupted it. Check the *middle* hop first — did the event cross the backplane? — and you eliminate half the chain in one observation. This is the highest-leverage cut in the domain: "the message reached the server but never crossed to node B" instantly excludes both the origin client and all the client-apply logic.

**Bisect the population (same-node test).** For any "breaks at scale / in prod" bug, force two clients onto the *same* server process (or run a single node locally). If the bug *vanishes*, it lives in the cross-node path — the backplane, sharding, or sticky-session routing. If it *persists* on one node, the backplane is innocent and the fault is in the core room/fan-out logic. This one test cleaves the entire "distributed" dimension away or confirms it, and it is often the fastest possible triage for a scale symptom.

**Bisect the timeline (version replay).** If you retained a catch-up delta log, you have the ordered history of mutations. Replay them onto a fresh base and watch *which version number* first produces the divergence. The document was fine at v40 and wrong at v52 — binary-search the replay: apply through v46, check; through v49, check. The single op that first breaks convergence is your defect, isolated from the thousands that were fine.

**Bisect the channel.** Realtime systems run *parallel* channels — document edits, presence, awareness — often independently. When something is wrong, ask which channel: is the *document* diverged, or only the *cursors*? A frozen cursor with correct text localizes instantly to the awareness path and exonerates the entire edit/merge machinery. Conflating the channels is how people debug the merge algorithm for an hour over what turns out to be a stuck throttle.

---

## The hard bugs

The classic nightmares of this domain, and how a staff engineer corners each.

**The convergence heisenbug.** Two clients occasionally end in different states after concurrent edits — but only sometimes, only under specific interleavings, and *never* when you slow down to watch. It is timing-dependent, so observation perturbs it out of existence. Cornering it: stop trying to catch it live and make it *deterministic*. Pause the server (or a proxy) so you can hold client A's op and release client B's first, hand-building the exact concurrent interleaving. Reproduce it standing still with the multi-client harness, then capture *both* state dumps at the moment of divergence and diff the underlying structure — not the render. The heisenbug becomes a static diff the instant you stop chasing it in real time.

**Double-apply on messy reconnect.** After a flaky reconnect, an edit appears twice. The killer detail is that it is *reconnect-path-specific* — the happy path is flawless, so it survives all your normal testing and only bites real users on real bad networks. Cornering it: reproduce the *messy* reconnect deliberately with the network simulator — not a clean offline/online toggle but a drop *while an ack was in flight*, so the client is unsure whether the server got its edit. That ambiguity is the whole bug. Then verify every delta application is idempotent by sequence number: applying the same op twice must be a no-op. If your replay keys on anything other than a stable sequence/version identity, this bug is latent and waiting.

**The permission leak that survives revocation.** You revoke a user's access, but their open session keeps streaming updates because authorization was a connect-time (or subscribe-time) check and the live fan-out never re-checks. It is a nightmare because it is *invisible in normal use* — the revoked user sees data, nobody else sees a problem — and it is a security incident, not just a bug. Cornering it: test the *mid-session* transition explicitly. Subscribe a client, then revoke its access from another session *while the first stays connected*, and confirm two things — the ongoing stream stops, and the connection is torn down. Audit where the authz filter lives: if it runs only on subscribe and not on each mutation's fan-out, the leak is structural. This is the bug that connect-time auth alone can never not have.

**The hot room that takes down its neighbors.** One document goes viral — thousands of watchers on a single room — and one write becomes thousands of outbound messages, saturating the node. The cruelty is *collateral*: every *other* room that happened to share that process degrades too, so the symptom ("random rooms are laggy") points nowhere near the actual culprit. Cornering it: watch the *distribution* of subscribers-per-room, not the average — the average drowns the outlier. The p99 or max room size is the number that fingers the hot room. The fix is architectural (dedicated handling, sharding the room, decoupling fan-out), but diagnosis starts with looking at the tail instead of the mean.

**The silent split-brain.** Add a second server and some pairs of users in the same room can't see each other — specifically the pairs that routed to different nodes. It is intermittent by *routing*, so it reproduces for some users and not others and looks like flakiness. Cornering it: the same-node bisection above is decisive — force the two clients onto one process and watch the bug vanish, proving the backplane is the culprit, then check the backplane's subscriber count for that room (should be one per node holding a member; if it's one when two nodes are involved, a node never subscribed) and confirm publishes actually cross.

---

## False trails

Symptoms in this domain that reliably point people at the *wrong* cause:

- **"The socket keeps dropping, that's the bug."** The socket dropping is usually *normal* — networks are flaky and reconnect is expected. The bug is almost never the drop; it is what happens *after* reconnect (resync, rebase, idempotency). Chasing socket stability when the real defect is a non-idempotent replay wastes days at the transport layer for an application-layer bug.

- **"Reload fixes it, so it's a client rendering bug."** Reload fixes *everything* in this domain, because it re-fetches a clean snapshot — that tells you nothing about the cause and, worse, it means every "fix" you test is really just the reload. A stale view from a *lost server-side broadcast* also "fixes on reload." The reload is a symptom-eraser, not a diagnostic.

- **"The merge algorithm is wrong."** When two screens disagree, engineers reflexively suspect the OT/CRDT merge — the most intimidating code in the system. But divergence far more often comes from a *lost update* (fan-out drop) or a *double-apply* (bad reconnect) than from the merge math itself. Suspecting the merge first sends you deep into the hardest code over a bug that lives in a dropped message. Confirm the two clients actually *received the same set of ops* before you ever question how they merged them.

- **"Presence is broken."** A user shown as online who left looks like a presence-system failure, but it is usually just the *liveness timeout* not having fired yet — presence is designed to be approximately true, and "wrong for 30 seconds" is often within spec, not a bug. Chasing a determinism you were never promised.

- **"It's slow, we need more servers."** Latency in a realtime system often traces to *fan-out amplification* in one hot room, not to insufficient capacity. Adding servers without addressing the amplification can even make it worse (more backplane traffic). The mean-vs-tail confusion is the trap: capacity looks fine on average while one room is on fire.

- **"The user's network is bad, not our problem."** Sometimes true — but "bad network" is also exactly the condition your reconnect/resync/offline code exists to handle *correctly*. If a flaky network produces lost work or duplicated edits, the network exposed a real defect in your gap-closing logic. Blaming the network is how genuine resync bugs get closed as "won't fix."

---

## When to stop debugging

There is a moment when continuing to root-cause is the wrong call, and recognizing it is a staff-level skill. The trigger: users are actively *losing or corrupting real work* — divergence is spreading, a hot room is degrading a whole node, a permission leak is exposing data *right now*. When the harm is ongoing and compounding, you stop hunting the cause and *stabilize*, because every minute spent root-causing a live incident is a minute the damage widens.

Mitigate-first moves, roughly in order of reach for them:

- **Roll back** the deploy that introduced it, if the timeline points at a recent change. The fastest path to "the bleeding stops" is usually returning to the last-known-good version, and it is almost always the right first move when a specific release correlates with the onset.
- **Shed the hot room** — isolate or rate-limit the one document melting a node — to protect the *other* rooms sharing that process. Sacrificing one room's realtime-ness to save the fleet is a good trade under fire.
- **Kill the leaking session** — force-tear-down the connections receiving data they shouldn't — the instant a permission leak is confirmed, before you understand *why* the re-check failed. Containment precedes diagnosis for a security-shaped bug.
- **Fall back to a degraded-but-correct mode** — drop optimistic edits to server-confirmed-only, or replace live sync with a refresh button — trading the magic for *correctness*. A slower, honest experience beats a fast one that loses work.

Critically, a staff engineer stabilizes *while preserving evidence*, because the incident is the best repro you will ever get and healing it blindly means it returns. Before you roll back or reload: **capture the state dumps, the version numbers, the relevant log window, and the delta-log slice** covering the incident. The delta log is especially precious — it lets you replay the exact path into the broken state *after* you've stabilized, so you can root-cause on your own schedule instead of under fire. The discipline is: contain the harm, bank the evidence, *then* investigate. Stabilizing without capturing is how the same incident recurs next week with no more clues than the first time.

---

## See also

- [./tools.md](./tools.md) — the instruments this playbook wields: frame inspector, multi-client harness, keyed logs, version instrumentation, backplane introspection, state dumps, network simulator, fan-out metrics.
- [./concepts.md](./concepts.md) — the ten-rung ladder these failures map onto; every hard bug here is a violation of a property some rung was built to guarantee.
- [./lessons/L07-reconnect-and-resync.md](./lessons/L07-reconnect-and-resync.md) — the reconnect scenario where double-apply and rebase bugs live.
- [./lessons/L06-conflict-resolution.md](./lessons/L06-conflict-resolution.md) — LWW/OT/CRDT, the source of convergence heisenbugs.
- [../distributed-systems/_index.md](../distributed-systems/_index.md) — the split-brain, node-boundary, and partition reasoning underneath the scaling failures.
- [../optimistic-ui-and-undo/_index.md](../optimistic-ui-and-undo/_index.md) — the pending/confirmed and rollback machinery whose bugs surface here as stuck-pending edits.
- [../multiplayer-game-networking/_index.md](../multiplayer-game-networking/_index.md) — the same shared-truth-drift problems in the harder-realtime game setting.
