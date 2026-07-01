# L06 — States at Scale: Empty, Loading, Error, and Partial

> **The happy path is the minority report**: a daily operator spends a surprising fraction of their day staring not at full, loaded, successful screens — but at the spaces between them, and how well you designed those spaces determines whether they trust the product.

**Tier:** Intermediate  ·  **Lesson handle:** A state catalog for one feature: each empty variant, loading matched to expected latency, the error taxonomy with example copy, and the partial-success and permission-denied states.

---

## Intuition

Picture a small town's only diner. The front door has three signs it hangs depending on the moment: OPEN, BACK IN 15, and SORRY — CLOSED FOR THE DAY. A first-time tourist sees whichever sign happens to be up when they arrive, shrugs, and moves on. But the regulars — the people who eat breakfast there five days a week — live inside the rhythm of those signs. They know that BACK IN 15 during the lunch rush means the owner ran to the bank and will actually be back in eight minutes, so they sit at the counter and wait. They know that SORRY — CLOSED means the fryer is down and they should try the place across the street. They know the difference between a Thursday slowdown and a Saturday closure. The sign is not decoration. The sign is the entire communication channel between the diner and the people who depend on it.

Your enterprise application has that same set of signs. The happy path — the full, loaded, successful, error-free screen — is the OPEN sign. Everything else is a variant of BACK IN 15 or SORRY. A first-time visitor encounters those variants occasionally and forgives them, because they haven't built a workflow around the app yet. But your expert daily user depends on those signs constantly. They are submitting bulk imports at 8 a.m. and watching a progress bar. They are loading a filtered claims queue and getting zero results at 9 a.m. They are trying to approve a record and hitting a permission wall at 10 a.m. Their day is threaded with non-happy-path states, and if you designed only the OPEN sign, you built a diner that mostly works but regularly leaves your best customers standing on the sidewalk wondering what is happening and what they should do next.

The deeper truth this analogy is pointing at: the quality of your non-happy-path states is the quality of your communication with the person who trusts you most. A vague spinner is the equivalent of hanging no sign at all. A raw error code is a sign in a language the customer cannot read. A first-use empty state that just shows a blank table is a diner that forgot to put a menu by the door.

This lesson is about designing every sign deliberately, matching it to the situation, and making sure the operator always knows what is happening, how large the affected scope is, and what to do next.

---

## What's actually happening

### The operator lives at the intersections

Consumer apps are designed around a primary flow. A music app's primary flow is: search, tap, play. The non-happy-path states are edge cases that a fraction of users hit occasionally. The entire product budget goes toward making that primary flow frictionless, and the empty states and error states are often afterthoughts.

Enterprise workflows don't have a single primary flow. They have dozens of interconnected sub-flows, many of which involve retrieving data that may not exist yet, submitting operations that may partially fail, waiting on background processing, and bumping against permission boundaries. The non-happy-path states are not edge cases — they are structural features of the job itself. A claims adjuster isn't occasionally out of claims to review. They're out of claims to review every time they clear their queue, which might be three times a day. A logistics coordinator isn't occasionally seeing a slow load. They're watching large datasets load every time they switch regions. The states you treat as edge cases are, for your daily operator, recurring moments in a recurring day.

This reframes the design obligation. The non-happy-path states are not polish items you tackle after the happy path is shipping. They are core screens. They have the same design priority as the primary view.

### Empty-state flavors: three distinct situations

The word "empty" covers three completely different situations that demand completely different responses. Treating them the same is the most common empty-state mistake.

**First-use empty state.** The user has just been provisioned. No records exist yet because none have been created. The screen shows a blank table or a blank list. The operator's question is: "What do I do here?" This is the one moment where light onboarding belongs in the otherwise expert-optimized interface. The response is: name the feature, describe what records look like, and offer a direct path to creating the first one. A large empty-table with a small caption that reads "No data" is a failure. An empty state that says "You haven't added any vendors yet — vendors are the suppliers you'll assign to purchase orders. Add your first vendor to get started." with a primary action button is doing its job. The onboarding tone here is not condescending — it is genuinely useful, because even an expert who has used the product for a year at a different company has never seen this particular tenant's data before.

**Filtered-to-zero.** The user has applied one or more filters and the result set is empty. The screen shows nothing not because no records exist, but because no records match the current filter combination. This is completely different from first-use, and the response must be different. The operator's question is not "what is this feature?" They know what the feature is. Their question is: "Did I filter wrong, or is there genuinely nothing matching?" The response must make it trivially easy to inspect and clear the active filters. Show what filters are active. Offer a one-click "Clear all filters" action. If you can surface what the nearest match would be ("The closest results have Status: Pending — show them?"), do it. What you must not do is show a blank screen with "No results found" and no path back. That is leaving the operator in a dead end inside a workflow they were mid-way through.

**Error-induced empty state.** A request was made, the server returned an error, and the list is empty not because there is no data but because the data could not be fetched. This is different again. The operator's question is: "Did the load fail, or is this actually empty?" The response must be transparent: name that a load error occurred, describe what happened at the appropriate level of detail (not a stack trace — something like "We couldn't reach the vendor list right now"), and offer a retry. If you show this the same way as a filtered-to-zero or a first-use empty state, the operator cannot tell whether to wait, filter differently, or call their IT department.

The practical design test: put your three empty-state variants side by side in a review. If they look the same, at least two of them are wrong.

### The loading spectrum: matching feedback to expected wait time

Loading is not a binary condition. There is a wide spectrum of latency — from fifty milliseconds to thirty minutes — and the appropriate feedback changes dramatically across that range. Using the same spinner for everything is like a restaurant telling every customer "your food will be out shortly" whether they ordered a salad or a slow-roasted brisket. Technically not a lie, functionally useless.

**Skeleton screens for fast loads (roughly under two seconds).** The skeleton is a placeholder that mimics the shape of the content that is about to load: card outlines, gray bars in column positions, a ghost header. Its job is to preserve layout stability so the operator's eye has somewhere to land while the real data arrives. A skeleton is not a spinner. A spinner is an indicator that something is happening but provides no spatial information. A skeleton tells the operator: "The list of approvals is loading — here is where the rows will be, here is where the filters will be, here is where the header will be." The perceived performance is materially better because the UI does not feel like it jumped from blank to full in a single frame.

The key discipline with skeletons: they must accurately reflect the layout. A skeleton that shows three cards when the real result will be a table of twenty rows is worse than no skeleton because it sets wrong expectations and causes layout shift.

**Optimistic placeholders for expected successes.** When the operator performs an action where failure is rare and the cost of a brief flicker is low — clicking a toggle, marking a row as read, changing a status to the next obvious state — you can reflect the change immediately before the server confirms it. The placeholder is the new state the operator expects to see. If the server confirms, the placeholder simply becomes the real state. If the server rejects, you roll back and surface the error. This is the optimistic update pattern, and it is the right tool for high-frequency low-stakes interactions because it makes the interface feel instantaneous. The cost is that rollbacks must be handled with care: the operator saw a state change, and suddenly it reverted. The rollback notification needs to be clear about what happened and why, not a silent visual undo.

**Honest progress for long jobs.** When an operation will take more than a few seconds — a bulk import, a large export, a background processing job, a report generation — the feedback obligation changes. A skeleton is useless here because the user is waiting for a job, not a page. A bare spinner with no indication of progress is frustrating past about ten seconds. The right feedback is a combination of: a progress indicator that communicates how far along the job is (even an approximation is better than nothing), a description of what is currently happening ("Processing row 847 of 1,204"), an ETA if you can honestly compute one, and crucially, whether the operator needs to stay on this screen or can navigate away and come back.

That last point is the blocking vs non-blocking decision, and it is one of the most important design choices in enterprise UX.

**Blocking vs non-blocking loading.** A blocking load prevents the user from doing anything else until it completes. A non-blocking load lets the job run in the background while the operator continues working. For most enterprise applications, non-blocking is dramatically preferable for anything that takes more than a few seconds. The operator has other work to do. They should not be held hostage to a progress bar. A non-blocking job moves to a background jobs panel, a persistent status indicator in the navigation shell, or a notification that fires when it finishes. The blocking load is appropriate only when the result of the job is immediately needed to continue the current task — for example, a step in a wizard where the next step cannot be shown until the validation of the current step completes on the server. Outside of genuine sequential dependencies, blocking the UI is a tax on the operator's time.

**Perceived-performance tactics beyond skeletons.** Two additional levers are worth naming. First, staggered loading: load the most important content first and let secondary content arrive later. The operator can start reading the list while the aggregate counts in the sidebar are still loading. Second, cache and stale-while-revalidate: show the last-known data immediately and refetch in the background, surfacing a subtle "updated 2 minutes ago" indicator when fresh data arrives. The operator sees something instantly and gets truth shortly after. This leads directly into the stale data problem, which gets its own treatment below.

### Error taxonomy: scope is everything

Enterprise errors are not all created equal, and the single most clarifying thing you can do for an error is name its scope. Scope answers: how much of what the operator was trying to do is affected?

**Field-level errors** affect a single input. They appear adjacent to the field, they explain what was wrong with that specific value, and they do not interrupt the rest of the form. "Must be a valid email address" next to an email field. "Cannot exceed inventory on hand (current: 42)" next to a quantity field. The operator fixes that one thing and moves on. Field-level errors should appear at the right validation timing — typically on blur or on first submit, not on keystroke, which is interruptive and premature.

**Form-level errors** affect the form as a whole. The classic form-level error is a submit that fails because of a server-side cross-field validation that could not be checked client-side — for example, "An order with this reference number already exists." It is not one field's fault. The error belongs to the whole submission attempt. Show it prominently at the top of the form, near the submit action, with clear language about what to do: "This order reference number is already in use. Use a unique reference or open the existing order." The error summary pattern — a list of all errors with links to the offending fields — belongs here when a form has multiple issues at once.

**Page-level errors** affect an entire view. The content of the page could not be loaded, or an operation that affects the whole page failed. "We couldn't load the vendor detail right now — this might be a temporary issue. Try refreshing, or check back in a few minutes." The operator cannot proceed with whatever they came to this page to do. The error should include a retry action, and if possible, a path back to where they came from so they are not stranded. What the error must not include is a raw exception message, a stack trace, or a status code with no explanation. Those things communicate to developers, not to operators, and they convey incompetence rather than honesty.

**System-level errors** affect the entire application or a wide swath of it. The server is down. A critical upstream dependency has failed. Authentication has expired. The operator cannot do their job at all. This is the most serious scope and the one that most deserves a calm, honest explanation: "We're experiencing technical issues. Our team has been notified and is working on a fix. You can check [status page] for updates." Three elements: name the scope clearly, reassure that it is known, give a path to information. Do not vague-post. "Something went wrong" for a system-level error is as useful as the SORRY sign with nothing else on it.

The practical discipline: for every error state in your design, write out: what is the scope (field/form/page/system), what specific thing happened, and what should the operator do next. If you cannot answer all three, the error message is incomplete.

### The load-bearing states consumer apps skip

Beyond the standard empty/loading/error triangle, enterprise applications have a set of states that consumer applications rarely encounter at scale but that daily operators run into constantly. These are the states that separate enterprise UX that has been lived in from enterprise UX that has been assembled.

**Partial success on bulk jobs.** The operator selects two hundred records and clicks "Send to processing." One hundred and seventy-three succeed. Twenty-seven fail. What does the UI show? In a consumer app, this situation barely exists — you are not bulk-acting on hundreds of records simultaneously. In enterprise, it is routine. The wrong response is to report total success (lying), total failure (also lying), or to show a generic error with no breakdown (useless). The right response has four parts: report the success count clearly ("173 records processed successfully"), report the failure count and what kind of failure it was, give the operator a way to see which specific records failed, and give them a retry path for only the failures. The retry-only-failures detail is important: forcing the operator to identify and re-select the failures manually is an unacceptable tax on their time.

**Stale data.** The operator loaded a record at 9:00 a.m. Their colleague updated that same record at 9:05. The operator is now looking at data that is five minutes out of date, and they do not know it. If the operator now makes a decision based on that stale data — or worse, submits an edit that overwrites the colleague's change — the system has allowed a data integrity failure while the operator believed they were working correctly. Consumer apps rarely care about this because records are not usually being co-edited in real time. Enterprise workflows involve teams of people working on shared records. The correct response is a stale-data warning that appears when you can detect that the record has changed since it was loaded: "This record was updated by Sarah Chen at 9:05 a.m. — refresh to see the latest before saving." This is not optional polish. It is a correctness guarantee.

**Permission-denied.** The operator clicks an action or navigates to a resource and is blocked. Consumer apps typically hide options that the user cannot access. Enterprise apps often cannot hide them — the operator may need to understand that the option exists in order to request access to it, or they may have previously had access and need to know it has been revoked. The permission-denied state must do more than display a lock icon and stop. It should: name what was blocked ("You don't have permission to approve purchase orders over $50,000"), explain why at the level of the role model ("Your current role is Purchasing Analyst — this action requires Purchasing Manager"), and tell the operator who to contact to get access ("Contact your system administrator or your manager to request a role change"). The last part is the most consistently skipped. An operator who hits a permission wall and cannot figure out who to ask is an operator who raises a support ticket, calls their manager, or simply stops trying to do that task. A permission-denied state that names the path to resolution turns a dead end into a navigable process.

**Offline state.** An operator's laptop goes through a tunnel. Their office Wi-Fi drops for ninety seconds. The application loses connectivity. Consumer apps often treat this as a catastrophic failure — everything stops, an error banner appears, nothing can be done until connectivity returns. Enterprise applications, particularly those used in environments where connectivity is not perfectly reliable — field operations, logistics, healthcare — need a more reassuring posture. Two things must be communicated clearly: first, that the operator can still see what they were looking at (if any data is cached), and second, that any actions they take right now will be queued and delivered when connectivity returns, without loss. "You're currently offline — changes you make will be saved and synced when you reconnect" is the sign that reassures the operator that work is not being lost. The worst outcome is that the operator does not realize they are offline, submits something, and finds out later it never went through. The second-worst outcome is that the operator realizes they are offline and is told they cannot do anything until they reconnect. The best outcome is that the app continues to function within its offline envelope, queues faithfully, and syncs quietly.

---

## The workflow (copy this)

This is the workflow for cataloging all the states of a single feature before building it. Run this before you hand off any design to engineering.

1. **Name the feature and its primary data object.** Example: "Vendor approvals list — primary object: approval request."

2. **List the empty-state variants for the primary view.** For each: What causes it? What is the operator's most likely question when they see it? What action should the state offer? Write a draft label and body text for each variant. Confirm that the three variants look visually distinct from each other.

3. **List every data-fetching operation in the feature.** For each: What is the expected latency range? Does it have a range (fast most of the time, occasionally slow)? What happens if it times out? Assign a loading treatment: skeleton (fast), progress indicator (medium), background job with notification (long). Decide blocking vs non-blocking for each.

4. **List every user-initiated operation in the feature.** For each: What is the success state? What is the field-level error surface? What is the form-level error surface? What is the page-level error surface? Write draft error copy for each using the scope framework (what happened / what scope / what to do).

5. **Identify any bulk operations.** For each: What does partial success look like? How does the UI report the success count and failure count? How does the operator access the failure list? How do they retry only the failures?

6. **Identify any shared or collaborative records.** For each: How do you detect staleness? What does the stale-data warning show? Who is listed as the source of the change?

7. **Identify any permission-gated actions or views.** For each: What role blocks access? What is the explanation shown? Who should the operator contact?

8. **Assess offline risk.** Is this feature used in environments where connectivity may be intermittent? If yes: What data is viewable offline? What actions can be queued? What is the reconnection behavior? Write the offline state copy.

9. **Assemble the state catalog.** One table or structured list covering every state you identified in steps 2–8, with the label, body copy, and primary action for each.

10. **Review the catalog for gaps and consistency.** Check: Do all error states name scope? Do all empty states have an action? Do all loading states have an honest latency match? Does permission-denied name who to contact? Does offline state promise work is queued?

---

## Produce the artifact

The state catalog is a living document that travels with the feature through design, engineering, and QA. Here is the template. Fill one row per state. Add rows as needed.

```
# State Catalog — [Feature Name]
## Feature: [name]  |  Author: [name]  |  Date: [date]

---

### Empty States

| Variant        | Trigger                        | Headline                              | Body                                                              | Primary Action        |
|----------------|--------------------------------|---------------------------------------|-------------------------------------------------------------------|-----------------------|
| First-use      | No records exist in tenant     | You haven't added any [X] yet         | [X] are [one-sentence description]. Add your first to get started.| Add [X]               |
| Filtered-zero  | Active filters exclude all rows| No [X] match your current filters     | Try clearing or adjusting your filters to see more results.       | Clear all filters     |
| Error-induced  | Fetch failed                   | We couldn't load your [X] right now   | This might be a temporary issue. Refreshing usually fixes it.     | Retry                 |

---

### Loading States

| Operation                  | Expected Latency   | Treatment              | Blocking? | Notes                                              |
|----------------------------|--------------------|------------------------|-----------|----------------------------------------------------|
| Initial list load          | < 1s typical       | Skeleton               | Yes       | Skeleton matches N-column table layout             |
| Filter/sort re-query       | < 500ms typical    | Skeleton (partial)     | Yes       | Preserve column headers; skeleton only in rows     |
| Bulk import (background)   | 30s–5min           | Progress + notification| No        | "Importing row X of Y" — notify on complete        |
| Report generation          | 5–30s              | Progress bar + cancel  | No        | Move to background, toast on completion            |

---

### Error States

| Scope    | Trigger                        | Headline                                      | Body                                                                         | Action(s)             |
|----------|--------------------------------|-----------------------------------------------|------------------------------------------------------------------------------|-----------------------|
| Field    | Invalid email in contact form  | Must be a valid email address                 | (inline, adjacent to field)                                                  | —                     |
| Form     | Duplicate reference on submit  | This reference number is already in use       | Use a unique reference or open the existing [X] to continue.                 | Open existing [X]     |
| Page     | Detail view fetch failed       | We couldn't load this [X]                     | This might be a temporary issue. Try refreshing, or go back to the list.     | Retry / Back to list  |
| System   | Widespread API outage          | We're experiencing technical issues           | Our team has been notified and is working on a fix. [Status page link]       | Status page           |

---

### Bulk / Partial-Success States

| Operation     | Full-success message                        | Partial-success message                                              | Full-failure message                           | Retry path                        |
|---------------|---------------------------------------------|----------------------------------------------------------------------|------------------------------------------------|-----------------------------------|
| Bulk approve  | All [N] records approved successfully.      | [X] of [N] records approved. [Y] failed — see details.              | None of the [N] records could be approved.     | View failures / Retry failures    |
| Bulk export   | Export complete — [N] rows exported.        | Export completed with warnings — [X] rows skipped. See export log.  | Export failed — no rows were written.          | View log / Retry                  |

---

### Stale-Data States

| Record type     | Detection method               | Warning message                                                              | Action              |
|-----------------|--------------------------------|------------------------------------------------------------------------------|---------------------|
| Approval request| Server-sent event / re-fetch   | This record was updated by [Name] at [time]. Refresh to see the latest.     | Refresh             |
| Vendor profile  | ETag / last-modified check     | This profile has changed since you opened it. Refresh before saving.        | Refresh / Discard   |

---

### Permission-Denied States

| Action / Resource              | Role(s) blocked            | Headline                                   | Body                                                                          | Action                         |
|-------------------------------|----------------------------|--------------------------------------------|-------------------------------------------------------------------------------|--------------------------------|
| Approve orders > $50k          | Purchasing Analyst         | You can't approve orders over $50,000      | This requires the Purchasing Manager role. Contact your system administrator. | Contact admin                  |
| View payroll tab               | All non-HR roles           | You don't have access to Payroll           | Access requires the HR Manager role. Contact [admin email].                   | —                              |

---

### Offline States

| Surface          | What is visible offline      | What is queued                              | Reconnection behavior                                    | Offline message                                                          |
|------------------|------------------------------|---------------------------------------------|----------------------------------------------------------|--------------------------------------------------------------------------|
| Full app         | Last-cached list views       | Form submissions, status changes            | Auto-sync on reconnect; toast confirmation               | You're offline — changes will sync automatically when you reconnect.     |
| Specific feature | Last-loaded record detail    | Inline edits                                | Conflict check on reconnect; stale-data warning if conflict | Working offline — your edits are saved locally and will sync shortly.   |
```

---

## Pitfalls

**Pitfall 1: Only designing the happy path.**
The tell: your Figma file has one screen per feature view. There are no empty states, no loading states, no error states in the handoff. Engineers implement the feature and handle non-happy-path states ad hoc, usually with a generic spinner and a toast.
Fix: The state catalog is part of the design deliverable. A feature is not ready for engineering handoff until the catalog is complete. Add a design review gate: "Does every view in this feature have all of its non-happy-path states designed?"

**Pitfall 2: One generic spinner for everything.**
The tell: every data fetch in the product, whether it takes half a second or five minutes, shows the same spinning circle with no additional information.
Fix: Audit your feature's operations by expected latency. Anything under about two seconds gets a skeleton. Anything over ten seconds gets a progress indicator with a description of what is happening. Anything background gets a non-blocking job notification. Match the feedback to the wait.

**Pitfall 3: Useless error copy.**
The tell: your error states say "Something went wrong," "An error occurred," or "Please try again later." The operator learns nothing about scope, cause, or next step.
Fix: Apply the three-part error discipline for every error state: (1) name what happened, at the appropriate level of detail for the operator — not a stack trace, but not total vagueness either; (2) name the scope (field, form, page, system); (3) tell them what to do next. Write this out for every error state in the catalog before handoff.

**Pitfall 4: Filtered-to-zero with no escape.**
The tell: the operator applies a combination of filters, gets zero results, and sees a blank screen or a "No results" label with no way to see what filters are active or clear them.
Fix: Every zero-results state must show the active filters and offer a clear-all-filters action. Consider surfacing a nearest-match suggestion if your data model supports it. The operator must be able to understand why the list is empty and navigate out of the dead end.

**Pitfall 5: Treating offline as failure.**
The tell: connectivity loss triggers a full-page error state. The operator cannot see any data and cannot take any actions. All in-progress work is lost.
Fix: Define the offline envelope: what data will you cache, what actions will you queue, what do you guarantee on reconnect. Design the offline state to reassure, not alarm. The message is "your work is safe and will sync" — not "the application has failed."

**Pitfall 6: Ignoring partial success on bulk operations.**
The tell: a bulk operation on 200 records partially fails. The UI reports either total success (wrong), total failure (wrong), or a generic error with no details about which records failed.
Fix: Every bulk operation in the state catalog needs a partial-success state with: success count, failure count, a drill-down to the failing records, and a retry-failures-only action. This is not optional for any feature where operators will routinely act on many records at once.

---

## Terms used

- **Empty state** — a screen with no data to show; in B2B it splits into first-use, filtered-to-zero, and error-induced variants needing different responses.
- **First-use empty state** — the empty state a new user sees before any data exists; should teach the feature and seed the first record.
- **Filtered-to-zero** — an empty state caused by a filter excluding all records; should offer an obvious way to clear or escape the filter.
- **Error-induced empty state** — an empty state caused by a failed fetch, requiring a retry path and a clear explanation that the failure, not an absence of data, is the cause.
- **Skeleton** — a placeholder UI that mimics the page layout while data loads, preserving structure and reducing perceived latency.
- **Blocking vs non-blocking loading** — whether the UI prevents interaction while loading or lets the user keep working as data streams in.
- **Optimistic update** — reflecting a change in the UI immediately before the server confirms, rolling back if it fails; trades correctness latency for perceived speed.
- **Pessimistic update** — waiting for the server to confirm a change before reflecting it in the UI; safer for high-stakes edits.
- **Rollback** — reverting the UI to its prior state when an optimistic update fails on the server.
- **Error taxonomy (field / form / page / system)** — classifying errors by scope so the message names what happened, what it affected, and what to do next.
- **Error summary** — a consolidated list of a form's errors at submit time, with links that jump to each offending field.
- **Partial success / partial failure** — the outcome where some records in a bulk job succeed and others fail; must be reported honestly with a retry path for the failures.
- **Stale data** — displayed data that has changed underneath the user since it was loaded; warrants a refresh or conflict warning.
- **Permission-denied state** — a state shown when the user lacks rights to an action or resource; should explain who to ask rather than just block.
- **Offline state** — the state when connectivity is lost; should reassure the operator that work is queued and safe rather than lost.
- **Expert daily user** — the resident operator who lives in the product all day, every day; the primary audience B2B UX optimizes for, valuing speed, density, and predictability over onboarding and delight.
- **Bulk operation** — an action applied to many selected records at once; requires an affected-count, destructive-scope confirmation, and partial-failure reporting.
- **Workflow** — a goal an operator carries across multiple screens, sessions, and sometimes multiple people; the true unit of B2B design.

---

## Going deeper

**Read:**
- Jakob Nielsen's foundational writing on response time and feedback remains the canonical reference on why latency thresholds matter and how user tolerance shifts with wait time. The core insight — that below roughly one second feels instant, between one and ten seconds requires a spinner, and above ten seconds requires progress — is as applicable today as it was decades ago.
- Luke Wroblewski's work on form design, particularly on validation timing and error placement, gives the practical grounding behind the field/form distinction in the error taxonomy.
- The GOV.UK Design System's guidance on error messages is one of the most rigorously tested public bodies of work on error copy. It is for a different audience than enterprise B2B but the discipline of "name what happened, say what scope, say what to do" transfers directly.

**Practice:**
- Take a feature you have recently shipped or are working on and run the full state catalog workflow against it. How many states did you have covered in the original design? How many were unspecified? What did engineering fill in ad hoc?
- Find three enterprise applications you use regularly and stress-test their non-happy-path states: apply a filter combination that returns no results, watch a bulk operation fail on a subset of records, disconnect from the network while mid-task. Evaluate each by the three-part criterion: did it name what happened, did it communicate scope, did it offer a next action?
- Write error copy for five error states in your current product using the three-part discipline. Read each one aloud to a non-technical colleague. If they cannot tell what happened and what to do next, the copy is not done.

**Bridge to Rung 7 — Dashboards and Data Visualization for Decisions:**
The state catalog work you have done here applies directly to dashboards, but dashboards introduce a new class of state complexity: the metric that is loading, the metric that is stale, the chart that could not be computed because the underlying query timed out, and the filter combination that returns no data for a visualization. Every chart on a dashboard is a miniature page-level view with its own empty, loading, and error states. The discipline you have built — match feedback to latency, name scope in errors, differentiate empty variants — carries into dashboard design without modification. What Rung 7 adds is the upstream design question: before any state can be designed, you have to know what question the dashboard is answering and what action it is meant to provoke. A chart with a beautifully handled loading skeleton is still useless if it is answering the wrong question. The next rung starts there.
