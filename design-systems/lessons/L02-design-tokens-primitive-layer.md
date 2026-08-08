# Design Tokens: The Primitive Layer

> **Changing the brand blue shouldn't be a grep-and-pray exercise**: A design token is a named design decision stored as platform-agnostic data — one source that every surface reads by name, so one edit propagates everywhere instead of being scattered across files, platforms, and memories.

**Tier:** Beginner  ·  **Lesson handle:** A complete primitive token set (color ramps, type scale, spacing, radius, elevation) authored as structured data with a consistent naming scheme, plus one platform export such as CSS custom properties.

---

## Intuition

Picture the kitchen of a large restaurant chain — one with dozens of locations. Every kitchen uses the same supplier catalog. When the head chef writes a recipe, she doesn't write "add the dark reddish-brown sauce that tastes faintly of Worcestershire and comes in a bottle with a green label." She writes "add 2 tbsp of Sauce-A." Every kitchen has Sauce-A on the shelf. The flavor is identical everywhere, because every kitchen sources from the same catalog entry.

Now imagine the opposite: each sous-chef memorizes the flavor profile and mixes something close. After six months you have seventeen slightly different brown sauces, none of them exactly matching, and a customer who visits two locations and complains that the dish tastes different. You cannot fix all seventeen versions from one place. You fix nothing — you just accept drift as the natural state.

**Design tokens are the ingredient labels.** They are the catalog entries that every surface — web, iOS, Android, email, print, motion, data visualization — consults instead of mixing their own guess at a value. The catalog is the single source. Every dish references it by name. When the head chef changes Sauce-A, every kitchen gets the update automatically. When a designer changes `blue-500`, every button, every link, every tag badge, every chart series that references `blue-500` picks up the change — without a grep, without a Jira ticket per-platform, without hoping that each engineer interpreted "that blue" the same way.

That is the core bargain tokens offer. Keep reading to understand exactly what a token is, why the primitive tier exists as its own layer, and how to build one from scratch.

---

## What's actually happening

### What a design token actually is

A design token is a named design decision stored as data, separate from where it is used.

Break that definition apart:

**Named.** The token has a human-readable key. `blue-500`. `space-200`. `font-size-300`. The name is load-bearing. It is how every consumer references the value, and it is what survives when the underlying value changes. Code and design both speak the same name; the name is the contract.

**Design decision.** Not every number in a UI deserves to be a token. A token represents a deliberate choice the team has made about its visual language: this is our primary blue, this is our base spacing unit, this is the large font size. A token answers the question "what is our answer to this design variable?" The value is the answer, but the name encodes the question.

**Stored as data.** Not buried in a stylesheet, not in a Figma frame, not in a developer's muscle memory. The value lives in a structured source file — commonly JSON, YAML, or a purpose-built format — that is readable by both humans and tools, committable to version control, diffable, and transformable.

**Separate from where it is used.** This is the key move. The token definition is not collocated with the component or screen that consumes it. A button does not own its background color value — it references a token name, and the token definition lives in the token catalog. This separation is what makes one-edit-propagates-everywhere possible.

A single token at its simplest might look like this in JSON:

```json
{
  "blue-500": { "value": "#2563EB" }
}
```

The name is `blue-500`. The value is a hex string. That is it. The power does not come from any particular format or tooling — it comes from the discipline of having one place where `blue-500` is defined, and every other place reading it by name.

### The problem tokens solve

To understand why tokens matter, first sit with how a codebase without them behaves.

A designer picks a blue for the primary button. A developer hard-codes `#2563EB`. Two months later, a second developer is building a link component and needs "the primary blue." She either asks the first developer, goes hunting in existing code, or takes a guess. She finds `#2563EB` in one file and uses it. A third developer builds a tag badge, finds a slightly different hex from the same Figma file that was apparently updated: `#2564EC`. A fourth developer is building an email template using a different tech stack; he uses `rgb(37, 99, 235)` because he cannot import the web CSS.

Eighteen months in, the brand team changes the primary blue. You now need to:

1. Find every file across web, iOS, Android, email, and marketing that contains any of the three hex variants and one RGB variant of that color.
2. Verify which uses are intentional primary-blue and which are coincidental matches.
3. Update each one separately, in separate PRs, by separate teams.
4. Hope nobody misses one.

This is grep-and-pray. The root cause is not carelessness — it is the absence of a single authoritative name for the decision. Every developer made a local copy of the value and there is no graph connecting them back to a source.

Tokens collapse all of those copies into references. The value lives once. Every consumer holds a name, not a copy of the value. Changing the value changes every consumer simultaneously, without touching any consumer's code.

The same problem appears with spacing. If every component hard-codes `16px` for padding, and the design system wants to shift the base unit, you hunt down every occurrence. If every component references `space-400`, you change `space-400` once. For typography, for border radii, for shadows — the pattern is the same. Magic numbers are the symptom; tokens are the cure.

### Platform-agnostic source and transformation

This is the move that makes tokens genuinely cross-platform. The structured token source — the JSON or YAML file — contains no platform-specific syntax. No `px`, no `sp`, no `pt`, no `rem`. Just values and names. The platform-specific output is produced by a transformation step.

The idea is: one source, many targets. A transformation tool reads the token source and emits CSS custom properties for the web, Swift constants for iOS, XML resources for Android, or whatever the consuming platform needs. You author in one place, the tool does the mechanical work of expressing that value in each platform's idiom.

Style Dictionary is a well-known open-source tool for this kind of transformation. Qualitatively, it lets you define tokens in a structured format, write (or use built-in) transforms for each platform, and run a build step that produces multiple output formats from one source. Mentioning it by name is useful because you will encounter it in real codebases; the important thing to understand is the concept of a transformation pipeline, not any particular tool's API. A minimal Style Dictionary config, at the shape level, looks like this:

```json
{
  "source": ["tokens/**/*.json"],
  "platforms": {
    "css": {
      "transformGroup": "css",
      "buildPath": "build/css/",
      "files": [{ "destination": "tokens.css", "format": "css/variables" }]
    }
  }
}
```

One source glob, one platform target, one output format. Adding an iOS or Android platform is another entry in `platforms`, not a rewrite of the source. Other tools and build scripts accomplish the same thing. The concept is what matters: the source is platform-agnostic data, the outputs are platform-idiomatic, and the transformation step is the bridge.

This matters because design systems frequently need to serve more than one platform. A web component library that hard-codes `rem` values cannot directly inform an iOS engineer. A token source that stores raw numeric values — say, `16` — and a transformation step that appends the right unit for each target platform can. The token catalog is the shared truth; the transformation is the translator.

### The primitive (global) tier

There are three tiers in a mature token architecture. This lesson focuses entirely on the first one: primitives. You will not yet think about what tokens mean or where they are used — that is the semantic layer's job, covered in Rung 3. At the primitive tier, you are doing one thing: building an exhaustive, value-named catalog of every raw design value your system needs.

The term "primitive" is used interchangeably with "global token." Both mean the same thing: a token that names a value, not a purpose. `blue-500` is a primitive. It names a position in a color ramp. It says nothing about whether that blue is used for primary actions, for links, for informational badges, or for chart lines. It is just a named step in a range of blues.

This distinction — value names, not purpose names — is the defining characteristic of the primitive tier. `blue-500` is correct at this tier. `primary-blue` is not. `primary-blue` bakes a semantic meaning (primary action) into what should be a raw value entry. You will see why this matters when you get to theming in Rung 4 — briefly, mixing semantics into primitives makes theming fragile.

Primitives are the ingredient stock. You do not label a jar "goes in the sauce" — you label it "thyme." The meaning of thyme within a given dish is semantic knowledge, stored in the recipe (semantic tokens), not in the jar.

### What belongs in a primitive token set

A complete primitive set covers five categories. Here is each one with the right level of depth for this rung.

**Color ramps.** For each hue in your palette — your brand blue, gray, red, green, yellow, and any others — you define a graduated scale from lightest to darkest. A typical scale runs from 50 or 100 at the very light end through 900 or 950 at the very dark end, with the "base" value somewhere in the 400-600 range. Each step gets a name: `blue-100`, `blue-200`, ... `blue-900`. You want enough steps that you will never need to invent a new value that falls between two steps; you want few enough that the catalog does not become unwieldy. Nine to eleven steps per hue is common. The exact count is less important than having consistent step sizes — the perceptual gap between adjacent steps should feel roughly equal.

You define ramps for every hue you use: your brand colors, your neutrals (typically a gray ramp, sometimes a warm and cool gray), and your semantic hues (red for danger, green for success, yellow/amber for warning, blue for informational). Including the semantic-hue ramps at the primitive tier is correct — you are not saying red is used for danger here, you are just giving the system a set of reds to work with. Rung 3 will bind `color-background-danger` to `red-100` and `color-text-danger` to `red-700`.

**Type scale.** Your typography tokens cover font sizes, line heights, font weights, and letter spacings. Font sizes are the most critical: you need a scale that covers everything from the smallest label or caption through display-level headings. A type scale is typically expressed as a ratio (each step multiplies by some factor) or as a manually curated set of values that your designer has selected for optical balance. You name steps numerically: `font-size-100`, `font-size-200`, up to however many you need. Associated line heights can be tokenized as a separate scale or paired with font sizes depending on your tooling. Font weights are typically small in number and named by weight value: `font-weight-400`, `font-weight-600`, `font-weight-700`. Letter spacings might be: `letter-spacing-tight`, `letter-spacing-normal`, `letter-spacing-wide`.

**Spacing scale.** Your spacing tokens are the values used for margins, paddings, gaps, and any other layout dimensions. They should follow a consistent mathematical relationship — typically multiples of a base unit (4px or 8px are common base units in the industry, though the right choice depends on your design). A numeric scale: `space-100` through `space-1000` (or similar). The key discipline is that every spacing value in your system comes from this scale. If a component needs 12px of padding, you have a `space-300` for 12px; the component does not hard-code 12. If 12px is not in your scale, you add it — but you do not leave it as a magic number.

**Radii.** Border radius tokens: the values used for rounding corners. These are typically small in number — you might have `radius-none` (0), `radius-sm`, `radius-md`, `radius-lg`, `radius-full` (pill/circle). Or you might use a numeric scale: `radius-100`, `radius-200`, `radius-400`, `radius-999` (for pill). Radii are simpler than color or spacing and do not require a large ramp, but they still need to be tokenized to stay consistent across components.

**Elevation.** Shadow tokens: the values that express depth hierarchy — how high off the surface a component appears to "float." Elevation typically runs from flat (no shadow) through low, medium, and high. Each step is a shadow definition (offset, blur, spread, color). Depending on your design language, you might have three to six named elevation levels. In platforms that use elevation differently (Material Design uses elevation numerically), the naming and count may differ, but the principle — named, consistent values rather than ad hoc shadow specs per component — is the same.

### Naming discipline

The names you choose at the primitive tier will propagate everywhere. Poor naming creates confusion and forces consumers to either memorize arbitrary codes or go hunting in the catalog repeatedly. Good naming is systematic, obvious, and covers every value the system uses.

**Consistency.** Every token in the same category should follow the same naming pattern. If color tokens are `{hue}-{step}`, they should all be `{hue}-{step}`. Not some as `{hue}-{step}`, some as `{step}-{hue}`, and some as `{hue}{step}`. Inconsistency is a cognitive tax every consumer pays on every use. It also signals to consumers that the catalog was assembled without discipline, which erodes trust in the whole system.

**Completeness.** Gaps in the primitive catalog are dangerous. If your spacing scale skips from `space-400` (16px) to `space-600` (24px) without a `space-500` (20px), any component that needs 20px of spacing cannot find a token. The consumer is forced to either use a neighboring token (introducing visual inconsistency) or hard-code 20px (creating a magic number the catalog now cannot track). A complete primitive set means a consumer can always find what they need without going outside the catalog.

**Numeric scales vs. t-shirt sizes.** There is a real tradeoff here, worth understanding.

Numeric scales — `space-100`, `space-200`, `space-300` — have a big advantage: you can always insert new steps without breaking names. If you need a step between 200 and 300 later, you can add `space-250` without renaming anything. The numbers are also machine-sortable and give consumers a clear mental model of relative size.

T-shirt sizes — `space-xs`, `space-sm`, `space-md`, `space-lg`, `space-xl` — are more readable in code and design tools. "Give the button padding of md on the sides" reads more naturally than "give it space-400." But t-shirt sizes have a critical flaw: they cannot grow. Every system that starts with xs/sm/md/lg/xl eventually needs something between two existing sizes. You end up with `space-2xl`, `space-3xl`, `space-xxs`, or worse, a new name that breaks the pattern. Many mature design systems that started with t-shirt sizes eventually migrated to numeric scales for exactly this reason.

A common pragmatic choice: use numeric scales for the source/primitive catalog, and optionally expose semantic aliases with readable names at the semantic tier. That way primitives are stable and extensible, while consuming layers can have names that read well.

### What the primitive tier is not responsible for

This is worth stating explicitly because it is one of the most common beginner mistakes.

The primitive tier does not assign meaning. `blue-500` is not "the primary action color." `red-600` is not "the danger text color." `space-400` is not "the component padding." Those assignments are the semantic layer's job. Primitives are a vocabulary of values. Semantics is a grammar that assigns those values to roles.

If you start baking semantic meaning into your primitives — naming a token `primary-blue` instead of `blue-500`, naming a token `danger-red` instead of `red-600` — you have skipped the primitive tier and created something between primitive and semantic. This will cause you pain when you try to build theming: if your dark theme needs a different shade of blue for primary actions, you are now stuck because your primitive is named after its purpose. You cannot rebind it without renaming it. The clean separation of primitive (what the value is) from semantic (what it means in context) is the architecture that makes theming sane. Keep it clean here.

### The spectrum from simple to complete

Not every team needs a fully engineered multi-platform token pipeline on day one. There is a spectrum of maturity, and starting smaller is fine — as long as you start.

At the low end: a single CSS file with custom properties, maintained by hand, covering the major color, spacing, and type values. This is better than no tokens at all. It is a single source for the web. It does not transform to other platforms, and it requires manual discipline to keep organized, but it gets the core job done.

In the middle: a JSON or YAML source file, version-controlled, with a build script that emits CSS custom properties (and possibly one other platform target). A small team can start here and grow toward more platforms as needed.

At the high end: a multi-platform transformation pipeline, separate token packages published to an internal registry, potentially JSON-to-CSS/Swift/Kotlin/etc. outputs generated in CI, with tooling to validate naming and catch conflicts. This is what a large org with multiple platform teams needs.

The lesson you are here to learn lives in the middle: authored as structured data, exported as CSS custom properties. That is the handle for this rung. You do not need to solve the full multi-platform problem to ship value today.

---

## The workflow (copy this)

Use these steps to build your primitive token set from scratch.

**Step 1: Audit existing values.**
Before you author tokens, survey what values are actually in use. Collect: every distinct color, every font size, every spacing value, every border radius, every shadow definition. The goal is not to canonize everything you find — much of it will be drift. The goal is to understand the full range of values the system needs to cover.

**Step 2: Define your ramps and scales.**
For each category, decide on the scale structure:
- Color: which hues do you need ramps for, and how many steps per ramp?
- Type: what font sizes does the design use, and what relationship do they follow?
- Spacing: what is your base unit, and how many steps do you need?
- Radius: how many distinct levels of corner rounding exist in the design?
- Elevation: how many shadow levels does the design use?

The designer and engineer should agree on this together. This is a design decision, not a developer decision.

**Step 3: Pick a naming convention and write it down.**
Before you author a single token, decide: what is the naming pattern for each category? Write it down somewhere the whole team can see it. A few common patterns:

- Colors: `{hue}-{step}` — e.g., `blue-500`, `gray-100`
- Spacing: `space-{step}` — e.g., `space-200`, `space-400`
- Font size: `font-size-{step}` — e.g., `font-size-200`
- Font weight: `font-weight-{value}` — e.g., `font-weight-600`
- Radius: `radius-{name-or-step}` — e.g., `radius-sm` or `radius-200`
- Elevation: `elevation-{level}` — e.g., `elevation-1`, `elevation-3`

The exact convention matters less than applying it consistently. Write it down before you start.

**Step 4: Author the token source.**
Create a structured source file (JSON is common and readable by most tooling). Organize it by category. Write every token according to the naming convention from Step 3. Include every value from the ramps and scales you defined in Step 2. Do not add semantic names here — keep it value-named.

**Step 5: Review for completeness and naming.**
Before exporting, check:
- Are there gaps in any ramp or scale?
- Are all names consistent with the convention?
- Have any semantic meanings crept in (e.g., `primary-blue` instead of `blue-500`)?
- Is every value that exists in the design represented in the catalog?

**Step 6: Run the export.**
Use your chosen transformation approach (a build script, a tool like Style Dictionary, or a direct template) to emit the target-platform output. For web, CSS custom properties are the standard output. Verify the output looks correct before committing.

**Step 7: Commit to version control and share.**
The token source and the generated outputs should both live in version control. Document the naming convention somewhere discoverable — even a short comment block at the top of the source file is better than nothing. Share the exported file with the team as the authoritative source.

---

## Produce the artifact

The artifact for this rung is a complete primitive token set in JSON, plus the CSS custom properties it exports to. Below is a template covering all five categories. Customize values to match your design — this is a structure, not a prescribed palette.

### Token source (JSON)

```json
{
  "color": {
    "blue": {
      "50":  { "value": "#EFF6FF" },
      "100": { "value": "#DBEAFE" },
      "200": { "value": "#BFDBFE" },
      "300": { "value": "#93C5FD" },
      "400": { "value": "#60A5FA" },
      "500": { "value": "#3B82F6" },
      "600": { "value": "#2563EB" },
      "700": { "value": "#1D4ED8" },
      "800": { "value": "#1E40AF" },
      "900": { "value": "#1E3A8A" }
    },
    "gray": {
      "50":  { "value": "#F9FAFB" },
      "100": { "value": "#F3F4F6" },
      "200": { "value": "#E5E7EB" },
      "300": { "value": "#D1D5DB" },
      "400": { "value": "#9CA3AF" },
      "500": { "value": "#6B7280" },
      "600": { "value": "#4B5563" },
      "700": { "value": "#374151" },
      "800": { "value": "#1F2937" },
      "900": { "value": "#111827" }
    },
    "red": {
      "100": { "value": "#FEE2E2" },
      "300": { "value": "#FCA5A5" },
      "500": { "value": "#EF4444" },
      "700": { "value": "#B91C1C" },
      "900": { "value": "#7F1D1D" }
    },
    "green": {
      "100": { "value": "#DCFCE7" },
      "300": { "value": "#86EFAC" },
      "500": { "value": "#22C55E" },
      "700": { "value": "#15803D" },
      "900": { "value": "#14532D" }
    },
    "yellow": {
      "100": { "value": "#FEF9C3" },
      "300": { "value": "#FDE047" },
      "500": { "value": "#EAB308" },
      "700": { "value": "#A16207" },
      "900": { "value": "#713F12" }
    },
    "white": { "value": "#FFFFFF" },
    "black": { "value": "#000000" }
  },
  "font-size": {
    "100": { "value": "12px" },
    "200": { "value": "14px" },
    "300": { "value": "16px" },
    "400": { "value": "18px" },
    "500": { "value": "20px" },
    "600": { "value": "24px" },
    "700": { "value": "30px" },
    "800": { "value": "36px" },
    "900": { "value": "48px" },
    "1000": { "value": "60px" }
  },
  "font-weight": {
    "400": { "value": 400 },
    "500": { "value": 500 },
    "600": { "value": 600 },
    "700": { "value": 700 }
  },
  "line-height": {
    "tight":   { "value": 1.25 },
    "snug":    { "value": 1.375 },
    "normal":  { "value": 1.5 },
    "relaxed": { "value": 1.625 },
    "loose":   { "value": 2 }
  },
  "space": {
    "100": { "value": "4px" },
    "200": { "value": "8px" },
    "300": { "value": "12px" },
    "400": { "value": "16px" },
    "500": { "value": "20px" },
    "600": { "value": "24px" },
    "700": { "value": "32px" },
    "800": { "value": "40px" },
    "900": { "value": "48px" },
    "1000": { "value": "64px" },
    "1100": { "value": "80px" },
    "1200": { "value": "96px" }
  },
  "radius": {
    "none":  { "value": "0px" },
    "sm":    { "value": "2px" },
    "md":    { "value": "4px" },
    "lg":    { "value": "8px" },
    "xl":    { "value": "12px" },
    "2xl":   { "value": "16px" },
    "full":  { "value": "9999px" }
  },
  "elevation": {
    "0": { "value": "none" },
    "1": { "value": "0 1px 2px 0 rgba(0,0,0,0.05)" },
    "2": { "value": "0 1px 3px 0 rgba(0,0,0,0.10), 0 1px 2px -1px rgba(0,0,0,0.10)" },
    "3": { "value": "0 4px 6px -1px rgba(0,0,0,0.10), 0 2px 4px -2px rgba(0,0,0,0.10)" },
    "4": { "value": "0 10px 15px -3px rgba(0,0,0,0.10), 0 4px 6px -4px rgba(0,0,0,0.10)" },
    "5": { "value": "0 20px 25px -5px rgba(0,0,0,0.10), 0 8px 10px -6px rgba(0,0,0,0.10)" }
  }
}
```

### Exported CSS custom properties

```css
:root {
  /* Color — Blue */
  --color-blue-50:  #EFF6FF;
  --color-blue-100: #DBEAFE;
  --color-blue-200: #BFDBFE;
  --color-blue-300: #93C5FD;
  --color-blue-400: #60A5FA;
  --color-blue-500: #3B82F6;
  --color-blue-600: #2563EB;
  --color-blue-700: #1D4ED8;
  --color-blue-800: #1E40AF;
  --color-blue-900: #1E3A8A;

  /* Color — Gray */
  --color-gray-50:  #F9FAFB;
  --color-gray-100: #F3F4F6;
  --color-gray-200: #E5E7EB;
  --color-gray-300: #D1D5DB;
  --color-gray-400: #9CA3AF;
  --color-gray-500: #6B7280;
  --color-gray-600: #4B5563;
  --color-gray-700: #374151;
  --color-gray-800: #1F2937;
  --color-gray-900: #111827;

  /* Color — Red */
  --color-red-100: #FEE2E2;
  --color-red-300: #FCA5A5;
  --color-red-500: #EF4444;
  --color-red-700: #B91C1C;
  --color-red-900: #7F1D1D;

  /* Color — Green */
  --color-green-100: #DCFCE7;
  --color-green-300: #86EFAC;
  --color-green-500: #22C55E;
  --color-green-700: #15803D;
  --color-green-900: #14532D;

  /* Color — Yellow */
  --color-yellow-100: #FEF9C3;
  --color-yellow-300: #FDE047;
  --color-yellow-500: #EAB308;
  --color-yellow-700: #A16207;
  --color-yellow-900: #713F12;

  /* Color — Black / White */
  --color-white: #FFFFFF;
  --color-black: #000000;

  /* Font Size */
  --font-size-100:  12px;
  --font-size-200:  14px;
  --font-size-300:  16px;
  --font-size-400:  18px;
  --font-size-500:  20px;
  --font-size-600:  24px;
  --font-size-700:  30px;
  --font-size-800:  36px;
  --font-size-900:  48px;
  --font-size-1000: 60px;

  /* Font Weight */
  --font-weight-400: 400;
  --font-weight-500: 500;
  --font-weight-600: 600;
  --font-weight-700: 700;

  /* Line Height */
  --line-height-tight:   1.25;
  --line-height-snug:    1.375;
  --line-height-normal:  1.5;
  --line-height-relaxed: 1.625;
  --line-height-loose:   2;

  /* Spacing */
  --space-100:  4px;
  --space-200:  8px;
  --space-300:  12px;
  --space-400:  16px;
  --space-500:  20px;
  --space-600:  24px;
  --space-700:  32px;
  --space-800:  40px;
  --space-900:  48px;
  --space-1000: 64px;
  --space-1100: 80px;
  --space-1200: 96px;

  /* Border Radius */
  --radius-none: 0px;
  --radius-sm:   2px;
  --radius-md:   4px;
  --radius-lg:   8px;
  --radius-xl:   12px;
  --radius-2xl:  16px;
  --radius-full: 9999px;

  /* Elevation */
  --elevation-0: none;
  --elevation-1: 0 1px 2px 0 rgba(0,0,0,0.05);
  --elevation-2: 0 1px 3px 0 rgba(0,0,0,0.10), 0 1px 2px -1px rgba(0,0,0,0.10);
  --elevation-3: 0 4px 6px -1px rgba(0,0,0,0.10), 0 2px 4px -2px rgba(0,0,0,0.10);
  --elevation-4: 0 10px 15px -3px rgba(0,0,0,0.10), 0 4px 6px -4px rgba(0,0,0,0.10);
  --elevation-5: 0 20px 25px -5px rgba(0,0,0,0.10), 0 8px 10px -6px rgba(0,0,0,0.10);
}
```

**Naming convention reference** (keep this beside the source file):

| Category | Pattern | Example |
|---|---|---|
| Color | `color-{hue}-{step}` | `color-blue-500` |
| Font size | `font-size-{step}` | `font-size-300` |
| Font weight | `font-weight-{value}` | `font-weight-600` |
| Line height | `line-height-{name}` | `line-height-normal` |
| Spacing | `space-{step}` | `space-400` |
| Radius | `radius-{name}` | `radius-md` |
| Elevation | `elevation-{level}` | `elevation-2` |

---

## Pitfalls

**Pitfall 1: Tokenizing values you will never reuse**
The tell: your token catalog includes things like `card-footer-padding-bottom-mobile` as a primitive, or a one-off hex used in a single illustration.
Fix: Primitives are only the values that appear more than once or that belong to a defined scale. If a value is genuinely one-off, leave it local to the component. Tokens are not a mandate to name everything — they are a mandate to name shared decisions. Adding one-off values to the primitive set adds noise without adding leverage.

**Pitfall 2: Inconsistent naming across categories**
The tell: some tokens use hyphens, some use underscores, some omit the category prefix; some steps are named with padded zeros (blue-050), others are not (blue-50); some categories use numeric steps, others use t-shirt sizes within the same catalog.
Fix: Write down the naming convention before you author a single token, and review the full catalog against it before exporting. Inconsistency in naming is paid in confusion on every consumer interaction. It also signals that the catalog is not maintained with intention, which reduces the team's trust in it.

**Pitfall 3: Baking semantics into primitive names**
The tell: a token named `primary-blue` or `danger-red` or `text-dark` in the primitive tier.
Fix: Primitive names describe values, not purposes. `blue-600` is correct. `primary-blue` is a semantic name that belongs in the semantic layer. If you conflate them, you will hit a wall when you try to support multiple themes: your dark theme needs a different value for "primary blue," but your token is named after its purpose, which now forces a naming collision or a messy workaround. Keep primitives purely value-named — that separation is the foundation theming depends on.

**Pitfall 4: Too few steps in a color ramp**
The tell: a five-step ramp (100/300/500/700/900) where adjacent steps have a large perceptual gap, forcing consumers to use semantic tokens for what should be primitive variation, or to reach outside the catalog entirely.
Fix: Most hues need nine to eleven steps to give semantic and component layers sufficient granularity for backgrounds, borders, text, and hover states without gap-filling with magic numbers. If you find consumers hard-coding colors that fall between two ramp steps, your ramp needs more steps. Add them to the catalog; do not let them stay as magic numbers.

**Pitfall 5: Treating px values as cross-platform without a transformation step**
The tell: a token source that contains `"16px"` as a value, which then gets used directly on iOS (where points, not pixels, are the unit) or Android (where sp/dp are used), with the platform-specific string misinterpreted or stripped.
Fix: If you are delivering tokens to multiple platforms, store raw numeric values in the source and let the transformation step append the unit appropriate to each target. On web: `16px`. On iOS: `16` (points). On Android: `16sp`. The transformation tool handles this — your source file should not. Alternatively, if you are genuinely web-only for now, `px` in the source is fine, but document this assumption explicitly so the decision is visible when mobile platforms come into scope.

**Pitfall 6: Gaps and missing categories**
The tell: consumers of the primitive catalog regularly ask "is there a token for X?" and the answer is "no, just use whatever is close." Your token catalog is supposed to be exhaustive — if common design decisions fall outside it, the catalog is not doing its job.
Fix: Treat missing tokens as bugs, not edge cases. If a designer or developer needs to reach outside the catalog to express a valid design decision, add that value to the catalog. A gap in the primitive set always produces magic numbers downstream. Review the catalog when a new category of component is being built and check whether the primitives it needs are all present.

---

## Terms used

- **Design token** — A named design decision stored as platform-agnostic data instead of a hardcoded value, so one source feeds every platform.

- **Primitive token (global token)** — The raw, value-named tier of tokens (`blue-500`, `space-200`): a flat, exhaustive palette of colors, type, spacing, radii, and elevation. Names describe what the value is, not what it means in context.

- **Semantic token (alias token)** — A token named for its role (`color-background-danger`) that points at a primitive, forming the seam along which theming happens. Not the focus of this lesson — covered in Rung 3.

- **Token transformation** — Converting one structured token source into per-platform outputs (CSS custom properties, iOS constants, Android resources, etc.). Style Dictionary is one widely used tool for this. The concept is: one source, many targets, with a build step as the bridge.

- **CSS custom properties** — Native CSS variables (declared `--name: value` on a selector, consumed via `var(--name)`), the standard mechanism for delivering token values on the web at runtime.

- **Color ramp** — A graduated scale of a single hue from light to dark, with named steps (e.g., `blue-100` through `blue-900`), providing the raw color vocabulary for the semantic layer to draw from.

- **Type scale** — The set of font sizes (and related line heights and weights) defined as tokens, covering the full range of text levels the design system needs.

- **Spacing scale** — The set of spacing increments defined as tokens, typically following a base unit multiplied across steps, so all margin, padding, and gap values come from a shared vocabulary.

- **Elevation** — The visual depth of a surface, expressed through shadow tokens, running from flat through progressively higher "levels" of apparent depth.

- **Drift** — The slow divergence between design intent and shipped code, or between two teams solving the same problem differently. The core failure tokens exist to prevent.

- **Magic number** — A raw hardcoded value (hex, pixel count, etc.) in code or design that has no name, no documentation, and no traceable connection to the canonical source of that decision.

- **Aliasing** — Pointing one token at another (a semantic token at a primitive) so re-skinning means rebinding aliases rather than editing components. Previewed here; covered fully in Rung 3.

---

## Going deeper

**Read:** Survey a real-world token catalog — the Figma variables panel of any major design system that has been open-sourced (Material Design, Atlassian Design System, and Adobe Spectrum all publish their token structures publicly) to see how their primitive tiers are organized. Pay attention to naming patterns and ramp step counts.

**Practice:** Take an existing component in a codebase you work in and audit it for magic numbers: every hardcoded color, spacing value, font size, and border radius. Map each one to the token it should be referencing. If the token does not exist yet in your catalog, add it. This exercise will reveal gaps in your primitive set more vividly than any top-down planning exercise.

**Practice:** Write the full token source for a small design system — just two or three brand colors, a gray ramp, a type scale, a spacing scale, and radii — and then write a simple build script (even a Node script with no dependencies) that reads the JSON and emits a CSS custom properties file. Go through the full loop at least once manually before relying on a tool. You will understand the transformation concept at a much deeper level.

**Bridge to Rung 3:** You now have an exhaustive palette of named values. But a palette is not enough. A button cannot reference `blue-500` directly, because the moment you want a dark theme, `blue-500` might still look fine on a light background but catastrophically wrong on a dark one. What you need is a layer that says "the primary action background color is whatever value is appropriate for the current theme and mode" — and binds that to `blue-600` in light mode and `blue-400` in dark mode. That layer is the semantic token layer. Rung 3 covers the three-tier architecture (primitive → semantic → component), how aliasing works, and how naming tokens by role instead of value makes theming tractable.
