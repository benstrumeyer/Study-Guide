# args, controls, and designing the story API
> Controls as a mirror of your component's public API — deliberate argTypes, Compodoc-driven inference on Angular, and custom render templates that stay reactive.

**Tier:** Novice  |  **Lesson handle:** args-controls-story-api

## Intuition

Picture a mixing board in a recording studio. Every fader is labeled, grouped by instrument, and has a sane default position — the engineer set it up that way on purpose, because an unlabeled wall of identical sliders is useless to the next person who sits down. Now picture the alternative: someone ripped the labels off, every fader defaults to noon, and half of them do nothing audible. You'd assume the board was broken. Usually it isn't — it's just unconfigured.

Storybook's Controls panel is that mixing board, and your component's `@Input`/`@Output` surface (or React props) is the mix. When you open a story and see a Controls panel full of generic `text` fields — a `variant` prop rendered as a free-text box instead of a dropdown of three valid strings, a `size` prop that accepts any string instead of `sm | md | lg` — that is not a Storybook problem. Storybook inferred what it could and showed you, honestly, that your component's public API doesn't declare its own shape strongly enough for a tool to guess it. The panel is a mirror. If the reflection looks messy, the fix is very often in the component, or in the metadata that describes the component — not in Storybook's config.

This lesson is about taking control of that mirror on purpose: authoring `argTypes` by hand instead of accepting whatever inference produces, understanding exactly where Angular's inference comes from (it is not what React uses), and writing custom render templates for components whose real-world usage doesn't fit the default "render the component naked" story.

## What's actually happening

### args are not "test data" — they are the component's contract, rendered as a form

An `arg` in Storybook is a named value that gets passed into your story's rendered component. For Angular specifically, the docs describe args as playing the same role that props play in React and that `@Input()`/`@Output()` bindings play in Angular. When a story defines:

```ts
export const Primary: Story = {
  args: {
    label: 'Sign up',
    variant: 'primary',
    disabled: false,
  },
};
```

...`label`, `variant`, and `disabled` are not just test fixtures. They are the component's actual public surface — the same `@Input()` properties a consuming team would bind to in a real template. When you change an arg in the Controls panel, Storybook re-renders the component with new bindings, live, in the browser. This is why the Controls panel matters so much more than it looks like it should: it's not a debugging convenience, it's the fastest way for a design system consumer to learn "what can I even configure on this thing" without reading source.

That reframing has a consequence: if your Controls panel is bad, you are not just annoying yourself — you are handing every future consumer of the component a bad first impression of its API. A `text` control where a `select` belongs tells the consumer nothing about the valid values. A prop that's technically an `@Output()` EventEmitter showing up as an editable string field tells them nothing about when it fires or what it carries.

### argTypes: the schema layer above args

`args` are the values. `argTypes` are the schema that describes those values — what control type renders them, what the option list is, whether they're documented, whether they're even user-editable at all. Storybook can infer a partial `argTypes` automatically (more on how, below), but inference is a floor, not a ceiling. Hand-authoring `argTypes` is how you turn a guess into a deliberate design decision.

```ts
const meta: Meta<ButtonComponent> = {
  component: ButtonComponent,
  argTypes: {
    variant: {
      control: 'select',
      options: ['primary', 'secondary', 'danger'],
      description: 'Visual style of the button, mirrors the design system’s button variants.',
    },
    size: {
      control: 'radio',
      options: ['sm', 'md', 'lg'],
      description: 'Button height and padding scale.',
    },
    disabled: {
      control: 'boolean',
      description: 'Disables pointer and keyboard interaction.',
    },
    iconPosition: {
      control: 'radio',
      options: ['leading', 'trailing', 'none'],
    },
    config: {
      control: 'object',
      description: 'Advanced layout overrides — for internal/debug use.',
    },
    label: {
      control: 'text',
    },
  },
};
```

Notice each control type is chosen for what the value actually is, not left to default to `text`:

- `select` — for an enum with more than a couple of options, or where you want a proper dropdown rather than a row of radio buttons.
- `radio` — for a small, closed enum (2-4 options) where seeing all choices at once is more useful than a dropdown click.
- `boolean` — a literal checkbox toggle, for genuinely binary props.
- `object` — for props that are structured data (an options bag, a config object) — Storybook renders a JSON editor.
- `text` — reserved for values that really are free text, like a `label` or `placeholder` string. Using `text` for an enum is the smell this whole lesson is about.

`description` isn't cosmetic. It's the string that shows up in the generated docs table (covered properly in the lesson on autodocs), and it's often the only place a consumer will ever read what a prop is *for*, as opposed to what type it is.

### Locking and hiding args that shouldn't be user-pokable

Not every `@Input()` should be an open fader on the mixing board. Some inputs exist for internal wiring, some are structural (a `templateRef` passed by a parent), and some you simply don't want a PM fat-fingering in a demo. `argTypes` lets you hide a control entirely or make it present-but-disabled:

```ts
argTypes: {
  // Hidden from the Controls panel and the docs prop table entirely.
  internalStateRef: {
    table: { disable: true },
  },
  // Shown for documentation, but the control is greyed out / non-editable.
  id: {
    control: false,
    description: 'Auto-generated DOM id, not meant to be overridden.',
  },
},
```

And meta-level defaults are how you keep every story in the file from having to repeat the same baseline args:

```ts
const meta: Meta<ButtonComponent> = {
  component: ButtonComponent,
  args: {
    // sensible defaults every story inherits unless it overrides them
    variant: 'primary',
    size: 'md',
    disabled: false,
  },
  argTypes: { /* ...as above... */ },
};
export default meta;

type Story = StoryObj<ButtonComponent>;

export const Base: Story = {};                       // uses the defaults untouched
export const Danger: Story = { args: { variant: 'danger' } }; // overrides just one
```

This is the same "convention over repetition" idea you'll see again in the decorators/parameters lesson — meta is the place to declare what's true for the whole component, stories are the place to declare what's different about *this* particular story.

### Angular's inference source: Compodoc, not react-docgen

This is the single most load-bearing fact in this lesson, and it's easy to get wrong if you've worked in a React-first Storybook shop before. In React, Storybook's automatic prop-table and control-type inference comes from **react-docgen**, which statically parses your component file, its TypeScript types, and its JSDoc comments.

**Angular does not use react-docgen.** There's no equivalent static-analysis tool built into `@storybook/angular`. Instead, Angular's docs and control inference come from **Compodoc** — a separate, general-purpose Angular documentation generator that does its own static analysis pass over your codebase and emits a JSON manifest describing every component's inputs, outputs, types, and JSDoc comments. Storybook's Angular renderer reads that Compodoc JSON to populate prop tables and guess at control types.

```mermaid
flowchart LR
  subgraph React
    A[Component .tsx + JSDoc] -->|react-docgen, built in| B[Inferred argTypes]
  end
  subgraph Angular
    C[Component .ts + JSDoc] -->|Compodoc, separate tool, must be enabled| D[compodoc JSON manifest]
    D --> E[Inferred argTypes]
  end
```
*Two different inference pipelines feed the same Controls panel — React's is automatic, Angular's requires an explicit build step.*

The practical upshot: if you never turn Compodoc on, Angular's automatic inference has nothing to read from, and every story in your book ships with a thin, generic argTypes table — mostly `text` controls, mostly no descriptions — regardless of how well-typed your component actually is. This is the number one reason a team inherits an Angular Storybook where "Controls just don't work well," and it's almost never a Storybook bug. It's a missing build step.

### Turning Compodoc on

Enable it on the Angular CLI builder in `angular.json`, on the storybook target:

```json
{
  "projects": {
    "your-project": {
      "architect": {
        "storybook": {
          "builder": "@storybook/angular:start-storybook",
          "options": {
            "compodoc": true,
            "compodocArgs": ["-e", "json", "-d", "."]
          }
        }
      }
    }
  }
}
```

`compodoc: true` turns the pass on; `compodocArgs` are passed straight through to the Compodoc CLI — `-e json` tells it to emit the JSON export Storybook consumes (rather than a full HTML doc site), and `-d .` sets the directory Compodoc scans from. Without this, Storybook's Angular renderer has no manifest to read, and falls back to whatever thin type information it can pull directly, which is far less than what Compodoc extracts from your JSDoc.

> **Common misconception:** "Storybook reads my TypeScript types directly, so my strongly-typed `@Input() variant: 'primary' | 'secondary'` will automatically become a `select` control." Not on Angular. Compodoc is what performs that extraction, and it leans heavily on **JSDoc comments**, not just the bare type. A well-typed input with zero JSDoc will produce a thinner prop-table entry than a modestly-typed input with a good comment. TypeScript types alone are necessary but not sufficient — write the comment.

### Diagnosing a useless prop table

Given a story where Controls looks wrong — generic text fields, no descriptions, missing options — walk this loop in order:

1. **Is Compodoc even running?** Check `angular.json` for `"compodoc": true` on the storybook builder target. If it's missing or `false`, that's your answer — full stop, fix that first, because nothing downstream matters until the manifest exists.
2. **If Compodoc is on, is there a JSON manifest being produced?** Confirm the build actually runs Compodoc (you should see it in the build log) and that the `-e json -d .` args are present so the export format Storybook expects gets written.
3. **If Compodoc is on and running, does the component itself have JSDoc?** An `@Input() variant: string;` with no comment above it gives Compodoc a bare type and nothing else to extract. Add a JSDoc block above the property.
4. **If the component has JSDoc and Compodoc is running and the table is still thin, is the component's API itself genuinely under-typed?** A prop typed as `variant: string` (rather than a union of literal strings) has no enum for Compodoc *or* Storybook to discover, no matter how good the comment is. At this point the honest fix is not a Storybook config change at all — it's tightening the component's own TypeScript signature, which is exactly the "Controls panel as mirror" idea from the top of this lesson circling back.
5. **Only after ruling out 1-4** should you reach for hand-authored `argTypes` as the fix — and even then, treat it as documenting a component whose native typing genuinely can't express the constraint (e.g., the valid values come from a runtime config, not a literal union), not as a permanent patch over a component you could have typed better.

```mermaid
flowchart TD
  A[Controls panel looks useless] --> B{Is compodoc: true set in angular.json?}
  B -- No --> F[Enable Compodoc — likely root cause]
  B -- Yes --> C{Is the JSON manifest actually generated?}
  C -- No --> G[Fix compodocArgs / build wiring]
  C -- Yes --> D{Does the component have JSDoc on its Inputs?}
  D -- No --> H[Add JSDoc comments]
  D -- Yes --> E{Is the prop itself under-typed, e.g. bare string?}
  E -- Yes --> I[Tighten the component's TypeScript type — real fix]
  E -- No --> J[Hand-author argTypes as a deliberate override]
```
*A diagnostic ladder — most "bad Controls panel" complaints resolve at step 1 or 2, not step 5.*

### The custom render + argsToTemplate pattern

Sometimes a component's real usage isn't "render it alone" — it's nested inside another component, wrapped in a parent that provides context, or composed with sibling elements. The default story just calls your component with its args bound directly; a custom `render` function lets you write an arbitrary template instead, while still keeping Controls fully wired up.

The naive way to do this would be to string-interpolate the args directly into the template:

```ts
// Don't do this — args are inlined as literals, frozen at render time.
render: (args) => ({
  template: `<demo-button label="${args.label}" [disabled]="${args.disabled}"></demo-button>`,
}),
```

That looks like it works on first render, but it's dead on arrival for Controls: moving a slider in the panel changes `args.label`, but the template string was already interpolated once, at the moment `render` ran. There's no live binding left for Angular's change detection to pick up. Move the "size" control and nothing on screen updates.

The documented fix is `argsToTemplate`, which generates real Angular property bindings — `[key]="key"` — that reference the `props` bag rather than baking in literal values:

```ts
import { argsToTemplate, type Meta, type StoryObj } from '@storybook/angular';

export const PrimaryInAlert: Story = {
  args: { primary: true, label: 'Button' },
  render: (args) => ({
    props: args,
    template: `<demo-alert>Alert text<demo-button ${argsToTemplate(args)}></demo-button></demo-alert>`,
  }),
};
```

`argsToTemplate(args)` walks the args object and emits something like `[primary]="primary" [label]="label"` — genuine Angular property bindings pointing at template variables. Because `props: args` is also passed, Angular's change detection has live variables named `primary` and `label` to bind against. When Storybook updates an arg from the Controls panel, it's updating `props`, and the existing bindings pick the new value up the normal Angular way — through change detection, not through re-running a string template from scratch. That's the whole reason this pattern exists: it lets you write a bespoke, nested, nothing-like-the-default template while keeping the "drag a slider, watch it update live" behavior that makes Controls worth having in the first place.

## The workflow (copy this)

1. **Enable Compodoc first, before touching argTypes by hand.** In `angular.json`, add `"compodoc": true, "compodocArgs": ["-e", "json", "-d", "."]` to the storybook builder options. Verify: rebuild Storybook and check that a component with JSDoc'd inputs shows richer info in its docs/prop table than before.
2. **Add JSDoc to your component's `@Input()`/`@Output()` properties** if they're missing it — Compodoc extracts from comments, not just bare types. Verify: the Compodoc-produced description text now appears in the Controls panel / docs table.
3. **Audit the Controls panel for each story** and ask, for every field: is this the right control type for what this value actually is? Replace inferred defaults with explicit `argTypes` entries (`select`+`options`, `radio`, `boolean`, `object`) wherever the value is an enum or structured data, not free text. Verify: an enum prop renders as a dropdown/radio group with only the valid options selectable, not a free-text box.
4. **Write a `description` for every argType you touch.** Verify: the docs prop table (see the autodocs lesson) shows meaningful sentences, not blank cells.
5. **Hide or lock args that aren't meant to be user-poked** with `table: { disable: true }` or `control: false`. Verify: internal/structural inputs no longer clutter the Controls panel.
6. **Set sensible defaults at the `meta.args` level** so every story starts from a reasonable baseline and only overrides what's actually different. Verify: a brand-new story with an empty `args: {}` still renders sensibly.
7. **If a story needs a bespoke template** (nested inside another component, wrapped with sibling markup), write a custom `render` returning `{ props: args, template: ... }`, and use `argsToTemplate(args)` inside the template rather than string-interpolating values directly. Verify: dragging a Controls slider on this story updates the rendered output live, exactly like a default story would.
8. **When a prop table looks thin or wrong, run the diagnostic ladder** (Compodoc enabled? manifest generated? JSDoc present? type itself under-typed?) before assuming you need to hand-author more argTypes.

## Produce the artifact

A worked example, tying the whole workflow together for a `ChipComponent` that must always render inside a `<chip-list>` wrapper:

`angular.json` (excerpt):
```json
{
  "projects": {
    "design-system": {
      "architect": {
        "storybook": {
          "builder": "@storybook/angular:start-storybook",
          "options": {
            "compodoc": true,
            "compodocArgs": ["-e", "json", "-d", "."]
          }
        }
      }
    }
  }
}
```

`chip.component.ts` (excerpt — the JSDoc is what Compodoc will extract):
```ts
@Component({ selector: 'demo-chip', /* ... */ })
export class ChipComponent {
  /** Visual emphasis of the chip; 'solid' is the default and most common case. */
  @Input() variant: 'solid' | 'outline' | 'ghost' = 'solid';

  /** Removes the chip's close (x) button when true. */
  @Input() removable = true;

  /** Fires when the user activates the close button. */
  @Output() removed = new EventEmitter<void>();
}
```

`chip.stories.ts`:
```ts
import { argsToTemplate, moduleMetadata, type Meta, type StoryObj } from '@storybook/angular';
import { ChipComponent } from './chip.component';
import { ChipListComponent } from './chip-list.component';

const meta: Meta<ChipComponent> = {
  component: ChipComponent,
  decorators: [moduleMetadata({ declarations: [ChipListComponent] })],
  args: {
    variant: 'solid',
    removable: true,
  },
  argTypes: {
    variant: {
      control: 'select',
      options: ['solid', 'outline', 'ghost'],
      description: 'Visual emphasis of the chip.',
    },
    removable: {
      control: 'boolean',
      description: 'Shows or hides the close (x) button.',
    },
    removed: {
      table: { disable: true }, // an @Output, not something to poke in Controls
    },
  },
};
export default meta;

type Story = StoryObj<ChipComponent>;

export const Base: Story = {};

export const InsideAChipList: Story = {
  args: { variant: 'outline' },
  render: (args) => ({
    props: args,
    template: `<demo-chip-list><demo-chip ${argsToTemplate(args)}></demo-chip></demo-chip-list>`,
  }),
};
```

This gives you: real dropdown/boolean controls instead of guessed text fields, a locked-out `@Output` that isn't pretending to be user-editable data, a sensible meta-level default so `Base` needs zero args of its own, and a custom-template story (`InsideAChipList`) that still reacts live to Controls because it uses `argsToTemplate`.

## Pitfalls

- **Assuming Angular infers argTypes the way React does.** It doesn't — no Compodoc, no meaningful inference, regardless of how good your TypeScript types are.
- **Enabling Compodoc but skipping JSDoc.** Compodoc needs the comments to produce descriptions and richer inference; a bare `@Input() foo: string` with no comment still yields a thin entry even with Compodoc running.
- **String-interpolating args directly into a custom `render` template.** It looks correct until someone touches a Controls slider and nothing re-renders — `argsToTemplate` exists specifically to avoid this dead end.
- **Treating hand-authored `argTypes` as the first move instead of the last.** If the honest diagnosis is "the component itself is under-typed" or "Compodoc isn't even wired up," patching `argTypes` by hand hides the real problem rather than fixing it — and the next consumer of the component still gets a bad time reading its source.
- **Leaving `@Output` EventEmitters editable in Controls.** They aren't values a user sets — they're events the component fires. Hide them from the table or they'll confuse anyone poking around.
- **Forgetting meta-level `args` defaults**, which forces every single story to repeat the same baseline args instead of overriding just what's different.

## Terms used

- **args** — named input values passed into a story's rendered component; for Angular, these map onto the component's `@Input()`/`@Output()` bindings.
- **argTypes** — the schema describing each arg: its control type, options, description, and Controls-panel visibility.
- **control type** — which UI widget the Controls panel renders for an arg (`select`, `radio`, `boolean`, `object`, `text`, among others).
- **Compodoc** — a static-analysis documentation generator for Angular that Storybook's Angular renderer relies on to populate prop tables and infer control types, by reading component code and JSDoc comments and emitting a JSON manifest.
- **react-docgen** — the equivalent static-analysis tool used by React-flavored Storybook for prop inference; explicitly *not* what Angular uses.
- **meta** — the default export of a stories file, declaring the component under test plus shared `args`, `argTypes`, and `decorators` for every story in the file.
- **render function** — a per-story override that returns a custom `{ props, template }` shape instead of using the default auto-generated rendering.
- **argsToTemplate** — a helper that converts an args object into a string of Angular property bindings (`[key]="key"`) referencing live template variables, keeping a custom template reactive to Controls changes.

## Going deeper

- The [decorators, parameters, and global context lesson](./L05-decorators-parameters-and-globals.md) covers `moduleMetadata` and `applicationConfig` in depth — both of which you'll usually need alongside custom `render` functions once a component has real dependencies.
- The [documentation designers and PMs actually read lesson](./L06-documentation-autodocs-and-mdx.md) is where the `description` strings you write in `argTypes` actually surface, in the generated docs prop table.
- The [Angular renderer lesson](./L03-the-angular-renderer.md) covers the two current Angular packages (`@storybook/angular` and `@storybook/angular-vite`) and the `Meta<Component>` / `StoryObj<Component>` typing convention this lesson's examples rely on.
- For the broader idea of a component's public API being a design decision worth scrutinizing on its own — independent of any particular tool — see the [design systems guide](../../design-systems/_index.md).

## Check yourself

<details>
<summary>Try to answer from memory before expanding.</summary>

1. A teammate says "Storybook's Controls panel is broken, everything shows up as a text box." What's your first diagnostic question, and why is it usually not a Storybook bug?
2. What tool does `@storybook/angular` rely on for prop-table and control-type inference, and what does it read to produce that information?
3. Two config surfaces need to both be true for Angular's inference to work well. Name them.
4. Why does string-interpolating args directly into a custom `render` template break Controls, even though it renders correctly the first time?
5. What does `argsToTemplate` actually generate, and why does that specific output keep the story reactive?
6. Give one example of an arg that should be hidden from the Controls panel entirely, and the config that hides it.
7. In the Angular args model, what do args map onto in the component itself?

</details>

## TL;DR

A messy Controls panel is usually a message about your component's public API, not a Storybook misconfiguration. On Angular, prop-table and control inference comes from Compodoc's static analysis of your JSDoc comments — not react-docgen — so it must be explicitly enabled (`"compodoc": true, "compodocArgs": ["-e", "json", "-d", "."]` in `angular.json`) or you get thin, hand-author-everything inference by default. Beyond enabling Compodoc, take deliberate control: hand-author `argTypes` with explicit control types (`select`, `radio`, `boolean`, `object`) and descriptions instead of trusting defaults, hide or lock args that shouldn't be user-editable, and set sensible defaults at the meta level. Args map onto real `@Inputs`/`@Outputs`, so changing them re-renders with new live bindings — which is exactly why custom `render` functions must use `argsToTemplate(args)` rather than string-interpolating values, since only real `[key]="key"` bindings stay reactive to Controls changes. When a prop table looks wrong, walk the diagnostic ladder — Compodoc enabled, manifest generated, JSDoc present, then and only then "is the component's type itself under-typed" — before reaching for a hand-authored override.
