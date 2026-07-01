# Blast Radius — Ransomware, Mass Delete, and the Air-Gapped Way Back

> The frightening failure isn't a disk dying — it's an attacker or a runaway agent with your credentials reaching and destroying the backups too.

**Tier:** Expert · **Lesson handle:** A written blast-radius map for one critical system (e.g., the GEG panel database) that identifies every credential scope, every reachable copy, whether each copy is mutable or immutable, the trust boundary each lives on, and the single surviving copy that cannot be reached from the compromised credential set — plus one concrete change that shrinks the blast radius today.

---

## Intuition

Imagine you manage a small archive of irreplaceable documents — signed participant consent forms, biometric video recordings, years of verified panel profiles. You make copies, which is good. You store those copies on a shelf inside the same building, using the same key. Now imagine an arsonist gets that key. The copies burn with the originals. You did everything "right" by conventional backup advice, and you still lost everything.

That is the blast radius problem. **Blast radius** is the set of everything a single compromised credential, token, or agent can reach and destroy — including the copies you made to protect yourself. Replication doesn't escape it. A replica that syncs live from your primary database will faithfully replicate a mass-delete command the moment it executes. A snapshot stored in the same cloud account will be deleted by the same API key that deleted the primary. The only thing that escapes blast radius is a copy that lives outside the reach of everything the attacker controls — a different account, a different provider, credentials stored somewhere the compromised session cannot touch.

This lesson is about designing the way back so that it survives an adversary, not just a hardware failure. Hardware failures are random and non-adversarial. An attacker — or a runaway AI agent holding a service account token — is adversarial. They will do the worst thing they can do with what they have. Your architecture needs to assume that and build accordingly.

---

## What's actually happening

### The anatomy of a credential compromise

When a service account token leaks — through a misconfigured environment variable, a logged HTTP request, a phishing link, a Lovable or Base44 project that hardcoded credentials into its generated glue code — the attacker acquires whatever that token can do. If the token has write access to your Supabase project, they can DELETE rows. If it has storage bucket access, they can delete files. If it has admin access, they can drop tables, delete backups stored in the same bucket, and revoke other credentials to slow your response.

Modern ransomware operations don't just encrypt files anymore. They enumerate backups first, delete them or exfiltrate them, and then encrypt the primary — specifically because they know you have backups. They've done the blast-radius analysis on your behalf, and they've decided your backups are inside it.

The same logic applies to a softer failure: an AI agent — a sync job, a Cursor-generated automation, a webhook handler — that receives a malformed payload and interprets it as an instruction to delete records. If that agent's credentials can also reach the backup storage, the agent erases both the data and the recovery path in one transaction. This is not hypothetical for an agency like Interpret, where AI-generated glue code wires together a CRM, an incentives platform, a survey tool, and a panel database. Each integration point is a credential. Each credential is a potential blast radius.

### Replication lives inside the blast radius

This is the key insight that trips up experienced engineers. A replica — a live standby, a read replica, a cross-region copy — is synchronized continuously. It is not a frozen snapshot; it is a mirror. When the adversary runs `DELETE FROM participants WHERE 1=1`, the replica executes that DELETE within seconds. When the ransomware encrypts the primary volume, the replica's sync job happily replicates corrupted blocks. The replica's purpose is high availability — surviving infrastructure failure — not adversarial durability. Treating them as interchangeable is the mistake.

Snapshots are better, but only if they are immutable and out of reach. A snapshot sitting in the same cloud account, accessible via the same API key, can be deleted. Many teams discover this during incident response: they open the backup console and find the attacker deleted every snapshot before deploying the ransomware, because they had the same credentials.

### Immutability is the architectural backstop

Object lock — also called Write Once, Read Many (WORM) — is a storage-level guarantee that an object cannot be modified or deleted for a specified retention period, even by the account owner, even by someone with full admin credentials on that account. Major cloud providers offer this on object storage: AWS S3 Object Lock, Google Cloud Storage Object Lock, Azure Blob immutability policies. Once a backup is written to a WORM bucket with a lock applied, no API call can delete it during the retention window. The only thing that destroys it is the cloud provider itself going down, which is why you also need the next layer.

### The air-gapped, separate-trust-boundary copy

Immutability within the same cloud account is strong but not sufficient. If the attacker compromises your cloud provider account at the IAM root level — or if the cloud provider has an outage — you need a copy that lives on a completely separate trust boundary: a different cloud account, a different provider, or a physically separate location with credentials that are not stored anywhere in your primary estate. This is the air-gapped backstop.

"Air-gapped" in modern cloud practice usually means logical isolation rather than physical disconnection: credentials for the backup destination are stored in a secrets vault that your production systems cannot read, the backup push is one-directional (production can write to backup, but backup systems cannot authenticate back to production), and the backup account has no trust relationship with the primary. An attacker holding production credentials cannot reach it.

For Interpret's GEG panel — where the data includes consented PII, COPPA-covered minor profiles, and biometric video — this is not a nice-to-have. If that data is unrecoverably destroyed, the harm is regulatory (COPPA penalties, consent record gaps), contractual (participant agreements), reputational, and human. A Tier-0 designation means the offsite immutable copy is non-negotiable, and the restore path to it is tested, documented, and owned.

### Least privilege shrinks the blast radius by design

The most effective way to survive a credential compromise is to make each credential's blast radius as small as possible before the compromise happens. A sync job that replicates panel profile updates to the survey tool needs read access to the profiles table and write access to the survey tool's contact endpoint. It does not need DELETE. It does not need access to the backup bucket. It does not need admin rights on anything.

When least privilege is applied consistently — and AI agents are treated as service accounts with scoped permissions, not as humans with broad access — a single compromised token can cause localized damage, not total loss. The attacker who steals the sync job's token can corrupt one integration. They cannot reach the database. They cannot reach the backups. The blast radius is bounded.

### PanelOps and the human-approval gate

The PanelOps human-approval gate is a blast-radius control at the application layer. Any destructive or participant-facing action — mass participant status changes, bulk record deletions, payment disbursements, consent record modifications — requires a human to review and approve before the agent executes it. This means a compromised token, a misbehaving agent, or a malformed webhook payload cannot trigger a mass delete unattended.

This matters specifically for Interpret's panel because the most dangerous operations are also the most operationally routine: closing a study means updating thousands of participant records, archiving data, and issuing payments. These are exactly the operations a compromised agent would weaponize. The gate doesn't prevent a determined attacker forever, but it breaks the "automated mass destruction" scenario — the one where nobody notices until the database is gone and the backups are deleted and the attacker is gone.

---

## The workflow (copy this)

**Step 1 — Map every credential and what it can reach.**
List every service account, API key, OAuth token, and database connection string in the estate. For each, document: what systems it authenticates to, what operations it is authorized to perform (read, write, delete, admin), and whether those operations include backup storage. This is your blast-radius map.

**Step 2 — Identify which backups are inside the blast radius.**
For each credential, trace what it can reach. If a compromised production database credential can also delete the backup bucket in the same account, that backup is inside the blast radius. Mark it.

**Step 3 — Identify the surviving copy.**
For each system, there must be at least one copy that no production credential can reach. This is the air-gapped, separate-trust-boundary copy. If it doesn't exist, that is your highest-priority gap.

**Step 4 — Apply immutability to the offsite copy.**
The surviving copy should have object lock with a retention window long enough to survive the detection gap. If your mean time to detect a breach is days, your retention window needs to be weeks.

**Step 5 — Scope every credential to minimum necessary access.**
Remove DELETE and admin permissions from any service account that doesn't require them. Explicitly deny access to backup storage from production service accounts. Treat AI agents as least-privilege service accounts, not as human operators.

**Step 6 — Document the restore path from the air-gapped copy.**
Who has credentials to the backup account? Where are those credentials stored? How long does it take to restore from this copy? Has it been tested? The answer to "can we recover from the air-gapped copy" should be a tested procedure, not a guess.

**Step 7 — Set an alert on backup deletion.**
Any attempt to delete a backup — even by an authorized user — should generate an immediate alert to a human. Legitimate backup management almost never requires immediate deletion. Urgent deletion requests during an incident are a red flag.

---

## Produce the artifact

Draw or write a blast-radius map for the GEG panel database (or whatever your highest-stakes system is). The map must include:

1. **Every credential** that touches this system — production app credentials, sync job tokens, ETL service accounts, AI agent service accounts, admin credentials, backup credentials.
2. **What each credential can reach** — primary database, replica, snapshot storage, offsite backup, related SaaS systems.
3. **Whether each copy is mutable or immutable** — can it be deleted by the credential that can reach it?
4. **The trust boundary** — same cloud account, different account, different provider, physically separate.
5. **The surviving copy** — which copy cannot be reached from any production credential, and has object lock, and sits on a separate trust boundary?
6. **One concrete change** to shrink the blast radius — a DELETE permission to remove, a backup bucket to move to a separate account, a service account to scope down, a human-approval gate to add.

This artifact is what you bring to the operations owner. It answers: "If our most privileged production credential is compromised right now, what survives?"

---

## Pitfalls

**Assuming replication is backup.** The most common and most expensive mistake. Replicas are for availability, not adversarial durability. State this explicitly in documentation.

**Storing backup credentials in the same secrets vault as production credentials.** If the attacker can read your production environment variables, they can find the backup credentials. The backup account credentials must live somewhere the production environment cannot access.

**Setting the immutability retention window shorter than your detection gap.** If you typically detect breaches after two weeks and your object lock retention is seven days, an attacker who moves slowly will outlast your protection.

**Trusting alerts that come from the compromised system.** If your backup-deletion alert sends through the same infrastructure the attacker controls, they'll suppress it. Route security alerts through an independent channel.

**Scoping down permissions "later."** Least privilege is a hygiene task that always feels deferrable. It almost never gets done until after the incident that makes it urgent. The time to scope down the sync job is before it's compromised, not after.

**Treating AI agent credentials as low-risk.** An AI agent holding a service account with broad permissions is as dangerous as a human employee with those permissions — and more dangerous in some ways, because it can act at machine speed on a malformed instruction. PanelOps human-approval gates exist precisely because agent speed plus broad credentials equals large blast radius.

**Forgetting that minor and biometric data raises the stakes.** COPPA-covered minor profiles and biometric video are not recoverable from a press release or an apology. If that data is unrecoverably destroyed or leaked, the harm is not just operational. The Tier-0 designation for this data exists because the acceptable blast radius for it is zero.

---

## Terms used

**Blast radius** — Everything a single compromised credential, token, or agent can reach and destroy, including backup copies that sit within the same access scope.

**Air-gapped copy** — A backup stored on a completely separate trust boundary — different cloud account, different provider, or physically disconnected — with credentials that cannot be accessed from the compromised environment.

**Object lock / WORM** — Write Once, Read Many. A storage-level guarantee that an object cannot be modified or deleted for a specified retention window, even by the account owner or someone with full admin credentials.

**Immutable backup** — A backup copy to which object lock has been applied; it cannot be deleted or overwritten during the retention period regardless of who holds credentials to the storage account.

**Trust boundary** — The perimeter of shared credentials and access controls. Two systems on the same cloud account share a trust boundary. Two systems on different cloud accounts with no IAM trust relationship are on different trust boundaries.

**Least privilege** — The principle of granting each credential only the minimum permissions required for its specific task — no DELETE if the job only needs to read, no backup-storage access if the job only needs to write to an API.

**Lateral movement** — An attacker's technique of using one compromised credential to discover and compromise adjacent credentials and systems, expanding their blast radius over time.

**Retention window** — The period for which an immutable backup is guaranteed to survive deletion attempts. Must be longer than the expected mean time to detect a breach.

**PanelOps human-approval gate** — An application-layer control that requires a human to review and confirm any destructive or participant-facing action before an agent executes it, preventing a compromised token from triggering mass operations unattended.

**Tier-0** — The highest data classification tier — applied to data whose unrecoverable loss or leak causes regulatory, legal, contractual, or human harm that cannot be remediated. For Interpret, this includes COPPA-covered minor profiles, biometric video, and signed consent records.

---

## Going deeper

The blast-radius framing connects everything in this guide. RPO and RTO (L02, L03) define what you're trying to recover. Backup tiers and PITR (L04, L05) define how you take the copies. The 3-2-1 rule and immutability (L06) define where you store them. The restore drill (L07) proves you can actually use them. The schema/code trap (L08) reminds you that data alone isn't enough. This lesson adds the adversarial dimension: the architecture has to survive not just hardware failure or human error, but an attacker or a script with your credentials.

The next step after drawing the blast-radius map is running a tabletop exercise: "The production service account token for our ETL job just appeared in a public GitHub repository. What do we do, and what data is at risk?" Walk through the blast-radius map. Identify the surviving copy. Estimate how long it takes to restore from it. Find the gaps before an attacker does.

For Interpret specifically, the fragmented SaaS estate — CRM, incentives platform, survey tools, behavior/profile database, biometric video platform — means there are many credentials, many integration points, and many potential blast radii. AI-generated glue code (Lovable, Base44, Claude Code, Cursor) often hardcodes credentials or uses broad service accounts because it's optimizing for "works" over "scoped correctly." Auditing that glue code for credential scope, removing unnecessary permissions, and ensuring no production credential can reach the Tier-0 backup copy is the highest-value hardening work an operations owner can fund.

The non-technical way to state the guarantee you're building toward: "If the worst happens — if an attacker gets our keys and tries to erase everything — there is one copy of the panel data that they cannot reach, that cannot be deleted, and that we know how to restore from because we've done it." That is what the air-gapped, immutable, tested backup actually buys. Everything else buys convenience and speed. Only this buys survival.
