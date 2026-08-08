# L06 — Remote State and Locking

> **The shared-spreadsheet trap**: local state is a file that only one person ever sees — move it to a remote backend and protect it with locking before the second engineer on your team silently corrupts it.

**Tier:** Intermediate  ·  **Lesson handle:** A configuration migrated to a remote backend with locking, a demonstrated blocked concurrent operation, and a written safe force-unlock procedure.

---

## Intuition

Picture a small team managing a shared budget spreadsheet. In the early days, one person owns the file on their laptop, makes changes, and emails the updated copy around. That works — barely — as long as only one person ever touches it. But the moment a second person opens the emailed copy and starts editing while the first person is still making changes, you have a split. Both people think they have the real version. One of them will save over the other's work without knowing it. And if that laptop dies, the spreadsheet is gone entirely.

Local Terraform state is that spreadsheet. The `terraform.tfstate` file sitting in your project directory on your laptop is the authoritative record of what Terraform believes exists in the real world. As long as you are the only person running Terraform, it works. The moment a teammate runs `terraform apply` from their machine — or you run it from a CI pipeline while also running it locally — both operations read the same starting state, make changes, and write back a result. One of those writes wins. The other silently overwrites it. The state is now wrong. Resources that one apply created may be invisible to the other. Future plans will be incoherent.

A remote backend is the Google Docs version of that spreadsheet. The file lives in one well-known, shared location — typically a cloud object storage bucket or a managed Terraform service — and everyone talks to the same copy. The moment you switch from local to remote, the file is no longer on anyone's laptop. It is not tied to one person's machine. It does not disappear if a developer leaves or a hard drive fails. Any pipeline, any teammate, any machine runs `terraform plan` or `terraform apply` and reads from and writes to the exact same state.

But sharing a file in one place does not by itself prevent two people from editing it simultaneously. That is what locking is for. When you start a state-mutating operation — a plan that does a refresh, an apply, a destroy — Terraform attempts to acquire a lock on the state file before it reads it. The lock is a small record, usually stored alongside the state, that says "operation X is in progress, started at time T, initiated by this process." If a second operation comes along while the first is running and tries to acquire the lock, it finds it already held and either waits or fails immediately with a clear error. It does not read potentially-stale state. It does not overwrite an in-progress write. It steps aside until the first operation is done and the lock is released.

Think of the lock as the "someone is editing" banner you see in a shared Google Doc. When you open a doc someone else is working in, you see their cursor and a notice that they are present. You do not get to make changes that will silently conflict with theirs. You wait, or you work in a section they are not touching. Terraform's lock is less graceful — it is binary, all-or-nothing for the entire state — but the principle is identical. It enforces a single-writer contract so that the state remains coherent.

Understanding remote backends and locking is the difference between Terraform that works for one person on one machine and Terraform that is safe to run on a real team with a real CI/CD pipeline.

---

## What's actually happening

### Why local state fails a team

Local state fails in three specific ways that compound each other.

**No sharing.** The `terraform.tfstate` file is on one filesystem. A second teammate cannot see it. They either run without any state (Terraform thinks nothing exists and tries to create everything again) or they use a stale copy they manually downloaded at some point. Either situation produces chaos. Running against no state causes Terraform to try creating resources that already exist, which fails with provider errors or, worse, creates duplicates. Running against stale state causes Terraform to have a wrong picture of reality and to plan changes that are incorrect or destructive.

**No locking.** Even if you commit state to a shared Git repository — a pattern some teams try — Git does not provide real-time locking. Two people can pull the same commit, both run `terraform apply`, and both push back their resulting state. One push wins. The other is now diverged. Git does not merge state files in a meaningful way. The "winner" state is missing whatever the other apply did. The infrastructure is in a state that neither person intended. The state file is now wrong in ways that may not be immediately obvious.

**Single point of loss.** A state file on a local machine or in a Git repository without backups can be lost. If the file is deleted, corrupted, or the machine it lives on becomes inaccessible, you lose the mapping from Terraform resource addresses to real-world IDs. You can still see the real infrastructure — the actual cloud resources exist and keep running — but Terraform no longer knows they are there. Recovering from a lost state file means either reconstructing it manually using `terraform import` for every resource (extremely tedious and error-prone) or abandoning the state entirely and starting over, which is rarely acceptable for production infrastructure.

### Remote backends

A remote backend relocates state storage from the local filesystem to a shared, durable, controlled location. The two most common patterns are cloud object storage (an S3 bucket, a GCS bucket, an Azure Blob Storage container) paired with a locking mechanism, and managed Terraform services that handle both storage and locking natively.

The backend is configured inside a special `backend` block within the `terraform {}` block at the root of your configuration. The backend block specifies where state lives and how locking works. Once configured, every Terraform operation that reads or writes state goes through the backend rather than the local filesystem.

A key thing to internalize: **the backend affects where state is stored and how locking is handled, but it does not change how you write infrastructure code.** Your resource blocks, variable declarations, provider configurations, and module calls are identical whether your state is local or remote. The backend is plumbing. It is invisible during normal operation. You configure it once and then forget about it — which is exactly the right outcome.

Different backends have different capabilities. Some provide locking natively (a managed service that stores state and handles lock records in the same system). Others require you to configure a separate locking mechanism alongside the storage. For example, an S3-based backend for AWS uses S3 for state storage and a DynamoDB table for lock records — the two are configured together in the backend block. A GCS-based backend for Google Cloud has built-in object locking that handles both concerns. The Terraform documentation for each backend describes exactly what is needed. The important thing is to verify that locking is actually enabled, not just storage.

### State locking

When Terraform begins a state-mutating operation, it attempts to write a lock record to the backend. The lock record contains: a unique lock ID, the operation type (plan, apply, etc.), the time the lock was acquired, and identifying information about the process that acquired it (often the user or CI job identity). Terraform reads this record atomically — it checks whether a lock already exists before trying to set one. If no lock exists, it sets the lock and proceeds. If a lock already exists, Terraform prints a message explaining who holds the lock and when it was taken, and it either waits (polling the backend at intervals) or fails immediately, depending on the operation and flags.

The lock is held for the duration of the operation. When the operation completes normally — whether it succeeds or encounters an error — Terraform releases the lock as part of cleanup. This means that a failed apply does not leave the lock permanently set. Normal completion, normal error, normal cancellation via Ctrl-C: all of these release the lock cleanly.

What does not release the lock cleanly: a hard crash, a process kill, a network partition that severs the connection mid-operation, a CI runner that is forcibly terminated while an apply is running. In those cases, the lock record remains in the backend even though no operation is actually running. This is a stuck lock.

```mermaid
sequenceDiagram
    participant OpA as Apply (Engineer A)
    participant Backend as Remote Backend
    participant OpB as Plan (Engineer B)

    OpA->>Backend: request lock
    Backend-->>OpA: lock acquired
    OpB->>Backend: request lock
    Backend-->>OpB: lock held by Engineer A, blocked
    OpA->>Backend: apply completes, release lock
    Backend-->>OpB: lock acquired
    OpB->>Backend: read state, proceed
```
*A second operation is blocked at the lock, not left free to race the first.*

### Stuck locks and force-unlock

A stuck lock looks exactly like a live lock from the outside. Terraform cannot tell the difference. It sees a lock record and blocks. If you try to run `terraform plan` or `terraform apply` and the state is locked, you will see an error message that includes the lock ID, the lock holder identity, and the timestamp when the lock was taken.

The way to resolve a stuck lock is `terraform force-unlock <lock-id>`. This command deletes the lock record from the backend, allowing subsequent operations to proceed normally. The lock ID you pass is the one shown in the error message.

**The hard rule about force-unlock: never run it without first confirming that no real operation is still running.**

This rule deserves emphasis because it is easy to violate under pressure. You see a stuck lock. Your CI pipeline is blocked. Teammates are waiting. You want to unblock things quickly. The temptation is to immediately run force-unlock. But if the operation that took the lock is still actually running — just slow, or on a different machine, or in a pipeline you forgot about — force-unlocking it will allow a second concurrent operation to start. Now two operations are running simultaneously against the same state. This is the exact corruption scenario that locking is designed to prevent. You have manually bypassed the protection and created the problem you were trying to avoid.

The safe procedure is:
1. Read the lock record carefully. Note the identity and timestamp of the lock holder.
2. Check whether that identity (a specific CI job, a specific user's machine, a specific pipeline run) is still actively running. Look at CI logs, running processes, pipeline dashboards. Contact the person if necessary.
3. Only if you have confirmed that the locking process is dead — not just slow, but actually dead — should you run force-unlock.
4. After forcing, run `terraform plan` to verify the state is coherent before attempting any apply.

This procedure should be written down and shared with your team. It should not live in someone's head.

### State still holds plaintext secrets

Rung 5 covered why state is sensitive. Remote backends do not make state less sensitive — they change where the sensitive data lives, not whether it is there. A state file in an S3 bucket contains the same plaintext attribute values as a state file on a local disk. Any resource whose provider returns sensitive data — database passwords, API keys, private keys, connection strings — will have those values stored in state.

Moving to a remote backend makes two things mandatory that were merely advisable with local state: encryption at rest and access control.

**Encryption at rest** means the storage layer encrypts the file content before writing it to disk, and decrypts it on read. Most cloud object storage services offer this as a configurable option — some enable it by default, some require you to opt in, and some allow you to bring your own key for stronger guarantees. You need to verify that your chosen backend is encrypting state at rest and understand what key material is used. "The bucket is encrypted" is not a complete answer; "the bucket uses server-side encryption with a customer-managed key stored in your key management service, with audit logging enabled for key usage" is closer.

**Access control** means that only entities that legitimately need to read or modify state can do so. In practice, this means: the CI/CD system that runs Terraform, the small set of operators who perform manual operations, and nothing else. Not every developer. Not a broad service account used for other purposes. Not a bucket with public access accidentally left enabled. The principle of least privilege applies with particular force here because the state file is essentially a map of your infrastructure and a cache of secrets. Access to state is access to sensitive infrastructure data.

Broad access to the state bucket is a common mistake. Teams create a shared service account, grant it wide permissions for ease of use, and then realize months later that many services have unnecessary read access to production state. Tighten access from the start; it is much harder to narrow permissions retroactively without disrupting running systems.

### Backend migration

When you add or change a `backend` block and then run `terraform init`, Terraform detects that the backend configuration has changed. It will prompt you to confirm whether you want to migrate the existing state to the new backend. If you confirm, Terraform reads the current state (from local disk or from the old backend), writes it to the new backend, and then uses the new backend for all subsequent operations. The local state file, if one existed, is left in place but is no longer the authoritative copy — Terraform will use the remote backend going forward.

This migration step is important to understand for a few reasons. First, it means you should not change your backend configuration casually. Changing the bucket name, the region, the key prefix, or the locking table name and then running `terraform init` will trigger a migration. If the migration fails partway through (network issue, permissions problem), you can end up in an inconsistent state where neither backend has the complete and current state. Back up your state before migrating.

Second, the `init` step is the only time the migration happens. Simply editing the backend block does nothing until you run `terraform init`. Until then, Terraform continues using the old backend. Teams sometimes get confused when they change backend configuration and immediately try to run a plan — if they did not run `init`, nothing has changed.

Third, migrating from remote to local is also possible. You remove the backend block (or replace it with a local backend configuration) and run `terraform init`. Terraform will ask if you want to copy state back to local storage. This is occasionally useful for isolated debugging or for archiving a decommissioned configuration, but it should not be a routine operation on active infrastructure.

---

## The workflow (copy this)

These steps take a configuration that is using local state and move it to a remote backend with locking. The specific backend shown uses an S3 bucket with a DynamoDB lock table — substitute your own backend's configuration as needed. The shape of the workflow is the same regardless of backend.

**Before you begin:** Commit or back up your current `terraform.tfstate` file. If the migration fails, you want a clean copy to recover from.

**Step 1 — Provision the backend infrastructure.**

The bucket and lock table (or equivalent for your backend) must exist before Terraform can use them. This is a genuine bootstrapping tension: the infrastructure that stores your state cannot be managed by the state it stores. The common solutions are to create the bucket by hand (via the cloud console or CLI), to use a separate minimal Terraform configuration dedicated to backend infrastructure, or to use a managed Terraform service that handles this for you. Whichever approach you use, ensure:

- The storage bucket exists, is not publicly accessible, and has versioning enabled (versioning lets you recover a previous state if something goes wrong).
- Server-side encryption is enabled on the bucket.
- The lock table (if required by your backend) exists with the correct schema.
- The identity that will run Terraform has the minimum necessary permissions to read, write, and delete objects in the bucket and to read, write, and delete items in the lock table. No broader than necessary.

**Step 2 — Add the backend block to your configuration.**

In the root `terraform {}` block, add the `backend` configuration. For example, an S3 backend looks like this in structure:

```hcl
terraform {
  required_version = ">= 1.0"

  required_providers {
    # your providers here
  }

  backend "s3" {
    bucket         = "your-terraform-state-bucket"
    key            = "path/to/your/project/terraform.tfstate"
    region         = "us-east-1"
    encrypt        = true
    dynamodb_table = "your-terraform-lock-table"
  }
}
```

The `key` is the path within the bucket where the state file will be stored. Use a path that is unique and descriptive for this configuration — if you are managing multiple configurations against the same bucket, clear key paths prevent collisions.

**Step 3 — Run terraform init to migrate.**

```
terraform init
```

Terraform detects the new backend configuration and asks: "Do you want to copy existing state to the new backend?" Answer yes. Watch for any errors. If init completes successfully, your state now lives in the remote backend. Verify by checking the bucket directly — the state file should be present at the key path you specified.

**Step 4 — Confirm state is now remote.**

Run `terraform state list` to verify Terraform can read state from the remote backend. The output should list all the resources from your previous local state. If the list is empty when it should not be, the migration may not have completed correctly — stop and investigate before proceeding.

Run `terraform plan` to confirm Terraform can read state, talk to the provider, and reconcile without proposing any unexpected changes. A clean plan (no changes) confirms the remote state matches what the provider sees.

**Step 5 — Demonstrate locking.**

To observe locking in action: in one terminal, start a `terraform apply` (ideally against a non-production configuration, or with a change you want to make anyway). While it is running, open a second terminal and attempt `terraform plan`. The second operation will encounter the lock and print a message showing the lock ID, the holder identity, and the timestamp. It will either wait or exit with a lock error depending on your backend and Terraform version behavior. This is working correctly.

**Step 6 — Document the diagnose-and-force-unlock procedure.**

Write the runbook described in the artifact section and store it somewhere your team can find it (alongside the Terraform configuration, in your team wiki, or in a README in the configuration directory). Do not assume that team members will know what to do when they encounter a stuck lock under pressure.

---

## Produce the artifact

Two deliverables: a backend configuration template and a stuck-lock runbook.

### Backend configuration template

```hcl
# backend.tf (or inline in main.tf)
#
# Remote backend configuration.
# Fill in values for your environment.
# NEVER put bucket name, region, or table name as tfvars --
# backend configuration cannot use input variables.
# Use partial configuration + -backend-config files if you
# need to vary these per environment.

terraform {
  backend "s3" {
    # --- required ---
    bucket         = "<your-state-bucket-name>"
    key            = "<project>/<component>/terraform.tfstate"
    region         = "<aws-region>"

    # --- strongly recommended ---
    encrypt        = true
    dynamodb_table = "<your-lock-table-name>"

    # --- access ---
    # Do not hardcode credentials here.
    # Use IAM roles, environment variables, or a credentials file.
    # The identity running Terraform needs:
    #   s3:GetObject, s3:PutObject, s3:DeleteObject on the key
    #   s3:ListBucket on the bucket
    #   dynamodb:GetItem, dynamodb:PutItem, dynamodb:DeleteItem on the table
  }
}
```

**Notes on the template:**

- Backend configuration blocks do not support interpolation or variable references. You cannot write `bucket = var.state_bucket`. The values must be literals. If you need to vary the backend per environment (dev vs. prod), use Terraform's partial configuration feature: leave some fields out of the backend block and supply them via a `-backend-config` flag or a separate `.tfbackend` file at init time.
- The `key` path is your namespace within the bucket. If multiple teams or multiple components share one bucket, make sure keys are unique and descriptive. A pattern like `<team>/<project>/<component>/terraform.tfstate` prevents collisions.
- Enabling `encrypt = true` instructs the S3 backend to request server-side encryption when writing state. This is belt-and-suspenders on top of any bucket-level encryption policy you have set.

---

### Stuck-lock runbook

```
RUNBOOK: Diagnosing and Clearing a Stuck Terraform State Lock
=============================================================

SYMPTOM
-------
Running terraform plan, apply, or destroy fails with a message like:

  Error: Error locking state: Error acquiring the state lock: ...
    Lock Info:
      ID:        <lock-id>
      Path:      <state path>
      Operation: OperationTypeApply
      Who:       <user or system identity>@<hostname>
      Version:   <terraform version>
      Created:   <timestamp>
      Info:

STEP 1 — Do NOT immediately force-unlock.
-----------------------------------------
A lock error does not mean the lock is stuck.
It may mean a legitimate operation is still running.

STEP 2 — Identify the lock holder.
-----------------------------------
Read the "Who" and "Created" fields in the lock error.
- Who is it? A specific CI job? A teammate's local machine?
- When did it start? Is that duration plausible for a normal operation?
  (A lock from 30 seconds ago on an active CI run is NOT stuck.)
  (A lock from 6 hours ago with no CI run visible IS likely stuck.)

STEP 3 — Confirm the locking process is dead.
----------------------------------------------
For CI locks:
  - Open the CI dashboard. Find the pipeline run matching the
    "Who" identity and timestamp.
  - Is it still running? If yes — WAIT. Do not force-unlock.
  - Is it failed, cancelled, or timed out? If yes — proceed.

For local locks:
  - Contact the person shown in "Who".
  - Ask if they have an active terraform process running.
  - If they do — WAIT. If they confirm they do not — proceed.

Only proceed to Step 4 after you have positively confirmed
the locking process is no longer running.

STEP 4 — Force-unlock.
-----------------------
Copy the lock ID from the error message exactly.

  terraform force-unlock <lock-id>

Terraform will ask you to confirm. Type "yes".

STEP 5 — Verify state integrity.
---------------------------------
  terraform plan

A clean plan (no unexpected changes) means state is coherent.
If you see unexpected changes, investigate before applying.
The interrupted operation may have partially modified infrastructure.

STEP 6 — Record the incident.
------------------------------
Note in your team channel or incident log:
  - What caused the stuck lock (why the process died)
  - Whether state needed any manual cleanup
  - Any follow-up action to prevent recurrence

ESCALATE if:
  - You cannot determine who holds the lock or whether they are running
  - The plan after force-unlock shows unexpected or alarming changes
  - You suspect the interrupted operation partially completed
```

---

## Pitfalls

**Pitfall 1: Leaving production state local**
The tell: the team has remote state set up for dev and staging but the production configuration still uses local state, stored in a directory on one person's machine or committed to the repository.
Fix: treat remote state as a prerequisite for any configuration that manages shared infrastructure. There is no tier of infrastructure for which "only one person can ever touch this, from one specific machine" is an acceptable operational model. Remote state is not advanced — it is the baseline for team use.

**Pitfall 2: Using a backend without locking**
The tell: state is stored remotely (in an S3 bucket, say) but no DynamoDB table is configured — or the backend chosen does not support locking at all — and the team assumes that "remote" implies "safe for concurrent use."
Fix: verify that locking is configured and active. Check your backend's documentation for its locking mechanism and confirm that mechanism is set up. A remote backend without locking still prevents the single-point-of-loss problem but does not prevent concurrent corruption.

**Pitfall 3: Force-unlocking a still-running operation**
The tell: a CI run is taking longer than expected, someone gets impatient seeing the lock error, and they run force-unlock to unblock their local plan — without checking whether the CI job is still in progress.
Fix: follow the runbook. Always confirm the locking process is dead before forcing. "It's been running for a while" is not confirmation. Check the actual pipeline status.

**Pitfall 4: Storing unencrypted state**
The tell: the backend is configured with an S3 bucket but `encrypt = true` is omitted, and the bucket has no default encryption policy. State files containing database passwords and API keys sit in plaintext in object storage.
Fix: enable encryption at the bucket level as a policy (so it applies to everything, not just Terraform state) and also set `encrypt = true` in the backend block as belt-and-suspenders. Audit what is in your state to understand what the exposure looks like.

**Pitfall 5: Granting broad access to the state bucket**
The tell: the state bucket's IAM policy grants read access to a broad group ("all developers," a wildcard role, a shared service account used by many services) because it was easier to set up that way.
Fix: scope access to the identities that actually run Terraform — the CI/CD service account and a small list of operators. Treat state access like production database access. Audit the access policy when you first configure the backend and whenever the team or the CI system changes.

**Pitfall 6: Forgetting to run init after changing the backend**
The tell: a developer updates the backend block — changes the bucket name, the key path, or the lock table name — and then immediately runs `terraform plan`, expecting to use the new backend. The plan runs against the old backend as if nothing changed.
Fix: `terraform init` must be run whenever the backend configuration changes. Make this a habit: backend change → init → confirm migration → proceed. Add a note in your team's Terraform workflow documentation that init is required after backend changes, not just after provider changes.

---

## Terms used

- **Remote backend** — A Terraform backend configuration that stores state in a shared, durable, external location (such as cloud object storage or a managed Terraform service) instead of on the local filesystem.

- **Backend migration** — The process of moving existing state from one backend to another, triggered by running `terraform init` after changing the backend block. Terraform copies the state to the new location during init.

- **State locking** — A mechanism by which Terraform acquires an exclusive lock on the state file before performing a state-mutating operation, preventing concurrent operations from reading stale state or writing conflicting results.

- **Lock** — A record written to the backend at the start of a state-mutating operation, containing the lock ID, operation type, holder identity, and timestamp. Released automatically when the operation completes normally.

- **force-unlock** — A Terraform command (`terraform force-unlock <lock-id>`) that deletes a lock record from the backend. Used to clear stuck locks after confirming the locking process is no longer running. Should never be run against an active operation.

- **Stuck lock** — A lock record that remains in the backend after the operation that created it has died (crashed, was killed, lost network connectivity) without releasing it. The state is not actually in use, but the lock record makes Terraform behave as if it is.

- **Encryption at rest** — A storage-layer protection that encrypts file content before writing it to disk and decrypts it on read, ensuring that the raw bytes on the storage medium are not plaintext. Protects state file contents from unauthorized access at the storage layer.

- **Access control** — The set of permissions policies that govern which identities (users, service accounts, CI systems) can read, write, or delete the state file in the remote backend. Should follow least-privilege: only entities that legitimately run Terraform should have access.

- **Concurrent apply** — Two or more `terraform apply` operations running simultaneously against the same state. Without locking, concurrent applies corrupt state; with locking, the second operation is blocked until the first completes.

---

## Going deeper

**Read:**
- The Terraform documentation section on backend configuration covers all supported backends with their specific block arguments and locking capabilities. Before configuring a backend, read its documentation page specifically — capabilities and requirements vary significantly between S3+DynamoDB, GCS, Azure Blob, and managed Terraform services.
- Read your cloud provider's documentation on bucket versioning. Enabling versioning on your state bucket means you can recover a previous version of state if a migration goes wrong or a state-corrupting apply is run. This is cheap insurance.
- Read your cloud provider's documentation on IAM and access control for the storage service hosting your state. Understand exactly what permissions are needed and nothing more.

**Practice:**
- Migrate a real (non-production) local configuration to a remote backend. Observe the migration prompt, verify the state appears in the bucket, run a plan to confirm everything is coherent.
- Simulate a stuck lock manually: start a long-running apply (or lock the state manually if your backend provides a way), then attempt a concurrent operation from a second terminal and observe the blocking behavior. Then terminate the first operation and practice the force-unlock procedure using the lock ID from the error message.
- Migrate back from remote to local. Remove the backend block and run `terraform init`. Observe the reverse migration. Understand what happens and when you would and would not do this.
- Experiment with bucket versioning: list the versions of your state file in the bucket before and after an apply to see that previous versions are preserved.

**Bridge to Rung 7 — Modules:**
Rung 7 addresses the next scaling challenge after remote state: not one configuration that multiple people run, but multiple configurations that share the same infrastructure patterns. When you find yourself copy-pasting the same resource blocks across three different configurations — the same VPC setup, the same IAM role structure, the same database cluster pattern — modules are the answer. A module is an input/output interface that encapsulates a set of resources. You call it with inputs, it produces outputs, and the implementation details are hidden inside. Modules compose with remote state: one module's output can feed another configuration via `terraform_remote_state`, letting you build layered infrastructure where each layer is independently planned and applied. The path from "we all share one remote state safely" (Rung 6) to "we have reusable building blocks our whole organization can call" (Rung 7) is a direct and natural progression.
