# L07 — Design Information Architecture and Navigation That Match Users' Models

> **The navigation that mirrors your org chart is navigation designed for your company, not your users**: structure and label content around how users categorize the world, validate those groupings with card sorts, and recognize that "we need search" is often a structure problem wearing a different mask.

**Tier:** Advanced  ·  **Lesson handle:** A proposed IA for a real area (top-level groups, sub-items, user-language labels) justified by how users categorize, a card-sort validation plan, a navigation pattern fitted to depth and breadth, and one "we need search" complaint diagnosed as structure.

---

## Intuition

Imagine walking into a large research library for the first time. You need to find a book on urban water infrastructure. You don't know where anything is. You walk to the shelves and discover they're organized by the departments of the university that donated each collection: Engineering Faculty Donations, Architecture Faculty Donations, Urban Studies Faculty Donations. The book you need probably exists somewhere in this library. But because the organization reflects the internal structure of the institution rather than the subject relationships between the books, you can't find it without already knowing what you know.

A librarian who understood this would have organized the shelves around topics — civil engineering, environmental systems, urban planning — and built a catalog so that someone arriving with a vague problem ("I need to understand how cities move water") could navigate to the right neighborhood and then drill down. The Dewey Decimal System, for all its peculiarities, is organized around what people come looking for, not around how the library was staffed.

This is information architecture. The user never sees the IA. They see shelves, tabs, sidebars, search boxes, and breadcrumbs. But the IA is the invisible skeleton those surface controls hang on. When the skeleton is shaped wrong, no amount of polish on the navigation controls will fix the experience. You can dress up a bad skeleton with a beautiful UI — smooth animations, a tasteful color palette, a search bar that autocompletes — and users will still stand in front of it, unable to find what they came for.

Your job at this rung is to get the skeleton right first, before you worry about what it wears.

---

## What's actually happening

### Information architecture is not navigation

People use these words interchangeably in product conversations and pay for it later. They are distinct things with a specific relationship: information architecture is the underlying structure and labeling of content; navigation is the surface control system that lets users move through that structure.

Good IA with bad navigation is a well-organized library with confusing signage — the books are in the right place, the person just can't find the right aisle. Bad IA with polished navigation is a library where the books are shelved by donation date, wrapped in gorgeous hand-lettered signs pointing to each shelf. The signs are impeccable. The problem is the shelves.

Conflating the two is dangerous because it sends teams solving the wrong problem. If users can't find the "Submit a Claim" workflow, someone proposes a redesigned mega-menu. But if "Submit a Claim" is buried under "Adjudication Engine > Active Queue Management > New Record," no navigation pattern will rescue it. The label "Adjudication Engine" is the failure. Changing the menu from a sidebar to tabs doesn't help.

IA has three components:

**Organization.** How content is grouped and categorized. Is "Billing" a top-level group or a sub-item under "Account"? Does "Help" live in the header nav or inside each section? These are organizational decisions, and they compound — a wrong grouping at the top level propagates confusion down every branch.

**Labeling.** What you call each group and each item. Labels are promises. When a user clicks "Resources," they expect to find resources — but if different people on the team use "Resources" to mean different things (downloads? help articles? API docs?), the label fails its promise. Labels are the most consequential and most under-examined part of IA work.

**Navigation.** The controls — tabs, sidebars, breadcrumbs, menus, pagination, search — that let users move through the structure. Navigation is downstream of IA. You choose navigation patterns after you understand the structure's depth and breadth, not before.

```json
{
  "label": "Claims",
  "path": "/claims",
  "children": [
    { "label": "Open Claims", "path": "/claims/open" },
    { "label": "Submit a Claim", "path": "/claims/new" }
  ]
}
```
*The IA tree expressed as the config a nav component would actually consume — user-language labels, not internal names.*

### IA must mirror users' categories, not your schema

There is a reliable failure mode in product development: the team structures the product to match how they think about the product. Engineers organize features by the database tables they touch. PMs organize features by the team that owns them. Product areas grow to reflect the org chart, not user needs.

Users don't know your org chart. They don't know which team owns "Payments" versus "Billing." They don't know that "Integrations" is technically a different team from "Connected Apps." They arrive with a mental model shaped by their own experience — their previous products, their vocabulary, their task structure — and they try to map that mental model onto what they see.

When the product's structure matches the user's mental model, finding things feels natural and fast. When it doesn't, every action requires translation. The user has to guess which internal category their need maps to. This is cognitive overhead, and it scales badly: every additional page that requires translation is another drop of trust lost.

The practical implication is that IA is a discovery problem before it is a design problem. You cannot sit in a conference room and decide how users categorize things. You have to go find out.

### Card sorting: how to discover natural groupings

A card sort is a simple research method for discovering how users naturally group and label content. You give participants a set of content items — one per card, either physical or digital — and ask them to sort the cards into groups that make sense to them, then label each group.

The output of a card sort is not a final IA. It is a map of how users categorize. Sometimes the results are clean and obvious. Sometimes they surface surprising groupings that a team would never have predicted. Sometimes they reveal that users use different mental models and there is no single "correct" grouping — which is itself important design information.

**Open card sort.** Participants create their own groups and name them. You provide the items; they provide the structure. Use this when you're doing initial IA discovery and have no strong hypothesis about the right grouping. The outputs are messy and require analysis, but they surface user-generated labels and reveal which items users associate with each other.

**Closed card sort.** You provide both the items and the predefined groups. Participants assign items to groups. Use this when you already have a proposed IA and want to validate whether users can correctly route items to it. This is a validation tool, not a discovery tool.

For most teams working on an early IA, the sequence is: open card sort to discover groupings, then a closed card sort or tree test to validate the proposed structure. Tree testing is a related method: you show users only the IA tree (no visual design, no navigation chrome) and give them findability tasks — "where would you go to submit a claim?" — to measure whether the structure supports wayfinding before you build anything.

You don't need a large sample. Five to eight participants will reveal the most common patterns. The goal is not statistical significance; it's surfacing the dominant mental models.

### Labels are promises in the user's language

A label is not a neutral technical descriptor. It is a promise about what lives behind it. When a user reads a navigation label and clicks it, they have a prediction — "this is what I'll find." When the prediction is wrong, trust erodes. When it's consistently wrong, users stop navigating and go straight to search, or they abandon.

The failure pattern is almost always jargon. Internal jargon, technical jargon, legal jargon. "Adjudication Engine" instead of "Claims." "Asset Repository" instead of "Files." "User Lifecycle Management" instead of "Accounts." These labels describe the system's internals, not the user's task.

The fix is to use the words users use. This sounds obvious and is consistently ignored, because the words users use feel imprecise or informal to the people who build the product. "Claims" feels too plain. "Submit a Request" feels too vague. "Adjudication Engine" sounds serious and professional. But the product is not for the people who built it.

Finding the right labels requires listening. Listen to support tickets — the words users use when something goes wrong are often the words they use when something goes right. Listen to user interviews. Run open card sorts and pay close attention to what users name their own groups, not just how they group the items. The card sort's labels are often better navigation labels than anything the team has proposed.

One reliable heuristic: if a new user, encountering the label for the first time, would not be able to predict what's behind it, the label is failing. Test labels on people who don't know the product.

### Choosing a navigation pattern by depth and breadth

Once you have a structure, you choose a navigation pattern that fits its shape. This is a matching problem, not an aesthetic one.

The key variables are **breadth** (how many items at each level) and **depth** (how many levels deep the structure goes). A shallow, wide structure is a different problem from a narrow, deep structure.

**Tabs** work well for shallow, wide structures with a small number of top-level sections — roughly three to seven — where each section is a roughly equal peer. Tabs keep all options visible simultaneously, which reduces cognitive load when the sections are few enough to scan at a glance. When you have twelve top-level sections, tabs become unworkable.

**Sidebars** work for structures with more sections, or where users need to navigate deeply within a section. A sidebar can reveal hierarchy — parent items and nested sub-items — without hiding options. They're common in dashboards and admin panels where the breadth of the structure exceeds what tabs can hold.

**Mega-menus** address structures that are broad at the top level and need to expose the second level simultaneously. They work when users benefit from seeing the full scope at once — large e-commerce sites use them to surface categories and sub-categories in a single glance. They fail when the content is too varied to scan quickly, or when the information hierarchy isn't genuinely tree-structured.

**Search-first navigation** is appropriate when the content volume is large enough that hierarchical navigation is impractical — a library catalog, a large knowledge base, a product with tens of thousands of SKUs. But search-first is not a substitute for structure; it is a navigation pattern that requires a strong underlying structure to return good results. Search on a badly labeled, poorly organized corpus surfaces garbage.

The structural spectrum runs in two axes: **flat to deep** (one level versus many nested levels) and **broad to narrow** (many options per level versus few). Flat-broad structures need horizontal navigation patterns. Deep-narrow structures need hierarchical patterns that reveal nesting. Most real products live in the middle and benefit from a primary navigation (top-level sections) and a secondary navigation (within-section navigation) that are distinct from each other.

### "We need search" as a structure problem in disguise

When users can't find things, two solutions get proposed: fix the navigation, or add better search. Search is frequently the wrong answer, for a reason that's easy to miss.

Search doesn't replace structure — it operates on top of it. When a user types a query into a search box, the system returns results from the underlying corpus. If that corpus is poorly labeled ("Adjudication Engine" instead of "Claims"), the search results will surface poorly labeled items. If the groupings are incoherent, the results will be incoherent. Search is a retrieval mechanism, not an organization mechanism.

The other failure mode: search shifts the burden to the user. To use search well, a user has to know the right vocabulary. They have to know that the thing they're looking for is called a "claim" not a "ticket" not a "case" not a "request." When the product uses internal jargon, search advantages users who already know the product's vocabulary — the power users, the long-tenured employees — and fails new users who are still learning the language.

The diagnostic is to look at what users actually search for. If the top search queries are things that should be navigable — "how do I submit a claim," "where do I find my invoices," "how do I add a user" — those are structure failures wearing a search costume. The user resorted to search because navigation didn't work. Adding better search autocomplete makes the symptom slightly less painful; fixing the IA fixes the cause.

This doesn't mean search is never the right answer. For content-heavy products, document libraries, and corpus-search use cases, search is the primary navigation pattern and deserves real investment. The point is: reach for structure diagnosis before reaching for better search tooling.

### Spectrums, not binaries

IA thinking benefits from seeing things on spectrums rather than as binary choices.

**Flat vs. deep.** Flat structures — everything reachable in one or two clicks — reduce navigation effort but increase visual clutter at each level. Deep structures hide clutter but require users to make more correct decisions on the way to their goal. Most products live on a spectrum: flat for the most common tasks, deeper nesting for less common configuration.

**Broad vs. narrow.** Broad structures — many options per level — give users more choices per decision. Narrow structures — few options per level — reduce per-decision load but may require more levels. The research finding that people can hold roughly seven items (plus or minus two) in working memory is not a hard cap on navigation items; it's a signal that around seven to nine top-level items, users start to scan rather than read, and labels become more important.

**Discovered vs. imposed.** Some IA decisions come directly from card sort research (discovered). Others are imposed by design constraints — legal requirements, technology limitations, business logic that users don't control. Good IA work is honest about which decisions are driven by user research and which are imposed, so the team can prioritize fixing the imposed ones when they create friction.

---

## The workflow (copy this)

**When to run this:** Any time you're designing a new product area, restructuring an existing one, or diagnosing persistent navigation complaints from users.

**Time:** One to two days of research prep + a few hours of synthesis.

1. **Inventory your content.** List every item users need to find or reach in the area you're structuring. Include the items users currently struggle to find (pull from support tickets, search logs, usability test notes). Don't organize yet — just enumerate. Aim for a complete list, not a tidy one.

2. **Identify the user's vocabulary.** For each content item, note what users call it. Check support tickets, interview notes, and open card sort results from earlier research (Rung 3 and 4 outputs). If you have none, write the item in the most plain-English way you can and plan to validate.

3. **Run or imagine a card sort.** If you have access to five or more representative users, run an open card sort: give each participant the content items from step 1 (one per card) and ask them to group the cards in a way that makes sense, then name each group. If you're working alone, do a solo imaginary sort — group the items as you think a user would, name the groups in user language, and flag every guess as needing validation. Record the groups and labels.

4. **Draft your top-level groups.** From the card sort results, identify the two to five clusters that appear consistently across participants. These become your candidate top-level navigation groups. Give each group a label in user language, not internal jargon. Ask: would a new user predict what lives here?

5. **Populate the second level.** Under each top-level group, list the sub-items. Check that each sub-item belongs more naturally here than anywhere else. Items that seem to belong in two places are signals of unclear grouping — note them.

6. **Choose a navigation pattern.** Count your top-level groups. If three to six: consider tabs or a top navigation bar. If six to twelve: consider a sidebar. If twelve or more, or if the content volume is very high: consider search-first with a strong categorization taxonomy. Match depth and breadth to the pattern.

7. **Pressure-test findability.** For your five most important user tasks, trace the path through your proposed IA: starting from the home screen, how many clicks to reach the destination? Are the labels on the path predictable? Could a new user complete this trace without knowing your product? Every path that requires inside knowledge is a gap.

8. **Plan your validation.** Design a tree test or closed card sort to validate the proposed structure with real users before committing to implementation. Define the three to five findability tasks you'll test. Set a success threshold: if fewer than a certain proportion of users complete the task correctly, revisit the structure.

---

## Produce the artifact

The artifact for this rung is a three-part deliverable: an IA tree, a card-sort validation plan, and a label table.

```
=== IA TREE ===

Product Area: [name the area]
User population: [who navigates this]
Source of groupings: [card sort results / interview synthesis / solo analysis — be honest]

Top-level groups and sub-items:

  [Group 1 Label]
    - [Sub-item]
    - [Sub-item]
    - [Sub-item]

  [Group 2 Label]
    - [Sub-item]
    - [Sub-item]

  [Group 3 Label]
    - [Sub-item]
    - [Sub-item]
    - [Sub-item]
    - [Sub-item]

  [Group 4 Label]
    - [Sub-item]
    - [Sub-item]

Navigation pattern chosen: [tabs / sidebar / top nav / search-first / hybrid]
Rationale: [number of top-level groups, depth, breadth]

Items that could belong in multiple groups (ambiguous placement):
  - [Item]: could fit under [Group A] or [Group B] — resolved by [decision + rationale]

"We need search" diagnosis (if applicable):
  Complaint: [describe the complaint]
  Root cause: [structure problem / label problem / genuine volume problem]
  Structural fix: [what to change in the IA tree]


=== CARD-SORT VALIDATION PLAN ===

Method: [Open / Closed / Tree test]
Justification: [why this method fits the question]

Participants: [how many, what profile]

Items to include: [list the cards, 15-40 items for a useful sort]

If tree test:
  Findability tasks to test:
    1. [Task scenario — specific, realistic, written in user language]
    2. [Task scenario]
    3. [Task scenario]
    4. [Task scenario]
    5. [Task scenario]

  Success threshold: [e.g., "at least 4 of 5 users reach the correct node without backtracking"]

What we'll do if we fail the threshold: [revisit grouping / relabel / both]


=== LABEL TABLE ===

| Internal / Jargon Label    | User-Language Label Candidate | Source (card sort / interview / support log) | Confidence |
|----------------------------|-------------------------------|----------------------------------------------|------------|
| Adjudication Engine        | Claims                        | Support tickets: users search "claim"        | High       |
| Asset Repository           | Files                         | Interview synthesis                          | Medium     |
| User Lifecycle Management  | Accounts                      | Open card sort participant labels            | High       |
| Connected Integrations Hub | Integrations                  | Solo analysis — needs validation             | Low        |

Notes on labels with low confidence: [what you'll do to validate]
```

---

## Pitfalls

**Pitfall 1: Mirroring the org chart**
The tell: your top-level navigation groups map one-to-one to team names or departments. "Billing Team," "Integrations Team," "Platform." Users do not know your org chart and will not route their needs through it.
Fix: Start from user tasks, not team ownership. Ask "what is the user trying to do?" and group by task affinity. If you catch yourself saying "that feature belongs to the Integrations team" to justify a navigation decision, you've fallen in. Restructure around the user's mental model, then handle internal team handoffs separately.

**Pitfall 2: Labeling in internal jargon**
The tell: labels that only employees who've been onboarded understand. Terms like "Adjudication Engine," "Queue Management," "Entity Resolution," "Provisioning Hub." These terms are meaningful to builders; they're opaque to users.
Fix: Use the words users use. Pull from support tickets, interview notes, card sort labels. When in doubt, use the plainest possible English and validate. A label should be predictable to someone encountering the product for the first time.

**Pitfall 3: Hierarchies that are too deep**
The tell: users need five or six clicks to reach common tasks. Paths require holding multiple levels of category in working memory simultaneously.
Fix: Audit the depth of your most common user tasks. If any require more than three clicks from the home screen, investigate whether flattening is possible. Not all content needs to live at equal depth; prioritize the most frequently accessed items by raising them in the hierarchy.

**Pitfall 4: Conflating IA with navigation**
The tell: "we need a better sidebar" is proposed as the fix for a findability problem, but no one has examined the underlying groupings and labels.
Fix: Before redesigning navigation controls, diagnose the IA. Trace five findability failures back to their root: is the item in a surprising group? Is the label misleading? Is the item missing from the structure entirely? Navigation redesigns that don't address IA failures will reproduce the same findability problems in a different visual shell.

**Pitfall 5: Adding search instead of fixing structure**
The tell: "users can't find X" → "let's improve search." The search improvement is scoped, built, and shipped. Users still can't find X because the item is labeled "Adjudication Engine" and no one searches for that.
Fix: Audit search query logs. If top queries are for navigable items — things that should appear in the nav — treat each query as a structure or labeling failure and fix the underlying IA. Reserve search investment for genuine corpus-scale findability problems.

**Pitfall 6: Never validating with users**
The tell: the IA is designed in a conference room, the navigation is built, the product ships, and usability testing happens after launch — if at all. The team is confident in its groupings because they "make sense."
Fix: Run a tree test or closed card sort on the proposed IA before any UI is built. This is the cheapest possible validation gate — a tree test is just a text outline; participants click through it on a phone. A few hours of testing before engineering commits can prevent weeks of rework after launch.

---

## Terms used

- **Information architecture (IA):** The underlying structure, organization, and labeling of content in a product — how things are grouped, what they're called, and what hierarchy they live in. IA is invisible to users; they experience it through navigation.

- **Navigation:** The surface control system — tabs, sidebars, menus, breadcrumbs, search — that allows users to move through an IA. Navigation is downstream of IA; bad structure cannot be fixed by better controls.

- **Card sort (open and closed):** A research method where participants organize content items into groups that make sense to them. In an open card sort, participants also name the groups; used for discovery. In a closed card sort, groups are predefined; used for validation.

- **Tree testing:** A findability research method in which participants navigate a text-only IA tree (no visual design) to complete task scenarios, revealing whether the structure supports wayfinding before any UI is built.

- **Taxonomy:** The classification system underlying an IA — the set of categories, their relationships, and the rules governing what belongs where.

- **Labeling:** The practice of naming navigation items, categories, and sections. Labels are promises about what lives behind them; good labels use user language and are predictable to someone encountering the product for the first time.

- **Findability:** Whether a user can locate a specific item or reach a specific task starting from an arbitrary point in the product. Findability is binary in effect — a feature behind an unfindable label may as well not exist.

- **Mental model:** The user's internal representation of how a system works, built from past experience with similar products, analogies, and direct exposure. IA should match user mental models, not the system's internal data model.

- **Taxonomy:** See above — the formal structure of category relationships. A taxonomy defines what is a peer of what, and what is a sub-category of what.

- **Touchpoint:** Any point where the user interacts with the product — a page, a notification, a button. In IA work, touchpoints are the nodes users navigate through.

- **Friction point:** A moment in a flow where the user slows down, hesitates, makes an error, or abandons. In navigation, friction points often trace back to mislabeled or misplaced items in the IA.

- **Drop-off:** The point in a flow where users exit without completing their task. Navigation drop-offs often reveal IA failures — the user couldn't find where to go next.

- **User flow:** The sequence of steps a user takes to complete a specific task. IA work checks that every step in a user flow follows a predictable path through the structure.

---

## Going deeper

**Read:** Peter Morville and Louis Rosenfeld's *Information Architecture for the Web and Beyond* is the canonical deep reference for IA practice. Donna Spencer's *Card Sorting* covers the method in practical detail. Nielsen Norman Group has published extensively on navigation patterns and tree testing; their articles on navigation design are qualitative, grounded, and well-illustrated.

**Practice:** Take a product you use regularly and audit its top-level navigation. For each label, ask: would a new user predict what lives here? For each group, ask: does this grouping reflect how users think about the problem, or how the company is organized? Write a brief IA critique — what you'd keep, what you'd rename, what you'd reorganize, and why.

Run a solo card sort on a product area you're actively designing. Write the content items on index cards or sticky notes, clear a table, and sort them as you think a representative user would. Name each pile. Then ask a colleague who isn't close to the product to re-sort the same cards. Compare your groupings to theirs. Every disagreement is a signal worth investigating.

If you have access to five users, run an open card sort using a free tool (several browser-based card sort tools exist). The raw results will be rough, but the labels participants generate for their own groups are often more useful than anything the team would have chosen.

**Bridge to Rung 8:** Rung 8 is about wireframing, choosing fidelity, and running heuristic evaluations. The IA work you do at Rung 7 is the prerequisite. When you arrive at wireframing, you're translating an already-validated structure into a visual hierarchy. The heuristic "match between system and real world" — one of Nielsen's ten — is directly about whether your labels and organization reflect user vocabulary and mental models. When you evaluate a wireframe against that heuristic, you're asking whether the IA is expressed faithfully in the visual design. Getting the skeleton right at Rung 7 makes Rung 8 a question of execution, not rework.
