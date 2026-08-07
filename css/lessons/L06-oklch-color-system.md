# oklch palette generator

> CSS has a new color space — oklch — that makes "equal lightness" actually mean equal perceived brightness, enabling palette generation that hsl was never able to reliably do.

## Intuition

Imagine a paint mixer that guarantees: "every paint labeled brightness 50 will look equally bright to your eye, regardless of the color." That's oklch. The old mixer (hsl) labeled things "50% lightness" but yellow at 50% looks almost white while blue at 50% looks much darker — the label lied about perception.

oklch labels reflect how your visual system actually weighs brightness across hues. The payoff: you can generate a 10-shade palette by changing lightness alone and every shade will feel like a real lightness step — no yellow blowing out, no blue going muddy.

## What's actually happening

CSS Color Level 4 introduced three perceptually-uniform spaces. **oklch** is the most practical:

```
oklch(L% C H)
  L = lightness   0%–100%   (perceptually uniform)
  C = chroma      0–~0.37   (colorfulness; 0 = gray)
  H = hue angle   0–360     (the color wheel)
```

**Why oklch beats hsl for palettes:**
In hsl, `hsl(60 70% 50%)` (yellow) is perceived as much lighter than `hsl(240 70% 50%)` (blue) even though both are `L=50%`. oklch's L axis is calibrated to the OKLAB perceptual model, so `oklch(55% 0.18 60)` and `oklch(55% 0.18 240)` really do look like equal lightness.

**`color-mix()` in a perceptual space:**

```css
color-mix(in oklch, oklch(55% 0.18 220), white 60%)
```

This blends toward white *through the oklch space*, not through the sRGB cube — so midpoints look like midpoints instead of going grey or brown. You can also write relative colors:

```css
oklch(from var(--base) calc(l + 0.15) c h)
```

That shifts just the lightness of `--base` by `+0.15` — a live relative color modification, no JS required.

**Subgrid:** When a grid container sets `display: grid` with named columns, child elements that themselves use `display: subgrid` can opt into *those same column tracks* instead of creating new tracks. The result: cells in different rows snap to shared column boundaries without knowing each other's widths. The swatch row and the label row become perfectly aligned without fixed sizes.

## Walkthrough

The demo has four interactive sections.

**Hue and chroma sliders** — Hue rotates around the oklch color wheel (0–359°). Chroma controls saturation; dragging it to 0 gives neutral grays. The hue slider's gradient background is itself drawn with oklch colors so you see the actual perceived hue distribution, not an sRGB hue wheel.

**Presets** — Six named hues (Sky 220°, Mint 160°, Coral 20°, Violet 290°, Gold 85°, Rose 5°) snap the slider to a known color. Each preset circle is rendered with `oklch(55% chroma hue)` in real time, so it reflects your current chroma.

**Palette swatches** — Ten shades from step 5 (near-white) to step 90 (near-black). Each shade uses `color-mix(in oklch, base, white/black N%)` — lighter shades mix toward white, darker ones toward black. Click any swatch to copy its `color-mix()` expression to the clipboard. The "Copy CSS vars" button copies all ten as a `:root { --color-N: … }` block, ready to paste into your stylesheet.

**Subgrid toggle** — When enabled, the swatch grid switches from a simple flexbox row to a proper CSS grid with `gridTemplateColumns: repeat(10, 1fr)`. Swatches fill row 1 and labels fill row 2 in the *same column tracks*. This demonstrates subgrid's core value: two sibling rows share column alignment without fixed widths. You can verify the alignment by resizing the panel — both rows reflow together.

**oklch vs hsl comparison** — A side-by-side strip showing 12 hues at "equal lightness" in oklch and hsl. The oklch row should look like equal brightness across all hues. The hsl row will show yellow and green blowing out while blue and purple look comparatively dark — this is the classic hsl lightness problem that oklch solves.

**Generated CSS** — The live `:root { }` block updates in real time as you adjust the controls. Every value uses `color-mix(in oklch, …)` so the output is native CSS that works in any modern browser without a preprocessor.

## Tools

- **`oklch()` function** — Native CSS color in the perceptually-uniform OKLab space; use it everywhere you previously used `hsl` for palette work and theming.
- **`color-mix()` function** — Mix two CSS colors in any color space (`in oklch`, `in srgb`, etc.); use it for hover states, disabled states, or generating shade scales without JS.
- **Relative color syntax (`oklch(from var(--base) l c h)`)** — Derive a color from a CSS variable by overriding individual channels; use for theme variants, focus rings, and tints that stay in sync with a single brand token.
- **CSS subgrid (`display: subgrid`)** — A grid child that re-uses its parent's tracks instead of creating its own; use when sibling rows or columns need aligned cells without hardcoding widths.
- **Chrome DevTools → Elements → Styles panel** — Hover any `oklch()` or `color-mix()` value to open the color picker; it shows the picker in oklch space so you can tweak L/C/H visually.
- **Chrome DevTools → Rendering → Show paint flashing** — Confirm that pure oklch color changes do not trigger layout (they shouldn't); use when auditing repaint cost of dynamic theming.
- **`@supports (color: oklch(0 0 0))`** — Feature-detect oklch support in CSS; provide an `hsl` fallback inside the `@supports not` block for Safari < 15.4 or older Edge.
- **Firefox DevTools → Inspector → color format toggle** — Convert displayed colors between oklch, hsl, and hex in the inspector panel; useful when comparing design-tool output to computed CSS.
