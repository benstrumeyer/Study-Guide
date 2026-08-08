# Affordances and Signifiers — Making Capability Visible

> **The handle is lying to you**: the gap between what an element *can do* and what it *looks like it can do* is the root cause of most interface confusion.

**Tier:** Novice  ·  **Lesson handle:** An annotated screen audit table marking every element as correctly-signified, a false affordance, or a hidden affordance, with a proposed signifier fix for each mismatch.

---

## Intuition

Picture a glass door in a modern office building. The door swings outward. Mounted on your side is a long, horizontal, round-section bar — the kind of handle that every instinct in your body says to grip and pull. So you pull. The door doesn't move. You pull harder. Still nothing. Finally, slightly embarrassed, you push, and the door swings open.

That handle is a lie. Not an intentional lie — no one set out to confuse you — but a lie nonetheless. The handle communicates "grab me and pull" through every dimension of its shape, its position, its materiality. The door, meanwhile, requires a push. The two are in direct contradiction, and you lost.

Don Normon, the designer and cognitive scientist who made this failure famous, called it a **Norman door**. He gave us the vocabulary to talk about it precisely: the door has a **push affordance** — push is the action the door supports. But the handle is a **signifier that points to the wrong affordance** — it advertises pull when pull isn't available. The mismatch is the entire problem. The fix isn't a sign that says "PUSH." The fix is a flat plate that your hand cannot wrap around, a shape that offers no purchase for pulling, a shape whose only sensible interpretation is "push here."

Every interface you build is a building full of doors. Some of them have pull handles and push actions. Some of them have completely invisible doors — walls that are actually passages, tap targets that have no visual identity at all. And some of them have handles on walls that don't move, shadowed cards that look pressable but do nothing. Your job on Rung 3 is to learn to see these mismatches and name them precisely enough to fix them.

---

## What's actually happening

### The core vocabulary: affordance vs. signifier

These two words get conflated constantly, including by designers who should know better. The distinction is load-bearing, so let's drive it in hard.

**Affordance** is a relationship between an object and an actor. A chair *affords* sitting for a human — not because the chair has a "sitting property," but because the combination of the chair's geometry and a human body makes sitting possible. The affordance exists in the relationship, not in either party alone. A chair affords sitting for a 70-kg adult. It does not afford the same sitting for a 3-ton elephant. The elephant and the adult have different affordances with the same chair.

In interface design, the relevant actor is a user, and the relevant object is a UI element. A button *affords* pressing. A text field *affords* text input. A scrollable list *affords* scrolling. These are facts about what the system will let you do — they are independent of whether you can see them.

**Signifier** is something perceptible that signals an affordance. It is a cue, an advertisement, a clue. The rounded rectangle with a label and a filled background color is a signifier: it says "pressing me is possible and meaningful." The underline under a word is a signifier: it says "clicking me will take you somewhere." The cursor changing from an arrow to a pointing hand is a signifier: it says "this element responds to clicks."

Signifiers can be accurate or inaccurate. They can be absent. They can be deceptive. That's the whole taxonomy you need for this rung:

- **Correctly signified**: the affordance exists, a signifier accurately advertises it, the user can see what to do.
- **False affordance** (also: false signifier): a signifier is present and says "this is interactive," but no matching affordance exists. The element looks clickable and isn't. Or it looks draggable and isn't.
- **Hidden affordance**: an affordance exists — the element really is interactive — but no signifier is present or perceptible. The user cannot discover it without guessing.

Every miserable UI moment lives in one of the two failure categories. Users clicking on things that don't respond, or missing things that would have helped them, trace back to false or hidden affordances almost without exception.

### Perceived affordances: screens are entirely virtual

Norman initially used "affordance" for physical objects, then extended it to screens. On a physical door, the affordance is partly real — the door really does have a physical property that allows it to swing. On a screen, essentially nothing is physically real. A flat glass rectangle is the underlying surface. Every "button" is a lie at the physical level — the glass affords touching in the same undifferentiated way regardless of what's drawn on it.

This means that on screens, **all affordances are perceived affordances**. There is no physical material difference between a clickable element and a non-clickable one. The difference exists only in the pixels drawn and in the code that responds to input events. Signifiers therefore carry even more weight on screens than in the physical world. They are not clues supplementing a physical reality — they *are* the reality, as far as the user can perceive it.

This is why flat design stripped too far — removing shadows, removing color differentiation, removing borders — can make interfaces genuinely harder to use. It's not aesthetic conservatism to want a button to look like a button. It's recognition that on a screen, looking like a button is the only mechanism that communicates button-ness.

### The signifier vocabulary

Designers have a set of visual tools — a vocabulary of signifiers — that have emerged from decades of interface practice. These are the perceptible cues available to you:

**Cursor change.** On desktop, the pointer cursor shifting to a hand/pointer cursor on hover is one of the clearest interactive signals available. It costs nothing and communicates immediately. Its absence on something interactive is a hidden affordance. Its presence on something non-interactive is a false affordance.

**Elevation and shadow.** A box shadow gives a UI element the perceived quality of being raised above the surface — physically separate, pushable. This is the visual grammar of the classic button. Material Design formalized it, but the convention predates it by decades. An element with significant elevation looks like it can be pressed. An element that is flush and shadowless looks like it is part of the surface.

**Underline.** Underlined text in a body of text is the original web signifier. Blue underlined text has meant "click me, I'm a link" since before most current developers were born. Underline used for decorative or emphasis purposes inside body text breaks this convention and creates false affordances. Not underlining actual links because you want "cleaner" design creates hidden affordances.

**Contrast and color.** Interactive elements typically stand out from the background. A primary action button in a high-contrast accent color (the only such element in its region) draws the eye and signals importance. Static text in the same low-contrast grey as surrounding elements signals non-interactivity. Color alone is not sufficient as a sole signifier (see Rung 9), but color contrast is a powerful component.

**Shape — the rounded rectangle.** The button shape is cultural knowledge at this point. Rounded rectangles with fills are buttons. Rectangular pills are chips or tags. Radio buttons are circles. Checkboxes are squares. Dropdown triggers have a chevron. These shapes carry meaning through cultural convention, not physics. Breaking them breaks the convention's signaling value.

**Label.** Text that says "Submit," "Open," "Delete," "Share" is a signifier. It communicates both that action is possible and what the action will be. Icons without labels lose half this signal — they communicate that action is possible but often leave the action itself ambiguous.

**Motion on hover.** A button that subtly lightens or darkens on hover, a card that lifts slightly, a link that gains an underline on hover — all of these signal interactivity through state change. Motion-based signifiers work on desktop but are invisible on touch devices, which is a significant limitation covered in the Pitfalls section.

**Touch target size and spacing.** On mobile, a large, well-spaced tap zone signals that something is meant to be tapped. Elements that are tiny, spaced closely together, or that look like text but are actually tappable, have no spatial signifier. The user has to take a guess.

```css
/* Correctly signified: decorative card carries no interactive cues */
.card--static {
  box-shadow: none;
  cursor: default;
}

/* Correctly signified: real link, real affordance */
.link {
  color: #1D4ED8;
  text-decoration: underline;
  cursor: pointer;
}
.link:hover { color: #1E40AF; }
```
*Removing elevation and cursor from the static card, and keeping them only on the real link, closes the false-affordance gap.*

### Convention as the strongest signifier

There is one signifier more powerful than any of the above: **doing it the way everyone else does it**.

Users arrive at your interface with years — probably decades — of pattern recognition already loaded into muscle memory. They know what a primary button looks like. They know that blue underlined text is a link. They know that a magnifying glass icon opens a search field. They know that three horizontal lines means a navigation menu. They did not learn these things from first principles. They learned them by using hundreds of interfaces that made the same choice.

When you make a different choice — even a better choice by some aesthetic or novel-design measure — you are asking users to re-learn a pattern they already know. That has a cost. The cost is not infinite; people adapt. But it is real, and it is never zero.

The most expensive version of this mistake is inconsistency within a single product. If your primary buttons are blue filled rectangles on every screen except one, where they are ghost buttons with a blue border, users will experience doubt on that screen. "Is this a secondary action? Is something different about this context?" The cognitive overhead is real even if it never becomes conscious. Convention within your own product is the foundation of trust — it is the mechanism by which users can learn your interface once and apply that knowledge everywhere. Violating your own conventions is more damaging than violating platform conventions, because at least platform conventions are shared across millions of products.

### False affordances in practice

The false affordance failure is subtle because it does not announce itself. No error state fires. The user clicks or taps something, nothing happens, and there's a beat of silence. Then the user clicks again. Then they wonder if the product is broken. Then they feel, slightly, like they've done something wrong. None of this is visible in your analytics — it's just erosion of trust, click by click.

Common false affordances in the wild:

A marketing page uses link-styled text (blue, underlined) to visually emphasize a word — not to link anywhere. Users click on it. Dead click. Now the word "free" in your hero headline is an interaction failure.

A feature card has a box shadow and a border radius. It looks exactly like a clickable card. It is, in fact, a static layout element — the designer added shadow for visual hierarchy. Users try to open the "card." Nothing happens.

A row in a settings list has the same visual treatment as every other row in the list — chevron on the right, label on the left. But this particular row is just informational; it doesn't go anywhere. The tap does nothing. Users try again.

Underlined section headers used for decorative sectioning, not for navigation.

A disabled input field that has no disabled styling — it looks active, but no keystrokes register.

In each case, the signifier says "act here" and the affordance is absent. The fix is almost always to change the signifier to match the reality: remove the shadow, remove the underline, remove the chevron. Do not add a tooltip explaining why the click didn't work. Change the signal.

### Hidden affordances in practice

Hidden affordances are the opposite failure — the capability is real, but the user cannot find it because nothing signals it's there.

This failure is most acute on touch interfaces, which have no hover state, no cursor change, and no inherent visual indicator that a region is tappable unless the designer adds one. On desktop you might hover over a paragraph of text and notice the cursor change to a hand — "oh, this is clickable." On mobile, you get no such ambient exploration. If the design doesn't show interactivity at rest, users won't know.

Common hidden affordances:

The entire row of a list item is tappable, but only the text itself has any visual identity — it's the same size and color as surrounding non-tappable text. The edges of the tap zone are invisible.

A gesture is the only path to a feature — swipe left for actions, pull down to refresh, long-press for a context menu — and there is no visible indicator that the gesture exists. Users who don't already know will never find it.

A text block is selectable and copyable (useful functionality!) but looks identical to any other text. No affordance signals that selection will do anything useful.

An icon button sits in a corner — plain, unlabeled, without a touch-state visual — and activates a powerful filter or sort operation. Users who don't notice the icon, or who notice it but don't recognize it, simply don't know the feature exists.

The fix for hidden affordances is to add or strengthen a signifier, not to add instructional text. "Swipe left to reveal actions" is a label-based patch over a missing signifier. A visible action icon in the list item's resting state — or a brief animation that reveals and re-hides the action on first view — is a signifier. Instructions are a bandage; signifiers are a cure.

### The spectrum: not just a binary

False and hidden aren't perfectly binary categories. They sit on a spectrum of mismatch severity.

A slight false affordance might be a text link in your product that is styled slightly more prominently than non-link text but is actually static. Users will hover (on desktop) and notice no cursor change. The confusion is brief and low-cost.

A severe false affordance might be an entire screen region — a large card — that looks like the main call to action on a critical flow page but does nothing. Users will click it repeatedly, assume the app is broken, and potentially abandon the flow.

A slight hidden affordance might be a secondary feature accessible by right-click that most users don't need. Experienced users will find it. Newcomers won't, and that's probably fine.

A severe hidden affordance might be the only way to complete a mandatory step — "long-press the item to see where to set a required field" — where the affordance is so hidden that users cannot complete their task.

Your audit should note severity, not just category. A false affordance on the primary call to action is a P0 issue. A false affordance in a rarely-visited settings screen is a P3.

### Platform conventions: a quick map

You don't have to invent signifier conventions from scratch. Each major platform has established them for you.

On the web, blue underlined text means link. A filled rectangular button is the primary action. Greyed-out elements are disabled. The page scrolls vertically. Hover states signal interactivity. These conventions are so deep that violating them has immediate cost.

On iOS, navigation is typically a left-chevron back button in the top-left corner. Destructive actions are red. The bottom tab bar is global navigation. Cards and rows in a list are tappable when they have chevrons. Bottom sheets slide up.

On Android (Material Design), the floating action button is the primary flow initiator. Tabs at the top navigate within a section. Swipe-left-to-delete has long been a pattern in list items.

On desktop applications, menus live at the top. Double-click opens. Right-click gives a context menu. Scrollbars appear at right and bottom edges. Toolbar icons are clickable.

None of these are laws, but breaking them requires a specific reason and a compensating signifier. "It looked cleaner" is not a specific reason.

---

## The workflow (copy this)

This is a transferable process you can apply to any screen in any project.

**Step 1: List every interactive element.**
Go through the screen and list each element that the product intends for users to interact with: buttons, links, input fields, toggles, dropdown triggers, sortable headers, tappable rows, draggable items, swipeable cards, icon buttons, expandable sections. Be exhaustive. Include things that are interactive but easily missed.

**Step 2: List every visually prominent element.**
Separately, list every element on the screen that is visually salient — that draws the eye, has visual weight, has elevation or contrast or color that makes it stand out. Include non-interactive decorative elements if they have any interactive-looking quality.

**Step 3: For each interactive element, ask: does it look interactive?**
Check each element from your first list against the signifier vocabulary: Does it have elevation? Underline? Cursor change (simulated for touch)? A recognizable shape? A label? Sufficient contrast? Is it consistent with the rest of the product's interactive elements?

If yes: mark it **Correctly signified (CS)**.
If no, or only partially: mark it **Hidden affordance (HA)** and note what signifier is absent.

**Step 4: For each visually prominent element, ask: is it actually interactive?**
Take each element from your second list. Does the code respond to interaction? Can it be clicked, tapped, dragged?

If yes: it should already be marked CS from Step 3.
If no: mark it **False affordance (FA)** and note what signifier is misleading.

**Step 5: For each mismatch, propose a specific signifier change.**
Do not write "make it clearer." Write the specific change: "Remove the box shadow," "Add an underline on hover," "Change cursor to pointer," "Add a chevron to the right edge," "Reduce the border radius to match non-interactive cards," "Add a visible label below the icon."

**Step 6: Prioritize by severity and flow position.**
A false affordance on the main CTA is more important than a hidden affordance on a secondary settings option. Order your fixes by impact.

**Step 7: Verify each fix doesn't create a new mismatch.**
Adding elevation to a clickable card may make it look interactive — but check that no other non-interactive card nearby now looks identical. Signifier changes can create new false affordances elsewhere if applied in isolation.

---

## Produce the artifact

Your deliverable is a screen audit table. Here is the template:

```
# Affordance Audit — [Screen Name]
**Product:** [Product name]
**Screen:** [Which screen / flow step]
**Date:** [Date]
**Auditor:** [You]

---

## Summary
- Total elements audited: [N]
- Correctly signified: [N]
- False affordances: [N]
- Hidden affordances: [N]

---

## Element Table

| # | Element | Location on Screen | Affordance? (Y/N) | Signified? (Y/N/Partial) | Classification | Severity (P0–P3) | Proposed Fix |
|---|---------|-------------------|------------------|--------------------------|----------------|-----------------|--------------|
| 1 | "Get Started" card | Hero section, center | N | Y — has shadow, border radius, hover state | FA — False Affordance | P1 | Remove box shadow and hover state; or make the card actually route somewhere |
| 2 | Username text in profile header | Top-left | N | N | CS — Correctly non-signified static text | — | No change needed |
| 3 | Filter icon (funnel) | Top-right toolbar | Y | Partial — no label, no touch state visible | HA — Hidden Affordance | P2 | Add text label "Filter" below icon; ensure visible pressed state on touch |
| 4 | "Learn more" link | Pricing section | Y | Y — underline, blue | CS — Correctly signified | — | No change needed |
| 5 | Table row (sortable by column header) | Data table | Y | N — header looks like static label | HA — Hidden Affordance | P2 | Add sort chevron icon to header; change cursor to pointer on hover |
| 6 | Section header underline | Features section | N | Y — underlined like a link | FA — False Affordance | P1 | Remove underline; use font weight or size for visual hierarchy instead |
| ... | | | | | | | |

---

## Priority Fix List

### P0 — Blocks core task
[List any P0 items here]

### P1 — Causes frequent confusion in important flows
1. [Item 1 from table]
2. [Item 6 from table]

### P2 — Causes occasional confusion or strands capability
3. [Item 3]
5. [Item 5]

### P3 — Minor polish
[List any P3 items here]
```

Fill this table for one complete screen — not a component, not a mockup fragment, a real screen a real user would land on. The table is your evidence; the priority fix list is your recommendation.

---

## Pitfalls

**Pitfall 1: Hover-only signifiers on touchscreens.**
The tell: Your "does it look interactive?" check passes on desktop — the element changes on hover, the cursor shifts — but on a real phone there is no signal whatsoever that the element responds to touch.
Fix: Treat hover states as enhancement, not foundation. The resting state — before any interaction — must signal interactivity on its own, through shape, color, label, elevation, or size. Never rely on hover as the primary signifier.

**Pitfall 2: Flat design taken past the point of discoverability.**
The tell: The design is visually elegant and minimal — very low contrast, no shadows, no borders, no color differentiation between interactive and static elements. In usability testing, users read the entire screen without attempting any interaction because nothing looks actionable.
Fix: Restraint in decoration is a virtue; restraint in signaling is a defect. You can have a visually clean design that still clearly signals what is interactive. The two are not in conflict. A text button with an underline on hover, or a ghost button with a clear border and label, signals interactivity without being visually heavy. Flatten the decoration, not the signifiers.

**Pitfall 3: Over-signifying static elements.**
The tell: In an attempt to create visual hierarchy, non-interactive elements — section dividers, feature highlights, information cards — have been given shadows, border radii, color fills, or chevrons. Users click them. Nothing happens.
Fix: Audit decorative-use of interactive visual language. Box shadows are load-bearing in your signifier vocabulary — use them for interactive cards, not for visual grouping. Find different tools for hierarchy: type size, spacing, background color regions, ruled lines.

**Pitfall 4: Inconsistent signifiers within one product.**
The tell: Primary buttons are blue filled rectangles on the dashboard, ghost buttons with blue text on the settings page, and pill-shaped with an outline on the mobile views. Users cannot form a consistent mental model of "what does a primary action look like here."
Fix: Define your signifier conventions once — in a design system, in a component library, in a style guide, in a Figma component set — and enforce them everywhere. The same type of element must look the same across every context. Divergence should require a specific documented rationale, not a designer's moment-to-moment preference.

**Pitfall 5: Using a tooltip or label to paper over a missing signifier.**
The tell: An icon button that nobody could identify by sight has been given a tooltip on hover: "Sort by date." Designers call this a fix. It is a bandage. The tooltip is discoverable only via hover, invisible on touch, requires dwell time, and is not read by users in flow.
Fix: A label is better than a tooltip, but the right fix is to make the element recognizable through its signifiers — label it persistently, or use a more universal icon, or add supporting text beneath it. Use tooltips to supplement signifiers that are already clear, not to replace signifiers that are missing.

**Pitfall 6: Teaching the affordance with instructional copy instead of signifiers.**
The tell: Onboarding copy says "Swipe left on any item to see options." Empty state copy says "Tap the + to get started." The app's help documentation describes how to access features that a user should be able to discover through the interface.
Fix: Every sentence of instructional copy about how to access a feature is evidence of a missing or insufficient signifier. Treat each one as a bug report. What is the signifier that would make this copy unnecessary? Add that signifier. Some exceptions exist — truly novel gestures sometimes need a first-time hint — but keep that list short.

---

## Terms used

- **Affordance**: The set of possible actions an element supports, defined by the relationship between the element and the user. A button affords pressing. A text field affords text entry. Exists independently of whether it's visible.

- **Signifier**: A perceptible cue — visual, auditory, tactile — that advertises an affordance. Underlines signal links. Box shadows signal pressability. Cursor changes signal clickability. Signifiers can be accurate, misleading, or absent.

- **False affordance**: A mismatch where a signifier says "act here" but no corresponding affordance exists. The element looks interactive but is not. Produces dead clicks and erodes trust.

- **Hidden affordance**: A mismatch where an affordance exists — the element is genuinely interactive — but no signifier signals it. The capability is stranded, undiscoverable without guessing.

- **Perceived affordance**: On screens, since nothing is physically interactive, all affordances are perceived rather than physical. Signifiers carry the full burden of communicating what is possible.

- **Norman door**: A door whose physical design (typically its handle) communicates the wrong action — it invites pull when push is required, or vice versa. Coined by Don Norman as a canonical example of affordance-signifier mismatch. Generalizes to any designed thing whose appearance contradicts its function.

- **Convention (platform/product)**: Established patterns across a platform or within a product that users have learned to expect. Blue underlined text means link. The rounded rectangle means button. Conventions are the strongest available signifiers because users arrive with them pre-loaded. Breaking convention has a cost.

- **Cursor change**: On desktop, the pointer cursor shifting to a hand/finger icon when the user hovers over an interactive element. One of the clearest interactive signals on desktop; unavailable on touch.

- **Elevation**: The visual illusion of an element being raised above the page surface, typically produced by box shadows. A standard signifier of pressability and interactivity. Flat-design overreach strips elevation from interactive elements, removing this signal.

- **Touch target**: The tappable region of an element on a touch screen. Can be invisible (no visual representation) or clearly signaled (a large, distinctly styled tap zone). Inadequate or invisible touch targets create hidden affordances.

- **Dead click**: A user input — click or tap — that produces no perceptible response. Often the result of a false affordance (the element isn't interactive) or a hidden affordance on a nearby invisible target (the user missed the actual tap zone).

- **Microinteraction**: A small, contained interaction moment: a button tap, a toggle flip, a form submit. The full anatomy of a microinteraction — trigger, rules, feedback, loops — is the subject of Rung 4.

- **Progressive disclosure**: Revealing affordances and capabilities progressively as the user signals readiness or need, rather than showing everything at once. A tool for managing signifier density without hiding capability entirely.

---

## Going deeper

**Read:**
Don Norman's *The Design of Everyday Things* (revised edition) is the source text. Chapters 1 and 2 build the complete framework from which affordances and signifiers come. If you've never read it, read it. It's short, clear, and still entirely relevant.

Hoa Loranger and Jakob Nielsen's work on touch target sizes and mobile signifiers at Nielsen Norman Group gives specific, research-backed guidance on signifier requirements for touch interfaces — particularly on how hover-based desktop patterns fail on mobile.

**Practice:**
Do the audit from this lesson's artifact on three different screens of the same product — ideally your own. Compare the consistency of signifiers across screens. You will almost certainly find inconsistencies that don't feel like inconsistencies until you look at three screens side by side.

Then do the same audit on a competitor product. Notice what conventions they've adopted that you recognize immediately, and what choices they've made that required a beat of adjustment.

**Bridge to Rung 4:**
Now that elements look like they can be acted upon, you need to design what actually happens when the user acts. Rung 4 — The Anatomy of a Microinteraction — breaks this down: the **trigger** that initiates the interaction, the **rules** that determine the response, the **feedback** that communicates the result, and the **loops and modes** that handle repeated use and special states. Every correctly-signified element is an invitation; Rung 4 is what happens after the user accepts it.
