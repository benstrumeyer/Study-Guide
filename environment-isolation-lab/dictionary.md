# Dictionary — Environment Isolation Lab

Reference terms for the lab. This is a glossary, not a tutorial — for the walkthroughs that put these words into
motion, go to the [lessons](./lessons/L01-deployment-makes-it-real.md). For the underlying concepts and why they
matter beyond Cloudflare, see [`concepts.md`](./concepts.md) and the theory companions: [`../environments/_index.md`](../environments/_index.md),
[`../processes/environments-and-deploys/_index.md`](../processes/environments-and-deploys/_index.md),
[`../secrets-management/_index.md`](../secrets-management/_index.md), and
[`../production-access-discipline/_index.md`](../production-access-discipline/_index.md).

Entries are grouped by theme, alphabetical within each group.

---

## Environments & Promotion

### CLOUDFLARE_ENV
An environment variable you can set instead of passing `--env` on every Wrangler command; `wrangler deploy` with `CLOUDFLARE_ENV=production` set behaves the same as `wrangler deploy --env production`. It exists so CI jobs can fix the target environment once (in the job's env config) rather than repeating `--env` on every invocation. The mistake: setting it in a shell you forget about, so a later "plain" `wrangler deploy` silently targets production.

### Environment Block (`[env.NAME]`)
The Cloudflare Workers config construct — `[env.production]` in `wrangler.toml` or the `env` object in `wrangler.jsonc` — that causes Cloudflare to deploy a **separate, physically distinct Worker script** named `<top-level-name>-<environment-name>`. It exists to give each named environment its own bindings, secrets, URL, and logs without hand-maintaining N config files. The mistake this whole lab exists to correct: treating it as a soft toggle inside one Worker rather than the deployment of a second real object — see [L02](./lessons/L02-two-of-everything.md).

### Non-Inheritable Config
The rule that certain config keys do NOT flow down from top-level into an `[env.NAME]` block and must be re-declared per environment: `vars`, secrets, and every binding type (`kv_namespaces`, `d1_databases`, `r2_buckets`, `durable_objects`, `services`, `queues`). It exists because Cloudflare deliberately does not want an environment silently inheriting another environment's live data connection. The mistake: defining a KV binding at top level, assuming staging and production both get it, and having one (or both) silently point at nothing — see [L04](./lessons/L04-trace-the-data-flow.md).

### Promotion (Same-Artifact Deploy)
The practice of moving one immutable build artifact through environments in sequence — build once, deploy the identical bytes to staging, then the identical version ID to production — rather than rebuilding per environment. In Wrangler this is `wrangler versions upload` (build once, don't deploy) followed by `wrangler versions deploy --version-id` at each stage. It exists so "it worked in staging" is a claim about the exact thing that then runs in production, not a cousin of it. The mistake: rebuilding for each environment and letting compiler/dependency drift sneak in between them — see [L07](./lessons/L07-the-deploy-pipeline.md).

### Route vs Custom Domain
Two different mechanisms for attaching a Worker to a real hostname: a **Route** (pattern like `example.com/*` matched against an existing zone, with DNS and TLS managed by hand) and a **Custom Domain** (`custom_domain = true` in the routes array; Cloudflare auto-creates the DNS record and issues the cert). They exist to give a Worker a stable public address distinct from its `*.workers.dev` default. The mistake: assuming Custom Domains are free-tier or nameserver-agnostic without checking current docs — this lab designs around `*.workers.dev` until you've confirmed otherwise yourself.

### `workers.dev` Subdomain
The default free public URL Cloudflare assigns every Worker (`<name>.<subdomain>.workers.dev`), toggled by the `workers_dev` setting. It exists so a Worker is reachable the moment it's deployed, with zero DNS/zone setup. The mistake: forgetting it's still live and reachable by anyone after you've moved "real" traffic to a custom domain — an orphaned `*.workers.dev` URL is itself a coupling candidate (see the [Coupling Inventory](./lessons/L03-what-isolation-means.md)).

---

## Cloudflare Workers Platform Vocabulary

### Account (Cloudflare)
The billing and identity boundary above all zones and Workers — every Worker, KV namespace, D1 database, and API token belongs to exactly one account. It exists as the unit Cloudflare actually bills and rate-limits. The mistake this lab keeps surfacing: assuming an `[env.name]` block gives you a new account's worth of isolation, when billing, usage quotas, and the API-token surface are still shared across every environment in the same account — see [L03](./lessons/L03-what-isolation-means.md).

### Free Tier (Workers)
Cloudflare's no-cost usage allotment covering requests, CPU time, and storage across Workers, KV, D1, and R2 — generous enough to run this entire lab, but the exact numbers change over time and should be checked on the current pricing page rather than memorized. It exists to let you build and test without a credit card. The mistake: designing an exercise around a specific number quoted in an old guide instead of the qualitative fact that limits exist and are shared per-account.

### Wrangler
The official Cloudflare CLI for developing, configuring, and deploying Workers — `wrangler dev` runs locally, `wrangler deploy` ships it. It exists as the single tool this whole lab is built on top of; almost every lesson is "run a wrangler command, read what it did." The mistake: hardcoding a Wrangler version or flag from an old tutorial — flags in this lab are version-gated, so run `wrangler --version` yourself and record it (see [L01](./lessons/L01-deployment-makes-it-real.md)).

### `wrangler.jsonc` / `wrangler.toml`
The two supported Worker config file formats — TOML (the historical default) and JSONC (JSON with comments, Cloudflare's current recommendation for new projects since some newer features are JSON-config only). They exist to declare a Worker's name, routes, vars, and bindings, with or without `[env.NAME]` blocks. The mistake: defaulting to `.toml` out of habit rather than deliberately picking a format — [L01](./lessons/L01-deployment-makes-it-real.md) asks you to choose and record why.

### Workers (Cloudflare Workers)
Cloudflare's serverless JavaScript/WASM runtime that executes your code at the edge, addressed by a URL; each deployed script is a named, independently deployable unit. It exists as the compute primitive this whole lab isolates two of. The mistake: thinking of "the Worker" as one thing when an environment block makes it two distinct scripts sharing only a name prefix.

---

## Isolation & Coupling

### Accepted-With-Reason
The inventory disposition for a coupling that genuinely cannot be cut at this layer (shared account, shared billing, shared API-token surface) — written down explicitly rather than silently ignored. It exists so the isolation attestation is honest about its ceiling instead of implying a boundary that doesn't exist. The mistake: leaving it off the inventory entirely, which reads later as "we forgot" rather than "we knew and accepted it" — see [L03](./lessons/L03-what-isolation-means.md) and [L09](./lessons/L09-prove-it.md).

### Blast Radius
The set of things a failure or bad actor in one environment can actually reach and damage. It exists as the practical stake behind isolation — a small blast radius is the point of doing any of this. The mistake: measuring blast radius by intent ("staging shouldn't touch prod") instead of by mechanism ("staging has no credential, binding, or route that reaches prod") — cross-link [`../engineering-safely/_index.md`](../engineering-safely/_index.md) and [`../threat-modeling/_index.md`](../threat-modeling/_index.md).

### Coupling Inventory
The written artifact from Rung 3 listing every candidate wire between two environments — shared account, credential, data store, queue, cache, domain/zone, config file, deploy pipeline, observability sink, third-party dependency — each marked cut / to-cut / accepted-with-reason. It exists because isolation claims made from memory are unreliable; a list is checkable. The mistake: writing the inventory once and never re-walking it — [L09](./lessons/L09-prove-it.md) re-walks it adversarially.

### Deployment Boundary vs Security Boundary
The precise distinction this lab insists on: an `[env.name]` block gives you a deployment boundary (separate script, bindings, secrets, URL, logs) but NOT a security boundary (billing, usage quotas, and the account's API-token surface are still shared). It exists to stop a common overclaim. The mistake: telling an interviewer or a teammate "environments are isolated" when what you actually built is workload isolation within one account — see [L03](./lessons/L03-what-isolation-means.md).

### "No Mechanism" Standard
The lab's absolute bar for isolation: not "we're careful" or "we'd never do that," but a demonstrable absence of any command, credential, or code path by which staging could affect production. It exists because belief doesn't survive an on-call incident at 3am but a verified absence does. The mistake: settling for a policy or a norm when the exercise asks for a proof — this is the single load-bearing idea of the whole guide.

### Isolation Attestation
The dated, signed document produced in Rung 9 — per coupling, what the mechanism would have been, what eliminated it, the specific evidence, and an accepted-with-reason line for anything that couldn't be eliminated. It exists as the interview-grade proof that distinguishes "I set up two environments" from "I know exactly what my boundary is made of." The mistake: writing it as a summary of good intentions instead of a transcript of adversarial attempts — see [L09](./lessons/L09-prove-it.md).

### Separate Accounts (vs Separate Environments)
The stronger isolation tier above `[env.name]` blocks: two entirely distinct Cloudflare accounts, which genuinely separates billing, quota pools, and the API-token surface — at the cost of more accounts, more tokens, and more drift surface to manage. It exists as the answer when the "accepted-with-reason" items from Rung 3 stop being acceptable. The mistake: assuming you need this from day one — most teams don't, and the lab deliberately starts with the cheaper `[env.name]` tier — see [L10](./lessons/L10-scaling-the-pattern.md).

---

## Data Flow & Bindings

### Binding
The mechanism by which a Worker script gets a named handle to an external resource — KV namespace, D1 database, R2 bucket, Durable Object class, queue, Hyperdrive connection — declared in config and accessed in code via that name. It exists so Worker code never hardcodes credentials or IDs for the resources it touches. The mistake: forgetting bindings are non-inheritable, so a binding declared at top level does not automatically exist inside `[env.production]` — see [L04](./lessons/L04-trace-the-data-flow.md).

### D1 (`[[d1_databases]]`)
Cloudflare's serverless SQL database binding, configured per environment with `binding`, `database_name`, and `database_id`. It exists to give a Worker relational storage without running its own database server. The mistake: reusing the same `database_id` across environments — that's not two databases, it's one database with two front doors, and it defeats the whole point of Rung 4.

### Durable Objects (`[[durable_objects.bindings]]`)
A binding type giving a Worker access to a class of stateful, single-instance objects, declared with `name` and `class_name`, plus a required `[[migrations]]` block (`tag`, `new_sqlite_classes` or `new_classes`) the first time a class is introduced. They exist for use cases needing strongly consistent per-key state that a stateless Worker invocation can't hold. The mistake: forgetting the migrations block on first use — Durable Objects won't deploy without it.

### Hyperdrive (`[[hyperdrive]]`)
A binding (`binding`, `id`) that lets a Worker connect to an existing external database (e.g., Postgres) with connection pooling and edge caching. It exists to make a traditional database feel fast from Workers' distributed runtime. The mistake: assuming Hyperdrive itself creates database isolation — it's a connection-layer optimization, not a data boundary; the underlying database still needs separate schemas/credentials per environment.

### KV (`[[kv_namespaces]]`)
Cloudflare's eventually-consistent key-value store binding, configured per environment with `binding` and `id`. It exists for fast, simple read-heavy data (config, feature flags, small blobs). The mistake this lab is built to catch: two environments pointing at the same namespace `id`, which means a "staging write" is actually a production write — the exact crossing [L04](./lessons/L04-trace-the-data-flow.md) makes you attempt and watch fail.

### Queues (`[[queues.producers]]` / `[[queues.consumers]]`)
Bindings for Cloudflare's message queue product — producers declared with `binding` and `queue`, consumers with `queue` and `max_batch_size`. They exist for async, decoupled work between Workers. The mistake: sharing one queue between environments so a staging producer's messages get consumed by a production consumer — a classic hidden coupling worth a line on the inventory.

### R2 (`[[r2_buckets]]`)
Cloudflare's S3-compatible object storage binding, configured per environment with `binding` and `bucket_name`. It exists for large blobs (files, images, backups) too big or unstructured for KV or D1. The mistake: same as KV and D1 — one bucket name shared across environments silently merges their storage.

### `wrangler tail`
The Wrangler command that streams live logs from one specific deployed Worker script by name, with flags `--format`, `--status`, `--search`, `--sampling-rate`. It exists for real-time debugging of a running Worker. The load-bearing fact: because each environment is a distinct Worker, tailing is inherently per-environment — you point it at `my-worker` or `my-worker-production` and never both at once. The mistake: assuming one tail session shows both environments' traffic, then being confused when "nothing's showing up" is actually "wrong environment" — see [L04](./lessons/L04-trace-the-data-flow.md).

---

## Access-Control Chain

### DNS/Zone Control (as a Second Route to Production)
The often-forgotten fact that whoever controls DNS or the Cloudflare zone can redirect or replace what serves a production hostname without ever touching the Worker script or its deploy token. It exists as a reminder that "access to deploy the Worker" is not the only path to changing what production serves. The mistake: scoping and auditing the Workers-deploy token carefully while leaving zone/DNS permissions on a much broader token — see [L05](./lessons/L05-trace-the-access-chain.md) and [`../dns/_index.md`](../dns/_index.md).

### Least Privilege (Token Scoping)
The practice of granting an API token only the permission groups a given task actually needs — e.g., `Account · Workers Scripts · Edit` for a steady-state redeploy, versus additionally needing `Workers KV Storage · Edit` / `D1 · Edit` / `Workers R2 Storage · Edit` for a first deploy that auto-provisions bindings. It exists to shrink what a leaked or compromised token can do. The mistake: reaching for a broad "Edit Cloudflare Workers" template token because it's convenient, when a narrower one covers the actual recipe — see [L05](./lessons/L05-trace-the-access-chain.md) and [`../authorization/_index.md`](../authorization/_index.md).

### Permission Group
Cloudflare's unit of grantable access on an API token, scoped to Account or Zone level (e.g., "Account · Workers Scripts · Edit"). It exists as the building block least-privilege tokens are composed from. The mistake: treating permission groups as roughly interchangeable "admin-ish" grants instead of reading exactly what each one covers before assigning it.

### Refusal (as Evidence)
The literal error output from an under-scoped token, a wrong credential, or a denied request — the artifact this lab insists you actually produce and paste into your writeup, not just claim would happen. It exists because a permission boundary you've never watched refuse something is an assumption, not a verified fact. The mistake: describing what "should" happen instead of running the under-scoped deploy and reading what actually comes back — the proof step of [L05](./lessons/L05-trace-the-access-chain.md).

### Token Surface (Account-Level)
The full set of API tokens that can act on a Cloudflare account, considered as a single attack surface regardless of which environment each token was meant for. It exists as one of the "accepted-with-reason" items in the Rung 3 inventory — environments don't have separate token surfaces unless they're separate accounts. The mistake: assuming a "staging token" and a "production token" are meaningfully different security domains just because of their names, when both can act against the same account-level surface unless scoped tightly.

---

## Secret Custody

### `vars` (Plaintext Config)
The config-file mechanism (`[vars]` or `[env.NAME.vars]`) for non-secret values like hostnames or feature toggles — plaintext, checked into the repo, inherited/overridden per normal environment-block rules. It exists for config that's fine to be visible in source. The mistake: putting an actual credential in `vars` because it's convenient, when secrets exist precisely to keep credentials out of the file — see [L06](./lessons/L06-secret-custody.md).

### `wrangler secret bulk`
The command that loads up to 100 secrets in one call from a JSON or `.env` file, where a `null` value in JSON deletes that key. It exists to make bootstrapping or rotating many secrets at once less tedious than one `secret put` at a time. The mistake: committing the bulk-load file itself to the repo — it's a plaintext secrets file the moment you save it, defeating the entire point.

### `wrangler secret list`
The command showing secret **key names only** — never values — optionally as `--format json|pretty`. It exists to let you audit which secrets exist on a Worker without exposing what they are. The mistake this lab is built to correct: treating `secret list` as a way to "check" a secret's value — it structurally cannot show you that, ever.

### `wrangler secret put <KEY>`
The command that sets a secret on a specific Worker, prompting for the value on stdin — deliberately never accepted as a CLI argument, to keep it out of shell history and the process list. It exists as the out-of-band channel for anything that must not live in the config file. The mistake: piping a secret value in via a command-line flag or env var substitution that ends up in `.bash_history` anyway — see [L06](./lessons/L06-secret-custody.md).

### Per-Environment Secrets
The fact that because `[env.name]` blocks are separate Worker scripts, secrets are set per-environment via `-e/--env <name>` on `secret put`/`secret delete`, not per-account. It exists so a production secret and a staging secret with the same key name (e.g. `API_KEY`) are genuinely different values on genuinely different scripts. The mistake: assuming a secret set without `--env` "covers" both — it only ever sets the top-level (non-environment) Worker's secret.

### Rotation (Secret)
The process of changing a secret's value: re-`put` the new value, then redeploy so the running Worker picks it up. It exists because secrets can't be edited in place — there's no "update," only "overwrite." The mistake: forgetting the redeploy step and assuming the new secret is live the moment `secret put` returns.

### Verification (of a Secret)
Confirming a secret is correct WITHOUT reading it back — since no Wrangler command can ever display a secret's value — by either re-putting it or exercising the code path that uses it and observing the result. It exists as the practical consequence of write-only secret storage. The mistake: trying to "double check" a secret by looking for a way to print it; there isn't one, by design — see [L06](./lessons/L06-secret-custody.md).

### `wrangler versions secret put/delete/bulk`
The version-scoped variants of secret management, for setting or removing secrets tied to a specific version alongside gradual deployments rather than to the Worker as a whole. They exist to keep secret custody consistent with version-based promotion (see Immutable Version below). The mistake: mixing plain `secret put` and version-scoped secret commands without understanding which one the active deployment strategy actually reads from.

---

## Deploy, Versioning & Rollback

### Gradual Deployment
Splitting live traffic across multiple recent versions of a Worker by percentage (`wrangler versions deploy --percentage`), rather than moving 100% at once. It exists to de-risk a release by exposing it to a slice of real traffic first. Unverified for this lab: whether it's available on the completely free plan — check current docs before designing a checklist around it, per [L08](./lessons/L08-checklists-and-rollback.md).

### Immutable Version
A built artifact created by `wrangler versions upload`, which creates the version WITHOUT deploying it (flags `--tag`, `--message`, `--upload-source-maps`). It exists to separate "build" from "release," so the exact bytes that passed staging can later become production via `wrangler versions deploy --version-id` — no rebuild, no drift. The mistake: rebuilding per environment instead of promoting one version, reintroducing the "it worked in staging" gap — see [L07](./lessons/L07-the-deploy-pipeline.md).

### `wrangler deploy --dry-run`
A flag that runs the deploy pipeline's validation without actually publishing anything. It exists as a smoke check inside a CI pipeline — catch a broken config or missing binding before it touches a real environment. The mistake: skipping dry-run in CI because "it always passes locally," which is exactly the gap between a laptop and a pipeline this lab is retiring.

### `wrangler deployments list` / `wrangler deployments status`
Commands showing the 10 most recent deployments, and the current production traffic split, respectively. They exist to answer "what is actually serving right now" before you touch anything. The mistake: trusting your memory of what you last deployed instead of running `status` before a rollback decision — see [L08](./lessons/L08-checklists-and-rollback.md).

### Rollback Trigger
The specific, pre-written condition ("error rate exceeds X," "health check fails twice") that tells whoever's on call to roll back — decided and written down BEFORE the deploy starts, not improvised during an incident. It exists because a decision made calmly in advance is more reliable than one made panicked at 2am. The mistake: deploying with no rollback trigger defined, so "should we roll back?" becomes its own emergency meeting — the defining rule of [L08](./lessons/L08-checklists-and-rollback.md).

### `wrangler rollback [<VERSION_ID>]`
The command that immediately flips 100% of traffic to a given version (or the previous one, if omitted) across all routes and domains, with an optional `--message`. It exists as the "big red button" — instant, total, no gradual ramp. Distinct from `versions deploy --percentage`, which is gradual. The mistake: reaching for `versions deploy` in an actual emergency when you wanted the instant, total effect of `rollback` — practice the difference on a calm afternoon, per [L08](./lessons/L08-checklists-and-rollback.md).

### `wrangler triggers deploy`
An experimental command that applies cron and route triggers separately, needed because a `versions upload` → `versions deploy` promotion flow does not automatically wire those triggers the way a plain `wrangler deploy` does. It exists to close that gap consciously rather than by accident. The mistake: promoting a version and assuming its cron/route triggers came along for free — see [L07](./lessons/L07-the-deploy-pipeline.md).

### `wrangler versions deploy`
The command that puts a specific version into service, targeted by `--version-id` or `--version-tag`, optionally splitting traffic with `--percentage`. It exists as the "release" half of the upload/deploy split, letting the exact artifact that passed staging become production. The mistake: conflating this with `wrangler rollback` — `versions deploy` can be gradual; `rollback` is always instant and total.

### `wrangler versions list` / `wrangler versions view`
Commands listing the 10 most recent versions, and showing detail on one specific version ID. They exist to identify exactly which build is a candidate for promotion or rollback. The mistake: referring to a version by a vague description ("the one from Tuesday") instead of its actual version ID in a checklist or incident writeup.

---

## Verification & Attestation

### Adversarial Pass
The Rung 9 practice of actively attacking your own isolation boundary — attempting the crossing rather than reasoning about whether it would work — and recording every attempt's command, output, and verdict. It exists because construction (building two isolated things) and knowledge (knowing exactly why they're isolated) are different achievements, and only the second survives an incident. The mistake: stopping at Rung 4-6's build-and-verify steps and treating them as sufficient without ever going back to actively attack the finished thing — see [L09](./lessons/L09-prove-it.md).

### Crossing Attempt
A single deliberate try at violating the isolation boundary — writing staging data and reading it from production, presenting a staging credential to a production dependency, deploying production with a staging-scoped token — recorded as a transcript (command, output, verdict). It exists as the atomic unit of proof this lab is built around. The mistake: describing a crossing attempt in prose ("this wouldn't work because...") instead of actually running it and pasting the refusal.

### Day-One Audit
The transferable version of this lab's method, applied to a system you didn't build: ask the three chain questions (where does data flow, what's the path from a human to a production change, who can read the secrets) about an unfamiliar estate. It exists as the payoff of Rung 10 — the lab's real product is a repeatable audit habit, not just two Workers. The mistake: running the audit as an accusatory checklist instead of a curious one — [L10](./lessons/L10-scaling-the-pattern.md) covers how to ask these questions without sounding like an auditor.

### Transcript (Proof Artifact)
The verbatim record of a verification or crossing attempt — the exact command run, its exact output, and a one-line verdict — as opposed to a summary or a claim. It exists because "I checked and it's fine" is not reproducible, and a transcript is. The mistake: paraphrasing what a command showed instead of pasting its literal output; paraphrase loses exactly the detail that would reveal a partial failure.

---

## Observability

### Health Check (Post-Deploy Signal)
The specific, named thing you hit or watch after a deploy to confirm it actually worked — a URL that returns 200, a log line, a metric threshold — decided in advance as part of the post-deploy checklist. It exists to replace "it looked fine in the dashboard" with a concrete, repeatable signal. The mistake: deploying and eyeballing the dashboard for a minute instead of defining and checking a specific signal — see [`checklists.md`](./checklists.md) and [`../slos-and-alerting/_index.md`](../slos-and-alerting/_index.md).

### Logpush (Unverified Scope)
Cloudflare's product for persisted, queryable log export beyond live `wrangler tail`. It exists conceptually as "logs after the fact" versus tail's "logs right now," but this lab does not assert its exact current config syntax or per-environment scoping — check current docs rather than trusting this guide's phrasing on Logpush specifics.

### Per-Environment Log Stream
The consequence of each environment being a distinct Worker script: its logs (via `wrangler tail`) are a separate stream by construction, never interleaved with another environment's unless you point two terminals at two names. It exists as one of the genuine isolation wins of the `[env.name]` pattern. The mistake: assuming a single tail session across "the Worker" shows everything, then missing production errors because you were tailing staging — see [L04](./lessons/L04-trace-the-data-flow.md).

---

## See Also
- Concepts and mental models behind this lab: [`concepts.md`](./concepts.md)
- Tooling reference: [`tools.md`](./tools.md)
- Debug playbook when a lesson doesn't go as expected: [`debug.md`](./debug.md)
- Copy-paste deploy/rollback checklists: [`checklists.md`](./checklists.md)
- Grading rubric: [`rubric.md`](./rubric.md)
- Theory companions: [`../environments/_index.md`](../environments/_index.md), [`../processes/environments-and-deploys/_index.md`](../processes/environments-and-deploys/_index.md), [`../release-management/_index.md`](../release-management/_index.md), [`../cicd-pipelines/_index.md`](../cicd-pipelines/_index.md), [`../zero-downtime-operations/_index.md`](../zero-downtime-operations/_index.md), [`../secrets-management/_index.md`](../secrets-management/_index.md), [`../production-access-discipline/_index.md`](../production-access-discipline/_index.md)
