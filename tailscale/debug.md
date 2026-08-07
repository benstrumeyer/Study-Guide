---
title: "Tailscale — Mesh VPN: DEBUGGING AT STAFF LEVEL"
tags: [tailscale, networking, vpn, wireguard, debugging, incident-response]
---

# Tailscale — Mesh VPN: Debugging at Staff Level

> How a tailnet actually breaks, the order you look at things, and when you stop root-causing and stabilize instead.

Debugging Tailscale is unusual because the system is *designed to hide its own failures*. A connection that can't go direct silently falls back to a relay and keeps working; a policy that denies a port drops packets with no error; an expired key looks identical to a network outage. The friendliness that makes Tailscale a joy to run makes it a liar to debug. The staff-level discipline is to stop trusting the "it mostly works" surface and instead ask, layer by layer, *which specific machine believes what* — because a tailnet failure is almost always a disagreement between the local daemon, the coordination server, and the network in between. Read this alongside [./tools.md](./tools.md), which covers the instruments; this page covers the *judgment*.

---

## How this layer fails

Tailnet failures cluster into a handful of characteristic shapes. Naming them is half the battle, because each one has a different home layer and mistaking one for another is the dominant time-sink:

- **Identity/key-expiry failures.** A node's key expires (default 180 days) or a user is revoked at the IdP, and the node drops off the tailnet. This *looks* exactly like a network outage — the peer is simply "gone" — but no amount of NAT debugging will fix it. This is the single most misdiagnosed Tailscale failure.
- **Authorization failures (deny-by-default bites).** The network path is perfect, the peer is online and direct, but a grant/ACL rule silently drops the packets. There is no error, no rejection — just a connection that hangs or times out. Because the tailnet denies by default, *most* "can't connect" incidents are actually this.
- **NAT-traversal degradation.** The connection works but only through a DERP relay because direct hole-punching failed (symmetric NAT, filtered UDP, no port-mapping). Symptom: it works but it's slow, or throughput is capped. The system deliberately masks this by staying functional, so it's easy to miss until someone complains about latency.
- **Route/approval failures.** A subnet router advertises a CIDR but an admin never approved it, so the route is invisible on the wire — reachable from nowhere, with everything looking configured. Or two subnet routers advertise overlapping ranges and traffic goes to the wrong site.
- **DNS/name-resolution failures.** MagicDNS is off, a split-DNS rule misroutes an internal domain, or an exit node redirected the resolver — so names fail while the underlying 100.x connectivity is completely fine. Classically misread as "the network is down."
- **Control-plane / coordination failures.** Rare, but when the coordination server can't be reached, new key exchanges and policy pushes stall even though *existing* WireGuard sessions keep flowing — producing the eerie state where established connections work but nothing new can be set up.

---

## The triage sequence — the first fifteen minutes

Order matters here because each check is cheap-to-expensive and rules out an entire failure class before you spend effort on the next. Do them in this order and resist the urge to jump ahead to the exciting NAT theory:

1. **`tailscale status`, and look at key expiry first.** Ten seconds, and it eliminates the most-misdiagnosed failure class outright. Is the peer even online? Is any key expired? Is the path direct or relayed? You are reading the whole board to see which row is anomalous relative to the others. An expired key ends the investigation here — re-auth and move on.
2. **Establish the layer with `tailscale ping`.** This is the fork in the road. *No replies at all* → reachability or authorization problem, go to step 3. *Replies, but stuck on a relay* → NAT-traversal problem, skip to step 4. You run this before anything else expensive because it cleanly splits "can't connect" from "connects but degraded," and those are entirely different investigations.
3. **If no replies: check the console — policy and route approval, in that order.** Because deny-by-default makes authorization the likeliest culprit, confirm the grant/ACL actually permits this source→destination→port. If the target sits behind a subnet router, confirm the route was *approved*, not merely advertised. This is where most "can't connect" incidents actually resolve.
4. **If relayed: `netcheck` on both ends.** Get the NAT type, UDP usability, and port-mapping support for each side. Direct connection needs at least one punchable side; two symmetric NATs is a known dead end. This names the *cause* of the relay that `ping` only reported as a symptom.
5. **Only now, DNS.** If the complaint was name-shaped, confirm you can reach the target by its 100.x address. IP works but name doesn't → it's MagicDNS/split-DNS/exit-node resolver, never the mesh.

The logic of the order: **identity (free) → layer split (cheap) → authorization (likely) → network cause (expensive) → naming (orthogonal).** You never run `netcheck` before `status`, because a two-second key-expiry check can save you a twenty-minute NAT expedition that was never going to find anything.

---

## Localizing the fault — cutting the search space in half

A tailnet has three axes of "where": *which node*, *which layer* (identity / policy / network / DNS), and *which direction* (A→B vs. B→A). Effective bisection cuts along whichever axis the symptom exposes cheapest:

- **Bisect by node, using status as a differential.** If one peer is relayed or unreachable while its LAN-mates are direct and fine, the fault is that node or its specific path — not your daemon, not the tailnet. Conversely, if *every* peer went bad at once, suspect the local node's network or its control-plane connection, not each peer individually. One glance at `tailscale status` collapses "is it me or them?" immediately.
- **Bisect by layer with the ping/netcheck fork.** `tailscale ping` returning nothing vs. returning-but-relayed is a clean cut between the authorization/reachability half of the world and the NAT half. You never debug both halves at once; the fork tells you which half to enter.
- **Bisect by direction.** NAT traversal is asymmetric — run `tailscale ping` and `netcheck` from *both* endpoints. The side behind the more restrictive NAT usually tells the revealing story, and comparing directions localizes blame to one node's network in a single comparison.
- **Bisect authorization by shrinking the path, not the rule.** When policy is suspect, don't stare at the rules — write an ACL `tests` assertion for the *exact* failing source→dest→port and push it. A failing test proves it's policy and pins the offending rule; a passing test exonerates policy entirely and sends you back to the network layer. You've halved the search space with a provable fact instead of a guess.
- **Bisect time with logs.** For "it worked yesterday," the network flow log for that source/destination pair across the failure window converts a vague regression into a timestamp you can line up against policy pushes, key-expiry events, and relay changes.

---

## The hard bugs

These are the ones that eat afternoons. Each has a signature and a way a staff engineer corners it:

- **The silent relay downgrade (the throughput heisenbug).** Everything works, but one path quietly fell back to DERP and never upgraded to direct, so throughput is capped and latency is up — and it's intermittent because whether hole-punching succeeds depends on NAT state that changes over time. *Cornering it:* stop trusting a snapshot. Let `tailscale ping` run for several seconds to watch whether the path upgrades, and diff `netcheck` against your healthy baseline to catch a router that silently disabled UPnP or tightened UDP. The bug hides in a system that's still "working," so you must measure *how* it works, not *whether*.
- **The expired key wearing a network costume.** A critical node vanishes and every instinct says "network." Hours later you discover the node key hit its 180-day expiry. *Cornering it:* this is why key-expiry is step one of triage. Preempt it entirely by tracking expiry dates for load-bearing nodes and deciding deliberately between tagged identities (expiry disabled by default) and user identities for infrastructure — verify the current default in the console rather than assuming.
- **The advertised-but-unapproved route.** A subnet router is configured perfectly, the CIDR is advertised, the config review passes — and traffic reaches nothing, because no admin ever clicked approve. *Cornering it:* whenever a route "works from nowhere," check approval in the console *before* touching any node. Advertised ≠ approved is invisible from the CLI and burns people who trust the node-side config.
- **The overlapping-subnet collision (prod-only, multi-site).** Two sites each advertise, say, `192.168.1.0/24`, and traffic silently goes to the wrong site — a bug that only appears once both sites are live, so it never shows in a single-site test. *Cornering it:* this is exactly what the 4via6 feature exists to resolve (via `tailscale debug via`; consult current docs for syntax and version requirements). The staff move is to design the tag/route taxonomy to avoid overlap up front, because debugging it live means chasing packets that go to a plausible-but-wrong destination.
- **The exit-node DNS surprise.** A user selects an exit node and suddenly internal names stop resolving — because DNS queries now follow the *exit node's* resolver, not the local one. It looks like the internal network broke. *Cornering it:* correlate the failure with exit-node selection. If names break exactly when an exit node is active and recover when it's off, the resolver shift is your culprit, and the fix is a split-DNS rule so internal domains resolve locally regardless of egress.
- **The control-plane split-brain.** The coordination server is unreachable, so *existing* WireGuard sessions keep flowing while *new* connections and policy pushes silently stall — an eerie half-working state where the tailnet is simultaneously up and down. *Cornering it:* the tell is "old connections fine, new ones dead, policy edits not taking effect." Confirm control-plane reachability before you debug any individual peer, because every per-peer theory will be a dead end while the coordinator is dark.

---

## False trails

These symptoms reliably send people to the wrong layer. Recognizing them is pure time saved:

- **"The peer is gone, so the network's down."** Far more often it's an expired key or an IdP revocation — an identity failure, not a network one. Check key expiry before you touch NAT.
- **"It's slow, so it's Tailscale/WireGuard overhead."** Slowness is almost always a relayed path that should be direct, or a distant DERP region — a NAT-traversal fix, not an inherent-overhead fact. `tailscale ping` will show the relay.
- **"The route is configured, so routing is fine."** Advertised routes do nothing until approved, and overlapping routes go to the wrong place. Configuration correctness is not on-the-wire reachability.
- **"The name won't resolve, so the mesh is broken."** Reach the target by 100.x first. If the IP works, it's DNS (MagicDNS off, a split-DNS rule, or an exit-node resolver shift) — the mesh is fine.
- **"Traffic is blocked, so it's a firewall / NAT problem."** On a deny-by-default network, a blocked connection with a healthy path is almost always a grant/ACL denial. Prove it with an ACL `tests` assertion before you go hunting for firewall rules.
- **"The control server is compromised, so my traffic is exposed."** The coordination server distributes public keys but never holds the material to decrypt data-plane traffic (see [control plane vs. data plane](./lessons/L03-control-plane-vs-data-plane.md)). A compromised coordinator can inject misleading key material — the threat Tailnet Lock defends against — but it cannot read existing sessions. Aim the response at the real risk.

---

## When to stop debugging

Root cause is a luxury; availability is the obligation. A staff engineer stops root-causing and stabilizes when the blast radius is growing faster than understanding is, or when a known-good state is one action away. The judgment calls:

- **Mitigate first when a safe fallback exists.** If a path degraded to a relay and users are hurting, accept the relay (it works, just slower) and root-cause the direct-connection failure afterward — the relay *is* the mitigation Tailscale built in. Don't hold an outage open chasing a direct path when a functional relayed one is already carrying traffic.
- **Roll back first when a change preceded the break.** If connectivity died right after a policy push, revert the policy *before* diagnosing which rule did it. The tailnet policy file is version-controlled and testable; restoring the last-good version is fast and safe, and you can bisect the bad rule in a `tests` block at leisure once service is restored. A deny-by-default network makes policy your highest-frequency outage source, so "roll back the policy" is your most reliable stabilization move.
- **Re-auth first when a node is simply gone.** If a key expired, re-authenticate the node to restore service now; investigate *why* expiry surprised you (missing tracking, wrong identity type) after the node is back.
- **Preserve evidence while you stabilize.** Before you roll back or re-auth, capture the state that's about to vanish: save the current `tailscale status` and `netcheck` output, note the timestamps, and — because flow and audit logs are retrospective — confirm they're on and pull the relevant window. The mitigation destroys the live symptom; the logs and captured output are what let you finish the root cause tomorrow without having to reproduce the outage. If flow logging was off during the incident, record that gap as the first fix so the *next* incident is diagnosable.

The rule of thumb: **if you can name a fast, safe, reversible path back to working, take it, then debug from safety.** Tailscale hands you two of those on a plate — relay fallback and version-controlled policy — so the stabilize-first move is usually right there.

---

## See also

- [./tools.md](./tools.md) — the instruments: `status`, `ping`, `netcheck`, the console, policy `tests`, and logs.
- [./concepts.md](./concepts.md) — the CONCEPTS ladder these failures map onto, rung by rung.
- [../incident-response/_index.md](../incident-response/_index.md) — the general discipline of running an incident: mitigate-first, evidence, comms.
- [../debugging/_index.md](../debugging/_index.md) — systematic debugging technique independent of domain.
- [../dns/_index.md](../dns/_index.md) — deeper on the resolution failures behind the MagicDNS and split-DNS false trails.
