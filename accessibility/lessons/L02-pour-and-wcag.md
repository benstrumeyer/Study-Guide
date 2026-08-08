# Lesson 2 — POUR and the Standard

> **The map before the territory**: WCAG's four principles give every accessibility concern a home, and its success criteria turn those concerns into testable pass/fail statements — so "make it accessible" becomes a checklist you can actually close.

**Tier:** Beginner  ·  **Lesson handle:** A POUR table for one real screen — one concrete requirement per principle, the user it protects, and the matching WCAG success criterion with its conformance level.

---

## Intuition

Imagine you are handed a vast building and told: "Make it safe." The instruction is sincere but useless. Safe from what? Fire? Flooding? Slippery floors? You can't act on "safe" in the abstract — you need a taxonomy. Once someone hands you the building code, the fog clears immediately. The code doesn't give you taste or judgment, but it does give you a map: here are the categories of harm, here are the specific measurable requirements under each category, here is the grade of urgency for each one.

WCAG — the Web Content Accessibility Guidelines — is that building code. And POUR — Perceivable, Operable, Understandable, Robust — is the four-room map the building code is organized around. Every accessibility concern you will ever encounter lives in one of those four rooms. Some concerns span two rooms; most live clearly in one. Once you can route a concern to its room, you can find the relevant section of the standard, read what it actually requires, check whether it applies to your situation, and decide how to test it.

This lesson is about acquiring that map and learning to use it. By the end you will be able to look at any interface element — a modal, a video player, a form, a chart — and ask four systematic questions rather than one anxious vague one. That is the difference between a developer who says "I think this is probably accessible" and one who can say "this passes the relevant criteria at AA and here is how I checked."

---

## What's actually happening

### The problem with "make it accessible"

When a non-specialist hears "make this accessible," they typically reach for the most salient accessibility concern they can think of — usually alt text, because it's the example everyone cites. They add alt attributes to their images, feel virtuous, and move on. Meanwhile the form has no error recovery mechanism, the modal traps keyboard focus forever, and the color scheme fails contrast for roughly one in twelve men.

The problem is not carelessness. The problem is that without a framework, you can only fix what you happen to know about. POUR is the framework that surfaces what you don't know about. It forces you to ask four separate questions rather than one, and because each question targets a different population of users with different needs, it catches a much wider range of issues.

### The four principles in detail

**Perceivable** means every user can receive the information your interface is presenting — through whatever channel is available to them.

The core idea is that content has to be perceptible by at least one of a user's available senses, or rendered into a form that is. A person who is blind cannot perceive an image by looking at it, but they can perceive a text alternative read aloud by their screen reader. A person who is deaf cannot perceive audio by hearing it, but they can perceive synchronized captions or a transcript. A person with low vision may struggle to perceive text when the contrast between foreground and background is too low. A person with a color vision deficiency cannot perceive a distinction that is encoded purely in hue — "the error fields are shown in red" fails them.

The Perceivable principle therefore clusters around:
- Text alternatives for non-text content (images, icons, charts, audio)
- Captions and transcripts for time-based media (video, audio)
- Content that can be presented in different ways without losing meaning (sensible reading order, meaningful markup rather than layout-only presentation)
- Sufficient contrast between text and background
- Information not conveyed by color alone

The users this principle most directly protects: people who are blind or have low vision, people who are Deaf or hard of hearing, people with color vision deficiency, and situationally people in noisy environments or bright sunlight where a single channel is unavailable.

**Operable** means every user can drive your interface — can activate controls, navigate between sections, and complete tasks.

The most straightforward version of this is keyboard access. A user who cannot use a mouse — because of a motor disability, because they are using a switch control device, because they are using a screen reader that routes through the keyboard, or because they simply prefer the keyboard — must be able to reach every interactive element and trigger every action via keyboard alone. This is not a minor edge case: keyboard operability is one of the most commonly failed accessibility requirements in practice, and it's the direct bridge to Rung 3.

Operability also covers:
- Enough time to complete tasks (no timeouts that cannot be paused or extended for users who read slowly or move slowly)
- No content that flashes at a rate that can trigger photosensitive seizures
- Navigation mechanisms — skip links, page titles, headings, landmarks — that let users find what they're looking for without traversing the entire page linearly

The users this principle most directly protects: people with motor disabilities, people using keyboard-only navigation, people using switch access or voice control, photosensitive users, people using screen readers (which rely on keyboard semantics), and users who are slow readers or need extended time.

**Understandable** means the content makes sense — users can read it, predict what will happen, and recover from mistakes.

This is the principle that most often gets overlooked by developers, because it is the hardest to reduce to a technical check. Language readability, consistency of navigation and labeling across pages, predictable behavior when focus arrives on a control, and helpful error recovery all live here.

Error recovery is worth dwelling on, because it is both extremely important and extremely commonly broken. When a user submits a form with errors, what happens? If the answer is "a red outline appears on the field" — that fails on multiple fronts: it encodes the error in color alone (fails Perceivable), it is not associated with the field in a way a screen reader can announce (fails Understandable), and it gives the user no information about how to fix the problem. The Understandable principle requires that errors be identified, described in text, and where possible accompanied by a suggestion for how to fix them.

Understandable also requires that the language of the page be identified (so a screen reader knows which text-to-speech voice to use), that components with the same function have the same label across the product, and that interfaces don't trigger unexpected events when a user merely focuses on a control.

The users this principle most directly protects: people with cognitive disabilities, people who are not fluent readers in the page's language, people with learning disabilities like dyslexia, and frankly everyone under stress or in a hurry — which is, at various moments, all of us.

**Robust** means your interface works correctly across the diversity of browsers and assistive technologies your users actually use, and continues to work as those technologies evolve.

This principle is the most technical and the most often misunderstood. It is not about fancy features; it is about foundational correctness. HTML that is well-formed and valid can be parsed by any conforming user agent. ARIA roles, states, and properties that are correctly applied expose the right semantics to the accessibility tree. When both are true, an AT built to the relevant specs can consume your interface reliably.

The reason Robust is its own principle, separate from Perceivable, is that something can be visually perceivable but not programmatically determinable. A custom dropdown might look exactly right on screen, but if it is built from `div` elements with no ARIA and no keyboard handling, the screen reader sees a region of static text and no interactive element at all. The information is technically "there" — a sighted user can perceive it — but it is not there in a form that assistive technology can consume.

The users this principle most directly protects: everyone who uses an assistive technology of any kind, particularly users who are on less mainstream or older AT/browser combinations where implementation quirks are more pronounced.

### WCAG structure: principles, guidelines, success criteria, levels

WCAG is organized as a strict hierarchy:

**Principles** (four: POUR) — the conceptual top level. Too broad to test against directly.

**Guidelines** — under each principle there are several guidelines. A guideline is a goal: "provide text alternatives for all non-text content." Still not directly testable, but closer.

**Success criteria** — under each guideline there are one or more testable success criteria. These are the actual requirements. A success criterion is a statement that is either met or not met by a specific piece of content. This is the level at which you actually do conformance work.

**Conformance levels** — each success criterion is assigned one of three levels:

- **Level A** — the minimum. Failing an A criterion means some users cannot access your content at all. These are the most impactful failures. A product that does not meet all A criteria should not be considered accessible at any level.
- **Level AA** — the practical target. The requirements that represent a meaningful, achievable standard of accessibility without being prohibitively burdensome. AA includes everything in A. This is the level referenced in most legal frameworks, procurement requirements, and organizational accessibility policies worldwide. When someone says "WCAG AA compliance," they mean: all A criteria and all AA criteria are met.
- **Level AAA** — aspirational. The most stringent criteria. Meeting all AAA criteria is rarely required as a blanket standard, because some AAA criteria are impossible to satisfy for all content types. Instead, teams pursue AAA criteria selectively, for content or audiences where a higher standard is warranted.

Understanding the levels prevents two common mistakes: under-aiming (ignoring AA criteria because "only A is required") and over-aiming in a way that becomes an excuse to do nothing ("we can't meet AAA so we can't claim compliance anyway"). The practical standard is AA. Everything flows from that.

```mermaid
flowchart TD
    P["Principles (POUR)<br/>conceptual, too broad to test"] --> G["Guidelines<br/>a goal under each principle"]
    G --> SC["Success Criteria<br/>testable, met or not met"]
    SC --> L{"Conformance level"}
    L --> A["Level A<br/>minimum"]
    L --> AA["Level AA<br/>practical target"]
    L --> AAA["Level AAA<br/>aspirational"]
```

*Each level down the hierarchy narrows the abstraction until it becomes something you can actually test.*

### The current normative standard: WCAG 2.2

The currently normative version of WCAG is 2.2. It builds on its predecessors (2.0 and 2.1) — everything in those earlier versions that is still current is inherited. WCAG 2.2 added several new success criteria, most notably around focus visibility (making the visible focus indicator meet a minimum size and contrast requirement at AA), authentication (requiring that login does not depend on cognitive function tests), and target size for pointer inputs.

New versions of WCAG do not invalidate earlier conformance work; they extend it. If you meet WCAG 2.2 AA you also meet everything in WCAG 2.0 and 2.1 that WCAG 2.2 inherited (one criterion from 2.1 was removed in 2.2 after being reconsidered).

WCAG 3.0 is in development at the time of writing. It proposes a substantially different scoring model and structure. Until it reaches normative status, WCAG 2.2 is what organizations target and what legal frameworks reference.

### How to read a success criterion

A success criterion typically has:
- A short title (e.g., "Non-text Content," "Keyboard," "Error Identification")
- The normative requirement itself, written in precise conditional language
- A conformance level designation
- A list of exceptions or notes, where relevant

When you encounter a criterion you haven't seen before, read it in three passes:

**First pass — paraphrase it in plain English.** Strip the formal language and ask: what, at bottom, is this requiring? "What specific thing must be true about my content?"

**Second pass — identify who it protects.** Who cannot use your product if this criterion fails? Being specific here is useful: not just "disabled users" but "a blind user navigating with a screen reader who encounters this unlabeled icon button."

**Third pass — decide how you'd test it.** Some criteria are fully automatable — a contrast ratio can be measured by a tool. Others require manual inspection — whether navigation is consistent across pages is a judgment call a tool cannot reliably make. Many require actual assistive technology testing — whether an error message is announced by a screen reader when the field triggers it. Knowing which type of test a criterion requires is half the work of building a test plan.

```mermaid
flowchart TD
    SC["Unfamiliar success criterion"] --> P1["First pass<br/>paraphrase in plain English"]
    P1 --> P2["Second pass<br/>identify who it protects"]
    P2 --> P3["Third pass<br/>decide how you'd test it"]
```

*Three passes, always in this order — paraphrase before you decide who's affected, and identify who's affected before you decide how to test it.*

### Spectrums, not binaries

One important nuance: most accessibility requirements exist on a spectrum of quality rather than as a pure pass/fail. You can have alt text that technically exists but is so unhelpful it might as well not. You can have error messages that are technically associated with their fields but are so cryptic they don't help anyone recover. WCAG sets a floor, not a ceiling. Passing a criterion is the beginning of the design work, not the end of it.

This matters especially for the Understandable principle. Writing clearly, organizing predictably, and helping users recover from errors gracefully — these are skills, not checkboxes. WCAG tells you the minimum; user research and good design judgment tell you what excellent looks like.

---

## The workflow (copy this)

This is the mental routine to run whenever you notice an accessibility concern — or when you are auditing a screen systematically.

1. **Name the concern concretely.** Not "this might be inaccessible" but "a user who cannot see this cannot tell what this icon does." The more specific the concern, the easier the next steps.

2. **Route it to a POUR principle.** Which of the four rooms does this concern live in? If it's about receiving information: Perceivable. If it's about doing something: Operable. If it's about understanding the interface or recovering from errors: Understandable. If it's about whether AT can consume it correctly: Robust.

```mermaid
flowchart TD
    C["Accessibility concern"] --> Q{"What is it about?"}
    Q -->|"Receiving information"| Per["Perceivable"]
    Q -->|"Doing something"| Op["Operable"]
    Q -->|"Understanding the interface,<br/>or recovering from errors"| Und["Understandable"]
    Q -->|"Whether AT can<br/>consume it correctly"| Rob["Robust"]
```

*Routing a concern is step two of seven — it tells you which room to search, not the answer itself.*

3. **Find the relevant guideline.** Within your principle, which guideline most directly addresses this type of concern? (For an icon with no label: Perceivable > text alternatives.)

4. **Identify the relevant success criterion.** Which specific criterion sets a testable requirement here? Read it in the three passes described above: paraphrase, identify who it protects, decide how to test it.

5. **Note the conformance level.** Is this A, AA, or AAA? This determines how urgently it must be fixed. A-level failures are blocking; AA failures are also blocking under most organizational standards; AAA failures are enhancements.

6. **Decide your test method.** Automated tool? Manual inspection? AT testing? Often the answer is all three, in that order: run the tool first to catch low-hanging fruit, then do manual inspection, then verify with a screen reader or other AT.

7. **Record the result.** In whatever format your project uses — an issue tracker, a spreadsheet, an audit report — note: the element, the concern, the criterion, the level, the test method used, the current status (pass/fail), and the remediation action if failing.

---

## Produce the artifact

For one real screen in a project you are working on (or a public site you can study), complete this table. One row per principle. The goal is to make each entry concrete — not generic platitudes but specific, observable requirements for that specific screen.

```
# POUR Table — [Screen Name]

| Principle    | Concrete requirement for this screen        | User served                              | WCAG Success Criterion                  | Level |
|--------------|---------------------------------------------|------------------------------------------|-----------------------------------------|-------|
| Perceivable  | The hero image has an alt text that         | A blind user navigating with a screen    | Non-text Content                        | A     |
|              | describes both the product shown and the    | reader who cannot perceive the image     |                                         |       |
|              | promotional message it carries, so the      | visually                                 |                                         |       |
|              | meaning is not lost without the image.      |                                          |                                         |       |
|--------------|---------------------------------------------|------------------------------------------|-----------------------------------------|-------|
| Operable     | Every button and link in the navigation     | A user with a motor disability who       | Keyboard (No Keyboard Trap;             | A/AA  |
|              | and main content area is reachable and      | relies on a keyboard and cannot use a    | Keyboard accessible)                    |       |
|              | activatable via keyboard Tab/Enter/Space    | mouse                                    |                                         |       |
|              | without any dead-ends.                      |                                          |                                         |       |
|--------------|---------------------------------------------|------------------------------------------|-----------------------------------------|-------|
| Understandable| When a form field contains an error,       | A user with a cognitive disability who   | Error Identification; Error Suggestion  | A/AA  |
|              | the error is described in text adjacent     | needs clear guidance to complete forms   |                                         |       |
|              | to the field and suggests what to enter     | successfully                             |                                         |       |
|              | to fix it.                                  |                                          |                                         |       |
|--------------|---------------------------------------------|------------------------------------------|-----------------------------------------|-------|
| Robust       | The product card component exposes its      | A screen reader user whose AT reads      | Name, Role, Value; Parsing              | A     |
|              | "Add to cart" button with a programmatic    | the accessibility tree rather than the   |                                         |       |
|              | name that includes the product name, so     | visual display                           |                                         |       |
|              | a screen reader announces "Add to cart,     |                                          |                                         |       |
|              | Blue Denim Jacket" not just "Add to cart."  |                                          |                                         |       |
```

When you complete your own table:
- Write the concrete requirement in present tense, observable form: "The X does Y" or "When Z happens, A occurs."
- Name a specific user, not a generic category: "a user with low vision using 200% zoom" is more useful than "disabled users."
- For the success criterion column, use the criterion's short title if you are not certain of the precise number — accuracy matters more than citation form.
- For the level column, use A, AA, or AAA — if you have not yet looked it up, look it up before finalizing.

This table is your living audit starting point. Expand it as you find more issues. If a cell is empty because you cannot think of a concrete requirement for that principle on this screen, that blankness is itself a signal: you have not yet examined that dimension carefully enough.

---

## Pitfalls

**Pitfall 1: Treating AAA as the universal goal — then using its difficulty as an excuse to do nothing.**

The tell: A team says "we want to meet the highest standard" and sets AAA as the target. When they discover how demanding some AAA criteria are for certain content types, the whole effort deflates. Nothing ships.

Fix: Set AA as the explicit, non-negotiable target. Pursue AAA selectively, for high-impact content or known user needs. "We target AA and we improve toward AAA in these specific areas" is a sustainable, auditable standard. "We target AAA everywhere" is usually a way of not targeting anything.

**Pitfall 2: Conflating WCAG with an audit tool.**

The tell: A developer runs Lighthouse or axe on a page, gets a high score, and declares the page accessible. When a screen reader user tests it, they find broken interactive patterns that the tool never caught.

Fix: Understand that automated tools catch a real but limited fraction of accessibility failures — estimates typically hover around thirty to forty percent of all possible issues, though the exact proportion varies by tool, page type, and how you count. WCAG is the standard. Automated tools test a subset of that standard automatically. Manual inspection and AT testing are required to cover the rest. The score is a starting line, not a finish line.

**Pitfall 3: Confusing conformance levels with priority ranking.**

The tell: A team treats A criteria as "must do first," AA criteria as "do second when we have time," and AAA as "aspirational someday." This produces a roadmap that never gets to AA.

Fix: Understand that A and AA together are the target — they are not sequential phases for most teams. If you are targeting AA conformance (which you almost certainly are, because that is what legal frameworks require), every A criterion and every AA criterion must be met. They are all required. The level designations describe the impact of the failure and the difficulty of meeting the requirement, not the order in which you should address them. Severity triage for remediation backlogs is a different conversation from conformance targets.

**Pitfall 4: Thinking the standard is the whole job.**

The tell: A team achieves WCAG 2.2 AA conformance and stops all accessibility work. Users with disabilities still report frustrating experiences. The team is puzzled.

Fix: WCAG sets a minimum. It does not guarantee a usable experience. A form can have technically correct error messages that are still bewildering to a user with a cognitive disability. An interface can pass all keyboard operability criteria and still be exhausting to navigate via keyboard in practice. Standards compliance is necessary but not sufficient. User research with people with disabilities, usability testing, and ongoing improvement are the other half of the job.

**Pitfall 5: Applying POUR labels as a substitute for actually reading the criterion.**

The tell: A developer routes a concern to "Perceivable" and then considers the work done. They never look up which specific guideline and success criterion apply, so they don't know what the actual measurable requirement is.

Fix: POUR is a routing mechanism, not an answer. The answer is always in the specific success criterion. Routing to a principle is step two of the workflow; reading the criterion is step four. Don't stop at step two.

**Pitfall 6: Assuming that meeting a criterion once is enough.**

The tell: A feature is built accessibly at launch. Over the next year, it receives incremental changes — a new state here, a new component there. None of the changes individually seem significant. But the result is a broken accessible name, a lost focus indicator, a new error path with no announcement. The criterion that was once met is no longer met.

Fix: Accessibility conformance is not a one-time audit; it's a property of living software. Regression is common and predictable. CI accessibility gates and accessibility acceptance criteria baked into the definition of done are how organizations defend conformance over time — but those are Rung 10 concerns. For now: when you ship a change, re-verify the relevant criteria for the affected component.

---

## Terms used

- **POUR** — The four organizing principles of WCAG: Perceivable, Operable, Understandable, Robust. Every WCAG success criterion belongs under one of these principles.

- **Perceivable** — The principle that all information and UI components must be presentable to users in ways they can perceive. If a user cannot receive the content through any available channel, it fails Perceivable.

- **Operable** — The principle that all UI components and navigation must be operable. If a user cannot activate a control or navigate the interface with the input methods available to them, it fails Operable.

- **Understandable** — The principle that information and the operation of the UI must be understandable. If users cannot make sense of the content or figure out how to interact with it or recover from mistakes, it fails Understandable.

- **Robust** — The principle that content must be robust enough to be reliably interpreted by a wide variety of user agents, including current and future assistive technologies. If AT cannot correctly parse or consume the interface, it fails Robust.

- **WCAG** — Web Content Accessibility Guidelines. The technical standard for web accessibility published by the W3C (World Wide Web Consortium). The current normative version is 2.2.

- **Success criterion** — A testable statement within WCAG that content either meets or does not meet. The actual unit of conformance work. Each criterion is assigned a conformance level (A, AA, or AAA).

- **Conformance level (A / AA / AAA)** — The grade of a WCAG success criterion. A is minimum (failing it locks some users out entirely). AA is the practical target referenced by most legal and procurement requirements. AAA is aspirational and rarely required across all content.

- **Text alternative** — A textual rendition of non-text content (an image, icon, chart, audio clip) that conveys the same information or function. The most common form is alt text on an `<img>` element.

- **Captions / transcripts** — Captions are synchronized text alternatives for audio in video. Transcripts are text versions of audio-only content. Both serve users who are Deaf or hard of hearing, as well as situational users (noisy environments, muted devices).

- **Keyboard operability** — The requirement that all functionality available via mouse or pointer is also available via keyboard alone, without any keyboard dead-end (a place focus enters but cannot exit via keyboard).

- **Programmatically determinable** — A property or piece of information that can be reliably determined by software — including assistive technology — from the markup or code, not just inferred from visual presentation.

- **Assistive technology (AT)** — Hardware or software that helps people with disabilities access content. Examples include screen readers, switch access devices, refreshable Braille displays, and voice control software.

- **Screen reader** — An AT that renders visual content as speech or Braille output, navigating and interacting via keyboard. Examples include JAWS, NVDA, VoiceOver (macOS/iOS), and TalkBack (Android).

- **Accessible name** — The text label that assistive technology announces for an interactive element. It can come from the element's visible label, an `aria-label` attribute, an `aria-labelledby` reference, or other sources.

- **Color is not alone** — The requirement (under Perceivable) that color not be the only visual means of conveying information, indicating an action, prompting a response, or distinguishing a visual element.

- **Contrast ratio** — A mathematical ratio between the relative luminance of a foreground color and a background color. WCAG AA sets minimum contrast ratios for text based on text size and weight.

- **ARIA** — Accessible Rich Internet Applications. A W3C specification defining attributes (`role`, `aria-*`) that can be added to HTML elements to communicate semantic meaning to assistive technology when native HTML semantics are insufficient.

- **Role** — In accessibility, the semantic category of a UI element (button, checkbox, dialog, landmark, etc.) exposed to the accessibility tree and consumed by AT.

- **State / value** — Dynamic properties of interactive elements exposed to the accessibility tree (expanded/collapsed, checked/unchecked, selected/unselected, current, invalid). Kept synchronized with the visual state.

- **Accessibility tree (AX tree)** — A parallel representation of the document derived from the DOM and ARIA annotations. The structure that assistive technology actually reads and navigates. Native semantic HTML populates it correctly; generic elements do not.

- **Semantic HTML** — HTML elements chosen for their meaning rather than their appearance (`<button>` for an interactive control, `<nav>` for navigation, `<h1>` for a top-level heading). Semantic elements carry built-in roles and behaviors that populate the accessibility tree correctly without ARIA.

---

## Going deeper

**Read:**
- The WCAG 2.2 specification itself, starting with the Understanding documents that accompany each success criterion. The Understanding documents are written in plain English and explain the intent, who the criterion helps, and what techniques satisfy it. They are more useful for daily work than the normative spec text.
- The W3C's "How to Meet WCAG" quick reference (often called the WCAG filter tool) — it lets you filter by principle, level, and content type, so you can pull a focused view relevant to what you're building.
- The WebAIM Million report (published annually) — a large-scale automated audit of the web's most visited pages. The findings consistently show which WCAG failures are most common in practice and remind you that the baseline everywhere is low, which means even modest effort produces meaningful improvement.

**Practice:**
- Take a page from a project you know well and complete the POUR table artifact for it. Don't aim for comprehensiveness on your first pass — one concrete row per principle is the goal. Then return to it after studying the next few rungs and see how much more you can fill in.
- Look up three success criteria you don't know yet using the Understanding documents. For each: paraphrase it, name the user it protects, and describe a test method.
- Navigate a familiar website using keyboard only for five minutes — Tab to move, Enter/Space to activate, Shift+Tab to go back. Note every moment you get stuck. Route each stuck point to a POUR principle.

**Bridge to Rung 3:**
The Operable principle is the one most immediately actionable for most development teams, because keyboard operability is both among the most commonly failed requirements in practice and one of the most directly testable. Rung 3 goes deep on exactly what "fully keyboard operable" means: what constitutes correct tab order, how a visible focus indicator must behave, what `tabindex` does and what positive values break, where skip links go and why, and how to audit an interface for keyboard dead-ends. If there is one principle to internalize first, it is Operable, and if there is one requirement within Operable to internalize first, it is keyboard access.
