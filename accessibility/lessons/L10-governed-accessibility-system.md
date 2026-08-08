# L10 — Accessibility as a Governed System

> **The nine rungs don't scale alone**: building a governed system makes accessible the default path, not the heroic act.

**Tier:** Master  ·  **Lesson handle:** A one-page accessibility governance sketch for a real product/team, plus a prioritized remediation list for one audited flow.

---

## Intuition

Imagine a city that wants every new building to be structurally sound. One approach: distribute the building code to every contractor, trust them to read it, and hope they remember page 47 on seismic anchoring before they pour concrete. That is exactly how most teams handle accessibility — nine rungs of discipline distributed to engineers who each have to remember all of them, under deadline pressure, on every pull request.

The other approach is what actually works: put the seismic anchors in the pre-fabricated structural components that every contractor orders from the same supplier. Make the wrong thing hard to build and the right thing the default. Add a municipal inspector who can't be skipped, and a maintenance schedule so the building doesn't drift over the decades.

That is what accessibility governance does. The design system is the component supplier — every `<Dialog>`, `<Tabs>`, `<Combobox>` ships with focus management, ARIA, and keyboard support already baked in. The CI gate is the inspector you can't skip. The definition of done, the a11y acceptance criteria, the quarterly audit — those are the maintenance schedule. The VPAT is the building certificate you hand to the buyer.

The goal state this lesson is working toward: at your organization, shipping inaccessible UI is harder than shipping accessible UI. Not because engineers are more careful. Because the system makes the pit deeper on the accessible side.

---

## What's actually happening

### Why individual discipline doesn't scale

Each rung of this ladder represents real, non-trivial expertise. Rung 3 asks an engineer to reason carefully about focus order and tabindex. Rung 5 asks them to apply the five rules of ARIA correctly and know when a native element covers the case. Rung 7 asks them to implement the exact roving-tabindex or aria-activedescendant pattern that a particular composite widget requires — while also getting the focus trap right on a modal dialog, and the return-focus right on close, and the inert attribute right on the content behind it.

That is a lot to hold in working memory. Even engineers who have absorbed this ladder will miss things under deadline pressure, during onboarding, or when working in an unfamiliar corner of the codebase. And when they miss things, there is no catch: a test suite focused on behavior doesn't verify ARIA, a designer focused on the visual mockup doesn't check keyboard flow, and a code reviewer who isn't specifically thinking about a11y will approve the PR.

The result is the pattern every accessibility engineer recognizes: a product that works reasonably well for the first year, then slowly accumulates technical a11y debt — a modal here that doesn't trap focus, a combobox there that forgot aria-expanded, a form that silently eats keyboard navigation — until a legal notice, an enterprise procurement block, or a user complaint forces a costly remediation sprint.

Governance closes that loop. It doesn't replace individual competence; it makes competence easier to express and harder to accidentally skip.

### The pit of success: an accessible-by-default design system

The highest-leverage intervention is an accessible component library. When a developer reaches for a tab panel, they should pick up a component that already:

- implements the `role="tablist"` / `role="tab"` / `role="tabpanel"` structure from the WAI-ARIA Authoring Practices (Rung 7)
- manages a roving tabindex so arrow keys move between tabs and Tab exits the widget
- exposes `aria-selected` on the active tab and `aria-controls` pointing at the panel
- wires `aria-labelledby` so each panel knows which tab labels it
- is keyboard-operable from the first render without any consumer configuration

This is the pit of success: the easy path (use the component) is also the accessible path. The developer has to go out of their way to produce something inaccessible — they'd have to rebuild the widget from scratch with bare divs.

Building this library requires investment upfront and discipline thereafter. The investment is the initial a11y-correct implementation of each pattern, reviewed against real screen readers (Rung 8) and the APG examples. The discipline is governance: a process that ensures the library stays correct as it evolves, new patterns land with accessibility already solved, and the documented usage (the API surface, the examples in Storybook or similar) shows consumers how to supply accessible names and how to handle the pieces the component can't do automatically — like providing a meaningful label.

A design system without governance is a design system that drifts. Governance means: a11y review is a gate on any component PR, not a note in the backlog. The component's accessibility properties — what roles it exposes, what keyboard interactions it supports, what the consumer is responsible for providing — are documented in the same place as its props. Breaking accessibility is treated as a breaking change.

### Automation as a gate — honest about its ceiling

Automated tooling is the inspection step that runs on every commit without human attention. The tools worth wiring into CI fall into three layers:

**Lint layer.** Tools like eslint-plugin-jsx-a11y run at author time and in CI and catch static structural errors: an `<img>` with no alt attribute, a form control with no associated label, a click handler on a div with no keyboard equivalent, interactive content inside a `<p>`. These run fastest and catch the most obviously broken markup before it leaves the editor.

**Component test layer.** Pairing axe-core with your component testing framework (Jest/RTL, Vitest, etc.) lets you run a programmatic accessibility check against the rendered DOM of each component or page. This catches issues that need a DOM to evaluate — contrast problems that depend on computed styles, aria-* relationships that reference IDs that don't exist, landmark structure.

**End-to-end layer.** Running axe via a Playwright or Cypress integration checks the fully integrated page — all CSS loaded, all JavaScript run, the real DOM after interactions. This is where you catch issues that only appear in context: a live region that never receives content, a modal that opens but doesn't trap focus according to the static attributes that axe can see.

All three layers belong in CI as blocking checks. A PR that introduces a new axe violation should not merge. This is the regression-prevention function: it doesn't move the bar up, but it stops the bar from moving down.

```mermaid
flowchart TD
    PR["Pull request opened"] --> Lint{"Lint layer<br/>eslint-plugin-jsx-a11y"}
    Lint -->|"passes"| CT{"Component test layer<br/>axe-core against rendered DOM"}
    Lint -->|"violation"| Block["Block merge"]
    CT -->|"passes"| E2E{"E2E layer<br/>axe via Playwright/Cypress"}
    CT -->|"violation"| Block
    E2E -->|"passes"| Merge["Merge allowed"]
    E2E -->|"violation"| Block
```
*Three layers, each catching what the one before it can't see, but any single violation blocks the same merge.*

Now the honest part, reiterated from Rung 8: automated tools catch somewhere in the range of a third to half of WCAG failures — and the estimate varies depending on how you count issues and what tool suite you run. The failures they catch are genuine and worth catching. But the failures they miss include most of the ones that matter most to screen reader users: the order in which content is read aloud, the degree to which a page makes cognitive sense when navigated non-visually, whether focus movement during an interaction is intuitive, whether dynamic content is announced at the right moment in the right way, whether a keyboard-only user can accomplish a task without getting trapped or lost. Axe can confirm that a live region exists; it cannot tell you whether it fires at the right moment. Axe can verify that a button has an accessible name; it cannot tell you whether that name is meaningful in context.

Automation is the floor. Human testing is the ceiling.

### Human practices that catch the rest

The gap between "passes axe" and "actually works by ear" (the framing from Rung 8) requires human attention embedded in the regular delivery process, not a bolt-on audit.

**Manual AT testing in the definition of done.** Every feature that involves interactive UI should include a manual screen reader test before the story closes. What that looks like in practice: an engineer or QA practitioner drives the flow with VoiceOver on macOS, NVDA on Windows, and ideally TalkBack on Android — following the keyboard paths, listening to what is announced, confirming that the task can be completed from start to finish using only the keyboard and screen reader. This doesn't require a dedicated accessibility specialist for every story, but it does require that someone on the team has the skills, and that the skill is treated as table stakes for shipping interactive UI.

**Accessibility acceptance criteria.** Stories that touch UI should include explicit a11y criteria alongside functional ones. Not a vague "it should be accessible" note — specific, testable statements: "The modal traps focus when open and returns focus to the trigger when closed." "The error message is associated with the field via aria-describedby and is announced when the field loses focus with an invalid value." "All form fields have visible labels and the labels are programmatically associated." These criteria make the a11y requirements legible to the engineer building the feature and to the reviewer checking it.

**Design review that includes a11y.** Accessibility issues that are caught in code review cost more to fix than issues caught in the design phase, because the wrong pattern may already be baked into the component structure. Design reviews should explicitly cover: contrast of every color pairing (not just body text — also placeholder text, disabled state text, icon-only controls), keyboard and focus flow (what does a keyboard user do when they reach this component?), focus indicator visibility in the design, the path for error states (is the error text near the field? is it visually associated?), and whether the interaction design has a keyboard-equivalent for every gesture or click. Catching "this combobox design doesn't accommodate the keyboard pattern" at the Figma stage is far cheaper than after implementation.

**A11y champions.** A11y knowledge shouldn't live entirely in one specialist who is a bottleneck. Embedding champions — engineers or designers on each team who own accessibility competence for that team, take the audit findings, run the AT tests, catch issues in review — distributes the knowledge and creates accountability that doesn't depend on a single person. Champions don't need to be experts at Rung 10; Rung 6 or 7 competence with a willingness to go deeper is enough.

**Periodic audits.** Even with all the above, issues accumulate. A formal accessibility audit on a cadence — annually, or ahead of major releases, or when entering new markets with legal requirements — provides a systematic view of conformance that the day-to-day practices can miss. An audit also produces documentation that matters for sales and legal (discussed below).

### An escalation path for user-reported barriers

The practices above catch the issues you discover internally. But disabled users will encounter barriers you missed, and the response to those reports says as much about your a11y maturity as your CI configuration.

A governed escalation path means: there is a known channel for submitting an a11y barrier (a dedicated feedback form, an accessibility statement with a contact email or phone number). Reports enter a triage queue with assigned ownership, not an inbox that nobody checks. Severity is assessed — a barrier that prevents task completion is different from a rough edge in the experience — and that severity drives timelines. The reporter receives a response acknowledging the issue and communicating a timeline. The fix is tracked to closure.

```mermaid
flowchart TD
    Report["User reports a barrier<br/>(feedback form, contact email)"] --> Triage["Enters triage queue<br/>with assigned ownership"]
    Triage --> Severity{"Severity assessed"}
    Severity -->|"prevents task completion"| Blocker["Blocker SLA"]
    Severity -->|"rough edge, task still possible"| Minor["Minor SLA"]
    Blocker --> Ack["Reporter acknowledged with a timeline"]
    Minor --> Ack
    Ack --> Fix["Fix tracked to closure"]
```
*Severity sets the timeline, but every report gets a known channel, an owner, and an acknowledgment.*

Without this path, user-reported barriers fall into a void. That void is legally and reputationally costly: a user who cannot complete a task and receives no response has limited recourse except escalation. Organizations that handle a11y feedback responsibly and demonstrate ongoing improvement are in a materially different legal posture than those that receive complaints and ignore them.

### Auditing an existing product

Most teams reading this lesson are not starting from a blank canvas; they have an existing product with a11y debt they need to understand before they can fix it. A structured audit answers the question: what is the actual state of conformance, and what do we fix first?

**Scope the audit.** You cannot audit everything in one pass. Start by identifying the key user flows: the paths a user must be able to complete to derive value from the product. For a SaaS application, this is typically: sign up / log in, the primary creation or search flow, the critical settings paths, and the support or help pathway. These flows represent the minimum viable accessible experience — if a screen reader user can't complete them, the product isn't usable regardless of how accessible the marketing page is.

**Combine methods.** The audit uses three methods in combination: automated scan (axe on each page in the flow, capturing all violations with their WCAG criterion), keyboard-only navigation (tab through every interaction without a mouse, looking for dead ends, missing focus indicators, logical order failures, and anything that requires a mouse), and screen reader walkthrough (drive the flow with VoiceOver and NVDA, listening for missing names, incorrect announcements, confusing reading order, and dynamic content that is not surfaced). Each method catches failures the others miss.

**Map to WCAG.** Every finding gets a WCAG criterion. This is not pedantry — it is how you communicate severity to stakeholders who care about conformance, how you triage against what is actually required at AA, and how you populate the eventual conformance report. "Button has no accessible name" maps to 4.1.2 Name, Role, Value (Level A). "Error not programmatically associated with field" maps to 3.3.1 Error Identification (Level A) and 1.3.1 Info and Relationships (Level A).

**Rate severity by user impact.** WCAG criterion alone doesn't tell you priority. Severity should reflect: can the user complete the task at all (blocker), can they complete it with significant difficulty (major), or is the experience degraded but completable (minor)? A missing label on a field in a checkout flow is a blocker for a screen reader user; a suboptimal announcement order on a marketing carousel is minor. Multiplying severity by frequency (how often users hit this flow) gives you a rough priority ranking.

### Remediation planning and prioritization

The audit produces a list of findings. The remediation plan converts that list into a sequenced workload.

The first cut is severity: blockers — issues where a user cannot complete a task — before major before minor. Within severity, sequence by effort-to-impact ratio: quick wins (a missing alt attribute, an unlabeled button, a skipped heading level) land fast and improve real user experience immediately. Structural fixes (a data table rebuilt as semantic `<table>`, a custom dropdown rebuilt on the Combobox APG pattern, a focus trap added to a modal) take longer and may require design coordination.

The second cut is coverage: fixing all instances of the same pattern at once (by fixing the component in the design system) is almost always better than fixing individual instances page by page. If seventeen pages share the same broken `<Dialog>` component and you fix the component, you fix all seventeen. This is the design system leverage again — and it argues for investing in the component library fix before the individual instance fixes.

```mermaid
flowchart TD
    Findings["Audit findings"] --> Severity{"Severity"}
    Severity -->|"Blocker"| First["Sequence first"]
    Severity -->|"Major"| Second["Sequence next"]
    Severity -->|"Minor"| Third["Sequence last"]
    First --> Coverage{"Shared design-system<br/>component, or one-off?"}
    Coverage -->|"shared, e.g. 17 pages<br/>use the same Dialog"| Component["Fix the component once"]
    Coverage -->|"one-off instance"| Instance["Fix the individual instance"]
```
*Severity decides the order; the coverage question decides whether one fix closes many findings.*

Assign ownership per finding: an engineer, a designer (for contrast or layout issues), or a content author (for alt text or link text issues). Set realistic timelines that acknowledge blockers can't wait for the next major release. Track against closure and verify the fix — a finding marked closed that wasn't actually verified against a screen reader is worse than useless because it creates false confidence.

### Documenting conformance: the VPAT and ACR

The Voluntary Product Accessibility Template (VPAT) is a structured document, published by the Information Technology Industry Council (ITI), that organizations use to disclose how their product conforms to accessibility standards. A completed VPAT becomes an Accessibility Conformance Report (ACR).

The ACR is a sales and procurement document. Enterprise buyers — particularly government agencies, large healthcare organizations, financial institutions, and education institutions — typically require an ACR as part of the procurement process. The buyer has their own accessibility policy or legal obligation; the ACR tells them whether your product meets it. Without an ACR, or with one that shows poor conformance, you may be disqualified from consideration before a conversation begins.

A credible ACR reflects an actual audit: the conformance levels (Supports, Partially Supports, Does Not Support, Not Applicable) for each success criterion come from real testing, not aspirational claims. An ACR that claims "Supports" across the board for a product that hasn't been tested is conformance theater — it doesn't survive due diligence, and if it is used as the basis for a sale and the product is later found non-conformant, there are legal exposure implications.

The ACR also serves an internal function: it is the most complete single-document view of your conformance posture. Maintaining a current ACR requires staying on top of the audit cycle, which is itself a governance mechanism.

### The business and legal case

Accessibility is a legal requirement in many jurisdictions for many categories of organization. Legislation in the United States, the European Union, Canada, the United Kingdom, Australia, and elsewhere imposes obligations on websites and applications to meet accessibility standards, with requirements that vary by sector — public-sector organizations and federally funded programs typically face the most stringent obligations, followed by large consumer-facing companies, with smaller organizations facing less immediate exposure. Enforcement is real: legal actions, demand letters, and regulatory enforcement actions against organizations with inaccessible digital properties have increased substantially across multiple jurisdictions over the past decade and that trend is not reversing.

The legal case alone is usually enough to get budget, but it is brittle — someone will always say "we haven't been sued yet." The business case is more durable because it connects to things the business already tracks:

Procurement gates are immediate and visible. An enterprise or government buyer who requires an ACR and your product doesn't have one, or has a poor one, is a deal you lose. The lost revenue is often calculable.

Market size is real. Disability — including permanent, temporary, and situational disability — affects a substantial portion of the population in every market. Situational disability (a broken arm, bright sunlight, a noisy environment that requires muted video) affects nearly everyone at some point. An interface that requires fine motor precision, flawless vision, and audio is excluding users who would otherwise buy. The accessible product reaches them.

Quality signal. Accessible products are almost always better products: cleaner DOM structure, consistent keyboard navigation, meaningful text labels, logical reading order. These properties correlate with SEO (search engines traverse the accessibility tree too, for all practical purposes), with robustness across devices, and with localization quality. Accessibility debt and general frontend debt co-occur because both stem from the same root cause: cutting corners on semantics and structure.

Reduced legal risk is not zero-cost insurance — it is a hard-dollar avoided expense. Legal fees, remediation under court order, reputational cost, and the engineering cost of emergency remediation after a demand letter are all materially higher than the cost of building correctly from the start.

When arguing for investment in accessibility governance, lead with the procurement gate and the legal risk because those have dollar figures your stakeholders can relate to. Follow with quality and market size. "It's the right thing to do" is true and worth saying — but do not let it be the only argument you have, because a cost-focused stakeholder will file it as optional.

---

## The workflow (copy this)

This is the sequence for standing up accessibility governance on an existing team. Run it once to establish the system; maintain it as standing practice thereafter.

**Step 1 — Audit the current design system.**
For each interactive component in your library, assess: does it implement the correct APG pattern? Is it keyboard-operable? Does it expose the correct roles, states, and properties? Is it tested against at least one real screen reader? Document findings per component with severity. This is your design system remediation backlog.

**Step 2 — Fix and harden the design system.**
Starting with the highest-severity, highest-usage components, implement correct accessible patterns. Add axe-core assertions to every component test. Document the component's accessibility contract: what roles and keyboard interactions it provides, what the consumer must supply (typically: a meaningful accessible name). Establish the governance rule: a11y review is a gate on component PRs.

**Step 3 — Wire the CI gate.**
Add eslint-plugin-jsx-a11y to your lint configuration and surface violations as CI failures. Add axe-core to your component test suite and to your e2e suite (Playwright or Cypress). Make these checks blocking. Define a baseline — if you have pre-existing violations you can't fix immediately, suppress them with documented justification and a remediation ticket, so that new violations are still caught.

**Step 4 — Embed human practices in the delivery process.**
Update your definition of done to include: manual keyboard navigation verified, screen reader test on the primary path, a11y acceptance criteria written and confirmed. Add an a11y section to your PR template. Schedule design reviews to include a11y review. Identify or develop a11y champions per team.

**Step 5 — Audit one key user flow end to end.**
Using the method from the auditing section: automated scan, keyboard-only drive, screen reader walkthrough. Map every finding to a WCAG criterion. Rate severity. Produce a prioritized remediation list. This becomes both your backlog and your conformance reference point.

**Step 6 — Prioritize and sequence remediation.**
Blockers first. Quick wins early. Component fixes over instance fixes. Assign ownership and timelines. Track to closure, verifying each fix against AT.

**Step 7 — Open the user-reported barrier channel.**
Publish an accessibility statement on your product (this is a legal requirement in some jurisdictions and is simply good practice everywhere). Include a contact method. Stand up triage ownership. Define SLAs by severity.

**Step 8 — Produce or update the ACR.**
If you have enterprise buyers, prepare or update a VPAT. Base it on your audit findings. Be honest about partial support and non-support — an accurate ACR that shows areas of non-conformance with a remediation timeline is more credible than a fraudulent "Supports" across the board.

**Step 9 — Set the audit cadence.**
Schedule the next audit before this one is fully resolved. Quarterly pulse checks on key flows; full audit annually or ahead of major releases.

---

## Produce the artifact

The deliverable for this lesson has two parts. Adapt the templates below to your actual product and team.

```markdown
# Accessibility Governance Sketch — [Product Name]

## Design System Coverage
- Components with full APG-pattern implementation and AT-tested: [list]
- Components with partial implementation (known gaps): [list + gap description]
- Components not yet audited: [list]
- Governance rule: A11y review required for any component PR; breaking accessibility
  is a breaking change.

## CI Gate
- Lint: eslint-plugin-jsx-a11y blocking on violations in [lint config path]
- Component tests: axe-core assertions in [test framework]; violations block CI
- E2E: axe integration in [Playwright / Cypress]; violations block merge
- Known suppressed violations: [list with ticket refs and rationale]
- What the gate catches: structural/ARIA violations, missing labels, contrast
- What the gate cannot catch: AT announcement quality, focus-movement UX,
  cognitive clarity, timing of live region announcements

## Human Definition of Done (UI features)
- [ ] Keyboard navigation verified: all controls reachable, no dead ends, visible
      focus indicator throughout
- [ ] Screen reader test: primary task path completed in VoiceOver (macOS) and
      NVDA (Windows); announcements correct and meaningful
- [ ] A11y acceptance criteria written in story and confirmed
- [ ] Design reviewed for contrast, focus indicators, error states, keyboard flow
- [ ] Dynamic content changes surfaced via live regions (where applicable)

## User-Reported Barrier Channel
- Contact: [URL to accessibility statement / feedback form / email]
- Triage owner: [role or team]
- SLA: Blocker (can't complete task) → response within [X] business days;
       Major → [Y]; Minor → [Z]
- Tracking: [ticket system + label/tag]

## Audit Cadence
- Full audit: [annually / before major releases]
- Pulse checks on key flows: [quarterly]
- Next scheduled audit: [date]

---

# Prioritized Remediation List — [Flow Name, e.g. "Checkout Flow"]
Audit date: [date] · Auditor: [name/team] · Methods: axe scan + keyboard + NVDA + VoiceOver

| # | Issue | Who Is Affected | WCAG Criterion | Severity | Fix | Owner | Target |
|---|-------|----------------|----------------|----------|-----|-------|--------|
| 1 | "Place Order" button has no accessible name (icon only, no label) | Screen reader users — cannot identify or activate button | 4.1.2 Name, Role, Value (A) | Blocker | Add aria-label="Place order" or visible text label | [Eng] | [Sprint] |
| 2 | Quantity stepper — +/- buttons not keyboard accessible; click only | Keyboard-only users, switch users | 2.1.1 Keyboard (A) | Blocker | Rebuild as keyboard-operable buttons with keydown handlers | [Eng] | [Sprint] |
| 3 | Error on invalid card number: red outline only, no text message | Color-blind users, screen reader users | 1.4.1 Use of Color (A), 3.3.1 Error Identification (A) | Blocker | Add inline error text; associate via aria-describedby | [Eng + Design] | [Sprint] |
| 4 | Shipping address form: "Address Line 2" field label disappears on focus (placeholder used as label) | Screen reader users, cognitive disability | 1.3.1 Info and Relationships (A), 3.3.2 Labels or Instructions (A) | Major | Replace placeholder-as-label with persistent visible label | [Design + Eng] | [Sprint+1] |
| 5 | Order confirmation page: focus not moved to confirmation message after submit | Screen reader users receive no feedback on submission | 3.3.4 (AAA, but major UX gap) / custom | Major | Move focus to confirmation heading on success | [Eng] | [Sprint+1] |
| 6 | Promo code input: autocomplete="off" prevents password manager and OS autocomplete | Motor disability, cognitive disability | 1.3.5 Identify Input Purpose (AA) | Minor | Remove autocomplete="off"; add appropriate autocomplete token | [Eng] | Backlog |

Notes:
- Items 1–3 are blockers; a screen reader user cannot complete checkout as-is.
- Items 1–3 should land together as a single focused sprint to unblock the flow.
- Item 4 fix should go through the design system Input component — affects 14 other
  forms in the product.
```

---

## Pitfalls

**Pitfall 1: Relying on automation alone**
The tell: the team points to a green axe run as evidence that the product is accessible. Nobody has used a screen reader on the product in months.
Fix: Make it explicit in writing — in the DoD, in the team handbook, in the sprint review — that automation is the floor, not the ceiling, and name what it cannot catch. Run a screen reader test in front of the team once so the gap becomes visceral.

**Pitfall 2: A design system documented but not enforced**
The tell: the component library has beautiful Storybook docs with accessibility notes, but teams routinely build custom components that duplicate (incorrectly) the patterns from the library, because nobody blocked them.
Fix: Governance is not documentation; it is process. Component PRs need a required a11y review. Lint rules should flag reimplementation of native or design-system patterns. "Use the library" needs to be a path of least resistance, not a polite suggestion.

**Pitfall 3: Accessibility as a one-time sprint, not a standing practice**
The tell: the team had an "a11y sprint" eighteen months ago, closed the critical issues, checked a box, and has not revisited since. The product has shipped dozens of features since then, none with AT testing.
Fix: The audit cadence exists precisely for this. A11y debt accumulates silently — no visual regression, no broken test, no user complaint (because the user already gave up). Without a standing practice, the sprint is followed by regression, followed by another sprint, at compounding cost. Make the cadence non-optional; put it on the release calendar.

**Pitfall 4: No clear owner**
The tell: accessibility is "everyone's responsibility," which in practice means nobody's. A11y findings sit in a backlog column nobody looks at. Champions were nominated but never given time or authority.
Fix: Name a primary owner — a person, not a team — who is accountable for the governance system. Champions need real time carved out, not aspirational 10% allocations that evaporate under sprint pressure. The owner also needs the authority to block releases for blocker-severity issues.

**Pitfall 5: An audit with no prioritization**
The tell: the audit produced a spreadsheet of 140 issues in alphabetical order by WCAG criterion. The backlog was imported as 140 tickets of equal priority. No work started because nobody knew where to begin.
Fix: Before the audit leaves the auditor's hands, apply severity and sequence. The output should be a short, prioritized list — the five to ten issues that block task completion — with a clear first sprint defined. The 140-issue list is archival; the first sprint is the action.

**Pitfall 6: Conformance theater**
The tell: the VPAT says "Supports" for every criterion. The product has never had a professional audit or a manual screen reader test. The ACR was produced by running Lighthouse and marking everything green.
Fix: An ACR that doesn't reflect reality is worse than no ACR. Sophisticated enterprise buyers have procurement officers who will ask follow-up questions or conduct their own testing. When the ACR doesn't match the product, trust collapses and deals die late — the most expensive possible time. Accurate partial-support disclosures with remediation timelines are more credible and more defensible than fraudulent full-support claims.

---

## Terms used

- **Accessibility audit** — A structured evaluation of a product's conformance with accessibility standards, combining automated scanning, keyboard testing, and screen reader walkthroughs, producing findings mapped to WCAG criteria.

- **Accessibility acceptance criteria** — Specific, testable statements on a user story defining the accessible behaviors required before the story is considered done.

- **axe-core** — An open-source accessibility testing engine that programmatically checks a rendered DOM against a rule set derived from WCAG. Used in unit tests, component tests, and e2e test suites.

- **CI accessibility gate** — A configuration that runs automated accessibility checks (lint, axe, etc.) on every pull request and blocks merge when violations are introduced.

- **Definition of done** — The shared team agreement specifying what conditions must be met before a piece of work is considered shippable. Embedding a11y criteria here makes accessibility non-optional.

- **Design system / component library** — A collection of reusable UI components with documented behaviors, props, and usage guidelines, shared across a product or organization. An accessible design system encodes correct a11y patterns into the components themselves.

- **eslint-plugin-jsx-a11y** — A static analysis plugin for ESLint that catches common accessibility violations in JSX at author time and in CI, such as missing alt attributes and unlabeled interactive elements.

- **Pit of success** — A design principle (originating in API design) where the most natural, easy path leads to the correct outcome. In a11y governance, the pit is the design system: using the provided components is the path of least resistance, and those components are already accessible.

- **Remediation plan** — A prioritized workload of accessibility fixes, sequenced by severity and effort, with assigned owners and target timelines, produced following an audit.

- **Severity / prioritization** — In accessibility remediation, the classification of a finding by user impact: blocker (task completion impossible), major (task completable with significant difficulty), or minor (experience degraded but task completable). Severity drives sequencing.

- **VPAT / Accessibility Conformance Report (ACR)** — The Voluntary Product Accessibility Template is a standardized document structure used to disclose how a product conforms to accessibility standards (typically WCAG 2.x AA). A completed VPAT becomes an Accessibility Conformance Report, used in enterprise and government procurement.

- **WAI-ARIA Authoring Practices (APG)** — The W3C's reference guide for implementing accessible keyboard interaction patterns and ARIA usage for common widget types: dialogs, tabs, menus, comboboxes, and others.

- **Composite widget** — A UI component composed of multiple interactive elements managed as a single navigation unit, such as a tablist, menu, or combobox. Composite widgets require custom keyboard interaction patterns managed via roving tabindex or aria-activedescendant.

- **Focus trap** — The behavior of a modal dialog that constrains keyboard focus to the dialog content while it is open, preventing users from inadvertently interacting with obscured background content.

- **inert** — An HTML attribute that makes an element and all its descendants non-interactive and hidden from assistive technology, used to suppress background content when a modal dialog is open.

- **aria-activedescendant** — An ARIA property used on a container element to indicate which of its owned descendants is currently "active" (e.g., the focused item in a listbox), allowing focus to stay on the container while the active item is communicated to assistive technology.

- **Live region** — A region of the page marked with aria-live (polite or assertive) that causes screen readers to announce changes to its content without requiring the user to navigate to it, used for status messages, errors, and dynamic updates.

- **prefers-reduced-motion** — A CSS media query and browser API reflecting the user's operating system preference to minimize non-essential animation, used to disable or reduce motion-heavy UI effects.

- **Interoperability matrix** — The space of screen reader + browser + OS combinations that produce different behavior for the same ARIA markup, requiring multi-AT testing rather than single-AT assumptions.

- **Landmark** — An ARIA role or HTML5 sectioning element (such as `<main>`, `<nav>`, `<header>`, `<aside>`) that marks a named region of the page, allowing screen reader users to navigate directly to regions via the rotor or elements list.

- **aria-describedby** — An ARIA attribute that associates an element with one or more other elements that provide additional descriptive text, commonly used to associate error messages or hint text with form fields.

- **Role** — The ARIA or implicit HTML semantic that communicates what kind of element an object is (button, checkbox, dialog, listbox) to assistive technology.

- **State / value** — In ARIA, a property that communicates the current condition of a widget — whether a button is pressed, a checkbox is checked, a combobox is expanded, an item is selected — so that assistive technology can announce and track it.

- **Roving tabindex** — A pattern for managing keyboard navigation within a composite widget, where only the currently active item has `tabindex="0"` and all others have `tabindex="-1"`, so Tab exits the widget and arrow keys move focus within it.

---

## Going deeper

You have now traversed the full ladder. Rung 10 is less a destination than a posture — you are building and maintaining a system rather than solving discrete problems. A few directions for continuing practice:

**Read:** The W3C's WCAG 2.2 and the emerging WCAG 3.0 working draft — understanding the direction the standard is moving helps you make governance decisions that age well. The APCA contrast algorithm (proposed for WCAG 3.0) is worth understanding now even before it becomes normative.

**Practice:** Run the full audit workflow described in this lesson against a real product — not a demo, not a training exercise. The gap between understanding the workflow intellectually and running it against real production code, with real findings and real stakeholders, is where the mastery is built.

**Practice:** Stand up the CI gate on a project from scratch. Make a mistake — suppress a violation incorrectly, misconfigure the axe integration — and debug it. The operational knowledge of keeping automated checks healthy is distinct from knowing they should exist.

**Bridge:** At this rung, the next growth edge is organizational and strategic rather than technical. Read about disability justice beyond technical compliance — understanding the lived experience of disabled users of technology deepens your judgment about what "accessible" actually means in practice, beyond what WCAG measures. The advocacy organizations, user research communities, and disabled technologists who write publicly about their experiences with assistive technology are an irreplaceable primary source.

**Bridge:** Study accessibility program management in larger organizations — how accessibility teams are structured, how they interface with legal, procurement, engineering, and design, and how conformance is tracked at portfolio scale. The governance sketch in this lesson is a starting point; enterprise accessibility programs go considerably deeper.

The goal state is within reach: a system where the pit is on the right side, where inaccessible UI is harder to ship than accessible UI, where the team's default behaviors produce conformant products without heroic individual effort. That system is built and maintained by people who understand all ten rungs — and who have the organizational standing to hold the system together over time.
