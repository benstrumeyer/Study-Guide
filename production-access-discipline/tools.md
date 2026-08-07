# Tools of Production Access Discipline

This is the toolbox that hardens the *path* to production, not the app running there. It maps onto the lesson
spine: [L04](./lessons/L04-the-access-layer.md) covers the seam (bastions vs. identity-aware proxies), [L05](./lessons/L05-short-lived-everything.md)
covers ephemeral credentials, [L06](./lessons/L06-jit-and-break-glass.md) covers just-in-time elevation, [L07](./lessons/L07-network-level-defence.md)
covers network segmentation, [L08](./lessons/L08-audit-attribution-proof.md) covers audit and recording, and [L09](./lessons/L09-operating-without-standing-access.md)
covers routing around standing access entirely. This page is the reference you come back to once you know the
shape of the problem — for the conceptual map, start at [concepts.md](./concepts.md).

For where secrets *live* once you're authorized to read them, see [secrets-management](../secrets-management/_index.md).
This page is about the road to the vault, not the vault.

## Toolbox at a glance

| Tool | For | Right reach | Wrong reach |
|---|---|---|---|
| OpenSSH + CA (step-ca, Vault SSH, Teleport) | Short-lived SSH certs instead of static keys | Any team past ~solo, once `authorized_keys` sprawl starts | A single box you'll never scale — plain key + rotation discipline is fine |
| AWS SSM Session Manager | Passwordless shell into EC2 with zero open inbound ports | AWS-native fleets | Multi-cloud or on-prem — it doesn't travel |
| Azure Bastion (+ Entra PIM) | Managed jump-host-as-a-service into Azure VMs; PIM for time-boxed role elevation | Azure shops wanting native recording without extra tooling | Non-Azure infra; small teams without Entra P2 licensing |
| Teleport | Unified identity-aware proxy for SSH/K8s/DB/RDP/web with built-in session recording | Mixed-protocol fleets wanting one audit trail | A one-droplet solo project — it's a platform, not a patch |
| HashiCorp Boundary | Open-source session broker, pairs with Vault for dynamic secrets | Teams already in the Vault ecosystem wanting no persistent network exposure | Teams with no appetite to run and pair two services |
| Cloudflare Access / WARP + Tunnel | Clientless zero-trust access to web apps, plus WARP for SSH/RDP/DB over private network | Solo/small teams already using Cloudflare, cheap per-seat | Full session recording/replay — Cloudflare doesn't give you that natively |
| Tailscale SSH + ACLs | Identity-based SSH over a WireGuard mesh, no key management | Solo devs and small teams, dev/prod boxes without public exposure | Regulated orgs needing centralized command-level audit logs |
| Cloud IAM role assumption (AWS Identity Center, Azure PIM, GCP short-lived tokens) | Federated, time-boxed access to cloud consoles/APIs instead of standing users | Any cloud account with more than one human touching it | A personal hobby account where nobody else logs in |
| Secret managers as credential brokers (Vault, AWS Secrets Manager, Doppler) | Dynamic DB credentials issued per-session instead of a shared connection string | Any prod DB reachable by more than one engineer | Solo projects where the credential broker is more infra than the thing it protects |
| Session recording / audit tooling (Teleport, Azure Bastion Premium, Boundary events, Guacamole, JumpServer, Pomerium, Warpgate) | Answering "who ran what, when" after the fact | Anywhere compliance, customers, or incident response will ask that question | Bolting a script wrapper onto a bastion and calling it audit — it rots |
| Read replicas + read-only consoles | Human investigation without primary-DB blast radius | Any "just let me look at the data" request | Write-path debugging — a replica can't reproduce write bugs |

## The core tools, deeply

### OpenSSH + certificate authorities

Plain OpenSSH with `authorized_keys` is what most solo engineers run, Ben included. It doesn't fail because SSH is
weak — it fails because a public key dropped into a file is a *standing* credential with no expiry, no per-session
identity, and no clean way to revoke it once it's copied to a second machine. An SSH CA flips the model: the server
trusts a Certificate Authority instead of a list of keys, and a human requests a cert (typically valid **15 minutes
to 8 hours**) after authenticating via SSO/MFA. The cert expires on its own. Offboarding someone is a non-event —
you didn't hand them a key to begin with, so there's nothing to hunt down and delete.

Options that issue these certs: Vault's SSH secrets engine, Smallstep's `step-ca`, or Teleport's built-in CA (see
below). All three follow the same shape — authenticate once centrally, get a short-lived cert, connect, it dies on
its own.

- **Power move**: an offboarded engineer's access is already gone the moment their SSO account is disabled — you
  never touch a server.
- **Blind spot**: someone has to run and protect the CA itself. If the CA's signing key leaks, every cert it ever
  issued (and could issue) is suspect — the CA is now the single point of failure you traded key-sprawl for.

### AWS Systems Manager Session Manager

SSM Session Manager gives you a shell into an EC2 instance with **no open inbound port at all** — no port 22, no
bastion in front of it. The agent on the instance calls out to AWS, IAM decides who's allowed, and the session
is logged to CloudTrail. It's the AWS-native answer to "how do I reach a box without a jump host."

- **Power move**: closing inbound SSH entirely on every instance in the fleet and still being able to get a shell,
  gated purely by IAM policy.
- **Blind spot**: it's AWS-only. The moment you have a box outside AWS — a droplet, an on-prem server, another
  cloud — this tool has nothing to say about it, and teams that lean on it exclusively end up with a second,
  inconsistent access story for everything non-AWS.

### Azure Bastion + Entra PIM

Azure Bastion is jump-host-as-a-service: RDP/SSH into Azure VMs through the browser or a native client, without
giving those VMs public IPs. On its own it's still "a hop through a trusted host" — the improvement Azure made is
the **Premium SKU**, which adds native session recording (video/terminal capture landing in a storage account),
answering the "bolted-on audit logging" complaint without you standing up separate tooling.

Entra Privileged Identity Management (PIM) is the JIT half: instead of a standing admin role, a user holds an
*eligible* role and activates it for a bounded window — MFA, a typed justification, optionally an approver, then
auto-expiry. This needs **Entra ID P2** licensing, which is a real adoption blocker for smaller Azure tenants —
budget for it before promising PIM to a team that doesn't already have P2.

- **Power move**: Premium's native recording means audit and access-brokering live in the same product instead of
  being duct-taped together.
- **Blind spot**: it's still fundamentally a bastion — a hop through a shared host — plus a licensing gate (P2) that
  a lot of orgs discover only after they've already committed to the plan.

### Teleport

Teleport is the closest thing to a single-vendor answer to this entire guide: an identity-aware proxy in front of
SSH, Kubernetes, databases, RDP, and web apps, built on the BeyondCorp model where *all* traffic — not just some —
routes through the proxy. It issues short-lived certs instead of static keys (so it doubles as your SSH CA), and it
gives you unified session recording and command-level audit logs across every protocol in one place, instead of a
different log format per tool.

- **Power move**: one access-control and audit story across SSH, K8s, DB, and web — no protocol-specific tooling
  to reconcile during an incident review.
- **Blind spot**: it's a platform, not a patch. Standing it up, keeping it patched, and understanding its own
  failure modes is real ongoing work — proportionate for a team with several services and several engineers, not
  for Ben's single droplet today.

### HashiCorp Boundary

Boundary is the open-source, do-it-yourself version of the same idea: a session broker that authenticates and
authorizes per-connection rather than granting network-level trust. Its natural partner is Vault — Vault issues a
dynamic, short-lived credential for the target (a DB password, a cloud token), and Boundary brokers the session
that uses it. The combination means there's often no long-lived secret sitting anywhere to leak in the first place.

- **Power move**: paired with Vault, there's frequently *nothing standing* to audit-leak — the credential is
  minted per-session and dies with it.
- **Blind spot**: less turnkey than Teleport on session replay/recording out of the box — you're assembling a
  system from two open-source pieces rather than buying one integrated product, which is more control and more
  operational surface at the same time.

### Cloudflare Access / WARP

Cloudflare Access is a clientless reverse proxy for web apps — put a login wall (SSO-backed) in front of an
internal dashboard without a VPN. WARP is the client-side half, extending the same identity-aware model to non-HTTP
traffic — SSH, RDP, databases — over Cloudflare's private network. `cloudflared` tunnels default to QUIC/HTTP3 now,
and Cloudflare Zero Trust generally runs cheaper per-seat than the mesh-VPN alternatives, which matters for a solo
dev or small team on a budget.

- **Power move**: a tunnel means the droplet never has an inbound port open to the internet at all — Cloudflare's
  edge is the only thing it dials out to.
- **Blind spot**: no native session recording or command-level audit trail — Access/WARP get you the identity-aware
  *reach*, not the *proof of what happened* once someone's in. Pair it with something else if audit is a
  requirement, not just access control.

### Tailscale SSH + ACLs

Tailscale builds a WireGuard mesh where every device gets an identity, and ACLs (a JSON/HCL policy file) decide who
can reach what. Tailscale SSH (paid tier) goes further — it brokers the SSH session itself using tailnet identity,
so there's no `authorized_keys` file to manage on either end. This is the tool Ben most plausibly already half-uses,
and it's a strong fit for a solo dev or small team wanting identity-based access without running a CA or a proxy
platform.

- **Power move**: SSH access becomes an ACL entry, not a key on disk — revoking a device from the tailnet revokes
  its SSH reach in the same motion.
- **Blind spot**: no centralized command-level audit log comparable to Teleport or Boundary — good for reach
  control, thin for "prove what they ran at 3am."

### Cloud IAM role assumption

The pattern across AWS, Azure, and GCP in 2026 is the same: stop creating long-lived IAM users/access keys, and
instead federate through SSO (AWS IAM Identity Center, Entra ID, Google Workspace) into *temporary* role
assumption. A long-lived access key is now treated as a compliance liability, not just a risk — it's a static
target that outlives the reason it was created. AWS's own guidance is that non-federated IAM users are acceptable
only for break-glass, tools that genuinely require static keys, or workloads that can't assume roles — everything
else should go through federation.

- **Power move**: "who still has a standing key to this account?" becomes "nobody, by default" — every session is
  freshly assumed and expires.
- **Blind spot**: legacy tools and scripts that were written assuming a static `AWS_ACCESS_KEY_ID` will break or
  need wrapping — migrating off long-lived keys is real refactoring work, not a config flag.

### Secret managers as credential brokers

A secrets manager (Vault, AWS Secrets Manager, Doppler, etc.) is covered in depth in
[secrets-management](../secrets-management/_index.md) for *storage*. The access-layer angle here is narrower:
used well, the secret manager doesn't hand out the production DB password at all — it issues a **dynamic,
short-lived credential** scoped to one session, the same way an SSH CA issues a short-lived cert. The human never
holds the long-lived secret; they hold a broker-issued token that expires.

- **Power move**: a leaked session credential is worthless an hour later — there's no "rotate the password
  everywhere it was copied" scramble because it was never a durable password.
- **Blind spot**: this only works if every consumer actually requests fresh credentials instead of caching one —
  a script that grabs a dynamic credential once and holds it for a week has quietly reinvented the static secret.

### Session recording / audit tooling

Teleport and Boundary bundle this in; Azure Bastion Premium adds it as a paid SKU; and there's a wider open-source
field — Guacamole, JumpServer, Pomerium, Warpgate, Bastillion — each doing some version of terminal replay,
command logging, or connection-level audit events. No single tool here is declared a winner in current practice;
which one fits depends on protocol mix and what you're already running.

- **Power move**: when someone senior asks "who touched prod at 3am and what did they run," the honest answer
  is a query, not a shrug.
- **Blind spot**: recording without *shipping the logs off-box* is nearly as bad as no recording — if the only
  copy lives on the box that got compromised, it's gone or untrusted exactly when you need it. See
  [L08](./lessons/L08-audit-attribution-proof.md) for the off-box requirement.

### Read-replica and query-proxy paths

For human database access specifically, the safe pattern is routing investigation to a **read replica**, never
the primary, and doing it through a **read-only console with a short statement timeout** (roughly 15 seconds is a
commonly cited figure) so a runaway query can't take the replica down either. RDS Proxy and similar connection
proxies do the analogous job for application traffic — pooling and gating connections so nothing gets a raw,
durable credential straight to the primary.

- **Power move**: "I just need to look at the data" stops requiring primary-DB write-path access at all — a
  read-only replica console satisfies almost every ad-hoc investigation.
- **Blind spot**: replicas lag, and they can't reproduce write-path bugs — for anything involving a write, this
  path is honestly insufficient and you need a different, more deliberate route (see
  [L09](./lessons/L09-operating-without-standing-access.md) on runbooks and pipeline-mediated writes).

## Choosing under pressure

You need to reach production right now. What's the sanctioned path?

```mermaid
flowchart TD
    A["Need to reach prod"] --> B{"Is this a read-only\ninvestigation?"}
    B -- "Yes, DB data" --> C["Read-replica console,\nshort statement timeout"]
    B -- "No, need a shell/app access" --> D{"Is there a repeatable\nrunbook or pipeline\nfor this task?"}
    D -- "Yes" --> E["Run it through the\npipeline/runbook — no\nhuman touches prod"]
    D -- "No, genuinely novel" --> F{"Does your access layer\nsupport JIT elevation?"}
    F -- "Yes" --> G["Request time-boxed elevation:\nreason + MFA + auto-expiry"]
    F -- "No JIT available" --> H{"Is this actually an\nincident?"}
    H -- "Yes" --> I["Break-glass: separately\ncredentialed, alerts loudly,\nreviewed after"]
    H -- "No" --> J["Stop. Build the JIT path\nor the runbook first —\nan ad-hoc SSH session\nis the red flag"]
```
*The only two branches that end in a human touching prod directly (`G` and `I`) are bounded, logged, and expire on their own.*

Rules of thumb for picking among the tools above once you're on a legitimate branch:

- **AWS-only fleet, no multi-cloud ambition** → SSM Session Manager for shells, Identity Center for role assumption.
- **Azure-only fleet, already paying for Entra P2** → Bastion Premium + PIM.
- **Mixed protocols (SSH + K8s + DB + web), team growing past a handful of engineers** → Teleport, or Boundary if
  you're already committed to Vault.
- **Solo dev or small team, budget-conscious, already using Cloudflare or want a mesh** → Cloudflare Access/WARP or
  Tailscale SSH — cheap, fast to adopt, thinner on audit than the platform options.
- **Anything touching the primary DB for a human "just checking"** → read replica, always, regardless of which
  access-layer tool got you there.

## Setup that pays rent

What Ben can configure once, this week, on the droplet + Cloudflare + Tailscale stack he already runs — each of
these is the kind of seam the source teaching means by "lock and key around the access layer, you're safe for
years."

**1. Close inbound SSH on the droplet; reach it only via Tailscale.**

```bash
# on the droplet, after Tailscale is installed and the box is on the tailnet
sudo ufw allow in on tailscale0 to any port 22
sudo ufw delete allow 22/tcp    # remove the old public rule
sudo ufw status verbose         # confirm 22 is closed from the public interface
```

**2. Enable Tailscale SSH instead of managing keys by hand.**

```bash
sudo tailscale up --ssh
# ACLs (in the Tailscale admin console policy file) then decide who can reach the droplet:
```
```json
{
  "acls": [
    { "action": "accept", "src": ["autogroup:member"], "dst": ["droplet:22"] }
  ],
  "ssh": [
    { "action": "check", "src": ["autogroup:member"], "dst": ["droplet"], "users": ["ben"] }
  ]
}
```

**3. Kill root/password login; confirm sudo lands in the auth log under a name.**

```bash
sudo sed -i 's/^#*PermitRootLogin.*/PermitRootLogin no/' /etc/ssh/sshd_config
sudo sed -i 's/^#*PasswordAuthentication.*/PasswordAuthentication no/' /etc/ssh/sshd_config
sudo systemctl restart sshd
# after a real sudo action, confirm it's attributable:
grep sudo /var/log/auth.log | tail -5
```

**4. Bind the database to localhost/private networking only, and prove it from outside.**

```bash
# postgresql.conf: listen_addresses = 'localhost'
# then from a machine OUTSIDE the tailnet/private network:
nc -zv <droplet-public-ip> 5432   # should time out / refuse — proves the DB isn't internet-reachable
```

**5. Ship auth and sudo logs off-box so a compromised droplet can't erase its own history.**

```bash
# minimal viable off-box shipping: a small cron pushing logs to object storage or a
# log-drain endpoint you control elsewhere — the point is the copy doesn't live only
# on the box that might get popped
0 * * * * tar czf - /var/log/auth.log | curl -s -T - https://your-log-drain/upload
```

**6. Route the Cloudflare tunnel through named config instead of an ad-hoc quick tunnel.**

```bash
cloudflared tunnel create droplet-prod
cloudflared tunnel route dns droplet-prod internal.example.com
# then run it as a systemd service so it's not tied to a terminal session:
sudo systemctl enable --now cloudflared
```

**7. Set up a break-glass path that's separate from daily identity.**

For a solo setup this is simple and cheap: a second, independently-credentialed way in (a hardware key held
offline, or a separate account with no SSO linkage) that you only ever use if Tailscale/Cloudflare/SSO itself is
the thing that's broken — and that pings you (ntfy, a webhook) the moment it's used, so "break glass" never
happens silently. See [tailscale](../tailscale/_index.md) for tailnet-specific hardening and
[networking](../networking/_index.md) for the general segmentation background this setup leans on.

## See also

- [../../secrets-management/_index.md](../secrets-management/_index.md) — where credentials live once you're authorized to read them
- [../../environments/_index.md](../environments/_index.md) — what "production" means as an environment, distinct from how you reach it
- [../../processes/safe-change/_index.md](../processes/safe-change/_index.md) — changing production safely once you're there
- [../../threat-modeling/_index.md](../threat-modeling/_index.md) — reasoning about what an attacker does with a compromised access path
- [../../networking/_index.md](../networking/_index.md) — segmentation and private networking fundamentals behind L07
- [../../tailscale/_index.md](../tailscale/_index.md) — deeper Tailscale ACL and mesh-networking detail
- [./concepts.md](./concepts.md) — the conceptual map this toolbox implements
- [./lessons/L04-the-access-layer.md](./lessons/L04-the-access-layer.md) — bastions vs. identity-aware proxies, worked in full
- [./lessons/L07-network-level-defence.md](./lessons/L07-network-level-defence.md) — the segmentation half of this toolbox
