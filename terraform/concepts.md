---
title: "Terraform — Infrastructure as Code: The CONCEPTS Ladder"
tags: [terraform, infrastructure-as-code, iac, devops, study-guide, concepts]
---

# Terraform — Infrastructure as Code: The CONCEPTS Ladder

Terraform lets you describe infrastructure — servers, networks, databases, DNS records, permissions, SaaS configuration — as text files you commit to version control, then create and change that infrastructure by running a tool against those files. The promise is simple and large: infrastructure without IaC is archaeology, a pile of hand-clicked resources nobody can fully explain or reproduce; infrastructure with IaC is a reviewable, repeatable, version-controlled artifact. This ladder climbs from your first apply to running Terraform safely for an entire organization, in ten rungs. Each rung depends on the ones before it — the later rungs about state, drift, and discipline only make sense once the earlier mechanics are solid, so work through them in order. The principles here transfer to Pulumi, CloudFormation, and other IaC systems, but the concrete mechanics are Terraform's.

---

## Rung 1 — [Beginner] What IaC Is and the First Apply

**Cluster:** What Infrastructure as Code means and why it beats the console (source of truth, version control, repeatability); declarative vs. imperative (you describe the desired *what*, not the *steps*); the core loop `terraform init` → `plan` → `apply` → `destroy`; reading the plan summary; where the result gets recorded.

Clicking resources into existence in a cloud console is fast and feels productive, but it leaves no record of intent: six months later nobody can say why a setting is what it is, or recreate the environment in a new region without rediscovering every click. Infrastructure as Code replaces that with configuration files that *are* the source of truth — committed to Git, reviewed in pull requests, and reproducible on demand. Terraform's model is declarative: you write what you want to exist (a virtual machine of this size, in this network, with these tags), and Terraform figures out the API calls to make it so, rather than you scripting each step imperatively.

The everyday loop is four commands. `terraform init` prepares a working directory (downloading the plugins it needs). `terraform plan` shows you what *would* change, as counts of resources to add, change, and destroy, plus a line-by-line diff. `terraform apply` makes those changes after you confirm. `terraform destroy` tears down everything the configuration manages. The outcome of an apply is recorded in state (Rung 5), which is how the next plan knows what already exists.

**Handle:** Write a minimal configuration that creates one real resource, run init/plan/apply, read and explain the plan summary out loud, then destroy it — and write one paragraph on why this is reproducible in a way that console-clicking is not.

---

## Rung 2 — [Beginner] Providers, Resources, and HCL

**Cluster:** Reading and writing HCL (blocks, arguments, strings/numbers/lists/maps); the `resource "type" "name"` form; what a *provider* is (a plugin wrapping a platform's API) and declaring + version-pinning providers; `terraform init` downloading providers; referencing one resource's attribute from another (`type.name.attribute`) and how that creates an implicit dependency; arguments you set vs. attributes Terraform computes.

HCL — HashiCorp Configuration Language — is the syntax you write Terraform in. Its unit is the *block*: `resource "aws_instance" "web" { ... }` declares a resource of a given type with a local name, and inside the braces you set arguments. Values can be strings, numbers, booleans, lists, and maps, and you'll compose them constantly. A *provider* is the plugin that teaches Terraform how to talk to a particular platform's API — AWS, Azure, GCP, Cloudflare, GitHub, and hundreds more, including non-cloud systems. You declare which providers and which versions you require, and `terraform init` downloads them into the working directory.

The move that makes configurations into graphs rather than flat lists is *referencing*: when you write `subnet_id = aws_subnet.main.id`, you're reading a computed attribute of one resource into the argument of another. Terraform notices this reference and infers that the subnet must be created before the instance — an implicit dependency. Distinguishing the two kinds of fields matters: *arguments* are inputs you supply; *attributes* are values Terraform learns only after creating the resource (like an auto-assigned ID), and you can only reference those after the fact.

```hcl
resource "aws_vpc" "main" {
  cidr_block = "10.0.0.0/16"          # argument you supply
}

resource "aws_subnet" "public" {
  vpc_id     = aws_vpc.main.id        # computed attribute, referenced
  cidr_block = "10.0.1.0/24"
}
```

**Handle:** Declare and version-pin a provider, create two resources where the second references a computed attribute of the first, and explain how that reference (not a manual ordering) determines creation order.

---

## Rung 3 — [Novice] The Plan/Apply/Destroy Lifecycle

**Cluster:** `plan` as a safety contract you actually read; the refresh-diff-act loop (read real state, compare to config + recorded state, produce a plan); create vs. in-place update vs. replacement (destroy-and-recreate, the `-/+` symbol) vs. destroy; what forces a replacement; saving a plan to a file and applying exactly that plan; the danger of `destroy` in shared environments; `-target` as a deliberate escape hatch, not a habit.

The single most important habit in Terraform is reading the plan. `terraform plan` performs a refresh (querying the real platform for the current state of everything it manages), diffs that against your configuration and the recorded state, and prints exactly what it intends to do. Learn to read the symbols: `+` create, `-` destroy, `~` update in place, and `-/+` (or `+/-` with `create_before_destroy`) *replace* — destroy the existing resource and create a new one. Replacement is the dangerous case, because some argument changes cannot be done in place (a name that's immutable, a property that requires recreating the resource), and a replace can mean downtime or data loss.

Treat the plan as a contract. The professional pattern is `terraform plan -out=tfplan` to save the plan, review it (or have CI review it), then `terraform apply tfplan` to apply *exactly* what you reviewed — eliminating the race where reality changes between plan and apply. `terraform destroy` is the inverse of apply and removes everything in scope; in a shared environment that's a loaded gun, so understand its blast radius before running it. `-target` lets you act on a subset of resources, but it's an escape hatch for surgical fixes, not a normal workflow — overusing it produces partial, inconsistent applies.

**Handle:** Produce a plan that shows a create, an in-place update, and a replacement, explain what forces the replacement, save the plan to a file, and apply that saved plan so what ran is exactly what you reviewed.

---

## Rung 4 — [Novice] Variables, Outputs, and Locals

**Cluster:** Input variables with `type`, `default`, `description`, and `validation`; `locals` for derived/intermediate values; outputs to expose results to humans and other configurations; variable source precedence (defaults < `.tfvars` < `-var` / env vars); variable vs. local vs. output; `sensitive` (hides from output, does *not* encrypt state).

Hardcoding values into a configuration makes it un-reusable and entangles environments. Input *variables* are the parameters: declare them with a `type` (string, number, list, map, object), a `default` where appropriate, a `description` so the next person knows what it's for, and `validation` blocks to reject bad input early (an instance count that must be positive, a region that must be in an allowed set). *Locals* are derived values computed once and reused — a naming convention assembled from a prefix and environment, say — so you don't repeat an expression across the file. *Outputs* expose results: a created load balancer's DNS name printed for a human, or a VPC ID handed to another configuration.

Two things trip people up. First, *precedence*: a variable's value can come from several sources, and they layer — the default is the floor, `.tfvars` files and environment variables and `-var` flags override it in a defined order — so when a value isn't what you expected, knowing the precedence tells you where it came from. Second, `sensitive`: marking a variable or output sensitive stops Terraform from printing it in CLI output and logs, which is good hygiene, but it does *not* encrypt the value in the state file — sensitive data still lands in state in plaintext, which is why state itself must be protected (Rungs 5–6).

**Handle:** Parameterize a configuration with typed, validated input variables, compute a naming convention in `locals`, expose a result as an output, and demonstrate variable precedence by overriding a default from a `.tfvars` file and again from the command line.

---

## Rung 5 — [Intermediate] State: The Source of Truth

**Cluster:** What the state file is (a map from config resource addresses to real-world IDs plus cached attributes); why state — not the cloud, not the code alone — is how Terraform knows what it manages; why state is sensitive (plaintext secrets) and why hand-editing is dangerous; `terraform state list` / `show` / `mv` / `rm`; resource addresses; what happens when state is lost or diverges.

Terraform's least-visible but most-important concept is *state*. When Terraform creates a resource, it records a mapping: this configuration address (`aws_instance.web`) corresponds to that real-world resource ID, with these last-known attribute values. The state file is that ledger. It's why Terraform doesn't recreate your whole infrastructure on every apply — it consults state to know what already exists and what it owns. This also means state is authoritative in a specific sense: a resource Terraform doesn't have in state is a resource it doesn't think it manages, even if your code mentions it; and a resource in state that's gone from the cloud will show up as something to recreate.

A ledger entry, simplified, maps an address to a real ID and its cached attributes:

```json
{ "type": "aws_s3_bucket", "name": "uploads",
  "instances": [{ "attributes": { "id": "my-bucket-abc123" } }] }
```

Because state caches attributes, it routinely contains secrets — database passwords, generated keys — in plaintext, which is the first reason to treat it as sensitive and never commit it to a public repo. Hand-editing the JSON is a foot-gun; instead, use the safe surgical tools. `terraform state list` enumerates what's managed; `state show` inspects one resource; `state mv` renames or moves a resource within or between states *without destroying it* (essential when you refactor code and an address changes); `state rm` tells Terraform to *forget* a resource — remove it from state without deleting the real thing (the setup for re-importing it elsewhere). Knowing exactly when each applies is what separates confident refactoring from accidental destruction.

**Handle:** Refactor a configuration so a resource's address changes, use `terraform state mv` to move it in state so the next plan is a clean no-op (not a destroy-and-recreate), and explain what would have happened without the move.

---

## Rung 6 — [Intermediate] Remote State and Locking

**Cluster:** Why local state fails a team (no sharing, no locking, easy to lose); configuring a remote backend (object storage + lock, a managed Terraform service, or equivalent); state *locking* (concurrent applies must not collide; the backend holds a lock for the operation); stuck locks and safe `force-unlock`; encrypting and access-controlling remote state because it holds secrets.

A state file on one engineer's laptop is fine for a solo experiment and disastrous for a team. Nobody else can see it, two people can't safely apply, and one lost laptop loses the map of your infrastructure. The fix is a *remote backend*: state lives in shared, durable, access-controlled storage — object storage (with a separate lock mechanism), a managed Terraform service, or an equivalent — so the whole team reads and writes the same authoritative state. Configuring the backend is a one-time setup that changes nothing about how you write resources; it changes *where the ledger lives*.

The non-negotiable companion to shared state is *locking*. If two applies run against the same state at once, they can corrupt it or make conflicting changes. So the backend takes a lock for the duration of a state-mutating operation, and a second operation waits or fails fast rather than racing. You should know the failure mode: a crashed or interrupted run can leave a *stuck lock*, blocking everyone, and `terraform force-unlock` releases it — but only after you've confirmed no operation is actually still running, because force-unlocking a live operation reintroduces exactly the corruption locking prevents. And because remote state still contains plaintext secrets, it must be encrypted at rest and tightly access-controlled.

**Handle:** Migrate a configuration from local to a remote backend with locking, prove that a concurrent operation is blocked by the lock, and write down the exact, safe procedure for diagnosing and clearing a stuck lock.

---

## Rung 7 — [Advanced] Modules: Reusable Infrastructure

**Cluster:** A module as a directory of config with defined inputs (variables) and outputs; root module vs. child modules; designing a small, intentional module interface that hides implementation; versioning modules from a registry or Git ref and why unpinned sources are a supply-chain/reproducibility risk; `count` vs. `for_each` for instantiating resources and modules; why `for_each` (keyed by a stable map) is usually safer than `count` (positional) when collections change.

A *module* is nothing exotic: it's a directory of Terraform configuration with declared input variables and outputs. Every configuration is already a module — the *root module* is the one you run Terraform in — and it can call *child modules* to compose larger systems from reusable pieces. The craft of modules is interface design: a good module exposes a small, deliberate set of inputs and outputs and hides its internals, the same way a good function signature hides its body. That lets you build a "standard network" or "standard service" once and reuse it across teams without everyone relearning the details.

Reuse only works if it's reproducible, which means *versioning*: pull modules from a registry or a pinned Git ref (a tag or commit), so a consumer locks to a known-good version and an upstream change can't silently alter their infrastructure on the next apply — an unpinned module source is both a reproducibility hazard and a supply-chain risk. For creating many similar resources or module instances, you have two meta-arguments: `count` makes a positional list, and `for_each` makes a keyed map. Prefer `for_each` when the set can change, because items are tracked by stable key rather than index — removing the middle item of a `count` list renumbers everything after it, causing Terraform to destroy and recreate unrelated resources, while a `for_each` keyed by name only touches the item you removed.

**Handle:** Build a small module with a clean input/output interface, consume it from a root module pinned to a specific version, instantiate it multiple times with `for_each`, then remove a middle instance and show that only that instance is affected (contrast with what `count` would have done).

---

## Rung 8 — [Advanced] Workspaces, Environments, and Composition

**Cluster:** Standing up dev/staging/prod without copy-paste *and* without entangling environments; CLI workspaces (one config, multiple state instances) vs. directory-per-environment (separate state, separate backends, explicit per-env variables) and the real tradeoffs; why many teams isolate prod with separate state; composing layers by passing one configuration's outputs into another (`terraform_remote_state` or explicit inputs); keeping each layer's blast radius small; avoiding one monolithic state.

Real systems have environments — dev, staging, prod — and the naive approaches both fail. Copy-pasting the whole configuration per environment guarantees they drift apart. Cramming all environments into one state guarantees that a single apply can damage production while you meant to touch dev. Terraform gives you two main patterns. *CLI workspaces* keep one configuration and switch between multiple named state instances (`terraform workspace select prod`), which is lightweight but keeps everything in one backend and one codebase — easy to fat-finger the wrong workspace. The *directory-per-environment* pattern gives each environment its own directory, its own backend, and its own variables: more files, but hard isolation, which is why many teams use it specifically to wall off production.

The larger skill is *composition*. Rather than one giant configuration with one giant state (which locks the whole company on every change and makes blast radius unbounded), you split infrastructure into layers — networking, data, application — each with its own state, and wire them together by passing outputs from one into the next, either via explicit input variables or by reading another configuration's outputs with `terraform_remote_state`. Each layer can be planned, reviewed, and applied independently, so a routine application change doesn't risk the network layer, and a failed apply in one layer doesn't lock the others.

**Handle:** Lay out an application split into at least two layers with separate state, pass an output of the lower layer into the upper layer, and write a short note arguing for either CLI workspaces or directory-per-environment for your prod isolation — with the specific tradeoff that drove the choice.

---

## Rung 9 — [Expert] Drift, Import, and Reconciling Reality

**Cluster:** *Drift* (out-of-band change: a console hotfix, another tool, a provider-side default) and how `plan` surfaces it as an unexpected diff; deciding to codify vs. revert drift; bringing pre-existing click-created resources under management with `import` / import blocks and reconstructing matching config; `lifecycle` blocks (`prevent_destroy`, `ignore_changes`, `create_before_destroy`); the failure mode where `ignore_changes` silently hides real drift.

The hardest day-to-day reality is that the cloud changes without Terraform's knowledge. Someone makes a console hotfix at 2 a.m., another tool edits a resource, or a provider applies a new default — now the real world disagrees with state, which is *drift*. Terraform detects it during the refresh phase of `plan`: you'll see a diff you didn't author. The skill is deciding what to do: either *codify* the change (update your configuration to match the new reality, making the drift intentional) or *revert* it (apply to push reality back to what the code says). Either is fine; silently ignoring it is how environments rot.

Two adjacent capabilities round this out. *Import* brings resources that were created outside Terraform (the click-ops legacy every team inherits) under management: you tell Terraform the resource's real ID and address — via `terraform import` or, more reproducibly, an `import` block — then reconstruct configuration that matches it until the next plan is a clean no-op. And `lifecycle` blocks let you override default behavior deliberately: `prevent_destroy` guards a critical resource from accidental deletion, `create_before_destroy` avoids downtime on replacement, and `ignore_changes` tells Terraform to stop managing certain attributes. That last one is a double-edged tool: it's the right answer when an attribute is legitimately managed elsewhere, but it also silently suppresses real drift on those attributes, so use it narrowly and document why.

**Handle:** Import a resource that was created by hand into Terraform management, reconstruct its configuration until `plan` shows no changes, then deliberately introduce drift out-of-band and show how `plan` detects it — and decide whether to codify or revert.

---

## Rung 10 — [Master] IaC Discipline at Scale: Review, CI, and Policy

**Cluster:** Running Terraform safely for an organization; every change through version control + code review with `plan` output as the review artifact; `apply` gated and automated from the merged change, never ad-hoc from a laptop against prod; policy as code (cost, security, tagging, allowed regions) before apply; state structured for bounded blast radius; a documented recovery story for lost/corrupted state; "no click-ops" as discipline not feature; which principles transfer to Pulumi/CloudFormation and which are Terraform-specific.

At organizational scale, Terraform's mechanics matter less than the *discipline* around them. The defining practice is that infrastructure changes flow through the same pipeline as application code: a change is a pull request, the `plan` runs in CI and its output becomes the artifact reviewers actually approve (you review the plan, not just the diff), and `apply` is gated — triggered by the merge, run by automation with controlled credentials, never typed ad-hoc from an engineer's laptop against production. This is what "no click-ops" means: not a feature Terraform enforces, but a rule the team holds, because every out-of-band change becomes tomorrow's drift and erodes the source of truth.

Around that core you layer the rest. *Policy as code* checks plans before apply — flagging untagged resources, disallowed regions, oversized instances, or insecure settings — so guardrails are automatic rather than tribal knowledge. State is *structured* so blast radius is bounded (per the composition in Rung 8), and there's a written, tested recovery procedure for the day state is lost or corrupted, because hope is not a backup strategy. Finally, a master can name what generalizes: declarative desired state, plan-before-apply, state as the source of truth, drift detection, and review-gated apply are concepts that carry directly to Pulumi, CloudFormation, and other IaC systems — while HCL syntax, the specific state-file format, and Terraform's exact CLI are the parts that are Terraform-specific. Confirm tool-specific commands and integrations against current documentation, since the ecosystem evolves quickly.

**Handle:** Write a one-page operating model for an organization running Terraform: how a change goes from PR to applied prod (review of plan output, gated automated apply, no laptop applies), what policy checks run before apply, how state is structured to bound blast radius, the recovery story for lost state, and which principles you'd carry unchanged to a non-Terraform IaC tool.
