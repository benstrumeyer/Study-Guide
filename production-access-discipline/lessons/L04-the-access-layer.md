# The Access Layer — One Seam to Harden

> Production doesn't have a thousand doors. It has one seam — the path a human takes to reach it — and that seam is the highest-leverage thing you will ever secure.

**Tier:** Intermediate
**Lesson handle:** `production-access-discipline/lessons/L04-the-access-layer.md`

## TL;DR

- The "access layer" is the answer to one question: *how does a human's keystroke get from their laptop to a production process?* Everything else in this guide — identity, credentials, audit — rides on top of it.
- The old answer was a bastion: one hardened box everyone SSHs through. It works, but it's a permanent tax — patching, key rotation, bolted-on logging, HA nobody tested — paid forever.
- The current answer is an identity-aware access plane: a proxy that authenticates you per-connection, issues a short-lived credential, brokers the session, and records it — with no standing network path at all.
- Real tools doing this today: Teleport, HashiCorp Boundary, AWS SSM Session Manager, Azure Bastion (Premium adds native recording), Cloudflare Access/WARP, Tailscale SSH.
- You don't need all of them. You need exactly one seam, hardened once, that every privileged path funnels through — and nothing that goes around it.
- The worked example in this lesson: close inbound port 22 on Ben's droplet entirely and reach it only through Tailscale or a Cloudflare tunnel.
- The tell that you've done this right: if someone asks "how would I SSH into prod from a coffee shop laptop with no VPN," the honest answer is "you can't, and that's the point."

## Intuition

Think about how a bank vault actually works. The vault door itself is almost incidental — steel is steel, any welder can make it thick. What actually protects the money is the *path* to the door: one entrance, a mantrap, a camera that's always rolling, a log book, a guard who checks your badge against a list that gets updated the day you're fired. Nobody worries about someone tunneling in through the wall, because the walls aren't the interesting attack surface — the front path is, and it's the thing that's been engineered to death.

Now compare that to how most engineers, including one who runs his own droplet, actually reach production: an SSH key sits in `~/.ssh/`, the security group allows port 22 from anywhere, and the "access control" is "you know the password, or your key is in `authorized_keys`." There's no mantrap. There's no guard. There's a hole in the wall with your name loosely associated with it.

The access layer is the mantrap. It's the one seam between "person with a laptop" and "process running in production," and the entire discipline of this lesson is: **stop thinking about protecting the vault, and start thinking about hardening the one door everyone has to walk through to get to it.** Do that once, correctly, and you get years of leverage from it — every other control (identity, short-lived creds, audit) attaches to that seam instead of being reinvented per-system.

## What's actually happening

### The bastion pattern, and why it's now considered legacy

A classic bastion (jump host) is a single hardened server, usually with a public IP, that sits between the internet and a private network. You SSH into the bastion, then SSH again from the bastion into the actual target. It solved a real problem: instead of every production host having an open port to the world, only one host does.

But a bastion gives you a **hop**, not an **identity**. Everyone routes through the same box, often through the same handful of shared or per-team keys. When something goes wrong, the audit trail says "traffic passed through the bastion at 03:14" — not "Ben ran `DROP TABLE` at 03:14." You've moved the exposed surface from many hosts to one host, but you haven't changed *what the box knows about who did what*.

And a bastion is not free to own. It's a permanent, ongoing tax:

- **Patching** — it's an internet-facing host running SSH; every CVE in `openssh-server` is now your emergency.
- **Key rotation** — someone leaves the team, and now you're auditing every key that might reach the bastion, plus every key the bastion's own users might have propagated onward.
- **Bolted-on session logging** — bastions don't record sessions natively. Ops teams wrap `script`, or a shell profile that tees to a log file, or a syslog forwarder someone configured once in 2019 that may or may not still be running.
- **Untested HA** — the bastion becomes a single point of failure for *all* production access, and because it's "just a jump box," nobody load-tested its failover the way they load-tested the app.

None of this is imaginary risk. It's the literal, mundane, weekly cost of owning that box — and it buys you a hop, not an identity.

### The paradigm shift: brokered, identity-aware access

The current model — sometimes called an identity-aware proxy, sometimes a "zero trust access plane" — inverts the bastion's logic. Instead of "reach a trusted network location, then you're in," it's "prove who you are at the moment of connection, get a bounded, short-lived credential scoped to exactly this session, and have every keystroke attributable to you specifically."

Concretely, this means:

- **No standing network path.** There is no open port 22 waiting for a connection. The proxy initiates an outbound tunnel from inside your network to the broker; nothing has to be reachable from the internet.
- **Per-identity, not per-host, authentication.** You authenticate to the broker (often via your existing SSO), and the broker decides, per request, whether *you* — not "whoever holds this SSH key" — can reach *that* target.
- **Short-lived certificates instead of static keys.** The broker issues a certificate valid for minutes to hours, signed by an internal CA the target hosts trust. No key to steal that still works next week.
- **Native session recording.** Because the proxy is in the path of every connection, it can record terminal sessions and log commands without a bolted-on wrapper script that someone has to remember exists.

This is the same shift covered from the credential angle in [L05](./L05-short-lived-everything.md) and from the "who is this, really" angle in [L03](./L03-identity-before-access.md) — this lesson is specifically about *where the connection physically goes*.

### The tool landscape (name them accurately, pick one)

You do not need to evaluate all of these for a one-person droplet. You need to recognize what each actually is so that at company scale you can pick the right one instead of cargo-culting whichever tool a blog post mentioned.

- **Teleport** — an identity-based access proxy covering SSH, Kubernetes, databases, web apps, and RDP through one unified plane. Built on the BeyondCorp model: all traffic is routed through a proxy that authenticates and authorizes per connection. It issues short-lived certificates instead of static keys, and gives you unified session recording and command-level audit logs across every protocol it fronts — one place to look, not one log format per tool.
- **HashiCorp Boundary** — an open-source, identity-based session broker. It's less of a single do-everything platform and more of a composable piece: pair it with Vault, and Vault issues the ephemeral, dynamic credential (a database password, a cloud role) while Boundary brokers the *session* that uses it. The philosophy is principle-of-least-privilege by default, with no persistent network exposure to the target.
- **AWS Systems Manager (SSM) Session Manager** — agent-based, passwordless access to EC2 instances with no open inbound ports required at all. It's tightly coupled to AWS IAM and CloudTrail, which is exactly its strength if you're all-in on AWS and exactly its weakness if you're multi-cloud or hybrid — it doesn't help you reach a droplet or an on-prem box.
- **Azure Bastion** — a PaaS jump-host-as-a-service: you reach RDP/SSH into Azure VMs without those VMs ever having a public IP. Worth naming honestly: the **Premium SKU** adds native session recording, written to a storage account. That's Microsoft's answer to "bolted-on logging is a pain" — build recording into the managed bastion-as-a-service rather than eliminate the bastion concept. It's still fundamentally a hop, just one Azure operates and patches for you.
- **Cloudflare Access / WARP** — clientless, reverse-proxy zero-trust access for web apps (Access), plus the WARP client for non-HTTP protocols — SSH, RDP, VNC, databases — over TCP/UDP. `cloudflared` tunnels default to QUIC/HTTP3 now. This is the one most directly usable by a solo engineer with a droplet, and it's the one in the worked example below.
- **Tailscale SSH** — a mesh VPN over WireGuard with a policy engine on top. Tailscale SSH (a paid-tier feature) gives you identity-based SSH with zero key management: no `authorized_keys` file at all, ACLs on the tailnet decide who can reach what, and every device on the tailnet already has strong identity via the coordination server's auth. It's the lowest-friction option for a small setup, and it's the other half of the worked example.

None of these eliminate the need to think — Teleport and Boundary are real operational commitments; Cloudflare Access and Tailscale SSH are close to "free lunch" at small scale. The point isn't "adopt Teleport." The point is: **know what category you're choosing from, and choose deliberately instead of defaulting to an open port because it was already there.**

```mermaid
flowchart LR
    subgraph Legacy["Bastion pattern"]
        A1[Engineer laptop] -->|SSH: shared key| B1[Bastion host<br/>public IP, port 22 open]
        B1 -->|SSH: shared key| C1[Production host]
    end
    subgraph Current["Identity-aware access plane"]
        A2[Engineer laptop] -->|SSO auth| B2[Access broker<br/>Teleport / Boundary / Cloudflare / Tailscale]
        B2 -->|short-lived cert, per-identity| C2[Production host<br/>no open inbound port]
        B2 -.->|session recorded| D2[Audit log]
    end
```
*Caption: same destination, but the bastion gives you a hop through shared trust; the access plane gives you a per-identity, recorded, revocable session with no standing network path.*

## The workflow (copy this)

This is the sequence for moving one host — Ben's droplet — from "SSH open to the world" to "no inbound SSH port at all, reachable only through a brokered path." Two options are shown: Tailscale SSH (simplest) and a Cloudflare tunnel (works even for people who don't have Tailscale in the mix).

### Option A — Tailscale SSH

```bash
# 1. Install Tailscale on the droplet and bring it up
curl -fsSL https://tailscale.com/install.sh | sh
sudo tailscale up --ssh

# 2. Confirm the droplet is on your tailnet
tailscale status

# 3. From your laptop, connect through the tailnet — not the public IP
tailscale ssh deploy@app-01

# 4. Only after step 3 works: close the public SSH port entirely
sudo ufw deny 22/tcp
sudo ufw reload

# 5. Verify the closure from OUTSIDE the tailnet (e.g. phone hotspot, not on tailnet)
nc -zv -w3 203.0.113.42 22   # should time out / refuse, not connect
```

### Option B — Cloudflare Tunnel

```bash
# 1. Install cloudflared on the droplet
curl -L https://pkg.cloudflare.com/cloudflare-main.gpg | sudo gpg --dearmor -o /usr/share/keyrings/cloudflare-main.gpg
echo "deb [signed-by=/usr/share/keyrings/cloudflare-main.gpg] https://pkg.cloudflare.com/cloudflared $(lsb_release -cs) main" | sudo tee /etc/apt/sources.list.d/cloudflared.list
sudo apt-get update && sudo apt-get install cloudflared

# 2. Authenticate and create a named tunnel
cloudflared tunnel login
cloudflared tunnel create droplet-ssh

# 3. Route SSH through Cloudflare Access instead of an open port
#    (config.yml maps the tunnel to localhost:22 on the droplet — never a public port)
cloudflared tunnel route dns droplet-ssh ssh.app-01.example.com

# 4. Run it as a service so it survives reboot
sudo cloudflared service install
sudo systemctl enable --now cloudflared

# 5. From your laptop, connect through the Access-gated hostname, authenticated via SSO
cloudflared access ssh --hostname ssh.app-01.example.com

# 6. Only after step 5 works: close the public SSH port entirely
sudo ufw deny 22/tcp
sudo ufw reload
```

The order matters in both options: **prove the brokered path works before you remove the old one.** Removing port 22 first, then debugging the tunnel while locked out, is how people end up filing a support ticket with their own cloud provider to regain access to their own box.

## Produce the artifact

Build the actual access diagram for your own systems — not Ben's droplet, yours (or Ben's, if you're following along verbatim). It should show every path a human currently takes to reach a production process, then the same diagram after this lesson's change.

1. List every current path: laptop → droplet (SSH, what port, what key), laptop → any cloud console (what auth), laptop → database (what connection string, from where).
2. For each path, mark it **standing** (always open) or **brokered** (requires an active session through a proxy).
3. Redraw the diagram with every standing path converted to brokered, and note next to each which tool from the landscape above is doing the brokering.
4. Keep this diagram — [L10](./L10-designing-the-regime.md) asks you to turn it into a one-page access policy, and this is the artifact that policy is written against.

```mermaid
flowchart TD
    L[Laptop] --> T{Access broker}
    T -->|Tailscale ACL check| D[Droplet: no port 22 open]
    T -->|Cloudflare Access policy| W[Internal web tools]
    T -->|role assumption| C[Cloud console]
    D --> R[Recorded session]
    W --> R
    C --> R
```
*Caption: one broker, three destinations, one place every session gets recorded — the shape you're aiming for.*

## Pitfalls

- **Standing up a bastion and calling it done.** A bastion with a shared key and no session recording is the exact anti-pattern this lesson names — you've added a hop, not identity. **The tell:** if you can't say whose laptop initiated a specific bastion session without cross-referencing a separate key inventory, you built a hop.
- **Removing the open port before the new path is proven.** **The tell:** you're SSHing to your own droplet's IP from your phone's hotspot to check if it's *really* locked out, discover it is, and realize your only way back in is the DigitalOcean web console — which is itself an unaudited side door you forgot to close.
- **Treating the access broker as a network device instead of an identity device.** If the "authentication" at your access plane is still just "is this device on the VPN," you've rebuilt the bastion with better branding. **The tell:** the broker's logs answer "which network segment" instead of "which named human."
- **Multiple undocumented ways in.** A tunnel for normal work, plus a leftover open port "just in case," plus a cloud provider's web console that nobody remembered still has password auth enabled. **The tell:** you can't answer, off the top of your head, "how many ways total can someone reach this host" — if you have to go check, that's the honest answer to whether you have an access layer or a pile of habits.
- **Picking a heavyweight tool (Teleport, Boundary) for a one-person setup out of resume-driven anxiety.** **The tell:** you're spending more hours operating the access broker than you spend operating the thing it protects. At Ben's scale, Tailscale SSH or a Cloudflare tunnel *is* the correctly-sized answer — see [L10](./L10-designing-the-regime.md) for how this changes with team size.
- **Forgetting the tunnel/agent is itself privileged software.** `cloudflared` and `tailscaled` run with meaningful permissions on the box; they need the same patching discipline you'd have given a bastion, just less of it, and concentrated in one well-maintained binary instead of your whole OpenSSH stack facing the internet.

## Common misconception

> "If I'm SSHing through a bastion, I'm not SSHing straight into prod, so I'm fine."

A bastion changes *where* the exposed port lives, not *whether* the connection carries an identity, expires, or gets recorded. If the bastion uses a shared key, has no session logging, and the SSH hop from bastion to target is still a static key in `authorized_keys`, you've relocated the red flag from [L02](./L02-red-flags-catalogued.md), not resolved it. The question was never "does traffic pass through an intermediate host" — it's "can I attribute this exact session to one named person, was the credential that authorized it short-lived, and was the session recorded." A bastion can be built to answer yes to all three. Most aren't. Don't credit yourself for the hop; credit yourself for the identity, the expiry, and the recording — same standard this lesson holds Teleport, Boundary, Cloudflare Access, and Tailscale SSH to.

## Check yourself

<details>
<summary>1. What's the structural difference between a bastion and an identity-aware access proxy — not "one has a firewall and one doesn't," the actual mechanism?</summary>

A bastion authenticates you once, at the network boundary, and then trusts whatever comes from that IP/session for however long it lasts — the audit trail shows a location, not necessarily a person. An identity-aware proxy authenticates and authorizes *per connection*, brokered against your actual identity (usually via SSO), and issues a short-lived, scoped credential for that specific session — the audit trail shows who, not just where traffic passed through.
</details>

<details>
<summary>2. Name the four ongoing costs of running a classic bastion.</summary>

Patching (it's an internet-facing SSH box), key rotation (revoking access means auditing every key that could reach it), bolted-on session logging (recording isn't native, someone wired up a wrapper script), and untested high availability (it's a single point of failure for all prod access, and its failover was probably never load-tested).
</details>

<details>
<summary>3. Why does Azure Bastion Premium's native session recording matter as a data point in this lesson?</summary>

Because it shows the industry's two honest answers to "bolted-on logging is a pain": eliminate the bastion concept (Teleport, Boundary, Tailscale SSH — broker per-identity, no standing hop) or build recording natively into the managed bastion-as-a-service (Azure). Both are legitimate; what's not legitimate is a self-managed bastion with logging duct-taped on by a shell script someone wrote once.
</details>

<details>
<summary>4. Why must the new brokered path be proven working before the old standing path (e.g., open port 22) is removed?</summary>

Because the failure mode of doing it in the wrong order is total lockout with no way back in except an out-of-band console (cloud provider web console, IPMI, physical access) that is itself an unaudited side door — exactly the kind of undocumented access path this lesson is trying to eliminate, now reintroduced as your emergency recovery plan.
</details>

<details>
<summary>5. Is Teleport strictly "better" than Tailscale SSH? What determines the right choice?</summary>

No — they solve overlapping problems at different scales and different operational cost. Tailscale SSH is close to zero-maintenance and fits a solo engineer or small team perfectly. Teleport is a fuller platform (SSH, Kubernetes, databases, web apps, RDP, unified recording) that earns its operational weight once you have enough surface area and enough people that a single unified audit plane matters more than minimal upkeep. The right choice is proportional to org size and surface area — the same theme [L10](./L10-designing-the-regime.md) closes the guide on.
</details>

<details>
<summary>6. What does it mean that "network-location trust" and "identity-based trust" are different things, using the VPN-as-perimeter example?</summary>

A classic VPN answers one binary question — are you on the network or not — and then trusts everything from an in-network IP the same way, regardless of who's actually typing. Identity-based access asks who you are and what you're specifically allowed to touch, at the moment of the request, independent of which network segment you happen to be routing from. See [L07](./L07-network-level-defence.md) for why VPN-as-perimeter is now considered an outdated model on its own.
</details>

## Terms used

- Bastion host / jump host → [../dictionary.md](../dictionary.md)
- Identity-aware proxy → [../dictionary.md](../dictionary.md)
- Zero trust → [../dictionary.md](../dictionary.md)
- SSH certificate authority → [../dictionary.md](../dictionary.md)
- Session recording → [../dictionary.md](../dictionary.md)
- BeyondCorp → [../dictionary.md](../dictionary.md)
- Standing access → [../dictionary.md](../dictionary.md)

## Going deeper

- [L03 — Identity Before Access](./L03-identity-before-access.md) — why every session the access layer brokers must resolve to a named human, not a shared credential.
- [L05 — Short-Lived Everything](./L05-short-lived-everything.md) — the credential half of this lesson's mechanism: SSH CAs, dynamic secrets, and TTLs.
- [L07 — Network-Level Security You Should Be Conscious Of](./L07-network-level-defence.md) — why VPN-as-perimeter is obsolete and what defence in depth adds underneath the access layer.
- [L08 — Audit, Attribution, and Proving It](./L08-audit-attribution-proof.md) — what happens to the sessions this lesson's brokers record, and what a real access review looks like.
- [L10 — Designing the Regime](./L10-designing-the-regime.md) — how the tool choice in this lesson scales (or doesn't) from a solo droplet to a real org.
- [../../tailscale/_index.md](../../tailscale/_index.md) — deeper Tailscale mechanics beyond the SSH feature used here.
- [../../networking/_index.md](../../networking/_index.md) — the network fundamentals underneath tunnels, proxies, and closed ports.
- [../../secrets-management/_index.md](../../secrets-management/_index.md) — where the short-lived certificates and dynamic credentials this lesson's brokers issue actually get stored and handled.
