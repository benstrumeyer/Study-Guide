# Lesson 7 — Clinical Versus Non-Clinical Workflows

> **A shorter list and an empty list are different facts, and your code must never let them look the same.**

**Tier:** Advanced  ·  **Lesson handle:** Where the clinical boundary sits, why most Health Cloud work is legitimately administrative, and what changes when it is not.

---

## Intuition

Picture two people working in the same hospital building. One is a claims analyst in an office on the third floor, reconciling which insurance plan covers which procedure code before a patient's knee surgery is scheduled. The other is a nurse on the second floor, glancing at a medication list before administering a dose. Both of them are, in a loose sense, "working with health data." Both of them might be looking at screens built on the same Salesforce org, the same license, the same rebranded product. But if the claims analyst's screen has a bug and shows the wrong insurance plan, the fix is an apology email and a corrected batch job. If the nurse's screen has a bug and silently drops one row from an allergy list, someone can die.

This is the single fact that should organize how you think about almost everything in Health Cloud engineering: the platform is one product, but the *work* it supports splits into two categories with completely different failure physics. Most of the 40-plus data models this guide has walked through — Utilization Management, Benefits Verification, Provider Network Management, Health Insurance, Home Health, Patient Segmentation — are administrative healthcare. They are staffing, paying for, scheduling, and coordinating care, not delivering it. A smaller set of models — the Clinical Data Model from L03, health assessments feeding a care plan, anything a clinician reads at the bedside or the point of decision — is clinical. It informs a decision about a specific patient's body, right now.

Think of it like an airport. The vast majority of airport software is administrative: gate assignment, baggage routing, crew scheduling, boarding-pass validation, loyalty-point accrual. If the gate-assignment system glitches, passengers get annoyed and airlines eat a delay cost. Then there's air traffic control — a much smaller slice of "airport software" by object count, but the one slice where a stale read or a dropped update is a different category of event entirely. Nobody would build ATC with the same review process as the loyalty program, even though both are, technically, "airline software." The skill this lesson teaches is recognizing which building you're standing in before you write a line of code, because the building determines the review bar, not the ticket description.

---

## What's actually happening

### The sorting rule

Ask one question about any given ticket, field, or data model: **does this data or workflow inform a decision about what happens to a specific patient's body, right now or in the near-term clinical encounter?**

```mermaid
flowchart TD
    A["New requirement or ticket touches health data"] --> B{"Does it inform a decision<br/>about a specific patient's body,<br/>now or in the near-term encounter?"}
    B -- "No" --> C["Administrative healthcare"]
    B -- "Yes" --> D["Clinical"]
    B -- "Unclear" --> E["Treat as clinical<br/>until confirmed otherwise"]
    C --> F{"Is there a seam inside it<br/>(sync, score, display)<br/>a clinician relies on?"}
    F -- "No" --> G["Standard review, standard tests,<br/>normal release process"]
    F -- "Yes" --> H["Mixed model:<br/>admin build, clinical-grade seam"]
    D --> I{"Does it produce a recommendation,<br/>alert, or suggested action<br/>a clinician will act on?"}
    E --> I
    I -- "Yes" --> J["Clinical decision support:<br/>escalate to clinical-safety<br/>and regulatory owner before building"]
    I -- "No" --> K["Clinical display or data work:<br/>heavier review, three-state display rule,<br/>failure-mode test plan"]
    H --> K
```

If yes — it's clinical. A medication list a physician reads before prescribing. An allergy record a nurse checks before administering. A diagnostic summary a specialist reviews before ordering a follow-up test. A care observation feeding a treatment decision. These all gate an action taken on a person's body.

If no — it's administrative healthcare, even though the subject matter is unmistakably "health." Whether a claim is payable. Whether a provider is in-network. Whether a prior authorization has been submitted and is pending. Whether an enrollee is eligible for a wellness program. Whether a facility's contract renews next quarter. Whether a patient's fitness-tracker step count synced into a remote monitoring dashboard for a population-health report. None of this determines what a clinician does to a body in the next ten minutes. It determines whether care gets paid for, staffed, scheduled, tracked, or reported.

Apply the rule to the model families now, because seeing it laid out removes the ambiguity that causes engineers to either over-engineer trivial admin screens or, worse, under-engineer something that quietly touches a clinical decision.

**Clearly administrative** (confirmed model names from the Health Cloud domain layer):

- **Utilization Management** — whether a requested service is authorized under a health plan's rules before or after it happens. This decides money and process, not treatment.
- **Benefits Verification** and **Pharmacy Benefits Verification** — whether a plan covers a service or a drug, and at what cost-share. Insurance mechanics.
- **Coverage Requirement Discovery** — figuring out what a payer requires before a claim or authorization will be accepted. Paperwork logistics.
- **Provider Network Management** and **Provider Relationship Management** — which providers are contracted, credentialed, and in-network. Business-relationship data.
- **Health Insurance** — plan design, coverage structures, member enrollment in a plan. Insurance product data.
- **Social Determinants** — housing, food access, transportation barriers that correlate with health outcomes but are not, themselves, a bedside decision input in the immediate sense.
- **Patient Segmentation** — grouping populations for outreach, program targeting, or risk stratification at a population level, not an individual encounter.
- **Home Health** — scheduling and coordinating in-home visits and services; an operations and logistics model layered on top of care delivery, not the delivery itself.
- **Disease Surveillance** — aggregate, population-level tracking for public-health reporting, not an individual bedside decision.
- **Crisis Support Center Management** — staffing, routing, and operating a crisis line or center; the operational shell around crisis response, not the clinical judgment made during a call.
- **Financial Assistance Program** — whether a patient qualifies for subsidized or free care. A financial-eligibility workflow.
- **Intelligent Document Automation** — extracting structured data out of unstructured documents (referrals, faxes, forms). A document-processing utility that happens to sit in a health org.
- **Electronic Signatures** — capturing consent or authorization signatures. A compliance mechanism, not a clinical input.

**Mixed — administrative in ownership, but with a clinical tripwire inside them:**

- **Remote Monitoring and Device Registration** — registering a glucose monitor or a wearable and ingesting its readings is, on its face, a data-pipeline problem: device identity, reading cadence, sync status. But if that data stream is what a clinician is relying on to catch a dangerous trend (a diabetic patient's glucose spiking, a cardiac patient's irregular rhythm readings), the *ingestion pipeline's reliability* becomes clinical-adjacent even though the object model itself is administrative. The rule here: the data model is admin, but a failed or delayed sync must be escalated and reviewed like a clinical incident, not logged and forgotten like a batch-job hiccup.
- **Health Assessments** — a screening questionnaire (depression screening, fall-risk assessment, social-needs screening) looks like a form-builder problem: questions, response options, scoring. But the *output* of an assessment — a risk score, a flag — is frequently read by a clinician to make an immediate decision (does this patient need same-day intervention?). The form-authoring and administration side is administrative engineering; the score calculation and its display to a clinician is clinical-weight work and needs the corresponding review.

Notice the shape of the mixed category: it's never "this whole model is sort of clinical." It's "this model is administrative, but one seam inside it — a sync, a score, a display — feeds a clinical decision, and that seam needs to be treated differently than the rest of the model." Learning to spot the seam, not just the model name, is the actual skill.

```mermaid
flowchart LR
    subgraph CLIN["Clinical"]
        C1["Clinical Data Model<br/>(encounters, conditions,<br/>medications, allergies)"]
        C2["Care observations feeding<br/>an active treatment decision"]
    end
    subgraph MIX["Mixed — admin model, clinical seam"]
        M1["Remote Monitoring and<br/>Device Registration"]
        M2["Health Assessments"]
    end
    subgraph ADMIN["Administrative healthcare"]
        A1["Utilization Management"]
        A2["Benefits Verification /<br/>Pharmacy Benefits Verification"]
        A3["Coverage Requirement Discovery"]
        A4["Provider Network /<br/>Provider Relationship Management"]
        A5["Health Insurance"]
        A6["Social Determinants"]
        A7["Patient Segmentation"]
        A8["Home Health"]
        A9["Disease Surveillance"]
        A10["Crisis Support Center Management"]
        A11["Financial Assistance Program"]
        A12["Intelligent Document Automation"]
        A13["Electronic Signatures"]
    end
```

### Why the distinction changes the engineering bar

It would be tempting to treat this as a labeling exercise — tag the ticket "clinical" or "admin" and move on. That's not the point. The label determines four concrete things that change how you build.

**Failure mode.** In an administrative workflow, a bug produces an operational cost: a claim gets kicked back and resubmitted, a report is late, a provider directory shows a stale phone number for a week. Annoying, sometimes expensive, always recoverable. In a clinical workflow, a bug can produce direct patient harm: a clinician acts on data that was wrong, missing, or stale, and there may be no second chance to catch it before an irreversible action happens. The failure mode isn't "we'll fix it in the next sprint" — it's "someone downstream already acted on it."

**Review process.** Administrative code gets the review process any well-run engineering org already has: a peer review, standard test coverage, normal release cadence. Clinical-adjacent code needs a heavier bar — the kind of scrutiny this guide can gesture at but not fully specify, because clinical software governance (who signs off, what documentation is required, what regulatory framework applies) is a discipline of its own. The engineering signal to internalize is: if you find yourself writing code that touches a clinical data model, or that decides what a clinician sees on the Enhanced Health Timeline or Patient Card, escalate the review requirement rather than assuming your normal PR process is sufficient. That's a decision for the people who own clinical-safety review, not something an individual engineer should quietly decide is "probably fine."

**Testing depth.** An admin feature gets tested the way any CRUD feature gets tested: happy path, common edge cases, maybe a load test if volume matters. A clinical-adjacent feature needs tests that specifically probe the failure modes that matter to safety: what happens when the upstream EHR sync fails partway through? What happens when a record has a null where a value is expected — does the UI show "none" or does it show nothing, and can a reader tell the difference? What happens under a race condition where two updates land close together — does the reader see a torn, half-updated state? These aren't hypothetical edge cases you might get to eventually; they are the actual test plan.

**Display rules.** This is the one to internalize hardest, because it's the rule most likely to be silently violated by a well-intentioned engineer trying to keep a UI clean.

### The display rule, in full

Consider the allergy list on a patient's chart. There are three possible states that list can be in, and a clinician needs to be able to tell them apart at a glance, every single time:

1. **The patient has no known allergies**, and the system successfully confirmed this — a clinician documented "no known allergies" or the data pipeline successfully queried the source and got back an empty, valid result.
2. **The system does not know** whether the patient has allergies, because no one has ever asked, or the relevant data hasn't been captured yet.
3. **The system tried to find out and failed** — a sync from the EHR errored, timed out, or returned a partial result, and the list you're looking at is unreliable.

An engineer who is not thinking carefully will render all three of these as an empty list, or as a list with fewer items than it should have. That is the single most dangerous UI decision available in this entire domain. "No known allergies" is a *clinical fact*, actively asserted. An empty list because nobody asked is an *absence of information*. An empty or short list because a sync failed is a *system error masquerading as clinical information*. Collapsing any two of these three into the same visual state means a clinician reading that screen cannot tell "this patient is safe from allergens A and B" from "I have no idea, don't rely on this" from "this dropped a row and doesn't know it." All three render identically as a shorter list, and a shorter list is the most dangerous possible output of a broken sync, because it looks correct.

The engineering discipline this demands is not exotic — it just has to be applied without exception on anything clinical-adjacent:

- **Model "known-empty" distinctly from "unknown."** If your data model doesn't already have a way to represent "we asked and there is nothing," you need one before you ship a clinical display. A `null`/absent record and an explicit "confirmed none" record are different facts and need different storage, not just different UI copy layered on top of the same missing row.
- **A failed or partial sync must announce itself, loudly, in the UI the clinician is looking at** — not just in a log a platform engineer might notice hours later. "Medication data last synced 3 days ago — sync failed on last attempt" sitting directly on the timeline component is the bar. A silently stale or silently truncated list is not an acceptable degradation; it's a hazard that looks like a working feature.
- **Never let a partial result render as if it were complete.** If a query against `ClinicalEncounter`, `AllergyIntolerance`, `MedicationStatement`, or any other clinical object times out after returning some rows, the UI must show that it timed out — not just the rows it got. A component that "gracefully degrades" by quietly showing fewer records than exist is not graceful. It's silently lying to a clinician.
- **Distinguish "loading" from "empty" from "error" as three separate, visually distinct states everywhere on a clinical surface**, the same discipline any well-built application applies to network calls — except here the cost of collapsing those three states isn't a confused user, it's a clinician making a decision on bad information without knowing it's bad.

This rule is why the mixed category above — Remote Monitoring, Health Assessments — earns extra scrutiny even though its object models are administrative. A device-sync pipeline that silently drops readings is an admin bug everywhere else in the org. On a component a clinician is reading to catch a dangerous trend, the same silent drop is a clinical safety bug wearing an admin data model's clothes.

### Clinical decision support is a category you escalate, not a category you build alone

There's a more specific case inside the clinical bucket worth naming precisely: clinical decision support, or CDS. This is software that actively surfaces a recommendation, alert, or suggested action to a clinician in the moment of care — not just displaying a chart, but nudging a decision. **HL7 CDS Hooks 2.0** is a supported standard in the Health Cloud integration surface, and one of the documented MuleSoft Direct integration apps is built specifically around EMR workflow integration using clinical decision support hooks. That confirms the pattern exists and is a real integration point, not a hypothetical.

```mermaid
sequenceDiagram
    participant EHR as EHR workflow
    participant Hooks as CDS Hooks service
    participant Rules as Decision support rules
    participant Clinician as Clinician

    EHR->>Hooks: Patient context reaches a decision point, trigger fired
    Hooks->>Rules: Evaluate patient data against configured rules
    Rules-->>Hooks: Suggested card, alert, or recommended action
    Hooks-->>EHR: Return decision support response
    EHR->>Clinician: Display recommendation inline in the workflow
    Clinician->>Clinician: Reviews, accepts, overrides, or dismisses
    Note over Rules,Clinician: This path carries regulatory weight,<br/>escalate design and build to clinical-safety<br/>and regulatory owners, do not build solo
```

What this guide will not do is teach you the rules for building CDS logic yourself, because that's not an engineering-judgment call — it's a domain with its own regulatory weight (software-as-a-medical-device considerations, clinical validation requirements, liability questions) that belongs to `healthcare-telehealth-engineering` and to the clinical and regulatory stakeholders in an actual organization, not to an individual engineer's discretion. The engineering-relevant takeaway is narrower and more actionable: if a ticket asks you to build something that evaluates patient data and produces a recommendation, alert, or suggested action that a clinician will act on, that is not a normal feature ticket. It is a request that needs to be routed to whoever owns clinical-safety and regulatory review before a single line of logic gets written, the same way a payments feature gets routed to whoever owns PCI compliance before an engineer starts moving money. Recognizing that a ticket has crossed into CDS territory — and stopping to escalate rather than shipping a plausible-looking first draft — is the actual skill being taught here.

---

## The workflow (copy this)

Use this each time a ticket, story, or data model touches anything with "health," "care," "clinical," or "patient" in its name and you're not sure which bucket it's in.

**Step 1 — Ask the sorting question directly.**
Does this data or workflow inform a decision about what happens to a specific patient's body, right now or in the near-term clinical encounter? Write the answer down as one sentence before writing any code. If you can't answer confidently, treat it as clinical until someone who owns clinical-safety review tells you otherwise — the cost of over-caution here is a slower ticket; the cost of under-caution is a patient-safety incident.

**Step 2 — Identify the family and check for a mixed seam.**
Which of the confirmed model families does this belong to? If it's clearly one of the administrative families (Utilization Management, Benefits Verification, Provider Network Management, etc.), confirm there's no clinical seam hiding inside it — a sync feeding a clinical display, a score a clinician reads, a data feed a decision depends on.

**Step 3 — If administrative, build it like any well-engineered admin feature.**
Normal review, normal test depth, normal release process. Don't gold-plate an eligibility-rule screen with clinical-grade paranoia it doesn't need — that's wasted engineering effort that could go toward the features that actually carry that risk.

**Step 4 — If clinical or mixed, raise the bar explicitly before writing code.**
Flag the ticket for the heavier review process your organization has for clinical-adjacent work. Don't assume your normal PR reviewer is equipped or authorized to be the safety check — ask.

**Step 5 — Design the three-state display before touching a component.**
For every list, field, or summary a clinician will read: sketch what "confirmed empty," "unknown/never asked," and "error/stale/partial" each look like, and confirm they are visually and textually distinguishable. If your data model can't currently represent all three states, that's a data-model gap to raise, not a UI problem to paper over.

**Step 6 — Write tests for the failure states, not just the happy path.**
A partial sync. A timeout mid-query. A null where data is expected. A stale-data threshold being crossed. These are the actual test plan for clinical-adjacent code, not an afterthought appended to CRUD tests.

**Step 7 — If the ticket asks for a recommendation, alert, or suggested action a clinician will act on, stop and escalate.**
That's CDS territory. Route it to whoever owns clinical-safety and regulatory review in your organization before writing logic. This is not a call an individual engineer makes alone.

**Step 8 — Document which bucket you decided on, and why, in the ticket or PR.**
Future engineers touching this code — including you in six months — need to know it was deliberately classified, not accidentally left under-reviewed.

---

## Produce the artifact

The artifact for this lesson is a one-page triage memo for a specific feature request. Use a real or plausible ticket from your own work, or one of the model families above, and fill this out completely.

```
## CLINICAL/ADMINISTRATIVE TRIAGE MEMO

### 1. THE TICKET
[One or two sentences describing what's being asked for.]

### 2. THE SORTING QUESTION
Does this inform a decision about what happens to a specific patient's
body, right now or in the near-term clinical encounter?
Answer: [Yes / No / Unclear — escalate]
Reasoning: [One or two sentences.]

### 3. MODEL FAMILY
Which confirmed Health Cloud data-model family does this sit in?
[e.g. Remote Monitoring and Device Registration]
Classification: [Administrative / Clinical / Mixed]
If Mixed — name the specific seam that carries clinical weight:
[e.g. "the sync pipeline feeding the glucose-trend chart a clinician reads"]

### 4. REVIEW BAR
[ ] Standard peer review is sufficient
[ ] Requires clinical-safety/regulatory review before merge — routed to: ______

### 5. THREE-STATE DISPLAY CHECK (skip if purely administrative, no UI read by a clinician)
| State | What it means | How it's shown |
|-------|---------------|-----------------|
| Confirmed empty | [e.g. "no known allergies" documented] | |
| Unknown | [e.g. never asked / no data captured] | |
| Error/partial/stale | [e.g. last sync failed, data may be incomplete] | |

Can a clinician tell these three apart at a glance on this screen?
[Yes / No — if No, this is not ready to ship]

### 6. TEST PLAN — FAILURE STATES
- [ ] Partial/timed-out query renders as "incomplete," not as a shorter valid list
- [ ] Null/never-captured renders as "unknown," not as false-negative "none"
- [ ] Stale-data threshold is surfaced to the reader, not just logged
- [ ] Concurrent-update race does not produce a torn/half-updated read

### 7. CDS CHECK
Does this produce a recommendation, alert, or suggested action a
clinician will act on?
[Yes — STOP, escalate to clinical-safety/regulatory owner before building /
 No — proceed]

### 8. DECISION RECORD
Classified as: [Administrative / Clinical / Mixed]
By: [name]  Date: [date]
Reasoning summary: [two or three sentences, quotable in the PR]
```

---

## Pitfalls

**Pitfall 1: Treating "has the word health in it" as the sorting criterion**
The tell: an engineer assumes every ticket in a Health Cloud org needs the heavy review process, or conversely assumes nothing does because "it's just Salesforce." Both are wrong, and the first wastes engineering capacity on genuinely low-risk work while the second is how real risk slips through.
Fix: Always apply the actual sorting question — does it inform a bedside decision, right now — not the presence of health-flavored vocabulary in the object or ticket name.

**Pitfall 2: Collapsing "confirmed none" and "never asked" into one empty state**
The tell: a list component renders identically whether the underlying query returned zero rows because nothing was ever recorded, or because a clinician explicitly documented "no known allergies." A reviewer has to go dig in the data to find out which one it is.
Fix: Model and display these as genuinely distinct states, per the three-state display rule above. If the data model itself can't distinguish them, that's the actual bug to fix, not the UI.

**Pitfall 3: A failed sync degrading silently into a shorter, plausible-looking list**
The tell: a medication list, allergy list, or observation feed has fewer entries than it should after an upstream sync error, but nothing on screen indicates that. It looks like a complete, current list.
Fix: Every clinical-adjacent data feed needs an explicit, visible sync-health indicator on the same surface the clinician reads — last-successful-sync time, and a loud failure state if the last attempt didn't complete cleanly. A shorter list must never be indistinguishable from a complete one.

**Pitfall 4: Building a "helpful" scoring or alerting feature without recognizing it's CDS**
The tell: a well-meaning engineer notices a pattern in the data (a risk score trending up, a threshold being crossed) and adds a banner or notification suggesting the clinician take a specific action, shipped as a normal feature with normal review.
Fix: Any code that evaluates patient data and produces a recommendation or suggested action for a clinician is CDS territory the moment it does that, regardless of how small or well-intentioned it started. Escalate before building, every time — this is not a judgment call an individual engineer makes solo.

**Pitfall 5: Applying clinical-grade paranoia to genuinely administrative work**
The tell: a benefits-verification screen or a provider-directory admin panel gets the same heavyweight review process, exhaustive failure-state testing, and escalation gating as a medication list, slowing down low-risk work for no safety benefit.
Fix: Apply the sorting question honestly in both directions. Administrative healthcare work deserves solid, professional engineering — it does not need the clinical-safety review bar, and over-applying it burns capacity you'll want for the work that actually carries that risk.

---

## Terms used

- **Clinical workflow** — a process where data directly informs a decision about what happens to a specific patient's body, at or near the point of care.
- **Administrative healthcare workflow** — a process that supports the business of delivering care (paying for it, staffing it, scheduling it, tracking it, reporting on it) without itself being a bedside decision input.
- **Mixed model** — a data-model family that is administrative in ownership but contains a specific seam (a sync, a score, a display) that carries clinical weight and needs the corresponding review.
- **Clinical decision support (CDS)** — software that surfaces a recommendation, alert, or suggested action to a clinician in the moment of care; a regulatory-weight category to escalate, not a category to build unilaterally.
- **CDS Hooks** — a supported HL7 standard (version 2.0 confirmed in the Health Cloud integration surface) for triggering clinical-decision-support calls from within an EHR or clinical workflow.
- **The three-state display rule** — the requirement that "confirmed empty," "unknown," and "error/partial/stale" render as visually and textually distinct states everywhere a clinician reads data, because collapsing them turns a system failure into a false clinical fact.
- **Silent degradation** — a failure mode where a partial or failed data fetch renders as a shorter, plausible-looking result instead of announcing that something went wrong; the most dangerous UI failure in a clinical context because it looks correct.
- **Sync-health indicator** — an explicit, visible marker of when a data feed last succeeded and whether its last attempt failed, placed directly on the surface a clinician is reading rather than buried in a log.

---

## Going deeper

**Read:**
- Review the Care Program Management and Clinical Data Model lessons in this guide (L03, L04) side by side and re-sort every object named there using the sorting question in this lesson — confirm for yourself which objects are administrative scaffolding (enrollment, eligibility, program structure) versus clinical substance (encounters, conditions, medications, observations).
- Read `healthcare-telehealth-engineering` for the regulatory grounding this lesson deliberately defers — HIPAA posture, software-as-a-medical-device boundaries, and where clinical decision support sits under current regulatory frameworks.

**Practice:**
- Take the full list of 40-plus data-model names from L01/L03/L04 of this guide and sort every single one into Administrative, Clinical, or Mixed using the sorting question, without looking at the grouping given in this lesson first. Compare your list against this lesson's grouping and interrogate every disagreement — most of the learning is in figuring out *why* you sorted something differently.
- Pick any list-style UI component you've built in the past (in any domain, not necessarily health) and audit it against the three-state display rule: does it currently distinguish "confirmed empty" from "unknown" from "error"? If not, sketch what it would take to fix.

**Bridge to Lesson 8 — Consent, PHI, and How the Sharing Model Expresses Care Relationships:**
This lesson drew the line between clinical and administrative work and set the display and review bar that clinical-adjacent code has to meet. Lesson 8 picks up the next layer of that same discipline: who is even allowed to see the data in the first place. Care-team-based sharing, the platform Consent Data Model, and the honest limits of what Salesforce enforces automatically versus what your team must configure and code — all of it sits on top of the clinical/administrative boundary this lesson taught you to recognize.
