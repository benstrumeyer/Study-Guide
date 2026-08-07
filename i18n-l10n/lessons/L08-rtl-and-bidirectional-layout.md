# RTL & Bidirectional Layout
> Flipping a UI for Arabic or Hebrew is a layout problem with a known solution, not a per-screen art project.

**Tier:** 8/10 - RTL & Bidirectional Layout | **Lesson handle:** `rtl-and-bidirectional-layout`

## Intuition

Picture your app's toolbar: logo on the left, search bar in the middle, avatar menu on the right. Now picture a native Arabic or Hebrew reader looking at that toolbar. Their eyes start at the right edge, same as they'd start reading a sentence. If your layout doesn't flip, the "start" of their visual scan lands on your avatar menu — the least important thing on the bar — and the logo, the thing that should anchor their orientation, is buried at the far end of their reading direction.

The instinct many teams have is to treat this as a translation problem: ship Arabic strings, call it done. But RTL isn't about the words, it's about the *geometry*. Margins, padding, icon direction, the order of items in a nav bar, where the scrollbar sits, which way a "back" chevron points, where a progress bar fills from — all of it has to mirror. If you hardcode `margin-left: 16px` everywhere, you haven't shipped Arabic, you've shipped English text glued into an English-shaped box, which is unreadable and looks broken even to someone who doesn't speak a word of your UI.

The good news is that this isn't a screen-by-screen art project. Browsers and native UI frameworks have a single global switch — set `dir="rtl"` (or the platform equivalent) and *most* of the geometry inverts automatically, provided you wrote your CSS in direction-agnostic terms in the first place. The lesson here is really two lessons stacked: (1) stop writing physical CSS (`left`/`right`) and start writing *logical* CSS (`start`/`end`), so the one global flip actually works, and (2) understand that not everything flips — numbers, embedded English brand names, and phone numbers stay LTR even inside an RTL sentence, and that's what the Unicode bidi algorithm exists to sort out automatically within a line of mixed text.

## What's actually happening

There are three separate mechanisms in play, and conflating them is where most RTL bugs come from.

**1. Document/element direction (`dir` attribute).** This is a coarse, structural setting. You set `dir="rtl"` on `<html>` (or a locale-specific subtree) and the browser's default rendering engine changes: text alignment defaults to right, block-level layout mirrors, form controls mirror. This is *not* CSS — it's an HTML attribute (there's a CSS `direction` property that does similar work, but `dir` is preferred because it also affects the Unicode bidi algorithm's base direction, which pure CSS doesn't).

**2. Logical CSS properties.** Historically CSS was written in physical terms: `margin-left`, `padding-right`, `left: 0`, `border-left`, `text-align: left`. Every one of those is wrong in an RTL context unless you also write a mirrored override. Logical properties replace the physical axis (`left`/`right`, `top`/`bottom`) with a flow-relative axis (`inline-start`/`inline-end`, `block-start`/`block-end`) that automatically resolves to the correct physical side based on `dir`. Write `margin-inline-start: 16px` once, and it's `margin-left` in English and `margin-right` in Arabic — no override needed, no per-locale CSS file, no JavaScript flip logic. This is the mechanical core of the whole lesson: **you write the layout once, in logical terms, and the browser mirrors it for you.**

**3. The Unicode Bidirectional Algorithm (UBA).** This is the piece that operates *inside* a single line of text, not at the layout level. Real-world RTL text is rarely pure — an Arabic sentence containing an English product name, a Hebrew UI string with an embedded phone number, a mixed URL. Each character in Unicode has an implicit bidi class (strongly LTR, strongly RTL, or neutral/weak like digits and punctuation), and the UBA walks the text run and figures out which runs of characters need to visually reverse and which stay put, then reconciles it against the paragraph's base direction. You almost never implement this yourself — the browser's text renderer does it — but you need to know it exists, because it explains behavior that looks like a bug and isn't: numbers inside RTL text stay left-to-right (2024 doesn't render as 4202), while the RTL words around them still flow right-to-left. When the algorithm gets confused — usually at a boundary between a strong-direction run and a neutral character like a dash or parenthesis — you get visibly wrong ordering, and that's what the Unicode control characters (`‎` LRM, `‏` RLM, and the isolate characters `⁦`–`⁩`) exist to fix by giving the algorithm an explicit hint.

These three mechanisms operate at different scopes — document, box, and character run — and a working RTL implementation needs all three to cooperate: `dir` sets the base direction, logical properties make the box model obey it, and the UBA (mostly automatic, occasionally hinted) handles the text itself.

```mermaid
flowchart TD
    A["dir=rtl set on html or subtree"] --> B["Block & inline layout mirrors:\nlogical properties resolve to\nphysical right-to-left"]
    A --> C["UBA uses dir as base direction\nfor bidi text runs"]
    B --> D{"Did you write logical CSS?\n(inline-start/end, not left/right)"}
    D -->|Yes| E["Layout mirrors correctly,\nzero extra code"]
    D -->|No, physical CSS| F["Layout stays LTR-shaped:\nbroken RTL bug"]
    C --> G{"Mixed-direction text\n(numbers, brand names, URLs)?"}
    G -->|Neutral/strong runs resolve cleanly| H["UBA orders correctly, no hints needed"]
    G -->|"Ambiguous boundary (dash, paren)"| I["Wrong visual order:\nneeds LRM/RLM or isolate marks"]
```
**One `dir` flip only pays off if your CSS is logical; text-level ordering is a separate, mostly-automatic algorithm that occasionally needs an explicit hint.**

The other half of "actually happening" is **text expansion and contraction**, and it's not RTL-specific but it's inseparable from this lesson because RTL locales are disproportionately where it bites. German and Finnish UI strings routinely run 30-40% longer than their English source for the same meaning; Arabic and Hebrew can run shorter or longer depending on the phrase, but headline/label text in Arabic frequently needs *more* horizontal room because Arabic script has no letter case (no all-caps compression trick) and certain UI conventions (justified text, letter spacing) behave differently. A button sized to fit "Save" in English with `width: 60px` and no wrap allowance will truncate or overflow the moment it becomes "Enregistrer" or "حفظ المستند". The fix is the same discipline as logical properties: don't hardcode fixed pixel widths on anything that holds translated text, let containers grow (`min-width` not `width`, flexbox/grid with `1fr` not fixed columns), and test with the longest realistic string, not the English one.

> **Common misconception:** "RTL support means mirroring the text direction." No — text direction is what the UBA and `dir` already handle mostly for free. The actual work is mirroring the *layout*: nav order, icon direction (a "next" chevron must point left in RTL), alignment, iconography that implies directionality (an arrow pointing at a value), and scrollbars. Teams that translate strings into Arabic and ship without flipping `dir` or auditing physical CSS produce something that reads right-to-left inside boxes still shaped for left-to-right, which is worse than not translating at all — it signals "we didn't actually build this for you."

A second misconception worth flagging separately: not everything should mirror. Numerals stay LTR. A phone number stays LTR. Logos and brand marks with an inherent orientation don't flip. Media player controls are contested — some platforms mirror play/skip icons in RTL, others (notably video/audio timelines) deliberately keep the same left-to-right progress direction because "progress" is a universal-physical concept, not a reading-direction concept. There's no single universal rule here; check platform conventions (Apple's Human Interface Guidelines and Material Design both publish explicit RTL mirroring tables) rather than mirroring everything reflexively.

## The workflow (copy this)

1. **Audit for physical CSS.** Grep the codebase for `margin-left`, `margin-right`, `padding-left`, `padding-right`, `left:`, `right:`, `border-left`, `border-right`, `text-align: left/right`, `float: left/right`. Every hit is a candidate for conversion to a logical equivalent.
2. **Convert to logical properties.** `margin-left`/`margin-right` → `margin-inline-start`/`margin-inline-end`. `padding-left`/`padding-right` → `padding-inline-start`/`padding-inline-end`. `left`/`right` (in positioned layout) → `inset-inline-start`/`inset-inline-end`. `text-align: left` → `text-align: start`. `border-left` → `border-inline-start`. For flexbox, prefer `flex-direction: row` (which already respects `dir`) over manual `row-reverse` hacks.
3. **Set `dir` at the right scope.** Usually `<html dir="rtl">` driven by the resolved locale, set server-side or at app-shell hydration so there's no flash of wrong direction. If a page has isolated LTR content inside an RTL page (e.g., a code snippet, a URL, a user's English name), wrap it in `dir="ltr"` explicitly rather than relying on the UBA to guess.
4. **Audit iconography and directional affordances.** Chevrons, arrows, "back"/"forward" controls, drag handles, before/after image sliders — decide per-icon whether it should mirror (most navigational icons: yes) or stay fixed (play/pause, most media timelines, brand logos: usually no). Use CSS `transform: scaleX(-1)` scoped to `[dir="rtl"]` for the ones that should flip, rather than shipping two icon sets.
5. **Give translated strings room to grow.** Replace fixed-width containers holding translated text with `min-width` + flexible layout. Test buttons, labels, nav items, and table headers against your longest realistic translation, not just the English string.
6. **Test with a real RTL locale, not just mirrored CSS.** Set `dir="rtl"` and load actual Arabic or Hebrew content (or pseudo-RTL text, see the next lesson) and walk every screen. Automated logical-property conversion catches structure; it doesn't catch a hardcoded icon or a JS-computed inline style that bypasses CSS entirely.
7. **Handle mixed-direction edge cases explicitly.** Numbers, phone numbers, code, URLs, and product names embedded in RTL sentences: verify they render left-to-right within the right-to-left flow. If the UBA gets a boundary wrong (common with dashes, colons, and parentheses next to numbers), insert a Unicode directional mark or, better, wrap the neutral content in an explicit isolate (`<bdi>` in HTML, or the `⁦…⁩` FSI/PDI control characters) rather than fighting it with visual hacks.

## Produce the artifact

Two artifacts: a **logical-CSS conversion checklist** you'd run as a lint pass, and a **directional icon audit table**.

**1. CSS property mapping (paste as a reference or a codemod input)**

```
Physical                    → Logical
margin-left                 → margin-inline-start
margin-right                → margin-inline-end
padding-left                → padding-inline-start
padding-right               → padding-inline-end
border-left                 → border-inline-start
border-right                → border-inline-end
left                        → inset-inline-start
right                       → inset-inline-end
text-align: left            → text-align: start
text-align: right           → text-align: end
float: left                 → (prefer flexbox; if needed) float: inline-start*
width (fixed, holds text)   → min-width + flexible container

* float doesn't have a native logical keyword in all engines;
  prefer restructuring with flexbox/grid over floats for new code.
```

**2. Directional icon audit**

| Element | Mirrors in RTL? | Why |
|---|---|---|
| Back / forward chevrons | Yes | Points toward reading-direction "previous"/"next" |
| Nav bar item order | Yes | Follows reading order (start → end) |
| "Send" / paper-plane icon | Yes | Implies motion toward reading-end |
| Checkbox / radio position relative to label | Yes | Label reads start-to-end from control |
| Play / pause / skip icons | Usually no | Media convention, not reading-direction convention |
| Progress bars / scrubbers | Usually no (platform-dependent) | "Progress" reads as physical-forward on most platforms; check platform HIG |
| Brand logo | No | Fixed identity mark |
| Numerals, phone numbers, code | No (handled by UBA/isolate) | Not text in the page's reading direction |
| Loading spinner rotation | No | Not directional content |

Run the property mapping as a real grep across a target codebase before calling RTL "supported," and keep the icon table as a design-review checklist for every new directional icon added afterward.

## Pitfalls

- **Global CSS overrides fighting the logical system.** Some teams "support RTL" by shipping a second stylesheet with every `left`/`right` value manually swapped (`.rtl { margin-left: 0; margin-right: 16px; }`). This duplicates every layout decision, drifts out of sync the moment someone edits only the LTR file, and is exactly the maintenance burden logical properties exist to eliminate. If you're maintaining two parallel stylesheets for direction, you've solved the problem the hard way.
- **`text-align: left` used to mean "align with the start of a sentence" instead of "align to the physical left edge."** In RTL this renders text flush against the wrong edge — e.g., a right-to-left paragraph left-aligned looks like a ransom note. Always reach for `start`/`end`, never `left`/`right`, for text alignment.
- **Forgetting inline (non-CSS) styles and JS-computed positioning.** A `style={{ left: x }}` set via JavaScript, or a canvas/SVG element positioned with absolute pixel math, bypasses `dir` and logical CSS entirely. These need explicit direction-aware logic (check `document.dir` or the resolved locale) since the browser can't rescue you here.
- **Mirroring things that shouldn't mirror.** Flipping a play button, a checkmark, or a "thumbs up" icon looks broken to everyone, RTL readers included — those symbols aren't reading-direction-dependent, they're universal or physically-grounded. Blind "flip everything" scripts create this bug as often as they fix the real one.
- **Assuming RTL is only Arabic.** Hebrew, Farsi/Persian, Urdu, and Divehi are also RTL, each with its own script and typography quirks (Hebrew has no letter-joining like Arabic does; Urdu is often set in Nastaliq, a script with distinct line-height needs). "RTL support" tested only against Arabic can still break for Hebrew if, say, you assumed all RTL scripts need extra line-height for descenders.
- **Testing RTL only via a browser dev-tool "flip" toggle without a real translation.** The toggle proves your logical CSS works structurally, but it won't catch a string that's actually too long, a UBA ordering bug around a real Arabic numeral formatting convention, or a font that doesn't have the right Arabic glyphs. You need at least one pass with genuine target-language content.
- **Ignoring that Arabic numerals in most Arabic-speaking UI contexts are the same as Western numerals (0-9), while some contexts use Eastern Arabic numeral glyphs (٠١٢٣).** Which one to use is a locale-configuration decision (often surfaced by the number-formatting library from the locale-aware-formatting lesson, not something to hardcode), and getting it wrong doesn't crash anything — it just looks foreign to the reader in a way they can't quite name.
- **Not budgeting layout width for languages that expand.** This isn't RTL-specific, but because it's evaluated in the same "does the translated build look right" pass, teams conflate "RTL is broken" with "this button is too narrow for German," when they're two distinct bugs needing two distinct fixes (direction vs. flexible sizing).

## Terms used

- **`dir` attribute** — HTML attribute (`ltr`, `rtl`, or `auto`) that sets the base text direction for an element and its descendants; also feeds the Unicode Bidi Algorithm's base direction.
- **Logical CSS properties** — Flow-relative properties (`margin-inline-start`, `inset-inline-end`, `text-align: start`, etc.) that resolve to the correct physical side automatically based on `dir` and writing mode, replacing `left`/`right`-based physical properties.
- **Inline axis / block axis** — The flow-relative equivalents of horizontal/vertical: inline is the direction text flows within a line (left-to-right or right-to-left), block is the direction lines stack (normally top-to-bottom).
- **Unicode Bidirectional Algorithm (UBA / bidi algorithm)** — The Unicode Standard Annex #9 algorithm that determines the visual ordering of mixed-direction text within a line, resolving each character's directional class against the paragraph's base direction.
- **Bidi control characters** — Invisible Unicode characters (LRM `‎`, RLM `‏`, and the isolate pair FSI/PDI `⁦`/`⁩`) used to give the UBA an explicit hint when the automatic ordering of a mixed-direction boundary is ambiguous.
- **`<bdi>` element** — HTML element that isolates a span of text from the surrounding bidi context, useful for user-generated content (like a username) embedded in a sentence of a different direction.
- **Mirroring** — The practice of flipping a UI element's visual orientation (icon direction, layout order, alignment) to match the reading direction of the active locale.
- **Text expansion/contraction** — The tendency of translated strings to be longer or shorter than the source-language string for equivalent meaning, requiring layouts sized flexibly rather than to the source string's exact width.
- **Writing mode** — The CSS concept (and property `writing-mode`) governing whether text flows horizontally or vertically and in which direction; RTL is a horizontal writing mode with a right-to-left inline axis, distinct from vertical writing modes used in some CJK typography.

## Going deeper

- W3C/WHATWG documentation on the `dir` global attribute and the `direction` CSS property — the canonical source for how base direction propagates and interacts with the bidi algorithm.
- MDN's CSS Logical Properties and Values reference — the full property mapping table (inline-start/end, block-start/end) beyond the subset covered here, including logical border-radius and logical sizing properties.
- Unicode Standard Annex #9 (The Bidirectional Algorithm) — the formal specification, useful if you ever need to debug a genuinely pathological mixed-direction ordering bug rather than just apply the standard fixes.
- Platform mirroring guidelines: Apple's Human Interface Guidelines section on Right-to-Left languages, and Google's Material Design bidirectionality guidance — both publish concrete tables of which icons/components mirror and which don't, more authoritative than any single team's internal convention.
- CSS Writing Modes specification — relevant if the product ever needs to support vertical scripts, a distinct problem from RTL horizontal mirroring but adjacent in the same "layout must adapt to script" family.

## Check yourself

1. Why does setting `dir="rtl"` on `<html>` alone not fully "RTL-ify" a page that was written with `margin-left`/`padding-right` throughout?
2. A checkout page shows a Hebrew sentence containing a credit card number and an English brand name. Which parts of that line does the Unicode Bidi Algorithm reorder, and which stay put — and why?
3. Give two examples of icons or UI elements that should mirror in RTL, and two that should not, and explain the distinguishing principle.
4. A button holding the English word "Save" has `width: 60px` fixed. Name two distinct bugs this can produce once localized, and explain why they need different fixes even though they might look similar in a screenshot.
5. What's the difference between the `dir` attribute and the UBA in terms of *scope* — what does each one actually control?

<details><summary>Answers</summary>

1. `dir="rtl"` sets the base direction and flips direction-aware defaults (default text alignment, form control mirroring), but it does not retroactively change hardcoded physical CSS. `margin-left: 16px` still means "16px on the physical left side" regardless of `dir` — only logical properties (`margin-inline-start`) resolve relative to direction. The two mechanisms are independent; you need both `dir` set correctly and logical properties used throughout.
2. The Hebrew words reorder to flow right-to-left, following the paragraph's RTL base direction. The credit card number stays in its normal left-to-right digit order (numerals are a weak/neutral bidi class that renders LTR regardless of surrounding context), and the English brand name also stays left-to-right internally (it's a strong-LTR run), though where that whole LTR run sits *within* the RTL sentence is determined by the UBA's resolution of the surrounding neutral characters (spaces, punctuation).
3. Should mirror: back/forward navigation chevrons (point toward reading-direction "previous"/"next"), nav bar item ordering (follows start-to-end reading order). Should not mirror: play/pause icons (media convention, not reading-direction), a brand logo (fixed identity mark unrelated to text flow). The distinguishing principle: does the element's meaning derive from reading direction (mirror it) or from a universal/physical convention like motion, identity, or media transport (leave it fixed)?
4. Bug one: a hardcoded pixel width causes RTL layout breakage if the box was also styled with physical (not logical) CSS — a direction bug. Bug two: even with correct logical CSS and correct direction, a fixed width truncates or overflows once the string is a longer translation like "Enregistrer" or "حفظ المستند" — a text-expansion bug, unrelated to direction, that also affects LTR languages like German. They can look identical in a screenshot (text doesn't fit) but the first is fixed by converting to logical properties/setting `dir` correctly, the second is fixed by making the container flexible (`min-width`, flex/grid) regardless of direction.
5. `dir` operates at the document/element (box-model and default-alignment) scope — it decides how blocks and inline containers lay out and mirror. The UBA operates at the character/text-run scope *within* a line — it decides, given `dir`'s base direction, how individual runs of differently-directioned characters (Arabic words vs. embedded digits vs. an English name) order themselves visually inside that one line of text. `dir` sets the stage; the UBA blocks the actors within it.

</details>

## TL;DR

- RTL support is a **layout** problem, not a translation problem: geometry (margins, alignment, icon direction, item order) must mirror, not just text direction.
- Set `dir="rtl"` at the document or subtree level to establish base direction — it drives both CSS default behavior and the bidi algorithm's base direction.
- Write CSS in **logical properties** (`margin-inline-start`, `text-align: start`, `inset-inline-end`) instead of physical ones (`margin-left`, `text-align: left`) so the single `dir` flip actually mirrors your layout with zero per-locale overrides.
- The **Unicode Bidirectional Algorithm** handles mixed-direction text within a line automatically (numbers, embedded English, URLs stay LTR inside RTL sentences); use bidi control characters or `<bdi>` only when it gets an ambiguous boundary wrong.
- Not everything mirrors: navigational icons and reading-order layout should flip; media transport controls, brand marks, and numerals generally should not — check platform HIG/Material guidelines rather than guessing.
- Inline styles and JS-computed positioning bypass `dir`/logical CSS entirely and need explicit direction-aware handling.
- Text expansion/contraction is a separate-but-adjacent bug class: size containers flexibly (`min-width`, flex/grid) rather than to a fixed pixel width, and test with your longest realistic translated string.
- A real RTL-locale pass (not just a dev-tool direction toggle) is required to catch font, glyph, and genuine-content bugs that structural testing alone won't surface.
