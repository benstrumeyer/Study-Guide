# Terraform — Infrastructure as Code — Dictionary

Every term used across the ten-rung ladder, defined in plain English and listed roughly alphabetically.

---

- **Access control**: The policy layer that determines which humans or machines are allowed to read or write the state file and run Terraform operations. Because the state file contains sensitive values such as database passwords and resource IDs, access control is a first-class security concern rather than an afterthought.

- **Argument**: A key-value pair written inside a block that configures a specific property of that block. For example, `region = "us-east-1"` is an argument inside a `provider` block. Arguments are the primary way you tell Terraform what you want.

- **Attribute**: A value that a resource exposes after it is created or planned — either one you set as an argument or one Terraform receives back from the provider (such as an auto-assigned ID or IP address). You reference attributes using dot notation (`resource_type.resource_name.attribute_name`) to wire resources together.

- **Authoritative state**: The principle that Terraform's state file is the single source of truth about what infrastructure Terraform manages. If the state says a resource exists with a particular ID, Terraform trusts that over any cached memory or stale config until a refresh says otherwise.

- **Backend migration**: The process of moving a state file from one backend to another — for example, from local disk to an S3 bucket — by reconfiguring the `backend` block and running `terraform init -migrate-state`. Done correctly, the state data is preserved and no resources are recreated.

- **Blast radius**: The maximum scope of damage that can result from a single `terraform apply`. A large, monolithic configuration that manages hundreds of resources in one state file has a large blast radius; splitting infrastructure into smaller, independently managed stacks reduces it.

- **Block**: The fundamental structural unit in HCL. A block has a type keyword, optional labels, and a body enclosed in curly braces (`{ }`). `resource`, `variable`, `output`, `provider`, and `module` are all block types.

- **Cached attributes**: Values that Terraform stores in the state file the last time it successfully applied. These let Terraform compute a plan without calling the provider API for every attribute, but they can become stale if something changes out of band.

- **Child module**: Any module that is called by another module. From the child's perspective it receives inputs via variables, does its work, and exposes results via outputs — it has no knowledge of where it is called from.

- **CI (continuous integration)**: An automated pipeline that runs on every pull request or merge. In a Terraform workflow, CI typically runs `terraform fmt`, `terraform validate`, and `terraform plan`, and posts the plan output as a pull-request comment so reviewers can see exactly what will change before approving.

- **CLI workspace**: A named slot inside a single backend that holds its own state file. Running `terraform workspace new staging` creates a separate state for the staging environment without duplicating configuration files. Not to be confused with Terraform Cloud workspaces, which are a broader concept.

- **Code review**: The practice of having at least one other engineer read and approve a Terraform change before it is applied. In IaC, code review is the primary gate for catching accidental deletions, blast-radius violations, and policy breaches before they reach production.

- **Codify**: To take infrastructure that was created manually (through a cloud console or CLI) and write equivalent Terraform configuration for it, then import the real resource into state so Terraform can manage it going forward.

- **Composition**: The architectural pattern of breaking a large Terraform footprint into multiple smaller root modules (layers) that each own a distinct slice of infrastructure and share outputs through `terraform_remote_state` data sources or similar mechanisms. Composition bounds blast radius and enables independent deployment cadences.

- **Concurrent apply**: Two or more `terraform apply` operations running against the same state at the same time. Without state locking, concurrent applies can corrupt state by racing to write conflicting updates; remote backends with locking prevent this.

- **count**: A meta-argument on a resource or module block that accepts a whole number. Terraform creates that many instances, addressed by index (`resource_type.name[0]`, `[1]`, …). Simple but brittle when items are inserted or removed because indexes shift.

- **create_before_destroy**: A `lifecycle` argument that reverses the default replacement order: Terraform creates the new resource first, then destroys the old one. Useful for resources like load-balancer target groups where a brief overlap is safer than a gap.

- **Create**: The plan action that represents a new resource being provisioned. Shown as `+` in plan output. A create action adds a new entry to state and calls the provider's create API.

- **Declarative**: A style of describing infrastructure by stating the desired end state rather than the sequence of steps to reach it. You write "I want a bucket with these properties" and Terraform figures out the API calls. Contrast with imperative.

- **Default**: The fallback value a variable takes when the caller does not supply one. A variable with a `default` is optional; a variable without one is required and will cause `terraform plan` to error or prompt if not provided.

- **depends_on**: An explicit meta-argument that forces Terraform to wait for one resource or module to finish before acting on another, even when no attribute reference creates an implicit dependency. Use sparingly — implicit dependencies are preferred because they are self-documenting.

- **Directory-per-environment**: A layout strategy where `environments/dev/`, `environments/staging/`, and `environments/prod/` each contain their own root module with their own state. Provides strong isolation at the cost of some duplication; compared to CLI workspaces, it is harder to drift on structure but easier to manage large config differences between environments.

- **Divergence**: See *Drift*.

- **Drift**: A discrepancy between what the state file (and configuration) says should exist and what is actually running in the cloud. Drift happens when someone makes a manual change outside Terraform. Running `terraform plan` detects drift because it refreshes real resource state and diffs it against config.

- **Encryption at rest**: The practice of storing the state file in an encrypted form on disk or in cloud storage so that sensitive values (passwords, keys) are not readable by anyone with raw filesystem or bucket access. Most remote backends support encryption at rest; local state does not encrypt by default.

- **Environment isolation**: The guarantee that an apply in one environment (dev) cannot modify, read, or accidentally destroy infrastructure in another (prod). Isolation can be achieved through separate state files, separate cloud accounts, or separate IAM roles, and is a key goal of multi-environment architecture.

- **Environment variable (TF_VAR_)**: A shell environment variable prefixed with `TF_VAR_` that sets the value of the Terraform input variable with the matching name. For example, `TF_VAR_region=us-west-2` sets the `region` variable. This is the standard way CI pipelines inject secrets without writing them to files.

- **for_each**: A meta-argument on a resource or module block that accepts a map or set. Terraform creates one instance per key, addressed by key (`resource_type.name["key"]`). More stable than `count` because adding or removing items does not shift the addresses of unrelated instances.

- **ForceNew**: A provider-level annotation on a resource attribute indicating that any change to that attribute requires destroying the existing resource and creating a new one. Terraform surfaces this as a replacement action in the plan. You cannot override ForceNew through configuration; it is determined by the provider author.

- **Gated apply**: An apply that can only proceed after an explicit human or automated approval of the plan. In CI systems this is typically implemented as a required status check or a manual approval step that uses the saved plan file so the approved diff matches what actually runs.

- **Git ref / version pin**: A pointer to a specific commit, tag, or branch in a Git repository used as a module source. Pinning to a tag (`?ref=v1.2.0`) gives reproducible builds; using a branch (`?ref=main`) tracks the latest but risks unexpected changes. Version pins are the module equivalent of provider version constraints.

- **Guardrails**: Automated checks — implemented as policy rules, CI steps, or provider-level constraints — that prevent Terraform from making changes that violate organizational standards. Examples include blocking internet-exposed S3 buckets or requiring encryption on all storage volumes.

- **HCL (HashiCorp Configuration Language)**: The human-readable configuration language Terraform uses. HCL blends JSON-like structure with expressions, references, and built-in functions. It is designed to be writable by hand, diffable in version control, and parseable by tools.

- **Implicit dependency**: A dependency between two resources that Terraform infers automatically because one resource's argument references another resource's attribute. Terraform uses these references to build the dependency graph and determine the correct order of operations without you needing to specify `depends_on`.

- **Imperative**: A style of infrastructure management where you write step-by-step instructions ("call CreateBucket, then call PutBucketPolicy"). Imperative tools require you to reason about current state and desired transitions; declarative tools like Terraform handle that reasoning for you.

- **Import block**: A declarative way (introduced in Terraform 1.5) to bring an existing real-world resource under Terraform management by writing an `import` block in configuration and running `terraform plan`/`apply`. It replaces the older `terraform import` command for most use cases.

- **Index churn / renumbering**: The problem that occurs with `count`-based resources when an item is removed from the middle of a list: every resource after it gets a new index, causing Terraform to plan unnecessary destroy-and-recreate operations. `for_each` avoids this by using stable string keys.

- **Infrastructure as Code (IaC)**: The practice of managing and provisioning infrastructure — servers, databases, networks, DNS records — through machine-readable configuration files stored in version control, rather than through manual processes or one-off scripts. IaC makes infrastructure auditable, repeatable, and reviewable.

- **Input variable**: A typed parameter declared with a `variable` block that allows callers to pass values into a root module or child module. Variables are the primary mechanism for making configurations reusable and environment-specific without duplicating code.

- **Layer**: A self-contained Terraform root module that manages one logical concern (networking, databases, application servers) and publishes its outputs for other layers to consume. Layered architecture limits blast radius and allows teams to own and deploy their layer independently.

- **lifecycle**: A special nested block inside a resource block that controls how Terraform creates, updates, and destroys that resource. The four recognized arguments are `create_before_destroy`, `prevent_destroy`, `ignore_changes`, and `replace_triggered_by`.

- **Locals**: Named intermediate values declared in a `locals` block that are derived from variables, resource attributes, or expressions. Locals reduce repetition and make configuration easier to read, but unlike variables they cannot be overridden by the caller.

- **Lock**: A short-lived claim that a remote backend grants to the Terraform process that is actively running a plan or apply. The lock prevents other processes from writing to the same state file concurrently. It is released automatically when the operation completes.

- **Meta-argument**: An argument recognized by Terraform itself rather than by a specific provider — `count`, `for_each`, `depends_on`, `provider`, and `lifecycle` are the core meta-arguments. Meta-arguments control how Terraform manages a resource at the framework level.

- **Module**: A reusable, self-contained collection of Terraform configuration files in a directory. Modules accept inputs via variables and produce outputs. They are the primary unit of abstraction and code reuse in Terraform.

- **Module registry**: A versioned catalog of published modules, the most well-known being the public Terraform Registry at registry.terraform.io. Modules sourced from a registry can be pinned to a specific version string, enabling reproducible and auditable infrastructure.

- **Module source**: The string in a `module` block's `source` argument that tells Terraform where to find the module's files — a registry path, a local filesystem path, a Git URL, or other supported schemes.

- **Monolithic state**: A design where a single state file tracks all resources for a large system or all environments. Monolithic state increases blast radius, slows plans (more API calls), and creates contention among teams. Breaking it up is a common scaling step.

- **No click-ops**: The discipline of never making manual changes to infrastructure through a cloud console or CLI when that infrastructure is managed by Terraform. Click-ops causes drift and undermines the reliability of plan output as a prediction of what will change.

- **null_resource / terraform_data**: Placeholder resources that hold no real infrastructure but allow you to attach `provisioner` blocks, trigger re-runs via `triggers`, or sequence side effects in the Terraform graph. `terraform_data` is the current, provider-free successor to the older `null_resource`.

- **Out-of-band change**: Any modification to a managed resource made outside Terraform — through a cloud console, CLI, or another automation tool. Out-of-band changes cause drift and may be silently overwritten, preserved, or flagged on the next apply depending on the resource and lifecycle settings.

- **Output**: A value declared with an `output` block that Terraform prints after a successful apply and stores in state. Root module outputs are visible to operators; child module outputs can be referenced by the parent module; remote state outputs can be consumed by other root modules.

- **Plan artifact**: The binary file produced by `terraform plan -out=<file>`. It records the exact set of changes Terraform will make. Passing this file to `terraform apply` guarantees the apply executes precisely the reviewed plan, preventing surprises from configuration or state changes between plan and apply time.

- **Policy as code**: The practice of encoding organizational rules about infrastructure — "no public S3 buckets", "all VMs must have a cost-center tag" — as machine-executable policy definitions. Tools like OPA (Open Policy Agent) and Sentinel evaluate these rules against the Terraform plan and block non-compliant applies.

- **prevent_destroy**: A `lifecycle` argument that causes `terraform plan` to error if any configuration change would result in destroying the annotated resource. A safety net for stateful resources like databases where accidental deletion would be catastrophic.

- **Provider**: A plugin that teaches Terraform how to manage a family of resources — AWS, Azure, GitHub, Datadog, etc. Providers authenticate to an API, translate resource declarations into API calls, and return the real-world attributes back to Terraform.

- **Provider lock file**: The `.terraform.lock.hcl` file that Terraform writes when you run `terraform init`. It records the exact version and cryptographic hash of each provider downloaded, ensuring every teammate and every CI run uses the same provider binary. Commit this file to version control.

- **Pulumi / CloudFormation**: Alternative IaC tools that solve the same broad problem as Terraform. Pulumi uses general-purpose programming languages (TypeScript, Python, Go) instead of a DSL; AWS CloudFormation is AWS-native and uses JSON or YAML. Core IaC principles — declarative desired state, drift detection, review-gated changes — transfer across all three tools.

- **Real resource ID**: The identifier assigned by the cloud provider to a resource after it is created — an AWS ARN, a GCP resource name, an Azure resource ID. Terraform stores this ID in state so it can find and manage the resource on future operations.

- **Refactor**: In Terraform, a structural change to configuration that does not change real infrastructure — renaming a resource block, moving a resource into a module, splitting a file — but which would cause Terraform to destroy and recreate resources if state is not updated to match. Use `terraform state mv` or `moved` blocks to refactor safely.

- **Refresh**: The step at the start of `terraform plan` where Terraform calls the provider API to fetch the current real-world state of each resource in state. The result is compared to the configuration to compute the diff. You can skip refresh with `-refresh=false` but risk planning against stale data.

- **Remote backend**: A backend configuration that stores state remotely — in an S3 bucket, a GCS bucket, Terraform Cloud, or similar — rather than on the local filesystem. Remote backends enable state sharing, locking, encryption, and access control for teams.

- **Replacement**: A plan action where Terraform must destroy an existing resource and create a new one to satisfy a configuration change. Shown as `-/+` in plan output. Replacement is triggered when a changed attribute is annotated ForceNew by the provider.

- **required_providers**: A block inside `terraform {}` that declares which providers a configuration needs, along with their source addresses and version constraints. It is the authoritative list of provider dependencies for the module.

- **Resource**: The fundamental building block of Terraform configuration — a declaration of a single piece of managed infrastructure, such as an EC2 instance, an S3 bucket, or a DNS record. Each resource has a type, a name, and a set of arguments.

- **Resource address**: The unique identifier Terraform uses internally to refer to a resource instance — for example `aws_instance.web` or `module.networking.aws_subnet.public[0]`. Addresses appear in plan output, state commands, and `-target` flags.

- **Revert**: To restore infrastructure to a previously known good state after a bad apply. In Terraform, revert means changing the configuration back to the earlier definition and applying again — there is no built-in undo button, which is why saved plan files, code review, and version control are important.

- **Root module**: The directory from which you run `terraform plan` and `terraform apply`. All `.tf` files in that directory form the root module. It is the entry point of a Terraform execution and calls zero or more child modules.

- **Saved plan (-out)**: See *Plan artifact*.

- **Sensitive**: A `variable` or `output` argument that tells Terraform to redact the value in CLI output and plan display. Sensitive does not encrypt the value in state — it is stored in plaintext there — and does not prevent it from being used in resource arguments.

- **State file**: The JSON file (typically `terraform.tfstate`) where Terraform records the mapping between your configuration's resource addresses and the real-world resource IDs and attributes. The state file is what allows Terraform to know what already exists and what needs to change.

- **State locking**: See *Lock*.

- **State recovery**: The process of restoring or repairing a state file after corruption, accidental deletion, or a failed operation. Best practice is to keep versioned backups of state (most remote backends provide this automatically) so recovery means restoring a previous version rather than reverse-engineering reality.

- **Stuck lock**: A lock that was not released because the Terraform process that held it crashed or was killed. A stuck lock prevents all future plans and applies. You can remove it with `terraform force-unlock <lock-id>` after verifying no other apply is actually running.

- **terraform apply**: The command that executes the changes described in a plan, calling provider APIs to create, update, or destroy resources, and updating the state file with the results. If run without a saved plan file, it implicitly runs a plan first and asks for confirmation.

- **terraform destroy**: The command that plans and applies the destruction of all resources tracked in the current state. Equivalent to removing all resources from configuration and running apply. Used for tearing down ephemeral environments; dangerous in production.

- **terraform import**: The older CLI command for bringing an existing real resource under Terraform management by providing a resource address and a provider-specific resource ID. It writes the resource ID into state but does not generate configuration; you must write the matching config yourself. Largely superseded by the declarative `import` block.

- **terraform init**: The command that prepares a working directory: downloads the providers declared in `required_providers`, initializes the backend, and installs any modules. Must be run before plan or apply in a fresh directory or after changing provider/backend configuration.

- **terraform plan**: The command that computes and displays what changes Terraform would make to reach the desired state without making any actual changes. The plan output is the primary communication artifact between infrastructure authors and reviewers.

- **terraform state list**: A command that prints the resource addresses of every resource instance tracked in the current state file. Useful for getting a quick inventory or for finding the exact address to pass to other state subcommands.

- **terraform state mv**: A command that renames a resource address in the state file without touching real infrastructure. Used to reconcile state after refactoring configuration — renaming a resource block or moving one into a module — so Terraform does not plan a destroy-and-recreate.

- **terraform state rm**: A command that removes a resource entry from the state file without destroying the real resource. After removal, Terraform no longer manages that resource; subsequent plans will not reference it. Used to hand off a resource to manual management or to another configuration.

- **terraform state show**: A command that prints the full set of cached attributes for a single resource instance. Useful for inspecting what Terraform knows about a resource without querying the provider API.

- **terraform_remote_state**: A data source that reads the outputs of another root module's remote state. This is the standard way for one Terraform stack to consume the stable IDs published by another — for example, an application stack reading the VPC ID produced by a networking stack.

- **tfvars**: Files with a `.tfvars` or `.tfvars.json` extension that supply variable values. Terraform automatically loads `terraform.tfvars` and any `*.auto.tfvars` files; other files must be passed with `-var-file`. A common pattern is one tfvars file per environment.

- **Transferable principles**: The insight that core IaC disciplines — declarative desired state, plan-before-apply, review gates, drift detection, policy as code — are tool-agnostic. Engineers who internalize them in Terraform can apply the same mental model when working with Pulumi, CloudFormation, or future tools.

- **Type constraint**: The `type` argument in a variable declaration that restricts what kind of value the variable can accept — `string`, `number`, `bool`, `list(string)`, `map(any)`, `object({…})`, etc. Type constraints catch caller mistakes early, at plan time, rather than in obscure provider errors.

- **Update in place**: A plan action where Terraform can change a resource's configuration by calling the provider's update API without destroying and recreating the resource. Shown as `~` in plan output. The most benign kind of change.

- **Validation**: A custom `validation` block inside a `variable` declaration that defines a condition and error message. Validation runs before the plan proceeds and gives callers immediate, human-readable feedback when they pass an invalid value.

- **Variable precedence**: The order in which Terraform resolves competing sources of a variable's value, from lowest to highest: default in the variable block, `terraform.tfvars`, `*.auto.tfvars` (alphabetical), `-var-file` flags (in order), `-var` flags, and `TF_VAR_` environment variables. Later sources override earlier ones.

- **Version constraint**: A string expression in `required_providers` (or a module `version` argument) that restricts which versions of a provider or module are acceptable — for example `>= 4.0, < 5.0`. Constraints let you accept patch releases automatically while blocking breaking major-version upgrades.
