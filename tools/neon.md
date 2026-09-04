# Neon

> Serverless Postgres that separates storage from compute, so the compute scales to zero and a branch is a copy-on-write fork of the *data*, not just the schema. **Concept guide:** [postgresql](../postgresql/_index.md) and [relational-databases](../relational-databases/_index.md) in the study-guides workspace.

All claims below verified against official vendor docs on 2026-09-04. Sources in [Further Reading](#further-reading).

## Serverless Postgres Comparison

The two axes that actually separate these products are **what happens when nobody is talking to the database** and **what a "branch" copies**. Everything else (SQL dialect, extensions, dashboards) converges.

| | **Neon** | **Supabase** | **PlanetScale** | **Turso** | **CockroachDB** | **Xata** | **AWS RDS** |
|---|---|---|---|---|---|---|---|
| **Scale-to-zero** | Yes — compute suspends after 5 min idle | No compute suspend; Free *projects* pause after 1 week idle | No — always-on by design: "turning a database off is the last thing that they optimize for" | No compute to suspend — billed on rows read/written + storage | Basic: "Request Unit consumption scales to zero when your cluster has no activity" | No — always-on Postgres per branch | Provisioned: no. Aurora Serverless v2: yes, at `MinCapacity=0` |
| **Wake-up latency** | "reactivates automatically within a few hundred milliseconds" | A paused project needs a **manual dashboard restore** — not a request-path wake | n/a (always on) | n/a | Transparent to the client | n/a | Aurora ~15 s typical; paused >24 h → "30 seconds or longer" |
| **Can you disable it?** | Free: fixed. Paid: yes (`suspend_timeout_seconds: -1`) | Upgrade to Pro — "no projects in your Pro Plan organization will be paused" | n/a | n/a | n/a | n/a | Set `MinCapacity` ≥ 0.5 |
| **Branch copies…** | **Data + schema** — "A branch is a copy-on-write clone of your data" | **Schema + Edge Functions only.** "By default, new branches do not start with any data or storage objects from your main project" | **Neither**, for branches created from the Branches page. Backup-restore branches include "both the schema and the data" | **Data** — sharing WAL segments | No branch primitive documented | **Data + schema** — "a child branch contains the exact schema and data of its parent at the moment of creation" | No branch primitive — snapshot → restore to a new instance |
| **Branch mechanism** | CoW over the pageserver; "Writes to a branch are saved as a delta" | A **separate Supabase instance** per branch, seeded from migrations | A separate `PS-DEV` cluster; "There is no data replication between branches" | Metadata-only; "no data copying occurs" | — | CoW volume snapshot under vanilla Postgres — "branches run vanilla Postgres" | Full physical copy |
| **Branch cost model** | Storage is shared until divergence | Full instance per branch | Full cluster per branch | Shared segments | — | Shared blocks until divergence | Full storage copy |
| **Engine** | Postgres (standard PG on Neon storage) | Postgres | Vitess/MySQL **and** Postgres | SQLite / libSQL — **not Postgres** | Distributed SQL, PG wire protocol | Vanilla Postgres | Postgres, MySQL, and others |
| **Region after creation** | **Immutable.** "You cannot change the region for an existing project" | Immutable per project | Per-cluster | Per-database/location | Per-cluster | Per-branch | Immutable per instance |
| **Free tier** | Yes — **100 projects** | Yes — with the 1-week pause | **No** — Hobby plan retired; Postgres starts at $5/mo | Yes — 100 databases, 5 GB | Basic has a free allowance | Trial | No (12-mo account-level free tier only) |
| **IP allowlist** | **Scale plan only** | Paid network restrictions | Cluster-level | — | Cloud-level | — | Security groups from day one |

**Supported Neon regions today:** `aws-us-east-1`, `aws-us-east-2`, `aws-us-west-2`, `aws-eu-central-1`, `aws-eu-west-2`, `aws-ap-southeast-1`, `aws-ap-southeast-2`, `aws-sa-east-1`. Azure regions are deprecated — "You can no longer create new projects in Azure regions."

## Pooled vs Direct vs Serverless Driver

Neon hands you **two connection strings that are not interchangeable**, plus an optional JS driver with two transports. Four things, and picking wrong fails in four different shapes.

| | Definition | When to use |
|---|---|---|
| **Pooled** | Host contains `-pooler` (`ep-cool-darkness-123456-pooler.…`). Routes through PgBouncer in **transaction mode**: "connections are returned to the pool after each transaction completes." Up to 10,000 client connections. | The request path. Anything short-lived, high-concurrency, or serverless-function-shaped. |
| **Direct** | Same host **without** `-pooler`. A real TCP session to the compute, one backend per connection. | Schema migrations, `pg_dump` / `pg_restore` (it "Uses SET statements"), session-scoped work: advisory locks, `LISTEN`/`NOTIFY`, temp tables, prepared statements, `SET` that must outlive a transaction. |
| **Serverless driver — HTTP** | `@neondatabase/serverless` over `fetch`. "faster for single, non-interactive transactions, also referred to as 'one-shot queries.'" `transaction()` batches queries but stays non-interactive. | Edge runtimes and Lambdas where you cannot hold a TCP socket, and every handler is one query or one atomic batch. |
| **Serverless driver — WebSocket** | Same package, `Pool`/`Client` over WebSockets. | "if you require session or interactive transaction support or compatibility with node-postgres." |

**Synthesis:** pooled is for the request path, direct is for anything that needs a *session*, and the serverless driver only changes the transport — it does not change which of those two you needed in the first place.

## Gotchas & Mental Model Traps

1. **"I'll just paste the pooled connection string into both env slots."** — This is the worst failure shape in the stack: it boots fine, serves traffic fine, and then breaks *intermittently at migration time*, because PgBouncer's transaction mode returns the connection to the pool mid-migration and the session state your migration tool set is gone. Wire `DATABASE_URL` (pooled) and `DIRECT_URL` (unpooled) as two distinct variables and assert at boot that exactly one of them contains `-pooler`.
2. **"The staging branch has fake data in it."** — It does not. A Neon branch is a copy-on-write clone *including data*, so the moment you branch prod you are holding real customer email addresses in staging. A test email sink must be a **boot-time fatal** — refuse to start if `NODE_ENV !== 'production'` and the mail transport is real — not a convention, not a lint rule, not a code-review habit. The one time someone runs a "resend all receipts" backfill against a branch, a convention will not save you.
3. **"We'll move the project closer to our users later."** — You will not. "After you select a region for a Neon project, it cannot be changed for that project." Relocating means creating a new project and migrating the data across. The upside: the Free plan allows **100 projects**, so a mis-regioned project costs nothing to abandon — create the replacement in the right region and delete the mistake.
4. **"`suspend_timeout_seconds: 0` turns scale-to-zero off."** — Backwards. Per the Neon API spec: "`0` uses the plan default; `-1` disables scale-to-zero (never suspends)." Setting `0` because you wanted an always-on compute leaves you with exactly the 5-minute default you were trying to escape. Minimum is plan-dependent (Scale: 60 s), maximum 604,800 s (one week); Free cannot change it at all, and Launch can only enable or disable.
5. **"The database is behind the VPC / the allowlist."** — IP Allow starts at the **Scale** plan. Below that, the connection string *is* the entire security boundary: anyone holding it can connect from anywhere. Treat it as a production credential — never in a client bundle, never in a `NEXT_PUBLIC_*` var, rotated on every departure.
6. **"Cold start is a free-tier annoyance."** — It lands on the first real user's request, not on yours. Your p99 for the first visitor after an idle window includes the wake. On the Free plan you cannot buy your way out of it; you either accept it, pay for a longer `suspend_timeout_seconds`, or keep something warming the compute — and a warmer defeats the entire cost argument for scale-to-zero, so decide which one you actually wanted.
7. **"Branching is free, so branch per PR."** — Branching is cheap, not free: the CoW delta grows with every write, and each branch that gets a compute is a compute that can wake. Give preview branches an aggressive suspend timeout and a real deletion policy tied to PR close.

## Common Misconceptions

1. **"Neon is AWS — it's basically managed RDS."** — Neon *runs on* AWS, which is why region ids read `aws-us-east-1`, and that string is exactly what makes people assume it. But your account, your bill, your support contract, and your control plane are all with **Neon**. It will not appear in your AWS console, your AWS org's SCPs do not constrain it, your AWS spend commitments do not cover it, and your AWS security review has not reviewed it.
2. **"A database branch is like a git branch — it's the schema."** — On Neon, Xata, and Turso a branch carries the data. On Supabase and PlanetScale it does not (by default). "Does branching copy data?" has *opposite* answers across products that all use the word "branching," which is why teams migrating between them get burned.
3. **"Neon is a Postgres fork, so extensions and behavior will differ."** — The compute runs standard Postgres; what Neon replaced is the storage layer. "Instead of flushing WAL to a local filesystem, the compute node streams WAL to the storage layer," where safekeepers replicate it by Paxos and a pageserver materializes pages on demand. Your SQL, your extensions, and your query plans are Postgres.
4. **"Serverless Postgres means it can't do real transactions."** — It can. What *can't* is the driver's **HTTP** transport, which is one-shot and non-interactive by design. Use the WebSocket transport, or a normal TCP connection, and you have ordinary Postgres session semantics.
5. **"I'll deploy Neon on Azure to sit next to our other infra."** — "Neon Azure regions are deprecated. You can no longer create new projects in Azure regions."
6. **"Scale-to-zero is a Neon thing; the real clouds don't do it."** — Aurora Serverless v2 auto-pauses at `MinCapacity=0` too. The difference is the wake: Neon advertises "a few hundred milliseconds," Aurora says "the typical time to resume might be approximately 15 seconds" and 30 s+ after a day paused. That gap is the whole argument, and it is a latency argument, not a capability one.
7. **"PlanetScale is the serverless option for Postgres."** — PlanetScale deliberately moved *away* from that model and discontinued its serverless plan. It is always-on clusters starting at $5/mo with no free tier, and its Postgres branches carry neither schema nor data by default.

## Further Reading

1. **[Neon regions](https://neon.com/docs/introduction/regions)** — the eight supported `aws-*` region ids, the Azure deprecation, and the "you cannot change the region for an existing project" rule.
2. **[Neon branching](https://neon.com/docs/introduction/branching)** — "A branch is a copy-on-write clone of your data"; writes stored as deltas against the parent.
3. **[Neon scale to zero](https://neon.com/docs/introduction/scale-to-zero)** — 5-minute default suspend, "within a few hundred milliseconds" wake, fixed on Free.
4. **[Neon connection pooling](https://neon.com/docs/connect/connection-pooling)** — the `-pooler` hostname, PgBouncer transaction mode, and the table of operations that require a direct connection.
5. **[Neon serverless driver](https://neon.com/docs/serverless/serverless-driver)** — HTTP one-shot queries vs WebSockets for "session or interactive transaction support."
6. **[Neon API spec (v2)](https://neon.com/api_spec/release/v2.json)** — authoritative on `suspend_timeout_seconds`: "`0` uses the plan default; `-1` disables scale-to-zero (never suspends)."
7. **[Neon plans](https://neon.com/docs/introduction/plans)** — 100 projects on Free; IP Allow available on Scale.
8. **[Neon architecture overview](https://neon.com/docs/introduction/architecture-overview)** — compute/storage separation, safekeepers, pageserver, and why the compute holds no durable state.
9. **[Supabase branching](https://supabase.com/docs/guides/deployment/branching)** — "new branches do not start with any data or storage objects from your main project."
10. **[Supabase project pausing](https://supabase.com/docs/guides/platform/free-project-pausing)** — Free projects pause after a week of inactivity and are restorable for 90 days.
11. **[PlanetScale Postgres branching](https://planetscale.com/docs/postgres/branching)** — no deploy requests, no replication between branches, no automated schema merge.
12. **[PlanetScale: "PlanetScale forever"](https://planetscale.com/blog/planetscale-forever)** — the explicit rejection of scale-to-zero as a design tenet.
13. **[Turso branching](https://docs.turso.tech/features/branching)** — metadata-only branching over shared WAL segments; note the engine is SQLite/libSQL, not Postgres.
14. **[Xata: open-source Postgres CoW branching](https://xata.io/blog/open-source-postgres-branching-copy-on-write)** — storage-layer CoW snapshots under unmodified Postgres.
15. **[CockroachDB Cloud Basic](https://docs.cockroachlabs.com/docs/cockroachcloud/plan-your-cluster-basic)** — "Request Unit consumption scales to zero when your cluster has no activity."
16. **[Aurora Serverless v2 auto-pause](https://docs.aws.amazon.com/AmazonRDS/latest/AuroraUserGuide/aurora-serverless-v2-auto-pause.html)** — `MinCapacity=0`, `SecondsUntilAutoPause`, ~15 s resume, 30 s+ after 24 h paused.
