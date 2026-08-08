# NAT and Firewalls — How Private Networks Meet the Public Internet
> **The stateful edge**: NAT and firewalls together create an asymmetric boundary where outbound traffic flows freely but inbound traffic must earn its passage through prior state or explicit rules.

**Tier:** Advanced  ·  **Lesson handle:** Map a packet's address and port as it crosses a NAT in both directions, then diagnose a "connection times out but only inbound" scenario by reasoning about NAT state and firewall rules — and state the minimal rule or forwarding change that fixes it.

---

## Intuition

Picture a large apartment building with a single street address: 123 Main Street. Inside, there are dozens of units — 1A, 1B, 2A, 2B, and so on. When a resident in 2B orders a pizza, they tell the front desk "I'm expecting a delivery." The front desk buzzes the building's one shared intercom, accepts the delivery, looks at the slip ("for 2B"), and sends it upstairs. The pizza place never learned that the real destination was apartment 2B. All they know is 123 Main Street. When the delivery arrives, it gets routed correctly because the front desk *remembered the outgoing order*.

Now try it the other direction: a stranger walks up to 123 Main Street and says "I want to visit someone in 2B." There's no prior arrangement. The front desk has no record. The visitor is turned away.

That is Network Address Translation (NAT) in one paragraph. The building's shared street address is your public IP. Each apartment is a private host with a private IP. The front desk is your NAT device — a router, a firewall, a cloud gateway. The "remembers the outgoing order" part is the translation table, and the "turned away" part is why inbound connections are the hard direction.

The firewall is the building's security policy layered on top of that. Even if the front desk *could* route inbound traffic to an apartment, the firewall ruleset decides whether that traffic is allowed at all. Together, NAT and stateful firewalls form the edge that every production system sits behind — and understanding this edge is what separates engineers who *guess* at reachability failures from engineers who *diagnose* them.

---

## What's actually happening

### Why NAT exists at all

The IPv4 address space holds roughly 4.3 billion addresses. The internet ran out. NAT was the immediate practical solution: instead of giving every device a globally routable address, you give a whole network a *single* public address and let the NAT device handle translation at the boundary.

This was not the intended long-term fix — IPv6 was. IPv6 has enough addresses that every grain of sand on every beach could have several. But IPv6 adoption is still incomplete decades later, so NAT remains everywhere: home routers, corporate networks, cloud VPCs, Kubernetes pods, container runtimes. Understanding NAT is not optional.

NAT also has a side-effect people came to like: topology hiding. The outside world sees only your public IP, not the internal structure of your network. That is not *security* in a meaningful sense (security by obscurity fails under examination), but it does reduce your attack surface by ensuring that internal hosts are not directly addressable from the internet unless you explicitly arrange it.

### The translation table

The core data structure is the **NAT translation table** (also called the connection tracking table or conntrack table). Each row maps a five-tuple on the private side to a corresponding five-tuple on the public side:

```
Private src IP  | Private src port | Public src IP  | Public src port | Dst IP        | Dst port | Protocol
----------------|------------------|----------------|-----------------|---------------|----------|----------
192.168.1.10    | 54321            | 203.0.113.5    | 41000           | 93.184.216.34 | 443      | TCP
192.168.1.22    | 54321            | 203.0.113.5    | 41001           | 93.184.216.34 | 443      | TCP
192.168.1.10    | 54322            | 203.0.113.5    | 41002           | 8.8.8.8       | 53       | UDP
```

Notice that two different private hosts used the *same* private source port (54321) and the NAT assigned them *different* public source ports (41000 vs 41001). This is the key insight of **Port Address Translation (PAT)**, sometimes called **NAPT** or just "overloaded NAT" — many private endpoints are multiplexed onto one public IP by varying the port. The destination always sees a unique (public IP, port) pair, so it can reply correctly.

### The lifecycle of an outbound packet

Walk through a concrete example. A host at `192.168.1.10` opens a TCP connection to a web server at `93.184.216.34:443`.

**Step 1 — Client sends SYN:**
```
Src: 192.168.1.10:54321  →  Dst: 93.184.216.34:443
```

**Step 2 — NAT intercepts the packet leaving the private network.** It rewrites the source address and port, then records the mapping:
```
Src: 203.0.113.5:41000  →  Dst: 93.184.216.34:443
```
Translation table gains a new row: `192.168.1.10:54321 ↔ 203.0.113.5:41000` for this destination.

**Step 3 — Web server receives the SYN and replies with SYN-ACK:**
```
Src: 93.184.216.34:443  →  Dst: 203.0.113.5:41000
```

**Step 4 — NAT receives the inbound SYN-ACK.** It looks up `Dst: 203.0.113.5:41000` in the translation table. It finds the row. It rewrites the destination:
```
Src: 93.184.216.34:443  →  Dst: 192.168.1.10:54321
```
The packet is delivered to the original client. The client never knew translation happened.

**Step 5 — TCP completes its handshake.** The translation table entry stays alive for the duration of the connection. For TCP, NAT can track the connection state (SYN seen, established, FIN seen). For UDP, it typically uses an idle timeout since UDP has no connection state.

**Step 6 — Connection terminates.** TCP FINs or RSTs cause the entry to be removed quickly. UDP entries expire after an idle period.

### Why inbound connections are the hard direction

Now a remote party tries to initiate a connection *to* `203.0.113.5:8080` (hoping to reach some service on the private network):

```
Src: 198.51.100.42:55000  →  Dst: 203.0.113.5:8080
```

The NAT receives this packet. It looks up `Dst: 203.0.113.5:8080` in the translation table. There is no row — no internal host previously opened a connection that established this mapping. The NAT has no idea which private host (if any) should receive this packet. The packet is dropped.

This is the fundamental asymmetry of NAT: **outbound traffic self-registers in the translation table; inbound traffic finds nothing to match against and disappears silently.**

From the perspective of the external sender, this looks like a timeout, not a rejection. There is no ICMP "host unreachable" or TCP RST (in most configurations). The packet just vanishes. This is why "connection times out" rather than "connection refused" is the signature of a NAT or firewall drop for inbound traffic.

### Port forwarding

The workaround for hosting a service behind NAT is **port forwarding**: you manually pre-populate the translation table (or create a static rule) that says "traffic arriving at `203.0.113.5:8080` should be forwarded to `192.168.1.10:8080`." The router/firewall will then rewrite inbound packets that match this rule and deliver them to the internal host.

This works, but it requires administrative control of the NAT device. You cannot port-forward on someone else's router. This is why applications designed to work behind NAT — video calls, gaming, torrents, VoIP — have to solve this problem a different way.

```bash
# On the NAT device: forward inbound TCP 8080 to 192.168.1.10:8080 internally
iptables -t nat -A PREROUTING -p tcp --dport 8080 -j DNAT --to-destination 192.168.1.10:8080
```

### Hole punching

When two peers are *both* behind NAT and neither controls the NAT device, port forwarding is not available. The technique to establish a direct peer-to-peer connection is **hole punching**.

The basic idea: both peers have a third party they can both reach (a STUN server outside both NATs). Each peer connects to the STUN server, which tells each peer what public address and port the NAT assigned to their outbound connection. The peers then exchange that information and simultaneously send packets to each other's public (IP, port). Because each peer sent a packet *outbound* first, their NAT created a translation table entry. When the other peer's packet arrives, it matches that entry and gets delivered.

Hole punching is clever but fragile. It fails with symmetric NAT (which assigns a different public port for each different destination, so the port the STUN server observes is not the port used for a direct peer-to-peer connection). It requires coordination through a relay if it fails. This is why peer-to-peer software has poor reliability and why WebRTC includes TURN (relay) servers as a fallback.

### Stateful firewalls

A stateful firewall is a separate concern from NAT, though the two often run on the same device. NAT rewrites addresses; a firewall decides *whether to forward a packet at all* based on policy.

A **stateless firewall** (an ACL, or access control list in its simplest form) evaluates each packet independently: "does this packet match a permit or deny rule based on src IP, dst IP, port, and protocol?" It has no memory of previous packets.

A **stateful firewall** tracks the state of connections. When an outbound packet establishes a new connection, the firewall creates a state table entry. When a reply arrives for that connection, the firewall matches it against the state table and permits it — even if there is no explicit inbound allow rule for that port. This is called **connection tracking**, and it is what makes modern firewalls usable: you write rules for traffic you initiate, and return traffic is allowed automatically.

The practical consequence: if your firewall rule is "allow outbound TCP to anywhere on port 443," then when a reply SYN-ACK comes back from a remote HTTPS server, the firewall allows it because it has state for the outgoing SYN. You do not need an explicit inbound rule for port 443. But if a remote party tries to initiate a *new* connection to your public IP on some port, and there is no explicit allow rule for that inbound traffic, the firewall drops it. The connection tracking table has no entry to match.

This is why the mental model is: **the firewall allows return traffic for connections you started; it blocks new inbound connections unless you wrote a rule saying otherwise.**

### Security groups and cloud ACLs

In cloud environments, the equivalent concepts appear under different names:

A **security group** (AWS terminology, widely adopted) is a stateful firewall attached to a resource (an EC2 instance, an RDS database, a load balancer). You write inbound and outbound rules. Because security groups are stateful, return traffic for allowed connections is automatically permitted — you only need to write one-directional rules.

A **network ACL** (NACL in AWS) is a stateless filter attached to a subnet. Because it is stateless, you must write explicit rules for *both* directions: allow inbound traffic *and* allow the outbound return traffic on the ephemeral port range. Forgetting the return rule is a classic mistake that causes connections to hang (the packet gets in, the reply is blocked).

The layering in a cloud VPC typically looks like:

```
Internet → Internet Gateway → Route Table → Network ACL (stateless, subnet-level)
         → Security Group (stateful, instance-level) → Instance
```

Traffic must pass both layers. A packet permitted by the network ACL can still be dropped by a security group, and vice versa.

### Asymmetric reachability: the diagnostic signature

The phrase "you can reach them but they can't reach you" describes asymmetric reachability, and it has a precise cause: the initiating direction works (outbound from you creates NAT state, firewall allows it), but the other direction fails (inbound to you finds no NAT state and hits no explicit permit rule).

Common scenarios:

1. **A server behind NAT with no port forwarding.** You can SSH out from the server; nobody can SSH in. Fix: add a port forward rule on the NAT device, or use an outbound tunnel (the server establishes an outbound SSH connection to a relay, then you connect to the relay).

2. **A cloud instance with a security group that has no inbound rule on port 22.** You can reach the internet from the instance; nobody can reach port 22 on the instance. Fix: add an inbound allow rule for TCP port 22 from your IP (or a bastion host's security group).

3. **A VPN that routes some subnets but not others.** You can reach servers in subnet A but not subnet B, even though both are behind the same gateway. Fix: check the routing table and the firewall rules for subnet B specifically; the VPN split tunnel may not include B's CIDR.

4. **A webhook receiver that works locally but fails in production.** Your service can call the remote API; the remote API cannot call your webhook endpoint. Fix: the webhook endpoint needs a public address, an open inbound rule, and if you're on a laptop, port forwarding or a tunnel tool like ngrok.

---

## The workflow (copy this)

Use this procedure whenever you encounter a "connection times out, but only in one direction" failure.

**1. Confirm the direction of failure precisely.**

```
# From host A, try to reach host B:
curl -v --connect-timeout 5 http://<B-public-ip>:<port>

# From host B, try to reach host A:
curl -v --connect-timeout 5 http://<A-public-ip>:<port>
```

Note whether you get a timeout (packet dropped silently) or a connection refused (packet reaches the OS, but nothing is listening). Timeout means NAT/firewall drop. Refused means the packet arrived but no process is listening.

**2. Identify the NAT boundary for each host.**

```
# On the host, check its own IP:
ip addr show    # Linux
ipconfig        # Windows

# Check what the internet sees as your IP:
curl https://ifconfig.me
```

If the host IP (e.g., `192.168.x.x`, `10.x.x.x`, `172.16-31.x.x`) differs from what the internet sees, you are behind NAT.

**3. Check what is actually listening on the target port.**

```
# On the target host:
ss -tlnp | grep <port>    # Linux
netstat -ano | findstr <port>   # Windows
```

If nothing is listening, the problem is the application, not NAT or firewalls. Fix that first.

**4. Test connectivity from the same machine to rule out routing issues.**

```
# Can the host reach itself on that port?
curl -v http://127.0.0.1:<port>

# Can a machine on the same LAN reach it?
curl -v http://<private-ip>:<port>
```

If LAN access works but internet access fails, the problem is at the NAT boundary or firewall, not the application.

**5. Check firewall rules on the target host.**

```
# Linux (iptables):
iptables -L INPUT -n -v

# Linux (nftables):
nft list ruleset

# Linux (firewalld):
firewall-cmd --list-all

# Cloud: check the security group inbound rules in the console or CLI.
# AWS example:
aws ec2 describe-security-groups --group-ids sg-xxxxxxxx
```

Look for a DENY or missing ACCEPT for the relevant port.

**6. Check NAT / port forwarding configuration.**

```
# On a Linux router acting as NAT:
iptables -t nat -L PREROUTING -n -v

# Cloud: check the internet gateway, load balancer target group, or NAT gateway routing.
```

For a cloud instance receiving inbound traffic: ensure it has a public IP (or Elastic IP), a route from the internet gateway to its subnet, and an inbound security group rule.

**7. Trace the path to find where packets stop.**

```
# Basic reachability:
ping <target-ip>

# Path tracing:
traceroute <target-ip>    # Linux/Mac
tracert <target-ip>       # Windows

# Port-specific reachability:
nc -zv <target-ip> <port>      # Linux
Test-NetConnection <target-ip> -Port <port>   # Windows PowerShell
```

If `traceroute` shows the path dying at a specific hop, that hop is the firewall or NAT boundary.

**8. State the minimal fix.**

Once you know whether the problem is:
- No port forward → add a DNAT rule or static port mapping
- Missing inbound firewall rule → add the minimum-scope allow rule
- No public IP → assign an Elastic IP or equivalent
- Wrong route → fix the route table

Write that rule explicitly before touching anything. Overly broad fixes ("allow all inbound") are a security incident waiting to happen.

---

## Produce the artifact

Below is a worked diagnosis template. Fill in the blanks for your specific scenario.

---

### NAT/Firewall Diagnosis Worksheet

**Symptom:** `[e.g., external users cannot reach port 8443 on our API server; the server can make outbound requests fine]`

**Step 1 — Direction of failure**
- Outbound from target → external: `[works / fails]`
- Inbound from external → target: `[works / fails — timeout or refused?]`

**Step 2 — NAT identification**
- Target host private IP: `___.___.___.___ `
- Public IP seen externally: `___.___.___.___ `
- Behind NAT? `[yes / no]`
- NAT device type: `[home router / cloud NAT gateway / iptables on a VM / etc.]`

**Step 3 — Listener check**
- Command run: `ss -tlnp | grep 8443`
- Output: `[paste here]`
- Is the process listening? `[yes / no]`

**Step 4 — LAN/local reachability**
- From same host: `curl http://127.0.0.1:8443` → `[result]`
- From same subnet: `curl http://[private-ip]:8443` → `[result]`

**Step 5 — Firewall rules**
- Inbound rule for port 8443 exists? `[yes / no]`
- Rule text or screenshot: `[paste here]`

**Step 6 — NAT/port forward**
- Port forward for 8443 → `[private-ip]:8443` configured? `[yes / no]`
- Rule text: `[paste here]`

**Step 7 — Traceroute**
- Last hop before timeout: `[IP or * * *]`
- Interpretation: `[firewall drops at hop N / never leaves LAN / reaches target]`

**Root cause:**
`[e.g., Security group sg-abc123 has no inbound rule for TCP 8443. The instance is listening and reachable from the LAN.]`

**Minimal fix:**
`[e.g., Add inbound rule: TCP 8443, source 0.0.0.0/0 (or restrict to known IPs). No port forwarding change needed — this is a cloud instance with a public IP and an IGW route.]`

---

### Concrete NAT translation trace

Work through this example until it is mechanical:

**Setup:**
- Private host: `192.168.0.5`, ephemeral port `52000`
- NAT public IP: `198.51.100.10`
- NAT assigns public port: `39500`
- Remote server: `203.0.113.77`, port `80`

**Outbound packet (leaving private network):**

| Field | Before NAT | After NAT |
|-------|-----------|-----------|
| Src IP | 192.168.0.5 | 198.51.100.10 |
| Src Port | 52000 | 39500 |
| Dst IP | 203.0.113.77 | 203.0.113.77 |
| Dst Port | 80 | 80 |

**Translation table entry created:**
`192.168.0.5:52000 ↔ 198.51.100.10:39500 [dst: 203.0.113.77:80] TCP`

**Inbound reply packet (returning from remote server):**

| Field | Arriving at NAT | After NAT rewrites |
|-------|----------------|-------------------|
| Src IP | 203.0.113.77 | 203.0.113.77 |
| Src Port | 80 | 80 |
| Dst IP | 198.51.100.10 | 192.168.0.5 |
| Dst Port | 39500 | 52000 |

NAT looks up `Dst: 198.51.100.10:39500` → finds the entry → rewrites Dst to `192.168.0.5:52000` → delivers to private host.

Now attempt an unsolicited inbound connection from `104.18.0.1:62000` → `198.51.100.10:8080`:
- NAT looks up `Dst: 198.51.100.10:8080` → no entry → **dropped**.

---

## Pitfalls

### 1. Confusing "connection refused" with "connection timed out"

**Mistake:** Treating both as "the service is down."

**Reality:** "Refused" (TCP RST) means the packet reached the operating system and nothing is listening — the network path is fine. "Timed out" means the packet never reached a process that could respond — NAT dropped it, a firewall swallowed it, or the routing is broken. Start your diagnosis in completely different places.

**Fix:** Check the error message carefully. Refused → check `ss -tlnp`. Timed out → check NAT and firewall rules.

---

### 2. Forgetting that UDP NAT entries expire

**Mistake:** A UDP-based service (DNS, game servers, VoIP) stops receiving responses after a period of idle time, but the application is still "connected."

**Reality:** UDP has no connection state. NAT devices assign a timeout to UDP translation table entries and remove them after idle. If your UDP flow goes quiet for longer than the NAT's idle timeout (commonly anywhere from 30 seconds to a few minutes — check your device's documentation for the actual value), the entry is removed. The next packet from the remote side finds no entry and is dropped.

**Fix:** Implement application-level keepalives for long-lived UDP sessions. Send a heartbeat packet frequently enough to refresh the NAT entry before it expires.

---

### 3. Writing a firewall rule that's too broad to be meaningful

**Mistake:** Adding `allow all inbound from 0.0.0.0/0` to make a service reachable.

**Reality:** This exposes every port to the entire internet. It "fixes" the immediate problem but creates a much larger one.

**Fix:** Write the minimum-scope rule: specific port, specific protocol, specific source IP range if known. If you must allow broad source IPs (a public API), at least restrict it to the specific port the service listens on.

---

### 4. NAT hairpinning (loopback) — reaching your own public IP from inside

**Mistake:** You configure a service, give clients your public IP to connect to, then test from inside your own network — and it fails. You conclude the service is broken.

**Reality:** Many home routers and some cloud setups do not support NAT hairpinning (also called NAT loopback). Traffic from inside the network going to the public IP is not reflected back through the NAT — instead it gets sent toward the internet gateway and dropped. Clients outside the NAT can reach it fine.

**Fix:** Test from outside the NAT (a VPS, a mobile connection, a friend's machine). Inside the network, use the private IP or an internal DNS record instead of the public IP.

---

### 5. Stateless NACLs require bidirectional rules

**Mistake:** In a cloud VPC, you add a NACL inbound rule to allow TCP port 443 but forget to add an outbound rule for the ephemeral port range. Connections hang.

**Reality:** Network ACLs are stateless. The inbound SYN is allowed. The server responds on the client's ephemeral port (some high-numbered port in the range your OS uses — check your OS documentation for the exact range). If there is no outbound NACL rule permitting that port range, the response is dropped.

**Fix:** When using NACLs, add both the inbound rule for the service port *and* an outbound rule permitting the ephemeral port range. Prefer security groups for most instance-level filtering since they are stateful and simpler to reason about. Use NACLs for subnet-level coarse filtering only.

---

### 6. Expecting symmetric NAT to cooperate with hole punching

**Mistake:** You implement UDP hole punching and it works in testing but fails for a fraction of users in production.

**Reality:** Some NAT devices use **symmetric NAT**, which assigns a different public port for each unique (src IP, src port, dst IP, dst port) tuple. The port your STUN server observes for one destination is not the port you will use for a direct peer connection to a different destination. Hole punching fails in this case.

**Fix:** Fall back to a TURN relay server for symmetric NAT cases. WebRTC's ICE framework handles this automatically if you configure TURN. For custom protocols, detect symmetric NAT via STUN and switch to relay mode.

---

### 7. Assuming a private IP is unreachable from the internet

**Mistake:** "It's a private IP, so it's safe — no one can reach it directly."

**Reality:** If the host is on a misconfigured network (e.g., a cloud instance where the route table incorrectly routes to a private subnet from the internet), or if there is an inadvertent VPN or peering that connects your private network to another, traffic can arrive that you did not expect. NAT provides topology hiding but is not a substitute for firewall rules.

**Fix:** Apply firewall rules regardless of whether you believe a host is "reachable." Defense in depth means the host's own firewall should be correct even if you assume the border firewall is working.

---

## Terms used

**NAT (Network Address Translation):** The process of rewriting IP addresses (and typically ports) in packet headers as packets cross a boundary, allowing many private hosts to share a single public IP.

**PAT / NAPT (Port Address Translation / Network Address Port Translation):** The specific form of NAT that multiplexes many private endpoints onto one public IP by assigning unique public port numbers. Colloquially called "NAT" in most contexts.

**Translation table (conntrack table):** The in-memory table on the NAT device that records active address/port mappings. Entries are created by outbound packets and removed on connection termination or idle timeout.

**Port forwarding (DNAT — Destination NAT):** A static rule that pre-populates the translation table, directing inbound traffic arriving at a specific public (IP, port) to a specific private (IP, port), enabling inbound connections to hosted services.

**SNAT (Source NAT):** Rewriting the source address of a packet. Typical outbound NAT is SNAT — the private source is rewritten to the public IP.

**DNAT (Destination NAT):** Rewriting the destination address of a packet. Port forwarding and load balancers use DNAT — the public destination is rewritten to a private backend.

**Stateful firewall:** A firewall that tracks connection state and automatically permits return traffic for connections that were allowed outbound. Contrast with stateless ACLs.

**Connection tracking:** The mechanism inside a stateful firewall or NAT device that associates packets with established flows and uses that association to make forwarding decisions.

**Security group:** A stateful, instance-level firewall in cloud environments (e.g., AWS) with inbound and outbound rules. Return traffic for permitted connections is automatically allowed.

**Network ACL (NACL):** A stateless, subnet-level access control list in cloud environments. Requires explicit rules for both directions of traffic.

**Hole punching:** A technique by which two peers behind separate NATs establish a direct connection by simultaneously sending packets to each other's public (IP, port), causing each NAT to create an entry that permits the other's traffic.

**STUN (Session Traversal Utilities for NAT):** A protocol that lets a host discover what public (IP, port) its NAT assigns to a given outbound connection, used as a prerequisite to hole punching.

**TURN (Traversal Using Relays around NAT):** A relay protocol used when hole punching fails. Both peers connect outbound to the TURN server, which forwards traffic between them.

**ICE (Interactive Connectivity Establishment):** A framework (used in WebRTC) that tries multiple connection paths — direct, hole-punched, and relayed via TURN — and uses the best one that works.

**Symmetric NAT:** A NAT behavior where a unique public port is assigned per (src IP, src port, dst IP, dst port) tuple, making hole punching unreliable because the observable port depends on the destination.

**Hairpinning / NAT loopback:** The ability of a NAT device to accept traffic from an internal host destined for the NAT's own public IP and route it back to an internal destination. Not universally supported.

**Ephemeral port range:** The range of high-numbered ports an OS uses as source ports for outbound connections. The exact range varies by operating system; check your OS documentation. Also relevant to NACL return traffic rules in stateless configurations.

**Asymmetric reachability:** A situation where traffic flows in one direction but not the other — typically because the outbound direction created NAT state or matched a firewall rule, but the inbound direction did not.

---

## Going deeper

**Understand what happens when you have multiple NAT layers.** Cloud-hosted containers often have three levels of NAT: the container runtime (bridge NAT), the VM's VPC networking, and an internet-facing load balancer. Each layer has its own address rewriting and its own state table. When a connection fails, determining *which* layer is responsible requires knowing the address space at each hop. Draw a diagram with the IP at each boundary — this skill composes directly with what you built in L02 (subnets and CIDR).

**Read RFC 4787** (NAT Behavioral Requirements for Unicast UDP) to understand the taxonomy of NAT behaviors (endpoint-independent, address-dependent, address-and-port-dependent) and why hole punching works against some but not others. It is more accessible than most RFCs.

**Practice with `iptables -t nat -L -n -v` on a Linux system.** The NAT table shows you the actual PREROUTING (DNAT, port forward) and POSTROUTING (SNAT, masquerade) rules that implement translation. Reading these rules in the raw form makes every high-level abstraction (cloud NAT gateways, Docker bridge networking, Kubernetes NodePort services) transparent.

**Study CGNAT (Carrier-Grade NAT).** Your ISP may be performing a second layer of NAT between your public-facing router and the actual internet, assigning your household an IP that is itself within a shared address block. This breaks port forwarding and hole punching at the ISP layer. It is increasingly common as IPv4 scarcity deepens.

**Next rung — L08: Load Balancers, Proxies, and CDNs.** Once you can reason about a packet crossing a NAT boundary, the next puzzle is what happens when requests are intercepted by intermediaries *before* reaching your application: load balancers rewrite destination addresses just like DNAT, CDN edge nodes terminate connections far from your origin, and reverse proxies change the apparent source of the client. The debugging puzzles there are the natural extension of the asymmetric-reachability reasoning you built here.
