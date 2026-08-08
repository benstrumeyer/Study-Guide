# Release Engineering, Packaging, and Data Migration

> Source-tracked development with the sf CLI, unlocked packages versus change sets, and idempotent data loads.

**Tier:** Expert
**Lesson handle:** deployment-packaging-and-data-migration

## Intuition

Picture two ways of moving a house's worth of furniture between two apartments.

The first way: you and a friend physically carry each item — the couch, the lamp, the bookshelf — from apartment A to apartment B, by hand, once. Nobody writes down what moved or in what order. Next month when you need to do it again for a third apartment, you're relying on memory and on hoping the two of you remember the same things. If the couch doesn't fit through the new doorway, you find out when it's already wedged there. There's no photograph of what the first apartment looked like before you started, so if something goes wrong you can't easily tell what changed.

The second way: you write an itemized inventory list — couch, lamp, bookshelf, with each item's dimensions — check it into a shared notebook that both of you read and edit, and before moving day, you use a scale model of the new apartment to test whether the couch fits through the door. A moving crew follows the list mechanically, item by item, and if anything doesn't fit, the process stops and tells you before the couch gets stuck. The notebook has the full history: who added the bookshelf, when, and why.

Salesforce, as a platform, has both of these moving patterns baked into its history, and they are still both alive today. The first is **change sets** — click a checkbox in one org's UI to mark a component "included," click a button, and it moves to a connected org. No file, no diff, no version history you can read outside the org itself. The second is **source-tracked development** — the org's metadata is checked out as a folder of files in a git repository, changes are diffed and reviewed like any other code change, a temporary scale-model org (a scratch org) tests whether the metadata is even valid before anyone commits, and a CI pipeline moves the reviewed, tested result to the target org mechanically, running Apex tests against the coverage gate on the way.

Both patterns exist in Salesforce today. Change sets are not going away — nothing has announced their retirement — but Salesforce's own tooling investment, documentation, and public guidance point toward the source-tracked model as the one to build fluency in, because it is the only one of the two that gives you a diff, a review step, and a history.

Data migration is a separate but related problem: once the *schema* (the shape of your objects) has moved, the *data* — the actual records — has to move too, and it has its own order-of-operations trap. You cannot load a Contact that points at an Account that doesn't exist yet. Parents have to exist before children can reference them, in strict analogy to why you cannot install a door hinge onto a door frame that hasn't been hung.

## What's actually happening

### The two release models

**Change sets** are an org-to-org mechanism: an "Outbound Change Set" is assembled by hand in the source org's Setup UI by selecting individual components (a class, an object, a field, a Flow), and a matching "Inbound Change Set" is validated and deployed in the connected target org, also by hand, also through the UI. There is no local file representation of what moved. There is no diff tool that shows you, before you deploy, exactly which lines of an Apex class changed. There is no shared history that a second developer can read to understand why a field was added. Two developers working on the same change set can silently overwrite each other's inclusions. Because the change set lives entirely inside the orgs themselves, nothing about the process plugs into ordinary code-review tooling — pull requests, diffs, commit messages, CI.

Change sets are **not retired**, and Salesforce has not announced an end-of-life for them. If your organization is small, has one or two orgs, and the volume and pace of change is low, change sets remain a legitimate, supported way to move metadata. But Salesforce's own guidance steers teams toward graduating away from the org-to-org model as complexity grows, toward source-tracked development, unlocked packages, or DevOps Center (see the Pitfalls section for why that last one is one you should verify carefully before relying on it).

**Source-tracked development** flips the source of truth. The authoritative copy of your metadata is a folder of files in a git repository — Apex classes as `.cls` files, object definitions as XML, Lightning Web Component bundles as folders of `.js`/`.html`/`.css`/metadata files — checked into version control exactly like any other codebase. A developer works against either a **scratch org** (a full, disposable Salesforce org created on demand from a configuration file, seeded with exactly the metadata the repo says it should have, and typically deleted after a short lifespan) or a **source-tracked sandbox** (a longer-lived org where the CLI tracks which local file changes have and haven't been pushed, so you don't have to manually diff what's different). Either way, the discipline is the same: change the file, not the org directly through clicks; commit the file; open it for review; let CI push it somewhere and prove it works before it goes anywhere that matters.

### The tooling, exactly

The command-line tool that does this work today is the **`sf` CLI (v2)**. It ships new releases weekly, on Wednesdays. This matters because a lot of tutorial content, blog posts, and even some internal runbooks reference the *previous* tool, **`sfdx` (v7)**, which is deprecated — it has been in maintenance mode since **July 12, 2023**, and its last stable release was **7.209.6**. If you see a command that starts with `sfdx force:...`, that syntax belongs to a tool that is no longer receiving updates. Treat any blog post using `force:` command syntax as historical, not current, and translate its intent into the current `sf` command structure rather than copying it verbatim. This guide will not fabricate the exact current `sf` subcommand names — verify them against the CLI's own help output or current official docs before running anything unfamiliar — but the shape to expect is a namespaced command tree (something like `sf <noun> <verb>`) replacing the old flag-heavy `force:` prefix.

Summer '26 introduced a CLI security hardening worth knowing by name: previously, commands that displayed org information — the org-list and org-display commands — could print an active session's access token or password inline in their output, including in `--json` form, which is exactly the kind of output that ends up pasted into a chat window, a bug report, or a CI log by accident. As of Summer '26, that information is stripped from those commands by default. If you need the access token deliberately — for a scripted integration, for example — there is a dedicated command for retrieving it explicitly (`sf org auth show-access-token` per the official migration documentation), rather than it leaking as a side effect of an informational command. The design intent is the same pattern you'll see elsewhere in this guide: make the safe path the default path, and require an explicit, named action to get the more dangerous behavior.

### Packaging: unlocked packages versus change sets

An **unlocked package** is a different unit of metadata than either a change set or a raw folder of files: it is a **versioned, dependency-aware bundle** of metadata that Salesforce itself tracks as a first-class object. Where a change set is an ad hoc, one-time selection of components with no persistent identity, a package has a version number, and later versions can declare what earlier versions or other packages they depend on. That means the platform itself understands and can enforce "component X requires component Y to already be installed" — a dependency graph that a change set has no concept of at all. Packages are what let you deploy the *same, tested, versioned bundle* of metadata into multiple orgs with confidence that what landed in org B is bit-for-bit what was validated in org A, rather than change sets' "recreate the same manual selection every time and hope."

This is the deeper reason Salesforce recommends unlocked packages (and source-tracked development generally) as you scale: a change set is a snapshot of intent captured by hand, every single time, with no record connecting this deployment to the last one. A package version is an artifact — build it once, test it once, promote the same artifact through every downstream org.

### The CI release run

A typical CI-driven release, in shape, looks like:

1. A developer merges reviewed metadata changes into the trunk branch.
2. CI checks out the repo and authenticates to a target org (sandbox or production) using CLI-driven authentication rather than interactive login.
3. CI deploys the metadata to the target org.
4. As part of that deploy (or a follow-up step), CI runs Apex tests and checks that the org's aggregate code coverage clears the **75% threshold required to deploy to production**, and that every trigger has at least one line of coverage — the same gate covered in the testing discussion elsewhere in this guide, now enforced mechanically rather than by a human remembering to run tests before clicking deploy.
5. If a destructive change is part of the release — a field or object being removed — that is applied as its own deliberate step, typically kept separate from additive changes so a failed destructive step doesn't also block or entangle the additive deploy.
6. On success, the pipeline reports back (or promotes the same artifact to the next org in the chain); on failure, nothing lands, and the humans see exactly which test or which coverage number failed.

The value of this over the change-set path isn't a new capability — it's *removing the manual steps that are also the failure points*. Nobody forgets to run tests. Nobody clicks "deploy" against production by mistake at 5pm on a Friday because there's no manual click to make. And because the review happened on the file diff before any of this ran, there's a durable, readable record of exactly what changed and why, sitting in the git history, independent of any org.

## The workflow (copy this)

1. **Represent metadata as files, in a repo, not as clicks in an org.** Every Apex class, object, Flow, LWC bundle, and permission set exists as version-controlled source. State changes in an org start as a pull request, not a Setup-menu click.
2. **Develop against a scratch org or a source-tracked sandbox**, never directly against a shared or production org. Pull the metadata you need, make the change locally, and let the CLI tell you what's different from source before you push anything.
3. **Use the current `sf` CLI (v2), not `sfdx`.** If a runbook or blog post shows `force:` syntax, translate it — don't copy it — and verify the current command shape against the tool's own help output.
4. **Never rely on `org display` / `org list --json` for secrets.** If you need a token deliberately, retrieve it through the dedicated access-token command, and treat any script that greps a token out of general org-info output as broken by the Summer '26 hardening.
5. **Open a pull request; get a real diff-based review**, the thing change sets structurally cannot give you.
6. **Let CI deploy and run Apex tests against the 75% coverage gate** (and the per-trigger coverage line) before anything reaches production. Treat a coverage failure exactly like a failing unit test elsewhere — it blocks the release, it doesn't get waived.
7. **For metadata you intend to reuse or version across multiple target orgs, pull it into an unlocked package** rather than re-selecting it into a change set every time; let the package's version and dependency graph do the bookkeeping a change set can't.
8. **If you're still on change sets because your org footprint is small, that's fine** — but know that you're choosing the option Salesforce documents as easier to outgrow, not the option with an announced deadline forcing you off it.
9. **When moving data, order the loads by dependency** (parents before children), use an **External ID field with upsert** so the same load can be safely re-run, **defer automation and sharing recalculation** during bulk loads where the platform allows it, respect the **10,000-row DML limit per transaction** by batching, and **reconcile record counts and key fields** after the load finishes rather than assuming success from a lack of errors.

## Produce the artifact

Two mermaid diagrams: the release-path contrast, and the data-migration dependency order.

```mermaid
flowchart LR
    subgraph SourceTracked["Source-tracked path"]
        Repo["Git repo<br/>(metadata as files)"] --> Scratch["Scratch org or<br/>source-tracked sandbox"]
        Scratch --> PR["Pull request<br/>(diff + review)"]
        PR --> CI["CI test gate<br/>(75% coverage)"]
        CI --> PkgVer["Package version<br/>(unlocked package)"]
        PkgVer --> TargetST["Target org"]
    end

    subgraph ChangeSetPath["Change-set path"]
        SourceOrg["Source org UI<br/>(manual component pick)"] --> OutCS["Outbound change set"]
        OutCS --> InCS["Inbound change set<br/>(no diff, no history)"]
        InCS --> TargetCS["Target org"]
    end

    style SourceTracked fill:#1f3a1f,stroke:#4a7a4a
    style ChangeSetPath fill:#3a1f1f,stroke:#7a4a4a
```

```mermaid
sequenceDiagram
    participant Dev as Developer
    participant Repo as Git repo
    participant CI as CI pipeline
    participant Target as Target org

    Dev->>Repo: Merge reviewed metadata change
    Repo->>CI: Trigger release run
    CI->>Target: Authenticate via CLI
    CI->>Target: Deploy metadata
    CI->>Target: Run Apex tests
    Target-->>CI: Coverage result, e.g. 82%
    alt Coverage below 75%, or a trigger has zero coverage
        CI-->>Dev: Fail release, no changes retained
    else Coverage clears the gate
        CI->>Target: Apply destructive changes, if any
        CI-->>Dev: Release succeeded
    end
```

```mermaid
flowchart TD
    Start["Migration plan"] --> Order["Determine load order<br/>by object dependency"]
    Order --> Parents["Load parent objects first<br/>(e.g. Account)"]
    Parents --> ExtId1["Match/insert via<br/>External ID + upsert"]
    ExtId1 --> Children["Load child objects<br/>(e.g. Contact, referencing parent)"]
    Children --> ExtId2["Match/insert via<br/>External ID + upsert"]
    ExtId2 --> Defer["Automation and sharing<br/>recalculation deferred during load,<br/>where the platform allows it"]
    Defer --> Batch["Respect DML row limits<br/>(10,000 rows/transaction)<br/>batch the load"]
    Batch --> Reconcile["Post-load reconciliation:<br/>row counts, key field spot-checks"]
    Reconcile --> Done["Migration verified complete"]
```

## Pitfalls

**Assuming change sets are being retired.** They are not. No end-of-life has been announced. The correct claim is narrower and more honest: Salesforce recommends *graduating away from* the org-to-org model as your team and org count grow, because change sets structurally cannot give you a diff, a review step, or a durable history — not because a deprecation clock is running.

**Copying `sfdx force:...` commands from search results or old internal docs.** `sfdx` (v7) has been in maintenance mode since July 12, 2023, with `7.209.6` as its last stable release. The current tool is `sf` (v2), shipping weekly on Wednesdays. If a script or wiki page still invokes `force:`-prefixed commands, that's a signal the content predates the migration — don't run it unexamined, and don't assume the flag names carry over.

**Pulling a token out of `org display` or `org list --json` output in a script.** As of Summer '26, that output no longer includes tokens or passwords by default. A script written against the old behavior will silently get nothing back where it expects a token, or will need to be rewritten against the dedicated access-token retrieval command instead.

**Treating DevOps Center's current packaging model as settled.** One vendor description claims that, as of April 2026, DevOps Center is "no longer a package you install, it is a capability you switch on," describing a next-generation version — while Salesforce's own Help documentation, at least as this guide was researched, still titles it "DevOps Center (Managed Package)." Those two descriptions conflict. The safe, defensible framing is: DevOps Center exists as Salesforce's native release-management pipeline tooling. Verify its current packaging model directly before writing setup steps or telling anyone how to install it — don't repeat either claim as settled fact.

**Loading child records before their parents exist.** A Contact insert that references an Account by a lookup or master-detail relationship will fail (or worse, silently attach to the wrong parent if you're matching loosely) if that Account isn't already present with a resolvable identifier. Always sequence a data migration in dependency order: objects with no outbound relationships first, then objects that reference them, and so on down the graph.

**Using the Salesforce record ID as the join key across environments.** Record IDs are org-specific — the same logical Account will have a different ID in a sandbox than in production, and a different one again after a full sandbox refresh. An **External ID** field (a custom field flagged as an external identifier, holding a value stable across environments — a legacy system's primary key, for instance) paired with an **upsert** operation (insert-or-update keyed on that field rather than on the Salesforce record ID) is what makes a load **idempotent** — safe to re-run after a partial failure without creating duplicate records the second time through.

**Forgetting the DML row limit mid-load.** The **10,000 rows per transaction** DML limit (covered in full in the governor-limits lesson) applies to data loads the same as it applies to any other Apex-driven DML. A migration script or tool that doesn't batch its inserts/updates into chunks under that ceiling will fail partway through a large load, and depending on the tool, that failure may not be obviously visible — reconciliation after the load is what catches it.

**Skipping automation during load, and skipping the reconciliation that should follow.** Bulk data loads commonly defer triggers, Flows, and sharing recalculation where the loading tool and platform support it, both for performance and to avoid automation firing on records that aren't in their final state yet. That's a legitimate optimization — but it means the *safety net* those automations normally provide (validation, sharing rule application, rollups) didn't run during the load either. A migration isn't done when the last batch reports success; it's done after you've reconciled record counts against the source system and spot-checked key fields, and after any deferred automation or sharing recalculation has actually been triggered.

**Presenting `@IntegrationTest` or Elastic Async Limits as production-ready.** `@IntegrationTest` is Developer Preview and the Elastic Async Limits feature is Beta at the time this guide was researched. Neither should be described as generally available or as something to build a production release pipeline around without checking their current status first.

## Terms used

- **Change set** — an org-to-org metadata deployment mechanism, assembled by manually selecting components in the source org's Setup UI, with no local file representation, no diff, and no shared history outside the orgs themselves.
- **Source-tracked development** — a development model where an org's metadata is represented as files in a version-controlled repository, and the repository (not any single org) is the source of truth.
- **Scratch org** — a full, disposable Salesforce org created on demand from a configuration file, seeded with exactly the metadata a repo specifies, typically short-lived.
- **Source-tracked sandbox** — a longer-lived sandbox org where the CLI tracks which local file changes have and haven't yet been pushed to or pulled from the org.
- **`sf` CLI (v2)** — the current Salesforce command-line tool, released weekly on Wednesdays.
- **`sfdx` (v7)** — the prior Salesforce command-line tool; in maintenance mode since July 12, 2023, with `7.209.6` as its last stable release. Its `force:`-prefixed command syntax should be treated as historical, not current.
- **Unlocked package** — a versioned, dependency-aware bundle of metadata that Salesforce tracks as a first-class object, distinct from a change set's one-time, non-versioned component selection.
- **75% code coverage gate** — the minimum aggregate Apex code coverage required to deploy to a production org, with the additional requirement that every trigger has at least one line of test coverage.
- **Destructive changes** — a deployment step that removes metadata (fields, objects, etc.) from the target org, typically applied as a separate step from additive changes.
- **External ID** — a custom field flagged as an external identifier, holding a value that stays stable across environments (e.g., a legacy system's primary key), used as the join key for cross-environment data operations.
- **Upsert** — an insert-or-update DML operation keyed on a specified field (commonly an External ID) rather than the Salesforce record ID, making a data load safely re-runnable.
- **Idempotent load** — a data migration that can be re-run after a partial failure without creating duplicate records or corrupting already-loaded data, typically achieved via External ID + upsert.
- **DevOps Center** — Salesforce's native release-management pipeline tooling; its current packaging model (installed managed package versus a built-in, switched-on capability) is unverified as of this guide and should be confirmed directly before relying on it.
- **`@IntegrationTest`** — an Apex testing feature that was Developer Preview status at the time of research; not to be presented as production-ready.
- **Elastic Async Limits** — a governor-limits-related feature that was Beta status at the time of research; not to be presented as generally available.

## Going deeper

- The [governor limits lesson](./L05-governor-limits-by-design.md) covers the 10,000-row DML limit and the other per-transaction ceilings that a data migration script has to batch around.
- The [security model lesson](./L07-security-model-and-user-mode.md) covers the v67 user-mode default that affects what a CI-run Apex test actually sees and is allowed to touch during a deploy.
- The [architect judgment lesson](./L10-extend-integrate-or-build-outside.md) covers when a migration or integration problem is better solved outside the platform entirely, which changes what "release engineering" even needs to cover.
- Official documentation: the [sfdx-to-sf migration guide](https://developer.salesforce.com/docs/atlas.en-us.sfdx_setup.meta/sfdx_setup/sfdx_setup_move_to_sf_v2.htm) and the [Apex code coverage best-practices page](https://developer.salesforce.com/docs/atlas.en-us.apexcode.meta/apexcode/apex_code_coverage_best_pract.htm) are the primary sources for the tooling and coverage-gate claims in this lesson — read them directly before writing any CI pipeline that depends on their exact behavior.
