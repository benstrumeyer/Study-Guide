# Dictionary

> Every term you'll meet across the 10 rungs of this guide, defined plainly and pinned to where it shows up in practice.

## Core Storybook concepts

**Story** — A single rendered state of a component (e.g. "Button / Primary", "Button / Disabled"). The atomic unit of Storybook; one function/object per state. Introduced conceptually in [L02](./lessons/L02-first-story-and-csf3.md).

**CSF (Component Story Format)** — The file format for writing stories: a default export (`meta`) describing the component, plus named exports, each one a story. **CSF3** is the current stable generation — stories are plain objects (`{ args: {...} }`) rather than render functions, letting Storybook infer as much as possible. See [L02](./lessons/L02-first-story-and-csf3.md).

**CSF Factories (aka "CSF Next")** — The next-generation authoring API, built around `defineMain()` / `definePreview()` and `preview.meta()` / `meta.story()` calls instead of plain object exports. At Storybook 10.5.5 this is **Preview status and React-first**; Angular support is experimental/unshipped-for-GA. Mentioned in [L02](./lessons/L02-first-story-and-csf3.md) and [L03](./lessons/L03-the-angular-renderer.md) as a forward-looking note, not the default pattern to teach.

**`meta`** — The default export of a story file. Declares which `component` the file's stories belong to, plus shared `args`, `argTypes`, `decorators`, `parameters`, and `tags` that apply to every story in the file unless a story overrides them. See [L02](./lessons/L02-first-story-and-csf3.md).

**`Meta<T>` / `StoryObj<T>`** — TypeScript utility types for typing `meta` and individual stories. React idiom types over `typeof meta` (`StoryObj<typeof meta>`); **Angular idiom types over the component class itself** (`Meta<YourComponent>`, `StoryObj<YourComponent>`) — a real, easy-to-miss difference. See [L03](./lessons/L03-the-angular-renderer.md).

**Args** — The named inputs a story is rendered with — the story-level equivalent of props. In Angular specifically, args map onto the component's **`@Input`s and `@Output`s**; changing an arg re-renders the story with new bindings. Central to [L04](./lessons/L04-args-controls-and-story-api.md), introduced in [L02](./lessons/L02-first-story-and-csf3.md).

**Controls** — The addon-driven UI panel that turns `argTypes` into interactive widgets (text box, boolean toggle, select, color picker...) so a non-engineer can manipulate a story's args live in the browser. Core subject of [L04](./lessons/L04-args-controls-and-story-api.md).

**`argTypes`** — Metadata describing each arg: its control type, options, description, default value. Can be authored by hand or inferred automatically from source analysis (see **Compodoc** below, for Angular). See [L04](./lessons/L04-args-controls-and-story-api.md).

**Decorator** — A wrapper function that renders around a story (or all stories in a file, or all stories globally) to supply context the component needs but shouldn't own itself — routing, theming, DI providers, layout chrome. The general concept lives in [L05](./lessons/L05-decorators-parameters-and-globals.md); Angular's specific decorator flavors (`moduleMetadata`, `applicationConfig`, `componentWrapperDecorator`) live in [L03](./lessons/L03-the-angular-renderer.md).

**Parameters** — Static, non-arg metadata attached to a story/component/project that addons read to change their own behavior (e.g. a layout parameter, an a11y config, a Chromatic mode config). Unlike args, parameters aren't meant to be edited live via Controls. See [L05](./lessons/L05-decorators-parameters-and-globals.md).

**Globals / `globalTypes` / `initialGlobals`** — Project-wide state (theme, locale, viewport) that isn't owned by any single story but that stories and decorators can read and react to — the toolbar-level switches at the top of the Storybook UI. Declared in `preview.ts`. Storybook 9 added **story globals**, i.e. per-story overrides of this global context. See [L05](./lessons/L05-decorators-parameters-and-globals.md).

**`.storybook/main.ts`** — The project-level config file: which files are stories (`stories`), which addons load (`addons`), and which renderer/builder to use (`framework: { name, options }`). See [L03](./lessons/L03-the-angular-renderer.md) and [L05](./lessons/L05-decorators-parameters-and-globals.md).

**`.storybook/preview.ts`** — The config file for everything that applies across every story: `parameters`, `decorators`, `globalTypes`, `initialGlobals`, `tags`. See [L05](./lessons/L05-decorators-parameters-and-globals.md).

**Tags** — String labels (`tags: ['autodocs']`, `tags: ['!autodocs']`) attached to a meta, a story, or globally, used to opt components in or out of behavior like autodocs generation, or to filter/organize the sidebar. See [L06](./lessons/L06-documentation-autodocs-and-mdx.md).

## Rendering & framework layer

**Renderer** — The package that teaches Storybook how to mount a specific framework's components (`@storybook/angular`, a React renderer, etc.). [L03](./lessons/L03-the-angular-renderer.md) is entirely about the Angular renderer.

**`@storybook/angular`** — The long-standing Angular renderer package, Webpack 5 based, wired into the project as Angular CLI builders (`ng run <project>:storybook` / `ng run <project>:build-storybook`). Supports Angular ≥18.0 <23.0. See [L03](./lessons/L03-the-angular-renderer.md).

**`@storybook/angular-vite`** — The newer Angular renderer package, running its build through the AnalogJS Vite plugin. Officially recommended over `@storybook/angular` for Angular ≥21 projects wanting faster builds and Vitest-addon support. Same version line as every other Storybook package (10.5.5). See [L03](./lessons/L03-the-angular-renderer.md).

**Builder** — The underlying bundler Storybook uses to compile stories and preview code (Webpack 5 or Vite). Which builder is active depends on which of the two Angular renderer packages is installed. See [L03](./lessons/L03-the-angular-renderer.md).

**`moduleMetadata`** — An Angular-specific decorator supplying `imports` (NgModules or standalone components), `declarations` (template-used components), and `providers` for a story's Angular module context. Standalone components go in `imports`, not `declarations`. See [L03](./lessons/L03-the-angular-renderer.md).

**`applicationConfig`** — An Angular-specific decorator for application-root-level providers — the modern `provide*()` functions like `provideAnimationsAsync()` or `provideHttpClient()`. Can be set at meta level and merged with additional providers at story level via a `render` function. See [L03](./lessons/L03-the-angular-renderer.md).

**`componentWrapperDecorator`** — An Angular-specific decorator that wraps a rendered story in surrounding markup (a template string callback) or inside a host component that contains `<ng-content>`. See [L03](./lessons/L03-the-angular-renderer.md).

**`argsToTemplate`** — A helper used inside a custom `render` function that turns an args object into `[key]="key"` Angular property bindings in a template string, keeping them reactive (bound to template variables) rather than inlined as static literals. See [L03](./lessons/L03-the-angular-renderer.md).

**Compodoc** — The static-analysis tool Angular's renderer uses (in place of React's react-docgen) to read your JSDoc comments and infer prop tables / control types for Controls and docs. Enabled via `"compodoc": true` in `angular.json`'s Storybook builder config. Without it, `argTypes` inference is thin. See [L03](./lessons/L03-the-angular-renderer.md) and [L04](./lessons/L04-args-controls-and-story-api.md).

**Signal-based inputs (`input()`, `model()`, `output()`)** — Angular's newer reactive-primitive alternative to decorator-based `@Input`/`@Output`. Current (2026) behavior of Compodoc/Controls inference against signal inputs is **unverified** — do not assume it "just works." Flagged in [L03](./lessons/L03-the-angular-renderer.md).

## Documentation layer

**Autodocs** — Storybook's mechanism for auto-generating a documentation page per component from its stories and inferred prop tables, turned on via `tags: ['autodocs']`. Core subject of [L06](./lessons/L06-documentation-autodocs-and-mdx.md).

**MDX** — A Markdown-plus-JSX file format Storybook supports for hand-authored documentation pages that can embed live stories alongside prose. Covered in [L06](./lessons/L06-documentation-autodocs-and-mdx.md).

**`@storybook/addon-docs`** — The separately-installed addon that powers docs pages and autodocs generation. As of Storybook 9+, docs are **no longer bundled by default** — this addon must be explicitly added. See [L06](./lessons/L06-documentation-autodocs-and-mdx.md).

**Docs page** — The rendered documentation view for a component: description, prop/argTypes table, and embedded story canvases. What "autodocs" produces. See [L06](./lessons/L06-documentation-autodocs-and-mdx.md).

## Accessibility layer

**`@storybook/addon-a11y`** — The accessibility addon; runs axe-core checks against the rendered story and surfaces violations in a dedicated panel. Entire subject of [L07](./lessons/L07-the-accessibility-addon.md).

**axe-core** — The underlying open-source accessibility rules engine that both `addon-a11y` and Chromatic's accessibility tests are built on. See [L07](./lessons/L07-the-accessibility-addon.md).

**a11y `context` parameter** — The Storybook 9+ mechanism (replacing the removed `element` parameter and `manual` flag) for scoping which DOM the axe-core Context API checks — plus the new `globals.a11y.manual` global for toggling manual-run mode. See [L07](./lessons/L07-the-accessibility-addon.md).

**Violation** — An axe-core finding that an element fails a specific accessibility rule (e.g. insufficient color contrast, missing label). What the a11y panel lists per story. See [L07](./lessons/L07-the-accessibility-addon.md).

## Testing layer

**Play function** — A function attached to a story that runs after render, driving the component programmatically (click, type, hover) to test interaction behavior directly inside Storybook's own runtime. Core subject of [L08](./lessons/L08-play-functions-and-interaction-tests.md).

**`storybook/test`** — The current import path (replacing the frozen `@storybook/test` package) for testing utilities used inside play functions: `expect`, `userEvent`, `fn`, `within`. See [L08](./lessons/L08-play-functions-and-interaction-tests.md).

**Interaction test** — A test built on a play function that simulates user interaction and asserts on the result; one of the three pillars of Storybook Test (alongside visual and accessibility tests). See [L08](./lessons/L08-play-functions-and-interaction-tests.md).

**Test runner (`@storybook/test-runner`)** — A CLI tool (0.24.4) that executes every story's play function headlessly, outside the browser UI, typically in CI. Officially **superseded by the Vitest addon** for any Vite-powered framework — mentioned in [L08](./lessons/L08-play-functions-and-interaction-tests.md) as the tool this guide's rung is really about, alongside the direction Storybook is moving.

**`@storybook/addon-vitest`** — The addon (renamed and stabilized from `@storybook/experimental-addon-test`) that runs Storybook's interaction/visual/a11y tests through Vitest directly, as the modern replacement path for the standalone test runner. Supports Vitest 4 as of Storybook 10. See [L08](./lessons/L08-play-functions-and-interaction-tests.md).

**Storybook Test** — The umbrella name (introduced in v9) for the unified, Vitest-powered testing story spanning interaction, accessibility, and visual (Chromatic) testing, plus the Test Widget UI (watch mode, coverage, story generation). See [L08](./lessons/L08-play-functions-and-interaction-tests.md).

**`.test` method (experimental)** — A Storybook 10 feature for attaching a test directly to a story via a new `.test` method; syntax and status are not yet fully documented/verified. Noted in [L08](./lessons/L08-play-functions-and-interaction-tests.md) as an emerging pattern to watch, not to teach as settled.

**Module automocking / `sb.mock`** — A Storybook 10 feature (modeled on Vitest's `vi.mock`) that lets stories automatically mock imported modules, working in both Vite and Webpack, in dev and static builds. Exact API surface is still thin in the docs. Mentioned in [L08](./lessons/L08-play-functions-and-interaction-tests.md).

## Visual regression & review (Chromatic)

**Chromatic** — The hosted visual-testing/review service built by the Storybook team; builds your Storybook in the cloud, renders every story, and diffs it against history. The CLI package is `chromatic` (18.1.0). Backbone of [L09](./lessons/L09-inheriting-and-upgrading-a-drifted-storybook.md) and [L10](./lessons/L10-storybook-as-a-governed-product.md).

**Snapshot** — One captured render of one story, in one browser, at one viewport, under one mode. The unit Chromatic bills and diffs. See [L10](./lessons/L10-storybook-as-a-governed-product.md).

**Baseline** — The last snapshot for a given story (and mode) that a human explicitly accepted. New snapshots are diffed against it. Tracked per branch and reconciled via Git ancestry. See [L10](./lessons/L10-storybook-as-a-governed-product.md).

**Accept / Deny** — The two responses to a visual diff in Chromatic: accept makes the new render the baseline; deny flags it as a regression. See [L10](./lessons/L10-storybook-as-a-governed-product.md).

**UI Tests** — Chromatic's automated regression-guard workflow: compares the current build to the stored baseline to catch *unintentional* changes (visual, interaction, accessibility). Distinct from UI Review. See [L10](./lessons/L10-storybook-as-a-governed-product.md).

**UI Review** — Chromatic's human-collaboration workflow for *intentional* changes: diffs the latest PR-branch commit against the merge base, assigns reviewers, tracks change requests, and requires reviewer approval. Meant to be adopted once UI Tests are already green. See [L10](./lessons/L10-storybook-as-a-governed-product.md).

**Merge base** — The shared git ancestor commit of a PR branch and its target branch; what UI Review diffs the PR's latest commit against. See [L10](./lessons/L10-storybook-as-a-governed-product.md).

**TurboSnap** — A Chromatic optimization (`--only-changed`) that uses Git history plus the bundler's dependency graph to snapshot only stories actually affected by a commit, copying the rest from baseline at a fraction of the cost. Falls back to a full rebuild on config changes, lockfile mismatches, `preview.js`-imported file changes, and a few other triggers. See [L09](./lessons/L09-inheriting-and-upgrading-a-drifted-storybook.md) and [L10](./lessons/L10-storybook-as-a-governed-product.md).

**`--untraced` / `--externals`** — TurboSnap-related flags: `--untraced` excludes files from dependency tracing (reduces over-invalidation); `--externals` declares assets that aren't part of the bundle graph but should still trigger a rebuild if changed. See [L10](./lessons/L10-storybook-as-a-governed-product.md).

**Mode** — A named global configuration (theme, viewport, locale, etc.) that a story can be snapshotted under, built on Storybook globals plus decorators. Each mode gets independent baselines and approvals keyed on its name. Defined conventionally in `.storybook/modes.ts`, applied via `parameters: { chromatic: { modes: {...} } }`. See [L10](./lessons/L10-storybook-as-a-governed-product.md).

**SteadySnap** — A Chromatic flake-reduction feature (stabilizes rendering, freezes dynamic content, uses burst capture); exact configuration/GA status unverified. Mentioned in [L10](./lessons/L10-storybook-as-a-governed-product.md) as a name to recognize, not a mechanism to teach in depth.

**`CHROMATIC_PROJECT_TOKEN`** — The secret used to authenticate CLI/CI calls to a specific Chromatic project. See [L10](./lessons/L10-storybook-as-a-governed-product.md).

**`chromatic.config.json`** — An alternative to CLI flags for Chromatic configuration, using camelCase keys where flags are kebab-case. See [L10](./lessons/L10-storybook-as-a-governed-product.md).

## Drift, migration & governance

**Drift** — The gap that accumulates between a Storybook install's config/addons/story patterns and current best practice when nobody actively maintains it — stale addon-essentials imports, CJS-era config, orphaned baselines. The problem [L09](./lessons/L09-inheriting-and-upgrading-a-drifted-storybook.md) is about diagnosing and fixing.

**ESM-only** — The sole breaking change in Storybook 10.0: CommonJS support was removed entirely, requiring `.storybook/main.*` and all configs to be valid ES modules. Central migration concern in [L09](./lessons/L09-inheriting-and-upgrading-a-drifted-storybook.md).

**`@storybook/addon-essentials` (dismantled)** — The former bundle addon (actions, controls, interactions, viewport, backgrounds, measure, outline, toolbars, highlight) that has been broken apart; those features are now core, and docs/a11y/vitest/themes must be installed separately. A key thing to detect and fix when inheriting an old project. See [L09](./lessons/L09-inheriting-and-upgrading-a-drifted-storybook.md).

**Import-path moves** — The renamed-in-9/10 import surfaces every drifted codebase tends to still use the old form of: `@storybook/test` → `storybook/test`, `@storybook/addon-actions` → `storybook/actions`, `@storybook/addon-viewport` → `storybook/viewport`, `@storybook/addon-highlight` → `storybook/highlight`, `@storybook/manager-api|preview-api|theming` → `storybook/*`. See [L09](./lessons/L09-inheriting-and-upgrading-a-drifted-storybook.md).

**Governed product** — The framing of [L10](./lessons/L10-storybook-as-a-governed-product.md): treating Storybook not as a dev toy but as an owned, CI-gated system with branch protection, blocking status checks, and clear ownership of baselines and review policy.

**Status check (GitHub)** — A PR-level pass/fail signal Chromatic posts automatically on a linked repo ("UI Tests", "Storybook Publish", "UI Review"), which can be made blocking via branch protection rules. See [L10](./lessons/L10-storybook-as-a-governed-product.md).

**`--exit-zero-on-changes`** — A Chromatic CLI flag that prevents CI from failing merely because visual diffs exist (as opposed to a Chromatic-side infrastructure failure) — diffs still need human accept/deny, but they don't red-X the build. See [L10](./lessons/L10-storybook-as-a-governed-product.md).

**`--auto-accept-changes`** — A Chromatic CLI flag that auto-approves diffs on a given branch (typically `main`), used to keep a trunk branch's baselines current without manual review. See [L10](./lessons/L10-storybook-as-a-governed-product.md).
