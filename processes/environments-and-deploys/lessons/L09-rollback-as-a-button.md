# Rollback as a Button, Not a Project

> Making 'undo' cheap and boring is the highest-leverage uptime investment — and it's only possible because the artifact is immutable and versioned.

**Tier:** Expert · **Lesson handle:** A one-page rollback runbook for one of your team's deployable services that distinguishes what can be rolled back instantly from what requires roll-forward, and includes a "rehearse this before you need it" checklist.

---

## Intuition

Picture a railroad switching yard. Trains (live traffic) pull in on the main line and get routed to whichever track is currently marked "active." Track 43 is live today. Track 42 sat idle all week, the previous known-good. When something is wrong with track 43, the yard operator doesn't rebuild track 43 from scratch. They throw a single lever and traffic flows down track 42 again. The train doesn't know. The passengers don't notice. The operator writes an incident note and goes home.

That is what rollback looks like when you've built for it. Now picture the alternate universe: the tracks are made of freshly mixed concrete, each one poured on deployment day from source materials that may or may not be in the same condition as last week. There is no track 42 sitting idle. Rolling back means re-pouring concrete, mixing the same batch, hoping the weather cooperated. That takes hours. That is what rollback looks like in most production systems that haven't been deliberately designed for it.

The lever-throw is only possible because of two prior commitments: the artifact is immutable (you built it once and froze it — Rung 5), and you kept the previous version around rather than discarding it the moment the new one went live. Everything in this lesson flows from those two facts. If you skipped them, you don't have a rollback button. You have a rebuild process with extra drama.

In Interpret's world, the "artifact" might be a Supabase Edge Function, a Lovable-generated frontend bundle, a Claude Code-authored webhook processor, or a synced integration script sitting between your CRM and your incentive platform. The rollback question is the same regardless of technology: do you have the previous version frozen and reachable, and can you repoint live traffic to it in under two minutes without touching source code?

---

## What's Actually Happening

### The mechanics of repointing

When you deploy version 43 of a service, a router (a load balancer, a CDN origin, a Kubernetes service selector, a DNS record, a feature-flag pointer) is updated to direct incoming requests to the v43 artifact. The v42 artifact — the container image, the function bundle, the static asset set — still exists in your registry or storage. Nothing deleted it. Rollback is literally "update the router to point at v42 instead of v43." One API call. One CLI command. One button in a deployment dashboard. The artifact was always there. You just weren't using it.

This is the correct mental model: a deployment is a pointer update, not a material change to the artifact itself. If your system is designed this way, rollback takes seconds. If your system destroys the previous artifact on new deploy, or if "deploy" means "overwrite the file in place," you have no pointer to rewind. That's a design choice, and it's the wrong one.

### Blue-green in plain language

Blue-green deployment is one common way to make rollback a button. You maintain two identical environments — call them blue and green. At any moment, one is live (receiving real traffic) and one is idle (standing by). You deploy version 43 to the idle environment, run smoke tests, then throw the router switch. Blue is now live with v43. Green (v42) sits idle but intact. If v43 blows up within the first hour, you throw the switch back. Green is live again. You've spent zero time rebuilding; you spent two seconds flipping a bit.

The cost of blue-green is maintaining two environments simultaneously. For small teams or low-traffic services, this can feel extravagant. An acceptable cheaper variant: keep only the last artifact (not an entire live environment), and accept that rollback means a brief re-deploy of v42 rather than an instant traffic shift. Still measured in minutes, not hours. Still "boring."

### The diagram

```mermaid
flowchart TD
    TRAFFIC["Live Traffic (Router)"]

    subgraph CLEAN_PATH["Additive migration path — rollback is open"]
        V43A["Artifact v43 (current)"]
        V42A["Artifact v42 (previous known-good)"]
        ADDMIG["Additive migration applied\n(new column added, old columns intact)"]
        V43A --> ADDMIG
        ADDMIG --> V42A
    end

    subgraph BLOCKED_PATH["Destructive migration path — rollback is blocked"]
        V43B["Artifact v43 (current)"]
        DESTMIG["Destructive migration applied\n(column dropped / data deleted)"]
        BLOCKED["Rollback BLOCKED\nData gone — must roll forward"]
        V43B --> DESTMIG
        DESTMIG --> BLOCKED
    end

    TRAFFIC -->|currently routes to| V43A
    ROLLBACK["Rollback button\n(repoint router)"]
    ROLLBACK -->|repoints in one step| V42A

    TRAFFIC -.->|after destructive migration| BLOCKED
```

*Rollback is a pointer rewind when migrations are additive; a destructive migration severs that path and forces roll-forward.*

### The hard asymmetry: code vs. database

Here is where the comfortable story gets complicated, and you need to understand this clearly before the interview.

Code rolls back cleanly. The artifact is immutable and versioned; repointing is mechanical. The database is not immutable. Migrations run against a live, stateful store and may be irreversible.

Suppose version 43 of your GEG panel sync shipped alongside a migration that dropped the `legacy_phone` column from the `participants` table, because the code no longer uses it. You roll back to v42. But v42's code *does* use `legacy_phone`. It's gone. Your rollback is now broken at the database layer even though the code layer is fine.

The discipline that keeps the rollback path open is additive-first migrations: add new columns, tables, and indexes; never drop or rename anything in the same deploy as the code change that makes it obsolete. The old shape and the new shape coexist. v43 ignores `legacy_phone`. v42 still reads it. The column sits quietly until a subsequent deploy explicitly cleans it up — a deliberate, separately gated cleanup migration that ships *after* you're confident v42 is off the table permanently. This is sometimes called expand-contract or the two-phase migration pattern.

The rule of thumb: if a migration cannot be undone in under five minutes without data loss, you cannot cleanly roll back the deploy it accompanies. Design your migrations so that is never true for a same-day emergency.

### Rollback vs. roll-forward: which one to choose

These are not synonyms. They are two different incident responses and the right one depends on what went wrong.

**Rollback** (repoint to v42): correct when the new code has a defect that is faster to escape than to fix. You know v42 is healthy. The bug exists only in v43. No destructive migration has run. You buy time for a proper fix.

**Roll-forward** (ship a patch as v44): correct when rolling back is not possible — a destructive migration has already run, or the time to fix is shorter than the blast radius of a rollback, or v42 had a different problem that you don't want to resurrect. Also correct when the defect is minor and a targeted one-line fix is obviously faster than re-testing v42 end-to-end.

The decision is not about heroism. It's about which path is faster and safer given the current data-layer state. In a GEG context, if a bad deploy corrupted incentive payout records and you've already run a migration that restructured the payouts table, rolling back the code would crash v42 against a schema it doesn't understand. Roll forward. Fix the payout logic. Audit the corrupted rows. Compensate affected participants. Rolling back code without rolling back data is not a rollback — it's a second failure on top of the first.

### A rollback you've never rehearsed is a hope

This is not a metaphor. Operational procedures fail in novel ways under stress. The person who needs to execute the rollback at 11 PM may not be the person who designed the pipeline. Dashboards that look obvious in a planning meeting look alien when your pulse is 120 bpm and a Slack thread is scrolling.

The practice: once per quarter, pick a non-critical service and do a real rollback in staging. Not a thought experiment — an actual execution. Time it. Document what was confusing. Fix the dashboard labels that nobody understood. Discover that the rollback button requires a permission level that only two people have, and that both of them are in a different timezone. Fix all of that before it is an emergency. The rehearsal is not overhead; it is the thing that makes the button real.

---

## The Workflow (Copy This)

**Pre-deploy checklist (before every release):**

1. Confirm the previous artifact (v42) is retained in your registry/storage. If it was pruned, retrieve or rebuild it now, before v43 goes live.
2. Classify every migration in this deploy: is it additive-only, or does it drop/rename/truncate anything?
3. If any migration is destructive: document explicitly that rollback to v42 will be impossible after the migration runs. Get sign-off from the decision-maker before proceeding.
4. Identify the rollback command or button and confirm you have permission to execute it.

**Post-deploy monitoring window (first 30 minutes):**

5. Watch the key health signals: error rates on the integration endpoints, webhook delivery receipts, any PII-touching API calls.
6. If a rollback trigger is hit (error rate spikes, data anomaly, wrong records written): execute the rollback immediately — do not wait for root cause analysis.
7. After rollback: confirm v42 health, then investigate v43 in a safe environment.

**Rollback execution:**
```
# Example: redeploy previous version via a hypothetical deploy CLI
deploy rollback --service geg-panel-sync --to v42

# Example: repoint a Kubernetes deployment to a previous image tag
kubectl set image deployment/geg-panel-sync \
  app=registry.example.com/geg-panel-sync:v42

# Example: Supabase Edge Functions (redeploy the frozen bundle)
supabase functions deploy geg-panel-sync --import-map v42/import_map.json
```

The specific command depends on your stack. The point is: it must be written down, tested, and accessible to anyone who might need it at 11 PM.

**Quarterly rehearsal checklist:**
- [ ] Trigger a rollback in staging from a deployed v43 to v42
- [ ] Time it: target under five minutes from decision to traffic restored
- [ ] Verify health after rollback (integration endpoints, database reads)
- [ ] Identify any permission or access gap that slowed the drill
- [ ] Update the runbook with anything the drill revealed

---

## Produce the Artifact

Write a one-page rollback runbook for one deployable service your team owns (a webhook processor, a sync job, an integration bridge, a frontend bundle). The runbook must answer:

1. **What is the artifact and where is the previous version stored?** (Registry URL, S3 path, function version number — something concrete.)
2. **What is the exact command or button to repoint traffic to the previous version?** (Literal CLI command or dashboard path, not "go to the deploy tool.")
3. **Which migrations shipped with the current version?** Are they additive or destructive? If destructive, note explicitly: "rollback is not possible after migration; roll-forward only."
4. **Who has permission to execute the rollback?** Names or roles. If it requires an approval, who approves?
5. **What does "healthy after rollback" look like?** Three observable signals (an endpoint returning 200, a sync job completing without error, a count in a table matching expected range).
6. **Rehearse checklist:** A three-item checklist to run the next drill, with a blank for the date it was last run.

One page. Plain language. Designed to be readable by a non-engineer under stress.

---

## Pitfalls

**Rollback as rebuild.** The most common failure mode: the team says "we can roll back" but what they mean is "we can redeploy from source." That takes 10–30 minutes and depends on a build pipeline that may itself be broken. Real rollback means the frozen artifact is already there. If you're rebuilding, you're not rolling back.

**Discarding v42 on deploy.** Some container registries and deployment tools prune old versions aggressively. A retention policy that keeps "last N versions" for at least 48 hours is the minimum. Check yours. Right now, before you need it.

**Assuming additive migrations are free.** They are safer than destructive ones, but they are not free. A large additive migration (adding an index on a table with millions of GEG participant rows) can lock the table and cause its own outage. Additive-first is a data-safety discipline; it still requires careful execution, preferably with concurrency-safe migration tooling (`CREATE INDEX CONCURRENTLY` in Postgres, for example).

**Roll-back without rolling back the data.** If your code change included a write to a new table or field that v42 doesn't know to clean up, rolling back the code doesn't undo those writes. You now have orphaned data. Rollback plans must account for data side effects, not just service routing.

**The untested rollback.** The single most common reason rollbacks fail in production is that nobody has tried them. The permission was never granted. The button sends a Slack notification but nobody reads that Slack channel. The previous artifact was pruned. Rehearse quarterly, document every gap the drill reveals.

**Panic-induced roll-forward when rollback was the right call.** Under pressure, engineers sometimes reach for a new deploy ("let me just fix it and push v44") when repointing to v42 would restore service in 60 seconds and buy an hour for a proper diagnosis. Know your rollback path before the incident so you can reach for it deliberately.

---

## Terms Used

**Additive migration** — A schema change that only adds new structures (columns, tables, indexes) without removing or altering existing ones, preserving compatibility with the previous code version.

**Artifact** — The frozen, versioned, deployable output of a build: a container image, a function bundle, a static asset set. Immutable once built.

**Blue-green deployment** — A deployment pattern maintaining two identical environments (blue and active, green and idle) so that traffic can be switched instantly between them.

**Destructive migration** — A schema change that removes, renames, or irreversibly transforms data (dropping a column, truncating a table), which breaks compatibility with the previous code version.

**Expand-contract (two-phase migration)** — The pattern of adding a new schema shape alongside the old one (expand), shipping code that uses the new shape, then removing the old shape in a later deploy (contract), keeping rollback possible throughout.

**Immutable artifact** — A build output that is never modified after creation. The same artifact that passed tests is the exact artifact that runs in production.

**Pointer update** — The conceptual model of a deployment: you're changing which artifact the router sends traffic to, not modifying the artifact itself.

**Registry** — A versioned artifact store (container registry, function storage, S3 bucket) that retains historical versions for redeployment.

**Roll-forward** — Responding to a production defect by shipping a new fixed version (v44) rather than reverting to the previous version (v42).

**Rollback** — Responding to a production defect by repointing live traffic to the previous known-good artifact, without rebuilding.

**Router** — The layer that directs incoming traffic to an artifact: a load balancer, CDN origin, Kubernetes service, DNS record, or feature-flag value.

---

## Going Deeper

The two-phase migration pattern is described in depth by the Flyway and Liquibase documentation teams and is sometimes called "expand and contract" in Martin Fowler's writing on evolutionary database design. The core insight is that schema compatibility is a contract between the database and the code version currently running — you can only break that contract deliberately, in a separate deploy, after confirming no live code depends on the old shape.

For Postgres specifically (which likely underlies Interpret's Supabase instance), the `CREATE INDEX CONCURRENTLY` command avoids table-level locks during index creation. Long-running migrations on large participant tables should always use the concurrent variant and be tested against a production-sized data clone before running in prod.

The Accelerate State of DevOps research (DORA metrics) consistently finds that deployment frequency, lead time, and time-to-restore are correlated: teams that deploy more often restore faster, because their rollback muscles are better developed and their changesets are smaller. The discipline of making rollback boring is inseparable from the discipline of making deploys small.

On the human-gate side (Rung 8's theme carried forward): the rollback button should be in the same dashboard as the deploy button, visible to the operations owner, with an audit log that records who pressed it and when. In Interpret's context, the person who owns vendor relationships and SaaS accounts should be able to see that a rollback happened, what triggered it, and that it resolved without data loss — without needing to understand Kubernetes or container registries. Operational visibility for a non-technical owner is not a nice-to-have; it is the measure of whether your reliability investment is real or just internal theater.
