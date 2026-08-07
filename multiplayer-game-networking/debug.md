# Multiplayer & Game Networking: Debugging at Staff Level

> How networked games fail, the order to look in when they do, and the judgment to stop root-causing and stabilize when a live match is on the line.

Debugging netcode is unlike debugging almost anything else, because the bug is distributed across machines that never fully agree, transient (gone before you can attach a debugger), and often invisible in the code — it lives in the *gap between the three timelines* from [Rung 7](./concepts.md): the predicted local self near the present, the interpolated others in the past, and the server's authoritative now. Most of your instinct from single-player debugging actively misleads you here. This page is the playbook for thinking clearly when the world stops agreeing with itself.

---

## How this layer fails

The characteristic failure modes of networked games, specific to this domain:

- **Rubber-banding** — the local character snaps backward then lurches forward. The client predicted ([Rung 6](./concepts.md)), the server disagreed, and the correction was large and unsmoothed. Root causes cluster in prediction/reconciliation: an off-by-one in input-sequence handling, a physics path the client and server simulate differently, or a clock estimate that drifted so the client is predicting from the wrong tick.
- **Remote-player teleporting / stutter** — other players jump instead of gliding. The interpolation buffer ([Rung 7](./concepts.md)) starved (snapshots arrived slower than consumed, so it ran dry and extrapolated then snapped back), or the interp delay is tuned too short for the jitter on this connection.
- **Hits that don't register (or register from behind cover)** — the lag-compensation rewind ([Rung 8](./concepts.md)) is judging against the wrong moment. Either the server is rewinding to a render time that doesn't match what the shooter saw, or you're watching the *intended* unfair side effect of favor-the-shooter and mistaking it for a bug.
- **Desync** — in deterministic lockstep ([Rung 9](./concepts.md)), two peers' simulations silently diverge and never recover. A float rounded differently across CPUs, an RNG advanced in a different order, iteration over an unordered container, or uninitialized state. There is no automatic recovery; the whole session is poisoned from one tick onward.
- **Bandwidth blowout** — fine at 4 players, unplayable at 64. Interest management ([Rung 8](./concepts.md)) isn't filtering hard enough, a field never got deltated, or you hit the O(N²) mesh trap from [Rung 3](./concepts.md).
- **Reliability-layer stalls** — periodic freezes that look like lag spikes but are your own thin reliability layer (or an accidental TCP socket) doing head-of-line blocking, holding back everything behind one lost packet ([Rung 2](./concepts.md)).
- **Connection failures for *some* players** — NAT traversal failed, relay fallback misfired, or a firewall ate the handshake ([Rung 3](./concepts.md)). Reproduces for the affected player, never for you.

The unifying trait: nearly all of these are **conditions of a hostile network** (latency, jitter, loss), so they are invisible on localhost and only appear in the field — which is why reproduction, not the fix, is the hard part.

---

## The triage sequence

The first fifteen minutes, in order, and why the order:

**First — classify by which timeline is wrong, using the net overlay.** One glance at RTT, loss, the arrival strip, and the correction counter (see [tools](./tools.md)) tells you which *rung's* problem you have before you touch code. High RTT, no loss, smooth strip → it's the speed-of-light floor, nothing is broken, manage expectations. Gappy strip → jitter/loss, look at interpolation. Correction counter spiking → prediction is fighting the server. You look here first because it's free, live, and collapses five hypotheses into one reading. Guessing before this glance is how people spend a day in Wireshark for a problem the overlay would have named in five seconds.

**Second — establish whether it's one player or the fleet, using the dashboard.** Before you invest in one session, confirm the blast radius. A single report is an anecdote; a p99 climbing in one region after a deploy is an incident with a completely different response. This is second, not first, because the overlay reading shapes *what* you look for on the dashboard (correction rate vs RTT vs starvation).

**Third — prove whether the network or the code is at fault, using dual-end packet capture.** Only now, with the timeline and blast radius known, do you drop to the wire. Capture both ends and diff: packet present on sender, absent on receiver → the network ate it, stop reading code. Present on both, unprocessed → your receive path, stop blaming the network. This third step resolves the single most expensive argument in netcode ("us or the internet?") and it comes *third* because the first two steps are cheaper and usually make it unnecessary.

The discipline: each step is cheaper than the next and narrows what the next step examines. Skipping to packet capture — the tempting "real" debugging — wastes the two free readings that would have told you whether you even needed it.

---

## Localizing the fault

The domain-specific art is cutting the search space in half along the *right* axis:

- **Wire vs simulation vs render.** The primary cut. Dual-end capture proves the wire clean or guilty. If the wire is clean, the replay proves whether the *simulation* did the right thing. If the simulation was right, the bug is in *render/perception* — the past-shifted view the human actually saw. Never search all three at once; prove one innocent and delete it.
- **One knob at a time on the conditioner.** The cleanest bisection this domain offers. Reproduce under the reported condition, then hold latency fixed and raise only loss, then only jitter. The knob that summons the bug *names the failure class*: pure latency → prediction/lag-comp tuning; loss → reliability layer or extrapolation; jitter → interpolation-buffer sizing. This converts a vague "bad network" into one specific dimension.
- **Bisect the tick on a deterministic replay.** For desyncs, the replay re-simulates bit-for-bit. Log a state checksum per tick on each peer and binary-search for the first tick where checksums diverge — that tick's code is your culprit. This turns "somewhere in 100,000 ticks" into "this one function on this one tick."
- **Bisect the entity on the byte-layout dump.** For bandwidth blowout, sort fields by total bytes across the match; the fault is almost always one entity type or one un-deltated field, not a diffuse leak.
- **Player-count bisection with the bot harness.** For "fine small, broken large," walk the population up and watch for the cliff — the count where per-player bandwidth or server tick-time crosses the line localizes the interest-management gap.
- **Build bisection against the dashboard.** For "it regressed," the correction-rate and starvation series pinned to deploy timestamps often names the exact build, turning a code hunt into a diff review.

---

## The hard bugs

The classic nightmares of this domain, and how a staff engineer corners each:

**The determinism desync (the silent poison).** Two peers diverge on one tick and never recover, with no error — just two players watching different games. This is the worst bug in the domain because floats are non-deterministic across CPUs/compilers, RNGs desync if advanced out of order, and unordered container iteration differs run to run. You corner it with **per-tick state checksums** logged on every peer plus a deterministic replay: bisect to the first divergent tick, then diff the two peers' state at that tick to see *which field* split. The fix is upstream discipline — fixed-point or carefully-controlled float math, identically-seeded and identically-ordered RNG, deterministic iteration — but you cannot fix what you cannot locate, and the checksum-per-tick harness is what makes it locatable. Ship it before you need it; you cannot add it to a desync that already happened.

**The reconciliation heisenbug.** Rubber-banding that vanishes the moment you add logging, because the logging changes timing enough to hide the race between the pending-input buffer and the server's ack. Corner it not with live logging but with **automatic replay capture** on large-correction events plus input-sequence numbers stamped end to end. Replay the captured case offline where timing is frozen, and the off-by-one in sequence handling becomes visible as a mismatch you can `grep`, not a ghost that flees the debugger.

**The prod-only NAT/relay failure.** Some players can never connect, and it never reproduces for you because your network path punches through NAT fine. Corner it by **instrumenting the connection handshake itself** — log which traversal path each attempt took (direct, STUN-assisted, relay fallback) and where it failed ([Rung 3](./concepts.md)) — so the pattern (one carrier, one router class, symmetric NAT) emerges from aggregate telemetry rather than from a reproduction you'll never get.

**The clock-drift corruption.** Everything works, then slowly degrades — corrections creep up, interpolation stutters — because the client's estimate of server time is drifting, so it predicts from the wrong tick and interpolates against a mis-mapped timeline. Corner it with the **clock/tick tracer**: log the client's server-time estimate against actual server time and watch the gap widen. The symptom is diffuse and everywhere; the cause is one number slowly going wrong, and only the timeline trace makes it legible.

**The bandwidth cliff.** Silky at 8 players, a slideshow at 64, because cost scales super-linearly and interest management isn't filtering hard enough under clustering. Corner it with the **bot harness driven by clustered real input** (uniform scatter hides it) plus the byte-layout dump, walking the population up to find the exact cliff and the exact field responsible.

---

## False trails

Symptoms in this domain that reliably point people at the wrong cause:

- **"Hits from behind cover = a bug."** Usually the *intended* favor-the-shooter side effect of lag compensation ([Rung 8](./concepts.md)): the server rewound to when the shooter saw an exposed target. Chasing it as a bug leads you to "fix" the thing that makes the game feel responsive. Confirm against the replay before touching lag comp.
- **"High ping = our netcode is broken."** Often the speed-of-light floor ([Rung 1](./concepts.md)) — a physically distant player, nothing to fix in code. The overlay's *loss and arrival-strip* readings, not the RTT number, tell you whether anything is actually wrong.
- **"Rubber-banding = the network."** The reflex is to blame packets, but a clean dual-end capture frequently exonerates the wire and points straight at prediction/reconciliation. The visible symptom is on-screen (render), the cause is in the sim — opposite ends of the pipeline.
- **"Stuttering remote players = packet loss."** Sometimes, but just as often an interpolation delay tuned too short for this connection's jitter — the buffer starves even with zero loss. Look at buffer occupancy, not just the loss counter.
- **"It's laggy" from a tester.** The least informative report in the domain; "laggy" conflates RTT, loss, jitter, correction, and starvation — five different fixes. Never act on the word; act on the overlay screenshot.
- **"It works on localhost, so the code is fine."** Localhost's ~1 ms, zero-loss path hides every latency-hiding bug you own. Localhost success proves almost nothing about field behavior; only the conditioner does.

---

## When to stop debugging

Netcode failures are *live* — a desync or a bandwidth blowout is degrading real matches for real players *right now* — so the mitigate-first instinct is stronger here than in most domains. The staff judgment:

**Stabilize first when the blast radius is systemic and growing.** If the dashboard shows correction rate or connection failures climbing across a region after a deploy, you **roll back the build immediately** and root-cause from the artifact afterward. A netcode regression in production is not a puzzle to solve live while players churn; the rollback is the fix, and the investigation happens on your schedule, not the incident's. The same applies to a fleet-wide desync outbreak or a server-CPU cliff taking matches down — mitigate (roll back, drain to healthy servers, or cap match size) before you diagnose.

**Keep root-causing when it's contained and reproducible.** A single-player NAT failure, a rubber-band one tester can reproduce under a conditioner profile — these aren't burning the fleet, and the reproduction is the valuable thing. Stopping to "stabilize" a contained bug just delays the real fix.

**Preserve evidence while you stabilize — this is the part people skip.** Before you roll back, *capture the state that only exists live*: pull the auto-captured replays from the affected window, snapshot the dashboard graphs at the current time range (they'll look normal again after rollback and you'll lose the shape of the incident), and grab a packet capture or overlay screenshot from an affected session if you can get one. The rollback erases the reproduction; the recordings are how you root-cause tomorrow. A staff engineer never trades away the evidence to stop the bleeding — they do both, evidence first by seconds, because a mitigation with no preserved evidence just guarantees the bug returns with the next deploy.

The mindset: in a live networked game, *stability is the deliverable and the root cause is a follow-up*. The engineer who insists on solving it live while matches degrade is optimizing the wrong thing. Roll back, preserve the trace, and win the actual investigation from the replay.

---

## See also

- [Tools](./tools.md) — the instruments this playbook reaches for.
- [The Concepts ladder](./concepts.md) — the rungs whose failure modes appear here.
- [L06: Client-Side Prediction and Server Reconciliation](./lessons/L06-predicting-the-local-player.md) — the rung behind most rubber-band bugs.
- [L09: Deterministic Lockstep and Rollback Netcode](./lessons/L09-lockstep-versus-rollback.md) — the rung behind desyncs.
- [Debugging](../debugging/_index.md) — the general discipline this specializes.
- [Incident Response](../incident-response/_index.md) — the mitigate-first, preserve-evidence judgment at organizational scale.
- [Distributed Systems](../distributed-systems/_index.md) — clocks, partial failure, and machines that disagree.
