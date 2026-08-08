# L07 — Infra and the Network: Containing the Blast Radius

## Intuition

A submarine doesn't stay afloat because its hull never gets breached. It stays afloat because the hull is divided into watertight compartments — one compartment floods, the hatches seal, and the rest of the boat keeps functioning. Nobody designs a submarine around the assumption that the hull is unbreakable. They design it around the assumption that it *will* be breached, somewhere, eventually, and the only thing that matters at that point is how much water gets in before the flooding is contained.

Your infrastructure is the same shape, and almost nobody builds it that way by default. The default is one flat network where every service can talk to every other service, one IAM role that every Lambda and container shares because someone got tired of writing policies, one set of database credentials pasted into every service's environment variables because "it's simpler." That's a submarine with no bulkheads. It doesn't matter how good your perimeter (L03), your API boundary (L04), your app logic (L05), or your encryption at rest (L06) are — if a single compromised container can reach every database, every internal API, and every credential in the environment, then compromising *any one* of your hundred services is equivalent to compromising all of them. This lesson is about building the bulkheads: scoping the network so services can only reach what they need to reach, and scoping IAM so a credential can only do what its one job requires. The goal isn't to stop every breach — L01 already established that's not achievable. The goal is that when a breach happens, you can point at a specific, small, written-down list of what the attacker can now touch, and nothing on that list is "everything."

## What's actually happening

Two separate mechanisms do this work, and conflating them is the most common mistake at this layer — they answer different questions and fail independently.

**1. Network segmentation — "can this thing even talk to that thing."** This is enforced at the network layer: VPC/subnet boundaries, security groups, NACLs, Kubernetes NetworkPolicies, service mesh mTLS. It answers a yes/no connectivity question *before any application-layer authentication even happens*. A compromised web server in a public subnet with a security group that only allows outbound traffic to one specific database port on one specific private subnet cannot reach your secrets manager, your internal admin API, or your CI/CD runner — not because it doesn't have credentials for those, but because the packets never arrive. This is a **structural control**: it doesn't rely on the attacker's code behaving correctly or on an authorization check firing at the right moment. If the network path doesn't exist, the exploit doesn't matter.

```mermaid
flowchart TD
    Internet["Public internet"] --> Public["Public subnet<br/>load balancer only"]
    Public --> Private["Private subnet<br/>order-worker service"]
    Private -->|"allowed, port 5432 from worker SG only"| Data["Isolated data subnet<br/>orders DB"]
    Private -.->|"no route"| Secrets["Secrets Manager"]
    Private -.->|"no route"| OtherDB["another team's database"]
    Marketing["Marketing microsite<br/>compromised"] -.->|"blocked, no path"| Data
```

*Segmentation is a yes/no connectivity question decided before any application code runs — a compromised microsite has no packet path to the payments database at all.*

**2. Least-privilege IAM — "given that this thing can talk to that thing, what is it actually allowed to do."** This is enforced at the identity layer: IAM roles/policies, Kubernetes service accounts + RBAC, database users scoped to specific schemas. It answers "assuming the network let this request through and the caller presents valid credentials, what operations can it perform." A scoped IAM role that can `GetItem` and `PutItem` on exactly one DynamoDB table, and nothing else, means that even if an attacker fully compromises the process holding that role's credentials, they can read and write one table — not enumerate every bucket in the account, not spin up new EC2 instances, not read other services' secrets.

Both mechanisms exist to serve **blast-radius-and-network-segmentation**: the discipline of containing what a single compromised credential, service, or container can reach. "Blast radius" is a deliberately physical metaphor — you're not trying to prevent every explosion (that's L01's whole point, no single control does that), you're trying to make sure that when one *does* go off, it takes out a phone booth and not a city block.

This is also where **no-single-point-of-trust** gets applied to infrastructure itself, not just to application layers. Every layer before this one in the guide — perimeter, API boundary, app logic — lives *inside* the network and identity fabric this lesson builds. If that fabric is flat, all of those layers are running on borrowed trust: an attacker doesn't need to beat your app logic's authorization checks if they can reach the database directly from a compromised container three hops away that had no business being able to open that connection at all. Segmentation is what makes the assumption "every other layer can fail" survivable at the infrastructure level — it's the layer that answers "and if it does fail, what's actually reachable from there."

The reason this is a distinct lesson from L04 (the API boundary) is important: L04 is about *application-level* re-checks — is this token valid, is this caller authorized for this resource — happening at every service-to-service call. This lesson is about the layer *underneath* that: whether the network topology and IAM policy even let two services establish a connection or assume a role in the first place, independent of whether either side's application code is written correctly. A perfectly-coded service with airtight authorization checks is still a liability if it's sitting in a subnet that can route to your production database and has an IAM role that includes `s3:*` on `*`. The code being correct doesn't matter if the blast radius around it was never bounded.

## The workflow

Segmenting an environment after the fact is painful — this is a place where retrofitting costs far more than designing it in from the start, because by the time you notice the flat network, forty services have grown implicit dependencies on being able to reach anything.

**Step 1 — Draw the trust boundaries before you draw the network diagram.**
List your services and group them by sensitivity and role: public-facing (internet-reachable), internal-application (talks to other services, not directly reachable from the internet), data (databases, caches, queues — reachable only by the specific services that need them), and management/CI (deploy tooling, secrets rotation, admin access). Each group is a **trust-boundary** — every crossing between groups is a place a request must be authenticated and authorized again, not implicitly trusted because it's "internal."

**Step 2 — Map network topology to those boundaries.**
Public-facing services live in a public subnet with a route to the internet gateway. Internal services live in private subnets with no direct internet route (outbound only through a NAT gateway if genuinely needed, and audit why). Data-layer resources live in isolated subnets reachable only from the specific private subnets that host the services that need them — never from the public subnet directly, ever, no exceptions for "it's faster."

**Step 3 — Write security group / NetworkPolicy rules that name the specific caller, not the whole network.**
The anti-pattern is `0.0.0.0/0` or "allow from VPC CIDR" on internal ports — that's a security group in name only. The correct pattern: a database's security group allows inbound traffic *only* from the specific security group attached to the service instances that need it, on exactly the port the database listens on, nothing else, in either direction.

**Step 4 — Scope IAM roles to specific resource ARNs and specific actions, one role per service.**
No service shares a role with another service, ever, even if they currently need the same permissions — they'll diverge, and a shared role means widening one service's access widens every service holding that role. Every policy statement names the specific resource ARN it applies to, not a wildcard, unless you can articulate in the blast-radius statement why the wildcard is actually necessary and bounded.

**Step 5 — Write the blast-radius statement and keep it next to the config.**
For every credential/role/service boundary you create, write one sentence: "if this leaks, an attacker can reach X and nothing else." If you can't write that sentence — if the honest answer is "reach X, Y, and also kind of Z through a side door" — the scoping isn't done yet. This statement is the artifact's second half, and it's the part most teams skip because the Terraform *looks* done once `terraform apply` succeeds.

**Step 6 — Verify by attempting the connection you didn't grant.**
From a shell inside the scoped service, try to reach a resource it shouldn't be able to reach — a different database, the instance metadata service, another team's S3 bucket. It should time out or get an explicit deny, not succeed. Verifying segmentation by reading the config is not the same as verifying it by testing the boundary.

## Produce the artifact

Below: a network segmentation + least-privilege IAM config for one service — an order-processing worker that needs to read/write exactly one DynamoDB table and read exactly one S3 bucket prefix, nothing else — expressed as Terraform against an AWS-shaped stack. The pattern maps directly onto a Kubernetes NetworkPolicy + scoped ServiceAccount if that's your stack instead.

```hcl
# --- 1. Network segmentation: private subnet, scoped security group ---

resource "aws_subnet" "order_worker_private" {
  vpc_id            = aws_vpc.main.id
  cidr_block        = "10.0.12.0/24"
  availability_zone = "us-east-1a"
  # No map_public_ip_on_launch — this subnet has no route to an IGW at all.
}

resource "aws_security_group" "order_worker" {
  name   = "order-worker-sg"
  vpc_id = aws_vpc.main.id

  # No inbound rules at all — this worker pulls from a queue, nothing
  # calls it directly. An empty ingress list is a valid, common, and
  # often-forgotten segmentation win.

  egress {
    description     = "DynamoDB via VPC endpoint only"
    from_port       = 443
    to_port         = 443
    protocol        = "tcp"
    prefix_list_ids = [aws_vpc_endpoint.dynamodb.prefix_list_id]
  }

  egress {
    description     = "S3 via VPC endpoint only"
    from_port       = 443
    to_port         = 443
    protocol        = "tcp"
    prefix_list_ids = [aws_vpc_endpoint.s3.prefix_list_id]
  }

  # Deliberately no 0.0.0.0/0 egress rule. This worker cannot reach the
  # open internet, another service's database, or any other AWS API —
  # only the two VPC endpoints named above.
}

resource "aws_db_subnet_group" "orders_db" {
  name       = "orders-db-subnet-group"
  subnet_ids = [aws_subnet.orders_db_isolated.id]
}

resource "aws_security_group_rule" "orders_db_ingress_from_worker" {
  type                     = "ingress"
  from_port                = 5432
  to_port                  = 5432
  protocol                 = "tcp"
  security_group_id        = aws_security_group.orders_db.id
  # Source is the WORKER'S security group, not a CIDR range — only
  # instances/tasks wearing this exact SG can open this port, ever.
  source_security_group_id = aws_security_group.order_worker.id
}

# --- 2. Least-privilege IAM: one role, scoped to two resources ---

data "aws_iam_policy_document" "order_worker_trust" {
  statement {
    actions = ["sts:AssumeRole"]
    principals {
      type        = "Service"
      identifiers = ["ecs-tasks.amazonaws.com"]
    }
    # Restrict which task definition can assume this role, so a
    # different ECS task in the same account can't reuse it.
    condition {
      test     = "ArnLike"
      variable = "aws:SourceArn"
      values   = [aws_ecs_service.order_worker.id]
    }
  }
}

resource "aws_iam_role" "order_worker" {
  name               = "order-worker-role"
  assume_role_policy = data.aws_iam_policy_document.order_worker_trust.json
}

data "aws_iam_policy_document" "order_worker_permissions" {
  statement {
    sid       = "OrdersTableOnly"
    effect    = "Allow"
    actions   = ["dynamodb:GetItem", "dynamodb:PutItem", "dynamodb:UpdateItem"]
    resources = [aws_dynamodb_table.orders.arn]   # one table's ARN, not "*"
  }

  statement {
    sid     = "ReceiptsPrefixReadOnly"
    effect  = "Allow"
    actions = ["s3:GetObject"]
    resources = [
      "${aws_s3_bucket.order_docs.arn}/receipts/*"  # one prefix, read-only
    ]
    # No s3:PutObject, no s3:DeleteObject, no access to any other
    # prefix in this bucket, no access to any other bucket.
  }

  statement {
    sid       = "ExplicitDenyEverythingElseByOmission"
    effect    = "Deny"
    actions   = ["dynamodb:*", "s3:*"]
    resources = ["*"]
    condition {
      # Belt-and-suspenders: an explicit deny on any DynamoDB/S3 action
      # against a resource that isn't the two named above, so a future
      # policy edit can't accidentally widen this role by omission.
      test     = "ArnNotEquals"
      variable = "aws:ResourceTag/Owner"
      values   = ["order-worker"]
    }
  }
}

resource "aws_iam_role_policy" "order_worker" {
  name   = "order-worker-scoped-policy"
  role   = aws_iam_role.order_worker.id
  policy = data.aws_iam_policy_document.order_worker_permissions.json
}
```

**The written blast-radius statement (the artifact's second half).**

> If the `order-worker-role` credentials leak — through a compromised dependency, a leaked task-role token, or an SSRF against the worker process — an attacker can:
> - Read, write, and update items in the `orders` DynamoDB table only. They cannot list, read, or write to any other table in the account.
> - Read objects under the `receipts/` prefix of the `order-docs` S3 bucket only. They cannot write, delete, or list any other prefix or bucket.
> - Reach nothing over the network directly — the security group has no `0.0.0.0/0` egress, so even with valid credentials for some other AWS service, there is no network path from this worker to reach it. Any lateral movement would have to happen through the two VPC endpoints explicitly allowed, both of which are scoped by IAM as above.
>
> They cannot: reach the orders Postgres database (different security group, different credential, this role isn't in its trust chain), reach the instance metadata service to pivot into a broader EC2 role (this runs on Fargate, no EC2 metadata surface exists), read any secret in Secrets Manager (no `secretsmanager:*` grant on this role), or assume any other role in the account (trust policy is scoped to this exact ECS task ARN).
>
> What this does **not** cover: if the attacker instead compromises the CI/CD pipeline that deploys this Terraform, they can rewrite this policy to whatever they want (L08 — the pipeline is a distinct trust boundary with its own blast radius). This statement describes the blast radius of the *runtime credential*, not the blast radius of the *deployment system that issues it*.

## Pitfalls

| Failure mode | What it looks like | Why it happens |
|---|---|---|
| **The Flat Network** | A vendor's HVAC monitoring credentials, or a marketing microsite's compromised server, end up with a network path to the payment-processing database (the actual shape of the 2013 Target breach) | Everything sits on one VPC/subnet with permissive security groups because segmenting "felt like it would slow down development," and nobody revisited it once the environment grew past a handful of services |
| **The God Role** | One IAM role, often named something like `app-role` or `ecs-task-role`, is attached to every service in the account because writing per-service policies felt like busywork | Least privilege has an upfront authoring cost and a perceived ongoing maintenance cost; a shared role is faster to ship and invisible as a liability until one service in the group gets popped |
| **The SSRF-to-Metadata Pivot** | An application-layer SSRF vulnerability lets an attacker make the compromised service request `http://169.254.169.254/...`, and because the instance's IAM role is broad, they walk out with account-wide credentials (the actual mechanism of the 2019 Capital One breach) | The IAM role attached to a public-facing service was scoped for convenience rather than for what that specific service does, and IMDSv1 (no session-token requirement) was left enabled, making the metadata endpoint trivially reachable from any SSRF |
| **Wildcard Resource ARNs** | A policy statement grants `s3:GetObject` on `resources = ["*"]` "temporarily, to unblock a deploy," and the wildcard is still there eight months later | Wildcards are the fastest way to make an error go away under deadline pressure, and narrowing them back down requires someone to circle back with no urgency forcing it |
| **Security Group Sprawl** | A database's inbound rules include a dozen entries: three CIDR ranges nobody remembers, two security groups from decommissioned services, one `0.0.0.0/0` "for the contractor last spring" | Rules are additive by default and nothing forces periodic review; each rule felt justified in isolation at the time it was added |
| **No Egress Restriction (The Exfil Channel)** | Ingress is locked down tight, but every service has unrestricted outbound internet access, so a compromised service can still exfiltrate data to an attacker-controlled endpoint or pull down a second-stage payload | Teams reflexively think about segmentation as "keep attackers out" and forget it's equally about "keep compromised services from talking out" — egress is scoped far less often than ingress |
| **Long-Lived IAM Keys Instead of Roles** | A service authenticates to AWS with a static access key/secret pasted into an environment variable or config file, instead of assuming a role with short-lived, auto-rotated credentials | Static keys are simpler to set up locally and the cost of that shortcut (a leaked key works until someone manually revokes it, possibly forever) isn't visible until it's exploited |
| **Trusting the App Layer to Do the Network's Job** | A single multi-tenant database is reachable by every service, and tenant isolation is enforced entirely by a `WHERE tenant_id = ?` clause in application code | This is the **structural-vs-compensating-controls** trap applied to infra: a query-layer check is a compensating control that depends on every code path getting it right every time; a network/credential boundary that makes the wrong tenant's data unreachable *at all* is structural — and the two aren't substitutes for each other |
| **The Blast Radius Nobody Wrote Down** | Segmentation config exists and looks reasonable, but when an incident happens, nobody can answer "what could this credential actually reach" without an hour of tracing IAM policies and security group rules live, during the incident | The Terraform was treated as the whole deliverable; the written blast-radius statement (the artifact's actual point) was skipped because the config "speaks for itself" — it doesn't, especially to the on-call engineer three time zones away at 3am |
| **Segmenting Everything Equally** | A staging environment for an internal admin tool gets the same multi-subnet, per-service-IAM-role treatment as the production payments path, burning weeks of engineering time that never gets spent making the actual high-risk boundary tighter | No conscious **risk-based-layer-budgeting** decision was made — segmentation effort was applied uniformly instead of scaled to what's actually behind each boundary; see the workflow in L10 for how to make that call deliberately across an org instead of ad hoc per team |

## Terms used

- **blast-radius-and-network-segmentation** — the core concept of this lesson: containing what a single compromised credential, service, or container can reach, through both network topology (can it connect) and IAM scoping (what can it do once connected). The test of whether this is done is whether you can write one honest sentence naming exactly what's reachable.
- **risk-based-layer-budgeting** — deciding, consciously and per-asset, how much segmentation and how many IAM boundaries a given service actually needs, sized to what it protects — not applying the same heavy treatment everywhere (wasteful) or the same light treatment everywhere (dangerous). Fully developed as an org-wide discipline in L10; here it shows up as the decision of which services get their own subnet and role versus which can reasonably share a lighter-weight boundary.
- **no-single-point-of-trust** — applied at the infrastructure level: segmentation exists because every layer running *inside* the network (perimeter, API boundary, app logic) is assumed to eventually fail or be bypassed, and the network/IAM fabric is what bounds the damage when that happens.
- **trust-boundary** — every crossing between a public-facing group, an internal-application group, a data group, and a management/CI group is a boundary that must be explicitly authenticated and authorized — never implicitly trusted just because traffic originated "inside" the environment.
- **structural-vs-compensating-controls** — a security group with no matching rule is structural (the connection cannot be established, full stop); an application-layer tenant-ID check on a shared database is compensating (it depends on the code being correct every single time). This lesson leans hard on preferring the structural version wherever the cost is reasonable.
- **boundary-enforcement-at-every-hop** (from L04) — network segmentation is the layer *underneath* API-boundary re-checks: even a perfectly-authenticated internal API call still has to have a network path to exist in the first place, and that path is a decision made here, not at the application layer.

## Going deeper

- **Sibling lessons**: [L04 — The API Boundary](./L04-the-api-boundary.md) for the application-layer re-checks that happen *after* a request clears the network/IAM boundary this lesson builds — read together, they cover "can it connect" (here) and "is it allowed to do this specific thing" (L04). [L06 — Data at Rest](./L06-data-at-rest-last-line.md) for how the least-privilege database credential scoped here is the same discipline applied one layer deeper, down to the encryption key. [L08 — The Pipeline and the Supply Chain](./L08-pipeline-supply-chain-attack-surface.md) for the trust boundary this lesson explicitly calls out as out of scope: the deployment system that issues and can rewrite the IAM policies built here. [L09 — Assume Breach](./L09-assume-breach-observability.md) for making it visible when something crosses a boundary it shouldn't — segmentation without logging on the deny events is a wall nobody's watching. [L10 — The Architect](./L10-architect-budgeting-layers-by-risk.md) for turning the "segment everything equally" pitfall above into a deliberate, org-wide budgeting decision.
- **Corpus guides**: `../networking/_index.md` and `../aws/_index.md` for VPC/subnet/security-group fundamentals underneath the Terraform above. `../kubernetes/_index.md` for the NetworkPolicy + ServiceAccount + RBAC equivalent of this same pattern if you're not on a VM/container-on-VPC stack. `../docker/_index.md` for container-boundary basics that segmentation assumes are already sound (a container escape defeats network segmentation the same way a compromised process does). `../terraform/_index.md` for treating this config as versioned, reviewed infrastructure rather than console changes nobody can diff. `../secrets-management/_index.md` for why short-lived assumed-role credentials beat static keys, referenced in the pitfalls table. `../microservices/_index.md` and `../distributed-systems/_index.md` for how service boundaries multiply the number of these segmentation decisions you have to make as an architecture grows. `../threat-modeling/_index.md` for the systematic version of "what can reach what" this lesson asks you to answer per-service. `../systems-thinking/_index.md` for reasoning about the whole environment as compartments rather than a single trust zone.
