# Incident Command and Comms

> One decision-maker who coordinates but doesn't fix, one source of truth, and a steady status cadence — because silence reads as incompetence even when the team is working flat-out.

**Tier:** Intermediate · **Lesson handle:** A filled-out Incident Command card (IC name, roles assigned, war-room link, internal timeline doc, first external status post) posted within ten minutes of declaring the incident.

---

## Intuition

Picture a kitchen fire at a restaurant. The head chef does not grab the extinguisher — she calls "Fire!" to assign roles, steps back to watch the whole room, and keeps the dining room calm with a brief "we're handling a small issue, your dinner is coming." The line cook with the extinguisher does the fixing. The maître d' manages the guests. The chef manages them both. The moment she picks up the extinguisher, she stops seeing the room. A waiter tries to help from the left. A busser tries to help from the right. Two people hit the same spot. The fire spreads anyway, because the people fighting it have no one watching the whole picture.

That is exactly what happens when an integration incident surfaces in a glue estate like Interpret's. The incentives platform stops syncing participant records. Three people jump into the Supabase console simultaneously. One rolls back a bad record while another is reading it for diagnosis. The third re-triggers a webhook that has already fired twice. Nobody is watching whether the CRM is also affected. No one has told the research director that the survey cohort may be compromised. The team is working hard and making things worse. The Incident Commander role exists to prevent this. The IC coordinates. The IC does not fix. Those are incompatible jobs.

---

## What's actually happening

**The Incident Commander role.** The IC holds the live state of the incident: what is confirmed broken, what is actively being investigated, what has been tried and ruled out, and what the next decision point is. She makes calls when the team is stuck — "we are rolling back now, not in ten minutes" — and owns the communication channel outward. Critically, she is not in the database, not editing webhook configs, not writing SQL. The moment she opens a terminal, she goes blind to everything else.

In a small team — which describes most SaaS-glue shops — one person can wear the IC hat and also be the senior technical voice. That is fine. What is not fine is letting the IC disappear into execution. If she starts fixing, someone else must pick up coordination explicitly, out loud, acknowledged by the room. Otherwise you have no IC, you just have two people fixing in parallel with no one watching the seams.

**Scaling roles to incident size.** A severity-3 incident (one integration misbehaving, limited blast radius, no PII exposure) might have the IC and a single ops/tech lead who executes. They share a Slack thread. One person types status updates, the other drives the fix. That is the full structure. A severity-1 incident — the kind where participant PII may be exposed across multiple SaaS tools, COPPA concerns are live, and the operations director is getting calls — needs explicit role separation: the IC holds the room, the tech lead owns the execution track, the comms lead owns every external update (vendor contacts, the operations director, any legal notification chain), and a scribe keeps a running timeline in the war-room doc. Four roles, possibly worn by two or three people with clear hat assignments. Large incidents do not need more people — they need clearer lanes.

**Single-threaded decision-making.** Committees are slow. In an incident, slow is the enemy. The IC has decision authority. She can be wrong. Being wrong quickly and correcting is almost always faster than being right slowly. When the team argues about whether to roll back or patch forward for eight minutes, eight minutes of bad data have moved through the pipeline. The IC breaks ties. She says "we roll back, we can patch forward in post if rollback was wrong." She may be overruled later in the postmortem. That is fine. The postmortem is the right venue for that conversation; the war room is not.

**The war room as single source of truth.** The war room is wherever the incident lives in real time — a pinned Slack channel, a live Google Doc, a shared Notion incident page. Whatever it is, it is one place. The rule is: if it is not in the war room, it did not happen. Decisions made in a side DM that never reach the war room will be invisible to the scribe, invisible to anyone who joins mid-incident, and invisible to the postmortem. The IC enforces this by repeating every decision into the war room herself, out loud, in writing. "Decided at 14:32: rolling back the incentives webhook handler to the prior deploy. Tech lead executing now."

**The internal vs. external line.** Inside the war room, the team uses technical language. "The Supabase row-level security policy change from this morning broke the webhook consumer's read access to the participant_profiles table. Re-applying the prior policy now." That sentence belongs in the internal timeline. It does not belong in an update to the operations director. The operations director owns the vendor relationship, the participant PII, and the business impact. She needs: what is broken in plain terms, who is affected, what you are doing about it, and when she will hear from you next. "The connection between our survey platform and our incentives system is not updating participant records correctly since approximately 11 AM. No participant data has been exposed externally. We are actively rolling back a configuration change made this morning and expect to confirm resolution by 2 PM. Next update at 1:30 PM." That is the external update. The operations director can forward it. She can call a vendor with it. She does not need to know what a row-level security policy is.

**The status cadence kills the flood.** The most expensive thing that happens during an incident is not the incident — it is the flood of "any update?" messages from stakeholders who have heard nothing for forty minutes. Each one is an interruption that pulls the IC out of coordination. The fix is a predictable cadence announced at the start: "I will post an update to this channel every thirty minutes until resolution, or sooner if the situation changes." Stakeholders who know an update is coming at 1:30 PM do not DM at 1:20 PM. The cadence must include four things: current impact, when the impact started, what you are actively doing right now, and when the next update will arrive. Omit any one of these and the flood returns.

**Tuning for the operations leader.** The operations director at Interpret is not a software engineer. She is accountable for the vendor estate, the participant PII, compliance obligations under COPPA and applicable privacy regulations, and the trust of the research teams who depend on these integrations. Her fear is not downtime — it is silent failures and data exposure she did not know about until a vendor called or a participant complained. Every external communication should answer her implicit questions: Do I need to call a vendor right now? Is participant data at risk? Has anything been exposed externally? Do I need to loop in legal or compliance? If the answer to all of these is no, say so explicitly. "No participant data has been exposed externally, and no vendor notification is required at this time" is not reassuring fluff — it is the specific assurance she is listening for.

---

## The workflow (copy this)

**Within the first ten minutes of declaring an incident:**

1. Name the IC out loud, in the war-room channel. "I am IC on this incident."
2. Assign roles. Small incident: "Sarah, you are executing the rollback. I am holding comms and timeline." Large incident: name each role and who holds it.
3. Post the war-room link in every relevant Slack channel. "All incident coordination is in #incident-2026-06-20. Go there for updates."
4. Post the first external status update. Use the four-part format: impact, start time, action, next update time.
5. Announce the cadence. "Updates every 30 minutes in #ops-status."

**During the incident:**

6. Every decision goes into the war room with a timestamp before execution. "14:32 — rolling back webhook handler."
7. The IC does not open terminals. If she must, she hands off IC explicitly. "Ben, you are IC. I am going into execution mode for the next ten minutes."
8. The scribe (or the IC herself in a small incident) appends to a running timeline document with timestamps.
9. Status updates go out on cadence even if there is nothing new. "14:30 update: rollback is in progress, no change to impact scope. Next update 15:00."

**At resolution:**

10. Declare resolution out loud in the war room with a timestamp. "15:07 — sync confirmed healthy, participant records current. Incident resolved."
11. Send the resolution external update. Name the resolution time, confirm no data was exposed, and state when to expect a postmortem summary.
12. Freeze the war-room doc. It is now the evidence base for the postmortem.

---

## Produce the artifact

Create an Incident Command card — a short-form document you fill out and post to the war room within ten minutes of declaring the incident. It contains:

- **IC:** [name]
- **Tech lead / executor:** [name]
- **Comms lead:** [name or "IC wearing this hat"]
- **Scribe:** [name or "IC wearing this hat"]
- **War room:** [link to the live incident doc or pinned Slack thread]
- **First external status post:** [paste the four-part update here after posting it]
- **Cadence declared:** [e.g., "updates every 30 minutes in #ops-status"]
- **Severity declared:** [from the severity framework in L03]

You can template this in Notion, a Slack canvas, or a Google Doc. The artifact is not complete until the first external status post text is pasted into it and the cadence is announced. The card is what you would hand a colleague who joins the incident ten minutes in. They should be able to read it in thirty seconds and know exactly who is doing what and where to look.

---

## Pitfalls

**The IC picks up a keyboard.** This is the most common failure. The IC sees a path to the fix and cannot resist. The coordination collapses instantly. Nobody is watching the blast radius expand. Nobody is updating stakeholders. Other responders start freelancing because there is no coordinator. Discipline here is hard because senior people are usually the IC precisely because they know how to fix things. The practice is: keep your hands visible. If you catch yourself opening a console, pause and either hand off IC explicitly or close the console.

**The war room fractures into side channels.** Someone DMs a fix idea to the tech lead. Someone else starts a separate thread for "just the data team." Decisions happen in those side channels and never surface in the main war room. The timeline is now incomplete. The IC does not know about the fix attempt in the side channel when she is telling stakeholders what is being tried. Enforce the single-channel rule at the start and repeat it when you see it breaking.

**The external update uses technical language.** "We are reapplying the prior Supabase RLS policy to restore webhook consumer read access" is accurate and meaningless to the operations director. Worse, it raises questions she cannot answer without asking you. Translate every external update. "We are undoing a configuration change from this morning that disrupted the sync between our survey platform and incentives system" is the same information, usable by someone non-technical.

**The cadence slips.** The 30-minute update is fifteen minutes late because the IC was in execution. Stakeholders who trusted the cadence now do not know whether the silence means the team is heads-down or the situation has gotten worse. Late updates destroy the trust that cadence builds. If the IC cannot write the update, the comms lead does. If there is no comms lead, the cadence is the IC's first priority over execution.

**Resolution is declared but not communicated.** The team fixes the issue and moves on. The operations director hears about the resolution the next morning. She spent the intervening hours uncertain whether she needed to make vendor calls. Always send an explicit resolution update with a timestamp and a confirmation that no external action is required.

**Hats are ambiguous on mid-size incidents.** A three-person team on a severity-2 incident where one person is "kind of IC but also kind of fixing" is worse than a two-person incident with clean hat assignment. Ambiguous roles produce duplicated effort and dropped responsibilities in equal measure. When in doubt, over-assign clarity.

---

## Terms used

**Incident Commander (IC):** The single decision-maker during an incident. Coordinates but does not execute. Owns external communications and the war-room state.

**War room:** The single channel or document where all incident coordination happens in real time. If it is not in the war room, it did not happen.

**Status cadence:** A pre-announced interval at which the IC or comms lead will post an update regardless of whether the situation has changed. Kills the stakeholder-update flood.

**Internal timeline:** A running log of timestamps and events maintained during the incident. Used as evidence in the postmortem.

**External update:** A plain-language status post tuned for non-technical stakeholders. Contains impact, start time, current action, and next update time. Contains no jargon.

**Single-threaded decision-making:** The discipline of keeping all decisions in one decision-maker rather than distributing them across a committee. Sacrifices consensus for speed.

**Comms lead:** The role responsible for drafting and posting all external status updates during a large incident. Keeps the IC free to coordinate.

**Scribe:** The role responsible for maintaining the internal timeline. In small incidents, this is often the IC.

**Blast radius:** The scope of systems and data affected by the incident. The IC monitors this actively throughout the incident.

**Resolution:** The formal declaration that the incident is over, confirmed by observability evidence (sync healthy, records current), posted with a timestamp to the war room and external channels.

---

## Going deeper

The IC role comes directly from the Incident Command System (ICS), developed for wildfire response in the 1970s and adapted for software operations by companies like Google (see their Site Reliability Engineering book, chapter on incident management) and PagerDuty (whose Incident Response documentation is publicly available and worth reading directly). The core insight — span of control, single IC, unified command — transfers cleanly to integration incidents.

The internal vs. external communication discipline is harder to find written down explicitly, but it is a natural consequence of the audience difference. Technical language serves the people executing the fix; plain language serves the people managing the business impact and vendor relationships. In Interpret's context, the operations director is a sophisticated consumer of plain-language updates. She does not need to be protected from bad news — she needs accurate, timely, jargon-free information so she can make good decisions about vendor calls, compliance notifications, and stakeholder management. Treating her as someone who needs vague reassurance will damage her trust far more than an honest "we are still investigating."

The status cadence concept is borrowed from crisis communications practice. The underlying research shows that predictable contact intervals reduce perceived severity of a crisis — stakeholders rate the same objective situation as less serious when they receive updates on a known schedule versus irregular updates of equal total frequency. For an operations director managing a panel of real people whose research participation depends on working integrations, that perception matters.

For the PanelOps framing specifically: the IC role maps directly to the human-approval gate in the decline-before-execute model. Just as PanelOps requires a human to approve any participant-facing action before it executes, the IC is the human in the loop who approves every significant decision during the incident before it executes. The analogy is deliberate. The IC gate on incident actions and the PanelOps gate on participant actions are the same philosophy: no consequential action without a named human who has explicitly authorized it and will answer for it.
