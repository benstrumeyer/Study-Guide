# Decorators, parameters, and global context
> Supplying what args cannot — theming, viewports, i18n, and provider trees — via decorators at three levels, globalTypes toolbars, and per-story globals.

**Tier:** Intermediate  |  **Lesson handle:** decorators-parameters-globals

## Intuition

Think of a story like an actor walking onto a stage to deliver a line. Args are the actor's own props and costume — the things that belong to *them* specifically (a button's `label`, a card's `imageUrl`). But an actor doesn't build the stage, doesn't rig the lighting, and doesn't decide whether the audience is watching in "dark theatre" or "matinee daylight" mode. Someone else supplies that — the venue.

Decorators are the venue. They wrap around the actor (the rendered story) and supply the surrounding context: a router, a padding box, a themed background, a dependency-injection tree of services the component silently expects to exist. Globals are the house lighting board — a switch the *audience* (you, in the Storybook toolbar) can flip mid-show, and every actor on stage reacts to it without being told individually. Parameters are the venue's inventory sheet — static facts like "this theatre seats 400" or "the docs page for this story should render in `iframe` mode" — configuration *about* the story, not behavior wrapped *around* it.

The confusion that trips almost everyone up: decorators and globals often work *together* to produce the same visible effect (a themed story), which makes them feel interchangeable. They are not. A decorator is a hard-coded wrapper; a global is a value that changes at runtime and a decorator reads it. You can have one without the other, and understanding which one your teammate did without will save you from a very confusing debugging session six months from now.

## What's actually happening

### Three levels, one composition order

Storybook lets you attach `decorators` at three places, and they don't override each other — they **compose**, like nested Russian dolls:

1. **Story level** — `decorators` on the exported story object. Narrowest scope, applies to that one story only.
2. **Meta level** — `decorators` on the default-exported `meta`. Applies to every story in that file.
3. **Preview level** — `decorators` in `.storybook/preview.ts`. Applies to *every story in the entire Storybook*.

The composition order is outside-in from preview → meta → story, meaning the **preview-level decorator wraps everything, and the story-level decorator is closest to the actual component**:

```mermaid
flowchart TB
    A["preview.ts decorator<br/>(outermost — wraps all stories)"] --> B["meta-level decorator<br/>(wraps all stories in this file)"]
    B --> C["story-level decorator<br/>(wraps just this story)"]
    C --> D["the rendered component"]
```
*Preview decorators are the outermost layer; story decorators sit closest to the component.*

If you register multiple decorators at the *same* level (an array), they nest in the order listed — the first one in the array ends up outermost among that group. Practically: put your broadest, most structural wrapper (a router or a DI provider tree) at the preview level, and your narrowest, story-specific tweak (a `<div style="width: 200px">` to test wrapping) at the story level.

### Angular's `componentWrapperDecorator` — two documented forms

Angular components frequently need visual or structural wrapping that has nothing to do with the component's own inputs — margin so a tooltip doesn't clip, a bordered container so you can see a transparent background, a parent that provides layout. `componentWrapperDecorator` is the Angular-specific tool for this, and it comes in two shapes.

**Form 1 — a template callback receiving the story as a string.** You get the already-rendered story markup as a string and return a new template with it interpolated in:

```ts
import { componentWrapperDecorator } from '@storybook/angular';

export const WithMargin: Story = {
  decorators: [
    componentWrapperDecorator((story) => `<div style="margin: 3em">${story}</div>`),
  ],
};
```

This is the quick-and-dirty option — good for spacing, borders, background colors, anything that's pure markup and doesn't need its own Angular logic.

**Form 2 — a component reference.** Instead of a template string, you pass an actual Angular component class. That component's template **must contain `<ng-content>`** — this is the non-negotiable contract, because `<ng-content>` is the slot where Storybook projects the story's rendered output:

```ts
@Component({
  selector: 'demo-frame',
  template: `
    <div class="demo-frame">
      <ng-content></ng-content>
    </div>
  `,
})
class DemoFrameComponent {}

export const Framed: Story = {
  decorators: [componentWrapperDecorator(DemoFrameComponent)],
};
```

Use the component-reference form when the wrapper needs to be a *real* Angular component — one with its own lifecycle hooks, its own styles encapsulation, or its own inputs you want to configure alongside the story.

> **Common misconception:** People assume `componentWrapperDecorator`'s string form lets you inject Angular directives or bindings into the wrapper (`<div *ngIf="...">${story}</div>`). It doesn't — the string is concatenated as static markup, not compiled as an Angular template with its own component context. If you need actual Angular behavior in the wrapper (directives, pipes, change detection), you need the component-reference form or `moduleMetadata`.

### `moduleMetadata` at the global level — and its real cost

`moduleMetadata` supplies the Angular module shape a story needs: `imports` (NgModules or standalone components), `declarations` (components referenced in templates), and `providers`. It's usually applied at the meta level for a single component's stories. But nothing stops you from putting it in `preview.ts`, so every story in the whole Storybook automatically gets, say, a shared `HttpClientModule`, a mock auth service, and a design-system module:

```ts
// .storybook/preview.ts
import { moduleMetadata } from '@storybook/angular';
import { SharedUiModule } from '../src/app/shared-ui.module';
import { MOCK_AUTH_PROVIDER } from '../src/testing/mock-auth';

export default {
  decorators: [
    moduleMetadata({
      imports: [SharedUiModule],
      providers: [MOCK_AUTH_PROVIDER],
    }),
  ],
};
```

This feels efficient the day you write it — no component author ever has to remember to import `SharedUiModule` again. But it creates **invisible coupling**. A story that renders *only* because of a global import is a story that lies about its own dependencies. Six months later someone deletes `SharedUiModule` from a component's real feature module (because the component migrated to standalone imports, say), the app breaks in production, but the Storybook story keeps rendering happily — because the global decorator is still quietly propping it up. The story file, read on its own, tells you nothing true about what the component actually needs to run.

The pragmatic rule: global `moduleMetadata` is fine for things that are *genuinely* global and *never* meaningfully vary — a design system's root theming module, for instance. It is a trap for anything that's really a per-component dependency (a specific service, a specific feature module) that you're only globalizing to save typing.

### Parameters vs. decorators vs. globals — three different jobs

These three get lumped together because they're all configured in similar-looking objects in `preview.ts` and `meta`, but they do fundamentally different jobs:

| | What it is | Who reads it | Changes at runtime? | Merges across levels? |
|---|---|---|---|---|
| **parameters** | Static configuration data for Storybook itself and addons | Storybook core + addons (e.g. `parameters.backgrounds`, `parameters.viewport`) | No — fixed per story/meta/preview | Yes, merged (deep-merged object, story wins on conflicts) |
| **decorators** | Functions that wrap the rendered story in extra markup/context | The render pipeline | No — the wrapping logic itself is static | Yes, composed (nested, not merged — see composition order above) |
| **globals** | User-switchable values representing ambient context (theme, locale, viewport) | Whatever decorator or addon chooses to read `context.globals` | **Yes** — changeable live from the toolbar or per-story | Overridden, not merged — closest scope wins |

A useful test: if changing the value should make the *toolbar* light up with a new selection, it's a **global**. If it configures how an addon behaves and never changes while you're looking at a story, it's a **parameter**. If it's a function that changes *what wraps* the story, it's a **decorator**.

### Registering a `globalTypes` toolbar control

`globalTypes` in `preview.ts` is how you tell Storybook "there is a piece of ambient state called `theme` (or `locale`), and I want a toolbar button for switching it":

```ts
// .storybook/preview.ts
import type { Preview } from '@storybook/angular';

const preview: Preview = {
  globalTypes: {
    theme: {
      description: 'Global theme for components',
      toolbar: {
        title: 'Theme',
        icon: 'paintbrush',
        items: [
          { value: 'light', title: 'Light' },
          { value: 'dark', title: 'Dark' },
        ],
        dynamicTitle: true,
      },
    },
    locale: {
      description: 'Locale for i18n',
      toolbar: {
        title: 'Locale',
        icon: 'globe',
        items: [
          { value: 'en', title: 'English' },
          { value: 'fr', title: 'Français' },
        ],
      },
    },
  },
  initialGlobals: {
    theme: 'light',
    locale: 'en',
  },
};

export default preview;
```

`initialGlobals` sets the starting value so your Storybook doesn't boot into an undefined-theme state. Registering the `globalTypes` entry alone does nothing visible to your components — it only builds the toolbar UI. The actual *effect* comes from a decorator that reads the current global and acts on it:

```ts
import { moduleMetadata } from '@storybook/angular';

const themeDecorator = (story, context) => {
  const theme = context.globals.theme;
  document.body.setAttribute('data-theme', theme);
  return story();
};
```

```mermaid
flowchart LR
    T["Toolbar switch<br/>(user flips 'theme')"] --> G["context.globals.theme"]
    G --> D["decorator reads globals"]
    D --> R["story re-renders<br/>with new theme applied"]
```
*A globalTypes toolbar control only becomes visible behavior once a decorator reads it.*

### Story globals (v9+) — pinning context per story without a bespoke wrapper

Before story globals existed, if you wanted *one specific story* to always render in dark mode regardless of the toolbar's current setting, you had to write a one-off decorator just for that story. Storybook 9 introduced **story globals**: a `globals` key you set directly on a story, which pins that story's ambient context (theme, viewport, locale) independent of whatever the toolbar is currently set to:

```ts
export const DarkModeShowcase: Story = {
  globals: {
    theme: 'dark',
  },
};
```

This story will always render themed dark in Storybook's UI, in docs, and in any snapshot tooling that respects globals — without you writing a decorator, and without disturbing the global toolbar state for every other story on the screen. It's the difference between "flip the house lights for the whole audience" and "put this one actor under their own dedicated dark spotlight regardless of the house lights."

### Viewports and backgrounds — core, not addons, in 9+/10.x

If you've read older tutorials, you'll see instructions to `npm install @storybook/addon-viewport` and `@storybook/addon-backgrounds`. As of the 9.x line, both **viewport** and **backgrounds** were folded into Storybook core — you don't install them as separate addons anymore. The import paths also moved: instead of importing from `@storybook/addon-viewport`, current code imports from **`storybook/viewport`**; similarly, actions moved to **`storybook/actions`** and highlight moved to **`storybook/highlight`**. This mirrors a broader pattern in the 9→10 line: `@storybook/addon-essentials` was dismantled, and pieces of it (actions, controls, interactions, viewport, backgrounds, measure, outline, toolbars, highlight) became built into the core package under new `storybook/*` import specifiers, while a few things (`@storybook/addon-a11y`, `@storybook/addon-docs`, `@storybook/addon-vitest`, `@storybook/addon-themes`) remain separate installs.

Practically, this means `parameters.viewport` and `parameters.backgrounds` work out of the box in a fresh 10.x Storybook with no extra `addons` entry in `main.ts` — but if you're reading a codebase's `main.ts` and see an `addons: ['@storybook/addon-viewport']` line, that's a signal the project predates this consolidation (see [L09](./L09-inheriting-and-upgrading-a-drifted-storybook.md) for what a drifted config like this costs you).

## The workflow (copy this)

1. **Decide the scope of what you're supplying.** Ask: does *every* story need this (preview level), does *this component's* stories need it (meta level), or does *one story* need a one-off tweak (story level)? Put the decorator at the narrowest level that's actually true.
2. **Pick the right Angular decorator for the job.**
   - Need Angular imports/declarations/providers scoped to the module system → `moduleMetadata`.
   - Need root/application-level providers (animations, HTTP client) → `applicationConfig` (see [L03](./L03-the-angular-renderer.md)).
   - Need visual/structural wrapping markup or a wrapper component → `componentWrapperDecorator`.
3. **If the context should be user-switchable, make it a global, not a hardcoded decorator value.** Register it in `globalTypes` with a `toolbar` block, set a sane `initialGlobals`, then write (or reuse) a decorator that reads `context.globals.<key>`.
4. **If one story needs to buck the global trend, use story `globals`, not a bespoke decorator.** Pin `globals: { theme: 'dark' }` directly on the story object.
5. **Before promoting anything to `preview.ts`, ask whether it's genuinely universal.** If it's a dependency only some components need, keep it at the meta level even though it's more typing — the alternative is a story that silently depends on global setup and lies about its own requirements.
6. **Sanity-check your `main.ts`/`preview.ts` import specifiers against the current core-vs-addon boundary.** `storybook/viewport`, `storybook/actions`, `storybook/highlight` are core; `@storybook/addon-a11y`, `@storybook/addon-docs`, `@storybook/addon-vitest`, `@storybook/addon-themes` still need explicit installs.

## Produce the artifact

A `preview.ts` that demonstrates all three decorator levels working together, a globalTypes toolbar, story-level globals, and a deliberately-flagged global `moduleMetadata` risk:

```ts
// .storybook/preview.ts
import type { Preview } from '@storybook/angular';
import { moduleMetadata } from '@storybook/angular';
import { SharedThemeModule } from '../src/app/shared-theme.module';

const themeDecorator = (story: any, context: any) => {
  document.body.setAttribute('data-theme', context.globals.theme ?? 'light');
  return story();
};

const preview: Preview = {
  parameters: {
    backgrounds: {
      options: {
        light: { name: 'light', value: '#ffffff' },
        dark: { name: 'dark', value: '#111111' },
      },
    },
  },
  globalTypes: {
    theme: {
      description: 'Global theme',
      toolbar: {
        title: 'Theme',
        icon: 'paintbrush',
        items: [
          { value: 'light', title: 'Light' },
          { value: 'dark', title: 'Dark' },
        ],
        dynamicTitle: true,
      },
    },
  },
  initialGlobals: {
    theme: 'light',
  },
  decorators: [
    themeDecorator,
    // NOTE: global moduleMetadata below is a deliberate convenience/coupling
    // tradeoff — every story in the project now silently depends on
    // SharedThemeModule. See "Pitfalls" for the TurboSnap consequence.
    moduleMetadata({ imports: [SharedThemeModule] }),
  ],
};

export default preview;
```

And a component file showing meta-level and story-level decorators layered on top of that preview:

```ts
// button.stories.ts
import { Meta, StoryObj, moduleMetadata, componentWrapperDecorator } from '@storybook/angular';
import { ButtonComponent } from './button.component';

const meta: Meta<ButtonComponent> = {
  component: ButtonComponent,
  decorators: [
    moduleMetadata({ imports: [] }), // meta-level: this component's own deps
  ],
};
export default meta;

type Story = StoryObj<ButtonComponent>;

export const Default: Story = {};

export const Padded: Story = {
  decorators: [
    componentWrapperDecorator((story) => `<div style="padding: 2em">${story}</div>`),
  ],
};

export const PinnedDark: Story = {
  globals: { theme: 'dark' }, // story global: ignores the toolbar
};
```

## Pitfalls

- **Confusing a global with a parameter.** `parameters.backgrounds` configures the backgrounds *addon's* static options (what colors appear in its menu); `globals.theme` is the ambient, user-switchable value your own decorator reads. Setting `parameters.theme` in the hope that it "just works" like a global does nothing — parameters aren't watched for change, they're read once as configuration.
- **Forgetting `<ng-content>` in a component-reference wrapper.** If you pass a component to `componentWrapperDecorator` and its template has no `<ng-content>`, the story silently renders nothing inside the wrapper — there's no error, just an empty frame.
- **Treating global `moduleMetadata` as free.** It isn't. Every story that only renders because of a preview-level import is a story lying about its real dependencies, and — critically for teams using Chromatic — **global decorators imported from barrel files in `preview.ts` over-invalidate TurboSnap's dependency graph**. TurboSnap decides which stories to re-snapshot by tracing which files a story's build actually imports; if `preview.ts` imports a barrel file (an `index.ts` that re-exports dozens of unrelated modules), *any* change anywhere in that barrel gets attributed to *every single story in the project*, because `preview.ts` sits at the root of every story's dependency tree. The result: an unrelated one-line change somewhere in a giant shared barrel silently forces a full rebuild across your entire Storybook instead of the handful of stories that actually changed. See [L10](./L10-storybook-as-a-governed-product.md) for the full cost model of this at the CI level.
- **Assuming decorator order doesn't matter.** It does — preview wraps meta wraps story. If your preview-level decorator sets `document.body`'s theme attribute and a story-level decorator also tries to set it, the story-level one runs closer to the component and "wins" visually, but both still execute — this can produce surprising flicker or duplicate side effects if either decorator has side effects beyond pure wrapping.
- **Story-level `globals` silently doing nothing if no decorator reads that key.** Pinning `globals: { theme: 'dark' }` on a story has zero visible effect unless *some* decorator (at any level) actually reads `context.globals.theme`. The global is just a value sitting in context until a decorator consumes it.
- **Reaching for the old addon packages out of habit.** Installing `@storybook/addon-viewport` in a 10.x project isn't just unnecessary, it's a sign the setup guide you're following is stale — viewport and backgrounds are core now, and the addon package registrations may not even resolve the way old tutorials expect.

## Terms used

- **Decorator** — a function that wraps a rendered story in additional markup, providers, or context. Composable across story, meta, and preview levels.
- **Parameter** — static configuration data consumed by Storybook core or an addon; does not change at runtime; merges across levels (story wins on conflict).
- **Global** — a runtime, user-switchable piece of ambient context (theme, locale, viewport) exposed via `context.globals` to any decorator or addon that chooses to read it.
- **`globalTypes`** — the `preview.ts` config that registers a global's toolbar UI (title, icon, selectable items).
- **`initialGlobals`** — sets the starting values for registered globals so Storybook doesn't boot in an undefined state.
- **Story globals** — a `globals` key set directly on an individual story (v9+), pinning that story's ambient context independent of the toolbar's current state.
- **`componentWrapperDecorator`** — Angular-specific decorator for wrapping a story in markup (template-callback form) or a wrapper component (component-reference form, which must contain `<ng-content>`).
- **`moduleMetadata`** — Angular decorator supplying `imports`, `declarations`, and `providers` at story, meta, or preview level.
- **Barrel file** — an `index.ts` (or similar) that re-exports many unrelated modules from one entry point; importing it pulls in the whole graph as a dependency, which is what makes it dangerous inside `preview.ts`.
- **TurboSnap** — Chromatic's optimization that traces the bundler dependency graph to snapshot only stories actually affected by a commit; a full rebuild is triggered when files imported by `preview.ts` change (see [L10](./L10-storybook-as-a-governed-product.md)).

## Going deeper

- [L03 — the Angular renderer specifically](./L03-the-angular-renderer.md) covers `applicationConfig` in depth, including how it merges providers across meta and per-story `render` functions.
- [L04 — args, controls, and designing the story API](./L04-args-controls-and-story-api.md) is the companion lesson on the piece of story configuration that *isn't* covered here — the props/inputs a story author controls directly, as opposed to the ambient context this lesson covers.
- [L09 — inheriting and upgrading a drifted Storybook](./L09-inheriting-and-upgrading-a-drifted-storybook.md) walks through recognizing stale addon installs (like a separately-installed viewport/backgrounds addon) as a drift signal.
- [L10 — running Storybook as a governed product](./L10-storybook-as-a-governed-product.md) follows the TurboSnap over-invalidation tripwire planted in this lesson all the way through to its CI cost.

## Check yourself

<details>
<summary>Try to answer before expanding</summary>

1. You have a decorator in `preview.ts`, another in a story file's `meta`, and a third on one specific story. In what order do they wrap around the rendered component — which is outermost?
2. What's the structural requirement on a component you pass to `componentWrapperDecorator` in its component-reference form?
3. Why is a global `moduleMetadata` in `preview.ts` risky, beyond just "it's less explicit"? Name the specific downstream tooling consequence.
4. A story renders in dark theme regardless of what the toolbar is set to, and there's no custom decorator in the story file. What v9+ feature is most likely responsible?
5. True or false: `parameters.viewport` requires installing `@storybook/addon-viewport` in a Storybook 10.x project.
6. What's the actual test for distinguishing a "global" from a "parameter" when you're staring at a `preview.ts` you didn't write?

**Answers:**
1. Preview-level is outermost, then meta-level, then story-level closest to the component.
2. Its template must contain `<ng-content>`, which is where Storybook projects the rendered story.
3. It creates invisible coupling (a story renders only because of hidden global setup), and specifically it over-invalidates TurboSnap's dependency graph if the global decorator imports from a barrel file — any change anywhere in that barrel forces a full rebuild across every story, since `preview.ts` sits in every story's dependency tree.
4. Story globals (`globals: { theme: 'dark' }` set directly on the story object).
5. False — viewport (and backgrounds) are core in 9+/10.x; the addon package isn't needed.
6. If changing the value would light up a toolbar selector and can change live without touching code, it's a global. If it's static configuration read once by Storybook/an addon and never flips at runtime, it's a parameter.

</details>

## TL;DR

Decorators wrap a story's rendering at three composable levels (preview → meta → story, outermost to innermost); Angular's `componentWrapperDecorator` does this with either a template-string callback or a wrapper component that must contain `<ng-content>`. Parameters are static config for Storybook/addons, decorators are wrapping behavior, and globals are runtime-switchable ambient context read by decorators — three different jobs that look similar in `preview.ts` but aren't interchangeable. `globalTypes` + `initialGlobals` build a toolbar control; story-level `globals` (v9+) let one story pin its own context without a bespoke decorator. Viewports and backgrounds are core in 9+/10.x, not separate addon installs, with import paths moved to `storybook/viewport` etc. And a global `moduleMetadata` in `preview.ts`, especially one importing from a barrel file, buys convenience today at the cost of invisible coupling now and forced full TurboSnap rebuilds later.
