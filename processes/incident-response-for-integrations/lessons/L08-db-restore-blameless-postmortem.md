# The DB-Restore Incident: A Blameless Postmortem

> An unreviewed AI-generated sync overwrote participant PII with stale data and was caught days later — walk it as a blameless postmortem that blames the system, not the person.

**Tier:** Advanced · **Lesson handle:** A completed blameless postmortem document for the DB-Restore Incident, with every hindsight-bias tell identified and reframed into a fixable system condition, and at least five action items assigned to owners with due dates.

---

## Intuition

Picture a hospital with a good medication-error rate and a bad one. The good hospital runs a blameless review every time a nurse almost gives the wrong dose. The bad hospital fires the nurse. After a year, the good hospital has redesigned its pill dispensers, added a pharmacist checkpoint, and added a second barcode scan at the bedside. The bad hospital has fired three nurses and has exactly the same dispensers, the same workflow, and the same error rate — it just has fewer people willing to report near-misses.

A postmortem is not a verdict. It is a structured interview with the system itself: "What about you made this outcome likely?" The blameless constraint is not moral softness; it is epistemic discipline. When you focus on a person, you stop looking at the system. You get one story instead of thirty root causes. And you lose the next person who knows about a near-miss but stays quiet because they watched what happened to the last one.

The DB-Restore Incident is a good teaching case precisely because it has every ingredient that makes people want to blame someone: an AI-generated connector, a person who deployed it without a second review, a gap of days before anyone noticed, and real participant PII sitting corrupted in the database the whole time. The lesson is to feel that pull — and to redirect it, every time, back to the system.

---

## What's actually happening

**The story.** A developer on the GEG panel team needed to push updated profile records from the CRM hub into Supabase/Postgres — the table that downstream survey tools and the incentive-payment connector read from. A previous connector had handled this, but it had broken weeks earlier when the CRM changed a field name. Rather than trace through the old connector, the developer used an AI coding assistant to regenerate a fresh sync script. The assistant produced a plausible-looking script that pulled from the CRM's `/participants` endpoint, transformed the payload, and upserted into the `panel_profiles` table on a scheduled job. The developer reviewed it briefly, saw no obvious errors, deployed it, and moved on to other work.

What the script got wrong was invisible to a quick scan: it used a stale OAuth token cached in an environment variable — one that had been rotated weeks before — so it was pulling from a read replica that had not received the most recent thirty days of CRM updates. The upsert ran nightly, and each night it quietly wrote months-old records over the live, current ones. Participant consent status, contact preferences, and — for a subset of younger panelists — parental-consent flags were overwritten with stale values.

The failure surfaced on day four when a research team noticed that a segment of participants who had previously opted out of video sessions were being re-invited. A manual spot-check revealed that opt-out flags that had been set within the last thirty days were missing. The team escalated. An engineer ran a diff against a Supabase point-in-time backup from five days prior and confirmed the scope: roughly four hundred participant records had been overwritten, with the corruption window spanning three or four nightly runs.

**Mitigation** followed the R4 pattern: pause the sync job immediately (stop the bleeding before understanding the cause), identify the most recent clean backup, restore from point-in-time recovery to a staging table, and then reconcile against the CRM source of truth to produce a merge that kept the CRM version of every field. The reconciliation, not the restore, was the hard part — it required a human to adjudicate a handful of records where the CRM itself had conflicting values. The full resolution took eleven hours.

**The blameless premise.** The developer who deployed the unreviewed script acted reasonably given the information and tools available: the AI assistant produced code that looked correct, the previous connector had been broken for weeks with no alternative, the team was behind on a research timeline, and there was no deployment gate requiring a second review. Saying "she should have checked the diff more carefully" is not an action item. It is a wish about a version of events that did not happen. The system offered no checkpoint that would have caught a stale OAuth token or a replica-vs-primary mismatch. That is the fixable thing.

**Hindsight bias is the enemy of good postmortems.** After an incident, the cause feels obvious. It wasn't obvious before, or someone would have fixed it. When you read a postmortem draft and find the phrase "should have known" or "could have caught this," replace it with: "What system condition made it likely that a reasonable person would not catch this?" That is the question that produces action items.

**The COPPA surface.** Parental-consent flags for panelists under eighteen are not just a data-quality issue; they are a legal exposure. If a minor's opt-in was overwritten with an older opt-out, they may have been contacted in a way that required parental consent that was not recorded as active. If their parental consent was overwritten with an older opt-in when the parent had since revoked, the reverse is true. Either direction is a compliance event. The postmortem must name this explicitly, even if the legal team ultimately concludes the exposure was low-risk. Burying it treats a compliance dimension as a technical footnote.

---

## The workflow (copy this)

A blameless postmortem has a fixed anatomy. Write it within forty-eight hours of resolution, while memory is fresh and before people have had time to construct a narrative. Here is the structure, with guidance on what goes in each section and — critically — what does not.

**1. Incident summary (three to five sentences).** What happened, when it started, when it was detected, when it was resolved, and the one-sentence impact statement. Do not editorialize. Do not include the cause — that goes in contributing factors.

*Example: "Starting on [date], a regenerated CRM-to-Supabase sync connector began overwriting live participant profile records with data pulled from a stale read replica. The overwrite ran nightly for an estimated three to four runs before being detected on [date+4] by a research team member who noticed recently-opted-out participants appearing in an active invite list. Mitigation (pausing the sync and initiating point-in-time restore) was complete by [date+4 evening]. Approximately four hundred participant records were affected, including parental-consent flags for a subset of minor panelists."*

**2. Impact.** Quantify what was affected: number of participant records, which fields, which downstream systems read from those records (survey tools, the incentive connector, the video-rescreening tool), the COPPA-relevant subset, and the time window. Note that the impact on live research was a wrongly-targeted invite wave — a participant-facing error that erodes panel trust.

**3. Timeline (UTC, factual, evidence-cited).** This is the factual spine built in L07. Include: when the old connector broke, when the regeneration decision was made, when the new script was deployed, when the first corrupting run happened, when detection occurred, when the sync was paused, when restore was initiated, when reconciliation was complete, and when monitoring was re-confirmed clean. Cite log entries or Slack timestamps next to each event. Do not include opinions or inferences in the timeline — only facts and their sources.

**4. Contributing factors.** This is the heart of blameless analysis. Each factor is a system condition, not a human failure. Use "there was no X" or "the system allowed Y without Z" framing. For this incident, contributing factors include:

- There was no deployment gate requiring peer review for connector scripts that write to production PII tables.
- The OAuth token rotation had not updated the environment variable in the sync job's execution context — no validation step confirmed the token was current before the first run.
- The sync script pulled from a CRM endpoint without asserting whether the response came from the primary or a replica, and there was no freshness check on the returned data.
- AI-generated connectors were treated the same as hand-authored code in the review process, despite having a different risk profile (high plausibility, unpredictable edge-case behavior).
- The `panel_profiles` table had no write audit log, so the overwrite was invisible until its downstream effects surfaced.
- The detect-to-escalate path required a human to notice an anomaly in a research invite list; there was no automated reconciliation alert comparing the Supabase table to the CRM source of truth.

**5. What went well.** This section is not boosterism — it is an honest catalog of the things that worked and should be preserved. Supabase's point-in-time recovery worked and the backup was clean. The research team who spotted the anomaly escalated immediately and precisely. The mitigation sequence (pause, restore to staging, reconcile, validate, promote) was executed without a second data loss event. The CRM was available and consistent throughout the reconciliation, which meant there was a reliable source of truth to diff against.

**6. What went poorly.** Things that made the incident worse or the response harder. Detection took four days instead of minutes. The reconciliation process was manual and required judgment calls on ambiguous records. There was no runbook for a restore-and-reconcile operation, so the team had to improvise under pressure. The COPPA exposure was not quantified until the following day, which delayed notification decisions.

**7. Where we got lucky.** Explicit about the near-misses. The backup retention window was long enough to cover the corruption window — had the incident gone undetected for two more weeks, we might have been past the retention boundary. The CRM had not had any writes during the corruption window that conflicted with the good data, which made reconciliation clean. The corrupted invite wave affected a research study that hadn't yet launched, which contained the participant-trust damage.

**8. Action items.** Each item has: a description (what will be built or changed), a type (prevent / detect / mitigate / process), an owner, and a due date. At least one item per contributing factor. See L09 for how to ladder these up the durability hierarchy.

---

## Produce the artifact

Write a complete blameless postmortem for the DB-Restore Incident as described above. Your document must:

1. Open with the five-sentence summary that names the scope (four hundred records, PII fields, COPPA subset) without editorializing.
2. Include a timeline with at least eight timestamped entries, each citing its evidence source (log, Slack message, monitoring alert, or "team report").
3. List at least six contributing factors, each framed as a system condition ("there was no..." or "the process allowed... without..."). Zero named individuals.
4. Include a "What went well" section with at least three genuine positives.
5. Include a "Where we got lucky" section with at least two near-miss acknowledgments.
6. List at least five action items with owner and due date.
7. Audit your own draft: highlight every instance of "should have," "could have," "human error," or an individual's name. Reframe each one before you submit the document.

---

## Pitfalls

**The "human error" trap.** If you write "root cause: human error," you have written nothing. Human error is always present in incidents — it is a category, not a cause. The cause is whatever system condition made the human error likely and undetected. Replace "human error deploying the script" with "no peer-review gate existed for production-write connectors."

**Naming individuals in the contributing factors section.** Even with good intentions ("to be transparent"), naming a person in a contributing factor shifts the reader's attention from the system to the person. The contributing factors section should be readable by someone who doesn't know any of the individuals involved and still produce the same action items.

**Retroactive obviousness ("anyone could see that...").** After the fact, the stale-token problem looks obvious. Before the fact, it was invisible — the script ran, the CRM endpoint returned data, and the upsert succeeded. Nothing errored. Phrases like "obviously" or "clearly" in a postmortem are almost always hindsight bias in disguise. Remove them.

**Counterfactual finger-pointing.** "If only she had run the script in staging first, this wouldn't have happened." This is a story about a timeline that didn't exist. It assigns blame through the back door while appearing to make a process recommendation. The actual action item is: "Add a mandatory staging-run step to the connector deployment checklist." That's forward-looking and doesn't require a different version of the past.

**Thin "what went well" sections.** Some teams treat this section as obligatory cheerleading and write one vague sentence. That's a mistake. The "what went well" section tells you what to protect when you redesign the system. If the backup worked, that's a real signal: keep the backup retention policy and test restores quarterly.

**Action items without owners or dates.** An action item without an owner is a wish. An action item without a date is a wish with good intentions. Every item needs both.

**Writing the postmortem too late.** After forty-eight hours, people have started to converge on a narrative. They've talked to each other, filled in gaps with inferences, and smoothed over the parts that felt embarrassing. The timeline becomes less precise. Write it while the receipts are still in your browser history and the Slack thread is still in people's short-term memory.

---

## Terms used

**Blameless postmortem.** A structured review of an incident that treats contributing factors as system conditions rather than individual failures, on the grounds that people act reasonably given the information, tools, and incentives available to them.

**Contributing factor.** A system condition that made an incident more likely or more severe. Distinguished from "root cause" (which implies a single origin) and "human error" (which implies personal failure). Good postmortems list many contributing factors; no incident has exactly one.

**Hindsight bias.** The tendency, after an event, to believe its outcome was predictable or obvious in advance. In postmortems, hindsight bias produces "should have known" statements that are cruel and useless because they describe a version of the past that didn't happen.

**Point-in-time recovery (PITR).** A database backup strategy that records a continuous WAL (write-ahead log) stream, enabling restoration to any specific moment within the retention window — not just a daily snapshot. Supabase offers PITR on paid plans.

**Reconciliation.** After restoring a database to a clean state, reconciliation is the process of comparing that restored state against a source of truth (the CRM, in this case) and merging any legitimate writes that occurred between the restore point and the present. Reconciliation is often harder than the restore itself.

**Stale read replica.** A database copy that receives replication lag from the primary and may be seconds, minutes, or — if replication breaks — indefinitely behind. Reading from a replica without checking freshness can return data that appears current but is not.

**WAL (write-ahead log).** The append-only log that a Postgres-compatible database writes before it applies any change. It is the foundation of replication and point-in-time recovery.

**COPPA (Children's Online Privacy Protection Act).** US federal law that restricts collection and use of data from children under thirteen and imposes parental-consent requirements. For a research panel that includes minor participants, consent-flag corruption is a potential COPPA event, not merely a data quality issue.

**Upsert.** A database operation that inserts a record if it does not exist or updates it if it does, matched on a key. In the incident, upserts with stale data silently overwrote good records because the operation succeeded without error.

---

## Going deeper

The canonical text on blameless postmortems is John Allspaw's 2012 post "Blameless PostMortems and a Just Culture" (Etsy Engineering blog), which introduced the phrase to modern software operations. The underlying framework is Sidney Dekker's "Just Culture" from safety science — the same tradition that produced aviation's crew resource management reforms after the 1970s spate of controlled-flight-into-terrain accidents where the co-pilot had information the captain needed but was culturally unable to surface it.

For the Supabase-specific mechanics: point-in-time recovery in Postgres works through the WAL. Every write is recorded in the WAL before it is applied, which means you can replay the log forward from any backup to any point in time within the retention window. The practical limits are retention window length (typically seven to thirty days depending on plan) and the time required for replay — restoring to a point six hours before a failure takes longer than restoring to five minutes before. This is worth understanding because in a real incident, the question "how far back can we go?" has a concrete answer that your operations lead needs to be able to give.

For the COPPA dimension: the obligation is not just to fix the data. Depending on the nature of the exposure and the ages of affected participants, there may be a notification obligation. The postmortem should flag this for legal review explicitly, not assume the answer is "no notification needed." A postmortem that stays silent on compliance exposure is doing the operations owner a disservice.

Finally, a postmortem is only as useful as the action items it produces. The follow-on lesson (L09) will walk the durability ladder: why "add a checklist step" is weaker than "add a deployment gate" which is weaker than "make the bad deployment structurally impossible." The postmortem surfaces the contributing factors; the action items are what climb that ladder. Write them knowing that some will stay at "process" and some will become "impossible-by-design" — and that both are valid, as long as you're honest about which rung you're on.
