# Figma ↔ Code Parity

> **The original sin of design systems is the color that moved in Figma but not in code.** Parity is not a feature you ship once — it is a maintained equilibrium between two renderers of one shared model.

**Tier:** Advanced  ·  **Lesson handle:** A documented token-and-component sync setup naming the authoritative direction, a one-to-one mapping table from Figma variants/properties to code props, and a written process for detecting and reconciling drift.

---

## Intuition

Imagine a film production company that keeps two projectors running simultaneously — one for critics and one for the general public. Both projectors are supposed to show the same movie. The reels were identical when the project launched. But over the course of six months, someone spliced a new scene into the critic reel, and someone else color-graded a few frames on the public reel. Nobody told the other team. Now critics are reviewing a slightly different film than what audiences paid to see.

That is the relationship between Figma and your codebase when you let them drift.

The projector analogy runs deep. A projector does not invent the film — it renders it. The film is the authoritative source: script, color timing, sound mix. Both projectors take the same reel and produce the same image on the wall. If the film is right, both projectors agree automatically. If someone edits only one reel, the two walls show different movies.

Figma and the codebase are two projectors. The film — the shared model — is your tokens, your component structure, and your variant definitions. When the model is right and both sides faithfully render it, designers and engineers are looking at the same wall. The danger is not that one projector is "wrong." The danger is that no one is maintaining the reel.

This is the conceptual unlock of rung 7: stop thinking about design handoff as a translation step — designer produces a thing, engineer re-implements it — and start thinking about it as two rendering pipelines pointed at one authoritative source. The work at this rung is engineering that source and the pipelines, not managing the translation.

---

## What's actually happening

### The two-renderer model

When a senior engineer hears "design system," they often think of a component library. When a senior designer hears it, they often think of a Figma library. Both are partially right and both are missing the point. The design system is neither the Figma file nor the npm package. It is the shared model that both of those things are supposed to render faithfully.

That shared model has three layers:

1. **Tokens** — the raw design decisions (colors, type, spacing, radii, motion). These are the most granular unit of shared meaning. A color decision that lives in both Figma and code as the same named, valued entity is one decision in one place. A color that was typed by hand in Figma and also hardcoded in a CSS file is two independent decisions that happen to agree today and will diverge tomorrow.

2. **Component structure** — the anatomy of each component: what parts it has, what states each part can be in, what props or properties control those states. A Button has a label, an optional leading icon, an optional trailing icon, and a loading indicator. That structure is the same whether you are looking at it in Figma or reading the component's TypeScript props.

3. **Variant definitions** — the enumerated set of named combinations a component can take. Button has variants (primary, secondary, destructive), sizes (small, medium, large), and states (default, hover, focus, disabled, loading). Every entry in that list should map exactly to both a Figma component property and a code prop.

When all three layers are in sync, the design tool and the codebase agree. When any layer drifts, the system is showing two different films.

### Authoritative direction: who leads and who follows

The most important architectural decision in Figma–code parity is deceptively simple: **pick a side**. Pick one side of the sync as authoritative and document it. Every team that hasn't made this decision explicitly is, by default, hand-mirroring, which means both sides are simultaneously authoritative and neither is trustworthy.

There are three real options, and each has a legitimate use case:

**Design leads, code follows.** The Figma file is the source of truth for visual decisions. Tokens live in Figma as variables and styles. Engineers pull token values from Figma-generated artifacts. Component variants are added to Figma first; the code component is updated to match. This model works well when the design team is large and fast-moving and engineers are in a keep-up role.

**Code leads, design follows.** Token values are defined in code (typically a structured data file like JSON or TypeScript constants) and exported into Figma via a sync pipeline. New component props are added to code first; the Figma component is updated to mirror them. This model works well when engineers drive the system and the design team is smaller or more execution-focused.

**Neutral source, both follow.** Token definitions live in a format neither Figma nor code owns — a structured JSON or YAML file in a repository — and both are consumers of that source. A transformation pipeline generates both the Figma variables import and the code token artifacts from the same file. This is the most rigorous model and the most setup-intensive.

None of these is universally correct. What is universally wrong is not deciding. If you never write down which side leads, you will have two teams each making changes and each assuming the other side will follow, and you will discover the mismatch the day a developer inspects a Figma file and finds a color they don't recognize.

Write this down. Put it in your design system's README. "Tokens are authored as [format] in [location]. Figma variables are generated from that source. Any change to a token value must start there, not in Figma." That one paragraph prevents months of drift.

### Token sync: Figma variables and styles

Figma supports two mechanisms for holding design-token values inside the tool: **styles** (color, text, effect, and grid styles) and **variables** (a newer, more structured mechanism supporting multiple modes and type-scoped collections). For the purposes of sync, the key characteristic is that both can be programmatically read and written, not just manually edited.

The token sync pipeline — whatever form it takes — does one job: it takes the authoritative token definitions and propagates them into both Figma and code without requiring a human to manually mirror the change. The pipeline is the reel. Without it, every token change requires two manual edits, and the second edit will sometimes be forgotten.

A minimal pipeline looks like this:

- Tokens are stored as a structured data file (commonly a nested JSON or a TypeScript object) in version control.
- A build step transforms that source into per-platform outputs: CSS custom properties for web, iOS/Android equivalents if needed, and a format importable into Figma.
- The Figma-bound artifact is either pushed via a plugin or pulled by a team member who runs the sync step before any design review.
- The code-bound artifact is published as part of the system's package.

```mermaid
sequenceDiagram
    participant Source as Token source, JSON
    participant Pipeline as Build pipeline
    participant Figma
    participant CSS as CSS custom properties

    Source->>Pipeline: Token author edits value, opens PR
    Pipeline->>Pipeline: Run token transformation
    Pipeline->>Figma: Push updated variables
    Pipeline->>CSS: Emit updated custom properties
    Note over Figma,CSS: Both renderers update from one source, no manual mirroring
```

*One edit to the source propagates to both renderers through the pipeline, not through a human remembering two places to edit.*

There are qualitative categories of tooling that support this pipeline — token-management tools, style-dictionary-style transformers, and Figma plugins that can import and export variable collections — but the right choice depends on your stack, your team's skills, and how frequently tokens change. What matters architecturally is that the pipeline exists and is automated enough that humans are not the sync mechanism.

A critical practical point: Figma variables support modes natively. A variable collection can define "light" and "dark" modes, with different values for each. This maps directly to the semantic token layer — a token like `color-background-surface` has one value in light mode and another in dark. If your pipeline writes into Figma variables properly, your design team gets mode-switching in Figma for free, and it stays in sync with what the code produces at runtime.

### Component parity: variant-to-prop mapping

Tokens are the foundation, but components are where designers and engineers collide most visibly. The failure mode here is subtle: the component exists in both Figma and code, it looks roughly similar, but the set of available states is different in each place. Design has a "destructive" variant; code only has "primary" and "secondary." Code has a "loading" state; Figma doesn't model it. Figma has a "dense" size option that someone added last quarter; code never got the memo.

The fix is a literal mapping table. For every component in the system, you enumerate:

- Each Figma component property and its values
- The corresponding code prop and its type/values
- A status column: Matched / Design-only / Code-only / Value-mismatch

This table is not documentation for its own sake — it is the operational artifact that makes drift visible. When it is current, you can see mismatches at a glance. When it falls out of date, you update it as part of every component change (both Figma and code).

The one-to-one principle deserves emphasis: every Figma property value should map to exactly one code prop value, and every code prop value should map to exactly one Figma property value. There should be no Figma variants that exist "for reference only" with no code equivalent. There should be no code props that have no visual representation in Figma. When you find one of these, it is a drift item that needs resolution — either build the missing side, or explicitly deprecate and remove the side that shouldn't exist.

Naming matters here in a way that trips up even experienced teams. Figma properties and code props do not have to have identical names — a Figma property called "Style" can map to a code prop called `variant`. What they must have is a documented, stable correspondence. If Figma calls the values "Filled" and "Outlined" but code calls them `"primary"` and `"secondary"`, that is fine as long as the mapping is written down. What kills you is when someone renames the Figma values to "Primary" and "Secondary" thinking they're aligning with code, but doesn't update the mapping table, and now the names match but the semantics are ambiguous and the pipeline breaks.

### Handoff and sync tooling: qualitative reality

There is a category of tooling that aims to close the loop between design and code — tools that inspect Figma files and output code-aligned measurements, that compare a rendered component against a Figma frame and highlight discrepancies, that automate the round-trip of tokens. These tools exist, they improve over time, and they solve real problems.

The key thing to understand about all of them is that **they amplify your model, they don't replace it**. A tool that syncs tokens between Figma and code will sync whatever is in your token file into Figma — including a badly named token, a missing alias layer, or a primitive value where a semantic one belongs. A tool that detects parity violations will surface the violations you've thought to define, and miss the ones you haven't. A tool that auto-generates code from a Figma component will produce code shaped by the structure of your Figma component — if the Figma component was built inconsistently, the generated code will be inconsistent.

The model — the decisions about authoritative direction, token naming, variant mapping — has to come from you. The tooling operationalizes the model at scale. Plan your model first, then pick tooling that fits it. Never let the affordances of a specific tool dictate the shape of your token architecture.

### Detecting drift

Drift is the gap between what one side says and what the other side renders. It accumulates in four common patterns:

**Pattern 1: Design-only variant.** A designer adds a new "inverse" variant to the Button Figma component for use on dark backgrounds. It looks great in the file. Six months later, an engineer tries to use it and finds it doesn't exist in code. Every product team using that component has been re-implementing an ad-hoc inverse style locally.

**Pattern 2: Code-only prop.** An engineer adds a `compact` size to the Badge component to satisfy a density requirement in a data table. The Figma component is never updated. Designers keep spec'ing standard-size badges in dense contexts; the product ships compact; the design file never reflects reality.

**Pattern 3: Token renamed on one side only.** The color `blue-action-500` gets renamed to `color-action-primary` in the token file as part of a naming convention cleanup. The CSS custom property is regenerated and deployed. The Figma variable is not updated. Now the design file is hardcoded to a name that no longer exists in code, and every new frame that references it is disconnected from the live token.

**Pattern 4: Component exists in code, never published to library.** An engineer builds a DateRangePicker for a high-priority feature. It is solid, accessible, and tested. It is never added to the Figma component library. Designers build their own version over and over. Three product teams have three different date pickers in production.

None of these patterns require malice or negligence. They are the natural result of two fast-moving teams working independently. The answer is not "be more careful" — it is detection infrastructure.

Detection can be as lightweight as a standing agenda item: once a sprint, someone walks the variant mapping table and flags anything that has diverged. It can be as automated as a CI step that compares the published Figma variable collection against the token source file and fails if they differ. The right level depends on the pace of change in your system, but the key is that drift is caught at the moment of divergence, not six months later.

### Parity as maintained equilibrium

The phrase "Figma–code parity" can mislead teams into thinking it is a project that completes. It is not. It is a state you maintain, like code coverage or test reliability. The moment you stop tending it, drift begins again.

The practical implication is that your reconciliation process should be as routine as your release process. Every new component ships with both a Figma component and a code component, with the mapping table updated before the component is considered done. Every token change goes through the pipeline, not through manual edits on one side. Every designer who creates a new component property does it in coordination with the engineer who will add the corresponding prop.

The spectrum from worst to best looks like this:

**Manual mirroring.** Each side is maintained by its owner. No pipeline. Changes propagate when someone remembers to do it. Drift is constant, detected late, and resolved through one-on-one conversations. Most teams start here.

**Token sync only.** The token pipeline is automated; component variants are still maintained separately. Tokens stay in sync; component parity drifts. Significantly better than nothing; still has a large category of mismatches.

**Full bidirectional component and token sync with drift checks.** The pipeline covers tokens. The variant mapping table is maintained as a first-class artifact. Drift detection runs on some cadence — automated or process-based. Reconciliation is a defined step in the contribution workflow. Parity is a property the system actively holds, not a state it fell into by luck.

Getting from manual mirroring to full sync is not a single project. It is a sequence of investments, and each step is worth making even before the next step is in place.

---

## The workflow (copy this)

Use this sequence when establishing or auditing Figma–code parity for your system.

**Step 1: Declare authoritative direction.**
Write down, in your system's root README or CONTRIBUTING.md, which side leads for tokens and which side leads for components. Include the reasoning — "Tokens are authored in `tokens/` as JSON; Figma variables are generated from that source because the engineering team is the primary contributor to the token model." A single paragraph is sufficient. Ambiguity here is the root cause of most downstream drift.

**Step 2: Audit the token pipeline.**
List every token category (color, type, spacing, radius, elevation, motion). For each, verify: Is the authoritative source the declared side? Is there a pipeline step that propagates changes to the other side? Is that step automated or manual? Mark anything manual as a risk item. Prioritize automating the highest-change categories first — color and semantic aliases are usually the most volatile.

**Step 3: Wire the Figma token import.**
Ensure Figma variables and styles are generated from (or fed into) your token source, not hand-authored independently. Test the pipeline: change a semantic token value in the source, run the pipeline, confirm the Figma variable updates and the CSS custom property updates from the same change. If both sides update from one edit, the pipeline is working.

**Step 4: Build the variant mapping table.**
For each component in the system, list every Figma component property and its allowed values. Next to each, record the code prop and its type. Add a status column. Do this in a shared document — a Notion table, a spreadsheet, a markdown file in the repo, wherever your team will actually maintain it. The format matters less than the habit of updating it.

**Step 5: Resolve the first round of mismatches.**
Walk the mapping table. For every "Design-only" status, decide: build the code equivalent, or remove it from Figma. For every "Code-only" status, decide: add it to Figma, or document why it is intentionally unexposed. For every "Value-mismatch," align the values and update the table. This first pass is usually the heaviest lift.

**Step 6: Set up drift detection.**
Choose a cadence and method for ongoing drift checks. At minimum: a standing item in your design system review meeting — "walk the mapping table, flag anything new." Better: an automated comparison of the token source against the Figma variables export that runs in CI or on a schedule and posts a report. Better still: a contribution checklist that explicitly requires both the Figma component and the code component to be updated before any change ships.

**Step 7: Define the reconciliation process.**
Write down what happens when drift is detected. Who is responsible for resolving it? What is the SLA — does it block the next release, or get triaged into the backlog? Is there a severity scale (token value mismatch is higher severity than a missing documentation state in Figma)? The process doesn't need to be elaborate, but it needs to exist so drift doesn't sit in a list forever.

**Step 8: Embed parity in contribution requirements.**
Any new component or token added to the system should clear a parity bar before it ships: Figma component with all variants mapped, code component with corresponding props, mapping table entry added, pipeline verified. If parity is a contribution requirement, it stops being a cleanup project and becomes a property the system holds continuously.

---

## Produce the artifact

Below is the full artifact for this lesson: a sync direction declaration, a variant mapping table template, and a drift reconciliation process template. Copy and adapt these for your system.

```markdown
# Figma ↔ Code Parity — Sync Setup

## Authoritative Direction

**Token authority:** [Code / Design / Neutral source]
**Location of authoritative source:** [e.g., `tokens/src/` in the design-system repo]
**Propagation method:** [e.g., "Run `npm run tokens:sync` to regenerate Figma variables import and CSS custom properties from source"]
**Who triggers sync:** [e.g., "Token author runs sync and opens a PR; design team reviews the Figma diff before merging"]

**Component variant authority:** [Code / Design]
**Location of authoritative source:** [e.g., "Figma component library — engineers add props to match after Figma is updated"]
**Propagation method:** [e.g., "Figma component is updated first; engineer updates code props and mapping table in the same PR"]

---

## Component Variant Mapping Table

### [Component Name]

| Figma Property | Figma Values | Code Prop | Code Values/Type | Status |
|---|---|---|---|---|
| Style | Filled, Outlined, Ghost | `variant` | `"primary" \| "secondary" \| "ghost"` | Matched |
| Size | Small, Medium, Large | `size` | `"sm" \| "md" \| "lg"` | Matched |
| State | Default, Disabled, Loading | `disabled`, `loading` | `boolean`, `boolean` | Matched |
| Icon position | None, Left, Right | `iconPosition` | `"none" \| "leading" \| "trailing"` | Matched |
| [Figma-only property] | [values] | — | — | Design-only |
| — | — | [code-only prop] | [type] | Code-only |

**Notes:** [Any naming conventions, intentional divergences, or open questions]

---

### [Add a table block for each component in the system]

---

## Drift Detection Process

**Detection method:** [e.g., "Automated token diff in CI" / "Manual table review in bi-weekly sync meeting"]
**Detection cadence:** [e.g., "Every sprint, before the release cut"]
**Who reviews:** [e.g., "Design system lead + one design representative"]
**Output:** [e.g., "A drift report posted to #design-system-ops Slack channel"]

---

## Reconciliation Process

**Severity tiers:**

| Tier | Example | SLA |
|---|---|---|
| P1 — Token value mismatch | A semantic color token has different values in Figma and code | Resolved before next release |
| P2 — Variant present on one side only | Code has a `compact` size; Figma does not | Triaged and assigned within one sprint |
| P3 — Naming mismatch only | Figma calls it "Outlined"; code calls it "secondary" | Documented in mapping table; aligned at next major version |

**Resolution owner:** [e.g., "The person who introduced the drift is responsible for resolving it; design system lead is escalation point"]

**Resolution steps:**
1. File a drift issue in the design system tracker with severity, component/token affected, and which side needs to change.
2. Assign to the appropriate owner (design or engineering).
3. Owner opens a PR / updates Figma with the fix.
4. Mapping table is updated before the fix is considered complete.
5. Drift issue is closed with a link to the fix.
```

---

## Pitfalls

**Pitfall 1: No single source — both sides hand-edited.**
The tell: your team says "the Figma file is the source of truth" and "the code is the source of truth" in the same meeting without anyone noticing the contradiction. Both sides accept edits directly; changes on one side are mirrored manually when someone remembers.
Fix: Declare authoritative direction in writing, enforce it in your contribution process. Every change starts on one side and propagates via pipeline, not via a human trying to remember two places to edit.

**Pitfall 2: Tokens synced, components not.**
The tell: you have a beautiful token pipeline and your color system is perfectly in sync, but you've never looked at whether the Button's "ghost" variant in Figma corresponds to anything in code. Nobody on the engineering team knows what "ghost" maps to.
Fix: Token sync is the foundation, not the finish line. Build the variant mapping table as a separate artifact and treat it with the same rigor as the token pipeline. Component parity is a distinct maintenance surface.

**Pitfall 3: Renaming on one side only.**
The tell: a token cleanup project renames `color-blue-action` to `color-interactive-primary` in code. The CSS deploys fine. A week later, a designer notices that all their components referencing `color-blue-action` in Figma are showing "detached" variable errors.
Fix: Any rename to a token must propagate through the pipeline to both sides before it ships. Build this into the rename checklist: "After renaming, run the pipeline. Verify Figma variables are updated. Check for any Figma frames that were pointing at the old name and update them."

**Pitfall 4: No drift detection — relying on memory.**
The tell: the last time a parity mismatch was caught was when a developer filed a bug saying "this component looks different from the Figma." The mismatch had been there for eight months.
Fix: Implement at minimum a manual cadenced review. If you have the infrastructure, automate a comparison of your token source against a Figma variables export. The goal is to catch drift at the moment of divergence, not when a product team trips over it.

**Pitfall 5: Overestimating what tooling does.**
The tell: the team evaluates a design-to-code sync tool, sees a demo where components are automatically generated, and assumes the tooling will solve parity. Six months later they are debugging the output of auto-generated components that don't match the system's architecture because the Figma file wasn't structured consistently to begin with.
Fix: Evaluate tooling against your model, not instead of it. Ask: "Given the way we have structured our Figma components and our token architecture, what specifically will this tool automate, and what will it still require a human to do?" Tools amplify your model. They cannot substitute for it.

**Pitfall 6: Treating parity as a one-time setup.**
The tell: the team does a "parity sprint" at the start of the year, aligns everything, publishes the mapping table, and considers it done. By the following quarter, two new components were added to Figma without corresponding code components, and a major spacing token was renamed in code without updating the Figma variables.
Fix: Parity is a property you maintain, not a project you complete. The contribution checklist, the drift detection cadence, and the reconciliation process are ongoing operations. Schedule a regular parity review the same way you schedule release cuts.

---

## Terms used

- **Design system** — the contract binding tokens, components, documentation, and governance into one coherent source of truth for UI, spanning design and engineering.

- **Drift** — the slow divergence between design intent and shipped code, or between two tools rendering the same shared model differently; the core failure that parity work exists to prevent.

- **Design token** — a named design decision stored as platform-agnostic data instead of a hardcoded value, so one source feeds every platform.

- **Primitive token (global token)** — the raw, value-named tier of tokens (blue-500, space-200): a flat, exhaustive palette of colors, type, spacing, radii, and elevation.

- **Semantic token (alias token)** — a token named for its role (color-background-danger) that points at a primitive, forming the seam along which theming happens.

- **Three-tier token architecture** — the structure primitive → semantic → component that separates raw values, role-based meaning, and component-scoped overrides.

- **Token transformation** — converting one structured token source into per-platform outputs (CSS custom properties, iOS, Android, JSON); the pipeline step that propagates the authoritative source into both Figma and code.

- **Figma variables/styles** — Figma's mechanisms for holding token values so the design tool and code can share one token model. Variables support modes (light/dark) and are programmatically accessible; styles cover color, text, effect, and grid definitions.

- **Figma–code parity** — the maintained equilibrium in which the design tool and codebase render the same tokens, components, and variants.

- **Authoritative direction** — the documented decision of which side (design or code) is the source of truth that the sync propagates from; the most critical architectural decision in any token pipeline.

- **Drift detection** — monitoring for divergence such as a design variant with no code equivalent or a token renamed on only one side.

- **Design-to-code handoff** — tooling and process that translate design intent into code-aligned output and surface mismatches; complements the token pipeline by addressing component-level parity.

- **Variant** — a named visual or behavioral version of a component (primary/secondary, sm/md/lg) modeled declaratively rather than via boolean prop sprawl; the unit of component parity between Figma and code.

- **Component API** — the public prop surface of a component (variant, size, state) that maps to token-driven styles and hides internals; the code-side representation of what Figma component properties describe.

- **Mode** — a variant within a theme such as light, dark, high-contrast, or density; directly representable as Figma variable modes when the token pipeline is correctly wired.

- **CSS custom properties** — native CSS variables, the common runtime mechanism for delivering and swapping token values on the web; the typical output format of the token pipeline for web consumers.

- **Adoption** — the degree to which teams and surfaces consume the system instead of reinventing it; parity failures depress adoption because teams lose confidence that the system reflects what ships.

---

## Going deeper

**Read:**
- Study the Figma documentation on variable collections and modes — understanding the data model Figma exposes programmatically is prerequisite knowledge for designing a pipeline that treats it as a sync target rather than a hand-edited artifact.
- Read the Style Dictionary documentation qualitatively (without focusing on specific version syntax) to understand the transformation model: one source, many platform outputs. The concept generalizes to any token pipeline architecture.
- Look for design system post-mortems and case studies from companies that have described their Figma–code sync setup. The implementation details vary, but the patterns — authoritative direction, pipeline vs. manual, variant mapping, drift cadence — recur reliably.

**Practice:**
- Take one component in your system — pick the one with the most variants — and build its mapping table from scratch. Don't look at documentation; open Figma in one window and the component's TypeScript props in another and catalog every property. You will find at least one mismatch.
- Simulate a token rename: change one semantic token name in your source, run whatever propagation step you have (or do it manually if you don't have one yet), and trace every place the old name was referenced. The friction you feel is proportional to how much manual work your current pipeline requires.
- Draft a one-paragraph authoritative direction declaration for your system. If writing it causes debate about which side actually leads, that debate was already happening silently and you just made it visible.

**Bridge to rung 8 — Accessibility Baked In by Default:**
Parity work and accessibility work are closer than they appear. When you wire your token pipeline correctly, you create the infrastructure for accessibility-by-default: a `color-text-on-action-primary` semantic token carries the intent that this foreground will always be readable on the action primary background — a pairing decision, not just a value. When the pipeline propagates that token to both Figma and code, designers can see whether the contrast holds in Figma's built-in contrast checker, and code inherits the same value at runtime. The token is the enforcement mechanism.

Rung 8 takes that infrastructure and extends it: it asks what has to be true about every component so that accessibility is a property consumers inherit rather than a responsibility they shoulder. Correct semantic HTML, keyboard navigation, focus management, ARIA attributes used only where native semantics fall short, reduced-motion tokens, and accessibility gates in CI — these are the topics waiting on the next rung. The parity work you've done here means the token infrastructure is already in place. Rung 8 is about using it deliberately.
