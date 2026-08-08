# L10 — IaC Discipline at Scale: Review, CI, and Policy

> **The capstone discipline**: Terraform's real power isn't the CLI — it's the organizational operating model that makes infrastructure changes as reviewable, auditable, and recoverable as application code.

**Tier:** Master  ·  **Lesson handle:** A one-page operating model: PR-to-prod flow with reviewed plan output, gated automated apply, policy checks, state structure, recovery story, and cross-tool principles.

---

## Intuition

Imagine a large hospital where any doctor can walk into an operating room at 2 a.m., pick up a scalpel, and operate solo — no chart pulled, no second sign-off, no protocol checked. They're skilled. They mean well. But without the chart they might be operating on the wrong site. Without the second sign-off they can't catch the dosage error they made because they haven't slept in eighteen hours. Without the protocol, the hand-washing that prevents infection is optional, depending on mood.

An organization running Terraform without discipline is that hospital. The engineers are capable. The tool works. But any sufficiently trusted person can open a terminal, run `terraform apply` directly against production, and within seconds destroy a database, reconfigure a firewall, or change the wrong account entirely. Nobody reviewed the plan. The CI system has no record of it. The state file now reflects a world that diverged from what the code says, and tomorrow's apply will undo something nobody intended to undo.

IaC discipline is the chart, the second sign-off, and the surgical protocol all at once. The chart is the plan output — the exact enumeration of what will change, not just the code diff that describes intent. The second sign-off is the required code reviewer who reads that plan output, not just the HCL, before approving the pull request. And the surgical protocol — no click-ops, policy checks before apply, controlled credentials, never from a laptop against prod — is the hand-washing: an organizational rule that every person holds, not a machine that enforces it automatically.

That last point deserves emphasis before the rest of this lesson. Terraform is a tool. It has no opinions about whether you run it from your laptop at midnight or from a locked-down CI pipeline. The guardrails this lesson describes are disciplines — patterns of human and automated behavior that you choose to build and maintain. They require ongoing agreement from the team. They can be violated at any moment by someone with the right credentials. The value of articulating them explicitly, in a written operating model, is that violations become visible and correctable, and new team members know what the rules are before they accidentally break them.

Let's walk through each piece.

---

## What's actually happening

### Infra changes flow through the same pipeline as application code

The foundational shift that separates disciplined IaC from "scripted click-ops" is treating infrastructure changes exactly like application changes: they live in version control, they move through pull requests, they require review before they can be applied.

This sounds obvious once stated, but it has real implications. It means your Terraform files are not a reference artifact you update after making changes in the console — they are the authoritative description of intended state, and the console is downstream of them. It means a change to a security group rule follows the same path as a change to an API endpoint: branch, PR, review, merge. It means the history of your infrastructure is the history of your Git repository, and you can answer "who changed the VPC CIDR and when" by reading commits.

It also means that work-in-progress infrastructure changes get the same collaboration benefits as work-in-progress code: comments, suggestions, early feedback, CI checks that catch obvious mistakes before a human even looks at it.

The pipeline typically looks like this: an engineer branches from main, makes changes to Terraform configuration, opens a pull request. CI runs automatically on that PR. The PR merges when it passes CI and receives required approvals. The merge triggers an automated apply. Nobody runs `terraform apply` by hand against any shared environment.

```mermaid
flowchart TD
    A[Engineer opens PR] --> B["CI runs terraform plan<br/>(read-only credentials)"]
    B --> C[Plan output posted to PR]
    C --> D{"Reviewer reads code diff<br/>AND plan output"}
    D -->|Policy checks pass<br/>and approved| E[Merge to main]
    D -->|Violation or rejection| A
    E --> F["CI applies the saved plan<br/>(scoped service account)"]
    F --> G[State updated in remote backend]
```
*Merge triggers the apply — no laptop ever touches shared state directly.*

### The plan output is the artifact reviewers approve

Here is the most commonly missed piece of IaC discipline: reviewing the code diff is not sufficient. You must review the plan output.

The reason is that the plan is computed against the current real state of your infrastructure, not against an imaginary starting point. Two changesets that look identical in code can produce completely different plans depending on what Terraform finds in state when it runs. A variable that was changed in a tfvars file six weeks ago but never applied will change the plan for an unrelated PR today. A resource that was manually modified in the console has drifted from state, and the plan will want to bring it back — which may be correct, or may destroy something important.

When you review only the HCL diff, you see what the author intended. When you review the plan output, you see what Terraform will actually do: the exact list of resources to create, the exact attributes that will change, the exact resources that will be replaced (and therefore destroyed). A reviewer who approves a PR without reading the plan output is signing off on intent, not on consequence.

In practice this means CI should run `terraform plan -out=tfplan` and post or archive the human-readable plan output as an artifact that the reviewer can read alongside the code diff. Some teams post it as a PR comment. Some store it in CI artifacts with a link in the PR description. The mechanism matters less than the habit: the reviewer reads the plan before approving.

The saved plan file (`tfplan`) also serves a second purpose: it is what gets applied. When CI eventually runs `terraform apply tfplan`, it applies exactly the plan that was reviewed, not a fresh plan computed at apply time. This closes the window where something could change between review and apply, producing a different outcome than what was approved.

### Apply is gated — triggered by merge, run by automation, never from a laptop against prod

Once the PR is approved and merged, something needs to trigger the apply. That something should be your CI/CD system, not a human at a terminal.

Gated apply means three things:
- **Triggered by an event** (the merge to main, a tag, an explicit manual approval step in the pipeline) rather than by someone deciding to run it.
- **Run by automation** that has the cloud credentials needed for that environment, not by an individual whose credentials are scoped to everything.
- **Never ad-hoc from a developer laptop** against production, staging, or any shared environment.

The credential question matters enormously. When individuals apply from their laptops, the credentials in use are their personal credentials, which typically have broad access (because developers need to be able to do their jobs). When automation applies, you can give the CI service account exactly the permissions needed for that specific repository and that specific environment — no more. You can rotate those credentials on a schedule. You can audit every apply through your cloud provider's access logs tied to a non-human identity.

This is not about distrust of individuals. It is about making the blast radius of a mistake predictable and bounded. A developer whose laptop runs a destructive apply against the wrong environment while they have credentials that span three accounts has a much larger blast radius than a CI service account scoped to exactly one account and one set of permissions.

Manual applies should remain possible — you will need them during incidents, for recovery, for initial bootstrapping before CI exists. But they should be explicitly exceptional: documented, acknowledged, logged. The default path is automated.

### No click-ops as a held discipline

"No click-ops" means: do not create, modify, or delete infrastructure through the cloud console, CLI, or any other mechanism outside of Terraform. Every infrastructure change goes through code.

Why does this matter? Because every out-of-band change becomes tomorrow's drift. When an engineer adds an S3 bucket via the console to unblock themselves during an incident, that bucket now exists in the real world but not in Terraform state. Tomorrow's plan either ignores it (because Terraform doesn't know about it) or, if something else touches the same resource, may try to create a conflicting resource. Eventually someone will notice and try to import it, or it will just sit there as unmanaged infrastructure accumulating configuration drift.

The deeper problem is entropy. One out-of-band change is manageable. Dozens, accumulating over months, from multiple people under pressure, are not. The team loses confidence in the plan output because the plan doesn't reflect everything. Eventually the state of the actual infrastructure and the state of the Terraform code diverge so badly that running a clean plan requires significant archaeology.

No click-ops is a team discipline, not an enforced technical constraint. Cloud providers don't have a way to prevent console access for users who need it for other reasons. The discipline holds because everyone on the team understands why it matters and holds each other accountable. When someone makes a console change in an emergency, the rule is: open a PR to codify it immediately after the emergency is resolved, and import or adjust state to match.

### Policy as code: automated checks before apply

After the plan is produced and before the apply runs, there is a window to run automated policy checks. These checks catch things that human reviewers might miss, things that are tedious to check manually at scale, and things where you want a hard organizational rule rather than a suggestion.

Policy-as-code tools allow you to express rules like:
- "All S3 buckets must have server-side encryption enabled."
- "No security group may allow unrestricted ingress on port 22."
- "All resources must have the tags `team`, `environment`, and `cost-center`."
- "Resources may only be created in the approved regions."
- "Estimated monthly cost increase must not exceed a threshold."

These rules run against the plan output — the same artifact the reviewer approved — and block the apply if any rule is violated. This gives you a layer of guardrails that doesn't depend on a reviewer remembering to check each rule manually.

The value compounds as the team grows. When there are three engineers, tribal knowledge works: everyone knows the tagging convention, everyone knows not to open port 22 to the world. When there are thirty engineers across six teams, tribal knowledge fails. Policy as code is how you encode what the tribe knows into something that runs reliably on every apply.

Policy checks also serve a different function than tests: tests verify that your Terraform produces the configuration you intended; policies verify that what you intend meets the organization's rules. Both are necessary. A plan that does exactly what the author intended can still violate a security policy. Policy checks catch that without requiring the security team to review every PR manually.

### Structuring state to bound blast radius

You covered this in Rung 8, but it bears revisiting at the capstone level because it connects directly to the other disciplines.

Monolithic state — one giant state file for all of your organization's infrastructure — creates catastrophic blast radius. Any apply in that workspace locks the entire state. A corrupted state file affects everything. A mistake in one team's Terraform affects every other team's resources in the same workspace. A runaway `terraform destroy` can delete far more than intended.

The antidote is decomposition: separate state files per environment, per service, per layer. Root module A manages network infrastructure. Root module B manages platform infrastructure (databases, caches, message queues). Root module C manages application infrastructure for each service. They communicate via `terraform_remote_state` or by reading outputs from shared data sources.

When state is decomposed this way, an apply in module C only locks module C's state. A corrupted state file for module C is a serious problem, but it doesn't affect your network configuration. A team working on application infrastructure can apply independently without coordinating with the team managing the VPC.

The right decomposition boundary is: resources that are always changed together, by the same team, at roughly the same cadence, with the same blast radius tolerance, belong in the same state. Everything else belongs in a separate state.

### A written, tested recovery story for lost or corrupted state

Every team running Terraform in production should be able to answer, without hesitation: "If our state file were deleted or corrupted right now, what would we do?"

The answer has to be written down, and it has to have been tested.

Remote backends with versioning enabled (an S3 bucket with versioning, for example) give you the ability to restore a previous version of the state file. This is the first line of defense. Know how to do it, know who has the permissions to do it, and know what "restore to version N" means for the diff between that version and what's actually running.

State backup is necessary but not sufficient. You also need to know what to do if the backup is also wrong, or if the state was correct but the real infrastructure has drifted significantly. In those cases, you may need to recreate state by importing existing resources — exactly the import workflow covered in Rung 9, but under incident conditions, at speed.

Writing the recovery runbook forces you to think through these scenarios before you're in them. Testing the runbook — actually running a simulated state recovery in a non-production environment — reveals gaps before they matter. Knowing the steps, knowing who is responsible for each step, and having practiced the steps are the difference between a recoverable incident and a drawn-out disaster.

### What transfers to other IaC tools — and what doesn't

Terraform is not the only IaC tool. Pulumi expresses infrastructure in general-purpose programming languages. AWS CloudFormation uses JSON or YAML templates. Azure Bicep is specific to Azure. CDK (the Cloud Development Kit) generates CloudFormation from TypeScript or Python. If you work in this field for a decade, you will use multiple tools.

The disciplines from this lesson are almost entirely transferable. The idea that infrastructure changes should move through pull requests, that the rendered/planned output is the artifact reviewers approve, that applies should be automated and gated rather than ad-hoc from laptops, that policy checks should run before apply, that state should be decomposed to bound blast radius, that no click-ops is the rule — none of these are Terraform-specific. They are patterns of organizational behavior around any declarative IaC tool that maintains state.

The declarative mental model transfers. Pulumi and CloudFormation are also declarative: you describe desired state, the tool computes the diff and applies it. Plan-before-apply (Pulumi calls it `pulumi preview`, CloudFormation uses change sets) is universal. Drift detection is a concept that exists in every serious IaC tool. State as the source of truth — though Pulumi calls it the "stack state" and stores it differently — is fundamental to all of them.

What doesn't transfer is the specifics. HCL is Terraform's language; you'll write TypeScript or Python in Pulumi, or YAML in CloudFormation. Terraform's state file format (the JSON structure in `.tfstate`) is specific to Terraform. The exact CLI commands (`terraform init`, `terraform plan`, `terraform apply`) don't exist elsewhere. The provider ecosystem — the specific registry of Terraform providers and their resource schemas — is Terraform-specific, even though Pulumi has its own providers and CloudFormation has its own resource types.

If you ever find yourself having to migrate from Terraform to another tool, the hardest part is rarely the concepts — it's the state migration. The running infrastructure must be imported into the new tool's state tracking, which is a large, careful, resource-by-resource operation. The discipline itself just continues in the new tool, wearing different syntax.

---

## The workflow (copy this)

Use this sequence when building or auditing your organization's Terraform operating model.

**Step 1 — Define the PR-to-applied-prod path explicitly.**

Draw the path on a whiteboard or in a document: branch → PR opened → CI runs plan → plan output attached/commented → PR reviewed (code diff + plan output) → PR approved → merge to main → automated apply triggered → apply runs with controlled credentials → state updated → change is live.

Write down every handoff. Write down who is responsible at each step. Write down what happens if a step fails. This isn't bureaucracy — it's the operating model. If it isn't written, it isn't consistent.

**Step 2 — Wire `terraform plan` into CI for every pull request.**

The plan should run automatically when a PR is opened or updated. It should use credentials that have read access to the relevant cloud resources (so the refresh works and the plan is accurate) but do not necessarily have write access (since this is plan-only). The plan output should be captured and made available to reviewers — as a PR comment, as a CI artifact, as a link in the PR description.

If your CI system can't run plan on every PR for cost or security reasons, you need to solve that problem, not skip the plan. The plan is the artifact. There is no substitute.

The shape of the pipeline, stripped to its essentials:

```yaml
# .github/workflows/terraform.yml
on:
  pull_request:
    paths: ["infra/**"]
  push:
    branches: [main]

jobs:
  plan:
    if: github.event_name == 'pull_request'
    steps:
      - run: terraform init
      - run: terraform plan -out=tfplan
      - run: terraform show -no-color tfplan > plan.txt
      # post plan.txt as a PR comment here

  apply:
    if: github.event_name == 'push' && github.ref == 'refs/heads/main'
    steps:
      - run: terraform init
      - run: terraform apply -auto-approve tfplan
```

**Step 3 — Gate apply on merge with controlled credentials.**

The merge to main should trigger an automated apply, not a manual one. The CI job that runs the apply should use service-account credentials that are:
- Scoped to exactly the permissions needed for that specific root module
- Stored as CI secrets, not in code or in someone's dotfiles
- Rotated on a schedule
- Auditable in your cloud provider's access logs

The apply job should apply the saved plan file from Step 2 where possible, not rerun the plan. If you must rerun the plan at apply time, the window between planning and applying should be as short as possible and the plan output should be shown in the apply job's logs for post-hoc review.

**Step 4 — Add policy-as-code checks in the CI pipeline, before apply.**

Policy checks should run after the plan is produced (they need the plan output to evaluate) and before the apply is triggered. They should be blocking: a policy violation should fail the CI job and prevent the apply.

Start with a small, high-value policy set: mandatory tags, no public S3 buckets, no unrestricted ingress on sensitive ports, approved regions only. Add policies when you find yourself making the same review comment repeatedly — if every PR review includes "you forgot to add the cost-center tag," that's a policy, not a comment.

**Step 5 — Structure state to bound blast radius.**

Audit your current state structure. Ask for each root module:
- If this module's apply went wrong, what is the worst-case blast radius?
- Are there teams or services in this state that could be decoupled into their own state?
- Are resources in this state changed together or independently?

Decompose any monolithic state that locks the entire organization or that co-locates resources from different teams with different change cadences.

**Step 6 — Write and test the state-recovery runbook.**

Write a document that answers: "Our state file for module X is gone. What do we do right now?" It should include:
- How to access versioned state backups in the remote backend
- Who has the permissions to do the restore
- How to verify the restored state is consistent with real infrastructure
- What to do if the backup is also inconsistent
- How to import resources manually if a full import is required
- Who declares the incident resolved

Test the runbook. Pick a non-production module, simulate a state loss (do not delete production state to test this — use a test workspace or a branch), and walk through the recovery steps. Find what's missing. Fix the runbook.

---

## Produce the artifact

The deliverable for this lesson is a one-page operating model for your organization's Terraform practice. It doesn't have to be long — one page means one page. It should be usable as an onboarding reference and as an audit checklist.

```markdown
# Terraform Operating Model

## Flow: PR to Production

1. Engineer branches from main, makes changes, opens PR
2. CI runs `terraform plan` automatically; plan output posted to PR
3. Reviewer reads both the code diff AND the plan output before approving
4. PR requires N approvals (min 1; prod-tier changes: min 2)
5. On merge to main: CI triggers automated apply using saved plan
6. Apply runs as CI service account [name/ARN/service principal here]
7. Apply output logged; state updated in remote backend

## Review Artifact

- Plan output is required for every PR — linked/attached before review
- Reviewers confirm: creates/updates/replacements are all expected
- Any replacement of a stateful resource (database, volume, secret) requires
  explicit acknowledgment in the PR description

## Gated Apply

- No manual `terraform apply` against shared environments except during
  declared incidents (must be logged and codified afterward)
- CI service account credentials: [where stored, how rotated, who has access]
- Apply is blocked if policy checks fail (see below)

## Policy Checks (pre-apply)

- All resources must have tags: [list required tags]
- S3 buckets: no public access blocks disabled
- Security groups: no unrestricted ingress on [list ports]
- Approved regions: [list regions]
- [Add org-specific rules here]

## State Structure

| Module           | What it manages         | Backend location     | Blast radius       |
|------------------|------------------------|----------------------|--------------------|
| network          | VPCs, subnets, peering | [bucket/path]        | network-wide       |
| platform         | DBs, caches, queues    | [bucket/path]        | platform-wide      |
| app/<service>    | per-service infra      | [bucket/path/<svc>]  | one service        |

- State files use versioning (backend config confirms this)
- State locking enabled on all remote backends
- No monolithic state spanning multiple teams

## Recovery Story

If state is lost or corrupted:
1. Declare incident; page [owner/rotation]
2. Restore from versioned backend: [exact command/console steps]
3. Run `terraform plan` to assess drift between restored state and real infra
4. Reconcile any drift using `terraform import` or targeted applies
5. Post-incident: root-cause the loss; confirm backup schedule

Recovery runbook: [link to full runbook doc]
Last tested: [date]

## No Click-Ops Rule

- All infrastructure changes go through Terraform and PR review
- Console/CLI/API changes outside Terraform are prohibited in shared envs
- Exception: incident mitigation — codify and import within 24h of resolution

## What Is Tool-Specific vs. Transferable

Transferable to Pulumi/CloudFormation/CDK:
- PR-gated changes, plan/preview as review artifact
- Automated gated apply, controlled credentials
- Policy-as-code checks pre-apply
- State decomposition to bound blast radius
- No click-ops discipline, recovery runbook

Terraform-specific (will not transfer directly):
- HCL syntax, provider registry, CLI commands
- `.tfstate` file format and state file structure
- Terraform-specific backend configuration
```

---

## Pitfalls

**Pitfall 1: Laptop applies to production**
The tell: someone mentions "I just ran a quick apply from my machine to fix the prod issue" without any audit trail, reviewed plan, or CI record. This is the single most dangerous anti-pattern because it bypasses every guardrail simultaneously.
Fix: Make the default path so easy (open a PR, CI does the rest) that the manual path feels harder. Lock down credentials so personal developer credentials don't have write access to production cloud accounts. When a laptop apply happens during an incident, treat it as a learning opportunity to improve the automated path, not as evidence that the automated path should be abandoned.

**Pitfall 2: Reviewing the code diff but not the plan output**
The tell: a reviewer approves a PR with a comment like "looks good — clean change" without ever linking to or quoting the plan output. The diff looked fine. The plan showed a replacement of the production database instance, which nobody noticed.
Fix: Make the plan output impossible to ignore. Post it as an inline PR comment that the reviewer must scroll past. Add a PR template checklist item: "I have read the plan output and all changes are expected." Train reviewers to be suspicious of any plan they haven't read carefully.

**Pitfall 3: No policy gate, so guardrails are tribal**
The tell: the security or platform team spends significant time reviewing every PR manually for tagging, encryption, region, and security-group rules. The same comments appear repeatedly. Occasionally something slips through.
Fix: Encode the most repetitive, high-stakes review checks as automated policies. If the security team makes the same comment on 80% of PRs, that comment belongs in a policy tool, not in a review thread. Start with the top five most-repeated findings.

**Pitfall 4: One big state file locking the organization**
The tell: an apply in one team's service causes another team's PR to fail because state is locked. Or: a corrupted state file puts every team's infrastructure in question simultaneously. Or: `terraform state list` returns thousands of resources spanning multiple teams and systems.
Fix: Decompose the monolith. It's painful once; the alternative is painful forever. Identify natural seams — network vs. platform vs. per-service — and migrate resources into separate root modules with separate remote backends using `terraform state mv` combined with import.

**Pitfall 5: No tested recovery plan**
The tell: when asked "what would you do if this state file were deleted right now?", the answer is uncertainty — "I think we have versioning enabled... I'd probably open a ticket... maybe we'd have to reimport everything." Nobody has actually tried the recovery steps.
Fix: Write the runbook. Book a two-hour session with the team to run a simulated state loss in a non-production environment. Treat the gaps you find as P1 issues. Repeat the test annually or after significant infrastructure changes.

**Pitfall 6: Assuming the tool enforces discipline that's actually a team rule**
The tell: someone argues that Terraform itself prevents bad practices, that the state file is the guardrail, that CI enforces everything. Then someone bypasses CI by applying directly. Or someone finds that the state locking doesn't actually lock their specific backend configuration because it was set up incorrectly.
Fix: Distinguish clearly between what Terraform enforces mechanically and what the team holds as a discipline. Be honest that most of the operating model described in this lesson is the second kind. Write it down. Onboard new engineers to it explicitly. Review it when something goes wrong.

---

## Terms used

- **Code review**: The process of a human reading a proposed change before it is merged and applied; in IaC, this must include reading the plan output, not just the code diff.

- **CI (continuous integration)**: An automated system that runs checks (including `terraform plan`, tests, and policy checks) on every proposed change, providing a consistent and auditable execution environment.

- **Plan artifact**: The output of `terraform plan`, and optionally the saved plan file produced by `terraform plan -out=<file>`, which represents exactly what Terraform intends to do; the document that reviewers should read and that automated applies should execute.

- **Gated apply**: An automated apply that is triggered by an approved event (a merge, a tag) and blocked until that event occurs and any required checks pass; contrasted with ad-hoc manual applies from a developer's machine.

- **Controlled credentials**: Cloud provider credentials (service account keys, IAM roles, managed identities) that are scoped to minimum required permissions, stored securely in CI secrets, rotated on a schedule, and auditable — never personal developer credentials.

- **No click-ops**: The discipline of making all infrastructure changes through Terraform and version-controlled code rather than through the cloud console, CLI, or any other out-of-band mechanism; violations become drift.

- **Policy as code**: Automated rules expressed in a policy tool that run against the plan output before apply and block the apply if any rule is violated; used to enforce tagging, security, cost, and compliance requirements at scale.

- **Guardrails**: Constraints on what infrastructure changes are allowed; can be automated (policy-as-code checks) or organizational (team disciplines like no click-ops); the distinction between the two matters for understanding which can fail silently.

- **Blast radius**: The scope of infrastructure that can be damaged or disrupted if an apply goes wrong or a state file is lost; bounded by decomposing state into smaller root modules.

- **State recovery**: The process of restoring a lost or corrupted Terraform state file, either from a versioned backup in the remote backend or by re-importing existing resources; should be documented in a written, tested runbook before it is needed.

- **Transferable principles**: The practices from Terraform's operating model — PR-gated changes, plan-as-review-artifact, gated automated apply, policy checks, state decomposition, no click-ops — that carry to other IaC tools (Pulumi, CloudFormation, CDK) because they are about organizational behavior, not the specific tool.

- **Pulumi / CloudFormation**: IaC tools that are alternatives to Terraform; Pulumi uses general-purpose programming languages (TypeScript, Python, Go) to describe infrastructure; CloudFormation uses AWS-specific YAML or JSON templates; both share the declarative desired-state model and the plan-before-apply concept, though with different syntax and tooling.

---

## Going deeper

**Read:**
- The Terraform documentation on CI/CD integration describes patterns for running plan and apply in common CI systems. Read the section on using saved plan files to ensure apply executes exactly the reviewed plan.
- Policy-as-code tooling documentation — look for tools that integrate with the Terraform plan output and can be inserted as a CI step. Understand the difference between advisory (warn but don't block) and mandatory (block on violation) policies.
- Your cloud provider's documentation on service accounts and least-privilege IAM roles for CI workloads. Understanding what permissions are actually required for a given Terraform root module is the precondition for controlled credentials.

**Practice:**
- Take a small Terraform project (even a toy project from earlier rungs) and wire it into a CI pipeline: plan on PR, apply on merge. Use a remote backend with locking. Observe what happens when you open a PR and read the plan output in the CI logs.
- Write three policy rules for your project. Run them against a plan output. Intentionally violate one and confirm the check catches it.
- Simulate a state recovery: copy your state file to a backup, delete it from the backend, and walk through restoring it. Note every step that required a decision and add it to a runbook.

**Bridge — revisit Rung 1 with this lens:**
You started at Rung 1 by learning what IaC is: infrastructure as version-controlled text, with an init/plan/apply/destroy loop. Every subsequent rung has added a layer that serves this final operating model. Providers and resources (Rung 2) are the vocabulary. The plan lifecycle (Rung 3) is the safety contract that makes reviewed-plan-as-artifact possible. Variables and outputs (Rung 4) are how modules communicate safely. State (Rung 5) is what makes plan accurate and drift detectable. Remote state and locking (Rung 6) are what make shared environments safe. Modules (Rung 7) are what make code reviewable at the right level of abstraction. Workspaces and composition (Rung 8) are what bound blast radius. Drift, import, and lifecycle (Rung 9) are what handle the gap between intent and reality.

The operating model at Rung 10 is not a new set of techniques layered on top. It is the reason every previous rung exists. Plan-before-apply is worth having because it is the review artifact. Remote state exists so that the authoritative record of infrastructure is not on one engineer's laptop. Modules exist so that a PR diff is readable. Drift detection exists so that no click-ops violations surface quickly. Revisit Rung 1 now and you'll see the entire ladder as a single coherent argument: infrastructure should be managed with the same rigor, auditability, and collaborative discipline as the application code it supports. Terraform is one implementation of that argument. The argument itself is what you carry forward.
