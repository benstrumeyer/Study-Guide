# Trace the Data Flow — Prove No Read or Write Crosses

> Give staging and production their own storage, write a distinctive value on one side, and prove — with a failed
> read, not a promise — that the other side never sees it.

**Tier:** Intermediate
**Lesson handle:** L04-trace-the-data-flow

## TL;DR

Add a KV namespace and a D1 database to your two Workers (from
[L02](./L02-two-of-everything.md)), but give staging and production *different* namespace/database IDs. This is not
automatic: Cloudflare does not inherit bindings or `vars` from the top-level config into an `[env.name]` block — you
must declare `[[kv_namespaces]]` and `[[d1_databases]]` again, inside each environment, pointing at different
resources. Get this wrong and the common failure isn't a crash — it's silence: both environments quietly share (or
one quietly points at nothing). Then prove the boundary the only way that counts: write a marked value through
staging, try to read it through production, watch it miss. Do the same with `wrangler tail` against logs. Ship a
diagram and a transcript as the artifact — this rung is where "isolation" stops being a claim and starts being a
receipt from [L03](./L03-what-isolation-means.md)'s inventory.

## Intuition

You already know this failure mode from ordinary software: a shared global, a singleton cache, a `.env` file two
processes both read. The bug isn't in the code that uses the value — it's in the wiring that decided two things
which should be separate would share a source. Cloudflare environments have the exact same trap, just at the
infrastructure layer instead of the variable layer, and it's sneakier because the top-level config *does* inherit
most things — routes, `workers_dev`, general settings — so it's natural to assume bindings inherit too. They don't.
This lesson is about the one line in the docs that matters most for this whole guide: bindings and vars are
non-inheritable, full stop, and if you don't re-declare them per environment you either get a hard failure (binding
doesn't exist) or — worse — a soft one, where staging and production both happen to reference the same underlying
KV namespace because you copy-pasted an ID and forgot to change it. Silence is worse than a crash here, because
silence is a boundary that has already failed and nobody noticed.

## What's actually happening

Recall from L02: `[env.production]` doesn't retag your Worker, it deploys a second, distinct Worker script named
`<name>-production`. That's true for the *code*. Storage bindings are a second, independent axis, and the rule is
different: **most general settings inherit from top-level into an environment block, but bindings
(`kv_namespaces`, `d1_databases`, `r2_buckets`, `durable_objects`, `queues`, `hyperdrive`) and `vars`/secrets do
not.** Cloudflare states this plainly: bindings and environment variables are non-inheritable and must be specified
per environment.

Concretely, if your top-level config has:

```toml
name = "my-worker"

[[kv_namespaces]]
binding = "MY_KV"
id = "abc123-dev-namespace"
```

and you add an `[env.production]` block with *no* `[[env.production.kv_namespaces]]` entry, production does not
inherit `MY_KV` pointed at `abc123-dev-namespace`. Depending on Wrangler version and exact config, you'll either get
a deploy-time or runtime error that the binding doesn't exist, or — the dangerous case — you'll have copied the
top-level block into the environment block by habit and left the *same* `id` in both places, in which case both
environments are now durably wired to the same KV namespace and every read/write from either side lands in one
shared bucket. Nothing crashes. The isolation is just gone.

The fix is mechanical once you see it: every environment gets its **own** `[[kv_namespaces]]` entry with its own
`id`, its own `[[d1_databases]]` entry with its own `database_id`, and so on for every binding type you use. Same
`binding` name (so your code doesn't need `if (env === 'production')` branches to know what to call it) — different
underlying resource. That's the whole pattern, and it's the same pattern for R2 buckets, Durable Object bindings,
queues, and Hyperdrive.

```mermaid
flowchart TB
    subgraph Config["wrangler config (one file)"]
        direction TB
        TOP["top-level: name, routes, workers_dev\n(inherits ↓)"]
        ENVS["env.staging block\nenv.production block\n(bindings/vars: NOT inherited —\nmust be re-declared here)"]
    end

    subgraph Staging["Worker: my-worker-staging"]
        SKV[("KV: stage-namespace-id")]
        SD1[("D1: stage-db-id")]
    end

    subgraph Prod["Worker: my-worker-production"]
        PKV[("KV: prod-namespace-id")]
        PD1[("D1: prod-db-id")]
    end

    TOP --> ENVS
    ENVS -->|binds MY_KV, MY_DB| Staging
    ENVS -->|binds MY_KV, MY_DB| Prod
    Staging -. "forbidden: staging worker\nreading prod's KV/D1 id" .-> PKV
    Staging -. forbidden .-> PD1

    style Staging fill:#1f6feb22,stroke:#1f6feb
    style Prod fill:#da363322,stroke:#da3633
```
*Same binding names, different underlying resource IDs per environment — the dotted lines are the reads/writes that must never happen.*

## Build it (do this now)

You're extending the two Workers from L02. Work through both KV and D1 so you've seen the pattern apply to a
key-value store and a relational one.

### 1. Create two KV namespaces (one per environment)

```bash
wrangler kv namespace create MY_KV --env staging
wrangler kv namespace create MY_KV --env production
```

Each command prints a namespace `id`. Write both down — you'll paste them into config next. If your Wrangler
version doesn't accept `--env` on this subcommand, create two namespaces with distinct names instead (e.g.
`my-worker-staging-kv`, `my-worker-production-kv`) and use whichever IDs come back; the goal is two physically
separate namespaces, however you get there — confirm the current command shape in the Cloudflare docs if it
differs from this.

### 2. Wire them into the config — per environment, not top-level

In `wrangler.jsonc` (or `.toml` — the pattern is the same, only the syntax differs):

```toml
name = "my-worker"

[env.staging]
route = "staging.example.workers.dev/*"

[[env.staging.kv_namespaces]]
binding = "MY_KV"
id = "STAGING_NAMESPACE_ID_HERE"

[env.production]
route = "example.workers.dev/*"

[[env.production.kv_namespaces]]
binding = "MY_KV"
id = "PRODUCTION_NAMESPACE_ID_HERE"
```

Notice there is no top-level `[[kv_namespaces]]` block at all in this version — that's deliberate, so there's
nothing ambiguous to accidentally inherit. If you want a "local dev" top-level binding too, that's fine, but keep
its `id` a third, separate namespace, not a stand-in for either environment.

### 3. Create two D1 databases and repeat the pattern

```bash
wrangler d1 create my-worker-staging-db
wrangler d1 create my-worker-production-db
```

Each prints a `database_id`. Add both, per environment:

```toml
[[env.staging.d1_databases]]
binding = "MY_DB"
database_name = "my-worker-staging-db"
database_id = "STAGING_DB_ID_HERE"

[[env.production.d1_databases]]
binding = "MY_DB"
database_name = "my-worker-production-db"
database_id = "PRODUCTION_DB_ID_HERE"
```

### 4. Write a tiny handler that touches both bindings

Add a route to each Worker's code (same code, deployed twice — that's the point) that can do a `PUT`-then-`GET`
against `MY_KV` and a trivial insert/select against `MY_DB`. Keep it minimal: a `?write=<value>` query param that
writes to KV under a fixed key, and a plain `GET` that reads it back. This doesn't need to be production-quality
code — it exists purely so you have an externally-triggerable read and write on each side.

### 5. Deploy both

```bash
wrangler deploy --env staging
wrangler deploy --env production
```

### 6. Write a distinctive marker through staging

```bash
curl "https://<staging-url>/?write=STAGING-MARKER-7f3a"
```

Confirm the read-back on staging's own URL shows `STAGING-MARKER-7f3a`. This step just proves staging's own
round-trip works — it isn't the isolation proof yet.

## Prove it

This is the center of the lesson. Three separate proofs, each with a command and an expected output.

**Proof 1 — KV does not cross.** Hit production's read endpoint (the *same* code, the *other* deployed Worker):

```bash
curl "https://<production-url>/"
```

Expected: production returns empty / not-found / whatever your handler's "no value" response is — **not**
`STAGING-MARKER-7f3a`. If production returns the staging marker, your `[[env.production.kv_namespaces]]` block is
pointed at the same `id` as staging's — go back and check the two IDs are actually different strings, not the same
ID pasted twice.

**Proof 2 — reverse direction.** Write a *different* marker through production, then read it from staging:

```bash
curl "https://<production-url>/?write=PROD-MARKER-c91e"
curl "https://<staging-url>/"
```

Expected: staging still shows `STAGING-MARKER-7f3a` (its own earlier write), never `PROD-MARKER-c91e`. Proving both
directions matters — a namespace can be wired wrong asymmetrically (e.g. production accidentally reads staging's
namespace but not vice versa), so check both.

**Proof 3 — D1 does not cross.** Repeat the same write/read pair against your D1-backed route. Insert a
distinctively-valued row via staging, query for it via production, confirm zero rows. Insert a different marker via
production, query for it via staging, confirm zero rows.

**Proof 4 — logs don't mix.** Open two terminals:

```bash
wrangler tail my-worker-staging
```
```bash
wrangler tail my-worker-production
```

`wrangler tail` attaches to one deployed Worker script by name — since each environment *is* a separately-named
Worker, tailing is inherently per-environment; there is no "tail everything" mode to worry about here. Fire a
request at staging and confirm only the staging-pointed terminal shows it; fire one at production and confirm only
that terminal shows it. Useful flags if you want to narrow the stream further: `--format json|pretty`, `--status
ok|error|canceled`, `--search <string>` (matches against console.log content), `--sampling-rate <number>`.

Where this proof runs out — for persisted/queryable logs beyond live `tail` (Cloudflare's Logpush or Workers Logs
product), I don't have verified command syntax for how per-environment scoping is configured there. Don't take my
word for exact commands; check the current Cloudflare docs before configuring that layer, and treat live `tail`
as your verified proof for this rung.

**What you cannot prove from outside:** that there is no *third* code path (a cron trigger, a queue consumer, a
Durable Object) quietly wired to the wrong namespace. The four proofs above cover the request-response paths you
built. If you add more binding types later (queues, Durable Objects, Hyperdrive), each one needs its own
write-here-read-there proof — the pattern is identical, but the proof doesn't generalize automatically just because
KV and D1 passed.

## Produce the artifact

Keep two things from this rung:

1. **The data-flow diagram** — the Mermaid diagram above, adapted to your actual binding names and resource IDs
   (redact the actual ID strings if you're putting this somewhere shared; the *shape* is what matters).
2. **A transcript of the crossing attempts** — literally paste the four `curl`/tail command blocks above along with
   their real output into a file (`docs/isolation-proof-data-flow.md` or similar) and commit it. This is not
   busywork: it's the piece of evidence that turns "I set up two KV namespaces" into "I watched the cross-read
   fail." Reference it back into the [Rung 3 coupling inventory](./L03-what-isolation-means.md) — mark the "shared
   data store" line as cut, with this transcript as the evidence.

## Pitfalls

- **Copy-pasting the top-level block into an environment and forgetting to change the ID.** This is the single
  most likely mistake in this whole lesson — the config parses fine, the deploy succeeds, and the bug is invisible
  until you specifically test cross-reads.
- **Leaving a top-level `[[kv_namespaces]]` block "for convenience" and assuming environments inherit it.** They
  don't. If you want a shared local-dev binding, make it a third, clearly-separate namespace — don't let it double
  as a stand-in for staging or production.
- **Forgetting a binding type entirely.** If you add R2 or a Durable Object class later and only remember to
  re-declare it in one environment's block, that environment errors (binding missing) while the other silently has
  no such storage at all — different failure, same root cause.
- **Durable Object migrations.** The first time you introduce (or rename) a Durable Object class you need a
  `[[migrations]]` block (`tag`, plus `new_sqlite_classes` or `new_classes`) — this is a one-time step per class,
  separate from the per-environment binding declaration, and easy to forget if you're focused on the KV/D1 pattern.
- **Testing only one direction.** Writing through staging and confirming production can't see it feels like proof,
  but an asymmetric misconfiguration (production somehow *can* read staging, staging can't read production) will
  pass a one-directional test. Always do both directions.

## Common misconception

> "I declared the environment block, so it inherits everything from the top-level config, including my KV
> namespace." — No. Routes, `workers_dev`, and most general settings inherit. Bindings and `vars`/secrets are
> explicitly non-inheritable per Cloudflare's own documentation — every environment needs its own
> `[[kv_namespaces]]`, `[[d1_databases]]`, `[[r2_buckets]]`, `[[durable_objects.bindings]]`,
> `[[queues.producers/consumers]]`, and `[[hyperdrive]]` entries, each pointing at a different underlying resource
> if you want real separation.

> "If the deploy succeeds without an error, the bindings must be wired correctly." — A successful deploy only means
> the config is syntactically valid and the referenced IDs exist *somewhere* in your account. It says nothing about
> whether staging's ID and production's ID are different resources. Only a cross-read test proves that.

## Check yourself

<details><summary>Q1. You add `[env.production]` to your config but declare no `[[env.production.kv_namespaces]]` block, even though a top-level `[[kv_namespaces]]` block exists. What happens to production's `MY_KV` binding?</summary>

It does not exist / is not inherited from the top-level block. Depending on your Wrangler version you'll get a
deploy-time or runtime error that the binding is missing — bindings and vars are explicitly non-inheritable, so
each environment must declare its own.

</details>

<details><summary>Q2. Your cross-read test shows production returning the staging marker you wrote. What's the most likely misconfiguration, and where do you look?</summary>

The `id` in `[[env.production.kv_namespaces]]` is the same string as the `id` in
`[[env.staging.kv_namespaces]]` — almost always from copy-pasting the block and forgetting to swap the ID. Check
both `id` values side by side.

</details>

<details><summary>Q3. Why is testing only "write via staging, read via production" insufficient to prove isolation?</summary>

Because the wiring can be asymmetric — one environment might correctly point at its own namespace while the other
accidentally points at the first one's. Only testing one direction can pass even when the boundary has a real hole
in the other direction. Test both directions.

</details>

<details><summary>Q4. Does `wrangler tail my-worker-staging` ever show a request that hit `my-worker-production`?</summary>

No — `tail` attaches to one specific deployed Worker script by name, and because each environment is a physically
distinct Worker, tailing is inherently per-environment. There's no shared stream to accidentally include the other
side's traffic.

</details>

<details><summary>Q5. You need persisted, queryable logs (not just live `tail`) split cleanly per environment. Can this lesson tell you the exact commands?</summary>

No — the exact current Logpush/Workers Logs configuration syntax and its per-environment scoping wasn't
independently verified for this guide. Treat live `tail` as your verified proof for this rung, and check current
Cloudflare docs before configuring persisted logging.

</details>

<details><summary>Q6. You add a Durable Object binding to both environments and it fails on first deploy even though the binding name and class name match on both sides. What's the likely missing piece?</summary>

A `[[migrations]]` block — the first time a Durable Object class is introduced (or renamed), Cloudflare requires a
migrations entry (`tag`, plus `new_sqlite_classes` or `new_classes`) separate from the per-environment binding
declaration itself.

</details>

## Terms used

See the [dictionary](../dictionary.md) for: binding, KV namespace, D1 database, non-inheritable config,
Durable Object migration, `wrangler tail`.

## Going deeper

- [L03 — What Isolation Actually Means](./L03-what-isolation-means.md): the coupling inventory this rung closes one
  line of ("shared data store").
- [L05 — Trace the Access-Control Chain](./L05-trace-the-access-chain.md): next rung — who can *cause* a write, not
  just where it lands.
- [L06 — Secret Custody](./L06-secret-custody.md): the credentials that let a Worker reach *external* data stores,
  not just Cloudflare-native bindings.
- [../../secrets-management/_index.md](../../secrets-management/_index.md) and
  [../../data-custody/_index.md](../../data-custody/_index.md): the conceptual companions on how data and secrets
  should be handled generally, versus this lesson's build-and-prove version for one specific pair of environments.
- [../../multi-tenancy/_index.md](../../multi-tenancy/_index.md): the same "no shared storage between tenants"
  problem at a different scale — worth reading once this pattern is fresh.
- [../../database-migrations-schema-evolution/_index.md](../../database-migrations-schema-evolution/_index.md):
  what changes once your D1 database has a real schema instead of one test table.
