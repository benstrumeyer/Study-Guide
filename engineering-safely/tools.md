# Engineering Safely: Tools

> The instrument panel for dangerous operations — the concrete tools that let you size blast radius, preview scope, secure the way back, and shrink the danger before you ever touch production.

The instruments of safe operations are not exotic. Most are things you already have — a `SELECT`, a snapshot, a flag, a plan step — and the staff-level difference is not owning fancier tools but reaching for the ordinary ones *reflexively, in the right order, before the moment they'd save you*. This page is the panel: what each instrument answers, how someone who has been burned actually uses it, and — just as important — what it cannot tell you. Read it beside [the concepts ladder](./concepts.md); every tool here is the physical embodiment of a rung.

## The toolbox at a glance

| Tool | What question it answers | When to reach for it |
| --- | --- | --- |
| **Preview modes** (`--dry-run`, `plan`, `--diff`, `--what-if`, scoped `SELECT COUNT(*)`) | "How much will this actually touch, right now?" | Reflexively, before *any* write you can't cheaply undo — data ops, infra changes, bulk scripts |
| **Backups & snapshots** (DB snapshot, `CREATE TABLE x_backup AS SELECT`, tagged release, saved config) | "If this goes wrong, exactly how do I get back?" | Before the risky step — and only if you've test-restored the path once |
| **Feature flags / kill switches** | "Can I turn the behavior off without a redeploy?" | Any behavior change where the risky moment is *enabling*, not *shipping* |
| **Staged-rollout / canary system** | "Is this change healthy on a small slice before it hits everyone?" | Wide-blast-radius changes: deploys, config, model swaps, pricing |
| **Expand/contract migration flow + batched backfill runner** | "Can I change this live schema without locking the table or a big-bang cutover?" | Any schema change or large data move against a live, loaded table |
| **Guarded, idempotent script scaffold** | "Is this safe to re-run, and can it hit the wrong environment?" | Every operational script a tired human will run under pressure |
| **`--force-with-lease` + infra-plan review** | "Am I about to overwrite someone else's history, or destroy/replace something?" | Before force-push or any `apply` whose plan might say *destroy*/*replace* |
| **Change plan + pre-mortem template** | "What's the blast radius, rollback, verification, and abort condition — in writing?" | Genuinely wide-and-irreversible operations only |
| **Audit trail / history** (command logs, migration ledger, `git reflog`, cloud audit log) | "What did I actually touch, and what was here before?" | During and after a dangerous op — your evidence and your undo map |
| **Observability dashboards** (error rate, latency, business metrics) | "Is the thing I just did hurting production?" | Watched *live* through every rollout gate, not glanced at afterward |

## Core tools, deeply

### Preview modes — the cheapest safety technique that exists

**What it is.** Any mode that makes a tool *show you what it would do* without doing it: `--dry-run`, the `plan` before `apply`, a `--diff`, and the data-work version — running `SELECT COUNT(*)` and `SELECT *` with the exact `WHERE` clause you're about to hand to a `DELETE` or `UPDATE`.

**How a staff engineer actually uses it.** Not as a checkbox but as a *falsification test*. You form an explicit prediction first — "this should hit about 12 rows" — and then you run the preview specifically to try to prove yourself wrong. The number that comes back is not decoration; it is the whole point. When you predicted 12 and the count says 4,000,000, the preview just paid for itself a thousand times over. The tutorial teaches you to *run* the dry-run; the discipline is to *read* it, and to treat any surprise in the output as the warning the technique exists to deliver rather than noise to scroll past.

**Power move.** Build the destructive statement by *promoting a read*: write and run the `SELECT` first, confirm the scope, then change only the verb — `SELECT` becomes `DELETE`, the `WHERE` stays byte-for-byte identical. You never author a destructive filter from scratch; you author a safe one and upgrade it.

**Blind spot.** A dry-run tells you *scope*, not *consequence*. It can honestly report "this deletes 12 rows" while saying nothing about the three services that read those rows, the foreign keys that will cascade, or the fact that the migration reversing this is missing. Preview modes also frequently run against a different snapshot of the world than the real run a moment later — the count you saw is already slightly stale. Preview shrinks the odds of a *scope* error; it does nothing for a *blast-radius* error you haven't reasoned about separately.

### Backups & snapshots — the way back, made into an artifact

**What it is.** A concrete, restorable copy taken *before* the risk: a database snapshot before a migration, a copied table before a bulk update, a tagged release before a deploy, a saved config before the push.

**How a staff engineer actually uses it.** As the *first piece of work*, not an afterthought. Rollback-first thinking means the sentence "if this goes wrong, here is exactly how I undo it" must be answerable *before* the dangerous step — and if it isn't, building that answer becomes the task before the task. The backup is sized to the operation and, crucially, its restore path has been *exercised at least once*. An engineer who has been through a bad night distinguishes restoring *behavior* (redeploy old code — usually easy) from restoring *data* (hard, and worse if new-shape data can't survive the trip back to old code).

**Power move.** Test-restore the backup into a scratch target *as part of taking it*, so the snapshot arrives already proven. An unrestored backup is a guess; the restore rehearsal converts it into a guarantee, and it's far cheaper to discover the backup is corrupt now than at 2 a.m. mid-incident.

**Blind spot.** A backup captures a *moment*. It cannot protect anything written *after* the snapshot and before the rollback — that window of writes is exactly what "we'll just restore" quietly loses. And it says nothing about referential consistency with systems it didn't include: restore one database and the caches, search indexes, and downstream copies still hold the post-mistake state.

### Feature flags & kill switches — decoupling shipping from enabling

**What it is.** A runtime toggle that separates *deploying code* from *turning behavior on*, so code can ship dark to everyone while the risky moment becomes a small, observable, instantly reversible switch that needs no redeploy.

**How a staff engineer actually uses it.** The flag *is* the fast two-way door. You ship the code cold, verify it's inert, then flip the behavior on as its own deliberate act — and, critically, you keep the *off* path working for the entire life of the flag, because a flag you can't safely flip back is not a kill switch, just a light switch with the return wire cut.

**Power move.** Wire the flag so the disabled state is a genuine no-op on a live system — then flipping off during an incident is a one-second mitigation that buys you all the time in the world to root-cause calmly.

**Blind spot.** Flags control *code paths*, not *data already written*. Turning the flag off stops new damage; it does not un-write the rows the enabled path already created in a shape the disabled path doesn't understand. Flags also accumulate into combinatorial state nobody has tested — the danger migrates from the deploy into the tangle of which flags are on together.

### Staged-rollout / canary system — shrinking blast radius on purpose

**What it is.** The machinery to expose a change to a small slice first — internal users, one percent of traffic, one region, one tenant — watch for harm, and expand only when each stage looks healthy.

**How a staff engineer actually uses it.** The canary only buys safety if *someone defined which signals would say stop and is watching them live*. You choose the staging *dimension* to match the risk — cohort, traffic percentage, geography, tenant — and you advance on *health*, never on a timer. A rollout that ramps 1% → 100% on a fixed schedule regardless of the metrics is automation cosplaying as caution.

**Power move.** Pre-declare the halt threshold as a number *before* the rollout starts, so the go/no-go at each gate is a comparison, not a debate held while error rates climb and adrenaline argues for optimism.

**Blind spot.** A canary can only catch what shows up *fast and in your metrics*. Slow-burn harm — a corruption that surfaces days later, a cost leak, a rare-cohort bug your 1% slice didn't contain — passes the gates clean. The canary answers "does this break loudly and soon?", not "is this correct?"

### Expand/contract flow + batched backfill runner — changing live schemas without locking the world

**What it is.** The migration pattern (also called parallel change) that adds the new shape first, backfills it, switches readers and writers over, and only then removes the old shape — plus a runner that moves large data in small committed batches rather than one giant transaction.

**How a staff engineer actually uses it.** Every step is chosen so code and schema stay mutually compatible, which means you can stop or roll back at *any* intermediate point without corruption. The backfill runs a few thousand rows at a time, commits between batches, pauses to let the database and replicas breathe, and is built to *resume* from where it stopped, *report* progress, and *stop* on a kill switch.

**Power move.** Design the backfill idempotent — re-running a completed batch is a no-op — so an interruption at row three million is recovered by simply running it again, not by forensic reconstruction of where it died.

**Blind spot.** The pattern guarantees *schema/code compatibility at each step*; it does not guarantee the *backfill logic* is correct. A batched, resumable, beautifully-staged backfill that computes the wrong value just writes the wrong value very safely to every row. And "non-blocking" index modes still consume real I/O — non-blocking is not free.

### Guarded, idempotent script scaffold — built for the tired human

**What it is.** The standard header and structure every operational script inherits: a *required* target-environment argument, a production-confirmation gate, a built-in dry-run flag, and check-before-act logic so re-running is safe.

**How a staff engineer actually uses it.** You write every script as if a sleep-deprived version of you will run it against the wrong environment at 2 a.m. — because eventually one will. Idempotency (upsert, not blind insert; ask "is this already done?") means a script killed halfway is recovered by running it again, without double-charging or double-sending. Guards mean it *cannot* silently hit prod: no explicit, unmistakable production signal, no destructive action.

**Power move.** Make the default target the *safe* one and require an explicit, awkward-to-type flag to reach production — so the accident case (run it with no thought) lands somewhere harmless, and only deliberate intent reaches the dangerous target.

**Blind spot.** Guards defend against *wrong environment* and *re-run*, not against *the script being wrong for the right environment*. A perfectly guarded, idempotent script that deletes the wrong set of rows deletes them confidently, twice-safely, in production.

### `--force-with-lease` + infra-plan review — the destroy/replace reflex

**What it is.** The safer force-push that refuses if the remote moved since you last saw it (turning a blind overwrite into a checked one), and the habit of reading an infra `plan` specifically hunting the words *destroy* and *replace* before you confirm.

**How a staff engineer actually uses it.** Rewriting history others have already pulled is a one-way door for all of them, so it's reserved for branches you own — and even there, `--force-with-lease` over a bare force keeps a teammate's surprise push from vanishing. On the infra side, the review is a *targeted search*: a `terraform plan` that quietly says it will *replace* a database means recreate-and-lose-data, not alter, and that single word is the difference between a routine change and an outage.

**Power move.** Grep the plan output for the destructive verbs before reading anything else — front-load the one question that turns a change dangerous, so you never approve a *replace* you skimmed past because the summary line looked green.

**Blind spot.** `--force-with-lease` protects *shared history*, not *your own uncommitted work* — it won't save you from a local mistake. And the plan review only helps if the tool *names* the destruction honestly; a change routed through application code rather than the infra tool won't show up in any plan at all.

## Choosing under pressure

**"I'm about to run a destructive data operation" (DELETE, bulk UPDATE, drop).** Preview first, always: `SELECT COUNT(*)` with the exact `WHERE`, confirm the number matches your prediction, eyeball a few matched rows. Then rollback-first: a backup or copied table you can restore from. Only then promote the verb. See [L04](./lessons/L04-read-before-you-write.md) and [L05](./lessons/L05-backups-snapshots-rollback-first.md).

**"I'm about to ship a risky code change."** Feature flag first so *enabling* is separable from *shipping* and instantly reversible, then a staged rollout with pre-declared halt metrics so a company-wide outage degrades into a one-percent blip you catch. See [L06](./lessons/L06-staged-rollout-canary.md).

**"I'm about to alter a live schema."** Reach for expand/contract, never the naive single statement against a loaded table. Add the new shape, backfill in resumable batches, switch, and contract last — compatible at every step. See [L07](./lessons/L07-dangerous-migrations-long-running-ops.md).

**"I'm about to run an operational script against prod."** The guarded, idempotent scaffold: required target argument, production-confirmation gate, dry-run first, and re-run safety so an interruption is recoverable. If it force-pushes or applies infra, add the `--force-with-lease` / destroy-scan reflex. See [L08](./lessons/L08-guarded-idempotent-scripts-force-push.md).

## Setup that pays rent

The staff move is that *the incident is not the time to add logging* — the instruments have to be in place before the moment they'd save you. Configure these while it's calm:

- **A verified restore path.** Not just backups running, but a restore *rehearsed* into a scratch target so you know it works and roughly how long it takes. The untested backup is the one that's corrupt exactly when you need it.
- **Staged-by-default deploys.** Wire the deploy system so canary is the path of least resistance and going fast-and-wide requires an explicit opt-out — so safety is the default, not an act of memory under deadline.
- **Feature-flag infrastructure, ready before the feature.** Standing flag plumbing means the next risky change ships with a kill switch for free, instead of someone hand-rolling one during the rollout.
- **Guard scaffolds as the script template.** The required-target check, prod gate, and dry-run flag baked into the boilerplate every operational script starts from — so guarded is what you get by default, not what you remember to add.
- **Audit logging and a migration ledger.** So that mid-incident you can answer "what did we actually touch, and what was here before?" from a record instead of memory. This is your evidence *and* your undo map.
- **Pre-provisioned rollout metrics.** The error-rate, latency, and business dashboards you'll gate on, built and trusted *before* the change — because a canary you can't measure is just a slower full rollout.
- **A change-plan / pre-mortem template on the shelf.** So that when a genuinely wide-and-irreversible operation comes up, writing down blast radius, rollback path, verification, abort criteria, and who's watching is a fill-in-the-blank, not a blank page under stress. See [L09](./lessons/L09-premortems-change-windows-two-person-rule.md).

Remember the throughline from [Rung 10](./lessons/L10-culture-of-safe-operations.md): the goal is *calibrated* friction. Every tool here is worth heavy use in the wide-and-irreversible corner and near-zero ceremony everywhere else. A team that reaches for the change-plan template before a feature-flag flip has misconfigured its own instruments as surely as one that force-pushes shared history at 2 a.m.

## See also

- [Debugging at staff level](./debug.md) — when the dangerous operation has already gone wrong
- [Concepts ladder](./concepts.md) — the ten rungs these tools embody
- [../zero-downtime-operations/_index.md](../zero-downtime-operations/_index.md) — sibling guide on shipping without an outage window
- [../database-migrations-schema-evolution/_index.md](../database-migrations-schema-evolution/_index.md) — the migration half in depth
- [../incident-response/_index.md](../incident-response/_index.md) — what to do once one of these operations bites
