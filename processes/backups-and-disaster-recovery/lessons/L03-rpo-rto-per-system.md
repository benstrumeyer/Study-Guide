# Choosing RPO/RTO Per System, Not Per Company

> A blanket backup policy over-protects the cosmetic and under-protects the irreplaceable — tiering by harm is how you spend protection where it matters.

**Tier:** Novice · **Lesson handle:** A completed data-asset inventory for at least four systems in Interpret's SaaS estate, each assigned a tier (0, 1, or 2), a named RPO, a named RTO, and the system-of-record designation that justifies the tier.

---

## Intuition

Imagine you are responsible for two file cabinets. One holds the signed consent forms and payment records for every person in the Good Entertainment Group panel — real people, some of them minors, whose data carries legal obligations. The other holds printouts of the survey tool's color-theme settings and the onboarding checklist you wrote last Tuesday. Now imagine someone hands you a single combination lock and says: "Put the same lock on both cabinets."

That is exactly what a single company-wide backup policy does. It treats every data asset identically: same snapshot frequency, same retention window, same restore-time expectation. The result is almost always the same: you spend money protecting things that could be recreated in an afternoon, while the thing that would end the company if lost forever gets exactly the same — and often insufficient — treatment.

The insight that fixes this is simple but requires a conversation nobody wants to have: not all data hurts the same when it disappears. Panel PII and COPPA-regulated minor data are irreplaceable and legally mandated. A participant's survey response, once submitted, cannot be reconstructed from memory. A payment record that disappears creates a real liability dispute. But the CSS variables that make the survey look like Interpret's brand? Those live in a git repository. Losing an hour of those costs a developer an hour. Losing an hour of payment ledger data costs a lawyer a week, a finance team a month, and potentially a regulator's fine. The harm is not comparable. The protection should not be comparable.

Tiering is the practice of naming that difference out loud, in writing, and then letting the name drive every downstream decision: how often you back up, how fast you must restore, how much you spend on redundancy, and who is accountable for testing the recovery.

---

## What's actually happening

### The three tiers and what earns each one

**Tier 0 — Irreplaceable or regulatory.** This is data whose loss creates harm that cannot be fully remedied after the fact. For Interpret's GEG panel, this means: participant PII (names, contact information, demographic profiles), COPPA-regulated data for any minor panelists, consent records (the signed or click-through agreement that legally authorizes Interpret to hold and use the data), and payment history (incentive disbursement records that establish what was owed and paid). These assets share a property: they are the authoritative record of something that happened in the real world. The panelist clicked "I consent" once. That event is over. If the record of it vanishes, you cannot replay the event — you can only dispute whether it happened.

Tier 0 gets the tightest targets. Typical RPO for Tier 0 data: measured in minutes or low single-digit hours — short enough that the amount of real-world activity that could be unrecoverable in a worst-case event is acceptably small. Typical RTO: short enough that the teams who depend on this data can resume their work before it becomes a compliance or operational crisis. What "short enough" means in actual numbers depends on Interpret's specific legal obligations and operational realities — the point is that these numbers must be chosen deliberately and then tested.

**Tier 1 — Important and painful.** This is data that hurts significantly to lose but can, in principle, be recovered through effort, re-entry, or re-processing — it just takes time and costs real money or credibility. Examples in Interpret's stack might include: active survey-response drafts (respondents who started but haven't submitted), recent behavioral profile data that was ingested from a satellite tool and is not yet confirmed as synced back to the panel database, or configuration records for active research studies. Losing a day of this data is genuinely painful — it may mean re-contacting participants, delaying a study, or losing a client's trust — but it does not create an irreversible legal gap. Tier 1 RPO is typically measured in hours; RTO is measured in hours to a few days.

**Tier 2 — Rebuildable from a real source of truth.** This is data that can be recreated because something upstream still holds the authoritative version. The survey tool's styling configuration is Tier 2 because it also exists in git. A cached copy of panel demographic data inside a satellite tool is Tier 2 *if and only if* the panel database (Tier 0) survives and the satellite can re-sync from it. This is the critical conditional: a copy is Tier 2 only because its source is Tier 0 or Tier 1 and that source is protected. If you lose the source, the copy becomes the only record — and it was not being backed up to Tier 0 standards. Tier 2 RPO can be measured in days; RTO can tolerate a week or more of rebuild time.

### The system-of-record question

The most important question you will ask about any data asset is not "do we back it up?" but "where is the system of record for this fact?" A system of record is the one authoritative home. If you delete the copy in the satellite incentives tool, is the ground truth still in the panel database? If yes, the satellite copy is Tier 2. If the panel database was never updated — if the incentives tool is the only place that tracks which panelists received which payment amounts — then the incentives tool just became Tier 0 whether anyone declared it so or not.

This distinction matters enormously in a glue-stack environment like Interpret's. When AI-generated integration code runs a nightly job that writes processed results into a Supabase table, nobody may have explicitly decided that Supabase table is authoritative. But if that table is the only place the processed data exists — if the source system the job reads from gets overwritten, or if the transformation is lossy — then the Supabase table *is* the system of record. It is Tier 0 by behavior even if the documentation (if any documentation exists) treats it as a cache. This is one of the most dangerous failure modes in fragmented SaaS estates: the quiet, undocumented promotion of a cache to an authoritative store.

### Why the inventory is most of the value

When you sit down to assign tiers, you will almost certainly discover data assets that no one knew lived where they live. A webhook receiver that logs event payloads to a database table. A third-party customer-service tool that has accumulated a year of participant support tickets that are not synced anywhere else. An AI-generated form that stores free-text survey responses locally because the developer added a local fallback during testing and never removed it.

The act of building the inventory — listing every system, every data flow, every table or object store that holds participant-adjacent data — is itself the most valuable part of tiering. You end up with a map. The map shows you where Tier 0 data is currently protected at Tier 2 standards (the nightmare scenario) and where Tier 2 data is being over-backed at Tier 0 cost (waste). Both corrections matter, but the first one is urgent.

### Harm mapping: the question that assigns the tier

For each data asset, ask three questions in order:

1. **Can it be recreated?** If yes from a protected upstream source, lean Tier 2. If yes only by painful manual effort (re-contacting participants, re-running a study), lean Tier 1. If no — the event happened once and this is the record — it is Tier 0.

2. **What does losing it cost?** Measure in: legal exposure (COPPA, GDPR, contractual obligations), direct financial loss, client or participant trust, and operational delay. Tier 0 assets have at least one of these in the "serious and lasting" column.

3. **Who is responsible for knowing this data exists?** If no one can name an owner, that is itself a signal that the data asset has never been deliberately managed — and it may be hiding in a satellite tool with no backup at all.

---

## The workflow (copy this)

**Step 1: List every system in the estate.**
Start with the CRM hub and every satellite: incentives/payments tool, behavioral profile tool, survey tools, customer-service tool, video/biometric rescreening tool, and every integration layer in between (Supabase tables, webhook receivers, ETL jobs, AI-generated glue scripts). Do not skip a system because it seems minor.

**Step 2: For each system, list the data it holds.**
Be specific. Not "survey data" but: response drafts, submitted responses, screener results, routing logic configurations, participant contact associations. Each category may earn a different tier.

**Step 3: For each data category, answer the system-of-record question.**
Write down: "The authoritative copy of this data lives in [system]. If that system is lost, [can / cannot] be reconstructed because [reason]."

**Step 4: Assign a tier.**
Use the harm mapping questions above. When in doubt between Tier 0 and Tier 1, go up. The cost of over-protecting important data is money. The cost of under-protecting irreplaceable data is a legal event.

**Step 5: Assign RPO and RTO per tier.**
Name actual numbers — or named ranges if numbers require negotiation with legal/compliance. "RPO: 15 minutes" is a commitment. "RPO: short" is not. The number creates accountability.

**Step 6: Flag every case where the current backup configuration does not match the tier.**
These are gaps. A Tier 0 asset being backed up daily (RPO: 24 hours) is a gap. A Tier 2 asset with no backup at all is acceptable if and only if the Tier 0 source is protected and the re-sync procedure is documented and tested.

**Step 7: Flag every AI-generated integration that writes data.**
For each one, determine: does this integration create or transform data that ends up being the only copy of a fact? If yes, that integration's output store is Tier 0 or Tier 1 until proven otherwise.

---

## Produce the artifact

A data-asset inventory table. Format it as a simple table with these columns:

| System | Data Category | System of Record | Tier | Justification | Current RPO | Target RPO | Current RTO | Target RTO | Gap? |
|---|---|---|---|---|---|---|---|---|---|

Complete at least four rows using Interpret's estate as the context. Example rows to get you started:

- Panel database → Participant PII → Panel database itself → Tier 0 → Irreplaceable, COPPA/regulatory exposure, cannot be reconstructed → [fill in] → 15 min → [fill in] → 1 hr → [fill if gap exists]
- Incentives/payments tool → Payment disbursement history → Incentives tool (if not synced to panel DB) → Tier 0 → Financial record, dispute liability, cannot be re-derived → [fill in] → [fill in] → [fill in] → [fill in] → [fill if gap]
- Survey tool → Color/branding configuration → Git repository → Tier 2 → Fully rebuildable from git; no participant data involved → N/A → N/A → [fill in] → 1 week → No gap (if git is protected)
- AI-generated ETL output table → Processed screener results → ??? (unknown — investigate) → Tier 0 candidate → If ETL is lossy and source is overwritten, this table is the only copy → [unknown] → 15 min → [unknown] → [fill in] → Likely gap

The fourth row is deliberately uncomfortable. That discomfort is the point.

---

## Pitfalls

**The satellite-as-system-of-record trap.** A webhook fires, the payload lands in a satellite tool, and the satellite tool becomes the only record of what happened — because the upstream system that fired the webhook rotates its event log after 30 days. Nobody made a conscious decision to store the data only in the satellite. Nobody backed up the satellite to Tier 0 standards. This is extremely common in glue-stack environments and you will find it in your inventory if you look.

**AI-generated glue silently promoting a cache.** An AI wrote a sync job that pulls from Survey Tool A, processes the results, and writes them into a Supabase table. The developer who prompted the AI did not specify whether the output should be treated as authoritative or derived. The job ran for six months. The survey tool was retired. The Supabase table is now Tier 0 and was being backed up at Tier 2 cadence. The discovery of this gap happens during the incident, not before.

**Tiering once and never revisiting.** Systems change. A tool that started as a styling configuration cache gains a feature where participants submit free-text feedback directly. The tier should change. Attach a review trigger to your inventory: re-evaluate on every new integration, every major vendor change, every time AI-generated code ships a new data write path.

**Letting the loudest team drive the tier.** The team that complains the most about outages is not necessarily the team with the Tier 0 data. Survey researchers will notice and loudly report if the branding looks wrong. Legal will not notice — until a regulator asks for a consent record that doesn't exist. Tier assignment is a harm assessment, not a popularity contest.

**Forgetting that "the source survives" is a dependency, not a fact.** A Tier 2 designation rests entirely on the claim that the Tier 0 source will survive and the re-sync is possible. Both halves of that claim require verification. Is the source actually backed up to Tier 0 standards? Does the re-sync procedure exist, is it documented, and has it been tested? If either answer is no, the Tier 2 designation is a fiction.

---

## Terms used

**System of record** — The single authoritative source for a given fact. If this system loses the data, no other system can fill the gap without external reconstruction.

**Tier 0** — The highest protection tier: data that is irreplaceable, regulatory, or both. Loss creates harm that cannot be fully remedied after the fact.

**Tier 1** — Important data whose loss causes significant pain — delayed work, financial cost, credibility damage — but which can be recovered through effort if the right upstream sources survive.

**Tier 2** — Data that is derivable or rebuildable from a protected Tier 0 or Tier 1 source. Losing it is inconvenient; losing the source first would change its tier retroactively.

**RPO (Recovery Point Objective)** — The maximum amount of data loss (measured in time) that is acceptable for a given system. A 15-minute RPO means losing at most 15 minutes of data in the worst case.

**RTO (Recovery Time Objective)** — The maximum amount of time a system can be unavailable before the business impact becomes unacceptable.

**AI-generated glue** — Integration code created with AI assistance (Lovable, Base44, Claude Code, Cursor, Copilot, Codex) that runs automatically to move, transform, or sync data between systems. This code can create authoritative data stores without anyone explicitly designating them as such.

**Harm mapping** — The practice of evaluating a data asset by the real-world consequence of its permanent loss, used to justify tier assignment.

**Data asset inventory** — A structured list of every system, the data categories it holds, the system-of-record designation for each category, and the tier assignment with justification.

**Regulatory data** — Data whose handling is governed by law (COPPA for minors, state privacy laws for PII). Loss or breach of regulatory data creates obligations independent of operational impact.

---

## Going deeper

The next lesson (L04) covers how copies are actually taken — full backups, incrementals, differentials, and the write-ahead log — which is the "how do we hit this RPO affordably" answer to the "what RPO should we target" question you answered here.

The most valuable extension of this lesson's work is to run the inventory with the actual owners of each satellite tool in Interpret's estate and ask the system-of-record question out loud in a meeting. You will get disagreement. That disagreement is signal: wherever two people name different systems of record for the same fact, data is either being duplicated without reconciliation or one of them is wrong and a gap exists. Both outcomes need to be resolved before the tier assignment is meaningful.

For further reading, the concept of a "data classification policy" in information security frameworks (SOC 2, ISO 27001) covers some of the same ground from a confidentiality angle rather than a recoverability angle — but the inventorying practice transfers directly.

Finally: once you have a tier assignment for every data asset, the inventory becomes the input to your restore drill schedule (L07). Tier 0 assets get the most frequent tested restores. Tier 2 assets get tested restore of the source only, plus a documented and verified re-sync procedure. The drill is how you find out whether the tier assignment was optimistic.
