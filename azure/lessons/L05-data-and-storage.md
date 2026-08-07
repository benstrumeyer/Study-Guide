# Data and Storage — Storage Accounts, the Azure SQL Family, and Beyond

> One account holds four different storage services under one roof, one SQL family gives you three different ways to trade control for convenience, and one query language (SQL, mostly) still gets you most of the way through Cosmos DB and Azure Cache for Redis.

**Tier:** Intermediate
**Lesson handle:** Given a .NET app that needs blob uploads, a relational database, and a session cache, pick the right storage service for each, wire up Entra-based data-plane auth instead of connection-string secrets, and explain in one sentence why you'd choose SQL Database over Managed Instance over SQL-on-VM for a given migration.

## TL;DR

- A **Storage Account** is one resource that bundles four distinct data services — **Blob**, **Files**, **Queue**, **Table** — each with its own API, its own pricing, and its own access model. Provisioning it doesn't commit you to using all four.
- **Access tiers** (Hot/Cool/Cold/Archive) trade storage cost for retrieval cost and latency — pick per-blob or per-container based on how often the data is read, not how "important" it is.
- **Redundancy** (LRS/ZRS/GRS/GZRS) is a replication decision made at account creation and is expensive to change later — it answers "what disaster survives this data" not "how fast is this data."
- Two competing auth models exist for data-plane access: **SAS tokens** (a signed URL granting time-boxed, scoped access — a bearer credential, dangerous if leaked) versus **Entra ID RBAC** (identity-based, revocable, auditable — the modern default for anything a .NET app touches).
- The **Azure SQL family** is three products, not one: **SQL Database** (PaaS, no server concept, fastest to production), **SQL Managed Instance** (PaaS but near-full SQL Server compatibility — the lift-and-shift target), and **SQL Server on Azure VM** (full IaaS, you patch everything). Pick based on how much legacy SQL Server surface area you depend on, not on raw performance.
- **Cosmos DB** is Azure's globally-distributed, multi-model NoSQL database — reach for it when you need multi-region active-active writes or a document/graph/key-value model, not as a default "fast database."
- **Azure Cache for Redis** is a managed Redis instance for session state, output caching, and rate limiting — it is not a database of record.
- **Azure Data Factory (ADF)**, **Synapse Analytics**, and **Microsoft Fabric** all sit in the "move and analyze data at scale" space; Fabric is where Microsoft's new investment goes, but ADF is still fully supported and commonly what you'll find already running.

## Intuition

Think of a **Storage Account** as a shipping warehouse with four different loading docks, each built for a different kind of cargo. One dock (**Blob**) takes shipping containers of arbitrary size and shape — photos, videos, backups, log dumps — and just stores them, unopened, under a name. Another dock (**Files**) is a fully networked filing cabinet that any machine on the network can mount as a drive letter, because sometimes an old application insists on `\\server\share` paths and won't take no for an answer. A third dock (**Queue**) is a conveyor belt of small work tickets, first-in-first-out, meant to be picked up and processed by a worker. The fourth (**Table**) is a giant filing system of loosely structured index cards — no rigid schema, just a partition key and a row key telling you which drawer and which card. Same warehouse, same loading-dock address (the storage account), completely different cargo handling per dock.

The **access tier** decision is: how often do you go back to this warehouse shelf? Hot is the shelf by the door — you pay more rent for it but grabbing something is instant and cheap. Cool is the back room — cheaper rent, a small fee every time you actually walk back there. Archive is an off-site vault — dirt cheap to store, but retrieving anything means submitting a request and waiting hours. You don't pick the tier based on how important the data is; you pick it based on how often you'll touch it.

**Redundancy** is a different question entirely: not "how fast can I get this back" but "what disaster can this data survive." LRS keeps three copies in one building. ZRS spreads those copies across different buildings in the same city so a single building fire doesn't lose data. GRS keeps a second full copy in a different region hundreds of miles away, for when the whole city goes dark. This is a decision about blast radius, made once, baked into the account.

The **SQL family** maps to a familiar apartment-hunting spectrum. **SQL Database** is a fully-furnished serviced apartment — you get a database, full stop, no building superintendent role to play, fastest move-in, but you can't knock down walls (no cross-database queries, no SQL Agent, no linked servers — the deep SQL Server internals). **Managed Instance** is a condo you own outright inside a building someone else maintains — near-total freedom to renovate (SQL Agent, cross-DB queries, CLR, linked servers all work), but you're paying for a whole "building" (dedicated resources) even before move-in. **SQL Server on Azure VM** is buying the house outright — total control, but you're now the one calling the roofer when it leaks (OS patching, HA configuration, backup strategy, all yours).

**Cosmos DB** is the "any shape, any city" warehouse: instead of one warehouse in one city, imagine identical warehouses cloned in every city you operate in, all staying in sync with each other, and each warehouse can store its cargo as documents, graphs, key-value pairs, or wide-column tables depending on which API you point at it. That global synchronization and model flexibility is the entire value proposition — and the entire cost.

## What's actually happening

### Storage Accounts: one resource, four services

A Storage Account is an ARM resource (`Microsoft.Storage/storageAccounts`) that gives you a single globally-unique DNS-rooted name (`https://<account>.blob.core.windows.net`, `.file.core.windows.net`, `.queue.core.windows.net`, `.table.core.windows.net`) and then exposes up to four independent data-plane APIs underneath it:

- **Blob storage** — unstructured object storage. Containers (like S3 buckets) hold blobs (objects). Three blob types matter: **Block blobs** (the default — anything you upload as a whole file, up to very large sizes assembled from blocks), **Append blobs** (optimized for append-only writes — log files), and **Page blobs** (random read/write access — this is what backs Azure VM disks under the hood).
- **Azure Files** — fully managed SMB/NFS file shares. This is the one with no clean object-storage analogue: it's a real network file share you can mount with a drive letter on a Windows VM, or via NFS on Linux. Used for lift-and-shift of legacy apps that read/write to UNC paths, or for shared config/state across multiple VM instances.
- **Queue storage** — simple, cheap FIFO-ish message queuing with at-least-once delivery, a visibility-timeout/lease model (a worker "checks out" a message, and if it doesn't delete it in time, another worker sees it again), and a 7-day max TTL. This is deliberately simpler than Service Bus — no queues within queues, no sessions or dead-lettering — and is generally reached for when Azure Functions' Storage Queue trigger is the whole use case.
- **Table storage** — a schemaless NoSQL key-value store, addressed by `PartitionKey` + `RowKey`. Predates Cosmos DB; still around because it's dramatically cheaper for simple high-volume key-value workloads that don't need Cosmos's global distribution or secondary indexes. (Cosmos DB actually offers a Table API that is largely wire-compatible, letting you "upgrade" without a rewrite.)

You provision the account once, and each service is billed and scaled independently within it — enabling Queue storage costs nothing extra if you never touch it.

### Access tiers: Hot, Cool, Cold, Archive

Tiers apply to Blob storage (at the account level as a default, and overridable per-blob or per-container). Each tier is a different point on the storage-cost-vs-access-cost curve:

- **Hot** — highest storage cost, lowest (near-zero) access cost, no retrieval latency. Default for actively-read data.
- **Cool** — lower storage cost, a per-GB access charge on read, minimum 30-day storage duration (early deletion incurs a penalty). For backups accessed monthly-ish.
- **Cold** — cheaper still than Cool, higher access cost, minimum 90-day storage duration. For data touched a few times a year.
- **Archive** — cheapest storage by far, but the blob is **offline** — you cannot read it directly. Rehydrating it back to Hot/Cool takes hours (standard or high priority rehydration), and there's a minimum 180-day storage duration.

Lifecycle management policies automate tier transitions ("move to Cool after 30 days of no access, Archive after 180") so you don't hand-manage this.

### Redundancy: LRS, ZRS, GRS, GZRS (and the RA- variants)

Redundancy is set at account creation (some options can be changed after, but it's a heavyweight operation with cost and downtime implications, so treat it as a day-one decision):

- **LRS (Locally Redundant Storage)** — 3 synchronous copies within a single datacenter. Survives disk/node failure, not a datacenter-level event.
- **ZRS (Zone-Redundant Storage)** — 3 synchronous copies across availability zones within one region. Survives a datacenter going dark.
- **GRS (Geo-Redundant Storage)** — LRS in the primary region, plus an asynchronously-replicated copy in a paired secondary region. Survives a regional disaster, with an RPO measured in minutes (async lag).
- **GZRS (Geo-Zone-Redundant Storage)** — ZRS in the primary region plus async geo-replication to a secondary region. The strongest option, combining zone and region resilience.
- The **RA-** prefix (RA-GRS, RA-GZRS) adds **read access** to the secondary region's copy, so your app can read from it directly during a primary-region outage rather than waiting on Microsoft to fail over.

### SAS tokens vs Entra ID data-plane RBAC

Two fundamentally different ways to authorize a call against blob/queue/table/file data:

**Shared Access Signatures (SAS)** are cryptographically signed URLs (or signed tokens) granting scoped, time-boxed permissions — "read this one blob for the next hour," or "write to this container for the next 24 hours." They come in three flavors: **account SAS** (scoped to the whole account, multiple services), **service SAS** (scoped to one blob/container/queue/etc., signed with the account key), and **user delegation SAS** (signed with an Entra identity's key material instead of the account key — the more auditable variant, since revoking the underlying identity's access invalidates it). The core problem with SAS: it's a **bearer token**. Whoever holds the URL has the access, full stop, until it expires — there's no way to revoke a plain service SAS early short of rotating the account key (which invalidates every other SAS signed with that key too).

**Entra ID RBAC on the data plane** is the modern alternative: instead of a signed URL, the calling identity (a user, or more commonly a **managed identity** — see [L02](./L02-entra-id-and-managed-identities.md)) authenticates to Entra ID, gets a token, and presents that token to the storage API. Azure RBAC roles like **Storage Blob Data Reader/Contributor/Owner** are assigned to that identity, scoped to the account, container, or even (with newer role-based conditions) prefix level. This is revocable instantly (remove the role assignment), auditable (every access ties back to a real identity in the sign-in logs), and needs no secret to rotate or leak. The tradeoff: it doesn't work for anonymous/external sharing use cases (a user delegation SAS still fills that gap — e.g., letting a browser upload directly to blob storage without server involvement).

The practical rule for a .NET app: use `DefaultAzureCredential` and Entra data-plane RBAC for anything the app itself does under its own identity; reach for a **user delegation SAS** only when you need to hand a time-boxed capability to something outside your control plane (a browser client, a third party) — and never fall back to raw account-key SAS or connection strings if you can avoid it, since an account key is an unscoped, unrevokable-without-rotation master key to the entire account.

### The Azure SQL family, in depth

**Azure SQL Database** is fully-abstracted PaaS: you provision a *database*, not a server (there's a logical "server" concept purely for connection routing and firewall rules, but no OS, no instance-level SQL Agent, no filesystem access). Compute and storage scale independently; it supports both **vCore** (choose CPU/memory explicitly, plus a **serverless** compute tier that auto-pauses and scales to zero on idle) and **DTU** purchasing models (bundled compute+storage+IO units, simpler but less granular) — vCore is the modern default for new deployments. Best fit: cloud-native apps, greenfield builds, anything that doesn't lean on cross-database queries, SQL Agent jobs, CLR integration, or linked servers.

**Azure SQL Managed Instance** is still PaaS (Microsoft patches and manages the underlying instance) but runs as a single-tenant, dedicated-resource instance with near-complete SQL Server surface-area compatibility: SQL Agent, cross-database queries and transactions, Service Broker, linked servers, CLR, and instance-level features that SQL Database can't offer because it has no instance concept. This is the standard target when migrating an existing on-prem SQL Server database that leans on those instance-level features and a full rewrite isn't in scope — "lift the database, keep the SQL Agent jobs, minimize app-code changes." The cost of that compatibility is dedicated (not shared) underlying resources, so the cost floor is higher than SQL Database's cheapest tiers, and provisioning takes longer (a Managed Instance can take hours to spin up versus minutes for a SQL Database).

**SQL Server on Azure VM** is straight IaaS: you deploy a VM image with SQL Server pre-installed, and you own patching, backup strategy, HA/DR configuration (Always On Availability Groups, log shipping, whatever you choose), and licensing (or Azure Hybrid Benefit if you're bringing existing licenses). Reach for this only when you need something neither PaaS tier supports — a specific SQL Server version/edition feature, third-party tooling that assumes full OS access, or a truly custom HA topology.

The decision tree in practice: "greenfield app, no legacy SQL Server dependencies" → SQL Database. "Migrating an existing SQL Server estate with SQL Agent jobs and cross-DB joins, want to get off IaaS" → Managed Instance. "Need OS-level control or an unsupported PaaS feature" → SQL Server on VM.

### Cosmos DB

Cosmos DB is a globally-distributed, multi-model database service. "Multi-model" means one underlying engine exposes multiple wire-compatible APIs: **Core (SQL) API** (documents, queried with a SQL-like syntax), **MongoDB API**, **Cassandra API**, **Gremlin API** (graph), and **Table API** (a drop-in upgrade path from Azure Table storage). "Globally distributed" means you can add write regions and reads/writes replicate across them with configurable **consistency levels** — from *Strong* (linearizable, but higher latency) down through *Bounded Staleness*, *Session* (the common default — a client always sees its own writes), *Consistent Prefix*, to *Eventual* (fastest, weakest guarantee). Throughput is provisioned in **Request Units (RU/s)**, an abstracted cost unit representing the resources a given operation consumes, either provisioned per-container/database or as **serverless** (pay-per-request, no baseline). Reach for Cosmos DB when you genuinely need multi-region active-active writes, elastic horizontal scale beyond what a relational engine comfortably offers, or a document/graph model that doesn't map cleanly onto rows and columns — not as a default "it's fast so we'll use it for everything" choice, since RU-based billing and partition-key design decisions punish careless schema modeling.

### Azure Cache for Redis

A managed Redis instance, offered in tiers from Basic (single node, no SLA) through Standard (replicated pair) to Premium/Enterprise (clustering, persistence, VNet injection, geo-replication). Used for the classic Redis roles: distributed session state for a horizontally-scaled .NET app (so a user's session survives moving between app instances), output/response caching, distributed locking, rate-limiting counters, and pub/sub messaging. It is explicitly **not** a database of record — Redis Basic/Standard has no durable persistence guarantee by default (Premium adds optional RDB/AOF persistence), so anything you can't afford to lose belongs in SQL Database, Cosmos DB, or Blob storage, with Redis as an accelerating layer in front of it. See the [caching](../../caching/_index.md) guide for cache-aside, write-through, and invalidation patterns that apply directly here.

### Where ADF, Synapse, and Fabric sit

These three answer "how do I move and analyze data at scale," and they overlap rather than cleanly replacing each other:

- **Azure Data Factory (ADF)** is a managed ETL/ELT orchestration service — pipelines of activities (copy data, run a stored procedure, trigger a Databricks notebook) on a schedule or trigger. Still fully supported and commonly what's already running in an existing shop, but receiving minimal new feature investment.
- **Synapse Analytics** bundles data warehousing (dedicated SQL pools), big-data Spark pools, and pipeline orchestration (an ADF-derived engine) into one workspace, aimed at large-scale analytics rather than transactional workloads.
- **Microsoft Fabric** is Microsoft's newer, converged SaaS analytics platform — described by Microsoft as effectively the next evolution of Synapse — unifying Data Factory, Data Engineering, Data Science, Real-Time Intelligence, and Power BI on top of a single open storage layer (**OneLake**). New capabilities (mirroring, copy jobs, enhanced monitoring) are landing in Fabric Data Factory first and are not being backported to classic ADF.

The correct framing for a working engineer: ADF is a point-solution you'll likely inherit; Fabric is where new analytics investment goes and what a greenfield analytics platform decision should default toward in 2026; neither is "deprecated," but don't propose net-new ADF pipeline architecture in an unfamiliar estate without asking whether Fabric is already the target.

```mermaid
flowchart LR
    A[.NET App] -->|Entra token, Storage Blob Data Contributor role| B[Blob Storage]
    A -->|Entra token / Active Directory auth| C[Azure SQL Database]
    A -->|connection string or Entra auth| D[Azure Cache for Redis]
    A -->|user delegation SAS| E[Browser direct-upload]
    B -.lifecycle policy.-> F[Cool / Archive tier]
```
*Caption: A typical .NET app's data-plane touchpoints — Entra identity for anything the app itself does, SAS reserved for handing capability to something outside the app's control.*

## The workflow (copy this)

Provisioning a storage account with Entra-only data access, no shared keys:

```bash
# Create the storage account, GZRS redundancy, Hot default tier
az storage account create \
  --name mywealthappstorage \
  --resource-group rg-wealthapp-prod \
  --location eastus \
  --sku Standard_GZRS \
  --kind StorageV2 \
  --access-tier Hot \
  --allow-shared-key-access false   # forces Entra ID auth for all data-plane calls

# Create a container
az storage container create \
  --account-name mywealthappstorage \
  --name client-documents \
  --auth-mode login

# Grant the app's managed identity data-plane access (control-plane RBAC assignment)
az role assignment create \
  --assignee <managed-identity-object-id> \
  --role "Storage Blob Data Contributor" \
  --scope /subscriptions/<sub-id>/resourceGroups/rg-wealthapp-prod/providers/Microsoft.Storage/storageAccounts/mywealthappstorage/blobServices/default/containers/client-documents
```

Reading a blob from .NET using the managed identity, no connection string anywhere:

```csharp
// Program.cs
var credential = new DefaultAzureCredential();
var blobClient = new BlobContainerClient(
    new Uri("https://mywealthappstorage.blob.core.windows.net/client-documents"),
    credential);

await foreach (var blobItem in blobClient.GetBlobsAsync())
{
    Console.WriteLine(blobItem.Name);
}
```

Provisioning Azure SQL Database with Entra-only auth and applying a lifecycle policy to age blobs into Cool then Archive:

```bash
# Azure SQL Database, Entra admin instead of SQL auth
az sql server create \
  --name wealthapp-sql \
  --resource-group rg-wealthapp-prod \
  --location eastus \
  --enable-ad-only-auth \
  --external-admin-principal-type User \
  --external-admin-name "ben@contoso.com" \
  --external-admin-sid <entra-object-id>

az sql db create \
  --resource-group rg-wealthapp-prod \
  --server wealthapp-sql \
  --name ClientPortfolios \
  --edition GeneralPurpose \
  --family Gen5 \
  --capacity 2

# Lifecycle policy: move to Cool at 30 days untouched, Archive at 180
az storage account management-policy create \
  --account-name mywealthappstorage \
  --policy @lifecycle-policy.json
```

Connecting .NET to Azure SQL Database via Entra token instead of a password:

```csharp
var connectionString =
    "Server=tcp:wealthapp-sql.database.windows.net,1433;" +
    "Database=ClientPortfolios;" +
    "Authentication=Active Directory Default;";

using var connection = new SqlConnection(connectionString);
await connection.OpenAsync(); // DefaultAzureCredential chain resolves the token
```

## Produce the artifact

Build a small .NET console app (or minimal API endpoint) that, given a client ID:

1. Reads a client document blob from a `client-documents` container using `DefaultAzureCredential` and the `Storage Blob Data Reader` role (no SAS, no account key anywhere in code or config).
2. Queries the client's portfolio summary from an Azure SQL Database table using `Authentication=Active Directory Default` in the connection string.
3. Checks Azure Cache for Redis for a cached version of that portfolio summary first (cache-aside pattern), falling back to SQL and populating the cache on miss.

Provision all three resources with `az` CLI commands you write yourself (not portal clicks), assign the RBAC roles explicitly, and confirm in the portal's Access Control (IAM) blade that the app's managed identity — and *only* that identity — holds the roles you assigned. This artifact proves you can wire an app to Azure data services the way a regulated shop actually wants it done: identity-based, auditable, no secrets in config.

## Pitfalls

- **Using account-key SAS or the storage account connection string in application code.** The tell: a connection string containing `AccountKey=` sitting in `appsettings.json` or an environment variable. That key is an unscoped master credential — anyone who gets it has full read/write/delete on every service in the account, forever, until you rotate it (which breaks every other consumer of that key too).
- **Choosing Archive tier for data you'll need back "eventually" without accounting for rehydration time.** The tell: an incident-response runbook that assumes "just pull the backup from Blob storage" without noting the backup lives in Archive and rehydration takes hours — a compliance disaster in a regulated shop during an actual incident.
- **Reaching for Managed Instance by default "to be safe" when the app has no instance-level SQL Server dependencies.** The tell: a Managed Instance provisioned for a greenfield app, paying for dedicated resources and slower provisioning with zero SQL Agent jobs or cross-database queries in sight. Ask "does this app use SQL Agent, linked servers, or cross-database transactions?" before defaulting to MI.
- **Treating Cosmos DB's RU/s billing like a fixed-cost SKU.** The tell: a container provisioned at a flat RU/s that spikes to throttling (429 responses) under bursty load, or sits mostly idle burning budget — RU consumption is driven by query shape and partition-key design, not just data volume, and a badly chosen partition key creates "hot partitions" that throttle even with high overall RU/s provisioned.
- **Treating Azure Cache for Redis Basic/Standard tier as durable storage.** The tell: a data-loss incident traced back to a cache eviction or node failover wiping state that had no source of truth elsewhere — Basic/Standard offers no default persistence.
- **Assuming redundancy tier can be swapped painlessly later.** The tell: a "let's start with LRS and upgrade to GRS when we go to prod" plan that discovers converting redundancy tiers on an existing account is a heavyweight, sometimes support-ticket-requiring operation, not a dropdown flip.
- **Proposing net-new ADF pipeline architecture in a shop that hasn't evaluated Fabric.** The tell: a design doc that reaches for ADF as the obvious analytics-ingestion tool without a line asking whether Fabric Data Factory is the intended target for new investment — not wrong, but worth surfacing as a decision rather than an assumption.

## Common misconception

> "Blob, Files, Queue, and Table are separate products you provision independently, like separate AWS services."

They're not separate resources — they're four data-plane APIs exposed by a single Storage Account resource. You provision the account once; which services you actually populate with data is a usage decision, not a provisioning one.

> "SAS tokens are the standard way to grant an app access to its own storage account."

SAS is for handing scoped, revocation-hostile bearer access to something *outside* your control plane (a browser, a partner). For your own app's own access, Entra ID data-plane RBAC via a managed identity is the current default — it's revocable and auditable in a way SAS fundamentally is not.

> "Azure SQL Managed Instance is just 'better' Azure SQL Database, so use it when in doubt."

Managed Instance trades cost and provisioning speed for SQL Server instance-level compatibility. If nothing in your app depends on that compatibility, Managed Instance is strictly more expensive and slower to provision for no benefit — SQL Database is the better default, not the lesser one.

> "Cosmos DB is just 'the fast NoSQL option' — use it whenever performance matters."

Cosmos DB's value is global distribution and multi-model flexibility, priced through RU/s and partition-key design discipline. A well-indexed Azure SQL Database is frequently both cheaper and faster for a single-region, relational workload — Cosmos isn't a generic performance upgrade.

## Check yourself

<details><summary>Why can't you simply "convert" a storage account from LRS to GRS the way you'd flip a config flag, and what does that imply for planning?</summary>
Redundancy determines how many synchronous/asynchronous copies exist and where — changing it means provisioning new replication targets and copying all existing data across, which is a heavyweight, sometimes support-assisted operation, not a live setting. Plan the redundancy tier at account creation based on the actual disaster-recovery requirement, not as an afterthought to bolt on later.
</details>

<details><summary>An app needs a browser to upload a file directly to Blob storage without the file passing through your server. Should you use Entra RBAC or a SAS token, and why?</summary>
A user delegation SAS. The browser isn't running under your app's managed identity — it's an external, unauthenticated-to-Entra client — so RBAC (which requires an Entra token) doesn't apply. A time-boxed, scoped SAS is the correct tool for handing a specific capability to something outside your control plane.
</details>

<details><summary>A client is migrating an on-prem SQL Server database that runs nightly SQL Agent jobs and does cross-database joins against a second local database. Which Azure SQL offering fits, and what would make you reconsider?</summary>
SQL Managed Instance — it preserves SQL Agent, cross-database queries, and other instance-level features with minimal app rework. You'd reconsider only if the migration project also includes rewriting those instance-level dependencies away (moving SQL Agent jobs to an external scheduler, refactoring cross-database queries), in which case SQL Database becomes viable and cheaper.
</details>

<details><summary>Why is storing session state in Azure Cache for Redis Standard tier risky without a separate source of truth?</summary>
Standard tier Redis has no default durable persistence — a node failover or restart can lose data that was only ever in memory. Redis should sit in front of a durable store (SQL Database, Cosmos DB) as an accelerator, not serve as the only copy of anything you can't afford to lose.
</details>

<details><summary>A teammate proposes building a new analytics ingestion pipeline in classic Azure Data Factory in 2026. What's the one clarifying question worth asking before agreeing?</summary>
Whether Microsoft Fabric Data Factory is the intended target for new investment — new capabilities (mirroring, copy jobs, enhanced monitoring) are shipping in Fabric first and not backported to ADF, so a net-new build in classic ADF may be starting behind where the platform is headed. It's not wrong to use ADF (it's fully supported), but it's a decision worth surfacing rather than defaulting into.
</details>

<details><summary>What's the actual difference between choosing an access tier (Hot/Cool/Archive) and choosing a redundancy level (LRS/ZRS/GRS)?</summary>
Access tier is about retrieval frequency and cost — how often you touch the data and how fast you need it back. Redundancy is about disaster blast radius — what physical failure (disk, datacenter, region) the data survives. They're independent axes: you can have Archive+GZRS or Hot+LRS depending on both how often you read the data and how catastrophic losing it would be.
</details>

## Terms used

- **Storage Account** — see [../dictionary.md](../dictionary.md)
- **Blob storage / Azure Files / Queue storage / Table storage** — see [../dictionary.md](../dictionary.md)
- **Access tier (Hot/Cool/Cold/Archive)** — see [../dictionary.md](../dictionary.md)
- **Redundancy (LRS/ZRS/GRS/GZRS)** — see [../dictionary.md](../dictionary.md)
- **Shared Access Signature (SAS)** — see [../dictionary.md](../dictionary.md)
- **Data plane vs control plane** — see [../dictionary.md](../dictionary.md)
- **Azure SQL Database / Managed Instance / SQL Server on VM** — see [../dictionary.md](../dictionary.md)
- **Cosmos DB / Request Units (RU/s)** — see [../dictionary.md](../dictionary.md)
- **Azure Cache for Redis** — see [../dictionary.md](../dictionary.md)
- **Azure Data Factory / Synapse Analytics / Microsoft Fabric / OneLake** — see [../dictionary.md](../dictionary.md)

## Going deeper

- Data-plane identity depends on managed identities and `DefaultAzureCredential` covered in [L02-entra-id-and-managed-identities.md](./L02-entra-id-and-managed-identities.md) — read that first if RBAC scoping felt unfamiliar here.
- Private connectivity to storage accounts and SQL (Private Endpoints instead of public firewall rules) is covered in [L04-networking-and-private-connectivity.md](./L04-networking-and-private-connectivity.md).
- Provisioning these resources as code (Bicep/Terraform) rather than by hand is covered in [L06-iac-and-deployment.md](./L06-iac-and-deployment.md).
- Key Vault patterns for anything that still needs a secret (a legacy connection string you haven't migrated off yet) are covered in [L08-security-and-governance.md](./L08-security-and-governance.md).
- Composed availability and DR planning across these data services (region pairs, RTO/RPO) is covered in [L09-reliability-scale-and-cost.md](./L09-reliability-scale-and-cost.md).
- For cache-aside and other caching patterns applied against Azure Cache for Redis, see the [caching](../../caching/_index.md) guide.
- For query tuning once you're inside Azure SQL Database or Managed Instance, see the [query-optimization](../../query-optimization/_index.md) guide and the broader [sql-server](../../sql-server/_index.md) guide.
- For ETL/ELT pipeline design patterns that apply regardless of ADF vs Fabric, see [data-engineering-warehousing](../../data-engineering-warehousing/_index.md).
- For schema change management against Azure SQL over time, see [database-migrations-schema-evolution](../../database-migrations-schema-evolution/_index.md).
- If you're coming from AWS, the nearest map is: Blob storage ~ S3, Azure Files ~ EFS/FSx, Queue storage ~ SQS (simpler), Table storage ~ a lightweight DynamoDB, Cosmos DB ~ DynamoDB global tables (but multi-model), Azure Cache for Redis ~ ElastiCache for Redis, Azure SQL Database ~ RDS for SQL Server, ADF ~ Glue/Data Pipeline. See the full [aws](../../aws/_index.md) guide for the reverse direction.
