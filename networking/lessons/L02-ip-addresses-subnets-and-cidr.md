# Addresses, Subnets, and CIDR — How Machines Are Located
> **Where am I, and is that other machine next door?**: IP addresses are not magic strings — they encode location, and the prefix tells you who is "local."

**Tier:** Beginner  ·  **Lesson handle:** Given an address and a CIDR prefix, compute the network address, broadcast address, usable host range, and host count by hand; then explain why two given addresses are or are not on the same subnet and what that implies for whether traffic hits the default gateway.

---

## Intuition

Think about how postal addresses work. Your address has a country, a state, a city, a street, and then a house number. Every piece except the house number describes the *neighborhood* — the chunk of geography a letter carrier has to navigate to reach your block. Only once the carrier is on the right block does the house number matter.

IP addresses work exactly the same way. Every IPv4 address is split into two parts:

- **Network portion** — the neighborhood. Every machine on the same local network shares this prefix.
- **Host portion** — the house number. This is what distinguishes individual machines inside the neighborhood.

The *subnet mask* (or its shorthand, the CIDR prefix) is the rule that tells you where the split happens. `192.168.1.42/24` says: "the first 24 bits are the neighborhood; the last 8 bits are the house number." Every machine with an address starting `192.168.1.` is your neighbor — you can shout across the street. Any address that *doesn't* share that prefix is somewhere else, and your letter has to go through the post office (the default gateway) to get there.

This one idea — *same prefix means local, different prefix means gateway* — is the key that unlocks routing, NAT, firewalls, and almost every other networking concept in later rungs. Everything else in this lesson is just making that idea precise.

---

## What's Actually Happening

### IPv4 Addresses Under the Hood

An IPv4 address is 32 bits. We write it in **dotted-quad** notation because humans find four decimal numbers easier to read than 32 binary digits:

```
192      .168      .1        .42
11000000  10101000  00000001  00101010
```

Each octet (group of 8 bits) can hold values from 0 to 255. That gives us just under 4.3 billion possible addresses — a number that seemed enormous in 1981 and turned out to be nowhere near enough, which is why IPv6 exists.

### The Subnet Mask

A subnet mask is also 32 bits. It is always a contiguous block of 1s followed by a contiguous block of 0s:

```
255.255.255.0
11111111  11111111  11111111  00000000
```

The 1s mark the *network portion*. The 0s mark the *host portion*. To find out which network an address belongs to, you binary-AND the address with the mask:

```
Address:  11000000 10101000 00000001 00101010   (192.168.1.42)
Mask:     11111111 11111111 11111111 00000000   (255.255.255.0)
AND:      11000000 10101000 00000001 00000000   (192.168.1.0)
```

The result, `192.168.1.0`, is the **network address** — the canonical identifier of this subnet. It is not assigned to any machine; it names the network itself.

### CIDR Notation

Writing `255.255.255.0` every time is verbose. CIDR (Classless Inter-Domain Routing) shortens it: just count the 1s.

```
255.255.255.0   →  /24   (24 ones)
255.255.0.0     →  /16   (16 ones)
255.255.255.128 →  /25   (25 ones)
255.255.255.192 →  /26   (26 ones)
```

So `192.168.1.42/24` is a complete, compact statement: "this host has IP 192.168.1.42, and the first 24 bits identify the network."

### What You Can Derive from an Address + Prefix

Given `192.168.1.42/24`, you can compute four things without any external tool:

**1. Network address** — AND the address with the mask. The host bits become all 0s.
`192.168.1.0`

**2. Broadcast address** — OR the network address with the inverted mask (all 1s in the host portion).
`192.168.1.255`

**3. Usable host range** — everything between the network address and the broadcast address, exclusive.
`192.168.1.1` through `192.168.1.254`

**4. Host count** — 2^(host bits) − 2. The subtracted 2 are the network address and the broadcast address. For /24: 2^8 − 2 = 254.

### Prefix Length, Host Bits, and Scale

The relationship between prefix length and network size is worth memorizing:

| CIDR | Mask | Host bits | Usable hosts |
|------|------|-----------|--------------|
| /8   | 255.0.0.0 | 24 | ~16.7 million |
| /16  | 255.255.0.0 | 16 | ~65,000 |
| /24  | 255.255.255.0 | 8 | 254 |
| /25  | 255.255.255.128 | 7 | 126 |
| /26  | 255.255.255.192 | 6 | 62 |
| /30  | 255.255.255.252 | 2 | 2 |
| /32  | 255.255.255.255 | 0 | 1 (single host) |

A /30 with only 2 usable addresses is the classic choice for a point-to-point link between two routers — you need one address per end and nothing else. A /32 addresses exactly one machine, often used in routing rules to mean "this specific host, no wider."

### The "Same Subnet" Test

Two addresses are on the same subnet if and only if, when you AND each of them with the same mask, you get the same network address.

```
Is 192.168.1.42 on the same /24 as 192.168.1.200?

192.168.1.42  AND 255.255.255.0 = 192.168.1.0  ✓
192.168.1.200 AND 255.255.255.0 = 192.168.1.0  ✓

Same network. Traffic is local.

Is 192.168.1.42 on the same /24 as 192.168.2.1?

192.168.1.42 AND 255.255.255.0 = 192.168.1.0
192.168.2.1  AND 255.255.255.0 = 192.168.2.0

Different networks. Traffic goes to the gateway.
```

### What "Local" Actually Means

When two machines are on the same subnet, the sending machine can reach the destination by sending an Ethernet frame directly — it uses ARP (Address Resolution Protocol) to ask "who has IP 192.168.1.200?" and the destination answers with its MAC address. No router is involved.

When the destination is on a *different* subnet, the sender has no way to directly address it at Layer 2. Instead it sends the packet to its **default gateway** — the router at the edge of the local network — which figures out where to send it next. The gateway is always an address inside the local subnet (otherwise the sender couldn't reach it either).

This is the practical meaning of "same subnet vs. different subnet": it determines whether traffic flows across a switch (fast, direct, Layer 2) or exits through a router (slower, involves routing decisions, Layer 3).

### Special Address Ranges

Not all addresses are usable on the public internet. Several blocks have reserved meanings:

**Private ranges (RFC 1918) — never routed on the public internet:**
- `10.0.0.0/8` — a single enormous class A block; common in data centers
- `172.16.0.0/12` — covers `172.16.x.x` through `172.31.x.x`
- `192.168.0.0/16` — the most familiar range; home routers default to `192.168.1.x` or `192.168.0.x`

These ranges are free for anyone to use internally. Your laptop and your neighbor's laptop can both be `192.168.1.42` with no conflict, because those addresses never leave either person's private network.

**Loopback — `127.0.0.0/8`:**
Traffic sent to any address in this block stays inside the machine. `127.0.0.1` is the canonical address; `localhost` typically resolves here. A server listening on `127.0.0.1:8080` is reachable only from the same machine — nothing from the network can touch it.

**Link-local — `169.254.0.0/16`:**
When a machine fails to get an address from DHCP, it self-assigns an address from this range. If you ever see a `169.254.x.x` address on a machine that should have a real one, DHCP has failed. This range is also used by cloud providers for internal metadata services (the famous `169.254.169.254` endpoint that lets a VM discover instance metadata).

**Documentation ranges:**
`192.0.2.0/24`, `198.51.100.0/24`, and `203.0.113.0/24` are reserved for use in examples and documentation (like this lesson). They will never be routed on the real internet.

### IPv6 Addresses — A Brief Introduction

IPv6 expands the address space from 32 bits to 128 bits, written in **colon-hex** notation: eight groups of four hex digits.

```
2001:0db8:85a3:0000:0000:8a2e:0370:7334
```

Leading zeros in each group can be omitted, and one contiguous run of all-zero groups can be collapsed to `::`:

```
2001:db8:85a3::8a2e:370:7334
```

The same network/host split applies: `2001:db8::/32` means the first 32 bits identify the network, and the remaining 96 bits identify the host. Home networks typically get a `/64` prefix from their ISP, giving every house 2^64 host addresses — more than the entire IPv4 internet.

Special IPv6 addresses worth knowing:
- `::1` — loopback (equivalent to `127.0.0.1`)
- `fe80::/10` — link-local (equivalent to `169.254.0.0/16`)
- `fc00::/7` — unique local (equivalent to RFC 1918 private ranges)

IPv6 is increasingly common in production infrastructure and cloud environments. The subnetting logic is identical to IPv4 — only the notation changes.

### Address vs. Route

A critical distinction that trips up many beginners: **an IP address tells you who a machine is; a route tells you how to reach it.**

A machine can have an address and still be completely unreachable if:
- No route exists telling any router how to forward packets toward it
- A firewall drops the traffic before it arrives
- NAT is hiding the machine behind a different address (covered in rung 7)

When you ping a host and get no response, the first question is: is this an address problem (the address doesn't exist or isn't configured) or a route/firewall problem (the address exists but packets can't get there)? The distinction matters enormously for diagnosis. Rung 10 covers the full debugging workflow, but the vocabulary you need to ask that question clearly starts here.

### How Routing Decisions Are Made

Every machine — not just routers — has a routing table. You can view it with `ip route` on Linux or `route print` on Windows. A routing table is a list of rules in priority order:

```
Destination        Gateway          Interface
192.168.1.0/24     (direct)         eth0
0.0.0.0/0          192.168.1.1      eth0
```

When your machine wants to send a packet to `8.8.8.8` (Google's DNS server), it walks the table:
1. Does `8.8.8.8` match `192.168.1.0/24`? No — `8.8.8.8` ANDed with `/24` gives `8.8.8.0`, not `192.168.1.0`.
2. Does `8.8.8.8` match `0.0.0.0/0`? Yes — every address matches the "default route" (`0.0.0.0/0` is a /0 prefix, meaning zero bits must match).
3. Send to gateway `192.168.1.1`, which knows what to do next.

The default route (`0.0.0.0/0`) is the "if nothing else matches, send it here" rule. The gateway at the other end of that route is what people mean when they say "default gateway."

More-specific routes always win over less-specific ones. A /24 beats a /16 which beats a /0. This **longest-prefix match** rule is how routers select the right path when multiple routes could apply.

---

## The Workflow (Copy This)

Use this procedure every time you need to reason about whether two machines are on the same network, or when configuring a new machine.

**Step 1 — Write the address and prefix in binary.**

Start with the dotted-quad, convert each octet to 8 binary digits, and lay them out in one 32-bit row.

```
192.168.10.5/26

192 = 11000000
168 = 10101000
10  = 00001010
5   = 00000101

Full binary: 11000000 10101000 00001010 00000101
```

**Step 2 — Draw the split.**

The prefix (`/26` here) tells you where the network portion ends. Mark bit 26.

```
11000000 10101000 00001010 00|000101
                             ^-- bit 26 split
Network: 11000000 10101000 00001010 00
Host:    000101
```

**Step 3 — Compute the network address.**

Take the network portion as-is, set all host bits to 0.

```
11000000 10101000 00001010 00000000
= 192.168.10.0
```

**Step 4 — Compute the broadcast address.**

Take the network portion as-is, set all host bits to 1.

```
11000000 10101000 00001010 00111111
= 192.168.10.63
```

**Step 5 — State the usable range and count.**

```
Usable:     192.168.10.1  through  192.168.10.62
Host count: 2^6 − 2 = 62
```

**Step 6 — Test a second address for same-subnet membership.**

Is `192.168.10.71` on the same /26?

```
71 = 01000111
Binary: 11000000 10101000 00001010 01000111
                                   ^-- host bits: 01 000111

Network portion of .71: 11000000 10101000 00001010 01
That's different from:  11000000 10101000 00001010 00

Different subnet. Traffic from .5 to .71 goes to the gateway.
```

**Step 7 — Identify the gateway implication.**

If the destination is not on the same subnet, the sender must:
- Have a default route configured
- The gateway address must itself be on the same local subnet as the sender
- Any firewall or NAT between sender and destination must permit the traffic

---

## Produce the Artifact

Work through this example completely by hand, then check each answer.

**Given:** Host address `10.0.4.130/22`

Fill in each blank:

```
Host address:        10.0.4.130
Prefix length:       /22
Subnet mask:         ___.___.___.___ 
  (hint: 22 ones, 10 zeros)

Address in binary:
  10  = ________
  0   = ________
  4   = ________
  130 = ________

Split at bit 22:
  Network bits: ______________________
  Host bits:    __________

Network address:     ___.___.___.___ 
Broadcast address:   ___.___.___.___ 
Usable range:        ___.___.___.___  through  ___.___.___.___
Host count:          2^___ − 2 = ___

Is 10.0.7.1 on the same /22 subnet?
  10.0.7.1 in binary: ________  ________  ________  ________
  Network bits of 10.0.7.1: ______________________
  Match? ___
  Traffic from 10.0.4.130 to 10.0.7.1 goes: (local / gateway) ___

Is 10.0.5.200 on the same /22 subnet?
  Network bits of 10.0.5.200: ______________________
  Match? ___
  Traffic from 10.0.4.130 to 10.0.5.200 goes: (local / gateway) ___
```

**Answers:**

```
Subnet mask:         255.255.252.0
  (22 ones = 11111111 11111111 11111100 00000000)

Address in binary:
  10  = 00001010
  0   = 00000000
  4   = 00000100
  130 = 10000010

Full: 00001010 00000000 00000100 10000010

Split at bit 22:
  Network bits: 00001010 00000000 000001  (first 22 bits)
  Host bits:    00 10000010  (last 10 bits)

Network address:     10.0.4.0
  (host bits zeroed: 00001010 00000000 00000100 00000000)

Broadcast address:   10.0.7.255
  (host bits all 1s: 00001010 00000000 00000111 11111111)

Usable range:        10.0.4.1  through  10.0.7.254
Host count:          2^10 − 2 = 1022

Is 10.0.7.1 on the same /22?
  10.0.7.1 = 00001010 00000000 00000111 00000001
  Network bits: 00001010 00000000 000001  ← same!
  Match? YES
  Traffic goes: local (Layer 2, no gateway needed)

Is 10.0.7.1's network address 10.0.4.0? Let's verify:
  00001010 00000000 00000111 00000001 AND 255.255.252.0
= 00001010 00000000 00000100 00000000
= 10.0.4.0  ✓  (same as the original host's network)

Is 10.0.5.200 on the same /22?
  10.0.5.200 = 00001010 00000000 00000101 11001000
  Network bits: 00001010 00000000 000001  ← same!
  Match? YES
  Traffic goes: local

(Both .5.200 and .7.1 are inside 10.0.4.0–10.0.7.255,
 which is the full /22 block. Only an address outside
 that range — like 10.0.8.1 — would hit the gateway.)
```

---

## Pitfalls

**Pitfall 1: Confusing the network address with the first usable host.**

The network address (`10.0.4.0` in the example above) is not assignable to any machine. The first usable address is `10.0.4.1`. Assigning the network address to a host causes subtle failures — some traffic works, some doesn't — because other machines correctly identify `.0` as the network identifier and treat packets from it as malformed or drop them.

*Fix:* First usable = network address + 1. Last usable = broadcast address − 1.

**Pitfall 2: Subnet mask mismatch between two machines on the "same" network.**

If machine A has `192.168.1.10/24` and machine B has `192.168.1.10/25` (a misconfiguration, but it happens), they compute different subnet sizes. A thinks its network is `192.168.1.0–255`; B thinks its network is `192.168.1.0–127`. A might try to talk to `192.168.1.200` directly (it thinks it's local), while B would send the same traffic to the gateway. The result is one-directional failures and bizarre intermittent behavior.

*Fix:* Verify both the address *and* the mask match what DHCP or your documentation says they should be. On Linux, `ip addr show` reveals both.

**Pitfall 3: Assuming loopback only means `127.0.0.1`.**

The entire `127.0.0.0/8` block is loopback. A service can bind to `127.0.0.2` or `127.1.2.3` and it will still only be accessible locally. This is occasionally used in development to run multiple services that each need to appear on a distinct address.

*Fix:* Treat any `127.x.x.x` address as loopback, not just `127.0.0.1`.

**Pitfall 4: Forgetting that private addresses are not inherently secure.**

`192.168.x.x` is private, but that does not make it inaccessible. Anyone on the same local network — whether that's a home Wi-Fi guest, another VM in a shared cloud VPC, or a compromised machine in the same office — can reach your private address. "Private" means "not routed on the public internet," not "protected."

*Fix:* Use firewall rules to restrict access regardless of whether addresses are private or public.

**Pitfall 5: Treating `169.254.x.x` as a normal address.**

When you see a `169.254.x.x` address assigned to a production machine, that machine has failed to acquire a DHCP lease. It is self-assigning a link-local fallback address and almost certainly cannot reach the internet or your internal services.

*Fix:* Investigate DHCP: is the DHCP server reachable? Is the lease pool exhausted? Is the machine's network interface actually connected?

**Pitfall 6: Confusing /32 with "no network."**

A /32 route or address is sometimes mistaken for a mistake. It is deliberate: it means "exactly this one IP, and no others." You see /32 in routing tables when you want a very specific host route that overrides a broader subnet rule, and you see it in firewall rules when you want to allow or deny exactly one address.

*Fix:* Recognize /32 as intentional precision, not a misconfiguration.

**Pitfall 7: Ignoring that IPv6 follows the same rules.**

The subnet logic is identical in IPv6: prefix bits are network, remaining bits are host. The common stumble is the notation. `fe80::1/64` has a 64-bit network portion and a 64-bit host portion, and you apply the same AND-with-mask reasoning.

*Fix:* When debugging IPv6 connectivity, verify the prefix length is consistent between machines, exactly as you would in IPv4.

---

## Terms Used

**IP address** — A 32-bit (IPv4) or 128-bit (IPv6) number that uniquely identifies a network interface. Written in dotted-quad (IPv4) or colon-hex (IPv6) notation.

**Octet** — One of the four 8-bit groups in an IPv4 dotted-quad address. Each octet ranges from 0 to 255.

**Network portion** — The leading bits of an IP address that identify the subnet. Shared by all machines on the same local network.

**Host portion** — The trailing bits of an IP address that identify an individual machine within its subnet.

**Subnet mask** — A 32-bit number of contiguous 1s followed by contiguous 0s. When ANDed with an IP address, it isolates the network portion.

**CIDR (Classless Inter-Domain Routing)** — A compact notation that appends the prefix length (number of network bits) to an address with a slash: `192.168.1.0/24`.

**Prefix length** — The number of 1-bits in the subnet mask, written after the slash in CIDR notation. A /24 has 24 network bits and 8 host bits.

**Network address** — The address with all host bits set to 0. Names the subnet; not assigned to any host.

**Broadcast address** — The address with all host bits set to 1. A packet sent here is delivered to every host on the subnet; not assigned to any individual host.

**Usable host range** — All addresses between (exclusive) the network address and the broadcast address. These are the addresses assignable to machines.

**Default gateway** — The router address (always within the local subnet) to which a machine sends packets destined for other networks.

**Default route** — The routing table entry `0.0.0.0/0` that matches any destination. Packets go here when no more-specific route applies.

**Longest-prefix match** — The routing rule that prefers the most-specific (longest) matching prefix in the routing table.

**Private address (RFC 1918)** — An address in `10.0.0.0/8`, `172.16.0.0/12`, or `192.168.0.0/16`. These ranges are free for internal use and are never routed on the public internet.

**Loopback** — The `127.0.0.0/8` range (IPv4) or `::1` (IPv6). Traffic sent here stays inside the sending machine.

**Link-local** — `169.254.0.0/16` (IPv4) or `fe80::/10` (IPv6). Self-assigned fallback addresses used when DHCP is unavailable; only meaningful within a single network segment.

**ARP (Address Resolution Protocol)** — The protocol a machine uses to discover the MAC address of another machine that shares its local subnet, so it can send an Ethernet frame directly.

**Dotted-quad** — The human-readable IPv4 notation: four decimal octets separated by periods.

**Colon-hex** — The human-readable IPv6 notation: eight groups of four hex digits separated by colons, with optional abbreviation rules.

---

## Going Deeper

The three threads worth pulling next:

**ARP in detail.** This lesson mentioned that same-subnet traffic uses ARP to resolve MAC addresses. Understanding how ARP tables are built, cached, and poisoned is essential for diagnosing the "I can ping .1 but not .2" class of failures and for understanding a category of network attacks.

**Routing tables and OSPF/BGP.** The routing table on your laptop has two or three entries. A backbone router has millions, built by protocols like OSPF (within a company's network) and BGP (between companies and ISPs). The longest-prefix match rule introduced here is the same rule those routers use — just at enormous scale.

**NAT — why private addresses can reach the internet.** Private addresses are not routable, yet your laptop reaches Google just fine. That gap is bridged by Network Address Translation, which rewrites addresses at the edge of your network. Rung 7 covers NAT in depth; it builds directly on the private-vs-public distinction established here.

**Bridge to rung 3:** Now that you can locate a machine on a network and decide whether traffic is local or gateway-bound, the next question is: once the packet reaches the right machine, which *application* should receive it? That question is answered by the transport layer — specifically TCP and UDP ports — which is exactly what rung 3 covers.
