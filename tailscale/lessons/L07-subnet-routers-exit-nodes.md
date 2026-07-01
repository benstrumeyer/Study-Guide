# Bridging Networks: Subnet Routers and Exit Nodes

> **The mesh reaches further than you think**: Extend Tailscale to devices that can never run Tailscale, and tunnel all internet traffic through any node you choose.

**Tier:** Advanced  ·  **Lesson handle:** Set up a subnet router to expose a LAN CIDR to the tailnet, approve the route, reach a non-Tailscale LAN device from a remote node, then configure that or another node as an exit node and verify your egress IP changes when you select it.

---

## Intuition

Picture a hotel with one concierge who has a master key. Guests can visit other guests directly, room to room — that is the mesh you built in earlier lessons. But there is a back-of-house area: the kitchen, the laundry, the boiler room. Those spaces have no guest keycards; you cannot get in on your own. The concierge is the only one who can take you there, because they hold the key and know the layout.

A **subnet router** is that concierge. It is a single Tailscale node that knows two worlds: the tailnet and a physical LAN that has no Tailscale agents running on it. When you want to reach a printer, a managed switch, a legacy server, or an IoT device on that LAN, your traffic arrives at the subnet router on the tailnet side, and the router forwards it onward into the LAN — and brings responses back the other way. The devices on the far side never know anything about Tailscale; they just see traffic arriving from a local IP. The subnet router handles the translation.

An **exit node** is a different idea. Here, the hotel analogy shifts: instead of reaching a back-of-house room, you want all your internet traffic to leave through the hotel's loading dock rather than through your room's window. The exit node is that loading dock. When you activate one, your device sends every packet — to Google, to Netflix, to any public destination — through that Tailscale node, which then forwards it out to the internet. The world sees the exit node's public IP, not yours. This is useful for privacy, for accessing geo-locked content, or for ensuring all your road-warrior traffic exits through a known corporate IP before hitting the internet.

These two features are related but orthogonal. A subnet router answers the question "how do I reach machines on that LAN?" An exit node answers "through which public IP does my internet traffic leave?" The same physical machine can serve both roles simultaneously.

---

## What's actually happening

### Subnet routing: the mechanics

When you run `tailscale set --advertise-routes=192.168.1.0/24` on a node, that node sends an advertisement to the coordination server saying: "I can reach 192.168.1.0/24; route packets for that CIDR to me." The coordination server records this advertisement but does not propagate it to other nodes yet — a human (or an auto-approver policy) must approve it first. This approval step is a deliberate safety gate: without it, any compromised node could declare itself a router for any subnet and hijack traffic.

Once approved, the coordination server distributes the route to all nodes in the tailnet via its key-exchange mechanism (covered in L03). Each client updates its local WireGuard routing table to point packets destined for `192.168.1.0/24` toward the subnet router's WireGuard endpoint. Critically, the client that wants to reach `192.168.1.50` must also have **route acceptance** enabled (`--accept-routes`), otherwise it ignores the advertised routes entirely.

On the subnet router itself, the kernel must be configured to forward packets between interfaces — specifically, between the Tailscale interface (`tailscale0` on Linux) and the physical LAN interface (`eth0` or similar). This is the `net.ipv4.ip_forward` sysctl. Without it, the kernel receives the packet destined for the LAN, realizes it is not addressed to this machine, and drops it. With it enabled, the kernel acts as a router and sends it out the LAN-facing interface.

Because the non-Tailscale LAN devices have no idea the packet came from the tailnet, the subnet router typically also performs **source NAT (masquerading)** — rewriting the source IP of forwarded packets to its own LAN IP. This means replies come back to the subnet router, which then forwards them back across WireGuard. Without masquerade, the LAN device would receive a packet from a `100.x.x.x` Tailscale IP address, not know how to route back to it, and drop the reply. Tailscale enables masquerade automatically on most Linux configurations.

### Exit nodes: the mechanics

An exit node works by advertising two special routes: `0.0.0.0/0` (all IPv4 traffic) and `::/0` (all IPv6 traffic). These are the default routes — the catch-all. When a client activates an exit node, it installs these routes with the exit node as the next hop, overriding the device's normal default gateway for everything not destined for the tailnet itself or for local LAN traffic.

The exit node must have IP forwarding enabled and must be able to perform source NAT (masquerade) for outbound internet traffic — the same way a home router does, except the inbound traffic arrives over WireGuard rather than from a local Ethernet port.

Tailscale carves out exceptions from the exit node tunnel automatically: traffic to the coordination server, traffic to DERP relay servers, and traffic to the tailnet itself all bypass the exit node so the control plane does not accidentally route through itself. This exception handling lives in the client's local route table.

### Route acceptance and the --accept-routes flag

This is one of the most common stumbling blocks. Advertising a route on the subnet router is only half the picture. Every *client* that wants to use those routes must explicitly accept them. The behavior differs by platform:

- **Windows, iOS, Android, macOS (App Store and standalone):** accept routes by default.
- **Linux and other POSIX platforms:** do *not* accept routes by default. You must pass `--accept-routes` explicitly.

This asymmetry exists because on Linux, accepting routes silently would override system routing tables in potentially surprising ways for server operators.

### 4via6: when subnets overlap

In a multi-site deployment, you will quickly hit a common problem: every site uses `192.168.1.0/24` because that is what every home router defaults to. If Site A and Site B both advertise `192.168.1.0/24`, which subnet router should a client use? The tailnet cannot distinguish them — both routes have the same CIDR.

Tailscale's solution is **4via6**. The idea: generate a unique IPv6 address for each IPv4 address in an overlapping subnet, using a deterministic algorithm based on a *site ID* you assign. The IPv6 address encodes both the site and the original IPv4 address, making it globally unambiguous within your tailnet even when the IPv4 ranges are identical.

To use it, you assign each site a small integer site ID (for example, Site A = `1`, Site B = `2`). You then run:

```bash
tailscale debug via 1 192.168.1.0/24
```

This produces an IPv6 prefix like `fd7a:115c:a1e0:b1a:0:1:c0a8:100/120` (the exact value is deterministic but opaque — let the CLI generate it). You advertise *that* IPv6 prefix as the subnet route for Site A, and the equivalent IPv6 prefix for site ID `2` for Site B. Now the routes no longer overlap.

From a client, you reach `192.168.1.16` at Site A by connecting to the 4via6 IPv6 address for site 1 and that IPv4 address. MagicDNS can even synthesize names like `10-1-1-16-via-7.tailnet-name.ts.net` to make this human-readable. Tailscale handles the encoding and decoding transparently; the LAN device on the far side still sees a normal IPv4 connection.

4via6 requires Tailscale v1.24 or later on the subnet router. Clients using the route can run older versions. Check the current docs for plan availability — at time of writing this feature is available on Personal, Premium, and Enterprise plans.

### High availability

You can advertise the same route from two subnet routers simultaneously. Tailscale treats the first (oldest) as the primary and fails over to the next in line if the primary goes offline. Failover is not instantaneous — expect up to roughly 15 seconds after a primary goes offline before clients switch. Regional routing (grouping routers by geographic region) is available on higher-tier plans and routes clients to the nearest healthy router instead of always using a single global primary.

**Important gotcha:** do not enable `--accept-routes` on the subnet routers themselves when they share the same routes in the same region. If standby router B has `--accept-routes` on and router A is advertising `192.168.1.0/24`, router B will route its own locally-connected traffic through router A instead of directly — an inefficient loop.

---

## The workflow (copy this)

### Part 1: Subnet router

**Step 1 — Choose your router node.**  
Pick a Linux machine that is already on the LAN you want to expose and has Tailscale installed. It should be stable (not a laptop that sleeps). A Raspberry Pi, a VM, or a NAS are all fine choices.

**Step 2 — Enable IP forwarding.**

```bash
# Create a persistent sysctl file (preferred on modern Linux):
echo 'net.ipv4.ip_forward = 1' | sudo tee -a /etc/sysctl.d/99-tailscale.conf
echo 'net.ipv6.conf.all.forwarding = 1' | sudo tee -a /etc/sysctl.d/99-tailscale.conf
sudo sysctl -p /etc/sysctl.d/99-tailscale.conf
```

Verify it took effect:

```bash
sysctl net.ipv4.ip_forward
# Expected: net.ipv4.ip_forward = 1
```

**Step 3 — Advertise the subnet route.**

```bash
sudo tailscale set --advertise-routes=192.168.1.0/24
```

Replace `192.168.1.0/24` with your actual LAN CIDR. You can advertise multiple CIDRs in a comma-separated list:

```bash
sudo tailscale set --advertise-routes=192.168.1.0/24,10.10.0.0/16
```

**Step 4 — Approve the route in the admin console.**

1. Open [https://login.tailscale.com/admin/machines](https://login.tailscale.com/admin/machines).
2. Find your subnet router node. It will show a "Subnets" badge.
3. Click the node, then click **Edit route settings**.
4. Check the box next to each CIDR you want to approve.
5. Click **Save**.

Until you approve the route, no other node will see or use it. This is intentional.

**Step 5 — Enable route acceptance on your client node.**

On Linux clients:

```bash
sudo tailscale set --accept-routes
```

On Windows/macOS/mobile clients, route acceptance is enabled by default — no action needed.

**Step 6 — Verify connectivity to a non-Tailscale LAN device.**

From your client node, ping a device on the LAN that does not run Tailscale:

```bash
ping 192.168.1.50
```

If the subnet router is working correctly, you will see replies. The traffic is flowing: your node → WireGuard tunnel → subnet router → LAN device → back.

You can also check that the route is in your routing table:

```bash
# Linux
ip route show | grep 192.168.1

# macOS
netstat -rn | grep 192.168
```

You should see `192.168.1.0/24` pointing toward your `tailscale0` interface.

---

### Part 2: Exit node

**Step 7 — Advertise the exit node.**

On the node that will serve as the exit node (can be the same subnet router node or a different one):

```bash
sudo tailscale set --advertise-exit-node
```

This advertises the `0.0.0.0/0` and `::/0` routes. You still need to approve it in the admin console.

**Step 8 — Approve the exit node in the admin console.**

1. In the admin console, find the node.
2. Click **Edit route settings**.
3. Toggle **Use as exit node** on.
4. Save.

**Step 9 — Select the exit node on a client.**

From a client, activate the exit node via CLI:

```bash
sudo tailscale set --exit-node=<node-name-or-tailscale-IP>
```

Example:

```bash
sudo tailscale set --exit-node=home-pi
```

To stop using the exit node:

```bash
sudo tailscale set --exit-node=
```

On desktop GUI clients (Windows, macOS), you can select the exit node from the system tray menu without using the CLI.

**Step 10 — Verify your egress IP changed.**

While the exit node is active, check your public IP from the client:

```bash
curl https://ifconfig.me
```

The IP address returned should match the exit node's public IP, not your client's. If it still shows your local IP, check that IP forwarding is enabled on the exit node and that the route was approved.

**Step 11 — Disable the exit node when done.**

```bash
sudo tailscale set --exit-node=
```

---

## Produce the artifact

Here is a ready-to-use checklist you can keep in your notes. Fill in the bracketed values for your environment.

```
## Subnet Router Deployment Checklist

### Router node: [hostname, e.g. home-pi]
### LAN CIDR to expose: [e.g. 192.168.1.0/24]

Pre-flight:
[ ] Node is on the target LAN and Tailscale is installed and authenticated
[ ] IP forwarding enabled: sysctl net.ipv4.ip_forward = 1
[ ] IPv6 forwarding enabled: sysctl net.ipv6.conf.all.forwarding = 1

Advertise:
[ ] sudo tailscale set --advertise-routes=[CIDR]

Admin console:
[ ] Route approved for [CIDR] on node [hostname]

Client test (non-Tailscale LAN device IP: [e.g. 192.168.1.50]):
[ ] sudo tailscale set --accept-routes   # Linux clients only
[ ] ping [LAN device IP] succeeds from remote client
[ ] ip route shows [CIDR] via tailscale0

---
## Exit Node Deployment Checklist

### Exit node: [hostname, e.g. home-pi or vps-node]

Advertise:
[ ] sudo tailscale set --advertise-exit-node

Admin console:
[ ] Exit node approved for [hostname]

Client activation:
[ ] sudo tailscale set --exit-node=[hostname or Tailscale IP]
[ ] curl https://ifconfig.me returns exit node public IP: [expected IP]

Cleanup:
[ ] sudo tailscale set --exit-node=   # when done
```

---

## Pitfalls

**1. Forgetting to approve the route in the admin console.**

Symptom: you advertise the route, enable `--accept-routes` on the client, and still cannot ping LAN devices. The route simply does not appear in routing tables.

Fix: go to the admin console → Machines → your subnet router → Edit route settings. The route must be explicitly checked and saved. Unapproved routes are invisible to the rest of the tailnet.

---

**2. Forgetting `--accept-routes` on Linux clients.**

Symptom: the route is advertised and approved, the subnet router is healthy, but from your Linux laptop you cannot reach LAN devices. `tailscale status` shows the route exists on the router.

Fix: `sudo tailscale set --accept-routes`. Check with `tailscale status` — you should see route information listed. Remember this persists across restarts once set.

---

**3. IP forwarding not enabled on the subnet router.**

Symptom: you can ping the subnet router's Tailscale IP, but pings to LAN devices time out. Sometimes `tailscale set --advertise-routes` itself warns about this.

Fix: run the `sysctl` commands in Step 2 and verify `net.ipv4.ip_forward = 1`. Also check `net.ipv6.conf.all.forwarding = 1` if you need IPv6 LAN access.

---

**4. LAN devices send replies to an unknown destination.**

Symptom: the subnet router forwards your packet to `192.168.1.50`, but replies never come back. You might see this with `tcpdump` on the router — outbound packets leave toward the LAN device, nothing returns.

Cause: the LAN device received a packet with source IP `100.x.x.x` (the Tailscale address of your client). It has no route back to that address, so it drops the reply or sends it to its default gateway, which also has no route for it.

Fix: Tailscale normally enables masquerade automatically on Linux. If it is not working, verify with `iptables -t nat -L POSTROUTING`. You should see a masquerade rule for the `tailscale0` interface. If missing, check your firewalld or nftables configuration — some distros need explicit masquerade allowance.

---

**5. `--accept-routes` on a standby HA router causes routing loops.**

Symptom: the standby subnet router is routing LAN traffic destined for its own subnet through the primary router rather than directly.

Fix: do not enable `--accept-routes` on subnet routers when they share the same advertised routes with a peer in the same region. Subnet routers generally do not need to consume each other's routes.

---

**6. Exit node does not change your public IP.**

Symptom: you activate the exit node, but `curl https://ifconfig.me` still returns your local IP.

Possible causes:
- IP forwarding not enabled on the exit node.
- Exit node not approved in the admin console.
- Client platform that does not support exit nodes in the same way (some corporate MDM environments block route overrides).
- You ran `tailscale set --exit-node=` but did not supply the correct node name — check `tailscale status` for the exact name.

---

**7. Overlapping subnets across sites — traffic goes to the wrong site.**

Symptom: you have Site A and Site B both advertising `192.168.1.0/24`. Depending on which route Tailscale picked as primary, you always land on one site even when you want the other.

Fix: use 4via6. Assign each site a unique integer site ID, generate the IPv6 prefix with `tailscale debug via <site-id> <cidr>`, advertise that IPv6 prefix as the subnet route instead, and address devices via the 4via6 IPv6 address or a synthesized MagicDNS name. See [Tailscale 4via6 documentation](https://tailscale.com/docs/features/subnet-routers/4via6-subnets) for the full procedure.

---

**8. Subnet router goes offline and failover takes too long.**

Symptom: your primary subnet router reboots and clients lose access to LAN devices for longer than expected.

Fix: deploy a second subnet router advertising the same CIDR. Tailscale will fail over to the secondary (failover time is up to roughly 15 seconds after the primary goes offline). For faster or geographically-aware failover, investigate regional routing on supported plans.

---

## Terms used

**Subnet router**
A Tailscale node that advertises one or more CIDR ranges to the tailnet, acting as a gateway between the tailnet and a physical network whose devices do not (and may not be able to) run Tailscale. Other tailnet nodes route packets for those CIDRs through the subnet router.

**Advertised route**
A CIDR prefix that a Tailscale node has declared it can forward packets for, via `--advertise-routes`. Advertised routes must be approved before they are distributed to the rest of the tailnet.

**Route approval**
The administrative act of accepting an advertised route in the Tailscale admin console (or via an auto-approver policy in the tailnet policy file). Without approval, an advertised route is invisible to other nodes — a deliberate security gate.

**`--accept-routes`**
A Tailscale client flag that tells the node to install other nodes' advertised subnet routes into its local routing table. Enabled by default on Windows, iOS, Android, and macOS; must be set explicitly on Linux.

**Exit node**
A Tailscale node that advertises the default routes `0.0.0.0/0` and `::/0`, causing clients that select it to route all internet-bound traffic through it. The world sees the exit node's public IP rather than the client's.

**`--advertise-exit-node`**
The flag passed to `tailscale set` on the exit node to declare willingness to serve as an exit node. Still requires admin-console approval before any client can use it.

**`--exit-node`**
The flag passed to `tailscale set` on a *client* to select which exit node to use. Pass an empty value to stop using an exit node.

**IP forwarding**
A Linux kernel capability (`net.ipv4.ip_forward`) that allows the kernel to forward packets between network interfaces rather than only accepting packets addressed to itself. Required on any node acting as a subnet router or exit node.

**Masquerade / source NAT**
A network address translation technique where the subnet router rewrites the source IP of forwarded packets to its own LAN IP. This ensures LAN devices can reply to the router rather than to the unreachable Tailscale IP of the originating client.

**4via6**
A Tailscale feature that encodes an IPv4 address and a site ID into a deterministic IPv6 address, making it possible to unambiguously address devices across multiple sites that share identical IPv4 CIDRs. The name reads "IPv4 via IPv6 routing." Requires Tailscale v1.24+ on the subnet router.

**Site ID**
A small integer (assigned by you) that 4via6 uses to generate unique per-site IPv6 prefixes. There is no central registry; you pick the numbers and must keep them consistent across your tailnet.

**Auto-approver**
A policy construct in the tailnet policy file (`autoApprovers` section) that allows specified users or tags to have their advertised routes automatically approved without manual admin-console action. Useful for CI/CD pipelines and automated infrastructure. Note: auto-approver changes do not retroactively approve previously unapproved routes — you must re-advertise.

**High availability (HA) subnet router**
A configuration where two or more nodes advertise the same subnet routes. Tailscale uses the oldest node as primary and fails over to the next oldest if it goes offline.

**Regional routing**
A Tailscale capability (plan-dependent) where overlapping subnet router advertisements are grouped by geographic region and clients are routed to the nearest healthy router rather than a single global primary.

**`tailscale debug via`**
A Tailscale CLI subcommand used to compute the deterministic IPv6 prefix for a given site ID and IPv4 CIDR, as used by 4via6.

---

## Going deeper

**Tailscale official documentation to read next:**
- [Subnet routers setup guide](https://tailscale.com/docs/features/subnet-routers/how-to/setup) — step-by-step with platform-specific notes.
- [Exit nodes setup guide](https://tailscale.com/docs/features/exit-nodes/how-to/setup) — covers approval, selection, and platform differences.
- [4via6 subnet routers](https://tailscale.com/docs/features/subnet-routers/4via6-subnets) — full procedure for overlapping CIDR disambiguation.
- [Site-to-site networking](https://tailscale.com/docs/features/site-to-site) — connecting two full networks bidirectionally.
- [High availability setup](https://tailscale.com/docs/how-to/set-up-high-availability) — redundant routers and regional routing.
- [Auto-approvers blog post](https://tailscale.com/blog/auto-approvers) — automating route approval for infrastructure pipelines.

**Concepts to deepen from prior lessons:**
- The ACL/grants model from L06 applies here: you can write grant rules that restrict which tailnet nodes are allowed to *use* an approved subnet route or exit node — approval in the admin console is necessary but not always sufficient in a strict policy environment.

**Bridge to Lesson 8:**
Now that you understand how traffic is *routed* through the mesh, the natural next question is: how do peers *find* each other in the first place, especially when they are behind NAT or firewalls? Lesson 8 pulls back the curtain on magicsock — the path-discovery engine — and DERP, the always-available encrypted relay that catches packets when direct paths cannot be opened.
