# Backups, Snapshots, and Replication Are Not the Same Thing

> Three words people use interchangeably that defend against three completely different disasters — and confusing them is how teams discover they had no real backup at all.

**Tier:** Beginner · **Lesson handle:** A one-page "mechanism map" that lists every data store in Interpret's integration estate, names the disaster each one currently defends against, and flags any store that has no independent backup.

---

## Intuition

Picture a library that holds the only copies of irreplaceable research manuscripts — ten years of Good Entertainment Group panel responses, participant PII, biometric video consent records. The library's management team tells you they're protected. When you press them, they describe three things: a glass case that shows you what the shelf looked like yesterday (snapshot), a second library across the street that mirrors every change in real time (replication), and a fireproof vault in a different city that receives a sealed package of photocopies every night (backup). Now a researcher makes a mistake and shreds two hundred files. Which of the three saves you?

The glass case shows you what you had yesterday — but the shredded originals are gone, and the case only held a reflection, not a copy you can restore from. The second library across the street shredded the same files a half-second later, because it mirrors every action faithfully. Only the fireproof vault in a different city has the actual copies, and only because they left on last night's truck before the shredding happened.

This is the entire lesson. Every other detail is just the engineering of how to build a reliable vault, how often to send the truck, and how to prove you can actually read what's inside.

---

## What's actually happening

### The snapshot: a bookmark, not a book

A snapshot is a point-in-time marker that a storage system takes of itself — typically by recording which blocks changed since the last marker, so it's fast and cheap. Supabase, for example, can snapshot a Postgres volume in seconds. The critical word is *of itself*. A snapshot lives in the same storage volume, the same Supabase project, the same cloud account, and often the same geographic region as the data it's protecting. If that volume is corrupted, that project is deleted, that account is compromised, or a ransomware process encrypts the underlying storage, the snapshot disappears alongside the original. Snapshots are excellent for one scenario: *you made a mistake on a system that is otherwise healthy*, and you need to roll back within hours or a day or two. They are not backups. They just look like backups until the day they fail you in exactly the way a backup would have saved you.

For Interpret's integration estate — where AI-generated glue code runs sync jobs against participant records in Supabase — a snapshot might save you if a developer accidentally drops a column during a migration on an otherwise stable database. It will not save you if the AI-generated sync job already ran last night and mass-deleted participant rows before anyone noticed, because the snapshot taken before the job ran is already older than your retention window, or the snapshot itself was taken *after* the job ran and captured the damage.

### The replica: a live shadow that copies your mistakes instantly

Replication means one system continuously ships changes to one or more copies — sometimes in a different availability zone, sometimes a different region, sometimes a read replica you can fail over to if the primary goes down. This is a real availability tool. If a hard drive dies, a VM crashes, a data center loses power, replication means you can promote a replica and be back in minutes. The data loss is measured in seconds. That's genuinely valuable.

But replication's fatal property is that it is *logical-error-transparent*. The replica does not evaluate whether a `DELETE WHERE` statement was intentional. It executes it faithfully on every replica, usually within milliseconds. A buggy migration that sets every participant's `consent_status` to `NULL` propagates to every replica before the engineer who ran it has finished reading the error message. Replication protects against infrastructure failure. It offers zero protection against human error, agent error, application bugs, or malicious action. "We have replication" is the most dangerous false comfort in data protection, because it sounds like a backup answer while defending against an entirely different class of disaster.

In Interpret's world, the scariest failures are not servers going down — they are integrations misbehaving silently. A webhook fires incorrectly and an incentive sync job marks 3,000 participant accounts as inactive. A Lovable-generated script runs a bulk update against the wrong environment. A vendor API credential is breached and an external actor calls your sync endpoint. In every single one of these scenarios, replication makes the damage instantaneous and complete across every copy you have. The replica is not a safety net; it is a very fast amplifier.

### The backup: the independent copy in the separate trust boundary

A backup is a copy of your data that lives outside the blast radius of the original system. "Outside the blast radius" has a precise meaning: if the original system is deleted, encrypted, corrupted, or the account that owns it is compromised, the backup is still reachable and still intact. This requires genuine independence — a different account, a different cloud project, ideally a different region, and for the highest-stakes data, a different organization's infrastructure entirely.

Backups are slower to take, slower to restore, and cost more to store than snapshots. These are the right tradeoffs. The slowness is the price of independence. A nightly full backup of your Supabase Postgres database, exported to an S3 bucket in a separately credentialed AWS account, is the only mechanism that survives a scenario where your Supabase project is accidentally deleted, your Supabase organization account is locked by a billing failure, or a credential breach gives an attacker write access to your Supabase environment. The export sitting in the separate S3 bucket is untouched because the attacker's credentials do not reach it.

For Interpret's panel data — real people, verified identities, biometric video consent records, COPPA-covered minors — the argument for independent backups is not just operational. It is a compliance and duty-of-care argument. You have obligations to those participants that survive infrastructure accidents.

---

## The workflow (copy this)

**Step 1: Name the disaster, not the mechanism.**
For each data store, write down the disaster you are most afraid of. "Database server crashes" is infrastructure failure. "A sync job deletes all rows for inactive participants" is logical corruption. "Our Supabase org account is suspended" is account-level loss. "A vendor credential is compromised and used to wipe records" is adversarial logical corruption. Do not choose a mechanism until you have named the disaster.

**Step 2: Map each disaster to the mechanism that actually defends it.**

| Disaster | Snapshot | Replication | Independent Backup |
|---|---|---|---|
| VM/server hardware failure | Partial | Yes | Yes (slow) |
| Accidental table drop (caught within hours) | Yes | No | Yes |
| AI-generated sync job mass-deletes rows | Only if snapshot predates the job | No | Yes |
| Supabase project deleted | No | No | Yes |
| Account/credential breach | No | No | Yes (if separate account) |
| Ransomware encrypts database volume | No | No | Yes (if immutable) |

**Step 3: Audit what you actually have.**
For every data store in the integration estate — the Supabase database, any third-party SaaS that holds participant data, incentive platform records, video storage — identify which of the three mechanisms is actually configured and where the output lives. If the only protection is a snapshot that lives in the same Supabase project, write "snapshot only, no independent backup" and treat it as unprotected from a disaster-recovery standpoint.

**Step 4: Flag gaps.**
Any store that holds participant PII, consent records, incentive payment history, or research panel data and lacks an independent backup is a gap. Prioritize by the cost of permanent loss, not by likelihood of failure.

---

## The quadrant: seeing it spatially

```mermaid
quadrantChart
    title Independence vs. Logical-Error Protection
    x-axis "Same tenant / same account" --> "Fully separate trust boundary"
    y-axis "No protection against logical errors" --> "Full protection against logical errors"
    quadrant-1 "Safe harbor"
    quadrant-2 "Logical guard, same blast radius"
    quadrant-3 "No safety net"
    quadrant-4 "Infrastructure only"
    Replication: [0.1, 0.05]
    Same-project Snapshot: [0.25, 0.35]
    Cross-account Snapshot: [0.55, 0.35]
    Independent Backup: [0.85, 0.85]
    Immutable Offsite Backup: [0.95, 0.95]
```

*Only an independent backup — especially an immutable, offsite one — reaches the upper-right quadrant where it survives both infrastructure loss and logical errors like a mass-delete or credential compromise. Replication sits in the lower-left: fast, live, and blind to the mistakes that matter most in an integration-heavy environment.*

---

## Produce the artifact

Draw a one-page mechanism map for Interpret's integration estate. You do not need to know their exact systems — use the shape described in the interview context and substitute specifics you would verify on day one.

The map has four columns:

1. **Data store** — e.g., "Supabase Postgres (panel participant records)", "Incentive/payments platform", "Video consent storage", "CRM hub"
2. **What protection exists today** — snapshot / replication / independent backup / unknown
3. **Disaster it actually defends against** — be specific: "hardware failure only", "accidental drop if caught within 24h", "full loss including account compromise"
4. **Gap** — yes/no, and one sentence on what's missing

End the map with a single sentence: the one disaster that, if it happened tonight, would not be recoverable with what you've described. That sentence is what you bring to the interview when asked "what would you do first?"

---

## Pitfalls

**"We have daily Supabase backups" — but they're point-in-time snapshots in the same project.**
Supabase's built-in Point-in-Time Recovery feature is powerful, but it runs within your Supabase project. If the project is deleted — accidentally or by a billing issue or by an attacker with org-level access — the PITR history goes with it. This is not an independent backup. It is an excellent operational tool that should be supplemented by exports to a separately controlled destination.

**Treating the replication lag as the only failure mode.**
Teams that think about replication think about the question "how much data do we lose if the primary fails?" — measured in seconds. They don't ask "what happens when the data is corrupted before replication propagates?" because replication propagates in milliseconds, which is always faster than a human can notice the problem. The relevant failure mode for replication is not lag. It is faithfulness.

**Assuming a vendor handles backups.**
SaaS vendors typically snapshot their own infrastructure for their own operational purposes. Those snapshots are not your backups. They are taken on the vendor's schedule, retained on the vendor's policy, and accessible only through the vendor's restore process — which may require support tickets, may have minimum restore granularity of a full day, and may not be available at all if the vendor has an outage or goes out of business. Treat vendor-managed snapshots as a helpful supplement, never as your backup strategy.

**Believing that "we can recreate it from the source."**
For operational data — things like survey responses, participant interaction logs, incentive payment history — there is no source to recreate from. The data exists because real people did real things at real moments in time. If the records are gone, they are gone. The "we can re-pull from the API" reasoning only works for reference data that genuinely lives upstream; it does not work for the panel's behavioral history.

**Conflating backup existence with backup usability.**
The most dangerous state is a backup that exists but has never been restored. A backup file that sits in an S3 bucket and has never been tested is an assertion, not a proof. Corruption, missing encryption keys, schema mismatches, and missing application dependencies have all caused "good" backups to fail at restore time. The lesson handle above is a mechanism map — but the real artifact that matters is a tested restore. That comes in Rung 7.

---

## Terms used

**Backup** — An independent, separately-held, point-in-time copy of data that can be used to restore the original system after loss, corruption, or destruction. Independence from the original system's account and storage is what makes it a backup.

**Blast radius** — The set of systems, accounts, and data that a single failure event can affect. A backup outside the blast radius means the failure cannot reach the copy.

**Independent backup** — A backup stored in a separate cloud account, separate organization, or separate physical location from the data it protects, such that a compromise or deletion of the original system cannot reach the backup.

**Logical corruption** — Data damage caused by software behavior, human action, or malicious action rather than hardware failure. Examples: a `DELETE` that removes the wrong rows, a `UPDATE` that sets a field to the wrong value, a sync job that duplicates or clears records.

**Replication** — A mechanism that continuously copies changes from a primary data store to one or more secondary copies, typically for availability and failover purposes. Replication is transparent to the content of changes — it propagates correct operations and incorrect operations with equal fidelity.

**Snapshot** — A fast, point-in-time marker on a storage system that records the state of data at a moment in time. Snapshots typically live on the same storage system or within the same cloud account as the original data.

**Trust boundary** — The security and access perimeter around a set of systems. Data inside the same trust boundary (same account, same credentials) can be affected by a single compromise. A backup outside the trust boundary requires separate credentials to access.

---

## Going deeper

Once this distinction is solid, the natural next question is: "okay, so how often do I take the independent backup, and how much can I afford to lose?" That is the territory of Rung 2 — RPO and RTO, the two numbers that turn "do we have backups?" from a yes/no question into a measurable commitment.

The practical follow-on after that is Rung 4 on backup tiers — because taking a full independent backup every hour is expensive, and the engineering of incremental and differential backups is how teams make frequent backups affordable. And for Postgres specifically (the likely storage layer behind Interpret's Supabase estate), the Write-Ahead Log is the mechanism that makes point-in-time recovery possible — covered in Rungs 4 and 5.

The thread running through all of it is the one stated in the throughline: a backup you have never restored is not a backup. The mechanism map you produce in this lesson is the foundation. Rung 7 is where you prove it.
