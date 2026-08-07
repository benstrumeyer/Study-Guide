# Design for Engineers: Tools

> The staff engineer's instrument panel for closing the design-to-code gap — the concrete instruments you use to read a spec, reproduce it exactly, prove it matches, and keep it from drifting, when there is no designer to ask.

This guide is not about a CLI. The domain is a *practice*: turning design decisions into faithful, accessible, consistent code. So "tools" here means the instruments that practice actually runs on — the inspect panel, the browser, the overlay, the contrast checker, the token pipeline, the accessibility auditor, the visual-regression harness — plus the checklists and dashboards that make judgment repeatable. Most of these you already have installed; the staff move is *using them like an instrument, not a toy*, and wiring the automatable ones into the pipeline **before** the drift shows up. The concepts these tools serve live in [./concepts.md](./concepts.md); the failure modes they help you diagnose live in [./debug.md](./debug.md).

## The toolbox at a glance

| Tool | What question it answers | When to reach for it |
| --- | --- | --- |
| Figma Dev Mode / Inspect panel | "What is the *exact* value the designer specified, and is it a system token or an ad-hoc literal?" | Every handoff, before you type a line of code (Rung 3) |
| Browser DevTools (Elements + Computed) | "What is my build *actually* rendering — the value I intended or the value that won?" | Whenever your output disagrees with your intent (all rungs) |
| Overlay / pixel-diff | "Does my build match the mock to the pixel, or is there sub-perceptual drift?" | Fidelity pass and design-QA gate (Rungs 4, 7) |
| Contrast checker | "Does this text/target meet the accessibility floor, in every theme?" | Any color decision, every token binding (Rungs 6, 9) |
| Keyboard + screen-reader pass | "Is this operable and announced for someone who never touches the mouse?" | Every interactive component (Rung 6) |
| Automated a11y auditor (axe-family) | "Which accessibility defects are machine-detectable so I stop wasting manual passes on them?" | CI gate + local pre-merge (Rungs 6, 7, 10) |
| Token pipeline (custom properties / theme object / generated tokens) | "Is this value coming from the system's vocabulary, or is a literal sneaking back in?" | Building inside a system, theming (Rungs 5, 10) |
| Visual-regression / screenshot testing | "Did a change move a pixel I didn't intend to move?" | Guarding a shipped surface over time (Rungs 7, 10) |
| Component workbench (isolated render harness) | "What does this component look like in *every* state and breakpoint the mock didn't show?" | State/edge coverage, QA (Rungs 6, 7) |
| Responsive/device emulation | "Does the layout hold at the widths the single frame didn't cover?" | Any reflow-capable screen (Rungs 4, 7) |
| The design-QA punch list (a template, not software) | "Have I checked every dimension, or just the ones my eye happened to catch?" | The gate before you call it done (Rung 7) |

## Core tools, deeply

### Figma Dev Mode / the Inspect panel

**What it is.** The read side of a design file: select any element and it surfaces measured spacing, type (family/size/weight/line-height/letter-spacing), fills and text color with opacity, border, corner radius, and shadow — plus, crucially, whether a value is bound to a *style/variable* (a real token) or typed ad hoc.

**How a staff engineer actually uses it.** Not to eyeball one element and copy its numbers. You read the file as a *structured document*: first find where the system lives — the file's styles, variables, and components — and reconstruct the scales (spacing, type, palette) before touching any single screen. You inspect to confirm which values are token-backed (mirror those into your own tokens) and which are hand-typed one-offs (treat those as *suspect* — possibly a designer mistake, possibly deliberate, always a question). You read auto-layout as flexbox intent and constraints as resize behavior, so you build with the right primitive instead of reverse-engineering the geometry with magic margins.

**One power move.** Before implementing anything, extract the file's *three scales and component inventory* into a one-page build spec. Now every screen is a lookup against a vocabulary you already own, not a fresh measuring exercise — and the ad-hoc values stick out precisely because they don't map to any scale.

**Its blind spot.** It shows you *one frame, one state, the happy path*. It cannot tell you the empty state, the 200-item state, the error state, the long-string overflow, the second locale, or whether an ad-hoc value is intentional. Everything the mock omits — which is most of the real component — is invisible here. That silence is the raw material for [./debug.md](./debug.md) and for pushing back ([./lessons/L08-pushing-back-on-design.md](./lessons/L08-pushing-back-on-design.md)).

### Browser DevTools — Elements + Computed

**What it is.** The ground truth of what your code actually renders: the live DOM, the cascade of rules that applied, and the *computed* value that won after inheritance, specificity, and the box model resolved.

**How a staff engineer actually uses it.** The Computed tab is the lie detector between *what you typed* and *what rendered*. When a gap looks wrong, you don't re-read your source and guess — you select the element and read the computed padding, then walk up the cascade to see which rule overrode yours. You use it to catch the classic design-to-code drift: a token that resolved to the wrong alias, an inherited line-height inflating your vertical rhythm, a `box-sizing` surprise turning a 16px pad into 16-plus-border, a font that fell back because the intended family never loaded (so your letter-spacing and metrics silently shifted).

**One power move.** When "it looks off by a few pixels but I can't see why," measure the *computed* value against the spec value directly in DevTools rather than trusting your source. Nine times out of ten the source says 16 and the computed says something else — inheritance, box-sizing, a transform, or a subpixel rounding — and the tool hands you the culprit in one click.

**Its blind spot.** It tells you what *is*, never what *should be*. It has no opinion about the design; a perfectly rendered wrong value looks identical to a right one. Pair it with the spec (Inspect) and the mock (overlay) or you're just admiring your own drift at high resolution.

### Overlay / pixel-diff

**What it is.** Putting your build and the mock in the same coordinate space — a semi-transparent overlay, a side-by-side at identical width, or an automated pixel-diff that highlights every changed pixel — so drift becomes *visible* instead of *felt*.

**How a staff engineer actually uses it.** As the enforcement mechanism for the core doctrine that *each value is a contract, not a suggestion*. The human eye reliably misses a 15px-that-should-be-16, a `#5a5a5a`-that-should-be-`#5b5b5b`, a 12px gap that should be 16 — yet twenty such near-misses aggregate into "this just isn't the design." You overlay to convert that vague verdict into a specific, ranked punch list. You reach for it exactly where precision is load-bearing (type size, spacing rhythm, brand color) and where your eye has already failed you once.

**One power move.** Diff at the *same* rendered width the mock was designed at, then step through breakpoints — because a build that overlays clean at 1440 can be visibly wrong at 375, and that mismatch is where "looks fine on my machine" ships broken.

**Its blind spot.** It only compares against what the mock *contains*. It cannot flag a missing state, a keyboard trap, a contrast failure, or a wrong layout primitive that happens to look right on static content and collapses the moment content changes. Pixel-perfect against a static frame is necessary, not sufficient.

### Contrast checker

**What it is.** A calculator for the contrast ratio between two colors against the accessibility thresholds, so "is this readable?" stops being a vibe.

**How a staff engineer actually uses it.** At the *token* layer, not the pixel layer. You verify contrast for each semantic color pairing (text-on-surface, text-on-accent, disabled, placeholder) once, when you define the palette — then every component that consumes the role inherits a checked value. The trap is theming: a pairing that passes in light mode can fail in dark, because dark mode is not "invert the light tokens," it's a *separate* palette that must be re-verified. You check both.

**One power move.** Bake the check into the palette-derivation step (Rung 9): when you pick a neutral ramp and an accent, verify every intended pairing *before* building anything, so no component can be built on a failing color in the first place. Fixing contrast after the surface is built is a re-skin; fixing it in the ramp is an edit.

**Its blind spot.** It measures the pairing you feed it. It knows nothing about the pairing that actually renders — text over a gradient, over an image, over a hover state, or a disabled color you never thought to check. It also can't see target size, focus visibility, or the non-color half of the accessibility floor.

### Keyboard + screen-reader pass

**What it is.** Operating your component with the mouse physically unavailable — Tab to reach it, Enter/Space to activate, arrow keys where a pattern implies them — and listening to how a screen reader announces it.

**How a staff engineer actually uses it.** As a *behavioral* test the mock literally cannot specify. You tab through the whole flow and confirm: every interactive thing is reachable, the focus order is sane, the focus indicator is *visible* (not the default the reset killed), nothing traps you, and each control announces a name and its state. This is where "use the native element" pays off — a real `<button>` is focusable, operable, and announced for free, while a clickable `<div>` fails all three and forces you to reconstruct them by hand with ARIA you'll get subtly wrong.

**One power move.** Do the keyboard-only pass *first*, before any screen reader — if you can't operate it with the keyboard, the screen-reader result doesn't matter yet, and keyboard failures are faster to find and usually the same root cause (wrong element, missing focus management).

**Its blind spot.** It's manual, subjective, and doesn't scale — you can't run it on every PR by hand, and it won't catch machine-detectable defects (missing alt, bad contrast, duplicate ids) faster than an automated auditor will. Use it for the *behavioral* correctness a machine can't judge, and delegate the mechanical checks to the auditor below.

### Automated a11y auditor (axe-family)

**What it is.** A rules engine that scans rendered output for the machine-detectable slice of accessibility defects — missing names, insufficient contrast, invalid ARIA, missing labels, structural problems — and reports them as concrete, located findings.

**How a staff engineer actually uses it.** To *stop spending manual attention on the mechanical checks* so the manual pass can focus on behavior (focus management, announcement quality, operability) that machines can't judge. You run it in the component workbench during development and wire it into CI as a gate, so a regression that reintroduces a missing label or a contrast failure fails the build instead of reaching a user. Staff judgment is knowing its ceiling: automated tools catch a meaningful fraction of issues, not all of them, so a green auditor is a floor, not a certificate.

**One power move.** Gate on it in CI at the component level, not just the page level — catching the defect in the isolated component is where it's cheapest to fix and where it can't hide behind the rest of the page.

**Its blind spot.** It only finds what rules can express. It will pass a control that's perfectly labeled but keyboard-inoperable, a focus order that's technically valid but nonsensical, or a name that's present but meaningless. It cannot tell you whether the experience is *good* — only whether it's not obviously broken in the ways rules encode.

### Token pipeline

**What it is.** The mechanism that carries named design decisions from a source of truth into code as consumable variables — CSS custom properties, a theme object, or a generated token file — with the two-tier structure of *primitive* tokens (raw values like `space-4`, `blue-500`) and *semantic* tokens that name a role and alias a primitive (`color-text-link → blue-500`).

**How a staff engineer actually uses it.** As the thing that makes consistency *not depend on your memory*. Components consume roles (`--color-text-muted`, `--space-4`), never literals, so theming is a re-pointing of aliases rather than a hunt-and-replace across the codebase, and dark mode / a second brand becomes a token swap that touches no component CSS. At the team scale (Rung 10) the same token source feeds *both* the design tool and the code, so a renamed color can't drift between the two. You watch for the smell of a raw literal creeping back in — that's the leak that reintroduces drift.

**One power move.** Enforce "no raw literals in component code" the same way you'd enforce any invariant — a lint rule or review checklist item — because the moment one hardcoded hex survives, the theming guarantee is a lie and you won't discover it until the re-skin.

**Its blind spot.** Tokens guarantee *consistency*, not *correctness*. A semantic token pointing at the wrong primitive is faithfully wrong everywhere it's consumed — the pipeline will happily propagate a mistake with perfect discipline. And it says nothing about whether the *value* was right; garbage in the source is garbage in every component.

### Visual-regression / screenshot testing

**What it is.** An automated harness that renders components/screens to images and diffs them against approved baselines, flagging any pixel that moved.

**How a staff engineer actually uses it.** To defend a *shipped* surface over time — the Rung 10 problem where drift accumulates across people and quarters. A CSS change three files away that nudges your card's shadow, a token re-point that shifted a hundred components, a dependency bump that changed a default: these are invisible in a diff of the source but obvious in a diff of the pixels. You review the flagged changes and either accept them as intended (update the baseline) or fix them.

**One power move.** Pin the baselines at the *states and breakpoints the mock never showed* (empty, error, narrow width), because those are exactly the surfaces no human re-checks manually and therefore where silent drift lives longest.

**Its blind spot.** It's noisy and it's dumb: it flags intended changes as loudly as regressions, it can't tell you *why* a pixel moved, and font-rendering or anti-aliasing differences across environments generate false positives that erode trust in the gate. It guards against *change*, not against *wrongness* — a baseline captured from a wrong build locks the wrongness in.

### Component workbench (isolated render harness)

**What it is.** A place to render a single component in isolation, in every state and at every width, decoupled from the app's data and routing.

**How a staff engineer actually uses it.** As the antidote to "the mock showed one state so I built one state." You enumerate hover, focus, active, disabled, loading, error, selected, empty, overflow, and each breakpoint — and render them side by side so the gaps in the mock become visible and buildable. It's also where the a11y auditor and keyboard pass run cheapest, because the component is alone and every state is reachable without navigating the app to reproduce it.

**One power move.** Drive it with *hostile* data — the longest realistic string, zero items, two hundred items, a right-to-left locale — because the states that break are the ones nobody thought to mock, and the workbench is where you find them before a user does.

**Its blind spot.** Isolation hides integration failures: a component that's flawless in the workbench can break on real data shapes, real async timing, or real layout context it never saw alone. It proves the component is right in a vacuum, not that it's right in the app.

## Choosing under pressure — which tool first

**"I have a fresh Figma handoff and a deadline."** Inspect first, and resist the urge to start coding. Reconstruct the three scales and the component inventory into a build spec *before* implementing — the ten minutes spent extracting the system saves you the hours of drift and designer-pings that eyeballing costs. Only then open your editor.

**"It looks off but I can't say why."** Browser DevTools Computed tab first, to separate *what you rendered* from *what you intended* — then overlay against the mock to convert the vague "off" into a ranked list of specific value drifts. Do not start tweaking values by feel; that's how you trade one near-miss for another.

**"This interactive component is due and I've only built the default look."** Component workbench first, to make every missing state visible, then the keyboard pass to prove operability, then the a11y auditor for the mechanical floor. The mock is the *least* of what ships; the states it omitted are the actual work.

**"A change went out and something looks wrong on a screen I didn't touch."** Visual-regression diff first if you have baselines — it localizes the moved pixels immediately. No baselines? DevTools to find the computed value that changed, then walk the cascade / token graph back to the edit that moved it. See the bisection strategies in [./debug.md](./debug.md).

## Setup that pays rent

The staff move is that the incident — the drift, the failed audit, the broken breakpoint — is *not* the time to install the instrument. You wire the automatable checks into the pipeline while things are calm, so the next regression trips a gate instead of reaching a user.

- **Stand up the token pipeline before you build the second screen.** Primitive and semantic tiers, components consuming roles only, and a lint rule that rejects raw literals. Retrofitting tokens onto a hardcoded codebase is a migration; starting with them is free. This is what makes theming a swap instead of a rewrite ([./lessons/L05-consuming-design-tokens.md](./lessons/L05-consuming-design-tokens.md)).
- **Verify contrast at palette-definition time, both themes.** Check every semantic pairing when you pick the ramp and accent, and re-check the dark palette as its own thing. A failing color caught in the ramp is one edit; caught after the surface is built it's a re-skin.
- **Put the a11y auditor in CI as a gate, at the component level.** So a reintroduced missing-label or contrast regression fails the build. Green is your floor; the manual keyboard/screen-reader pass covers the behavior the rules can't.
- **Capture visual-regression baselines at the omitted states and breakpoints.** Empty, error, loading, narrowest width — the surfaces no human re-checks by hand — so silent drift on them fails loudly.
- **Write the design-QA punch-list template once and make it the gate.** Spacing, type, color, alignment, every state, at least two breakpoints, motion, and the accessibility floor — a checklist that catches what a glance misses and lets you audit a teammate's build with findings precise enough that a junior can fix them without a conversation ([./lessons/L07-design-qa.md](./lessons/L07-design-qa.md)).
- **Keep a component workbench that renders every state.** So state and breakpoint coverage is the default path, not an extra step you skip under deadline.

## See also

- [./concepts.md](./concepts.md) — the ten-rung ladder these tools serve
- [./debug.md](./debug.md) — diagnosing UI drift and the failure modes this instrument panel helps you catch
- [../design-systems/_index.md](../design-systems/_index.md) — the token source-of-truth and component library these tools plug into
- [../accessibility/_index.md](../accessibility/_index.md) — the floor the contrast checker, auditor, and keyboard pass enforce
- [../ui-visual-design/_index.md](../ui-visual-design/_index.md) — the design decisions the four levers and inspect panel read out
