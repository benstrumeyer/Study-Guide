# Lesson 9 — Admin, Roles, Permissions, and the Power-User Layer

> **The surfaces consumer products never need are what make enterprise software beloved or merely tolerable**: the admin layer and the power-user kit are where daily users are either respected or abandoned.

**Tier:** Expert  ·  **Lesson handle:** The admin-and-power-user layer for a real product: a readable roles/permissions view, the org/team/user settings inheritance model, a safe impersonation flow, and the power-user kit with a progressive-disclosure rationale.

---

## Intuition

Picture a large office building. Every employee has a keycard. Most keycards open the lobby, their floor, and the shared kitchen. A department manager's card also opens the supply room and the server closet on their floor. The head of security's card opens everything — but the system logs every door they pass through, and their access is reviewed quarterly. Nobody had to read a manual to understand this. You swipe, the light turns green or red, and if it turns red there is a small sign that says "Contact Facilities." The rules are embedded in the physical artifact, not in a forty-page policy document.

Now picture the master electrician who has worked in that building for ten years. She does not use the elevator because it is slower than the stairs she has memorized. She knows which light switches are in pairs, which breakers are mislabeled, and which outlet is on a dedicated circuit. Her panel — the one behind the locked gray door in the basement — is dense with labeled switches and a laminated cheat-sheet she typed herself. She did not want that panel simplified for a visitor. She wanted it accurate, complete, and fast.

These two images are the two problems this lesson solves. The keycard system is the admin and permissions layer: a legible, enforceable model of who can do what, designed so the person granting access understands what they are granting and the person receiving access understands what they have. The master electrician's panel is the power-user kit: a layer of efficiency that rewards the expert daily user who has put in the hours, without forcing that density on everyone else.

The insight that connects them is progressive disclosure. The building's lobby is simple. The basement panel is complex. The same building contains both, and you only encounter the basement panel if you have a reason to be there. One product, two audiences, one architecture.

---

## What's actually happening

### The three-party problem in admin design

When you design a consumer app, the person who pays for it and the person who uses it are usually the same human. When you design a B2B product, they are almost certainly different. The buyer signs the contract. The admin configures the product — sets up teams, creates roles, decides which features are enabled for which groups. The daily user lives in the product all day. Their incentives diverge significantly.

The buyer cares about compliance, cost, and headline features. The admin cares about not accidentally giving the wrong person access to sensitive records and not getting a 2 a.m. call because a user got locked out. The daily user cares about none of this — they just want to do their job without friction.

This means admin design is not the same as daily-use design. Admin flows are lower frequency and higher stakes. An admin might configure roles once a quarter. If they do it wrong, a sales rep can see every customer's revenue data, or a junior support agent can issue refunds. The admin UI therefore tolerates more complexity — more confirmation steps, more explicit consequence previews — because the cost of a mistake is high and the task is infrequent. You do not owe the admin the same speed optimization you owe the daily user.

### Roles and permissions: the permission matrix problem

Most enterprise products model access as roles assigned to users, where each role is a bundle of permissions. A permission is typically a combination of a resource (customers, invoices, reports) and an action (view, create, edit, delete, export, approve). This is clean in a database. It becomes a usability disaster in a UI without careful design.

The naive rendering of this model is a table with roles across the top and permissions down the left side, and a checkbox at every intersection. If you have eight roles and sixty permissions, you have four hundred and eighty checkboxes. Nobody can read this. The eye has no place to land. The admin stares at it and either clicks randomly or gives up and calls support.

The way to make the permission matrix legible is to collapse, group, and narrate. Collapse first: most products have a natural hierarchy of permissions. "Delete" implies "edit" implies "view." If you grant delete, you should not need a separate checkbox for edit and view — they are implied. Collapsing implied permissions cuts the visible matrix dramatically.

Group second: permissions cluster by domain. Customer permissions belong together. Invoice permissions belong together. Report permissions belong together. Rendering the matrix in domain groups with a header row for each domain gives the admin a table of contents they can scan rather than a wall of identical rows.

Narrate third: show a plain-English summary of what a role can do. Below the matrix, or in a side panel, write it out: "Agents can view and create customer records. They cannot edit or delete them. They cannot access billing or reports." A sentence is worth twenty checkboxes. The admin reads the summary to understand the intent, then uses the matrix to make precise adjustments.

### Showing consequences before save

The permission matrix tells the admin what the role will be able to do in the abstract. What it does not tell them is: if I change this role, how many people are affected right now? Which specific things will they gain or lose?

A consequence preview solves this. Before the admin saves a role change, show them: "This change affects 14 users. These users will gain access to: Billing Reports. These users will lose access to: Customer Export." This is not a confirmation dialog that just says "Are you sure?" — those are useless because they ask a question without giving the information needed to answer it. A consequence preview gives the admin the actual impact, then asks them to confirm.

For destructive changes — removing a permission from a role that is actively in use — consider a two-step confirmation: type the word "CONFIRM" or acknowledge a specific statement rather than clicking a button. This is not friction for friction's sake. It is friction calibrated to the stakes. An admin who types "CONFIRM" has read what they are confirming.

### The spectrum of permission models

Not every product needs the same level of permission granularity. There is a spectrum from "two roles: admin and member" to "fully custom role builder with per-resource per-action permissions." The mistake is to overbuild. A product with five main features and a hundred customers does not need the fully custom model. The right level of granularity is determined by two questions: what are the genuine access distinctions that matter to your customers' workflows? And what happens if someone has too much access?

If the worst case of overpermissioning is that a user sees a dashboard they find confusing, you can afford coarse roles. If the worst case is that they can export personal data, issue refunds, or approve contracts, you need finer-grained controls. Design permission granularity to match the stakes of the actions it controls, not to maximize flexibility in the abstract.

### Settings inheritance: org, team, user

Beyond permissions, enterprise products typically have configuration settings that need to be controlled at different levels. Notification preferences. Timezone. Default filters. Feature flags. Two-factor authentication enforcement. These settings exist at three levels, and the relationship between them is inheritance with optional override.

At the org level, the administrator sets policy for the entire organization. Two-factor authentication is required. The session timeout is set to four hours. These are not suggestions — they are enforced. No individual user can override them.

At the team level, a team manager might be able to set defaults that apply to their team. The customer support team defaults to a particular queue view. The sales team defaults to a particular report. These inherit from the org level but can specialize within whatever the org level permits.

At the user level, individuals can personalize within whatever the team level permits. I prefer compact density. I want email notifications, not Slack. These persist and follow me across sessions.

The critical design principle here is visibility. The user should always be able to see where a setting came from and whether they can override it. A setting that is locked at the org level should be visually distinct from a setting they can change themselves. The label "Set by organization" next to a grayed-out toggle is infinitely better than a grayed-out toggle alone. "Set by organization — contact your admin to change" closes the loop entirely. The user is not confused about why the toggle is disabled. They know exactly what to do.

This inheritance model also governs what settings surface where in the UI. Settings that only org admins can touch live in an admin-only section. Settings that team leads can control live in a team settings section. Personal settings live in the user's profile. The navigation structure mirrors the authority structure. An admin opening the org settings panel sees everything. A regular user opening their profile settings sees only what they can change.

### Safe and auditable impersonation

Support impersonation — the ability for an admin or support agent to log into the product as a specific user in order to diagnose their problem — is one of the highest-stakes flows in any enterprise product. Done wrong, it is a privacy violation and a compliance risk. Done right, it dramatically reduces support resolution time and eliminates the "I can't reproduce this" problem.

Safe impersonation has four properties.

First, it is auditable. Every impersonation session must be logged with: who initiated the impersonation, whose account was accessed, when the session started, when it ended, and what actions were taken during the session. This log must be accessible to the customer — not just to your internal team. Enterprise customers often have security audits and need to know who touched their environment and when.

Second, it is bounded. The impersonator should not be able to do things the impersonated user cannot do. The session inherits the impersonated user's permissions, not the impersonator's. An admin impersonating a read-only user should not be able to delete records. This sounds obvious and is routinely implemented incorrectly.

Third, it is obvious. While an impersonation session is active, the UI should make this completely unmistakable. A persistent banner across every page: "You are viewing as Maya Chen — [Exit Session]." Not a subtle indicator. Not a small icon. A banner that cannot be missed, so the admin never accidentally acts as Maya when they meant to act as themselves.

Fourth, it is exitable. There must always be an obvious, one-click way to end the impersonation session and return to the admin's own account. It should not require navigating to a settings page or logging out and back in.

The consent model for impersonation is a product decision you will need to make explicitly: does the user see a notification that their account was accessed? Many enterprise products send an email notification after an impersonation session. Some require the user to grant explicit permission before the session starts. Others leave it purely in the audit log. Your answer depends on your customers' compliance requirements and trust model, but you must make the decision deliberately and document it.

### The power-user kit

The admin layer is about who can do what. The power-user layer is about doing it fast. These are separate concerns that often get conflated, but they serve different users and different moments. A junior admin setting up roles for the first time needs hand-holding. A senior support agent who processes two hundred tickets a day needs to fly.

The power-user kit is a bundle of affordances that, taken together, transform a capable product into one that experts genuinely prefer over any alternative — including the spreadsheets they build when the product fails them.

**Full keyboard operability.** Every action reachable by mouse should be reachable by keyboard. This means focus management: when a modal opens, focus moves to it. When it closes, focus returns to where it came from. It means tab order that matches the visual flow. It means no modal traps where focus escapes into the page behind. A daily user who processes records all day should be able to go an entire session without touching the mouse. Test this by unplugging the mouse and trying to do the main workflow. If you get stuck, you have a bug, not a preference.

**Command palette.** A searchable overlay, typically invoked with a keyboard shortcut, that lets the user jump to any screen or run any action by typing its name. The command palette is the great leveler of complex information architecture. A product with hundreds of screens and dozens of features becomes navigable the moment you add a palette, because the user does not need to remember where something lives — they need to remember what it is called.

The command palette should index navigation destinations ("go to Billing"), contextual actions ("archive this customer"), global operations ("create new invoice"), and frequently used settings. The search should be fuzzy — if I type "inv" I should get "invoices" and "create invoice" and "export invoice history." The palette is not a search engine for data records; it is a search engine for the product itself.

**Shortcuts for high-frequency verbs.** Not every action needs a shortcut, but the five or six things a daily user does hundreds of times a week absolutely do. Approve. Reject. Create. Archive. Next. Reply. These should be single-key or two-key shortcuts, discoverable through a shortcut reference (accessible via "?" or through a menu) and shown as inline affordances near the relevant controls once the user has been in the product long enough to signal expertise.

The discoverability challenge with shortcuts is real: if users do not know they exist, they never adopt them. Show shortcuts in tooltips after a brief delay. Include a keyboard shortcut in the confirmation of every bulk action: "You approved 14 records. Tip: press A to approve the selected record." Mention them in onboarding for power users, not buried in a help article.

**Density tiers.** The comfortable default that works well for a new user — generous padding, large font, clear whitespace between rows — becomes slow and expensive for an expert who has internalized the layout and wants to see more records at a time. Density tiers solve this by offering a compact mode that reduces row height, tightens spacing, and shrinks some typographic elements, making more data visible per viewport.

Two tiers — comfortable and compact — are almost always enough. Three tiers (comfortable, compact, ultra-compact) start to serve the designer's desire for options more than the user's actual needs. The density preference should persist per user at the account level, not reset on every session.

**Saved views.** A saved view is a stored configuration of filters, sort order, and column selection that the user can recall in one click. The user who processes their queue every morning starts by applying the same four filters and sorting by creation date. Without saved views, they repeat this ritual every single day. With saved views, they click "My Morning Queue" and they are there.

Saved views can be personal (visible only to the user who created them) or shared (visible to a team or the whole organization). Shared saved views are how teams establish standards: the "Escalated — Awaiting Manager" view that every support lead looks at in their standup. The ability to create, name, share, and pin saved views is a high-leverage feature because it amplifies every other table and filter investment you have made.

**Bulk everything.** This is covered in depth in Rung 4, but it belongs in the power-user kit conceptually: any high-volume operation that can be applied to one record should be applicable to many. Approve one ticket is a row action. Approve all tickets that match these filters is a bulk operation. The expert daily user lives in bulk operations. Design them with proper scope semantics, count confirmation, and partial-failure reporting as detailed in the earlier rung.

### Progressive disclosure as the unifying principle

Every element of the power-user kit described above has one thing in common: it is opt-in and non-obtrusive. The command palette does not show up unless you invoke it. Shortcuts do not clutter the UI unless you hover. Compact density is not the default. Saved views are a drawer, not a modal.

This is progressive disclosure at the product level. The simple path stays simple. The power is within reach for those who look. A nervous new admin opening the permissions UI for the first time sees a clear summary of what each role does, a few obvious buttons, and no overwhelming detail. An experienced admin who has clicked "Advanced" or switched to the matrix view sees the full grid. The product serves both in one design.

Progressive disclosure is not about hiding things. It is about sequencing revelation to match the user's developing expertise. The novice does not need the command palette on day one — they need to learn where things are. The expert on day three hundred does not need the guided tour — they need the palette so they can stop navigating. The product's job is to meet each user where they are.

The failure mode of progressive disclosure is hiding things that experts need all the time. If compact density is three clicks deep in settings, it will never be adopted. If the command palette requires navigating to Help > Keyboard Shortcuts > Open Palette, it is not progressive disclosure, it is burial. The rule is: complexity is deferred, not hidden. Expert affordances should be reachable in one or two steps from anywhere.

### The dependency on lower rungs

Everything in this lesson assumes the scaffolding from earlier rungs is in place. You cannot put a command palette on top of an unmapped workflow. If you have not done the task inventory from Rung 2, you do not know which actions belong in the palette or which shortcuts serve the highest-frequency verbs. The palette indexes what the product does; if you have not named and structured what the product does, you are indexing chaos.

Similarly, roles and permissions are defined against the state machine from Rung 8. A role's permissions are not just a list of screens — they are a list of transitions. An "Approver" role means the right to transition a record from "In Review" to "Approved." If your workflow state machine is not explicit, your permissions model will be arbitrary, and you will end up with roles that grant access to buttons the workflow never reaches and deny access to transitions that the daily workflow requires.

Settings inheritance depends on having a clear organizational model. If you have not sorted out whether your product serves one tenant at a time or multiple isolated organizations, you cannot design the inheritance model correctly.

This is not a criticism — it is a constraint that should sharpen your sequencing. Design the workflow first. Map the state machine. Build the table and the actions. Then add the admin and power-user layer on top of understood terrain.

---

## The workflow (copy this)

Follow these steps when designing the admin and power-user layer for a feature or product area.

**Step 1: Map the actions and who legitimately needs them.**
Start with the full list of actions users can take in the area you are designing. Include creation, editing, deletion, export, approval, and any state transitions from the workflow model. For each action, ask: which job functions genuinely need this capability? Use least privilege as your starting point — assume no access and add it back based on demonstrated need, not assumed convenience.

**Step 2: Cluster actions into meaningful roles.**
Group actions into role bundles that match your customers' organizational structures. A good role maps to a job function, not an access level. "Support Agent," "Support Lead," and "Support Admin" are good roles. "Level 1," "Level 2," "Level 3" are bad roles that will confuse everyone. Name roles after what the person does, not how much access they have.

**Step 3: Design the permission display at three levels.**
Design the role summary view (plain English: what this role can and cannot do), the role detail view (domain-grouped matrix showing granular permissions), and the "what happens if I change this" consequence preview. All three are necessary; the summary is what most admins read, the detail is what careful admins verify, and the preview is what prevents mistakes.

**Step 4: Design the settings inheritance model.**
List every configurable setting in the product area. For each setting, decide: which level owns it (org, team, user)? Can lower levels override it? Then design the display: how does a user see a setting that is locked by their organization? How does an org admin see which settings are being overridden by teams? Map the authority levels before building any settings UI.

**Step 5: Design the impersonation flow.**
Define the triggering surface (where does an admin initiate it?), the scope (whose accounts can be impersonated, and by whom?), the in-session indicator (the persistent banner), the exit path (always visible, one click), and the audit log entry (what is recorded and who can read it). Walk through a scenario where an admin accidentally forgets they are impersonating someone and tries to take an action. What prevents or at least flags this?

**Step 6: Inventory the high-frequency verbs.**
Go back to the task inventory from Rung 2 and identify the top ten actions by frequency for the expert daily user in this area. Of these ten, which ones are currently mouse-only? Which ones require three or more clicks? These are your shortcut and palette candidates. Assign candidate keyboard shortcuts to the top five. Check for conflicts with browser and OS defaults.

**Step 7: Design the command palette entries.**
List every navigation destination and action in the product area that belongs in the palette. Name them as a user would say them, not as a developer named the route. "Go to billing" not "billing/overview." "Create new customer" not "/customers/new." Test the names by asking someone to type what they would search for to find each thing.

**Step 8: Design the density toggle.**
Specify what changes between comfortable and compact: row height, cell padding, font size (if any), spacing between sections. Implement this as a global user preference stored at the account level. Verify that compact density does not break any overflow or truncation behavior in the table.

**Step 9: Audit progressive disclosure.**
For every power-user affordance you have designed, ask: how many steps does it take to reach from the main workflow? If the answer is more than two, redesign the path. Then ask: does reaching it require knowing it exists? If yes, add a discovery surface (tooltip, one-time nudge, help menu entry).

**Step 10: Walk through both user archetypes.**
Sit down with your design and walk through two personas: the nervous new admin setting up roles for the first time, and the ten-year veteran who processes records all day. Does the new admin get confused by anything? Does the veteran have to use the mouse for things they should not? Fix every place either persona gets stuck.

---

## Produce the artifact

The artifact for this lesson is a written specification of the admin-and-power-user layer for a specific product area. Use the template below. Fill it in completely; the blanks are not optional.

```
ADMIN AND POWER-USER LAYER SPEC
Product area: [Name the feature or workflow area]
Date:

─────────────────────────────────────────────
SECTION 1: ROLES AND PERMISSIONS
─────────────────────────────────────────────

Roles defined:
  Role name: [Job-function name]
  Plain-English summary: [2-3 sentences: what they can do, what they cannot]
  Permissions included:
    [Domain 1]:  view □  create □  edit □  delete □  export □  approve □
    [Domain 2]:  view □  create □  edit □  delete □  export □  approve □
    [Domain 3]:  view □  create □  edit □  delete □  export □  approve □
  (repeat for each role)

Consequence preview spec:
  When an admin changes a role:
  - Show count of currently affected users: Y / N
  - Show list of permissions gained: Y / N
  - Show list of permissions lost: Y / N
  - Destructive change confirmation type: [button / typed phrase / none]

─────────────────────────────────────────────
SECTION 2: SETTINGS INHERITANCE
─────────────────────────────────────────────

Setting: [Setting name]
  Owner level:           org / team / user
  Overridable by:        team / user / neither
  Locked-by indicator:   [What the UI shows when the setting is locked]
  Default value:         [The out-of-the-box value]

(repeat for each configurable setting in the area)

─────────────────────────────────────────────
SECTION 3: IMPERSONATION FLOW
─────────────────────────────────────────────

Who can initiate:        [Role(s)]
Whose accounts:          [Scope — all users / support-designated users / etc.]
Entry point in UI:       [Where in the admin interface]
In-session indicator:    [Exact text and position of the banner]
Exit path:               [What the user clicks and where it appears]
What is logged:
  - Initiator:           Y / N
  - Target account:      Y / N
  - Session start:       Y / N
  - Session end:         Y / N
  - Actions taken:       Y / N
Log accessible to:       [Internal only / customer admin / all users]
User notification:       [None / email after session / explicit prior consent]

─────────────────────────────────────────────
SECTION 4: POWER-USER KIT
─────────────────────────────────────────────

Keyboard shortcuts:
  Action: [Name]       Shortcut: [Keys]    Conflict check: [None / note]
  (list top 5–10 by frequency)

Command palette entries:
  [Plain-language name]  →  [What it does]
  (list all navigation destinations and actions for this area)

Density tiers:
  Comfortable: row height [px], padding [px], notes
  Compact:     row height [px], padding [px], notes
  Preference persistence: account-level / session-only

Saved views defined:
  View name: [Name]
  Filters:   [List]
  Sort:      [Column and direction]
  Columns:   [Visible columns]
  Shared:    personal / team / org

─────────────────────────────────────────────
SECTION 5: PROGRESSIVE DISCLOSURE AUDIT
─────────────────────────────────────────────

For each power-user affordance:
  Affordance: [Name]
  Steps to reach from main workflow: [Number]
  Requires knowing it exists: Y / N
  Discovery surface: [Tooltip / nudge / help menu / none]

New admin walkthrough: [Note any points of confusion]
Veteran walkthrough:   [Note any mouse-only or high-friction moments]
```

---

## Pitfalls

**Pitfall 1: The unreadable permission grid**
The tell: your roles-and-permissions screen has more than thirty visible checkboxes at once, no grouping, and no summary text. Admins skip it, guess, or ask support.
Fix: collapse implied permissions (delete implies edit implies view), group by domain with header rows, and add a plain-English role summary alongside the matrix. The summary is not decoration — it is the primary reading surface.

**Pitfall 2: Permissions that contradict the workflow's state machine**
The tell: a user's role grants them the "Approve" button, but the workflow state machine requires the record to pass through "In Review" first — which only another role can perform. The user can see the button but can never reach a state where it matters.
Fix: define permissions as transitions on the state machine, not as visibility of UI elements. A permission should name the state it allows the user to transition from and to. Audit every role against the state machine before release.

**Pitfall 3: No consequence preview before saving role changes**
The tell: the admin changes a role and clicks Save. A confirmation dialog says "Save changes?" with Yes and No buttons. The admin clicks Yes. Two days later someone reports that fourteen people lost access to something they needed.
Fix: before the admin can save any role change, show them exactly how many users are affected and what permissions they are gaining and losing. For removals of currently-used permissions, require an explicit acknowledgment that names what will be lost.

**Pitfall 4: Impersonation with no audit trail and no obvious exit**
The tell: support agents can impersonate users, but the log is internal-only and the banner is a small icon in the corner that disappears if you navigate. Agents forget they are impersonating someone and accidentally act as that user. Customers find out during a security audit.
Fix: the impersonation banner must be persistent across all navigation within the session. It must include the impersonated user's name and a clearly labeled exit button. The audit log must record what actions were taken during the session, and it must be accessible to the customer's own admin.

**Pitfall 5: Power features that are mouse-only**
The tell: you have a bulk-approve button, but there is no keyboard shortcut to trigger it. The command palette exists but only covers navigation, not actions. The result: daily users who process hundreds of records per day are stuck reaching for the mouse constantly, and over time they either build their own tooling or stop using the bulk features.
Fix: every action in the power-user kit must be keyboard-accessible. Design the shortcut before the button. If you cannot find a non-conflicting shortcut, that is a signal to audit your existing shortcut space, not a reason to skip the shortcut.

**Pitfall 6: Density is an afterthought that breaks the layout**
The tell: compact mode was added after the fact by reducing font size globally. Tables now clip content, column headers no longer align with cell content, and overflow tooltips do not appear on truncated text in compact mode.
Fix: design both density tiers from the beginning. Specify row height, padding, and truncation behavior for both states in the component specification. Test compact mode in the same session you test comfortable mode. The two states are not one design and one variant — they are two equal deliverables.

**Pitfall 7: Progressive disclosure that buries things experts need daily**
The tell: density mode is in Settings > Display > Accessibility > Density Preferences. The command palette is undocumented. Saved views require navigating to a filter panel, opening a dropdown, scrolling to "Save current view," and naming it in a modal — every single time.
Fix: power-user affordances must be reachable in one or two steps from the workflow they serve. Density toggle: in a persistent top bar or as a keyboard shortcut. Saved views: a pinned, visible control in the filter row. Command palette: a keyboard shortcut visible in the top nav. If it takes more than two steps, the feature will not be adopted, which means it does not exist in practice.

---

## Terms used

- **Expert daily user** — the resident operator who lives in the product all day, every day; the primary audience B2B UX optimizes for, valuing speed, density, and predictability over onboarding and delight.
- **Stakeholder roles (buyer / admin / daily user)** — the three distinct people in B2B: the buyer who signs the contract, the admin who configures the product, and the daily user who lives in it; their incentives diverge.
- **Roles and permissions** — the model defining what each role of user is allowed to do; rendered in admin UI that must stay legible.
- **Permission matrix** — a grid mapping roles to permissions; prone to collapsing into an unreadable checkbox wall without careful design.
- **Least privilege** — the principle of granting each role only the permissions it genuinely needs.
- **Settings inheritance** — the layering of org-, team-, and user-level settings where lower levels inherit or override higher ones.
- **Impersonation / support access** — an admin or support flow to act as another user; must be auditable, bounded, and obviously exited.
- **Audit trail** — an immutable record of who did what and when, required for accountability in enterprise workflows.
- **Power-user layer** — the set of efficiency affordances (keyboard, palette, shortcuts, density, saved views, bulk actions) that reward expert daily users.
- **Command palette** — a searchable overlay to jump to any screen or run any action by name, usually keyboard-invoked.
- **Keyboard operability** — full ability to use the product without a mouse, critical for high-frequency expert work.
- **Density tiers** — selectable display densities (e.g. comfortable vs compact) letting the same user trade whitespace for information.
- **Saved view** — a stored configuration of filters, sort, and columns a user can recall in one click.
- **Progressive disclosure** — revealing complexity only as needed so a single product serves both novices and experts without overwhelming either.
- **State machine** — an explicit model of the states a record can occupy, who may transition it, and what each transition requires; the backbone of workflow UX.
- **Multi-tenancy** — serving multiple isolated customer organizations from one product, a baseline enterprise constraint.
- **Information density** — how much usable information and control is packed per screen area; in B2B, higher density generally serves the expert better than generous whitespace.
- **Workflow** — a goal an operator carries across multiple screens, sessions, and sometimes multiple people; the true unit of B2B design.
- **Task inventory** — a catalog of an operator's tasks, each tagged with frequency, stakes, and the screens it touches; the starting artifact before screen design.
- **Bulk operation** — an action applied to many selected records at once; requires an affected-count, destructive-scope confirmation, and partial-failure reporting.
- **Interaction vocabulary** — the shared set of controls and behaviors that mean the same thing everywhere in a product, enabling muscle-memory transfer.

---

## Going deeper

**Read:**
- Study any mature enterprise product's role management UI (project management tools, CRM platforms, support systems) and apply the three-level analysis: does it have a summary view, a matrix view, and a consequence preview? Note which of the three is missing and what problems that creates.
- Read about OAuth scopes and the principle of least privilege from a security engineering perspective — even though you are designing UI, understanding why the principle exists technically will sharpen how you communicate it in the admin interface.

**Practice:**
- Take a real product you use at work (or one you are designing) and produce the full artifact from this lesson: the roles spec, the settings inheritance map, the impersonation flow spec, and the power-user kit with progressive disclosure audit. Where does the existing product fall short?
- Set a timer for one hour and try to use a complex enterprise product — any one you have access to — without touching the mouse. Document every point where you get stuck. This is your keyboard operability audit and it is more honest than any heuristic evaluation.
- Sketch two versions of the same permissions screen: the default view for a new admin and the advanced view for an experienced one. Make sure the same underlying data is present in both and that the path between them is one step.

**Bridge to Rung 10:**
Rung 9 has built the specialized surfaces: the admin layer, the power-user kit, the inheritance model. Each of these was designed in relative isolation — roles for this feature area, palette entries for this workflow, density for this table. Rung 10 is about composing everything into one coherent system. The command palette only works if every action has a consistent name from the interaction vocabulary. Density only works if every component respects the same density tokens. Settings inheritance only works if the authority model is consistent across every feature area. Progressive disclosure only works if the product has a shared navigation model that makes "two steps from anywhere" a coherent promise. The question Rung 10 asks is: do all of these fit together, or have you built nine excellent parts that do not form a whole?
