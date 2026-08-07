# The Three Primitives: Compute, Storage, and a Network to Put Them In

> **The irreducible building blocks**: Every AWS workload is ultimately a box, a disk, a bucket, and a network — learn these and you have the foundation for every service on the platform.

**Tier:** Novice  ·  **Lesson handle:** Stand up a public web server serving a file from S3, then prove that the instance store is wiped on stop while the EBS volume survives.

---

## Intuition

Imagine you are setting up a small office from scratch. Before any software, any database, any workflow — you need three physical things: a computer to run code on, somewhere to store files, and a network so that machine can talk to the outside world. Everything else is built on top of those three.

AWS is the same. Strip away the 200-plus services and you find three irreducible categories:

- **Compute** — a virtual machine that runs your code (EC2)
- **Storage** — somewhere durable for bytes to live (EBS for the disk attached to that machine, S3 for files that live independently of any machine, EFS for a shared file system)
- **Networking** — the wiring that connects your machine to itself, to other machines, and to the internet (VPC, subnets, route tables, gateways, security groups)

The lesson-ending artifact asks you to wire all three together: a VPC provides the office floor plan, EC2 is the computer on the floor, EBS is the local hard drive, and S3 is the shared filing cabinet in the cloud. When you can do that — and explain what happens to each storage layer when the machine stops — you own the foundation.

One important mindset shift before going further: in AWS, *every* operation is an API call. When you click "Launch Instance" in the console, you are sending a `RunInstances` API call to the EC2 control plane in a specific Region. When that instance starts, it is talking to EBS storage APIs, and its network interface card is a software abstraction managed by VPC APIs. Nothing here is physical hardware you can touch. That means every behavior, every limit, every quirk is programmable and auditable — which is the core promise of the cloud and the reason the rest of this curriculum exists.

---

## What's Actually Happening

### EC2: Elastic Compute Cloud

An EC2 *instance* is a virtual machine running on AWS-managed physical hardware. You never see the host; you interact only with the virtualized surface.

**AMIs (Amazon Machine Images)** are the templates. An AMI specifies the operating system, the initial root volume contents, and optionally pre-installed software. When you launch an instance you are telling EC2: "stamp a new VM from this template, on this instance type, in this subnet." AMIs are Region-scoped — to use the same image in another Region you must copy it there.

**Instance families** organize the hardware underneath. In 2026, EC2 spans over 850 configurations. The families that matter most early:

| Family | Purpose | Example types |
|--------|---------|--------------|
| **T** (burstable) | Dev/test, low-baseline workloads that occasionally spike | t3.micro, t4g.small |
| **M** (general purpose) | Balanced CPU/memory for web servers, small DBs | m7g.large, m7i.large |
| **C** (compute optimized) | CPU-heavy: batch, scientific, high-traffic web | c7g.xlarge, c7i.xlarge |
| **R** (memory optimized) | Large in-memory datasets, caches, analytics | r7g.2xlarge |
| **I** (storage optimized) | NVMe local disks, latency-sensitive DBs | i4i.xlarge |
| **P/G** (accelerated) | GPUs for ML training/inference | p4d.24xlarge, g6.xlarge |

The naming convention follows a pattern: `[family][generation][processor][extra-flags].[size]`. So `m7g.large` is the M family, 7th generation, Graviton processor (AWS's own ARM chip), large size. The `g` suffix consistently means Graviton; `i` means Intel; `a` means AMD. Graviton4 (used in 8th-generation instances) and Intel Xeon 6 (Granite Rapids) are the current top-generation processors as of 2026, delivering roughly 30% better price-performance than their predecessors.

**Key pairs** are RSA or ED25519 keypairs used for SSH access. AWS stores the public key; you keep the private key. You assign a key pair at launch. Lose the private key and you cannot SSH in — period. For production systems, most teams use AWS Systems Manager Session Manager (SSM) instead, which requires no open port 22 at all and logs every session. But understanding key pairs is important because the mental model — public key on the server, private key on the client — is fundamental to cloud access patterns.

### Storage: Block, Object, and File

AWS offers three fundamentally different storage models. They are not interchangeable; confusing them leads to real outages and unnecessary cost.

#### EBS — Elastic Block Store (block storage)

EBS volumes are network-attached block devices. Think of them as a USB drive that lives in the AWS network rather than in the machine's chassis. They are attached to exactly one EC2 instance at a time (with the exception of multi-attach io2 volumes used for specialized clustered workloads). They persist independently of the instance — if you stop or terminate the instance, the EBS volume survives unless you explicitly told it not to.

Current EBS volume types:

- **gp3** — The default for most workloads. As of late 2025 updates: baseline 3,000 IOPS and 125 MiB/s throughput, provisionable up to 80,000 IOPS and 2,000 MiB/s, max size 64 TiB. IOPS and throughput can be scaled independently of volume size — this was the key improvement over gp2, where IOPS were locked to 3 IOPS/GB.
- **io2 Block Express** — For mission-critical transactional databases requiring consistent low-latency at high IOPS (up to 256,000 IOPS). Carries a 99.999% durability SLA (five nines of durability), one step above gp3.
- **st1** — Throughput-optimized HDD. Sequential big-data workloads, log processing. Cheaper per GB but high latency for random access. Cannot be used as a boot volume.
- **sc1** — Cold HDD. Cheapest storage, for data accessed less than once per day.

gp3 is the right default. Use io2 when you can articulate exactly why you need more IOPS than gp3 can deliver.

EBS volumes live within a single Availability Zone. If you want your data in another AZ, you create a snapshot (stored in S3 internally) and restore from it in the target AZ.

#### Instance Store — Ephemeral block storage

Some EC2 instance types (the I family most prominently, and some M and C types) ship with NVMe SSDs that are physically attached to the host machine. This is the instance store. It is blindingly fast — sub-100 microsecond latency because there is no network hop. But it is ephemeral: **when the instance stops, hibernates, or terminates, the data is gone.** Not soft-deleted — gone. The hardware is returned to the fleet.

Instance store survives a *reboot* (the OS restarts but the instance keeps its host assignment). It does not survive a *stop/start* (the instance moves to a different physical host).

```mermaid
stateDiagram-v2
    [*] --> Running
    Running --> Running: Reboot (same host)\ninstance store persists
    Running --> Stopped: Stop (host released)\ninstance store WIPED
    Stopped --> Running: Start (new host assigned)\ninstance store empty
    Running --> Terminated: Terminate\ninstance store WIPED
    Stopped --> Terminated: Terminate
    Terminated --> [*]
```

**Only a reboot keeps instance store data — stop, start, and terminate all reassign the host and wipe it, while the EBS volume rides along untouched through every one of these transitions.**

The lesson artifact is designed to make you feel this distinction viscerally: you will write a file to instance store, stop the instance, start it back up, and find the file gone — while the file you wrote to EBS remains intact.

Valid uses for instance store: shuffle space for Spark, temp sort buffers for databases, Redis cache that you can rebuild from a backing store. Invalid use: anything you care about keeping.

#### S3 — Simple Storage Service (object storage)

S3 is not a filesystem. It is a flat key-value store where the keys look like paths (`images/2024/photo.jpg`) and the values are opaque blobs of bytes. There are no directories — the slashes in key names are cosmetic. You cannot rename an object in-place; you copy it to a new key and delete the old one. There is no partial-write: an object either exists fully or it does not.

What S3 offers in exchange is extraordinary scale and durability:

- **11 nines of durability** (99.999999999%) — AWS achieves this by storing objects redundantly across a minimum of three Availability Zones for Standard class. To put it in concrete terms: if you store ten million objects, you expect to lose one object every 10,000 years.
- **Near-infinite capacity** — no pre-provisioning, no capacity planning, no quotas on total storage.
- **Independent of any EC2 instance** — your instance can die and your S3 data is completely unaffected.

S3 storage classes trade cost for retrieval speed and availability SLA:

| Class | Availability | Retrieval | Use case |
|-------|-------------|-----------|----------|
| Standard | 99.99% | Milliseconds | Actively accessed data |
| Standard-IA | 99.9% | Milliseconds | Infrequently accessed, but needs fast retrieval |
| One Zone-IA | 99.5% | Milliseconds | Non-critical, reproducible data (single AZ) |
| Glacier Instant Retrieval | 99.9% | Milliseconds | Archive with rare access |
| Glacier Flexible Retrieval | 99.99% | Minutes to hours | Archive, cost matters more than speed |
| Glacier Deep Archive | 99.99% | Up to 12 hours | Long-term compliance archive |

**S3 Intelligent-Tiering** automatically moves objects between Standard and IA tiers based on access patterns — a pragmatic choice when access frequency is unpredictable.

The key S3 concepts to internalize:

- **Bucket**: a named container for objects, globally unique across all of AWS (the namespace is shared). Buckets are associated with a Region.
- **Key**: the full "path" of the object within the bucket. `my-bucket/images/logo.png` — `images/logo.png` is the key.
- **Versioning**: when enabled, S3 retains every version of every object. Deletes create delete markers instead of actually deleting. This is your first line of defense against accidental deletion.
- **Bucket policies vs IAM policies**: both can grant or deny access to S3 objects. Bucket policies are resource-based (attached to the bucket). IAM policies are identity-based (attached to users, roles). Both must allow an action for cross-account access to succeed. We explore the evaluation engine in depth in Rung 8.
- **Pre-signed URLs**: a time-limited URL that carries an HMAC signature. Anyone with the URL can perform the specified action (GET, PUT) without having AWS credentials. Used constantly for letting users upload files or download private objects without making the bucket public.

A word on eventual consistency that used to bite beginners: as of December 2020, S3 offers **strong read-after-write consistency** for all operations (PUTs, DELETEs, and list operations) in all Regions. An object you just wrote is immediately visible to any subsequent GET. The old eventual-consistency caveats you may encounter in older blog posts and Stack Overflow answers are obsolete.

#### EFS — Elastic File System (file storage)

EFS is a managed NFS (Network File System) file system that can be mounted simultaneously by multiple EC2 instances. It scales automatically with usage, spans multiple AZs within a Region, and presents a standard POSIX filesystem interface. It costs more per GB than EBS but eliminates the "which instance owns this disk" coordination problem. It is the right choice for shared content repositories, CMS media stores, machine learning training data shared across a fleet, and containerized workloads where multiple containers need to read and write a common set of files.

For this lesson, EFS is introduced but not exercised in the hands-on — it shows up more naturally in the scaling and containers rungs ahead.

### VPC: Your Private Network

Every EC2 instance, every RDS database, every Lambda function that needs network isolation lives inside a VPC. A VPC is a software-defined private network that you own within a Region. It is logically isolated from every other AWS customer's VPC and from the public internet — until you explicitly punch holes in it.

**CIDR block**: When you create a VPC you assign it a private IP range in CIDR notation (e.g., `10.0.0.0/16`). This gives you 65,536 IP addresses to slice up. RFC 1918 ranges (`10.0.0.0/8`, `172.16.0.0/12`, `192.168.0.0/16`) are the conventional choices because they do not conflict with public internet addresses.

**Subnets**: A subnet is a slice of your VPC's CIDR block, scoped to a single Availability Zone. `10.0.1.0/24` carved out of your `10.0.0.0/16` gives 256 addresses in one AZ. You typically create at least one public subnet and one private subnet per AZ you care about. The AZ pinning is important: an EC2 instance launched in `us-east-1a` can only attach an EBS volume also in `us-east-1a`.

**Public vs private subnets**: The distinction is not a tag or a flag — it is a routing decision. A subnet is public if its route table contains a default route (`0.0.0.0/0`) pointing to an Internet Gateway. A subnet is private if its default route points to a NAT Gateway (or has no default route at all). Instances in a public subnet can receive inbound traffic from the internet (if their security group allows it). Instances in a private subnet can initiate outbound connections through the NAT Gateway, but no inbound traffic can reach them from the internet.

```mermaid
flowchart TD
    A["Subnet's route table"] --> B{"Default route 0.0.0.0/0 exists?"}
    B -->|"Target: Internet Gateway"| C["Public subnet"]
    B -->|"Target: NAT Gateway"| D["Private subnet"]
    B -->|"No default route"| D
    C --> E["Inbound from internet allowed,\nif security group permits"]
    D --> F["Outbound via NAT only;\nno unsolicited inbound"]
```

**Public vs. private is decided entirely by where the subnet's default route points — nothing else about the subnet configuration matters.**

**Internet Gateway (IGW)**: A horizontally scaled, redundant AWS-managed component that you attach to your VPC. It provides the target for the public subnet's default route. There is no capacity to provision, no bandwidth limit, no single point of failure. One IGW per VPC.

**NAT Gateway**: A managed NAT service that lives in a public subnet and has an Elastic IP. Private-subnet instances route outbound internet traffic through it. It is not free — you pay per hour and per GB of data processed. A NAT Gateway is AZ-scoped; for true AZ independence you deploy one per AZ. (A NAT Instance is the DIY alternative — an EC2 instance configured as a NAT — but it is fragile and no longer recommended for production.)

**Route Tables**: Every subnet has an associated route table. A route table is just a list of destination CIDR ranges and their targets (local, an IGW, a NAT Gateway, a Transit Gateway, etc.). The `local` route is always present and handles traffic within the VPC. You add a `0.0.0.0/0 → igw-xxxxxxxx` entry to make a subnet public. Multiple subnets can share a route table; each subnet can have exactly one route table.

**Security Groups**: Stateful, instance-level firewalls. You define inbound and outbound rules by protocol, port range, and source/destination (CIDR or another security group ID). "Stateful" means: if you allow an inbound connection on port 80, the response traffic is automatically allowed outbound without an explicit rule. Security groups are the primary traffic control mechanism in practice. They default to denying all inbound and allowing all outbound — you only add allow rules, never deny rules.

**NACLs (Network Access Control Lists)**: Stateless, subnet-level firewalls. Unlike security groups, NACLs evaluate inbound and outbound rules independently (no connection tracking). Rules are numbered and processed in ascending order; the first match wins. Because they are stateless, if you allow inbound TCP on port 80 you must also explicitly allow outbound on the ephemeral port range (1024–65535) for the response traffic. In practice, most teams leave NACLs at their default (allow all) and rely on security groups. NACLs are most useful when you need an explicit subnet-wide DENY rule — something security groups cannot express — or when you need a backstop layer of defense between subnets.

The mental model for security groups vs NACLs: security groups are like the lock on your front door (applies to the specific instance, stateful), NACLs are like the security checkpoint at the building entrance (applies to everyone in the subnet, stateless).

**Elastic IP (EIP)**: A static public IPv4 address that you allocate to your account and associate with an instance or a NAT Gateway. Without an EIP, a public IP assigned to an instance changes every time the instance stops and starts. EIPs are free while in use; AWS charges if you hold one that is not attached to a running instance (to discourage address hoarding).

**Default VPC**: Every AWS account comes with a default VPC in every Region. It has a public subnet in every AZ, an Internet Gateway already attached, and a default security group. It is a convenience for getting started quickly. For anything production-grade, create a purpose-built VPC. The default VPC is fine for this lesson.

---

## The Workflow (copy this)

This procedure creates a VPC with a public subnet, launches an EC2 web server, serves a file from S3, and then proves the instance store vs EBS durability distinction. Follow the steps in order. Approximate time: 60–90 minutes.

### Step 1 — Create your VPC and public subnet

```
1. Open the VPC console → Your VPCs → Create VPC.
   - Name: lesson-02-vpc
   - IPv4 CIDR: 10.0.0.0/16
   - Leave IPv6 disabled.
   - Tenancy: Default
   - Create VPC.

2. Create a subnet:
   - Name: lesson-02-public-1a
   - VPC: lesson-02-vpc
   - AZ: pick the first AZ in your Region (e.g., us-east-1a)
   - IPv4 CIDR: 10.0.1.0/24

3. Enable auto-assign public IPv4 on the subnet:
   - Select the subnet → Actions → Edit subnet settings
   - Check "Enable auto-assign public IPv4 address"

4. Create and attach an Internet Gateway:
   - Internet Gateways → Create → Name: lesson-02-igw → Create
   - Actions → Attach to VPC → lesson-02-vpc

5. Update the route table:
   - Route Tables → find the route table associated with lesson-02-vpc
   - Select it → Routes tab → Edit routes
   - Add route: Destination 0.0.0.0/0, Target: lesson-02-igw
   - Associate this route table with lesson-02-public-1a if not already associated
     (Subnet Associations tab → Edit → check lesson-02-public-1a)
```

### Step 2 — Create a security group

```
1. Security Groups → Create security group
   - Name: lesson-02-web-sg
   - VPC: lesson-02-vpc
   - Inbound rules:
       HTTP (TCP 80)   — Source: 0.0.0.0/0
       HTTPS (TCP 443) — Source: 0.0.0.0/0
       SSH (TCP 22)    — Source: My IP   (do not open 0.0.0.0/0)
   - Outbound: leave the default (All traffic allowed)
   - Create security group.
```

### Step 3 — Create an S3 bucket and upload a file

```
1. S3 console → Create bucket
   - Name: lesson-02-web-<your-account-id>  (must be globally unique)
   - Region: same Region as your EC2 will be
   - Block all public access: LEAVE CHECKED (we will serve via the EC2 instance, not directly)
   - Create bucket.

2. Create a file locally:
   echo "Hello from S3 + EC2" > index.html

3. Upload index.html to the bucket root.
```

### Step 4 — Launch the EC2 instance

```
1. EC2 console → Launch Instances
   - Name: lesson-02-web-server
   - AMI: Amazon Linux 2023 (arm64 if you pick t4g, x86_64 for t3)
   - Instance type: t3.micro (free tier eligible) or t4g.micro (Graviton, slightly cheaper)
   - Key pair: create or select an existing key pair; download the .pem if new
   - Network: lesson-02-vpc
   - Subnet: lesson-02-public-1a
   - Auto-assign public IP: Enable
   - Security group: lesson-02-web-sg
   - Storage: leave the default 8 GiB gp3 root EBS volume

2. Advanced details → IAM instance profile:
   - Create a new IAM role (or use an existing one) with the AWS-managed policy
     "AmazonS3ReadOnlyAccess". Attach it here.
   (This is the correct way to grant S3 access — a role, never hardcoded keys.)

3. Launch instance. Wait until Instance State = running and Status Checks = 2/2 passed.
```

### Step 5 — SSH in and serve the web page

```bash
# From your local machine (replace with your public IP and key path)
chmod 400 ~/Downloads/your-key.pem
ssh -i ~/Downloads/your-key.pem ec2-user@<instance-public-ip>

# Once inside the instance:
sudo dnf update -y
sudo dnf install -y httpd awscli

# Fetch your index.html from S3 using the instance role (no credentials needed)
aws s3 cp s3://lesson-02-web-<your-account-id>/index.html /var/www/html/index.html

# Start Apache
sudo systemctl enable --now httpd

# Verify locally
curl http://localhost
# Should print: Hello from S3 + EC2
```

Now open `http://<instance-public-ip>` in your browser. You should see your HTML file.

### Step 6 — Write to instance store and EBS, then prove durability

Not all instance types have instance store. If your t3.micro has no instance store, there are two options: (a) launch an additional instance of type `m5d.large` or `c5d.large` which includes NVMe instance store, or (b) observe the concept by writing to `/tmp` (which is on the root EBS volume) and a separate attached EBS volume.

**If you have an instance store (e.g., m5d.large):**

```bash
# The instance store is typically available at /dev/nvme1n1 — check with:
lsblk

# Mount it
sudo mkfs.ext4 /dev/nvme1n1
sudo mkdir /mnt/ephemeral
sudo mount /dev/nvme1n1 /mnt/ephemeral

# Write a file to instance store
echo "I will vanish on stop" | sudo tee /mnt/ephemeral/test.txt

# Write a file to EBS root volume
echo "I will survive stop" | sudo tee /var/www/html/ebs-test.txt

# Confirm both files exist
cat /mnt/ephemeral/test.txt
cat /var/www/html/ebs-test.txt
```

**Stop the instance** (not reboot — stop) in the EC2 console. Wait for it to fully stop.

**Start the instance again.** Wait for 2/2 status checks.

**SSH back in** (the public IP may have changed — grab the new one from the console):

```bash
# Check instance store — it is gone
ls /mnt/ephemeral/        # directory exists but is empty (or mount is gone entirely)

# Check EBS root — still there
cat /var/www/html/ebs-test.txt   # prints: I will survive stop
```

The instance store was wiped when the VM was reassigned to a different physical host. The EBS volume survived because it lives on the network, not on the host.

### Step 7 — Clean up to avoid ongoing charges

```
1. Terminate the EC2 instance (Actions → Instance State → Terminate)
2. Delete the EBS volume if it was not set to delete on termination
3. Delete the S3 bucket (empty it first, then delete)
4. Detach and delete the Internet Gateway
5. Delete the VPC (this also removes subnets, route tables, security groups)
6. Release any Elastic IPs you allocated
```

---

## Produce the Artifact

The proof artifact for this rung is a screenshot (or terminal output) showing all four of the following:

1. `curl http://<public-ip>` returning the content of your S3-hosted `index.html` — proving compute, storage, and networking are wired together.
2. `cat /mnt/ephemeral/test.txt` (or equivalent) **before** stop — file exists.
3. `ls /mnt/ephemeral/` **after** stop/start — file is gone.
4. `cat /var/www/html/ebs-test.txt` **after** stop/start — file still exists.

If you are working through this curriculum in a team, share the four terminal screenshots and narrate what each one proves. If you are working alone, write a two-paragraph summary explaining the observation and why it matters for production system design.

---

## Pitfalls

**Pitfall 1: Hardcoding AWS credentials into user data or on the instance**

The most common beginner mistake when connecting EC2 to S3 is running `aws configure` on the instance and pasting in an access key and secret. Those credentials now live in `~/.aws/credentials` on the instance, and if anyone gets shell access they have your keys. The fix is what you did in Step 4: attach an IAM role to the instance. The EC2 instance metadata service (IMDS) dispenses temporary credentials automatically and rotates them. No credentials to leak.

**Pitfall 2: Confusing stop with reboot — and trusting instance store after a reboot**

Stop/start migrates the instance to a new physical host. Reboot keeps it on the same host. Instance store survives a reboot but not a stop. Relying on instance store for anything important because "I only ever reboot, never stop" is a ticking clock — Auto Scaling, spot interruptions, and host maintenance events all trigger stop/start events without warning.

**Pitfall 3: Subnet is public on paper but instances cannot reach the internet**

The two most common causes: (a) the route table was not associated with the subnet — the subnet got the main route table, which has no IGW route; (b) auto-assign public IPv4 was not enabled and the instance launched with only a private IP. Check: does the instance have a public IP? Does the subnet's route table have `0.0.0.0/0 → igw`?

**Pitfall 4: Security group blocks port 80 but you are testing from a browser that upgrades to HTTPS**

Modern browsers auto-upgrade `http://` to `https://`. If you only opened port 80, the browser redirect to 443 fails. Test with `curl http://<ip>` (note the explicit `http://`) to avoid this. Alternatively, open both ports 80 and 443 in your security group and install a cert — but for a learning environment, `curl` with `http://` is sufficient.

**Pitfall 5: S3 bucket name collision**

S3 bucket names are globally unique across all AWS customers in a partition. `my-bucket` is taken. `test` is taken. `web-server` is taken. Append your account ID, a random suffix, or your domain name: `lesson-02-web-123456789012`. The creation will fail immediately with a clear error if the name is taken — this is not a subtle failure.

**Pitfall 6: Assuming gp2 when you should be using gp3**

Some older documentation, CloudFormation templates, and tutorials still default to gp2. When creating EBS volumes today, default to gp3. It is cheaper per GB and allows you to independently tune IOPS and throughput without paying for more storage capacity. The only reason to use gp2 is if you have an existing volume you have not migrated.

**Pitfall 7: Forgetting that EBS volumes are AZ-local**

You cannot attach an EBS volume in `us-east-1a` to an instance in `us-east-1b`. This surprises engineers coming from SAN environments. To move data between AZs, take an EBS snapshot (which lands in S3 and is Region-wide), then restore it in the target AZ. Automated snapshots and cross-Region copy are how you accomplish cross-AZ and cross-Region EBS data movement.

**Pitfall 8: Leaving resources running after the lesson**

An `m5d.large` instance costs real money per hour. An unattached EIP costs money. S3 buckets do not cost anything just sitting there, but the data in them does. The clean-up step is not optional — treat it as part of the lesson to build the habit.

---

## Terms Used

- **EC2 (Elastic Compute Cloud)** — AWS's virtual machine service. An EC2 instance is a running VM; you choose the instance type, AMI, and network placement.
- **AMI (Amazon Machine Image)** — A snapshot template containing an OS, launch permissions, and block device mappings. The blueprint for an EC2 instance.
- **Instance family** — A grouping of instance types with a shared performance characteristic (general purpose, compute optimized, memory optimized, etc.). Families have multiple generations (M5, M6, M7) and processor variants (Intel, AMD, Graviton).
- **Instance type** — The specific configuration of CPU, memory, network bandwidth, and storage available to an EC2 instance (e.g., `t3.micro`, `m7g.large`).
- **Key pair** — An RSA or ED25519 keypair used for SSH authentication. AWS stores the public key; you keep the private `.pem` file.
- **EBS (Elastic Block Store)** — Network-attached block storage for EC2. Persists independently of the instance lifecycle. Comes in SSD (gp3, io2) and HDD (st1, sc1) varieties.
- **gp3** — The current default general-purpose SSD EBS volume type. Decouples IOPS and throughput from volume size; baseline 3,000 IOPS and 125 MiB/s.
- **Instance store** — NVMe SSDs physically attached to the EC2 host machine. Extremely fast, but ephemeral: data is lost on stop, termination, or host failure. Survives reboots.
- **Ephemeral** — Temporary; does not survive the instance lifecycle beyond a reboot. Describes instance store storage.
- **S3 (Simple Storage Service)** — AWS's object storage. Stores arbitrary-size blobs (objects) addressed by a globally unique bucket name plus a key string. 11 nines of durability.
- **Bucket** — A named container for S3 objects. Globally unique across all AWS accounts. Associated with a specific Region.
- **Object key** — The unique identifier for an object within an S3 bucket. Often looks like a path but is a flat string.
- **Storage class** — An S3 tier that trades retrieval speed and availability SLA for cost (Standard, Standard-IA, Glacier, etc.). All classes share the same 11-nines durability guarantee.
- **EFS (Elastic File System)** — A managed NFS file system that can be mounted by multiple EC2 instances simultaneously and scales automatically.
- **VPC (Virtual Private Cloud)** — A logically isolated software-defined network you own within an AWS Region. All compute resources are launched into a VPC.
- **CIDR block** — The IP address range assigned to a VPC or subnet, expressed in CIDR notation (e.g., `10.0.0.0/16`).
- **Subnet** — A slice of the VPC CIDR range, scoped to a single Availability Zone. Can be public (routes to an IGW) or private (routes to a NAT Gateway or nothing).
- **Public subnet** — A subnet whose route table contains a default route (`0.0.0.0/0`) pointing to an Internet Gateway, allowing instances to receive inbound internet traffic.
- **Private subnet** — A subnet with no direct internet route. Instances can reach the internet via a NAT Gateway but cannot receive unsolicited inbound connections.
- **Internet Gateway (IGW)** — A fully managed, horizontally scaled gateway that connects a VPC to the public internet. One per VPC; no capacity to provision.
- **NAT Gateway** — A managed network address translation service that allows private-subnet instances to initiate outbound internet connections while blocking inbound.
- **Route table** — A list of routing rules (destination CIDR → target) associated with one or more subnets. Determines where traffic is sent.
- **Security group** — A stateful, instance-level firewall. Rules are allow-only (no explicit denies). Connection tracking means return traffic is automatically permitted.
- **NACL (Network Access Control List)** — A stateless, subnet-level firewall. Rules are numbered, processed in order, and support both allow and deny. Requires explicit rules for both request and response traffic.
- **Elastic IP (EIP)** — A static public IPv4 address you can allocate to your account and associate with an EC2 instance or NAT Gateway.
- **Pre-signed URL** — A time-limited URL with an embedded HMAC signature that grants the holder permission to perform a specific S3 operation (GET or PUT) without AWS credentials.
- **IAM role (on EC2)** — An identity attached to an EC2 instance that the instance metadata service uses to vend temporary credentials. The correct way to grant EC2 access to other AWS services.
- **IMDS (Instance Metadata Service)** — An HTTP endpoint (`169.254.169.254`) accessible only from within an EC2 instance that returns instance metadata and temporary role credentials.

---

## Going Deeper

**Practice variations on the artifact:**

- Serve a different file per S3 prefix, and add a path-based rule in Apache that proxies `/static/*` requests directly to an S3 pre-signed URL. This previews the CDN and origin patterns you will encounter with CloudFront.
- Launch a second instance in a *private* subnet. Confirm it cannot be reached from the internet but can reach S3 via a NAT Gateway (you will need to create one). Observe the cost: the NAT Gateway charges per GB of data processed.
- Create an additional EBS volume (not the root volume), attach it to your instance, format and mount it, write data to it, detach it, re-attach it to a different instance in the same AZ, and confirm the data is still there. This cements that EBS volumes are independent objects, not bound to a single instance.

**Dig into the documentation:**

- AWS docs: *Amazon EC2 instance types* — scroll through all families; look for the "instance store volumes" column.
- AWS docs: *Amazon EBS volume types* — understand gp3's independent IOPS/throughput provisioning.
- AWS docs: *Amazon S3 storage classes* — read the comparison table and understand what the minimum storage duration charge means.
- AWS docs: *How Amazon VPC works* — the canonical routing walkthrough.
- AWS docs: *Security groups for your VPC* vs *Network ACLs* — read both reference pages side by side.

**Bridge to Rung 3:**

You can now place resources in a network and give them storage. But the question of *who* is allowed to talk to those resources — not at the network layer, but at the AWS API layer — is unanswered. Rung 3 introduces IAM: the system that authenticates every API call and evaluates whether the caller is authorized. The IAM role you attached to your EC2 instance in Step 4 was your first encounter with it. Rung 3 explains what that role actually is, how the temporary credentials it vends are evaluated against S3's bucket policy, and why roles over access keys is not just a recommendation but the only sensible model at scale.
