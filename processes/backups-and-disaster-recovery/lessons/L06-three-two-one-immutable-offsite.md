# 3-2-1, Retention, and Immutable/Offsite Copies

> Where the copies physically live decides whether one bad day — a deleted account, a corrupted volume, a compromised tenant — can take all of them at once.

**Tier:** Intermediate · **Lesson handle:** A written 3-2-1 inventory for your panel database listing each copy's location, storage type, provider account, retention tier, and whether it is immutable — plus an honest assessment of which copies share a blast radius.

---

## Intuition

Picture a research coordinator who backs up the GEG panel roster every night to a folder on her laptop. She feels safe. Then one morning her laptop is stolen. Gone. She shrugs and opens the company's Supabase dashboard to pull the data directly — and discovers a junior engineer ran a bad migration six hours ago and overwrote three thousand participant records. The "backup" on her laptop was a copy of the already-corrupted data. Both copies, same corruption, same moment of failure.

Now picture a different scenario. The backup job runs every night and writes to three places: (1) a snapshot in the same Supabase project, (2) an export that lands in an S3 bucket in the same AWS account, and (3) a nightly export that pushes to a Cloudflare R2 bucket owned by a completely separate billing account, with object lock turned on so nothing can overwrite or delete it for 90 days. The bad migration still happens. The Supabase snapshot is corrupted at the same moment. The S3 bucket — same AWS account, same compromised IAM role — gets wiped by the attacker who triggered the migration. But that R2 bucket? The attacker's credentials don't reach it. The cleanup job that ran at 3 AM doesn't reach it. Nobody can reach it for 90 days, by design. That is 3-2-1, and the third copy is why it works.

The rule is simple to memorize and easy to implement badly. Most teams think they have 3-2-1 and actually have 1-1-1 wearing a trench coat.

---

## What's actually happening

**The 3-2-1 rule broken down.** Three total copies of the data. Two different storage media or storage types. One copy offsite — meaning not just a different physical cabinet, but a different failure domain: different provider account, different geographic region, different billing entity if possible. The numbers are a minimum, not a target. Four copies are fine. The question the rule forces you to answer is: "Can a single event — a compromised credential, a deleted account, a vendor outage, a physical disaster — take every copy at the same time?" If yes, you don't have 3-2-1.

For Interpret's GEG panel stack — participant PII, survey responses, incentive payment records, biometric video metadata, all likely living in Supabase/Postgres plus satellite SaaS — the blast radius question is especially sharp. A compromised Supabase service-role key can drop tables, truncate rows, and delete storage buckets all in one authenticated API call. If every "backup" is another Supabase bucket in the same project, that key deletes them all simultaneously. Same problem applies to AWS: one compromised IAM user with broad permissions can delete every S3 bucket in the account. The copies exist physically, but they share a single point of failure: the credential set.

**Two media types.** The second digit — two different storage media — is partly legacy thinking from the era of tapes versus hard drives, but the principle maps cleanly to modern cloud: managed database snapshots (one type), versus object storage exports (a second type), versus cold archive storage or tape in a physical vault (a third). The media distinction matters because some failure modes are media-specific. Snapshot corruption bugs in your database provider's snapshot subsystem won't corrupt an independent flat-file export. A ransomware payload that targets mounted block storage won't touch an object-locked S3 bucket. Diversity of media is diversity of attack surface.

**Offsite and what it actually means.** "Offsite" in the cloud era means a different administrative domain, not just a different availability zone. A different AWS region in the same account is not truly offsite — the account-level blast radius still covers it. A different AWS account, especially one with no trust relationship to the primary account, is better. A different cloud provider entirely (Backblaze B2, Cloudflare R2, or even a colocation facility with a daily rsync) is the gold standard. For a small team managing Interpret's integration glue, "different provider account" with a separate login and separate billing is the practical target.

**Retention: sized by detection lag, not recovery speed.** Retention is how long you keep each backup tier before it's eligible for deletion. The instinct is to keep things "long enough to recover." But the real question is: how late might you detect that something went wrong? If a slow PII leak started 45 days ago and you discover it today, a 30-day retention policy means every backup you have already reflects the leak. You cannot roll back to before it happened. Retention must be sized to outlast your realistic detection lag, not your hoped-for detection lag.

A practical retention ladder for panel data:
- **Daily backups** retained for 2–4 weeks (catches operational mistakes found quickly)
- **Weekly backups** retained for 3–6 months (catches corruption or leaks noticed after weeks)
- **Monthly or quarterly backups** retained for 1–3 years (catches compliance-relevant changes, regulatory audit windows, or slow data poisoning)

Yearly snapshots are worth keeping indefinitely if storage cost allows — the GEG panel's longitudinal data has research value that outlasts most retention policies.

**Immutability: the copy that survives your own cleanup job.** Immutable backups use write-once, read-many (WORM) object locking. Once written, no credential — not the admin, not the service account, not an attacker holding the same credentials — can modify or delete the object before the lock expires. AWS S3 Object Lock (Governance or Compliance mode), Cloudflare R2 object lock, and Backblaze B2 Object Lock all provide this. The backup is not just physically separate; it is legally and mechanically immutable for the duration of the lock window.

This matters most in two scenarios. First, ransomware: an attacker who gains access to your systems can encrypt or delete online backups before you notice. An immutable, air-gapped copy cannot be touched. Second, a buggy cleanup job: the script that deletes backups older than 30 days runs and misidentifies a date range, deleting everything. If the offsite copy is locked, the script cannot execute that deletion regardless of what credentials it runs with. The immutable copy is the floor — the minimum you can fall back to no matter what.

This lesson is foundational to Rung 9 (blast radius and ransomware defense), which assumes you already have an immutable offsite copy in place. Without it, that rung's defense collapses.

---

## The workflow (copy this)

```
1. IDENTIFY your current copies
   - List every place panel data currently lands after a backup job runs
   - For each: note the provider, the account, the storage type, and who owns the credentials

2. MAP the blast radius
   - Ask: "If credential set X is compromised, which copies become unreachable or deletable?"
   - Circle every copy that shares a blast radius with production

3. DESIGN the 3-2-1 layout
   - Copy 1: managed snapshot or export in the primary provider account (inside blast radius — that's OK)
   - Copy 2: export to a second storage type in the same or adjacent account (partially inside blast radius)
   - Copy 3: nightly export to a separate provider account, different login, object lock enabled — OUTSIDE blast radius

4. SET retention tiers
   - Ask: "In the worst realistic scenario, how many days before we notice something is wrong?"
   - Set daily retention to at least 2x that lag; weekly retention to 4x; monthly to cover regulatory minimums

5. ENABLE object lock on Copy 3
   - Governance mode (admin can override) is a start; Compliance mode (nobody can override) is the goal for PII backups
   - Set lock duration to match your weekly or monthly retention target

6. DOCUMENT the inventory
   - One table: copy number, location, account, storage type, retention, immutable (Y/N), blast radius shared with prod (Y/N)
   - This is the artifact for this lesson
```

---

## The 3-2-1 layout for the GEG panel stack

```mermaid
flowchart TD
    PROD["Production Panel DB\nSupabase/Postgres\n(primary account)"]

    PROD --> C1["Copy 1\nSupabase managed snapshot\nSame project / same account\nMedia: managed DB snapshot\nRetention: daily × 14 days"]
    PROD --> C2["Copy 2\nObject-storage export\nAWS S3 — same AWS account\nMedia: object storage\nRetention: daily × 30 days\nweekly × 12 weeks"]
    PROD --> C3["Copy 3 — OFFSITE / IMMUTABLE\nCloudflare R2 or Backblaze B2\nSeparate billing account\nNo trust relationship to prod\nMedia: object storage, WORM lock\nRetention: weekly × 26 wks\nmonthly × 24 months"]

    subgraph BLAST["Inside blast radius of compromised Supabase/AWS credential"]
        C1
        C2
    end

    subgraph SAFE["Outside blast radius — survives credential compromise"]
        C3
    end

    style BLAST fill:#fff3cd,stroke:#e6a817,color:#000
    style SAFE fill:#d4edda,stroke:#28a745,color:#000
    style C3 stroke:#28a745,stroke-width:2px
```

*Copies 1 and 2 share the blast radius of a compromised primary credential set — they are recoverable from operational mistakes but not from an account-level compromise. Copy 3's separate account and object lock put it outside any single failure event.*

---

## Produce the artifact

Write a **3-2-1 backup inventory table** for Interpret's panel database. It must have exactly these columns:

| Copy | Location | Provider / Account | Storage Type | Retention | Immutable? | Shares blast radius with prod? |
|------|----------|--------------------|--------------|-----------|------------|-------------------------------|

Fill in three rows minimum (one per copy). Then add a short paragraph below the table answering: "If our Supabase service-role key were compromised and used to delete all data and snapshots at 2 AM, which copy or copies survive, and how old is the most recent surviving backup?"

If you cannot fill in real values because you don't yet know the actual backup setup, write the table with placeholder values and annotate which cells you'd need to verify with the vendor or ops owner.

---

## Pitfalls

**"We back up to S3" is not enough information.** Which S3 account? Is it the same account the application runs in? Does the application's IAM role have `s3:DeleteBucket` permission? If yes, a compromised application credential can delete the backup. "Back up to S3" and "have an offsite immutable copy" are not the same thing.

**Backup jobs that use production credentials.** If the nightly export job authenticates using the same service account that the live application uses, an attacker who compromises the application can also reach and delete the backup destination. Backup jobs should use a dedicated, narrowly-scoped write-once credential for the destination bucket — and that credential should never appear in the production application's environment variables.

**Object lock in Governance mode only.** Governance mode allows an AWS account root user or a user with specific IAM permissions to bypass the lock. For defense against a fully-compromised account, only Compliance mode provides true WORM behavior — no override, period. For most teams, Governance mode is a reasonable start; know what you're getting.

**Retention gaps between tiers.** A common mistake: daily backups kept for 7 days, then the next tier is monthly. If you detect a problem on day 10, you have no daily backup that predates it, and the monthly backup is 10+ days old — you may lose 10 days of participant records. The tiers must overlap: when daily backups age out, weekly backups must already cover that window.

**Treating the backup inventory as a one-time document.** Every time a new SaaS integration is added to the GEG stack — a new survey tool, a new incentive payment processor — the backup inventory is stale until updated. PII that lands in a satellite system and is never backed up is invisible data risk. The inventory should be reviewed whenever a new system is onboarded.

**Compression and encryption at rest, not just in transit.** Exports that land in object storage should be encrypted with a key the backup account owns independently — not a key managed by the production account. If the production account is compromised and the attacker can access your KMS keys, they can decrypt your backups too.

---

## Terms used

**3-2-1 rule** — Three total copies of data, on two different storage media/types, with at least one copy offsite in a different administrative domain.

**Blast radius** — The set of systems and data that a single failure event (credential compromise, account deletion, ransomware) can affect simultaneously. Copies inside the same blast radius as production do not count as true redundancy against that failure mode.

**Object lock / WORM** — Write Once, Read Many. A storage configuration in which an object, once written, cannot be modified or deleted before an expiration date, even by account administrators. AWS S3 Object Lock, Cloudflare R2 Object Lock, and Backblaze B2 Object Lock all implement this.

**Governance mode** — An object lock mode in which designated IAM users with special permissions (or the root account) can bypass the lock. Less strict than Compliance mode.

**Compliance mode** — An object lock mode in which no user — including root — can delete or modify the locked object before expiration. The strongest WORM guarantee available in cloud object storage.

**Retention policy** — The rules that govern how long each backup tier is kept before it is eligible for deletion. Must be sized to outlast the realistic detection lag for data corruption or leaks.

**Detection lag** — The realistic time between when a data problem (corruption, leak, unauthorized modification) begins and when it is noticed. Retention that is shorter than detection lag is effectively useless for that class of problem.

**Air gap** — A logical or physical separation between a backup copy and the systems that could compromise it, such that no network credential or permission can reach across it. Object-locked buckets in a separate billing account approximate an air gap in cloud environments.

**Offsite** — In cloud contexts, a different administrative domain (separate account, separate provider) rather than merely a different physical location within the same account.

**Service-role key** — A programmatic credential (API key, IAM access key, service account token) used by an application or automation to authenticate against a provider. If leaked, it gives an attacker the same access the application has.

---

## Going deeper

**Why the "two media" rule still matters in cloud.** The original 3-2-1 rule was written for physical media (disk + tape). In cloud, "media type" maps to: managed database snapshot versus flat-file export versus cold archive (Glacier, Backblaze B2 cold tier). These have different failure modes. Supabase's own snapshot subsystem has a bug window that a flat-file export does not share. Keeping two storage types is still meaningful.

**Regulatory retention floors.** For panel research involving minors (COPPA) or biometric data, your retention floor may be set externally: COPPA requires data minimization (keep only as long as necessary), but some state biometric privacy laws (BIPA in Illinois) impose breach-notification and destruction requirements. Retention policy for the GEG panel is not purely a DR decision — it intersects with privacy compliance. The operations owner of this data estate should have a retention schedule that satisfies both the "how far back can I recover" need and the "we must not keep this longer than legally permitted" need simultaneously.

**The PanelOps approval gate and backup writes.** If PanelOps (the least-privilege, human-approval gate layer) is the system that triggers backup exports, then the backup job itself is an auditable, approved action. This means you have a log of every time a backup ran, what it wrote, and who (or what automation) approved it. That audit trail has value during incident response: you can verify that the 2 AM backup job ran as expected, wrote to the correct destination, and was not replaced by a malicious version.

**Testing immutability before you need it.** Object lock needs to be verified. The test is: write a file, lock it for 24 hours, then attempt to delete it using account admin credentials. The delete should fail. If it succeeds, your lock configuration is wrong. This test should be part of the restore drill covered in L07.

**Cost discipline.** Immutable offsite storage is cheap in absolute terms but requires ongoing attention. Object-locked copies that outlast their usefulness still incur storage costs. Set lifecycle rules that transition locked objects to cold/archive tiers after the active retention window, while keeping the lock intact. You get the immutability guarantee without paying hot-storage prices for three-year-old monthly backups.
