Accessibility. Everything, in order.

This is every file in this folder joined into one continuous read, in the order to walk through it. Nothing has been removed except code blocks, tables and diagrams, which do not read aloud. The original files are unchanged. Source links are below; the spoken text starts after them.

Source files in order:

1. [Index](https://github.com/benstrumeyer/Study-Guide/blob/main/accessibility/_index.md)
2. [Rubric](https://github.com/benstrumeyer/Study-Guide/blob/main/accessibility/rubric.md)
3. [Concepts](https://github.com/benstrumeyer/Study-Guide/blob/main/accessibility/concepts.md)
4. [High Level Lesson](https://github.com/benstrumeyer/Study-Guide/blob/main/accessibility/high-level-lesson.md)
5. [Accessibility Tree Semantic Html](https://github.com/benstrumeyer/Study-Guide/blob/main/accessibility/lessons/L01-accessibility-tree-semantic-html.md)
6. [Semantic Html](https://github.com/benstrumeyer/Study-Guide/blob/main/accessibility/labs/L01-semantic-html.md)
7. [Pour And Wcag](https://github.com/benstrumeyer/Study-Guide/blob/main/accessibility/lessons/L02-pour-and-wcag.md)
8. [Keyboard Focus Nav](https://github.com/benstrumeyer/Study-Guide/blob/main/accessibility/labs/L02-keyboard-focus-nav.md)
9. [Keyboard Focus Order](https://github.com/benstrumeyer/Study-Guide/blob/main/accessibility/lessons/L03-keyboard-focus-order.md)
10. [Focus Trap Aria](https://github.com/benstrumeyer/Study-Guide/blob/main/accessibility/labs/L03-focus-trap-aria.md)
11. [Accessible Names Color Contrast](https://github.com/benstrumeyer/Study-Guide/blob/main/accessibility/lessons/L04-accessible-names-color-contrast.md)
12. [Form Error Announcement](https://github.com/benstrumeyer/Study-Guide/blob/main/accessibility/labs/L04-form-error-announcement.md)
13. [Judicious Aria](https://github.com/benstrumeyer/Study-Guide/blob/main/accessibility/lessons/L05-judicious-aria.md)
14. [Widget Keyboard Patterns](https://github.com/benstrumeyer/Study-Guide/blob/main/accessibility/labs/L05-widget-keyboard-patterns.md)
15. [Accessible Forms Errors](https://github.com/benstrumeyer/Study-Guide/blob/main/accessibility/lessons/L06-accessible-forms-errors.md)
16. [Screen Reader Testing](https://github.com/benstrumeyer/Study-Guide/blob/main/accessibility/labs/L06-screen-reader-testing.md)
17. [Focus Management Widgets](https://github.com/benstrumeyer/Study-Guide/blob/main/accessibility/lessons/L07-focus-management-widgets.md)
18. [Accessible Combobox](https://github.com/benstrumeyer/Study-Guide/blob/main/accessibility/labs/L07-accessible-combobox.md)
19. [Screen Reader Testing](https://github.com/benstrumeyer/Study-Guide/blob/main/accessibility/lessons/L08-screen-reader-testing.md)
20. [At Ecosystem Dialog](https://github.com/benstrumeyer/Study-Guide/blob/main/accessibility/labs/L08-at-ecosystem-dialog.md)
21. [Motion Preferences Cross At](https://github.com/benstrumeyer/Study-Guide/blob/main/accessibility/lessons/L09-motion-preferences-cross-at.md)
22. [A11y Ci Gate](https://github.com/benstrumeyer/Study-Guide/blob/main/accessibility/labs/L09-a11y-ci-gate.md)
23. [Governed Accessibility System](https://github.com/benstrumeyer/Study-Guide/blob/main/accessibility/lessons/L10-governed-accessibility-system.md)
24. [Governed Design System](https://github.com/benstrumeyer/Study-Guide/blob/main/accessibility/labs/L10-governed-design-system.md)
25. [Debug](https://github.com/benstrumeyer/Study-Guide/blob/main/accessibility/debug.md)
26. [Tools](https://github.com/benstrumeyer/Study-Guide/blob/main/accessibility/tools.md)
27. [Dictionary](https://github.com/benstrumeyer/Study-Guide/blob/main/accessibility/dictionary.md)


Part 1. Index.

Accessibility (a11y) by Design, Building Interfaces Everyone Can Operate, Designed In Not Bolted On.
A 10 rung climb from the accessibility tree and semantic HTML to governing accessibility across a whole product, the design discipline of building interfaces everyone can operate, designed in, not retrofitted after a complaint.

Map.
Rubric (rate yourself 1 10)
Concepts ladder (the route up)
Dictionary (every term)

Lessons.
L01: the accessibility tree and semantic html
L02: pour and the standard
L03: keyboard operability and focus order
L04: accessible names, color, and contrast
L05: judicious aria and the five rules
L06: accessible forms and error messaging
L07: focus management and composite widgets
L08: screen reader experience and testing with at
L09: motion, preferences, and robust cross at design
L10: accessibility as a governed system


Part 2. Rubric.

Accessibility (a11y) by Design, Building Interfaces Everyone Can Operate, Designed In Not Bolted On.

Self Assessment Rubric (1, 10).

Rate yourself by what you can produce on demand, in front of a real component and a real screen reader, not by whether you've "heard of WCAG" or once added an. Accessibility is a design and engineering discipline, not a checkbox you tick at the end: it is the difference between an interface that quietly excludes a chunk of its users (and exposes its owner to real legal and reputational risk) and one that works for keyboard only users, screen reader users, low vision users, color blind users, and people who get motion sick, without anyone having to ask. Each level below is a set of observable moves you can make and defend. Be honest. If you inflate your score you will keep shipping soup that looks fine on your machine and is unusable the moment someone unplugs the mouse, which is exactly the trap this ladder is built to get you out of.


Part 3. Concepts.

Accessibility (a11y) by Design, Building Interfaces Everyone Can Operate, Designed In Not Bolted On.

A guided ladder from the browser's accessibility machinery to governing accessibility across a whole product. Each rung names a concept cluster, orients you, and gives a concrete handle, a small deliverable that forces the thinking. Work them in order; the later rungs lean hard on the earlier ones (you cannot manage focus in a dialog at Rung 7 until semantic HTML at Rung 1 and keyboard order at Rung 3 are reflexes). The throughline: an interface is something a human operates, and a huge range of humans operate it without seeing your pixels or touching your mouse, through a screen reader, a keyboard, magnification, or just different eyes. Accessibility is the discipline of designing for that range up front rather than retrofitting it after a complaint. This is the design craft, distinct from any one auditing tool: tools find a fraction of the problems; the thinking on this ladder finds the rest.

Rung 1, Beginner The Accessibility Tree and Semantic HTML.

Cluster: The second tree your markup builds

Before any ARIA, before any framework, there is the document, and from it the browser builds two structures: the DOM you already know, and a parallel accessibility tree that assistive technology actually consumes. Every node in that tree has, at most, a role (what kind of thing it is), a name (what it's called), a state/value, and a place in the structure. Native semantic elements populate this tree correctly for free: arrives as a focusable "button" that fires on Enter and Space, as a "link," as a level 2 heading the user can jump to, / as landmarks, as the name of its input. A arrives as generic, present but meaningless, not focusable, announcing nothing.

This is why semantic HTML is the foundation of the entire ladder and not a style preference. When you build a control out of, you have handed assistive tech an empty floor plan: no role to announce, no name, no keyboard activation, no place in the tab order. You then have to rebuild all of that by hand with ARIA and JavaScript, more work, more bugs, to limp back to what gave you for free. The skill at this rung is reflexively reaching for the right element and being able to read the accessibility tree (in DevTools) to verify what you actually produced.

Same markup effort, two different accessibility tree outcomes, one built by hand, one given for free.

Handle: Take a page built from s and onclick handlers (a fake button, a fake heading, an unlabelled input, an alt less image). Open the browser's accessibility tree inspector, and for each element write what its role/name/state is now versus what it would be if built from the correct native element, and rebuild it correctly.

Rung 2, Beginner POUR and the Standard.

Cluster: What "accessible" concretely means

"Make it accessible" is uselessly vague until you have a model of what accessibility is. The model is POUR: content must be Perceivable (you can take it in, text alternatives for images, captions, sufficient contrast), Operable (you can drive it, keyboard, enough time, no seizure triggers), Understandable (you can make sense of it, readable, predictable, helpful with errors), and Robust (it survives across browsers and assistive tech, valid, name/role/value exposed). WCAG turns these four principles into a list of testable success criteria, each graded A, AA, or AAA, where AA is the level most laws, contracts, and procurement processes require.

The point of this rung is to stop treating accessibility as taste and start treating it as a standard with concrete, checkable requirements that map to real human needs. You should be able to take a vague worry ("is this okay for blind users?") and locate it: that's a Perceivable text alternative question, here is the success criterion, here is what it requires, here is who it protects. You don't yet need to architect against the whole standard, you need the map, so every later rung has somewhere to hang.

Handle: Pick one screen of a real product. For each POUR principle, write one concrete, observable requirement it must meet and name the kind of user it serves (e.g., Perceivable becomes "every informative image has a text alternative becomes blind and low vision users"). Then look up the matching WCAG success criterion and note its level (A/AA/AAA).

Rung 3, Novice Keyboard Operability and Focus Order.

Cluster: Driving the whole interface without a mouse

A huge population never touches a mouse: screen reader users, people with motor disabilities, power users, anyone on a broken trackpad. For all of them, the tab order is the spine of the interface. The discipline: every interactive control is reachable by Tab and operable by keyboard (Enter/Space for buttons, arrows where appropriate), the order matches the visual reading order, and there is always a visible focus indicator so the user can see where they are. The most common own goal in all of frontend is with nothing put back, it blinds keyboard users instantly.

The mechanics worth internalizing: native interactive elements are in the tab order automatically; adds a non interactive element to the natural order (use sparingly, and it's a smell if you needed it); makes something focusable by script but not by Tab (essential later for focus management); and any positive tabindex is almost always a bug because it fights the DOM order and creates an unmaintainable mess. You also learn the failure shapes: keyboard dead ends (focus gets somewhere it can't leave), reachable but not operable controls, and focus that vanishes off screen.

Handle: Unplug your mouse (or commit to not using it) and complete a real primary flow in something you built, Tab, Shift+Tab, Enter, Space, arrows only. Write down every place you got stuck, lost the focus ring, or couldn't activate a control, and fix each: restore a visible focus style, correct the DOM/tab order, and remove any positive tabindex.

Rung 4, Novice Accessible Names, Color, and Contrast.

Cluster: Naming things, and not relying on sight

Two perceivability essentials sit here. First, the accessible name: every control must announce what it is, and the platform computes that name from a defined precedence (visible text content, then, then, then, with title as a weak last resort). An icon only button with no text needs an; an input needs a real label. The failure mode is the control that announces just "button", a user has no idea what it does. You learn to verify the computed name, not assume it.

The platform stops at the first source it finds, so a missing label further up the chain silently falls through to nothing.

Second, color and contrast. Text and meaningful UI must meet a contrast ratio against their background so low vision users can read them, a measurable threshold, not an eyeball judgment. And the rule that catches nearly everyone: never use color alone to convey information. A field error shown only by a red border is invisible to color blind users and to anyone who can't perceive the color difference; the robust pattern is red and an icon and text. The same applies to status dots, chart series, "required" markers, and links distinguished from body text only by hue. Color is a reinforcing channel, never the sole one.

Handle: Audit one component for both. List every control and its computed accessible name (fix any that are empty or unhelpful). Then find every place meaning rides on color alone and add a redundant cue (icon, text, shape, underline), and check each text/UI color pairing against the required contrast ratio.

Rung 5, Intermediate Judicious ARIA and the Five Rules.

Cluster: The supplement that's dangerous when overused

ARIA (Accessible Rich Internet Applications) lets you add roles, states, and properties to the accessibility tree where native semantics fall short. It is necessary for things HTML can't express (a tablist, a live announcement, marking an element ). It is also the single biggest source of self inflicted accessibility bugs, because ARIA only changes what's announced, it changes no behavior. Putting on a makes a screen reader say "button" while the thing remains unfocusable and dead to the keyboard. The governing wisdom is the five rules of ARIA, the first of which is: don't use ARIA if a native element will do; and the blunt corollary, no ARIA is better than bad ARIA.

The competence here is knowing the toolkit and its discipline: / / for naming and describing; state attributes (, ) that you must keep in sync with reality; live regions (/) for announcing changes that happen without focus moving; and to hide redundant or decorative noise. The mental model: adding a role is a promise to also supply the keyboard behavior and the state management that role implies. Break the promise and you've made things worse than a plain.

Adding the role is the easy half of the promise, the keyboard behavior and synced state are the half that's usually skipped.

Handle: Take an over ARIA'd component (e.g., a with no keyboard handling, or redundant roles on native elements). For each ARIA attribute, decide: delete it in favor of a native element, or keep it and complete the contract it promised (focusability, keyboard handler, synced state). Document the before/after announcement.

Rung 6, Intermediate Accessible Forms and Error Messaging.

Cluster: Letting everyone complete, and recover

Forms are where accessibility most directly decides whether someone can do the thing they came to do: sign up, pay, apply. The structural requirements build on every rung so far: every field has a programmatically associated label; related fields are grouped with /; instructions and format hints are tied to the field with rather than floating nearby where AT won't connect them; and a field's purpose is programmatically determinable so it can be autofilled. The input's type matters too, the right type/inputmode gives the right keyboard and the right semantics.

The harder, more skipped half is error handling and recovery. A silent red outline is a non event to a screen reader user. The robust pattern: mark the field, associate the specific error message with the field via, surface a summary the user can jump from, and manage focus or announcement so the user learns what went wrong and where without hunting. You reason about strategy tradeoffs, validate on blur vs on submit, inline vs summary, how a live region announces an async failure, because the goal is not "the form rejected bad input" but "the user could fix it."

Handle: Build (or fix) a small form with at least one grouped set of fields and real validation. Make every field labelled and described; on failed submit, associate each error with its field, set, and ensure a screen reader user is told what failed and is taken to (or pointed at) the first error. Write down which validation timing strategy you chose and why.

Rung 7, Advanced Focus Management and Composite Widgets.

Cluster: Building what the platform didn't give you

Sooner or later you must build interaction the platform has no element for: a modal dialog, a menu, a set of tabs, a combobox, a tree, a disclosure. These composite widgets are where accessibility gets genuinely hard, because you are now responsible for everything the platform used to do, and the central new responsibility is focus management. When a dialog opens, focus must move into it; focus must be trapped inside while it's open (Tab cycles within, Escape closes); and on close, focus must return to the trigger that opened it, or the user is dumped at the top of the page, lost.

Skip the last step and the user isn't returned anywhere, they're dumped at the top of the page.

You don't invent these behaviors, they're documented in the WAI ARIA Authoring Practices as named patterns, each specifying the expected roles, states, and keystrokes. You learn the recurring techniques: arrow key navigation within a widget (a menu or tablist is one Tab stop, with arrows moving inside), implemented via either roving tabindex (move to the active item) or (focus stays on the container, a pointer attribute names the active child); keeping // truthful; and the open/trap/return focus lifecycle. The competence is taking a mouse only custom widget and making it match what assistive tech expects keystroke for keystroke.

Handle: Build a modal dialog and one menu or tablist following the relevant ARIA Authoring Practices pattern. For the dialog: move focus in on open, trap Tab inside, close on Escape, and return focus to the trigger on close. For the menu/tablist: make it a single tab stop with arrow key navigation (state which of roving tabindex or aria activedescendant you used and why) and correct roles/states.

Rung 8, Advanced Screen Reader Experience and Testing With AT.

Cluster: Hearing your own interface

Up to here you've built correctly; now you verify it the only way that counts, by using assistive technology to experience the result. Automated tools (axe, Lighthouse) catch perhaps a third of issues: they find a missing label or a contrast failure, but they cannot tell you whether the reading order makes sense, whether a name is meaningful, whether an announcement fired at a useful moment, or whether the flow is actually pleasant by ear. Only a human driving a screen reader can. So you learn to drive one: NVDA or JAWS with Chrome/Firefox on Windows, VoiceOver with Safari on macOS, using the rotor/elements list, heading and landmark shortcuts, and Tab.

The conceptual content is the gap between "passes" and "works." You learn browse/virtual mode vs focus/forms mode (why a screen reader sometimes intercepts your keystrokes and sometimes passes them through), why announcement timing and verbosity make or break a flow, how live region politeness (polite queues, assertive interrupts) actually lands on the ear, and where tools are structurally blind. The deliverable mindset is a manual AT test plan: the specific things a person must verify by listening, alongside what you've delegated to automation.

Handle: Drive a real flow you built with an actual screen reader, narrating aloud what it announces at each step. Capture three things tooling did not catch (e.g., an unhelpful name, an out of order read, an announcement that never fired). Then write a short manual AT test plan for that flow: the listen and verify steps a reviewer should run before ship.

Rung 9, Expert Motion, Preferences, and Robust Cross AT Design.

Cluster: The long tail of human variation and the messy AT matrix

Two expert realities live here. First, user preferences and the long tail: large animations can trigger nausea, dizziness, or migraines in people with vestibular disorders, so you honor and treat motion as enhancement, never as the only signal that something happened. You respect, reduced transparency, OS text size and zoom up to the reflow point (content must remain usable, no horizontal scrolling or clipping, when magnified), and you remember touch/mobile AT (TalkBack, VoiceOver on iOS), minimum target sizes, and gesture alternatives.

Second, the interoperability matrix. Screen readers, browsers, and operating systems combine into many pairings (JAWS+Chrome, NVDA+Firefox, VoiceOver+Safari, TalkBack+Chrome), and ARIA support and behavior vary across them. "Valid per the WCAG/ARIA spec" is not the same as "works in the combinations your users actually run." The expert skill is making robust, gracefully degrading choices, knowing when to follow the spec versus what ships working across the matrix, preferring native semantics precisely because they're the most reliably supported, and testing against the pairings that matter rather than assuming one engine speaks for all.

Handle: Take one motion heavy or zoom fragile interface. Add a path that removes or tames the motion without losing the information it conveyed, and verify the layout reflows usably at the required zoom. Then pick one ARIA driven widget and note a specific cross AT/browser support concern for it, and the more robust alternative or fallback you'd choose.

Rung 10, Master Accessibility as a Governed System.

Cluster: Making accessible the default, not the heroic

The capstone composes everything below into an organizational system, because relying on individual engineers to remember nine rungs of discipline on every PR does not scale, and is how products regress. Mastery is engineering the pit of success: accessibility baked into an accessible by default design system and component library (governed, documented, tested patterns so a developer using gets focus management and ARIA for free), automated checks wired into CI as a gate (linters, axe core in unit and end to end tests), while being clear eyed that automation catches only a minority of issues, so you also institutionalize the human practices: manual AT testing in the definition of done, accessibility acceptance criteria on stories, design reviews that include contrast and keyboard from the first mock, and a real escalation path for user reported barriers.

The master also owns the outward facing and strategic side: running an audit of an existing product, producing a prioritized remediation plan (often documented as a VPAT/ACR), and defending the business and legal case, accessibility is a legal requirement in many markets, a procurement gate in enterprise and government sales, and a quality signal, to skeptical stakeholders without retreating to "it's the right thing to do." The goal state is an organization where shipping inaccessible UI is harder than shipping accessible UI.

Handle: For a real product or team, write a one page accessibility governance sketch: which patterns live (accessibly) in the design system, what automated checks gate CI and what they can't catch, the human steps in the definition of done, and how user reported barriers get triaged. Then audit one existing flow and produce a short prioritized remediation list (issue, who it affects, WCAG criterion, severity, fix).


Part 4. High Level Lesson.

Accessibility (a11y) by Design, Building Interfaces Everyone Can Operate.

Accessibility is the discipline of building interfaces that work for the full range of humans who might use them, screen reader users, keyboard only users, low vision and color blind users, people with vestibular disorders, people on old phones with cracked screens, designed in from the start, not retrofitted after a complaint. This is a 10 level climb from the raw mechanics of how browsers expose meaning to assistive technology, up to running accessibility as a governed organizational system. By the end you will be able to: read and audit the accessibility tree; build fully keyboard operable interfaces; name every control correctly and never rely on color alone; use ARIA sparingly and correctly; build accessible forms with real error recovery; construct custom widgets (dialogs, menus, comboboxes) with correct focus management; test with real screen readers instead of just automated tools; design for motion sensitivity, zoom, and the messy cross AT ecosystem; and finally, make accessibility the organizational default rather than a heroic individual act.

Each level builds on the ones below it, you cannot manage focus in a custom dialog (Level 7) until keyboard order (Level 3) and semantic HTML (Level 1) are reflexes. Tools (axe, Lighthouse) only ever catch a fraction of real problems; the thinking in this lesson finds the rest.

How to use this lesson.

Read it top to bottom once, then use it as a reference during voice Q&A, ask "explain the five rules of ARIA again" or "walk me through the modal focus lifecycle" and dig into any level. Every concept named in the level map below is explained in that level's Teaching section, nothing is dropped, just compressed for a single sitting.

The 10 Level Map.

Level 1, The Accessibility Tree and Semantic HTML.

Capability: You reach for the right native element first and can read the accessibility tree in DevTools to verify what you actually produced.

Cluster: the accessibility tree (AX tree), DOM, role, accessible name, state/value, structure/position, semantic HTML, landmarks, heading hierarchy, generic role, alt text, decorative vs informative images, text alternative, assistive technology (AT), screen reader.

Teaching.

Every HTML document you write produces two trees. The DOM is the tree you already know, what JavaScript touches, what CSS styles, what DevTools' Elements panel shows. In parallel, the browser derives a second, filtered structure called the accessibility tree (AX tree): a role enriched, name computed structure exposed to the OS's accessibility APIs (UI Automation on Windows, the Accessibility API on macOS/iOS). Screen readers and other assistive technology (AT) consume only the AX tree, never the pixels, never raw HTML. These two trees can diverge wildly: elaborate, beautifully styled DOM can produce an empty AX tree, and vice versa.

Every node in the AX tree carries four things: role (what kind of thing it is, button, link, heading, textbox, checkbox, or generic for a meaningless /); accessible name (what it's called, computed from text content, etc.); state/value (checked, expanded, disabled, current slider value, live properties); and structure/position (heading level, list position, landmark membership).

Native HTML elements populate all four for free. gets role button, a name from its text, keyboard activation on Enter and Space, and a spot in tab order, zero extra code. gets role link and Enter activation., produce a navigable heading hierarchy that screen reader users jump through like a table of contents. Landmarks (, a labelled ) let users jump between page regions the way a sighted user visually scans layout. programmatically names its input.

A gives you the generic role, nothing. No name, no state, not in tab order, unannounced. Building a fake button from means manually re adding: a role, for focusability, keydown handlers for both Enter and Space, a name source, and a disabled state, five or six extra steps, each an opportunity for a bug, just to claw back to parity with what gives away free. This is a concrete engineering cost argument, not a style preference.

alt text is the one thing native cannot infer on its own, because the browser can't know what a picture depicts. The rule: if removing the image would lose information, it's informative, write meaningful alt text describing purpose/content. If it's pure decoration, use (empty string, not a missing attribute) so the AX tree skips the node entirely, this is the decorative vs informative image distinction. alt, and label derived names are all forms of text alternative, any textual substitute for non text content.

To verify any of this, open DevTools: Chrome/Edge's Elements panel has an Accessibility tab (enable "full page accessibility tree" to see the whole structure); Firefox has a dedicated Accessibility panel with a picker. Check role, name, state, and structure for every interactive/informational element, this thirty second habit is the whole skill of Level 1. "It looks like a button" is not accessible; "the AX tree says role=button, name=Save" is.

Prove it: Take a div soup page (fake button, fake heading, unlabelled input, alt less image). Open the AX tree inspector; for each element record its current role/name/state versus what it would be with the correct native element, then rebuild it correctly and re verify.

Level 2, POUR and the Standard.

Capability: You can name what "accessible" concretely means and read a WCAG success criterion for what it requires and who it protects.

Cluster: POUR (Perceivable, Operable, Understandable, Robust), WCAG, success criterion, conformance level (A/AA/AAA), programmatically determinable, captions/transcripts.

Teaching.

"Make it accessible" is useless without a taxonomy, like being told to "make it safe" with no building code. POUR is that taxonomy, and WCAG (Web Content Accessibility Guidelines, published by the W3C) is the building code: principles becomes guidelines becomes success criteria (testable pass/fail statements) becomes conformance levels.

Perceivable, users can receive the information through some available sense: text alternatives for images, captions/transcripts for audio visual media, sufficient contrast, information not conveyed by color alone. Protects blind/low vision users, Deaf/hard of hearing users, colorblind users, and situational cases (bright sunlight, noisy rooms).

Operable, users can drive the interface: full keyboard access, enough time to complete tasks, no seizure triggering flashing, navigation aids (skip links, headings, landmarks). Protects motor disability users, switch/voice control users, and, since screen readers route through the keyboard, most AT users generally. This is the most commonly failed principle and the most directly testable.

Understandable, content and operation make sense: readable language, predictable behavior, and (critically, and commonly skipped) real error recovery, not just "the form rejected your input" but "here's what's wrong and how to fix it." Protects cognitive disability users, non fluent readers, and honestly everyone under stress.

Robust, the interface survives across the diversity of browsers and AT, now and as they evolve, primarily through valid HTML and correct ARIA. Something can be visually perceivable but not programmatically determinable, a div built dropdown looks right on screen but is a wall of static text to a screen reader. Robust is what makes information actually reach AT, not just sighted eyes.

WCAG's hierarchy: Principles (POUR, four, too broad to test) becomes Guidelines (goals, still not directly testable) becomes Success criteria (the actual testable unit, "does this pass or fail?") becomes Conformance level: A is the minimum floor (failing it locks users out entirely); AA is the practical, legally referenced target (includes all of A), this is what "WCAG AA compliant" means; AAA is aspirational, sometimes literally impossible for whole page types, pursued selectively. WCAG 2.2 is the current normative version, adding focus visibility, authentication, and target size criteria on top of 2.0/2.1; WCAG 3.0 is in development with a different scoring model but isn't normative yet, treat any specific claim about it as provisional.

Read any success criterion in three passes: paraphrase it in plain English, name specifically who it protects, and decide how you'd test it (automatable? manual inspection? real AT?). Automated tools like axe/Lighthouse catch roughly a third to forty percent of issues by most estimates, a real but partial slice. WCAG conformance is a floor, not a ceiling, passing is the start of design work, not the end, especially for Understandable, which is about quality of experience more than binary checks.

Prove it: Pick one real screen. For each POUR principle, write one concrete observable requirement, name the specific user it protects, and look up the matching WCAG success criterion and its level.

Level 3, Keyboard Operability and Focus Order.

Capability: You can operate any interface you build with keyboard alone, and fix one that you can't.

Cluster: tab order, focus indicator, focus visible, tabindex (0 / 1 / positive), reading order, skip link, keyboard dead end, keyboard operability, roving tabindex (preview).

Teaching.

For a huge population, screen reader users, motor disability users, power users, anyone with a dead trackpad, the tab order is the interface. Keyboard operability is three things that must all hold at once: reachability (Tab reaches every control in a sensible sequence), operability (the focused control responds to the expected key, Enter/Space for buttons, arrows for radio groups), and visible focus (you can always see where you are). WCAG covers this under Operable: SC 2.1.1 Keyboard (A), 2.1.2 No Keyboard Trap (A), 2.4.3 Focus Order (A), 2.4.7 Focus Visible (AA).

The browser builds tab order by walking the DOM in document order, collecting elements that are focusable by default, only. Everything else (, ) is excluded unless you add it. This means DOM order drives tab order, period, CSS visual position is irrelevant to Tab.

tabindex has three meaningful states. Absent = native rules apply. adds a non natively focusable element to the tab sequence at its DOM position, a smell that usually means you should have used a native element instead. makes something focusable only via in JavaScript, removed from natural Tab flow, essential later for focus management (moving focus into a dialog, into an error summary). Any positive tabindex (, ) is a bug: the browser visits all positive tabindex elements first, in ascending numeric order, before starting the natural DOM order pass, tearing a hole in reading order. Positive tabindex is almost always a failed attempt to patch a reading order mismatch; the real fix is reordering the DOM to match the visual order (careful with CSS order/flex direction/grid template areas, which can silently create exactly this mismatch).

The single most common keyboard failure on the web is with nothing put back, it blinds keyboard users to their own position, like turning off every light in the building. The modern fix uses instead of, it shows a ring for keyboard navigation but suppresses the (visually noisy) ring on mouse clicks, e.g. Never remove outline without a visible, sufficiently contrasted (3:1 per SC 2.4.11) replacement.

A skip link is the first focusable element on the page, visually hidden until focused, letting keyboard users jump past repeated navigation straight to (required by SC 2.4.1 Bypass Blocks). Implementation needs on the target so it can actually receive programmatic focus.

Three named failure shapes to hunt for: the keyboard dead end (focus enters something and can't Tab out, distinct from an intentional modal focus trap, which must have a documented Escape); reachable but not operable (focus lands, but Enter/Space do nothing, usually a with no keydown handler); and focus that vanishes (an element with focus is removed from the DOM, e.g. after form submit, and focus falls to or nowhere, or lands somewhere invisible/off screen). All three require deliberate fixes: replace divs with buttons, remove positive tabindex, and explicitly move focus after DOM changes.

Prove it: Unplug the mouse and complete a real flow using only Tab/Shift+Tab/Enter/Space/arrows. Log every place you got stuck or lost the focus ring, and fix each: restore a visible focus style, correct DOM order, remove positive tabindex.

Level 4, Accessible Names, Color, and Contrast.

Capability: Every control announces what it is and why; color never carries meaning alone.

Cluster: accessible name computation (precedence chain), accessible description, contrast ratio, color is not alone, non text contrast, forced colors/High Contrast mode.

Teaching.

A control with a role but no name is a phone menu with unlabeled buttons, you know something is pressable, not what it does. The browser computes the accessible name via a strict precedence chain, first non empty source wins: (1) (points at other elements' text by ID, highest priority, keeps the name in sync with visible text); (2) (a literal invisible string, use only when there's genuinely no visible text to reference, since it can diverge from what sighted users and voice control users see); (3) native association (the right tool for form fields, bonus: clicking the label focuses the input); (4) visible text content, or alt for image buttons; (5) title, a weak last resort, inconsistently announced and invisible on touch/keyboard. Critically: an empty reference suppresses the entire fallback chain, it doesn't skip to.

The accessible description (via, pointing at other elements by ID) is a supplementary companion announced after the name, hints, constraints, errors. Never substitute it for a name.

Common name failures: icon only buttons with empty names (fix: or a visually hidden text span); unlabeled inputs (screen reader says "edit text", fix: real ); vague link text like "click here"/"read more" (meaningless out of context in a screen reader's link list, write destination describing text); placeholder as label (vanishes on typing, low contrast, unreliable as a name source, never a substitute for ).

Contrast ratio is a measured luminance difference, 1:1 (none) to 21:1 (black/white), never eyeballed. Normal text needs 4.5:1 at AA; large text (≈18pt, or 14pt bold) needs 3:1; non text contrast (borders, icons, focus rings that convey information) also needs 3:1 at AA. Disabled state contrast is often exempted, but use judgment, invisible looking disabled controls waste users' time hunting for something they can't perceive.

Color is not alone (WCAG's "color is not alone" principle, SC 1.4.1): meaning must never ride on color as the sole channel. A red only error border is invisible to the 1 in 12 men with red green color deficiency, to low vision users, and to anyone in forced colors/High Contrast mode (an OS override that strips author colors to a small system palette, background image icons often vanish here entirely). The fix pattern is always: color plus icon plus text, three redundant cues, color reinforcing rather than carrying. Applies identically to status dots (add a text label), charts (add direct labels/patterns), links in body text (keep the underline, don't rely on color alone to signal "linkness"), and required field asterisks (pair with a "(required)" legend).

Prove it: Audit one component: list every control's computed accessible name (fix empty/unhelpful ones); find every color only signal and add a redundant cue; check every text/UI color pairing against its contrast threshold.

Level 5, Judicious ARIA and the Five Rules.

Capability: You use ARIA correctly, which mostly means using it rarely, and you complete every contract a role implies.

Cluster: ARIA, five rules of ARIA, roles/states/properties, aria label/aria labelledby/aria describedby, aria expanded/aria checked/aria selected, live regions (aria live, aria atomic), aria hidden, role="presentation"/"none".

Teaching.

ARIA is a purely semantic layer, an attribute vocabulary that edits what's announced in the AX tree. It attaches no behavior: no focusability, no keyboard handling, no event listeners. on a makes a screen reader say "button" while the div stays completely dead to Enter/Space and Tab. This is why the guiding metaphor matters: ARIA is a narrator describing a stage, not a stagehand operating the props, announcing a button that doesn't work is worse than saying nothing, because the user now expects behavior that isn't there.

The five rules of ARIA, the W3C's distilled wisdom: (1) prefer a native HTML element over ARIA whenever one expresses the needed semantics, this subsumes everything else; (2) don't change native semantics unless you truly have no choice, on a strips its implicit meaning and is usually destructive; (3) all interactive ARIA controls must be keyboard operable, choosing an interactive role is a promise to also supply focusability and the matching keystrokes; (4) never put / or on a focusable element, a screen reader user tabbing to a "ghost" gets silence and is stranded; (5) every interactive element needs an accessible name.

The blunt corollary: no ARIA beats bad ARIA. A plain unstyled is ignored and misleads no one. A with no keyboard handling actively lies to the user. Before adding any ARIA attribute, ask whether you can maintain its full contract, if not, a plain element is genuinely better.

ARIA divides into three categories with different maintenance burdens. Roles (, ) are mostly static and each implies a full behavioral contract from the WAI ARIA Authoring Practices, choosing a role means committing to its keyboard pattern (Level 7 goes deep here). States (, ) are dynamic and must update synchronously the instant the visible UI changes, a stale on a visibly open panel is one of the most common production ARIA bugs. Properties (, ) describe relationships and are mostly static; their main failure mode is referencing IDs that don't exist.

Live regions announce dynamic content changes without focus moving. queues the announcement until the user pauses, right for the vast majority of updates (status text, result counts). interrupts immediately, reserve it for genuinely urgent, time critical messages; overuse creates noise users learn to tune out. announces the whole region on any change rather than just the changed fragment, important when a partial announcement (just "3") would be meaningless without context ("3 items in cart"). The single most common live region bug: the region must already exist in the DOM, marked, before content is injected, creating the container and its content in the same operation means many screen readers never register it as live and never announce it.

removes an element and its whole subtree from the AX tree, legitimately useful for decorative icons and redundant boilerplate, but never on anything focusable (rule 4 again), and remember children inherit the hidden state even if they remain focusable in the DOM.

Roles warranting special caution: switches AT out of normal reading/browse mode into one where all keystrokes pass straight through, appropriate for genuinely app like widgets (a spreadsheet, a rich text editor) and almost never for ordinary content; misapplying it strips users of their normal navigation commands.

Prove it: Take an over ARIA'd component. For each attribute, decide: delete it in favor of a native element, or keep it and complete the contract (focusability, keyboard handler, synced state). Document the before/after announcement.

Level 6, Accessible Forms and Error Messaging.

Capability: Everyone can complete a form and recover from mistakes, not just the happy path.

Cluster: label (for/id, wrapping), fieldset/legend, aria describedby for hints, type/inputmode/autocomplete, required + programmatically determinable purpose, aria invalid, error summary, validation timing.

Teaching.

Forms directly gate whether users accomplish the reason they came: sign up, pay, apply. A silent red outline on failed validation is paint to a screen reader, the AX tree doesn't broadcast color, so without deliberate work the screen reader user hears nothing at all.

Every field needs a programmatically associated label, the for/id pair or wrapping association, both giving the input its accessible name and (bonus) making the label text part of the click target. Placeholder is never a label, it disappears the instant typing starts, fails contrast by default, and has no durable programmatic association; use it only for supplementary example text alongside a real visible label.

fieldset/legend groups related fields (a radio set, a checkbox set, a compound address) so the group's context is announced with each item, without it, a screen reader lands on a radio and announces "Email, radio button, 1 of 3" with no idea what the question was. Never replace with a styled just to remove its default border, strip the border with CSS, keep the element.

Instructions and hints attach via pointing at a visible (never ) hint paragraph, floating instructions with no explicit association are invisible to AT no matter how close they sit visually.

Input semantics matter beyond validation: // shape the mobile keyboard and native validation; inputmode fine tunes the keyboard without changing semantics (e.g. on a postal code field, avoiding 's odd stepper/leading zero behavior); autocomplete tokens (email, etc.) make a field's programmatically determinable purpose explicit, required at AA under SC 1.3.5, and meaningfully reduce cognitive/motor load via browser autofill. Required fields need both the required attribute (announced by AT) and visible text, never a red asterisk alone.

Error handling is the hard, most skipped half, and it has four cooperating parts: (1) on the failing field, cleared the moment it's corrected, never leave it stale on a now valid field; (2) the error message associated via, appended alongside any existing hint id, so the field announces label becomes invalid becomes hint becomes error; (3) an error summary, a block (usually so it's programmatically focusable) at the top of the form listing every error as an in page link  to jump directly there, which receives immediately after a failed submit so the screen reader announces it right away, this is the primary discovery mechanism, more reliable than any live region; (4) don't double up an region announcing the same content as the focused summary, that produces double announcements; choose one mechanism.

Validation timing is a deliberate accessibility tradeoff: on submit is the safest default, no interruption, one clear moment to build the summary and move focus; on blur gives earlier feedback but must fire only after a field has been touched and left, never on first blur of an empty required field or mid typing; live/async validation (username availability) should use, debounced, never on every keystroke. A pragmatic default: on submit everywhere, on blur added selectively for tricky formats, async live regions only where a server check is unavoidable.

Prove it: Build or fix a small form with a grouped field set and real validation. Label and describe every field; on failed submit associate each error with its field, set, and ensure the screen reader user is told what failed and taken to (or pointed at) the first error. Note your validation timing choice and why.

Level 7, Focus Management and Composite Widgets.

Capability: You build interactions the platform has no native element for, dialogs, menus, tabs, comboboxes, with correct focus management from scratch.

Cluster: WAI ARIA Authoring Practices Guide (APG), modal dialog lifecycle (open/trap/close/return), inert, composite widget, roving tabindex vs aria activedescendant, aria expanded/aria selected/aria checked/aria current, aria modal/aria haspopup, combobox.

Teaching.

HTML gives you, full packages of role, name computation, keyboard behavior, focus movement. Beyond those, you're building composite widgets, modals, menus, tablists, comboboxes, trees, from s that donate zero behavior. This is where the gap between "took a one day course" and "senior accessibility engineer" is widest: it's not attribute memorization, it's owning the entire interaction contract.

The WAI ARIA Authoring Practices Guide (APG) is the closest thing to an authoritative spec for these patterns, for each named widget it defines the role tree, the full keystroke table, and the required state transitions. Screen reader users have internalized these conventions over years; deviating from them breaks their mental model. Always look up the pattern before inventing your own.

The modal dialog lifecycle has four non negotiable moments. Open: move programmatic focus into the dialog ( on the first focusable element, or the dialog container itself if content must be read first), never let the user discover it by Tabbing past everything else. Trap: while open, Tab/Shift+Tab must cycle only within the dialog's focusable elements, query the focusable set, and on Tab from last redirect to first, Shift+Tab from first redirect to last; without this, a screen reader user Tabs into the background page believing they're still inside the dialog. Close: Escape must close it, this convention is so deeply ingrained that breaking it traps users. Return: on close (however triggered), focus must return to whatever document.activeElement was before opening, save that reference before you open. Skipping return focus drops the user to, losing their place entirely.

Trapping Tab isn't sufficient on its own, a screen reader's browse/virtual mode can navigate the whole DOM via arrow keys and headings, bypassing Tab entirely. The fix is making the background genuinely inert: either on everything outside the dialog, or the modern single attribute tool, inert, which simultaneously removes descendants from tab order, from interaction, and from the AX tree. on the dialog is a hint to AT, not a substitute for actual inert/aria hidden, use both.

Composite widgets (tablist, menu, listbox, tree, toolbar) follow a different rule: the whole group is one Tab stop; arrow keys navigate within it. This mirrors desktop app conventions, without it, Tabbing through a ten tab tablist would take ten Tab presses. Two implementation techniques: roving tabindex, exactly one item holds at a time, all others; arrow keys move which item holds it and call on it, so DOM focus physically moves. This is the recommended default (tablists, menus, toolbars, trees) and works broadly across AT., DOM focus stays permanently on the container, which carries; the screen reader is responsible for announcing the referenced item, and you must separately drive the visible highlight since focus never visibly moves. Use this only where roving tabindex is impossible, chiefly the combobox, where the input itself must retain typing focus while arrows move through a popup listbox. Combobox is the notoriously hard case (spec has gone through multiple revisions, AT behavior varies), study the APG reference implementation or use a well tested library rather than building from scratch.

State truthfulness is the other half of the contract: on the trigger (true/false, synced with visibility, in the same event handler that toggles the panel, never lagging behind a CSS transition); on tabs/options, tracking roving focus, not just Tab/Enter; on custom checkbox/radio like elements; for "the current item in a set" (breadcrumb page, wizard step), distinct from, not interchangeable. Every ARIA state is a live announcement channel, the DOM update and the state update must happen atomically.

Concretely: a tablist role tree is containing buttons (, pointing to a panel) plus separate elements ( pointing back to their tab); Right/Left Arrow move between tabs (wrapping), Home/End jump to first/last. A menu is + on the trigger button, containing s; Down/Up Arrow navigate (wrapping), Escape closes and returns focus to the trigger, Tab closes the menu and moves to the next page element (it's one tab stop). A dialog is + + pointing at its heading.

Prove it: Build a modal dialog and one menu or tablist to the relevant APG pattern. For the dialog: move focus in on open, trap Tab inside, close on Escape, return focus to the trigger on close. For the menu/tablist: single tab stop with arrow key navigation (state which of roving tabindex/aria activedescendant you used and why) and correct roles/states.

Level 8, Screen Reader Experience and Testing With AT.

Capability: You test with real assistive technology and design the actual experience, not just conformance.

Cluster: the automation ceiling, NVDA/JAWS/VoiceOver/TalkBack, heading/landmark navigation, rotor/elements list, browse virtual mode vs focus/forms mode, live region timing/verbosity, manual AT test plan.

Teaching.

Automated tools (axe core, Lighthouse, eslint plugin jsx a11y) reason about individual DOM nodes at a snapshot, they reliably catch missing labels, contrast failures, invalid ARIA values. What they structurally cannot judge: whether a name is meaningful rather than merely present ("Graphic 47" passes a check but tells a user nothing); whether reading order (governed by DOM order) actually matches logical sequence when CSS repositions things visually; whether a live region announcement fires at a useful moment rather than too early, too late, or never; whether the whole flow makes sense by ear when experienced sequentially rather than skimmed visually; whether mode switch transitions happen correctly for a custom widget. Practitioner consensus puts automated coverage around a third of real issues, the rest requires driving actual AT and listening. This is the automation ceiling, and closing the gap is Level 8's entire subject.

The screen readers and their common pairings: NVDA (free, open source, Windows) pairs with Firefox/Chrome and has a large user base precisely because it's free, test this first if you can only test one Windows reader. JAWS (commercial, Windows, large enterprise/government base) has its own history of workarounds and doesn't always agree with NVDA on the same markup. VoiceOver (built into macOS/iOS/iPadOS) pairs with Safari; VoiceOver on iOS is the dominant reader for mobile blind users, and macOS/iOS VoiceOver differ subtly from each other despite the shared name. TalkBack (Android, gesture based, pairs with Chrome). Practical minimum: NVDA+Chrome on Windows, VoiceOver+Safari on macOS.

Real users don't read pages linearly, they skim with structural navigation, the same way sighted users visually scan. Heading navigation (H key in NVDA/JAWS) jumps heading to heading, this is why proper heading hierarchy from Level 1 has direct UX consequences, not just formal correctness. Landmark navigation (D key) jumps between page regions. The rotor (VoiceOver, VO+U) or Elements List (NVDA/JAWS, Insert/NVDA+F7) opens a structured list of headings, links, form fields, this is exactly why "click here" link text is a concrete usability failure: scanned out of context in a links list, it's meaningless.

The most confusing concept for developers who haven't used a screen reader: Windows readers have two modes. Browse/virtual mode is the default for reading, the screen reader intercepts most keystrokes for navigation (H = next heading, not the letter H). Focus/forms mode activates inside a text field or interactive widget, keystrokes pass through to the page (H types the letter H). This switch is automatic for native elements and breaks silently for custom widgets: a combobox listbox that never triggers the mode switch leaves arrow keys captured by browse mode instead of reaching the widget, and the user experiences total unresponsiveness with no error.

Live region behavior only reveals itself by ear: timing (an announcement firing before its context, or after the user has already moved on, is technically present and functionally useless); content ("Updated" vs "3 results found for 'blue jacket'", a judgment call automation can't make); accumulated announcements (rapid fire updates get queued, batched, or dropped); double announcements (focus movement and a live region both announcing the same thing). None of this shows up in a static DOM check.

The workflow: define the flow in writing before opening the screen reader; configure the environment (don't mute the speech, the speech is the test, not the visual highlight or log); skim with structure navigation first (H, D, rotor) to check the outline before driving the task; narrate aloud exactly what you hear at each step, like a test pilot calling out instrument readings, this narration is your record; pause and inspect the DOM/AX tree whenever something sounds wrong to separate a structural bug from a timing/meaning bug; repeat on a second AT pairing when possible, since some issues are pairing specific.

Prove it: Drive a real flow with an actual screen reader, narrating aloud. Capture three things tooling did not catch (an unhelpful name, an out of order read, an announcement that never fired). Write a short manual AT test plan: the listen and verify steps a reviewer should run before ship.

Level 9, Motion, Preferences, and Robust Cross AT Design.

Capability: You design for the long tail of human variation and the messy interoperability reality across AT/browser/OS combinations.

Cluster: vestibular disorders, prefers reduced motion, prefers contrast, forced colors mode, zoom/reflow, target size, gesture alternatives, mobile AT (TalkBack/VoiceOver iOS), the interoperability matrix, graceful degradation, progressive enhancement.

Teaching.

A spec valid interface can still fail real people, a concert hall that meets fire code but has 8 point programs and seizure triggering strobe lighting still fails its audience. Level 9 is about the long tail beyond what a checklist verifies.

Vestibular disorders (the inner ear balance system) cause genuine nausea, dizziness, or migraine when a large scale visual motion signal disagrees with the body's balance sense, parallax scroll, full viewport slide transitions, auto play video. This is neurological, not preference, and it can incapacitate someone for hours. The governing rule: motion must never be the sole signal that something happened, and non essential motion must be suppressible. Honor, an OS level setting you simply read via CSS media query  or matchMedia in JS (for JS driven animation libraries, since the CSS query alone doesn't stop requestAnimationFrame loops). "Motion by exception", writing the no motion case as default and adding motion only under, is often the more robust pattern. "Reduced" usually means tamed (a slow fade instead of a fast slide) rather than removed outright, as long as the conveyed information survives; a genuinely essential animation (demonstrating a physical process) may need a static/text alternative instead of just suppression.

Sibling OS preferences: (more/less), respect the user's explicit request rather than overriding it with something that looks nicer to you. /High Contrast mode overrides your entire palette with a small system palette, the thing that breaks most often is background images used to convey information, which get stripped entirely, leaving blank squares; fix with real, inline SVG with, or a media query fallback. Custom focus indicators built purely from + background color change often vanish here too., replace frosted glass overlays with opaque equivalents when requested.

Zoom and reflow: SC 1.4.4 requires text resizable to 200% without loss; SC 1.4.10 requires content to reflow, no horizontal scroll or clipping, at a 320px equivalent viewport (≈400% zoom on a 1280px screen). What breaks: fixed pixel width containers (use /ch/ instead); elements with fixed pixel offsets that don't reflow with text; fixed height containers with that clip growing text (use ). Two dimensional scrolling is acceptable for data tables/code blocks but not for ordinary page content. You test this by actually zooming to 200% then 400% and resizing to 320px wide, there's no substitute.

Mobile/touch AT, TalkBack and VoiceOver iOS are gesture based (swipe between elements, double tap to activate), reading the same AX tree as their desktop cousins but with a different interaction model. Gesture alternatives (SC 2.5.1): any multipoint or path based gesture (pinch rotate, multi finger swipe) needs a single pointer equivalent, because complex gestures conflict with AT's own gesture vocabulary. Target size (SC 2.5.8 AA, 24 no 24 CSS px minimum, commonly cited practical floor closer to 44 no 44 including invisible padding): small icon buttons designed for a precise mouse cursor are the most common mobile motor accessibility failure, spacing between adjacent small targets matters as much as their size.

The interoperability matrix: ARIA support is genuinely uneven across the real combinations users run, JAWS+Chrome, NVDA+Firefox/Chrome, VoiceOver+Safari (mac and iOS, which differ from each other), TalkBack+Chrome. "Valid per spec" is not "works in the pairings your users actually run," and any specific benchmark of what's broken where goes stale quickly as browsers and AT update, treat that shape of the problem as durable even as specifics shift. Design strategy for this reality: prefer native semantics first (decades of battle tested AT support beats any ARIA reconstruction); choose well supported APG patterns over cutting edge ones (a simple disclosure beats a fragile full menu pattern where either would work); treat new ARIA features as progressive enhancement, the core function must remain operable if the AT ignores the new attribute (this is graceful degradation applied to AT support); test the pairings your actual users run, not just the one you find easiest; and document known AT risk explicitly in your component library so institutional knowledge doesn't live in one engineer's head.

Prove it: Take one motion heavy or zoom fragile interface. Add a path that removes/tames motion without losing the information it conveyed, and verify reflow at the required zoom. Pick one ARIA driven widget, name a specific cross AT/browser support concern, and the more robust alternative or fallback you'd choose.

Level 10, Accessibility as a Governed System.

Capability: You make accessibility the default state of a whole organization, so engineers fall into the pit of success instead of having to be heroes every single PR.

Cluster: pit of success, design system/component library, CI accessibility gate (lint/component test/e2e layers), accessibility acceptance criteria, definition of done, a11y champions, accessibility audit, severity/prioritization, remediation plan, VPAT/ACR, the business and legal case.

Teaching.

Nine rungs of individual discipline don't scale: no engineer holds all of it in working memory under deadline pressure, and when something's missed there's typically no catch, a behavior focused test suite doesn't check ARIA, a visual mockup focused designer doesn't check keyboard flow. The result is the pattern every accessibility practitioner recognizes: a product that's fine at launch, then silently accumulates a11y debt until a legal notice or procurement block forces an expensive remediation sprint. Governance closes that loop, not by replacing competence, but by making competence the path of least resistance.

The pit of success: an accessible by default design system/component library is the single highest leverage move. A component that already implements the full APG role tree, roving focus/keyboard contract, correct / wiring, and tested focus trap and return behavior means a developer has to go out of their way to ship something inaccessible, they'd need to rebuild from bare divs to get it wrong. This requires upfront investment (each pattern reviewed against real screen readers, per Level 8) and ongoing governance (a11y review as a gate on every component PR; breaking accessibility treated as a breaking change; the component's a11y contract documented alongside its props).

Automation as the floor, not the ceiling, three CI layers, all blocking: lint ( at author time, catching missing alts, unlabeled controls, div click handlers, fastest feedback); component tests (axe core against rendered DOM in Jest/RTL/Vitest, catching computed style contrast and dangling ARIA ID references); e2e (axe via Playwright/Cypress against the fully integrated, post interaction page, catches things like a live region that never receives content). All three belong as blocking merge checks, they stop regression, they don't raise the bar. Reiterating Level 8's honesty: automation catches roughly a third to half of WCAG failures by most estimates; it cannot judge reading order sense, announcement timing, or whether a name is meaningful.

Human practices catch the rest, embedded in delivery rather than bolted on as an audit: manual AT testing in the definition of done for any story touching interactive UI (drive the flow with VoiceOver/NVDA, confirm task completion by keyboard+ear alone); accessibility acceptance criteria written as specific testable statements on the story ("modal traps focus and returns it to the trigger on close", not a vague "should be accessible"); design review that explicitly covers a11y (contrast of every pairing including placeholder/disabled text, keyboard/focus flow, error state path), catching a keyboard incompatible design at the Figma stage is far cheaper than after implementation; a11y champions embedded per team so knowledge doesn't bottleneck on one specialist; periodic full audits on a cadence (annually, or ahead of major releases) that catch what day to day practice misses.

An escalation path for user reported barriers matters because internal practices will still miss things disabled users encounter live: a published accessibility statement with a real contact channel, a triage queue with assigned ownership and severity driven SLAs, tracked to closure. Without this, reports fall into a void, legally and reputationally costly.

Auditing an existing product: scope to the key user flows that gate real value (signup/login, primary creation/search flow, critical settings, support path) rather than attempting everything at once. Combine three methods, automated scan, keyboard only walkthrough, and screen reader walkthrough, each catches failures the others miss. Map every finding to its WCAG criterion (this drives triage legibility and feeds the eventual conformance report) and rate severity by actual user impact: blocker (task impossible) major (possible with significant difficulty) minor (degraded but completable), severity times frequency gives rough priority.

Remediation planning: blockers first, then sequence by effort to impact, quick wins (a missing alt, an unlabeled button) land fast; structural fixes (rebuilding a combobox to the APG pattern, adding a focus trap) take longer. Crucially, fix the shared component once rather than seventeen page instances, the design system leverage argument again. Assign real ownership and timelines; track to verified closure (a finding marked "fixed" without AT re verification is worse than useless, false confidence).

VPAT/ACR (Voluntary Product Accessibility Template / Accessibility Conformance Report): a structured disclosure of conformance per success criterion (Supports / Partially Supports / Does Not Support / Not Applicable), required by many enterprise and government procurement processes. A credible ACR reflects an actual audit, claiming blanket "Supports" without real testing is conformance theater that collapses under buyer due diligence at the worst possible moment (deal death, late in the sales cycle). An honest ACR showing partial support with a remediation timeline is more credible, not less.

The business and legal case: accessibility is a legal requirement in many jurisdictions with sector dependent stringency (public sector/federally funded programs face the most, but enforcement trends have been rising broadly, verify current legal specifics for your jurisdiction rather than treating any cited figure as fixed). The durable argument bundles legal risk with things stakeholders already track: procurement gates (a missing/poor ACR is a lost, calculable deal); market size (disability, permanent, temporary, and situational, touches nearly everyone at some point); and quality signal (accessible products tend to have cleaner DOM, better SEO, better cross device robustness, since a11y debt and general frontend debt share root causes). Lead with dollar denominated arguments for cost focused stakeholders; "it's the right thing to do" is true but shouldn't be your only argument.

Prove it: Write a one page accessibility governance sketch for a real product/team: which patterns live accessibly in the design system, what automated checks gate CI and what they can't catch, the human steps in the definition of done, how user reported barriers get triaged. Then audit one existing flow and produce a short prioritized remediation list (issue, affected user, WCAG criterion, severity, fix).

Glossary.
Accessibility tree (AX tree), the parallel structure the browser derives from the DOM and exposes to AT via platform accessibility APIs; contains only role, name, state/value, and structure, what AT actually consumes.
Accessible name, the computed label AT announces for an element, via the precedence chain: becomes becomes native label becomes text content/alt becomes title.
Accessible description, supplementary text (via ) announced after name and role; hints, constraints, errors.
Assistive technology (AT), software/hardware helping people with disabilities use computers: screen readers, switch controls, voice control, braille displays.
Screen reader, AT that converts the AX tree to speech/braille; examples: NVDA, JAWS, VoiceOver, TalkBack.
DOM, the browser's in memory tree of the HTML document; source from which the AX tree is derived but not identical to it.
Semantic HTML, elements chosen for meaning (, ) rather than as generic styling containers; carries built in roles/behaviors.
Role, what kind of thing an element is in the AX tree (button, link, heading, generic, etc.).
State/value, live properties (checked, expanded, invalid, current value) that must be kept synchronized with reality.
Landmark, a named navigable page region (nav, main, header, footer, aside, labelled section/form).
Heading hierarchy, sequential, structure used for screen reader navigation; should not skip levels.
Generic role, the meaningless role of / with no ARIA.
alt text / text alternative / decorative vs informative image, textual substitutes for non text content; empty removes decorative images from the AX tree.
POUR, Perceivable, Operable, Understandable, Robust: WCAG's four organizing principles.
WCAG, Web Content Accessibility Guidelines; the W3C's testable accessibility standard, currently 2.2.
Success criterion / conformance level (A/AA/AAA), WCAG's testable unit and its severity/legal target tier (AA is the common legal target).
Programmatically determinable, a property expressed in code/markup, not just visually, so AT can consume it.
Captions/transcripts, text alternatives for time based media.
Tab order / reading order, the DOM order driven sequence of keyboard focus; should match visual reading order.
Focus indicator / focus visible, the visible marker of current keyboard focus; shows it for keyboard nav while suppressing noisy mouse click rings.
tabindex (0 / 1 / positive), adds natural order focusability; allows only programmatic focus; positive values create a competing, almost always buggy explicit order.
Skip link, first focusable page element letting keyboard users bypass repeated navigation.
Keyboard dead end, a place focus enters and cannot leave via standard keys; a Level A failure unless it's an intentional, escapable trap.
Keyboard operability, full functionality reachable and operable via keyboard alone.
Contrast ratio, measured luminance difference, 1:1 to 21:1; AA thresholds 4.5:1 normal text, 3:1 large text/non text UI.
Color is not alone, meaning must never rely solely on color; needs a redundant icon/text/shape cue.
Non text contrast, the contrast requirement for meaningful UI components (borders, icons, focus rings), not just text.
Forced colors/High Contrast mode, OS override replacing author colors with a small system palette; strips background image icons.
ARIA, Accessible Rich Internet Applications; W3C vocabulary of roles/states/properties supplementing HTML where native semantics fall short; changes announcements only, never behavior.
Five rules of ARIA, prefer native HTML; don't override native semantics needlessly; interactive ARIA must be keyboard operable; never hide a focusable element; every interactive element needs a name.
Roles, states, properties, ARIA's three attribute categories: mostly static type, dynamic must sync condition, and mostly static relationship/description info.
aria label / aria labelledby / aria describedby, direct name string / name by reference / description by reference.
aria expanded / aria checked / aria selected / aria current, dynamic state attributes for disclosure, checkbox like, selection set, and current item semantics respectively.
Live region / aria live (polite/assertive) / aria atomic, a DOM region AT monitors for changes and announces; polite queues, assertive interrupts; atomic controls whole vs partial re announcement. Must exist in the DOM before content is injected.
aria hidden / role="presentation"/"none", remove an element (and subtree, for aria hidden) from the AX tree; never on anything focusable.
Label / fieldset+legend, programmatic field naming and field group naming/context.
Placeholder, hint text inside an input; never a substitute for a real label.
inputmode / autocomplete tokens, mobile keyboard hinting without changing semantic type; standardized purpose tokens enabling autofill (required at AA for personal info fields).
aria invalid, state signaling a field currently fails validation; clear it once corrected.
Error summary, a focusable, top of form block listing every validation error as a jump link to its field.
Validation timing, on submit / on blur (touched fields only) / live async; each has different accessibility tradeoffs.
Composite widget, a multi item interactive component (tablist, menu, listbox, tree) that is one Tab stop with internal arrow key navigation.
WAI ARIA Authoring Practices (APG), the W3C's reference patterns (role trees, keystroke maps, states) for composite widgets.
Modal dialog / focus trap / return focus / inert, an overlay requiring attention before returning to the page; confines Tab inside while open; restores focus to the trigger on close; the attribute making background content simultaneously non focusable, non interactive, and AT invisible.
Roving tabindex / aria activedescendant, two techniques for single tab stop + arrow navigation; the former physically moves DOM focus, the latter keeps focus on a container while announcing a referenced child (the right tool for comboboxes).
aria modal / aria haspopup, a hint that background content is inert / that a trigger opens a specific popup type.
Combobox, a filterable text input + popup listbox; the hardest common composite pattern, relying on aria activedescendant.
Browse/virtual mode vs focus/forms mode, the Windows screen reader mode where keys navigate structure vs. the mode where keys pass through to the app; automatic for native elements, prone to silently breaking for custom widgets.
Rotor/elements list, VoiceOver's/NVDA JAWS's structured jump list of headings, links, landmarks, form fields.
Verbosity, user configurable level of announced detail; design should not depend on any specific verbosity setting.
axe core / Lighthouse / eslint plugin jsx a11y, automated tools catching a real but partial (roughly a third to half) slice of WCAG violations.
Vestibular disorder, inner ear balance condition triggered by large scale visual motion; the reason for honoring reduced motion.
prefers reduced motion / prefers contrast / prefers reduced transparency, OS level media query preferences to honor rather than override.
Zoom/reflow, content must remain usable, without horizontal scroll/clipping, at high zoom / narrow effective viewport (SC 1.4.4, 1.4.10).
Target size / gesture alternative, minimum tappable dimensions for touch controls; a single pointer equivalent for any complex multipoint/path gesture.
Interoperability matrix, the real (and shifting) set of screen reader/browser/OS combinations with genuinely different ARIA support/behavior.
Graceful degradation / progressive enhancement, designing so a baseline works everywhere and enhancements layer on top without breaking that baseline when unsupported.
Pit of success, a system designed so the easiest path is also the correct (accessible) one.
Design system/component library, the shared, governed set of components where baking in accessibility once fixes it everywhere it's used.
CI accessibility gate, automated checks (lint/component test/e2e) blocking merge on new violations, a regression floor, not a full conformance guarantee.
Accessibility acceptance criteria / definition of done, testable a11y conditions written into stories/tickets so accessible implementation isn't deferred.
Accessibility audit / severity / remediation plan, a structured evaluation combining automated scan + keyboard walk + AT walkthrough, findings rated by user impact severity, sequenced into a prioritized fix backlog (component fixes over instance fixes).
VPAT / Accessibility Conformance Report (ACR), the standardized document disclosing per criterion conformance, used in enterprise/government procurement; credible only when it reflects a real audit.


Part 5. Accessibility Tree Semantic Html.

Rung 1, The Accessibility Tree and Semantic HTML.
The browser builds two trees from one document: the DOM you write and style, and a parallel accessibility tree that assistive technology actually consumes. Native semantic elements populate that second tree for free; divs arrive as empty shells.

Tier: Beginner Lesson handle: A before/after table, for each broken element on a div soup page, record its role/name/state in the DevTools accessibility inspector, then the corrected native element and what it produces automatically.

Intuition.

Picture a large commercial building that has just been constructed. Two sets of documents exist about that building.

The first is the interior decoration, the signage the designer chose, the paint colors on the walls, the location of the reception desk, the tasteful frosted glass that screens off the meeting rooms. This is what a sighted visitor walking in on day one experiences. It is rich, communicative, and meaningful, to someone who can see it.

The second is the official filed floor plan: the architectural drawing stamped and submitted to the local authority. It records which rooms are exits, which door is load bearing, where the electrical risers run, which space is designated as a public corridor versus a private office. A fire inspector, a wheelchair access auditor, an emergency dispatcher guiding someone out by phone, they all work from the floor plan, not the paint colors.

Now imagine a builder who got lazy. Instead of filing the real floor plan, they submitted a document that said "there are some rectangles here, arranged nicely." The fire inspector opens it and sees a sea of identical unlabelled boxes. The corridor looks the same as the server room. The exit looks the same as a closet. The emergency dispatcher trying to guide someone out says: "just keep walking until you find a way out." Catastrophic.

Your HTML is the building. The CSS and visual presentation is the interior decoration. The accessibility tree is the filed floor plan. Assistive technology, screen readers, switch controls, voice navigation, works from that floor plan, not from what the building looks like. When you build the whole interface out of and and rely on CSS to make things look like buttons and headings, you have submitted the "sea of identical unlabelled boxes" floor plan. The fire inspector, the screen reader user, opens it and finds nothing meaningful.

Native semantic HTML is the act of filing a real floor plan. When you write, the browser automatically enters "this is a button, it is interactive, it accepts keyboard focus, pressing Enter or Space activates it" into the floor plan, for free. When you write, the browser files "this is a second level heading, the user can jump directly to it." When you write, it files "this region contains navigation." You did not have to describe any of that manually. The building's purpose was baked into the materials.

Hold that picture, two parallel documents from one source, one for sighted experience, one for the floor plan consumers, as you read everything that follows.

What's Actually Happening.

Two Trees, One Document.

When the browser parses your HTML, it builds the DOM, the Document Object Model. The DOM is a tree of nodes representing every element, attribute, and text node in your markup. JavaScript talks to the DOM. CSS selectors match against the DOM. DevTools Elements panel shows you the DOM.

Simultaneously, the browser builds a second tree: the accessibility tree, also called the AX tree. The accessibility tree is a filtered, role enriched, name computed parallel structure derived from the DOM. The browser exposes this tree to the operating system's accessibility APIs, on Windows that is primarily UI Automation (UIA), on macOS and iOS it is the Accessibility API, and screen readers, switch access software, and voice control tools consume it through those APIs.

The key insight is that these two trees can diverge. You can have beautiful, elaborate DOM markup that produces an empty or misleading accessibility tree. You can also have sparse, minimal DOM markup that produces a rich, navigable accessibility tree. What matters to assistive technology users is the second tree, not the first.

One document, two parsed trees, only the accessibility tree reaches assistive technology.

The accessibility tree is not pixel level. It does not know that your div is visually styled to look like a button. It does not know that your text looks like a heading. The tree is populated from semantics, the meaning encoded in the element types and their attributes.

What Every AX Node Contains.

Every node in the accessibility tree carries four core pieces of information:

Role is what the element is, its category of thing. A button has the role button. A link has the role link. A text input has the role textbox. A heading has the role heading (with a level, 1 through 6). A plain with no ARIA attributes has the role generic, a non semantic container that means nothing.

Accessible name is what the element is called, the label that a screen reader announces when it lands on the element. For a button, the accessible name is usually its text content ("Submit", "Close"). For an image, it is the alt attribute. For a form input, it comes from the associated element. Without a name, the screen reader announces the role and then silence, which is deeply unhelpful.

State and value is what the element is doing right now. A checkbox is checked or unchecked. A button might be disabled. An accordion panel might be expanded or collapsed. A slider has a current value. These are live properties that update as interaction happens.

Structure and position conveys where the element sits relative to others, is this heading at level 2 or level 3? Is this list item 3 of 7? Is this element inside a nav landmark? Structure lets assistive technology users navigate by jumping across elements of the same type rather than reading linearly through everything.

When all four are present and accurate, a screen reader user experiences roughly the same informational richness as a sighted user scanning the visual layout. When role is generic and name is absent, the experience is the blank floor plan.

Native Semantics Populate the Tree for Free.

This is the single most important sentence in this lesson: native HTML elements come with built in roles, names, states, and behaviors that require no extra work from you.

gives you:
Role: button
Name: computed from its text content automatically
State: disabled if you add the disabled attribute; pressed if toggled
Behavior: receives keyboard focus as part of natural tab order, activates on Enter and Space, emits a click event on activation

gives you:
Role: link
Name: computed from its text content or
Behavior: receives focus, activates on Enter, browser navigation semantics

through give you:
Role: heading at the correct level
Name: computed from text content
Navigation: screen readers maintain a heading list and let users jump directly to any heading, building a table of contents from your heading structure, give you:
Landmark roles: navigation, main, banner, contentinfo, complementary, region
Screen readers display a landmarks list and let users jump between them, equivalent to a sighted user's ability to visually scan page sections

gives you:
Programmatic association between the label and its input
The input's accessible name is set to the label's text
Clicking the label focuses the input (a bonus usability behavior)

gives you:
Role: checkbox
State: checked or unchecked automatically mirroring the DOM property
Keyboard: spacebar toggles it, every native form element comes similarly equipped.

None of this requires ARIA. None of it requires JavaScript event handlers for keyboard. None of it requires you to manage tab order. It is simply present because the HTML specification defined these elements with these semantics, and browsers implement them.

What a Gives You.

A produces:
Role: generic
Name: none
State: none
Keyboard: not in tab order, cannot be focused
Announcements: nothing meaningful

A is identical. Both are non semantic grouping containers. They exist to apply styles or provide JavaScript hooks, not to convey meaning. In the accessibility tree, they are transparent or nearly so, assistive technology often collapses them or ignores them entirely, passing through to their contents.

When you use a with a click handler as a button, you get generic in the tree. When a screen reader user reaches, actually, fails to reach, because it is not focusable, that element, they have no idea it is interactive at all. A sighted user sees a styled rectangle that looks like a button. A screen reader user hears nothing. The floor plan shows a blank rectangle with no label.

The Cost of Rebuilding What You Threw Away.

Suppose you write instead of. To get back to parity with what gave you for free, you must:
Add to give it a role, this still does not give it keyboard focus
Add to make it focusable and include it in tab order
Add a keydown event listener for Enter and Space (because handles both, and creates the expectation that both work, but adds no behavior)
Add or ensure text content serves as the name
Add if you need a disabled state, and suppress click handlers separately
Test all of the above in multiple browsers and screen readers

That is five to six additional steps, any one of which might have a bug, to reproduce what provided with zero effort. More code. More maintenance surface. More opportunity for bugs. More testing required.

Six steps to rebuild by hand what one native element gives for free.

This is not a philosophical argument for "best practices." It is a concrete engineering cost argument. Div soup costs more. It ships with more bugs. It is harder to maintain. And it still produces a worse experience for assistive technology users even when you do everything right, because the native behaviors are more deeply integrated than any JavaScript layer you can build.

alt Text: Your First Concrete Text Alternative.

Images are a specific case where native HTML semantics require one attribute to work correctly: alt.

An without an alt attribute is ambiguous to the accessibility tree. Some screen readers announce the file name. Some announce "image." Neither is useful.

An gives a screen reader user a meaningful description. The accessible name is set. The role is img. The experience is equivalent.

An, note the empty string, not a missing attribute, tells the browser and screen reader: "this image is decorative. It carries no information. Skip it." The accessibility tree omits the node entirely. This is correct for images that are purely visual embellishments, icons repeated next to visible text, or spacer images.

The decision criterion is: if you removed this image and replaced it with nothing, would a user lose information? If yes, it is informative, write a meaningful alt. If no, it is decorative, use.

The alt attribute is the only required piece of information that a native element does not infer on its own, because the browser has no way to know what the image depicts. Everything else the image contributes to the tree, its role as img, its position in the reading flow, its inclusion or exclusion, is managed by the browser. You supply the meaning of the image; the browser handles the rest.

How to Inspect the Accessibility Tree.

You do not need a screen reader to verify what you shipped. Every major browser's developer tools exposes the accessibility tree.

In Chrome or Edge DevTools: open the Elements panel, select any element, then click the "Accessibility" tab in the panel sidebar. You will see the element's computed role, its accessible name, its description, its state, and a tree view showing its position in the AX tree structure. At the top of the Accessibility panel there is a toggle labelled "Enable full page accessibility tree", enable it, and the Elements panel shows you the entire AX tree as a navigable structure, separate from the DOM tree.

In Firefox DevTools: open the Inspector, then the Accessibility tab in the toolbar. Firefox renders the full page AX tree as its own panel, with a picker that lets you click any visual element and jump to its AX node. Firefox also shows an issues summary flagging common problems it detects.

In Safari DevTools: the Accessibility inspector is in the Elements panel, showing computed accessibility properties for selected nodes.

What to look for when you inspect:
Role: Is it the role you expected? A visual button showing generic is broken. A heading showing generic is broken.
Name: Is there a name? Is it meaningful? An interactive element with no name is broken.
State: Are states accurate? Does the disabled attribute produce the disabled state? Does the aria expanded attribute update when the panel opens?
Tree structure: Are heading levels sequential (not jumping from h1 to h4)? Are landmarks present and enclosing the right content?

Get in the habit of opening the accessibility pane whenever you build a new interactive component or a new page section. It takes thirty seconds and immediately shows you whether you produced a real floor plan or a sea of generic boxes.

The Workflow in Practice.

When you reach for an HTML element, ask in this order:
What is this thing semantically? Is it a button? A link? A heading? A navigation region? A form field? An image?
Is there a native HTML element for that thing? Almost always, yes. Use it. This is not just best practice, it is minimum effort for correct output.
Does the native element need any additional information to name itself? Images need alt. Inputs need a. Buttons with icon only content need. Supply what the browser cannot infer.
Check the accessibility tree in DevTools. Verify role, name, state. Fix what is wrong before moving to CSS or JavaScript.
Only reach for ARIA after exhausting native options. If you are building a custom widget that has no native HTML equivalent, a date picker, a tree view, a combobox, then ARIA roles, states, and properties allow you to describe it to the accessibility tree. But ARIA adds description; it does not add behavior. You still need keyboard handling. This is the subject of Rung 5.

Native elements first; ARIA only covers description, never the behavior you still owe it.

The Workflow (Copy This).

Follow this process when auditing or building any UI component:

Step 1, Identify every interactive and informational element.
List every button, link, heading, image, input, form, region, and navigation block on the page or component. Do not limit this to what looks interactive; include images that convey meaning, decorative images, text that functions as a heading visually, any element that carries information.

Step 2, Open DevTools and inspect the AX tree.
For each element you listed, select it in the Elements panel and read the Accessibility pane. Record: role, accessible name, state. If the element has generic role, flag it. If it has no accessible name, flag it.

Step 3, Compare against the correct native element.
For each flagged element, identify what native HTML element would produce the correct role and semantic automatically. Write it down.

Step 4, Verify the name source.
For elements that need an accessible name: where does it come from? Button text content? alt attribute? An associated? An? Confirm the source is present and correct.

Step 5, Rebuild using native elements.
Replace div buttons with. Replace visually styled headings with. Wrap the main content in. Wrap navigation in. Replace icon only controls with a that includes an or visually hidden text. Add alt attributes to images.

Step 6, Re inspect the AX tree.
After each change, re open the Accessibility pane and confirm the corrected role, name, and state appear. Do not trust that your change worked; verify it in the tree.

Step 7, Produce the artifact.
Fill in the before/after table described in the Artifact section below. This is your deliverable and your record.

Produce the Artifact.

The artifact for this lesson is a before/after audit table. Here is the template, followed by an example populated row for each of the common broken patterns.

To use this template on your own page:
Open the page in your browser.
Open DevTools, enable the full page AX tree view.
Walk through every interactive or informational element.
For anything with role generic, no name, or no state where state is expected, add a row to the "broken" columns.
Fill the corrected columns with the native element you would use.
Make the changes in code and re inspect to confirm each corrected row produces the expected values.

This table becomes your audit artifact, a record of what was broken, what it should be, and what you shipped after correction.

Pitfalls.

Pitfall 1: The clickable div.
The tell: A or has an onclick handler and is styled to look like a button. In the accessibility tree it shows generic with no name and no keyboard focus.

Fix: Replace it with. If the design requires no visible border or background, style the button element directly, rather than reaching for a div. Buttons are styleable to any appearance; there is no visual reason to avoid them.

Pitfall 2: Headings by font size, not by element.
The tell: The page has a prominent title styled with using a or. The accessibility tree shows generic or paragraph, not heading. Screen readers cannot list it in the heading navigation, and users who jump by headings miss it entirely.

Fix: Use through in semantic order. The visual appearance is controlled by CSS, if you need the heading to look smaller or differently styled than the browser default, reset and restyle it. Never use a heading element just for its default browser styling, and never avoid one because the default styling is wrong.

Pitfall 3: Icon only control with no name.
The tell: A button contains only an SVG or icon font glyph, no text. The accessibility tree shows role button (good, you used a button element) but name is empty or a cryptic glyph character. Screen reader announces "button" with no description, or announces the Unicode character name of the icon.

Fix: Add an accessible name. The two standard approaches are: on the button element itself, or a visually hidden inside the button as a text node. Both produce a name of "Close dialog" in the tree. The visually hidden span approach is often preferred because it appears in find in page and is copyable.

Pitfall 4: Misusing and as layout containers.
The tell: A developer uses everywhere as a styled grouping div, without an accessible name. An unnamed does not produce a region landmark, it produces generic, the same as a div. The page has many elements but the accessibility tree shows no landmark structure.

Fix: and are meaningful only when they carry an accessible name (via or ). An unnamed is semantically equivalent to a. Use it when the section genuinely functions as a named, distinct region of the page, and name it. For layout grouping that carries no semantic meaning, use.

Pitfall 5: Removing semantics with CSS display.
The tell: A developer hides an element or alters its layout with (removes it from the tree entirely, often correct) but also uses or on a semantic element like or, not realizing that in some browsers strips the element's role from the accessibility tree, leaving its children exposed with no list or button wrapper.

Fix: Be aware that CSS can affect the accessibility tree, not just visual presentation. and both remove elements from the accessibility tree (usually what you want). In some browser versions, applying to certain element types has removed their role. Use the Accessibility pane to verify that semantic elements still show their expected role after applying non standard display values. Test; do not assume.

Pitfall 6: Assuming "it looks accessible" means "it is accessible."
The tell: A developer judges accessibility by visual inspection, it looks like a button, it has readable text, so it must be fine. The actual accessibility tree is never inspected.

Fix: Visual inspection is insufficient. The accessibility tree must be inspected directly. Open DevTools, check the Accessibility pane for every interactive element, and verify role, name, and state before considering any component complete. Build this into your definition of done for every component, not as a final audit step.

Terms Used.

Accessibility tree (AX tree): A parallel tree structure derived from the DOM that the browser exposes to the operating system's accessibility APIs. Assistive technology reads from the AX tree, not from visual pixels or raw HTML. Each node in the tree has a role, accessible name, state/value, and positional information.

DOM (Document Object Model): The browser's in memory representation of the HTML document as a tree of nodes. JavaScript and CSS interact with the DOM. The accessibility tree is derived from the DOM but is not identical to it.

Assistive technology (AT): Software or hardware that people with disabilities use to interact with computers. Common examples include screen readers, switch access devices, and voice control software. All of these consume the accessibility tree, not visual output.

Screen reader: A type of assistive technology that converts the accessibility tree into synthesized speech or braille output, allowing blind and low vision users to navigate and consume digital content. Common screen readers include NVDA and JAWS on Windows, VoiceOver on macOS and iOS, and TalkBack on Android.

Semantic HTML: HTML written using elements that carry inherent meaning about the content they represent, rather than generic containers like and. Semantic elements automatically populate the accessibility tree with correct roles and behaviors.

Role: The category or type of a UI element as understood by assistive technology. Defined in the ARIA specification. Examples: button, link, heading, textbox, checkbox, navigation, main, generic. A native element has the role button automatically. A has the role generic.

Accessible name: The human readable label that identifies a UI element to assistive technology. Computed by the browser from a priority order of sources, native labeling mechanisms (like for inputs or text content for buttons), and fallbacks. An element without an accessible name cannot be meaningfully announced.

State / value: Live properties of an element that reflect its current condition. Examples: checked/unchecked for a checkbox, expanded/collapsed for a disclosure, disabled for any interactive element, the current value of a slider or spinner. States update as the user interacts and are announced by screen readers.

Landmark: A named region of a page that assistive technology exposes for rapid navigation. Native HTML landmarks: (navigation), (main), (banner), (contentinfo), (complementary), (form), (region). Screen readers let users jump between landmarks the way sighted users visually scan page sections.

Heading hierarchy: The structured use of through to create a navigable outline of a page's content. Screen readers maintain a heading list and allow users to jump by heading. Heading levels should reflect content hierarchy, not desired font size.

Generic role: The role produced by, and any element that carries no semantic meaning. Assistive technology treats generic role nodes as transparent containers. A UI element with the generic role is unannounced and invisible as a widget.

alt text: The value of the alt attribute on an element. For informative images, it is a text description conveying the image's content and purpose. For decorative images, it is an empty string, which causes the accessibility tree to omit the image node entirely.

Decorative vs informative image: An informative image conveys content that is not available elsewhere on the page; it needs meaningful alt text. A decorative image is purely visual, its removal would not cause information loss; it should have so assistive technology skips it.

Text alternative: Any mechanism that provides equivalent text based content for non text content. The alt attribute is the primary text alternative for images., and element text content serve as text alternatives for interactive elements.

Going Deeper.

Read:
The WAI ARIA specification's "Core Accessibility API Mappings" document describes exactly how browsers translate HTML elements and ARIA roles to the platform accessibility APIs. Reading even the introduction clarifies why the AX tree exists and how browsers implement it.
The HTML specification's sections on "Semantics" and "Interactive content" document the built in accessibility behaviors of each native element, what role it carries, what keyboard interactions the browser provides.

Practice:
Take any existing project page. Open DevTools, enable the full page AX tree. Walk through it and count how many nodes have role generic. Each one is a candidate for a semantic element. Try to get the count to zero.
Build a small form, name, email, password, submit, using only semantic HTML: no ARIA, no JavaScript. Inspect the AX tree and verify every element has a role and name. Then open the same form on a phone with VoiceOver or TalkBack and navigate through it by swiping. Notice how much just works.
Take a page that uses divs as buttons (many legacy admin UIs have these). Use DevTools to inspect one. Then, in a local copy, replace a single div button with. Re inspect. Note the difference in the AX tree with no other changes.

Bridge to Rung 2:
You now know how to produce a correct accessibility tree from semantic HTML, the floor plan is filed. But "correct" according to what? How do you know whether a given choice is good enough, or whether it meets any bar that a legal or procurement process cares about? Rung 2 answers that: it introduces POUR (Perceivable, Operable, Understandable, Robust) as the organizing framework, and WCAG as the specification that turns those principles into testable, graded success criteria. Understanding WCAG tells you not just what to build, but what level of correctness is required and how to demonstrate you achieved it.


Part 6. Semantic Html.

Semantic HTML.
The browser builds a parallel tree, the accessibility tree, from your HTML, and that is the only world screen readers, keyboard users, and assistive tools live in; semantic elements build it correctly, divs largely do not.

Intuition.

Think of your HTML as a building. Sighted visitors see the interior design, colors, sizes, fonts. But the building also needs an official floor plan filed with the fire marshal: which room is the lobby, which is an exit, which button opens the lift. That floor plan is the accessibility tree.

When you write, and, you hand the browser a complete, accurate floor plan for free. When you write for everything, you hand in a blank page and then wonder why the fire marshal can't route people to the exits.

Semantic HTML is not extra work, it removes work. The browser already knows what every semantic element means; you do not have to teach it.

What's actually happening.

Every browser maintains two trees in parallel:
DOM tree, every node, including all s, s, and scripts.
Accessibility tree (AX tree), a filtered, role enriched version the browser hands to platform accessibility APIs (MSAA/IA2 on Windows, NSAccessibility on macOS, AT SPI on Linux). Screen readers, voice control, and switch access software read this tree, not the DOM.

How an element enters the AX tree:
Semantic elements carry a native implicit ARIA role, maps to, to, to, to. The browser adds these automatically.
and have role generic, they appear in the AX tree but carry no semantics. Screen readers cannot announce what they are, only that they contain text.
Interactive semantics require a role + focusability. A is not in the tab order and has no role. Keyboard users skip it entirely. A is in the tab order, activates on Enter/Space, and announces itself as a button.

Three specific rules matter most:
Landmarks (, ) let screen reader users jump between major page regions with a single keystroke. Without them, a user must Tab through every link to reach the content.
Heading hierarchy ( becomes becomes ) gives the page a scannable outline. Screen readers have a "list all headings" shortcut (H key in NVDA/JAWS). A page without real headings forces linear reading.
Label association, (or wrapping ) tells the browser which text describes which input. When a screen reader focuses the input, it announces the label. An unlabelled input announces "edit text", no context.

Walkthrough.

The PoC presents two views of the same page: Div soup (bad) and Semantic HTML (good). Toggle between them with the mode buttons.

Source panel, shows the raw HTML. In div soup mode it is red; in semantic mode it is green. Notice: every div soup "button" uses onclick, whereas semantic mode uses. Notice: the image in div soup has no alt; semantic mode gives it a descriptive sentence.

Accessibility tree panel, a simplified replica of what DevTools Accessibility becomes tree would show. In div soup mode:
Top level nodes are, no landmark role. A screen reader user pressing the landmark shortcut finds nothing.
The "title" div is, the heading shortcut (H) finds no headings.
The input node is, there is no associated label, so the AT announces only "edit text."
The image node reads back the literal filename image.jpg because no alt is present.
Each problem is annotated in red directly on the node.

In semantic mode:
and main appear as landmarks, skip to main and landmark navigation work.
and let AT users jump the outline.
and appear as a linked pair, the input announces "Email, edit text."
is natively in the tab order.
announces the meaningful description.

Collapse/expand, click any tree node that has children to expand or collapse it, the same way DevTools lets you explore the AX tree interactively.

The fix summary bar at the bottom changes color and text as you switch modes, giving the net diagnosis at a glance.

Tools.
React (useState, AnimatePresence), drives the mode toggle and tree expansion; the animated transitions make the before/after difference visceral.
Chrome DevTools becomes Elements becomes Accessibility tab, inspect the real AX tree for any element; use it to verify your own semantic HTML is producing the right role and name.
Chrome DevTools becomes Accessibility panel (full page tree), the top level landmark list; open it to check that your page exposes the expected navigation structure to AT.
axe DevTools browser extension, automated scan that flags missing labels, wrong heading order, missing alt text, and low contrast text; run it on every page before ship.
NVDA (Windows, free) / VoiceOver (macOS, built in), actual screen readers; Tab through your page and press the heading shortcut (H in NVDA) and the landmark shortcut (D in NVDA) to feel what a keyboard only user experiences.
Lighthouse (DevTools becomes Lighthouse tab), accessibility score surfaces the most common violations automatically; use it as a fast smoke test in CI.
/, ARIA attributes that name elements when no visible label exists (e.g., an icon only button needs ); add them after exhausting native semantic options, not before.
alt attribute on, set to a meaningful description for informative images; set to for decorative images so screen readers skip them entirely.


Part 7. Pour And Wcag.

Lesson 2, POUR and the Standard.
The map before the territory: WCAG's four principles give every accessibility concern a home, and its success criteria turn those concerns into testable pass/fail statements, so "make it accessible" becomes a checklist you can actually close.

Tier: Beginner Lesson handle: A POUR table for one real screen, one concrete requirement per principle, the user it protects, and the matching WCAG success criterion with its conformance level.

Intuition.

Imagine you are handed a vast building and told: "Make it safe." The instruction is sincere but useless. Safe from what? Fire? Flooding? Slippery floors? You can't act on "safe" in the abstract, you need a taxonomy. Once someone hands you the building code, the fog clears immediately. The code doesn't give you taste or judgment, but it does give you a map: here are the categories of harm, here are the specific measurable requirements under each category, here is the grade of urgency for each one.

WCAG, the Web Content Accessibility Guidelines, is that building code. And POUR, Perceivable, Operable, Understandable, Robust, is the four room map the building code is organized around. Every accessibility concern you will ever encounter lives in one of those four rooms. Some concerns span two rooms; most live clearly in one. Once you can route a concern to its room, you can find the relevant section of the standard, read what it actually requires, check whether it applies to your situation, and decide how to test it.

This lesson is about acquiring that map and learning to use it. By the end you will be able to look at any interface element, a modal, a video player, a form, a chart, and ask four systematic questions rather than one anxious vague one. That is the difference between a developer who says "I think this is probably accessible" and one who can say "this passes the relevant criteria at AA and here is how I checked."

What's actually happening.

The problem with "make it accessible".

When a non specialist hears "make this accessible," they typically reach for the most salient accessibility concern they can think of, usually alt text, because it's the example everyone cites. They add alt attributes to their images, feel virtuous, and move on. Meanwhile the form has no error recovery mechanism, the modal traps keyboard focus forever, and the color scheme fails contrast for roughly one in twelve men.

The problem is not carelessness. The problem is that without a framework, you can only fix what you happen to know about. POUR is the framework that surfaces what you don't know about. It forces you to ask four separate questions rather than one, and because each question targets a different population of users with different needs, it catches a much wider range of issues.

The four principles in detail.

Perceivable means every user can receive the information your interface is presenting, through whatever channel is available to them.

The core idea is that content has to be perceptible by at least one of a user's available senses, or rendered into a form that is. A person who is blind cannot perceive an image by looking at it, but they can perceive a text alternative read aloud by their screen reader. A person who is deaf cannot perceive audio by hearing it, but they can perceive synchronized captions or a transcript. A person with low vision may struggle to perceive text when the contrast between foreground and background is too low. A person with a color vision deficiency cannot perceive a distinction that is encoded purely in hue, "the error fields are shown in red" fails them.

The Perceivable principle therefore clusters around:
Text alternatives for non text content (images, icons, charts, audio)
Captions and transcripts for time based media (video, audio)
Content that can be presented in different ways without losing meaning (sensible reading order, meaningful markup rather than layout only presentation)
Sufficient contrast between text and background
Information not conveyed by color alone

The users this principle most directly protects: people who are blind or have low vision, people who are Deaf or hard of hearing, people with color vision deficiency, and situationally people in noisy environments or bright sunlight where a single channel is unavailable.

Operable means every user can drive your interface, can activate controls, navigate between sections, and complete tasks.

The most straightforward version of this is keyboard access. A user who cannot use a mouse, because of a motor disability, because they are using a switch control device, because they are using a screen reader that routes through the keyboard, or because they simply prefer the keyboard, must be able to reach every interactive element and trigger every action via keyboard alone. This is not a minor edge case: keyboard operability is one of the most commonly failed accessibility requirements in practice, and it's the direct bridge to Rung 3.

Operability also covers:
Enough time to complete tasks (no timeouts that cannot be paused or extended for users who read slowly or move slowly)
No content that flashes at a rate that can trigger photosensitive seizures
Navigation mechanisms, skip links, page titles, headings, landmarks, that let users find what they're looking for without traversing the entire page linearly

The users this principle most directly protects: people with motor disabilities, people using keyboard only navigation, people using switch access or voice control, photosensitive users, people using screen readers (which rely on keyboard semantics), and users who are slow readers or need extended time.

Understandable means the content makes sense, users can read it, predict what will happen, and recover from mistakes.

This is the principle that most often gets overlooked by developers, because it is the hardest to reduce to a technical check. Language readability, consistency of navigation and labeling across pages, predictable behavior when focus arrives on a control, and helpful error recovery all live here.

Error recovery is worth dwelling on, because it is both extremely important and extremely commonly broken. When a user submits a form with errors, what happens? If the answer is "a red outline appears on the field", that fails on multiple fronts: it encodes the error in color alone (fails Perceivable), it is not associated with the field in a way a screen reader can announce (fails Understandable), and it gives the user no information about how to fix the problem. The Understandable principle requires that errors be identified, described in text, and where possible accompanied by a suggestion for how to fix them.

Understandable also requires that the language of the page be identified (so a screen reader knows which text to speech voice to use), that components with the same function have the same label across the product, and that interfaces don't trigger unexpected events when a user merely focuses on a control.

The users this principle most directly protects: people with cognitive disabilities, people who are not fluent readers in the page's language, people with learning disabilities like dyslexia, and frankly everyone under stress or in a hurry, which is, at various moments, all of us.

Robust means your interface works correctly across the diversity of browsers and assistive technologies your users actually use, and continues to work as those technologies evolve.

This principle is the most technical and the most often misunderstood. It is not about fancy features; it is about foundational correctness. HTML that is well formed and valid can be parsed by any conforming user agent. ARIA roles, states, and properties that are correctly applied expose the right semantics to the accessibility tree. When both are true, an AT built to the relevant specs can consume your interface reliably.

The reason Robust is its own principle, separate from Perceivable, is that something can be visually perceivable but not programmatically determinable. A custom dropdown might look exactly right on screen, but if it is built from div elements with no ARIA and no keyboard handling, the screen reader sees a region of static text and no interactive element at all. The information is technically "there", a sighted user can perceive it, but it is not there in a form that assistive technology can consume.

The users this principle most directly protects: everyone who uses an assistive technology of any kind, particularly users who are on less mainstream or older AT/browser combinations where implementation quirks are more pronounced.

WCAG structure: principles, guidelines, success criteria, levels.

WCAG is organized as a strict hierarchy:

Principles (four: POUR), the conceptual top level. Too broad to test against directly.

Guidelines, under each principle there are several guidelines. A guideline is a goal: "provide text alternatives for all non text content." Still not directly testable, but closer.

Success criteria, under each guideline there are one or more testable success criteria. These are the actual requirements. A success criterion is a statement that is either met or not met by a specific piece of content. This is the level at which you actually do conformance work.

Conformance levels, each success criterion is assigned one of three levels:
Level A, the minimum. Failing an A criterion means some users cannot access your content at all. These are the most impactful failures. A product that does not meet all A criteria should not be considered accessible at any level.
Level AA, the practical target. The requirements that represent a meaningful, achievable standard of accessibility without being prohibitively burdensome. AA includes everything in A. This is the level referenced in most legal frameworks, procurement requirements, and organizational accessibility policies worldwide. When someone says "WCAG AA compliance," they mean: all A criteria and all AA criteria are met.
Level AAA, aspirational. The most stringent criteria. Meeting all AAA criteria is rarely required as a blanket standard, because some AAA criteria are impossible to satisfy for all content types. Instead, teams pursue AAA criteria selectively, for content or audiences where a higher standard is warranted.

Understanding the levels prevents two common mistakes: under aiming (ignoring AA criteria because "only A is required") and over aiming in a way that becomes an excuse to do nothing ("we can't meet AAA so we can't claim compliance anyway"). The practical standard is AA. Everything flows from that.

Each level down the hierarchy narrows the abstraction until it becomes something you can actually test.

The current normative standard: WCAG 2.2.

The currently normative version of WCAG is 2.2. It builds on its predecessors (2.0 and 2.1), everything in those earlier versions that is still current is inherited. WCAG 2.2 added several new success criteria, most notably around focus visibility (making the visible focus indicator meet a minimum size and contrast requirement at AA), authentication (requiring that login does not depend on cognitive function tests), and target size for pointer inputs.

New versions of WCAG do not invalidate earlier conformance work; they extend it. If you meet WCAG 2.2 AA you also meet everything in WCAG 2.0 and 2.1 that WCAG 2.2 inherited (one criterion from 2.1 was removed in 2.2 after being reconsidered).

WCAG 3.0 is in development at the time of writing. It proposes a substantially different scoring model and structure. Until it reaches normative status, WCAG 2.2 is what organizations target and what legal frameworks reference.

How to read a success criterion.

A success criterion typically has:
A short title (e.g., "Non text Content," "Keyboard," "Error Identification")
The normative requirement itself, written in precise conditional language
A conformance level designation
A list of exceptions or notes, where relevant

When you encounter a criterion you haven't seen before, read it in three passes:

First pass, paraphrase it in plain English. Strip the formal language and ask: what, at bottom, is this requiring? "What specific thing must be true about my content?"

Second pass, identify who it protects. Who cannot use your product if this criterion fails? Being specific here is useful: not just "disabled users" but "a blind user navigating with a screen reader who encounters this unlabeled icon button."

Third pass, decide how you'd test it. Some criteria are fully automatable, a contrast ratio can be measured by a tool. Others require manual inspection, whether navigation is consistent across pages is a judgment call a tool cannot reliably make. Many require actual assistive technology testing, whether an error message is announced by a screen reader when the field triggers it. Knowing which type of test a criterion requires is half the work of building a test plan.

Three passes, always in this order, paraphrase before you decide who's affected, and identify who's affected before you decide how to test it.

Spectrums, not binaries.

One important nuance: most accessibility requirements exist on a spectrum of quality rather than as a pure pass/fail. You can have alt text that technically exists but is so unhelpful it might as well not. You can have error messages that are technically associated with their fields but are so cryptic they don't help anyone recover. WCAG sets a floor, not a ceiling. Passing a criterion is the beginning of the design work, not the end of it.

This matters especially for the Understandable principle. Writing clearly, organizing predictably, and helping users recover from errors gracefully, these are skills, not checkboxes. WCAG tells you the minimum; user research and good design judgment tell you what excellent looks like.

The workflow (copy this).

This is the mental routine to run whenever you notice an accessibility concern, or when you are auditing a screen systematically.
Name the concern concretely. Not "this might be inaccessible" but "a user who cannot see this cannot tell what this icon does." The more specific the concern, the easier the next steps.
Route it to a POUR principle. Which of the four rooms does this concern live in? If it's about receiving information: Perceivable. If it's about doing something: Operable. If it's about understanding the interface or recovering from errors: Understandable. If it's about whether AT can consume it correctly: Robust.

Routing a concern is step two of seven, it tells you which room to search, not the answer itself.
Find the relevant guideline. Within your principle, which guideline most directly addresses this type of concern? (For an icon with no label: Perceivable text alternatives.)
Identify the relevant success criterion. Which specific criterion sets a testable requirement here? Read it in the three passes described above: paraphrase, identify who it protects, decide how to test it.
Note the conformance level. Is this A, AA, or AAA? This determines how urgently it must be fixed. A level failures are blocking; AA failures are also blocking under most organizational standards; AAA failures are enhancements.
Decide your test method. Automated tool? Manual inspection? AT testing? Often the answer is all three, in that order: run the tool first to catch low hanging fruit, then do manual inspection, then verify with a screen reader or other AT.
Record the result. In whatever format your project uses, an issue tracker, a spreadsheet, an audit report, note: the element, the concern, the criterion, the level, the test method used, the current status (pass/fail), and the remediation action if failing.

Produce the artifact.

For one real screen in a project you are working on (or a public site you can study), complete this table. One row per principle. The goal is to make each entry concrete, not generic platitudes but specific, observable requirements for that specific screen.

When you complete your own table:
Write the concrete requirement in present tense, observable form: "The X does Y" or "When Z happens, A occurs."
Name a specific user, not a generic category: "a user with low vision using 200% zoom" is more useful than "disabled users."
For the success criterion column, use the criterion's short title if you are not certain of the precise number, accuracy matters more than citation form.
For the level column, use A, AA, or AAA, if you have not yet looked it up, look it up before finalizing.

This table is your living audit starting point. Expand it as you find more issues. If a cell is empty because you cannot think of a concrete requirement for that principle on this screen, that blankness is itself a signal: you have not yet examined that dimension carefully enough.

Pitfalls.

Pitfall 1: Treating AAA as the universal goal, then using its difficulty as an excuse to do nothing.

The tell: A team says "we want to meet the highest standard" and sets AAA as the target. When they discover how demanding some AAA criteria are for certain content types, the whole effort deflates. Nothing ships.

Fix: Set AA as the explicit, non negotiable target. Pursue AAA selectively, for high impact content or known user needs. "We target AA and we improve toward AAA in these specific areas" is a sustainable, auditable standard. "We target AAA everywhere" is usually a way of not targeting anything.

Pitfall 2: Conflating WCAG with an audit tool.

The tell: A developer runs Lighthouse or axe on a page, gets a high score, and declares the page accessible. When a screen reader user tests it, they find broken interactive patterns that the tool never caught.

Fix: Understand that automated tools catch a real but limited fraction of accessibility failures, estimates typically hover around thirty to forty percent of all possible issues, though the exact proportion varies by tool, page type, and how you count. WCAG is the standard. Automated tools test a subset of that standard automatically. Manual inspection and AT testing are required to cover the rest. The score is a starting line, not a finish line.

Pitfall 3: Confusing conformance levels with priority ranking.

The tell: A team treats A criteria as "must do first," AA criteria as "do second when we have time," and AAA as "aspirational someday." This produces a roadmap that never gets to AA.

Fix: Understand that A and AA together are the target, they are not sequential phases for most teams. If you are targeting AA conformance (which you almost certainly are, because that is what legal frameworks require), every A criterion and every AA criterion must be met. They are all required. The level designations describe the impact of the failure and the difficulty of meeting the requirement, not the order in which you should address them. Severity triage for remediation backlogs is a different conversation from conformance targets.

Pitfall 4: Thinking the standard is the whole job.

The tell: A team achieves WCAG 2.2 AA conformance and stops all accessibility work. Users with disabilities still report frustrating experiences. The team is puzzled.

Fix: WCAG sets a minimum. It does not guarantee a usable experience. A form can have technically correct error messages that are still bewildering to a user with a cognitive disability. An interface can pass all keyboard operability criteria and still be exhausting to navigate via keyboard in practice. Standards compliance is necessary but not sufficient. User research with people with disabilities, usability testing, and ongoing improvement are the other half of the job.

Pitfall 5: Applying POUR labels as a substitute for actually reading the criterion.

The tell: A developer routes a concern to "Perceivable" and then considers the work done. They never look up which specific guideline and success criterion apply, so they don't know what the actual measurable requirement is.

Fix: POUR is a routing mechanism, not an answer. The answer is always in the specific success criterion. Routing to a principle is step two of the workflow; reading the criterion is step four. Don't stop at step two.

Pitfall 6: Assuming that meeting a criterion once is enough.

The tell: A feature is built accessibly at launch. Over the next year, it receives incremental changes, a new state here, a new component there. None of the changes individually seem significant. But the result is a broken accessible name, a lost focus indicator, a new error path with no announcement. The criterion that was once met is no longer met.

Fix: Accessibility conformance is not a one time audit; it's a property of living software. Regression is common and predictable. CI accessibility gates and accessibility acceptance criteria baked into the definition of done are how organizations defend conformance over time, but those are Rung 10 concerns. For now: when you ship a change, re verify the relevant criteria for the affected component.

Terms used.
POUR, The four organizing principles of WCAG: Perceivable, Operable, Understandable, Robust. Every WCAG success criterion belongs under one of these principles.
Perceivable, The principle that all information and UI components must be presentable to users in ways they can perceive. If a user cannot receive the content through any available channel, it fails Perceivable.
Operable, The principle that all UI components and navigation must be operable. If a user cannot activate a control or navigate the interface with the input methods available to them, it fails Operable.
Understandable, The principle that information and the operation of the UI must be understandable. If users cannot make sense of the content or figure out how to interact with it or recover from mistakes, it fails Understandable.
Robust, The principle that content must be robust enough to be reliably interpreted by a wide variety of user agents, including current and future assistive technologies. If AT cannot correctly parse or consume the interface, it fails Robust.
WCAG, Web Content Accessibility Guidelines. The technical standard for web accessibility published by the W3C (World Wide Web Consortium). The current normative version is 2.2.
Success criterion, A testable statement within WCAG that content either meets or does not meet. The actual unit of conformance work. Each criterion is assigned a conformance level (A, AA, or AAA).
Conformance level (A / AA / AAA), The grade of a WCAG success criterion. A is minimum (failing it locks some users out entirely). AA is the practical target referenced by most legal and procurement requirements. AAA is aspirational and rarely required across all content.
Text alternative, A textual rendition of non text content (an image, icon, chart, audio clip) that conveys the same information or function. The most common form is alt text on an element.
Captions / transcripts, Captions are synchronized text alternatives for audio in video. Transcripts are text versions of audio only content. Both serve users who are Deaf or hard of hearing, as well as situational users (noisy environments, muted devices).
Keyboard operability, The requirement that all functionality available via mouse or pointer is also available via keyboard alone, without any keyboard dead end (a place focus enters but cannot exit via keyboard).
Programmatically determinable, A property or piece of information that can be reliably determined by software, including assistive technology, from the markup or code, not just inferred from visual presentation.
Assistive technology (AT), Hardware or software that helps people with disabilities access content. Examples include screen readers, switch access devices, refreshable Braille displays, and voice control software.
Screen reader, An AT that renders visual content as speech or Braille output, navigating and interacting via keyboard. Examples include JAWS, NVDA, VoiceOver (macOS/iOS), and TalkBack (Android).
Accessible name, The text label that assistive technology announces for an interactive element. It can come from the element's visible label, an attribute, an reference, or other sources.
Color is not alone, The requirement (under Perceivable) that color not be the only visual means of conveying information, indicating an action, prompting a response, or distinguishing a visual element.
Contrast ratio, A mathematical ratio between the relative luminance of a foreground color and a background color. WCAG AA sets minimum contrast ratios for text based on text size and weight.
ARIA, Accessible Rich Internet Applications. A W3C specification defining attributes (role, ) that can be added to HTML elements to communicate semantic meaning to assistive technology when native HTML semantics are insufficient.
Role, In accessibility, the semantic category of a UI element (button, checkbox, dialog, landmark, etc.) exposed to the accessibility tree and consumed by AT.
State / value, Dynamic properties of interactive elements exposed to the accessibility tree (expanded/collapsed, checked/unchecked, selected/unselected, current, invalid). Kept synchronized with the visual state.
Accessibility tree (AX tree), A parallel representation of the document derived from the DOM and ARIA annotations. The structure that assistive technology actually reads and navigates. Native semantic HTML populates it correctly; generic elements do not.
Semantic HTML, HTML elements chosen for their meaning rather than their appearance ( for an interactive control, for navigation, for a top level heading). Semantic elements carry built in roles and behaviors that populate the accessibility tree correctly without ARIA.

Going deeper.

Read:
The WCAG 2.2 specification itself, starting with the Understanding documents that accompany each success criterion. The Understanding documents are written in plain English and explain the intent, who the criterion helps, and what techniques satisfy it. They are more useful for daily work than the normative spec text.
The W3C's "How to Meet WCAG" quick reference (often called the WCAG filter tool), it lets you filter by principle, level, and content type, so you can pull a focused view relevant to what you're building.
The WebAIM Million report (published annually), a large scale automated audit of the web's most visited pages. The findings consistently show which WCAG failures are most common in practice and remind you that the baseline everywhere is low, which means even modest effort produces meaningful improvement.

Practice:
Take a page from a project you know well and complete the POUR table artifact for it. Don't aim for comprehensiveness on your first pass, one concrete row per principle is the goal. Then return to it after studying the next few rungs and see how much more you can fill in.
Look up three success criteria you don't know yet using the Understanding documents. For each: paraphrase it, name the user it protects, and describe a test method.
Navigate a familiar website using keyboard only for five minutes, Tab to move, Enter/Space to activate, Shift+Tab to go back. Note every moment you get stuck. Route each stuck point to a POUR principle.

Bridge to Rung 3:
The Operable principle is the one most immediately actionable for most development teams, because keyboard operability is both among the most commonly failed requirements in practice and one of the most directly testable. Rung 3 goes deep on exactly what "fully keyboard operable" means: what constitutes correct tab order, how a visible focus indicator must behave, what tabindex does and what positive values break, where skip links go and why, and how to audit an interface for keyboard dead ends. If there is one principle to internalize first, it is Operable, and if there is one requirement within Operable to internalize first, it is keyboard access.


Part 8. Keyboard Focus Nav.

Keyboard focus navigation.
A page that works by mouse but breaks on a keyboard is inaccessible to millions of users, fixing it is simple once you understand tab order, focus rings, and skip links.

Intuition.

Picture driving in an unfamiliar city. The focus ring is your GPS dot, you always know exactly where you are. If someone hid the dot, you'd have to guess. Now imagine the city has a highway on ramp that lets you skip 20 traffic lights straight to downtown, that's the skip link. And tab order is the sequence the GPS routes you through intersections: normally it matches the street layout (the DOM), but if someone drew the map in a bizarre order you'd be going in circles.

Keyboard users navigate your entire page using only the Tab key (forward), Shift+Tab (backward), Enter (activate), and arrow keys (within components). Every design decision that affects focus is either helping or fighting them.

What's actually happening.

Tab order follows the DOM order of focusable elements, anchors with href, buttons, inputs, selects, and anything with a non negative tabindex. The browser builds this sequence automatically. You can break it by:
Using CSS order / to visually reorder elements without touching the DOM (visual order ≠ tab order).
Adding tabindex values above 0, which creates a separate sorted group that fires before the natural order, almost always a mistake.

Visible focus ring is CSS. Browsers draw a default outline on, but many codebases add globally to "fix" ugly focus rings on mouse click. The modern fix is, browsers only show the ring when the user is navigating by keyboard, not when clicking. React + Tailwind's utilities use under the hood.

Skip links solve a real problem: a page with 50 nav links means a keyboard user must press Tab 50 times before reaching the first content element. A skip link is an anchor at the very top of the DOM that is visually hidden (via negative translate or clip) but becomes visible when it receives focus. Clicking it programmatically moves focus to the main content region. The target needs so works on a non interactive element.

Walkthrough.

The PoC renders a minimal page, header, nav, main content area, buttons, and a search input, inside an interactive shell.

Skip link: The "Skip to main content" link sits at the very top of the DOM, so it is always the first Tab stop. It is off screen until focused (Tailwind becomes ). Activating it calls and logs the jump in the focus log. You will see the violet banner appear in the content area confirming the jump worked.

Tab order: Press Tab from anywhere on the page. The focus log shows each element in the order the browser delivers focus, this is DOM order. Every interactive element has an explicit rule so you can follow along visually.

Toggle focus ring OFF: Click "Focus ring OFF (bad)". Now press Tab again. You will see focus log entries keep appearing, focus is still moving, but you cannot tell which element is active. This is the exact experience of millions of keyboard only and assistive technology users on sites that do.

on: The main element is not natively focusable (it is not a button or anchor), so we add. This makes it programmatically focusable (so the skip link can land there) but keeps it out of the natural Tab sequence (a value of means "reachable by script, not by Tab").: The active nav link gets. Screen readers announce "About, link, current page", sighted users get this from visual styling; keyboard users navigating by screen reader get it from the ARIA attribute.

Tools.
React useRef +, the mechanism behind skip links; reach for it whenever you need to move focus programmatically (modal opens, route change, error summary).
CSS, shows focus rings only during keyboard navigation; Tailwind's utilities map to this; use it as a direct replacement for hacks., makes any element programmatically focusable without inserting it into the Tab sequence; use on modal containers, landmark regions, and error summaries., adds a custom element to the natural Tab order; use for interactive widgets built from or that you've given full keyboard interaction.
Chrome DevTools becomes Accessibility panel, shows the accessibility tree and the computed tabIndex; use it to verify that your Tab order matches the DOM order you intended.
DevTools becomes Elements becomes (Force element state becomes ), freeze the focus ring on any element so you can inspect and style it without holding a key.
axe DevTools browser extension, automated scan that flags missing focus indicators, skip link issues, and misuse; run it after every UI change.
Manual Tab key test, open your page, disconnect your mouse mentally, and Tab through the whole thing; if you lose track of where you are even once, you have a focus ring problem.
VoiceOver (macOS) / NVDA (Windows), the real end to end test; Tab through the nav and listen for the announcement and the skip link label.


Part 9. Keyboard Focus Order.

L03, Keyboard Operability and Focus Order.
The tab order is the interface: for a significant slice of your users, the keyboard is the only way in, and if Tab can't reach a control, that control doesn't exist.

Tier: Novice Lesson handle: A keyboard walkthrough log, one row per step, columns: step number key pressed expected outcome actual outcome fix applied.

Intuition.

Picture a hospital with a beautifully designed lobby. Wide corridors, clear signage, tasteful lighting. But the doors only open if you push a particular spot on the frame, a spot marked by a faint color change that blends into the wall at any angle except dead on. There are no handles. No buttons. No automatic sensors. If you're in a wheelchair, if your hands are full, if you simply can't see the invisible trigger, the door is a wall.

That's what a mouse only web interface is. The visual affordances look fine to the person who already knows to hover and click. But hover and click are learned gestures tied to a specific input device. Pull out the mouse, and you need a completely different contract: a contract where every door has a handle you can reach by moving sequentially through space, every handle responds when you press it, and there's always a light shining on the handle you're standing in front of so you know where you are.

The keyboard is that secondary contract. Tab is the mechanism that moves you from handle to handle. The focus indicator is the light. The key handlers on each control are the action each handle performs. Remove any one of those three, reachability, operability, or visibility, and you've built a wall where a door should be.

Now add the people on the other side of that wall. Screen reader users navigate with the keyboard by default; their software converts the focused element's identity and properties into speech or braille. People with motor disabilities may use a keyboard, a switch device, a sip and puff controller, or a head tracker, all of which emulate keyboard events. Power users who live in the terminal navigate web forms without touching the mouse because it's faster. Someone whose trackpad just died is trying to submit an expense report before the end of the quarter. These are not edge cases. They are your users.

This lesson is about learning to see your interface from the keyboard's perspective. That shift in viewpoint, unplugging the mouse and actually driving through a real flow, is the central skill. Everything else (tabindex semantics, focus styles, skip links) is scaffolding in service of that shift.

What's actually happening.

The three part contract.

Keyboard operability is not one thing. It is three things that must all be true simultaneously:

1. Reachability, Tab gets you to every interactive control, in a sensible sequence, without getting stuck or forced to visit things in a confusing order.

2. Operability, Once focused, the control responds to the expected key. Buttons and links activate on Enter. Buttons also activate on Space. Radio buttons and related groups navigate with arrow keys. Checkboxes toggle on Space. If none of those keys do anything, the control is a decoration with a costume on.

3. Visible focus, At every point in the journey, one element and only one element has a visible focus ring (or equivalent indicator) that stands out from the surrounding content. If you can't see where you are, you might as well be navigating with your eyes closed.

WCAG groups these under the Operable principle. The relevant success criteria are SC 2.1.1 (Keyboard, Level A, all functionality available without a mouse), SC 2.1.2 (No Keyboard Trap, Level A, you can always Tab away), and SC 2.4.3 (Focus Order, Level A, the sequence makes sense), with SC 2.4.7 (Focus Visible, Level AA) covering the visible indicator. These are baseline requirements, not aspirations.

How the browser builds tab order.

The browser walks the DOM in document order, top to bottom, left to right as the HTML is written, and collects every element that is "focusable by default" into a tab sequence. Native interactive elements are focusable by default. That's it. A, a, a, a, none of these are in the tab sequence unless you explicitly add them.

The tab sequence is a live view of the DOM order. If your HTML says button A comes before button B, Tab will hit A then B, regardless of how you've arranged them visually with CSS. That coupling, DOM order drives tab order, is foundational.

tabindex: the dial with three useful positions.

tabindex is an HTML attribute that modifies focusability. It has effectively three meaningful states:

tabindex absent (default), The element follows its native focusability rules. Interactive elements are in the tab sequence. Non interactive elements are not., Adds the element to the tab sequence at its natural DOM position. You use this when you've built a custom interactive widget from a non interactive element and you need it to be reachable by Tab. The presence of this attribute is a code smell worth investigating: it almost always means you've chosen a non semantic element for something that has a semantic equivalent. A that acts like a button should just be a. But there are legitimate uses, a widget built entirely with custom elements, or a scroll container that needs to receive arrow keys., Makes the element programmatically focusable (you can call on it in JavaScript) but removes it from the natural Tab sequence. This is an essential tool for focus management: when you open a modal dialog, you call on a container or heading inside the dialog. That element needs so it can receive focus programmatically, but you don't want it cluttering the normal Tab flow. This is widely used and entirely correct.

tabindex with any positive integer, This is the problem. The way the browser processes positive tabindex values is to sort them in ascending numeric order and visit them all before it starts visiting the natural order elements (those with or native focusability). This means any positive tabindex value tears a hole in the natural reading order. An element with anywhere on the page, in the footer, will be the first thing Tab visits. Elements with go next, then, and only then does the browser start at the top of the document and proceed in DOM order.

A single positive tabindex anywhere on the page jumps the queue, ahead of the entire natural DOM order.

In practice, positive tabindex is almost always used by developers trying to fix a tab order that's already broken, broken because the DOM order doesn't match the visual order. The "fix" of adding positive tabindex values creates a second, competing order that becomes increasingly fragile and impossible to maintain. The real fix is to reorder the DOM so it matches the visual reading order, and then rely on the natural sequence. Positive tabindex is almost always a bug. There are extraordinarily rare situations in very specific widget types where it might be justified; for the purposes of this rung, treat it as always wrong until proven otherwise.

The invisible danger of CSS reordering.

Flexbox and CSS Grid give you order, that place elements visually wherever you want regardless of where they appear in the HTML. This is powerful and genuinely useful for responsive layouts. It is also a focus order time bomb.

Consider a two column layout where the main content should visually appear on the left and a sidebar on the right, but to improve SEO you've put the sidebar HTML first in the document and then visually moved it right with. The visual reading order says: main content first, sidebar second. The tab order says: sidebar first (because it appears first in the DOM), main content second. Screen reader users and keyboard users will visit the sidebar before they encounter the main content, which may be completely disorienting.

The rule is simple but requires discipline: the DOM order should match the visual reading order. Use CSS for visual presentation; let the HTML define the sequence. When you're tempted to use CSS reordering to fix a layout problem, check whether you're creating a tab order mismatch at the same time.

The cardinal sin: outline:none.

Every browser applies a default focus ring to focused elements. It's usually a blue or black outline. It is often visually clunky and may not match your design system. So developers suppress it:

This is the single most common keyboard accessibility failure on the web. It removes the only visual signal that tells keyboard users where they are, with nothing put back. From the perspective of a keyboard user, this is like turning off all the lights in the building. The doors are still there. The handles are still there. You just can't see any of them.

The correct response to "the default focus ring is ugly" is not to remove it but to replace it with something better. A replacement focus style should:
Be visible against both light and dark backgrounds (consider using outline with for flexibility).
Have sufficient contrast between the indicator and its surrounding background (WCAG recommends at least 3:1 for the focus indicator against adjacent colors at AA level under SC 2.4.11, enhanced focus in WCAG 2.2).
Be large enough to actually see, at least two CSS pixels on all sides is a reasonable floor.

A common approach is a solid 2px or 3px outline in a high contrast color, offset slightly from the element boundary:

Note the use of rather than. This is the modern refinement. fires for every focus event, including when a mouse user clicks a button, which briefly gives it a focus ring that looks odd. is smarter: the browser uses heuristics to decide whether the focus ring is actually needed for the current user context. For users navigating by keyboard, it shows. For mouse users clicking buttons, it typically suppresses. This means you can write a strong, clearly visible focus style using without alienating mouse users who find the ring visually noisy. You still need a fallback for browsers that don't support (add a rule as the baseline, then override with ), but support is now broad.

The bottom line: never remove outline without immediately adding something equally visible. Treat any CSS that sets or as a potential bug, and go looking for what replaces it.

Skip links: the first focusable element.

Imagine Tab navigating through a site with a navigation bar containing fourteen links, a search bar, a login button, and a cart icon. Those twenty or so tab stops exist on every single page. Every time a keyboard user loads any page, they must Tab through all of them before reaching the main content. For a user doing this all day, that's an enormous tax.

The fix is the skip link: a link, typically the very first focusable element in the document, that says "Skip to main content" (or similar). When activated, it moves focus to the element (or a targeted id). Keyboard users who want to skip the header can Tab once and press Enter. Mouse users never see it at all because it's visually hidden until focused.

The implementation pattern:

The on the element is important: it allows the element to receive programmatic focus (from the link's activation moving focus there), but doesn't add to the natural Tab sequence. Without it, some browsers will not actually move focus to the element when the link is followed, only scroll it into view, meaning the next Tab will land somewhere unpredictable.

One Tab, one Enter, and the fourteen link nav bar never has to be visited.

WCAG SC 2.4.1 (Bypass Blocks, Level A) requires a mechanism to skip repeated navigation. A visible skip link is the most straightforward implementation.

The three failure shapes.

Beyond and broken tab order, keyboard operability failures cluster into recognizable shapes:

The keyboard dead end. The user Tabs into an element and cannot Tab out. The canonical example is a custom date picker or embedded iframe that captures Tab and never releases it. WCAG SC 2.1.2 (No Keyboard Trap, Level A) is absolute about this: if focus enters a component, the user must be able to exit it with standard keys (Tab, Shift+Tab, or a documented key like Escape). Note: some components legitimately need to trap focus, a modal dialog should trap focus while it's open, to prevent keyboard users from reaching content behind it. But that trap must be intentional, confined to the component's active state, and released when the user presses Escape or activates a close button. An unintentional trap, one from which there is no documented escape, is a Level A failure.

Reachable but not operable. Tab reaches the element. It gets a focus ring. But pressing Enter or Space does nothing. This happens when developers attach interactivity to non interactive elements using only mouse events (onclick in many JavaScript frameworks will fire on keyboard Enter for and, but not for or ). A with a click handler and no keydown or keypress handler is not keyboard operable. It looks focused. It is not operable. The fix is nearly always: use a instead of the. The browser handles all the key event wiring for native elements automatically.

Focus that vanishes or lands on something invisible. After certain interactions, submitting a form, dismissing a notification, navigating a single page application route, the previously focused element is removed from the DOM. Focus then falls back to the element (or to nowhere, depending on the browser). The user has no idea where they are. A related variant: focus moves to an element that's off screen or inside a CSS container, where it exists but can't be seen. The fix requires deliberate focus management: when you remove the element that had focus, decide where focus should go next and move it there programmatically.

The workflow (copy this).

This is the keyboard walkthrough method. Do it manually, without automation, for every primary user flow you own.

Step 1: Define the flow.
Pick one complete user flow, "log in", "add item to cart and check out", "submit a support ticket". Write it down as a numbered list of user intents: (1) open login form, (2) enter email, (3) enter password, (4) submit, (5) land on dashboard.

Step 2: Unplug the mouse.
Physically disconnect or disable the pointing device. This is non negotiable. You cannot simulate keyboard only navigation while the mouse is connected because you'll instinctively reach for it when something is hard. If you're on a laptop, turn off the trackpad.

Step 3: Start at the browser address bar.
Press Tab once. The first thing that receives focus should be the skip link (if the page has one). Press Tab again to move through the page. Note what you see.

Step 4: Navigate through the entire flow.
Use Tab to move forward, Shift+Tab to move backward. Use Enter to activate links and buttons. Use Space to activate buttons and toggle checkboxes. Use arrow keys for radio button groups, select menus, sliders, and any widget that documents arrow key navigation. If you don't know which key a widget expects, that's a finding in itself.

Step 5: Log every anomaly.
For every step where something doesn't work as expected, add a row to the walkthrough log (see artifact below). Categories of anomaly:
Focus indicator missing or invisible
Focus in wrong order relative to visual layout
Key press does nothing
Focus gets stuck (can't Tab away)
Focus lands somewhere unexpected (off screen, hidden element, body)
Control not reachable at all

Step 6: Inspect the DOM for root causes.
For each logged anomaly, open the browser DevTools. Look at:
Whether the element is a native interactive element or a custom one
Whether tabindex attributes are present, and what their values are
Whether CSS is applying or or in a way that affects focusability
Whether JavaScript event handlers cover keyboard events or only mouse events

Step 7: Fix in priority order.
Level A failures (dead ends, unreachable controls, invisible focus) first. Then ordering problems. Then missing skip link. Apply fixes to the code, not to the log.

Step 8: Repeat with fixes applied.
A second walkthrough after fixes verifies nothing was broken and all logged issues are resolved.

Produce the artifact.

Copy this template into a document or spreadsheet. Complete one row per Tab stop or user action in the flow you're testing.

Fill in every row until you've completed the full flow. A "Pass" in every Status cell means the flow is keyboard operable. Keep this log as a living document, re run it after significant UI changes.

Pitfalls.

Pitfall 1: outline: none (or outline: 0) with nothing put back.
The tell: you Tab through the page and at some point your place in the interface simply vanishes. No ring, no underline, no color shift, nothing. DevTools will show something like in a global stylesheet, often written years ago by someone annoyed at the default browser ring.
Fix: Find every instance of or in the stylesheet. For each one, determine whether there is a visible replacement focus style. If not, add one using. The replacement must be visible against the element's background and surrounding content.

Pitfall 2: Positive tabindex values.
The tell: Tab visits things in an order that doesn't match what you see on screen. A footer link gets focus before the header logo. A modal close button gets focus before the modal itself opens. DevTools reveals, scattered across the page, often set by different people at different times with no coordination.
Fix: Remove all positive tabindex values. Then reorder the DOM so the HTML source matches the visual reading order. In most cases the natural tab sequence will immediately become correct.

Pitfall 3: Click handler without keyboard handler on a non native element.
The tell: you Tab to the element, it gets a focus ring (meaning someone added ), but pressing Enter or Space does nothing. The element is visually styled as a button or link but is implemented as a or.
Fix: Replace the element with a native or. The browser handles the key events. If the element truly must be a non native element (rare), add explicit keydown event listeners for both Enter (key code 13) and Space (key code 32) that call the same handler as the click event.

Pitfall 4: Focus order determined by CSS reordering.
The tell: your layout uses flexbox or grid, and the visual order of elements differs from their DOM order. Tab follows the DOM order, not the visual order. Users navigate in a sequence that contradicts what they see.
Fix: Reorder the HTML to match the visual reading order. Use CSS only for fine tuning presentation within that order (margins, padding, visual alignment). If you find yourself writing to move something to the top visually, ask whether that element should simply be first in the HTML.

Pitfall 5: Controls only reachable on hover.
The tell: Tab navigating never reaches a menu item, a tooltip trigger, a card action button, or a table row control. These elements exist in the DOM (sometimes) or are conditionally rendered only when a mouse hover event fires, which means keyboard users can never trigger the render condition.
Fix: Either make the control always present in the DOM (visually hidden is fine, is not), or ensure the keyboard focus state of the parent triggers the same reveal as mouse hover. For reveal on hover patterns, the focused parent should receive styles that show child controls.

Pitfall 6: Modal that lets Tab escape behind it.
The tell: a modal dialog is open, but Tab moves focus out of the modal and into the page behind it. The modal is visually blocking the background, but keyboard users can reach and activate things behind it.
Fix: implement a focus trap, while the modal is open, Tab and Shift+Tab must cycle within the modal's focusable elements only. On Escape (or activating the close button), the modal closes and focus returns to the element that triggered it. This is covered in depth in Rung 7, but recognizing the failure shape is the Rung 3 skill. The quick version: listen for Tab on the last focusable element in the modal and redirect it to the first; listen for Shift+Tab on the first and redirect to the last.

While the modal is open the trap holds focus inside it, but the exit is always documented and always works.

Terms used.
DOM (Document Object Model), The browser's in memory tree representation of the HTML document. Tab order follows DOM source order by default.
Keyboard operability, The property of an interface where all interactive functionality is available using a keyboard alone, with no requirement for a pointing device.
Tab order, The sequence in which focusable elements receive keyboard focus as the user presses Tab (forward) or Shift+Tab (backward).
Focus indicator, A visible visual signal, typically an outline, ring, underline, or color change, that shows which element currently has keyboard focus.
focus visible, A CSS pseudo class that matches an element when the browser determines that showing a focus indicator is appropriate for the current input modality (keyboard navigation), without showing it for mouse clicks where it would look noisy.
tabindex, An HTML attribute controlling whether and how an element participates in keyboard focus. Value adds the element to the natural DOM order sequence; value makes it programmatically focusable but not Tab reachable; positive values create an explicit priority order that almost always causes bugs.
Skip link, A visually hidden link, placed as the first focusable element on a page, that allows keyboard users to jump past repeated navigation directly to the main content. Required by WCAG SC 2.4.1 (Bypass Blocks, Level A).
Reading order, The sequence in which content is intended to be encountered, matching the visual layout's left to right, top to bottom flow (in LTR languages). DOM order should match reading order so keyboard navigation is predictable.
Keyboard dead end, A state where focus enters an element or component and cannot be moved away with standard keyboard keys (Tab, Shift+Tab, Escape). A Level A failure under WCAG SC 2.1.2 (No Keyboard Trap).
Roving tabindex, A focus management pattern for composite widgets (tab panels, toolbars, radio groups) where only one item at a time has (and is thus in the Tab sequence) while all others have. Arrow keys move the active item and shift which element holds. Covered in depth at Rung 7.
POUR, The four accessibility principles from WCAG: Perceivable, Operable, Understandable, Robust. Keyboard operability lives under the Operable principle.
WCAG, Web Content Accessibility Guidelines. The internationally recognized technical standard for web accessibility, organized into success criteria with conformance levels A, AA, and AAA. Level AA is the common compliance target.
Success criterion, An individual, testable requirement in WCAG. Each criterion has a conformance level (A, AA, or AAA).
Conformance level (A / AA / AAA), The severity/priority tier of a WCAG success criterion. A is the minimum baseline; AA is the common legal and organizational target; AAA is the highest but not required in full.
Assistive technology (AT), Software or hardware that adapts a computer interface for people with disabilities. Screen readers, switch devices, head trackers, sip and puff controllers, and braille displays are all assistive technologies.
Screen reader, An assistive technology that converts on screen content to synthesized speech or braille output, used primarily by people who are blind or have low vision. Screen readers navigate the interface using keyboard events.
Operable, One of the four POUR principles. Content must be operable: all functionality must be available from a keyboard, users must have enough time to interact, content must not cause seizures, and navigation must be provided to help users find content.

Going deeper.

Read:
WCAG success criteria 2.1.1 (Keyboard), 2.1.2 (No Keyboard Trap), 2.4.1 (Bypass Blocks), 2.4.3 (Focus Order), 2.4.7 (Focus Visible), and 2.4.11 (Focus Appearance) are the specific checkpoints this lesson maps to. Read each criterion and its understanding document at w3.org, the understanding documents contain the failure techniques that give you concrete test cases.
The WAI ARIA Authoring Practices Guide (APG) at w3.org/WAI/ARIA/apg has keyboard interaction patterns for every widget type. Even at Rung 3 it's worth scanning to understand what expected key behavior looks like for selects, radio groups, and disclosure widgets.

Practice:
Pick any publicly available site with a navigation header and a form. Disable the mouse. Complete one end to end task (search for something, fill in a contact form). Fill in the walkthrough log honestly.
Run the browser DevTools' accessibility panel while Tab navigating and watch which element gets highlighted in the DOM as you Tab. This builds the mental model of how Tab order and DOM order connect.
Search your own codebase (or a codebase you're learning) for, and positive tabindex values. Count how many you find. That number is a rough proxy for keyboard accessibility debt.

Bridge to Rung 4:
Rung 3 makes the interface reachable and operable. But "reachable" is not the same as "intelligible." When a keyboard user (or screen reader user) Tabs to your custom button or input, their assistive technology will announce what it found, and what it announces comes from the control's accessible name. An icon button with no label is technically focusable and operable, but announces as nothing. A color coded status badge that keyboard users can Tab to says nothing about what the colors mean. Rung 4 takes you into the accessible name computation, how the browser decides what to call a control, and into contrast ratios and the rule that color must never be the sole carrier of meaning. The two rungs together make a control that is both reachable and understandable.


Part 10. Focus Trap Aria.

Focus management & ARIA.
Keyboard users and screen reader users navigate your UI through focus and announcements, if you mismanage either, they're locked out entirely, no matter how good the visual design looks.

Intuition.

Think of focus like a spotlight on a stage. When you open a curtain (a modal), the spotlight must jump to the new scene immediately, it can't linger on props behind the curtain. While the scene plays, the spotlight is trapped: actors only accept direction within that scene. When the curtain closes, the spotlight snaps back to exactly the spot it left, the seat the director was last pointing at.

Screen readers add a narrator who reads whatever the spotlight lands on. But for status updates that happen off to the side, "your file saved", "3 new messages", the narrator needs a live region: a designated corner of the stage that the narrator is always watching, even when the spotlight is somewhere else.

What's actually happening.

Focus trap, When a modal opens, keyboard users pressing Tab must stay inside the dialog. The browser doesn't enforce this automatically. You query all focusable descendants (buttons, inputs, links, anything with ), then intercept Tab and to cycle within that set. When Tab reaches the last item, it wraps to the first; on the first wraps to the last.

Return focus, The element that triggered the modal (your "Open modal" button) must regain focus when the dialog closes. Store a ref to it before opening; call after the dialog unmounts. Without this, keyboard users are dropped at the top of the document and have to re navigate to where they were.

Escape, The WAI ARIA pattern for dialogs mandates Escape to close. Listen on document while the modal is mounted; close and return focus on that key.

ARIA dialog semantics, The wrapping the dialog needs, tells assistive technology this is a modal dialog widget., tells modern screen readers to hide background content (so users aren't confused by content they can hear but can't interact with)., points to the dialog's heading so SRs announce "Subscribe to updates, dialog" when focus moves in.

Live regions, An region is a DOM node the screen reader watches passively. When its text changes, the SR announces the new content without moving focus. Two politeness levels, wait until the user pauses, then announce. Use for non critical updates (save confirmations, data load completions)., interrupt immediately. Use sparingly, only for errors or genuinely urgent alerts., when any part changes, read the whole region (not just the diff). Critical for short status messages.

The timing trick: set the region's content to first, then set the real text after a small delay (≈ 100 ms). Some SRs ignore a mutation that happens immediately after the element appears; the reset then set pattern reliably triggers the announcement.

Walkthrough.

The PoC has two independent sections.

Focus trap section, Click "Open modal". The dialog appears with and pointing to its. Focus moves automatically to the first focusable element inside (the email input). Press Tab repeatedly, focus cycles through the email input, Subscribe, Cancel, and the no close button, then wraps back to the email input. It never reaches the "Open modal" button behind the backdrop. Press Esc (or Cancel, or no ), the dialog closes and focus returns to the "Open modal" button. The three attribute callout cards explain what each ARIA attribute contributes.

Live region announcer section, Type a message, choose a politeness level (polite waits for a gap in speech; assertive interrupts), choose a visual variant (info/success/warning), and click Announce. Two hidden s with and sit in the DOM at all times (they have the class, visually hidden but present). Clicking Announce writes the message to the appropriate region after a short reset delay, triggering the SR. The announcement log below shows the last six announcements, newest first, with the politeness label. The four ARIA attribute cards at the bottom explain each attribute's meaning. If you have VoiceOver (macOS: ) or NVDA active, you'll hear the announcements without any focus change.

Edge cases handled: Escape is cleaned up when the modal closes (no stale listener). Return focus uses requestAnimationFrame so the button is focusable again before is called. The live region timeout is cleared on re announce to prevent overlapping writes.

Tools.
useFocusTrap (custom hook), the hook in this PoC: queries FOCUSABLE selectors on mount, intercepts Tab/Shift+Tab, and cleans up on unmount. Use this pattern (or a library like ) in every modal, drawer, or popover.
/, native browser attributes; no library needed. Set on a visually hidden element that's always in the DOM. Use polite for status, assertive for errors.
WAI ARIA Authoring Practices Guide (APG), aria at.w3.org, the authoritative keyboard and ARIA patterns for every widget, including the dialog pattern used here.
VoiceOver (macOS / iOS), built in SR, to toggle. Use when testing macOS/iOS support or verifying live region announcements; open the VoiceOver Utility to see the accessibility tree live.
NVDA (Windows, free), the most used Windows screen reader. Test with Chrome + NVDA as the real world baseline for Windows SR behavior.
Chrome DevTools becomes Accessibility panel, inspect any element's computed role, name, description, and full accessibility tree. Open DevTools becomes Elements becomes Accessibility tab. Use whenever an ARIA attribute doesn't seem to work.
axe DevTools browser extension, automated a11y audit; flags missing labels, invalid ARIA usage, insufficient contrast. Use as a first pass before manual SR testing; a passing axe score is necessary but not sufficient.
Chrome DevTools becomes Sources becomes Event Listeners, inspect which keydown listeners are attached to document. Use when focus management bugs appear and you need to see if Escape or Tab intercepts are wired correctly.
/, production libraries that implement the full APG dialog pattern (including inert polyfill for background content). Prefer them over a hand rolled trap in production; use this PoC's implementation to understand what they do under the hood.


Part 11. Accessible Names Color Contrast.

Lesson 4, Accessible Names, Color, and Contrast.
A role without a name is a locked door with no sign: every control must announce what it does, not just what kind of thing it is, and color must never be the only key.

Tier: Novice Lesson handle: A names and color audit table covering every control's computed accessible name and every color only signal with a redundant cue added, plus contrast pass/fail for each text and meaningful UI pairing.

Intuition.

Picture yourself calling a company's phone menu. An automated voice says: "For option one, press one. For option two, press two. For option three, press three." You have no idea what any of the options do. You know there are buttons, three of them, but the buttons have no labels. You either hang up in frustration or mash keys at random.

That is exactly what a screen reader user hears when they land on a toolbar full of icon buttons that have no accessible names. The screen reader announces "button, button, button", the role is there, the interactive element is there, but the name is absent. The user knows something is pressable. They have no idea what pressing it will do.

Now layer on a second problem. Imagine that same phone system uses audio tones instead of words for some information: a high beep means you have a new message, a low beep means you don't. If you're hard of hearing, or if you're calling from a noisy street, the tonal difference disappears entirely. The system is conveying meaning through a single sensory channel, sound pitch, and if that channel is degraded or unavailable, the information is lost.

That is the color alone problem. When your form uses red text for errors and green text for success and nothing else distinguishes them, a user who cannot distinguish red from green, roughly one in twelve men of Northern European descent has some form of red green color vision deficiency, gets no signal at all. The meaning is encoded in a channel they cannot receive.

These two problems, the unnamed control and the color only signal, are among the most common accessibility failures on the web, and they are also among the most fixable. Unlike complex keyboard interaction patterns or ARIA widget construction, both problems have mechanical solutions: a computation you can follow to supply the name, a checklist you can apply to find every color only cue. This lesson teaches you both.

What's actually happening.

The accessible name computation: a defined precedence.

When a screen reader encounters an interactive element, it needs to announce a name for it. Not the visual label you can see, assistive technology (AT) cannot read pixels. It needs the computed accessible name, a string value that the browser calculates by walking through a specific algorithm defined in the Accessible Name and Description Computation specification.

The algorithm is a precedence chain. The browser tries each technique in order and stops at the first one that produces a non empty string. Understanding the order matters because it tells you which technique wins when multiple are present, and it tells you which techniques are actually reliable.

1. The attribute, highest priority

points at one or more other elements by their IDs. The browser collects the text content of those elements and concatenates them into the name. Because it references visible text on screen, it provides a name that is simultaneously available to sighted and non sighted users. It also survives translation tools, because the referenced text is real content. When you use, you are saying "the name for this control is already written on the page, right there."

Example: a dialog's close button labelled by the dialog's heading, the button name changes automatically if the heading changes, because they're linked.

2. The attribute

provides a name string directly in the markup. It overrides the element's visible text content. This makes it powerful and dangerous in equal measure. Powerful because it lets you give a name to something that has no visible text (an icon button). Dangerous because the name it provides is invisible, if a sighted user and a screen reader user are both looking at the same button, they may be hearing different names, which makes support conversations confusing and can break voice control software where users speak the name they see.

Use when there is genuinely no visible text to use or reference. If there is visible text you could point at with, prefer that.

3. Native label mechanisms, the element

For form inputs, the element is the canonical naming mechanism. A can be associated with an input either by wrapping it (the label wraps both its own text and the input) or by using a for attribute that matches the input's id. When associated, clicking the label moves focus to the input, a usability bonus, and screen readers announce the label text as the input's name.

This is the right tool for form fields. It requires no ARIA, it is universally supported, and it provides the click to focus behavior as a bonus.

4. Visible text content of the element itself

For buttons and links, the text content inside the element is used as the name. A gets the name "Save changes" automatically. This is the simplest and most robust case: the name is the content. No extra attributes needed.

For images used as buttons ( or inside a ), the alt attribute provides the text content that feeds into the name. An with inside a gives the button the name "Print document."

5. The title attribute, weak last resort

If nothing else provides a name, the browser falls back to title. The title attribute is unreliable as a name source for several reasons: it is typically surfaced as a hover tooltip, which means keyboard users and touch users may never see it; some screen readers announce it, some don't, some announce it only in certain modes; and its behavior varies across browser and AT combinations. Treat title as a supplementary hint, never as your naming strategy.

First non empty wins. The chain stops.

If produces a string, the browser uses it and ignores everything else. If it's empty, it tries. And so on down the chain. This means if you put an on an element and the referenced element has no text, you get an empty name, not a fallback to the next technique. An empty suppresses the fallback. Always verify the referenced element actually has content.

First non empty technique wins and the chain stops there, an empty does not fall through to the next step.

The accessible description: a companion, not a replacement.

The accessible name identifies the control. The accessible description provides supplementary information about it, a hint, a constraint, an error message. These are two separate things announced in sequence: name first, then role, then state, then description.

works like in structure, it references other elements by ID, but it feeds the description rather than the name. Screen readers typically announce descriptions after a brief pause following the name. The description might say "Must be at least eight characters" after the name "Password."

Do not use when you mean. A description is supplementary. The name is mandatory. An input that has only a description and no name is still unnamed.

Screen readers announce these in a fixed order, a description never substitutes for a missing name.

Common name failures.

The icon only button. A containing only an SVG icon or an icon font character. The text content is empty or is a unicode glyph with no semantic meaning. The screen reader announces "button", role, no name. Fix: add (or whatever the action is), or add a visually hidden text span inside the button using a CSS clip technique that hides text visually while keeping it in the accessibility tree.

The input without a label. A text field with no associated, no, no. The screen reader announces "edit text", or sometimes just the input type. The user has no idea what to type. Fix: always use a. If the design calls for no visible label (a search bar inside a search context, for example), at minimum use, but push back on the design, because visible labels reduce errors for everyone.

The "click here" or "read more" link. Link text that describes the action (clicking) rather than the destination. Out of context in a screen reader's links list or rotor, where users can navigate to all links on a page without surrounding prose, "click here" is meaningless. Fix: write link text that describes the destination or purpose: "Read the full report on Q3 revenue."

The image button with no alt. An or containing an where the image has. The name is empty. Fix: give the image a descriptive alt attribute that names the action.

The placeholder as label. A text input with no whose placeholder attribute says "Email address." The placeholder disappears the moment the user starts typing. The user forgets what the field is for. Screen readers' handling of placeholder as label is inconsistent and often poor. Placeholder is hint text, not a label. Fix: use a real.

Contrast: measurable, not eyeballed.

Contrast is the luminance difference between a foreground color and its background, expressed as a ratio from 1:1 (identical, invisible) to 21:1 (black on white, maximum). The ratio is calculated from the relative luminance of each color, a formula that accounts for the fact that human eyes perceive brightness non linearly, with green contributing more to perceived brightness than red or blue.

The key insight is that contrast is a measurement, not an opinion. "This gray looks fine to me" is not an argument. A color pairing either meets the required ratio or it does not. There are calculators and browser devtools panels and automated checkers that will tell you exactly.

Text contrast thresholds. Normal text (below a certain size and weight threshold) requires a higher contrast ratio than large or bold text. Large text, generally defined as text at or above roughly 18 point (24 CSS pixels) at normal weight, or roughly 14 point (approximately 18.67 CSS pixels) at bold weight, is easier to read at lower contrast because its letterforms are larger and more legible. The well known AA requirement for normal text is 4.5:1. Large text has a 3:1 threshold at AA. These are the most commonly referenced figures in the field.

AAA targets are higher and are generally treated as aspirational rather than mandatory, but worth knowing: they require higher ratios that effectively mean you need very dark text on very light backgrounds or vice versa.

Non text contrast. Interface components and their states, borders that indicate a field is interactive, icons that convey information, the track and thumb of a slider, also need to meet a contrast ratio against their adjacent colors. A light gray text field border on a white background may be invisible to a low vision user even if the text inside is perfectly legible. The threshold for non text components at AA is 3:1.

Focus indicators. The visible ring or outline that shows which element has keyboard focus is a non text UI component. It must meet contrast requirements. A browser's default blue outline on a white background typically passes. A thin dotted outline on a dark themed site may not. Many designers suppress the default focus ring for visual reasons without providing an accessible replacement, this is both a contrast failure and a keyboard operability failure.

Disabled states. Disabled controls are often exempted from contrast requirements in the standard, on the theory that they're not operable and the low contrast communicates inactivity. This is worth knowing, but be cautious: users who cannot perceive the low contrast disabled state may spend time trying to interact with an inoperable element. Consider whether the disabled affordance actually communicates its purpose, and test with real users when possible.

The applicable ratio depends on whether the element is text, its size and weight, and whether it's exempt as disabled.

Color is never the sole information channel.

This principle is sometimes called "color is not alone." Meaning must always be communicated through at least one non color channel in addition to color. Color can be one of those channels, it is fast and intuitive, but it cannot be the only one.

Error and success states. Red text or a red border to indicate an error, without an error icon, without error message text, without any other differentiator, is invisible to someone with red green color blindness. Add an icon (an exclamation circle for error, a checkmark for success) and always pair it with a text message. The color is then a third reinforcing cue, not the first and only cue.

Status indicators. A green dot meaning "online" and a gray dot meaning "offline", distinguishable only by color. Fix: add a label ("Online" / "Offline"), or use different shapes (circle / square / triangle), or combine both.

Charts and graphs. A pie chart with six slices differentiated only by color. A user with color blindness, or a user printing in grayscale, or a user viewing a photocopied document, cannot distinguish the slices. Fix: add direct data labels on the slices, use different fill patterns (hatching, dots, cross hatching), or add a legend that can be read independently.

Links in body text. Blue, underlined links in body text are distinctive in two ways: color and underline. If you remove the underline and rely on color alone to signal "this is a link," you've broken the non color cue. Links must be distinguishable from surrounding text by a means other than color, the underline is the classic solution. If you want a different design treatment, you need another non color differentiator like bolding, an icon, or a visible border on hover and focus.

Required fields. A red asterisk on required fields is a common pattern. If the asterisk is the same color as optional field labels but red, the only differentiator is color. Fix: the asterisk should be present regardless, and ideally there is also a text legend (" Required") and the word "Required" or "(required)" near the field, or you mark optional fields with "(optional)" text instead of using color coded asterisks.

Who this serves and why.

Color vision deficiency is not rare. Red green deficiency alone affects a meaningful fraction of the male population in many demographic groups. But color alone problems are not limited to color blindness.

Low vision users may have reduced ability to perceive color distinctions even when their color vision is technically intact. Users in high ambient light environments, outdoors in sunlight, see washed out, lower contrast screens. Users with aging displays may see shifted or desaturated colors. Users who print pages or use high contrast modes or forced color modes (Windows High Contrast, for example) may see color stripped entirely, leaving only luminance differences and shape distinctions.

Low contrast text affects a wide population: users with low vision, users reading in suboptimal lighting, users on lower quality screens, users with cataracts or other conditions that reduce overall perceived contrast. The 4.5:1 ratio for normal text is not an arbitrary number, it reflects research on legibility for users with moderately reduced contrast sensitivity.

The underlying principle is robust design: encoding information in multiple channels means the signal survives channel degradation. This is the same logic as belt and suspenders engineering. Any single channel can fail.

The workflow (copy this).

This workflow produces the audit artifact. Run it against a single component, a single page, or a whole product, the steps are the same at any scale.

Step 1: Enumerate all interactive and meaningful elements.

Go through the component or page and list every element that is either interactive (buttons, links, inputs, custom widgets) or carries meaningful information (icons, status indicators, badges, chart elements). You are building a roster. Do not skip elements that look obvious, the audit is systematic, not intuitive.

Step 2: Determine the computed accessible name for each interactive element.

For each element, follow the precedence chain: Does it have? Does that reference resolve to non empty text? If yes, that's the name. If no, does it have? If yes, that's the name. Is it a form input with an associated? If yes, that's the name. Does it have text content or an alt bearing image? If yes, that's the name. Is there a title? That's the last resort name.

If none of these produce a non empty string, the element is unnamed.

You can also use browser devtools to inspect the accessibility tree directly, Chrome's Elements panel has an "Accessibility" tab that shows the computed name, role, and description for any selected element. This is faster than manual analysis for elements with complex markup.

Step 3: Evaluate each name.

Is the name empty? It fails, add a name. Is the name generic ("button," "link," "image")? It fails, the text content or label is missing or unhelpful. Is the name descriptive of the control's purpose in context? It passes. Is the name the same as visible text? Good, no divergence for voice control users. Is the name invisible  but the element has no visible text? Acceptable, but flag for design review.

Step 4: Enumerate every place color conveys meaning.

Go through your element list again and ask: would this element still communicate its intended information if you printed it in black and white? If no, if the color is doing essential work, mark it as a potential color only signal.

Focus on: error/warning/success states, status indicators (online/offline, active/inactive), required field markers, category or type labels, chart/graph series, links in body text, progress or completion indicators, highlighted or selected states.

Step 5: Evaluate each color only signal and add redundant cues.

For each flagged element, identify what non color cue is already present (if any) and what needs to be added. An error state that already has an icon and text message is fine, color is one cue among three. An error state that is only a red border on an input needs at minimum a text message below the input.

Document what was there and what you added or recommended.

Step 6: Measure contrast for each text/background pairing and each meaningful non text element.

Use a contrast checker tool (browser devtools, a plugin, a standalone calculator). For each pairing:
Identify the exact foreground and background colors (use the eyedropper on the actual rendered page, not the design spec, because rendering can shift values).
Note whether the text is normal or large/bold.
Record the ratio and whether it meets the applicable threshold.

Repeat for non text UI components that convey information: icon colors against their backgrounds, interactive border colors against their adjacent background, focus indicator colors against their background.

Step 7: Compile the audit table and prioritize fixes.

Group findings by type: missing names, color only signals, contrast failures. For each finding, note the element, the current state, and the recommended fix. Severity order for names: empty name on interactive element is critical (renders the control completely useless to AT users). For color: color only error states are high (functional accessibility failure). For contrast: normal text failures are high, large text failures are medium, non text component failures are medium.

Produce the artifact.

Pitfalls.

Pitfall 1: Placeholder as label

The tell: an input has no, no, no, only a placeholder attribute like. The designer intends it as the label. The developer shipped it as the label.

Fix: add a real element. The placeholder can remain as a hint of expected format, "e.g. Jane", but it must not be the only name source. If the design calls for no visible label above the field, use at minimum, and push back on the design: visible labels reduce errors for all users, not just AT users.

Pitfall 2: title as the only name

The tell: the element has no, no, no visible text content, but does have. The developer assumes title is equivalent to a label.

Fix: replace title with for naming interactive elements. title is tooltip text. Its behavior as a name fallback is inconsistent across AT combinations. If you want to provide a tooltip as a hint for sighted users and a name for AT users simultaneously, use for the name and a tooltip mechanism for the visual hint, do not conflate the two.

Pitfall 3: Generic link text

The tell: links with text like "click here," "learn more," "read more," "details," or "here" scattered through body content. Individually in their surrounding prose they may seem clear. Out of context in a screen reader's links list, they are indistinguishable from each other.

Fix: write link text that describes the destination or purpose. "Learn more about our refund policy" is clear out of context. "Learn more" is not. If the design requires short visible link text for visual reasons, use to provide a fuller name, but note this creates a divergence between visible and announced text, which can confuse voice control users who speak what they see.

Pitfall 4: Red and green as the only differentiators

The tell: error messages are red, success messages are green, and the only visual difference between the two states is the color. There is no icon, no prefix word ("Error:" / "Success:"), no shape difference.

Fix: add at minimum a text prefix ("Error:" or "Success:") and ideally an icon (exclamation triangle or checkmark) that is distinguishable by shape. The color can remain as a third reinforcing cue, it is fast and intuitive for users who can perceive it. But it must not be the only cue.

Pitfall 5: "Subtle" gray text that fails contrast

The tell: secondary text, captions, placeholder text, hint text, or metadata styled in a light gray, chosen because it looks "subtle" and "de emphasized" against a white background. The designer eyeballed it and it "looks fine." The contrast ratio is 2.8:1.

Fix: measure it. Accept only what meets the applicable threshold. If the element is normal sized body text, it needs 4.5:1. A gray that looks subtle but passes contrast is possible, it just needs to be a noticeably darker gray than what designers typically reach for by eye. A useful heuristic: if you're reaching for a gray lighter than roughly number 767676 on white, measure it before shipping.

Pitfall 6: Assuming disabled state contrast is always exempt

The tell: disabled buttons, inputs, and links are styled with very low contrast, light gray text on a light gray background, with the reasoning that "disabled controls are exempt from contrast requirements." The exemption exists, but it is narrow.

Fix: understand what you're exempting. The exemption applies to controls that are genuinely non functional and where the low contrast is itself the signal of inactivity. If your disabled state is so low contrast that users cannot tell the element exists, you may be creating a different problem, users who cannot perceive the element at all may spend time searching for a control that is right in front of them. Consider whether "visually de emphasized but still legible" serves users better than "nearly invisible." The standard gives you the exemption; good UX judgment may lead you not to use it.

Pitfall 7: Forgetting the focus indicator contrast

The tell: a custom focus ring is designed, maybe a thin blue outline, or an offset ring in the brand color, and it looks good in the mockup on a white background. But the product has dark themed components, and on dark backgrounds the same focus ring color has a 1.8:1 contrast ratio against the background.

Fix: test focus indicator contrast against all backgrounds it may appear on. The focus indicator needs to meet non text contrast requirements (3:1). A focus ring that is visible on white but invisible on dark blue is a keyboard operability failure for that portion of the interface. Consider a double ring (inner light, outer dark) or a high contrast solid ring that passes in all contexts.

Terms used.
Accessible name: The text string the browser computes for an element that assistive technology announces as the element's label. Calculated via the accessible name computation algorithm.
Accessible name computation: The defined algorithm that determines an element's accessible name by checking a precedence chain, then, then native label mechanisms, then text content or alt, then title.
aria label: An attribute that provides a direct text string as an element's accessible name, overriding visible text content. Use when there is no visible text to reference.
aria labelledby: An attribute whose value is one or more element IDs; the browser collects and concatenates the text content of those elements to form the accessible name. Higher priority than.
aria describedby: An attribute whose value is one or more element IDs; the browser collects and concatenates the text content of those elements to form the accessible description, supplementary information announced after the name.
Accessible description: Supplementary text associated with a control via, announced by screen readers after the name and role. Used for hints, constraints, and error messages.
Contrast ratio: A numerical measure of luminance difference between a foreground color and its background, ranging from 1:1 (identical) to 21:1 (black on white). Calculated from the relative luminance values of each color.
Color is not alone: The principle that meaning must never be conveyed by color as the sole distinguishing channel. At least one non color redundant cue (shape, icon, text, pattern) must also be present.
Label: A element in HTML that provides a visible, programmatically associated name for a form input. Associated via the for attribute matching the input's id, or by wrapping the input.
Placeholder: The placeholder attribute on an input, which provides hint text that appears when the field is empty and disappears when the user types. Not a substitute for a.
Role: The semantic type of an element as exposed in the accessibility tree, "button," "link," "textbox," "checkbox," etc. Tells AT what kind of thing the element is, but not what it does specifically in this context.
Alt text: The alt attribute on an element, providing a text alternative for the image. For images inside interactive elements, the alt text feeds into the computed accessible name.
Assistive technology (AT): Software or hardware that users with disabilities use to access digital content, screen readers, braille displays, switch access devices, voice control software.
Screen reader: A type of AT that converts on screen content to speech or braille output, navigating the accessibility tree rather than the visual rendering.
Accessibility tree (AX tree): A parallel data structure derived from the DOM that exposes the semantic role, name, state, and other properties of each element for AT to consume.
Forced colors / High Contrast mode: An operating system setting (most commonly on Windows) that overrides page colors with a limited, high contrast palette, often stripping CSS defined colors entirely. Color only signals that rely on specific hues disappear in this mode.
Non text contrast: The contrast requirement that applies to UI components (icons, borders, chart elements) and their states, as distinct from the contrast requirement for text. Applies when the component conveys information.

Going deeper.

Read:
The W3C Accessible Name and Description Computation specification, dry but authoritative, and reading it once will settle all arguments about precedence. The key algorithm is a tree traversal, and understanding it will prevent hours of debugging.
The WCAG Understanding documents for Success Criteria related to naming (1.1.1 Non text Content, 2.4.6 Headings and Labels, 4.1.2 Name, Role, Value) and color (1.4.1 Use of Color, 1.4.3 Contrast Minimum, 1.4.11 Non text Contrast). The Understanding docs explain the why behind the numbers, which makes the requirements stick.

Practice:
Take any real product, a web app you use daily, and open the accessibility tree in Chrome DevTools (Elements panel, Accessibility tab). Walk every button on one screen. Note every one whose name is empty, generic, or diverges from its visible label. You will likely find multiple failures within minutes.
Take the same screen and use a grayscale filter (browser extension, OS color filter, or applied to the page via devtools) and ask yourself which information you can no longer tell apart. Every distinction that disappears is a color only signal.
Pick three text/background color pairings from your current project and run them through a contrast calculator. Record the ratios before you know whether they pass. The goal is to build intuition for where your eye is fooled.

Bridge to Rung 5, Judicious ARIA and the Five Rules:

So far in this ladder, you have worked with native HTML: semantic elements that map correctly to the accessibility tree, elements that associate names to inputs, visible text content that becomes button names. Native HTML handles a wide range of UI. But modern interfaces contain components that have no native HTML equivalent, tab panels, tree views, comboboxes, date pickers, modal dialogs, disclosure widgets. For these, the naming techniques you know are necessary but not sufficient: you also need ARIA roles, states, and properties to expose the right semantics to AT.

ARIA is powerful and hazardous in equal measure. Applied correctly, it fills the gap between what native HTML can express and what the interface actually does. Applied carelessly, it corrupts the accessibility tree and makes the interface worse than if ARIA had never been added. Rung 5 teaches you the Five Rules of ARIA, the foundational constraints that prevent ARIA from becoming a liability, and shows you when and how to add it judiciously.


Part 12. Form Error Announcement.

Form error announcement.
Forms are the primary way users accomplish goals on the web, and validation errors are invisible to screen reader users unless you wire the right ARIA attributes to the right elements.

Intuition.

Picture a sighted user and a blind user filling out the same form. The sighted user sees the red border, the error icon, the red text under the field, all at a glance. The blind user hears only what their screen reader (AT, or Assistive Technology) reads aloud. If you haven't connected the error text to the input with code, the AT is silent. The user has no idea what went wrong, or even that something did.

The fix isn't visual redesign. It's a handful of ARIA attributes that wire the parts the browser already renders to the AT's reading order.

What's actually happening.

A screen reader doesn't see your CSS. It reads the accessibility tree, a structured representation of the DOM that browsers build from semantic HTML and ARIA attributes. To make a form error accessible, you need four pieces to work together:

1. Label association, paired with links the label text to the control. When the input receives focus, the AT reads the label. A or used as a label creates no such link; the AT reads nothing.

2., tells the AT this field must be filled. The AT announces "required" when the user focuses the field, so they know before they skip past it.

3., signals that the current value is invalid. Set this only after the user has attempted to submit or blur the field, setting it on load is noisy and unhelpful. The AT announces "invalid entry" when the user re focuses the field.

4., points to one or more elements whose text will be read after the label when the field is focused. Set it to the id of the error paragraph. Now when the user tabs back to the invalid field, they hear: "Full name, required, invalid entry. Full name is required.", the label, the states, and the error text, in order.

on the error paragraph gives you an extra guarantee: as soon as the element appears in the DOM, the AT interrupts and reads it immediately, no need for the user to re focus. This catches on submit error injection.

+ on a container lets you announce overall form status (success, general errors) without moving focus. polite waits for the user to finish what they're doing; assertive interrupts, use assertive only for time critical emergencies.

Walkthrough.

The PoC renders two versions of the same sign up form, switchable at the top. Submit either form empty to trigger validation.

Accessible form:
Every has an id and a paired, the AT reads the label on focus.
Every required field has.
After submit, fields with errors gain and pointing to their error paragraph.
Each error paragraph has, the AT reads the error text the moment it appears.
A holds an overall status message ("Form has errors." or "Account created!") that the AT reads politely without disrupting the user.
The password toggle button has / so the icon only button isn't a mystery to AT users.

Inaccessible form:
Labels are elements, no htmlFor, no id on inputs, the AT cannot associate them.
No, or anywhere.
Errors are plain elements with no role, never announced.
No live region, submit result is silent to AT.
Password toggle has no, the AT announces "button" and nothing else.

The ARIA attribute diff table on the right updates live to show which attributes are present or absent in the current mode.

To hear the real difference: enable VoiceOver (macOS: ) or NVDA (Windows: ), tab into the form, submit it empty, and listen. In accessible mode, each error is announced as you tab back to the field. In inaccessible mode, the AT is silent after validation, a sighted user and a blind user have a completely different experience.

Tools., the single most impactful change in form accessibility; use it on every input, select, and textarea., signals required state to AT without visual only asterisks; pair with an visual asterisk to avoid redundancy., marks a field as failing validation; set it only after the user has interacted or submitted, not on initial load., links supplementary text (error, hint, character count) to a field; the AT reads it after the label and role., causes the AT to announce an element's text immediately when it appears; use for error messages injected after submission or async validation.
/, announces non urgent updates (success messages, status) without moving focus; prefer polite over assertive for forms.
on icon buttons, any button whose visible content is an icon alone needs an; otherwise AT reads only "button".
React useId, generates stable, unique IDs for label/input pairing in components that may render multiple times; avoids manual id collisions.
axe DevTools (browser extension), automated accessibility scanner; run it after adding validation to catch missing labels, ARIA mismatches, and contrast issues without a screen reader.
Chrome DevTools becomes Accessibility panel, inspect the live accessibility tree for a selected element; shows computed label, role, description, and ARIA state exactly as AT sees them.
VoiceOver (macOS, built in), enable with; use Tab to move between form controls and hear how errors are announced; the gold standard for Safari + macOS.
NVDA (Windows, free), the most common screen reader on Windows; test in Firefox or Chrome to cover the majority of AT users.
Lighthouse (DevTools becomes Lighthouse tab), runs an accessibility audit and scores label, ARIA, and contrast issues; fast first pass before manual testing.


Part 13. Judicious Aria.

Lesson 5: Judicious ARIA and the Five Rules.
ARIA changes what's announced, nothing else: slapping on a makes a screen reader say "button" while the element stays completely dead to keyboard users, and that broken promise is worse than silence.

Tier: Intermediate Lesson handle: An ARIA disposition table for an over ARIA'd component, each attribute tagged delete for native / keep+complete, with before/after announcement documented.

Intuition.

Imagine a theater where half the audience is blind. The director hires a narrator whose only job is to read the stage directions aloud, "a door opens," "the villain smirks," "the hero stands up." The narrator describes what's happening; they do not move any props or operate any machinery themselves.

ARIA is that narrator.

When the narrator says "a button appears," the audience reaches out expecting to be able to press it. If pressing it does nothing, because the prop department forgot to wire up the mechanism, the narrator has actively lied. The audience now trusts the show less than if the narrator had said nothing at all. A plain, unannounced wooden box that does nothing is neutral. A box announced as a button that does nothing is a broken contract.

This is the central truth of ARIA: it is a purely semantic layer. It edits the script the narrator reads. It does not attach event listeners, does not make elements focusable, does not implement keyboard behavior, and does not manage state on its own. Every time you add an ARIA attribute, you are making a promise to assistive technology users about what your component is and how it behaves. The rest of this lesson is about keeping those promises, and knowing when not to make them in the first place.

What's actually happening.

The accessibility tree is a separate data structure.

Your browser maintains two trees from a page's markup. The first is the DOM, the full document object model that JavaScript operates on and CSS styles. The second is the accessibility tree, often abbreviated AX tree, which the browser builds by filtering, annotating, and restructuring the DOM. This is the tree that screen readers, switch controls, voice navigation software, and other assistive technologies actually consume.

Native HTML elements come with built in AX tree contributions. A element automatically has role "button," is keyboard focusable by default, fires a click event on Enter and Space, and participates in tab order. A contributes almost nothing to the AX tree, it has a generic role and no implicit behavior.

ARIA attributes are a mechanism for authors to override or supplement what elements contribute to the AX tree. on a changes the generic role to "button" in the AX tree, that and nothing else. The screen reader will now say "button" when it encounters that div, but the div still has no tabindex, still doesn't respond to Enter or Space, and still doesn't announce state changes unless you wire them up yourself.

The five rules of ARIA.

The WAI ARIA specification includes a set of usage rules. These rules are the distilled wisdom of years of watching developers misuse ARIA in ways that made experiences worse for AT users. They are worth internalizing as instincts, not just as a list.

Rule 1: Prefer a native HTML element or attribute over ARIA.

This is the most important rule, and it subsumes everything else. If there is a native HTML element that expresses the semantics you need, use it. A is always better than. A is always better than. A is always better than. Native elements come pre wired: keyboard behavior, focus management, state management, and correct AX tree contributions are all built in and browser tested across decades. ARIA gives you only the announcement.

The practical question to ask at every turn is: "Does an HTML element already express this?" If yes, use it. Only reach for ARIA when the honest answer is no.

Rule 2: Do not change the native semantics of an element unless you have no other choice.

Adding to a is redundant. Adding to an is redundant. Worse, adding to a strips its implicit semantics away, the element becomes invisible to AT even though it may still be focusable and functional. Changing native semantics is rarely necessary and frequently destructive. If you find yourself reaching for it, that is usually a signal to reconsider the HTML structure rather than override it.

Rule 3: All interactive ARIA controls must be operable with the keyboard.

If you give an element an interactive role, button, link, checkbox, menuitem, tab, combobox, and so on, you are announcing to AT that the element is interactive. Interactive means keyboard users must be able to reach it and operate it. This requires, at minimum, that the element is focusable (via if it is not natively focusable) and that it responds to the expected keystrokes for that role. A element must respond to both Enter and Space. A must toggle on Space. Not handling these keystrokes is breaking the contract with keyboard only users, which includes many screen reader users.

Rule 4: Do not use or on a focusable element.

removes an element's semantic role from the AX tree. removes the element and its subtree from the AX tree entirely. Both are valid tools for removing noise, layout tables, decorative icons, redundant wrappers, but they must never be applied to something that can receive focus. If a screen reader user tabs to an element that the AT tree says doesn't exist, the reader either says nothing or behaves unpredictably. The user is stranded at a ghost.

Rule 5: All interactive elements must have an accessible name.

A control without a name is announced as its role alone: "button." The user has no idea what the button does. An accessible name is the human readable label that AT announces alongside the role and state. It comes from visible text content, or, for form controls, a properly associated. Every focusable, interactive element needs one.

No ARIA beats bad ARIA.

This corollary deserves its own heading because it is counterintuitive. Developers instinctively feel that adding semantic markup is always an improvement. It is not.

A plain with no ARIA is ignored by screen readers. It contributes nothing and misleads no one. A with no keyboard handling tells a screen reader user "here is a button you can activate", and then fails to be activatable. The user is told to expect behavior that does not exist. They waste time trying to press Enter and Space. They may assume their AT is broken. They lose trust in the interface.

Bad ARIA is actively harmful. Unsynced state is actively harmful. A without the required child roles is actively harmful. Before you add any ARIA attribute, ask whether you can maintain the full contract it implies. If you cannot, a plain element or no enhancement at all is genuinely better.

Roles, states, and properties, what each layer does.

ARIA attributes divide into three categories, and understanding the distinction helps you know which ones require what kind of ongoing maintenance.

Roles describe what kind of widget or landmark an element is. Roles are mostly static, you set them once and they stay. Roles carry implicit requirements: a element is expected to live inside a, and the combination implies a specific keyboard pattern. Choosing a role is choosing a contract.

The one important exception is that roles can change when state changes dramatically, but this is advanced territory and almost always a signal that the HTML structure or component design needs rethinking.

States describe the current condition of an interactive element. They are dynamic by definition and must be kept synchronized with visible UI reality at all times. The critical states are, whether a disclosure, dropdown, or submenu is open or closed, whether a checkbox or radio button is checked, unchecked, or mixed, which option is currently selected in a listbox, tab panel set, or grid, whether a control is disabled and non interactive, whether a toggle button is pressed

These are not set and forget. Every time the visible state of the UI changes, the corresponding ARIA state must update in the same JavaScript event handler. If a user clicks a disclosure button and the panel expands, must flip from to at the same moment. Lag, omission, or forgetting to update on close are the most common ARIA bugs in production code.

The ARIA state has exactly two values and must flip in the same handler that changes the visible UI, on every transition.

Properties describe more static relationships and supplementary information. They tend not to change during interaction, an invisible name string, applied directly to the element, points to the ID of another element whose text content becomes the name, points to the ID of an element whose text becomes supplementary description, announced after the name and role, points to the ID of an element that this control governs (common with disclosure buttons and tabs), declares a parent child relationship in the AX tree that differs from the DOM structure

Properties set at render time typically need no updating. Their main failure mode is referencing IDs that do not exist, or referencing the wrong element.

The naming trio in brief.

Rung 4 covers accessible name computation in depth. At this rung, the key mental model is the priority order. The browser's accessible name computation algorithm resolves a name from several possible sources. For most elements, the order of precedence is roughly: wins if present, then, then the element's content or associated, then title or placeholder as fallbacks.

The practical guidance is:
is the most powerful and most accessible choice when visible text already exists on screen. It connects the control to text the sighted user can also see, so everyone is looking at the same label.
is for when you need an invisible name, icon buttons with no visible text, controls where the visual label isn't markup you can reference. Use it sparingly; it creates a label that only AT users hear, which can diverge from visible UI over time.
is for supplementary information, instructions, format hints, error messages, that comes after the primary name and role are announced. It is not a replacement for a label; it adds to one.

Live regions: announcing changes without focus movement.

All the naming and role machinery so far concerns static elements or elements the user directly interacts with. But modern UIs constantly update content dynamically: notification banners appear, status messages update, shopping cart counts change, search results load asynchronously. When these changes happen outside the user's focus, keyboard and screen reader users don't hear them unless something tells the browser to announce them.

That mechanism is the live region.

tells the browser: "When this region's content changes, queue an announcement and deliver it when the user pauses or finishes their current interaction." This is the right choice for the vast majority of dynamic updates, status messages, search result counts, toast notifications that are informative but not urgent.

says: "Interrupt whatever the user and their AT are currently doing and announce this immediately." This is a strong intervention. It should be reserved for genuinely urgent, time sensitive information, a session timeout warning, a critical error preventing task completion. Overusing assertive is the audio equivalent of an alert dialog that can't be dismissed; it becomes noise, and AT users learn to ignore it.

tells the browser to announce the entire region's content when any part of it changes, rather than announcing only the changed fragment. This matters for regions where partial announcements would be confusing, a "3 items in cart" counter where announcing just "3" without context is meaningless.

The single most common live region bug is adding the region to the DOM at the same time as the content change. Live regions must exist in the DOM, already present and already marked up with, before content is injected into them. If you create the region, inject content into it, and append it all in one operation, many screen readers will not announce it because they haven't had time to register the region as live. The pattern is: render the live region container (empty or with placeholder text) on page load, then update its content later when announcements are needed.

Same end state, different order, the screen reader only hears the update if the region existed first.: removing noise from the tree.

removes an element and its entire subtree from the accessibility tree. AT users will not encounter it at all.

It is genuinely useful in several situations:
Decorative icons (SVG icons next to labeled buttons, for instance) that would otherwise cause the name to be announced twice or with noise
Repeated boilerplate (a "read more" link where the article title is already announced by context)
Purely presentational elements like dividers or background shapes

The hard rule, per the five rules above: never apply to anything that can receive focus. If a user tabs to something marked, the AT announces nothing. The user is left wondering where their cursor went. This is a disorienting experience that breaks the navigation contract completely.

An important corollary: if you hide a container with, check that no focusable elements live inside it. Children inherit the hidden state from the AX tree even if they remain focusable in the DOM.

The promise model: roles commit you to a contract.

Choosing an ARIA role is more than choosing a label. The WAI ARIA spec defines required and optional states and properties for every role, and the WAI ARIA Authoring Practices Guide (APG) defines the keyboard behavior patterns that AT users have been trained to expect from each widget type.

When you write, you are committing to:
The element is part of a parent
Arrow keys navigate between tabs (not Tab key, which moves between tab panels)
The selected tab has; others have
The associated panel is referenced via

If you provide only the role and none of the surrounding structure, state management, or keyboard handling, you have announced a widget type that behaves nothing like users expect. You have broken the contract.

Rung 7 covers the full keyboard patterns for composite widgets, menus, dialogs, comboboxes, tab lists. At this rung, the essential takeaway is: when you choose a role, look up its contract. If you cannot implement the full contract in your current component, either simplify the component to use a native element or use a less complex ARIA pattern. A disclosure widget ( with toggling a region) is simpler than a full menu, and correct disclosure beats a broken menu every time.

Roles that warrant special caution.

is historically one of the most misused roles. It tells AT to switch out of its normal browse/reading mode (where users navigate by reading content) and into a mode where all keystrokes are passed directly to the application. This is appropriate for a few genuinely app like widgets, a full spreadsheet editor, a rich text editor, but almost never for normal page content. Most developers who add are trying to fix a different problem and end up making navigation much worse for AT users. Approach it with deep skepticism.

and (they are synonyms) neutralize an element's implicit semantics. They are legitimately useful for layout tables and list elements being used as style hooks rather than semantic lists. But they should never be applied to elements that are interactive, labeled, or that have meaningful semantic children.

The workflow (copy this).

Use this process whenever you are reviewing or building a component that uses ARIA, or auditing existing markup.
Enumerate every ARIA attribute in the component. List every role, attribute, and any tabindex that isn't or. Do this first, without judgment.
For each attribute, ask: is there a native HTML element that provides this semantics? If yes, the answer is almost always to delete the ARIA attribute and replace the element with the native one. A becomes a. A becomes a. A becomes a. After the replacement, verify that the native element brings all the behavior the div was missing (focus, keyboard, default styling you may need to reset).
For any ARIA you decide to keep, verify the full contract. Ask:
Is this element keyboard reachable? (Does it have a native focusable role, or?)
Does it respond to all required keystrokes for its role?
Is its state (, etc.) updated synchronously every time the visible state changes?
Does every interactive element have an accessible name?
Does no element contain or be a focusable element?

Every attribute gets one of three fates: replaced, completed, or removed, never left half implemented.
Check live regions separately. Confirm that live region containers are present in the DOM on initial render, not inserted with content. Confirm polite vs assertive is appropriate for the urgency of each update. Confirm is set where partial announcements would be confusing.
Inspect the AX tree. Every browser DevTools panel has an accessibility tree view. In Chrome, open DevTools, Elements panel, then the Accessibility pane. In Firefox, the Accessibility panel is a separate DevTools tab. Select your component and read what the tree says. Check role, name, state, and description for each node. This is the ground truth, what AT will receive, independent of the DOM.
Spot check with a screen reader. Automated tools catch structural issues but cannot tell you how a screen reader narrates the experience of actually using the component. Tab into it, operate it, and listen. Does the name make sense? Does state change announcements fire? Does the widget behave as its role implies?
Document before/after. For each ARIA attribute you delete or modify, record what the announcement was before and what it is after. This becomes your ARIA disposition table artifact.

Produce the artifact.

The ARIA disposition table is a lightweight audit document. Create one for each component you review. The goal is a record of every decision, why each attribute was there, what you did with it, and what the resulting experience is.

Adapt the table to your component. The key columns are the decision column (delete for native vs keep+complete), the action you took, and the before/after announcement. The before/after column forces you to actually verify the result with the AX tree or a screen reader rather than just reasoning about it.

Pitfalls.

Pitfall 1: Role on a native element that already has that role.

The tell. These are harmless but noisy, and they signal that the developer doesn't fully understand what the native element provides. More dangerously, the same habit produces, which overrides the native role with a different one that breaks keyboard behavior (links activate on Enter, not Space; buttons on both).

Fix: Remove the redundant role. The native element's implicit role is already correct. Only add an explicit role when the native role differs from what you need.

Pitfall 2: that never updates.

The tell: A disclosure button or dropdown toggle has set in HTML, and it never changes. Screen reader users hear "collapsed" before and after clicking. The panel visibly opens, but the AT state is frozen.

Fix: Add a JavaScript handler on the control's click (and keydown for Enter/Space) that reads the current value and toggles it. The toggle must fire every time the state changes, including programmatic closes.

Pitfall 3: on a focusable element.

The tell: An icon button, a skip link, or a close button with. It exists in the DOM, can receive focus via Tab, but AT announces nothing when it's focused. The user experiences a blank focus state.

Fix: Remove from any focusable element. If you want to hide a decorative icon inside a labeled button, apply to the icon element only, not the button. If you want the whole element hidden from AT, also make it non focusable with and remove it from tab order.

Pitfall 4: Live region added to the DOM at the same moment as its content.

The tell: JavaScript creates a and appends it to the page when results load. Many screen readers never announce it.

Fix: Render the live region container in the initial HTML with empty content. When the update fires, change only the text content of the existing element. The screen reader has already registered the region as live and will announce the change.

Pitfall 5: Role without keyboard handling.

The tell: A or that only has a click handler. Keyboard only users and many screen reader users cannot activate it because it doesn't respond to Enter or Space, and it may not be in tab order.

Fix: For any element with an interactive role that is not natively focusable, add and add keydown handlers for the expected keys. For, that means Enter and Space both trigger the action. Better still: replace with a element and remove both the role and the manual event handling.

Pitfall 6: Overusing.

The tell: A relatively simple interactive section, an accordion, a tabbed navigation, a date picker, wrapped in. Screen reader users in application mode lose access to all their normal reading and navigation commands. They can only use keystrokes the application explicitly handles.

Fix: Reserve for genuinely application like widgets where standard document navigation commands genuinely conflict with the widget's operation, full spreadsheet editors, rich text editors, drawing canvases. For most widgets, standard ARIA widget roles with proper keyboard patterns are correct without requiring application mode.

Terms used.
Accessibility tree (AX tree): The parallel data structure the browser builds from the DOM and exposes to assistive technologies. ARIA attributes modify what elements contribute to this tree, not what they do in the DOM or visually.
ARIA (Accessible Rich Internet Applications): A W3C specification defining a set of attributes, roles, states, and properties, that authors can add to HTML elements to supplement or override their AX tree contributions when native HTML falls short.
Five rules of ARIA: Authoring rules from the WAI ARIA spec: (1) prefer native HTML; (2) don't change native semantics unless necessary; (3) interactive ARIA controls must be keyboard operable; (4) don't put role=presentation or aria hidden on focusable elements; (5) all interactive elements need an accessible name.
Role: An ARIA attribute value or implicit HTML element property that describes what kind of widget or landmark an element is, button, tab, dialog, navigation. Mostly static; implies a keyboard contract.
State / value: A dynamic ARIA attribute describing the current condition of a widget. Must be kept synchronized with visible UI changes at all times.
Accessible name: The human readable label announced by AT alongside a control's role and state. Comes from visible text content, a, or.
aria label: An ARIA property that assigns an invisible name string directly to an element. Used when no visible text label exists, icon buttons, landmark regions needing differentiation. Creates a name AT users hear but sighted users do not see.
aria labelledby: An ARIA property pointing (by ID reference) to another element whose text content becomes the labeled element's accessible name. Preferred over aria label when visible text exists, because it connects the control to text all users see.
aria describedby: An ARIA property pointing (by ID reference) to an element whose text becomes supplementary description, announced after name and role. Used for hints, instructions, and associated error messages.
aria expanded: An ARIA state indicating whether a collapsible widget (disclosure, dropdown, submenu, accordion panel) is currently expanded or collapsed. Must toggle synchronously with the UI.
aria checked: An ARIA state for checkbox like widgets indicating checked, unchecked, or mixed state.
aria selected: An ARIA state indicating the currently selected item in a listbox, tablist, or grid.
aria hidden: An ARIA property that removes an element and its subtree from the accessibility tree entirely. Valid for decorative or redundant content; must never be applied to focusable elements.
Live region: A DOM element marked with that, when its text content changes, triggers an announcement to AT users even if focus has not moved to it. Must exist in the DOM before content is injected.
aria live (polite / assertive): The attribute that designates a live region. polite queues the announcement until the user is idle; assertive interrupts immediately. Assertive should be reserved for urgent, time critical messages.
aria atomic: An attribute on a live region specifying whether the entire region's content should be announced on any change (true) or only the changed fragment (false).
role=presentation / role=none: ARIA role values that strip an element's implicit semantics from the AX tree without hiding it. Used for layout only elements; must not be applied to focusable or meaningfully semantic elements.
Assistive technology (AT): Software and hardware that people with disabilities use to interact with digital content, screen readers, switch controls, voice control software, braille displays.
Screen reader: Assistive software that converts on screen content to speech or braille output. Consumes the accessibility tree, not the visual rendering.
Accessible description: Supplementary information announced by AT after the accessible name and role, typically sourced from. Adds context without replacing the name.
WAI ARIA Authoring Practices Guide (APG): A W3C resource defining recommended keyboard interaction patterns and ARIA role structures for common UI widgets, tabs, menus, dialogs, comboboxes, and more.
Roles, states, and properties: The three categories of ARIA attributes. Roles define widget type (static), states define current condition (dynamic, must sync), properties define relationships and supplementary info (mostly static).

Going deeper.

Read:
The WAI ARIA specification section on the five rules of ARIA use is the authoritative source. Read the rules in their original language alongside the explanation here to sharpen your interpretation.
The WAI ARIA Authoring Practices Guide (APG) widget patterns list the required roles, states, and keyboard behavior for every common widget type. Bookmark the patterns for the widgets you build most.
MDN's ARIA guides cover individual roles and attributes with browser compatibility notes and concrete examples.

Practice:
Take any component in your current codebase that uses ARIA and produce a disposition table for it. The act of enumerating every attribute and making an explicit decision is more instructive than reading alone.
In Chrome DevTools, open the Accessibility panel and walk the AX tree of a live region. Change the content via the console and watch whether an announcement fires. Try adding the region after the content change and observe the failure.
Find a component where you suspect aria expanded is unsynced. Verify by opening the AX tree, operating the toggle, and watching whether the state attribute changes. Then fix it.

Bridge to Rung 6, Accessible Forms and Error Messaging:
Forms are the highest stakes arena for combining everything you've learned through Rung 5. Every native HTML form element comes with implicit semantics, but form patterns quickly exceed what native elements cover on their own, inline error messages, grouped fields, live validation feedback, custom select widgets. In Rung 6 you will apply the naming trio (, ) to real form fields, use and live regions to make error messages programmatically associated and announced, and learn why fieldset and legend are the correct grouping mechanism for related inputs. The discipline of completing ARIA contracts, the core skill of Rung 5, becomes especially consequential when the stakes are a user being unable to submit a form because they never heard the error message.


Part 14. Widget Keyboard Patterns.

Widget keyboard patterns.
Custom interactive widgets, tabs, menus, listboxes, must behave like native controls for keyboard users: one Tab stop into the group, arrow keys to move within it, and one Tab stop out.

Intuition.

Think of the controls on a car stereo. The whole stereo is one thing you reach with your hand (one Tab stop). Once your hand is there, you twist the knob or press buttons to cycle through stations, you don't take your hand off and re reach for every single preset. The knob itself "remembers" the last position.

That is roving tabindex: the widget as a whole is one stop in the Tab order. Inside it, arrow keys move a virtual "cursor" from item to item. The item that has the cursor is the one with; everything else is (reachable by script, invisible to Tab). Press Tab again and you leave the widget entirely, just like lifting your hand off the stereo.

What's actually happening.

Every focusable HTML element sits in the Tab order, the sequence Tab walks through a page. The two relevant values of tabIndex are, element is in the natural Tab order; the browser will stop here., element is programmatically focusable (you can call on it) but the browser will skip it during Tab navigation.

The roving tabindex pattern (also called "managed focus") works like this:
Exactly one item in the widget holds at any moment, the "active" item.
All other items hold.
When the user presses ArrowRight/Down, your keydown handler calls on the next item and updates which item gets.
Because focus and tabIndex move together, Tab always lands on, and exits from, the currently active item.

The WAI ARIA Authoring Practices Guide (APG) codifies the exact key bindings per widget type:

All follow the same roving tabindex mechanism, only the axis and edge behavior differ.

ARIA roles and states complete the contract:
A tablist contains tab elements; the selected tab has and controls its tabpanel via.
A menu / menubar contains menuitem elements; a trigger button carries and.

Screen readers use these roles to switch into their "forms mode" or "application mode", where they stop intercepting arrow keys and let the page handle them, which is exactly what roving tabindex requires.

Walkthrough.

The PoC shows two APG correct widgets side by side, with a live key event log so you can see every keystroke registered.

Tabs widget.

Three tabs, Overview, Technique, Why it matters, make up a. Tab into the tab strip: you land on the active tab (the only one with ). Press or to move; Home jumps to the first tab, End to the last. The tab strip does not wrap at edges (by APG recommendation for tabs). The selected tab's panel is shown below; it is itself focusable  and receives focus when you Tab past the tab strip.

Menu widget.

Click (or press Enter / Space / ) on "Edit menu" to open a dropdown. Focus immediately moves to the first item. Press / to navigate; Home / End jump to edges. Press Enter or Space to activate an item, the menu closes and focus returns to the trigger button. Press Escape to dismiss without activating. Clicking outside (the onBlur + relatedTarget check) also closes the menu and returns focus.

Key event log.

Every navigation keystroke bubbles up to a listener on the root container and appears in the log with a timestamp. Watch it while you keyboard through both widgets, you can confirm Home, End, and Escape are all firing and being handled (note: stops scroll/browser behavior for arrow keys, but the event still shows in the log).

Edge cases to notice.
Clicking a tab also updates the roving index, so the next Tab press lands correctly.
The menu uses onBlur with relatedTarget containment, not a global mousedown listener, to detect outside clicks while keeping focus management sound.
Both widgets use rings, not plain focus, so mouse users don't see outlines while keyboard users always do.

Tools.
React useRef array, holds references to every item DOM node so can call directly; use this pattern any time you need imperative focus control in React.
tabIndex attribute, set to on the active item, on all others; the browser's Tab order is driven by this live attribute, so changing it immediately changes navigation behavior.
on arrow keys, prevents the page from scrolling while you navigate a widget; always call it for inside a managed widget.
/ /, ARIA state attributes that screen readers announce; without them, a sighted interaction pattern is invisible to AT users.
WAI ARIA APG (aria.w3.org/apg), the canonical patterns reference; look up any widget type here before building it to get the correct key bindings and role/state requirements.
Chrome DevTools becomes Accessibility panel, shows the full accessibility tree for any selected element; use it to verify roles, states, and tabIndex values match what you expect.
axe DevTools (browser extension), automated rule checker; catches missing, incorrect role nesting, and missing labels in seconds; run it after every widget build.
VoiceOver (macOS: ) / NVDA (Windows, free), the real screen readers; turn one on and Tab through your widget to verify announcements; automated tools miss behavioral issues that only appear when AT is driving focus.
document.activeElement, query it in the browser console to check which element actually has focus at any point; indispensable when focus seems to disappear during open/close transitions.


Part 15. Accessible Forms Errors.

Lesson 6, Accessible Forms and Error Messaging.
Forms are the gateway: every sign up, payment, and application lives or dies on whether a screen reader user can find out what went wrong and fix it.

Tier: Intermediate Lesson handle: Build or fix a small form with grouped fields and real validation, label and describe every field, and on failed submit associate each error with its field, set, ensure a screen reader user is told what failed, and is taken to or pointed at the first error. Note the validation timing strategy chosen and why.

Intuition.

Imagine walking into a government office to file an important document. There's a long paper form on the desk. You fill it in carefully, walk to the counter, hand it over, and the clerk silently circles two boxes in red pen, pushes it back, and says nothing. You're sighted, so you can scan the page and see the circles. But what if you couldn't? The clerk made a correction, that's it. No words spoken, no indication of which fields are wrong or why.

That's exactly what happens when a web form rejects input with only a red outline. The visual cue is real information for sighted users. To a screen reader, a red border is paint. The browser's accessibility tree does not broadcast "this input is now red." The field doesn't suddenly speak up and explain itself. Without deliberate work from the developer, a screen reader user hears silence, or at best hears the submit button again, with no idea that anything went wrong.

Forms are where accessibility most directly gates whether a user can accomplish the reason they came to the site. Not a secondary feature, not a nice to have, the thing itself. Sign up, buy, apply, book. If the form fails silently, the mission fails completely.

This lesson is about designing the whole form experience: structuring it so every field is understandable before the user types, and then designing the recovery path so when something goes wrong, the user learns exactly what and can correct it with the minimum possible friction.

What's actually happening.

Labels: the contract between text and control.

Every form control must have a programmatically associated label. "Programmatically associated" means the browser can compute, from the markup itself, which text string names which field, not from proximity, not from visual layout, not from the fact that a happens to sit above the input in a design mockup.

There are two clean ways to create the association:

The for/id pair. The label element carries a for attribute whose value matches the input's id. When the browser builds the accessibility tree, it reads that relationship and sets the accessible name of the input to the label's text content. Screen readers announce the label when the user focuses the field. Click targeting is a free bonus, clicking the label text moves focus to the input.

Wrapping (implicit association). The input lives inside the label element. The browser infers the association from nesting. Functionally identical to the explicit pair. Works fine; some teams prefer it for fewer attributes.

and also set accessible names and can be necessary in some custom widget scenarios. But for standard form fields, native is preferable, it participates in click targeting and has no JavaScript dependency.

Placeholder is not a label. This is worth saying twice because it is the most common mistake in form design: placeholder text disappears when the user starts typing. Someone with a short term memory difficulty types a character, glances away, and can no longer tell what field they're in. Low contrast placeholder text (the browser default is deliberately faint) fails contrast requirements for many users. There is no way to programmatically associate a placeholder with the input as a label in a durable way, it reads as a hint in some screen readers and is announced with the field, but it vanishes the moment focus is in the field and the user begins editing. Never rely on it as the primary label. Use it only for supplementary example text when an explicit visible label is already present.

Visible labels are not just an AT concern. They help everyone: users who dictate with voice control software (Dragon NaturallySpeaking, for example) activate a field by saying its label text, so a missing or non visible label makes voice control fail. Cognitive load is reduced when the label remains visible throughout entry. There is essentially no accessibility benefit to hiding labels and substantial harm.

Grouping: fieldset and legend.

Some fields only make sense together. A set of radio buttons asking "How would you like to receive your receipt?" needs both the individual option labels ("Email", "Text", "Mail") and the question that gives them context. Without the group context, a screen reader lands on a radio button and announces "Email, radio button, 1 of 3", but what email? Email what?

and solve this at the structural level. The wraps the group; the is its first child and provides the group's name. Screen readers typically prepend the legend text when announcing the first item in the group, and some re announce it on every item. The user always knows what they're choosing.

Fieldset/legend applies equally to checkbox groups (where several independent yes/no choices relate to the same question), and to compound address fields where the group context is "Shipping address" and the individual labels are "Street", "City", "State", "Postal code". The legend provides the context that the visual layout implies but the accessibility tree would otherwise miss.

A common mistake is styling away entirely (setting ) and then deciding to use a instead because "it's simpler." The grouping semantics are lost. If you don't want the default fieldset border, remove it with CSS, don't remove the element.

Descriptions and hints: aria describedby.

Labels name a field. Descriptions explain it. Format requirements, length limits, context that helps the user succeed, these belong in a visible hint that is programmatically tied to the field.

takes a space separated list of id values. The browser concatenates the text content of those elements and makes it the field's accessible description. Screen readers announce the description after the label and role, typically when the field receives focus (behavior varies by screen reader and verbosity setting, more on that in Rung 8).

The hint paragraph is visually present (not hidden with or, which would pull it from the accessibility tree), has an id, and is referenced by. The screen reader user hears: "Password, edit text. Must be at least 10 characters and include one number."

Floating instructions that appear near the field but lack this association are dead to assistive technology. The visual proximity is meaningful on screen; it is invisible in the accessibility tree. If the instruction matters, associate it explicitly.

can reference multiple elements. When an error message appears, you add the error's id to alongside the existing hint, the user then hears both the hint and the error when they focus the field.

Input semantics: type, inputmode, autocomplete.

The type attribute is more than a visual toggle, it shapes the keyboard that appears on mobile, the browser's built in validation behavior, and the field's role in the accessibility tree., brings up an email keyboard on iOS/Android; the browser can validate format, numeric dialpad; for phone numbers, URL optimized keyboard, numeric input; but note this has pitfalls for things like account numbers or postal codes (it allows non integer increments and strips leading zeros); for those cases use with inputmode, semantically a search field; some AT announces it differently

inputmode fine tunes the mobile keyboard without changing the semantic type:
on a field brings up the numeric keypad without the semantic complications of
for fields that accept a decimal point, mirror the type equivalents but on a field

autocomplete tokens tell the browser (and, crucially, the user) the purpose of a field in a machine readable way. A user with a cognitive disability who relies on browser autofill to handle address forms doesn't have to re memorize their information every time. A password manager knows to offer credentials. The WCAG success criterion on "Identify Input Purpose" (1.3.5 at AA) requires this for inputs that collect personal information.

Common tokens: name, email, tel, country, bday. Use them. The cognitive load reduction for real users is significant and the implementation cost is one attribute per field.

Required fields and constraints.

Communicate "required" in two ways: the required attribute (which tells the browser and the accessibility tree) and a visible text or symbol. Color alone is insufficient, this is the callback to Rung 4's principle that color never carries meaning alone. A red asterisk with no text explanation is incomplete; include a legend near the form ("Fields marked with are required") and the word "required" in the label or via if you prefer not to show it inline.

The required attribute causes screen readers to announce "required" when the field is focused. It also triggers native browser validation if no custom validation is applied, though most production forms suppress native validation to control UX. When you do suppress it (novalidate on the form), you take on full responsibility for communicating required/invalid states yourself.

For minimum/maximum/pattern constraints, communicate them in the visible description text tied via. Don't rely on browser tooltips from the title attribute, they're not consistently accessible and they're invisible on touch devices.

Error handling: the hard half.

Here is where most forms fail screen reader users. The visual design is usually clear: a red outline on the field, red text nearby describing the problem. The sighted user sees it in a glance. The screen reader user has submitted the form, heard the page respond in some way, and is now navigating, but nothing has announced where the errors are or what they are, and the fields don't announce their problems unless the user happens to navigate back to them.

The accessible error recovery path has four components working together:

1. on the field

When a field fails validation, set on the input. The browser exposes this as the invalid state in the accessibility tree. Screen readers announce it, typically "invalid data" or "invalid entry", when the user focuses the field. It is a signal, not the full message, but it is the signal that tells the user "this field has a problem."

Remove (or set it to false) when the user corrects the value and it passes validation. Don't leave stale on correct fields.

A field's state only ever reflects its current value, never left stale after a fix.

2. Error message associated to the field

The error message text must be programmatically associated with the field via. When the user tabs to or arrow keys through the field, they hear the label, then "invalid," then the description (which now includes the error).

Note that now references both the hint and the error by listing both ids. The screen reader user hears both. The on the error paragraph causes it to be announced by some screen readers when it appears in the DOM, this is a supplemental announcement, not the primary discovery mechanism.

3. Error summary at the top of the form

Relying solely on per field association means the user has to discover errors by navigating field by field. If there are five errors and the user has scrolled deep into a long form, they may not even know the form failed. The accessible solution is a summary block that:
Appears (or is made visible) at the top of the form, or near the submit button
Lists every error with enough description to understand the problem
Contains an in page link to each failing field (a link whose href is ), so the user can jump directly to the problem field
Receives focus after the submit attempt so the screen reader announces it immediately

makes the container focusable via JavaScript without inserting it into the tab order. After submission fails, call, this moves the user's position to the summary and the screen reader reads its content. The user then has in page links to navigate directly to each problem.

4. Announcement via live region or focus

Between the summary receiving focus (which causes its content to be read) and the per field + association, the screen reader user has a complete picture: what failed, in aggregate, and the specific message on each field. Don't double up by also using an region for the same content, that leads to double announcements. Choose one announcement mechanism (focus to summary is the most reliable) and let the per field associations handle discovery.

Some patterns use a or region to announce "Form submitted with 2 errors" as a softer announcement. This can complement the summary but should not replace it, live region announcements are queued and may be delayed or missed if the user is actively navigating.

Focus to summary plus per field association gives the user both the big picture and the specific fix, without doubling up on announcements.

Validation timing: a deliberate tradeoff.

When to validate is a design decision with accessibility implications.

On submit is the most predictable and least noisy strategy. The user fills out the form at their own pace with no interruptions. On submit, you validate everything, build the error summary, associate errors to fields, set, and focus the summary. The tradeoff is that errors surface only after the full attempt. For short forms this is ideal. For long forms, a user might correct many fields before reaching a problem near the top.

On blur (when leaving a field) provides early feedback, the user finishes a field, moves to the next, and immediately learns if there's a problem. The accessibility concern is premature interruption: a user who tabs through the form once to get oriented before filling it in will trigger a cascade of "required" errors. The rule of thumb is to validate on blur only if the field has been interacted with (touched) and only after the user leaves it, never while they're still typing in it for the first time. When a field fails on blur, the error message appears and is associated via, so when the user tabs back it will be announced.

Live/async validation is needed for things like username availability checks. Use on the message container so the result is announced without interrupting whatever the user is currently doing. Keep the message brief ("Username available" / "Username taken, try another"). Don't announce on every keystroke, debounce to avoid a barrage of announcements.

A pragmatic approach: default to on submit for most forms. Add on blur for fields with known tricky formats (passwords, phone numbers) after the user has interacted and left. Add async live regions only where server side uniqueness checks are required.

Timing is layered, not chosen once: on submit is the default, on blur is added selectively, live regions only where a server round trip is unavoidable.

The workflow (copy this).

Follow these steps in order for every form you build or audit:

Step 1, Label every field
Does every, and have an explicit with a matching for/id pair, or a wrapping label?
Remove any placeholder as label instances. Move that text to a real label.
Verify with browser DevTools: inspect the element, look at the Accessibility panel. Does "Name" show the label text? If it's blank, the label is missing.

Step 2, Group related fields
Identify radio groups, checkbox groups, and any compound fields (address, card expiry/CVV, date split into day/month/year).
Wrap each group in, place as the first child.
The legend text should read naturally as a question or label for the group.

Step 3, Attach descriptions and hints
For every field with format requirements, length limits, or contextual notes: create a visible paragraph with an id, put the instruction text in it, add that id to the field's.
Double check that hint elements are not hidden with or, they must be in the accessibility tree to be referenced.

Step 4, Set correct type, inputmode, and autocomplete
Review each field's type. Is it the most semantically specific correct type?
Add inputmode where is used for numeric or tel style data.
Add autocomplete tokens for all personal information fields.
Mark required fields with required attribute and visible text.

Step 5, Wire up validation
Choose your timing strategy (on submit recommended as the default).
When validation fails:
Set on each failing field.
Create or reveal the error message element for each field; give it an id.
Add the error id to that field's (alongside any existing hint id).
Build the error summary: heading + list of links, one per error, each link pointing to.
Add to the summary container.
Call on the summary container.
When the user corrects a field and it passes:
Remove (or set to false).
Hide or remove the error message element.
Remove the error id from.

Step 6, Test by ear
Tab through the form with a keyboard only: does every field get labeled? Does the hint announce?
Submit the form with errors: does focus move to the summary? Does the screen reader read the summary heading and list?
Tab to a failing field: does it announce "invalid" and then the error message?
Correct the field, move off it: does clear? Is the error gone from the announcement?
Correct all errors and submit: does focus move appropriately (to a success message, or the next page's logical first element)?

Produce the artifact.

Copy this checklist and fill it in for your form. One row per field or group.

Pitfalls.

Pitfall 1: Placeholder as label
The tell: the input has and no. In DevTools Accessibility panel, the Name field is empty or shows the placeholder value. The placeholder disappears as soon as the user starts typing.
Fix: Add a real element. If design forbids a visible label (rare, push back), use as a last resort, but document why a visible label was ruled out.

Pitfall 2: Error only as color or outline
The tell: on failed submit, the field gets a red border or red background. No text changes. No. No error message appears.
Fix: Add, display an error message element, associate it with. The red outline can stay, it's useful, but it cannot be the only signal.

Pitfall 3: Error text exists but is not associated
The tell: an error message paragraph appears near the field and is visible, but it has no id, and is absent or unchanged. The error is visually obvious but inert in the accessibility tree.
Fix: Give the error element an id. Add (or append) that id to the field's value. Don't just replace the hint id, combine them.

Pitfall 4: Focus left in place after submit with no announcement
The tell: the form fails validation, but focus stays on the submit button (or wherever it was) and nothing is announced. The user presses Enter again, the form fails again, silence again.
Fix: After detecting errors, build the summary, reveal it, and call on the summary container. This is the moment the screen reader delivers the news. Without this step, the user is stranded.

Pitfall 5: Disabled submit button with no explanation
The tell: the submit button is disabled until all required fields have values. A keyboard user tabs to it, hears "Submit, button, dimmed" and doesn't know why it's not activating.
Fix: Don't disable the submit button as a validation gate, this pattern is widely considered problematic for AT. Instead, allow submission and surface errors on submit. If you must disable it, use instead of the disabled attribute (which removes the element from the tab order), and add an or adjacent text explaining the condition ("Complete all required fields to continue").

Pitfall 6: Field value cleared on error
The tell: the user types a phone number in a subtly wrong format, submits, gets an error, and the field is now empty. They have to retype the whole value.
Fix: Never clear field values on validation failure. Preserve whatever the user entered. Display the error alongside the field content so they can correct rather than re enter. This is a basic usability issue for everyone but is especially punishing for users with motor difficulties or who type slowly.

Pitfall 7: Over eager on keystroke validation
The tell: the user types the first character of their email address and immediately hears "invalid email address." The field is flagged before they've had a chance to finish.
Fix: Never validate while the user is actively typing in a field for the first time. Validate on blur (when they leave), not on input. If you do validate on blur, check that the field has been touched and is not still in its initial empty state, don't flag an empty required field the moment it loses focus before the user has interacted with it at all.

Terms used.
Accessible name, The text string that identifies a control to assistive technology, computed by the browser from the label, or fallback mechanisms. Announced when the control receives focus.
Accessible description, Secondary text that provides additional context about a control, sourced from (or title as a last resort). Announced after the name and role, depending on AT verbosity settings., An ARIA attribute whose value is a space separated list of ids; the browser concatenates the text content of those elements and uses it as the control's accessible description., An ARIA state attribute. When set to true, it signals that the current value of the control does not conform to expected format or constraints. Screen readers announce this state as "invalid" when the field is focused.
Assistive technology (AT), Software or hardware that adapts a computer interface for users with disabilities: screen readers, switch access, eye tracking, voice control software, refreshable Braille displays.
autocomplete tokens, Standardized string values for the HTML autocomplete attribute that programmatically identify the purpose of an input (for example email, ). Required by WCAG 1.3.5 for inputs collecting personal information.
Error summary, A block, typically injected at the top of the form on failed submission, that lists all validation errors as links pointing to the specific fields, allowing screen reader users to understand what failed and navigate directly to each problem.
fieldset / legend, Native HTML elements that group related form controls  and provide the group's label. Screen readers announce the legend as context when entering the group.
inputmode, An attribute that hints to mobile browsers which soft keyboard to display, without changing the input's semantic type. Values include numeric, decimal, tel, email, url, text, none.
Label, A element explicitly associated with a form control via a for/id pair, or implicitly by wrapping the control. Sets the control's accessible name and increases the clickable target area.
Live region, An element with or (or a role that carries live region semantics such as or ). The browser watches it for DOM changes and instructs screen readers to announce new content, either when the user is idle (polite) or immediately (assertive).
Placeholder, The placeholder attribute provides sample or hint text inside an input that disappears when the user types. It is not a substitute for a, it has low contrast by default, disappears during entry, and is not reliably exposed as the accessible name.
Programmatically determinable purpose, The WCAG concept (Success Criterion 1.3.5) that an interface must express the purpose of certain inputs in a machine readable way (via autocomplete tokens), not just visually., A live region role with assertive semantics. Content injected into an element with this role is announced immediately by most screen readers. Use sparingly, assertive announcements interrupt whatever the user is currently hearing.
Screen reader, Software that reads the accessibility tree aloud (or sends it to a Braille display), enabling blind and low vision users to navigate and interact with digital interfaces. Common examples: NVDA and JAWS on Windows, VoiceOver on macOS/iOS, TalkBack on Android., A value that makes an element focusable programmatically (via JavaScript ) without inserting it into the keyboard tab order. Useful for error summary containers that should receive focus on demand but not be tab stops during normal navigation.
Validation timing, The strategy for when form validation runs: on submit (after the user attempts to send the form), on blur (when leaving a field), or live/async (while typing or after server side checks). Each has different accessibility tradeoffs.
WCAG, Web Content Accessibility Guidelines: the internationally recognized standard (developed by the W3C) that defines testable success criteria for accessible web content, organized into conformance levels A, AA, and AAA. AA is the common legal and contractual target.

Going deeper.

Read:
The WAI ARIA Authoring Practices Guide (APG) on form patterns, the same organization that maintains the ARIA spec publishes canonical patterns for form error handling, grouped inputs, and error summaries.
WCAG Success Criteria 1.3.1 (Info and Relationships), 1.3.5 (Identify Input Purpose), 3.3.1 (Error Identification), 3.3.2 (Labels or Instructions), 3.3.3 (Error Suggestion), read the Understanding documents, not just the criteria text.
The GOV.UK Design System's form and error message components are a well documented, battle tested reference implementation for accessible government forms.

Practice:
Take a real production form (checkout flow, signup page, contact form). Run it through DevTools Accessibility inspector and tabulate: which fields have no associated label? Which have floating hints with no? Submit it with empty required fields, what happens to focus? What does a screen reader hear?
Build a minimal form from scratch: one text field, one radio group, one checkbox group, a submit button. Wire up on submit validation: error summary with focus management, per field and error association. Test with VoiceOver (macOS/iOS, free) or NVDA (Windows, free).
Audit three different validation timing strategies on the same form and compare what a screen reader user experiences at each stage.

Bridge to Rung 7: The form patterns in this lesson depend on native HTML elements, which the browser understands natively and exposes to the accessibility tree without additional ARIA. The next leap is building interactive widgets the platform never gave you: dialogs that trap focus and return it on close, tab panels that respond to arrow keys, comboboxes that filter a dropdown list, menus with keyboard navigation. For these, the browser has no native element. You own the semantics entirely via ARIA roles and states, and you own focus management entirely via JavaScript. Rung 7 teaches you the patterns, the keyboard contracts, and the discipline of not losing the user's place.


Part 16. Screen Reader Testing.

Screen reader testing.
Screen readers, color contrast, and OS media preferences, the three verification layers that separate a component that looks accessible from one that is accessible.

Intuition.

A screen reader is a navigator reading a city map to a passenger who can't see the road. The map is the accessibility tree, a stripped, role labeled version of your DOM that the browser builds and hands to the OS. Your HTML and ARIA are the cartography: correct semantics produce a useful map; missing labels, wrong roles, or muted live regions leave the navigator guessing at unlabeled streets.

Color contrast is simpler: it's the difference in brightness between ink and paper. WCAG defines the minimum gap, because even fully sighted users read in glare, age, or fatigue, a ratio that only barely passes is a design that fails real people.

OS preferences  are the user's own settings, respected system wide. Ignoring them in your CSS is overriding a deliberate accommodation.

What's actually happening.

The accessibility tree. The browser parses your DOM and constructs a parallel, pruned tree with standardized roles (button, dialog, listbox.), states (expanded, checked, invalid.), and properties (label, description, live.). This tree is exposed via platform APIs, AXObserver on macOS, IAccessible2/UI Automation on Windows, and screen readers subscribe to it. Your ARIA attributes augment or override the inferred roles; they never touch the visual DOM.

Live regions. instructs the AT to queue and speak the element's content the next time the user is idle. interrupts immediately, reserved for errors and urgent alerts. The announcement fires on DOM mutation, not on initial render. makes the reader announce the full region rather than just the changed node.

Color contrast (WCAG 2.1 §1.4.3 / 1.4.6). The formula converts RGB to relative luminance (a perceptual brightness, gamma expanded), then computes the ratio. Normal text needs 4.5:1 for AA, 7:1 for AAA. Large text (18pt / 14pt bold) needs 3:1 for AA, 4.5:1 for AAA. Non text UI elements (icons, borders, input outlines) need 3:1 for AA. Set by the OS "reduce motion" accessibility setting. Respect it with in CSS or in JS. The right response is usually to eliminate or shorten transitions, not remove them entirely. Read from the OS appearance setting. Use CSS custom properties + a block or a data attribute toggle so both themes are shipped from the same stylesheet.

Walkthrough.

The demo has four tabs, each targeting one verification dimension.

Contrast tab. A live WCAG contrast checker. Pick a foreground and background with the color pickers or type hex values. The contrastRatio function implements the full WCAG formula: hex becomes linear RGB becomes relative luminance becomes ratio. Four conformance badges update in real time, AA Normal (4.5:1), AA Large (3:1), AAA Normal (7:1), AAA Large (4.5:1). The preview renders your exact color pair so you can see the text as a user would.

SR Test Script tab. A runnable manual test checklist mapping common screen reader commands to their VoiceOver (macOS) and NVDA (Windows) equivalents. Each row can be marked Pass / Fail / Skip, results tally at the top. The "Trigger announcement" button mutates an region so you can actually run step 3 ("trigger a status update") with a real screen reader active. Expand any row to see the exact key sequence and expected announcement, this is the script you'd hand to a QA engineer.

Patterns tab. Two pattern explorations:
Disclosure button, a show/hide component with wired to the button and pointing to the panel. When closed, the panel is hidden (removed from the accessibility tree), not just visually hidden. The animation respects the content lifecycle: framer motion expands to height auto without fighting hidden.
Image alt text examples, three images side by side: an informative image with a descriptive alt, a decorative image with (which tells the screen reader to skip it), and a missing alt image flagged as inaccessible. The contrast with an empty vs missing alt is the most common a11y mistake in production codebases.

Preferences tab. Reads window.matchMedia for both and on mount and subscribes to changes. The values reflect your real OS settings, toggle "Reduce Motion" in System Preferences / Windows Settings and watch the badge flip live. This is exactly the pattern your production code should use: subscribe to the change event rather than reading once.

Tools.
VoiceOver (macOS / iOS), to toggle; VO =. Use the VoiceOver Rotor  to browse headings, links, and form controls as a power user would. Test here first when on a Mac.
NVDA (Windows, free), the most used screen reader globally. Insert is the NVDA modifier. Use NVDA + Space to toggle Browse vs Focus mode; many widget patterns only work correctly in Focus mode. Essential for cross platform testing.
JAWS (Windows, commercial), dominant in enterprise/government. Behavior differs from NVDA on complex widgets; test both when targeting regulated industries.
axe DevTools (browser extension), automated rule checker; catches 30, 40% of WCAG issues in one click. Run it before any manual SR test. Available free in Chrome and Firefox.
Chrome DevTools becomes Accessibility panel, shows the accessibility tree for any selected element, its computed role, name, and state. Use it to debug why a screen reader says the wrong thing.
Chrome DevTools becomes Rendering panel becomes "Emulate CSS media feature prefers reduced motion", force the reduced motion state without changing your OS setting; same for. Use during development to verify both code paths.
DevTools picker, in Chrome DevTools Elements panel, clicking a color swatch shows the live contrast ratio against the background and flags WCAG pass/fail. The fastest way to audit contrast in the inspector.
Lighthouse becomes Accessibility audit, automated accessibility score in Chrome DevTools (Lighthouse tab); runs axe core under the hood. Good for CI baselines but not a substitute for manual testing.
window.matchMedia, JS API to read and subscribe to any CSS media feature. The pattern: call for current state, add a listener for live updates, and clean up the listener on unmount.


Part 17. Focus Management Widgets.

L07, Focus Management and Composite Widgets.
The platform stops helping here: composite widgets are interactions HTML has no native element for, so you own the entire focus lifecycle, keystroke contract, and state machine that the browser used to give you for free.

Tier: Advanced Lesson handle: A widget spec, role tree, keystroke map, state table, and focus lifecycle diagram, for a modal dialog plus one menu or tablist, both built to the relevant WAI ARIA Authoring Practices pattern.

Intuition.

Imagine you are a hotel concierge whose job is to escort every guest, blindfolded, through the building. When someone walks in the front door, you guide them to the right room, open the door, and say "you're in room 412." While they're inside, they can move freely between the bathroom, the closet, and the bed, but they cannot accidentally wander into someone else's room, because you're standing at the door. When they're done, you escort them back to exactly where they were standing before they checked in.

That is focus management for a modal dialog: move focus in on open, contain it inside, Escape escorts the guest back out, and you return them to the exact spot, the triggering button, where they started.

Now imagine the same hotel has a revolving door at the entrance and a row of elevator buttons inside. You don't walk up to each button individually, there's one panel, and you press arrows to highlight each floor, then Enter to confirm. One interaction zone, arrow keys move within it. That's roving tabindex: a composite widget is a single tab stop, and arrow keys navigate inside it.

Everything you will learn in this lesson is that metaphor made concrete in HTML, ARIA attributes, and JavaScript event handlers. The patterns are not arbitrary, they map to decades of keyboard interaction conventions that screen reader users have internalized. Diverge from them and you create a building where the blindfolded guest can't find the bathroom.

What's actually happening.

Why HTML runs out.

The HTML specification gives you a handful of interactive elements. Each one ships with a complete package: a role, a name computation algorithm, keyboard behavior, and visual feedback. When you press Space on a, the browser fires a click event, you did not wire that. When you Tab away from an, focus moves to the next interactive element in DOM order. You get all of this for free.

But now you need a dialog that overlays the page, a menu that opens from a button, a tablist that switches panels, a combobox with a filterable dropdown, or a tree view for a nested file explorer. No HTML element models these. You're going to build them from s and s, which means the browser donates zero behavior. No keyboard handling. No announced role. No focus movement. You start from nothing.

This is where the work gets genuinely hard, and where the gap between a senior accessibility engineer and someone who took a one day a11y course is widest. It isn't a matter of remembering attributes, it's owning the whole interaction contract.

The WAI ARIA Authoring Practices Guide (APG).

The W3C publishes the WAI ARIA Authoring Practices Guide, a living document that specifies named patterns: dialog, menu, menubar, tabs, combobox, listbox, tree, disclosure, accordion, and more. For each pattern, the APG defines:
The role tree, which ARIA roles go on which elements and how they nest.
The expected keyboard behavior, a complete keystroke table.
The states and properties that must be kept truthful at all times.
Reference implementations you can study (though not always copy directly into production without auditing).

The APG is the closest thing this field has to an authoritative specification for custom widgets. When you build a dialog, you do not invent its keyboard contract, you implement the one the APG specifies, because screen reader users have internalized those conventions. A screen reader user who reaches a modal dialog expects Tab and Shift+Tab to cycle inside it, Escape to close it, and focus to go back where it came from. If you deviate, you break their mental model.

The first step in building any composite widget is: look it up in the APG first.

The focus lifecycle for overlays.

A modal dialog has a lifecycle with four moments that you must handle explicitly.

1. Open. When the dialog is triggered, say, the user clicks a "Delete account" button, the dialog appears in the DOM (or becomes visible if it was already rendered but hidden). You must immediately move programmatic focus into the dialog. The conventional target is the first focusable element inside the dialog, or the dialog element itself if no focusable child is appropriate for the context. You do this with called in JavaScript, after the dialog is visible in the DOM.

Why not let the user Tab to it? Because the dialog may not be positioned after the trigger in DOM order. Even if it is, the content behind the dialog is still in the tab order, the user would have to Tab past every interactive element on the page to reach the dialog, not knowing it's there. Moving focus is how you announce to assistive technology that a new context has appeared.

2. Trap. While the dialog is open, Tab and Shift+Tab must cycle only among elements inside the dialog. This is called a focus trap. Without it, Tab will eventually leave the dialog and land on the page behind it. A sighted user can see they've left the dialog. A screen reader user cannot, they'll start reading the background page while believing they're still inside the dialog, which is deeply disorienting.

Implementing a trap means listening to keydown on the dialog container, intercepting Tab and Shift+Tab, and clamping the focus destination to the set of focusable elements inside the dialog. The standard approach: query all focusable descendants, identify the first and last, and if Tab is pressed on the last redirect to the first, and if Shift+Tab is pressed on the first redirect to the last.

3. Close. Escape must close the dialog. This is a universal convention so deeply ingrained that breaking it is a critical failure, screen reader users will press Escape expecting to dismiss an overlay, and if nothing happens they will be trapped. Your keydown handler should listen for Escape and treat it identically to clicking the dialog's explicit close button.

4. Return. When the dialog closes, however it closes, whether by Escape, a confirm button, or a cancel button, focus must return to the element that triggered the dialog. You save a reference to document.activeElement immediately before opening the dialog, then call on that saved reference when the dialog closes.

If you skip this step, focus is left somewhere undefined. Sometimes it drops to the body element, which means the user's position in the page is lost, they must start over from the top. For a screen reader user, this is the equivalent of someone hanging up the phone mid conversation and making you call back from scratch.

The four moments, open, trap, close, return, are the complete contract; skipping any one breaks it for someone.

Making the background inert.

Returning focus is necessary but not sufficient. While the dialog is open, a keyboard user who manages to Tab out of the trap (if you have a bug) should not be able to interact with the background. More importantly, a screen reader in browse/virtual mode can navigate the entire DOM without using Tab, by arrow keys, by headings, by landmarks. A focus trap doesn't stop that.

The solution is to mark all content outside the dialog as while the modal is open. This removes that content from the accessibility tree entirely, so AT cannot navigate to it. When the dialog closes, you remove.

A cleaner modern approach is the inert attribute. Setting inert on an element (or its container) does three things at once: it makes all descendants non focusable, non interactive, and hidden from assistive technology. You can set inert on every major section of the page except the dialog container. When the dialog closes, remove inert from those sections. Browser support for inert is now broad enough to use with a polyfill fallback if you need to support older environments.

The combination of moving focus into the dialog, trapping Tab/Shift+Tab, handling Escape, returning focus on close, and marking the background inert is the complete modal contract. Miss any one of these and the experience breaks for someone.

Composite widgets: single tab stop + arrow navigation.

Dialogs are overlays, they get focus moved to them explicitly. A different category of widget is the composite: a group of related items where the whole group is one Tab stop, and arrow keys move among items within it. Examples: tablist, menu, radiogroup, listbox, tree, toolbar, grid.

Why one Tab stop? Because if every tab in a tablist were individually tabbable, a user pressing Tab to move through the page would have to press it once for each tab before escaping the tablist. A page with ten tabs would require ten Tab presses just to get past the navigation. The convention, borrowed from desktop application behavior, is that the whole widget is one stop, you Tab into it, arrows move inside, and Tab exits.

Screen reader users who have internalized desktop keyboard conventions expect this. When they Tab into a tablist and press Right Arrow, they expect to move to the next tab. If nothing happens, they assume the widget is broken.

Two techniques: roving tabindex vs aria activedescendant.

There are two standard approaches to implementing the single tab stop + arrow navigation pattern.

Roving tabindex works like a spotlight. Exactly one item in the composite widget has at any given time, the currently active item. All other items have. When the user presses an arrow key, your JavaScript handler:
Sets on the currently active item.
Sets on the new target item.
Calls on the new target item.

DOM focus physically moves to the new item. The screen reader announces whatever that item contains. This approach works broadly across all assistive technologies and is the recommended default for most composite widgets: tablists, menus, toolbars, trees.

The trade off: DOM focus is actually moving on every arrow keypress. If your items are complex components that have expensive effects on focus (focus styling animations, scroll into view operations, event handler chains), this can feel heavy. It also means you have multiple elements in the DOM that can receive focus, just not from Tab.

aria activedescendant works differently. DOM focus stays permanently on the container element (the listbox, the combobox input, the tree root). The container has. When the user presses an arrow key, your JavaScript handler:
Updates on the container to point to the new item's ID.
Updates visual highlight styling to show the new active item.
Does NOT call anywhere, focus stays on the container.

The screen reader is responsible for reading the change to and announcing the referenced element to the user. The user never experiences focus moving, only the announced content changes.

The trade off: browser and screen reader support for is sometimes inconsistent. Some combinations do not reliably announce the newly active descendant. You are also responsible for managing the visible highlight entirely in CSS/JS, because DOM focus no longer drives it. If you implement without visually highlighting the active descendant, keyboard only users get no feedback at all.

The practical guidance: use roving tabindex as your default. Use for comboboxes and search inputs where the input itself must retain focus while a popup listbox of suggestions is navigated, that's the case where is genuinely the right tool.

Roving tabindex is the default; aria activedescendant is reserved for the one case where focus can't leave the input.

State truthfulness.

Building the keyboard behavior is one half of the contract. The other half is keeping ARIA state attributes synchronized with the actual visual/interaction state at all times.

goes on the trigger element, the button that opens a menu, disclosure, or accordion panel. It is when the controlled content is hidden, when visible. When the user opens the menu, you set on the button. When they close it, back to. This tells a screen reader user whether the thing they just activated is open or closed. Without it, pressing the button produces no announcement of what happened.

goes on tab elements within a tablist, and on options within a listbox. The currently active tab has, all others. You update these as the user arrows between tabs, do not set only when Tab is pressed or Enter is pressed. It must track the roving focus.

goes on custom checkbox like elements and radio like elements that aren't real or elements. If you're building a custom checkbox with a, it needs and or. Toggle it on Space keypress.

indicates the current item in a set, the current page in a breadcrumb, the current step in a wizard, the current item in a directory tree. Use for navigation, for wizards. This is not the same as and the two are not interchangeable.

The general rule: every ARIA state attribute is a live announcement channel. The moment the DOM updates visually, the ARIA state must update in the same operation. Letting them drift produces a maddening experience where the screen reader announces "expanded" for a menu that's visually closed, or "tab two selected" when tab three is visually highlighted.

Tablist in detail.

A tablist follows this role tree:

The APG specifies the keyboard contract:
Tab moves focus into the tablist (to the selected tab), then Tab again exits to the first focusable element in the current panel.
Right Arrow / Left Arrow moves between tabs (wrapping at the ends).
Home / End move to the first and last tab respectively.
Optionally, tabs can be automatically activated (panel switches on arrow key) or manually activated (panel only switches on Enter/Space). Automatic activation is the simpler implementation; manual activation is sometimes preferred for tabs that trigger expensive data loads.

The roving tabindex implementation here: the selected tab has, unselected tabs have. When Right Arrow is pressed on the active tab, set that tab to, set the next tab to, call on it, and if automatically activating, switch the visible panel and update.

Menu in detail.

A menu (triggered from a button) follows this role tree:

Menu keyboard contract from the APG:
Enter or Space on the trigger button opens the menu and moves focus to the first menuitem.
Down Arrow / Up Arrow move among menuitems (Down wraps to first from last, Up wraps to last from first).
Home / End move to first and last menuitem.
Escape closes the menu and returns focus to the trigger button.
Enter or Space on a menuitem activates it and closes the menu (focus returns to trigger, or moves to a new context if navigation occurred).
Tab closes the menu and moves focus to the next element in the page tab order (the menu is a single tab stop).

The trigger button has, this tells AT there is a menu popup. tracks whether the menu is open. links to the menu element (though support in AT is inconsistent, it's still a good practice to include).

Whichever path closes the menu, focus lands back on the button that opened it.

The menu itself should not be in the DOM tab order while closed. Either remove it from the DOM, or use hidden/ when closed, so Tab does not reach it.

Dialog in detail.

A dialog role tree:

is a hint to AT that this is a modal dialog and content outside should be treated as inert. Note that alone is not a complete substitute for actually making the background inert, not all AT responds to it reliably. Use both and background inert/.

points to the heading inside the dialog. When the dialog opens and focus moves inside, most screen readers announce the dialog role and its label immediately, orienting the user. Without a label, the user hears only "dialog" and has no idea what it's for.

Focus on open should go to the first focusable control (Cancel button in this case) unless the dialog's purpose requires reading the description first, in that case, move focus to the dialog container itself ( element with ), which causes AT to read the dialog label and the first content.

The combobox: the hard case.

The combobox pattern, an editable text input paired with a popup list of suggestions, is the most notoriously fiddly composite widget in the ARIA specification. It has gone through multiple revisions, and there are meaningful differences between the ARIA 1.1 combobox pattern and the ARIA 1.2 pattern. Some screen reader / browser combinations behave differently with each version.

The rough shape: an with, and; a ul or div with containing li elements with; Down Arrow opens the popup and moves the active descendant; Up Arrow moves up; Escape clears the input or closes the popup; Enter selects the highlighted option.

The reason it's hard: the input must retain DOM focus so the user can keep typing. That means roving tabindex won't work, you can't move DOM focus to the list items. So is the right technique here, which means you're betting on AT correctly announcing the referenced option. Some combinations do this poorly. The APG has a reference implementation; it's worth studying carefully rather than building from first principles. If you are building a combobox for production, use a well tested library component as a base and verify it with multiple AT before shipping.

This lesson will not give you a full combobox implementation, that deserves its own deep study. The purpose here is to name it as the hard case, understand why it's hard, and know that is the technique that makes it possible at all.

The workflow (copy this).

Building a composite widget correctly follows this sequence. Resist the temptation to jump to code before completing steps 1, 3.

Step 1: Identify the pattern.
Look up your widget in the WAI ARIA Authoring Practices Guide. Find the named pattern (dialog, menu, tabs, combobox, listbox, tree, toolbar, disclosure, accordion). If your widget doesn't cleanly map to a named pattern, find the closest one and note where you deviate.

Step 2: Build the role tree.
Draw (or write out) the hierarchy of elements with their ARIA roles. Identify which element carries the widget label ( or ). Note which elements are owned by which container ( owns elements). Build this in HTML before adding any JavaScript.

Step 3: Write the keystroke map.
Write down every key the widget must handle and what each key does. Include: Tab, Shift+Tab, Enter, Space, Escape, arrow keys, Home, End, and any pattern specific keys (e.g., character keys for type ahead in menus). This is your behavior contract and your test checklist.

Step 4: Identify the state table.
List every ARIA state your widget uses and what conditions set each value. Example for a tablist:
on the tab that is currently active
on all other tabs
Hidden panels use hidden attribute; visible panel removes hidden

Step 5: Map the focus lifecycle.
If your widget has an open/close lifecycle (dialog, menu, disclosure), write it explicitly:
On open: save trigger reference, move focus to
While open: Tab/Shift+Tab behavior is, Escape does
On close: remove inert/aria hidden from background, return focus to saved trigger

Step 6: Implement.
Now write the JavaScript. Wire the role tree first. Then implement the keystroke handlers. Then implement focus lifecycle. Resist the urge to do these simultaneously, isolate each concern.

Step 7: Test keyboard only.
Without any assistive technology, close your eyes and try to use the widget with only a keyboard. Can you open it? Navigate inside it? Activate items? Close it? Does focus return to where you expect? This catches most implementation bugs.

Step 8: Test with AT (preview, Rung 8 goes deep).
Turn on a screen reader (NVDA + Firefox or JAWS + Chrome on Windows, VoiceOver + Safari on macOS). Operate the widget as a screen reader user would. Listen for announcements on open, on navigation, on state changes. You are checking that what you built matches what is announced. Rung 8 covers this in full depth.

Produce the artifact.

The lesson handle is a widget spec in this format. Produce one for a dialog and one for a tablist (or menu). Here is the template:

Fill this out for your dialog and then for your tablist or menu. The exercise of filling every cell, especially the state table and focus lifecycle, is what catches implementation bugs before you write a line of JavaScript.

Pitfalls.

Pitfall 1: Focus not returned on close.
The tell: after a dialog or menu closes, focus jumps to the top of the page or to some unexpected element, the user is lost.
Fix: Before opening any overlay, save a reference to document.activeElement. Store it in a variable scoped to the component. On every close path (Escape, Cancel button, confirm button, clicking the backdrop), call on the saved reference. There are multiple close paths, check all of them.

Pitfall 2: No focus trap, Tab escapes the modal.
The tell: pressing Tab from the last focusable element inside the dialog moves focus behind the modal to the page below. A screen reader user is now reading the background page without knowing it.
Fix: Query all focusable descendants of the dialog on open. On keydown, if Tab is pressed on the last item, redirect to the first. If Shift+Tab is pressed on the first, redirect to the last. Recalculate the focusable set if the dialog's contents can change dynamically.

Pitfall 3: Escape not handled.
The tell: pressing Escape has no effect on an open dialog or menu. The user is trapped.
Fix: Add a keydown listener that checks for and triggers the close path. This listener should be on the dialog/menu container or on the document. Make sure to if there are nested closable components that might both respond to Escape.

Pitfall 4: Every item in the composite widget is its own tab stop.
The tell: pressing Tab while navigating a tablist, menu, or toolbar moves focus to each individual item rather than exiting the widget. Tabbing through a ten item navigation takes ten Tab presses.
Fix: In a composite widget, only one item should have at a time (roving tabindex). All others get. Arrow keys move the roving focus within the widget. Tab exits the widget entirely.

Pitfall 5: not updated, or updated late.
The tell: a screen reader user opens a menu, and the button still announces "collapsed" (or nothing). Or closes the menu, and the button announces "expanded." The state is wrong or lagging.
Fix: Update on the trigger synchronously when the open/close state changes, in the same event handler that toggles visibility. Don't rely on CSS transitions or animations finishing first. The ARIA state should reflect reality immediately.

Pitfall 6: Building from scratch when a vetted pattern exists.
The tell: a combobox or complex tree widget built from first principles that passes a quick keyboard check but fails on NVDA, or works on VoiceOver but breaks on JAWS.
Fix: The APG patterns, and libraries built on them (Radix UI, Headless UI, React Aria, and others), have been tested across AT combinations that you would have to spend weeks replicating. Use them as a base. Customize the styling. Only deviate from the underlying behavior when you have a specific, tested reason to. Your custom implementation of a combobox is almost certainly less robust than a well maintained library component.

Pitfall 7: without a visible highlight.
The tell: points to a listbox option that has no visual indication it's the active item. Keyboard only users get no feedback about which option is highlighted. Screen reader users get announcements, but sighted keyboard users see nothing.
Fix: When you update, simultaneously update a CSS class or inline style on the referenced element to provide a clear visual highlight. The visual state and the ARIA state must be in sync at all times.

Terms used.
Composite widget, An interactive UI component that groups multiple items into a single interaction zone, where Tab moves focus into the group as a whole and arrow keys navigate within it. Examples: tablist, menu, listbox, tree, toolbar.
WAI ARIA Authoring Practices (APG), The W3C document specifying named patterns for composite widgets, including role trees, keyboard contracts, and state requirements for each pattern type.
Modal dialog, A dialog that overlays the page and requires user attention before they can return to the page; while open, the background content is inaccessible.
Focus trap, The technique of constraining Tab and Shift+Tab navigation so that focus cannot leave a modal overlay while it is open.
Return focus, The practice of saving a reference to the element that triggered an overlay, then restoring focus to that element when the overlay closes.
inert, An HTML attribute that removes an element and all its descendants from the tab order, from event interactions, and from the accessibility tree simultaneously.
aria activedescendant, An ARIA property on a container element that identifies (by ID reference) the currently active descendant, allowing DOM focus to stay on the container while the screen reader announces the active child.
Roving tabindex, An implementation technique for composite widgets where exactly one item has and all others have; keyboard navigation physically moves DOM focus by updating tabindex values and calling.
aria expanded, An ARIA state property on a trigger element (button, disclosure header) indicating whether its controlled content is currently expanded (visible) or collapsed (hidden).
aria selected, An ARIA state on tab or option elements indicating whether that item is the currently selected/active member of its group.
aria checked, An ARIA state on elements with roles checkbox, radio, menuitemcheckbox, or menuitemradio indicating checked state; values are, or for tri state checkboxes.
aria current, An ARIA state indicating the current item within a set of related elements (e.g., on the active link in navigation).
aria modal, An ARIA property on a dialog element hinting to assistive technology that content outside the dialog is inert; used alongside actual inert/aria hidden techniques for full coverage.
aria haspopup, An ARIA property on a trigger element indicating the type of popup it controls; indicates the trigger opens a menu.
Role, An ARIA attribute that communicates the semantic type of an element to assistive technology; overrides or supplements the element's native role.
State / value, ARIA attributes (like, ) that communicate current interaction state to assistive technology and must be kept synchronized with visual state.
Assistive technology (AT), Software that helps users with disabilities interact with computers; includes screen readers, switch access systems, voice control software, and more.
Screen reader, Assistive technology that converts on screen content to speech or braille; navigates via the accessibility tree rather than the visual rendering.
aria hidden, An ARIA attribute that removes an element and its descendants from the accessibility tree without affecting visual rendering or tab order (unlike inert, which also removes interactivity).
Browse / virtual mode, A screen reader navigation mode (used by NVDA, JAWS, and others on Windows) where arrow keys move through the accessibility tree reading content, rather than sending keystrokes to the page. Composite widgets need to pull the screen reader into forms/application mode to receive arrow key events.
tabindex, An HTML attribute controlling an element's participation in keyboard focus; adds it to the natural tab order, makes it programmatically focusable but not Tab reachable, positive values (avoid these) set explicit order.

Going deeper.

Read:
WAI ARIA Authoring Practices Guide at w3.org/WAI/ARIA/apg, read the Dialog, Menu Button, Tabs, and Combobox pattern pages in full. Study the role trees and keystroke tables before looking at the example code.
The ARIA specification section on, understanding its interaction with focus management modes in screen readers clarifies when to use it and when to avoid it.
Heydon Pickering's "Inclusive Components" book and blog, pattern by pattern teardowns of common widgets with accessible implementations and rationale.

Practice:
Build a tablist from scratch to the APG pattern without using any library. Complete the widget spec artifact first, then implement to spec. Test keyboard only before touching AT.
Take a menu button you've built and test it with NVDA + Firefox. Note every announcement that occurs when you open the menu, navigate items, and close. Compare what you hear to what you expected. The gap between expected and actual is Rung 8 territory.
Audit an existing combobox implementation in your codebase: check updates, updates, and whether the listbox is hidden from AT when closed.

Bridge to Rung 8:
You have now built widgets to spec: roles are correct, keyboard contracts are implemented, states are truthful, focus lifecycle is wired. The next question is whether it actually works, not "passes a linter" works, but "a screen reader user can operate it without confusion" works. Those are different bars, and you can only clear the second one by putting on headphones and driving a real screen reader through your widget. Rung 8 is exactly that: systematic manual testing with NVDA, JAWS, and VoiceOver, understanding the difference between browse mode and forms mode and how your widget should handle the transition, and writing a repeatable AT test plan that you can run every time the widget changes.


Part 18. Accessible Combobox.

Accessible combobox.
A combobox is not an input with a dropdown, it is a contract between your markup, the browser's accessibility tree, and the assistive technology reading that tree aloud to a person who cannot see your UI.

Intuition.

Picture a telephone operator in an old hotel. You pick up the handset (focus the input) and say "Give me France" (type). The operator scans the directory (the listbox) and says "I found 1 match: France" (the live region announces the count). You say "Yes, that one" (press Enter). The operator says "Connected to France" (the selection is committed and announced).

Without the right protocol, the caller is deaf: the handset exists (the input renders), the directory exists (the dropdown renders), but the line is dead, the screen reader cannot see the connection. ARIA roles and states are that protocol. They don't change pixels; they change what the accessibility tree exposes to the AT.

What's actually happening.

Browsers build two trees from your HTML: the DOM tree (visual rendering) and the accessibility tree (semantic meaning). Screen readers, VoiceOver, NVDA, JAWS, navigate the accessibility tree. A with a click handler is invisible to that tree. An with the right attributes wires the AT into everything happening in your widget.

The ARIA combobox pattern (WAI ARIA 1.2).

Three elements must be connected, the text field. It carries:
( / ), announces whether the list is open., points at the listbox, so the AT knows which element is the popup., tells the AT which option is currently highlighted without moving DOM focus off the input. This is the trick that lets arrow keys work without visual focus jumping., tells the AT the list is filtered by what you type.
with children, the dropdown. Each option needs a stable id so can reference it., a live region. When the filter changes, updating its text content causes the AT to announce the new count at the next polite pause ("3 options available"). Without this, a screen reader user typing in the box hears nothing.

Why DOM focus stays on the input.

Naively you might try to move real focus to the list option on ArrowDown. This breaks: typing no longer updates the filter, and AT reads the option's text, not the input's value, which disorients the user. The WAI ARIA combobox pattern keeps focus pinned to the input and uses as a pointer, the AT reads the referenced option without the browser moving focus. Visually you highlight the option with CSS; aurally the AT announces it via the pointer.

The onMouseDown becomes preventDefault trick.

When the user clicks a listbox option, the input fires onBlur first, which would close the dropdown before onClick fires on the option. on mousedown prevents the blur, so the click lands, then the selection commits, then the list closes cleanly.

Walkthrough.

The combobox input (top left), type any country name to filter the 95 country list. The border turns purple ish when focused; the attribute in the live inspector immediately flips to.

The dropdown listbox, opens below the input. Each carries and a unique id so can point at it. The currently highlighted option gets a purple highlight via CSS and has its id written into on the input, this is what the screen reader reads aloud.

Keyboard navigation, ArrowDown/Up moves the highlight through options; the audit log shows each update in real time. Enter commits the selection; Escape closes (or clears if already closed); Tab closes without selecting. These four keys are the entire keyboard contract AT users rely on.

The toggle and clear buttons, both have so they don't steal tab focus from the input, and both have so they're announced correctly to AT. The toggle also carries its own +.

The live status region, a with. Its text is set to "N options available" on each filter change. The Tailwind class hides it visually; AT reads it at the next polite pause. A visible mirror sits below the input for sighted users.

The live ARIA inspector (bottom left), shows the actual attribute values on the input element right now: role. Watch fill in as you arrow through the list.

The interaction audit log (right), every keyboard event, every ARIA state change, every selection, and every close is logged with its category (key / aria / select / close) so you can follow exactly which action produced which ARIA update. This is the instrumentation you'd use to verify a combobox works correctly before running axe.

Edge cases covered: filtering to zero results shows "No results" in the list (not an error state, just a message); clearing clears both the visual value and selectedValue; clicking outside closes via onBlur (with the relatedTarget guard); the dropdown scroll into view effect ensures the highlighted option is always visible even at position 90 in a long list.

Tools.
React (useId, useRef, useCallback, useEffect), useId generates stable unique ids for / without collisions in a multi instance page; useRef gives direct DOM access for scrollIntoView without a state round trip., the core technique for keyboard navigable listboxes that keep focus on the input; use whenever you need arrow key navigation without physically moving focus.
+, the correct live region for non critical, informational announcements (search result counts, status messages); use only for urgent errors that must interrupt.
WAI ARIA Authoring Practices Guide (APG), the combobox pattern at is the authoritative keyboard contract; use it as a checklist before shipping any custom widget.
axe DevTools (browser extension), run on any page to surface ARIA violations, missing labels, and contrast failures; integrate into your test suite ( / vitest) to gate PRs.
Chrome DevTools becomes Accessibility panel, inspect the accessibility tree for any element: see its computed role, name, description, and all ARIA properties as the AT sees them; use it when doesn't seem to be wiring up correctly.
VoiceOver (macOS/iOS), enable with Cmd+F5; use Safari for best results; navigate with VO+arrow keys to hear what the combobox announces at each step.
NVDA (Windows, free), pair with Firefox or Chrome; use Browse mode (arrow keys) and Forms mode (Tab/Enter) to verify the combobox switches modes correctly on focus.
JAWS, the most common AT in enterprise/government; behavior can differ from NVDA on edge cases like across shadow DOM.
media query, disable the dropdown open/close animation for users who request reduced motion; Framer Motion supports this via the useReducedMotion hook.


Part 19. Screen Reader Testing.

L08, Screen Reader Experience and Testing With AT.
The gap between "passes axe" and "actually works by ear" is where users live: automated tools catch roughly a third of real accessibility failures, and almost none of the failures that make an interface confusing or exhausting to use with a screen reader. The only way to close that gap is to drive real assistive technology, listen to what it actually says, and write down what you heard.

Tier: Advanced Lesson handle: A manual AT test plan for one real user flow, with three issues documented that automated tooling did not catch.

Intuition.

Imagine you are a food critic hired to review a restaurant. You could run a checklist inspection: Are the exits marked? Is the kitchen temperature logged? Are the knives stored blade down? These pass/fail facts matter, but none of them tell you whether the food is good. A kitchen can pass every inspection item and still serve something that no one would want to eat.

Automated accessibility audits are the inspection. They check: Is this label present? Does this color pair meet the contrast ratio? Is this ARIA attribute valid? That work is genuinely valuable, catching missing labels early is much cheaper than catching them in user testing. But a label being "present" doesn't mean it's meaningful. A contrast ratio passing doesn't mean the layout is comprehensible when read aloud. An ARIA attribute being valid doesn't mean the announcement fires at a moment the user can act on it.

The food critic test is: sit down, pick up the fork, and eat. In screen reader terms: close your eyes (or at least keep your hands off the mouse), open a real screen reader, and navigate the flow from start to finish, listening to every word the software says. Notice when the announcements are confusing. Notice when you'd have no idea what you just landed on. Notice when you expected to hear something and heard nothing. That listening is the work of Rung 8, and it can't be automated away.

What's actually happening.

The automation ceiling.

Automated tools, axe core, Lighthouse's accessibility audit, eslint plugin jsx a11y, operate on the DOM and the accessibility tree at a snapshot in time. They have a well defined, valuable job: catch violations that are structurally detectable. Missing alt attributes, insufficient contrast ratios, interactive elements with no accessible name, invalid ARIA attribute values, landmark nesting errors. These are real issues and tools catch them reliably.

The structural limitation is that tools reason about individual nodes, not about the experience of traversing the interface in sequence. They cannot tell you:
Whether the accessible name is meaningful rather than just present. "Button" passes. "Submit button" passes. "Confirm your shipping address and payment details and place order button" passes. "Graphic 47" also technically passes if there's an alt attribute. A tool cannot judge whether the name actually helps a user decide what to do.
Whether the reading order makes sense. The DOM order determines screen reader order. A visually cohesive card layout can read as: heading, then the heading four cards later, then the first paragraph, because the markup was written to match visual position rather than logical sequence.
Whether announcements fired at a useful moment. A live region that announces a form error may be technically present but fire before the validation runs, or fire so late that the user has already tabbed past the summary, or not fire at all because the DOM manipulation bypassed the live region.
Whether the flow makes sense by ear. A sighted user skims headings and groups visually. A screen reader user constructs a mental model from sequential announcements. Even with individually correct labels, the progression of a multi step wizard can be disorienting if the steps aren't announced in a way that orients the user to where they are.
Whether mode switches happen correctly. Custom widgets that don't trigger the right browse/focus mode transition leave the user in a state where their keystrokes do something unexpected.

Research and practitioner consensus converges on a rough figure: automated tools reliably surface around a third of real accessibility issues. The other two thirds require human judgment, which is what this lesson trains.

The screen readers and their pairings.

Screen readers are software programs that read the accessibility tree aloud (and can also drive Braille displays). They interact with browsers through accessibility APIs, the browser exposes the tree, and the screen reader consumes it. Each screen reader has its own quirks, its own history of working around browser inconsistencies, and its own user base.

NVDA (NonVisual Desktop Access) is free, open source, and widely used on Windows. It pairs well with Firefox and Chrome. Because it is free, it has a large user base among people who cannot afford commercial alternatives. If you test on one Windows screen reader, test NVDA.

JAWS (Job Access With Speech) is the long standing commercial option on Windows. It has a large user base in enterprise environments and government. JAWS and NVDA do not always behave identically, they have each accumulated their own workarounds for the web over many years, and a widget that works in NVDA may fail in JAWS. If your audience includes enterprise or government users, JAWS testing matters.

VoiceOver is Apple's built in screen reader, available on macOS, iOS, and iPadOS. On macOS it pairs with Safari; on iOS/iPadOS it is the dominant screen reader and pairs with Safari on the device. VoiceOver on iOS has a substantial user base because iOS is the dominant mobile platform for blind users. VoiceOver on macOS/Safari and NVDA on Windows/Chrome are the two most important pairings for most teams to start with.

TalkBack is the Android screen reader, relevant if your product has a mobile web surface or a native Android app. It works with Chrome on Android.

You don't need to be an expert in all four immediately. For a web product: start with NVDA + Chrome on Windows, then add VoiceOver + Safari on macOS. Those two pairings cover a large share of screen reader users, and the differences between them will surface the most important classes of interoperability issues.

Core navigation: how a real user skims.

New accessibility testers often imagine a screen reader user reading an entire page from top to bottom, word by word, linearly. That is rarely what happens. Experienced screen reader users skim the same way sighted users do, they use structure to jump to relevant content.

The primary skimming tools:

Heading navigation, most screen readers have a single keystroke (H on NVDA/JAWS in browse mode) that jumps from one heading to the next. A user arrives at a page and presses H repeatedly to scan the outline, exactly as a sighted user scans the visual hierarchy. This is why proper heading structure from Rung 1 isn't a formality, it's the user's table of contents.

Landmark navigation, landmarks (main, nav, header, footer, search, complementary, form) let users jump directly to a region. On NVDA/JAWS, the D key jumps between landmarks. A user who wants the navigation menu jumps to the nav landmark; a user who wants the main content jumps to main. This is why the "one H1, one main, real nav elements" advice from earlier rungs has direct UX consequences.

The rotor / elements list, on VoiceOver, the rotor is a dial (opened with VO+U) that shows lists of headings, links, form fields, landmarks, and more. On NVDA/JAWS, the equivalent is the Elements List (Insert+F7 in JAWS, NVDA+F7 in NVDA). A user can open the links list and scan all link text on the page to find the one they want, which is why "click here" and "read more" link text is such a concrete usability failure rather than just a style preference.

Tab key, Tab moves between interactive elements: links, buttons, form fields, custom widgets. Tab is not for reading content; it's for moving between actionable items. A user navigating a form will Tab between fields and activate with Enter or Space.

Arrow keys, in browse/virtual mode, the arrow keys move by sentence, word, character, or line through the page content. In focus/forms mode, the arrow keys move within a widget (between radio buttons, between listbox options, etc.).

Understanding this navigation toolkit is important for testing: when you test, don't Tab through every character of the page. Use H for headings, D for landmarks, F for form fields, and see whether the structure that emerges makes sense.

Browse mode and focus/forms mode: the invisible mode switch.

This is one of the most confusing concepts for developers who haven't used a screen reader before, and it's the source of a whole category of bugs.

Screen readers on Windows (NVDA and JAWS) have two primary modes:

Browse mode (also called virtual mode) is the default mode for reading web content. In browse mode, the screen reader intercepts most keystrokes before the browser sees them. H means "next heading," not the letter H. Arrow keys move through the virtual buffer, not through the DOM. The screen reader is in charge.

Focus/forms mode is activated when the user enters a form field or interactive widget. In this mode, keystrokes are passed through to the browser/application. If a user is in a text input, pressing H types the letter H, it doesn't jump to the next heading. The browser is in charge.

Screen readers switch between these modes automatically based on focus. When focus moves to a text input, forms mode engages. When focus leaves the input, browse mode returns. This automatic switching works correctly for native HTML elements. It can break for custom widgets.

Automatic switching works for native HTML elements but can break for custom widgets that never trigger the transition.

The bugs that arise from mode switch problems:
A custom widget that expects arrow key navigation but doesn't get it because the screen reader is in browse mode and intercepting the arrows.
A widget that expects focus mode but doesn't announce itself as an application or group in a way that triggers mode switch, so the user's arrow keys are consumed by browse mode rather than the widget.
A dialog that opens but doesn't receive focus, so the screen reader is still browsing the background page.
A combobox whose listbox never triggers forms mode correctly, leaving the user unable to select options with arrow keys.

When you test custom widgets (date pickers, autocomplete comboboxes, custom selects, sliders), pay close attention to mode. If you're in browse mode pressing arrow keys and nothing happens in the widget, that's the mode switch bug. If you're in forms mode and can't exit the widget with Escape, that's a related bug. These are almost never caught by automation.

Live regions and the ear.

Live regions are the mechanism that lets a page announce dynamic changes to screen reader users without moving focus. When content changes in a live region, the screen reader queues an announcement.

The two politeness levels have meaningfully different behavior:

aria live="polite" queues the announcement to be delivered when the screen reader finishes its current speech. If the user is reading a paragraph, the announcement waits until they pause. This is almost always the right choice for status messages, success notifications, and secondary information.

aria live="assertive" interrupts whatever the screen reader is currently saying and delivers the announcement immediately. This is appropriate for time critical errors, a critical system failure, a session expiring, but it should be rare. A page with multiple assertive regions or one that announces assertively on every keystroke creates a hostile experience: the user is constantly interrupted mid sentence, and they cannot hear what they were trying to hear.

Polite waits its turn, assertive cuts in, overusing assertive turns every update into an interruption.

What automation cannot assess about live regions:

Timing. If a live region announcement fires before the content that gives it context, the user hears a disembodied result. If it fires too late, the user has already moved on and the announcement is lost. The DOM can have a correctly attributed live region and the announcement can still be useless if timing is wrong.

Content. An announcement of "Updated" is technically a live region announcement. It is not useful. An announcement of "3 results found for 'blue jacket'" is useful. The difference is human judgment about what to put in the region.

Accumulated announcements. If many live region updates fire in rapid succession, screen readers queue them and read them in a burst, or they may drop some. A search as you type that updates on every keystroke may create a cascade of announcements that obscures the final result.

Double announcements. Sometimes the focus movement itself announces content, and the live region also announces it. The user hears the same information twice. This is redundant and confusing but invisible to automation.

Verbosity and timing: the gap between "technically present" and "actually helpful".

This is the deepest part of the automation ceiling. Even when every individual piece is correct, the name is present, the role is right, the state is set, the experience can still be poor because of how the pieces fit together in sequence.

Consider a button that opens a dialog. The button has an accessible name. The dialog has a title. Focus moves to the dialog on open. Every one of those facts can pass automated checks. But when you test it, you might hear: "Save button. Dialog. Heading level 2. Confirm your changes. Are you sure you want to save?" and then you realize, that's actually fine, the announcement sequence makes sense. Or you might hear: "Save button. Are you sure? Yes button.", and realize the dialog title was never announced because focus went directly to the first button inside the dialog, skipping the container's label.

Or consider a form validation error. The error message is programmatically associated via. Automation confirms the association. But when you test the flow, fill the form, submit, land back on the first invalid field, you discover the screen reader announces the field name and its error description simultaneously on focus, in a run on sentence that sounds like: "Email address, invalid, Please enter a valid email address, required, edit." That may actually be fine. Or it may be so verbose that the user can't parse it. Or the opposite: you expected to hear the error and the field had already been refocused and the error wasn't read at all because focus returned to the field before the re render completed.

You cannot know which of these scenarios you're in until you listen. This is what Rung 8 is for.

The workflow (copy this).

This is the sequence to follow every time you conduct manual AT testing. Do the whole sequence for each user flow you are testing.

Step 1: Define the flow before you open the screen reader.
Write down the user task: "User lands on the checkout page, reviews their cart, enters their shipping address, and submits the order." This is your test script. Have it on paper (or on another screen) before you start. Don't improvise mid session.

Step 2: Configure your test environment.
On Windows: open NVDA (or JAWS), launch Chrome (or Firefox), navigate to the URL. On macOS: enable VoiceOver (Command+F5), open Safari, navigate to the URL. Set speech speed to a comfortable level, not so fast that you can't follow, not so slow that you lose patience. Don't mute the speech. Muting and reading the visual buffer defeats the purpose entirely.

Step 3: Skim the page with structure navigation first.
Before driving the flow, get the lay of the land the way an experienced user would. Press H to cycle through headings. Press D (or the equivalent) to check landmarks. Open the rotor or elements list. Ask yourself: does the heading structure give a useful outline? Are there redundant landmarks? Is there a skip link? Write down what you observe.

Step 4: Drive the flow narrating aloud as you go.
Narrate out loud what you hear and what you're doing, as if you were a test pilot calling out instrument readings. "I pressed Tab, I heard 'Shopping cart, heading level 1.' Tab again, 'Blue jacket, medium, $89, remove, button.' Tab, 'Quantity field, 1, stepper.' I pressed up arrow, I heard nothing. I pressed Enter on the button, I heard 'Checkout, button.'" This narration is your test record. Write it down or record audio.

Step 5: When something sounds wrong, pause and investigate.
If an announcement is confusing, stop. Examine the DOM and the accessibility tree using your browser's developer tools (the Elements panel and the accessibility panel show the computed accessible name, role, and state). Compare what the screen reader said to what the tree shows. Note whether the issue is a DOM/ARIA problem (which automation might have caught) or a timing/sequence/meaning problem (which it wouldn't have).

Step 6: Repeat the flow on a second pairing if possible.
If you tested NVDA+Chrome, now try VoiceOver+Safari (or VoiceOver+Safari on iOS). Note any differences. Some issues are browser specific or screen reader specific. Some are present everywhere.

Step 7: Produce the artifact (see next section).

Step 5 loops back into the flow rather than being a one time detour, investigate, then keep driving.

Produce the artifact.

The artifact is a manual AT test plan with a findings section. Format it as follows.

For the three issues section, be specific. "Unhelpful name" is not enough, write "The icon button at the top right of each card is announced as 'button' with no further description. The sighted label 'Remove from wishlist' is visible only to sighted users via tooltip. An aria label matching the tooltip would fix this." That kind of specificity is what makes the plan actionable for the developer who reads it.

A worked example of three commonly found issues that automation misses:

Issue type A, Meaningful name absent despite name being present. An image of a product has alt text that was auto generated from the filename: "IMG 4892.jpg." The automated tool sees alt text and passes. The screen reader user hears "IMG underscore 4892 dot J P G, image" and has no idea what the product is.

Issue type B, Reading order diverges from visual order. A "featured" banner was positioned visually using absolute positioning and appears before the main heading visually, but lives after it in the DOM. Sighted users see the banner first. Screen reader users hear the main heading first, then (much later) the banner content, in the wrong context.

Issue type C, Live region announcement never fires. A search field updates a results count on every keystroke. The live region is present in the DOM. But the JavaScript replaces the entire container element rather than updating its text content, which means the live region is removed and re inserted, and screen readers don't observe insertions of live regions, only changes to existing ones. The user hears nothing as they type.

Pitfalls.

Pitfall 1: Testing only with the screen reader you find easiest.
The tell: Your AT testing log shows only VoiceOver+Safari because that's the one you set up first and it was less intimidating.
Fix: NVDA on Windows and VoiceOver on macOS/iOS represent different user populations and surface different bugs. Prioritize NVDA+Chrome for Windows coverage even if VoiceOver feels more accessible to you as a tester. If time is limited, test critical flows in both rather than testing all flows in one.

Pitfall 2: Muting the speech and reading the visual buffer.
The tell: You turn off or mute the screen reader voice, then read what the screen reader wrote in its log window, or you watch the highlighted element moving rather than listening.
Fix: The speech output is the test. The buffer and the highlight are aids, not the primary signal. Unmute. Listen. The question you're answering is "what would a user who cannot see the screen experience?", you can only answer that by hearing what they would hear.

Pitfall 3: Treating an axe pass as a usability certification.
The tell: The PR description says "axe audit passes with 0 errors" as the accessibility sign off, with no mention of manual testing.
Fix: Frame automated audit results as a necessary but not sufficient condition. "Zero automated violations" should be the minimum bar before manual testing begins, not the finish line. Add a step in your definition of done that requires manual AT testing for flows involving forms, dialogs, or dynamic content.

Pitfall 4: Ignoring mode switch bugs.
The tell: You test a custom dropdown by using Tab to open it and Tab to select an option, which happens to work, but you don't test whether arrow keys work inside the listbox.
Fix: Every composite widget (combobox, listbox, menu, tabs, tree, grid, date picker) should be tested with the specific keyboard interactions defined in the WAI ARIA Authoring Practices for that pattern. If the APG says arrow keys navigate options, test that arrow keys navigate options. If they don't, you have a mode switch or event handling bug.

Pitfall 5: Testing with sighted mouse habits intact.
The tell: You use the mouse to open a dialog, then switch to the keyboard, then use the screen reader to read what's in it.
Fix: If you open the dialog with the mouse, you skipped the test for whether keyboard only activation followed by focus management works correctly. Start from the keyboard. Tab to the button. Activate with Enter. Verify focus moved to the dialog. Drive the dialog with the keyboard. Close with Escape. Verify focus returned. Each of those steps can independently fail.

Pitfall 6: Skipping the "does this flow make sense by ear" judgment.
The tell: You verified that each individual step announced something, but you didn't step back and ask whether the sequence of announcements across the whole flow would be coherent to someone who has never seen the page.
Fix: After completing the step by step test, read your narration log from the beginning as if you had no visual context at all. Ask: if this were all I knew about this interface, would I understand where I am, what I just did, and what I should do next? If the answer is no, find the gap and document it, even if every individual announcement was technically correct.

Terms used.
Assistive technology (AT): Software or hardware that people with disabilities use to access digital content. Screen readers, Braille displays, switch access devices, and voice control software are all AT.
Screen reader: A type of AT that reads aloud (and drives Braille output for) the accessibility tree, allowing users who cannot see the screen to navigate and interact with digital interfaces.
NVDA: NonVisual Desktop Access, a free, open source screen reader for Windows, widely used and commonly paired with Firefox or Chrome for web testing.
JAWS: Job Access With Speech, a commercial Windows screen reader with a large enterprise and government user base, commonly paired with Chrome or Firefox.
VoiceOver: Apple's built in screen reader on macOS, iOS, and iPadOS. The primary screen reader for Apple platforms and the dominant screen reader for mobile web users on iOS.
TalkBack: Google's built in screen reader for Android devices.
Browse / virtual mode: The default reading mode in Windows screen readers (NVDA, JAWS) in which the screen reader intercepts keystrokes and uses them for navigation (H for next heading, D for next landmark, etc.) rather than passing them to the browser.
Focus / forms mode: The mode Windows screen readers switch into when the user enters an interactive element. In this mode, keystrokes pass through to the browser/application rather than being intercepted by the screen reader.
Rotor / elements list: A navigation mechanism that provides a structured list of elements by type (headings, links, form fields, landmarks) allowing users to jump directly to the element they want. Called the rotor on VoiceOver (VO+U); the Elements List on NVDA/JAWS.
Accessibility tree (AX tree): The parallel structure derived from the DOM that browsers expose to assistive technology via platform accessibility APIs. It contains roles, names, states, and values, not visual appearance.
Accessible name: The label that identifies an element in the accessibility tree. For a button, it might come from its text content, an aria label, or an aria labelledby reference. The accessible name is what the screen reader announces when focus reaches the element.
Live region: A region of the page marked with aria live (or an equivalent role) that causes screen readers to announce updates to its content without moving focus.
aria live (polite / assertive): The attribute that controls live region announcement timing. Polite waits until the screen reader finishes current speech; assertive interrupts immediately.
aria atomic: An attribute on live regions that controls whether the entire region is re read on any change (true) or only the changed portion (false).
Role: The semantic type of an element in the accessibility tree (button, link, heading, dialog, listbox, etc.). Determines how screen readers announce the element and what keyboard interactions users expect.
State / value: Dynamic properties of an element in the accessibility tree, such as aria expanded (open/closed), aria checked (checked/unchecked), aria invalid (error state), or aria selected (selected in a list).
Landmark: A region with a structural semantic role, main, nav, header (banner), footer (contentinfo), aside (complementary), form, search. Used by screen reader users to jump quickly to major sections.
Heading hierarchy: The structured outline of headings (H1 through H6) that screen reader users use to skim and navigate page content.
WAI ARIA Authoring Practices (APG): The W3C document that specifies keyboard interaction patterns and ARIA usage for common widget types (dialogs, menus, tabs, comboboxes, etc.). The authoritative reference for how composite widgets should behave.
Composite widget: An interactive UI component that contains multiple focusable child elements and manages focus internally, examples include listboxes, tab panels, menus, trees, grids, and comboboxes.
axe core: An open source accessibility rules engine by Deque Systems, embedded in browser devtools, Lighthouse, and many CI pipelines. Catches structural accessibility violations automatically.
Lighthouse (a11y audit): Google's automated auditing tool, available in Chrome DevTools, which includes an accessibility category powered largely by axe core.
Verbosity: The level of detail a screen reader announces for each element. Higher verbosity includes more state, role, and hint information. Lower verbosity announces less. Users configure verbosity to their preference.
Reading order: The sequence in which a screen reader traverses content, determined by DOM order. Visual order and reading order can diverge when CSS is used to reposition elements visually.
Focus management: The practice of programmatically moving keyboard focus at predictable, helpful moments, into a dialog when it opens, back to a trigger when it closes, to an error summary after a failed form submission.
Interoperability matrix: The full set of combinations of screen reader, browser, and operating system that a team considers "supported." Different pairings produce different behavior; the matrix defines which combinations must pass testing.

Going deeper.

Read: The WebAIM Screen Reader User Survey (published periodically) provides real data on which screen readers people use, how they configure them, and what kinds of pages they find most difficult. Reading it grounds your testing priorities in actual user behavior rather than assumptions.

Read: The WAI ARIA Authoring Practices Guide (APG) at w3.org includes example implementations with keyboard interaction descriptions. For any composite widget you build, read the APG pattern and compare your implementation's behavior to it before testing with AT.

Practice: Set up NVDA on a Windows machine (it is free to download) and spend thirty minutes navigating a site you use every day, a news site, a shopping site, your own product, with only the keyboard and screen reader, no mouse, speech on. The goal is to develop an ear for what "normal" sounds like so that "abnormal" becomes obvious.

Practice: Run axe on a page, fix all the violations, then run the manual test plan workflow on the same page. Compare your findings. The delta, what the manual test surfaced that axe did not, is your intuition calibration for the automation ceiling.

Bridge to Rung 9: You have now learned to test one screen reader pairing and document what you hear. But one pairing passing is not robustness. NVDA+Chrome and VoiceOver+Safari do not always agree. VoiceOver on iOS behaves differently from VoiceOver on macOS. JAWS has its own history of workarounds that produces different announcements than NVDA for the same DOM. Add to this the population of users who run non default speech speeds, custom verbosity settings, different OS versions, and different browser versions, and you have the interoperability long tail. Rung 9 is about making design decisions that degrade gracefully across this matrix, and about the additional dimensions of accessibility, motion sensitivity, contrast preferences, zoom and reflow, and mobile AT, that round out what it means to serve the full population of users who need accessible interfaces.


Part 20. At Ecosystem Dialog.

AT ecosystem & Dialog primitive.
The web is used by people with motor, visual, and cognitive differences through a wide family of assistive technologies, not just screen readers, and a primitive that is accessible by construction is the clearest proof that you understand all of them.

Intuition.

Most engineers have heard of screen readers. But accessibility is really about one universal question: "Can every user operate every interactive thing?" Different users answer that with completely different tools:
Someone with severe motor impairment uses switch control, a single physical button (or sip and puff tube) that scans through focusable elements one at a time. They cannot move a pointer at all.
Someone with a repetitive strain injury uses voice control (Dragon NaturallySpeaking, macOS Voice Control), they speak the name or number of what they want to click. If an element has no accessible name, it's invisible to voice.
Someone with low vision uses magnification software (ZoomText, OS 10x zoom), they see a small viewport window over a magnified view. If your UI hides focus rings or moves content around, they lose their place constantly.
Screen readers synthesise the accessibility tree as speech or braille output, role, name, state, live regions.

All four groups depend on exactly the same underlying infrastructure: the accessibility tree the browser computes from your DOM and ARIA. Get the tree right and all four tools work. The primitive is where all the requirements converge.

What's actually happening.

The browser maintains two parallel trees: the DOM and the accessibility tree (AX tree). The AX tree is what AT queries, it contains roles (dialog, button, combobox.), computed accessible names, and state (, etc.).

A correctly built dialog must satisfy six structural requirements:
+, tells AT this is a modal surface. AT implementations use to hide the content behind the dialog from the virtual cursor, preventing the screen reader or voice control from "leaking out" through the backdrop., points to the heading inside the dialog. The AT announces the dialog's title when it opens, so the user immediately knows what they are in., points to supplemental description text. Read by screen readers on focus, and also available to voice control as context.
Focus trap (Tab / Shift+Tab), keyboard and switch users navigate with Tab. Without a trap, Tab leaves the dialog and lands on the blurred content behind the backdrop, which is invisible to sighted users but fully reachable by AT. The trap must cycle (last becomes first and first becomes last).
Escape closes, the universal dismiss gesture. Both keyboard users and switch users who've set up an Escape action expect this. Omitting it strands users inside the dialog.
Return focus on close, when the dialog closes, focus must go back to the element that opened it. If focus drops to, keyboard and switch users have to navigate from the top of the page to find their place.

Switch control works by the OS or AT scanning through focusable elements in DOM order at a timed interval (or on demand). The user presses their switch when their desired element is highlighted. This means: (a) everything that needs to be reachable must be focusable; (b) correctly removes items from scan order; and (c) focus trap behaviour must work identically, the scanner must not escape the dialog.

Voice control assigns numbers to all elements that have a computable accessible name. An element without a name (e.g., an icon only button with no ) gets no number and cannot be targeted by voice. This is why on the no button is load bearing, not optional.

Walkthrough.

The demo has two panels: an AT mode selector on the left and the demo stage on the right.

AT mode selector.

Choose one of four modes to simulate the constraints of that user:
Mouse / Touch, baseline. Click "Open Dialog" to open the dialog. Nothing special is visualised; this establishes the baseline to compare against.
Keyboard navigation, Tab through the page. Press Enter on "Open Dialog". Inside the dialog Tab cycles between the close button, Secondary, and Confirm. Press Shift+Tab to go backwards. Every Tab wrap is logged. Press Escape to close.
Switch control, Press Space to advance the scan position (simulating the AT scanner moving to the next focusable element). The currently scanned element lights up in amber. Press Enter to activate it. The AT event log shows each scan advance so you can count the steps needed to reach each target. Notice that inside the dialog the scan cannot escape, the focus trap catches it.
Voice control, Every interactive element on screen shows a blue numbered badge (or a red badge if the element has no accessible name). You would speak "click 1" to activate the trigger button, or "click X" for elements inside the dialog. The close button shows a number because it has, if you removed that label the badge would become and voice control could not target it.

The Dialog primitive.

Clicking "Open Dialog" (or activating it via keyboard/switch/voice) opens the dialog overlay. Inside the dialog you'll see:
A checklist of all six a11y requirements, each with the exact ARIA attribute or behaviour that satisfies it.
A close  button, a Secondary button, and a Confirm button, enough targets to exercise Tab cycling.

Every close path, clicking no, clicking Secondary, clicking Confirm, pressing Escape, clicking the backdrop, returns focus to the trigger button. This is logged in the AT event log at the bottom.

AT event log.

Every semantically meaningful event is logged: dialog open/close, focus trap wraps, scan position changes. This surfaces what AT users experience even when nothing visually dramatic happens.

Tools.
React (useState, useEffect, useRef, useCallback), drives the dialog's open/close state, focus management lifecycle, and event handler registration. Use useRef to hold the pre dialog focus target for restoration; use useEffect to fire focus imperatively after the DOM paints.
(AnimatePresence, motion.div), animates dialog entrance and exit. Note: animations must respect; in production add useReducedMotion and skip or shorten animations.
ARIA attributes (role, ), the accessibility tree contract. These are not visual; they are the API your AT consumes.
document.querySelector / focusable selector pattern, the standard technique for finding all tabbable children inside a focus trap. In production use a library like or which implement this correctly across edge cases (hidden elements, inert, shadow DOM).
Chrome DevTools becomes Accessibility panel (Elements tab becomes Accessibility sub panel), inspect the AX tree for any element. Verify the computed name, role, and state. Use this whenever you are unsure whether ARIA is wired correctly.
axe DevTools browser extension, automated WCAG 2.1 AA audit in one click. Catches missing labels, invalid ARIA, insufficient contrast, and focus order problems. Run it on every new component before shipping.
macOS VoiceOver, navigate with VO+arrow keys; open a dialog and verify the title is announced, that VO+Tab stays trapped inside, and that Escape closes and restores focus. The quickest screen reader smoke test on a Mac.
Dragon NaturallySpeaking / macOS Voice Control, enable macOS Voice Control (System Settings becomes Accessibility) and say "show numbers" to see the voice control overlay on any page. Any button showing instead of a number is broken for voice users.
Switch Control (macOS / iOS), enable in System Settings becomes Accessibility becomes Switch Control. Scan through your UI with the keyboard switch and confirm the dialog trap holds.
Chrome DevTools becomes Performance panel, record a profile while opening the dialog. Verify the focus management code does not cause layout thrash (reading offsetTop then writing style in a loop).
NVDA (Windows, free), the most widely used screen reader. Open Firefox + NVDA and navigate the dialog; verify form mode activates inside inputs and browse mode is suppressed by.


Part 21. Motion Preferences Cross At.

Rung 9, Motion, Preferences, and Robust Cross AT Design.
A spec valid interface can still fail real people: expert level accessibility means honoring human variation, vestibular disorders, OS level preferences, zoom needs, mobile AT, and navigating the messy reality that ARIA support differs across the screen reader/browser/OS combinations your users actually run.

Tier: Expert Lesson handle: A robustness note, the reduced motion change, the zoom/reflow check result, and one ARIA support risk with its mitigation.

Intuition.

Imagine you have just finished building a concert hall. Every seat meets fire code. The acoustics are mathematically ideal. The sightlines pass the architect's checklist. Then opening night arrives and a third of the audience can't read the program because the venue only ordered it in 8 point print, the emergency lighting strobes at a frequency that triggers seizures in people with photosensitivity, and the aisle width, technically legal, is too narrow for any wheelchair made in the last decade.

The hall passed every formal test. It still fails the people inside it.

At rung nine, that is exactly where you are. You understand WCAG success criteria. You can write valid ARIA. You know how to manage focus in a modal. But the people who will use what you build are not reading your spec, they are living inside a body that may have a vestibular disorder that makes large parallax animations nauseating. They are running Windows with High Contrast Mode on because it is the only way their low contrast visual field becomes legible. They are on a decade old Android phone using TalkBack and Chrome, not the NVDA plus Firefox pairing you tested in QA. And when they zoom to 400% on a 1280 pixel screen, your beautifully responsive layout clips the submit button off the edge of the viewport.

Expert accessibility is not about passing the tests. It is about designing for the full distribution of humans and technology stacks that will arrive at your door, and making choices that degrade gracefully when the environment is not exactly what you assumed.

What's actually happening.

Vestibular disorders and the physics of motion.

The vestibular system is the part of the inner ear that tracks spatial orientation. When the brain's balance signal from the ear disagrees with what the eyes report, for example, a large parallax scroll effect moves the screen background at a different rate than the foreground, the mismatch can trigger genuine nausea, dizziness, or migraine. This is not a preference. It is a neurological response to conflicting spatial signals, and it can incapacitate someone for hours after a brief exposure.

The conditions that cause this range from Benign Paroxysmal Positional Vertigo to vestibular migraine to Meniere's disease. They are more common than most developers expect, and they are often invisible, the person looks fine, but a full viewport slide animation just made their afternoon unbearable.

Motion in interfaces comes in many forms: parallax scrolling, full viewport transitions that slide or zoom, auto playing video, infinite scroll animations, looping CSS animations, decorative spinning or pulsing elements. Any of these that is large scale and sustained is a potential trigger.

The core principle here is: motion must never be the only signal that something happened, and non essential motion must be suppressible. If the only way a user knows their cart item was added is that a bubble "flies" from the product image to the cart icon in the corner, a user who has disabled motion receives no feedback at all. You needed the motion to carry information; instead, you should have had both the motion for sighted users who enjoy it and a text update, a badge count change, or a status message that conveys the same information without animation.

prefers reduced motion: what it is and how to honor it.

is an OS level preference. The user sets it once in their operating system or browser settings, and the media query fires for every site they visit. As an author you do not need to build a settings panel or a cookie preference; you just need to listen.

In CSS:

Or, if most of your users prefer animation and only a fraction reduce it, you can write the no motion case as the default and add motion for those who haven't reduced it:

This second pattern, "motion by exception", is arguably more robust because it means users who have not touched their OS preference but are still sensitive never accidentally encounter motion.

In JavaScript you can read the preference imperatively:

This matters when you are driving animation via JavaScript (GSAP, React Spring, Framer Motion, vanilla requestAnimationFrame loops). The media query alone does not stop JavaScript animations; you have to check and gate them in your code.

What "reduced" actually means is worth thinking through carefully. WCAG success criterion 2.3.3 (AAA) asks that motion triggered by interaction can be disabled. The AA bar, backed by criterion 2.3.1, covers flashing at harmful frequencies. But best practice at expert level goes further: honor by removing or taming every non essential animation, not just the ones WCAG technically requires.

"Taming" motion rather than removing it entirely is often the right call. A slow, gentle fade conveys the same "something appeared" signal that a fast slide did, without the large scale spatial displacement that triggers vestibular responses. An instant visibility toggle is often fine for widgets (dropdown menus, accordions). A progress indicator's spinner can be replaced with a static hourglass icon. The test is: does the information the animation was conveying still reach the user?

What counts as essential motion? A video game where the motion is the product is obviously essential. A loading progress bar that shows actual progress (not just spinning decoration) conveys information that is lost if you freeze it. An animation that demonstrates a physical process, how a joint replacement works, how to fold origami, may be load bearing enough that you should instead provide a text/static image alternative rather than suppressing the video. These are judgment calls. Document them.

Whether an animation survives depends on whether its information can travel by another channel.

Other OS preferences: contrast, colors, transparency, text size.

gets the most attention but it is one of a family of media features that express user preferences set at the OS level.

has two values of practical interest: more (the user has requested higher contrast, common in Windows accessibility settings) and less (lower contrast, sometimes used by users with certain sensory sensitivities). You can adjust color choices in response. Be careful not to fight this preference by overriding it with something that looks "nicer" by your aesthetic standards but reduces the contrast the user specifically requested.

and Windows High Contrast Mode deserve special attention because they actively override most of your color declarations. The OS replaces your palette with a small set of system colors, typically a very high contrast pairing like bright yellow on black or white on black, with specific semantic roles for link colors, button colors, disabled text, and so on. This mode exists for users whose vision requires very high contrast to distinguish any detail at all.

The thing that breaks most often in forced colors mode is backgrounds as images used to convey information. If you use to display an icon or a meaningful graphic, that image is stripped in High Contrast Mode. The user sees nothing. Any icon delivered via a CSS background image with no text alternative effectively vanishes. The fix is to either use an with proper alt, an inline SVG with, or add a media query that uses a CSS mask or border to ensure the element remains visible:

Similarly, custom focus indicators built entirely from plus a colored background change often vanish in High Contrast Mode, leaving users with no visible focus at all. Always ensure your focus styles include at least a contrasting outline that will survive color overrides.

is a media query for users who find translucent or "frosted glass" UI elements visually confusing. Semi transparent overlays can make text behind them harder to read. When this preference is set, replace semi transparent surfaces with opaque equivalents.

OS text size and browser zoom interact differently than many developers assume, and conflating them creates problems. OS text scaling (set in system accessibility settings) typically adjusts rem values without changing the viewport width. Browser zoom (Ctrl/Cmd + plus) scales the entire page, including layout, and effectively narrows the viewport. Both must produce readable, usable interfaces.

The two preferences change different things, so a fix that survives OS text scaling can still fail at 400% browser zoom.

Zoom and reflow: the geometry of accessibility.

WCAG Success Criterion 1.4.4 (Resize Text, AA) requires that text can be resized up to 200% without loss of content or functionality. WCAG 1.4.10 (Reflow, AA) goes further: content must be presentable without horizontal scrolling or clipping at a viewport width equivalent to 320 CSS pixels (which corresponds roughly to 400% zoom on a 1280px screen).

What actually breaks at high zoom:

Fixed width containers. A layout that was fine at 100% zoom becomes a horizontal scroll disaster at 400% zoom because the effective viewport is only 320px wide. Every fixed pixel width that exceeds the zoomed viewport creates overflow. The fix is relative units: in ch or, on containers, flexbox and grid that wrap intelligently.

Absolute positioning that escapes flow. Elements positioned with and fixed left/top pixel values do not reflow with text zoom. They stay put while everything else moves around them, creating overlaps. Reserve absolute positioning for things that genuinely need to escape flow (tooltips, dropdowns); use it sparingly in body level layout.

Clipped text in fixed height containers. A card with clips when the user zooms to 200% and the text size doubles. Use instead and allow the container to grow.

Two dimensional scrolling. Horizontal scrolling for data tables or code blocks is acceptable (WCAG carves out an exception for content that requires two dimensional layout). But page level horizontal scrolling, needing to scroll both directions to read ordinary content, violates 1.4.10.

Testing zoom means actually zooming. Set your browser to 200%, then 400%. Resize the window to 320px wide. Scroll through every state of the interface: empty, filled, error, loading. The layouts that break at zoom almost always had some fixed pixel assumption buried in a component no one thought to test. Finding them requires the manual check.

Mobile and touch AT: TalkBack and VoiceOver for iOS.

Rung 8 covered NVDA and VoiceOver on desktop. Rung 9 adds the mobile AT layer, because a significant and growing share of AT users access the web from phones.

TalkBack (Android) and VoiceOver on iOS are fundamentally gesture based. They do not use a keyboard because most phones have no physical keyboard. Instead they use swipe gestures to navigate between elements, double tap to activate, and various two finger and three finger gestures for page navigation, reading speed, and rotor navigation.

Both TalkBack and VoiceOver on mobile read from the accessibility tree, just like their desktop equivalents. The same fundamentals apply: semantic elements, accessible names, live regions for dynamic updates. But the interaction model differences matter for a few specific things.

Gesture alternatives. If your interface requires a custom gesture, pinch to rotate a map, a multi finger swipe to dismiss a sheet, a drag and drop that requires a path gesture, you must provide a simpler alternative. WCAG Success Criterion 2.5.1 (Pointer Gestures, A) requires that any functionality that uses a multipoint or path based gesture can also be achieved via a single pointer mechanism (tap, double tap, or tap and hold). This is not about AT, it is about motor accessibility generally, but it overlaps heavily with AT gesture alternatives because TalkBack and VoiceOver intercept complex gestures for their own navigation.

Target sizes. WCAG 2.5.5 (Target Size, AAA) and the updated 2.5.8 (Target Size Minimum, AA in WCAG 2.2) address touch target dimensions. Small tap targets, icon buttons, close X buttons, inline links in dense text, are consistently the most common cause of motor accessibility failures on mobile. The practical guidance: make interactive targets large enough that a shaking or imprecise finger can reliably activate the intended element without hitting its neighbor. Spacing between targets matters as much as the target itself.

TalkBack and VoiceOver differ in their ARIA support. Just as NVDA and JAWS differ in how they handle certain ARIA patterns on desktop, TalkBack (backed by Chrome's accessibility engine on Android) and VoiceOver (backed by WebKit on iOS) handle ARIA properties with sometimes different results. An region that fires reliably in NVDA/Firefox may be delayed or dropped in TalkBack/Chrome. A custom combobox pattern that works perfectly in VoiceOver/Safari may misbehave in TalkBack. This is the mobile dimension of the interoperability matrix.

The interoperability matrix: why "valid per spec" is not enough.

Here is the uncomfortable expert reality: ARIA support across the combinations of screen reader, browser, and operating system is not uniform. It never has been. The specification describes what should happen. The implementations describe what does happen. The gap between those two is non trivial and shifts with every product update.

The combinations in widest use among AT users have historically clustered around a few dominant pairings: JAWS with Chrome on Windows, NVDA with Firefox or Chrome on Windows, VoiceOver with Safari on macOS, VoiceOver with Safari on iOS, and TalkBack with Chrome on Android. These are not the only pairings, but they represent a large share of real world usage. Each of these combinations has a slightly different set of supported ARIA features, a different virtual/browse mode behavior, a different set of quirks with live regions, and different behavior with complex widget patterns like comboboxes.

The specific gaps shift over time as screen readers and browsers update. What was broken in NVDA with a certain pattern two years ago may now work. What works in JAWS today may be broken in a future update. This is why fabricating specific numbers would be dishonest, a benchmark from any particular point in time becomes stale. What matters is understanding the shape of the problem and knowing how to navigate it.

The shape of the problem:
Newer ARIA features take time to percolate. A role or property added to the ARIA spec may take a year or two before all major AT/browser combinations support it reliably. Treating it as production safe the week it ships is a mistake.
Complex widget patterns have more surface area for divergence. A with an accessible name works correctly everywhere. A custom combobox with, and managed focus has many more moving parts and therefore many more places where a specific AT/browser pair might not implement it identically.
VoiceOver on iOS and macOS differ from each other in subtle ways despite sharing a name. What holds for the desktop may not hold for the mobile version.
Browse mode vs. focus mode behavior differs between NVDA and JAWS, affecting how users navigate your content and which keystrokes are available. A pattern designed specifically around JAWS's virtual cursor behavior may surprise NVDA users.

Robust, gracefully degrading design strategy.

Given all of this, how do you design for reliability across the matrix without testing every possible combination?

First: prefer native semantics. A native element does not rely on ARIA to announce itself as a button, the browser's accessibility tree populates its role directly from the element type. A requires ARIA processing, focus management, and keyboard event handling to approximate what does for free. Native elements have decades of AT support. They are the most battle tested path. At every design decision point, ask whether a native element can do the job before reaching for ARIA.

Second: choose well supported patterns over cutting edge ones. The WAI ARIA Authoring Practices Guide (APG) publishes patterns; not all of them have equal AT support in practice. A disclosure widget (a that toggles on a sibling region) is simpler and more broadly supported than a full menubutton pattern. For navigation that can be implemented as either, the disclosure approach degrades more gracefully. Choose boring, well supported ARIA over exciting, spec new ARIA when your user base is broad.

Third: treat newer ARIA features as progressive enhancement. If you use a new ARIA property that only some AT handle well, ensure the interface is still operable without that property. The additional information it provides when supported is a bonus. The core function should not depend on it. This is graceful degradation applied to AT support.

A new ARIA property is safe to ship only when the widget still works for whoever's AT doesn't recognize it.

Fourth: test the pairings your users actually run. If your analytics suggest most of your AT users are on Windows (which is common, a large share of JAWS and NVDA users are there), test more thoroughly on those pairings. If your product is a mobile consumer app, TalkBack and VoiceOver iOS may deserve the most testing time. Testing two or three real pairings in real browsers reveals the cross AT gaps that automated tools cannot find. One passing pairing proves nothing about the others.

Fifth: prefer announcement methods with broad support. on a region, updated by changing its text content, is very broadly supported for dynamic announcements. Complex role combinations for live regions (like or ) have more implementation variance. When in doubt, test your chosen approach across at least two AT pairings before shipping.

Sixth: document ARIA risk explicitly in your component library. When you use a pattern that has known AT support variability, note it in the component's documentation: "This combobox pattern is known to behave differently in VoiceOver/iOS; test on that pairing before launching." This turns institutional knowledge into something actionable rather than letting it live only in one engineer's head.

The workflow (copy this).

Goal: Deliver a robustness note for one motion heavy or zoom fragile interface section and one ARIA driven widget.
Identify your motion inventory. List every animation in the component or page: CSS transitions, keyframe animations, JavaScript driven motion, auto playing video, scroll triggered effects. Flag each as essential (conveys information that would be lost without it) or decorative (purely aesthetic).
Add the reduced motion path. For each decorative animation, write a media query block that removes or tames it. For animations that carry information, ensure the information is also conveyed through a non motion means (text, badge count, visible state change, live region announcement). Test by enabling the OS preference (on macOS: System Settings Accessibility Display Reduce Motion; on Windows: Settings Ease of Access Display Show animations in Windows) and walking through every interaction.
Verify reflow at zoom. Set browser zoom to 200%. Check that no content clips, no text overflows its container, no horizontal scrollbar appears on body content. Then set zoom to 400% and repeat. Note every place a fixed pixel width or height caused a layout failure. Convert those values to relative units or equivalents. Re check.
Check High Contrast Mode. On Windows, enable High Contrast (Settings Ease of Access High Contrast) or use a browser extension that simulates forced colors. Walk through your UI. Identify any icon or meaningful graphic delivered via CSS that disappears. Identify any focus indicator that vanishes. Fix by adding media query overrides or switching to foreground color safe patterns.
Identify your most fragile ARIA pattern. Pick one complex widget in your interface, combobox, custom menu, carousel with custom controls, date picker. Ask: how many ARIA properties is this pattern relying on for its core function? Which of those are newer or less universally supported? What happens in a AT/browser combination where that property is ignored or misbehaved?
Choose the robust alternative or add a fallback. Either simplify the ARIA pattern (reduce reliance on newer properties), or document a specific fallback behavior for AT combinations where the pattern is fragile (e.g., ensure the underlying functionality is reachable without the custom widget).
Test across at least two AT pairings. Walk through the motion changes and the ARIA widget in a second AT/browser pairing beyond the one you normally use. Note any behavioral difference. Decide whether it is a showstopper or an acceptable degradation.
Write the robustness note (see artifact below).

Produce the artifact.

Pitfalls.

Pitfall 1: Ignoring prefers reduced motion entirely
The tell: your site has smooth scroll, parallax hero sections, slide in cards, and a floating cart animation, and none of it changes when the user has reduced motion enabled. You thought "it's just a preference, not a requirement."
Fix: audit every animation on the page. Add blocks or write the motion by exception pattern from the start. Check it yourself by toggling the OS setting.

Pitfall 2: Motion as the only feedback signal
The tell: you added a delightful animation where a product thumbnail "flies" into the shopping cart icon when a user clicks "Add to cart." No aria live region fires. No badge count updates. No text changes. A user with reduced motion, or a user who blinked, has no idea if the action succeeded.
Fix: decouple the information from the motion. The cart badge should update its count (and its accessible label) regardless of whether the fly to animation plays. An aria live region can announce "Item added to cart" without any animation at all.

Pitfall 3: Fixed pixel values that shatter at zoom
The tell: your layout looks fine in all your design comps and all your browser screenshots at 100% zoom. At 400% zoom, the login form's password field is half off screen and the submit button is clipped behind the viewport edge.
Fix: audit every width, height, and set in hard pixels on layout critical elements. Replace fixed widths with in or ch. Replace fixed heights with. Use rem for font sizes. Test at zoom before shipping.

Pitfall 4: Background image icons that vanish in forced colors mode
The tell: your icon system uses CSS for decorative and functional icons alike. In Windows High Contrast Mode, all those icons disappear because forced colors strips background images. Navigation controls become blank squares.
Fix: deliver icons via with alt, inline with, or CSS (which can work in forced colors because the mask shape is applied using the text color, not stripped). Where CSS background icons remain, add a fallback that makes the element shape visible another way.

Pitfall 5: Tiny touch targets
The tell: your desktop UI has compact icon buttons, a small close X in the corner of a toast notification, a kebab menu icon that is 16 no 16 pixels, inline pagination dots that are 8px circles with 4px gaps between them. You designed them for a mouse. On mobile, users are tapping with a finger that covers 40, 60 pixels.
Fix: set minimum touch target dimensions. 44 no 44 CSS pixels is the widely cited floor, but target size includes any transparent padding or margin you add around a visually small element, the invisible tappable area can exceed the visible element. Ensure tight groupings of small controls have enough spacing that tapping one does not hit an adjacent one.

Pitfall 6: One passing AT pairing declared as "AT tested"
The tell: your QA process says "tested with screen reader" and the report shows it was tested in VoiceOver/Safari on macOS. That is exactly one of the five or six relevant pairings. Your custom combobox works in that pairing. It fails silently in NVDA/Firefox because is not triggering option announcements as expected in that combination.
Fix: explicitly name which pairings were tested. Acknowledge the ones that were not. Prioritize a second pairing that is genuinely different from your first, e.g., if you tested VoiceOver/Safari/macOS, also test NVDA or JAWS on Windows. Different screen readers on the same browser often reveal different gaps.

Pitfall 7: Deploying a bleeding edge ARIA pattern with no fallback
The tell: you implement a new ARIA pattern that was just added to the APG. It works beautifully in your local VoiceOver. You ship it. Users on older JAWS versions or NVDA report that the widget is completely inoperable, the new ARIA roles are unrecognized and the fallback behavior is. nothing. The div is not keyboard focusable at all without the role doing its job.
Fix: treat new ARIA features as progressive enhancement. Ensure the core function of any widget is operable even if the ARIA layer is stripped. For a custom combobox: the input should remain typeable and the listbox options should be reachable by some means, even if the ARIA enhanced UX does not fully engage. When relying on a newer ARIA feature, note it explicitly and confirm what happens in the at risk pairings.

Terms used.
Vestibular disorder, A condition affecting the inner ear's balance system that can cause nausea, dizziness, or migraine in response to large scale visual motion, such as parallax scrolling or full viewport slide transitions.
prefers reduced motion, A CSS media feature that reflects an OS level user preference for less motion. When set to reduce, the user has indicated that non essential animations should be tamed or removed.
prefers contrast, A CSS media feature reflecting a user's preference for more or less contrast. The more value indicates the user wants higher contrast than the default; less indicates the opposite.
Forced colors / High Contrast mode, An OS accessibility mode (most associated with Windows High Contrast Mode) in which the operating system overrides most author defined colors with a small set of high contrast system colors. Backgrounds as images are stripped; only foreground elements with color values that map to system color keywords remain visible.
Zoom / reflow, Zoom is the browser or OS scaling of the rendered page. Reflow refers to whether content reorganizes into a single column (or otherwise non horizontally scrolling) layout at high zoom levels. WCAG 1.4.10 requires content to reflow at 320 CSS pixel equivalent width without horizontal scrolling.
Target size, The dimensions of an interactive control's tappable/clickable area, including any padding that expands the hit zone beyond the visible element. Small target sizes cause motor accessibility failures, especially on touch interfaces.
Gesture alternative, A simpler interaction mechanism that provides the same function as a complex or multipoint gesture. WCAG 2.5.1 requires that any functionality relying on a multipoint or path based gesture also have a single pointer alternative.
TalkBack, Google's built in screen reader for Android. It is gesture based, intercepts touch events for navigation (swipe to move between elements, double tap to activate), and uses the Chromium accessibility engine when paired with Chrome.
VoiceOver, Apple's built in screen reader, available on macOS (keyboard driven) and iOS/iPadOS (gesture driven). VoiceOver/iOS and VoiceOver/macOS share a name but have behavioral differences in ARIA support and gesture interaction.
NVDA, NonVisual Desktop Access, a free open source Windows screen reader. Commonly tested paired with Firefox or Chrome. Uses a virtual/browse cursor model similar to JAWS.
JAWS, Job Access With Speech, a commercial Windows screen reader with the largest enterprise install base. Paired most commonly with Chrome. Has its own implementation choices that sometimes differ from NVDA.
Interoperability matrix, The set of screen reader + browser + OS combinations relevant to your user base. ARIA feature support and widget behavior differ across cells of this matrix; testing one cell does not prove another cell works.
Graceful degradation, A design strategy in which a feature is built to work optimally in well supported environments and to fall back to a less rich but still functional experience in environments with limited support, rather than breaking entirely.
Progressive enhancement, The complement to graceful degradation: start with a minimal baseline that works everywhere, then layer enhanced functionality on top for environments that support it. Applying this to ARIA means ensuring the baseline widget works without the ARIA enhancement.
Assistive technology (AT), Software or hardware that helps people with disabilities interact with computers. Screen readers, magnification software, switch access, and voice control tools are all AT.
ARIA, Accessible Rich Internet Applications, a set of HTML attributes (roles, states, and properties) that add accessibility semantics to elements that have none natively. Subject to varying support across the interoperability matrix.
aria activedescendant, An ARIA property on a composite widget's container (such as a listbox or combobox input) that points to the ID of the currently focused option within that container, as an alternative to physically moving DOM focus to each option.
WAI ARIA Authoring Practices Guide (APG), W3C published guidance on building accessible widgets with ARIA, including interaction models and code examples. The patterns described have varying degrees of real world AT support.
Live region, An element marked with (or a live region role like ) that causes screen readers to announce updates to its content without the user explicitly navigating to it. Broadly supported but with behavioral variation across AT pairings.
Semantic HTML, HTML elements used according to their meaning rather than their default visual appearance. Semantic elements (button, nav, h1, label) contribute correct roles to the accessibility tree automatically.

Going deeper.

Read:
MDN's documentation on, covers the media query syntax and the values with browser support notes.
The WCAG Understanding documents for 1.4.4 (Resize Text), 1.4.10 (Reflow), 2.3.3 (Animation from Interactions), and 2.5.1 (Pointer Gestures), each "Understanding" document explains the intent and gives real world examples beyond the success criterion text itself.
The WebAIM Screen Reader User Survey, published periodically, it surveys which AT and browser pairings real users rely on, and which ARIA features they report problems with. Use it to prioritize which cells of the interoperability matrix matter most for your audience.
Eric Bailey's writing on, concrete, practical, and avoids the trap of treating it as a checkbox.

Practice:
Take a landing page with scroll triggered animations. Enable reduced motion on your OS and walk through every scroll interaction. Identify what information was carried only by motion and add non motion equivalents.
Set your browser to 400% zoom and resize the window to 320px wide. Find the first layout that breaks and trace the offending CSS property. Fix it with a relative unit.
Enable Windows High Contrast Mode (or a browser DevTools forced colors simulation) on a component library. Find the first element that disappears or becomes invisible. Fix it.
Run your most complex ARIA widget in a second AT/browser pairing you do not normally test. Document what is different.

Bridge to Rung 10: At rung nine, you know how to make any individual interface robust. The problem is that "any individual interface" becomes "every pull request, every new component, every design handoff" across a team of ten, twenty, or fifty engineers. No expert can personally review every change. Rung 10 is about making the organization itself the accessibility enforcer, encoding these patterns into a design system that prevents the mistakes by default, into CI gates that catch regressions before they ship, and into a definition of done that no ticket can close without accessibility evidence. The skills you built across rungs 1, 9 become the specification. Rung 10 is about making them the default.


Part 22. A11y Ci Gate.

a11y CI gate.
Accessibility is not a feature you add at the end, it's a quality bar you enforce at the merge gate, the same way you enforce tests and type safety.

Intuition.

Imagine your team agrees on a code style guide. You don't trust that everyone will follow it, you add ESLint to CI and fail the build when they don't. Accessibility works the same way. Without automation, a11y regressions slip in silently: a developer replaces a with a styled, another drops an image with no alt, and neither shows up in a code review.

The axe core CI gate is the enforcement layer. It runs automated accessibility checks against every component on every PR. If anything violates WCAG AA, the build fails and the merge is blocked, exactly like a failing unit test. This is what turns accessibility from a nice to have into an org level invariant.

What's actually happening.

axe core is Deque's open source accessibility rules engine. It takes a DOM node, walks the accessibility tree, and checks rules derived from WCAG 2.0/2.1/2.2 and WAI ARIA specs. Each rule produces a verdict: pass, violation, incomplete (needs human review), or inapplicable. Violations come tagged with an impact level, critical, serious, moderate, or minor, and a WCAG success criterion.

In a real CI pipeline the typical setup is:
Build Storybook, every component gets its own isolated story, so axe can test it outside the full application.
(or / ), runs axe against each story's rendered DOM.
Fail on critical / serious, most teams block on those two and warn on moderate / minor, because the critical ones (missing labels, missing alt text, keyboard traps) have the biggest real world impact.
Publish a structured report, post the violation list as a PR comment so developers see exactly what to fix without leaving GitHub.

What axe catches automatically ( 30, 40% of WCAG issues):
Missing or empty alt text on images
Form inputs without associated labels
Interactive elements that are not keyboard operable ( instead of )
Insufficient color contrast (4.5:1 for normal text, 3:1 for large)
Missing landmark roles, empty headings, duplicate IDs

What axe cannot catch (requires manual or screen reader testing):
Whether alt text is meaningful (axe can't tell if "photo.jpg" describes what the image shows)
Focus order that is technically valid but logically confusing
Dynamic announcements that arrive at the wrong time
Complex widget patterns where the ARIA is syntactically correct but behaviorally wrong

Automated gates are not a replacement for manual audits, they're a floor that guarantees a minimum standard.

Walkthrough.

The PoC simulates a full CI pipeline run against three Storybook components, two with real violations, one clean.

Running the pipeline: press "Run pipeline" and watch the steps execute in sequence. Each step lights up, runs briefly, then settles to pass or fail. The two failing components block the final gate step, marking the pipeline failed and displaying the block message.

ImageCard has one critical violation: the element is missing an alt attribute entirely. A screen reader will announce the filename or the URL, which is meaningless to a user. WCAG 1.1.1 (Level A) requires all non decorative images to have text alternatives. The fix is one attribute, or if the image is purely decorative.

LoginForm has three violations:
Two elements rely on placeholder as their label. Placeholders disappear on focus and are not consistently announced by screen readers. The fix is a real element associated via for/id or wrapping the input.
The "Sign in" button is a, which is not in the tab order by default and is not announced as a button by screen readers. Replace with, that's it.
The placeholder text has insufficient color contrast at 2.4:1. WCAG 1.4.3 requires 4.5:1 for normal text. Use a real label instead, or darken the placeholder color.

NavMenu passes, it uses a semantic with, a with, and real elements. There is nothing for axe to flag.

Clicking a component card opens the axe report for that component: the raw HTML under test, each violation expandable to show its WCAG criterion, the failing node, and the exact fix. This is what the PR comment would look like.

The legal landscape panel shows the four main regulatory frameworks that make accessibility a legal requirement, not just a best practice. ADA litigation in the US has created case law treating public websites as places of public accommodation. The EU's EAA came into effect in June 2025. Organizations that fail to meet WCAG AA can face litigation, regulatory fines, and reputational damage, which is why the CI gate is not optional at org scale.

Tools.
axe core, the rules engine; runs in browser or in Node, returns structured violation objects with WCAG mappings and suggested fixes. Use it anywhere you can access a DOM: for unit tests, for end to end, for component level gates., wraps axe core as a Storybook addon; runs automatically when you open a story in development and on every story in CI. Best entry point for component libraries., integrates axe into Jest tests via render + toHaveNoViolations; use when you want a11y assertions at the unit test layer alongside behavioral tests.
/, runs axe on full page renders in Playwright E2E tests; catches issues that only appear when multiple components compose together.
Deque axe DevTools (browser extension), the DevTools integrated version of axe core; use it to inspect violations interactively in the browser, highlight failing elements, and see the accessibility tree alongside the DOM.
Chrome DevTools becomes Accessibility panel, shows the computed accessibility tree for any selected element; use it to verify ARIA roles, states, properties, and label associations without leaving DevTools.
Chrome DevTools becomes Lighthouse, built in audit runs a subset of axe rules plus additional heuristics; use it for a quick full page scan with a scored report, especially during manual audits.
NVDA (Windows) / VoiceOver (macOS/iOS), free screen readers for manual testing of the 60, 70% of issues axe cannot catch; use after every significant UI change to verify focus order, live region announcements, and widget keyboard patterns.
axe linter / eslint plugin jsx a11y, static analysis in the editor and as a lint gate; catches simple issues (missing alt, non interactive elements with click handlers) before runtime. Run as a pre commit hook for the fastest feedback loop.
WAVE (browser extension), visual overlay of accessibility issues directly on the page; useful for non engineers in design review and QA because findings are spatially overlaid on the UI.


Part 23. Governed Accessibility System.

L10, Accessibility as a Governed System.
The nine rungs don't scale alone: building a governed system makes accessible the default path, not the heroic act.

Tier: Master Lesson handle: A one page accessibility governance sketch for a real product/team, plus a prioritized remediation list for one audited flow.

Intuition.

Imagine a city that wants every new building to be structurally sound. One approach: distribute the building code to every contractor, trust them to read it, and hope they remember page 47 on seismic anchoring before they pour concrete. That is exactly how most teams handle accessibility, nine rungs of discipline distributed to engineers who each have to remember all of them, under deadline pressure, on every pull request.

The other approach is what actually works: put the seismic anchors in the pre fabricated structural components that every contractor orders from the same supplier. Make the wrong thing hard to build and the right thing the default. Add a municipal inspector who can't be skipped, and a maintenance schedule so the building doesn't drift over the decades.

That is what accessibility governance does. The design system is the component supplier, every, ships with focus management, ARIA, and keyboard support already baked in. The CI gate is the inspector you can't skip. The definition of done, the a11y acceptance criteria, the quarterly audit, those are the maintenance schedule. The VPAT is the building certificate you hand to the buyer.

The goal state this lesson is working toward: at your organization, shipping inaccessible UI is harder than shipping accessible UI. Not because engineers are more careful. Because the system makes the pit deeper on the accessible side.

What's actually happening.

Why individual discipline doesn't scale.

Each rung of this ladder represents real, non trivial expertise. Rung 3 asks an engineer to reason carefully about focus order and tabindex. Rung 5 asks them to apply the five rules of ARIA correctly and know when a native element covers the case. Rung 7 asks them to implement the exact roving tabindex or aria activedescendant pattern that a particular composite widget requires, while also getting the focus trap right on a modal dialog, and the return focus right on close, and the inert attribute right on the content behind it.

That is a lot to hold in working memory. Even engineers who have absorbed this ladder will miss things under deadline pressure, during onboarding, or when working in an unfamiliar corner of the codebase. And when they miss things, there is no catch: a test suite focused on behavior doesn't verify ARIA, a designer focused on the visual mockup doesn't check keyboard flow, and a code reviewer who isn't specifically thinking about a11y will approve the PR.

The result is the pattern every accessibility engineer recognizes: a product that works reasonably well for the first year, then slowly accumulates technical a11y debt, a modal here that doesn't trap focus, a combobox there that forgot aria expanded, a form that silently eats keyboard navigation, until a legal notice, an enterprise procurement block, or a user complaint forces a costly remediation sprint.

Governance closes that loop. It doesn't replace individual competence; it makes competence easier to express and harder to accidentally skip.

The pit of success: an accessible by default design system.

The highest leverage intervention is an accessible component library. When a developer reaches for a tab panel, they should pick up a component that already:
implements the / / structure from the WAI ARIA Authoring Practices (Rung 7)
manages a roving tabindex so arrow keys move between tabs and Tab exits the widget
exposes on the active tab and pointing at the panel
wires so each panel knows which tab labels it
is keyboard operable from the first render without any consumer configuration

This is the pit of success: the easy path (use the component) is also the accessible path. The developer has to go out of their way to produce something inaccessible, they'd have to rebuild the widget from scratch with bare divs.

Building this library requires investment upfront and discipline thereafter. The investment is the initial a11y correct implementation of each pattern, reviewed against real screen readers (Rung 8) and the APG examples. The discipline is governance: a process that ensures the library stays correct as it evolves, new patterns land with accessibility already solved, and the documented usage (the API surface, the examples in Storybook or similar) shows consumers how to supply accessible names and how to handle the pieces the component can't do automatically, like providing a meaningful label.

A design system without governance is a design system that drifts. Governance means: a11y review is a gate on any component PR, not a note in the backlog. The component's accessibility properties, what roles it exposes, what keyboard interactions it supports, what the consumer is responsible for providing, are documented in the same place as its props. Breaking accessibility is treated as a breaking change.

Automation as a gate, honest about its ceiling.

Automated tooling is the inspection step that runs on every commit without human attention. The tools worth wiring into CI fall into three layers:

Lint layer. Tools like eslint plugin jsx a11y run at author time and in CI and catch static structural errors: an with no alt attribute, a form control with no associated label, a click handler on a div with no keyboard equivalent, interactive content inside a. These run fastest and catch the most obviously broken markup before it leaves the editor.

Component test layer. Pairing axe core with your component testing framework (Jest/RTL, Vitest, etc.) lets you run a programmatic accessibility check against the rendered DOM of each component or page. This catches issues that need a DOM to evaluate, contrast problems that depend on computed styles, aria relationships that reference IDs that don't exist, landmark structure.

End to end layer. Running axe via a Playwright or Cypress integration checks the fully integrated page, all CSS loaded, all JavaScript run, the real DOM after interactions. This is where you catch issues that only appear in context: a live region that never receives content, a modal that opens but doesn't trap focus according to the static attributes that axe can see.

All three layers belong in CI as blocking checks. A PR that introduces a new axe violation should not merge. This is the regression prevention function: it doesn't move the bar up, but it stops the bar from moving down.

Three layers, each catching what the one before it can't see, but any single violation blocks the same merge.

Now the honest part, reiterated from Rung 8: automated tools catch somewhere in the range of a third to half of WCAG failures, and the estimate varies depending on how you count issues and what tool suite you run. The failures they catch are genuine and worth catching. But the failures they miss include most of the ones that matter most to screen reader users: the order in which content is read aloud, the degree to which a page makes cognitive sense when navigated non visually, whether focus movement during an interaction is intuitive, whether dynamic content is announced at the right moment in the right way, whether a keyboard only user can accomplish a task without getting trapped or lost. Axe can confirm that a live region exists; it cannot tell you whether it fires at the right moment. Axe can verify that a button has an accessible name; it cannot tell you whether that name is meaningful in context.

Automation is the floor. Human testing is the ceiling.

Human practices that catch the rest.

The gap between "passes axe" and "actually works by ear" (the framing from Rung 8) requires human attention embedded in the regular delivery process, not a bolt on audit.

Manual AT testing in the definition of done. Every feature that involves interactive UI should include a manual screen reader test before the story closes. What that looks like in practice: an engineer or QA practitioner drives the flow with VoiceOver on macOS, NVDA on Windows, and ideally TalkBack on Android, following the keyboard paths, listening to what is announced, confirming that the task can be completed from start to finish using only the keyboard and screen reader. This doesn't require a dedicated accessibility specialist for every story, but it does require that someone on the team has the skills, and that the skill is treated as table stakes for shipping interactive UI.

Accessibility acceptance criteria. Stories that touch UI should include explicit a11y criteria alongside functional ones. Not a vague "it should be accessible" note, specific, testable statements: "The modal traps focus when open and returns focus to the trigger when closed." "The error message is associated with the field via aria describedby and is announced when the field loses focus with an invalid value." "All form fields have visible labels and the labels are programmatically associated." These criteria make the a11y requirements legible to the engineer building the feature and to the reviewer checking it.

Design review that includes a11y. Accessibility issues that are caught in code review cost more to fix than issues caught in the design phase, because the wrong pattern may already be baked into the component structure. Design reviews should explicitly cover: contrast of every color pairing (not just body text, also placeholder text, disabled state text, icon only controls), keyboard and focus flow (what does a keyboard user do when they reach this component?), focus indicator visibility in the design, the path for error states (is the error text near the field? is it visually associated?), and whether the interaction design has a keyboard equivalent for every gesture or click. Catching "this combobox design doesn't accommodate the keyboard pattern" at the Figma stage is far cheaper than after implementation.

A11y champions. A11y knowledge shouldn't live entirely in one specialist who is a bottleneck. Embedding champions, engineers or designers on each team who own accessibility competence for that team, take the audit findings, run the AT tests, catch issues in review, distributes the knowledge and creates accountability that doesn't depend on a single person. Champions don't need to be experts at Rung 10; Rung 6 or 7 competence with a willingness to go deeper is enough.

Periodic audits. Even with all the above, issues accumulate. A formal accessibility audit on a cadence, annually, or ahead of major releases, or when entering new markets with legal requirements, provides a systematic view of conformance that the day to day practices can miss. An audit also produces documentation that matters for sales and legal (discussed below).

An escalation path for user reported barriers.

The practices above catch the issues you discover internally. But disabled users will encounter barriers you missed, and the response to those reports says as much about your a11y maturity as your CI configuration.

A governed escalation path means: there is a known channel for submitting an a11y barrier (a dedicated feedback form, an accessibility statement with a contact email or phone number). Reports enter a triage queue with assigned ownership, not an inbox that nobody checks. Severity is assessed, a barrier that prevents task completion is different from a rough edge in the experience, and that severity drives timelines. The reporter receives a response acknowledging the issue and communicating a timeline. The fix is tracked to closure.

Severity sets the timeline, but every report gets a known channel, an owner, and an acknowledgment.

Without this path, user reported barriers fall into a void. That void is legally and reputationally costly: a user who cannot complete a task and receives no response has limited recourse except escalation. Organizations that handle a11y feedback responsibly and demonstrate ongoing improvement are in a materially different legal posture than those that receive complaints and ignore them.

Auditing an existing product.

Most teams reading this lesson are not starting from a blank canvas; they have an existing product with a11y debt they need to understand before they can fix it. A structured audit answers the question: what is the actual state of conformance, and what do we fix first?

Scope the audit. You cannot audit everything in one pass. Start by identifying the key user flows: the paths a user must be able to complete to derive value from the product. For a SaaS application, this is typically: sign up / log in, the primary creation or search flow, the critical settings paths, and the support or help pathway. These flows represent the minimum viable accessible experience, if a screen reader user can't complete them, the product isn't usable regardless of how accessible the marketing page is.

Combine methods. The audit uses three methods in combination: automated scan (axe on each page in the flow, capturing all violations with their WCAG criterion), keyboard only navigation (tab through every interaction without a mouse, looking for dead ends, missing focus indicators, logical order failures, and anything that requires a mouse), and screen reader walkthrough (drive the flow with VoiceOver and NVDA, listening for missing names, incorrect announcements, confusing reading order, and dynamic content that is not surfaced). Each method catches failures the others miss.

Map to WCAG. Every finding gets a WCAG criterion. This is not pedantry, it is how you communicate severity to stakeholders who care about conformance, how you triage against what is actually required at AA, and how you populate the eventual conformance report. "Button has no accessible name" maps to 4.1.2 Name, Role, Value (Level A). "Error not programmatically associated with field" maps to 3.3.1 Error Identification (Level A) and 1.3.1 Info and Relationships (Level A).

Rate severity by user impact. WCAG criterion alone doesn't tell you priority. Severity should reflect: can the user complete the task at all (blocker), can they complete it with significant difficulty (major), or is the experience degraded but completable (minor)? A missing label on a field in a checkout flow is a blocker for a screen reader user; a suboptimal announcement order on a marketing carousel is minor. Multiplying severity by frequency (how often users hit this flow) gives you a rough priority ranking.

Remediation planning and prioritization.

The audit produces a list of findings. The remediation plan converts that list into a sequenced workload.

The first cut is severity: blockers, issues where a user cannot complete a task, before major before minor. Within severity, sequence by effort to impact ratio: quick wins (a missing alt attribute, an unlabeled button, a skipped heading level) land fast and improve real user experience immediately. Structural fixes (a data table rebuilt as semantic, a custom dropdown rebuilt on the Combobox APG pattern, a focus trap added to a modal) take longer and may require design coordination.

The second cut is coverage: fixing all instances of the same pattern at once (by fixing the component in the design system) is almost always better than fixing individual instances page by page. If seventeen pages share the same broken component and you fix the component, you fix all seventeen. This is the design system leverage again, and it argues for investing in the component library fix before the individual instance fixes.

Severity decides the order; the coverage question decides whether one fix closes many findings.

Assign ownership per finding: an engineer, a designer (for contrast or layout issues), or a content author (for alt text or link text issues). Set realistic timelines that acknowledge blockers can't wait for the next major release. Track against closure and verify the fix, a finding marked closed that wasn't actually verified against a screen reader is worse than useless because it creates false confidence.

Documenting conformance: the VPAT and ACR.

The Voluntary Product Accessibility Template (VPAT) is a structured document, published by the Information Technology Industry Council (ITI), that organizations use to disclose how their product conforms to accessibility standards. A completed VPAT becomes an Accessibility Conformance Report (ACR).

The ACR is a sales and procurement document. Enterprise buyers, particularly government agencies, large healthcare organizations, financial institutions, and education institutions, typically require an ACR as part of the procurement process. The buyer has their own accessibility policy or legal obligation; the ACR tells them whether your product meets it. Without an ACR, or with one that shows poor conformance, you may be disqualified from consideration before a conversation begins.

A credible ACR reflects an actual audit: the conformance levels (Supports, Partially Supports, Does Not Support, Not Applicable) for each success criterion come from real testing, not aspirational claims. An ACR that claims "Supports" across the board for a product that hasn't been tested is conformance theater, it doesn't survive due diligence, and if it is used as the basis for a sale and the product is later found non conformant, there are legal exposure implications.

The ACR also serves an internal function: it is the most complete single document view of your conformance posture. Maintaining a current ACR requires staying on top of the audit cycle, which is itself a governance mechanism.

The business and legal case.

Accessibility is a legal requirement in many jurisdictions for many categories of organization. Legislation in the United States, the European Union, Canada, the United Kingdom, Australia, and elsewhere imposes obligations on websites and applications to meet accessibility standards, with requirements that vary by sector, public sector organizations and federally funded programs typically face the most stringent obligations, followed by large consumer facing companies, with smaller organizations facing less immediate exposure. Enforcement is real: legal actions, demand letters, and regulatory enforcement actions against organizations with inaccessible digital properties have increased substantially across multiple jurisdictions over the past decade and that trend is not reversing.

The legal case alone is usually enough to get budget, but it is brittle, someone will always say "we haven't been sued yet." The business case is more durable because it connects to things the business already tracks:

Procurement gates are immediate and visible. An enterprise or government buyer who requires an ACR and your product doesn't have one, or has a poor one, is a deal you lose. The lost revenue is often calculable.

Market size is real. Disability, including permanent, temporary, and situational disability, affects a substantial portion of the population in every market. Situational disability (a broken arm, bright sunlight, a noisy environment that requires muted video) affects nearly everyone at some point. An interface that requires fine motor precision, flawless vision, and audio is excluding users who would otherwise buy. The accessible product reaches them.

Quality signal. Accessible products are almost always better products: cleaner DOM structure, consistent keyboard navigation, meaningful text labels, logical reading order. These properties correlate with SEO (search engines traverse the accessibility tree too, for all practical purposes), with robustness across devices, and with localization quality. Accessibility debt and general frontend debt co occur because both stem from the same root cause: cutting corners on semantics and structure.

Reduced legal risk is not zero cost insurance, it is a hard dollar avoided expense. Legal fees, remediation under court order, reputational cost, and the engineering cost of emergency remediation after a demand letter are all materially higher than the cost of building correctly from the start.

When arguing for investment in accessibility governance, lead with the procurement gate and the legal risk because those have dollar figures your stakeholders can relate to. Follow with quality and market size. "It's the right thing to do" is true and worth saying, but do not let it be the only argument you have, because a cost focused stakeholder will file it as optional.

The workflow (copy this).

This is the sequence for standing up accessibility governance on an existing team. Run it once to establish the system; maintain it as standing practice thereafter.

Step 1, Audit the current design system.
For each interactive component in your library, assess: does it implement the correct APG pattern? Is it keyboard operable? Does it expose the correct roles, states, and properties? Is it tested against at least one real screen reader? Document findings per component with severity. This is your design system remediation backlog.

Step 2, Fix and harden the design system.
Starting with the highest severity, highest usage components, implement correct accessible patterns. Add axe core assertions to every component test. Document the component's accessibility contract: what roles and keyboard interactions it provides, what the consumer must supply (typically: a meaningful accessible name). Establish the governance rule: a11y review is a gate on component PRs.

Step 3, Wire the CI gate.
Add eslint plugin jsx a11y to your lint configuration and surface violations as CI failures. Add axe core to your component test suite and to your e2e suite (Playwright or Cypress). Make these checks blocking. Define a baseline, if you have pre existing violations you can't fix immediately, suppress them with documented justification and a remediation ticket, so that new violations are still caught.

Step 4, Embed human practices in the delivery process.
Update your definition of done to include: manual keyboard navigation verified, screen reader test on the primary path, a11y acceptance criteria written and confirmed. Add an a11y section to your PR template. Schedule design reviews to include a11y review. Identify or develop a11y champions per team.

Step 5, Audit one key user flow end to end.
Using the method from the auditing section: automated scan, keyboard only drive, screen reader walkthrough. Map every finding to a WCAG criterion. Rate severity. Produce a prioritized remediation list. This becomes both your backlog and your conformance reference point.

Step 6, Prioritize and sequence remediation.
Blockers first. Quick wins early. Component fixes over instance fixes. Assign ownership and timelines. Track to closure, verifying each fix against AT.

Step 7, Open the user reported barrier channel.
Publish an accessibility statement on your product (this is a legal requirement in some jurisdictions and is simply good practice everywhere). Include a contact method. Stand up triage ownership. Define SLAs by severity.

Step 8, Produce or update the ACR.
If you have enterprise buyers, prepare or update a VPAT. Base it on your audit findings. Be honest about partial support and non support, an accurate ACR that shows areas of non conformance with a remediation timeline is more credible than a fraudulent "Supports" across the board.

Step 9, Set the audit cadence.
Schedule the next audit before this one is fully resolved. Quarterly pulse checks on key flows; full audit annually or ahead of major releases.

Produce the artifact.

The deliverable for this lesson has two parts. Adapt the templates below to your actual product and team.

Pitfalls.

Pitfall 1: Relying on automation alone
The tell: the team points to a green axe run as evidence that the product is accessible. Nobody has used a screen reader on the product in months.
Fix: Make it explicit in writing, in the DoD, in the team handbook, in the sprint review, that automation is the floor, not the ceiling, and name what it cannot catch. Run a screen reader test in front of the team once so the gap becomes visceral.

Pitfall 2: A design system documented but not enforced
The tell: the component library has beautiful Storybook docs with accessibility notes, but teams routinely build custom components that duplicate (incorrectly) the patterns from the library, because nobody blocked them.
Fix: Governance is not documentation; it is process. Component PRs need a required a11y review. Lint rules should flag reimplementation of native or design system patterns. "Use the library" needs to be a path of least resistance, not a polite suggestion.

Pitfall 3: Accessibility as a one time sprint, not a standing practice
The tell: the team had an "a11y sprint" eighteen months ago, closed the critical issues, checked a box, and has not revisited since. The product has shipped dozens of features since then, none with AT testing.
Fix: The audit cadence exists precisely for this. A11y debt accumulates silently, no visual regression, no broken test, no user complaint (because the user already gave up). Without a standing practice, the sprint is followed by regression, followed by another sprint, at compounding cost. Make the cadence non optional; put it on the release calendar.

Pitfall 4: No clear owner
The tell: accessibility is "everyone's responsibility," which in practice means nobody's. A11y findings sit in a backlog column nobody looks at. Champions were nominated but never given time or authority.
Fix: Name a primary owner, a person, not a team, who is accountable for the governance system. Champions need real time carved out, not aspirational 10% allocations that evaporate under sprint pressure. The owner also needs the authority to block releases for blocker severity issues.

Pitfall 5: An audit with no prioritization
The tell: the audit produced a spreadsheet of 140 issues in alphabetical order by WCAG criterion. The backlog was imported as 140 tickets of equal priority. No work started because nobody knew where to begin.
Fix: Before the audit leaves the auditor's hands, apply severity and sequence. The output should be a short, prioritized list, the five to ten issues that block task completion, with a clear first sprint defined. The 140 issue list is archival; the first sprint is the action.

Pitfall 6: Conformance theater
The tell: the VPAT says "Supports" for every criterion. The product has never had a professional audit or a manual screen reader test. The ACR was produced by running Lighthouse and marking everything green.
Fix: An ACR that doesn't reflect reality is worse than no ACR. Sophisticated enterprise buyers have procurement officers who will ask follow up questions or conduct their own testing. When the ACR doesn't match the product, trust collapses and deals die late, the most expensive possible time. Accurate partial support disclosures with remediation timelines are more credible and more defensible than fraudulent full support claims.

Terms used.
Accessibility audit, A structured evaluation of a product's conformance with accessibility standards, combining automated scanning, keyboard testing, and screen reader walkthroughs, producing findings mapped to WCAG criteria.
Accessibility acceptance criteria, Specific, testable statements on a user story defining the accessible behaviors required before the story is considered done.
axe core, An open source accessibility testing engine that programmatically checks a rendered DOM against a rule set derived from WCAG. Used in unit tests, component tests, and e2e test suites.
CI accessibility gate, A configuration that runs automated accessibility checks (lint, axe, etc.) on every pull request and blocks merge when violations are introduced.
Definition of done, The shared team agreement specifying what conditions must be met before a piece of work is considered shippable. Embedding a11y criteria here makes accessibility non optional.
Design system / component library, A collection of reusable UI components with documented behaviors, props, and usage guidelines, shared across a product or organization. An accessible design system encodes correct a11y patterns into the components themselves.
eslint plugin jsx a11y, A static analysis plugin for ESLint that catches common accessibility violations in JSX at author time and in CI, such as missing alt attributes and unlabeled interactive elements.
Pit of success, A design principle (originating in API design) where the most natural, easy path leads to the correct outcome. In a11y governance, the pit is the design system: using the provided components is the path of least resistance, and those components are already accessible.
Remediation plan, A prioritized workload of accessibility fixes, sequenced by severity and effort, with assigned owners and target timelines, produced following an audit.
Severity / prioritization, In accessibility remediation, the classification of a finding by user impact: blocker (task completion impossible), major (task completable with significant difficulty), or minor (experience degraded but task completable). Severity drives sequencing.
VPAT / Accessibility Conformance Report (ACR), The Voluntary Product Accessibility Template is a standardized document structure used to disclose how a product conforms to accessibility standards (typically WCAG 2.x AA). A completed VPAT becomes an Accessibility Conformance Report, used in enterprise and government procurement.
WAI ARIA Authoring Practices (APG), The W3C's reference guide for implementing accessible keyboard interaction patterns and ARIA usage for common widget types: dialogs, tabs, menus, comboboxes, and others.
Composite widget, A UI component composed of multiple interactive elements managed as a single navigation unit, such as a tablist, menu, or combobox. Composite widgets require custom keyboard interaction patterns managed via roving tabindex or aria activedescendant.
Focus trap, The behavior of a modal dialog that constrains keyboard focus to the dialog content while it is open, preventing users from inadvertently interacting with obscured background content.
inert, An HTML attribute that makes an element and all its descendants non interactive and hidden from assistive technology, used to suppress background content when a modal dialog is open.
aria activedescendant, An ARIA property used on a container element to indicate which of its owned descendants is currently "active" (e.g., the focused item in a listbox), allowing focus to stay on the container while the active item is communicated to assistive technology.
Live region, A region of the page marked with aria live (polite or assertive) that causes screen readers to announce changes to its content without requiring the user to navigate to it, used for status messages, errors, and dynamic updates.
prefers reduced motion, A CSS media query and browser API reflecting the user's operating system preference to minimize non essential animation, used to disable or reduce motion heavy UI effects.
Interoperability matrix, The space of screen reader + browser + OS combinations that produce different behavior for the same ARIA markup, requiring multi AT testing rather than single AT assumptions.
Landmark, An ARIA role or HTML5 sectioning element (such as, ) that marks a named region of the page, allowing screen reader users to navigate directly to regions via the rotor or elements list.
aria describedby, An ARIA attribute that associates an element with one or more other elements that provide additional descriptive text, commonly used to associate error messages or hint text with form fields.
Role, The ARIA or implicit HTML semantic that communicates what kind of element an object is (button, checkbox, dialog, listbox) to assistive technology.
State / value, In ARIA, a property that communicates the current condition of a widget, whether a button is pressed, a checkbox is checked, a combobox is expanded, an item is selected, so that assistive technology can announce and track it.
Roving tabindex, A pattern for managing keyboard navigation within a composite widget, where only the currently active item has and all others have, so Tab exits the widget and arrow keys move focus within it.

Going deeper.

You have now traversed the full ladder. Rung 10 is less a destination than a posture, you are building and maintaining a system rather than solving discrete problems. A few directions for continuing practice:

Read: The W3C's WCAG 2.2 and the emerging WCAG 3.0 working draft, understanding the direction the standard is moving helps you make governance decisions that age well. The APCA contrast algorithm (proposed for WCAG 3.0) is worth understanding now even before it becomes normative.

Practice: Run the full audit workflow described in this lesson against a real product, not a demo, not a training exercise. The gap between understanding the workflow intellectually and running it against real production code, with real findings and real stakeholders, is where the mastery is built.

Practice: Stand up the CI gate on a project from scratch. Make a mistake, suppress a violation incorrectly, misconfigure the axe integration, and debug it. The operational knowledge of keeping automated checks healthy is distinct from knowing they should exist.

Bridge: At this rung, the next growth edge is organizational and strategic rather than technical. Read about disability justice beyond technical compliance, understanding the lived experience of disabled users of technology deepens your judgment about what "accessible" actually means in practice, beyond what WCAG measures. The advocacy organizations, user research communities, and disabled technologists who write publicly about their experiences with assistive technology are an irreplaceable primary source.

Bridge: Study accessibility program management in larger organizations, how accessibility teams are structured, how they interface with legal, procurement, engineering, and design, and how conformance is tracked at portfolio scale. The governance sketch in this lesson is a starting point; enterprise accessibility programs go considerably deeper.

The goal state is within reach: a system where the pit is on the right side, where inaccessible UI is harder to ship than accessible UI, where the team's default behaviors produce conformant products without heroic individual effort. That system is built and maintained by people who understand all ten rungs, and who have the organizational standing to hold the system together over time.


Part 24. Governed Design System.

Governed a11y design system.
A design system becomes an accessibility lever only when every primitive ships with a conformance contract, a CI gate blocks regressions, and AT test results are tracked per component, so "accessible" is a measurable property, not a goal.

Intuition.

Think of a design system as a foundry. Instead of each product team casting their own buttons and dialogs by hand, the foundry produces certified parts. Certification means: color contrast checked, keyboard patterns verified against the WAI ARIA Authoring Practices Guide, screen reader behavior tested on VoiceOver and NVDA, and the results stamped on the part.

A product team that reaches into the foundry's catalog gets accessibility for free, not because they did the work, but because the foundry did it once, correctly, and the CI gate prevents anyone shipping a part that lost its certification. That's governed accessibility at scale: the burden shifts from every product team doing a11y audits to one platform team maintaining a conformance pipeline.

What's actually happening.

Governed primitives are UI components built with a11y as a hard constraint, not an afterthought. Each one encodes:
ARIA semantics, role, so assistive technology understands what the widget is and what state it is in.
Keyboard contract, which keys work, in what order, following the APG patterns (e.g., a dialog traps focus and closes on Escape; a tab list uses arrow keys).
Focus management, focus moves to the right place when UI state changes (dialog open becomes first focusable element; dialog close becomes trigger that opened it).
Token driven contrast, color choices come from design tokens that are tested to meet WCAG 1.4.3 (4.5:1 for normal text, 3:1 for large text and UI components).

Conformance reporting means every primitive has a machine readable record of which WCAG success criteria it satisfies, at what severity if it fails, and whether it has been manually verified under AT (VoiceOver, NVDA, iOS VoiceOver, TalkBack, Dragon, Switch Control). This record travels with the component through every release.

The CI gate runs axe core (or a similar engine) against a component fixture, checks the report for critical/serious violations, and fails the build if any are found. This makes regressions visible immediately, a developer refactoring a button's markup cannot accidentally break contrast or remove a role and land the change without notice.

WCAG 2.1 AA is the baseline. It is also the legal floor in most jurisdictions (ADA in the US, EAA in the EU, AODA in Ontario). Conformance reporting gives legal/compliance teams a paper trail.

Walkthrough.

The PoC shows two halves side by side.

Left, component playground. Three primitives render live: a primary Button, a ghost Button, and a Dialog. Below them, two "inject violation" checkboxes let you deliberately break the governed contracts:
"Button: low contrast text" swaps the button's colors to a foreground/background pair with a 1.97:1 contrast ratio, well below the 4.5:1 WCAG 1.4.3 threshold. The button looks similar but fails the criterion.
"Dialog: missing role + aria labelledby" strips and from the dialog container. A screen reader no longer knows it entered a dialog, cannot find the dialog's name, and does not constrain virtual cursor navigation.

Toggle either checkbox and the report on the right updates instantly, no page reload, no separate tool run.

Right, conformance report. Four components (Button, Dialog, TextInput, Tabs) each have an expandable row:
A status icon (pass / fail / warn) summarizes the component.
An AT unverified badge flags Tabs, which passes automated checks but has not been manually verified against NVDA, a real distinction that governs which components are safe for product use today vs "use with care."
Expanding a row shows each violation: WCAG criterion, severity label, and a description precise enough to file a ticket or fix the code. The Dialog with injected faults shows two critical/serious violations; fixing the toggle removes them both.

The conformance summary bar at the top aggregates pass/fail/warn counts into a percentage score and an AT tested ratio. This is the dashboard a platform team watches across all components at every release.

Key interactions to explore:
Open the dialog (clean state), notice it receives focus, announces the title in a screen reader, and pressing Escape closes it and returns focus to the trigger button.
Enable "Dialog: missing role," reopen, the same dialog now has zero ARIA semantics. Screen readers read it as a generic container.
Enable "Button: low contrast text", the button appearance barely changes visually, but the report immediately shows a "Serious" violation.
Expand any failing component row to see exactly what a governed audit surfaces to the team that must fix it.

Tools.
React (useState, useId, useRef), state drives which violation flags are active; useId generates stable IDs for / without collision; useRef targets the close button for programmatic focus.
/ /, the ARIA attributes that make a modal dialog understandable to screen readers; use them on every modal like surface.
(CSS), scopes focus rings to keyboard navigation only; use it via Tailwind's prefix so mouse users don't see rings while keyboard/AT users get prominent ones.
axe core, the open source accessibility rules engine behind the Deque axe browser extension and most CI a11y tools; run it programmatically in Jest/Playwright tests to catch WCAG violations as part of your build.
Deque axe DevTools (browser extension), run a full axe scan on any page and see violations annotated directly in the DOM; use it when triaging a new component or auditing an existing one.
NVDA + Firefox / VoiceOver + Safari, the AT combinations most widely used by screen reader users; test modals, menus, and form fields manually because automated tools miss interaction state bugs (e.g., focus not being restored on dialog close).
Chrome DevTools becomes Accessibility panel, shows the computed accessibility tree for any element; use it to verify that role, name, and state are what AT will actually read.
Chrome DevTools becomes Rendering becomes "Emulate vision deficiencies", simulate color blindness and low vision; use it during design review to catch contrast failures before code is written.
media query, gates animations for users who have vestibular disorders; the Dialog's scale animation should check this and skip or reduce motion.
WCAG 2.1 AA (W3C), the normative reference; criterion numbers (1.4.3, 4.1.2, 2.1.1, etc.) map directly to what axe reports, so reading the spec once makes every violation self explanatory.


Part 25. Debug.

Accessibility: Debugging at Staff Level, The Playbook.
Accessibility bugs are bugs in an interface you cannot see, they live in the accessibility tree, the focus graph, and the audio stream, so the entire skill is making the invisible failure visible fast, then cornering it in the layer where it actually lives.

Debugging accessibility is unusual because the "output" you're debugging is not on your screen. A normal frontend bug shows itself in the pixels; an accessibility bug shows itself only when you render the alternate reality, the linearized announcement, the tab stop graph, the reflowed zoom. So the meta skill is discipline about which reality a symptom lives in, because chasing an audio symptom (wrong announcement) through the pixels (CSS, layout) is how hours evaporate. This playbook assumes you've internalized the concepts ladder and can drive the instruments; it's about the judgment, where these systems characteristically break, what order to look, and when to stop root causing and stabilize.

How this layer fails, a taxonomy.

Accessibility failures cluster into a handful of characteristic shapes. Naming them is half the debugging, because the shape tells you which instrument and which layer to go to.
The empty floor plan. A control built from instead of a native element: no role, no name, not focusable, no keyboard activation. It looks and clicks fine; to AT it's invisible or inert. The most common failure in the whole discipline, and the root cause hiding under a dozen downstream symptoms.
The broken promise. ARIA that announces a capability the code never delivers. on something with no keyboard handler and no tabindex; that never updates; with no arrow key navigation. ARIA changes only what's said, never what happens, so every role is a promise of behavior, and a broken promise is worse than plain markup because the user is now told a lie.
The desynced state. on a menu that's visibly open; stuck on the wrong tab; that lingers after the field was fixed. The visual state and the exposed state drift apart, so the screen reader user's model of the page is silently wrong.
The lost focus. Focus vanishes (an element was removed while focused, dumping the user to the top of the document), gets trapped with no escape, leaps somewhere invisible, or, the classic, has no visible ring at all ( with nothing restored). Any action that mutates the DOM is a suspect: dialog open/close, row deletion, route change, async content swap.
The silent change. Something happened, an async error, a search result count, a success toast, a validation failure, and nothing was announced because there was no live region, or the live region was populated before AT was listening, or its politeness was wrong. The interface changed and the by ear user never learned.
The correct but useless name. Every automated tool passes: the name is computed, non empty, spec valid. It's just meaningless, "button," "link," "image," "$icon name", so the user hears words that don't tell them what the control does. Passes ≠ works.
The scrambled order. Reading order or tab order that doesn't match the visual/logical flow, usually because CSS (flex/grid order, absolute positioning) rearranged the visual layer while the DOM order, which AT and Tab follow, stayed put.
The matrix specific ghost. Works perfectly in your screen reader, broken in another. An ARIA pattern the spec blesses that one AT/browser pairing implements differently. Real, maddening, and the reason native semantics are the safe default.

The triage sequence, the first fifteen minutes.

Order matters here more than in most debugging, because these failure layers stack: a keyboard failure makes a screen reader test meaningless, and a wrong computed name makes an "unhelpful announcement" report a red herring. Work bottom up through the stack the user actually experiences.
Reproduce in the right reality first. Before touching code, reproduce the bug in the medium it lives in. Announcement bug becomes put on the screen reader and hear it. Operation bug becomes unplug the mouse and feel it. Visual/contrast/zoom bug becomes set the emulation. This sounds obvious and is the most skipped step: people debug audio bugs by staring at markup. Reproduce it the way the user hit it, or you're guessing.
Read the accessibility tree. Select the offending element in the DevTools Accessibility pane and read its actual computed role, name, and states. This one look collapses the huge ambiguity between "the markup is wrong," "the name computed from an unexpected source," and "the state is desynced." You stop theorizing about what should be produced and read what was. This is your first, cheapest, highest information move.
Confirm keyboard operability. Tab to the thing. Can you reach it? Activate it? Is the focus ring visible? Is focus trapped or lost? Because keyboard is the substrate screen readers ride, a keyboard failure is almost always the real bug under a reported "screen reader can't use it", fix the substrate before you chase the audio.
Only now, judge the announcement. With role/name/state confirmed correct and keyboard confirmed working, listen critically: is the name meaningful, did the change announce, is the order sane? By reaching this step last, you've eliminated the layers underneath, so an announcement complaint that survives to here is a genuine announcement bug, not a shadow of a broken name or a dead control.

The why of the order: each step removes a whole class of false explanation for the next. Skipping to step 4 is how you "fix" an announcement five times and never touch the empty floor plan underneath.

Localizing the fault, cutting the search space.
Bisect the tree, not the file. The accessibility tree is a tree; binary search it. Is the whole region wrong or one node? Select the container, then a child, then a grandchild in the Accessibility pane until the role/name/state goes from right to wrong. The node where it flips is your fault site, far faster than reading source top to bottom.
Native swap bisection. Suspect a custom control? Temporarily replace it with the native element it's imitating ( becomes real ) and see if the symptom vanishes. If it does, the bug is in everything you rebuilt by hand to replace native semantics, and you've just proven the empty floor plan diagnosis instead of suspecting it.
Strip the ARIA. For a mis announcing element, remove all ARIA and read the tree again. If the native baseline is correct, your ARIA is the culprit and you re add it one attribute at a time, checking the announcement after each, isolating exactly which attribute broke the promise. "No ARIA is better than bad ARIA" is also a debugging tactic, not just a design rule.
Automated vs manual delta. Run axe, then test manually, and diff the two. Anything axe reports is machine findable and usually mechanical to fix. Anything you found by ear that axe didn't, the useless name, the scrambled order, the un announced change, is in the two thirds automation is blind to, and tells you where the real review effort belongs. The gap itself is a localization signal.
DOM order vs visual order split. For scrambled reading/tab order, view the page with CSS layout in mind and ask "does DOM order match visual order?" When they disagree, a CSS reordering (flex/grid order, absolute positioning) is rearranging pixels while AT and Tab follow the source, so the fix is in the DOM structure, not more tabindex band aids.
Halve the matrix. For a bug that appears in one AT/browser pairing, hold one variable and swap the other: same browser, different screen reader, then same screen reader, different browser. Which swap makes it disappear tells you whether you're looking at a browser bug, an AT bug, or a genuine ARIA support gap, and therefore whether to work around it or report it upstream.

The hard bugs.

The nightmares of this domain, the ones that eat days, are almost all about timing, state synchronization, or the matrix. Here's how a staff engineer corners each.
The live region that never speaks. You added, the change happens, silence. The corner: live regions announce changes to content inside a region that already existed when AT started watching. If you create the region and populate it in the same tick, there was nothing to observe changing. The fix pattern is a stable, empty live region present in the DOM up front, into which you later write the message, and you debug it by confirming the region existed before the update, not by fiddling with politeness. (See screen reader testing.)
The focus that lands in the void. A dialog closes, or a row is deleted, and focus silently returns to, the user is teleported to the top of the page with no idea where they are. This is a heisenbug to the sighted developer because the pixels look fine; you only feel it by Tabbing after the action. The corner: treat every DOM mutation as owning a focus decision, and after any close/delete/swap, deliberately ask "where is focus now?" and move it somewhere sane (the trigger, the next row, a heading). (See focus management.)
The desync race. State and drift because they're updated by different code paths or the ARIA update lost a race with a re render. Symptom: intermittent, "sometimes announces expanded when collapsed." The corner: make the ARIA state a derived function of the single source of truth, not a second variable you hand maintain, so it cannot drift by construction. Chasing the specific race is whack a mole; removing the second source of truth kills the whole class.
The mode switch ambush. Your custom widget works until the screen reader silently flips between browse/virtual and focus/forms mode, and suddenly keystrokes you expected are swallowed (or ones you didn't are passed through). Prod only feeling because it depends on AT internals invisible in DevTools. The corner: understand that certain roles pull AT into forms mode expecting you to supply that mode's keyboard model, so either honor the ARIA Authoring Practices pattern for that role completely, or don't claim the role. The mode flip is a consequence of a role you set; find the role, honor its full contract.
The matrix only ghost. Green everywhere you test, a bug report from a pairing you don't run. The corner: reproduce on the actual pairing (or the closest you can stand up), then apply matrix halving to classify it. Resist "fixing" it by piling on more ARIA, that usually breaks the pairings that were working. The durable fix is retreating toward native semantics, the most reliably supported layer across the whole interoperability matrix.

False trails, symptoms that point at the wrong cause.
"axe is green, so it's accessible." The single most expensive false trail. Green means no machine provable violations; it is silent on meaning, order, announcement timing, and keyboard quality. A page can score a perfect Lighthouse 100 and be unusable by ear. Green axe is a floor you cleared, not a finish line, never let it end the investigation.
"The screen reader says the wrong name, must be the ARIA." Often the name computed from a source you forgot: visible text won over your, or an pointed at a stale/duplicate id and fell through to empty. Read the name source in the accessibility tree before you touch ARIA; the fix is frequently in a completely different attribute than the one you're staring at.
"Tab order is wrong, I'll add tabindex to fix it." Positive tabindex almost always makes it worse, creating a parallel order that fights the DOM and rots on the next change. The real cause is nearly always a DOM order that doesn't match visual order (CSS reordering), fix the source order, don't paper over it with tabindex.
"It's broken in one screen reader, so my code is broken." Maybe, but it might be that AT/browser pairing's own ARIA support gap. Halve the matrix before you "fix" code that's actually correct; a spec valid pattern with a known support hole in one engine is a robustness decision, not necessarily a code bug.
"The animation is the accessibility problem, so I'll delete it." Deleting motion under but leaving a dead gap can remove information the motion carried (that something loaded, moved, succeeded). The real requirement is to convey the same information without the motion, not to strip it and leave nothing.
"No error announced, so the live region is broken." Frequently the live region is fine and the real problem is timing, you populated it before it existed in the DOM, or in the same tick, so there was no observed change. Check region lifecycle before you rewrite the region.

When to stop debugging, mitigate first, preserve evidence.

Accessibility bugs sit on a spectrum, and a staff engineer reads which end they're on before deciding whether to keep root causing. Most accessibility defects are not live outages, they're barriers that have, unfortunately, often been present for a while, so the usual urgency calculus differs from a downed service. But two situations flip you into stabilize first mode:
When you're actively shipping the regression. If a deploy just made a critical flow (sign up, checkout, the thing that pays rent) unusable by keyboard or AT, you are now introducing a barrier under a legal and procurement obligation. Roll back or feature flag off the change first, restore the previously working experience, and root cause on your own time. Don't hold a barrier live for users to "understand it fully", the accessible yesterday state is the safe harbor.
When the barrier is total and a partial mitigation exists. If a widget is completely inoperable by keyboard, a degraded but operable fallback (revealing a plain native control, a "switch to accessible view," even temporarily swapping the custom widget for its native equivalent) beats a perfect fix that ships next sprint, because a user blocked today cannot wait for your elegant solution. Mitigate the total block, then engineer the real fix.

Preserving evidence while you stabilize. The rollback erases the broken state from prod, so capture it before you revert: record what the accessibility tree showed (role/name/state of the failing node), capture the screen reader speech output or a narrated recording of the failing flow, save the exact AT+browser+OS pairing it reproduced on, and note the keyboard steps to trigger it. Accessibility repros are pairing dependent and easy to lose, "it was broken in NVDA+Firefox on this build" is the difference between reproducing it in a test harness later and never seeing it again. File it against the specific WCAG success criterion and the affected user group (see POUR and the standard) so the fix lands with a testable acceptance criterion rather than a vague memory.

The staff judgment underneath all of this: root causing is a means, not the goal. The goal is that a real human can operate the interface. If stabilizing gets a blocked user unblocked now while you preserve enough to fix it right later, that's not giving up on the debug, that's doing the job in the correct order.

See also.
Tools, the instruments this playbook drives
Concepts ladder, the 10 rung route these failures map onto
L07: focus management and composite widgets, where the focus and mode switch nightmares live
L08: screen reader experience and testing, hearing the bugs the tools can't
Debugging, the general discipline this specializes
Design systems, where fixing a pattern once prevents the whole bug class


Part 26. Tools.

Accessibility: Tools, The Staff Engineer's Instrument Panel.
The instruments that let you see the second tree, the accessibility tree, the computed name, the announcement, the focus ring, because you cannot fix what you cannot perceive, and the whole discipline is about a range of humans you are not.

The hardest thing about accessibility is that the interface you built is not the interface your users receive. A blind user gets a linearized stream of roles and names; a keyboard user gets a graph of tab stops; a low vision user gets your layout reflowed at 400% zoom. Your instruments exist to render those alternate realities back to you, the sighted mouse user, so you can judge them. A staff engineer's edge here is not knowing more rules, it's fluently reaching for the instrument that answers the question in front of them, and knowing exactly what each one is blind to. Every automated tool on this panel catches roughly a third of real issues (see screen reader testing); the panel's job is to make the other two thirds cheap to find with your own eyes and ears.

The toolbox at a glance.

Core tools, deeply.

The accessibility tree inspector, your ground truth.

What it is. Every modern browser's DevTools has an Accessibility pane that shows you the node the browser handed to assistive technology: its computed role, its computed name and where that name came from in the precedence chain, its states (expanded, checked, disabled), and its position in the tree. This is the single most important instrument on the panel, because it is the only one that shows you the artifact your users actually consume rather than the DOM you wrote.

How a staff engineer actually uses it. Not as a last resort when something breaks, as a verification reflex while building. You wrote an icon button; before you move on, you select it and read the computed name off the pane. You added; you confirm the name resolved to the string you expected and didn't silently fall through to empty because the referenced id had a typo. The tutorial usage is "open it when a bug is reported." The staff usage is treating "what does the accessibility tree say?" as the answer to almost every why is this announcing wrong question, you stop arguing about what the markup should produce and go read what it did.

One power move. When a name is wrong, walk the name computation precedence live (visible text becomes becomes becomes becomes title). The pane shows you which source won. Nine times out of ten a "mystery" name is an you forgot overriding the visible text, or an pointing at a stale id, and you see that instantly instead of theorizing.

Its blind spot. It shows you a snapshot of one node at one instant. It cannot tell you whether the reading order of the whole page makes sense, whether an announcement fired at a useful moment, or whether the name, though correctly computed, is meaningful to a human ("button" is a perfect computed name and a useless one). It shows correctness, not experience.

axe core (and axe DevTools), the honest robot.

What it is. The de facto standard automated rules engine. It inspects the rendered DOM and accessibility tree against a library of deterministic WCAG checks, missing names, insufficient contrast it can compute, invalid ARIA, misused roles, duplicate ids, and reports violations with the specific criterion and a remediation pointer. It ships as a browser extension for interactive use and as a library you embed in tests.

How a staff engineer actually uses it. As a floor, not a ceiling, and with its scope deliberately narrowed. The tutorial usage is "run it on the page, fix the red items, celebrate zero." The staff usage is running it per component in isolation so the results are attributable and un drowned, wiring it into CI so the floor never drops (see below), and, crucially, treating a clean axe run as the beginning of review, never the end. A staff engineer knows axe returning zero means "no machine detectable violations," a sentence with heavy emphasis on machine detectable.

One power move. Scope axe to the exact subtree you changed (a single component's root node) rather than the whole document. You get a signal about your diff instead of inheriting every legacy violation on the page, which is what makes it viable as a per PR gate that people don't immediately learn to ignore.

Its blind spot. It cannot judge meaning or sequence. It cannot know that your accessible name "Submit" is attached to the cancel button, that your reading order jumps around, that your live region announced at the wrong time, or that your custom widget's keyboard model is subtly wrong. It reports what it can prove and stays silent on everything it can't, and most of accessibility lives in that silence.

Lighthouse, the triage number.

What it is. A page level auditor (built into Chrome DevTools and runnable headless) whose Accessibility category runs a curated subset of axe checks and rolls them into a single 0, 100 score.

How a staff engineer actually uses it. As a coarse triage and trend instrument, never as an acceptance test. Its value is the one glance "is this page catastrophic or basically okay?" and the ability to watch the number over time as a regression tripwire. Its danger is the number's false authority: a 100 is achievable on a page a screen reader user cannot use at all, because the score only reflects what its subset of automated checks can see. A staff engineer quotes Lighthouse to start a conversation with a skeptical stakeholder and then immediately reframes toward manual testing, because letting "we hit 100" become the definition of done is how teams ship confident inaccessibility.

One power move. Use it as the cheap regression sentinel in a scheduled or CI run to catch the day someone deletes a batch of labels, then route the actual remediation work through axe (for detail) and manual AT (for truth). Lighthouse tells you that something moved; it is bad at telling you what to do.

Its blind spot. Same structural blindness as axe (it is an axe subset), plus a score that flattens severity, a missing form label and a redundant landmark can move the number similarly, so the number cannot prioritize for you.

The keyboard, the test you already own.

What it is. No install, no extension: Tab and Shift+Tab to move, Enter and Space to activate, arrow keys inside composite widgets, Escape to dismiss. It exercises the tab order spine that a huge population depends on and every screen reader user rides.

How a staff engineer actually uses it. As the first functional test of any interactive thing, before opening a single tool, because keyboard operability is a prerequisite for screen reader operability, so a keyboard failure makes every later test moot. The staff habit: unplug the mouse (or refuse to touch it) and drive the real primary flow. You are watching for four failure shapes: the vanished focus ring ( with nothing restored, the most common own goal in frontend), the keyboard trap (focus enters somewhere it can't leave), the reachable but dead control (Tab lands on it, Enter does nothing, the signature of a wearing ), and focus that leaps off screen or into a hidden region.

One power move. After any action that changes the page, opening a dialog, deleting a row, submitting a form, stop and ask "where is focus now?" and Tab once to find out. Managing that answer deliberately (into the dialog on open, back to the trigger on close, onto the next sane element after a deletion) is the entire craft of focus management, and the keyboard is how you feel it.

Its blind spot. It confirms you can operate the interface; it says nothing about what that operation sounds like. A flow can be perfectly keyboard navigable and still announce garbage. For that you need the next tool.

The screen reader, the only tool that hears.

What it is. The actual assistive technology your users run: NVDA (free) or JAWS with Chrome/Firefox on Windows, VoiceOver with Safari on macOS, TalkBack and VoiceOver on mobile. It turns your interface into a linear stream of speech and lets you navigate by heading, by landmark, by the rotor/elements list, and by Tab.

How a staff engineer actually uses it. As the arbiter of "works" versus "passes." Automated tools passed; now you put the headphones on and drive a real flow, narrating what you hear. The staff engineer is specifically listening for the things no machine catches: a name that is computed correctly but useless, a reading order that scrambles the sense, an announcement that never fired (an async error, a loading state, a success toast), and verbosity that buries the signal. You do not need JAWS power user fluency, you need enough NVDA or VoiceOver to move by headings, list the landmarks, and Tab a flow while listening critically.

One power move. Learn the difference between browse/virtual mode and focus/forms mode and watch for the unexpected switch. When a screen reader stops passing your keystrokes through to your custom widget (or starts), that transition is where a huge class of custom widget bugs hides, a role you set is pulling the AT into forms mode without you supplying the keyboard behavior that mode assumes. Feeling that mode flip is a genuinely senior skill.

Its blind spot. It reports one pairing's behavior. NVDA+Firefox is not JAWS+Chrome is not VoiceOver+Safari; ARIA support and quirks vary across the interoperability matrix. "Works in my screen reader" is a real data point and an incomplete one, which is exactly why native semantics, being the most reliably supported across the whole matrix, are the safe default.

Contrast & color instruments.

What it is. The DevTools color picker shows the computed contrast ratio for a text/background pair inline with a pass/fail against the required threshold as you edit; standalone checkers and the color blindness emulation in DevTools' rendering panel cover the rest.

How a staff engineer actually uses it. Two ways. First, ratio checking is a design time activity folded into the token/theme work, not a post hoc audit, you set the palette so it passes and encode that in the design system rather than re checking every screen. Second, and more subtly, they use color blindness emulation to hunt the rule that catches everyone: meaning riding on color alone (see names, color, and contrast). A red only error border, a status that's just a green dot, chart series distinguished only by hue, emulation makes these leap out.

One power move. Toggle DevTools' color vision deficiency emulation and look for information that vanished. If a state becomes indistinguishable, you've found a color alone dependency that needs a redundant cue (icon, text, shape), and you found it in seconds instead of waiting for a bug report from a color blind user.

Its blind spot. It checks the pairing you point it at. It won't find the text sitting over a busy background image, the color that changes under a dark mode theme you didn't test, or contrast in states (hover, disabled, focus) you didn't remember to check.

Preference & zoom emulation.

What it is. DevTools can emulate media preferences, forced colors, and let you drive browser zoom to the reflow point, so you can test the long tail of human variation without owning every OS setting and device.

How a staff engineer actually uses it. To verify two specific promises. One: that a path exists and preserves the information the motion carried rather than just deleting the animation and leaving a dead gap. Two: that the layout reflows usably at the required zoom, no horizontal scrolling, no clipped content, no controls pushed off screen. They test these deliberately because both are invisible at default settings and both routinely regress.

Its blind spot. Emulation approximates; it is not the real OS setting on real hardware with real AT, and it cannot cover the mobile AT and target size dimension at all. Treat it as a fast first pass, not proof.

Choosing under pressure, which tool first.
"An element announces wrong or announces nothing." Go straight to the accessibility tree inspector and read the computed role and name. Don't theorize about the markup, read what it produced, then walk the name precedence to find what won. This resolves the majority of "why does the screen reader say that" tickets in under a minute.
"Is this new component ready to merge?" Sequence, don't parallelize: keyboard first (can you operate it, is focus visible and un trapped), then axe on the component subtree (any machine provable violations), then a screen reader pass of its primary interaction (does it sound right). Keyboard first because it's the cheapest and a failure there invalidates the rest; screen reader last because it's the truth but the slowest.
"A whole page or product needs auditing." Start with axe or WAVE for the machine findable floor and a violation map, glance at Lighthouse for a triage number and the worst offenders, then spend your real time in keyboard + screen reader on the critical flows, because you already know tools found only a third, and the audit's value is the two thirds they didn't.
"This looks fine but a low vision or vestibular user complained." Reach for preference and zoom emulation and the color vision emulation: turn on, push zoom to the reflow point, and simulate color deficiency. These failure classes are invisible at your default settings, which is exactly why they shipped.

Setup that pays rent.

The staff move is that the incident is not the time to add the instrument. You wire accessibility feedback into the workflow before you need it, so problems surface at the cheapest possible moment, a red squiggle in the editor beats a failed CI check beats a QA bug beats a user complaint beats a legal letter, and the cost rises by an order of magnitude at each step. This is the tooling half of building the governed system; the human half (manual AT in the definition of done, accessibility acceptance criteria, design reviews that include keyboard and contrast from the first mock) is what the automation cannot replace.
Lint at author time. Put (or the equivalent for your framework) in the editor and the pre commit path. It catches the trivially preventable class, an image with no alt, an onClick on a non interactive element with no keyboard handler, a bogus ARIA attribute, as you type, which is the cheapest catch there is.
Assert in unit and component tests. Wire the axe engine into your test runner ( and the like) so components are asserted accessible in isolation. A component test is where a violation is most attributable and cheapest to fix, because it's pinned to exactly the code that caused it.
Gate in CI, honestly. Run axe in end to end tests ( and equivalents) against real rendered flows, and make it a gate, but scope it and set the bar so people don't route around it. Pair it with a standing manual AT step in the definition of done, because a green CI that only runs automation is precisely the trap that lets a team believe a Lighthouse 100 page is shippable.
Instrument the component library. If you have a design system, add the accessibility addon to its component workbench (e.g. the Storybook a11y addon) so every documented pattern is checked at the source. Fixing once, focus trap, return focus, ARIA, and governing it means every downstream developer gets accessibility for free, which is the whole point of the governed system: make shipping accessible UI easier than shipping inaccessible UI.
Have the manual toolchain installed and rehearsed. Know which screen reader you'll reach for on each OS, have it installed now, and have run at least one real flow with it, so when a bug demands "hear it," you're testing the interface, not fighting an unfamiliar tool.

See also.
Debugging at Staff Level, the playbook for when accessibility breaks in ways these instruments only hint at
Concepts ladder, the 10 rung route these tools serve
Dictionary, every term used above, defined
Design systems, where accessible by default patterns live so the tools have less to catch
Interface craft, the broader craft of building interfaces humans operate
Web performance, Lighthouse's other half, and why the audit number is triage not truth


Part 27. Dictionary.

Accessibility (a11y) by Design, Building Interfaces Everyone Can Operate, Designed In Not Bolted On, Dictionary.

Every term used across the ten lessons of this guide, defined in plain English and arranged roughly alphabetically for quick lookup.
Accessibility audit: A systematic review of a product against a defined standard (usually WCAG AA) to identify barriers. Audits combine automated scanning, manual keyboard testing, and testing with real assistive technology; no single method catches everything.
Accessibility acceptance criteria: Testable conditions added to a ticket or user story that define what "done" looks like from an accessibility standpoint. Examples include "focus indicator visible on every interactive control" or "error message programmatically associated with its field."
Accessibility Conformance Report (ACR): See VPAT / Accessibility Conformance Report (ACR).
Accessibility tree (AX tree): A parallel data structure the browser derives from the DOM and exposes to assistive technology through platform accessibility APIs. It contains only the nodes relevant to AT, roles, names, states, and values, and is what screen readers and other tools actually consume; the visual DOM is largely irrelevant to them.
alt text: The alt attribute on an element that provides a text alternative conveying the image's purpose or content. Informative images need meaningful alt text; decorative images should have an empty so AT skips them.
aria activedescendant: An ARIA property placed on a composite widget's container (e.g., a listbox or grid) that points by ID to whichever owned child is currently "active." It lets keyboard focus stay on the container while AT announces the active descendant, avoiding the need to move DOM focus through potentially hundreds of children.
aria atomic: An ARIA property on a live region that tells AT whether to announce the entire region's content on any change  or only the changed nodes (, the default). Use true when partial announcements would be meaningless out of context.
aria checked: An ARIA state that communicates whether a checkbox, radio, or switch is checked (true), unchecked (false), or in a mixed/indeterminate state (mixed). Required on custom controls built from non native elements.
aria current: An ARIA state indicating the element represents the current item within a set, for example, the active page in a breadcrumb  or the current step in a wizard. It is a semantic signal to AT, not a styling hook.
aria describedby: An ARIA property whose value is one or more element IDs; AT reads those elements as an additional description after announcing the element's accessible name. Use it to link hint text, format instructions, or character count feedback to a field.
aria expanded: An ARIA state on a button or disclosure control indicating whether the region it controls is currently expanded (true) or collapsed (false). Omit the attribute entirely when expansion is not applicable rather than setting it to false when the concept doesn't apply.
aria hidden: An ARIA property that, when set to true, removes an element and all its descendants from the accessibility tree so AT ignores them entirely. Use it for purely decorative icons or duplicated content, never on focusable elements, because that creates a keyboard reachable but AT invisible trap.
aria invalid: An ARIA state set to true (or a specific token like ) to signal that a field's current value fails validation. Screen readers typically announce this state when the field is focused, surfacing the error without relying solely on color or a visual icon.
aria label: An ARIA property that provides a literal text string as the accessible name for an element, overriding any other naming source. Use it when no visible label exists and adding one is not feasible; prefer visible labels and when possible.
aria labelledby: An ARIA property whose value is one or more element IDs; AT concatenates the text content of those elements to form the accessible name. It is stronger than because it references visible text, keeping the accessible name and the visual label in sync.
aria live (polite / assertive): The core property of a live region. queues an announcement until the user is idle; interrupts immediately. Use assertive only for truly urgent information; overuse causes cognitive overload and is considered an accessibility bug.
aria selected: An ARIA state indicating which option(s) within a listbox, tablist, or grid are currently selected. Unlike, it is used in selection patterns where items belong to a group, not standalone toggle patterns.
ARIA (Accessible Rich Internet Applications): A W3C specification that defines a vocabulary of roles, states, and properties added to HTML via attributes to communicate widget semantics, relationships, and live updates to assistive technology. ARIA supplements HTML where native semantics are insufficient; it changes nothing visually and requires JavaScript to keep states accurate.
Assistive technology (AT): Hardware or software that helps people with disabilities access content, screen readers, braille displays, switch controls, eye tracking systems, voice control software, and more. AT consumes the accessibility tree rather than the visual rendering.
autocomplete tokens: Standardized values for the HTML autocomplete attribute (e.g., name, email, ) that signal to browsers and AT what personal data a field expects. Providing these tokens reduces cognitive and motor load by letting browsers auto fill known values.
axe core: An open source JavaScript accessibility testing engine maintained by Deque Systems and embedded in browser developer tools, Playwright, Jest, Cypress, and many CI pipelines. It checks a subset of WCAG rules automatically and returns violations with severity ratings and suggested remediation.
Browse / virtual mode: A screen reader mode (common on Windows readers like NVDA and JAWS) in which the reader intercepts keystrokes to navigate content by headings, landmarks, links, and other structural elements rather than passing keys to the page. Switching incorrectly between browse and forms mode is a frequent source of keyboard operability bugs.
Captions / transcripts: Text alternatives for time based media. Captions are synchronized with video and convey both speech and relevant non speech audio (e.g., " alarm sounds "); transcripts are a full text document of audio or video content. Both are required at WCAG AA for different media types.
CI accessibility gate: An automated check in a continuous integration pipeline that runs accessibility tests (typically axe core or a similar engine) against built pages or components, failing the build when violations exceed a defined threshold. The gate prevents regressions from reaching production but catches only the roughly 30, 40% of issues automation can detect.
Color is not alone: A WCAG principle (SC 1.4.1) requiring that color not be the sole visual means of conveying information, indicating an action, prompting a response, or distinguishing a visual element. A red error border must be accompanied by an icon, text, or pattern so color blind users receive the same signal.
Combobox: A composite ARIA widget combining a text input with a popup list (listbox, grid, tree, or dialog) that the user can filter and select from. The WAI ARIA Authoring Practices define two combobox patterns with detailed keyboard interaction requirements including arrow key navigation and Escape to dismiss.
Composite widget: A compound interactive component, such as a menu, tablist, listbox, tree, or grid, that contains multiple focusable descendants but behaves as a single Tab stop. Internal navigation uses arrow keys, managed via roving tabindex or; Tab moves between widgets, not between individual items.
Conformance level (A / AA / AAA): The three tiers of WCAG success criteria. Level A criteria address the most critical barriers; AA adds important but less severe requirements and is the standard demanded by most laws and procurement policies; AAA criteria are aspirational, sometimes impossible for entire pages, and seldom legally mandated.
Contrast ratio: A numerical measure of luminance difference between a foreground color and its background, expressed as a ratio from 1:1 (no contrast) to 21:1 (black on white). WCAG AA requires at least 4.5:1 for normal text and 3:1 for large text (18pt or 14pt bold) and for meaningful graphical elements.
Decorative vs informative image: The distinction that determines how an image should be handled in markup. An informative image conveys content or function that is not available in surrounding text and requires meaningful alt text; a decorative image adds no meaning and should use so AT ignores it entirely.
Definition of done: A team level checklist that every story or ticket must satisfy before being marked complete. Embedding accessibility acceptance criteria in the definition of done ensures accessible implementation is not deferred to a later "cleanup" sprint.
Design system / component library: A shared collection of reusable UI components, design tokens, and usage guidelines maintained as a single source of truth for a product or organization. Making accessibility a core property of design system components, rather than each feature team's responsibility, is the highest leverage architectural decision for sustained accessibility at scale.
Disclosure: A simple ARIA pattern consisting of a button that expands and collapses a section of content (a / equivalent). The button carries to communicate state; the controlled region is shown or hidden. It is the simplest case in the focus management family.
DOM (Document Object Model): The browser's in memory tree representation of an HTML document, exposing every element as a programmable node. The DOM is the source from which the accessibility tree is derived, but they are not identical, the AX tree filters, restructures, and augments DOM nodes.
eslint plugin jsx a11y: A static analysis plugin for ESLint that checks JSX markup for common accessibility mistakes at author time, before the code runs. It catches things like missing alt attributes, improper ARIA usage on elements, and missing form labels, providing the fastest possible feedback loop.
Error summary: A region, typically above the form, focused programmatically on submission, that lists all validation errors as links jumping to each invalid field. An error summary ensures users of AT and keyboard only users can find every error without hunting through the entire form.
fieldset / legend: HTML elements for grouping related form fields. A wraps a logical group (such as a set of radio buttons or a mailing address cluster), and its provides the group label that AT prepends to each field's name when announcing them. Without these, individual radio labels lose shared context.
Five rules of ARIA: A W3C guidance document summarizing correct ARIA use: (1) use a native HTML element instead of ARIA if one exists; (2) do not change native semantics unless absolutely necessary; (3) all interactive ARIA controls must be keyboard operable; (4) do not use or on a focusable element; (5) all interactive elements must have an accessible name.
Focus / forms mode: A screen reader mode (NVDA and JAWS terminology) activated when focus enters a form field, allowing keystrokes to be typed into the field rather than intercepted for navigation. Readers switch between browse mode and forms/focus mode automatically or on user command; composite widgets must be designed with this mode boundary in mind.
Focus indicator: The visible outline or highlight that shows which element currently has keyboard focus. WCAG 2.2 SC 2.4.11 (AA) requires a focus indicator of sufficient size and contrast; never removing it with without providing a clearly visible replacement is one of the most common accessibility regressions.
Focus trap: A technique that confines keyboard focus within a modal dialog or similar overlay while it is open, preventing focus from reaching inert background content. A correct trap cycles through the dialog's focusable elements on Tab and Shift+Tab and never lets focus escape to the document behind the dialog until the dialog is closed.
focus visible: A CSS pseudo class that matches an element only when it has focus and the browser determines focus should be visually indicated, typically meaning keyboard navigated focus rather than mouse click. Using lets designers suppress the outline on mouse clicks while preserving it for keyboard users.
Forced colors / High Contrast mode: A browser or OS mode (Windows High Contrast, now in CSS) where the user's operating system overrides all author colors with a small palette of system colors to maximize contrast. Well built components rely on semantic color roles and avoid hardcoding colors that would disappear in this mode.
Generic role: The ARIA role assigned to elements that have no inherent semantics, maps to generic, maps to none in most contexts. Elements with a generic role are ignored or treated as plain text containers by AT; wrapping interactive content in divs without adding an appropriate ARIA role leaves that content inaccessible.
Graceful degradation: A design strategy that starts with full functionality and adds progressions that enhance the experience for more capable environments, ensuring the baseline still works if enhancements fail. In accessibility, it means a feature built with JavaScript dependent ARIA still falls back to something operable if scripts do not load.
Heading hierarchy: The semantic structure created by, elements, which AT users navigate with heading shortcuts to scan and jump between sections. A valid hierarchy does not skip levels (e.g., going from directly to ) and uses headings to denote document structure, not to achieve a font size.
inert: A modern HTML attribute (and JavaScript property) that makes an element and all its descendants non interactive and invisible to AT, effectively removing them from tab order and the accessibility tree simultaneously. It is the correct, low effort tool for suppressing background content while a modal is open, replacing the older aria hidden + tabindex= 1 combination.
inputmode: An HTML attribute that hints to mobile browsers which virtual keyboard to display for a field (e.g., for a PIN, for an email address). It does not change the field's semantic type but reduces motor effort for mobile users filling in predictable data formats.
Interoperability matrix: The combination of screen reader, browser, and operating system in which a component is tested. Different pairings (JAWS + Chrome, NVDA + Firefox, VoiceOver + Safari) can produce meaningfully different announcement behavior; robust design accounts for the most common pairings rather than assuming uniform behavior.
JAWS (Job Access With Speech): A commercial Windows screen reader developed by Freedom Scientific, historically the most widely used among blind professional users. JAWS has its own internal virtual buffer and scripting system; it sometimes interprets ARIA differently than NVDA, making cross reader testing important.
Keyboard dead end: A point in the UI where keyboard focus becomes trapped with no way to escape, distinct from an intentional focus trap in a modal. Dead ends are critical accessibility failures; common causes include custom widgets that do not handle Escape or arrow keys, and third party overlays that intercept Tab without providing an exit.
Keyboard operability: The principle that every function available via mouse or touch must also be achievable using only a keyboard. This serves keyboard only users, switch control users, and anyone using AT that translates inputs to keyboard events.
Label: The visible or programmatically associated text that identifies a form field to both sighted users and AT. The preferred mechanism is a element with a for attribute matching the field's id; the label click target also becomes part of the field's hit area, a usability bonus.
Landmark: An ARIA role (or its HTML equivalent) that defines a navigable region of a page, with a label, and with a label. Screen reader users navigate between landmarks with a single keystroke, so a well structured landmark map is the page's macro navigation skeleton.
Lighthouse (a11y audit): Google's open source, browser integrated audit tool that scores pages on performance, SEO, and accessibility among other categories. Its accessibility score is powered by axe core; like all automated tools it catches a subset of WCAG violations and should be treated as a regression check, not a conformance certificate.
Live region: An element that AT monitors for dynamic text changes and announces to users without requiring focus to move. Implemented via, or via convenience roles like (polite) and (assertive). Live regions bridge the gap for users who cannot see visual status messages.
Menu / menubar: ARIA patterns for application style navigation menus with defined keyboard behavior: arrow keys move between items, Enter/Space activate, Escape closes and returns focus. A with a list of links is not a menu widget; the menu pattern is for application command menus, not site navigation.
Modal dialog: An overlay that requires the user to interact with it before returning to the underlying content. Correctly implemented modals move focus into the dialog on open, trap focus within it, suppress the background with inert or equivalent, and return focus to the trigger element on close.
NVDA (NonVisual Desktop Access): A free, open source Windows screen reader widely used in accessibility testing because it is free and representative of real user behavior. NVDA paired with Firefox or Chrome is a common test pairing; its behavior can differ from JAWS on the same page.
Operable: The second principle of POUR, stating that all interface components and navigation must be usable by keyboard, that users must have enough time to complete tasks, that content should not cause seizures, and that navigation aids should help users orient and move. A component is operable if every function can be reached and activated without a mouse.
Perceivable: The first principle of POUR, stating that all information and UI components must be presentable to users in ways they can perceive. Content that exists only visually, an image without alt text, a video without captions, fails perceivability for users who cannot see or hear.
Pit of success: A phrase describing an API or system designed so the right, accessible behavior is the easiest path. When a design system's button component automatically handles focus management, ARIA states, and keyboard interaction, developers fall into the pit of success by default rather than having to remember every requirement.
Placeholder: An input attribute that displays hint text inside an empty field, disappearing when the user begins typing. Placeholder text must never substitute for a visible, it vanishes on input, has insufficient contrast in most browser defaults, and is not reliably announced as a field label by all AT.
Programmatically determinable purpose: A WCAG concept (SC 1.3.1 and SC 1.3.5) requiring that the role, name, state, and semantic purpose of UI components be exposed in code so AT can interpret and re present them. If a component's meaning only exists as visual shape or color, it is not programmatically determinable.
Progressive enhancement: A design strategy that starts with semantic HTML that works universally, then layers CSS and JavaScript to enhance the experience. Accessibility first progressive enhancement means the baseline, a plain form, a list of links, is fully usable before any scripted widget behavior is applied.
POUR: The four foundational principles of WCAG, Perceivable, Operable, Understandable, Robust, under which all success criteria are organized. A product that violates any principle excludes some group of users; POUR is the conceptual skeleton before you look at individual criteria.
prefers contrast: A CSS media feature that reflects whether the user has requested higher or lower contrast through OS settings. Designs can respond by increasing border visibility, thickening focus indicators, or swapping to higher contrast color tokens without waiting for forced colors mode.
prefers reduced motion: A CSS media feature that reflects an OS level user preference to minimize non essential animation. Components should respond by removing or substituting transitions and auto playing animations to prevent vestibular discomfort; this is a WCAG AA requirement under SC 2.3.3 (AAA) and an emerging AA expectation under 2.3.3.
Reading order: The sequence in which content is encountered when navigating linearly, via Tab for interactive elements, or via screen reader arrow keys for all content. Reading order should follow logical document flow and must not diverge significantly from visual order in ways that cause confusion.
Remediation plan: A structured document that lists discovered accessibility issues, assigns each a severity and owner, and schedules fixes according to priority. A good remediation plan addresses critical barriers first, sets measurable milestones, and distinguishes quick fixes from architectural changes.
Return focus: The practice of moving keyboard focus back to the element that triggered an overlay or dynamic content change, typically the button that opened a modal, when that overlay is closed. Without return focus, keyboard users lose their place in the page, often landing at the top of the document.
Robust: The fourth principle of POUR, requiring that content be interpreted reliably by a wide range of current and future user agents, including AT. Robustness is primarily achieved through valid, standard HTML and correct ARIA use; bespoke hacks that happen to work in one browser/reader combination today may break as AT evolves.
Role: A property in the accessibility tree that communicates what kind of thing an element is, button, checkbox, listitem, dialog, and so on. AT uses the role to determine what keyboard behaviors to expect and what to announce. Native HTML elements carry implicit roles; ARIA roles can override or supplement them.
role=presentation: An ARIA role (equivalent to ) that strips an element's native semantics from the accessibility tree while leaving the element and its content visible. Use it for structural elements used purely for layout, such as a table used for visual spacing, where the structural semantics would mislead AT.
Rotor / elements list: Navigation features in VoiceOver (macOS/iOS) and other screen readers that let users open a menu of all headings, landmarks, links, form controls, or other element types on the page and jump directly to any of them. A page with poor heading hierarchy or missing landmarks is hard to navigate via the rotor.
Roving tabindex: A focus management technique for composite widgets in which exactly one item in the group has (making it reachable by Tab) while all others have (reachable only programmatically). When the user presses an arrow key, JavaScript updates which element holds and moves focus there.
Screen reader: A type of assistive technology that renders content as synthesized speech or braille output, enabling blind and low vision users to consume and interact with digital interfaces. Screen readers navigate the accessibility tree rather than the visual display; what they announce depends on roles, names, states, and live region updates.
Semantic HTML: HTML used according to its intended meaning, for a button, for navigation, for a top level heading, rather than as styling containers. Semantic elements carry implicit ARIA roles, names, and behaviors that populate the accessibility tree correctly without additional attributes.
Severity / prioritization: A rating system applied during audits to accessibility issues, typically based on impact (how many users affected, how severely) and frequency (how often encountered). Common severity levels include critical (blocks task completion), serious (major barrier), moderate (significant difficulty), and minor (minor annoyance); critical issues should be fixed before release.
Skip link: A visually hidden (but focusable) anchor at the top of a page that jumps focus past repeated navigation to the main content when activated. Skip links are the simplest keyboard navigation aid and are required to meet WCAG SC 2.4.1; they should become visible on focus so sighted keyboard users can see them.
State / value: Dynamic properties exposed in the accessibility tree that change based on user interaction or application logic, whether a checkbox is checked, a disclosure expanded, a field invalid, or a slider's current position. AT reads these in real time; JavaScript must update ARIA state attributes to keep them accurate.
Success criterion: A specific, testable statement within WCAG that content must satisfy to conform at a given level. Each criterion is unambiguous enough to produce consistent pass/fail verdicts; they are organized under the four POUR principles and assigned a conformance level (A, AA, or AAA).
Tab order: The sequence in which interactive elements receive focus when the user presses Tab. By default, tab order follows DOM source order; using tabindex values greater than 0 disrupts this order and should be avoided. A logical tab order moves through the page in a way that matches visual and reading flow.
tabindex: An HTML attribute controlling whether and where an element participates in sequential keyboard navigation. adds an element to the natural tab order at its DOM position; removes it from tab order but allows programmatic focus; positive integers (, etc.) force an explicit order and almost always cause bugs, avoid them.
TalkBack: The built in screen reader on Android devices, equivalent to VoiceOver on iOS. TalkBack users navigate by swiping and tapping on a touch screen; gesture alternatives for complex touch interactions are an important mobile accessibility consideration.
Target size: The physical area of a touch or click target. WCAG 2.2 SC 2.5.8 (AA) requires interactive targets to be at least 24 no 24 CSS pixels, with sufficient spacing from neighbors to prevent accidental activation. Small touch targets are a disproportionate barrier for users with motor impairments.
Text alternative: Any textual substitute for non text content, including alt attributes on images, transcripts for audio, and accessible names on icon only buttons. WCAG SC 1.1.1 requires a text alternative for all meaningful non text content.
Understandable: The third principle of POUR, requiring that information and the operation of the UI be comprehensible. This covers readable language, predictable navigation and behavior, and sufficient error identification and recovery support. A form that silently rejects input without explaining why fails the Understandable principle.
Validation timing (on blur / on submit / live): When error feedback is shown. On blur validation fires when a field loses focus; on submit validation fires when the form is submitted; live validation fires as the user types. Each has accessibility tradeoffs, live validation can interrupt AT users; on submit validation forces a page level error summary to be announced.
Verbosity: A screen reader setting controlling how much supplementary information is announced, element type, state, hints, punctuation, and so on. Novice AT users often use high verbosity; experienced users reduce it. Accessible design should not depend on any specific verbosity level to convey essential information.
Vestibular disorder: A condition affecting the inner ear or brain that causes dizziness, vertigo, or nausea in response to motion, including on screen animation, parallax effects, and transitions. Respecting is the primary accommodation; WCAG SC 2.3.3 addresses this at AAA, though responsible practice treats it as AA.
VoiceOver: The built in screen reader on Apple's macOS and iOS platforms, activated via a keyboard shortcut on Mac or Accessibility settings on iPhone and iPad. VoiceOver is particularly important to test because it is the dominant reader on mobile, where TalkBack is its Android counterpart.
VPAT / Accessibility Conformance Report (ACR): A Voluntary Product Accessibility Template completed by vendors to document how a product conforms to accessibility standards (typically WCAG and Section 508). Enterprise and government procurement often requires an up to date ACR; producing one forces a thorough internal audit and honest gap disclosure.
WAI ARIA Authoring Practices Guide (APG): A W3C resource published by the Web Accessibility Initiative that provides recommended keyboard interaction patterns and ARIA usage examples for common widget types, dialogs, menus, tabs, comboboxes, and more. APG patterns are the reference implementation, not always the only valid implementation.
WCAG (Web Content Accessibility Guidelines): The internationally recognized technical standard for web accessibility published by the W3C's Web Accessibility Initiative. WCAG is organized around the four POUR principles and provides testable success criteria at three conformance levels (A, AA, AAA); version 2.1 is the current legal baseline in most jurisdictions, with 2.2 adding further criteria.
Zoom / reflow: The ability of content to remain usable when the browser zoom level is increased or when the viewport is narrow. WCAG SC 1.4.4 requires text to scale to 200% without loss of content or function; SC 1.4.10 requires content to reflow at 320 CSS pixels viewport width (equivalent to 400% zoom on a 1280px screen) without horizontal scrolling.
