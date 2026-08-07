# Network-Level Security You Should Be Conscious Of

> The access layer decides who can knock on the door. Network-level defence decides how many doors exist, and what's behind each one when a stolen key opens it.

**Tier:** Advanced
**Lesson handle:** L07-network-level-defence

## TL;DR

- The database should never be reachable from the public internet, full stop — not "protected by a strong password," not reachable at all, from anywhere except the specific hosts that need it.
- Segmentation is what turns "one leaked credential" into "one leaked credential to one narrow thing" instead of "one leaked credential to everything."
- Defence in depth is a property of the whole system, not a single control — it's the reason a compromised host isn't a compromised company.
- Egress control (what a host can call *out* to) matters as much as ingress — most real breaches move data out, not just credentials in.
- This is the layer everyone quietly agrees is "beyond scope for now" — right up until an incident, when the first question from someone senior is "was the DB routable from the internet, and what could that box reach?"
- VPN-as-perimeter ("connect to the VPN, then you're trusted") is obsolete as a security model, though a lot of "zero trust" rollouts secretly still have one.
- None of this requires an enterprise platform team. A `pg_hba.conf` line, a `ufw` rule, and a private network toggle on your droplet get you real segmentation today.

## Intuition

Picture two buildings that both got broken into.

Building one is an open-plan office: one door, no interior walls, and every desk drawer unlocked. Once the intruder is inside, they have the whole building — filing cabinets, server closet, the CEO's laptop, all of it, instantly, with zero additional effort.

Building two is a bank branch: the public lobby is one room. Behind it is a locked door to the back office. Behind *that* is a vault with its own separate lock, on its own separate alarm circuit, that doesn't share a key with anything else in the building. Getting into the lobby buys the intruder... the lobby. Every additional room costs additional, unrelated effort, and every door they open sets off its own alarm.

Access-layer discipline (L01–L06) is about who gets handed a key to the front door, and for how long. Network-level defence is about *how many doors are behind the front door*, and whether the vault has its own lock. You can have flawless identity and JIT access at the front door and still be building one inside, if every host on your network can freely reach every other host and every database is listening on `0.0.0.0`.

The uncomfortable truth this lesson exists to fix: most engineers — Ben included, by his own instinct as someone who owns his boxes — design for "can I reach it when I need to," not "can anything else reach it that shouldn't." Those are different design questions, and only one of them gets asked by default.

## What's actually happening

### The three questions defence in depth answers

Every network-level control on this page is really answering one of three questions:

1. **Who can start a connection to this thing at all?** (segmentation / ingress control)
2. **Where does this thing sit, such that "who" even includes the public internet by default?** (private vs. public networking)
3. **If this thing is compromised, what can it reach next?** (egress control / blast radius)

Question 3 is the one nobody asks until the incident. A compromised web server that can freely call out to your database, your internal admin API, and the wider internet is a launchpad. A compromised web server that can only reach the one database it's supposed to talk to, on one port, and can't make arbitrary outbound connections, is a dead end for the attacker — expensive, containable, boring. Boring is the goal.

### Segmentation: not one network, several

A flat network — every service able to reach every other service — is the default state of "spin up a few servers and connect them." Segmentation means deliberately breaking that default:

- **Public tier**: things the internet is allowed to touch directly (a load balancer, a reverse proxy, maybe a web server on 80/443).
- **Private/application tier**: your app servers, workers, internal APIs. Reachable from the public tier and from each other as needed, *not* reachable directly from the internet.
- **Data tier**: the database, caches, message queues, secrets stores. Reachable *only* from the specific application-tier hosts that legitimately need it. Never from the public tier directly, never from the internet.

The rule of thumb the source teaching is circling: **the database should not be reachable from the internet at all.** Not "protected by a password that's hard to guess" — not reachable. If a port isn't open to a network path, there's no password to guess, no CVE to exploit, no connection to attempt. This is the cheapest, highest-leverage control on this entire page, and it's binary: either the data tier has a public IP with an open port, or it doesn't.

At company scale this is VPCs (AWS), VNets (Azure), or equivalent — subnets with route tables and security groups/NSGs that encode exactly this tiering. At Ben's scale, this is a private network between his droplet and anything else that needs to talk to it, with `ufw` or the cloud firewall closing every port that doesn't have a named, current reason to be open.

### Private networking: the data tier shouldn't have a public IP problem to begin with

Segmentation via firewall rules is good. Segmentation via "this host doesn't have a routable public address for that service at all" is better, because it removes an entire class of misconfiguration risk (a firewall rule that gets accidentally loosened, a security group edited in a hurry during an incident and never tightened back).

Concretely: bind the database to `localhost` or to a private-network interface only — never to `0.0.0.0` on the public interface. DigitalOcean, AWS, and Azure all offer a private networking layer (VPC/VNet, or DO's private network) specifically so that a database can have an address other machines on the same private network can reach, without ever holding a publicly routable address at all. If it has no public address, there's no port to scan from the internet, no matter what the firewall rules say.

### Egress control: the forgotten half

Ingress rules get attention because "can someone get in" is the intuitive fear. Egress rules — "what can this host call out to" — get skipped because it doesn't feel like an attack surface. It is one. A web server compromised via an application vulnerability doesn't need an open inbound port to do damage; it needs to be able to reach the database (to exfiltrate data), reach the internet (to exfiltrate data to an attacker-controlled endpoint), or reach other internal services (to move laterally). Restricting egress — allowing outbound connections only to the specific hosts/ports a service actually needs, and denying everything else by default — means a compromised host can't freely become a data-exfiltration or lateral-movement platform even if the initial compromise succeeds.

This is genuinely the layer most likely to be "beyond scope" for a small team, and honestly, tight egress control at true internet scale (arbitrary destination allow-listing, DNS-level egress filtering) probably is more than a solo engineer needs today. But being *conscious* of it — knowing your droplet can currently reach anything on the internet from any process, and knowing that's a choice rather than a law of nature — is the actual ask of this lesson. You don't have to build the full control. You have to stop being surprised it exists.

### Why VPN-as-perimeter is obsolete

The classic model: connect to the corporate VPN, and once connected, the network trusts you — you can reach internal services the way an employee sitting in the office could. The security decision is made once, at connection time, based on network location: "you're inside the tunnel, therefore you're inside the trust boundary."

This fails for reasons that are now well understood rather than theoretical:

- **A stolen VPN credential is a stolen trust boundary.** Phishing or credential-stuffing the VPN gets an attacker the same network position a legitimate employee has — full lateral reach, no further checks.
- **It's a location decision, not an identity or posture decision.** It doesn't ask who you are beyond the login, or whether your device is patched, or what you're actually trying to reach — it asks "are you inside the tunnel," and stops there.
- **Once inside, movement is often unrestricted.** A flat internal network behind a VPN means the same "one door, no interior walls" problem — an attacker who gets the tunnel gets the building.

The replacement model — the one L04's identity-aware proxies (Teleport, Cloudflare Access, Tailscale, BeyondCorp-style zero trust) implement — makes the trust decision *per request*, based on identity, device posture, and the specific resource being reached, not "which network segment is this packet coming from." There's no broad tunnel to compromise because there's no broad tunnel.

**The honest caveat, because false certainty is worse than a gap:** a lot of real-world "zero trust" rollouts still smuggle in network-trust-zone thinking. A device that authenticates once and then gets a long-lived session with broad reach across "trusted" internal ranges has recreated the VPN model with a fresh name on it. "Zero trust" is sometimes genuine per-request, per-resource brokering — and sometimes it's incremental hardening wearing a marketing label. Worth checking which one you actually have, including on your own setup: does your Tailscale ACL grant broad subnet-level reach, or does it name specific hosts and ports? The label doesn't answer the question; the ACL does.

### Why this is the layer that surfaces at 3am

This is the honest framing worth sitting with: application security, access-layer discipline, and secrets management all get attention because they show up in code review, in onboarding docs, in the tools people use daily. Network-level segmentation shows up in a Terraform file or a cloud console someone configured once, possibly years ago, and then nobody touches again because it isn't broken.

Until an incident. The night something is compromised, the questions from whoever's running the incident are blunt and specific: *Was the database routable from the internet? What could the compromised host reach — internally, and out to the internet? Is this contained to one box, or could it have moved?* If nobody can answer those quickly, the incident takes longer, the blast-radius estimate is a guess, and "we don't actually know what that host could reach" becomes the finding that lands in the post-mortem. This is expected knowledge precisely because it's invisible until the one night it isn't.

```mermaid
flowchart TB
    Internet["Public Internet"]
    subgraph Public["Public tier"]
        LB["Load balancer / reverse proxy<br/>ports 80/443 only"]
    end
    subgraph App["Application tier — private network"]
        App1["App server / API"]
        App2["Worker"]
    end
    subgraph Data["Data tier — private network, no public IP"]
        DB[("Database<br/>bound to localhost/private iface")]
        Cache[("Cache / queue")]
    end

    Internet -->|"443 only"| LB
    LB -->|"private net"| App1
    LB -->|"private net"| App2
    App1 -->|"named port, allow-listed"| DB
    App2 -->|"named port, allow-listed"| Cache
    App1 -.->|"BLOCKED by default egress"| Internet
    Internet -.->|"BLOCKED — no route, no open port"| DB

    style DB fill:#4a2020,stroke:#c0392b
    style Cache fill:#4a2020,stroke:#c0392b
```
*Each tier is a door behind a door: the internet reaches only the load balancer, the data tier has no public address at all, and even a compromised app server has no free path back out to the internet.*

## The workflow (copy this)

This is the concrete, repeatable version of "harden the network path," scaled to what one engineer can actually execute against a droplet, a managed database, or a cloud VPC.

1. **Inventory every listening port on every host.**
   ```bash
   # on the host itself
   sudo ss -tulpn
   ```
   Anything listening on `0.0.0.0` (all interfaces) that isn't your reverse proxy on 80/443 is a candidate to fix.

2. **Prove what's reachable from the outside — don't trust the config, test the network.**
   ```bash
   # from a DIFFERENT machine, not the host itself
   nc -zv <public-ip> 5432        # postgres
   nc -zv <public-ip> 3306        # mysql
   nc -zv <public-ip> 6379        # redis
   ```
   `Connection refused` or a timeout is what you want. `succeeded` means that port is reachable from wherever you ran this — if that's the internet, stop and fix it before doing anything else.

3. **Bind the database to a private interface or localhost, not the public one.** For Postgres, `postgresql.conf`:
   ```
   listen_addresses = 'localhost'        # if app is on the same host
   # or, on a private network interface:
   listen_addresses = '10.x.x.x'         # the private-network IP, never the public one
   ```
   And restrict who can even attempt auth once connected, in `pg_hba.conf`:
   ```
   # host    database  user  address          method
   host      myapp     app   10.x.x.0/24      scram-sha-256
   ```
   No entry for `0.0.0.0/0`. If it's not in the file, it can't authenticate, full stop.

4. **Close the port at the firewall too — defence in depth means this isn't either/or.**
   ```bash
   sudo ufw default deny incoming
   sudo ufw allow 22/tcp                 # or better: only via Tailscale/tunnel, see L04
   sudo ufw allow 80/tcp
   sudo ufw allow 443/tcp
   sudo ufw deny 5432/tcp                # explicit, not just "not allowed"
   sudo ufw enable
   sudo ufw status verbose
   ```
   A binding fix and a firewall rule doing the same job isn't redundant — it's two independent things that both have to fail before the port is actually reachable.

5. **If using a managed database (RDS, Cloud SQL, DO Managed Databases), turn off public access explicitly and use its private-networking / VPC-peering option instead of a public endpoint + IP allow-list.** An IP allow-list on a public endpoint is still a public endpoint — it's a smaller door, not a private one.

6. **Re-run step 2 from the outside to confirm the fix actually took.** Don't declare victory on the config change alone — prove the network state, not the intent.

7. **Check egress, at least once, consciously.** From the app server:
   ```bash
   curl -m 3 https://example.com && echo "outbound internet: OPEN"
   ```
   If that succeeds and you didn't expect your app server to need arbitrary outbound internet access, that's a live finding, not a null result. You don't have to fix it today — you have to know it's true.

## Produce the artifact

Build a **one-page network segmentation diagram** for your own stack (droplet, tunnels, and any managed services) that a security reviewer — or you, at 3am during an incident — could read in under a minute. It needs three things the mermaid diagram above models: tiers, what's allowed to cross each boundary, and what's explicitly blocked. For each host/service in your stack, write down:

- **Public or private address?** (if public, why does it need to be)
- **What can reach it, from where, on what port?**
- **What can it reach outbound, and is that intentional or just "whatever wasn't blocked"?**

Then run the reachability test in step 2 above against every "private" thing on that diagram and paste the actual command output next to each one. A diagram that says "private" and a `nc` result that says `succeeded` is a diagram that's wrong, and you want to find that out on a quiet afternoon, not during an incident.

## Pitfalls

- **"It's got a strong password, so it's fine to be public."** The tell: describing exposure in terms of authentication strength instead of reachability. A strong password stops a guessing attack; it does nothing about a vulnerability in the database software itself, a misconfigured auth method, or a leaked credential from an unrelated breach. Reachability is the first control, not the last resort.
- **IP allow-listing mistaken for private networking.** The tell: a database with a public endpoint and a firewall rule listing "trusted" IPs. Office IPs and home IPs change, get spoofed less often than people assume is guaranteed, and the endpoint is still, technically, on the public internet. This is a smaller door, not a locked one.
- **Segmenting the network but leaving egress wide open.** The tell: every ingress rule has been reasoned about, but every host can still reach anywhere outbound with no comment about why. This is the half of defence in depth that gets skipped because it doesn't feel like "letting someone in" — but exfiltration and lateral movement both use egress paths, not ingress ones.
- **One firewall rule as the only control.** The tell: "the security group blocks it, we're good." A single misconfigured rule, one edited-in-a-hurry-during-an-incident change, and the sole control is gone. Defence in depth means the binding, the firewall, and the network topology all have to fail together, not just one of the three.
- **Treating "beyond scope for now" as "handled."** The tell: nobody can answer "was the DB routable" without going and checking. Being conscious of the gap and explicitly deferring it is fine; assuming it's fine because nobody's raised it is not the same thing, and the difference only becomes visible during an incident.
- **Confusing "zero trust" branding with an actual per-request trust model.** The tell: a device authenticates once and then has broad reach across an internal IP range for the rest of the session. That's VPN-as-perimeter with a rebrand. Ask what decision gets made on each individual connection attempt, not just at login.

## Common misconception

> "We use a VPN / we're on a private cloud network, so the database being reachable from other internal services is fine — it's all inside our trust boundary anyway."

Being inside a network boundary answers *whether traffic is routable*, not *whether it should be trusted*. The whole point of segmentation is that "internal" isn't one trust level — the app tier and the data tier are both "internal" to the company and still shouldn't default to full mutual reachability. A compromised internal host is exactly the scenario segmentation and egress control exist for; if "internal" were an automatic trust boundary, this lesson wouldn't need to exist.

> "This is infrastructure-team stuff — a solo engineer or small team can't reasonably do network segmentation."

A `ufw` rule, a `listen_addresses` config line, and toggling private networking on in a cloud console are all things one engineer does in an afternoon on a single droplet. The full enterprise version (VPCs, NACLs, egress proxies with allow-lists) is more machinery than a solo project needs today — but "the database isn't reachable from the internet" is not an enterprise-scale problem, it's a one-line config problem available at any scale.

## Check yourself

<details><summary>Your production database has a public IP and a firewall rule allow-listing your office's static IP and nothing else. Is this equivalent to private networking? Why or why not?</summary>

No. The database still has a public, internet-routable address — the allow-list narrows who can *attempt* a connection, but the endpoint itself is still exposed to internet-facing scanning, DNS enumeration, and any future misconfiguration or bypass of that single rule. Private networking removes the public address entirely, which is a stronger and simpler guarantee: there's no public route to attack in the first place, independent of any rule.
</details>

<details><summary>Why does egress control matter if an attacker already has to compromise a host to use it — isn't the compromise itself the real problem?</summary>

The compromise is the entry point, but egress control determines the blast radius after that entry point is used. A compromised host that can only reach the one database it's authorized for, on one port, with no free outbound internet access, is a contained incident. The same compromised host with unrestricted egress can exfiltrate data to an attacker-controlled server, reach other internal services it has no business touching, and turn a single vulnerability into a company-wide breach. Ingress control decides if the door opens; egress control decides how much the intruder can carry out once it does.
</details>

<details><summary>What's the concrete, testable difference between "we believe the database isn't publicly reachable" and actually knowing it isn't?</summary>

Belief is reading the config and reasoning it should be fine. Knowing is running a connection attempt from a machine outside the private network — `nc -zv <public-ip> <port>` or equivalent — and getting a refusal or timeout, then documenting that result. Config describes intent; a network probe describes the actual current state, and only the second one is admissible evidence during an incident review.
</details>

<details><summary>A teammate says "we're zero trust, we use a VPN with per-app access rules." What's the follow-up question that tells you whether this is real per-request trust or VPN-as-perimeter with new branding?</summary>

"Once a device is connected, does every subsequent request to a different internal resource get its own identity/posture check, or does the initial connection grant standing reach across a range of internal resources for the rest of the session?" If it's the latter, the trust decision is still being made once, at connection time, based on network position — the defining flaw of VPN-as-perimeter — regardless of what the product is called.
</details>

<details><summary>Your app server currently has unrestricted outbound internet access and you haven't restricted it. Is that automatically a finding you must fix today?</summary>

Not necessarily — for a solo project or small team, full egress allow-listing is often genuinely more machinery than the risk currently justifies, and the lesson explicitly says so. What's not optional is *knowing* it's true and having made that a conscious, named tradeoff rather than an unexamined default. The failure mode this lesson targets is being surprised by the answer during an incident, not the mere existence of an open egress policy.
</details>

## Terms used

- Segmentation → ../dictionary.md
- Blast radius → ../dictionary.md
- Ingress / egress → ../dictionary.md
- Private networking / VPC → ../dictionary.md
- Defence in depth → ../dictionary.md
- Zero trust → ../dictionary.md
- Trust boundary → ../dictionary.md

## Going deeper

- [`../../defense-in-depth/_index.md`](../../defense-in-depth/_index.md) — the general principle this lesson applies specifically to the network path to production.
- [`../../networking/_index.md`](../../networking/_index.md) — the underlying networking fundamentals (routing, interfaces, ports) this lesson assumes.
- [`../../tailscale/_index.md`](../../tailscale/_index.md) — a concrete tool for replacing "VPN-as-perimeter" with per-device, per-ACL private reachability.
- [`../../threat-modeling/_index.md`](../../threat-modeling/_index.md) — how to reason systematically about what a compromised host could reach, before an incident forces the question.
- Sibling lesson [`./L04-the-access-layer.md`](./L04-the-access-layer.md) — the identity-aware proxy model that replaces VPN-as-perimeter for *human* access; this lesson is about the network topology underneath that access.
- Sibling lesson [`./L08-audit-attribution-proof.md`](./L08-audit-attribution-proof.md) — proving who reached what, complementary to this lesson's proving what *could* be reached.
