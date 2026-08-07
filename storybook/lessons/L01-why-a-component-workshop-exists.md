# why a component workshop exists
> Isolation as a design forcing function, and the story as a shipped, version-controlled artifact rather than a scratch demo page.

**Tier:** Beginner  |  **Lesson handle:** why-storybook-exists

## Intuition

Picture a car engine still bolted into the car. You can look at it, you can hear it, you can maybe read a diagnostic code off the dashboard — but you cannot pull the fuel injector out, put it on a bench, and see exactly what it does when you feed it 3 volts versus 12. The engine bay hides the injector's real behavior behind a hundred other systems: the alternator, the computer, the exhaust, the fact that the car has to be in park and the key has to be turned. If the injector only "works" because some other part of the car happens to be compensating for its flaws, you'll never find that out with the hood closed.

A UI component living inside your app is the injector still bolted in. It renders — sure — but it renders inside a page that provides a router, inside a layout that provides padding and a background color, next to a global stylesheet that happens to reset its margins, downstream of a store that happens to have already loaded the user object it silently reads from context. The component looks fine. It has always looked fine. But "fine" here might just mean "the one page that mounts it happens to also feed it everything it needs," which is a very different, much scarier claim than "this component is correct."

Storybook is the workbench. It pulls the component out of the car, mounts it on its own, and hands it exactly the inputs you declare — nothing more. If it breaks, the reason is legible: you can see precisely what was missing. That's not a testing feature bolted on for QA's sake. It's a design-and-engineering forcing function — it makes hidden coupling visible the moment you try to render the thing alone.

And the workbench isn't a scratchpad you wipe down after use. Every configuration you set up on it — "here's the injector at idle," "here's the injector flooded," "here's the injector with no fuel at all" — gets written down, saved, and left in the toolbox for the next engineer. That saved configuration is a *story*. It's not a demo. It's a fixture, checked into the same repo as the part itself, so that six months from now, when someone touches the fuel system, they can put the injector back on the bench in exactly the states that used to matter and see instantly whether it still behaves.

## What's actually happening

### Isolation, defined concretely

"Isolation" sounds abstract until you list exactly what gets stripped away. When a component renders inside your actual application, it is typically getting handed, for free, without anyone writing a line of code to provide it:

- **A router** — `<a>`/`routerLink` targets resolve, route params exist, guards have already run.
- **A global store** (NgRx, a service singleton, whatever) — the component's constructor-injected service already has data in it because some other part of the app populated it first.
- **A page shell** — global CSS, a `<body>` class, a design-system theme provider, a font already loaded, a max-width container already constraining layout.
- **Sibling components** — a parent that happens to pass exactly the right combination of `@Input()`s because that's the only combination the product currently exercises.
- **Timing** — the component only ever mounts after three other async things have already resolved, so a loading state or an error state it's fully capable of rendering has literally never been seen by a human.

A story renders the component with **none of that ambient support** unless you explicitly re-supply it. If your `<demo-invoice-row>` throws a null-reference error the instant you drop it onto a bare canvas, that is not a Storybook problem — that's Storybook doing its job. It just told you that `<demo-invoice-row>` isn't actually a self-sufficient component; it's a fragment that depends on scaffolding nobody wrote down. Now you have a choice, made explicit instead of accidental: either the component should accept an `@Input()` for that data (make the dependency a declared contract), or it should genuinely require a provider (in which case you supply that provider deliberately, in the story, where everyone can see it — see `moduleMetadata` below, and its own lesson).

This is the single biggest thing Storybook is *for*, and it's easy to undersell because the payoff is negative — it's counting bugs that never happened because the coupling was caught in week one of building the component rather than in a production incident eight months later when someone reuses it on a page that doesn't have the store populated the same way.

### A story, defined precisely

A **story** is:

- **Named** — the export name becomes a label in the UI (`Empty`, `WithLongTitle`, `Loading`, `Error`).
- **Reproducible** — running it twice gives the same render, because everything it needs is declared inline in the file, not pulled from ambient app state.
- **Version-controlled** — it's a `.stories.ts` file sitting in the same folder as the component, committed to the same repo, reviewed in the same pull request, deleted in the same pull request that deletes the component.
- Of **exactly one component** — a story is not a page. It's not "the checkout flow." It's one component (`<demo-invoice-row>`), in one specific configuration of its inputs.

In file form, for Angular, that's a `.stories.ts` next to `invoice-row.component.ts`:

```
src/app/invoice-row/
  invoice-row.component.ts
  invoice-row.component.html
  invoice-row.component.scss
  invoice-row.component.stories.ts   <- the stories, living beside the component
```

And inside it, using the CSF3 shape (covered in depth in the next lesson):

```ts
import { Meta, StoryObj } from '@storybook/angular';
import { InvoiceRowComponent } from './invoice-row.component';

const meta: Meta<InvoiceRowComponent> = {
  component: InvoiceRowComponent,
};
export default meta;

type Story = StoryObj<InvoiceRowComponent>;

export const Paid: Story = {
  args: { status: 'paid', amountCents: 12500 },
};

export const Overdue: Story = {
  args: { status: 'overdue', amountCents: 12500 },
};

export const ZeroAmount: Story = {
  args: { status: 'paid', amountCents: 0 },
};
```

Three stories, three committed, reproducible states of one component. `Overdue` and `ZeroAmount` might be states the running app currently never happens to produce with real data — but the component needs to handle them correctly regardless, and now there's a durable place to check that it does.

> **Common misconception:** "A story is just a demo of the component." A demo is disposable — you write it to convince yourself something works, then forget about it. A story is a **contract**. It's checked into version control specifically so that it keeps being true. If a later change to the component breaks the `ZeroAmount` story, that's caught (visually, or later by visual regression / interaction tests) the same way a broken unit test is caught — not discovered by a user hitting a $0.00 invoice in production.

### What Storybook replaces — and what each alternative fails to keep in sync

Every team that hasn't adopted a component workshop still has *some* answer to "how do I look at this component by itself." None of the common answers stay honest over time:

- **A scratch demo route** (`/dev/test-invoice-row` bolted onto the app's router). This works the day someone writes it. It rots the moment the component's `@Input()`s change and nobody remembers the demo route exists to update it — or it gets shipped to production by accident because it's just another route in the same app. It also inherits the *entire* app shell by construction, so it can't actually test isolation; it's still the engine bay, just with a friendlier viewing window.
- **A kitchen-sink page** (one giant page that renders fifty components stacked vertically "so designers can see everything at once"). This scales terribly — the page gets slower and more tangled with every component added, ordering and layout of the page itself becomes a maintenance burden unrelated to any one component, and there's no way to give component #37 its own URL, its own controls, or its own isolated failure mode. When it breaks, you don't know which of the fifty components caused it.
- **A Figma frame.** Design tools are extremely good at *intent* — spacing, color, type, the idea of what "overdue" should look like. They are structurally incapable of being *true* — a Figma frame cannot import your actual `InvoiceRowComponent` class, so it can drift from the real implementation the moment a developer changes a class name, a conditional, or a CSS variable and doesn't (or can't) push the frame back in sync. There is no compiler, no build step, no lint rule that keeps a design file and a component file in agreement. A story imports the real component; it cannot drift into showing something that isn't actually renderable.

The pattern in all three: each alternative is a *copy* of information that already lives somewhere else (the component's real props, the component's real states), and copies drift. A story isn't a copy — it *is* the component, run for real, with declared inputs. There's nothing to keep in sync because there's only one source of truth.

### A tour of the running UI

When you run Storybook locally, you're looking at four cooperating surfaces, and it's worth knowing what each one is actually reading from:

```mermaid
flowchart LR
  A[".storybook/main.ts<br/>stories glob"] --> B["Sidebar tree"]
  C["*.stories.ts files<br/>meta.title / component name"] --> B
  B --> D["Canvas<br/>renders the selected story"]
  E["args on the story"] --> D
  E --> F["Controls panel<br/>editable UI for args"]
  F -->|"user edits a control"| E
  D --> G["Docs tab<br/>auto-generated page per component"]
  H["JSDoc / Compodoc output"] --> G
```
*How the sidebar, canvas, controls, and docs all derive from the same story files and args — nothing here is authored twice.*

- **The canvas** is an iframe with exactly one thing mounted in it: your component, rendered with the `args` and any `decorators` the current story specifies. Nothing else from the app is in that iframe unless a decorator put it there.
- **The Controls panel** is generated from the story's `args` (and, on Angular, from Compodoc-derived `argTypes` when Compodoc is enabled — see "Terms used" below). Drag a control, and it's live-editing the args object and re-rendering the canvas — this is the fastest way to answer "what does this look like with a 40-character title" without touching code.
- **The Docs tab** is an auto-generated page (when `tags: ['autodocs']` is set) that stitches together the component's stories, its args table, and any description text pulled from source comments, into something closer to a living style-guide entry than a wiki page someone has to remember to update.
- **The sidebar tree** is not reading your folder structure. This is worth sitting with, because it's the part people most often get backwards.

### Sidebar hierarchy: `meta.title` + the stories glob, not folders

It's tempting to assume the sidebar just mirrors `src/app/`. It doesn't. Two separate things build it:

1. **The stories glob in `.storybook/main.ts`** — this decides *which files Storybook even looks at*. A typical config:

```ts
// .storybook/main.ts
import type { StorybookConfig } from '@storybook/angular';

const config: StorybookConfig = {
  stories: ['../src/**/*.stories.@(ts|mdx)'],
  addons: [],
  framework: {
    name: '@storybook/angular',
    options: {},
  },
};
export default config;
```

If a `.stories.ts` file exists on disk but isn't matched by this glob, it simply never appears — no error, it's just invisible.

2. **`meta.title` on each story file** — this decides *where in the tree* a matched file's stories show up, and it can be anything you want, independent of the file's real path:

```ts
const meta: Meta<InvoiceRowComponent> = {
  title: 'Billing/Invoice/InvoiceRow',
  component: InvoiceRowComponent,
};
```

That single string creates (or joins) a `Billing` node, containing an `Invoice` node, containing an `InvoiceRow` leaf with `Paid` / `Overdue` / `ZeroAmount` under it — regardless of whether the actual file lives at `src/app/shared/invoice-row/invoice-row.component.stories.ts` or anywhere else. If you omit `title`, Storybook falls back to inferring one from the file path, which is why small projects can get away with never thinking about this — but the moment you want the sidebar organized by *product area* rather than by folder structure (which is extremely common — designers think in "Billing," not in `src/app/shared/`), `title` is the lever, and folders are not.

### The stack stories become substrate for

The reason this lesson insists on version-controlled, reproducible stories rather than "whatever renders the component today" is that every later rung in this guide is going to reuse the *exact same* story files for something more automated:

- **Docs** (L06) reads your stories to auto-generate a documentation page — no separate doc to maintain.
- **Accessibility scans** (L07) run axe-core against each story's rendered DOM — every story becomes a free a11y test case, no extra fixture needed.
- **Interaction tests** (L08) attach a `play` function to a story and drive it with real DOM events, asserting on the result — the story is the test's setup and its subject at once.
- **Visual regression** (via Chromatic, referenced later) snapshots every story's rendered pixels and diffs them against an accepted baseline on every change.

None of this is possible against a scratch demo route or a Figma frame, because none of those are structured, addressable, single-component units a tool can iterate over. This is the compounding return on writing stories well from day one: the same ten lines that let a human eyeball `Overdue` also become the fixture for four different automated checks later, for free.

### The honest counter-case

Storybook is not a reflexive "always add this" tool, and it's worth saying plainly where it does not earn its cost:

- **Tiny apps with few reusable components.** If you have three page-level components and nothing shared between them, there's very little to isolate — the "hidden dependency" problem this lesson opened with barely exists yet.
- **Rapidly prototyping throwaway UI.** If the component itself has a half-life of a day, the discipline of writing and maintaining stories for it is pure overhead; you're optimizing for durability you don't need.
- **Teams without the bandwidth to keep it running.** A Storybook instance that nobody updates when components change becomes exactly the kind of stale, drifted artifact this lesson criticized Figma frames and kitchen-sink pages for being — the honest failure mode here (covered in depth in L09) is inheriting a Storybook that's been silently rotting for a year, which is often worse than having none.
- **Components with heavy, hard-to-fake external dependencies** (e.g., something entangled with a live WebSocket or a third-party embed) where the effort of building a believable isolated harness may exceed the value of isolating it, at least until that effort is deliberately budgeted.

The honest pitch is narrower than "every component needs a story": it's "components that are shared, that other people will consume without reading their source, and that are expected to outlive this sprint" are exactly the components where the cost of isolation pays for itself — usually within the first bug it prevents.

## The workflow (copy this)

1. Scaffold a project: `npm create storybook@latest` (detects Angular, wires the `@storybook/angular` framework and the Angular CLI builders).
2. For a component you're about to reuse or hand off, create `component-name.component.stories.ts` beside it.
3. Write a bare `meta` + one `Base`/default `Story` with no args, and run it. If it errors, that error *is* the finding — note exactly what dependency was missing.
4. Add one story per meaningfully distinct state the component needs to handle (`Empty`, `Loading`, `Error`, `Overdue`, `ZeroAmount` — whatever your domain calls for).
5. Check the file into the same commit/PR as the component. If the component's `@Input()`s change, the stories change in the same diff — never a follow-up.

## Produce the artifact

A minimal, complete Angular story file for a standalone component with two states:

```ts
// src/app/badge/badge.component.stories.ts
import { Meta, StoryObj } from '@storybook/angular';
import { BadgeComponent } from './badge.component';

const meta: Meta<BadgeComponent> = {
  title: 'Shared/Badge',
  component: BadgeComponent,
  tags: ['autodocs'],
};
export default meta;

type Story = StoryObj<BadgeComponent>;

export const Default: Story = {
  args: { label: 'Active', tone: 'success' },
};

export const Warning: Story = {
  args: { label: 'Pending review', tone: 'warning' },
};
```

And the minimal `.storybook/main.ts` that makes it discoverable:

```ts
import type { StorybookConfig } from '@storybook/angular';

const config: StorybookConfig = {
  stories: ['../src/**/*.stories.@(ts|mdx)'],
  addons: ['@storybook/addon-docs'],
  framework: { name: '@storybook/angular', options: {} },
};
export default config;
```

Run it with `ng run <project>:storybook`. You should see `Shared/Badge` in the sidebar with `Default` and `Warning` underneath, a canvas rendering the badge, a Controls panel with `label` and `tone` fields, and a Docs tab if Compodoc/`addon-docs` is wired up.

## Pitfalls

- **Assuming folder structure controls the sidebar.** It doesn't — `meta.title` and the `stories` glob do. A component can live anywhere on disk and appear wherever you want in the tree.
- **Writing only the "happy path" story.** A single default story with the component's normal, everyday args barely exercises isolation at all — the value comes from the edge-state stories (`Empty`, `Error`, `ZeroAmount`) that the running app rarely shows you.
- **Treating a story as a demo you'll delete.** If it's not staying in the repo next to the component, permanently, it's not doing the job this lesson describes.
- **Confusing "it renders in Storybook" with "the component is decoupled."** If you had to reach for a heavy `moduleMetadata` decorator supplying five providers just to get it to render at all, that's a signal worth noticing, not a box to silently check — later lessons (L05) cover when that's genuinely necessary versus a sign the component is doing too much.
- **Believing Storybook is CommonJS-friendly by default.** As of the current 10.x line, Storybook is ESM-only — a `require()`-based build setup will not work; see below.

## Terms used

- **Isolation** — rendering a component with no ambient support from the app (router, store, page shell) beyond what's explicitly declared for that render.
- **Story** — a named, args-defined, version-controlled render of exactly one component, defined via a CSF (Component Story Format) export.
- **`meta` / default export** — the per-file object (`title`, `component`, `tags`, shared `decorators`) that every story in that file inherits from.
- **`args`** — the plain-object inputs handed to a story; for Angular these map onto the component's `@Input()`s and `@Output()`s.
- **Compodoc** — the static-analysis tool Storybook's Angular renderer uses (instead of React's react-docgen) to read your component's JSDoc comments and infer prop tables / control types for the Controls panel and Docs tab. Enabled via `"compodoc": true` in `angular.json`'s storybook builder options.
- **CSF (Component Story Format)** — the file convention (default export = meta, named exports = stories) this lesson's examples use; CSF3 is the current stable shape, covered fully in L02.
- **ESM-only** — as of Storybook 10.0 (Oct 2025), CommonJS (`require`, `module.exports`) support was removed entirely; `.storybook/main.ts` and everything it imports must be valid ESM.

## Going deeper

- L02 goes hands-on with writing your first story and the CSF3 shape in full: [your first story and CSF3](./L02-first-story-and-csf3.md)
- L03 covers the Angular renderer's two packages, `moduleMetadata`, and `applicationConfig` in depth: [the Angular renderer specifically](./L03-the-angular-renderer.md)
- L06 revisits the Docs tab and autodocs/MDX in full: [documentation designers and PMs actually read](./L06-documentation-autodocs-and-mdx.md)
- For the general discipline of designing components as reusable, well-bounded units (of which isolation is one test), see the [design-systems](../../design-systems/_index.md) guide.
- For accessibility scanning that runs directly against your stories (L07 in this guide builds on this), see the [accessibility](../../accessibility/_index.md) guide.

## Check yourself

<details>
<summary>Free-recall prompts — answer before expanding your notes</summary>

1. In your own words, what specifically does a component get "for free" when it renders inside the real app, that it does *not* get in a bare Storybook canvas?
2. What are the three defining properties of a story (not a demo)?
3. Name the three alternatives to Storybook this lesson names, and the one thing each of them structurally cannot keep in sync.
4. What two things together determine where a component's stories appear in the sidebar tree? What does *not* determine it?
5. Which four later capabilities (docs, a11y, interaction tests, visual regression) get to reuse story files "for free," and why does that make writing good stories early a compounding investment rather than a one-off cost?
6. What is the current major version line of Storybook, when did it ship, and what's the one breaking change that defines it?
7. Name two situations where adopting Storybook is genuinely not worth it.

</details>

## TL;DR

Storybook pulls a component off the workbench of its running app and renders it alone, so you can see exactly what it actually depends on instead of what the one page mounting it happens to silently supply. A **story** is a named, reproducible, version-controlled render of exactly one component's args, checked into the repo next to the component — not a demo, a contract. It replaces scratch demo routes, kitchen-sink pages, and Figma frames, all of which are copies of the component's real behavior that inevitably drift, because a story imports and renders the real thing. The sidebar tree is built from `meta.title` plus the `stories` glob in `.storybook/main.ts` — not from folder structure. The same story files become substrate for docs, accessibility scans, interaction tests, and visual regression later in this guide, which is why writing them well now compounds. As of 31 Jul 2026, the current line is Storybook 10.x (10.5.5), which shipped 10.0 in October 2025 and is ESM-only. And it's not universally worth adopting — tiny apps, throwaway prototypes, and teams without the bandwidth to keep it current are honest cases where the cost outweighs the payoff.
