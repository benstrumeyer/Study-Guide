# Your first story and CSF3

> Component Story Format 3 end to end — default-exported meta, named `StoryObj` exports, args, argTypes, parameters, and the autodocs tag.

**Tier:** Beginner  |  **Lesson handle:** first-story-csf3

## Intuition

Think of a story file the way a restaurant thinks of a dish's **plating photo**. The dish itself (your component) already exists in the kitchen — it takes ingredients (props/inputs), it can be made mild or spicy (variants), and the chef has notes about how it should be described on the menu. A story file is the photographer's contact sheet for that dish: one default "info card" describing which dish this is and how to photograph it in general (that's `meta`), followed by a series of individually labeled photos — "the mild version," "the spicy version," "the vegan version" (those are your named exports, each a `StoryObj`).

CSF3 — Component Story Format 3 — is just the current grammar for writing that contact sheet in plain TypeScript/JavaScript, using nothing more exotic than a default export and some named exports. No special Storybook DSL to memorize, no proprietary story-description mini-language. If you can write an object literal, you can write a story.

The reason this lesson exists on its own rung is that everything later in this guide — controls, decorators, docs, interaction tests — hangs off the skeleton you're about to learn here. Get this shape into your fingers now and the rest of the guide is additive, not a rewrite.

## What's actually happening

A CSF3 file has exactly two moving parts.

**1. The default export — `meta`.** This is the info card for the whole file. At minimum it names `component` (the actual component class/function you're documenting). It commonly also sets `title` (where this file's stories land in the sidebar), `tags`, `parameters`, `argTypes`, and `args`. Everything you put on `meta` is a *default* that every story in the file inherits unless a story overrides it.

**2. Named exports typed as `StoryObj`.** Each named export is one story — one concrete rendering of the component. A story is just an object: `args` to feed the component, maybe a `render` function if you need a custom template, maybe its own `parameters`. The *export identifier itself* — the JS name after `export const` — is what Storybook uses to derive the story's displayed name (converted from something like `PrimaryButton` to "Primary Button"). You can override the displayed name explicitly, but if you don't, the identifier is the name. This matters because it means renaming a story in the sidebar is a code rename, not a separate "title" field you have to remember to update.

Here's a complete, minimal CSF3 file:

```ts
// Button.stories.ts
import type { Meta, StoryObj } from '@storybook/your-framework';
import { Button } from './Button';

const meta = {
  component: Button,
  title: 'Components/Button',
  args: {
    label: 'Click me',
  },
} satisfies Meta<typeof Button>;

export default meta;
type Story = StoryObj<typeof meta>;

export const Primary: Story = {
  args: {
    primary: true,
  },
};

export const Secondary: Story = {
  args: {
    primary: false,
    label: 'Secondary label',
  },
};
```

Walk through what's inherited versus overridden here. `meta.args.label` is `'Click me'`. The `Primary` story doesn't mention `label` at all — it inherits `'Click me'` and adds `primary: true` on top. The `Secondary` story *does* mention `label`, so its own value wins for that story only. Args merge at the key level, per story, on top of whatever `meta` declared. This inheritance-with-override is the single most useful mental model in this whole lesson: think of `meta.args` as the component's "factory defaults" and each story's `args` as a diff against those defaults.

> **Common misconception:** People assume `title` on `meta` is just a label, cosmetic. It isn't — `title` controls where the file's stories are *filed* in the sidebar tree (`'Components/Button'` produces a `Components` folder containing `Button`). Leave it off and Storybook infers a title from the file path instead. Meanwhile the *story* name (each individual photo in the contact sheet) comes from the export identifier, not from `title` — two different jobs, easy to conflate.

### The three metadata channels, and why they're not interchangeable

CSF3's `meta` (and each story) can carry three sibling fields that all sound like "settings" but do genuinely different jobs. Confusing them is the most common early mistake, so pin down the boundary hard:

- **`args`** — the actual *input values* fed to the component for this story. This is data: `{ label: 'Click me', primary: true }`. If you deleted `argTypes` and `parameters` entirely, `args` alone would still be enough to render every variant of your component.
- **`argTypes`** — *metadata describing* each entry in `args`: what type is it, what control widget should the Controls addon show (a checkbox? a color swatch? a select dropdown?), what's the doc description, is it required. `argTypes` never renders anything by itself — it exists to make the Controls panel and generated docs table useful and correct.
- **`parameters`** — configuration for *Storybook itself and its addons*, unrelated to the component's own inputs. Layout options, backgrounds, viewport presets, a11y config, docs config — all `parameters`. Nothing in `parameters` is ever passed to your component as a prop.

A concrete side-by-side:

```ts
const meta = {
  component: Button,
  args: {
    label: 'Click me',       // args: an actual input the Button receives
  },
  argTypes: {
    label: {                  // argTypes: describes/controls that input
      control: 'text',
      description: 'The button\'s visible text',
    },
    primary: {
      control: 'boolean',
    },
  },
  parameters: {
    layout: 'centered',        // parameters: tells Storybook's UI how to frame the story
  },
} satisfies Meta<typeof Button>;
```

If you only remember one sentence from this section: **args is the data, argTypes describes the data, parameters configures the tool.**

```mermaid
flowchart LR
    subgraph meta["meta (default export)"]
        A["args<br/>(component inputs)"]
        AT["argTypes<br/>(control/description config)"]
        P["parameters<br/>(Storybook/addon config)"]
    end
    subgraph story["named export: StoryObj"]
        SA["args (override)"]
    end
    A -- "inherited, then merged per-key" --> SA
    SA --> Render["rendered component instance"]
    AT -. "shapes Controls panel, not the render itself" .-> Render
    P -. "shapes surrounding chrome, not the component" .-> Render
```
*Args flow into the render; argTypes and parameters shape the surrounding tooling instead.*

### The two config files this whole guide keeps returning to

Every lesson after this one assumes you know where global configuration lives. There are two files, and they answer two different questions.

**`.storybook/main.ts`** answers "how does Storybook find and build my stories?"

```ts
// .storybook/main.ts
import type { StorybookConfig } from '@storybook/your-framework';

const config: StorybookConfig = {
  stories: ['../src/**/*.stories.@(ts|tsx)'],
  addons: ['@storybook/addon-docs'],
  framework: {
    name: '@storybook/your-framework',
    options: {},
  },
};

export default config;
```

- `stories`: glob(s) telling Storybook which files to treat as story files.
- `addons`: which addon packages to load.
- `framework`: the `{ name, options }` pair identifying which renderer/builder combination you're using and any options it needs.

**`.storybook/preview.ts`** answers "how should every story be rendered and decorated by default, globally?"

```ts
// .storybook/preview.ts
import type { Preview } from '@storybook/your-framework';

const preview: Preview = {
  parameters: {
    controls: { expanded: true },
  },
  decorators: [],
  globalTypes: {},
  initialGlobals: {},
  tags: [],
};

export default preview;
```

- `parameters`: project-wide addon/UI configuration, inherited by every story (same *kind* of thing as story-level `parameters`, just at the top of the inheritance chain).
- `decorators`: wrapper functions applied around every story (covered in depth in L05).
- `globalTypes` / `initialGlobals`: define global, cross-component context like a theme or locale toggle and its starting value (also L05).
- `tags`: project-wide tags, most commonly used to turn on autodocs everywhere at once.

You will see `main.ts` and `preview.ts` referenced again and again through this guide — `main.ts` is where you install and wire addons, `preview.ts` is where you set anything that should apply to *every* story without repeating yourself in every file.

### Turning on generated docs — the autodocs tag

Add `tags: ['autodocs']` to a `meta` object and Storybook will generate a documentation page for that component automatically, built from `meta`, your `argTypes`, and each story:

```ts
const meta = {
  component: Button,
  tags: ['autodocs'],
} satisfies Meta<typeof Button>;
```

You can also set it once in `preview.ts` under the top-level `tags` array to turn autodocs on for every component project-wide, and opt individual components back out with `tags: ['!autodocs']` on their own `meta`.

Here's the trap: **as of Storybook 9+, docs are no longer bundled by default.** In the old world, `@storybook/addon-essentials` quietly included a docs addon along with several others, so `tags: ['autodocs']` "just worked" out of the box. That essentials package has since been dismantled into its constituent pieces, and docs is one of the pieces that now has to be installed on its own:

```
npx storybook add @storybook/addon-docs
```

If you add the `autodocs` tag and see nothing — no docs page, no error, just silence — this is the first thing to check: is `@storybook/addon-docs` actually installed and listed in `main.ts`'s `addons`? L06 goes deep on what the generated docs page actually contains and how to hand-author MDX on top of it; for now, just remember the tag is necessary but, since the essentials breakup, no longer sufficient by itself.

### The typing idiom you'll see forked — flagged, not taught, here

If you go looking at CSF3 examples online, the overwhelming majority use this shape:

```ts
const meta = {
  component: Button,
} satisfies Meta<typeof Button>;

export default meta;
type Story = StoryObj<typeof meta>;
```

That `satisfies Meta<typeof Component>` plus `StoryObj<typeof meta>` pairing is the **React-flavored** idiom — it leans on inferring the meta's shape and deriving the story type from it. It is extremely common in tutorials because most Storybook tutorials are written against React.

Angular does not follow this idiom. Angular typing annotates the generic directly over the **component class** instead — `Meta<YourComponent>` and `StoryObj<YourComponent>` — and doesn't lean on `satisfies` + `typeof meta` inference the same way. You'll see both forms floating around blog posts and you now know why they disagree: it's a renderer difference, not one of them being outdated. L03 covers the Angular form in full, with the reasoning behind it and the full set of Angular-specific decorators you'll need alongside it.

### CSF Factories — the next generation, named honestly

You may also encounter references to `defineMain` and `definePreview` — functions instead of plain object exports — sometimes called "**CSF Factories**" and sometimes "**CSF Next**." This is the actual next-generation authoring API Storybook is building, not a rumor and not a typo for something else.

Be precise about its status as of Storybook 10.0: it is at **Preview** status, and it is **React-first** — other renderers, Angular included, are expected to gain support later in the 10.x line, but that is a promise about the future, not a description of what ships today. Treat CSF3 — the `meta`/`StoryObj` shape this whole lesson just taught — as the **canonical, stable way to write stories** for the foreseeable future, especially on Angular.

One naming point worth being exact about because it trips people up in conversation: there is no product called "**CSF 4**." The versioned-sounding name is coincidental to how people talk about it informally — the official name of the next generation is CSF Factories (CSF Next), not a numbered CSF4 release.

## The workflow (copy this)

1. Create `Component.stories.ts` next to (or near) `Component.ts`.
2. Import `Meta` and `StoryObj` from your framework's Storybook package, and the component itself.
3. Write the default-exported `meta` object: `component` at minimum, plus `title`, `tags`, and any shared `args`/`argTypes`/`parameters` every story should inherit.
4. Derive your `Story` type from `meta` (React-style) or annotate it over the component class (Angular-style — see L03).
5. Add one named export per variant you want documented. Give each a real, meaningful identifier — that identifier *is* the sidebar name.
6. Only set `args` that differ from `meta`'s defaults in each story; let the rest inherit.
7. Add `tags: ['autodocs']` on `meta` once you want a docs page for this component, and confirm `@storybook/addon-docs` is installed and registered in `main.ts`.
8. Run Storybook and confirm: the component appears at the sidebar path you expected (`title`), each story is labeled with its export identifier, and Controls shows the args you set.

## Produce the artifact

Write (or adapt) a two-story CSF3 file for one real component in your project, then verify all three checkpoints:

```ts
// Card.stories.ts
import type { Meta, StoryObj } from '@storybook/your-framework';
import { Card } from './Card';

const meta = {
  component: Card,
  title: 'Components/Card',
  tags: ['autodocs'],
  args: {
    title: 'Default title',
    elevated: false,
  },
  argTypes: {
    elevated: { control: 'boolean', description: 'Adds a drop shadow' },
  },
  parameters: {
    layout: 'padded',
  },
} satisfies Meta<typeof Card>;

export default meta;
type Story = StoryObj<typeof meta>;

export const Flat: Story = {};

export const Elevated: Story = {
  args: { elevated: true, title: 'Elevated card' },
};
```

Checkpoints:
- `Flat` renders with zero args of its own — confirm it actually shows `meta.args`' values (this proves inheritance, not accidental duplication).
- `Elevated` shows a different title *and* the shadow — confirm the override merged rather than replaced (Flat's other inherited args, if any, should still show up on Elevated too).
- The sidebar shows a `Components > Card` group containing two entries literally named "Flat" and "Elevated" — matching your export identifiers, not any string you typed elsewhere.

## Pitfalls

- **Confusing `title` with the story's own name.** `title` places the *file* in the sidebar tree; individual story names come from export identifiers. Renaming a story means renaming the `export const`, not editing a string field.
- **Putting component data in `parameters` or config in `args`.** If you find yourself writing `parameters: { primaryColor: 'blue' }` where `primaryColor` is actually a component prop, it belongs in `args`. If you find yourself writing `args: { layout: 'centered' }` where `layout` is a Storybook UI concern, it belongs in `parameters`.
- **Assuming `tags: ['autodocs']` is self-sufficient.** Since the essentials package was dismantled, the docs addon must be installed explicitly (`npx storybook add @storybook/addon-docs`). The tag alone, on a project missing that addon, produces nothing.
- **Copy-pasting the `satisfies Meta<typeof Component>` idiom into Angular code verbatim.** It's a React-flavored pattern. Angular's annotation form is different (`Meta<Component>` directly) — covered fully in L03. Don't fight the compiler trying to force the React idiom onto an Angular component.
- **Calling the next-gen API "CSF4."** It doesn't exist under that name. It's CSF Factories / CSF Next, currently Preview status and React-first — don't build a project plan around it being ready for your renderer today.
- **Forgetting that args merge per-key, not per-object.** Setting one key on a story doesn't wipe out the rest of `meta.args` — but people sometimes reason as if it does, and end up needlessly re-specifying every arg on every story "just to be safe."

## Terms used

- **CSF (Component Story Format)** — the file format/convention for writing Storybook stories as a default `meta` export plus named story exports. CSF3 is the current, canonical version.
- **`meta`** — the default-exported object in a story file; declares the component and any project-wide-for-this-file defaults (`args`, `argTypes`, `parameters`, `tags`, `title`).
- **`StoryObj`** — the TypeScript type for an individual named story export.
- **`args`** — the concrete input values (props/inputs) passed to the component for a given story; inherited from `meta` and overridable per story, merged at the key level.
- **`argTypes`** — metadata *about* each arg: control widget type, description, and related doc/config info; drives the Controls panel and docs tables.
- **`parameters`** — configuration for Storybook and its addons, scoped to a story/component/project; never passed to the component itself.
- **`title`** — the `meta` field controlling sidebar placement/grouping for the file's stories.
- **`tags`** — an array of string labels on `meta`, a story, or globally in `preview.ts`; used for things like turning on autodocs (`'autodocs'`) or excluding it (`'!autodocs'`).
- **autodocs** — Storybook's automatically generated documentation page for a component, triggered by the `autodocs` tag.
- **`.storybook/main.ts`** — project config: which files are stories, which addons load, which framework/builder is in use.
- **`.storybook/preview.ts`** — project config: default parameters, decorators, global context types and their initial values, and tags applied to every story.
- **CSF Factories / CSF Next** — the next-generation authoring API using `defineMain`/`definePreview`-style functions instead of plain object exports; Preview status and React-first as of Storybook 10.0, not yet the canonical way to write Angular stories.

## Going deeper

- The Angular-specific typing form, `moduleMetadata`, `applicationConfig`, and everything else particular to the Angular renderer: [L03 — the Angular renderer specifically](./L03-the-angular-renderer.md)
- Deeper coverage of designing a good story API with args and Controls: [L04 — args, controls, and designing the story API](./L04-args-controls-and-story-api.md)
- Decorators, parameters at every level, and global context in full: [L05 — decorators, parameters, and global context](./L05-decorators-parameters-and-globals.md)
- What autodocs actually generates, and hand-authored MDX docs: [L06 — documentation designers and PMs actually read](./L06-documentation-autodocs-and-mdx.md)
- For readers coming from a React/TypeScript background who want the language fundamentals underneath all this typing: [TypeScript guide](../../typescript/_index.md)

## Check yourself

<details>
<summary>Try to answer before expanding.</summary>

1. In a CSF3 file, what determines a story's displayed name in the sidebar — and what does `meta.title` control instead?
2. You set `args: { size: 'lg' }` on `meta` and a story only sets `args: { color: 'blue' }`. What does that story actually render with?
3. Name the three metadata channels (`args`, `argTypes`, `parameters`) and, in one clause each, what job each one does.
4. Why might `tags: ['autodocs']` produce no docs page at all on a fresh Storybook 10 install?
5. What's wrong with copying `satisfies Meta<typeof Component>` / `StoryObj<typeof meta>` straight into an Angular story file?
6. Is "CSF4" a real, official name for anything in Storybook? What's the actual name, and what's its status as of 10.0?
7. Name the two project-level config files this lesson introduced and, for each, one thing it's responsible for.

**Answers:**
1. The export identifier (the name after `export const`) determines the story's displayed name. `meta.title` controls where the whole file's stories are grouped/placed in the sidebar tree, not any individual story's label.
2. `size: 'lg'` (inherited from `meta`) and `color: 'blue'` (its own) — merged together, since args merge per-key rather than replacing the whole object.
3. `args` — the actual input values fed to the component. `argTypes` — metadata describing those args (control type, description) for the Controls panel/docs. `parameters` — configuration for Storybook and its addons, never passed to the component.
4. Because docs are no longer bundled by default since the essentials package was dismantled — `@storybook/addon-docs` must be installed explicitly (`npx storybook add @storybook/addon-docs`) for the tag to have any effect.
5. That's the React-flavored idiom. Angular annotates the generic directly over the component class (`Meta<YourComponent>` / `StoryObj<YourComponent>`) rather than inferring types from `typeof meta`.
6. No — there is no product called CSF4. The real next-generation API is CSF Factories (also called CSF Next), and as of Storybook 10.0 it is Preview status and React-first, not yet the canonical approach for every renderer.
7. `.storybook/main.ts` — declares `stories` globs, `addons`, and `framework: { name, options }`. `.storybook/preview.ts` — declares default `parameters`, `decorators`, `globalTypes`/`initialGlobals`, and project-wide `tags`.

</details>

## TL;DR

A CSF3 story file is one default-exported `meta` object (naming the component plus shared defaults) and any number of named `StoryObj` exports (one per variant), with the export identifier driving the sidebar name and `meta.title` driving sidebar placement. Keep `args` (the component's actual inputs), `argTypes` (how those inputs are described/controlled), and `parameters` (Storybook/addon config) strictly separate — they answer different questions and none of them substitutes for another. `args` set on `meta` are inherited by every story and merged, key by key, with whatever each story sets itself. Global project behavior lives in two files you'll return to constantly: `.storybook/main.ts` (stories, addons, framework) and `.storybook/preview.ts` (parameters, decorators, globalTypes, initialGlobals, tags). `tags: ['autodocs']` turns on a generated docs page, but only if `@storybook/addon-docs` is installed — it's no longer bundled. The common React-tutorial typing idiom (`satisfies Meta<typeof X>` / `StoryObj<typeof meta>`) is renderer-specific; Angular's form is different and is covered next. And whatever you read about "CSF Factories" or "CSF Next," know that it's Preview-status and React-first as of 10.0 — CSF3, what you just learned, is still the canonical way to write Angular stories, and there is no such thing as "CSF4."
