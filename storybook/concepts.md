---
title: "Storybook — The Component Workshop: Concepts Ladder"
tags: [storybook, frontend, angular, react, vue, design-systems, testing]
---

# Storybook — The Component Workshop: The Route Up

> Ten rungs from "why isolate a component at all" to "Storybook as a governed product," with the Angular renderer treated as a first-class citizen throughout.

Storybook is a workshop, not a test runner and not a docs site — though it becomes both. You develop a component outside the app, pin its states as named stories, and those stories then feed documentation, accessibility auditing, interaction tests, and visual regression. This ladder builds that stack in dependency order. Angular is given real weight because Angular is where the renderer diverges most sharply from the React examples that dominate every tutorial; React and Vue readers get the same spine with lighter renderer-specific detail.

Version-specific claims here are pinned to the 10.x line (`storybook` 10.5.5, 31 Jul 2026). Where a fact is uncertain — notably Angular support for CSF Factories and control inference for signal inputs — the lessons say so rather than guessing.

---

## Rung 1 — [Beginner] Why a Component Workshop Exists

**Cluster: Isolation, and Storybook as the shipped-truth artifact**

Before any API, the premise: a component developed inside the app is developed inside the app's accidents — its router, its store, its one page that happens to render it. Isolation forces you to name what the component actually needs. A story is a named, reproducible, version-controlled state of one component. That artifact is what makes Storybook different from a scratch demo page: it ships, it is reviewable, and it becomes the substrate everything later in this ladder stands on.

**Lesson handle:** [Why a component workshop exists](./lessons/L01-why-a-component-workshop-exists.md)

**Unlocks:** The ability to argue for Storybook on grounds other than "it looks nice," and to read an existing Storybook as an artifact rather than a toy.

**Why it comes first:** Every later rung is an investment. If you cannot say what the workshop is for, you cannot say which of those investments your team should make.

---

## Rung 2 — [Beginner] Your First Story and CSF3

**Cluster: Meta, StoryObj, args, argTypes, the autodocs tag**

Component Story Format 3 is the canonical authoring surface: a default-exported `meta` and named story exports. `args` are the component's inputs; `argTypes` describe them; `parameters` configure Storybook itself. Adding `tags: ['autodocs']` turns a story file into a documentation page. This rung also establishes the config files you will keep returning to — `.storybook/main.ts` (`stories`, `addons`, `framework`) and `.storybook/preview.ts` (`parameters`, `decorators`, `globalTypes`, `initialGlobals`, `tags`).

**Lesson handle:** [Your first story and CSF3](./lessons/L02-first-story-and-csf3.md)

**Unlocks:** Authoring stories fluently in any renderer, and reading someone else's story file without guessing.

**Why it comes after Rung 1:** You now know what a story is *for*; this is the syntax that expresses it.

---

## Rung 3 — [Novice] The Angular Renderer Specifically

**Cluster: Two packages, moduleMetadata, applicationConfig, standalone components, signal inputs**

Angular is the rung where copy-pasted React examples stop working. There are now two Angular packages — `@storybook/angular` (Webpack 5, documented for Angular ≥18.0 <23.0) and `@storybook/angular-vite` (recommended for Angular ≥21, Vite pipeline via the AnalogJS plugin). Angular stories are typed over the component class (`Meta<YourComponent>` / `StoryObj<YourComponent>`), not over `typeof meta`. Two decorators carry most of the weight: `moduleMetadata` for module-injector-level `imports` / `declarations` / `providers`, and `applicationConfig` for root providers like `provideAnimationsAsync()`. Standalone components belong in `imports`. Signal inputs get an honest treatment: they exist, and their control-inference behavior is not something to assert without checking your installed version.

**Lesson handle:** [The Angular renderer](./lessons/L03-the-angular-renderer.md)

**Unlocks:** Getting any real Angular component — Material-dependent, HTTP-dependent, standalone or NgModule-based — to actually render in a story.

**Why it comes after Rung 2:** You need CSF3 shapes before you can see where Angular deviates from them.

---

## Rung 4 — [Novice] Args, Controls, and Designing the Story API

**Cluster: Component API design taste, made visible**

Controls are a mirror. A component whose Controls panel is a wall of untyped strings has an under-specified public API. This rung is about deliberate `argTypes` — explicit `control` types, sensible defaults, hiding what should not be poked — and about where metadata comes from. Angular does not use react-docgen; it uses **Compodoc**, enabled on the Angular builder with `"compodoc": true` and `"compodocArgs": ["-e", "json", "-d", "."]`, reading your JSDoc. Custom `render` functions returning `{ props, template }` with `argsToTemplate(args)` keep bindings reactive when a bespoke template is unavoidable.

**Lesson handle:** [Args, controls, and the story API](./lessons/L04-args-controls-and-story-api.md)

**Unlocks:** Stories that document intent rather than just rendering pixels, and a feedback loop that improves the component's real API.

**Why it comes after Rung 3:** Angular's inference story is renderer-specific, so you must know which package and builder you are on before you can fix a bad prop table.

---

## Rung 5 — [Intermediate] Decorators, Parameters, and Global Context

**Cluster: Theming, viewports, i18n, and the composition order**

Real components need context: a theme, a locale, a viewport, a provider tree. Decorators supply it at story, meta, and preview level, and their composition order matters. Angular adds `componentWrapperDecorator` in two forms — a template callback around the story string, and a host component containing `<ng-content>`. `globalTypes` plus a reading decorator gives you toolbar switches; `initialGlobals` sets defaults; per-story globals (v9+) let a single story pin its own theme or locale. This rung also plants a flag you will trip over at Rung 10: global decorators imported from barrel files in `preview.ts` over-invalidate downstream build-graph tooling.

**Lesson handle:** [Decorators, parameters, and global context](./lessons/L05-decorators-parameters-and-globals.md)

**Unlocks:** Stories that survive contact with a real design system, and one component demonstrated across themes and breakpoints without duplication.

**Why it comes after Rung 4:** Decorators are how you supply what args cannot; you need to know what belongs in args first.

---

## Rung 6 — [Intermediate] Documentation Designers and PMs Actually Read

**Cluster: Autodocs, MDX, and writing for a non-engineering audience**

Autodocs is nearly free — `tags: ['autodocs']` on `meta`, on a story, or globally in `preview.ts`, with `tags: ['!autodocs']` to opt out — but a generated prop table is not documentation. MDX composes prose with live stories so guidance and demonstration never drift apart. The audience question is the real content of this rung: designers arrive with "which of these do I use," PMs with "what can this do," and neither is answered by a table of `@Input()` names. Note that docs are no longer bundled in v9+: `@storybook/addon-docs` is an explicit install.

**Lesson handle:** [Documentation: autodocs and MDX](./lessons/L06-documentation-autodocs-and-mdx.md)

**Unlocks:** A Storybook that non-engineers open on purpose, which is the difference between adoption and shelfware.

**Why it comes after Rung 5:** Docs pages render stories with their decorators and globals applied; documenting before context is configured documents the wrong thing.

---

## Rung 7 — [Intermediate] The Accessibility Addon

**Cluster: Finding and proving a11y failures inside stories**

`@storybook/addon-a11y` runs axe-core against the rendered story and reports violations with rule and node. Because stories are isolated states, they are an unusually good place to catch a11y failure — including the states nobody manually navigates to. This rung covers reading violations honestly: scoping with the `context` parameter (which replaced `element` in v9), knowing `manual` was removed and `globals.a11y.manual` exists, telling a genuine violation from an artifact of isolation, and knowing the categories axe cannot detect at all.

**Lesson handle:** [The accessibility addon](./lessons/L07-the-accessibility-addon.md)

**Unlocks:** Turning a story library into an a11y audit surface, and proving fixes rather than claiming them.

**Why it comes after Rung 6:** You need every meaningful state authored and rendering correctly before scanning them is worth anything.

---

## Rung 8 — [Advanced] Play Functions, Interaction Tests, and the Test Runner

**Cluster: Stories that assert, not just render**

A `play` function runs after the story renders and drives it — click, type, assert. With `expect`, `userEvent`, `within`, and `fn` imported from `storybook/test`, a story becomes a test that also remains a browsable artifact. The runner story has moved: `@storybook/addon-vitest` (renamed from `@storybook/experimental-addon-test`, stabilized in v9) is the current path, and `@storybook/test-runner` carries an explicit superseded notice — which matters concretely for a Webpack-based `@storybook/angular` repo choosing its route.

**Lesson handle:** [Play functions and interaction tests](./lessons/L08-play-functions-and-interaction-tests.md)

**Unlocks:** Behavior coverage that lives beside the component, and the CI hook that makes stories load-bearing rather than decorative.

**Why it comes after Rung 7:** Interaction tests and a11y checks share the same rendered-story substrate; a11y is the cheaper, more mechanical case and teaches you to read story-scoped failures first.

---

## Rung 9 — [Advanced] Inheriting and Upgrading a Drifted Storybook

**Cluster: Auditing config, modernizing addons, untangling conventions, migrating majors**

This is the rung you will actually be paid for. Most Storybooks are inherited, not authored: pinned to an old major, importing addons that merged into core, carrying three competing mock strategies and a `preview.ts` nobody understands. This rung is a systematic audit and repair pass — read the framework package and builder, map the addon list against what merged into core versus what is still a separate install, run the import migrations (`@storybook/test` → `storybook/test` and friends), sequence the major upgrades knowing 9.0 raised the ESM/Node/framework floors and 10.0 went ESM-only, and untangle the convention drift that config alone will not fix.

**Lesson handle:** [Inheriting and upgrading a drifted Storybook](./lessons/L09-inheriting-and-upgrading-a-drifted-storybook.md)

**Unlocks:** The ability to take ownership of a Storybook you did not write and leave it green, modern, and coherent.

**Why it comes after Rung 8:** You cannot judge which stories are worth repairing until you know what a healthy story, a good docs page, an a11y scan, and an interaction test each look like.

---

## Rung 10 — [Master] Running Storybook as a Governed Product

**Cluster: Coverage, adoption, CI, ownership, and the budget argument**

A Storybook without governance decays back into the thing described at Rung 9. This rung makes it a product: measured coverage, named owners, a contribution convention, a CI build that blocks, and a visual regression guard. Chromatic supplies the last piece — snapshots compared against human-accepted baselines, with **UI Tests** (automated regression) kept distinct from **UI Review** (human approval diffed against the merge base), TurboSnap via `--only-changed` to control cost, and modes multiplying snapshots with independent baselines per mode name. The final skill is the honest one: knowing when Storybook earns its budget and when it does not.

**Lesson handle:** [Storybook as a governed product](./lessons/L10-storybook-as-a-governed-product.md)

**Unlocks:** Institutional durability — a Storybook that stays healthy after you stop being the person who cares about it.

**Why it comes last:** Governance is a decision about a system that already exists and already works. Every prior rung had to be real before the ownership question was answerable.

---

See also: [rate yourself](./rubric.md) · [the lessons](./_index.md) · [design-systems](../design-systems/_index.md) · [accessibility](../accessibility/_index.md) · [frontend-architecture-tradeoffs](../frontend-architecture-tradeoffs/_index.md) · [testing-strategy](../testing-strategy/_index.md) · [github-actions](../github-actions/_index.md)
