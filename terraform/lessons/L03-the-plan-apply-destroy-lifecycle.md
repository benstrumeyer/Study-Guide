# L03 — The Plan/Apply/Destroy Lifecycle

> **Plan is a contract, not a preview**: every symbol Terraform prints tells you exactly what will happen to real infrastructure — read it completely before you consent.

**Tier:** Novice  ·  **Lesson handle:** A plan showing a create, an in-place update, and a replacement, saved to a file and applied exactly as reviewed.

---

## Intuition

Imagine you need surgery. The surgeon walks into the pre-op room and says: "We're going to do some surgery on you. Sign here." You would refuse. What you actually want — what every responsible surgical team delivers — is a pre-operative briefing: "We are going to make a four-centimeter incision below your left knee, remove the damaged ligament, anchor a graft from your patellar tendon, close in three layers, and you'll be in recovery by 2 pm." That is a contract. You are consenting to *this specific set of actions*, not to "whatever we decide once you're under."

`terraform plan` is that briefing. It is Terraform walking you through every incision it intends to make before you hand over the keys. The plan output lists, resource by resource, exactly what will be created, what will be changed in place, what will be destroyed and re-created, and what will simply be destroyed. Your job before typing `terraform apply` is to read it — all of it — and confirm that you understand and accept every line.

Now extend the analogy to the scariest symbol in the plan output: the replacement. A replacement is not a modification of the existing organ. It is an amputation and a reattachment. Terraform will destroy the existing resource first (or build the replacement first, depending on the strategy), and then create a new one. In infrastructure terms that might mean: your database is deleted and a new empty one is provisioned in its place. Your load balancer is torn down, traffic goes nowhere for a moment, then a new one appears. Your virtual machine is terminated — and everything that was only in memory is gone forever. A replacement is not a tweak. It is a destructive operation with a new resource attached to the end of it. If you skim the plan and miss the `-/+` symbol, you will cause an outage or lose data without ever intending to.

This lesson teaches you to read the plan the way a surgeon reads the pre-op checklist: methodically, with each symbol understood, and with a clear mental model of what happens when you say yes.

---

## What's actually happening

### The refresh-diff-act loop

Every time you run `terraform plan`, Terraform executes a three-phase loop before printing a single line of output.

**Phase 1 — Refresh.** Terraform calls the provider APIs to read the current real-world state of every resource it knows about. If your state file says you have an EC2 instance with ID `i-0abc123`, Terraform asks AWS: "Does this instance exist, and what are its current attributes?" The provider returns the live attributes. This matters because the real world may have drifted since the last apply — someone may have changed a tag in the console, a security group rule may have been added manually, or the resource may have been deleted entirely. The refresh phase reconciles the state file's picture with reality before doing anything else.

There is a flag, `-refresh=false`, that skips this phase. It is occasionally useful in very large environments where refreshing hundreds of resources is slow. But it means Terraform is planning against the last-known state, not actual reality. Do not use it routinely.

**Phase 2 — Diff.** Terraform computes the difference between two things: the desired state expressed in your configuration files, and the current state returned by the refresh. For each resource address, Terraform asks: "Does the desired configuration match what currently exists?" If yes, the resource shows as no-op. If no, Terraform determines what kind of change is needed and whether that change can be done in place or requires replacement.

**Phase 3 — Act (the plan output).** Terraform takes the results of the diff and produces the plan: the ordered list of actions it would take. At this stage, nothing has happened yet. No API calls have been made against your infrastructure. The plan is purely a proposal. The proposal is what you read.

When you run `terraform apply` without a saved plan file, Terraform runs all three phases again and then immediately acts on the new plan. When you run `terraform apply tfplan` with a saved plan file, Terraform skips re-running the loop and executes exactly the plan you reviewed. That distinction is the heart of the plan/apply race, which we will get to shortly.

---

### The four change types

Terraform's plan output uses a small set of symbols to describe every proposed change. Understanding each symbol is non-negotiable.

**`+` — Create.** A resource exists in your configuration but not in the current state. Terraform will call the provider's create API to bring it into existence. This is additive. It does not touch anything that already exists. New resources are always displayed in green in a terminal that supports color.

Example plan line:
```
  # aws_s3_bucket.logs will be created
  + resource "aws_s3_bucket" "logs" {
      + bucket = "my-app-logs-prod"
      ...
    }
```

**`~` — Update in place.** A resource exists in both the configuration and the current state, but one or more attributes differ. Terraform will call the provider's update API to change only those attributes, without destroying and recreating the resource. The resource retains the same real-world ID. This is the least disruptive change type. Attribute lines that are changing show the current value crossed out and the new value below (or on the same line with an arrow), while lines that are not changing are often omitted from the output unless you pass `-out` and inspect the full plan file.

Example plan line:
```
  # aws_security_group.web will be updated in-place
  ~ resource "aws_security_group" "web" {
        id     = "sg-0def456"
      ~ name   = "web-old" -> "web-new"
      ...
    }
```

**`-/+` or `+/-` — Replace (Replacement).** A resource exists in both the configuration and the current state, but one or more attributes have changed and those attributes cannot be updated in place — the provider requires that the resource be destroyed and re-created. The `-/+` symbol means destroy first, then create. The `+/-` symbol means create first, then destroy (which is the behavior of `create_before_destroy`, covered in Rung 9). Either way, this is a destructive operation. The existing resource goes away. A new one takes its place. They are not the same resource — the new one will have a different real-world ID, potentially a different IP address, a different ARN, a different creation timestamp. Anything downstream that was pointing at the old resource by ID may break.

Example plan line:
```
  # aws_instance.web must be replaced
-/+ resource "aws_instance" "web" {
      ~ ami           = "ami-0old" -> "ami-0new" # forces replacement
        id            = "i-0abc123"
      ...
    }
```

Note the annotation `# forces replacement` on the attribute that triggered it. Terraform explicitly tells you which argument caused the replacement decision. Read that annotation. It tells you whether the replacement was intentional (you wanted a new AMI) or accidental (you changed a tag format and didn't realize the provider treats that argument as immutable).

**`-` — Destroy.** A resource exists in the current state but not in your configuration. Terraform will call the provider's delete API to remove it from the real world. This is also displayed in red. Seeing a destroy you did not expect is a serious warning sign — it may mean you accidentally deleted a resource block from your configuration, or that a refactor moved a resource to a different address without using `terraform state mv`.

---

### What forces a replacement

Not every attribute change triggers a replacement. The provider documentation for each resource type marks specific arguments as `ForceNew`. `ForceNew` is the provider's signal that the underlying cloud API does not support updating this attribute on an existing resource — it is immutable once set. If you change a `ForceNew` argument, there is no in-place update path. Terraform must destroy the old resource and create a new one.

Common `ForceNew` examples (illustrative, not exhaustive):
- The AMI ID of an EC2 instance. Once a virtual machine is running a given image, the cloud API does not let you swap the base image in place. You need a new machine.
- The availability zone of many resources. Infrastructure pinned to `us-east-1a` cannot be moved to `us-east-1b` without being recreated.
- The name of a resource if the provider uses the name as an immutable identifier. Some providers let you rename resources via update; others require replacement.
- The engine version of a managed database, in certain major-version upgrade scenarios where the provider treats major upgrades as a destroy-and-create operation.

The pattern to watch for: you are changing what looks like a metadata field or a configuration tweak, but the plan output shows `-/+`. That is the provider telling you the change you made is not as small as it looks. Before accepting the plan, ask yourself: what is the impact of this resource being destroyed and recreated? Does anything depend on its ID? Will there be downtime? Is there data on this resource?

---

### Saving a plan with -out and applying that exact file

Here is a scenario that trips up many beginners. You run `terraform plan`, read the output carefully, decide it is safe, walk away to get coffee, come back, and type `terraform apply`. Between your plan and your apply, a colleague pushed a change to the same configuration. The apply re-runs the plan phase against the new configuration. You approved one thing; a different thing was applied.

This is the plan/apply race condition. It is not hypothetical — in any team environment where multiple people share a configuration, this happens.

The fix is the `-out` flag:

```bash
terraform plan -out=tfplan
```

This saves the computed plan to a binary file called `tfplan`. When you then run:

```bash
terraform apply tfplan
```

Terraform does not re-run the plan phase. It executes exactly the plan that was saved in that file. What you reviewed is what gets applied. The contract is honored.

There are two important nuances. First, the saved plan file is a binary artifact, not human-readable text. You cannot open it in a text editor and see the changes. The human-readable output you saw during `terraform plan -out=tfplan` is what you review before saving; the file is what guarantees fidelity on apply. Second, a saved plan file can become stale if the real-world state changes between when you planned and when you apply. Terraform will detect this mismatch during apply and refuse to proceed, asking you to re-plan. This is a safety mechanism, not a bug.

In automated CI/CD pipelines, the pattern is: plan in one step, save to a file, store the file as a pipeline artifact, require a human approval, then apply the saved file in a subsequent step. This is the correct production workflow and it maps directly to what you are learning here.

```mermaid
sequenceDiagram
    participant Eng as Engineer
    participant CI as Colleague
    participant TF as Terraform
    participant State as State File

    Eng->>TF: terraform plan
    TF->>State: read state
    TF-->>Eng: plan looks safe, walks away for coffee
    CI->>TF: pushes a config change
    Eng->>TF: terraform apply (no saved plan)
    TF->>State: read state again
    TF-->>Eng: applies a different plan than reviewed
```
*Without `-out`, the gap between plan and apply lets someone else's change slip in unreviewed.*

---

### destroy as the inverse of apply

`terraform destroy` is shorthand for running an apply where every resource is marked for deletion. It is the inverse of the state you built with apply. Running it will present you with a plan that shows `-` for every resource Terraform manages, and then — after confirmation — will call the delete API for each one.

In isolated development environments (a personal sandbox, a short-lived feature branch environment), destroy is a clean and useful tool. You spin up, you work, you tear down, you pay nothing after the work session ends.

In shared or production environments, `terraform destroy` has a large blast radius. Blast radius is the scope of damage an operation can cause if it goes wrong or is run unintentionally. A destroy in a production environment managed by a shared root module can take down every resource in that module simultaneously. For this reason, many teams apply `prevent_destroy` lifecycle rules to critical resources (covered in Rung 9), and restrict who can run destroy against shared environments.

One subtlety: `terraform destroy` also takes `-target` and `-out` flags. `terraform destroy -target=aws_instance.web` will plan a destroy only for that single resource. This is the same surgical escape hatch as `-target` on plan and apply. The same cautions apply.

---

### -target as a deliberate escape hatch

`-target=<resource_address>` tells Terraform to limit its plan or apply to a single resource (or a module). Everything else is ignored.

This sounds appealing when you are in a hurry: "Just apply this one resource, don't touch anything else." The problem is that Terraform's dependency graph means resources are interdependent. When you apply only part of the graph, the state can end up in an inconsistent intermediate condition — some resources updated, others not, with the dependency relationships between them potentially violated.

`-target` exists for specific legitimate uses: recovering from a partially-failed apply where only certain resources need to be retried; importing a resource (Rung 9); addressing a narrow bug in a provider without triggering a full plan. It is not a shortcut for "I only want to think about this part of my configuration right now."

When you reach for `-target` out of habit or convenience, stop. Ask: why is the full plan doing something I don't want? The answer to that question is almost always "fix the configuration so the full plan is correct," not "use `-target` to hide the parts I don't want to deal with."

---

## The workflow (copy this)

This is the workflow you follow every time. Make it habitual before you build any shortcuts.

**1. Make three deliberate changes.**
In your configuration, write a change that will produce a create, a change that will produce an in-place update, and a change that will produce a replacement. For example:
- Add a new resource block (create).
- Change a tag or description on an existing resource (in-place update, if the provider supports tag updates in place).
- Change a `ForceNew` attribute on a resource — look up the provider docs to find one — such as an AMI ID on an EC2 instance or an availability zone (replacement).

**2. Run the plan and save it.**
```bash
terraform plan -out=tfplan
```
Read the output completely as it scrolls by. Do not proceed until you have read every resource block in the output.

**3. Read every symbol.**
For each resource in the plan output:
- Is it `+` (create)? Confirm you intended this resource to be created.
- Is it `~` (update in place)? Confirm which attributes are changing and why.
- Is it `-/+` or `+/-` (replacement)? Stop. Read the `# forces replacement` annotation. Understand what will be destroyed. Consider the blast radius.
- Is it `-` (destroy)? Stop. Confirm this destroy was intentional.
- Check the summary line at the bottom: `Plan: X to add, Y to change, Z to destroy.` Does the count match your mental model of the three changes you made?

**4. Apply the saved plan.**
```bash
terraform apply tfplan
```
This applies exactly what you reviewed. Confirm the prompt (or note that when a saved plan file is provided, Terraform applies without an interactive confirmation prompt — the review step was when you saved the plan).

**5. Confirm reality matches.**
After the apply completes, run:
```bash
terraform plan
```
A clean `No changes. Your infrastructure matches the configuration.` output confirms that what Terraform applied matches what your configuration declares. If there are remaining differences, something went wrong during the apply or there is drift you did not account for.

---

## Produce the artifact

Copy this checklist into every code review, runbook, or team wiki that governs Terraform changes. Use it before every `terraform apply` in a shared or production environment.

```
## Terraform Plan Review Checklist

### Symbol Legend
- [ ] I understand what `+` means (create — additive, no existing resource touched)
- [ ] I understand what `~` means (update in place — same resource ID, attributes modified)
- [ ] I understand what `-/+` means (replacement — old resource DESTROYED, new one created)
- [ ] I understand what `-` means (destroy — resource removed from real world)

### Replacement Audit
- [ ] I searched the plan for `-/+` and `+/-` symbols
- [ ] For each replacement: I identified the `# forces replacement` attribute
- [ ] For each replacement: I confirmed this destruction is intentional
- [ ] For each replacement: I assessed whether downstream resources depend on the destroyed resource's ID
- [ ] For each replacement: I assessed whether there will be downtime or data loss

### Count Sanity Check
- [ ] The summary line (`Plan: X to add, Y to change, Z to destroy`) matches my mental model
- [ ] Any unexpected destroys are explained and intentional
- [ ] The number of creates and destroys for replacements is consistent (N destroys paired with N creates)

### Save and Apply
- [ ] I ran `terraform plan -out=tfplan` (not just `terraform plan`)
- [ ] I will run `terraform apply tfplan` (not just `terraform apply`)
- [ ] I have stored the plan file as an artifact if this is a CI/CD pipeline

### Post-Apply Verification
- [ ] After apply, I ran `terraform plan` and got `No changes`
- [ ] If there were remaining changes, I documented why and what the next step is
```

---

## Pitfalls

**Pitfall 1: Skimming the plan and approving blindly.**
The plan output for a large configuration can be hundreds of lines. After the tenth time you have applied a plan and it was fine, there is a strong temptation to glance at the summary count and type `yes`. This is how teams accidentally delete databases and terminate load balancers. The plan is not a formality — it is the only moment before apply when a human can catch a mistake.

*The tell:* You are reading the summary line (`Plan: X to add, Y to change, Z to destroy`) but not reading the individual resource blocks above it.

*Fix:* Make it a rule — never approve a plan you haven't read completely. If the plan is too long to read, that is a signal that your root module is too large and should be split (Rung 8), not a reason to skim faster.

---

**Pitfall 2: Not noticing the -/+ replacement symbol.**
A replacement is visually similar to a combined destroy and create in the same block. Beginners often see a resource block in the plan and notice it has many `+` lines (the new resource's attributes being created) and miss the `-/+` or `+/-` at the header of the block.

*The tell:* You apply a plan expecting an in-place update and discover afterward that a resource was destroyed and recreated — possibly causing downtime or losing the original resource's ID.

*Fix:* Before reading the attribute lines inside any resource block, read the header symbol and the resource type/name. The symbol is always on the first line of the block. Search the plan output explicitly for `-/+` before accepting.

---

**Pitfall 3: Planning without -out and applying without the saved file (the race).**
You run `terraform plan`, see a good plan, then run `terraform apply` without specifying the saved plan file. Between those two commands, someone else pushes a change. The apply re-plans and acts on the new, unreviewed configuration.

*The tell:* You are running `terraform plan` and `terraform apply` as separate commands without `-out=tfplan` / `apply tfplan`. In any team context, this is a race condition waiting to happen.

*Fix:* Always use `-out` in team environments. Make it a CI/CD requirement: plan with `-out`, artifact the plan file, gate on approval, apply the file.

---

**Pitfall 4: Using -target as a habit.**
`-target` feels convenient. It is not. When you habitually use `-target` to apply "just the resource I care about," you bypass Terraform's dependency graph, leave the state in an intermediate condition, and create situations where a future full apply sees unexpected changes because previous targeted applies left things inconsistent.

*The tell:* You are reaching for `-target` because the full plan shows changes you "don't want to deal with right now."

*Fix:* Treat `-target` as a break-glass tool. If the full plan is showing changes you don't understand or don't want, the fix is to understand why those changes are in the plan and fix the configuration — not to hide them with `-target`.

---

**Pitfall 5: Running destroy without scoping the blast radius.**
`terraform destroy` in a large shared environment is a very large red button. In a root module that manages fifty or a hundred resources for a shared environment, destroy will try to delete all of them.

*The tell:* You are running `terraform destroy` in a shared environment to clean up a single resource, or you are running it in a production context without verifying what the module manages.

*Fix:* Before running `terraform destroy`, read the plan it produces. Verify the list of resources that will be destroyed. If you only want to remove one resource, use `terraform destroy -target=<address>` — but note this has the same caveats as `-target` generally. For production environments, consider using `prevent_destroy` lifecycle blocks on critical resources so that accidental destroy attempts fail loudly (Rung 9).

---

**Pitfall 6: Assuming every change is in-place.**
Beginners often assume that any configuration change will be applied surgically, modifying the existing resource without disruption. This is only true for attributes the provider marks as updatable. Many attributes are `ForceNew` and require replacement. Checking whether a specific argument is `ForceNew` requires reading the provider documentation for that resource type.

*The tell:* You changed what you thought was a minor attribute (a name, a size, a zone, a version) and the plan shows `-/+` replacement instead of `~` in-place update.

*Fix:* Before making configuration changes on critical resources, check the provider docs for the resource type and identify which arguments are marked as requiring replacement. This is especially important for stateful resources like databases and object storage, where replacement means data loss unless you have a separate backup strategy.

---

## Terms used

- **Refresh**: The first phase of `terraform plan`, in which Terraform calls provider APIs to read the current real-world state of all tracked resources and update its in-memory picture of reality.

- **Plan**: The second and third phases of the plan operation — comparing desired configuration against current state, and producing an ordered list of proposed actions. Also refers to the human-readable output you read before applying.

- **Apply**: The operation that executes the proposed plan, calling provider APIs to create, update, or delete resources. With a saved plan file, apply executes exactly the reviewed plan.

- **Destroy**: An apply operation where every managed resource is marked for deletion. Also used narrowly via `terraform destroy` as a convenience command.

- **Create (`+`)**: A plan action that provisions a new resource that does not yet exist in the current state.

- **Update in place (`~`)**: A plan action that modifies attributes of an existing resource without destroying and recreating it. The resource retains its real-world ID.

- **Replacement (`-/+` or `+/-`)**: A plan action that destroys an existing resource and creates a new one in its place, triggered by a `ForceNew` attribute change. The new resource has a different real-world ID.

- **ForceNew**: A property of a provider resource argument indicating that the argument is immutable once set — changing it requires destroying and recreating the resource rather than updating it in place.

- **Saved plan (`-out`)**: A binary file produced by `terraform plan -out=<filename>` that captures the exact proposed changes. Passing this file to `terraform apply` applies those exact changes without re-running the plan phase.

- **`-target`**: A flag that restricts a plan or apply to a specific resource address or module, bypassing the full dependency graph. Intended for emergency use, not routine workflow.

- **Blast radius**: The scope of infrastructure that could be affected or damaged by a given operation. A destroy on a large shared module has a large blast radius; a targeted update to a single security group rule has a small one.

---

## Going deeper

**Read:**
- The Terraform documentation on the resource lifecycle and the `create_before_destroy` lifecycle meta-argument. Understanding when Terraform chooses `-/+` versus `+/-` ordering will become important when you start managing resources that other resources depend on at the network or identity level.
- The provider documentation for any resource type you are working with, specifically looking for arguments annotated as requiring replacement. The AWS, GCP, and Azure providers all document this in the resource argument reference sections.

**Practice:**
- Intentionally trigger a replacement. Find a `ForceNew` argument on a resource you are using (the AMI ID on an EC2 instance is a reliable example), change it in your configuration, run `terraform plan`, and observe the `-/+` symbol and the `# forces replacement` annotation. Then either apply it to experience the replacement, or revert the change. The goal is to see it in a controlled environment before you encounter it accidentally in a production plan.
- Practice the full `-out` workflow: `terraform plan -out=tfplan`, read the output, then `terraform apply tfplan`. Do this enough times that it becomes muscle memory before you ever touch a shared environment.

**Bridge to Rung 4:**
Everything you have done in this lesson operates on fixed, hardcoded values — a specific AMI ID, a specific instance name, a specific tag value. In the next rung, you will learn to parameterize those values using input variables, outputs, and locals. Instead of changing the configuration text every time you want a different AMI or a different environment name, you will pass those values in — and the plan/apply lifecycle you just learned will operate on whatever values are supplied. The discipline of reading the plan carefully becomes even more important once values are injected at runtime, because the plan is the only place where you see the concrete values that will actually be used.
