# Lesson 2 — Reading the Workflow Before Drawing Screens

> **You cannot design the page until you know the job**: map the operator's work as a task sequence annotated with frequency and stakes, and every screen decision that follows becomes obvious.

**Tier:** Beginner  ·  **Lesson handle:** A task inventory for one operator role — each task tagged with frequency, stakes, and screens touched, plus notes on the spreadsheet/manual workarounds the user relies on.

---

## Intuition

Imagine you have been hired to choreograph a Broadway musical. You sit down, open your notebook, and immediately start sketching a beautiful pose for the lead actress — arms extended, head tilted just so, lit dramatically from the left. You spend two hours on it. It is a genuinely lovely pose.

Then the director walks over and says: "She opens the show running from the back of the house through the audience, climbs onto the stage, hands a letter to the tenor, rushes offstage to change costume, and is back in thirty seconds for the ensemble number."

Your pose has nowhere to live. It was designed for a photograph, not for a dance.

This is the exact trap that claims most enterprise UX projects. A designer sits down and asks, "What should this screen look like?" — and produces something handsome, consistent with the design system, even user-tested — but designed for a pose, not a dance. The dance is the workflow: a goal that an operator carries across multiple screens, multiple sessions, and often multiple people, over hours or days. The pose is a single screen interaction, frozen in time.

Consumer UX mostly deals in poses. Someone lands on a product page, makes a decision, checks out. The whole journey fits in a single session and often a handful of screens. You can design by optimizing each screen independently and get most of the way there.

Enterprise UX is choreography. A claims adjuster processing an insurance case opens the claim list, picks up where she left off yesterday, cross-references a policy document in another tab, updates a field, routes the case to a specialist, notes a follow-up date, moves to the next case, and comes back two days later when the specialist responds. That is not a screen. It is not even a session. It is a workflow — and if your design does not honor the shape of that workflow, every individual screen can be polished and the whole thing can still be a disaster.

The task inventory is the choreographer's score. Before you sketch a single frame, you list every move the dancer has to make, how often she makes it, and what goes catastrophically wrong if she stumbles. Only then can you start staging.

---

## What's actually happening

### Workflow vs interaction vs page

These three words get used interchangeably on product teams and they should not be, because confusing them is what causes you to design poses instead of dances.

A **page** is a rendered surface. It has components, layout, and content. Designing at the page level means asking: "What does this screen look like and what can you do here?"

An **interaction** is a single user action and its response — clicking a button, submitting a form, toggling a filter. Designing at the interaction level means asking: "When the user does X, what happens?"

A **workflow** is a goal the operator pursues across whatever pages and interactions it takes to complete it. It may span many screens, many sessions, and more than one person. Designing at the workflow level means asking: "What is the operator trying to accomplish, what is the sequence of steps between start and done, and how does the product support or obstruct that sequence?"

The unit of B2B design is the workflow. This is not a philosophical point — it is a practical one. When you design at the page level in enterprise software, you produce screens that are internally coherent but externally broken. Each screen looks reasonable in isolation, but navigating between them is confusing. State does not persist across sessions in ways users expect. Multi-person handoffs have no seams. The product passes usability tests on individual tasks and still drives daily users to distraction.

The workflow lens forces questions that the page lens does not: Where does this task begin — in this product, or somewhere upstream? What does the operator need to remember between step 3 and step 7? Who else touches this record before it is done? What happens when the operator is interrupted halfway through? These questions have design answers, but you can only ask them once you have the workflow map in hand.

### The two governing numbers: frequency and stakes

Once you have a workflow decomposed into tasks, every task gets tagged with two numbers. These two numbers do more work than almost any other input in enterprise UX.

**Frequency** is how many times a task is performed per day, per week, or per quarter. It is the throughput number. A high-frequency task is one the operator does dozens or hundreds of times a day. A low-frequency task might happen once a quarter.

**Stakes** are the cost or consequence if a task goes wrong. A high-stakes task is one where an error causes real harm — financial loss, compliance violation, a patient getting the wrong medication, a shipment going to the wrong address. A low-stakes task is one where an error is annoying but easily corrected.

Frequency and stakes are not correlated. Any of the four quadrants is possible:

- **High frequency, low stakes**: A support agent marking tickets as "read." They do it hundreds of times a day; getting one wrong is trivially fixed. Design for pure speed. Reduce clicks, enable keyboard shortcuts, strip any confirmation dialog.
- **High frequency, high stakes**: A pharmacist verifying a prescription before dispensing. They do it hundreds of times a day, and an error can harm a patient. Design for speed *and* clarity — dense enough to sustain the pace, but structured so the critical fields (drug name, dose, patient) are always dominant and impossible to miss.
- **Low frequency, low stakes**: An operator updating their notification preferences. Happens once a year, inconsequential if wrong. Don't over-engineer. A simple settings page is fine.
- **Low frequency, high stakes**: An administrator decommissioning a tenant's account. Happens rarely, but if done wrong it's catastrophic. Design for guardrails: confirmations, preview of consequences, maybe a two-step or typed confirmation.

These four quadrants map directly to design decisions. The tragedy of enterprise software designed without a task inventory is that teams routinely apply high-friction confirmation dialogs to low-stakes frequent tasks (burning operator time thousands of times a day) and apply zero friction to low-frequency high-stakes tasks (enabling disasters). They do this not from malice but from not having the frequency/stakes map in front of them when they make the decisions.

### Why treating all tasks identically is the classic mistake

Here is a pattern that plays out constantly. A designer is asked to "make the workflow consistent." They establish a universal interaction pattern — let's say a side-panel detail view with a save button. Every action in the product follows this pattern. It is clean, it is defensible, it looks great in the design system presentation.

Now consider the claims processor who closes a status field 400 times a day. Every single one of those 400 actions now requires: click the row, wait for the side panel to animate open, change the field, click Save, wait for confirmation, close the panel. What was a two-click operation (click cell, pick value) has become a six-to-eight step ceremony. At 400 repetitions, the difference between two clicks and eight clicks is thousands of extra actions per day, per person. Multiply by a team of twenty processors. The consistency won a design award and cost the company enormous throughput.

At the other end, the same designer has a "deactivate organization" function that executes instantly with a single button press because that matches the consistent interaction pattern. One mistaken click and an entire customer's account is gone. The low-frequency high-stakes task got speed-optimized for no reason, and the high-frequency low-stakes task got friction-loaded for no reason.

The task inventory is the instrument that catches this before it ships. When you have frequency and stakes written down before you begin, you can visually flag any design decision that applies high-friction to a high-frequency task or low-friction to a high-stakes task and demand a deliberate justification. Without the inventory, you have no instrument — just intuition, and intuition tends toward consistency over correctness.

### Field methods: how to build the inventory

The task inventory is an empirical artifact. You do not build it from requirements documents or user stories. You build it by watching people work.

**Shadowing** is the highest-signal method. Sit with an operator and watch them do a real shift of real work. Do not run a usability test. Do not show them prototypes. Do not ask them to walk you through a hypothetical scenario. Watch them work, silently, for as long as they will allow — ideally two to four hours at minimum. Take notes on every task you observe, the order it happens, how long it takes, and any visible hesitation or workaround.

What you are watching for specifically:

- Which tabs or windows are open? A user with six browser tabs open has a workflow that your product is not containing.
- When do they switch to another application? Every switch is a seam your product has failed to bridge.
- When do they copy-paste between systems? That copy-paste is a manual integration step that your product could own.
- When do they pause and seem to have to remember something? That memory burden is a design failure.
- When do they make an error, even a small one? That is a friction point worth noting.

**Contextual interviewing** is shadowing with narration. After or during observations, you ask questions that open the task structure: "Walk me through what you just did." "What were you looking for there?" "What would happen if that value was wrong?" "Is there a faster way you've found to do this?" "What do you do when X is not available?"

The trap to avoid in interviews is asking about preferences and wishes. "What features would you like?" generates a wishlist. You want a task inventory, which comes from observational questions: "What do you actually do, in what order, how often, and what goes wrong?"

**Returning with a first draft** is the crucial third step. After shadowing and interviewing, synthesize your observations into a draft task inventory — a table of tasks, frequencies, stakes, and screens. Then bring it back to the operators. Not as a presentation — as a working document. "I think I saw you do X about twenty times in a session. Does that sound right? And is that high-stakes or usually fine if you make a mistake?" Operators will correct you, add tasks you missed, and immediately tell you which rows you got wrong on stakes. This revision pass is where the inventory gets accurate.

### Spreadsheet workarounds as gold

Here is the single richest signal you will find in enterprise UX fieldwork: when a user has built a spreadsheet, a personal email folder structure, or a paper printout to supplement your product, they have already designed the missing feature. They have done it badly, without tooling, at the cost of extra manual work every day — but the underlying feature design is correct, because it is driven by their actual task and data.

When you see a spreadsheet, do not dismiss it as "shadow IT" or "working around the system." Sit down and study it. What columns does it have? The columns are the data the task requires. What does the user update in it? Those updates are the state changes the task requires. Who else sees the spreadsheet? The other viewers are the other actors in the workflow. Why does the spreadsheet exist? Because your product either does not have this workflow at all, or has it but makes it so difficult that a spreadsheet is faster.

Spreadsheet workarounds are not a sign of problem users. They are a sign of a problem product. The user's energy in building the workaround is a direct measure of how much they needed that capability. A spreadsheet a team of eight people maintains collaboratively and updates daily is a very loud signal. A spreadsheet one person built for one task and uses occasionally is a quieter signal — still worth noting, but lower priority.

The design move here is translation. Take the spreadsheet columns and ask: why isn't this data in our product? Take the update cadence and ask: why is this state change not in our product? Take the sharing behavior and ask: why doesn't our product support this collaboration? Often the answer reveals a genuine gap in the data model or permission structure that the roadmap has been ignoring.

### Filtering buyer requests against the workflow map

Every enterprise product team deals with this pressure: the buyer or account executive arrives with a list of feature requests from the customer's leadership team. The list is specific and detailed. The customer's leadership team has presented it as urgent. The account manager believes it represents what the customer needs. There is budget attached. Ship the list and the renewal is secure.

The problem is that buyer requests often have no home in the actual daily workflow. Leadership wants a reporting dashboard; the operators want faster inline editing. Leadership wants a mobile app; operators are at desktop workstations all day. Leadership wants SSO integration; operators want bulk import. Leadership's requests are not wrong — they are sincere — but they are drawn from a mental model of the product that is separated from daily use by several layers of organizational distance.

The task inventory is the instrument for having this conversation honestly. When a feature request arrives, you can map it against the inventory: which tasks does this feature support? Is this a task we know operators perform? How often do they perform it? What is the stakes level? If the requested feature maps onto a high-frequency task, it is likely real. If it maps onto a low-frequency task, it may be real but should be prioritized behind higher-frequency gaps. If it maps onto no task in the inventory at all, that is a signal worth investigating before building.

This does not mean buyer requests that lack a task-inventory home are rejected. Sometimes they reveal a workflow gap — a task the operators genuinely perform but you had not captured. Sometimes they are organizational compliance requirements that are not daily-use tasks but must ship for contractual reasons. But the conversation should be: "Here is our task inventory. Where does this request live in it? If it's not here, help us understand the task." That conversation often reveals that the feature request is a solution looking for a problem, or that it is solving a different problem than the team thought.

The courage required here is real. Telling an account executive that a feature request from a customer's VP does not map onto any operator task in your inventory is a difficult conversation. The task inventory gives you the ground to stand on. Without it, you are arguing from opinion against authority. With it, you are presenting evidence about how operators actually spend their day.

---

## The workflow (copy this)

Follow these steps each time you begin a design project involving a new operator role, a new workflow, or a part of the product you haven't personally observed in use.

**Step 1: Identify the operator role.**
Name the specific role you are designing for. "User" is not a role. "Claims adjuster," "dispatch coordinator," "billing specialist," "tier-2 support agent" — these are roles. A product may have several; start with the role that spends the most time in the product.

**Step 2: Schedule a shadowing session.**
Book two to four hours with someone in that role doing real work. Explain that you will be watching, not testing them — you want to understand the job, not evaluate performance. If the role handles sensitive data, work with compliance to get appropriate access. Bring only a notebook or a text editor. Do not bring prototypes or mockups; they contaminate observation.

**Step 3: Observe and note every task.**
While shadowing, record every distinct action the operator takes. Do not filter for "product-relevant" actions yet — you want the full picture. Note every application switch, every copy-paste, every piece of paper consulted, every verbal communication with a colleague. Time rough durations on major tasks.

**Step 4: Note every friction signal.**
Mark any moment where the operator hesitates, makes an error, asks a colleague for clarification, or visibly works around something. These friction signals will become the highest-value entries in your inventory.

**Step 5: Note every workaround.**
Catalog every spreadsheet, sticky note, paper printout, or parallel system the operator maintains alongside your product. For each one, record what columns/sections it has and why it exists.

**Step 6: Conduct a brief contextual interview.**
At the end of the session (or during natural pauses), ask: "What are the five things you do most often?" "What are the things where a mistake is really costly?" "What takes longer than it should?" "Is there anything you do in a spreadsheet or another tool that you wish you could do here?" Listen for tasks, not features.

**Step 7: Draft the inventory.**
Open a spreadsheet or table. One row per task. Columns: Task Name, Frequency (times/day or times/period), Stakes (Low / Medium / High, with a one-line note on why), Screens Touched (which parts of the product are involved), Workaround Used (if any), and Notes. Aim for completeness over elegance — a raw first draft with thirty rows is more useful than a polished three-row summary.

**Step 8: Return and validate.**
Bring the draft inventory back to the same operator (and one or two others in the same role if possible). Walk through each row: "Does this task name capture what you actually do?" "Does twenty times a day sound right?" "High stakes — you said an error here could cause X — is that still your experience?" Correct, add, and remove based on their responses.

**Step 9: Flag the design-priority rows.**
Color-code or tag the rows: high-frequency tasks get one flag, high-stakes tasks get another. Any task that is both high-frequency and high-stakes gets both flags and becomes your immediate design priority. Any task with a workaround noted gets an additional flag for gap analysis.

**Step 10: Filter incoming requests against the inventory.**
Before adding any feature to your design scope — from any source — find its row in the inventory. If it is not there, ask why before proceeding.

---

## Produce the artifact

The task inventory is a table. Copy this template and fill it for one operator role. The Notes column is where you write what you observed — workarounds, friction signals, verbal comments from the operator. Keep it honest and granular; a sanitized inventory is less useful than a messy accurate one.

```
TASK INVENTORY — [Role Name] — [Product Name]
Observed: [Date]  |  Observer: [Your Name]  |  Duration: [X hours]
Operator: [Anonymous ID or first name only]  |  Team size: [N people in this role]

| # | Task Name                        | Frequency        | Stakes  | Stakes Note                              | Screens Touched                        | Workaround?                     | Notes / Friction Signals                                 |
|---|----------------------------------|------------------|---------|------------------------------------------|----------------------------------------|---------------------------------|----------------------------------------------------------|
| 1 | Open and triage incoming queue   | ~40x/day         | Low     | Routing errors self-correct next cycle   | Queue list, record detail              | None                            | Operator sorts by arrival time manually each morning     |
| 2 | Update case status               | ~80x/day         | Medium  | Wrong status delays downstream actor     | Record detail > status field           | None                            | Requires 4 clicks; operator wants inline edit            |
| 3 | Attach supporting document       | ~15x/day         | High    | Missing doc causes compliance failure    | Record detail > attachments tab        | Emails file to self as reminder | Upload UI sometimes fails silently; operator checks twice|
| 4 | Route case to specialist         | ~10x/day         | High    | Wrong routing causes SLA breach          | Record detail > assignment panel       | Sticky note of specialist names | No search in assignee dropdown; scrolls long list        |
| 5 | Generate end-of-day summary      | 1x/day           | Low     | Minor; reviewed by supervisor informally | Reports > export                       | Excel export + manual format    | Exports all columns; operator deletes 12 before sending  |
| 6 | Merge duplicate records          | ~3x/week         | High    | Data integrity risk                      | Record list > merge tool               | None                            | Merge tool is in Settings not Records — hard to find     |
| 7 | Update billing code              | ~5x/day          | High    | Billing error affects revenue            | Record detail > billing tab            | Separate billing spreadsheet    | Product field and spreadsheet sometimes disagree; manual reconciliation weekly |
| 8 | Close completed case             | ~30x/day         | Medium  | Premature close causes reopening cost    | Record detail > close action           | None                            | Confirmation modal always appears; operator wants it gone for bulk close |
| 9 | Pull a case for audit review     | ~1x/month        | High    | Compliance requirement                   | Record detail > audit log tab          | None                            | Audit log exists but no export; screenshot workaround    |
|10 | Configure personal notifications | 1x/quarter       | Low     | No meaningful consequence               | Settings > notifications               | None                            | Fine as-is                                               |

WORKAROUND SUMMARY
- Billing spreadsheet (row 7): maintained by all 8 operators; updated daily; 3 columns (case ID, billing code, last verified date). GAP: product billing field has no "verified" state and no audit trail.
- Excel export + reformat (row 5): operator spends ~10 min/day on this. GAP: no saved report configuration; no column hiding in export.
- Sticky note of specialist names (row 4): operator maintains a physical list of 12 specialists and their case types. GAP: no specialty tags or filtering on the assignee dropdown.

FREQUENCY/STAKES FLAGS
High-frequency (≥20x/day): rows 2, 8, 1
High-stakes: rows 3, 4, 6, 7, 9
Both: (none in this snapshot — row 2 is medium stakes at high frequency; worth revisiting)
Immediate design priority: row 2 (80x/day, medium-high stakes, known friction), row 3 (15x/day, high stakes, silent failure), row 4 (10x/day, high stakes, broken discoverability)
```

The artifact is not a deliverable to present to stakeholders. It is a working instrument you and your team use to make every subsequent design decision. Keep it in a shared location, update it when you learn more, and reference it every time a feature request arrives or a design debate occurs.

---

## Pitfalls

**Pitfall 1: The wishlist instead of the task list**
The tell: Your "research output" is a list of features users said they want. "They asked for better reporting," "they want a mobile app," "they said onboarding was confusing." These are requests, not tasks.
Fix: Rerun your interview questions. Replace "what would you like?" with "walk me through what you did yesterday morning." Every feature request a user offers should map back to an observed task before it enters the inventory. If you cannot find the task, you do not yet understand the request.

**Pitfall 2: Ignoring frequency and collapsing all tasks to equal weight**
The tell: Your inventory has a list of tasks but no frequency column, or frequency is listed but never referenced in design decisions. Every task gets the same interaction pattern.
Fix: Before any design review, require a frequency annotation on the tasks being designed for. If a proposed interaction pattern adds two steps to a task, calculate the daily cost across the team: (extra steps) x (times/day) x (team size). Make that number visible. It usually changes the conversation.

**Pitfall 3: Designing for the demo path, not the daily path**
The tell: Your design looks great in a five-minute demo. The happy path is smooth. But operators report that the edge cases — partial data, interrupted flows, error states — are where they spend most of their real time.
Fix: During shadowing, specifically note the percentage of the operator's time spent on non-happy-path situations. In most high-volume enterprise roles, the "happy path" may represent less than half of actual work time. The errors, the exceptions, the interruptions are the design surface. Tag every inventory row with "happy path only" or "includes exception handling" and ensure your design covers both.

**Pitfall 4: Missing the cross-session and multi-person nature of the workflow**
The tell: Your design treats each task as self-contained within a single session. There are no "resume where I left off" states, no clear handoff points between actors, no indication of what another person has done to a record.
Fix: For every high-frequency or high-stakes task, explicitly ask: does this task ever span multiple sessions? Does anyone else touch this record between when the operator starts and when they finish? If yes, your design needs to model the intermediate states — a record that is "in progress," a handoff that is "awaiting specialist," a case that is "returned with comments." These states are not edge cases; they are the workflow.

**Pitfall 5: Trusting stated process over observed process**
The tell: You skipped shadowing and based the inventory on a process document the operations manager gave you, or on what the buyer described in a sales call.
Fix: Stated process and observed process almost always diverge. The operations manual describes how the work is supposed to happen. Shadowing reveals how it actually happens. Operators develop shortcuts, workarounds, and informal conventions that are never in the documentation but represent the true operating reality. A process document can seed your first draft; it cannot replace observation. If you cannot shadow — if the data is too sensitive, the operators too distributed, the timelines too short — compensate by interviewing multiple people and specifically asking "what actually happens" versus "what the process says should happen."

**Pitfall 6: Capturing tasks but forgetting to map the screens**
The tell: Your inventory lists tasks and frequencies but the "screens touched" column is empty or says "the app." You cannot trace any specific design decision back to an inventory row.
Fix: For each task, trace every screen or view the operator visits from start to done. This column is what transforms the inventory from a research artifact into a design instrument. It is what lets you say, "Three of our top-five daily tasks all route through the record detail view — that view needs to carry its design weight." Without the screen mapping, you have frequency data but no design leverage.

---

## Terms used

- **Workflow** — a goal an operator carries across multiple screens, sessions, and sometimes multiple people; the true unit of B2B design, as distinct from a single page or interaction.
- **Task inventory** — a catalog of an operator's tasks, each tagged with frequency, stakes, and the screens it touches; the starting artifact you produce before designing any screen.
- **Frequency** — how many times per day or period a task is performed; high-frequency tasks justify aggressive speed and density optimization; low-frequency tasks justify simpler, less optimized patterns.
- **Stakes** — the cost or consequence if a task goes wrong; high stakes justify confirmation, guardrails, and friction even at the cost of speed.
- **Expert daily user** — the resident operator who lives in the product all day, every day; the primary audience B2B UX optimizes for, valuing speed, density, and predictability over onboarding and delight.
- **Spreadsheet workaround** — a manual or spreadsheet-based process a user has improvised to fill an unmet need; a strong signal of a missing or broken workflow in the product.
- **Stakeholder roles (buyer / admin / daily user)** — the three distinct people in B2B: the buyer who signs the contract, the admin who configures the product, and the daily user who lives in it; their incentives and requests diverge, and feature requests from buyers must be filtered against the daily user's actual task inventory.
- **Information density** — how much usable information and control is packed per screen area; the task inventory's frequency data is what tells you how aggressively to push density for a given surface.
- **First-time visitor** — the consumer-style audience B2B is not designed for; the mistake of designing for their needs (onboarding whitespace, friendly empty states, progressive disclosure by default) comes from not having a task inventory that shows how different the expert daily user's demands are.

---

## Going deeper

**Read:**
- Any resource on contextual inquiry as a research method will deepen the shadowing and interviewing techniques described here. The method was formalized in the field of human-computer interaction and the underlying principles — observe first, interpret second, validate with the observed — are consistent across its treatments.
- Look for case studies of enterprise redesigns that describe "before and after" task analysis. The before stories are almost always about designing without a task inventory; the after stories are about discovering frequency data that reordered design priorities.

**Practice:**
- Pick any enterprise product you have access to — your expense reporting tool, your CRM, your project tracker. Spend one focused hour watching yourself use it and noting every task you perform, how many times you perform it per day, and what you find yourself doing in parallel (spreadsheets, copy-paste, mental notes). Build a five-row inventory from that self-observation. Notice how quickly the frequency column reorders what you would prioritize fixing.
- Take a recent feature request from a stakeholder and attempt to map it to a task in a hypothetical inventory. If you cannot identify the task, write down the questions you would need to ask during shadowing to either find the task or confirm it does not exist.

**Bridge to Rung 3:**
The task inventory will almost immediately reveal that a large portion of your high-frequency tasks revolve around one surface: the list of records. The operator opens the queue, scans the list, sorts it, filters it, identifies the next item to act on. Every enterprise app has a version of this surface, and it is where operators spend an enormous fraction of their day. Rung 3 is entirely about designing this surface — the data table — to survive real volume, real operator expertise, and the full range of things operators need to do to a list. Before moving on, take your task inventory and count how many rows touch "list view," "queue," "table," or equivalent. That count will tell you exactly how important Rung 3 is for your specific product.
