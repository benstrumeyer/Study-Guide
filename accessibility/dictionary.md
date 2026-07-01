# Accessibility (a11y) by Design — Building Interfaces Everyone Can Operate, Designed In Not Bolted On — Dictionary

Every term used across the ten lessons of this guide, defined in plain English and arranged roughly alphabetically for quick lookup.

---

- **Accessibility audit**: A systematic review of a product against a defined standard (usually WCAG AA) to identify barriers. Audits combine automated scanning, manual keyboard testing, and testing with real assistive technology; no single method catches everything.

- **Accessibility acceptance criteria**: Testable conditions added to a ticket or user story that define what "done" looks like from an accessibility standpoint. Examples include "focus indicator visible on every interactive control" or "error message programmatically associated with its field."

- **Accessibility Conformance Report (ACR)**: See *VPAT / Accessibility Conformance Report (ACR)*.

- **Accessibility tree (AX tree)**: A parallel data structure the browser derives from the DOM and exposes to assistive technology through platform accessibility APIs. It contains only the nodes relevant to AT — roles, names, states, and values — and is what screen readers and other tools actually consume; the visual DOM is largely irrelevant to them.

- **alt text**: The `alt` attribute on an `<img>` element that provides a text alternative conveying the image's purpose or content. Informative images need meaningful alt text; decorative images should have an empty `alt=""` so AT skips them.

- **aria-activedescendant**: An ARIA property placed on a composite widget's container (e.g., a listbox or grid) that points by ID to whichever owned child is currently "active." It lets keyboard focus stay on the container while AT announces the active descendant, avoiding the need to move DOM focus through potentially hundreds of children.

- **aria-atomic**: An ARIA property on a live region that tells AT whether to announce the entire region's content on any change (`aria-atomic="true"`) or only the changed nodes (`aria-atomic="false"`, the default). Use `true` when partial announcements would be meaningless out of context.

- **aria-checked**: An ARIA state that communicates whether a checkbox, radio, or switch is checked (`true`), unchecked (`false`), or in a mixed/indeterminate state (`mixed`). Required on custom controls built from non-native elements.

- **aria-current**: An ARIA state indicating the element represents the current item within a set — for example, the active page in a breadcrumb (`aria-current="page"`) or the current step in a wizard. It is a semantic signal to AT, not a styling hook.

- **aria-describedby**: An ARIA property whose value is one or more element IDs; AT reads those elements as an *additional description* after announcing the element's accessible name. Use it to link hint text, format instructions, or character-count feedback to a field.

- **aria-expanded**: An ARIA state on a button or disclosure control indicating whether the region it controls is currently expanded (`true`) or collapsed (`false`). Omit the attribute entirely when expansion is not applicable rather than setting it to `false` when the concept doesn't apply.

- **aria-hidden**: An ARIA property that, when set to `true`, removes an element and all its descendants from the accessibility tree so AT ignores them entirely. Use it for purely decorative icons or duplicated content — never on focusable elements, because that creates a keyboard-reachable but AT-invisible trap.

- **aria-invalid**: An ARIA state set to `true` (or a specific token like `"spelling"`) to signal that a field's current value fails validation. Screen readers typically announce this state when the field is focused, surfacing the error without relying solely on color or a visual icon.

- **aria-label**: An ARIA property that provides a literal text string as the accessible name for an element, overriding any other naming source. Use it when no visible label exists and adding one is not feasible; prefer visible labels and `aria-labelledby` when possible.

- **aria-labelledby**: An ARIA property whose value is one or more element IDs; AT concatenates the text content of those elements to form the accessible name. It is stronger than `aria-label` because it references visible text, keeping the accessible name and the visual label in sync.

- **aria-live (polite / assertive)**: The core property of a live region. `aria-live="polite"` queues an announcement until the user is idle; `aria-live="assertive"` interrupts immediately. Use assertive only for truly urgent information; overuse causes cognitive overload and is considered an accessibility bug.

- **aria-selected**: An ARIA state indicating which option(s) within a listbox, tablist, or grid are currently selected. Unlike `aria-checked`, it is used in selection patterns where items belong to a group, not standalone toggle patterns.

- **ARIA (Accessible Rich Internet Applications)**: A W3C specification that defines a vocabulary of roles, states, and properties added to HTML via attributes to communicate widget semantics, relationships, and live updates to assistive technology. ARIA supplements HTML where native semantics are insufficient; it changes nothing visually and requires JavaScript to keep states accurate.

- **Assistive technology (AT)**: Hardware or software that helps people with disabilities access content — screen readers, braille displays, switch controls, eye-tracking systems, voice-control software, and more. AT consumes the accessibility tree rather than the visual rendering.

- **autocomplete tokens**: Standardized values for the HTML `autocomplete` attribute (e.g., `name`, `email`, `street-address`) that signal to browsers and AT what personal data a field expects. Providing these tokens reduces cognitive and motor load by letting browsers auto-fill known values.

- **axe-core**: An open-source JavaScript accessibility testing engine maintained by Deque Systems and embedded in browser developer tools, Playwright, Jest, Cypress, and many CI pipelines. It checks a subset of WCAG rules automatically and returns violations with severity ratings and suggested remediation.

- **Browse / virtual mode**: A screen reader mode (common on Windows readers like NVDA and JAWS) in which the reader intercepts keystrokes to navigate content by headings, landmarks, links, and other structural elements rather than passing keys to the page. Switching incorrectly between browse and forms mode is a frequent source of keyboard operability bugs.

- **Captions / transcripts**: Text alternatives for time-based media. Captions are synchronized with video and convey both speech and relevant non-speech audio (e.g., "[alarm sounds]"); transcripts are a full text document of audio or video content. Both are required at WCAG AA for different media types.

- **CI accessibility gate**: An automated check in a continuous integration pipeline that runs accessibility tests (typically axe-core or a similar engine) against built pages or components, failing the build when violations exceed a defined threshold. The gate prevents regressions from reaching production but catches only the roughly 30–40% of issues automation can detect.

- **Color is not alone**: A WCAG principle (SC 1.4.1) requiring that color not be the *sole* visual means of conveying information, indicating an action, prompting a response, or distinguishing a visual element. A red error border must be accompanied by an icon, text, or pattern so color-blind users receive the same signal.

- **Combobox**: A composite ARIA widget combining a text input with a popup list (listbox, grid, tree, or dialog) that the user can filter and select from. The WAI-ARIA Authoring Practices define two combobox patterns with detailed keyboard interaction requirements including arrow-key navigation and `Escape` to dismiss.

- **Composite widget**: A compound interactive component — such as a menu, tablist, listbox, tree, or grid — that contains multiple focusable descendants but behaves as a single Tab stop. Internal navigation uses arrow keys, managed via roving tabindex or `aria-activedescendant`; Tab moves between widgets, not between individual items.

- **Conformance level (A / AA / AAA)**: The three tiers of WCAG success criteria. Level A criteria address the most critical barriers; AA adds important but less severe requirements and is the standard demanded by most laws and procurement policies; AAA criteria are aspirational, sometimes impossible for entire pages, and seldom legally mandated.

- **Contrast ratio**: A numerical measure of luminance difference between a foreground color and its background, expressed as a ratio from 1:1 (no contrast) to 21:1 (black on white). WCAG AA requires at least 4.5:1 for normal text and 3:1 for large text (18pt or 14pt bold) and for meaningful graphical elements.

- **Decorative vs informative image**: The distinction that determines how an image should be handled in markup. An informative image conveys content or function that is not available in surrounding text and requires meaningful `alt` text; a decorative image adds no meaning and should use `alt=""` so AT ignores it entirely.

- **Definition of done**: A team-level checklist that every story or ticket must satisfy before being marked complete. Embedding accessibility acceptance criteria in the definition of done ensures accessible implementation is not deferred to a later "cleanup" sprint.

- **Design system / component library**: A shared collection of reusable UI components, design tokens, and usage guidelines maintained as a single source of truth for a product or organization. Making accessibility a core property of design system components — rather than each feature team's responsibility — is the highest-leverage architectural decision for sustained accessibility at scale.

- **Disclosure**: A simple ARIA pattern consisting of a button that expands and collapses a section of content (a `<details>`/`<summary>` equivalent). The button carries `aria-expanded` to communicate state; the controlled region is shown or hidden. It is the simplest case in the focus-management family.

- **DOM (Document Object Model)**: The browser's in-memory tree representation of an HTML document, exposing every element as a programmable node. The DOM is the source from which the accessibility tree is derived, but they are not identical — the AX tree filters, restructures, and augments DOM nodes.

- **eslint-plugin-jsx-a11y**: A static analysis plugin for ESLint that checks JSX markup for common accessibility mistakes at author-time, before the code runs. It catches things like missing `alt` attributes, improper ARIA usage on elements, and missing form labels, providing the fastest possible feedback loop.

- **Error summary**: A region — typically above the form, focused programmatically on submission — that lists all validation errors as links jumping to each invalid field. An error summary ensures users of AT and keyboard-only users can find every error without hunting through the entire form.

- **fieldset / legend**: HTML elements for grouping related form fields. A `<fieldset>` wraps a logical group (such as a set of radio buttons or a mailing-address cluster), and its `<legend>` provides the group label that AT prepends to each field's name when announcing them. Without these, individual radio labels lose shared context.

- **Five rules of ARIA**: A W3C guidance document summarizing correct ARIA use: (1) use a native HTML element instead of ARIA if one exists; (2) do not change native semantics unless absolutely necessary; (3) all interactive ARIA controls must be keyboard operable; (4) do not use `role="presentation"` or `aria-hidden` on a focusable element; (5) all interactive elements must have an accessible name.

- **Focus / forms mode**: A screen reader mode (NVDA and JAWS terminology) activated when focus enters a form field, allowing keystrokes to be typed into the field rather than intercepted for navigation. Readers switch between browse mode and forms/focus mode automatically or on user command; composite widgets must be designed with this mode boundary in mind.

- **Focus indicator**: The visible outline or highlight that shows which element currently has keyboard focus. WCAG 2.2 SC 2.4.11 (AA) requires a focus indicator of sufficient size and contrast; never removing it with `outline: none` without providing a clearly visible replacement is one of the most common accessibility regressions.

- **Focus trap**: A technique that confines keyboard focus within a modal dialog or similar overlay while it is open, preventing focus from reaching inert background content. A correct trap cycles through the dialog's focusable elements on Tab and Shift+Tab and never lets focus escape to the document behind the dialog until the dialog is closed.

- **focus-visible**: A CSS pseudo-class that matches an element only when it has focus *and* the browser determines focus should be visually indicated — typically meaning keyboard-navigated focus rather than mouse click. Using `:focus-visible` lets designers suppress the outline on mouse clicks while preserving it for keyboard users.

- **Forced-colors / High Contrast mode**: A browser or OS mode (Windows High Contrast, now `forced-colors: active` in CSS) where the user's operating system overrides all author colors with a small palette of system colors to maximize contrast. Well-built components rely on semantic color roles and avoid hardcoding colors that would disappear in this mode.

- **Generic role**: The ARIA role assigned to elements that have no inherent semantics — `<div>` maps to `generic`, `<span>` maps to `none` in most contexts. Elements with a generic role are ignored or treated as plain text containers by AT; wrapping interactive content in divs without adding an appropriate ARIA role leaves that content inaccessible.

- **Graceful degradation**: A design strategy that starts with full functionality and adds progressions that enhance the experience for more capable environments, ensuring the baseline still works if enhancements fail. In accessibility, it means a feature built with JavaScript-dependent ARIA still falls back to something operable if scripts do not load.

- **Heading hierarchy**: The semantic structure created by `<h1>`–`<h6>` elements, which AT users navigate with heading shortcuts to scan and jump between sections. A valid hierarchy does not skip levels (e.g., going from `<h2>` directly to `<h4>`) and uses headings to denote document structure, not to achieve a font size.

- **inert**: A modern HTML attribute (and JavaScript property) that makes an element and all its descendants non-interactive and invisible to AT — effectively removing them from tab order and the accessibility tree simultaneously. It is the correct, low-effort tool for suppressing background content while a modal is open, replacing the older aria-hidden + tabindex=-1 combination.

- **inputmode**: An HTML attribute that hints to mobile browsers which virtual keyboard to display for a field (e.g., `inputmode="numeric"` for a PIN, `inputmode="email"` for an email address). It does not change the field's semantic type but reduces motor effort for mobile users filling in predictable data formats.

- **Interoperability matrix**: The combination of screen reader, browser, and operating system in which a component is tested. Different pairings (JAWS + Chrome, NVDA + Firefox, VoiceOver + Safari) can produce meaningfully different announcement behavior; robust design accounts for the most common pairings rather than assuming uniform behavior.

- **JAWS (Job Access With Speech)**: A commercial Windows screen reader developed by Freedom Scientific, historically the most widely used among blind professional users. JAWS has its own internal virtual buffer and scripting system; it sometimes interprets ARIA differently than NVDA, making cross-reader testing important.

- **Keyboard dead-end**: A point in the UI where keyboard focus becomes trapped with no way to escape — distinct from an intentional focus trap in a modal. Dead-ends are critical accessibility failures; common causes include custom widgets that do not handle Escape or arrow keys, and third-party overlays that intercept Tab without providing an exit.

- **Keyboard operability**: The principle that every function available via mouse or touch must also be achievable using only a keyboard. This serves keyboard-only users, switch-control users, and anyone using AT that translates inputs to keyboard events.

- **Label**: The visible or programmatically associated text that identifies a form field to both sighted users and AT. The preferred mechanism is a `<label>` element with a `for` attribute matching the field's `id`; the label click target also becomes part of the field's hit area, a usability bonus.

- **Landmark**: An ARIA role (or its HTML equivalent) that defines a navigable region of a page — `<main>`, `<nav>`, `<header>`, `<footer>`, `<aside>`, `<section>` with a label, and `<form>` with a label. Screen reader users navigate between landmarks with a single keystroke, so a well-structured landmark map is the page's macro navigation skeleton.

- **Lighthouse (a11y audit)**: Google's open-source, browser-integrated audit tool that scores pages on performance, SEO, and accessibility among other categories. Its accessibility score is powered by axe-core; like all automated tools it catches a subset of WCAG violations and should be treated as a regression check, not a conformance certificate.

- **Live region**: An element that AT monitors for dynamic text changes and announces to users without requiring focus to move. Implemented via `aria-live`, or via convenience roles like `role="status"` (polite) and `role="alert"` (assertive). Live regions bridge the gap for users who cannot see visual status messages.

- **Menu / menubar**: ARIA patterns for application-style navigation menus with defined keyboard behavior: arrow keys move between items, Enter/Space activate, Escape closes and returns focus. A `<nav>` with a list of links is *not* a menu widget; the menu pattern is for application command menus, not site navigation.

- **Modal dialog**: An overlay that requires the user to interact with it before returning to the underlying content. Correctly implemented modals move focus into the dialog on open, trap focus within it, suppress the background with `inert` or equivalent, and return focus to the trigger element on close.

- **NVDA (NonVisual Desktop Access)**: A free, open-source Windows screen reader widely used in accessibility testing because it is free and representative of real user behavior. NVDA paired with Firefox or Chrome is a common test pairing; its behavior can differ from JAWS on the same page.

- **Operable**: The second principle of POUR, stating that all interface components and navigation must be usable by keyboard, that users must have enough time to complete tasks, that content should not cause seizures, and that navigation aids should help users orient and move. A component is operable if every function can be reached and activated without a mouse.

- **Perceivable**: The first principle of POUR, stating that all information and UI components must be presentable to users in ways they can perceive. Content that exists only visually — an image without alt text, a video without captions — fails perceivability for users who cannot see or hear.

- **Pit of success**: A phrase describing an API or system designed so the right, accessible behavior is the easiest path. When a design system's button component automatically handles focus management, ARIA states, and keyboard interaction, developers fall into the pit of success by default rather than having to remember every requirement.

- **Placeholder**: An `input` attribute that displays hint text inside an empty field, disappearing when the user begins typing. Placeholder text must never substitute for a visible `<label>` — it vanishes on input, has insufficient contrast in most browser defaults, and is not reliably announced as a field label by all AT.

- **Programmatically determinable purpose**: A WCAG concept (SC 1.3.1 and SC 1.3.5) requiring that the role, name, state, and semantic purpose of UI components be exposed in code so AT can interpret and re-present them. If a component's meaning only exists as visual shape or color, it is not programmatically determinable.

- **Progressive enhancement**: A design strategy that starts with semantic HTML that works universally, then layers CSS and JavaScript to enhance the experience. Accessibility-first progressive enhancement means the baseline — a plain form, a list of links — is fully usable before any scripted widget behavior is applied.

- **POUR**: The four foundational principles of WCAG — Perceivable, Operable, Understandable, Robust — under which all success criteria are organized. A product that violates any principle excludes some group of users; POUR is the conceptual skeleton before you look at individual criteria.

- **prefers-contrast**: A CSS media feature that reflects whether the user has requested higher or lower contrast through OS settings. Designs can respond by increasing border visibility, thickening focus indicators, or swapping to higher-contrast color tokens without waiting for forced-colors mode.

- **prefers-reduced-motion**: A CSS media feature that reflects an OS-level user preference to minimize non-essential animation. Components should respond by removing or substituting transitions and auto-playing animations to prevent vestibular discomfort; this is a WCAG AA requirement under SC 2.3.3 (AAA) and an emerging AA expectation under 2.3.3.

- **Reading order**: The sequence in which content is encountered when navigating linearly — via Tab for interactive elements, or via screen reader arrow keys for all content. Reading order should follow logical document flow and must not diverge significantly from visual order in ways that cause confusion.

- **Remediation plan**: A structured document that lists discovered accessibility issues, assigns each a severity and owner, and schedules fixes according to priority. A good remediation plan addresses critical barriers first, sets measurable milestones, and distinguishes quick fixes from architectural changes.

- **Return focus**: The practice of moving keyboard focus back to the element that triggered an overlay or dynamic content change — typically the button that opened a modal — when that overlay is closed. Without return focus, keyboard users lose their place in the page, often landing at the top of the document.

- **Robust**: The fourth principle of POUR, requiring that content be interpreted reliably by a wide range of current and future user agents, including AT. Robustness is primarily achieved through valid, standard HTML and correct ARIA use; bespoke hacks that happen to work in one browser/reader combination today may break as AT evolves.

- **Role**: A property in the accessibility tree that communicates what kind of thing an element is — `button`, `checkbox`, `listitem`, `dialog`, and so on. AT uses the role to determine what keyboard behaviors to expect and what to announce. Native HTML elements carry implicit roles; ARIA roles can override or supplement them.

- **role=presentation**: An ARIA role (equivalent to `role="none"`) that strips an element's native semantics from the accessibility tree while leaving the element and its content visible. Use it for structural elements used purely for layout — such as a table used for visual spacing — where the structural semantics would mislead AT.

- **Rotor / elements list**: Navigation features in VoiceOver (macOS/iOS) and other screen readers that let users open a menu of all headings, landmarks, links, form controls, or other element types on the page and jump directly to any of them. A page with poor heading hierarchy or missing landmarks is hard to navigate via the rotor.

- **Roving tabindex**: A focus-management technique for composite widgets in which exactly one item in the group has `tabindex="0"` (making it reachable by Tab) while all others have `tabindex="-1"` (reachable only programmatically). When the user presses an arrow key, JavaScript updates which element holds `tabindex="0"` and moves focus there.

- **Screen reader**: A type of assistive technology that renders content as synthesized speech or braille output, enabling blind and low-vision users to consume and interact with digital interfaces. Screen readers navigate the accessibility tree rather than the visual display; what they announce depends on roles, names, states, and live region updates.

- **Semantic HTML**: HTML used according to its intended meaning — `<button>` for a button, `<nav>` for navigation, `<h1>` for a top-level heading — rather than as styling containers. Semantic elements carry implicit ARIA roles, names, and behaviors that populate the accessibility tree correctly without additional attributes.

- **Severity / prioritization**: A rating system applied during audits to accessibility issues, typically based on impact (how many users affected, how severely) and frequency (how often encountered). Common severity levels include critical (blocks task completion), serious (major barrier), moderate (significant difficulty), and minor (minor annoyance); critical issues should be fixed before release.

- **Skip link**: A visually hidden (but focusable) anchor at the top of a page that jumps focus past repeated navigation to the main content when activated. Skip links are the simplest keyboard navigation aid and are required to meet WCAG SC 2.4.1; they should become visible on focus so sighted keyboard users can see them.

- **State / value**: Dynamic properties exposed in the accessibility tree that change based on user interaction or application logic — whether a checkbox is checked, a disclosure expanded, a field invalid, or a slider's current position. AT reads these in real time; JavaScript must update ARIA state attributes to keep them accurate.

- **Success criterion**: A specific, testable statement within WCAG that content must satisfy to conform at a given level. Each criterion is unambiguous enough to produce consistent pass/fail verdicts; they are organized under the four POUR principles and assigned a conformance level (A, AA, or AAA).

- **Tab order**: The sequence in which interactive elements receive focus when the user presses Tab. By default, tab order follows DOM source order; using `tabindex` values greater than 0 disrupts this order and should be avoided. A logical tab order moves through the page in a way that matches visual and reading flow.

- **tabindex**: An HTML attribute controlling whether and where an element participates in sequential keyboard navigation. `tabindex="0"` adds an element to the natural tab order at its DOM position; `tabindex="-1"` removes it from tab order but allows programmatic focus; positive integers (`tabindex="1"`, etc.) force an explicit order and almost always cause bugs — avoid them.

- **TalkBack**: The built-in screen reader on Android devices, equivalent to VoiceOver on iOS. TalkBack users navigate by swiping and tapping on a touch screen; gesture alternatives for complex touch interactions are an important mobile accessibility consideration.

- **Target size**: The physical area of a touch or click target. WCAG 2.2 SC 2.5.8 (AA) requires interactive targets to be at least 24×24 CSS pixels, with sufficient spacing from neighbors to prevent accidental activation. Small touch targets are a disproportionate barrier for users with motor impairments.

- **Text alternative**: Any textual substitute for non-text content — including `alt` attributes on images, transcripts for audio, and accessible names on icon-only buttons. WCAG SC 1.1.1 requires a text alternative for all meaningful non-text content.

- **Understandable**: The third principle of POUR, requiring that information and the operation of the UI be comprehensible. This covers readable language, predictable navigation and behavior, and sufficient error identification and recovery support. A form that silently rejects input without explaining why fails the Understandable principle.

- **Validation timing (on-blur / on-submit / live)**: When error feedback is shown. On-blur validation fires when a field loses focus; on-submit validation fires when the form is submitted; live validation fires as the user types. Each has accessibility tradeoffs — live validation can interrupt AT users; on-submit validation forces a page-level error summary to be announced.

- **Verbosity**: A screen reader setting controlling how much supplementary information is announced — element type, state, hints, punctuation, and so on. Novice AT users often use high verbosity; experienced users reduce it. Accessible design should not depend on any specific verbosity level to convey essential information.

- **Vestibular disorder**: A condition affecting the inner ear or brain that causes dizziness, vertigo, or nausea in response to motion — including on-screen animation, parallax effects, and transitions. Respecting `prefers-reduced-motion` is the primary accommodation; WCAG SC 2.3.3 addresses this at AAA, though responsible practice treats it as AA.

- **VoiceOver**: The built-in screen reader on Apple's macOS and iOS platforms, activated via a keyboard shortcut on Mac or Accessibility settings on iPhone and iPad. VoiceOver is particularly important to test because it is the dominant reader on mobile, where TalkBack is its Android counterpart.

- **VPAT / Accessibility Conformance Report (ACR)**: A Voluntary Product Accessibility Template completed by vendors to document how a product conforms to accessibility standards (typically WCAG and Section 508). Enterprise and government procurement often requires an up-to-date ACR; producing one forces a thorough internal audit and honest gap disclosure.

- **WAI-ARIA Authoring Practices Guide (APG)**: A W3C resource published by the Web Accessibility Initiative that provides recommended keyboard interaction patterns and ARIA usage examples for common widget types — dialogs, menus, tabs, comboboxes, and more. APG patterns are the reference implementation, not always the only valid implementation.

- **WCAG (Web Content Accessibility Guidelines)**: The internationally recognized technical standard for web accessibility published by the W3C's Web Accessibility Initiative. WCAG is organized around the four POUR principles and provides testable success criteria at three conformance levels (A, AA, AAA); version 2.1 is the current legal baseline in most jurisdictions, with 2.2 adding further criteria.

- **Zoom / reflow**: The ability of content to remain usable when the browser zoom level is increased or when the viewport is narrow. WCAG SC 1.4.4 requires text to scale to 200% without loss of content or function; SC 1.4.10 requires content to reflow at 320 CSS pixels viewport width (equivalent to 400% zoom on a 1280px screen) without horizontal scrolling.
