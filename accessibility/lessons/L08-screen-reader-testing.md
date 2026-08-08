# L08 — Screen-Reader Experience and Testing With AT

> **The gap between "passes axe" and "actually works by ear" is where users live**: automated tools catch roughly a third of real accessibility failures, and almost none of the failures that make an interface confusing or exhausting to use with a screen reader. The only way to close that gap is to drive real assistive technology, listen to what it actually says, and write down what you heard.

**Tier:** Advanced  ·  **Lesson handle:** A manual AT test plan for one real user flow, with three issues documented that automated tooling did not catch.

---

## Intuition

Imagine you are a food critic hired to review a restaurant. You could run a checklist inspection: Are the exits marked? Is the kitchen temperature logged? Are the knives stored blade-down? These pass/fail facts matter, but none of them tell you whether the food is good. A kitchen can pass every inspection item and still serve something that no one would want to eat.

Automated accessibility audits are the inspection. They check: Is this label present? Does this color pair meet the contrast ratio? Is this ARIA attribute valid? That work is genuinely valuable — catching missing labels early is much cheaper than catching them in user testing. But a label being "present" doesn't mean it's meaningful. A contrast ratio passing doesn't mean the layout is comprehensible when read aloud. An ARIA attribute being valid doesn't mean the announcement fires at a moment the user can act on it.

The food critic test is: sit down, pick up the fork, and eat. In screen-reader terms: close your eyes (or at least keep your hands off the mouse), open a real screen reader, and navigate the flow from start to finish, listening to every word the software says. Notice when the announcements are confusing. Notice when you'd have no idea what you just landed on. Notice when you expected to hear something and heard nothing. That listening is the work of Rung 8, and it can't be automated away.

---

## What's actually happening

### The automation ceiling

Automated tools — axe-core, Lighthouse's accessibility audit, eslint-plugin-jsx-a11y — operate on the DOM and the accessibility tree at a snapshot in time. They have a well-defined, valuable job: catch violations that are structurally detectable. Missing `alt` attributes, insufficient contrast ratios, interactive elements with no accessible name, invalid ARIA attribute values, landmark nesting errors. These are real issues and tools catch them reliably.

The structural limitation is that tools reason about individual nodes, not about the experience of traversing the interface in sequence. They cannot tell you:

- Whether the accessible name is *meaningful* rather than just present. "Button" passes. "Submit button" passes. "Confirm your shipping address and payment details and place order button" passes. "Graphic 47" also technically passes if there's an alt attribute. A tool cannot judge whether the name actually helps a user decide what to do.
- Whether the **reading order** makes sense. The DOM order determines screen reader order. A visually cohesive card layout can read as: heading, then the heading four cards later, then the first paragraph, because the markup was written to match visual position rather than logical sequence.
- Whether **announcements fired at a useful moment**. A live region that announces a form error may be technically present but fire before the validation runs, or fire so late that the user has already tabbed past the summary, or not fire at all because the DOM manipulation bypassed the live region.
- Whether the **flow makes sense by ear**. A sighted user skims headings and groups visually. A screen reader user constructs a mental model from sequential announcements. Even with individually correct labels, the progression of a multi-step wizard can be disorienting if the steps aren't announced in a way that orients the user to where they are.
- Whether **mode switches happen correctly**. Custom widgets that don't trigger the right browse/focus mode transition leave the user in a state where their keystrokes do something unexpected.

Research and practitioner consensus converges on a rough figure: automated tools reliably surface around a third of real accessibility issues. The other two-thirds require human judgment, which is what this lesson trains.

### The screen readers and their pairings

Screen readers are software programs that read the accessibility tree aloud (and can also drive Braille displays). They interact with browsers through accessibility APIs — the browser exposes the tree, and the screen reader consumes it. Each screen reader has its own quirks, its own history of working around browser inconsistencies, and its own user base.

**NVDA** (NonVisual Desktop Access) is free, open-source, and widely used on Windows. It pairs well with Firefox and Chrome. Because it is free, it has a large user base among people who cannot afford commercial alternatives. If you test on one Windows screen reader, test NVDA.

**JAWS** (Job Access With Speech) is the long-standing commercial option on Windows. It has a large user base in enterprise environments and government. JAWS and NVDA do not always behave identically — they have each accumulated their own workarounds for the web over many years, and a widget that works in NVDA may fail in JAWS. If your audience includes enterprise or government users, JAWS testing matters.

**VoiceOver** is Apple's built-in screen reader, available on macOS, iOS, and iPadOS. On macOS it pairs with Safari; on iOS/iPadOS it is the dominant screen reader and pairs with Safari on the device. VoiceOver on iOS has a substantial user base because iOS is the dominant mobile platform for blind users. VoiceOver on macOS/Safari and NVDA on Windows/Chrome are the two most important pairings for most teams to start with.

**TalkBack** is the Android screen reader, relevant if your product has a mobile web surface or a native Android app. It works with Chrome on Android.

You don't need to be an expert in all four immediately. For a web product: start with NVDA + Chrome on Windows, then add VoiceOver + Safari on macOS. Those two pairings cover a large share of screen reader users, and the differences between them will surface the most important classes of interoperability issues.

### Core navigation: how a real user skims

New accessibility testers often imagine a screen reader user reading an entire page from top to bottom, word by word, linearly. That is rarely what happens. Experienced screen reader users skim the same way sighted users do — they use structure to jump to relevant content.

The primary skimming tools:

**Heading navigation** — most screen readers have a single keystroke (H on NVDA/JAWS in browse mode) that jumps from one heading to the next. A user arrives at a page and presses H repeatedly to scan the outline, exactly as a sighted user scans the visual hierarchy. This is why proper heading structure from Rung 1 isn't a formality — it's the user's table of contents.

**Landmark navigation** — landmarks (main, nav, header, footer, search, complementary, form) let users jump directly to a region. On NVDA/JAWS, the D key jumps between landmarks. A user who wants the navigation menu jumps to the nav landmark; a user who wants the main content jumps to main. This is why the "one H1, one main, real nav elements" advice from earlier rungs has direct UX consequences.

**The rotor / elements list** — on VoiceOver, the rotor is a dial (opened with VO+U) that shows lists of headings, links, form fields, landmarks, and more. On NVDA/JAWS, the equivalent is the Elements List (Insert+F7 in JAWS, NVDA+F7 in NVDA). A user can open the links list and scan all link text on the page to find the one they want — which is why "click here" and "read more" link text is such a concrete usability failure rather than just a style preference.

**Tab key** — Tab moves between interactive elements: links, buttons, form fields, custom widgets. Tab is not for reading content; it's for moving between actionable items. A user navigating a form will Tab between fields and activate with Enter or Space.

**Arrow keys** — in browse/virtual mode, the arrow keys move by sentence, word, character, or line through the page content. In focus/forms mode, the arrow keys move within a widget (between radio buttons, between listbox options, etc.).

Understanding this navigation toolkit is important for testing: when you test, don't Tab through every character of the page. Use H for headings, D for landmarks, F for form fields — and see whether the structure that emerges makes sense.

### Browse mode and focus/forms mode: the invisible mode switch

This is one of the most confusing concepts for developers who haven't used a screen reader before, and it's the source of a whole category of bugs.

Screen readers on Windows (NVDA and JAWS) have two primary modes:

**Browse mode** (also called virtual mode) is the default mode for reading web content. In browse mode, the screen reader intercepts most keystrokes before the browser sees them. H means "next heading," not the letter H. Arrow keys move through the virtual buffer, not through the DOM. The screen reader is in charge.

**Focus/forms mode** is activated when the user enters a form field or interactive widget. In this mode, keystrokes are passed through to the browser/application. If a user is in a text input, pressing H types the letter H — it doesn't jump to the next heading. The browser is in charge.

Screen readers switch between these modes automatically based on focus. When focus moves to a text input, forms mode engages. When focus leaves the input, browse mode returns. This automatic switching works correctly for native HTML elements. It can break for custom widgets.

```mermaid
stateDiagram-v2
    [*] --> BrowseMode
    BrowseMode --> FocusMode: Focus enters text input or widget
    FocusMode --> BrowseMode: Focus leaves the input
    BrowseMode: Keystrokes intercepted by screen reader<br/>H = next heading, D = next landmark
    FocusMode: Keystrokes passed to browser<br/>H types the letter H
```

*Automatic switching works for native HTML elements but can break for custom widgets that never trigger the transition.*

The bugs that arise from mode-switch problems:

- A custom widget that expects arrow-key navigation but doesn't get it because the screen reader is in browse mode and intercepting the arrows.
- A widget that expects focus mode but doesn't announce itself as an application or group in a way that triggers mode switch, so the user's arrow keys are consumed by browse mode rather than the widget.
- A dialog that opens but doesn't receive focus, so the screen reader is still browsing the background page.
- A combobox whose listbox never triggers forms mode correctly, leaving the user unable to select options with arrow keys.

When you test custom widgets (date pickers, autocomplete comboboxes, custom selects, sliders), pay close attention to mode. If you're in browse mode pressing arrow keys and nothing happens in the widget, that's the mode-switch bug. If you're in forms mode and can't exit the widget with Escape, that's a related bug. These are almost never caught by automation.

### Live regions and the ear

Live regions are the mechanism that lets a page announce dynamic changes to screen reader users without moving focus. When content changes in a live region, the screen reader queues an announcement.

The two politeness levels have meaningfully different behavior:

**aria-live="polite"** queues the announcement to be delivered when the screen reader finishes its current speech. If the user is reading a paragraph, the announcement waits until they pause. This is almost always the right choice for status messages, success notifications, and secondary information.

**aria-live="assertive"** interrupts whatever the screen reader is currently saying and delivers the announcement immediately. This is appropriate for time-critical errors — a critical system failure, a session expiring — but it should be rare. A page with multiple assertive regions or one that announces assertively on every keystroke creates a hostile experience: the user is constantly interrupted mid-sentence, and they cannot hear what they were trying to hear.

```mermaid
sequenceDiagram
    participant P as Page
    participant SR as Screen Reader
    participant U as User

    P->>SR: Update polite region, "3 results found"
    Note over SR: Waits for current speech to finish
    SR-->>U: Announces after the pause

    P->>SR: Update assertive region, "Session expiring"
    SR-->>U: Interrupts current speech immediately
```

*Polite waits its turn, assertive cuts in — overusing assertive turns every update into an interruption.*

What automation cannot assess about live regions:

**Timing.** If a live region announcement fires before the content that gives it context, the user hears a disembodied result. If it fires too late, the user has already moved on and the announcement is lost. The DOM can have a correctly attributed live region and the announcement can still be useless if timing is wrong.

**Content.** An announcement of "Updated" is technically a live region announcement. It is not useful. An announcement of "3 results found for 'blue jacket'" is useful. The difference is human judgment about what to put in the region.

**Accumulated announcements.** If many live region updates fire in rapid succession, screen readers queue them and read them in a burst, or they may drop some. A search-as-you-type that updates on every keystroke may create a cascade of announcements that obscures the final result.

**Double announcements.** Sometimes the focus movement itself announces content, and the live region also announces it. The user hears the same information twice. This is redundant and confusing but invisible to automation.

### Verbosity and timing: the gap between "technically present" and "actually helpful"

This is the deepest part of the automation ceiling. Even when every individual piece is correct — the name is present, the role is right, the state is set — the experience can still be poor because of how the pieces fit together in sequence.

Consider a button that opens a dialog. The button has an accessible name. The dialog has a title. Focus moves to the dialog on open. Every one of those facts can pass automated checks. But when you test it, you might hear: "Save button. Dialog. Heading level 2. Confirm your changes. Are you sure you want to save?" and then you realize — that's actually fine, the announcement sequence makes sense. Or you might hear: "Save button. Are you sure? Yes button." — and realize the dialog title was never announced because focus went directly to the first button inside the dialog, skipping the `role="dialog"` container's label.

Or consider a form validation error. The error message is programmatically associated via `aria-describedby`. Automation confirms the association. But when you test the flow — fill the form, submit, land back on the first invalid field — you discover the screen reader announces the field name and its error description simultaneously on focus, in a run-on sentence that sounds like: "Email address, invalid, Please enter a valid email address, required, edit." That may actually be fine. Or it may be so verbose that the user can't parse it. Or the opposite: you expected to hear the error and the field had already been refocused and the error wasn't read at all because focus returned to the field before the re-render completed.

You cannot know which of these scenarios you're in until you listen. This is what Rung 8 is for.

---

## The workflow (copy this)

This is the sequence to follow every time you conduct manual AT testing. Do the whole sequence for each user flow you are testing.

**Step 1: Define the flow before you open the screen reader.**
Write down the user task: "User lands on the checkout page, reviews their cart, enters their shipping address, and submits the order." This is your test script. Have it on paper (or on another screen) before you start. Don't improvise mid-session.

**Step 2: Configure your test environment.**
On Windows: open NVDA (or JAWS), launch Chrome (or Firefox), navigate to the URL. On macOS: enable VoiceOver (Command+F5), open Safari, navigate to the URL. Set speech speed to a comfortable level — not so fast that you can't follow, not so slow that you lose patience. Don't mute the speech. Muting and reading the visual buffer defeats the purpose entirely.

**Step 3: Skim the page with structure navigation first.**
Before driving the flow, get the lay of the land the way an experienced user would. Press H to cycle through headings. Press D (or the equivalent) to check landmarks. Open the rotor or elements list. Ask yourself: does the heading structure give a useful outline? Are there redundant landmarks? Is there a skip link? Write down what you observe.

**Step 4: Drive the flow narrating aloud as you go.**
Narrate out loud what you hear and what you're doing, as if you were a test pilot calling out instrument readings. "I pressed Tab, I heard 'Shopping cart, heading level 1.' Tab again — 'Blue jacket, medium, $89, remove, button.' Tab — 'Quantity field, 1, stepper.' I pressed up arrow — I heard nothing. I pressed Enter on the button — I heard 'Checkout, button.'" This narration is your test record. Write it down or record audio.

**Step 5: When something sounds wrong, pause and investigate.**
If an announcement is confusing, stop. Examine the DOM and the accessibility tree using your browser's developer tools (the Elements panel and the accessibility panel show the computed accessible name, role, and state). Compare what the screen reader said to what the tree shows. Note whether the issue is a DOM/ARIA problem (which automation might have caught) or a timing/sequence/meaning problem (which it wouldn't have).

**Step 6: Repeat the flow on a second pairing if possible.**
If you tested NVDA+Chrome, now try VoiceOver+Safari (or VoiceOver+Safari on iOS). Note any differences. Some issues are browser-specific or screen-reader-specific. Some are present everywhere.

**Step 7: Produce the artifact** (see next section).

```mermaid
flowchart TD
    A["Step 1<br/>Define the flow before opening the screen reader"] --> B["Step 2<br/>Configure the test environment"]
    B --> C["Step 3<br/>Skim with structure navigation first"]
    C --> D["Step 4<br/>Drive the flow, narrating aloud"]
    D --> E{"Something sounds wrong?"}
    E -->|Yes| F["Step 5<br/>Pause and investigate the DOM/AX tree"]
    F --> D
    E -->|No| G["Step 6<br/>Repeat the flow on a second pairing"]
    G --> H["Step 7<br/>Produce the artifact"]
```

*Step 5 loops back into the flow rather than being a one-time detour — investigate, then keep driving.*

---

## Produce the artifact

The artifact is a manual AT test plan with a findings section. Format it as follows.

```markdown
# Manual AT Test Plan — [Flow Name]

## Test configuration
- Flow tested: [one sentence describing the user task]
- Screen reader / browser / OS: [e.g., NVDA 2024.x / Chrome / Windows 11]
- Date tested:
- Tester:

## Structure scan (pre-flow)
- Heading outline: [list H1..Hn as encountered]
- Landmarks present: [list]
- Skip link present: [yes / no]
- Observations: [any structural issues]

## Step-by-step test

| Step | Action | Expected announcement | Actual announcement | Pass / Fail |
|------|--------|-----------------------|---------------------|-------------|
| 1    | [describe what to do] | [what the screen reader should say] | [what it actually said] | P / F |
| 2    | ...    | ...                   | ...                 | ...         |
...

## Issues automation did NOT catch

### Issue 1 — [Short name]
- **What happened:** [what the screen reader actually said]
- **Why it's a problem:** [what information was missing or confusing]
- **How automation missed it:** [e.g., label is present but meaningless; region fired at wrong time]
- **Severity:** [blocking / major / minor]
- **Suggested fix:** [concrete change]

### Issue 2 — [Short name]
...

### Issue 3 — [Short name]
...

## Second pairing (if completed)
- Screen reader / browser / OS: [second pairing]
- Differences from first pairing: [list any behavior that differed]
```

For the three issues section, be specific. "Unhelpful name" is not enough — write "The icon button at the top-right of each card is announced as 'button' with no further description. The sighted label 'Remove from wishlist' is visible only to sighted users via tooltip. An aria-label matching the tooltip would fix this." That kind of specificity is what makes the plan actionable for the developer who reads it.

A worked example of three commonly found issues that automation misses:

**Issue type A — Meaningful name absent despite name being present.** An image of a product has alt text that was auto-generated from the filename: "IMG_4892.jpg." The automated tool sees alt text and passes. The screen reader user hears "IMG underscore 4892 dot J P G, image" and has no idea what the product is.

**Issue type B — Reading order diverges from visual order.** A "featured" banner was positioned visually using absolute positioning and appears before the main heading visually, but lives after it in the DOM. Sighted users see the banner first. Screen reader users hear the main heading first, then (much later) the banner content, in the wrong context.

**Issue type C — Live region announcement never fires.** A search field updates a results count on every keystroke. The live region is present in the DOM. But the JavaScript replaces the entire container element rather than updating its text content, which means the live region is removed and re-inserted — and screen readers don't observe insertions of live regions, only changes to existing ones. The user hears nothing as they type.

---

## Pitfalls

**Pitfall 1: Testing only with the screen reader you find easiest.**
The tell: Your AT testing log shows only VoiceOver+Safari because that's the one you set up first and it was less intimidating.
Fix: NVDA on Windows and VoiceOver on macOS/iOS represent different user populations and surface different bugs. Prioritize NVDA+Chrome for Windows coverage even if VoiceOver feels more accessible to you as a tester. If time is limited, test critical flows in both rather than testing all flows in one.

**Pitfall 2: Muting the speech and reading the visual buffer.**
The tell: You turn off or mute the screen reader voice, then read what the screen reader wrote in its log window, or you watch the highlighted element moving rather than listening.
Fix: The speech output is the test. The buffer and the highlight are aids, not the primary signal. Unmute. Listen. The question you're answering is "what would a user who cannot see the screen experience?" — you can only answer that by hearing what they would hear.

**Pitfall 3: Treating an axe-pass as a usability certification.**
The tell: The PR description says "axe audit passes with 0 errors" as the accessibility sign-off, with no mention of manual testing.
Fix: Frame automated audit results as a necessary but not sufficient condition. "Zero automated violations" should be the minimum bar before manual testing begins, not the finish line. Add a step in your definition of done that requires manual AT testing for flows involving forms, dialogs, or dynamic content.

**Pitfall 4: Ignoring mode-switch bugs.**
The tell: You test a custom dropdown by using Tab to open it and Tab to select an option, which happens to work, but you don't test whether arrow keys work inside the listbox.
Fix: Every composite widget (combobox, listbox, menu, tabs, tree, grid, date picker) should be tested with the specific keyboard interactions defined in the WAI-ARIA Authoring Practices for that pattern. If the APG says arrow keys navigate options, test that arrow keys navigate options. If they don't, you have a mode-switch or event-handling bug.

**Pitfall 5: Testing with sighted-mouse habits intact.**
The tell: You use the mouse to open a dialog, then switch to the keyboard, then use the screen reader to read what's in it.
Fix: If you open the dialog with the mouse, you skipped the test for whether keyboard-only activation followed by focus management works correctly. Start from the keyboard. Tab to the button. Activate with Enter. Verify focus moved to the dialog. Drive the dialog with the keyboard. Close with Escape. Verify focus returned. Each of those steps can independently fail.

**Pitfall 6: Skipping the "does this flow make sense by ear" judgment.**
The tell: You verified that each individual step announced something, but you didn't step back and ask whether the sequence of announcements across the whole flow would be coherent to someone who has never seen the page.
Fix: After completing the step-by-step test, read your narration log from the beginning as if you had no visual context at all. Ask: if this were all I knew about this interface, would I understand where I am, what I just did, and what I should do next? If the answer is no, find the gap and document it — even if every individual announcement was technically correct.

---

## Terms used

- **Assistive technology (AT):** Software or hardware that people with disabilities use to access digital content. Screen readers, Braille displays, switch access devices, and voice control software are all AT.

- **Screen reader:** A type of AT that reads aloud (and drives Braille output for) the accessibility tree, allowing users who cannot see the screen to navigate and interact with digital interfaces.

- **NVDA:** NonVisual Desktop Access — a free, open-source screen reader for Windows, widely used and commonly paired with Firefox or Chrome for web testing.

- **JAWS:** Job Access With Speech — a commercial Windows screen reader with a large enterprise and government user base, commonly paired with Chrome or Firefox.

- **VoiceOver:** Apple's built-in screen reader on macOS, iOS, and iPadOS. The primary screen reader for Apple platforms and the dominant screen reader for mobile web users on iOS.

- **TalkBack:** Google's built-in screen reader for Android devices.

- **Browse / virtual mode:** The default reading mode in Windows screen readers (NVDA, JAWS) in which the screen reader intercepts keystrokes and uses them for navigation (H for next heading, D for next landmark, etc.) rather than passing them to the browser.

- **Focus / forms mode:** The mode Windows screen readers switch into when the user enters an interactive element. In this mode, keystrokes pass through to the browser/application rather than being intercepted by the screen reader.

- **Rotor / elements list:** A navigation mechanism that provides a structured list of elements by type (headings, links, form fields, landmarks) allowing users to jump directly to the element they want. Called the rotor on VoiceOver (VO+U); the Elements List on NVDA/JAWS.

- **Accessibility tree (AX tree):** The parallel structure derived from the DOM that browsers expose to assistive technology via platform accessibility APIs. It contains roles, names, states, and values — not visual appearance.

- **Accessible name:** The label that identifies an element in the accessibility tree. For a button, it might come from its text content, an aria-label, or an aria-labelledby reference. The accessible name is what the screen reader announces when focus reaches the element.

- **Live region:** A region of the page marked with aria-live (or an equivalent role) that causes screen readers to announce updates to its content without moving focus.

- **aria-live (polite / assertive):** The attribute that controls live region announcement timing. Polite waits until the screen reader finishes current speech; assertive interrupts immediately.

- **aria-atomic:** An attribute on live regions that controls whether the entire region is re-read on any change (true) or only the changed portion (false).

- **Role:** The semantic type of an element in the accessibility tree (button, link, heading, dialog, listbox, etc.). Determines how screen readers announce the element and what keyboard interactions users expect.

- **State / value:** Dynamic properties of an element in the accessibility tree, such as aria-expanded (open/closed), aria-checked (checked/unchecked), aria-invalid (error state), or aria-selected (selected in a list).

- **Landmark:** A region with a structural semantic role — main, nav, header (banner), footer (contentinfo), aside (complementary), form, search. Used by screen reader users to jump quickly to major sections.

- **Heading hierarchy:** The structured outline of headings (H1 through H6) that screen reader users use to skim and navigate page content.

- **WAI-ARIA Authoring Practices (APG):** The W3C document that specifies keyboard interaction patterns and ARIA usage for common widget types (dialogs, menus, tabs, comboboxes, etc.). The authoritative reference for how composite widgets should behave.

- **Composite widget:** An interactive UI component that contains multiple focusable child elements and manages focus internally — examples include listboxes, tab panels, menus, trees, grids, and comboboxes.

- **axe-core:** An open-source accessibility rules engine by Deque Systems, embedded in browser devtools, Lighthouse, and many CI pipelines. Catches structural accessibility violations automatically.

- **Lighthouse (a11y audit):** Google's automated auditing tool, available in Chrome DevTools, which includes an accessibility category powered largely by axe-core.

- **Verbosity:** The level of detail a screen reader announces for each element. Higher verbosity includes more state, role, and hint information. Lower verbosity announces less. Users configure verbosity to their preference.

- **Reading order:** The sequence in which a screen reader traverses content, determined by DOM order. Visual order and reading order can diverge when CSS is used to reposition elements visually.

- **Focus management:** The practice of programmatically moving keyboard focus at predictable, helpful moments — into a dialog when it opens, back to a trigger when it closes, to an error summary after a failed form submission.

- **Interoperability matrix:** The full set of combinations of screen reader, browser, and operating system that a team considers "supported." Different pairings produce different behavior; the matrix defines which combinations must pass testing.

---

## Going deeper

**Read:** The WebAIM Screen Reader User Survey (published periodically) provides real data on which screen readers people use, how they configure them, and what kinds of pages they find most difficult. Reading it grounds your testing priorities in actual user behavior rather than assumptions.

**Read:** The WAI-ARIA Authoring Practices Guide (APG) at w3.org includes example implementations with keyboard interaction descriptions. For any composite widget you build, read the APG pattern and compare your implementation's behavior to it before testing with AT.

**Practice:** Set up NVDA on a Windows machine (it is free to download) and spend thirty minutes navigating a site you use every day — a news site, a shopping site, your own product — with only the keyboard and screen reader, no mouse, speech on. The goal is to develop an ear for what "normal" sounds like so that "abnormal" becomes obvious.

**Practice:** Run axe on a page, fix all the violations, then run the manual test plan workflow on the same page. Compare your findings. The delta — what the manual test surfaced that axe did not — is your intuition calibration for the automation ceiling.

**Bridge to Rung 9:** You have now learned to test one screen reader pairing and document what you hear. But one pairing passing is not robustness. NVDA+Chrome and VoiceOver+Safari do not always agree. VoiceOver on iOS behaves differently from VoiceOver on macOS. JAWS has its own history of workarounds that produces different announcements than NVDA for the same DOM. Add to this the population of users who run non-default speech speeds, custom verbosity settings, different OS versions, and different browser versions — and you have the interoperability long tail. Rung 9 is about making design decisions that degrade gracefully across this matrix, and about the additional dimensions of accessibility — motion sensitivity, contrast preferences, zoom and reflow, and mobile AT — that round out what it means to serve the full population of users who need accessible interfaces.
