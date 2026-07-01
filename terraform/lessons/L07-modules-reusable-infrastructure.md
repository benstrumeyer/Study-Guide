# L07 — Modules: Reusable Infrastructure

> **The appliance contract**: A module is a well-labeled appliance — you know its plugs (inputs) and outlets (outputs) without opening the case, and you can plug in multiple identical units without them interfering with each other.

**Tier:** Advanced  ·  **Lesson handle:** A small versioned module with a clean interface, instantiated multiple times with `for_each`, where removing a middle instance affects only that instance.

---

## Intuition

Think about the appliances in your kitchen. You have a toaster, a coffee maker, a blender. You do not know — and do not need to know — what happens inside the coffee maker when you push the button. You know two things: what goes in (water, grounds, electricity) and what comes out (coffee). The interface is stable. You can swap out one brand of coffee maker for another without rewiring the kitchen. You can put two coffee makers on the counter and they operate independently. That is a module.

Now think about how you identify those coffee makers. Say you bought three and lined them up on a shelf. If you label them by position — slot 1, slot 2, slot 3 — and you remove the one in slot 2, you have a gap. You either leave the gap or you shift everything: the old slot 3 becomes the new slot 2. Anyone who had a note saying "the good coffee maker is in slot 3" now has a stale note. That is what `count` does: it numbers your resources by position in a list, and removing a middle element renumbers everything after it.

Now imagine you label the same three coffee makers by name — "office", "guest-room", "kitchen". You remove "guest-room". "Office" and "kitchen" are undisturbed. They are still where they were, still labeled what they were. That is what `for_each` does: it keys your resources by a stable identifier from a map, and removing one key touches only that one resource.

Hold those two images — the appliance interface and the named-vs-numbered lockers — through everything that follows. They will explain every decision this lesson asks you to make.

---

## What's actually happening

### A module is a directory of configuration with declared inputs and outputs

Every Terraform configuration you have ever written is already a module. When you run `terraform apply` from a directory, Terraform calls that directory the **root module**. The root module is the entry point: it is where Terraform starts reading `.tf` files, where you supply your top-level variables, and where you see outputs printed at the end of an apply.

A **child module** is any module that the root module (or another child module) calls with a `module` block. Child modules live in their own directory, and they are invoked by pointing a `source` argument at that directory. Child modules are composable: a root module can call module A, which calls module B, building a tree of configuration with well-defined interfaces at every junction.

The physical structure is always the same: a directory containing `.tf` files. There is nothing magic about a module directory — it is just config. What makes it a module is that you are calling it from somewhere else, and that call passes in inputs and reads back outputs.

```
my-project/
├── main.tf          # root module — calls child modules
├── variables.tf     # root inputs
├── outputs.tf       # root outputs
└── modules/
    └── vpc/
        ├── main.tf      # child module — VPC resources
        ├── variables.tf # what the caller must provide
        └── outputs.tf   # what the caller can read back
```

When Terraform processes a `module` block, it drops into that directory, expands all its `.tf` files, binds the input variables, and treats the module's resources as a sub-graph under the module's address namespace. A resource `aws_vpc.main` inside the `vpc` module called as `module.vpc` gets the full address `module.vpc.aws_vpc.main`. This namespace is how Terraform keeps multiple module instances from colliding with each other.

### Interface design: small, intentional inputs and outputs that hide implementation

A module's `variables.tf` is its function signature. A module's `outputs.tf` is its return value. Everything in the middle — how many internal resources there are, how they are named, what tags they carry internally — is an implementation detail that callers should not depend on.

Good module interfaces are narrow. A module that provisions a managed database should accept a handful of parameters: instance size, engine version, allocated storage, a subnet group ID, and maybe a name suffix. It should not accept thirty individual tag keys as separate variables, nor should it expose every internal resource attribute as an output. Narrow interfaces let you refactor the internals — switching from one resource type to another, adding a secondary replica, changing the backup window — without touching any caller.

This is the function-signature analogy in full: a function with twenty parameters is a sign that the function is doing too much or that its caller is micromanaging its internals. The same is true for a module. When you find yourself threading twelve variables through a module just to reach a deeply nested resource, the module boundary is probably drawn in the wrong place.

Outputs are the other half of the contract. A module should expose the IDs, ARNs, names, or connection strings that callers need to wire modules together. If a network module creates a VPC and subnets, it should output the VPC ID and the subnet ID list. If a database module creates an RDS instance, it should output the endpoint and the security group ID. Callers read these with `module.<name>.<output_name>` and can pass them as inputs to other modules, creating a dependency graph that Terraform resolves in the right order.

What a module should not expose: internal resource names, intermediate local values, or anything that would force callers to care about how the internals are arranged. The moment a caller starts reaching into a module's internals, you have a leaky abstraction, and every refactor of the module becomes a breaking change for callers.

### Versioning from a registry or pinned Git ref

A module's `source` argument tells Terraform where to find the module's files. There are several forms:

- **Local path**: `source = "./modules/vpc"` — relative path on disk. Fine for modules that live in the same repository, but you cannot version them independently.
- **Terraform Registry**: `source = "terraform-aws-modules/vpc/aws"` — fetches a published module from the public or private registry. Always pair with a `version` argument.
- **Git ref**: `source = "git::https://github.com/example/modules.git//vpc?ref=v1.2.0"` — fetches directly from a Git repository, pinned to a tag, branch, or commit SHA.

The `version` argument (for registry sources) or the `?ref=` query parameter (for Git sources) is your version pin. Without it, Terraform will fetch whatever is at the default branch tip the next time someone runs `terraform init`. That means two engineers initializing the same configuration on different days may get different module code. It also means that a maintainer pushing a breaking change to the default branch will silently break your infrastructure the next time you run `init`.

Unpinned module sources are a reproducibility problem and a supply-chain risk. Reproducibility: you cannot guarantee that `terraform plan` produces the same diff tomorrow as it did today. Supply-chain: a compromised or careless module author can push malicious or broken code that propagates to every consumer who runs `init`.

Pin everything that is not a local path. For registry modules, `version = "~> 3.0"` is a reasonable constraint — it allows patch and minor updates within the `3.x` series but not a major version bump. For Git sources, prefer a tag (`?ref=v1.2.0`) over a branch (`?ref=main`), because tags are immutable by convention while branches move.

When you update a module version, run `terraform init -upgrade` to fetch the new code, then `terraform plan` to see what changes. Treat a module version bump the same way you treat a dependency upgrade in application code: read the changelog, understand what changed, and review the plan output carefully before applying.

### count (positional list) vs for_each (keyed map)

Both `count` and `for_each` are meta-arguments — they modify the behavior of a `resource` or `module` block rather than describing the resource's configuration. They are the two ways to create multiple instances of something from a single block of code.

`count` takes an integer. Terraform creates N instances indexed from zero. Each instance is addressed as `resource_type.name[0]`, `resource_type.name[1]`, and so on. The instances live in a list, and their indices are their only stable identity.

`for_each` takes a map or a set of strings. Terraform creates one instance per key, addressed as `resource_type.name["key"]`. The instances live in a map keyed by whatever strings you provide, and those strings are their stable identity.

Inside a `count` block, you reference the current instance's index with `count.index`. Inside a `for_each` block, you reference the current instance with `each.key` (the map key) and `each.value` (the map value). For a map of objects, `each.value` might be the object containing all the configuration for that instance.

```hcl
# count — indexed by position
resource "aws_iam_user" "ops" {
  count = length(var.usernames)
  name  = var.usernames[count.index]
}

# for_each — keyed by name
resource "aws_iam_user" "ops" {
  for_each = toset(var.usernames)
  name     = each.key
}
```

For module blocks, the syntax is identical — you put `count` or `for_each` inside the `module` block.

```hcl
module "bucket" {
  for_each = var.bucket_configs   # a map of objects
  source   = "./modules/s3-bucket"
  version  = "~> 2.0"

  bucket_name = each.key
  versioning  = each.value.versioning
  region      = each.value.region
}
```

### The renumbering trap

Here is what makes `count` dangerous for any set that might change over time. Suppose you have a list `["alice", "bob", "carol"]` and you use `count = 3`. Terraform creates:

- `aws_iam_user.ops[0]` — alice
- `aws_iam_user.ops[1]` — bob
- `aws_iam_user.ops[2]` — carol

Now you remove "bob" from the list, leaving `["alice", "carol"]`. Terraform sees a list of length 2. It computes:

- `aws_iam_user.ops[0]` should still be alice — no change.
- `aws_iam_user.ops[1]` should now be carol — but index 1 was bob. Terraform plans to destroy the bob user and create a carol user at index 1.
- `aws_iam_user.ops[2]` — no longer exists. Terraform plans to destroy it.

So removing "bob" from the middle triggers a destroy of both bob and carol, and a create of carol at bob's old index. Carol's IAM user is destroyed and recreated, which means new ARN, new access keys, any policies bound to the old ARN are now dangling. In a production environment this is not just noise — it is potentially an outage or a security incident.

With `for_each`, the same scenario plays out cleanly. You have a map:

```hcl
{ "alice" = {...}, "bob" = {...}, "carol" = {...} }
```

Terraform creates:

- `aws_iam_user.ops["alice"]`
- `aws_iam_user.ops["bob"]`
- `aws_iam_user.ops["carol"]`

You remove "bob" from the map. Terraform sees that `["alice"]` and `["carol"]` still exist and are unchanged. It only plans to destroy `["bob"]`. Alice and Carol are completely undisturbed.

This is the entire argument for preferring `for_each` over `count` whenever your set of instances might change. The only time `count` is clearly appropriate is when the number is either truly static (always exactly one, or always exactly zero — for conditional resources) or when the index is genuinely meaningless and the set will never shrink from the middle.

### Passing variables in and reading module outputs out

Calling a module looks like this in your root configuration:

```hcl
module "app_vpc" {
  source  = "terraform-aws-modules/vpc/aws"
  version = "~> 5.0"

  name            = "app-vpc"
  cidr            = "10.0.0.0/16"
  azs             = ["us-east-1a", "us-east-1b", "us-east-1c"]
  private_subnets = ["10.0.1.0/24", "10.0.2.0/24", "10.0.3.0/24"]
  public_subnets  = ["10.0.101.0/24", "10.0.102.0/24", "10.0.103.0/24"]
}
```

Every argument in the module block corresponds to an `input variable` declared in the module's `variables.tf`. If the module variable has no default and you do not provide the argument, Terraform will error at plan time. If it has a default, the argument is optional.

After an apply, you read the module's outputs from the root module like this:

```hcl
resource "aws_db_subnet_group" "main" {
  name       = "main"
  subnet_ids = module.app_vpc.private_subnets  # reading an output
}
```

And if you have multiple instances from `for_each`, you can read a specific instance's output:

```hcl
module.bucket["logs"].bucket_arn
module.bucket["assets"].bucket_arn
```

Or collect all of them into a map with a `for` expression:

```hcl
output "all_bucket_arns" {
  value = { for k, v in module.bucket : k => v.bucket_arn }
}
```

The dependency graph flows automatically: because `aws_db_subnet_group.main` references `module.app_vpc.private_subnets`, Terraform knows to apply the VPC module before the subnet group. You do not need `depends_on` when you are wiring modules through outputs and inputs — the reference itself establishes the ordering.

---

## The workflow (copy this)

**Goal:** Extract a reusable piece of infrastructure into a versioned child module, instantiate it multiple times with `for_each`, then verify that removing one instance from the middle touches only that instance.

**Step 1 — Identify what to extract.**
Look at your root configuration for a cluster of resources that belong together conceptually and that you might need more than one copy of. Good candidates: an S3 bucket with standard tagging and lifecycle rules, a small network segment, a service account with standard permissions. Bad candidates: a one-off resource with no repeated pattern, something so project-specific it will never generalize.

**Step 2 — Create the module directory and write its interface.**
Make a new directory under `modules/` (or a separate repository for shared modules). Start with `variables.tf` and `outputs.tf` before writing `main.tf`. Declaring the interface first forces you to think about what the caller needs to provide and what they need to get back, before you get lost in implementation details.

```
modules/
└── tagged-bucket/
    ├── variables.tf
    ├── main.tf
    └── outputs.tf
```

**Step 3 — Write the module internals.**
Fill in `main.tf` with the resources. Use `var.<name>` to reference the input variables. Keep implementation details private — internal resource names, computed locals, helper data sources. Only expose what callers genuinely need.

**Step 4 — Call the module from the root, pinned to a version.**
In your root `main.tf`, write a `module` block. If the module is local, use a local path as the source. If it is in a registry or Git, use the full source address and specify a version pin.

```hcl
module "tagged_bucket" {
  source      = "./modules/tagged-bucket"
  bucket_name = "my-app-logs"
  environment = "prod"
}
```

Run `terraform init` to download or resolve the module source. Run `terraform plan` to verify the expected resources appear under `module.tagged_bucket.*`.

**Step 5 — Instantiate with for_each over a map.**
Replace the single module call with a `for_each` over a map variable. Define the map in `variables.tf` or inline as a local.

```hcl
locals {
  buckets = {
    "logs"   = { environment = "prod",    versioning = true  }
    "assets" = { environment = "prod",    versioning = false }
    "backup" = { environment = "staging", versioning = true  }
  }
}

module "tagged_bucket" {
  for_each = local.buckets
  source   = "./modules/tagged-bucket"

  bucket_name = each.key
  environment = each.value.environment
  versioning  = each.value.versioning
}
```

Run `terraform plan`. You should see three instances being created:
- `module.tagged_bucket["logs"]`
- `module.tagged_bucket["assets"]`
- `module.tagged_bucket["backup"]`

Apply.

**Step 6 — Remove a middle key and plan.**
Remove `"assets"` from the map. Run `terraform plan`. Verify the plan shows exactly one destroy (`module.tagged_bucket["assets"]`) and zero changes to `["logs"]` or `["backup"]`.

```
  # module.tagged_bucket["assets"].aws_s3_bucket.main will be destroyed
  - resource "aws_s3_bucket" "main" {
      - bucket = "assets"
    }

Plan: 0 to add, 0 to change, 1 to destroy.
```

This is the outcome you want: removing a key from a `for_each` map touches only that instance.

**Step 7 (contrast exercise) — Repeat with count to feel the difference.**
Temporarily rewrite the same module call using `count` and a list. Remove a middle item from the list. Run `terraform plan`. Observe the destroy/recreate churn on everything after the removed index. Then revert to `for_each`. The plan diff will make the argument visceral in a way that prose cannot.

---

## Produce the artifact

A module skeleton with a clean interface, plus a decision note on `for_each` vs. `count`.

**`modules/tagged-bucket/variables.tf`**

```hcl
variable "bucket_name" {
  description = "The base name of the S3 bucket. Must be globally unique."
  type        = string
}

variable "environment" {
  description = "Deployment environment (e.g. prod, staging, dev)."
  type        = string
  validation {
    condition     = contains(["prod", "staging", "dev"], var.environment)
    error_message = "environment must be one of: prod, staging, dev."
  }
}

variable "versioning" {
  description = "Enable S3 versioning on the bucket."
  type        = bool
  default     = false
}

variable "tags" {
  description = "Additional tags to merge onto the bucket."
  type        = map(string)
  default     = {}
}
```

**`modules/tagged-bucket/main.tf`**

```hcl
resource "aws_s3_bucket" "main" {
  bucket = var.bucket_name

  tags = merge(
    {
      Environment = var.environment
      ManagedBy   = "terraform"
    },
    var.tags
  )
}

resource "aws_s3_bucket_versioning" "main" {
  bucket = aws_s3_bucket.main.id

  versioning_configuration {
    status = var.versioning ? "Enabled" : "Suspended"
  }
}
```

**`modules/tagged-bucket/outputs.tf`**

```hcl
output "bucket_id" {
  description = "The name/ID of the S3 bucket."
  value       = aws_s3_bucket.main.id
}

output "bucket_arn" {
  description = "The ARN of the S3 bucket."
  value       = aws_s3_bucket.main.arn
}
```

---

**Root `main.tf` — instantiate with for_each**

```hcl
locals {
  buckets = {
    "logs" = {
      environment = "prod"
      versioning  = true
    }
    "assets" = {
      environment = "prod"
      versioning  = false
    }
    "backup" = {
      environment = "staging"
      versioning  = true
    }
  }
}

module "tagged_bucket" {
  for_each = local.buckets
  source   = "./modules/tagged-bucket"
  # For a registry or Git module, add:
  # source  = "git::https://github.com/example/modules.git//tagged-bucket?ref=v1.0.0"

  bucket_name = each.key
  environment = each.value.environment
  versioning  = each.value.versioning
}

output "bucket_arns" {
  description = "ARNs of all managed buckets, keyed by bucket name."
  value       = { for k, v in module.tagged_bucket : k => v.bucket_arn }
}
```

---

**for_each vs. count decision note**

```
USE for_each when:
  - The set of instances may grow or shrink over time
  - Each instance has a meaningful, stable name (environment name, region, service name)
  - Removing one instance must not affect the others
  - You are iterating over a map of configuration objects

USE count when:
  - You need exactly one or zero instances (count = 1 or count = 0 for conditional)
  - The number is fixed and will not change
  - The index is genuinely meaningless (e.g., N identical replicas where you
    only ever change N as a whole, never remove a middle one)

NEVER use count when:
  - You are iterating over a list of names, IDs, or config objects
  - The list might have items added or removed from anywhere but the end
  - You later need to reference a specific instance by its logical identity
```

---

## Pitfalls

**Pitfall 1: Unpinned module sources**
The tell: your module block has `source = "git::https://github.com/example/modules.git//vpc"` with no `?ref=` parameter, or a registry source with no `version` argument. Tomorrow `terraform init` fetches whatever is at the tip of the default branch.
Fix: always pin. For registry modules, use a version constraint like `version = "~> 3.2"`. For Git sources, use an immutable tag: `?ref=v3.2.0`. Treat unpinned module sources as a failing linter rule in code review.

**Pitfall 2: Leaky module interfaces**
The tell: callers pass raw resource names like `security_group_id = module.vpc.aws_security_group.internal.id`, bypassing the module's declared outputs and reaching into its internals.
Fix: every piece of data a caller needs must be declared as a named output in the module's `outputs.tf`. If a caller is reaching past the interface, add the missing output. Leaky dependencies mean any internal refactor breaks callers.

**Pitfall 3: Using count for a set that changes**
The tell: your module or resource uses `count = length(var.names)` and `var.names` is a list of environment names, service names, or user identifiers — things that humans add to and remove from over time.
Fix: convert to `for_each = toset(var.names)` or `for_each = var.config_map`. Run `terraform plan` after the conversion: you should see the instances renamed from positional indices to string keys (Terraform plans these as destroy-and-recreate of the addressed resources, so do this conversion with care in production — use `terraform state mv` to relocate existing state rather than destroying real resources).

**Pitfall 4: for_each over an unstable or derived key**
The tell: your `for_each` key is a value computed at apply time — an ID that only exists after a resource is created, or the output of a `random_id` resource. Terraform requires that `for_each` keys be known before the apply phase begins, because it uses them to build the resource graph.
Fix: `for_each` keys must be known at plan time. Use static strings (names, environment slugs, region codes) or values drawn from input variables and local expressions that do not depend on resource creation. If you truly need a post-apply value as a key, rethink your design — that is usually a sign the module boundary is in the wrong place.

**Pitfall 5: Over-modularizing trivial configuration**
The tell: you have a module whose `main.tf` contains a single resource and whose only variable is the resource's name. The module adds more boilerplate than it saves.
Fix: modules pay off when they encode a non-trivial pattern that would be tedious or error-prone to repeat — standard tagging, security group rules with opinionated defaults, a multi-resource cluster. A single-resource module with one input is almost always just indirection with no benefit. Keep single resources in the root module or inline in whatever module they belong to conceptually.

**Pitfall 6: Forgetting to expose a needed output**
The tell: you write a module, call it from root, then try to pass one of its internal resource IDs to another resource — and Terraform complains that the attribute does not exist on the module. You end up adding `output` blocks reactively as you discover what you need.
Fix: design the outputs before the internals. Ask: what will callers need to wire this module into the rest of the system? VPC ID, subnet IDs, security group IDs, endpoint hostnames, IAM role ARNs. Define those outputs up front. It is far cheaper to declare an output you end up not needing than to discover a missing output mid-apply when downstream resources fail.

---

## Terms used

- **Module**: A directory of Terraform configuration files (`.tf`) treated as a reusable unit. Modules have declared inputs (variables) and outputs. Any configuration is a module; the one you invoke directly is the root module.

- **Root module**: The top-level Terraform configuration that you run `terraform init/plan/apply` against. It is the entry point of the dependency graph and the place where all variables are ultimately supplied and all top-level outputs are printed.

- **Child module**: A module called by another module via a `module` block. Child modules are sub-graphs within the larger resource graph, namespaced under their module address (e.g., `module.vpc`).

- **Module source**: The `source` argument in a `module` block. Tells Terraform where to find the module's files. Can be a local path, a Terraform Registry address, a Git URL, or several other schemes.

- **Module registry**: A hosted catalog of versioned, published modules. The public Terraform Registry is at `registry.terraform.io`. Private registries can be hosted in Terraform Cloud/Enterprise. Registry modules are addressed as `<namespace>/<module>/<provider>` and support the `version` argument.

- **Git ref / version pin**: A specific, immutable point in a Git repository's history — a tag, a commit SHA, or (less ideally) a branch name — used as the `?ref=` parameter when sourcing a module from Git. Pinning to a tag makes the source reproducible.

- **Inputs / outputs**: The declared interface of a module. Inputs are `variable` blocks in the module's `variables.tf` — what the caller must or may provide. Outputs are `output` blocks in the module's `outputs.tf` — what the caller can read back after apply.

- **count**: A meta-argument that creates multiple instances of a resource or module block, indexed by position (0, 1, 2, …). Instances are addressed as `resource_type.name[N]`. Order-sensitive: removing a middle element renumbers subsequent instances.

- **for_each**: A meta-argument that creates multiple instances of a resource or module block, keyed by a map key or set element. Instances are addressed as `resource_type.name["key"]`. Order-insensitive: removing a key only affects that key's instance.

- **Meta-argument**: An argument accepted by a resource or module block that modifies Terraform's behavior rather than the resource's configuration. `count`, `for_each`, `depends_on`, `lifecycle`, and `provider` are all meta-arguments.

- **Index churn / renumbering**: The destructive side-effect of removing a middle element from a `count`-based collection. Terraform re-evaluates all indices and plans to destroy and recreate any resource whose index changes, even if the resource's configuration is otherwise identical.

---

## Going deeper

**Read:**
- The official Terraform documentation on [Module Composition](https://developer.hashicorp.com/terraform/language/modules/develop/composition) explains the patterns for wiring modules together through outputs and inputs at scale.
- The [for_each](https://developer.hashicorp.com/terraform/language/meta-arguments/for_each) and [count](https://developer.hashicorp.com/terraform/language/meta-arguments/count) meta-argument documentation covers the edge cases around `toset`, unknown keys, and the restrictions on what values can drive each meta-argument.
- The [Module Sources](https://developer.hashicorp.com/terraform/language/modules/sources) documentation covers every valid source scheme and the version pinning syntax for each.

**Practice:**
- Take a configuration you have already written (or the state from Rung 6) and identify one cluster of resources that repeats or could repeat. Extract it into a child module with a clean `variables.tf` / `outputs.tf` interface. Call it from the root. Verify the plan is unchanged (no creates, no destroys — the same resources, just now namespaced under `module.*`).
- If you already have a `count`-based resource in any configuration, convert it to `for_each`. Before you apply, use `terraform state mv` to move each existing state entry from its old positional address to its new keyed address. This is an important operational skill — the safe path for migrating `count` to `for_each` in a live environment without destroying real resources.
- Write a module that accepts a `for_each` map at the module level and passes `each.value` fields through to its internal resources. Verify the address structure in `terraform state list`.

**Bridge to Rung 8:**
Rung 7 gives you the ability to build clean, reusable, independently-versioned infrastructure components. Rung 8 asks: how do you use those components across multiple environments — dev, staging, production — without copy-pasting configurations or creating hidden entanglement between environments? The answers involve workspaces, directory-per-environment patterns, and layered state: separate state files for separate layers of infrastructure, so that a change to the database layer cannot accidentally touch the networking layer. The module interface you defined here becomes the stable contract that lets environments share code while keeping their state separate. The `for_each` discipline you learned here applies equally to instantiating the same module across regions or across account IDs. Rung 8 builds directly on everything here.
