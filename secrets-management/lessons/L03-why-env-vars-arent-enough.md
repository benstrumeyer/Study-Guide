# L03 — Why Environment Variables Aren't Enough

> **The drawer is not the vault**: environment variables move secrets out of the diff, but they leave every other threat surface wide open.

**Tier:** Novice  ·  **Lesson handle:** A one-page threat list for the rung-2 setup enumerating every concrete leak path and noting the total absence of rotation, audit, and access control.

---

## Intuition

Picture a busy office with a long corkboard running the length of one wall. Every team member who walks into the room can read every note pinned there. Notes aren't broadcast over email or printed on the whiteboard by the coffee machine, but they're not hidden either — they're just available, quietly, to whoever happens to be nearby.

That corkboard is your process environment. Your rung-2 setup was a real improvement: you took the database password off the source file (where it would travel in every git clone and be visible in every pull-request diff forever) and you put it on the corkboard instead. Smart. The password is no longer in the diff. A code reviewer scrolling through your changes will not see it. GitHub's search index will not index it. That counts.

But "not in the diff" is a much narrower claim than "protected." The note is still on the corkboard. Every process your application spawns reads from that same board. Any debugging tool aimed at the running process can photograph it. Any logging framework that helpfully captures "the application state when the crash happened" will photograph it too, and ship that photo to your error-tracking dashboard where ten more engineers can read it. Anyone who has ever worked at the company and committed a `.env` file by accident has shipped the corkboard to the whole internet.

Here is the honest version of the security claim: "We use environment variables" means roughly the same thing as "We keep the cash in a drawer." Yes, a drawer is better than leaving money on the floor. No reasonable person would say a drawer is a vault. A drawer has no lock, no audit log of who opened it, no alarm when someone takes something, and no way to change the combination. If you discovered the money was gone you would have no idea when it happened or who was in the room.

This lesson is a clear-eyed tour of the drawer. We are going to name every way the note on the corkboard can end up somewhere you did not intend, and we are going to mark which security properties — rotation, audit, access control — are simply absent from the env-var model entirely. That accounting is what motivates rung 4.

---

## What's actually happening

### The process tree and /proc visibility

When your application starts, the operating system gives it a block of memory called the process environment. That block contains every `KEY=VALUE` pair that was set at launch time. The critical detail that most developers don't learn until something goes wrong is this: **child processes inherit the full environment of their parent by default.**

This is not a misfeature — it is how Unix has always worked and how a tremendous amount of software relies on configuration passing. But it means that every subprocess your code starts (shell commands, database migration tools, test runners, background workers, sub-interpreters, serverless function helpers) gets a complete copy of every secret the parent held. If you spawn a shell to run a user-supplied command, that shell sees your database password. If you run a dependency's CLI tool as a subprocess, that tool sees your API keys. If that tool has a verbose logging mode, its logs now contain your keys. If that tool ever had a vulnerability, your keys were reachable.

On Linux systems there is an additional exposure that catches people off guard: `/proc/<pid>/environ`. The `/proc` filesystem is a virtual filesystem the kernel maintains that exposes live information about running processes. Under each process's directory there is an `environ` file that contains the process's environment as a null-delimited string. On many systems this file is readable by root and by the process owner — which often means it is readable by other processes running as the same user. In a containerised environment where multiple services run as the same UID, or in a shared hosting environment, that file can be read by processes that have no legitimate relationship to your application. You didn't open a network port; you didn't write the secret to disk deliberately; and yet any process with the right UID can read `/proc/<your-pid>/environ` and extract every secret you loaded.

Debuggers and profilers make this even more explicit. Attaching a debugger to a running process typically gives full access to its memory, which includes the environment block. This is expected and useful for debugging; it also means that any mechanism that allows debugger attachment is a mechanism that can extract secrets. Core dumps and crash dumps — the files the OS writes when a process crashes — capture a snapshot of the process's memory at the moment of failure. That snapshot contains the process environment. If your crash dump policy is "write to local disk and let ops collect later," you now have secrets on disk in a file that may be world-readable, that may be uploaded to a crash-analysis service, or that may sit forgotten on a server for years.

### Log and error-reporter leaks

This is the leak path that surprises engineers the most because it is so easy to trigger and so easy to miss.

Most web frameworks, background job systems, and error-reporting libraries have a "capture context on failure" feature. When an unhandled exception occurs, the library serializes as much of the application state as it can — the request object, the headers, the loaded configuration, the environment — and sends that bundle to wherever you configured error reporting. The intent is entirely reasonable: you want to know what was happening when things broke. The consequence is that every secret in your environment gets serialized and shipped to your error tracker.

This has happened with essentially every major error-reporting platform at some point. The typical incident shape is: developer enables "full context capture" to debug a tricky production issue; a week later a security review notices that Sentry (or Datadog, or Rollbar, or whichever tool) is receiving screenshots of the full environment on every exception; the error tracker's retention is set to ninety days; everyone who has access to the error tracker — which often includes contractors, external consultants, and recently-departed employees whose accounts haven't been deactivated — has had access to production secrets for three months.

The word "reporter" here is important. The exposure is not just in logs you write to a file. It is in structured logs shipped to log aggregation platforms, in APM traces that capture span attributes from the environment, in profiler flamegraphs that may embed configuration metadata, and in health-check endpoints that helpfully return the application's environment to show it is "configured correctly." Every integration point is a potential serialization site.

The defensive instinct is to add masking rules: configure your error reporter to redact values whose keys match `.*_KEY` or `.*_PASSWORD`. This is better than nothing. It is not the same as not leaking. Masking rules are maintained by humans, they have to be kept up to date as new secrets are added, they can be misconfigured, and they protect only the platforms you thought to configure them on. We will come back to this in the Pitfalls section.

### Secret sprawl

Here is a scenario that plays out in nearly every engineering team that relies on env vars for more than a handful of secrets.

A new developer joins the team. They need the database password, the third-party API key, the webhook signing secret, and the storage bucket credentials. Someone Slacks them the values. They add them to their local `.env`. Three months later, the team rotates the API key after a suspected leak. The Slack message goes out: "New API key is XYZ, update your .env." Eight developers update their local files. Two are on vacation and update when they return. One has left the company. One copied the value into a separate notes app for convenience and forgets to update that copy too. The CI environment is updated by whoever has access to the settings panel. The staging environment is updated. Production gets updated. Nobody is quite sure if the Kubernetes manifest for the cron job was updated. Nobody is sure if the integration test environment was updated.

This is **secret sprawl**: the same secret value living in many different places simultaneously, with no single source of truth, no record of which copies are current, and no mechanism to propagate a change to all of them. The blast radius of a secret compromise expands in direct proportion to sprawl. And sprawl is the natural steady state of an env-var approach — there is no force pulling the values back together, only the centrifugal force of each developer, environment, and deployment context needing their own copy.

The absence of a source of truth has a compounding problem: you cannot answer basic operational questions. Which environments have which version of this secret? When was it last changed? Was the staging environment ever updated after the incident three weeks ago? Who has the value? Is the value in the old integration test cluster the live value or an expired one?

### Static, unaudited, and unrotatable

Environment variables have no lifecycle. They are set at process start and stay exactly as set until the process dies. There is no mechanism in the env-var model for "this value expires in thirty days." There is no mechanism for "alert me when this value is read." There is no record of which process read which variable and when.

This matters for two connected reasons.

First, **rotation** is the practice of replacing a secret with a new value on a schedule, or immediately after a suspected compromise. Rotation limits the window during which a stolen secret is useful. A secret that is ten days old and was just rotated gives an attacker ten days of value; a secret that is three years old gives an attacker three years of value. With env vars, rotation is a fully manual, human-coordinated process. You generate a new value, you update every place that holds the old value, you hope nothing was missed, you restart every process that loaded the old value. Because it is painful and error-prone, it tends not to happen unless forced by a known incident — which means the effective rotation period is "infinity minus the time since the last breach."

Second, **audit** is the ability to answer "who read this secret, and when?" This question matters enormously in a post-incident investigation, in a compliance audit, and in an insider-threat scenario. With env vars, the answer is always "we don't know." The process environment is loaded and read silently. There is no log entry that says "the payment service read DATABASE_URL at 14:32:07." You can reconstruct approximately who had the value by inspecting which `.env` files you know about, but that reconstruction is guesswork. If an insider copied the value and used it three months later, you have no forensic evidence connecting that access to the incident.

The absence of rotation and audit is not a flaw you can patch in the env-var model. These properties require infrastructure that env vars simply don't have: a central server that owns the canonical value, that logs every read, that can invalidate and reissue. That infrastructure is a secret manager, and it is what rung 4 introduces.

### The committed-.env accident

This is worth naming explicitly even though it has its own rung-2 context, because it is the most common acute incident in this space and it continues happening despite widespread awareness.

The scenario: a developer creates a `.env` file in a fresh clone. The `.gitignore` is not quite right — maybe the project was scaffolded by a tool that produced a `.gitignore` that covers `.env` in the root but not in a subdirectory, or maybe the developer ran `git add .` before the `.gitignore` was in place, or maybe the repository is a monorepo and the glob pattern doesn't match the path where the file lives. The file gets committed. It gets pushed. It reaches GitHub. Even if the developer catches the mistake immediately and pushes a follow-up commit that removes the file, the damage is done: the secret is in the git history, and git history is permanent in any meaningful practical sense. Anyone who cloned the repository during the window, anyone who has a local clone, any automated tool that ran against the repository, any mirror that was taken — they all have the secret. GitHub's repository history is not a transient buffer; it is an archive.

The `.env` accident is not primarily a story about careless developers. It is a story about a workflow that requires a human to make zero mistakes across every operation that touches the repository, forever. The `.gitignore` has to be correct on day one. It has to be correct after every refactor that moves directories. It has to be correct for every developer who joins the team. It has to survive tooling upgrades that regenerate scaffolding files. One mistake, anywhere, by anyone, at any point in the repository's life, and the secret is out.

Secret scanners and pre-commit hooks help — and you should use them — but they are a detection and mitigation layer on top of a fundamentally accident-prone workflow, not a fix for the underlying fragility.

### Reframing the spectrum

It helps to be precise about what the rung-2 setup actually achieves and what it does not.

What it achieves: the secret is **out of the diff**. A reviewer looking at your pull request will not see it. The secret is not hardcoded in a string literal that will travel in every clone. GitHub's code search will not surface it (assuming no `.env` accident). These are real improvements and they matter.

What it does not achieve:
- **Confidentiality at rest** — the value sits in a plaintext file on developer laptops and in CI settings panels.
- **Confidentiality at runtime** — the value is visible in the process environment to any code that asks for it, including code you didn't write.
- **Access control** — there is no policy governing who is permitted to hold the value.
- **Audit** — there is no log of who read the value and when.
- **Rotation** — there is no mechanism to change the value on a schedule or on demand.
- **Source of truth** — there is no canonical location; copies proliferate.

The honest summary: env vars solve the "credential in source control" problem that rung 1 described, and nothing else. Every other property — confidentiality beyond "not in the diff," access control, audit, rotation, source of truth — requires additional infrastructure.

---

## The workflow (copy this)

This is an exercise to run against a real or representative rung-2 setup. The goal is to produce the threat-list artifact by examining your actual configuration through each lens.

**Step 1 — Inventory your env-var setup.**
List every secret your application loads from the environment. For each one, note: Where is it set? (local `.env`, CI settings, deploy-tool config, hardcoded in a script?) How many separate locations hold the current value? When was it last changed?

**Step 2 — Walk the process tree.**
Look at your application's startup and identify every subprocess it spawns: shell commands, CLI tools invoked via exec, background workers, test runners. Ask: does this subprocess need the full environment? Does it log its environment? Does it have its own log destination?

**Step 3 — Audit your logging and error-reporting integrations.**
Check every place application state gets serialized outside your process: your error reporter, your log aggregation platform, your APM agent, your health-check endpoint. For each one: does it capture the process environment on error? Are there masking rules configured? Who has access to the platform?

**Step 4 — Check crash/core dump policy.**
Find out whether your runtime produces core dumps on crash. Find out where those dumps go, who can read them, whether they are uploaded anywhere, and what the retention policy is.

**Step 5 — Map the sprawl.**
For each secret, count how many distinct locations hold a copy: developer laptops, `.env` files in CI, deploy-tool configurations, secrets embedded in scripts. Ask whether you could rotate every copy simultaneously if you needed to in the next hour.

**Step 6 — Mark the missing properties.**
Go through your list and mark each secret: Does it have access control (who is permitted to hold it)? Does it have an audit log (who read it last)? Does it have a rotation schedule? Is there a single canonical source?

**Step 7 — Produce the artifact.**
Transfer the results of steps 1–6 into the one-pager format below.

---

## Produce the artifact

Copy this template and fill it in for your rung-2 setup. One row per secret (or per category if you have many). The goal is a document you could hand to a security reviewer that honestly accounts for the exposure surface.

```
# Env-Var Threat Assessment — <project name> — <date>

## Setup summary
Runtime: <language/framework>
Secrets loaded from: .env (local), CI settings panel, <other>
Total secrets: <n>

## Leak-path checklist

### 1. Process-tree inheritance
[ ] Identify all subprocesses spawned by the application
[ ] Confirm whether each subprocess needs the full environment
[ ] Check whether any subprocess logs its arguments or environment

Findings: <what you found; "not investigated" is a valid but red entry>

### 2. /proc exposure
[ ] Confirm OS type (Linux = exposed; containers = depends on share-pid-namespace)
[ ] Confirm which UIDs share the process namespace
[ ] Check whether any tooling reads /proc/<pid>/environ

Findings:

### 3. Core / crash dumps
[ ] Confirm whether runtime produces dumps on crash
[ ] Confirm dump destination and read permissions
[ ] Confirm whether dumps are uploaded to external services

Findings:

### 4. Log and error-reporter leaks
[ ] Check error reporter for "capture environment on error" setting
[ ] Check log aggregation for any structured-log fields that include env
[ ] Check APM / tracing for environment-attribute capture
[ ] Check health-check or debug endpoints for env output
[ ] Confirm masking rules are in place AND cover all current secrets

Findings:

### 5. Secret sprawl
| Secret           | # of copies | Locations                      | Last rotated |
|------------------|-------------|-------------------------------|--------------|
| DATABASE_URL     |             |                               |              |
| PAYMENT_API_KEY  |             |                               |              |
| <...>            |             |                               |              |

Can you rotate all copies in under 1 hour?  YES / NO / UNKNOWN

### 6. Missing security properties

| Property        | Present? | Notes                                      |
|-----------------|----------|--------------------------------------------|
| Access control  | NO       | Any process/person with env access can read |
| Audit trail     | NO       | No log of who read what when               |
| Rotation        | NO       | Manual-only, no schedule, rarely done      |
| Source of truth | NO       | Copies in N locations with no sync         |
| Encryption at rest | NO    | Plaintext in .env files and CI panels      |

### 7. .env accident risk
[ ] .gitignore covers ALL .env variants in ALL subdirectories
[ ] Pre-commit hook or secret scanner is installed and tested
[ ] CI is configured to block pushes containing secrets
[ ] Last audit of git log for accidental commits: <date>

## Summary verdict
Total leak paths identified: <n>
Missing security properties: access control, audit trail, rotation, source of truth
Recommended next step: Migrate to a dedicated secret manager (rung 4)
```

---

## Pitfalls

**Pitfall 1: Confusing "masked in logs" with "not leaked."**
The tell: a team adds a masking rule to their error reporter and considers the log-leak problem solved. In reality, masking rules are best-effort filters applied to one destination. The rule has to be written correctly, has to match the key name exactly (or via regex that covers all current and future key names), and has to be configured in every integration that captures context — the error reporter, the log shipper, the APM agent, the debug endpoint. A new secret added to the environment six months later will not automatically be covered by existing masking rules. Masking is damage reduction, not prevention.

Fix: treat masking as a safety net, not a primary control. The primary control is "this integration doesn't have access to the environment in the first place," which requires either scoped injection (passing only the specific values a component needs) or moving secrets out of env vars entirely.

**Pitfall 2: Trusting "it's just in CI."**
The tell: engineers feel comfortable storing secrets in CI settings panels because the platform hides the values in the UI and masks them in logs. The implicit assumption is that CI is an isolated, trusted, well-audited environment.
The reality: CI platforms typically expose secrets to any build that runs in the repository. In repositories with external pull-request builds enabled, this can mean a PR from a forked repository triggers a build that has access to production secrets. CI platforms have had vulnerabilities that allowed secret extraction from logs. More commonly, a CI configuration file that logs `env` or echoes a variable inadvertently — or a third-party CI plugin that serializes the environment — bypasses the masking. And CI platforms accumulate stale secrets that were rotated in production but never cleaned up in the panel.

Fix: treat CI secrets as a deployment mechanism, not a vault. Use scoped secrets that are only valid for CI's specific needs (deploying, not reading production data). Prefer OIDC federation (rung 8) where the CI environment assumes a role rather than holding a long-lived credential at all.

**Pitfall 3: Assuming containers hide the environment.**
The tell: "We're running in Docker/Kubernetes, so the environment variables are contained." Containers provide process isolation, network isolation, and filesystem isolation — but they do not hide the process environment from within the container. Any process inside the container can read the environment. `docker inspect <container>` shows the full environment to anyone with Docker daemon access on the host, which is typically root. Kubernetes `kubectl describe pod` shows environment variables inline in the pod spec to anyone with pod-read permissions on the namespace — which is often broader than intended.

Fix: understand that containers are a deployment boundary, not a secrets boundary. Apply the same threat model inside a container that you would apply to any Unix process. In Kubernetes specifically, prefer secret injection via mounted files or projected volumes over environment variables, and use RBAC to limit who can describe pods or read secrets in sensitive namespaces.

**Pitfall 4: Believing rotation is someone else's job.**
The tell: no one on the team knows when a given secret was last rotated. When asked, the answer is "whenever we last had an incident" or "I think ops handles that." In practice, no one is handling it.

Fix: rotation has to be owned explicitly, with a schedule and a runbook, before an incident forces it. Even if you cannot yet automate rotation (that comes in rung 7), you can establish a calendar reminder and a documented procedure. The first step is acknowledging that "the value hasn't changed since the application was written" is not a rotation policy.

**Pitfall 5: Thinking a secret scanner makes .env safe to commit.**
The tell: a team installs a pre-commit hook that runs a secret scanner and concludes that their `.env` file is now safe to include in commits if the scanner doesn't flag anything. Or they install GitHub's push protection and feel the repository is protected.

Fix: secret scanners match patterns against known secret formats. A custom internal API key, a random-looking string, a connection string with an atypical format — these may not match any scanner rule. Scanners are excellent as a defense-in-depth catch for common credential formats; they are not a substitute for keeping `.env` files out of version control entirely. The policy is still: `.env` is gitignored, full stop, no exceptions. Scanners are the alarm on the vault door, not the vault door itself.

**Pitfall 6: Underestimating the permanence of git history.**
The tell: a developer commits a `.env` file, realizes the mistake, immediately creates a commit that removes it, and considers the incident closed. The file is no longer in the current tree, so it's gone.

Fix: in git, removing a file from the working tree does not remove it from history. The commit that added the file is still in the DAG; anyone who clones the repository and checks out that commit (or runs `git log -p`) will see the content. Tools like `git filter-repo` can rewrite history to remove the file, but history rewrites require force-pushing, invalidate other contributors' local clones, and cannot retroactively affect anyone who cloned before the rewrite. The moment a secret appears in a pushed commit, treat the secret as compromised and rotate it. Do not rely on history rewriting as a remediation strategy.

---

## Terms used

- **Process tree**: The parent-child hierarchy of running processes. A parent process spawns child processes, which inherit the parent's environment by default. The full set of processes descended from a common ancestor forms the tree.

- **/proc**: A virtual filesystem present on Linux systems that the kernel populates with live information about running processes. Each process has a directory at `/proc/<pid>/` containing files that expose its environment, file descriptors, memory maps, and other state.

- **Core dump** / **crash dump**: A file written by the operating system or runtime when a process terminates abnormally. It contains a snapshot of the process's memory at the moment of failure, including the process environment, stack frames, and heap contents.

- **Error reporter**: A service or library that captures application state at the point of an unhandled exception and sends a structured report to an external dashboard. Common examples include error-tracking platforms used for production observability. These tools frequently serialize the process environment as part of the error context.

- **Secret sprawl**: The condition in which the same secret value exists in many separate locations — developer machines, CI settings, deploy configurations, documentation — with no single source of truth and no mechanism to ensure all copies are current.

- **Audit trail** / **audit log**: A time-ordered, tamper-evident record of who performed which operations on a resource and when. For secrets, an audit trail answers "who read this value, and when?" and "who changed it?" Env vars produce no audit trail.

- **Source of truth**: The single authoritative location for a value. When a source of truth exists, any copy elsewhere is derived from it. When it doesn't exist (as with env-var sprawl), there is no reliable way to know which copy is current or correct.

- **Access control** / **access policy**: A formal specification of which identities are permitted to perform which operations on a resource. Env vars have no access policy; any code that runs in the process can read any variable.

- **Least privilege**: The principle that an identity should be granted only the permissions it needs to do its specific job, and no more. With env vars, every component of an application has access to every secret, violating least privilege by default.

- **Rotation**: The practice of replacing a secret with a newly generated value, either on a schedule or in response to a suspected compromise. Rotation limits the window during which a stolen secret is useful. Env vars do not support rotation without manual coordination across every place the value is stored.

- **Blast radius**: The scope of damage caused by a secret being compromised — which systems can be accessed with it, what data can be read or modified, and how long the attacker can sustain access before the secret is invalidated. Sprawl and the absence of rotation both expand blast radius.

- **Process environment**: The set of key-value pairs associated with a running process, inherited from its parent and available to any code running within the process via standard library calls. This is the mechanism that env vars rely on.

- **.env file**: A plaintext file, conventionally named `.env`, that contains environment variable assignments. It is loaded at application startup by a library (such as `dotenv`) and is intended to be gitignored so that it stays on the developer's machine and is never committed.

- **.gitignore**: A file in a git repository that lists path patterns git should not track. Used to keep `.env` files and other local configuration out of version control.

- **Credential**: Any value that proves identity or grants access to a system — passwords, API keys, tokens, private keys, connection strings, and so on.

---

## Going deeper

**Read:** Before moving to rung 4, it is worth reading the documentation for one concrete secret manager — AWS Secrets Manager, GCP Secret Manager, Azure Key Vault, or HashiCorp Vault — not to implement it yet, but to see the shape of what it offers: a central API, access policies, audit logs, version history, and rotation hooks. Notice that these are precisely the properties this lesson marked as absent from env vars.

**Practice:** Take the threat-list artifact you produced and walk through it with a colleague or do a self-review against a real project. The goal is to produce a list of concrete findings, not a generic checklist. For each finding, note: is this a leak that has already happened? A leak that could happen today if conditions align? Or a gap in visibility that means you would not know if a leak had happened?

**Bridge to rung 4:** The central question rung 4 answers is: what does it actually look like to replace `process.env.DATABASE_URL` with a runtime call to a secret manager, and what do you gain at each step? Rung 4 will introduce the secret manager as the single source of truth, show how access control and audit logging work in practice, and explain how the application authenticates to the secret manager itself — which surfaces the bootstrapping problem (secret-zero) for the first time. That bootstrapping problem is subtle and important, and it is what motivates the identity-based access approach in rung 6.
