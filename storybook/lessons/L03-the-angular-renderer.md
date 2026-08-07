# The Angular renderer specifically

> The rung where React examples stop working: two Angular packages, Angular-flavored typing, `moduleMetadata` vs `applicationConfig`, standalone components, and an honest treatment of signal inputs.

**Tier:** Novice  |  **Lesson handle:** angular-renderer

## Intuition

Every Storybook lesson up to this one has quietly been written for React, because React is the renderer where the docs, the blog posts, and the copy-pasted Stack Overflow answers all agree with each other. The moment you point Storybook at an Angular project, that agreement disappears. The generics look different. The decorators that wire up dependency injection have no React equivalent at all, because React doesn't have dependency injection. And the one feature every Angular team asks about first — do signal inputs show up in Controls — doesn't have a confident answer you can print in a lesson and trust in six months.

Think of Angular's relationship to Storybook like plugging a European appliance into a US outlet. The socket (Storybook's core: stories, args, controls, decorators) is the same shape everywhere. But the *adapter* — the renderer package that translates "here's a component and some data" into "here's a rendered DOM node" — has to speak Angular's language: modules, providers, injectors, standalone components, dependency injection trees. `@storybook/angular` (and its newer sibling `@storybook/angular-vite`) is that adapter. This lesson is about learning to read the adapter's plug shape before you try to force a React example into it.

## What's actually happening

### There are two packages now, and that's the fact most likely to bite you

If you've only ever worked in one Angular-on-Storybook codebase, you may not know this split exists. As of the current release line (10.5.5 across the board), there are two separate npm packages that do the job of "render Angular components inside Storybook":

- **`@storybook/angular`** — the long-standing package. It builds your Storybook with **Webpack 5**. This is the one most existing Angular + Storybook projects were set up with, going back years.
- **`@storybook/angular-vite`** — the newer package. It runs its transform pipeline through the **AnalogJS Vite plugin**, giving you Vite's build speed instead of Webpack's.

Both are versioned in lockstep with the rest of Storybook (both sit at 10.5.5 right now, because all first-party framework packages ship together). Neither is a "beta" or a "next" package — they're two supported, parallel choices, the same way `@storybook/react-webpack5` and `@storybook/react-vite` are two supported choices for React.

**How to tell which one a repo uses:** open `.storybook/main.ts` and read the `framework.name` field.

```ts
// .storybook/main.ts
import type { StorybookConfig } from '@storybook/angular';

const config: StorybookConfig = {
  framework: {
    name: '@storybook/angular', // <- this string is the tell
    options: {},
  },
  stories: ['../src/**/*.stories.@(ts|mdx)'],
};
export default config;
```

If that string reads `'@storybook/angular-vite'` instead, you're on the Vite pipeline. This one line is more reliable than guessing from `package.json` alone, because `package.json` might have leftover devDependencies from a migration that didn't finish.

### Which one should a given project be on?

The official Angular framework docs state a version range for the Webpack package: `@storybook/angular` documents support for **Angular >=18.0 <23.0**, running on Webpack 5. For projects on **Angular >=21** that want faster builds and access to the Vitest addon, the docs recommend migrating to `@storybook/angular-vite`.

Notice the careful wording there, and mine it deliberately: the docs *recommend* the Vite package for newer Angular versions wanting speed — they do not say the Webpack package is deprecated, and npm's registry carries no deprecation flag on either package. If you go looking for a blog post or a GitHub issue that says "`@storybook/angular` is dead, migrate now," you're reading someone's opinion, not the documented status. A perfectly healthy, currently-supported Angular 19 project on `@storybook/angular` is not living on borrowed time. It's just not the pick you'd make today if you were starting fresh on Angular 21+.

> **Common misconception:** "`@storybook/angular` is deprecated, everyone needs to move to `-vite`." Not documented. What *is* documented is a recommendation for newer Angular versions chasing build speed and Vitest-addon support. Don't repeat the deprecation claim in a PR review or a migration doc — it isn't backed by the package registry or the framework docs.

### Typing a story: the generic goes over the component, not over `meta`

If you came up through React CSF3, you learned the `satisfies Meta<typeof Component>` idiom, with `StoryObj<typeof meta>` pulling its type from the meta object itself. Angular examples in the official docs consistently use a different, older-style annotation: the generic is written directly over the **component class**.

```ts
import { Meta, StoryObj } from '@storybook/angular';
import { YourComponent } from './your.component';

const meta: Meta<YourComponent> = {
  component: YourComponent,
};
export default meta;

type Story = StoryObj<YourComponent>;

export const Base: Story = {};
```

Compare that mentally to the React shape you already know:

```ts
// React idiom — NOT the Angular convention
const meta = { component: YourComponent } satisfies Meta<typeof YourComponent>;
type Story = StoryObj<typeof meta>;
```

Both forms exist in Storybook's type system and both are legal TypeScript. The distinction to internalize is which one is *idiomatic per renderer*. If you paste a `StoryObj<typeof meta>` line into an Angular story file out of habit, it will very likely still compile — but it won't match the pattern every other Angular story in the codebase uses, and it signals "this person learned Storybook on React and hasn't adjusted yet." Match the surrounding file's convention.

### `moduleMetadata` — the workhorse decorator, and the standalone rule

Angular components rarely exist in isolation. They need directives imported, other components declared for their templates to reference, and services provided through dependency injection. `moduleMetadata` is the decorator that hands Storybook an approximation of an `NgModule` to satisfy those needs, and you'll reach for it constantly.

It takes the same three keys a real `@NgModule` decorator would:

```ts
import { Meta, moduleMetadata, StoryObj } from '@storybook/angular';
import { YourComponent } from './your.component';
import { SharedModule } from '../shared/shared.module';
import { IconComponent } from '../icon/icon.component'; // standalone

const meta: Meta<YourComponent> = {
  component: YourComponent,
  decorators: [
    moduleMetadata({
      imports: [SharedModule, IconComponent],
      declarations: [],
      providers: [],
    }),
  ],
};
export default meta;
```

The rule that trips people up, stated flatly because it's easy to get backwards: **standalone components go in `imports`, not `declarations`.** `declarations` is for the classic NgModule-style components that need to be declared before Angular's compiler will recognize them in a template. Standalone components already carry their own dependency graph — you *import* them the same way you'd import a module. Put a standalone component in `declarations` and you'll get a compiler error telling you standalone components can't be declared, which is Angular's own compiler protecting you from the mistake — but better to know the rule up front than to decode that error message under deadline.

`moduleMetadata` isn't scoped to just the meta object. You can apply it three ways:

- **At meta level** — applies to every story in the file (the example above).
- **At story level** — one specific story needs an extra provider or import the rest don't.
- **Globally in `preview.ts`** — every story in the whole Storybook instance gets it, useful for something like a shared design-system module every component depends on.

```ts
// preview.ts — global moduleMetadata
import { moduleMetadata } from '@storybook/angular';
import { DesignSystemModule } from '../src/app/design-system.module';

export const decorators = [
  moduleMetadata({ imports: [DesignSystemModule] }),
];
```

### `applicationConfig` — for the providers that must live at the application root

`moduleMetadata`'s `providers` key registers services at whatever injector level Storybook's synthetic module sits at. That's fine for most services. But some Angular APIs are written as **application-root providers** — the "provide-style" functions like `provideAnimationsAsync()`, `provideHttpClient()`, and `importProvidersFrom(SomeModule)` — and they need to be registered at the *application* root, not a feature module's root, or they silently don't take effect.

The motivating symptom, almost verbatim from real bug reports: you drop an Angular Material component into a story, the component renders, but every animation — a mat-expansion-panel that should slide open, a mat-menu that should fade in — just snaps instantly or does nothing. The component isn't broken. The animations provider isn't wired up at the right injector level. That's the tell that you reached for `moduleMetadata` when you needed `applicationConfig`.

```ts
import { type Meta, type StoryObj, applicationConfig } from '@storybook/angular-vite';
import { provideAnimationsAsync } from '@angular/platform-browser/animations/async';
import { ChipsModule } from './chips.module';

const meta: Meta<ChipsModule> = {
  component: ChipsModule,
  decorators: [
    applicationConfig({
      providers: [provideAnimationsAsync()],
    }),
  ],
};
export default meta;
```

`importProvidersFrom(SomeModule)` is your bridge when a dependency still ships a classic NgModule instead of provide-style functions — it lets you fold that module's providers into the application config without rewriting the dependency.

### Per-story merge behavior — this is the subtle part

You can apply `applicationConfig` again at the individual story level, inside a `render` function, and — this is the behavior worth committing to memory because it's easy to assume the opposite — the story-level providers **merge** with the meta-level ones. They don't replace them.

```ts
export const WithCustomApplicationProvider: Story = {
  render: () => ({
    applicationConfig: {
      providers: [
        // whatever this story needs specifically
        // — added alongside provideAnimationsAsync() from meta, not instead of it
      ],
    },
  }),
};
```

Concretely: if `meta` gives every story in the file `provideAnimationsAsync()`, and one story's `render` adds `provideHttpClient()` for a story that happens to make an HTTP call, that one story ends up with *both* providers active. You don't need to re-list `provideAnimationsAsync()` in the story to keep it. This mirrors how `moduleMetadata` composes across meta/story/global levels — Angular's Storybook decorators are additive by design, not last-writer-wins.

```mermaid
flowchart TD
    G["preview.ts<br/>global moduleMetadata"] --> M["meta<br/>applicationConfig + moduleMetadata"]
    M --> S["individual story<br/>render → applicationConfig"]
    S --> R["what actually renders:<br/>global ∪ meta ∪ story providers"]
```
*Angular decorator config accumulates across levels — it doesn't overwrite as you go deeper.*

### Running it

With `@storybook/angular`, Storybook isn't invoked as a bare CLI binary the way it often is in a React project — it's wired in as **Angular CLI builders**, so you run it the way you'd run any other Angular CLI target:

```bash
ng run <project>:storybook          # dev server
ng run <project>:build-storybook    # static build
```

To scaffold a new setup, the entry point is the same generic command every renderer uses:

```bash
npm create storybook@latest
```

The initializer detects you're in an Angular workspace and wires the builders into `angular.json` for you.

### Docs and Controls inference: Compodoc, not react-docgen

React's Controls addon infers prop tables by statically analyzing your component with `react-docgen`. Angular has no equivalent built into the renderer core — instead, the Angular framework doc leans on **Compodoc**, a separate static-analysis tool that reads your `@Input()`/`@Output()` declarations and their JSDoc comments to build the prop table Controls displays.

```json
// angular.json — storybook builder options
{
  "compodoc": true,
  "compodocArgs": ["-e", "json", "-d", "."]
}
```

Without Compodoc wired in, argType inference is thin — you'll see controls, but they won't have the type-aware editor widgets (a boolean toggle, a string field, a select of enum values) that React devs take for granted. When inference comes up short, you author `argTypes` by hand on the story or meta:

```ts
const meta: Meta<YourComponent> = {
  component: YourComponent,
  argTypes: {
    variant: {
      control: 'select',
      options: ['primary', 'secondary', 'ghost'],
    },
  },
};
```

### Signal inputs: an honest, unresolved spot

Modern Angular has moved toward signal-based reactive primitives — `input()`, `model()`, `output()` — replacing the decorator-based `@Input()`/`@Output()` for a lot of new code. They exist, they're used in real Angular 17+ codebases, and Storybook renders components that use them without complaint.

What this lesson will **not** tell you is that Controls automatically understands them. That claim shows up in forum threads and older GitHub discussions, and it is not something this guide can verify against a current, dated Storybook doc page for the 10.x line. What's actually documented reliably is the mechanism Controls depends on — Compodoc's static analysis — and Compodoc's ability to extract type information specifically from signal-based inputs is the part in question.

The honest instruction: **test it in your own installed version before you promise a teammate it "just works."** Open a component that uses `input()` or `model()`, drop it into a story, and look at whether the Controls panel gives you a properly-typed editor or a bare string field. If it's a bare string field — or nothing at all — fall back to hand-authored `argTypes`, the same way you would for any component Compodoc can't fully introspect:

```ts
// If Controls doesn't pick up a signal input cleanly, author it explicitly
const meta: Meta<YourComponent> = {
  component: YourComponent,
  argTypes: {
    label: { control: 'text' },       // backing a label = input<string>('')
    disabled: { control: 'boolean' }, // backing a disabled = input(false)
  },
};
```

This isn't a workaround you should feel bad about reaching for — it's the same fallback React developers use for any prop `react-docgen` can't infer cleanly (a prop typed as a complex union, say). Treat "author the argTypes by hand" as a normal tool in the kit, not a sign that something's broken.

### One more package-split consequence: your imports move with your framework choice

Because `@storybook/angular` and `@storybook/angular-vite` are two separate npm packages, the same symbols — `Meta`, `StoryObj`, `moduleMetadata`, `applicationConfig` — are exported from *whichever one you actually installed*. A story file copy-pasted from a Webpack-based project into a Vite-based one (or vice versa) will have the right shapes but the wrong import specifier, and TypeScript will tell you the module doesn't exist rather than silently working.

```ts
// If your project uses @storybook/angular (Webpack):
import { Meta, StoryObj, moduleMetadata, applicationConfig } from '@storybook/angular';

// If your project uses @storybook/angular-vite:
import { Meta, StoryObj, moduleMetadata, applicationConfig } from '@storybook/angular-vite';
```

Check `framework.name` in `main.ts` first (as covered above), and that tells you which import specifier every story file in the repo should be using.

## The workflow (copy this)

1. Open `.storybook/main.ts` and read `framework.name` to find out which of the two packages you're on. Use the matching import specifier everywhere.
2. Type the story with `Meta<YourComponent>` / `StoryObj<YourComponent>` — generic over the component class, not over `typeof meta`.
3. Reach for `moduleMetadata({ imports, declarations, providers })` for ordinary DI needs. Standalone components go in `imports`. Classic declared components go in `declarations`.
4. If a component silently loses animations, or otherwise looks like it's missing an application-root-level provider, switch to `applicationConfig({ providers: [...] })` with the provide-style function (`provideAnimationsAsync()`, `provideHttpClient()`, `importProvidersFrom(...)`).
5. If a story needs its own extra application-level provider beyond what `meta` already supplies, return an `applicationConfig` key from that story's `render` — remember it merges with meta's providers, it doesn't replace them.
6. Enable Compodoc in `angular.json` (`compodoc: true`) so Controls has something real to infer from. Hand-author `argTypes` for anything it can't reach — including, as of today, possibly your signal inputs.
7. Run it via the Angular CLI builders: `ng run <project>:storybook` to develop, `ng run <project>:build-storybook` to build for CI/Chromatic.

## Produce the artifact

Take one real standalone Angular component from your app that has at least one `@Input()` and, if you have one, one signal `input()`. Write its story file:

```ts
import { Meta, moduleMetadata, StoryObj } from '@storybook/angular';
import { UserCardComponent } from './user-card.component';
import { AvatarComponent } from '../avatar/avatar.component'; // standalone

const meta: Meta<UserCardComponent> = {
  component: UserCardComponent,
  decorators: [
    moduleMetadata({
      imports: [AvatarComponent], // standalone → imports, not declarations
    }),
  ],
};
export default meta;

type Story = StoryObj<UserCardComponent>;

export const Default: Story = {
  args: { name: 'Ada Lovelace', role: 'Engineer' },
};
```

Then: open the Controls panel for it. If any input renders as a bare text field when you expected a richer control, note whether that input is a classic `@Input()` or a signal `input()`. That single observation — which kind of input Compodoc handled cleanly and which it didn't in *your* installed version — is more useful to your team than anything a guide can assert in the abstract.

## Pitfalls

- **Putting a standalone component in `declarations`.** Angular's compiler will reject it. The fix is always `imports`.
- **Reaching for `moduleMetadata`'s `providers` when you needed `applicationConfig`.** The tell is a component that renders correctly but is missing behavior that depends on an application-root service — animations are the classic case.
- **Assuming a story-level `applicationConfig` replaces the meta-level one.** It merges. If you're debugging "why do I have two of this provider," that's why — and it's expected, not a bug.
- **Copy-pasting a story file between a `@storybook/angular` project and a `@storybook/angular-vite` project without changing the import specifier.** Same symbol names, different package.
- **Declaring signal inputs "just work" in Controls in a doc, PR description, or onboarding note.** Say instead: "test this in the installed version; fall back to hand-authored `argTypes` if Compodoc doesn't pick it up cleanly."
- **Calling `@storybook/angular` deprecated.** It isn't, per npm's registry or the framework docs. It's simply not the recommended pick for new Angular 21+ projects chasing Vite speed.
- **Typing an Angular story the React way** (`StoryObj<typeof meta>`) purely out of habit. It may compile, but it's off the documented Angular convention and inconsistent with the rest of the file.

## Terms used

- **`@storybook/angular`** — the Webpack-5-based Angular renderer package; documented for Angular >=18.0 <23.0.
- **`@storybook/angular-vite`** — the Vite-based Angular renderer package, running its transform pipeline through the AnalogJS Vite plugin; recommended for Angular >=21 projects wanting faster builds and Vitest-addon support.
- **`framework.name`** — the field in `.storybook/main.ts` that names which framework/renderer package is wired up; the fastest way to identify which of the two Angular packages a repo uses.
- **`moduleMetadata`** — decorator supplying `imports`, `declarations`, and `providers` to approximate an `NgModule` around a story's component; usable at meta, story, or global (`preview.ts`) level.
- **standalone component** — an Angular component that declares its own dependencies and doesn't need to be registered in an `NgModule`'s `declarations`; goes in `moduleMetadata`'s `imports`, not `declarations`.
- **`applicationConfig`** — decorator supplying application-root-level providers via provide-style functions (`provideAnimationsAsync()`, `provideHttpClient()`, `importProvidersFrom(...)`); merges across meta and per-story `render` levels rather than overriding.
- **Compodoc** — the static-analysis tool Angular's Controls/docs inference depends on, reading `@Input()`/`@Output()` and JSDoc to build prop tables; enabled via `compodoc: true` in `angular.json`.
- **signal inputs** — Angular's `input()`, `model()`, `output()` reactive primitives; current Controls-inference behavior for them in this release line is not verified — test locally, fall back to hand-authored `argTypes` if needed.
- **Angular CLI builders** — how `@storybook/angular` is invoked: `ng run <project>:storybook` and `ng run <project>:build-storybook`, rather than a bare Storybook CLI binary.

## Going deeper

- The CSF3 fundamentals this lesson assumes are covered on the previous rung: [your first story and CSF3](./L02-first-story-and-csf3.md).
- Args and how Controls turns them into an editable panel — the mechanism Compodoc feeds into — is covered in [args, controls, and designing the story API](./L04-args-controls-and-story-api.md).
- Decorators in general (of which `moduleMetadata` and `applicationConfig` are Angular-specific examples) get the full cross-renderer treatment in [decorators, parameters, and global context](./L05-decorators-parameters-and-globals.md).
- If your Angular workspace is years old and still assumes a pre-9.0 setup, the migration realities are in [inheriting and upgrading a drifted Storybook](./L09-inheriting-and-upgrading-a-drifted-storybook.md).
- TypeScript generics and annotation conventions in general (the `Meta<X>` vs `Meta<typeof x>` distinction) are covered in the sibling [typescript](../../typescript/_index.md) guide.

## Check yourself

<details>
<summary>Try to answer before expanding</summary>

1. Name the two `@storybook/angular*` packages and the build tool each is based on. How do you tell which one a given repo uses without asking anyone?
2. A component using `provideAnimationsAsync()` renders in a story but its animations don't play. Which decorator is missing, and why doesn't `moduleMetadata`'s `providers` key fix it?
3. You have a standalone component you need available in a story's template. Does it go in `moduleMetadata`'s `imports` or `declarations`? What happens if you get it backwards?
4. Meta-level `applicationConfig` supplies `provideAnimationsAsync()`. One story's `render` returns its own `applicationConfig` with `provideHttpClient()`. Does that story end up with one provider or two?
5. What tool does Angular's Controls/docs inference depend on, and what config do you set in `angular.json` to turn it on?
6. True or false, and why: "Signal inputs (`input()`, `model()`, `output()`) are guaranteed to render correctly in the Controls panel in the current Storybook release." What should you do instead of trusting that claim?
7. Is `@storybook/angular` deprecated? What's the actual documented recommendation for Angular >=21 projects?

</details>

## TL;DR

Angular Storybook comes in two flavors — `@storybook/angular` (Webpack 5, documented for Angular >=18.0 <23.0) and `@storybook/angular-vite` (Vite via AnalogJS, recommended for Angular >=21 chasing speed) — and `framework.name` in `main.ts` tells you which one you're reading. Type stories as `Meta<Component>` / `StoryObj<Component>`, not the React-style `typeof meta` form. Use `moduleMetadata({ imports, declarations, providers })` for ordinary DI, remembering standalone components go in `imports` never `declarations`; reach for `applicationConfig({ providers: [...] })` when a component needs application-root providers like `provideAnimationsAsync()` — the classic symptom is animations that just don't play. Story-level `applicationConfig` merges with meta-level, it doesn't replace it. Run it through Angular CLI builders (`ng run <project>:storybook`). Controls inference runs on Compodoc, not react-docgen, so enable `compodoc: true` in `angular.json` — and for signal inputs (`input()`/`model()`/`output()`), don't promise they "just work" in Controls; verify in your installed version and hand-author `argTypes` as a fallback. Import specifiers for `Meta`, `StoryObj`, `moduleMetadata`, and `applicationConfig` differ by which of the two packages you installed.
