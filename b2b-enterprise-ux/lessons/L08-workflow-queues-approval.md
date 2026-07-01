# Lesson 8 — Workflow, Queues, and Approval UX

> **The baton must never hit the ground:** Enterprise software exists to move work between people — design the handoffs as explicitly as the happy-path screens.

**Tier:** Advanced  ·  **Lesson handle:** An approval-workflow design for a real process — the state-machine diagram, the reviewer queue with triage affordances, and explicit handling of SLA timers, escalation, delegation, audit trail, and the concurrent-grab race.

---

## Intuition

Picture a relay race. Four runners, one baton. The race isn't won in the straightaways — it's won or lost in the exchange zones. A runner can be the fastest human alive, and it doesn't matter if the next runner wasn't ready, didn't know the handoff was coming, or reached out at the wrong angle and the baton spun to the track.

Most of what enterprise software actually does is run relay races. A purchase request travels from the employee who submitted it, to their manager who approves dollar amounts under a threshold, to finance who approves above the threshold, to procurement who places the order, to accounts payable who closes it when the invoice arrives. The "work" of each individual leg is often trivial — review, click, approve. The catastrophic failure modes are almost all in the exchange zones: nobody knew the baton was in their court. It sat in a queue unseen. Two reviewers grabbed it simultaneously and both acted. The SLA expired because the assigned reviewer was on vacation and nobody was notified. The audit found a gap in the record that nobody could explain.

Or think about a hospital handoff — a patient transferring from the ER to the ICU. Hospitals have spent decades engineering the handoff: a verbal summary, a written transfer note, a physical chart that travels with the patient, a receiving nurse who confirms receipt. Every step is deliberate because the cost of a missed handoff is measured in lives. Enterprise software rarely has stakes that high, but the design principle is identical. The handoff must be explicit, visible to both parties, and the system must track the baton's location continuously. "I thought you had it" is not an acceptable failure mode.

This lesson is about designing those exchange zones deliberately.

---

## What's actually happening

### The state machine is the backbone

Before you design a single screen for an approval workflow, you need to draw the state machine. A state machine is simply a list of the states a record can occupy, combined with the allowed transitions between them, who can execute each transition, and what each transition requires.

Every workflow already has a state machine — it's just usually implicit and living in peoples' heads. The senior manager knows that after she approves, it goes to finance, but that knowledge isn't represented anywhere in the product. New employees learn it from a colleague or by stumbling. When the senior manager leaves, the knowledge walks out with her.

Making the state machine explicit is the single highest-leverage act in workflow design.

**States a record can occupy** form the status lifecycle. A vendor invoice might move through: Draft, Submitted, Pending Manager Approval, Pending Finance Approval, Approved, Sent to Procurement, PO Issued, Goods Received, Invoice Matched, Paid, Closed, Rejected, or On Hold. That's not a list of things your designers made up — it's a description of where responsibility sits at each point. At "Pending Manager Approval," the manager is responsible. At "Invoice Matched," AP is responsible. Making this explicit in the UI means showing the current state clearly, naming who owns it, and surfacing the single next action unmistakably.

**Who can transition a record** is not the same as who can see it. The employee who submitted a request should be able to see its current state and history, but they cannot approve their own request. Finance can see everything, but their approval authority only activates after manager approval — they cannot shortcut the sequence. These constraints are not implementation details to handle in the backend invisibly; they need to be visible in the UI. If a button is greyed out, the user needs to know why. "Requires manager approval first" is information. "Disabled" is not.

**What each transition requires** varies by transition. Some are lightweight: a single click plus an optional comment. Others are heavyweight: a required comment explaining the decision, an attachment for supporting documentation, a digital signature captured for compliance, or a dollar-amount confirmation field to prevent accidental high-value approvals. These requirements must be surfaced at the point of the transition — not buried in a policy document, not silently enforced on the backend. If a comment is required, the comment field needs to appear as part of the approval action, not as an afterthought or error after the user has already tried to submit.

**The current state and single next action must be unmistakable.** This sounds obvious and is violated constantly. Users open a record and see a list of status history at the bottom of the page and a panel of buttons on the right, none of which is visually differentiated. The expert daily user who lives in this product will eventually learn the sequence. The reviewer who touches this workflow once a week will not. Design for the once-a-week reviewer's cognitive load by making the current state the most prominent piece of information on the record, and by surfacing exactly one primary action (the correct next step) rather than an array of equally-weighted buttons.

### Unclear ownership stalls work

There is a particular failure mode that kills throughput in approval workflows, and it is so common it has a name inside organizations: work sitting in "pending" purgatory. Nobody is sure whose turn it is. The submitter thinks they're waiting on the manager. The manager thought they already approved it and it was moving forward. Finance never saw it at all. The SLA expired three days ago.

This happens because ownership of a work item is ambiguous at every handoff. The system transitions a record from one state to another, but nobody receives a clear notification that names them as the responsible party, and nobody can look at the record and see definitively whose court the ball is in.

The design fix is a two-part commitment. First, every record must show clearly who currently owns it — not just the state name, but the person or role responsible. "Pending Finance Approval" with no further context is weaker than "Waiting for: Finance Team — assigned to Sarah Chen." Second, every handoff must generate a targeted notification that says "This item is now yours to act on," not a generic system email that gets filtered into a folder nobody reads.

Ownership clarity is not decoration. It is the mechanism by which handoffs complete.

### The reviewer's volume problem

A first-time encounter with an approval workflow might involve reviewing one or two items at a time. That is not the actual workload. A regional finance manager might open her queue on Monday morning to find 47 items awaiting approval, a mix of routine expense reports and non-routine vendor contracts. A compliance reviewer at a financial institution may process hundreds of items daily. The design that works for one item does not scale to fifty, and the design that works for fifty does not scale to five hundred.

The reviewer queue is therefore a triage surface, and it must be designed with triage mechanics in mind.

**Keyboard navigation** is not optional at volume. A reviewer who can move through a queue entirely via keyboard — arrow keys to move between items, a single keystroke to approve or reject, a modifier key to flag for later — can process items at a fundamentally different rate than someone reaching for the mouse between each item. This is one of the clearest cases in enterprise UX where keyboard operability is not an accessibility accommodation but a core throughput feature for the expert daily user.

**Bulk approve and reject** serve the category of items that are obviously fine. The expense reports that are all within policy, all have receipts attached, all come from trusted submitters. Forcing a reviewer to open each one individually and click through a confirmation flow is a tax on their time that produces no additional safety. Bulk action for obvious cases, with an affected-count confirmation, handles this category. The key design decision is scope clarity: when the reviewer selects all and bulk-approves, does that mean the current page or all matching records? This ambiguity must be made explicit — see the pitfalls section.

**Filters and saved views** let a reviewer carve their queue into manageable batches. "Show me only items over $10,000 first" or "Show me only the items approaching their SLA deadline" or "Show me the vendor contracts, not the expense reports." These are not nice-to-haves — they are how a reviewer imposes order on volume and ensures the highest-stakes or most-time-sensitive items get attention first. Pre-built saved views for common triage strategies reduce the setup cost of this discipline.

**The detail view that clears-and-advances** is a queue UX pattern that deserves specific attention. When a reviewer opens an item from the queue, reviews it, and takes an action, they should be returned to the queue at the same position they left — not dropped back to the top. Better still: the queue panel should stay visible alongside the detail view so the reviewer never loses context about what's next. After completing an action, the system advances to the next item automatically. This "clear-and-advance" interaction maps to how a human would work through a physical pile: finish one, pick up the next without reorganizing the pile.

### SLA timers and what happens when they expire

A service-level agreement timer represents a contractual or operational commitment that an item will be acted on within a defined window. Showing the timer is straightforward: a clock or countdown displayed on each item in the queue. What matters more is what the system does as the deadline approaches and what happens when it expires.

**Approaching deadline** should trigger escalating visual urgency — a neutral display at 50% time remaining, a yellow warning at 25%, a red alert at 10% — paired with a notification to the responsible reviewer. Not a polite reminder buried in a daily digest: a direct, timely notification that names the item and the time remaining.

**Expired SLA** should trigger automatic escalation if the transition hasn't happened. Escalation means routing the item to a designated fallback person or team with a notification that explains what happened. This escalation path must be configured in advance — it cannot be invented at the moment of expiry. The UI for configuring escalation rules belongs in the workflow configuration, not as a runtime decision.

Escalation without notification is theater. The escalated item sitting in the fallback reviewer's queue with no indication that it's escalated, no explanation of why, and no urgency signal is just moving the problem. The escalated item needs a visual marker ("Escalated — original reviewer: J. Smith") and the fallback reviewer needs a notification that names the escalation context.

### Delegation and the out-of-office problem

Approval workflows assume their actors are present. When they're not, the workflow stalls unless there is a designed mechanism for absence.

Delegation lets a reviewer temporarily transfer their approval responsibilities to a designated colleague for a specified period. The key design decisions are: where delegation is configured (a user setting, not a workflow admin action), how the delegated items appear to the delegate (ideally in their own queue with a clear marker showing "delegated by J. Smith"), and how re-delegation is prevented (a delegate should not be able to further delegate — that way lies infinite chain games).

The delegation configuration screen needs to be findable by a non-admin user under time pressure — someone leaving for vacation on Friday afternoon. It should not require an IT ticket.

### The audit trail

In most enterprise contexts, the audit trail is not a nice-to-have. It is a compliance requirement. Who approved this? When? Did they review the attached supporting documentation? Was there an override? Was there an escalation? These questions get asked during audits, legal discovery, and internal investigations.

The audit trail is an immutable record of every state transition, who triggered it, when, what they saw at the time (or at least what they attested to seeing), and any comments or attachments that accompanied the action. "Immutable" means read-only: approved items should not be silently deletable or editable in ways that don't leave a trace.

From a UX perspective, the audit trail needs to be readable by a human, not just a system log. A chronological list of events in plain English ("Sarah Chen approved this request on June 12 at 2:34 PM — amount: $4,200 — comment: 'Approved per Q2 budget allocation'") is an audit trail. A list of event codes and timestamp integers is a database log that happens to be exposed in the UI.

The audit trail also serves a secondary purpose: when a reviewer is looking at an item they didn't handle from the beginning, the history tells them everything they need to catch up. What was the original submission? Who already reviewed it? What questions came up? What was resolved? This is the context panel that lets a reviewer make a good decision without having to track down the submitter.

### The concurrent-grab race

This is the most subtle and most damaging failure mode in multi-reviewer queues: two reviewers see the same unassigned item, both open it, both review it, and both act on it. The result is either a double-approval (a PO gets issued twice), a conflict (one approved, one rejected), or a data corruption (the second write clobbers the first and the record reflects only the second reviewer's action with no trace of the first).

The concurrent-grab race is so common in undesigned systems that teams often "solve" it by manually assigning items to specific reviewers before they enter the queue. That solution works but creates a new bottleneck: someone has to do the assignment, and if they're out, nothing moves.

The designed solution is optimistic locking combined with a soft-claim mechanism. When a reviewer opens an item, the system immediately soft-claims it — a lightweight flag that says "this item is currently being reviewed by J. Smith." Other reviewers can see the claim and can see who holds it, but the item is visually marked as in-progress. If the first reviewer takes an action, the claim resolves. If they abandon the item (close the tab, get interrupted), the claim expires after a short timeout — usually a few minutes — and the item returns to the unclaimed pool.

The visual treatment of a claimed item matters. "In Review by J. Smith" is informative. Silently hiding the item from other reviewers' queues is dangerous — if the claim expires or the reviewer abandons the item, nobody knows to pick it up. Showing the claim openly, with a visible timeout, is better than hiding it.

If two reviewers somehow both complete an action (a race condition tight enough that the soft-claim didn't prevent it), the second action should receive a conflict error that explains what happened: "This item was already approved by J. Smith at 2:34 PM. Your action has not been saved." This is a pessimistic update for the conflict case.

### Notifications that move work versus notifications that inform

There is a category of enterprise notification that is purely informational: "Your request has been received." "Your application status has changed." These notifications close a loop and satisfy the submitter's anxiety, but they don't require any action.

There is a separate category that is operational: "You have a new item requiring your approval." "This item's SLA expires in 2 hours." "This item has been escalated to you." These notifications are the mechanism by which the baton passes between runners. If they don't land, or land without urgency, or land in a channel the recipient doesn't monitor, the handoff fails and the race is lost.

Operational handoff notifications need: a direct channel (email plus in-app, not just one), a subject line or header that names the required action and the item, a time element if one is relevant, and a deep link to the item so the reviewer can act in one click without having to navigate to the queue and find it.

"You have new items in your approval queue" is a weak handoff notification. "Finance Approval Required: Vendor Contract — Acme Supplies — $48,000 — expires in 6 hours" is a strong one. The difference is specificity. Specificity is what triggers action.

---

## The workflow (copy this)

This is the process for designing an approval workflow for a real enterprise process. Work through it in order.

**Step 1 — Name the process and its actors.**
Write one sentence naming the process ("Purchase Request Approval"), then list every role that touches a work item during its lifecycle — who submits, who reviews at each stage, who can override, who gets notified without acting. Roles, not individuals. Distinguish between actors who advance the work item and actors who are merely informed.

**Step 2 — Map every state the record can occupy.**
Write them out as a list. Start with the obvious happy-path states (Draft, Submitted, Approved, Closed) and then enumerate the exception states (Rejected, On Hold, Escalated, Expired, Withdrawn, Cancelled). A state is any point where the record sits waiting, either for human action or for an event. If you find states that feel like the same state with a different label, ask: does a different person own the record in each? Do different actions become available? If yes, they are different states.

**Step 3 — Draw the transitions.**
For each state, enumerate which states it can transition to, who can trigger that transition, and what the transition requires (click only, required comment, required attachment, required dollar confirmation, required signature). Document this as a table or diagram before designing any screens.

**Step 4 — Identify the ownership at each state.**
For every state, answer: which role is responsible for advancing this item? That role is the owner. If ownership is ambiguous ("it depends"), resolve the ambiguity now — ambiguous ownership at design time becomes stalled items at runtime.

**Step 5 — Design the reviewer queue.**
The queue is a table. Design its columns: item identifier, submitter, submission date, current state, time in current state, SLA deadline with visual urgency tier, assigned reviewer (if assigned), claim status (if unassigned). Add filters for state, assignee, SLA status, amount range, or whatever dimensions are operationally meaningful. Add a saved-views mechanism. Add keyboard navigation and bulk-action support for bulk approve/reject of obvious cases.

**Step 6 — Design the record detail view.**
The detail view must show: current state (prominent), current owner (clear), available actions (one primary, others secondary), the full status history as a readable audit trail, any required fields or attachments the current transition demands, and — if relevant — the claimed-by indicator with timeout.

**Step 7 — Design the edge cases.**
SLA timer: where is it shown in the queue? In the detail view? What visual states does it have (nominal, warning, critical, expired)? Escalation: what triggers it, who receives it, what marker appears on the escalated item? Delegation: where is it configured, how are delegated items marked? Concurrent-grab: what is the soft-claim mechanism, what does an in-progress item look like, what error does the second actor receive if a conflict occurs?

**Step 8 — Design the notifications.**
For each state transition, decide: who receives a notification, through what channel, with what content. Use the specificity test: does the notification name the required action, the item, and any time element? Strip informational notifications to brief; make operational handoff notifications specific and prominent.

**Step 9 — Validate with the audit question.**
Ask: if an auditor looked at any item and wanted to reconstruct everything that happened to it — who submitted it, who reviewed it at each stage, what they saw, what they said, and when — could they do that from the UI? If not, design the gap.

**Step 10 — Walk it with a non-expert.**
Sit with someone who touches this workflow occasionally (not daily) and ask them to find an item in their queue, understand what action they need to take, take it, and verify it was recorded. Observe where they hesitate. Every hesitation is a design debt.

---

## Produce the artifact

The artifact for this lesson is the full approval-workflow design document for a real process you choose. It has three components.

```
## APPROVAL WORKFLOW DESIGN: [Process Name]

---

### 1. STATE MACHINE

#### Actors
| Role | Submitter? | Reviewer? | Override? | Notified only? |
|------|-----------|-----------|-----------|---------------|
| [Role] | Y/N | Y/N | Y/N | Y/N |

#### States
| State | Owner Role | SLA? | Notes |
|-------|-----------|------|-------|
| Draft | Submitter | No | Editable; not yet in queue |
| Submitted | Manager | 24h | Enters manager queue |
| Pending Finance | Finance | 48h | Enters finance queue |
| Approved | Procurement | — | Moves to procurement workflow |
| Rejected | Submitter | — | Returned with required comment |
| On Hold | Manager | — | Clock paused; reason required |
| Escalated | Finance Manager | 24h | Triggered by SLA expiry |
| Closed | — | — | Terminal state |

#### Transitions
| From → To | Who Can Trigger | Required Fields |
|-----------|----------------|-----------------|
| Draft → Submitted | Submitter | Completion of all required form fields |
| Submitted → Pending Finance | Manager | Optional comment; amount auto-checked against threshold |
| Submitted → Rejected | Manager | Required rejection reason (min 20 chars) |
| Submitted → On Hold | Manager | Required hold reason |
| Pending Finance → Approved | Finance | Optional comment |
| Pending Finance → Rejected | Finance | Required rejection reason |
| Escalated → Approved | Finance Manager | Required comment |
| Any → Escalated | System (SLA expiry) | Automatic; generates notification |

---

### 2. REVIEWER QUEUE DESIGN

#### Queue Columns
| Column | Notes |
|--------|-------|
| Requester | Full name, avatar |
| Request title | Truncated to 40 chars, full in tooltip |
| Amount | Right-aligned, formatted |
| Submitted | Relative time ("3h ago") |
| SLA deadline | Clock icon + countdown; yellow at 25%, red at 10% |
| Claim status | "Open" or "In Review by [name] (5m remaining)" |

#### Triage affordances
- Keyboard: J/K to move between items, Enter to open, A to approve (with confirmation), R to reject (with required comment), H to hold, Esc to close detail and return to queue position
- Bulk select: checkbox column; "Select all on page" and "Select all [N] matching" with explicit scope label
- Bulk actions: Approve selected, Reject selected (both require affected-count confirmation)
- Saved views: "My queue — due today", "High value (>$10K)", "Escalated items", custom

#### Detail view panels
- Header: state badge (large, prominent), owner label, SLA timer
- Primary action button: single, labeled with the specific action ("Approve Request" not just "Approve")
- Secondary actions: overflow menu (Reject, Hold, Reassign, Request More Info)
- Required fields for current transition: shown inline in the action area
- Audit trail: chronological, plain-English, below the record body
- Claim indicator: "You opened this item [N] minutes ago. It is soft-claimed to you."

---

### 3. EDGE-CASE HANDLING

#### SLA Timer
- Shown in queue as countdown; color-coded
- In-app notification at 25% remaining to assigned reviewer
- Email notification at 10% remaining
- On expiry: automatic escalation, marker added to item, email to escalation target

#### Escalation
- Escalation target: Finance Manager role
- Item gains "ESCALATED" badge in red
- Escalation notification email includes: original SLA, who it was assigned to, how long it sat
- Escalation does not remove original reviewer; they receive a copy of the escalation

#### Delegation
- Configured in user profile settings under "Out of Office / Delegation"
- Fields: delegate (user picker), start date, end date, include-in-flight items (yes/no)
- Delegated items appear in delegate's queue with "Delegated by [name]" badge
- Delegate cannot further delegate
- Delegation auto-expires at configured end date; original owner receives return notification

#### Concurrent-Grab Race
- Soft-claim on open; 5-minute timeout auto-renews on scroll/interaction
- Other reviewers see item as "In Review by [name]" with remaining time; item remains visible (not hidden)
- On conflict (two actors complete simultaneously): second actor receives error: "This item was already [approved/rejected] by [name] at [time]. Your action has not been saved."
- Conflict logged in audit trail

#### Audit Trail Entry Format
"[Full Name] [action] this request on [date] at [time] — [any comment] — [any attachment names]"
Example: "Sarah Chen approved this request on June 12 at 2:34 PM — 'Approved per Q2 budget allocation' — no attachments"

#### Notifications Matrix
| Trigger | Recipient | Channel | Content specificity |
|---------|-----------|---------|-------------------|
| Submitted → Manager queue | Assigned manager | Email + in-app | "[Requester] submitted [Title] ($X) — requires your approval by [date]" |
| Pending Finance | Finance team | Email + in-app | "[Title] ($X) is pending finance approval — [time] remaining" |
| SLA warning (25%) | Assigned reviewer | In-app | "[Title] SLA expires in [N] hours" |
| SLA warning (10%) | Assigned reviewer | Email + in-app | Urgent: "[Title] SLA expires in [N] hours — approve to avoid escalation" |
| Escalation | Escalation target | Email + in-app | "Escalated to you: [Title] ($X) — original SLA missed by [N] hours" |
| Rejection | Submitter | Email + in-app | "Your request [Title] was rejected: [rejection reason]" |
| Approval | Submitter | In-app | "Your request [Title] was approved" |
| Delegation active | Delegate | Email | "[Name] has delegated approval authority to you [date range]" |
```

---

## Pitfalls

**Pitfall 1: Implicit, undocumented states**
The tell: reviewers refer to items as "sort of approved but pending one more thing" or you hear phrases like "it's in a grey area right now." The workflow has states that exist in practice but not in the system, so the system cannot track ownership, trigger SLAs, or produce a meaningful audit trail for those stages.
Fix: Run a state discovery session with actual workflow participants. Ask "what can happen to an item between submission and final resolution?" Keep asking until no new states emerge. Add every discovered state to the state machine, even if it feels minor.

**Pitfall 2: Unclear or absent next-action signaling**
The tell: reviewers open a record and the first thing they do is scan the page looking for what they're supposed to do. The screen has multiple equally-weighted action buttons, or the required action is buried below the fold.
Fix: Identify one and only one primary action for each state-role combination. Give it the highest visual weight on the page. Demote all other actions to secondary affordances. If you find yourself with two equally-important primary actions, ask whether the state machine needs an intermediate state to separate them.

**Pitfall 3: Queue with no bulk action or keyboard triage**
The tell: a reviewer processing 50 items a day opens each one individually, clicks through the action, waits for the confirmation, is returned to the queue, and repeats. You calculate that this takes 3 minutes per item and they have 50 items — that's 2.5 hours of mechanical clicking.
Fix: Add keyboard navigation and bulk approve/reject for obvious cases. Segment the queue so reviewers can quickly identify the "obviously fine" bucket and clear it with a single bulk action, reserving detailed review time for the complex cases.

**Pitfall 4: No concurrency handling (double-approval)**
The tell: two reviewers both acted on the same item in the same 30-second window. The second approval was logged but the first reviewer has no idea it happened. A duplicate PO was issued and nobody caught it until the invoice arrived.
Fix: Implement the soft-claim mechanism on item open. Show the claim visibly to other reviewers. Handle the conflict case with a clear error message and audit log entry. Do not silently let the second write overwrite the first.

**Pitfall 5: SLA with no escalation path**
The tell: the SLA counter reaches zero. The item turns red in the queue. Nobody does anything because the reviewer is still out of office and nobody configured a fallback. The item sits in expired-SLA red indefinitely, accumulating more days, as the visual urgency loses meaning because everything is red.
Fix: SLA without escalation is a decoration, not a control. Every SLA must have a configured escalation target. The escalation must be automatic on expiry, not dependent on a supervisor noticing the red items in the queue.

**Pitfall 6: No audit trail, or an audit trail no human can read**
The tell: a compliance question arrives: "Who approved this on March 3rd and what did they see at the time?" The only answer is "we can check the database" or the audit trail exists but is a wall of technical log entries that requires interpretation.
Fix: Design the audit trail as a human-readable narrative. Every entry should be plain English: who, what action, when, with what comment. Reviewers should be able to reconstruct the full decision history of any record from the UI without database access.

---

## Terms used

- **State machine** — an explicit model of the states a record can occupy, who may transition it, and what each transition requires; the backbone of workflow UX.
- **Status lifecycle** — the ordered set of states a record moves through (e.g. submitted, in review, approved, closed).
- **Approval queue** — a list of items awaiting a reviewer's decision, designed for high-volume triage.
- **Triage** — rapidly clearing a high-volume queue using keyboard navigation, bulk actions, filters, and saved views.
- **SLA timer** — a service-level deadline tracked per item, often driving escalation when it expires.
- **Escalation** — routing an item to a higher authority or alternate handler when it stalls or breaches an SLA.
- **Delegation** — temporarily handing a reviewer's responsibilities to another person, e.g. during absence.
- **Audit trail** — an immutable record of who did what and when, required for accountability in enterprise workflows.
- **Concurrent-grab race** — the situation where two reviewers act on the same item simultaneously; must be handled to prevent double-approval.
- **Workflow** — a goal an operator carries across multiple screens, sessions, and sometimes multiple people; the true unit of B2B design.
- **Expert daily user** — the resident operator who lives in the product all day, every day; the primary audience B2B UX optimizes for, valuing speed, density, and predictability over onboarding and delight.
- **Keyboard operability** — full ability to use the product without a mouse, critical for high-frequency expert work.
- **Bulk operation** — an action applied to many selected records at once; requires an affected-count, destructive-scope confirmation, and partial-failure reporting.
- **Partial success / partial failure** — the outcome where some records in a bulk job succeed and others fail; must be reported honestly with a retry path for the failures.
- **Optimistic update** — reflecting a change in the UI immediately before the server confirms, rolling back if it fails; trades correctness latency for perceived speed.
- **Pessimistic update** — waiting for the server to confirm a change before reflecting it in the UI; safer for high-stakes edits.
- **Saved view** — a stored configuration of filters, sort, and columns a user can recall in one click.
- **Select-all-across-pages** — multi-select semantics where 'select all' spans the entire matching set, not just the current page; must be made explicit to avoid scope surprises.
- **Multi-tenancy** — serving multiple isolated customer organizations from one product, a baseline enterprise constraint.

---

## Going deeper

**Read:**
- Study the design literature on physical-world queue management systems (airport check-in, hospital triage, call-center routing) for analogies that translate directly to enterprise queue UX — the physical discipline is decades ahead of the software discipline on concurrency and handoff design.
- Read your organization's compliance or legal team's audit requirements document before designing any workflow that touches financial, HR, or healthcare data. The audit trail is often a compliance artifact, not just a UX convenience, and the requirements are specific.

**Practice:**
- Take any enterprise software you use that has an approval workflow (expense reporting, procurement, HR onboarding) and attempt to draw its state machine. How many states can you find? How many transitions? Which states have unclear ownership? What happens when someone is out of office?
- Process 20 items in a queue you currently have access to and time yourself. Calculate the per-item time. Now calculate what it would be with keyboard navigation and bulk actions for the obvious subset. The gap is your design ROI.

**Bridge to Rung 9 — Admin, Roles, Permissions, and the Power-User Layer:**
The approval workflow you designed in this lesson operates within a permissions system: the manager can only approve items under a certain dollar threshold; the finance reviewer can only see items in their region; the escalation target is whoever holds the Finance Manager role, not a specific person. All of that is configured in an admin layer. Rung 9 is about designing that admin layer — roles and permissions UI that stays legible as it scales, settings inheritance across org/team/user levels, safe impersonation for support access, and the full power-user kit of keyboard shortcuts, command palette, density tiers, and saved views that makes the expert daily user faster than any first-time visitor ever could be.
