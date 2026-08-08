# Accessibility (a11y) by Design — Building Interfaces Everyone Can Operate, Designed In Not Bolted On

A guided ladder from the browser's accessibility machinery to governing accessibility across a whole product. Each rung names a concept cluster, orients you, and gives a concrete handle — a small deliverable that forces the thinking. Work them in order; the later rungs lean hard on the earlier ones (you cannot manage focus in a dialog at Rung 7 until semantic HTML at Rung 1 and keyboard order at Rung 3 are reflexes). The throughline: an interface is something a human *operates*, and a huge range of humans operate it without seeing your pixels or touching your mouse — through a screen reader, a keyboard, magnification, or just different eyes. Accessibility is the discipline of designing for that range *up front* rather than retrofitting it after a complaint. This is the design craft, distinct from any one auditing tool: tools find a fraction of the problems; the thinking on this ladder finds the rest.

---

## Rung 1 — [Beginner] The Accessibility Tree and Semantic HTML

**Cluster: The second tree your markup builds**

Before any ARIA, before any framework, there is the document — and from it the browser builds *two* structures: the DOM you already know, and a parallel **accessibility tree** that assistive technology actually consumes. Every node in that tree has, at most, a **role** (what kind of thing it is), a **name** (what it's called), a **state/value**, and a place in the structure. Native semantic elements populate this tree correctly for free: `<button>` arrives as a focusable "button" that fires on Enter and Space, `<a href>` as a "link," `<h2>` as a level-2 heading the user can jump to, `<nav>`/`<main>` as landmarks, `<label for>` as the name of its input. A `<div>` arrives as `generic` — present but meaningless, not focusable, announcing nothing.

This is why semantic HTML is the foundation of the entire ladder and not a style preference. When you build a control out of `<div onclick>`, you have handed assistive tech an empty floor plan: no role to announce, no name, no keyboard activation, no place in the tab order. You then have to rebuild all of that by hand with ARIA and JavaScript — more work, more bugs — to limp back to what `<button>` gave you for free. The skill at this rung is reflexively reaching for the right element and being able to read the accessibility tree (in DevTools) to verify what you actually produced.

```mermaid
flowchart LR
    A["&lt;div onclick&gt;"] --> B["DOM node: div"]
    B --> C["Accessibility tree node<br/>role: generic<br/>name: none<br/>focusable: no"]
    D["&lt;button&gt;"] --> E["DOM node: button"]
    E --> F["Accessibility tree node<br/>role: button<br/>name: from text content<br/>focusable: yes"]
```

*Same markup effort, two different accessibility-tree outcomes — one built by hand, one given for free.*

**Handle:** Take a page built from `<div>`s and `onclick` handlers (a fake button, a fake heading, an unlabelled input, an `alt`-less image). Open the browser's accessibility-tree inspector, and for each element write what its role/name/state is now versus what it would be if built from the correct native element — and rebuild it correctly.

---

## Rung 2 — [Beginner] POUR and the Standard

**Cluster: What "accessible" concretely means**

"Make it accessible" is uselessly vague until you have a model of what accessibility *is*. The model is **POUR**: content must be **Perceivable** (you can take it in — text alternatives for images, captions, sufficient contrast), **Operable** (you can drive it — keyboard, enough time, no seizure triggers), **Understandable** (you can make sense of it — readable, predictable, helpful with errors), and **Robust** (it survives across browsers and assistive tech — valid, name/role/value exposed). **WCAG** turns these four principles into a list of testable **success criteria**, each graded **A**, **AA**, or **AAA**, where AA is the level most laws, contracts, and procurement processes require.

The point of this rung is to stop treating accessibility as taste and start treating it as a standard with concrete, checkable requirements that map to real human needs. You should be able to take a vague worry ("is this okay for blind users?") and locate it: that's a Perceivable text-alternative question, here is the success criterion, here is what it requires, here is who it protects. You don't yet need to architect against the whole standard — you need the map, so every later rung has somewhere to hang.

**Handle:** Pick one screen of a real product. For each POUR principle, write one concrete, observable requirement it must meet and name the kind of user it serves (e.g., Perceivable → "every informative image has a text alternative → blind and low-vision users"). Then look up the matching WCAG success criterion and note its level (A/AA/AAA).

---

## Rung 3 — [Novice] Keyboard Operability and Focus Order

**Cluster: Driving the whole interface without a mouse**

A huge population never touches a mouse: screen-reader users, people with motor disabilities, power users, anyone on a broken trackpad. For all of them, the **tab order** is the spine of the interface. The discipline: every interactive control is reachable by Tab and operable by keyboard (Enter/Space for buttons, arrows where appropriate), the order matches the visual reading order, and there is always a **visible focus indicator** so the user can see where they are. The most common own-goal in all of frontend is `:focus { outline: none }` with nothing put back — it blinds keyboard users instantly.

The mechanics worth internalizing: native interactive elements are in the tab order automatically; `tabindex="0"` adds a non-interactive element to the natural order (use sparingly, and it's a smell if you needed it); `tabindex="-1"` makes something focusable by *script* but not by Tab (essential later for focus management); and any *positive* `tabindex` is almost always a bug because it fights the DOM order and creates an unmaintainable mess. You also learn the failure shapes: keyboard dead-ends (focus gets somewhere it can't leave), reachable-but-not-operable controls, and focus that vanishes off-screen.

**Handle:** Unplug your mouse (or commit to not using it) and complete a real primary flow in something you built — Tab, Shift+Tab, Enter, Space, arrows only. Write down every place you got stuck, lost the focus ring, or couldn't activate a control, and fix each: restore a visible focus style, correct the DOM/tab order, and remove any positive `tabindex`.

---

## Rung 4 — [Novice] Accessible Names, Color, and Contrast

**Cluster: Naming things, and not relying on sight**

Two perceivability essentials sit here. First, the **accessible name**: every control must announce *what it is*, and the platform computes that name from a defined precedence (visible text content, then `<label>`, then `aria-labelledby`, then `aria-label`, with `title` as a weak last resort). An icon-only button with no text needs an `aria-label`; an input needs a real label. The failure mode is the control that announces just "button" — a user has no idea what it does. You learn to verify the computed name, not assume it.

```mermaid
flowchart TD
    A["Compute accessible name"] --> B{"Visible text content present?"}
    B -->|Yes| Z["Use visible text content"]
    B -->|No| C{"Associated &lt;label&gt;?"}
    C -->|Yes| Z2["Use label text"]
    C -->|No| D{"aria-labelledby set?"}
    D -->|Yes| Z3["Use referenced element's text"]
    D -->|No| E{"aria-label set?"}
    E -->|Yes| Z4["Use aria-label value"]
    E -->|No| F{"title attribute set?"}
    F -->|Yes| Z5["Use title, a weak last resort"]
    F -->|No| G["Name is empty, announces as just the role"]
```

*The platform stops at the first source it finds, so a missing label further up the chain silently falls through to nothing.*

Second, **color and contrast**. Text and meaningful UI must meet a **contrast ratio** against their background so low-vision users can read them — a measurable threshold, not an eyeball judgment. And the rule that catches nearly everyone: **never use color alone** to convey information. A field error shown only by a red border is invisible to color-blind users and to anyone who can't perceive the color difference; the robust pattern is red *and* an icon *and* text. The same applies to status dots, chart series, "required" markers, and links distinguished from body text only by hue. Color is a *reinforcing* channel, never the sole one.

**Handle:** Audit one component for both. List every control and its computed accessible name (fix any that are empty or unhelpful). Then find every place meaning rides on color alone and add a redundant cue (icon, text, shape, underline), and check each text/UI color pairing against the required contrast ratio.

---

## Rung 5 — [Intermediate] Judicious ARIA and the Five Rules

**Cluster: The supplement that's dangerous when overused**

ARIA (Accessible Rich Internet Applications) lets you add **roles, states, and properties** to the accessibility tree where native semantics fall short. It is necessary for things HTML can't express (a `tablist`, a live announcement, marking an element `aria-hidden`). It is also the single biggest source of *self-inflicted* accessibility bugs, because ARIA only changes what's *announced* — it changes no behavior. Putting `role="button"` on a `<div>` makes a screen reader say "button" while the thing remains unfocusable and dead to the keyboard. The governing wisdom is the **five rules of ARIA**, the first of which is: don't use ARIA if a native element will do; and the blunt corollary — **no ARIA is better than bad ARIA**.

The competence here is knowing the toolkit and its discipline: `aria-label` / `aria-labelledby` / `aria-describedby` for naming and describing; state attributes (`aria-expanded`, `aria-checked`, `aria-selected`, `aria-disabled`) that you must keep in sync with reality; **live regions** (`aria-live="polite"`/`"assertive"`) for announcing changes that happen without focus moving; and `aria-hidden` to hide redundant or decorative noise. The mental model: **adding a role is a promise** to also supply the keyboard behavior and the state management that role implies. Break the promise and you've made things worse than a plain `<div>`.

```mermaid
flowchart TD
    A["Need a role, state, or behavior<br/>not native to HTML?"] --> B{"Does a native element provide it?"}
    B -->|Yes| C["Use the native element, skip ARIA"]
    B -->|No| D["Add the ARIA role/attribute"]
    D --> E["Also implement the keyboard<br/>behavior the role implies"]
    E --> F["Also keep state attributes<br/>synced with reality"]
    F --> G["Promise fulfilled"]
```

*Adding the role is the easy half of the promise, the keyboard behavior and synced state are the half that's usually skipped.*

**Handle:** Take an over-ARIA'd component (e.g., a `<div role="button">` with no keyboard handling, or redundant roles on native elements). For each ARIA attribute, decide: delete it in favor of a native element, or keep it and complete the contract it promised (focusability, keyboard handler, synced state). Document the before/after announcement.

---

## Rung 6 — [Intermediate] Accessible Forms and Error Messaging

**Cluster: Letting everyone complete — and recover**

Forms are where accessibility most directly decides whether someone can do the thing they came to do: sign up, pay, apply. The structural requirements build on every rung so far: every field has a programmatically associated **label**; related fields are grouped with `<fieldset>`/`<legend>`; instructions and format hints are tied to the field with `aria-describedby` rather than floating nearby where AT won't connect them; and a field's purpose is programmatically determinable so it can be autofilled. The input's *type* matters too — the right `type`/`inputmode` gives the right keyboard and the right semantics.

The harder, more-skipped half is **error handling and recovery**. A silent red outline is a non-event to a screen-reader user. The robust pattern: mark the field `aria-invalid`, associate the specific error message with the field via `aria-describedby`, surface a summary the user can jump from, and manage focus or announcement so the user *learns what went wrong and where* without hunting. You reason about strategy tradeoffs — validate on blur vs on submit, inline vs summary, how a live region announces an async failure — because the goal is not "the form rejected bad input" but "the user could fix it."

**Handle:** Build (or fix) a small form with at least one grouped set of fields and real validation. Make every field labelled and described; on failed submit, associate each error with its field, set `aria-invalid`, and ensure a screen-reader user is told what failed and is taken to (or pointed at) the first error. Write down which validation-timing strategy you chose and why.

---

## Rung 7 — [Advanced] Focus Management and Composite Widgets

**Cluster: Building what the platform didn't give you**

Sooner or later you must build interaction the platform has no element for: a modal dialog, a menu, a set of tabs, a combobox, a tree, a disclosure. These **composite widgets** are where accessibility gets genuinely hard, because you are now responsible for everything the platform used to do — and the central new responsibility is **focus management**. When a dialog opens, focus must move *into* it; focus must be **trapped** inside while it's open (Tab cycles within, Escape closes); and on close, focus must **return to the trigger** that opened it, or the user is dumped at the top of the page, lost.

```mermaid
sequenceDiagram
    participant User
    participant Trigger
    participant Dialog
    User->>Trigger: Activates trigger
    Trigger->>Dialog: Opens
    Dialog->>Dialog: Focus moves in
    User->>Dialog: Tab / Shift+Tab
    Dialog->>Dialog: Focus trapped, cycles within
    User->>Dialog: Presses Escape
    Dialog->>Trigger: Closes, focus returns to trigger
```

*Skip the last step and the user isn't returned anywhere, they're dumped at the top of the page.*

You don't invent these behaviors — they're documented in the **WAI-ARIA Authoring Practices** as named patterns, each specifying the expected roles, states, and keystrokes. You learn the recurring techniques: arrow-key navigation *within* a widget (a menu or tablist is one Tab stop, with arrows moving inside), implemented via either **roving tabindex** (move `tabindex="0"` to the active item) or **`aria-activedescendant`** (focus stays on the container, a pointer attribute names the active child); keeping `aria-expanded`/`aria-selected`/`aria-checked` truthful; and the open/trap/return focus lifecycle. The competence is taking a mouse-only custom widget and making it match what assistive tech expects keystroke-for-keystroke.

**Handle:** Build a modal dialog and one menu or tablist following the relevant ARIA Authoring Practices pattern. For the dialog: move focus in on open, trap Tab inside, close on Escape, and return focus to the trigger on close. For the menu/tablist: make it a single tab stop with arrow-key navigation (state which of roving-tabindex or aria-activedescendant you used and why) and correct roles/states.

---

## Rung 8 — [Advanced] Screen-Reader Experience and Testing With AT

**Cluster: Hearing your own interface**

Up to here you've built correctly; now you verify it the only way that counts — by **using assistive technology** to experience the result. Automated tools (axe, Lighthouse) catch perhaps a third of issues: they find a missing label or a contrast failure, but they cannot tell you whether the reading order makes sense, whether a name is *meaningful*, whether an announcement fired at a useful moment, or whether the flow is actually pleasant by ear. Only a human driving a screen reader can. So you learn to drive one: **NVDA** or **JAWS** with Chrome/Firefox on Windows, **VoiceOver** with Safari on macOS, using the **rotor/elements list**, heading and landmark shortcuts, and Tab.

The conceptual content is the gap between "passes" and "works." You learn **browse/virtual mode vs focus/forms mode** (why a screen reader sometimes intercepts your keystrokes and sometimes passes them through), why **announcement timing and verbosity** make or break a flow, how live-region **politeness** (`polite` queues, `assertive` interrupts) actually lands on the ear, and where tools are structurally blind. The deliverable mindset is a **manual AT test plan**: the specific things a person must verify by listening, alongside what you've delegated to automation.

**Handle:** Drive a real flow you built with an actual screen reader, narrating aloud what it announces at each step. Capture three things tooling did *not* catch (e.g., an unhelpful name, an out-of-order read, an announcement that never fired). Then write a short manual AT test plan for that flow: the listen-and-verify steps a reviewer should run before ship.

---

## Rung 9 — [Expert] Motion, Preferences, and Robust Cross-AT Design

**Cluster: The long tail of human variation and the messy AT matrix**

Two expert realities live here. First, **user preferences and the long tail**: large animations can trigger nausea, dizziness, or migraines in people with vestibular disorders, so you honor **`prefers-reduced-motion`** and treat motion as enhancement, never as the only signal that something happened. You respect `prefers-contrast`, reduced transparency, OS text-size and **zoom up to the reflow point** (content must remain usable, no horizontal scrolling or clipping, when magnified), and you remember touch/mobile AT (**TalkBack**, **VoiceOver on iOS**), minimum **target sizes**, and gesture alternatives.

Second, the **interoperability matrix**. Screen readers, browsers, and operating systems combine into many pairings (JAWS+Chrome, NVDA+Firefox, VoiceOver+Safari, TalkBack+Chrome), and ARIA support and behavior **vary across them**. "Valid per the WCAG/ARIA spec" is not the same as "works in the combinations your users actually run." The expert skill is making **robust, gracefully degrading** choices, knowing when to follow the spec versus what ships working across the matrix, preferring native semantics precisely because they're the most reliably supported, and testing against the pairings that matter rather than assuming one engine speaks for all.

**Handle:** Take one motion-heavy or zoom-fragile interface. Add a `prefers-reduced-motion` path that removes or tames the motion without losing the information it conveyed, and verify the layout reflows usably at the required zoom. Then pick one ARIA-driven widget and note a specific cross-AT/browser support concern for it, and the more robust alternative or fallback you'd choose.

---

## Rung 10 — [Master] Accessibility as a Governed System

**Cluster: Making accessible the default, not the heroic**

The capstone composes everything below into an organizational system, because relying on individual engineers to remember nine rungs of discipline on every PR does not scale — and is how products regress. Mastery is engineering the **pit of success**: accessibility baked into an **accessible-by-default design system** and component library (governed, documented, tested patterns so a developer using `<Dialog>` gets focus management and ARIA for free), **automated checks wired into CI as a gate** (linters, axe-core in unit and end-to-end tests) — while being clear-eyed that automation catches only a minority of issues, so you also institutionalize the **human practices**: manual AT testing in the definition of done, accessibility acceptance criteria on stories, design reviews that include contrast and keyboard from the first mock, and a real escalation path for user-reported barriers.

The master also owns the outward-facing and strategic side: running an **audit** of an existing product, producing a **prioritized remediation plan** (often documented as a VPAT/ACR), and defending the business and legal case — accessibility is a legal requirement in many markets, a procurement gate in enterprise and government sales, and a quality signal — to skeptical stakeholders without retreating to "it's the right thing to do." The goal state is an organization where shipping inaccessible UI is *harder* than shipping accessible UI.

**Handle:** For a real product or team, write a one-page accessibility governance sketch: which patterns live (accessibly) in the design system, what automated checks gate CI and what they can't catch, the human steps in the definition of done, and how user-reported barriers get triaged. Then audit one existing flow and produce a short prioritized remediation list (issue, who it affects, WCAG criterion, severity, fix).
