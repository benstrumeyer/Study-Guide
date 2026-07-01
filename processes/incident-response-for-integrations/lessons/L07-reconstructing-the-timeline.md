# Reconstructing the Timeline

> Build the factual spine from evidence not memory, then read the three gaps — time-to-detect, time-to-mitigate, time-to-resolve — to know exactly where to invest.

**Tier:** Advanced · **Lesson handle:** A completed incident timeline document with all load-bearing moments stamped, each gap computed and labeled, and at least one contributing-factor thread called out as a distinct annotation.

---

## Intuition

Imagine you're handed a jigsaw puzzle after the picture has already been glued down, except someone peeled off about a third of the pieces before you arrived. The puzzle is the incident. The peeled-off pieces are the hours nobody was watching. Your job isn't to reconstruct what *probably* happened — your job is to lay out only the pieces you can actually hold in your hand, mark the gaps honestly, and let the shape of those gaps tell you where the system failed.

Most incident timelines get written wrong. They get written from memory, in a conference room, an hour after the incident is declared resolved, while everyone is still adrenaline-tired. The person with the loudest voice fills in the fuzzy parts with a plausible story. The resulting document reads smoothly — cause led to effect, someone noticed, someone fixed it, the end. It's fiction. Not malicious fiction, just the brain's native tendency to construct narrative backward from outcome. The problem is that a fictional timeline produces fictional action items, which produce fictional confidence that you've fixed things.

The real timeline is grainier. There are long stretches where nothing is logged because nobody was looking. The "cause" you identify may be an accelerant, not the origin. The "fix" may have resolved the symptom while the underlying drift continued. Reconstructing the timeline from evidence forces all of that into the open — and the open is where it becomes useful.

For Interpret's glue estate — a set of SaaS tools wired together with REST calls, webhooks, sync jobs, and AI-generated connectors handling real human PII — the evidence trail is thinner than most engineers expect. Webhook delivery logs have 72-hour retention windows on some platforms. Sync-run histories get rotated. Chat messages get buried. The practice of *sourcing* the timeline, pulling evidence while it's still warm, is itself a perishable skill you need to exercise during the incident, not after it's closed.

---

## What's actually happening

### The anatomy of an integration incident across time

Every integration incident has the same basic shape, even if the specific content varies wildly.

First, there is a **divergence point** — the moment the data or the connection started drifting from reality. This is almost never the moment anyone noticed. In silent-failure incidents — the dangerous kind, covered in Rung 1 — the divergence point can be days or weeks before detection. A sync job starts skipping records silently. A webhook endpoint returns 200 but doesn't actually write the payload. A scheduled enrichment step starts consuming stale data. The system looks fine from the outside because nobody built instrumentation to look inside.

Second, there is **detection** — the moment someone or something established that something was wrong. This might be an alert (good), a confused research coordinator who found a GEG panel member's record in a broken state (less good), a vendor status page that a team member happened to check (worse), or a client complaint (the nightmare). Detection is the first moment shared knowledge exists.

Third, there is **declaration** — the moment the incident was formally named. This matters for accountability and for timestamping who was pulled in and when. In a well-run incident program, declaration happens quickly after detection. In the wild, there's often a period of "is this actually a problem?" hedging that adds dead time to the response.

Fourth, there are **key actions**: rollbacks attempted, connectors paused, vendor tickets opened, data pulls run, humans notified. Each one is a timestamped event with an owner.

Fifth, there is **mitigation** — the moment the blast radius stopped growing. The data wasn't necessarily clean yet, but nothing new was being corrupted. This is the moment the bleeding stopped.

Sixth, there is **resolution** — the moment the system was fully healthy again. For connectivity incidents, this might be an hour after mitigation. For data-corruption incidents, this might be days later, because you still have to identify and repair every affected record before you can declare the system trustworthy again.

### The three gaps and what they indict

Once you have those timestamps, you compute three durations:

**Time-to-detect (TTD)** is the span from divergence-began to detected. This gap indicts your *monitoring*. A large TTD — hours or days — means your system had no way of knowing it was broken. For silent failures in a glue estate, TTD is almost always the giant number. It's the gap Rung 6 (detection) exists to shrink. When you see a two-day TTD, the postmortem action item is almost always: add a data-freshness alert, or a reconciliation job, or a job-success heartbeat — something that would have surfaced the divergence in minutes.

**Time-to-mitigate (TTM)** is the span from detected (or declared) to mitigated — the moment you stopped the bleeding. This gap indicts your *tooling and process*. If TTM is large, it usually means one of: you had no rollback mechanism and had to build one under pressure; connector ownership was unclear so no one felt authorized to pause it; a vendor ticket took eight hours to get a human response; or the person with access wasn't reachable. These are all fixable things — runbooks, owner registries, break-glass credentials, escalation paths — which is what Rungs 4 and 5 are about.

**Time-to-resolve (TTR)** is the full span from divergence-began to fully healthy. For connectivity incidents this is close to TTD + TTM plus a little cleanup. For data-corruption incidents this number can be enormous — because every affected record needs to be found, assessed, and repaired, and depending on downstream fan-out (a corrupted panel member record touching incentive records, survey assignments, consent logs), that work can be painstaking. TTR is the number the operations leader actually lives. It's the number that determines how long the GEG panel data was in an untrustworthy state.

### Evidence sources and their shelf lives

Named evidence is the foundation. The rule is: if you can't point to a log entry, a timestamp in a table, a message in a thread, or a vendor event record, it goes in a "believed" annotation rather than a fact entry. Common sources in a glue estate:

- **Deploy logs** (your CI/CD platform, or your AI-coding-tool's deploy history): exact commit SHA, timestamp, who triggered it. Usually reliable up to 90 days.
- **Sync-run histories** (your ETL platform, cron logs, Supabase Edge Function invocation logs): show which runs completed, which were skipped, row counts if logged. Retention varies — pull these early.
- **Webhook delivery logs** (your SaaS source platform — CRM, survey tool, incentive platform): show each delivery attempt, response code, response body, timestamp. Often 72-hour to 30-day windows. Pull immediately.
- **Alert timestamps** (your monitoring tool, PagerDuty, Slack alert bot): exact moment the system noticed. Usually reliable and permanent.
- **Chat history** (Slack, Teams): shows when humans first mentioned the problem, who was in the conversation, what was said. Critical for establishing the human detection path.
- **Vendor status page history** (Statuspage.io, vendor-specific): shows when a third-party platform degraded or recovered. Use the archived incident reports, not your recollection.
- **Database row timestamps** (created_at, updated_at, synced_at columns in Supabase/Postgres): often the ground truth for when a record was last touched. A gap in synced_at values across a table is a divergence fingerprint.

The discipline is: for each entry in the timeline, annotate the source. "14:22 UTC — sync job last succeeded" should read "14:22 UTC — sync job last succeeded (source: ETL platform run history, screenshot captured 16:05 UTC)."

### Contributing factors as distinct threads

A single incident rarely has a single cause. It has a primary trigger (what changed immediately before divergence), plus contributing factors (conditions that made the trigger produce an incident rather than a non-event). These need to be recorded as distinct threads, not collapsed into a single causal narrative.

Example: the primary trigger is that a webhook signature validation was silently disabled during an AI-assisted refactor. The contributing factors might be: no automated test for the validation path; no alert on webhook delivery failures; the connector had no listed owner; the deploy happened on a Friday afternoon. Each contributing factor points to a different investment. Collapsing them into "the deploy broke the webhook" loses all of that.

Write each contributing factor as its own annotated thread in the timeline document, rather than weaving it into the main chronology. This makes them individually actionable in the postmortem.

### Neutral language at all costs

Every timeline entry must be written in "what was known at the time" language, not "what we now know to be true" language. The difference matters.

Wrong: "14:22 UTC — the broken sync job ran and corrupted panel member records."
Right: "14:22 UTC — sync job ran and reported success (source: run log). At this time, no failure was known. Post-incident analysis determined this run processed records against stale reference data (see Thread B: contributing factors)."

The second version doesn't assign blame and it doesn't smuggle in post-hoc knowledge. It records what the system did and what was observable at that moment. This is the foundation of a blameless postmortem culture — and it's also just more accurate, because the person operating the sync job genuinely did not know it was producing bad output.

---

## The workflow (copy this)

**Step 1: Pull evidence before it expires.**
Within the first hour of incident declaration, assign one person to pull and preserve: webhook delivery logs, sync-run histories, deploy logs for the last 7 days, any relevant DB row timestamps. Save screenshots and exports to a shared folder with capture timestamps.

**Step 2: Open the timeline document.**
Create a shared doc (a Notion page, a Confluence page, a GitHub issue — whatever your team can reach). Add a header with: Incident ID, date opened, severity, and a "sources preserved at" timestamp. Stub the six load-bearing moments: divergence-began, detected, declared, [key actions], mitigated, resolved.

**Step 3: Populate forward from evidence, not backward from outcome.**
Start at the oldest piece of evidence and work forward. Paste in log lines with timestamps. Annotate every entry with its source. Where there is no evidence, leave a blank span annotated "no evidence; [time range] is a gap."

**Step 4: Mark the six load-bearing moments.**
As entries accumulate, tag: DIVERGENCE-BEGAN (your best estimate, with confidence level), DETECTED, DECLARED, MITIGATED, RESOLVED. Tag key actions inline.

**Step 5: Compute and box the three gaps.**
Calculate TTD, TTM, TTR. Put them in a boxed summary at the top of the document. Write one sentence about what each gap indicts.

**Step 6: Extract contributing factors as threads.**
Read through the timeline and pull out systemic conditions that amplified the impact. Write each as a numbered thread: Thread A: [condition]. Thread B: [condition]. Link each back to the timeline entry it affected.

**Step 7: Lock the document.**
Once the incident is resolved and the document is reviewed by the incident commander and one other person, lock it. Subsequent analysis goes in the postmortem document, linked from this one. The timeline document is the factual record; it doesn't get revised with hindsight.

---

## Produce the artifact

A completed timeline document for a real or realistic incident in Interpret's glue estate. It must contain:

1. A header with Incident ID, severity, date, and "sources preserved at" timestamp.
2. A chronological entry list, each entry formatted as: `[UTC timestamp] — [what happened] (source: [named source])`. Gaps annotated explicitly.
3. The six load-bearing moments tagged inline.
4. A boxed summary of TTD, TTM, TTR with one-sentence indictments.
5. At least one contributing-factor thread, written separately from the main chronology.
6. All entries in neutral "what was known at the time" language.

The scenario can be: a GEG panel sync job that silently stopped updating consent timestamps for 48 hours before a research coordinator noticed a discrepancy.

---

## Pitfalls

**Writing from memory instead of evidence.** The moment you let someone say "I think the job failed around noon" without checking the run log, you've introduced drift into the timeline. Chase the log. If the log is gone, annotate it as "believed, unverified — retention window expired."

**Collapsing contributing factors into a single cause.** "The refactor broke the connector" is a conclusion, not a timeline. It hides the four systemic conditions that turned a refactor into an incident. Keep them as threads.

**Treating the first person who said something as the detection moment.** Detection is when the *system* established something was wrong — even if that was a human noticing a discrepancy. The question is: what was the earliest possible moment this could have been known? That's your TTD denominator.

**Using post-hoc knowledge in timeline entries.** If the person running the sync job didn't know it was broken, the timeline entry should reflect that. "Ran sync job" is the entry. "Ran sync job, which was producing corrupted output" is smuggled hindsight.

**Skipping the gap annotations.** An uninterrupted timeline narrative implies continuous observation. Mark the gaps explicitly. The blank spaces are where the real systemic investment lives.

**Writing the timeline after the postmortem.** The timeline should be open and filling up during the incident, not reconstructed afterward. Evidence expires. Memory degrades. The discipline is to preserve and log in real time, even if you're just dumping raw log lines that you'll format later.

---

## Terms used

**Divergence point.** The moment the integration started producing incorrect behavior or data — often not the moment it was detected. The gap between these two is time-to-detect.

**Load-bearing moments.** The six timestamps that define the structural shape of an incident: divergence-began, detected, declared, mitigated, resolved, and the key actions in between. Everything else in the timeline supports these.

**Time-to-detect (TTD).** Duration from divergence-began to detected. Indicts monitoring coverage. The dominant gap in silent-failure incidents.

**Time-to-mitigate (TTM).** Duration from detected (or declared) to the moment the blast radius stopped growing. Indicts tooling and process — rollback mechanisms, owner clarity, vendor responsiveness.

**Time-to-resolve (TTR).** Full span from divergence-began to fully healthy, including data repair. The number that reflects actual business impact duration.

**Contributing factor.** A systemic condition that amplified a trigger into an incident. Distinct from the primary trigger. Recorded as a separate thread so each can generate its own action item.

**Neutral language.** Timeline entries written in "what was known at the time" framing, not post-hoc attribution. Foundational to blameless postmortem culture and factual accuracy.

**Evidence source annotation.** The practice of tagging each timeline entry with the named log, screenshot, or record it was drawn from, plus the time that evidence was captured.

**Gap annotation.** Explicit notation of time ranges in the timeline for which no evidence exists. Prevents the false narrative of continuous observation.

---

## Going deeper

The three-gap model (TTD, TTM, TTR) is industry-standard in SRE practice and appears in Google's Site Reliability Engineering book under incident metrics. The framing of TTD as indicting monitoring and TTM as indicting tooling/process is a common practitioner heuristic — but apply it critically. TTM can also be large because the *decision* to mitigate was slow, not because the tools were absent, and those are different investments.

For PII-bearing estates like the GEG, TTR carries extra weight because resolution must include data verification, not just system restoration. A panel member's consent record that was corrupted for 48 hours may require individual-level audit before it can be trusted for research use. That work doesn't show up in uptime metrics; it shows up in researcher trust and compliance posture. When you're computing TTR for a data-corruption incident, the clock runs until records are verified, not until the connector is reconnected.

The practice of pulling evidence before it expires is underrated. On several SaaS platforms — especially webhook-heavy ones — delivery logs have 72-hour retention windows by default. If your incident runs over a weekend, those logs may be gone before your Monday postmortem. The habit of "preserve evidence immediately on declaration" is worth encoding in your incident runbook as a named step, not an assumption.

The language discipline — neutral, "what was known at the time" entries — is also where timeline construction connects to organizational culture. If engineers believe the timeline will be used to assign blame, they'll write it defensively: vague timestamps, passive voice, compressed narratives. If they believe it's a systemic learning tool, they'll write it precisely and honestly. The discipline of the language is itself a culture signal.

Finally: the timeline document and the postmortem document are siblings, not substitutes. The timeline is the factual record — locked, sourced, chronological. The postmortem is the analytical layer — what systemic conditions allowed this, what we're changing. Keeping them separate preserves the integrity of both. When someone asks three months later "what actually happened?", you hand them the timeline. When someone asks "what did we do about it?", you hand them the postmortem with its action items and owners.
