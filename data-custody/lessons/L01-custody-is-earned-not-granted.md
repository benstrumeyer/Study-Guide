# Custody Is Earned, Not Granted

> Access is a row in an IAM policy. Trust is an inference someone drew from a track record. They are not the same thing, and confusing them is how careful engineers do careless things.

**Tier:** Beginner
**Lesson handle:** L01-custody-is-earned-not-granted

## TL;DR

Someone gave you a credential to a production database. What they actually gave you was a bet: a bet that your judgment, when nobody is watching, will match the judgment you showed when they were. Custody is the discipline of making that bet correct every single time, including — especially — the times it would be easy not to. This lesson draws the line between "I have access" and "I hold custody," names the duty of care that applies when nobody is looking, and reframes access itself: not a reward for seniority, but a liability you accept on someone else's behalf.

## Intuition

Think about the difference between being handed a house key and being trusted with a house key.

A landlord gives every tenant a key. That's access — a mechanical fact, a row in a system. But when a neighbor gives you their key while they're on vacation and says "just to water the plants," something else has happened. Nobody re-keyed the lock to make that possible. They looked at how you've behaved — do you show up when you say you will, do you mention it when something's off, do you resist the urge to snoop — and they extrapolated. The key is identical. What it represents is not.

Production credentials work the same way. The `GRANT` statement or IAM policy that gives you `SELECT` on the `patients` table is mechanically indistinguishable from any other grant in the system. But somebody — a manager, a security team, an app owner — decided you were the kind of engineer who wouldn't misuse it, and that decision is renewable or revocable based on what you actually do. The credential is the key. Custody is whether you deserve to keep being handed one.

This matters because engineers routinely conflate the two. "I have prod access" gets treated as a settled, permanent fact, like a certification. It isn't. It's closer to a reference that gets checked continuously, by an audience that is mostly *not* watching in real time and is relying entirely on the fact that you know they aren't.

## What's actually happening

Two different things are commonly bundled under the word "access," and this guide is only interested in the second one:

1. **Access** is a technical grant. A row in an IAM policy, a database role, a VPN group membership. It is binary, mechanical, and revocable in seconds. It answers the question "can this credential execute this operation."
2. **Custody** is a standing, revisable judgment other people make about you, based on your behavior, that determines whether continuing to hold that access is safe. It answers the question "should this person still hold this credential."

The gap between the two is where almost everything in this guide lives. A person can have access and *not* have custody — a departing employee whose account hasn't been deprovisioned yet has access; nobody would say they still hold custody of the data. Conversely, custody without the matching access is just... trustworthiness with nothing to point at yet, which is the normal state of a new hire's first week.

The reason this distinction needs its own lesson, rather than being assumed, is that access is loud and custody is silent. The access grant shows up in a ticket, an onboarding doc, a Slack message from IT. Custody shows up nowhere — there's no dashboard for "is Ben still the kind of engineer who shouldn't have this." It is inferred, continuously, from an absence of bad signals, and it can be spent down by a single visible lapse far faster than it was built up. You don't get a notification when your custody balance drops. You find out when the access gets revoked, or worse, when it doesn't get revoked and something goes wrong anyway.

The telehealth case makes this concrete. A row in a `patient_encounters` table is not an abstract "record" — it is the fact that a named, real person saw a named, real clinician on a specific date, possibly for a condition they have told no one else about. The `SELECT` you're capable of running is not a performance concern; it's a decision about whether that fact stays confined to the people who need to know it. In wealth management the same shape recurs with different content: a row is somebody's net worth, their beneficiaries, their divorce settlement, the college fund for a child whose name is right there in the `dependents` column. In both domains the schema is boring — some `varchar`s, a `date`, a foreign key — and the thing behind the schema is a person's life, exposed to whoever holds the key at that moment. That person did not consent to *you* specifically; they consented to "the organization," and the organization is, at the exact instant you run a query, you.

## The principle, stated precisely

**Custody is a continuously re-earned standing to hold a credential you did not create the need for, exercised at the narrowest scope and for the shortest time the task requires — not a permanent attribute conferred once at grant time.**

What this rules out, concretely:

- Treating "I was granted prod access eighteen months ago" as evidence you should still have it today, absent any recent review.
- Browsing data you have access to but no task requires you to look at — "since I'm in here anyway" is not a task.
- `SELECT * FROM patients` when the ticket needed three columns from one row.
- Screenshotting query results into Slack, even to a trusted teammate, even to explain a bug — a screenshot is an uncontrolled copy with none of the source system's access logging, retention policy, or audit trail.
- Copying a database dump, an export, or even a handful of rows onto a personal laptop "to work on the plane" — the laptop has none of the controls the production system has, and now the data has left the boundary the organization can actually defend.
- Reasoning "nobody will know" as a factor in a decision. If "nobody will know" changes what you'd do, you've already identified the action as wrong; the visibility was never the variable that should have decided it.

The duty of care implied here isn't a checklist item, it's closer to how a fiduciary is supposed to behave: acting in the interest of the person whose data it is, especially in the moments where they have no way to check whether you did.

## The workflow (copy this)

Before touching any credential that gives you access to sensitive data, run this sequence — it takes under a minute and it is the entire discipline in miniature:

```text
1. Name the task.        "What am I actually trying to accomplish right now?"
2. Name the minimum.     "What is the smallest access that accomplishes it?"
3. Name the window.      "How long do I actually need this for — this query, this hour, this ticket?"
4. Do only that.         Run the narrow thing. Do not browse further because you're already in.
5. Leave no residue.     No screenshot, no export, no local copy survives past the task.
```

If step 2 or step 3 makes you uncomfortable — if the honest answer is "broader than the task" or "indefinitely" — that discomfort is the signal working correctly. It means the access you're about to use is wider than the custody you can currently justify holding.

## How you prove you held it

A principle nobody can check is decoration. Here is the checkable version of "I only looked at what the task needed":

- **The query log matches the ticket.** For any system with query/audit logging (Postgres `log_statement`, SQL Server Extended Events, Mongo's `auditLog`), the queries you ran during a task should be explainable line-by-line by someone reading the ticket, with no query that reaches beyond its stated columns or row scope. A reviewer — or you, six months later — should be able to hold the ticket in one hand and the audit log in the other and see them agree.
- **The "who read this record" question has an answer.** If someone asks "who looked at this patient's chart last month," the honest test of your custody discipline is whether that question is answerable at all, and whether your name appears in it only for reasons a ticket would justify.
- **No unlogged copies exist.** A clean sweep of your own laptop, Downloads folder, and Slack DMs for exports, dumps, or screenshots of sensitive data should turn up nothing. If it turns up something, that's a finding to raise, not to quietly delete — see [L09](./L09-when-it-goes-wrong.md) on what to do once you've noticed you've exceeded custody.

## Produce the artifact

Write a **one-page custody statement** for a system you already have access to today — something you actually touch, not a hypothetical.

Cover, in your own words, in roughly one paragraph each:

1. **What you have access to and why.** Name the system, the scope of the grant (table, schema, whole instance), and the task it was originally granted for.
2. **What you actually use it for, in practice.** Be honest about drift — most people's real usage is narrower or, worse, occasionally broader than the original justification.
3. **What the narrowest version of this access would look like.** If you were re-granted only exactly what your last 90 days of real usage required, what would that grant say?
4. **What "gone wrong" would look like and how you'd know.** If you exceeded this custody tomorrow, what's the first signal — to you or to someone else — that it happened?

Then take it to the person who granted you the access — your manager, the platform team, whoever owns the system — and **ask them to correct it.** Not to approve it: to correct it. The point of the exercise is that their picture of what you need and your picture of what you actually use are probably not identical, and the gap between the two is exactly the surface this whole guide is about narrowing.

## Pitfalls

- **Mistaking seniority for standing custody.** "I've been doing this for ten years" is not an argument for broader access; it's an argument for narrower access exercised more precisely, because you've had more time to learn exactly what a task requires.
- **Treating a one-time security training as the custody grant.** Compliance training establishes that you were told the rules. It does not establish that you've behaved consistently with them since. The two get conflated constantly because both produce a checkbox.
- **Believing "I would never" is a control.** It's a character claim, not a system control, and it's exactly the claim every engineer who has ever caused an incident would have made the day before.
- **Assuming private/incognito behavior only matters for illegal acts.** Poking around a patient record you're curious about, with zero intent to misuse it, is still a custody violation — the harm model is exposure, not malice.

## Common misconception

> "I have access to it, so it's fine for me to look."

Access answers *can*. Custody answers *should*, and the answer to *should* is almost always narrower than the answer to *can* — that gap is deliberate, not a bug in the permission system. The IAM policy is a blunt instrument that grants at the level of tables and roles because scoping it to "only the rows relevant to your current ticket" isn't mechanically enforceable in most systems. Custody is you supplying, by discipline, the precision the access-control system can't.

> "Nobody's going to check a single query."

Maybe not this one. But the standard you hold yourself to on the query nobody will check is the actual measure of your custody — the query someone *will* check was never the hard case.

## Check yourself

<details>
<summary>1. Your manager says "you've had prod read access for two years, you're fine." Is that a custody statement or an access statement — and why does the difference matter?</summary>

It's an access statement — it describes a grant that has persisted, not a judgment about whether your recent behavior still justifies it. Custody would sound like "your query logs over the last quarter show you only ever touched what your tickets needed." The difference matters because access can go stale (broader than current need, unreviewed) while everyone assumes it's still backed by earned trust.
</details>

<details>
<summary>2. A teammate asks you to paste a query result — three rows from the patients table — into Slack so they can see the shape of the bug. What's wrong with doing this, and what should you do instead?</summary>

A Slack paste is an uncontrolled copy: no access logging, no retention policy, no audit trail, and it now lives on every device where that channel is synced, indefinitely, outside the system that was built to protect it. Instead, mask or redact the identifying fields before sharing, share row *shape* (column names, types, a masked sample) rather than real values, or grant the teammate temporary access to look themselves under their own logged session.
</details>

<details>
<summary>3. Why is "I would never misuse this" not a satisfying answer when someone asks why you should keep a broad grant?</summary>

It's an unfalsifiable character claim, not a checkable control — every person who ever has misused access, including through simple carelessness rather than malice, would have said the same thing beforehand. Custody has to be demonstrated through checkable practice (query logs matching tickets, narrow grants, no residue), not asserted through self-assessment.
</details>

<details>
<summary>4. You're pulled into an incident at 11pm and need to look at a customer's account to debug it, using access broader than your normal role. You fix it and go to bed. What's missing from this picture?</summary>

Two things: the access should have been time-bounded and scoped to the incident (checked out, not standing), and there should be a record — even a brief one — of what was looked at and why, so the custody trail exists independent of your memory of the night. "I fixed it and moved on" without a trace is indistinguishable, from the outside, from an unexplained access event.
</details>

<details>
<summary>5. What's the difference between "the narrowest access for the task" and "the narrowest access you were granted"?</summary>

The grant is usually wider than any single task needs — a role might allow reading a whole table when one ticket only needs one row and three columns. "Narrowest for the task" means voluntarily constraining yourself to less than what the grant technically permits, every time, rather than treating the outer edge of the grant as the default behavior.
</details>

<details>
<summary>6. Someone says "we did a security review last year and I passed, so my custody is established." What's the gap in this reasoning?</summary>

A review is a point-in-time check; custody is a continuously re-earned standing based on ongoing behavior, not a certificate that persists until the next scheduled review. A year of unreviewed activity in between is exactly the window where drift — broader queries, more copies, more casual habits — tends to accumulate unnoticed.
</details>

## Terms used

See [../dictionary.md](../dictionary.md) for definitions of: custody, access grant, blast radius, audit log, credential, scope.

## Going deeper

- [../data-privacy-pii-lifecycle/_index.md](../../data-privacy-pii-lifecycle/_index.md) — what counts as PII and how it moves through its lifecycle (this guide assumes that vocabulary rather than teaching it)
- [../privacy-compliance-law/_index.md](../../privacy-compliance-law/_index.md) — the legal regimes (HIPAA, GDPR, state law) that sit behind the practices this guide teaches
- [./L02-never-destroy-the-source.md](./L02-never-destroy-the-source.md) — the first concrete principle: copy-then-verify, never move
- [./L05-completing-the-list.md](./L05-completing-the-list.md) — the full checklist of custody commitments this lesson sets up
