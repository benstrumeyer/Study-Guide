# L05 — Typography

> **Type is the voice of your interface**: same words in different type choices feel like a different speaker — one authoritative and calm, one mumbling, one shouting.

**Tier:** Intermediate  ·  **Lesson handle:** A defined type scale (sizes + ratio/logic), at most two typefaces with stated roles, body text set with a defensible measure and leading, a distinct h1/h2/body/caption hierarchy, and two typographic tells removed.

---

## Intuition

Imagine hiring a narrator to read your entire product out loud. Every label, every heading, every paragraph — they read it all, for every user, every session. Now imagine that narrator has no training. They speak too fast in some places and drag out others. They drop their voice to a mumble when saying important things, then blast through a wall of text without pausing. There is no rhythm. The listener has to work hard just to follow along.

That is what bad typography does. It is not invisible. Users do not consciously think "this leading is too tight" — they just feel tired, or confused, or like the product is somehow cheap. They cannot name what is wrong. But something is wrong, and it is costing you trust.

Now hire a trained narrator. They modulate pace. They land on the important phrase and let it breathe. They know when to be quiet and when to project. You stop noticing the voice and start hearing the content. The interface disappears and the message comes through.

Good typography works exactly this way. When it is right, no one notices it. When it is wrong, everyone feels it.

The stakes are high here because text is the highest-frequency material in almost any interface. Buttons, labels, body copy, headings, captions, tooltips, error messages, navigation items — all of it is type. If you have not made deliberate choices about size, weight, leading, measure, and typeface, you have not really designed the interface. You have left the most visible layer to chance.

---

## What's actually happening

### Why beginners skip typography

Typography feels abstract to beginners. Color has a picker. Spacing has a slider. But type decisions live in a terminology cloud — tracking, leading, x-height, measure, superfamilies — that can feel like fluency in a foreign language.

So most beginners do this: they pick a font they like the look of, set headings bigger than body, and move on. The result is an interface where type exists but does not work. Headings are a little bigger but not decisively bigger. Body copy has no breathing room. The line length stretches edge to edge. Nothing is wrong enough to name, but nothing is right.

The fix is not to memorize typography vocabulary. It is to work through a handful of deliberate decisions in order, each of which has a clear rationale and a clear wrong answer.

### The type scale — a hierarchy system in disguise

The first decision is: how many sizes, and which ones?

Beginners often end up with eight or twelve sizes: 11px for captions, 13px for secondary text, 14px for body, 15px for slightly bigger body, 16px for normal body, 18px for a certain kind of heading, 20px for another… and so on. None of these sizes were chosen — they accumulated. The result is a visual scale where the differences between adjacent sizes are tiny, so headings do not read as headings and the hierarchy collapses.

A type scale is a small, intentional set of sizes derived from a unifying logic so that each step is meaningfully different from the one before it. The simplest version: pick a body text size, pick a ratio, and generate the scale by multiplying. A ratio of 1.25 (the "Major Third") gives you a scale that grows noticeably but not dramatically. A ratio of 1.5 (the "Perfect Fifth") grows more aggressively, which suits display-heavy editorial work more than dense UI.

The exact ratio is less important than the discipline of using it. What matters is that you end up with perhaps five to seven sizes — not twelve — and that each one has a job. Something like: caption, body-small, body, body-large, heading-3, heading-2, heading-1, and perhaps a display for hero text. Every size lives on the scale. Nothing in between.

This directly extends Rung 3 (Visual Hierarchy). Hierarchy is about spending contrast to rank importance. The type scale is your bank account for that contrast. A well-constructed scale means you have big, decisive jumps available when you need them. An accumulated scale means your largest jump is 2px, which buys you almost nothing.

```css
:root {
  --text-caption: 12px;
  --text-body: 16px;
  --text-lg: 20px;    /* 16 x 1.25 */
  --text-xl: 25px;    /* 20 x 1.25 */
  --text-2xl: 31px;   /* 25 x 1.25 */
}

h1 { font-size: var(--text-2xl); font-weight: 700; line-height: 1.15; }
p  { font-size: var(--text-body); font-weight: 400; line-height: 1.5; }
```
*A Major Third (×1.25) scale generated from the body size — five named steps instead of a dozen accumulated pixel values.*

### Typeface selection and pairing

A typeface is a family of related fonts (the genus). A font is one specific weight-style-size instance of that typeface (the species). You select typefaces; you use fonts.

The safest and most frequently underused principle in typeface pairing is: use one. A single well-chosen typeface with enough weights — regular, medium, semibold, bold, perhaps light — can carry an entire interface. Many professional design systems do exactly this. The typographic interest comes from weight and size, not from a second face.

When you do pair two typefaces, the principle is contrast of role, not novelty of combination. You want one face that does display or heading work — something with personality, presence, and legibility at large sizes — and one face that does body work — something tuned for small sizes, long reading, and dense scanning. These are different jobs. A face optimized for display (wider, more personality, more variable spacing) is often harder to read at 14px in a paragraph. A face optimized for body text (tighter spacing, larger x-height, more neutral character) often looks weak and bland at 48px.

The typographic x-height is the height of a lowercase "x" relative to the cap height. Faces with a large x-height feel bigger at the same point size — they look more legible at small sizes because the readable part of each letter (the lowercase body) is proportionally larger. This matters when choosing body text faces.

The safest pairing move for intermediate designers is to use a superfamily — a type family designed to include both a display cut and a text cut, sharing the same underlying skeleton. Because both cuts come from the same designer with the same intent, they harmonize automatically. You get visual variety (different optical properties at different sizes) without the risk of a jarring mismatch.

Pairs that fail most often share too much: two neutral sans-serif faces that look almost identical at a glance, so the "pairing" reads as inconsistency rather than intention. The second most common failure: two faces that contrast so aggressively — one extremely geometric, one extremely calligraphic — that they clash rather than harmonize. The metaphor for a good pair is two musicians in an ensemble: different enough to play different parts, similar enough to be in the same band.

### Weight as a hierarchy lever

Weight is one of the most powerful and most underused typographic tools in UI design. It lets you create hierarchy without changing size.

Think about what this means: you can make a label feel more important than adjacent text by making it semibold instead of regular, at exactly the same size. This is quieter than a size jump — it does not disrupt the visual rhythm — but it clearly signals "this matters more."

Weight runs from thin (or hairline) through regular (or book) to bold, extrabold, and black. The usable range for UI work is usually light through bold. Thin weights are fragile at small sizes and feel weak. Black weights are aggressive and exhaust the contrast budget quickly.

The key rule: make weight differences decisive. The biggest beginner mistake with weight is using medium when you wanted to signal importance but did not want to go all the way to bold. Medium is a beautiful weight in a typeface, but as a hierarchy signal it is nearly invisible. If you need the eye to read something as primary, go semibold or bold. If it is secondary, go regular. The decision should be legible from a meter away.

### Leading — the vertical space between lines

Leading (rhymes with "bedding" — it was named for the strips of lead typesetters placed between lines) is the vertical distance from one baseline to the next, expressed in UI as line-height. When you set line-height: 1.6 on body text, you are saying "for every 1 unit of font size, give 1.6 units of vertical space to this line."

Too little leading and text suffocates. The ascenders of one line crowd into the descenders of the line above. The reader's eye, trying to sweep back to the left for the next line, gets confused about which line to land on. The text feels airless, dense, hard.

Too much leading and lines disconnect. The text becomes a series of isolated statements rather than a flowing thought. The white space between lines starts to look like whitespace between paragraphs, and the paragraph loses coherence.

The comfortable range for body text leading is usually between 1.4 and 1.6 times the font size, but this is not a fixed rule — it depends on measure (line length) and typeface. Longer lines need more leading because the eye has further to travel on the return sweep and needs a bigger vertical target to land on. Wider faces (broader per character) need more leading. Faces with large x-heights can tolerate slightly tighter leading because the lowercase body itself provides enough visual spacing.

Heading leading is different from body leading. At large sizes — a 48px display heading — a leading of 1.5 looks like a disaster. The lines are so far apart they feel unrelated. Headings, especially multiline ones, typically want leading in the 1.1 to 1.2 range. The tighter setting makes the heading read as a unit. You need to specifically override this in CSS; browser defaults do not account for it.

The practical test: set your body text, then read several paragraphs of actual content (not lorem ipsum — lorem ipsum is rhythm-testing, not readability-testing). If you feel yourself working to find the next line, leading is too tight. If lines feel like separate thoughts with nothing connecting them, leading is too loose.

### Measure — the length of a line

Measure is the horizontal length of a line of type. In CSS it maps to the max-width or width of a text container. It is often expressed in characters per line (CPL) or in em units, since em tracks with font size.

The readability problem with long lines is mechanical. At the end of a long line, the eye has to sweep all the way back to the left margin and find the start of the next line — a longer sweep is harder, and the chance of accidentally landing on the wrong line (the one above or below your target) increases. This is called losing the return sweep, and it produces a characteristic fatigue in the reader: they feel tired even though the content was not hard.

The readability problem with short lines is rhythmic. When lines are very short — three or four words — the eye is constantly interrupted before a thought can develop. The text reads as a series of fragments. Hyphenation increases because words break across lines frequently.

The comfortable range for body text is commonly described as somewhere in the neighborhood of 45 to 75 characters per line, with the center of that range — around 60 characters — often cited as near-optimal for extended reading. This is a qualitative heuristic, not a law. For UI body text that is not long-form article content, you can push a little wider without harm. The thing to avoid is full-width text containers — a paragraph that stretches from the left edge of a 1440px screen to the right edge is almost always too wide.

In CSS a common practical pattern is to constrain prose containers with a max-width expressed in ch units (which approximate the width of the "0" character and therefore track with the font size). This lets measure scale reasonably with font size rather than requiring breakpoint-specific overrides.

### Letter spacing and tracking

Tracking is uniform letter spacing applied across a range of characters — loosening or tightening the space between every pair of letters by the same amount. It is not the same as kerning (which is the adjustment of space between specific letter pairs, like AV, typically built into the typeface).

The cardinal rule of tracking in UI: body text almost never needs it. Typefaces are designed with body text spacing already optimized for reading. Adding positive tracking to body text makes it harder to read, not easier — the words fall apart into letters. Negative tracking on body text makes it dense and cramped.

The places tracking does useful work:

**All-caps and small-caps labels.** When letters are all the same height (no ascenders or descenders), the default spacing feels compressed and airless. Positive tracking — typically in the range of 0.05em to 0.15em — opens the text up and makes it feel more intentional and less like a typographic accident. A navigation item in all caps, or a category label in small caps, almost always benefits from a small tracking increase.

**Large display text.** At very large sizes, the spacing built into a typeface can sometimes feel a little wide because it was calibrated for comfortable reading at body sizes. Slight negative tracking on a 72px hero headline can make it feel tighter and more powerful without hurting legibility at that size.

Tracking is easy to overuse. A common beginner pattern is adding tracking to many things — headings, body, captions — to make type "feel more premium." The result is usually the opposite: text that feels airy in a directionless way. Be precise. Track all-caps labels. Leave body alone.

---

## The workflow (copy this)

This is a repeatable sequence for making type decisions on any content screen. Work top-down; each decision constrains the next.

**1. Audit the content types you actually have.**
List every distinct text role on the screen: hero heading, section heading, subsection heading, body copy, caption, label, metadata, button text, placeholder text, error message. You will probably find five to eight distinct roles. This list is the scope of your type system for this screen.

**2. Pick your body text size first.**
Body copy is the workhorse. Everything else calibrates relative to it. For most UI contexts — desktop web, mobile, dense product screens — body text lands between 15 and 18px depending on the typeface's x-height and the density of the screen. Larger x-height means a smaller point size still reads clearly. Set a candidate size, put a paragraph of real content at that size, and read it. It should feel effortless.

**3. Build a scale from your body size.**
Choose a ratio and generate steps upward (for headings) and downward (for small text / captions). Three or four steps up from body is usually enough. One or two steps down. Assign each step a semantic name (body, body-sm, caption, h3, h2, h1, display) rather than keeping it as a raw pixel number. The name communicates the job.

**4. Pick your typeface(s) and assign roles.**
For each content role, decide which typeface carries it. If you are using a single typeface, this is trivial. If you are pairing, be explicit: which face handles headings and display? Which handles body and UI text? Write it down. "Display headings: [Face A]. Body and labels: [Face B]." This prevents drift.

**5. Set body text leading and measure.**
Start with a leading value in the 1.5 range for body. Adjust based on line length and face. Set a max-width on your prose container — not full-width. Read a realistic block of content. Adjust until the return sweep is effortless and lines feel connected.

**6. Build your heading hierarchy with weight and size — separately.**
Set h1, h2, h3. Ask: does each level read as clearly more important than the one below? If h2 and h3 differ by only a size step, consider making h2 bolder as well. If h1 and the page body barely differ, the heading is not doing its job. The hierarchy should be readable in a glance — if you have to look closely to see it, the contrast is insufficient.

**7. Handle small text roles (caption, metadata, label).**
Caption and metadata text can go one or two steps below body. At small sizes, weight and leading become more critical — small regular text in a light-grey color is a recipe for illegibility. Bump weight to medium if needed. Keep leading proportionally generous.

**8. Audit tracking.**
Find every all-caps or small-caps instance. Add tracking. Check everything else — body, headings, labels — and remove any tracking that was added speculatively.

**9. Prune.**
Count your sizes. If you have more than six or seven distinct sizes, collapse the ones that are within one or two pixels of each other. Ask: does removing this size lose a meaningful hierarchy distinction, or does it just reduce clutter? If you can do the same hierarchy work with fewer steps, do it.

**10. Do the squint test on the full screen.**
Stand back (or zoom out). Without reading, can you see the hierarchy? Do headings clearly announce themselves? Does body text feel like a readable block? Does the screen have a quiet confidence, or is it buzzing with visual noise? Adjust.

---

## Produce the artifact

Copy this template into your design notes, Figma description, or a shared doc and fill it in for your screen.

```
TYPE SPEC — [Screen Name]
========================

TYPEFACES
---------
Display / Heading face:  [Name]
  — Role: Hero text, section headings, pull quotes
  — Rationale: [e.g., "High x-height, strong weight contrast, distinct personality at large sizes"]

Body / UI face:          [Name]
  — Role: Body copy, labels, captions, UI chrome
  — Rationale: [e.g., "Optimized for small sizes, high legibility in dense contexts"]

(or: Single typeface: [Name] — [Rationale])


TYPE SCALE
----------
Base (body):     [16px]   leading: [1.5]     weight: Regular
Body-sm:         [14px]   leading: [1.5]     weight: Regular
Caption:         [12px]   leading: [1.4]     weight: Medium
H3:              [20px]   leading: [1.3]     weight: Semibold
H2:              [26px]   leading: [1.2]     weight: Bold
H1:              [36px]   leading: [1.15]    weight: Bold
Display:         [52px]   leading: [1.1]     weight: Bold

Scale logic: [e.g., "Major Third (×1.25) from 16px base, rounded to nearest even number"]


MEASURE (LINE LENGTH)
---------------------
Prose containers:  max-width [65ch] — approx [~65 characters per line]
UI chrome text:    unconstrained / constrained to [container width]


TRACKING
--------
All-caps labels: +0.08em
Body copy:        0 (none)
Headings:         0 (none)
[Any exceptions and why:]


HIERARCHY DECISIONS
-------------------
Primary action / H1 vs body:   [e.g., "H1 is 36px Bold vs 16px Regular — 2.25× size + 2 weight steps"]
Secondary heading vs body:     [e.g., "H2 is 26px Bold — contrast via both size and weight"]
Label vs body distinction:     [e.g., "Labels are 14px Medium, body is 16px Regular — smaller + slightly heavier"]


TYPOGRAPHIC TELLS REMOVED
--------------------------
Tell 1:  [e.g., "Removed 11px font-size for metadata — bumped to 12px Medium for legibility"]
Tell 2:  [e.g., "Collapsed 5 nearly-identical heading sizes into 3 with clear steps"]
```

Fill this out before you finalize the screen. If you cannot fill in the "Rationale" fields, you made the choice by feel rather than by reasoning — that is a flag to slow down and articulate why.

---

## Pitfalls

**Pitfall 1: Too many sizes**
The tell: You count more than six or seven distinct sizes in a design and several of them differ by only 1–2px. Adjacent headings look almost the same size. The hierarchy is technically there but perceptually invisible.
Fix: Collapse sizes that are within one step of each other. Decide whether those nearly-identical sizes were doing different hierarchy jobs (in which case, make them more different) or the same job (in which case, pick one and delete the other). A smaller scale with decisive jumps beats a large scale with imperceptible ones.

**Pitfall 2: Leading too tight on body text**
The tell: Paragraphs feel dense, claustrophobic, or "foreign-language textbook." Users report that reading the screen is tiring. Descenders of one line appear to touch or crowd the ascenders of the next.
Fix: Increase line-height on body text toward 1.5 or 1.6. Then check whether it still feels connected or whether lines are now drifting apart (too loose). The correct value is usually obvious once you see body copy typeset at a few options — the wrong ones feel wrong immediately.

**Pitfall 3: Full-width measure on prose**
The tell: A block of paragraph text stretches from the left edge to the right edge of the screen at wide viewports. Reading it requires the eye to travel a very long distance and then find its way back — users will not do this, and the text will go unread.
Fix: Constrain prose containers with a max-width. Express it in ch or em units so it scales with font size. The exact value depends on the face and size but aim for something that gives you roughly 55–70 characters per line at the intended reading size.

**Pitfall 4: Headings barely distinct from body**
The tell: You have to look carefully to see that something is a heading versus a large body paragraph. The hierarchy is technically present but fails the squint test — at arm's length the heading does not announce itself.
Fix: Headings need to be decisively different from body. This usually means both a size jump and a weight jump. If your H2 is 20px semibold and your body is 16px regular, the difference may be too small. Try 24px bold or 22px bold. The test: can a first-time user tell instantly which text is a heading and which is body? If the answer requires inspection, the contrast is insufficient.

**Pitfall 5: Pairing faces that are too similar**
The tell: You chose two typefaces, but they look nearly the same to a casual observer. The only visible difference is a slight variation in a few letterforms. The "pairing" reads as inconsistency (two fonts that look like the same font, introduced by accident) rather than intention.
Fix: When pairing, ask: do these faces have clearly different roles at a glance? A geometric sans and a humanist serif have different DNA — different in origin, in the shapes of their terminals, in how they feel. Two neutral grotesque sans-serifs may feel too similar to pair convincingly. If you cannot immediately tell which face is which at small sizes, consider using one face with weight variation instead of two.

**Pitfall 6: Over-tracking body text**
The tell: Body copy has been given positive letter-spacing — possibly because it felt "more premium" or "more airy" — and now words feel loosely assembled, slightly difficult to read. The individual letters stand apart from each other in a way that slows word recognition.
Fix: Remove tracking from body copy entirely. Save tracking for all-caps labels where it is genuinely needed. If body text feels cramped or airless, the problem is almost never letter spacing — it is more likely leading that is too tight or measure that is too wide. Address those levers instead.

---

## Terms used

- **Typeface vs font** — A typeface is the family (e.g., "Inter"). A font is a specific instance within that family — a weight, style, and size (e.g., "Inter Bold 16px"). You select typefaces; you reference fonts.

- **Type scale** — A defined, small set of sizes where each step has a name and a job. A scale eliminates ad hoc size proliferation and ensures each step is meaningfully different from the next.

- **Modular scale / modular ratio** — A type scale generated by multiplying a base size by a fixed ratio at each step. The ratio determines how aggressively the scale grows. Common ratios: 1.25 (Major Third), 1.333 (Perfect Fourth), 1.5 (Perfect Fifth). A larger ratio creates more dramatic jumps; a smaller ratio creates subtler ones.

- **Weight** — The thickness of the strokes in a typeface, ranging from thin through regular to bold and black. In UI work, weight is a primary tool for hierarchy — it signals importance independently of size.

- **Leading / line-height** — The vertical distance from one text baseline to the next, expressed in UI as a multiplier of the font size (line-height in CSS). Too tight causes suffocation; too loose causes disconnection.

- **Measure / line-length** — The horizontal length of a line of type, expressed in characters per line (CPL) or as a max-width constraint on a container. Lines that are too long exhaust the return sweep; lines that are too short fragment rhythm.

- **Tracking / letter-spacing** — Uniform spacing added (positive) or removed (negative) between all letters in a range of text. Useful for all-caps and small-caps labels; counterproductive on body text.

- **X-height** — The height of a lowercase "x" in a typeface, relative to the cap height. A high x-height makes a face appear larger at the same point size and generally improves legibility at small sizes.

- **Superfamily** — A typeface family designed to include multiple cuts (display, text, UI) sharing the same underlying design DNA. Using a superfamily for pairing produces harmony automatically because both cuts come from the same designer with aligned intent.

- **Typeface pairing** — Using two typefaces together in a design. Strong pairs contrast in role (one for display, one for body) while sharing enough visual DNA to harmonize. Weak pairs are either too similar (reads as inconsistency) or too different (reads as conflict).

- **Visual hierarchy** — The arrangement of elements so the eye reads them in a priority order matching their importance. In typography, hierarchy is built from size, weight, and value (lightness/darkness).

- **Squint test** — A technique for checking visual hierarchy: squint or stand back until the type becomes blurry. The remaining shapes should reveal the structure of the page — what is most important should still register. If everything flattens to the same visual weight, the hierarchy is insufficient.

---

## Going deeper

**Read:** Any writing on typography by the type foundries themselves tends to be reliable and practical. Many foundries publish specimen pages with usage guidance. Reading those for the typefaces you use regularly builds fluency without requiring academic typography study.

**Practice:** Take any screen you have built or are building and apply the type spec template from this lesson. Fill in every field. You will immediately find decisions you made by feel — sizes that have no logic, leading you never thought about, a measure you never constrained. Articulating each one, even just to note "I picked this because it looked right," is the beginning of building systematic judgment.

**The squint test, actively:** Print or display a few screens you admire — products whose typography you find comfortable and readable. Apply the squint test. What survives? Which elements are clearly anchored as primary, secondary, tertiary? Then apply the same test to your own work. The gap between the two is your current growth edge.

**Bridge to Rung 6 — Color Systems:** With a deliberate type scale, clear typeface roles, and body text properly set for measure and leading, you have built the structural skeleton of your visual language. Type establishes the information architecture; it tells the reader what to read and in what order.

Color arrives on top of that skeleton as a layer of meaning. Color does not carry information the way type does — it amplifies, qualifies, and signals state. An error message is still an error message because of its words and position; the red color confirms it and makes it urgent. A primary action button is primary because of its position and label; the brand-colored background emphasizes it.

This distinction — type as structure, color as meaning — is the key to understanding why Rung 6 focuses on color roles rather than color aesthetics. You do not pick colors because they are beautiful. You assign colors to roles: this color means error, this means success, this means the primary action, this is the quiet neutral for background surfaces. When you already have a type scale doing the hierarchy work, color stops trying to do two jobs at once and can do its actual job: communicating state.
