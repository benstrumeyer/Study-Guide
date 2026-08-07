# Operating Without Standing Access

> The controls in L01-L08 close the doors. This lesson is about what you build so nobody minds the doors being closed — because they never needed to walk through them in the first place.

**Tier:** Expert
**Lesson handle:** L09-operating-without-standing-access

## TL;DR

- Standing access is a door. This lesson is about not needing the door: deploys ride a pipeline, investigations ride a read replica, routine ops ride a runbook — none of them require a human session on the production host.
- A pipeline job is a privileged action encoded once, reviewed once, and run identically every time. An SSH session is a privileged action improvised live, unreviewed, and different every time.
- Read replicas plus a read-only, timeout-capped console give you real investigative power without ever putting a write-capable credential near your laptop.
- Internal support tooling — a button that does the one risky thing safely — is how you delete the *reason* a support engineer would ever ask for prod access, not just the *means*.
- The regime survives on adoption, not compliance. A control that blocks work gets routed around in the dark. A control that ships with a faster, safer way to do the same work gets used on purpose.
- The measure of a mature access-discipline program is not "how hard is it to get in" — it's "how rarely does anyone need to."
- Practical output of this lesson: one recurring SSH task converted into a pipeline job, and a read-only query path for the investigations you'll still need to do.

## Intuition

Think about how a bank actually moves cash between branches. Nobody hands a teller a car and a sack and says "drive it over, be careful." There's an armored truck, a fixed route, two people, a schedule, and a manifest that gets reconciled at both ends. The cash still moves — the business still happens — but no single human is ever the thing standing between "money exists" and "money is stolen."

Standing production access is the teller with the car and the sack. It usually works. But every time it works, it worked because a person was careful, this one time, under time pressure, possibly at 2am. Operating without standing access is building the armored truck once: a pipeline that always deploys the same way, a runbook that always restarts the service the same way, a read replica that always answers the analytics question without touching the account that can also write to it. You harden the truck once. After that, being careful is the truck's job, not the driver's.

The uncomfortable part, the part this lesson exists to say out loud: building the truck is more work up front than just handing someone the keys. That's exactly why most teams don't get past L04-L08 — they close SSH, stand up a bastion, add MFA, and then quietly reopen a side door the first time someone needs to do something the access layer wasn't built for. This lesson is the side door's replacement.

## What's actually happening

### The shape of "needing prod access"

Almost every reason an engineer reaches for standing production access decomposes into one of four jobs:

1. **Deploy** — ship a new version of the running system.
2. **Operate** — restart a service, rotate a log, clear a queue, run a one-off maintenance task.
3. **Investigate** — answer "what actually happened," usually by querying data or reading logs.
4. **Support** — fix one customer's one broken record.

None of these four jobs *requires* a human to hold a live, interactive, arbitrary-command session on the production host or database. Each one requires a human to *cause* a specific, bounded action to happen. The access layer (L04) makes reaching prod safer when you do need a session. This lesson removes the need for the session in the first place, for each of the four jobs in turn.

### 1. Deploy: the pipeline is the privileged actor, not you

`../cicd-pipelines/_index.md` and `../../release-management/_index.md` cover the mechanics of a deploy pipeline in depth — this lesson only needs one property of it: **the pipeline, not the engineer, holds the credential that touches production.**

That's the whole trick. Your CI/CD runner has a scoped service identity with exactly the permissions needed to push a build artifact and trigger a restart. You never get that identity. You get to trigger the pipeline (by merging, by tagging, by clicking "deploy" in a UI that's itself behind SSO), and the pipeline does the privileged thing on your behalf, every time, the same way, with a log entry that says which commit, which pipeline run, which human clicked go.

Compare the two failure modes:

- **SSH-and-`git pull`-by-hand**: works fine until the one time you're tired, pull the wrong branch, forget to restart the right service, or fat-finger a config file that only exists on that box. The failure is unique to that session and unrecoverable without another human session to fix it.
- **Pipeline deploy**: if it's wrong, it's wrong the same way every time, which means it gets caught in a lower environment (`../environments/_index.md`) before it ever reaches prod, and rolling back is "run the last known-good pipeline job," not "remember what you typed."

The practical shift: any command you currently run over SSH to make a new version live belongs in a pipeline step, not in your fingers.

### 2. Operate: the runbook is the privileged action, frozen

Not everything is a deploy. "Restart the worker," "clear the dead-letter queue," "rotate this log file," "flip this feature flag" — these are operational tasks that don't fit neatly into "ship new code" but still require *some* privileged action against production.

The move here is the same one, applied smaller: instead of SSH-ing in and typing the command by hand, you write the command once as a script — a **runbook operation** — and you invoke it through the same access-layer plumbing you already built in L04/L05 (a short-lived cert, a JIT grant, a session that's recorded), calling a script whose contents are reviewed and version-controlled, not commands you're composing live under a broken-service, sirens-going-off kind of pressure.

The distinction that matters: an SSH session lets you run *anything*. A runbook operation lets you run *this one specific, already-reviewed thing*, with its own inputs. If the runbook needs a new capability, that's a pull request against the runbook, reviewed like any other code change — not a new standing permission for a person.

A minimal version of this, even solo:

```bash
# scripts/ops/restart-worker.sh — checked into git, reviewed like any other change
#!/usr/bin/env bash
set -euo pipefail
SERVICE="${1:?usage: restart-worker.sh <service-name>}"
ssh deploy@prod-host "sudo systemctl restart ${SERVICE} && systemctl is-active ${SERVICE}"
```

That script is still an SSH call under the hood — the point isn't to eliminate SSH, it's to eliminate the *improvisation*. What you're allowed to do is exactly what's in the file. What ran is exactly what's in git history. Compare that to typing commands live: the audit trail (L08) has to guess at intent from a terminal replay instead of just reading a diff.

### 3. Investigate: read replicas and a leash on the console

This is the job that most tempts people back toward standing DB access, because investigation genuinely needs to see real data, and it's genuinely unpredictable what you'll need to query next. You can't pre-write a runbook for "figure out why this customer's order total is wrong" — that's real exploratory work.

The answer isn't "no access to investigate." It's **investigate against a copy, with a leash**:

- **Read replica**: a copy of the production database, kept in sync, that only ever serves reads. Point human investigation at the replica, never the primary. If the query is slow, wrong, or accidentally locks a table, it happens on a box that isn't holding customer traffic.
- **Read-only role**: the database *role* the human authenticates as is `GRANT SELECT` only — no `INSERT`, `UPDATE`, `DELETE`, `DROP`. Even a typo'd destructive query fails at the permission layer, not because the human remembered to be careful.
- **Short statement timeout**: cap how long any single query is allowed to run (Postgres: `SET statement_timeout = '15s'` per session, or enforced at the role/database level) so a runaway `SELECT` on a huge table can't become its own incident.
- **Ephemeral credential to reach it**: the console itself is reached the same way you reach anything else in this guide — a short-lived credential (L05), not a connection string sitting in a `.env` on your laptop.

None of this is exotic. It's the same "primary vs. replica" split most relational databases (`../relational-databases/_index.md`, `../sql-server/_index.md`) already support for performance reasons — you're reusing an existing capability as an access-control boundary, not building new infrastructure.

Worked example against a Postgres primary/replica pair:

```bash
# connect to the READ REPLICA, not the primary, using a role that literally cannot write
psql "host=prod-replica.internal port=5432 dbname=app user=investigator sslmode=require"
```

```sql
-- enforced server-side too, but set it explicitly as a habit
SET statement_timeout = '15000';  -- 15 seconds, milliseconds

SELECT id, status, total_cents, updated_at
FROM orders
WHERE customer_id = 48213
ORDER BY updated_at DESC
LIMIT 20;
```

If the investigator role tries `UPDATE orders SET status = 'refunded' WHERE id = 900142;` against that connection, Postgres refuses it at the grant level — `permission denied for table orders` — before it ever becomes an incident of its own.

### 4. Support: remove the reason to touch prod at all

The first three jobs still put a human near production, just more safely. The fourth job — a support engineer needing to fix one customer's one broken record — is the one you can often eliminate entirely, by building **internal tooling** that does the risky thing on the support engineer's behalf, inside guardrails you designed when you weren't under pressure.

Concretely: instead of "support needs DB write access to resend a stuck webhook, refund an order, or reset a locked account," you build an internal admin panel with exactly those buttons — "resend webhook," "issue refund," "unlock account" — each one calling application code that validates the action, logs who clicked it and why, and does the one thing it says it does. No `SELECT *` from the admin panel. No arbitrary SQL. One button, one blast radius, one audit line.

This is the same idea as the runbook in job #2, aimed at your support org instead of your ops rotation: **turn the recurring, well-understood exception into a designed, reviewed, self-service action**, so the request for prod access never gets made, because the person asking never needed prod — they needed the one thing prod can do, and now they can just do that thing.

```mermaid
flowchart LR
    A["Recurring need\n(deploy / restart / investigate / fix-one-record)"] --> B{Is it well-understood\nand repeatable?}
    B -- yes --> C["Encode once:\npipeline job / runbook script /\nadmin-panel action"]
    B -- no, exploratory --> D["Read replica +\nread-only console +\nstatement timeout"]
    C --> E["Human triggers the tool.\nTool holds the credential."]
    D --> E
    E --> F["No standing access needed.\nEvery run is logged by design."]
```
*Caption: the four jobs that used to justify standing access, and where each one gets routed instead.*

### The adoption rung: why this is the lesson that makes the regime survive

Every lesson before this one made reaching production *harder* in a specific, justified way — more identity, shorter-lived credentials, an approval step, a recorded session. Justified doesn't mean *free*. Every one of those controls costs the engineer doing real work a few extra seconds, or minutes, or a Slack message to an approver.

Controls that only cost time, with no offsetting benefit to the person paying it, get worked around. Not maliciously — just quietly, the way a "no personal devices" policy gets worked around by someone emailing themselves a file. Someone leaves a long-lived key in a shell profile "just for this week." Someone screen-shares their laptop session to a teammate instead of routing through the JIT flow because the approver's asleep and the fix can't wait. Someone keeps a `.pgpass` file around because the read-only console is one extra login screen slower than the connection string they already have memorized. Every one of those workarounds is *undocumented and unlogged* — which means the exact audit trail L08 was built to guarantee has a hole in it, and nobody finds out until the night it mattered.

The fix isn't more enforcement. It's this lesson: **build the alternative to be better than the workaround, not just safer than it.** A pipeline deploy that's one `git push` and a green check is faster than remembering the manual steps to SSH in and restart things correctly. A read replica with a saved connection profile is faster than hunting for the primary's credentials in a password manager. An admin-panel refund button is faster than writing a one-off SQL statement and hoping you got the `WHERE` clause right. When the safe path is also the fast path, people take it on purpose, and the access layer you built in L04-L08 stops being a wall people climb over and becomes the way work actually gets done.

That's the rung this lesson sits on: not "another control," but "the control that makes all the other controls sustainable."

## The workflow (copy this)

Applies at Ben's scale (one droplet, no team) exactly as written; the "at company scale" note at the end of each step says what changes when there's a platform team and multiple engineers.

1. **Inventory your recurring SSH sessions.** For one week, keep a one-line log every time you SSH into a box that runs something real: what you typed, why. (Ben already inventoried every *path* to production in L01 — this is the same discipline aimed at *what you do once you're in*, not just *how you got there*.)
2. **Sort each recurring task into one of the four jobs**: deploy, operate, investigate, support-fix. Most solo-dev logs turn out to be 80% deploy-or-operate and 20% investigate.
3. **Pick the highest-frequency deploy/operate task and encode it.** For a deploy: wire a GitHub Actions workflow (`../github-actions/_index.md`) that builds, pushes, and restarts on merge to main, using a deploy key scoped to that one action — not your personal key. For an operate task: write the runbook script (as above), commit it, and call it *through* the access layer you already built, not around it.
4. **Set up the read-only investigation path once.** If your database supports replication, stand up a replica (many managed Postgres/MySQL offerings make this a checkbox) and create a role with `SELECT`-only grants and a default `statement_timeout`. If a replica isn't feasible at your scale yet, at minimum create the read-only role against the primary with the timeout set — it's a smaller win than a true replica, but it's not zero, and it's the honest answer for a one-box droplet.
5. **Retire the credential the new path replaces.** If the pipeline can now deploy, revoke your personal SSH key's ability to touch the deploy path, or at minimum stop using it that way (L05's expiry habits apply here directly). If the read-only role can now answer your questions, delete the write-capable connection string from wherever it was sitting.
6. **Measure adoption, not just existence.** A month later, check: did you actually use the pipeline, or did you SSH in "just this once" anyway? If the workaround still won, the tool isn't fast enough yet — go back and cut the friction, don't just document the policy harder.
7. **At company scale**, steps 3-4 become platform-team responsibilities (a paved-road CI template everyone inherits, a shared read-replica-and-role convention baked into provisioning) and step 5 becomes an access review (L08) that checks nobody's still holding the credential the new path was supposed to replace.

## Produce the artifact

Two small, concrete deliverables — do both, they're each about 30-60 minutes of real work on Ben's droplet:

**A. One SSH task converted to a pipeline job.** Pick the deploy step you currently do by hand (e.g., `git pull && systemctl restart myapp`). Write a GitHub Actions workflow that does it on push to `main`, using a deploy key or a scoped SSH identity stored as a repo secret (see `../secrets-management/_index.md` for how that secret should be held — this lesson only says the pipeline should be the one holding it, not you). Confirm: after the workflow exists, you no longer need your personal SSH key to deploy — only to admin the box.

**B. A read-only query path.** If your droplet's database supports it, create a read-only role:

```sql
-- run once, as an admin, against your production database
CREATE ROLE investigator WITH LOGIN PASSWORD '...' ;
GRANT CONNECT ON DATABASE app TO investigator;
GRANT USAGE ON SCHEMA public TO investigator;
GRANT SELECT ON ALL TABLES IN SCHEMA public TO investigator;
ALTER ROLE investigator SET statement_timeout = '15000';
```

Save a connection profile for `investigator` (through whatever access-layer path you built in L04 — a Tailscale-only endpoint, or a tunnel — not a raw public port) and delete any saved connection string that uses your write-capable admin account for routine looking-around. If a true replica isn't realistic yet at one-droplet scale, note that honestly as the gap to close when the box's write load justifies the extra infrastructure.

## Pitfalls

- **Building the pipeline, then still keeping the old SSH habit "just in case."** The tell: your deploy pipeline has a 100% green streak but your shell history shows manual `git pull`s on the same dates. The fix is real credential revocation, step 5 above, not just a nicer tool sitting unused next to the old one.
- **Making the safe path slower than the workaround.** The tell: the pipeline takes ten minutes and needs three approvals for a one-line config change, so people start editing the config file directly on the box "to save time." A control that's correct but too slow gets bypassed exactly like one that's just wrong.
- **Confusing a runbook with permission to skip review.** The tell: the runbook script has grown flags and options until it can do six different things, and now running it is functionally the same as an unrestricted shell. A runbook operation should do one narrow thing well; when it needs a new capability, that's a new reviewed script, not a new flag on the old one.
- **Pointing investigation at the primary "because the replica lags a few seconds."** The tell: someone says "the replica's stale, I'll just check the primary real quick." A few seconds of replication lag is a documented, acceptable feature of the investigation path (L01's blast-radius framing applies: the primary is where real risk lives) — the fix for staleness is a faster replica, never a detour to the write-capable box.
- **Treating the admin panel as a place to add "just one more" raw-query feature.** The tell: the support tool grows a "run custom SQL" text box "for edge cases." That text box *is* standing DB access with extra steps — it just moved which UI it's reachable from.
- **Solo-scale skip: deciding none of this is worth it because it's "just me."** The tell: "I'm the only engineer, why would I need a pipeline instead of just SSH-ing in." The pipeline isn't there to stop *you* from being untrustworthy — it's there so the privileged action is defined once, reviewed once, and doesn't depend on you being careful at 2am during an incident, which is exactly when you're least likely to be careful.

## Common misconception

> "We closed SSH and added MFA, so we're done — that's what an access layer is for."

Closing the door (L04) and proving who opens it (L03, L08) only matters if people stop needing to walk through it. If every real task still requires a human session on production, you've built an expensive, well-audited version of the exact same risk — every session is still a chance for a mistake, it's just a *logged* mistake now. This lesson is what makes the sessions rare instead of routine.

> "Runbooks and pipelines are a platform-team luxury — solo devs just SSH in, that's the tradeoff of moving fast."

The version of this that fits a one-person droplet is smaller, not absent: a GitHub Actions workflow instead of a full internal deploy platform, one read-only role instead of a fleet of replicas. The size scales with the org; the principle — encode the privileged action once, don't improvise it live — doesn't change with team size.

## Check yourself

<details>
<summary>1. What's the actual difference between an SSH session and a pipeline job, in terms of who holds the credential?</summary>

In an SSH session, the human's identity is the thing authorized to act on production. In a pipeline job, the pipeline's scoped service identity holds the credential; the human only triggers the pipeline (by merging, tagging, or clicking a button behind SSO). The privileged action is the same either way — what changes is that the pipeline runs it identically every time and leaves a diff-based record of exactly what was reviewed and what ran.
</details>

<details>
<summary>2. Why is a read replica plus a read-only role a better investigation path than "just be careful with the primary connection"?</summary>

Because it moves the safety property from the human's attention (which fails under fatigue or pressure) to the infrastructure (a replica that isn't serving live traffic, a role that structurally cannot write, a timeout that structurally cannot let a query run away). A mistake against the replica/read-only path fails safely at the permission or timeout layer instead of becoming an incident on the primary.
</details>

<details>
<summary>3. A support engineer says they need production database write access to fix a stuck customer record. What should you build instead, and why?</summary>

An internal admin-panel action (or narrowly scoped runbook) that does exactly that one fix — e.g., "resend webhook," "reset account lock" — validated and logged by application code, rather than granting raw write access. This removes the reason to ask for prod access at all, instead of granting a bounded version of it; the blast radius of "click the resend-webhook button" is one webhook, not "everything this credential can reach."
</details>

<details>
<summary>4. Why does this lesson call itself "the rung that makes the whole regime survivable rather than resented"?</summary>

Because every earlier lesson (identity, short-lived credentials, JIT, network controls, audit) adds friction to reaching production, and friction with no offsetting benefit gets quietly routed around — undoing the audit trail those lessons were built to guarantee. This lesson is what makes the safe path also the fast path, so people take it on purpose instead of working around it in the dark.
</details>

<details>
<summary>5. Why is a runbook script that's grown six optional flags a warning sign, even though it's still "just a script, not a live shell"?</summary>

Because a script with enough flags to do six different things is functionally equivalent to an unrestricted session — it can be steered live, in ways that weren't individually reviewed, the same way an SSH session can be steered live. A good runbook operation does one narrow, fully-reviewed thing; new capability should mean a new reviewed script, not a new flag on an existing one.
</details>

<details>
<summary>6. At one-droplet, solo-developer scale, what's the honest minimum version of "read replica plus read-only console," if a true replica isn't feasible yet?</summary>

A read-only database role (`SELECT`-only grants) against the primary, with a default `statement_timeout` set on that role, reached through the same access-layer path used for everything else (Tailscale/tunnel, not a raw public port). It's a smaller win than a true replica — investigation still touches the primary — but it still removes the write-capable credential from the human's hands and caps how much damage a runaway query can do.
</details>

## Terms used

- Standing access — [../dictionary.md](../dictionary.md)
- Blast radius — [../dictionary.md](../dictionary.md)
- Read replica — [../dictionary.md](../dictionary.md)
- Statement timeout — [../dictionary.md](../dictionary.md)
- Runbook — [../dictionary.md](../dictionary.md)
- Just-in-time (JIT) access — [../dictionary.md](../dictionary.md)
- Service identity — [../dictionary.md](../dictionary.md)
- Audit trail — [../dictionary.md](../dictionary.md)

## Going deeper

- [L04-the-access-layer.md](./L04-the-access-layer.md) — the seam this lesson routes work around instead of through.
- [L05-short-lived-everything.md](./L05-short-lived-everything.md) — why the pipeline's own credential should itself be short-lived, not a permanent deploy key.
- [L06-jit-and-break-glass.md](./L06-jit-and-break-glass.md) — for the exploratory-investigation cases that genuinely can't be pre-encoded into a runbook.
- [L08-audit-attribution-proof.md](./L08-audit-attribution-proof.md) — how pipeline runs, runbook invocations, and admin-panel actions each get logged so "who touched prod" stays answerable.
- [L10-designing-the-regime.md](./L10-designing-the-regime.md) — where this lesson's pipelines/runbooks/replicas/admin-tools fit into the full migration sequence.
- [../cicd-pipelines/_index.md](../../cicd-pipelines/_index.md) — the mechanics of the pipeline itself.
- [../release-management/_index.md](../../release-management/_index.md) — how a deploy is scheduled, staged, and rolled back.
- [../relational-databases/_index.md](../../relational-databases/_index.md) — replica topology and read/write splitting in more depth.
- [../secrets-management/_index.md](../../secrets-management/_index.md) — how the pipeline's own credential should be stored and rotated.
- [../processes/safe-change/_index.md](../../processes/safe-change/_index.md) — the broader discipline of changing production safely, of which "route the change through a pipeline" is one instance.
