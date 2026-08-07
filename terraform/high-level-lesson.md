# Terraform — Infrastructure as Code: The Complete Mini-Course

Terraform lets you describe infrastructure — servers, networks, databases, DNS records, permissions, SaaS configuration — as text files you commit to version control, then create and change that real infrastructure by running a tool against those files. The problem it solves: infrastructure managed by clicking through a cloud console leaves no record of intent. Six months later nobody can say why a setting is what it is, or reproduce the environment in a new region without rediscovering every click. Infrastructure as Code (IaC) replaces that with configuration that *is* the source of truth — reviewable in pull requests, reproducible on demand, and safe to change because you can see the diff before it happens.

By the end of level 10 you will be able to: write and reason about Terraform configuration from scratch; read a plan well enough to catch a dangerous replacement before it happens; understand state deeply enough to refactor code without destroying real resources; run Terraform safely on a team with shared, locked, remote state; build and version reusable modules; structure multi-environment infrastructure so a mistake in dev can't touch prod; detect and resolve drift between your code and reality; and design the review-and-automation discipline that lets an entire organization run IaC safely. The ten levels build strictly on each other — the later levels about state, drift, and discipline only make sense once the earlier mechanics (HCL, the plan/apply loop, variables) are second nature. Work through them in order. The mechanics here are Terraform's, but the underlying principles — declarative desired state, plan-before-apply, drift detection, review-gated changes — transfer to Pulumi, CloudFormation, and other IaC tools.

**How to use this lesson:** Read it top to bottom once, out loud if that helps retention, then use it as the reference you return to when you want to rehearse a level or drill into a concept via voice Q&A. Each level ends with a "Prove it" line — a concrete hands-on task. Treat any specific command, flag, or version-specific behavior as something worth confirming against current Terraform documentation, since the tool evolves.

## The 10-Level Map

| Level | Tier | Capability |
|------:|------|-----------|
| 1 | Beginner | Explain why IaC beats console-clicking; run init → plan → apply → destroy on one resource |
| 2 | Beginner | Read/write HCL; declare and pin providers; reference one resource's attribute from another |
| 3 | Novice | Treat `plan` as a safety contract; distinguish create/update/replace/destroy; save and apply an exact plan |
| 4 | Novice | Parameterize configs with typed/validated variables, locals, and outputs; know variable precedence |
| 5 | Intermediate | Understand state as the address→real-ID ledger; use state subcommands safely for refactors |
| 6 | Intermediate | Migrate to a remote backend with locking; diagnose and safely clear a stuck lock |
| 7 | Advanced | Build and version modules with clean interfaces; choose `for_each` over `count` correctly |
| 8 | Advanced | Lay out dev/staging/prod without copy-paste or entanglement; compose infrastructure into layers |
| 9 | Expert | Detect drift via `plan`; import externally-created resources; use `lifecycle` blocks deliberately |
| 10 | Master | Design an organization's PR-to-prod operating model: review, gated apply, policy as code, recovery |

---

## Level 1 — What IaC Is and the First Apply

**Capability:** Explain, without hesitation, why IaC beats console-clicking; write a minimal one-resource configuration and run it through the full `init → plan → apply → destroy` loop; explain what "declarative" means and where the result gets recorded.

**Concepts in this level's cluster:** what IaC means and why it beats the console (source of truth, version control, repeatability); declarative vs. imperative; the four-command loop; reading the plan summary; where the result gets recorded.

### Teaching

Clicking infrastructure into existence in a cloud console is fast and feels productive, but it is a whiteboard, not a blueprint — great for trying things, terrible for remembering them. Every security-group rule or subnet you click into existence produces a real resource and zero documentation about how it got there. That knowledge lives in one person's head; when they leave, it's gone, and reproducing the environment becomes archaeology. **Infrastructure as Code** replaces that with configuration files that *are* the source of truth: committed to Git, reviewed in pull requests, reproducible on demand. This shift has concrete consequences — reviewability (a proposed change is a PR someone can read and question before it touches anything real), history (Git's log becomes your infrastructure's changelog), and consistency across environments (dev/staging/prod become derived from the same recipe rather than independently hand-built).

The core distinction underneath all of this is **declarative vs. imperative**. Imperative automation describes a *procedure* — do this, then this, then this — and running it twice can fail, duplicate things, or leave you in an undefined in-between state. Terraform's model is declarative: you describe the desired *end state* ("there should be an S3 bucket with versioning enabled"), and Terraform figures out the gap between that and what currently exists, then closes it with the minimum necessary API calls. Run it against an already-correct environment and it's a safe no-op. This also means you can reason about your infrastructure by reading the config — it doesn't require mentally simulating a script.

The everyday workflow is four commands, and understanding what each one *actually does* — not just which button to press — prevents most beginner mistakes.

- **`terraform init`** prepares the working directory: it reads your config, figures out which providers you need, downloads their plugins into a hidden `.terraform/` directory, and writes a lock file (`.terraform.lock.hcl`) recording the exact provider versions used. Think of it as `npm install` for Terraform. It must run before anything else, and must run again whenever you add or change a provider — it is not a one-time setup step.
- **`terraform plan`** is Terraform's "show your work" step. It reconciles your config against the real world and produces a structured diff: what would be created, changed, or destroyed. Nothing changes yet — it's a proposal. The bottom line, e.g. `Plan: 3 to add, 1 to change, 0 to destroy`, is the first thing to read; it should match your mental model before you go further.
- **`terraform apply`** executes the plan after you confirm (you must type the literal word "yes"). It calls provider APIs in dependency order and records what happened in the state file. It can fail partway through — re-running afterward is safe, since Terraform won't try to recreate what already exists and is already recorded.
- **`terraform destroy`** is the inverse: it tears down everything the configuration currently manages, after showing you a plan and asking for confirmation. Extremely useful for tearing down learning sandboxes; a loaded gun in shared or production environments.

The outcome of a successful apply is recorded in the **state file** (`terraform.tfstate`) — Terraform's memory of what it created and the real-world IDs involved. Without it, Terraform has no idea what already exists, and the next plan would be wrong. Two things to hold onto for now: state often contains secrets in plaintext, so it should never be committed to a public repo or hand-edited; the full depth of why comes at Level 5.

### Prove it

Write a minimal configuration that creates one real resource (the credential-free `hashicorp/random` provider's `random_pet` resource is a safe first choice). Run `init`, `plan`, `apply` — reading the plan summary out loud before confirming — then `destroy`. Write one paragraph explaining why this is reproducible in a way console-clicking never was: the config is a text file in version control; anyone with access can run the same two commands and get the same result; nothing lives only in your head.

---

## Level 2 — Providers, Resources, and HCL

**Capability:** Read and write basic HCL (blocks, arguments, primitive/collection types); understand what a provider is and how to declare and version-pin one; reference one resource's computed attribute from another and explain why that reference — not manual ordering — determines creation order; distinguish arguments from attributes.

**Concepts in this level's cluster:** reading/writing HCL; the `resource "type" "name"` form; providers as API plugins, declaring + version-pinning them; `terraform init` downloading providers; referencing attributes and the implicit dependency this creates; arguments vs. attributes.

### Teaching

Terraform is a general contractor that doesn't personally speak the API dialect of AWS, GitHub, or any of the hundreds of platforms people manage with it — it coordinates, and it hires specialists. A **provider** is that specialist: a downloadable plugin that knows how to authenticate to a specific platform's API, translate your declarations into API calls, and hand back real-world results. Providers aren't limited to clouds — there are providers for DNS registrars, databases, version control systems, and even for generating random values or writing local files. "Provider" just means "a plugin that manages some external API's create/read/update/delete lifecycle."

**HCL (HashiCorp Configuration Language)** is the order form you fill out. Its structural unit is the **block**: a type keyword, optional labels, and a body in curly braces (`resource "aws_vpc" "main" { ... }`). Inside a block, **arguments** are key-value pairs you supply (`region = "us-east-1"`). HCL's value types are strings (with `${}` interpolation), numbers, booleans, lists (`["a","b"]`), maps (`{ key = "value" }`), and `null`. Comments use `#` or `/* */`.

For **resources**, the syntax is always `resource "<TYPE>" "<LOCAL_NAME>" { ... }`. The type (`aws_vpc`) identifies the kind of thing and hints at the provider; the local name is a label you choose that only has meaning inside your configuration — it is not the real-world name. Together, type and local name form the **resource address** (`aws_vpc.main`), the identifier you'll see in plan output, state, and your own references. Keep two mental buckets separate: names in HCL are your handles for wiring config together; names in the cloud (`vpc-0a1b2c3d`) are assigned by the API and live in state.

Providers must be declared before use. Inside a `terraform {}` block, a `required_providers` block names each provider's `source` (registry address, e.g. `hashicorp/aws`) and a `version` constraint. Version constraints use operators like `"5.0.0"` (exact), `">= 5.0.0"`, and the common `"~> 5.0"` — the "pessimistic constraint" that pins the leftmost segment and allows the rightmost to increment (patch releases yes, minor/major bumps no). After `init` downloads providers, it writes `.terraform.lock.hcl`, recording the exact version and a cryptographic hash — commit this file so every teammate and CI run uses an identical, verified binary. A `provider "aws" { region = "us-east-1" }` block then supplies configuration like region and (ideally via environment variables, not hardcoded) authentication.

The most important mechanical idea in this level is **referencing attributes**, which is how Terraform builds its dependency graph without you ever writing an explicit order. Resources have two categories of values. **Arguments** are what you supply. **Attributes** are what Terraform learns after creation (or sometimes can compute before) — an auto-assigned ID, an ARN, a domain name. You reference an attribute with `<type>.<name>.<attribute>` syntax: `subnet_id = aws_subnet.main.id`. When Terraform parses this, it does two things at once: resolves the value, and infers that `aws_subnet.main` must be created before whatever resource contains the reference. This is an **implicit dependency** — Terraform builds a directed acyclic graph from all such references and walks it in topological order. You are not writing a sequential script; you're describing a web of relationships, and Terraform sequences it. In a plan, attributes not yet known show as `(known after apply)` — this is normal, not an error; it just means the value depends on a not-yet-existing resource.

Occasionally two resources depend on each other without any attribute reference expressing it (e.g., an IAM policy attachment whose effect on another resource has no visible attribute link). For those rare cases HCL provides `depends_on = [resource.address]`, an explicit meta-argument. Use it sparingly — it's a blunter, less self-documenting tool than a natural reference, and can interfere with parallelization. If you're reaching for it often, you're probably missing a cleaner reference.

### Prove it

Declare and version-pin a provider. Create two resources where the second references a computed attribute of the first (e.g., a subnet referencing a VPC's `id`). Run `init` then `plan`, and explain out loud how that reference — not any manual ordering you wrote — determined the creation order Terraform inferred.

---

## Level 3 — The Plan/Apply/Destroy Lifecycle

**Capability:** Treat `plan` as a safety contract read in full every time; explain the refresh-diff-act loop; recognize create vs. in-place update vs. replacement vs. destroy in plan output and explain what forces a replacement; save a plan to a file and apply exactly that file; understand why `destroy` is dangerous in shared environments and why `-target` is an escape hatch, not a habit.

**Concepts in this level's cluster:** `plan` as a safety contract; the refresh-diff-act loop; create vs. update vs. replacement vs. destroy; what forces replacement; saving and applying an exact plan; the danger of `destroy`; `-target` as deliberate escape hatch.

### Teaching

Reading a Terraform plan should feel like reading a surgeon's pre-op briefing, not signing a blank consent form. `terraform plan` runs three phases every time. **Refresh**: Terraform calls provider APIs to learn the current real-world state of everything it manages, reconciling the state file's picture with reality (a `-refresh=false` flag can skip this for speed in huge environments, but then you're planning against stale data — don't make it routine). **Diff**: it compares that live picture and your configuration, resource by resource. **Act**: it produces the ordered list of proposed actions — the plan itself. Nothing has happened to real infrastructure yet; the plan is a proposal you read before consenting.

Four symbols cover every possible action. **`+` create** — a resource exists in config but not in state; purely additive. **`~` update in place** — attributes differ but the provider can change them without destroying the resource; the resource keeps its real-world ID; the least disruptive kind of change. **`-/+` (or `+/-`) replace** — some attribute changed that the provider cannot update in place, so Terraform must destroy the existing resource and create a new one. This is the dangerous case: the new resource gets a different ID, possibly a different IP, a different ARN; anything downstream pointing at the old resource by ID can break, and stateful resources (databases, volumes) can lose data. Terraform annotates the triggering attribute with `# forces replacement` — always read that line; it tells you whether the destructive step was intentional or an accidental side effect of a change that looked cosmetic. **`-` destroy** — a resource is in state but no longer in config; Terraform will delete it. An unexpected destroy is a serious signal — often it means a resource block was accidentally deleted, or a refactor changed an address without a corresponding `state mv` (Level 5).

What forces a replacement is the provider's `ForceNew` annotation on a given argument — the provider's declaration that the underlying API doesn't support updating that attribute in place; it's immutable once set. Common illustrative examples: an EC2 instance's AMI ID, many resources' availability zone, sometimes a resource's name. The pattern to watch for is: you changed what looked like a metadata tweak, and the plan shows `-/+` instead of `~` — that's the provider telling you the change is bigger than it looks.

The professional habit that eliminates a subtle race condition is **`terraform plan -out=tfplan`** followed by **`terraform apply tfplan`**. Without `-out`, if you plan, walk away, and later run a bare `apply`, Terraform re-plans against whatever the configuration and real world look like *at that moment* — which may not be what you reviewed, especially on a shared configuration where a colleague pushed a change in between. Saving the plan to a binary file and applying that exact file guarantees what you reviewed is what runs. A stale saved plan (state changed since it was computed) is detected and rejected at apply time as a safety mechanism, not a bug. In CI/CD, this becomes: plan in one step, artifact the file, require human approval, apply the file in a later step.

**`terraform destroy`** is the inverse of apply — a plan and apply where everything in scope is marked for deletion. It is a clean, useful tool for tearing down personal sandboxes, and a large **blast radius** hazard in shared or production environments, where it can delete every resource in a root module simultaneously. It takes the same `-target` and `-out` flags as plan/apply.

**`-target=<address>`** restricts a plan or apply to one resource (or module), ignoring everything else. It's tempting when you're in a hurry, but because the dependency graph is interdependent, applying only part of it can leave state in an inconsistent intermediate condition. Legitimate uses are narrow: recovering from a partially-failed apply, or a targeted fix during an import. It is not a shortcut for "I don't want to think about the rest of the plan right now" — if the full plan shows something unwanted, the fix is understanding and correcting the configuration, not hiding the unwanted part with `-target`.

### Prove it

Produce a plan showing a create, an in-place update, and a replacement (find a `ForceNew` attribute in your provider's docs to trigger the last one). Explain what forced the replacement by reading the `# forces replacement` annotation. Save the plan to a file with `-out` and apply exactly that file so what ran is exactly what you reviewed.

---

## Level 4 — Variables, Outputs, and Locals

**Capability:** Parameterize configurations with typed, validated input variables; compute derived values with `locals`; expose results with outputs; know and predict the precedence order across variable sources; understand that `sensitive` hides values from display but does not encrypt them in state.

**Concepts in this level's cluster:** input variables (`type`, `default`, `description`, `validation`); `locals` for derived values; outputs for humans and other configs; variable source precedence; variable vs. local vs. output; `sensitive` as a display filter, not encryption.

### Teaching

Think of a configuration as a machine with a front panel of dials, internal gears, and a readout panel. **Input variables** are the dials — the machine (your resources, providers, dependency graph) stays fixed, and callers turn dials to get different behavior without touching the internals. A `variable` block carries four meaningful arguments. `type` is a real constraint, not documentation: `string`, `number`, `bool`, and composed types like `list(string)`, `map(any)`, `object({...})` — Terraform attempts conversion when a value comes in, and rejects mismatches before touching any infrastructure. `default` makes a variable optional (must be a literal — it can't reference other variables); a variable with no default is required, and omitting a value for it errors. `description` is read by humans and tooling — write what the value is for and what values are acceptable, not just what type it is. `validation` is the block most beginners skip and the one that pays off most: a `condition` expression plus an `error_message`, letting you reject bad input (a typo'd environment name, an out-of-range count) at the earliest possible moment, with your own clear message, before any resource is touched — failing cheap instead of failing late and cryptically deep inside an apply.

**Locals** are the gears — derived, intermediate values computed once inside the configuration and referenced everywhere, never settable from outside (no `-local` flag, no tfvars entry exists for them). The classic use is a naming convention: `local_name_prefix = "${var.project}-${var.environment}-${var.region}"` computed once and reused across dozens of resource names and tags, so a convention change happens in one place. Locals can reference other locals (Terraform's dependency graph orders the evaluation; circular references are caught at parse time). The rule of thumb distinguishing a variable from a local: if a human outside this configuration needs to choose the value, it's a variable; if the configuration itself can compute it from other values, it's a local. A locals block that hides ten nested function calls nobody can trace is a smell — locals should clarify, not obscure.

**Outputs** are the readout panel — a value Terraform prints after a successful apply, retrievable later with `terraform output`, and stored in state so other Terraform configurations can consume it (via `terraform_remote_state`, covered at Level 8). Outputs serve humans (a load-balancer DNS name you need to configure your app) and other configurations (a "platform" config outputting a VPC ID that an "application" config reads).

**Variable precedence** matters because multiple sources can supply the same variable, and Terraform layers them in a strict order, lowest to highest: `default` in the variable block → an auto-loaded `terraform.tfvars` or `*.auto.tfvars` file → an explicit `-var-file` → a `TF_VAR_<name>` environment variable → a `-var` command-line flag, which wins over everything. The mental model: the closer to the invocation, the higher the priority. When a variable has an unexpected value, walk this ladder from the top down to find the source — often the surprise is a stale `terraform.tfvars` sitting in the working directory and being auto-loaded silently.

`sensitive = true` on a variable or output tells Terraform to redact the value from CLI output, plan summaries, and logs — shown as `(sensitive value)`. This is a real and useful guardrail against, say, someone accidentally broadcasting a password during a screen share. But — and this is the trap that catches almost everyone — **it does not encrypt the value in the state file.** The value still flows through every internal computation and lands in plaintext in state. It doesn't stop the value reaching a provider's API in the clear, and it doesn't propagate perfectly (a `sensitive` variable used inside a `locals` value taints that local as sensitive, but once passed into a resource argument, downstream sensitivity depends on the provider's schema). The frosted glass is only on the display panel. The real security boundary is access control over the state file itself — the subject of Level 5 and 6.

### Prove it

Parameterize a configuration with typed, validated input variables (e.g., project name, environment with an allowed-values validation, a bounded numeric count). Compute a naming convention in `locals` and use it in at least two resource names/tags. Expose a result as an output. Then demonstrate precedence concretely: override a default from a `.tfvars` file, then override that from the command line with `-var`, confirming the `-var` flag wins.

---

## Level 5 — State: The Source of Truth

**Capability:** Explain what the state file stores and why it — not the cloud, not the code alone — is how Terraform knows what it manages; explain why state is sensitive and why hand-editing it is dangerous; use `state list`/`show`/`mv`/`rm` correctly and know exactly when each applies; explain what happens when state is lost or diverges.

**Concepts in this level's cluster:** what the state file is; why state is authoritative; why state is sensitive; why hand-editing is dangerous; the four state subcommands; resource addresses; state loss/divergence.

### Teaching

Think of a boutique hotel with a room ledger: column one is the guest's name, column two is the room number. The ledger isn't decorative — it's the *only* authoritative record connecting a name to a physical room, and without it, staff are flying blind (a new clerk might hand a key to a room that's already occupied). Terraform's **state file** is exactly that ledger. Your config expresses the rules for assigning rooms; the real cloud resources are the physical rooms; state is the ledger mapping the configuration's **resource address** (`aws_instance.web`) to the **real resource ID** the provider assigned (`i-0a1b2c3d...`), plus **cached attributes** — a snapshot of every attribute Terraform last observed (ARN, IP, availability zone). This is why applies aren't full rebuilds: the data flow for both reading and writing is config → state → cloud, with state as the standing middle layer that says "I believe the world looks like this — check reality, then figure out the minimal necessary change," rather than re-discovering the whole world on every plan.

This makes state **authoritative** in a specific, sometimes surprising sense. A cloud resource with no entry in state is completely invisible to Terraform — unmanaged, un-plannable, the situation you're in with any click-ops resource. Conversely, a state entry whose real resource has vanished (deleted via console) will show up on the next plan as a **create** — Terraform believes it should exist, finds it doesn't, and schedules a recreate. This is usually self-healing and desirable, but surprising if you deleted the resource on purpose and expected Terraform to shrug; the fix there is `state rm` first, to tell Terraform to forget the resource before it tries to recreate it. This gap between what state believes and what's real is **divergence** — the foundation of the drift topic at Level 9.

State is sensitive not as an oversight but as a structural consequence: when a provider returns a database's master password, a TLS private key, or an IAM secret access key as part of an attribute, that value is cached in state in plaintext, because Terraform needs it to compute future diffs. Treat the state file with the same care as a `.env` full of production credentials — never commit it to a plain Git repo (public or private), and understand that a leaked state file is a credential leak.

Hand-editing the state JSON is dangerous for concrete reasons: the file has internal checksums and version-specific schema; a manual edit that looks sensible to a human can be semantically wrong for the schema version in use; and concurrent manual edits by two engineers produce corruption with no real conflict-detection. The official state subcommands cover every safe operation:

- **`terraform state list`** — enumerates every resource address currently tracked; read-only, your first orientation step before any state surgery.
- **`terraform state show <address>`** — prints the full cached attributes for one resource; read-only, useful for debugging and for confirming a move landed correctly.
- **`terraform state mv <src> <dst>`** — the most important command at this level. It renames a state entry without touching the real resource at all — the cloud resource is completely untouched; only the ledger entry moves. Essential whenever a code refactor changes a resource's address: renaming a resource block, extracting it into a module (`aws_s3_bucket.data` → `module.storage.aws_s3_bucket.data`), or moving it between modules. Without `state mv`, any such refactor looks to Terraform like "the old address disappeared (destroy) and a new one appeared (create)" — for a database or a bucket with real data, that is a data-loss event dressed up as a rename.
- **`terraform state rm <address>`** — removes a state entry without touching the real resource; Terraform simply forgets it manages that resource, which continues existing in the cloud, now unmanaged. Common misunderstanding: this does *not* delete the real resource, and if your config still declares it, the very next apply may try to *recreate* it (because config says it should exist, and state no longer has a record). Use `state rm` as setup for re-importing under a new address, or to intentionally hand a resource to unmanaged status — and remove it from config too if you actually want Terraform to stop caring about it.

Losing state entirely is like losing a full hotel's ledger the night before full occupancy — the resources are real, but Terraform has no idea who's in which room, and would likely try to create everything again, causing naming collisions or true duplicate infrastructure. This is why remote, versioned backends (Level 6) are non-negotiable for any team or production environment.

### Prove it

Refactor a configuration so a resource's address changes (rename a resource block, or move it toward a module). Run `plan` first to see the dangerous destroy/create pair it would otherwise cause. Then run `terraform state mv` to realign state, and confirm the next `plan` is a clean no-op. Explain, in your own words, what would have happened to the real resource without the move.

---

## Level 6 — Remote State and Locking

**Capability:** Explain why local state fails a team; configure a remote backend with locking; understand state locking mechanics; diagnose and safely clear a stuck lock; explain why remote state must still be encrypted and access-controlled.

**Concepts in this level's cluster:** why local state fails a team; configuring a remote backend; state locking; stuck locks and safe `force-unlock`; encrypting/access-controlling remote state.

### Teaching

Local state on one laptop is a shared budget spreadsheet emailed around: it works exactly as long as only one person ever touches it. The moment a second person applies from their own machine, or a CI pipeline applies while you also apply locally, both operations read the same starting state and one of the writes silently overwrites the other. Local state fails a team in three compounding ways: **no sharing** (a second person either runs with no state at all, causing duplicate-creation chaos, or works from a stale manually-passed copy); **no locking** (even committing state to Git doesn't provide real-time locking — two people pushing conflicting state files produces a "winner" that's missing whatever the loser's apply did, with no meaningful merge possible for JSON state); and **single point of loss** (a dead laptop or an accidental delete loses the entire address-to-real-ID mapping, and reconstructing it means either extremely tedious resource-by-resource `import` or abandoning the state).

A **remote backend** is the shared-document version of that spreadsheet: state lives in one well-known, durable, access-controlled location — cloud object storage paired with a lock mechanism, or a managed Terraform service — and everyone (people and CI) reads and writes the same authoritative copy. Configured inside a `backend` block within `terraform {}`, the backend changes *where the ledger lives*, not how you write resources — your resource blocks, providers, and modules are identical whether state is local or remote. Different backends provide locking differently: some bundle storage and locking natively; an S3-based backend, for instance, historically pairs S3 for storage with a DynamoDB table for lock records, configured together. The important verification step is confirming locking is actually enabled, not just that storage is remote.

**State locking** is the mechanism that makes "shared" also mean "safe for concurrent use." When a state-mutating operation begins, Terraform writes a lock record to the backend — a unique lock ID, the operation type, a timestamp, and the identity of the holder. A second operation that finds the lock already held either waits or fails immediately with a message naming the holder and timestamp, rather than reading potentially-stale state or racing to write a conflicting result. The lock is released automatically on normal completion — success, error, or Ctrl-C all release cleanly. What does *not* release cleanly is a hard crash, a killed process, or a severed network connection mid-operation: the lock record survives in the backend even though nothing is actually running. That's a **stuck lock**, and from the outside it is indistinguishable from a live one — Terraform cannot tell the difference; it just sees a record and blocks.

The tool for clearing a stuck lock is **`terraform force-unlock <lock-id>`**, which deletes the lock record. The hard rule, worth internalizing before you're ever under pressure: **never force-unlock without first confirming no real operation is still running.** The failure mode this guards against is exactly the corruption locking exists to prevent — if you force-unlock a lock that's actually held by a slow-but-alive CI job, a second operation can now start concurrently against the same state. The safe procedure: read the lock record's holder identity and timestamp; check whether that specific CI job or person's process is actually still running (dashboard, logs, or asking them directly) — not just "it's been a while," which is not confirmation; only force-unlock once you've positively confirmed the holder is dead; then run `plan` afterward to verify state is coherent before any apply, because the interrupted operation may have partially modified real infrastructure.

Moving state remotely does not make it less sensitive — it changes *where* the plaintext secrets live, not whether they're plaintext. This makes two things that were merely advisable with local state now mandatory: **encryption at rest** (verify your chosen backend is actually encrypting, and understand what key material is used — "the bucket is encrypted" is a weaker claim than "server-side encryption with a customer-managed key and audit logging"), and **access control** scoped to least privilege — the CI system and a small set of operators, never a broad shared service account or "all developers." Tightening access after the fact, once many services have accumulated unnecessary read access, is much harder than starting narrow.

Finally, changing a `backend` block does nothing by itself — the migration happens only when you run `terraform init` afterward, which detects the change and prompts you to confirm copying existing state to the new location. Back up state before migrating; a failed migration partway through can leave neither backend with the complete, current picture.

### Prove it

Migrate a configuration from local to a remote backend with locking. Prove a concurrent operation is actually blocked (start an apply in one terminal, attempt a plan in a second while it's running, and observe the lock error). Write down, verbatim, the exact safe procedure for diagnosing and clearing a stuck lock.

---

## Level 7 — Modules: Reusable Infrastructure

**Capability:** Author and consume modules with a clean, intentional interface; version module sources so consumers pin a known-good version; choose between `count` and `for_each` correctly, and explain why `for_each` is usually safer when a collection can change.

**Concepts in this level's cluster:** a module as a directory with inputs/outputs; root vs. child modules; interface design; versioning modules and the risk of unpinned sources; `count` vs. `for_each`.

### Teaching

Think about a coffee maker on your counter: you don't know or need to know what happens inside it, you know only what goes in (water, grounds, power) and what comes out (coffee). That stable interface is a **module** — literally just a directory of Terraform configuration files with declared inputs (`variable` blocks) and outputs (`output` blocks). Every configuration you've ever written is already a module: the directory you run `terraform apply` from is the **root module**, the entry point where top-level variables are supplied and outputs printed. A **child module** is any module the root (or another module) calls via a `module` block pointing a `source` argument at that module's directory; child modules compose into trees, and Terraform namespaces their resources under the module's address (a resource `aws_vpc.main` inside a module called `vpc` gets the full address `module.vpc.aws_vpc.main`).

The craft here is **interface design**: a module's `variables.tf` is its function signature, its `outputs.tf` is its return value, and everything in between — internal resource count, internal naming, internal tagging — is an implementation detail callers shouldn't depend on. A good module interface is narrow: a database module should accept a handful of parameters (size, engine version, storage, subnet group), not thirty individual tag keys threaded down to a deeply nested resource. A module with twenty input parameters, like a function with twenty parameters, is a sign the boundary is drawn wrong. Outputs should expose exactly what callers need to wire modules together — IDs, ARNs, endpoints — and nothing that would force a caller to reach into internals; the moment a caller starts referencing a module's internal resource directly rather than through a declared output, you have a leaky abstraction, and every internal refactor becomes a breaking change.

**Versioning** is what makes reuse actually reproducible. A module `source` can be a local path (fine within one repo, but not independently versionable), a Terraform Registry address (`terraform-aws-modules/vpc/aws`, always paired with a `version` argument), or a Git reference (`git::https://...?ref=v1.2.0`). Without a version pin — an unpinned registry source or a Git branch reference like `?ref=main` — the next `terraform init` fetches whatever the default branch currently contains, meaning two engineers initializing on different days can get different module code, and a maintainer's breaking change silently propagates to every consumer on their next `init`. This is both a reproducibility hazard (you can't guarantee tomorrow's plan matches today's) and a supply-chain risk (a compromised or careless module author's change flows straight into your infrastructure). Pin everything that isn't a local path: `version = "~> 3.0"` for registries, an immutable tag like `?ref=v1.2.0` (never a branch) for Git. Treat a version bump the same as any dependency upgrade — read the changelog, run `init -upgrade`, review the plan carefully.

**`count` and `for_each`** are meta-arguments that create multiple instances of a resource or module from one block. `count` takes an integer and creates instances indexed by position (`resource.name[0]`, `[1]`, ...) — the instance's only stable identity is its numeric position. `for_each` takes a map or set and creates one instance per key (`resource.name["key"]`), with `each.key`/`each.value` available inside the block — the instance's identity is a stable string, not a position. This distinction matters enormously the moment a collection changes. With `count`, removing a middle item renumbers everything after it: a list `["alice","bob","carol"]` becomes `["alice","carol"]` after removing "bob," and Terraform, seeing index 1 should now be "carol" but was "bob," plans to destroy bob and destroy-then-recreate carol at index 1 — even though carol didn't conceptually change at all. In production that means a real IAM user's ARN changes, access keys rotate, and any policy bound to the old ARN dangles. With `for_each` keyed by name, removing "bob" from the map touches only `["bob"]`; alice and carol are completely undisturbed. The rule: use `for_each` whenever the set of instances might grow or shrink, or when instances need a meaningful stable identity; reserve `count` for genuinely fixed counts (exactly 0 or 1 for conditional resources, or truly interchangeable identical replicas where you only ever change the total, never remove from the middle).

Wiring modules together is just the reference mechanism from Level 2 applied at the module boundary: `module.app_vpc.private_subnets` reads an output, and referencing it inside another resource's argument creates the same implicit dependency ordering — no `depends_on` needed. With `for_each`, you can read a specific instance's output (`module.bucket["logs"].bucket_arn`) or collect all of them into a map with a `for` expression.

### Prove it

Build a small module with a clean input/output interface. Consume it from a root module, pinned to a specific version. Instantiate it multiple times with `for_each` over a map. Remove a middle instance and confirm via `plan` that only that instance is affected — then, as a contrast exercise, briefly rewrite the same call with `count` and observe the renumbering churn a middle removal would have caused.

---

## Level 8 — Workspaces, Environments, and Composition

**Capability:** Lay out dev/staging/prod without copy-pasting whole configurations and without entangling environments; articulate the real tradeoffs between CLI workspaces and directory-per-environment; compose infrastructure into layers with bounded blast radius, wiring outputs between them.

**Concepts in this level's cluster:** standing up multiple environments without copy-paste or entanglement; CLI workspaces vs. directory-per-environment and their tradeoffs; composing layers via outputs (`terraform_remote_state` or explicit inputs); bounding blast radius; avoiding monolithic state.

### Teaching

Picture a building with no interior walls: one grease fire in the kitchen and the whole floor is smoke. That's a **monolithic state** file covering dev, staging, and prod together — a mistake anywhere in the shared graph can trigger a destructive change anywhere else, because everything shares one state and one lock. The naive fix — copy-pasting the entire configuration into separate directories per environment — solves the fire risk but creates **estranged twins**: three configurations that started identical and silently drift apart, so your staging environment stops telling you the truth about what prod will actually do. The right answer is a building with fire doors: independent systems (separate state, separate locks) built from one shared blueprint (shared modules).

**CLI workspaces** give you one configuration directory with multiple named state instances — `terraform workspace new staging`, `terraform workspace select prod` — switching which state file an apply reads and writes without touching the config. Inside config you can branch on `terraform.workspace` (e.g., a bigger instance type in prod). This solves copy-paste drift cleanly: there's exactly one configuration, so a fix applies uniformly once you apply it per workspace. But all workspaces share the same backend, the same provider credentials by default, and the same codebase — meaning a developer who runs `workspace select prod` followed by `apply` is now operating on production with a single, easily-mistaken command, and the open-source CLI has no built-in access control at the workspace level. CLI workspaces suit genuinely similar environments (same account, same region, differing mainly in size) with disciplined teams; they're a poor fit when prod lives in a different account, needs different provider versions, or needs hard credential separation.

**Directory-per-environment** gives each environment its own directory, its own backend configuration, and its own variable values — `environments/{dev,staging,prod}/`, each calling the same shared modules with environment-specific inputs. This gives strong isolation: distinct backends (ideally distinct accounts) mean someone with dev credentials doesn't automatically have prod credentials, and applies in different environments never contend for the same lock. The honest cost is more files, and the risk of drift returns if those per-environment files get fat with inline logic rather than staying thin wrappers around shared modules — the discipline is keeping each environment's `main.tf` to essentially just module calls and variable wiring, so a diff between environments is small and obviously intentional. For hard prod isolation — separate account, separate credentials, physically impossible to fat-finger — directory-per-environment is the industry-standard, more defensible choice.

Environment isolation (the axis above) is orthogonal to **composition**, which handles blast radius *within* one environment. Even a single environment's infrastructure benefits from being split into **layers** — independent root modules, each with its own state — rather than one giant graph. Common layers: a **network layer** (VPCs, subnets, routing — rare, high-impact changes, applied least often), a **data layer** (databases, caches, storage — medium frequency, depends on the network layer's IDs), and an **application layer** (compute, container image tags, autoscaling — high frequency, every deploy touches it, depends on the data and network layers' outputs). Splitting this way means a routine application deploy's plan never even evaluates the network layer, isn't locked by it, and can't accidentally touch it — and different teams can own different layers without blocking each other's routine work.

Wiring layers together happens two ways. **Explicit input variables** — the downstream layer declares variables for what it needs, and you pass values explicitly (tfvars, CI parameter store, environment variables) — is the more honest, more decoupled pattern, at the cost of an operational step to move values between layers. **`terraform_remote_state`** — a data source that reads another layer's state file's outputs directly at plan time — is more convenient (no manual value-passing) but more coupled: if the upstream layer's state is unavailable or has never been applied, the downstream plan fails; if an output gets renamed upstream, downstream breaks silently until the next plan; and the remote state file must be readable by whoever runs the downstream apply, which can complicate least-privilege access. Many teams start with `terraform_remote_state` for convenience and migrate toward explicit variables as discipline matures.

The blast-radius guarantee this whole structure buys you holds only under one strict rule: **each layer has its own state file, and you never apply across layers in a single invocation.** It breaks down if cross-layer `depends_on` forces evaluation across the boundary, if `terraform_remote_state` reads outputs that don't exist yet, or if "it's just one resource" ends up placed in the wrong layer. Layer dependencies must be strictly one-directional — a network layer that references an application-layer output is a sign a resource is in the wrong layer, or that an intermediate layer is missing.

### Prove it

Lay out an application split into at least two layers with separate state. Pass an output of the lower layer into the upper layer (via either explicit variables or `terraform_remote_state`). Write a short note arguing for either CLI workspaces or directory-per-environment for your prod isolation choice, naming the specific tradeoff that drove the decision.

---

## Level 9 — Drift, Import, and Reconciling Reality

**Capability:** Detect drift via `plan` and decide deliberately whether to codify or revert it; bring pre-existing, hand-created resources under Terraform management via import, reconstructing config until `plan` is a clean no-op; use `lifecycle` blocks (`prevent_destroy`, `create_before_destroy`, `ignore_changes`) deliberately, and recognize how `ignore_changes` can silently hide real drift.

**Concepts in this level's cluster:** drift and how `plan` surfaces it; codify vs. revert; import (CLI command and import blocks); reconstructing matching config; `lifecycle` blocks; the `ignore_changes` trap.

### Teaching

Imagine leaving your apartment for two weeks with a colleague holding the key: when you return, the couch has moved, a new lamp appeared, and a door is now locked — nothing broken, everything just *different* from what you remember. That's **drift**: the gap between what your state file and config say should exist, and what's actually running. It has three common sources: **out-of-band changes** (a 2 a.m. console hotfix, a DBA changing a parameter directly, another automation tool touching the same resource), **provider-side defaults** (the cloud silently fills in an attribute you never declared), and **other tooling** stepping on the same infrastructure. Terraform surfaces drift during the **refresh** phase of `plan` — it queries the live provider state, compares it to state's cached copy and to config, and any unexplained difference shows up as a diff you didn't author. Crucially, refresh only covers resources *already in state* — a resource nobody ever imported is completely invisible, generating no drift warning at all, because from Terraform's point of view it simply doesn't exist.

When drift surfaces, there are two honest responses and one dishonest one. **Codify**: accept that the real-world change was correct, and update your config to match it, so the next apply is a no-op and the change enters version control as the new intentional baseline. **Revert**: decide the out-of-band change was wrong or unauthorized, and run `apply` without touching config, letting Terraform push the declared value back onto the resource. The dishonest path is **silent ignoring** — slapping `ignore_changes` on the noisy attribute, running with `-refresh=false` to stop seeing it, or just not running `plan` — which is how environments rot: six months later nobody knows what's actually running, because both the state file and the config have become fiction. The decision should be explicit and documented: who changed it, was it intentional, should it become the new desired state. One legitimate third case exists — when an external system genuinely, ongoingly owns an attribute (autoscaling adjusting desired capacity, a secrets-rotation system updating a password) — and that's exactly what `ignore_changes` is for, used narrowly.

**Import** solves the adjacent problem: resources that exist in the cloud but were never created by Terraform at all — the click-ops legacy every team inherits. It takes a **resource address** (the `type.name` you want it to have in your config) and a **real resource ID** (the provider's identifier), and writes a state entry associating them, along with the resource's current live attributes. The critical gotcha: **import does not generate matching configuration for you** (in most versions) — it only populates state. If you import without writing a matching `resource` block, the very next plan will want to destroy the resource, because Terraform now tracks it in state but finds nothing in config to justify its existence. The workflow is therefore iterative: import, plan, read the diff, adjust config, plan again, repeat until the plan reports zero changes — only a clean no-op plan means the config faithfully and completely describes the real resource.

The modern approach is the **import block**, embedded directly in configuration:
```hcl
import {
  to = aws_security_group.api
  id = "sg-0abc123def456"
}
```
paired with a normal `resource` block you write to match. This is preferable to the older `terraform import` CLI command because it's reviewable (the intent lives in version control), previewable (`plan` shows exactly what the import and its resulting diff will do before any state mutates), and composes naturally with other changes in the same plan/apply. Reconstructing accurate configuration for a complex resource is the hard part — use `terraform state show <address>` to see exactly what got imported, and iterate until every attribute is either declared or is a genuinely computed field Terraform fills in on its own.

**`lifecycle` blocks** let you deliberately override Terraform's default create/update/destroy behavior on a per-resource basis. `prevent_destroy = true` makes `plan` error before ever destroying the annotated resource — a hard guard for databases, encryption keys, or anything where deletion is catastrophic and irreversible; checked at plan time, before any change executes. `create_before_destroy = true` reverses the default destroy-then-create replacement order, building the new resource first so there's no gap (useful for load-balancer targets or anything where a moment of downtime matters) — but it requires that old and new can coexist during the overlap, which fails outright for resources with uniqueness constraints (same name, same CIDR) unless you introduce something like a random suffix. `ignore_changes = [attribute, ...]` tells Terraform to stop tracking specified attributes after creation entirely — legitimate when an external system genuinely owns that attribute ongoingly, and always worth a comment naming which system and why.

**The `ignore_changes` trap** is that it looks like a clean fix for "noisy" drift and quietly becomes a blind spot. The moment you add it, Terraform permanently stops watching that attribute — if someone changes it maliciously, accidentally, or in a way that matters, you will never see it in a plan again. It tends to get added under time pressure ("the plan has too much noise, we need to ship") and never revisited, accumulating over months until a resource has a dozen ignored attributes with nobody remembering why. The discipline: only add it when there's an identified, ongoing external authority for that specific attribute; comment why; scope it to the smallest possible attribute list, never `ignore_changes = all` (which effectively means Terraform manages only the resource's *existence*, not its configuration — at that point ask whether the resource belongs in Terraform at all); and review these blocks periodically, removing them once the external authority is gone.

### Prove it

Import a hand-created resource into Terraform management using an import block, and iterate on the matching config until `plan` reports no changes. Then deliberately introduce drift out-of-band (change something via console/CLI without touching config) and show that `plan` detects it as an unexpected diff. Make and record the codify-or-revert decision.

---

## Level 10 — IaC Discipline at Scale: Review, CI, and Policy

**Capability:** Design how an organization runs Terraform safely — every change through version control and code review with plan output as the reviewed artifact; gated, automated apply; policy as code before apply; state structured for bounded blast radius; a documented recovery story for lost state; and the ability to name what transfers to non-Terraform IaC tools and what doesn't.

**Concepts in this level's cluster:** running Terraform safely at organizational scale; review via plan output; gated automated apply, never ad-hoc; policy as code; state structured for bounded blast radius; recovery story for lost state; "no click-ops" as discipline; transferable vs. tool-specific principles.

### Teaching

Picture a hospital where any doctor can walk into an OR at 2 a.m. and operate solo — no chart, no second sign-off, no protocol. They're skilled, they mean well, but without the chart they might operate on the wrong site, without the second sign-off nobody catches the dosage error, without protocol infection control is optional. An organization running Terraform without discipline is that hospital: the tool works, the engineers are capable, but anyone with credentials can `apply` straight against production, and within seconds destroy something nobody reviewed. IaC discipline is the chart (plan output), the second sign-off (a required reviewer who reads that plan, not just the code diff), and the protocol (no click-ops, policy checks, controlled credentials, never from a laptop) all at once — worth stating plainly: these are **organizational disciplines the team holds**, not something Terraform mechanically enforces. They can be violated by anyone with the right credentials at any moment. Writing them down explicitly is what makes violations visible and correctable, and what lets new engineers know the rules before accidentally breaking them.

The foundational shift is that infrastructure changes flow through **the same pipeline as application code**: branch, PR, CI, required review, merge, automated apply — never a change applied ad hoc from a console or a personal terminal against a shared environment. This means your Terraform files are the authoritative description of intended state, not documentation you update after clicking; the console is downstream of the code, not the other way around.

The most commonly missed piece of discipline: **reviewing the code diff is not enough — you must review the plan output.** The plan is computed against the *actual current state* of real infrastructure, so two changesets that look identical in HCL can produce completely different plans depending on what's in state at the moment — a tfvars change from six weeks ago that never got applied, or a manually-drifted resource, can silently reshape today's plan into something destructive. A reviewer who approves based only on the HCL diff is signing off on intent, not on consequence. The practical mechanism: CI runs `terraform plan -out=tfplan` and posts or archives the human-readable output as a PR artifact the reviewer reads alongside the code; and critically, that same saved plan file is what CI later applies (`terraform apply tfplan`), so nothing can change between what was reviewed and what actually runs.

**Gated apply** means the merge triggers the apply — never a person deciding to run it. Concretely: triggered by an event (merge, tag, explicit approval step), run by automation holding credentials scoped exactly to what that root module needs (not a personal developer credential that can reach three accounts), and never ad hoc from a laptop against a shared environment. This isn't about distrusting individuals — it's about making the blast radius of any single mistake predictable and bounded, and making every apply auditable through a non-human identity's access logs. Manual applies should remain *possible* for incidents and bootstrapping, but explicitly exceptional, documented, and logged — the default path stays automated.

**"No click-ops"** is the discipline that every infrastructure change goes through code, full stop — because every out-of-band change becomes tomorrow's drift, and the entropy compounds. One console change during an incident is manageable; dozens accumulating across months from multiple people under pressure erode confidence in what the plan output even means, until running a clean plan requires archaeology. It's held by team agreement, not enforced by the cloud provider — when an emergency console change does happen, the rule is: codify it in a PR and import it into state immediately after the emergency resolves.

**Policy as code** runs automated rules against the plan output, after it's produced and before apply, blocking the apply on violation: mandatory tags, no public S3 buckets, no unrestricted ingress on sensitive ports, approved regions only, cost thresholds. This is what catches things a human reviewer would miss at scale or that you want as a hard rule rather than a repeated review comment — if the security team is leaving the same PR comment 80% of the time, that comment belongs in a policy tool, not a review thread. Tests verify your Terraform does what you intended; policies verify what you intended actually meets the organization's rules — a plan can pass the first and fail the second.

Structuring **state for bounded blast radius** is the Level 8 composition discipline revisited at scale: the right decomposition boundary is "resources always changed together, by the same team, at the same cadence, with the same blast-radius tolerance belong in one state — everything else belongs in a separate state." A monolithic state spanning multiple teams means any one team's mistake, or one corrupted state file, threatens everyone.

A **written, tested recovery story** answers, without hesitation, "if this state file were deleted or corrupted right now, what would we do?" Versioned remote backends give you a first line of defense (restore a previous version), but you also need a documented path for when the backup itself is wrong or when real infrastructure has drifted significantly from even a good backup — which may mean re-importing resources under incident conditions, at speed. The runbook only counts once it's been actually rehearsed in a non-production simulation; untested recovery plans reveal their gaps exactly when you can least afford it.

Finally, know what **transfers and what doesn't**. Transferable to Pulumi, CloudFormation, CDK, and any other serious IaC tool: PR-gated changes, plan/preview as the review artifact, gated automated apply with controlled credentials, policy-as-code checks before apply, state decomposition to bound blast radius, and the no-click-ops discipline — none of these are Terraform-specific; they're organizational patterns around any declarative tool that maintains state. What is Terraform-specific and will not transfer directly: HCL syntax, the `.tfstate` file's JSON schema, the exact CLI commands, and the specific provider registry ecosystem. If you ever migrate off Terraform, the hard part is rarely the concepts — it's the state migration, importing running infrastructure resource-by-resource into the new tool's tracking. As always with fast-evolving ecosystems, confirm specific tool integrations and behaviors against current documentation.

### Prove it

Write a one-page operating model for an organization running Terraform: the PR-to-applied-prod flow (review of plan output, gated automated apply, no laptop applies), what policy checks run before apply, how state is structured to bound blast radius, the recovery story for lost state, and which principles you'd carry unchanged to a non-Terraform IaC tool.

---

## Glossary

**Access control** — The policy layer governing which humans or machines may read/write the state file or run Terraform operations. First-class security concern because state holds plaintext secrets.

**Argument** — A key-value pair inside a block body that configures a property; a value you supply (e.g., `region = "us-east-1"`).

**Attribute** — A value a resource exposes after creation, either one you set or one the provider returns (an auto-assigned ID). Referenced via `type.name.attribute`.

**Authoritative state** — The principle that the state file is the single source of truth for what Terraform manages; unmanaged resources are invisible, vanished resources trigger recreates.

**Backend migration** — Moving state from one backend to another by changing the `backend` block and running `terraform init` (which prompts to copy state).

**Blast radius** — The maximum scope of damage a single apply (or lost state, or destroy) can cause. Bounded by splitting into smaller layers/states.

**Block** — HCL's fundamental structural unit: a type keyword, optional labels, and a `{ }` body.

**Cached attributes** — Attribute values Terraform stored from the last successful apply/refresh; used to compute diffs without always calling the provider.

**Child module** — A module called by another module via a `module` block; receives inputs, does work, exposes outputs, with no knowledge of its caller.

**CI (continuous integration)** — Automated pipeline running on PRs/merges; in Terraform workflows, typically runs `fmt`, `validate`, and `plan`, posting plan output for review.

**CLI workspace** — A named slot inside one backend holding its own state, created via `terraform workspace new`. Not the same as Terraform Cloud workspaces.

**Code review** — A second engineer reading and approving a change before apply; in IaC, must include reading the plan output.

**Codify** — Writing config to match a drifted (manually made) real-world change, then importing/applying so the next plan is a no-op.

**Composition** — Splitting a large Terraform footprint into multiple smaller root modules ("layers") sharing outputs via `terraform_remote_state` or explicit variables.

**Concurrent apply** — Two or more applies running against the same state simultaneously; corrupts state without locking.

**count** — A meta-argument creating N instances indexed by position (`name[0]`, `[1]`, ...). Brittle when items are inserted/removed from the middle.

**create_before_destroy** — A `lifecycle` argument reversing default replacement order: create the new resource first, then destroy the old.

**Create** — The plan action (`+`) that provisions a new resource.

**Declarative** — Describing the desired end state, letting the tool figure out the steps. Contrast: imperative.

**Default** — The fallback value for an optional variable; a variable with no default is required.

**depends_on** — An explicit meta-argument forcing an ordering when no attribute reference implies it. Use sparingly.

**Directory-per-environment** — A layout giving each environment its own directory, backend, and state — strong isolation at some cost of duplication.

**Divergence** — See Drift.

**Drift** — A discrepancy between what state/config say should exist and what's actually running, caused by out-of-band changes. Detected via `plan`'s refresh phase.

**Encryption at rest** — Storing state in encrypted form so raw bytes aren't plaintext to anyone with storage-layer access.

**Environment isolation** — The guarantee that an apply in one environment cannot affect another; achieved via separate state, accounts, or IAM roles.

**Environment variable (TF_VAR_)** — A shell variable prefixed `TF_VAR_` that sets the matching input variable's value; standard for CI secret injection.

**for_each** — A meta-argument creating one instance per map/set key, addressed by that key. Stable under insertion/removal, unlike `count`.

**ForceNew** — A provider-level annotation marking an attribute as immutable once set; changing it forces a replace, shown as `-/+` in plan output.

**Gated apply** — An apply that proceeds only after explicit approval (human or automated), typically implemented as a CI required check applying a saved plan file.

**Git ref / version pin** — A pointer to a specific commit/tag/branch used as a module source; pinning to a tag gives reproducibility, a branch does not.

**Guardrails** — Automated or organizational checks preventing changes that violate standards (e.g., blocking public buckets).

**HCL (HashiCorp Configuration Language)** — Terraform's configuration language: block-structured, human-writable, diffable, machine-parseable.

**Implicit dependency** — A dependency Terraform infers because one resource's argument references another's attribute; no `depends_on` needed.

**Imperative** — Describing step-by-step procedure rather than desired state. Contrast: declarative.

**Import block** — A declarative HCL block (`import { to = ...; id = ... }`, from Terraform 1.5) bringing an existing resource under management; largely supersedes the CLI `terraform import` command.

**Index churn / renumbering** — The `count`-specific problem where removing a middle item shifts every subsequent index, causing unnecessary destroy/recreate.

**Infrastructure as Code (IaC)** — Managing infrastructure via machine-readable, version-controlled configuration rather than manual processes.

**Input variable** — A typed, declared parameter (`variable` block) letting callers pass values into a configuration or module.

**Layer** — A self-contained root module owning one logical concern (network, data, app), publishing outputs for other layers.

**lifecycle** — A nested block controlling special resource behaviors: `create_before_destroy`, `prevent_destroy`, `ignore_changes`, `replace_triggered_by`.

**Locals** — Named, derived intermediate values (`locals` block); computed from variables/other locals/attributes; cannot be overridden by callers.

**Lock** — A short-lived claim a backend grants to the process running a plan/apply, preventing concurrent writes; released automatically on completion.

**Meta-argument** — An argument Terraform itself recognizes (`count`, `for_each`, `depends_on`, `provider`, `lifecycle`), controlling framework-level behavior rather than provider config.

**Module** — A reusable directory of Terraform config with declared inputs/outputs; the primary unit of abstraction and reuse.

**Module registry** — A versioned catalog of published modules (e.g., registry.terraform.io); modules can be pinned to a version string.

**Module source** — The `source` argument telling Terraform where to find a module's files: registry path, local path, Git URL, etc.

**Monolithic state** — A single state file tracking all resources for a large system/all environments; increases blast radius and lock contention.

**No click-ops** — The discipline of never manually changing Terraform-managed infrastructure outside Terraform; violations become drift.

**null_resource / terraform_data** — Placeholder resources with no real infrastructure, used to attach provisioners or sequence side effects; `terraform_data` is the provider-free successor to `null_resource`.

**Out-of-band change** — Any modification made outside Terraform (console, CLI, another tool); the primary cause of drift.

**Output** — A declared value (`output` block) printed after apply, stored in state, and consumable by other configurations via `terraform_remote_state`.

**Plan artifact** — The binary file from `terraform plan -out=<file>`; applying it guarantees the apply matches exactly what was reviewed.

**Policy as code** — Encoding organizational rules (tags, security, cost, region) as machine-executable checks run against plan output before apply.

**prevent_destroy** — A `lifecycle` argument causing `plan` to error if any change would destroy the annotated resource.

**Provider** — A plugin teaching Terraform to manage a family of resources (AWS, GitHub, random, etc.), authenticating and translating declarations into API calls.

**Provider lock file** — `.terraform.lock.hcl`, written by `init`, recording exact provider versions and hashes; should be committed.

**Pulumi / CloudFormation** — Alternative IaC tools; Pulumi uses general-purpose languages, CloudFormation is AWS-native YAML/JSON. Core IaC principles transfer across all three; syntax and state formats do not.

**Real resource ID** — The identifier the cloud provider assigns at creation (ARN, resource name, etc.), stored in state so Terraform can manage the resource later.

**Refactor** — A structural config change (rename, move into a module) not intended to change real infrastructure; requires `state mv` or `moved` blocks to avoid unintended destroy/recreate.

**Refresh** — The first phase of `plan`, where Terraform queries provider APIs for current real-world state before diffing against config.

**Remote backend** — A backend storing state remotely (S3, GCS, a managed service) rather than locally, enabling sharing, locking, encryption, and access control.

**Replacement** — A plan action (`-/+` or `+/-`) destroying and recreating a resource, triggered by a `ForceNew` attribute change.

**required_providers** — A block inside `terraform {}` declaring needed providers, their source, and version constraints.

**Resource** — The fundamental unit of managed infrastructure, declared with a `resource` block; has a type, a local name, and arguments.

**Resource address** — The unique identifier for a resource instance (`aws_instance.web`, `module.net.aws_subnet.public[0]`), used in plan output, state commands, and `-target`.

**Revert** — Restoring infrastructure to the configured state after drift, by re-applying without changing config; no built-in "undo."

**Root module** — The directory you run `plan`/`apply` from; the entry point calling zero or more child modules.

**Saved plan (-out)** — See Plan artifact.

**Sensitive** — A `variable`/`output` argument redacting the value from CLI output and logs; does *not* encrypt it in state.

**State file** — The JSON document (`terraform.tfstate` or remote equivalent) mapping resource addresses to real IDs and cached attributes.

**State locking** — See Lock.

**State recovery** — Restoring/repairing state after loss or corruption, ideally from versioned backend backups rather than reconstruction.

**Stuck lock** — A lock left behind because its holding process crashed or was killed; blocks all future operations until safely `force-unlock`ed.

**terraform apply** — Executes a plan's changes, calling provider APIs and updating state; without a saved plan file it implicitly plans first and prompts.

**terraform destroy** — Plans and applies destruction of everything tracked in current state; the inverse of apply.

**terraform import** — The older CLI command bringing an existing resource under management by ID; does not generate config. Largely superseded by import blocks.

**terraform init** — Prepares a working directory: downloads providers, initializes the backend, installs modules; must run before other commands and after dependency changes.

**terraform plan** — Computes and displays proposed changes without making them; the primary review artifact.

**terraform state list / show / mv / rm** — The four safe state subcommands: enumerate addresses; inspect one resource's cached attributes; rename an address without touching the real resource; remove an entry without destroying the real resource.

**terraform_remote_state** — A data source reading another root module's remote state outputs; the standard way one stack consumes another's published IDs.

**tfvars** — Files (`.tfvars`, `.tfvars.json`) supplying variable values; `terraform.tfvars` and `*.auto.tfvars` auto-load, others need `-var-file`.

**Transferable principles** — The tool-agnostic IaC disciplines (declarative state, plan-before-apply, review gates, drift detection, policy as code) that carry to any IaC tool.

**Type constraint** — The `type` argument on a variable restricting acceptable values, catching mistakes at plan time rather than deep in a provider error.

**Update in place** — A plan action (`~`) changing attributes via the provider's update API without destroying the resource.

**Validation** — A `variable` block's `condition`/`error_message` pair enforcing constraints beyond what the type system expresses.

**Variable precedence** — The resolution order for competing variable sources, lowest to highest: default → `terraform.tfvars`/`*.auto.tfvars` → `-var-file` → `-var` → `TF_VAR_` environment variable.

**Version constraint** — A string restricting acceptable provider/module versions (e.g., `~> 5.0`, `>= 4.0, < 5.0`).
