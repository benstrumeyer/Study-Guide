# Read vs Act — the Two Tool Categories That Govern Everything

> Every tool the agent can call is a safe read, a sensitive read, or an action — and danger climbs sharply across that order.

**Tier:** Beginner · **Lesson handle:** A written tool inventory for one workflow in Interpret's estate, with every tool labeled as safe-read, sensitive-read, or action, and one sentence of justification per label.

---

## Intuition

Think about the difference between a librarian who looks up a call number and a bank teller who wires money. Both are doing their job. Both are acting on your behalf. But if the librarian makes a mistake, you get the wrong shelf. If the teller makes a mistake, money moves to the wrong account and you spend weeks recovering it. The cost of a mistake is not the same across all tasks, so you do not spend the same amount of caution across all tasks.

An agent's tool list is exactly this kind of mixed bag. Some tools just look things up — they change nothing in the world, they don't contact anyone, and running them ten thousand times in a row leaves the estate in exactly the state it started in. Other tools reach out and *do* something: they update a record, trigger a payment, send an SMS, kick off a survey invite. The moment you start conflating these two categories — treating them as "just different API calls" — you have lost the mental model that makes safe agent design possible. The read/act split is not a preference or a style choice. It is the load-bearing beam the rest of this guide hangs from.

There is a wrinkle, though, and it matters enormously in a research-panel context: not all reads are equally safe. A tool that returns the count of panelists who completed a survey in Q1 is genuinely inert — it reveals nothing about any specific human. A tool that returns a panelist's phone number, date of birth, or email address is still a *read* in the sense that it does not mutate state, but it hands PII to whatever is consuming its output. If the consumer is an AI model, that PII now lives in a context window that may be logged, that may be replayed, that may leak through a verbose error message. The technical category "read" hides a moral and regulatory divide. So we split reads into two: safe reads and sensitive reads. That gives us three categories total, and danger climbs sharply across them.

---

## What's actually happening

### The three-way split

**Safe read:** The tool returns counts, IDs, status flags, or aggregate metrics. No individual human's data is exposed. The result is safe to pass directly into the model's context window, safe to log verbosely, and safe to retry automatically on failure. Examples over Interpret's estate: `get_cohort_completion_count(cohort_id)` returns `{ completed: 412, target: 500 }`. `get_survey_status(survey_id)` returns `"in_progress"`. `list_active_cohort_ids()` returns an array of opaque identifiers. None of these tell the model — or any intermediate log — anything about a specific verified panelist.

**Sensitive read:** The tool returns data that is, or could be combined to become, personally identifying information about a real human who consented to participate in research under specific terms. Phone numbers, email addresses, names, mailing addresses, behavioral profiles, video screening recordings, biometric markers, minor-status flags — all of these live in this bucket. A sensitive read does not change any state, but it creates an exposure event: PII is now in motion, potentially crossing a trust boundary, potentially landing in a context where it was never meant to go. The appropriate response is not "lock it down entirely" but "treat it as a distinct category that demands its own controls." Lesson 4 will go deep on keeping PII out of the model context altogether; for now, what matters is that you *name* this category and don't collapse it into "just a GET request."

**Action:** The tool changes the world. It mutates a database record, disburses an incentive payment, sends an email or SMS to a real participant, launches a survey wave, updates a panelist's profile, or marks someone as screened-out. Actions are irreversible or costly to reverse. They involve real people, real money, and real reputational exposure. A mis-fired action can't be walked back with an apology; it requires remediation, possibly regulatory notification, and always erodes participant trust. This is where the bulk of your governance machinery lives — approval gates, rollback plans, audit logs, revalidation before execution. All of that is worthless if you haven't already correctly identified which of your tools are actions.

### Why "read vs. write" isn't enough

Developers often use the HTTP verb model: GET = safe, POST/PUT/DELETE = not safe. This is a reasonable heuristic for web APIs but it is not precise enough for agent governance. Consider: a POST that appends to an analytics event stream and a POST that sends $50 to a panelist's Venmo are both POSTs. They are not in the same category of concern. Conversely, a GET that returns a panelist's full profile with biometric consent flags is not safe in the same way that a GET returning a cohort count is safe. The read/act taxonomy is about *consequence*, not HTTP semantics.

In Interpret's glue stack — where much of the integration code is AI-generated, where webhooks wire CRM events to incentive-payment triggers, where behavioral-profile data flows between multiple SaaS satellites — the consequence model is especially important because the surface area is wide and the authorship is diffuse. A tool written in an afternoon by Lovable or Cursor may not have been designed with any explicit category in mind. Naming the category is the act of making implicit risk explicit.

### The danger curve

Safe-read mistakes are cheap. You called the wrong cohort ID? The model gets back 0 completions instead of 412. You notice, you retry, nothing happened. Sensitive-read mistakes are more expensive. You passed a panelist's email into the model's context, the model included it in a tool-call argument for a subsequent step, and now that email address is sitting in a verbose log that three people have access to. You haven't violated COPPA, but you've widened your exposure surface unnecessarily. Action mistakes are the most expensive. You sent an incentive payment to the wrong participant. You sent a survey invite to a cohort whose consent window had lapsed. You marked a panelist as ineligible based on stale data. These are the scenarios that require incident response, not just a retry.

The governance effort you spend should track this curve. Safe reads: automated, fast, logged lightly. Sensitive reads: access-controlled, never passed raw to the model, logged by request. Actions: approval-gated, revalidated at execution time, immutably audited, equipped with rollback plans. You are spending caution where caution earns the most.

### Naming the category before you build the tool

This is the part that sounds obvious and gets skipped constantly. When a developer is told to "add a tool that gets panelist info," they write a function, hook it up to the API, and move on. The category assignment happens — if it happens at all — after the fact, during a security review, if that review ever occurs.

In an agent-governed system, category assignment is the *first* design decision. Before you write a line of code, you answer three questions: Does this tool change any state? Does this tool return data that identifies or could identify a specific person? What is the worst plausible outcome if this tool fires with bad inputs, or fires at the wrong time, or fires ten times when it should fire once? The answers land you in safe-read, sensitive-read, or action, and that landing determines the scaffolding the tool must carry.

This is especially important in a fragmented SaaS estate. When the integration glue between your CRM hub and your incentive-payment satellite is an AI-generated webhook handler, nobody explicitly made a category decision. The agent that can now call that handler inherited an uncategorized tool. Naming categories retroactively — auditing your existing tool inventory and labeling every entry — is often the first practical step toward an agent-governed estate.

---

## The workflow (copy this)

Use this process when you are adding a new tool to an agent, or when you are auditing an existing agent's tool inventory.

**Step 1 — Write out what the tool does in one sentence, without using technical jargon.**
"This tool retrieves the email address and phone number for a panelist by their participant ID."
Not: "This tool calls GET /v2/participants/{id} and returns the response body."
The jargon version hides the consequence. The plain-English version makes it visible.

**Step 2 — Apply the three questions.**
- Does this tool change any state in any system? If yes → action.
- Does the output contain data that identifies, or could be combined to identify, a specific real person? If yes → sensitive read.
- Otherwise → safe read.
When in doubt, escalate the category. A tool you're unsure about is not a safe read.

**Step 3 — Record the label, the justification, and the worst-case scenario.**
Format:

```
Tool: get_panelist_contact_info(participant_id)
Category: sensitive-read
Justification: Returns PII (email, phone) tied to a verified GEG member.
Worst case: PII lands in model context, appears in a log, crosses a trust boundary.
Controls required: Never pass raw output to model; assemble participant-facing messages server-side.
```

**Step 4 — Assign controls appropriate to the category.**
Safe reads need minimal scaffolding — log the call, allow auto-retry. Sensitive reads need access control on who can invoke them, server-side assembly so the model never sees raw PII, and a record that this data was accessed. Actions need an approval gate, pre-execution revalidation, an audit record, and a rollback path. Later lessons in this guide build out each of these controls in detail.

**Step 5 — Review the full inventory before the agent goes live.**
A single miscategorized tool — one action treated as a safe read — undermines the entire governance model. The inventory is a living document. When new SaaS integrations are added, when webhooks change, when incentive-payment APIs are upgraded, the inventory is updated.

---

## Produce the artifact

Choose one workflow from Interpret's estate — for example, the workflow that checks cohort progress and sends incentive payments to participants who have completed their quota. Identify every tool the agent would need to call to execute that workflow end to end. For each tool, write one row in a table with four columns: **Tool name**, **Category** (safe-read / sensitive-read / action), **What it returns or does** (plain English, one sentence), **Worst-case scenario if misused** (one sentence). The table should cover at least five distinct tools. When you are done, read back over it and ask: is every action in this table one you would be comfortable defending to a non-technical operations owner who holds accountability for participant PII and payment integrity? If not, escalate the category or add a control note.

---

## Pitfalls

**Collapsing sensitive reads into safe reads.** The most common mistake. "It's just a GET, nothing changes." True — and a panelist's phone number is now in your model's context window. These are not equivalent. The category split exists precisely to catch this conflation.

**Treating "reversible" as equivalent to "safe."** Some actions feel low-stakes because you can undo them. A duplicate survey invite can be followed by an apology email. But "reversible" is not a category — it is a property that affects how you design your rollback path. The action still requires an approval gate before it fires, regardless of how easy the rollback is.

**Categorizing at the HTTP-verb level rather than the consequence level.** GET = safe is wrong. POST = unsafe is incomplete. Categorize by consequence, not by verb.

**Letting the category drift as the tool evolves.** A tool that originally returned only an opaque participant ID gets a feature addition — now it also returns the participant's first name "for display purposes." The category just changed from safe read to sensitive read. Nobody updated the inventory. This is how silent PII exposure happens in a glue-heavy estate.

**Not categorizing AI-generated integration code.** Lovable wrote the webhook. Cursor wrote the sync job. Neither of them assigned a category. The agent that inherits these tools is now operating with an uncategorized tool inventory. The first governance act after inheriting AI-generated integration code is to label every tool.

**Assuming the model will "know" not to do dangerous things.** The model reasons over what it can call. If a tool is available, the model may call it. Governance is not about model judgment — it is about what the model is permitted to reach. A sensitive-read tool that should never have been in the agent's tool list cannot be "kept safe" by hoping the model won't invoke it.

---

## Terms used

**Safe read:** A tool call that returns only non-identifying data (counts, IDs, status flags, aggregates) and changes no state. The lowest-risk category.

**Sensitive read:** A tool call that returns personally identifying information about a real person, or data that could be combined with other data to identify a person. Changes no state but creates a PII exposure event.

**Action:** A tool call that mutates state, moves money, or contacts a real person. The highest-risk category, requiring the most governance scaffolding.

**PII (Personally Identifiable Information):** Data that can identify a specific individual — name, email, phone, address, behavioral profile, biometric data, minor-status. In Interpret's context, this includes data about verified GEG panelists who have consented under specific terms.

**Consequence model:** The practice of categorizing tools by the real-world cost of a mistake, rather than by technical attributes like HTTP verb or return type.

**Tool inventory:** A documented list of every tool an agent can call, with category labels, descriptions, and associated controls. The governance artifact that makes an agent's capability surface auditable.

**Category assignment:** The first design decision made when defining a new agent tool — determining whether it is a safe read, sensitive read, or action before any implementation begins.

**Trust boundary:** A transition point where data moves from one system, process, or actor to another with different access controls. Sensitive reads become especially dangerous when PII crosses a trust boundary unexpectedly.

---

## Going deeper

The read/act taxonomy introduced in this lesson is the coordinate system the rest of this guide uses. Every subsequent lesson assumes you can classify any tool in Interpret's estate into one of these three buckets without hesitation.

**Lesson 3 (Least Privilege)** builds on this by asking: given a specific task, which categories of tools does the agent actually need, and how do you remove the ones it doesn't? If a workflow never needs to contact a participant, it should have no action tools at all — the absence of tools is the strongest possible control.

**Lesson 4 (Keep PII Out of Model Context)** goes deep on sensitive reads specifically — how to give the agent enough to reason about participants without ever putting a real name or phone number in the model's context window. The split between safe reads and sensitive reads exists because of what Lesson 4 teaches.

**Lesson 5 (The Human-Approval Gate)** addresses actions exclusively. Every control introduced there — propose-review-approve-execute, revalidation, audit records, rollback — is scoped to the action category. The taxonomy from this lesson is what makes Lesson 5's controls apply precisely rather than uniformly to everything.

When you are in your interview and the operations owner asks "how do you make sure the agent doesn't do something it shouldn't?" — this is the answer that comes first. Before approval gates, before audit logs, before rollback plans, you have to know what the agent can reach and what each thing it can reach actually does. The tool inventory, labeled by category, is the foundation. Everything else is built on top of it.
