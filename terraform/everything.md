Terraform. Everything, in order.

This is every file in this folder joined into one continuous read, in the order to walk through it. Nothing has been removed except code blocks, tables and diagrams, which do not read aloud. The original files are unchanged. Source links are below; the spoken text starts after them.

Source files in order:

1. [Index](https://github.com/benstrumeyer/Study-Guide/blob/main/terraform/_index.md)
2. [Rubric](https://github.com/benstrumeyer/Study-Guide/blob/main/terraform/rubric.md)
3. [Concepts](https://github.com/benstrumeyer/Study-Guide/blob/main/terraform/concepts.md)
4. [High Level Lesson](https://github.com/benstrumeyer/Study-Guide/blob/main/terraform/high-level-lesson.md)
5. [What Iac Is And The First Apply](https://github.com/benstrumeyer/Study-Guide/blob/main/terraform/lessons/L01-what-iac-is-and-the-first-apply.md)
6. [Providers Resources And Hcl](https://github.com/benstrumeyer/Study-Guide/blob/main/terraform/lessons/L02-providers-resources-and-hcl.md)
7. [The Plan Apply Destroy Lifecycle](https://github.com/benstrumeyer/Study-Guide/blob/main/terraform/lessons/L03-the-plan-apply-destroy-lifecycle.md)
8. [Variables Outputs And Locals](https://github.com/benstrumeyer/Study-Guide/blob/main/terraform/lessons/L04-variables-outputs-and-locals.md)
9. [State The Source Of Truth](https://github.com/benstrumeyer/Study-Guide/blob/main/terraform/lessons/L05-state-the-source-of-truth.md)
10. [Remote State And Locking](https://github.com/benstrumeyer/Study-Guide/blob/main/terraform/lessons/L06-remote-state-and-locking.md)
11. [Modules Reusable Infrastructure](https://github.com/benstrumeyer/Study-Guide/blob/main/terraform/lessons/L07-modules-reusable-infrastructure.md)
12. [Workspaces Environments And Composition](https://github.com/benstrumeyer/Study-Guide/blob/main/terraform/lessons/L08-workspaces-environments-and-composition.md)
13. [Drift Import And Reconciling Reality](https://github.com/benstrumeyer/Study-Guide/blob/main/terraform/lessons/L09-drift-import-and-reconciling-reality.md)
14. [Iac Discipline At Scale](https://github.com/benstrumeyer/Study-Guide/blob/main/terraform/lessons/L10-iac-discipline-at-scale.md)
15. [Debug](https://github.com/benstrumeyer/Study-Guide/blob/main/terraform/debug.md)
16. [Tools](https://github.com/benstrumeyer/Study-Guide/blob/main/terraform/tools.md)
17. [Dictionary](https://github.com/benstrumeyer/Study-Guide/blob/main/terraform/dictionary.md)


Part 1. Index.

Terraform, Infrastructure as Code.
Infrastructure without IaC is archaeology, Terraform makes it a reviewable, repeatable, version controlled artifact, from your first apply to running it safely for an org.

Map.
Rubric (rate yourself 1 10)
Concepts ladder (the route up)
Dictionary (every term)

Lessons.
L01: what iac is and the first apply
L02: providers, resources, and hcl
L03: the plan/apply/destroy lifecycle
L04: variables, outputs, and locals
L05: state: the source of truth
L06: remote state and locking
L07: modules: reusable infrastructure
L08: workspaces, environments, and composition
L09: drift, import, and reconciling reality
L10: iac discipline at scale: review, ci, and policy


Part 2. Rubric.

Terraform, Infrastructure as Code: 1, 10 Self Assessment Rubric.

Terraform is one of those tools where a beginner can stand up real cloud infrastructure in an afternoon, and yet the difference between that beginner and someone who can safely run Terraform for a 50 engineer organization is enormous, and most of that difference lives in things you cannot see in a demo: state, drift, locking, blast radius, and review discipline. This rubric is a diagnostic, not a gate. Rate yourself by what you can actually do on demand without looking it up, not by what you've read about. If a level describes something you couldn't whiteboard or perform live, that's your ceiling, and that's exactly where to study next.

Each level names one concrete capability anchor: something you can perform or explain, not a vague sense of familiarity. Verify any specific command names, flags, or version specific behaviors against current Terraform documentation, since defaults and syntax evolve across releases.

How to use this: Find the highest level where you'd pass a live, hands on test without looking anything up, including the parts that don't show in a happy path demo, like recovering a stuck lock or importing a click created resource. That's your honest score. The level above it is your next study target. Treat every specific command, flag, and behavioral claim here as something to confirm against current Terraform documentation, because the tool evolves.


Part 3. Concepts.

Terraform, Infrastructure as Code: The CONCEPTS Ladder.

Terraform lets you describe infrastructure, servers, networks, databases, DNS records, permissions, SaaS configuration, as text files you commit to version control, then create and change that infrastructure by running a tool against those files. The promise is simple and large: infrastructure without IaC is archaeology, a pile of hand clicked resources nobody can fully explain or reproduce; infrastructure with IaC is a reviewable, repeatable, version controlled artifact. This ladder climbs from your first apply to running Terraform safely for an entire organization, in ten rungs. Each rung depends on the ones before it, the later rungs about state, drift, and discipline only make sense once the earlier mechanics are solid, so work through them in order. The principles here transfer to Pulumi, CloudFormation, and other IaC systems, but the concrete mechanics are Terraform's.

Rung 1, Beginner What IaC Is and the First Apply.

Cluster: What Infrastructure as Code means and why it beats the console (source of truth, version control, repeatability); declarative vs. imperative (you describe the desired what, not the steps); the core loop becomes plan becomes apply becomes destroy; reading the plan summary; where the result gets recorded.

Clicking resources into existence in a cloud console is fast and feels productive, but it leaves no record of intent: six months later nobody can say why a setting is what it is, or recreate the environment in a new region without rediscovering every click. Infrastructure as Code replaces that with configuration files that are the source of truth, committed to Git, reviewed in pull requests, and reproducible on demand. Terraform's model is declarative: you write what you want to exist (a virtual machine of this size, in this network, with these tags), and Terraform figures out the API calls to make it so, rather than you scripting each step imperatively.

The everyday loop is four commands. prepares a working directory (downloading the plugins it needs). shows you what would change, as counts of resources to add, change, and destroy, plus a line by line diff. makes those changes after you confirm. tears down everything the configuration manages. The outcome of an apply is recorded in state (Rung 5), which is how the next plan knows what already exists.

Handle: Write a minimal configuration that creates one real resource, run init/plan/apply, read and explain the plan summary out loud, then destroy it, and write one paragraph on why this is reproducible in a way that console clicking is not.

Rung 2, Beginner Providers, Resources, and HCL.

Cluster: Reading and writing HCL (blocks, arguments, strings/numbers/lists/maps); the form; what a provider is (a plugin wrapping a platform's API) and declaring + version pinning providers; downloading providers; referencing one resource's attribute from another (type.name.attribute) and how that creates an implicit dependency; arguments you set vs. attributes Terraform computes.

HCL, HashiCorp Configuration Language, is the syntax you write Terraform in. Its unit is the block: declares a resource of a given type with a local name, and inside the braces you set arguments. Values can be strings, numbers, booleans, lists, and maps, and you'll compose them constantly. A provider is the plugin that teaches Terraform how to talk to a particular platform's API, AWS, Azure, GCP, Cloudflare, GitHub, and hundreds more, including non cloud systems. You declare which providers and which versions you require, and downloads them into the working directory.

The move that makes configurations into graphs rather than flat lists is referencing: when you write, you're reading a computed attribute of one resource into the argument of another. Terraform notices this reference and infers that the subnet must be created before the instance, an implicit dependency. Distinguishing the two kinds of fields matters: arguments are inputs you supply; attributes are values Terraform learns only after creating the resource (like an auto assigned ID), and you can only reference those after the fact.

Handle: Declare and version pin a provider, create two resources where the second references a computed attribute of the first, and explain how that reference (not a manual ordering) determines creation order.

Rung 3, Novice The Plan/Apply/Destroy Lifecycle.

Cluster: plan as a safety contract you actually read; the refresh diff act loop (read real state, compare to config + recorded state, produce a plan); create vs. in place update vs. replacement (destroy and recreate, the symbol) vs. destroy; what forces a replacement; saving a plan to a file and applying exactly that plan; the danger of destroy in shared environments; as a deliberate escape hatch, not a habit.

The single most important habit in Terraform is reading the plan. performs a refresh (querying the real platform for the current state of everything it manages), diffs that against your configuration and the recorded state, and prints exactly what it intends to do. Learn to read the symbols: create, destroy, update in place, and (or with create before destroy) replace, destroy the existing resource and create a new one. Replacement is the dangerous case, because some argument changes cannot be done in place (a name that's immutable, a property that requires recreating the resource), and a replace can mean downtime or data loss.

Treat the plan as a contract. The professional pattern is to save the plan, review it (or have CI review it), then to apply exactly what you reviewed, eliminating the race where reality changes between plan and apply. is the inverse of apply and removes everything in scope; in a shared environment that's a loaded gun, so understand its blast radius before running it. lets you act on a subset of resources, but it's an escape hatch for surgical fixes, not a normal workflow, overusing it produces partial, inconsistent applies.

Handle: Produce a plan that shows a create, an in place update, and a replacement, explain what forces the replacement, save the plan to a file, and apply that saved plan so what ran is exactly what you reviewed.

Rung 4, Novice Variables, Outputs, and Locals.

Cluster: Input variables with type, default, description, and validation; locals for derived/intermediate values; outputs to expose results to humans and other configurations; variable source precedence (defaults / env vars); variable vs. local vs. output; sensitive (hides from output, does not encrypt state).

Hardcoding values into a configuration makes it un reusable and entangles environments. Input variables are the parameters: declare them with a type (string, number, list, map, object), a default where appropriate, a description so the next person knows what it's for, and validation blocks to reject bad input early (an instance count that must be positive, a region that must be in an allowed set). Locals are derived values computed once and reused, a naming convention assembled from a prefix and environment, say, so you don't repeat an expression across the file. Outputs expose results: a created load balancer's DNS name printed for a human, or a VPC ID handed to another configuration.

Two things trip people up. First, precedence: a variable's value can come from several sources, and they layer, the default is the floor, files and environment variables and flags override it in a defined order, so when a value isn't what you expected, knowing the precedence tells you where it came from. Second, sensitive: marking a variable or output sensitive stops Terraform from printing it in CLI output and logs, which is good hygiene, but it does not encrypt the value in the state file, sensitive data still lands in state in plaintext, which is why state itself must be protected (Rungs 5, 6).

Handle: Parameterize a configuration with typed, validated input variables, compute a naming convention in locals, expose a result as an output, and demonstrate variable precedence by overriding a default from a file and again from the command line.

Rung 5, Intermediate State: The Source of Truth.

Cluster: What the state file is (a map from config resource addresses to real world IDs plus cached attributes); why state, not the cloud, not the code alone, is how Terraform knows what it manages; why state is sensitive (plaintext secrets) and why hand editing is dangerous; / show / mv / rm; resource addresses; what happens when state is lost or diverges.

Terraform's least visible but most important concept is state. When Terraform creates a resource, it records a mapping: this configuration address (aws instance.web) corresponds to that real world resource ID, with these last known attribute values. The state file is that ledger. It's why Terraform doesn't recreate your whole infrastructure on every apply, it consults state to know what already exists and what it owns. This also means state is authoritative in a specific sense: a resource Terraform doesn't have in state is a resource it doesn't think it manages, even if your code mentions it; and a resource in state that's gone from the cloud will show up as something to recreate.

A ledger entry, simplified, maps an address to a real ID and its cached attributes:

Because state caches attributes, it routinely contains secrets, database passwords, generated keys, in plaintext, which is the first reason to treat it as sensitive and never commit it to a public repo. Hand editing the JSON is a foot gun; instead, use the safe surgical tools. enumerates what's managed; inspects one resource; renames or moves a resource within or between states without destroying it (essential when you refactor code and an address changes); tells Terraform to forget a resource, remove it from state without deleting the real thing (the setup for re importing it elsewhere). Knowing exactly when each applies is what separates confident refactoring from accidental destruction.

Handle: Refactor a configuration so a resource's address changes, use to move it in state so the next plan is a clean no op (not a destroy and recreate), and explain what would have happened without the move.

Rung 6, Intermediate Remote State and Locking.

Cluster: Why local state fails a team (no sharing, no locking, easy to lose); configuring a remote backend (object storage + lock, a managed Terraform service, or equivalent); state locking (concurrent applies must not collide; the backend holds a lock for the operation); stuck locks and safe; encrypting and access controlling remote state because it holds secrets.

A state file on one engineer's laptop is fine for a solo experiment and disastrous for a team. Nobody else can see it, two people can't safely apply, and one lost laptop loses the map of your infrastructure. The fix is a remote backend: state lives in shared, durable, access controlled storage, object storage (with a separate lock mechanism), a managed Terraform service, or an equivalent, so the whole team reads and writes the same authoritative state. Configuring the backend is a one time setup that changes nothing about how you write resources; it changes where the ledger lives.

The non negotiable companion to shared state is locking. If two applies run against the same state at once, they can corrupt it or make conflicting changes. So the backend takes a lock for the duration of a state mutating operation, and a second operation waits or fails fast rather than racing. You should know the failure mode: a crashed or interrupted run can leave a stuck lock, blocking everyone, and releases it, but only after you've confirmed no operation is actually still running, because force unlocking a live operation reintroduces exactly the corruption locking prevents. And because remote state still contains plaintext secrets, it must be encrypted at rest and tightly access controlled.

Handle: Migrate a configuration from local to a remote backend with locking, prove that a concurrent operation is blocked by the lock, and write down the exact, safe procedure for diagnosing and clearing a stuck lock.

Rung 7, Advanced Modules: Reusable Infrastructure.

Cluster: A module as a directory of config with defined inputs (variables) and outputs; root module vs. child modules; designing a small, intentional module interface that hides implementation; versioning modules from a registry or Git ref and why unpinned sources are a supply chain/reproducibility risk; count vs. for each for instantiating resources and modules; why for each (keyed by a stable map) is usually safer than count (positional) when collections change.

A module is nothing exotic: it's a directory of Terraform configuration with declared input variables and outputs. Every configuration is already a module, the root module is the one you run Terraform in, and it can call child modules to compose larger systems from reusable pieces. The craft of modules is interface design: a good module exposes a small, deliberate set of inputs and outputs and hides its internals, the same way a good function signature hides its body. That lets you build a "standard network" or "standard service" once and reuse it across teams without everyone relearning the details.

Reuse only works if it's reproducible, which means versioning: pull modules from a registry or a pinned Git ref (a tag or commit), so a consumer locks to a known good version and an upstream change can't silently alter their infrastructure on the next apply, an unpinned module source is both a reproducibility hazard and a supply chain risk. For creating many similar resources or module instances, you have two meta arguments: count makes a positional list, and for each makes a keyed map. Prefer for each when the set can change, because items are tracked by stable key rather than index, removing the middle item of a count list renumbers everything after it, causing Terraform to destroy and recreate unrelated resources, while a for each keyed by name only touches the item you removed.

Handle: Build a small module with a clean input/output interface, consume it from a root module pinned to a specific version, instantiate it multiple times with for each, then remove a middle instance and show that only that instance is affected (contrast with what count would have done).

Rung 8, Advanced Workspaces, Environments, and Composition.

Cluster: Standing up dev/staging/prod without copy paste and without entangling environments; CLI workspaces (one config, multiple state instances) vs. directory per environment (separate state, separate backends, explicit per env variables) and the real tradeoffs; why many teams isolate prod with separate state; composing layers by passing one configuration's outputs into another (terraform remote state or explicit inputs); keeping each layer's blast radius small; avoiding one monolithic state.

Real systems have environments, dev, staging, prod, and the naive approaches both fail. Copy pasting the whole configuration per environment guarantees they drift apart. Cramming all environments into one state guarantees that a single apply can damage production while you meant to touch dev. Terraform gives you two main patterns. CLI workspaces keep one configuration and switch between multiple named state instances, which is lightweight but keeps everything in one backend and one codebase, easy to fat finger the wrong workspace. The directory per environment pattern gives each environment its own directory, its own backend, and its own variables: more files, but hard isolation, which is why many teams use it specifically to wall off production.

The larger skill is composition. Rather than one giant configuration with one giant state (which locks the whole company on every change and makes blast radius unbounded), you split infrastructure into layers, networking, data, application, each with its own state, and wire them together by passing outputs from one into the next, either via explicit input variables or by reading another configuration's outputs with terraform remote state. Each layer can be planned, reviewed, and applied independently, so a routine application change doesn't risk the network layer, and a failed apply in one layer doesn't lock the others.

Handle: Lay out an application split into at least two layers with separate state, pass an output of the lower layer into the upper layer, and write a short note arguing for either CLI workspaces or directory per environment for your prod isolation, with the specific tradeoff that drove the choice.

Rung 9, Expert Drift, Import, and Reconciling Reality.

Cluster: Drift (out of band change: a console hotfix, another tool, a provider side default) and how plan surfaces it as an unexpected diff; deciding to codify vs. revert drift; bringing pre existing click created resources under management with import / import blocks and reconstructing matching config; lifecycle blocks (prevent destroy, ignore changes, create before destroy); the failure mode where ignore changes silently hides real drift.

The hardest day to day reality is that the cloud changes without Terraform's knowledge. Someone makes a console hotfix at 2 a.m., another tool edits a resource, or a provider applies a new default, now the real world disagrees with state, which is drift. Terraform detects it during the refresh phase of plan: you'll see a diff you didn't author. The skill is deciding what to do: either codify the change (update your configuration to match the new reality, making the drift intentional) or revert it (apply to push reality back to what the code says). Either is fine; silently ignoring it is how environments rot.

Two adjacent capabilities round this out. Import brings resources that were created outside Terraform (the click ops legacy every team inherits) under management: you tell Terraform the resource's real ID and address, via or, more reproducibly, an import block, then reconstruct configuration that matches it until the next plan is a clean no op. And lifecycle blocks let you override default behavior deliberately: prevent destroy guards a critical resource from accidental deletion, create before destroy avoids downtime on replacement, and ignore changes tells Terraform to stop managing certain attributes. That last one is a double edged tool: it's the right answer when an attribute is legitimately managed elsewhere, but it also silently suppresses real drift on those attributes, so use it narrowly and document why.

Handle: Import a resource that was created by hand into Terraform management, reconstruct its configuration until plan shows no changes, then deliberately introduce drift out of band and show how plan detects it, and decide whether to codify or revert.

Rung 10, Master IaC Discipline at Scale: Review, CI, and Policy.

Cluster: Running Terraform safely for an organization; every change through version control + code review with plan output as the review artifact; apply gated and automated from the merged change, never ad hoc from a laptop against prod; policy as code (cost, security, tagging, allowed regions) before apply; state structured for bounded blast radius; a documented recovery story for lost/corrupted state; "no click ops" as discipline not feature; which principles transfer to Pulumi/CloudFormation and which are Terraform specific.

At organizational scale, Terraform's mechanics matter less than the discipline around them. The defining practice is that infrastructure changes flow through the same pipeline as application code: a change is a pull request, the plan runs in CI and its output becomes the artifact reviewers actually approve (you review the plan, not just the diff), and apply is gated, triggered by the merge, run by automation with controlled credentials, never typed ad hoc from an engineer's laptop against production. This is what "no click ops" means: not a feature Terraform enforces, but a rule the team holds, because every out of band change becomes tomorrow's drift and erodes the source of truth.

Around that core you layer the rest. Policy as code checks plans before apply, flagging untagged resources, disallowed regions, oversized instances, or insecure settings, so guardrails are automatic rather than tribal knowledge. State is structured so blast radius is bounded (per the composition in Rung 8), and there's a written, tested recovery procedure for the day state is lost or corrupted, because hope is not a backup strategy. Finally, a master can name what generalizes: declarative desired state, plan before apply, state as the source of truth, drift detection, and review gated apply are concepts that carry directly to Pulumi, CloudFormation, and other IaC systems, while HCL syntax, the specific state file format, and Terraform's exact CLI are the parts that are Terraform specific. Confirm tool specific commands and integrations against current documentation, since the ecosystem evolves quickly.

Handle: Write a one page operating model for an organization running Terraform: how a change goes from PR to applied prod (review of plan output, gated automated apply, no laptop applies), what policy checks run before apply, how state is structured to bound blast radius, the recovery story for lost state, and which principles you'd carry unchanged to a non Terraform IaC tool.


Part 4. High Level Lesson.

Terraform, Infrastructure as Code: The Complete Mini Course.

Terraform lets you describe infrastructure, servers, networks, databases, DNS records, permissions, SaaS configuration, as text files you commit to version control, then create and change that real infrastructure by running a tool against those files. The problem it solves: infrastructure managed by clicking through a cloud console leaves no record of intent. Six months later nobody can say why a setting is what it is, or reproduce the environment in a new region without rediscovering every click. Infrastructure as Code (IaC) replaces that with configuration that is the source of truth, reviewable in pull requests, reproducible on demand, and safe to change because you can see the diff before it happens.

By the end of level 10 you will be able to: write and reason about Terraform configuration from scratch; read a plan well enough to catch a dangerous replacement before it happens; understand state deeply enough to refactor code without destroying real resources; run Terraform safely on a team with shared, locked, remote state; build and version reusable modules; structure multi environment infrastructure so a mistake in dev can't touch prod; detect and resolve drift between your code and reality; and design the review and automation discipline that lets an entire organization run IaC safely. The ten levels build strictly on each other, the later levels about state, drift, and discipline only make sense once the earlier mechanics (HCL, the plan/apply loop, variables) are second nature. Work through them in order. The mechanics here are Terraform's, but the underlying principles, declarative desired state, plan before apply, drift detection, review gated changes, transfer to Pulumi, CloudFormation, and other IaC tools.

How to use this lesson: Read it top to bottom once, out loud if that helps retention, then use it as the reference you return to when you want to rehearse a level or drill into a concept via voice Q&A. Each level ends with a "Prove it" line, a concrete hands on task. Treat any specific command, flag, or version specific behavior as something worth confirming against current Terraform documentation, since the tool evolves.

The 10 Level Map.

Level 1, What IaC Is and the First Apply.

Capability: Explain, without hesitation, why IaC beats console clicking; write a minimal one resource configuration and run it through the full loop; explain what "declarative" means and where the result gets recorded.

Concepts in this level's cluster: what IaC means and why it beats the console (source of truth, version control, repeatability); declarative vs. imperative; the four command loop; reading the plan summary; where the result gets recorded.

Teaching.

Clicking infrastructure into existence in a cloud console is fast and feels productive, but it is a whiteboard, not a blueprint, great for trying things, terrible for remembering them. Every security group rule or subnet you click into existence produces a real resource and zero documentation about how it got there. That knowledge lives in one person's head; when they leave, it's gone, and reproducing the environment becomes archaeology. Infrastructure as Code replaces that with configuration files that are the source of truth: committed to Git, reviewed in pull requests, reproducible on demand. This shift has concrete consequences, reviewability (a proposed change is a PR someone can read and question before it touches anything real), history (Git's log becomes your infrastructure's changelog), and consistency across environments (dev/staging/prod become derived from the same recipe rather than independently hand built).

The core distinction underneath all of this is declarative vs. imperative. Imperative automation describes a procedure, do this, then this, then this, and running it twice can fail, duplicate things, or leave you in an undefined in between state. Terraform's model is declarative: you describe the desired end state ("there should be an S3 bucket with versioning enabled"), and Terraform figures out the gap between that and what currently exists, then closes it with the minimum necessary API calls. Run it against an already correct environment and it's a safe no op. This also means you can reason about your infrastructure by reading the config, it doesn't require mentally simulating a script.

The everyday workflow is four commands, and understanding what each one actually does, not just which button to press, prevents most beginner mistakes.
prepares the working directory: it reads your config, figures out which providers you need, downloads their plugins into a hidden directory, and writes a lock file  recording the exact provider versions used. Think of it as for Terraform. It must run before anything else, and must run again whenever you add or change a provider, it is not a one time setup step.
is Terraform's "show your work" step. It reconciles your config against the real world and produces a structured diff: what would be created, changed, or destroyed. Nothing changes yet, it's a proposal. The bottom line, e.g., is the first thing to read; it should match your mental model before you go further.
executes the plan after you confirm (you must type the literal word "yes"). It calls provider APIs in dependency order and records what happened in the state file. It can fail partway through, re running afterward is safe, since Terraform won't try to recreate what already exists and is already recorded.
is the inverse: it tears down everything the configuration currently manages, after showing you a plan and asking for confirmation. Extremely useful for tearing down learning sandboxes; a loaded gun in shared or production environments.

The outcome of a successful apply is recorded in the state file (terraform.tfstate), Terraform's memory of what it created and the real world IDs involved. Without it, Terraform has no idea what already exists, and the next plan would be wrong. Two things to hold onto for now: state often contains secrets in plaintext, so it should never be committed to a public repo or hand edited; the full depth of why comes at Level 5.

Prove it.

Write a minimal configuration that creates one real resource (the credential free provider's random pet resource is a safe first choice). Run init, plan, apply, reading the plan summary out loud before confirming, then destroy. Write one paragraph explaining why this is reproducible in a way console clicking never was: the config is a text file in version control; anyone with access can run the same two commands and get the same result; nothing lives only in your head.

Level 2, Providers, Resources, and HCL.

Capability: Read and write basic HCL (blocks, arguments, primitive/collection types); understand what a provider is and how to declare and version pin one; reference one resource's computed attribute from another and explain why that reference, not manual ordering, determines creation order; distinguish arguments from attributes.

Concepts in this level's cluster: reading/writing HCL; the form; providers as API plugins, declaring + version pinning them; downloading providers; referencing attributes and the implicit dependency this creates; arguments vs. attributes.

Teaching.

Terraform is a general contractor that doesn't personally speak the API dialect of AWS, GitHub, or any of the hundreds of platforms people manage with it, it coordinates, and it hires specialists. A provider is that specialist: a downloadable plugin that knows how to authenticate to a specific platform's API, translate your declarations into API calls, and hand back real world results. Providers aren't limited to clouds, there are providers for DNS registrars, databases, version control systems, and even for generating random values or writing local files. "Provider" just means "a plugin that manages some external API's create/read/update/delete lifecycle."

HCL (HashiCorp Configuration Language) is the order form you fill out. Its structural unit is the block: a type keyword, optional labels, and a body in curly braces. Inside a block, arguments are key value pairs you supply. HCL's value types are strings (with interpolation), numbers, booleans, lists, maps, and null. Comments use or.

For resources, the syntax is always. The type (aws vpc) identifies the kind of thing and hints at the provider; the local name is a label you choose that only has meaning inside your configuration, it is not the real world name. Together, type and local name form the resource address (aws vpc.main), the identifier you'll see in plan output, state, and your own references. Keep two mental buckets separate: names in HCL are your handles for wiring config together; names in the cloud  are assigned by the API and live in state.

Providers must be declared before use. Inside a block, a required providers block names each provider's source (registry address, e.g. ) and a version constraint. Version constraints use operators like (exact), and the common, the "pessimistic constraint" that pins the leftmost segment and allows the rightmost to increment (patch releases yes, minor/major bumps no). After init downloads providers, it writes, recording the exact version and a cryptographic hash, commit this file so every teammate and CI run uses an identical, verified binary. A block then supplies configuration like region and (ideally via environment variables, not hardcoded) authentication.

The most important mechanical idea in this level is referencing attributes, which is how Terraform builds its dependency graph without you ever writing an explicit order. Resources have two categories of values. Arguments are what you supply. Attributes are what Terraform learns after creation (or sometimes can compute before), an auto assigned ID, an ARN, a domain name. You reference an attribute with syntax. When Terraform parses this, it does two things at once: resolves the value, and infers that aws subnet.main must be created before whatever resource contains the reference. This is an implicit dependency, Terraform builds a directed acyclic graph from all such references and walks it in topological order. You are not writing a sequential script; you're describing a web of relationships, and Terraform sequences it. In a plan, attributes not yet known show as, this is normal, not an error; it just means the value depends on a not yet existing resource.

Occasionally two resources depend on each other without any attribute reference expressing it (e.g., an IAM policy attachment whose effect on another resource has no visible attribute link). For those rare cases HCL provides, an explicit meta argument. Use it sparingly, it's a blunter, less self documenting tool than a natural reference, and can interfere with parallelization. If you're reaching for it often, you're probably missing a cleaner reference.

Prove it.

Declare and version pin a provider. Create two resources where the second references a computed attribute of the first (e.g., a subnet referencing a VPC's id). Run init then plan, and explain out loud how that reference, not any manual ordering you wrote, determined the creation order Terraform inferred.

Level 3, The Plan/Apply/Destroy Lifecycle.

Capability: Treat plan as a safety contract read in full every time; explain the refresh diff act loop; recognize create vs. in place update vs. replacement vs. destroy in plan output and explain what forces a replacement; save a plan to a file and apply exactly that file; understand why destroy is dangerous in shared environments and why is an escape hatch, not a habit.

Concepts in this level's cluster: plan as a safety contract; the refresh diff act loop; create vs. update vs. replacement vs. destroy; what forces replacement; saving and applying an exact plan; the danger of destroy; as deliberate escape hatch.

Teaching.

Reading a Terraform plan should feel like reading a surgeon's pre op briefing, not signing a blank consent form. runs three phases every time. Refresh: Terraform calls provider APIs to learn the current real world state of everything it manages, reconciling the state file's picture with reality (a flag can skip this for speed in huge environments, but then you're planning against stale data, don't make it routine). Diff: it compares that live picture and your configuration, resource by resource. Act: it produces the ordered list of proposed actions, the plan itself. Nothing has happened to real infrastructure yet; the plan is a proposal you read before consenting.

Four symbols cover every possible action. create, a resource exists in config but not in state; purely additive. update in place, attributes differ but the provider can change them without destroying the resource; the resource keeps its real world ID; the least disruptive kind of change. (or ) replace, some attribute changed that the provider cannot update in place, so Terraform must destroy the existing resource and create a new one. This is the dangerous case: the new resource gets a different ID, possibly a different IP, a different ARN; anything downstream pointing at the old resource by ID can break, and stateful resources (databases, volumes) can lose data. Terraform annotates the triggering attribute with, always read that line; it tells you whether the destructive step was intentional or an accidental side effect of a change that looked cosmetic. destroy, a resource is in state but no longer in config; Terraform will delete it. An unexpected destroy is a serious signal, often it means a resource block was accidentally deleted, or a refactor changed an address without a corresponding (Level 5).

What forces a replacement is the provider's ForceNew annotation on a given argument, the provider's declaration that the underlying API doesn't support updating that attribute in place; it's immutable once set. Common illustrative examples: an EC2 instance's AMI ID, many resources' availability zone, sometimes a resource's name. The pattern to watch for is: you changed what looked like a metadata tweak, and the plan shows instead of, that's the provider telling you the change is bigger than it looks.

The professional habit that eliminates a subtle race condition is followed by. Without, if you plan, walk away, and later run a bare apply, Terraform re plans against whatever the configuration and real world look like at that moment, which may not be what you reviewed, especially on a shared configuration where a colleague pushed a change in between. Saving the plan to a binary file and applying that exact file guarantees what you reviewed is what runs. A stale saved plan (state changed since it was computed) is detected and rejected at apply time as a safety mechanism, not a bug. In CI/CD, this becomes: plan in one step, artifact the file, require human approval, apply the file in a later step.

is the inverse of apply, a plan and apply where everything in scope is marked for deletion. It is a clean, useful tool for tearing down personal sandboxes, and a large blast radius hazard in shared or production environments, where it can delete every resource in a root module simultaneously. It takes the same and flags as plan/apply.

restricts a plan or apply to one resource (or module), ignoring everything else. It's tempting when you're in a hurry, but because the dependency graph is interdependent, applying only part of it can leave state in an inconsistent intermediate condition. Legitimate uses are narrow: recovering from a partially failed apply, or a targeted fix during an import. It is not a shortcut for "I don't want to think about the rest of the plan right now", if the full plan shows something unwanted, the fix is understanding and correcting the configuration, not hiding the unwanted part with.

Prove it.

Produce a plan showing a create, an in place update, and a replacement (find a ForceNew attribute in your provider's docs to trigger the last one). Explain what forced the replacement by reading the annotation. Save the plan to a file with and apply exactly that file so what ran is exactly what you reviewed.

Level 4, Variables, Outputs, and Locals.

Capability: Parameterize configurations with typed, validated input variables; compute derived values with locals; expose results with outputs; know and predict the precedence order across variable sources; understand that sensitive hides values from display but does not encrypt them in state.

Concepts in this level's cluster: input variables (type, default, description, validation); locals for derived values; outputs for humans and other configs; variable source precedence; variable vs. local vs. output; sensitive as a display filter, not encryption.

Teaching.

Think of a configuration as a machine with a front panel of dials, internal gears, and a readout panel. Input variables are the dials, the machine (your resources, providers, dependency graph) stays fixed, and callers turn dials to get different behavior without touching the internals. A variable block carries four meaningful arguments. type is a real constraint, not documentation: string, number, bool, and composed types like, Terraform attempts conversion when a value comes in, and rejects mismatches before touching any infrastructure. default makes a variable optional (must be a literal, it can't reference other variables); a variable with no default is required, and omitting a value for it errors. description is read by humans and tooling, write what the value is for and what values are acceptable, not just what type it is. validation is the block most beginners skip and the one that pays off most: a condition expression plus an error message, letting you reject bad input (a typo'd environment name, an out of range count) at the earliest possible moment, with your own clear message, before any resource is touched, failing cheap instead of failing late and cryptically deep inside an apply.

Locals are the gears, derived, intermediate values computed once inside the configuration and referenced everywhere, never settable from outside (no flag, no tfvars entry exists for them). The classic use is a naming convention: computed once and reused across dozens of resource names and tags, so a convention change happens in one place. Locals can reference other locals (Terraform's dependency graph orders the evaluation; circular references are caught at parse time). The rule of thumb distinguishing a variable from a local: if a human outside this configuration needs to choose the value, it's a variable; if the configuration itself can compute it from other values, it's a local. A locals block that hides ten nested function calls nobody can trace is a smell, locals should clarify, not obscure.

Outputs are the readout panel, a value Terraform prints after a successful apply, retrievable later with, and stored in state so other Terraform configurations can consume it (via terraform remote state, covered at Level 8). Outputs serve humans (a load balancer DNS name you need to configure your app) and other configurations (a "platform" config outputting a VPC ID that an "application" config reads).

Variable precedence matters because multiple sources can supply the same variable, and Terraform layers them in a strict order, lowest to highest: default in the variable block becomes an auto loaded terraform.tfvars or file becomes an explicit becomes a environment variable becomes a command line flag, which wins over everything. The mental model: the closer to the invocation, the higher the priority. When a variable has an unexpected value, walk this ladder from the top down to find the source, often the surprise is a stale terraform.tfvars sitting in the working directory and being auto loaded silently.

on a variable or output tells Terraform to redact the value from CLI output, plan summaries, and logs, shown as. This is a real and useful guardrail against, say, someone accidentally broadcasting a password during a screen share. But, and this is the trap that catches almost everyone, it does not encrypt the value in the state file. The value still flows through every internal computation and lands in plaintext in state. It doesn't stop the value reaching a provider's API in the clear, and it doesn't propagate perfectly (a sensitive variable used inside a locals value taints that local as sensitive, but once passed into a resource argument, downstream sensitivity depends on the provider's schema). The frosted glass is only on the display panel. The real security boundary is access control over the state file itself, the subject of Level 5 and 6.

Prove it.

Parameterize a configuration with typed, validated input variables (e.g., project name, environment with an allowed values validation, a bounded numeric count). Compute a naming convention in locals and use it in at least two resource names/tags. Expose a result as an output. Then demonstrate precedence concretely: override a default from a file, then override that from the command line with, confirming the flag wins.

Level 5, State: The Source of Truth.

Capability: Explain what the state file stores and why it, not the cloud, not the code alone, is how Terraform knows what it manages; explain why state is sensitive and why hand editing it is dangerous; use /show/mv/rm correctly and know exactly when each applies; explain what happens when state is lost or diverges.

Concepts in this level's cluster: what the state file is; why state is authoritative; why state is sensitive; why hand editing is dangerous; the four state subcommands; resource addresses; state loss/divergence.

Teaching.

Think of a boutique hotel with a room ledger: column one is the guest's name, column two is the room number. The ledger isn't decorative, it's the only authoritative record connecting a name to a physical room, and without it, staff are flying blind (a new clerk might hand a key to a room that's already occupied). Terraform's state file is exactly that ledger. Your config expresses the rules for assigning rooms; the real cloud resources are the physical rooms; state is the ledger mapping the configuration's resource address (aws instance.web) to the real resource ID the provider assigned, plus cached attributes, a snapshot of every attribute Terraform last observed (ARN, IP, availability zone). This is why applies aren't full rebuilds: the data flow for both reading and writing is config becomes state becomes cloud, with state as the standing middle layer that says "I believe the world looks like this, check reality, then figure out the minimal necessary change," rather than re discovering the whole world on every plan.

This makes state authoritative in a specific, sometimes surprising sense. A cloud resource with no entry in state is completely invisible to Terraform, unmanaged, un plannable, the situation you're in with any click ops resource. Conversely, a state entry whose real resource has vanished (deleted via console) will show up on the next plan as a create, Terraform believes it should exist, finds it doesn't, and schedules a recreate. This is usually self healing and desirable, but surprising if you deleted the resource on purpose and expected Terraform to shrug; the fix there is first, to tell Terraform to forget the resource before it tries to recreate it. This gap between what state believes and what's real is divergence, the foundation of the drift topic at Level 9.

State is sensitive not as an oversight but as a structural consequence: when a provider returns a database's master password, a TLS private key, or an IAM secret access key as part of an attribute, that value is cached in state in plaintext, because Terraform needs it to compute future diffs. Treat the state file with the same care as a full of production credentials, never commit it to a plain Git repo (public or private), and understand that a leaked state file is a credential leak.

Hand editing the state JSON is dangerous for concrete reasons: the file has internal checksums and version specific schema; a manual edit that looks sensible to a human can be semantically wrong for the schema version in use; and concurrent manual edits by two engineers produce corruption with no real conflict detection. The official state subcommands cover every safe operation, enumerates every resource address currently tracked; read only, your first orientation step before any state surgery., prints the full cached attributes for one resource; read only, useful for debugging and for confirming a move landed correctly., the most important command at this level. It renames a state entry without touching the real resource at all, the cloud resource is completely untouched; only the ledger entry moves. Essential whenever a code refactor changes a resource's address: renaming a resource block, extracting it into a module (aws s3 bucket.data becomes module.storage.aws s3 bucket.data), or moving it between modules. Without, any such refactor looks to Terraform like "the old address disappeared (destroy) and a new one appeared (create)", for a database or a bucket with real data, that is a data loss event dressed up as a rename., removes a state entry without touching the real resource; Terraform simply forgets it manages that resource, which continues existing in the cloud, now unmanaged. Common misunderstanding: this does not delete the real resource, and if your config still declares it, the very next apply may try to recreate it (because config says it should exist, and state no longer has a record). Use as setup for re importing under a new address, or to intentionally hand a resource to unmanaged status, and remove it from config too if you actually want Terraform to stop caring about it.

Losing state entirely is like losing a full hotel's ledger the night before full occupancy, the resources are real, but Terraform has no idea who's in which room, and would likely try to create everything again, causing naming collisions or true duplicate infrastructure. This is why remote, versioned backends (Level 6) are non negotiable for any team or production environment.

Prove it.

Refactor a configuration so a resource's address changes (rename a resource block, or move it toward a module). Run plan first to see the dangerous destroy/create pair it would otherwise cause. Then run to realign state, and confirm the next plan is a clean no op. Explain, in your own words, what would have happened to the real resource without the move.

Level 6, Remote State and Locking.

Capability: Explain why local state fails a team; configure a remote backend with locking; understand state locking mechanics; diagnose and safely clear a stuck lock; explain why remote state must still be encrypted and access controlled.

Concepts in this level's cluster: why local state fails a team; configuring a remote backend; state locking; stuck locks and safe; encrypting/access controlling remote state.

Teaching.

Local state on one laptop is a shared budget spreadsheet emailed around: it works exactly as long as only one person ever touches it. The moment a second person applies from their own machine, or a CI pipeline applies while you also apply locally, both operations read the same starting state and one of the writes silently overwrites the other. Local state fails a team in three compounding ways: no sharing (a second person either runs with no state at all, causing duplicate creation chaos, or works from a stale manually passed copy); no locking (even committing state to Git doesn't provide real time locking, two people pushing conflicting state files produces a "winner" that's missing whatever the loser's apply did, with no meaningful merge possible for JSON state); and single point of loss (a dead laptop or an accidental delete loses the entire address to real ID mapping, and reconstructing it means either extremely tedious resource by resource import or abandoning the state).

A remote backend is the shared document version of that spreadsheet: state lives in one well known, durable, access controlled location, cloud object storage paired with a lock mechanism, or a managed Terraform service, and everyone (people and CI) reads and writes the same authoritative copy. Configured inside a backend block within, the backend changes where the ledger lives, not how you write resources, your resource blocks, providers, and modules are identical whether state is local or remote. Different backends provide locking differently: some bundle storage and locking natively; an S3 based backend, for instance, historically pairs S3 for storage with a DynamoDB table for lock records, configured together. The important verification step is confirming locking is actually enabled, not just that storage is remote.

State locking is the mechanism that makes "shared" also mean "safe for concurrent use." When a state mutating operation begins, Terraform writes a lock record to the backend, a unique lock ID, the operation type, a timestamp, and the identity of the holder. A second operation that finds the lock already held either waits or fails immediately with a message naming the holder and timestamp, rather than reading potentially stale state or racing to write a conflicting result. The lock is released automatically on normal completion, success, error, or Ctrl C all release cleanly. What does not release cleanly is a hard crash, a killed process, or a severed network connection mid operation: the lock record survives in the backend even though nothing is actually running. That's a stuck lock, and from the outside it is indistinguishable from a live one, Terraform cannot tell the difference; it just sees a record and blocks.

The tool for clearing a stuck lock is, which deletes the lock record. The hard rule, worth internalizing before you're ever under pressure: never force unlock without first confirming no real operation is still running. The failure mode this guards against is exactly the corruption locking exists to prevent, if you force unlock a lock that's actually held by a slow but alive CI job, a second operation can now start concurrently against the same state. The safe procedure: read the lock record's holder identity and timestamp; check whether that specific CI job or person's process is actually still running (dashboard, logs, or asking them directly), not just "it's been a while," which is not confirmation; only force unlock once you've positively confirmed the holder is dead; then run plan afterward to verify state is coherent before any apply, because the interrupted operation may have partially modified real infrastructure.

Moving state remotely does not make it less sensitive, it changes where the plaintext secrets live, not whether they're plaintext. This makes two things that were merely advisable with local state now mandatory: encryption at rest (verify your chosen backend is actually encrypting, and understand what key material is used, "the bucket is encrypted" is a weaker claim than "server side encryption with a customer managed key and audit logging"), and access control scoped to least privilege, the CI system and a small set of operators, never a broad shared service account or "all developers." Tightening access after the fact, once many services have accumulated unnecessary read access, is much harder than starting narrow.

Finally, changing a backend block does nothing by itself, the migration happens only when you run afterward, which detects the change and prompts you to confirm copying existing state to the new location. Back up state before migrating; a failed migration partway through can leave neither backend with the complete, current picture.

Prove it.

Migrate a configuration from local to a remote backend with locking. Prove a concurrent operation is actually blocked (start an apply in one terminal, attempt a plan in a second while it's running, and observe the lock error). Write down, verbatim, the exact safe procedure for diagnosing and clearing a stuck lock.

Level 7, Modules: Reusable Infrastructure.

Capability: Author and consume modules with a clean, intentional interface; version module sources so consumers pin a known good version; choose between count and for each correctly, and explain why for each is usually safer when a collection can change.

Concepts in this level's cluster: a module as a directory with inputs/outputs; root vs. child modules; interface design; versioning modules and the risk of unpinned sources; count vs. for each.

Teaching.

Think about a coffee maker on your counter: you don't know or need to know what happens inside it, you know only what goes in (water, grounds, power) and what comes out (coffee). That stable interface is a module, literally just a directory of Terraform configuration files with declared inputs (variable blocks) and outputs (output blocks). Every configuration you've ever written is already a module: the directory you run from is the root module, the entry point where top level variables are supplied and outputs printed. A child module is any module the root (or another module) calls via a module block pointing a source argument at that module's directory; child modules compose into trees, and Terraform namespaces their resources under the module's address (a resource aws vpc.main inside a module called vpc gets the full address module.vpc.aws vpc.main).

The craft here is interface design: a module's variables.tf is its function signature, its outputs.tf is its return value, and everything in between, internal resource count, internal naming, internal tagging, is an implementation detail callers shouldn't depend on. A good module interface is narrow: a database module should accept a handful of parameters (size, engine version, storage, subnet group), not thirty individual tag keys threaded down to a deeply nested resource. A module with twenty input parameters, like a function with twenty parameters, is a sign the boundary is drawn wrong. Outputs should expose exactly what callers need to wire modules together, IDs, ARNs, endpoints, and nothing that would force a caller to reach into internals; the moment a caller starts referencing a module's internal resource directly rather than through a declared output, you have a leaky abstraction, and every internal refactor becomes a breaking change.

Versioning is what makes reuse actually reproducible. A module source can be a local path (fine within one repo, but not independently versionable), a Terraform Registry address (, always paired with a version argument), or a Git reference. Without a version pin, an unpinned registry source or a Git branch reference like, the next fetches whatever the default branch currently contains, meaning two engineers initializing on different days can get different module code, and a maintainer's breaking change silently propagates to every consumer on their next init. This is both a reproducibility hazard (you can't guarantee tomorrow's plan matches today's) and a supply chain risk (a compromised or careless module author's change flows straight into your infrastructure). Pin everything that isn't a local path: for registries, an immutable tag like (never a branch) for Git. Treat a version bump the same as any dependency upgrade, read the changelog, run, review the plan carefully.

count and for each are meta arguments that create multiple instances of a resource or module from one block. count takes an integer and creates instances indexed by position (.), the instance's only stable identity is its numeric position. for each takes a map or set and creates one instance per key, with each.key/each.value available inside the block, the instance's identity is a stable string, not a position. This distinction matters enormously the moment a collection changes. With count, removing a middle item renumbers everything after it: a list becomes after removing "bob," and Terraform, seeing index 1 should now be "carol" but was "bob," plans to destroy bob and destroy then recreate carol at index 1, even though carol didn't conceptually change at all. In production that means a real IAM user's ARN changes, access keys rotate, and any policy bound to the old ARN dangles. With for each keyed by name, removing "bob" from the map touches only; alice and carol are completely undisturbed. The rule: use for each whenever the set of instances might grow or shrink, or when instances need a meaningful stable identity; reserve count for genuinely fixed counts (exactly 0 or 1 for conditional resources, or truly interchangeable identical replicas where you only ever change the total, never remove from the middle).

Wiring modules together is just the reference mechanism from Level 2 applied at the module boundary: module.app vpc.private subnets reads an output, and referencing it inside another resource's argument creates the same implicit dependency ordering, no depends on needed. With for each, you can read a specific instance's output  or collect all of them into a map with a for expression.

Prove it.

Build a small module with a clean input/output interface. Consume it from a root module, pinned to a specific version. Instantiate it multiple times with for each over a map. Remove a middle instance and confirm via plan that only that instance is affected, then, as a contrast exercise, briefly rewrite the same call with count and observe the renumbering churn a middle removal would have caused.

Level 8, Workspaces, Environments, and Composition.

Capability: Lay out dev/staging/prod without copy pasting whole configurations and without entangling environments; articulate the real tradeoffs between CLI workspaces and directory per environment; compose infrastructure into layers with bounded blast radius, wiring outputs between them.

Concepts in this level's cluster: standing up multiple environments without copy paste or entanglement; CLI workspaces vs. directory per environment and their tradeoffs; composing layers via outputs (terraform remote state or explicit inputs); bounding blast radius; avoiding monolithic state.

Teaching.

Picture a building with no interior walls: one grease fire in the kitchen and the whole floor is smoke. That's a monolithic state file covering dev, staging, and prod together, a mistake anywhere in the shared graph can trigger a destructive change anywhere else, because everything shares one state and one lock. The naive fix, copy pasting the entire configuration into separate directories per environment, solves the fire risk but creates estranged twins: three configurations that started identical and silently drift apart, so your staging environment stops telling you the truth about what prod will actually do. The right answer is a building with fire doors: independent systems (separate state, separate locks) built from one shared blueprint (shared modules).

CLI workspaces give you one configuration directory with multiple named state instances, switching which state file an apply reads and writes without touching the config. Inside config you can branch on terraform.workspace (e.g., a bigger instance type in prod). This solves copy paste drift cleanly: there's exactly one configuration, so a fix applies uniformly once you apply it per workspace. But all workspaces share the same backend, the same provider credentials by default, and the same codebase, meaning a developer who runs followed by apply is now operating on production with a single, easily mistaken command, and the open source CLI has no built in access control at the workspace level. CLI workspaces suit genuinely similar environments (same account, same region, differing mainly in size) with disciplined teams; they're a poor fit when prod lives in a different account, needs different provider versions, or needs hard credential separation.

Directory per environment gives each environment its own directory, its own backend configuration, and its own variable values, each calling the same shared modules with environment specific inputs. This gives strong isolation: distinct backends (ideally distinct accounts) mean someone with dev credentials doesn't automatically have prod credentials, and applies in different environments never contend for the same lock. The honest cost is more files, and the risk of drift returns if those per environment files get fat with inline logic rather than staying thin wrappers around shared modules, the discipline is keeping each environment's main.tf to essentially just module calls and variable wiring, so a diff between environments is small and obviously intentional. For hard prod isolation, separate account, separate credentials, physically impossible to fat finger, directory per environment is the industry standard, more defensible choice.

Environment isolation (the axis above) is orthogonal to composition, which handles blast radius within one environment. Even a single environment's infrastructure benefits from being split into layers, independent root modules, each with its own state, rather than one giant graph. Common layers: a network layer (VPCs, subnets, routing, rare, high impact changes, applied least often), a data layer (databases, caches, storage, medium frequency, depends on the network layer's IDs), and an application layer (compute, container image tags, autoscaling, high frequency, every deploy touches it, depends on the data and network layers' outputs). Splitting this way means a routine application deploy's plan never even evaluates the network layer, isn't locked by it, and can't accidentally touch it, and different teams can own different layers without blocking each other's routine work.

Wiring layers together happens two ways. Explicit input variables, the downstream layer declares variables for what it needs, and you pass values explicitly (tfvars, CI parameter store, environment variables), is the more honest, more decoupled pattern, at the cost of an operational step to move values between layers. terraform remote state, a data source that reads another layer's state file's outputs directly at plan time, is more convenient (no manual value passing) but more coupled: if the upstream layer's state is unavailable or has never been applied, the downstream plan fails; if an output gets renamed upstream, downstream breaks silently until the next plan; and the remote state file must be readable by whoever runs the downstream apply, which can complicate least privilege access. Many teams start with terraform remote state for convenience and migrate toward explicit variables as discipline matures.

The blast radius guarantee this whole structure buys you holds only under one strict rule: each layer has its own state file, and you never apply across layers in a single invocation. It breaks down if cross layer depends on forces evaluation across the boundary, if terraform remote state reads outputs that don't exist yet, or if "it's just one resource" ends up placed in the wrong layer. Layer dependencies must be strictly one directional, a network layer that references an application layer output is a sign a resource is in the wrong layer, or that an intermediate layer is missing.

Prove it.

Lay out an application split into at least two layers with separate state. Pass an output of the lower layer into the upper layer (via either explicit variables or terraform remote state). Write a short note arguing for either CLI workspaces or directory per environment for your prod isolation choice, naming the specific tradeoff that drove the decision.

Level 9, Drift, Import, and Reconciling Reality.

Capability: Detect drift via plan and decide deliberately whether to codify or revert it; bring pre existing, hand created resources under Terraform management via import, reconstructing config until plan is a clean no op; use lifecycle blocks (prevent destroy, create before destroy, ignore changes) deliberately, and recognize how ignore changes can silently hide real drift.

Concepts in this level's cluster: drift and how plan surfaces it; codify vs. revert; import (CLI command and import blocks); reconstructing matching config; lifecycle blocks; the ignore changes trap.

Teaching.

Imagine leaving your apartment for two weeks with a colleague holding the key: when you return, the couch has moved, a new lamp appeared, and a door is now locked, nothing broken, everything just different from what you remember. That's drift: the gap between what your state file and config say should exist, and what's actually running. It has three common sources: out of band changes (a 2 a.m. console hotfix, a DBA changing a parameter directly, another automation tool touching the same resource), provider side defaults (the cloud silently fills in an attribute you never declared), and other tooling stepping on the same infrastructure. Terraform surfaces drift during the refresh phase of plan, it queries the live provider state, compares it to state's cached copy and to config, and any unexplained difference shows up as a diff you didn't author. Crucially, refresh only covers resources already in state, a resource nobody ever imported is completely invisible, generating no drift warning at all, because from Terraform's point of view it simply doesn't exist.

When drift surfaces, there are two honest responses and one dishonest one. Codify: accept that the real world change was correct, and update your config to match it, so the next apply is a no op and the change enters version control as the new intentional baseline. Revert: decide the out of band change was wrong or unauthorized, and run apply without touching config, letting Terraform push the declared value back onto the resource. The dishonest path is silent ignoring, slapping ignore changes on the noisy attribute, running with to stop seeing it, or just not running plan, which is how environments rot: six months later nobody knows what's actually running, because both the state file and the config have become fiction. The decision should be explicit and documented: who changed it, was it intentional, should it become the new desired state. One legitimate third case exists, when an external system genuinely, ongoingly owns an attribute (autoscaling adjusting desired capacity, a secrets rotation system updating a password), and that's exactly what ignore changes is for, used narrowly.

Import solves the adjacent problem: resources that exist in the cloud but were never created by Terraform at all, the click ops legacy every team inherits. It takes a resource address (the type.name you want it to have in your config) and a real resource ID (the provider's identifier), and writes a state entry associating them, along with the resource's current live attributes. The critical gotcha: import does not generate matching configuration for you (in most versions), it only populates state. If you import without writing a matching resource block, the very next plan will want to destroy the resource, because Terraform now tracks it in state but finds nothing in config to justify its existence. The workflow is therefore iterative: import, plan, read the diff, adjust config, plan again, repeat until the plan reports zero changes, only a clean no op plan means the config faithfully and completely describes the real resource.

The modern approach is the import block, embedded directly in configuration:

paired with a normal resource block you write to match. This is preferable to the older CLI command because it's reviewable (the intent lives in version control), previewable (plan shows exactly what the import and its resulting diff will do before any state mutates), and composes naturally with other changes in the same plan/apply. Reconstructing accurate configuration for a complex resource is the hard part, use to see exactly what got imported, and iterate until every attribute is either declared or is a genuinely computed field Terraform fills in on its own.

lifecycle blocks let you deliberately override Terraform's default create/update/destroy behavior on a per resource basis. makes plan error before ever destroying the annotated resource, a hard guard for databases, encryption keys, or anything where deletion is catastrophic and irreversible; checked at plan time, before any change executes. reverses the default destroy then create replacement order, building the new resource first so there's no gap (useful for load balancer targets or anything where a moment of downtime matters), but it requires that old and new can coexist during the overlap, which fails outright for resources with uniqueness constraints (same name, same CIDR) unless you introduce something like a random suffix. tells Terraform to stop tracking specified attributes after creation entirely, legitimate when an external system genuinely owns that attribute ongoingly, and always worth a comment naming which system and why.

The ignore changes trap is that it looks like a clean fix for "noisy" drift and quietly becomes a blind spot. The moment you add it, Terraform permanently stops watching that attribute, if someone changes it maliciously, accidentally, or in a way that matters, you will never see it in a plan again. It tends to get added under time pressure ("the plan has too much noise, we need to ship") and never revisited, accumulating over months until a resource has a dozen ignored attributes with nobody remembering why. The discipline: only add it when there's an identified, ongoing external authority for that specific attribute; comment why; scope it to the smallest possible attribute list, never (which effectively means Terraform manages only the resource's existence, not its configuration, at that point ask whether the resource belongs in Terraform at all); and review these blocks periodically, removing them once the external authority is gone.

Prove it.

Import a hand created resource into Terraform management using an import block, and iterate on the matching config until plan reports no changes. Then deliberately introduce drift out of band (change something via console/CLI without touching config) and show that plan detects it as an unexpected diff. Make and record the codify or revert decision.

Level 10, IaC Discipline at Scale: Review, CI, and Policy.

Capability: Design how an organization runs Terraform safely, every change through version control and code review with plan output as the reviewed artifact; gated, automated apply; policy as code before apply; state structured for bounded blast radius; a documented recovery story for lost state; and the ability to name what transfers to non Terraform IaC tools and what doesn't.

Concepts in this level's cluster: running Terraform safely at organizational scale; review via plan output; gated automated apply, never ad hoc; policy as code; state structured for bounded blast radius; recovery story for lost state; "no click ops" as discipline; transferable vs. tool specific principles.

Teaching.

Picture a hospital where any doctor can walk into an OR at 2 a.m. and operate solo, no chart, no second sign off, no protocol. They're skilled, they mean well, but without the chart they might operate on the wrong site, without the second sign off nobody catches the dosage error, without protocol infection control is optional. An organization running Terraform without discipline is that hospital: the tool works, the engineers are capable, but anyone with credentials can apply straight against production, and within seconds destroy something nobody reviewed. IaC discipline is the chart (plan output), the second sign off (a required reviewer who reads that plan, not just the code diff), and the protocol (no click ops, policy checks, controlled credentials, never from a laptop) all at once, worth stating plainly: these are organizational disciplines the team holds, not something Terraform mechanically enforces. They can be violated by anyone with the right credentials at any moment. Writing them down explicitly is what makes violations visible and correctable, and what lets new engineers know the rules before accidentally breaking them.

The foundational shift is that infrastructure changes flow through the same pipeline as application code: branch, PR, CI, required review, merge, automated apply, never a change applied ad hoc from a console or a personal terminal against a shared environment. This means your Terraform files are the authoritative description of intended state, not documentation you update after clicking; the console is downstream of the code, not the other way around.

The most commonly missed piece of discipline: reviewing the code diff is not enough, you must review the plan output. The plan is computed against the actual current state of real infrastructure, so two changesets that look identical in HCL can produce completely different plans depending on what's in state at the moment, a tfvars change from six weeks ago that never got applied, or a manually drifted resource, can silently reshape today's plan into something destructive. A reviewer who approves based only on the HCL diff is signing off on intent, not on consequence. The practical mechanism: CI runs and posts or archives the human readable output as a PR artifact the reviewer reads alongside the code; and critically, that same saved plan file is what CI later applies, so nothing can change between what was reviewed and what actually runs.

Gated apply means the merge triggers the apply, never a person deciding to run it. Concretely: triggered by an event (merge, tag, explicit approval step), run by automation holding credentials scoped exactly to what that root module needs (not a personal developer credential that can reach three accounts), and never ad hoc from a laptop against a shared environment. This isn't about distrusting individuals, it's about making the blast radius of any single mistake predictable and bounded, and making every apply auditable through a non human identity's access logs. Manual applies should remain possible for incidents and bootstrapping, but explicitly exceptional, documented, and logged, the default path stays automated.

"No click ops" is the discipline that every infrastructure change goes through code, full stop, because every out of band change becomes tomorrow's drift, and the entropy compounds. One console change during an incident is manageable; dozens accumulating across months from multiple people under pressure erode confidence in what the plan output even means, until running a clean plan requires archaeology. It's held by team agreement, not enforced by the cloud provider, when an emergency console change does happen, the rule is: codify it in a PR and import it into state immediately after the emergency resolves.

Policy as code runs automated rules against the plan output, after it's produced and before apply, blocking the apply on violation: mandatory tags, no public S3 buckets, no unrestricted ingress on sensitive ports, approved regions only, cost thresholds. This is what catches things a human reviewer would miss at scale or that you want as a hard rule rather than a repeated review comment, if the security team is leaving the same PR comment 80% of the time, that comment belongs in a policy tool, not a review thread. Tests verify your Terraform does what you intended; policies verify what you intended actually meets the organization's rules, a plan can pass the first and fail the second.

Structuring state for bounded blast radius is the Level 8 composition discipline revisited at scale: the right decomposition boundary is "resources always changed together, by the same team, at the same cadence, with the same blast radius tolerance belong in one state, everything else belongs in a separate state." A monolithic state spanning multiple teams means any one team's mistake, or one corrupted state file, threatens everyone.

A written, tested recovery story answers, without hesitation, "if this state file were deleted or corrupted right now, what would we do?" Versioned remote backends give you a first line of defense (restore a previous version), but you also need a documented path for when the backup itself is wrong or when real infrastructure has drifted significantly from even a good backup, which may mean re importing resources under incident conditions, at speed. The runbook only counts once it's been actually rehearsed in a non production simulation; untested recovery plans reveal their gaps exactly when you can least afford it.

Finally, know what transfers and what doesn't. Transferable to Pulumi, CloudFormation, CDK, and any other serious IaC tool: PR gated changes, plan/preview as the review artifact, gated automated apply with controlled credentials, policy as code checks before apply, state decomposition to bound blast radius, and the no click ops discipline, none of these are Terraform specific; they're organizational patterns around any declarative tool that maintains state. What is Terraform specific and will not transfer directly: HCL syntax, the file's JSON schema, the exact CLI commands, and the specific provider registry ecosystem. If you ever migrate off Terraform, the hard part is rarely the concepts, it's the state migration, importing running infrastructure resource by resource into the new tool's tracking. As always with fast evolving ecosystems, confirm specific tool integrations and behaviors against current documentation.

Prove it.

Write a one page operating model for an organization running Terraform: the PR to applied prod flow (review of plan output, gated automated apply, no laptop applies), what policy checks run before apply, how state is structured to bound blast radius, the recovery story for lost state, and which principles you'd carry unchanged to a non Terraform IaC tool.

Glossary.

Access control, The policy layer governing which humans or machines may read/write the state file or run Terraform operations. First class security concern because state holds plaintext secrets.

Argument, A key value pair inside a block body that configures a property; a value you supply (e.g., ).

Attribute, A value a resource exposes after creation, either one you set or one the provider returns (an auto assigned ID). Referenced via type.name.attribute.

Authoritative state, The principle that the state file is the single source of truth for what Terraform manages; unmanaged resources are invisible, vanished resources trigger recreates.

Backend migration, Moving state from one backend to another by changing the backend block and running (which prompts to copy state).

Blast radius, The maximum scope of damage a single apply (or lost state, or destroy) can cause. Bounded by splitting into smaller layers/states.

Block, HCL's fundamental structural unit: a type keyword, optional labels, and a body.

Cached attributes, Attribute values Terraform stored from the last successful apply/refresh; used to compute diffs without always calling the provider.

Child module, A module called by another module via a module block; receives inputs, does work, exposes outputs, with no knowledge of its caller.

CI (continuous integration), Automated pipeline running on PRs/merges; in Terraform workflows, typically runs fmt, validate, and plan, posting plan output for review.

CLI workspace, A named slot inside one backend holding its own state, created via. Not the same as Terraform Cloud workspaces.

Code review, A second engineer reading and approving a change before apply; in IaC, must include reading the plan output.

Codify, Writing config to match a drifted (manually made) real world change, then importing/applying so the next plan is a no op.

Composition, Splitting a large Terraform footprint into multiple smaller root modules ("layers") sharing outputs via terraform remote state or explicit variables.

Concurrent apply, Two or more applies running against the same state simultaneously; corrupts state without locking.

count, A meta argument creating N instances indexed by position (.). Brittle when items are inserted/removed from the middle.

create before destroy, A lifecycle argument reversing default replacement order: create the new resource first, then destroy the old.

Create, The plan action  that provisions a new resource.

Declarative, Describing the desired end state, letting the tool figure out the steps. Contrast: imperative.

Default, The fallback value for an optional variable; a variable with no default is required.

depends on, An explicit meta argument forcing an ordering when no attribute reference implies it. Use sparingly.

Directory per environment, A layout giving each environment its own directory, backend, and state, strong isolation at some cost of duplication.

Divergence, See Drift.

Drift, A discrepancy between what state/config say should exist and what's actually running, caused by out of band changes. Detected via plan's refresh phase.

Encryption at rest, Storing state in encrypted form so raw bytes aren't plaintext to anyone with storage layer access.

Environment isolation, The guarantee that an apply in one environment cannot affect another; achieved via separate state, accounts, or IAM roles.

Environment variable (TF VAR ), A shell variable prefixed TF VAR that sets the matching input variable's value; standard for CI secret injection.

for each, A meta argument creating one instance per map/set key, addressed by that key. Stable under insertion/removal, unlike count.

ForceNew, A provider level annotation marking an attribute as immutable once set; changing it forces a replace, shown as in plan output.

Gated apply, An apply that proceeds only after explicit approval (human or automated), typically implemented as a CI required check applying a saved plan file.

Git ref / version pin, A pointer to a specific commit/tag/branch used as a module source; pinning to a tag gives reproducibility, a branch does not.

Guardrails, Automated or organizational checks preventing changes that violate standards (e.g., blocking public buckets).

HCL (HashiCorp Configuration Language), Terraform's configuration language: block structured, human writable, diffable, machine parseable.

Implicit dependency, A dependency Terraform infers because one resource's argument references another's attribute; no depends on needed.

Imperative, Describing step by step procedure rather than desired state. Contrast: declarative.

Import block, A declarative HCL block (, from Terraform 1.5) bringing an existing resource under management; largely supersedes the CLI command.

Index churn / renumbering, The count specific problem where removing a middle item shifts every subsequent index, causing unnecessary destroy/recreate.

Infrastructure as Code (IaC), Managing infrastructure via machine readable, version controlled configuration rather than manual processes.

Input variable, A typed, declared parameter (variable block) letting callers pass values into a configuration or module.

Layer, A self contained root module owning one logical concern (network, data, app), publishing outputs for other layers.

lifecycle, A nested block controlling special resource behaviors: create before destroy, prevent destroy, ignore changes, replace triggered by.

Locals, Named, derived intermediate values (locals block); computed from variables/other locals/attributes; cannot be overridden by callers.

Lock, A short lived claim a backend grants to the process running a plan/apply, preventing concurrent writes; released automatically on completion.

Meta argument, An argument Terraform itself recognizes (count, for each, depends on, provider, lifecycle), controlling framework level behavior rather than provider config.

Module, A reusable directory of Terraform config with declared inputs/outputs; the primary unit of abstraction and reuse.

Module registry, A versioned catalog of published modules (e.g., registry.terraform.io); modules can be pinned to a version string.

Module source, The source argument telling Terraform where to find a module's files: registry path, local path, Git URL, etc.

Monolithic state, A single state file tracking all resources for a large system/all environments; increases blast radius and lock contention.

No click ops, The discipline of never manually changing Terraform managed infrastructure outside Terraform; violations become drift.

null resource / terraform data, Placeholder resources with no real infrastructure, used to attach provisioners or sequence side effects; terraform data is the provider free successor to null resource.

Out of band change, Any modification made outside Terraform (console, CLI, another tool); the primary cause of drift.

Output, A declared value (output block) printed after apply, stored in state, and consumable by other configurations via terraform remote state.

Plan artifact, The binary file from; applying it guarantees the apply matches exactly what was reviewed.

Policy as code, Encoding organizational rules (tags, security, cost, region) as machine executable checks run against plan output before apply.

prevent destroy, A lifecycle argument causing plan to error if any change would destroy the annotated resource.

Provider, A plugin teaching Terraform to manage a family of resources (AWS, GitHub, random, etc.), authenticating and translating declarations into API calls.

Provider lock file, written by init, recording exact provider versions and hashes; should be committed.

Pulumi / CloudFormation, Alternative IaC tools; Pulumi uses general purpose languages, CloudFormation is AWS native YAML/JSON. Core IaC principles transfer across all three; syntax and state formats do not.

Real resource ID, The identifier the cloud provider assigns at creation (ARN, resource name, etc.), stored in state so Terraform can manage the resource later.

Refactor, A structural config change (rename, move into a module) not intended to change real infrastructure; requires or moved blocks to avoid unintended destroy/recreate.

Refresh, The first phase of plan, where Terraform queries provider APIs for current real world state before diffing against config.

Remote backend, A backend storing state remotely (S3, GCS, a managed service) rather than locally, enabling sharing, locking, encryption, and access control.

Replacement, A plan action ( or ) destroying and recreating a resource, triggered by a ForceNew attribute change.

required providers, A block inside declaring needed providers, their source, and version constraints.

Resource, The fundamental unit of managed infrastructure, declared with a resource block; has a type, a local name, and arguments.

Resource address, The unique identifier for a resource instance (aws instance.web, ), used in plan output, state commands, and.

Revert, Restoring infrastructure to the configured state after drift, by re applying without changing config; no built in "undo."

Root module, The directory you run plan/apply from; the entry point calling zero or more child modules.

Saved plan ( out), See Plan artifact.

Sensitive, A variable/output argument redacting the value from CLI output and logs; does not encrypt it in state.

State file, The JSON document (terraform.tfstate or remote equivalent) mapping resource addresses to real IDs and cached attributes.

State locking, See Lock.

State recovery, Restoring/repairing state after loss or corruption, ideally from versioned backend backups rather than reconstruction.

Stuck lock, A lock left behind because its holding process crashed or was killed; blocks all future operations until safely ed.

terraform apply, Executes a plan's changes, calling provider APIs and updating state; without a saved plan file it implicitly plans first and prompts.

terraform destroy, Plans and applies destruction of everything tracked in current state; the inverse of apply.

terraform import, The older CLI command bringing an existing resource under management by ID; does not generate config. Largely superseded by import blocks.

terraform init, Prepares a working directory: downloads providers, initializes the backend, installs modules; must run before other commands and after dependency changes.

terraform plan, Computes and displays proposed changes without making them; the primary review artifact.

terraform state list / show / mv / rm, The four safe state subcommands: enumerate addresses; inspect one resource's cached attributes; rename an address without touching the real resource; remove an entry without destroying the real resource.

terraform remote state, A data source reading another root module's remote state outputs; the standard way one stack consumes another's published IDs.

tfvars, Files  supplying variable values; terraform.tfvars and auto load, others need.

Transferable principles, The tool agnostic IaC disciplines (declarative state, plan before apply, review gates, drift detection, policy as code) that carry to any IaC tool.

Type constraint, The type argument on a variable restricting acceptable values, catching mistakes at plan time rather than deep in a provider error.

Update in place, A plan action  changing attributes via the provider's update API without destroying the resource.

Validation, A variable block's condition/error message pair enforcing constraints beyond what the type system expresses.

Variable precedence, The resolution order for competing variable sources, lowest to highest: default becomes terraform.tfvars/ becomes becomes becomes TF VAR environment variable.

Version constraint, A string restricting acceptable provider/module versions (e.g., ).


Part 5. What Iac Is And The First Apply.

Lesson 1, What IaC Is and the First Apply.
The console is a whiteboard, not a blueprint: every resource you click into existence is a fact only you know, and when you leave the room the instructions leave with you.

Tier: Beginner Lesson handle: A minimal one resource configuration taken through init/plan/apply/destroy, plus a paragraph explaining why it is reproducible where clicking is not.

Intuition.

Imagine you are assembling a complicated piece of flat pack furniture. The first time, you figure it out as you go, you hold a panel up, eyeball the angle, drive a few screws, realize you put side B on backwards, back them out, try again. An hour later the bookshelf stands. It looks fine. You are proud.

Now imagine a colleague walks up and says, "We need six more of these by Thursday." You stare at the pile of identical boxes and realize you have no idea what you actually did. You remember the general shape of the process, but not the order, not which screws went where first, not the shortcut you found on step seven. You will spend just as long on the second shelf as you did on the first, and the third will not be quite the same as either. If anything breaks six months from now, you will not be able to look up what was done, because nothing was written down.

This is what it feels like to manage cloud infrastructure by clicking through a web console. The console is enormously convenient. It is also a whiteboard: great for trying things, terrible for remembering them. Every security group rule, every database subnet group, every load balancer listener you configure in a UI produces a real resource in the cloud and zero documentation about how it got there. The person who clicked it carries the knowledge in their head. When they go on holiday, or leave the company, or just forget, the knowledge is gone. Reproducing the environment for a new region, a new customer, or a disaster recovery test becomes an archaeological dig.

Infrastructure as Code is the decision to stop building furniture by feel and start writing instructions first. You describe the bookshelf, every hole, every dowel, every cam lock, in a text file. The text file is the recipe. The actual shelf is an output of following it. Anyone with the file can build the same shelf. You can store the file in a shared drawer (a version control system). You can review proposed changes to the file before they become real shelves. If a shelf collapses, you look at the file, find the mistake, fix it, and rebuild, exactly, reproducibly, provably.

Terraform is one of the most widely used tools for writing those instructions for cloud infrastructure. Its configuration language is designed to be readable, its workflow is deliberately short (four commands is enough for a full lifecycle), and it works across dozens of cloud providers through a plugin system. By the end of this lesson you will have used all four commands on a real resource and you will understand, at a mechanical level, why the result is reproducible in a way your console clicks never were.

What's actually happening.

Declarative vs. imperative.

When programmers talk about "imperative" code they mean code that describes how to do something, step by step. A bash script that provisions a server might read: create the VPC, then create the subnet, then create the internet gateway, then attach the gateway to the VPC, then create the route table. and so on for forty steps. Each line is an instruction. If you run the script twice, the second run might fail because some things already exist, or it might create duplicates, or it might partially succeed and leave you in an undefined state. Imperative automation describes a procedure.

Declarative code describes the desired end state. Instead of saying "do these steps," you say "I want the world to look like this." Terraform's configuration language works this way. You write a block that says, in effect, "there should be an S3 bucket called with versioning enabled." You do not tell Terraform how to create an S3 bucket. You do not specify the API call sequence. You just declare that the bucket should exist with those properties.

Terraform's job, and this is the key insight, is to figure out the gap between what you declared and what actually exists, then close that gap with the minimum set of API calls required. If the bucket does not exist, it will create it. If it exists but versioning is disabled, it will update that setting. If the bucket matches your declaration exactly, it does nothing. This is enormously powerful, because it means you can run Terraform as many times as you like and it will only ever do what is actually needed. Running it against an already correct environment is a safe no op.

The declarative model also means you can reason about your infrastructure by reading the config. You do not need to trace through a script and mentally simulate what state it might produce. The config is the intended state.

The source of truth shift.

When you manage infrastructure by clicking, the source of truth for what exists is the cloud provider's database, and your memory. The cloud knows what it created; you know (roughly) why and how.

When you manage infrastructure with Terraform, the intended source of truth shifts to your configuration files, which live in Git. This shift has large practical consequences:

Reviewability. A proposed change to infrastructure is a pull request. Your teammates can read it, comment on it, ask questions, catch mistakes, before anything in the real world changes. A pull request that says "add an inbound rule opening port 22 to 0.0.0.0/0" is a very visible thing. The same change made through the console is invisible unless someone is watching CloudTrail.

History. Git's commit log becomes a changelog for your infrastructure. You can look at any point in time and know exactly what the configuration was. You can answer questions like "when did we add that security group rule?" or "who approved opening that port?" by reading the commit history.

Consistency across environments. The same Terraform config, with a few variables swapped, can produce identical infrastructure in dev, staging, and production. The environments are not similar, they are derived from the same recipe, which means behavioral differences between them are explicit, not accidental.

This is why the phrase "configuration in Git, reviewed in PRs" appears so often in mature engineering teams. It is not bureaucracy. It is the only reliable way to know what you have.

The four command loop.

Terraform's core workflow fits in four commands. You will use these in every project, at every level of Terraform mastery. Understanding what each one actually does, not just what button to press, will save you from most beginner mistakes.

The four command loop as a conversation between you, Terraform, the state file, and the cloud provider.

Before Terraform can do anything, it needs to set up the working directory. init is the command that does this. It reads your configuration files, figures out which providers you are using, downloads the provider plugins from the Terraform registry, and writes them into a hidden directory in your working directory. It also writes a lock file  that records the exact version of each provider that was downloaded.

Think of init as the step that installs your dependencies, roughly analogous to or. You must run it before any other command, and you must run it again whenever you add a new provider or change a provider version. The working directory is not portable across machines without running init first; the directory contains compiled binaries and is not committed to Git.

A successful init will print something along the lines of "Terraform has been successfully initialized" and tell you which providers it downloaded. If it fails, it usually means a network issue, a version constraint conflict, or a typo in the provider source address.

Plan is Terraform's "show your work" command. It compares what your configuration declares against what currently exists in the real world (using the state file, which you will learn about in depth at Rung 5, for now, think of it as Terraform's memory of what it created last time). The result is a structured diff: a list of every resource that would be added, changed, or destroyed if you ran apply.

The plan output uses a consistent notation. A prefix means the resource will be created. A prefix means it will be destroyed. A means it will be updated in place. A means it must be destroyed and re created (a replacement), which is more disruptive than an in place update.

At the bottom of every plan, Terraform prints a summary line. It looks something like this:

This summary is the first thing you should read. It tells you, at a glance, the scale and direction of the change. A plan that says "47 to destroy" when you expected "1 to add" is a signal to stop and read the full diff carefully before proceeding.

The plan does not change anything. It is a preview, a hypothesis about what apply will do. Get in the habit of reading it, not skimming it.

Apply executes the changes described by the most recent plan. By default, when you run without a saved plan file, Terraform will run a new plan, show it to you, and then pause and ask you to type yes to confirm before doing anything. The confirmation prompt is not an annoyance, it is a last checkpoint before real resources are created, modified, or deleted in the real world.

After you confirm, Terraform calls cloud provider APIs in the correct order (it works out the dependency graph from your config), waits for each resource to be in a stable state, and records what it created in the state file. Progress is printed line by line. At the end, you will see a summary of what was applied, and any outputs you declared will be printed.

Apply can fail partway through if an API call errors out. When it does, Terraform will record what it managed to create before the failure. Running apply again after fixing the problem is safe, Terraform will not try to re create things that already exist and are already in state.

Destroy is the inverse of apply. It plans and then executes the deletion of everything currently tracked in the state file. Like apply, it shows you a plan and prompts for confirmation before doing anything.

Destroy is extremely useful for development and learning, you can spin up a real environment, explore it, then tear it down completely and pay for only the time it was running. It is also powerful enough to be dangerous: pointing destroy at a production state file is a straightforward way to have a very bad day. You will learn to guard against this with lifecycle rules, state file access controls, and organizational conventions. For now, the important rule is: never run destroy without reading the plan summary, and never run it in a shared environment unless you know exactly what is in state.

Reading the plan summary.

The plan summary deserves more attention than it usually gets from beginners. Let's unpack what you are looking at.

When Terraform has calculated a plan, the last few lines of output will show you each resource it intends to act on, with the /// prefixes, followed by the counts line. For a first apply of a simple config, you might see:

A few things to notice. The line is the resource address, a human readable path to this resource in Terraform's model of the world. The on means this attribute will not be known until the resource actually exists, the cloud assigns it. This is normal.

The counts line is your go/no go signal. Before you type yes, ask yourself: do these numbers match my expectation? If you intended to create one resource and the plan says 5 to destroy, something is wrong. Read the full diff, not just the summary.

Where results are recorded.

After a successful apply, Terraform writes a file called terraform.tfstate in your working directory. This file is Terraform's memory. It maps every resource address in your config to the real world ID that the provider assigned. It also caches the last known values of every attribute.

This file is crucial. Without it, Terraform has no idea what it created, and future plans will be wrong. You will learn exactly how this works, and how to manage it safely in team environments, at Rung 5 (State: The Source of Truth) and Rung 6 (Remote State and Locking). For now, two things to know: the state file often contains sensitive values (like passwords or keys), so it should never be committed to Git, and it should not be manually edited.

The workflow (copy this).

Follow these six steps every time you work through a new Terraform configuration from scratch.

Step 1, Write a minimal configuration.

Create a new directory. Inside it, create a file called main.tf. Write the smallest configuration that does something real: one provider block and one resource block. Use the provider's free tier or zero cost resources while learning (a random string generator, a local file, a cloud storage bucket with a unique name). Keep it to under twenty lines.

Step 2, Run.

Read the output. Confirm that the correct provider was downloaded and initialized. If you see any errors, read them carefully, they are usually descriptive. Common causes: no internet access, wrong provider source path, version constraint impossible to satisfy.

Step 3, Run and read the summary aloud.

Do not skip straight to the counts line. Read the full diff for each resource. For a one resource config this takes ten seconds. Build the habit now so that when you have a thirty resource config it is automatic.

Read the summary line aloud (even if you are alone): "Plan: one to add, zero to change, zero to destroy." Saying it aloud forces your brain to process it rather than skim past it.

Step 4, Run and confirm.

Terraform will run the plan again and show it to you. Review it once more. Type yes when you are confident. Watch the output as resources are created. Note the timing, cloud resources often take five to thirty seconds to provision.

When apply completes, read the summary. If any outputs are defined, they will be printed here.

Step 5, Verify in the platform.

Open the cloud provider console (or run a CLI command) and confirm that the resource actually exists with the properties you declared. This step is not strictly necessary, Terraform will tell you if something went wrong, but doing it once makes the loop concrete in your mind. You declared a thing in a text file, you ran a command, and now there is a real object in the cloud. That connection is worth making tangible.

Step 6, Run.

Read the plan. Type yes. Confirm in the console that the resource is gone.

You have just completed one full IaC lifecycle. You can repeat it. Anyone with your main.tf can repeat it. That is the point.

Produce the artifact.

Below is a minimal Terraform configuration skeleton and a checklist of what to look for at each command. Fill in the for your chosen provider and resource type.

Minimal configuration skeleton.

For a concrete example using the provider (which requires no credentials and creates no real cloud resources, useful for your very first run):

This configuration creates one random pet resource, a randomly generated two word name like. It is a completely harmless first config that exercises the full loop without touching any paid cloud service.

Four command checklist.

Reproducibility paragraph (write this in your own words).

After completing the loop, write a short paragraph explaining why this is reproducible:
"Because the configuration lives in a text file checked into version control, anyone with access to the repository can clone it, run and, and produce the same infrastructure. The commands are deterministic: the same config against an empty state will always attempt the same creates. The plan output makes proposed changes visible before they happen. No knowledge lives in anyone's head or in undocumented console clicks. If the resource is deleted or corrupted, destroy and re apply restores it exactly. That is the guarantee clicking cannot provide."

Pitfalls.

Pitfall 1: Applying without reading the plan

The tell: you type, see the prompt, type yes immediately out of habit, then realize afterward that something unexpected was destroyed or re created.

Fix: make it a rule, before you type yes, find the counts line and verify it matches your expectation. For anything more than a toy config, treat the plan as a document to review, not a formality to dismiss. The confirmation prompt exists because the authors knew humans would do exactly this.

Pitfall 2: Assuming the latest provider version is pinned

The tell: your configuration has no version constraint in required providers. A colleague runs a month later, gets a newer provider version, and hits a behavior difference or breaking change. Inconsistent results with no obvious explanation.

Fix: always specify a version constraint. The form (called a "pessimistic constraint operator") allows patch level updates but not minor version bumps, which is a reasonable default for most providers. The file will lock the exact version once init runs, but you should still set the constraint explicitly so new environments are bounded.

Pitfall 3: Running destroy in a shared or production environment

The tell: you run in a directory that turns out to be pointed at a production state file or a shared dev environment. The plan shows far more resources than you expected. You type yes anyway.

Fix: before running destroy, check which workspace you are in and which state backend you are pointed at. If you are learning, do it in a dedicated personal directory with a local state file. In real projects, production environments should have access controls that prevent destroy being run casually, but those controls are not a substitute for vigilance.

Pitfall 4: Treating the console and the config as interchangeable

The tell: you apply a Terraform config, then make a quick "temporary" change in the cloud console, adjust a timeout, add a tag, open a port. Next time Terraform runs a plan, it shows a change back to the configured value. You are surprised. Or worse, you accept the plan and undo your manual change without realizing it.

Fix: accept the contract: once a resource is managed by Terraform, Terraform owns it. Console changes are not permanent, they are drift, and Terraform will detect and (by default) revert them on the next apply. Make changes through the config, plan, and apply, not through the console. This discipline is what makes IaC actually work as a source of truth.

Pitfall 5: Forgetting init after adding a provider

The tell: you add a new required providers block or a new resource type from a different provider, run, and get an error like "provider not installed" or "could not find plugin". You are confused because Terraform was working five minutes ago.

Fix: run again. Init is not a one time setup step; it is a step you run whenever the dependency set changes. Adding a provider, changing a provider version constraint, or pulling down a module from a registry all require re running init. It is safe to run it multiple times, it is idempotent.

Pitfall 6: Treating apply as imperative scripting

The tell: you use Terraform to run a sequence of operations in a specific order using things like null resource with provisioners, writing Terraform configs that are really disguised shell scripts. Plans become hard to read. Ordering becomes fragile. You find yourself fighting Terraform's dependency resolution.

Fix: step back and ask whether what you are trying to do is really about desired state or about procedure. Terraform is excellent at the former and awkward at the latter. For procedural tasks (run this script once when a server is created, execute this migration) there are better tools and patterns. At this rung, the simpler heuristic is: if your config looks like a series of commands rather than a description of what should exist, pause and reconsider.

Terms used.

Infrastructure as Code (IaC): The practice of defining and managing infrastructure, servers, networks, databases, and everything else in a cloud environment, using machine readable configuration files stored in version control, rather than through manual console clicks or ad hoc scripts.

Declarative: A style of configuration where you describe the desired end state and a tool figures out how to achieve it. The opposite of imperative. Terraform is declarative: you say "this bucket should exist with versioning enabled" and Terraform determines what API calls are needed.

Imperative: A style of programming or scripting where you specify the exact steps to take, in order. Shell scripts and most general purpose programming languages are imperative. Imperative infrastructure automation is fragile because it describes a procedure, not a state.

Provider: A plugin that gives Terraform the ability to manage a specific set of infrastructure. Providers are written by cloud vendors, SaaS companies, or the community. The AWS provider lets you manage EC2 instances, S3 buckets, and so on; the random provider generates random values locally. Each provider must be declared in required providers and downloaded via.

Resource: A single piece of infrastructure managed by Terraform. Declared with a resource block in HCL. Examples: an S3 bucket, a DNS record, a database instance, a random string. Every resource has a type (like aws s3 bucket) and a local name (like example), together forming its resource address (aws s3 bucket.example).

Plan: The output of. A structured diff showing every resource that would be created, updated, or destroyed if apply were run. Does not change anything in the real world. The plan summary (the counts line) is the key signal for whether the proposed changes are what you intended.

Apply: The command  that executes the changes described in the plan. Prompts for confirmation before doing anything. Records the results in the state file. Can fail partway through; re running is safe.

Destroy: The command  that plans and executes the deletion of all resources tracked in the current state. Prompts for confirmation. Useful for teardown and learning, dangerous in shared environments.

Init: The command  that prepares a working directory: downloads provider plugins, initializes the backend, and writes the lock file. Must be run before any other command, and re run whenever providers change.

Source of truth: The authoritative record of what infrastructure exists and how it is configured. In a console driven world, the source of truth is split between the cloud provider's database and people's memories. In an IaC world, the goal is to make the configuration files in Git the source of truth, supplemented by Terraform's state file for the mapping between declared resources and real world IDs.

Reproducibility: The property of a process that allows it to be repeated by any person with access to the same inputs and produce the same result. A Terraform configuration is reproducible because the recipe (the config file) is fully explicit, versioned, and separate from any one person's knowledge.

Going deeper.

Read: The introduction section of the documentation for your chosen provider, for example, the AWS provider's "Getting Started" guide. Pay attention to how authentication is handled (environment variables are the norm; hardcoded credentials in config files are never correct). Also read the Terraform documentation page on the terraform settings block and required providers.

Practice: Pick a genuinely free tier cloud resource, an AWS S3 bucket with no content, a GCP Cloud Storage bucket, an Azure Resource Group, or simply continue with random pet. Run the full six step workflow. Then run it a second time from scratch: delete the directory, re create main.tf from memory (or from your checklist), and confirm you can reproduce the same result. The muscle memory of the four commands is worth more than any amount of reading.

Experiment: After your first apply, make a small change to the config, change a tag value, or change length in the random pet example, and run plan again. Observe how the plan shows the diff. Notice whether Terraform intends to update in place or to destroy and re create. This preview of Rung 3's plan lifecycle will start to feel natural after a few repetitions.

Bridge to Rung 2, Providers, Resources, and HCL: Now that you have run the four command loop, the natural next question is: how does HCL actually work? What are blocks, arguments, and attributes? How do you pin a provider version precisely, and what does the lock file contain? How do you reference one resource's output (like its ID) as an input to another resource, and how does that reference create an implicit ordering in Terraform's execution graph? Rung 2 answers all of these questions, giving you the vocabulary to read and write any Terraform configuration confidently.


Part 6. Providers Resources And Hcl.

Lesson 2, Providers, Resources, and HCL.
The order form and the translator: HCL is how you describe what you want; providers are how Terraform speaks the language of whatever API you're targeting; and referencing one resource from another is how you tell the builder "put this in the room we just reserved."

Tier: Beginner Lesson handle: A configuration with a version pinned provider and two resources where the second references a computed attribute of the first.

Intuition.

Imagine you're renovating a building and you've hired a general contractor. The contractor is good at coordinating work, scheduling trades, and tracking what's been done, but they don't personally speak the languages of every subcontractor on the job. When you need an electrician, the contractor brings in someone who knows the electrical code, knows how the local utility connects service, and knows how to speak to the inspection board. When you need a plumber, a different specialist shows up who speaks that trade fluently. The general contractor doesn't do their jobs; they coordinate and translate your requirements down to each specialist.

Terraform is that general contractor. It knows how to manage state, calculate diffs, order operations, and run the apply loop. But it doesn't inherently know how to talk to AWS, Google Cloud, Azure, GitHub, Datadog, or any of the hundreds of services people manage with it. Providers are the specialists. Each provider is a plugin, a compiled binary, that Terraform downloads and invokes. It speaks the exact API dialect of the service it represents. When you declare an AWS provider, Terraform downloads the plugin that knows how to authenticate to AWS, call the right endpoints, interpret the responses, and map them back to the resource model Terraform uses.

Now think about the order form you fill out to hire those specialists. You don't walk through a building and point at things, you write it down precisely. You list the room, the fixture, the specs. HCL (HashiCorp Configuration Language) is that order form. It's a structured text format designed to be human readable and easy to write while still being unambiguous enough for a machine to parse. It's not a general purpose programming language; it's a configuration language with a narrow, deliberate feature set. You declare blocks of configuration, "here's a resource of this type, with this name, and these properties", and Terraform figures out what to do with them.

The last piece of the intuition is the most important one for understanding how Terraform orders its work. Suppose your order form says "install the light fixture in Room 4, and connect it to the circuit in Panel B." You don't need to write "first build Room 4, then install the panel, then do the fixture." The reference itself encodes the order. The electrician reads "Room 4" and understands that Room 4 must exist first. When one resource in your HCL references an attribute of another resource, Terraform reads that reference as an implicit dependency. It builds a directed acyclic graph of the work, and it walks that graph in the right order automatically. You almost never need to spell out "do this before that" explicitly, because the references do it for you.

What's actually happening.

HCL building blocks.

HCL files are composed of blocks. A block is a named structure with a type, optional labels, and a body enclosed in curly braces. The body contains arguments, key value pairs that configure that block. Here's the basic anatomy:

The block type tells Terraform what kind of thing this is: terraform, provider, resource, variable, output, locals, data, and so on. Labels are identifiers that further qualify the block, for a resource, the first label is the resource type and the second is a local name you choose. Arguments are the actual configuration values inside.

HCL supports a small set of value types for arguments:
Strings: written in double quotes. HCL supports interpolation inside strings using, which is how you embed expressions and references.
Numbers: plain integers or decimals.
Booleans: true or false, unquoted.
Lists: ordered sequences in square brackets.
Maps: key value collections in curly braces.
Null: null, used to explicitly unset a value.

HCL also supports multi line strings (heredoc syntax), nested blocks inside a resource body, and the for expression for constructing collections, but at this rung you'll mainly be writing arguments of the simple types above.

Comments in HCL use for single line and for multi line, just like many languages.

The resource type name body form.

Resources are the central unit of Terraform configuration. The syntax is always:

The type is a dotted identifier like aws vpc, google storage bucket, or github repository. The first segment (aws, google, github) is a hint about which provider manages this resource type, though Terraform resolves it formally through the provider configuration. The rest (vpc, storage bucket, repository) identifies the specific kind of resource within that provider.

The local name is a label you choose, it only has meaning within your Terraform configuration. It's how you reference this resource elsewhere. and are two different resources of the same type; the name just helps you tell them apart in your own code.

The combination of type and local name forms the resource address: aws vpc.my network. This is the string you'll see in output, in state files, and in your own references. It uniquely identifies this resource within the module.

Don't confuse the local name with anything in the cloud. When Terraform creates an aws vpc named in your config, the VPC that gets created in AWS has its own ID (something like ). The local name my network is Terraform's handle; the real ID is something AWS assigns after creation. This distinction between what you name things in HCL and what the cloud calls them is a constant source of confusion for beginners, so anchor it now.

Providers as API plugins.

A provider is a plugin that Terraform downloads and uses to interact with a specific API. When you run, Terraform reads your configuration, identifies which providers you've declared, and downloads their binaries into a directory inside your working directory.

Providers exist for a huge range of targets, not just major cloud platforms. There are providers for DNS registrars, GitHub, PagerDuty, PostgreSQL databases, Kubernetes clusters, random value generation, local files, time based resources, and hundreds of other things. "Provider" just means "a plugin that manages some external API." Don't carry the mental model that providers are only cloud services; that will mislead you later.

To declare which providers your configuration needs, you use a terraform block containing a required providers block:

The source is a registry address, is shorthand for. The version is a version constraint that tells Terraform which versions of the provider it's allowed to use.

Version constraints use a small set of operators, exactly this version., this version or higher., allow patch level changes, so but not. The operator (called the "pessimistic constraint") pins the leftmost specified segment and allows the rightmost to increment., a range, combining two constraints with a comma.

The operator is the most commonly used for provider pinning because it lets you receive bug fixes automatically (patch releases) while protecting you from breaking changes in minor or major versions.

After runs and downloads providers, it writes a lock file. This file records the exact version of each provider that was selected, along with cryptographic hashes of the provider binary. The purpose is repeatability: if you commit the lock file to version control, anyone who runs on the same repo will get the exact same provider versions and can verify the binary hasn't been tampered with. Think of it like a or Gemfile.lock, it's the difference between "we agreed to use approximately this version" and "we are all running exactly this binary."

Once a provider is declared in required providers, you configure it with a provider block:

The label on the provider block matches the key you used in required providers ( in this case). Provider configuration typically includes authentication details and regional settings, though many providers also support environment variables and credential files so the provider block can be minimal or empty.

Referencing attributes and the implicit dependency graph.

This is the most important conceptual piece of this lesson. Resources have two categories of values:

Arguments are values you supply in your configuration. You write them explicitly: the region, the name, the size, the tags. Terraform sends these to the provider when creating or updating a resource.

Attributes are values that Terraform learns from the cloud after a resource is created (or sometimes that it can compute before creation). An AWS VPC gets an ID (id) assigned by AWS at creation time. A subnet gets a cidr block you set, but also an arn AWS assigns. An S3 bucket gets a bucket domain name that depends on the bucket name and the region. You can't know these values before the resource exists, they're outputs from the API call.

The syntax for referencing a resource's attribute is:

For example:

This says: "use the id attribute of the resource aws subnet with local name public."

When Terraform parses your configuration and sees this reference, it understands two things simultaneously: (1) the value to use here is the id of aws subnet.public, and (2) aws subnet.public must be created before whatever resource contains this reference. The reference creates the dependency. Terraform builds a directed acyclic graph from all these references and walks it in topological order, things with no dependencies go first, things that depend on them go second, and so on.

This is why the mental model of "writing 'put it in the room we just built'" is so accurate. You're not giving Terraform a sequential script. You're giving it a web of declared relationships, and it figures out the sequence automatically.

Referencing a computed attribute creates the implicit dependency edge Terraform uses to order creation.

Arguments you set vs. attributes Terraform computes.

Getting fluent with this distinction takes a few hours of practice but it's worth being explicit about now. When you look at provider documentation for a resource type, it will list:
Required arguments: you must supply these or Terraform will error before even calling the API. Examples: bucket for an S3 bucket, ami for an EC2 instance.
Optional arguments: you can set these; if you don't, the provider uses a default. Examples: tags, enable dns support on a VPC.
Computed attributes: Terraform (via the provider) fills these in after the resource is created or read. You can reference them in other resources but you cannot set them yourself. Examples: id, arn, domain name.
Arguments that are also attributes: some fields are optional arguments with a default that the cloud picks if you don't specify, like availability zone on a subnet. If you don't set it, AWS picks one and Terraform learns what it chose. The field acts as both an optional argument and a computed attribute.

In a, attributes that are computed but not yet known show up as. This is Terraform telling you: "I know I'll need this value, but I can't know it until the dependency is created." It's not an error; it's the natural state of a reference to a not yet existing resource. After the apply runs, the state file holds the real value.

depends on for the rare explicit case.

Most of the time, referencing attributes is enough to communicate ordering. But occasionally two resources have a dependency that isn't expressed by any attribute reference. The classic case is an IAM policy attachment and a resource that needs that policy to function: you might not reference any attribute of the policy in the resource itself, but the resource will fail unless the policy is attached first.

For these situations, HCL provides depends on:

depends on takes a list of resource addresses (without quotes, without an attribute suffix). It forces Terraform to create or update those resources before touching the one that declares the dependency.

The important nuance: depends on is a blunt instrument. It tells Terraform nothing about why the dependency exists, and it can interfere with Terraform's ability to parallelize work. It also makes your configuration harder to reason about because the dependency isn't visible at the point of use, a reader has to notice the depends on block. Use it only when no natural attribute reference can communicate the ordering. If you find yourself reaching for depends on frequently, it's often a sign that you're missing a cleaner reference that would both communicate the dependency and provide the value you need.

The workflow (copy this).

Follow these steps every time you write a new Terraform configuration from scratch.

Step 1: Declare required providers with a version constraint.

Open (or create) main.tf. Write the terraform block and name every provider you'll use, with its registry source and a version constraint pinned to the major version you've chosen. For example:

Look up the current stable major version in the provider's documentation or registry page before you pin it. Do not leave version empty, an unpinned provider will silently upgrade across major versions and break your configuration.

Step 2: Configure the provider.

Add a provider block for each provider you declared. At minimum, set any required configuration like region or project. Check whether authentication is better supplied via environment variables (which is usually safer than putting credentials in HCL files).

Step 3: Write the first resource.

Identify the foundational resource, the one that other resources will depend on. Write its resource block, filling in required arguments. Give it a local name that describes its role in your system, not its type (good; bad, ).

Step 4: Write a second resource that references a computed attribute of the first.

Look at the first resource's provider documentation to find its computed attributes. Commonly used ones are id, arn, name, and type specific things like cidr block or endpoint. Reference the relevant attribute inside the second resource's body using syntax.

At this point, you've created an implicit dependency. Terraform will create aws vpc.main before aws subnet.public because the subnet's vpc id argument refers to the VPC's id attribute.

Step 5: Run terraform init, then terraform plan, and read the inferred ordering.

Run first. This is mandatory whenever you've added or changed providers, init downloads the provider plugins and writes (or updates) the lock file. Skipping this step after a provider change is one of the most common beginner errors.

Then run. Read the output carefully:
Resources appear in plan output with (create), (update in place), or (replace). At this rung you'll see only.
Notice the order in which resources appear. Terraform shows them in dependency order, the foundational resource comes before the resources that depend on it.
Attributes that can't be computed until apply are shown as. These are the computed attributes your second resource will consume.

You don't need to apply to complete this lesson's learning. The plan output is enough to confirm that Terraform correctly read your references and inferred the ordering.

Produce the artifact.

This is the template for the lesson handle. Copy it, fill in the bracketed placeholders, and annotate it as shown.

Checklist before running plan:
required providers block is inside the block
version constraint uses and is pinned to a major version
Provider block label matches the key in required providers
First resource has a clear, role describing local name
Second resource references a computed attribute of the first with syntax
has been run (or will be run before plan)
No credentials or secret values are hardcoded in the HCL files

Pitfalls.

Pitfall 1: Unpinned provider versions

The tell: Your required providers block omits version entirely, or uses a very loose constraint like. Everything works today. Six months later, a collaborator runs on a fresh checkout and gets a different major version of the provider. Arguments that used to exist are renamed. Resources behave differently. The apply that was routine now destroys and recreates things unexpectedly.

Fix: Always pin to a specific major version using or. Treat the lock file as a first class artifact: commit to version control so every checkout resolves to the same provider binary.

Pitfall 2: Confusing the local name with the real resource name or ID

The tell: You name a resource in HCL and expect to see something called my app vpc in the AWS console. Or you reference aws vpc.my app vpc expecting to get the VPC's human readable name tag. Neither is true. The local name only exists in HCL.

Fix: Keep two mental buckets separate. Bucket one: names in HCL (aws vpc.main, aws subnet.public), these are your handles for wiring resources together in config. Bucket two: names in the cloud, these are assigned by the API and stored in state. If you want a human readable name visible in the console, set a Name tag or a name argument (depending on what the resource type supports).

Pitfall 3: Referencing a computed attribute before it exists, outside of a proper reference

The tell: You try to use a computed attribute in a context where Terraform can't model the dependency, for example, inside a count expression or a for each key, where Terraform needs to know the value at plan time before anything is applied. Terraform errors with something about "value is not known until apply" and it can't proceed.

Fix: Computed attributes can be referenced freely in most argument positions, Terraform handles the dance automatically. The restriction is in structural positions: count, for each, and certain provider configurations need values known at plan time. For those positions, use literal values, variables, or locals rather than references to computed attributes. This restriction is explored more at Rung 7 when modules and for each interact.

Pitfall 4: Overusing depends on instead of natural references

The tell: You have depends on in many resource blocks. Your configuration is hard to follow because the ordering rationale is scattered in depends on clauses rather than visible at the points of use. Occasionally, plans run slower than expected because Terraform can't parallelize as much as it could.

Fix: Ask whether you can communicate the ordering through a reference. If Resource B needs something from Resource A, see if there's an attribute of A that B actually uses, reference it. That gives you both the correct ordering and the value. Only fall back to depends on when the dependency is purely behavioral (Resource B needs A's side effects but doesn't use any of A's attributes).

Pitfall 5: Assuming all providers are clouds

The tell: A teammate adds a random provider (for generating random suffixes on resource names) or a local provider (for writing files to disk) or a null provider, and you're confused because these aren't API services. You try to find the "cloud" these correspond to.

Fix: Expand the mental model. A provider is any plugin that manages a lifecycle: create, read, update, delete. manages random values with a stable lifecycle. manages files on disk. manages time based resources. Many organizations also write internal providers for their own APIs. The pattern is identical regardless of what's behind it.

Pitfall 6: Editing the configuration to add a new provider but forgetting to re run init

The tell: You add a new required providers entry for, say. You run. Terraform errors that it can't find a required provider. You've already defined the provider, so why doesn't it work?

Fix: is not a one time setup command. It must be run every time you change required providers, adding, removing, or changing a provider source or version constraint. Init is what actually downloads the provider binary. Until init runs, the provider doesn't exist in and Terraform can't use it. Make init becomes plan becomes apply the automatic sequence in your muscle memory.

Terms used.
HCL (HashiCorp Configuration Language): The configuration language Terraform uses. Structured around blocks and arguments; designed for human readability and unambiguous machine parsing. Not a general purpose programming language.
Block: A named structure in HCL with a type, zero or more string labels, and a body enclosed in. Examples.
Argument: A key value pair inside a block body that configures that block. Arguments are values you supply to the provider or to Terraform itself. Example.
Attribute: A value associated with a resource that Terraform learns from the cloud, either after creation (computed) or by reading existing state (refreshed). Referenced with syntax. Example: aws vpc.main.id.
Provider: A downloadable plugin that knows how to interact with a specific external API. Providers implement the create/read/update/delete operations for every resource type they support. Not limited to clouds, providers exist for databases, SaaS tools, version control systems, and more.
required providers: A nested block inside the block that declares which providers a configuration needs, where to download them from (source), and which versions are acceptable (version constraint).
Version constraint: A string that expresses acceptable provider versions. Common operators: (pessimistic, allows rightmost increment), and comma separated ranges. Example.
Provider lock file: The file written by. Records the exact provider version selected and a hash of the binary. Committing it ensures everyone on the team uses identical provider versions.
Resource address: The identifier that uniquely names a resource within a Terraform module. Example: aws subnet.public. Used in plan output, state, and depends on lists.
Implicit dependency: A dependency Terraform infers automatically because one resource's argument contains a reference to another resource's attribute. No explicit depends on needed; the reference itself establishes ordering in the dependency graph.
depends on: A meta argument available on resource blocks (and some others) that explicitly declares a dependency when no attribute reference communicates it. Takes a list of resource addresses. Use sparingly.

Going deeper.

Read:
The official HCL language specification covers the full syntax, including heredoc strings, for expressions, splat operators, and the dynamic block. You don't need all of it now, but scanning the block and expression sections will solidify what you learned here.
Your chosen provider's documentation on the Terraform Registry (registry.terraform.io) lists every resource type, its required and optional arguments, and its computed attributes. Pick one resource type you'll use soon and read its full docs page.

Practice:
Chain three resources by reference: create a VPC, then a subnet that references the VPC's id, then a route table association that references both the subnet's id and an internet gateway's id. Run and read the ordering Terraform infers.
Intentionally break the reference by referencing an argument name that doesn't exist on a resource. Read the error message. Get comfortable with how Terraform reports attribute reference errors.
Look at the file after running init. Understand what each field records and why it matters for team reproducibility.

Bridge to Rung 3, The Plan/Apply/Destroy Lifecycle:
You now have a configuration with a real implicit dependency graph. Rung 3 is about what Terraform does with that graph: the refresh step that reconciles config with reality, the diff that becomes the plan, and the three kinds of changes Terraform might perform (create, update in place, replace). The graph you built here is the exact thing Terraform walks when executing a plan and apply. Understanding the lifecycle means understanding what happens to that graph from run to run as your infrastructure and your config evolve.


Part 7. The Plan Apply Destroy Lifecycle.

L03, The Plan/Apply/Destroy Lifecycle.
Plan is a contract, not a preview: every symbol Terraform prints tells you exactly what will happen to real infrastructure, read it completely before you consent.

Tier: Novice Lesson handle: A plan showing a create, an in place update, and a replacement, saved to a file and applied exactly as reviewed.

Intuition.

Imagine you need surgery. The surgeon walks into the pre op room and says: "We're going to do some surgery on you. Sign here." You would refuse. What you actually want, what every responsible surgical team delivers, is a pre operative briefing: "We are going to make a four centimeter incision below your left knee, remove the damaged ligament, anchor a graft from your patellar tendon, close in three layers, and you'll be in recovery by 2 pm." That is a contract. You are consenting to this specific set of actions, not to "whatever we decide once you're under."

is that briefing. It is Terraform walking you through every incision it intends to make before you hand over the keys. The plan output lists, resource by resource, exactly what will be created, what will be changed in place, what will be destroyed and re created, and what will simply be destroyed. Your job before typing is to read it, all of it, and confirm that you understand and accept every line.

Now extend the analogy to the scariest symbol in the plan output: the replacement. A replacement is not a modification of the existing organ. It is an amputation and a reattachment. Terraform will destroy the existing resource first (or build the replacement first, depending on the strategy), and then create a new one. In infrastructure terms that might mean: your database is deleted and a new empty one is provisioned in its place. Your load balancer is torn down, traffic goes nowhere for a moment, then a new one appears. Your virtual machine is terminated, and everything that was only in memory is gone forever. A replacement is not a tweak. It is a destructive operation with a new resource attached to the end of it. If you skim the plan and miss the symbol, you will cause an outage or lose data without ever intending to.

This lesson teaches you to read the plan the way a surgeon reads the pre op checklist: methodically, with each symbol understood, and with a clear mental model of what happens when you say yes.

What's actually happening.

The refresh diff act loop.

Every time you run, Terraform executes a three phase loop before printing a single line of output.

Phase 1, Refresh. Terraform calls the provider APIs to read the current real world state of every resource it knows about. If your state file says you have an EC2 instance with ID, Terraform asks AWS: "Does this instance exist, and what are its current attributes?" The provider returns the live attributes. This matters because the real world may have drifted since the last apply, someone may have changed a tag in the console, a security group rule may have been added manually, or the resource may have been deleted entirely. The refresh phase reconciles the state file's picture with reality before doing anything else.

There is a flag, that skips this phase. It is occasionally useful in very large environments where refreshing hundreds of resources is slow. But it means Terraform is planning against the last known state, not actual reality. Do not use it routinely.

Phase 2, Diff. Terraform computes the difference between two things: the desired state expressed in your configuration files, and the current state returned by the refresh. For each resource address, Terraform asks: "Does the desired configuration match what currently exists?" If yes, the resource shows as no op. If no, Terraform determines what kind of change is needed and whether that change can be done in place or requires replacement.

Phase 3, Act (the plan output). Terraform takes the results of the diff and produces the plan: the ordered list of actions it would take. At this stage, nothing has happened yet. No API calls have been made against your infrastructure. The plan is purely a proposal. The proposal is what you read.

When you run without a saved plan file, Terraform runs all three phases again and then immediately acts on the new plan. When you run with a saved plan file, Terraform skips re running the loop and executes exactly the plan you reviewed. That distinction is the heart of the plan/apply race, which we will get to shortly.

The four change types.

Terraform's plan output uses a small set of symbols to describe every proposed change. Understanding each symbol is non negotiable., Create. A resource exists in your configuration but not in the current state. Terraform will call the provider's create API to bring it into existence. This is additive. It does not touch anything that already exists. New resources are always displayed in green in a terminal that supports color.

Example plan line, Update in place. A resource exists in both the configuration and the current state, but one or more attributes differ. Terraform will call the provider's update API to change only those attributes, without destroying and recreating the resource. The resource retains the same real world ID. This is the least disruptive change type. Attribute lines that are changing show the current value crossed out and the new value below (or on the same line with an arrow), while lines that are not changing are often omitted from the output unless you pass and inspect the full plan file.

Example plan line:

or, Replace (Replacement). A resource exists in both the configuration and the current state, but one or more attributes have changed and those attributes cannot be updated in place, the provider requires that the resource be destroyed and re created. The symbol means destroy first, then create. The symbol means create first, then destroy (which is the behavior of create before destroy, covered in Rung 9). Either way, this is a destructive operation. The existing resource goes away. A new one takes its place. They are not the same resource, the new one will have a different real world ID, potentially a different IP address, a different ARN, a different creation timestamp. Anything downstream that was pointing at the old resource by ID may break.

Example plan line:

Note the annotation on the attribute that triggered it. Terraform explicitly tells you which argument caused the replacement decision. Read that annotation. It tells you whether the replacement was intentional (you wanted a new AMI) or accidental (you changed a tag format and didn't realize the provider treats that argument as immutable)., Destroy. A resource exists in the current state but not in your configuration. Terraform will call the provider's delete API to remove it from the real world. This is also displayed in red. Seeing a destroy you did not expect is a serious warning sign, it may mean you accidentally deleted a resource block from your configuration, or that a refactor moved a resource to a different address without using.

What forces a replacement.

Not every attribute change triggers a replacement. The provider documentation for each resource type marks specific arguments as ForceNew. ForceNew is the provider's signal that the underlying cloud API does not support updating this attribute on an existing resource, it is immutable once set. If you change a ForceNew argument, there is no in place update path. Terraform must destroy the old resource and create a new one.

Common ForceNew examples (illustrative, not exhaustive):
The AMI ID of an EC2 instance. Once a virtual machine is running a given image, the cloud API does not let you swap the base image in place. You need a new machine.
The availability zone of many resources. Infrastructure pinned to cannot be moved to without being recreated.
The name of a resource if the provider uses the name as an immutable identifier. Some providers let you rename resources via update; others require replacement.
The engine version of a managed database, in certain major version upgrade scenarios where the provider treats major upgrades as a destroy and create operation.

The pattern to watch for: you are changing what looks like a metadata field or a configuration tweak, but the plan output shows. That is the provider telling you the change you made is not as small as it looks. Before accepting the plan, ask yourself: what is the impact of this resource being destroyed and recreated? Does anything depend on its ID? Will there be downtime? Is there data on this resource?

Saving a plan with out and applying that exact file.

Here is a scenario that trips up many beginners. You run, read the output carefully, decide it is safe, walk away to get coffee, come back, and type. Between your plan and your apply, a colleague pushed a change to the same configuration. The apply re runs the plan phase against the new configuration. You approved one thing; a different thing was applied.

This is the plan/apply race condition. It is not hypothetical, in any team environment where multiple people share a configuration, this happens.

The fix is the flag:

This saves the computed plan to a binary file called tfplan. When you then run:

Terraform does not re run the plan phase. It executes exactly the plan that was saved in that file. What you reviewed is what gets applied. The contract is honored.

There are two important nuances. First, the saved plan file is a binary artifact, not human readable text. You cannot open it in a text editor and see the changes. The human readable output you saw during is what you review before saving; the file is what guarantees fidelity on apply. Second, a saved plan file can become stale if the real world state changes between when you planned and when you apply. Terraform will detect this mismatch during apply and refuse to proceed, asking you to re plan. This is a safety mechanism, not a bug.

In automated CI/CD pipelines, the pattern is: plan in one step, save to a file, store the file as a pipeline artifact, require a human approval, then apply the saved file in a subsequent step. This is the correct production workflow and it maps directly to what you are learning here.

Without, the gap between plan and apply lets someone else's change slip in unreviewed.

destroy as the inverse of apply.

is shorthand for running an apply where every resource is marked for deletion. It is the inverse of the state you built with apply. Running it will present you with a plan that shows for every resource Terraform manages, and then, after confirmation, will call the delete API for each one.

In isolated development environments (a personal sandbox, a short lived feature branch environment), destroy is a clean and useful tool. You spin up, you work, you tear down, you pay nothing after the work session ends.

In shared or production environments, has a large blast radius. Blast radius is the scope of damage an operation can cause if it goes wrong or is run unintentionally. A destroy in a production environment managed by a shared root module can take down every resource in that module simultaneously. For this reason, many teams apply prevent destroy lifecycle rules to critical resources (covered in Rung 9), and restrict who can run destroy against shared environments.

One subtlety: also takes and flags. will plan a destroy only for that single resource. This is the same surgical escape hatch as on plan and apply. The same cautions apply.

target as a deliberate escape hatch.

tells Terraform to limit its plan or apply to a single resource (or a module). Everything else is ignored.

This sounds appealing when you are in a hurry: "Just apply this one resource, don't touch anything else." The problem is that Terraform's dependency graph means resources are interdependent. When you apply only part of the graph, the state can end up in an inconsistent intermediate condition, some resources updated, others not, with the dependency relationships between them potentially violated.

exists for specific legitimate uses: recovering from a partially failed apply where only certain resources need to be retried; importing a resource (Rung 9); addressing a narrow bug in a provider without triggering a full plan. It is not a shortcut for "I only want to think about this part of my configuration right now."

When you reach for out of habit or convenience, stop. Ask: why is the full plan doing something I don't want? The answer to that question is almost always "fix the configuration so the full plan is correct," not "use to hide the parts I don't want to deal with."

The workflow (copy this).

This is the workflow you follow every time. Make it habitual before you build any shortcuts.

1. Make three deliberate changes.
In your configuration, write a change that will produce a create, a change that will produce an in place update, and a change that will produce a replacement. For example:
Add a new resource block (create).
Change a tag or description on an existing resource (in place update, if the provider supports tag updates in place).
Change a ForceNew attribute on a resource, look up the provider docs to find one, such as an AMI ID on an EC2 instance or an availability zone (replacement).

2. Run the plan and save it.

Read the output completely as it scrolls by. Do not proceed until you have read every resource block in the output.

3. Read every symbol.
For each resource in the plan output:
Is it (create)? Confirm you intended this resource to be created.
Is it (update in place)? Confirm which attributes are changing and why.
Is it or (replacement)? Stop. Read the annotation. Understand what will be destroyed. Consider the blast radius.
Is it (destroy)? Stop. Confirm this destroy was intentional.
Check the summary line at the bottom: Does the count match your mental model of the three changes you made?

4. Apply the saved plan.

This applies exactly what you reviewed. Confirm the prompt (or note that when a saved plan file is provided, Terraform applies without an interactive confirmation prompt, the review step was when you saved the plan).

5. Confirm reality matches.
After the apply completes, run:

A clean output confirms that what Terraform applied matches what your configuration declares. If there are remaining differences, something went wrong during the apply or there is drift you did not account for.

Produce the artifact.

Copy this checklist into every code review, runbook, or team wiki that governs Terraform changes. Use it before every in a shared or production environment.

Pitfalls.

Pitfall 1: Skimming the plan and approving blindly.
The plan output for a large configuration can be hundreds of lines. After the tenth time you have applied a plan and it was fine, there is a strong temptation to glance at the summary count and type yes. This is how teams accidentally delete databases and terminate load balancers. The plan is not a formality, it is the only moment before apply when a human can catch a mistake.

The tell: You are reading the summary line  but not reading the individual resource blocks above it.

Fix: Make it a rule, never approve a plan you haven't read completely. If the plan is too long to read, that is a signal that your root module is too large and should be split (Rung 8), not a reason to skim faster.

Pitfall 2: Not noticing the /+ replacement symbol.
A replacement is visually similar to a combined destroy and create in the same block. Beginners often see a resource block in the plan and notice it has many lines (the new resource's attributes being created) and miss the or at the header of the block.

The tell: You apply a plan expecting an in place update and discover afterward that a resource was destroyed and recreated, possibly causing downtime or losing the original resource's ID.

Fix: Before reading the attribute lines inside any resource block, read the header symbol and the resource type/name. The symbol is always on the first line of the block. Search the plan output explicitly for before accepting.

Pitfall 3: Planning without out and applying without the saved file (the race).
You run, see a good plan, then run without specifying the saved plan file. Between those two commands, someone else pushes a change. The apply re plans and acts on the new, unreviewed configuration.

The tell: You are running and as separate commands without /. In any team context, this is a race condition waiting to happen.

Fix: Always use in team environments. Make it a CI/CD requirement: plan with, artifact the plan file, gate on approval, apply the file.

Pitfall 4: Using target as a habit.
feels convenient. It is not. When you habitually use to apply "just the resource I care about," you bypass Terraform's dependency graph, leave the state in an intermediate condition, and create situations where a future full apply sees unexpected changes because previous targeted applies left things inconsistent.

The tell: You are reaching for because the full plan shows changes you "don't want to deal with right now."

Fix: Treat as a break glass tool. If the full plan is showing changes you don't understand or don't want, the fix is to understand why those changes are in the plan and fix the configuration, not to hide them with.

Pitfall 5: Running destroy without scoping the blast radius.
in a large shared environment is a very large red button. In a root module that manages fifty or a hundred resources for a shared environment, destroy will try to delete all of them.

The tell: You are running in a shared environment to clean up a single resource, or you are running it in a production context without verifying what the module manages.

Fix: Before running, read the plan it produces. Verify the list of resources that will be destroyed. If you only want to remove one resource, use, but note this has the same caveats as generally. For production environments, consider using prevent destroy lifecycle blocks on critical resources so that accidental destroy attempts fail loudly (Rung 9).

Pitfall 6: Assuming every change is in place.
Beginners often assume that any configuration change will be applied surgically, modifying the existing resource without disruption. This is only true for attributes the provider marks as updatable. Many attributes are ForceNew and require replacement. Checking whether a specific argument is ForceNew requires reading the provider documentation for that resource type.

The tell: You changed what you thought was a minor attribute (a name, a size, a zone, a version) and the plan shows replacement instead of in place update.

Fix: Before making configuration changes on critical resources, check the provider docs for the resource type and identify which arguments are marked as requiring replacement. This is especially important for stateful resources like databases and object storage, where replacement means data loss unless you have a separate backup strategy.

Terms used.
Refresh: The first phase of, in which Terraform calls provider APIs to read the current real world state of all tracked resources and update its in memory picture of reality.
Plan: The second and third phases of the plan operation, comparing desired configuration against current state, and producing an ordered list of proposed actions. Also refers to the human readable output you read before applying.
Apply: The operation that executes the proposed plan, calling provider APIs to create, update, or delete resources. With a saved plan file, apply executes exactly the reviewed plan.
Destroy: An apply operation where every managed resource is marked for deletion. Also used narrowly via as a convenience command.
Create: A plan action that provisions a new resource that does not yet exist in the current state.
Update in place: A plan action that modifies attributes of an existing resource without destroying and recreating it. The resource retains its real world ID.
Replacement ( or ): A plan action that destroys an existing resource and creates a new one in its place, triggered by a ForceNew attribute change. The new resource has a different real world ID.
ForceNew: A property of a provider resource argument indicating that the argument is immutable once set, changing it requires destroying and recreating the resource rather than updating it in place.
Saved plan: A binary file produced by that captures the exact proposed changes. Passing this file to applies those exact changes without re running the plan phase.: A flag that restricts a plan or apply to a specific resource address or module, bypassing the full dependency graph. Intended for emergency use, not routine workflow.
Blast radius: The scope of infrastructure that could be affected or damaged by a given operation. A destroy on a large shared module has a large blast radius; a targeted update to a single security group rule has a small one.

Going deeper.

Read:
The Terraform documentation on the resource lifecycle and the create before destroy lifecycle meta argument. Understanding when Terraform chooses versus ordering will become important when you start managing resources that other resources depend on at the network or identity level.
The provider documentation for any resource type you are working with, specifically looking for arguments annotated as requiring replacement. The AWS, GCP, and Azure providers all document this in the resource argument reference sections.

Practice:
Intentionally trigger a replacement. Find a ForceNew argument on a resource you are using (the AMI ID on an EC2 instance is a reliable example), change it in your configuration, run, and observe the symbol and the annotation. Then either apply it to experience the replacement, or revert the change. The goal is to see it in a controlled environment before you encounter it accidentally in a production plan.
Practice the full workflow, read the output, then. Do this enough times that it becomes muscle memory before you ever touch a shared environment.

Bridge to Rung 4:
Everything you have done in this lesson operates on fixed, hardcoded values, a specific AMI ID, a specific instance name, a specific tag value. In the next rung, you will learn to parameterize those values using input variables, outputs, and locals. Instead of changing the configuration text every time you want a different AMI or a different environment name, you will pass those values in, and the plan/apply lifecycle you just learned will operate on whatever values are supplied. The discipline of reading the plan carefully becomes even more important once values are injected at runtime, because the plan is the only place where you see the concrete values that will actually be used.


Part 8. Variables Outputs And Locals.

Lesson 4, Variables, Outputs, and Locals.
The interface layer: Input variables, locals, and outputs are how a Terraform configuration separates "what changes per environment" from "what stays the same", and how it communicates results to the outside world.

Tier: Novice Lesson handle: A configuration with typed/validated variables, a locals computed naming convention, an output, and a demonstrated precedence override.

Intuition.

Imagine a large industrial machine, a bread factory, say. The machine itself is fixed: conveyor belts, ovens, kneading arms, timers. But on the front panel there are a row of dials. One sets the baking temperature. One sets the loaf size. One controls how long the second rise takes. You do not reach inside the machine and rewire the oven every time you want to change the temperature. You turn the dial. The internals stay stable; only the inputs change.

That is what input variables are in Terraform. The machine, your resource blocks, your provider config, your dependency graph, stays the same. The dials on the front panel are the variable blocks. When you hand this configuration to a colleague and say "here, use this to build a staging environment," they do not need to read the wiring. They just turn the dials.

Now look deeper into the machine. Behind the front panel, there are gears. Nobody outside the machine ever touches those gears directly, they are intermediate mechanisms. A gear might take the dial value for "loaf size" and compute the correct drum rotation speed, then pass that derived value forward to three separate mechanisms. The gear computes once, and every mechanism that depends on it reads from the same gear. If you changed the loaf size dial, you would only update the gear logic in one place, and every downstream mechanism would automatically pick up the new value.

That is what locals are. They are gears: intermediate computed values, derived once, referenced everywhere. They exist entirely inside the configuration. No one outside can set them or read them. They are your place to write once and then use local.name prefix in a dozen resource names without repeating the expression.

Finally, on the other side of the machine, the output side, there is a readout panel. It shows you the results after the machine has run: the IP address it provisioned, the DNS name it registered, the ARN of the IAM role it created. These are the outputs. They tell you, the operator, what happened. They also allow a second, downstream machine to consume those values, one configuration can read the outputs of another.

Some of those readout displays have frosted glass over them. You can tell a display exists, you can see its label, "database password", but you cannot read the value through the glass. That is what does on an output. The value is masked in the terminal. It does not appear in in the clear. It does not appear in plan logs.

But here is the part that fools almost everyone: the frosted glass is only on the readout panel. The value is still flowing through every gear and wire inside the machine. And most importantly, it is written in full, in plaintext, inside the state file. The glass is a display filter, not a vault. If you need the actual secret to be safe, you need to protect the state file, and that is the subject of the next rung.

What's actually happening.

Input variables: type, default, description, validation.

When Terraform evaluates your configuration, it builds a variable table at the very start. Every variable block you declare contributes one row to that table. The value in that row is resolved from external sources (more on precedence shortly). Only after the variable table is finalized does Terraform begin evaluating resource blocks.

A bare variable block looks like this:

Each argument serves a distinct purpose:

type is a constraint, not just documentation. When Terraform reads a value from a tfvars file, an environment variable, or a flag, it attempts to convert that value to the declared type. If conversion fails, Terraform stops before it touches any infrastructure. You do not get an apply that half succeeds because an integer was passed where a string was expected. The available primitive types are string, number, and bool. You can compose these into collections with, and into structured objects with and. Leaving the type off entirely  is legal but forfeits all protection, the variable will accept anything, silently.

default makes the variable optional. If a value is not supplied from any external source, Terraform uses the default. If there is no default, the variable is required, omitting a value for it causes an error. The default must be a literal value; it cannot reference other variables or locals, because those are not yet evaluated.

description is read by humans and by tooling., CI dashboards, and registry pages surface descriptions. A description that says "The environment name" is useless. A description that says "Deployment environment. Used as a prefix in all resource names. Accepted values: dev, staging, prod." saves a future engineer ten minutes of archaeology.

validation is the part most beginners skip, and it is the part that pays the most dividends. A validation block lets you express a constraint that the type system cannot, not just "this must be a string" but "this string must be one of these three values." The block contains a condition (any expression that returns a bool) and an error message (a string shown to the user when the condition is false):

Why does this matter? Because without validation, a typo like or will sail through the variable stage and fail later, maybe during a resource creation, maybe at a naming collision, maybe as an API error from the cloud provider that references an obscure resource several levels deep in the apply. With validation, the failure happens at the earliest possible moment, with a message you wrote, before any resource is touched. That is the deal: validate early, fail cheap.

You can have multiple validation blocks on a single variable, each testing a different condition.

Locals: derived intermediate values.

A locals block (note: the block type is locals, plural, but you reference individual values as local.name, singular) lets you compute values once and reuse them many times. The classic use case is a naming convention:

Now instead of writing in forty resource name arguments and four module calls, you write local.name prefix. When the naming convention changes, say, the team decides region should come before environment, you change it in one place. The expression is evaluated once per plan/apply run. There is no caching concern; Terraform is not a general purpose programming language, and locals are not memoized across runs. They are simply an evaluation shortcut within a single run.

Locals can reference other locals. The order of evaluation is determined by Terraform's dependency graph, just like resources. If local.full name references local.name prefix, Terraform evaluates local.name prefix first. Circular references between locals are caught as errors at parse time.

Locals cannot be overridden from outside. There is no flag, no environment variable for locals, no tfvars entry. They are entirely internal. This is by design, locals are meant to be the stable, shared logic inside the configuration, not a dial you expose to callers.

One thing to watch: locals can become a hiding place for complexity. If you find yourself with a locals block containing ten nested function calls that output a value nobody can trace without an hour of debugging, that is a code smell. Locals should clarify, not obscure. If a local's value is not obvious from its expression, add a comment.

Outputs: exposing results to humans and to other configurations.

An output block declares a value that Terraform will display after a successful apply and store in state. The minimal form is:

After completes, Terraform prints all outputs. You can retrieve them later with or. The values are also stored in state, which allows other configurations to read them via a terraform remote state data source (a topic covered in Rung 6).

Outputs serve two audiences:

Humans: after a fresh apply, you typically need some piece of information to proceed, the load balancer DNS name to configure your application, the database endpoint to put in a config file, the IP to hand to another team. Outputs surface that information without requiring anyone to dig through the state file or the cloud console.

Other Terraform configurations: a "platform" configuration might create a VPC and output the subnet IDs. An "application" configuration can consume those IDs via terraform remote state. Outputs are the contract between configurations.

The description on an output is as important as on a variable. Write what the value is and what it is for, not just what it contains.

Variable source precedence.

When you run or, Terraform needs to resolve every variable to exactly one value. Multiple sources can supply a value for the same variable, and Terraform has a strict precedence order for breaking ties. From lowest to highest priority:
default in the variable block, the fallback when nothing else provides a value.
A terraform.tfvars file (or files, loaded in lexicographic order), automatically loaded variable definition files in the working directory.
Files passed with, explicit tfvars files, in the order they appear on the command line.
Environment variables prefixed with TF VAR, for example, sets the environment variable. The name is case sensitive and must match the variable name exactly.
flags on the command line, the highest priority source; overrides everything else.

This precedence is qualitative and worth internalizing rather than memorizing mechanically. The mental model is: the closer to the invocation point, the higher the priority. A default is baked into the configuration and is the furthest from the operator. A flag is typed right at the moment of invocation and is the closest. Environment variables sit in between, they are set in the shell that runs Terraform, which makes them useful for CI systems that inject secrets via environment.

The practical importance of this order is debugging. When a variable has an unexpected value during an apply, you trace it backward through the precedence chain: Was there a flag in the command? Was TF VAR set in the environment? Is there an auto loaded tfvars file overriding the default? The precedence order tells you where to look.

A note on terraform.tfvars vs environment specific tfvars: many teams use files like dev.tfvars, staging.tfvars, and prod.tfvars, and pass the correct one explicitly with. The terraform.tfvars file is auto loaded, which is convenient for local development but can be surprising, if a colleague checks out your repository and runs apply, they pick up your local terraform.tfvars values without realizing it. Being explicit about tfvars files in your CI invocations is safer.

sensitive: display filter, not encryption.

Marking a variable or output tells Terraform to redact its value from CLI output and plan summaries. In a plan, the value appears as. In an output, will refuse to display it in plain text without the flag (and even then, the caller receives the raw value and must handle it carefully).

What sensitive does not do:
It does not encrypt the value in the state file. The state file contains the value in plaintext.
It does not prevent the value from appearing in provider API calls. If a sensitive variable is passed to a resource argument, the provider sends it to the cloud API in the clear.
It does not prevent the value from appearing in logs if a provider or provisioner prints it.
It does not propagate automatically. If a sensitive variable is used inside a locals value, that local is automatically tainted sensitive by Terraform (it will be redacted). But once you pass it into a resource argument, the resource attribute may or may not inherit the sensitivity flag depending on the provider's configuration schema.

The purpose of sensitive is to prevent accidental exposure in terminal output, CI logs, and plan artifacts that are shared or stored. It is a guardrail against someone running in a shared screen share session and inadvertently broadcasting the value. It is not a security boundary.

The real security boundary is access control over the state file. Because the state file contains every attribute of every resource Terraform manages, including every value that flowed through a sensitive argument, the state file must be treated as highly sensitive. Who can read the state file can read every secret Terraform ever wrote. This is exactly why Rung 5 begins with "State is the source of truth" and why Rung 6 covers remote backends with access control and encryption at rest. The sensitive flag is the appetizer; protecting state is the main course.

The workflow (copy this).

Work through these steps in a real directory. The goal is to arrive at the artifact defined below, a working configuration that demonstrates typed variables, validation, locals, outputs, and observable precedence.

Step 1, Declare your variables with types and descriptions.

Open or create variables.tf. For every value that will differ between environments or callers, declare a variable block. Fill in type, description, and default if the variable is optional. Start simple: three variables covering project name, environment, and region.

Step 2, Add validation blocks to constrain non obvious inputs.

For any variable where not all strings (or numbers) are valid, environment names, instance sizes, numeric bounds, add a validation block. Write the condition as an expression that returns true for valid input and false for invalid. Write an error message that tells the user exactly what is wrong and what values are acceptable. Run after each block to catch syntax errors early.

Step 3, Compute a naming convention in locals.

Open or create locals.tf. Write a locals block that derives a name prefix from your variables. Add a common tags map that every resource should receive. Reference local.name prefix in at least two resource name arguments and local.common tags in at least two resource tags arguments. Verify that changing one variable value propagates correctly to all names and tags by running.

Step 4, Expose a result as an output.

Open or create outputs.tf. Add at least one output block for a value a caller would need, an IP address, a DNS name, an ARN. Add a description. Mark it if it contains a credential or token. Run in a safe sandbox (a local provider like works fine for practice) and observe the output printed at the end.

Step 5, Override a default via tfvars, then via var, to see precedence.

Create a file named dev.tfvars that sets your environment variable to. Run and confirm the value is used. Then run and confirm the flag wins. Finally, set in your shell and run, confirm the environment variable takes effect (and then that overrides it). Unset the environment variable when done. This exercise makes the precedence chain visceral rather than theoretical.

Produce the artifact.

Copy this template into your working directory. Fill in the bracketed placeholders. This is the deliverable that marks completion of Rung 4.

Annotated precedence ladder (highest wins):

When a variable has an unexpected value, walk this ladder from top to bottom. The first source that has a value for the variable wins.

Pitfalls.

Pitfall 1: Untyped variables that silently accept garbage

The tell: your variable block has no type argument, so it defaults to any. A misconfigured tfvars file passes a list where you expected a string. Terraform cheerfully accepts it, and the failure surfaces as a confusing resource level error deep in the apply.

Fix: always declare type. If the type really is dynamic, declare explicitly as a deliberate choice, add a comment explaining why, and use a validation block to compensate.

Pitfall 2: Missing validation means bad input fails late and cryptically

The tell: a colleague runs apply with (instead of ). The apply proceeds, creates resources with names that violate your conventions, and fails fifteen steps later when a downstream resource tries to reference a nonexistent resource by the expected name.

Fix: add validation blocks to every variable where the set of valid values is smaller than the full type allows. The error message should name the acceptable values explicitly. Failing early with a clear message is always cheaper than failing late with a cryptic one.

Pitfall 3: Using a variable where a local is the right tool, and vice versa

The tell: your configuration has a variable called name prefix that callers are expected to pass in. When they do not, they get an error, even though the prefix is deterministically derived from other variables you already have. Alternatively, you have a local that callers try to override and cannot understand why their value is being ignored.

Fix: use a variable for anything that varies by caller or environment. Use a local for anything derived from other values. The rule of thumb: if a human outside this configuration needs to choose the value, it is a variable. If the configuration itself can compute it from other variables, it is a local.

Pitfall 4: Not knowing precedence, so a variable's value is a mystery

The tell: you run and a variable has a value you did not expect. You check the tfvars file, the right value is there. You set the right default. But the plan is using something different. You spend thirty minutes confused.

Fix: check the precedence chain in order: Is there a flag in the invocation? Is set in the environment? Is there an auto loaded terraform.tfvars or in the working directory overriding the value you thought you were passing? The most common surprise is a terraform.tfvars file left over from a previous test that is being auto loaded silently. Delete or rename it if it is no longer intentional.

Pitfall 5: Believing sensitive encrypts state

The tell: a team marks their database password output as, treats that as a security measure, and commits their state file to a public repository. The password is exposed.

Fix: understand that is a display filter, not a security boundary. It prevents the value from appearing in terminal output and plan logs. It does nothing to the state file. Treat your state file with the same access control you would apply to a file containing all your production credentials, because that is effectively what it is. Rung 5 and Rung 6 cover this in depth.

Pitfall 6: Putting secrets in plaintext tfvars files committed to Git

The tell: your prod.tfvars file contains. It is committed to your Git repository. Anyone with repository access, now or in the historical commit log, can read the password.

Fix: never put secrets in files that are or might be committed to version control. Use one of these patterns instead: inject secrets via TF VAR environment variables set by your CI system's secrets manager; use a data source to read the secret from a dedicated secrets manager (Vault, AWS Secrets Manager, etc.) at apply time; or use a partial configuration with a backend that itself handles secret references. A entry for is a useful safety net but is not a substitute for the above, a that is misconfigured, or a developer who uses to force add a file, will bypass it.

Terms used.

Input variable, a declared parameter for a Terraform configuration. Defined with a variable block. Callers supply values from tfvars files, environment variables, or flags. Read inside the configuration as.

Type constraint, an argument on a variable block (, etc.) that restricts what values Terraform will accept for that variable. Values that cannot be converted to the declared type cause an error before any infrastructure is evaluated.

Default, an optional argument on a variable block that provides a fallback value used when no external source supplies the variable. A variable with no default is required; omitting its value is an error.

Validation, a block inside a variable declaration containing a condition expression and an error message. When the condition evaluates to false, Terraform halts with the error message before performing any plan or apply actions. Used to enforce constraints beyond what the type system can express.

Locals, a locals block containing one or more name expression pairs. Values are derived from variables, other locals, or resource attributes. Referenced inside the configuration as. Cannot be set from outside the configuration.

Output, a block that exposes a named value after a successful apply. Displayed in the terminal, stored in state, and consumable by other configurations via terraform remote state. Defined with an output block.

tfvars, a file (typically named terraform.tfvars, or ) containing variable assignments in HCL syntax. The terraform.tfvars and files are loaded automatically; others must be specified with.

Variable precedence, the priority order Terraform uses when the same variable has a value in multiple sources. From lowest to highest: default becomes auto loaded tfvars becomes becomes TF VAR environment variable becomes flag.

Environment variable (TF VAR ), an OS level environment variable whose name matches the pattern. Terraform reads these at startup and uses them to populate the corresponding input variable. The name match is case sensitive.

Sensitive, an argument on a variable or output block  that instructs Terraform to redact the value in CLI output, plan summaries, and logs. Does not encrypt the value; does not protect it in the state file. A display filter only.

Going deeper.

Read:
The official Terraform documentation on Input Variables covers all type constraints, the full validation syntax, and how ephemeral values (a newer feature) interact with the variable system. Read the section on type conversion carefully, it explains exactly when Terraform will coerce a value and when it will reject it.
The Outputs documentation covers the depends on argument for outputs (used when an output's readiness depends on a side effect not visible in the dependency graph) and the precondition block, which lets you assert things about output values before they are exposed.
The command reference explains how to retrieve outputs programmatically  for use in scripts.

Practice:
Build a variables.tf for a hypothetical environment: three environments, two regions, a numeric instance count with bounds, and a list of strings variable for allowed CIDR blocks. Write validation blocks for all of them. Run to check syntax; then deliberately pass an invalid value and observe the error message.
Write a locals.tf that derives a full naming convention, a domain name (combining project and environment), and a tags map. Use the locals in at least five resource (or null resource) name arguments to verify the single point of change property.
Run the precedence experiment from the workflow section: tfvars, then, then TF VAR, then, observing which wins at each step. This takes fifteen minutes and removes all future confusion about variable origin.

Bridge to Rung 5:
This lesson ends with a loose thread: hides values from your terminal, but those values land in plaintext in the state file. Every variable you validated, every local you computed, every output you produced, Terraform records the results in state. The state file knows the ID of every resource, the IP of every machine, the ARN of every role, and the value of every attribute including the ones you marked sensitive. Rung 5 is entirely about what state is, why it is the authoritative record of your infrastructure, and what happens when it gets out of sync with reality. Before you can safely operate a shared Terraform configuration, you need to understand state as deeply as you now understand variables. That is where we go next.


Part 9. State The Source Of Truth.

Lesson 5, State: The Source of Truth.
The map is not the territory, but in Terraform, state is the only map that counts: Terraform's state file is the authoritative record linking every address in your configuration to the real world infrastructure it governs, and safe surgery on that record is how you refactor without destroying anything.

Tier: Intermediate Lesson handle: A refactor that changes a resource address, resolved with so the next plan is a clean no op.

Intuition.

Imagine you manage a boutique hotel. You have 120 rooms, and over the past year you have checked in several hundred guests. Every guest registered at the front desk, which wrote their name in a room ledger: column one is the guest's name, column two is the room number they were assigned. That ledger is not decorative, it is the only authoritative record connecting a named guest to a physical room. The rooms exist whether or not the ledger exists. The guests are inside those rooms whether or not the ledger says so. But without the ledger, every staff member is flying blind. Housekeeping doesn't know who needs extra towels. The kitchen doesn't know which room to send breakfast. And if a new front desk clerk doesn't know a room is occupied, they may hand its key to a second guest, double booking a room that was already taken.

Terraform's state file is exactly that ledger. Your configuration files are the rules the hotel uses to assign rooms, "executives get rooms on floors 5, 8, standard guests get floors 1, 4." The actual AWS EC2 instances, GCP buckets, Azure databases, those are the physical rooms. The state file is the ledger that maps the address your configuration uses (aws instance.web server) to the real world ID that your cloud provider assigned. Without state, Terraform cannot tell that the instance already exists; it would try to provision a brand new one, creating a ghost double booking.

Now here's where the analogy gets uncomfortable. What happens when you pick up a pen and start crossing out names and scribbling new ones directly in the ledger? Maybe the original booking had "Smith, J." and you thought you'd tidy it up to read "Smith, Jonathan." You might introduce a smudge that makes the room number unreadable. You might accidentally write the corrected name on the wrong line, associating that guest with a different room. The ledger is a structured document and its structure is load bearing. The hotel's entire operational workflow trusts it implicitly. Hand editing it in pen, in JSON, in Terraform's case, is exactly how you double book, lose guests, or create phantom reservations for rooms that don't exist.

The lesson of Rung 5 is: understand what is in that ledger, understand why it is sensitive, and learn the safe tools that let you correct it without smudging anything.

What's actually happening.

What state stores: address becomes real ID + cached attributes.

Each entry in the state file is keyed by a resource address, the dotted path your configuration uses to refer to a resource, like aws s3 bucket.uploads or module.networking.aws vpc.main. Mapped to that address is:
The real resource ID, the identifier the provider got back from the cloud API after creating the resource. For an S3 bucket, this might be the bucket name. For an EC2 instance, it's the instance ID that starts with. This is the handle Terraform uses when it needs to read, update, or delete the resource through the provider's API.
Cached attributes, a snapshot of all the attributes Terraform read from the provider the last time it observed the resource. Things like the ARN, the availability zone, the public IP address. These cached values are what Terraform uses when you reference aws instance.web server.public ip inside another resource. They are also what Terraform diffs against your configuration when computing the plan.

A single ledger entry, simplified, looks like this:

The reason state exists at all is efficiency and safety. If Terraform had no state, every single would have to call the provider API for every resource in your configuration just to find out whether it already exists and what its current values are. For a large deployment with hundreds of resources, that would be slow, expensive in API call quotas, and error prone. State lets Terraform know, before it asks the cloud, that aws s3 bucket.uploads exists and its last known ARN was. The plan refresh step still calls the API to check for drift, but it is targeted and incremental rather than a full rediscovery of the world.

The deeper point: applies are not full rebuilds. Terraform does not look at your config, look at the cloud, and figure out what to do by comparing them directly. It uses state as the middle layer. Config becomes state becomes cloud is the data flow for both reading and writing. State is the standing instruction: "I believe the world looks like this. Check if reality still matches, then figure out what, if anything, I need to do."

State as authoritative: unmanaged and vanished resources.

Here is a corollary that bites beginners often. If a resource exists in your cloud account but has no entry in the state file, Terraform is completely unaware of it. It is unmanaged, invisible, untouchable, un plannable. This is the situation you are in when a cloud engineer clicks something into existence in the console (what the industry calls "click ops"). Terraform will never try to destroy it, but it also won't ever configure it or report on it. The two worlds sit side by side, ignorant of each other.

Now consider the reverse: an entry in the state file whose real resource has been deleted, someone went into the console and deleted the S3 bucket that aws s3 bucket.uploads was tracking. The state file still has an entry for it. The next will refresh state, discover the bucket is gone, and show a create in the plan: Terraform believes the bucket should exist (because your config says so), it checks the cloud and finds it doesn't, and it schedules a recreate. This is usually what you want, Terraform is self healing. But it can be surprising if you deleted that resource intentionally and expected Terraform to just shrug and move on. The right remedy is to remove the state entry first, which tells Terraform "forget you ever knew about this resource."

Divergence, the gap between what state believes and what reality is, is the central operational hazard at this rung. Rung 9 covers drift in depth, but it starts here.

A resource's status relative to Terraform's ledger, not a property of the resource itself, but of whether state agrees with reality.

Why state is sensitive.

Here is something many Terraform users don't internalize until something goes wrong: the state file is a secrets document. When you provision a managed database and Terraform stores the master password in the resource's attributes, that password is sitting in plaintext inside terraform.tfstate. When you create a TLS certificate resource and the private key ends up in the attributes, it's in the state file. When you create an IAM access key for a service account, the secret access key is in state.

This is not a bug or an oversight; it is a consequence of how cached attributes work. Terraform needs to store what the provider returned so it can compute diffs on future plans. Some of those returned values are secrets. The state file therefore needs to be treated with the same care you would give a file full of production credentials, except that it is often larger, contains more secrets, and is much easier to accidentally commit to a public repository.

The practical rules that follow from this:
Do not store state files in a plain Git repository. A committed terraform.tfstate in a public repo is a credential leak waiting to happen. Even a private repo may have broader read access than you intend.
Encrypt state at rest. Remote backends (covered in Rung 6) typically support encryption.
Restrict access to state to the people and systems that actually need to run Terraform. Not every developer on the team needs to be able to read production state.

Why hand editing the JSON is dangerous.

The state file is a JSON document. It is tempting, when something has gone wrong and you cannot figure out the right command to fix it, to just open the file and change the thing you want changed. This is dangerous for several reasons.

First, the file has internal checksums and schema fields. Getting any of them wrong produces a file that Terraform refuses to parse, leaving you worse off than before.

Second, state schema evolves across Terraform versions. A change that looks sensible to a human may be semantically wrong in the schema version your state file uses.

Third, concurrent edits, two engineers both editing the file manually at the same time, produce corruption with no conflict detection mechanism. Git merge conflicts in JSON are notoriously painful to resolve correctly.

The only time manual JSON editing of state is even worth considering is as an absolute last resort when every official tool has been tried and failed, you understand exactly what you're changing and why, you have a verified backup, and you are prepared to deal with the consequences. In practice, the official state subcommands cover every safe operation you need.

The safe tools.

Terraform ships four state subcommands that handle the most common state surgery tasks. Think of them as the hotel manager's official procedures for correcting the room ledger, as opposed to picking up a pen yourself.

enumerates all the resource addresses currently tracked in state. It is your first step whenever you need to understand what Terraform currently knows about. The output is a flat list of addresses, one per line, like:

This is your ledger index. Before any state surgery, run this to see what you're working with.

prints all the cached attributes Terraform knows about for a specific resource address. This is the full detail view for one ledger entry, the room number, the guest's preferences, their check in date, their room key. It's how you inspect what Terraform believes about a resource without going to the cloud API yourself. Useful for debugging ("what IP does Terraform think this instance has?") and for confirming that a landed correctly.

is the most important command at this rung. It renames a state entry, changes the address under which a resource is tracked, without touching the real resource at all. The cloud resource sits untouched; only the ledger entry is updated. This is the essential tool when your code refactoring changes a resource address. The most common scenarios:
You rename a resource block in HCL.
You extract a resource into a module, which changes its address from aws s3 bucket.uploads to module.storage.aws s3 bucket.uploads.
You move a resource from one module to another.

Without, every one of these code changes looks to Terraform like a destroy and recreate: the old address goes away (destroy) and the new address appears (create). With, you realign the ledger entry to match the new address before Terraform even runs, so the next plan sees no diff at all.

removes a resource's entry from state entirely, without touching the real resource. Terraform forgets it ever managed that resource. The resource continues to exist in the cloud; it just becomes unmanaged. This is the setup step for reimporting a resource under a different address ( or an import block), or for intentionally releasing a resource from Terraform's management without destroying it. A common misunderstanding: does not delete the real resource. It only tells Terraform to stop tracking it. If you run and then, Terraform may actually try to recreate the resource (because your config still declares it but state no longer has it). If you want to stop managing a resource without destroying it, you need to both and remove it from your configuration.

What happens when state is lost or diverges.

Losing your state file is roughly equivalent to losing the hotel's room ledger the night before full occupancy. The rooms are full, the guests are real, but the hotel has no idea who is in which room, what they were promised, or who is supposed to check out when. Terraform, faced with an empty or missing state file, would look at your configuration, see a hundred resources declared, check the cloud and possibly see a hundred matching resources, but without state entries to confirm they're already managed, it would attempt to create a hundred new ones. Some would fail because the names are already taken; others might succeed, creating duplicate infrastructure. The outcome is chaos.

This is why remote backends with versioned state storage (the subject of Rung 6) are non negotiable for any team or production environment. State needs to be backed up, versioned, and recoverable.

Divergence, state that disagrees with reality, is the subtler failure. It creeps in over time: a resource manually modified in the console, a resource deleted outside Terraform, an attribute changed by an automated process Terraform doesn't know about. Each divergence makes the next plan less trustworthy, because the plan is based on cached attributes that no longer reflect reality. The refresh step at the start of is designed to catch divergence by re reading current values from the provider, but it only catches changes to resources already in state. Entirely unmanaged resources are invisible.

The workflow (copy this).

This is the complete procedure for safely renaming a resource, changing its address in code, without causing Terraform to destroy and recreate it.

Scenario: You have an S3 bucket declared as and you want to rename it to for clarity. Without state intervention, this rename would cause Terraform to plan a destroy of the old bucket and a create of a new one, a data loss event.

Step 1: Establish the current state baseline.

Find the address you are about to change. Confirm it exists in state. In this example, you expect to see aws s3 bucket.data in the list. If it's not there, stop and investigate before proceeding.

Step 2: Make the code change.

In your file, rename the resource block:

Also update any references in the same file, outputs, other resources referencing aws s3 bucket.data.id must now reference aws s3 bucket.raw data.id.

Step 3: Run plan to see the danger.

Terraform will show something like:

This is the danger signal. If you applied this plan, the bucket and everything in it would be destroyed. Do not apply. Ctrl C out.

Step 4: Perform the state rename.

Terraform will confirm:

This updates the state file. The real S3 bucket has not been touched in any way. Its bucket name, contents, permissions, and ARN are all unchanged. Only the ledger entry has been corrected.

Step 5: Confirm a clean no op.

You should see:

This is your confirmation. The plan sees the renamed resource in config, finds the matching entry in state (now at the new address), checks the cloud and confirms it matches, and concludes there is nothing to do.

Step 6: Explain what you averted.

Before moving on, document in your PR or commit message what happened: "Renamed aws s3 bucket.data becomes aws s3 bucket.raw data in code; ran to realign state before applying to avoid destroy/recreate." This record matters for anyone reviewing your change or debugging future state divergence. The fact that a state operation happened should be visible in your change history.

Produce the artifact.

The artifact for this lesson is two things: a decision table mapping each state subcommand to its purpose, and the refactor recipe you can paste into any runbook.

State subcommand decision table.

The refactor recipe.

Variations on:

Moving a resource into a module (config changed from aws s3 bucket.uploads to module.storage.aws s3 bucket.uploads):

Moving a resource out of a module (reverse):

Moving a resource between two modules:

The pattern is always the same: the addresses before and after the move must precisely match what the code will have once the refactor is applied.

Pitfalls.

Pitfall 1: Committing terraform.tfstate to a public repository

The tell: your does not list and, and you push a commit that includes the state file. Any collaborator, or anyone with repo access, now has a complete snapshot of your infrastructure's real IDs and all the cached attribute values, including plaintext secrets.

Fix: Add and to immediately. If you have already committed it, treat the secrets it contains as compromised and rotate them. Move to a remote backend (Rung 6) so state never lives on local disk where it can accidentally enter version control.

Pitfall 2: Hand editing the state JSON

The tell: you open terraform.tfstate in a text editor, change a value, save it, and run, which either errors with a schema validation failure or, worse, silently uses the corrupted value and produces a plan you cannot trust.

Fix: Never hand edit state. Every legitimate state operation has an official subcommand. If you're tempted to edit state manually, stop and ask "which subcommand does this safely?" If no subcommand exists for what you need, the right move is to research the correct approach (often involving plus ) rather than free handing JSON.

Pitfall 3: Renaming a resource in code without running

The tell: you rename a resource block in your file, run, and see a destroy + create pair for an important resource, a production database, a DNS zone, a security group. You didn't realize that to Terraform, a rename is indistinguishable from "delete this resource and create a different one."

Fix: Any time you change a resource's address in code, renaming the label, moving it into or out of a module, changing the module path, run first to detect the destroy/create signal, then to realign state before applying. Make this a habit. The two command sequence (plan to detect, mv to fix) should become as automatic as running tests before committing.

Pitfall 4: Thinking deletes the real resource

The tell: you want to delete an S3 bucket that Terraform manages. You run thinking you've deleted it. You move on. The bucket continues to exist in your cloud account, silently accumulating storage costs or causing a naming conflict when you try to recreate it later.

Fix: only removes the state entry, the ledger line. The real resource is untouched. To actually delete a resource that Terraform manages, remove it from your configuration and run, which will plan a destroy. Use only when you want to release a resource from Terraform's management without destroying it, for example, before handing it off to a different team, a different Terraform root, or a different tool entirely.

Pitfall 5: Ignoring that secrets live in state

The tell: you share your state file with a contractor by attaching it to a Slack message, email, or Jira ticket, treating it like any other config file. Or you let a developer download state to their laptop during debugging and leave it there.

Fix: Treat state as a secrets document with restricted distribution. Use a remote backend with access controls so only the CI/CD system and authorized operators can read it. When someone needs to debug, give them the output of for the specific resource they need, not the raw state file. Rotate any credentials that have appeared in state if you are ever uncertain about who has seen it.

Pitfall 6: Losing the only copy of state

The tell: state lives in a single terraform.tfstate file on one engineer's laptop. That engineer's laptop dies, or they accidentally run thinking it was a cached artifact. Now no one knows what Terraform manages, what IDs the real resources have, or how to safely make changes.

Fix: The moment a Terraform workspace manages anything real, move state to a remote backend with versioning enabled. If you are in the early stages of a project and using local state, make a habit of committing the state file, wait, no, see Pitfall 1. The real fix is: use a remote backend. There is no durable safe solution for local state management on a team. Rung 6 exists for exactly this reason.

Terms used.
State file, the JSON document (terraform.tfstate locally, or a remote equivalent) that records every resource Terraform manages, mapping each resource address to the real world ID and cached attributes.
Resource address, the dotted path that uniquely identifies a resource within a Terraform configuration, such as aws s3 bucket.uploads or module.networking.aws vpc.main. This is the key in the state ledger.
Real resource ID, the identifier the cloud provider assigned to a resource at creation time (e.g., an EC2 instance ID, an S3 bucket name, a GCP project ID). Terraform uses this to call provider APIs for read/update/delete operations.
Cached attributes, the full set of attribute values Terraform stored when it last observed a resource through the provider API. Used for computing diffs on future plans and for resolving references from other resources.
Authoritative state, the principle that state is the single source of truth Terraform uses to understand what it manages. Resources not in state are invisible; state entries whose resources have vanished trigger recreates.
Divergence, the condition where state's cached view of a resource no longer matches the resource's actual configuration in the cloud, typically caused by out of band (manual) changes., lists all resource addresses currently tracked in the state file. Read only; safe to run at any time., prints the cached attributes for a single resource address. Read only; safe to run at any time., renames a state entry from one address to another without touching the real resource. The essential tool for resolving destroy/recreate plans caused by code refactors that change a resource's address., removes a state entry without touching or destroying the real resource. Releases the resource from Terraform's management. Used before reimporting under a new address, or when intentionally handing a resource off to unmanaged status.
Refactor, a code change that alters the structure or naming of a Terraform configuration without intending to change the underlying infrastructure. Address changing refactors require to avoid unintended destroy/recreate.
Unmanaged resource, a cloud resource that exists but has no entry in Terraform's state file; invisible to Terraform plans and applies.

Going deeper.

Read:
The Terraform documentation on state internals explains the full schema of the state file, what each field means, and how the version number is used for schema migration. Understanding the schema makes output much more readable.
The command documentation covers every flag for each subcommand, including (to specify an alternate state file path) and (to control where backup files land).
Search for write ups on "terraform state surgery", there is a large body of practitioner experience documenting the common operations in detail, including moving resources between modules and resolving count to for each migrations.

Practice:
Create a simple two resource configuration (any provider you have access to, even null resource or terraform data resources work if you have no cloud credentials). Name one resource. Apply. Rename it to in code. Run plan to see the destroy/create. Run. Run plan again to confirm the no op. Do this until the muscle memory is there.
Practice: after applying, run on one resource. Notice that no longer shows it. Run plan, observe that Terraform now wants to recreate it. Run in reverse (by re importing) or restore from the backup file Terraform created automatically before the rm.
Inspect your state file with on a real resource you've created. Find where a secret attribute appears, connection strings, keys, passwords. Let this make the sensitivity concrete.

Bridge to Rung 6:

Everything in this lesson assumed state lives on your local disk. That assumption fails the moment a second person joins your team, or the moment you need your CI/CD pipeline to also run Terraform. Two people applying against local state files will immediately diverge, their ledgers go out of sync and both believe they hold the authoritative copy. Rung 6 solves this by moving state to a shared remote backend: a central location (S3 + DynamoDB, Terraform Cloud, Google Cloud Storage, and others) that all operators and pipelines read from and write to. Remote backends also introduce state locking, a mechanism that prevents two applies from running simultaneously and corrupting state. Once you understand state as a ledger (Rung 5), remote backends are simply the answer to "where does the ledger live when more than one person needs to use it?"


Part 10. Remote State And Locking.

L06, Remote State and Locking.
The shared spreadsheet trap: local state is a file that only one person ever sees, move it to a remote backend and protect it with locking before the second engineer on your team silently corrupts it.

Tier: Intermediate Lesson handle: A configuration migrated to a remote backend with locking, a demonstrated blocked concurrent operation, and a written safe force unlock procedure.

Intuition.

Picture a small team managing a shared budget spreadsheet. In the early days, one person owns the file on their laptop, makes changes, and emails the updated copy around. That works, barely, as long as only one person ever touches it. But the moment a second person opens the emailed copy and starts editing while the first person is still making changes, you have a split. Both people think they have the real version. One of them will save over the other's work without knowing it. And if that laptop dies, the spreadsheet is gone entirely.

Local Terraform state is that spreadsheet. The terraform.tfstate file sitting in your project directory on your laptop is the authoritative record of what Terraform believes exists in the real world. As long as you are the only person running Terraform, it works. The moment a teammate runs from their machine, or you run it from a CI pipeline while also running it locally, both operations read the same starting state, make changes, and write back a result. One of those writes wins. The other silently overwrites it. The state is now wrong. Resources that one apply created may be invisible to the other. Future plans will be incoherent.

A remote backend is the Google Docs version of that spreadsheet. The file lives in one well known, shared location, typically a cloud object storage bucket or a managed Terraform service, and everyone talks to the same copy. The moment you switch from local to remote, the file is no longer on anyone's laptop. It is not tied to one person's machine. It does not disappear if a developer leaves or a hard drive fails. Any pipeline, any teammate, any machine runs or and reads from and writes to the exact same state.

But sharing a file in one place does not by itself prevent two people from editing it simultaneously. That is what locking is for. When you start a state mutating operation, a plan that does a refresh, an apply, a destroy, Terraform attempts to acquire a lock on the state file before it reads it. The lock is a small record, usually stored alongside the state, that says "operation X is in progress, started at time T, initiated by this process." If a second operation comes along while the first is running and tries to acquire the lock, it finds it already held and either waits or fails immediately with a clear error. It does not read potentially stale state. It does not overwrite an in progress write. It steps aside until the first operation is done and the lock is released.

Think of the lock as the "someone is editing" banner you see in a shared Google Doc. When you open a doc someone else is working in, you see their cursor and a notice that they are present. You do not get to make changes that will silently conflict with theirs. You wait, or you work in a section they are not touching. Terraform's lock is less graceful, it is binary, all or nothing for the entire state, but the principle is identical. It enforces a single writer contract so that the state remains coherent.

Understanding remote backends and locking is the difference between Terraform that works for one person on one machine and Terraform that is safe to run on a real team with a real CI/CD pipeline.

What's actually happening.

Why local state fails a team.

Local state fails in three specific ways that compound each other.

No sharing. The terraform.tfstate file is on one filesystem. A second teammate cannot see it. They either run without any state (Terraform thinks nothing exists and tries to create everything again) or they use a stale copy they manually downloaded at some point. Either situation produces chaos. Running against no state causes Terraform to try creating resources that already exist, which fails with provider errors or, worse, creates duplicates. Running against stale state causes Terraform to have a wrong picture of reality and to plan changes that are incorrect or destructive.

No locking. Even if you commit state to a shared Git repository, a pattern some teams try, Git does not provide real time locking. Two people can pull the same commit, both run, and both push back their resulting state. One push wins. The other is now diverged. Git does not merge state files in a meaningful way. The "winner" state is missing whatever the other apply did. The infrastructure is in a state that neither person intended. The state file is now wrong in ways that may not be immediately obvious.

Single point of loss. A state file on a local machine or in a Git repository without backups can be lost. If the file is deleted, corrupted, or the machine it lives on becomes inaccessible, you lose the mapping from Terraform resource addresses to real world IDs. You can still see the real infrastructure, the actual cloud resources exist and keep running, but Terraform no longer knows they are there. Recovering from a lost state file means either reconstructing it manually using for every resource (extremely tedious and error prone) or abandoning the state entirely and starting over, which is rarely acceptable for production infrastructure.

Remote backends.

A remote backend relocates state storage from the local filesystem to a shared, durable, controlled location. The two most common patterns are cloud object storage (an S3 bucket, a GCS bucket, an Azure Blob Storage container) paired with a locking mechanism, and managed Terraform services that handle both storage and locking natively.

The backend is configured inside a special backend block within the block at the root of your configuration. The backend block specifies where state lives and how locking works. Once configured, every Terraform operation that reads or writes state goes through the backend rather than the local filesystem.

A key thing to internalize: the backend affects where state is stored and how locking is handled, but it does not change how you write infrastructure code. Your resource blocks, variable declarations, provider configurations, and module calls are identical whether your state is local or remote. The backend is plumbing. It is invisible during normal operation. You configure it once and then forget about it, which is exactly the right outcome.

Different backends have different capabilities. Some provide locking natively (a managed service that stores state and handles lock records in the same system). Others require you to configure a separate locking mechanism alongside the storage. For example, an S3 based backend for AWS uses S3 for state storage and a DynamoDB table for lock records, the two are configured together in the backend block. A GCS based backend for Google Cloud has built in object locking that handles both concerns. The Terraform documentation for each backend describes exactly what is needed. The important thing is to verify that locking is actually enabled, not just storage.

State locking.

When Terraform begins a state mutating operation, it attempts to write a lock record to the backend. The lock record contains: a unique lock ID, the operation type (plan, apply, etc.), the time the lock was acquired, and identifying information about the process that acquired it (often the user or CI job identity). Terraform reads this record atomically, it checks whether a lock already exists before trying to set one. If no lock exists, it sets the lock and proceeds. If a lock already exists, Terraform prints a message explaining who holds the lock and when it was taken, and it either waits (polling the backend at intervals) or fails immediately, depending on the operation and flags.

The lock is held for the duration of the operation. When the operation completes normally, whether it succeeds or encounters an error, Terraform releases the lock as part of cleanup. This means that a failed apply does not leave the lock permanently set. Normal completion, normal error, normal cancellation via Ctrl C: all of these release the lock cleanly.

What does not release the lock cleanly: a hard crash, a process kill, a network partition that severs the connection mid operation, a CI runner that is forcibly terminated while an apply is running. In those cases, the lock record remains in the backend even though no operation is actually running. This is a stuck lock.

A second operation is blocked at the lock, not left free to race the first.

Stuck locks and force unlock.

A stuck lock looks exactly like a live lock from the outside. Terraform cannot tell the difference. It sees a lock record and blocks. If you try to run or and the state is locked, you will see an error message that includes the lock ID, the lock holder identity, and the timestamp when the lock was taken.

The way to resolve a stuck lock is. This command deletes the lock record from the backend, allowing subsequent operations to proceed normally. The lock ID you pass is the one shown in the error message.

The hard rule about force unlock: never run it without first confirming that no real operation is still running.

This rule deserves emphasis because it is easy to violate under pressure. You see a stuck lock. Your CI pipeline is blocked. Teammates are waiting. You want to unblock things quickly. The temptation is to immediately run force unlock. But if the operation that took the lock is still actually running, just slow, or on a different machine, or in a pipeline you forgot about, force unlocking it will allow a second concurrent operation to start. Now two operations are running simultaneously against the same state. This is the exact corruption scenario that locking is designed to prevent. You have manually bypassed the protection and created the problem you were trying to avoid.

The safe procedure is:
Read the lock record carefully. Note the identity and timestamp of the lock holder.
Check whether that identity (a specific CI job, a specific user's machine, a specific pipeline run) is still actively running. Look at CI logs, running processes, pipeline dashboards. Contact the person if necessary.
Only if you have confirmed that the locking process is dead, not just slow, but actually dead, should you run force unlock.
After forcing, run to verify the state is coherent before attempting any apply.

This procedure should be written down and shared with your team. It should not live in someone's head.

State still holds plaintext secrets.

Rung 5 covered why state is sensitive. Remote backends do not make state less sensitive, they change where the sensitive data lives, not whether it is there. A state file in an S3 bucket contains the same plaintext attribute values as a state file on a local disk. Any resource whose provider returns sensitive data, database passwords, API keys, private keys, connection strings, will have those values stored in state.

Moving to a remote backend makes two things mandatory that were merely advisable with local state: encryption at rest and access control.

Encryption at rest means the storage layer encrypts the file content before writing it to disk, and decrypts it on read. Most cloud object storage services offer this as a configurable option, some enable it by default, some require you to opt in, and some allow you to bring your own key for stronger guarantees. You need to verify that your chosen backend is encrypting state at rest and understand what key material is used. "The bucket is encrypted" is not a complete answer; "the bucket uses server side encryption with a customer managed key stored in your key management service, with audit logging enabled for key usage" is closer.

Access control means that only entities that legitimately need to read or modify state can do so. In practice, this means: the CI/CD system that runs Terraform, the small set of operators who perform manual operations, and nothing else. Not every developer. Not a broad service account used for other purposes. Not a bucket with public access accidentally left enabled. The principle of least privilege applies with particular force here because the state file is essentially a map of your infrastructure and a cache of secrets. Access to state is access to sensitive infrastructure data.

Broad access to the state bucket is a common mistake. Teams create a shared service account, grant it wide permissions for ease of use, and then realize months later that many services have unnecessary read access to production state. Tighten access from the start; it is much harder to narrow permissions retroactively without disrupting running systems.

Backend migration.

When you add or change a backend block and then run, Terraform detects that the backend configuration has changed. It will prompt you to confirm whether you want to migrate the existing state to the new backend. If you confirm, Terraform reads the current state (from local disk or from the old backend), writes it to the new backend, and then uses the new backend for all subsequent operations. The local state file, if one existed, is left in place but is no longer the authoritative copy, Terraform will use the remote backend going forward.

This migration step is important to understand for a few reasons. First, it means you should not change your backend configuration casually. Changing the bucket name, the region, the key prefix, or the locking table name and then running will trigger a migration. If the migration fails partway through (network issue, permissions problem), you can end up in an inconsistent state where neither backend has the complete and current state. Back up your state before migrating.

Second, the init step is the only time the migration happens. Simply editing the backend block does nothing until you run. Until then, Terraform continues using the old backend. Teams sometimes get confused when they change backend configuration and immediately try to run a plan, if they did not run init, nothing has changed.

Third, migrating from remote to local is also possible. You remove the backend block (or replace it with a local backend configuration) and run. Terraform will ask if you want to copy state back to local storage. This is occasionally useful for isolated debugging or for archiving a decommissioned configuration, but it should not be a routine operation on active infrastructure.

The workflow (copy this).

These steps take a configuration that is using local state and move it to a remote backend with locking. The specific backend shown uses an S3 bucket with a DynamoDB lock table, substitute your own backend's configuration as needed. The shape of the workflow is the same regardless of backend.

Before you begin: Commit or back up your current terraform.tfstate file. If the migration fails, you want a clean copy to recover from.

Step 1, Provision the backend infrastructure.

The bucket and lock table (or equivalent for your backend) must exist before Terraform can use them. This is a genuine bootstrapping tension: the infrastructure that stores your state cannot be managed by the state it stores. The common solutions are to create the bucket by hand (via the cloud console or CLI), to use a separate minimal Terraform configuration dedicated to backend infrastructure, or to use a managed Terraform service that handles this for you. Whichever approach you use, ensure:
The storage bucket exists, is not publicly accessible, and has versioning enabled (versioning lets you recover a previous state if something goes wrong).
Server side encryption is enabled on the bucket.
The lock table (if required by your backend) exists with the correct schema.
The identity that will run Terraform has the minimum necessary permissions to read, write, and delete objects in the bucket and to read, write, and delete items in the lock table. No broader than necessary.

Step 2, Add the backend block to your configuration.

In the root block, add the backend configuration. For example, an S3 backend looks like this in structure:

The key is the path within the bucket where the state file will be stored. Use a path that is unique and descriptive for this configuration, if you are managing multiple configurations against the same bucket, clear key paths prevent collisions.

Step 3, Run terraform init to migrate.

Terraform detects the new backend configuration and asks: "Do you want to copy existing state to the new backend?" Answer yes. Watch for any errors. If init completes successfully, your state now lives in the remote backend. Verify by checking the bucket directly, the state file should be present at the key path you specified.

Step 4, Confirm state is now remote.

Run to verify Terraform can read state from the remote backend. The output should list all the resources from your previous local state. If the list is empty when it should not be, the migration may not have completed correctly, stop and investigate before proceeding.

Run to confirm Terraform can read state, talk to the provider, and reconcile without proposing any unexpected changes. A clean plan (no changes) confirms the remote state matches what the provider sees.

Step 5, Demonstrate locking.

To observe locking in action: in one terminal, start a (ideally against a non production configuration, or with a change you want to make anyway). While it is running, open a second terminal and attempt. The second operation will encounter the lock and print a message showing the lock ID, the holder identity, and the timestamp. It will either wait or exit with a lock error depending on your backend and Terraform version behavior. This is working correctly.

Step 6, Document the diagnose and force unlock procedure.

Write the runbook described in the artifact section and store it somewhere your team can find it (alongside the Terraform configuration, in your team wiki, or in a README in the configuration directory). Do not assume that team members will know what to do when they encounter a stuck lock under pressure.

Produce the artifact.

Two deliverables: a backend configuration template and a stuck lock runbook.

Backend configuration template.

Notes on the template:
Backend configuration blocks do not support interpolation or variable references. You cannot write. The values must be literals. If you need to vary the backend per environment (dev vs. prod), use Terraform's partial configuration feature: leave some fields out of the backend block and supply them via a flag or a separate file at init time.
The key path is your namespace within the bucket. If multiple teams or multiple components share one bucket, make sure keys are unique and descriptive. A pattern like prevents collisions.
Enabling instructs the S3 backend to request server side encryption when writing state. This is belt and suspenders on top of any bucket level encryption policy you have set.

Stuck lock runbook.

Pitfalls.

Pitfall 1: Leaving production state local
The tell: the team has remote state set up for dev and staging but the production configuration still uses local state, stored in a directory on one person's machine or committed to the repository.
Fix: treat remote state as a prerequisite for any configuration that manages shared infrastructure. There is no tier of infrastructure for which "only one person can ever touch this, from one specific machine" is an acceptable operational model. Remote state is not advanced, it is the baseline for team use.

Pitfall 2: Using a backend without locking
The tell: state is stored remotely (in an S3 bucket, say) but no DynamoDB table is configured, or the backend chosen does not support locking at all, and the team assumes that "remote" implies "safe for concurrent use."
Fix: verify that locking is configured and active. Check your backend's documentation for its locking mechanism and confirm that mechanism is set up. A remote backend without locking still prevents the single point of loss problem but does not prevent concurrent corruption.

Pitfall 3: Force unlocking a still running operation
The tell: a CI run is taking longer than expected, someone gets impatient seeing the lock error, and they run force unlock to unblock their local plan, without checking whether the CI job is still in progress.
Fix: follow the runbook. Always confirm the locking process is dead before forcing. "It's been running for a while" is not confirmation. Check the actual pipeline status.

Pitfall 4: Storing unencrypted state
The tell: the backend is configured with an S3 bucket but is omitted, and the bucket has no default encryption policy. State files containing database passwords and API keys sit in plaintext in object storage.
Fix: enable encryption at the bucket level as a policy (so it applies to everything, not just Terraform state) and also set in the backend block as belt and suspenders. Audit what is in your state to understand what the exposure looks like.

Pitfall 5: Granting broad access to the state bucket
The tell: the state bucket's IAM policy grants read access to a broad group ("all developers," a wildcard role, a shared service account used by many services) because it was easier to set up that way.
Fix: scope access to the identities that actually run Terraform, the CI/CD service account and a small list of operators. Treat state access like production database access. Audit the access policy when you first configure the backend and whenever the team or the CI system changes.

Pitfall 6: Forgetting to run init after changing the backend
The tell: a developer updates the backend block, changes the bucket name, the key path, or the lock table name, and then immediately runs, expecting to use the new backend. The plan runs against the old backend as if nothing changed.
Fix: must be run whenever the backend configuration changes. Make this a habit: backend change becomes init becomes confirm migration becomes proceed. Add a note in your team's Terraform workflow documentation that init is required after backend changes, not just after provider changes.

Terms used.
Remote backend, A Terraform backend configuration that stores state in a shared, durable, external location (such as cloud object storage or a managed Terraform service) instead of on the local filesystem.
Backend migration, The process of moving existing state from one backend to another, triggered by running after changing the backend block. Terraform copies the state to the new location during init.
State locking, A mechanism by which Terraform acquires an exclusive lock on the state file before performing a state mutating operation, preventing concurrent operations from reading stale state or writing conflicting results.
Lock, A record written to the backend at the start of a state mutating operation, containing the lock ID, operation type, holder identity, and timestamp. Released automatically when the operation completes normally.
force unlock, A Terraform command  that deletes a lock record from the backend. Used to clear stuck locks after confirming the locking process is no longer running. Should never be run against an active operation.
Stuck lock, A lock record that remains in the backend after the operation that created it has died (crashed, was killed, lost network connectivity) without releasing it. The state is not actually in use, but the lock record makes Terraform behave as if it is.
Encryption at rest, A storage layer protection that encrypts file content before writing it to disk and decrypts it on read, ensuring that the raw bytes on the storage medium are not plaintext. Protects state file contents from unauthorized access at the storage layer.
Access control, The set of permissions policies that govern which identities (users, service accounts, CI systems) can read, write, or delete the state file in the remote backend. Should follow least privilege: only entities that legitimately run Terraform should have access.
Concurrent apply, Two or more operations running simultaneously against the same state. Without locking, concurrent applies corrupt state; with locking, the second operation is blocked until the first completes.

Going deeper.

Read:
The Terraform documentation section on backend configuration covers all supported backends with their specific block arguments and locking capabilities. Before configuring a backend, read its documentation page specifically, capabilities and requirements vary significantly between S3+DynamoDB, GCS, Azure Blob, and managed Terraform services.
Read your cloud provider's documentation on bucket versioning. Enabling versioning on your state bucket means you can recover a previous version of state if a migration goes wrong or a state corrupting apply is run. This is cheap insurance.
Read your cloud provider's documentation on IAM and access control for the storage service hosting your state. Understand exactly what permissions are needed and nothing more.

Practice:
Migrate a real (non production) local configuration to a remote backend. Observe the migration prompt, verify the state appears in the bucket, run a plan to confirm everything is coherent.
Simulate a stuck lock manually: start a long running apply (or lock the state manually if your backend provides a way), then attempt a concurrent operation from a second terminal and observe the blocking behavior. Then terminate the first operation and practice the force unlock procedure using the lock ID from the error message.
Migrate back from remote to local. Remove the backend block and run. Observe the reverse migration. Understand what happens and when you would and would not do this.
Experiment with bucket versioning: list the versions of your state file in the bucket before and after an apply to see that previous versions are preserved.

Bridge to Rung 7, Modules:
Rung 7 addresses the next scaling challenge after remote state: not one configuration that multiple people run, but multiple configurations that share the same infrastructure patterns. When you find yourself copy pasting the same resource blocks across three different configurations, the same VPC setup, the same IAM role structure, the same database cluster pattern, modules are the answer. A module is an input/output interface that encapsulates a set of resources. You call it with inputs, it produces outputs, and the implementation details are hidden inside. Modules compose with remote state: one module's output can feed another configuration via terraform remote state, letting you build layered infrastructure where each layer is independently planned and applied. The path from "we all share one remote state safely" (Rung 6) to "we have reusable building blocks our whole organization can call" (Rung 7) is a direct and natural progression.


Part 11. Modules Reusable Infrastructure.

L07, Modules: Reusable Infrastructure.
The appliance contract: A module is a well labeled appliance, you know its plugs (inputs) and outlets (outputs) without opening the case, and you can plug in multiple identical units without them interfering with each other.

Tier: Advanced Lesson handle: A small versioned module with a clean interface, instantiated multiple times with for each, where removing a middle instance affects only that instance.

Intuition.

Think about the appliances in your kitchen. You have a toaster, a coffee maker, a blender. You do not know, and do not need to know, what happens inside the coffee maker when you push the button. You know two things: what goes in (water, grounds, electricity) and what comes out (coffee). The interface is stable. You can swap out one brand of coffee maker for another without rewiring the kitchen. You can put two coffee makers on the counter and they operate independently. That is a module.

Now think about how you identify those coffee makers. Say you bought three and lined them up on a shelf. If you label them by position, slot 1, slot 2, slot 3, and you remove the one in slot 2, you have a gap. You either leave the gap or you shift everything: the old slot 3 becomes the new slot 2. Anyone who had a note saying "the good coffee maker is in slot 3" now has a stale note. That is what count does: it numbers your resources by position in a list, and removing a middle element renumbers everything after it.

Now imagine you label the same three coffee makers by name, "office", "guest room", "kitchen". You remove "guest room". "Office" and "kitchen" are undisturbed. They are still where they were, still labeled what they were. That is what for each does: it keys your resources by a stable identifier from a map, and removing one key touches only that one resource.

Hold those two images, the appliance interface and the named vs numbered lockers, through everything that follows. They will explain every decision this lesson asks you to make.

What's actually happening.

A module is a directory of configuration with declared inputs and outputs.

Every Terraform configuration you have ever written is already a module. When you run from a directory, Terraform calls that directory the root module. The root module is the entry point: it is where Terraform starts reading files, where you supply your top level variables, and where you see outputs printed at the end of an apply.

A child module is any module that the root module (or another child module) calls with a module block. Child modules live in their own directory, and they are invoked by pointing a source argument at that directory. Child modules are composable: a root module can call module A, which calls module B, building a tree of configuration with well defined interfaces at every junction.

The physical structure is always the same: a directory containing files. There is nothing magic about a module directory, it is just config. What makes it a module is that you are calling it from somewhere else, and that call passes in inputs and reads back outputs.

When Terraform processes a module block, it drops into that directory, expands all its files, binds the input variables, and treats the module's resources as a sub graph under the module's address namespace. A resource aws vpc.main inside the vpc module called as module.vpc gets the full address module.vpc.aws vpc.main. This namespace is how Terraform keeps multiple module instances from colliding with each other.

Interface design: small, intentional inputs and outputs that hide implementation.

A module's variables.tf is its function signature. A module's outputs.tf is its return value. Everything in the middle, how many internal resources there are, how they are named, what tags they carry internally, is an implementation detail that callers should not depend on.

Good module interfaces are narrow. A module that provisions a managed database should accept a handful of parameters: instance size, engine version, allocated storage, a subnet group ID, and maybe a name suffix. It should not accept thirty individual tag keys as separate variables, nor should it expose every internal resource attribute as an output. Narrow interfaces let you refactor the internals, switching from one resource type to another, adding a secondary replica, changing the backup window, without touching any caller.

This is the function signature analogy in full: a function with twenty parameters is a sign that the function is doing too much or that its caller is micromanaging its internals. The same is true for a module. When you find yourself threading twelve variables through a module just to reach a deeply nested resource, the module boundary is probably drawn in the wrong place.

Outputs are the other half of the contract. A module should expose the IDs, ARNs, names, or connection strings that callers need to wire modules together. If a network module creates a VPC and subnets, it should output the VPC ID and the subnet ID list. If a database module creates an RDS instance, it should output the endpoint and the security group ID. Callers read these with and can pass them as inputs to other modules, creating a dependency graph that Terraform resolves in the right order.

What a module should not expose: internal resource names, intermediate local values, or anything that would force callers to care about how the internals are arranged. The moment a caller starts reaching into a module's internals, you have a leaky abstraction, and every refactor of the module becomes a breaking change for callers.

Versioning from a registry or pinned Git ref.

A module's source argument tells Terraform where to find the module's files. There are several forms:
Local path, relative path on disk. Fine for modules that live in the same repository, but you cannot version them independently.
Terraform Registry, fetches a published module from the public or private registry. Always pair with a version argument.
Git ref, fetches directly from a Git repository, pinned to a tag, branch, or commit SHA.

The version argument (for registry sources) or the query parameter (for Git sources) is your version pin. Without it, Terraform will fetch whatever is at the default branch tip the next time someone runs. That means two engineers initializing the same configuration on different days may get different module code. It also means that a maintainer pushing a breaking change to the default branch will silently break your infrastructure the next time you run init.

Unpinned module sources are a reproducibility problem and a supply chain risk. Reproducibility: you cannot guarantee that produces the same diff tomorrow as it did today. Supply chain: a compromised or careless module author can push malicious or broken code that propagates to every consumer who runs init.

Pin everything that is not a local path. For registry modules, is a reasonable constraint, it allows patch and minor updates within the series but not a major version bump. For Git sources, prefer a tag  over a branch, because tags are immutable by convention while branches move.

When you update a module version, run to fetch the new code, then to see what changes. Treat a module version bump the same way you treat a dependency upgrade in application code: read the changelog, understand what changed, and review the plan output carefully before applying.

count (positional list) vs for each (keyed map).

Both count and for each are meta arguments, they modify the behavior of a resource or module block rather than describing the resource's configuration. They are the two ways to create multiple instances of something from a single block of code.

count takes an integer. Terraform creates N instances indexed from zero. Each instance is addressed as, and so on. The instances live in a list, and their indices are their only stable identity.

for each takes a map or a set of strings. Terraform creates one instance per key, addressed as. The instances live in a map keyed by whatever strings you provide, and those strings are their stable identity.

Inside a count block, you reference the current instance's index with count.index. Inside a for each block, you reference the current instance with each.key (the map key) and each.value (the map value). For a map of objects, each.value might be the object containing all the configuration for that instance.

For module blocks, the syntax is identical, you put count or for each inside the module block.

The renumbering trap.

Here is what makes count dangerous for any set that might change over time. Suppose you have a list and you use. Terraform creates, alice, bob, carol

Now you remove "bob" from the list, leaving. Terraform sees a list of length 2. It computes:
should still be alice, no change.
should now be carol, but index 1 was bob. Terraform plans to destroy the bob user and create a carol user at index 1., no longer exists. Terraform plans to destroy it.

So removing "bob" from the middle triggers a destroy of both bob and carol, and a create of carol at bob's old index. Carol's IAM user is destroyed and recreated, which means new ARN, new access keys, any policies bound to the old ARN are now dangling. In a production environment this is not just noise, it is potentially an outage or a security incident.

With for each, the same scenario plays out cleanly. You have a map:

Terraform creates:
You remove "bob" from the map. Terraform sees that and still exist and are unchanged. It only plans to destroy. Alice and Carol are completely undisturbed.

This is the entire argument for preferring for each over count whenever your set of instances might change. The only time count is clearly appropriate is when the number is either truly static (always exactly one, or always exactly zero, for conditional resources) or when the index is genuinely meaningless and the set will never shrink from the middle.

Passing variables in and reading module outputs out.

Calling a module looks like this in your root configuration:

Every argument in the module block corresponds to an declared in the module's variables.tf. If the module variable has no default and you do not provide the argument, Terraform will error at plan time. If it has a default, the argument is optional.

After an apply, you read the module's outputs from the root module like this:

And if you have multiple instances from for each, you can read a specific instance's output:

Or collect all of them into a map with a for expression:

The dependency graph flows automatically: because aws db subnet group.main references module.app vpc.private subnets, Terraform knows to apply the VPC module before the subnet group. You do not need depends on when you are wiring modules through outputs and inputs, the reference itself establishes the ordering.

The workflow (copy this).

Goal: Extract a reusable piece of infrastructure into a versioned child module, instantiate it multiple times with for each, then verify that removing one instance from the middle touches only that instance.

Step 1, Identify what to extract.
Look at your root configuration for a cluster of resources that belong together conceptually and that you might need more than one copy of. Good candidates: an S3 bucket with standard tagging and lifecycle rules, a small network segment, a service account with standard permissions. Bad candidates: a one off resource with no repeated pattern, something so project specific it will never generalize.

Step 2, Create the module directory and write its interface.
Make a new directory under (or a separate repository for shared modules). Start with variables.tf and outputs.tf before writing main.tf. Declaring the interface first forces you to think about what the caller needs to provide and what they need to get back, before you get lost in implementation details.

Step 3, Write the module internals.
Fill in main.tf with the resources. Use to reference the input variables. Keep implementation details private, internal resource names, computed locals, helper data sources. Only expose what callers genuinely need.

Step 4, Call the module from the root, pinned to a version.
In your root main.tf, write a module block. If the module is local, use a local path as the source. If it is in a registry or Git, use the full source address and specify a version pin.

Run to download or resolve the module source. Run to verify the expected resources appear under.

Step 5, Instantiate with for each over a map.
Replace the single module call with a for each over a map variable. Define the map in variables.tf or inline as a local.

Run. You should see three instances being created:
Apply.

Step 6, Remove a middle key and plan.
Remove from the map. Run. Verify the plan shows exactly one destroy  and zero changes to or.

This is the outcome you want: removing a key from a for each map touches only that instance.

Step 7 (contrast exercise), Repeat with count to feel the difference.
Temporarily rewrite the same module call using count and a list. Remove a middle item from the list. Run. Observe the destroy/recreate churn on everything after the removed index. Then revert to for each. The plan diff will make the argument visceral in a way that prose cannot.

Produce the artifact.

A module skeleton with a clean interface, plus a decision note on for each vs. count.

Root main.tf, instantiate with for each

for each vs. count decision note

Pitfalls.

Pitfall 1: Unpinned module sources
The tell: your module block has with no parameter, or a registry source with no version argument. Tomorrow fetches whatever is at the tip of the default branch.
Fix: always pin. For registry modules, use a version constraint like. For Git sources, use an immutable tag. Treat unpinned module sources as a failing linter rule in code review.

Pitfall 2: Leaky module interfaces
The tell: callers pass raw resource names like, bypassing the module's declared outputs and reaching into its internals.
Fix: every piece of data a caller needs must be declared as a named output in the module's outputs.tf. If a caller is reaching past the interface, add the missing output. Leaky dependencies mean any internal refactor breaks callers.

Pitfall 3: Using count for a set that changes
The tell: your module or resource uses and var.names is a list of environment names, service names, or user identifiers, things that humans add to and remove from over time.
Fix: convert to or. Run after the conversion: you should see the instances renamed from positional indices to string keys (Terraform plans these as destroy and recreate of the addressed resources, so do this conversion with care in production, use to relocate existing state rather than destroying real resources).

Pitfall 4: for each over an unstable or derived key
The tell: your for each key is a value computed at apply time, an ID that only exists after a resource is created, or the output of a random id resource. Terraform requires that for each keys be known before the apply phase begins, because it uses them to build the resource graph.
Fix: for each keys must be known at plan time. Use static strings (names, environment slugs, region codes) or values drawn from input variables and local expressions that do not depend on resource creation. If you truly need a post apply value as a key, rethink your design, that is usually a sign the module boundary is in the wrong place.

Pitfall 5: Over modularizing trivial configuration
The tell: you have a module whose main.tf contains a single resource and whose only variable is the resource's name. The module adds more boilerplate than it saves.
Fix: modules pay off when they encode a non trivial pattern that would be tedious or error prone to repeat, standard tagging, security group rules with opinionated defaults, a multi resource cluster. A single resource module with one input is almost always just indirection with no benefit. Keep single resources in the root module or inline in whatever module they belong to conceptually.

Pitfall 6: Forgetting to expose a needed output
The tell: you write a module, call it from root, then try to pass one of its internal resource IDs to another resource, and Terraform complains that the attribute does not exist on the module. You end up adding output blocks reactively as you discover what you need.
Fix: design the outputs before the internals. Ask: what will callers need to wire this module into the rest of the system? VPC ID, subnet IDs, security group IDs, endpoint hostnames, IAM role ARNs. Define those outputs up front. It is far cheaper to declare an output you end up not needing than to discover a missing output mid apply when downstream resources fail.

Terms used.
Module: A directory of Terraform configuration files  treated as a reusable unit. Modules have declared inputs (variables) and outputs. Any configuration is a module; the one you invoke directly is the root module.
Root module: The top level Terraform configuration that you run against. It is the entry point of the dependency graph and the place where all variables are ultimately supplied and all top level outputs are printed.
Child module: A module called by another module via a module block. Child modules are sub graphs within the larger resource graph, namespaced under their module address (e.g., module.vpc).
Module source: The source argument in a module block. Tells Terraform where to find the module's files. Can be a local path, a Terraform Registry address, a Git URL, or several other schemes.
Module registry: A hosted catalog of versioned, published modules. The public Terraform Registry is at registry.terraform.io. Private registries can be hosted in Terraform Cloud/Enterprise. Registry modules are addressed as and support the version argument.
Git ref / version pin: A specific, immutable point in a Git repository's history, a tag, a commit SHA, or (less ideally) a branch name, used as the parameter when sourcing a module from Git. Pinning to a tag makes the source reproducible.
Inputs / outputs: The declared interface of a module. Inputs are variable blocks in the module's variables.tf, what the caller must or may provide. Outputs are output blocks in the module's outputs.tf, what the caller can read back after apply.
count: A meta argument that creates multiple instances of a resource or module block, indexed by position (0, 1, 2.). Instances are addressed as. Order sensitive: removing a middle element renumbers subsequent instances.
for each: A meta argument that creates multiple instances of a resource or module block, keyed by a map key or set element. Instances are addressed as. Order insensitive: removing a key only affects that key's instance.
Meta argument: An argument accepted by a resource or module block that modifies Terraform's behavior rather than the resource's configuration. count, for each, depends on, lifecycle, and provider are all meta arguments.
Index churn / renumbering: The destructive side effect of removing a middle element from a count based collection. Terraform re evaluates all indices and plans to destroy and recreate any resource whose index changes, even if the resource's configuration is otherwise identical.

Going deeper.

Read:
The official Terraform documentation on Module Composition explains the patterns for wiring modules together through outputs and inputs at scale.
The for each and count meta argument documentation covers the edge cases around toset, unknown keys, and the restrictions on what values can drive each meta argument.
The Module Sources documentation covers every valid source scheme and the version pinning syntax for each.

Practice:
Take a configuration you have already written (or the state from Rung 6) and identify one cluster of resources that repeats or could repeat. Extract it into a child module with a clean variables.tf / outputs.tf interface. Call it from the root. Verify the plan is unchanged (no creates, no destroys, the same resources, just now namespaced under ).
If you already have a count based resource in any configuration, convert it to for each. Before you apply, use to move each existing state entry from its old positional address to its new keyed address. This is an important operational skill, the safe path for migrating count to for each in a live environment without destroying real resources.
Write a module that accepts a for each map at the module level and passes each.value fields through to its internal resources. Verify the address structure in.

Bridge to Rung 8:
Rung 7 gives you the ability to build clean, reusable, independently versioned infrastructure components. Rung 8 asks: how do you use those components across multiple environments, dev, staging, production, without copy pasting configurations or creating hidden entanglement between environments? The answers involve workspaces, directory per environment patterns, and layered state: separate state files for separate layers of infrastructure, so that a change to the database layer cannot accidentally touch the networking layer. The module interface you defined here becomes the stable contract that lets environments share code while keeping their state separate. The for each discipline you learned here applies equally to instantiating the same module across regions or across account IDs. Rung 8 builds directly on everything here.


Part 12. Workspaces Environments And Composition.

L08, Workspaces, Environments, and Composition.
The fire door principle: dev, staging, and prod should be isolated by design, not by discipline, so a bad apply in one environment can never reach across and burn another.

Tier: Advanced Lesson handle: An application split into at least two state layers wired by outputs, plus a written note arguing a prod isolation choice and its driving tradeoff.

Intuition.

Picture a building. In the cheapest version of that building, there are no interior walls, the whole floor is one open space. The kitchen, the server room, the executive suite, and the break room all share the same air. One grease fire in the kitchen and the whole floor is smoke. Nobody planned for that; it just happened because walls cost money and the building went up fast.

That open floor is a monolithic Terraform state file that covers dev, staging, and prod together. When everything is in one state, a touches everything. A mistake in the dev environment, a typo in a resource argument, a provider bug, a botched refactor, can trigger a replacement or destruction in prod because they share the same state graph. There are no walls between them.

Now picture a different failure mode. You got tired of the fire risk, so you copied the entire floor plan and built an identical building next door for staging, and another one for prod. Problem solved, right? Except now you have three buildings that started identical and drift apart over time. The prod building gets a security patch to the lobby that nobody remembered to backport. The staging building gets a new ventilation system that never made it to prod. Six months later, you're convinced your staging environment is a faithful replica of prod, but it isn't. It's an estranged twin: same face, different insides. You're testing in an environment that no longer tells you the truth about what prod will do.

The right answer is a building with fire doors between floors. Each floor has its own independent systems, its own electrical panel, its own HVAC zone, its own sprinklers, so a fire on one floor does not propagate. But the floors are all designed from the same blueprint. When you upgrade the ventilation system, you upgrade the blueprint, and every floor gets it through the same process. The floors are isolated in operation but unified in definition.

That is layered Terraform composition with proper environment isolation. The blueprint is your module. The fire doors are separate state files (and ideally separate backends) per environment. The independent systems are layers, a network layer, a data layer, an application layer, each with its own state, each changing at its own pace, each bounded so a routine deploy cannot accidentally take down the database or rewire the network.

Getting from the open floor plan to the fire door building requires three decisions: how to isolate environments from each other, how to split a monolith config into layers, and how to wire those layers together without creating hidden coupling. The rest of this lesson is about making those decisions deliberately rather than stumbling into the worst of both worlds.

What's actually happening.

The two failure modes.

Every team running Terraform at more than trivial scale eventually collides with one of two failure modes, and sometimes both.

Failure mode one: monolithic state with unbounded blast radius. A single state file grows to cover an entire application, networking, databases, caches, compute, DNS, certificates, IAM, monitoring. This happens organically. The first engineer writes a VPC. The second adds an RDS instance referencing the VPC. The third adds ECS tasks referencing the RDS endpoint. Nobody ever drew a line, so there is no line. Now every acquires a lock on everything. A developer trying to push a new container image cannot apply while the ops engineer is updating a security group rule, because they're both blocked on the same lock. Worse: the plan for a one line container image tag change shows 847 resources being evaluated, and any one of them could have drifted. The blast radius of a botched apply is the entire application.

Failure mode two: copy paste drift. The team recognizes that having a single environment is risky, so they duplicate the configuration directory. Each has its own main.tf, its own variables.tf, its own backend config. This solves the blast radius problem but introduces configuration divergence. Over time, dev gets changes that staging never sees. Staging gets a hotfix that never makes it back to dev. Prod gets a manual override that nobody captured. Now you have three configurations that claim to describe the same application, but they don't. The drift is silent, no tool warns you that has an argument that lost in a refactor six weeks ago.

These two failure modes pull in opposite directions. The cure for monolithic state (separate everything) produces copy paste drift. The cure for copy paste drift (unify everything) produces unbounded blast radius. The solution is not to pick one failure mode; it's to avoid both through a combination of CLI workspaces or directory per environment (for environment isolation) and composition into layers (for blast radius bounding).

CLI workspaces, one config, multiple named state instances.

Terraform's built in workspace command gives you one configuration directory that maintains multiple independent state files, each associated with a named workspace. The default workspace is named default. You create additional workspaces with and switch between them with. When you run in a workspace named staging, Terraform reads and writes a state file specific to that workspace.

Inside your configuration, you can reference the current workspace name with terraform.workspace. This lets you make environment specific decisions:

CLI workspaces solve the copy paste drift problem: there is one configuration, so changes to the config apply uniformly once you apply to each workspace. But they introduce their own hazards. All workspaces share the same backend configuration, the same S3 bucket, the same DynamoDB table for locking. They share the same provider configuration and the same provider credentials unless you take explicit steps to separate them. Most critically, workspaces share the same codebase, which means a developer who runs followed by is operating on production. The workspace selection is a manual step that is trivially easy to get wrong. There is no access control at the workspace level baked into the open source CLI.

CLI workspaces are well suited for situations where environments are genuinely similar, same account, same region, mostly the same resources at different sizes, and where the team is disciplined about credential separation and workspace hygiene. They are poorly suited for situations where prod lives in a different AWS account from dev, where prod requires different provider versions or different backend configurations, or where you want hard access control separation between who can touch dev and who can touch prod.

Directory per environment, separate dirs, backends, and variables.

The alternative is to give each environment its own directory, its own backend configuration, and its own variable values. The canonical layout looks like this:

Each environment directory has a main.tf that calls shared modules with environment specific inputs. The modules live in. A change to a module propagates to all environments, but only when each environment is re applied, giving you a promotion path (apply to dev, verify, apply to staging, verify, apply to prod) rather than a simultaneous blast.

The backend configuration in each environment directory points at a distinct backend, ideally a distinct AWS account, distinct S3 bucket, and distinct DynamoDB table. This means that even if someone has credentials to the dev backend, they don't automatically have credentials to the prod backend. The state files are physically separated. You can apply in dev and staging simultaneously without lock contention because they are different backends.

The tradeoff is honest: you have more files. Three environment directories means three main.tf files calling the same modules. They will be similar, and similarity invites drift. The discipline required is that environment main.tf files should be thin, just module calls and variable wiring, with all the real logic inside modules. If the environment main.tf files are thin, there's little to drift. If they're fat with inline resources and one off logic, they'll diverge.

For walling off production from non production, directory per environment with separate backends and ideally separate cloud accounts is the industry standard approach. The access control story is clear: prod credentials exist only in the prod pipeline, not on developer laptops.

Composition, splitting infra into layers.

Environment isolation (workspaces or directory per env) handles the dev/staging/prod axis. Composition handles the blast radius axis within a single environment.

A monolithic state that covers networking, databases, and application together has a problem even in a single environment: everything is coupled. A change to a security group can touch the same plan as a change to a container image tag. The lock covers everything. A botched apply can affect resources that have nothing to do with the change you intended.

Composition means splitting infrastructure into layers, each with its own Terraform configuration and its own state file. Common layers:
Network layer: VPCs, subnets, route tables, internet gateways, NAT gateways, VPC peering. Changes here are rare and high impact. The network layer should be the most stable layer, applied the least frequently.
Data layer: RDS instances, ElastiCache clusters, S3 buckets, IAM roles for data access. Changes here are medium frequency. The data layer depends on the network layer's subnet IDs and security group IDs.
Application layer: ECS services, Lambda functions, container image tags, auto scaling policies, CloudFront distributions. Changes here are high frequency, every deploy touches this layer. The application layer depends on the data layer's endpoints and the network layer's VPC ID.

By splitting into layers, you achieve two things. First, a routine deploy touches only the application layer. The network layer is not in the plan, not locked, not at risk. The blast radius of a failed apply is bounded to the resources that were actually meant to change. Second, different people can own different layers. The platform team controls the network and data layers; the product team controls the application layer. Neither team's routine work blocks the other.

Wiring layers via explicit input variables or terraform remote state.

Once you've split into layers, each layer needs outputs from the layers it depends on. The application layer needs the database endpoint from the data layer, which needs the subnet IDs from the network layer. There are two main patterns for this wiring.

Explicit input variables (the simpler, more honest pattern): The downstream layer declares input variables for everything it needs from upstream layers. When you apply the downstream layer, you pass those values explicitly, via terraform.tfvars, via environment variables, or via your CI system pulling them from a parameter store. The benefit is that the dependency is explicit and the downstream layer can be tested with any values, the two layers are truly decoupled. The cost is that you need a mechanism to pass values between layers, which adds operational steps.

terraform remote state (the more automated, more coupled pattern): The downstream layer uses the terraform remote state data source to read outputs directly from the upstream layer's state file. You configure it with the upstream backend location, and Terraform fetches the outputs at plan time. This is convenient, no manual value passing needed, but it introduces a coupling between layers at the Terraform level. If the upstream layer's state is unavailable, the downstream apply fails. If the upstream layer has never been applied (no state exists), the downstream apply fails. If someone renames an output in the upstream layer, the downstream layer breaks silently until it tries to plan. The remote state file must also be accessible to whoever is running the downstream apply, which can complicate least privilege access control.

Neither pattern is universally superior. The explicit variable pattern is more operationally flexible and works better with strict access control; the terraform remote state pattern is more convenient for tightly coupled stacks where one team owns all layers. Many mature teams start with terraform remote state for convenience and migrate toward explicit variables as operational discipline grows.

Bounding blast radius so a routine change can't touch the wrong layer.

The whole point of layering is that a change to one layer cannot affect another layer. This holds as long as you maintain a strict rule: each layer has its own state file, and you never across layers in a single invocation.

Because each layer has its own state file, each has its own lock. An apply in the application layer acquires the application layer's lock and does not touch the network layer's lock. A failed apply in the application layer does not leave the network layer in a partial state. A on the application layer (in dev, say) does not affect the data layer unless you explicitly destroy that too.

This also bounds human error. If a developer runs in the application layer directory and sees network resources in the plan, that is an immediate signal that something is wrong with the layer boundaries, perhaps a resource that should be in the network layer ended up in the application layer config by mistake. The plan itself is a sanity check.

The blast radius guarantee breaks down in a few common ways: when resources have cross layer depends on that forces evaluation order to span layers; when terraform remote state is used carelessly and the downstream apply reads outputs that don't yet exist; and when someone adds a resource to the wrong layer because "it's just one resource." Maintaining layer discipline requires ongoing review, not just an initial split.

The workflow (copy this).

These steps walk you through taking a monolithic Terraform configuration and splitting it into two wired layers, then making the environment isolation choice explicit.

Step 1, Audit your current config for natural seams.

Before splitting, read through your existing main.tf and categorize each resource: is it network level (VPC, subnet, routing), data level (database, cache, storage), or application level (compute, functions, load balancers)? Look for resources whose outputs are consumed by resources in a different category. Those consumption points are where the wiring between layers will live.

Write down: which resources go in the network/data layer, which go in the application layer, and what values the application layer needs from the lower layer.

Step 2, Create the layer directory structure.

Create a top level directory structure:

Each directory will be an independent Terraform root module with its own state. Give each a distinct backend configuration, at minimum a distinct state key, ideally a distinct bucket or backend resource.

Step 3, Move resources and define outputs from the lower layer.

Move your network/data resources into. Define outputs for everything the application layer will need:

Run and in. Verify the outputs appear with.

Step 4, Consume the lower layer's outputs in the upper layer.

Choose your wiring pattern. For explicit input variables:

Then pass these values via terraform.tfvars or environment variables when applying the app layer.

For terraform remote state:

Run and in. Verify that the plan shows only application layer resources, and that network resources do not appear.

Step 5, Apply each layer independently.

Apply in dependency order: network first, then app. For a production promotion workflow, apply each layer to dev, verify, then apply to staging, verify, then apply to prod, treating each environment as a separate backend.

Or, if using terraform remote state, simply:

Step 6, Write the prod isolation tradeoff note.

Before calling this done, write a short note (a comment in a DECISIONS.md, a PR description, a team wiki entry) that answers:
Did you choose CLI workspaces or directory per environment? Why?
If CLI workspaces: how are prod credentials separated from dev? What prevents a accident?
If directory per environment: are prod and dev in separate cloud accounts or the same account with IAM boundaries? What does the promotion workflow look like?
Did you choose terraform remote state or explicit input variables for layer wiring? What's the operational cost of that choice when a layer's outputs change?

Making this decision explicit now saves a future engineer from having to reverse engineer your intent.

Produce the artifact.

The deliverable for this lesson is two things: a layered layout diagram and a workspaces vs directories decision table.

Layered layout diagram (text form).

Workspaces vs. directories decision table.

Decision rule of thumb: If prod lives in a different cloud account from dev, use directory per environment. If prod and dev share an account and you trust your team's workspace hygiene, CLI workspaces may suffice. When in doubt, directory per environment is the more defensible choice at audit time.

Pitfalls.

Pitfall 1: Running in the wrong workspace, "The wrong floor fire."

The tell: you run, it succeeds, and then you notice the changes happened in production, not dev. The workspace selection prompt gave no warning.

Fix: Never run Terraform manually against production without a deliberate confirmation step. In practice, this means prod applies only run in CI, with prod credentials that don't exist on developer laptops. If you must use CLI workspaces, add a guard in your locals that prints a prominent warning, and require a separate TF WORKSPACE environment variable to be set as a confirmation signal. Better: move prod to directory per environment with separate credentials so the wrong workspace scenario is physically impossible.

Pitfall 2: One giant state that locks the whole organization, "The shared electrical panel."

The tell: in your repo takes four minutes, evaluates 600+ resources, and every engineer is constantly blocked waiting for the lock to clear.

Fix: Split the state. Identify the highest churn resources (container image tags, function code references, auto scaling policies) and put them in their own layer. The application layer should be small enough that is fast and the lock is held for seconds, not minutes. Network and data layers change rarely; they can be slower without affecting daily workflow.

Pitfall 3: Reading terraform remote state outputs that don't exist yet, "The wire with no socket."

The tell: You run on the app layer before the network layer has ever been applied. Terraform errors with something like "the state file does not exist" or "output not found in state." Or worse: the network layer was applied but a required output was never defined, and the plan produces a null that downstream resources silently accept.

Fix: Always apply the lower layer first. Define all outputs in the lower layer explicitly and completely before the upper layer is applied. In CI, enforce apply order through pipeline dependencies, not developer convention. If using explicit input variables instead of terraform remote state, this failure mode becomes immediately visible as a missing required variable rather than a cryptic state error.

Pitfall 4: Copy pasting configs that silently diverge, "The estranged twins."

The tell: Staging has been "production like" for months. A production incident reveals that an IAM policy added to prod's main.tf three sprints ago was never backported to staging, and your staging tests passed because they never exercised that code path.

Fix: Keep environment main.tf files thin, they should be almost entirely module calls with environment specific variable values. All logic lives in shared modules. When you diff against, the differences should be small and obviously intentional (different instance sizes, different replica counts). If the diff is large and confusing, you have a discipline problem that needs a refactor, not more environments.

Pitfall 5: Circular dependencies between layers, "The floors leaning on each other."

The tell: The network layer has a resource that references an output from the app layer, and the app layer has a resource that references an output from the network layer. Neither layer can be applied first.

Fix: Layer dependencies must be strictly one directional. Lower layers must never reference outputs from higher layers. If you find yourself wanting the network layer to know about an application layer resource, that is a strong signal that the resource belongs in the network layer, or that you need an intermediate layer. Draw the dependency arrow, if it goes both ways, one of the resources is in the wrong layer.

Pitfall 6: Mixing prod and non prod credentials in the same pipeline, "Leaving the master key on the break room table."

The tell: Your CI/CD pipeline has prod AWS credentials stored as environment variables alongside dev credentials. A bug in the pipeline, a compromised secret, or a misconfigured job triggers a prod apply when it should have been a dev apply.

Fix: Prod credentials should only exist in the prod deployment job, which should require a manual approval step or gated merge to a protected branch. Dev and staging pipelines should never have access to prod credentials, full stop. This is an infrastructure policy decision, not a Terraform configuration decision, but it's the most important guardrail in the entire environment isolation picture.

Terms used.
CLI workspace: A named state instance within a single Terraform configuration and backend. Switching workspaces changes which state file Terraform reads and writes without changing the configuration files.
Directory per environment: A layout where each environment (dev, staging, prod) has its own directory containing its own Terraform root module, backend configuration, and variable values, typically calling shared modules for logic.
Environment isolation: The property that a failure, change, or apply in one environment (dev) cannot propagate to or affect another environment (staging, prod). Achieved through separate state files, separate backends, and ideally separate cloud accounts with separate credentials.
Layer: An independent Terraform root module with its own state file, responsible for a cohesive set of infrastructure concerns (network, data, application). Layers communicate only through outputs/inputs, not through shared state.
Composition: The practice of wiring multiple independent Terraform layers together, so that higher layers consume outputs from lower layers, enabling independent apply cycles and bounded blast radius.
terraform remote state: A Terraform data source that reads the output values from another Terraform configuration's state file. Enables layers to consume each other's outputs without manual value passing, at the cost of tighter coupling.
Blast radius: The scope of resources that could be affected by a single invocation or a failed apply. A monolithic state has a large blast radius; layered composition bounds it to the resources within a single layer's state.
Monolithic state: A single Terraform state file that covers all infrastructure, network, data, application, in one root module. Convenient initially; produces unbounded blast radius, slow plans, and contended locks at scale.
Backend per layer: The practice of giving each layer its own backend configuration, pointing at a distinct state storage location (distinct S3 key, bucket, or DynamoDB table). Ensures layer level lock independence and enables access control separation.

Going deeper.

Read:
The official Terraform documentation on workspaces covers the full behavioral contract, including the important caveats section that lists scenarios where workspaces are not recommended. Pay particular attention to the note about backend support for workspaces and the default workspace behavior.
The terraform remote state data source documentation describes the configuration arguments, the output access syntax, and the security implications of granting one configuration read access to another's state. The warning about exposing sensitive outputs through remote state is worth reading carefully.
HashiCorp's published guidance on workspace usage patterns distinguishes between the "multiple workspaces" pattern and the "branching environments" anti pattern.

Practice:
Take any Terraform configuration you have that covers more than one logical concern (network + compute, for instance) and split it into two directories with separate backends. Practice wiring them together first with explicit input variables, then refactor to use terraform remote state. Notice where each approach creates friction.
Create a dev and staging workspace (or dev and staging directories) from the same module. Deliberately introduce a change to the module that would cause a replacement in dev. Observe that the staging state is unaffected until you explicitly apply to staging.
Simulate the wrong workspace accident in a safe environment: create a workspace named prod locally against a non production backend, and notice how easy it is to select it accidentally. Then design the guardrail that would prevent it.

Bridge to Rung 9, Drift, Import, and Reconciling Reality:

You now have a well structured Terraform estate: isolated environments, layered state, bounded blast radius. But the real world is not as tidy as your configuration. Someone created a security group in the console because it was faster. A database parameter was changed by a DBA through the RDS interface. A certificate was renewed through a click ops process that happened before the IaC was in place. Now your state says one thing and reality says another.

Rung 9 is about closing that gap: using as a drift detector to surface divergences between your managed layers and reality, using and import blocks to bring existing resources under Terraform management, and using lifecycle blocks, including the ignore changes trap that bites nearly everyone, to declare which attributes Terraform should manage and which it should leave alone. The skills from this lesson (knowing which state file owns which resource, understanding layer boundaries) are prerequisites for safe import and lifecycle work.


Part 13. Drift Import And Reconciling Reality.

L09, Drift, Import, and Reconciling Reality.
The blueprint and the building rarely stay in sync on their own: learn to detect when reality has wandered from config, pull rogue resources under management, and decide deliberately whether to codify or revert each divergence.

Tier: Expert Lesson handle: A hand created resource imported until plan is a no op, then deliberate out of band drift detected via plan, with a written codify or revert decision recorded for each divergence.

Intuition.

Picture this: you leave for a two week vacation and hand a trusted colleague the key to your apartment. When you come home, most things are where you left them, but the couch is against a different wall, a new lamp appeared on the desk, and the spare bedroom door is now locked. Nothing is broken. Everything is different.

That is drift. Your blueprint (the floor plan you had in your head) no longer describes the apartment you actually live in. The couch moved because your colleague found it more ergonomic. The lamp appeared because they bought one and just left it. The locked door is a mystery. None of those changes came through you, and none of them are recorded anywhere.

Terraform's equivalent of you walking back in and taking stock is the refresh step that happens at the start of every plan. Terraform calls each provider's API, asks "what does this resource actually look like right now?", and compares the answer to what the state file remembers and to what the config declares. Any gap between the live state and the config shows up as a diff in the plan output, an unexpected change that you never wrote.

Now extend the analogy. Suppose a different colleague furnished an entire spare bedroom before you even moved in. That bedroom exists. It is real. It is decorated and functional. But your blueprint has no entry for it at all, Terraform has never heard of it. That is the import problem. You need to photograph that bedroom (capture its real world identity), add a room to your blueprint, and reconcile the two until the blueprint and reality agree exactly. Only then does the room enter your change control process.

Finally, imagine you decide to let your colleague keep managing one specific shelf in the living room, they rotate items seasonally and that is their domain, not yours. You put a little sign on the shelf: "not your concern." In Terraform terms, that is ignore changes. It is genuinely useful when an external system legitimately owns an attribute. But if you hang that sign on the wrong shelf, or on too many shelves, you stop seeing what changes in those spots. Real drift accumulates silently. The blindfold that was a courtesy becomes a liability.

This lesson is about living with and resolving the gap between your config and reality, with clear eyes, deliberate decisions, and no silent rot.

What's actually happening.

Drift defined.

Drift is the condition where the real world state of a resource diverges from what Terraform's config and state file describe. It has three common causes.

Out of band changes are the most frequent. An engineer logs into the AWS console to hotfix a security group rule at 2 AM during an incident. A database administrator changes a parameter group value directly via CLI. A cloud provider silently adds a default tag to all new resources. None of these went through. Terraform's state file still has the old picture.

Provider side defaults are subtler. When you create a resource, the provider may populate attributes you did not specify, a cloud vendor fills in a default retention policy, a default encryption setting, or a default monitoring flag. If your config does not declare those attributes explicitly, Terraform may see them in the refresh response and flag them as unexpected values.

Other tooling is a third source. If a different automation system, an Ansible playbook, a deployment script, a Kubernetes operator, touches the same infrastructure Terraform manages, their changes constitute drift from Terraform's perspective.

During, the refresh phase queries each provider for the current live state of every resource tracked in the state file. The provider returns an object. Terraform compares that object to the state file's cached copy and to the desired config. If the live object differs from the state cache (someone changed something), and if the config does not explicitly accept that value, the plan will show a diff even though you changed nothing in your config. That is drift surfacing.

A crucial point: refresh only covers resources already in the state file. Resources that exist in your cloud account but have never been imported are invisible to Terraform. They do not show up in plan output. They do not generate drift warnings. They simply do not exist from Terraform's point of view, until you import them.

The codify vs revert decision.

When drift surfaces in a plan, you have two honest paths and one dishonest one.

Codify means you accept that the real world change was correct or intentional, and you update your config to match it. The hotfix security group rule was good, write it into the config, commit, and let the next apply be a no op. Reality becomes the new source of truth, and you capture it in version control.

Revert means you decide the out of band change was unauthorized, accidental, or simply wrong, and you let Terraform restore the intended state. Run without touching the config and Terraform will push the config's values back onto the resource, overwriting the drift.

The dishonest path is silent ignoring, slapping ignore changes on the drifted attribute, or suppressing the diff with, or just never running plan again because the output "has too many noisy changes." This path is how environments rot. Six months later nobody knows what the real state of the infrastructure is. The state file is fiction. The config is fiction. Reality is a stranger.

The decision between codify and revert should be explicit and documented. Who made the change? Was it intentional? Does it represent a better config or a necessary emergency workaround that should be formally written down? Answering these questions turns drift remediation from reactive firefighting into disciplined environment hygiene.

Every drifted attribute forces one of three deliberate outcomes, silently ignoring it is not a fourth option.

One situation that is genuinely neither codify nor revert is when an external system legitimately manages an attribute on an ongoing basis, for example, an auto scaling system that updates a desired capacity field, or a secrets rotation system that updates a password attribute. In those cases, ignore changes is the correct tool, used narrowly and documented in a comment.

Import, bringing externally created resources under management.

(and its newer sibling, the import block) solves the problem of resources that exist in your cloud account but have never been managed by Terraform. They might have been created manually, by a different team, by a legacy script, or by Terraform itself in a state file you no longer have.

The import operation takes two inputs: a resource address (the type.name identifier that will represent the resource in your config, like aws security group.api) and a real resource ID (the cloud provider's identifier for the resource, like ). It writes a record into the state file associating that address with that real ID, along with the current live attributes of the resource.

After import, if you run without having written a matching config block, the plan will want to destroy or heavily modify the resource, because Terraform sees it in state but finds no config to justify its existence. This is a common and dangerous mistake. Import does not generate config for you (in most versions); it only populates state. You must write the config yourself.

The workflow is therefore iterative: import, run plan, read the diff, add or adjust your config block to satisfy what the plan complains about, run plan again, repeat until the plan reports no changes. Only a clean no op plan means the config faithfully describes the real resource.

The newer import block syntax embeds the import operation directly in your configuration:

When you run with an import block present, Terraform shows you what it would import and what the resulting diff would be, giving you a preview before any state is mutated. When you run, the import happens atomically with any other changes in the plan. Once the resource is successfully imported and the plan is clean, you can remove the import block from the config (or leave it, it is idempotent on subsequent applies once the resource is in state).

The import block approach is strongly preferable to the CLI command for several reasons: it is reviewable (the import intent is in version control), it is previewable (plan shows you the import diff), and it composes naturally with the rest of your config changes.

Reconstructing config accurately is the hardest part of import. For a simple resource with a handful of attributes this is straightforward. For a complex resource with dozens of attributes, optional nested blocks, and computed fields, it requires reading the provider documentation carefully, using to inspect exactly what was imported, and iterating until every provider computed attribute is either declared in your config or is flagged as a computed attribute that Terraform will fill in. The goal is a plan that says "no changes" with no suppressions.

Lifecycle blocks.

Terraform resources accept a lifecycle meta argument block that controls certain behaviors during create, update, and destroy operations. There are four settings worth knowing at the expert level.

prevent destroy prevents Terraform from destroying the resource, even if the plan would normally do so. If you run or make a change that would require replacement, Terraform will error out before destroying the resource. This is a critical safety guard for resources like production databases, encryption keys, and artifact registries where accidental destruction is catastrophic and potentially unrecoverable. The check happens at plan time, not apply time, which means you get an error before any change is executed.

create before destroy changes the default order of operations for resource replacement. Normally, when Terraform must replace a resource (because an attribute change forces recreation), it destroys the old one first and then creates the new one. For a load balancer target, a DNS record, or a database replica, that default order means downtime. With, Terraform creates the replacement first, then destroys the old one. This keeps the old resource serving traffic until the new one is ready.

The catch: some resources have uniqueness constraints, you cannot have two DNS records with the same name, or two subnets with the same CIDR. Creating the replacement first requires that the new resource can coexist with the old one during the brief overlap. For most resources this is fine; for uniqueness constrained resources, you need a name or ID strategy (like a random suffix) to avoid conflicts.

ignore changes tells Terraform to stop managing specific attributes on a resource after initial creation. The values Terraform set on creation remain in state, but any subsequent diff on those attributes, whether from your config changing or from out of band changes, is silently ignored.

This is appropriate when an external system legitimately owns the attribute, auto scaling manages desired capacity, a secrets rotation system manages a password argument, a CI pipeline stamps a version tag. The key word is legitimately: there should be an external authority actively managing the attribute, and you should be consciously handing control to it.

replace triggered by forces a resource to be replaced whenever another resource or resource attribute changes. This is useful for coupling lifecycles when Terraform's automatic dependency graph does not capture the relationship you need.

The ignore changes trap.

ignore changes is one of those tools that looks like a clean solution to a messy problem and then creates a messier problem over time.

The temptation: your plan shows drift on an attribute you did not change. It feels like noise. You add and the noise disappears. Clean plan. Ship it.

The trap: you have now told Terraform to permanently stop watching that attribute. If someone changes it maliciously, accidentally, or significantly, you will never see it in a plan. If your config has an error on that attribute, the error will never surface. If the attribute becomes critical to a future change, you will be confused about why Terraform is not doing what you expect.

Worse, ignore changes is often added in moments of urgency ("the plan has too much noise, we need to ship") and then never revisited. It accumulates. Six months later you have a resource with twelve ignored attributes and nobody remembers why any of them are ignored.

The discipline is:
Only add ignore changes when there is an identified external authority that legitimately manages the attribute on an ongoing basis.
Add a comment explaining exactly why: which system owns the attribute, and what would happen if Terraform tried to manage it.
Scope it to the smallest possible set of attributes, never.
Review ignore changes blocks periodically. When the external authority goes away, remove the ignore.

is almost never correct. It means Terraform manages the resource's existence (will not destroy it unless you ask) but ignores its entire configuration. For practical purposes, the resource is unmanaged. If you find yourself reaching for, consider whether the resource should be managed by Terraform at all, or whether it belongs in a different system.

null resource and terraform data as deliberate glue.

Sometimes you need Terraform to execute something, a script, a provisioner, an API call, that does not correspond to a persistent resource. Historically this was done with null resource, a resource with no real world correspondent that serves as a trigger anchor. It runs provisioner blocks (local exec, remote exec) and can be forced to re run by changing its triggers argument.

The newer terraform data resource serves a similar purpose without requiring the provider. It is a first class resource in the Terraform built ins. You can use it to store arbitrary values, run provisioners, or serve as a replacement trigger.

Neither of these is drift sensitive in the usual sense, they have no real world resource to drift from. But they matter in the context of this lesson because they are often how teams work around the absence of proper import: instead of importing a resource, they put a null resource call in front of it that "creates" it via a script. This creates a resource Terraform thinks it manages but whose actual state it cannot inspect. Prefer import and proper resources over null resource workarounds wherever possible.

The workflow (copy this).

This workflow takes you from a hand created resource through import, config reconstruction, and deliberate drift detection. Do it on a real (non critical) resource the first time.

Step 1, Pick a hand created resource.
Choose a resource that exists in your cloud account but is not in any Terraform state. A manually created security group, an IAM role, a DNS record, or a storage bucket all work. Note its real world ID from the console or CLI.

Step 2, Add an import block to your config.
In a file (or a dedicated imports.tf while you're iterating), write:

Do not write the resource block yet.

Step 3, Run.
Terraform will attempt to import the resource and then show you a diff. Since you have no config, the plan will likely show that it wants to delete the resource (or it will error asking you to write a config block). Read the output carefully, it tells you what attributes the provider found.

Step 4, Write a matching resource block.
Start with the required arguments you know, then use (after a apply or after the import is partially in state) to see what attributes were actually imported. Fill in your config to match.

Step 5, Iterate until plan is a no op.
Run repeatedly. Each time it shows a diff, read what changed and adjust your config. Common issues: computed attributes you do not need to specify, optional blocks you forgot, provider managed defaults that differ from your hardcoded values. You are done when the plan says "No changes. Infrastructure is up to date." on every attribute except explicitly computed ones.

Step 6, Apply to commit the import.
Run. The import block runs, the state is updated, and the resource enters management. You can now remove the import block from config (it has done its job).

Step 7, Simulate out of band drift.
Go to the console (or CLI) and change something on the resource you just imported. Add an ingress rule. Change a tag. Flip a flag. Do not touch the Terraform config.

Step 8, Run to detect the drift.
Terraform refreshes the resource, finds the changed attribute, and shows it as an unexpected diff. Notice that you changed nothing in your config, the diff is entirely from the out of band change.

Step 9, Make the codify or revert decision.
For each drifted attribute ask: Was this change intentional? Is there an ongoing external authority managing it? Should this be the new desired state?
If codify: update your config to declare the new value, commit, and apply. The apply will be a no op (config now matches reality).
If revert: run without changing the config. Terraform restores the declared value. Record why in a commit message or runbook entry.
If defer to external authority: add a narrow ignore changes with a comment explaining which system owns the attribute.

Step 10, Record your decision.
Write a one line entry in your runbook: what drifted, when, why, and what you chose. Over time this log becomes a diagnostic history.

Produce the artifact.

Copy this import + drift reconciliation runbook into your team's infrastructure wiki or as a RUNBOOK.md in the relevant Terraform directory. Fill in the bracketed placeholders.

import
to = resource type. resource name
id = " real world ID "

terraform plan out=drift check.tfplan

Pitfalls.

Pitfall 1: Importing without reconstructing config
The tell: you run the import, the state is populated, but you skip iterating to a no op plan. The next, even days later, shows unexpected updates or a destroy on the newly imported resource.
Fix: never consider an import complete until reports zero changes on that resource. Make "no op plan" the exit criterion, not "import command succeeded."

Pitfall 2: Over broad ignore changes hiding real drift
The tell: a resource has with no comment. Nobody knows which system owns those attributes or why they are ignored. Real security or configuration changes accumulate silently.
Fix: require a comment on every ignore changes entry naming the external authority. Scope to the single attribute that is actually externally managed. Run a periodic audit to remove ignore changes entries whose original justification no longer applies.

Pitfall 3: Forgetting prevent destroy on critical data resources
The tell: a refactor inadvertently marks a production database or encryption key for replacement. The apply proceeds. Data is gone.
Fix: add to any resource where deletion is catastrophic and potentially unrecoverable, databases, key management service keys, artifact registries, DNS zones. Accept that you will need to temporarily remove it (in a separate commit, with review) when you intentionally need to replace such a resource.

Pitfall 4: create before destroy without headroom for coexistence
The tell: you add to a resource that has a uniqueness constraint (same name, same CIDR, same ARN pattern). The apply errors trying to create the replacement because the old one still exists with the same identifier.
Fix: check whether the resource has a uniqueness constraint before enabling create before destroy. If it does, introduce a naming strategy that allows coexistence (a random suffix, a version counter, a timestamp). Test in a non production environment first.

Pitfall 5: Treating every drift as noise instead of deciding
The tell: the plan always has a handful of drifted attributes. The team runs mechanically or adds ignore changes blanket entries to quiet the output. Nobody reads the drift. Nobody documents it.
Fix: treat every unexpected diff in a plan as a question that requires an answer: codify, revert, or deliberately ignore with justification. Make drift triage a first class part of the apply review process, not something to skip past.

Pitfall 6: Assuming or fixes drift
The tell: someone runs to avoid seeing drift in the plan, or runs expecting it to reconcile reality and config. The latter updates the state file to match reality but does not change config or revert the real resource, so the drift is now accepted into state rather than resolved.
Fix: understand what actually does: it updates Terraform's knowledge of the current state without applying any changes. It is useful for catching up after planned migrations but is not a substitute for a codify or revert decision. Running it without a deliberate decision means you silently accept drift into your state as the new baseline.

Terms used.
Drift, The condition where the real world state of a resource diverges from what the Terraform config and state file declare as the desired state. Drift is detected during the refresh phase of a plan.
Out of band change, Any modification made to a resource through a mechanism other than: a console click, a direct API call, a CLI command, another automation tool, or a provider side default change. The defining feature is that Terraform was not involved and did not record it.
Codify, The decision to accept a drifted value as correct and update the Terraform config to declare it explicitly, so that the next apply is a no op and the change enters version control.
Revert, The decision to reject a drifted value and run without changing the config, causing Terraform to push the declared value back onto the real resource.
terraform import, The CLI command that reads a real resource's current state from the provider and writes a record into the Terraform state file, associating a config address with a real world ID. Does not generate config on its own.
Import block, A declarative HCL block  that expresses an import operation as configuration, making it reviewable, previewable in plan, and applied atomically with other config changes.
Refresh, The phase at the start of (and optionally ) where Terraform queries each provider for the current live state of every resource in the state file, updating its in memory picture before computing diffs.
lifecycle, A meta argument block inside a resource block that controls special behaviors: prevent destroy, create before destroy, ignore changes, and replace triggered by.
prevent destroy, A lifecycle setting that causes Terraform to error at plan time if any operation would result in destroying the resource. A hard guard against accidental deletion.
create before destroy, A lifecycle setting that reverses the default destroy then create order of resource replacement, creating the replacement first to minimize downtime. Requires that the old and new resources can coexist during the brief overlap.
ignore changes, A lifecycle setting that tells Terraform to stop tracking specific attributes after initial creation. Changes to those attributes, from config or from out of band edits, are silently ignored in plan output.
null resource / terraform data, Resources with no real world correspondent, used as trigger anchors for provisioners or side effect operations. null resource requires the provider; terraform data is a built in. Neither has inspectable live state, making drift detection inapplicable.
Resource address, The fully qualified identifier of a resource in Terraform config and state, in the form, for example aws security group.api or module.networking.aws vpc.main.
Real resource ID, The cloud provider's identifier for a resource, such as an AWS resource ID, ARN, or name. This is the value you pass to or to an import block's id argument.
Authoritative state, The principle that the Terraform state file is the single source of truth for which resources Terraform manages and what it believes their current configuration to be.

Going deeper.

Read:
The official Terraform documentation on the import block (introduced to generally available status in Terraform 1.5) explains the full syntax, limitations by provider, and the flag that can scaffold an initial config from an imported resource's live state. That flag is a useful starting point but produces verbose, often over specified config that needs pruning.
The lifecycle meta argument reference in the Terraform documentation covers all four settings with precise semantics for when each is evaluated in the plan/apply sequence.
Your cloud provider's Terraform provider documentation for any resource you are importing, the import section of each resource page tells you exactly what string to pass as the ID, which is not always obvious.

Practice:
Import a real non critical resource (a manually created S3 bucket, a security group, a Route 53 record) from a sandbox account into a fresh Terraform config. Work it to a no op plan without using ignore changes. Note how many iterations it takes and what tripped you up.
Deliberately create drift by changing a tag or a description on an imported resource from the console, then run and practice the codify or revert decision.
Add prevent destroy to a resource and then try to run to see the error message and understand what it takes to override the guard.

Bridge to Rung 10:
Rung 9 taught you how to detect and respond to drift after it happens. Rung 10 asks the upstream question: how do you build organizational and technical systems that make drift rare and quickly visible in the first place? That means gated CI pipelines where every plan output is a reviewable artifact before any apply is permitted, policy as code tools that reject non compliant config before it ever reaches state, and a cultural norm of no click ops, where the infrastructure console is read only for everyone except break glass incidents. When your organization reaches that level of discipline, individual drift events become anomalies that trigger post mortems rather than a background noise you manage reactively. Rung 10 is about closing the loop.


Part 14. Iac Discipline At Scale.

L10, IaC Discipline at Scale: Review, CI, and Policy.
The capstone discipline: Terraform's real power isn't the CLI, it's the organizational operating model that makes infrastructure changes as reviewable, auditable, and recoverable as application code.

Tier: Master Lesson handle: A one page operating model: PR to prod flow with reviewed plan output, gated automated apply, policy checks, state structure, recovery story, and cross tool principles.

Intuition.

Imagine a large hospital where any doctor can walk into an operating room at 2 a.m., pick up a scalpel, and operate solo, no chart pulled, no second sign off, no protocol checked. They're skilled. They mean well. But without the chart they might be operating on the wrong site. Without the second sign off they can't catch the dosage error they made because they haven't slept in eighteen hours. Without the protocol, the hand washing that prevents infection is optional, depending on mood.

An organization running Terraform without discipline is that hospital. The engineers are capable. The tool works. But any sufficiently trusted person can open a terminal, run directly against production, and within seconds destroy a database, reconfigure a firewall, or change the wrong account entirely. Nobody reviewed the plan. The CI system has no record of it. The state file now reflects a world that diverged from what the code says, and tomorrow's apply will undo something nobody intended to undo.

IaC discipline is the chart, the second sign off, and the surgical protocol all at once. The chart is the plan output, the exact enumeration of what will change, not just the code diff that describes intent. The second sign off is the required code reviewer who reads that plan output, not just the HCL, before approving the pull request. And the surgical protocol, no click ops, policy checks before apply, controlled credentials, never from a laptop against prod, is the hand washing: an organizational rule that every person holds, not a machine that enforces it automatically.

That last point deserves emphasis before the rest of this lesson. Terraform is a tool. It has no opinions about whether you run it from your laptop at midnight or from a locked down CI pipeline. The guardrails this lesson describes are disciplines, patterns of human and automated behavior that you choose to build and maintain. They require ongoing agreement from the team. They can be violated at any moment by someone with the right credentials. The value of articulating them explicitly, in a written operating model, is that violations become visible and correctable, and new team members know what the rules are before they accidentally break them.

Let's walk through each piece.

What's actually happening.

Infra changes flow through the same pipeline as application code.

The foundational shift that separates disciplined IaC from "scripted click ops" is treating infrastructure changes exactly like application changes: they live in version control, they move through pull requests, they require review before they can be applied.

This sounds obvious once stated, but it has real implications. It means your Terraform files are not a reference artifact you update after making changes in the console, they are the authoritative description of intended state, and the console is downstream of them. It means a change to a security group rule follows the same path as a change to an API endpoint: branch, PR, review, merge. It means the history of your infrastructure is the history of your Git repository, and you can answer "who changed the VPC CIDR and when" by reading commits.

It also means that work in progress infrastructure changes get the same collaboration benefits as work in progress code: comments, suggestions, early feedback, CI checks that catch obvious mistakes before a human even looks at it.

The pipeline typically looks like this: an engineer branches from main, makes changes to Terraform configuration, opens a pull request. CI runs automatically on that PR. The PR merges when it passes CI and receives required approvals. The merge triggers an automated apply. Nobody runs by hand against any shared environment.

Merge triggers the apply, no laptop ever touches shared state directly.

The plan output is the artifact reviewers approve.

Here is the most commonly missed piece of IaC discipline: reviewing the code diff is not sufficient. You must review the plan output.

The reason is that the plan is computed against the current real state of your infrastructure, not against an imaginary starting point. Two changesets that look identical in code can produce completely different plans depending on what Terraform finds in state when it runs. A variable that was changed in a tfvars file six weeks ago but never applied will change the plan for an unrelated PR today. A resource that was manually modified in the console has drifted from state, and the plan will want to bring it back, which may be correct, or may destroy something important.

When you review only the HCL diff, you see what the author intended. When you review the plan output, you see what Terraform will actually do: the exact list of resources to create, the exact attributes that will change, the exact resources that will be replaced (and therefore destroyed). A reviewer who approves a PR without reading the plan output is signing off on intent, not on consequence.

In practice this means CI should run and post or archive the human readable plan output as an artifact that the reviewer can read alongside the code diff. Some teams post it as a PR comment. Some store it in CI artifacts with a link in the PR description. The mechanism matters less than the habit: the reviewer reads the plan before approving.

The saved plan file (tfplan) also serves a second purpose: it is what gets applied. When CI eventually runs, it applies exactly the plan that was reviewed, not a fresh plan computed at apply time. This closes the window where something could change between review and apply, producing a different outcome than what was approved.

Apply is gated, triggered by merge, run by automation, never from a laptop against prod.

Once the PR is approved and merged, something needs to trigger the apply. That something should be your CI/CD system, not a human at a terminal.

Gated apply means three things:
Triggered by an event (the merge to main, a tag, an explicit manual approval step in the pipeline) rather than by someone deciding to run it.
Run by automation that has the cloud credentials needed for that environment, not by an individual whose credentials are scoped to everything.
Never ad hoc from a developer laptop against production, staging, or any shared environment.

The credential question matters enormously. When individuals apply from their laptops, the credentials in use are their personal credentials, which typically have broad access (because developers need to be able to do their jobs). When automation applies, you can give the CI service account exactly the permissions needed for that specific repository and that specific environment, no more. You can rotate those credentials on a schedule. You can audit every apply through your cloud provider's access logs tied to a non human identity.

This is not about distrust of individuals. It is about making the blast radius of a mistake predictable and bounded. A developer whose laptop runs a destructive apply against the wrong environment while they have credentials that span three accounts has a much larger blast radius than a CI service account scoped to exactly one account and one set of permissions.

Manual applies should remain possible, you will need them during incidents, for recovery, for initial bootstrapping before CI exists. But they should be explicitly exceptional: documented, acknowledged, logged. The default path is automated.

No click ops as a held discipline.

"No click ops" means: do not create, modify, or delete infrastructure through the cloud console, CLI, or any other mechanism outside of Terraform. Every infrastructure change goes through code.

Why does this matter? Because every out of band change becomes tomorrow's drift. When an engineer adds an S3 bucket via the console to unblock themselves during an incident, that bucket now exists in the real world but not in Terraform state. Tomorrow's plan either ignores it (because Terraform doesn't know about it) or, if something else touches the same resource, may try to create a conflicting resource. Eventually someone will notice and try to import it, or it will just sit there as unmanaged infrastructure accumulating configuration drift.

The deeper problem is entropy. One out of band change is manageable. Dozens, accumulating over months, from multiple people under pressure, are not. The team loses confidence in the plan output because the plan doesn't reflect everything. Eventually the state of the actual infrastructure and the state of the Terraform code diverge so badly that running a clean plan requires significant archaeology.

No click ops is a team discipline, not an enforced technical constraint. Cloud providers don't have a way to prevent console access for users who need it for other reasons. The discipline holds because everyone on the team understands why it matters and holds each other accountable. When someone makes a console change in an emergency, the rule is: open a PR to codify it immediately after the emergency is resolved, and import or adjust state to match.

Policy as code: automated checks before apply.

After the plan is produced and before the apply runs, there is a window to run automated policy checks. These checks catch things that human reviewers might miss, things that are tedious to check manually at scale, and things where you want a hard organizational rule rather than a suggestion.

Policy as code tools allow you to express rules like:
"All S3 buckets must have server side encryption enabled."
"No security group may allow unrestricted ingress on port 22."
"All resources must have the tags team, environment, and."
"Resources may only be created in the approved regions."
"Estimated monthly cost increase must not exceed a threshold."

These rules run against the plan output, the same artifact the reviewer approved, and block the apply if any rule is violated. This gives you a layer of guardrails that doesn't depend on a reviewer remembering to check each rule manually.

The value compounds as the team grows. When there are three engineers, tribal knowledge works: everyone knows the tagging convention, everyone knows not to open port 22 to the world. When there are thirty engineers across six teams, tribal knowledge fails. Policy as code is how you encode what the tribe knows into something that runs reliably on every apply.

Policy checks also serve a different function than tests: tests verify that your Terraform produces the configuration you intended; policies verify that what you intend meets the organization's rules. Both are necessary. A plan that does exactly what the author intended can still violate a security policy. Policy checks catch that without requiring the security team to review every PR manually.

Structuring state to bound blast radius.

You covered this in Rung 8, but it bears revisiting at the capstone level because it connects directly to the other disciplines.

Monolithic state, one giant state file for all of your organization's infrastructure, creates catastrophic blast radius. Any apply in that workspace locks the entire state. A corrupted state file affects everything. A mistake in one team's Terraform affects every other team's resources in the same workspace. A runaway can delete far more than intended.

The antidote is decomposition: separate state files per environment, per service, per layer. Root module A manages network infrastructure. Root module B manages platform infrastructure (databases, caches, message queues). Root module C manages application infrastructure for each service. They communicate via terraform remote state or by reading outputs from shared data sources.

When state is decomposed this way, an apply in module C only locks module C's state. A corrupted state file for module C is a serious problem, but it doesn't affect your network configuration. A team working on application infrastructure can apply independently without coordinating with the team managing the VPC.

The right decomposition boundary is: resources that are always changed together, by the same team, at roughly the same cadence, with the same blast radius tolerance, belong in the same state. Everything else belongs in a separate state.

A written, tested recovery story for lost or corrupted state.

Every team running Terraform in production should be able to answer, without hesitation: "If our state file were deleted or corrupted right now, what would we do?"

The answer has to be written down, and it has to have been tested.

Remote backends with versioning enabled (an S3 bucket with versioning, for example) give you the ability to restore a previous version of the state file. This is the first line of defense. Know how to do it, know who has the permissions to do it, and know what "restore to version N" means for the diff between that version and what's actually running.

State backup is necessary but not sufficient. You also need to know what to do if the backup is also wrong, or if the state was correct but the real infrastructure has drifted significantly. In those cases, you may need to recreate state by importing existing resources, exactly the import workflow covered in Rung 9, but under incident conditions, at speed.

Writing the recovery runbook forces you to think through these scenarios before you're in them. Testing the runbook, actually running a simulated state recovery in a non production environment, reveals gaps before they matter. Knowing the steps, knowing who is responsible for each step, and having practiced the steps are the difference between a recoverable incident and a drawn out disaster.

What transfers to other IaC tools, and what doesn't.

Terraform is not the only IaC tool. Pulumi expresses infrastructure in general purpose programming languages. AWS CloudFormation uses JSON or YAML templates. Azure Bicep is specific to Azure. CDK (the Cloud Development Kit) generates CloudFormation from TypeScript or Python. If you work in this field for a decade, you will use multiple tools.

The disciplines from this lesson are almost entirely transferable. The idea that infrastructure changes should move through pull requests, that the rendered/planned output is the artifact reviewers approve, that applies should be automated and gated rather than ad hoc from laptops, that policy checks should run before apply, that state should be decomposed to bound blast radius, that no click ops is the rule, none of these are Terraform specific. They are patterns of organizational behavior around any declarative IaC tool that maintains state.

The declarative mental model transfers. Pulumi and CloudFormation are also declarative: you describe desired state, the tool computes the diff and applies it. Plan before apply (Pulumi calls it, CloudFormation uses change sets) is universal. Drift detection is a concept that exists in every serious IaC tool. State as the source of truth, though Pulumi calls it the "stack state" and stores it differently, is fundamental to all of them.

What doesn't transfer is the specifics. HCL is Terraform's language; you'll write TypeScript or Python in Pulumi, or YAML in CloudFormation. Terraform's state file format (the JSON structure in ) is specific to Terraform. The exact CLI commands (, ) don't exist elsewhere. The provider ecosystem, the specific registry of Terraform providers and their resource schemas, is Terraform specific, even though Pulumi has its own providers and CloudFormation has its own resource types.

If you ever find yourself having to migrate from Terraform to another tool, the hardest part is rarely the concepts, it's the state migration. The running infrastructure must be imported into the new tool's state tracking, which is a large, careful, resource by resource operation. The discipline itself just continues in the new tool, wearing different syntax.

The workflow (copy this).

Use this sequence when building or auditing your organization's Terraform operating model.

Step 1, Define the PR to applied prod path explicitly.

Draw the path on a whiteboard or in a document: branch becomes PR opened becomes CI runs plan becomes plan output attached/commented becomes PR reviewed (code diff + plan output) becomes PR approved becomes merge to main becomes automated apply triggered becomes apply runs with controlled credentials becomes state updated becomes change is live.

Write down every handoff. Write down who is responsible at each step. Write down what happens if a step fails. This isn't bureaucracy, it's the operating model. If it isn't written, it isn't consistent.

Step 2, Wire into CI for every pull request.

The plan should run automatically when a PR is opened or updated. It should use credentials that have read access to the relevant cloud resources (so the refresh works and the plan is accurate) but do not necessarily have write access (since this is plan only). The plan output should be captured and made available to reviewers, as a PR comment, as a CI artifact, as a link in the PR description.

If your CI system can't run plan on every PR for cost or security reasons, you need to solve that problem, not skip the plan. The plan is the artifact. There is no substitute.

The shape of the pipeline, stripped to its essentials:

Step 3, Gate apply on merge with controlled credentials.

The merge to main should trigger an automated apply, not a manual one. The CI job that runs the apply should use service account credentials that are:
Scoped to exactly the permissions needed for that specific root module
Stored as CI secrets, not in code or in someone's dotfiles
Rotated on a schedule
Auditable in your cloud provider's access logs

The apply job should apply the saved plan file from Step 2 where possible, not rerun the plan. If you must rerun the plan at apply time, the window between planning and applying should be as short as possible and the plan output should be shown in the apply job's logs for post hoc review.

Step 4, Add policy as code checks in the CI pipeline, before apply.

Policy checks should run after the plan is produced (they need the plan output to evaluate) and before the apply is triggered. They should be blocking: a policy violation should fail the CI job and prevent the apply.

Start with a small, high value policy set: mandatory tags, no public S3 buckets, no unrestricted ingress on sensitive ports, approved regions only. Add policies when you find yourself making the same review comment repeatedly, if every PR review includes "you forgot to add the cost center tag," that's a policy, not a comment.

Step 5, Structure state to bound blast radius.

Audit your current state structure. Ask for each root module:
If this module's apply went wrong, what is the worst case blast radius?
Are there teams or services in this state that could be decoupled into their own state?
Are resources in this state changed together or independently?

Decompose any monolithic state that locks the entire organization or that co locates resources from different teams with different change cadences.

Step 6, Write and test the state recovery runbook.

Write a document that answers: "Our state file for module X is gone. What do we do right now?" It should include:
How to access versioned state backups in the remote backend
Who has the permissions to do the restore
How to verify the restored state is consistent with real infrastructure
What to do if the backup is also inconsistent
How to import resources manually if a full import is required
Who declares the incident resolved

Test the runbook. Pick a non production module, simulate a state loss (do not delete production state to test this, use a test workspace or a branch), and walk through the recovery steps. Find what's missing. Fix the runbook.

Produce the artifact.

The deliverable for this lesson is a one page operating model for your organization's Terraform practice. It doesn't have to be long, one page means one page. It should be usable as an onboarding reference and as an audit checklist.

Pitfalls.

Pitfall 1: Laptop applies to production
The tell: someone mentions "I just ran a quick apply from my machine to fix the prod issue" without any audit trail, reviewed plan, or CI record. This is the single most dangerous anti pattern because it bypasses every guardrail simultaneously.
Fix: Make the default path so easy (open a PR, CI does the rest) that the manual path feels harder. Lock down credentials so personal developer credentials don't have write access to production cloud accounts. When a laptop apply happens during an incident, treat it as a learning opportunity to improve the automated path, not as evidence that the automated path should be abandoned.

Pitfall 2: Reviewing the code diff but not the plan output
The tell: a reviewer approves a PR with a comment like "looks good, clean change" without ever linking to or quoting the plan output. The diff looked fine. The plan showed a replacement of the production database instance, which nobody noticed.
Fix: Make the plan output impossible to ignore. Post it as an inline PR comment that the reviewer must scroll past. Add a PR template checklist item: "I have read the plan output and all changes are expected." Train reviewers to be suspicious of any plan they haven't read carefully.

Pitfall 3: No policy gate, so guardrails are tribal
The tell: the security or platform team spends significant time reviewing every PR manually for tagging, encryption, region, and security group rules. The same comments appear repeatedly. Occasionally something slips through.
Fix: Encode the most repetitive, high stakes review checks as automated policies. If the security team makes the same comment on 80% of PRs, that comment belongs in a policy tool, not in a review thread. Start with the top five most repeated findings.

Pitfall 4: One big state file locking the organization
The tell: an apply in one team's service causes another team's PR to fail because state is locked. Or: a corrupted state file puts every team's infrastructure in question simultaneously. Or: returns thousands of resources spanning multiple teams and systems.
Fix: Decompose the monolith. It's painful once; the alternative is painful forever. Identify natural seams, network vs. platform vs. per service, and migrate resources into separate root modules with separate remote backends using combined with import.

Pitfall 5: No tested recovery plan
The tell: when asked "what would you do if this state file were deleted right now?", the answer is uncertainty, "I think we have versioning enabled. I'd probably open a ticket. maybe we'd have to reimport everything." Nobody has actually tried the recovery steps.
Fix: Write the runbook. Book a two hour session with the team to run a simulated state loss in a non production environment. Treat the gaps you find as P1 issues. Repeat the test annually or after significant infrastructure changes.

Pitfall 6: Assuming the tool enforces discipline that's actually a team rule
The tell: someone argues that Terraform itself prevents bad practices, that the state file is the guardrail, that CI enforces everything. Then someone bypasses CI by applying directly. Or someone finds that the state locking doesn't actually lock their specific backend configuration because it was set up incorrectly.
Fix: Distinguish clearly between what Terraform enforces mechanically and what the team holds as a discipline. Be honest that most of the operating model described in this lesson is the second kind. Write it down. Onboard new engineers to it explicitly. Review it when something goes wrong.

Terms used.
Code review: The process of a human reading a proposed change before it is merged and applied; in IaC, this must include reading the plan output, not just the code diff.
CI (continuous integration): An automated system that runs checks (including, tests, and policy checks) on every proposed change, providing a consistent and auditable execution environment.
Plan artifact: The output of, and optionally the saved plan file produced by, which represents exactly what Terraform intends to do; the document that reviewers should read and that automated applies should execute.
Gated apply: An automated apply that is triggered by an approved event (a merge, a tag) and blocked until that event occurs and any required checks pass; contrasted with ad hoc manual applies from a developer's machine.
Controlled credentials: Cloud provider credentials (service account keys, IAM roles, managed identities) that are scoped to minimum required permissions, stored securely in CI secrets, rotated on a schedule, and auditable, never personal developer credentials.
No click ops: The discipline of making all infrastructure changes through Terraform and version controlled code rather than through the cloud console, CLI, or any other out of band mechanism; violations become drift.
Policy as code: Automated rules expressed in a policy tool that run against the plan output before apply and block the apply if any rule is violated; used to enforce tagging, security, cost, and compliance requirements at scale.
Guardrails: Constraints on what infrastructure changes are allowed; can be automated (policy as code checks) or organizational (team disciplines like no click ops); the distinction between the two matters for understanding which can fail silently.
Blast radius: The scope of infrastructure that can be damaged or disrupted if an apply goes wrong or a state file is lost; bounded by decomposing state into smaller root modules.
State recovery: The process of restoring a lost or corrupted Terraform state file, either from a versioned backup in the remote backend or by re importing existing resources; should be documented in a written, tested runbook before it is needed.
Transferable principles: The practices from Terraform's operating model, PR gated changes, plan as review artifact, gated automated apply, policy checks, state decomposition, no click ops, that carry to other IaC tools (Pulumi, CloudFormation, CDK) because they are about organizational behavior, not the specific tool.
Pulumi / CloudFormation: IaC tools that are alternatives to Terraform; Pulumi uses general purpose programming languages (TypeScript, Python, Go) to describe infrastructure; CloudFormation uses AWS specific YAML or JSON templates; both share the declarative desired state model and the plan before apply concept, though with different syntax and tooling.

Going deeper.

Read:
The Terraform documentation on CI/CD integration describes patterns for running plan and apply in common CI systems. Read the section on using saved plan files to ensure apply executes exactly the reviewed plan.
Policy as code tooling documentation, look for tools that integrate with the Terraform plan output and can be inserted as a CI step. Understand the difference between advisory (warn but don't block) and mandatory (block on violation) policies.
Your cloud provider's documentation on service accounts and least privilege IAM roles for CI workloads. Understanding what permissions are actually required for a given Terraform root module is the precondition for controlled credentials.

Practice:
Take a small Terraform project (even a toy project from earlier rungs) and wire it into a CI pipeline: plan on PR, apply on merge. Use a remote backend with locking. Observe what happens when you open a PR and read the plan output in the CI logs.
Write three policy rules for your project. Run them against a plan output. Intentionally violate one and confirm the check catches it.
Simulate a state recovery: copy your state file to a backup, delete it from the backend, and walk through restoring it. Note every step that required a decision and add it to a runbook.

Bridge, revisit Rung 1 with this lens:
You started at Rung 1 by learning what IaC is: infrastructure as version controlled text, with an init/plan/apply/destroy loop. Every subsequent rung has added a layer that serves this final operating model. Providers and resources (Rung 2) are the vocabulary. The plan lifecycle (Rung 3) is the safety contract that makes reviewed plan as artifact possible. Variables and outputs (Rung 4) are how modules communicate safely. State (Rung 5) is what makes plan accurate and drift detectable. Remote state and locking (Rung 6) are what make shared environments safe. Modules (Rung 7) are what make code reviewable at the right level of abstraction. Workspaces and composition (Rung 8) are what bound blast radius. Drift, import, and lifecycle (Rung 9) are what handle the gap between intent and reality.

The operating model at Rung 10 is not a new set of techniques layered on top. It is the reason every previous rung exists. Plan before apply is worth having because it is the review artifact. Remote state exists so that the authoritative record of infrastructure is not on one engineer's laptop. Modules exist so that a PR diff is readable. Drift detection exists so that no click ops violations surface quickly. Revisit Rung 1 now and you'll see the entire ladder as a single coherent argument: infrastructure should be managed with the same rigor, auditability, and collaborative discipline as the application code it supports. Terraform is one implementation of that argument. The argument itself is what you carry forward.


Part 15. Debug.

Terraform, Infrastructure as Code: Debugging at Staff Level.
Terraform bugs are rarely in the HCL, they live in the gap between three sources of truth (your code, the state file, and the real cloud) and in the fact that apply mutates the world. This is the playbook for cornering them without making it worse.

Debugging Terraform is unlike debugging application code in one decisive way: the thing you're debugging can change infrastructure while you poke at it, and the failure is almost never a single system misbehaving, it's a disagreement between systems. Hold that frame and most Terraform mysteries resolve into a simple question: which of my three sources of truth is lying? This guide assumes the mechanics from the concepts ladder and the instruments in tools.

How this layer fails.

Terraform has its own characteristic failure modes. Naming them is half the cure, because each points at a different one of the three sources of truth.
State/reality divergence (drift). Someone made a console hotfix, another tool touched a resource, or a provider changed a default. Reality no longer matches state, and it surfaces as a plan diff you didn't author. This is the single most common Terraform failure and the root of many others.
State/config address mismatch. You renamed a resource, moved it into a module, or restructured, the address changed, but state still holds the old address. Terraform reads this as "the old thing is gone, make a new one," and quietly plans a destroy and recreate of a live resource.
Unintended replacement. You changed an argument that turns out to be immutable, so Terraform's only path to your desired state is, destroy and recreate. On a database or a stateful resource, that's data loss dressed up as a routine change.
count/for each renumbering. A collection built with count is positional; remove or reorder an element and every index after it shifts, so Terraform destroys and recreates resources you never meant to touch. The keyed vs positional distinction is a whole class of self inflicted outage.
Provider side eventual consistency and races. You create a resource and immediately reference it, but the platform's API hasn't made it consistent yet, or a dependency Terraform inferred wrong applies out of order. Intermittent "not found" / "not ready" errors on apply, often non reproducible.
Stuck locks. A crashed or interrupted apply leaves the backend lock held, and now every apply across the team fails fast with "state locked." The infrastructure is fine; the coordination layer is wedged.
Corrupted or lost state. A half written state after a crash, a hand edit gone wrong, a deleted state file. Terraform now has no map, or a wrong one, and a plan against it can propose to recreate the entire estate.
Partial applies. An apply that failed halfway leaves some resources created and some not, with state reflecting only what finished. The next plan starts from an inconsistent middle, and fixes that half heal into an even more inconsistent whole.
Provider version and lock file surprises. A provider upgrade changes a default, a validation, or a computed value, and suddenly a config that was a clean no op yesterday has a diff today, with no change to your code.

The triage sequence.

The first fifteen minutes decide whether you converge or thrash. The order is not arbitrary, it goes from cheapest and least destructive to most, and it isolates which source of truth is wrong before you touch anything.
Read the plan, fully, symbols and reasons, not the summary. First move, always. Is the dangerous action a (destroy), a (replacement), or a (in place)? For a replacement, the plan text names the forcing argument. For an unexpected diff, ask immediately: did I write this, or did it appear? A diff you didn't author is drift; a destroy after a refactor is an address mismatch. You often solve the whole thing here, before running anything that changes state.
Separate drift from intent with a refresh only plan. If the diff might be reality moving rather than your code, run. It shows you state vs reality with your code changes held out, cleanly answering "did the world change under me?", which decides whether you're debugging drift or debugging your own change.
Interrogate state. and tell you what Terraform believes it manages and with what recorded attributes. Now you can triangulate: config says X, state says Y, and (from the plan's refresh or the console) reality says Z. The disagreement names the culprit. This is where address mismatches become obvious, the old address still sitting in state next to your renamed one.
If a provider is erroring opaquely, go to the logs. (TRACE if needed) to a file, then find the request/response pair for the failing resource. Read the actual API status. Don't theorize about the surfaced message; it's a lossy summary.
Only now consider mutating anything. By this point you know which layer is lying. If it's the state map, /moved block. If it's drift, codify or revert. If it's a lock, verify then. You never reach for a state mutating fix until steps 1, 4 have named the target.

The reason for this order: steps 1, 4 are all read only. You gather complete evidence before you touch a system that changes the world. Reversing the order, mutating first, understanding second, is how a small drift becomes a destroyed database.

Localizing the fault.

Terraform gives you natural seams to cut the search space in half.
Refresh only vs. full plan splits code from reality. Run both. If the refresh only plan is empty but the full plan has a diff, the change is yours, it's in the config you edited. If the refresh only plan itself shows a diff, the change is the world's, it's drift. One comparison halves the problem: your code, or reality.
Config vs. state vs. reality, three way. For any suspect resource, put the three side by side: your HCL, output, and what the cloud console (or TF LOG API response) reports. Two of the three will agree and one will be the outlier. The outlier is your bug, and which one it is tells you the fix: outlier config becomes edit code; outlier state becomes state surgery or import; outlier reality becomes drift, codify or revert.
Bisect the change set with the plan diff, not by deleting code. When a plan is huge and wrong, don't comment out resources at random, read the plan's grouping. A replacement cascade almost always has one root cause resource whose change forces everything downstream; find the topmost and the rest usually falls out of it. on the derived expressions (the for each keys, the locals feeding the forcing argument) confirms the root.
Bisect provider behavior by version. If a config that was clean is suddenly diffing with no code change, the variable is the provider version. Pin back to the previous version (the lock file records what it was) and plan again. Clean plan at the old version, diff at the new one, isolates it to a provider change, now you read that provider's changelog for the altered default or validation.
Shrink blast radius to shrink the search. If your state is one monolith, everything is entangled and every plan is noisy. The composition discipline (Rung 8), layers with separate state, is also a debugging tool: a fault in the app layer can't be caused by the network layer if they don't share state, so you've pre partitioned the search space before the bug ever happens.
as a probe, not a cure. You can to see one resource's diff in isolation and confirm a hypothesis about that resource. Useful for narrowing. But applying with to "fix" the problem leaves the rest of the graph un reconciled, it's a diagnostic scalpel, not a treatment.

The hard bugs.

Every domain has its nightmares. Terraform's classics:
The phantom replacement (state address drift). You refactored, renamed a resource, wrapped it in a module, and the plan calmly proposes to destroy your production database and build a new empty one. The bug is that Terraform tracks by address, and the address changed; it has no idea the old and new are the same thing. How you corner it: recognize it by shape, a simultaneous destroy of an old address and create of a new one that are obviously the same resource. Never apply through it. Fix it with a moved block in config (so every environment gets the no op automatically) or if you must, then confirm plan is a clean no op before proceeding.
The for each / count renumber cascade. You removed the second item from a count based list and Terraform wants to destroy and recreate items three through ten. The bug is positional tracking: index 2 became index 1, so every index shifted identity. How you corner it: evaluate the key/index set in before and after your change, the renumbering is visible immediately. The durable fix is migrating from count to for each keyed by a stable identifier, so identity survives collection changes; the immediate fix may be to re align indices, done carefully with a state backup.
The eventual consistency heisenbug. Apply fails intermittently with "resource not found" or "not ready" right after creating something, and re running sometimes works. The bug is that the platform's API is eventually consistent and Terraform queried before the resource was visible, or an inferred dependency ordering is subtly wrong. How you corner it: on a failing run to catch the exact API call and timing, confirm it's a read after write race. The fix is usually an explicit depends on to force correct ordering, or a provider supported readiness/wait behavior, not a sleep, and never "just retry the whole apply and hope."
The provider upgrade silent diff. A config that produced an empty plan now shows changes, and nobody edited it. The bug is a new provider version changing a default, adding a normalization, or computing an attribute differently. How you corner it: it's a prod only feeling bug that's really a version bug, diff the lock file, pin back to the prior provider version, and confirm the diff disappears. Then read the provider changelog, decide whether to accept the new behavior (codify it) or hold the version, and, critically, do it deliberately rather than letting an unpinned upgrade surprise you.
The ignore changes that hid a real problem. You added ignore changes to silence a noisy attribute months ago, and now real, meaningful drift on that attribute is invisible, a security group rule opened up, a config value changed, and no plan will ever show it. How you corner it: when reality and code disagree but plan is stubbornly clean, suspect a lifecycle block suppressing the very attribute in question. Grep the config for ignore changes, temporarily remove it, and refresh plan to see the truth. The lesson is that ignore changes is a debt: it must be narrow and documented, because it's a place where drift goes to hide.

False trails.

Symptoms that reliably send people at the wrong cause:
"Plan wants to destroy prod, the code is broken." Usually it isn't the code; it's a state address mismatch from a refactor. Chasing the HCL wastes time; the fix is in state (moved/), not the config.
"There's a diff, so my configuration changed." Not necessarily. A refresh only plan may show the diff came from reality (drift), not your code. People edit config to "fix" a diff that was actually an out of band change, and now they've codified nothing and confused themselves.
"The apply is hung, so Terraform is broken." More often the provider is waiting on the platform, a resource that takes minutes to provision, a throttled API retrying with backoff. shows the polling. Killing the run to "fix the hang" is how you create the stuck lock and partial apply problems.
"State is locked, so I'll just force unlock." The lock is usually doing its job. Force unlocking without confirming the holder is dead re introduces the exact concurrent write corruption locking exists to prevent. The symptom (locked) is not the disease (a possibly live operation).
"It failed, so I'll re run apply and it'll sort itself out." For an eventual consistency race, maybe. For a partial apply, a re run against inconsistent state can compound the mess. "Run it again" is a hypothesis, not a diagnosis, and an expensive one when apply mutates prod.
"The sensitive value is safe because it's hidden." sensitive only hides from CLI output; the value is plaintext in state, in plan files, and in DEBUG logs. Treating "hidden in output" as "secured" leaks secrets through the artifacts you generate while debugging.

When to stop debugging.

Root cause is a luxury of a stable system. When infrastructure is actively broken, a staff engineer's first duty is to stop the bleeding, and only then find out why.

Stabilize first when: the current state is causing an outage or data loss, or continuing to debug risks a worse mutation than the one you're investigating. Terraform's stabilizers are specific. If a recent apply caused the problem, the fastest safe move is often to revert the change in version control and apply the previous known good configuration, you roll forward to a known state rather than forward fixing blind. If an apply is mid flight and going wrong, you generally let in flight resource operations finish rather than killing them (a kill leaves partial state and a stuck lock); you stop the next step, not the current API call, when you safely can. If the immediate danger is an impending destroy, prevent destroy on the critical resource is a guard rail you can add to stop Terraform from executing the destroy while you sort out the real fix.

The rollback first judgment: if you're staring at a plan that will destroy something stateful and you're not certain why, do not apply to find out. Stabilize by refusing the change, revert to the config that produced a clean plan, and move the debugging to a copy or a lower environment where a wrong guess is cheap. The cost asymmetry is the whole point: a wrong apply against prod can be unrecoverable, while an hour spent understanding is always recoverable.

Preserve evidence while you stabilize: the mistake is to stabilize in a way that erases the clues. Before any state surgery or rollback, pull a copy of the current state to a timestamped file, that's your forensic snapshot of what Terraform believed at the moment of failure. Capture the failing plan output and, if a provider was involved, the TF LOG trace to a file. Note the provider versions from the lock file. Because state, plan files, and debug logs contain plaintext secrets, store these snapshots somewhere access controlled, but do store them, because the post incident question "what did state look like before we touched it?" is unanswerable if you overwrote the only copy while firefighting.

The staff instinct: separate the two jobs. Job one is make it safe, rollback, guard, or let it finish. Job two is make it understood, and that job runs on preserved evidence, off the critical path, where being wrong costs nothing.

See also.
Tools, the instruments this playbook reaches for
Concepts ladder, the ten rungs, especially state, remote state and locking, and drift, import, and reconciling reality
Incident response, stabilize first, preserve evidence discipline generalized
SRE and reliability engineering, blast radius, recovery, and change safety
AWS, the platform whose eventual consistency causes half these races


Part 16. Tools.

Terraform, Infrastructure as Code: Tools.
The staff engineer's instrument panel for Terraform: not the tutorial commands, but the ones you reach for when a plan looks wrong, state disagrees with reality, and prod is on the line.

Every one of these instruments answers a question. The junior mistake is to run commands and read the output; the staff move is to know which question you're asking before you type, so the answer actually narrows things down. This guide assumes the mechanics from the concepts ladder, plan/apply/destroy, state, backends, drift, and shows you how to hold those mechanics like tools rather than recite them like trivia.

The toolbox at a glance.

Core tools, deeply., the instrument you'll live inside.

What it is: a dry run that refreshes real world state, diffs it against your configuration and the recorded state, and prints its intended actions.

How a staff engineer actually uses it: not as a checkbox before apply, but as the single richest diagnostic Terraform has. The tutorial reads the summary line ("2 to add, 1 to change"). You read the symbols and the reasons: a you didn't author means someone changed reality out of band (drift); a replacement means an argument you touched is immutable and something is about to be destroyed and recreated, potentially with downtime or data loss. When a plan surprises you, you don't apply and see; you stop and ask why the plan thinks this. Nine times out of ten the surprise is drift or a stale state entry, not your code. A staff engineer also treats a non empty plan right after a clean apply as a bug to investigate, usually a provider that keeps normalizing a value, or an ignore changes you should have added, because a config that never converges to an empty plan is a config nobody can trust.

One power move: run plan with. It returns 0 for no changes, 2 for changes present, 1 for error, which turns "is there drift?" into a scriptable question you can run on a schedule and alert on. A nightly detailed exitcode plan across your estate is a drift alarm that costs almost nothing.

Blind spot: a plan is only as honest as the refresh, and the refresh only sees resources already in state. A resource created by hand that Terraform doesn't know about is invisible, plan will never mention it. Plan also can't predict values that the provider computes at apply time; those show as, and a plan that looks clean can still surprise you when a computed value forces downstream changes on apply.

Saved plans, turning review into a contract.

What it is: writes the exact planned actions to disk; executes precisely those, with no re plan.

How a staff engineer actually uses it: to close the race between "what I reviewed" and "what ran." Between an interactive plan and an interactive apply, reality can move, someone else applies, a resource changes, and the apply silently re plans against the new reality. For anything that matters, you break that: plan to a file, the file is the artifact a human or CI approves, and the apply consumes the file. In a pipeline, the saved plan is the thing that travels from the PR check to the gated apply job, so the approval and the execution are provably the same change.

One power move: render the saved plan as JSON  and feed it to a policy engine (Conftest/OPA, or Sentinel) so machine review runs on the exact bytes that will apply, not on the source, which can diverge from the resolved plan.

Blind spot: a saved plan goes stale and can be rejected at apply if the lineage/serial of state has moved on; that's a feature (it refuses to apply a plan built against a different reality), but it means saved plans are short lived. They also can contain sensitive values in plaintext, so a plan file is a secret, treat it like one.

subcommands, surgery on the ledger.

What it is: enumerates managed addresses; dumps one resource's recorded attributes; relocates an address without touching the real resource; makes Terraform forget a resource without deleting it; /push move the whole state blob.

How a staff engineer actually uses it: state commands are how you fix the map when the map is wrong, without letting Terraform "fix" reality by destroying things. The defining skill is knowing that a rename in your code is, to Terraform, a destroy of the old address and create of the new one, unless you tell state otherwise. So when you refactor aws instance.web into a module, or rename it, you the address so the next plan is a clean no op instead of a destroy and recreate of a live server. is the setup for re homing a resource: forget it here, import it there. And is your reality check when a plan is nonsense, you look at what Terraform recorded versus what your config says versus what the cloud actually holds, and the disagreement tells you which of the three is lying.

One power move: prefer a moved block in configuration over an imperative whenever you can. A moved block records the rename in code, so every consumer of the module gets the no op refactor automatically on their next plan, you don't have to run a manual state surgery in every environment and hope nobody forgets one.

Blind spot: state commands mutate the source of truth and most of them have no dry run, a fat fingered on the wrong address orphans a real resource silently, and a bad can point an address at the wrong ID. They tell you nothing about whether the real resource matches; they only edit the ledger. Always pull a backup of state before surgery.

/ import blocks, adopting reality.

What it is: binds an existing real world resource (by its platform ID) to a Terraform address so Terraform starts managing it. The classic form is the command; the modern, reproducible form is a config driven import block that runs as part of plan/apply.

How a staff engineer actually uses it: as the standard cure for the click ops legacy every team inherits, and as the recovery path when a resource falls out of state. The real work isn't the import itself, it's reconstructing configuration that matches the imported resource until plan is a clean no op. You import, plan, read the diff (which now shows you every attribute your config gets wrong), fix the config, and repeat until plan is empty. That loop is also the best documentation you'll ever get of what the resource actually is.

One power move: use config driven import blocks and pair them with the provider's plan output that can generate configuration for imported resources, you get a scaffolt of matching HCL instead of hand transcribing dozens of attributes, then you clean it up. It makes bulk adoption of a legacy account tractable instead of a week of transcription.

Blind spot: import brings in one resource's current attributes; it knows nothing about dependencies, the reasons behind settings, or resources that logically belong together. Import a load balancer and you have not imported its listeners, target groups, or security groups, you've imported one node of a graph and still owe the rest.

TF LOG and provider logs, X ray of the API layer.

What it is: setting the TF LOG environment variable (levels include TRACE, DEBUG, INFO, WARN, ERROR) makes Terraform and its providers emit detailed logs; TF LOG PATH sends them to a file.

How a staff engineer actually uses it: when a provider error is opaque, a hang, a vague "error creating resource," a permission failure with no detail, you drop to (or TRACE for the firehose) and read the actual API requests and responses the provider exchanged with the platform. That's how you discover it's a throttling 429, an eventual consistency race where the resource isn't queryable yet, a malformed request from a provider bug, or a credential that lacks one specific permission. The message Terraform surfaces is often a lossy summary; the logs are the ground truth.

One power move: capture TRACE to a file with TF LOG PATH on a reproducible failure, then grep for the request/response pair around the failing resource. You're looking for the exact HTTP status and body, that single line usually names the real cause and turns a day of guessing into a five minute fix.

Blind spot: the logs are enormous and unstructured, and TRACE especially will bury you. They tell you what the provider did, not whether your intent was right, a perfectly logged API call can still be the wrong call. And they can contain secrets, so a log file from a failed prod run is sensitive material., the expression REPL.

What it is: an interactive REPL that evaluates Terraform expressions against your configuration and state.

How a staff engineer actually uses it: to stop guessing what an interpolation resolves to. Most "why is this plan weird" moments in modern Terraform are really "my for each map isn't the shape I think," or "this local evaluates to a different type than the argument expects," or "this reference is null because the upstream is." Instead of applying to find out, you open console and evaluate the expression directly, the for each map, the local, the flattened list, and see it. It's the difference between debugging by deployment and debugging by inspection.

One power move: when a for each is destroying and recreating resources you didn't touch, evaluate the key set in console before and after your change. Renumbered or re derived keys are the usual culprit, and seeing the two key sets side by side proves it instantly.

Blind spot: console evaluates expressions but doesn't run a full plan, so it can't tell you about provider side behavior, computed attributes, or replacement logic. It reasons about your config and current state, not about what the API will do.

Choosing under pressure.

When something's wrong, the tool you reach for first determines how fast you converge. The common situations:
"The plan wants to destroy something and I don't know why." Reach for plan read carefully first, is it (replacement forced by an immutable argument) or (destroy)? If it's a replacement, the plan itself names the forcing argument. If Terraform wants to destroy and recreate after a refactor or rename, it's almost certainly an address change, so stop and go to / to confirm the old address is still in state, then fix it with a moved block or, never by applying.
"Plan shows a diff I never wrote." That's drift by definition. Reach for to isolate reality vs state from your code changes, then decide the Rung 9 way: codify (update config to match) or revert (apply to push reality back). Don't let it ride, an ignored diff today is a corrupted mental model tomorrow.
"A provider error I can't parse." Reach for (TRACE if DEBUG isn't enough) straight to a file, and read the raw request/response. Don't theorize about the message; find the actual API status code. Ninety percent of these are permissions, throttling, or eventual consistency races, and the logs say which.
"Everyone's applies are blocked, 'state locked.'" Reach for the backend first, not. Confirm no apply is actually running (check CI, check who holds the lock, the lock info names the operation and host). Only once you've proven the holder is dead do you with the reported lock ID. Force unlocking a live operation is how you turn one stuck run into corrupted state.

The meta rule: match the tool to the layer that's lying. If config is wrong, console and validate. If the state map is wrong, the state subcommands. If reality drifted. If the provider/API is the problem, TF LOG. Naming the layer first is the whole game.

Setup that pays rent.

The incident is not the time to add logging. What a staff engineer instruments before the bad day:
Remote state with locking and versioning, from day two. Not just so the team can share it (Rung 6), but so that when state gets corrupted you can roll back to a prior version. A backend that keeps object versions turns "we lost state" from a catastrophe into a restore. Configure it before you have anything worth losing.
The provider dependency lock file, committed. Terraform records exact provider versions and checksums in. Commit it. It's the difference between "works on my machine" and reproducible builds, and it's your supply chain integrity check, an unexpected provider hash change is a signal, not noise.
A scheduled drift detection plan. A nightly per state, alerting on exit code 2, means you learn about drift on your schedule instead of discovering it mid incident when a plan you needed to be clean is full of someone else's 2 a.m. hotfix. This single cron job prevents a whole category of "surprise diff blocks my urgent change" emergencies.
CI as the only path to apply, with the plan as the review artifact. Wire this before prod exists, because retrofitting "no laptop applies" onto a team that's used to it is a culture fight. validate and fmt as fast pre checks; a saved plan as the reviewed artifact; policy/scan tools (tfsec/checkov for security, Conftest/OPA or Sentinel for policy, Infracost for cost) as gates before apply. Guardrails that run automatically are guardrails; guardrails that live in a runbook are folklore.
State backups before surgery, as a reflex. Before any /rm/push, pull a copy of state to a timestamped file. It costs one command and it's the difference between "undo the surgery" and "reconstruct the ledger by hand."
Sensitive output and secret hygiene wired in early. Remember that sensitive hides values from CLI output but does not encrypt state, secrets live in state, plan files, and DEBUG logs in plaintext. So the encryption at rest and access control on the backend, and the treatment of plan files and log files as secrets, has to be set up before those artifacts exist, not after one leaks.

The through line: every one of these is cheap to set up cold and priceless during an incident. The staff move is doing them when nothing is on fire, so that when something is, your instruments are already pointed at the problem.

See also.
Debugging at staff level, the playbook for when these instruments say something's wrong
Concepts ladder, the ten rungs these tools operate on
Dictionary, every term, defined
AWS, the platform most of these providers talk to
CI/CD pipelines, where gated, automated apply actually lives
Secrets management, because state is full of plaintext secrets


Part 17. Dictionary.

Terraform, Infrastructure as Code, Dictionary.

Every term used across the ten rung ladder, defined in plain English and listed roughly alphabetically.
Access control: The policy layer that determines which humans or machines are allowed to read or write the state file and run Terraform operations. Because the state file contains sensitive values such as database passwords and resource IDs, access control is a first class security concern rather than an afterthought.
Argument: A key value pair written inside a block that configures a specific property of that block. For example, is an argument inside a provider block. Arguments are the primary way you tell Terraform what you want.
Attribute: A value that a resource exposes after it is created or planned, either one you set as an argument or one Terraform receives back from the provider (such as an auto assigned ID or IP address). You reference attributes using dot notation  to wire resources together.
Authoritative state: The principle that Terraform's state file is the single source of truth about what infrastructure Terraform manages. If the state says a resource exists with a particular ID, Terraform trusts that over any cached memory or stale config until a refresh says otherwise.
Backend migration: The process of moving a state file from one backend to another, for example, from local disk to an S3 bucket, by reconfiguring the backend block and running. Done correctly, the state data is preserved and no resources are recreated.
Blast radius: The maximum scope of damage that can result from a single. A large, monolithic configuration that manages hundreds of resources in one state file has a large blast radius; splitting infrastructure into smaller, independently managed stacks reduces it.
Block: The fundamental structural unit in HCL. A block has a type keyword, optional labels, and a body enclosed in curly braces. resource, variable, output, provider, and module are all block types.
Cached attributes: Values that Terraform stores in the state file the last time it successfully applied. These let Terraform compute a plan without calling the provider API for every attribute, but they can become stale if something changes out of band.
Child module: Any module that is called by another module. From the child's perspective it receives inputs via variables, does its work, and exposes results via outputs, it has no knowledge of where it is called from.
CI (continuous integration): An automated pipeline that runs on every pull request or merge. In a Terraform workflow, CI typically runs, and, and posts the plan output as a pull request comment so reviewers can see exactly what will change before approving.
CLI workspace: A named slot inside a single backend that holds its own state file. Running creates a separate state for the staging environment without duplicating configuration files. Not to be confused with Terraform Cloud workspaces, which are a broader concept.
Code review: The practice of having at least one other engineer read and approve a Terraform change before it is applied. In IaC, code review is the primary gate for catching accidental deletions, blast radius violations, and policy breaches before they reach production.
Codify: To take infrastructure that was created manually (through a cloud console or CLI) and write equivalent Terraform configuration for it, then import the real resource into state so Terraform can manage it going forward.
Composition: The architectural pattern of breaking a large Terraform footprint into multiple smaller root modules (layers) that each own a distinct slice of infrastructure and share outputs through terraform remote state data sources or similar mechanisms. Composition bounds blast radius and enables independent deployment cadences.
Concurrent apply: Two or more operations running against the same state at the same time. Without state locking, concurrent applies can corrupt state by racing to write conflicting updates; remote backends with locking prevent this.
count: A meta argument on a resource or module block that accepts a whole number. Terraform creates that many instances, addressed by index (.). Simple but brittle when items are inserted or removed because indexes shift.
create before destroy: A lifecycle argument that reverses the default replacement order: Terraform creates the new resource first, then destroys the old one. Useful for resources like load balancer target groups where a brief overlap is safer than a gap.
Create: The plan action that represents a new resource being provisioned. Shown as in plan output. A create action adds a new entry to state and calls the provider's create API.
Declarative: A style of describing infrastructure by stating the desired end state rather than the sequence of steps to reach it. You write "I want a bucket with these properties" and Terraform figures out the API calls. Contrast with imperative.
Default: The fallback value a variable takes when the caller does not supply one. A variable with a default is optional; a variable without one is required and will cause to error or prompt if not provided.
depends on: An explicit meta argument that forces Terraform to wait for one resource or module to finish before acting on another, even when no attribute reference creates an implicit dependency. Use sparingly, implicit dependencies are preferred because they are self documenting.
Directory per environment: A layout strategy where, and each contain their own root module with their own state. Provides strong isolation at the cost of some duplication; compared to CLI workspaces, it is harder to drift on structure but easier to manage large config differences between environments.
Divergence: See Drift.
Drift: A discrepancy between what the state file (and configuration) says should exist and what is actually running in the cloud. Drift happens when someone makes a manual change outside Terraform. Running detects drift because it refreshes real resource state and diffs it against config.
Encryption at rest: The practice of storing the state file in an encrypted form on disk or in cloud storage so that sensitive values (passwords, keys) are not readable by anyone with raw filesystem or bucket access. Most remote backends support encryption at rest; local state does not encrypt by default.
Environment isolation: The guarantee that an apply in one environment (dev) cannot modify, read, or accidentally destroy infrastructure in another (prod). Isolation can be achieved through separate state files, separate cloud accounts, or separate IAM roles, and is a key goal of multi environment architecture.
Environment variable (TF VAR ): A shell environment variable prefixed with TF VAR that sets the value of the Terraform input variable with the matching name. For example, sets the region variable. This is the standard way CI pipelines inject secrets without writing them to files.
for each: A meta argument on a resource or module block that accepts a map or set. Terraform creates one instance per key, addressed by key. More stable than count because adding or removing items does not shift the addresses of unrelated instances.
ForceNew: A provider level annotation on a resource attribute indicating that any change to that attribute requires destroying the existing resource and creating a new one. Terraform surfaces this as a replacement action in the plan. You cannot override ForceNew through configuration; it is determined by the provider author.
Gated apply: An apply that can only proceed after an explicit human or automated approval of the plan. In CI systems this is typically implemented as a required status check or a manual approval step that uses the saved plan file so the approved diff matches what actually runs.
Git ref / version pin: A pointer to a specific commit, tag, or branch in a Git repository used as a module source. Pinning to a tag  gives reproducible builds; using a branch  tracks the latest but risks unexpected changes. Version pins are the module equivalent of provider version constraints.
Guardrails: Automated checks, implemented as policy rules, CI steps, or provider level constraints, that prevent Terraform from making changes that violate organizational standards. Examples include blocking internet exposed S3 buckets or requiring encryption on all storage volumes.
HCL (HashiCorp Configuration Language): The human readable configuration language Terraform uses. HCL blends JSON like structure with expressions, references, and built in functions. It is designed to be writable by hand, diffable in version control, and parseable by tools.
Implicit dependency: A dependency between two resources that Terraform infers automatically because one resource's argument references another resource's attribute. Terraform uses these references to build the dependency graph and determine the correct order of operations without you needing to specify depends on.
Imperative: A style of infrastructure management where you write step by step instructions ("call CreateBucket, then call PutBucketPolicy"). Imperative tools require you to reason about current state and desired transitions; declarative tools like Terraform handle that reasoning for you.
Import block: A declarative way (introduced in Terraform 1.5) to bring an existing real world resource under Terraform management by writing an import block in configuration and running /apply. It replaces the older command for most use cases.
Index churn / renumbering: The problem that occurs with count based resources when an item is removed from the middle of a list: every resource after it gets a new index, causing Terraform to plan unnecessary destroy and recreate operations. for each avoids this by using stable string keys.
Infrastructure as Code (IaC): The practice of managing and provisioning infrastructure, servers, databases, networks, DNS records, through machine readable configuration files stored in version control, rather than through manual processes or one off scripts. IaC makes infrastructure auditable, repeatable, and reviewable.
Input variable: A typed parameter declared with a variable block that allows callers to pass values into a root module or child module. Variables are the primary mechanism for making configurations reusable and environment specific without duplicating code.
Layer: A self contained Terraform root module that manages one logical concern (networking, databases, application servers) and publishes its outputs for other layers to consume. Layered architecture limits blast radius and allows teams to own and deploy their layer independently.
lifecycle: A special nested block inside a resource block that controls how Terraform creates, updates, and destroys that resource. The four recognized arguments are create before destroy, prevent destroy, ignore changes, and replace triggered by.
Locals: Named intermediate values declared in a locals block that are derived from variables, resource attributes, or expressions. Locals reduce repetition and make configuration easier to read, but unlike variables they cannot be overridden by the caller.
Lock: A short lived claim that a remote backend grants to the Terraform process that is actively running a plan or apply. The lock prevents other processes from writing to the same state file concurrently. It is released automatically when the operation completes.
Meta argument: An argument recognized by Terraform itself rather than by a specific provider, count, for each, depends on, provider, and lifecycle are the core meta arguments. Meta arguments control how Terraform manages a resource at the framework level.
Module: A reusable, self contained collection of Terraform configuration files in a directory. Modules accept inputs via variables and produce outputs. They are the primary unit of abstraction and code reuse in Terraform.
Module registry: A versioned catalog of published modules, the most well known being the public Terraform Registry at registry.terraform.io. Modules sourced from a registry can be pinned to a specific version string, enabling reproducible and auditable infrastructure.
Module source: The string in a module block's source argument that tells Terraform where to find the module's files, a registry path, a local filesystem path, a Git URL, or other supported schemes.
Monolithic state: A design where a single state file tracks all resources for a large system or all environments. Monolithic state increases blast radius, slows plans (more API calls), and creates contention among teams. Breaking it up is a common scaling step.
No click ops: The discipline of never making manual changes to infrastructure through a cloud console or CLI when that infrastructure is managed by Terraform. Click ops causes drift and undermines the reliability of plan output as a prediction of what will change.
null resource / terraform data: Placeholder resources that hold no real infrastructure but allow you to attach provisioner blocks, trigger re runs via triggers, or sequence side effects in the Terraform graph. terraform data is the current, provider free successor to the older null resource.
Out of band change: Any modification to a managed resource made outside Terraform, through a cloud console, CLI, or another automation tool. Out of band changes cause drift and may be silently overwritten, preserved, or flagged on the next apply depending on the resource and lifecycle settings.
Output: A value declared with an output block that Terraform prints after a successful apply and stores in state. Root module outputs are visible to operators; child module outputs can be referenced by the parent module; remote state outputs can be consumed by other root modules.
Plan artifact: The binary file produced by. It records the exact set of changes Terraform will make. Passing this file to guarantees the apply executes precisely the reviewed plan, preventing surprises from configuration or state changes between plan and apply time.
Policy as code: The practice of encoding organizational rules about infrastructure, "no public S3 buckets", "all VMs must have a cost center tag", as machine executable policy definitions. Tools like OPA (Open Policy Agent) and Sentinel evaluate these rules against the Terraform plan and block non compliant applies.
prevent destroy: A lifecycle argument that causes to error if any configuration change would result in destroying the annotated resource. A safety net for stateful resources like databases where accidental deletion would be catastrophic.
Provider: A plugin that teaches Terraform how to manage a family of resources, AWS, Azure, GitHub, Datadog, etc. Providers authenticate to an API, translate resource declarations into API calls, and return the real world attributes back to Terraform.
Provider lock file: The file that Terraform writes when you run. It records the exact version and cryptographic hash of each provider downloaded, ensuring every teammate and every CI run uses the same provider binary. Commit this file to version control.
Pulumi / CloudFormation: Alternative IaC tools that solve the same broad problem as Terraform. Pulumi uses general purpose programming languages (TypeScript, Python, Go) instead of a DSL; AWS CloudFormation is AWS native and uses JSON or YAML. Core IaC principles, declarative desired state, drift detection, review gated changes, transfer across all three tools.
Real resource ID: The identifier assigned by the cloud provider to a resource after it is created, an AWS ARN, a GCP resource name, an Azure resource ID. Terraform stores this ID in state so it can find and manage the resource on future operations.
Refactor: In Terraform, a structural change to configuration that does not change real infrastructure, renaming a resource block, moving a resource into a module, splitting a file, but which would cause Terraform to destroy and recreate resources if state is not updated to match. Use or moved blocks to refactor safely.
Refresh: The step at the start of where Terraform calls the provider API to fetch the current real world state of each resource in state. The result is compared to the configuration to compute the diff. You can skip refresh with but risk planning against stale data.
Remote backend: A backend configuration that stores state remotely, in an S3 bucket, a GCS bucket, Terraform Cloud, or similar, rather than on the local filesystem. Remote backends enable state sharing, locking, encryption, and access control for teams.
Replacement: A plan action where Terraform must destroy an existing resource and create a new one to satisfy a configuration change. Shown as in plan output. Replacement is triggered when a changed attribute is annotated ForceNew by the provider.
required providers: A block inside that declares which providers a configuration needs, along with their source addresses and version constraints. It is the authoritative list of provider dependencies for the module.
Resource: The fundamental building block of Terraform configuration, a declaration of a single piece of managed infrastructure, such as an EC2 instance, an S3 bucket, or a DNS record. Each resource has a type, a name, and a set of arguments.
Resource address: The unique identifier Terraform uses internally to refer to a resource instance, for example aws instance.web or. Addresses appear in plan output, state commands, and flags.
Revert: To restore infrastructure to a previously known good state after a bad apply. In Terraform, revert means changing the configuration back to the earlier definition and applying again, there is no built in undo button, which is why saved plan files, code review, and version control are important.
Root module: The directory from which you run and. All files in that directory form the root module. It is the entry point of a Terraform execution and calls zero or more child modules.
Saved plan ( out): See Plan artifact.
Sensitive: A variable or output argument that tells Terraform to redact the value in CLI output and plan display. Sensitive does not encrypt the value in state, it is stored in plaintext there, and does not prevent it from being used in resource arguments.
State file: The JSON file (typically terraform.tfstate) where Terraform records the mapping between your configuration's resource addresses and the real world resource IDs and attributes. The state file is what allows Terraform to know what already exists and what needs to change.
State locking: See Lock.
State recovery: The process of restoring or repairing a state file after corruption, accidental deletion, or a failed operation. Best practice is to keep versioned backups of state (most remote backends provide this automatically) so recovery means restoring a previous version rather than reverse engineering reality.
Stuck lock: A lock that was not released because the Terraform process that held it crashed or was killed. A stuck lock prevents all future plans and applies. You can remove it with after verifying no other apply is actually running.
terraform apply: The command that executes the changes described in a plan, calling provider APIs to create, update, or destroy resources, and updating the state file with the results. If run without a saved plan file, it implicitly runs a plan first and asks for confirmation.
terraform destroy: The command that plans and applies the destruction of all resources tracked in the current state. Equivalent to removing all resources from configuration and running apply. Used for tearing down ephemeral environments; dangerous in production.
terraform import: The older CLI command for bringing an existing real resource under Terraform management by providing a resource address and a provider specific resource ID. It writes the resource ID into state but does not generate configuration; you must write the matching config yourself. Largely superseded by the declarative import block.
terraform init: The command that prepares a working directory: downloads the providers declared in required providers, initializes the backend, and installs any modules. Must be run before plan or apply in a fresh directory or after changing provider/backend configuration.
terraform plan: The command that computes and displays what changes Terraform would make to reach the desired state without making any actual changes. The plan output is the primary communication artifact between infrastructure authors and reviewers.
terraform state list: A command that prints the resource addresses of every resource instance tracked in the current state file. Useful for getting a quick inventory or for finding the exact address to pass to other state subcommands.
terraform state mv: A command that renames a resource address in the state file without touching real infrastructure. Used to reconcile state after refactoring configuration, renaming a resource block or moving one into a module, so Terraform does not plan a destroy and recreate.
terraform state rm: A command that removes a resource entry from the state file without destroying the real resource. After removal, Terraform no longer manages that resource; subsequent plans will not reference it. Used to hand off a resource to manual management or to another configuration.
terraform state show: A command that prints the full set of cached attributes for a single resource instance. Useful for inspecting what Terraform knows about a resource without querying the provider API.
terraform remote state: A data source that reads the outputs of another root module's remote state. This is the standard way for one Terraform stack to consume the stable IDs published by another, for example, an application stack reading the VPC ID produced by a networking stack.
tfvars: Files with a or extension that supply variable values. Terraform automatically loads terraform.tfvars and any files; other files must be passed with. A common pattern is one tfvars file per environment.
Transferable principles: The insight that core IaC disciplines, declarative desired state, plan before apply, review gates, drift detection, policy as code, are tool agnostic. Engineers who internalize them in Terraform can apply the same mental model when working with Pulumi, CloudFormation, or future tools.
Type constraint: The type argument in a variable declaration that restricts what kind of value the variable can accept, string, number, bool, etc. Type constraints catch caller mistakes early, at plan time, rather than in obscure provider errors.
Update in place: A plan action where Terraform can change a resource's configuration by calling the provider's update API without destroying and recreating the resource. Shown as in plan output. The most benign kind of change.
Validation: A custom validation block inside a variable declaration that defines a condition and error message. Validation runs before the plan proceeds and gives callers immediate, human readable feedback when they pass an invalid value.
Variable precedence: The order in which Terraform resolves competing sources of a variable's value, from lowest to highest: default in the variable block, terraform.tfvars, (alphabetical), flags (in order), flags, and TF VAR environment variables. Later sources override earlier ones.
Version constraint: A string expression in required providers (or a module version argument) that restricts which versions of a provider or module are acceptable, for example. Constraints let you accept patch releases automatically while blocking breaking major version upgrades.
