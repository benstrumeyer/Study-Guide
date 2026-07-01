# Incident Response for Integrations — When the Silent Failure Surfaces — Rubric

## How to use this

Rate yourself 1–10 on each dimension, honestly. These dimensions map directly to the ten rungs of the guide; a score here tells you which lesson to work next. A 1–3 means the concept is fuzzy or the skill is missing. A 4–7 means you understand it but wouldn't execute cleanly under pressure. An 8–10 means you do it on autopilot and could teach it. Score what you actually do, not what you know exists.

---

## 1. Recognizing silent failures as incidents

**1–3 (low):** Treats "incident" as "a server is down"; assumes green dashboards mean healthy; would never flag a quietly-stopped webhook or a stale-data overwrite as an incident until a participant complains.

**8–10 (high):** Defines an integration incident as a data or connection divergence sized by impact and detectability; instinctively distinguishes loud from silent failures and treats the begin-to-detect gap as the core risk.

Moving up means expanding your mental model of "failure" beyond HTTP errors to include absence, drift, and silence — and internalizing that the scariest outage is the one nobody detects.

---

## 2. Running the triage loop and saying state out loud

**1–3 (low):** Freezes or dives head-down into the scariest dashboard; investigates silently for twenty minutes or thrashes through speculative fixes on participant records before sizing the situation.

**8–10 (high):** Runs acknowledge/assess/act on autopilot, answers the four assess questions first, posts a precise impact/scope/trend/next-step sentence, and escalates cleanly when that is the correct first action.

Moving up means making the triage loop a reflex and treating "say state out loud" as a non-optional step, not an interruption to real work.

---

## 3. Severity calibration and the PII floor

**1–3 (low):** Picks severity by how stressed they feel; over- or under-declares; ignores that PII or minor-data exposure should pin severity high; treats severity as a label applied afterward.

**8–10 (high):** Sizes severity by blast radius times impact times trend, floors PII/COPPA exposure to the top tier, treats declaration as an action that summons the right response, biases toward declare-high-and-downgrade, and re-grades openly when new information arrives.

Moving up means treating severity as a decision with consequences — not a vibe — and learning the one rule that overrides everything else: PII and minor data exposure are always top severity until proven otherwise.

---

## 4. Mitigate-first discipline and 'what changed?'

**1–3 (low):** Insists on understanding root cause before acting; debugs the broken connector while records keep corrupting; never considers rolling back the last change first.

**8–10 (high):** Mitigates before diagnosing using named levers (pause sync, rollback, flip flag, rotate token, fail over), reaches for "what changed?" first, and checks vendor-side changes too.

Moving up means accepting that stopping the bleeding takes precedence over understanding the wound, and building the "what changed?" reflex before any other investigation step.

---

## 5. Integration mitigation levers

**1–3 (low):** Knows only "restart the server"; cannot name concrete reversible actions for a sync job, webhook, token, or feature flag.

**8–10 (high):** Names five or more specific levers for a real integration and chooses the one that caps blast radius fastest — for example, pausing a corrupting sync job — before understanding the root cause.

Moving up means building a mental menu of named, reversible actions for each integration type so the right lever is reachable in the first two minutes of an incident.

---

## 6. Incident command and decision-making

**1–3 (low):** Lets a leaderless swarm make conflicting edits; the most senior person buries themselves in a debugger while no one holds the overall picture.

**8–10 (high):** Declares command cleanly, separates coordination from execution, keeps the incident commander out of the keyboard, and drives single-threaded decisions toward reducing impact.

Moving up means recognizing that coordination is its own job during an incident and that the most valuable thing a lead can do is hold the map while others dig.

---

## 7. Comms cadence and the internal/external split

**1–3 (low):** Goes dark for an hour while heroically fixing; dumps raw engineering panic into stakeholder updates or lets executive pings interrupt the fixers.

**8–10 (high):** Runs a war room as the single source of truth, keeps a predictable status cadence with a next-update time, and tunes external updates to the non-technical estate owner.

Moving up means treating communication as a parallel workstream with its own cadence — not something that happens when you feel like it — and learning to translate technical state into plain-English impact language.

---

## 8. Designing detection for silent failures

**1–3 (low):** Relies only on error alerts and HTTP health checks; has no way to notice a job that stopped running or a count that drifted; learns of corruption from participant complaints.

**8–10 (high):** Designs data-freshness, job-success/heartbeat (alert-on-absence), and reconciliation alerts; alerts on absence of expected good events; and calibrates thresholds to avoid ignored noise.

Moving up means shifting from "alert when something breaks loudly" to "alert when expected good things stop happening" — which is the only way to catch silent failures before they compound.

---

## 9. Timeline reconstruction and gap analysis

**1–3 (low):** Reconstructs from memory; collapses everything into one "the cause"; writes "should have noticed sooner"; never separates the three time gaps.

**8–10 (high):** Builds the timeline from named evidence, marks all six canonical moments, computes time-to-detect, time-to-mitigate, and time-to-resolve, reads which gap to invest in closing, and writes neutral "what was known then" language throughout.

Moving up means treating the timeline as a structured artifact with measurable gaps — not a narrative — and understanding that each gap points to a different category of investment.

---

## 10. Blamelessness and the system frame

**1–3 (low):** Asks "who messed up?"; names individuals as root causes; indulges hindsight and counterfactuals; produces a postmortem that makes people hide the next incident.

**8–10 (high):** Points analysis at conditions not individuals, catches "human error" and "should have known" language and reframes each into a fixable system question, and actively polices hindsight and counterfactual traps.

Moving up means internalizing that individuals act rationally given what they knew at the time, and that the postmortem's job is to make the system safer — not to assign blame.

---

## 11. Action items and the durability ladder

**1–3 (low):** Produces vague, ownerless items in a doc nobody reopens; fixes only this occurrence while leaving the failure class intact; floods thirty items in post-incident guilt.

**8–10 (high):** Writes specific, owned, prioritized, tracked items; places fixes on the manual/process/guardrail/design ladder and pushes up by recurrence risk; closes and verifies the loop.

Moving up means applying a durability lens to every action item — asking not just "does this fix the thing that broke?" but "does this make the whole class of failure harder to reach?"

---

## 12. Composing and defending the program

**1–3 (low):** Has ceremonies that do not connect to each other; cannot articulate thresholds or psychological safety; cannot explain to a non-technical leader why the program is worth its cost.

**8–10 (high):** Assembles a coherent learning system with clear thresholds and visible psychological safety, shows a measurable trend over time, and can deliver the plain-English defense that ends on the one sentence the estate owner must believe: "I won't make your integrations and your data my mess — I build for reliability, I change things safely, and when something breaks I own it and make it un-break-able."

Moving up means being able to zoom out from individual incidents to the program as a whole and articulate its value to someone who owns the vendor relationships, the PII, and the operational risk — not the servers.
