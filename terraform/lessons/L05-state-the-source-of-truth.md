# Lesson 5 — State: The Source of Truth

> **The map is not the territory — but in Terraform, state is the only map that counts**: Terraform's state file is the authoritative record linking every address in your configuration to the real-world infrastructure it governs, and safe surgery on that record is how you refactor without destroying anything.

**Tier:** Intermediate  ·  **Lesson handle:** A refactor that changes a resource address, resolved with `terraform state mv` so the next plan is a clean no-op.

---

## Intuition

Imagine you manage a boutique hotel. You have 120 rooms, and over the past year you have checked in several hundred guests. Every guest registered at the front desk, which wrote their name in a room ledger: column one is the guest's name, column two is the room number they were assigned. That ledger is not decorative — it is the *only* authoritative record connecting a named guest to a physical room. The rooms exist whether or not the ledger exists. The guests are inside those rooms whether or not the ledger says so. But without the ledger, every staff member is flying blind. Housekeeping doesn't know who needs extra towels. The kitchen doesn't know which room to send breakfast. And if a new front-desk clerk doesn't know a room is occupied, they may hand its key to a second guest — double-booking a room that was already taken.

Terraform's state file is exactly that ledger. Your configuration files are the *rules* the hotel uses to assign rooms — "executives get rooms on floors 5–8, standard guests get floors 1–4." The actual AWS EC2 instances, GCP buckets, Azure databases — those are the physical rooms. The state file is the ledger that maps the address your configuration uses (`aws_instance.web_server`) to the real-world ID that your cloud provider assigned (`i-0a1b2c3d4e5f67890`). Without state, Terraform cannot tell that the instance already exists; it would try to provision a brand new one, creating a ghost double-booking.

Now here's where the analogy gets uncomfortable. What happens when you pick up a pen and start crossing out names and scribbling new ones directly in the ledger? Maybe the original booking had "Smith, J." and you thought you'd tidy it up to read "Smith, Jonathan." You might introduce a smudge that makes the room number unreadable. You might accidentally write the corrected name on the wrong line, associating that guest with a different room. The ledger is a structured document and its structure is load-bearing. The hotel's entire operational workflow trusts it implicitly. Hand-editing it in pen — in JSON, in Terraform's case — is exactly how you double-book, lose guests, or create phantom reservations for rooms that don't exist.

The lesson of Rung 5 is: understand what is in that ledger, understand why it is sensitive, and learn the safe tools that let you correct it without smudging anything.

---

## What's actually happening

### What state stores: address → real ID + cached attributes

Each entry in the state file is keyed by a **resource address** — the dotted path your configuration uses to refer to a resource, like `aws_s3_bucket.uploads` or `module.networking.aws_vpc.main`. Mapped to that address is:

1. **The real resource ID** — the identifier the provider got back from the cloud API after creating the resource. For an S3 bucket, this might be the bucket name. For an EC2 instance, it's the instance ID that starts with `i-`. This is the handle Terraform uses when it needs to read, update, or delete the resource through the provider's API.

2. **Cached attributes** — a snapshot of all the attributes Terraform read from the provider the last time it observed the resource. Things like the ARN, the availability zone, the public IP address. These cached values are what Terraform uses when you reference `aws_instance.web_server.public_ip` inside another resource. They are also what Terraform diffs against your configuration when computing the plan.

A single ledger entry, simplified, looks like this:

```json
{
  "type": "aws_s3_bucket",
  "name": "uploads",
  "instances": [
    {
      "attributes": {
        "id": "my-uploads-bucket-abc123",
        "arn": "arn:aws:s3:::my-uploads-bucket-abc123",
        "bucket": "my-uploads-bucket-abc123",
        "region": "us-east-1"
      }
    }
  ]
}
```

The reason state exists at all is efficiency and safety. If Terraform had no state, every single `terraform plan` would have to call the provider API for every resource in your configuration just to find out whether it already exists and what its current values are. For a large deployment with hundreds of resources, that would be slow, expensive in API call quotas, and error-prone. State lets Terraform know, before it asks the cloud, that `aws_s3_bucket.uploads` exists and its last-known ARN was `arn:aws:s3:::my-uploads-bucket-abc123`. The plan refresh step still calls the API to check for drift, but it is targeted and incremental rather than a full rediscovery of the world.

The deeper point: **applies are not full rebuilds.** Terraform does not look at your config, look at the cloud, and figure out what to do by comparing them directly. It uses state as the middle layer. Config → state → cloud is the data flow for both reading and writing. State is the standing instruction: "I believe the world looks like this. Check if reality still matches, then figure out what, if anything, I need to do."

### State as authoritative: unmanaged and vanished resources

Here is a corollary that bites beginners often. If a resource exists in your cloud account but has no entry in the state file, Terraform is completely unaware of it. It is **unmanaged** — invisible, untouchable, un-plannable. This is the situation you are in when a cloud engineer clicks something into existence in the console (what the industry calls "click-ops"). Terraform will never try to destroy it, but it also won't ever configure it or report on it. The two worlds sit side by side, ignorant of each other.

Now consider the reverse: an entry in the state file whose real resource has been deleted — someone went into the console and deleted the S3 bucket that `aws_s3_bucket.uploads` was tracking. The state file still has an entry for it. The next `terraform plan` will refresh state, discover the bucket is gone, and show a **create** in the plan: Terraform believes the bucket should exist (because your config says so), it checks the cloud and finds it doesn't, and it schedules a recreate. This is usually what you want — Terraform is self-healing. But it can be surprising if you deleted that resource intentionally and expected Terraform to just shrug and move on. The right remedy is `terraform state rm` to remove the state entry first, which tells Terraform "forget you ever knew about this resource."

**Divergence** — the gap between what state believes and what reality is — is the central operational hazard at this rung. Rung 9 covers drift in depth, but it starts here.

```mermaid
stateDiagram-v2
    [*] --> Unmanaged
    Unmanaged --> Managed: terraform apply (creates it)
    Unmanaged --> Managed: terraform import
    Managed --> Managed: plan/apply, no drift
    Managed --> Drifted: out-of-band change found on refresh
    Drifted --> Managed: apply reverts, or config codifies it
    Managed --> VanishedFromCloud: resource deleted outside Terraform
    VanishedFromCloud --> Managed: next apply recreates it
    Managed --> Unmanaged: terraform state rm
```
*A resource's status relative to Terraform's ledger — not a property of the resource itself, but of whether state agrees with reality.*

### Why state is sensitive

Here is something many Terraform users don't internalize until something goes wrong: **the state file is a secrets document.** When you provision a managed database and Terraform stores the master password in the resource's attributes, that password is sitting in plaintext inside `terraform.tfstate`. When you create a TLS certificate resource and the private key ends up in the attributes, it's in the state file. When you create an IAM access key for a service account, the secret access key is in state.

This is not a bug or an oversight; it is a consequence of how cached attributes work. Terraform needs to store what the provider returned so it can compute diffs on future plans. Some of those returned values are secrets. The state file therefore needs to be treated with the same care you would give a `.env` file full of production credentials — except that it is often larger, contains more secrets, and is much easier to accidentally commit to a public repository.

The practical rules that follow from this:

- **Do not store state files in a plain Git repository.** A committed `terraform.tfstate` in a public repo is a credential leak waiting to happen. Even a private repo may have broader read access than you intend.
- **Encrypt state at rest.** Remote backends (covered in Rung 6) typically support encryption.
- **Restrict access to state** to the people and systems that actually need to run Terraform. Not every developer on the team needs to be able to read production state.

### Why hand-editing the JSON is dangerous

The state file is a JSON document. It is tempting, when something has gone wrong and you cannot figure out the right command to fix it, to just open the file and change the thing you want changed. This is dangerous for several reasons.

First, the file has internal checksums and schema fields. Getting any of them wrong produces a file that Terraform refuses to parse, leaving you worse off than before.

Second, state schema evolves across Terraform versions. A change that looks sensible to a human may be semantically wrong in the schema version your state file uses.

Third, concurrent edits — two engineers both editing the file manually at the same time — produce corruption with no conflict-detection mechanism. Git merge conflicts in JSON are notoriously painful to resolve correctly.

The only time manual JSON editing of state is even worth considering is as an absolute last resort when every official tool has been tried and failed, you understand exactly what you're changing and why, you have a verified backup, and you are prepared to deal with the consequences. In practice, the official state subcommands cover every safe operation you need.

### The safe tools

Terraform ships four state subcommands that handle the most common state surgery tasks. Think of them as the hotel manager's official procedures for correcting the room ledger — as opposed to picking up a pen yourself.

**`terraform state list`** enumerates all the resource addresses currently tracked in state. It is your first step whenever you need to understand what Terraform currently knows about. The output is a flat list of addresses, one per line, like:

```
aws_s3_bucket.uploads
aws_iam_role.lambda_exec
module.networking.aws_vpc.main
module.networking.aws_subnet.public[0]
module.networking.aws_subnet.public[1]
```

This is your ledger index. Before any state surgery, run this to see what you're working with.

**`terraform state show <address>`** prints all the cached attributes Terraform knows about for a specific resource address. This is the full detail view for one ledger entry — the room number, the guest's preferences, their check-in date, their room key. It's how you inspect what Terraform believes about a resource without going to the cloud API yourself. Useful for debugging ("what IP does Terraform think this instance has?") and for confirming that a `state mv` landed correctly.

**`terraform state mv <source-address> <destination-address>`** is the most important command at this rung. It renames a state entry — changes the address under which a resource is tracked — without touching the real resource at all. The cloud resource sits untouched; only the ledger entry is updated. This is the essential tool when your code refactoring changes a resource address. The most common scenarios:

- You rename a resource block in HCL (`resource "aws_instance" "app"` → `resource "aws_instance" "web"`).
- You extract a resource into a module, which changes its address from `aws_s3_bucket.uploads` to `module.storage.aws_s3_bucket.uploads`.
- You move a resource from one module to another.

Without `state mv`, every one of these code changes looks to Terraform like a destroy-and-recreate: the old address goes away (destroy) and the new address appears (create). With `state mv`, you realign the ledger entry to match the new address before Terraform even runs, so the next plan sees no diff at all.

**`terraform state rm <address>`** removes a resource's entry from state entirely, without touching the real resource. Terraform forgets it ever managed that resource. The resource continues to exist in the cloud; it just becomes unmanaged. This is the setup step for reimporting a resource under a different address (`terraform import` or an import block), or for intentionally releasing a resource from Terraform's management without destroying it. A common misunderstanding: `state rm` does **not** delete the real resource. It only tells Terraform to stop tracking it. If you run `state rm` and then `terraform apply`, Terraform may actually try to **recreate** the resource (because your config still declares it but state no longer has it). If you want to stop managing a resource without destroying it, you need to both `state rm` and remove it from your configuration.

### What happens when state is lost or diverges

Losing your state file is roughly equivalent to losing the hotel's room ledger the night before full occupancy. The rooms are full, the guests are real, but the hotel has no idea who is in which room, what they were promised, or who is supposed to check out when. Terraform, faced with an empty or missing state file, would look at your configuration, see a hundred resources declared, check the cloud and possibly see a hundred matching resources — but without state entries to confirm they're already managed, it would attempt to create a hundred new ones. Some would fail because the names are already taken; others might succeed, creating duplicate infrastructure. The outcome is chaos.

This is why remote backends with versioned state storage (the subject of Rung 6) are non-negotiable for any team or production environment. State needs to be backed up, versioned, and recoverable.

Divergence — state that disagrees with reality — is the subtler failure. It creeps in over time: a resource manually modified in the console, a resource deleted outside Terraform, an attribute changed by an automated process Terraform doesn't know about. Each divergence makes the next plan less trustworthy, because the plan is based on cached attributes that no longer reflect reality. The refresh step at the start of `terraform plan` is designed to catch divergence by re-reading current values from the provider, but it only catches changes to resources already in state. Entirely unmanaged resources are invisible.

---

## The workflow (copy this)

This is the complete procedure for safely renaming a resource — changing its address in code — without causing Terraform to destroy and recreate it.

**Scenario:** You have an S3 bucket declared as `resource "aws_s3_bucket" "data"` and you want to rename it to `resource "aws_s3_bucket" "raw_data"` for clarity. Without state intervention, this rename would cause Terraform to plan a destroy of the old bucket and a create of a new one — a data loss event.

**Step 1: Establish the current state baseline.**

```
terraform state list
```

Find the address you are about to change. Confirm it exists in state. In this example, you expect to see `aws_s3_bucket.data` in the list. If it's not there, stop and investigate before proceeding.

**Step 2: Make the code change.**

In your `.tf` file, rename the resource block:

```hcl
# Before
resource "aws_s3_bucket" "data" {
  bucket = "my-raw-data-bucket"
}

# After
resource "aws_s3_bucket" "raw_data" {
  bucket = "my-raw-data-bucket"
}
```

Also update any references in the same file — outputs, other resources referencing `aws_s3_bucket.data.id` must now reference `aws_s3_bucket.raw_data.id`.

**Step 3: Run plan to see the danger.**

```
terraform plan
```

Terraform will show something like:

```
  # aws_s3_bucket.data will be destroyed
  - resource "aws_s3_bucket" "data" { ... }

  # aws_s3_bucket.raw_data will be created
  + resource "aws_s3_bucket" "raw_data" { ... }

Plan: 1 to add, 0 to change, 1 to destroy.
```

This is the danger signal. If you applied this plan, the bucket and everything in it would be destroyed. Do not apply. Ctrl-C out.

**Step 4: Perform the state rename.**

```
terraform state mv aws_s3_bucket.data aws_s3_bucket.raw_data
```

Terraform will confirm:

```
Move "aws_s3_bucket.data" to "aws_s3_bucket.raw_data"
Successfully moved 1 object(s).
```

This updates the state file. The real S3 bucket has not been touched in any way. Its bucket name, contents, permissions, and ARN are all unchanged. Only the ledger entry has been corrected.

**Step 5: Confirm a clean no-op.**

```
terraform plan
```

You should see:

```
No changes. Your infrastructure matches the configuration.
```

This is your confirmation. The plan sees the renamed resource in config, finds the matching entry in state (now at the new address), checks the cloud and confirms it matches, and concludes there is nothing to do.

**Step 6: Explain what you averted.**

Before moving on, document in your PR or commit message what happened: "Renamed `aws_s3_bucket.data` → `aws_s3_bucket.raw_data` in code; ran `terraform state mv` to realign state before applying to avoid destroy/recreate." This record matters for anyone reviewing your change or debugging future state divergence. The fact that a state operation happened should be visible in your change history.

---

## Produce the artifact

The artifact for this lesson is two things: a decision table mapping each state subcommand to its purpose, and the `state mv` refactor recipe you can paste into any runbook.

### State subcommand decision table

| Subcommand | When to use it | What it does to the real resource | Risk level |
|---|---|---|---|
| `terraform state list` | Auditing, pre-surgery orientation, debugging "what does Terraform track?" | Nothing — read-only | None |
| `terraform state show <addr>` | Inspecting cached attributes, verifying an `mv` landed correctly | Nothing — read-only | None |
| `terraform state mv <src> <dst>` | Code refactor changed a resource address (rename, extract to module, move between modules) | Nothing — only updates the ledger entry | Low (if addresses are correct); High (if wrong addresses used) |
| `terraform state rm <addr>` | Releasing a resource from Terraform's management without destroying it; pre-import cleanup | Nothing — resource continues to exist in cloud, unmanaged | Medium — if you also need to remove from config; if you only `rm` without removing config, next apply may try to recreate |

### The `state mv` refactor recipe

```
# PRE-FLIGHT
terraform state list                       # confirm old address exists
# (make your code change, update all references)

# DANGER CHECK
terraform plan                             # expect destroy + create — DO NOT APPLY

# SURGERY
terraform state mv <old-address> <new-address>

# VERIFICATION
terraform plan                             # expect: No changes.

# DOCUMENT
# In PR/commit: "Ran terraform state mv <old> <new> — no infrastructure was destroyed."
```

**Variations on `state mv`:**

Moving a resource into a module (config changed from `aws_s3_bucket.uploads` to `module.storage.aws_s3_bucket.uploads`):

```
terraform state mv aws_s3_bucket.uploads module.storage.aws_s3_bucket.uploads
```

Moving a resource out of a module (reverse):

```
terraform state mv module.storage.aws_s3_bucket.uploads aws_s3_bucket.uploads
```

Moving a resource between two modules:

```
terraform state mv module.old.aws_s3_bucket.uploads module.new.aws_s3_bucket.uploads
```

The pattern is always the same: the addresses before and after the move must precisely match what the code will have once the refactor is applied.

---

## Pitfalls

**Pitfall 1: Committing `terraform.tfstate` to a public repository**

The tell: your `.gitignore` does not list `*.tfstate` and `*.tfstate.backup`, and you push a commit that includes the state file. Any collaborator — or anyone with repo access — now has a complete snapshot of your infrastructure's real IDs and all the cached attribute values, including plaintext secrets.

Fix: Add `*.tfstate` and `*.tfstate.backup` to `.gitignore` immediately. If you have already committed it, treat the secrets it contains as compromised and rotate them. Move to a remote backend (Rung 6) so state never lives on local disk where it can accidentally enter version control.

**Pitfall 2: Hand-editing the state JSON**

The tell: you open `terraform.tfstate` in a text editor, change a value, save it, and run `terraform plan` — which either errors with a schema validation failure or, worse, silently uses the corrupted value and produces a plan you cannot trust.

Fix: Never hand-edit state. Every legitimate state operation has an official subcommand. If you're tempted to edit state manually, stop and ask "which subcommand does this safely?" If no subcommand exists for what you need, the right move is to research the correct approach (often involving `state rm` plus `terraform import`) rather than free-handing JSON.

**Pitfall 3: Renaming a resource in code without running `state mv`**

The tell: you rename a resource block in your `.tf` file, run `terraform plan`, and see a destroy + create pair for an important resource — a production database, a DNS zone, a security group. You didn't realize that to Terraform, a rename is indistinguishable from "delete this resource and create a different one."

Fix: Any time you change a resource's address in code — renaming the label, moving it into or out of a module, changing the module path — run `terraform plan` first to detect the destroy/create signal, then `terraform state mv` to realign state before applying. Make this a habit. The two-command sequence (plan to detect, mv to fix) should become as automatic as running tests before committing.

**Pitfall 4: Thinking `state rm` deletes the real resource**

The tell: you want to delete an S3 bucket that Terraform manages. You run `terraform state rm aws_s3_bucket.old` thinking you've deleted it. You move on. The bucket continues to exist in your cloud account, silently accumulating storage costs or causing a naming conflict when you try to recreate it later.

Fix: `state rm` only removes the state entry — the ledger line. The real resource is untouched. To actually delete a resource that Terraform manages, remove it from your configuration and run `terraform apply`, which will plan a destroy. Use `state rm` only when you want to release a resource from Terraform's management without destroying it — for example, before handing it off to a different team, a different Terraform root, or a different tool entirely.

**Pitfall 5: Ignoring that secrets live in state**

The tell: you share your state file with a contractor by attaching it to a Slack message, email, or Jira ticket, treating it like any other config file. Or you let a developer download state to their laptop during debugging and leave it there.

Fix: Treat state as a secrets document with restricted distribution. Use a remote backend with access controls so only the CI/CD system and authorized operators can read it. When someone needs to debug, give them the output of `terraform state show` for the specific resource they need — not the raw state file. Rotate any credentials that have appeared in state if you are ever uncertain about who has seen it.

**Pitfall 6: Losing the only copy of state**

The tell: state lives in a single `terraform.tfstate` file on one engineer's laptop. That engineer's laptop dies, or they accidentally run `rm terraform.tfstate` thinking it was a cached artifact. Now no one knows what Terraform manages, what IDs the real resources have, or how to safely make changes.

Fix: The moment a Terraform workspace manages anything real, move state to a remote backend with versioning enabled. If you are in the early stages of a project and using local state, make a habit of committing the state file — wait, no, see Pitfall 1. The real fix is: use a remote backend. There is no durable safe solution for local state management on a team. Rung 6 exists for exactly this reason.

---

## Terms used

- **State file** — the JSON document (`terraform.tfstate` locally, or a remote equivalent) that records every resource Terraform manages, mapping each resource address to the real-world ID and cached attributes.

- **Resource address** — the dotted path that uniquely identifies a resource within a Terraform configuration, such as `aws_s3_bucket.uploads` or `module.networking.aws_vpc.main`. This is the key in the state ledger.

- **Real resource ID** — the identifier the cloud provider assigned to a resource at creation time (e.g., an EC2 instance ID, an S3 bucket name, a GCP project ID). Terraform uses this to call provider APIs for read/update/delete operations.

- **Cached attributes** — the full set of attribute values Terraform stored when it last observed a resource through the provider API. Used for computing diffs on future plans and for resolving references from other resources.

- **Authoritative state** — the principle that state is the single source of truth Terraform uses to understand what it manages. Resources not in state are invisible; state entries whose resources have vanished trigger recreates.

- **Divergence** — the condition where state's cached view of a resource no longer matches the resource's actual configuration in the cloud, typically caused by out-of-band (manual) changes.

- **`terraform state list`** — lists all resource addresses currently tracked in the state file. Read-only; safe to run at any time.

- **`terraform state show`** — prints the cached attributes for a single resource address. Read-only; safe to run at any time.

- **`terraform state mv`** — renames a state entry from one address to another without touching the real resource. The essential tool for resolving destroy/recreate plans caused by code refactors that change a resource's address.

- **`terraform state rm`** — removes a state entry without touching or destroying the real resource. Releases the resource from Terraform's management. Used before reimporting under a new address, or when intentionally handing a resource off to unmanaged status.

- **Refactor** — a code change that alters the structure or naming of a Terraform configuration without intending to change the underlying infrastructure. Address-changing refactors require `state mv` to avoid unintended destroy/recreate.

- **Unmanaged resource** — a cloud resource that exists but has no entry in Terraform's state file; invisible to Terraform plans and applies.

---

## Going deeper

**Read:**

- The Terraform documentation on state internals explains the full schema of the state file, what each field means, and how the version number is used for schema migration. Understanding the schema makes `state show` output much more readable.
- The `terraform state` command documentation covers every flag for each subcommand, including `-state` (to specify an alternate state file path) and `-backup` (to control where backup files land).
- Search for write-ups on "terraform state surgery" — there is a large body of practitioner experience documenting the common operations in detail, including moving resources between modules and resolving count-to-for_each migrations.

**Practice:**

- Create a simple two-resource configuration (any provider you have access to — even `null_resource` or `terraform_data` resources work if you have no cloud credentials). Name one resource `"foo"`. Apply. Rename it to `"bar"` in code. Run `plan` to see the destroy/create. Run `state mv`. Run `plan` again to confirm the no-op. Do this until the muscle memory is there.
- Practice `state rm`: after applying, run `state rm` on one resource. Notice that `state list` no longer shows it. Run `plan` — observe that Terraform now wants to recreate it. Run `state mv` in reverse (by re-importing) or restore from the backup file Terraform created automatically before the `rm`.
- Inspect your state file with `terraform state show` on a real resource you've created. Find where a secret attribute appears — connection strings, keys, passwords. Let this make the sensitivity concrete.

**Bridge to Rung 6:**

Everything in this lesson assumed state lives on your local disk. That assumption fails the moment a second person joins your team, or the moment you need your CI/CD pipeline to also run Terraform. Two people applying against local state files will immediately diverge — their ledgers go out of sync and both believe they hold the authoritative copy. Rung 6 solves this by moving state to a shared **remote backend**: a central location (S3 + DynamoDB, Terraform Cloud, Google Cloud Storage, and others) that all operators and pipelines read from and write to. Remote backends also introduce **state locking** — a mechanism that prevents two applies from running simultaneously and corrupting state. Once you understand state as a ledger (Rung 5), remote backends are simply the answer to "where does the ledger live when more than one person needs to use it?"
