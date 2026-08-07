# Multi-brand token distribution

> One JSON file is the source of truth for every color, radius, and type scale across every brand and every platform — Style Dictionary transforms it so no engineer hand-edits platform-specific files.

## Intuition

Picture a clothing company that sells under three brand labels — each label has its own signature color, font, and corner style. Behind the scenes, one team manages a master fabric-and-trim catalog. When they switch the flagship brand's blue from cobalt to indigo, that decision flows automatically to every garment tag, every store display, and every website — not because someone updated each one individually, but because everything was stitched to the catalog, not to a hand-copied swatch.

That catalog is your **design token file**. Style Dictionary is the machine that reads it and cuts platform-specific swatches: CSS custom properties for the web, a JS object for React Native, Swift color literals for iOS, XML resources for Android. You edit the catalog once; every consumer gets the correct swatch automatically.

## What's actually happening

**Design tokens** are the atomic decisions in a design system: "brand primary is #6366f1", "corner radius large is 12px". They are named, versioned values — not hard-coded hex strings scattered across components.

A **three-tier hierarchy** governs how tokens flow:

1. **Primitive tokens** — raw values. `palette-indigo-500: #6366f1`. These never appear in component code.
2. **Semantic tokens** — intent-mapped aliases. `color-brand: {palette-indigo-500}`. These are what a component references.
3. **Component tokens** — optional per-component overrides. `button-bg: {color-brand}`. Components consume semantic or component tokens only.

This hierarchy is what makes multi-brand work: swapping a brand means repointing the semantic layer — primitive values change, but every component still asks for `color-brand` and gets the right answer without modification.

**Style Dictionary** is the transform pipeline (Amazon, open source) that reads a token JSON tree and runs configurable _transforms_ + _format_ templates to emit any output format. A transform normalizes a value for a target (e.g., `px` to `pt` for iOS); a format template emits the file shape (`:root { … }`, `module.exports = { … }`, `@color-brand: …;`). Running `style-dictionary build` in CI generates all platform files from the single source — engineers never edit the generated files.

**Token governance** at the org level means:
- The token JSON lives in one repo (or package). Platform teams consume it as a versioned dependency.
- A PR that changes a semantic token triggers a diff review by design leadership before merge.
- Breaking changes (renaming a token) go through a deprecation cycle: the old name emits a warning for one release, then is removed.
- CI runs `style-dictionary build` and commits (or publishes) the generated files — no manual step.

## Walkthrough

The PoC simulates the full pipeline in the browser, without a real Style Dictionary build step, so you can interact with every layer.

**Brand picker (top left)** — Three presets (Acme, Bloom, Forge) each represent a distinct brand with its own color palette, radius scale, typography choices, and spacing. Switching brands replaces the entire token source and re-runs both transforms immediately.

**Color token editor** — Each `color-*` token shows a color swatch you can click to open the native color picker, and a hex value you can click to type a value directly (any CSS color string). Every edit immediately re-renders the live preview and the generated output. This is exactly what happens in a real pipeline when a designer opens the token JSON and changes a value.

**Radius quick-view** — Four boxes show the radius tokens rendered as shapes. Acme is sharp-modern, Bloom is pill-heavy, Forge is nearly square. The same `border-radius` token drives every component in the preview — changing brand changes the aesthetic globally.

**Typography preview** — Three text specimens (heading, body, caption) render with the brand's font family, sizes, and weights, sourced from `typography-*` tokens. Bloom's Georgia and Forge's IBM Plex Mono make the "one source, different personality" principle visible immediately.

**Live component preview (right)** — A card with a primary button, secondary button, and badge consumes only semantic tokens (`color-brand`, `color-surface`, `radius-lg`, etc.) via inline styles. It never references a brand name or a primitive value. Swap Acme for Forge and the card goes from soft indigo to sharp amber with no component code changed — the token swap did all the work.

**Platform toggle + generated output** — Switch between "Web (CSS)" and "RN (JS)" to see what the Style Dictionary transform would emit for each platform:
- Web: `:root { --color-brand: …; --radius-lg: …; … }` — consumed via `var(--color-brand)` in CSS.
- React Native: `export const tokens = { colorBrand: '…', radiusLg: '…', … }` — imported and used as a JS object (RN has no CSS cascade).

The key observation: same token names, same values, different shape. The transform pipeline is the only thing that knows the shape; components only know the semantic name.

**Copy button** — Copies the generated output to the clipboard. In a real workflow you'd run `style-dictionary build` instead, but the output format is identical.

**Token distribution pipeline (bottom)** — A one-line diagram showing the fan-out: one `tokens.json` → Style Dictionary → CSS vars + RN JS + iOS Swift + Android XML. The last two are not implemented in this PoC (they'd require a real build step) but are shown to complete the mental model.

**Governance note** — Explains the primitive → semantic → component tier constraint that makes multi-brand safe. Memorize this: if a component ever references a primitive token, the multi-brand swap will break it.

## Tools

- **Style Dictionary** — the open-source transform + format pipeline (by Amazon). Configure it with a `config.json` that maps token files to output platforms; run `style-dictionary build` in CI. Use it whenever you need to distribute tokens to more than one platform or format.
- **React (useState / useMemo)** — drives the live token editor and regeneration; `useMemo` ensures CSS and RN output are only recomputed when `tokens` changes, not on every render.
- **CSS custom properties (`var()`)** — the web platform's native token mechanism. Defined on `:root`, inherited by all elements, overridable per subtree for per-brand or per-theme scoping. Use in every web component instead of hard-coded values.
- **Chrome DevTools → Elements → Computed tab** — shows the resolved value of every `var()` on a selected element. Use it to verify the right token value is flowing through after a brand switch.
- **Chrome DevTools → Elements → Styles tab** — shows which CSS rule set a custom property and where it's inherited from. Use it to debug specificity conflicts between `:root` and a scoped override.
- **Style Dictionary Playground (`styledictionary.com`)** — a browser-based editor where you can paste a token JSON and see all output formats side by side. Use it to prototype new transforms without a local build.
- **Theo / Cobalt UI** — alternative token pipeline tools worth knowing: Theo (Salesforce, older), Cobalt (newer, TypeScript-first). Compare to Style Dictionary when evaluating pipeline tooling for an org.
- **W3C Design Token Community Group format** — the emerging standard JSON schema (`$value`, `$type`, `$description`). Style Dictionary v4 supports it natively. Use it so your token file is tool-agnostic and the format can be consumed by Figma plugins directly.
- **Figma Tokens / Token Studio plugin** — syncs a Figma design file's color, type, and radius styles to a token JSON in a Git repo. Use it to close the designer↔engineer loop so both work from the same source of truth.
- **`color-mix()` + `oklch`** — modern CSS for generating tints/shades from a single brand hue without pre-computing every swatch. Combine with custom properties to make `--color-brand-light: color-mix(in oklch, var(--color-brand) 40%, white)` — the tint is derived automatically when the brand color changes.
