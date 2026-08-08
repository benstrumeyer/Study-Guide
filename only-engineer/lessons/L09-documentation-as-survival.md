# Documentation & Legibility as Survival

> When you are the only engineer, documentation is not housekeeping — it is the mechanism by which you stop being a single point of failure and start being a function the company can survive without you.

**Tier:** Advanced · **Lesson handle:** documentation

---

## Intuition

Here is the uncomfortable truth about being the only engineer: your knowledge is a liability as much as an asset. Everything you carry in your head and nowhere else is a hostage the company is holding without knowing it — and that you are holding without meaning to.

Documentation is how you discharge that liability. Not by writing exhaustively about everything, but by writing surgically about the right things.

There are two audiences for everything you write:

1. **Non-engineers (leadership, ops, sales)** — they need to trust that something coherent exists, that decisions were made deliberately, and that the system is not a black box only you can open.
2. **A future engineer (the next hire, a contractor, you-in-six-months)** — they need to be able to pick up the system and operate it without a two-week handoff from you.

Neither audience wants a thesis. They want a map.

---

## What's actually happening

When you skip documentation, a few slow disasters accumulate:

- **You become the runbook.** Every incident, every question, every "how does this work" routes to you personally. You cannot take a vacation. You cannot be sick. You become on-call for the entire mental model of the company's technology.
- **Decisions get re-litigated.** Without a record of why you made a choice, everyone assumes it was arbitrary. Leadership second-guesses you. A new hire undoes it. You spend time defending the past instead of building the future.
- **Onboarding takes months instead of weeks.** When you eventually hire someone — or when you leave — the handoff is painful and lossy. Knowledge evaporates.
- **You look like a black box.** Non-technical leadership cannot see the work. What they cannot see, they cannot trust. Invisible engineering creates anxiety that often surfaces as micromanagement or skepticism.

The flip side: good documentation is leverage. It makes you appear — and actually be — more senior. It signals that you are thinking beyond the moment. It is one of the clearest signals of staff-level behavior (see **L10: technical-standard**).

---

## The workflow (copy this)

### Step 1 — Audit what actually needs to exist

Before writing anything, map the gaps. Ask yourself three questions:

| Question | What it surfaces |
|---|---|
| What pages me at 2am? | Runbooks |
| What decisions will people question in 6 months? | Architecture Decision Records (ADRs) |
| What would a new engineer need to not break things on day one? | Onboarding doc |

That's it. Everything else is optional until those three categories are covered.

### Step 2 — Write in the moment of maximum knowledge

The best time to write a runbook is right after you resolve an incident. The best time to write an ADR is right after you make the decision. The best time to write an onboarding step is the first time you do the thing. Documentation written from memory two months later is thin and wrong.

Build the habit: **close the incident, write the runbook. Make the call, write the ADR.**

### Step 3 — Make it findable

Documentation that cannot be found does not exist. Pick one place. Notion, Confluence, a repo's `/docs` folder, a wiki — it does not matter which, it matters that there is only one. Put a pointer to it everywhere: README, Slack channel topic, engineering email footer.

### Step 4 — Write for the reader who will be stressed

Runbooks get read at 2am by someone who does not know the system. ADRs get read by someone who wants to reverse a decision. Onboarding docs get read by someone who does not know what they do not know yet.

Write for those conditions. Short sentences. Clear action steps. Explicit links. No assumed context.

### Step 5 — Treat documentation like code: minimum viable, then iterate

Do not wait until you have time to write the perfect doc. Write the stub. Fill in the parts you know. Leave explicit `TODO:` markers for what is missing. A 60% runbook that exists is infinitely better than a 100% runbook that is still in your head.

---

## Produce the artifact

### Artifact 1: Documentation Map

A single page that tells anyone where to find anything. Keep it to one screen.

```
# Engineering Documentation Map
Last updated: [date]

## Systems
- Architecture overview → [link]
- Infrastructure diagram → [link]
- Tech stack decisions → [link to ADR index]

## Operations
- On-call runbooks → [link]
- Deployment process → [link]
- Incident post-mortems → [link]

## Development
- Local setup guide → [link]
- Contribution process → [link]
- Environment variables reference → [link]

## Institutional
- Vendor contracts + renewals → [link]
- Security contacts + processes → [link]
- "How to operate without the engineer" → [link]
```

---

### Artifact 2: Runbook Template

Copy this for every system that has ever paged you.

```markdown
# Runbook: [System Name] — [Alert or Scenario Name]

**Last tested:** [date]
**Owner:** [your name]
**Escalation contact:** [who to call if this runbook fails]

## What is happening
[One paragraph. What does the symptom look like? What does the alert say?]

## Why it happens
[One paragraph. Cause without jargon.]

## How to confirm
- [ ] Check [X]: expected value is [Y]
- [ ] Check [X]: expected value is [Y]

## Steps to resolve
1. [Action] — expected result: [what you should see]
2. [Action] — expected result: [what you should see]
3. [Action] — expected result: [what you should see]

## If the above doesn't work
[Next escalation step. Who do you call? What vendor? What nuclear option?]

## How to verify resolution
- [ ] [Check that confirms the problem is gone]

## Notes / edge cases
[Anything that burned you before. Gotchas. Known flakiness.]
```

---

### Artifact 3: Onboarding Doc Skeleton (for the engineer who comes after you)

```markdown
# Engineering Onboarding: [Company Name]

## Welcome
[One paragraph on what the engineering function does and where it sits in the org.]

## Access checklist
- [ ] GitHub org
- [ ] AWS / GCP / Azure console
- [ ] Datadog / logging platform
- [ ] Production database (read-only first)
- [ ] Secrets manager
- [ ] Slack channels: [list]
- [ ] PagerDuty / alerting

## Architecture in 10 minutes
[Link to architecture diagram]
[3–5 bullets: what the main systems are and how they connect]

## Local development setup
[Link to setup guide — or the steps inline if they are short]

## The most important things to know before touching production
1. [Critical gotcha #1]
2. [Critical gotcha #2]
3. [How to deploy — link or steps]
4. [How to roll back — link or steps]

## Where things live
| Thing | Location |
|---|---|
| Source code | [repo link] |
| Infrastructure as code | [repo / folder] |
| Runbooks | [link] |
| ADRs | [link] |
| Vendor contacts | [link] |
| Monitoring dashboards | [link] |

## First week suggested focus
- Day 1–2: Read the architecture doc. Run the app locally.
- Day 3–4: Shadow an on-call rotation. Read the top 3 runbooks.
- Day 5: Make a small, safe change end-to-end.

## Who to ask when you're stuck
[This will be you, but list any external vendor support contacts, community forums, etc.]
```

---

## Pitfalls

**Writing docs no one can find.** Documentation scattered across five tools, personal notes, and a Google Doc from 2022 is worse than nothing — it creates false confidence. Pick one canonical home.

**Writing for yourself instead of the reader.** "Restart the ingestion service" is not a runbook step if the reader doesn't know where the ingestion service is, how to access it, or what "restart" means in your stack. Write as if the reader has never seen your system.

**Treating docs as a one-time project.** A docs sprint followed by two years of drift produces docs that actively mislead. Tie documentation updates to the work itself: incident closed = runbook updated, decision made = ADR written. Never let a doc rot past 12 months without a review pass.

**Over-documenting low-stakes things.** A wiki full of "how to add a column in Airtable" and "our Slack naming conventions" signals that documentation is a compliance ritual, not a practical tool. Stakeholders skim it looking for the real stuff and lose trust. Document what breaks, what was decided, and what someone new needs. Not everything.

**Using documentation as a substitute for fixing the system.** A five-page runbook for a process that should be automated is a warning sign, not a success. If you find yourself documenting something elaborate every quarter, the right fix is usually to eliminate the complexity (see **L08: leverage**). Document the current reality, but flag that the real answer is simplification.

**Promising more than you maintain.** If you tell leadership "we have complete runbooks for everything," they will believe you. Then when an incident hits a gap, the trust damage is significant. Be honest about coverage. A documentation map with explicit "TODO" entries is more trustworthy than a confident claim of completeness.

---

## Terms used

| Term | What it means here |
|---|---|
| **Runbook** | Step-by-step guide to handle a specific operational scenario — usually an alert, incident type, or manual process |
| **ADR (Architecture Decision Record)** | A short document capturing a technical decision: the context, the options considered, the choice made, and the reasoning. Originally from Michael Nygard. |
| **Bus factor** | The number of people who would need to be hit by a bus for a project to stall. As the only engineer, yours is 1. |
| **Onboarding doc** | The document that lets the next engineer become operational without a prolonged handoff from you |
| **Documentation map** | A single-page index of where all documentation lives — the "table of contents" for the engineering knowledge base |
| **Post-mortem** | A written retrospective after an incident: what happened, why, and what changes prevent recurrence |

---

## Going deeper

**Architecture Decision Records (ADRs)** — the original format from Michael Nygard's 2011 blog post "Documenting Architecture Decisions" is still the best starting point. Short, structured, immutable. Search for "Nygard ADR" and you'll find the canonical template in two minutes.

**"The Documentation System" (Divio / Daniele Procida)** — a widely-used framework that splits documentation into four types: tutorials, how-to guides, reference, and explanation. Useful for reasoning about what kind of doc belongs where, even if you don't adopt the full system.

**Google SRE Book, Chapter 8: "On-Call"** — the SRE book is freely available online. Chapter 8 and the surrounding operations chapters give a rigorous foundation for runbook thinking. The principles scale down to a team of one.

**"Staff Engineer: Leadership Beyond the Management Track" (Will Larson)** — the chapters on writing and communication are directly relevant to L09. Larson's framing of "visible work" maps cleanly to what this lesson calls legibility. If you have not read it, it pairs well with **L10: technical-standard**.
