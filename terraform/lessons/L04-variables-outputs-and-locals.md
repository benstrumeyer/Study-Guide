# Lesson 4 — Variables, Outputs, and Locals

> **The interface layer**: Input variables, locals, and outputs are how a Terraform configuration separates "what changes per environment" from "what stays the same" — and how it communicates results to the outside world.

**Tier:** Novice  ·  **Lesson handle:** A configuration with typed/validated variables, a locals-computed naming convention, an output, and a demonstrated precedence override.

---

## Intuition

Imagine a large industrial machine — a bread factory, say. The machine itself is fixed: conveyor belts, ovens, kneading arms, timers. But on the front panel there are a row of dials. One sets the baking temperature. One sets the loaf size. One controls how long the second rise takes. You do not reach inside the machine and rewire the oven every time you want to change the temperature. You turn the dial. The internals stay stable; only the inputs change.

That is what **input variables** are in Terraform. The machine — your resource blocks, your provider config, your dependency graph — stays the same. The dials on the front panel are the `variable` blocks. When you hand this configuration to a colleague and say "here, use this to build a staging environment," they do not need to read the wiring. They just turn the dials.

Now look deeper into the machine. Behind the front panel, there are gears. Nobody outside the machine ever touches those gears directly — they are intermediate mechanisms. A gear might take the dial value for "loaf size" and compute the correct drum rotation speed, then pass that derived value forward to three separate mechanisms. The gear computes once, and every mechanism that depends on it reads from the same gear. If you changed the loaf size dial, you would only update the gear logic in one place, and every downstream mechanism would automatically pick up the new value.

That is what **locals** are. They are gears: intermediate computed values, derived once, referenced everywhere. They exist entirely inside the configuration. No one outside can set them or read them. They are your place to write `"${var.environment}-${var.project}-${var.region}"` once and then use `local.name_prefix` in a dozen resource names without repeating the expression.

Finally, on the other side of the machine — the output side — there is a **readout panel**. It shows you the results after the machine has run: the IP address it provisioned, the DNS name it registered, the ARN of the IAM role it created. These are the outputs. They tell you, the operator, what happened. They also allow a second, downstream machine to consume those values — one configuration can read the outputs of another.

Some of those readout displays have frosted glass over them. You can tell a display exists, you can see its label — "database password" — but you cannot read the value through the glass. That is what `sensitive = true` does on an output. The value is masked in the terminal. It does not appear in `terraform output` in the clear. It does not appear in plan logs.

But here is the part that fools almost everyone: **the frosted glass is only on the readout panel**. The value is still flowing through every gear and wire inside the machine. And most importantly, it is written in full, in plaintext, inside the state file. The glass is a display filter, not a vault. If you need the actual secret to be safe, you need to protect the state file — and that is the subject of the next rung.

---

## What's actually happening

### Input variables: type, default, description, validation

When Terraform evaluates your configuration, it builds a variable table at the very start. Every `variable` block you declare contributes one row to that table. The value in that row is resolved from external sources (more on precedence shortly). Only after the variable table is finalized does Terraform begin evaluating resource blocks.

A bare variable block looks like this:

```hcl
variable "environment" {
  description = "Deployment environment: dev, staging, or prod."
  type        = string
  default     = "dev"
}
```

Each argument serves a distinct purpose:

**`type`** is a constraint, not just documentation. When Terraform reads a value from a tfvars file, an environment variable, or a `-var` flag, it attempts to convert that value to the declared type. If conversion fails, Terraform stops before it touches any infrastructure. You do not get an apply that half-succeeds because an integer was passed where a string was expected. The available primitive types are `string`, `number`, and `bool`. You can compose these into collections with `list(string)`, `map(number)`, `set(string)`, and into structured objects with `object({ ... })` and `tuple([...])`. Leaving the type off entirely (`type = any`) is legal but forfeits all protection — the variable will accept anything, silently.

**`default`** makes the variable optional. If a value is not supplied from any external source, Terraform uses the default. If there is no default, the variable is required — omitting a value for it causes an error. The default must be a literal value; it cannot reference other variables or locals, because those are not yet evaluated.

**`description`** is read by humans and by tooling. `terraform-docs`, CI dashboards, and registry pages surface descriptions. A description that says "The environment name" is useless. A description that says "Deployment environment. Used as a prefix in all resource names. Accepted values: dev, staging, prod." saves a future engineer ten minutes of archaeology.

**`validation`** is the part most beginners skip, and it is the part that pays the most dividends. A validation block lets you express a constraint that the type system cannot — not just "this must be a string" but "this string must be one of these three values." The block contains a `condition` (any expression that returns a bool) and an `error_message` (a string shown to the user when the condition is false):

```hcl
variable "environment" {
  description = "Deployment environment: dev, staging, or prod."
  type        = string
  default     = "dev"

  validation {
    condition     = contains(["dev", "staging", "prod"], var.environment)
    error_message = "environment must be one of: dev, staging, prod."
  }
}
```

Why does this matter? Because without validation, a typo like `"Dev"` or `"production"` will sail through the variable stage and fail later — maybe during a resource creation, maybe at a naming collision, maybe as an API error from the cloud provider that references an obscure resource several levels deep in the apply. With validation, the failure happens at the earliest possible moment, with a message you wrote, before any resource is touched. That is the deal: validate early, fail cheap.

You can have multiple validation blocks on a single variable, each testing a different condition.

### Locals: derived intermediate values

A `locals` block (note: the block type is `locals`, plural, but you reference individual values as `local.name`, singular) lets you compute values once and reuse them many times. The classic use case is a naming convention:

```hcl
locals {
  name_prefix    = "${var.project}-${var.environment}-${var.region}"
  common_tags    = {
    Project     = var.project
    Environment = var.environment
    ManagedBy   = "terraform"
  }
}
```

Now instead of writing `"${var.project}-${var.environment}-${var.region}"` in forty resource `name` arguments and four module calls, you write `local.name_prefix`. When the naming convention changes — say, the team decides region should come before environment — you change it in one place. The expression is evaluated once per plan/apply run. There is no caching concern; Terraform is not a general-purpose programming language, and locals are not memoized across runs. They are simply an evaluation shortcut within a single run.

Locals can reference other locals. The order of evaluation is determined by Terraform's dependency graph, just like resources. If `local.full_name` references `local.name_prefix`, Terraform evaluates `local.name_prefix` first. Circular references between locals are caught as errors at parse time.

Locals cannot be overridden from outside. There is no `-local` flag, no environment variable for locals, no tfvars entry. They are entirely internal. This is by design — locals are meant to be the stable, shared logic inside the configuration, not a dial you expose to callers.

One thing to watch: locals can become a hiding place for complexity. If you find yourself with a locals block containing ten nested function calls that output a value nobody can trace without an hour of debugging, that is a code smell. Locals should clarify, not obscure. If a local's value is not obvious from its expression, add a comment.

### Outputs: exposing results to humans and to other configurations

An `output` block declares a value that Terraform will display after a successful apply and store in state. The minimal form is:

```hcl
output "instance_public_ip" {
  description = "The public IP address of the web server."
  value       = aws_instance.web.public_ip
}
```

After `terraform apply` completes, Terraform prints all outputs. You can retrieve them later with `terraform output` or `terraform output -json`. The values are also stored in state, which allows other configurations to read them via a `terraform_remote_state` data source (a topic covered in Rung 6).

Outputs serve two audiences:

**Humans**: after a fresh apply, you typically need some piece of information to proceed — the load balancer DNS name to configure your application, the database endpoint to put in a config file, the IP to hand to another team. Outputs surface that information without requiring anyone to dig through the state file or the cloud console.

**Other Terraform configurations**: a "platform" configuration might create a VPC and output the subnet IDs. An "application" configuration can consume those IDs via `terraform_remote_state`. Outputs are the contract between configurations.

The `description` on an output is as important as on a variable. Write what the value is and what it is for, not just what it contains.

### Variable source precedence

When you run `terraform plan` or `terraform apply`, Terraform needs to resolve every variable to exactly one value. Multiple sources can supply a value for the same variable, and Terraform has a strict precedence order for breaking ties. From lowest to highest priority:

1. **`default` in the variable block** — the fallback when nothing else provides a value.
2. **A `terraform.tfvars` file** (or `*.auto.tfvars` files, loaded in lexicographic order) — automatically loaded variable definition files in the working directory.
3. **Files passed with `-var-file=<filename>`** — explicit tfvars files, in the order they appear on the command line.
4. **Environment variables prefixed with `TF_VAR_`** — for example, `TF_VAR_environment=prod` sets the `environment` variable. The name is case-sensitive and must match the variable name exactly.
5. **`-var` flags on the command line** — the highest priority source; overrides everything else.

This precedence is qualitative and worth internalizing rather than memorizing mechanically. The mental model is: the closer to the invocation point, the higher the priority. A `default` is baked into the configuration and is the furthest from the operator. A `-var` flag is typed right at the moment of invocation and is the closest. Environment variables sit in between — they are set in the shell that runs Terraform, which makes them useful for CI systems that inject secrets via environment.

The practical importance of this order is debugging. When a variable has an unexpected value during an apply, you trace it backward through the precedence chain: Was there a `-var` flag in the command? Was `TF_VAR_` set in the environment? Is there an auto-loaded tfvars file overriding the default? The precedence order tells you where to look.

A note on `terraform.tfvars` vs environment-specific tfvars: many teams use files like `dev.tfvars`, `staging.tfvars`, and `prod.tfvars`, and pass the correct one explicitly with `-var-file`. The `terraform.tfvars` file is auto-loaded, which is convenient for local development but can be surprising — if a colleague checks out your repository and runs apply, they pick up your local `terraform.tfvars` values without realizing it. Being explicit about tfvars files in your CI invocations is safer.

### sensitive: display filter, not encryption

Marking a variable or output `sensitive = true` tells Terraform to redact its value from CLI output and plan summaries. In a plan, the value appears as `(sensitive value)`. In an output, `terraform output` will refuse to display it in plain text without the `-json` flag (and even then, the caller receives the raw value and must handle it carefully).

What `sensitive` does not do:

- It does not encrypt the value in the state file. The state file contains the value in plaintext.
- It does not prevent the value from appearing in provider API calls. If a `sensitive` variable is passed to a resource argument, the provider sends it to the cloud API in the clear.
- It does not prevent the value from appearing in logs if a provider or provisioner prints it.
- It does not propagate automatically. If a `sensitive` variable is used inside a `locals` value, that local is automatically tainted sensitive by Terraform (it will be redacted). But once you pass it into a resource argument, the resource attribute may or may not inherit the sensitivity flag depending on the provider's configuration schema.

The purpose of `sensitive` is to prevent accidental exposure in terminal output, CI logs, and plan artifacts that are shared or stored. It is a guardrail against someone running `terraform output database_password` in a shared screen share session and inadvertently broadcasting the value. It is not a security boundary.

The real security boundary is access control over the state file. Because the state file contains every attribute of every resource Terraform manages — including every value that flowed through a `sensitive` argument — the state file must be treated as highly sensitive. Who can read the state file can read every secret Terraform ever wrote. This is exactly why Rung 5 begins with "State is the source of truth" and why Rung 6 covers remote backends with access control and encryption at rest. The `sensitive` flag is the appetizer; protecting state is the main course.

---

## The workflow (copy this)

Work through these steps in a real directory. The goal is to arrive at the artifact defined below — a working configuration that demonstrates typed variables, validation, locals, outputs, and observable precedence.

**Step 1 — Declare your variables with types and descriptions.**

Open or create `variables.tf`. For every value that will differ between environments or callers, declare a `variable` block. Fill in `type`, `description`, and `default` if the variable is optional. Start simple: three variables covering project name, environment, and region.

**Step 2 — Add validation blocks to constrain non-obvious inputs.**

For any variable where not all strings (or numbers) are valid — environment names, instance sizes, numeric bounds — add a `validation` block. Write the `condition` as an expression that returns `true` for valid input and `false` for invalid. Write an `error_message` that tells the user exactly what is wrong and what values are acceptable. Run `terraform validate` after each block to catch syntax errors early.

**Step 3 — Compute a naming convention in locals.**

Open or create `locals.tf`. Write a `locals` block that derives a `name_prefix` from your variables. Add a `common_tags` map that every resource should receive. Reference `local.name_prefix` in at least two resource `name` arguments and `local.common_tags` in at least two resource `tags` arguments. Verify that changing one variable value propagates correctly to all names and tags by running `terraform plan`.

**Step 4 — Expose a result as an output.**

Open or create `outputs.tf`. Add at least one `output` block for a value a caller would need — an IP address, a DNS name, an ARN. Add a `description`. Mark it `sensitive = true` if it contains a credential or token. Run `terraform apply` in a safe sandbox (a local provider like `hashicorp/null` works fine for practice) and observe the output printed at the end.

**Step 5 — Override a default via tfvars, then via -var, to see precedence.**

Create a file named `dev.tfvars` that sets your `environment` variable to `"dev"`. Run `terraform plan -var-file=dev.tfvars` and confirm the value is used. Then run `terraform plan -var-file=dev.tfvars -var="environment=staging"` and confirm the `-var` flag wins. Finally, set `export TF_VAR_environment=prod` in your shell and run `terraform plan -var-file=dev.tfvars` — confirm the environment variable takes effect (and then that `-var` overrides it). Unset the environment variable when done. This exercise makes the precedence chain visceral rather than theoretical.

---

## Produce the artifact

Copy this template into your working directory. Fill in the bracketed placeholders. This is the deliverable that marks completion of Rung 4.

```hcl
# variables.tf
# -----------------------------------------------------------
# Input variables — the dials on the front panel.
# Every value here can be overridden by the caller.
# -----------------------------------------------------------

variable "project" {
  description = "Short identifier for the project. Used as a prefix in all resource names."
  type        = string

  validation {
    condition     = can(regex("^[a-z][a-z0-9-]{1,18}[a-z0-9]$", var.project))
    error_message = "project must be 3–20 lowercase alphanumeric characters or hyphens, starting with a letter."
  }
}

variable "environment" {
  description = "Deployment environment. Accepted values: dev, staging, prod."
  type        = string
  default     = "dev"

  validation {
    condition     = contains(["dev", "staging", "prod"], var.environment)
    error_message = "environment must be one of: dev, staging, prod."
  }
}

variable "region" {
  description = "Cloud region where resources will be deployed."
  type        = string
  default     = "us-east-1"
}

variable "instance_count" {
  description = "Number of compute instances. Must be between 1 and 10."
  type        = number
  default     = 1

  validation {
    condition     = var.instance_count >= 1 && var.instance_count <= 10
    error_message = "instance_count must be between 1 and 10 inclusive."
  }
}


# locals.tf
# -----------------------------------------------------------
# Locals — the gears inside the machine.
# Derived once; never settable from outside.
# -----------------------------------------------------------

locals {
  # Naming convention: project-environment-region
  # Change it here and every resource picks it up automatically.
  name_prefix = "${var.project}-${var.environment}-${var.region}"

  # Standard tags applied to every resource.
  common_tags = {
    Project     = var.project
    Environment = var.environment
    Region      = var.region
    ManagedBy   = "terraform"
  }
}


# outputs.tf
# -----------------------------------------------------------
# Outputs — the readout panel.
# Displayed after apply; stored in state; consumable by other configs.
# -----------------------------------------------------------

output "name_prefix" {
  description = "The computed name prefix used for all resources in this configuration."
  value       = local.name_prefix
}

output "example_sensitive_output" {
  description = "A placeholder showing how sensitive outputs are masked in the terminal."
  value       = "s3cr3t-value-goes-here"  # In practice, reference a resource attribute.
  sensitive   = true
}


# dev.tfvars
# -----------------------------------------------------------
# Variable definitions for the dev environment.
# Pass with: terraform plan -var-file=dev.tfvars
# DO NOT commit files containing real secrets to version control.
# -----------------------------------------------------------

project        = "myapp"
environment    = "dev"
region         = "us-east-1"
instance_count = 1
```

**Annotated precedence ladder** (highest wins):

```
Priority  Source                          How to set
--------  ------------------------------  -----------------------------------------
5 (HIGH)  -var flag                       terraform apply -var="environment=prod"
4         -var-file (explicit)            terraform apply -var-file=prod.tfvars
3         TF_VAR_ environment variable    export TF_VAR_environment=prod
2         terraform.tfvars / *.auto.tfvars  auto-loaded from working directory
1 (LOW)   default in variable block       default = "dev"
```

When a variable has an unexpected value, walk this ladder from top to bottom. The first source that has a value for the variable wins.

---

## Pitfalls

**Pitfall 1: Untyped variables that silently accept garbage**

The tell: your variable block has no `type` argument, so it defaults to `any`. A misconfigured tfvars file passes a list where you expected a string. Terraform cheerfully accepts it, and the failure surfaces as a confusing resource-level error deep in the apply.

Fix: always declare `type`. If the type really is dynamic, declare `type = any` explicitly as a deliberate choice, add a comment explaining why, and use a `validation` block to compensate.

---

**Pitfall 2: Missing validation means bad input fails late and cryptically**

The tell: a colleague runs apply with `environment = "production"` (instead of `"prod"`). The apply proceeds, creates resources with names that violate your conventions, and fails fifteen steps later when a downstream resource tries to reference a nonexistent resource by the expected name.

Fix: add `validation` blocks to every variable where the set of valid values is smaller than the full type allows. The error message should name the acceptable values explicitly. Failing early with a clear message is always cheaper than failing late with a cryptic one.

---

**Pitfall 3: Using a variable where a local is the right tool, and vice versa**

The tell: your configuration has a variable called `name_prefix` that callers are expected to pass in. When they do not, they get an error — even though the prefix is deterministically derived from other variables you already have. Alternatively, you have a local that callers try to override and cannot understand why their value is being ignored.

Fix: use a `variable` for anything that varies by caller or environment. Use a `local` for anything derived from other values. The rule of thumb: if a human outside this configuration needs to choose the value, it is a variable. If the configuration itself can compute it from other variables, it is a local.

---

**Pitfall 4: Not knowing precedence, so a variable's value is a mystery**

The tell: you run `terraform plan` and a variable has a value you did not expect. You check the tfvars file — the right value is there. You set the right default. But the plan is using something different. You spend thirty minutes confused.

Fix: check the precedence chain in order: Is there a `-var` flag in the invocation? Is `TF_VAR_<name>` set in the environment? Is there an auto-loaded `terraform.tfvars` or `*.auto.tfvars` in the working directory overriding the value you thought you were passing? The most common surprise is a `terraform.tfvars` file left over from a previous test that is being auto-loaded silently. Delete or rename it if it is no longer intentional.

---

**Pitfall 5: Believing sensitive encrypts state**

The tell: a team marks their database password output as `sensitive = true`, treats that as a security measure, and commits their state file to a public repository. The password is exposed.

Fix: understand that `sensitive = true` is a display filter, not a security boundary. It prevents the value from appearing in terminal output and plan logs. It does nothing to the state file. Treat your state file with the same access control you would apply to a file containing all your production credentials — because that is effectively what it is. Rung 5 and Rung 6 cover this in depth.

---

**Pitfall 6: Putting secrets in plaintext tfvars files committed to Git**

The tell: your `prod.tfvars` file contains `database_password = "hunter2"`. It is committed to your Git repository. Anyone with repository access — now or in the historical commit log — can read the password.

Fix: never put secrets in files that are or might be committed to version control. Use one of these patterns instead: inject secrets via `TF_VAR_` environment variables set by your CI system's secrets manager; use a `data` source to read the secret from a dedicated secrets manager (Vault, AWS Secrets Manager, etc.) at apply time; or use a partial configuration with a backend that itself handles secret references. A `.gitignore` entry for `*.tfvars` is a useful safety net but is not a substitute for the above — a `.gitignore` that is misconfigured, or a developer who uses `-f` to force-add a file, will bypass it.

---

## Terms used

**Input variable** — a declared parameter for a Terraform configuration. Defined with a `variable` block. Callers supply values from tfvars files, environment variables, or `-var` flags. Read inside the configuration as `var.<name>`.

**Type constraint** — an argument on a `variable` block (`type = string`, `type = number`, `type = list(string)`, etc.) that restricts what values Terraform will accept for that variable. Values that cannot be converted to the declared type cause an error before any infrastructure is evaluated.

**Default** — an optional argument on a `variable` block that provides a fallback value used when no external source supplies the variable. A variable with no `default` is required; omitting its value is an error.

**Validation** — a block inside a `variable` declaration containing a `condition` expression and an `error_message`. When the condition evaluates to false, Terraform halts with the error message before performing any plan or apply actions. Used to enforce constraints beyond what the type system can express.

**Locals** — a `locals` block containing one or more name-expression pairs. Values are derived from variables, other locals, or resource attributes. Referenced inside the configuration as `local.<name>`. Cannot be set from outside the configuration.

**Output** — a block that exposes a named value after a successful apply. Displayed in the terminal, stored in state, and consumable by other configurations via `terraform_remote_state`. Defined with an `output` block.

**tfvars** — a file (typically named `terraform.tfvars`, `<env>.tfvars`, or `*.auto.tfvars`) containing variable assignments in HCL syntax. The `terraform.tfvars` and `*.auto.tfvars` files are loaded automatically; others must be specified with `-var-file`.

**Variable precedence** — the priority order Terraform uses when the same variable has a value in multiple sources. From lowest to highest: default → auto-loaded tfvars → `-var-file` → `TF_VAR_` environment variable → `-var` flag.

**Environment variable (TF_VAR_)** — an OS-level environment variable whose name matches the pattern `TF_VAR_<variable_name>`. Terraform reads these at startup and uses them to populate the corresponding input variable. The name match is case-sensitive.

**Sensitive** — an argument on a `variable` or `output` block (`sensitive = true`) that instructs Terraform to redact the value in CLI output, plan summaries, and logs. Does not encrypt the value; does not protect it in the state file. A display filter only.

---

## Going deeper

**Read:**
- The official Terraform documentation on Input Variables covers all type constraints, the full validation syntax, and how ephemeral values (a newer feature) interact with the variable system. Read the section on type conversion carefully — it explains exactly when Terraform will coerce a value and when it will reject it.
- The Outputs documentation covers the `depends_on` argument for outputs (used when an output's readiness depends on a side-effect not visible in the dependency graph) and the `precondition` block, which lets you assert things about output values before they are exposed.
- The `terraform output` command reference explains how to retrieve outputs programmatically (`-json`, `-raw`) for use in scripts.

**Practice:**
- Build a `variables.tf` for a hypothetical environment: three environments, two regions, a numeric instance count with bounds, and a list-of-strings variable for allowed CIDR blocks. Write validation blocks for all of them. Run `terraform validate` to check syntax; then deliberately pass an invalid value and observe the error message.
- Write a `locals.tf` that derives a full naming convention, a domain name (combining project and environment), and a tags map. Use the locals in at least five resource (or `null_resource`) name arguments to verify the single-point-of-change property.
- Run the precedence experiment from the workflow section: tfvars, then `-var-file`, then `TF_VAR_`, then `-var`, observing which wins at each step. This takes fifteen minutes and removes all future confusion about variable origin.

**Bridge to Rung 5:**
This lesson ends with a loose thread: `sensitive = true` hides values from your terminal, but those values land in plaintext in the state file. Every variable you validated, every local you computed, every output you produced — Terraform records the results in state. The state file knows the ID of every resource, the IP of every machine, the ARN of every role, and the value of every attribute including the ones you marked sensitive. Rung 5 is entirely about what state is, why it is the authoritative record of your infrastructure, and what happens when it gets out of sync with reality. Before you can safely operate a shared Terraform configuration, you need to understand state as deeply as you now understand variables. That is where we go next.
