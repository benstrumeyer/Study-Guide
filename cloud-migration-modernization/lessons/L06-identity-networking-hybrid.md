# Identity, networking, and hybrid connectivity

> The database migrated cleanly and the app runs — then nobody can log in, the app can't reach the file share it depends on, and it turns out "the network" was never anyone's job on the migration team until now.

**Tier:** Intermediate
**Lesson handle:** L06-identity-networking-hybrid

## TL;DR

- On-prem Active Directory and Microsoft Entra ID (formerly Azure Active Directory) are related, not identical — directory sync and hybrid join bridge them, but Kerberos and classic Windows Authentication do not travel to Azure PaaS. You either re-architect auth or you stand up Entra Domain Services as a bridge.
- Every domain service account the app used becomes a managed identity, and every grant that account silently accumulated over the years (SQL, file share, queue, the next service down the chain) has to be rediscovered and re-granted one at a time — this is usually the single biggest source of "it worked in the test but broke in prod" surprises.
- Site-to-site VPN vs. ExpressRoute is a network-team decision, not an app-team decision — but the app team lives with the latency and reliability characteristics the network team picks, so show up to that conversation anyway.
- Private Endpoints solve the "PaaS resource on a private IP" problem and immediately create a DNS problem: you now need split-horizon resolution that works identically from Azure and from the office network, and it rarely does on the first try.
- NSGs, route tables, and firewall change requests have lead times measured in days, sometimes weeks, at a regulated firm — file them the day you know you need them, not the day before cutover.
- The hybrid period turns every previously-free LAN call into a metered network hop. An ORM doing 200 round trips at 0.2ms is invisible; the same 200 round trips at 15ms is a visibly slow page, and nobody budgeted for that math.
- Draw the packet path before you migrate anything — literally draw it — naming every hop, every name-resolution step, and every firewall it crosses. Half the "network issues" found in week one of a migration are things this exercise would have caught in week one of planning.

## Intuition

Think of the on-prem network as a house where everyone already has a key, the doors are propped open during business hours, and half the "security" is just the fact that a stranger would need to physically walk in the front door past the receptionist. Moving to Azure is not moving the house — it's building a second house across town and starting to invite people to live in it while they still work at the first one. Some of them will commute between houses multiple times a day. The commute has a distance, a toll booth (network security), and a set of directions that has to be given correctly or people end up at the wrong address (DNS).

Identity is the key system. On-prem, the key system is Active Directory, and it's deeply embedded — Windows Authentication is not so much "an auth method" as it is the operating system's own front door, and IIS apps have leaned on it for two decades without anyone thinking of it as a design decision. Entra ID is a different key system built for the internet, not for a LAN with a domain controller down the hall. Sync tools and hybrid join are the locksmith who makes sure a key that opens one house's doors also opens (some of) the other's. But the mechanism by which Windows Authentication actually works — a ticket-granting exchange between a client, a domain controller, and a service, all assuming they can reach each other directly and quickly — does not survive the move to a PaaS service that was never a domain member and never will be.

Networking is the road system between the houses, and the toll booths are NSGs, firewalls, and change-control tickets. Private Endpoints are the express lane that avoids the public highway entirely — but express lanes need their own signage, or the GPS (DNS) sends you to the regular highway anyway and you never notice you're not using the shortcut. And the hybrid link — VPN or ExpressRoute — is the actual road connecting the two houses. It has a fixed length (latency) that no amount of application-tier cleverness will shorten. An app that was built assuming its neighbors were down the hall will feel every mile of that road.

## What's actually happening

**Active Directory to Entra ID is not a lift-and-shift of identity.** On-prem AD is Kerberos/NTLM-based, domain-controller-centric, and built around the assumption of a private, low-latency network where every client can reach a DC to get a ticket. Entra ID is a cloud identity provider speaking modern protocols — OAuth 2.0, OpenID Connect, SAML — built around the assumption that clients and services are scattered across the internet and never share a network segment. **Microsoft Entra Connect (or Entra Connect Sync)** synchronizes on-prem AD objects — users, groups, sometimes devices — into Entra ID, usually one-way (on-prem is the source of truth) with password hash sync or pass-through authentication providing the sign-in bridge. **Hybrid Azure AD join / Entra hybrid join** extends this to devices, so a domain-joined workstation also has an Entra identity, letting conditional access and modern MFA apply to it.

None of this makes Kerberos work against an Azure PaaS resource. Windows Authentication, as IIS has always known it, requires a Kerberos ticket exchange with a domain controller the client and the service can both reach — and a domain controller is a very needy, chatty, low-latency-assuming piece of infrastructure that does not have an Azure PaaS-native equivalent. App Service, Container Apps, and Azure SQL Database are not domain members and were never going to be. This is the fact that catches teams off guard: the app "just" moved to Azure, and the login page is suddenly broken, and the reflexive question — "did we configure Kerberos wrong?" — is the wrong question. The right conclusion is usually: **this app's auth model has to change**, not get debugged. The paths forward are (a) migrate the app to modern auth against Entra ID (OpenID Connect / OAuth, via the Microsoft identity platform libraries), which is the real fix and the one that also gets you MFA, conditional access, and Zero Trust posture "for free" going forward, or (b) if the app's Windows Authentication dependency truly cannot be re-architected in the migration window, stand up **Microsoft Entra Domain Services** — a managed, Azure-native domain-controller-compatible service that gives PaaS-adjacent VMs (and, with care, some services) something that speaks Kerberos/NTLM again. Entra Domain Services is explicitly a bridge, not a destination: it's there to buy time for apps that genuinely cannot be rewritten in this wave, and it comes with its own operational surface (a managed domain you still have to configure DNS and network access for). Don't let "we'll just stand up Domain Services" become the default answer for every app — that's how a migration program quietly recreates the on-prem identity architecture inside Azure and never actually modernizes anything.

**Domain service accounts become managed identities, and this is where the real archaeology happens.** On-prem, a legacy app almost always runs under a domain service account — `DOMAIN\svc-appname` — because that account gave it a single identity it could use to authenticate to SQL Server (Windows Authentication again), read a file share, write to a queue, and call the next service down the chain, all without a password in a config file. That convenience is exactly what makes the migration hard: the service account accumulated grants for years, nobody wrote them down, and the account itself is often a black box even to the people currently running the app. A **managed identity** — system-assigned or user-assigned — is Azure's replacement: an identity tied to the Azure resource itself (the App Service, the VM, the Function App), with no credential to leak or rotate, authenticated via Entra ID under the hood.

The catch is that a managed identity starts with *zero* grants. Every single thing the old service account could touch has to be individually rediscovered and individually re-granted: `db_datareader`/`db_datawriter` (or a proper contained-database-user mapping) on the target Azure SQL database, a role assignment on the storage account for blob or file access, a `Storage Queue Data Contributor` (or narrower) role for the queue it feeds, access to the Key Vault it now needs for the secrets it used to get from a config file the domain account could read off a share. Each of these is a separate Azure RBAC or SQL grant, a separate thing to test, and — this is the operationally important part — a separate way for the migration to look successful in every test you thought to run and then fail in production the first time a code path exercises a dependency nobody remembered to grant. The month-end job that writes to a queue nobody touches the other 29 days of the month is the textbook example: it will pass every day of testing except the one day it actually needs to run, and by the time it fails, the on-prem system it used to run against may already be decommissioned.

The practical answer is not cleverness — it's a checklist. Before cutover, get an actual list of every resource the service account currently has rights to (query AD group memberships, ACLs on file shares, SQL server-level and database-level permissions, and — quietly — ask the app owner and anyone who's touched the codebase, because tooling shows the port, not the intent). Build the managed identity's grants against that list, one line at a time, and test each one deliberately rather than trusting that "the app came up and the login page worked" means the identity story is done.

**Networking: VPN vs. ExpressRoute is real but usually isn't your call.** A **site-to-site VPN** is an encrypted tunnel over the public internet between the on-prem network and an Azure virtual network gateway — cheaper, faster to stand up, and subject to public-internet variability in latency and, rarely, availability. **ExpressRoute** is a private, dedicated circuit through a connectivity provider that never touches the public internet — more predictable latency, higher available bandwidth tiers, and a materially longer lead time to provision (think weeks, involving a carrier, not a portal click) and a materially higher ongoing cost. For most enterprise migrations of any size, this decision belongs to the network/infrastructure team, who are weighing it against other workloads sharing the same connectivity, existing carrier relationships, and a budget line you don't see. Your job as the app/migration engineer is not to make this call — it's to know which one you're getting, because it directly sets the latency budget your application has to survive, and to have an opinion ready if asked, because "either one, I don't care" from the app side is a missed opportunity to get ExpressRoute prioritized for a workload that actually needs the predictability.

**Private Endpoints move the target PaaS resource onto your private IP space — and immediately create a DNS problem.** By default, Azure SQL Database, Storage, and Key Vault resolve to public IP addresses reachable (with the right firewall rules) from anywhere; a **Private Endpoint** gives the resource a network interface inside your VNet with a private IP, so traffic never leaves your private network — good for security posture, good for compliance conversations with a regulated-industry auditor. But the resource's public DNS name (`yourserver.database.windows.net`) still resolves publicly by default, to the public IP, unless you intervene. The intervention is a **private DNS zone** (Azure-hosted, e.g. `privatelink.database.windows.net`) linked to your VNets, which overrides resolution for anything querying from inside Azure — so a VM or App Service in the VNet resolves the same name to the private IP automatically. The part that trips people up is the *hybrid* half: your on-prem network doesn't use Azure's private DNS zones at all. On-prem clients still query on-prem DNS servers, which know nothing about `privatelink.database.windows.net` unless you set up a **conditional forwarder** on the on-prem DNS server pointing queries for that zone to a DNS forwarder living in Azure (commonly an Azure-hosted DNS resolver VM or Azure DNS Private Resolver). Get this wrong and you get the single most confusing hybrid symptom there is: the connection **works from Azure and times out or gets refused from the office**, or — worse — resolves to the *public* IP from the office and then gets blocked by a firewall rule that only allows the private path, so it looks like an intermittent, unexplainable outage instead of what it is, which is split-horizon DNS that was never actually split correctly.

**NSGs, route tables, and firewall tickets are the toll booths, and they have lead times.** Network Security Groups (NSGs) are Azure's subnet/NIC-level allow-list; user-defined route tables control whether traffic takes the expected path (through a firewall appliance, say) instead of a default route that bypasses it. In an enterprise with a real network security function, every new port, every new source/destination pair, every new private endpoint often requires a change ticket that goes through a review board, sometimes weekly, sometimes less often. This is not a technical constraint you can route around with cleverness — it's an organizational cadence, and the single most common way a migration cutover date slips by two weeks is that someone discovered a missing firewall rule during rehearsal and the ticket to fix it takes ten business days. File every network change request the moment you know you need it, not when you're blocked by it — and assume every rule was needed by an old system you don't fully understand, so removing one on-prem is exactly as risky as it sounds and needs the same discipline as adding one in Azure.

**The hybrid period changes the physics your application was built for.** A chatty ORM issuing 200 small queries per page render is a common and largely invisible sin on a LAN, where round-trip time between app server and database might be 0.1–0.5ms — 200 round trips costs you tens of milliseconds, nobody notices, nobody profiles it, and it ships. Move the app to Azure while the database (or some dependency the app still calls) stays on-prem, or vice versa, and that same round trip now crosses a hybrid link with 10–30ms of latency depending on VPN vs. ExpressRoute and physical distance. 200 round trips at 15ms is **3 seconds**, and it doesn't show up as "a bug" — it shows up as "the app got slow when we moved it," which reads to a nervous business owner as "the migration broke something," even though the code never changed. This is why application inventory and dependency mapping (see L02) matters so directly here: an app whose database moves in the same wave it does is fine; an app whose database stays behind for a phase, or whose app moves before a dependency it calls does, is walking straight into this. The fix is architectural, not infrastructural — batch calls, cache more aggressively, move to a set-based query instead of N+1 — but you only get to choose the fix calmly if you found the chattiness in assessment, not in a war room after cutover.

```mermaid
flowchart LR
    U[User] -->|HTTPS| APP[App Service / VM in Azure VNet]
    APP -->|Private Endpoint + Private DNS| DB[(Azure SQL / Managed Instance)]
    APP -->|Hybrid link: VPN or ExpressRoute| ONPREM[On-prem service<br/>e.g. mainframe feed, file share]
    APP -.->|Kerberos does NOT reach here| DC[On-prem Domain Controller]
    APP -->|Managed Identity via Entra ID| DC2[Microsoft Entra ID]
```
*The migrated app now has two identity systems, a private-network hop with its own DNS, and a hybrid link with real latency — every arrow is a thing that can be misconfigured independently.*

## The workflow (copy this)

1. **Inventory every identity the app currently uses.** List the domain service account(s), any hard-coded SQL logins, any "run as" scheduled task identities. For each, pull its actual current permissions — AD group memberships, file share ACLs, SQL server/database roles — don't assume you know; go look, and interview whoever's touched the code, because tooling won't show you the linked server used only at month-end.
2. **Decide the auth path per app, not per portfolio.** For each app: does it use Windows Authentication directly (IIS integrated auth, SQL Windows auth)? If yes — can it be re-pointed at Entra ID / modern auth in this wave, or does it need Entra Domain Services as a bridge? Write the answer down; don't let "we'll figure it out" survive past assessment.
3. **Stand up Entra Connect sync (if not already present) and validate the user/group population before touching any app.** This is program-level infrastructure, usually already done by the time you're on an individual app — confirm it, don't assume it, and confirm hybrid join status for any device-dependent conditional access policy the app will rely on.
4. **Create the managed identity (system- or user-assigned) for the target compute resource**, then grant it access one dependency at a time: SQL (contained database user mapped to the identity, appropriate role), Storage (RBAC role scoped to the specific container/queue, not the whole account), Key Vault (access policy or RBAC for secrets it needs). Test each grant in isolation — hit the SQL connection, hit the blob read, hit the queue write — before assuming the identity story is complete.
5. **Get the network decision (VPN vs. ExpressRoute) confirmed early and in writing from the network team**, and get the latency figure they expect, even as a rough estimate. You need this number before you can reason about whether the app's chattiness is a problem.
6. **Stand up Private Endpoints for anything staying network-private** (SQL, Storage, Key Vault), then immediately build the private DNS zone and link it to every VNet that needs it.
7. **Set up on-prem conditional forwarding for the private DNS zone(s)** so on-prem clients resolve the same names to the same private IPs Azure resolves. Test resolution from both sides — an Azure VM and an on-prem workstation — before you trust it.
8. **File every NSG rule, route table change, and firewall ticket the moment you know you'll need it.** Track lead times explicitly in the cutover plan; a network change with a two-week lead time filed the week of cutover is a missed deadline, not a risk.
9. **Run the packet-path-drawing exercise (see below) for every app before its migration wave**, not after something breaks.
10. **Load-test the app across the actual hybrid link**, not the LAN it was built on, before declaring the migration done — chattiness that was invisible on-prem is often the single largest source of post-migration performance complaints.

## Produce the artifact

Draw the packet path. For one representative application, produce a diagram and a table, together, before its migration wave:

**The diagram:** every hop from user to the last on-prem dependency, with each arrow labeled: protocol, port, and which network boundary it crosses (public internet, VPN/ExpressRoute, VNet-internal, on-prem LAN).

**The table**, one row per hop:

| Hop | Source | Destination | Name resolution | Firewall/NSG rule needed | Auth mechanism |
|---|---|---|---|---|---|
| 1 | User browser | App Service (public) | Public DNS (Azure) | App Service default (managed) | Entra ID OIDC login |
| 2 | App Service | Azure SQL (Private Endpoint) | Private DNS zone `privatelink.database.windows.net` | NSG allow 1433 outbound from App Service subnet | Managed identity (Entra token) |
| 3 | App Service | On-prem file share (`\\fileserver\reports`) | On-prem DNS via conditional forwarder | Firewall rule: Azure VNet → on-prem subnet, port 445 | Domain service account (still, until re-architected) OR none if retired |
| 4 | On-prem workstation (admin) | Azure SQL (same instance, for support access) | On-prem DNS → conditional forwarder → private DNS zone | On-prem firewall: workstation subnet → hybrid gateway; NSG allow from on-prem CIDR | Entra ID (if modernized) or SQL login |

For every row: name the specific DNS server or zone that resolves it, the specific firewall rule (existing or to-be-filed) that permits it, and the specific identity/credential presented. Any row you can't fill in completely is a row you haven't actually verified — go verify it before cutover, not during. This table, kept current, is also the fastest artifact to hand a network engineer when something breaks at 2am: it tells them exactly which hop to check first instead of "the app is slow, please look at the network."

## Pitfalls

- **Assuming Windows Authentication "just needs a config change" to work from Azure PaaS.** It doesn't; PaaS compute isn't domain-joined and never will be. The tell: someone says "we'll figure out the domain join for the App Service" — App Services can't domain-join. This is an auth re-architecture, not a settings tweak.
- **Granting the managed identity broad access "to unblock testing" and never narrowing it.** The tell: the managed identity has `Storage Blob Data Contributor` on the whole storage account when the app touches one container. This passes every test and fails every security review, usually the one right before go-live.
- **Missing a downstream grant that only gets exercised rarely.** The tell: everything works in UAT, the app has been live for three weeks, and then the month-end batch job fails because nobody granted the identity access to the queue it only writes to on the last business day of the month. Build the grant list from the old service account's *actual* permissions, not from what the app "seems" to need based on daily traffic.
- **Standing up Entra Domain Services as a permanent architecture instead of a bridge.** The tell: eighteen months post-migration, Domain Services is still running, nobody remembers which apps still need it, and it's become exactly the on-prem domain-controller dependency the migration was supposed to remove — just billed hourly in Azure now instead of racked in a closet.
- **DNS resolving correctly from Azure and silently wrong from the office (or vice versa).** The tell: "it works when I test it, but the help desk says users can't connect" — nobody thought to test from both sides of the hybrid link, and split-horizon DNS was only half-configured.
- **Treating the VPN/ExpressRoute choice as invisible to the app team.** The tell: nobody on the app team knows which one is in use, so nobody can explain why the app got slower after migration, and the postmortem burns a week rediscovering a latency number the network team could have supplied on day one.
- **Filing the firewall change ticket the week of cutover.** The tell: the rehearsal surfaces a missing rule, the ticket queue has a stated lead time longer than the days remaining, and the cutover date moves — publicly, after a change freeze was already announced to the business.
- **Not accounting for hybrid latency in load testing.** The tell: performance testing happens against a database that's already been migrated into the same region as the app, so the chatty-ORM problem never surfaces until a later wave puts app and data on opposite sides of the hybrid link, and the "migration" that broke performance is actually a totally different migration two months later.

## Common misconception

> "We migrated the app to Azure — Windows Authentication should just keep working, it's the same domain."

It is not the same domain, and Azure PaaS compute was never a domain member. The domain relationship that made Kerberos work on-prem doesn't extend to App Service, Container Apps, or Azure SQL Database no matter how thoroughly Entra Connect syncs the directory. Sync makes the *identities* known to both worlds; it does not make the *protocol* Kerberos relied on reachable from a PaaS resource that has no domain controller to talk to.

> "Private Endpoints are just a security setting — turn it on and the traffic goes private."

Turning on a Private Endpoint gives the resource a private IP; it does nothing to the DNS name everyone's connection string already points at, which by default still resolves publicly. Without a correctly linked and correctly forwarded private DNS zone, most traffic keeps finding the public IP — the Private Endpoint exists, and does nothing, and everyone believes the traffic is private when it isn't.

> "The network team's VPN-vs-ExpressRoute decision doesn't affect the application."

It sets the latency budget every network call in the app has to survive. An app with a chatty data-access pattern that was invisible on a sub-millisecond LAN becomes visibly, measurably slow the moment that same pattern runs over a hybrid link — and that's an application design consequence of an infrastructure decision the app team often wasn't in the room for.

## Check yourself

<details><summary>Why doesn't Windows Authentication "follow the app" when it moves from an on-prem IIS server to Azure App Service?</summary>
Windows Authentication depends on a Kerberos (or NTLM) ticket exchange with a domain controller that both the client and the service can reach directly. App Service is not domain-joined and has no path to a domain controller — there's no equivalent mechanism for it to participate in. The app needs to move to modern auth (OpenID Connect/OAuth against Entra ID) or, as a bridging strategy only, run against Entra Domain Services, which provides a managed, Kerberos-compatible domain for resources that genuinely can't be re-architected in this wave.
</details>

<details><summary>A legacy app's domain service account is replaced by a managed identity. What's the single biggest operational risk in that swap, and why?</summary>
The managed identity starts with zero permissions, while the old service account had years of accumulated, undocumented grants (SQL roles, file share ACLs, queue access, etc.). The risk is granting only the permissions exercised by the paths you tested, and missing a rarely-exercised one (like a month-end batch job) — which then fails in production, often after the on-prem system it depended on has already been decommissioned, making it much harder to diagnose or recover from.
</details>

<details><summary>You've set up a Private Endpoint for Azure SQL Database. What second piece of infrastructure do you need before traffic actually stops using the public path, and why does the on-prem side need special handling?</summary>
You need a private DNS zone (e.g. `privatelink.database.windows.net`) linked to the VNet so Azure-side clients resolve the SQL server's name to its new private IP. On-prem clients don't use Azure private DNS zones at all — they query on-prem DNS — so you also need a conditional forwarder on the on-prem DNS server routing queries for that zone to an Azure-side resolver. Without both pieces, resolution can succeed from Azure and fail (or silently hit the public IP) from the office.
</details>

<details><summary>Why is VPN vs. ExpressRoute usually the network team's decision rather than the app team's, and why should the app team care anyway?</summary>
The choice weighs cost, provisioning lead time, and bandwidth/reliability tradeoffs across the whole portfolio of workloads sharing that connectivity — decisions the network/infrastructure team owns and budgets for. The app team should care because whichever one is chosen sets the latency the app's every network call has to survive; a chatty data-access pattern that was invisible on a sub-millisecond LAN can become a visible performance problem once that call crosses a 10-30ms hybrid link.
</details>

<details><summary>What is the packet-path-drawing exercise, and what does it catch that dependency-mapping tools (from L02) typically miss?</summary>
It's drawing every hop from user to app to database to any remaining on-prem dependency, naming the protocol/port, the exact name-resolution step, and the specific firewall/NSG rule for each hop — then building a table with that same detail. Dependency-mapping tools show that a connection exists (e.g., traffic on port 1433) but not whether DNS will resolve correctly from both Azure and on-prem, or whether a firewall rule for that specific path has actually been requested and approved. The exercise forces you to verify each hop completely, surfacing missing DNS forwarders and unfiled firewall tickets before cutover instead of during it.
</details>

## Terms used

- Microsoft Entra ID — see [../dictionary.md](../dictionary.md)
- Entra Connect / directory sync — see [../dictionary.md](../dictionary.md)
- Hybrid Azure AD join — see [../dictionary.md](../dictionary.md)
- Entra Domain Services — see [../dictionary.md](../dictionary.md)
- Managed identity — see [../dictionary.md](../dictionary.md)
- Kerberos / Windows Authentication — see [../dictionary.md](../dictionary.md)
- Site-to-site VPN — see [../dictionary.md](../dictionary.md)
- ExpressRoute — see [../dictionary.md](../dictionary.md)
- Private Endpoint — see [../dictionary.md](../dictionary.md)
- Private DNS zone — see [../dictionary.md](../dictionary.md)
- Conditional forwarder — see [../dictionary.md](../dictionary.md)
- Split-horizon DNS — see [../dictionary.md](../dictionary.md)
- NSG (Network Security Group) — see [../dictionary.md](../dictionary.md)
- Route table (UDR) — see [../dictionary.md](../dictionary.md)

## Going deeper

- Previous: [L05-migrating-the-application.md](./L05-migrating-the-application.md) — the .NET Framework modernization this identity model has to support.
- Next: [L07-strangler-fig-incremental.md](./L07-strangler-fig-incremental.md) — running old and new side by side leans directly on the hybrid connectivity built here.
- Companion guide: [../../web-auth/_index.md](../../web-auth/_index.md) — the modern auth patterns (OIDC/OAuth) that replace Windows Authentication.
- Companion guide: [../../authorization/_index.md](../../authorization/_index.md) — designing the grant model a managed identity actually needs.
- Companion guide: [../../secrets-management/_index.md](../../secrets-management/_index.md) — why managed identities exist: no credential to leak or rotate.
- Companion guide: [../../distributed-systems/_index.md](../../distributed-systems/_index.md) — the latency-changes-the-application problem, generalized beyond migration.
