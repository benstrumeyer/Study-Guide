# The Migration Mindset: Reversible Steps, Not One Big Edit

> Reframe a migration from a single risky edit into a chain of small changes where every step is reversible on its own and old and new shapes coexist.

**Tier:** Beginner · **Lesson handle:** A written step-list for a real or hypothetical migration on your stack, with a named rollback action for every step and an explicit "safe stopping point" between each pair of steps.

---

## Intuition

Imagine you need to replace a bridge over a river. One approach: close the bridge on Friday night, tear it down, pour new concrete, wait for it to cure, and reopen Monday morning. If anything goes wrong — the concrete pours wrong, a rebar shipment is late, inspectors reject the design — the river crossing is closed and there is no Plan B. Every car, every truck, every ambulance is stuck. That is a big-bang migration.

The other approach: build the new bridge beside the old one. You do this while the old bridge still carries traffic. When the new bridge is structurally complete and inspected, you flip the traffic lights. Now vehicles cross the new bridge. The old bridge sits there, unused but intact, until you are certain the new one is solid. Then — and only then — do you demolish the old one. The river never closes.

That second approach is what a safe migration looks like in software. The old shape and the new shape coexist. Traffic shifts gradually. Nothing is demolished until the new shape has proven itself under real load. And at any point before the demolition, you can reverse course because the old bridge is still there.

This mindset sounds obvious when you say it out loud, but the instinct most people bring to a migration is the first one. They treat a schema change like editing a Word document: delete the old paragraph, type the new one, save. That instinct is wrong in production, and it is especially wrong when your data belongs to real people — consented panelists whose PII, payment histories, and screening records are the entire asset your research clients are paying for.

---

## What's actually happening

A production database is not a Word document. It is a shared resource that many processes read and write simultaneously — your application servers, background jobs, webhook handlers, AI-generated glue scripts, manual SQL queries from a data analyst, survey tool imports, incentive-payment exports. In an AI-generated SaaS estate like Interpret's GEG stack, you may not even have a complete inventory of every reader. A Lovable-generated webhook handler, a Base44 automation, a Cursor-written cron job — any of them could be reading a column you thought nobody used.

When you change the shape of a table in a big-bang, you make all of those readers wrong at the same instant. Some of them will throw errors you will see. Others will silently produce garbage — wrong participant counts, mislinked incentive records, survey responses attached to the wrong panelist profile. The silent ones are the dangerous ones. They can corrupt data for hours before anyone notices, and by then the damage may be difficult to reverse.

**The only way to avoid this is to never let old and new be inconsistent at the same time.** You do this by making every migration step a non-breaking addition. You add the new thing before you remove the old thing. Both exist simultaneously. You shift readers to the new thing gradually. You verify the new thing is correct. Then you remove the old thing. This sequence is the whole lesson. Everything that follows in this guide is an elaboration of that sequence.

There is a second, equally important principle: **every step must be individually reversible, and reversing it must never destroy data.** This is a harder engineering requirement than it sounds. A rollback that truncates a table, drops a column that still has live data, or cancels an in-flight backfill halfway through is not a safe rollback — it is a second disaster stacked on top of the first. Reversibility has to be designed in, not hoped for. You think about the undo operation before you design the forward operation, the same way a surgeon plans the closure before making the incision.

**Why "individually" reversible matters:** a migration with ten steps where only the whole sequence is reversible gives you one chance to back out — right at the beginning, before you've done anything. A migration where each step is independently reversible gives you ten safe stopping points. If step 7 goes wrong, you reverse step 7, land safely on step 6, diagnose the problem, and retry. You do not have to undo six previous steps to get back to safety.

**The hidden reader problem in AI-generated estates.** In a mature, hand-crafted codebase, a senior engineer can do a reasonably complete audit of what reads a given column. In a stack built from AI-generated glue — which is the reality at many SaaS-heavy research agencies right now — that audit is much harder. Glue scripts are often written to solve one immediate problem and then forgotten. They may not be in version control. They may run as cloud functions with no central registry. The only safe assumption is that any column that exists is being read somewhere, by something, and you do not know what. This is why the parallel-change approach is not just good practice — it is mandatory when you cannot enumerate your readers.

---

## The workflow (copy this)

This is the mental template for any migration. Before you write a single line of SQL or code, produce this list.

```
Migration: [short description]
Goal: [what the data shape looks like after]

Step 1: [what you add or create]
  Safe stopping point: [what state the system is in if you stop here]
  Rollback: [exactly how you undo step 1 without data loss]

Step 2: [what you add or create — still no removals]
  Safe stopping point: [what state the system is in if you stop here]
  Rollback: [exactly how you undo step 2 without data loss]

Step N (first removal): [what you drop or delete]
  Gate: [what evidence proves it is safe to remove]
  Rollback: NOT POSSIBLE after this step — confirm before proceeding
  [Note: if rollback must remain possible, do not reach this step until proven]
```

Notice the structure. Additions come first, always. Removals come last, always. And the first removal step is marked explicitly as the point of no return. You do not reach that step until you have evidence — not confidence, evidence — that the new shape is correct and the old shape has no remaining readers.

**What "safe stopping point" means in practice.** At every step except the last removal, the system should be in a valid, consistent state where you could leave it indefinitely and nothing would break. Old readers still work. New readers, if any exist yet, also work. No data is in a limbo state where it exists in neither old nor new form. If you cannot articulate a valid stopping state after a given step, that step is too large and needs to be split.

**What a safe rollback looks like.** For additive steps — adding a column, creating a new table, adding a new webhook handler — the rollback is always safe: drop the column, drop the table, delete the handler. Nothing that existed before is touched. For steps that involve writing to both old and new shapes simultaneously (dual-write), the rollback is to stop the dual-write and revert to writing only to the old shape. For backfill steps, the rollback is to truncate the new column back to null. None of these destroy pre-existing data. That is the test: does my rollback destroy anything that existed before this step? If yes, redesign the step.

---

## Produce the artifact

Take one of the following scenarios (real or hypothetical for your context) and produce a written step-list following the template above:

**Option A (simpler):** A panelist profile table currently stores `full_name` as a single varchar column. You want to split it into `first_name` and `last_name` as separate columns while keeping `full_name` in place until all readers have migrated.

**Option B (more realistic for Interpret's estate):** An incentive-payment integration currently stores a vendor's external ID in a column called `vendor_id` (an integer). The vendor has moved to string-format UUIDs. You need to add a `vendor_uuid` column, backfill it from the vendor's API, shift your webhook handler to write to `vendor_uuid` on new records, and eventually deprecate `vendor_id`.

For whichever option you choose:
1. Write out every step in order.
2. For each step, name the rollback action explicitly.
3. Mark the safe stopping point after each step.
4. Identify the first step where rollback becomes difficult or impossible, and write a one-sentence gate condition that must be true before you proceed past it.
5. Count the steps. If you have fewer than four, your steps are too large — split them.

---

## Pitfalls

**Calling a two-step process "safe" when step 2 is actually destructive.** Adding the new column and immediately dropping the old column in the same migration script is still a big-bang — you have just named it two steps. A step is only genuinely separate if it can be deployed and left in production indefinitely without anything breaking.

**Assuming your rollback works without testing it.** A rollback that has never been run is a rollback that does not work. In lower-stakes scenarios, run the rollback in a staging environment before you run the forward migration in production. Know what the rollback looks like before you need it.

**Treating "we have a backup" as a rollback plan.** A database backup is a disaster-recovery tool, not a migration rollback tool. Restoring from backup takes time, affects all data (not just the migration's), and loses everything written between the backup and the restore. If your rollback plan is "restore from backup," your migration is not reversible — it is just recoverable at high cost. Design actual rollback steps.

**Skipping the inventory step.** Before any migration, list every known reader and writer of the columns you plan to change. In an AI-generated estate, this list will be incomplete. Note the gaps explicitly. The gaps are where your risk lives.

**The "it's just a small change" trap.** The instinct to do a big-bang is strongest when the change feels small. Renaming a column, changing a data type, adding a NOT NULL constraint — these feel harmless. They are not. A NOT NULL constraint added to a column with existing null values will fail. A column rename breaks every query and ORM mapping that references the old name. Small changes, applied in the wrong order, produce the same outage as large ones.

---

## Terms used

**Big-bang migration.** A migration approach where the old shape is replaced with the new shape in a single operation, leaving no safe stopping point and no practical rollback. All readers experience the change simultaneously.

**Parallel change (also: expand/contract).** A migration approach where the new shape is added alongside the old shape, both are maintained simultaneously, readers are shifted gradually, and the old shape is removed only after the new shape is verified. The named pattern for making the migration mindset concrete.

**Safe stopping point.** A system state, reachable after a migration step, where the application is fully functional using a consistent data shape and could remain in that state indefinitely without correctness problems.

**Rollback.** The action that undoes a single migration step and returns the system to the previous safe stopping point. A safe rollback never destroys data that existed before the step it undoes.

**Dual-write.** Writing the same logical data to both the old and new shapes simultaneously, so that neither shape becomes stale while readers are being migrated.

**Hidden reader.** A process or query that reads a column or table without being in the known inventory — common in AI-generated glue estates where scripts are created ad hoc and not centrally registered.

**Gate condition.** An explicit, evidence-based criterion that must be satisfied before proceeding to a non-reversible step (typically the first removal in a migration). Example: "Zero reads on `vendor_id` observed in query logs for 7 consecutive days."

---

## Going deeper

This lesson establishes the mindset. The next lesson (L03) makes it concrete with the named pattern — expand/contract — and walks through each phase with explicit SQL and code examples in the context of a panelist profile table.

The key intellectual move you are making by internalizing this lesson is a shift in what you think a migration *is*. It is not a schema change. It is a sequence of deployments, each of which leaves the system in a valid state. The schema change is just the first deployment in the sequence. The last deployment is the cleanup, which happens after you have proof.

For the interview context: when an operations leader asks "how do you make sure a migration doesn't break things," the wrong answer is "we test it in staging." Staging does not have all your hidden readers. The right answer is: "we never put the old shape and the new shape in conflict at the same instant. We add before we remove, we verify before we clean up, and every step has an explicit rollback that doesn't destroy data." That answer addresses her actual fear, which is not server downtime but silent data corruption in a panel she is legally and contractually responsible for.

One more thing worth saying explicitly: the discipline of reversible steps is not just a data-safety practice. It is a trust-building practice. When you can walk into a migration review and show a written step-list with a named rollback for each step and a gate condition before any destructive action, you are demonstrating that you have thought about failure before it happens. That is what separates engineering that can be trusted with someone else's data from engineering that cannot.
