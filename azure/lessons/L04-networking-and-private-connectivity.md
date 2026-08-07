# Networking and Private Connectivity

> Azure's network is a set of nested boxes you build yourself — a VNet you draw the borders of, subnets you carve inside it, and rules you attach to control what crosses each line — and the entire "make it private" story is about routing traffic around the public internet without routing it through insecure shortcuts.

**Tier:** Intermediate
**Lesson handle:** Given a resource diagram for a three-tier .NET app (App Service, Azure SQL, Key Vault), you can say — and defend — exactly which of Service Endpoints or Private Endpoints each dependency should use, sketch the VNet/subnet layout that supports it, and pick Load Balancer vs Application Gateway vs Front Door for the public entry point, with reasons for each choice.

## TL;DR

- A **Virtual Network (VNet)** is a private IP address space you define; **subnets** carve it up, and almost everything else in this lesson is about controlling what can cross a subnet boundary.
- **NSGs (Network Security Groups)** are stateful, priority-ordered allow/deny rule lists attached to subnets or NICs — Azure's version of a security group, but explicitly rule-numbered rather than purely additive.
- **Service Endpoints** keep traffic on Azure's backbone but the PaaS resource still has a public IP and a firewall allow-list; **Private Endpoints** give the PaaS resource an actual private IP inside your VNet — these are not two flavors of the same thing, they are different generations of the same problem, and Private Endpoint is now the default recommendation.
- **VNet Integration** (outbound, for App Service/Functions) and **Private Endpoints** (inbound, for anything) solve opposite directions of the same "my PaaS resource needs to sit on my private network" problem — conflating them is the single most common Azure networking mistake.
- **Private DNS zones** exist because a Private Endpoint's private IP is useless if every client still resolves the resource's hostname to its public IP — DNS has to be told to lie, on purpose, inside your VNet.
- **Load Balancer** operates at L4 (TCP/UDP, no HTTP awareness), **Application Gateway** at L7 within a region (HTTP-aware, WAF-capable), **Front Door** at L7 globally (same idea, but anycast and edge-based) — pick by scope (regional vs global) and layer (packets vs HTTP semantics) needed.
- **VPN Gateway** and **ExpressRoute** are the two ways to connect an on-prem network to a VNet — one tunnels over the public internet with encryption, the other is a private circuit through a connectivity provider that never touches the public internet at all.
- In a regulated Wealth Management shop, assume every PaaS resource should end up behind a Private Endpoint with public network access disabled — that's the default posture you'll be asked to implement, not an edge case.

## Intuition

Picture Azure as a big office building Microsoft owns, and inside it you get to build your own floor. The **VNet** is the outline of your floor — you draw where the walls of your company's space are, and you pick the address range (the room numbers) up front. **Subnets** are the individual rooms on that floor: one room for your web servers, one for your database tier, one for a gateway appliance. An **NSG** is the guard posted at each room's door with a numbered list of rules — "allow port 443 from the hallway, allow port 1433 from the web-server room, deny everything else" — checked in order, first match wins, and the guard remembers connections (stateful), so a reply to traffic you let in doesn't need its own explicit rule.

Now here's the part that trips people up. Some services in this building — Azure SQL, Storage, Key Vault — don't actually live on your floor. They live in a shared utility floor elsewhere in the building, and by default anyone in the city (the public internet) can ring their doorbell if they have the address and a key (connection string + firewall rule). **Service Endpoints** are like telling the building's internal mail system "when my floor sends mail to the SQL utility floor, route it through the internal mail chutes, not out onto the street and back in" — faster and more private, but the utility floor still has a street-facing front door with a bouncer checking a guest list (IP firewall rules). **Private Endpoints** are the upgrade: Azure actually installs a physical door for that SQL server directly on your floor, with its own room number (private IP) in your subnet. Nobody outside your floor can even see that door exists unless you told them the address — and you can padlock the utility floor's street entrance entirely (disable public network access).

The catch: everyone in the building still has an old phone book (DNS) that lists the SQL server's street address (public IP), not its new door on your floor. **Private DNS zones** are you reprinting the phone book for people on your floor only, so when your app looks up `myserver.database.windows.net`, it gets directed to the door down the hall instead of out to the street.

Getting people *into* the building at all is a separate problem — that's **Load Balancer** (a lobby directory that just tells elevators which floor based on nothing but the request coming in, no idea what's inside the envelope), **Application Gateway** (a lobby attendant who actually opens the envelope, reads the address written in HTTP terms — the URL path, the host header — and can also frisk visitors for weapons, which is the WAF), and **Front Door** (the same attendant, except now there's one stationed at every building entrance in every city worldwide, and they all know how to route you to whichever city's building is closest and healthy). And if your company already has its own private office building elsewhere (on-prem), you either dig a tunnel under the street that only your traffic uses (**VPN Gateway**, encrypted, over the public internet) or you pay a courier company to run a dedicated private hallway directly between the two buildings that the public street never touches at all (**ExpressRoute**).

## What's actually happening

### VNets and subnets: the address space you own

A VNet is a logical, isolated network you define inside a region, scoped to a resource group, with an address space you choose in CIDR notation (e.g., `10.20.0.0/16`). It does not automatically route anywhere outside itself — that has to be built deliberately (peering, gateways). Subnets are non-overlapping ranges carved from that space (e.g., `10.20.1.0/24` for a web tier, `10.20.2.0/24` for data). Azure reserves five IP addresses in every subnet (network address, default gateway, two for Azure DNS reservations, broadcast) — a `/24` subnet with 256 addresses really gives you 251 usable ones, and this catches people who plan capacity too tightly.

Some subnets are special-purpose and Azure enforces this: an Application Gateway needs a dedicated subnet with nothing else in it; a VPN Gateway needs a subnet literally named `GatewaySubnet`; Private Endpoints need a subnet with a specific policy setting enabled (Private Endpoint network policies).

**VNet peering** connects two VNets (same region or across regions — "Global VNet Peering") so resources in each can talk over Microsoft's backbone using private IPs, as if they were one network — but peering is not transitive: if VNet A peers with B, and B peers with C, A cannot reach C through B without its own direct peering or a hub-and-spoke topology with a shared routing point.

### NSGs: stateful, priority-ordered, and evaluated twice

An NSG holds a list of security rules, each with a priority number (100–4096, lower wins), a direction (inbound/outbound), and an allow/deny action on source/destination/port/protocol. Rules are evaluated in priority order and the first match wins — there's no "most specific rule wins" logic like some firewalls have, so ordering is the whole game. NSGs are stateful: if you allow an inbound connection, the return traffic is automatically allowed out, so you don't write mirror rules for responses.

The detail that causes real incidents: an NSG can be attached to a **subnet**, to a **NIC** (the virtual network interface of a VM), or both — and if both, traffic must pass both for inbound, and both again for outbound, evaluated independently. A rule that looks correct on the subnet NSG can still be blocked by a stricter NIC-level NSG nobody remembered was there.

### Service Endpoints vs Private Endpoints/Private Link — the real distinction

This is the part of Azure networking most likely to get tested in an interview, so get the mental model exact.

**Service Endpoints** extend your VNet's identity onto the Azure backbone for a specific service (Microsoft.Sql, Microsoft.Storage, etc.). Traffic from your subnet to that service travels the Microsoft backbone instead of the public internet, and — critically — the service can now be configured to only accept traffic that is tagged as coming from that specific subnet, via the resource's firewall (e.g., Azure SQL firewall "Virtual Networks" rule). But the resource itself still has a public endpoint and a public IP; you're narrowing who is allowed to knock, not moving the door. DNS resolution is completely unaffected — the hostname still resolves to the public IP, and the security control lives entirely in the *destination's* firewall.

**Private Endpoints** (built on the **Azure Private Link** platform) are the newer, more thorough answer. Azure provisions a network interface with a private IP address, inside your subnet, that maps to that specific PaaS resource instance. Traffic to it never leaves your VNet's private address space and never touches a public IP for that resource at all. You can then disable the resource's public network access entirely, and it becomes genuinely unreachable from the internet — not just firewalled, but doorless from the outside. This is what makes Private Endpoints the right answer for a regulated environment: the security boundary is architectural (no public IP exists to reach) rather than a policy check (an allow-list that could be misconfigured).

The tradeoff: Private Endpoints cost more (an hourly charge per endpoint plus data processing), require a subnet with capacity for the extra NICs, and — the part everyone forgets — require **Private DNS** to actually work end to end (below). Service Endpoints are simpler, free, and fine for less sensitive workloads or dev/test; Private Endpoints are the default you reach for when the data is regulated, which for a Wealth Management shop is presumptively everything touching client PII or financial records.

There is no clean single AWS analogue for this pair — the closest mapping is Service Endpoints resembling **VPC Endpoints (Gateway type)** for S3/DynamoDB, and Private Endpoints resembling **VPC Endpoints (Interface type) backed by AWS PrivateLink** — but Azure's split between the two as genuinely different generations, rather than just two endpoint *types* of one feature, is more pronounced than AWS's framing.

### VNet Integration — the outbound half nobody names correctly

Private Endpoints solve *inbound* private connectivity to a PaaS resource. **VNet Integration** solves the opposite direction: it lets an App Service or Function App (which normally runs on shared, Microsoft-managed infrastructure with no VNet presence at all) send its *outbound* calls through your VNet, so those outbound calls can reach things that only exist inside your VNet — a VM on a private subnet, an on-prem system over ExpressRoute, or a Private-Endpoint-fronted resource that requires the caller to be VNet-resident to even resolve its DNS correctly.

VNet Integration does not give your App Service a private *inbound* address — the app's public URL is unaffected; it only changes where outbound traffic exits from. People regularly build the picture backwards: they assume VNet Integration is what makes their App Service reachable privately, when in fact making the *App Service itself* private-only requires **Private Endpoints for App Service** (a separate, additional feature) plus disabling public access on the app.

### Private DNS zones — why the door is useless without a new phone book

A Private Endpoint gives a resource a private IP, but the resource's hostname (`mystorage.blob.core.windows.net`, `mysql.database.windows.net`) still, by default, resolves via public DNS to the public IP. If you stopped there, clients inside your VNet would resolve the name to the public address, hit the (now firewalled-off) public endpoint, and fail.

**Azure Private DNS zones** fix this by hosting an override zone (e.g., `privatelink.database.windows.net`) linked to your VNet, containing an A record that maps the resource's hostname to its new private IP. When a Private Endpoint is created, Azure can auto-register this record for you if the private DNS zone is linked. The mental model: DNS itself doesn't change globally — you're creating a VNet-scoped DNS override that only clients attached to that VNet (or linked VNets) will see, so the same hostname resolves differently depending on where you're standing. Get the DNS zone name or the VNet link wrong, and the Private Endpoint exists, works, and is completely invisible to anything trying to use it — a very common "it's provisioned but nothing can reach it" support ticket.

### Load Balancer vs Application Gateway vs Front Door

These three are frequently confused because all three "balance load," but they solve different problems at different layers and different scopes:

- **Azure Load Balancer** operates at Layer 4 (TCP/UDP). It distributes connections based on IP/port tuples with no visibility into HTTP content — no host header routing, no path routing, no TLS termination (in the common configuration it just passes packets through). It comes in **public** (internet-facing) and **internal** (private-IP-only, VNet-internal) SKUs. Use it when you need raw throughput and don't need HTTP-aware decisions — fronting a set of VMs or a backend tier where routing is uniform.
- **Application Gateway** operates at Layer 7, is **regional** (lives in one VNet, one region), understands HTTP/HTTPS, and can do path-based routing, host-based routing, TLS termination, cookie-based session affinity, and — critically for a regulated shop — has an integrated **Web Application Firewall (WAF)** mode that inspects requests against OWASP rule sets for things like SQL injection and cross-site scripting before they reach your app.
- **Azure Front Door** is also Layer 7 and WAF-capable, but it is a **global**, anycast, edge-based service — traffic enters at whichever Microsoft edge point-of-presence is closest to the user, not at a single region. It does global load balancing and failover across regions, TLS termination at the edge, and CDN-like caching. Use it when you have multiple regional deployments and want a single global entry point with automatic failover; use Application Gateway when you have one region (or want per-region ingress control) and need L7/WAF within that region — the two are frequently layered together (Front Door globally, Application Gateway per region behind it) rather than treated as either/or.

A useful discipline: ask "is this decision about which *region* to send a user to, or about what to do with a request *once it's in a region*?" Front Door answers the first question; Application Gateway and Load Balancer answer the second.

### Hybrid connectivity: VPN Gateway vs ExpressRoute

For an on-prem network (a bank's data center, an office) to reach a VNet privately:

- **VPN Gateway** (specifically Site-to-Site VPN) establishes an IPsec-encrypted tunnel over the public internet between your on-prem VPN device and an Azure VPN Gateway resource deployed into the `GatewaySubnet`. It's fast to stand up, cheaper, and bounded by internet-dependent throughput and latency characteristics — fine for moderate traffic, DR links, or getting connectivity live quickly.
- **ExpressRoute** is a private, dedicated circuit from your on-prem network to Microsoft's network, provisioned through a connectivity provider (a telecom/colo partner), that **never traverses the public internet**. It offers higher, more predictable bandwidth, lower latency, and higher reliability SLAs, at meaningfully higher cost and longer lead time to provision (it involves a physical circuit, not just a software config).

For a Wealth Management shop with an existing data center and compliance requirements around data never crossing the public internet, ExpressRoute is the credible answer for production connectivity to core banking or trading systems; VPN Gateway is the credible answer for a smaller office, a DR path, or getting a proof-of-concept connected fast. Both terminate into a **Gateway** resource in your VNet, and both can coexist (ExpressRoute primary, VPN as failover).

```mermaid
flowchart LR
    subgraph OnPrem["On-Prem Data Center"]
        DC[Bank Network]
    end
    subgraph Azure["Azure VNet 10.20.0.0/16"]
        GW["VPN Gateway / ExpressRoute Gateway\n(GatewaySubnet)"]
        subgraph WebSubnet["Web Subnet 10.20.1.0/24"]
            APP["App Service\n(VNet Integrated, outbound)"]
        end
        subgraph DataSubnet["Data Subnet 10.20.2.0/24"]
            PE["Private Endpoint NIC\n10.20.2.5"]
        end
    end
    subgraph Utility["Azure-Managed Utility Plane"]
        SQL["Azure SQL Database"]
        KV["Key Vault"]
    end
    DC -- "IPsec tunnel (VPN) or\nprivate circuit (ExpressRoute)" --> GW
    GW --> WebSubnet
    APP -- "outbound via VNet Integration" --> DataSubnet
    PE -- "private data-plane link\n(Private Link)" --> SQL
    PE -.-> KV
    APP -- "DNS lookup resolves via\nPrivate DNS zone override" --> PE
```
*Caption: the app resolves the SQL hostname to the Private Endpoint's private IP via a linked Private DNS zone, then talks to SQL entirely inside Microsoft's backbone — no public IP touched.*

## The workflow (copy this)

The concrete sequence for locking a .NET App Service + Azure SQL pair behind Private Endpoints, which is the pattern you'll build and defend most often:

```bash
# 1. Create the VNet and two subnets — one for VNet-integrated compute, one for private endpoints
az network vnet create --resource-group rg-app --name vnet-app \
  --address-prefix 10.20.0.0/16 \
  --subnet-name snet-app --subnet-prefix 10.20.1.0/24

az network vnet subnet create --resource-group rg-app --vnet-name vnet-app \
  --name snet-pe --address-prefix 10.20.2.0/24 \
  --disable-private-endpoint-network-policies true

# 2. VNet-integrate the App Service (outbound path)
az webapp vnet-integration add --resource-group rg-app --name app-myco \
  --vnet vnet-app --subnet snet-app

# 3. Create the Private Endpoint pointing at Azure SQL (inbound path to the PaaS resource)
az network private-endpoint create --resource-group rg-app --name pe-sql \
  --vnet-name vnet-app --subnet snet-pe \
  --private-connection-resource-id $(az sql server show -g rg-app -n sql-myco --query id -o tsv) \
  --group-id sqlServer --connection-name sql-connection

# 4. Create a Private DNS zone for SQL and link it to the VNet
az network private-dns zone create --resource-group rg-app --name "privatelink.database.windows.net"
az network private-dns link vnet create --resource-group rg-app \
  --zone-name "privatelink.database.windows.net" --name link-app \
  --virtual-network vnet-app --registration-enabled false

# 5. Register the Private Endpoint's IP into that zone (auto-integration)
az network private-endpoint dns-zone-group create --resource-group rg-app \
  --endpoint-name pe-sql --name default \
  --private-dns-zone "privatelink.database.windows.net" --zone-name sql

# 6. Lock the SQL server down: turn off public network access entirely
az sql server update --resource-group rg-app --name sql-myco --enable-public-network false

# 7. Verify from inside the VNet (e.g., from a VM or App Service Kudu console)
nslookup sql-myco.database.windows.net
# Should resolve to a 10.20.2.x address, not a public IP, once inside the VNet
```

Order matters: create the Private Endpoint and DNS zone *before* disabling public access, so you can verify resolution and connectivity work while you still have a fallback path.

## Produce the artifact

Build and keep a one-page **network topology diagram plus a decision table** for a hypothetical three-tier Wealth Management app: App Service (web tier), Azure SQL Database (data tier), Key Vault (secrets), fronted publicly by either Application Gateway or Front Door.

The diagram should show: the VNet and its subnet layout (app subnet, private-endpoint subnet, gateway subnet if hybrid connectivity is in scope), which resources sit where, which connections are Service Endpoint vs Private Endpoint, and where the Private DNS zone links attach. The decision table should have one row per resource with columns: *Connectivity choice* (Service Endpoint / Private Endpoint / VNet Integration), *Why this one and not the other*, *Public network access: on or off*, *AWS-equivalent anchor for your own memory*. Being able to produce this from a blank page in under ten minutes is the actual proof of this rung — not reciting definitions.

## Pitfalls

- **Confusing VNet Integration with making the app private.** VNet Integration only changes outbound routing for the App Service; the app's inbound URL stays public unless you separately add a Private Endpoint for the App Service itself and disable public access. The tell: "we VNet-integrated the app but it's still reachable from the internet" — that's expected, not a bug, unless the inbound side was also configured.
- **Creating the Private Endpoint but forgetting the Private DNS zone (or linking it to the wrong VNet).** The endpoint provisions successfully, everything looks green in the portal, and connections still fail or silently hit the public endpoint. The tell: `nslookup` from inside the VNet still returns a public IP.
- **NSG rules that work on the subnet but get blocked at the NIC level, or vice versa** — both are evaluated independently for a resource with both attached. The tell: "the rule is definitely there and definitely allows this" while traffic is still dropped; check both attachment points, not just the one you remember creating.
- **Assuming VNet peering is transitive.** Spoke-to-spoke traffic through a hub does not work over peering alone; it needs either direct peering between the spokes or a routing appliance/User Defined Routes forcing traffic through the hub's Azure Firewall or NVA. The tell: two spokes peered to the same hub VNet cannot reach each other, and the fix people reach for first (adding another peering) is often unnecessary — a hub-and-spoke with forced tunneling routes is the actual answer.
- **Disabling public network access before verifying the private path works.** This locks the team out with no fallback while they debug DNS or NSG issues live. Always verify the Private Endpoint resolves and connects successfully first, then flip public access off.
- **Choosing Application Gateway when the real requirement is multi-region failover, or choosing Front Door when the real requirement is per-region path-based routing within one deployment.** The tell: a single-region app with an Application Gateway that someone is trying to make "global" by adding Traffic Manager on top, when Front Door already does that job natively; or a global Front Door deployment where all the actual routing logic (paths, hosts) lives awkwardly in origin group rules instead of a regional Application Gateway.
- **Treating Service Endpoints as "good enough" for regulated data by default.** They reduce exposure but the resource still has a public IP and DNS name; a misconfigured or overly broad firewall rule (e.g., "Allow Azure services") reopens the door. For anything with compliance weight, the default should be Private Endpoint with public access disabled, not Service Endpoint with a tight firewall.

## Common misconception

> "We added a Private Endpoint, so the resource is private now." — Not automatically. Until public network access is explicitly disabled on the resource, the public endpoint still exists and still accepts traffic (subject to its firewall). The Private Endpoint adds a private path; it doesn't remove the public one by itself.

> "VNet Integration means the App Service now lives inside the VNet." — It means the App Service's *outbound* traffic routes through the VNet. The app's compute still runs on Microsoft-managed infrastructure outside the VNet; nothing about VNet Integration changes who can reach the app's public URL.

> "NSGs work like a simple allow-list — more rules just add more access." — NSGs are priority-ordered with first-match-wins semantics. A broad deny rule placed at a lower priority number than a narrower allow rule will block traffic the allow rule was meant to permit, regardless of intent.

## Check yourself

<details><summary>A colleague says "I set up a Service Endpoint for our storage account, so it's now private and unreachable from the internet." What's wrong with this claim, and what would you tell them to check?</summary>
Service Endpoints route traffic over the Azure backbone and let you restrict the storage firewall to specific subnets, but the storage account still has a public endpoint and public IP — it is not architecturally unreachable, just firewalled. Anyone bypassing or exploiting a firewall misconfiguration (or an "Allow trusted Microsoft services" exception) could still reach it. To make it genuinely unreachable from the internet, they need a Private Endpoint plus public network access disabled on the storage account.
</details>

<details><summary>You create a Private Endpoint for Azure SQL, confirm it exists in the portal with a private IP assigned, but your App Service still can't connect and DNS still resolves to the public IP. What's the most likely missing piece?</summary>
The Private DNS zone (privatelink.database.windows.net) either wasn't created, wasn't linked to the VNet the App Service is integrated with, or the Private Endpoint's DNS zone group wasn't configured to auto-register the A record. The Private Endpoint working at the network layer doesn't help if nothing is telling DNS to resolve the hostname to that private IP instead of the public one.
</details>

<details><summary>Explain, in one sentence each, why VNet Integration and Private Endpoints are not two versions of the same feature.</summary>
VNet Integration gives a VNet-less compute resource (like App Service) an outbound path into a VNet so it can reach things inside it; a Private Endpoint gives a VNet-less PaaS resource (like SQL or Storage) an inbound private IP inside a VNet so things inside it can reach the resource — they solve opposite directions of the same "PaaS lives outside the VNet by default" problem.
</details>

<details><summary>Your app is deployed in three Azure regions for resilience, and each region also needs host-based routing rules to send traffic to different backend pools within that region. What two networking components do you need, and what does each one own?</summary>
Azure Front Door owns the global layer — routing users to the nearest/healthiest region and handling regional failover; a regional Application Gateway (one per region) owns the local layer — host- and path-based routing to the correct backend pool within that region's deployment, plus WAF inspection if needed. They're typically layered, Front Door in front of each region's Application Gateway, not substitutes for each other.
</details>

<details><summary>Why would a Wealth Management client's core banking connectivity to Azure realistically require ExpressRoute rather than a Site-to-Site VPN, and what's the honest downside of that choice?</summary>
ExpressRoute never traverses the public internet, and offers more predictable bandwidth, lower latency, and stronger reliability SLAs — properties that matter for compliance postures where data must stay off the public internet and for latency-sensitive core systems. The honest downside is cost and lead time: it requires a physical circuit through a connectivity provider, which is slower to provision and materially more expensive than standing up a VPN Gateway, so it's usually justified for production core-system connectivity rather than every environment.
</details>

<details><summary>An NSG is attached to both a subnet and the NIC of a VM inside it. A rule on the subnet NSG allows inbound port 443 from the internet, but the connection still fails. What should you check first?</summary>
Check the NIC-level NSG independently — both are evaluated, and a rule (or the absence of an allow rule, defaulting to deny) at the NIC level can block traffic that the subnet-level NSG already permitted. Inbound traffic must pass both layers, not just one.
</details>

## Terms used

- [Virtual Network (VNet)](../dictionary.md) — the isolated, address-space-defined network you create resources inside.
- [Subnet](../dictionary.md) — a carved-out IP range within a VNet used to segment and scope network controls.
- [Network Security Group (NSG)](../dictionary.md) — stateful, priority-ordered allow/deny rules attached to subnets or NICs.
- [Service Endpoint](../dictionary.md) — backbone routing plus subnet-based firewall restriction for a PaaS resource that keeps its public IP.
- [Private Endpoint](../dictionary.md) — a private NIC inside your VNet mapping to a specific PaaS resource instance, built on Private Link.
- [Azure Private Link](../dictionary.md) — the underlying platform that Private Endpoints are built on.
- [VNet Integration](../dictionary.md) — routes App Service/Functions outbound traffic through a VNet.
- [Private DNS zone](../dictionary.md) — a VNet-scoped DNS override zone resolving PaaS hostnames to private IPs.
- [Load Balancer](../dictionary.md) — L4 TCP/UDP traffic distribution, public or internal.
- [Application Gateway](../dictionary.md) — regional L7 HTTP-aware routing with optional WAF.
- [Azure Front Door](../dictionary.md) — global, edge-based L7 routing and failover with optional WAF.
- [VPN Gateway](../dictionary.md) — encrypted Site-to-Site tunnel over the public internet to on-prem.
- [ExpressRoute](../dictionary.md) — a private, dedicated circuit to Azure that bypasses the public internet.
- [VNet Peering](../dictionary.md) — private, non-transitive connectivity between two VNets over Microsoft's backbone.

## Going deeper

- Previous rung: [L03 — Compute Menu and How to Choose](./L03-compute-menu-and-how-to-choose.md) covers what actually runs inside the subnets you build here.
- Next rung: [L05 — Data and Storage](./L05-data-and-storage.md) puts Azure SQL and Storage behind the Private Endpoints introduced in this lesson.
- [L08 — Security and Governance in a Regulated Shop](./L08-security-and-governance.md) builds on this lesson's network isolation posture for Key Vault firewalls and compliance-driven landing zones.
- For the foundational networking vocabulary (CIDR, routing, DNS resolution mechanics) underneath everything here, see [../../networking/_index.md](../../networking/_index.md) and [../../dns/_index.md](../../dns/_index.md).
- For the TLS/handshake mechanics behind Application Gateway and Front Door termination, see [../../tcp-tls-quic/_index.md](../../tcp-tls-quic/_index.md).
- If you're coming from AWS VPC design and want the full side-by-side of your existing mental model, the [../../aws/_index.md](../../aws/_index.md) guide's networking lessons cover VPCs, Security Groups, and PrivateLink in the terms you already know.
