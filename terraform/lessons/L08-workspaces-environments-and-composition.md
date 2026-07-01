# L08 — Workspaces, Environments, and Composition

> **The fire-door principle**: dev, staging, and prod should be isolated by design, not by discipline — so a bad apply in one environment can never reach across and burn another.

**Tier:** Advanced  ·  **Lesson handle:** An application split into at least two state layers wired by outputs, plus a written note arguing a prod-isolation choice and its driving tradeoff.

---

## Intuition

Picture a building. In the cheapest version of that building, there are no interior walls — the whole floor is one open space. The kitchen, the server room, the executive suite, and the break room all share the same air. One grease fire in the kitchen and the whole floor is smoke. Nobody planned for that; it just happened because walls cost money and the building went up fast.

That open floor is a monolithic Terraform state file that covers dev, staging, and prod together. When everything is in one state, a `terraform apply` touches everything. A mistake in the dev environment — a typo in a resource argument, a provider bug, a botched refactor — can trigger a replacement or destruction in prod because they share the same state graph. There are no walls between them.

Now picture a different failure mode. You got tired of the fire risk, so you copied the entire floor plan and built an identical building next door for staging, and another one for prod. Problem solved, right? Except now you have three buildings that started identical and drift apart over time. The prod building gets a security patch to the lobby that nobody remembered to backport. The staging building gets a new ventilation system that never made it to prod. Six months later, you're convinced your staging environment is a faithful replica of prod — but it isn't. It's an estranged twin: same face, different insides. You're testing in an environment that no longer tells you the truth about what prod will do.

The right answer is a building with fire doors between floors. Each floor has its own independent systems — its own electrical panel, its own HVAC zone, its own sprinklers — so a fire on one floor does not propagate. But the floors are all designed from the same blueprint. When you upgrade the ventilation system, you upgrade the blueprint, and every floor gets it through the same process. The floors are isolated in operation but unified in definition.

That is layered Terraform composition with proper environment isolation. The blueprint is your module. The fire doors are separate state files (and ideally separate backends) per environment. The independent systems are layers — a network layer, a data layer, an application layer — each with its own state, each changing at its own pace, each bounded so a routine deploy cannot accidentally take down the database or rewire the network.

Getting from the open floor plan to the fire-door building requires three decisions: how to isolate environments from each other, how to split a monolith config into layers, and how to wire those layers together without creating hidden coupling. The rest of this lesson is about making those decisions deliberately rather than stumbling into the worst of both worlds.

---

## What's actually happening

### The two failure modes

Every team running Terraform at more than trivial scale eventually collides with one of two failure modes, and sometimes both.

**Failure mode one: monolithic state with unbounded blast radius.** A single state file grows to cover an entire application — networking, databases, caches, compute, DNS, certificates, IAM, monitoring. This happens organically. The first engineer writes a VPC. The second adds an RDS instance referencing the VPC. The third adds ECS tasks referencing the RDS endpoint. Nobody ever drew a line, so there is no line. Now every `terraform apply` acquires a lock on everything. A developer trying to push a new container image cannot apply while the ops engineer is updating a security group rule, because they're both blocked on the same lock. Worse: the plan for a one-line container image tag change shows 847 resources being evaluated, and any one of them could have drifted. The blast radius of a botched apply is the entire application.

**Failure mode two: copy-paste drift.** The team recognizes that having a single environment is risky, so they duplicate the configuration directory. `environments/dev/`, `environments/staging/`, `environments/prod/`. Each has its own `main.tf`, its own `variables.tf`, its own backend config. This solves the blast radius problem but introduces configuration divergence. Over time, dev gets changes that staging never sees. Staging gets a hotfix that never makes it back to dev. Prod gets a manual override that nobody captured. Now you have three configurations that claim to describe the same application, but they don't. The drift is silent — no tool warns you that `environments/prod/main.tf` has an argument that `environments/dev/main.tf` lost in a refactor six weeks ago.

These two failure modes pull in opposite directions. The cure for monolithic state (separate everything) produces copy-paste drift. The cure for copy-paste drift (unify everything) produces unbounded blast radius. The solution is not to pick one failure mode; it's to avoid both through a combination of CLI workspaces or directory-per-environment (for environment isolation) and composition into layers (for blast radius bounding).

### CLI workspaces — one config, multiple named state instances

Terraform's built-in workspace command gives you one configuration directory that maintains multiple independent state files, each associated with a named workspace. The default workspace is named `default`. You create additional workspaces with `terraform workspace new dev` and switch between them with `terraform workspace select staging`. When you run `terraform apply` in a workspace named `staging`, Terraform reads and writes a state file specific to that workspace.

Inside your configuration, you can reference the current workspace name with `terraform.workspace`. This lets you make environment-specific decisions:

```hcl
locals {
  instance_type = terraform.workspace == "prod" ? "m5.large" : "t3.small"
}
```

CLI workspaces solve the copy-paste drift problem: there is one configuration, so changes to the config apply uniformly once you apply to each workspace. But they introduce their own hazards. All workspaces share the same backend configuration — the same S3 bucket, the same DynamoDB table for locking. They share the same provider configuration and the same provider credentials unless you take explicit steps to separate them. Most critically, workspaces share the same codebase, which means a developer who runs `terraform workspace select prod` followed by `terraform apply` is operating on production. The workspace selection is a manual step that is trivially easy to get wrong. There is no access control at the workspace level baked into the open-source CLI.

CLI workspaces are well-suited for situations where environments are genuinely similar — same account, same region, mostly the same resources at different sizes — and where the team is disciplined about credential separation and workspace hygiene. They are poorly suited for situations where prod lives in a different AWS account from dev, where prod requires different provider versions or different backend configurations, or where you want hard access-control separation between who can touch dev and who can touch prod.

### Directory-per-environment — separate dirs, backends, and variables

The alternative is to give each environment its own directory, its own backend configuration, and its own variable values. The canonical layout looks like this:

```
infra/
  modules/
    network/
    data/
    app/
  environments/
    dev/
      main.tf        # calls modules, pins versions
      backend.tf     # points at dev S3 bucket / dev state
      terraform.tfvars
    staging/
      main.tf
      backend.tf
      terraform.tfvars
    prod/
      main.tf
      backend.tf
      terraform.tfvars
```

Each environment directory has a `main.tf` that calls shared modules with environment-specific inputs. The modules live in `infra/modules/`. A change to a module propagates to all environments, but only when each environment is re-applied — giving you a promotion path (apply to dev, verify, apply to staging, verify, apply to prod) rather than a simultaneous blast.

The backend configuration in each environment directory points at a distinct backend — ideally a distinct AWS account, distinct S3 bucket, and distinct DynamoDB table. This means that even if someone has credentials to the dev backend, they don't automatically have credentials to the prod backend. The state files are physically separated. You can apply in dev and staging simultaneously without lock contention because they are different backends.

The tradeoff is honest: you have more files. Three environment directories means three `main.tf` files calling the same modules. They will be similar, and similarity invites drift. The discipline required is that environment `main.tf` files should be thin — just module calls and variable wiring — with all the real logic inside modules. If the environment `main.tf` files are thin, there's little to drift. If they're fat with inline resources and one-off logic, they'll diverge.

For walling off production from non-production, directory-per-environment with separate backends and ideally separate cloud accounts is the industry-standard approach. The access control story is clear: prod credentials exist only in the prod pipeline, not on developer laptops.

### Composition — splitting infra into layers

Environment isolation (workspaces or directory-per-env) handles the dev/staging/prod axis. Composition handles the blast-radius axis within a single environment.

A monolithic state that covers networking, databases, and application together has a problem even in a single environment: everything is coupled. A change to a security group can touch the same plan as a change to a container image tag. The lock covers everything. A botched apply can affect resources that have nothing to do with the change you intended.

Composition means splitting infrastructure into layers, each with its own Terraform configuration and its own state file. Common layers:

- **Network layer**: VPCs, subnets, route tables, internet gateways, NAT gateways, VPC peering. Changes here are rare and high-impact. The network layer should be the most stable layer, applied the least frequently.
- **Data layer**: RDS instances, ElastiCache clusters, S3 buckets, IAM roles for data access. Changes here are medium-frequency. The data layer depends on the network layer's subnet IDs and security group IDs.
- **Application layer**: ECS services, Lambda functions, container image tags, auto-scaling policies, CloudFront distributions. Changes here are high-frequency — every deploy touches this layer. The application layer depends on the data layer's endpoints and the network layer's VPC ID.

By splitting into layers, you achieve two things. First, a routine deploy touches only the application layer. The network layer is not in the plan, not locked, not at risk. The blast radius of a failed apply is bounded to the resources that were actually meant to change. Second, different people can own different layers. The platform team controls the network and data layers; the product team controls the application layer. Neither team's routine work blocks the other.

### Wiring layers via explicit input variables or terraform_remote_state

Once you've split into layers, each layer needs outputs from the layers it depends on. The application layer needs the database endpoint from the data layer, which needs the subnet IDs from the network layer. There are two main patterns for this wiring.

**Explicit input variables** (the simpler, more honest pattern): The downstream layer declares input variables for everything it needs from upstream layers. When you apply the downstream layer, you pass those values explicitly — via `terraform.tfvars`, via environment variables, or via your CI system pulling them from a parameter store. The benefit is that the dependency is explicit and the downstream layer can be tested with any values — the two layers are truly decoupled. The cost is that you need a mechanism to pass values between layers, which adds operational steps.

**`terraform_remote_state`** (the more automated, more coupled pattern): The downstream layer uses the `terraform_remote_state` data source to read outputs directly from the upstream layer's state file. You configure it with the upstream backend location, and Terraform fetches the outputs at plan time. This is convenient — no manual value-passing needed — but it introduces a coupling between layers at the Terraform level. If the upstream layer's state is unavailable, the downstream apply fails. If the upstream layer has never been applied (no state exists), the downstream apply fails. If someone renames an output in the upstream layer, the downstream layer breaks silently until it tries to plan. The remote state file must also be accessible to whoever is running the downstream apply, which can complicate least-privilege access control.

Neither pattern is universally superior. The explicit variable pattern is more operationally flexible and works better with strict access control; the `terraform_remote_state` pattern is more convenient for tightly coupled stacks where one team owns all layers. Many mature teams start with `terraform_remote_state` for convenience and migrate toward explicit variables as operational discipline grows.

### Bounding blast radius so a routine change can't touch the wrong layer

The whole point of layering is that a change to one layer cannot affect another layer. This holds as long as you maintain a strict rule: **each layer has its own state file, and you never `terraform apply` across layers in a single invocation.**

Because each layer has its own state file, each has its own lock. An apply in the application layer acquires the application layer's lock and does not touch the network layer's lock. A failed apply in the application layer does not leave the network layer in a partial state. A `terraform destroy` on the application layer (in dev, say) does not affect the data layer unless you explicitly destroy that too.

This also bounds human error. If a developer runs `terraform plan` in the application layer directory and sees network resources in the plan, that is an immediate signal that something is wrong with the layer boundaries — perhaps a resource that should be in the network layer ended up in the application layer config by mistake. The plan itself is a sanity check.

The blast radius guarantee breaks down in a few common ways: when resources have cross-layer `depends_on` that forces evaluation order to span layers; when `terraform_remote_state` is used carelessly and the downstream apply reads outputs that don't yet exist; and when someone adds a resource to the wrong layer because "it's just one resource." Maintaining layer discipline requires ongoing review, not just an initial split.

---

## The workflow (copy this)

These steps walk you through taking a monolithic Terraform configuration and splitting it into two wired layers, then making the environment isolation choice explicit.

**Step 1 — Audit your current config for natural seams.**

Before splitting, read through your existing `main.tf` and categorize each resource: is it network-level (VPC, subnet, routing), data-level (database, cache, storage), or application-level (compute, functions, load balancers)? Look for resources whose outputs are consumed by resources in a different category. Those consumption points are where the wiring between layers will live.

Write down: which resources go in the network/data layer, which go in the application layer, and what values the application layer needs from the lower layer.

**Step 2 — Create the layer directory structure.**

Create a top-level directory structure:

```
infra/
  network/
    main.tf
    outputs.tf
    variables.tf
    backend.tf
  app/
    main.tf
    outputs.tf
    variables.tf
    backend.tf
```

Each directory will be an independent Terraform root module with its own state. Give each a distinct backend configuration — at minimum a distinct state key, ideally a distinct bucket or backend resource.

**Step 3 — Move resources and define outputs from the lower layer.**

Move your network/data resources into `infra/network/main.tf`. Define outputs for everything the application layer will need:

```hcl
# infra/network/outputs.tf
output "vpc_id" {
  description = "The VPC ID for application layer consumption."
  value       = aws_vpc.main.id
}

output "private_subnet_ids" {
  description = "Private subnet IDs for placing application resources."
  value       = aws_subnet.private[*].id
}
```

Run `terraform init` and `terraform apply` in `infra/network/`. Verify the outputs appear with `terraform output`.

**Step 4 — Consume the lower layer's outputs in the upper layer.**

Choose your wiring pattern. For explicit input variables:

```hcl
# infra/app/variables.tf
variable "vpc_id" {
  type        = string
  description = "VPC ID from the network layer."
}

variable "private_subnet_ids" {
  type        = list(string)
  description = "Private subnet IDs from the network layer."
}
```

Then pass these values via `terraform.tfvars` or environment variables when applying the app layer.

For `terraform_remote_state`:

```hcl
# infra/app/main.tf
data "terraform_remote_state" "network" {
  backend = "s3"
  config = {
    bucket = "my-terraform-state-bucket"
    key    = "network/terraform.tfstate"
    region = "us-east-1"
  }
}

# Reference like:
# data.terraform_remote_state.network.outputs.vpc_id
```

Run `terraform init` and `terraform plan` in `infra/app/`. Verify that the plan shows only application-layer resources, and that network resources do not appear.

**Step 5 — Apply each layer independently.**

Apply in dependency order: network first, then app. For a production promotion workflow, apply each layer to dev, verify, then apply to staging, verify, then apply to prod — treating each environment as a separate backend.

```bash
# Apply network layer in dev
cd infra/environments/dev/network
terraform init && terraform apply

# Apply app layer in dev, passing network outputs
cd infra/environments/dev/app
terraform init && terraform apply -var="vpc_id=$(terraform -chdir=../network output -raw vpc_id)"
```

Or, if using `terraform_remote_state`, simply:

```bash
cd infra/environments/dev/app
terraform init && terraform apply
```

**Step 6 — Write the prod-isolation tradeoff note.**

Before calling this done, write a short note (a comment in a `DECISIONS.md`, a PR description, a team wiki entry) that answers:

- Did you choose CLI workspaces or directory-per-environment? Why?
- If CLI workspaces: how are prod credentials separated from dev? What prevents a `workspace select prod` accident?
- If directory-per-environment: are prod and dev in separate cloud accounts or the same account with IAM boundaries? What does the promotion workflow look like?
- Did you choose `terraform_remote_state` or explicit input variables for layer wiring? What's the operational cost of that choice when a layer's outputs change?

Making this decision explicit now saves a future engineer from having to reverse-engineer your intent.

---

## Produce the artifact

The deliverable for this lesson is two things: a layered layout diagram and a workspaces-vs-directories decision table.

### Layered layout diagram (text form)

```
infra/
├── modules/                    ← shared module library (no state here)
│   ├── network/
│   ├── data/
│   └── app/
│
└── environments/
    ├── dev/
    │   ├── network/            ← Layer 1 state: dev network
    │   │   ├── main.tf         (calls modules/network)
    │   │   ├── outputs.tf
    │   │   ├── backend.tf      → s3://tfstate-dev/network.tfstate
    │   │   └── terraform.tfvars
    │   └── app/                ← Layer 2 state: dev app
    │       ├── main.tf         (calls modules/app; reads network outputs)
    │       ├── variables.tf    (vpc_id, subnet_ids, db_endpoint)
    │       ├── backend.tf      → s3://tfstate-dev/app.tfstate
    │       └── terraform.tfvars
    │
    ├── staging/
    │   ├── network/            ← Layer 1 state: staging network
    │   └── app/                ← Layer 2 state: staging app
    │
    └── prod/
        ├── network/            ← Layer 1 state: prod network
        └── app/                ← Layer 2 state: prod app

Wiring: app/main.tf reads network outputs via:
  (a) terraform_remote_state → reads directly from network state file, OR
  (b) explicit variables     → values passed at apply time from CI/parameter store

Lock independence:
  - dev/network lock  ≠  dev/app lock  ≠  staging/network lock  ≠  prod/app lock
  - A failed apply in dev/app cannot affect prod/network. Period.
```

### Workspaces vs. directories decision table

| Criterion | CLI Workspaces | Directory-per-Environment |
|---|---|---|
| **Config duplication** | None — one config, multiple state instances | Low if env dirs are thin module wrappers |
| **State isolation** | Same backend, different state keys | Different backends (can be different accounts) |
| **Access control** | Credential separation must be handled externally; workspace selection is manual | Backend-level isolation; prod credentials can be absent from dev pipelines |
| **Accidental prod apply risk** | High — `workspace select prod` is one command away | Lower — prod directory requires prod credentials not present in dev |
| **Prod in separate account** | Awkward — requires provider alias gymnastics | Natural — each env dir has its own backend and provider config |
| **Config drift risk** | None for shared config; arises if using `terraform.workspace` conditionals heavily | Low if env dirs are thin; higher if logic leaks into env dirs |
| **Promotion workflow** | Apply to each workspace in sequence; same plan code | Apply each env dir in sequence; module version bump controls promotion |
| **Best for** | Simple cases, same-account envs, small teams, rapid prototyping | Production-grade isolation, multi-account, regulated environments, separate ownership |

**Decision rule of thumb:** If prod lives in a different cloud account from dev, use directory-per-environment. If prod and dev share an account and you trust your team's workspace hygiene, CLI workspaces may suffice. When in doubt, directory-per-environment is the more defensible choice at audit time.

---

## Pitfalls

**Pitfall 1: Running `terraform apply` in the wrong workspace — "The wrong-floor fire."**

The tell: you run `terraform apply`, it succeeds, and then you notice the changes happened in production, not dev. The workspace selection prompt gave no warning.

Fix: Never run Terraform manually against production without a deliberate confirmation step. In practice, this means prod applies only run in CI, with prod credentials that don't exist on developer laptops. If you must use CLI workspaces, add a `terraform.workspace == "prod"` guard in your `locals` that prints a prominent warning, and require a separate `TF_WORKSPACE` environment variable to be set as a confirmation signal. Better: move prod to directory-per-environment with separate credentials so the wrong-workspace scenario is physically impossible.

**Pitfall 2: One giant state that locks the whole organization — "The shared electrical panel."**

The tell: `terraform plan` in your repo takes four minutes, evaluates 600+ resources, and every engineer is constantly blocked waiting for the lock to clear.

Fix: Split the state. Identify the highest-churn resources (container image tags, function code references, auto-scaling policies) and put them in their own layer. The application layer should be small enough that `terraform plan` is fast and the lock is held for seconds, not minutes. Network and data layers change rarely; they can be slower without affecting daily workflow.

**Pitfall 3: Reading `terraform_remote_state` outputs that don't exist yet — "The wire with no socket."**

The tell: You run `terraform plan` on the app layer before the network layer has ever been applied. Terraform errors with something like "the state file does not exist" or "output not found in state." Or worse: the network layer was applied but a required output was never defined, and the plan produces a null that downstream resources silently accept.

Fix: Always apply the lower layer first. Define all outputs in the lower layer explicitly and completely before the upper layer is applied. In CI, enforce apply order through pipeline dependencies, not developer convention. If using explicit input variables instead of `terraform_remote_state`, this failure mode becomes immediately visible as a missing required variable rather than a cryptic state error.

**Pitfall 4: Copy-pasting configs that silently diverge — "The estranged twins."**

The tell: Staging has been "production-like" for months. A production incident reveals that an IAM policy added to prod's `main.tf` three sprints ago was never backported to staging, and your staging tests passed because they never exercised that code path.

Fix: Keep environment `main.tf` files thin — they should be almost entirely module calls with environment-specific variable values. All logic lives in shared modules. When you diff `environments/dev/main.tf` against `environments/prod/main.tf`, the differences should be small and obviously intentional (different instance sizes, different replica counts). If the diff is large and confusing, you have a discipline problem that needs a refactor, not more environments.

**Pitfall 5: Circular dependencies between layers — "The floors leaning on each other."**

The tell: The network layer has a resource that references an output from the app layer, and the app layer has a resource that references an output from the network layer. Neither layer can be applied first.

Fix: Layer dependencies must be strictly one-directional. Lower layers must never reference outputs from higher layers. If you find yourself wanting the network layer to know about an application-layer resource, that is a strong signal that the resource belongs in the network layer, or that you need an intermediate layer. Draw the dependency arrow — if it goes both ways, one of the resources is in the wrong layer.

**Pitfall 6: Mixing prod and non-prod credentials in the same pipeline — "Leaving the master key on the break room table."**

The tell: Your CI/CD pipeline has prod AWS credentials stored as environment variables alongside dev credentials. A bug in the pipeline, a compromised secret, or a misconfigured job triggers a prod apply when it should have been a dev apply.

Fix: Prod credentials should only exist in the prod deployment job, which should require a manual approval step or gated merge to a protected branch. Dev and staging pipelines should never have access to prod credentials, full stop. This is an infrastructure policy decision, not a Terraform configuration decision — but it's the most important guardrail in the entire environment isolation picture.

---

## Terms used

- **CLI workspace**: A named state instance within a single Terraform configuration and backend. Switching workspaces changes which state file Terraform reads and writes without changing the configuration files.

- **Directory-per-environment**: A layout where each environment (dev, staging, prod) has its own directory containing its own Terraform root module, backend configuration, and variable values, typically calling shared modules for logic.

- **Environment isolation**: The property that a failure, change, or apply in one environment (dev) cannot propagate to or affect another environment (staging, prod). Achieved through separate state files, separate backends, and ideally separate cloud accounts with separate credentials.

- **Layer**: An independent Terraform root module with its own state file, responsible for a cohesive set of infrastructure concerns (network, data, application). Layers communicate only through outputs/inputs, not through shared state.

- **Composition**: The practice of wiring multiple independent Terraform layers together, so that higher layers consume outputs from lower layers, enabling independent apply cycles and bounded blast radius.

- **terraform_remote_state**: A Terraform data source that reads the output values from another Terraform configuration's state file. Enables layers to consume each other's outputs without manual value-passing, at the cost of tighter coupling.

- **Blast radius**: The scope of resources that could be affected by a single `terraform apply` invocation or a failed apply. A monolithic state has a large blast radius; layered composition bounds it to the resources within a single layer's state.

- **Monolithic state**: A single Terraform state file that covers all infrastructure — network, data, application — in one root module. Convenient initially; produces unbounded blast radius, slow plans, and contended locks at scale.

- **Backend per layer**: The practice of giving each layer its own backend configuration, pointing at a distinct state storage location (distinct S3 key, bucket, or DynamoDB table). Ensures layer-level lock independence and enables access-control separation.

---

## Going deeper

**Read:**

- The official Terraform documentation on workspaces covers the full behavioral contract — including the important caveats section that lists scenarios where workspaces are not recommended. Pay particular attention to the note about backend support for workspaces and the default workspace behavior.
- The `terraform_remote_state` data source documentation describes the configuration arguments, the output access syntax, and the security implications of granting one configuration read access to another's state. The warning about exposing sensitive outputs through remote state is worth reading carefully.
- HashiCorp's published guidance on workspace usage patterns distinguishes between the "multiple workspaces" pattern and the "branching environments" anti-pattern.

**Practice:**

- Take any Terraform configuration you have that covers more than one logical concern (network + compute, for instance) and split it into two directories with separate backends. Practice wiring them together first with explicit input variables, then refactor to use `terraform_remote_state`. Notice where each approach creates friction.
- Create a dev and staging workspace (or dev and staging directories) from the same module. Deliberately introduce a change to the module that would cause a replacement in dev. Observe that the staging state is unaffected until you explicitly apply to staging.
- Simulate the wrong-workspace accident in a safe environment: create a workspace named `prod` locally against a non-production backend, and notice how easy it is to select it accidentally. Then design the guardrail that would prevent it.

**Bridge to Rung 9 — Drift, Import, and Reconciling Reality:**

You now have a well-structured Terraform estate: isolated environments, layered state, bounded blast radius. But the real world is not as tidy as your configuration. Someone created a security group in the console because it was faster. A database parameter was changed by a DBA through the RDS interface. A certificate was renewed through a click-ops process that happened before the IaC was in place. Now your state says one thing and reality says another.

Rung 9 is about closing that gap: using `terraform plan` as a drift detector to surface divergences between your managed layers and reality, using `terraform import` and import blocks to bring existing resources under Terraform management, and using `lifecycle` blocks — including the `ignore_changes` trap that bites nearly everyone — to declare which attributes Terraform should manage and which it should leave alone. The skills from this lesson (knowing which state file owns which resource, understanding layer boundaries) are prerequisites for safe import and lifecycle work.

---
