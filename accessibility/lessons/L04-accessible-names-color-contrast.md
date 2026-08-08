# Lesson 4 — Accessible Names, Color, and Contrast

> **A role without a name is a locked door with no sign**: every control must announce what it does, not just what kind of thing it is — and color must never be the only key.

**Tier:** Novice  ·  **Lesson handle:** A names-and-color audit table covering every control's computed accessible name and every color-only signal with a redundant cue added, plus contrast pass/fail for each text and meaningful-UI pairing.

---

## Intuition

Picture yourself calling a company's phone menu. An automated voice says: "For option one, press one. For option two, press two. For option three, press three." You have no idea what any of the options do. You know there are buttons — three of them — but the buttons have no labels. You either hang up in frustration or mash keys at random.

That is exactly what a screen reader user hears when they land on a toolbar full of icon buttons that have no accessible names. The screen reader announces "button, button, button" — the role is there, the interactive element is there, but the name is absent. The user knows something is pressable. They have no idea what pressing it will do.

Now layer on a second problem. Imagine that same phone system uses audio tones instead of words for some information: a high beep means you have a new message, a low beep means you don't. If you're hard of hearing, or if you're calling from a noisy street, the tonal difference disappears entirely. The system is conveying meaning through a single sensory channel — sound pitch — and if that channel is degraded or unavailable, the information is lost.

That is the color-alone problem. When your form uses red text for errors and green text for success and nothing else distinguishes them, a user who cannot distinguish red from green — roughly one in twelve men of Northern European descent has some form of red-green color vision deficiency — gets no signal at all. The meaning is encoded in a channel they cannot receive.

These two problems — the unnamed control and the color-only signal — are among the most common accessibility failures on the web, and they are also among the most fixable. Unlike complex keyboard interaction patterns or ARIA widget construction, both problems have mechanical solutions: a computation you can follow to supply the name, a checklist you can apply to find every color-only cue. This lesson teaches you both.

---

## What's actually happening

### The accessible name computation: a defined precedence

When a screen reader encounters an interactive element, it needs to announce a name for it. Not the visual label you can see — assistive technology (AT) cannot read pixels. It needs the computed accessible name, a string value that the browser calculates by walking through a specific algorithm defined in the Accessible Name and Description Computation specification.

The algorithm is a precedence chain. The browser tries each technique in order and stops at the first one that produces a non-empty string. Understanding the order matters because it tells you which technique wins when multiple are present, and it tells you which techniques are actually reliable.

**1. The `aria-labelledby` attribute — highest priority**

`aria-labelledby` points at one or more other elements by their IDs. The browser collects the text content of those elements and concatenates them into the name. Because it references visible text on screen, it provides a name that is simultaneously available to sighted and non-sighted users. It also survives translation tools, because the referenced text is real content. When you use `aria-labelledby`, you are saying "the name for this control is already written on the page, right there."

Example: a dialog's close button labelled by the dialog's heading — the button name changes automatically if the heading changes, because they're linked.

**2. The `aria-label` attribute**

`aria-label` provides a name string directly in the markup. It overrides the element's visible text content. This makes it powerful and dangerous in equal measure. Powerful because it lets you give a name to something that has no visible text (an icon button). Dangerous because the name it provides is invisible — if a sighted user and a screen reader user are both looking at the same button, they may be hearing different names, which makes support conversations confusing and can break voice-control software where users speak the name they see.

Use `aria-label` when there is genuinely no visible text to use or reference. If there is visible text you could point at with `aria-labelledby`, prefer that.

**3. Native label mechanisms — the `<label>` element**

For form inputs, the `<label>` element is the canonical naming mechanism. A `<label>` can be associated with an input either by wrapping it (the label wraps both its own text and the input) or by using a `for` attribute that matches the input's `id`. When associated, clicking the label moves focus to the input — a usability bonus — and screen readers announce the label text as the input's name.

This is the right tool for form fields. It requires no ARIA, it is universally supported, and it provides the click-to-focus behavior as a bonus.

**4. Visible text content of the element itself**

For buttons and links, the text content inside the element is used as the name. A `<button>Save changes</button>` gets the name "Save changes" automatically. This is the simplest and most robust case: the name is the content. No extra attributes needed.

For images used as buttons (`<input type="image">` or `<img>` inside a `<button>`), the `alt` attribute provides the text content that feeds into the name. An `<img>` with `alt="Print document"` inside a `<button>` gives the button the name "Print document."

**5. The `title` attribute — weak last resort**

If nothing else provides a name, the browser falls back to `title`. The `title` attribute is unreliable as a name source for several reasons: it is typically surfaced as a hover tooltip, which means keyboard users and touch users may never see it; some screen readers announce it, some don't, some announce it only in certain modes; and its behavior varies across browser and AT combinations. Treat `title` as a supplementary hint — never as your naming strategy.

**First non-empty wins. The chain stops.**

If `aria-labelledby` produces a string, the browser uses it and ignores everything else. If it's empty, it tries `aria-label`. And so on down the chain. This means if you put an `aria-labelledby` on an element and the referenced element has no text, you get an empty name — not a fallback to the next technique. An empty `aria-labelledby` suppresses the fallback. Always verify the referenced element actually has content.

```mermaid
flowchart TD
    A["aria-labelledby present?"] -->|"yes, resolves to text"| N1["Name = referenced text<br/>chain stops"]
    A -->|"no or empty"| B["aria-label present?"]
    B -->|"yes"| N2["Name = aria-label text<br/>chain stops"]
    B -->|"no"| C["Form input with<br/>associated label element?"]
    C -->|"yes"| N3["Name = label text<br/>chain stops"]
    C -->|"no"| D["Text content or<br/>alt-bearing image present?"]
    D -->|"yes"| N4["Name = text content or alt<br/>chain stops"]
    D -->|"no"| E["title attribute present?"]
    E -->|"yes"| N5["Name = title, weak fallback"]
    E -->|"no"| F["Unnamed — FAIL"]
```

*First non-empty technique wins and the chain stops there — an empty `aria-labelledby` does not fall through to the next step.*

### The accessible description: a companion, not a replacement

The accessible name identifies the control. The accessible description provides supplementary information about it — a hint, a constraint, an error message. These are two separate things announced in sequence: name first, then role, then state, then description.

`aria-describedby` works like `aria-labelledby` in structure — it references other elements by ID — but it feeds the description rather than the name. Screen readers typically announce descriptions after a brief pause following the name. The description might say "Must be at least eight characters" after the name "Password."

Do not use `aria-describedby` when you mean `aria-labelledby`. A description is supplementary. The name is mandatory. An input that has only a description and no name is still unnamed.

```mermaid
flowchart LR
    A["Name"] --> B["Role"] --> C["State"] --> D["Description"]
```

*Screen readers announce these in a fixed order — a description never substitutes for a missing name.*

### Common name failures

**The icon-only button.** A `<button>` containing only an SVG icon or an icon font character. The text content is empty or is a unicode glyph with no semantic meaning. The screen reader announces "button" — role, no name. Fix: add `aria-label="Close dialog"` (or whatever the action is), or add a visually hidden text span inside the button using a CSS clip technique that hides text visually while keeping it in the accessibility tree.

**The input without a label.** A text field with no associated `<label>`, no `aria-labelledby`, no `aria-label`. The screen reader announces "edit text" — or sometimes just the input type. The user has no idea what to type. Fix: always use a `<label>`. If the design calls for no visible label (a search bar inside a search context, for example), at minimum use `aria-label` — but push back on the design, because visible labels reduce errors for everyone.

**The "click here" or "read more" link.** Link text that describes the action (clicking) rather than the destination. Out of context in a screen reader's links list or rotor — where users can navigate to all links on a page without surrounding prose — "click here" is meaningless. Fix: write link text that describes the destination or purpose: "Read the full report on Q3 revenue."

**The image button with no alt.** An `<input type="image">` or `<button>` containing an `<img>` where the image has `alt=""`. The name is empty. Fix: give the image a descriptive `alt` attribute that names the action.

**The placeholder-as-label.** A text input with no `<label>` whose `placeholder` attribute says "Email address." The placeholder disappears the moment the user starts typing. The user forgets what the field is for. Screen readers' handling of placeholder-as-label is inconsistent and often poor. Placeholder is hint text, not a label. Fix: use a real `<label>`.

### Contrast: measurable, not eyeballed

Contrast is the luminance difference between a foreground color and its background, expressed as a ratio from 1:1 (identical, invisible) to 21:1 (black on white, maximum). The ratio is calculated from the relative luminance of each color — a formula that accounts for the fact that human eyes perceive brightness non-linearly, with green contributing more to perceived brightness than red or blue.

The key insight is that contrast is a measurement, not an opinion. "This gray looks fine to me" is not an argument. A color pairing either meets the required ratio or it does not. There are calculators and browser devtools panels and automated checkers that will tell you exactly.

**Text contrast thresholds.** Normal text (below a certain size and weight threshold) requires a higher contrast ratio than large or bold text. Large text — generally defined as text at or above roughly 18 point (24 CSS pixels) at normal weight, or roughly 14 point (approximately 18.67 CSS pixels) at bold weight — is easier to read at lower contrast because its letterforms are larger and more legible. The well-known AA requirement for normal text is 4.5:1. Large text has a 3:1 threshold at AA. These are the most commonly referenced figures in the field.

AAA targets are higher and are generally treated as aspirational rather than mandatory — but worth knowing: they require higher ratios that effectively mean you need very dark text on very light backgrounds or vice versa.

**Non-text contrast.** Interface components and their states — borders that indicate a field is interactive, icons that convey information, the track and thumb of a slider — also need to meet a contrast ratio against their adjacent colors. A light-gray text field border on a white background may be invisible to a low-vision user even if the text inside is perfectly legible. The threshold for non-text components at AA is 3:1.

**Focus indicators.** The visible ring or outline that shows which element has keyboard focus is a non-text UI component. It must meet contrast requirements. A browser's default blue outline on a white background typically passes. A thin dotted outline on a dark-themed site may not. Many designers suppress the default focus ring for visual reasons without providing an accessible replacement — this is both a contrast failure and a keyboard operability failure.

**Disabled states.** Disabled controls are often exempted from contrast requirements in the standard, on the theory that they're not operable and the low contrast communicates inactivity. This is worth knowing, but be cautious: users who cannot perceive the low-contrast disabled state may spend time trying to interact with an inoperable element. Consider whether the disabled affordance actually communicates its purpose, and test with real users when possible.

```mermaid
flowchart TD
    A["What are you measuring?"] --> B{"Is it disabled?"}
    B -->|"yes"| X["Exempt from ratio<br/>(verify UX still communicates it)"]
    B -->|"no"| C{"Text or<br/>non-text UI component?"}
    C -->|"non-text<br/>(icon, border, focus ring)"| T1["3:1 required"]
    C -->|"text"| D{"Large? (~18pt/24px normal<br/>or ~14pt/18.67px bold)"}
    D -->|"yes"| T2["3:1 required"]
    D -->|"no"| T3["4.5:1 required"]
```

*The applicable ratio depends on whether the element is text, its size and weight, and whether it's exempt as disabled.*

### Color is never the sole information channel

This principle is sometimes called "color is not alone." Meaning must always be communicated through at least one non-color channel in addition to color. Color can be one of those channels — it is fast and intuitive — but it cannot be the only one.

**Error and success states.** Red text or a red border to indicate an error — without an error icon, without error message text, without any other differentiator — is invisible to someone with red-green color blindness. Add an icon (an exclamation circle for error, a checkmark for success) and always pair it with a text message. The color is then a third reinforcing cue, not the first and only cue.

**Status indicators.** A green dot meaning "online" and a gray dot meaning "offline" — distinguishable only by color. Fix: add a label ("Online" / "Offline"), or use different shapes (circle / square / triangle), or combine both.

**Charts and graphs.** A pie chart with six slices differentiated only by color. A user with color blindness, or a user printing in grayscale, or a user viewing a photocopied document, cannot distinguish the slices. Fix: add direct data labels on the slices, use different fill patterns (hatching, dots, cross-hatching), or add a legend that can be read independently.

**Links in body text.** Blue, underlined links in body text are distinctive in two ways: color and underline. If you remove the underline and rely on color alone to signal "this is a link," you've broken the non-color cue. Links must be distinguishable from surrounding text by a means other than color — the underline is the classic solution. If you want a different design treatment, you need another non-color differentiator like bolding, an icon, or a visible border on hover and focus.

**Required fields.** A red asterisk on required fields is a common pattern. If the asterisk is the same color as optional field labels but red, the only differentiator is color. Fix: the asterisk should be present regardless, and ideally there is also a text legend ("* Required") and the word "Required" or "(required)" near the field, or you mark optional fields with "(optional)" text instead of using color-coded asterisks.

### Who this serves and why

Color vision deficiency is not rare. Red-green deficiency alone affects a meaningful fraction of the male population in many demographic groups. But color-alone problems are not limited to color blindness.

Low-vision users may have reduced ability to perceive color distinctions even when their color vision is technically intact. Users in high-ambient-light environments — outdoors in sunlight — see washed-out, lower-contrast screens. Users with aging displays may see shifted or desaturated colors. Users who print pages or use high-contrast modes or forced-color modes (Windows High Contrast, for example) may see color stripped entirely, leaving only luminance differences and shape distinctions.

Low-contrast text affects a wide population: users with low vision, users reading in suboptimal lighting, users on lower-quality screens, users with cataracts or other conditions that reduce overall perceived contrast. The 4.5:1 ratio for normal text is not an arbitrary number — it reflects research on legibility for users with moderately reduced contrast sensitivity.

The underlying principle is robust design: encoding information in multiple channels means the signal survives channel degradation. This is the same logic as belt-and-suspenders engineering. Any single channel can fail.

---

## The workflow (copy this)

This workflow produces the audit artifact. Run it against a single component, a single page, or a whole product — the steps are the same at any scale.

**Step 1: Enumerate all interactive and meaningful elements.**

Go through the component or page and list every element that is either interactive (buttons, links, inputs, custom widgets) or carries meaningful information (icons, status indicators, badges, chart elements). You are building a roster. Do not skip elements that look obvious — the audit is systematic, not intuitive.

**Step 2: Determine the computed accessible name for each interactive element.**

For each element, follow the precedence chain: Does it have `aria-labelledby`? Does that reference resolve to non-empty text? If yes, that's the name. If no, does it have `aria-label`? If yes, that's the name. Is it a form input with an associated `<label>`? If yes, that's the name. Does it have text content or an `alt`-bearing image? If yes, that's the name. Is there a `title`? That's the last-resort name.

If none of these produce a non-empty string, the element is unnamed.

You can also use browser devtools to inspect the accessibility tree directly — Chrome's Elements panel has an "Accessibility" tab that shows the computed name, role, and description for any selected element. This is faster than manual analysis for elements with complex markup.

**Step 3: Evaluate each name.**

Is the name empty? It fails — add a name. Is the name generic ("button," "link," "image")? It fails — the text content or label is missing or unhelpful. Is the name descriptive of the control's purpose in context? It passes. Is the name the same as visible text? Good — no divergence for voice control users. Is the name invisible (`aria-label`) but the element has no visible text? Acceptable, but flag for design review.

**Step 4: Enumerate every place color conveys meaning.**

Go through your element list again and ask: would this element still communicate its intended information if you printed it in black and white? If no — if the color is doing essential work — mark it as a potential color-only signal.

Focus on: error/warning/success states, status indicators (online/offline, active/inactive), required field markers, category or type labels, chart/graph series, links in body text, progress or completion indicators, highlighted or selected states.

**Step 5: Evaluate each color-only signal and add redundant cues.**

For each flagged element, identify what non-color cue is already present (if any) and what needs to be added. An error state that already has an icon and text message is fine — color is one cue among three. An error state that is only a red border on an input needs at minimum a text message below the input.

Document what was there and what you added or recommended.

**Step 6: Measure contrast for each text/background pairing and each meaningful non-text element.**

Use a contrast checker tool (browser devtools, a plugin, a standalone calculator). For each pairing:

- Identify the exact foreground and background colors (use the eyedropper on the actual rendered page, not the design spec, because rendering can shift values).
- Note whether the text is normal or large/bold.
- Record the ratio and whether it meets the applicable threshold.

Repeat for non-text UI components that convey information: icon colors against their backgrounds, interactive border colors against their adjacent background, focus indicator colors against their background.

**Step 7: Compile the audit table and prioritize fixes.**

Group findings by type: missing names, color-only signals, contrast failures. For each finding, note the element, the current state, and the recommended fix. Severity order for names: empty name on interactive element is critical (renders the control completely useless to AT users). For color: color-only error states are high (functional accessibility failure). For contrast: normal text failures are high, large text failures are medium, non-text component failures are medium.

---

## Produce the artifact

```
ACCESSIBLE NAMES AUDIT
──────────────────────────────────────────────────────────────────────────
Control              | Computed Name              | Status  | Fix
──────────────────────────────────────────────────────────────────────────
Close button (modal) | (empty)                    | FAIL    | Add aria-label="Close dialog"
Search button        | "Search"                   | PASS    | —
Email input          | (placeholder only: "Email")| FAIL    | Add <label for="email">Email address</label>
Submit button        | "Submit"                   | PASS    | —
User avatar button   | "JD" (initials in span)    | REVIEW  | Consider aria-label="User menu, Jane Doe"
"Read more" link     | "Read more"                | FAIL    | Rewrite as "Read more about Q3 earnings"
Print icon button    | (empty SVG, no aria-label) | FAIL    | Add aria-label="Print invoice"
──────────────────────────────────────────────────────────────────────────

COLOR-ONLY SIGNALS AUDIT
──────────────────────────────────────────────────────────────────────────
Signal               | Color-only? | Redundant cue present     | Fix
──────────────────────────────────────────────────────────────────────────
Error state (input)  | YES         | None — red border only    | Add error icon + text message below
Success toast        | YES         | None — green background   | Add checkmark icon + "Success:" prefix text
Required field (*)   | YES         | Asterisk present but red  | Add legend "(* required)" above form
Online status dot    | YES         | Color only (green/gray)   | Add "Online"/"Offline" text label
Chart series A/B/C   | YES         | Color only                | Add direct labels + pattern fills
Links in body text   | YES         | No underline, color only  | Restore underline or add border-bottom
──────────────────────────────────────────────────────────────────────────

CONTRAST AUDIT
──────────────────────────────────────────────────────────────────────────
Pairing                        | Ratio  | Type         | Threshold | Pass/Fail
──────────────────────────────────────────────────────────────────────────
Body text (#333 on #fff)        | 12.6:1 | Normal text  | 4.5:1     | PASS
Placeholder (#aaa on #fff)      | 2.3:1  | Normal text  | 4.5:1     | FAIL — darken placeholder
Disabled button text            | 1.9:1  | Normal text  | (exempt)  | NOTE: verify UX still clear
Primary CTA text (#fff on #007) | 4.6:1  | Normal text  | 4.5:1     | PASS (marginal — monitor)
Section heading (#555 on #fff)  | 5.7:1  | Large text   | 3:1       | PASS
Error icon (#e00 on #fff)       | 4.0:1  | Non-text UI  | 3:1       | PASS
Field border (#ccc on #fff)     | 1.6:1  | Non-text UI  | 3:1       | FAIL — darken border to #949494+
Focus ring (#4d90fe on #fff)    | 3.1:1  | Non-text UI  | 3:1       | PASS (marginal)
──────────────────────────────────────────────────────────────────────────

SUMMARY
Controls audited: 7  |  Name failures: 4  |  Color-only signals: 6  |  Contrast failures: 2
Priority fixes: Email input label, Close button name, Error state redundancy, Placeholder contrast, Field border contrast
```

---

## Pitfalls

**Pitfall 1: Placeholder as label**

The tell: an input has no `<label>`, no `aria-label`, no `aria-labelledby` — only a `placeholder` attribute like `placeholder="First name"`. The designer intends it as the label. The developer shipped it as the label.

Fix: add a real `<label>` element. The placeholder can remain as a hint of expected format — "e.g. Jane" — but it must not be the only name source. If the design calls for no visible label above the field, use `aria-label` at minimum, and push back on the design: visible labels reduce errors for all users, not just AT users.

**Pitfall 2: `title` as the only name**

The tell: the element has no `aria-label`, no `aria-labelledby`, no visible text content, but does have `title="Export data"`. The developer assumes `title` is equivalent to a label.

Fix: replace `title` with `aria-label` for naming interactive elements. `title` is tooltip text. Its behavior as a name fallback is inconsistent across AT combinations. If you want to provide a tooltip as a hint for sighted users and a name for AT users simultaneously, use `aria-label` for the name and a tooltip mechanism for the visual hint — do not conflate the two.

**Pitfall 3: Generic link text**

The tell: links with text like "click here," "learn more," "read more," "details," or "here" scattered through body content. Individually in their surrounding prose they may seem clear. Out of context in a screen reader's links list, they are indistinguishable from each other.

Fix: write link text that describes the destination or purpose. "Learn more about our refund policy" is clear out of context. "Learn more" is not. If the design requires short visible link text for visual reasons, use `aria-label` to provide a fuller name: `<a href="..." aria-label="Read the Q3 earnings report">Read more</a>` — but note this creates a divergence between visible and announced text, which can confuse voice-control users who speak what they see.

**Pitfall 4: Red and green as the only differentiators**

The tell: error messages are red, success messages are green, and the only visual difference between the two states is the color. There is no icon, no prefix word ("Error:" / "Success:"), no shape difference.

Fix: add at minimum a text prefix ("Error:" or "Success:") and ideally an icon (exclamation triangle or checkmark) that is distinguishable by shape. The color can remain as a third reinforcing cue — it is fast and intuitive for users who can perceive it. But it must not be the only cue.

**Pitfall 5: "Subtle" gray text that fails contrast**

The tell: secondary text, captions, placeholder text, hint text, or metadata styled in a light gray — chosen because it looks "subtle" and "de-emphasized" against a white background. The designer eyeballed it and it "looks fine." The contrast ratio is 2.8:1.

Fix: measure it. Accept only what meets the applicable threshold. If the element is normal-sized body text, it needs 4.5:1. A gray that looks subtle but passes contrast is possible — it just needs to be a noticeably darker gray than what designers typically reach for by eye. A useful heuristic: if you're reaching for a gray lighter than roughly #767676 on white, measure it before shipping.

**Pitfall 6: Assuming disabled state contrast is always exempt**

The tell: disabled buttons, inputs, and links are styled with very low contrast — light gray text on a light gray background — with the reasoning that "disabled controls are exempt from contrast requirements." The exemption exists, but it is narrow.

Fix: understand what you're exempting. The exemption applies to controls that are genuinely non-functional and where the low contrast is itself the signal of inactivity. If your disabled state is so low-contrast that users cannot tell the element exists, you may be creating a different problem — users who cannot perceive the element at all may spend time searching for a control that is right in front of them. Consider whether "visually de-emphasized but still legible" serves users better than "nearly invisible." The standard gives you the exemption; good UX judgment may lead you not to use it.

**Pitfall 7: Forgetting the focus indicator contrast**

The tell: a custom focus ring is designed — maybe a thin blue outline, or an offset ring in the brand color — and it looks good in the mockup on a white background. But the product has dark-themed components, and on dark backgrounds the same focus ring color has a 1.8:1 contrast ratio against the background.

Fix: test focus indicator contrast against all backgrounds it may appear on. The focus indicator needs to meet non-text contrast requirements (3:1). A focus ring that is visible on white but invisible on dark blue is a keyboard operability failure for that portion of the interface. Consider a double ring (inner light, outer dark) or a high-contrast solid ring that passes in all contexts.

---

## Terms used

- **Accessible name**: The text string the browser computes for an element that assistive technology announces as the element's label. Calculated via the accessible name computation algorithm.

- **Accessible name computation**: The defined algorithm that determines an element's accessible name by checking a precedence chain: `aria-labelledby`, then `aria-label`, then native label mechanisms, then text content or `alt`, then `title`.

- **aria-label**: An attribute that provides a direct text string as an element's accessible name, overriding visible text content. Use when there is no visible text to reference.

- **aria-labelledby**: An attribute whose value is one or more element IDs; the browser collects and concatenates the text content of those elements to form the accessible name. Higher priority than `aria-label`.

- **aria-describedby**: An attribute whose value is one or more element IDs; the browser collects and concatenates the text content of those elements to form the accessible description — supplementary information announced after the name.

- **Accessible description**: Supplementary text associated with a control via `aria-describedby`, announced by screen readers after the name and role. Used for hints, constraints, and error messages.

- **Contrast ratio**: A numerical measure of luminance difference between a foreground color and its background, ranging from 1:1 (identical) to 21:1 (black on white). Calculated from the relative luminance values of each color.

- **Color is not alone**: The principle that meaning must never be conveyed by color as the sole distinguishing channel. At least one non-color redundant cue (shape, icon, text, pattern) must also be present.

- **Label**: A `<label>` element in HTML that provides a visible, programmatically associated name for a form input. Associated via the `for` attribute matching the input's `id`, or by wrapping the input.

- **Placeholder**: The `placeholder` attribute on an input, which provides hint text that appears when the field is empty and disappears when the user types. Not a substitute for a `<label>`.

- **Role**: The semantic type of an element as exposed in the accessibility tree — "button," "link," "textbox," "checkbox," etc. Tells AT what kind of thing the element is, but not what it does specifically in this context.

- **Alt text**: The `alt` attribute on an `<img>` element, providing a text alternative for the image. For images inside interactive elements, the `alt` text feeds into the computed accessible name.

- **Assistive technology (AT)**: Software or hardware that users with disabilities use to access digital content — screen readers, braille displays, switch access devices, voice control software.

- **Screen reader**: A type of AT that converts on-screen content to speech or braille output, navigating the accessibility tree rather than the visual rendering.

- **Accessibility tree (AX tree)**: A parallel data structure derived from the DOM that exposes the semantic role, name, state, and other properties of each element for AT to consume.

- **Forced-colors / High Contrast mode**: An operating system setting (most commonly on Windows) that overrides page colors with a limited, high-contrast palette, often stripping CSS-defined colors entirely. Color-only signals that rely on specific hues disappear in this mode.

- **Non-text contrast**: The contrast requirement that applies to UI components (icons, borders, chart elements) and their states, as distinct from the contrast requirement for text. Applies when the component conveys information.

---

## Going deeper

**Read:**
- The W3C Accessible Name and Description Computation specification — dry but authoritative, and reading it once will settle all arguments about precedence. The key algorithm is a tree traversal, and understanding it will prevent hours of debugging.
- The WCAG Understanding documents for Success Criteria related to naming (1.1.1 Non-text Content, 2.4.6 Headings and Labels, 4.1.2 Name, Role, Value) and color (1.4.1 Use of Color, 1.4.3 Contrast Minimum, 1.4.11 Non-text Contrast). The Understanding docs explain the why behind the numbers, which makes the requirements stick.

**Practice:**
- Take any real product — a web app you use daily — and open the accessibility tree in Chrome DevTools (Elements panel, Accessibility tab). Walk every button on one screen. Note every one whose name is empty, generic, or diverges from its visible label. You will likely find multiple failures within minutes.
- Take the same screen and use a grayscale filter (browser extension, OS color filter, or `filter: grayscale(100%)` applied to the page via devtools) and ask yourself which information you can no longer tell apart. Every distinction that disappears is a color-only signal.
- Pick three text/background color pairings from your current project and run them through a contrast calculator. Record the ratios before you know whether they pass. The goal is to build intuition for where your eye is fooled.

**Bridge to Rung 5 — Judicious ARIA and the Five Rules:**

So far in this ladder, you have worked with native HTML: semantic elements that map correctly to the accessibility tree, `<label>` elements that associate names to inputs, visible text content that becomes button names. Native HTML handles a wide range of UI. But modern interfaces contain components that have no native HTML equivalent — tab panels, tree views, comboboxes, date pickers, modal dialogs, disclosure widgets. For these, the naming techniques you know are necessary but not sufficient: you also need ARIA roles, states, and properties to expose the right semantics to AT.

ARIA is powerful and hazardous in equal measure. Applied correctly, it fills the gap between what native HTML can express and what the interface actually does. Applied carelessly, it corrupts the accessibility tree and makes the interface worse than if ARIA had never been added. Rung 5 teaches you the Five Rules of ARIA — the foundational constraints that prevent ARIA from becoming a liability — and shows you when and how to add it judiciously.
