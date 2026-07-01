# Action Items Up the Durability Ladder

> Make the learning durable: every fix is specific, owned, prioritized, and tracked — then pushed up the ladder from manual to process to guardrail to impossible-by-design.

**Tier:** Expert · **Lesson handle:** A prioritized, owner-named action-item list from your postmortem, with each item placed on the durability ladder and a written rationale for its rung.

---

## Intuition

Picture a hospital that keeps treating the same patient for the same wound. The first time, a nurse applies a bandage. The wound reopens a month later — same nurse, same bandage. Six months pass; same again. At some point, the right question is not "who dressed the wound fastest?" but "why does the wound keep opening?" The answer might be a process (change the dressing protocol), a guardrail (a sensor that alerts before the wound reopens), or a design change (fix the underlying cause so the skin doesn't split at all). Moving from bandage to cure is what the durability ladder is about.

In a glue estate — the tangle of REST calls, webhooks, OAuth handshakes, sync jobs, and AI-generated connectors that holds Interpret's research tools together — every incident produces a postmortem, and every postmortem produces action items. The failure mode that kills organizations is not writing zero action items. It is writing thirty, assigning them to "the team," grading them all P2, and watching them age in a backlog until the next incident reverts them to P1 priority for about four days before the cycle repeats. **The goal of this lesson is to teach you how to convert postmortem learning into durable fixes that actually ship — and how to push those fixes as high up the ladder as the recurrence risk justifies.**

---

## What's actually happening

### The anatomy of an action item that lands

An action item is not a feeling ("we should be more careful with bulk writes"). It is a specific, scoped task with four properties:

1. **Specific** — "Add a reconciliation alert that fires when the nightly GEG profile sync writes zero rows to the `panel_members` table" is specific. "Improve monitoring" is not.
2. **Named owner** — a human being, not a team or a role. "Priya" can be held accountable. "Engineering" cannot. If you cannot name a person, you do not yet have an owner.
3. **Prioritized by recurrence risk** — the question is not "how bad was this incident?" but "how likely is this class of failure to recur, and how bad will the next one be?" An incident that cost four hours but involves PII export has a higher recurrence-risk priority than an incident that cost two days but was a one-off vendor outage.
4. **Lives in the real backlog** — not in the postmortem doc, not in a Slack thread, not in a Notion page that nobody checks. The item must be in the sprint board, the Jira project, or whatever system the team actually ships from.

Miss any one of these and the action item is decoration.

### The durability ladder

Think of failure-prevention as a ladder with four rungs. You always start at the bottom — you have to stop the bleeding before you can build a cure — but the goal is to climb as high as the recurrence risk warrants.

**Rung 1 — Manual remediation.** You run a script, you restore a backup, you revert a deployment. This fixes *this incident* for *this data*. The failure class survives intact. Cost to repeat: full incident cost again next time. Appropriate when the root cause is a one-off (a vendor bug that is already patched) or when you genuinely cannot invest more yet. Be honest about which it is.

**Rung 2 — Process change.** You change *how humans work* so the failure is less likely to recur. Examples: requiring a second-reviewer for any AI-generated connector before it touches the GEG profile sync; adding a step to the deploy checklist that verifies row-count parity before and after a bulk write; writing a runbook so the next responder does not have to reconstruct the mitigation from memory. Process changes are cheap to implement and meaningful, but they depend on humans following the process consistently. They erode under pressure.

**Rung 3 — Guardrail / automated check.** You add a machine that enforces the rule humans kept forgetting. Examples: a reconciliation alert that fires when write count deviates by more than 5% from the expected window; a dry-run diff step in the ETL pipeline that blocks execution if the overwrite would touch more than N rows; least-privilege database credentials so the sync job literally cannot drop a table even if the code tells it to; a PanelOps-style human-approval gate that intercepts any destructive write against the `panel_members` table and requires an explicit confirm before proceeding. Guardrails are more durable than process because they do not require human discipline. They fail when they are misconfigured, bypassed, or not maintained.

**Rung 4 — Impossible by design.** You restructure the system so the failure class cannot occur. Example: instead of your ETL job writing directly into the production `panel_members` table, it writes into a staging table, runs a diff to verify the delta is within expected bounds, and only promotes to production on a verified diff. A pipeline that cannot overwrite production directly cannot corrupt production directly, regardless of what the code or the human does. Design changes are expensive and slow — which is why you reserve them for failure classes with high recurrence risk and high blast radius.

The upward arrows on the ladder carry a rule: **push higher in proportion to recurrence risk.** A failure that happened once in five years and involved no PII is a Rung 1 or Rung 2 fix. A failure class that has surfaced twice in six months and touches the GEG panel's PII is a Rung 3 or Rung 4 fix, and you should be able to defend that choice to the operations leader who owns those records.

```mermaid
flowchart TD
    A["Manual fix\n(restore this batch — class intact)"]
    B["Process\n(require review of AI-generated connectors;\nrunbook)"]
    C["Guardrail\n(reconciliation alert · dry-run diff blocks\noversized overwrite · least-privilege creds ·\nhuman-approval gate)"]
    D["Impossible by design\n(staging-table promote on verified diff)"]

    A -->|"push higher in proportion to recurrence risk"| B
    B -->|"push higher in proportion to recurrence risk"| C
    C -->|"push higher in proportion to recurrence risk"| D

    style A fill:#fde8e8,stroke:#c0392b,color:#000
    style B fill:#fef3cd,stroke:#e67e22,color:#000
    style C fill:#d5f5e3,stroke:#27ae60,color:#000
    style D fill:#d6eaf8,stroke:#2980b9,color:#000
```

*The durability ladder: each rung makes the failure class harder to repeat; climb in proportion to how badly you need the class to die.*

### Fixing this incident vs. fixing the class

This distinction is the most important intellectual move in the whole postmortem. "Restore the corrupted batch" fixes *this incident*. "Stage-and-verify before any bulk write to panel_members" fixes *the class* — every future batch corruption of that type is now structurally prevented. The leverage ratio between the two is enormous. If the class recurs once a quarter and each incident costs two days of response plus researcher disruption plus PII-exposure risk, one Rung 4 fix is worth years of Rung 1 band-aids. The postmortem must name both, but the class fix is where the investment belongs.

In a glue estate with AI-generated connectors, the class is usually one of a small set: "AI-generated code that was never reviewed touched production data directly," "a sync job ran with credentials broader than it needed," "a webhook fired and we had no record of what it changed," "our ETL job had no row-count sanity check." Each of these is a class. The individual incident is just an instance.

### The post-guilt flood

After a painful incident — especially one involving PII, researcher disruption, or a public data-quality problem — the team's instinct is to generate thirty action items in the postmortem to prove they are taking it seriously. Resist this. Thirty items that nobody ships is worse than five items that all ship, because thirty items produce a false sense of safety, erode trust in the process when they age out, and make it harder to prioritize the next time. Choose five to seven items maximum per postmortem. Rank them. Assign each to a person. Get them into the sprint.

---

## The workflow (copy this)

**Step 1 — Draft the raw list in the postmortem doc.** Brainstorm freely. Write down everything that comes up.

**Step 2 — Tag each item with its rung.** Mark each as R1 (manual), R2 (process), R3 (guardrail), or R4 (design). If you cannot tell, it is probably too vague — rewrite it.

**Step 3 — Score recurrence risk.** For each item, ask: how likely is this class to recur in the next six months, and what is the blast radius if it does? Use H/M/L. PII exposure or data loss forces H.

**Step 4 — Cull to five to seven.** Keep the highest-recurrence-risk items. For items you cut, log them in a "parking lot" section of the postmortem — they are not lost, but they are not sprint commitments.

**Step 5 — Assign a named owner and a target sprint.** Not a team. A person. If nobody can own it this sprint, it goes in the next sprint explicitly, not in a vague future.

**Step 6 — Create real tickets.** Move each item from the postmortem doc into the team's actual backlog system. Link the ticket back to the postmortem doc. Close the loop.

**Step 7 — Verify at retrospective.** At the end of the sprint (or the next incident review), check: did the item ship? If yes, has recurrence of the class trended down? If the same class recurred before the fix shipped, escalate priority.

---

## Produce the artifact

Take the postmortem from L08 (the DB-restore incident). Produce a prioritized action-item list with the following structure for each item:

```
## Action Item: <short title>
- **Rung:** R1 / R2 / R3 / R4
- **Owner:** <named person>
- **Recurrence risk:** H / M / L
- **Rationale for this rung:** <one sentence — why not higher? or why this high?>
- **Specific work:** <one sentence of what "done" looks like>
- **Target:** Sprint N (or date)
- **Ticket:** <link or placeholder>
```

Your list must contain at least one item at each of R2, R3, and R4. It must have no more than seven items total. At least one item must reference the GEG panel PII context explicitly in the "specific work" field. At least one item must mention AI-generated connector review.

---

## Pitfalls

**Assigning to a team.** "The platform team will add monitoring" is not an action item. It is a wish. Every item needs a human name on it.

**Stopping at Rung 1 for a recurring class.** If you have restored the same batch three times in eighteen months, the next postmortem that produces only a Rung 1 action item is a policy failure, not a technical one. The operations leader who owns the GEG panel will notice.

**Climbing too high too fast without shipping.** Rung 4 is the goal for high-recurrence classes, but a staging-table-promote architecture might be a two-sprint project. Do not let the perfect Rung 4 block the good Rung 3 that can ship this week. Ship the guardrail now; schedule the design change for next quarter.

**Merging "fix this incident" and "fix the class" into the same ticket.** They are different work, different owners, different timelines. Keep them separate or the class fix will be closed when the incident is resolved.

**Writing action items in the postmortem and never moving them.** The postmortem doc is not a backlog. If the items do not land in the sprint board, they will not ship.

**Over-indexing on blame-adjacent wording.** "Review required for AI-generated connectors" is a process item. "Require Priya's approval before any Lovable/Base44/Cursor-generated connector is merged to the sync pipeline" is also a process item, and it is specific and actionable — but frame it as a systemic guardrail, not as distrust of whoever generated the connector. The same standard applies to human-written code.

---

## Terms used

**Action item** — A specific, owner-named, prioritized task that emerges from a postmortem and lives in the real backlog.

**Durability ladder** — A four-rung framework (manual remediation, process change, guardrail/automated check, impossible by design) for categorizing how permanently a fix addresses a failure class.

**Failure class** — The general category of failure of which this incident is an instance. Fixing the class prevents all future instances of that type.

**Guardrail** — An automated enforcement mechanism (alert, blocking check, permission boundary, approval gate) that makes it harder to repeat a failure even when humans are not paying attention.

**Human-approval gate** — A step in a workflow that requires explicit human confirmation before a destructive or participant-facing action proceeds. In PanelOps terms, the agent proposes; the human approves or declines.

**Least-privilege credentials** — Database or API credentials scoped to only the permissions the job actually needs. A sync job that only reads and upserts rows should not hold DROP TABLE permissions.

**Post-guilt flood** — The tendency, after a painful incident, to generate an unrealistically large number of action items that cannot all be resourced and therefore do not ship.

**Recurrence risk** — A combined score of how likely the failure class is to occur again and how bad the next instance would be. PII exposure or data loss forces this to High regardless of probability.

**Reconciliation alert** — A monitor that compares expected and actual state (row counts, record hashes, sync timestamps) and fires when divergence exceeds a threshold.

**Staging-table promote** — A design pattern in which an ETL job writes to a staging table, validates the diff, and only promotes to the production table on a verified result — making direct corruption of production structurally impossible.

---

## Going deeper

The durability-ladder framing echoes Google's SRE "error budget" philosophy: make reliability a design property, not a operational heroics property. The canonical text is the Google SRE Book (free at sre.google), especially the chapters on eliminating toil and the production excellence review.

For the AI-generated connector review process (Rung 2), the key insight is that Lovable, Base44, Claude Code, and Cursor produce working-looking code fast, which means the review step that would normally slow a developer down gets skipped under time pressure. The process fix is not "be more careful" — it is a mandatory gate: no AI-generated connector merges to the integration pipeline without a named human reviewer sign-off in the PR. This is a cheap process fix that prevents a whole class of untested glue reaching production data.

For the human-approval gate (Rung 3), the PanelOps model is the reference: the agent or the automation proposes a destructive action, surfaces it with full context (what will change, how many rows, which participant IDs are affected), and a named human must explicitly approve or decline before execution proceeds. This is not a bureaucratic slowdown — it is the difference between "an automation corrupted 4,000 GEG participant records silently" and "an automation proposed corrupting 4,000 GEG participant records and a human said no." The audit log entry from the decline is itself valuable evidence.

For the staging-table-promote pattern (Rung 4), the architectural investment pays for itself the first time an ETL bug generates a malformed diff and the promotion gate catches it before it touches production. In Supabase/Postgres terms, this is straightforward: a `panel_members_staging` table, a diff-verification function, and a promotion transaction that only commits if the diff is within bounds. The complexity is in defining "within bounds" for your specific sync patterns — which is exactly why this belongs in a design conversation, not a postmortem sprint.

Finally: close the loop. Set a reminder for sixty days after the postmortem. Check whether the action items shipped. Check whether the incident class has recurred. If both are true — items shipped and no recurrence — the postmortem worked. If items shipped but the class recurred anyway, your rung was too low and you need to climb. If items did not ship, you have a process problem upstream of the postmortem, and that is worth its own conversation with the operations leader who is trusting you to make her integrations and her panel data un-break-able.
