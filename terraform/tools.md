---
title: "Terraform — Infrastructure as Code: Tools"
tags: [terraform, infrastructure-as-code, iac, devops, study-guide, tools]
---

# Terraform — Infrastructure as Code: Tools

> The staff engineer's instrument panel for Terraform: not the tutorial commands, but the ones you reach for when a plan looks wrong, state disagrees with reality, and prod is on the line.

Every one of these instruments answers a *question*. The junior mistake is to run commands and read the output; the staff move is to know which question you're asking before you type, so the answer actually narrows things down. This guide assumes the mechanics from the [concepts ladder](./concepts.md) — `plan`/`apply`/`destroy`, state, backends, drift — and shows you how to hold those mechanics like tools rather than recite them like trivia.

---

## The toolbox at a glance

| Tool | What question it answers | When to reach for it |
|------|--------------------------|----------------------|
| `terraform plan` (read it, don't skim it) | "What will change, and did anything drift since last time?" | Before every apply, always; and as your primary drift detector |
| Saved plans (`plan -out` → `apply <file>`) | "Will what I reviewed be exactly what runs?" | Any apply that matters — CI, prod, anything with a replacement in it |
| `terraform state list` / `show` | "What does Terraform *think* it manages, and with what attributes?" | When a diff makes no sense and you suspect state, not config |
| `terraform state mv` / `rm` | "How do I fix the state map without destroying real resources?" | Refactors that rename addresses; adopting or ejecting resources |
| `terraform import` / import blocks | "How do I bring a click-created resource under management?" | Every time you inherit click-ops or a resource fell out of state |
| `plan -refresh-only` / `apply -refresh-only` | "Has reality drifted, independent of my code changes?" | Isolating drift from intended change; reconciling state after out-of-band edits |
| `TF_LOG` (TRACE/DEBUG) + provider logs | "What API call is the provider actually making, and what did it get back?" | Opaque provider errors, hangs, 'unexpected' 4xx/5xx from the platform |
| `terraform console` | "What does this expression / interpolation actually evaluate to?" | Debugging `for_each` keys, complex locals, type mismatches |
| `terraform validate` / `fmt` | "Is this syntactically and structurally sound before I even plan?" | Pre-commit, CI gate — cheap, fast, catches the dumb stuff |
| `force-unlock` | "How do I clear a lock left by a dead run — safely?" | A crashed/interrupted apply left the backend lock held |
| `state pull` / `show -json` / `plan -json` | "How do I get machine-readable truth for scripting or audit?" | Automation, policy checks, diffing state, incident forensics |
| Policy/scan tools (tfsec, checkov, Conftest/OPA, Sentinel, Infracost) | "Is this change safe, compliant, and affordable *before* apply?" | The CI gate on every PR at org scale (Rung 10) |
| `-target` | "How do I act on a subset when the graph is wedged?" | Surgical recovery only — never the normal workflow |

---

## Core tools, deeply

### `terraform plan` — the instrument you'll live inside

**What it is:** a dry run that refreshes real-world state, diffs it against your configuration and the recorded state, and prints its intended actions.

**How a staff engineer actually uses it:** not as a checkbox before apply, but as the single richest diagnostic Terraform has. The tutorial reads the summary line ("2 to add, 1 to change"). You read the *symbols and the reasons*: a `~` you didn't author means someone changed reality out of band (drift); a `-/+` replacement means an argument you touched is immutable and something is about to be destroyed and recreated — potentially with downtime or data loss. When a plan surprises you, you don't apply and see; you stop and ask *why the plan thinks this*. Nine times out of ten the surprise is drift or a stale state entry, not your code. A staff engineer also treats a *non-empty plan right after a clean apply* as a bug to investigate — usually a provider that keeps normalizing a value, or an `ignore_changes` you should have added — because a config that never converges to an empty plan is a config nobody can trust.

**One power move:** run `plan` with `-detailed-exitcode`. It returns 0 for no changes, 2 for changes present, 1 for error — which turns "is there drift?" into a scriptable question you can run on a schedule and alert on. A nightly detailed-exitcode plan across your estate is a drift alarm that costs almost nothing.

**Blind spot:** a plan is only as honest as the refresh, and the refresh only sees resources *already in state*. A resource created by hand that Terraform doesn't know about is invisible — plan will never mention it. Plan also can't predict values that the provider computes at apply time; those show as `(known after apply)`, and a plan that looks clean can still surprise you when a computed value forces downstream changes on apply.

### Saved plans — turning review into a contract

**What it is:** `terraform plan -out=<file>` writes the exact planned actions to disk; `terraform apply <file>` executes precisely those, with no re-plan.

**How a staff engineer actually uses it:** to close the race between "what I reviewed" and "what ran." Between an interactive `plan` and an interactive `apply`, reality can move — someone else applies, a resource changes — and the apply silently re-plans against the new reality. For anything that matters, you break that: plan to a file, the file is the artifact a human or CI approves, and the apply consumes the file. In a pipeline, the saved plan is the thing that travels from the PR check to the gated apply job, so the approval and the execution are provably the same change.

**One power move:** render the saved plan as JSON (`terraform show -json <planfile>`) and feed it to a policy engine (Conftest/OPA, or Sentinel) so machine review runs on the *exact* bytes that will apply — not on the source, which can diverge from the resolved plan.

**Blind spot:** a saved plan goes stale and can be rejected at apply if the lineage/serial of state has moved on; that's a feature (it refuses to apply a plan built against a different reality), but it means saved plans are short-lived. They also can contain sensitive values in plaintext, so a plan file is a secret — treat it like one.

### `terraform state` subcommands — surgery on the ledger

**What it is:** `state list` enumerates managed addresses; `state show <addr>` dumps one resource's recorded attributes; `state mv` relocates an address without touching the real resource; `state rm` makes Terraform *forget* a resource without deleting it; `state pull`/`push` move the whole state blob.

**How a staff engineer actually uses it:** state commands are how you fix the *map* when the map is wrong, without letting Terraform "fix" reality by destroying things. The defining skill is knowing that a rename in your code is, to Terraform, a *destroy of the old address and create of the new one* — unless you tell state otherwise. So when you refactor `aws_instance.web` into a module, or rename it, you `state mv` the address so the next plan is a clean no-op instead of a destroy-and-recreate of a live server. `state rm` is the setup for re-homing a resource: forget it here, import it there. And `state show` is your reality check when a plan is nonsense — you look at what Terraform *recorded* versus what your config says versus what the cloud actually holds, and the disagreement tells you which of the three is lying.

**One power move:** prefer a `moved` block in configuration over an imperative `state mv` whenever you can. A `moved` block records the rename *in code*, so every consumer of the module gets the no-op refactor automatically on their next plan — you don't have to run a manual state surgery in every environment and hope nobody forgets one.

**Blind spot:** state commands mutate the source of truth and most of them have no dry run — a fat-fingered `state rm` on the wrong address orphans a real resource silently, and a bad `state mv` can point an address at the wrong ID. They tell you nothing about whether the *real* resource matches; they only edit the ledger. Always pull a backup of state before surgery.

### `terraform import` / import blocks — adopting reality

**What it is:** binds an existing real-world resource (by its platform ID) to a Terraform address so Terraform starts managing it. The classic form is the `terraform import` command; the modern, reproducible form is a config-driven `import` block that runs as part of plan/apply.

**How a staff engineer actually uses it:** as the standard cure for the click-ops legacy every team inherits, and as the recovery path when a resource falls out of state. The real work isn't the import itself — it's *reconstructing configuration that matches the imported resource until plan is a clean no-op*. You import, plan, read the diff (which now shows you every attribute your config gets wrong), fix the config, and repeat until plan is empty. That loop is also the best documentation you'll ever get of what the resource actually is.

**One power move:** use config-driven `import` blocks and pair them with the provider's plan output that can *generate* configuration for imported resources — you get a scaffolt of matching HCL instead of hand-transcribing dozens of attributes, then you clean it up. It makes bulk adoption of a legacy account tractable instead of a week of transcription.

**Blind spot:** import brings in *one resource's* current attributes; it knows nothing about dependencies, the reasons behind settings, or resources that logically belong together. Import a load balancer and you have not imported its listeners, target groups, or security groups — you've imported one node of a graph and still owe the rest.

### `TF_LOG` and provider logs — X-ray of the API layer

**What it is:** setting the `TF_LOG` environment variable (levels include TRACE, DEBUG, INFO, WARN, ERROR) makes Terraform and its providers emit detailed logs; `TF_LOG_PATH` sends them to a file.

**How a staff engineer actually uses it:** when a provider error is opaque — a hang, a vague "error creating resource," a permission failure with no detail — you drop to `TF_LOG=DEBUG` (or TRACE for the firehose) and read the *actual* API requests and responses the provider exchanged with the platform. That's how you discover it's a throttling 429, an eventual-consistency race where the resource isn't queryable yet, a malformed request from a provider bug, or a credential that lacks one specific permission. The message Terraform surfaces is often a lossy summary; the logs are the ground truth.

**One power move:** capture TRACE to a file with `TF_LOG_PATH` on a reproducible failure, then grep for the request/response pair around the failing resource. You're looking for the exact HTTP status and body — that single line usually names the real cause and turns a day of guessing into a five-minute fix.

**Blind spot:** the logs are enormous and unstructured, and TRACE especially will bury you. They tell you what the provider *did*, not whether your intent was right — a perfectly logged API call can still be the wrong call. And they can contain secrets, so a log file from a failed prod run is sensitive material.

### `terraform console` — the expression REPL

**What it is:** an interactive REPL that evaluates Terraform expressions against your configuration and state.

**How a staff engineer actually uses it:** to stop guessing what an interpolation resolves to. Most "why is this plan weird" moments in modern Terraform are really "my `for_each` map isn't the shape I think," or "this local evaluates to a different type than the argument expects," or "this reference is null because the upstream is `(known after apply)`." Instead of applying to find out, you open `console` and evaluate the expression directly — the `for_each` map, the local, the flattened list — and *see* it. It's the difference between debugging by deployment and debugging by inspection.

**One power move:** when a `for_each` is destroying and recreating resources you didn't touch, evaluate the key set in `console` before and after your change. Renumbered or re-derived keys are the usual culprit, and seeing the two key sets side by side proves it instantly.

**Blind spot:** console evaluates expressions but doesn't run a full plan, so it can't tell you about provider-side behavior, computed attributes, or replacement logic. It reasons about your config and current state, not about what the API will do.

---

## Choosing under pressure

When something's wrong, the tool you reach for *first* determines how fast you converge. The common situations:

- **"The plan wants to destroy something and I don't know why."** Reach for `plan` read carefully first — is it `-/+` (replacement forced by an immutable argument) or `-` (destroy)? If it's a replacement, the plan itself names the forcing argument. If Terraform wants to destroy-and-recreate after a *refactor or rename*, it's almost certainly an address change, so stop and go to `state list` / `state show` to confirm the old address is still in state — then fix it with a `moved` block or `state mv`, never by applying.

- **"Plan shows a diff I never wrote."** That's drift by definition. Reach for `plan -refresh-only` to isolate reality-vs-state from your code changes, then decide the Rung 9 way: *codify* (update config to match) or *revert* (apply to push reality back). Don't let it ride — an ignored diff today is a corrupted mental model tomorrow.

- **"A provider error I can't parse."** Reach for `TF_LOG=DEBUG` (TRACE if DEBUG isn't enough) straight to a file, and read the raw request/response. Don't theorize about the message; find the actual API status code. Ninety percent of these are permissions, throttling, or eventual-consistency races, and the logs say which.

- **"Everyone's applies are blocked — 'state locked.'"** Reach for the backend first, not `force-unlock`. Confirm no apply is actually running (check CI, check who holds the lock — the lock info names the operation and host). Only once you've *proven* the holder is dead do you `force-unlock` with the reported lock ID. Force-unlocking a live operation is how you turn one stuck run into corrupted state.

The meta-rule: match the tool to the layer that's lying. If *config* is wrong, `console` and `validate`. If the *state map* is wrong, the `state` subcommands. If *reality* drifted, `-refresh-only`. If the *provider/API* is the problem, `TF_LOG`. Naming the layer first is the whole game.

---

## Setup that pays rent

The incident is not the time to add logging. What a staff engineer instruments *before* the bad day:

- **Remote state with locking and versioning, from day two.** Not just so the team can share it (Rung 6), but so that when state gets corrupted you can roll back to a prior version. A backend that keeps object versions turns "we lost state" from a catastrophe into a restore. Configure it before you have anything worth losing.

- **The provider dependency lock file, committed.** Terraform records exact provider versions and checksums in `.terraform.lock.hcl`. Commit it. It's the difference between "works on my machine" and reproducible builds, and it's your supply-chain integrity check — an unexpected provider hash change is a signal, not noise.

- **A scheduled drift-detection plan.** A nightly `plan -detailed-exitcode` per state, alerting on exit code 2, means you *learn about drift on your schedule* instead of discovering it mid-incident when a plan you needed to be clean is full of someone else's 2 a.m. hotfix. This single cron job prevents a whole category of "surprise diff blocks my urgent change" emergencies.

- **CI as the only path to apply, with the plan as the review artifact.** Wire this before prod exists, because retrofitting "no laptop applies" onto a team that's used to it is a culture fight. `validate` and `fmt` as fast pre-checks; a saved plan as the reviewed artifact; policy/scan tools (tfsec/checkov for security, Conftest/OPA or Sentinel for policy, Infracost for cost) as gates *before* apply. Guardrails that run automatically are guardrails; guardrails that live in a runbook are folklore.

- **State backups before surgery, as a reflex.** Before any `state mv`/`rm`/`push`, pull a copy of state to a timestamped file. It costs one command and it's the difference between "undo the surgery" and "reconstruct the ledger by hand."

- **Sensitive-output and secret hygiene wired in early.** Remember that `sensitive` hides values from CLI output but *does not encrypt state* — secrets live in state, plan files, and DEBUG logs in plaintext. So the encryption-at-rest and access control on the backend, and the treatment of plan files and log files as secrets, has to be set up before those artifacts exist, not after one leaks.

The through-line: every one of these is cheap to set up cold and priceless during an incident. The staff move is doing them when nothing is on fire, so that when something is, your instruments are already pointed at the problem.

---

## See also

- [Debugging at staff level](./debug.md) — the playbook for when these instruments say something's wrong
- [Concepts ladder](./concepts.md) — the ten rungs these tools operate on
- [Dictionary](./dictionary.md) — every term, defined
- [AWS](../aws/_index.md) — the platform most of these providers talk to
- [CI/CD pipelines](../cicd-pipelines/_index.md) — where gated, automated apply actually lives
- [Secrets management](../secrets-management/_index.md) — because state is full of plaintext secrets
