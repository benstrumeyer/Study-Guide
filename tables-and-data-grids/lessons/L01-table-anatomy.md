# Table Anatomy
> Tables are for comparing values across a shared set of attributes — not a layout tool, and not always the answer.

**Tier:** 1/10 - Table Anatomy | **Lesson handle:** `table-anatomy`

## Intuition

Picture a spreadsheet. Now picture a stack of index cards, one per person. If you want to know "what's Maria's salary," the index card is fine — flip to Maria, read the salary line. But if you want to know "who has the highest salary," the index card stack is miserable. You have to flip through all of them, holding numbers in your head. The spreadsheet answers that question at a glance: scan down the salary column.

That's the whole reason tables exist as a UI pattern. A table is a comparison instrument. It puts the same attribute for many things in a single visual line (a column) so your eye can scan, sort, and compare without re-parsing each item from scratch. A list of cards is an instrument for something else: browsing distinct, mostly self-contained things where each item's internal layout matters more than cross-item comparison.

Before you write a single `<table>` tag, the real design decision already happened: is the user's task "compare these across a dimension" or "look at each of these on its own"? Get that wrong and no amount of clever React fixes it — you'll have built a fast, accessible, beautifully virtualized table for a task that needed cards, or a lovingly designed card grid that makes users squint across five open cards to figure out who costs the most.

## What's actually happening

A table is a two-dimensional grid: rows are entities, columns are attributes, and the intersection (a cell) is one value of one attribute for one entity. That two-dimensionality is the entire value proposition. It lets a user do two different scans without re-rendering anything:

- **Row scan** — "tell me everything about this one entity" (read across).
- **Column scan** — "tell me this one attribute for every entity" (read down).

Cards and lists collapse that second axis. A card is really a tiny table with one row — great for row-scanning, useless for column-scanning. When someone says a table "feels overwhelming," it's often actually working as designed for a task the user wasn't trying to do (they wanted one item, not a comparison), and the fix is a view, not a font size.

This is a threshold call, not a strict rule. A comparison table with 3-4 attributes and 5 rows might read *better* as cards on mobile, because the columns don't have room to breathe and row-scanning ends up being the actual use case at that width. A "list" of 50 items with 6 shared attributes per item is begging to be a table, no matter how the mockup drew it. Use this decision rule:

```mermaid
flowchart TD
    A["Do users need to compare<br/>the SAME attribute across<br/>MANY items at once?"] -->|No, one item at a time| B["Card / list / detail view"]
    A -->|Yes| C["Do items share a consistent<br/>set of attributes?"]
    C -->|No, each item is different shape| D["Card / list with per-item layout"]
    C -->|Yes, consistent shape| E["Is the item count small<br/>and each item content-heavy?"]
    E -->|Yes, few + rich| F["Cards can still work —<br/>rich content wins over density"]
    E -->|No, many + attribute-driven| G["Table"]
```
**The decision hinges on whether the user's task is cross-item comparison of shared attributes, not on data volume alone.**

Once you land on "table," the second decision is the skeleton — the semantic HTML that makes it a *real* table and not a `<div>` grid pretending. This matters for three concrete reasons, in order of how often people forget them:

1. **Screen readers navigate tables specially.** A real `<table>` gives assistive tech a table navigation mode — announcing "row 3 of 40, column Salary" as the user moves — which a stack of styled `<div>`s never gets for free, no matter how visually identical it looks.
2. **Browsers and tools understand `<table>` natively.** Print layout, "reader mode," copy-paste into a spreadsheet, find-in-page — all of it assumes table semantics.
3. **The skeleton documents the data model.** `thead`/`tbody` separates "this row defines the columns" from "this row is data," which matters the instant you add sorting, sticky headers, or footers with aggregates.

The skeleton, piece by piece:

```mermaid
classDiagram
    class table {
        optional: role, aria-describedby
    }
    class caption {
        what this table is, in one sentence
    }
    class colgroup {
        optional: column-level styling hooks
    }
    class thead {
        one or more header rows
    }
    class tbody {
        the data rows
    }
    class tfoot {
        optional: totals, aggregates
    }
    class tr {
        one row
    }
    class th {
        header cell, scope=col or scope=row
    }
    class td {
        data cell
    }

    table --> caption
    table --> colgroup
    table --> thead
    table --> tbody
    table --> tfoot
    thead --> tr
    tbody --> tr
    tr --> th
    tr --> td
```
**Every piece exists to answer one question for someone who can't see the grid visually: what am I looking at, and where in it am I?**

Walk through what each piece actually buys you:

- **`<caption>`** is the table's name, read out before anything else by a screen reader, and it's the single most-skipped element in hand-rolled tables. Without it, a screen reader user hits a table with 40 rows and no idea what it's a table *of*. `<caption>Open invoices, sorted by due date</caption>` costs one line and answers the first question every user — sighted or not — silently asks.
- **`<thead>` / `<tbody>` / `<tfoot>`** aren't styling hooks, they're a structural claim: "these rows are column labels, these rows are data, these rows are summary." Browsers use this for things like keeping the header visible when printing a long table across pages, and it's the anchor point for CSS `position: sticky` header patterns later in this guide.
- **`<th>` vs `<td>`** is the header/data distinction. A `<th>` is a header cell for some other cells; a `<td>` holds a value. Using `<td>` for what's visually a bold header row *looks* right and *is* semantically empty — nothing associates that bold text with the cells below it.
- **`scope="col"` / `scope="row"`** is the piece almost everyone skips, and it's the one that actually does the association work. `scope="col"` on a `<th>` says "I am the header for every cell below me in this column." `scope="row"` says "I am the header for every cell to my right in this row." Without `scope`, a screen reader announcing a data cell deep in a wide table has no reliable way to say "Salary: $95,000" — it can only say "$95,000," and the user has lost the column.

> **Common misconception:** "I don't need `scope` or `<caption>` because the table looks fine and sighted users can see the header row is bold." Visual proximity is not a DOM relationship. A screen reader doesn't see boldness or position — it only has the tree you gave it. `scope` and `<caption>` are how you tell it what your eyes are inferring for free.

## The workflow (copy this)

1. **Name the task, not the data shape.** Ask "what comparison is the user making?" If you can't state a comparison ("compare price across products," "compare status across tickets"), you may not need a table at all.
2. **List the attributes that are always present.** If every row has the same shape (name, status, date, amount), that's a table signal. If items have wildly different shapes (a mixed activity feed of comments, uploads, and status changes), that's a list/card signal.
3. **Sketch the header row first, not the data.** Write out your column headers before you touch a single data row. If you can't name a column in three words or fewer, the attribute might not belong in the grid — it might belong in a detail view.
4. **Write the skeleton with real semantics**, in this order: `<table>` → `<caption>` → `<thead><tr><th scope="col">…</th></tr></thead>` → `<tbody><tr><th scope="row">…</th><td>…</td></tr></tbody>`.
5. **Decide if you need a row header.** Most tables only need `scope="col"` (headers across the top). You need `scope="row"` too when the *leftmost column* functions as the row's identity — e.g., a name or ID column that every other cell in that row is "about."
6. **Add `<tfoot>` only if you have a real aggregate row** (totals, averages) — don't add it just to hold pagination controls; pagination isn't table data.
7. **Sanity-check with a screen reader or the accessibility tree**, not just eyeballing the HTML. Confirm each data cell announces its column header.

## Produce the artifact

Take a small, realistic dataset — a list of open invoices — and produce the correct skeleton. This is deliberately unstyled; anatomy first, CSS later in the guide.

```html
<table>
  <caption>Open invoices, sorted by due date</caption>
  <thead>
    <tr>
      <th scope="col">Invoice</th>
      <th scope="col">Client</th>
      <th scope="col">Due date</th>
      <th scope="col">Amount</th>
      <th scope="col">Status</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <th scope="row">INV-1042</th>
      <td>Acme Co.</td>
      <td>2026-07-18</td>
      <td>$4,200.00</td>
      <td>Overdue</td>
    </tr>
    <tr>
      <th scope="row">INV-1043</th>
      <td>Blue Harbor LLC</td>
      <td>2026-07-22</td>
      <td>$1,050.00</td>
      <td>Pending</td>
    </tr>
    <tr>
      <th scope="row">INV-1044</th>
      <td>Nomad Studio</td>
      <td>2026-07-30</td>
      <td>$890.00</td>
      <td>Pending</td>
    </tr>
  </tbody>
  <tfoot>
    <tr>
      <th scope="row">Total</th>
      <td></td>
      <td></td>
      <td>$6,140.00</td>
      <td></td>
    </tr>
  </tfoot>
</table>
```

Notice: `Invoice` is the row header (`scope="row"`) because every other cell in that row is "about" that invoice number — it's the row's identity, not just another attribute. If instead the leftmost column were something incidental like a checkbox or an icon, you would not make it the row header; you'd pick whichever column actually identifies the row (here, the invoice number) and give *that* `scope="row"`, even if it isn't the first `<td>`.

Also notice what's absent: no `<div>` grid, no ARIA roles bolted on to fake table semantics, no CSS classes doing the job the HTML elements already do. This is as far as "table anatomy" needs to go — column widths, sorting, sticky headers, and virtualization are all later rungs built *on top of* this skeleton, not replacements for it.

## Pitfalls

- **Reaching for a table by default because "it's data."** Not all data is comparison-shaped. A single user's profile (name, email, bio, avatar) is data but not a table — there's nothing to compare it against. That's a detail view or a definition list.
- **Reaching for cards by default because "tables feel dense/boring."** Density is a styling problem, not an architecture problem. If the task is comparison, a beautifully designed card grid still forces the user to hold five open cards in their head to answer "which is cheapest" — a table with breathing room solves it in one glance.
- **`<td>` where a `<th>` belongs.** Any cell whose job is to label other cells — a header row, a leftmost identity column — should be `<th>`, not styled `<td>`.
- **Omitting `scope`.** `<th>` without `scope` is ambiguous in complex tables (anything with row headers or multi-level headers) — screen readers can usually infer simple cases, but don't rely on inference when one attribute fixes it outright.
- **Skipping `<caption>` and relying on a heading above the table instead.** An `<h2>` sitting near a table is not programmatically connected to it. `<caption>` is the semantic, guaranteed-associated version; use a visible heading in addition if you want extra styling control, but don't use it *instead* of caption.
- **Using `<table>` for pure layout** (the pre-CSS-Grid habit of table-based page layout). This lesson's `<table>` is for tabular *data* only — reintroducing layout tables reintroduces the exact screen-reader confusion `scope` and `<caption>` exist to prevent, because now real navigation cues are attached to meaningless structure.
- **Building the header before confirming the comparison.** If you can't fill in "the user is comparing ___ across ___," stop and go back to step 1 of the workflow — you may be about to build the wrong shape entirely.

## Terms used

- **Row** — one entity's full record; reading across a row answers "tell me about this one thing."
- **Column** — one attribute, repeated per row; reading down a column answers "tell me this one thing about everything."
- **Cell** — the value at one row/column intersection; a `<th>` (header cell) or `<td>` (data cell).
- **`<caption>`** — the table's accessible name/description, announced first by assistive tech.
- **`<thead>` / `<tbody>` / `<tfoot>`** — structural grouping for header rows, data rows, and summary rows respectively.
- **`scope` attribute** — on a `<th>`, declares whether it heads a column (`scope="col"`) or a row (`scope="row"`), letting assistive tech associate data cells with their header.
- **Row header** — a `<th scope="row">` that identifies the row itself (an ID, name, or key), as opposed to a `<td>` holding an ordinary attribute value.

## Going deeper

- MDN's `<table>`, `<th>`, and `scope` reference pages are the canonical source for edge cases like multi-level headers (`colspan`/`rowspan` combined with `scope` or the `headers`/`id` attribute pattern for irregular tables) — worth a read once you hit a table whose headers don't line up in a simple grid.
- The W3C WAI "Tables Tutorial" walks through progressively harder table shapes (simple, irregular, multi-level) with the exact markup for each — useful once your table needs grouped column headers (e.g., "Q1" spanning three sub-columns).
- Later rungs in this guide (`Data In, Grid Out`, `Interactive Columns and Inline Editing`, `Accessibility and the Polish States`) build directly on this skeleton — sortable headers get `aria-sort` on the same `<th>`, sticky headers pin the same `<thead>`, and virtualization has to work *around* preserving this structure, not discard it.

## Check yourself

<details>
<summary>Answers</summary>

1. **What question should you ask before deciding "table" vs. "cards," and why does data volume alone not settle it?**
   Ask what comparison the user is making — are they comparing the same attribute across many items, or looking at one item at a time? Volume alone doesn't settle it because a small, attribute-consistent dataset can still be a comparison task (table-shaped), and a large set of rich, differently-shaped items can still be a browse task (card-shaped).

2. **Why does a screen reader need `scope="col"`/`scope="row"` even though the header row is visually obvious (bold, top of the table)?**
   Because a screen reader doesn't perceive visual styling or position — it only has the DOM relationships you declare. `scope` is the explicit statement that a given `<th>` is the header for a set of cells; without it, a data cell announces just its value with no column/row context.

3. **What's wrong with using a heading (`<h2>`) placed above a table instead of a `<caption>`?**
   A heading isn't programmatically associated with the table — assistive tech doesn't reliably connect it as the table's name. `<caption>` is inside the table element itself and is announced as the table's accessible name; a nearby heading is optional extra styling, not a substitute.

4. **Given a table of employees with columns Name, Department, Start Date, Salary — which column, if any, should be a row header, and why?**
   Name, because every other cell in that row (Department, Start Date, Salary) is "about" that employee — Name is the row's identity. It gets `<th scope="row">`; the rest stay `<td>`.

5. **When would you deliberately choose cards over a table even though the data is comparison-shaped?**
   When the item count is small and each item is content-heavy (rich text, images, multiple sub-sections) such that column width would starve the content — e.g., comparing 4 pricing plans with long feature lists reads better as cards than as a cramped table.

</details>

## TL;DR

- A table's job is cross-item comparison of shared attributes ("column scan"); cards/lists are for browsing self-contained items one at a time ("row scan"). Pick based on the task, not the data volume.
- Threshold judgment call: few + content-rich items can still favor cards even when comparison-shaped; many + attribute-consistent items favor tables even at small counts.
- Semantic skeleton: `<table>` → `<caption>` → `<thead>` (header row(s)) → `<tbody>` (data rows) → optional `<tfoot>` (aggregates only, not controls).
- `<th>` labels other cells; `<td>` holds a value. Don't style a `<td>` to *look* like a header — use `<th>`.
- `scope="col"` on column headers, `scope="row"` on the cell that identifies the row (often not the visually-first column) — this is what lets assistive tech announce "Salary: $95,000" instead of just "$95,000."
- `<caption>` is the table's accessible name, read first by screen readers — a nearby `<h2>` does not substitute for it.
- Get the semantics right here before adding sorting, sticky headers, or virtualization — those are layered on top of this skeleton in later lessons, not replacements for it.
