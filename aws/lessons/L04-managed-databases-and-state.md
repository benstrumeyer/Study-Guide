# Stateful Services: Managed Databases and Where State Lives
> **The hardest problem in distributed systems**: choosing where durable state lives — and accepting the tradeoffs that come with the answer.

**Tier:** Intermediate  ·  **Lesson handle:** Run an RDS instance in Multi-AZ mode, connect an app from a private subnet, take a manual snapshot, then trigger a failover and observe the DNS endpoint swing to the standby without changing the connection string.

---

## Intuition

Everything up to this point has been stateless. EC2 instances boot from AMIs, die, and get replaced. S3 objects are immutable blobs. IAM roles are ephemeral tokens. None of that requires you to care about *where* a byte lives after it was written.

Databases break that contract. When a row is committed to a database, it must survive power failures, network partitions, disk corruption, and availability-zone outages — and your application must be able to find it again on the exact same terms it left it. That is a fundamentally different engineering problem than deploying a web server.

The best analogy is safe-deposit boxes at a bank. A stateless compute workload is like a teller — you can add more tellers, route customers to any of them, and fire one without losing anything. The database is the vault. You cannot "scale out" the vault by nailing another box to the wall; you have to design the vault architecture deliberately, because a bad decision made on day one (the wrong engine, a poorly chosen partition key, a single-AZ deployment) is expensive or impossible to undo after data is inside it.

AWS gives you several vaults to choose from:

- **RDS** — the managed equivalent of running a familiar relational engine (PostgreSQL, MySQL, MariaDB, Oracle, SQL Server) yourself, but without touching the OS.
- **Aurora** — AWS's cloud-native relational engine, wire-compatible with MySQL and PostgreSQL but rebuilt from scratch around a distributed storage layer.
- **DynamoDB** — a fully managed key-value and document store that trades schema flexibility and SQL for boundless horizontal scale and single-digit-millisecond latency at any size.
- **ElastiCache** — a managed in-memory cache (Valkey, Redis OSS, or Memcached) that sits in front of your database to absorb reads.

Each vault has a different lock, a different backup process, and a different fire-rating. This lesson is about learning to read the label before you choose.

```mermaid
flowchart TD
    A[Need durable state?] -->|No, just speed up reads| CACHE[ElastiCache in front of DB]
    A -->|Yes| B{SQL / relational<br/>access patterns?}
    B -->|No — key lookup,<br/>flexible schema, huge scale| DDB[DynamoDB]
    B -->|Yes| C{Need >5 read replicas,<br/>near-zero storage ops,<br/>or sub-10ms replica lag?}
    C -->|Yes, and engine is<br/>MySQL/PostgreSQL-compatible| AUR[Aurora]
    C -->|No — vanilla engine,<br/>or need Oracle/SQL Server| RDS[Standard RDS]
```
**Takeaway: engine choice is a decision tree driven by access pattern and scale needs, not preference — DynamoDB for key-based scale, Aurora for HA-and-read-heavy relational, RDS for everything else (including Oracle/SQL Server).**

---

## What's Actually Happening

### RDS: A Managed Engine on Your Behalf

When you launch an RDS instance, AWS provisions an EC2-like host, installs the database engine you chose, configures storage backed by EBS (Elastic Block Store), and takes responsibility for patching, minor version upgrades, automated backups, and monitoring metrics. You never SSH into the host; you interact with the endpoint DNS name RDS gives you, and AWS manages everything underneath.

**Storage** is provisioned separately from compute. You choose an instance class (the CPU/RAM shape) and a storage volume (size and IOPS). General Purpose SSD (gp3) is the default and suits most workloads; Provisioned IOPS SSD (io1/io2) is for latency-sensitive OLTP. Storage can be auto-scaled upward (never downward automatically), and you can change instance class with a restart.

**Supported engines as of 2026:** PostgreSQL, MySQL, MariaDB, Oracle, SQL Server. Each engine runs its own version line with its own minor-version cadence. RDS manages the OS and engine but not the schema or queries — that is still your job.

**Read replicas** are asynchronous copies of the primary. They accept read traffic from a separate endpoint (`mydb.cluster-ro-xxxx.region.rds.amazonaws.com`), reducing read pressure on the primary. They are *not* failover targets for standard RDS Multi-AZ; they are read-scaling tools.

### Aurora: A Different Vault Design

Aurora looks like MySQL or PostgreSQL to your application — the wire protocol is identical — but the internals are entirely different.

**The distributed storage layer** is the key innovation. Aurora does not write to an EBS volume on a single instance. Instead, it writes across six storage nodes spread across three Availability Zones simultaneously. A write is acknowledged once four of the six nodes confirm it (a quorum). This means Aurora can tolerate losing an entire AZ, plus one additional node, without data loss. The storage layer self-heals: if a node fails, the quorum promotes a replacement automatically.

```mermaid
flowchart TD
    W[Writer instance] -->|write| AZ1
    W -->|write| AZ2
    W -->|write| AZ3
    subgraph AZ1[Availability Zone 1]
        N1[Storage node 1]
        N2[Storage node 2]
    end
    subgraph AZ2[Availability Zone 2]
        N3[Storage node 3]
        N4[Storage node 4]
    end
    subgraph AZ3[Availability Zone 3]
        N5[Storage node 5]
        N6[Storage node 6]
    end
    N1 -.-> Q[4-of-6 quorum ack'd]
    N2 -.-> Q
    N3 -.-> Q
    N4 -.-> Q
    N5 -.-> Q
    N6 -.-> Q
    Q --> ACK[Write acknowledged to app]
```
**Takeaway: Aurora survives losing a whole AZ plus one more node because every write needs only 4 of 6 cross-AZ copies to commit.**

The practical consequences:
- **Replication lag for Aurora read replicas is typically under 10 milliseconds**, compared to seconds on RDS because replicas share the same underlying storage layer — they don't ship binlogs across the network, they just replay storage operations from the shared log.
- **Storage auto-scales** in 10 GB increments automatically, up to 128 TiB. You never provision storage size for Aurora.
- **Aurora Serverless v2** allows compute to scale in fine-grained Aurora Capacity Units (ACUs), meaning the database scales up and down in response to actual load within seconds — useful for variable workloads. Serverless v1 had a cold-start problem; v2 largely eliminated it.
- **pgvector** is supported on Aurora PostgreSQL, enabling vector similarity search alongside relational data — increasingly useful for LLM-adjacent applications.

When should you choose Aurora over RDS?
- Multi-AZ is a hard requirement and you want zero operational storage management: Aurora.
- You need more than five read replicas (Aurora supports up to 15): Aurora.
- You are migrating an existing vanilla PostgreSQL or MySQL app and want zero code changes with no particular scale requirements: standard RDS is fine and slightly cheaper at low traffic.
- You need Oracle or SQL Server: RDS only — Aurora does not support them.

### DynamoDB: Access Patterns First, Schema Never

DynamoDB is not a relational database. There is no SQL, no joins, no schema enforced at write time. It is a managed key-value and document store that scales horizontally without you doing anything.

**The data model in one sentence:** every item in a table must have a partition key, and optionally a sort key. That is the entire required structure.

**How partitioning works:** DynamoDB hashes your partition key and routes each item to one of many internal partitions. Each partition handles a fixed throughput budget: approximately 3,000 Read Capacity Units (RCUs) and 1,000 Write Capacity Units (WCUs) per second. If all your writes land on the same partition key value, you hit that ceiling instantly — this is the "hot partition" problem and it is DynamoDB's most common failure mode.

**Access patterns must be decided up front.** Unlike a relational database where you can add an index later to support a new query, DynamoDB's physical layout is determined by the partition key you chose at table creation. You cannot change it after the table exists without migrating all data to a new table. This forces a discipline that experienced DynamoDB practitioners call "access-pattern-driven design": list every query your application will ever need to run, then design the table (keys, Global Secondary Indexes, sort key patterns) to serve all of them efficiently.

**Global Secondary Indexes (GSIs)** let you query by attributes other than the primary key. A GSI is essentially a separate projection of the table with its own partition key. They are eventually consistent by default.

**On-Demand vs Provisioned capacity:**
- **Provisioned:** you set RCU/WCU targets and pay for reserved capacity. Auto-scaling can adjust these targets, but it is not instantaneous. Best for predictable workloads.
- **On-Demand:** DynamoDB handles any traffic and you pay per request. More expensive per unit at sustained load, but no capacity planning. Best for spiky or unpredictable workloads.

**When DynamoDB is the right choice:**
- Very high throughput at any scale, with simple access patterns (look up by ID, look up by user, look up a session token).
- Serverless architectures where you want zero DB infrastructure.
- Session stores, leaderboards, IoT event streams, shopping carts.

**When DynamoDB is the wrong choice:**
- Ad-hoc queries (you need to filter by arbitrary combinations of fields — that requires scanning the whole table or GSIs for each pattern).
- Complex joins across entities.
- Strong consistency with complex transactions across many items (DynamoDB has transactions, but they are limited and expensive).
- When your team does not yet know their access patterns — the "figure it out with SQL first" argument is real.

### Multi-AZ: The Failover Mechanism

Multi-AZ is an RDS feature (not to be confused with Aurora's built-in multi-AZ storage). When you enable Multi-AZ on an RDS instance, AWS provisions a synchronous **standby replica** in a different Availability Zone. Every write committed to the primary is synchronously replicated to the standby before the write is acknowledged to the application. This means zero data loss on failover — the standby is always at the same transaction position as the primary.

**The standby is not readable.** It exists solely for failover. It is not an endpoint you point read traffic at. This is the key difference from a read replica.

**How failover works:**
1. RDS detects that the primary is unhealthy (failed health check, OS failure, AZ network disruption, or you manually trigger a failover via the console/CLI).
2. RDS promotes the standby to primary.
3. RDS updates the **CNAME record** of the DB instance's DNS endpoint to point at the new primary. The TTL on this record is set to 5 seconds to allow fast propagation.
4. Your application — which has always connected to the DNS endpoint, never a hard-coded IP — re-resolves the name and connects to the new primary.

```mermaid
sequenceDiagram
    participant App as Application
    participant DNS as RDS Endpoint (CNAME)
    participant Primary as Primary (AZ-a)
    participant Standby as Standby (AZ-b)

    App->>DNS: resolve myapp-postgres...rds.amazonaws.com
    DNS-->>App: IP of Primary
    App->>Primary: connect + queries
    Primary->>Standby: synchronous replication (every write)

    Note over Primary: Primary becomes unhealthy
    Primary--xApp: connection lost

    Standby->>Standby: RDS promotes standby to primary
    DNS->>DNS: CNAME repointed (TTL 5s)

    App->>DNS: re-resolve endpoint
    DNS-->>App: IP of new Primary (was Standby)
    App->>Standby: reconnect + queries resume
```
**Takeaway: the app never changes its connection string — RDS swings the DNS CNAME to the promoted standby, so failover is transparent as long as the app re-resolves DNS instead of caching an IP.**

**Total failover time** is typically 60–120 seconds for a Multi-AZ DB instance and around 35 seconds for a Multi-AZ DB cluster (a newer option with two readable standby instances). The ~35 second figure for the cluster variant comes from the fact that one of the standbys is already in the same AZ as a replica, reducing promotion latency.

**Critical application-side requirement:** your application must not cache the IP address of the DNS endpoint. If your JDBC connection pool or ORM resolves the hostname once at startup and caches the IP, it will keep sending traffic to the dead instance after failover. The fix is to set `socketTimeout` and `connectTimeout` appropriately, and ensure your connection pool retries DNS resolution on reconnect. Java applications are particularly susceptible because the JVM's default DNS cache TTL can be indefinite; set it to 60 seconds or less in production.

### Multi-AZ DB Cluster (the newer variant)

In late 2022, AWS introduced a second Multi-AZ option for RDS: the **Multi-AZ DB cluster**, which provisions one primary and two readable standby instances across three AZs. This reduces failover time to roughly 35 seconds and allows the standbys to serve reads. It is available for MySQL and PostgreSQL. Choose it for new deployments where you want faster failover and want to offload read traffic without Aurora's pricing.

### RDS Proxy: Smoothing the Reconnect Storm

After a failover, every application instance simultaneously tries to reconnect to the new primary, creating a reconnect storm that can overwhelm the database. **RDS Proxy** sits between your application and RDS and maintains a warm connection pool. During failover, the Proxy absorbs the connection storm: it queues incoming application requests and replays them against the new primary once it is healthy, reducing failover impact to a few seconds from the application's perspective. RDS Proxy is particularly useful for Lambda functions, which open and close connections on every invocation, and which can exhaust a database's connection limit rapidly.

### Backups, Snapshots, and Point-in-Time Recovery

RDS supports two distinct backup mechanisms, and understanding the difference matters operationally.

**Automated backups:**
- Taken once per day during a configurable backup window.
- Retained for 1–35 days (you configure the retention period; the default is 7 days for new instances).
- Enable **point-in-time recovery (PITR)**: you can restore to any second within the retention window. RDS does this by replaying transaction logs (binary logs for MySQL, WAL for PostgreSQL) against the most recent automated snapshot.
- The `LatestRestorableTime` is typically within 5 minutes of the current time.
- Restoring always creates a **new DB instance** — you cannot restore in-place. You point your application at the new endpoint after validating the restored data.

**Manual snapshots:**
- Taken on demand, at any time.
- Persist indefinitely (until you delete them), even after the source instance is deleted.
- You can copy snapshots across regions and accounts — this is the standard pattern for cross-region disaster recovery of relational state.
- Snapshots are stored in S3 (managed by RDS, not visible in your own S3 bucket) and billed at S3 storage rates.

**A note on RDS and automated backup configuration in 2026:** As of February 2026, AWS added the ability to configure backup retention and backup windows directly at snapshot restore time, giving you more flexibility when restoring to different environments with different retention requirements.

**DynamoDB backups:**
- **On-demand backups:** full table snapshots you trigger manually. Do not consume table throughput.
- **Point-in-time recovery:** enables continuous backups with 35-day retention. You can restore to any second in that window. Enabled per table, off by default — turn it on for production tables.
- Restoring DynamoDB PITR creates a new table, like RDS.

### ElastiCache: The Cache in Front of the Vault

ElastiCache is not a database — it is a cache that reduces the read pressure on your database. The mental model is simple: the first time a query runs, your application fetches the result from the database and writes it to the cache with a TTL. Subsequent requests for the same data are served from memory in sub-millisecond time without touching the database.

**As of 2026, ElastiCache supports three engines:**
- **Valkey** — an open-source, Redis-compatible key-value store maintained by the Linux Foundation and the now-recommended engine for new deployments. ElastiCache for Valkey is priced 20% lower than Redis OSS on node-based deployments and 33% lower on Serverless.
- **Redis OSS** — the original ElastiCache engine, fully supported but no longer the recommended default for new workloads.
- **Memcached** — simple, multi-threaded, no persistence, horizontal sharding. Use it when you need pure caching with no data structures beyond strings.

**Deployment modes:**
- **Serverless:** you create a cache in under a minute and pay per request and data stored. No capacity planning, scales automatically. Starting cost around $6/month.
- **Node-based clusters:** you provision instance types. Better for predictable, high-throughput workloads where you want deterministic performance.

**Caching patterns:**
- **Cache-aside (lazy loading):** application checks cache first; on miss, fetches from DB and populates cache. Stale data is possible until TTL expires.
- **Write-through:** application writes to cache and DB together. Data is always fresh but adds write latency.
- **Session store:** use ElastiCache to store user session state so that any application instance can serve any user — a key enabler of horizontal auto-scaling.

**Important:** ElastiCache is not a replacement for a database. It holds data in memory and does not provide the durability guarantees of RDS or DynamoDB. Always treat the cache as a performance layer, not a source of truth.

### The CAP Tradeoffs You Are Implicitly Accepting

Every choice in this lesson involves picking a position on the CAP triangle (Consistency, Availability, Partition tolerance — you can have at most two):

| Service / Mode | Tradeoff |
|---|---|
| RDS Multi-AZ | Strongly consistent. During failover, the database is briefly unavailable (60–120s). Availability sacrificed for consistency. |
| RDS Read Replica | Eventually consistent reads. Replicas lag the primary by seconds. Availability prioritized for reads. |
| Aurora | Near-synchronous replication (sub-10ms lag). Strong read-after-write consistency on the writer endpoint. |
| DynamoDB (strong) | `ConsistentRead=true` gives strong consistency from the primary partition. Slower and costs 2x RCUs. |
| DynamoDB (eventual) | Default. Reads may return stale data for a few hundred milliseconds. Half the RCU cost, higher availability. |
| ElastiCache | No consistency guarantee with the DB at all. Cache invalidation is your responsibility. |

Staff-level architects do not stumble into these tradeoffs accidentally. They state them explicitly in design documents and choose them deliberately.

---

## The Workflow (Copy This)

This walkthrough provisions a PostgreSQL RDS instance in Multi-AZ, connects to it from a private subnet, takes a manual snapshot, triggers a failover, and confirms the DNS endpoint swings to the standby.

**Prerequisites:** a VPC with at least two private subnets in different AZs, a bastion host or SSM-enabled EC2 instance in one of those subnets, and the AWS CLI configured with sufficient IAM permissions.

### Step 1 — Create a DB Subnet Group

A DB subnet group tells RDS which subnets it may place instances in. You need at least two subnets in different AZs for Multi-AZ to be possible.

```bash
aws rds create-db-subnet-group \
  --db-subnet-group-name my-db-subnet-group \
  --db-subnet-group-description "Private subnets for RDS" \
  --subnet-ids subnet-aaa111 subnet-bbb222
```

### Step 2 — Create a Security Group for the DB

Allow inbound PostgreSQL (port 5432) only from the security group attached to your application instances. Never open the DB to `0.0.0.0/0`.

```bash
# Create the SG
aws ec2 create-security-group \
  --group-name rds-sg \
  --description "RDS PostgreSQL access" \
  --vpc-id vpc-xxxxxx

# Allow app SG to reach port 5432
aws ec2 authorize-security-group-ingress \
  --group-id sg-rds-id \
  --protocol tcp \
  --port 5432 \
  --source-group sg-app-id
```

### Step 3 — Launch the RDS Instance in Multi-AZ Mode

```bash
aws rds create-db-instance \
  --db-instance-identifier myapp-postgres \
  --db-instance-class db.t3.medium \
  --engine postgres \
  --engine-version 16.3 \
  --master-username myuser \
  --master-user-password "$(openssl rand -base64 20)" \
  --allocated-storage 20 \
  --storage-type gp3 \
  --multi-az \                          # <-- this is the key flag
  --db-subnet-group-name my-db-subnet-group \
  --vpc-security-group-ids sg-rds-id \
  --backup-retention-period 7 \
  --no-publicly-accessible \
  --deletion-protection
```

Save the master password somewhere safe (Secrets Manager is the right answer — see the Pitfalls section). The instance will take 5–10 minutes to become available.

### Step 4 — Retrieve the Endpoint

```bash
aws rds describe-db-instances \
  --db-instance-identifier myapp-postgres \
  --query 'DBInstances[0].Endpoint'
```

You will see output like:
```json
{
  "Address": "myapp-postgres.xxxxxxxxxxxx.us-east-1.rds.amazonaws.com",
  "Port": 5432,
  "HostedZoneId": "Z2R2ITUGPM61AM"
}
```

This DNS name is your stable connection string. It will survive failovers.

### Step 5 — Connect from the Private Subnet

From your bastion or SSM session into an EC2 instance in the private subnet:

```bash
psql -h myapp-postgres.xxxxxxxxxxxx.us-east-1.rds.amazonaws.com \
     -U myuser \
     -d postgres
```

Run a trivial query to confirm connectivity:
```sql
SELECT version();
SELECT inet_server_addr();   -- note the IP of the current primary
```

Write down the IP address returned by `inet_server_addr()`. After failover, this will change.

### Step 6 — Take a Manual Snapshot

```bash
aws rds create-db-snapshot \
  --db-instance-identifier myapp-postgres \
  --db-snapshot-identifier myapp-postgres-pre-failover-$(date +%Y%m%d)
```

Wait for it to complete:
```bash
aws rds wait db-snapshot-completed \
  --db-snapshot-identifier myapp-postgres-pre-failover-$(date +%Y%m%d)
```

### Step 7 — Trigger a Failover

```bash
aws rds reboot-db-instance \
  --db-instance-identifier myapp-postgres \
  --force-failover
```

The `--force-failover` flag is what triggers the promotion of the standby. Without it, this is an ordinary reboot on the primary.

### Step 8 — Observe the DNS Swing

While the failover is in progress, run this loop from your bastion. Watch the IP change:

```bash
while true; do
  echo "$(date): $(dig +short myapp-postgres.xxxxxxxxxxxx.us-east-1.rds.amazonaws.com)"
  sleep 5
done
```

You will see the IP address change once — from the old primary's AZ to the standby's AZ. The DNS name stays the same. Your application connection string stays the same. The physical machine behind it changed.

Once the instance is back in `available` state:
```bash
aws rds describe-db-instances \
  --db-instance-identifier myapp-postgres \
  --query 'DBInstances[0].{Status:DBInstanceStatus,AZ:AvailabilityZone,MultiAZ:MultiAZ,SecondaryAZ:SecondaryAvailabilityZone}'
```

Reconnect via psql and run `SELECT inet_server_addr()` again. The IP is different. The endpoint is the same. That is Multi-AZ in action.

### Step 9 — Clean Up

```bash
# Disable deletion protection first
aws rds modify-db-instance \
  --db-instance-identifier myapp-postgres \
  --no-deletion-protection \
  --apply-immediately

aws rds delete-db-instance \
  --db-instance-identifier myapp-postgres \
  --skip-final-snapshot    # only safe because we have a manual snapshot from step 6
```

Snapshot and subnet group persist until you delete them explicitly.

---

## Produce the Artifact

The deliverable for this rung is a written **database design decision record** (DDR) for a hypothetical e-commerce application. Fill in each section honestly.

```markdown
# Database Design Decision Record: E-Commerce Order Service

## Access patterns (list every query this service needs)
1. Look up a single order by order_id
2. List all orders for a given user_id (sorted by created_at desc, paginated)
3. Update order status by order_id
4. Look up a product by product_id
5. Decrement product inventory by product_id (atomic)
6. Full-text search over order history by keyword

## Engine selection

### Orders table
- Engine chosen: ___
- Reasoning: ___
- Multi-AZ: yes / no — why: ___
- Read replicas: yes / no — why: ___

### Products table
- Engine chosen: ___
- Reasoning: ___

### Session store
- Engine chosen: ___
- Reasoning: ___

## Consistency tradeoffs accepted
- Order reads: strongly consistent / eventually consistent — why: ___
- Inventory decrement: how do you prevent oversell? ___

## Backup and recovery
- RTO (Recovery Time Objective): ___
- RPO (Recovery Point Objective): ___
- Backup retention period chosen: ___
- Is cross-region snapshot copy needed? Why/why not: ___

## CAP tradeoff statement
In one sentence each: what consistency guarantee does each data store you chose provide, and what do you give up?
```

A correct answer for this exercise uses at least two different AWS data stores (the full-text search requirement alone should force a choice), explicitly states the consistency model, and sets RPO/RTO targets that align with the backup retention period.

---

## Pitfalls

### Storing DB credentials as plaintext environment variables
**Problem:** Hard-coded credentials in application config or `.env` files are frequently leaked through source control, container image layers, or CloudWatch logs.
**Fix:** Store the master password in **AWS Secrets Manager** at creation time. RDS can rotate the secret automatically. Grant your application's IAM role `secretsmanager:GetSecretValue` on the specific secret ARN. The application fetches credentials at runtime and caches them with a short TTL. Never store a DB password in an environment variable you set manually.

### Assuming the standby is a read replica
**Problem:** "I have Multi-AZ, so I'll point my reporting queries at the standby."
**Fix:** The standby in a standard RDS Multi-AZ instance is not accessible. It is a hot warm spare. Read replicas are a separate construct with a separate endpoint. If you need readable standbys, use a Multi-AZ DB cluster or Aurora.

### Caching the RDS IP address in the application
**Problem:** The application resolves the RDS endpoint at startup and caches the IP. After failover, the cached IP still points to the old primary (which is now the standby or is unhealthy). The application cannot reconnect.
**Fix:** Always connect to the DNS hostname, never the IP. Set the JVM DNS cache TTL to 60 seconds or less (`networkaddress.cache.ttl=60` in `java.security`). Configure connection pool retry logic. Use RDS Proxy to absorb the reconnect storm for Lambda or high-concurrency workloads.

### DynamoDB hot partitions from low-cardinality partition keys
**Problem:** Using `status` (values: `PENDING`, `SHIPPED`, `DELIVERED`) as a partition key. Every write lands on one of three partitions. When order volume spikes, you throttle.
**Fix:** Use a high-cardinality key (`order_id` as a UUID is ideal). If you need to query by status, create a GSI with status as the partition key and add write sharding to the main table (e.g., append a random shard suffix: `PENDING#3`). This is uncomfortable but necessary.

### Designing DynamoDB tables relationally
**Problem:** Creating one table per entity (users, orders, products) and trying to join them in the application. This works at small scale and becomes a performance disaster at volume.
**Fix:** Consider single-table design for DynamoDB. Entities of different types coexist in the same table with a `PK`/`SK` composite key scheme that encodes entity type and relationship. This requires reading resources like the AWS Prescriptive Guidance on DynamoDB data modeling. The discipline is real and takes practice.

### Skipping automated backups or setting retention to 1 day
**Problem:** The default backup retention on some paths is 0 days (automated backups disabled), or teams set 1 day to save storage costs.
**Fix:** For any production database, set retention to at least 7 days. Enable DynamoDB PITR explicitly — it is off by default. The cost of 35-day backup storage is nearly always smaller than the cost of the incident where you need it and don't have it.

### Confusing RDS Multi-AZ with read scaling
**Problem:** Teams enable Multi-AZ expecting their read performance to improve. It does not.
**Fix:** Multi-AZ is purely a high-availability feature. The standby does not serve reads. To scale reads, add read replicas (separate endpoint) or place ElastiCache in front of your primary. These are orthogonal features that can be combined.

### Not setting `--deletion-protection`
**Problem:** Someone runs `delete-db-instance` or the wrong Terraform destroy and the primary database disappears.
**Fix:** Enable `DeletionProtection` on every production instance. Attempting to delete a protected instance fails. You must explicitly disable protection first, which adds a speed bump to accidental deletions. This is one of the cheapest guard rails available.

### ElastiCache as source of truth
**Problem:** The application writes to ElastiCache only, treating it as the durable store. A cache node failure loses data.
**Fix:** ElastiCache (even with persistence enabled on Redis) is not a database. Data may be evicted under memory pressure. Always treat the relational or DynamoDB store as the authoritative source. The cache is a performance layer in front of truth, not truth itself.

---

## Terms Used

- **RDS (Relational Database Service):** AWS's managed service for running traditional relational engines (PostgreSQL, MySQL, MariaDB, Oracle, SQL Server) without managing the underlying host OS.

- **Aurora:** AWS's cloud-native relational engine, MySQL- and PostgreSQL-compatible, backed by a distributed storage layer that writes six copies across three AZs and auto-scales storage.

- **Aurora Serverless v2:** Aurora compute that scales in fine-grained Aurora Capacity Units (ACUs) automatically in response to load, with no cold-start penalty.

- **DynamoDB:** AWS's fully managed key-value and document database. Scales horizontally without any infrastructure configuration. Requires access-pattern-driven design.

- **Partition key:** The attribute that DynamoDB hashes to determine which internal partition stores an item. Must be chosen for high cardinality to avoid hot partitions.

- **Sort key:** An optional second dimension of a DynamoDB primary key. Items with the same partition key are stored together, sorted by the sort key — enabling range queries within a partition.

- **GSI (Global Secondary Index):** A DynamoDB projection of a table using a different partition key. Allows queries against attributes other than the primary key. Eventually consistent by default.

- **Hot partition:** A DynamoDB anti-pattern where many requests concentrate on a single partition key value, throttling at the per-partition throughput limit (3,000 RCU / 1,000 WCU per second).

- **Multi-AZ:** An RDS feature that maintains a synchronous standby replica in a second AZ. On failure, RDS promotes the standby and updates the DNS CNAME. Zero data loss (RPO = 0), brief downtime (~60–120s for instance, ~35s for cluster).

- **Multi-AZ DB cluster:** A newer RDS option with one primary and two readable standbys across three AZs. Faster failover (~35s) and readable standbys, available for MySQL and PostgreSQL.

- **Read replica:** An asynchronous copy of an RDS primary, accessible via a separate read endpoint. Used to offload read traffic, not for failover. Replication lag is typically seconds for RDS, sub-10ms for Aurora.

- **PITR (Point-in-Time Recovery):** The ability to restore a database to any second within the backup retention window by replaying transaction logs against the last snapshot.

- **Automated backup:** Daily RDS snapshot taken during a backup window, enabling PITR. Retained for 1–35 days. Deleted when the instance is deleted (unless you promote them to manual snapshots first).

- **Manual snapshot:** An on-demand snapshot that persists until explicitly deleted, independent of instance lifecycle. Used for pre-change checkpoints, cross-region DR, and account migrations.

- **RPO (Recovery Point Objective):** The maximum acceptable age of data at the time of recovery. Multi-AZ + automated backups = RPO of ~5 minutes (last restorable time). Multi-AZ with synchronous standby = RPO of 0.

- **RTO (Recovery Time Objective):** The maximum acceptable time to restore service. Multi-AZ failover gives RTO of ~35–120 seconds. Restoring from a snapshot gives RTO of 15–30 minutes or more depending on database size.

- **ElastiCache:** AWS's managed in-memory cache service. Supports Valkey (recommended for new deployments), Redis OSS, and Memcached. Used as a read-aside cache in front of relational or DynamoDB databases.

- **Valkey:** An open-source, Redis-compatible key-value store stewarded by the Linux Foundation. As of 2026, it is the recommended ElastiCache engine for new deployments, priced lower than Redis OSS.

- **RDS Proxy:** A managed connection pooler that sits between your application and RDS. Multiplexes application connections into a smaller number of DB connections, reduces reconnect storms during failover, and integrates with Secrets Manager.

- **DB Subnet Group:** An RDS construct that specifies which VPC subnets RDS may place instances in. Must span at least two AZs to enable Multi-AZ.

- **CAP theorem:** A theoretical framework stating that a distributed data store can guarantee at most two of: Consistency (every read sees the latest write), Availability (every request receives a response), and Partition tolerance (the system continues operating during network partitions).

- **Deletion protection:** An RDS and Aurora flag that prevents an instance from being deleted until protection is explicitly disabled. A free guard rail against accidental data loss.

---

## Going Deeper

**Immediate practice:**
- Complete the DDR artifact above for a real service you have built or are building. The exercise of listing every access pattern before choosing an engine is the entire point.
- Read the [AWS DynamoDB Developer Guide on partition key design](https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/bp-partition-key-design.html) — the section on write sharding is the conceptual unlock for high-throughput DynamoDB.
- Run the Multi-AZ failover workflow above in a personal AWS account and measure the actual time between the `reboot-db-instance` call and the first successful reconnect.

**Deepen on Aurora:** The [Aurora FAQ](https://aws.amazon.com/rds/aurora/faqs/) explains the quorum write mechanism in plain language. Understanding why Aurora can survive losing an entire AZ informs your resilience reasoning for the later rungs.

**Deepen on DynamoDB single-table design:** Alex DeBrie's *The DynamoDB Book* is the canonical resource. The AWS Prescriptive Guidance on DynamoDB data modeling is free and thorough.

**Bridge to rung 5:** You now have durable state. The next challenge is what happens to the system *around* that state when load spikes or a service fails. Rung 5 introduces serverless compute (Lambda), queues (SQS), and event-driven glue (SNS, EventBridge) — the architectural patterns that let the stateful core you just built absorb traffic bursts gracefully, and where at-least-once delivery and idempotency become the central engineering problems.
