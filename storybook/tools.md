# Storybook — Instrument Panel

This is the reference page, not the tour. You've read the lessons (or you're skipping straight here because you need an answer at 4:45pm before a demo) — this is where you look up which tool does what, what its power move is, and where it'll quietly bite you.

Scope: Storybook 10.x core, the Angular renderers (`@storybook/angular` and `@storybook/angular-vite`), and Chromatic. Versions and API shapes below are pinned to what was verifiable on npm/docs as of 31 Jul 2026 — see [concepts.md](./concepts.md) if you need the underlying mental models instead of the tool-by-tool rundown.

## Toolbox at a glance

| Tool | What it's for | When to reach for it |
|---|---|---|
| **CSF3 story files** (`*.stories.ts`) | Declaring a component's states as data (`meta` + named `Story` exports) | Always — this is the unit of everything else in this table |
| **`moduleMetadata`** decorator | Wiring Angular `imports`/`declarations`/`providers` so a component can render in isolation | Any component with an NgModule dependency, a service injection, or a standalone-component import |
| **`applicationConfig`** decorator | Supplying app-root providers (animations, HTTP client, router) | Component depends on something that must live at the application injector, not a feature module's |
| **`componentWrapperDecorator`** | Wrapping the rendered story in markup or a host component | Component needs surrounding layout context (padding, a card, a themed shell) to make sense visually |
| **Custom `render` + `argsToTemplate`** | Hand-authoring a story's template when the default single-component render isn't enough | Multi-component compositions, slotted content, anything controls alone can't express |
| **Controls addon** | Auto-generated UI for live-editing args | Every story, for free, once args exist — the reason PMs stop pinging you for a demo build |
| **Compodoc** | Static analysis that populates argTypes/controls from your component's JSDoc | Any Angular project that wants real control types instead of hand-written argTypes |
| **`@storybook/addon-docs`** | Autodocs pages, MDX, the docs tab | The moment a non-engineer needs to read your components' contract |
| **`@storybook/addon-a11y`** | Axe-core violations surfaced per story, in dev and in CI | Every project, from day one — retrofitting a11y later is 10x the pain |
| **Play functions + `storybook/test`** | Scripted interaction inside a story (click, type, assert) | States that require user interaction to reach (opened dropdown, submitted form, error state) |
| **Test runner / Vitest addon** | Running play functions and (via the addon) visual/interaction/a11y tests headlessly in CI | Gating merges on "the stories that supposedly pass actually pass" |
| **Chromatic CLI** | Cloud visual regression — snapshot every story, diff against baseline | Any team that has been burned by a silent CSS regression once |
| **Chromatic TurboSnap** | Skips re-snapshotting stories a commit couldn't have affected | Repo has grown past "just snapshot everything, who cares about cost" |
| **Chromatic Modes** | One story, many global configurations (theme × viewport × locale) snapshotted together | You maintain more than one theme, breakpoint, or locale and need all of them under regression |
| **Chromatic UI Review** | Human sign-off workflow diffing PR branch against merge-base | Intentional visual changes need a reviewer's yes before merge, distinct from "did we break anything" |

## The core tools, covered deeply

### CSF3 story files

**What it is.** A story file exports a default `meta` object (which component, which decorators, which default args) and named exports, each one a `Story`. This is not Storybook-specific ceremony — it's the API surface every other tool in this document reads from. Controls infers from it. Docs renders from it. Chromatic snapshots it. Play functions attach to it.

Angular's typing convention differs from the React-flavored docs you'll find everywhere online. React writes `Meta<typeof meta>` via `satisfies`; Angular writes the generic over the **component class itself**:

```ts
import { Meta, StoryObj } from '@storybook/angular';
import { YourComponent } from './your.component';

const meta: Meta<YourComponent> = { component: YourComponent };
export default meta;

type Story = StoryObj<YourComponent>;
export const Base: Story = {};
```

**Power move.** Treat `meta.args` as the component's *default, sane state* and let every story override only what differs. A story file where every export re-declares all ten args is a story file that will drift the moment someone adds an eleventh — the whole point of args is that `Base` carries the defaults and `Disabled: Story = { args: { disabled: true } }` reads as a diff against them.

**Blind spot.** CSF Factories (`defineMain`/`definePreview`, `preview.meta().story()`) exist and are real in Storybook 10 — but only at **Preview status, React-only**, as of 10.5.5. Angular examples of it live in `next`-branch docs marked experimental. If you copy a CSF-Factories snippet into an Angular codebase because it looked modern on a blog post, it will not work. CSF3 (the form above) is canonical for Angular for the whole 10.x line as far as anyone can currently verify.

### `moduleMetadata`

**What it is.** The workhorse decorator for satisfying an Angular component's dependencies inside Storybook's isolated render tree. It takes `imports` (NgModules *or* standalone components), `declarations` (things used only in the story's template), and `providers`.

```ts
import { Meta, moduleMetadata, StoryObj } from '@storybook/angular';

const meta: Meta<YourComponent> = {
  component: YourComponent,
  decorators: [
    moduleMetadata({
      imports: [SharedUiModule, StandaloneChip],
      declarations: [],
      providers: [{ provide: DATA_SERVICE, useValue: fakeDataService }],
    }),
  ],
};
```

Apply it at meta level (every story in the file gets it), at individual-story level (one story needs something extra), or in `preview.ts` (every story in the whole Storybook gets it — reserve this for things that are truly global, like a design-system module).

**Power move.** Put your fakes in `providers`, not real services. The instant you find yourself importing `HttpClientModule` or a real `DataService` into a story's `moduleMetadata` just to make the compiler happy, stop — you've turned a component workshop into an integration test with extra steps, and now every story is one backend hiccup away from failing to render. A `useValue` stub that returns static, story-appropriate data is almost always the right call.

**Blind spot.** Standalone components go in `imports`, never `declarations` — an easy typo to carry over from years of NgModule muscle memory, and the compiler error you get back ("is not a known element") does not obviously point at "wrong metadata key," it reads like a missing-import problem in the component itself, so people go debug the wrong file.

### `applicationConfig`

**What it is.** For providers that must exist at the **application root** rather than inside a module or component injector — the textbook case is `provideAnimationsAsync()`, but the same applies to `provideHttpClient()` or `importProvidersFrom(SomeModule)` when the thing you're wiring genuinely needs root-level registration.

```ts
import { type Meta, type StoryObj, applicationConfig } from '@storybook/angular-vite';
import { provideAnimationsAsync } from '@angular/platform-browser/animations/async';

const meta: Meta<ChipsModule> = {
  component: ChipsModule,
  decorators: [applicationConfig({ providers: [provideAnimationsAsync()] })],
};
```

**Power move.** You can layer a second `applicationConfig` at the per-story level via a `render` function, and its providers **merge** with the meta-level ones rather than clobbering them:

```ts
export const WithCustomApplicationProvider: Story = {
  render: () => ({
    applicationConfig: { providers: [ /* additional, merged with meta-level */ ] },
  }),
};
```

Use that merge behavior deliberately — it's the clean way to give one story an extra provider (a feature flag, a locale override) without duplicating the whole application config in every story that needs a small variation.

**Blind spot.** Reaching for `moduleMetadata` when the actual problem is application-root-scoped is the single most common cause of "why does this only break in Storybook" for animation-dependent components. If a component silently no-ops its animations in the story but works in the real app, the fix is almost always `applicationConfig` with the async animations provider, not another attempt at `moduleMetadata`.

### `componentWrapperDecorator`

**What it is.** Wraps the rendered story output in either a template string or a host component. Two forms:

```ts
componentWrapperDecorator((story) => `<div style="margin: 3em">${story}</div>`)
componentWrapperDecorator(Parent) // Parent's template must contain <ng-content>
```

**Power move.** Use the component-reference form when the "wrapper" is itself a real piece of your design system (a card shell, a themed container) — you get the actual production wrapper instead of a hand-rolled `<div>` that drifts from what ships. The template-string form is for cosmetic story-viewing conveniences (margin, a background swatch) that have no business existing in production code.

**Blind spot.** This decorator changes what gets snapshotted. If you add wrapper margin/padding after Chromatic baselines exist, every story using that decorator will show a "regression" that's really just your own wrapper change — expected, but it'll alarm whoever's triaging the UI Tests build if they don't know to look here first.

### Custom `render` + `argsToTemplate`

**What it is.** The documented escape hatch for stories the default single-component render can't express — multiple components composed together, projected content, anything with structure beyond "render this component with these inputs."

```ts
export const PrimaryInAlert: Story = {
  args: { primary: true, label: 'Button' },
  render: (args) => ({
    props: args,
    template: `<demo-alert>Alert text<demo-button ${argsToTemplate(args)}></demo-button></demo-alert>`,
  }),
};
```

**Power move.** `argsToTemplate(args)` emits `[key]="key"` bindings against template variables, not inlined literals — which is the whole reason Controls still works reactively on a custom-rendered story. Hand-writing `[label]="'Button'"` yourself defeats Controls silently; nothing errors, the control panel just stops doing anything when you drag its slider.

**Blind spot.** Custom `render` is a trapdoor out of CSF's declarative model, and it's tempting to reach for it the moment a story feels slightly awkward. Every custom `render` is a story Compodoc-driven argType inference, autodocs prop tables, and future automated doc generation partially stop understanding — because they're built for "component + args," not "arbitrary template you wrote." Use it for genuine composition needs, not for things `moduleMetadata` or a second story would solve more plainly.

## Choosing under pressure

You have five minutes before a demo and a component won't render. In order:

1. **Compiler complains about an unknown element / missing import** → `moduleMetadata`, `imports`. Standalone component? It goes in `imports`, not `declarations` — check that first, it's the most common five-minute waster.
2. **Component renders but something that depends on app-root wiring is silently broken** (animations don't fire, HTTP call throws "no provider," router-dependent directive is inert) → `applicationConfig`, not `moduleMetadata`. If you've already tried `moduleMetadata` twice and it's still broken, this is almost certainly why.
3. **Component renders correctly but looks wrong in isolation** (no padding, no background, floats oddly) → `componentWrapperDecorator`. Don't reach for a custom `render` just to add a `<div>`.
4. **You need to show two components together, or project content into slots** → custom `render` + `argsToTemplate`. Accept the docs/Controls tradeoff knowingly rather than discovering it later.
5. **Controls panel edits do nothing** → check whether a custom `render` inlined literal values instead of using `argsToTemplate`. This is the single most common "Controls is broken" report that isn't actually a Storybook bug.
6. **argTypes/control types look wrong or missing entirely** (a boolean input renders as a free-text field) → Compodoc isn't wired, or you're on Angular signal inputs (`input()`/`model()`), which have historically been poorly extracted by Compodoc. Don't burn your five minutes chasing a "bug" — hand-write the `argTypes` for that prop and move on; this is a known rough edge, not something you'll fix under deadline.
7. **A story that passed yesterday is red in CI today, and nobody touched that component** → don't assume the component broke. Check whether `preview.ts` changed, a barrel-imported decorator moved, or a dependency bump landed — TurboSnap and the test runner both key off exactly this kind of blast radius, and the "unrelated" file is usually the actual cause.

The meta-rule: **symptom location lies about cause location** in this stack more than most. A rendering failure is often a wiring failure one decorator away, not a bug in the component you're staring at.

## Setup that pays rent

Everything here is a one-time cost that keeps paying back for the life of the project. Do it during setup, not "when we have time" — you won't.

**1. Install `@storybook/addon-docs` and `@storybook/addon-a11y` explicitly, on day one.**
Since v9, neither ships bundled — `@storybook/addon-essentials` was dismantled, so docs and accessibility are opt-in installs (`npx storybook add @storybook/addon-docs`, same pattern for a11y). Teams that skip this at setup end up retrofitting accessibility checks onto a hundred existing stories later, which is a much worse afternoon than adding the addon before story #1 exists.

**2. Turn on Compodoc in `angular.json`, not per-developer local config.**
```json
{
  "compodoc": true,
  "compodocArgs": ["-e", "json", "-d", "."]
}
```
on the storybook builder target. Without it, Controls and autodocs prop tables are thin-to-useless — you'll hand-author every `argTypes` entry forever, which is exactly the kind of tax that quietly convinces a team Storybook "isn't worth the upkeep." One config block, once, avoids that.

**3. Decide `@storybook/angular` vs `@storybook/angular-vite` at project start, not mid-project.**
Official guidance: Angular ≥18 supports the Webpack-based `@storybook/angular`; Angular ≥21 is steered toward `@storybook/angular-vite` for faster builds and Vitest-addon compatibility. Switching renderer mid-project touches every story's import specifiers (same symbols, different package) — cheap on day one, an afternoon of sed-and-pray six months in.

**4. Set `tags: ['autodocs']` globally in `preview.ts`, opt individual components out.**
```ts
// preview.ts
export default { tags: ['autodocs'] };
```
Then `tags: ['!autodocs']` on the rare component that genuinely shouldn't have a docs page. Defaulting to "docs on" means every new component a teammate adds gets documentation without anyone remembering to flip a switch — the alternative (opt-in per component) reliably produces a Storybook where half the components have docs and nobody agrees on why.

**5. Audit `preview.ts`'s imports before you turn on TurboSnap.**
TurboSnap traces the dependency graph to decide which stories a commit could have affected; anything imported by `preview.ts` is treated as touching *everything*. A barrel file (`export * from './decorators'`) imported there means one unrelated decorator edit invalidates your entire TurboSnap savings for that build. Import only the specific global decorators/parameters you need directly, not a barrel — this is boring to check once and expensive to discover after three months of "why is TurboSnap not saving us anything."

**6. Wire Chromatic into CI with `--exit-zero-on-changes`, and reserve `--auto-accept-changes` for `main` only.**
```json
"chromatic": "chromatic --exit-zero-on-changes"
```
`CHROMATIC_PROJECT_TOKEN` as a CI secret, `chromatic` in `devDependencies`. The `--exit-zero-on-changes` flag matters from day one: without it, the *first* legitimate visual change anyone makes fails the build, and the team's first experience of Chromatic is "it's blocking me for no reason," which is how projects end up with Chromatic disabled in CI within a month. Let visual diffs surface as a status check to review, not a hard failure, until baselines are actually stable — then tighten via branch protection once the team trusts the signal.

**7. Define Chromatic Modes once, in `.storybook/modes.ts`, before your theme/viewport count grows.**
```ts
export const allModes = {
  'dark desktop': { theme: 'dark', viewport: 'large' },
  'light mobile': { theme: 'light', viewport: 'small' },
} as const;
```
Modes stack across project/component/story `parameters.chromatic.modes`, and each mode gets its **own baseline, keyed on the mode's name**. Naming them well up front matters — rename a mode later and you silently orphan its baseline and start a fresh approval cycle for every story using it. Cheap to get right at setup, mildly maddening to notice after the fact when "regressions" turn out to just be a renamed mode with no baseline yet.

---
Related: [concepts.md](./concepts.md) for the mental models these tools implement, [_index.md](./_index.md) for the guide map, [L07](./lessons/L07-the-accessibility-addon.md) for the a11y addon in depth, [L08](./lessons/L08-play-functions-and-interaction-tests.md) for play functions and the test runner, [L09](./lessons/L09-inheriting-and-upgrading-a-drifted-storybook.md) for what to do when the setup above wasn't done from day one.
