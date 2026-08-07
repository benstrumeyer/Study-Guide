# Storybook — The Component Workshop: A Standalone Mobile Mini-Course

This is a self-contained crash course on Storybook, meant to be read (or heard) start to finish in one
sitting, then used as a jumping-off point for spoken Q&A. It walks through ten rungs, each building on
the last: why the tool exists at all, how to write your first story, how the Angular renderer in
particular behaves, how args and controls turn a story into a real API, how decorators and parameters
give you shared context, how documentation gets written for people who don't code, how accessibility
gets checked automatically, how play functions turn stories into tests, how you inherit and upgrade a
Storybook that's drifted out of date, and finally how a team runs Storybook as a governed product rather
than a science project. Ask questions out loud as we go — that's the point of this format.

A note on grounding: everywhere a version number, package name, or specific API shape appears below, it
reflects what was verified against the npm registry and official Storybook/Chromatic docs as of the end
of July 2026. The current major line is Storybook 10.x (10.5.5 at time of writing), which shipped its
10.0 release in October 2025. Where something is genuinely unsettled — like whether Angular's newest
CSF syntax has fully landed — I'll say so explicitly rather than guess.

---

## Rung 1: Why a Component Workshop Exists

Start with the problem Storybook solves, because the tool only makes sense once you feel the problem.

Modern front ends are built out of components — buttons, cards, form fields, modals, nav bars — and
those components get composed into pages, which get composed into an application. The trouble is that
most of the *interesting* states a component can be in never show up naturally while you're just running
the app. Think about a button component. In the app, on any given day, you'll probably see it in its
default state and maybe its disabled state if you're unlucky. You will almost never see it: loading with
a spinner, showing a validation error, rendered at the extra-large size used only in a marketing page,
or receiving an unusually long label that wraps to two lines. Those states exist in the code — someone
wrote the prop, the CSS handles it — but they are invisible unless you go out of your way to force the
application into that exact condition. That usually means seeding specific data, navigating through
several screens, or faking a network failure, just to see one visual state of one component.

This creates two chronic problems. First, **development is slow**, because every time you touch a
component you have to rebuild the whole app context around it just to look at your change. Second, and
more insidious, **edge cases rot**. Nobody looks at the error state of the button for six months, someone
changes a shared CSS variable, and the error state silently breaks. Nobody notices until a support ticket
comes in, because nobody had a fast way to *see* that state in isolation.

Storybook's core idea is embarrassingly simple once you say it: **render each component in every
interesting state, in isolation, outside of the application, in a tool built for exactly that purpose.**
Each state gets a name and a small file describing how to produce it. Those named states are called
"stories." Collectively, a project's set of stories becomes a living catalog — a workshop where every
component can be pulled off the shelf, in every state anyone bothered to define, without navigating
through the app to get there.

That reframing has consequences that ripple outward, and this is why the remaining nine rungs of this
course exist:

- If a component is isolated from the app, you can render its docs and its states somewhere designers
  and product managers can browse without cloning the repo. That's rungs 4 and 6.
- If a story is just "render this component with these inputs," you can *automate* interactions against
  it — click the button, assert the modal opened — without spinning up the full app or a real backend.
  That's rung 8, and it's why Storybook increasingly bills itself as a testing tool, not just a documentation
  tool.
- If every component's states are enumerated and rendered on demand, you can point automated tooling at
  that catalog and have it *screenshot every state and diff it against yesterday* — catching visual
  regressions before a human ever looks. That's the Chromatic material threaded through rungs 6-10.
- If a state needs supporting infrastructure to render at all — a router, a theme provider, a mocked
  authentication context, a dependency-injected service — you need a place to say "these stories need
  this scaffolding around them." That's decorators and parameters, rung 5.
- And because accessibility bugs are exactly the kind of "edge case" that rots silently, having every
  component state rendered in isolation is the perfect substrate for automated a11y scanning. That's
  rung 7.

None of this is Angular-specific yet — Storybook is framework-agnostic in its philosophy, and it ships
official integrations ("renderers") for React, Vue, Svelte, Angular, Web Components, and others. But
Angular has a genuinely different mental model from React (modules vs. hooks, dependency injection,
template syntax), and the Angular renderer has its own vocabulary for solving these problems, which is
why rung 3 gets its own dedicated deep dive.

One more framing point worth sitting with: Storybook is not a replacement for your application. It's a
second, deliberately impoverished runtime for your components — deliberately impoverished because
stripping away the app is exactly what makes isolation possible. Everything from here forward is about
how you feed just enough context back into that impoverished runtime to make each component render
correctly, without dragging the whole app back in.

---

## Rung 2: Your First Story and CSF3

Let's write an actual story. The current standard way to author stories is called **CSF3** — Component
Story Format, version 3 — and it's just plain JavaScript or TypeScript modules with a specific shape.
There's no special templating language to learn; a story file is a normal ES module that default-exports
some metadata about the component, and named-exports one function or object per state you want to
capture.

Here's the shape, framework-agnostic for a moment before we get Angular-specific in rung 3:

```ts
// Button.stories.ts
import type { Meta, StoryObj } from '@storybook/your-renderer';
import { Button } from './Button';

const meta: Meta<typeof Button> = {
  component: Button,
  title: 'Components/Button',
};
export default meta;

type Story = StoryObj<typeof meta>;

export const Primary: Story = {
  args: { label: 'Save', variant: 'primary' },
};

export const Disabled: Story = {
  args: { label: 'Save', variant: 'primary', disabled: true },
};
```

Walk through the pieces slowly, because each one is doing a distinct job:

**The default export (`meta`)** is metadata about the *component as a whole*, not about any one state.
It says which component this file is about, and — via `title` — where this component's stories should
live in the Storybook sidebar's folder tree. Everything you put on `meta` becomes a *default* that every
story in the file inherits, unless a story overrides it.

**Each named export is one story.** The export name (`Primary`, `Disabled`) becomes the story's display
name in the sidebar, transformed from PascalCase/camelCase into readable words. This is why the export
name matters — it's not just an internal identifier, it's user-facing text in the workshop's navigation.

**`args`** is the input data for that particular rendering — think of it as "the props for this specific
state." This is the single most important concept to internalize early, because args are reused
constantly in every later rung: controls (rung 4) read and write args, decorators (rung 5) can inject
values into args, docs (rung 6) render tables generated from args, and play functions (rung 8) can
programmatically change args to simulate user interaction. Args are the story's actual payload; nearly
everything else in Storybook is machinery built around manipulating and displaying args.

Now, why is this called CSF **3** specifically, and why does that number matter to you at all? Storybook's
story format has gone through real evolutions — earlier versions used more verbose "storiesOf" APIs and
render-function-heavy patterns. CSF3 is the version that let stories become mostly *declarative* — for
the common case, a story is just an `args` object, with no `render` function required at all, because
Storybook can automatically figure out how to render your component from the `component` reference on
`meta` plus the `args` on the story. You only reach for a custom `render` function when the default
rendering isn't good enough — say, when you need to wrap the component in extra markup that isn't part
of the component itself. We'll hit that exact situation in rung 3, because Angular's `argsToTemplate`
pattern is precisely for custom renders that still want to stay reactive to args.

There is a next-generation authoring style worth knowing about by name even if you don't reach for it yet:
**CSF Factories** (sometimes called "CSF Next" in discussions). As of Storybook 10.0 this was promoted
from "Experimental" to "Preview" status — but only for React. The Storybook team has said Vue, Angular,
and Web Components support is expected "during the 10.x line," not that it has definitely landed by
10.5.5. I found Angular CSF Factories examples only in the project's `next`-branch documentation, marked
with an experimental flag — that's not the same as being generally available in a released version. So
the honest, current guidance is: **write CSF3 for Angular** (exactly the `Meta`/`StoryObj` shape above,
with the Angular-specific twist covered in rung 3), and think of CSF Factories as "coming, not yet the
default for this renderer." If you ever see `definePreview`/`defineMain`/`meta.story()` syntax in an
Angular codebase, treat it as bleeding-edge and confirm it's intentional before assuming it's the house
standard.

One habit to build immediately: a story file lives next to the component it documents (`Button.stories.ts`
beside `button.component.ts`), not in some separate stories folder far from the source. This isn't an
arbitrary convention — it keeps the story in the same code-review diff as the component change, which is
the single biggest lever for keeping a Storybook instance from drifting out of sync with reality. We'll
come back to drift, hard, in rung 9.

---

## Rung 3: The Angular Renderer Specifically

Angular is not just "React with different syntax" underneath — it has NgModules or standalone
components, dependency injection through providers, and a template language distinct from JSX — and the
Angular renderer for Storybook has vocabulary built specifically to bridge those differences. This is
the rung where the framework-agnostic story of rung 2 gets its Angular teeth.

**First, a genuinely important fact you need to hold onto: there are now two Angular packages.** The
long-standing one is `@storybook/angular`, built on Webpack 5. The newer one is
**`@storybook/angular-vite`**, which runs its build through the AnalogJS Vite plugin instead. Both are
versioned in lockstep with the rest of Storybook (10.5.5 as of this writing). The official framework
documentation states `@storybook/angular` supports Angular versions 18 up through (but not including) 23,
and explicitly *recommends* migrating to `@storybook/angular-vite` if your project is on Angular 21 or
newer and you want faster builds plus Vitest-addon support. Practically: if you're starting fresh on a
recent Angular version, lean toward `angular-vite`; if you inherit an older project already wired to
`@storybook/angular`, that's not broken or deprecated — npm shows no deprecation flag on either package —
it's just the "not the fastest option anymore" package. The two packages export the same symbols
(`moduleMetadata`, `applicationConfig`, `Meta`, `StoryObj`), just from different import paths, so switching
between them later is mostly a search-and-replace on imports rather than a rewrite.

**Second: how you actually run it day to day.** With `@storybook/angular`, Storybook is wired in as
Angular CLI builders — you run `ng run <project>:storybook` for the dev server and
`ng run <project>:build-storybook` to produce a static build. You scaffold a new setup with
`npm create storybook@latest`, which detects the project type and wires up the right builder for you.

**Third, and this is the detail people get backwards constantly: how you write the type annotations.**
Every renderer uses the same `Meta`/`StoryObj` utility types, but the *generic argument* differs by
framework convention. In React, the documented idiom is `satisfies Meta<typeof Component>` for the meta
object and `StoryObj<typeof meta>` for stories — generic over `typeof meta`. Angular's docs consistently
do something different: they write the generic directly over the **component class itself**, not over
`typeof meta`:

```ts
import { Meta, StoryObj } from '@storybook/angular';
import { YourComponent } from './your.component';

const meta: Meta<YourComponent> = { component: YourComponent };
export default meta;

type Story = StoryObj<YourComponent>;
export const Base: Story = {};
```

If you're moving between a React codebase and an Angular one, this is exactly the kind of small
convention mismatch that produces confusing TypeScript errors when you copy-paste a pattern from one to
the other. Angular: generic over the class. Not over `typeof meta`.

**Fourth, and this is the single most load-bearing API in the whole Angular renderer: `moduleMetadata`.**
Angular components frequently can't render alone — they need an Angular *module context*: other
components they use in their templates, services they inject, directives they rely on. `moduleMetadata`
is the decorator that supplies exactly that context to a story or a whole file of stories:

```ts
import { Meta, moduleMetadata, StoryObj } from '@storybook/angular';
import { YourComponent } from './your.component';
import { SharedModule } from '../shared/shared.module';

const meta: Meta<YourComponent> = {
  component: YourComponent,
  decorators: [
    moduleMetadata({
      imports: [SharedModule],       // NgModules OR standalone components go here
      declarations: [],              // components used in the template, if NgModule-style
      providers: [],                 // services this component (or its children) inject
    }),
  ],
};
export default meta;
```

One nuance that trips people up: **standalone components go in `imports`, not `declarations`.** Angular's
newer standalone-component model doesn't need to be "declared" in a module the way classic NgModule-based
components do — they're self-contained and get *imported* like a module would be. If a component you
depend on refuses to render and you're getting an "unknown element" or similar template error, the fastest
diagnostic question is: is the missing thing standalone (needs `imports`) or classic (needs
`declarations`)? `moduleMetadata` can be applied at three levels — on `meta` (every story in the file
inherits it), on an individual story (just that one state), or globally in `preview.ts` (every story in
the whole Storybook, which we'll cover properly in rung 5).

**Fifth: `applicationConfig`, for a distinct and narrower job — root-level, application-scoped
providers.** Modern Angular has a category of providers that must exist at the *application root*, not
merely somewhere in a component's injector tree — the textbook example is
`provideAnimationsAsync()` for animations, or `provideHttpClient()`. `applicationConfig` is the decorator
for exactly that:

```ts
import { type Meta, applicationConfig } from '@storybook/angular-vite';
import { provideAnimationsAsync } from '@angular/platform-browser/animations/async';

const meta: Meta<ChipsModule> = {
  component: ChipsModule,
  decorators: [applicationConfig({ providers: [provideAnimationsAsync()] })],
};
```

A subtlety worth knowing because it will otherwise surprise you: `applicationConfig` can also be applied
*per-story*, from inside a `render` function, by returning an `applicationConfig` key — and when you do
that, the per-story providers **merge with** the meta-level ones rather than replacing them. That's
different from how many other Storybook mechanisms work (where story-level typically overrides
meta-level), so don't assume "more specific wins outright" here — assume "more specific adds to."

**Sixth: `componentWrapperDecorator`, for wrapping the rendered output in surrounding markup.** Sometimes
you don't need Angular module wiring at all — you just need visual wrapping, like margin around the
component so it doesn't render flush against the Storybook canvas edge, or a parent component that
supplies layout. Two forms exist. A template-string form, where you get the rendered story as a string
and wrap it:

```ts
componentWrapperDecorator((story) => `<div style="margin: 3em">${story}</div>`)
```

And a component-reference form, where you pass an actual Angular component that itself contains
`<ng-content>` somewhere in its template, and your story gets projected into that slot:

```ts
componentWrapperDecorator(ParentComponent) // ParentComponent's template includes <ng-content>
```

**Seventh: the custom-render escape hatch, and `argsToTemplate`.** CSF3's automatic rendering (rung 2)
covers the common case, but sometimes you need a bespoke template — say, your component only makes sense
nested inside another element, like a button inside an alert banner. When you write a custom `render`
function for an Angular story, you return `{ props, template }`, and the documented, recommended pattern
for wiring your args into that hand-written template is `argsToTemplate`:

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

Why not just inline the values as string literals into the template yourself? Because `argsToTemplate`
generates Angular property bindings — `[label]="label"` style — that point at the *template variables*
Storybook wires up from `props`, rather than baking literal values into a static string. That means if
someone changes this story's args later (by hand, or live through the Controls panel covered in rung 4),
the rendered output updates reactively, the same way it would for an auto-rendered story. If you'd
inlined literal strings instead, editing controls would silently do nothing, and you'd spend a confusing
ten minutes wondering why your story ignores the args panel.

**Eighth: what args actually mean for an Angular component.** The official framing is that args are
"equivalent to React props, Angular inputs and outputs" — meaning when you set `args: { label: 'Save' }`
on a story, Storybook is setting the component's `@Input()` for `label`; when a component has an
`@Output()` event emitter, args can also supply a handler for it. Changing an arg — whether you edit the
story file or move a slider in the live Controls UI — causes Storybook to re-render the component with
the new input bindings.

**Ninth: docs and controls inference use Compodoc, not react-docgen.** This is a real, sometimes painful
difference from the React renderer. React's Storybook typically infers a component's prop table and
appropriate control widgets (checkbox for booleans, dropdown for a union of string literals, etc.) by
statically analyzing the component's TypeScript with `react-docgen`. Angular has no equivalent built in —
instead, the Angular renderer leans on **Compodoc**, a separate static-analysis tool that reads your
JSDoc comments on `@Input()`/`@Output()` properties and produces the documentation model Storybook's
Controls addon consumes. You enable it in `angular.json`, on the storybook builder's options:

```json
"options": {
  "compodoc": true,
  "compodocArgs": ["-e", "json", "-d", "."]
}
```

Without Compodoc turned on, argType inference for Angular components is thin — you'll frequently need to
hand-author `argTypes` yourself rather than relying on automatic inference, which is a meaningfully
different workflow from what a React developer coming into an Angular codebase might expect. If you ever
see an Angular story where Controls shows every input as a generic text box instead of the right widget
type, the first thing to check is whether Compodoc is wired up and whether the component's inputs
actually carry the JSDoc comments Compodoc needs to read.

There's one more honestly-uncertain area worth naming before we move on, precisely because you're likely
to hit it: **Angular's newer signal-based inputs** — `input()`, `model()`, `output()` as functions rather
than decorators. I could not verify current, 2026-era behavior here from a primary Storybook 10 doc page;
what I found were older GitHub issues (from the 8.x era) reporting that Compodoc struggles to extract
type information from signal-based inputs, causing Controls to fall back to a plain string field, and
that typing `StoryObj` over a component using signal inputs was awkward. Whether this friction has been
resolved by 10.5.5 plus `angular-vite` is not something I can assert either way — if you're working with
signal inputs and Controls looks wrong, don't assume it's your mistake; it may be a known rough edge.

---

## Rung 4: Args, Controls, and Designing the Story API

Rung 2 introduced args as "the input data for a story." Now let's treat args as what they really are:
the *public API of your component, as seen from the workshop*, and talk about how to design that API
deliberately rather than accidentally.

**Controls** is the addon that turns args into a live editing panel. Every arg you define gets an
inferred (or hand-specified) `argType`, which determines what widget appears — a checkbox for a boolean,
a color swatch for something that looks like a color, a dropdown for a union of string literals, a
free-text box otherwise. A developer, designer, or PM opens a story in Storybook, sees the Controls
panel, and can drag a slider or flip a checkbox and watch the component update live, in the browser, with
zero code changes. This is often the single most persuasive demo you can give a non-engineer about why
Storybook is worth having: they get to *play* with a component's states themselves instead of asking an
engineer to show them each one.

But the value of Controls is entirely bounded by how well the component's arg surface is *designed*, and
this is where treating args as an API pays off. A few concrete habits:

**Give every meaningfully-different state its own named story, rather than relying on Controls alone to
discover it.** Controls is great for *exploring* a continuous or loosely-bounded space (try every color,
try a very long string), but it's a poor substitute for deliberately naming the states that matter to your
team — `Disabled`, `WithValidationError`, `LoadingWithNoData`. A story name is documentation. It shows up
verbatim in the sidebar and in any exported docs (rung 6), and it shows up as a distinct, individually
diffable unit if you wire up visual regression testing (rung 10's Chromatic material). "Someone can find
it by fiddling with Controls" is not the same as "this state is a first-class, named, trackable thing."

**Constrain the argType wherever the real component is constrained.** If a `variant` prop only accepts
`'primary' | 'secondary' | 'danger'`, make sure that shows up as a dropdown of exactly those three values,
not a free-text field. This isn't just cosmetic — it's the difference between Controls teaching someone
the real contract of the component versus Controls implicitly encouraging someone to type an invalid value
and get confused when nothing looks right.

**Use `args` inheritance deliberately.** Recall from rung 2 that args set on `meta` become defaults every
story in the file inherits unless overridden. This is a genuine design tool: put your most "boring, base
case" args on `meta`, and let each story override only the one or two fields that make it different. This
does two things — it keeps each story small and readable (you can see at a glance exactly what's
*different* about the `Disabled` story versus the base case), and it means when you add a new required
prop to the component, you often only have to update it in one place (`meta`'s args) rather than in every
individual story.

**Separate "what varies for interesting design reasons" from "what varies for implementation-detail
reasons."** Not everything a component technically accepts deserves to be an arg surfaced in Controls. An
internal `data-testid` prop, for instance, is real, but exposing it in Controls just adds noise to a panel
a designer is trying to use to explore visual states. You can mark an argType with table visibility
options to hide it from the generated docs/controls table while still technically supporting it — the
point is that the story API, like any API, benefits from curating what's front-and-center versus what's
just plumbing.

Think of the relationship this way: a component's actual TypeScript interface is the *ground truth* of
what it accepts. The story's `args` and `argTypes` are a second, *curated* layer on top of that ground
truth — a layer whose entire purpose is to make the important states discoverable and the important
knobs turnable, for an audience that includes people who will never open the component's source file.
Designing that layer well is a real skill, and it's the difference between a Storybook instance that
feels like a genuinely useful product-design tool versus one that feels like a pile of raw prop dumps
nobody wants to navigate.

One Angular-specific wrinkle to carry forward from rung 3: because Controls' automatic inference for
Angular depends on Compodoc reading your JSDoc comments, "designing the args API well" in an Angular
project has a very concrete, very mechanical first step that React developers might not expect — write
real JSDoc comments on your `@Input()`/`@Output()` properties. A prop with no comment and a vague type
will produce a vague, unhelpful control. A prop with a one-line doc comment and a properly narrowed type
(a union of string literals instead of `string`) will produce a control that actually teaches the
component's contract.

---

## Rung 5: Decorators, Parameters, and Global Context

Two more concepts to add to the toolkit, and both exist to answer the same underlying question: how do
you supply context or configuration to stories *without* repeating yourself in every single story file?

**Decorators** wrap a story's rendered output in something else — additional markup, a provider, extra
styling — and you've already met the Angular-specific ones in rung 3: `moduleMetadata`,
`applicationConfig`, `componentWrapperDecorator`. The generalizable idea, independent of framework, is
that a decorator is a function that takes "the story" and returns something that wraps it, and decorators
can be applied at three levels: on an individual story (narrowest), on `meta` for a whole file (broader),
or globally in `preview.ts` (broadest — applies to *every* story in the entire Storybook instance).

That third level — global — is worth dwelling on, because it's the mechanism that turns Storybook from
"a bunch of independent component demos" into something that consistently reflects your actual
application shell. If every real page in your app is wrapped in a theme provider, a router, and an
authentication context, and your stories aren't, then every component you look at in Storybook is subtly
lying to you about how it actually renders in production — wrong fonts, wrong spacing, wrong colors,
missing router-dependent behavior. The fix is to put that wrapping in `preview.ts` once, as a global
decorator (via `moduleMetadata` at the preview level, for Angular, supplying the shared module every real
page gets), so every story automatically gets the same baseline context the real app provides, without
each individual story file having to remember to do it.

**Parameters** are the sibling concept, and the distinction to hold onto is: decorators change *how a
story is wrapped/rendered*, parameters are *static, arbitrary metadata attached to a story that addons
read to change their own behavior*. Storybook itself doesn't interpret most parameters directly — an
addon reads them. The `chromatic` parameter you'll meet in rung 10 (`parameters: { chromatic: { modes:
{...} } }`) is a perfect example: Storybook core doesn't know what "modes" means, but the Chromatic addon
does, and it reads that parameter to decide how many snapshots to take of a given story. Parameters, like
decorators, stack across the same three levels — story, meta, and global `preview.ts` — which means you
can set a sensible Chromatic default globally and override it only for the specific stories that need
something different.

**Config file shapes**, so you know where all of this actually lives on disk: `.storybook/main.ts` is
where you declare which files count as stories (`stories`), which addons are installed (`addons`), and
which framework/renderer is in use (`framework: { name, options }`) — this is also where the
`compodoc`/`compodocArgs` builder options from rung 3 get configured, on the Angular CLI builder side, not
in `main.ts` itself. `.storybook/preview.ts` is where global-level `parameters`, `decorators`,
`globalTypes`, `initialGlobals`, and `tags` live — this is the file that establishes the baseline every
single story in the project inherits. There's also an optional `.storybook/preview-head.html` for
injecting raw HTML (like a font `<link>` tag or an analytics script) into the document head of every
story render.

**Global context** deserves its own explicit mention, distinct from parameters, because it introduces the
concept of **globals** — values that live outside any individual story and are meant to be toggled by a
person browsing Storybook, not set per-story by the component author. The classic example is a
light/dark theme toggle or a locale switcher that appears as a toolbar control at the top of the
Storybook UI: it's not "part of" any one story's args, it's a cross-cutting piece of state that affects
how *every* story currently on screen renders, and it persists as you navigate between stories. You
declare the possible values via `globalTypes` in `preview.ts`, set a default via `initialGlobals`, and
then a decorator typically reads the current global value (via a helper Storybook provides) and adjusts
its wrapping behavior accordingly — e.g., choosing which theme provider to wrap the story in based on the
currently-selected global. This "globals plus a decorator that reads them" pattern is not a one-off trick
— it is literally the same mechanism Chromatic's "modes" feature (rung 10) is built on top of, so
understanding it well here pays off directly later.

Putting decorators, parameters, and globals together, the mental model is: **decorators change the
render, parameters configure addons, globals are shared toggleable state that decorators typically read
from** — and all three follow the same "story overrides meta overrides global" stacking rule (with the
one Angular-specific exception you already learned in rung 3, that `applicationConfig` merges rather than
overrides across levels).

---

## Rung 6: Documentation Designers and PMs Actually Read

Everything up to this point has mostly served engineers directly staring at component code. This rung is
about the audience that never opens your source files at all — designers doing visual QA, product
managers checking that a feature matches the spec, new engineers onboarding onto a codebase they don't
know yet. For that audience, a sidebar full of live, interactive stories is already valuable, but it's not
*documentation* — there's no prose explaining what the component is for, no prop table summarizing the
whole contract at a glance, no usage guidance.

**Autodocs** is the mechanism that generates exactly that: a documentation page per component, assembled
automatically from the same information Storybook already has — the component's stories (rendered live,
right there in the doc page), its inferred prop table (built from the same argType inference discussed in
rungs 3-4), and any JSDoc/doc-comments attached to the component or its stories. You opt a component into
this by adding the tag `tags: ['autodocs']` — set it on `meta` for one component, on a single story, or
globally in `preview.ts` so every component gets a docs page by default. If you've turned it on globally
but want to exempt a specific component (maybe it's internal-only, or genuinely not ready for a wider
audience yet), you opt it back out with `tags: ['!autodocs']`.

There's a real gotcha here worth internalizing early, because it silently breaks a lot of tutorials copied
from older material: **as of Storybook 9 and carried into 10, documentation support is no longer bundled
by default.** In earlier Storybook generations, an "essentials" addon bundle quietly included docs
support along with several other common addons. That essentials bundle was dismantled, and
`@storybook/addon-docs` now has to be installed explicitly:

```
npx storybook add @storybook/addon-docs
```

If you inherit a project where `tags: ['autodocs']` is present in the code but no docs pages are actually
showing up in the running Storybook, the first thing to check is not your tag syntax — it's whether
`@storybook/addon-docs` is actually installed and listed in `main.ts`'s `addons` array. This is exactly
the kind of "worked in the tutorial, silently doesn't work here" trap that stale blog posts and outdated
onboarding docs will walk people straight into.

**MDX** is the other half of the documentation story, for situations where auto-generated docs aren't
enough — when you genuinely need hand-written prose: a "why this component exists and when to use it
instead of that other similar one" explanation, a migration guide from an older version of the
component, or usage guidelines that simply can't be inferred from prop types. MDX files mix Markdown
prose with embedded JSX-like syntax that can pull in and render live stories inline, so a hand-written
doc page can still show the actual interactive component rather than just static prose and screenshots.
The trade-off to be honest about: autodocs is nearly free — you get a reasonable doc page for the cost of
one tag — while hand-written MDX takes deliberate authoring time. The practical default for most teams is
autodocs everywhere by default, with hand-written MDX reserved for the small set of components that are
genuinely confusing enough, or important enough, to justify the extra writing.

Why does any of this matter enough to be its own rung, rather than a footnote under Controls? Because
documentation is the layer that determines whether Storybook actually gets *used* by anyone outside the
engineering team that built it. A workshop full of beautifully isolated components that only engineers
know how to navigate is a nice engineering artifact; a workshop with searchable, readable docs pages that
a designer can link a PM to during a review is an actual cross-functional product. The entire justification
for treating Storybook as a "governed product" in rung 10 rests on documentation quality being good enough
that non-engineers keep coming back to it.

---

## Rung 7: The Accessibility Addon

Accessibility bugs are the textbook example of the "edge case that rots silently" problem from rung 1.
Contrast is fine when a designer picks the color in Figma, then a later change to a shared token makes
text nearly invisible against its background — and nobody notices, because nobody was specifically
looking for it, because looking for it requires specialized tooling and deliberate habit, not just eyes.
`@storybook/addon-a11y` closes exactly that gap by running automated accessibility scanning (built on
axe-core, the same underlying engine used across the industry for automated a11y checks) against every
story, automatically, every time you view it.

The mental model: since every component state is already isolated and rendered as a story (rung 1's core
insight), you already have, for free, the exact substrate automated a11y scanning wants — a clean,
isolated DOM tree for one component in one specific state, with no surrounding application noise to
confuse the scanner or produce false positives from unrelated parts of the page. Open any story with the
addon installed, and you get a panel showing violations, passes, and incomplete checks, generated by
scanning that exact rendered output.

A meaningfully important, verified recent change: Storybook 9 removed the old `manual` parameter (which
previously let you opt a story out of automatic scanning and only run the check on demand) and replaced
the way you scope which part of the DOM gets scanned — the old `element` parameter was replaced by a
`context` parameter that uses axe-core's own Context API for scoping. There's also a new
`globals.a11y.manual` global, which is the more modern way to control manual-vs-automatic scanning
behavior. If you're reading an older tutorial or an older codebase and see the `manual` parameter or an
`element` parameter on a11y config, that's stale relative to the current API — the concept survived
(you can still scope scans and still opt into manual-only checking) but the exact keys changed.

Why does this belong in the same "workshop" story as everything else, rather than being a bolt-on
afterthought? Because it reinforces the central thesis of this whole course: once you've paid the cost of
isolating every component state as a named, renderable story, you unlock automated tooling that would
otherwise be impractical to run against a live, moving application. Automated a11y scanning against a
live production app is noisy and hard to act on — violations get buried in dynamic content, third-party
widgets, and constantly-changing DOM. Automated a11y scanning against a stable catalog of isolated,
individually-named component states is precise: a violation on the `Disabled` story of the `Button`
component tells you exactly which component, in exactly which state, has exactly which problem — actionable
in a way a page-level scan rarely is.

This addon also foreshadows a distinction that matters a lot by rung 10: accessibility testing here is one
of *three* categories of automated checking that Storybook Test (introduced with v9) unifies under one
Vitest-powered testing story — visual, interaction, and accessibility — all running against the same
underlying substrate of stories. We'll get the interaction half of that story properly in rung 8, and see
how the three come together operationally in rungs 9-10.

---

## Rung 8: Play Functions, Interaction Tests, and the Test Runner

Everything so far has been about *looking* at component states — rendering them, documenting them,
scanning them for accessibility problems. This rung is about *acting* on them: simulating a real user
clicking, typing, and dragging, then asserting the component responded correctly, all inside a story.

A **play function** is a function you attach to a story that runs automatically after the story renders,
and it's given tools to interact with the rendered DOM and make assertions against it. The current import
surface for those tools is the `storybook/test` package (this is a renamed/relocated path — an earlier
package called `@storybook/test` is now frozen and superseded by importing directly from `storybook/test`,
part of the broader import-path consolidation that happened across Storybook 9 and 10, where several
previously-separate packages moved under the `storybook/` namespace). From `storybook/test` you get
`userEvent` (for simulating real user actions like clicks, typing, and hovering), `expect` (assertions,
in the same spirit as Jest/Vitest matchers), `within` (for scoping your DOM queries to the rendered
component rather than the whole document), and `fn` (for creating mock/spy functions you can assert were
called).

Conceptually, here's what a play function is doing: it's the same kind of thing a testing-library-style
integration test does — find an element, simulate a real interaction, assert the resulting state — except
it's attached directly to the story that already defines the exact setup (the args, the decorators, the
module context) needed for that component to render correctly. You don't need a separate test file that
duplicates the "how do I even construct this component" setup work the story has already done; the story
*is* the setup, and the play function is the test that runs against it.

Why does this matter enough to be a whole rung, rather than a footnote to Controls? Because it's the
mechanism that turns a documentation catalog into an actual regression-test suite, without writing a
second, parallel set of test files that inevitably drift out of sync with the stories they're meant to
mirror. If your button component's `Disabled` story already exists and already sets up the disabled prop
correctly, attaching a play function that clicks the button and asserts the click handler was *not*
called is nearly free — you're reusing 100% of the setup work that already existed for documentation
purposes.

This is also the concrete, verified reason Storybook increasingly describes itself as a testing tool and
not merely a documentation tool: **Storybook Test**, introduced in v9, is a unified, Vitest-powered
testing story that covers interaction tests (play functions, exactly as described here), accessibility
tests (the axe-core scanning from rung 7), and visual tests (Chromatic, coming properly in rung 10) — all
as facets of the same underlying stories, rather than three disconnected tools you'd otherwise have to
wire up separately. Alongside it came a Test Widget in the Storybook UI itself, offering watch mode,
coverage reporting, and the ability to generate or edit stories directly from the interface.

One more piece of machinery worth knowing about by name, because it's the thing that actually runs your
play functions in CI rather than requiring a human to click through every story by hand: the **test
runner**. Historically this was a standalone package, `@storybook/test-runner`, which turns your entire
Storybook build into a Playwright-driven test suite — it visits every story, waits for it to render, runs
any attached play function, and reports pass/fail, all headlessly. The important, verified, current fact
here: the docs now carry an explicit superseded notice for `@storybook/test-runner`, stating "the test
runner has been superseded by the Vitest addon," with a direct recommendation to use the Vitest addon
instead on any Vite-powered framework. Since Angular can now run on Vite via `@storybook/angular-vite`
(rung 3), this recommendation is directly relevant to Angular projects making the jump to the newer
package — moving from `@storybook/angular` to `@storybook/angular-vite` isn't just about build speed, it
also puts you on the supported path toward the modern, Vitest-addon-based way of actually executing your
interaction tests in CI, rather than the older, now-superseded test-runner package.

Hold onto this rung's core idea tightly, because it's the load-bearing concept for rung 10's governance
discussion: once interaction tests live *inside* stories and run automatically through the Vitest addon,
"does this component still behave correctly" stops being a question you answer by manual QA clicking
through a staging environment, and becomes a question CI can answer on every single pull request,
automatically, the same way unit tests do.

---

## Rung 9: Inheriting and Upgrading a Drifted Storybook

Everything above describes Storybook working well. Realistically, you will frequently inherit a Storybook
instance that has drifted — stories that don't match the current component API, addons that were never
updated, a config file written for a two-major-versions-ago release. This rung is about diagnosing and
fixing that situation methodically, rather than starting a rewrite out of frustration.

**Start by establishing which major version you're actually on**, because the fixes differ substantially
between eras. Two verified breaking-change waves matter most:

**Storybook 9** was the bigger, more consequential break, and it's the one most stale blog posts and
half-remembered tutorials miss entirely. It required Node 20+, TypeScript 4.9+, and modern package
managers (npm v10+, yarn v4+, pnpm v9+). Config files (`.storybook/main.*`) had to become valid ESM —
CommonJS globals like `require`, `__dirname`, and `__filename` stopped working, and relative imports
needed explicit file extensions. Framework minimum versions were raised across the board, and for Angular
specifically: **Angular 18 or newer became the floor, with 15 through 17 dropped.** If you inherit a
project pinned to an Angular version below 18 and it's also on a pre-9 Storybook, upgrading Storybook
without first (or simultaneously) addressing the Angular version is not going to work — that's the first
compatibility check to make, before touching a single config file. v9 also introduced Storybook Test
(rung 8's unified interaction/a11y/visual testing story) and story globals (per-story theme/viewport/locale
context) as new capabilities, meaning a pre-9 codebase won't have these mechanisms available at all yet,
which matters if you're trying to adopt play functions or Chromatic modes on an old install — you may
need the version bump before those patterns are even possible.

**Storybook 10** was a comparatively narrow break by design: the Storybook team states it plainly — the
*sole* breaking change is that Storybook became **ESM-only**, with CommonJS support fully removed (on top
of already going ESM-first in 9), cutting install size further. From the migration notes: your
`tsconfig.json` needs a `moduleResolution` setting that supports the "types" condition — specifically
`bundler`, `node16`, or `nodenext` — and any local addon paths, along with `core.builder` paths, need to be
fully resolved using `import.meta.resolve()` rather than relative string paths. If you're only building
components and stories (not building custom Storybook addons yourself), the addon-path and manager-UI
component churn documented for 10.0 (things like `IconButton` being deprecated in favor of `Button
variant="ghost"`, or several Tabs-related components being consolidated into a new `TabsView`) generally
won't affect you directly — that churn matters to people extending Storybook's own UI, not to people
authoring stories for their components.

**A genuinely useful diagnostic habit when facing an unfamiliar, possibly-drifted Storybook:** check
`package.json` for exactly which Storybook-family packages are installed and at what versions, then
cross-reference against what you now know. If you see `@storybook/addon-essentials` anywhere, that's an
immediate, unambiguous signal you're on pre-9 code — that package was dismantled during the 8-to-9
transition and its constituent pieces (actions, controls, interactions, viewport, backgrounds, measure,
outline, toolbars, highlight) were folded directly into core. If you see `@storybook/test` (rather than
`storybook/test`) being imported in play functions, that's likewise a pre-9-and-not-yet-migrated signal —
`@storybook/test` is frozen at an old version, and the current path is `storybook/test`. If docs pages
have silently stopped rendering after an upgrade, check whether `@storybook/addon-docs` is explicitly
installed — remember from rung 6 that docs are no longer bundled automatically as of v9.

**The single most valuable practical move when inheriting drift**, beyond reading migration notes line by
line, is to actually run the official upgrade tooling rather than hand-editing config files against
guesswork — Storybook ships automated migration assistance specifically because the team knows in
practice most breaking changes are mechanical and codemod-able, not conceptual. Treat manual, from-scratch
config rewrites as a last resort for the handful of genuinely conceptual changes (like the Angular version
floor, or the ESM-only requirement), not the default approach for every single line of drift.

One honest caveat worth carrying into any real upgrade: I found two different, non-matching numbers for
Storybook 10's exact Node.js floor from two different primary-feeling sources — the 10.0 blog post says
one thing, the MIGRATION.md file's 9-to-10 section says something narrower. Don't repeat a single precise
Node version number as gospel without checking your actual project's MIGRATION.md at the specific version
you're targeting; treat "recent-ish Node 20 or Node 22" as directionally safe, and verify the exact floor
against the docs for your target version before committing to a CI runtime change.

---

## Rung 10: Running Storybook as a Governed Product

Every prior rung built a capability: isolated component rendering, a documented args API, shared global
context, human-readable docs, automated a11y scanning, automated interaction testing. This final rung is
about the organizational layer on top of all of that — treating Storybook not as "a tool an engineer
occasionally opens" but as a governed product with its own CI gates, review process, and cost model that
a whole team, including designers and PMs, depends on.

The centerpiece of that governance, in most real setups, is **Chromatic** — a hosted service, built by
the Storybook team, that takes your built Storybook, renders every story in real cloud browsers, and
manages the entire visual-regression and human-review workflow around it. The CLI package is literally
named `chromatic` (current version 18.1.0, verified on npm), installed as a dev dependency and invoked
as `npx chromatic --project-token <token>`.

**The core snapshot/baseline model:** every story, in every browser and viewport and "mode" you've
configured (more on modes below), gets a **snapshot** captured on each Chromatic build. Each snapshot is
compared against its **baseline** — the most recent snapshot of that exact same story that a human
explicitly accepted. When a visual diff shows up, a human has to make a call: **accept** it (meaning "yes,
this is an intentional change," and the new render becomes the baseline going forward) or **deny** it
(meaning "this is a regression," flagged for a fix). Baselines are tracked per Git branch and reconciled
through actual Git ancestry, not just by story name in isolation.

**Two genuinely distinct workflows sit on top of that snapshot model, and conflating them is probably the
single most common mistake people make describing Chromatic:**

**UI Tests** is the automated regression guard — its job is to catch *unintentional* bugs by comparing
the current build against the stored baseline. It's not only visual: it also covers interaction tests
(the play functions from rung 8, actually executed and checked for failures) and accessibility tests (the
axe-core violations from rung 7), all bundled under one "did anything break" check.

**UI Review** is a different thing entirely: it's a human-collaboration layer for *intentional* design
changes, meant to happen before a PR merges. Rather than diffing against a stored baseline, UI Review
diffs the latest commit on a PR branch against the **merge base** — the shared ancestor commit between
the PR branch and whatever it's targeting — which is exactly what you want when reviewing "everything
this PR actually changed," not "everything that's different from some older baseline that might include
unrelated prior work." UI Review lets you assign specific reviewers, tracks change requests as a
checklist, and requires every assigned reviewer's approval before the review counts as passed. Chromatic's
own stated guidance is to adopt UI Review *later* in a team's maturity curve — once baselines are already
approved and UI Tests are consistently green — rather than turning both workflows on simultaneously from
day one and overwhelming a team with two unfamiliar review surfaces at once.

**TurboSnap** is the mechanism that keeps this affordable and fast at scale, and it directly rewards the
architectural discipline from earlier rungs. It analyzes your Git history together with your bundler's
actual dependency graph (Webpack or Vite) to figure out precisely which story files are genuinely affected
by a given commit, then captures fresh snapshots only for those and *copies* forward the baseline for
everything else — enabled via the `--only-changed` flag (or `onlyChanged` in config). It's marketed as
cutting snapshot usage by up to roughly 80% on typical codebases. Billing reflects the distinction
directly: a freshly-captured snapshot costs one billed snapshot, while a copied "turbosnap" costs only 0.2
of one. TurboSnap falls back to a full rebuild — capturing everything fresh, no copying — under several
specific conditions: `package.json` changing without a matching, valid lockfile; any change to Storybook's
own configuration; any change to a file that `preview.js` imports (which is exactly why a documented
tuning tip is to audit `preview.js` for global decorators pulled in from broad barrel-file imports — a
barrel import can make TurboSnap think nearly everything changed, even when only one unrelated file did);
changes to static folder contents; changes to files named via `--externals`; explicit use of
`--force-rebuild`; infrastructure upgrades; or a newly added browser target. The practical lesson: keeping
lockfiles present and actually in sync with `package.json`, and keeping `preview.js`'s import graph lean,
is not just tidiness — it's a direct lever on your CI bill and CI speed.

**Modes** let a single story be snapshotted under several different global configurations at once — dark
theme at desktop width, light theme at mobile width, and so on — and this is the direct payoff of
understanding globals from rung 5, because modes are built on exactly that same "globals plus a decorator
that reads them" mechanism. You define the set of modes once, conventionally in a `.storybook/modes.ts`
file:

```ts
export const allModes = {
  'dark desktop': { theme: 'dark', viewport: 'large' },
  'light mobile': { theme: 'light', viewport: 'small' },
} as const;
```

and apply them via the `chromatic` parameter — `parameters: { chromatic: { modes: { ... } } }` — at
whatever level makes sense (a single story, a whole component's `meta`, or globally in `preview.ts`).
Modes stack and merge across those levels rather than one level overriding another. Two operational
details that matter once you're actually running this in production: each mode gets its own **independent
baseline and independent approval** — meaning approving "dark desktop" for a component doesn't approve
"light mobile," they're tracked entirely separately, keyed on the mode's *name*. Following directly from
that: **renaming a mode orphans its existing baseline and starts a fresh one from scratch** — so a
seemingly-harmless rename in `modes.ts` has the very real, easy-to-miss side effect of making an entire
category of previously-approved snapshots look brand new and unapproved on the next build. And because
each active mode multiplies the snapshot count for every story it applies to, turning on a broad set of
modes globally is a direct, multiplicative cost decision, not a free convenience toggle.

**Wiring this into CI, concretely:** set `CHROMATIC_PROJECT_TOKEN` as a CI secret, keep the `chromatic`
package itself in `devDependencies`, and add a script such as `"chromatic": "chromatic
--exit-zero-on-changes"` to `package.json` — that particular flag matters because without it, Chromatic
would fail the CI build merely because *some* visual diff exists, even before any human has had a chance
to look at it and decide whether it's an intentional change or a regression; with it, the build succeeds
and the diff simply waits for human review. On a GitHub repo linked to Chromatic, every build
automatically posts PR status checks — "UI Tests" and "Storybook Publish" by default, plus "UI Review" if
you've enabled that workflow — and any of those checks can be turned into a hard merge-blocking
requirement via ordinary GitHub branch protection rules, which is the actual mechanism that turns "we have
visual regression testing" into "you literally cannot merge a PR that introduces an unreviewed visual
regression."

A few other genuinely useful CLI flags worth knowing by name, beyond the ones already covered:
`--auto-accept-changes` (useful on a trunk branch like `main`, where you generally trust that whatever
landed there is intentional and don't want to manually re-approve it in Chromatic after the fact),
`--build-script-name` and `--storybook-build-dir` (for pointing Chromatic at a Storybook you've already
built yourself, rather than having the CLI build it fresh), `--only-story-names` and `--skip` (for
narrowing which stories get touched on a given run), `--dry-run` and `--debug` (for troubleshooting
without actually spending a build), `--zip` (upload the build as a compressed archive, faster on large
Storybooks), and `--playwright`/`--cypress` (for driving Chromatic snapshots from an existing end-to-end
test suite rather than from Storybook stories directly). All of this configuration can also live in a
`./chromatic.config.json` file at the project root instead of being passed as CLI flags every time — note
that the config file uses camelCase keys, while the CLI flags themselves are kebab-case, which is an easy
transcription mistake when moving settings from one form to the other.

Two things noted on Chromatic's docs that are worth knowing exist, even though I can't speak to the exact
mechanics: **SteadySnap**, described as a flake-reduction feature that stabilizes rendering by tracking
browser activity, freezing dynamic content, and using burst-capture techniques — genuinely useful if
you're fighting flaky visual diffs caused by animations or async content, though I haven't verified
whether it's on by default or something you opt into. And a documented Chromatic MCP server, meaning
there's at least some tooling for driving Chromatic through the same MCP protocol used elsewhere in
modern AI-assisted workflows — worth a look if you're building agent-driven CI tooling, but not something
I can describe the interface of here.

**Pulling the whole course together:** "governed product" ultimately means every capability from rungs
1 through 9 stops being something one engineer does by hand, occasionally, when they remember to, and
becomes something CI enforces automatically, on every single pull request. A component's states are
isolated and named (rung 1-2), the Angular-specific wiring to render them correctly is in place (rung 3),
their args form a deliberately designed API surface (rung 4), shared context comes from global decorators
and parameters rather than copy-paste (rung 5), non-engineers can read real documentation without asking
an engineer (rung 6), accessibility gets scanned automatically on every story (rung 7), interactions get
tested automatically via play functions (rung 8), and the whole system has a documented, repeatable path
for staying current rather than silently rotting (rung 9). Chromatic's UI Tests and UI Review are simply
the enforcement mechanism that makes all of that continuously true, on every commit, without relying on
anyone's memory or goodwill — which is exactly the opposite of the problem this whole course started
with in rung 1: edge cases that quietly rot because nobody has a fast, automatic way to notice when they
break.

---

That's the full ladder, top to bottom. If anything above was compressed too fast, or you want to go
deeper on one rung specifically — the Angular renderer's provider-merging behavior, how TurboSnap
actually walks the dependency graph, what a real play function looks like end to end — say so and we can
go there next.
