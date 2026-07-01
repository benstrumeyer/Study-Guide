# What an Integration Actually Is — and Why Glue Breaks Quietly

> An integration is two systems agreeing to pass data over a wire; in a glue stack the failure you fear is the one that produces no error at all.

**Tier:** Beginner · **Lesson handle:** A one-page inventory of one integration (two endpoints, direction, data, visible symptom if it stopped)

---

## Intuition

Picture two people on opposite ends of a tin-can telephone. One speaks, one listens, a taut string carries the sound. The string is the integration. Now imagine the string goes slack — not cut, just slack — and neither person notices. The speaker keeps talking into a dead can. The listener waits, hearing nothing, assuming the other person is just quiet. No alarm goes off. No light turns red. The conversation simply stops, and both sides carry on as if it hadn't.

That is the most important sentence in this entire guide: **a broken integration usually produces no error — it just stops working.** Your CRM doesn't show a red banner that says "incentive platform disconnected." The incentive platform doesn't know the CRM stopped listening. The data that should have flowed — a participant's consent flag update, a payment confirmation, a new minor's COPPA record — quietly never arrives. Someone discovers it weeks later during a project debrief, or worse, during a compliance audit.

This lesson is about naming the thing precisely before anything else. What is an integration, anatomically? What makes one high-stakes versus low? And why are the hand-rolled, AI-generated connectors that wire together a modern SaaS research stack so uniquely fragile? Answer those three questions and you have the foundation for every rung that follows.

---

## What's actually happening

### The four parts of every integration

Strip any integration down to its skeleton and you find four components, always.

**Endpoints.** Two systems, each with a stable address — typically a URL — that accepts or emits data. System A is the source; System B is the destination. In Interpret's world these might be the CRM hub (holding the canonical GEG panel member record) and the incentive/payments platform (which needs to know when a participant completes a screener so it can queue a reward). Each system's endpoint is a door: it has rules about who can knock, what format you must hand over, and what it will hand back.

**Direction.** Data flows one way at a time. Source → destination. An integration that sends participant profiles from the CRM to the survey tool is directionally distinct from one that sends survey completion events back to the CRM. Both may exist, and they create a loop — but each leg of the loop is its own integration with its own failure modes. Confusing direction is one of the most common documentation errors in a glue stack: "the CRM and the survey tool are connected" tells you nothing about which side owns the truth for any given field.

**Payload.** The actual data crossing the wire — usually JSON in modern stacks. The payload has a shape (schema): field names, types, required vs optional keys, nested objects. The CRM might call the participant identifier `panelist_id`. The incentive platform might call it `user_external_ref`. The glue in the middle has to translate. This translation is where silent corruption lives: a field renamed in the source, a date format that changes from ISO-8601 to epoch seconds, a boolean that becomes a string. The downstream system receives something, processes it without complaint, and stores quietly wrong data.

**The glue.** The code — or the no-code connector, or the AI-generated script, or the Zapier zap — that sits between the two endpoints and performs the translation. The glue is the most fragile part of the system because it is owned by nobody, documented nowhere, and tested almost never. It was written once to solve a specific moment in time. Six months later, one endpoint changed its schema, and the glue didn't get the memo.

### Read integrations vs write integrations

Not all integrations carry the same blast radius when they fail.

A **read integration** pulls data out of a system and puts it somewhere else for observation. Reporting dashboards, data warehouse syncs, BI exports. When a read integration breaks, you get stale numbers. That is bad, but it is recoverable: no record was modified, no action was triggered, no money moved. A researcher notices the dashboard is days behind and flags it.

A **write integration** pushes a change into a live system that triggers a real-world consequence. The incentive platform receiving a "task complete" event and queuing a $20 payment. The survey tool receiving a consent flag and unlocking a participant for outreach. The CRM receiving a biometric-video screening result and updating a minor's profile. When a write integration breaks or — worse — fires twice, the consequences are real: duplicate payments, outreach sent to people who withdrew consent, corrupted minor records. The blast radius is not a stale dashboard; it is a compliance failure.

This distinction matters immediately when you are inventorying an integration estate. The first question to ask about any connector is: "Does this write into a live system, and what real-world action does that write trigger?" Write integrations warrant tighter monitoring, stricter error handling, and explicit human review gates before any bulk re-run. Read integrations still need monitoring, but their failure mode is information lag, not data corruption or regulatory exposure.

### Why the glue stack is uniquely fragile

Interpret's integration estate — a CRM hub wired by REST, webhooks, OAuth, and sync jobs to roughly five satellite SaaS tools — is representative of how most modern research operations get built: incrementally, under deadline, often by the person who needed the connection most rather than by an engineer whose job is to own it long-term. AI code-generation tools (Lovable, Base44, Claude Code, Cursor, Copilot, Codex) have accelerated this pattern. A connector that would have taken a week to hand-code now exists in an afternoon. That speed is real. The cost is also real.

AI-generated glue has four structural weaknesses. First, it is **unowned**: there is no human who feels responsible for it the way an engineer feels responsible for code they wrote from scratch and have been paged about at 2 a.m. Second, it is **undocumented**: the connector works when it ships, and that working state is the entire documentation. Third, it is **untested**: the AI generated the happy path; the unhappy paths were not enumerated. Fourth, it is **invisible**: it lives in a Zapier account, or a serverless function, or a scheduled task in a Supabase edge function, and nobody has a complete map of all the connectors that exist.

When a satellite SaaS tool updates its API — and they all do, regularly — one or more connectors silently stops working. The satellite might not even return an error. It might return a 200 OK with a deprecation notice buried in a response field nobody reads. The glue processes the 200, marks the job successful, and the data never arrives on the other side.

### The participant-PII framing

The data crossing these wires is not abstract. It is real paid people's records: names, email addresses, demographic profiles, behavioral data. A portion of those records belong to verified minors, which means COPPA applies — the standards for collecting, storing, and transmitting children's data carry legal teeth. Some integrations carry biometric video: participants' faces, voice recordings, recordings used for cognitive screening. This is among the most sensitive category of personal data that exists.

A silent integration failure in this context is not just an operational inconvenience. Consider the paths: a consent withdrawal that never reaches the survey tool means a participant who revoked consent gets contacted again. A minor's profile that gets written twice due to a duplicate event means two divergent records exist, and nobody knows which one is canonical. A biometric video sync that partially fails means some videos are in one storage bucket and some are in another, and the audit trail shows a clean run.

The operational leader who owns this estate is not primarily worried about whether the servers are up. She is worried about whether the right data is in the right place, whether participant rights are being honored, and whether she can prove both of those things to a regulator. That framing is why integration reliability, not just server uptime, is the discipline that matters here.

---

## The workflow (copy this)

When you encounter any integration in the wild — existing or proposed — run this five-question audit before touching it.

**1. Name the two endpoints.** System A (source) at URL or webhook address X. System B (destination) at URL or webhook address Y. Write these down. If you cannot name both endpoints, you do not yet understand the integration.

**2. Name the direction.** Which system is the source of truth for this data? Does data flow only one way, or does it loop back? If it loops, treat each leg as a separate integration.

**3. Name the payload.** What fields cross the wire? Which fields are PII? Which fields, if wrong, cause a real-world harm (duplicate payment, consent violation, corrupted minor record)?

**4. Classify read vs write.** Does this integration write into a live system and trigger a real-world consequence? If yes, flag it as high blast radius. Note what would happen if it fired twice.

**5. Name the visible symptom if it silently stopped.** Not the error you would get — the symptom you would eventually notice. "The incentive platform queue would stop growing" is a symptom. "The dashboard would show stale counts" is a symptom. If you cannot name a symptom, the integration has no monitoring, and the silent failure is already a risk.

This is not a technical checklist. It is an operational one. Anyone who owns the integration estate can run it without writing a line of code.

---

## Produce the artifact

Write a one-page integration inventory for one integration in the estate. Use this structure:

**Integration name:** (give it a human name, e.g., "CRM → Incentive Platform: Task Completion")

**Source endpoint:** System name + the URL or webhook address it sends from (or "unknown — needs discovery")

**Destination endpoint:** System name + the URL or address it receives at (or "unknown — needs discovery")

**Direction:** Source → Destination (one-way) or bidirectional (describe both legs)

**Payload summary:** List the 3–5 most important fields that cross the wire. Mark any PII fields. Mark any COPPA-relevant fields (minor's data). Mark any biometric data.

**Read or write?** If write: what real-world action does the write trigger? What happens if it fires twice?

**Visible symptom if it silently stopped:** One sentence. What would a non-technical operator eventually notice, and how long might it take?

**Current monitoring:** Honest assessment. Is there any alert, count check, or dashboard that would catch a silent failure? If not, write "none."

This artifact is not a technical document. It is an operational one. Its purpose is to make the invisible visible — to give the person who owns the integration estate a language for asking: "Is this working? How would I know?"

---

## Pitfalls

**Pitfall 1: Assuming a 200 OK means the data arrived.** HTTP 200 means the receiving server accepted the request. It does not mean the data was processed, stored correctly, or forwarded to wherever it needed to go next. Many silent failures hide behind a 200. Always verify end-to-end, not just at the handshake.

**Pitfall 2: Treating bidirectional as one integration.** When the CRM and the survey tool sync data both ways, there are two integrations, each with its own direction, its own failure modes, and potentially its own conflict-resolution logic (what happens when both sides update the same field?). Mapping them as "CRM ↔ Survey Tool" conflates two distinct systems.

**Pitfall 3: Skipping the PII classification.** In an inventory exercise it is tempting to list field names without flagging which ones are sensitive. But the regulatory obligations — COPPA, state privacy laws, contractual data-handling agreements with research clients — attach to specific fields, not to integrations in the abstract. An incentive platform receiving a participant's birthday is a COPPA concern. An incentive platform receiving a completion count is not.

**Pitfall 4: Conflating "it ran" with "it worked."** Scheduled sync jobs and webhook handlers will report success even when the data they processed was malformed, the destination rejected it silently, or the transformation produced nulls. "The job ran" and "the data arrived correctly" are different claims and require different verification.

**Pitfall 5: Assuming someone owns it.** In a grown-organically glue stack, each connector was built by whoever needed it. The person who built it may have left the company, moved to a different team, or simply forgotten they built it. Ownership must be explicitly assigned, not assumed from authorship.

---

## Terms used

**Endpoint** — A stable address (usually a URL) that a system exposes to send or receive data. Every integration has exactly two: one on the source side and one on the destination side.

**Payload** — The actual data transmitted in a request or event, typically formatted as JSON. The payload has a schema — a defined shape of fields and types — that both sides must agree on.

**Glue** — The translation layer between two endpoints. Can be a no-code connector, an AI-generated script, a serverless function, or a scheduled job. The glue converts the source's payload format into the destination's expected format.

**Read integration** — An integration that copies data from a source to a destination for observation, without triggering a real-world write action. Lower blast radius on failure.

**Write integration** — An integration that pushes a change into a live system that triggers a real-world consequence (payment, consent update, record creation). Higher blast radius on failure; dangerous if it fires twice.

**Silent failure** — A failure mode in which the integration stops working correctly but produces no visible error, alert, or log entry that would prompt investigation. The canonical risk in a glue stack.

**Schema** — The agreed-upon structure of a payload: field names, data types, required vs optional fields, and nesting. A schema mismatch between source and destination is a common cause of silent data corruption.

**Blast radius** — The scope of harm when an integration fails or misfires. A read integration failing has a small blast radius (stale data). A write integration firing twice has a large blast radius (duplicate payments, corrupted records).

**PII (Personally Identifiable Information)** — Data that can identify a real person: name, email, address, ID number, behavioral profile. All participant data in the GEG panel is PII. Some is subject to heightened obligations (COPPA for minors, biometric data laws for video).

**COPPA** — Children's Online Privacy Protection Act. Applies when data about children under 13 is collected or transmitted. Relevant to Interpret's panel because it includes verified minors, meaning any integration carrying participant records may be COPPA-relevant.

---

## Going deeper

The next lesson (L02) maps the full failure surface: every specific way the wire between two systems can snap, from network timeouts to auth token expiry to semantic drift. That taxonomy gives you the language to classify failures when they happen — and to design against each class before they do.

For now, the most important practice is to resist the temptation to treat integrations as background infrastructure. They are not. They are active, living agreements between systems, maintained by code that nobody owns and nobody watches. In a research operation where the data crossing those wires belongs to real paid people — some of them minors, some of them biometric-video participants — the cost of treating integrations as background infrastructure is a compliance failure that arrives without warning.

The one-page inventory you produced in this lesson is the first act of making the invisible visible. Every rung of this guide builds on that act.
