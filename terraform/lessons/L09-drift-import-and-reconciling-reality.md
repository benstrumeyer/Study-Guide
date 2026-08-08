# L09 — Drift, Import, and Reconciling Reality

> **The blueprint and the building rarely stay in sync on their own**: learn to detect when reality has wandered from config, pull rogue resources under management, and decide deliberately whether to codify or revert each divergence.

**Tier:** Expert  ·  **Lesson handle:** A hand-created resource imported until `plan` is a no-op, then deliberate out-of-band drift detected via `plan`, with a written codify-or-revert decision recorded for each divergence.

---

## Intuition

Picture this: you leave for a two-week vacation and hand a trusted colleague the key to your apartment. When you come home, most things are where you left them — but the couch is against a different wall, a new lamp appeared on the desk, and the spare-bedroom door is now locked. Nothing is broken. Everything is *different*.

That is drift. Your blueprint (the floor plan you had in your head) no longer describes the apartment you actually live in. The couch moved because your colleague found it more ergonomic. The lamp appeared because they bought one and just left it. The locked door is a mystery. None of those changes came through you, and none of them are recorded anywhere.

Terraform's equivalent of you walking back in and taking stock is the **refresh step** that happens at the start of every `plan`. Terraform calls each provider's API, asks "what does this resource actually look like right now?", and compares the answer to what the state file remembers *and* to what the config declares. Any gap between the live state and the config shows up as a diff in the plan output — an unexpected change that you never wrote.

Now extend the analogy. Suppose a different colleague furnished an entire spare bedroom before you even moved in. That bedroom exists. It is real. It is decorated and functional. But your blueprint has no entry for it at all — Terraform has never heard of it. That is the **import** problem. You need to photograph that bedroom (capture its real-world identity), add a room to your blueprint, and reconcile the two until the blueprint and reality agree exactly. Only then does the room enter your change-control process.

Finally, imagine you decide to let your colleague keep managing one specific shelf in the living room — they rotate items seasonally and that is their domain, not yours. You put a little sign on the shelf: "not your concern." In Terraform terms, that is `ignore_changes`. It is genuinely useful when an external system legitimately owns an attribute. But if you hang that sign on the wrong shelf, or on too many shelves, you stop seeing what changes in those spots. Real drift accumulates silently. The blindfold that was a courtesy becomes a liability.

This lesson is about living with and resolving the gap between your config and reality — with clear eyes, deliberate decisions, and no silent rot.

---

## What's actually happening

### Drift defined

**Drift** is the condition where the real-world state of a resource diverges from what Terraform's config and state file describe. It has three common causes.

**Out-of-band changes** are the most frequent. An engineer logs into the AWS console to hotfix a security group rule at 2 AM during an incident. A database administrator changes a parameter group value directly via CLI. A cloud provider silently adds a default tag to all new resources. None of these went through `terraform apply`. Terraform's state file still has the old picture.

**Provider-side defaults** are subtler. When you create a resource, the provider may populate attributes you did not specify — a cloud vendor fills in a default retention policy, a default encryption setting, or a default monitoring flag. If your config does not declare those attributes explicitly, Terraform may see them in the refresh response and flag them as unexpected values.

**Other tooling** is a third source. If a different automation system — an Ansible playbook, a deployment script, a Kubernetes operator — touches the same infrastructure Terraform manages, their changes constitute drift from Terraform's perspective.

During `terraform plan`, the refresh phase queries each provider for the current live state of every resource tracked in the state file. The provider returns an object. Terraform compares that object to the state file's cached copy and to the desired config. If the live object differs from the state cache (someone changed something), and if the config does not explicitly accept that value, the plan will show a diff even though you changed nothing in your config. That is drift surfacing.

A crucial point: **refresh only covers resources already in the state file**. Resources that exist in your cloud account but have never been imported are invisible to Terraform. They do not show up in plan output. They do not generate drift warnings. They simply do not exist from Terraform's point of view — until you import them.

### The codify-vs-revert decision

When drift surfaces in a plan, you have two honest paths and one dishonest one.

**Codify** means you accept that the real-world change was correct or intentional, and you update your config to match it. The hotfix security group rule was good — write it into the config, commit, and let the next apply be a no-op. Reality becomes the new source of truth, and you capture it in version control.

**Revert** means you decide the out-of-band change was unauthorized, accidental, or simply wrong, and you let Terraform restore the intended state. Run `terraform apply` without touching the config and Terraform will push the config's values back onto the resource, overwriting the drift.

The dishonest path is **silent ignoring** — slapping `ignore_changes` on the drifted attribute, or suppressing the diff with `-refresh=false`, or just never running plan again because the output "has too many noisy changes." This path is how environments rot. Six months later nobody knows what the real state of the infrastructure is. The state file is fiction. The config is fiction. Reality is a stranger.

The decision between codify and revert should be **explicit and documented**. Who made the change? Was it intentional? Does it represent a better config or a necessary emergency workaround that should be formally written down? Answering these questions turns drift remediation from reactive firefighting into disciplined environment hygiene.

```mermaid
flowchart TD
    A["plan shows an unexpected diff<br/>(drift)"] --> B{"Was the change intentional<br/>and worth keeping?"}
    B -->|Yes, keep it| C["Codify:<br/>update config to match reality"]
    B -->|No, undo it| D["Revert:<br/>apply pushes config's value back"]
    B -->|An external system<br/>owns this attribute| E["ignore_changes,<br/>narrow and documented"]
    C --> F["next plan: no changes"]
    D --> F
    E --> F
```
*Every drifted attribute forces one of three deliberate outcomes — silently ignoring it is not a fourth option.*

One situation that is genuinely neither codify nor revert is when an external system legitimately manages an attribute on an ongoing basis — for example, an auto-scaling system that updates a desired-capacity field, or a secrets rotation system that updates a password attribute. In those cases, `ignore_changes` is the correct tool, used narrowly and documented in a comment.

### Import — bringing externally created resources under management

`terraform import` (and its newer sibling, the **import block**) solves the problem of resources that exist in your cloud account but have never been managed by Terraform. They might have been created manually, by a different team, by a legacy script, or by Terraform itself in a state file you no longer have.

The import operation takes two inputs: a **resource address** (the `type.name` identifier that will represent the resource in your config, like `aws_security_group.api`) and a **real resource ID** (the cloud provider's identifier for the resource, like `sg-0abc123def456`). It writes a record into the state file associating that address with that real ID, along with the current live attributes of the resource.

After import, if you run `terraform plan` without having written a matching config block, the plan will want to *destroy* or heavily modify the resource — because Terraform sees it in state but finds no config to justify its existence. This is a common and dangerous mistake. **Import does not generate config for you** (in most versions); it only populates state. You must write the config yourself.

The workflow is therefore iterative: import, run plan, read the diff, add or adjust your config block to satisfy what the plan complains about, run plan again, repeat until the plan reports no changes. Only a clean no-op plan means the config faithfully describes the real resource.

The newer **import block** syntax embeds the import operation directly in your configuration:

```hcl
import {
  to = aws_security_group.api
  id = "sg-0abc123def456"
}

resource "aws_security_group" "api" {
  name        = "api-sg"
  description = "Security group for the API tier"
  vpc_id      = aws_vpc.main.id
  # ... all the attributes you reconstruct ...
}
```

When you run `terraform plan` with an import block present, Terraform shows you what it would import and what the resulting diff would be — giving you a preview before any state is mutated. When you run `terraform apply`, the import happens atomically with any other changes in the plan. Once the resource is successfully imported and the plan is clean, you can remove the import block from the config (or leave it — it is idempotent on subsequent applies once the resource is in state).

The import block approach is strongly preferable to the CLI command for several reasons: it is reviewable (the import intent is in version control), it is previewable (plan shows you the import diff), and it composes naturally with the rest of your config changes.

Reconstructing config accurately is the hardest part of import. For a simple resource with a handful of attributes this is straightforward. For a complex resource with dozens of attributes, optional nested blocks, and computed fields, it requires reading the provider documentation carefully, using `terraform state show <address>` to inspect exactly what was imported, and iterating until every provider-computed attribute is either declared in your config or is flagged as a computed attribute that Terraform will fill in. The goal is a plan that says "no changes" with no suppressions.

### Lifecycle blocks

Terraform resources accept a `lifecycle` meta-argument block that controls certain behaviors during create, update, and destroy operations. There are four settings worth knowing at the expert level.

**`prevent_destroy`** prevents Terraform from destroying the resource, even if the plan would normally do so. If you run `terraform destroy` or make a change that would require replacement, Terraform will error out before destroying the resource. This is a critical safety guard for resources like production databases, encryption keys, and artifact registries where accidental destruction is catastrophic and potentially unrecoverable. The check happens at plan time, not apply time, which means you get an error before any change is executed.

```hcl
resource "aws_db_instance" "primary" {
  # ... config ...
  lifecycle {
    prevent_destroy = true
  }
}
```

**`create_before_destroy`** changes the default order of operations for resource replacement. Normally, when Terraform must replace a resource (because an attribute change forces recreation), it destroys the old one first and then creates the new one. For a load balancer target, a DNS record, or a database replica, that default order means downtime. With `create_before_destroy = true`, Terraform creates the replacement first, then destroys the old one. This keeps the old resource serving traffic until the new one is ready.

The catch: some resources have uniqueness constraints — you cannot have two DNS records with the same name, or two subnets with the same CIDR. Creating the replacement first requires that the new resource can coexist with the old one during the brief overlap. For most resources this is fine; for uniqueness-constrained resources, you need a name or ID strategy (like a random suffix) to avoid conflicts.

**`ignore_changes`** tells Terraform to stop managing specific attributes on a resource after initial creation. The values Terraform set on creation remain in state, but any subsequent diff on those attributes — whether from your config changing or from out-of-band changes — is silently ignored.

```hcl
resource "aws_autoscaling_group" "workers" {
  # ... config ...
  lifecycle {
    ignore_changes = [desired_capacity]
  }
}
```

This is appropriate when an external system legitimately owns the attribute — auto-scaling manages `desired_capacity`, a secrets rotation system manages a `password` argument, a CI pipeline stamps a `version` tag. The key word is *legitimately*: there should be an external authority actively managing the attribute, and you should be consciously handing control to it.

**`replace_triggered_by`** forces a resource to be replaced whenever another resource or resource attribute changes. This is useful for coupling lifecycles when Terraform's automatic dependency graph does not capture the relationship you need.

### The ignore_changes trap

`ignore_changes` is one of those tools that looks like a clean solution to a messy problem and then creates a messier problem over time.

The temptation: your plan shows drift on an attribute you did not change. It feels like noise. You add `ignore_changes = [that_attribute]` and the noise disappears. Clean plan. Ship it.

The trap: you have now told Terraform to permanently stop watching that attribute. If someone changes it maliciously, accidentally, or significantly, you will never see it in a plan. If your config has an error on that attribute, the error will never surface. If the attribute becomes critical to a future change, you will be confused about why Terraform is not doing what you expect.

Worse, `ignore_changes` is often added in moments of urgency ("the plan has too much noise, we need to ship") and then never revisited. It accumulates. Six months later you have a resource with twelve ignored attributes and nobody remembers why any of them are ignored.

The discipline is:

1. Only add `ignore_changes` when there is an identified external authority that legitimately manages the attribute on an ongoing basis.
2. Add a comment explaining exactly why: which system owns the attribute, and what would happen if Terraform tried to manage it.
3. Scope it to the smallest possible set of attributes, never `ignore_changes = all`.
4. Review `ignore_changes` blocks periodically. When the external authority goes away, remove the ignore.

`ignore_changes = all` is almost never correct. It means Terraform manages the resource's *existence* (will not destroy it unless you ask) but ignores its entire configuration. For practical purposes, the resource is unmanaged. If you find yourself reaching for `ignore_changes = all`, consider whether the resource should be managed by Terraform at all, or whether it belongs in a different system.

### null_resource and terraform_data as deliberate glue

Sometimes you need Terraform to execute something — a script, a provisioner, an API call — that does not correspond to a persistent resource. Historically this was done with `null_resource`, a resource with no real-world correspondent that serves as a trigger anchor. It runs `provisioner` blocks (local-exec, remote-exec) and can be forced to re-run by changing its `triggers` argument.

The newer `terraform_data` resource serves a similar purpose without requiring the `hashicorp/null` provider. It is a first-class resource in the Terraform built-ins. You can use it to store arbitrary values, run provisioners, or serve as a replacement trigger.

Neither of these is drift-sensitive in the usual sense — they have no real-world resource to drift from. But they matter in the context of this lesson because they are often how teams work around the absence of proper import: instead of importing a resource, they put a `null_resource` call in front of it that "creates" it via a script. This creates a resource Terraform thinks it manages but whose actual state it cannot inspect. Prefer import and proper resources over null_resource workarounds wherever possible.

---

## The workflow (copy this)

This workflow takes you from a hand-created resource through import, config reconstruction, and deliberate drift detection. Do it on a real (non-critical) resource the first time.

**Step 1 — Pick a hand-created resource.**
Choose a resource that exists in your cloud account but is not in any Terraform state. A manually created security group, an IAM role, a DNS record, or a storage bucket all work. Note its real-world ID from the console or CLI.

**Step 2 — Add an import block to your config.**
In a `.tf` file (or a dedicated `imports.tf` while you're iterating), write:

```hcl
import {
  to = aws_security_group.example
  id = "sg-0abc123def456"   # the real resource ID from step 1
}
```

Do not write the `resource` block yet.

**Step 3 — Run `terraform plan`.**
Terraform will attempt to import the resource and then show you a diff. Since you have no config, the plan will likely show that it wants to delete the resource (or it will error asking you to write a config block). Read the output carefully — it tells you what attributes the provider found.

**Step 4 — Write a matching `resource` block.**
Start with the required arguments you know, then use `terraform state show aws_security_group.example` (after a `-refresh-only` apply or after the import is partially in state) to see what attributes were actually imported. Fill in your config to match.

```hcl
resource "aws_security_group" "example" {
  name        = "example-sg"
  description = "Manually created SG, imported 2025-11"
  vpc_id      = "vpc-0123456789abcdef0"

  ingress {
    from_port   = 443
    to_port     = 443
    protocol    = "tcp"
    cidr_blocks = ["0.0.0.0/0"]
  }

  egress {
    from_port   = 0
    to_port     = 0
    protocol    = "-1"
    cidr_blocks = ["0.0.0.0/0"]
  }
}
```

**Step 5 — Iterate until plan is a no-op.**
Run `terraform plan` repeatedly. Each time it shows a diff, read what changed and adjust your config. Common issues: computed attributes you do not need to specify, optional blocks you forgot, provider-managed defaults that differ from your hardcoded values. You are done when the plan says "No changes. Infrastructure is up-to-date." on every attribute except explicitly computed ones.

**Step 6 — Apply to commit the import.**
Run `terraform apply`. The import block runs, the state is updated, and the resource enters management. You can now remove the import block from config (it has done its job).

**Step 7 — Simulate out-of-band drift.**
Go to the console (or CLI) and change something on the resource you just imported. Add an ingress rule. Change a tag. Flip a flag. Do not touch the Terraform config.

**Step 8 — Run `terraform plan` to detect the drift.**
Terraform refreshes the resource, finds the changed attribute, and shows it as an unexpected diff. Notice that you changed nothing in your config — the diff is entirely from the out-of-band change.

**Step 9 — Make the codify-or-revert decision.**
For each drifted attribute ask: Was this change intentional? Is there an ongoing external authority managing it? Should this be the new desired state?

- If **codify**: update your config to declare the new value, commit, and apply. The apply will be a no-op (config now matches reality).
- If **revert**: run `terraform apply` without changing the config. Terraform restores the declared value. Record why in a commit message or runbook entry.
- If **defer to external authority**: add a narrow `ignore_changes` with a comment explaining which system owns the attribute.

**Step 10 — Record your decision.**
Write a one-line entry in your runbook: what drifted, when, why, and what you chose. Over time this log becomes a diagnostic history.

---

## Produce the artifact

Copy this import + drift-reconciliation runbook into your team's infrastructure wiki or as a `RUNBOOK.md` in the relevant Terraform directory. Fill in the bracketed placeholders.

```markdown
# Import & Drift Reconciliation Runbook
# Infrastructure: [component name, e.g. "API tier security groups"]
# Terraform workspace / directory: [path]
# Last reviewed: [date]

---

## Import Procedure

Use when a resource exists in [cloud account] but is not in Terraform state.

1. Find the real-world ID: `[cloud CLI command, e.g. aws ec2 describe-security-groups --filters Name=group-name,Values=example-sg]`
2. Add import block to `imports.tf`:
   ```
   import {
     to   = [resource type].[resource name]
     id   = "[real-world ID]"
   }
   ```
3. Run `terraform plan` — read the diff, write a matching `resource` block.
4. Iterate: run plan, adjust config, repeat until no-op.
5. Run `terraform apply` — confirm import.
6. Remove import block from `imports.tf`.
7. Commit config with message: "feat: import [resource] under Terraform management"

---

## Drift Detection

Run on schedule or after any suspected out-of-band change:
```
terraform plan -out=drift-check.tfplan
```
Review plan output. If unexpected diffs appear, proceed to decision checklist.

---

## Codify-or-Revert Decision Checklist

For each drifted attribute, answer:

| Question | Yes → | No → |
|---|---|---|
| Was the change intentional (made by a team member with approval)? | Lean codify | Lean revert |
| Is there an ongoing external authority that will keep managing this attribute? | ignore_changes (narrow, documented) | Codify or revert |
| Does reverting risk data loss or downtime? | Codify, or plan carefully | Revert is safe |
| Is the new value strictly better (security improvement, cost saving)? | Codify | Evaluate |
| Was this an incident hotfix that should be formalized? | Codify + add to backlog | Revert if no longer needed |

**Decision log** (append a row per incident):

| Date | Resource | Attribute | Changed by | Decision | Reason |
|---|---|---|---|---|---|
| YYYY-MM-DD | aws_security_group.api | ingress rule 443 | [engineer] | codify | permanent requirement |

---

## Lifecycle Guards in This Module

| Resource | Guard | Reason |
|---|---|---|
| [aws_db_instance.primary] | prevent_destroy = true | Production database — irreversible loss |
| [aws_autoscaling_group.workers] | ignore_changes = [desired_capacity] | Auto-scaling manages this at runtime |
| [aws_lb_target_group.api] | create_before_destroy = true | Avoid downtime during replacement |
```

---

## Pitfalls

**Pitfall 1: Importing without reconstructing config**
The tell: you run the import, the state is populated, but you skip iterating to a no-op plan. The next `terraform apply` — even days later — shows unexpected updates or a destroy on the newly imported resource.
Fix: never consider an import complete until `terraform plan` reports zero changes on that resource. Make "no-op plan" the exit criterion, not "import command succeeded."

**Pitfall 2: Over-broad `ignore_changes` hiding real drift**
The tell: a resource has `ignore_changes = [tags, name, description, policy]` with no comment. Nobody knows which system owns those attributes or why they are ignored. Real security or configuration changes accumulate silently.
Fix: require a comment on every `ignore_changes` entry naming the external authority. Scope to the single attribute that is actually externally managed. Run a periodic audit to remove `ignore_changes` entries whose original justification no longer applies.

**Pitfall 3: Forgetting `prevent_destroy` on critical data resources**
The tell: a refactor inadvertently marks a production database or encryption key for replacement. The apply proceeds. Data is gone.
Fix: add `prevent_destroy = true` to any resource where deletion is catastrophic and potentially unrecoverable — databases, key management service keys, artifact registries, DNS zones. Accept that you will need to temporarily remove it (in a separate commit, with review) when you intentionally need to replace such a resource.

**Pitfall 4: `create_before_destroy` without headroom for coexistence**
The tell: you add `create_before_destroy = true` to a resource that has a uniqueness constraint (same name, same CIDR, same ARN pattern). The apply errors trying to create the replacement because the old one still exists with the same identifier.
Fix: check whether the resource has a uniqueness constraint before enabling `create_before_destroy`. If it does, introduce a naming strategy that allows coexistence (a random suffix, a version counter, a timestamp). Test in a non-production environment first.

**Pitfall 5: Treating every drift as noise instead of deciding**
The tell: the plan always has a handful of drifted attributes. The team runs `terraform apply` mechanically or adds `ignore_changes` blanket entries to quiet the output. Nobody reads the drift. Nobody documents it.
Fix: treat every unexpected diff in a plan as a question that requires an answer: codify, revert, or deliberately ignore with justification. Make drift triage a first-class part of the apply review process, not something to skip past.

**Pitfall 6: Assuming `-refresh=false` or `refresh-only` fixes drift**
The tell: someone runs `terraform apply -refresh=false` to avoid seeing drift in the plan, or runs `terraform apply -refresh-only` expecting it to reconcile reality and config. The latter updates the *state file* to match reality but does not change config or revert the real resource — so the drift is now *accepted into state* rather than resolved.
Fix: understand what `-refresh-only` actually does: it updates Terraform's knowledge of the current state without applying any changes. It is useful for catching up after planned migrations but is not a substitute for a codify-or-revert decision. Running it without a deliberate decision means you silently accept drift into your state as the new baseline.

---

## Terms used

- **Drift** — The condition where the real-world state of a resource diverges from what the Terraform config and state file declare as the desired state. Drift is detected during the refresh phase of a plan.

- **Out-of-band change** — Any modification made to a resource through a mechanism other than `terraform apply`: a console click, a direct API call, a CLI command, another automation tool, or a provider-side default change. The defining feature is that Terraform was not involved and did not record it.

- **Codify** — The decision to accept a drifted value as correct and update the Terraform config to declare it explicitly, so that the next apply is a no-op and the change enters version control.

- **Revert** — The decision to reject a drifted value and run `terraform apply` without changing the config, causing Terraform to push the declared value back onto the real resource.

- **terraform import** — The CLI command that reads a real resource's current state from the provider and writes a record into the Terraform state file, associating a config address with a real-world ID. Does not generate config on its own.

- **Import block** — A declarative HCL block (`import { to = ... id = ... }`) that expresses an import operation as configuration, making it reviewable, previewable in plan, and applied atomically with other config changes.

- **Refresh** — The phase at the start of `terraform plan` (and optionally `terraform apply`) where Terraform queries each provider for the current live state of every resource in the state file, updating its in-memory picture before computing diffs.

- **lifecycle** — A meta-argument block inside a `resource` block that controls special behaviors: `prevent_destroy`, `create_before_destroy`, `ignore_changes`, and `replace_triggered_by`.

- **prevent_destroy** — A lifecycle setting that causes Terraform to error at plan time if any operation would result in destroying the resource. A hard guard against accidental deletion.

- **create_before_destroy** — A lifecycle setting that reverses the default destroy-then-create order of resource replacement, creating the replacement first to minimize downtime. Requires that the old and new resources can coexist during the brief overlap.

- **ignore_changes** — A lifecycle setting that tells Terraform to stop tracking specific attributes after initial creation. Changes to those attributes — from config or from out-of-band edits — are silently ignored in plan output.

- **null_resource / terraform_data** — Resources with no real-world correspondent, used as trigger anchors for provisioners or side-effect operations. `null_resource` requires the `hashicorp/null` provider; `terraform_data` is a built-in. Neither has inspectable live state, making drift detection inapplicable.

- **Resource address** — The fully qualified identifier of a resource in Terraform config and state, in the form `[module path.]resource_type.resource_name`, for example `aws_security_group.api` or `module.networking.aws_vpc.main`.

- **Real resource ID** — The cloud provider's identifier for a resource, such as an AWS resource ID, ARN, or name. This is the value you pass to `terraform import` or to an import block's `id` argument.

- **Authoritative state** — The principle that the Terraform state file is the single source of truth for which resources Terraform manages and what it believes their current configuration to be.

---

## Going deeper

**Read:**
- The official Terraform documentation on the `import` block (introduced to generally available status in Terraform 1.5) explains the full syntax, limitations by provider, and the `-generate-config-out` flag that can scaffold an initial config from an imported resource's live state. That flag is a useful starting point but produces verbose, often over-specified config that needs pruning.
- The `lifecycle` meta-argument reference in the Terraform documentation covers all four settings with precise semantics for when each is evaluated in the plan/apply sequence.
- Your cloud provider's Terraform provider documentation for any resource you are importing — the import section of each resource page tells you exactly what string to pass as the ID, which is not always obvious.

**Practice:**
- Import a real non-critical resource (a manually created S3 bucket, a security group, a Route 53 record) from a sandbox account into a fresh Terraform config. Work it to a no-op plan without using `ignore_changes`. Note how many iterations it takes and what tripped you up.
- Deliberately create drift by changing a tag or a description on an imported resource from the console, then run `terraform plan` and practice the codify-or-revert decision.
- Add `prevent_destroy` to a resource and then try to run `terraform destroy` to see the error message and understand what it takes to override the guard.

**Bridge to Rung 10:**
Rung 9 taught you how to *detect and respond* to drift after it happens. Rung 10 asks the upstream question: how do you build organizational and technical systems that make drift rare and quickly visible in the first place? That means gated CI pipelines where every plan output is a reviewable artifact before any apply is permitted, policy-as-code tools that reject non-compliant config before it ever reaches state, and a cultural norm of no click-ops — where the infrastructure console is read-only for everyone except break-glass incidents. When your organization reaches that level of discipline, individual drift events become anomalies that trigger post-mortems rather than a background noise you manage reactively. Rung 10 is about closing the loop.
