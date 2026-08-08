# Rung 1 — The Accessibility Tree and Semantic HTML

> **The browser builds two trees from one document**: the DOM you write and style, and a parallel accessibility tree that assistive technology actually consumes. Native semantic elements populate that second tree for free; divs arrive as empty shells.

**Tier:** Beginner  ·  **Lesson handle:** A before/after table — for each broken element on a div-soup page, record its role/name/state in the DevTools accessibility inspector, then the corrected native element and what it produces automatically.

---

## Intuition

Picture a large commercial building that has just been constructed. Two sets of documents exist about that building.

The first is the interior decoration — the signage the designer chose, the paint colors on the walls, the location of the reception desk, the tasteful frosted glass that screens off the meeting rooms. This is what a sighted visitor walking in on day one experiences. It is rich, communicative, and meaningful — *to someone who can see it*.

The second is the official filed floor plan: the architectural drawing stamped and submitted to the local authority. It records which rooms are exits, which door is load-bearing, where the electrical risers run, which space is designated as a public corridor versus a private office. A fire inspector, a wheelchair-access auditor, an emergency dispatcher guiding someone out by phone — they all work from the floor plan, not the paint colors.

Now imagine a builder who got lazy. Instead of filing the real floor plan, they submitted a document that said "there are some rectangles here, arranged nicely." The fire inspector opens it and sees a sea of identical unlabelled boxes. The corridor looks the same as the server room. The exit looks the same as a closet. The emergency dispatcher trying to guide someone out says: "just keep walking until you find a way out." Catastrophic.

Your HTML is the building. The CSS and visual presentation is the interior decoration. The **accessibility tree** is the filed floor plan. Assistive technology — screen readers, switch controls, voice navigation — works from that floor plan, not from what the building looks like. When you build the whole interface out of `<div>` and `<span>` and rely on CSS to make things *look* like buttons and headings, you have submitted the "sea of identical unlabelled boxes" floor plan. The fire inspector — the screen reader user — opens it and finds nothing meaningful.

Native semantic HTML is the act of filing a real floor plan. When you write `<button>`, the browser automatically enters "this is a button, it is interactive, it accepts keyboard focus, pressing Enter or Space activates it" into the floor plan, for free. When you write `<h2>`, the browser files "this is a second-level heading, the user can jump directly to it." When you write `<nav>`, it files "this region contains navigation." You did not have to describe any of that manually. The building's purpose was baked into the materials.

Hold that picture — two parallel documents from one source, one for sighted experience, one for the floor-plan consumers — as you read everything that follows.

---

## What's Actually Happening

### Two Trees, One Document

When the browser parses your HTML, it builds the **DOM** — the Document Object Model. The DOM is a tree of nodes representing every element, attribute, and text node in your markup. JavaScript talks to the DOM. CSS selectors match against the DOM. DevTools Elements panel shows you the DOM.

Simultaneously, the browser builds a second tree: the **accessibility tree**, also called the AX tree. The accessibility tree is a filtered, role-enriched, name-computed parallel structure derived from the DOM. The browser exposes this tree to the operating system's accessibility APIs — on Windows that is primarily UI Automation (UIA), on macOS and iOS it is the Accessibility API — and screen readers, switch-access software, and voice-control tools consume it through those APIs.

The key insight is that these two trees can diverge. You can have beautiful, elaborate DOM markup that produces an empty or misleading accessibility tree. You can also have sparse, minimal DOM markup that produces a rich, navigable accessibility tree. What matters to assistive technology users is the second tree, not the first.

```mermaid
flowchart LR
    H["HTML you write"] --> D["DOM tree<br/>(styling, JS)"]
    H --> A["Accessibility tree<br/>(role, name, state)"]
    A --> O["OS accessibility API"]
    O --> T["Assistive technology"]
```

*One document, two parsed trees — only the accessibility tree reaches assistive technology.*

The accessibility tree is not pixel-level. It does not know that your div is visually styled to look like a button. It does not know that your `font-size: 1.5rem; font-weight: 700` text looks like a heading. The tree is populated from **semantics** — the meaning encoded in the element types and their attributes.

### What Every AX Node Contains

Every node in the accessibility tree carries four core pieces of information:

**Role** is what the element *is* — its category of thing. A button has the role `button`. A link has the role `link`. A text input has the role `textbox`. A heading has the role `heading` (with a level, 1 through 6). A plain `<div>` with no ARIA attributes has the role `generic` — a non-semantic container that means nothing.

**Accessible name** is what the element is *called* — the label that a screen reader announces when it lands on the element. For a button, the accessible name is usually its text content ("Submit", "Close"). For an image, it is the `alt` attribute. For a form input, it comes from the associated `<label>` element. Without a name, the screen reader announces the role and then silence, which is deeply unhelpful.

**State and value** is what the element is *doing right now*. A checkbox is checked or unchecked. A button might be disabled. An accordion panel might be expanded or collapsed. A slider has a current value. These are live properties that update as interaction happens.

**Structure and position** conveys where the element sits relative to others — is this heading at level 2 or level 3? Is this list item 3 of 7? Is this element inside a `nav` landmark? Structure lets assistive technology users navigate by jumping across elements of the same type rather than reading linearly through everything.

When all four are present and accurate, a screen reader user experiences roughly the same informational richness as a sighted user scanning the visual layout. When role is `generic` and name is absent, the experience is the blank floor plan.

### Native Semantics Populate the Tree for Free

This is the single most important sentence in this lesson: **native HTML elements come with built-in roles, names, states, and behaviors that require no extra work from you**.

`<button>` gives you:
- Role: `button`
- Name: computed from its text content automatically
- State: disabled if you add the `disabled` attribute; pressed if toggled
- Behavior: receives keyboard focus as part of natural tab order, activates on Enter and Space, emits a `click` event on activation

`<a href="...">` gives you:
- Role: `link`
- Name: computed from its text content or `aria-label`
- Behavior: receives focus, activates on Enter, browser navigation semantics

`<h1>` through `<h6>` give you:
- Role: `heading` at the correct level
- Name: computed from text content
- Navigation: screen readers maintain a heading list and let users jump directly to any heading, building a table of contents from your heading structure

`<nav>`, `<main>`, `<header>`, `<footer>`, `<aside>`, `<section aria-label="...">` give you:
- Landmark roles: `navigation`, `main`, `banner`, `contentinfo`, `complementary`, `region`
- Screen readers display a landmarks list and let users jump between them, equivalent to a sighted user's ability to visually scan page sections

`<label for="inputId">` gives you:
- Programmatic association between the label and its input
- The input's accessible name is set to the label's text
- Clicking the label focuses the input (a bonus usability behavior)

`<input type="checkbox">` gives you:
- Role: `checkbox`
- State: `checked` or `unchecked` automatically mirroring the DOM property
- Keyboard: spacebar toggles it

`<select>`, `<textarea>`, `<input type="radio">`, `<fieldset>`, `<legend>` — every native form element comes similarly equipped.

None of this requires ARIA. None of it requires JavaScript event handlers for keyboard. None of it requires you to manage tab order. It is simply present because the HTML specification defined these elements with these semantics, and browsers implement them.

### What a `<div>` Gives You

A `<div>` produces:
- Role: `generic`
- Name: none
- State: none
- Keyboard: not in tab order, cannot be focused
- Announcements: nothing meaningful

A `<span>` is identical. Both are non-semantic grouping containers. They exist to apply styles or provide JavaScript hooks, not to convey meaning. In the accessibility tree, they are transparent or nearly so — assistive technology often collapses them or ignores them entirely, passing through to their contents.

When you use a `<div>` with a click handler as a button, you get `generic` in the tree. When a screen reader user reaches — actually, fails to reach, because it is not focusable — that element, they have no idea it is interactive at all. A sighted user sees a styled rectangle that looks like a button. A screen reader user hears nothing. The floor plan shows a blank rectangle with no label.

### The Cost of Rebuilding What You Threw Away

Suppose you write `<div class="btn" onclick="submit()">Submit</div>` instead of `<button type="submit">Submit</button>`. To get back to parity with what `<button>` gave you for free, you must:

1. Add `role="button"` to give it a role — this still does not give it keyboard focus
2. Add `tabindex="0"` to make it focusable and include it in tab order
3. Add a `keydown` event listener for Enter *and* Space (because `<button>` handles both, and `role="button"` creates the expectation that both work, but adds no behavior)
4. Add `aria-label` or ensure text content serves as the name
5. Add `aria-disabled` if you need a disabled state, and suppress click handlers separately
6. Test all of the above in multiple browsers and screen readers

That is five to six additional steps — any one of which might have a bug — to reproduce what `<button>` provided with zero effort. More code. More maintenance surface. More opportunity for bugs. More testing required.

```mermaid
flowchart TD
    Start["div.btn with onclick"] --> S1["Add role=button<br/>(still no keyboard focus)"]
    S1 --> S2["Add tabindex=0"]
    S2 --> S3["Add keydown listener<br/>for Enter and Space"]
    S3 --> S4["Add aria-label or<br/>rely on text content"]
    S4 --> S5["Add aria-disabled handling"]
    S5 --> S6["Test across browsers<br/>and screen readers"]
    S6 --> End["Parity with native button"]
    Native["button type=submit"] -->|"role, name, keyboard,<br/>and states included"| End
```

*Six steps to rebuild by hand what one native element gives for free.*

This is not a philosophical argument for "best practices." It is a concrete engineering cost argument. Div-soup costs more. It ships with more bugs. It is harder to maintain. And it still produces a worse experience for assistive technology users even when you do everything right, because the native behaviors are more deeply integrated than any JavaScript layer you can build.

### alt Text: Your First Concrete Text Alternative

Images are a specific case where native HTML semantics require one attribute to work correctly: `alt`.

An `<img>` without an `alt` attribute is ambiguous to the accessibility tree. Some screen readers announce the file name. Some announce "image." Neither is useful.

An `<img alt="Team photo: four engineers gathered around a whiteboard covered in system architecture diagrams">` gives a screen reader user a meaningful description. The accessible name is set. The role is `img`. The experience is equivalent.

An `<img alt="">` — note the empty string, not a missing attribute — tells the browser and screen reader: "this image is decorative. It carries no information. Skip it." The accessibility tree omits the node entirely. This is correct for images that are purely visual embellishments, icons repeated next to visible text, or spacer images.

The decision criterion is: if you removed this image and replaced it with nothing, would a user lose information? If yes, it is informative — write a meaningful `alt`. If no, it is decorative — use `alt=""`.

The `alt` attribute is the only required piece of information that a native `<img>` element does *not* infer on its own, because the browser has no way to know what the image depicts. Everything else the image contributes to the tree — its role as `img`, its position in the reading flow, its inclusion or exclusion — is managed by the browser. You supply the meaning of the image; the browser handles the rest.

### How to Inspect the Accessibility Tree

You do not need a screen reader to verify what you shipped. Every major browser's developer tools exposes the accessibility tree.

In Chrome or Edge DevTools: open the Elements panel, select any element, then click the "Accessibility" tab in the panel sidebar. You will see the element's computed role, its accessible name, its description, its state, and a tree view showing its position in the AX tree structure. At the top of the Accessibility panel there is a toggle labelled "Enable full-page accessibility tree" — enable it, and the Elements panel shows you the entire AX tree as a navigable structure, separate from the DOM tree.

In Firefox DevTools: open the Inspector, then the Accessibility tab in the toolbar. Firefox renders the full page AX tree as its own panel, with a picker that lets you click any visual element and jump to its AX node. Firefox also shows an issues summary flagging common problems it detects.

In Safari DevTools: the Accessibility inspector is in the Elements panel, showing computed accessibility properties for selected nodes.

What to look for when you inspect:

- **Role**: Is it the role you expected? A visual button showing `generic` is broken. A heading showing `generic` is broken.
- **Name**: Is there a name? Is it meaningful? An interactive element with no name is broken.
- **State**: Are states accurate? Does the disabled attribute produce the `disabled` state? Does the aria-expanded attribute update when the panel opens?
- **Tree structure**: Are heading levels sequential (not jumping from h1 to h4)? Are landmarks present and enclosing the right content?

Get in the habit of opening the accessibility pane whenever you build a new interactive component or a new page section. It takes thirty seconds and immediately shows you whether you produced a real floor plan or a sea of generic boxes.

### The Workflow in Practice

When you reach for an HTML element, ask in this order:

1. **What is this thing semantically?** Is it a button? A link? A heading? A navigation region? A form field? An image?

2. **Is there a native HTML element for that thing?** Almost always, yes. Use it. This is not just best practice — it is minimum effort for correct output.

3. **Does the native element need any additional information to name itself?** Images need `alt`. Inputs need a `<label>`. Buttons with icon-only content need `aria-label`. Supply what the browser cannot infer.

4. **Check the accessibility tree in DevTools.** Verify role, name, state. Fix what is wrong before moving to CSS or JavaScript.

5. **Only reach for ARIA after exhausting native options.** If you are building a custom widget that has no native HTML equivalent — a date picker, a tree view, a combobox — then ARIA roles, states, and properties allow you to describe it to the accessibility tree. But ARIA adds description; it does not add behavior. You still need keyboard handling. This is the subject of Rung 5.

```mermaid
flowchart TD
    Q1{"Native HTML element<br/>for this thing?"} -->|Yes| Q2["Use it"]
    Q2 --> Q3{"Needs extra naming info?<br/>(alt, label, aria-label)"}
    Q3 -->|Yes| Q4["Supply it"]
    Q3 -->|No| Q5["Check AX tree in DevTools"]
    Q4 --> Q5
    Q1 -->|No native equivalent| Q6["Use ARIA to describe it,<br/>then add keyboard handling yourself"]
    Q6 --> Q5
```

*Native elements first; ARIA only covers description, never the behavior you still owe it.*

---

## The Workflow (Copy This)

Follow this process when auditing or building any UI component:

**Step 1 — Identify every interactive and informational element.**
List every button, link, heading, image, input, form, region, and navigation block on the page or component. Do not limit this to what looks interactive; include images that convey meaning, decorative images, text that functions as a heading visually, any element that carries information.

**Step 2 — Open DevTools and inspect the AX tree.**
For each element you listed, select it in the Elements panel and read the Accessibility pane. Record: role, accessible name, state. If the element has `generic` role, flag it. If it has no accessible name, flag it.

**Step 3 — Compare against the correct native element.**
For each flagged element, identify what native HTML element would produce the correct role and semantic automatically. Write it down.

**Step 4 — Verify the name source.**
For elements that need an accessible name: where does it come from? Button text content? `alt` attribute? An associated `<label>`? An `aria-label`? Confirm the source is present and correct.

**Step 5 — Rebuild using native elements.**
Replace div-buttons with `<button>`. Replace visually-styled headings with `<h1>–<h6>`. Wrap the main content in `<main>`. Wrap navigation in `<nav>`. Replace icon-only controls with a `<button>` that includes an `aria-label` or visually hidden text. Add `alt` attributes to images.

**Step 6 — Re-inspect the AX tree.**
After each change, re-open the Accessibility pane and confirm the corrected role, name, and state appear. Do not trust that your change worked; verify it in the tree.

**Step 7 — Produce the artifact.**
Fill in the before/after table described in the Artifact section below. This is your deliverable and your record.

---

## Produce the Artifact

The artifact for this lesson is a before/after audit table. Here is the template, followed by an example populated row for each of the common broken patterns.

```markdown
# Accessibility Tree Audit — Before / After

| Element in code          | Role (broken) | Name (broken) | State (broken) | Corrected element          | Role (correct)  | Name (correct)              | State (correct)       |
|--------------------------|---------------|---------------|----------------|----------------------------|-----------------|-----------------------------|----------------------|
| <div class="btn">Save</div> | generic    | (none)        | (none)         | <button type="button">Save</button> | button | "Save" from text content | enabled / disabled   |
| <div class="heading">Welcome</div> | generic | (none)   | (none)         | <h1>Welcome</h1>           | heading (level 1) | "Welcome" from text content | (n/a)             |
| <input id="email">  (no label) | textbox  | (none)  | (none)         | <label for="email">Email</label> + <input id="email"> | textbox | "Email" from label | required/optional |
| <img src="team.jpg"> (no alt) | img      | filename or "image" | (none) | <img src="team.jpg" alt="Four engineers around a whiteboard"> | img | "Four engineers around a whiteboard" | (n/a) |
| <img src="divider.png"> (decorative, no alt) | img | filename | (none) | <img src="divider.png" alt=""> | (omitted from tree) | (omitted) | (omitted) |
| <div class="nav"> links </div> | generic | (none)  | (none)         | <nav aria-label="Main">links</nav> | navigation | "Main" from aria-label | (n/a) |
| <div class="section"> ... </div> | generic | (none) | (none)        | <main> ... </main>         | main            | (none needed, landmark)     | (n/a)                |
```

To use this template on your own page:

1. Open the page in your browser.
2. Open DevTools, enable the full-page AX tree view.
3. Walk through every interactive or informational element.
4. For anything with role `generic`, no name, or no state where state is expected, add a row to the "broken" columns.
5. Fill the corrected columns with the native element you would use.
6. Make the changes in code and re-inspect to confirm each corrected row produces the expected values.

This table becomes your audit artifact — a record of what was broken, what it should be, and what you shipped after correction.

---

## Pitfalls

**Pitfall 1: The clickable div.**
The tell: A `<div>` or `<span>` has an `onclick` handler and is styled to look like a button. In the accessibility tree it shows `generic` with no name and no keyboard focus.

Fix: Replace it with `<button type="button">`. If the design requires no visible border or background, style the button element directly — `button { background: none; border: none; cursor: pointer; }` — rather than reaching for a div. Buttons are styleable to any appearance; there is no visual reason to avoid them.

---

**Pitfall 2: Headings by font size, not by element.**
The tell: The page has a prominent title styled with `font-size: 2rem; font-weight: 700` using a `<div>` or `<p>`. The accessibility tree shows `generic` or `paragraph`, not `heading`. Screen readers cannot list it in the heading navigation, and users who jump by headings miss it entirely.

Fix: Use `<h1>` through `<h6>` in semantic order. The visual appearance is controlled by CSS — if you need the heading to look smaller or differently styled than the browser default, reset and restyle it. Never use a heading element *just* for its default browser styling, and never avoid one because the default styling is wrong.

---

**Pitfall 3: Icon-only control with no name.**
The tell: A button contains only an SVG or icon font glyph, no text. The accessibility tree shows role `button` (good — you used a button element) but name is empty or a cryptic glyph character. Screen reader announces "button" with no description, or announces the Unicode character name of the icon.

Fix: Add an accessible name. The two standard approaches are: `aria-label="Close dialog"` on the button element itself, or a visually hidden `<span class="sr-only">Close dialog</span>` inside the button as a text node. Both produce a name of "Close dialog" in the tree. The visually hidden span approach is often preferred because it appears in find-in-page and is copyable.

---

**Pitfall 4: Misusing `<section>` and `<article>` as layout containers.**
The tell: A developer uses `<section>` everywhere as a styled grouping div, without an accessible name. An unnamed `<section>` does not produce a `region` landmark — it produces `generic`, the same as a div. The page has many `<section>` elements but the accessibility tree shows no landmark structure.

Fix: `<section>` and `<article>` are meaningful only when they carry an accessible name (via `aria-label` or `aria-labelledby`). An unnamed `<section>` is semantically equivalent to a `<div>`. Use it when the section genuinely functions as a named, distinct region of the page — and name it. For layout grouping that carries no semantic meaning, use `<div>`.

---

**Pitfall 5: Removing semantics with CSS `display`.**
The tell: A developer hides an element or alters its layout with `display: none` (removes it from the tree entirely — often correct) but also uses `display: contents` or `display: flex` on a semantic element like `<ul>` or `<button>`, not realizing that in some browsers `display: contents` strips the element's role from the accessibility tree, leaving its children exposed with no list or button wrapper.

Fix: Be aware that CSS can affect the accessibility tree, not just visual presentation. `display: none` and `visibility: hidden` both remove elements from the accessibility tree (usually what you want). In some browser versions, applying `display: contents` to certain element types has removed their role. Use the Accessibility pane to verify that semantic elements still show their expected role after applying non-standard display values. Test; do not assume.

---

**Pitfall 6: Assuming "it looks accessible" means "it is accessible."**
The tell: A developer judges accessibility by visual inspection — it looks like a button, it has readable text, so it must be fine. The actual accessibility tree is never inspected.

Fix: Visual inspection is insufficient. The accessibility tree must be inspected directly. Open DevTools, check the Accessibility pane for every interactive element, and verify role, name, and state before considering any component complete. Build this into your definition of done for every component, not as a final audit step.

---

## Terms Used

**Accessibility tree (AX tree):** A parallel tree structure derived from the DOM that the browser exposes to the operating system's accessibility APIs. Assistive technology reads from the AX tree, not from visual pixels or raw HTML. Each node in the tree has a role, accessible name, state/value, and positional information.

**DOM (Document Object Model):** The browser's in-memory representation of the HTML document as a tree of nodes. JavaScript and CSS interact with the DOM. The accessibility tree is derived from the DOM but is not identical to it.

**Assistive technology (AT):** Software or hardware that people with disabilities use to interact with computers. Common examples include screen readers, switch-access devices, and voice-control software. All of these consume the accessibility tree, not visual output.

**Screen reader:** A type of assistive technology that converts the accessibility tree into synthesized speech or braille output, allowing blind and low-vision users to navigate and consume digital content. Common screen readers include NVDA and JAWS on Windows, VoiceOver on macOS and iOS, and TalkBack on Android.

**Semantic HTML:** HTML written using elements that carry inherent meaning about the content they represent — `<button>`, `<nav>`, `<h2>`, `<label>` — rather than generic containers like `<div>` and `<span>`. Semantic elements automatically populate the accessibility tree with correct roles and behaviors.

**Role:** The category or type of a UI element as understood by assistive technology. Defined in the ARIA specification. Examples: `button`, `link`, `heading`, `textbox`, `checkbox`, `navigation`, `main`, `generic`. A native `<button>` element has the role `button` automatically. A `<div>` has the role `generic`.

**Accessible name:** The human-readable label that identifies a UI element to assistive technology. Computed by the browser from a priority order of sources: `aria-labelledby`, `aria-label`, native labeling mechanisms (like `<label>` for inputs or text content for buttons), and fallbacks. An element without an accessible name cannot be meaningfully announced.

**State / value:** Live properties of an element that reflect its current condition. Examples: `checked`/`unchecked` for a checkbox, `expanded`/`collapsed` for a disclosure, `disabled` for any interactive element, the current value of a slider or spinner. States update as the user interacts and are announced by screen readers.

**Landmark:** A named region of a page that assistive technology exposes for rapid navigation. Native HTML landmarks: `<nav>` (navigation), `<main>` (main), `<header>` (banner), `<footer>` (contentinfo), `<aside>` (complementary), `<form>` (form), `<section aria-label="...">` (region). Screen readers let users jump between landmarks the way sighted users visually scan page sections.

**Heading hierarchy:** The structured use of `<h1>` through `<h6>` to create a navigable outline of a page's content. Screen readers maintain a heading list and allow users to jump by heading. Heading levels should reflect content hierarchy, not desired font size.

**Generic role:** The role produced by `<div>`, `<span>`, and any element that carries no semantic meaning. Assistive technology treats generic-role nodes as transparent containers. A UI element with the generic role is unannounced and invisible as a widget.

**alt text:** The value of the `alt` attribute on an `<img>` element. For informative images, it is a text description conveying the image's content and purpose. For decorative images, it is an empty string (`alt=""`), which causes the accessibility tree to omit the image node entirely.

**Decorative vs informative image:** An informative image conveys content that is not available elsewhere on the page; it needs meaningful alt text. A decorative image is purely visual — its removal would not cause information loss; it should have `alt=""` so assistive technology skips it.

**Text alternative:** Any mechanism that provides equivalent text-based content for non-text content. The `alt` attribute is the primary text alternative for images. `aria-label`, `aria-labelledby`, and element text content serve as text alternatives for interactive elements.

---

## Going Deeper

**Read:**
- The WAI-ARIA specification's "Core Accessibility API Mappings" document describes exactly how browsers translate HTML elements and ARIA roles to the platform accessibility APIs. Reading even the introduction clarifies why the AX tree exists and how browsers implement it.
- The HTML specification's sections on "Semantics" and "Interactive content" document the built-in accessibility behaviors of each native element — what role it carries, what keyboard interactions the browser provides.

**Practice:**
- Take any existing project page. Open DevTools, enable the full-page AX tree. Walk through it and count how many nodes have role `generic`. Each one is a candidate for a semantic element. Try to get the count to zero.
- Build a small form — name, email, password, submit — using only semantic HTML: no ARIA, no JavaScript. Inspect the AX tree and verify every element has a role and name. Then open the same form on a phone with VoiceOver or TalkBack and navigate through it by swiping. Notice how much just works.
- Take a page that uses divs as buttons (many legacy admin UIs have these). Use DevTools to inspect one. Then, in a local copy, replace a single div-button with `<button>`. Re-inspect. Note the difference in the AX tree with no other changes.

**Bridge to Rung 2:**
You now know how to produce a correct accessibility tree from semantic HTML — the floor plan is filed. But "correct" according to what? How do you know whether a given choice is good enough, or whether it meets any bar that a legal or procurement process cares about? Rung 2 answers that: it introduces POUR (Perceivable, Operable, Understandable, Robust) as the organizing framework, and WCAG as the specification that turns those principles into testable, graded success criteria. Understanding WCAG tells you not just what to build, but what level of correctness is required and how to demonstrate you achieved it.
