---
title: "Storybook — The Component Workshop: 1–10 Self-Assessment Rubric"
tags: [storybook, frontend, angular, react, vue, design-systems, testing]
---

# Storybook — The Component Workshop: Rate Yourself 1–10

> Ten observable levels, from "I can open a story" to "I own Storybook as a governed product across an org."

Rate yourself honestly against the *observable* criteria. If you cannot produce the artifact described, you are not at that level yet. Angular criteria appear from level 3 onward and are load-bearing — this ladder assumes Angular is the renderer you are deliberately closing a gap on, while every rung stays true for React and Vue. Verify version- and API-specific details against the docs for the Storybook major you actually have installed; the current major line is 10.x (`storybook` 10.5.5 as of 31 Jul 2026, ESM-only, Node 20.x/22.x class runtimes).

---

## Level 1 — You can navigate and run a Storybook someone else built

- You can start an existing Storybook and find a component in the sidebar by name.
- You can explain what "component in isolation" means: the component renders without the app's router, store, or page shell around it.
- You can point at the three surfaces in the UI — the canvas, the Controls panel, the Docs tab — and say what each shows.
- You know that stories live in files matched by a glob in `.storybook/main.ts` and that the sidebar hierarchy comes from story titles, not folders alone.
- You can articulate the difference between a Storybook and a demo page: a story is a named, reproducible state of one component, checked into the repo.

## Level 2 — You can write a story file from scratch

- You can author a CSF3 file: a default-exported `meta` object with `component`, plus named exports typed as `StoryObj`.
- You can add `args` to a story and see the rendered output change.
- You can add `tags: ['autodocs']` to `meta` and get a generated Docs page, and you know `@storybook/addon-docs` must be explicitly installed in v9+ because `@storybook/addon-essentials` was dismantled.
- You know a story's name comes from the export identifier unless overridden, and that `title` on `meta` controls sidebar placement.
- You can distinguish `args` (inputs to the component) from `parameters` (configuration for Storybook and its addons).

## Level 3 — You can bootstrap and drive the Angular renderer without copying blindly

- You know there are **two** Angular packages — `@storybook/angular` (Webpack 5) and `@storybook/angular-vite` — and you can state which one a given repo uses by reading `framework.name` in `.storybook/main.ts`.
- You know the Webpack package documents Angular ≥18.0 <23.0, and that `@storybook/angular-vite` is the recommended choice for Angular ≥21.
- You write Angular story types in the Angular convention — `Meta<YourComponent>` / `StoryObj<YourComponent>` — rather than copying the React `satisfies Meta<typeof Component>` / `StoryObj<typeof meta>` idiom.
- You can use `moduleMetadata({ imports, declarations, providers })` and correctly place a standalone component in `imports`, not `declarations`.
- You can use `applicationConfig({ providers: [...] })` for root-level provide-style functions (e.g. `provideAnimationsAsync()`, `provideHttpClient()`, `importProvidersFrom(...)`) and explain why a missing animations provider breaks a Material story.
- You can run Storybook through the Angular CLI builders (`ng run <project>:storybook`, `ng run <project>:build-storybook`) when using `@storybook/angular`.

## Level 4 — You design the story API deliberately, not accidentally

- You can hand-author `argTypes` with an explicit `control` type (select, boolean, radio, object) instead of accepting whatever was inferred.
- You know Angular derives prop tables and control inference from **Compodoc**, not react-docgen, and you can enable it on the Angular builder with `"compodoc": true` and `"compodocArgs": ["-e", "json", "-d", "."]`.
- You know that without Compodoc, Angular `argTypes` inference is thin and must be written by hand — and you do not assert that signal inputs (`input()`, `model()`, `output()`) render ideal controls, because that is not something you have verified in your installed version.
- You can write a custom `render` returning `{ props, template }` and use `argsToTemplate(args)` so bindings stay reactive rather than being inlined as literals.
- You can look at a story whose controls are a wall of untyped strings and name exactly which piece of metadata is missing.
- You use `args` to expose the props that matter and hide or lock the ones that do not, treating the Controls panel as a critique of your component's public API.

## Level 5 — You control global context: decorators, parameters, globals

- You can write a decorator at story, meta, and preview level, and state the order in which they compose.
- You can use `componentWrapperDecorator` in Angular in both forms — a template callback receiving the story string, and a component reference containing `<ng-content>`.
- You can apply `moduleMetadata` globally in `preview.ts` so every story gets shared imports and providers, and you can explain the cost of doing so.
- You can register a `globalTypes` toolbar control (theme, locale) and a decorator that reads it, and you know `initialGlobals` sets the starting value.
- You know per-story globals exist (theme/viewport/locale context attachable per story, introduced in v9) and can set a story's theme without a bespoke wrapper.
- You can state why a heavy global decorator in `preview.ts` is a liability for build-graph-based tooling downstream.

## Level 6 — Your docs are read by non-engineers

- You can control autodocs precisely: `tags: ['autodocs']` at meta, story, or `preview.ts` level, and `tags: ['!autodocs']` to opt a component out.
- You can write an MDX docs page that composes prose with real stories rather than duplicating code samples in fenced blocks.
- You write component and prop descriptions where the tooling actually reads them — for Angular, JSDoc comments consumed by Compodoc.
- You can produce a usage page that answers "when do I use this vs that" — the question designers and PMs actually arrive with — not just a prop table.
- You know `@storybook/addon-storysource` and `@storybook/addon-mdx-gfm` were removed in v9 and do not reach for them.
- You can point to a docs page and name who it is for and what decision it helps them make.

## Level 7 — You find and prove accessibility failures inside stories

- You have `@storybook/addon-a11y` installed as a separate package (it is not bundled) and can read its violation output down to the specific axe rule and offending node.
- You know the v9 a11y parameter changes: the `manual` parameter was removed, the `element` parameter was replaced by `context` (axe-core Context API), and `globals.a11y.manual` now exists.
- You can scope an a11y check to a subtree with `context` rather than scanning the whole canvas.
- You can distinguish a real violation from a false positive caused by the story's isolation (missing landmark, missing page-level `lang`) and handle it deliberately instead of blanket-disabling the rule.
- You can write a story whose *purpose* is to expose an a11y failure state (error message not announced, focus trap missing) and prove the fix.
- You know axe cannot detect every failure, and you can name categories it misses that still need manual keyboard and screen-reader passes.

## Level 8 — Your stories are tests

- You can write a `play` function that drives a story after render and assert on the result, importing `expect`, `userEvent`, `within`, and `fn` from `storybook/test` (not the frozen `@storybook/test` package).
- You use `fn()` for spy args so you can assert a component emitted the right output/event.
- You can run interaction tests headlessly in CI and read a failure back to the exact step in the play function.
- You know `@storybook/addon-vitest` is the current Vitest-powered test path (renamed from `@storybook/experimental-addon-test`, stabilized in v9, min Vitest 3, Vitest 4 supported in SB 10).
- You know `@storybook/test-runner` carries an explicit superseded notice and that new Vite-powered setups should use the Vitest addon — and you can explain what that means for a Webpack-based `@storybook/angular` repo.
- You can articulate what interaction tests catch that unit tests do not, and where you'd add visual regression (Chromatic snapshots vs baselines) on top.

## Level 9 — You can inherit a drifted Storybook and make it healthy

- You can audit an unfamiliar `.storybook/` in one pass: builder, framework package, story globs, addon list, decorators in `preview.ts`, and anything patched or vendored.
- You can read a `main.ts` full of removed or merged addons and produce the correct modern equivalent — knowing that actions, controls, interactions, viewport, backgrounds, measure, outline, toolbars, and highlight merged into core, while `@storybook/addon-a11y`, `@storybook/addon-docs`, `@storybook/addon-vitest`, and `@storybook/addon-themes` remain separate installs.
- You can perform the import migration: `@storybook/test` → `storybook/test`, `@storybook/addon-actions` → `storybook/actions`, `@storybook/addon-viewport` → `storybook/viewport`, `@storybook/addon-highlight` → `storybook/highlight`, `@storybook/manager-api|preview-api|theming` → `storybook/*`.
- You can sequence a major upgrade rather than jumping: you know 9.0 raised Node/TS/package-manager floors, required `.storybook/main.*` to be valid ESM (no `require`, `__dirname`, `__filename`), required explicit extensions on relative imports, and raised Angular's floor to 18+; and that 10.0's sole breaking change is ESM-only, with `tsconfig` needing a `moduleResolution` of `bundler`/`node16`/`nodenext`, local addon paths and `core.builder` fully resolved via `import.meta.resolve()`.
- You can diagnose a drifted *convention* layer, not just config: duplicated wrapper components, three competing mock strategies, stories that only render because of a global decorator, titles that no longer match the sidebar taxonomy.
- You can decide — and defend — whether to migrate `@storybook/angular` to `@storybook/angular-vite`, based on the project's Angular version and whether it wants the Vitest addon.
- You can stage the work so the Storybook is green at every commit, and you can say which stories you deliberately deleted rather than repaired.

## Level 10 — You run Storybook as a governed product

- You can state Storybook's coverage numerically for your codebase — which components have stories, which states are represented — and where the gaps are load-bearing.
- You have Storybook building in CI on every PR and can explain what a red build blocks.
- You can configure Chromatic as the visual guard: `chromatic` in `devDependencies`, `CHROMATIC_PROJECT_TOKEN` as a CI secret, a script like `chromatic --exit-zero-on-changes`, and blocking status checks via branch protection.
- You can distinguish **UI Tests** (automated regression against stored baselines — visual, interaction, a11y) from **UI Review** (human approval of intentional change, diffed against the PR's merge base), and you adopt UI Review only after baselines are approved and UI Tests are green.
- You can tune snapshot cost: TurboSnap via `--only-changed`, what forces a full rebuild (Storybook config changes, anything imported by `preview.js`, static folder changes, `package.json` without a valid lockfile), and that modes multiply snapshots and each mode carries its own baseline keyed on the mode name.
- You have named owners, a contribution convention, and a written answer to "which components must have stories."
- You can make the budget argument in both directions: when Storybook earns its cost, and when a team should not adopt it.
- You can hand the whole system to another engineer with documentation they can act on without you.

---

See also: [the route up](./concepts.md) · [the lessons](./_index.md) · [design-systems](../design-systems/_index.md) · [accessibility](../accessibility/_index.md) · [testing-strategy](../testing-strategy/_index.md)
