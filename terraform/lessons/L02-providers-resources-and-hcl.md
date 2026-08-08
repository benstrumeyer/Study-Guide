# Lesson 2 — Providers, Resources, and HCL

> **The order form and the translator**: HCL is how you describe what you want; providers are how Terraform speaks the language of whatever API you're targeting; and referencing one resource from another is how you tell the builder "put this in the room we just reserved."

**Tier:** Beginner  ·  **Lesson handle:** A configuration with a version-pinned provider and two resources where the second references a computed attribute of the first.

---

## Intuition

Imagine you're renovating a building and you've hired a general contractor. The contractor is good at coordinating work, scheduling trades, and tracking what's been done — but they don't personally speak the languages of every subcontractor on the job. When you need an electrician, the contractor brings in someone who knows the electrical code, knows how the local utility connects service, and knows how to speak to the inspection board. When you need a plumber, a different specialist shows up who speaks that trade fluently. The general contractor doesn't do their jobs; they coordinate and translate your requirements down to each specialist.

Terraform is that general contractor. It knows how to manage state, calculate diffs, order operations, and run the apply loop. But it doesn't inherently know how to talk to AWS, Google Cloud, Azure, GitHub, Datadog, or any of the hundreds of services people manage with it. **Providers** are the specialists. Each provider is a plugin — a compiled binary — that Terraform downloads and invokes. It speaks the exact API dialect of the service it represents. When you declare an AWS provider, Terraform downloads the plugin that knows how to authenticate to AWS, call the right endpoints, interpret the responses, and map them back to the resource model Terraform uses.

Now think about the order form you fill out to hire those specialists. You don't walk through a building and point at things — you write it down precisely. You list the room, the fixture, the specs. **HCL (HashiCorp Configuration Language)** is that order form. It's a structured text format designed to be human-readable and easy to write while still being unambiguous enough for a machine to parse. It's not a general-purpose programming language; it's a configuration language with a narrow, deliberate feature set. You declare blocks of configuration — "here's a resource of this type, with this name, and these properties" — and Terraform figures out what to do with them.

The last piece of the intuition is the most important one for understanding how Terraform orders its work. Suppose your order form says "install the light fixture in Room 4, and connect it to the circuit in Panel B." You don't need to write "first build Room 4, then install the panel, then do the fixture." The reference itself encodes the order. The electrician reads "Room 4" and understands that Room 4 must exist first. **When one resource in your HCL references an attribute of another resource, Terraform reads that reference as an implicit dependency.** It builds a directed acyclic graph of the work, and it walks that graph in the right order automatically. You almost never need to spell out "do this before that" explicitly, because the references do it for you.

---

## What's actually happening

### HCL building blocks

HCL files are composed of **blocks**. A block is a named structure with a type, optional labels, and a body enclosed in curly braces. The body contains **arguments** — key-value pairs that configure that block. Here's the basic anatomy:

```hcl
block_type "label_one" "label_two" {
  argument_name = "argument_value"
  another_arg   = 42
}
```

The block type tells Terraform what kind of thing this is: `terraform`, `provider`, `resource`, `variable`, `output`, `locals`, `data`, and so on. Labels are identifiers that further qualify the block — for a resource, the first label is the resource type and the second is a local name you choose. Arguments are the actual configuration values inside.

HCL supports a small set of value types for arguments:

- **Strings**: written in double quotes, `"us-east-1"`. HCL supports interpolation inside strings using `${}`, which is how you embed expressions and references.
- **Numbers**: plain integers or decimals, `8`, `3.14`.
- **Booleans**: `true` or `false`, unquoted.
- **Lists**: ordered sequences in square brackets, `["a", "b", "c"]`.
- **Maps**: key-value collections in curly braces, `{ key = "value", other = "thing" }`.
- **Null**: `null`, used to explicitly unset a value.

HCL also supports multi-line strings (heredoc syntax), nested blocks inside a resource body, and the `for` expression for constructing collections — but at this rung you'll mainly be writing arguments of the simple types above.

Comments in HCL use `#` for single-line and `/* */` for multi-line, just like many languages.

### The resource type-name-body form

Resources are the central unit of Terraform configuration. The syntax is always:

```hcl
resource "<TYPE>" "<LOCAL_NAME>" {
  # arguments
}
```

The **type** is a dotted identifier like `aws_vpc`, `google_storage_bucket`, or `github_repository`. The first segment (`aws`, `google`, `github`) is a hint about which provider manages this resource type, though Terraform resolves it formally through the provider configuration. The rest (`vpc`, `storage_bucket`, `repository`) identifies the specific kind of resource within that provider.

The **local name** is a label you choose — it only has meaning within your Terraform configuration. It's how you reference this resource elsewhere. `aws_vpc "my_network"` and `aws_vpc "primary"` are two different resources of the same type; the name just helps you tell them apart in your own code.

The combination of type and local name forms the **resource address**: `aws_vpc.my_network`. This is the string you'll see in `terraform plan` output, in state files, and in your own references. It uniquely identifies this resource within the module.

Don't confuse the local name with anything in the cloud. When Terraform creates an `aws_vpc` named `"my_network"` in your config, the VPC that gets created in AWS has its own ID (something like `vpc-0a1b2c3d4e5f`). The local name `my_network` is Terraform's handle; the real ID is something AWS assigns after creation. This distinction between what you name things in HCL and what the cloud calls them is a constant source of confusion for beginners, so anchor it now.

### Providers as API plugins

A **provider** is a plugin that Terraform downloads and uses to interact with a specific API. When you run `terraform init`, Terraform reads your configuration, identifies which providers you've declared, and downloads their binaries into a `.terraform/providers/` directory inside your working directory.

Providers exist for a huge range of targets — not just major cloud platforms. There are providers for DNS registrars, GitHub, PagerDuty, PostgreSQL databases, Kubernetes clusters, random value generation, local files, time-based resources, and hundreds of other things. "Provider" just means "a plugin that manages some external API." Don't carry the mental model that providers are only cloud services; that will mislead you later.

To declare which providers your configuration needs, you use a `terraform` block containing a `required_providers` block:

```hcl
terraform {
  required_providers {
    aws = {
      source  = "hashicorp/aws"
      version = "~> 5.0"
    }
  }
}
```

The `source` is a registry address — `hashicorp/aws` is shorthand for `registry.terraform.io/hashicorp/aws`. The `version` is a **version constraint** that tells Terraform which versions of the provider it's allowed to use.

Version constraints use a small set of operators:

- `"5.0.0"` — exactly this version.
- `">= 5.0.0"` — this version or higher.
- `"~> 5.0"` — allow patch-level changes, so `5.0.x` but not `5.1`. The `~>` operator (called the "pessimistic constraint") pins the leftmost specified segment and allows the rightmost to increment.
- `">= 5.0, < 6.0"` — a range, combining two constraints with a comma.

The `~>` operator is the most commonly used for provider pinning because it lets you receive bug fixes automatically (patch releases) while protecting you from breaking changes in minor or major versions.

After `terraform init` runs and downloads providers, it writes a **lock file**: `.terraform.lock.hcl`. This file records the exact version of each provider that was selected, along with cryptographic hashes of the provider binary. The purpose is repeatability: if you commit the lock file to version control, anyone who runs `terraform init` on the same repo will get the exact same provider versions and can verify the binary hasn't been tampered with. Think of it like a `package-lock.json` or `Gemfile.lock` — it's the difference between "we agreed to use approximately this version" and "we are all running exactly this binary."

Once a provider is declared in `required_providers`, you configure it with a `provider` block:

```hcl
provider "aws" {
  region = "us-east-1"
}
```

The label on the provider block matches the key you used in `required_providers` (`"aws"` in this case). Provider configuration typically includes authentication details and regional settings, though many providers also support environment variables and credential files so the `provider` block can be minimal or empty.

### Referencing attributes and the implicit dependency graph

This is the most important conceptual piece of this lesson. Resources have two categories of values:

**Arguments** are values you supply in your configuration. You write them explicitly: the region, the name, the size, the tags. Terraform sends these to the provider when creating or updating a resource.

**Attributes** are values that Terraform learns from the cloud after a resource is created (or sometimes that it can compute before creation). An AWS VPC gets an ID (`id`) assigned by AWS at creation time. A subnet gets a `cidr_block` you set, but also an `arn` AWS assigns. An S3 bucket gets a `bucket_domain_name` that depends on the bucket name and the region. You can't know these values before the resource exists — they're outputs from the API call.

The syntax for referencing a resource's attribute is:

```
<resource_type>.<local_name>.<attribute_name>
```

For example:

```hcl
subnet_id = aws_subnet.public.id
```

This says: "use the `id` attribute of the resource `aws_subnet` with local name `public`."

When Terraform parses your configuration and sees this reference, it understands two things simultaneously: (1) the value to use here is the `id` of `aws_subnet.public`, and (2) `aws_subnet.public` must be created before whatever resource contains this reference. The reference creates the dependency. Terraform builds a directed acyclic graph from all these references and walks it in topological order — things with no dependencies go first, things that depend on them go second, and so on.

This is why the mental model of "writing 'put it in the room we just built'" is so accurate. You're not giving Terraform a sequential script. You're giving it a web of declared relationships, and it figures out the sequence automatically.

```mermaid
flowchart TD
    A["aws_vpc.main<br/>(argument: cidr_block)"] -->|computed id referenced by| B["aws_subnet.public<br/>(argument: vpc_id = aws_vpc.main.id)"]
```
*Referencing a computed attribute creates the implicit dependency edge Terraform uses to order creation.*

### Arguments you set vs. attributes Terraform computes

Getting fluent with this distinction takes a few hours of practice but it's worth being explicit about now. When you look at provider documentation for a resource type, it will list:

- **Required arguments**: you must supply these or Terraform will error before even calling the API. Examples: `bucket` for an S3 bucket, `ami` for an EC2 instance.
- **Optional arguments**: you can set these; if you don't, the provider uses a default. Examples: `tags`, `enable_dns_support` on a VPC.
- **Computed attributes**: Terraform (via the provider) fills these in after the resource is created or read. You can reference them in other resources but you cannot set them yourself. Examples: `id`, `arn`, `domain_name`.
- **Arguments that are also attributes**: some fields are optional arguments with a default that the cloud picks if you don't specify — like `availability_zone` on a subnet. If you don't set it, AWS picks one and Terraform learns what it chose. The field acts as both an optional argument and a computed attribute.

In a `terraform plan`, attributes that are computed but not yet known show up as `(known after apply)`. This is Terraform telling you: "I know I'll need this value, but I can't know it until the dependency is created." It's not an error; it's the natural state of a reference to a not-yet-existing resource. After the apply runs, the state file holds the real value.

### depends_on for the rare explicit case

Most of the time, referencing attributes is enough to communicate ordering. But occasionally two resources have a dependency that isn't expressed by any attribute reference. The classic case is an IAM policy attachment and a resource that needs that policy to function: you might not reference any attribute of the policy in the resource itself, but the resource will fail unless the policy is attached first.

For these situations, HCL provides `depends_on`:

```hcl
resource "aws_instance" "app" {
  # ...
  depends_on = [aws_iam_role_policy_attachment.app_policy]
}
```

`depends_on` takes a list of resource addresses (without quotes, without an attribute suffix). It forces Terraform to create or update those resources before touching the one that declares the dependency.

The important nuance: `depends_on` is a blunt instrument. It tells Terraform nothing about *why* the dependency exists, and it can interfere with Terraform's ability to parallelize work. It also makes your configuration harder to reason about because the dependency isn't visible at the point of use — a reader has to notice the `depends_on` block. Use it only when no natural attribute reference can communicate the ordering. If you find yourself reaching for `depends_on` frequently, it's often a sign that you're missing a cleaner reference that would both communicate the dependency and provide the value you need.

---

## The workflow (copy this)

Follow these steps every time you write a new Terraform configuration from scratch.

**Step 1: Declare required_providers with a version constraint.**

Open (or create) `main.tf`. Write the `terraform` block and name every provider you'll use, with its registry source and a `~>` version constraint pinned to the major version you've chosen. For example:

```hcl
terraform {
  required_providers {
    aws = {
      source  = "hashicorp/aws"
      version = "~> 5.0"
    }
  }
}
```

Look up the current stable major version in the provider's documentation or registry page before you pin it. Do not leave `version` empty — an unpinned provider will silently upgrade across major versions and break your configuration.

**Step 2: Configure the provider.**

Add a `provider` block for each provider you declared. At minimum, set any required configuration like region or project. Check whether authentication is better supplied via environment variables (which is usually safer than putting credentials in HCL files).

```hcl
provider "aws" {
  region = "us-east-1"
}
```

**Step 3: Write the first resource.**

Identify the foundational resource — the one that other resources will depend on. Write its `resource` block, filling in required arguments. Give it a local name that describes its role in your system, not its type (good: `"primary"`, `"shared"`, `"public"`; bad: `"vpc1"`, `"thing"`, `"test"`).

**Step 4: Write a second resource that references a computed attribute of the first.**

Look at the first resource's provider documentation to find its computed attributes. Commonly used ones are `id`, `arn`, `name`, and type-specific things like `cidr_block` or `endpoint`. Reference the relevant attribute inside the second resource's body using `<type>.<name>.<attribute>` syntax.

```hcl
resource "aws_subnet" "public" {
  vpc_id     = aws_vpc.main.id       # references first resource's computed id
  cidr_block = "10.0.1.0/24"
}
```

At this point, you've created an implicit dependency. Terraform will create `aws_vpc.main` before `aws_subnet.public` because the subnet's `vpc_id` argument refers to the VPC's `id` attribute.

**Step 5: Run terraform init, then terraform plan, and read the inferred ordering.**

Run `terraform init` first. This is mandatory whenever you've added or changed providers — init downloads the provider plugins and writes (or updates) the lock file. Skipping this step after a provider change is one of the most common beginner errors.

Then run `terraform plan`. Read the output carefully:

- Resources appear in plan output with `+` (create), `~` (update in place), or `-/+` (replace). At this rung you'll see only `+`.
- Notice the order in which resources appear. Terraform shows them in dependency order — the foundational resource comes before the resources that depend on it.
- Attributes that can't be computed until apply are shown as `(known after apply)`. These are the computed attributes your second resource will consume.

You don't need to apply to complete this lesson's learning. The plan output is enough to confirm that Terraform correctly read your references and inferred the ordering.

---

## Produce the artifact

This is the template for the lesson handle. Copy it, fill in the bracketed placeholders, and annotate it as shown.

```hcl
# ============================================================
# terraform/main.tf
# Lesson 2 artifact: version-pinned provider + two linked resources
# ============================================================

terraform {
  required_providers {
    # ARGUMENT: source tells Terraform where to download the provider
    # ARGUMENT: version is a constraint you set — pins what gets downloaded
    aws = {
      source  = "hashicorp/aws"
      version = "~> 5.0"       # pin major version; allow patch releases
    }
  }
}

provider "aws" {
  # ARGUMENT: region is a required argument you supply
  region = "us-east-1"
}

# ---- First resource: the foundational one ----

resource "aws_vpc" "main" {
  # ARGUMENT: cidr_block is required — you set it
  cidr_block = "10.0.0.0/16"

  # ARGUMENT: enable_dns_hostnames is optional — you can omit it
  enable_dns_hostnames = true

  # ARGUMENT: tags is optional
  tags = {
    Name = "main-vpc"
  }

  # COMPUTED ATTRIBUTE (not written here, available after apply):
  #   aws_vpc.main.id          — the VPC ID AWS assigns at creation
  #   aws_vpc.main.arn         — the VPC's ARN
  #   aws_vpc.main.owner_id    — the AWS account ID that owns it
}

# ---- Second resource: depends implicitly on the first ----

resource "aws_subnet" "public" {
  # ATTRIBUTE REFERENCE: pulls the computed id from aws_vpc.main
  # This reference is what creates the implicit dependency —
  # Terraform will not create this subnet until the VPC exists.
  vpc_id = aws_vpc.main.id           # <-- ATTRIBUTE reference (computed)

  # ARGUMENT: cidr_block is an argument you supply
  cidr_block = "10.0.1.0/24"        # <-- ARGUMENT (you set this)

  # ARGUMENT: availability_zone is optional; if omitted, AWS picks one
  # and Terraform learns the chosen value (acts as computed attribute too)
  availability_zone = "us-east-1a"

  tags = {
    Name = "public-subnet"
  }
}
```

**Checklist before running plan:**

- [ ] `required_providers` block is inside the `terraform {}` block
- [ ] `version` constraint uses `~>` and is pinned to a major version
- [ ] Provider block label matches the key in `required_providers`
- [ ] First resource has a clear, role-describing local name
- [ ] Second resource references a computed attribute of the first with `<type>.<name>.<attribute>` syntax
- [ ] `terraform init` has been run (or will be run before plan)
- [ ] No credentials or secret values are hardcoded in the HCL files

---

## Pitfalls

**Pitfall 1: Unpinned provider versions**

The tell: Your `required_providers` block omits `version` entirely, or uses a very loose constraint like `">= 1.0"`. Everything works today. Six months later, a collaborator runs `terraform init` on a fresh checkout and gets a different major version of the provider. Arguments that used to exist are renamed. Resources behave differently. The apply that was routine now destroys and recreates things unexpectedly.

Fix: Always pin to a specific major version using `~> <major>.<minor>` or `~> <major>.0`. Treat the lock file as a first-class artifact: commit `.terraform.lock.hcl` to version control so every checkout resolves to the same provider binary.

---

**Pitfall 2: Confusing the local name with the real resource name or ID**

The tell: You name a resource `"my_app_vpc"` in HCL and expect to see something called `my_app_vpc` in the AWS console. Or you reference `aws_vpc.my_app_vpc` expecting to get the VPC's human-readable name tag. Neither is true. The local name only exists in HCL.

Fix: Keep two mental buckets separate. Bucket one: names in HCL (`aws_vpc.main`, `aws_subnet.public`) — these are your handles for wiring resources together in config. Bucket two: names in the cloud (`vpc-0a1b2c3d`, `subnet-09ef12`) — these are assigned by the API and stored in state. If you want a human-readable name visible in the console, set a `Name` tag or a `name` argument (depending on what the resource type supports).

---

**Pitfall 3: Referencing a computed attribute before it exists — outside of a proper reference**

The tell: You try to use a computed attribute in a context where Terraform can't model the dependency — for example, inside a `count` expression or a `for_each` key, where Terraform needs to know the value at plan time before anything is applied. Terraform errors with something about "value is not known until apply" and it can't proceed.

Fix: Computed attributes can be referenced freely in most argument positions — Terraform handles the `(known after apply)` dance automatically. The restriction is in *structural* positions: `count`, `for_each`, and certain `provider` configurations need values known at plan time. For those positions, use literal values, variables, or `locals` rather than references to computed attributes. This restriction is explored more at Rung 7 when modules and for_each interact.

---

**Pitfall 4: Overusing depends_on instead of natural references**

The tell: You have `depends_on` in many resource blocks. Your configuration is hard to follow because the ordering rationale is scattered in `depends_on` clauses rather than visible at the points of use. Occasionally, plans run slower than expected because Terraform can't parallelize as much as it could.

Fix: Ask whether you can communicate the ordering through a reference. If Resource B needs something from Resource A, see if there's an attribute of A that B actually uses — reference it. That gives you both the correct ordering and the value. Only fall back to `depends_on` when the dependency is purely behavioral (Resource B needs A's side-effects but doesn't use any of A's attributes).

---

**Pitfall 5: Assuming all providers are clouds**

The tell: A teammate adds a `random` provider (for generating random suffixes on resource names) or a `local` provider (for writing files to disk) or a `null` provider, and you're confused because these aren't API services. You try to find the "cloud" these correspond to.

Fix: Expand the mental model. A provider is any plugin that manages a lifecycle: create, read, update, delete. `hashicorp/random` manages random values with a stable lifecycle. `hashicorp/local` manages files on disk. `hashicorp/time` manages time-based resources. Many organizations also write internal providers for their own APIs. The pattern is identical regardless of what's behind it.

---

**Pitfall 6: Editing the configuration to add a new provider but forgetting to re-run init**

The tell: You add a new `required_providers` entry for, say, `hashicorp/random`. You run `terraform plan`. Terraform errors that it can't find a required provider. You've already defined the provider, so why doesn't it work?

Fix: `terraform init` is not a one-time setup command. It must be run every time you change `required_providers` — adding, removing, or changing a provider source or version constraint. Init is what actually downloads the provider binary. Until init runs, the provider doesn't exist in `.terraform/providers/` and Terraform can't use it. Make `init` → `plan` → `apply` the automatic sequence in your muscle memory.

---

## Terms used

- **HCL (HashiCorp Configuration Language)**: The configuration language Terraform uses. Structured around blocks and arguments; designed for human readability and unambiguous machine parsing. Not a general-purpose programming language.

- **Block**: A named structure in HCL with a type, zero or more string labels, and a body enclosed in `{}`. Examples: `terraform {}`, `resource "aws_vpc" "main" {}`, `provider "aws" {}`.

- **Argument**: A key-value pair inside a block body that configures that block. Arguments are values *you supply* to the provider or to Terraform itself. Example: `region = "us-east-1"`.

- **Attribute**: A value associated with a resource that Terraform learns from the cloud, either after creation (computed) or by reading existing state (refreshed). Referenced with `<type>.<name>.<attribute>` syntax. Example: `aws_vpc.main.id`.

- **Provider**: A downloadable plugin that knows how to interact with a specific external API. Providers implement the create/read/update/delete operations for every resource type they support. Not limited to clouds — providers exist for databases, SaaS tools, version control systems, and more.

- **required_providers**: A nested block inside the `terraform {}` block that declares which providers a configuration needs, where to download them from (source), and which versions are acceptable (version constraint).

- **Version constraint**: A string that expresses acceptable provider versions. Common operators: `~>` (pessimistic, allows rightmost increment), `>=`, `<=`, `=`, and comma-separated ranges. Example: `"~> 5.0"`.

- **Provider lock file**: The `.terraform.lock.hcl` file written by `terraform init`. Records the exact provider version selected and a hash of the binary. Committing it ensures everyone on the team uses identical provider versions.

- **Resource address**: The `<type>.<local_name>` identifier that uniquely names a resource within a Terraform module. Example: `aws_subnet.public`. Used in plan output, state, and `depends_on` lists.

- **Implicit dependency**: A dependency Terraform infers automatically because one resource's argument contains a reference to another resource's attribute. No explicit `depends_on` needed; the reference itself establishes ordering in the dependency graph.

- **depends_on**: A meta-argument available on `resource` blocks (and some others) that explicitly declares a dependency when no attribute reference communicates it. Takes a list of resource addresses. Use sparingly.

---

## Going deeper

**Read:**
- The official HCL language specification covers the full syntax, including heredoc strings, `for` expressions, splat operators, and the `dynamic` block. You don't need all of it now, but scanning the block and expression sections will solidify what you learned here.
- Your chosen provider's documentation on the Terraform Registry (registry.terraform.io) lists every resource type, its required and optional arguments, and its computed attributes. Pick one resource type you'll use soon and read its full docs page.

**Practice:**
- Chain three resources by reference: create a VPC, then a subnet that references the VPC's `id`, then a route table association that references both the subnet's `id` and an internet gateway's `id`. Run `terraform plan` and read the ordering Terraform infers.
- Intentionally break the reference by referencing an argument name that doesn't exist on a resource. Read the error message. Get comfortable with how Terraform reports attribute reference errors.
- Look at the `.terraform.lock.hcl` file after running init. Understand what each field records and why it matters for team reproducibility.

**Bridge to Rung 3 — The Plan/Apply/Destroy Lifecycle:**
You now have a configuration with a real implicit dependency graph. Rung 3 is about what Terraform *does* with that graph: the refresh step that reconciles config with reality, the diff that becomes the plan, and the three kinds of changes Terraform might perform (create, update in place, replace). The graph you built here is the exact thing Terraform walks when executing a plan and apply. Understanding the lifecycle means understanding what happens to that graph from run to run as your infrastructure and your config evolve.
