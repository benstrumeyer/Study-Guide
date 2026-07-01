# Design QA — Auditing Your Build Against the Mock

> **Design QA is to UI what a test suite is to logic**: a repeatable, structured pass that catches what the eye misses and produces an actionable list — not a vibe.

**Tier:** Advanced  ·  **Lesson handle:** A completed design-QA punch list (location, observed, expected, severity) covering spacing, type, color, alignment, interaction states, two or more breakpoints, and the accessibility floor — including at least two defects found in states or breakpoints the designer never mocked.

---

## Intuition

Imagine you are a structural engineer signing off on a building. The architect handed you blueprints. The contractor says it's done. You could walk through the lobby, nod at how clean it looks, and sign the certificate. Or you could pull out your plans, lay a ruler against every beam offset, compare every bolt pattern against the spec, and produce a punch list before you sign anything.

You would never do the first one. Not because you distrust the contractor — you might trust them completely — but because your eye is a terrible instrument for small deviations. A beam that is two centimeters off center does not look wrong from across the room. Neither does a 14px body type when the spec says 16px. Neither does a gap of 20px when the spacing scale uses 24px and 16px but never 20px. Neither does a border that is `#e2e2e2` when the neutral ramp calls for `#e5e5e5`. Each of these alone is imperceptible. Together they accumulate into a persistent sense that the UI is somehow off — that it doesn't feel like the design — without any viewer being able to name why.

That sensation has a name: **drift**. And drift is almost never the result of a single large mistake. It is almost always the aggregation of near-misses: values that are close but not spec-correct, states that were built by feel rather than spec, breakpoints that were tested once at a random width. The eye adapts. The brain pattern-matches. By the time you have been staring at the build for hours, you literally cannot see a 2px gap deviation because your brain has accepted the screen as the ground truth.

Design QA breaks the adaptation. It forces you to stop trusting your eye and start trusting the comparison. It replaces "does this look right?" — an unreliable question — with "does the measured value match the expected value?" — a question with a binary answer. That is the shift from a vibe check to a gate.

A unit test does not ask "does this function seem correct?" It runs the input, compares the output to the expected value, and either passes or fails. Design QA is the same discipline applied to visual output. You enumerate the dimensions you care about, you measure each one against the spec, and you record every deviation as a defect with a location, an observed value, an expected value, and a severity. When you have worked through all dimensions, you have a punch list. When the punch list is clear, the build passes.

The workflow is learnable. The discipline is the hard part. Most engineers skip it — not from laziness but from a belief that looking carefully is the same as auditing carefully. It is not. This lesson teaches the difference.

---

## What's actually happening

### The dimensions of a design QA pass

A full QA pass is not a single comparison. It is a walk through every dimension on which a build can diverge from its spec. Treating QA as one undifferentiated look at the screen is the single most common reason near-misses survive review.

**Spacing.** Every gap, padding, and margin has an expected value from the spacing scale. Deviations show up as elements sitting too close or too far apart, sections that feel compressed or airy relative to the rest of the screen, and cards or containers with padding that differs from their siblings. The most dangerous spacing defects are the ones that use a plausible-looking number — 20px instead of 24px, 6px instead of 8px. They don't read as wrong; they read as slightly off, and the brain forgives them on first pass.

**Type.** Font size, weight, line-height, letter-spacing, and color all need to match the type scale and the spec. A heading that is 18px instead of 20px won't look wrong at a glance; it will make the hierarchy feel slightly flat. A body that is set to `font-weight: 400` when the spec used a 450 (common in variable fonts) will look a little light. Line-height deviations make text feel cramped or loose in ways that read as a quality problem without a legible name.

**Color.** Both exact hex/rgb match and the semantic mapping need to be correct. A surface using `gray-100` when the spec used `gray-50` produces a slightly darker background that is nearly invisible on its own but violates the neutral ramp hierarchy. An accent that is `#0057D9` instead of `#0055CC` is a near-miss that will be visible when the build and the mock are compared side by side but invisible when looking at either alone. Semantic color misuse — using the danger color for an informational message — is a class error that carries meaning, not just pixels.

**Alignment.** Elements sharing a common edge or axis according to the spec must share it in the build. Misaligned labels, icons that sit one pixel off center, text baselines that don't align across adjacent columns — these are the alignment defects most commonly caused by adding padding in the wrong direction or using `align-items: center` in one place and `align-items: flex-start` in another.

**Interaction states.** This is where most audits fail, because it requires leaving the happy path. Every interactive control has states: default, hover, focus, active, disabled, loading, error, selected, and often more. The mock typically shows one or two of these. The rest need to be exercised and compared. A focus ring that is the wrong color or thickness. A hover that changes the wrong property. A disabled state that lacks the right opacity. An error state with the wrong border color. These are extremely common, frequently unreviewed, and visible to every keyboard user and every person who tabs through a form.

**Responsive breakpoints.** A mock is one frame. The layout lives at every viewport width. Testing only at the mock's width — or at whatever size your browser happens to be open — is one of the highest-frequency audit failures. A QA pass must include every defined breakpoint and at least a spot-check of intermediate widths where reflow can produce unexpected collisions, overflows, or wrapping.

**Motion and transitions.** If the spec defines transitions (duration, easing, which properties animate), those need to match. An element that pops instead of fades, or fades too slowly, or uses a linear easing where the spec called for ease-out, violates the spec on a dimension that is felt more than seen. This dimension is often skipped because it is harder to measure, but motion is part of the design.

**Accessibility floor.** Contrast ratios for text and interactive elements. Focus visibility — whether you can see where keyboard focus is at all times. Accessible names — whether every control announces itself correctly to assistive technology. Target sizes for interactive elements. These are part of the spec even when the spec document doesn't mention them explicitly, because they are legal and ethical obligations. A build that looks right but can't be navigated by keyboard is not done.

### Why near-misses aggregate into "not the design"

Here is the mechanism behind a phenomenon every engineer has experienced: you look at a build that is technically correct on every checked dimension, and it still feels wrong. The designer looks at it and says "something's off" but can't immediately name what.

The answer is almost always aggregated near-misses. The eye does not evaluate each property independently. It perceives the whole. When you have a spacing gap that is 20px instead of 24px, a type size that is 14px instead of 16px, and a border radius that is 6px instead of 8px, no single one of these is visible. But together they shift the entire visual register of the screen slightly. The scale of the design is microscopically compressed. The result feels smaller, cheaper, more cramped than the spec — not because any single element is wrong, but because the aggregate of small deviations has shifted the overall proportion system.

This is why a proper QA pass measures values rather than trusting the eye. When you instrument every dimension, you catch each near-miss independently. No individual near-miss seems alarming — "it's just 2px" — but when you see six of them on your punch list, you understand why the screen felt off.

### Overlay and pixel-diff techniques

The most precise comparison technique for spacing, alignment, and sizing is an overlay: take a screenshot of the build at a known resolution and at the exact same frame dimensions as the mock, and superimpose them. At full opacity this is useless — you just see one image. At 50% opacity you see both simultaneously, and misalignments, size differences, and position errors are immediately visible as ghost edges and doubled lines.

Tools that automate pixel-diffing take two images and produce a third that highlights per-pixel differences, often color-coded by magnitude. This is extremely effective for catching regressions between builds, or for comparing a pre-fix and post-fix screenshot against the mock.

Manual overlay can be done in any image editor that supports layers with adjustable opacity. A browser extension that loads an image over the current page at a set opacity is a simpler workflow for web builds. The technique is not precious — any method that puts the spec and the build in the same visual field at the same scale works.

Overlay is most useful for: spacing and gap deviations, alignment (shared edges), sizing, and type scale. It is less useful for color (use the color picker), interaction states (can't easily capture), and accessibility (use dedicated tooling).

### Writing defects that a junior can act on without a conversation

A defect that says "the spacing feels a bit off near the header" is not a defect — it is a feeling. It tells the implementer nothing actionable. They do not know which gap, how much it is off, or what it should be.

A defect that says "Card component, internal top padding — observed: 20px, expected: 24px (spacing-6 on the scale) — severity: medium" tells the implementer exactly where to go, what they will see when they measure it, what the correct value is, and how urgently to fix it. They can act on this alone, without asking for clarification, without a follow-up conversation.

Every defect on a punch list must have four fields:
- **Location**: where in the UI (component name, screen, state)
- **Observed**: what the build has right now, as a measured value
- **Expected**: what the spec says it should be, as a measured value
- **Severity**: how visible or impactful the deviation is

The observed and expected fields must be values, not feelings. "Too much space" is not a value. "28px, expected 24px" is a value. "Text looks dark" is not a value. "Color `#1a1a1a`, expected `#111111` per neutral-900 token" is a value.

### Severity ranking

Not all defects are equal. A punch list where every item is marked "critical" is useless — it tells the team that everything matters equally and forces them to make triage decisions that the QA pass should have already made. Severity is a tool for making the list triageable.

A practical four-tier severity system:

**Critical**: Visible to almost all users, contradicts the design intent directly, or affects functionality. A primary button with the wrong background color. A heading that is the wrong size such that the hierarchy inverts. A state that is completely unstyled.

**High**: Clearly noticeable to attentive users, especially on comparison. A gap that is off by 8px on the spacing scale. A border radius that is wrong and creates an inconsistency with sibling components. A hover state that doesn't match the spec.

**Medium**: Noticeable in side-by-side comparison but not obvious in isolation. A 2px spacing deviation. A line-height that is 1.4 where 1.5 was specified. A color near-miss of a few percentage points in lightness.

**Low**: Only visible in direct overlay comparison. A 1px alignment deviation. A letter-spacing that is off by a small amount. A transition that is 50ms off spec duration.

Critical items block shipping. High items should be fixed before launch. Medium items are the backlog that, collectively, is why the screen feels slightly off. Low items are noted but can slip to a later pass unless they are cheap to fix.

### Auditing someone else's build

The discipline is identical whether you built the screen or you're auditing a colleague's work. What changes is the interpersonal layer: defects on your own build go to your own backlog; defects on someone else's build go into a document they need to work from.

The writing standard is even more important here. Because you are handing the list to someone who was not in the room when you compared, every defect must be self-contained. Location must be precise enough that they can reproduce the measurement without your help. The observed/expected values must be specific enough that there is no argument about whether the defect exists.

Resist the urge to write defects in a way that implies the author was careless. "The padding is wrong here" reads as an accusation. "Card, internal top padding: observed 20px, expected 24px" reads as data. The first generates defensiveness. The second generates a fix.

### QA as discovery

A thorough design-QA pass almost always surfaces gaps in the spec itself. You go to check the error state and discover the designer never mocked an error state. You try to audit the layout at a narrow breakpoint and realize the spec only shows the wide layout. You look for the transition spec and find there isn't one.

These are not defects in the build. They are gaps in the spec. But they show up during QA, and they need to be recorded differently — not as "observed vs. expected" defects, but as "unmocked state: no spec exists for this." The response to a spec gap is not to guess — it is to flag it, and potentially to escalate to a design conversation.

This is the bridge to Rung 8. QA is the place where you discover that the spec is incomplete, contradictory, or more expensive than necessary. Rung 8 is about what to do with that information: how to distinguish a deliberate design decision from an oversight, how to raise the conversation, and how to propose a cheaper path that preserves the intent.

### The re-pass

One pass is not enough. After defects are fixed, you run the pass again. This sounds obvious, but it is commonly skipped — fixes get made and the build is declared done without confirming the fixes landed correctly and didn't introduce regressions on adjacent details.

The re-pass does not need to be as thorough as the initial pass. Focus on the fixed items and the area immediately around them. A spacing fix in a card might change the card's height, which might misalign something in the containing grid. The re-pass catches that.

---

## The workflow (copy this)

**Step 1: Set up the comparison environment.**
Open the build and the spec side by side at the same frame width as the mock. If you have an overlay tool, position it now. If you're diffing screenshots, prepare the screenshot setup (known browser zoom level, known viewport width, retina/non-retina consistent). Document the setup: which viewport width, which browser, which tool. This makes the re-pass reproducible.

**Step 2: Collect the expected values before you look at the build.**
Open the spec file (Figma dev mode, redline, or token file). List the design-token values, type scale, spacing scale, and color palette. Write these down or keep them visible. You want to compare build to spec, not spec to build — which sounds like the same thing but isn't. If you look at the build first, you'll anchor on what you see and rationalize deviations. Look at the spec first. Know what you're looking for.

**Step 3: Walk the spacing dimension.**
Measure every significant gap, padding, and margin in the build. Use your browser's computed styles or a measurement overlay. Compare each to the spacing scale. Record every deviation: location, observed, expected, severity.

**Step 4: Walk the type dimension.**
For each text element, check: font family, size, weight, line-height, letter-spacing, and color. These are available in computed styles. Compare to the type scale. Record deviations.

**Step 5: Walk the color dimension.**
Use a color picker to sample the actual rendered color of surfaces, text, borders, and icons. Compare to the token values or exact hex values in the spec. Near-misses that would not be visible to the eye often show up as 5-10 point differences in lightness when sampled.

**Step 6: Walk the alignment dimension.**
Check that elements sharing a common edge or axis in the spec share one in the build. Use the overlay technique or the browser's layout inspector. Focus on: text baselines, icon-to-label alignment, the left edge of stacked elements, grid column alignment.

**Step 7: Exercise every interaction state.**
For every interactive element on the screen: default, hover (mouse over), focus (tab to it), active (press it), disabled (if applicable), error (if applicable), loading (if applicable). Compare each state to its spec. If there is no spec for a state, record it as an unmocked state gap, not a build defect.

**Step 8: Test at every defined breakpoint.**
Resize the browser to each breakpoint. Check layout reflow: does the layout shift correctly? Do any elements overflow, collide, or disappear? Does text wrap at the expected width? Record layout defects at each breakpoint separately; a defect at one breakpoint is not the same defect as at another.

**Step 9: Check motion and transitions.**
Trigger any animated transitions. Compare duration, easing, and which properties animate to the spec. If the spec doesn't define these, note them as unmocked gaps.

**Step 10: Run the accessibility floor.**
Check contrast ratios for text elements (at least body text and any low-contrast secondary text). Tab through the UI and verify focus is visible at every stop. Activate each interactive control with keyboard. Inspect accessible names with a screen reader or with your browser's accessibility panel. Record failures.

**Step 11: Compile and rank the punch list.**
Gather all recorded defects. Assign or verify severity for each. Sort by severity descending (critical first). For unmocked state gaps, list them separately below the punch list as "Spec gaps requiring design input."

**Step 12: Fix, then re-pass.**
Hand the punch list to the implementer (or fix items yourself). After fixes, run the re-pass: confirm each fixed item is now correct, and check the immediate surrounding area for regressions. Update the punch list status.

---

## Produce the artifact

The punch list template. Copy this, fill in one row per defect.

```markdown
# Design QA Punch List
**Screen / Feature:** [Name]
**Build URL / Branch:** [Link or branch name]
**Spec:** [Figma link or redline reference]
**QA Date:** [Date]
**Viewport(s) tested:** [e.g., 1440px, 768px, 375px]
**QA by:** [Name]

---

## Defects

| # | Location | Dimension | Observed | Expected | Severity | Status |
|---|----------|-----------|----------|----------|----------|--------|
| 1 | Card component — internal top padding | Spacing | 20px | 24px (spacing-6) | Medium | Open |
| 2 | Page heading H1 | Type size | 32px | 36px | High | Open |
| 3 | Primary button background, hover state | Color | #0057D9 | #0055CC (brand-600) | High | Open |
| 4 | Form label — left edge vs. input left edge | Alignment | 1px offset | Flush (shared left edge) | Low | Open |
| 5 | Text input, focus state | Interaction state | No visible focus ring | 2px ring, brand-600 | Critical | Open |
| 6 | Layout at 768px breakpoint | Responsive | Two-column layout persists | Single column below 800px | Critical | Open |
| 7 | Success toast, body text | Contrast | Passes (checked) | — | — | Pass |

---

## Spec Gaps (unmocked states / breakpoints requiring design input)

| # | Gap Description | Blocking? |
|---|-----------------|-----------|
| 1 | Empty state for the data table — no mock exists | Yes — blocks this screen |
| 2 | Loading state for the submit button — no spec | Medium — need guidance |
| 3 | Layout behavior at 320px (very narrow) — not specced | Low — rare viewport |

---

## Re-pass

**Re-pass Date:** [Date]
**Items verified fixed:** [List]
**New regressions found:** [List or "None"]
**QA status:** [ ] Pass / [ ] Fail — [N] items remain open
```

Fill every row before calling the build done. The spec-gaps section is not a place to hide defects — it is a formal record of places where the spec did not give you enough to audit against, which feeds directly into the design conversation in Rung 8.

---

## Pitfalls

**Pitfall 1: Eyeballing instead of measuring.**
The tell: your QA notes say things like "spacing looks a bit tight" or "the color seems slightly off" with no measured values.
Fix: For every dimension, extract the actual computed value from the browser's inspector or a color picker. "Looks tight" is not a defect. "Gap is 12px, expected 16px" is a defect.

**Pitfall 2: Only auditing the mocked state at the mocked width.**
The tell: your punch list has zero entries for interaction states, and zero entries for any breakpoint other than the one in the mock.
Fix: Make Step 7 (interaction states) and Step 8 (breakpoints) mandatory parts of every pass, not optional. A screen that looks right in the default state at 1440px but is broken on keyboard focus and collapsed at 768px is not done.

**Pitfall 3: Vibe defects with no expected value.**
The tell: defects written as "the hierarchy feels off" or "the card doesn't look right."
Fix: Every defect must have an observed value and an expected value. If you cannot write an expected value, you do not yet understand the defect well enough to record it. Keep looking until you can name what the correct value is.

**Pitfall 4: No severity triage — everything marked the same.**
The tell: a punch list where every defect is "high" or where the severity column is blank.
Fix: Apply the four-tier system (critical / high / medium / low) to every item. The punch list's value is that it makes triage decisions for the team. A flat list forces those decisions to be made ad hoc, and the near-misses that constitute drift get deprioritized in favor of anything that reads as urgent.

**Pitfall 5: Declaring done without a re-pass.**
The tell: fixes are marked "done" in a ticket without any confirmation that the fix landed correctly and didn't introduce regressions.
Fix: Run at least a targeted re-pass covering every fixed item and the surrounding area. Fixes regularly introduce new deviations — a padding change affects a sibling's spacing, a color token swap affects a state that wasn't in the original punch list.

**Pitfall 6: Skipping the accessibility dimension.**
The tell: the punch list covers spacing, type, color, and states, but has no accessibility entries — not even "checked" or "not checked."
Fix: The accessibility floor is not optional. Add a mandatory accessibility section to every punch list, covering at minimum: contrast ratios for body text, focus visibility at every interactive element, and keyboard operability of every action. If you checked them and they passed, record "Pass" explicitly. A blank section means it wasn't checked.

---

## Terms used

- **Design QA** — a repeatable pass comparing a build to its spec across every visual and behavioral dimension to find and record defects as actionable items.

- **Punch list** — the ranked, actionable output of a design-QA pass: a table of defects with location, observed value, expected value, and severity.

- **Drift** — the accumulated divergence of a build from its spec, typically composed of many small near-misses rather than one large error.

- **Near-miss** — a value that is close but not equal to the spec (15px where 16px was specified; `#e2e2e2` where `#e5e5e5` was specified). Individually imperceptible; collectively they shift the visual register of the entire screen.

- **Overlay / pixel diff** — a comparison technique that superimposes a screenshot of the build over the mock image (or diffs them pixel by pixel) to reveal spacing, alignment, and sizing deviations invisible to the eye alone.

- **Severity** — the ranking of a defect by how visible or impactful it is, used to make the punch list triageable. Common tiers: critical, high, medium, low.

- **Regression** — a detail that was correct at some prior point and has broken again after a subsequent change; the re-pass catches these.

- **Breakpoint** — a viewport width at which the layout changes to a different arrangement; QA must be run at every defined breakpoint, not only at the mock's width.

- **Interaction state** — a visual and behavioral condition of a control (hover, focus, active, disabled, error, loading, selected) that must be individually compared to the spec; most mocks show only the default state.

- **Spec / mock** — the design artifact (Figma frame, redline, PDF) that defines what to build; a static frame is one snapshot of it, not the complete spec.

- **Spec gap** — a state, breakpoint, or case for which the spec provides no design; a spec gap is not a build defect but a signal that a design decision is needed.

- **Accessibility floor** — the minimum accessibility requirements a build must meet: contrast ratios, focus visibility, keyboard operability, and accessible names.

- **Contrast ratio** — the measured luminance difference between a text color and its background, checked against WCAG thresholds to ensure readability for users with low vision.

- **Focus visibility** — the visual indicator showing which element currently has keyboard focus; must be clearly visible at every interactive element.

- **Type scale** — the limited set of font sizes (and associated weights, line-heights) used throughout the design; deviations make type hierarchy feel inconsistent.

- **Spacing scale** — the limited, defined set of allowed gap and padding values drawn from a base unit; off-scale values (magic numbers) are a common source of near-miss drift.

- **Neutral ramp** — the family of grays used for text, borders, and backgrounds; near-miss color deviations within the ramp are common and easy to miss without a color picker.

- **Semantic color** — a color tied to a meaning (danger, success, warning, info) rather than a surface; semantic color misuse is a class of defect that carries communication error, not just pixel error.

- **WCAG** — the Web Content Accessibility Guidelines; the standard that defines contrast ratio thresholds and other accessibility requirements the accessibility floor is accountable to.

---

## Going deeper

**Read:** Revisit the spec for the screen you just audited. Look at your list of spec gaps — the unmocked states and breakpoints. These are not just missing design; they are design decisions that need to be made before the screen ships. Some will have obvious correct answers; some will require a conversation.

**Practice:** Run a full QA pass on a real build — something you built recently or something in your codebase that has a spec. Use the punch-list template. Force yourself to fill in measured observed/expected values for every entry. Then look at your spec-gaps section and estimate how much design work is implied by those gaps.

**Bridge to Rung 8:** The spec-gaps section of your punch list is the entry point to the next rung. Rung 8 is about what to do with the information QA surfaces: how to distinguish a deliberate design decision from something the designer simply didn't consider, how to raise the gap without sounding like an obstacle, how to propose cheaper alternatives that preserve the intent, and when it is right to push back on a spec element versus implementing it exactly as drawn. QA tells you where the spec is incomplete or expensive. Rung 8 teaches you what to do next.
