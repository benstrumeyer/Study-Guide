# RPO and RTO — How Much Can You Lose, How Fast Must You Be Back

> Two numbers turn the unanswerable "are our backups good?" into a decision the operations owner can actually make and hold you to.

**Tier:** Beginner · **Lesson handle:** A one-page RPO/RTO decision sheet for at least two Interpret systems, with the business harm that justifies each number written in plain English.

---

## Intuition

Imagine the GEG panel database — thousands of verified, consented participants, biometric video flags, payment history, survey responses — vanishes at 2:00 PM on a Tuesday. Your first call is not to a server. It is to the operations leader who owns that data. She is going to ask you two questions, and she is going to ask them in exactly this order.

The first question is: **how much did we lose?** Not in bytes — in time. Were participant records from this morning wiped? From last week? From the last sixty seconds? The answer to that question is determined entirely by when you last captured a good copy. That gap — from your last good capture to the moment everything went wrong — is your **RPO: Recovery Point Objective**. It is the maximum data loss you had decided, in advance, you could tolerate. If you captured every hour, you might lose up to an hour of data. If you captured continuously, you might lose seconds.

The second question is: **when will we be back?** Research sessions are scheduled. Incentive payments are queued. Survey links are live. Every hour the panel is dark costs real money and real trust with real people. The answer to this question is determined by your restore tooling, your runbook, and — critically — whether you have actually practiced. That elapsed time from incident to full recovery is your **RTO: Recovery Time Objective**. It is the maximum downtime you had decided, in advance, the business could survive.

Here is the thing that makes both numbers important: they are not technical targets. They are business decisions about who gets harmed, and how much, if something goes wrong. That puts them squarely in the operations owner's domain, not the engineer's. The engineer implements whatever the business decides. If no one has decided, the engineer has silently made the decision for them — usually badly.

---

## What's actually happening

RPO and RTO sit at opposite ends of an incident timeline. Let's trace one.

At 13:00, an automated job captures a full snapshot of the panel database and ships it offsite. At 14:00, a bad deploy — or a rogue webhook, or a misconfigured ETL job that Lovable generated last quarter — corrupts a key table. Nobody notices immediately. At 14:45, the research team sees wrong data in their dashboards and escalates. At 15:00, the on-call engineer confirms the corruption and starts a restore. At 16:00, the system is clean and serving again.

Two gaps just appeared on that timeline.

The first gap runs from 13:00 to 14:00. That is one hour of transactions that existed in the database but were never captured in the snapshot taken at 13:00. When you restore from that snapshot, those sixty minutes of updates — new survey completions, profile changes, payment confirmations — are gone. That one-hour gap is the RPO cost. It is the price of capturing only once per hour. If the business can accept losing up to one hour of panel activity, a one-hour RPO is fine. If losing any confirmed payment record is legally or contractually unacceptable, a one-hour RPO is a liability.

The second gap runs from 14:00 to 16:00. That is two hours during which the system was either corrupt or mid-restore and could not serve research teams. That two-hour elapsed time is the RTO cost. If the business can tolerate two hours of downtime, fine. If live research sessions were running and participants were getting error pages, two hours is catastrophic.

```mermaid
sequenceDiagram
    participant DB as Panel Database
    participant OPS as Operations
    participant ENG as Engineer

    Note over DB: 13:00 — Last good backup captured & shipped offsite

    DB->>DB: 13:00–14:00 — Normal writes (survey completions, payments, profile updates)

    Note over DB: 14:00 — Incident strikes (bad deploy corrupts table)

    DB->>DB: 14:00–14:45 — Corruption undetected; bad data accumulates

    DB->>OPS: 14:45 — Research team detects wrong data, escalates

    OPS->>ENG: 15:00 — Confirmed: restore begins from 13:00 snapshot

    Note over DB,ENG: ← RPO window: 13:00 → 14:00 = 1 hr of data lost →

    ENG->>DB: 16:00 — Restore complete; system serving again

    Note over DB,ENG: ← RTO window: 14:00 → 16:00 = 2 hrs of downtime →
```

*The RPO gap is set by how often you capture — backup frequency is the only lever. The RTO gap is set by how fast you can restore — tooling, runbook clarity, and rehearsal are the levers.*

RPO and RTO are independent of each other. You could have a very tight RPO (capturing continuously via write-ahead log streaming) and a very slow RTO (no tested runbook, restore takes eight hours of manual work). Or you could have a fast RTO (a standby replica that promotes in minutes) and a loose RPO (daily snapshots only, because the replica can fail too and the snapshot is your real fallback). They pull on different parts of the system.

**RPO drives capture frequency.** If your RPO is one hour, you must capture at least every hour. If your RPO is fifteen minutes, every fifteen minutes. If your RPO is "zero data loss acceptable," you are pushed toward continuous replication or write-ahead log (WAL) streaming — techniques covered in later lessons. The math is merciless: your actual data loss in an incident cannot be less than the interval between your last capture and the incident. The backup schedule sets a hard floor on how good your RPO can be.

**RTO drives restore tooling and rehearsal.** A four-hour RTO means you have four hours from the moment of incident to fully recovered. That sounds like a lot until you account for detection time, escalation, decision-making, standing up a restore environment, running the restore, validating data integrity, and cutting traffic back over. Each of those steps takes time you haven't measured because you haven't practiced. A restore drill turns a vague four-hour budget into a known, measured sequence with actual timings. Without the drill, your RTO is a guess.

**Tighter numbers cost more.** A 15-minute RPO instead of a 1-hour RPO means more frequent captures, more storage, more bandwidth, more compute, more complexity. A 30-minute RTO instead of a 4-hour RTO might require hot standby infrastructure that sits idle most of the time — expensive. Before you set tight numbers, you need a real business reason. "It feels safer" is not a reason. "Losing more than 30 minutes of payment confirmations creates legal exposure under our incentive agreement with participants" is a reason.

---

## The workflow (copy this)

Use this sequence any time you are asked to evaluate or define backup posture for a system.

**Step 1 — Name the system and its owner.**
Write down: what is the system, who owns the data in it, and who is harmed if it goes down or loses data. For Interpret, this means naming which part of the GEG estate you are talking about: the core panel CRM, the incentives/payments satellite, the survey tool, the video rescreening layer. Each is different.

**Step 2 — Ask the loss question.**
"If this system lost data, at what point does the loss become a real business problem — not just annoying, but actually harmful?" Translate the answer into a time window. "We could reconstruct yesterday's survey completions from emails" implies a loose RPO. "A missed payment confirmation cannot be reconstructed and creates legal liability" implies a tight one.

**Step 3 — Ask the downtime question.**
"If this system went dark right now, when would someone notice, and when does that become a serious problem?" Again, translate to time. If research teams run sessions Tuesday and Thursday afternoons, a Monday-night outage that recovers by 9 AM Tuesday is survivable. The same outage starting Tuesday at 2 PM is not.

**Step 4 — Write the numbers down.**
RPO: [X hours/minutes]. RTO: [Y hours/minutes]. These are targets, not guarantees. But writing them forces the decision.

**Step 5 — Check whether your current backup frequency can even reach the RPO.**
If your snapshots run nightly and your RPO is two hours, you have a gap. No amount of good intentions closes that gap except changing the capture schedule (or moving to continuous WAL streaming).

**Step 6 — Check whether you have ever actually restored fast enough to meet the RTO.**
If you have never timed a restore, your RTO is fictional. Schedule a drill. (Lesson 7 covers this in detail.)

---

## Produce the artifact

Write a one-page RPO/RTO decision sheet. It does not need to be a spreadsheet. It can be a simple table or even bullet points. For each of at least two Interpret-adjacent systems (e.g., the core GEG panel database and the incentives/payments integration), capture:

- **System name and data owner**
- **What data lives here** (one sentence — participant profiles, payment records, survey responses, etc.)
- **Who is harmed by data loss, and how** (a sentence grounded in the real cost — legal, relational, operational)
- **RPO target** (the number, and the business reason behind it)
- **RTO target** (the number, and the business reason behind it)
- **Current capture frequency** (do you even know? if not, write "unknown — needs investigation")
- **Last verified restore** (date, or "never tested")

The final two rows are the honest ones. They surface whether the targets are actually met or just aspirational. Hand this to the operations leader and she can immediately see where the gaps are without needing to understand Postgres or WAL archiving.

---

## Pitfalls

**Treating RPO and RTO as technical defaults, not business decisions.**
Engineers often set backup schedules based on what the tool defaults to or what feels reasonable. Daily backups are common because "daily" sounds responsible. But if the business operates continuously — GEG participants complete surveys and receive payment confirmations around the clock — a daily backup might mean up to 23 hours and 59 minutes of potential data loss. That is a business decision that has been made silently by accepting a default. Surface it.

**Confusing RPO with backup frequency.**
RPO is the maximum acceptable loss. Backup frequency is the mechanism that achieves it. If you want a 1-hour RPO, you need captures at least every hour — but you also need those captures to actually succeed, to be valid, and to be restorable. A failed backup job that nobody noticed means your real RPO just became "time since the last backup that actually worked," which might be much longer than you think.

**Setting the same RPO/RTO for every system.**
Not all systems are equal. The incentives payment integration — which touches real money going to real people, potentially including minors under COPPA — almost certainly warrants a tighter RPO than a staging environment used to preview survey templates. Tiering systems by harm is the subject of Lesson 3, but the principle starts here: resist the temptation to pick one number for everything.

**Ignoring detection time in RTO calculations.**
RTO starts at the moment of incident, not the moment of detection. If your system fails at 2 PM and nobody notices until 4 PM, you have already burned two hours of your RTO before a single restore command has been typed. Silent failures — integrations that return empty results instead of errors, ETL jobs that complete successfully but write nothing — can make detection time the dominant component of elapsed RTO. Good monitoring is not optional if your RTO is tight.

**Setting aspirational numbers without testing them.**
An RTO of "two hours" that has never been validated by a timed restore is not an RTO — it is a hope. Hope is not an operations plan. The only way an RTO becomes real is through a restore drill with a stopwatch.

---

## Terms used

**RPO (Recovery Point Objective):** The maximum amount of data loss, measured in time, that the business has decided it can tolerate. A 1-hour RPO means the business accepts losing up to one hour of data in a worst-case scenario.

**RTO (Recovery Time Objective):** The maximum amount of downtime, measured in time, that the business has decided it can tolerate before a system must be fully operational again.

**Incident timeline:** A reconstruction of events during an outage, from last good state through detection, response, and recovery. Used to make RPO and RTO concrete and measurable after the fact — and to plan for them before.

**Capture frequency:** How often a backup or snapshot is taken. Sets the hard floor on achievable RPO — you cannot recover data that was never captured.

**Restore:** The act of actually applying a backup to bring a system back to a known good state. Distinct from "having a backup," which merely means a copy exists.

**Detection time:** The elapsed time between when an incident begins and when it is discovered. Counts against RTO even though no restore work is happening.

**WAL (Write-Ahead Log):** A continuous record of every change made to a database, used for crash recovery and replication. Streaming WAL to an offsite location enables very tight RPOs. Covered in depth in Lesson 4.

**PITR (Point-in-Time Recovery):** The ability to restore a database to any specific moment in the past, not just the moment of the last snapshot. Requires a base backup plus a continuous WAL archive. Covered in Lesson 5.

---

## Going deeper

Once you have defined RPO and RTO for a system, three questions naturally follow.

First: are those numbers consistent with what your current backups can actually deliver? If your snapshot runs nightly at 2 AM and your RPO is four hours, you already know the answer is no for most of the day. Lesson 4 (Backup Tiers) explains what mechanisms exist — full snapshots, incrementals, WAL streaming — and what each one costs in storage and complexity.

Second: are those numbers the right numbers, or did you just pick them because they sounded reasonable? Lesson 3 (Choosing RPO/RTO Per System) walks through how to tier systems by actual business harm — not every database in the GEG estate deserves the same recovery posture, and treating them uniformly wastes money or leaves gaps in the wrong places.

Third: do you actually know what a restore looks like, and how long it takes? The RPO/RTO decision sheet you produced in this lesson will have an honest row for "last verified restore." If that row says "never" or has a date more than six months old, the numbers you wrote down are aspirational. Lesson 7 (The Restore Drill) is where aspirational becomes real.

The operations leader owns the RPO/RTO decision, not the engineer. The engineer's job is to make the decision legible — to show the gap between what the business says it can tolerate and what the current backup posture can actually deliver — and then to close that gap. The one-pager you just wrote is the first step in making that conversation happen before an incident, not during one.
