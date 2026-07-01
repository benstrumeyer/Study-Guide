# Blast Radius and Reversibility: The Two Axes

> **Two questions decide how scared to be**: how far does damage spread if this goes wrong, and can I take it back?

**Tier:** Beginner  ·  **Lesson handle:** A drawn 2×2 (blast radius × reversibility) with six-plus real operations placed in quadrants, plus two sentences explaining why wide-but-reversible is less frightening than narrow-but-irreversible.

---

## Intuition

Picture three accidents, each with the same root cause — a moment of inattention — but wildly different consequences.

The first: you knock a full glass of water off your desk. The water fans out across your keyboard, your notebook, your phone case. Wide spread. But ten minutes later it is completely over: keyboard toweled dry, notebook open on the radiator, no lasting trace. The mess was wide, but the world is restored.

The second: you get a tattoo while tired and distracted and the artist misspells your intended design. The damage is narrow — one arm, maybe three square inches of skin. But the permanence is total. No amount of effort in the next hour, the next week, the next year gives you that clean arm back. The mess was small, but it is forever.

The third: you work at a company, a big promotional email goes out to every customer on the mailing list — forty thousand people — with the wrong discount code and a broken checkout link. It happened at 9:03 AM. By 9:05 AM, forty thousand inboxes hold that email. You cannot undeliver it. You cannot unread it on their behalf. The mess was wide, and it is forever.

These three accidents give you the map. Wide but reversible: frightening in the moment, fine in an hour. Narrow but irreversible: quietly permanent, easy to underestimate. Wide and irreversible: the corner that ends careers and sometimes companies.

Every operation you perform in engineering has a position on this map. The goal of this lesson is to make that map so automatic that you place operations on it without thinking — and then let the map tell you how much ceremony the moment deserves.

---

## What's actually happening

### Blast Radius: How Far Does Damage Spread?

Blast radius is a measure of scope. If something goes wrong with this operation, how much of the system — and how many people — are affected?

The scale runs roughly like this, from smallest to largest:

**One row, one record.** A `DELETE FROM orders WHERE id = 47` deletes exactly one order. If that's the wrong order, one customer is affected. Nobody else's data changed.

**One user.** A bad script that corrupts account settings for a single test user. The blast radius is still one person, even if it touches many tables — the harm is contained to one boundary.

**One service or host.** A misconfigured environment variable that crashes a single API server. Other servers in the same fleet keep running. Requests fail for traffic hitting that host; everything else proceeds normally.

**A user segment or a shard.** A faulty feature flag that activates for users with a certain locale setting, or a database migration that runs on one shard. A fraction of users are affected — painful, but bounded.

**All users.** A `DELETE FROM orders` with no WHERE clause. A deploy that crashes every server simultaneously. A config change that rolls out globally in one push. Nobody's requests succeed. Every customer sees the failure.

**Every downstream system.** The widest blast radius — an action that doesn't just affect users of one service but cascades: the shared authentication database that every other service depends on goes down; the message queue that dozens of consumers read from gets corrupted; the DNS change that breaks every subdomain at once.

Notice that blast radius is about the potential scope of harm given that something goes wrong. It is not about probability of failure. A `DROP TABLE users` on your production database has enormous blast radius even if you are ninety-nine percent confident you're running it on the right host. That one percent is the thing you're reasoning about.

### Reversibility: A Spectrum, Not a Binary

This is the axis most engineers think about carelessly. The instinct is to treat reversibility as yes or no: either you can undo it or you can't. The reality is a spectrum with at least four meaningful stops.

**Trivially reversible.** You can undo the action in seconds, with zero data loss, with no external dependencies. Flipping a feature flag back off. Rolling back a deployment to the previous image. Deleting a record you just inserted five seconds ago. The work to reverse is nearly identical to the work to perform. The window between action and consequence is so short that there's essentially no state to lose.

**Cheaply reversible.** You can undo it, but it costs a few minutes and a small amount of coordination. Reverting a merged pull request and redeploying. Restoring a single row from a point-in-time database snapshot. Modifying a config file and triggering a new deploy. The work is real, but it's measured in minutes and doesn't require anyone to lose sleep.

**Expensively reversible.** You can undo it, but the cost is real — hours of downtime, loss of some data, significant engineering effort, or an outage window. Restoring a database backup after a destructive migration. Recovering files from object storage snapshots after a bulk delete. Rolling back a schema migration that has already written incompatible data. Technically reversible, practically painful. You will lose something — time, writes, confidence — in the recovery.

**Genuinely irreversible.** There is no path back. The action has left your system and acted on the world, and the world does not support undo. Emails delivered. Push notifications received. Charges run against customer payment methods. SMS messages sent. Webhooks fired to third-party services that processed them and moved on. A regulatory disclosure submitted. Once these events happen, the universe has recorded them and your customers have experienced them, and no database rollback changes that.

The critical insight is that reversibility is about the *worst-case real-world cost of undoing*, not about whether a theoretical undo exists. An action that is "reversible" only by running a multi-hour restore from last night's backup, accepting eight hours of lost writes, is not the same as an action you can flip back with a single command. Both are technically reversible. They are not morally equivalent.

### The 2×2 Map

Place blast radius on the horizontal axis (narrow on the left, wide on the right) and reversibility on the vertical axis (reversible at the top, irreversible at the bottom). You get four quadrants.

```
                    NARROW              WIDE
                ┌───────────────┬───────────────┐
  REVERSIBLE    │               │               │
                │  Safe Corner  │  Survivable   │
                │               │   Corner      │
                │               │               │
                ├───────────────┼───────────────┤
  IRREVERSIBLE  │               │               │
                │  Contained    │   Danger      │
                │   Corner      │   Corner      │
                │               │               │
                └───────────────┴───────────────┘
```

**Safe Corner (narrow + reversible).** This is where the vast majority of day-to-day engineering work lives, and that's a feature, not a coincidence. Updating a single record in a transaction you haven't committed yet. Adding a config value for a feature that's behind a flag that defaults to off. Writing a new function that nothing calls yet. These actions have near-zero blast radius and can be trivially undone. You should be able to perform them quickly, without ceremony, without second-guessing. The whole point of good system design is to maximize the fraction of your work that lands here.

**Survivable Corner (wide + reversible).** A full production deploy that can be rolled back in two minutes. A database migration run inside a transaction that can be rolled back if the verify step fails. A config change pushed to all servers simultaneously, but with a kill switch that can revert it instantly. These are the operations that look scary because of their blast radius — they touch everyone — but are kept survivable because the team has invested in making them reversible. Wide blast radius with a fast, reliable escape hatch is far better than it looks. You need to know the hatch exists and has been tested.

**Contained Corner (narrow + irreversible).** Sending a single customer a mistaken refund. Hard-deleting a single record that cannot be recovered (no soft delete, no backup, no audit log). Running a destructive one-off script against a single test account that turns out to matter. These operations feel small because they only affect one thing, and they often don't get enough respect for that reason. But irreversible is irreversible. The harm is bounded, and that matters — nobody is going to lose their job over one deleted test account — but you cannot un-harm the one thing that was harmed. Narrow + irreversible deserves more caution than its size suggests.

**Danger Corner (wide + irreversible).** This is the quadrant that ruins people. A `DELETE FROM customers` without a WHERE clause executed against production, with no backup taken first. Sending a promotional email with a broken link to your entire customer list. Charging every customer's card twice because a payment idempotency bug fired at scale. Broadcasting a push notification with wrong information to ten million devices. These events share a structure: they happen everywhere at once, and they happen to a world that cannot be unwritten. Wide blast radius and irreversibility are individually dangerous. Together they are catastrophic.

### Where Your Attention Actually Belongs

You cannot bring full ceremony to every command you type. If you treated `git status` and `DROP TABLE production_users` with the same level of caution, you would be paralyzed and useless. The map exists precisely so you can calibrate: reserve your finite capacity for careful attention on the operations that deserve it.

Most operations live in the safe corner. Those get executed quickly, with normal judgment. Some operations live in the survivable corner — wide blast radius, but reversible — and those deserve a glance to confirm the escape hatch exists and is ready. A small set of operations approach the contained corner (narrow + irreversible), and those get a moment of explicit pause. The operations that approach the danger corner — wide blast radius combined with irreversibility — get ceremony: a second set of eyes, a dry run first, a backup taken and verified before proceeding, an explicit acknowledgment of what will happen.

The map doesn't add ceremony. It concentrates it where it matters.

### The Key Insight: Reversibility Usually Trumps Radius

This is the most important thing in this lesson, and it runs against instinct.

When engineers think about scary operations, they tend to fixate on blast radius. "This affects all users — that's the thing that scares me." But consider the asymmetry:

A reversible operation that hits every user might cause fifteen minutes of degraded experience before it's rolled back. The customers are briefly unhappy. You post an incident report. You fix the root cause. A week later, nobody remembers.

An irreversible operation that hits one customer causes that customer permanent harm. Maybe it's a billing error that erodes their trust permanently. Maybe it's a data deletion that loses something they cannot recover. Maybe it's an email that disclosed something sensitive to the wrong address. The harm is small in scope but it cannot be unmade.

The wide-but-reversible scenario is survivable. The narrow-but-irreversible scenario is not, for the person or system it hit.

This asymmetry has a practical consequence: when you cannot shrink blast radius — when you're doing an operation that necessarily touches a large surface — fight to preserve a way back. Invest in reversibility. Take the backup before the migration runs. Write the rollback script before the deploy goes out. Test the restore, not just the backup. Make reversibility real, not theoretical.

And when something is genuinely irreversible — when emails will be sent, charges will run, webhooks will fire — that is the time to slow down, double-check, and confirm, regardless of how small the scope is.

### How the Axes Map to the Rest of This Guide

This 2×2 is the coordinate system the entire guide lives in. Every other rung is, at root, a technique for either shrinking blast radius or improving reversibility (or both).

Rung 3 (The One-Way Door) takes the reversibility axis and sharpens it into a single diagnostic question: is this a one-way door or a two-way door? That framing — which Jeff Bezos popularized for organizational decisions — applies with even more force to engineering operations. A one-way door is a production event you cannot walk back through.

Rung 4 (Read Before You Write: Dry-Runs and Scoped Selects) is a technique for reducing blast radius before you commit it: run the SELECT that shows you what the DELETE would touch, use `--dry-run` to see what the deploy would change, preview the scope before you make it real.

Rung 5 (Backups, Snapshots, and Rollback-First Thinking) is the reversibility axis made concrete: backups and snapshots are how you buy a way back when the operation itself is irreversible. A database backup taken and verified before a migration converts an operation from "expensively irreversible" to "expensively reversible." That shift is worth enormous effort.

Rung 6 (Staged Rollout: Canary, Percentages, and Blast-Radius Control) is the blast radius axis made concrete: instead of deploying to all users simultaneously, you deploy to one percent, watch the metrics, expand if healthy. You are shrinking blast radius by staging exposure rather than releasing it all at once.

Everything else in the guide is a variation on these two moves: shrink the radius, improve the reversibility. Now you have the map.

---

## The Workflow (copy this)

When you are about to execute an operation — especially one that writes, deletes, sends, charges, or deploys — run through these steps before your finger hits Enter.

**Step 1: Name the operation concisely.**
What exactly are you about to do? Write it in one sentence. "Delete all records from the sessions table where last_active is before 2024-01-01." "Deploy the new checkout flow to production." "Send a re-engagement email to users who haven't logged in for ninety days." The act of naming it precisely often surfaces scope you hadn't thought about.

**Step 2: Estimate blast radius.**
If this operation goes wrong — if the WHERE clause is wrong, if the deploy introduces a bug, if the email goes to the wrong segment — how many rows, users, services, or downstream systems are touched? Map it to the spectrum: one record, one user, one service, a segment, all users, or every downstream system. Write it down.

**Step 3: Assess reversibility.**
If it goes wrong, what does undo look like? Walk through the real steps: is there a rollback command, and how long does it take? Is there a backup, and when was it taken, and how long does restore take, and what writes would be lost? Are there external effects — emails, charges, webhooks — that cannot be recalled? Map it to the spectrum: trivially reversible, cheaply reversible, expensively reversible, or genuinely irreversible.

**Step 4: Place it on the map.**
Which quadrant? Safe corner, survivable corner, contained corner, or danger corner?

**Step 5: Match the ceremony to the quadrant.**
- Safe corner: proceed with normal judgment.
- Survivable corner: confirm the escape hatch exists (is the rollback mechanism tested? does the kill switch work?) before proceeding.
- Contained corner: pause, read your own work one more time, confirm your scope is exactly right.
- Danger corner: stop. Do not proceed until you have: a verified way back (backup taken and tested), a dry run reviewed, and — if the blast radius is truly wide — a second set of eyes.

**Step 6: Execute and watch.**
Once you proceed, stay present. Don't kick off a destructive operation and immediately switch to another window. Watch the first few seconds. Look for unexpected row counts, unexpected error rates, unexpected output. The time between starting and noticing something is wrong is one of the few levers you have on an operation you cannot pause.

---

## Produce the Artifact

Draw (or type) a 2×2 with your six-plus operations placed inside it, and write the two required sentences at the bottom.

```
BLAST RADIUS × REVERSIBILITY MAP
=================================

                    NARROW RADIUS           WIDE RADIUS
                ┌──────────────────────┬──────────────────────┐
                │                      │                      │
  REVERSIBLE    │  [operation A]       │  [operation C]       │
  (easy to      │  [operation B]       │  [operation D]       │
   undo)        │                      │                      │
                ├──────────────────────┼──────────────────────┤
                │                      │                      │
  IRREVERSIBLE  │  [operation E]       │  [operation F]       │
  (cannot       │                      │  [operation G]       │
   undo)        │                      │                      │
                └──────────────────────┴──────────────────────┘

Example placements (replace with operations from your own work):

  NARROW + REVERSIBLE (safe corner):
    - INSERT a new test record inside an uncommitted transaction
    - Update a feature flag from "off" to "on" (can flip back instantly)
    - Add a new column with a default value via a backward-compatible migration

  WIDE + REVERSIBLE (survivable corner):
    - Deploy a new API version to all servers (rollback available in ~2 min)
    - Run a data backfill script that writes new denormalized columns (original data intact)
    - Push a config change to all hosts with an instant kill switch

  NARROW + IRREVERSIBLE (contained corner):
    - Hard-delete a single user account with no soft-delete or audit log
    - Charge a single customer's card for a manual adjustment
    - Send a one-off transactional email to a single address

  WIDE + IRREVERSIBLE (danger corner):
    - DELETE FROM sessions (no WHERE clause, no backup taken)
    - Send a promotional email to all 40,000 subscribers
    - Run a payment job that charges every subscriber's stored card


THE TWO REQUIRED SENTENCES:

"The operation nearest the wide-and-irreversible corner in my map is [name the operation],
because [it affects X users/records/systems AND cannot be recalled/reversed because Y]."

"Wide-but-reversible is less frightening than narrow-but-irreversible because a reversible
operation — even one touching every user — can be undone in [minutes/hours], erasing the
damage; an irreversible operation, however small its scope, leaves permanent harm to
whatever it touched."
```

Fill in the bracketed placeholders with real operations from your current project or workflow. The goal is to have at least two entries in each quadrant, drawn from work you actually do.

---

## Pitfalls

**Pitfall 1: Treating reversibility as binary.**
The tell: you say "yeah, I can roll that back" without thinking through what rollback actually involves. Rollback sounds reassuring, but "restore from last night's backup" means you lose every write since midnight. "Revert the deploy" means the bug is gone, but any rows it wrote are still there. "Ask the third-party API to cancel" means nothing if they already processed the request. Fix: when you assess reversibility, always ask: what exactly is the undo procedure, how long does it take, and what is lost in the process? If you cannot answer those questions concretely, your reversibility assessment is not complete.

**Pitfall 2: Over-weighting blast radius and under-weighting reversibility.**
The tell: you're more worried about a deploy that touches all users (but can be rolled back in ninety seconds) than about deleting a single customer's billing history (which cannot be recovered). Blast radius is visible and dramatic; irreversibility is quiet and permanent. Fix: consciously weight reversibility at least as heavily as blast radius when placing an operation on the map. A wide-but-reversible operation is often safer than a narrow-but-irreversible one.

**Pitfall 3: Counting "someone could eventually undo it" as reversible.**
The tell: you say "we could reconstruct the data from logs" or "engineering could figure something out if it went wrong." This conflates theoretical possibility with practical reversibility. Fix: reversibility means there is a defined, tested, ready-to-execute procedure available *before* the operation runs. If recovery depends on heroics, manual reconstruction, or figuring something out under pressure, the operation is not reversible for the purposes of this map. It might be recoverable at enormous cost. That goes in the expensive or irreversible categories.

**Pitfall 4: Ignoring that an operation can be reversible for code but not for data.**
The tell: you roll back a deploy and declare success, but the deploy had already written incompatible rows to the database that the old code cannot read. Or you revert a feature flag, but the feature had already mutated user preference records that the old behavior now misinterprets. Fix: ask separately: "Is the code change reversible?" and "Is the data change reversible?" Both must be yes for the operation to be truly reversible. A code rollback that leaves incompatible data in place is not a clean undo — it may be a different kind of incident.

**Pitfall 5: Bringing equal caution everywhere.**
The tell: you treat `git status` with the same solemn weight as `DROP TABLE`, pausing and double-checking everything uniformly. The result is one of two failure modes: either you slow down to the point of uselessness, or (more commonly) the ceremony becomes theater — present everywhere, meaningful nowhere — and you stop noticing when it matters. Fix: the map exists to concentrate caution. The safe corner should flow quickly and without friction. Save your deliberate attention for the contained corner, the survivable corner's escape-hatch check, and especially the danger corner. Calibration — bringing the right amount of care to the right operation — is the skill.

**Pitfall 6: Assuming today's reversible operation is always reversible.**
The tell: "We can roll this back" said without checking whether the rollback path still works, whether the backup was actually taken, or whether the downstream systems have moved on since the last time you exercised this escape hatch. Fix: reversibility is a property of a specific moment, not a permanent feature of an operation. Before proceeding on any survivable-corner or contained-corner operation, confirm the escape hatch is ready now — not just in principle.

---

## Terms Used

- **Blast radius** — The scope of potential harm if an operation goes wrong, measured by how many rows, users, services, or downstream systems would be affected. Narrow blast radius means few things are touched; wide blast radius means many or all things are touched.

- **Reversibility** — How hard it is to undo an operation and restore the prior state. A spectrum from trivially reversible (flip back instantly, zero data loss) through cheaply reversible, expensively reversible (significant time or data loss), to genuinely irreversible (external effects that cannot be recalled).

- **Quadrant (blast-radius × reversibility)** — One of the four cells of the 2×2 map defined by crossing the blast radius axis (narrow vs. wide) with the reversibility axis (reversible vs. irreversible).

- **Wide-and-irreversible corner** — The quadrant of the 2×2 map where blast radius is wide and the operation cannot be undone; the most dangerous class of operation. Also called the danger corner.

- **Read operation** — An operation that observes state without changing it. Inherently safe from a blast-radius perspective because it cannot directly cause harm, though it may expose sensitive data.

- **Write operation** — An operation that changes state: inserts, updates, deletes, deploys, sends, charges, or any other action that modifies the world. Write operations have blast radius and reversibility to consider.

- **Irreversible action** — An action whose effects cannot be undone within any practical time or cost constraint. Emails sent, charges processed, webhooks delivered, and hard-deleted records with no backup are common examples.

- **One-way door** — A decision or action from which there is no return to the prior state. Borrowed from decision-making frameworks; in engineering, maps directly to the irreversible end of the reversibility spectrum.

- **Calibration (of caution)** — The practice of deliberately matching the amount of ceremony, verification, and double-checking to the actual risk profile of an operation, rather than applying uniform caution everywhere or nowhere.

- **Feature flag** — A configuration-based toggle that enables or disables a feature in running code. Relevant here because a feature flag converts what might be a wide deploy into something narrower and more reversible: you can toggle a flag off without a new deploy.

- **Hard delete** — Permanently removing a record from the database with no soft-delete marker, no audit log, and no backup pathway. Irreversible by default.

- **Soft delete** — Marking a record as deleted (typically with a `deleted_at` timestamp) rather than removing it, leaving it recoverable. A pattern that moves a narrow-irreversible operation toward narrow-reversible.

- **Production** — The live environment serving real users. Operations in production have real blast radius against real people. Distinguished from staging, development, or test environments where blast radius is typically zero.

- **Rollback** — The act of reverting a system to a prior state. Can mean rolling back code (reverting to a previous deploy), rolling back data (restoring from a backup or snapshot), or rolling back configuration. Whether rollback is fast, tested, and complete determines where an operation truly sits on the reversibility spectrum.

- **Backup** — A copy of data or state taken at a point in time, used to restore the system if the current state is corrupted or destroyed. A backup converts some irreversible data operations into expensively reversible ones — at the cost of accepting some data loss up to the backup's age.

- **Unscoped statement (missing WHERE)** — A write operation (DELETE, UPDATE, etc.) that lacks a WHERE clause and therefore applies to every row in the table. The canonical example of maximum blast radius from a single command.

---

## Going Deeper

**Read:**
Think through the operations you perform in a typical week at your current project. List them. For each one, estimate blast radius (one record through all downstream systems) and reversibility (trivial through genuinely irreversible). Notice how few operations actually deserve the danger corner.

**Practice:**
Pull up the last incident report, post-mortem, or bug you know about at your company or in a public outage report. Map the causative operation onto the 2×2. Which quadrant was it actually in? Was it the quadrant that people treated it as? If there was a surprise — it felt like safe corner but turned out to be danger corner — what was the misassessment? Reversibility misjudged? Blast radius underestimated?

**Bridge to Rung 3:**
The reversibility axis, which you've been plotting as a spectrum, collapses in practice into one sharp question you ask before any consequential decision: is this a one-way door or a two-way door? Two-way doors should be decided fast and cheaply — the ability to reverse means you don't need to get it perfect the first time. One-way doors demand ceremony in proportion to their permanence and scope.

Rung 3 adds one important wrinkle that this lesson has not covered: the masquerade problem. Some operations look like two-way doors but are actually one-way doors — they appear reversible, and the reversal path exists on paper, but when you try to walk back through it you discover the door was one-way all along. Learning to spot the masquerade is how the reversibility axis becomes truly useful.
