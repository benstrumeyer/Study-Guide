# Rung 10 — Composing the Workflow Discipline Into a Coherent System

> **Patterns done well still fail if they don't cohere**: every lesson on this ladder taught you a piece — table design, form persistence, state handling, dashboards, queues, admin UX — but a product that executes each piece well in isolation and incoherently as a whole still punishes the expert daily user who lives inside it.

**Tier:** Master  ·  **Lesson handle:** A system-level UX dossier for a real or realistic enterprise product: the cross-cutting density/navigation/vocabulary/personalization spine, a build sequence justified by frequency and stakes, the enterprise-reality constraints, and the review principles — presented as to a design review.

---

## Intuition

Picture two cities.

The first city grew organically. Each neighborhood was designed by a different architect, each with their own vision of what a street sign should look like. In the financial district, street names are printed in white on green. In the arts quarter, they're black on cream ceramic tiles. In the residential grid, they're engraved stone pillars. Every sign is individually beautiful. Every one follows the conventions its architect found sensible. Tourists think it's charming.

Now imagine you work in that city. Every single morning, navigating the seven blocks from your parking garage to your office, you have to re-read the signs. Not because you don't know the route — you've walked it five hundred times — but because your brain cannot cache the visual pattern for "street sign" in this city. There is no pattern. There are thirty patterns. The cognitive load is small per block and enormous over a lifetime.

The second city was built on a grid with a unified signage system — white letters on dark green, consistent mounting height, consistent placement at each corner. No sign is individually beautiful. Collectively, they make the city navigable without looking. Residents stop seeing the signs after their first month because the visual pattern is so consistent it becomes subconscious. They navigate by muscle memory while their mind is free for other things — the meeting they're walking toward, the email they're composing, the colleague they're speaking to.

That is the difference between a product that implements every pattern correctly in isolation and one that composes them into a coherent system. Your expert daily user lives in your product the way a professional lives in their city. Every time they have to stop and consciously read the UI — to figure out whether this button will confirm or cancel, whether this table sorts client-side or server-side, whether saving here is optimistic or requires a submit — they pay a cognitive tax. Multiply that by eight hours a day, two hundred working days a year, five years of employment, and you begin to understand why coherence is not an aesthetic preference. It is the mechanism by which the muscle memory you have been training since Rung 1 either transfers or fails.

Coherence is the capstone because you cannot build it from a single lesson. It is the property that emerges only when every earlier pattern is composed around a shared spine.

---

## What's actually happening

### The four dimensions of the spine

A coherent enterprise product has a cross-cutting spine with four interlocking dimensions. Getting any one of them wrong unravels the others.

**Information density philosophy.** Every product has an implicit density contract with its users. Some products feel like spacious consumer apps: generous padding, large type, single-action screens. Others feel like Bloomberg terminals: information packed to the edges, dozens of values per viewport. Neither is wrong in the abstract, but your product must pick a philosophy and hold it. The expert daily user calibrates their scanning behavior to the density contract. When a product oscillates — dense tables next to airy form screens, compact toolbars above generous modal dialogs — the user has to recalibrate constantly. Their eyes are trained for one density and keep getting surprised by the other.

The discipline here is not to pick a single density and apply it rigidly but to define density tiers and map them to context deliberately. Data tables and queue screens earn compact density because users are scanning, not reading. Onboarding wizards and destructive-action confirmations earn more breathing room because stakes and clarity matter more than throughput. What you cannot do is let density vary by accident — because that component was built by a different team, or because a designer made a local decision without asking where it fit in the system.

**Navigation model.** A navigation model has to do two things simultaneously that are in tension: it has to be discoverable by users who are new to a given area of the product, and it has to stay out of the way of users who are not. In a consumer product with a handful of screens, this is easy. In an enterprise product with hundreds of screens across multiple modules, it is the central design problem.

The navigation model that scales is not the one with the most entries. It is the one where the user can reliably predict which corner of the product a capability lives in before they have used it, because the taxonomy reflects their mental model of their own job. A claims processor thinks in terms of "my queue," "cases I'm working," "accounts," and "reports." A product whose navigation is organized by the engineering team's module boundaries — "core," "v2 engine," "admin," "legacy portal" — forces every user to maintain a translation layer between how they think and how the product is organized.

Navigation also needs to scale vertically. The top-level sections should number six to nine — the human working memory limit that allows glanceability. Below that, the second and third level of organization can be denser, but only if the first level is strong enough to be a reliable starting point. Deep hierarchies collapse when users can't predict which branch a capability lives in.

**Interaction vocabulary.** This is the most underrated dimension of the spine and the most expensive to fix once broken. Interaction vocabulary means: a given control, placed in a given position, behaves the same way everywhere in the product.

If a chevron icon on a row always expands inline detail, it must always expand inline detail — not open a side panel in one module, navigate to a detail page in another, and expand inline in a third. If a red destructive action always lives at the far right of a button group, it must always live there. If pressing Escape always closes the topmost overlay, it must always close the topmost overlay. These are not stylistic preferences. They are the grammar of your product's language. Every time you break the grammar, the user has to consciously parse instead of fluently read.

Building a shared interaction vocabulary requires explicit documentation — not a style guide with color swatches, but an interaction pattern library that specifies the behavioral contract of each control, not just its visual form. "The kebab menu holds secondary row actions" is a vocabulary rule. "The kebab menu is three dots" is a style rule. You need both, but the behavioral contract is the one that actually governs muscle memory.

**Personalization and saved state.** Personalization is the dimension of the spine that is most commonly implemented per-screen and least commonly implemented as a system. A user saves a custom column configuration on the accounts table. They come back the next day — the configuration is there. They switch to the contacts table, configure it similarly, and come back the next day — also there. They switch to a different browser on the same account — gone. They log in on a new device — gone.

System-level personalization means saved state follows the user across the product, not the device; across sessions, not just the tab; and across screens of the same type, not just the specific screen where it was set. Column configurations, density preferences, saved views, sidebar collapse state, recently visited records, notification preferences — all of these belong to the user's account, not to their local storage. The expert daily user has calibrated their workspace to match their workflow. Resetting it is not a minor inconvenience. It is the equivalent of rearranging their physical desk while they were away.

The system also needs a coherent mental model for what is personal (my saved view, my density preference) versus what is shared (a team filter preset, an admin-configured default). When those two categories blur — when a "shared" view can be overwritten by a personal preference without surfacing the conflict — users start distrusting their own configurations.

### Coherence is not consistency for its own sake

There is a failure mode called consistency theater: a team invests enormous effort in making every screen look the same while not asking whether any of those screens actually transfer muscle memory from another. Visual sameness is not coherence. Coherence is the property that a user who has learned to do a thing in one part of the product can do a related thing in another part without relearning.

The test is not "does this component look like the other components?" It is "does a user who has used this control type in one context get anything for free when they encounter it in another context?" If the answer is yes, you have coherence. If the answer is no — if every screen is visually identical but each one has its own behavioral rules — you have expensive decoration.

This distinction matters for how you evaluate design decisions. A new component that looks different but follows all the behavioral contracts is coherent. A new component that looks identical but breaks a behavioral contract is incoherent. The vocabulary is behavioral first, visual second.

### Build sequencing and the courage to cut

Composing a coherent system is also a sequencing problem. You cannot build everything at once, and the order you build in shapes both what users can do and what your team internalizes as load-bearing.

The right sequencing principle is not "build the most impressive feature first" or "build what the buyer asked for loudest in the sales call." It is: build the highest-frequency, highest-stakes workflows first. Highest frequency because those are the workflows where speed, density, and muscle memory matter most — where shaving three seconds off a task saves an hour per day. Highest stakes because those are the workflows where getting the UX wrong produces business harm, not just inconvenience.

This principle requires courage because it almost always contradicts what some stakeholders want. The buyer wants to see the analytics dashboard. The CEO wants to demo the AI-powered recommendation feature. The daily users need the core queue triage workflow to not require three clicks where one would do. The daily user's workflow is less impressive in a demo. It is more important to adoption and renewal.

The sequencing discipline also means you will sometimes identify features that are beautiful, well-designed, and not worth building yet. A feature that no daily workflow needs — that would be used once a quarter by a power user — is a liability until the core workflows are fast and coherent. It adds to the vocabulary users have to learn, it adds to the navigation model someone has to understand, and it takes engineering time away from the workflows that renew the contract.

Cutting that feature, or deferring it, is a design skill. It requires being able to articulate which workflows are load-bearing and which are decorative, and being able to defend that argument against stakeholders who have invested emotionally in a capability.

### The unglamorous enterprise reality

A coherent system for enterprise has to account for five constraints that are largely invisible in the happy path but that break the system the moment you ignore them.

**Multi-tenancy.** Your product serves multiple organizations from the same codebase. Each organization has its own data, its own settings, its own users, and often its own branding expectations. The design must account for the fact that what looks like "the product" to a user is actually a tenanted slice. This matters for navigation (org-level settings vs product-level settings), for personalization (does a saved view belong to a user, a team, or an org?), and for admin UX (who can see what across org boundaries).

**Roles and permissions.** Real enterprise products have role hierarchies that are not clean. A user might be an admin in one part of the product and a viewer in another. A permission might depend on organizational context, record ownership, or time-based rules. The UI must handle permission-denied states gracefully at every level — not with a generic error, but with enough information to either self-serve (request access) or escalate (contact admin). Roles that are invisible until a user hits a wall are incoherent. Roles that are explained in context, before the user tries the action and fails, are coherent.

**Internationalization.** In practice, i18n means more than translating strings. It means designing for text expansion (German strings are often thirty to forty percent longer than English equivalents), right-to-left reading direction, date and number format variation, and the possibility that the same user might switch languages between sessions. A system that was designed with English text length as the assumed width will break visually when deployed to any market with longer strings. A navigation model that depends on label length to distinguish active state from inactive state will fail. The discipline is to treat text as variable-width from the first layout decision.

**Accessibility.** Daily users with low vision, motor impairments, or situational disabilities — using the product on a phone on a train, or in a noisy environment with one hand occupied — are a significant fraction of any enterprise user base and often invisible in design research. Accessibility in an enterprise context is not a compliance checkbox. It is the overlap between the power-user layer (full keyboard operability, screen reader compatibility, focus management) and the cohort of users who need it most. A command palette and full keyboard navigation serve both the expert who prefers not to use a mouse and the user with a motor impairment. Accessible color contrast serves both users in a dimly lit operations center and users with color vision deficiency.

**Audit and long-lived data.** Enterprise products generate data that may be required for compliance years after it was created. The audit trail is not a feature added after launch. It is a constraint that shapes data modeling, state transitions, and the design of destructive actions. Soft-delete instead of hard-delete, immutable records of approvals, timestamps on all state transitions — these are the foundations of an auditable system. The UX implication is that "delete" in an enterprise product almost always means "archive" or "deactivate," not irrecoverable destruction, and that confirmation dialogs for high-stakes actions need to state explicitly what will and will not be recoverable.

### Setting the review bar

A coherent system does not stay coherent by accident. It stays coherent because the team that builds it has explicit principles and uses them to evaluate new work before it ships.

The review bar has two layers: load-bearing conventions and negotiable ones.

Load-bearing conventions are the behavioral contracts that, if broken, degrade muscle memory or create navigation confusion. They are non-negotiable in code review and design review alike. "The kebab menu holds secondary row actions." "Pressing Escape closes the topmost overlay." "Destructive actions are always red and always placed to the far right of their button group." "Saved state is always server-persisted, never local-only." These are not stylistic guidelines. They are the grammar of the product. Breaking them requires a proposal, a team discussion, and a migration plan for any existing screens that would need to be updated.

Negotiable conventions are the stylistic choices that do not affect behavioral transfer. A table in a new module uses a slightly different row hover color because the designer thought it looked better — if it does not affect interaction, it is worth discussing but not worth blocking a release. Spending code review capital on negotiable conventions at the cost of load-bearing ones is a common failure mode in teams that have mistaken visual consistency for behavioral coherence.

Naming the distinction explicitly — "this is a load-bearing convention, it requires consensus to change; this is a negotiable convention, use your judgment" — is one of the highest-leverage things a design system lead or principal designer can do for a team. It prevents both anarchy (everything is negotiable, nothing is consistent) and rigidity (nothing is negotiable, the system cannot evolve).

The review bar also needs a temporal mechanism. Coherence erodes over time not because individuals make bad decisions but because the cumulative effect of many small individually-reasonable decisions is drift. Quarterly audits — "does the navigation model still reflect user mental models?", "are there behavioral inconsistencies that have accumulated since last quarter?", "has any module added a control that duplicates an existing one with slightly different behavior?" — keep the system from aging into the incoherent first city.

---

## The workflow (copy this)

The following is the process for assembling and defending a system-level UX dossier for a real or realistic enterprise product. Work through it linearly on a first pass; revisit non-linearly as you gather input.

**Step 1 — Inventory the existing patterns.**
List every distinct pattern in the product: data tables, forms, dashboards, queues, admin screens, modals, drawers, notifications, empty states. For each, note: what density tier it uses, where it lives in the navigation model, what behavioral contracts it establishes (how actions are invoked, how state is persisted, what keyboard behavior is supported).

**Step 2 — Audit for behavioral inconsistencies.**
Walk the inventory looking for cases where the same type of action behaves differently in different contexts. Document each inconsistency: where it occurs, what the user experiences, and which of the two (or more) behaviors is more coherent with the vocabulary you want to establish. Do not fix inconsistencies yet. Document them.

**Step 3 — Define the density philosophy.**
Write a one-paragraph statement of your product's density contract: what contexts justify what density tier, and what the criteria are for moving up or down the density spectrum. This statement becomes the standard against which new work is evaluated.

**Step 4 — Audit and document the navigation model.**
Map every top-level section and its second-level entries. Evaluate: does the taxonomy reflect user mental models of their job, or engineering module boundaries? Are there areas where a user could not predict which section a capability lives in? Document gaps.

**Step 5 — Write the interaction vocabulary.**
For each control type used in the product, write the behavioral contract: what it does, where it lives in layouts, what variants exist and when each applies, what keyboard behavior it supports, and what invariants must never be violated. This is not a visual spec — it is a behavioral spec.

**Step 6 — Define the personalization model.**
For every piece of user-configurable state in the product, classify it: personal (follows the user account across devices), shared (belongs to a team or org), or ephemeral (browser session only). Audit existing implementations for violations. Document the intended model clearly enough that a new engineer can classify a new piece of state without asking.

**Step 7 — Sequence the build backlog.**
Take the task inventory from Rung 2. Sort by frequency first, then by stakes. For any item in the top quartile by frequency or the top quartile by stakes, evaluate: is the current UX genuinely fast? Is the behavioral vocabulary consistent? Are the states (empty, loading, error, partial success) accounted for? Mark gaps as high-priority backlog. Mark features that sit in the bottom half of both frequency and stakes as candidates to defer or cut.

**Step 8 — Document enterprise-reality constraints.**
For each of the five enterprise constraints — multi-tenancy, roles/permissions, i18n, accessibility, audit/long-lived data — write one paragraph describing how the current product addresses it and one paragraph describing the gaps. This is not a full compliance audit; it is a forcing function to make invisible constraints visible.

**Step 9 — Name the load-bearing conventions.**
From the interaction vocabulary and density philosophy, extract the specific rules that are load-bearing: if broken, they degrade muscle memory or create navigation confusion. List them explicitly, with examples of what compliance and violation look like. Separately list the negotiable conventions.

**Step 10 — Assemble the dossier and present it.**
Consolidate Steps 1–9 into the dossier format below. The presentation is to a design review: walk the audience through the spine, the sequencing logic, the enterprise constraints, and the review principles. The goal is not approval — it is alignment. Every person on the team should leave knowing which conventions are load-bearing, which workflows are highest-frequency-highest-stakes, and what the review bar is.

---

## Produce the artifact

The system-level UX dossier follows this template. Fill each section for your real or realistic enterprise product.

```
# [Product Name] — System-Level UX Dossier
## Presented to: Design Review
## Date:
## Author(s):

---

## 1. The Density Philosophy

One-paragraph statement:
> [In this product, data tables and queue screens use COMPACT density because users are scanning
> for specific records. Detail and form screens use COMFORTABLE density because users are
> reading and entering data carefully. Modals for destructive actions use COMFORTABLE density
> because clarity matters more than throughput. Density never varies within a screen type
> across modules.]

Density tier definitions:
| Tier | Row height | Font size | Use when |
|------|------------|-----------|----------|
| Compact | [px] | [px] | Scanning, triage, high-volume queue |
| Comfortable | [px] | [px] | Reading, form entry, confirmation |
| [Add tiers as needed] | | | |

---

## 2. Navigation Model

Top-level sections (list 6–9):
1. [Section name] — [what it contains] — [mental model anchor for user]
2. ...

Second-level entries per section: [attach a tree or link to sitemap]

Known taxonomy gaps (places where users cannot predict which section holds a capability):
- [Gap 1: description]
- [Gap 2: description]

---

## 3. Interaction Vocabulary (Load-Bearing Contracts)

For each control type, one row:

| Control | Behavioral contract | Keyboard behavior | Invariants |
|---------|---------------------|-------------------|------------|
| Row kebab menu | Opens inline overflow with secondary actions | Space/Enter to open; Esc to close | Never holds primary actions |
| Bulk action bar | Appears when ≥1 row selected; shows count and available actions | Tab-navigable | States scope (page vs all matching) explicitly |
| Inline edit | Click cell to enter edit mode; Enter/blur to save; Esc to cancel | Full keyboard | Pessimistic for high-stakes; optimistic for low |
| Command palette | Cmd/Ctrl+K; searches all screens and actions by name | Full arrow+Enter navigation | Always dismissible with Esc |
| Destructive action button | Red; far right of button group; requires confirmation dialog | Focusable; Enter does NOT auto-confirm | Confirmation states count/scope of affected records |
| [Add controls as needed] | | | |

---

## 4. Personalization Model

| State | Scope | Storage | Persists across devices? |
|-------|-------|---------|--------------------------|
| Column configuration (per table type) | User | Server | Yes |
| Density tier preference | User | Server | Yes |
| Saved views | User or Team (flagged) | Server | Yes |
| Active filters (transient) | Session | Browser | No |
| Sidebar collapse state | User | Server | Yes |
| Notification preferences | User | Server | Yes |
| [Add as needed] | | | |

Known violations of the intended model:
- [e.g., "The contacts table column config is stored in localStorage; will be migrated in Q3"]

---

## 5. Build Sequence — Frequency × Stakes

Top-quartile by frequency (optimize for speed, density, keyboard):
1. [Workflow name] — [current state: fast/adequate/broken] — [gap if any]
2. ...

Top-quartile by stakes (ensure guards, audit, partial-failure handling):
1. [Workflow name] — [current state] — [gap if any]
2. ...

Deferred or cut candidates (low frequency AND low stakes):
- [Feature name] — [reason for deferral]

---

## 6. Enterprise Reality Constraints

### Multi-tenancy
Current state: [one paragraph]
Gaps: [one paragraph]

### Roles and permissions
Current state: [one paragraph]
Gaps: [one paragraph]

### Internationalization
Current state: [one paragraph]
Gaps: [one paragraph]

### Accessibility
Current state: [one paragraph]
Gaps: [one paragraph]

### Audit and long-lived data
Current state: [one paragraph]
Gaps: [one paragraph]

---

## 7. Review Bar

### Load-bearing conventions (non-negotiable; require team consensus to change)
1. [Convention] — Example of compliance: [x] — Example of violation: [y]
2. ...

### Negotiable conventions (use judgment; worth raising but not blocking)
1. [Convention]
2. ...

### Quarterly audit checklist
- [ ] Navigation model still reflects user mental models (verify with user research or support ticket analysis)
- [ ] No new controls have duplicated existing vocabulary with slightly different behavior
- [ ] All new personalization state is correctly classified (personal / shared / ephemeral)
- [ ] Density is consistent within screen types across modules added this quarter
- [ ] Enterprise-reality constraint gaps have not grown
```

---

## Pitfalls

**Pitfall 1: Local polish, global incoherence**
The tell: Individual screens look beautiful in isolation. In a walkthrough of a real workflow — one that crosses three screens — the user has to recalibrate their scanning pattern at each transition because density, vocabulary, or layout shifts unexpectedly.
Fix: Review new work in workflow sequences, not as individual screens. The design review should walk through a task, not showcase a screen. Ask explicitly: "What does the user already know from the previous screen, and does this screen build on that or require them to relearn?"

**Pitfall 2: Consistency theater that adds no transfer value**
The tell: Every screen uses the same component library. Visual audits pass. But a user who learns to do a thing in one module gets nothing for free when they try a related thing in another module, because the behavioral contracts differ even though the components look the same.
Fix: Distinguish visual consistency from behavioral coherence in design reviews. Add a behavioral contract question to the review checklist: "Does this control behave the same way as the same control type elsewhere in the product?"

**Pitfall 3: Building the beautiful feature before the frequent workflow**
The tell: The product demo is impressive. New users are impressed. After thirty days of use, adoption is low, and support tickets cluster around the core workflows that ship slowly. The daily users are compensating with spreadsheet workarounds.
Fix: Before any new feature enters the design sprint queue, require a frequency and stakes classification. Features that do not rank in the top half of frequency for daily users do not jump ahead of features that do. This is a process change, not just a design skill, and it requires buy-in from product and engineering leadership.

**Pitfall 4: Letting enterprise-reality constraints bury the daily user**
The tell: Multi-tenancy, roles, i18n, and audit requirements have been treated as features to add on top of a design, rather than constraints to account for in the design. The result is a product where every action is a confirmation dialog, every screen is half-taken by permission warnings, and the operator's actual workflow is buried under compliance machinery.
Fix: Account for enterprise constraints in the initial workflow design, not as a post-hoc layer. The audit trail should be invisible to the daily user — it is logged in the background, surfaced only in admin views. The role model should manifest as features being absent (not error messages when a user tries them). The i18n requirement should shape layout decisions from the start, not require a second pass to fix text overflow.

**Pitfall 5: No review bar, so coherence erodes**
The tell: The product was coherent at launch. Two years later, five modules have been added by different teams, each with slightly different density, slightly different keyboard behavior, slightly different column control behavior. No single change was egregious. The cumulative effect is the incoherent first city.
Fix: Establish and document the load-bearing conventions before the second module ships. Run quarterly coherence audits. Give someone on the team the explicit responsibility and authority to block work that violates load-bearing conventions.

**Pitfall 6: Personalization that resets per screen**
The tell: Users configure their workspace on the accounts table. When they navigate to the contacts table — the same control, the same type of data, the same workflow — the configuration is gone. Or they configure a dense view on their desktop and find the default on mobile. They stop configuring because the product does not honor configurations.
Fix: Treat personalization state as belonging to a user account, not to a browser or a screen instance. Audit all saved state for storage location. Migrate local-only configurations to server-persisted ones. Where a configuration applies to a pattern type (all tables, all list views), apply it globally rather than per-instance.

---

## Terms used

- **Expert daily user** — the resident operator who lives in the product all day, every day; the primary audience B2B UX optimizes for, valuing speed, density, and predictability over onboarding and delight.
- **Interaction vocabulary** — the shared set of controls and behaviors that mean the same thing everywhere in a product, enabling muscle-memory transfer.
- **Navigation model** — the structure that lets users move among the product's screens; must scale to hundreds of screens without getting lost.
- **Information density** — how much usable information and control is packed per screen area; in B2B, higher density generally serves the expert better than generous whitespace.
- **Density tiers** — selectable display densities (e.g. comfortable vs compact) letting the same user trade whitespace for information.
- **Workflow discipline** — the through-line of enterprise UX: design from tasks and workflows, optimize the expert daily user's throughput, and compose patterns into a coherent system.
- **Workflow** — a goal an operator carries across multiple screens, sessions, and sometimes multiple people; the true unit of B2B design.
- **Saved view** — a stored configuration of filters, sort, and columns a user can recall in one click.
- **Build sequencing** — ordering what to build by workflow frequency and stakes so the highest-leverage workflows ship first.
- **Frequency** — how many times per day/period a task is performed; high frequency justifies aggressive speed/density optimization.
- **Stakes** — the cost or consequence if a task goes wrong; high stakes justify guardrails and confirmation even at the cost of speed.
- **Progressive disclosure** — revealing complexity only as needed so a single product serves both novices and experts without overwhelming either.
- **Adoption** — sustained real use by daily users; the metric that renews enterprise contracts, distinct from the initial purchase signature.
- **Multi-tenancy** — serving multiple isolated customer organizations from one product, a baseline enterprise constraint.
- **Roles and permissions** — the model defining what each role of user is allowed to do; rendered in admin UI that must stay legible.
- **Settings inheritance** — the layering of org-, team-, and user-level settings where lower levels inherit or override higher ones.
- **Audit trail** — an immutable record of who did what and when, required for accountability in enterprise workflows.
- **Spreadsheet workaround** — a manual or spreadsheet-based process a user has improvised to fill an unmet need; a strong signal of a missing or broken workflow.
- **Task inventory** — a catalog of an operator's tasks, each tagged with frequency, stakes, and the screens it touches; the starting artifact before screen design.
- **Power-user layer** — the set of efficiency affordances (keyboard, palette, shortcuts, density, saved views, bulk actions) that reward expert daily users.
- **Command palette** — a searchable overlay to jump to any screen or run any action by name, usually keyboard-invoked.
- **Keyboard operability** — full ability to use the product without a mouse, critical for high-frequency expert work.
- **Stakeholder roles (buyer / admin / daily user)** — the three distinct people in B2B: the buyer who signs the contract, the admin who configures the product, and the daily user who lives in it; their incentives diverge.
- **Permission-denied state** — a state shown when the user lacks rights to an action or resource; should explain who to ask rather than just block.

---

## Going deeper

**Read:**
- The prior nine lessons in this ladder, read as a system: each one describes a pattern that must now cohere with all the others. Re-read Rung 1 after completing Rung 10 — the inversion of consumer vs. expert design should now feel like a full philosophy, not an observation.
- Any post-mortem or retrospective from a product team that rebuilt a navigation model after it stopped scaling. The failure modes are instructive and consistent: taxonomy organized by engineering boundaries, too many top-level sections, no second-level predictability.
- The literature on design systems — not the component library construction, but the governance: what makes a convention load-bearing, how you communicate the distinction to a large team, how you run audits without creating bureaucracy.

**Practice:**
- Take a product you use every day — any complex tool — and audit it against the four spine dimensions: density philosophy, navigation model, interaction vocabulary, personalization. Write one paragraph on each. Identify the single most incoherent thing about it and trace why it happened.
- Build the dossier template for a product you have worked on or are working on. Stop at Step 3 (the interaction vocabulary) and count how many behavioral inconsistencies you find. The number is a proxy for how much coherence drift has already accumulated.
- Present the build sequencing section of a real backlog to a stakeholder who favors a low-frequency impressive feature. Practice articulating the frequency × stakes argument without dismissing the feature — the goal is deferral, not elimination, and the argument must respect the feature's value while defending the daily user's priority.

**Bridge (this is the capstone):**
Rung 10 has no next rung on this ladder because coherence is the synthesis of everything below it. The through-line from Rung 1 — the expert daily user lives here, values speed and predictability, and pays a cognitive tax every time the product surprises them — runs through every pattern and terminates here. The workflow discipline means: start with tasks, tag them by frequency and stakes, design every state, compose every pattern around a behavioral spine, sequence your build by what the daily user needs most, account for the unglamorous enterprise constraints, and set a review bar that keeps the system habitable for years.

The expert daily user cannot articulate what coherence feels like from the inside. They just know that some products make them feel fast and some products make them feel slow, and they cannot always say why. The designer who understands this ladder knows why. That knowledge is the deliverable of Rung 10.
