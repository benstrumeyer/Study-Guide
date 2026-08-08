# Rung 6 — Documentation, Examples, and Adoption

> **An undocumented component is an unused component**: documentation is not an afterthought you write when the component is "done" — it is the storefront your consumers actually visit, and without it the best-engineered token hierarchy in the world sits behind a locked door.

**Tier:** Intermediate  ·  **Lesson handle:** A documentation page for one component with usage guidelines, live examples, an auto-generated API reference, accessibility notes, and a changelog entry — plus a defined adoption metric and how you would measure it.

---

## Intuition

Think about the last time you walked past a shop with a beautiful window display versus one with brown paper taped over the glass. The merchandise inside might be identical. The craftsmanship might even be better in the papered-up store. It does not matter. You walked into the one with the display.

A design system component is the merchandise. The documentation page is the window. Most of the engineers who will ever use your Button or your Combobox will never open the source file, never read the token bindings, never look at the accessibility tree. They will land on a page — whether that page is a Storybook story, a docs portal, or a README — and within thirty seconds they will decide: "I can use this" or "this isn't worth figuring out."

If they decide the latter, they do not file a ticket asking for better docs. They write a `<div>` with an `onClick`. They add a hardcoded `#1a73e8`. They ship it. Six months later you have drift — the exact thing the system exists to prevent — and you will never know it happened because there is no paper trail.

This is not a documentation problem. It is a competition problem. Your real competitor is not another design system team at your company, and it is not a third-party library. Your real competitor is the engineer who has been writing components by hand for a decade and is faster at doing it the wrong way than at learning the right way from your system. Documentation is how you beat that engineer. Low friction is the weapon. Good docs are the storefront that makes the purchase easy enough that they never reach for their own div.

The second half of this lesson is about what happens after the window display: did anyone come inside? Adoption is not a passive outcome you hope for. It is something you engineer — with installation instructions so smooth they produce no support questions, with copy-paste examples that work on first try, with a changelog and migration guide so that upgrading is not a leap of faith, and with instrumentation so you can see which teams are consuming the system and which teams are quietly reinventing it.

---

## What's actually happening

### The four layers of a good documentation page

Every mature system's component page carries the same four zones, and every zone does a distinct job.

**Layer 1: Usage guidelines**

Usage guidelines are the judgment layer. They tell a consumer not what the component does (the API reference handles that) but when to use it and, crucially, when not to. A Button's usage guidelines might explain the hierarchy between Primary, Secondary, and Ghost variants, the rule that you never put more than one Primary button in a single view, and the cases where a Link component should be used instead because the destination is not an action but a navigation.

The most useful format is the do/don't pair: two side-by-side examples, one showing correct usage, one showing the antipattern, each with a one-sentence caption. Do/don't pairs are effective because they communicate by contrast. A consumer can glance at the wrong example and immediately recognize whether that is what they were about to do. Written prose alone does not create that moment of recognition.

Usage guidelines are also where you record decisions. If you chose to make the Checkbox controlled-only (no uncontrolled mode), write it down. If Icon sizes map to three values and a custom pixel size is not supported, write it down. Every time a consumer asks a question in a Slack channel, that question is documentation debt. The answer belongs in the guidelines, not in a chat thread that expires.

**Layer 2: Live, interactive examples**

A live example is worth a thousand words of description. When a consumer can see a component render with real data in a real browser, adjust a prop, and watch the visual change, they build a mental model in seconds that prose alone would take minutes to construct — and would still leave ambiguous.

The word "live" is doing the heavy lifting here. A screenshot is not a live example. A code snippet alone is not a live example. A live example is a component rendering in the documentation itself, ideally with controls that let the consumer change props in real time and see the result. The consumer should be able to copy the code for the configuration they just constructed and paste it directly into their product.

This is what makes tools like Storybook valuable: the story format co-locates the component and its variations in an environment designed to make them runnable. Whether you use Storybook, a docs-site generator with embedded sandboxes, or something else entirely is secondary. The constraint that matters is that the example is live and the code is copyable.

**Layer 3: API reference**

The API reference is the specification layer. It answers: what props exist, what types do they accept, what are the defaults, and are any required? For every event handler, it answers: what does the callback receive? For every slot or composition point, it answers: what interface must the consumer satisfy?

The API reference should be generated, not hand-authored. This is one of the hardest-won lessons in design system work. When you write a JSDoc comment in your component source and then manually copy it into a wiki, you have created two sources of truth. The wiki will drift from the code within one sprint. Generated API reference, driven directly from type annotations and JSDoc in the source, cannot drift because it is the code. The documentation build fails — or produces stale output — when the source changes and the type is not updated.

Generation is not magic. It requires investment: comprehensive type annotations, JSDoc on every public prop, explicit defaults in both the types and the implementation. That investment pays for itself quickly because it eliminates the entire category of "the docs say X but it actually does Y" bug reports.

**Layer 4: Accessibility notes**

The accessibility section is where you tell the consumer what they inherit for free and what they are still responsible for. A well-built system component should ship with correct semantics, keyboard interactions, focus behavior, and ARIA attributes already correct. The consumer should not have to think about those things. But the consumer still controls the content that flows into the component — the label text, the error message, the accessible name for an icon-only button — and they need to know that.

The accessibility notes section lists what the component handles (focus ring on keyboard navigation, `role="dialog"` on a Modal, arrow-key navigation on a Menu) and what the consumer must provide (a non-empty `aria-label` when the button has no visible text, a meaningful error string rather than a generic one). This section also documents any WCAG criteria the component directly addresses and flags any known limitations.

This is not a legal-compliance section. It is a practical handoff: here is the contract, here is your side of it.

---

### Co-location is non-negotiable

The hardest thing about documentation is keeping it true over time. The easiest way to keep it true is to co-locate it with the code.

Co-location means the documentation lives in the same repository as the component, in the same directory, in files that are versioned together. When you change the component's API, you change the docs file in the same commit. The PR reviewer sees both changes together and can catch mismatches. The changelog entry is written in the same PR that shipped the change.

The alternative — a separate Notion wiki, Confluence space, or SharePoint site — is seductive because those tools have nice editors. But they decouple the documentation lifecycle from the code lifecycle. The engineer who adds a new prop is in a different tool than the one that holds the docs. They finish their PR, ship it, and move on. The wiki page decays at the rate of contributors who remember to update it, which is low. Six months later the API reference still shows the old prop name.

The principle extends to any piece of documentation that can be generated. Prop types, defaults, deprecation notices, even the component's version stamp — all of these should be pulled from source-of-truth data rather than written by hand. Every word in your docs that a human typed and that a machine could have generated is a word that will eventually be wrong.

---

### The tooling landscape

It is worth naming the category of tools that sit between you and your consumers, without inventing capabilities or claiming specific version features.

**Storybook** is the most widely adopted tool for this surface in the web ecosystem. Its model — write a "story" for each variation of a component, then view those stories in a browser — creates a natural catalogue of component states. Stories serve multiple purposes simultaneously: they document live examples, they are often used as the target of visual regression tests, and they give designers a place to see how components behave without running a full product application. Storybook's addon ecosystem extends the base toward API reference generation, accessibility checking, and more. The core value proposition is that stories co-locate with components and the tool builds a browsable site from them. A story file for the states described above looks like this:

```typescript
// Button.stories.tsx
export default { title: "Primitives/Button", component: Button };

export const Primary = {
  args: { variant: "primary", size: "md", children: "Save changes" },
};

export const Loading = {
  args: { variant: "primary", size: "md", loading: true, children: "Save changes" },
};
```

Each exported story is one browsable, copy-pasteable example — the file lives beside `Button.tsx`, so a prop rename in the component is visible in the same PR as the story that would otherwise go stale.

**Docs-site generators** — frameworks that turn markdown and component imports into a published documentation portal — are a common second layer on top of or instead of Storybook. Some teams use Storybook for component development and live examples but publish a separate prose-heavy docs site for guidelines, principles, and patterns. Others run everything in a single system. The right answer depends on your team's size, your consumers' needs, and how much tooling overhead you can maintain.

What matters for this lesson is not which tool you choose. What matters is that the tool you choose makes it easy to co-locate docs with code, generates what can be generated, renders live examples, and produces a URL that engineers at your company can bookmark and share. The wrong tool is a Google Doc or a Confluence page: those are prose-only, separated from code, and will drift.

---

### Adoption is engineered, not hoped for

Here is the failure mode that surprises most design system teams: they build something genuinely good — correct tokens, well-modeled components, solid accessibility — and adoption is still low. They blame culture. They blame "buy-in." They run a presentation to engineering leadership.

The actual problem is almost always friction.

Friction is the gap between "I heard about this system" and "I'm using it productively." Every second of unexplained setup time, every import that doesn't resolve, every example that requires you to know a concept not explained on the page — these are seconds in which the rational engineer is deciding whether it is faster to write the component themselves. If your first-integration experience takes more than fifteen minutes and produces a working result, you will lose a meaningful fraction of potential adopters at that step alone.

Engineering adoption means taking that first-integration path and trimming it mercilessly:

- The install command is one line and works with the package manager your consumers use.
- The default import works without a provider wrapper unless one is genuinely necessary, and if one is necessary it is explained on the first page they land on.
- The first copy-paste example in the Button docs produces a rendered button with no additional configuration.
- Error messages from the components are actionable. If a consumer passes an invalid prop combination, the error message tells them what to do, not just what went wrong.

This is not glamorous work. It is the support-ticket-reducing, adoption-curve-flattening work that separates systems used by three enthusiasts from systems used by three hundred engineers.

---

### Instrumenting adoption

You cannot manage what you do not measure. The two most common mistakes in adoption measurement are measuring the wrong thing (component count published) and measuring nothing at all.

Component count published is a supply metric. It tells you how much the system team has shipped. It does not tell you whether any of it is being used. A system that has published a hundred components and is used on two surfaces is less healthy than a system that has published twenty components and is used on forty surfaces.

The right question is: for a given UI surface or product, what percentage of the UI primitives on that surface are system components versus hand-rolled equivalents? This is harder to measure, but it is the question that matters.

Practical instrumentation approaches vary by org. In a web environment, some teams parse bundle contents or import graphs to find which components are being imported by which products. Some teams run periodic audits by walking a product's rendered output and counting button-like elements that are not the system's Button. Some teams instrument the components themselves, reporting to an analytics sink whenever a component renders in production. The last approach gives you the richest data but requires buy-in on the data pipeline.

At a minimum, you should be able to answer: which teams have installed the package at all? Which have upgraded in the last two release cycles? Which were using a component that you changed in the last major release — meaning they needed to run a migration? These questions can often be answered from package registry data and import graph analysis without instrumentation in the components themselves.

A defined adoption metric also gives the system team a feedback loop. If you introduce a new component and adoption is slow, that is a signal: either the component solves a problem teams do not have, the docs are not clear, or the first-integration friction is too high. Each of those diagnoses points to a different fix.

---

### Changelog and migration guidance

Every consuming team has made an implicit agreement with you: they will use your component, and in return you will not break them without warning. The changelog and migration guide are how you honor that agreement.

A changelog entry should exist for every release that ships to consumers. At minimum it records: what changed, what version it shipped in, whether it is a breaking change, and — if it is breaking — what the consumer must do to migrate. The changelog is written for the consumer, not for the system team's internal record-keeping. "Refactored internal token references" is not useful to a consumer. "Renamed prop `variant='ghost'` to `variant='tertiary'`; codemods available" is useful.

Breaking changes deserve a migration guide beyond the changelog entry. A migration guide walks the consumer through the change: here is what you had, here is what you now need, here is the command to run if an automated transform is available, here is the case the transform cannot handle. Where automated transforms (codemods) are feasible, providing one cuts migration time dramatically and removes the fear-of-upgrading that accumulates into large, painful version skips.

The relationship between documentation quality and upgrade cadence is tighter than it appears. Teams that do not trust migration guides will delay upgrades. Teams that accumulate a twelve-month version gap face a migration so large it requires a dedicated project. Keeping consumers close to the current release is not about pushing people to upgrade; it is about keeping the gap small enough that upgrading is a one-afternoon task rather than a two-week project.

---

### The documentation spectrum

It is useful to name the spectrum explicitly, because different teams are at different points and the goal is directional improvement, not instant teleportation to the far end.

**README-only:** A single markdown file describes what the component does and shows one code snippet. No live examples. API reference is prose if it exists at all. Changelog is commit messages. This is the starting point, and it is better than nothing, but it is not a documentation system.

**Storybook or equivalent with stories per component:** Live examples exist and are browsable. API controls exist. But guidelines may still be prose in a separate wiki. A11y notes may be absent or informal. Changelog may still be commit messages.

**Docs portal with generated API ref and co-located guidelines:** A published URL that consumers bookmark. Usage guidelines live alongside stories. API reference is generated from types. Accessibility notes are a first-class section. Changelog is structured and per-component. First-integration path is documented and smooth.

**Fully instrumented docs portal with adoption analytics:** All of the above, plus: the system team knows which teams are consuming which components at what versions. Adoption metrics appear in regular team reviews. First-integration friction is actively measured via support-ticket tagging and new-team onboarding time. Migration guides ship with every breaking change, often with a codemod. The system team can point to a graph showing adoption increasing over time.

Most healthy systems aim for the third tier and measure toward the fourth. The first tier is where many systems spend more time than they should. The jump from README-only to a real Storybook or docs portal is the highest-leverage single investment most system teams can make in their first year.

---

## The workflow (copy this)

Follow these steps when you ship a component to the system — or when you backfill documentation for one that shipped without it.

**Step 1: Write the usage guidelines.**
Before you open the docs tooling, write guidelines as prose. Answer four questions in sequence: When should a consumer reach for this component? When should they reach for something else instead? What are the common misuses? What decisions did the system team make that the consumer needs to know?

Convert the answers into a do/don't section: three to five pairs, each with a short label and a one-sentence rationale. Mark the do with a positive indicator and the don't with a negative one. Keep the rationale factual — "use Secondary for actions that are not the primary call-to-action in the view" — rather than vague ("use Secondary when appropriate").

**Step 2: Write stories for each meaningful variant and state.**
For each prop that changes visual appearance or behavior, write at least one story that demonstrates it. Write stories for interaction states: hover (if visually distinct), focus, disabled, loading, error. Write a story that shows composition — the component inside a realistic layout, not just floating in a white void. The composition story is often the most useful one because it shows scale, spacing, and context.

Label stories as the consumer would search for them. "Primary with icon left" is a better story name than "Story3."

**Step 3: Audit your type annotations and JSDoc.**
Walk every public prop in the component's type signature. Ensure each has a JSDoc description explaining what it controls, a clear type, and an explicit default where applicable. If your docs tooling generates API reference from these annotations, run the generator now and review the output. If something looks wrong or missing in the output, the fix goes in the source, not in the generated artifact.

**Step 4: Write the accessibility notes section.**
List what the component handles. Be specific: "Implements roving tabindex for arrow-key navigation" is more useful than "keyboard accessible." Then list what the consumer is responsible for: the accessible name when using an icon-only button, the error message text for a form field, the dialog title for a Modal. Include any WCAG success criteria that are directly relevant and note whether the component satisfies them out of the box.

If you used a headless primitive under the hood, mention it. Consumers who investigate accessibility questions will want to know where the behavior originates.

**Step 5: Write or update the changelog entry.**
Every shipped change — including the initial release — gets a changelog entry. Format: date, version, description, breaking flag. If the change is breaking, append a migration block immediately: what the old API was, what the new API is, and whether a codemod exists. If you are writing the initial release entry, the description should summarize what the component does and when to use it — one sentence is enough.

**Step 6: Define and record your adoption metric.**
For this component specifically: which surfaces or teams are the intended first consumers? Name them. Then define a concrete, measurable signal: "Search team uses SystemButton in the search bar by the end of the quarter" is concrete. "Teams start adopting Button" is not. Record this in the component's guideline doc or your team's tracking system. Revisit it after one month. If adoption is below expectation, diagnose friction before diagnosing culture.

---

## Produce the artifact

Below is the documentation page template for a single system component, followed by an adoption metric definition block. Fill in the bracketed placeholders.

```markdown
# [ComponentName]

[One sentence: what this component is and the primary job it does.]

---

## Usage guidelines

### When to use
- [Situation 1 where this is the right component]
- [Situation 2]
- [Situation 3 if applicable]

### When not to use
- [Situation where the consumer should reach for a different component, and which one]
- [Situation where a native HTML element is the right answer instead]

### Do / Don't

**Do:** [Short label]
> [One-sentence rationale]

**Don't:** [Short label]
> [One-sentence rationale for why this is wrong]

*(Repeat for 2–4 more pairs as applicable.)*

---

## Examples

### Default
[Live example slot — rendered component + copyable code]

### [Variant or state name]
[Live example slot — rendered component + copyable code]

### With [realistic composition context]
[Live example slot — rendered component in a realistic layout + copyable code]

*(Add a story per meaningful variant and state.)*

---

## API reference

*Auto-generated from source. Do not edit this section manually.*

| Prop | Type | Default | Description |
|------|------|---------|-------------|
| [propName] | [type] | [default] | [JSDoc description] |

*(Generated output replaces this table.)*

---

## Accessibility

**Handled by the component:**
- [Behavior 1, e.g., "Exposes role='button' with correct keyboard activation on Enter and Space"]
- [Behavior 2]

**Consumer responsibility:**
- [What the consumer must provide, e.g., "Provide a non-empty `aria-label` when the button contains only an icon"]
- [Any additional responsibility]

**WCAG criteria addressed:**
- [Success criterion and how the component meets it]

---

## Changelog

### [Version] — [Date]
**Type:** [New component | Feature | Bug fix | Breaking change]

[One-sentence description of what changed.]

**Migration** *(if breaking):*
Before:
```[lang]
[old usage]
```
After:
```[lang]
[new usage]
```
Codemod available: [Yes — `npx [system-package]/codemods [name]` | No — manual update required]
```

---

**Adoption metric definition block:**

```markdown
## Adoption target — [ComponentName]

**Target surfaces:** [List the product areas or teams intended as first consumers]

**Success signal:** [Concrete, measurable description, e.g., "SystemButton is the only button-like element
in the search surface's primary flow by [date]; no hand-rolled <button> or <div role='button'> present"]

**How to measure:**
- Method: [Import graph scan | Bundle audit | Manual review | Component telemetry — choose one]
- Frequency: [Monthly | Per release | Quarterly]
- Owner: [Role or person responsible for running the check]

**Friction log:** [Leave blank at launch; fill in support questions or first-integration issues as they arise]
```

---

## Pitfalls

**Pitfall 1: Docs in a separate wiki that drift**
The tell: engineers ask questions in Slack whose answers are already written somewhere — in Confluence, in a Notion page, in a Google Doc — but the page hasn't been updated since the last major refactor. The correct answer and the documented answer differ.
Fix: Move docs into the repository. Co-locate guidelines in the same directory as the component source. Treat "docs updated" as a required PR checklist item, the same as "tests passing." Remove the wiki or redirect it to the canonical repo URL.

**Pitfall 2: Reference-only docs with no guidance**
The tell: the documentation page is exhaustive on the prop table and silent on when to use what. Consumers can tell you every prop name and type but make variant decisions at random, leading to inconsistent UIs.
Fix: Write usage guidelines before you write stories. Guidelines are the judgment layer and they take priority. A component with a sparse prop table and excellent do/don't guidance is more useful than one with a perfect prop table and no guidance.

**Pitfall 3: No live examples**
The tell: the documentation shows code snippets as static text blocks. Consumers must copy the snippet, paste it into their project, install dependencies, run a build, and then see whether it looks right. Every step in that process is a place they might give up.
Fix: Invest in a live example environment early. The ROI is front-loaded: the tooling setup is a one-time cost, but every component that ships afterward inherits the live example surface. A working Storybook with stories for the first five components beats a perfect wiki page for fifty components.

**Pitfall 4: No migration guide on breaking changes**
The tell: you ship a new major version. Consumers who upgrade encounter errors they did not expect. Support questions spike. Some teams pin to the old version and never upgrade. A year later you are maintaining two versions.
Fix: Treat migration guides as part of the release, not an optional follow-up. Write the migration guide in the PR that introduces the breaking change. If the change is mechanical (a renamed prop, a changed import path), provide a codemod. The guide does not need to be long; it needs to be accurate and actionable.

**Pitfall 5: Measuring component count instead of adoption**
The tell: the system team's quarterly review slides show "we shipped 40 components this quarter." No one in the room knows whether any of those components are being used. Leadership approves continued investment based on output volume.
Fix: Add a slide that shows adoption: how many surfaces are using the system, how that number has changed over the last four quarters, and which components have the highest and lowest adoption. Component count is a vanity metric. Adoption rate is a health metric.

**Pitfall 6: High first-integration friction**
The tell: you know you have a first-integration friction problem when onboarding a new team to the system takes more than one day, or when you have answered the same setup question more than three times in Slack.
Fix: Run a first-integration audit. Take a blank project that represents a typical consumer. Follow only the public documentation to install and use one component. Note every point where you needed information not in the docs, where a command failed, or where you had to make a guess. Fix every one of those points before you ask more teams to adopt. Repeat this audit after every major release.

---

## Terms used

- **Adoption** — the degree to which teams and surfaces consume the system instead of reinventing it; the metric that signals a system's real health.

- **API reference** — the auto-generated list of a component's props, types, and defaults.

- **Accessibility (a11y)** — the property of being usable by people with disabilities; baked into system components so every consumer inherits it.

- **ARIA** — accessibility attributes used only where native HTML semantics genuinely fall short.

- **Bypass** — when teams route around the system rather than consume it; a diagnostic signal of friction, gaps, or lost trust.

- **Changelog** — the record of what changed in each release so consumers can decide whether and how to upgrade.

- **Codemod** — an automated code transformation that migrates consumers across a breaking change.

- **Component API** — the public prop surface of a component (variant, size, state) that maps to token-driven styles and hides internals.

- **Controlled vs uncontrolled** — whether a component's state is owned by the consumer (controlled) or managed internally (uncontrolled), an explicit API decision.

- **Documentation co-location** — keeping docs beside the code (generated where possible) so they cannot drift from the implementation.

- **Drift** — the slow divergence between design intent and shipped code, or between two teams solving the same problem differently; the core failure a design system exists to prevent.

- **Focus management** — controlling keyboard focus correctly, especially for overlays, menus, and dialogs.

- **Migration guide** — instructions, ideally with codemods, for moving consumers across a breaking change.

- **Semantics (native)** — using correct HTML elements so assistive technology understands a component before any ARIA is added.

- **Storybook** — a common tool for developing and documenting components with live, interactive examples (capabilities described qualitatively).

- **Usage guidelines** — the do/don't and when-to-use guidance that tells consumers how to apply a component correctly.

- **Variant** — a named visual or behavioral version of a component (primary/secondary, sm/md/lg) modeled declaratively rather than via boolean prop sprawl.

- **WCAG** — the Web Content Accessibility Guidelines whose success criteria (contrast, focus visibility, target size) components are held accountable to.

---

## Going deeper

**Read:**
- Walk the documentation of a mature open-source design system (Material Design's component docs, Polaris, Base UI, or similar) and reverse-engineer their page structure. Note where guidelines appear relative to examples and API reference. Note what the accessibility section covers. This structural reading is more useful than any tutorial.
- Read about semantic versioning (semver) in the context of a shared internal library. The questions "what constitutes a breaking change" and "when do we bump major" have specific answers in a design system context that differ from a general-purpose library.

**Practice:**
- Take one component in your current system (or a personal project) and write documentation for it using the template in this lesson's artifact section. Fill in every section, including the adoption metric block. Notice where you reach for vague language and push yourself to be concrete.
- Run a first-integration audit on your own system as if you were a new engineer. Start from the public documentation and try to render a component in a blank project using only what is written there. Time it. File the friction points as documentation issues.

**Bridge to Rung 7 — Figma–Code Parity:**
This lesson treated documentation as the surface where consumers meet the system. Rung 7 goes one layer deeper: it asks whether the system that design hands off and the system that engineers implement are actually the same system. When Figma and code share tokens and component names but diverge on variants, spacing, or interactive states, the documentation you write will be correct for one of them and subtly wrong for the other. Parity engineering — the practice of keeping Figma and code as two renderers of one shared model, detecting drift, and reconciling it — is what makes the documentation's promises reliable across the full design-to-production pipeline.
