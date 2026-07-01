# L01 — Reading the Screen Like a Designer

> **The first move in design literacy is naming what you see**: convert the vague feeling that something is off into a specific, fixable property — alignment, spacing rhythm, hierarchy, grouping, contrast.

**Tier:** Beginner  ·  **Lesson handle:** Critique three screens (one admired, one ugly, one of yours) with five concrete bullets each, using only named properties — no "feels cleaner."

---

## Intuition

Imagine two code reviewers sitting side by side, both looking at the same pull request.

The first reviewer says: "I don't know, something feels off about this. It's hard to read. It just doesn't seem right." They wave their hand vaguely at the screen. Their feedback sits in the air and evaporates. Nobody knows what to fix, least of all the author.

The second reviewer says: "The function is doing three distinct things — parsing, transforming, and writing — and there's no separation of concerns. The variable names in the inner loop are single letters, so the intent is invisible. And this block at line 47 is duplicated verbatim at line 112." Concrete, named, specific. You could fix each item independently. You could put them in a ticket. You could close them one at a time and verify each fix.

Design works exactly the same way. Every designer who has trained their eye is running a version of the second review. When a designer looks at a screen, they are not channeling some mystical gift. They are running a short, learnable checklist of named visual properties — and the moment they can name a defect, they are most of the way to knowing how to fix it.

Engineers are trained to find this frustrating before they are trained to find it useful. You have spent years developing precise vocabulary for code: coupling, cohesion, mutation, side effects, invariants. You can point at a piece of code and say exactly what is wrong with it, why it is wrong, and what a better version would look like. Design feels different because it seems to live in the gut instead of in the head. "It just feels cleaner." "I can't put my finger on it." "The other one looks more professional, somehow."

That vagueness is not an inherent property of design. It is a vocabulary gap. A trained designer looking at the same two screens is saying things like: "The second one has consistent 8px gaps where the first one has four different gap sizes. The heading weight on the first doesn't separate it from the body text — they're both regular weight, so my eye doesn't know where to land. The primary action button on the first blends into the background because the contrast ratio is too low." Every single one of those observations is learnable. None of them requires artistic talent. All of them are just names for things you can actually see once you know what to look for.

This lesson gives you that vocabulary. It is five words and what they mean, and once you have them, you will never look at a screen the same way again. You will stop feeling vague discomfort and start seeing specific, fixable bugs. That shift — from felt discomfort to named defect — is the most important move in this entire guide.

---

## What's actually happening

There are five properties that account for the overwhelming majority of visual quality problems on any screen. This is not a complete theory of design — it is the minimum vocabulary you need to be useful. Master these five and you can critique anything.

### Alignment

Alignment is whether elements share a common edge or a common axis.

Pick any element on a screen — a heading, a button, a card, an icon — and draw an invisible line along its left edge. Now look at every other element near it. Do other elements share that invisible line? Do their left edges line up? If they do, the screen feels organized and intentional. If they don't — if every element is nudged a few pixels in a different direction — the screen feels chaotic, even if you can't immediately say why.

The reason is not aesthetic. It is perceptual. The human visual system is extremely sensitive to alignment. We detect shared edges instantly and without effort. When elements share edges, we perceive them as belonging to an intentional system. When they don't, we perceive sloppiness, even when the gaps are tiny. A mismatch of three pixels is enough. A label that starts at 14px from the left while the paragraph below it starts at 16px reads as a mistake, not a choice.

Alignment operates on a spectrum, not a binary. At one end, every single element shares edges with a coherent underlying grid, and the screen feels like it was built by someone who knew what they were doing. At the other end, every element is floating independently, and the screen looks like a ransom note. Most struggling screens sit somewhere in the middle: a few elements are well-aligned, then one element is nudged off by a few pixels because a developer eyeballed it or a designer forgot to snap to the grid. That near-miss is often more jarring than if nothing were aligned at all, because it says "someone tried, then stopped."

Ragged near-misses are the most common alignment defect. Not obvious chaos — almost-right that your eye catches as wrong without knowing why. The tooltip that starts two pixels to the right of the icon it annotates. The icon that is vertically centered but by eye rather than by midpoint. The sidebar that almost lines up with the content area but has a two-pixel drift because of a forgotten border.

When you scan for alignment, you are looking for shared edges and suspicious gaps. You are asking: if I drew invisible lines through these elements, would they converge on a coherent small set of axes? Or are there eight different left-edge positions?

### Spacing rhythm

Spacing rhythm is the reuse of a small number of gaps.

Look at the white space on any screen — the gaps between cards, the padding inside buttons, the margins above headings, the distance between a label and its input. Measure them. Are you seeing the same values repeat? Or is every gap a unique number pulled from the air?

A screen with spacing rhythm uses something like: 4px, 8px, 16px, 24px, 32px, 48px. Not every pixel value appears, but the ones that do are clearly from the same family — multiples of a base unit. When you see that pattern, the spacing feels considered and intentional. It has the visual quality of music that stays in key: individual notes vary, but they all come from the same scale.

A screen without spacing rhythm uses 7px here, 13px there, 22px somewhere else, 9px for something else. There is no pattern. Every gap is local, ad-hoc, typed in during implementation because it seemed about right at the time. The designer's eye finds these gaps jarring even before consciously measuring them. What is being detected is the absence of a pattern — the visual analog of a melody that keeps landing on the wrong note by a half-step.

The key insight is that the problem is not any individual gap. A 13px gap is not inherently wrong. The problem is inconsistency — the fact that 13 is surrounded by 7 and 22 and 9, and none of those values share a relationship. The screen contains decisions, but no system.

Spacing rhythm is also a spectrum. Perfectly rhythmic spacing uses every gap from a well-defined scale and never a pixel off it. Completely unrhythmic spacing treats every gap as a fresh decision. Most real screens fall somewhere between — the main structural gaps follow the system, but inline elements have been nudged around until they look about right, accumulating small off-scale values everywhere. Those magic numbers — the 13px, the 11px, the 7px — are the tell.

When you scan for spacing rhythm, you are asking: can I identify a pattern in these gaps? Is the same value (or small set of values) appearing repeatedly? Or is every gap different?

### Visual hierarchy

Visual hierarchy is the ordering of importance that the eye perceives.

When you look at a screen for the first time, your eye does not travel randomly. It lands somewhere specific, then moves to somewhere else, following a path dictated by the relative visual weight of elements. That path — the sequence in which you register things — is the hierarchy. In a well-designed screen, the hierarchy matches the content's actual importance. The most important element draws the eye first. The secondary content is clearly secondary. The supporting details recede.

Hierarchy is created by four levers: size, weight, color, and position. A larger element draws the eye over a smaller one. A heavier typeface (bold vs. regular) draws the eye over a lighter one. A high-contrast element draws the eye over a low-contrast one. An element at the top or center of a layout draws the eye before one in a corner. When those levers are applied with intention — the primary heading is large and heavy, the secondary text is smaller and lighter, the metadata is small and gray and tucked below — the hierarchy reads clearly. You know where to look first without being told.

When those levers are not applied with intention, the hierarchy is either flat or chaotic. A flat hierarchy gives every element roughly the same visual weight, so nothing stands out and the eye does not know where to go. This is the most common defect in developer-built screens: everything is the same size, the same regular weight, the same color, and the same positional importance. The screen looks like a wall of equal text. A chaotic hierarchy has too many elements competing at the same level — multiple things screaming for attention simultaneously, so the eye bounces around without settling.

Hierarchy is a spectrum from perfectly clear (one obvious entry point, a clear reading order from primary to secondary to tertiary) to completely flat (no guidance, eye wanders) to actively misleading (the wrong element is emphasized). Most struggling screens have flat hierarchy — they show you things without telling you which things matter.

The test for hierarchy is simple: cover the screen and then uncover it, giving yourself one second to look at it. Where did your eye go? Was that where it should have gone, given the content? If your eye landed on the company logo instead of the primary call-to-action, the hierarchy is wrong. If your eye landed in the middle of a dense paragraph instead of the page heading, the size and weight signals are not doing their job.

### Proximity and grouping

Proximity is the principle that related elements are placed close together and unrelated elements are placed farther apart.

This is one of the oldest principles in visual perception, part of a family of observations about how humans parse visual fields that coalesced in early twentieth-century psychology under the name Gestalt. The specific insight is that closeness implies relationship. When two things are near each other, we automatically read them as belonging together. When two things are separated by space, we automatically read them as belonging to different groups. Screens that honor this principle do not require labels or lines or boxes to show you which elements go together — the structure reads from the spacing alone.

A label that sits ten pixels above its input reads as paired with that input. A label that sits two pixels above its input and eighteen pixels below the previous field reads as closer to the field above than the field below — the grouping is wrong. A heading with twelve pixels above it and four pixels below it is clearly the heading for the content below it. A heading with equal spacing above and below it is floating ambiguously, and you have to read it to know what it belongs to.

The practical consequence for screens is that cards, sections, form groups, and list items should all use tight internal spacing (elements inside the group are close) and generous external spacing (the group is separated from neighboring groups). When developers build screens, they often apply consistent padding everywhere — same gap between everything — which erases the grouping signal. Everything reads as equally related to everything else. The structure collapses.

Like all the other properties, proximity is a spectrum. At one end, the spacing perfectly encodes the content's structure — you can read the hierarchy of groups without any labels. At the other end, the spacing is random, grouping is invisible, and you have to read every word to understand the layout. Most struggling screens fall somewhere between: the major groups are spaced apart, but within each group, elements are inconsistently spaced so the internal structure is ambiguous.

When you scan for proximity, you are asking: does the spacing tell me which elements belong together? Are things that are related closer to each other than to things they don't belong with? Are there any pairs that should read as grouped but are spaced as if they're independent?

### Contrast

Contrast is the difference between elements, in either luminance (the light-to-dark relationship between text and background) or visual weight (the difference between emphasized and de-emphasized elements).

Luminance contrast is the more technical of the two: it determines whether text is readable. The standard measure is a ratio — how much brighter is the lighter element than the darker one? Text with insufficient luminance contrast against its background is hard to read, especially in non-ideal conditions (bright sunlight, low screen brightness, aging eyes, color deficiency). This matters for accessibility in ways that become important by Rung 6, but even at Rung 1, you can eyeball the rough cases: light gray text on a white background is often a problem. Black text on white is never a problem.

But contrast for the purposes of this lesson is broader than the accessibility measure. Contrast is also the degree to which emphasized elements stand out from de-emphasized ones. A call-to-action button on a screen should contrast with everything around it — it should be the most visually distinct element on the screen, because it is the thing you most want someone to interact with. If the button is the same color as adjacent content, or if the color is low-saturation and pale, it disappears. The user's eye slides past it.

The contrast dimension ties directly to hierarchy. High contrast drives attention. Low contrast de-emphasizes. A well-designed screen uses high contrast for primary actions and primary content, and low contrast (often gray, small, or light text) for secondary information. The contrast gradient across the screen reinforces the hierarchy.

Contrast is also a spectrum. A screen with strong contrast in the right places is easy to scan and use. A screen with uniformly high contrast is visually exhausting — everything is shouting. A screen with uniformly low contrast is hard to use — nothing stands out. Most struggling screens suffer from the second or third failure: everything is full black on white (uniformly high, no gradient) or the designer has been too conservative with color and everything looks pale and washed out (uniformly low, nothing emphasizes).

When you scan for contrast, you are asking: can I read this easily? Does the visual emphasis match the content's importance? Are primary actions distinguishable from secondary content?

---

### Why naming the defect is most of the fix

Here is something that sounds surprising until you think about it: the hardest part of fixing a visual defect is usually not the fix itself. It is knowing what to fix.

The fix for an alignment problem is often one CSS change. The fix for bad spacing rhythm is often a global search-and-replace of off-scale values with the nearest on-scale value. The fix for flat hierarchy is often bumping a font-weight from 400 to 600 and adjusting a color from full black to a slightly lighter gray. These are not complicated changes. But you cannot make them if you do not know what the defect is. "Feels off" does not tell you which CSS property to change. "The hierarchy is flat because the heading weight is the same as the body weight" tells you exactly which CSS property to change.

Engineers specifically benefit from this vocabulary because it converts a subjective gut feeling into a debuggable property. You already know how to debug. You already know how to look at a symptom, trace it to a root cause, and apply a targeted fix. What you have been missing is the domain vocabulary to name the symptoms. Once you have that vocabulary, the same debugging skill you use on code applies directly.

The other reason naming matters: it makes design discussions productive. "This feels wrong" is a conversation that goes nowhere. "The button's contrast ratio looks too low — it's blending with the background" is a conversation that can be resolved in thirty seconds, either by fixing it or by the designer explaining why it is intentional. Named properties create traction.

---

## The workflow (copy this)

When you sit down to critique a screen — whether it is someone else's design, a production screen you are auditing, or your own implementation — run through the following sequence. The order matters slightly: hierarchy first, because it sets the frame; alignment and rhythm are mechanical scans; grouping and contrast fill in the rest.

**Step 1: Find what the eye lands on first.**
Look at the screen for two seconds without reading anything. Where did your eye go? Was that the right place? If the screen has a primary goal — a call to action, a primary heading, a key piece of information — did your eye go there? If not, the hierarchy is failing. Note which element drew your eye and why (it is probably larger, heavier, or higher contrast than it should be relative to the content's actual importance).

**Step 2: Trace the reading order.**
Now read the screen in the order your eye naturally travels. Does that order match the content's logical importance? Primary → secondary → supporting? If the eye bounces around or gets stuck, note where and why. Is there a competing element that has the same visual weight as the primary? Is there a gap in the weight gradient that breaks the flow?

**Step 3: Scan all edges for alignment.**
Pick the left edges of text elements first. Do they share a common left edge, or are there several different left positions? Pick the tops and bottoms of adjacent elements. Do sibling elements share a baseline or a top edge? Look for near-misses — elements that are almost aligned but slightly off. Note every unshared edge you find.

**Step 4: Scan all gaps for rhythm.**
Look at every white space on the screen — padding, margin, gap between elements — and ask whether you can identify a pattern. Are the same values repeating? If you were to measure them, would they fall on a coherent scale? Note any gaps that look arbitrary, different from their neighbors for no apparent structural reason. These are the magic numbers.

**Step 5: Check groupings by asking "what belongs with what?"**
For every element on the screen, identify what it logically belongs with. Then check: is it spatially closer to those related elements than to unrelated ones? Pay special attention to labels and their inputs, headings and their content sections, and action buttons and the things they act on. Note any pair that is logically related but spatially ambiguous.

**Step 6: Check contrast for readability and emphasis.**
Scan for any text that is hard to read against its background — low-luminance contrast. Then scan for emphasis: do the primary actions and primary content have higher visual weight (darker, bolder, larger, or more saturated) than secondary and tertiary content? Note anything that should be prominent but is blending in, and anything that is visually loud but should be quiet.

**Step 7: Write it up as named properties.**
For each defect you found, write one bullet that names the property, identifies the specific element, and describes the specific observation. Not "the spacing feels weird." "The gap between the card's image and its title varies between three different values — approximately 8px, 12px, and 16px — with no apparent reason for the variation. Likely spacing rhythm: magic numbers instead of a consistent scale."

---

## Produce the artifact

The lesson handle is a critique document: three screens, five bullets each, using only named properties. Use the following template for each screen.

```
---
## Critique: [Screen Name / URL / description]
**Date:** [today]
**Source:** [admired / ugly / mine]

### Alignment
- [specific element + specific observation about shared or unshared edges]

### Spacing rhythm
- [specific gap + observation about whether it matches a visible pattern, or names a magic number]

### Visual hierarchy
- [which element the eye lands on first + whether that is correct + why the hierarchy works or fails]

### Proximity / grouping
- [specific pair or group + whether spatial proximity encodes their relationship correctly]

### Contrast
- [specific element + readability observation or emphasis observation]

### Overall verdict (one sentence)
[The single most important named defect, and what fixing it would change.]
---
```

Rules for filling this in:

1. Every bullet must name a property (alignment, spacing rhythm, hierarchy, proximity, contrast) either explicitly or by describing the defect in terms of that property.
2. Every bullet must reference a specific element or pair of elements on the screen. Not "the buttons." "The primary submit button in the lower-right of the checkout form."
3. No vague adjectives. "Clean," "polished," "professional," "messy" are banned. If you want to say a screen looks professional, say which named properties it executes well and why those contribute to the perception of quality.
4. The "admired" screen should have bullets that identify what it does right, in named terms. Positive critique using the same vocabulary.
5. The "ugly" screen should identify what it does wrong in named terms, without aesthetic judgments.
6. The "mine" critique should be the hardest one — your own work, held to the same standard.

Do this exercise with three real screens. Take screenshots if needed. Measure things if you are unsure. The goal is to produce fifteen named observations that could each become a ticket or a design fix.

---

## Pitfalls

**Pitfall 1: Vague vocabulary — "It just feels cleaner"**
The tell: Your critique bullet uses words like "clean," "polished," "modern," "messy," "cluttered," or "busy" without connecting them to a named property.
Fix: Ask yourself what specifically makes it feel clean. Is it that the alignment is consistent? That the spacing follows a visible pattern? That there is strong hierarchy so the eye knows where to go? Translate the adjective into the property. "Feels clean because all text aligns to a single left axis and the spacing follows a clear 8/16/32 scale" is a critique. "Feels clean" is a starting point, not a finish line.

**Pitfall 2: Critiquing aesthetics instead of structure**
The tell: Your bullets are about color choices you personally dislike, font choices that are not to your taste, or an overall style that doesn't match your preferences — rather than structural defects in alignment, rhythm, hierarchy, grouping, or contrast.
Fix: Separate structural defects from aesthetic preferences. A screen can use a color palette you find ugly but execute perfect alignment, rhythm, and hierarchy. Those are different things. This lesson's vocabulary is structural. "I would have chosen a different blue" is an aesthetic opinion. "The blue button has low contrast against the light-blue card background, so the call to action is not visually distinct" is a structural defect. Focus on the structural.

**Pitfall 3: Fixing symptoms, not the property**
The tell: You identify that something looks wrong and fix the specific pixel value, but the same type of problem reappears elsewhere because you haven't addressed the underlying property.
Fix: When you find a spacing defect, don't just fix that one gap. Ask whether the problem is systematic — are there other places on the screen where the same property is failing? A single magic number is a symptom. The absence of a spacing scale is the root cause. Name the property, then audit the whole screen for that property, not just the specific instance that first caught your eye.

**Pitfall 4: Only critiquing others' work, never your own**
The tell: You have strong opinions about other people's screens but you have never run this checklist on your own implementations.
Fix: The "mine" screen in the artifact is mandatory for a reason. It is psychologically harder to critique your own work because you remember the decisions that went into it and you are attached to the outcome. But that is exactly why it is more valuable. Make it a habit: before shipping any screen you have built, run the five-property checklist on it, in writing. The checklist bypasses the attachment because it is asking specific named questions, not "is this good?"

**Pitfall 5: Confusing "different from what I'd do" with "wrong"**
The tell: You mark something as a defect because you would have made a different design choice, but you cannot point to a specific failure in alignment, rhythm, hierarchy, grouping, or contrast.
Fix: "I would have centered the heading" is not a defect. "The heading's left alignment creates a ragged edge against the centered hero image above it, breaking the alignment structure" is a defect — and it might be intentional. Many design choices that look strange are deliberate. Your job at this rung is not to redesign the screen to your preferences. It is to identify structural failures using named properties. If you cannot connect an observation to a named property, it is probably an aesthetic preference, not a defect.

**Pitfall 6: Treating the critique as a complete design review**
The tell: Your critiques at Rung 1 are trying to cover responsive behavior, accessibility, component state coverage, and interaction patterns.
Fix: This rung covers one skill: naming visual defects in static screens using five properties. That is it. The other dimensions are real and matter — they get their own rungs (accessibility at Rung 6, responsive behavior at Rung 4, design QA at Rung 7). Keep the scope here focused. Five named observations per screen, using the five properties. Don't stretch to cover things you haven't learned the vocabulary for yet.

---

## Terms used

- **Alignment** — Whether elements share common edges or a common axis. Ragged near-misses — elements that are almost but not quite aligned — read as sloppy even when the pixel difference is small.

- **Spacing rhythm** — The reuse of a small, defined set of gap sizes so that spacing feels intentional rather than arbitrary. A screen with good spacing rhythm uses the same few values throughout; a screen without it has a different measurement at every gap.

- **Visual hierarchy** — The ordering of importance that the eye perceives, created by relative size, weight, color, and position. Hierarchy tells you where to look first. A flat hierarchy gives every element equal weight; a clear hierarchy guides the eye through content in order of importance.

- **Proximity / grouping** — The principle that related elements are placed close together and unrelated elements are placed farther apart, so the content's structure reads from the spatial layout alone (a Gestalt principle).

- **Contrast** — The difference between elements. Luminance contrast is the light-dark difference between text and background that determines readability. Emphasis contrast is the visual weight difference between primary and secondary elements that drives where attention goes.

- **Scanning** — The way the eye travels across a screen in the first seconds of looking, before deliberate reading. Good hierarchy and grouping guide the scan path toward the most important content.

- **Magic number** — An unexplained, off-scale hardcoded value (a stray 13px gap, a random 7px padding) that signals ad-hoc layout rather than a systematic spacing decision.

- **Gestalt** — A family of perceptual principles describing how humans automatically group and organize visual information. Proximity is one Gestalt principle; others include similarity, continuity, and closure.

- **Near-miss** — A value that is close to but not equal to what a system would prescribe. A 15px gap where 16px is the intended value, or an element that is almost aligned to a shared edge but off by two pixels. Near-misses are often more jarring than obvious departures because they signal an attempt that fell short.

---

## Going deeper

**Read:**
- *Refactoring UI* by Adam Wathan and Steve Schoger is the single best source for engineers learning design vocabulary. It teaches the same properties this lesson covers — hierarchy, spacing, contrast — through before-and-after examples that make the named defects immediately visible. Work through the first several chapters alongside this lesson.
- The Wikipedia article on Gestalt psychology gives a solid grounding in proximity and the related principles (similarity, continuity, closure). You don't need a deep academic read — an overview that names the principles and shows the classic diagrams is enough.

**Practice:**
- Run the critique template on three screens per week for a month. The compounding effect is significant: by week four, you will catch things in week one's critiques that you missed originally, which shows you how fast the vocabulary becomes automatic.
- Use a browser extension or design tool to measure gaps and font sizes on admired screens. Seeing the actual pixel values confirms that what your eye is perceiving as rhythm and alignment is indeed a consistent, measurable system.
- Screenshot your own implementations and compare them against your critiques from earlier in the week. The gap between "I thought this was fine" and "I now see four named defects" closes quickly with practice.

**Bridge to Rung 2:**
Once you can name a defect, the natural next question is: how do I fix it? Naming "the spacing rhythm is broken" tells you the problem. What you need next is a method for choosing which gaps to use and committing to them. Rung 2 gives you that: the four levers — spacing scale, type scale, constrained palette, grid — are the system-level tools that prevent these defects from arising in the first place. A spacing scale eliminates magic numbers at the source. A type scale eliminates flat hierarchy by giving you a deliberate set of size and weight relationships. If Rung 1 is learning to read the symptoms, Rung 2 is learning to prescribe the cure.
