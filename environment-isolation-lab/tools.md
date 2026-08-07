---
title: Environment Isolation Lab — Tools
---

# Tools

This is the toolbox for the lab, not the theory. If you want the conceptual case for
environments, read [../environments/_index.md](../environments/_index.md) first. If you want the
mature org-level process ladder this lab is a miniature of, read
[../processes/environments-and-deploys/_index.md](../processes/environments-and-deploys/_index.md).
Everything below exists to answer one question at a time as you build: which tool proves which
link in the chain — data flow, access control, secret custody?

## Toolbox at a glance

| Tool | What it's for in this lab | Primary lesson |
|---|---|---|
| Wrangler CLI | Deploy, configure environments, manage secrets, tail logs, roll back | All rungs |
| Cloudflare dashboard | Visual cross-check that two Workers really are two objects; token creation | L02, L05 |
| `wrangler.jsonc` / `.toml` + `[env.name]` | The mechanical device that makes "two environments" real | L02, L03, L04 |
| `wrangler tail` | Prove log streams don't mix between environments | L04 |
| API tokens (permission groups) | Scope who/what can change production; break one on purpose | L05, L07 |
| GitHub Actions | Move deploys off your laptop, scope tokens per job | L07 |
| `curl` | The blunt instrument for boundary testing — hit a URL and see what answers | L01, L04, L05, L06, L09 |
| DNS lookup tool (`dig`/`nslookup`/`whois`) | Trace the second access route — who can repoint production without touching the Worker | L05 |
| IaC for Cloudflare (Terraform) | Reproduce the topology as code so drift is enforced by tooling | L10 |
| Diagramming (Mermaid/pen-and-paper) | Draw the three chains so they fit in your head | L03, L05, L07, L10 |

## The core tools, deeply

### Wrangler CLI

Wrangler is the entire mechanism of this lab. Nearly every rung is "run a Wrangler command,
then verify with another Wrangler command."

Core flow:
- `wrangler login` / `wrangler logout` — auth against your Cloudflare account.
- `wrangler whoami` (flags `--account`, `--json`, `-e/--env`) — confirms which account you're
  actually pointed at. Run this before every deploy in this lab; it's the single cheapest guard
  against deploying to the wrong account.
- `wrangler init [<NAME>]` (flags `--yes`, `--from-dash <WORKER_NAME>`) — scaffolds a new Worker
  via the C3 tool.
- `wrangler dev [<SCRIPT>]` (flags `--port`, `--env`, `--remote`, `--tunnel`, `--test-scheduled`)
  — local loop. `--remote` swaps local emulation for live Cloudflare resources, which matters
  once you have real per-environment KV/D1 bound.
- `wrangler deploy [<PATH>]` (flags `--env`, `--dry-run`, `--temporary`, `--tag`, `--message`) —
  the moment code becomes a running Worker. `--dry-run` is a good pipeline smoke check (L07).
- `wrangler delete [<SCRIPT>]` (flags `--name`, `--env`, `--dry-run`) — tears one environment's
  Worker down without touching the other, which is itself a small isolation proof.

**`wrangler publish` no longer exists.** If you see it in an old tutorial, mentally substitute
`wrangler deploy`. Don't go looking for a compatibility flag; there isn't a documented one.

Secrets (per-Worker, so per-environment — see L06 for the full custody story):
- `wrangler secret put <KEY>` — prompts on stdin, never accepts the value as a CLI argument. This
  is deliberate: it keeps secret values out of shell history and the process list.
- `wrangler secret delete <KEY>`
- `wrangler secret list` (`--format json|pretty`) — key names only, never values.
- `wrangler secret bulk <FILE>` — up to 100 secrets per request from JSON or `.env`; a `null`
  value in JSON deletes that key (needs Wrangler ≥4.97.0).
- All of the above take `-e/--env <name>` to target a specific environment's Worker. There's also
  a newer `wrangler versions secret put/delete/bulk` family for per-version secret management
  alongside gradual deployments.

Versions, deployments, rollback (min Wrangler 3.40.0 for this family):
- `wrangler versions upload [<PATH>]` (`--tag`, `--message`, `--upload-source-maps`) — builds a
  version without deploying it. This is the artifact-promotion primitive for L07: staging and
  production can point at the *same uploaded version id* instead of separate builds.
- `wrangler versions deploy [VERSION-SPECS]` (`--version-id`, `--percentage`, `--version-tag`) —
  puts a specific version into service, optionally splitting traffic across versions.
- `wrangler versions list` / `wrangler versions view <VERSION-ID>` — recent versions and detail.
- `wrangler deployments list` / `wrangler deployments status` — what's currently serving and the
  current traffic split.
- `wrangler rollback [<VERSION_ID>]` (`--message`) — **immediately** flips 100% of traffic to the
  given version, or the previous one if omitted, across all routes/domains. This is instant and
  different in kind from a gradual `versions deploy --percentage` split. L08 makes you rehearse
  this for real and time it.

Observability:
- `wrangler tail [WORKER]` (`--format json|pretty`, `--status ok|error|canceled`, `--search
  <string>`, `--sampling-rate <number>`) — attaches to one deployed Worker *by name*. Because each
  environment is a physically distinct Worker script, tail is inherently per-environment: you
  point it at `my-worker` or `my-worker-staging`, never both at once. That's the mechanic L04 uses
  to prove log streams don't mix.
- Workers Logs / Logpush exist as the persisted, queryable layer beyond live `tail`, but exact
  current config syntax is not confirmed here — check the docs before designing anything around it.

Other useful commands: `wrangler types [<PATH>]` (generates TS defs from bindings; `--env`,
`--include-runtime`, `--strict-vars`, `--check`), `wrangler triggers deploy` (experimental —
applies cron/route triggers separately when you're using `versions upload`-based promotion, see
L07), `wrangler check startup`.

**Power move:** `wrangler tail <name> --search <string>` lets you fire a distinctive marker
request and watch it appear in exactly one environment's stream — cheap, immediate proof for L04
and L09.

**Blind spot:** Wrangler will happily run against whatever account `wrangler whoami` currently
resolves to. It has no built-in concept of "you meant staging" versus "you meant production" —
that's entirely encoded in `--env` and your own naming discipline. A missed `--env` flag is the
single most common way to accidentally deploy or read the wrong environment.

### The Cloudflare dashboard

The visual counterpart to Wrangler. Use it in L02 to physically see, with your own eyes, that
`my-worker` and `my-worker-production` are two separate rows in the Workers list with separate
URLs, and in L05/L07 to create and scope API tokens (Account/Zone permission groups — see below).

**Power move:** the dashboard is the fastest way to *see* the account-level things that don't
separate by environment — one account, one billing page, one token-management screen — which is
exactly the honesty L03 asks you to hold onto.

**Blind spot:** the dashboard makes ad-hoc manual changes easy (edit a var, rotate a secret,
click deploy) — which is also how it quietly becomes a second, undocumented deploy path that
bypasses whatever pipeline you built in L07. If a change happened in the dashboard, it isn't in
git, and your "code is code in GitHub, deployment is what makes it real" story has a hole in it.

### wrangler config + `[env.name]` (the mechanical core)

This is the single most load-bearing fact in the whole lab: defining `[env.production]` (toml) or
`"env": {"production": {...}}` (jsonc) makes Cloudflare deploy a **separate, physically distinct
Worker** named `<top-level-name>-<environment-name>` — top-level `my-worker` plus
`[env.production]` deploys a Worker literally called `my-worker-production`, with its own URL,
bindings, secrets, and logs. It is not a soft toggle inside one Worker.

Cloudflare currently recommends `wrangler.jsonc` for new projects (some newer features are
JSON-config only); `.toml` still works and is what most existing tutorials use. Pick one on
purpose in L01 rather than by habit, and write down which and why.

The gotcha that eats an evening if you don't know it going in: most general settings (routes,
`workers_dev`) **inherit** from top-level into an environment block, but `vars`, secrets, and
every binding type (`kv_namespaces`, `d1_databases`, `r2_buckets`, `durable_objects`, `services`,
`queues`, `hyperdrive`) do **not**. Cloudflare states this directly: "bindings and environment
variables are non-inheritable, and must be specified per environment." Defining a KV binding only
at the top level and assuming both environments share it is the classic mistake — silently, one
or both environments end up pointing at nothing. L04 is built entirely around proving this the
hard way, on purpose, safely.

Binding config keys (all per-environment, see L04):
- KV: `[[kv_namespaces]]` → `binding`, `id`
- D1: `[[d1_databases]]` → `binding`, `database_name`, `database_id`
- R2: `[[r2_buckets]]` → `binding`, `bucket_name`
- Durable Objects: `[[durable_objects.bindings]]` → `name`, `class_name`, plus a `[[migrations]]`
  block the first time a class appears
- Queues: `[[queues.producers]]` → `binding`, `queue`; `[[queues.consumers]]` → `queue`,
  `max_batch_size`
- Hyperdrive: `[[hyperdrive]]` → `binding`, `id`

Two attachment mechanisms for URLs: Routes (manual, against an existing DNS zone, pattern like
`example.com/*`) and Custom Domains (`custom_domain = true` inside a `routes` entry — Cloudflare
auto-provisions the DNS record and cert). Whether Custom Domains need a paid plan or
Cloudflare-managed nameservers is unconfirmed here — design the lab's exercises on `*.workers.dev`
unless you've personally confirmed otherwise.

**Power move:** `[env.name]` blocks let you keep the entire two-environment topology in one file,
one diff, one PR — the isolation is in the deploy behavior, not in maintaining two separate repos.

**Blind spot:** the same file structure that makes intent easy to read also makes a
copy-paste mistake easy to ship — pasting a `[[kv_namespaces]]` block from `[env.production]`
into a new `[env.staging]` without changing the `id` silently reunites two environments you
thought you'd split. L04's whole job is to catch exactly this.

### API tokens and permission scoping

Cloudflare's access model is tokens scoped to specific **permission groups** at Account or Zone
level (e.g. "Account · Workers Scripts · Edit"). For a steady-state redeploy of a Worker whose
KV/D1/R2 resources already exist, `Account · Workers Scripts · Edit` is enough. A first deploy
that auto-provisions bindings additionally needs edit rights on each resource type in play
(`Account · Workers KV Storage · Edit`, `Account · D1 · Edit`, `Account · Workers R2 Storage ·
Edit`). Best practice: scope a token to the single account you're deploying to and grant only what
the deploy recipe actually needs, not a broad "Edit Cloudflare Workers" template token.

This is the mechanism L05 asks you to break on purpose: mint a deliberately under-scoped token,
run a deploy with it, and paste the refusal into your writeup. Cross-link
[../production-access-discipline/_index.md](../production-access-discipline/_index.md) and
[../authorization/_index.md](../authorization/_index.md) for the general theory of least-privilege
access.

**Power move:** a token scoped to exactly one permission group is a cheap, disposable way to
*ask Cloudflare a factual question* — "can this identity do X?" — instead of reasoning about it.

**Blind spot:** tokens live at the account level regardless of which environment they're "for."
There's no Cloudflare-native concept of a token that's scoped to `my-worker-staging` and
categorically cannot touch `my-worker-production` if both are Workers Scripts in the same
account — the separation you get is by resource-type permission, not by environment name. That's
exactly the ceiling L03 asks you to be honest about.

### GitHub Actions

Where L07 moves both deploys once your laptop's ad-hoc `wrangler deploy` habit is retired. The
concrete proof step: give the staging job's workflow a token scoped only to staging-relevant
permissions, then deliberately try to run the *production* step with that same token and capture
the refusal. Cross-link [../cicd-pipelines/_index.md](../cicd-pipelines/_index.md) and
[../github-actions/_index.md](../github-actions/_index.md) for the general CI/CD material this
lab doesn't re-teach.

**Power move:** CI is the natural place to enforce "the exact bytes that passed staging become
production" via `wrangler versions upload` + `wrangler versions deploy --version-id`, rather than
rebuilding per environment and hoping the builds matched.

**Blind spot:** a CI workflow file lives in the same repo as the application code. If the
workflow itself can be edited by anyone who can open a PR, and merging to main auto-triggers a
production deploy, you've built a new, subtler path from "someone edited a YAML file" to
"production changed" — worth tracing explicitly as part of L05's access-chain exercise, not
assumed away because "it's CI, it's fine."

### curl

The blunt, honest instrument for every boundary test in this lab. `curl -i <url>` shows you status
and headers with one command, `curl -s <url>` gives you just the body for scripting a check. Every
"hit the live URL," "confirm the read misses," and "confirm a stranger's treatment" step in L01,
L04, L05, L06, and L09 reduces to a curl call plus reading the response honestly instead of
assuming.

**Power move:** curl from a device that is not your laptop (L01's explicit instruction) — it
catches "works because I'm on the same network / have a cached DNS entry" false positives.

**Blind spot:** curl only tells you what the *edge* returns. If production's Worker silently
falls back to some default when a binding is missing (rather than erroring), curl will show you a
200 that looks fine while masking that isolation actually failed. Read response bodies, not just
status codes.

### A DNS lookup tool (`dig`, `nslookup`, or `whois`)

L05's "second, forgotten route": whoever controls DNS/the zone can repoint production without
touching the Worker at all — no deploy, no token scoped to Workers Scripts, nothing in your
Wrangler-shaped access-control trace. `dig <domain>` or `nslookup <domain>` shows you what's
currently resolving and where; use it to confirm which zone your production URL actually lives
in and who has edit rights over that zone. Cross-link [../dns/_index.md](../dns/_index.md) and
[../networking/_index.md](../networking/_index.md) for the mechanics beyond this lab's scope.

**Power move:** running a DNS lookup during L05 is often the moment the access-control diagram
grows a second arrow you hadn't drawn — the person with zone-edit rights is a second route to
"production changed" that a Workers-Scripts-scoped token doesn't touch at all.

**Blind spot:** DNS results are cached at multiple layers (resolver, OS, browser). A `dig` result
straight from the authoritative nameserver can look different from what a curl a minute later
actually hits, especially right after a change — don't mistake a stale cache for isolation.

### IaC for Cloudflare (Terraform)

Not needed until L10. Once the two-environment pattern is proven by hand, Terraform (or another
IaC tool) is how "staging and production are identical except these six named values" becomes
something enforced by tooling instead of checked by a human re-reading two config blocks side by
side. Cross-link [../terraform/_index.md](../terraform/_index.md) for the general tool and
[../design-docs-adrs/_index.md](../design-docs-adrs/_index.md) for documenting the decision to
adopt it.

**Power move:** IaC turns "did staging and production actually diverge only where intended" from
a manual diff you might skip into a plan-and-apply step that fails loudly on unexpected drift.

**Blind spot:** IaC state files themselves are a new shared artifact — if one state file spans
both environments, you've reintroduced a coupling the whole lab was built to eliminate. Reproduce
the L03 coupling-inventory discipline against your own IaC setup, don't assume tooling is
automatically isolation-safe.

### A plain diagramming tool (Mermaid or pen-and-paper)

Every rung that ends in a chain (data flow in L04, access control in L05, deploy/promote/rollback
in L07 and L08, the three-chain audit in L10) is worth drawing, not just describing in prose. A
picture that fits on one page is also the fastest way to notice a missing arrow — the DNS route in
L05, the shared account arrow in L03. Mermaid is used throughout this guide's lesson files; a
whiteboard photo works exactly as well if that's faster for you.

**Power move:** draw the diagram *before* you build, then again *after*, and diff them by eye —
new arrows that appeared are new coupling you didn't intend.

**Blind spot:** a diagram only documents what you thought to draw. It's a communication tool, not
a verification tool — the actual proof is still the command output in L04/L05/L06/L09, not the
picture.

## Choosing under pressure

**Production is behaving oddly — what do I open first, and what must I NOT do?**

1. **First: `wrangler tail <production-worker-name>`.** It's read-only, it's immediate, and
   because tail is inherently per-environment, you know for certain you're watching production's
   own traffic, not a mixed stream.
2. **Second: `wrangler deployments status`** to see the current traffic split, then
   `wrangler deployments list` / `wrangler versions list` to see what's recently changed. You want
   to know *what's serving* before you touch anything.
3. **If a bad version is confirmed live: `wrangler rollback [<VERSION_ID>]`.** This is the button
   L08 makes you rehearse specifically so it isn't the first time you've pressed it. Instant,
   whole-traffic, not gradual.
4. **Do NOT** run `wrangler secret put` against production "just to check" a value — secret values
   can't be read back, so putting a wrong or placeholder value while investigating destroys the
   real one with no recovery except regenerating it upstream. Verifying a secret means exercising
   it or re-putting the known-correct value, never poking at it experimentally.
5. **Do NOT** deploy a fix straight from your laptop with `wrangler deploy --env production` if
   L07's pipeline exists precisely to prevent that. An emergency is exactly when the temptation to
   route around your own access control is highest, and exactly when doing so is most likely to
   ship an unreviewed change.
6. **Do NOT** assume the Worker is the whole story — check DNS (L05's second route) if the
   symptom looks like production is serving something that isn't even your deployed Worker.

## Setup that pays rent

One-time investments from early in the lab that keep paying off through the later rungs:

- **Scoped API tokens per environment**, created once in L05/L07 and reused rather than
  re-minted ad hoc: a narrow staging-deploy token and a narrow production-deploy token, each
  granted only the permission groups their job needs.
- **A deploy workflow** (L07) that promotes one built version between environments rather than
  rebuilding per environment — the artifact you tested is the artifact you ship.
- **`wrangler tail` aliases** for each environment's exact Worker name (e.g. a shell alias
  `tail-stage` → `wrangler tail my-worker-staging`, `tail-prod` → `wrangler tail
  my-worker-production`) so watching the right stream is a two-second habit instead of a
  copy-pasted name you might mistype under pressure.
- **Naming conventions that make a wrong-environment slip visible at a glance** — the
  `<name>-<environment>` pattern Cloudflare enforces already does most of this; extend it
  consistently to KV namespace names, D1 database names, and token names so nothing in your setup
  has an ambiguous label.
- **The Rung 3 coupling inventory itself, kept up to date** — the moment you add a new binding,
  queue, or third-party dependency, it belongs on that list before it ships, not discovered later
  during an L09-style adversarial pass.

## See also

- [../environments/_index.md](../environments/_index.md) — the conceptual guide to environments this lab makes you build
- [../processes/environments-and-deploys/_index.md](../processes/environments-and-deploys/_index.md) — the mature process ladder this lab is a miniature of
- [../release-management/_index.md](../release-management/_index.md)
- [../cicd-pipelines/_index.md](../cicd-pipelines/_index.md)
- [../github-actions/_index.md](../github-actions/_index.md)
- [../zero-downtime-operations/_index.md](../zero-downtime-operations/_index.md)
- [../secrets-management/_index.md](../secrets-management/_index.md)
- [../production-access-discipline/_index.md](../production-access-discipline/_index.md)
- [../authorization/_index.md](../authorization/_index.md)
- [../dns/_index.md](../dns/_index.md)
- [../networking/_index.md](../networking/_index.md)
- [../terraform/_index.md](../terraform/_index.md)
- [../design-docs-adrs/_index.md](../design-docs-adrs/_index.md)
- [./checklists.md](./checklists.md) — the copy-paste deploy/rollback checklists this lab produces as an artifact
- [./concepts.md](./concepts.md)
- [./rubric.md](./rubric.md)
