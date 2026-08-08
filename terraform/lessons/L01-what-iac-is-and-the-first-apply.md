# Lesson 1 — What IaC Is and the First Apply

> **The console is a whiteboard, not a blueprint**: every resource you click into existence is a fact only you know, and when you leave the room the instructions leave with you.

**Tier:** Beginner  ·  **Lesson handle:** A minimal one-resource configuration taken through `init`/`plan`/`apply`/`destroy`, plus a paragraph explaining why it is reproducible where clicking is not.

---

## Intuition

Imagine you are assembling a complicated piece of flat-pack furniture. The first time, you figure it out as you go — you hold a panel up, eyeball the angle, drive a few screws, realize you put side B on backwards, back them out, try again. An hour later the bookshelf stands. It looks fine. You are proud.

Now imagine a colleague walks up and says, "We need six more of these by Thursday." You stare at the pile of identical boxes and realize you have no idea what you actually did. You remember the general shape of the process, but not the order, not which screws went where first, not the shortcut you found on step seven. You will spend just as long on the second shelf as you did on the first, and the third will not be quite the same as either. If anything breaks six months from now, you will not be able to look up what was done — because nothing was written down.

This is what it feels like to manage cloud infrastructure by clicking through a web console. The console is enormously convenient. It is also a whiteboard: great for trying things, terrible for remembering them. Every security group rule, every database subnet group, every load balancer listener you configure in a UI produces a real resource in the cloud and zero documentation about how it got there. The person who clicked it carries the knowledge in their head. When they go on holiday, or leave the company, or just forget, the knowledge is gone. Reproducing the environment for a new region, a new customer, or a disaster recovery test becomes an archaeological dig.

Infrastructure as Code is the decision to stop building furniture by feel and start writing instructions first. You describe the bookshelf — every hole, every dowel, every cam lock — in a text file. The text file is the recipe. The actual shelf is an output of following it. Anyone with the file can build the same shelf. You can store the file in a shared drawer (a version-control system). You can review proposed changes to the file before they become real shelves. If a shelf collapses, you look at the file, find the mistake, fix it, and rebuild — exactly, reproducibly, provably.

Terraform is one of the most widely used tools for writing those instructions for cloud infrastructure. Its configuration language is designed to be readable, its workflow is deliberately short (four commands is enough for a full lifecycle), and it works across dozens of cloud providers through a plugin system. By the end of this lesson you will have used all four commands on a real resource and you will understand, at a mechanical level, why the result is reproducible in a way your console clicks never were.

---

## What's actually happening

### Declarative vs. imperative

When programmers talk about "imperative" code they mean code that describes *how* to do something, step by step. A bash script that provisions a server might read: create the VPC, then create the subnet, then create the internet gateway, then attach the gateway to the VPC, then create the route table... and so on for forty steps. Each line is an instruction. If you run the script twice, the second run might fail because some things already exist, or it might create duplicates, or it might partially succeed and leave you in an undefined state. Imperative automation describes a *procedure*.

Declarative code describes the *desired end state*. Instead of saying "do these steps," you say "I want the world to look like this." Terraform's configuration language works this way. You write a block that says, in effect, "there should be an S3 bucket called `my-project-assets` with versioning enabled." You do not tell Terraform how to create an S3 bucket. You do not specify the API call sequence. You just declare that the bucket should exist with those properties.

Terraform's job — and this is the key insight — is to figure out the gap between what you declared and what actually exists, then close that gap with the minimum set of API calls required. If the bucket does not exist, it will create it. If it exists but versioning is disabled, it will update that setting. If the bucket matches your declaration exactly, it does nothing. This is enormously powerful, because it means you can run Terraform as many times as you like and it will only ever do what is actually needed. Running it against an already-correct environment is a safe no-op.

The declarative model also means you can reason about your infrastructure by reading the config. You do not need to trace through a script and mentally simulate what state it might produce. The config *is* the intended state.

### The source-of-truth shift

When you manage infrastructure by clicking, the source of truth for what exists is the cloud provider's database — and your memory. The cloud knows what it created; you know (roughly) why and how.

When you manage infrastructure with Terraform, the intended source of truth shifts to your configuration files, which live in Git. This shift has large practical consequences:

**Reviewability.** A proposed change to infrastructure is a pull request. Your teammates can read it, comment on it, ask questions, catch mistakes — before anything in the real world changes. A pull request that says "add an inbound rule opening port 22 to 0.0.0.0/0" is a very visible thing. The same change made through the console is invisible unless someone is watching CloudTrail.

**History.** Git's commit log becomes a changelog for your infrastructure. You can look at any point in time and know exactly what the configuration was. You can answer questions like "when did we add that security group rule?" or "who approved opening that port?" by reading the commit history.

**Consistency across environments.** The same Terraform config, with a few variables swapped, can produce identical infrastructure in dev, staging, and production. The environments are not similar — they are *derived from the same recipe*, which means behavioral differences between them are explicit, not accidental.

This is why the phrase "configuration in Git, reviewed in PRs" appears so often in mature engineering teams. It is not bureaucracy. It is the only reliable way to know what you have.

### The four-command loop

Terraform's core workflow fits in four commands. You will use these in every project, at every level of Terraform mastery. Understanding what each one actually does — not just what button to press — will save you from most beginner mistakes.

```mermaid
sequenceDiagram
    participant You
    participant Terraform
    participant State as State File
    participant Cloud as Cloud Provider

    You->>Terraform: terraform init
    Terraform->>Terraform: download provider plugins
    You->>Terraform: terraform plan
    Terraform->>State: read last-known state
    Terraform->>Cloud: query current resources
    Cloud-->>Terraform: live attributes
    Terraform-->>You: proposed diff (create/change/destroy)
    You->>Terraform: terraform apply (type yes)
    Terraform->>Cloud: create/update resources
    Cloud-->>Terraform: real-world IDs
    Terraform->>State: record new state
    You->>Terraform: terraform destroy (type yes)
    Terraform->>Cloud: delete tracked resources
    Terraform->>State: clear state entries
```
*The four-command loop as a conversation between you, Terraform, the state file, and the cloud provider.*

**`terraform init`**

Before Terraform can do anything, it needs to set up the working directory. `init` is the command that does this. It reads your configuration files, figures out which providers you are using, downloads the provider plugins from the Terraform registry, and writes them into a hidden `.terraform` directory in your working directory. It also writes a lock file (`.terraform.lock.hcl`) that records the exact version of each provider that was downloaded.

Think of `init` as the step that installs your dependencies — roughly analogous to `npm install` or `pip install`. You must run it before any other command, and you must run it again whenever you add a new provider or change a provider version. The working directory is not portable across machines without running `init` first; the `.terraform` directory contains compiled binaries and is not committed to Git.

A successful `init` will print something along the lines of "Terraform has been successfully initialized" and tell you which providers it downloaded. If it fails, it usually means a network issue, a version constraint conflict, or a typo in the provider source address.

**`terraform plan`**

Plan is Terraform's "show your work" command. It compares what your configuration declares against what currently exists in the real world (using the state file, which you will learn about in depth at Rung 5 — for now, think of it as Terraform's memory of what it created last time). The result is a structured diff: a list of every resource that would be added, changed, or destroyed if you ran `apply`.

The plan output uses a consistent notation. A `+` prefix means the resource will be created. A `-` prefix means it will be destroyed. A `~` means it will be updated in place. A `-/+` means it must be destroyed and re-created (a replacement), which is more disruptive than an in-place update.

At the bottom of every plan, Terraform prints a summary line. It looks something like this:

```
Plan: 3 to add, 1 to change, 0 to destroy.
```

This summary is the first thing you should read. It tells you, at a glance, the scale and direction of the change. A plan that says "47 to destroy" when you expected "1 to add" is a signal to stop and read the full diff carefully before proceeding.

The plan does not change anything. It is a preview — a hypothesis about what `apply` will do. Get in the habit of reading it, not skimming it.

**`terraform apply`**

Apply executes the changes described by the most recent plan. By default, when you run `terraform apply` without a saved plan file, Terraform will run a new plan, show it to you, and then pause and ask you to type `yes` to confirm before doing anything. The confirmation prompt is not an annoyance — it is a last checkpoint before real resources are created, modified, or deleted in the real world.

After you confirm, Terraform calls cloud provider APIs in the correct order (it works out the dependency graph from your config), waits for each resource to be in a stable state, and records what it created in the state file. Progress is printed line by line. At the end, you will see a summary of what was applied, and any outputs you declared will be printed.

Apply can fail partway through if an API call errors out. When it does, Terraform will record what it managed to create before the failure. Running apply again after fixing the problem is safe — Terraform will not try to re-create things that already exist and are already in state.

**`terraform destroy`**

Destroy is the inverse of apply. It plans and then executes the deletion of everything currently tracked in the state file. Like `apply`, it shows you a plan and prompts for confirmation before doing anything.

Destroy is extremely useful for development and learning — you can spin up a real environment, explore it, then tear it down completely and pay for only the time it was running. It is also powerful enough to be dangerous: pointing `destroy` at a production state file is a straightforward way to have a very bad day. You will learn to guard against this with lifecycle rules, state file access controls, and organizational conventions. For now, the important rule is: never run `destroy` without reading the plan summary, and never run it in a shared environment unless you know exactly what is in state.

### Reading the plan summary

The plan summary deserves more attention than it usually gets from beginners. Let's unpack what you are looking at.

When Terraform has calculated a plan, the last few lines of output will show you each resource it intends to act on, with the `+`/`~`/`-`/`-/+` prefixes, followed by the counts line. For a first apply of a simple config, you might see:

```
Terraform will perform the following actions:

  # aws_s3_bucket.example will be created
  + resource "aws_s3_bucket" "example" {
      + bucket = "my-learning-bucket-abc123"
      + id     = (known after apply)
      ...
    }

Plan: 1 to add, 0 to change, 0 to destroy.
```

A few things to notice. The `# aws_s3_bucket.example` line is the *resource address* — a human-readable path to this resource in Terraform's model of the world. The `+` on `id = (known after apply)` means this attribute will not be known until the resource actually exists — the cloud assigns it. This is normal.

The counts line is your go/no-go signal. Before you type `yes`, ask yourself: do these numbers match my expectation? If you intended to create one resource and the plan says 5 to destroy, something is wrong. Read the full diff, not just the summary.

### Where results are recorded

After a successful apply, Terraform writes a file called `terraform.tfstate` in your working directory. This file is Terraform's memory. It maps every resource address in your config to the real-world ID that the provider assigned. It also caches the last-known values of every attribute.

This file is crucial. Without it, Terraform has no idea what it created, and future plans will be wrong. You will learn exactly how this works — and how to manage it safely in team environments — at Rung 5 (State: The Source of Truth) and Rung 6 (Remote State and Locking). For now, two things to know: the state file often contains sensitive values (like passwords or keys), so it should never be committed to Git, and it should not be manually edited.

---

## The workflow (copy this)

Follow these six steps every time you work through a new Terraform configuration from scratch.

**Step 1 — Write a minimal configuration.**

Create a new directory. Inside it, create a file called `main.tf`. Write the smallest configuration that does something real: one provider block and one resource block. Use the provider's free-tier or zero-cost resources while learning (a random string generator, a local file, a cloud storage bucket with a unique name). Keep it to under twenty lines.

**Step 2 — Run `terraform init`.**

```
terraform init
```

Read the output. Confirm that the correct provider was downloaded and initialized. If you see any errors, read them carefully — they are usually descriptive. Common causes: no internet access, wrong provider source path, version constraint impossible to satisfy.

**Step 3 — Run `terraform plan` and read the summary aloud.**

```
terraform plan
```

Do not skip straight to the counts line. Read the full diff for each resource. For a one-resource config this takes ten seconds. Build the habit now so that when you have a thirty-resource config it is automatic.

Read the summary line aloud (even if you are alone): "Plan: one to add, zero to change, zero to destroy." Saying it aloud forces your brain to process it rather than skim past it.

**Step 4 — Run `terraform apply` and confirm.**

```
terraform apply
```

Terraform will run the plan again and show it to you. Review it once more. Type `yes` when you are confident. Watch the output as resources are created. Note the timing — cloud resources often take five to thirty seconds to provision.

When apply completes, read the summary. If any outputs are defined, they will be printed here.

**Step 5 — Verify in the platform.**

Open the cloud provider console (or run a CLI command) and confirm that the resource actually exists with the properties you declared. This step is not strictly necessary — Terraform will tell you if something went wrong — but doing it once makes the loop concrete in your mind. You declared a thing in a text file, you ran a command, and now there is a real object in the cloud. That connection is worth making tangible.

**Step 6 — Run `terraform destroy`.**

```
terraform destroy
```

Read the plan. Type `yes`. Confirm in the console that the resource is gone.

You have just completed one full IaC lifecycle. You can repeat it. Anyone with your `main.tf` can repeat it. That is the point.

---

## Produce the artifact

Below is a minimal Terraform configuration skeleton and a checklist of what to look for at each command. Fill in the `<placeholders>` for your chosen provider and resource type.

### Minimal configuration skeleton

```hcl
# main.tf

terraform {
  required_providers {
    <provider_name> = {
      source  = "<registry_namespace>/<provider_name>"
      version = "~> <major.minor>"
    }
  }
  required_version = ">= 1.0"
}

provider "<provider_name>" {
  # Authentication and region settings go here.
  # For AWS: region = "us-east-1"
  # Credentials are usually set via environment variables, not hardcoded here.
}

resource "<provider_resource_type>" "<local_name>" {
  # The minimum required arguments for this resource type.
  # Consult the provider documentation for what is mandatory.
  <argument_key> = "<argument_value>"
}
```

For a concrete example using the `hashicorp/random` provider (which requires no credentials and creates no real cloud resources — useful for your very first run):

```hcl
# main.tf — uses the "random" provider, no credentials needed

terraform {
  required_providers {
    random = {
      source  = "hashicorp/random"
      version = "~> 3.5"
    }
  }
  required_version = ">= 1.0"
}

provider "random" {}

resource "random_pet" "example" {
  length    = 2
  separator = "-"
}

output "pet_name" {
  value = random_pet.example.id
}
```

This configuration creates one `random_pet` resource — a randomly generated two-word name like `happy-lemur`. It is a completely harmless first config that exercises the full loop without touching any paid cloud service.

### Four-command checklist

```
[ ] terraform init
      Look for: "Terraform has been successfully initialized"
      Look for: provider name and version in the "Installing..." lines
      Red flag: any ERROR line; version constraint conflict message

[ ] terraform plan
      Look for: counts line matching your expectation (e.g., "1 to add, 0 to change, 0 to destroy")
      Look for: each resource listed with + prefix and its key arguments
      Look for: "(known after apply)" on ID and computed attributes — this is normal
      Red flag: unexpected destroy count; resource type you did not declare

[ ] terraform apply
      Look for: plan shown again before prompt
      Action: type "yes" (not "y", not enter — the full word "yes")
      Look for: "Apply complete! Resources: N added, N changed, N destroyed."
      Look for: output values printed at the end
      Red flag: any error during creation; partial apply message

[ ] terraform destroy
      Look for: every resource you created listed with - prefix
      Look for: counts line showing all of them in the "to destroy" column
      Action: type "yes"
      Look for: "Destroy complete! Resources: N destroyed."
      Red flag: destroy count smaller than create count (something may have been created outside Terraform)
```

### Reproducibility paragraph (write this in your own words)

After completing the loop, write a short paragraph explaining why this is reproducible:

> "Because the configuration lives in a text file checked into version control, anyone with access to the repository can clone it, run `terraform init` and `terraform apply`, and produce the same infrastructure. The commands are deterministic: the same config against an empty state will always attempt the same creates. The plan output makes proposed changes visible before they happen. No knowledge lives in anyone's head or in undocumented console clicks. If the resource is deleted or corrupted, destroy and re-apply restores it exactly. That is the guarantee clicking cannot provide."

---

## Pitfalls

**Pitfall 1: Applying without reading the plan**

The tell: you type `terraform apply`, see the prompt, type `yes` immediately out of habit, then realize afterward that something unexpected was destroyed or re-created.

Fix: make it a rule — before you type `yes`, find the counts line and verify it matches your expectation. For anything more than a toy config, treat the plan as a document to review, not a formality to dismiss. The confirmation prompt exists because the authors knew humans would do exactly this.

**Pitfall 2: Assuming the latest provider version is pinned**

The tell: your configuration has no `version` constraint in `required_providers`. A colleague runs `terraform init` a month later, gets a newer provider version, and hits a behavior difference or breaking change. Inconsistent results with no obvious explanation.

Fix: always specify a version constraint. The `~> major.minor` form (called a "pessimistic constraint operator") allows patch-level updates but not minor-version bumps, which is a reasonable default for most providers. The `.terraform.lock.hcl` file will lock the exact version once `init` runs, but you should still set the constraint explicitly so new environments are bounded.

**Pitfall 3: Running `destroy` in a shared or production environment**

The tell: you run `terraform destroy` in a directory that turns out to be pointed at a production state file or a shared dev environment. The plan shows far more resources than you expected. You type `yes` anyway.

Fix: before running `destroy`, check which workspace you are in and which state backend you are pointed at. If you are learning, do it in a dedicated personal directory with a local state file. In real projects, production environments should have access controls that prevent `destroy` being run casually — but those controls are not a substitute for vigilance.

**Pitfall 4: Treating the console and the config as interchangeable**

The tell: you apply a Terraform config, then make a quick "temporary" change in the cloud console — adjust a timeout, add a tag, open a port. Next time Terraform runs a plan, it shows a change back to the configured value. You are surprised. Or worse, you accept the plan and undo your manual change without realizing it.

Fix: accept the contract: once a resource is managed by Terraform, Terraform owns it. Console changes are not permanent — they are drift, and Terraform will detect and (by default) revert them on the next apply. Make changes through the config, plan, and apply — not through the console. This discipline is what makes IaC actually work as a source of truth.

**Pitfall 5: Forgetting `init` after adding a provider**

The tell: you add a new `required_providers` block or a new resource type from a different provider, run `terraform plan`, and get an error like "provider not installed" or "could not find plugin". You are confused because Terraform was working five minutes ago.

Fix: run `terraform init` again. Init is not a one-time setup step; it is a step you run whenever the dependency set changes. Adding a provider, changing a provider version constraint, or pulling down a module from a registry all require re-running `init`. It is safe to run it multiple times — it is idempotent.

**Pitfall 6: Treating `apply` as imperative scripting**

The tell: you use Terraform to run a sequence of operations in a specific order using things like `null_resource` with provisioners, writing Terraform configs that are really disguised shell scripts. Plans become hard to read. Ordering becomes fragile. You find yourself fighting Terraform's dependency resolution.

Fix: step back and ask whether what you are trying to do is really about *desired state* or about *procedure*. Terraform is excellent at the former and awkward at the latter. For procedural tasks (run this script once when a server is created, execute this migration) there are better tools and patterns. At this rung, the simpler heuristic is: if your config looks like a series of commands rather than a description of what should exist, pause and reconsider.

---

## Terms used

**Infrastructure as Code (IaC):** The practice of defining and managing infrastructure — servers, networks, databases, and everything else in a cloud environment — using machine-readable configuration files stored in version control, rather than through manual console clicks or ad-hoc scripts.

**Declarative:** A style of configuration where you describe the *desired end state* and a tool figures out how to achieve it. The opposite of imperative. Terraform is declarative: you say "this bucket should exist with versioning enabled" and Terraform determines what API calls are needed.

**Imperative:** A style of programming or scripting where you specify the exact steps to take, in order. Shell scripts and most general-purpose programming languages are imperative. Imperative infrastructure automation is fragile because it describes a procedure, not a state.

**Provider:** A plugin that gives Terraform the ability to manage a specific set of infrastructure. Providers are written by cloud vendors, SaaS companies, or the community. The AWS provider lets you manage EC2 instances, S3 buckets, and so on; the `random` provider generates random values locally. Each provider must be declared in `required_providers` and downloaded via `terraform init`.

**Resource:** A single piece of infrastructure managed by Terraform. Declared with a `resource` block in HCL. Examples: an S3 bucket, a DNS record, a database instance, a random string. Every resource has a type (like `aws_s3_bucket`) and a local name (like `example`), together forming its resource address (`aws_s3_bucket.example`).

**Plan:** The output of `terraform plan`. A structured diff showing every resource that would be created, updated, or destroyed if `apply` were run. Does not change anything in the real world. The plan summary (the counts line) is the key signal for whether the proposed changes are what you intended.

**Apply:** The command (`terraform apply`) that executes the changes described in the plan. Prompts for confirmation before doing anything. Records the results in the state file. Can fail partway through; re-running is safe.

**Destroy:** The command (`terraform destroy`) that plans and executes the deletion of all resources tracked in the current state. Prompts for confirmation. Useful for teardown and learning, dangerous in shared environments.

**Init:** The command (`terraform init`) that prepares a working directory: downloads provider plugins, initializes the backend, and writes the lock file. Must be run before any other command, and re-run whenever providers change.

**Source of truth:** The authoritative record of what infrastructure exists and how it is configured. In a console-driven world, the source of truth is split between the cloud provider's database and people's memories. In an IaC world, the goal is to make the configuration files in Git the source of truth — supplemented by Terraform's state file for the mapping between declared resources and real-world IDs.

**Reproducibility:** The property of a process that allows it to be repeated by any person with access to the same inputs and produce the same result. A Terraform configuration is reproducible because the recipe (the config file) is fully explicit, versioned, and separate from any one person's knowledge.

---

## Going deeper

**Read:** The introduction section of the documentation for your chosen provider — for example, the AWS provider's "Getting Started" guide. Pay attention to how authentication is handled (environment variables are the norm; hardcoded credentials in config files are never correct). Also read the Terraform documentation page on the `terraform` settings block and `required_providers`.

**Practice:** Pick a genuinely free-tier cloud resource — an AWS S3 bucket with no content, a GCP Cloud Storage bucket, an Azure Resource Group, or simply continue with `random_pet`. Run the full six-step workflow. Then run it a second time from scratch: delete the directory, re-create `main.tf` from memory (or from your checklist), and confirm you can reproduce the same result. The muscle memory of the four commands is worth more than any amount of reading.

**Experiment:** After your first apply, make a small change to the config — change a tag value, or change `length` in the `random_pet` example — and run `plan` again. Observe how the plan shows the diff. Notice whether Terraform intends to update in place or to destroy and re-create. This preview of Rung 3's plan lifecycle will start to feel natural after a few repetitions.

**Bridge to Rung 2 — Providers, Resources, and HCL:** Now that you have run the four-command loop, the natural next question is: how does HCL actually work? What are blocks, arguments, and attributes? How do you pin a provider version precisely, and what does the lock file contain? How do you reference one resource's output (like its ID) as an input to another resource, and how does that reference create an implicit ordering in Terraform's execution graph? Rung 2 answers all of these questions, giving you the vocabulary to read and write any Terraform configuration confidently.
