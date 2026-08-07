---
title: "Tailscale — Mesh VPN: TOOLS"
tags: [tailscale, networking, vpn, wireguard, tools, diagnostics]
---

# Tailscale — Mesh VPN: Tools

> The staff engineer's instrument panel for a tailnet — what each tool sees, what it's blind to, and what to wire up before the pager goes off.

Tailscale hides an enormous amount of machinery — NAT hole-punching, key distribution, policy evaluation, relay fallback — behind a handful of commands that mostly "just work." That's a gift right up until something doesn't work, and then the friendliness becomes fog. This page is the panel you learn to read so the fog lifts fast. The reflex to build is: *before you form a theory about a tailnet, ask each instrument what it actually observes, and never let one tool's silence stand in for another tool's answer.* The single most common Tailscale mistake is trusting the local daemon's view of the world when the truth lives in the coordination server, or vice versa (see [control plane vs. data plane](./lessons/L03-control-plane-vs-data-plane.md)).

---

## The toolbox at a glance

| Tool | What question it answers | When to reach for it |
| --- | --- | --- |
| `tailscale status` | Who is in my tailnet, are they online, is each path direct or relayed, and is any key expired? | First look, every time. The dashboard. |
| `tailscale ping` | For *this specific peer*, is the connection direct or via DERP, and how does it evolve second by second? | When one pair of nodes can't talk or feels slow. |
| `tailscale netcheck` | What does the network *around this node* look like — NAT type, which DERP is nearest, is UDP/IPv6 usable? | When connections relay instead of going direct, or a whole node is unreachable. |
| Admin console (`login.tailscale.com`) | What does the *control plane* believe — devices, tags, routes, key expiry, ACL/grant policy, approvals? | When local tools disagree with reality, or the fault is policy/identity/routing. |
| Tailnet policy file + ACL `tests` | Is this access *allowed by design*, and can I prove it before I ship the change? | Before every policy edit; when traffic is blocked but the network path is fine. |
| Network flow logs / audit logs | What connections actually happened, and who changed what, over time? | Incident forensics, "it worked yesterday," compliance questions. |
| `tailscale debug` subcommands | What is the daemon's raw internal state (endpoints, DERP map, prefs, connectivity guts)? | Last resort, when the friendly tools have run out of detail. |

---

## Core tools, deeply

### `tailscale status` — the dashboard you read first

**What it is.** A snapshot of your node's view of the whole tailnet: every peer's name, its 100.x address, OS, online/offline state, whether the current path to it is **direct** or via a **DERP relay**, and warnings like an expired node key. It is the cheapest, fastest orientation you have.

**How a staff engineer actually uses it.** Not as "is my VPN up?" but as a *differential* instrument. You read the whole board and ask which rows are anomalous relative to each other. If one peer shows `relay "…"` while every other peer on the same LAN shows direct, the problem is peer-specific, not node-wide — that immediately rules out "my daemon is broken" and points at that one path's NAT/firewall situation. The tutorial reads status once; the staff engineer reads it *repeatedly* and watches what changes, because a tailnet is a living system that upgrades relayed connections to direct in the background (see [NAT traversal & DERP](./lessons/L08-nat-traversal-derp-peer-relays.md)).

**Power move.** Scan the whole board for **key expiry** before you debug connectivity at all. A node whose key has expired is not a networking problem — it's an identity problem wearing a networking costume, and no amount of `netcheck` will fix it. Catching an expired key in the first ten seconds saves you from an hour of chasing NAT ghosts.

**Blind spot.** `status` reports *your node's* opinion. It cannot tell you what the coordination server believes, whether a route was approved in the console, or whether a grant/ACL rule is silently dropping the packets. A peer can show "online, direct" and still be unreachable because policy denies the port. Status sees reachability, not *authorization*.

### `tailscale ping` — the truth about one path

**What it is.** A Tailscale-aware ping that reports not just latency but *how* the packet got there: through DERP or as a direct WireGuard connection. Crucially, it shows the path **evolving** — the classic output is a first reply via a relay, then subsequent replies going direct as hole-punching succeeds.

**How a staff engineer actually uses it.** As the tool that distinguishes "can't connect at all" from "connects, but only relayed." Those are completely different bugs. If `tailscale ping` never returns anything, you have a reachability or policy failure — go to the console and `netcheck`. If it returns but *stays* on the relay and never upgrades to direct, you have a NAT-traversal failure — the nodes can talk, but something (symmetric NAT, a firewall blocking UDP, no port-mapping) is preventing the direct upgrade. Staff engineers let `tailscale ping` run for several seconds specifically to watch whether the upgrade happens, because a snapshot lies about a system that's mid-negotiation.

**Power move.** Run it from *both ends* of the troubled pair. NAT traversal is asymmetric: the side behind the more restrictive NAT often tells the more revealing story, and comparing the two directions frequently localizes the blame to one node's network in a single step.

**Blind spot.** It tells you the *shape* of the path (direct vs. relay) but not the *cause* of a bad shape. "Relayed" is a symptom; `tailscale ping` won't name the NAT type or the blocked port. For the why, you need `netcheck`.

### `tailscale netcheck` — the environment report

**What it is.** A diagnostic of the network conditions *around a single node*: NAT type, whether UDP works, whether IPv6 is available, port-mapping protocol support (UPnP-IGD / NAT-PMP / PCP), and latency to each DERP region so you can see which relay a node will fall back to.

**How a staff engineer actually uses it.** As the explainer for a `tailscale ping` that's stuck on a relay. `ping` says "relayed"; `netcheck` says "because this node is behind a hard/symmetric NAT with UDP filtered and no port-mapping available." That sentence is the difference between an actionable fix (open a UDP port, enable UPnP on the router, move the node) and helpless shrugging. Run it on *both* endpoints — a direct connection needs at least one side to be punchable, so two symmetric NATs facing each other is a known dead end that only `netcheck` on both ends reveals.

**Power move.** Capture a `netcheck` baseline from your important nodes *while everything is healthy* and keep it. NAT type and port-mapping support are properties of the site's network gear, and when they silently change (a router firmware update disables UPnP, a firewall tightens), the diff against your baseline is the fastest possible root cause.

**Blind spot.** It describes the *local* network environment, not the peer's, and not the policy layer. A perfect `netcheck` on both ends with traffic still blocked means the fault is in ACLs/grants or key expiry, not the network — go to the console.

### The admin console — the control plane's version of the truth

**What it is.** The web view of everything the **coordination server** knows: the device list with tags and key-expiry dates, advertised-and-pending routes awaiting approval, the tailnet policy file, device-approval queue, and the identity binding for every node.

**How a staff engineer actually uses it.** As the authority that settles disputes between local tools and reality. `tailscale status` shows a peer online and direct, but the user still can't reach it? The console tells you whether policy allows the port, whether the subnet route was ever **approved** (advertised ≠ approved — an unapproved route is invisible on the wire), and whether the device is even the identity you think it is. The console is also where the *slow-burn* failures live: a key-expiry date that's about to lapse, a device that offboarding should have removed but didn't. Staff engineers treat the console as the source of truth for *intent* and the CLI as the source of truth for *observed behavior*, and reconcile the two.

**Power move.** When a "route works from some nodes but not others" mystery appears, check route **approval** and the grants/ACL scope in the console *before* touching any node. Nine times out of ten the route is approved but a grant only permits a subset of source tags — a policy fact no amount of node-side poking will reveal.

**Blind spot.** The console shows intent and configuration, not live packet flow. It will happily show a beautifully-approved route and a permissive grant while a symmetric-NAT wall keeps two nodes on a relay. Config-correct is not the same as connected.

### The policy file and its `tests` blocks — access as code you can prove

**What it is.** The tailnet policy file (HuJSON — JSON with comments and trailing commas) is the single source of truth for who may reach what, expressed as ACLs and/or **grants**. Its `tests` blocks are executable assertions that a given source may or may not reach a given destination, and they run on every policy push (see [ACLs, tags, grants](./lessons/L06-acls-tags-grants-policy-as-code.md)).

**How a staff engineer actually uses it.** As the instrument that turns "I think this is allowed" into "the policy engine confirms this is allowed." Because the tailnet is deny-by-default, most "it's blocked" incidents are policy incidents, and staring at rules by eye is how you ship the outage twice. Instead you write the intended path as a `tests` assertion, push, and let the engine adjudicate. The staff move is to add a `tests` block *for the exact path in the incident* — encoding the bug as a failing test — then edit the grant until the test passes, so the fix is proven, not hoped.

**Power move.** Keep a standing library of `tests` for your load-bearing paths (web→db on the one allowed port, CI→prod denied, etc.). Every policy edit then runs your entire regression suite for free, and a well-meaning rule change that would have quietly opened `tag:ci` to `tag:prod-db` fails the push instead of leaking to production.

**Blind spot.** `tests` prove *authorization intent*. They say nothing about whether the two nodes can physically form a path, whether MagicDNS resolves the name, or whether a key has expired. A passing test and a dead connection means the fault is below the policy layer.

### Flow logs, audit logs, and `tailscale debug` — depth when you need it

**What they are.** Network flow logs record which connections actually occurred; audit logs record who changed policy, keys, and devices. `tailscale debug` exposes the daemon's raw internals — endpoint lists, the DERP map, current prefs, connectivity guts — the stuff the friendly commands summarize away.

**How a staff engineer actually uses them.** Flow and audit logs answer the two questions the live tools can't: *what happened when I wasn't looking* and *who changed the thing that broke*. "It worked yesterday" is a log query, not a live debug. `tailscale debug` subcommands are the escalation path when `status`/`ping`/`netcheck` have given all they have and you need the unsummarized state — but you reach for them last precisely because they're verbose and easy to misread. (`tailscale debug via` is also the mechanism behind the 4via6 overlapping-subnet feature — see [subnet routers & exit nodes](./lessons/L07-subnet-routers-exit-nodes.md); check current docs for exact syntax rather than guessing it.)

**Power move.** For any hard-to-reproduce path failure, pull the flow log for that source/destination pair across the failure window — it turns "sometimes it drops" into a timestamped pattern you can correlate against key-expiry events, policy pushes, and relay changes.

**Blind spot.** Logs are retrospective and depend entirely on your having enabled and retained them *before* the incident. If flow logging was off, the connection that broke everything is simply gone. That is exactly why the next section exists.

---

## Choosing under pressure

- **"Node A can't reach node B at all."** Start with `tailscale status` on A (is B online? key expired?). If B looks fine, run `tailscale ping B` — no replies means reachability/policy, so go to the console and check the grant/ACL for that port and whether B's route (if it's behind a subnet router) is approved. Replies that stay relayed means NAT: run `netcheck` on both ends.
- **"It connects but it's slow."** This is almost always a relayed path that never upgraded to direct. `tailscale ping` to confirm relay, then `netcheck` on both ends to find the NAT/firewall/UDP reason, then make one concrete network change (open UDP, enable port-mapping, or accept a Peer Relay if available).
- **"Some users can reach the service, others can't."** This is a policy or route-approval fault, not a network fault. Go straight to the console and the policy file: compare the working and broken users' tags/identities against the grant's source scope, and confirm the subnet route is approved. Encode the broken path as a `tests` assertion and fix until it passes.
- **"A name won't resolve (`.ts.net` or an internal domain)."** This is MagicDNS/split-DNS, not connectivity (see [MagicDNS](./lessons/L05-magicdns-names-and-discovery.md)). Confirm you can reach the target by its 100.x address first — if the IP works and the name doesn't, the fault is DNS config (MagicDNS disabled, a split-DNS rule, or an exit node redirecting your resolver), not the mesh.

The through-line: **let the symptom pick the layer.** Reachability failures live in `ping`/`netcheck`; authorization failures live in the console/policy; name failures live in DNS; identity failures live in key expiry. Reaching for the wrong layer's tool is how a fifteen-minute fix becomes an afternoon.

---

## Setup that pays rent

The incident is not the time to add logging. Wire these up while things are calm, because every one of them converts a future outage from guesswork into a lookup:

- **Turn on network flow logs and audit logging now.** Retrospective questions ("what changed?", "when did this path last work?") are unanswerable without them, and you cannot retroactively log a connection that already failed. This is the single highest-leverage pre-instrumentation move.
- **Capture and store a `netcheck` baseline for every load-bearing node.** NAT type and port-mapping support are site properties that drift silently; a baseline turns "why did this go relayed?" into a one-line diff.
- **Build a `tests` block for every path you care about, before you need it.** A deny-by-default network means policy edits are your most frequent outage source; a standing regression suite of ACL `tests` makes every push prove it didn't break a load-bearing path.
- **Make key expiry visible, not surprising.** Node keys expire (default 180 days; see [the security model](./lessons/L10-security-model-key-expiry-tailnet-lock.md)); a key lapse looks exactly like a connectivity failure and wastes hours if you don't expect it. Track expiry dates for critical nodes and decide deliberately which infrastructure should use tagged identities (whose expiry is disabled by default) versus user identities — verify the current default in the admin console rather than trusting memory.
- **Give critical services stable MagicDNS names and provision their HTTPS certs ahead of time.** Reaching things by name, and having Serve/Funnel certs already valid, removes a whole class of "it's the DNS / it's the cert" confusion from future incidents (see [Serve, Funnel, Tailscale SSH](./lessons/L09-serve-funnel-tailscale-ssh.md)).
- **Prefer ephemeral keys for CI and containers.** Short-lived workloads that self-remove on disconnect keep your device list honest, so `tailscale status` stays a signal instead of a graveyard of dead runners you have to mentally filter every time you debug.

The debugging playbook — how to actually run an incident with these instruments — is in [./debug.md](./debug.md).
