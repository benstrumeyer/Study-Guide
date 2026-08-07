# Build-vs-Adopt and Architecting the Grid
> The last decision isn't a feature — it's who owns the next two years of grid bugs, and how you keep that decision from becoming permanent by accident.

**Tier:** 10/10 - Build-vs-Adopt and Architecting the Grid | **Lesson handle:** `build-vs-adopt-architecture`

## Intuition

Every lesson before this one assumed the grid already exists and asked "how do I make it do X." This lesson asks the question that comes *before* all of them: whose code renders the rows in the first place?

Think of it like choosing a car for a delivery business. You can buy a stock sedan (full-featured library — AG Grid, MUI DataGrid), buy a chassis and engine and bolt on your own body (headless library — TanStack Table, react-aria's grid primitives), or weld one from scratch in your garage (hand-rolled). All three can drive. The difference shows up at year two, when you need a sixth seat, or the manufacturer discontinues the model, or a mechanic quits and nobody else knows how the custom fuel line works.

The mistake most teams make is answering this question with a vibe ("libraries are bloated, we're good engineers, we'll build it") or with inertia ("we used AG Grid at my last job"). Both skip the actual analysis: what does *this* grid need to do over its lifetime, what does each path cost across that lifetime, and who is going to still be answering for that cost in two years.

## What's actually happening

There are three architectural postures, and they trade control for velocity in opposite directions.

**Full-featured (batteries-included).** A library like AG Grid or a commercial DataGrid ships virtualization, sorting, filtering, column pinning, row grouping, cell editing, export, and accessibility as configuration, not code you write. You get enormous functionality on day one. The cost shows up later: you're bound to the library's opinions about markup, state shape, and extension points. When product asks for a UI pattern the library didn't anticipate, you either fight the library's API surface or you fork/patch it. Licensing matters here too — some full-featured grids (notably AG Grid's advanced feature set: row grouping, pivoting, some export modes) are commercial-licensed and require a paid tier once you cross from "basic table" into "enterprise" features, so read the license before you architect around a feature you don't have a seat for.

**Headless.** A library like TanStack Table gives you the *logic* — sort comparators, filter predicates, pagination state, column visibility, row selection state machines — as framework-agnostic hooks, and gives you zero markup. You render every `<tr>` and `<td>` yourself. This buys back the two things full-featured libraries take away: you control the DOM (so your design system's spacing, your accessibility tree, your virtualization library of choice all compose cleanly), and you control which features exist (you're not shipping pivot-table code to users who only ever sort a 200-row list). The cost is that you write and own the rendering layer, which is real work, and you're integrating multiple libraries (headless table logic + a virtualizer + your own DOM) rather than getting one cohesive package.

**Hand-rolled.** No library for the table logic either — you write sort/filter/paginate/selection state yourself, on top of possibly a virtualization primitive. This is defensible when your grid's requirements are genuinely narrow (a 40-row settings table doesn't need any of this) or genuinely exotic (no library models your domain's selection semantics). It's rarely defensible for a "real" data grid with 100k rows, bulk actions, and inline editing — you'd be re-deriving the content of lessons 3 through 9 of this guide, and every one of those lessons has pitfalls a library maintainer has already hit and fixed for you.

The decision isn't "which is best" — it's which fits your actual requirement surface, and that requires making the requirements explicit before you compare options.

```mermaid
flowchart TD
    A["Do multiple screens\nneed a *consistent* grid,\nnot just one team's table?"] -->|No, one-off table| B["Hand-roll or use a\nsimple, minimal table lib"]
    A -->|Yes| C["Does your design system\nhave strong opinions on\nmarkup / a11y tree?"]
    C -->|Yes, we own the look| D["Headless\n(TanStack Table + own virtualizer)"]
    C -->|No, we'll take theirs| E["Do you need pivot,\ngrouping, or advanced\nexport/enterprise features?"]
    E -->|Yes| F["Full-featured\n(check license tier first)"]
    E -->|No, core CRUD grid only| D
```
**Takeaway: the fork isn't "build vs buy," it's "who controls the DOM" — and that's decided by whether your design system already has opinions.**

Two axes matter more than any feature checklist: **extensibility** (can you add the weird thing product will ask for in month 14) and **who owns the a11y tree** (does the library hand you a compliant ARIA grid, or do you inherit its accessibility bugs and can't fix them because the markup isn't yours). Bundle size and TCO are real but secondary — they're easy to measure and easy to overweight; extensibility and a11y ownership are hard to measure and are where teams actually get burned.

> **Common misconception:** "Headless is always the safer/better choice because it's more flexible." Flexibility is a cost, not just a benefit — every degree of freedom you keep is a decision your team has to make and maintain. A full-featured grid that matches 90% of your requirements out of the box, with a documented escape hatch for the other 10%, can have *lower* total cost of ownership than a headless setup where your team hand-builds column pinning, sticky headers, and an ARIA grid from scratch and now owns every bug in all three forever.

### The evidence you actually need to gather

Don't evaluate on vibes or a demo page. For each candidate (including "hand-roll"), answer these with evidence, not guesses:

- **Extensibility**: Find the library's own issue tracker or docs for the three weirdest things your product might need (cross-column drag-select, a custom cell renderer with async validation, nested row expansion). Is there a documented extension point, or do people describe forking?
- **Accessibility**: Does it render a native `<table>` or an ARIA `role="grid"`? Is keyboard navigation and `aria-sort` built in and correct today — not "on the roadmap" (see Lesson 9 for what "correct" means here)? Test it, don't take the marketing page's word.
- **Bundle size**: What does it actually add to your shipped bundle, gzipped, for the features you'll use? Full-featured grids can be large even when tree-shaken, because interlocking features are hard to shake.
- **Licensing**: Read the actual license for the tier of features you plan to use, not the tier in the "getting started" demo. Confirm whether *your* company's revenue or seat count crosses any threshold.
- **TCO**: Sum, honestly: license/seat cost (if any) + engineering time to integrate and theme it + engineering time to build the escape-hatch features it doesn't cover + ongoing time to upgrade it across major versions. Compare that total to the hand-rolled or headless total, which is dominated by engineering time instead of license cost.

None of these have a universal right answer. A five-person startup building an internal admin tool has a different TCO curve than a company selling a grid-heavy product where the grid *is* the product.

## The workflow (copy this)

1. **Write down the requirement surface before opening any library's homepage.** List every grid behavior this guide covers that your product actually needs: virtualization at what row count, server-driven or client-side, which bulk actions, inline editing or read-only, pinned columns, export formats, which accessibility bar (internal tool vs public product vs regulated industry). A library homepage will convince you that you need everything it offers; a written requirement list won't.
2. **Classify each requirement as "core" or "someday."** Core requirements should exist and work well in your candidate today. Someday requirements just need a plausible extension path — don't pay (in license cost or engineering cost) for someday features today.
3. **Shortlist 2-3 candidates spanning the three postures**, even if you're fairly sure which one you want — the comparison is what catches you being wrong. Include "headless + our own virtualizer" and "hand-roll" as real candidates, not straw men.
4. **Spike, don't read.** Build the actual hard part of your grid — usually inline editing with validation, or cross-page selection, or sticky-header-plus-frozen-column-plus-virtualization together — in each shortlisted candidate. Marketing pages never mention the interaction that breaks; you find it by building it.
5. **Score against the evidence checklist above** (extensibility, a11y, bundle, licensing, TCO) using what the spike showed you, not the docs' claims.
6. **Decide, and write the decision down** with the rejected alternatives and why — this is the artifact below. The team that joins in eighteen months needs to know this wasn't an accident.
7. **If you're building or adopting for more than one team, design the contract now** (see below), before a second team copies your first grid by copy-pasting the component and diverging.

## Produce the artifact

Two deliverables come out of this lesson, and most teams only write the first one, which is why grids re-diverge across an org within a year.

**1. A build-vs-adopt decision record.** One page: the requirement surface, the shortlist, what the spikes found, the evidence-checklist scores, the decision, and the rejected alternatives with reasons. This is what stops the next engineer from re-litigating the choice from scratch, and what stops *you* from forgetting why you didn't just use AG Grid.

**2. An org-level grid contract**, if more than one screen or team will have a data grid. This is the interface every table in your product should implement, independent of what's underneath it. Think of it as the seam between "how our product's tables behave" and "which library happens to render them" — the same seam that let you swap a client-side sort for server-driven sort in Lesson 5 without touching every screen that uses a table.

```mermaid
classDiagram
    class GridContract {
        <<interface>>
        +columns: ColumnDef[]
        +rows: Row[] | fetchRows()
        +sortState
        +filterState
        +paginationState
        +selectionModel
        +onBulkAction(action, selection)
        +renderCell(column, row)
        +ariaLabel
    }
    class OrgDataTable {
        implements GridContract
        uses TanStackTable
        uses VirtualizerLib
    }
    class ReportingGrid {
        implements GridContract
        uses AGGrid
    }
    OrgDataTable --> GridContract
    ReportingGrid --> GridContract
    note for GridContract "Every team's table honors this shape,\nregardless of what renders underneath"
```
**Takeaway: the contract is what lets different teams pick different underlying libraries (or none) without the product's tables behaving inconsistently.**

The contract should specify, at minimum: the column definition shape (Lesson 2), the state shape for sort/filter/pagination and whether it's URL-synced (Lesson 6), the selection model as a query rather than an ID list (Lesson 7), a bulk-action interface that handles partial failure the same way everywhere, and the accessibility bar every table must clear (Lesson 9). It should *not* specify the underlying rendering library — that's the point. A team with a 200-row settings table can hand-roll behind the contract; a team with a 500k-row reporting grid can adopt AG Grid behind the same contract; your design system only needs to style one shape.

This is also where you write down the escape hatch: what happens when a team's requirement genuinely doesn't fit the contract. A contract that can't be extended becomes the next thing to route around.

## Pitfalls

- **Choosing based on a demo, not a spike.** Every grid library's demo page looks great with 50 rows of sample data and no inline editing. Build your actual hardest interaction before deciding.
- **Ignoring the license until you're deep in integration.** Discovering row grouping is a paid feature after you've architected your reporting screen around it is an expensive way to learn to read a license page in month one.
- **Treating "headless" as automatically synonymous with "more accessible."** Headless gives you the *opportunity* to build a correct ARIA grid or native table — it doesn't build one for you. Teams that pick headless for control and then skip Lesson 9's work end up with a *less* accessible grid than a full-featured library's default.
- **No decision record, so the choice gets re-litigated by every new hire.** Or worse: a second team, unaware of the first team's reasoning, adopts a different library for the same job, and now your product has two grid systems with two sets of bugs and two accessibility postures.
- **A contract so rigid it can't absorb the next real requirement**, forcing every team to bypass it, which quietly recreates the "every team does tables differently" problem the contract existed to prevent.
- **Overweighting bundle size and underweighting extensibility/a11y** because bundle size is the easiest number to put in a spreadsheet. The two hard-to-measure axes are usually where the real two-year cost lives.
- **Re-fighting lessons 1-9 from scratch under "hand-rolled" without budgeting the time.** Hand-rolling a real 100k-row grid with bulk actions and inline editing is genuinely most of this guide's content, written as code, maintained forever. That's a legitimate choice — but only if it's made with that cost visible, not assumed away.

## Terms used

- **Full-featured library**: A grid package that ships rendering, interaction, and behavior as configuration (e.g., AG Grid, MUI X DataGrid) — high functionality out of the box, less control over markup and extension.
- **Headless library**: A package that provides only state/logic (sorting, filtering, selection) with no markup, leaving rendering entirely to you (e.g., TanStack Table).
- **Hand-rolled**: Writing the grid's state logic and rendering yourself with no table-specific library, possibly still using a general virtualization primitive.
- **Extensibility**: How well a library or architecture accommodates a requirement its authors didn't originally anticipate, without forking or fighting the API.
- **TCO (total cost of ownership)**: The sum of license/seat cost, integration engineering time, escape-hatch engineering time, and ongoing maintenance/upgrade time across the tool's expected lifetime — not just the sticker price or the initial build estimate.
- **Grid contract**: An org-level interface (column defs, state shape, selection model, bulk-action interface, a11y bar) that every table implementation honors, decoupling "how our tables behave" from "what library renders them."
- **Escape hatch**: A documented, sanctioned way to extend or bypass a contract or library's default behavior for a genuine edge case, as opposed to an ad-hoc fork.

## Going deeper

- Read the actual license (not just the pricing page) of any commercial grid library before committing a screen's architecture to a feature tier you haven't paid for.
- Look at how TanStack Table's own docs frame the headless boundary — it's a useful reference for where "logic" ends and "your rendering" begins, and it's the same seam your org-level contract should draw.
- Revisit Lesson 9's accessibility section before scoring any candidate's a11y — "has ARIA attributes" and "is actually keyboard-navigable and screen-reader-correct" are different claims, and only testing catches the gap.
- If you're designing the org-level contract, revisit Lesson 6 (state as one source of truth, URL-synced) and Lesson 7 (selection as a query) — the contract's shape should mirror those, since they're the parts most likely to need to be consistent across every team's table.

## Check yourself

1. Why might a full-featured library have *lower* total cost of ownership than a headless setup, even though headless sounds more "efficient"?
2. Name the two evaluation axes this lesson argues are more important than bundle size, and explain why they're harder to measure.
3. What's the difference between a build-vs-adopt decision record and an org-level grid contract — why do you need both, and what breaks if you only write the first one?
4. A teammate says "headless is safer because it's more accessible by default." What's wrong with that claim?
5. Your reporting team wants row grouping and your settings-page team wants a 40-row read-only table. Should they use the same underlying grid library? What should they share regardless?

<details><summary>Answers</summary>

1. TCO is license cost + integration engineering + escape-hatch engineering + maintenance, summed. A full-featured library with low license cost that covers 90% of requirements out of the box can beat a headless setup where the team pays full engineering cost to hand-build pinning, sticky headers, and an ARIA grid from scratch — and then owns every bug in all three indefinitely.
2. Extensibility (can it absorb a requirement its authors didn't anticipate) and who owns the accessibility tree (do you inherit a compliant grid or do you inherit — and have to fix — the library's a11y bugs). Both are hard to measure because you can't see them from a demo; you only find out by spiking the hardest interaction or by testing with a screen reader, versus bundle size which is just a number you can read off a build report.
3. The decision record captures *why* you chose what you chose for one grid, so it doesn't get re-litigated. The org-level contract defines the shape every table across teams must honor regardless of what renders it, so multiple teams don't independently diverge into inconsistent grid systems. Writing only the decision record means the next team building a table has no shared contract to build against and may pick a different library and different behaviors for the same kind of job.
4. Headless gives you the *opportunity* to build a correct ARIA grid or use semantic `<table>` markup — it doesn't do it for you. A team that picks headless for control and skips the accessibility work (Lesson 9) can end up less accessible than a full-featured library's accessible-by-default markup.
5. Not necessarily the same library — they can implement different underlying tech (e.g., hand-rolled for the 40-row table, a full-featured or headless grid for the grouping-heavy reporting grid) as long as both honor the same org-level contract: column definition shape, state shape, selection model, bulk-action interface, and accessibility bar. The contract is what they must share; the implementation underneath it doesn't have to match.

</details>

## TL;DR

- Three postures — full-featured, headless, hand-rolled — trade control for velocity in opposite directions; there's no universally correct pick, only a correct pick for your requirement surface.
- Write your requirement surface (core vs someday) *before* looking at any library's homepage, or the homepage will convince you that you need everything it sells.
- Spike the hardest real interaction (inline editing, cross-page selection, sticky+frozen+virtualized together) in each shortlisted candidate — never decide from a demo page.
- Score on extensibility and who-owns-the-a11y-tree first; bundle size and license cost are real but easier to measure and easier to overweight.
- Read the actual license for the feature tier you'll use, not the tier shown in the "getting started" demo.
- Hand-rolling a real 100k-row grid re-derives most of Lessons 1-9 as code you maintain forever — a legitimate choice only if that cost is made visible up front.
- Produce two artifacts: a decision record (why this library, what was rejected and why) and, if more than one team has tables, an org-level grid contract (column defs, state shape, selection-as-query, bulk-action interface, a11y bar) that decouples product table behavior from whichever library renders it.
- Headless is not automatically more accessible — it's an opportunity you still have to build out.
- A contract needs a documented escape hatch, or teams will route around it and recreate the fragmentation it was meant to prevent.
