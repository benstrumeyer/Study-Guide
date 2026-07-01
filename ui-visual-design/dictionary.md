# UI & Visual Design — The Craft That Makes a Screen Feel Right — Dictionary

Every term used across all ten lessons of this guide, defined in plain English and ordered roughly alphabetically.

---

- **4-point / 8-point grid**: A spacing convention where every distance in the layout is a multiple of 4 px (or 8 px for coarser systems). Because most screen densities are multiples of 4, values snap cleanly to physical pixels and components from different parts of the UI align without manual nudging.

- **Accent color**: A single color (or narrow family) reserved for calls-to-action, interactive highlights, and moments of deliberate emphasis. Because it appears rarely, it retains its visual pop; overuse makes it meaningless.

- **Affordance**: The real or perceived property of an object that suggests how it can be acted on. A raised-looking button affords pressing; a flat text label typically does not — the shape itself communicates possibility.

- **Alignment**: Positioning elements so their edges, centers, or baselines share an invisible common axis. Alignment is the cheapest single act of polish in layout: it signals intention, creates order, and reduces visual noise without adding anything new.

- **Attention budget**: The finite supply of visual focus a user brings to a screen. Every high-contrast element spends some of that budget; a screen that spends it all at once on many things leaves the user with no clear place to start.

- **Baseline alignment**: Aligning text elements so their baselines — the invisible line the letters sit on — share the same horizontal position. Baseline alignment makes mixed-size text feel settled and unified rather than jumbled.

- **Baseline grid**: A regular horizontal rhythm, typically set to the line-height of body text, against which all vertical spacing decisions are made. Snapping to the baseline grid makes multi-column layouts lock together and feel composed.

- **Base unit**: The smallest meaningful step in a spacing scale — often 4 px or 8 px. All other spacing values are multiples of this unit, so the scale stays internally consistent.

- **Border radius**: The degree of corner rounding applied to a rectangle. A token that controls it consistently across the design system — zero for sharp and clinical, large for friendly and modern — becomes part of the product's visual personality.

- **Brand color**: A color (or set of colors) associated with a company's identity in marketing contexts. In a design system, brand color feeds into the palette but is usually assigned a specific role so it does not collide with semantic colors.

- **Breakpoint**: A viewport-width threshold at which a fluid layout shifts to a different column configuration or arrangement. Breakpoints are not about specific devices; they are about where the content itself stops looking good.

- **Breathing room**: An informal term for the whitespace that prevents elements from feeling crowded or anxious. When elements have enough breathing room they read as distinct objects rather than a compressed mass.

- **Chartjunk**: Ink on a chart that does not encode data — decorative gradients, heavy grid lines, 3-D bevels, redundant legends. Coined by Edward Tufte. Removing chartjunk almost always improves a chart's clarity.

- **Chroma / saturation**: The intensity or purity of a color — how far it sits from gray toward a fully vivid hue. High chroma colors feel energetic and demanding; low chroma colors recede and support. In interface design, chroma is a primary lever for creating hierarchy within a palette.

- **Closure**: A Gestalt principle. The mind automatically completes shapes that are almost but not fully closed — a circle with a gap still reads as a circle. Designers exploit closure to suggest structure with minimal ink (dashed borders, partial containers).

- **Color blindness**: A family of conditions — most commonly red-green variants — in which certain hues are difficult or impossible to distinguish. Designing for color blindness means ensuring that meaning never relies on hue alone; shape, label, or pattern must carry it too.

- **Color role**: The semantic job a color is assigned in a design system — background, surface, border, text, primary action, danger, success, and so on. Thinking in roles rather than specific hex values is what makes a system maintainable.

- **Column**: One of the vertical divisions of a layout grid. Columns provide the alignment anchors that elements snap to; their count changes at breakpoints to reflect the available width.

- **Common region**: A Gestalt principle. Elements that share a visible enclosure — a card, a panel border, a shaded band — are perceived as belonging to the same group, even if they are otherwise dissimilar.

- **Component library**: The code-side artifact of a design system — a set of reusable UI components that implement the design tokens, spacing rules, and interaction patterns defined by the system. It is the place where design decisions become enforceable in production.

- **Continuity**: A Gestalt principle. The eye prefers to follow a smooth, uninterrupted path over an abrupt change of direction. Designers use this to guide scan paths and to group elements along an implied line without drawing the line explicitly.

- **Contrast**: The degree of perceptible difference between two things. In color, contrast is measured as a luminance ratio. In layout, contrast applies to size, weight, position, and color simultaneously — any dimension that makes one element stand out from another.

- **Contrast budget**: The idea that strong contrast is a finite resource. If everything shouts at maximum contrast, nothing stands out. Deliberately spending contrast on the most important elements — and withholding it from supporting ones — creates usable hierarchy.

- **Contrast ratio**: The numeric ratio of the relative luminance of the lighter color to the darker color, expressed as N:1. A ratio of 4.5:1 is the WCAG AA threshold for normal text; a ratio of 3:1 applies to large text and UI components.

- **Data-ink**: The ink (or pixels) on a chart that encodes actual data — the bars, the lines, the data points. Tufte's term. The goal is to maximize the share of data-ink and minimize or eliminate everything else.

- **Data-ink ratio**: Data-ink divided by total ink on a graphic. A high ratio means almost every mark on the screen is encoding information; a low ratio means much of the visual weight is decoration. Raising the ratio usually means removing things, not adding them.

- **De-emphasis**: Reducing the visual weight of an element — lower contrast, smaller size, lighter weight, muted color — so it recedes in hierarchy. De-emphasis is often more powerful than adding emphasis because it clears the stage for what matters.

- **Dense vs comfortable density**: The spectrum of how tightly information is packed. Dense layouts show more data per screen (suited to power users, dashboards); comfortable layouts add space and whitespace to reduce cognitive load (suited to onboarding, marketing, mobile). Neither is universally correct.

- **Design debt**: The accumulated cost of shortcuts, inconsistencies, and one-off values that were not built into the system. Like technical debt, design debt slows future work because every new screen must contend with a growing tangle of exceptions.

- **Design system**: The unified language for a product's visual and interactive decisions — tokens, components, patterns, and documentation — that allows teams to build consistently at scale. A design system is not a library; it is a set of shared agreements, of which the library is one artifact.

- **Design token**: A named variable that stores a single design decision — a color, a spacing value, a font size, a border radius — at the system level. Tokens decouple the decision from any specific implementation so the value can be consumed by web, iOS, Android, and documentation from one source.

- **Divider / hairline**: A thin line (typically 1 px) used to separate sections or table rows. The lightest possible treatment that achieves separation; overuse of heavy dividers adds visual noise without aiding comprehension.

- **Edge alignment**: Aligning elements to a shared left, right, top, or bottom edge rather than their centers or baselines. Edge alignment is the default that grids enforce and the most common form of alignment in practical layouts.

- **Elevation**: The visual or conceptual layer a surface appears to sit on, communicated via shadow, blur, or z-index. Consistent elevation tokens (none, low, medium, high) help users understand what is a floating overlay versus what is part of the base page.

- **Emphasis**: Increasing the visual weight of an element — higher contrast, larger size, heavier weight, saturated color — to pull the eye toward it. Emphasis only works relative to what surrounds it; everything emphasized is nothing emphasized.

- **Figure / ground**: A Gestalt principle describing the perceptual split between a foreground object (figure) and the surface it appears on (ground). Designers manipulate figure/ground to make interactive elements pop from the page and to create depth without literal 3-D.

- **First read**: The element or area the eye lands on before conscious scanning begins. Good hierarchy designs the first read deliberately — usually the primary heading or key metric — so users orient immediately.

- **Flat design**: A visual style that removes simulated depth, gradients, shadows, and textures in favor of solid colors, sharp edges, and typographic weight as the primary hierarchy tools. The trade-off is that affordances must be signaled through other means since raised/beveled shapes no longer do it automatically.

- **Fluid vs fixed layout**: Fixed layouts have a set pixel width that does not change with the viewport. Fluid layouts use percentages or flexible units so content stretches or compresses to fit. Modern responsive design combines both — fluid columns between fixed breakpoints.

- **Gestalt principles**: A set of perceptual rules, derived from early twentieth-century psychology, describing how the human eye groups and interprets visual elements. The main principles relevant to UI design are proximity, similarity, common region, continuity, closure, and figure/ground.

- **Governance**: The process, roles, and decision-making rules that keep a design system alive and authoritative. Without governance, systems drift: teams add one-off tokens, components diverge, and the single source of truth fractures into many competing truths.

- **Grayscale test**: Exporting or viewing a design with all color removed to check whether hierarchy, grouping, and meaning still hold. If the design breaks in grayscale, it was relying on hue alone to carry information.

- **Grid**: The invisible structural skeleton of a layout — columns, gutters, and margins — that all elements align to. A grid is not a constraint; it is the shared coordinate system that makes complex layouts coherent.

- **Gutter**: The fixed space between columns in a grid. Gutters provide the breathing room that prevents columns from merging visually; their width is typically a multiple of the spacing scale's base unit.

- **Hue**: The dimension of color that names the color family — red, orange, yellow, green, blue, violet. Hue is what most people mean when they say "color," but it is only one of three dimensions; lightness and chroma complete the description.

- **Large vs normal text contrast**: WCAG distinguishes large text (18 pt regular or 14 pt bold and above) from normal text because large text is easier to read at lower contrast ratios. Large text requires a 3:1 ratio at AA; normal text requires 4.5:1.

- **Layout margin**: The space between the outermost column and the edge of the viewport or container. Layout margins frame the content area and vary at breakpoints to keep line lengths reasonable as the viewport narrows or widens.

- **Leading / line-height**: The vertical distance from one baseline to the next — the space between lines of text. Tight leading (near 1×) feels dense and urgent; generous leading (1.5× or more) feels open and readable. For body text, 1.4–1.6× the font size is a common comfortable range.

- **Lightness / value**: The dimension of color describing how light or dark it is on a scale from black to white. Lightness is the primary driver of contrast ratios; hue and chroma contribute minimally to luminance.

- **Linear scale**: A spacing scale where each step increases by the same fixed amount (e.g., 4, 8, 12, 16, 20…). Simple to reason about and sufficient for most spacing decisions; contrast with modular scale, where each step multiplies by a ratio.

- **Luminance**: The physical measure of light emitted or reflected by a color, weighted by human perceptual sensitivity to different wavelengths. Contrast ratios are calculated from relative luminance values, not from raw RGB numbers.

- **Macro whitespace**: Large-scale space between major sections of a layout — the gap between the hero and the feature grid, the padding around a card group. Macro whitespace creates narrative pacing and signals that a new topic or section is beginning.

- **Margin**: Space added outside an element, between it and its neighbors. Margin controls the gap between components; padding controls the space inside them. The distinction matters because backgrounds and borders attach to the element boundary, not to the margin.

- **Measure / line-length**: The horizontal width of a column of text, typically expressed in characters or ems. Lines that are too long (above roughly 75 characters) tire the eye during the return sweep; lines that are too short (below roughly 45 characters) force constant line breaks that interrupt reading flow.

- **Micro whitespace**: Small-scale space within or immediately around individual elements — the padding inside a button, the gap between an icon and its label, the space between a form field and its helper text. Micro whitespace determines whether individual components feel tight or airy.

- **Modular ratio**: A multiplier used to generate a typographic or spacing scale — for example 1.25 (Major Third) or 1.618 (Golden Ratio). Each step in the scale is the previous step multiplied by the ratio, creating a harmonically proportioned progression.

- **Modular scale**: A scale (of type sizes, spacing values, or both) where each step is derived by multiplying the previous value by a fixed ratio. Modular scales feel inherently harmonious because their intervals share a mathematical relationship. Contrast with linear scale.

- **Negative space**: See Whitespace / negative space. The terms are interchangeable; "negative space" is common in graphic-design contexts.

- **Neutral ramp**: A graded sequence of gray or near-gray tones — from near-white through mid-gray to near-black — that forms the backbone of a UI palette. Neutrals carry the vast majority of the interface: backgrounds, surfaces, text, borders. A well-designed neutral ramp has enough steps to express all needed contrast levels.

- **Non-text contrast**: The WCAG requirement (3:1 minimum at AA) that applies to UI components — button borders, focus indicators, icons, form inputs — and to informational graphics. Distinct from the higher ratio required for text.

- **Off-scale value**: A spacing, size, or color value that was not defined in the system's scale and was introduced as a one-off to solve a specific problem. Off-scale values are a primary source of visual inconsistency and design debt; they signal a gap in the scale that may need addressing.

- **Optical alignment**: Adjusting the position of an element slightly away from its mathematically correct position so that it looks aligned to the human eye. Circular icons, for example, must be positioned a few pixels above center inside a square container to appear visually centered.

- **Padding**: Space added inside an element's boundary, between its content and its edge. Padding affects the perceived size and breathing room of a component; it also expands the clickable area of interactive elements.

- **Palette**: The full set of color values defined for a product — not just the primary brand color, but every neutral, every accent, and every semantic color at every lightness step. A palette is a raw material library; a color system assigns roles to those materials.

- **Perceived affordance**: What a design looks like it can do, whether or not that matches its actual capability. A flat rectangle styled identically to body text has low perceived affordance as a button; the same rectangle with a filled background and rounded corners has high perceived affordance. Aligning perceived affordance with real behavior is a core design responsibility.

- **Primitive token**: A token that stores a raw value with no semantic meaning — `color-blue-500: #3B82F6`. Primitive tokens are the source material; semantic tokens reference them by role. Keeping primitives and semantics separate means you can retheme by only changing semantic token mappings.

- **Progressive disclosure**: Hiding detail until the user signals readiness for it — revealing advanced settings behind an expandable panel, or showing row detail only on hover. Progressive disclosure keeps dense screens from overwhelming first-time users while preserving access to full complexity.

- **Proximity**: A Gestalt principle. Elements that are physically close to each other are perceived as related; elements spaced farther apart are perceived as separate. Proximity is the dominant grouping force in UI layout — used to cluster form fields, card contents, and navigation groups.

- **Reflow**: The automatic rewrapping and repositioning of content when the viewport size changes. A layout with good reflow adapts gracefully at every width; a layout that breaks at certain widths has reflow problems, often from fixed-width containers or assumptions about line length.

- **Reduced motion**: A user/OS preference indicating that the person wants animations minimized or eliminated, often for vestibular health reasons. Design systems and CSS media queries expose this preference; respecting it means providing non-animated alternatives for transitions and parallax effects.

- **Redundant cue**: Communicating the same information through two or more channels simultaneously — for example, using both color and an icon to indicate an error state. Redundant cues ensure that no single channel failure (color blindness, low contrast, icon unfamiliarity) leaves the user without the signal.

- **Rhythm**: The regular repetition of a spacing or sizing interval across a layout that creates a felt sense of order and predictability. Rhythm in interfaces comes from consistent use of the spacing scale; when elements share intervals, the layout feels composed even if the viewer cannot articulate why.

- **Robustness**: The degree to which a design holds up under adverse real-world conditions — low vision, high contrast mode, small screens, missing images, very long or very short text strings, slow connections. A robust design does not assume ideal conditions.

- **Scan path (Z/F pattern)**: The route the eye tends to travel across a new screen before committing to focused reading. The F-pattern describes reading dense text: a long horizontal sweep, then shorter sweeps further down. The Z-pattern describes lighter layouts: top-left to top-right, diagonal to bottom-left, then bottom-right. Neither is prescriptive, but both inform where to place critical elements.

- **Scannability**: The ease with which a user can extract key information without reading every word. Scannability is increased by strong visual hierarchy, short line lengths, generous whitespace, typographic contrast, and left-aligned text — anything that lets the eye jump to relevant anchors quickly.

- **Semantic color**: A color assigned to a meaning or state — danger (red), success (green), warning (yellow), info (blue) — rather than to a brand identity. Semantic colors are critical for communicating system status; they must pass contrast requirements and must never rely on hue alone for users with color vision deficiencies.

- **Semantic token**: A token that stores a design decision by role rather than by raw value — `color-text-error` references `color-red-600`. Semantic tokens are what components consume; they make theming and accessibility overrides possible without touching component code.

- **Shade**: A color mixed with black, producing a darker version of the original hue. In token-based palettes, shades are usually generated as part of a neutral or color ramp rather than invented ad hoc.

- **Signifier**: A perceptible cue that communicates how an affordance can be used — the label on a button, the chevron beside an expandable row, the dotted border of a drop zone. Signifiers are often more important than affordances because the user only sees signifiers, not underlying capabilities.

- **Similarity**: A Gestalt principle. Elements that share visual properties — color, shape, size, texture — are perceived as belonging together. Designers use similarity to define categories: all navigation items share one style, all CTAs share another.

- **Single source of truth**: The principle that every design decision exists in exactly one authoritative location — the design token file, the component library, the design system documentation — and all other places reference it rather than duplicating it. Duplication inevitably diverges.

- **Spacing scale**: A finite, ordered set of spacing values — often six to twelve steps — derived from a base unit. Every padding, margin, and gap value in the interface is chosen from this set. The scale replaces freehand pixel values with a shared vocabulary that makes the whole interface share one rhythm.

- **Squint test**: Physically squinting at a screen (or applying a blur filter) to force the eye to ignore detail and read only contrast and mass. An interface that passes the squint test has clear hierarchy even when fine details are invisible.

- **Sticky header**: A table header (or page header) that remains visible as the user scrolls down through rows. In data-dense screens, sticky headers prevent the user from losing the column context that gives each cell its meaning.

- **Superfamily**: A typeface family that includes multiple related subfamilies — a serif, a sans-serif, a mono — designed to work together harmoniously. Using a superfamily is the lowest-friction typeface pairing strategy because the relationship is intentional and built in.

- **Tabular figures**: A numeral style where every digit occupies an identical horizontal width, so columns of numbers align vertically regardless of which digits appear. Most typefaces offer tabular figures as an OpenType feature; switching to them is essential in any table or dashboard context.

- **Tint**: A color mixed with white, producing a lighter version of the original hue. Tints appear throughout palette ramps as lighter steps; in semantic contexts, very light tints (near 95% lightness) work well as background fills that communicate state without aggressive contrast.

- **Tracking / letter-spacing**: The uniform adjustment of space between all characters in a string. Slightly positive tracking at small sizes improves legibility in all-caps labels; negative tracking at display sizes can tighten open-set headlines. Tracking should be applied with restraint — its primary function is legibility, not style.

- **Type scale**: The ordered set of font sizes used in a product — display, H1 through H4, body large, body, caption, label. A type scale built on a modular ratio creates inherent visual harmony between levels; a linear scale is simpler to reason about. Either approach is valid if applied consistently.

- **Typeface pairing**: The practice of combining two or more typefaces in a design. Good pairings typically contrast in personality — a humanist sans with a slab serif, for example — while sharing proportional compatibility so they do not fight for attention. Poor pairings compete rather than complement.

- **Typeface vs font**: A typeface is the design — the artistic creation with its specific forms and proportions (e.g., "Inter"). A font is a specific instance of that typeface at a specific size and weight (e.g., "Inter Bold 16 px"). The terms are frequently conflated in everyday usage but the distinction matters when discussing file formats and licensing.

- **Value (color)**: See Lightness / value. In color theory, "value" is the older term; "lightness" is used in modern color spaces. Both describe the dark-to-light dimension.

- **Value (visual hierarchy)**: Used as a shorthand for lightness contrast — the difference in tone between an element and its background. Value contrast is the primary driver of WCAG contrast ratios and the clearest signal of importance in a hierarchy that must also work in grayscale.

- **Visual hierarchy**: The deliberate ordering of elements by importance, communicated through contrast across size, weight, color, and position. A strong hierarchy means the eye visits elements in the intended order without the user consciously deciding where to look.

- **WCAG thresholds**: The Web Content Accessibility Guidelines' numeric contrast requirements. At level AA: 4.5:1 for normal text, 3:1 for large text, 3:1 for non-text UI components. Level AAA raises these to 7:1 and 4.5:1 respectively. WCAG is not a ceiling — it is a floor.

- **Weight (typographic)**: The stroke thickness of a typeface, ranging from Thin through Regular to Bold and Black. Weight is the highest-leverage typographic contrast tool for visual hierarchy — a Bold heading reads as dominant next to Regular body text with no size change required.

- **Whitespace / negative space**: The empty area in a layout — the space that contains no text, no image, no border. Whitespace is not wasted space; it is an active material that controls grouping, emphasis, pacing, and perceived quality. More whitespace consistently signals more premium.

- **X-height**: The height of a lowercase letter "x" in a typeface, representing the typical height of lowercase letters. A tall x-height improves legibility at small sizes because lowercase letters are more distinct; a short x-height can feel elegant at display sizes but struggles in body text contexts.

- **Zebra striping**: Alternating the background color of table rows between two values — typically white and a very light gray — to help the eye track horizontally across a wide row. Useful in dense tables but unnecessary in narrow or lightly populated ones where row separation is already clear.

- **Z/F pattern**: See Scan path (Z/F pattern).
