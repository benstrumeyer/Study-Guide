# Acting on Data: Row Actions, Bulk Operations, and Inline Edit

> **A table that only displays is half a product**: the real work happens when you design the verbs — what operators can do to each row, many rows at once, and individual cells — with honesty about scope, stakes, and failure.

**Tier:** Novice  ·  **Lesson handle:** The action layer for one table: row actions and placement, multi-select with explicit select-all-across-pages semantics, one bulk operation with confirmation and partial-failure reporting, and one inline-edit field with its update model and rollback.

---

## Intuition

Picture a warehouse manager standing in front of a wall of shelving. Every shelf is labeled, every bin is in order, inventory counts are accurate. It looks impressive. But nothing moves until someone reaches out and acts: picks an item, moves it to a different shelf, marks a bin as depleted, flags a row for reordering.

A data table without a well-designed action layer is exactly this warehouse: beautiful, organized, inert. The operator can see everything and do nothing. The moment you add verbs — Edit, Archive, Reassign, Export, Delete — the table graduates from a display device into a work surface. That transition is what this lesson is about.

Now extend the analogy. Imagine the warehouse manager needs to reclassify an entire category of parts — not one at a time, but all three thousand items with a "Grade B" tag. She could walk the floor for a week, updating them individually. Or she could issue a single reclassification order covering the full set, get a confirmation slip back listing how many items were updated and which five couldn't be reached because their bin codes were corrupt, and fix just those five. That is bulk operations done right.

And then there is a third scenario: she walks past a shelf, notices the count on one bin label says 40 but she can clearly see only 12, and she just... corrects it in place, on the label, without filling out a full inventory adjustment form. That is inline editing: the right answer for low-stakes, isolated corrections where opening a full form would be comic overkill.

Three distinct mechanics — row actions, bulk operations, inline edit — each with its own design decisions, its own failure modes, and its own contract with the operator about what "applying this change" actually means.

---

## What's actually happening

### Row actions: the verb layer on a single record

Every row in a business table represents an object — an invoice, a user account, a support ticket, a shipment. Objects have verbs. The design question is not "should we have verbs?" but "which verbs go where, and in what order?"

**Primary inline actions** are the one or two things an operator does to a given record type most of the time. For a ticket table, that might be "View" or "Open." For a user table, it might be "Edit." These earn a persistent slot in the row — a text link, a small button — because the cost of hunting for them a hundred times a day is unacceptable.

**Secondary actions** go behind an overflow menu, typically a three-dot or kebab icon at the right edge of the row. These are real, legitimate actions — "Reassign," "Export PDF," "Clone" — but they happen less frequently. They do not deserve permanent visual real estate. The overflow menu gives them a home without cluttering the row. Every row in the table should show the same overflow menu structure, in the same order, with the same labels. The expert daily user navigates these menus by muscle memory. If "Archive" is the fourth item in the overflow for customer records but the second item for supplier records, that memory is wrecked.

**Destructive actions** — Delete, Permanently Remove, Revoke — have a special requirement: they must be visually separated from everything else and positioned where a momentary misclick will not trigger them. There is a real design pattern for this: put a visual gap or divider above the destructive action in the overflow, and consider a brief pause before confirming deletion even when the user knowingly clicked it. A delete that lives right next to "Export" will eventually be triggered by accident. The frequency of use multiplied by the consequences of an error is how you calibrate how far away a destructive action should live.

**Consistency is the multiplier.** Each table you design does not live alone. The operator spends their day moving between tables — customers, orders, products, invoices, users. If every table uses the same pattern for where primary actions live, how the overflow is triggered, and where destructive actions are separated, then every table the operator has never seen before is immediately familiar. When consistency is absent, each table is a new cognitive puzzle. Over weeks and months, that friction is enormous.

### Multi-select at scale: the scope problem

Multi-select looks simple until the table is paginated. Then it hides a trap that has caused genuine, large-scale operator errors at many companies.

The operator checks the "select all" checkbox at the top of the table. What did they just select?

Option A: the 25 rows visible on the current page.
Option B: all 12,000 records matching the current filter.

If your UI does not make this explicit — immediately, unambiguously, in plain language — then one of those operators is about to do something they did not intend at a scale they did not expect.

The solution is the **select-all-across-pages banner pattern.** It works like this:

1. The operator clicks the header checkbox. The 25 visible rows are selected. A banner appears below the table header: "All 25 rows on this page are selected. Select all 12,847 matching records?"
2. If the operator clicks the link in that banner, the selection expands to all 12,847 matching records. The banner updates: "All 12,847 matching records are selected. Clear selection."
3. If the operator does not click the banner link, the selection stays at 25 rows on the current page.

This pattern forces the UI to declare scope, prevents the interface from lying by omission, and makes the operator make an active, informed choice about the full set. It is not optional for any table with server-side pagination. Omitting it is not a simplification — it is a loaded weapon pointed at the operator's data.

The banner also has to survive navigation. If the operator has selected all 12,847 records and then navigates to page 3 to verify which records are in the set before acting, the banner must persist. The selection state is cross-page, and the UI must honor that consistently.

### Bulk operations: honesty about count, scope, and failure

Once multi-select scope is established, the action triggered against that selection enters its own design territory.

**Confirming scope before execution.** A bulk operation on a destructive action — bulk delete, bulk archive, bulk revoke — must confirm in plain, human language how many records are about to be affected. Not a generic "Are you sure?" dialog, but: "You are about to permanently delete 12,847 records. This cannot be undone." The count is not decorative. It is the one signal that tells the operator whether the selection matched their intent. If they meant to delete 12 records and the dialog says 12,847, the count catches the error before it becomes catastrophic.

For non-destructive bulk actions — bulk reassign, bulk export, bulk tag — confirmation is optional if the operation is easily reversible. Use judgment: reversibility is the axis, not whether to confirm at all. High-stakes or irreversible operations always confirm. Low-stakes, easily-undone operations can proceed without a modal.

**Long-running bulk jobs.** Some bulk operations cannot complete synchronously — archiving 10,000 records, sending 5,000 notification emails, generating 1,000 PDFs. The operator should not sit watching a spinner. These jobs should become background tasks with observable progress: a toast notification that the job has started, a job status indicator in the UI (often in a notifications panel or a dedicated job-history screen), and a completion notification with a summary. The operator should be able to leave the screen and return. Blocking the entire interface while a large job runs is not acceptable.

**Partial success and partial failure.** This is where most implementations fall short. A bulk operation applied to 100 records rarely fails cleanly on all 100 or succeeds cleanly on all 100. The realistic outcome is: 94 succeeded, 6 failed, for various reasons (locked records, permission mismatches, validation errors on specific fields, concurrent modifications). Swallowing those 6 failures into a generic success notification is dishonest and dangerous. The operator needs to know:

- How many records were successfully updated.
- How many records failed.
- Why they failed (at least at a category level: "locked by another user," "validation error on Status field").
- A path to retry just the failures, ideally by offering to create a new selection pre-populated with the failing records.

The failure report is not a nice-to-have. For daily operators who run bulk jobs routinely, it is the whole point. They are not checking whether the happy path worked — they assume it does. They are checking what fell through.

### Inline editing: edit-in-place vs opening a form

Inline editing answers a genuine usability question: when the correction is small, localized, and the stakes are low enough, why make the operator open a full form, scroll to the field, change it, and save? Just let them click the cell and type.

The design decisions in inline editing cluster around three questions:

**Which cells should be inline-editable?** Not every cell earns inline editing. Good candidates are: fields that operators correct frequently, fields whose values are self-contained (a name, a quantity, a status dropdown, a date), and fields where changing the value has no cascading effects on other fields. Bad candidates are: fields that trigger complex server-side recalculations, fields that are meaningless without context from other fields, and fields that require data the operator cannot reasonably supply without a guided form.

A practical test: if changing this field in isolation could produce a record in an inconsistent state — an invoice with a total that no longer matches the line items, a user assigned to a team that their role forbids — then inline editing is the wrong tool. Open the full form, where the related fields are visible and the system can validate the whole record at once.

**Cell states.** An inline-editable cell cycles through several states, and each needs a distinct visual treatment:

- *Read state:* the default. The value is displayed. Some products show a faint pencil icon on hover to signal editability.
- *Edit state (focus):* the operator has clicked the cell. An input control appears — a text field, a select, a date picker. The cell's border or background changes to signal active editing. Escape cancels. Tab or Enter commits.
- *Dirty state:* the value has been changed but not yet saved. If the update model is pessimistic (waiting for the server), this is the window between user input and confirmation. The cell may show a subtle unsaved indicator.
- *Saving state:* the request is in flight. A small spinner, or a grayed-out field, or a loading border.
- *Error state:* the save failed. The cell reverts (pessimistic model) or shows the original value with an inline error (optimistic rollback). The error message appears adjacent to the cell — not in a distant toast notification that will disappear in three seconds.
- *Success state:* the new value is confirmed and displayed. In pessimistic mode, the cell returns to read state with the server-confirmed value. In optimistic mode, if the server confirmed the value the UI already shows, nothing visible changes.

**Validation on the cell.** Inline editing needs to validate the value before submitting, or at minimum before the field loses focus. A blank mandatory field, an out-of-range number, an invalid date format — these should be caught and reported in the cell's error state, not surfaced as a server error after a round trip. Format validation (is this a number? is this a date?) should always be client-side. Business rule validation (is this quantity within the approved limit? does this SKU exist?) may require a server call, but that round trip should happen before the save, not as the save.

### Optimistic vs pessimistic updates: matching the model to the stakes

This is one of the most practically consequential decisions in action-layer design, and it is almost always made implicitly rather than deliberately.

**Optimistic updates** reflect the change in the UI immediately — before the server has confirmed it. The operator clicks "Archive," the row disappears from the active list, a toast says "Archived." If the server returns an error, the UI rolls back: the row reappears, the error is surfaced, and the operator is back where they started. The advantage is perceived speed. The interface feels instant. The disadvantage is that rollback is jarring, and if rollback UX is poorly designed — if the row just silently reappears — the operator may not even notice the error.

**Pessimistic updates** wait for server confirmation before changing the UI. The operator clicks "Archive," a loading indicator appears on the row (or a general loader), and only once the server responds does the row disappear. The advantage is accuracy: the UI always reflects ground truth. The disadvantage is latency: on a slow connection or a slow server, the operator sits waiting after every action, and the product feels sluggish.

The decision axis is **stakes times latency**:

- *Low stakes, low latency:* optimistic. Renaming a tag, reordering a priority, updating a display name. If it fails, rolling back is minor. And the operation is fast enough that pessimistic would not feel bad, but optimistic feels better.
- *High stakes, any latency:* pessimistic. Deleting a record, transferring a large sum, revoking a permission. The operator needs to know the server agreed before the UI moves on. A false confirmation followed by a rollback on a high-stakes operation erodes trust severely.
- *Low stakes, high latency:* optimistic with queuing — apply the change locally, sync to server when available. This is the right model for field apps and offline-tolerant tools.
- *High stakes, high latency:* pessimistic with clear loading feedback. The operator waits, but they need to wait. Make the wait visible and bounded (show progress, not just a spinning circle with no context).

**Rollback UX.** If you use optimistic updates, you must design the rollback path explicitly. A rollback that silently reverts the UI without telling the operator what happened is a hidden data loss. Rollback UX has three components: the UI must visually restore the previous state; the error message must be visible and persistent (not a three-second toast); and the operator must be offered an immediate path to try again. A good rollback notification stays on screen until the operator dismisses it, names the specific record that failed, and provides a "Retry" action.

### When inline edit should stop and open the full form

There is a threshold beyond which inline editing stops being helpful and starts being a cage. The signals:

- More than two or three fields need to change together to make a coherent update.
- Changing the field requires seeing or understanding other fields on the same record.
- The field value is a relationship (a linked object, a nested entity) rather than a scalar.
- The operation requires a confirmation or a memo (an audit note, a reason for a status change).
- Validation requires the full record context, not just the field's own value.

When these signals appear, the right action is an "Edit" link or button that opens the record's full form — either in a drawer panel that slides over the table, or by navigating to a dedicated record detail page. The inline edit handles the small, fast corrections. The full form handles the substantive ones. Both have their place. The mistake is forcing everything through inline editing, turning table cells into a mini-form that hides the broader record context the operator needs.

---

## The workflow (copy this)

Use this process whenever you are designing the action layer for a table.

**Step 1: List every action the operator ever performs on a single record of this type.**
Include destructive actions, navigational actions (view detail, open in new tab), and workflow transitions (approve, escalate, archive). Do not filter yet — capture everything from operator research or workflow maps.

**Step 2: Tag each action by frequency and stakes.**
Frequency: how many times per day does a typical operator trigger this? Stakes: what is the cost or consequence if triggered by mistake, or if it fails silently? Use a simple three-point scale (high / medium / low) for each.

**Step 3: Assign each action to a placement tier.**
- High frequency → primary inline slot (max 1-2 actions).
- Medium frequency → overflow menu, upper section.
- Low frequency → overflow menu, lower section.
- Destructive (any frequency) → overflow menu, visually separated below a divider.

**Step 4: Audit for consistency across all tables in the product.**
If other tables already exist, compare your action placement map against them. Actions that appear in multiple tables (Edit, Delete, Archive) must live in the same position everywhere. Resolve conflicts now, not after shipping.

**Step 5: Design multi-select behavior.**
Determine whether this table uses client-side or server-side pagination. If server-side: you must implement the select-all-across-pages banner. Write the exact copy for the banner, including the count variable.

**Step 6: List the bulk operations available on this table.**
For each: classify as destructive or non-destructive. Write the confirmation dialog copy, including the count variable and plain-language description of what will happen. Identify whether the operation can complete synchronously or needs to run as a background job.

**Step 7: Write the partial-failure report spec.**
For each bulk operation: what does a partial failure look like? What categories of error can occur per record? How will the UI surface the failure count, the failure reasons, and the retry path?

**Step 8: Identify inline-editable cells.**
For each column in the table: apply the inline-edit filter (isolated value, low cascading risk, frequently corrected). Mark each column as inline-editable, form-opens, or read-only.

**Step 9: Choose the update model for each inline-editable cell.**
High stakes → pessimistic. Low stakes, low latency → optimistic. Document the rollback UX for each optimistic cell.

**Step 10: Spec the cell states for each inline-editable cell.**
Read / edit / dirty / saving / error / success. Define the visual treatment for each, especially the error state and where the error message appears.

---

## Produce the artifact

The artifact for this lesson is the action layer spec for one table. Use this template:

```
## Action Layer Spec: [Table Name]

### Row Actions

| Action        | Placement          | Frequency | Stakes  | Notes                                      |
|---------------|--------------------|-----------|---------|--------------------------------------------|
| [View Detail] | Primary inline     | High      | Low     | Opens drawer / navigates to detail page    |
| [Edit]        | Primary inline     | High      | Medium  | Opens full form in drawer                  |
| [Archive]     | Overflow — top     | Medium    | Medium  | Reversible; confirm with undo toast        |
| [Reassign]    | Overflow — top     | Medium    | Low     | Opens assignee picker inline               |
| [Export PDF]  | Overflow — middle  | Low       | Low     | Background job; notify on complete         |
| [Delete]      | Overflow — bottom (divider above) | Low | High | Confirmation dialog required; count shown |

Consistency note: [Confirm these positions match [Other Table A] and [Other Table B]]

---

### Multi-Select

Pagination type: [ ] Client-side  [x] Server-side

Page-level checkbox behavior:
  - Checking selects the [N] visible rows on the current page.
  - Banner copy: "All [N] rows on this page are selected.
    Select all [TOTAL_COUNT] matching records?"
  - Clicking banner link expands to full set.
  - Banner on full-set selection: "All [TOTAL_COUNT] matching records are selected.
    Clear selection."
  - Selection persists across page navigation.

---

### Bulk Operations

#### Bulk Archive

- Destructive: No (reversible)
- Confirmation required: Yes (count > 100) / No (count ≤ 100) — [choose your threshold]
- Confirmation copy: "Archive [COUNT] records? They will be moved to the archive
  and can be restored at any time."
- Execution model: [ ] Synchronous  [x] Background job (over 500 records)
- Progress surface: Notification panel, job status badge
- Partial failure: Surface as "Archived [SUCCESS_COUNT]. Failed: [FAIL_COUNT]."
  Failure categories: [locked, permission denied, validation error]
  Retry path: "Retry [FAIL_COUNT] failed records" link creates new selection of failures.

#### Bulk Delete

- Destructive: YES
- Confirmation required: ALWAYS
- Confirmation copy: "You are about to permanently delete [COUNT] records.
  This cannot be undone. Type DELETE to confirm."
- Execution model: [x] Background job
- Partial failure: Same surface as Bulk Archive.
  Retry path: same pattern.

---

### Inline Editing

| Column       | Editable?     | Update model | Rollback UX                                   | Validation                    |
|--------------|---------------|--------------|-----------------------------------------------|-------------------------------|
| Status       | Yes — select  | Pessimistic  | N/A — wait for server                         | Required; valid enum value    |
| Assigned To  | Yes — picker  | Pessimistic  | N/A — wait for server                         | Must be active user           |
| Priority     | Yes — select  | Optimistic   | Row restores; banner: "Update failed. Retry?" | Required; valid enum value    |
| Due Date     | Yes — date    | Optimistic   | Row restores; banner with Retry               | Valid date; not past          |
| Description  | No — form     | —            | —                                             | Form handles                  |
| Total Amount | No — read     | —            | —                                             | Computed; not editable inline |

Cell states per editable column:
  read → edit (click/tap) → [dirty if optimistic] → saving → success / error
  Error state: inline message below cell, persistent until dismissed or corrected.
  Error does NOT use a toast for inline edit fields.
```

---

## Pitfalls

**Pitfall 1: Select-all that lies about scope.**
The tell: the header checkbox selects all matching records across all pages without telling the operator. The operator thinks they selected 25 rows; the bulk delete just destroyed 12,000 records.
Fix: Implement the two-step select-all-across-pages banner pattern. The page-level checkbox selects only the visible page. Expanding to all matching records requires an explicit secondary action. The count is always visible before any bulk action is triggered.

**Pitfall 2: Bulk delete with no count and no plain-language confirmation.**
The tell: a generic "Are you sure?" modal with no record count, or a count that just says "multiple records." The operator has no signal that the scope is larger or smaller than they expected.
Fix: The confirmation dialog always includes the exact count as a variable rendered at runtime. It names what will happen in plain language. For destructive operations over a certain threshold, require the operator to type a confirmation word.

**Pitfall 3: Swallowing partial failures into a success notification.**
The tell: a bulk operation on 200 records where 14 fail silently, and the UI shows "Bulk archive complete." The 14 records are still in the active list, the operator does not know why, and they have no retry path.
Fix: The completion notification always shows both counts. The failure count is a link or button that surfaces the failure report. The failure report shows per-record or per-category error reasons. A "Retry failed records" action is available.

**Pitfall 4: Optimistic update with no rollback path.**
The tell: an optimistic update fails on the server, and either (a) the row silently reverts without any notification, or (b) the notification is a three-second toast that disappears before the operator notices it.
Fix: Rollback notifications are persistent and stay on screen until dismissed. They name the specific record that failed. They include a Retry action. The visual rollback (the row reappearing, the old value restoring) is accompanied by an error state, not silent.

**Pitfall 5: Inline edit overloaded into a mini-form.**
The tell: a table cell that, when clicked, expands into four or five fields, all of which must be filled to save. The operator is now doing a form inside a cell, without the context or space that a form provides.
Fix: If more than one or two values must change together for the edit to make sense, the action is "Open form," not inline edit. Inline edit is for isolated scalar corrections. The rule of thumb: if you need to see any other field on the record to make this edit correctly, open the form.

**Pitfall 6: Destructive action adjacent to a common one.**
The tell: "Export" and "Delete" are next to each other in the overflow menu with no visual separation. An operator clicking quickly down the menu triggers Delete when they meant Export.
Fix: A visual divider separates destructive actions from the rest of the overflow menu. Destructive actions are positioned at the bottom of the menu, below the divider. Consider a brief confirmation hover-state or a 400ms hold on destructive actions in high-frequency workflows.

---

## Terms used

- **Row action** — an action operating on a single record, placed either inline in the row or inside an overflow menu; kept consistent position across all tables so muscle memory transfers.
- **Overflow menu** — a secondary-actions menu (three-dot / kebab icon) at the row edge that holds less-frequent actions, preventing primary row space from being cluttered.
- **Multi-select** — selecting multiple rows for a batch operation; the scope of what "selected" means (current page vs. all matching records) must be declared explicitly.
- **Select-all-across-pages** — multi-select semantics where selecting all expands across the entire matching result set, not just the visible page; requires the two-step banner pattern to prevent scope surprises.
- **Bulk operation** — an action applied to many selected records at once; requires a displayed affected count, plain-language confirmation for destructive scope, and partial-failure reporting.
- **Partial success / partial failure** — the outcome where some records in a bulk operation succeed and others fail; must be reported with a count of each, per-category error reasons, and a retry path for failures.
- **Inline editing** — editing a field's value directly in the table cell rather than opening a separate form; appropriate for isolated, low-stakes, frequently-corrected scalar values.
- **Optimistic update** — reflecting a change in the UI immediately before server confirmation, rolling back on failure; favored for low-stakes, low-latency operations where the rollback UX is designed explicitly.
- **Pessimistic update** — waiting for server confirmation before reflecting the change in the UI; favored for high-stakes edits where a false confirmation would be harmful.
- **Rollback** — reverting the UI to its prior state after an optimistic update fails; must be visible, persistent, and accompanied by a retry path.
- **Expert daily user** — the resident operator who lives in the product all day, every day; the primary audience this action layer is optimized for, valuing speed, density, and predictability.
- **Interaction vocabulary** — the shared set of controls and behaviors that mean the same thing everywhere in a product; consistent action placement across tables is how this vocabulary is built and maintained.
- **Stakes** — the cost or consequence if a task goes wrong; the primary axis for choosing between optimistic and pessimistic update models.
- **Frequency** — how many times per period an action is performed; the primary axis for deciding whether an action earns an inline primary slot or lives behind an overflow menu.

---

## Going deeper

**Read:** Review Rung 3's table design work — specifically the column controls, sort, and filter layer — to make sure your action placement decisions account for how the table looks at different viewport widths and density settings. Row actions and overflow menus need to survive column hiding and reordering without colliding.

**Practice:** Take one existing table you work with (or a table from a B2B product you use daily). Audit it against the row-action placement hierarchy and multi-select scope clarity. Document: Does the "select all" checkbox make its scope explicit? What happens to partial failures in any bulk operation? Does inline edit degrade gracefully into a full form at the right threshold?

**Bridge to Rung 5:** The inline-edit decision points — when to open the full form — feed directly into Rung 5's territory. The next lesson covers complex forms, wizards, and persistence: how to structure the multi-section forms that inline edit correctly hands off to, and how to make autosave, drafts, and save-and-resume non-negotiable so an interrupted form entry never destroys an hour of work. The boundary between "cell edit" and "open the form" is where Rung 4 ends and Rung 5 begins.
