# Pipeline-as-Code & Migrations as Gated Steps

> Put the pipeline in version control where it's reviewable and auditable, and treat every database migration as a first-class, gated, tested artifact.

**Tier:** Advanced · **Lesson handle:** A migration review checklist and a gated pipeline config file (or annotated pseudocode) that shows migrations running against a snapshot before any prod gate opens.

---

## Intuition

Imagine you're a property manager for a building full of tenants. When a contractor wants to knock out a wall, you don't just hand them a key and say "go for it." You require a permit, a stamped drawing, a structural engineer's sign-off, and a promise that the work happens on a weekend with proper notice. You do all of this because you know which walls are load-bearing — and if the contractor guesses wrong, the ceiling falls on the people who live there.

A database migration is that wall job. The database is the building. Participant records, incentive payment history, consent flags, biometric video references — these are the tenants. The contractor is your deployment pipeline. The permit is the migration review gate. Without the permit process, someone ships `DROP COLUMN consented_at` at 11 a.m. on a Tuesday, and nobody finds out until the survey tool throws a foreign-key error three hours later and a researcher calls asking why three hundred panel members just got survey invites with blank consent dates.

The same logic applies to the pipeline itself. If the build-and-deploy sequence lives only in a console someone clicked through eighteen months ago — no file, no commit, no history — then you cannot audit it, you cannot review it before a change takes effect, and when the person who built it leaves, it becomes mythology. "We deploy by clicking the green button in Jenkins" is not a process. It is a prayer. Pipeline-as-code is the permit for the contractor who wires the electricity: you write down the exact steps, you check them into git, and anyone with read access can see what the build does and when that changed.

---

## What's actually happening

### Pipeline-as-code: the pipeline is a file, not a memory

A CI/CD pipeline defined as code lives in your repository as a YAML, JSON, or DSL file (`.github/workflows/deploy.yml`, `gitlab-ci.yml`, a `Jenkinsfile`, a Buildkite pipeline config). Every change to the pipeline goes through the same pull-request review cycle as application code. You can see a diff. You can require approval. You can revert. You can run `git blame` to find out who added the step that uploads build artifacts to a public S3 bucket six months ago.

Contrast this with a "snowflake pipeline" — a pipeline assembled by clicking dropdowns in a CI console, saved as opaque internal state, never exported, never reviewed. Snowflake pipelines have several failure modes that are invisible until it's too late: someone adds a step to skip tests on the `main` branch "just this once" and never removes it; the pipeline starts deploying to prod on every push because a checkbox got toggled; a new developer has no way to reproduce the build locally because nobody documented it. Audit is impossible because there is nothing to audit.

For Interpret's AI-generated glue layer — the Lovable hooks, the Base44 connectors, the Cursor-written sync jobs — pipeline-as-code is especially important. These components are already hard to reason about. If the process that deploys them is also opaque, you have compounded opacity: you don't know what the code does AND you don't know how it gets there. Writing the pipeline as code is the minimum viable paper trail.

### No snowflake pipelines: anyone can read what the build does and when it changed

A reviewable pipeline means the full sequence is human-readable: what triggers a run (push to `main`, a tag, a manual dispatch), what each job does (install dependencies, run tests, build the container, scan for secrets, deploy to staging, wait for approval, deploy to prod), what environment variables are injected, what conditions gate each stage. When your pipeline is a YAML file checked into the repository:

- A new engineer can clone the repo and understand the deploy process without asking anyone.
- A security review can check whether any step uploads credentials to an external service.
- The operations owner can see that the "deploy to prod" job requires a manual approval step — and know that approval shows up in the git history as an accepted pipeline run, timestamped and attributed.
- When something goes wrong, the first question is "what did the pipeline do?" — and the answer is a file, not a conversation.

### Migrations are changes to the place real PII lives

The application code is replaceable. If a new version of the survey webhook handler has a bug, you roll back the container and nobody's data changed. The database is different. A migration that runs `ALTER TABLE panel_members DROP COLUMN date_of_birth` is not rollback-safe in the same way. The column is gone. The data is gone. You can restore from backup — if you have a recent enough one and you notice quickly enough — but you cannot just swap back to the old container image and have everything be fine.

This asymmetry is the reason migrations require a different level of rigor than application code. In Interpret's context, the participant database is the GEG. Every row is a real person: verified identity, consent records, incentive payment history, potentially biometric video metadata, COPPA flags for minors. A destructive migration on these tables is the highest-blast-radius change in the entire system. It is not a code deploy. It is a structural change to the record of who your panel is and what they agreed to.

### Expand-then-contract: additive-first migrations

The safest migrations are the ones you can undo without data loss. The pattern is called expand-then-contract, and it works like this:

**Phase 1 — Expand (additive):** Add the new column, new table, or new index. Do not remove anything yet. The old code still runs fine. The new code can start using the new shape. Both old and new application code work against the database at this point — which means you can deploy the new application code, verify it works, and roll it back if needed, all while the old schema is still intact.

**Phase 2 — Verify:** Confirm the new column or table is populated correctly. Run analytics. Let it bake. Check it against a staging environment restored from a prod snapshot.

**Phase 3 — Contract (destructive):** Only after the new shape is proven and the old shape is no longer needed does any DROP or destructive ALTER happen — and this phase is a separate migration, deployed separately, reviewed separately, with a separate approval gate.

This keeps the rollback door open. If Phase 1 breaks something, you roll back the app code — the schema change was additive and harmless. You never have a moment where the running application requires a schema that doesn't exist yet, or where a rollback would require un-dropping a column.

### Test migrations against a restored snapshot before they touch participant tables

The only meaningful test environment for a migration is one that looks like prod. That means you must have a recent restored snapshot of the production database — anonymized where COPPA or PII exposure is a risk, but structurally identical: same indexes, same row counts (approximately), same constraint configuration, same data distributions. Running a migration that adds an index to a table with twelve rows in dev and then running it against a table with eight million rows in prod is not testing. It is wishful thinking. Index additions on large tables can lock for minutes. The application goes down. The survey window closes. Participants who drove to a research session get a blank screen.

The workflow is: restore a recent prod snapshot to the staging database, run the migration script against it, measure the execution time, verify the result, then and only then open the gate to the prod migration step. This is not optional rigor. It is the minimum bar for touching participant tables.

### The renovation-permit analogy, fully loaded

The renovation permit exists because buildings have shared infrastructure — plumbing, electrical, load-bearing structure — and a mistake in one unit affects everyone. Your database is shared infrastructure. The survey tool, the incentive payment service, the CRM, the behavior-profile system — they all read and write the same Supabase/Postgres tables. A migration that renames a column breaks every integration that referenced the old name. A migration that drops a foreign key breaks the referential integrity that downstream reports depend on.

The permit process — migration review gate — does three things: it forces someone other than the author to look at the change before it runs; it requires proof that the change was tested somewhere that looks like prod; and it creates a record that the change was approved. When the operations owner asks "who authorized the change to the incentive payments table last Thursday?" the answer is in the pipeline run log, with the name of the approver and the timestamp.

---

## The workflow (copy this)

```
Migration lifecycle for participant/incentive tables:

1. WRITE
   Author writes migration file: migrations/20240615_add_consent_version_to_panel_members.sql
   File is committed to the repository as a PR — not applied anywhere yet.

2. REVIEW
   At least one other engineer reviews the SQL:
   - Is this additive or destructive?
   - Does it touch participant, incentive, or biometric tables?
   - Is there a rollback path?
   - Does the expand-then-contract pattern apply here?
   Checklist comment required before merge.

3. STAGING GATE — SNAPSHOT TEST
   Pipeline step (automated, in the pipeline YAML):
   a. Restore anonymized prod snapshot to staging DB.
   b. Run migration against staging DB.
   c. Record execution time, verify schema diff, run smoke tests.
   d. Gate fails if migration errors, smoke tests fail, or execution time
      exceeds a pre-set threshold (e.g., > 30s on staging = risk on prod).

4. HUMAN APPROVAL GATE
   Pipeline pauses. A named approver (the person who owns
   integration safety) must inspect the staging result and approve.
   Approval is logged with timestamp and identity in the pipeline run.

5. PROD MIGRATION (time-windowed)
   Migration runs in a scheduled maintenance window or low-traffic period.
   Connection pooler set to drain new connections during migration.
   Monitoring alert fires if migration exceeds time threshold.

6. VERIFY
   Application smoke test runs against prod immediately after.
   Integration health checks (CRM webhook round-trip, incentive balance
   lookup, consent flag read) must pass before pipeline marks success.

7. RECORD
   Migration file, PR link, pipeline run ID, approver name, timestamp,
   and smoke-test results are written to the audit log.
```

This is not bureaucracy for its own sake. Steps 3 and 4 are what catch "this runs fine on twelve dev rows but will lock the participant table for six minutes on prod." Step 7 is what lets the operations owner answer "was this change authorized and tested?" without hunting through Slack.

---

## Produce the artifact

Produce two things:

**1. A migration review checklist** (a Markdown file or a PR template section) that must be filled in before any migration touching participant, incentive, or consent tables is approved:

```
## Migration Review Checklist

- [ ] Migration is additive-only (no DROP, no destructive ALTER) — OR — destructive
      change is a Phase 3 contract migration with Phase 1 already verified in prod.
- [ ] Tables affected: [list them — flag if participant/incentive/consent/biometric]
- [ ] Tested against a staging DB restored from a prod snapshot dated: [YYYY-MM-DD]
- [ ] Execution time on snapshot: [N seconds]
- [ ] Rollback path: [describe — restore backup / revert additive column / no rollback needed]
- [ ] Downstream integrations checked: [CRM, survey tool, incentive service, etc.]
- [ ] Approver sign-off required from: [name or role]
```

**2. An annotated pipeline config excerpt** (real YAML or clear pseudocode) that shows the migration step wired into the pipeline as a gated stage — specifically: the snapshot-restore step, the migration run step, and the human-approval gate before prod, all defined in a file that lives in the repository.

---

## Pitfalls

**Running migrations before the pipeline gate.** The most common failure: a developer runs `prisma db push` or `supabase db migrate up` directly against the prod database from their local machine because "it's just a small change." There is no snapshot test. There is no approval. There is no audit record. When it breaks, nobody knows when it happened or what ran. Fix: prod database credentials are not available to developers on their local machines. Migrations run only through the pipeline.

**Treating all migrations equally.** Adding a nullable column to an internal logging table is not the same risk as dropping a column from the panel_members table. Your gate process should be proportional. Define clearly which tables are Tier 1 (participant, consent, incentive, biometric) and require the full checklist + human gate for those. Internal tables can run with automated gate only.

**Snapshot tests on tiny dev data.** If your staging database has one thousand rows and prod has one million, a migration that adds an index looks instant on staging and causes a multi-minute lock on prod. Restore from a real prod snapshot — anonymized where necessary, but representative in size and shape.

**Expand-then-contract skipped under pressure.** When a release is delayed, the temptation is to collapse the three migration phases into one "just do it all at once" migration. This is the moment the pattern matters most. A combined expand-and-contract migration that removes the old column in the same deploy as adding the new one eliminates the rollback window. If the new code has a bug, you're rolling back into a schema that doesn't have the column the old code expected. Hold the line.

**Pipeline config not reviewed.** If the pipeline YAML is changed in the same PR as the feature code, it is easy for reviewers to focus on the application change and skim the pipeline diff. Make it a team norm: changes to the pipeline file get a dedicated review comment. Specifically: did anyone add a step that skips tests? Did anyone add a new secret injection? Did anyone change the approval requirement for the prod gate?

**Migration files not committed before running.** Some migration tools let you run a migration and then generate the file from state, rather than the other way around. This breaks the audit trail — the file in the repo may not match what actually ran. Always write the migration file first, commit it, let the pipeline run it. The file is the source of truth.

---

## Terms used

**Pipeline-as-code:** The practice of defining the entire CI/CD pipeline in a version-controlled file (YAML, DSL, etc.) rather than configuring it through a GUI that has no audit history.

**Snowflake pipeline:** A pipeline assembled through console clicks with no exportable definition; unique, fragile, unauditable, and un-reproducible by anyone other than the person who built it.

**Migration:** A versioned, ordered script that changes the structure or content of a database schema — adding a column, removing a table, creating an index, backfilling data.

**Expand-then-contract:** A safe migration pattern in which additive changes are deployed first (expand), verified, and only then followed by a separate destructive cleanup (contract), preserving rollback safety between phases.

**Gate / approval gate:** A pipeline step that stops execution and requires a human action (button click, comment, approval in the CI system) before the next stage runs. Approval is logged with identity and timestamp.

**Snapshot test:** Running a migration against a database restored from a recent production backup to catch performance, correctness, and locking issues before the migration touches the live system.

**Destructive migration:** Any migration that removes or irreversibly transforms data or schema — DROP TABLE, DROP COLUMN, renaming a column without a compatibility alias, truncating rows.

**Blast radius:** The scope of impact if a change fails. Destructive migrations on participant or incentive tables have the highest blast radius in Interpret's system.

**Audit log:** A tamper-resistant record of who ran what, when, against which environment, with what approval. For migrations, this includes the PR link, pipeline run ID, approver, and timestamp.

**Maintenance window:** A scheduled low-traffic period during which disruptive operations (long-running migrations, index rebuilds) are deliberately run to minimize participant-facing impact.

---

## Going deeper

The expand-then-contract pattern is described in detail in the context of zero-downtime deploys — search for "online schema change" and tools like `gh-ost` (GitHub's online schema change tool for MySQL) or Postgres's `pg_repack`. These tools let large table alterations run as background operations without holding a table lock for the full duration, which matters the moment your participant table grows beyond a few hundred thousand rows.

For pipeline-as-code, the canonical references are the GitHub Actions documentation (`.github/workflows/`), GitLab CI/CD (`gitlab-ci.yml`), and Buildkite pipeline YAML. The underlying principle — the pipeline is a file, the file is reviewed, the file has history — is the same across all of them. The specific syntax matters less than the habit.

For the human-approval gate specifically: GitHub Actions has `environment` protection rules with required reviewers; GitLab has protected environments with approval rules; most enterprise CI systems have equivalent concepts. The key is that the gate is configured in the pipeline file itself — not in a console setting that can be toggled without a record — so that disabling the gate is itself a reviewable, auditable change.

For Interpret's context: the operations owner does not need to understand YAML to benefit from pipeline-as-code. She needs to be able to ask "is there a written record of how deploys work and who approved this migration?" and get a file path and a pipeline run URL as the answer. That is the deliverable. The YAML is the mechanism; the audit trail is the value.

The throughline for this lesson, and for the whole guide: **a change is only safe when the exact thing you tested is the exact thing you ship, the place you tested it looks like the place it lands, and undoing it is a button you've already pressed before.** Pipeline-as-code and gated migrations are the engineering practice that makes that sentence literally true rather than aspirationally true.
