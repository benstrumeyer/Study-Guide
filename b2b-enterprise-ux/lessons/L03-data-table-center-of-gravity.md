# L03 — The Data Table as the Center of Gravity

> **Strip any enterprise app down to its skeleton and you will find a table at the center.** The data table is not a component — it is the cockpit.

**Tier:** Novice  ·  **Lesson handle:** A production data-table spec for one real entity: chosen columns with rationale, default sort and filter, pagination-vs-scroll decision, client-vs-server-operations decision, and column controls offered.

---

## Intuition

Imagine an air-traffic controller's radar display. It does not show every fact the FAA knows about every aircraft. It shows — per aircraft, in a tight row — callsign, altitude, heading, speed, and destination. Nothing else. The operator can scan the entire sky in seconds, spot the two planes whose altitude numbers are converging, and act. If the display showed passenger manifests, maintenance history, and catering orders alongside those five numbers, the controller would miss the convergence. People would die.

That radar display is a data table. The enterprise app equivalent is the list of open support tickets, the invoice queue, the shipment tracker, the lead pipeline, the claim review board. Every one of these is a table. The columns are the instrument cluster: chosen because they answer "which records exist, which ones need me right now, which ones match what I am looking for." Everything else is kept behind a detail panel for when the operator has already found the row and needs to go deep.

The expert daily user lives on this screen. They will spend more cumulative time staring at this table than at any other part of your product. Their eye has trained itself to find anomalies in the fourth column. Their fingers have memorized the keyboard shortcut to sort by date. When you change a column width by thirty pixels they notice within ten seconds. When your table dies at five hundred rows they open a spreadsheet and never come back.

This lesson teaches you how to design a table that survives — in volume, in column diversity, and in the relentless daily use of people who are very, very good at their jobs.

---

## What's actually happening

### The table answers three questions simultaneously

Every data table in every enterprise app is answering the same three questions at once, just with different entity names:

1. **Which records exist?** (cardinality and identity — "show me what's here")
2. **Which records need me?** (priority and status — "show me what's mine or overdue")
3. **Which records match X?** (search and filter — "show me what fits this criterion")

A well-designed table answers all three questions in a single surface. A poorly designed one answers one and forces the operator to leave the screen for the other two.

### Column design: show what an expert needs at a glance, not the whole schema

Your database table for an invoice has forty columns. Your UI table should have eight. The discipline here is brutal and important.

**Column meaning.** Every column earns its place by answering a question the expert asks during triage. "Status" answers "do I need to act?" "Due date" answers "how urgent is this?" "Customer name" answers "who does this belong to?" "Amount" answers "how large is the impact?" Columns that answer questions nobody asks during triage — internal IDs, created-by timestamps, last-modified-by user — belong in the detail panel, not the table.

The test: write down the five questions the operator asks in the first five seconds of arriving at this screen. Each column should answer at least one of those questions. If a column does not answer any of them, remove it until you hear a specific complaint from a real user that names the missing information.

**Alignment and formatting.** Numbers go right-aligned. Always. This is not aesthetics — it is functional. Right-aligned numbers allow the operator's eye to compare magnitudes down a column without counting digits. A column of dollar amounts that is left-aligned forces cognitive work that right-alignment eliminates entirely. Text goes left-aligned. Dates go left-aligned and use a consistent, unambiguous format — "Jun 12, 2025" not "6/12/25" (which is a different date in Europe). Status values are best rendered as color-coded badges so they can be scanned in peripheral vision, but always include a text label alongside the color because color alone fails for colorblind users and for anyone printing the screen.

**The truncation problem.** Long text fields — customer name, description, subject line — will overflow. You have three choices: truncate with an ellipsis and show the full value on hover, truncate with no affordance (silent data loss, never acceptable), or wrap to multiple lines (which inflates row height and halves the table's scan density). Truncate with a hover tooltip. Keep column widths at sensible defaults that show ninety percent of real values without truncation, based on looking at actual data — not made-up design data. A "Customer Name" column designed on sample data reading "Acme Corp" will truncate "Northeastern University Department of Applied Sciences" in production.

**Column count.** Seven to ten columns is a workable default for most entities. Fewer than five and you are probably hiding information experts need in the flow. More than twelve and the table becomes a horizontal scroll maze. If you genuinely need more, make the extras hidden by default and surfaced via column controls.

### Defaults that respect the job

The table loads before the operator touches anything. Those defaults are a design decision with real consequences.

**Default sort.** Sort by the thing the operator cares about most at the start of their session. For a support ticket queue: open tickets sorted by created date ascending (oldest first) because the expert's job is to clear the backlog. For a sales pipeline: sorted by close date ascending because the expert's job is to close what's due soonest. For a shipment tracker: sorted by expected delivery date. Never default to sorting by "ID" — that is a database internal, not a workflow concept. The default sort encodes your understanding of the operator's job. Get it wrong and every single session starts with the same manual re-sort.

**Default filter.** Most tables should load pre-filtered to the user's working set, not the entire universe of records. A customer support queue should default to "assigned to me" and "status: open." An invoice table should default to "unpaid." A claims review board should default to "unreviewed." The full unfiltered view should be one click away, but it should not be the default. Loading a thousand records when the operator's job is to work their personal queue of forty is wasteful and disorienting. The default filter says: "I know what you are here to do."

### Pagination vs. infinite scroll: a deliberate tradeoff

This decision gets made carelessly in dozens of products every year. It should be made deliberately because the tradeoffs are real.

**Pagination** divides the result set into discrete numbered pages. The operator sees "1,247 records, Page 3 of 25" and can navigate by page number, jump to the last page, bookmark a page, and return to that exact position tomorrow. Pagination makes the set feel countable and manageable. It solves the footer problem: every paginated table has a stable bottom where you can put totals, export buttons, and page controls. The cost is that scanning for a record that might be on page 4 requires clicking through pages rather than scrolling.

**Infinite scroll** loads more rows as the operator scrolls, giving a fluid, continuous scanning experience. It suits discovery-style workflows where the operator does not know exactly what they are looking for and wants to scan broadly. The cost is steep for enterprise use: the operator loses their position if they navigate away and return (the scroll resets to the top), they cannot bookmark "I was at row 340," they cannot tell how many records exist in total, and footer elements — totals, export controls, bulk-action confirmation bars — become unreachable because the page never ends.

In B2B, the vast majority of tables should use pagination. The exceptions are narrow: an activity feed the user scans for recent events, a notification list, a real-time stream. Any table where the operator needs to find a specific record, act on records, or bookmark their position should paginate.

**Virtualization** is not an alternative to pagination — it is a performance technique. A virtualized table renders only the rows currently visible in the viewport (plus a small buffer above and below), discarding the DOM nodes for rows that have scrolled offscreen. This makes a table of fifty thousand rows feel as fast as a table of fifty rows because the browser is never actually rendering fifty thousand rows at once. Virtualization can be combined with either pagination or infinite scroll. It solves the performance problem; it does not solve the position-memory, footer, or countability problems.

The decision tree:

- Do operators need to bookmark their position, return to it, or share it? → Paginate.
- Do operators need a count of total matching records? → Paginate.
- Does the table have footer controls (totals, export, bulk actions)? → Paginate.
- Is the operator scanning for "something that catches my eye" with no specific target? → Infinite scroll may fit.
- Are there more than a few thousand rows loaded client-side? → Virtualize.

### Client-side vs. server-side operations

When the operator sorts, filters, or pages, where does that computation happen?

**Client-side operations** mean the full dataset is loaded into the browser on initial load, and all sort/filter/page operations happen in JavaScript without a network round-trip. This is fast and snappy — the table re-renders in milliseconds. There is no loading spinner between interactions. The cost is the data cap: if your entity has ten thousand rows, loading all ten thousand on page load is slow, memory-intensive, and will start failing on older hardware or slower connections. Client-side works well for entities with a known small population — a company's department list, a user's personal task list, a product's configuration options. It breaks down for entities that grow without bound — invoices, support tickets, log entries, transactions.

**Server-side operations** mean each sort, filter, or page change triggers a network request to the server, which returns only the current page of matching records. This scales to any dataset size — a server-side table of ten million invoices works just as well as one with ten thousand. The cost is that every interaction carries a round-trip: the operator sorts by due date and watches a loading spinner for four hundred milliseconds. For high-frequency triage work, four hundred milliseconds per column header click adds up to significant friction across a workday.

The decision:

- Fewer than two or three thousand rows maximum, ever? → Client-side is fine, simpler to build.
- Grows without bound, or has a large existing dataset? → Server-side is required.
- You are not certain? → Build server-side from the start. Adding server-side to a client-side table later is a larger rewrite than doing it right the first time.

When you choose server-side, you must design explicitly for the loading state on each interaction. A skeleton overlay on the table body (blurring the previous results briefly while new ones load) is better than a full-page spinner, which feels like navigating to a new page. The previous results should remain visible but dimmed while the new request is in flight. This gives the operator visual continuity.

### First-class column controls

The expert daily user will personalize their table. This is not a luxury feature — it is the mechanism by which your single table configuration serves the warehouse manager who needs the weight column, the account manager who needs the contract value column, and the support lead who needs the escalation-flag column, none of whom should have to look at each other's columns.

**Resize.** Every column should be resizable by dragging the column divider. The operator with a wide monitor wants to see full customer names. The operator on a laptop wants more columns visible. Store the resized widths. This is not optional in a daily-use product.

**Reorder.** Columns should be draggable into a different order. The expert who checks "Status" and "Due Date" together wants them side by side regardless of your default layout.

**Pin / freeze.** The leftmost column should always be freezable so it stays visible during horizontal scroll. In a table with twelve columns on a narrow screen, the operator needs to scroll right to see later columns while keeping the "Customer Name" or "Ticket ID" column locked in place so they know what row they are on. This is the single most impactful column control for wide tables.

**Show/hide.** Operators should be able to hide columns they never use and reveal columns that are hidden by default. The expert who runs monthly reports wants the "Created Date" column visible. The expert doing daily triage never wants it. Both should get what they need from the same table component.

**Saving configurations.** These personalizations should persist across sessions. A table that resets to defaults every login has not actually given the operator column controls — it has given them a daily chore. Saving column configuration to user preferences (server-side, not localStorage) means the operator's customized view follows them across devices.

This set of controls — resize, reorder, pin, show/hide — is what the dictionary entry calls "column controls." They exist because the expert's mental model of their data is personal, and your default column configuration is an educated guess that no individual operator's actual workflow perfectly matches.

### Three tables in one component

Your table component must be designed to handle three very different scenarios, all with the same code:

**The empty table.** Zero rows. This is not a failure — it is a state. A brand-new customer who has not yet created any records will see this. A filter that matches nothing will produce this. An empty table needs: a message that tells the operator why it is empty, a call-to-action if there is something they can do (create the first record, clear the filter), and enough visual structure that the operator knows the table is working and simply has no data. An empty white rectangle with no explanation is the worst outcome. Distinguish between first-use empty (the entity has never had records — teach the feature), filtered-to-zero (the filter excluded everything — offer to clear it), and error-induced empty (a fetch failed — surface the error, not silence).

**The single-row table.** One result. The table should look like a table, not a collapsed weird layout. The header should still be visible. The one row should be as scannable as if it were row one of fifty. This state is often overlooked in design and breaks when the real number is one.

**The fifty-thousand-row table.** This is where column controls, server-side operations, virtualization, and pagination all earn their keep. At this scale, the table must still load fast, sort fast, filter responsively, and let the operator find the one record they need among tens of thousands. Virtualization keeps the renderer fast. Server-side operations keep the initial load fast. Pagination keeps the position stable. Column controls let the operator narrow down what they are looking at. All of these working together is what "survives real volume" means.

### Why a table usually beats cards in B2B

Cards are common in consumer apps because they are visually warm and work well on mobile. In B2B, cards are usually the wrong choice for lists.

A table allows the operator to compare values across records by looking down a column. A list of cards requires comparing by scanning across the card layout, which is cognitively harder. A table can show twenty records in the same screen space that four cards occupy. Tables sort by column header in one click. Cards require a separate sort control. Tables make multi-select obvious (checkboxes on rows). Card grids make multi-select awkward.

The case for cards in B2B is narrow: when each record has a primary visual artifact (a design file, a product image, a document thumbnail), and comparison by tabular column is not the primary scanning mode. When the list has no comparison need and a strong visual identity per record, cards work. For everything else — tickets, invoices, orders, users, transactions, leads — use a table.

---

## The workflow (copy this)

1. **Name the entity.** Write down what the table is listing (invoices, support tickets, shipment orders, users, claims). One entity per table.

2. **Write down the five triage questions.** Before touching columns, write the five questions the operator asks in the first five seconds on this screen. ("Is this assigned to me?" "Is it overdue?" "How large is the amount?" "What status is it in?" "Which customer does it belong to?") These questions generate your columns.

3. **Map questions to columns.** One column per answered question. Give each column a name, a data type, its alignment (text left, numbers right, status badge), and its default width in a rough range (narrow / medium / wide).

4. **Identify columns to hide by default.** Of your full column list, which ones does a minority of operators need? Those start hidden, accessible via column controls.

5. **Decide the default sort.** What does the operator want to see at the top when they arrive at the start of their session? State the column and direction (ascending / descending).

6. **Decide the default filter.** What subset of records does the operator primarily work with? That is the default filter. State it explicitly. "Assigned to current user, status: open."

7. **Make the pagination decision.** Ask: does this entity have a known small max population, or does it grow without bound? Small and bounded → client-side with pagination or virtualization. Grows without bound → server-side with pagination.

8. **Make the client-vs-server decision.** Cross-reference with volume. If client-side, state the expected row cap at which you will revisit. If server-side, state what the loading state looks like during sort/filter interactions.

9. **List the column controls offered.** Resize (yes/no), reorder (yes/no), pin (which column(s), and which are pinned by default), show/hide (which columns are hidden by default).

10. **Sketch the three states.** Describe what the empty state says and what action it offers. Describe what the single-row state looks like. Describe how the fifty-thousand-row state is handled (server-side + pagination + virtualization, or equivalent).

---

## Produce the artifact

The production data-table spec. Copy this template and fill it out for your entity.

```
DATA TABLE SPEC
Entity: _______________________________________________

TRIAGE QUESTIONS (the five questions this table must answer)
1. ___________________________________________________
2. ___________________________________________________
3. ___________________________________________________
4. ___________________________________________________
5. ___________________________________________________

COLUMNS (visible by default)
Column Name         | Type       | Align  | Width  | Answers Question #
--------------------|------------|--------|--------|--------------------
                    |            |        |        |
                    |            |        |        |
                    |            |        |        |
                    |            |        |        |
                    |            |        |        |
                    |            |        |        |
                    |            |        |        |

COLUMNS (hidden by default, accessible via column controls)
Column Name         | Type       | Rationale for hiding
--------------------|------------|----------------------------------
                    |            |
                    |            |

DEFAULT SORT
Column: ____________________   Direction: Ascending / Descending
Rationale: ______________________________________________

DEFAULT FILTER
Filter expression: __________________________________________
Rationale (what is the operator's working set?): ________________

PAGINATION / SCROLL DECISION
[ ] Pagination  [ ] Infinite scroll  [ ] Virtualized infinite
Rationale: ______________________________________________
Expected max row count at steady state: _____________________

CLIENT-SIDE VS SERVER-SIDE
[ ] Client-side (justify: row cap is ______, set is bounded because ______)
[ ] Server-side (loading state during sort/filter: __________________)

COLUMN CONTROLS
Resize:  [ ] Yes  [ ] No
Reorder: [ ] Yes  [ ] No
Pin/freeze: Default pinned column(s): _______________________
Show/hide: Columns hidden by default (listed above): _________

THREE-STATE DESIGN
Empty state (first-use): __________________________________
  CTA: _______________________________________________
Empty state (filtered-to-zero): ___________________________
  CTA: _______________________________________________
Single-row state: note any layout concerns: ________________
High-volume state (handling): _____________________________
```

---

## Pitfalls

**Pitfall 1: The full-schema dump**
The tell: the table has twenty-two columns and a horizontal scrollbar that runs off the right edge of a 1440px monitor. The designer added every field from the database schema "so the user has all the information."
Fix: go back to the triage questions. Every column must answer a question the operator asks during the first five seconds of scanning. Remove every column that cannot be justified by a named question. Put the rest behind column controls or in the detail panel. Information abundance is not the same as information usefulness.

**Pitfall 2: Client-side that dies at scale**
The tell: the table is fast in development (with fifteen seed records) and in staging (with two hundred records), but the first enterprise customer with forty thousand invoices reports that the page takes twenty seconds to load and freezes when sorting.
Fix: during spec, explicitly state your estimated max row count. If you cannot guarantee it stays under a safe threshold — and for most transactional entities you cannot — design for server-side operations from day one. Adding server-side later is a significant architectural change. This is the most common table scaling failure in enterprise apps.

**Pitfall 3: Infinite scroll on a set users bookmark**
The tell: operators say "I have to scroll back down forever to find where I was" or "I lost my place when I clicked a record and came back." The infinite scroll resets to the top every time they leave and return.
Fix: if operators need to hold their position, return to it, share it with a colleague, or track their progress through a queue, use pagination. The scroll position in an infinite scroll is ephemeral. A page number is a bookmark.

**Pitfall 4: No frozen key column on wide tables**
The tell: the table has ten columns and on a 1280px screen requires horizontal scrolling. When the operator scrolls right to see column eight, column one (the entity name or ID) disappears off the left edge. They no longer know which row they are on.
Fix: pin the identity column (customer name, ticket number, order ID — whatever uniquely identifies the row to the operator) by default. It should stay visible at all times. No operator should have to scroll left and right to match a value in column eight to the row identity in column one.

**Pitfall 5: Row height inflated for whitespace**
The tell: each row is fifty or sixty pixels tall because the designer wanted the table to "breathe" and match the whitespace aesthetic of the rest of the product. The operator can see nine records on their screen at once. Their colleague working in a spreadsheet can see forty.
Fix: enterprise table rows should default to compact. Thirty-two to thirty-six pixels is a reasonable default row height for text-only rows. Forty pixels if you are including a status badge or an icon. Reserve generous row heights for tables where each row contains a rich preview (an image, a multi-line description). For everything else, density is a feature. Offer a density toggle (comfortable vs compact) if the product serves a range of workflows and screen sizes.

**Pitfall 6: Cards where a table belongs**
The tell: the operator's primary activity is comparing ten records by three attributes and acting on the highest-priority one. The screen shows a four-column card grid with the primary attribute in large text and the other two buried in smaller text below. The operator has built a spreadsheet to do what the screen should do.
Fix: if the primary workflow requires scanning a list, comparing values across records, and acting on the records with the highest priority values in a specific column — that is a table, not a card grid. The spreadsheet workaround is the diagnostic. When users have recreated your table in Google Sheets, build a table.

---

## Terms used

- **Data table** — the tabular list of business records that sits at the center of most enterprise apps; the workhorse pattern for scanning, sorting, filtering, and acting on data.
- **Column controls** — first-class table affordances for resizing, reordering, pinning/freezing, and showing/hiding columns so experts can personalize their view.
- **Pinning / freezing** — keeping a key column (or header) fixed in place while the rest of the table scrolls.
- **Pagination** — dividing a result set into discrete numbered pages; favored for countable, bookmarkable, stable sets.
- **Infinite scroll** — loading more rows continuously as the user scrolls; favored for fluid scanning but harms position memory and footer access.
- **Virtualization** — rendering only the visible rows (windowing) so a table stays performant at tens of thousands of rows.
- **Client-side operations** — sorting/filtering/paginating in the browser over data already loaded; simple and fast but caps out at a few thousand rows.
- **Server-side operations** — sorting/filtering/paginating via server round trips; scales to large datasets but each interaction carries its own loading state.
- **Expert daily user** — the resident operator who lives in the product all day, every day; the primary audience B2B UX optimizes for, valuing speed, density, and predictability over onboarding and delight.
- **Information density** — how much usable information and control is packed per screen area; in B2B, higher density generally serves the expert better than generous whitespace.
- **Empty state** — a screen with no data to show; in B2B it splits into first-use, filtered-to-zero, and error-induced variants needing different responses.
- **First-use empty state** — the empty state a new user sees before any data exists; should teach the feature and seed the first record.
- **Filtered-to-zero** — an empty state caused by a filter excluding all records; should offer an obvious way to clear or escape the filter.
- **Spreadsheet workaround** — a manual or spreadsheet-based process a user has improvised to fill an unmet need; a strong signal of a missing or broken workflow.
- **Density tiers** — selectable display densities (e.g. comfortable vs compact) letting the same user trade whitespace for information.
- **Saved view** — a stored configuration of filters, sort, and columns a user can recall in one click.

---

## Going deeper

**Read:**
- Study the data grid implementations in enterprise design systems (Salesforce Lightning, IBM Carbon, Atlassian Design System, Adobe Spectrum) — not to copy their components, but to read their rationale documentation on column configuration, row density, and selection behavior. These teams have solved these problems against very large user populations.
- Look at how spreadsheet products handle column resize, freeze, and hide. Your users already have muscle memory from spreadsheets. Matching those interactions reduces learning time.

**Practice:**
- Take an existing enterprise app you use or have access to (an HR tool, an ERP, a CRM). Open the main list view. Write down: how many columns are visible, what the default sort is, what the default filter is, whether it paginates, and what happens at the column controls. Now critique it against the principles in this lesson. What would you change?
- Produce the artifact for a real entity you are designing or have designed. Take it to an operator who uses that entity daily. Read them your five triage questions out loud and ask if those are actually the questions they ask. The answers will surprise you.

**Bridge to Rung 4:** You now know how to design a table that lets the operator *see* the right data. The next question is what happens when they need to *act* on it. Rung 4 covers the verbs on table data: row actions (what appears inline vs in an overflow menu), multi-select and its scope ambiguities, bulk operations with partial-failure reporting, and inline editing with the optimistic-vs-pessimistic update tradeoff. The table you designed in this lesson is the stage; rung 4 puts the actors on it.
