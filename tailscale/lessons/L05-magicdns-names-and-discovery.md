# MagicDNS: Names Instead of Numbers
> **Human names, zero configuration**: MagicDNS gives every node in your tailnet a stable DNS name automatically, so you never have to memorize a 100.x address again.

**Tier:** Intermediate  ·  **Lesson handle:** Enable MagicDNS, reach a service on another node by name (e.g. `http://myserver`) instead of its 100.x address, then configure a split-DNS rule so a specific internal domain resolves through a chosen nameserver.

---

## Intuition

Picture a city where every building has a street address — but the only way anyone gives directions is by reciting the GPS coordinates. "Meet me at 40.712776, -74.005974." You can get there. It works. But it is exhausting, and the moment the building moves to a new block, every card you ever handed out is wrong.

MagicDNS is the city naming the streets.

The moment you enable it, Tailscale's coordination server assigns a DNS name to every device that joins your tailnet. Your Raspberry Pi becomes `raspberrypi.tailnet-name.ts.net`. Your laptop becomes `macbook.tailnet-name.ts.net`. You can also reach them by short name — just `raspberrypi` — when your device's search domain is set to the tailnet domain. The 100.x address still exists underneath and never changes, but now it is an implementation detail, not something you interact with.

The analogy extends one level further: split DNS is like having a private phone book for internal extensions that only employees can look up. You configure Tailscale to say, "any query for `*.corp.example.com` should go to our internal DNS server, not to the public internet." Everyone inside the tailnet gets the private answer; people outside the tailnet cannot even reach the DNS server. The tailnet is the trust boundary.

---

## What's actually happening

### The 100.100.100.100 magic resolver

When you enable MagicDNS, Tailscale installs a virtual DNS resolver on every node at the address `100.100.100.100`. This address is within the Tailscale CGNAT range (100.64.0.0/10) and is reachable on every node that runs the Tailscale client. Tailscale configures the operating system's DNS settings to point at this resolver for tailnet-specific queries.

The resolver at `100.100.100.100` is implemented entirely inside the Tailscale daemon (`tailscaled`). When a query arrives, the daemon checks whether it is for a name it knows about:

- If it is a tailnet device name (e.g. `raspberrypi.tailnet-name.ts.net`), the daemon answers from its in-memory map of peers — the same map it already maintains for routing. No round-trip to any external server.
- If it is for a split-DNS domain you have configured, the daemon forwards the query to the nameserver you specified for that domain.
- For everything else, the daemon forwards to whatever global nameservers you have configured (or, if none, to the node's pre-existing system resolvers).

This is why MagicDNS has essentially zero latency for peer lookups: the answer lives in the local daemon process, not on any remote server.

### The tailnet domain: `tailnet-name.ts.net`

Every tailnet is assigned a permanent name in the form `tailnet-name.ts.net`, where `tailnet-name` is a short identifier Tailscale derives from your account (for personal accounts, it is often derived from your email handle; for organizations, it follows the organization name). The full domain is shown on the **DNS** page of the Tailscale admin console.

A device named `myserver` in a tailnet called `cosmic-owl` would have the FQDN `myserver.cosmic-owl.ts.net`. You can also address it as just `myserver` from any other tailnet device if that device has the search domain `cosmic-owl.ts.net` configured — which MagicDNS sets automatically.

Device names come from the hostname the OS reports at enrollment time. If two devices share the same hostname, Tailscale disambiguates them by appending a numeric suffix (`myserver`, `myserver-1`, `myserver-2`). You can rename a device in the admin console to something more readable without affecting its Tailscale IP.

### Search domains and short-name resolution

When MagicDNS is active, Tailscale appends your tailnet domain (e.g. `cosmic-owl.ts.net`) to the OS search domain list. That means when you type `ssh myserver`, your OS tries `myserver.cosmic-owl.ts.net` before giving up. Because the daemon knows that FQDN, it resolves it locally and returns the node's 100.x address. You never had to type the full name.

Search domains are automatically pushed to all nodes by the coordination server. There is no per-machine configuration required.

### Split DNS: per-domain nameserver routing

Split DNS is the ability to say "queries for this domain go to this nameserver; everything else goes somewhere else." Tailscale implements it via **restricted nameservers** in the admin console.

When you add a custom nameserver and check **Restrict to domain**, you are telling every node's local `100.100.100.100` resolver: "when you see a query matching this suffix, forward it to this IP, not to the global resolvers." The internal DNS server you point to can be a Pi-hole, a Bind/Unbound instance, an Active Directory domain controller, or anything else that can answer DNS queries. As long as that server is reachable via the tailnet (either because it runs Tailscale itself, or because it is behind a subnet router — see L07), the resolver can forward to it.

Crucially, split DNS does not affect queries that do not match the configured suffix. A query for `google.com` still goes to whatever global resolver is configured. Only `*.corp.example.com` goes to the internal server.

### Global nameservers and "Override local DNS"

If you add a nameserver **without** restricting it to a domain, it becomes a **global nameserver** — it answers all queries that the local daemon does not handle itself. You can set this to a public resolver like `1.1.1.1`, to a private resolver inside your tailnet, or to a filtering DNS service like NextDNS or Control D.

The **Override local DNS** toggle takes this one step further: it tells every node to use only Tailscale's configured resolvers and completely ignore whatever DNS the OS or DHCP has set. This is powerful (you get uniform DNS policy across all nodes) but it is also the toggle most likely to surprise you. If your configured global nameserver is unreachable, every DNS query on the machine will fail. Enable it deliberately.

### Exit nodes change the DNS picture

When a node activates an exit node, all its traffic — including DNS — is tunneled through the exit node before reaching the internet. If you have configured a global nameserver that is reachable only inside the tailnet, activating an exit node may break resolution of public names depending on how the exit node handles forwarding.

Tailscale's DNS settings include an option to mark a nameserver as **"Restrict to search domain"** or to use it **only when an exit node is active**. Understanding this interaction is important in deployments where exit nodes are used: the rule is that the local daemon at `100.100.100.100` still handles tailnet names locally regardless of exit node status, but global queries follow the exit node's routing table once an exit node is in use.

### HTTPS certificates and the public ledger trade-off

Because `*.ts.net` is a real public domain, Tailscale can issue real TLS certificates for your devices. When you enable **HTTPS** in the admin console (under the DNS page), Tailscale provisions certificates via Let's Encrypt using its own ACME automation. Running `tailscale cert myserver.cosmic-owl.ts.net` on a node fetches the certificate and private key for that node.

The trade-off: Let's Encrypt requires a public DNS entry to issue a certificate, which means your device's FQDN (`myserver.cosmic-owl.ts.net`) and tailnet name appear in Certificate Transparency logs — a publicly searchable ledger. This does not expose your Tailscale IPs or traffic, but it does expose the naming scheme. For most homelab and small-team deployments this is acceptable; for deployments where even the names of machines must be secret, you would need to avoid this feature or use a private CA instead.

Certificates issued this way have a 90-day lifetime and require renewal. The `tailscale cert` command handles renewal when run again; you can automate it with a cron job or systemd timer.

---

## The workflow (copy this)

The following procedure assumes you have at least two nodes already enrolled in a tailnet (completed in L01) and that you have admin access to the Tailscale admin console.

**1. Enable MagicDNS**

Log into the Tailscale admin console at `login.tailscale.com/admin`. Navigate to **DNS**. Under the **MagicDNS** section, click **Enable MagicDNS**. The toggle turns green. That's it — all enrolled nodes receive updated DNS configuration within seconds via the coordination channel.

**2. Find your tailnet domain**

On the same DNS page, look for the **Tailnet name** or **Tailnet domain** field. It will read something like `cosmic-owl.ts.net`. Write this down; you will use it in later steps.

**3. Verify name resolution from a node**

On any enrolled node, run:

```bash
# Check the FQDN Tailscale assigned to this device
tailscale status --self

# Ping another node by short name
ping myserver

# Or by fully-qualified name
ping myserver.cosmic-owl.ts.net
```

If the ping resolves and succeeds (ICMP must be allowed by ACLs — see L06 for policy details), MagicDNS is working. If name resolution fails but the 100.x address works, see Pitfalls below.

**4. Reach a service by name**

Start a simple HTTP server on one node (or use any service already running there):

```bash
# On the server node — serve the current directory on port 8080
python3 -m http.server 8080
```

On a different node, access it by name:

```bash
curl http://myserver:8080/
# or in a browser: http://myserver.cosmic-owl.ts.net:8080/
```

You have now used a human name instead of a 100.x address.

**5. Add a split-DNS rule for an internal domain**

This step assumes you have an internal DNS server (for example, a Pi-hole at `100.64.0.5` on the tailnet, or an internal resolver at `192.168.1.1` reachable via subnet router).

In the admin console, go to **DNS** > **Nameservers** > **Add nameserver** > **Custom**.

- **Nameserver IP:** the IP of your internal resolver (e.g. `192.168.1.1`)
- Check **Restrict to domain**
- **Domain:** `corp.example.com` (or whatever internal domain your resolver handles)

Click **Save**.

**6. Verify split DNS**

On any enrolled node:

```bash
# Should resolve via your internal nameserver
dig app.corp.example.com

# Should still resolve via public resolvers
dig google.com
```

The `app.corp.example.com` query should return the private IP your internal DNS server knows about. The `google.com` query should resolve normally through whatever global resolver is active.

**7. (Optional) Enable HTTPS certificates**

On the DNS page of the admin console, under **HTTPS Certificates**, click **Enable HTTPS**. Acknowledge the Certificate Transparency disclosure.

On a node you want to serve HTTPS from:

```bash
tailscale cert myserver.cosmic-owl.ts.net
```

This writes a certificate file and a key file to the current directory (or to `/var/lib/tailscale/certs/` depending on your platform). Point your web server at those files.

---

## Produce the artifact

Below is the DNS configuration reference you should fill in for your own tailnet and keep alongside your policy file. Treat this as a living document.

```yaml
# tailnet-dns-config.yaml
# Reference for your tailnet's DNS setup. Not a Tailscale config file —
# just your own record of what you've configured and why.

tailnet:
  name: "YOUR-TAILNET-NAME.ts.net"   # shown on admin console DNS page
  magicdns: enabled                  # toggle state in admin console

# Global nameservers (unrestricted — handle all non-tailnet queries)
global_nameservers:
  - ip: "1.1.1.1"                    # Cloudflare — or your choice
    notes: "public fallback"
  # - ip: "100.x.y.z"               # a private resolver on the tailnet
  #   notes: "internal Pi-hole"

override_local_dns: false            # true = ignore OS/DHCP resolvers entirely
                                     # caution: all DNS fails if nameserver unreachable

# Split DNS rules (restricted nameservers)
split_dns_rules:
  - domain: "corp.example.com"
    nameserver: "192.168.1.1"        # your internal resolver IP
    notes: "on-prem Active Directory / internal apps"
  # - domain: "home.arpa"
  #   nameserver: "100.64.0.5"       # Pi-hole on tailnet
  #   notes: "local homelab services"

# HTTPS certificates
https_certs:
  enabled: false                     # flip to true after enabling in admin console
  ct_log_disclosure_accepted: false  # must accept: device FQDNs appear in CT logs
  renewal_reminder: "tailscale cert <fqdn> -- run every ~60 days or automate"

# Device name notes
device_naming:
  strategy: "hostname at enrollment time; rename in admin console if needed"
  disambiguation: "Tailscale appends -1, -2 for duplicate hostnames"
  search_domain_auto_set: true       # MagicDNS pushes tailnet domain to all nodes
```

Fill in your tailnet name, your real nameserver IPs, and the domains you need to route internally. Add a row to `split_dns_rules` for each internal domain.

---

## Pitfalls

**Pitfall 1: MagicDNS is enabled but short names do not resolve**

Symptom: `ping myserver` returns `Name or service not known`, but `ping 100.x.y.z` works.

Cause: The node's DNS configuration was not updated. This can happen immediately after enabling MagicDNS if the daemon has not yet received the push, or on Linux if `systemd-resolved` or `resolvconf` is managing DNS independently of Tailscale.

Fix: Run `tailscale status` and check that MagicDNS is listed as active. On Linux, check `/etc/resolv.conf` — it should point at `100.100.100.100`. If it does not, ensure `tailscaled` has permission to modify DNS (it needs to be run with the appropriate capabilities, usually granted at install time). Restart `tailscaled` if needed.

**Pitfall 2: "Override local DNS" breaks all internet access**

Symptom: After enabling Override local DNS, no public domains resolve.

Cause: You have Override local DNS enabled but either (a) no global nameserver configured, or (b) the configured nameserver is a private IP that is not reachable.

Fix: Always configure at least one reachable global nameserver before enabling Override local DNS. A public resolver like `1.1.1.1` or `9.9.9.9` is a safe fallback. If you want to use a private resolver as the global nameserver, make sure it is reachable via the tailnet (i.e. it runs Tailscale or is behind a subnet router).

**Pitfall 3: Split DNS rule created but internal domain still resolves publicly (or not at all)**

Symptom: `dig corp.example.com` returns the wrong answer, or NXDOMAIN.

Cause A: The internal nameserver is not reachable from the querying node. If the nameserver IP is a LAN address (e.g. `192.168.1.1`) and the querying node is not on that LAN, the query will time out. Tailscale's resolver does not automatically route traffic to the nameserver — you need the nameserver to be reachable.

Fix A: Either run Tailscale on the nameserver itself (giving it a 100.x address you can use as the split-DNS IP), or use a subnet router to bridge the LAN containing the nameserver (L07 covers this).

Cause B: The domain in the split-DNS rule does not match exactly. `corp.example.com` as a restricted domain will match `app.corp.example.com` and `db.corp.example.com`, but it will not match `example.com` or `examplecorp.com`. The match is suffix-based.

Fix B: Double-check the domain string in the admin console. Trailing dots are not required and may cause mismatches on some platforms.

**Pitfall 4: Device name conflicts after renaming a host**

Symptom: After you rename a server's OS hostname, it appears in the tailnet under the old name, or with a -1 suffix.

Cause: Tailscale assigns the DNS name at enrollment and does not automatically track hostname changes. The old name persists.

Fix: Rename the device in the Tailscale admin console (Machines page > three-dot menu > Edit machine name). Alternatively, remove and re-enroll the device.

**Pitfall 5: HTTPS certificate command fails with a permissions error**

Symptom: `tailscale cert myserver.ts.net` returns a permissions error.

Cause: The `tailscale cert` command requires that HTTPS certificates are enabled in the admin console and that the invoking user has permission to write the certificate files to the target path.

Fix: Enable HTTPS in the admin console first. Run the command as root or with `sudo` if writing to system paths. On some platforms you may need to specify an output directory: `tailscale cert --cert-file /etc/ssl/myserver.crt --key-file /etc/ssl/myserver.key myserver.ts.net`.

**Pitfall 6: DNS breaks when an exit node is active**

Symptom: After selecting an exit node, internal domain names stop resolving, or all DNS stops working.

Cause: When an exit node is active, all traffic (including DNS forwarded from `100.100.100.100` to a non-tailnet nameserver) is routed through the exit node. If your global nameserver is a LAN IP, it is no longer reachable via the exit node's routing table.

Fix: Use a nameserver that is reachable from the exit node's perspective — either a public IP like `1.1.1.1`, or a nameserver that is a Tailscale peer (100.x address), which remains directly reachable regardless of exit node routing. For split-DNS rules, point to nameservers with Tailscale IPs wherever possible.

---

## Terms used

**MagicDNS**
Tailscale's feature that automatically assigns a DNS name to every enrolled device and installs a local resolver (`100.100.100.100`) to answer those names without external DNS infrastructure.

**Tailnet domain**
The domain suffix assigned to your tailnet, of the form `tailnet-name.ts.net`. Every device's FQDN is `device-name.tailnet-name.ts.net`.

**FQDN (Fully Qualified Domain Name)**
A complete DNS name including all labels down to the root: `myserver.cosmic-owl.ts.net.` (the trailing dot is implicit). In contrast, `myserver` is a short name that relies on a search domain to expand.

**100.100.100.100**
The virtual DNS resolver address Tailscale installs on every node when MagicDNS is enabled. All DNS queries from the node are directed here first; the daemon answers tailnet names locally and forwards everything else.

**Search domain**
A domain suffix appended to unqualified names before resolution is attempted. MagicDNS automatically sets the tailnet domain as a search domain on all nodes, enabling short-name resolution.

**Split DNS**
DNS configuration where different domains are resolved by different nameservers. In Tailscale, implemented via "restricted nameservers" — nameservers that only respond to a specified domain suffix.

**Global nameserver**
An unrestricted nameserver configured in the Tailscale admin console. It handles all DNS queries not answered locally (tailnet names) or by a matching split-DNS rule.

**Override local DNS**
A Tailscale admin console toggle that forces all nodes to ignore their OS/DHCP-assigned DNS servers and use only the nameservers configured in Tailscale. Enables uniform DNS policy; creates a dependency on Tailscale's configured resolvers.

**Restricted nameserver**
A nameserver configured in Tailscale that only handles queries matching a specified domain suffix. The mechanism behind split DNS.

**Certificate Transparency (CT) log**
A public, append-only ledger of TLS certificates issued by certificate authorities. When Tailscale issues HTTPS certificates for your `ts.net` device names, those names are published in CT logs and become publicly searchable (though the devices themselves remain Tailscale-access-restricted).

**`tailscale cert`**
The CLI command that fetches and renews a TLS certificate (from Let's Encrypt via Tailscale's ACME automation) for a specific device FQDN. Requires HTTPS certificates to be enabled in the admin console.

---

## Going deeper

**The exit node and DNS interaction** is covered in detail in L07 (Subnet Routers and Exit Nodes). Once you have a subnet router bridging your LAN, you can place internal DNS servers (Pi-hole, Unbound, Active Directory DNS) behind that router and use their LAN IPs directly in split-DNS rules.

**ACL policy controls who can reach what by name.** The name resolves, but if no ACL grant allows the connection, the TCP handshake will be refused. L06 (Policy as Code: ACLs, Tags, and Grants) shows you how to write least-privilege rules that complement MagicDNS rather than silently blocking connections you expect to work.

**HTTPS and Serve/Funnel** are the application layer on top of names and certificates. L09 covers `tailscale serve` (publish a service privately within the tailnet, with automatic TLS from the cert infrastructure you just enabled) and `tailscale funnel` (expose it to the public internet with Tailscale managing the TLS termination). The MagicDNS setup you completed here is a direct prerequisite for both.

For deeper reading on the DNS internals — how `100.100.100.100` interacts with `systemd-resolved`, `mDNSResponder`, and `resolvconf` across platforms — the Tailscale blog post "Private DNS with MagicDNS" and the reference page "DNS in Tailscale" in the official docs are the authoritative sources. Platform-specific quirks (especially Linux resolver management) are documented in the GitHub issue tracker and change between Tailscale daemon versions, so check the current docs when troubleshooting a specific OS.

> **Bridge to L06:** You can now reach `myserver` by name from anywhere in the tailnet. But can *everyone* in the tailnet reach it? By default, the answer is yes — Tailscale's default policy allows all traffic between nodes. L06 teaches you to replace that open default with explicit, version-controlled ACL grants so that only the right identities can connect to the right services.
