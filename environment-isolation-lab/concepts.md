# Concepts — Environment Isolation Lab

Isolation is a property you **prove**, not a belief you hold. The standard this lab holds is absolute and it is not
"we're careful": at the end there must be **no mechanism** by which staging can affect production. Not a policy, not a
convention, not a habit — no wire. Every rung here ends in something deployed, configured, traced, or attacked, because
the only honest way to know whether two environments are isolated is to enumerate every possible coupling and then go
kill them one at a time, in a real account, against real URLs. The exercise is deliberately small — two Cloudflare
Workers, two domains, one afternoon of setup — precisely so that the entire chain fits in one person's head. If you
cannot hold the whole thing at this scale, you certainly cannot hold it at work; and if you can, you now have a mental
template you can lay over any estate you inherit.

The three chains you trace and re-trace at every rung are **data flow** (what reads and writes what), **access control**
(who and what can change each Worker), and **secret custody** (where credentials live, who can set them, who can read
them back). Everything else is detail. Code is code in GitHub; deployment is what makes it real — the moment a thing has
a URL, it has a blast radius, and the blast radius is the only unit of measurement that matters.

**Theory companions — read alongside, not instead of.** This guide makes you build it; those explain it:
[environments](../environments/_index.md) (the conceptual model),
[processes/environments-and-deploys](../processes/environments-and-deploys/_index.md) (the process ladder),
[release-management](../release-management/_index.md),
[cicd-pipelines](../cicd-pipelines/_index.md),
[zero-downtime-operations](../zero-downtime-operations/_index.md),
[secrets-management](../secrets-management/_index.md),
[production-access-discipline](../production-access-discipline/_index.md).

---

## Rung 1 — [Beginner] Deployment is what makes it real

**Cluster:** Getting on the internet
**Handle:** Deploy one Worker to a real, reachable URL and hit it from a device that is not your laptop.

The gap between "it runs locally" and "it is on the internet" is not a gap in code — it is a gap in consequence. Local,
nobody can reach it, nothing you do costs anything, and mistakes are invisible. Deployed, a stranger's request can hit
your handler, your logs contain someone else's IP, and a bad push is visible to the world in the time it takes Wrangler
to finish. This rung is about crossing that line deliberately and noticing the feeling: install Wrangler, `wrangler
login`, `wrangler whoami` to confirm which account you are actually pointed at (this is the single most common
foot-gun — deploying to the wrong account because you never checked), scaffold a Worker, `wrangler dev` to see it
locally, then `wrangler deploy` and open the URL on your phone.

Two setup decisions you make on purpose rather than by habit. First, config format: Cloudflare currently recommends
`wrangler.jsonc` for new projects, noting that some newer Wrangler features will only be available to JSON-config
projects — most tutorials you'll find still use `wrangler.toml`, which continues to work, so pick one knowingly and say
why in a comment. Second, don't hardcode a Wrangler version anywhere; run `wrangler --version` and record what you
actually have, because flags in this lab are version-gated and the CLI moves fast. Free-tier limits exist and are
generous enough for this entire lab, but they change — check the current pricing page rather than trusting a number
someone wrote down.

---

## Rung 2 — [Novice] Two of everything, and one of them is production

**Cluster:** Making the boundary real
**Handle:** Deploy a second Worker at a second URL, declare one production in writing, and start treating it that way.

The important move here is not technical, it's the naming. The moment you call one of them production, you take on
every piece of friction that word implies: you don't push to it casually, you don't test against it, you don't debug on
it, and you don't reach for it when you're tired. Naming is a commitment, and this rung is where you make it explicitly
— a line in the README that says which URL is production, what "production" means for this lab, and what you have
promised not to do to it.

Mechanically, the key fact is that Cloudflare Workers environments are not a soft config toggle. Declaring an
environment block (`[env.production]` in toml, or the `env` object in jsonc) causes Cloudflare to deploy a **separate,
distinct Worker named `<top-level-name>-<environment-name>`** — top-level `my-worker` plus `[env.production]` deploys a
Worker literally called `my-worker-production`. Separate script, separate URL, separate bindings, separate secrets,
separate logs. That is the physical substrate isolation will be built on, and it's why `wrangler deploy --env
production` is a different act from `wrangler deploy`. Deploy both, list them in the dashboard, curl both, and confirm
with your own eyes that they are two objects and not one object with a flag.

```mermaid
graph LR
  R[wrangler.jsonc<br/>one repo] -->|deploy| S[my-worker-staging<br/>own URL, own bindings]
  R -->|deploy --env production| P[my-worker-production<br/>own URL, own bindings]
```
*One config, two physically separate deployed Workers — the boundary is real objects, not a flag.*

---

## Rung 3 — [Novice] What isolation actually means

**Cluster:** The standard
**Handle:** Write the coupling inventory — every possible shared thing between the two — and start crossing entries off with evidence.

Isolation is not a vibe, it's a list you have finished. Make the list on paper first, before touching anything: shared
account, shared credential or API token, shared data store (KV namespace, D1 database, R2 bucket, Durable Object),
shared queue, shared cache, shared domain or zone, shared config file, shared deploy pipeline, shared observability
sink, shared third-party dependency (the same Stripe key, the same upstream API, the same email provider). Each line is
a candidate wire between staging and production. For each one you write down: does it exist here, and if so what did I
do to cut it, and what command proves it's cut.

Be honest about what environment blocks do and do not buy you. Separate Workers per environment give real workload
isolation — separate scripts, bindings, secrets, URLs, logs. What they do **not** isolate is anything account-level:
billing and usage counters roll up to the same account, the account's API-token surface is shared, and account-wide
settings apply to both. `[env.production]` is a deployment boundary, not a security boundary. Genuine hard isolation —
separate blast radius, separate quota pools, separate credentials that literally cannot address the other side —
requires **separate Cloudflare accounts**. This rung is where you decide, in writing, which couplings you are cutting
now, which you are accepting for the lab, and which you would refuse to accept at work. Naming an accepted risk is
engineering; not noticing it is not.

---

## Rung 4 — [Intermediate] Trace the data flow

**Cluster:** Chain one — data
**Handle:** Diagram every read and write path for both environments, then prove empirically that no path crosses.

Bindings are where this gets sharp, because Wrangler's inheritance rules contain a trap that silently produces the exact
failure this lab is about. Most top-level settings inherit into environment blocks — but **bindings and environment
variables do not**. Cloudflare states it plainly: bindings and environment variables are non-inheritable and must be
specified per environment. So `vars`, `secrets`, `kv_namespaces`, `d1_databases`, `r2_buckets`, `durable_objects`,
`services`, and `queues` must each be re-declared inside every environment block, pointing at *different underlying
resources*. Define a KV namespace once at the top level and assume both environments get it, and you get either nothing
bound or — worse, in a hand-rolled setup — two environments addressing one namespace.

So: create separate resources per environment (separate KV namespace ids, separate D1 database ids, separate R2 bucket
names), declare them per environment, and then go prove it. Write a distinctive value through the staging Worker, read
through the production Worker, and confirm the miss. Do it in both directions. Then extend the trace outward to things
the config doesn't cover: which external API does each environment call, which credentials does it present, and where do
its logs land. `wrangler tail` attaches to one deployed Worker script by name, so tailing is inherently per-environment
— point it at `my-worker-staging` and at `my-worker-production` and confirm each stream contains only its own traffic.
The artifact of this rung is a diagram plus a transcript of the crossing attempts failing.

```mermaid
graph TD
  subgraph staging
    WS[my-worker-staging] --> KS[(KV: staging ns)]
    WS --> DS[(D1: staging db)]
    WS --> AS[upstream API<br/>staging credential]
  end
  subgraph production
    WP[my-worker-production] --> KP[(KV: prod ns)]
    WP --> DP[(D1: prod db)]
    WP --> AP[upstream API<br/>prod credential]
  end
  WS -. no binding exists .-x KP
```
*Every arrow is a declared binding; the dotted line is the one you must prove cannot be drawn.*

---

## Rung 5 — [Intermediate] Trace the access-control chain

**Cluster:** Chain two — access
**Handle:** Write down every hop from a human being to a production change, then remove one hop and watch a deploy fail.

Ask the question exactly: what is the complete sequence by which a person causes production to change? It runs
something like — a human authenticates to something, that something holds or mints a credential, that credential carries
a scope, that scope permits a specific API call, that call replaces the running script or the DNS record in front of it.
Every hop in that chain is a link that can break, be stolen, or be over-granted, and most real incidents are a hop
somebody never wrote down.

Cloudflare's model is API tokens scoped to specific permission groups at account or zone level. For steady-state
redeploys of a Worker whose resources already exist, `Account · Workers Scripts · Edit` is sufficient; a first deploy
that provisions bindings additionally needs edit on each resource type in play (Workers KV Storage, D1, R2 as
applicable). The discipline is to scope the token to the single account and grant only what the deploy recipe actually
needs — not the broad template token, which is the path of least resistance and therefore the one you'll take unless
you decide otherwise now. The proof step is the one people skip: mint a deliberately under-scoped token, run a deploy
with it, and read the error. A permission boundary you have never seen refuse anything is a permission boundary you're
assuming, and this lab does not run on assumptions. Also trace the DNS hop — whoever can repoint the domain can replace
production without touching the Worker at all. Companion reading: [production-access-discipline](../production-access-discipline/_index.md),
[authorization](../authorization/_index.md).

```mermaid
graph LR
  H[human] --> A[auth to CF or CI]
  A --> T[API token<br/>scoped permission groups]
  T --> D[deploy call]
  D --> W[production Worker]
  H2[human] --> DNS[zone / DNS control] --> W
```
*Two independent routes to changing production; the second one is the one that gets forgotten.*

---

## Rung 6 — [Intermediate] Secret custody in practice

**Cluster:** Chain three — secrets
**Handle:** Set distinct secrets per environment, then demonstrate that the staging secret is rejected by the production dependency.

Secrets on Workers are per-Worker, not per-account, and they are set out-of-band from the config file — `wrangler secret
put <KEY>`, which prompts for the value on stdin and never accepts it as a CLI argument, precisely so it can't leak into
shell history or the process list. Because environments are separate Workers, secrets are per-environment: use
`-e/--env <name>` on `secret put` and `secret delete`, or the versions-scoped variants when you're managing secrets
alongside versioned deploys. `wrangler secret bulk` loads many at once from a JSON or `.env` file. And the fact that
does the most teaching here: **secret values cannot be read back**. `wrangler secret list` shows key names only. A
well-built secret store is write-only from the operator's side, which means "verify the secret is correct" can never
mean `cat` — it means re-put it, or exercise it against the dependency and observe the result.

That constraint drives the whole custody design. Rotation is re-put plus redeploy, not edit-in-place. Recovery from a
lost secret is regeneration at the source of truth (the upstream provider), not retrieval from Cloudflare. And the proof
this rung demands is the sharpest one in the lab: give staging and production genuinely different credentials to some
dependency you control, then take the staging credential and try to authenticate against the production dependency.
Watch it be refused. If it is not refused — if the two environments share a credential that happens to work in both —
you do not have secret isolation, you have a shared key with two names. Distinguish this from `vars`, which are
plaintext config living in the config file and are fine for hostnames and feature toggles but are not secrets and must
never be treated as such. Companion: [secrets-management](../secrets-management/_index.md), [data-custody](../data-custody/_index.md).

---

## Rung 7 — [Advanced] The deploy pipeline

**Cluster:** Retiring the laptop
**Handle:** Move both deploys into CI with environment-scoped tokens and a production approval gate; then revoke your laptop's ability to deploy production.

The laptop deploy is a habit to retire, not a tool to keep as a backup. While `wrangler deploy` from your machine works,
production's access-control chain terminates in whatever your shell happens to have — an unauditable, un-scoped,
un-revocable link. Moving to CI replaces that with a named credential, a log, and a place to put an approval. Build the
pipeline so that staging deploys automatically on merge and production requires an explicit human gate, with two
different tokens: the staging job's token must be incapable of touching production, and you should prove that by
running the production deploy step with the staging token once and reading the refusal.

The second idea is promotion of an immutable artifact rather than rebuilding per environment. Wrangler supports this
directly: `wrangler versions upload` creates a version **without** deploying it, and `wrangler versions deploy` then
puts a specific version into service (by `--version-id` or `--version-tag`). That lets the exact bytes that passed
staging be the exact bytes that become production, instead of two independent builds that you merely believe are the
same. Note the wrinkle that when you deploy via `versions upload`, cron and route triggers are applied separately
(`wrangler triggers deploy` — experimental), so a promotion-based pipeline needs that step consciously rather than
assuming a plain `deploy` did it. Companions: [cicd-pipelines](../cicd-pipelines/_index.md),
[github-actions](../github-actions/_index.md), [release-management](../release-management/_index.md).

```mermaid
graph LR
  M[merge to main] --> U[versions upload<br/>immutable artifact]
  U --> SD[versions deploy → staging]
  SD --> G{human approval}
  G -->|approved| PD[versions deploy → production<br/>same version id]
  PD --> RB[rollback available]
```
*Build once, promote the same version; the gate is the only thing between staging and production.*

---

## Rung 8 — [Advanced] Checklists, and rollback as a button

**Cluster:** Making the deploy boring
**Handle:** Write [./checklists.md](./checklists.md) as a real artifact, then execute a rollback against production and time it.

Ben asked for deploy checklists, so this rung produces them as files you actually run, not prose about the value of
checklists. Four of them: pre-deploy (what must be true before you start — tests green, artifact identified, rollback
target known, someone awake), deploy (the literal command sequence with the verification after each step), post-deploy
(health check hit, logs tailed, the specific signal that says it worked), and rollback (the exact commands, in order,
that a tired person can follow at 2am). The defining rule is that **the rollback trigger is defined before the deploy
starts** — you decide in advance what observation makes you roll back, because deciding that mid-incident is how people
talk themselves into waiting.

Cloudflare gives you real affordances to build on. `wrangler versions list` and `wrangler versions view` tell you what
exists; `wrangler deployments list` and `wrangler deployments status` tell you what is currently serving and how traffic
is split. `wrangler rollback [VERSION_ID]` immediately flips 100% of traffic to the named version (or the previous one
if you omit the id) across all routes and domains — that's instant, and it is a different thing from a gradual rollout,
which is `wrangler versions deploy` with `--percentage` splitting traffic across versions. Both are worth exercising,
but understand which is which before you need one. Whether gradual deployments are available on the completely free
plan is not something I can confirm — check current Cloudflare docs before designing a checklist around it. Rehearse
the rollback on production, on purpose, on a calm afternoon, and write down the wall-clock time it took; an untested
rollback path is a plan, not a capability. Companion: [zero-downtime-operations](../zero-downtime-operations/_index.md).

---

## Rung 9 — [Expert] Prove it

**Cluster:** The adversarial pass
**Handle:** Actively attack your own boundary, document each attempt failing, and publish a written isolation attestation.

Everything so far has been construction. This rung is destruction, and it's where belief converts into knowledge. Take
the coupling inventory from Rung 3 and try, seriously, to make staging affect production. Write to staging KV and read
from production. Present the staging credential to the production dependency. Use the staging deploy token to deploy
production. Delete a staging binding and see whether production notices. Delete a production secret and restore it —
timing the recovery, since you already know you cannot read the old value back. Point the staging Worker at production's
URL and confirm that reaching it over the public internet gets you exactly the treatment any stranger gets, and nothing
more. Each attempt gets a transcript: command, output, verdict.

The output artifact is an **isolation attestation** — a short document that says, for each coupling on the inventory,
what the mechanism would have been, what was done to eliminate it, and the specific evidence that it's gone, dated and
signed by you. The couplings you could not eliminate (shared account, shared billing, shared token surface) get listed
as accepted with an explicit reason. This is a genuinely rare document and it is the thing you can put in front of an
interviewer, because it demonstrates the difference between someone who set up two environments and someone who knows
what their boundary is made of. Companions: [threat-modeling](../threat-modeling/_index.md),
[engineering-safely](../engineering-safely/_index.md), [incident-response](../incident-response/_index.md).

---

## Rung 10 — [Master] Scaling the pattern

**Cluster:** From two Workers to a real estate
**Handle:** Reproduce the topology as code, then apply the audit to an estate you did not build and write the findings up.

Two Workers taught you the shape; a real estate asks you where to spend. The first structural decision is separate
accounts versus separate projects within one account — you now know from Rung 3 exactly what that buys (billing and
quota separation, credential surface separation, blast-radius separation) and exactly what it costs (more accounts to
administer, more tokens, more places for drift). The second is making environments a first-class concept in
infrastructure-as-code rather than a hand-maintained config file, so that "staging and production are the same except
for these six values" is a property the tooling enforces rather than a thing you check
([terraform](../terraform/_index.md), [design-docs-adrs](../design-docs-adrs/_index.md)).

The third thing changes everything: a database. Workers with KV and D1 kept the data story simple, but a real system
has schema migrations, seed and anonymized data, backup and restore, and the perennial temptation to point staging at a
production replica "just for this one debugging session." That temptation is the single most common real-world hole in
otherwise good isolation, and the answer has to be structural, not disciplinary
([database-migrations-schema-evolution](../database-migrations-schema-evolution/_index.md),
[multi-tenancy](../multi-tenancy/_index.md)). Finally, turn the whole thing outward: on day one at a job, or in an
interview, you can now ask the three chain questions — where does data flow, what's the path from a human to a
production change, who can read the secrets — and grade the answers. Most estates fail on the second and third. Knowing
which questions expose that, and asking them without sounding like an auditor, is the actual master-level skill.

```mermaid
graph TD
  L[the two-Worker lab] --> A[separate accounts vs projects]
  L --> I[environments in IaC]
  L --> D[data: migrations, seeds, restore]
  A & I & D --> X[audit an estate you did not build]
```
*The lab is a template; mastery is laying it over someone else's system and seeing the gaps.*
