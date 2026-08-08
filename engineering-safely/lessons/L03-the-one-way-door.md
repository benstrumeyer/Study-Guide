# L03 — The One-Way Door

> **Two-way doors should be decided fast and cheap; one-way doors demand ceremony — and the dangerous trap is the action that masquerades as reversible but isn't.**

**Tier:** Novice  ·  **Lesson handle:** A classification of six operations as two-way vs one-way doors, each one-way door annotated with the specific reason it can't be cheaply undone, including at least one operation that looks reversible but is secretly a one-way door, with the disguise named.

---

## Intuition

Picture the entrance to a busy downtown restaurant. There's a revolving door at the front — you push into one of the glass panels, step forward, and you're inside. But you also still control your fate: you can keep pushing, all the way through into the lobby, or you can push back the other way and step out onto the street again. The revolving door is forgiving. It was designed to be forgiving. You don't have to be certain before you enter.

Now picture a different kind of door: the kind you find on an airplane, or in a secure server room, or in a bank vault. You pull it open, you step through, and you hear the latch click behind you. There is no handle on the inside. The door does not revolve. You are now on the other side, and whether that's where you wanted to be is no longer a negotiable question.

The regret that accumulates in software operations — the 2 a.m. pages, the data-loss post-mortems, the customer support firestorms — almost always comes from one pattern: someone treated a bank-vault door like a revolving door and walked through at a comfortable, unhurried pace because nothing about the moment felt heavy. The door looked ordinary. There was no skull-and-crossbones. Maybe someone had walked through it before without incident. So they stepped through, heard the click, and then discovered what was on the other side.

Jeff Bezos made this framing famous inside Amazon, but the underlying logic is older than any tech company and more general than software. Any consequential decision in any field falls somewhere on the spectrum between "I can easily walk this back" and "once I do this, the world has changed in a way I cannot cheaply reverse." The insight is not to slow down across the board — that's its own dysfunction, as we'll see — but to apply your finite stock of caution specifically to the door that locks.

---

## What's actually happening

### The two-way door: fast, cheap, correctable

A two-way door is any operation whose effects can be undone quickly, at low cost, and by you, right now, before the harm compounds. The defining property is not "theoretically reversible with enough effort" — it's "reversible by me, now, before the situation gets worse."

Common two-way doors in software:

- **Deploying a new feature behind a feature flag that is currently off.** The code is in production, but no users see it. Turning the flag on is one-way from the user's perspective only if you've wired it that way; if the flag is a simple boolean you control, flipping it back is immediate.
- **Changing a config value that your service reads on the next request cycle.** A wrong config value is live for seconds to minutes before you notice, and reverting it is a one-line change.
- **A blue/green deploy where the old environment is still warm.** You routed traffic to the new version, but the old version hasn't been torn down. Re-routing traffic back takes less than a minute.
- **A soft delete on a record that your retention policy keeps for thirty days.** The record is "deleted" from the user's view, but it's still in the database with a `deleted_at` timestamp. You can undelete it with a single UPDATE.
- **Renaming a variable in a module with no external consumers.** If the tests go red, you revert. The world hasn't noticed.

The key behaviors around two-way doors: **decide them fast and cheap.** Don't call a three-hour meeting about whether to rename the variable. Don't require four approvals to turn on a flag for an internal beta group. When you over-ceremonialize two-way doors, you grind your team to a halt, you train people to ignore the ceremony (which then fails to protect you on the one-way doors that matter), and you waste the most expensive resource you have: engineering attention.

Two-way doors are the normal, healthy throughput of your operation. Most decisions fall here. This is good. Treat them accordingly.

### The one-way door: slow down, get eyes, be certain

A one-way door is any operation where, once done, the harm has landed or the cost of undoing it is high enough that "just undo it" is not a real answer.

The criterion is blunt: **Can I undo this, now, before real harm lands?** Not "could a DBA with fifteen hours of downtime recover the data?" Not "technically there's a backup tape somewhere." Not "our restore procedure exists in theory." The question is: *me, now, before someone is hurt.*

If the answer is no, you are looking at a one-way door, regardless of what the code comments or the runbook calls it.

Concrete one-way doors:

**Mass email or push notification to your entire user base.** Once that SMTP call returns, the emails are in inboxes. You cannot unsend them. If the subject line has a typo, if the discount code is wrong, if you sent it to the wrong segment — you will be writing an apology email, not undoing the first one. The blast has landed.

**A hard delete with no retention policy.** `DELETE FROM orders WHERE ...` without a `deleted_at` column and without a backup you've tested and can restore in minutes is a one-way door. The rows are gone. If your WHERE clause was slightly too broad, if the join condition was wrong, if you misunderstood which records to target — you find out after the fact, not before.

**Dropping a column that other services are actively reading.** Even if your migration script has a `down` function that adds the column back, the down function does not restore the data that was in that column. And in the seconds between the `DROP COLUMN` and any potential rollback, any service that reads that column will be throwing errors. If there is no zero-downtime coordination, this is a one-way door.

**Exposing a secret.** A private key, an API credential, an OAuth secret committed to a public repository or logged to a shared log aggregator — once it's out, it's out. Rotating the secret is damage control, not reversal. Any attacker who captured it between exposure and rotation has already won. The exposure cannot be unexposed.

**Charging a card or triggering a financial payout.** Stripe charges can be refunded, but a refunded charge is not the same as a charge that never happened. The customer's bank statement already showed a debit. A wire transfer to a vendor is especially difficult to claw back. Billing operations have real-world finality that code does not.

**Publicly publishing information that violates a user's privacy.** You can take a blog post down, but you cannot un-cache it from every crawler, un-screenshot it from every person who saw it, or unread it from every inbox it arrived in.

### The masquerade: doors that look two-way but aren't

This is the most dangerous category, because your guard is down. You believe you have a fallback. You move at revolving-door speed. And then you hear the click.

**Soft delete with zero retention.** Your schema has a `deleted_at` column. This feels safe — it's "soft," right? But if your data retention policy (or lack of one) means you run a nightly job that permanently purges records where `deleted_at < NOW() - INTERVAL '30 days'`, and you discover the mistake on day 31, the soft delete was always a one-way door. You had thirty days of two-way-door window. After that window, the door locked. If your purge job runs more aggressively — or if no one ever wrote the undelete code — the window may be even shorter than you think.

```mermaid
stateDiagram-v2
    [*] --> Active
    Active --> SoftDeleted: deleted_at set
    SoftDeleted --> Active: undelete within window
    SoftDeleted --> Purged: nightly purge job<br/>after retention window
    Purged --> [*]
```

*A soft delete is a two-way door only until the purge job runs — after that it's a one-way door wearing a two-way door's name.*

**A rollback that orphans or corrupts data written under the new schema.** You deployed a migration that changed a column from nullable to non-null and backfilled existing rows. Users have been writing new rows against the new schema for two hours. Now something is wrong and you want to roll back the migration. Your down migration re-allows null in that column — but what happens to the two hours of new data that expects the non-null invariant to hold? Your application code at the old version didn't know about those rows. You have not actually stepped back through the door; you have stepped into a third room that neither version of your code understands.

**A migration whose down-step loses data.** Your migration adds a new column, moves data into it from two old columns (combining them), and drops the old columns. The up migration is destructive — it drops columns. The "down" migration can re-add the columns, but it cannot put the original data back, because it was never preserved anywhere. The rollback button exists but it does not do what you think it does.

**Tombstoned records that have already been purged upstream.** Your service marks records as tombstoned rather than deleting them, but the upstream data warehouse syncs and then prunes tombstoned records every hour as a storage optimization. Your records are tombstoned. Your service thinks it can un-tombstone them. The warehouse already pruned them forty-five minutes ago. The dependent reports and aggregates built from that warehouse data are already wrong and have propagated downstream.

**The feature flag that looks like a kill switch but isn't.** You enable a feature behind a flag. The feature writes new data in a format that old code cannot read. You turn the flag off. Old code is now serving requests against data it was never designed to parse. Turning the flag off does not roll back the data writes that already happened. The "kill switch" killed the feature's visibility; it did not kill its effects.

The pattern in every masquerade is the same: there is a layer you can reverse (the code, the flag, the schema state, the soft-delete bit) and a layer you cannot (the data written, the purge already run, the downstream propagation already complete). The reversible layer gives you the psychological sense of a two-way door. The irreversible layer is where the actual harm lives.

### The honest test

When you are about to take an action and you want to know which kind of door you're standing at, ask the question precisely:

**Can I undo this, now, before real harm lands?**

Break that down:
- *Can I* — not "can a DBA," not "can we theoretically," not "can the SRE on call if they work through the weekend." You. The person taking the action.
- *now* — in the next few minutes, not in the next few days with a support ticket.
- *before real harm lands* — before a user's data is gone, before a customer is charged incorrectly, before a competitor has your API key, before the press release goes out, before the support queue fills up.

If the answer to any part of that question is no, treat it as a one-way door. Apply ceremony accordingly.

### Why this is the load-bearing decision of safe operations

Rung 2 gave you the two-axis map: blast radius and reversibility. One-way doors are, definitionally, operations with low reversibility. Some of them also have high blast radius (the mass email, the DROP TABLE on a heavily-read table). The operations in the wide-and-irreversible corner of that map are almost always one-way doors.

This classification — two-way or one-way? — is the practical shortcut that makes the blast-radius framework actionable. You don't need to score every operation on a two-dimensional grid in real time. You need to ask one question: *Is this door going to lock behind me?* If yes, slow down. Everything else that follows in this guide — dry-runs, backups, staged rollouts, pre-mortems, two-person checks — is a set of tools you reach for specifically because you've correctly identified that you're standing in front of a one-way door.

The classification is also what prevents ceremony from spreading everywhere and becoming meaningless. If you require four approvals for every deploy, engineers learn to get four approvals on auto-pilot, without actually reading what they're approving. The approvals become theater. But if ceremony is reserved for one-way doors — the operations where walking back through is genuinely not possible — then each time that ceremony triggers, it carries weight. People in the review actually read the change, because they know it matters.

Over-ceremonializing two-way doors is not just a productivity failure; it actively degrades your safety culture, because it trains people to treat ceremony as overhead rather than protection.

---

## The workflow (copy this)

Use this decision procedure every time you are about to execute an operation against a live environment, a real data store, or any external system.

1. **Name the operation in plain English.** Not "run the script" — "delete all user records where last_login < 2022." Naming it precisely forces you to think about what it actually does.

2. **Ask the honest test question out loud (or in writing):** Can I undo this, now, before real harm lands?

3. **If yes — proceed, but stay alert.** Two-way doors should be decided and executed without excess ceremony. Note mentally that you've classified it as reversible so that if something unexpected happens in the next few minutes, you know to act immediately.

4. **If no — or if you are even slightly uncertain — do not proceed yet.** Pause. Move to step 5.

5. **Name the specific reason it's a one-way door.** Write it down, even if just in a Slack message to yourself: "This is a one-way door because the DELETE has no soft-delete path and our backup is twelve hours old." Naming the reason makes it concrete and communicable. It also forces you to check whether your assumption is correct.

6. **Check for masquerade signals:**
   - Does this operation write data that a rollback would not restore?
   - Is there a purge job, a downstream sync, or a caching layer that will propagate the change before you could undo it?
   - Does the "undo" path assume data still exists that might already be gone?
   - Have other services already started reading the new state?

7. **Determine what ceremony this door earns.** At minimum: a second set of eyes. Depending on scope: a dry-run to preview exactly what will be affected (Rung 4), a verified backup to restore from (Rung 5), a staged rollout to limit blast radius (Rung 6), or a pre-mortem and change window (Rung 9).

8. **Execute only after the ceremony is complete.** Not partway through. Not "I'll get the backup after." Before.

---

## Produce the artifact

The lesson handle is a classification of six operations. Here is the template to fill out. Produce one of these for any real change you are about to make, choosing six operations from that change's surface area.

```
# Door Classification — [Context / Change Name]
# Date: [YYYY-MM-DD]
# Engineer: [your name]

---

## Operation 1: [Name the operation precisely]
Classification: TWO-WAY DOOR
Why reversible: [Specific, concrete reason — how would you undo it, how long would it take, who can do it]
Proceed with: [Normal pace / standard review]

---

## Operation 2: [Name the operation precisely]
Classification: ONE-WAY DOOR
Why it cannot be cheaply undone: [Specific reason — what data is lost, what external system is notified, what state propagates]
Ceremony required: [List: dry-run, second reviewer, verified backup, etc.]

---

## Operation 3: [Name the operation precisely]
Classification: ONE-WAY DOOR
Why it cannot be cheaply undone: [Specific reason]
Ceremony required: [List]

---

## Operation 4: [Name the operation precisely]
Classification: TWO-WAY DOOR
Why reversible: [Specific reason]
Proceed with: [Normal pace / standard review]

---

## Operation 5: [Name the operation precisely]
Classification: ⚠️  MASQUERADE — looks two-way, is one-way
The disguise: [What makes it look reversible — the "undo" button, the soft-delete column, the rollback script]
The real lock: [What layer cannot be reversed — the data already written, the purge already run, the downstream already propagated]
Why it cannot be cheaply undone: [Specific reason]
Ceremony required: [List]

---

## Operation 6: [Name the operation precisely]
Classification: ONE-WAY DOOR
Why it cannot be cheaply undone: [Specific reason]
Ceremony required: [List]
```

**Example — filled in for a user-data cleanup change:**

```
# Door Classification — Q3 Inactive User Cleanup
# Date: 2024-08-14
# Engineer: A. Okonkwo

---

## Operation 1: Deploy updated application code with new "inactive" badge UI
Classification: TWO-WAY DOOR
Why reversible: Blue/green deploy, old environment is warm. Re-routing traffic takes ~60 seconds.
  No data changes. No external notifications.
Proceed with: Normal deploy process, no extra ceremony.

---

## Operation 2: Send "we've missed you" email to 280,000 inactive users
Classification: ONE-WAY DOOR
Why it cannot be cheaply undone: SMTP calls return before we could intervene even if we noticed
  an error immediately. Emails are in inboxes within seconds. No recall mechanism exists.
  If the discount code or the unsubscribe link is wrong, we are writing an apology, not undoing.
Ceremony required: Second reviewer on email template + segment query. Dry-run against test
  segment of 50 internal addresses. Legal sign-off on copy. Explicit go/no-go before send.

---

## Operation 3: Soft-delete inactive user records (set deleted_at = NOW())
Classification: ONE-WAY DOOR
Why it cannot be cheaply undone: Our nightly purge job permanently removes records where
  deleted_at < NOW() - INTERVAL '90 days'. That's not today's risk — but the window is finite.
  More immediately: our audit log service syncs deletes to an external SIEM within 15 minutes,
  which flags deleted records as closed and stops ingesting events. Undeleting a record does
  not reopen the SIEM case or recover the events dropped during the gap.
Ceremony required: Verify soft-delete + purge schedule. Confirm SIEM re-ingestion behavior
  before executing. Second reviewer on WHERE clause. Dry-run COUNT before live run.

---

## Operation 4: Turn on "inactive user" feature flag for internal team only (50 users)
Classification: TWO-WAY DOOR
Why reversible: Flag is a boolean. Internal users only. No data writes triggered by flag state.
  Turning it off takes one config change, effective on next request.
Proceed with: Normal flag rollout, no extra ceremony.

---

## Operation 5: Run migration to merge first_name + last_name into display_name, drop originals
Classification: ⚠️  MASQUERADE — looks two-way, is one-way
The disguise: Migration has a "down" function that re-adds first_name and last_name columns.
  The rollback button appears to exist.
The real lock: The down function adds empty columns. It does not restore the data that was
  in first_name and last_name before the up migration ran. The data was moved into display_name
  and the originals were dropped. Any rollback produces a schema with two blank columns
  and an application that reads from them, returning nulls for every user.
Why it cannot be cheaply undone: Data loss is baked into the up migration's DROP. No copy
  was preserved. Restoring would require a full database restore from backup, which takes hours
  and loses all writes since the backup was taken.
Ceremony required: Export first_name + last_name to a side table before migration. Verify
  that side table is populated. Keep side table for 30 days post-migration. Get second reviewer
  to audit the down step and confirm it is explicitly labeled as data-lossy in the PR.

---

## Operation 6: Hard-delete records from the old_sessions table (no soft-delete column exists)
Classification: ONE-WAY DOOR
Why it cannot be cheaply undone: Hard DELETE with no retention. No soft-delete column.
  Our most recent backup is from last night (12 hours ago). If the WHERE clause is wrong,
  recovery requires a full restore — and we lose 12 hours of new sessions.
  Session data is used by fraud detection; incorrect deletes corrupt the fraud model's training window.
Ceremony required: Scoped SELECT with identical WHERE clause first (verify row count).
  Second reviewer on query. Take a targeted backup of affected rows to a side table before DELETE.
  Execute during low-traffic window. Keep side table for 14 days.
```

---

## Pitfalls

**Pitfall 1: Misclassifying a one-way door as two-way — the dominant failure**
The tell: You feel confident the operation is reversible because "there's a rollback script" or "it's just a config change." You have not asked the honest test question. You have not checked whether the rollback script actually restores data, or whether the "config change" triggers downstream effects that don't un-trigger when you revert.
Fix: Ask the precise question: *Can I undo this, now, before real harm lands?* Then follow the masquerade checklist. Write down the specific reversal path — not "there's a rollback" but "I would run X, it would do Y, and the data in state Z would be restored." If you can't write that down concretely, the door may be one-way.

**Pitfall 2: Over-ceremonializing genuine two-way doors**
The tell: Your team requires a change request ticket and three approvals before changing a feature flag back off. Engineers are frustrated. The approval process takes two days. People start bypassing it informally. The ceremony has become theater.
Fix: Classify honestly. If the operation is genuinely reversible — the rollback is fast, cheap, and available to the person taking the action — remove the overhead. Reserve ceremony for the operations that earn it. This is not about being reckless; it's about keeping the ceremony signal meaningful.

**Pitfall 3: Trusting the word "soft" in soft delete**
The tell: You assume "soft delete" means "reversible delete" without checking the retention policy, the purge schedule, and whether undelete logic actually exists and has been tested.
Fix: For any soft-delete system, answer these questions before relying on it as your safety net: How long are soft-deleted records retained? Who runs the purge and on what schedule? Is there an undelete operation in the application layer, or just in the database? Has the undelete path ever been tested with real data in production?

**Pitfall 4: Assuming rollback restores data**
The tell: You point to the "down" migration or the "rollback" step in your deploy pipeline as proof that the operation is two-way. You have not looked at whether the down migration is data-lossy.
Fix: Read the down migration. Does it re-add columns that were dropped? What data goes in those columns? Does it reconstruct data from somewhere, or does it produce an empty or null-filled schema? A down migration that adds columns without filling them is a structural rollback with a data gap. That gap is a one-way door hidden inside what looks like a two-way door.

**Pitfall 5: Treating "technically recoverable from backup" as "reversible by me now"**
The tell: When asked whether an operation is reversible, you say "yes, we have backups." You have not verified that the backup is current, that you have the credentials and runbook to restore from it, that the restore completes in a timeframe short enough to prevent real harm, or that a partial restore is possible (versus a full restore that overwrites all recent writes).
Fix: "We have backups" is a starting point, not an answer. The honest answer is: "Our most recent backup is from [time], restoration takes approximately [duration], and I have personally tested the restore procedure [never / on a staging environment / on production during a drill]." If that answer reveals that the backup would not actually save you before harm lands, the operation is a one-way door.

**Pitfall 6: Letting urgency dissolve the classification**
The tell: Something is going wrong right now. You need to fix it fast. You execute a mitigation without asking whether it's a one-way door because there's no time. The mitigation turns out to be worse than the original problem.
Fix: Under pressure, the classification question takes ten seconds. "Is this going to lock behind me?" is a fast question. The answer changes whether you spend the next hour fixing a problem or the next two weeks explaining a data loss. Urgency is the most common reason people treat one-way doors like revolving doors. It is not a valid excuse; it is a risk factor you need to work against deliberately.

---

## Terms used

- **Two-way door**: An operation whose effects can be undone quickly, at low cost, by the person taking the action, before real harm compounds. Decide these fast and cheap.
- **One-way door**: An operation where, once done, the harm has landed or the cost of undoing it is high enough that "just undo it" is not a realistic answer. Slow down, gather eyes, apply ceremony.
- **Reversibility**: The property of an operation that allows its effects to be undone. True reversibility requires that the undo be available to you, now, before harm lands — not theoretically available to someone with enough time.
- **Irreversible action**: An action whose effects cannot be cheaply or quickly undone. May be irreversible because data is permanently deleted, because external systems were notified, because financial transactions cleared, or because the rollback path does not restore the data that was changed.
- **Hard delete**: A permanent DELETE from a data store, with no soft-delete column, no retention period, and no way to recover the deleted rows except from a backup.
- **Soft delete**: A pattern where records are marked with a `deleted_at` timestamp rather than being physically removed. Appears reversible; may be a one-way door depending on the retention and purge policy and whether undelete logic exists.
- **Blast radius**: How far the damage from an operation spreads — how many users, systems, or records are affected if something goes wrong.
- **Rollback**: Reverting code, configuration, or schema to a prior state. Does not automatically restore data written under the new state; a code rollback and a data rollback are separate operations.
- **Rollback of behavior vs data**: A critical distinction. Rolling back code returns the application to previous logic; it does not restore data that was created, modified, or deleted while the new code was running. These are separate rollback axes and must be addressed separately.
- **Feature flag**: A configuration switch that enables or disables a feature in a live system without a code deploy. Often a genuine two-way door — but only if the feature does not write data that old code cannot read.
- **Safety theater**: The performance of safety steps without the substance — running a dry-run but not reading the output; getting an approval but not actually reviewing the change. Creates false confidence.
- **Ceremony**: The process controls around a dangerous operation — second reviewers, dry-runs, backups, change windows. Valuable when applied to one-way doors; wasteful and counterproductive when applied uniformly to all operations.
- **Honest test**: The precise question that determines whether an operation is a one-way door: "Can I undo this, now, before real harm lands?" All three components — can I, now, before harm lands — must be yes for the door to be genuinely two-way.
- **Masquerade**: An operation that presents as a two-way door (because a rollback exists, because a "soft" label is applied, because a flag can be toggled) but is actually a one-way door because the reversible layer does not cover the irreversible one.
- **Dry-run**: Executing a command or operation in a preview mode that shows what would happen without making real changes. The first line of defense once you've identified a one-way door worth caution. Covered in depth at Rung 4.
- **Scoped SELECT**: Running a SELECT query with the exact WHERE clause of the intended DELETE or UPDATE, to preview which rows will be affected before the state-changing command runs.
- **Write operation**: Any command that changes state — INSERT, UPDATE, DELETE, DROP, a deploy, a send, a charge. Contrasted with read operations, which observe state without changing it.
- **Read operation**: Any command that observes state without changing it. Generally safe to retry and to do without ceremony.
- **Production**: The live environment serving real users with real data. The environment where one-way doors have their full, irreversible effect.

---

## Going deeper

**Read:**
The honest test question is not just a mental filter — it's a discipline that shows up in runbooks, code reviews, and incident post-mortems. Notice when post-mortems trace back to "we assumed we could roll it back" and look at what assumption specifically was wrong.

**Practice:**
Take the last three deploys or data changes you shipped. Apply the door-classification template retroactively. Was anything you treated as two-way actually a one-way door in disguise? If yes, what was the masquerade? Write the disguise down explicitly — that's what you're training yourself to see before the next one.

**Practice:**
For your next change of any meaningful scope, fill out the artifact template before executing. Six operations, classified. Notice whether the act of writing it down changes what you decide to do or how you prepare.

**Bridge to Rung 4:**
Once you've correctly identified that you're standing at a one-way door, your next question is: *what exactly will this do?* The cheapest way to answer that question before you step through is to run a preview — a dry-run, a `--plan`, a scoped SELECT with the same WHERE clause as your DELETE. Rung 4 is about how to preview operations so that when you do walk through the one-way door, you are walking through it with eyes open, not guessing. The classification tells you the door is locked; the preview tells you what's on the other side.
