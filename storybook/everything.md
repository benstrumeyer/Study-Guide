Storybook. Everything, in order.

This is every file in this folder joined into one continuous read, in the order to walk through it. Nothing has been removed except code blocks, tables and diagrams, which do not read aloud. The original files are unchanged. Source links are below; the spoken text starts after them.

Source files in order:

1. [Index](https://github.com/benstrumeyer/Study-Guide/blob/main/storybook/_index.md)
2. [Rubric](https://github.com/benstrumeyer/Study-Guide/blob/main/storybook/rubric.md)
3. [Concepts](https://github.com/benstrumeyer/Study-Guide/blob/main/storybook/concepts.md)
4. [High Level Lesson](https://github.com/benstrumeyer/Study-Guide/blob/main/storybook/high-level-lesson.md)
5. [Why A Component Workshop Exists](https://github.com/benstrumeyer/Study-Guide/blob/main/storybook/lessons/L01-why-a-component-workshop-exists.md)
6. [First Story And Csf3](https://github.com/benstrumeyer/Study-Guide/blob/main/storybook/lessons/L02-first-story-and-csf3.md)
7. [The Angular Renderer](https://github.com/benstrumeyer/Study-Guide/blob/main/storybook/lessons/L03-the-angular-renderer.md)
8. [Args Controls And Story Api](https://github.com/benstrumeyer/Study-Guide/blob/main/storybook/lessons/L04-args-controls-and-story-api.md)
9. [Decorators Parameters And Globals](https://github.com/benstrumeyer/Study-Guide/blob/main/storybook/lessons/L05-decorators-parameters-and-globals.md)
10. [Documentation Autodocs And Mdx](https://github.com/benstrumeyer/Study-Guide/blob/main/storybook/lessons/L06-documentation-autodocs-and-mdx.md)
11. [The Accessibility Addon](https://github.com/benstrumeyer/Study-Guide/blob/main/storybook/lessons/L07-the-accessibility-addon.md)
12. [Play Functions And Interaction Tests](https://github.com/benstrumeyer/Study-Guide/blob/main/storybook/lessons/L08-play-functions-and-interaction-tests.md)
13. [Inheriting And Upgrading A Drifted Storybook](https://github.com/benstrumeyer/Study-Guide/blob/main/storybook/lessons/L09-inheriting-and-upgrading-a-drifted-storybook.md)
14. [Storybook As A Governed Product](https://github.com/benstrumeyer/Study-Guide/blob/main/storybook/lessons/L10-storybook-as-a-governed-product.md)
15. [Debug](https://github.com/benstrumeyer/Study-Guide/blob/main/storybook/debug.md)
16. [Tools](https://github.com/benstrumeyer/Study-Guide/blob/main/storybook/tools.md)
17. [Dictionary](https://github.com/benstrumeyer/Study-Guide/blob/main/storybook/dictionary.md)


Part 1. Index.

Storybook, The Component Workshop.
Ten rungs from "why isolate a component at all" to "Storybook as a governed product," with the Angular renderer treated as a first class citizen throughout.

Map.
Rubric (rate yourself 1 10)
Concepts ladder (the route up)
Dictionary (every term)
High level lesson (single file mini course)
Tools (instrument panel)
Debug (playbook)

Lessons.
L01: why a component workshop exists
L02: your first story and CSF3
L03: the Angular renderer specifically
L04: args, controls, and designing the story API
L05: decorators, parameters, and global context
L06: documentation designers and PMs actually read
L07: the accessibility addon
L08: play functions, interaction tests, and the test runner
L09: inheriting and upgrading a drifted Storybook
L10: running Storybook as a governed product


Part 2. Rubric.

Storybook, The Component Workshop: Rate Yourself 1, 10.
Ten observable levels, from "I can open a story" to "I own Storybook as a governed product across an org."

Rate yourself honestly against the observable criteria. If you cannot produce the artifact described, you are not at that level yet. Angular criteria appear from level 3 onward and are load bearing, this ladder assumes Angular is the renderer you are deliberately closing a gap on, while every rung stays true for React and Vue. Verify version and API specific details against the docs for the Storybook major you actually have installed; the current major line is 10.x (storybook 10.5.5 as of 31 Jul 2026, ESM only, Node 20.x/22.x class runtimes).

Level 1, You can navigate and run a Storybook someone else built.
You can start an existing Storybook and find a component in the sidebar by name.
You can explain what "component in isolation" means: the component renders without the app's router, store, or page shell around it.
You can point at the three surfaces in the UI, the canvas, the Controls panel, the Docs tab, and say what each shows.
You know that stories live in files matched by a glob in and that the sidebar hierarchy comes from story titles, not folders alone.
You can articulate the difference between a Storybook and a demo page: a story is a named, reproducible state of one component, checked into the repo.

Level 2, You can write a story file from scratch.
You can author a CSF3 file: a default exported meta object with component, plus named exports typed as StoryObj.
You can add args to a story and see the rendered output change.
You can add to meta and get a generated Docs page, and you know must be explicitly installed in v9+ because was dismantled.
You know a story's name comes from the export identifier unless overridden, and that title on meta controls sidebar placement.
You can distinguish args (inputs to the component) from parameters (configuration for Storybook and its addons).

Level 3, You can bootstrap and drive the Angular renderer without copying blindly.
You know there are two Angular packages, (Webpack 5) and, and you can state which one a given repo uses by reading framework.name in.
You know the Webpack package documents Angular ≥18.0 23.0, and that is the recommended choice for Angular ≥21.
You write Angular story types in the Angular convention, /, rather than copying the React / idiom.
You can use and correctly place a standalone component in imports, not declarations.
You can use for root level provide style functions (e.g. provideAnimationsAsync, provideHttpClient, ) and explain why a missing animations provider breaks a Material story.
You can run Storybook through the Angular CLI builders  when using.

Level 4, You design the story API deliberately, not accidentally.
You can hand author argTypes with an explicit control type (select, boolean, radio, object) instead of accepting whatever was inferred.
You know Angular derives prop tables and control inference from Compodoc, not react docgen, and you can enable it on the Angular builder with and.
You know that without Compodoc, Angular argTypes inference is thin and must be written by hand, and you do not assert that signal inputs (input, model, output) render ideal controls, because that is not something you have verified in your installed version.
You can write a custom render returning and use so bindings stay reactive rather than being inlined as literals.
You can look at a story whose controls are a wall of untyped strings and name exactly which piece of metadata is missing.
You use args to expose the props that matter and hide or lock the ones that do not, treating the Controls panel as a critique of your component's public API.

Level 5, You control global context: decorators, parameters, globals.
You can write a decorator at story, meta, and preview level, and state the order in which they compose.
You can use componentWrapperDecorator in Angular in both forms, a template callback receiving the story string, and a component reference containing.
You can apply moduleMetadata globally in preview.ts so every story gets shared imports and providers, and you can explain the cost of doing so.
You can register a globalTypes toolbar control (theme, locale) and a decorator that reads it, and you know initialGlobals sets the starting value.
You know per story globals exist (theme/viewport/locale context attachable per story, introduced in v9) and can set a story's theme without a bespoke wrapper.
You can state why a heavy global decorator in preview.ts is a liability for build graph based tooling downstream.

Level 6, Your docs are read by non engineers.
You can control autodocs precisely: at meta, story, or preview.ts level, and to opt a component out.
You can write an MDX docs page that composes prose with real stories rather than duplicating code samples in fenced blocks.
You write component and prop descriptions where the tooling actually reads them, for Angular, JSDoc comments consumed by Compodoc.
You can produce a usage page that answers "when do I use this vs that", the question designers and PMs actually arrive with, not just a prop table.
You know and were removed in v9 and do not reach for them.
You can point to a docs page and name who it is for and what decision it helps them make.

Level 7, You find and prove accessibility failures inside stories.
You have installed as a separate package (it is not bundled) and can read its violation output down to the specific axe rule and offending node.
You know the v9 a11y parameter changes: the manual parameter was removed, the element parameter was replaced by context (axe core Context API), and globals.a11y.manual now exists.
You can scope an a11y check to a subtree with context rather than scanning the whole canvas.
You can distinguish a real violation from a false positive caused by the story's isolation (missing landmark, missing page level lang) and handle it deliberately instead of blanket disabling the rule.
You can write a story whose purpose is to expose an a11y failure state (error message not announced, focus trap missing) and prove the fix.
You know axe cannot detect every failure, and you can name categories it misses that still need manual keyboard and screen reader passes.

Level 8, Your stories are tests.
You can write a play function that drives a story after render and assert on the result, importing expect, userEvent, within, and fn from (not the frozen package).
You use fn for spy args so you can assert a component emitted the right output/event.
You can run interaction tests headlessly in CI and read a failure back to the exact step in the play function.
You know is the current Vitest powered test path (renamed from, stabilized in v9, min Vitest 3, Vitest 4 supported in SB 10).
You know carries an explicit superseded notice and that new Vite powered setups should use the Vitest addon, and you can explain what that means for a Webpack based repo.
You can articulate what interaction tests catch that unit tests do not, and where you'd add visual regression (Chromatic snapshots vs baselines) on top.

Level 9, You can inherit a drifted Storybook and make it healthy.
You can audit an unfamiliar in one pass: builder, framework package, story globs, addon list, decorators in preview.ts, and anything patched or vendored.
You can read a main.ts full of removed or merged addons and produce the correct modern equivalent, knowing that actions, controls, interactions, viewport, backgrounds, measure, outline, toolbars, and highlight merged into core, while, and remain separate installs.
You can perform the import migration: becomes, becomes, becomes, becomes, becomes.
You can sequence a major upgrade rather than jumping: you know 9.0 raised Node/TS/package manager floors, required to be valid ESM (no require, dirname, filename), required explicit extensions on relative imports, and raised Angular's floor to 18+; and that 10.0's sole breaking change is ESM only, with tsconfig needing a moduleResolution of bundler/node16/nodenext, local addon paths and core.builder fully resolved via.
You can diagnose a drifted convention layer, not just config: duplicated wrapper components, three competing mock strategies, stories that only render because of a global decorator, titles that no longer match the sidebar taxonomy.
You can decide, and defend, whether to migrate to, based on the project's Angular version and whether it wants the Vitest addon.
You can stage the work so the Storybook is green at every commit, and you can say which stories you deliberately deleted rather than repaired.

Level 10, You run Storybook as a governed product.
You can state Storybook's coverage numerically for your codebase, which components have stories, which states are represented, and where the gaps are load bearing.
You have Storybook building in CI on every PR and can explain what a red build blocks.
You can configure Chromatic as the visual guard: chromatic in devDependencies, CHROMATIC PROJECT TOKEN as a CI secret, a script like, and blocking status checks via branch protection.
You can distinguish UI Tests (automated regression against stored baselines, visual, interaction, a11y) from UI Review (human approval of intentional change, diffed against the PR's merge base), and you adopt UI Review only after baselines are approved and UI Tests are green.
You can tune snapshot cost: TurboSnap via, what forces a full rebuild (Storybook config changes, anything imported by preview.js, static folder changes, package.json without a valid lockfile), and that modes multiply snapshots and each mode carries its own baseline keyed on the mode name.
You have named owners, a contribution convention, and a written answer to "which components must have stories."
You can make the budget argument in both directions: when Storybook earns its cost, and when a team should not adopt it.
You can hand the whole system to another engineer with documentation they can act on without you.

See also: the route up the lessons design systems accessibility testing strategy


Part 3. Concepts.

Storybook, The Component Workshop: The Route Up.
Ten rungs from "why isolate a component at all" to "Storybook as a governed product," with the Angular renderer treated as a first class citizen throughout.

Storybook is a workshop, not a test runner and not a docs site, though it becomes both. You develop a component outside the app, pin its states as named stories, and those stories then feed documentation, accessibility auditing, interaction tests, and visual regression. This ladder builds that stack in dependency order. Angular is given real weight because Angular is where the renderer diverges most sharply from the React examples that dominate every tutorial; React and Vue readers get the same spine with lighter renderer specific detail.

Version specific claims here are pinned to the 10.x line (storybook 10.5.5, 31 Jul 2026). Where a fact is uncertain, notably Angular support for CSF Factories and control inference for signal inputs, the lessons say so rather than guessing.

Rung 1, Beginner Why a Component Workshop Exists.

Cluster: Isolation, and Storybook as the shipped truth artifact

Before any API, the premise: a component developed inside the app is developed inside the app's accidents, its router, its store, its one page that happens to render it. Isolation forces you to name what the component actually needs. A story is a named, reproducible, version controlled state of one component. That artifact is what makes Storybook different from a scratch demo page: it ships, it is reviewable, and it becomes the substrate everything later in this ladder stands on.

Lesson handle: Why a component workshop exists

Unlocks: The ability to argue for Storybook on grounds other than "it looks nice," and to read an existing Storybook as an artifact rather than a toy.

Why it comes first: Every later rung is an investment. If you cannot say what the workshop is for, you cannot say which of those investments your team should make.

Rung 2, Beginner Your First Story and CSF3.

Cluster: Meta, StoryObj, args, argTypes, the autodocs tag

Component Story Format 3 is the canonical authoring surface: a default exported meta and named story exports. args are the component's inputs; argTypes describe them; parameters configure Storybook itself. Adding turns a story file into a documentation page. This rung also establishes the config files you will keep returning to, (stories, addons, framework) and (parameters, decorators, globalTypes, initialGlobals, tags).

Lesson handle: Your first story and CSF3

Unlocks: Authoring stories fluently in any renderer, and reading someone else's story file without guessing.

Why it comes after Rung 1: You now know what a story is for; this is the syntax that expresses it.

Rung 3, Novice The Angular Renderer Specifically.

Cluster: Two packages, moduleMetadata, applicationConfig, standalone components, signal inputs

Angular is the rung where copy pasted React examples stop working. There are now two Angular packages, (Webpack 5, documented for Angular ≥18.0 23.0) and (recommended for Angular ≥21, Vite pipeline via the AnalogJS plugin). Angular stories are typed over the component class ( / ), not over. Two decorators carry most of the weight: moduleMetadata for module injector level imports / declarations / providers, and applicationConfig for root providers like provideAnimationsAsync. Standalone components belong in imports. Signal inputs get an honest treatment: they exist, and their control inference behavior is not something to assert without checking your installed version.

Lesson handle: The Angular renderer

Unlocks: Getting any real Angular component, Material dependent, HTTP dependent, standalone or NgModule based, to actually render in a story.

Why it comes after Rung 2: You need CSF3 shapes before you can see where Angular deviates from them.

Rung 4, Novice Args, Controls, and Designing the Story API.

Cluster: Component API design taste, made visible

Controls are a mirror. A component whose Controls panel is a wall of untyped strings has an under specified public API. This rung is about deliberate argTypes, explicit control types, sensible defaults, hiding what should not be poked, and about where metadata comes from. Angular does not use react docgen; it uses Compodoc, enabled on the Angular builder with and, reading your JSDoc. Custom render functions returning with keep bindings reactive when a bespoke template is unavoidable.

Lesson handle: Args, controls, and the story API

Unlocks: Stories that document intent rather than just rendering pixels, and a feedback loop that improves the component's real API.

Why it comes after Rung 3: Angular's inference story is renderer specific, so you must know which package and builder you are on before you can fix a bad prop table.

Rung 5, Intermediate Decorators, Parameters, and Global Context.

Cluster: Theming, viewports, i18n, and the composition order

Real components need context: a theme, a locale, a viewport, a provider tree. Decorators supply it at story, meta, and preview level, and their composition order matters. Angular adds componentWrapperDecorator in two forms, a template callback around the story string, and a host component containing. globalTypes plus a reading decorator gives you toolbar switches; initialGlobals sets defaults; per story globals (v9+) let a single story pin its own theme or locale. This rung also plants a flag you will trip over at Rung 10: global decorators imported from barrel files in preview.ts over invalidate downstream build graph tooling.

Lesson handle: Decorators, parameters, and global context

Unlocks: Stories that survive contact with a real design system, and one component demonstrated across themes and breakpoints without duplication.

Why it comes after Rung 4: Decorators are how you supply what args cannot; you need to know what belongs in args first.

Rung 6, Intermediate Documentation Designers and PMs Actually Read.

Cluster: Autodocs, MDX, and writing for a non engineering audience

Autodocs is nearly free, on meta, on a story, or globally in preview.ts, with to opt out, but a generated prop table is not documentation. MDX composes prose with live stories so guidance and demonstration never drift apart. The audience question is the real content of this rung: designers arrive with "which of these do I use," PMs with "what can this do," and neither is answered by a table of names. Note that docs are no longer bundled in v9+: is an explicit install.

Lesson handle: Documentation: autodocs and MDX

Unlocks: A Storybook that non engineers open on purpose, which is the difference between adoption and shelfware.

Why it comes after Rung 5: Docs pages render stories with their decorators and globals applied; documenting before context is configured documents the wrong thing.

Rung 7, Intermediate The Accessibility Addon.

Cluster: Finding and proving a11y failures inside stories

runs axe core against the rendered story and reports violations with rule and node. Because stories are isolated states, they are an unusually good place to catch a11y failure, including the states nobody manually navigates to. This rung covers reading violations honestly: scoping with the context parameter (which replaced element in v9), knowing manual was removed and globals.a11y.manual exists, telling a genuine violation from an artifact of isolation, and knowing the categories axe cannot detect at all.

Lesson handle: The accessibility addon

Unlocks: Turning a story library into an a11y audit surface, and proving fixes rather than claiming them.

Why it comes after Rung 6: You need every meaningful state authored and rendering correctly before scanning them is worth anything.

Rung 8, Advanced Play Functions, Interaction Tests, and the Test Runner.

Cluster: Stories that assert, not just render

A play function runs after the story renders and drives it, click, type, assert. With expect, userEvent, within, and fn imported from, a story becomes a test that also remains a browsable artifact. The runner story has moved: (renamed from, stabilized in v9) is the current path, and carries an explicit superseded notice, which matters concretely for a Webpack based repo choosing its route.

Lesson handle: Play functions and interaction tests

Unlocks: Behavior coverage that lives beside the component, and the CI hook that makes stories load bearing rather than decorative.

Why it comes after Rung 7: Interaction tests and a11y checks share the same rendered story substrate; a11y is the cheaper, more mechanical case and teaches you to read story scoped failures first.

Rung 9, Advanced Inheriting and Upgrading a Drifted Storybook.

Cluster: Auditing config, modernizing addons, untangling conventions, migrating majors

This is the rung you will actually be paid for. Most Storybooks are inherited, not authored: pinned to an old major, importing addons that merged into core, carrying three competing mock strategies and a preview.ts nobody understands. This rung is a systematic audit and repair pass, read the framework package and builder, map the addon list against what merged into core versus what is still a separate install, run the import migrations ( becomes and friends), sequence the major upgrades knowing 9.0 raised the ESM/Node/framework floors and 10.0 went ESM only, and untangle the convention drift that config alone will not fix.

Lesson handle: Inheriting and upgrading a drifted Storybook

Unlocks: The ability to take ownership of a Storybook you did not write and leave it green, modern, and coherent.

Why it comes after Rung 8: You cannot judge which stories are worth repairing until you know what a healthy story, a good docs page, an a11y scan, and an interaction test each look like.

Rung 10, Master Running Storybook as a Governed Product.

Cluster: Coverage, adoption, CI, ownership, and the budget argument

A Storybook without governance decays back into the thing described at Rung 9. This rung makes it a product: measured coverage, named owners, a contribution convention, a CI build that blocks, and a visual regression guard. Chromatic supplies the last piece, snapshots compared against human accepted baselines, with UI Tests (automated regression) kept distinct from UI Review (human approval diffed against the merge base), TurboSnap via to control cost, and modes multiplying snapshots with independent baselines per mode name. The final skill is the honest one: knowing when Storybook earns its budget and when it does not.

Lesson handle: Storybook as a governed product

Unlocks: Institutional durability, a Storybook that stays healthy after you stop being the person who cares about it.

Why it comes last: Governance is a decision about a system that already exists and already works. Every prior rung had to be real before the ownership question was answerable.

See also: rate yourself the lessons design systems accessibility frontend architecture tradeoffs testing strategy github actions


Part 4. High Level Lesson.

Storybook, The Component Workshop: A Standalone Mobile Mini Course.

This is a self contained crash course on Storybook, meant to be read (or heard) start to finish in one
sitting, then used as a jumping off point for spoken Q&A. It walks through ten rungs, each building on
the last: why the tool exists at all, how to write your first story, how the Angular renderer in
particular behaves, how args and controls turn a story into a real API, how decorators and parameters
give you shared context, how documentation gets written for people who don't code, how accessibility
gets checked automatically, how play functions turn stories into tests, how you inherit and upgrade a
Storybook that's drifted out of date, and finally how a team runs Storybook as a governed product rather
than a science project. Ask questions out loud as we go, that's the point of this format.

A note on grounding: everywhere a version number, package name, or specific API shape appears below, it
reflects what was verified against the npm registry and official Storybook/Chromatic docs as of the end
of July 2026. The current major line is Storybook 10.x (10.5.5 at time of writing), which shipped its
10.0 release in October 2025. Where something is genuinely unsettled, like whether Angular's newest
CSF syntax has fully landed, I'll say so explicitly rather than guess.

Rung 1: Why a Component Workshop Exists.

Start with the problem Storybook solves, because the tool only makes sense once you feel the problem.

Modern front ends are built out of components, buttons, cards, form fields, modals, nav bars, and
those components get composed into pages, which get composed into an application. The trouble is that
most of the interesting states a component can be in never show up naturally while you're just running
the app. Think about a button component. In the app, on any given day, you'll probably see it in its
default state and maybe its disabled state if you're unlucky. You will almost never see it: loading with
a spinner, showing a validation error, rendered at the extra large size used only in a marketing page,
or receiving an unusually long label that wraps to two lines. Those states exist in the code, someone
wrote the prop, the CSS handles it, but they are invisible unless you go out of your way to force the
application into that exact condition. That usually means seeding specific data, navigating through
several screens, or faking a network failure, just to see one visual state of one component.

This creates two chronic problems. First, development is slow, because every time you touch a
component you have to rebuild the whole app context around it just to look at your change. Second, and
more insidious, edge cases rot. Nobody looks at the error state of the button for six months, someone
changes a shared CSS variable, and the error state silently breaks. Nobody notices until a support ticket
comes in, because nobody had a fast way to see that state in isolation.

Storybook's core idea is embarrassingly simple once you say it: render each component in every
interesting state, in isolation, outside of the application, in a tool built for exactly that purpose.
Each state gets a name and a small file describing how to produce it. Those named states are called
"stories." Collectively, a project's set of stories becomes a living catalog, a workshop where every
component can be pulled off the shelf, in every state anyone bothered to define, without navigating
through the app to get there.

That reframing has consequences that ripple outward, and this is why the remaining nine rungs of this
course exist:
If a component is isolated from the app, you can render its docs and its states somewhere designers
and product managers can browse without cloning the repo. That's rungs 4 and 6.
If a story is just "render this component with these inputs," you can automate interactions against
it, click the button, assert the modal opened, without spinning up the full app or a real backend.
That's rung 8, and it's why Storybook increasingly bills itself as a testing tool, not just a documentation
tool.
If every component's states are enumerated and rendered on demand, you can point automated tooling at
that catalog and have it screenshot every state and diff it against yesterday, catching visual
regressions before a human ever looks. That's the Chromatic material threaded through rungs 6 10.
If a state needs supporting infrastructure to render at all, a router, a theme provider, a mocked
authentication context, a dependency injected service, you need a place to say "these stories need
this scaffolding around them." That's decorators and parameters, rung 5.
And because accessibility bugs are exactly the kind of "edge case" that rots silently, having every
component state rendered in isolation is the perfect substrate for automated a11y scanning. That's
rung 7.

None of this is Angular specific yet, Storybook is framework agnostic in its philosophy, and it ships
official integrations ("renderers") for React, Vue, Svelte, Angular, Web Components, and others. But
Angular has a genuinely different mental model from React (modules vs. hooks, dependency injection,
template syntax), and the Angular renderer has its own vocabulary for solving these problems, which is
why rung 3 gets its own dedicated deep dive.

One more framing point worth sitting with: Storybook is not a replacement for your application. It's a
second, deliberately impoverished runtime for your components, deliberately impoverished because
stripping away the app is exactly what makes isolation possible. Everything from here forward is about
how you feed just enough context back into that impoverished runtime to make each component render
correctly, without dragging the whole app back in.

Rung 2: Your First Story and CSF3.

Let's write an actual story. The current standard way to author stories is called CSF3, Component
Story Format, version 3, and it's just plain JavaScript or TypeScript modules with a specific shape.
There's no special templating language to learn; a story file is a normal ES module that default exports
some metadata about the component, and named exports one function or object per state you want to
capture.

Here's the shape, framework agnostic for a moment before we get Angular specific in rung 3:

Walk through the pieces slowly, because each one is doing a distinct job:

The default export (meta) is metadata about the component as a whole, not about any one state.
It says which component this file is about, and, via title, where this component's stories should
live in the Storybook sidebar's folder tree. Everything you put on meta becomes a default that every
story in the file inherits, unless a story overrides it.

Each named export is one story. The export name (Primary, Disabled) becomes the story's display
name in the sidebar, transformed from PascalCase/camelCase into readable words. This is why the export
name matters, it's not just an internal identifier, it's user facing text in the workshop's navigation.

args is the input data for that particular rendering, think of it as "the props for this specific
state." This is the single most important concept to internalize early, because args are reused
constantly in every later rung: controls (rung 4) read and write args, decorators (rung 5) can inject
values into args, docs (rung 6) render tables generated from args, and play functions (rung 8) can
programmatically change args to simulate user interaction. Args are the story's actual payload; nearly
everything else in Storybook is machinery built around manipulating and displaying args.

Now, why is this called CSF 3 specifically, and why does that number matter to you at all? Storybook's
story format has gone through real evolutions, earlier versions used more verbose "storiesOf" APIs and
render function heavy patterns. CSF3 is the version that let stories become mostly declarative, for
the common case, a story is just an args object, with no render function required at all, because
Storybook can automatically figure out how to render your component from the component reference on
meta plus the args on the story. You only reach for a custom render function when the default
rendering isn't good enough, say, when you need to wrap the component in extra markup that isn't part
of the component itself. We'll hit that exact situation in rung 3, because Angular's argsToTemplate
pattern is precisely for custom renders that still want to stay reactive to args.

There is a next generation authoring style worth knowing about by name even if you don't reach for it yet:
CSF Factories (sometimes called "CSF Next" in discussions). As of Storybook 10.0 this was promoted
from "Experimental" to "Preview" status, but only for React. The Storybook team has said Vue, Angular,
and Web Components support is expected "during the 10.x line," not that it has definitely landed by
10.5.5. I found Angular CSF Factories examples only in the project's next branch documentation, marked
with an experimental flag, that's not the same as being generally available in a released version. So
the honest, current guidance is: write CSF3 for Angular (exactly the Meta/StoryObj shape above,
with the Angular specific twist covered in rung 3), and think of CSF Factories as "coming, not yet the
default for this renderer." If you ever see definePreview/defineMain/ syntax in an
Angular codebase, treat it as bleeding edge and confirm it's intentional before assuming it's the house
standard.

One habit to build immediately: a story file lives next to the component it documents (Button.stories.ts
beside button.component.ts), not in some separate stories folder far from the source. This isn't an
arbitrary convention, it keeps the story in the same code review diff as the component change, which is
the single biggest lever for keeping a Storybook instance from drifting out of sync with reality. We'll
come back to drift, hard, in rung 9.

Rung 3: The Angular Renderer Specifically.

Angular is not just "React with different syntax" underneath, it has NgModules or standalone
components, dependency injection through providers, and a template language distinct from JSX, and the
Angular renderer for Storybook has vocabulary built specifically to bridge those differences. This is
the rung where the framework agnostic story of rung 2 gets its Angular teeth.

First, a genuinely important fact you need to hold onto: there are now two Angular packages. The
long standing one is, built on Webpack 5. The newer one is, which runs its build through the AnalogJS Vite plugin instead. Both are
versioned in lockstep with the rest of Storybook (10.5.5 as of this writing). The official framework
documentation states supports Angular versions 18 up through (but not including) 23,
and explicitly recommends migrating to if your project is on Angular 21 or
newer and you want faster builds plus Vitest addon support. Practically: if you're starting fresh on a
recent Angular version, lean toward; if you inherit an older project already wired to, that's not broken or deprecated, npm shows no deprecation flag on either package, it's just the "not the fastest option anymore" package. The two packages export the same symbols
(moduleMetadata, applicationConfig, Meta, StoryObj), just from different import paths, so switching
between them later is mostly a search and replace on imports rather than a rewrite.

Second: how you actually run it day to day. With, Storybook is wired in as
Angular CLI builders, you run for the dev server and
to produce a static build. You scaffold a new setup with, which detects the project type and wires up the right builder for you.

Third, and this is the detail people get backwards constantly: how you write the type annotations.
Every renderer uses the same Meta/StoryObj utility types, but the generic argument differs by
framework convention. In React, the documented idiom is for the meta
object and for stories, generic over. Angular's docs consistently
do something different: they write the generic directly over the component class itself, not over:

If you're moving between a React codebase and an Angular one, this is exactly the kind of small
convention mismatch that produces confusing TypeScript errors when you copy paste a pattern from one to
the other. Angular: generic over the class. Not over.

Fourth, and this is the single most load bearing API in the whole Angular renderer: moduleMetadata.
Angular components frequently can't render alone, they need an Angular module context: other
components they use in their templates, services they inject, directives they rely on. moduleMetadata
is the decorator that supplies exactly that context to a story or a whole file of stories:

One nuance that trips people up: standalone components go in imports, not declarations. Angular's
newer standalone component model doesn't need to be "declared" in a module the way classic NgModule based
components do, they're self contained and get imported like a module would be. If a component you
depend on refuses to render and you're getting an "unknown element" or similar template error, the fastest
diagnostic question is: is the missing thing standalone (needs imports) or classic (needs
declarations)? moduleMetadata can be applied at three levels, on meta (every story in the file
inherits it), on an individual story (just that one state), or globally in preview.ts (every story in
the whole Storybook, which we'll cover properly in rung 5).

Fifth: applicationConfig, for a distinct and narrower job, root level, application scoped
providers. Modern Angular has a category of providers that must exist at the application root, not
merely somewhere in a component's injector tree, the textbook example is
provideAnimationsAsync for animations, or provideHttpClient. applicationConfig is the decorator
for exactly that:

A subtlety worth knowing because it will otherwise surprise you: applicationConfig can also be applied
per story, from inside a render function, by returning an applicationConfig key, and when you do
that, the per story providers merge with the meta level ones rather than replacing them. That's
different from how many other Storybook mechanisms work (where story level typically overrides
meta level), so don't assume "more specific wins outright" here, assume "more specific adds to."

Sixth: componentWrapperDecorator, for wrapping the rendered output in surrounding markup. Sometimes
you don't need Angular module wiring at all, you just need visual wrapping, like margin around the
component so it doesn't render flush against the Storybook canvas edge, or a parent component that
supplies layout. Two forms exist. A template string form, where you get the rendered story as a string
and wrap it:

And a component reference form, where you pass an actual Angular component that itself contains
somewhere in its template, and your story gets projected into that slot:

Seventh: the custom render escape hatch, and argsToTemplate. CSF3's automatic rendering (rung 2)
covers the common case, but sometimes you need a bespoke template, say, your component only makes sense
nested inside another element, like a button inside an alert banner. When you write a custom render
function for an Angular story, you return, and the documented, recommended pattern
for wiring your args into that hand written template is argsToTemplate:

Why not just inline the values as string literals into the template yourself? Because argsToTemplate
generates Angular property bindings, style, that point at the template variables
Storybook wires up from props, rather than baking literal values into a static string. That means if
someone changes this story's args later (by hand, or live through the Controls panel covered in rung 4),
the rendered output updates reactively, the same way it would for an auto rendered story. If you'd
inlined literal strings instead, editing controls would silently do nothing, and you'd spend a confusing
ten minutes wondering why your story ignores the args panel.

Eighth: what args actually mean for an Angular component. The official framing is that args are
"equivalent to React props, Angular inputs and outputs", meaning when you set
on a story, Storybook is setting the component's for label; when a component has an
event emitter, args can also supply a handler for it. Changing an arg, whether you edit the
story file or move a slider in the live Controls UI, causes Storybook to re render the component with
the new input bindings.

Ninth: docs and controls inference use Compodoc, not react docgen. This is a real, sometimes painful
difference from the React renderer. React's Storybook typically infers a component's prop table and
appropriate control widgets (checkbox for booleans, dropdown for a union of string literals, etc.) by
statically analyzing the component's TypeScript with. Angular has no equivalent built in, instead, the Angular renderer leans on Compodoc, a separate static analysis tool that reads your
JSDoc comments on / properties and produces the documentation model Storybook's
Controls addon consumes. You enable it in angular.json, on the storybook builder's options:

Without Compodoc turned on, argType inference for Angular components is thin, you'll frequently need to
hand author argTypes yourself rather than relying on automatic inference, which is a meaningfully
different workflow from what a React developer coming into an Angular codebase might expect. If you ever
see an Angular story where Controls shows every input as a generic text box instead of the right widget
type, the first thing to check is whether Compodoc is wired up and whether the component's inputs
actually carry the JSDoc comments Compodoc needs to read.

There's one more honestly uncertain area worth naming before we move on, precisely because you're likely
to hit it: Angular's newer signal based inputs, input, model, output as functions rather
than decorators. I could not verify current, 2026 era behavior here from a primary Storybook 10 doc page;
what I found were older GitHub issues (from the 8.x era) reporting that Compodoc struggles to extract
type information from signal based inputs, causing Controls to fall back to a plain string field, and
that typing StoryObj over a component using signal inputs was awkward. Whether this friction has been
resolved by 10.5.5 plus is not something I can assert either way, if you're working with
signal inputs and Controls looks wrong, don't assume it's your mistake; it may be a known rough edge.

Rung 4: Args, Controls, and Designing the Story API.

Rung 2 introduced args as "the input data for a story." Now let's treat args as what they really are:
the public API of your component, as seen from the workshop, and talk about how to design that API
deliberately rather than accidentally.

Controls is the addon that turns args into a live editing panel. Every arg you define gets an
inferred (or hand specified) argType, which determines what widget appears, a checkbox for a boolean,
a color swatch for something that looks like a color, a dropdown for a union of string literals, a
free text box otherwise. A developer, designer, or PM opens a story in Storybook, sees the Controls
panel, and can drag a slider or flip a checkbox and watch the component update live, in the browser, with
zero code changes. This is often the single most persuasive demo you can give a non engineer about why
Storybook is worth having: they get to play with a component's states themselves instead of asking an
engineer to show them each one.

But the value of Controls is entirely bounded by how well the component's arg surface is designed, and
this is where treating args as an API pays off. A few concrete habits:

Give every meaningfully different state its own named story, rather than relying on Controls alone to
discover it. Controls is great for exploring a continuous or loosely bounded space (try every color,
try a very long string), but it's a poor substitute for deliberately naming the states that matter to your
team, Disabled, WithValidationError, LoadingWithNoData. A story name is documentation. It shows up
verbatim in the sidebar and in any exported docs (rung 6), and it shows up as a distinct, individually
diffable unit if you wire up visual regression testing (rung 10's Chromatic material). "Someone can find
it by fiddling with Controls" is not the same as "this state is a first class, named, trackable thing."

Constrain the argType wherever the real component is constrained. If a variant prop only accepts, make sure that shows up as a dropdown of exactly those three values,
not a free text field. This isn't just cosmetic, it's the difference between Controls teaching someone
the real contract of the component versus Controls implicitly encouraging someone to type an invalid value
and get confused when nothing looks right.

Use args inheritance deliberately. Recall from rung 2 that args set on meta become defaults every
story in the file inherits unless overridden. This is a genuine design tool: put your most "boring, base
case" args on meta, and let each story override only the one or two fields that make it different. This
does two things, it keeps each story small and readable (you can see at a glance exactly what's
different about the Disabled story versus the base case), and it means when you add a new required
prop to the component, you often only have to update it in one place (meta's args) rather than in every
individual story.

Separate "what varies for interesting design reasons" from "what varies for implementation detail
reasons." Not everything a component technically accepts deserves to be an arg surfaced in Controls. An
internal prop, for instance, is real, but exposing it in Controls just adds noise to a panel
a designer is trying to use to explore visual states. You can mark an argType with table visibility
options to hide it from the generated docs/controls table while still technically supporting it, the
point is that the story API, like any API, benefits from curating what's front and center versus what's
just plumbing.

Think of the relationship this way: a component's actual TypeScript interface is the ground truth of
what it accepts. The story's args and argTypes are a second, curated layer on top of that ground
truth, a layer whose entire purpose is to make the important states discoverable and the important
knobs turnable, for an audience that includes people who will never open the component's source file.
Designing that layer well is a real skill, and it's the difference between a Storybook instance that
feels like a genuinely useful product design tool versus one that feels like a pile of raw prop dumps
nobody wants to navigate.

One Angular specific wrinkle to carry forward from rung 3: because Controls' automatic inference for
Angular depends on Compodoc reading your JSDoc comments, "designing the args API well" in an Angular
project has a very concrete, very mechanical first step that React developers might not expect, write
real JSDoc comments on your / properties. A prop with no comment and a vague type
will produce a vague, unhelpful control. A prop with a one line doc comment and a properly narrowed type
(a union of string literals instead of string) will produce a control that actually teaches the
component's contract.

Rung 5: Decorators, Parameters, and Global Context.

Two more concepts to add to the toolkit, and both exist to answer the same underlying question: how do
you supply context or configuration to stories without repeating yourself in every single story file?

Decorators wrap a story's rendered output in something else, additional markup, a provider, extra
styling, and you've already met the Angular specific ones in rung 3: moduleMetadata,
applicationConfig, componentWrapperDecorator. The generalizable idea, independent of framework, is
that a decorator is a function that takes "the story" and returns something that wraps it, and decorators
can be applied at three levels: on an individual story (narrowest), on meta for a whole file (broader),
or globally in preview.ts (broadest, applies to every story in the entire Storybook instance).

That third level, global, is worth dwelling on, because it's the mechanism that turns Storybook from
"a bunch of independent component demos" into something that consistently reflects your actual
application shell. If every real page in your app is wrapped in a theme provider, a router, and an
authentication context, and your stories aren't, then every component you look at in Storybook is subtly
lying to you about how it actually renders in production, wrong fonts, wrong spacing, wrong colors,
missing router dependent behavior. The fix is to put that wrapping in preview.ts once, as a global
decorator (via moduleMetadata at the preview level, for Angular, supplying the shared module every real
page gets), so every story automatically gets the same baseline context the real app provides, without
each individual story file having to remember to do it.

Parameters are the sibling concept, and the distinction to hold onto is: decorators change how a
story is wrapped/rendered, parameters are static, arbitrary metadata attached to a story that addons
read to change their own behavior. Storybook itself doesn't interpret most parameters directly, an
addon reads them. The chromatic parameter you'll meet in rung 10 (parameters: chromatic: modes. ) is a perfect example: Storybook core doesn't know what "modes" means, but the Chromatic addon
does, and it reads that parameter to decide how many snapshots to take of a given story. Parameters, like
decorators, stack across the same three levels, story, meta, and global preview.ts, which means you
can set a sensible Chromatic default globally and override it only for the specific stories that need
something different.

Config file shapes, so you know where all of this actually lives on disk: is
where you declare which files count as stories (stories), which addons are installed (addons), and
which framework/renderer is in use, this is also where the
compodoc/compodocArgs builder options from rung 3 get configured, on the Angular CLI builder side, not
in main.ts itself. is where global level parameters, decorators,
globalTypes, initialGlobals, and tags live, this is the file that establishes the baseline every
single story in the project inherits. There's also an optional for
injecting raw HTML (like a font tag or an analytics script) into the document head of every
story render.

Global context deserves its own explicit mention, distinct from parameters, because it introduces the
concept of globals, values that live outside any individual story and are meant to be toggled by a
person browsing Storybook, not set per story by the component author. The classic example is a
light/dark theme toggle or a locale switcher that appears as a toolbar control at the top of the
Storybook UI: it's not "part of" any one story's args, it's a cross cutting piece of state that affects
how every story currently on screen renders, and it persists as you navigate between stories. You
declare the possible values via globalTypes in preview.ts, set a default via initialGlobals, and
then a decorator typically reads the current global value (via a helper Storybook provides) and adjusts
its wrapping behavior accordingly, e.g., choosing which theme provider to wrap the story in based on the
currently selected global. This "globals plus a decorator that reads them" pattern is not a one off trick, it is literally the same mechanism Chromatic's "modes" feature (rung 10) is built on top of, so
understanding it well here pays off directly later.

Putting decorators, parameters, and globals together, the mental model is: decorators change the
render, parameters configure addons, globals are shared toggleable state that decorators typically read
from, and all three follow the same "story overrides meta overrides global" stacking rule (with the
one Angular specific exception you already learned in rung 3, that applicationConfig merges rather than
overrides across levels).

Rung 6: Documentation Designers and PMs Actually Read.

Everything up to this point has mostly served engineers directly staring at component code. This rung is
about the audience that never opens your source files at all, designers doing visual QA, product
managers checking that a feature matches the spec, new engineers onboarding onto a codebase they don't
know yet. For that audience, a sidebar full of live, interactive stories is already valuable, but it's not
documentation, there's no prose explaining what the component is for, no prop table summarizing the
whole contract at a glance, no usage guidance.

Autodocs is the mechanism that generates exactly that: a documentation page per component, assembled
automatically from the same information Storybook already has, the component's stories (rendered live,
right there in the doc page), its inferred prop table (built from the same argType inference discussed in
rungs 3 4), and any JSDoc/doc comments attached to the component or its stories. You opt a component into
this by adding the tag, set it on meta for one component, on a single story, or
globally in preview.ts so every component gets a docs page by default. If you've turned it on globally
but want to exempt a specific component (maybe it's internal only, or genuinely not ready for a wider
audience yet), you opt it back out with.

There's a real gotcha here worth internalizing early, because it silently breaks a lot of tutorials copied
from older material: as of Storybook 9 and carried into 10, documentation support is no longer bundled
by default. In earlier Storybook generations, an "essentials" addon bundle quietly included docs
support along with several other common addons. That essentials bundle was dismantled, and
now has to be installed explicitly:

If you inherit a project where is present in the code but no docs pages are actually
showing up in the running Storybook, the first thing to check is not your tag syntax, it's whether
is actually installed and listed in main.ts's addons array. This is exactly
the kind of "worked in the tutorial, silently doesn't work here" trap that stale blog posts and outdated
onboarding docs will walk people straight into.

MDX is the other half of the documentation story, for situations where auto generated docs aren't
enough, when you genuinely need hand written prose: a "why this component exists and when to use it
instead of that other similar one" explanation, a migration guide from an older version of the
component, or usage guidelines that simply can't be inferred from prop types. MDX files mix Markdown
prose with embedded JSX like syntax that can pull in and render live stories inline, so a hand written
doc page can still show the actual interactive component rather than just static prose and screenshots.
The trade off to be honest about: autodocs is nearly free, you get a reasonable doc page for the cost of
one tag, while hand written MDX takes deliberate authoring time. The practical default for most teams is
autodocs everywhere by default, with hand written MDX reserved for the small set of components that are
genuinely confusing enough, or important enough, to justify the extra writing.

Why does any of this matter enough to be its own rung, rather than a footnote under Controls? Because
documentation is the layer that determines whether Storybook actually gets used by anyone outside the
engineering team that built it. A workshop full of beautifully isolated components that only engineers
know how to navigate is a nice engineering artifact; a workshop with searchable, readable docs pages that
a designer can link a PM to during a review is an actual cross functional product. The entire justification
for treating Storybook as a "governed product" in rung 10 rests on documentation quality being good enough
that non engineers keep coming back to it.

Rung 7: The Accessibility Addon.

Accessibility bugs are the textbook example of the "edge case that rots silently" problem from rung 1.
Contrast is fine when a designer picks the color in Figma, then a later change to a shared token makes
text nearly invisible against its background, and nobody notices, because nobody was specifically
looking for it, because looking for it requires specialized tooling and deliberate habit, not just eyes.
closes exactly that gap by running automated accessibility scanning (built on
axe core, the same underlying engine used across the industry for automated a11y checks) against every
story, automatically, every time you view it.

The mental model: since every component state is already isolated and rendered as a story (rung 1's core
insight), you already have, for free, the exact substrate automated a11y scanning wants, a clean,
isolated DOM tree for one component in one specific state, with no surrounding application noise to
confuse the scanner or produce false positives from unrelated parts of the page. Open any story with the
addon installed, and you get a panel showing violations, passes, and incomplete checks, generated by
scanning that exact rendered output.

A meaningfully important, verified recent change: Storybook 9 removed the old manual parameter (which
previously let you opt a story out of automatic scanning and only run the check on demand) and replaced
the way you scope which part of the DOM gets scanned, the old element parameter was replaced by a
context parameter that uses axe core's own Context API for scoping. There's also a new
globals.a11y.manual global, which is the more modern way to control manual vs automatic scanning
behavior. If you're reading an older tutorial or an older codebase and see the manual parameter or an
element parameter on a11y config, that's stale relative to the current API, the concept survived
(you can still scope scans and still opt into manual only checking) but the exact keys changed.

Why does this belong in the same "workshop" story as everything else, rather than being a bolt on
afterthought? Because it reinforces the central thesis of this whole course: once you've paid the cost of
isolating every component state as a named, renderable story, you unlock automated tooling that would
otherwise be impractical to run against a live, moving application. Automated a11y scanning against a
live production app is noisy and hard to act on, violations get buried in dynamic content, third party
widgets, and constantly changing DOM. Automated a11y scanning against a stable catalog of isolated,
individually named component states is precise: a violation on the Disabled story of the Button
component tells you exactly which component, in exactly which state, has exactly which problem, actionable
in a way a page level scan rarely is.

This addon also foreshadows a distinction that matters a lot by rung 10: accessibility testing here is one
of three categories of automated checking that Storybook Test (introduced with v9) unifies under one
Vitest powered testing story, visual, interaction, and accessibility, all running against the same
underlying substrate of stories. We'll get the interaction half of that story properly in rung 8, and see
how the three come together operationally in rungs 9 10.

Rung 8: Play Functions, Interaction Tests, and the Test Runner.

Everything so far has been about looking at component states, rendering them, documenting them,
scanning them for accessibility problems. This rung is about acting on them: simulating a real user
clicking, typing, and dragging, then asserting the component responded correctly, all inside a story.

A play function is a function you attach to a story that runs automatically after the story renders,
and it's given tools to interact with the rendered DOM and make assertions against it. The current import
surface for those tools is the package (this is a renamed/relocated path, an earlier
package called is now frozen and superseded by importing directly from,
part of the broader import path consolidation that happened across Storybook 9 and 10, where several
previously separate packages moved under the namespace). From you get
userEvent (for simulating real user actions like clicks, typing, and hovering), expect (assertions,
in the same spirit as Jest/Vitest matchers), within (for scoping your DOM queries to the rendered
component rather than the whole document), and fn (for creating mock/spy functions you can assert were
called).

Conceptually, here's what a play function is doing: it's the same kind of thing a testing library style
integration test does, find an element, simulate a real interaction, assert the resulting state, except
it's attached directly to the story that already defines the exact setup (the args, the decorators, the
module context) needed for that component to render correctly. You don't need a separate test file that
duplicates the "how do I even construct this component" setup work the story has already done; the story
is the setup, and the play function is the test that runs against it.

Why does this matter enough to be a whole rung, rather than a footnote to Controls? Because it's the
mechanism that turns a documentation catalog into an actual regression test suite, without writing a
second, parallel set of test files that inevitably drift out of sync with the stories they're meant to
mirror. If your button component's Disabled story already exists and already sets up the disabled prop
correctly, attaching a play function that clicks the button and asserts the click handler was not
called is nearly free, you're reusing 100% of the setup work that already existed for documentation
purposes.

This is also the concrete, verified reason Storybook increasingly describes itself as a testing tool and
not merely a documentation tool: Storybook Test, introduced in v9, is a unified, Vitest powered
testing story that covers interaction tests (play functions, exactly as described here), accessibility
tests (the axe core scanning from rung 7), and visual tests (Chromatic, coming properly in rung 10), all
as facets of the same underlying stories, rather than three disconnected tools you'd otherwise have to
wire up separately. Alongside it came a Test Widget in the Storybook UI itself, offering watch mode,
coverage reporting, and the ability to generate or edit stories directly from the interface.

One more piece of machinery worth knowing about by name, because it's the thing that actually runs your
play functions in CI rather than requiring a human to click through every story by hand: the test
runner. Historically this was a standalone package, which turns your entire
Storybook build into a Playwright driven test suite, it visits every story, waits for it to render, runs
any attached play function, and reports pass/fail, all headlessly. The important, verified, current fact
here: the docs now carry an explicit superseded notice for, stating "the test
runner has been superseded by the Vitest addon," with a direct recommendation to use the Vitest addon
instead on any Vite powered framework. Since Angular can now run on Vite via
(rung 3), this recommendation is directly relevant to Angular projects making the jump to the newer
package, moving from to isn't just about build speed, it
also puts you on the supported path toward the modern, Vitest addon based way of actually executing your
interaction tests in CI, rather than the older, now superseded test runner package.

Hold onto this rung's core idea tightly, because it's the load bearing concept for rung 10's governance
discussion: once interaction tests live inside stories and run automatically through the Vitest addon,
"does this component still behave correctly" stops being a question you answer by manual QA clicking
through a staging environment, and becomes a question CI can answer on every single pull request,
automatically, the same way unit tests do.

Rung 9: Inheriting and Upgrading a Drifted Storybook.

Everything above describes Storybook working well. Realistically, you will frequently inherit a Storybook
instance that has drifted, stories that don't match the current component API, addons that were never
updated, a config file written for a two major versions ago release. This rung is about diagnosing and
fixing that situation methodically, rather than starting a rewrite out of frustration.

Start by establishing which major version you're actually on, because the fixes differ substantially
between eras. Two verified breaking change waves matter most:

Storybook 9 was the bigger, more consequential break, and it's the one most stale blog posts and
half remembered tutorials miss entirely. It required Node 20+, TypeScript 4.9+, and modern package
managers (npm v10+, yarn v4+, pnpm v9+). Config files  had to become valid ESM, CommonJS globals like require, dirname, and filename stopped working, and relative imports
needed explicit file extensions. Framework minimum versions were raised across the board, and for Angular
specifically: Angular 18 or newer became the floor, with 15 through 17 dropped. If you inherit a
project pinned to an Angular version below 18 and it's also on a pre 9 Storybook, upgrading Storybook
without first (or simultaneously) addressing the Angular version is not going to work, that's the first
compatibility check to make, before touching a single config file. v9 also introduced Storybook Test
(rung 8's unified interaction/a11y/visual testing story) and story globals (per story theme/viewport/locale
context) as new capabilities, meaning a pre 9 codebase won't have these mechanisms available at all yet,
which matters if you're trying to adopt play functions or Chromatic modes on an old install, you may
need the version bump before those patterns are even possible.

Storybook 10 was a comparatively narrow break by design: the Storybook team states it plainly, the
sole breaking change is that Storybook became ESM only, with CommonJS support fully removed (on top
of already going ESM first in 9), cutting install size further. From the migration notes: your
tsconfig.json needs a moduleResolution setting that supports the "types" condition, specifically
bundler, node16, or nodenext, and any local addon paths, along with core.builder paths, need to be
fully resolved using rather than relative string paths. If you're only building
components and stories (not building custom Storybook addons yourself), the addon path and manager UI
component churn documented for 10.0 (things like IconButton being deprecated in favor of Button
variant="ghost"TabsView) generally
won't affect you directly, that churn matters to people extending Storybook's own UI, not to people
authoring stories for their components.

A genuinely useful diagnostic habit when facing an unfamiliar, possibly drifted Storybook: check
package.json for exactly which Storybook family packages are installed and at what versions, then
cross reference against what you now know. If you see anywhere, that's an
immediate, unambiguous signal you're on pre 9 code, that package was dismantled during the 8 to 9
transition and its constituent pieces (actions, controls, interactions, viewport, backgrounds, measure,
outline, toolbars, highlight) were folded directly into core. If you see (rather than
) being imported in play functions, that's likewise a pre 9 and not yet migrated signal, is frozen at an old version, and the current path is. If docs pages
have silently stopped rendering after an upgrade, check whether is explicitly
installed, remember from rung 6 that docs are no longer bundled automatically as of v9.

The single most valuable practical move when inheriting drift, beyond reading migration notes line by
line, is to actually run the official upgrade tooling rather than hand editing config files against
guesswork, Storybook ships automated migration assistance specifically because the team knows in
practice most breaking changes are mechanical and codemod able, not conceptual. Treat manual, from scratch
config rewrites as a last resort for the handful of genuinely conceptual changes (like the Angular version
floor, or the ESM only requirement), not the default approach for every single line of drift.

One honest caveat worth carrying into any real upgrade: I found two different, non matching numbers for
Storybook 10's exact Node.js floor from two different primary feeling sources, the 10.0 blog post says
one thing, the MIGRATION.md file's 9 to 10 section says something narrower. Don't repeat a single precise
Node version number as gospel without checking your actual project's MIGRATION.md at the specific version
you're targeting; treat "recent ish Node 20 or Node 22" as directionally safe, and verify the exact floor
against the docs for your target version before committing to a CI runtime change.

Rung 10: Running Storybook as a Governed Product.

Every prior rung built a capability: isolated component rendering, a documented args API, shared global
context, human readable docs, automated a11y scanning, automated interaction testing. This final rung is
about the organizational layer on top of all of that, treating Storybook not as "a tool an engineer
occasionally opens" but as a governed product with its own CI gates, review process, and cost model that
a whole team, including designers and PMs, depends on.

The centerpiece of that governance, in most real setups, is Chromatic, a hosted service, built by
the Storybook team, that takes your built Storybook, renders every story in real cloud browsers, and
manages the entire visual regression and human review workflow around it. The CLI package is literally
named chromatic (current version 18.1.0, verified on npm), installed as a dev dependency and invoked
as.

The core snapshot/baseline model: every story, in every browser and viewport and "mode" you've
configured (more on modes below), gets a snapshot captured on each Chromatic build. Each snapshot is
compared against its baseline, the most recent snapshot of that exact same story that a human
explicitly accepted. When a visual diff shows up, a human has to make a call: accept it (meaning "yes,
this is an intentional change," and the new render becomes the baseline going forward) or deny it
(meaning "this is a regression," flagged for a fix). Baselines are tracked per Git branch and reconciled
through actual Git ancestry, not just by story name in isolation.

Two genuinely distinct workflows sit on top of that snapshot model, and conflating them is probably the
single most common mistake people make describing Chromatic:

UI Tests is the automated regression guard, its job is to catch unintentional bugs by comparing
the current build against the stored baseline. It's not only visual: it also covers interaction tests
(the play functions from rung 8, actually executed and checked for failures) and accessibility tests (the
axe core violations from rung 7), all bundled under one "did anything break" check.

UI Review is a different thing entirely: it's a human collaboration layer for intentional design
changes, meant to happen before a PR merges. Rather than diffing against a stored baseline, UI Review
diffs the latest commit on a PR branch against the merge base, the shared ancestor commit between
the PR branch and whatever it's targeting, which is exactly what you want when reviewing "everything
this PR actually changed," not "everything that's different from some older baseline that might include
unrelated prior work." UI Review lets you assign specific reviewers, tracks change requests as a
checklist, and requires every assigned reviewer's approval before the review counts as passed. Chromatic's
own stated guidance is to adopt UI Review later in a team's maturity curve, once baselines are already
approved and UI Tests are consistently green, rather than turning both workflows on simultaneously from
day one and overwhelming a team with two unfamiliar review surfaces at once.

TurboSnap is the mechanism that keeps this affordable and fast at scale, and it directly rewards the
architectural discipline from earlier rungs. It analyzes your Git history together with your bundler's
actual dependency graph (Webpack or Vite) to figure out precisely which story files are genuinely affected
by a given commit, then captures fresh snapshots only for those and copies forward the baseline for
everything else, enabled via the flag (or onlyChanged in config). It's marketed as
cutting snapshot usage by up to roughly 80% on typical codebases. Billing reflects the distinction
directly: a freshly captured snapshot costs one billed snapshot, while a copied "turbosnap" costs only 0.2
of one. TurboSnap falls back to a full rebuild, capturing everything fresh, no copying, under several
specific conditions: package.json changing without a matching, valid lockfile; any change to Storybook's
own configuration; any change to a file that preview.js imports (which is exactly why a documented
tuning tip is to audit preview.js for global decorators pulled in from broad barrel file imports, a
barrel import can make TurboSnap think nearly everything changed, even when only one unrelated file did);
changes to static folder contents; changes to files named via; explicit use of; infrastructure upgrades; or a newly added browser target. The practical lesson: keeping
lockfiles present and actually in sync with package.json, and keeping preview.js's import graph lean,
is not just tidiness, it's a direct lever on your CI bill and CI speed.

Modes let a single story be snapshotted under several different global configurations at once, dark
theme at desktop width, light theme at mobile width, and so on, and this is the direct payoff of
understanding globals from rung 5, because modes are built on exactly that same "globals plus a decorator
that reads them" mechanism. You define the set of modes once, conventionally in a
file:

and apply them via the chromatic parameter, at
whatever level makes sense (a single story, a whole component's meta, or globally in preview.ts).
Modes stack and merge across those levels rather than one level overriding another. Two operational
details that matter once you're actually running this in production: each mode gets its own independent
baseline and independent approval, meaning approving "dark desktop" for a component doesn't approve
"light mobile," they're tracked entirely separately, keyed on the mode's name. Following directly from
that: renaming a mode orphans its existing baseline and starts a fresh one from scratch, so a
seemingly harmless rename in modes.ts has the very real, easy to miss side effect of making an entire
category of previously approved snapshots look brand new and unapproved on the next build. And because
each active mode multiplies the snapshot count for every story it applies to, turning on a broad set of
modes globally is a direct, multiplicative cost decision, not a free convenience toggle.

Wiring this into CI, concretely: set CHROMATIC PROJECT TOKEN as a CI secret, keep the chromatic
package itself in devDependencies, and add a script such as "chromatic": "chromatic
exit zero on changes"topackage.json, that particular flag matters because without it, Chromatic
would fail the CI build merely because some visual diff exists, even before any human has had a chance
to look at it and decide whether it's an intentional change or a regression; with it, the build succeeds
and the diff simply waits for human review. On a GitHub repo linked to Chromatic, every build
automatically posts PR status checks, "UI Tests" and "Storybook Publish" by default, plus "UI Review" if
you've enabled that workflow, and any of those checks can be turned into a hard merge blocking
requirement via ordinary GitHub branch protection rules, which is the actual mechanism that turns "we have
visual regression testing" into "you literally cannot merge a PR that introduces an unreviewed visual
regression."

A few other genuinely useful CLI flags worth knowing by name, beyond the ones already covered:
(useful on a trunk branch like main, where you generally trust that whatever
landed there is intentional and don't want to manually re approve it in Chromatic after the fact),
and (for pointing Chromatic at a Storybook you've already
built yourself, rather than having the CLI build it fresh), and (for
narrowing which stories get touched on a given run), and (for troubleshooting
without actually spending a build), (upload the build as a compressed archive, faster on large
Storybooks), and / (for driving Chromatic snapshots from an existing end to end
test suite rather than from Storybook stories directly). All of this configuration can also live in a
file at the project root instead of being passed as CLI flags every time, note
that the config file uses camelCase keys, while the CLI flags themselves are kebab case, which is an easy
transcription mistake when moving settings from one form to the other.

Two things noted on Chromatic's docs that are worth knowing exist, even though I can't speak to the exact
mechanics: SteadySnap, described as a flake reduction feature that stabilizes rendering by tracking
browser activity, freezing dynamic content, and using burst capture techniques, genuinely useful if
you're fighting flaky visual diffs caused by animations or async content, though I haven't verified
whether it's on by default or something you opt into. And a documented Chromatic MCP server, meaning
there's at least some tooling for driving Chromatic through the same MCP protocol used elsewhere in
modern AI assisted workflows, worth a look if you're building agent driven CI tooling, but not something
I can describe the interface of here.

Pulling the whole course together: "governed product" ultimately means every capability from rungs
1 through 9 stops being something one engineer does by hand, occasionally, when they remember to, and
becomes something CI enforces automatically, on every single pull request. A component's states are
isolated and named (rung 1 2), the Angular specific wiring to render them correctly is in place (rung 3),
their args form a deliberately designed API surface (rung 4), shared context comes from global decorators
and parameters rather than copy paste (rung 5), non engineers can read real documentation without asking
an engineer (rung 6), accessibility gets scanned automatically on every story (rung 7), interactions get
tested automatically via play functions (rung 8), and the whole system has a documented, repeatable path
for staying current rather than silently rotting (rung 9). Chromatic's UI Tests and UI Review are simply
the enforcement mechanism that makes all of that continuously true, on every commit, without relying on
anyone's memory or goodwill, which is exactly the opposite of the problem this whole course started
with in rung 1: edge cases that quietly rot because nobody has a fast, automatic way to notice when they
break.

That's the full ladder, top to bottom. If anything above was compressed too fast, or you want to go
deeper on one rung specifically, the Angular renderer's provider merging behavior, how TurboSnap
actually walks the dependency graph, what a real play function looks like end to end, say so and we can
go there next.


Part 5. Why A Component Workshop Exists.

why a component workshop exists.
Isolation as a design forcing function, and the story as a shipped, version controlled artifact rather than a scratch demo page.

Tier: Beginner Lesson handle: why storybook exists

Intuition.

Picture a car engine still bolted into the car. You can look at it, you can hear it, you can maybe read a diagnostic code off the dashboard, but you cannot pull the fuel injector out, put it on a bench, and see exactly what it does when you feed it 3 volts versus 12. The engine bay hides the injector's real behavior behind a hundred other systems: the alternator, the computer, the exhaust, the fact that the car has to be in park and the key has to be turned. If the injector only "works" because some other part of the car happens to be compensating for its flaws, you'll never find that out with the hood closed.

A UI component living inside your app is the injector still bolted in. It renders, sure, but it renders inside a page that provides a router, inside a layout that provides padding and a background color, next to a global stylesheet that happens to reset its margins, downstream of a store that happens to have already loaded the user object it silently reads from context. The component looks fine. It has always looked fine. But "fine" here might just mean "the one page that mounts it happens to also feed it everything it needs," which is a very different, much scarier claim than "this component is correct."

Storybook is the workbench. It pulls the component out of the car, mounts it on its own, and hands it exactly the inputs you declare, nothing more. If it breaks, the reason is legible: you can see precisely what was missing. That's not a testing feature bolted on for QA's sake. It's a design and engineering forcing function, it makes hidden coupling visible the moment you try to render the thing alone.

And the workbench isn't a scratchpad you wipe down after use. Every configuration you set up on it, "here's the injector at idle," "here's the injector flooded," "here's the injector with no fuel at all", gets written down, saved, and left in the toolbox for the next engineer. That saved configuration is a story. It's not a demo. It's a fixture, checked into the same repo as the part itself, so that six months from now, when someone touches the fuel system, they can put the injector back on the bench in exactly the states that used to matter and see instantly whether it still behaves.

What's actually happening.

Isolation, defined concretely.

"Isolation" sounds abstract until you list exactly what gets stripped away. When a component renders inside your actual application, it is typically getting handed, for free, without anyone writing a line of code to provide it:
A router, /routerLink targets resolve, route params exist, guards have already run.
A global store (NgRx, a service singleton, whatever), the component's constructor injected service already has data in it because some other part of the app populated it first.
A page shell, global CSS, a class, a design system theme provider, a font already loaded, a max width container already constraining layout.
Sibling components, a parent that happens to pass exactly the right combination of s because that's the only combination the product currently exercises.
Timing, the component only ever mounts after three other async things have already resolved, so a loading state or an error state it's fully capable of rendering has literally never been seen by a human.

A story renders the component with none of that ambient support unless you explicitly re supply it. If your throws a null reference error the instant you drop it onto a bare canvas, that is not a Storybook problem, that's Storybook doing its job. It just told you that isn't actually a self sufficient component; it's a fragment that depends on scaffolding nobody wrote down. Now you have a choice, made explicit instead of accidental: either the component should accept an for that data (make the dependency a declared contract), or it should genuinely require a provider (in which case you supply that provider deliberately, in the story, where everyone can see it, see moduleMetadata below, and its own lesson).

This is the single biggest thing Storybook is for, and it's easy to undersell because the payoff is negative, it's counting bugs that never happened because the coupling was caught in week one of building the component rather than in a production incident eight months later when someone reuses it on a page that doesn't have the store populated the same way.

A story, defined precisely.

A story is:
Named, the export name becomes a label in the UI (Empty, WithLongTitle, Loading, Error).
Reproducible, running it twice gives the same render, because everything it needs is declared inline in the file, not pulled from ambient app state.
Version controlled, it's a file sitting in the same folder as the component, committed to the same repo, reviewed in the same pull request, deleted in the same pull request that deletes the component.
Of exactly one component, a story is not a page. It's not "the checkout flow." It's one component, in one specific configuration of its inputs.

In file form, for Angular, that's a next to:

And inside it, using the CSF3 shape (covered in depth in the next lesson):

Three stories, three committed, reproducible states of one component. Overdue and ZeroAmount might be states the running app currently never happens to produce with real data, but the component needs to handle them correctly regardless, and now there's a durable place to check that it does.
Common misconception: "A story is just a demo of the component." A demo is disposable, you write it to convince yourself something works, then forget about it. A story is a contract. It's checked into version control specifically so that it keeps being true. If a later change to the component breaks the ZeroAmount story, that's caught (visually, or later by visual regression / interaction tests) the same way a broken unit test is caught, not discovered by a user hitting a $0.00 invoice in production.

What Storybook replaces, and what each alternative fails to keep in sync.

Every team that hasn't adopted a component workshop still has some answer to "how do I look at this component by itself." None of the common answers stay honest over time:
A scratch demo route ( bolted onto the app's router). This works the day someone writes it. It rots the moment the component's s change and nobody remembers the demo route exists to update it, or it gets shipped to production by accident because it's just another route in the same app. It also inherits the entire app shell by construction, so it can't actually test isolation; it's still the engine bay, just with a friendlier viewing window.
A kitchen sink page (one giant page that renders fifty components stacked vertically "so designers can see everything at once"). This scales terribly, the page gets slower and more tangled with every component added, ordering and layout of the page itself becomes a maintenance burden unrelated to any one component, and there's no way to give component number 37 its own URL, its own controls, or its own isolated failure mode. When it breaks, you don't know which of the fifty components caused it.
A Figma frame. Design tools are extremely good at intent, spacing, color, type, the idea of what "overdue" should look like. They are structurally incapable of being true, a Figma frame cannot import your actual InvoiceRowComponent class, so it can drift from the real implementation the moment a developer changes a class name, a conditional, or a CSS variable and doesn't (or can't) push the frame back in sync. There is no compiler, no build step, no lint rule that keeps a design file and a component file in agreement. A story imports the real component; it cannot drift into showing something that isn't actually renderable.

The pattern in all three: each alternative is a copy of information that already lives somewhere else (the component's real props, the component's real states), and copies drift. A story isn't a copy, it is the component, run for real, with declared inputs. There's nothing to keep in sync because there's only one source of truth.

A tour of the running UI.

When you run Storybook locally, you're looking at four cooperating surfaces, and it's worth knowing what each one is actually reading from:

How the sidebar, canvas, controls, and docs all derive from the same story files and args, nothing here is authored twice.
The canvas is an iframe with exactly one thing mounted in it: your component, rendered with the args and any decorators the current story specifies. Nothing else from the app is in that iframe unless a decorator put it there.
The Controls panel is generated from the story's args (and, on Angular, from Compodoc derived argTypes when Compodoc is enabled, see "Terms used" below). Drag a control, and it's live editing the args object and re rendering the canvas, this is the fastest way to answer "what does this look like with a 40 character title" without touching code.
The Docs tab is an auto generated page (when is set) that stitches together the component's stories, its args table, and any description text pulled from source comments, into something closer to a living style guide entry than a wiki page someone has to remember to update.
The sidebar tree is not reading your folder structure. This is worth sitting with, because it's the part people most often get backwards.

Sidebar hierarchy: meta.title + the stories glob, not folders.

It's tempting to assume the sidebar just mirrors. It doesn't. Two separate things build it:
The stories glob in, this decides which files Storybook even looks at. A typical config:

If a file exists on disk but isn't matched by this glob, it simply never appears, no error, it's just invisible.
meta.title on each story file, this decides where in the tree a matched file's stories show up, and it can be anything you want, independent of the file's real path:

That single string creates (or joins) a Billing node, containing an Invoice node, containing an InvoiceRow leaf with Paid / Overdue / ZeroAmount under it, regardless of whether the actual file lives at or anywhere else. If you omit title, Storybook falls back to inferring one from the file path, which is why small projects can get away with never thinking about this, but the moment you want the sidebar organized by product area rather than by folder structure (which is extremely common, designers think in "Billing," not in ), title is the lever, and folders are not.

The stack stories become substrate for.

The reason this lesson insists on version controlled, reproducible stories rather than "whatever renders the component today" is that every later rung in this guide is going to reuse the exact same story files for something more automated:
Docs (L06) reads your stories to auto generate a documentation page, no separate doc to maintain.
Accessibility scans (L07) run axe core against each story's rendered DOM, every story becomes a free a11y test case, no extra fixture needed.
Interaction tests (L08) attach a play function to a story and drive it with real DOM events, asserting on the result, the story is the test's setup and its subject at once.
Visual regression (via Chromatic, referenced later) snapshots every story's rendered pixels and diffs them against an accepted baseline on every change.

None of this is possible against a scratch demo route or a Figma frame, because none of those are structured, addressable, single component units a tool can iterate over. This is the compounding return on writing stories well from day one: the same ten lines that let a human eyeball Overdue also become the fixture for four different automated checks later, for free.

The honest counter case.

Storybook is not a reflexive "always add this" tool, and it's worth saying plainly where it does not earn its cost:
Tiny apps with few reusable components. If you have three page level components and nothing shared between them, there's very little to isolate, the "hidden dependency" problem this lesson opened with barely exists yet.
Rapidly prototyping throwaway UI. If the component itself has a half life of a day, the discipline of writing and maintaining stories for it is pure overhead; you're optimizing for durability you don't need.
Teams without the bandwidth to keep it running. A Storybook instance that nobody updates when components change becomes exactly the kind of stale, drifted artifact this lesson criticized Figma frames and kitchen sink pages for being, the honest failure mode here (covered in depth in L09) is inheriting a Storybook that's been silently rotting for a year, which is often worse than having none.
Components with heavy, hard to fake external dependencies (e.g., something entangled with a live WebSocket or a third party embed) where the effort of building a believable isolated harness may exceed the value of isolating it, at least until that effort is deliberately budgeted.

The honest pitch is narrower than "every component needs a story": it's "components that are shared, that other people will consume without reading their source, and that are expected to outlive this sprint" are exactly the components where the cost of isolation pays for itself, usually within the first bug it prevents.

The workflow (copy this).
Scaffold a project: (detects Angular, wires the framework and the Angular CLI builders).
For a component you're about to reuse or hand off, create beside it.
Write a bare meta + one Base/default Story with no args, and run it. If it errors, that error is the finding, note exactly what dependency was missing.
Add one story per meaningfully distinct state the component needs to handle (Empty, Loading, Error, Overdue, ZeroAmount, whatever your domain calls for).
Check the file into the same commit/PR as the component. If the component's s change, the stories change in the same diff, never a follow up.

Produce the artifact.

A minimal, complete Angular story file for a standalone component with two states:

And the minimal that makes it discoverable:

Run it with. You should see in the sidebar with Default and Warning underneath, a canvas rendering the badge, a Controls panel with label and tone fields, and a Docs tab if Compodoc/ is wired up.

Pitfalls.
Assuming folder structure controls the sidebar. It doesn't, meta.title and the stories glob do. A component can live anywhere on disk and appear wherever you want in the tree.
Writing only the "happy path" story. A single default story with the component's normal, everyday args barely exercises isolation at all, the value comes from the edge state stories (Empty, Error, ZeroAmount) that the running app rarely shows you.
Treating a story as a demo you'll delete. If it's not staying in the repo next to the component, permanently, it's not doing the job this lesson describes.
Confusing "it renders in Storybook" with "the component is decoupled." If you had to reach for a heavy moduleMetadata decorator supplying five providers just to get it to render at all, that's a signal worth noticing, not a box to silently check, later lessons (L05) cover when that's genuinely necessary versus a sign the component is doing too much.
Believing Storybook is CommonJS friendly by default. As of the current 10.x line, Storybook is ESM only, a require based build setup will not work; see below.

Terms used.
Isolation, rendering a component with no ambient support from the app (router, store, page shell) beyond what's explicitly declared for that render.
Story, a named, args defined, version controlled render of exactly one component, defined via a CSF (Component Story Format) export.
meta / default export, the per file object (title, component, tags, shared decorators) that every story in that file inherits from.
args, the plain object inputs handed to a story; for Angular these map onto the component's s and s.
Compodoc, the static analysis tool Storybook's Angular renderer uses (instead of React's react docgen) to read your component's JSDoc comments and infer prop tables / control types for the Controls panel and Docs tab. Enabled via in angular.json's storybook builder options.
CSF (Component Story Format), the file convention (default export = meta, named exports = stories) this lesson's examples use; CSF3 is the current stable shape, covered fully in L02.
ESM only, as of Storybook 10.0 (Oct 2025), CommonJS (require, module.exports) support was removed entirely; and everything it imports must be valid ESM.

Going deeper.
L02 goes hands on with writing your first story and the CSF3 shape in full: your first story and CSF3
L03 covers the Angular renderer's two packages, moduleMetadata, and applicationConfig in depth: the Angular renderer specifically
L06 revisits the Docs tab and autodocs/MDX in full: documentation designers and PMs actually read
For the general discipline of designing components as reusable, well bounded units (of which isolation is one test), see the design systems guide.
For accessibility scanning that runs directly against your stories (L07 in this guide builds on this), see the accessibility guide.

Check yourself.

Free recall prompts, answer before expanding your notes
In your own words, what specifically does a component get "for free" when it renders inside the real app, that it does not get in a bare Storybook canvas?
What are the three defining properties of a story (not a demo)?
Name the three alternatives to Storybook this lesson names, and the one thing each of them structurally cannot keep in sync.
What two things together determine where a component's stories appear in the sidebar tree? What does not determine it?
Which four later capabilities (docs, a11y, interaction tests, visual regression) get to reuse story files "for free," and why does that make writing good stories early a compounding investment rather than a one off cost?
What is the current major version line of Storybook, when did it ship, and what's the one breaking change that defines it?
Name two situations where adopting Storybook is genuinely not worth it.

TL;DR.

Storybook pulls a component off the workbench of its running app and renders it alone, so you can see exactly what it actually depends on instead of what the one page mounting it happens to silently supply. A story is a named, reproducible, version controlled render of exactly one component's args, checked into the repo next to the component, not a demo, a contract. It replaces scratch demo routes, kitchen sink pages, and Figma frames, all of which are copies of the component's real behavior that inevitably drift, because a story imports and renders the real thing. The sidebar tree is built from meta.title plus the stories glob in, not from folder structure. The same story files become substrate for docs, accessibility scans, interaction tests, and visual regression later in this guide, which is why writing them well now compounds. As of 31 Jul 2026, the current line is Storybook 10.x (10.5.5), which shipped 10.0 in October 2025 and is ESM only. And it's not universally worth adopting, tiny apps, throwaway prototypes, and teams without the bandwidth to keep it current are honest cases where the cost outweighs the payoff.


Part 6. First Story And Csf3.

Your first story and CSF3.
Component Story Format 3 end to end, default exported meta, named StoryObj exports, args, argTypes, parameters, and the autodocs tag.

Tier: Beginner Lesson handle: first story csf3

Intuition.

Think of a story file the way a restaurant thinks of a dish's plating photo. The dish itself (your component) already exists in the kitchen, it takes ingredients (props/inputs), it can be made mild or spicy (variants), and the chef has notes about how it should be described on the menu. A story file is the photographer's contact sheet for that dish: one default "info card" describing which dish this is and how to photograph it in general (that's meta), followed by a series of individually labeled photos, "the mild version," "the spicy version," "the vegan version" (those are your named exports, each a StoryObj).

CSF3, Component Story Format 3, is just the current grammar for writing that contact sheet in plain TypeScript/JavaScript, using nothing more exotic than a default export and some named exports. No special Storybook DSL to memorize, no proprietary story description mini language. If you can write an object literal, you can write a story.

The reason this lesson exists on its own rung is that everything later in this guide, controls, decorators, docs, interaction tests, hangs off the skeleton you're about to learn here. Get this shape into your fingers now and the rest of the guide is additive, not a rewrite.

What's actually happening.

A CSF3 file has exactly two moving parts.

1. The default export, meta. This is the info card for the whole file. At minimum it names component (the actual component class/function you're documenting). It commonly also sets title (where this file's stories land in the sidebar), tags, parameters, argTypes, and args. Everything you put on meta is a default that every story in the file inherits unless a story overrides it.

2. Named exports typed as StoryObj. Each named export is one story, one concrete rendering of the component. A story is just an object: args to feed the component, maybe a render function if you need a custom template, maybe its own parameters. The export identifier itself, the JS name after, is what Storybook uses to derive the story's displayed name (converted from something like PrimaryButton to "Primary Button"). You can override the displayed name explicitly, but if you don't, the identifier is the name. This matters because it means renaming a story in the sidebar is a code rename, not a separate "title" field you have to remember to update.

Here's a complete, minimal CSF3 file:

Walk through what's inherited versus overridden here. meta.args.label is. The Primary story doesn't mention label at all, it inherits and adds on top. The Secondary story does mention label, so its own value wins for that story only. Args merge at the key level, per story, on top of whatever meta declared. This inheritance with override is the single most useful mental model in this whole lesson: think of meta.args as the component's "factory defaults" and each story's args as a diff against those defaults.
Common misconception: People assume title on meta is just a label, cosmetic. It isn't, title controls where the file's stories are filed in the sidebar tree ( produces a Components folder containing Button). Leave it off and Storybook infers a title from the file path instead. Meanwhile the story name (each individual photo in the contact sheet) comes from the export identifier, not from title, two different jobs, easy to conflate.

The three metadata channels, and why they're not interchangeable.

CSF3's meta (and each story) can carry three sibling fields that all sound like "settings" but do genuinely different jobs. Confusing them is the most common early mistake, so pin down the boundary hard:
args, the actual input values fed to the component for this story. This is data. If you deleted argTypes and parameters entirely, args alone would still be enough to render every variant of your component.
argTypes, metadata describing each entry in args: what type is it, what control widget should the Controls addon show (a checkbox? a color swatch? a select dropdown?), what's the doc description, is it required. argTypes never renders anything by itself, it exists to make the Controls panel and generated docs table useful and correct.
parameters, configuration for Storybook itself and its addons, unrelated to the component's own inputs. Layout options, backgrounds, viewport presets, a11y config, docs config, all parameters. Nothing in parameters is ever passed to your component as a prop.

A concrete side by side:

If you only remember one sentence from this section: args is the data, argTypes describes the data, parameters configures the tool.

Args flow into the render; argTypes and parameters shape the surrounding tooling instead.

The two config files this whole guide keeps returning to.

Every lesson after this one assumes you know where global configuration lives. There are two files, and they answer two different questions.

answers "how does Storybook find and build my stories?"
stories: glob(s) telling Storybook which files to treat as story files.
addons: which addon packages to load.
framework: the pair identifying which renderer/builder combination you're using and any options it needs.

answers "how should every story be rendered and decorated by default, globally?"
parameters: project wide addon/UI configuration, inherited by every story (same kind of thing as story level parameters, just at the top of the inheritance chain).
decorators: wrapper functions applied around every story (covered in depth in L05).
globalTypes / initialGlobals: define global, cross component context like a theme or locale toggle and its starting value (also L05).
tags: project wide tags, most commonly used to turn on autodocs everywhere at once.

You will see main.ts and preview.ts referenced again and again through this guide, main.ts is where you install and wire addons, preview.ts is where you set anything that should apply to every story without repeating yourself in every file.

Turning on generated docs, the autodocs tag.

Add to a meta object and Storybook will generate a documentation page for that component automatically, built from meta, your argTypes, and each story:

You can also set it once in preview.ts under the top level tags array to turn autodocs on for every component project wide, and opt individual components back out with on their own meta.

Here's the trap: as of Storybook 9+, docs are no longer bundled by default. In the old world, quietly included a docs addon along with several others, so "just worked" out of the box. That essentials package has since been dismantled into its constituent pieces, and docs is one of the pieces that now has to be installed on its own:

If you add the autodocs tag and see nothing, no docs page, no error, just silence, this is the first thing to check: is actually installed and listed in main.ts's addons? L06 goes deep on what the generated docs page actually contains and how to hand author MDX on top of it; for now, just remember the tag is necessary but, since the essentials breakup, no longer sufficient by itself.

The typing idiom you'll see forked, flagged, not taught, here.

If you go looking at CSF3 examples online, the overwhelming majority use this shape:

That plus pairing is the React flavored idiom, it leans on inferring the meta's shape and deriving the story type from it. It is extremely common in tutorials because most Storybook tutorials are written against React.

Angular does not follow this idiom. Angular typing annotates the generic directly over the component class instead, and, and doesn't lean on satisfies + inference the same way. You'll see both forms floating around blog posts and you now know why they disagree: it's a renderer difference, not one of them being outdated. L03 covers the Angular form in full, with the reasoning behind it and the full set of Angular specific decorators you'll need alongside it.

CSF Factories, the next generation, named honestly.

You may also encounter references to defineMain and definePreview, functions instead of plain object exports, sometimes called "CSF Factories" and sometimes "CSF Next." This is the actual next generation authoring API Storybook is building, not a rumor and not a typo for something else.

Be precise about its status as of Storybook 10.0: it is at Preview status, and it is React first, other renderers, Angular included, are expected to gain support later in the 10.x line, but that is a promise about the future, not a description of what ships today. Treat CSF3, the meta/StoryObj shape this whole lesson just taught, as the canonical, stable way to write stories for the foreseeable future, especially on Angular.

One naming point worth being exact about because it trips people up in conversation: there is no product called "CSF 4." The versioned sounding name is coincidental to how people talk about it informally, the official name of the next generation is CSF Factories (CSF Next), not a numbered CSF4 release.

The workflow (copy this).
Create Component.stories.ts next to (or near) Component.ts.
Import Meta and StoryObj from your framework's Storybook package, and the component itself.
Write the default exported meta object: component at minimum, plus title, tags, and any shared args/argTypes/parameters every story should inherit.
Derive your Story type from meta (React style) or annotate it over the component class (Angular style, see L03).
Add one named export per variant you want documented. Give each a real, meaningful identifier, that identifier is the sidebar name.
Only set args that differ from meta's defaults in each story; let the rest inherit.
Add on meta once you want a docs page for this component, and confirm is installed and registered in main.ts.
Run Storybook and confirm: the component appears at the sidebar path you expected (title), each story is labeled with its export identifier, and Controls shows the args you set.

Produce the artifact.

Write (or adapt) a two story CSF3 file for one real component in your project, then verify all three checkpoints:

Checkpoints:
Flat renders with zero args of its own, confirm it actually shows meta.args' values (this proves inheritance, not accidental duplication).
Elevated shows a different title and the shadow, confirm the override merged rather than replaced (Flat's other inherited args, if any, should still show up on Elevated too).
The sidebar shows a group containing two entries literally named "Flat" and "Elevated", matching your export identifiers, not any string you typed elsewhere.

Pitfalls.
Confusing title with the story's own name. title places the file in the sidebar tree; individual story names come from export identifiers. Renaming a story means renaming the, not editing a string field.
Putting component data in parameters or config in args. If you find yourself writing where primaryColor is actually a component prop, it belongs in args. If you find yourself writing where layout is a Storybook UI concern, it belongs in parameters.
Assuming is self sufficient. Since the essentials package was dismantled, the docs addon must be installed explicitly. The tag alone, on a project missing that addon, produces nothing.
Copy pasting the idiom into Angular code verbatim. It's a React flavored pattern. Angular's annotation form is different ( directly), covered fully in L03. Don't fight the compiler trying to force the React idiom onto an Angular component.
Calling the next gen API "CSF4." It doesn't exist under that name. It's CSF Factories / CSF Next, currently Preview status and React first, don't build a project plan around it being ready for your renderer today.
Forgetting that args merge per key, not per object. Setting one key on a story doesn't wipe out the rest of meta.args, but people sometimes reason as if it does, and end up needlessly re specifying every arg on every story "just to be safe."

Terms used.
CSF (Component Story Format), the file format/convention for writing Storybook stories as a default meta export plus named story exports. CSF3 is the current, canonical version.
meta, the default exported object in a story file; declares the component and any project wide for this file defaults (args, argTypes, parameters, tags, title).
StoryObj, the TypeScript type for an individual named story export.
args, the concrete input values (props/inputs) passed to the component for a given story; inherited from meta and overridable per story, merged at the key level.
argTypes, metadata about each arg: control widget type, description, and related doc/config info; drives the Controls panel and docs tables.
parameters, configuration for Storybook and its addons, scoped to a story/component/project; never passed to the component itself.
title, the meta field controlling sidebar placement/grouping for the file's stories.
tags, an array of string labels on meta, a story, or globally in preview.ts; used for things like turning on autodocs  or excluding it.
autodocs, Storybook's automatically generated documentation page for a component, triggered by the autodocs tag., project config: which files are stories, which addons load, which framework/builder is in use., project config: default parameters, decorators, global context types and their initial values, and tags applied to every story.
CSF Factories / CSF Next, the next generation authoring API using defineMain/definePreview style functions instead of plain object exports; Preview status and React first as of Storybook 10.0, not yet the canonical way to write Angular stories.

Going deeper.
The Angular specific typing form, moduleMetadata, applicationConfig, and everything else particular to the Angular renderer: L03, the Angular renderer specifically
Deeper coverage of designing a good story API with args and Controls: L04, args, controls, and designing the story API
Decorators, parameters at every level, and global context in full: L05, decorators, parameters, and global context
What autodocs actually generates, and hand authored MDX docs: L06, documentation designers and PMs actually read
For readers coming from a React/TypeScript background who want the language fundamentals underneath all this typing: TypeScript guide

Check yourself.

Try to answer before expanding.
In a CSF3 file, what determines a story's displayed name in the sidebar, and what does meta.title control instead?
You set on meta and a story only sets. What does that story actually render with?
Name the three metadata channels (args, argTypes, parameters) and, in one clause each, what job each one does.
Why might produce no docs page at all on a fresh Storybook 10 install?
What's wrong with copying / straight into an Angular story file?
Is "CSF4" a real, official name for anything in Storybook? What's the actual name, and what's its status as of 10.0?
Name the two project level config files this lesson introduced and, for each, one thing it's responsible for.

Answers:
The export identifier (the name after ) determines the story's displayed name. meta.title controls where the whole file's stories are grouped/placed in the sidebar tree, not any individual story's label.
(inherited from meta) and (its own), merged together, since args merge per key rather than replacing the whole object.
args, the actual input values fed to the component. argTypes, metadata describing those args (control type, description) for the Controls panel/docs. parameters, configuration for Storybook and its addons, never passed to the component.
Because docs are no longer bundled by default since the essentials package was dismantled, must be installed explicitly  for the tag to have any effect.
That's the React flavored idiom. Angular annotates the generic directly over the component class ( / ) rather than inferring types from.
No, there is no product called CSF4. The real next generation API is CSF Factories (also called CSF Next), and as of Storybook 10.0 it is Preview status and React first, not yet the canonical approach for every renderer., declares stories globs, addons, and., declares default parameters, decorators, globalTypes/initialGlobals, and project wide tags.

TL;DR.

A CSF3 story file is one default exported meta object (naming the component plus shared defaults) and any number of named StoryObj exports (one per variant), with the export identifier driving the sidebar name and meta.title driving sidebar placement. Keep args (the component's actual inputs), argTypes (how those inputs are described/controlled), and parameters (Storybook/addon config) strictly separate, they answer different questions and none of them substitutes for another. args set on meta are inherited by every story and merged, key by key, with whatever each story sets itself. Global project behavior lives in two files you'll return to constantly: (stories, addons, framework) and (parameters, decorators, globalTypes, initialGlobals, tags). turns on a generated docs page, but only if is installed, it's no longer bundled. The common React tutorial typing idiom ( / ) is renderer specific; Angular's form is different and is covered next. And whatever you read about "CSF Factories" or "CSF Next," know that it's Preview status and React first as of 10.0, CSF3, what you just learned, is still the canonical way to write Angular stories, and there is no such thing as "CSF4."


Part 7. The Angular Renderer.

The Angular renderer specifically.
The rung where React examples stop working: two Angular packages, Angular flavored typing, moduleMetadata vs applicationConfig, standalone components, and an honest treatment of signal inputs.

Tier: Novice Lesson handle: angular renderer

Intuition.

Every Storybook lesson up to this one has quietly been written for React, because React is the renderer where the docs, the blog posts, and the copy pasted Stack Overflow answers all agree with each other. The moment you point Storybook at an Angular project, that agreement disappears. The generics look different. The decorators that wire up dependency injection have no React equivalent at all, because React doesn't have dependency injection. And the one feature every Angular team asks about first, do signal inputs show up in Controls, doesn't have a confident answer you can print in a lesson and trust in six months.

Think of Angular's relationship to Storybook like plugging a European appliance into a US outlet. The socket (Storybook's core: stories, args, controls, decorators) is the same shape everywhere. But the adapter, the renderer package that translates "here's a component and some data" into "here's a rendered DOM node", has to speak Angular's language: modules, providers, injectors, standalone components, dependency injection trees. (and its newer sibling ) is that adapter. This lesson is about learning to read the adapter's plug shape before you try to force a React example into it.

What's actually happening.

There are two packages now, and that's the fact most likely to bite you.

If you've only ever worked in one Angular on Storybook codebase, you may not know this split exists. As of the current release line (10.5.5 across the board), there are two separate npm packages that do the job of "render Angular components inside Storybook", the long standing package. It builds your Storybook with Webpack 5. This is the one most existing Angular + Storybook projects were set up with, going back years., the newer package. It runs its transform pipeline through the AnalogJS Vite plugin, giving you Vite's build speed instead of Webpack's.

Both are versioned in lockstep with the rest of Storybook (both sit at 10.5.5 right now, because all first party framework packages ship together). Neither is a "beta" or a "next" package, they're two supported, parallel choices, the same way and are two supported choices for React.

How to tell which one a repo uses: open and read the framework.name field.

If that string reads instead, you're on the Vite pipeline. This one line is more reliable than guessing from package.json alone, because package.json might have leftover devDependencies from a migration that didn't finish.

Which one should a given project be on?.

The official Angular framework docs state a version range for the Webpack package: documents support for Angular =18.0 =21 that want faster builds and access to the Vitest addon, the docs recommend migrating to.

Notice the careful wording there, and mine it deliberately: the docs recommend the Vite package for newer Angular versions wanting speed, they do not say the Webpack package is deprecated, and npm's registry carries no deprecation flag on either package. If you go looking for a blog post or a GitHub issue that says " is dead, migrate now," you're reading someone's opinion, not the documented status. A perfectly healthy, currently supported Angular 19 project on is not living on borrowed time. It's just not the pick you'd make today if you were starting fresh on Angular 21+.
Common misconception: " is deprecated, everyone needs to move to." Not documented. What is documented is a recommendation for newer Angular versions chasing build speed and Vitest addon support. Don't repeat the deprecation claim in a PR review or a migration doc, it isn't backed by the package registry or the framework docs.

Typing a story: the generic goes over the component, not over meta.

If you came up through React CSF3, you learned the idiom, with pulling its type from the meta object itself. Angular examples in the official docs consistently use a different, older style annotation: the generic is written directly over the component class.

Compare that mentally to the React shape you already know:

Both forms exist in Storybook's type system and both are legal TypeScript. The distinction to internalize is which one is idiomatic per renderer. If you paste a line into an Angular story file out of habit, it will very likely still compile, but it won't match the pattern every other Angular story in the codebase uses, and it signals "this person learned Storybook on React and hasn't adjusted yet." Match the surrounding file's convention.

moduleMetadata, the workhorse decorator, and the standalone rule.

Angular components rarely exist in isolation. They need directives imported, other components declared for their templates to reference, and services provided through dependency injection. moduleMetadata is the decorator that hands Storybook an approximation of an NgModule to satisfy those needs, and you'll reach for it constantly.

It takes the same three keys a real decorator would:

The rule that trips people up, stated flatly because it's easy to get backwards: standalone components go in imports, not declarations. declarations is for the classic NgModule style components that need to be declared before Angular's compiler will recognize them in a template. Standalone components already carry their own dependency graph, you import them the same way you'd import a module. Put a standalone component in declarations and you'll get a compiler error telling you standalone components can't be declared, which is Angular's own compiler protecting you from the mistake, but better to know the rule up front than to decode that error message under deadline.

moduleMetadata isn't scoped to just the meta object. You can apply it three ways:
At meta level, applies to every story in the file (the example above).
At story level, one specific story needs an extra provider or import the rest don't.
Globally in preview.ts, every story in the whole Storybook instance gets it, useful for something like a shared design system module every component depends on.

applicationConfig, for the providers that must live at the application root.

moduleMetadata's providers key registers services at whatever injector level Storybook's synthetic module sits at. That's fine for most services. But some Angular APIs are written as application root providers, the "provide style" functions like provideAnimationsAsync, provideHttpClient, and, and they need to be registered at the application root, not a feature module's root, or they silently don't take effect.

The motivating symptom, almost verbatim from real bug reports: you drop an Angular Material component into a story, the component renders, but every animation, a mat expansion panel that should slide open, a mat menu that should fade in, just snaps instantly or does nothing. The component isn't broken. The animations provider isn't wired up at the right injector level. That's the tell that you reached for moduleMetadata when you needed applicationConfig.

is your bridge when a dependency still ships a classic NgModule instead of provide style functions, it lets you fold that module's providers into the application config without rewriting the dependency.

Per story merge behavior, this is the subtle part.

You can apply applicationConfig again at the individual story level, inside a render function, and, this is the behavior worth committing to memory because it's easy to assume the opposite, the story level providers merge with the meta level ones. They don't replace them.

Concretely: if meta gives every story in the file provideAnimationsAsync, and one story's render adds provideHttpClient for a story that happens to make an HTTP call, that one story ends up with both providers active. You don't need to re list provideAnimationsAsync in the story to keep it. This mirrors how moduleMetadata composes across meta/story/global levels, Angular's Storybook decorators are additive by design, not last writer wins.

Angular decorator config accumulates across levels, it doesn't overwrite as you go deeper.

Running it.

With, Storybook isn't invoked as a bare CLI binary the way it often is in a React project, it's wired in as Angular CLI builders, so you run it the way you'd run any other Angular CLI target:

To scaffold a new setup, the entry point is the same generic command every renderer uses:

The initializer detects you're in an Angular workspace and wires the builders into angular.json for you.

Docs and Controls inference: Compodoc, not react docgen.

React's Controls addon infers prop tables by statically analyzing your component with. Angular has no equivalent built into the renderer core, instead, the Angular framework doc leans on Compodoc, a separate static analysis tool that reads your / declarations and their JSDoc comments to build the prop table Controls displays.

Without Compodoc wired in, argType inference is thin, you'll see controls, but they won't have the type aware editor widgets (a boolean toggle, a string field, a select of enum values) that React devs take for granted. When inference comes up short, you author argTypes by hand on the story or meta:

Signal inputs: an honest, unresolved spot.

Modern Angular has moved toward signal based reactive primitives, input, model, output, replacing the decorator based / for a lot of new code. They exist, they're used in real Angular 17+ codebases, and Storybook renders components that use them without complaint.

What this lesson will not tell you is that Controls automatically understands them. That claim shows up in forum threads and older GitHub discussions, and it is not something this guide can verify against a current, dated Storybook doc page for the 10.x line. What's actually documented reliably is the mechanism Controls depends on, Compodoc's static analysis, and Compodoc's ability to extract type information specifically from signal based inputs is the part in question.

The honest instruction: test it in your own installed version before you promise a teammate it "just works." Open a component that uses input or model, drop it into a story, and look at whether the Controls panel gives you a properly typed editor or a bare string field. If it's a bare string field, or nothing at all, fall back to hand authored argTypes, the same way you would for any component Compodoc can't fully introspect:

This isn't a workaround you should feel bad about reaching for, it's the same fallback React developers use for any prop can't infer cleanly (a prop typed as a complex union, say). Treat "author the argTypes by hand" as a normal tool in the kit, not a sign that something's broken.

One more package split consequence: your imports move with your framework choice.

Because and are two separate npm packages, the same symbols, Meta, StoryObj, moduleMetadata, applicationConfig, are exported from whichever one you actually installed. A story file copy pasted from a Webpack based project into a Vite based one (or vice versa) will have the right shapes but the wrong import specifier, and TypeScript will tell you the module doesn't exist rather than silently working.

Check framework.name in main.ts first (as covered above), and that tells you which import specifier every story file in the repo should be using.

The workflow (copy this).
Open and read framework.name to find out which of the two packages you're on. Use the matching import specifier everywhere.
Type the story with /, generic over the component class, not over.
Reach for for ordinary DI needs. Standalone components go in imports. Classic declared components go in declarations.
If a component silently loses animations, or otherwise looks like it's missing an application root level provider, switch to with the provide style function (provideAnimationsAsync, provideHttpClient, ).
If a story needs its own extra application level provider beyond what meta already supplies, return an applicationConfig key from that story's render, remember it merges with meta's providers, it doesn't replace them.
Enable Compodoc in angular.json  so Controls has something real to infer from. Hand author argTypes for anything it can't reach, including, as of today, possibly your signal inputs.
Run it via the Angular CLI builders: to develop, to build for CI/Chromatic.

Produce the artifact.

Take one real standalone Angular component from your app that has at least one and, if you have one, one signal input. Write its story file:

Then: open the Controls panel for it. If any input renders as a bare text field when you expected a richer control, note whether that input is a classic or a signal input. That single observation, which kind of input Compodoc handled cleanly and which it didn't in your installed version, is more useful to your team than anything a guide can assert in the abstract.

Pitfalls.
Putting a standalone component in declarations. Angular's compiler will reject it. The fix is always imports.
Reaching for moduleMetadata's providers when you needed applicationConfig. The tell is a component that renders correctly but is missing behavior that depends on an application root service, animations are the classic case.
Assuming a story level applicationConfig replaces the meta level one. It merges. If you're debugging "why do I have two of this provider," that's why, and it's expected, not a bug.
Copy pasting a story file between a project and a project without changing the import specifier. Same symbol names, different package.
Declaring signal inputs "just work" in Controls in a doc, PR description, or onboarding note. Say instead: "test this in the installed version; fall back to hand authored argTypes if Compodoc doesn't pick it up cleanly."
Calling deprecated. It isn't, per npm's registry or the framework docs. It's simply not the recommended pick for new Angular 21+ projects chasing Vite speed.
Typing an Angular story the React way  purely out of habit. It may compile, but it's off the documented Angular convention and inconsistent with the rest of the file.

Terms used., the Webpack 5 based Angular renderer package; documented for Angular =18.0 23.0., the Vite based Angular renderer package, running its transform pipeline through the AnalogJS Vite plugin; recommended for Angular =21 projects wanting faster builds and Vitest addon support.
framework.name, the field in that names which framework/renderer package is wired up; the fastest way to identify which of the two Angular packages a repo uses.
moduleMetadata, decorator supplying imports, declarations, and providers to approximate an NgModule around a story's component; usable at meta, story, or global (preview.ts) level.
standalone component, an Angular component that declares its own dependencies and doesn't need to be registered in an NgModule's declarations; goes in moduleMetadata's imports, not declarations.
applicationConfig, decorator supplying application root level providers via provide style functions (provideAnimationsAsync, provideHttpClient, ); merges across meta and per story render levels rather than overriding.
Compodoc, the static analysis tool Angular's Controls/docs inference depends on, reading / and JSDoc to build prop tables; enabled via in angular.json.
signal inputs, Angular's input, model, output reactive primitives; current Controls inference behavior for them in this release line is not verified, test locally, fall back to hand authored argTypes if needed.
Angular CLI builders, how is invoked: and, rather than a bare Storybook CLI binary.

Going deeper.
The CSF3 fundamentals this lesson assumes are covered on the previous rung: your first story and CSF3.
Args and how Controls turns them into an editable panel, the mechanism Compodoc feeds into, is covered in args, controls, and designing the story API.
Decorators in general (of which moduleMetadata and applicationConfig are Angular specific examples) get the full cross renderer treatment in decorators, parameters, and global context.
If your Angular workspace is years old and still assumes a pre 9.0 setup, the migration realities are in inheriting and upgrading a drifted Storybook.
TypeScript generics and annotation conventions in general (the vs distinction) are covered in the sibling typescript guide.

Check yourself.

Try to answer before expanding
Name the two packages and the build tool each is based on. How do you tell which one a given repo uses without asking anyone?
A component using provideAnimationsAsync renders in a story but its animations don't play. Which decorator is missing, and why doesn't moduleMetadata's providers key fix it?
You have a standalone component you need available in a story's template. Does it go in moduleMetadata's imports or declarations? What happens if you get it backwards?
Meta level applicationConfig supplies provideAnimationsAsync. One story's render returns its own applicationConfig with provideHttpClient. Does that story end up with one provider or two?
What tool does Angular's Controls/docs inference depend on, and what config do you set in angular.json to turn it on?
True or false, and why: "Signal inputs (input, model, output) are guaranteed to render correctly in the Controls panel in the current Storybook release." What should you do instead of trusting that claim?
Is deprecated? What's the actual documented recommendation for Angular =21 projects?

TL;DR.

Angular Storybook comes in two flavors, (Webpack 5, documented for Angular =18.0 =21 chasing speed), and framework.name in main.ts tells you which one you're reading. Type stories as /, not the React style form. Use for ordinary DI, remembering standalone components go in imports never declarations; reach for when a component needs application root providers like provideAnimationsAsync, the classic symptom is animations that just don't play. Story level applicationConfig merges with meta level, it doesn't replace it. Run it through Angular CLI builders. Controls inference runs on Compodoc, not react docgen, so enable in angular.json, and for signal inputs (input/model/output), don't promise they "just work" in Controls; verify in your installed version and hand author argTypes as a fallback. Import specifiers for Meta, StoryObj, moduleMetadata, and applicationConfig differ by which of the two packages you installed.


Part 8. Args Controls And Story Api.

args, controls, and designing the story API.
Controls as a mirror of your component's public API, deliberate argTypes, Compodoc driven inference on Angular, and custom render templates that stay reactive.

Tier: Novice Lesson handle: args controls story api

Intuition.

Picture a mixing board in a recording studio. Every fader is labeled, grouped by instrument, and has a sane default position, the engineer set it up that way on purpose, because an unlabeled wall of identical sliders is useless to the next person who sits down. Now picture the alternative: someone ripped the labels off, every fader defaults to noon, and half of them do nothing audible. You'd assume the board was broken. Usually it isn't, it's just unconfigured.

Storybook's Controls panel is that mixing board, and your component's / surface (or React props) is the mix. When you open a story and see a Controls panel full of generic text fields, a variant prop rendered as a free text box instead of a dropdown of three valid strings, a size prop that accepts any string instead of, that is not a Storybook problem. Storybook inferred what it could and showed you, honestly, that your component's public API doesn't declare its own shape strongly enough for a tool to guess it. The panel is a mirror. If the reflection looks messy, the fix is very often in the component, or in the metadata that describes the component, not in Storybook's config.

This lesson is about taking control of that mirror on purpose: authoring argTypes by hand instead of accepting whatever inference produces, understanding exactly where Angular's inference comes from (it is not what React uses), and writing custom render templates for components whose real world usage doesn't fit the default "render the component naked" story.

What's actually happening.

args are not "test data", they are the component's contract, rendered as a form.

An arg in Storybook is a named value that gets passed into your story's rendered component. For Angular specifically, the docs describe args as playing the same role that props play in React and that / bindings play in Angular. When a story defines.label, variant, and disabled are not just test fixtures. They are the component's actual public surface, the same properties a consuming team would bind to in a real template. When you change an arg in the Controls panel, Storybook re renders the component with new bindings, live, in the browser. This is why the Controls panel matters so much more than it looks like it should: it's not a debugging convenience, it's the fastest way for a design system consumer to learn "what can I even configure on this thing" without reading source.

That reframing has a consequence: if your Controls panel is bad, you are not just annoying yourself, you are handing every future consumer of the component a bad first impression of its API. A text control where a select belongs tells the consumer nothing about the valid values. A prop that's technically an EventEmitter showing up as an editable string field tells them nothing about when it fires or what it carries.

argTypes: the schema layer above args.

args are the values. argTypes are the schema that describes those values, what control type renders them, what the option list is, whether they're documented, whether they're even user editable at all. Storybook can infer a partial argTypes automatically (more on how, below), but inference is a floor, not a ceiling. Hand authoring argTypes is how you turn a guess into a deliberate design decision.

Notice each control type is chosen for what the value actually is, not left to default to text:
select, for an enum with more than a couple of options, or where you want a proper dropdown rather than a row of radio buttons.
radio, for a small, closed enum (2 4 options) where seeing all choices at once is more useful than a dropdown click.
boolean, a literal checkbox toggle, for genuinely binary props.
object, for props that are structured data (an options bag, a config object), Storybook renders a JSON editor.
text, reserved for values that really are free text, like a label or placeholder string. Using text for an enum is the smell this whole lesson is about.

description isn't cosmetic. It's the string that shows up in the generated docs table (covered properly in the lesson on autodocs), and it's often the only place a consumer will ever read what a prop is for, as opposed to what type it is.

Locking and hiding args that shouldn't be user pokable.

Not every should be an open fader on the mixing board. Some inputs exist for internal wiring, some are structural (a templateRef passed by a parent), and some you simply don't want a PM fat fingering in a demo. argTypes lets you hide a control entirely or make it present but disabled:

And meta level defaults are how you keep every story in the file from having to repeat the same baseline args:

This is the same "convention over repetition" idea you'll see again in the decorators/parameters lesson, meta is the place to declare what's true for the whole component, stories are the place to declare what's different about this particular story.

Angular's inference source: Compodoc, not react docgen.

This is the single most load bearing fact in this lesson, and it's easy to get wrong if you've worked in a React first Storybook shop before. In React, Storybook's automatic prop table and control type inference comes from react docgen, which statically parses your component file, its TypeScript types, and its JSDoc comments.

Angular does not use react docgen. There's no equivalent static analysis tool built into. Instead, Angular's docs and control inference come from Compodoc, a separate, general purpose Angular documentation generator that does its own static analysis pass over your codebase and emits a JSON manifest describing every component's inputs, outputs, types, and JSDoc comments. Storybook's Angular renderer reads that Compodoc JSON to populate prop tables and guess at control types.

Two different inference pipelines feed the same Controls panel, React's is automatic, Angular's requires an explicit build step.

The practical upshot: if you never turn Compodoc on, Angular's automatic inference has nothing to read from, and every story in your book ships with a thin, generic argTypes table, mostly text controls, mostly no descriptions, regardless of how well typed your component actually is. This is the number one reason a team inherits an Angular Storybook where "Controls just don't work well," and it's almost never a Storybook bug. It's a missing build step.

Turning Compodoc on.

Enable it on the Angular CLI builder in angular.json, on the storybook target:

turns the pass on; compodocArgs are passed straight through to the Compodoc CLI, tells it to emit the JSON export Storybook consumes (rather than a full HTML doc site), and sets the directory Compodoc scans from. Without this, Storybook's Angular renderer has no manifest to read, and falls back to whatever thin type information it can pull directly, which is far less than what Compodoc extracts from your JSDoc.
Common misconception: "Storybook reads my TypeScript types directly, so my strongly typed will automatically become a select control." Not on Angular. Compodoc is what performs that extraction, and it leans heavily on JSDoc comments, not just the bare type. A well typed input with zero JSDoc will produce a thinner prop table entry than a modestly typed input with a good comment. TypeScript types alone are necessary but not sufficient, write the comment.

Diagnosing a useless prop table.

Given a story where Controls looks wrong, generic text fields, no descriptions, missing options, walk this loop in order:
Is Compodoc even running? Check angular.json for on the storybook builder target. If it's missing or false, that's your answer, full stop, fix that first, because nothing downstream matters until the manifest exists.
If Compodoc is on, is there a JSON manifest being produced? Confirm the build actually runs Compodoc (you should see it in the build log) and that the args are present so the export format Storybook expects gets written.
If Compodoc is on and running, does the component itself have JSDoc? An with no comment above it gives Compodoc a bare type and nothing else to extract. Add a JSDoc block above the property.
If the component has JSDoc and Compodoc is running and the table is still thin, is the component's API itself genuinely under typed? A prop typed as (rather than a union of literal strings) has no enum for Compodoc or Storybook to discover, no matter how good the comment is. At this point the honest fix is not a Storybook config change at all, it's tightening the component's own TypeScript signature, which is exactly the "Controls panel as mirror" idea from the top of this lesson circling back.
Only after ruling out 1 4 should you reach for hand authored argTypes as the fix, and even then, treat it as documenting a component whose native typing genuinely can't express the constraint (e.g., the valid values come from a runtime config, not a literal union), not as a permanent patch over a component you could have typed better.

A diagnostic ladder, most "bad Controls panel" complaints resolve at step 1 or 2, not step 5.

The custom render + argsToTemplate pattern.

Sometimes a component's real usage isn't "render it alone", it's nested inside another component, wrapped in a parent that provides context, or composed with sibling elements. The default story just calls your component with its args bound directly; a custom render function lets you write an arbitrary template instead, while still keeping Controls fully wired up.

The naive way to do this would be to string interpolate the args directly into the template:

That looks like it works on first render, but it's dead on arrival for Controls: moving a slider in the panel changes args.label, but the template string was already interpolated once, at the moment render ran. There's no live binding left for Angular's change detection to pick up. Move the "size" control and nothing on screen updates.

The documented fix is argsToTemplate, which generates real Angular property bindings, that reference the props bag rather than baking in literal values:

walks the args object and emits something like, genuine Angular property bindings pointing at template variables. Because is also passed, Angular's change detection has live variables named primary and label to bind against. When Storybook updates an arg from the Controls panel, it's updating props, and the existing bindings pick the new value up the normal Angular way, through change detection, not through re running a string template from scratch. That's the whole reason this pattern exists: it lets you write a bespoke, nested, nothing like the default template while keeping the "drag a slider, watch it update live" behavior that makes Controls worth having in the first place.

The workflow (copy this).
Enable Compodoc first, before touching argTypes by hand. In angular.json, add to the storybook builder options. Verify: rebuild Storybook and check that a component with JSDoc'd inputs shows richer info in its docs/prop table than before.
Add JSDoc to your component's / properties if they're missing it, Compodoc extracts from comments, not just bare types. Verify: the Compodoc produced description text now appears in the Controls panel / docs table.
Audit the Controls panel for each story and ask, for every field: is this the right control type for what this value actually is? Replace inferred defaults with explicit argTypes entries (select+options, radio, boolean, object) wherever the value is an enum or structured data, not free text. Verify: an enum prop renders as a dropdown/radio group with only the valid options selectable, not a free text box.
Write a description for every argType you touch. Verify: the docs prop table (see the autodocs lesson) shows meaningful sentences, not blank cells.
Hide or lock args that aren't meant to be user poked with or. Verify: internal/structural inputs no longer clutter the Controls panel.
Set sensible defaults at the meta.args level so every story starts from a reasonable baseline and only overrides what's actually different. Verify: a brand new story with an empty still renders sensibly.
If a story needs a bespoke template (nested inside another component, wrapped with sibling markup), write a custom render returning, and use inside the template rather than string interpolating values directly. Verify: dragging a Controls slider on this story updates the rendered output live, exactly like a default story would.
When a prop table looks thin or wrong, run the diagnostic ladder (Compodoc enabled? manifest generated? JSDoc present? type itself under typed?) before assuming you need to hand author more argTypes.

Produce the artifact.

A worked example, tying the whole workflow together for a ChipComponent that must always render inside a wrapper:

angular.json (excerpt):

chip.component.ts (excerpt, the JSDoc is what Compodoc will extract):

chip.stories.ts:

This gives you: real dropdown/boolean controls instead of guessed text fields, a locked out that isn't pretending to be user editable data, a sensible meta level default so Base needs zero args of its own, and a custom template story (InsideAChipList) that still reacts live to Controls because it uses argsToTemplate.

Pitfalls.
Assuming Angular infers argTypes the way React does. It doesn't, no Compodoc, no meaningful inference, regardless of how good your TypeScript types are.
Enabling Compodoc but skipping JSDoc. Compodoc needs the comments to produce descriptions and richer inference; a bare with no comment still yields a thin entry even with Compodoc running.
String interpolating args directly into a custom render template. It looks correct until someone touches a Controls slider and nothing re renders, argsToTemplate exists specifically to avoid this dead end.
Treating hand authored argTypes as the first move instead of the last. If the honest diagnosis is "the component itself is under typed" or "Compodoc isn't even wired up," patching argTypes by hand hides the real problem rather than fixing it, and the next consumer of the component still gets a bad time reading its source.
Leaving EventEmitters editable in Controls. They aren't values a user sets, they're events the component fires. Hide them from the table or they'll confuse anyone poking around.
Forgetting meta level args defaults, which forces every single story to repeat the same baseline args instead of overriding just what's different.

Terms used.
args, named input values passed into a story's rendered component; for Angular, these map onto the component's / bindings.
argTypes, the schema describing each arg: its control type, options, description, and Controls panel visibility.
control type, which UI widget the Controls panel renders for an arg (select, radio, boolean, object, text, among others).
Compodoc, a static analysis documentation generator for Angular that Storybook's Angular renderer relies on to populate prop tables and infer control types, by reading component code and JSDoc comments and emitting a JSON manifest.
react docgen, the equivalent static analysis tool used by React flavored Storybook for prop inference; explicitly not what Angular uses.
meta, the default export of a stories file, declaring the component under test plus shared args, argTypes, and decorators for every story in the file.
render function, a per story override that returns a custom shape instead of using the default auto generated rendering.
argsToTemplate, a helper that converts an args object into a string of Angular property bindings  referencing live template variables, keeping a custom template reactive to Controls changes.

Going deeper.
The decorators, parameters, and global context lesson covers moduleMetadata and applicationConfig in depth, both of which you'll usually need alongside custom render functions once a component has real dependencies.
The documentation designers and PMs actually read lesson is where the description strings you write in argTypes actually surface, in the generated docs prop table.
The Angular renderer lesson covers the two current Angular packages  and the / typing convention this lesson's examples rely on.
For the broader idea of a component's public API being a design decision worth scrutinizing on its own, independent of any particular tool, see the design systems guide.

Check yourself.

Try to answer from memory before expanding.
A teammate says "Storybook's Controls panel is broken, everything shows up as a text box." What's your first diagnostic question, and why is it usually not a Storybook bug?
What tool does rely on for prop table and control type inference, and what does it read to produce that information?
Two config surfaces need to both be true for Angular's inference to work well. Name them.
Why does string interpolating args directly into a custom render template break Controls, even though it renders correctly the first time?
What does argsToTemplate actually generate, and why does that specific output keep the story reactive?
Give one example of an arg that should be hidden from the Controls panel entirely, and the config that hides it.
In the Angular args model, what do args map onto in the component itself?

TL;DR.

A messy Controls panel is usually a message about your component's public API, not a Storybook misconfiguration. On Angular, prop table and control inference comes from Compodoc's static analysis of your JSDoc comments, not react docgen, so it must be explicitly enabled ( in angular.json) or you get thin, hand author everything inference by default. Beyond enabling Compodoc, take deliberate control: hand author argTypes with explicit control types (select, radio, boolean, object) and descriptions instead of trusting defaults, hide or lock args that shouldn't be user editable, and set sensible defaults at the meta level. Args map onto real /, so changing them re renders with new live bindings, which is exactly why custom render functions must use rather than string interpolating values, since only real bindings stay reactive to Controls changes. When a prop table looks wrong, walk the diagnostic ladder, Compodoc enabled, manifest generated, JSDoc present, then and only then "is the component's type itself under typed", before reaching for a hand authored override.


Part 9. Decorators Parameters And Globals.

Decorators, parameters, and global context.
Supplying what args cannot, theming, viewports, i18n, and provider trees, via decorators at three levels, globalTypes toolbars, and per story globals.

Tier: Intermediate Lesson handle: decorators parameters globals

Intuition.

Think of a story like an actor walking onto a stage to deliver a line. Args are the actor's own props and costume, the things that belong to them specifically (a button's label, a card's imageUrl). But an actor doesn't build the stage, doesn't rig the lighting, and doesn't decide whether the audience is watching in "dark theatre" or "matinee daylight" mode. Someone else supplies that, the venue.

Decorators are the venue. They wrap around the actor (the rendered story) and supply the surrounding context: a router, a padding box, a themed background, a dependency injection tree of services the component silently expects to exist. Globals are the house lighting board, a switch the audience (you, in the Storybook toolbar) can flip mid show, and every actor on stage reacts to it without being told individually. Parameters are the venue's inventory sheet, static facts like "this theatre seats 400" or "the docs page for this story should render in iframe mode", configuration about the story, not behavior wrapped around it.

The confusion that trips almost everyone up: decorators and globals often work together to produce the same visible effect (a themed story), which makes them feel interchangeable. They are not. A decorator is a hard coded wrapper; a global is a value that changes at runtime and a decorator reads it. You can have one without the other, and understanding which one your teammate did without will save you from a very confusing debugging session six months from now.

What's actually happening.

Three levels, one composition order.

Storybook lets you attach decorators at three places, and they don't override each other, they compose, like nested Russian dolls:
Story level, decorators on the exported story object. Narrowest scope, applies to that one story only.
Meta level, decorators on the default exported meta. Applies to every story in that file.
Preview level, decorators in. Applies to every story in the entire Storybook.

The composition order is outside in from preview becomes meta becomes story, meaning the preview level decorator wraps everything, and the story level decorator is closest to the actual component:

Preview decorators are the outermost layer; story decorators sit closest to the component.

If you register multiple decorators at the same level (an array), they nest in the order listed, the first one in the array ends up outermost among that group. Practically: put your broadest, most structural wrapper (a router or a DI provider tree) at the preview level, and your narrowest, story specific tweak (a to test wrapping) at the story level.

Angular's componentWrapperDecorator, two documented forms.

Angular components frequently need visual or structural wrapping that has nothing to do with the component's own inputs, margin so a tooltip doesn't clip, a bordered container so you can see a transparent background, a parent that provides layout. componentWrapperDecorator is the Angular specific tool for this, and it comes in two shapes.

Form 1, a template callback receiving the story as a string. You get the already rendered story markup as a string and return a new template with it interpolated in:

This is the quick and dirty option, good for spacing, borders, background colors, anything that's pure markup and doesn't need its own Angular logic.

Form 2, a component reference. Instead of a template string, you pass an actual Angular component class. That component's template must contain, this is the non negotiable contract, because is the slot where Storybook projects the story's rendered output:

Use the component reference form when the wrapper needs to be a real Angular component, one with its own lifecycle hooks, its own styles encapsulation, or its own inputs you want to configure alongside the story.
Common misconception: People assume componentWrapperDecorator's string form lets you inject Angular directives or bindings into the wrapper. It doesn't, the string is concatenated as static markup, not compiled as an Angular template with its own component context. If you need actual Angular behavior in the wrapper (directives, pipes, change detection), you need the component reference form or moduleMetadata.

moduleMetadata at the global level, and its real cost.

moduleMetadata supplies the Angular module shape a story needs: imports (NgModules or standalone components), declarations (components referenced in templates), and providers. It's usually applied at the meta level for a single component's stories. But nothing stops you from putting it in preview.ts, so every story in the whole Storybook automatically gets, say, a shared HttpClientModule, a mock auth service, and a design system module:

This feels efficient the day you write it, no component author ever has to remember to import SharedUiModule again. But it creates invisible coupling. A story that renders only because of a global import is a story that lies about its own dependencies. Six months later someone deletes SharedUiModule from a component's real feature module (because the component migrated to standalone imports, say), the app breaks in production, but the Storybook story keeps rendering happily, because the global decorator is still quietly propping it up. The story file, read on its own, tells you nothing true about what the component actually needs to run.

The pragmatic rule: global moduleMetadata is fine for things that are genuinely global and never meaningfully vary, a design system's root theming module, for instance. It is a trap for anything that's really a per component dependency (a specific service, a specific feature module) that you're only globalizing to save typing.

Parameters vs. decorators vs. globals, three different jobs.

These three get lumped together because they're all configured in similar looking objects in preview.ts and meta, but they do fundamentally different jobs:

A useful test: if changing the value should make the toolbar light up with a new selection, it's a global. If it configures how an addon behaves and never changes while you're looking at a story, it's a parameter. If it's a function that changes what wraps the story, it's a decorator.

Registering a globalTypes toolbar control.

globalTypes in preview.ts is how you tell Storybook "there is a piece of ambient state called theme (or locale), and I want a toolbar button for switching it":

initialGlobals sets the starting value so your Storybook doesn't boot into an undefined theme state. Registering the globalTypes entry alone does nothing visible to your components, it only builds the toolbar UI. The actual effect comes from a decorator that reads the current global and acts on it:

A globalTypes toolbar control only becomes visible behavior once a decorator reads it.

Story globals (v9+), pinning context per story without a bespoke wrapper.

Before story globals existed, if you wanted one specific story to always render in dark mode regardless of the toolbar's current setting, you had to write a one off decorator just for that story. Storybook 9 introduced story globals: a globals key you set directly on a story, which pins that story's ambient context (theme, viewport, locale) independent of whatever the toolbar is currently set to:

This story will always render themed dark in Storybook's UI, in docs, and in any snapshot tooling that respects globals, without you writing a decorator, and without disturbing the global toolbar state for every other story on the screen. It's the difference between "flip the house lights for the whole audience" and "put this one actor under their own dedicated dark spotlight regardless of the house lights."

Viewports and backgrounds, core, not addons, in 9+/10.x.

If you've read older tutorials, you'll see instructions to and. As of the 9.x line, both viewport and backgrounds were folded into Storybook core, you don't install them as separate addons anymore. The import paths also moved: instead of importing from, current code imports from; similarly, actions moved to and highlight moved to. This mirrors a broader pattern in the 9 becomes 10 line: was dismantled, and pieces of it (actions, controls, interactions, viewport, backgrounds, measure, outline, toolbars, highlight) became built into the core package under new import specifiers, while a few things (, ) remain separate installs.

Practically, this means parameters.viewport and parameters.backgrounds work out of the box in a fresh 10.x Storybook with no extra addons entry in main.ts, but if you're reading a codebase's main.ts and see an line, that's a signal the project predates this consolidation (see L09 for what a drifted config like this costs you).

The workflow (copy this).
Decide the scope of what you're supplying. Ask: does every story need this (preview level), does this component's stories need it (meta level), or does one story need a one off tweak (story level)? Put the decorator at the narrowest level that's actually true.
Pick the right Angular decorator for the job.
Need Angular imports/declarations/providers scoped to the module system becomes moduleMetadata.
Need root/application level providers (animations, HTTP client) becomes applicationConfig (see L03).
Need visual/structural wrapping markup or a wrapper component becomes componentWrapperDecorator.
If the context should be user switchable, make it a global, not a hardcoded decorator value. Register it in globalTypes with a toolbar block, set a sane initialGlobals, then write (or reuse) a decorator that reads.
If one story needs to buck the global trend, use story globals, not a bespoke decorator. Pin directly on the story object.
Before promoting anything to preview.ts, ask whether it's genuinely universal. If it's a dependency only some components need, keep it at the meta level even though it's more typing, the alternative is a story that silently depends on global setup and lies about its own requirements.
Sanity check your main.ts/preview.ts import specifiers against the current core vs addon boundary., are core, still need explicit installs.

Produce the artifact.

A preview.ts that demonstrates all three decorator levels working together, a globalTypes toolbar, story level globals, and a deliberately flagged global moduleMetadata risk:

And a component file showing meta level and story level decorators layered on top of that preview:

Pitfalls.
Confusing a global with a parameter. parameters.backgrounds configures the backgrounds addon's static options (what colors appear in its menu); globals.theme is the ambient, user switchable value your own decorator reads. Setting parameters.theme in the hope that it "just works" like a global does nothing, parameters aren't watched for change, they're read once as configuration.
Forgetting in a component reference wrapper. If you pass a component to componentWrapperDecorator and its template has no, the story silently renders nothing inside the wrapper, there's no error, just an empty frame.
Treating global moduleMetadata as free. It isn't. Every story that only renders because of a preview level import is a story lying about its real dependencies, and, critically for teams using Chromatic, global decorators imported from barrel files in preview.ts over invalidate TurboSnap's dependency graph. TurboSnap decides which stories to re snapshot by tracing which files a story's build actually imports; if preview.ts imports a barrel file (an index.ts that re exports dozens of unrelated modules), any change anywhere in that barrel gets attributed to every single story in the project, because preview.ts sits at the root of every story's dependency tree. The result: an unrelated one line change somewhere in a giant shared barrel silently forces a full rebuild across your entire Storybook instead of the handful of stories that actually changed. See L10 for the full cost model of this at the CI level.
Assuming decorator order doesn't matter. It does, preview wraps meta wraps story. If your preview level decorator sets document.body's theme attribute and a story level decorator also tries to set it, the story level one runs closer to the component and "wins" visually, but both still execute, this can produce surprising flicker or duplicate side effects if either decorator has side effects beyond pure wrapping.
Story level globals silently doing nothing if no decorator reads that key. Pinning on a story has zero visible effect unless some decorator (at any level) actually reads context.globals.theme. The global is just a value sitting in context until a decorator consumes it.
Reaching for the old addon packages out of habit. Installing in a 10.x project isn't just unnecessary, it's a sign the setup guide you're following is stale, viewport and backgrounds are core now, and the addon package registrations may not even resolve the way old tutorials expect.

Terms used.
Decorator, a function that wraps a rendered story in additional markup, providers, or context. Composable across story, meta, and preview levels.
Parameter, static configuration data consumed by Storybook core or an addon; does not change at runtime; merges across levels (story wins on conflict).
Global, a runtime, user switchable piece of ambient context (theme, locale, viewport) exposed via context.globals to any decorator or addon that chooses to read it.
globalTypes, the preview.ts config that registers a global's toolbar UI (title, icon, selectable items).
initialGlobals, sets the starting values for registered globals so Storybook doesn't boot in an undefined state.
Story globals, a globals key set directly on an individual story (v9+), pinning that story's ambient context independent of the toolbar's current state.
componentWrapperDecorator, Angular specific decorator for wrapping a story in markup (template callback form) or a wrapper component (component reference form, which must contain ).
moduleMetadata, Angular decorator supplying imports, declarations, and providers at story, meta, or preview level.
Barrel file, an index.ts (or similar) that re exports many unrelated modules from one entry point; importing it pulls in the whole graph as a dependency, which is what makes it dangerous inside preview.ts.
TurboSnap, Chromatic's optimization that traces the bundler dependency graph to snapshot only stories actually affected by a commit; a full rebuild is triggered when files imported by preview.ts change (see L10).

Going deeper.
L03, the Angular renderer specifically covers applicationConfig in depth, including how it merges providers across meta and per story render functions.
L04, args, controls, and designing the story API is the companion lesson on the piece of story configuration that isn't covered here, the props/inputs a story author controls directly, as opposed to the ambient context this lesson covers.
L09, inheriting and upgrading a drifted Storybook walks through recognizing stale addon installs (like a separately installed viewport/backgrounds addon) as a drift signal.
L10, running Storybook as a governed product follows the TurboSnap over invalidation tripwire planted in this lesson all the way through to its CI cost.

Check yourself.

Try to answer before expanding
You have a decorator in preview.ts, another in a story file's meta, and a third on one specific story. In what order do they wrap around the rendered component, which is outermost?
What's the structural requirement on a component you pass to componentWrapperDecorator in its component reference form?
Why is a global moduleMetadata in preview.ts risky, beyond just "it's less explicit"? Name the specific downstream tooling consequence.
A story renders in dark theme regardless of what the toolbar is set to, and there's no custom decorator in the story file. What v9+ feature is most likely responsible?
True or false: parameters.viewport requires installing in a Storybook 10.x project.
What's the actual test for distinguishing a "global" from a "parameter" when you're staring at a preview.ts you didn't write?

Answers:
Preview level is outermost, then meta level, then story level closest to the component.
Its template must contain, which is where Storybook projects the rendered story.
It creates invisible coupling (a story renders only because of hidden global setup), and specifically it over invalidates TurboSnap's dependency graph if the global decorator imports from a barrel file, any change anywhere in that barrel forces a full rebuild across every story, since preview.ts sits in every story's dependency tree.
Story globals ( set directly on the story object).
False, viewport (and backgrounds) are core in 9+/10.x; the addon package isn't needed.
If changing the value would light up a toolbar selector and can change live without touching code, it's a global. If it's static configuration read once by Storybook/an addon and never flips at runtime, it's a parameter.

TL;DR.

Decorators wrap a story's rendering at three composable levels (preview becomes meta becomes story, outermost to innermost); Angular's componentWrapperDecorator does this with either a template string callback or a wrapper component that must contain. Parameters are static config for Storybook/addons, decorators are wrapping behavior, and globals are runtime switchable ambient context read by decorators, three different jobs that look similar in preview.ts but aren't interchangeable. globalTypes + initialGlobals build a toolbar control; story level globals (v9+) let one story pin its own context without a bespoke decorator. Viewports and backgrounds are core in 9+/10.x, not separate addon installs, with import paths moved to etc. And a global moduleMetadata in preview.ts, especially one importing from a barrel file, buys convenience today at the cost of invisible coupling now and forced full TurboSnap rebuilds later.


Part 10. Documentation Autodocs And Mdx.

Documentation designers and PMs actually read.
Autodocs as the free floor and MDX as the real deliverable, docs that answer the questions non engineers actually arrive with.

Tier: Intermediate Lesson handle: documentation autodocs and mdx

Intuition.

Picture your Storybook as a building. Autodocs is the concrete foundation slab, it gets poured automatically the moment you tell it to, and it's structurally fine, but nobody wants to hang out on a foundation slab. It's a table of names, types, and default values, generated for free from whatever your components already expose. It's useful. It's also not what a designer or a PM came looking for.

Here's the thing nobody tells junior Storybook writers: engineers and non engineers arrive at your docs asking completely different questions. An engineer wants to know the prop signature so they can wire up a binding, autodocs answers that instantly. But a designer opens the same page asking "which of these three button variants do I use, and when?" A PM opens it asking "what can this component actually do, does it support a loading state, can it be disabled, does it handle errors?" Neither of those is a row in a props table. A props table lists, it does not tell anyone that secondary is for de emphasized actions inside a modal footer, or that tertiary should never appear twice in the same view. That distinction is what the actual humans reading your docs are there for, and it only exists if you write it down.

This is the gap MDX closes. Autodocs is the floor everyone gets automatically. MDX is the deliverable you build on top of it, a real page where prose sits next to live, running examples, where "when to use this" gets its own section with the same seriousness as "how to configure this," and where your do/don't guidance is enforced by actual rendered stories instead of a paragraph someone will eventually stop believing.

What's actually happening.

Autodocs: the mechanism, precisely.

Autodocs is controlled entirely by the tags array, and it can be switched on at three different scopes:

Per component, on the meta object in a story file:

On an individual story, when you want a docs page generated even though the component itself isn't tagged:

Globally, in, so every component gets a docs page unless it opts out:

And the escape hatch, a specific component opting out of a global default:

Think of tags as a set that gets unioned across scopes, global adds autodocs to everything, and a component level subtracts it back out for just that one file. That's the entire control surface: three places to turn it on, one tag to turn it back off.
Common misconception: "Storybook comes with docs built in, I just need and I'm done." Not anymore. As of Storybook 9+, was dismantled and docs are no longer bundled. If you scaffold a fresh Storybook and add without the docs addon installed, nothing renders, there's no docs UI to render it. You must explicitly run:

first. This trips people upgrading from older Storybook installs the most, because their muscle memory says "autodocs just works", it did, in the version they last touched.

The packages that no longer exist.

Two addons you may remember, or may find referenced in stale tutorials, were removed in v9 and will not install, used to show a raw source code panel alongside a story., used to add GitHub flavored Markdown support (tables, strikethrough, task lists) inside MDX.

If a blog post or an old internal wiki page tells you to install either, that instruction is stale. Don't reach for them, there is no drop in replacement bundled by default; if you need GFM style tables in your MDX prose, you write standard Markdown tables (which MDX already supports at the CommonMark level) rather than reaching for the removed addon.

MDX: prose that runs your stories, not prose that describes them.

An file is Markdown with JSX embedded in it, and, critically for docs that don't rot, it can import and render your actual story objects, not a hand typed copy of your component's usage.

The failure mode MDX exists to prevent: someone writes a docs page with a fenced code block showing "here's how you use the Alert component," and six weeks later the component's API changes and nobody remembers to update the fenced block. Now your docs actively lie. A live story embedded in MDX can't drift like that, if the component's API changes and the story doesn't get updated to match, the story itself breaks in Storybook's UI, which is a loud, visible failure instead of a silent, embarrassing one.

A minimal MDX docs page:

Notice what's doing the real work here: the prose under "When to use which variant" is answering the designer's actual question, not "what props exist" but "which one, when." The references are pulling in stories you already wrote and already keep passing, so the examples in the doc are provably current, because they're the same code Storybook renders everywhere else.

Where descriptions actually come from, for Angular.

This is the piece that trips people coming from React tutorials. In React, autodocs infers prop descriptions via, reading TypeScript types and adjacent comments. Angular does not use that tool. As covered in depth in L04, Angular's docs and Controls inference runs through Compodoc, which performs static analysis of your component source and specifically reads JSDoc comments on your and properties:

Compodoc must be enabled in angular.json on the Storybook builder for any of this to reach the docs page:

If you skip this, autodocs will still render, it'll show the input name and its type, but the description column stays blank, and Controls will offer a bare text field instead of a proper dropdown for a union type. The JSDoc comment isn't decoration; it's the actual data source. Skip it and your "free" autodocs floor is a table with no descriptions at all, which brings you right back to the "props table doesn't answer their question" problem, just faster.

Making usage guidance first class, and keeping it honest with stories.

The single highest leverage thing you can do in an MDX docs page is give "when to use this" and "do/don't" the same structural weight as "how to configure this", and then back every claim with a story, so a reviewer (or a future you) can catch drift.

And the stories backing that, ordinary CSF3, nothing exotic:

Because DontUseForPassiveStatus is a real story, it renders in Storybook's own story list and can be exercised by interaction tests or visual regression tooling exactly like any other story. Your "don't" example can't quietly stop compiling the way a fenced code block can, if the component's API changes underneath it, the story breaks visibly instead of leaving stale prose that no longer matches reality.

Composition examples belong here too.

The other question designers and PMs ask that a props table can never answer: "does this work combined with that other component?" Show it as a story, embed it in the MDX page:

Autodocs supplies the floor; MDX prose and live stories supply the answer to the question non engineers actually asked.

Shipping the docs, not just writing them.

A docs page nobody can reach is a docs page that doesn't exist. The practical endpoint of all of this is a static build:

(wired via the Angular CLI builder as covered in L03, commonly ). That static output, HTML, JS, and your MDX rendered docs pages baked in, gets hosted somewhere durable and linked from wherever your team actually looks: a README, an internal wiki, a Slack channel topic. Once you publish that URL, it stops being "docs you wrote" and starts being your design system's public surface, the thing designers bookmark, the thing PMs link in a spec, the thing a new engineer opens before they ask a question in Slack. Treat the published URL with the same seriousness you'd treat a public API: don't let it 404, don't let it drift months behind main, and don't bury it three folders deep where nobody finds it twice.

The workflow (copy this).
Install the docs addon if it isn't already present, remember, it's not bundled:
Decide your autodocs default. For most component libraries, turn it on globally in preview.ts and opt specific components out, rather than opting every component in one at a time:
For each / you want documented, write a JSDoc comment above the property describing what it does and when to reach for non default values, not just repeating the type.
Confirm Compodoc is enabled in angular.json  so those comments actually surface in the docs page and in Controls.
For any component that's more than a trivial wrapper, write a companion ComponentName.mdx file next to ComponentName.stories.ts. Structure it as:
a short "what this is" paragraph
a "when to use which variant" section aimed squarely at the designer's question
live embeds for the primary variants
a "do / don't" section backed by real stories, not prose alone
a composition example showing the component alongside its most common neighbor
Build the static Storybook and check the docs page renders as expected before treating it as shippable:
Publish the static build somewhere durable and link it from your project's README or wiki. That link is now the design system's front door, keep it current.

Produce the artifact.

Take one component in your own Storybook and give it a full documentation pass:
Add JSDoc comments to its / properties describing intent, not just type.
Confirm is reaching it (globally or per component) and that its autodocs page shows populated descriptions, if it doesn't, check Compodoc is enabled before assuming autodocs is broken.
Write a ComponentName.mdx file with: an intro paragraph, a "when to use which variant" section, at least one live embed, and a do/don't pair backed by two real stories (one "do," one "don't").
Add one composition story showing the component nested inside another component from your library.
Run and confirm the MDX page renders with working live examples, not broken imports.

Pitfalls.
Assuming autodocs ships out of the box. In v9+, it doesn't, install explicitly or does nothing visible.
Writing usage guidance as prose only, with no story backing it. A "don't do this" sentence with no matching story is a claim nobody can verify and nobody will maintain. Six months later it's either wrong or ignored.
Duplicating code into fenced Markdown blocks instead of embedding real stories. The moment the component's API changes, the fenced block silently lies. A live breaks loudly instead.
Forgetting Compodoc. Without in angular.json, your carefully written JSDoc comments never make it into the docs page or Controls, you'll wonder why descriptions are blank.
Reaching for or. Both were removed in v9. Stale tutorials still reference them; installing them will fail or do nothing useful.
Treating the props table as the whole documentation job. It answers "what's the API," which is an engineer's question. It doesn't answer "which one do I use" or "what can this do", those need dedicated prose sections, written on purpose.
Building a static Storybook once and never re publishing it. A stale published docs URL erodes trust fast, once a PM catches it showing a variant that no longer exists, they stop trusting the link and go back to asking in Slack.

Terms used.
Autodocs, the mechanism that auto generates a docs page (props table, description, live canvas) for a component, at meta, story, or global scope., the addon package that must be explicitly installed in v9+ to get any docs UI at all; no longer bundled via.
MDX, Markdown with embedded JSX, used to author a docs page that mixes prose with live, running Storybook stories rather than static code snippets.
Compodoc, the static analysis tool Angular's Storybook integration uses to extract prop types and JSDoc descriptions for autodocs and Controls, in place of React's.
/, MDX blocks  that render a real, referenced story inline in a docs page.
Do/don't stories, ordinary stories authored specifically to demonstrate correct and incorrect usage, embedded in MDX so the guidance can't silently drift from the component's real behavior.

Going deeper.
L04, args, controls, and designing the story API for how Compodoc driven inference feeds Controls.
L03, the Angular renderer specifically for the CLI builder wiring this lesson's distribution step relies on.
L08, play functions, interaction tests, and the test runner for exercising the same do/don't stories with automated interaction assertions.
L10, running Storybook as a governed product for treating the published docs URL as a maintained product surface rather than a one time export.
design systems for the broader practice of documenting a shared component library for cross functional audiences.

Check yourself.

Try to answer before expanding
Name the three places can be set, and the tag that opts a single component back out of a global default.
What must be explicitly installed in Storybook 9+ before autodocs will render anything, and why?
For an Angular component, where do prop descriptions in the docs page actually come from, and what tool reads them?
Why is embedding a live in an MDX page more reliable long term than pasting a fenced code block example?
Name the two addons removed in v9 that older tutorials might still tell you to install.
A designer opens your docs and asks "which of these three variants do I use?" What section of your MDX page is supposed to answer that, and why doesn't the autodocs props table already answer it?
What's the practical last step that turns "docs I wrote" into "the design system's public surface"?

TL;DR.

Autodocs (, set at meta/story/global scope, opt out with ) is the free props table floor, but in v9+ you must explicitly install to get it at all, and / no longer exist. For Angular, descriptions come from JSDoc comments parsed by Compodoc, not from types alone, enable in angular.json or the table stays blank. The real deliverable is an MDX page that composes prose with live, referenced stories: a "when to use which variant" section answering the designer's question, a "what can this do" narrative answering the PM's, and do/don't and composition guidance backed by actual stories so it can't silently drift out of date. Ship it by building a static Storybook and publishing the docs URL as your design system's real public surface.


Part 11. The Accessibility Addon.

The accessibility addon.
Running axe core inside stories to find, scope, and prove a11y failures, including the states nobody manually navigates to.

Tier: Intermediate Lesson handle: a11y addon

Intuition.

Think about how most teams actually check accessibility today: someone opens the app, tabs through the visible screen, maybe runs a browser extension once before a big release, and calls it done. That catches the happy path. It does not catch the disabled button that has no accessible name, the modal that traps nothing when you open it, or the validation error that flashes on screen but is invisible to a screen reader because it isn't wired to the input it describes. Nobody manually navigates to "the form after I submit it with bad data" during a casual pass. They navigate to the form as it loads.

Storybook already isolates every state of every component as its own addressable story, the empty state, the error state, the loading state, the disabled state. That isolation is exactly the lever you need for accessibility testing, because axe core (the audit engine most a11y tooling is built on) doesn't care whether a DOM tree came from a "real" page or a story canvas. It just scans whatever's there and reports violations against WCAG derived rules. If your story is the error state, axe scans the error state. You get a violation for the un labeled error message the moment you write the story that renders it, not months later when a user files a support ticket.

This is the promise of: turn every story you already wrote into a checkpoint, and make the invisible states, the ones only your code renders and no human casually clicks through to, enforceable rather than aspirational.

What's actually happening.

It's a separate install. Despite Storybook 9/10 folding a long list of former "essentials" addons into core (actions, controls, viewport, backgrounds, and others), was not one of them. It remains its own package, versioned in lockstep with the rest of Storybook at 10.5.5. If you scaffold a fresh project and don't see a11y results, this is almost always why, nobody ran the install.

Then register it like any other addon, in:

Once it's wired in, every story gets a new "Accessibility" panel next to Controls and Actions. Open a story, open that panel, and axe core runs against the rendered canvas automatically.

Reading the violations panel, don't stop at the headline. The panel groups results into roughly three buckets: violations, passes, and incomplete (things axe couldn't fully determine). The bucket that matters is violations, and each one carries three pieces of information you need to actually act on it:
The rule ID, a stable axe core identifier like, label, or. This is the thing you google, the thing you put in a ticket title, and the thing you use to check whether a rule should ever be suppressed project wide.
The impact level, axe classifies violations as minor, moderate, serious, or critical. This is your triage signal. A critical violation on a submit button blocks a screen reader user from completing the core task. A minor violation is worth a ticket, not a blocked PR.
The offending node, axe gives you the actual DOM node (often as a CSS selector or serialized HTML snippet) that failed the rule. This is what turns "accessibility is bad somewhere in this component" into "line 34 of chip.component.html, the that never got an when is true."

The workflow that actually improves code is: read the rule ID, note the impact, then map the offending node back to the template that produced it. If the panel says failed on, you go to the component's template, find that button, and ask why it has no text content and no /. The fix is almost always small once you've located it, the addon's job is locating it, not guessing the fix for you.

The v9 API changes, know these exactly, because old blog posts and Stack Overflow answers will mislead you. Storybook 9 changed the shape of the a11y parameter in a way that breaks copy pasted config from older tutorials:
The manual parameter was removed. In older versions you could set on a story to stop it from auto running in the panel and instead run only via the test runner. That flag is gone.
The element parameter was replaced by context, which is axe core's own Context API shape, the same object axe's run function accepts natively for scoping. If you previously wrote, that key no longer does anything; you write parameters.a11y.context instead (shown below).
A new globals.a11y.manual was added. This moves the "don't auto run" switch from a per story parameters flag to Storybook's globals system, the same mechanism that drives things like theme or viewport switching across a whole session. Practically: you can now flip a global toolbar/UI control to pause automatic a11y runs across the board (useful when you're mid refactor and don't want a wall of red), rather than annotating individual stories.

If you see parameters.a11y.manual or parameters.a11y.element in something you're reading, it's stale v8 and earlier documentation. On 10.5.5, the current shapes are parameters.a11y.context and globals.a11y.manual.

Scoping a scan with context. By default, axe scans the whole rendered story canvas. That's usually right, you want to know about everything your component put on screen. But sometimes the canvas legitimately contains more than "the component under test": a wrapping decorator that adds page chrome, a third party widget you don't own, or a large composite story that intentionally renders several unrelated things side by side for a documentation page. Scanning all of that either drowns your real violations in noise or reports on code you can't fix.

That's what context is for, it's axe core's own Context API, so it accepts the same shapes axe itself does: a CSS selector, an element, or an include/exclude object.

or, to include one region and explicitly exclude another:

The judgment call is: scope down when the extra DOM in the canvas is not yours to fix or is not part of what the story is demonstrating. Don't scope down just because a violation is inconvenient, that's the failure mode covered next.

The isolation false positive class, the single most important judgment skill in this lesson. A story renders a component in isolation, by design. That's the whole value of Storybook. But it means a story frequently lacks things a real page provides "for free": a on the document, a single establishing the top of the heading hierarchy, a landmark, surrounding nav landmarks that make an inside the story make sense as a heading level three rather than an orphan.

So when the panel reports something like "heading levels should only increase by one" or "document should have one main landmark," you have to ask a real question before doing anything: is this a genuine defect in the component, or is it purely an artifact of the story rendering the component with no page around it?
If a component's internal heading is an because the design system always nests cards two levels under a page's, and the story renders the card alone, axe will flag the heading jump from nothing to. That's a false positive created by isolation, not a component bug. Options: add a decorator that wraps the story in a minimal representative structure (a fake + shell), or accept the violation for that one rule on that one story with a documented reason.
If a component genuinely never moves focus into itself and never returns focus to the trigger on close, that is not a story artifact, that's a real defect a screen reader or keyboard user will hit in production, and the story is doing its job by exposing it in an environment with no other page furniture to hide it.

The undisciplined shortcut is to blanket disable whichever rule is complaining, page in parameters.a11y.config.rules with at the project level and never think about it again. That silences real defects in every other story alongside the false positives you meant to suppress. The disciplined version is per story, per rule, and documented:
Common misconception: "A red violation in the a11y panel means the component is broken." Not always, it might mean the story is missing page level context the component assumes exists. The skill isn't reacting to red; it's telling the two situations apart and only suppressing the one that's genuinely not the component's fault.

Authoring stories whose entire purpose is to expose a failure. Once you accept that isolation is a feature, the natural next move is to deliberately write stories for the states most likely to hide accessibility bugs, states a manual click through almost never reaches:

Each of these stories is a deliberate trap, not an accident. You write DisabledIconOnlyButton specifically because "disabled + icon only + no label" is a combination someone will eventually ship. Then you fix the component (add a required prop, wire the error message's id into the input's, move focus on modal open) and re run the exact same story to prove the violation is gone, the story doesn't change, only the component under it does. That before/after on one fixed story is the actual proof artifact; it's stronger than a general "we ran axe and it's green" claim because it shows the specific failure class being closed.

A violation is either an isolation artifact to scope away, or a real bug to fix and re prove on the same story.

Honest limits, say this out loud to your team, don't let the panel imply more than it delivers. Axe core is a static and structural checker. It's excellent at catching missing labels, bad contrast ratios, incorrect ARIA usage, and structural landmark/heading problems. It cannot tell you:
Whether keyboard tab order is sane and every interactive element is actually reachable and operable via keyboard alone, that requires you or the test runner to actually traverse the component with a keyboard.
Whether a screen reader announces state changes in a sensible, non confusing order, axe can tell you an ARIA live region exists or that markup is valid, not whether the resulting spoken experience makes sense to a real screen reader user.
Whether visual focus indicators are perceivable enough in practice, or whether motion/animation causes real discomfort.
General usability for assistive technology users, axe is a floor, not a substitute for testing with real screen readers (VoiceOver, NVDA, JAWS) and real keyboard only navigation.

Treat a green a11y panel as "no known structural violations," not "accessible." It buys you the automatable slice of accessibility bugs; the rest still needs a deliberate manual keyboard pass and at least one screen reader pass before you call a component accessible.

Connecting forward. This addon running locally in the panel is the same axe core engine that Chromatic's UI Tests run in CI once you've wired Storybook into that pipeline, UI Tests cover exactly three things: visual regressions, interaction (play function) results, and accessibility violations, all compared against approved baselines on every build. What you're learning here, reading a violation down to rule/impact/node, scoping with context, and telling isolation artifacts apart from real bugs, is the exact judgment you'll need when the same failures show up as a CI status check instead of a local panel.

The workflow (copy this).
Install the addon explicitly, it is not bundled:
Register it in 's addons array.
Open any story, click the Accessibility panel, and read the violations tab.
For each violation, note: rule ID, impact level, offending node/selector.
Map the offending node back to the component's template/source.
Ask: is this violation caused by the story's lack of page structure (isolation artifact), or is it owned by the component?
Isolation artifact becomes scope with parameters.a11y.context, or disable the specific rule for that specific story with a comment explaining why.
Component bug becomes fix the source.
If you fixed the source, re run the same story and confirm the violation is gone from the panel.
For the failure states nobody clicks through to manually (disabled+no label, error not announced, modal no focus), write a dedicated story per state so the scan runs on it automatically, forever, without anyone remembering to check it by hand.
Never let axe be the only check, schedule a manual keyboard traversal and a screen reader pass for anything the panel can't evaluate.

Produce the artifact.

Take one component you already have stories for (or write a small one) and produce these concrete files:

Run Storybook, open all three stories, and confirm in the panel: (1) shows a violation at serious or critical impact, (2) shows zero violations for that rule, (3) shows the scan is scoped and not reporting on. That side by side is the artifact, screenshot or note the before/after violation count for the pair in (1)/(2) as your proof of fix.

Pitfalls.
Installing nothing and wondering why there's no panel. is not part of core or essentials in 9.x/10.x, it must be installed and added to addons explicitly.
Copying parameters.a11y.manual or from old tutorials. Both were removed/replaced in v9. Use globals.a11y.manual to pause auto running, and parameters.a11y.context (axe's Context API shape) to scope a scan.
Blanket disabling a rule project wide because one story's isolation artifact tripped it. That silences the same rule everywhere, including on stories where it's a real bug. Disable per story, per rule, with a one line comment saying why.
Treating a green panel as "fully accessible." Axe cannot evaluate real keyboard traversal quality or how a screen reader actually announces things. It's a floor, not a certification.
Never writing failure state stories. If every story you author is the happy path, the addon only ever tells you the happy path is fine, which nobody doubted. The value is in stories built specifically to expose the disabled/error/modal without focus states.
Scoping down context reflexively to make a violation disappear, rather than asking first whether the extra DOM in scope is legitimately not yours to fix. Scoping should shrink noise, not hide real defects.

Terms used.
axe core, the open source accessibility rules engine that scans rendered DOM and reports WCAG mapped violations; it's the engine under and under Chromatic's accessibility checks.
Violation / impact / node, the three parts of an axe result: which rule failed, how severe (minor/moderate/serious/critical), and which specific DOM element failed it.
Context API, axe core's own mechanism for scoping a scan to part of the page, via a selector or an include/exclude object; Storybook's parameters.a11y.context passes directly into it.
Isolation artifact, a violation that exists only because a story renders a component alone, without the page level structure (landmarks, heading hierarchy, lang) that would normally surround it in production.
Landmark, an ARIA/HTML region role (main, nav, banner, etc.) that lets assistive tech users jump directly to a page section instead of reading linearly.
Focus management, deliberately moving keyboard focus (e.g., into a modal on open, back to the trigger on close) so keyboard/screen reader users aren't stranded.

Going deeper.
decorators, parameters, and global context, the mechanism (parameters, globals) that a11y.context and globals.a11y.manual build on.
play functions, interaction tests, and the test runner, the sibling automated check that, alongside this one, feeds Chromatic's UI Tests.
running Storybook as a governed product, where a11y checks stop being a local panel and become an enforced CI gate.
the accessibility guide, the deeper, addon independent treatment of accessibility principles this lesson assumes.

Check yourself.

Try to answer before expanding
Why isn't the accessibility addon just always present in a fresh Storybook install?
A story reports a violation. What question do you ask before deciding whether to suppress it?
What changed about the manual and element a11y parameters in Storybook 9, and where did their replacements land?
When is scoping a scan with context the right call, and when is it a red flag that you're hiding a real bug?
Name two things axe core cannot tell you, even with a fully green violations panel.
Why write a story like DisabledIconOnlyButton on purpose, instead of only writing stories for valid, expected usage?

TL;DR.

is a separate install (10.5.5) that runs axe core against every story's rendered canvas. Read violations down to rule ID, impact, and offending node, then trace the node back to source. In v9+, manual and element were replaced by globals.a11y.manual and parameters.a11y.context (axe's own Context API), use context to scope a scan to a subtree when the rest of the canvas isn't yours to fix. The hardest skill is telling isolation false positives (missing page level landmarks/headings the story never had) apart from real component defects, and handling each deliberately instead of disabling rules wholesale. Write stories whose entire purpose is exposing failure states, unlabeled disabled controls, unassociated error messages, unmanaged modal focus, then re run them after a fix as your proof. Axe can't catch everything: keyboard traversal and screen reader experience still need manual passes. This same engine, running the same checks, is one of the three pillars (visual, interaction, accessibility) of Chromatic's UI Tests once this moves into CI.


Part 12. Play Functions And Interaction Tests.

Play functions, interaction tests, and the test runner.
Turning stories into assertions with play functions, and choosing the right runner now that the Vitest addon has superseded the test runner.

Tier: Advanced Lesson handle: play functions and interaction tests

Intuition.

Every story you've written so far is a diorama. It sits there rendered, looking correct, and you, a human, walk up, look at it, maybe wiggle a control, and decide "yep, that's right." That's real value. But it doesn't scale, and it doesn't run in CI at 2am when someone merges a change that breaks the delete button.

A play function is what happens when you hand the diorama a tiny robot arm. After the story renders, the robot arm reaches in, finds the delete button, clicks it, waits for the confirmation modal, types "yes" into a field, clicks confirm, and then checks that the item actually disappeared. If any of those steps fail, the story fails, not silently, but with a red X in the sidebar and a paused screenshot of exactly where the arm got stuck.

The important mental shift: the story stops being just a rendering fixture and becomes a rendering fixture and a test. You get both from one artifact. That's the whole pitch of interaction testing in Storybook, you're not writing a separate test file that re mounts the component with different plumbing; you're attaching behavior directly to the same story a designer clicks through in the sidebar.

The second half of this lesson is less romantic but just as consequential: which tool actually runs these play functions in CI, headlessly, and reports pass/fail? For years the answer was, a Playwright based runner that opened your built Storybook in a real browser. That tool now carries an explicit superseded notice in its own docs. The current path is (renamed from, stabilized in Storybook 9), which runs your stories as Vitest tests instead. Picking the wrong one for your project's build tooling is an easy way to burn an afternoon, so we'll draw that decision tree out explicitly for Angular specifically, because Angular is mid migration between two renderer packages and the "right" runner depends on which one you're on.

What's actually happening.

The anatomy of a play function.

A play function is a property on the story object, sitting right next to args and render. Storybook calls it after the story mounts, and hands it a context object containing (among other things) canvasElement, the DOM node the story rendered into.

Notice the shape of that recipe: query, act, assert.
scopes your queries to this story's rendered DOM, not the whole document, important once you have dozens of stories mounted in a test run.
userEvent fires realistic browser events (a real click, a real sequence of keydown/keypress/input for typing) rather than synthetic React/Angular internal triggers, so your play function exercises the same event path a real user would.
expect is the assertion library, jest/vitest flavored matchers like toBeInTheDocument, toHaveBeenCalled, toHaveTextContent.
fn wraps a value in a spy so you can later assert it was called, and with what.
Common misconception: "Play functions are Storybook's version of unit tests, so I don't need a separate test file." Not quite, see the boundary section below. Play functions test integrated, rendered behavior through the DOM; they are closer to component level integration tests than to isolated unit tests of a pure function or a service.

The current import surface, and why it moved.

Every symbol above, expect, userEvent, within, fn, comes from one package. Not. That's the detail that trips people up when they're pattern matching off a blog post or a Stack Overflow answer from 2024.

Here's the timeline you need to hold in your head: Storybook went through a broad de scoping of its import surface where framework agnostic testing utilities moved from the old scoped package naming into a flatter namespace (the same wave that moved, and the manager/preview/theming internals). The old package is frozen at version 8.6.15, it still exists on the registry, it will still resolve, but it will never receive another fix. If you today in a 10.x project, you're pinning yourself to dead code that happens to still type check.

The mental model: is not "a new competing package," it's the same functionality relocated to be a peer of the storybook core package rather than a separately versioned scoped dependency. Grep your codebase for imports whenever you touch a story file, that grep alone is a fast drift detector.

fn as the Angular bridge.

This is the piece that actually matters for Angular authors, because Angular's event model doesn't map onto React's the way it's usually explained.

In React flavored Storybook docs, fn is usually shown wrapping a callback prop, and you assert the prop function got called. Angular components don't take callback props; they emit through, and a story's args map onto a component's inputs and outputs (per the framework's own docs, args are described as "equivalent to React props, Angular inputs and outputs"). So the recipe is: wrap the arg that corresponds to the component's output binding in fn, let Storybook's Angular renderer wire it up as the event handler, trigger the interaction, and assert on the spy.

This is the same "spy on the callback, click the thing, assert the spy" shape you'd use for a React onDelete prop, the only Angular specific wrinkle is remembering that the arg you're spying on corresponds to an, and the value it's called with is whatever your passed through.

Interactions is core now, and where to watch it happen.

If you've been reading older tutorials, you may have seen a step: "install." Skip that instruction. Interaction testing, the play function mechanism itself, and the Interactions panel in the Storybook UI, is core functionality as of Storybook 9+ and remains so in 10.x, not a separate addon you opt into. It merged into core the same way actions, controls, viewport, backgrounds, and several other former essentials addons did.

What you get for free, with zero install: open any story with a play function, and Storybook's UI shows an Interactions panel alongside Controls, Actions, and Docs. It lists every step your play function executed, each userEvent.click, each expect, as a row. Click a row and Storybook rewinds the DOM to that exact moment in the interaction sequence, so if step 4 of 6 is where things went sideways, you're looking at the actual broken DOM state at step 4, not guessing from a stack trace. Failed steps show red with the assertion's expected vs actual diff inline. This is the single best debugging loop interaction testing offers, it turns "why did my test fail" from a print statement hunt into a visual scrub bar.

A play function's steps stream into the Interactions panel as they execute, each one scrubbable.

The runner decision: Vitest addon vs. test runner.

This is the fact you cannot get from vibes, you have to know the current state of two specific packages.

is the older mechanism. It's a Jest/Playwright based CLI that takes your built Storybook (a static output directory), launches a real headless browser against it, walks every story, executes every play function, and reports pass/fail as a normal test suite, which is exactly why it plugs cleanly into any CI pipeline that already runs jest shaped output. Its current published version is 0.24.4, and its own documentation now carries an explicit notice: "the test runner has been superseded by the Vitest addon." That's not a subtle deprecation buried in a changelog, it's stated in the docs themselves.

is the current path. It was previously named, and was renamed and stabilized as in the Storybook 9 line. Instead of spinning up a separate browser automation harness, it turns your stories into Vitest test files, running through Vitest's own runner, meaning interaction tests, unit tests, and (via sb.mock automocking, more below) mocked modules all live in the same test running pipeline, the same watch mode, the same coverage report. Minimum supported Vitest is version 3; Vitest 4 became supported as of Storybook 10.

The decision tree, stated plainly:

The Vitest addon is the recommended path everywhere it can run; the test runner is the fallback, not the default.

What this means concretely for Angular.

This is where the two package Angular situation from earlier lessons stops being a footnote and starts being load bearing.
If you're on (the Webpack based package), your Storybook build pipeline is Webpack, full stop. The Vitest addon's story to test transform leans on the Vite pipeline for speed and module handling; it is explicitly recommended for Vite powered frameworks. On a Webpack based Angular project you are, practically, in the lane, it doesn't care what bundler built your static Storybook output, because it drives a real browser against the already built site. Your play functions still work identically; what differs is which tool executes them in CI.
If you're on, you're Vite powered (through the AnalogJS Vite plugin), which puts you squarely in the addon vitest lane the ecosystem is optimizing for. This is one of the concrete reasons the framework docs recommend migrating to for newer Angular versions: not just faster dev server rebuilds, but landing on the test running path that isn't carrying a superseded notice.

Put bluntly: if you inherit a Webpack based repo with a healthy setup already wired into CI, that is not automatically "wrong" or something to rip out today, it still functions, and the docs don't say it's been removed, only superseded. But if you're setting up interaction testing fresh, or scoping an upgrade, treat "which package are we on" as the fork in the road that answers "which runner do we install."

Storybook Test, the bigger unified picture.

Play functions and the runner choice are pieces of a larger story Storybook calls Storybook Test, a Vitest powered testing surface introduced in v9 that treats one story as the input to three different kinds of check at once:
Interaction, the play function mechanics covered above.
Accessibility, axe core violations, the same engine the accessibility addon (covered in the previous lesson) surfaces, now runnable as part of the same automated pass rather than only a manual sidebar check.
Visual, Chromatic snapshot comparison sitting on top, catching pixel level regressions interaction and a11y checks structurally cannot.

Alongside this, Storybook 9 introduced the Test Widget in the UI, a panel offering watch mode (tests re run as you edit), coverage reports, and story generation/editing directly from the interface. The framing to hold onto: one story, three lenses, one Vitest powered execution path, rather than three disconnected tools you have to wire together yourself.

The boundary: what interaction tests catch, what they don't.

This is worth being precise about, because it's easy to over or under invest in play functions once you have them.

What interaction tests catch that a typical unit test does not: they exercise your component rendered, wired into whatever decorators and providers your story sets up, receiving real DOM events. A unit test of an Angular service method proves the method returns the right value for given inputs, it says nothing about whether the button that's supposed to call that method actually has a click handler bound to it, whether that handler is on the right element, or whether the two Angular inputs your template depends on are still being passed through correctly after someone refactored moduleMetadata. Interaction tests catch wiring regressions: the disconnected click handler, the swapped label, the confirm dialog that stopped rendering because a decorator broke.

What interaction tests do not catch: They don't tell you the button is the wrong shade of blue, that padding drifted 4px, or that a font failed to load, visual regressions live outside the DOM structure/assertion world interaction tests operate in, however did they render "correctly" in terms of structure and behavior. That's the province of visual regression testing, Chromatic, sitting as the third lens in Storybook Test above interaction and accessibility. Interaction tests also don't validate business logic in isolation the way a focused unit test of a pure function does, if your calculateDiscount function has an off by one, a play function clicking through a checkout flow might still pass if the visible price happens to look plausible; a unit test asserting catches it directly and far faster.

The practical rule of thumb: unit tests for logic, interaction tests for "does this component's rendered behavior do what its args promise," visual regression for "does it still look right." Each catches a different shape of bug; none subsumes the others.

Module automocking with sb.mock.

Storybook 10.0 introduced module automocking via a new sb.mock API, explicitly modeled on Vitest's vi.mock. The direction it points at: instead of manually constructing fake versions of a service or HTTP client and threading them through moduleMetadata providers for every story that needs an isolated component, you'll be able to declare "mock this module" and have Storybook substitute it, working across both Vite and Webpack builders, and in both dev mode and static production builds.

Treat this as the mocking direction to know about, not a recipe to copy verbatim yet, the exact call signature isn't nailed down here, and getting it wrong in a lesson is worse than leaving it directional. When you reach for it in a real project, check the current sb.mock docs for the exact shape before writing it into a story.

The workflow (copy this).
Confirm your import source. Every play function file imports expect, userEvent, within, fn from, never.
Write the story's args first, including a fn wrapped arg for any you intend to assert on.
Scope your queries with at the top of the play function, don't query the raw document.
Drive the interaction with userEvent, click, type, tab, in the same order a real user would.
Assert with expect, both on visible DOM state (toBeInTheDocument, toHaveTextContent) and on your fn spies (toHaveBeenCalled, toHaveBeenCalledWith).
Open the story in Storybook's UI and check the Interactions panel, step through it to confirm each recorded step is what you expected before you trust the green check.
Decide your runner based on your Angular package: becomes install and configure (Vitest 3+, Vitest 4 supported as of SB10). (Webpack) becomes remains the working option, understanding it's officially superseded and not where new investment is going.
Wire the chosen runner into CI so play functions gate merges, not just local sidebar clicks.
Layer visual regression (Chromatic) on top for the class of bug interaction tests structurally can't see, don't try to make play functions do double duty as pixel checkers.

Produce the artifact.

A CSF3 story file with a play function testing an Angular component's emitted output, using the current import surface:

Package level decision recorded alongside it, in your project notes or README:

Pitfalls.
Importing from instead of. It'll still resolve (frozen at 8.6.15) and mislead you into thinking everything's current when it's quietly stale.
Installing. It doesn't need installing, interactions is core in 9+/10.x. If a tutorial tells you to install it, the tutorial predates the merge.
Querying document instead of scoping with. Works fine with one story mounted, breaks or gives false positives once multiple stories are on screen (e.g., during a full test runner sweep).
Forgetting await on userEvent and expect calls. Both are async; a play function that doesn't await its steps will report false passes because assertions run before the click has actually settled.
Wrapping the wrong arg in fn for an Angular output. The spy needs to be the arg name matching the binding, not an arbitrary prop, check what moduleMetadata/the component's name actually is before wiring the story.
Installing by default out of habit. Check which Angular package ( vs ) you're on first; installing the test runner on a Vite powered project skips the tool the ecosystem is actually investing in.
Treating a passing interaction test as proof the UI "looks right." It proves the DOM structure and event wiring behave as asserted, nothing about pixels, layout, or color. That's Chromatic's job.
Writing a play function so long it replaces your whole E2E suite. Interaction tests are component level, not full flow browser tests; if a play function is orchestrating five components and three routes, it's grown past what this tool is for.

Terms used.
Play function, a function attached to a story that runs after render, used to drive and assert on the story's behavior., the current package exporting expect, userEvent, within, fn for use in play functions; supersedes the frozen (8.6.15).
userEvent, fires realistic, sequenced DOM events (click, type, tab) rather than synthetic single event triggers., scopes DOM queries to the current story's rendered subtree.
fn, wraps a value as a spy so a play function can assert it was called and with what arguments; used on Angular bound args to assert emissions.
Interactions panel, the Storybook UI panel (core, not an addon) listing and letting you scrub through each recorded play function step., Playwright/Jest based CLI that runs play functions against a built, static Storybook in a real headless browser; superseded per its own docs (currently 0.24.4)., the current Vitest powered test running addon (renamed from, stabilized in v9); recommended on Vite powered frameworks; minimum Vitest 3, Vitest 4 supported as of Storybook 10.
Storybook Test, the v9+ unified testing story spanning interaction, accessibility (axe core), and visual (Chromatic) checks on the same story, plus the Test Widget (watch mode, coverage).
sb.mock, Storybook 10.0's module automocking API, modeled on Vitest's vi.mock, working across Vite/Webpack builders and dev/static builds.

Going deeper.
Documentation designers and PMs actually read, the docs half of what a story produces, alongside the test half covered here.
The accessibility addon, the axe core lens that Storybook Test runs alongside interaction and visual checks.
Inheriting and upgrading a drifted Storybook, for when you land in a repo still wired to or the frozen import and have to decide whether/how to move it.
Running Storybook as a governed product, where CI gating on interaction tests fits into a broader ownership model.
For Vitest fundamentals underneath the addon, see testing strategy and testing in ci.
For the DOM querying idioms within/userEvent are built on, see testing library.

Check yourself.

Try to answer before expanding.
What three step shape does a typical play function follow, and what do within, userEvent, and expect each contribute to it?
Why does in a fresh 10.x project count as a code smell even though it still compiles?
You're spying on an Angular component's output binding to assert it fired. What do you wrap it in, and where does that wrapped value need to live in the story object?
True or false: you need to before play functions will show up in the Storybook UI. Why or why not?
A repo is on (Webpack) with a working CI job. Is that setup "wrong"? What would push you toward instead?
Give one bug an interaction test would catch and one it would not. What tool catches the one it misses?
What does sb.mock take its inspiration from, and what's the current honest state of what you know about its exact API?

TL;DR.

Play functions turn a story into an assertion by running after render and driving the DOM with userEvent, scoped with, checked with expect, all imported from, not the frozen. Wrap Angular bound args in fn to assert emissions. Interactions is core in 9+/10.x, no addon install needed, and the Interactions panel lets you scrub through failing steps visually. For running these headlessly in CI, (renamed from, min Vitest 3, Vitest 4 supported as of SB10) is the current recommended path, especially on Vite powered frameworks; (0.24.4) still works but is explicitly superseded in its own docs. On Angular specifically: projects fit the Vitest addon lane cleanly, while Webpack based projects are more naturally in test runner territory unless mid migration. Interaction tests catch wiring and behavior regressions that unit tests miss, but not visual ones, that's Chromatic's job, stacked as the third lens in Storybook Test alongside interaction and axe core accessibility checks. Module automocking via sb.mock (10.0, modeled on vi.mock) is the mocking direction to watch, not yet a settled recipe.


Part 13. Inheriting And Upgrading A Drifted Storybook.

Inheriting and Upgrading a Drifted Storybook.
The load bearing rung: audit an unfamiliar before touching it, then modernize the addon list, run the import migrations, sequence the major version jumps, and untangle whatever convention drift grew up alongside the config.

Tier: Advanced Lesson handle: inheriting a drifted storybook

Intuition.

Every other lesson in this guide assumed you were building a Storybook. This one assumes you just inherited someone else's, a repo you didn't write, a folder nobody has opened in eighteen months, and a Slack message that says "can you get Storybook working again, it's been red on CI for a while."

Think of it like buying a house that's been rental property for a decade. The wiring mostly works. Some of it was upgraded properly by a previous owner, some of it was "temporarily" patched in 2019 and never revisited, and there's a breaker box with three breakers labeled in handwriting you don't recognize. You do not start this job by ripping out the wiring you don't understand. You start by walking the house room to room with a clipboard, writing down what's there, and only then deciding what to fix, what to leave, and what order to do it in.

Storybook drift is exactly this. The framework moves fast, three major versions in the last two years, an addon ecosystem that got substantially rebuilt ( doesn't exist as an installable thing anymore), and import paths that changed shape entirely ( became ). A folder that was correct when someone set it up in 2023 is now built from packages that are frozen, deprecated, or renamed, wired together with APIs that may or may not still work. Your job is triage first, surgery second.

What's actually happening.

There are really four different kinds of "drift," and conflating them is how upgrades go wrong:
Version drift, the installed Storybook version is behind current. This is the most visible kind (CI badge, ) and the one people jump to fix first, which is often a mistake because you haven't yet audited what depends on the old behavior.
Addon drift, the addon list references packages that were merged into core, renamed, or discontinued. is the marquee example: it used to bundle actions, controls, backgrounds, viewport, and more as one install; as of the current major line those capabilities are built into Storybook core, and itself is frozen at version 8.6.14, it will never receive another release. A that still lists it isn't necessarily broken, but it's telling you the person who wrote it hasn't looked at this file since before the split.
Import path drift, code that imports from package names that have been renamed. becomes is the one that bites hardest because it's used in nearly every interaction test.
Convention drift, nothing to do with packages at all. This is the human layer: three different people wrote mocking strategies because nobody agreed on one, stories that only render because of a decorator someone added globally and forgot about, sidebar titles that no longer describe what's actually in the folder. This is the drift that upgrade tooling cannot see or fix, because it isn't a version mismatch, it's an accumulated lack of shared convention.

The mistake most people make is treating all four as one problem ("upgrade Storybook") and doing it in one giant commit. The workflow below treats them as four sequential passes, each independently verifiable, each landing green.

Each stage should leave Storybook running and green before you move to the next.

The audit, in detail.

Before you change a single line, produce a written findings list. Not a mental note, an actual document (even a scratch markdown file) that answers:
Framework package and builder. Is this (Webpack 5) or? What does framework.options say? Is there a stray webpackFinal or viteFinal override, and does it still do anything useful or is it working around a bug that's since been fixed upstream?
Stories globs. What does stories in main.ts actually match? Inherited configs frequently have globs that no longer match anything (components got moved, folders got renamed) or that accidentally sweep up test fixtures.
The addon list, line by line. For each entry: is it still a real, separately installed package, or was its functionality absorbed into core? Is the version pinned to something ancient?
Everything in preview.ts. Global decorators, global parameters, globalTypes, initialGlobals, tags. This file has outsized blast radius, a global decorator here silently changes every story in the project, and it's the single most common place convention drift hides.
Anything patched, vendored, or forked. entries, a copy pasted node modules file with a comment like, a forked addon living in. These are landmines: they were written against a specific old version's internals and will silently stop working (or silently keep "working" while doing nothing) after an upgrade.

Write all of this down as a findings list before changing anything. You want a document you can hand to a teammate that says "here is what's here, here is what's stale, here is what I don't yet understand." This also gives you a rollback map, if something breaks three steps later, you know what the original state was.
Common misconception: "The addon list is fine, it's just missing a few new ones." In practice the more common failure is the opposite, the addon list has entries for packages whose functionality has been folded into core, so the config is carrying dead weight (and occasionally genuine conflicts, if a core feature and a stale addon both try to register the same UI panel).

Mapping the addon list against reality.

This is the single highest leverage piece of drift detection, because it's almost purely mechanical once you know the mapping. The following capabilities used to require separate addon installs and are now built into Storybook core: actions, controls, interactions, viewport, backgrounds, measure, outline, toolbars, and highlight. If any of these appear as explicit entries in an inherited main.ts addons array, they're very likely leftover, the config predates the consolidation and nobody cleaned it up when the addon started being a no op (or, in older transitional versions, a compatibility shim)., the bundle that used to pull in most of the above in one install, is not being iterated on anymore; the last version it will ever have is 8.6.14. If you see it in a dependency list on a project that's meant to be current, that's a strong signal the whole setup hasn't been touched since before that consolidation happened.

What's still genuinely a separate install, and should stay in your dependency list if you use it, and. Notably, docs are not bundled by default anymore, if the project relies on autodocs and you don't see explicitly installed, that's a gap, not drift; you need to add it.

A worked example of what you're likely to find, and what it should become:

The workflow (copy this).

This is the sequence, staged so Storybook stays green (or at least, staged so you know exactly which commit broke it if it doesn't):

1. Audit, write findings, change nothing.
Read main.ts/main.js, preview.ts, every addon in package.json, and grep the repo for anything importing from. Note the framework/builder pair, the stories globs, and anything patched or forked. Commit nothing yet; produce the findings doc.

2. Reconcile the addon list.
Remove anything that's now core (actions, controls, interactions, viewport, backgrounds, measure, outline, toolbars, highlight). Remove. Confirm is present if autodocs is used anywhere. Confirm, are present if the project actually uses them, and removed if it doesn't. Run Storybook. It should still boot, this stage is subtraction, not a version bump.

3. Run the import migrations, mechanically.
This is a find and replace pass across the codebase, not a design decision:

And delete outright, these packages were removed, not renamed, so there is no replacement import to swap in:
If any story or test file uses these, the removal is the whole fix, go find what the story was leaning on the addon for (usually source code display or GFM rendering in MDX) and decide whether the project still needs that capability at all, rather than hunting for a drop in replacement that doesn't exist.

Run Storybook and your test suite again. Everything up to this point should be pure mechanical translation with no new capability and no behavior change.

4. Sequence the 9.0 breaking surface.
If the inherited project is on 8.x or earlier, this is the first real major version jump, and it's the bigger of the two breaks you'll face, bigger than 10.0's, which is a surprise to people who assume the newest jump is always the scariest. Before touching the version number, confirm the environment can actually support it:
Node 20+
TypeScript 4.9+
npm v10+ / yarn v4+ / pnpm v9+

Then the file level changes:
must be valid ESM. CJS globals, require, dirname, filename, are gone. If the inherited main.js has a require call in it (common for reading a tsconfig.json path or a webpack alias), that line has to be rewritten in ESM terms before the upgrade will even boot.
Relative imports need explicit file extensions. becomes (or, matching your module resolution setup).
Framework version floors were raised: Angular 18+ (15, 17 dropped), Svelte 5+, Next.js 14+, Lit 3+.
was dropped entirely, if the project used it, there's no direct upgrade path for that specific package; it needs to move to a different builder pairing.

5. Sequence the 10.0 breaking surface.
This is a narrower jump, by design, the Storybook team scoped 10.0 to a single breaking change: Storybook is now ESM only, meaning CommonJS support was removed. If the project already made it through step 4 cleanly (its main.ts is real ESM, no stray require), the remaining checklist is short:
tsconfig.json needs a moduleResolution that supports the condition, bundler, node16, or nodenext. If the inherited tsconfig has or is missing the field, that's the fix.
Any local addon paths and core.builder setting must be fully resolved using rather than a bare relative string, this is a change in how Storybook expects those to be specified, not optional stylistic cleanup.
Flag the Node version floor rather than asserting one. Different official sources give different numbers for the minimum Node version on 10.x, and I do not have a single number I can stand behind here. Write down in your findings doc that this needs verification against whatever Storybook is telling you at upgrade time (the CLI itself will refuse to run and tell you if Node is too old), rather than hard coding a number into your team's docs.

6. Diagnose and address convention drift.
This is the pass that has no automated tooling, because it isn't a version problem. Walk the stories folder by folder looking for:
Duplicated wrapper components, two or three near identical / components that do the same job, because nobody realized one already existed.
Competing mock strategies, one set of stories mocks a service with moduleMetadata providers, another set has a hand rolled fake class, a third imports a jest.mock style stub that doesn't even run under Storybook's renderer. Pick one, document it, and treat the others as a backlog, not a today problem.
Stories that only render because of a global decorator. Check preview.ts for a decorator that, say, wraps every story in a router or a theme provider. Some stories only work because that global exists, if you ever remove or change it, they'll break with no local indication of why. Worth a comment at minimum; worth an explicit per story decorator if you have time.
Titles that no longer match the intended sidebar taxonomy. in a meta object where the component moved folders eighteen months ago and nobody updated the string.
Dead stories for deleted components. A file sitting next to a component that no longer exists (or was merged into another one), still passing CI because it doesn't actually import anything broken, just testing nothing useful.
Mixed typing idioms across files. Some files using, others using the older annotation form, with no consistency. On Angular specifically, remember the convention genuinely differs from React, Angular's docs consistently use / over the component class, not, so don't "fix" Angular files to match a React idiom you saw elsewhere; that's not drift, that's the documented Angular pattern.

None of this is required for Storybook to run. All of it is required for the next person who touches this repo to trust what they're looking at.

Produce the artifact.

The artifact for this lesson is the audit and upgrade findings document itself, the thing you write in step 1 and keep updating through step 6. A good one looks like this:

Keep this file in the repo (or wherever your team keeps upgrade notes) rather than only in your own head or a closed PR description, it's the rationale the next maintainer needs when they wonder why a story got deleted instead of fixed.

Pitfalls.
Upgrading the version number before auditing. You'll immediately conflate "this broke because of the new major version" with "this was already broken and the old version just didn't complain."
Treating as still installable for new setups. It's frozen at 8.6.14. If you see a fresh package.json pinning it, that's not a preference, it's staleness.
Assuming CSF Factories (defineMain/definePreview) are ready to adopt on Angular. As of the current major line, CSF Factories are Preview status and React only at the outset, with other renderers expected later in the 10.x line. Do not migrate an Angular project's story files to that pattern based on something you saw in a next branch doc snippet, treat CSF3 as the canonical Angular form for now.
Deleting a stale addon without checking what actually depended on it. 's removal, for instance, means any parameters.storySource usage in your stories is now inert, grep for it before you assume the addon removal was a no op.
Silently "fixing" Angular's typing style to match React's. That's not drift, it's a documented difference between renderers.
Panicking over manager UI component renames (IconButton becomes, the Tabs family becomes TabsView, Modal's close API, WithTooltip's reimplementation). These only matter if your team builds or maintains a custom addon. If nobody on the team writes addon UI code, note it in your findings and move on, don't refactor story files over it.
Doing the convention drift cleanup and the version upgrade in the same commit. Keep them separate; if something regresses, you want to know instantly which category it came from.
Asserting a single precise Node floor for the 10.x line in team docs. The available official sources disagree; state it as "verify against the Storybook CLI's own check" rather than picking one number to memorize.

Terms used.
Drift, the gap between what a config file assumes about the world and what's actually true anymore (a renamed package, a moved component, a convention nobody wrote down).
Addon consolidation, the process by which capabilities that used to require a separate addon install (actions, controls, viewport, etc.) were folded into Storybook core.
Import path migration, a mechanical rename of an import specifier (e.g. becomes ) with no behavior change, distinct from a breaking API change.
Breaking surface, the specific, enumerable set of things a major version bump actually changes, as opposed to "everything might be different."
CSF Factories, the newer, factory function based story authoring API (defineMain, definePreview, ), Preview status and React first as of the current major line.
Convention drift, inconsistency in how a team writes stories (mocking strategy, wrapper components, titles, typing idioms) that accumulates independent of any package version.

Going deeper.
args, controls, and designing the story API, useful context for why the args/controls capability moving into core changes nothing about how you write stories, only how you install the project.
documentation designers and PMs actually read, relevant since is no longer bundled and autodocs setups are one of the most common upgrade casualties.
the accessibility addon, is one of the packages that stayed a separate install; worth confirming it's still wired correctly post upgrade.
running Storybook as a governed product, the natural next step once the drift is cleared: how to keep a Storybook from drifting again.
reading unfamiliar codebases, the audit first mindset in this lesson is a specific application of general codebase orientation practice.

Check yourself.

Try to answer before expanding
Why does the audit step come before any version bump, even though it feels slower?
Name three capabilities that used to be separate addons and are now built into Storybook core.
What happened to, is it still receiving updates?
What's the mechanical replacement for imports? Is there a replacement for?
What are the three environment floors (Node, TypeScript, package manager) required before attempting the 9.0 upgrade?
What is the sole breaking change in the 10.0 major version, per the official announcement?
Under 10.0, what specifically needs to change about how local addon paths and core.builder are specified?
Give two concrete examples of convention drift that no amount of will fix.
When should you migrate an Angular project's stories to CSF Factories, based on what's actually verified about their status?
Who should care about the manager UI component renames (IconButton, TabsView, etc.), and who can safely ignore them?

TL;DR.

Inheriting a drifted Storybook is a four layer problem, version drift, addon drift, import path drift, and convention drift, and they need four separate passes, not one big rewrite. Audit everything in writing before changing anything. Reconcile the addon list against what actually moved into core (actions, controls, interactions, viewport, backgrounds, measure, outline, toolbars, highlight) and note that is frozen for good, and remain real separate installs. Run the import migrations mechanically ( becomes, etc.) and delete the two packages that were removed outright rather than renamed. Sequence 9.0's real breaking surface (Node/TS/package manager floors, ESM only main.ts, explicit import extensions, raised framework floors) before 10.0's narrower one (ESM only end to end, tsconfig moduleResolution, resolved addon/builder paths), and flag rather than assert the exact 10.x Node floor, since official sources disagree. Decide Angular's package question ( vs. ) based on the project's actual Angular version, not habit. Then, separately, hunt convention drift, duplicated wrappers, competing mock strategies, decorator dependent stories, stale titles, dead stories, mixed typing idioms, because no upgrade tool will find that for you. Stage every stage as its own green commit, and write down what you deleted and why for whoever inherits this from you next.


Part 14. Storybook As A Governed Product.

Running Storybook as a governed product.
Coverage, ownership, CI enforcement, Chromatic as the visual guard, snapshot cost control, and the honest budget argument.

Tier: Master Lesson handle: storybook governed product

Intuition.

Every other lesson in this guide treats Storybook as a workbench, a place where one developer, alone, writes one story, for one component, right now. This lesson treats Storybook as a piece of infrastructure that other people depend on without watching it happen. That's a different problem shape entirely.

Think about the difference between a personal toolbox and a shop floor. A toolbox works as long as you, personally, keep your tools where you expect them. A shop floor works only if there's a rule about where the wrenches live, someone whose job it is to enforce the rule, and a consequence when someone leaves a wrench on the ground and the next person trips on it. Storybook as a workbench is the toolbox. Storybook as a governed product is the shop floor: it has an owner, it has a "meaningful states are documented" rule, it has a machine (CI) that checks the rule was followed, and it has a second machine (Chromatic) that checks nobody accidentally moved something that was supposed to stay put.

The uncomfortable truth this lesson leads with: most of that machinery costs real money and real attention, and a decent fraction of teams that adopt it would have been better off not bothering. So this isn't a lesson in "how to maximize Storybook tooling." It's a lesson in how the tooling actually works, so you can make an honest, non hand wavy call about whether your team should be running it, and if so, how to run it without setting money on fire.

What's actually happening.

Coverage: the thing everyone means differently.

"Storybook coverage" sounds like it should be a single number, like test coverage, but it's actually three separate, half independent questions, and teams that don't separate them end up either gaming a vanity metric or arguing past each other in retros.

1. Which components have stories at all? This is the crudest cut: count of components with at least one file divided by count of components. It's mechanically easy to compute (walk the component directory, walk the stories directory, diff the lists) and it's the number people put on a dashboard. It is also nearly useless on its own, a component with one trivial default props story "has coverage" by this metric and tells you nothing about whether that story is worth anything.

2. Which meaningful states are represented? This is the number that actually matters and the one that resists automation. A Button component "has a story," but does it have a story for disabled, for loading, for the icon only variant, for the destructive variant plus disabled combination that support keeps filing bugs about? A DataTable "has a story," but does it have one for the empty state, the error state, the 1 row state, and the 500 row virtualized state? Meaningful state coverage is a judgment call made by a human who understands the component's actual failure modes, not a count a script can produce.

3. Which gaps are actually load bearing? Not every uncovered state matters equally. A missing story for a rarely used decorative prop combination is a shrug. A missing story for the error state of the checkout PaymentForm, the state most likely to appear in a demo, in a screenshot in a support ticket, or in a screen reader audit, is a real gap. Governance means writing down, deliberately, which components carry enough blast radius that their coverage gaps are not optional. That list is short. It should be short. If it isn't short, it isn't actually a rule, it's an aspiration everyone quietly ignores.

Put those three together into a written policy, something like:

Notice the policy doesn't say "100% coverage." A defensible governance rule names the load bearing tier explicitly and is honest that the rest is optional. A policy that claims everything must be covered either isn't enforced (worse than no policy, it trains people to ignore the rule) or is enforced at the cost of a lot of low value busywork stories for components nobody will ever look at in isolation.
Common misconception: "Storybook coverage" is a single percentage you can compute like line coverage from a test runner. It isn't, "has a story" (mechanical), "has the meaningful states" (judgment), and "the gap that matters" (triage) are three different questions, and only the first one is automatable.

CI enforcement: what a red build should and shouldn't gate.

Wiring Storybook into CI is mechanically simple, the same equivalent command you'd run locally, run in a CI job, failing the job (and therefore the PR check) on a non zero exit code. The part people get wrong isn't the wiring, it's deciding what a red Storybook build is allowed to mean.

A broken Storybook build should block a PR when it means: a story file doesn't compile, an import is broken, a meta/Story type doesn't satisfy its component's prop types, or the build tool can't bundle the preview. Those are all real defects, code that doesn't build is code that doesn't build, full stop, and there's no principled argument for merging it.

A broken Storybook build should not be the gate for: whether a component's visual output changed, whether a new component needs more stories, or whether an existing story's assertions in a play function still pass. Those are different failure classes with different tools, visual regression is Chromatic's job (next section), interaction assertions are the play function/test runner's job (see play functions, interaction tests, and the test runner), and "needs more stories" is a review conversation, not a machine gate, because "enough stories" isn't a boolean a CI job can decide.

The failure mode to watch for is a red Storybook build check that everyone has learned means "something, who knows, re run it", at that point the gate has stopped doing its job and people click "merge anyway" without reading why it failed. Keep the build gate narrow (does it compile and bundle) and let the visual and interaction gates be separate, clearly labeled checks, so a red X on a PR tells the reviewer which of three very different things actually broke.

Three distinct gates on one PR, a build failure, a visual diff, and a human accept/deny decision, each with a different owner and a different meaning.

Chromatic: the visual guard, set up correctly.

Chromatic is the tool most teams reach for to make "did this PR change how anything looks" a machine checkable question instead of a "did anyone happen to notice" question. Getting it wired up correctly is a small number of concrete, verifiable steps.

The package is exactly chromatic, currently at version 18.1.0. Install it as a dev dependency:

Run it, locally, or from CI, with:

In CI, the token is a secret, never a literal in the workflow file, set CHROMATIC PROJECT TOKEN as a repository/CI secret and reference it as an environment variable rather than pasting it into a config file. A typical package.json script wraps the flag set your CI job actually needs:

is the flag that keeps a visual diff from being conflated with a build failure, Chromatic still reports the diff as a check on the PR (and can still gate merge through GitHub branch protection on that specific check), but the CI job itself exits 0 so "there's a change to review" doesn't get treated identically to "the pipeline is broken." That distinction matters for exactly the reason the CI section above insists on separating gates: a visual diff is often intentional (you redesigned the button), and a job that hard fails on every intentional change trains people to stop trusting red builds.

On a linked GitHub repository, Chromatic automatically posts PR status checks, "UI Tests" and "Storybook Publish," plus "UI Review" if you've enabled it, and those checks can be made blocking through ordinary GitHub branch protection rules, the same mechanism you'd use for any other required check.

I'm not going to hand you a GitHub Actions line here, the action name and version tag for Chromatic's official GitHub Action are things I can't currently verify, and a fabricated version tag in a workflow file is exactly the kind of thing that silently breaks a pipeline months later. Check for the current, correct action reference when you wire this up.

The snapshot/baseline model.

Chromatic's mental model is worth internalizing precisely, because half the confusion people have about Chromatic ("why did it flag 40 changes for a one line CSS fix," "why does it keep asking me to review things I already reviewed") traces back to not having this model straight.

Every story, in every browser Chromatic is configured to test, at every viewport, under every mode (more on modes below), gets rendered and captured as a pixel perfect image, a snapshot. That snapshot is compared against its baseline: the last snapshot for that exact story/browser/viewport/mode combination that a human explicitly accepted. Not "the previous commit's snapshot", the last one a person looked at and said yes.

When a new snapshot differs from its baseline, that's a change, and a human has exactly two verdicts available:
Accept, the new render becomes the baseline going forward. This is the verdict for "yes, I meant to change this."
Deny, the render is flagged as a regression. The old baseline stays the baseline. This is the verdict for "no, this broke."

Baselines are tracked per branch and reconciled through Git ancestry, which is what lets Chromatic understand that your feature branch's baseline should inherit from what was already accepted on main, rather than treating every new branch as starting from a blank slate.

A snapshot is only ever compared against the last human accepted baseline, never against "whatever the previous commit happened to render."

UI Tests vs. UI Review, the pair everyone conflates.

This is, per Chromatic's own framing, the single most commonly confused distinction in the whole tool, and it's worth being pedantic about because the two solve different problems for different audiences at different points in the cycle.

UI Tests are the automated regression guard. They exist to catch unintentional breakage, the CSS change that fixed one component and silently broke a neighbor, the dependency bump that shifted font rendering, the refactor that dropped an. UI Tests compare the current build against the stored baseline and cover three kinds of change: visual (layout, color, font), interaction (play functions simulating click/type/hover/drag, the same mechanism covered in play functions, interaction tests, and the test runner), and accessibility (axe core violations). UI Tests are a machine talking to a baseline. No reviewer assignment, no discussion, just "did this drift from what was already approved."

UI Review is a different layer entirely: a human collaboration workflow for intentional changes, built for the case where the answer to "did this change" is "yes, on purpose, and I want a teammate to look at it before merge." UI Review diffs the latest commit on the PR branch against the merge base, the shared ancestor commit between the PR branch and its target branch, not against whatever the accepted baseline happens to be. It supports assigning specific reviewers, tracks change requests as a checklist, and requires every assigned reviewer to approve before the review passes.

The practical reason to keep these mentally (and operationally) separate: UI Tests is asking "did anything drift that nobody meant to change," which is a question you want answered on every PR, automatically, with no human bottleneck when nothing drifted. UI Review is asking "does this intentional visual change look right to the people who care," which is a design/product conversation, not a regression check, and forcing every intentional change through a full multi reviewer approval flow is a good way to make people resent the tool.

Chromatic's own guidance reflects that ordering: adopt UI Review only after baselines are already approved and UI Tests are green. Turning on UI Review before your baselines are trustworthy means your human reviewers are approving diffs against a moving, unverified target, busywork dressed up as rigor.
Common misconception: "UI Review" is not a fancier name for the same accept/deny flow as UI Tests. UI Tests protects a stored baseline from drift; UI Review is a PR scoped, reviewer assigned conversation about a deliberate change, diffed against the merge base rather than the baseline.

TurboSnap: controlling what you pay for.

Chromatic bills per snapshot, and a naive setup, every story, every browser, every viewport, every mode, on every single commit, gets expensive fast on an active repo. TurboSnap is the mechanism for not paying to re render stories nothing could have touched.

TurboSnap works by analyzing Git history plus your bundler's dependency graph (Webpack or Vite, whichever builds your Storybook) to figure out, for a given commit, which story files are actually reachable from the files that changed. Stories in that reachable set get freshly captured. Stories outside it get copied forward from the existing baseline instead of re rendered from scratch.

Turn it on with the CLI flag, or onlyChanged in chromatic.config.json.

The billing distinction is the entire point of the feature: a captured snapshot bills as 1; a copied (TurboSnap skipped) snapshot bills as 0.2. So a change that only touches one leaf component, in a repo with a thousand stories, can turn a thousand snapshot bill into roughly "the handful of stories that import that component, at full price, plus everything else at a fifth of the price."

TurboSnap isn't unconditionally safe to trust, though, certain kinds of changes invalidate its entire premise (that only the traced dependency graph matters), and Chromatic falls back to a full rebuild, every story captured fresh, no copies, when any of these happen:
Storybook configuration changes
any file imported by preview.js changes
static folder contents change
package.json changes without a valid lockfile present
files named by change
is passed explicitly
the underlying infrastructure is upgraded
a new browser is added to the test matrix

That preview.js trigger is worth calling out specifically because it's the one teams trip over without realizing why their "small" PRs keep triggering full rebuilds: if your global decorators are imported into preview.js from a barrel file (an index.ts that re exports half your codebase), any change anywhere in that barrel's transitive imports looks, to TurboSnap, like a change to a file preview.js imports, which forces a full rebuild every time, defeating the entire optimization. The documented tuning advice is exactly this: audit preview.js for over broad imports, and keep your lockfile present and in sync with package.json (a mismatch there is one of the explicit full rebuild triggers, not just a "nice to have").

Two related flags worth knowing alongside: excludes specific files from TurboSnap's dependency tracing entirely (useful for files that technically import something but never actually change what renders), and declares assets that live outside the bundle graph so TurboSnap knows to watch them directly rather than assuming they're covered by tracing.

Modes: one story, many configurations.

A single story, say, Button.Primary, often needs to be verified under more than one global condition: light theme and dark theme, desktop viewport and mobile viewport, LTR and RTL. Re writing the story four times (PrimaryLight, PrimaryDark, PrimaryMobile.) duplicates the story just to vary context that has nothing to do with the story's own args. Modes solve this by letting one story render multiple ways without being duplicated.

Modes are built on the same two mechanisms this guide has already covered, Storybook globals and decorators that read those globals (see decorators, parameters, and global context), so a "dark desktop" mode is just a named bundle of global values  that your existing theme/viewport decorators already know how to respond to. Nothing new to build; you're naming combinations of context you already wired up.

Convention is to centralize the mode definitions in.and apply them via, at whichever level makes sense, the whole project (preview.ts), a single component's meta, or one specific story:

The important behavioral detail: modes set at project, component, and story level stack and merge rather than one level overriding the others, a story doesn't have to redeclare a mode its component already applies; it inherits it and can add more on top.

Two consequences worth planning for before you turn modes on:
Each active mode multiplies snapshot count for that story. A story tested under three modes bills as (up to) three snapshots instead of one, every time it's captured fresh. Modes are a real, direct cost lever, turn on the ones that catch real bugs (a component that visibly breaks in dark mode is worth the extra snapshot), not every combination that's merely possible.
Baselines are keyed on the mode's name alone, independent of the other modes. Rename to and Chromatic has no way to know that's the same mode under a new label, it treats it as a brand new mode with no history, orphaning the old baseline (which now sits unused) and starting a fresh one from scratch that needs to be re accepted. Treat mode names as a stable identifier, not a cosmetic label, renaming one is a breaking change to your baseline history, even though nothing about the actual visual configuration changed.
Common misconception: renaming a mode is "just relabeling." Because Chromatic keys baselines on the mode name string, a rename silently orphans the old baseline and forces a fresh, unreviewed baseline to be established for the "new" mode, treat mode names the way you'd treat a database primary key, not a display string.

CLI flags and config surface, at a glance.

Beyond what's already been introduced above, the flags worth having memorized, TurboSnap (also settable as onlyChanged in config), don't fail the CI job merely because visual diffs exist; let the PR check carry that signal instead, automatically accept all changes on the branch this runs against, typically wired to main only, so that merging to main establishes the new baseline without a human clicking accept on every story, point Chromatic at a non default build script if your package.json doesn't use the conventional name, skip Chromatic's own build step and upload a Storybook you already built (useful when your CI already produces a static build as an artifact), restrict a run to specific stories, handy for a targeted re check, skip the Chromatic build entirely under some condition (e.g., docs only PRs), declare files outside the bundle graph that TurboSnap should still watch, exclude files from TurboSnap's dependency tracing

Configuration can live in CLI flags, or in a chromatic.config.json at the project root, with one gotcha worth remembering so you don't waste ten minutes wondering why a flag "isn't working" in the config file: the config file uses camelCase keys, while the CLI flags themselves are kebab case. on the command line is onlyChanged in chromatic.config.json; is exitZeroOnChanges.

The budget argument, made honestly, in both directions.

Everything above this point assumes the governance stack is worth running. It's worth stating plainly when that assumption holds and when it doesn't, because "just adopt best practices" is not an argument, it's a way of avoiding one.

Storybook as a governed product earns its cost when most of these are true:
More than a handful of engineers touch the same shared component set, so an undocumented state or an unreviewed visual change can land without the person who'd notice ever seeing the PR.
The component library is consumed by teams or products that aren't in the room when a change is made, the blast radius of a silent regression is bigger than "the person who broke it also fixes it that afternoon."
Visual regressions have actually happened and cost real time (a shipped bug, a support ticket, a demo that broke), not hypothetically could happen, but have, at least once, recognizably.
The design system changes often enough that "did anything drift" is a live, recurring question rather than a one time setup event.
There's someone willing to actually own it, triage denials, keep the coverage policy alive, answer "why is this check red", because ungoverned governance tooling decays into ignored red checks within a few months.

Adopting it is waste, or premature, when most of these are true instead:
A small team (a handful of people, or fewer) where everyone touching shared components already reviews each other's PRs closely enough that a visual regression would be caught by a human anyway.
A component library that's genuinely stable, low churn, few new components per month, where the marginal defect TurboSnap/Chromatic would catch is rare enough that the setup and per PR review time costs more than the bugs it prevents.
No one is willing to be the owner. A visual regression tool with nobody triaging its findings is worse than no tool, it trains the team to treat red checks as noise, which bleeds into how they treat other red checks too.
The team is pre product market fit and the component surface itself is still churning wholesale week to week, Chromatic baselines against a target that's about to be thrown away anyway are wasted review cycles, and the honest move is to wait until the surface has settled enough that "did this change" is a meaningful question.
The actual cost driver is Chromatic's per snapshot billing at a scale where TurboSnap and mode discipline can't bring it under what the tool is worth to the team, this is a real, computable number, not a vibe, and it's worth actually running before committing.

The honest version of this argument isn't "Storybook governance is good" or "Storybook governance is overhead", it's that the crossover point is real, team specific, and moves over time as the team and component library grow. A five person team standing up a new product should probably skip most of this lesson's machinery entirely and revisit once the component library and headcount have grown enough that a silent regression becomes plausible rather than theoretical.

The workflow (copy this).

A concrete, ordered path for taking a Storybook instance from "exists" to "governed":
Write the coverage policy first, before touching any tooling. Name the MUST have stories tier explicitly (public design system components, anything with meaningful state, anything in a high risk flow) and the SHOULD tier. Put it somewhere discoverable, a CONTRIBUTING.md section or the guide root rubric style doc for your own team.
Wire the plain build into CI first, alone. A job that runs your Storybook build command and fails the job on non zero exit. Get this green and boring before adding anything else, it establishes "the build compiles" as a trustworthy, narrow signal.
Install and configure Chromatic., add the chromatic script with, set CHROMATIC PROJECT TOKEN as a CI secret, and get one clean run establishing baselines for every existing story.
Turn on TurboSnap immediately, not later. Add. There's no reason to pay full snapshot prices while you're still deciding whether the tool earns its keep, TurboSnap has no functional downside once your preview.js imports are clean.
Audit preview.js for barrel file decorator imports before you trust TurboSnap's savings, this is the single most common reason TurboSnap "isn't working" for a team that enabled it correctly.
Get UI Tests green and every real baseline accepted before layering anything else on. This means going through the initial flood of changes when you first enable Chromatic and deliberately accepting or denying each one, don't leave a backlog of unreviewed diffs sitting there, because it trains the team to ignore the "changes found" state as noise.
Only then, turn on UI Review, and only for the subset of the team (or the subset of components) where a design/product sign off step actually adds value, assign real reviewers, not everyone.
Introduce modes deliberately, one at a time, starting with the split that catches real bugs (dark/light is a common first one), watching the snapshot count impact before adding a second axis (viewport, RTL) on top.
Name an owner. A person (or rotating role) responsible for: triaging denied changes, keeping the coverage policy from silently drifting into "nobody follows this," and being the point of escalation when a PR's Chromatic check is legitimately confusing.
Revisit the budget argument (below) quarterly, not once. Team size, component churn rate, and design change frequency all shift the answer.

Produce the artifact.

A minimal but real governance bundle for a team adopting this:

That's the whole governance surface: a written policy, a CI job, a Chromatic config, a script, and (if you're using them) a modes file. Everything else in this lesson is judgment about how to use those five artifacts well.

Pitfalls.
Treating "has a story" as coverage. A component with one trivial story counts the same as a component with every meaningful state covered, by the mechanical metric, which makes the metric actively misleading if it's the only number leadership sees.
Making the Storybook build gate do too much. If a compile only build check is also expected to catch visual regressions or missing states, it will fail to catch most of what people expect it to catch, and "green" will give false confidence.
Skipping and then being surprised CI "fails" on every intentional redesign. Without it, a deliberate, wanted visual change looks identical in CI to an actual defect, and teams either start ignoring red Chromatic checks or stop redesigning things.
Turning on UI Review before baselines are clean. Assigned human reviewers end up approving diffs against a baseline nobody has verified is even correct yet, expensive theater, not quality control.
Importing global decorators from barrel files in preview.js. This is the single most common way teams accidentally disable TurboSnap's savings without realizing it, because every change anywhere in the barrel's transitive closure looks like a preview.js affecting change.
Committing package.json changes with a stale or missing lockfile. This is an explicit TurboSnap full rebuild trigger, not just bad hygiene, a routine dependency bump PR can silently balloon in Chromatic cost if the lockfile isn't kept in sync.
Renaming a mode as a "cosmetic" cleanup. Because baselines are keyed on the mode name, this orphans history and forces a fresh, unreviewed baseline, treat the name as an identifier, document it, don't casually tidy it.
Turning on every possible mode combination "to be thorough." Each active mode multiplies snapshot cost for that story on every capture; add modes because a specific class of bug shows up there, not because the axis exists.
No named owner. A visual regression tool with an ownerless backlog of pending review diffs degrades into a wall of red checks everyone learns to click past, which is worse than not having the tool.
Adopting the whole stack because a blog post said to, without doing the budget math below. Chromatic, TurboSnap tuning, modes, and UI Review all cost setup time and ongoing attention; a two person team with a stable design system may not be running a net positive tradeoff.

Terms used.
Coverage, in this lesson, a deliberately three part idea: which components have stories, which meaningful states those stories represent, and which of the gaps are load bearing enough to require fixing.
Snapshot, a single rendered capture of one story, in one browser, at one viewport, under one mode, produced by a Chromatic run.
Baseline, the last snapshot for a given story/browser/viewport/mode combination that a human explicitly accepted; new snapshots are diffed against this, not against the previous commit.
Accept / Deny, the two verdicts a human can give a detected visual change: accept makes the new render the baseline; deny flags it as a regression and leaves the old baseline in place.
UI Tests, Chromatic's automated regression layer: visual, interaction, and accessibility checks against the stored baseline, aimed at catching unintentional change.
UI Review, Chromatic's human collaboration layer for intentional changes: diffs the PR branch's latest commit against the merge base, with assigned reviewers and a change request checklist.
Merge base, the shared ancestor commit between a PR branch and its target branch; what UI Review diffs against, as distinct from a UI Test's baseline.
TurboSnap, Chromatic's optimization that uses Git history plus the bundler's dependency graph to capture snapshots only for stories actually affected by a change, copying the rest forward from baseline at reduced cost.
Mode, a named bundle of Storybook global values (theme, viewport, locale, etc.) applied via, letting one story be snapshotted under multiple configurations without duplicating the story.
chromatic.config.json, an alternative to CLI flags for Chromatic configuration, using camelCase keys where the CLI equivalents are kebab case.

Going deeper.
play functions, interaction tests, and the test runner, the interaction test mechanism that UI Tests' "interaction" category is built on.
decorators, parameters, and global context, the globals plus decorators mechanism that modes are built on top of.
inheriting and upgrading a drifted Storybook, what happens when the coverage/CI/Chromatic machinery in this lesson wasn't maintained and you're the one who inherits it.
Testing strategy, where visual regression and CI gated checks fit into a broader test strategy picture beyond just Storybook.
Testing in CI, general principles for what a CI gate should and shouldn't be responsible for, which this lesson applies specifically to Storybook and Chromatic.
GitHub Actions, for wiring any of this into an actual GitHub Actions workflow (including finding the current, correct Chromatic action reference this lesson deliberately didn't guess at).

Check yourself.

Free recall prompts, answer before expanding
Name the three different questions "Storybook coverage" can mean, and say which one is mechanically automatable and which two require human judgment.
A PR's Storybook build passes, but a component's colors clearly shifted. Explain why the build check being green doesn't tell you anything about that, what check would have caught it instead?
What exact npm package and version is Chromatic's CLI, and what's the install command?
Define "baseline" precisely. What specifically is a new snapshot compared against, the previous commit's render, or something else?
A teammate says "I don't get why we need both UI Tests and UI Review, isn't that the same accept/deny thing twice?" Correct them, what does each one actually compare against, and who acts on each?
What's the billing difference between a captured snapshot and a TurboSnap copied snapshot?
Name at least four of the documented conditions that force a full rebuild even with TurboSnap enabled.
Why can importing global decorators from a barrel file in preview.js quietly defeat TurboSnap?
What are modes built on top of (two existing Storybook mechanisms), and where are they conventionally defined?
Someone renames a Chromatic mode from to as a "cleanup." What actually happens to that mode's baseline, and why?
What's the difference between the CLI flag and its chromatic.config.json equivalent key name, and why does that flag exist at all?
Give one concrete team situation where adopting the full governance stack in this lesson (coverage policy + CI gate + Chromatic + TurboSnap + modes + UI Review) would be a net loss, and say why.

TL;DR.

Coverage isn't one number, it's "has a story" (automatable), "has the meaningful states" (judgment), and "which gaps are load bearing" (triage), and only a written policy naming the MUST have tier makes the third one real. Wire Storybook's build into CI as a narrow gate, it should fail on code that doesn't compile, not stand in for visual or interaction regression, which are Chromatic's and the test runner's jobs respectively. Chromatic is the package chromatic (18.1.0), installed as a dev dependency and run via, with the token as a CI secret and keeping visual diffs from masquerading as build failures. Every snapshot is compared against the last human accepted baseline, tracked per branch, never against "whatever the last commit rendered." Keep UI Tests (automated, baseline diffed, catches unintentional drift) and UI Review (human, merge base diffed, reviews intentional change) conceptually and operationally separate, and adopt UI Review only once baselines are clean and UI Tests are green. Control cost with TurboSnap (; captured snapshots bill 1, copied ones bill 0.2) but know its full rebuild triggers, especially preview.js imports and lockfile drift. Modes let one story render under multiple global configurations, stack across levels instead of overriding, and key their baselines on the mode name, renaming one orphans its history. Name an owner, write the policy down, and revisit whether any of this is worth its cost every quarter rather than assuming the answer once and never checking again.


Part 15. Debug.

Debugging Playbook.

Storybook debugging has a shape most people never learn on purpose: they learn it by
accumulating scar tissue, one drifted config or one silently uninferred control at a time.
This page is the shortcut. It gives you a taxonomy of what actually breaks, a triage
sequence that finds the layer before you start guessing, and the handful of bugs that are
genuinely hard, the ones that eat a day if you don't recognize them early.

The core discipline: Storybook bugs are almost always layer confusion bugs. Something
that looks like "my component is broken" is frequently "my decorator isn't wired," "my args
aren't mapped to the right input," "Compodoc never ran," or "TurboSnap copied a stale
snapshot instead of capturing a new one." The fix is fast once you know which layer you're
in. The pain comes from debugging the wrong layer for an hour first.

Failure Taxonomy.

Group failures by where they live, not by their symptom. Symptoms lie, "the button doesn't
look right" could be a CSS problem, a decorator problem, or a Chromatic baseline problem, and
those three have nothing in common as fixes.

1. Build / config failures. Storybook won't start, or fails, or a
particular story file errors out on load. Root causes cluster around: or
preview.ts not being valid ESM (10.x requires this, no require, dirname, or bare
CJS), local addon paths that aren't fully resolved with, a
tsconfig.json moduleResolution that doesn't support the "types" condition, or a Node
version below the floor. These fail loud, in the terminal, before you ever get to a browser, which makes them the easiest category to triage and the one people most often try to "fix"
by guessing instead of reading the actual stack trace.

2. Render failures. The Storybook UI loads, the sidebar shows your story, but the canvas
is blank, shows an error boundary, or throws in the browser console. This is almost always a
missing dependency the component needs to render: an unprovided NgModule, a missing
standalone import, an unregistered provider, or an application root service (routing,
animations, HTTP) that was never set up. In Angular terms: this is the moduleMetadata /
applicationConfig layer failing to supply what the component's injector needs.

3. Args / controls failures. The story renders, but changing a control does nothing, or
the Controls panel shows a plain text field where you expected a dropdown/boolean/enum
picker, or a control is simply missing. This is a docgen failure, not a component failure.
Angular's docgen is Compodoc, not react docgen, if Compodoc isn't enabled or didn't run,
argTypes inference is thin by design, and you'll see this everywhere, not just on one
component.

4. Decorator / global context failures. The story renders differently than you expect
depending on where it's viewed from, inside a doc page vs. standalone, under one theme vs.
another, in one story vs. its siblings. This is moduleMetadata, applicationConfig,
componentWrapperDecorator, or global/preview level decorators applying (or failing to
apply) at the wrong level. Remember they compose: meta level decorators wrap story level ones,
and applicationConfig providers declared at story level merge with meta level providers
rather than replacing them, a very common source of "why do I have this provider twice" or
conversely "why isn't my override taking effect."

5. Docs / autodocs failures. The Docs tab is empty, missing entirely, or shows a stale
component description. Check first whether is even installed, since Storybook 9 it is no longer bundled inside essentials, and a missing Docs tab on a
freshly upgraded project is very often just that package never having been added back. Also
check the tags chain: autodocs must be present at the level you expect (meta, story, or
global preview.ts) and not overridden by somewhere more specific.

6. Interaction / play function failures. A play function throws, times out, or the test
runner reports a failure that doesn't reproduce when you click through the story by hand.
These are usually async timing issues (the assertion runs before the DOM settles) or a
selector that matched in isolation but not in the full render tree. Because
is now superseded by the Vitest addon for Vite powered frameworks, also check which runner
actually executed the failing test, debugging the wrong runner's output is a classic false
trail (see below).

7. Accessibility addon failures. New a11y violations appear that "weren't there before,"
or a rule that flagged something benign gets treated as broken. Remember the v9 shape: the
old manual parameter is gone, replaced by globals.a11y.manual, and the old element
parameter is now context using axe core's Context API. A violation appearing after an
upgrade is sometimes a real regression and sometimes just axe core's ruleset shifting between
versions, don't assume it's your component's fault before checking which.

8. Visual regression / Chromatic failures. A UI Test fails, or a snapshot looks wrong, or
a PR is stuck without the checks you expect. This category has its own sub shape (below)
because Chromatic's snapshot/baseline/mode model introduces failure types that don't exist
in local Storybook at all: baseline drift, TurboSnap over invalidation or under invalidation,
and mode name churn silently orphaning a whole line of history.

9. Upgrade drift failures. Nothing is "broken" in the sense of a specific bug, the whole
project just feels wrong after jumping major versions. Deprecated manager UI components,
renamed imports ( becomes, becomes, etc.), or framework floor violations (Angular 18 on a 9.x/10.x
Storybook) all present as a diffuse cloud of small errors rather than one clean stack trace.
Treat this as its own investigation, not a pile of unrelated bugs, see
L09.

The Triage Sequence.

Before touching component code, walk this sequence. It's ordered so that each step rules out
an entire category cheaply, before you pay for a slower one.
Does Storybook build and start at all? If not, you're in category 1. Read the actual
terminal error, don't skim it. ESM/CJS mismatches and unresolved paths produce specific,
named errors; resist the urge to start deleting node modules before you've read what it
actually says.
Does the story appear in the sidebar? If a story is missing entirely, it's a stories
glob problem in main.ts, not a component problem.
Does the canvas render anything? Open the browser console, not just the Storybook UI.
A render failure will usually throw a real Angular error (a missing provider, an
unresolved import) directly in the console, read that error before assuming it's a
Storybook specific problem. Most render failures are ordinary Angular DI errors wearing a
Storybook costume.
Does the story render correctly standalone but wrong in Docs, or vice versa? This
isolates decorator level problems, something is being applied (or skipped) at one context
but not the other. Check moduleMetadata/applicationConfig at meta vs. preview.ts
level.
Do Controls behave? If a control is missing or mistyped, this is Compodoc, not your
component's logic. Confirm is actually set on the storybook builder in
angular.json, and that compodocArgs matches what your team expects (,
at minimum). If Compodoc is off, hand authored argTypes is the fallback, not a bug to
chase.
Does a play function fail in the browser but pass, or vice versa, in the CI test
runner? This is an environment mismatch, not a logic bug. Confirm which runner executed
(Vitest addon vs. the older ) and whether both are even configured
to run the same set of stories.
Is the failure only in Chromatic, never locally? Jump straight to the Chromatic
sub sequence below, don't spend time trying to reproduce a snapshot diff by eyeballing
your local Storybook, they are not the same rendering pipeline (cloud browsers,
deterministic viewport, frozen dynamic content).

Localization and Bisection.

Once triage tells you which layer, localize which file or which recent change inside that
layer.

Bisect by decorator, not by component. If a story fails only with certain decorators
applied, comment them out one at a time from the top of the stack (story level first, then
meta level, then preview.ts globals) rather than guessing which one is at fault. Because
applicationConfig providers merge across levels, removing the wrong one can look like it
"fixed" the bug when it actually just changed which duplicate provider won.

Bisect by git history for config, not for component code. A newly broken story after a
routine PR is very often not a change to the component at all, it's a change to preview.ts,
main.ts, or a shared decorator file. Check on the directory before
you check it on the component. This is doubly true for Chromatic: TurboSnap explicitly
falls back to a full rebuild when anything imported by preview.js changes, so a shared
decorator edit can invalidate far more snapshots than the PR's actual diff would suggest.

Bisect Compodoc separately from Storybook. Because argTypes inference is a static analysis
step that happens before Storybook ever renders anything, a Controls regression can be caused
by a Compodoc version bump, a tsconfig change that narrows what Compodoc can parse, or a new
component using a pattern Compodoc can't extract (signal based inputs are the known risky
case here, see Hard Bugs). Test by running Compodoc's own output generation in isolation
before blaming Storybook's Controls panel.

For Chromatic, localize by mode name and by branch, not just by story. A snapshot failure
is scoped to one tuple with its own baseline history. If a
failure appears only under one mode, check whether that mode's name changed recently, renaming a mode key in modes.ts orphans its baseline and every subsequent snapshot will
"fail" against a baseline that no longer logically applies, even though nothing about the
component moved.

Binary search a drifted upgrade by config, not by feature. When an upgrade produces a
diffuse cloud of failures, don't try to fix all of them in one pass. Revert
config changes one file at a time against the new dependency versions until you find the
specific incompatibility, per L09.

The Hard Bugs.

These are the ones that don't localize cleanly with the sequence above, because they live at
a seam between two systems (Angular's compiler and Storybook's docgen, or your local
filesystem and Chromatic's cloud renderer). Recognize them early, the time cost is in not
recognizing them, not in fixing them once you do.

Signal based inputs (input, model, output) and Compodoc. This is an
unresolved, actively tracked class of bug, not a misconfiguration you can fix by trying
harder. Compodoc's static analysis has documented trouble extracting type information from
Angular's newer signal based input/output APIs, which shows up as Controls rendering a plain
string field instead of the type appropriate control, and as awkward StoryObj typing over
components using them. If a component uses signal inputs and its Controls look wrong, don't
spend the day tuning compodocArgs, that's very likely not where the problem is. Treat it
as a known limitation and either author argTypes by hand for that component or track
whether your installed / version has addressed
it, rather than assuming your setup is uniquely broken.

vs. import confusion. Both packages
version in lockstep and export the same named symbols (moduleMetadata, applicationConfig,
Meta, StoryObj), which means an import from the wrong package can compile fine, look
identical in an editor, and still behave subtly differently depending on which build pipeline
(Webpack vs. Vite/AnalogJS) is actually wired into main.ts. This eats time because nothing
errors, you get behavior drift with no stack trace pointing at the cause. If a project has
ever been migrated between the two, grep every story file's import specifier, not just the
config, before trusting that "everyone's on the same renderer."

TurboSnap over invalidation from barrel file decorators. If preview.js (or a file it
imports) pulls a global decorator from a barrel/index file that re exports far more than the
decorator itself, TurboSnap's dependency graph treats every consumer of that barrel as
"affected," and a one line decorator tweak silently triggers a full, expensive re snapshot of
the entire project. This looks like "Chromatic is just slow" or "CI is flaky" for weeks before
anyone traces it to the import graph. The fix is import hygiene in preview.js, not a
Chromatic setting.

CSF Factories on Angular, invoked too early. The next branch documentation shows Angular
CSF Factories syntax  marked experimental. If a story file
written against that pattern gets copied into a project running the released CSF3 line, it
will fail in ways that look like ordinary syntax errors but are actually "this API surface
isn't stable/available yet for this renderer." Confirm which CSF generation a story is
actually written in before debugging it as if it were CSF3.

Mode name churn destroying Chromatic history silently. Because each Chromatic mode's
baseline is keyed on the mode's name string alone, a seemingly cosmetic rename ('dark
desktop''dark desktop') doesn't migrate history, it starts a brand new baseline lineage
with no prior approvals. The failure this produces, "every snapshot under this mode is now
flagged as changed", looks exactly like a real regression across the whole component set,
and teams have burned real time re approving snapshots that never should have needed
re approval, before realizing the mode was renamed rather than the components changed.

ESM only migration debt hiding behind unrelated errors. Storybook 10's sole breaking
change, CommonJS removed, means any leftover require, dirname, or CJS only
transitive dependency in config surfaces as an error that often looks framework specific
(a webpack error, a Vite error, an Angular builder error) rather than announcing itself as
"this file isn't valid ESM." When an upgrade to 10.x produces an error whose message doesn't
obviously mention modules, check for CJS leftovers before chasing the framework specific
red herring the error message points at.

False Trails.

These are the wrong turns people take reliably enough to name.
Blaming the component for a docgen problem. A missing or mistyped control is a Compodoc
question, not a component logic question, in the overwhelming majority of cases. Check
Compodoc's own output before touching the component.
Blaming Storybook for an ordinary Angular DI error. A blank canvas with a console error
about a missing provider or unresolved injection token is Angular telling you the truth
about its dependency graph. Fix the moduleMetadata/applicationConfig wiring; don't go
looking for a Storybook bug.
Debugging a local reproduction of a Chromatic only failure. Local Storybook and
Chromatic's cloud renderer are not the same pipeline, different browser, deterministic
viewport, frozen dynamic content, possible font rendering differences. A failure that only
shows up in Chromatic is not necessarily reproducible locally, and spending an hour trying
to force a local repro is often wasted; go straight to the Chromatic build's own diff
viewer instead.
Assuming a new a11y violation is a real regression. Rule sets in axe core evolve between
Storybook/addon versions. Check whether the violation is new because your markup changed or
because the ruleset changed before treating it as a component bug.
Fixing the wrong test runner's failure. With both the Vitest addon and the (superseded)
potentially present in an older project, it's easy to "fix" a play
function against the runner that isn't the one CI actually executes. Confirm which runner
produced the failing report first.
"Just re run CI" on a flaky looking visual diff. Sometimes that's legitimately
rendering flakiness Chromatic's flake mitigation is meant to address, but it's also the
easiest way to paper over a real TurboSnap over invalidation or a genuine timing bug in a
play function. Re running should follow a hypothesis, not replace one.
Assuming an addon is core because it used to be. Post v9 consolidation moved several
addons into core and renamed several import paths ( becomes,
becomes, and others). An import error referencing
an old path is frequently just stale documentation or a stale copy pasted snippet, not a
real dependency problem, check the current import path before adding back a package that
no longer needs to be separate.
Treating an upgrade drift cloud of errors as N independent bugs. It is almost always one
or two root causes (an ESM leftover, a deprecated manager UI component, a raised framework
floor) presenting as many symptoms. Investigate as one problem; see
L09.

When to Stop Debugging.

Some Storybook problems are not debugging problems, they're scope or documentation
problems, and pushing further with the triage sequence above wastes time. Stop and step back
when:
You've localized the failure to a documented, unresolved limitation (signal inputs and
Compodoc is the clearest current example). At that point the correct action is to hand author
the workaround (manual argTypes) or track the upstream issue, not to keep tuning your local
config in the hope of a fix that doesn't exist yet.
The failure only reproduces in Chromatic's cloud renderer and never locally, and you've
confirmed it isn't a TurboSnap or mode naming artifact. At that point you're debugging
cloud browser rendering behavior, which is Chromatic's problem surface, not your
component's, use their diff viewer and support channel rather than continuing to guess
locally.
You're several layers deep into an upgrade drift investigation and still finding new,
unrelated looking errors. This is the signal to stop patching symptoms and instead do a
clean, deliberate migration pass against the official migration notes for the version jump,
rather than whack a mole fixing errors as they surface one at a time.
The "bug" is actually an intentional visual change with no accepted baseline yet. This
isn't a bug at all, it's UI Review's job, not UI Tests'. Route it to human review and
acceptance rather than continuing to treat it as a regression to fix in code.
You've confirmed the failure is version specific and outside the verified facts you're
working from. If you find yourself about to assert a specific API shape, CLI flag, or
version behavior you're not certain of, stop and check the source rather than guessing, the cost of a wrong guess compounds every time someone else trusts it.

See Also.
L09, Inheriting and upgrading a drifted Storybook
for the deeper walkthrough of upgrade drift as its own investigation.
L07, The accessibility addon for how the
context/manual parameter shape works before you triage an a11y failure.
L08, Play functions, interaction tests, and the test runner
for the Vitest addon vs test runner distinction referenced above.
testing strategy for how visual, interaction, and
accessibility testing fit together as a whole testing surface, not competing tools.
testing in ci for how to keep CI only failures (Chromatic
checks, test runner runs) from becoming their own category of mystery.
accessibility for the underlying a11y concepts the addon is
surfacing violations against.
frontend architecture tradeoffs for the
broader question of when a "Storybook problem" is actually a component architecture
problem wearing a Storybook costume.


Part 16. Tools.

Storybook, Instrument Panel.

This is the reference page, not the tour. You've read the lessons (or you're skipping straight here because you need an answer at 4:45pm before a demo), this is where you look up which tool does what, what its power move is, and where it'll quietly bite you.

Scope: Storybook 10.x core, the Angular renderers, and Chromatic. Versions and API shapes below are pinned to what was verifiable on npm/docs as of 31 Jul 2026, see concepts.md if you need the underlying mental models instead of the tool by tool rundown.

Toolbox at a glance.

The core tools, covered deeply.

CSF3 story files.

What it is. A story file exports a default meta object (which component, which decorators, which default args) and named exports, each one a Story. This is not Storybook specific ceremony, it's the API surface every other tool in this document reads from. Controls infers from it. Docs renders from it. Chromatic snapshots it. Play functions attach to it.

Angular's typing convention differs from the React flavored docs you'll find everywhere online. React writes via satisfies; Angular writes the generic over the component class itself:

Power move. Treat meta.args as the component's default, sane state and let every story override only what differs. A story file where every export re declares all ten args is a story file that will drift the moment someone adds an eleventh, the whole point of args is that Base carries the defaults and reads as a diff against them.

Blind spot. CSF Factories (defineMain/definePreview, ) exist and are real in Storybook 10, but only at Preview status, React only, as of 10.5.5. Angular examples of it live in next branch docs marked experimental. If you copy a CSF Factories snippet into an Angular codebase because it looked modern on a blog post, it will not work. CSF3 (the form above) is canonical for Angular for the whole 10.x line as far as anyone can currently verify.

moduleMetadata.

What it is. The workhorse decorator for satisfying an Angular component's dependencies inside Storybook's isolated render tree. It takes imports (NgModules or standalone components), declarations (things used only in the story's template), and providers.

Apply it at meta level (every story in the file gets it), at individual story level (one story needs something extra), or in preview.ts (every story in the whole Storybook gets it, reserve this for things that are truly global, like a design system module).

Power move. Put your fakes in providers, not real services. The instant you find yourself importing HttpClientModule or a real DataService into a story's moduleMetadata just to make the compiler happy, stop, you've turned a component workshop into an integration test with extra steps, and now every story is one backend hiccup away from failing to render. A useValue stub that returns static, story appropriate data is almost always the right call.

Blind spot. Standalone components go in imports, never declarations, an easy typo to carry over from years of NgModule muscle memory, and the compiler error you get back ("is not a known element") does not obviously point at "wrong metadata key," it reads like a missing import problem in the component itself, so people go debug the wrong file.

applicationConfig.

What it is. For providers that must exist at the application root rather than inside a module or component injector, the textbook case is provideAnimationsAsync, but the same applies to provideHttpClient or when the thing you're wiring genuinely needs root level registration.

Power move. You can layer a second applicationConfig at the per story level via a render function, and its providers merge with the meta level ones rather than clobbering them:

Use that merge behavior deliberately, it's the clean way to give one story an extra provider (a feature flag, a locale override) without duplicating the whole application config in every story that needs a small variation.

Blind spot. Reaching for moduleMetadata when the actual problem is application root scoped is the single most common cause of "why does this only break in Storybook" for animation dependent components. If a component silently no ops its animations in the story but works in the real app, the fix is almost always applicationConfig with the async animations provider, not another attempt at moduleMetadata.

componentWrapperDecorator.

What it is. Wraps the rendered story output in either a template string or a host component. Two forms:

Power move. Use the component reference form when the "wrapper" is itself a real piece of your design system (a card shell, a themed container), you get the actual production wrapper instead of a hand rolled that drifts from what ships. The template string form is for cosmetic story viewing conveniences (margin, a background swatch) that have no business existing in production code.

Blind spot. This decorator changes what gets snapshotted. If you add wrapper margin/padding after Chromatic baselines exist, every story using that decorator will show a "regression" that's really just your own wrapper change, expected, but it'll alarm whoever's triaging the UI Tests build if they don't know to look here first.

Custom render + argsToTemplate.

What it is. The documented escape hatch for stories the default single component render can't express, multiple components composed together, projected content, anything with structure beyond "render this component with these inputs."

Power move. emits bindings against template variables, not inlined literals, which is the whole reason Controls still works reactively on a custom rendered story. Hand writing yourself defeats Controls silently; nothing errors, the control panel just stops doing anything when you drag its slider.

Blind spot. Custom render is a trapdoor out of CSF's declarative model, and it's tempting to reach for it the moment a story feels slightly awkward. Every custom render is a story Compodoc driven argType inference, autodocs prop tables, and future automated doc generation partially stop understanding, because they're built for "component + args," not "arbitrary template you wrote." Use it for genuine composition needs, not for things moduleMetadata or a second story would solve more plainly.

Choosing under pressure.

You have five minutes before a demo and a component won't render. In order:
Compiler complains about an unknown element / missing import becomes moduleMetadata, imports. Standalone component? It goes in imports, not declarations, check that first, it's the most common five minute waster.
Component renders but something that depends on app root wiring is silently broken (animations don't fire, HTTP call throws "no provider," router dependent directive is inert) becomes applicationConfig, not moduleMetadata. If you've already tried moduleMetadata twice and it's still broken, this is almost certainly why.
Component renders correctly but looks wrong in isolation (no padding, no background, floats oddly) becomes componentWrapperDecorator. Don't reach for a custom render just to add a.
You need to show two components together, or project content into slots becomes custom render + argsToTemplate. Accept the docs/Controls tradeoff knowingly rather than discovering it later.
Controls panel edits do nothing becomes check whether a custom render inlined literal values instead of using argsToTemplate. This is the single most common "Controls is broken" report that isn't actually a Storybook bug.
argTypes/control types look wrong or missing entirely (a boolean input renders as a free text field) becomes Compodoc isn't wired, or you're on Angular signal inputs (input/model), which have historically been poorly extracted by Compodoc. Don't burn your five minutes chasing a "bug", hand write the argTypes for that prop and move on; this is a known rough edge, not something you'll fix under deadline.
A story that passed yesterday is red in CI today, and nobody touched that component becomes don't assume the component broke. Check whether preview.ts changed, a barrel imported decorator moved, or a dependency bump landed, TurboSnap and the test runner both key off exactly this kind of blast radius, and the "unrelated" file is usually the actual cause.

The meta rule: symptom location lies about cause location in this stack more than most. A rendering failure is often a wiring failure one decorator away, not a bug in the component you're staring at.

Setup that pays rent.

Everything here is a one time cost that keeps paying back for the life of the project. Do it during setup, not "when we have time", you won't.

1. Install and explicitly, on day one.
Since v9, neither ships bundled, was dismantled, so docs and accessibility are opt in installs (, same pattern for a11y). Teams that skip this at setup end up retrofitting accessibility checks onto a hundred existing stories later, which is a much worse afternoon than adding the addon before story number 1 exists.

2. Turn on Compodoc in angular.json, not per developer local config.

on the storybook builder target. Without it, Controls and autodocs prop tables are thin to useless, you'll hand author every argTypes entry forever, which is exactly the kind of tax that quietly convinces a team Storybook "isn't worth the upkeep." One config block, once, avoids that.

3. Decide vs at project start, not mid project.
Official guidance: Angular ≥18 supports the Webpack based; Angular ≥21 is steered toward for faster builds and Vitest addon compatibility. Switching renderer mid project touches every story's import specifiers (same symbols, different package), cheap on day one, an afternoon of sed and pray six months in.

4. Set globally in preview.ts, opt individual components out.

Then on the rare component that genuinely shouldn't have a docs page. Defaulting to "docs on" means every new component a teammate adds gets documentation without anyone remembering to flip a switch, the alternative (opt in per component) reliably produces a Storybook where half the components have docs and nobody agrees on why.

5. Audit preview.ts's imports before you turn on TurboSnap.
TurboSnap traces the dependency graph to decide which stories a commit could have affected; anything imported by preview.ts is treated as touching everything. A barrel file  imported there means one unrelated decorator edit invalidates your entire TurboSnap savings for that build. Import only the specific global decorators/parameters you need directly, not a barrel, this is boring to check once and expensive to discover after three months of "why is TurboSnap not saving us anything."

6. Wire Chromatic into CI with, and reserve for main only.

CHROMATIC PROJECT TOKEN as a CI secret, chromatic in devDependencies. The flag matters from day one: without it, the first legitimate visual change anyone makes fails the build, and the team's first experience of Chromatic is "it's blocking me for no reason," which is how projects end up with Chromatic disabled in CI within a month. Let visual diffs surface as a status check to review, not a hard failure, until baselines are actually stable, then tighten via branch protection once the team trusts the signal.

7. Define Chromatic Modes once, in, before your theme/viewport count grows.

Modes stack across project/component/story parameters.chromatic.modes, and each mode gets its own baseline, keyed on the mode's name. Naming them well up front matters, rename a mode later and you silently orphan its baseline and start a fresh approval cycle for every story using it. Cheap to get right at setup, mildly maddening to notice after the fact when "regressions" turn out to just be a renamed mode with no baseline yet.

Related: concepts.md for the mental models these tools implement, index.md for the guide map, L07 for the a11y addon in depth, L08 for play functions and the test runner, L09 for what to do when the setup above wasn't done from day one.


Part 17. Dictionary.

Dictionary.
Every term you'll meet across the 10 rungs of this guide, defined plainly and pinned to where it shows up in practice.

Core Storybook concepts.

Story, A single rendered state of a component (e.g. "Button / Primary", "Button / Disabled"). The atomic unit of Storybook; one function/object per state. Introduced conceptually in L02.

CSF (Component Story Format), The file format for writing stories: a default export (meta) describing the component, plus named exports, each one a story. CSF3 is the current stable generation, stories are plain objects  rather than render functions, letting Storybook infer as much as possible. See L02.

CSF Factories (aka "CSF Next"), The next generation authoring API, built around defineMain / definePreview and / calls instead of plain object exports. At Storybook 10.5.5 this is Preview status and React first; Angular support is experimental/unshipped for GA. Mentioned in L02 and L03 as a forward looking note, not the default pattern to teach.

meta, The default export of a story file. Declares which component the file's stories belong to, plus shared args, argTypes, decorators, parameters, and tags that apply to every story in the file unless a story overrides them. See L02.

/, TypeScript utility types for typing meta and individual stories. React idiom types over; Angular idiom types over the component class itself, a real, easy to miss difference. See L03.

Args, The named inputs a story is rendered with, the story level equivalent of props. In Angular specifically, args map onto the component's s and s; changing an arg re renders the story with new bindings. Central to L04, introduced in L02.

Controls, The addon driven UI panel that turns argTypes into interactive widgets (text box, boolean toggle, select, color picker.) so a non engineer can manipulate a story's args live in the browser. Core subject of L04.

argTypes, Metadata describing each arg: its control type, options, description, default value. Can be authored by hand or inferred automatically from source analysis (see Compodoc below, for Angular). See L04.

Decorator, A wrapper function that renders around a story (or all stories in a file, or all stories globally) to supply context the component needs but shouldn't own itself, routing, theming, DI providers, layout chrome. The general concept lives in L05; Angular's specific decorator flavors (moduleMetadata, applicationConfig, componentWrapperDecorator) live in L03.

Parameters, Static, non arg metadata attached to a story/component/project that addons read to change their own behavior (e.g. a layout parameter, an a11y config, a Chromatic mode config). Unlike args, parameters aren't meant to be edited live via Controls. See L05.

Globals / globalTypes / initialGlobals, Project wide state (theme, locale, viewport) that isn't owned by any single story but that stories and decorators can read and react to, the toolbar level switches at the top of the Storybook UI. Declared in preview.ts. Storybook 9 added story globals, i.e. per story overrides of this global context. See L05., The project level config file: which files are stories (stories), which addons load (addons), and which renderer/builder to use. See L03 and L05., The config file for everything that applies across every story: parameters, decorators, globalTypes, initialGlobals, tags. See L05.

Tags, String labels  attached to a meta, a story, or globally, used to opt components in or out of behavior like autodocs generation, or to filter/organize the sidebar. See L06.

Rendering & framework layer.

Renderer, The package that teaches Storybook how to mount a specific framework's components (, a React renderer, etc.). L03 is entirely about the Angular renderer., The long standing Angular renderer package, Webpack 5 based, wired into the project as Angular CLI builders ( / ). Supports Angular ≥18.0 23.0. See L03., The newer Angular renderer package, running its build through the AnalogJS Vite plugin. Officially recommended over for Angular ≥21 projects wanting faster builds and Vitest addon support. Same version line as every other Storybook package (10.5.5). See L03.

Builder, The underlying bundler Storybook uses to compile stories and preview code (Webpack 5 or Vite). Which builder is active depends on which of the two Angular renderer packages is installed. See L03.

moduleMetadata, An Angular specific decorator supplying imports (NgModules or standalone components), declarations (template used components), and providers for a story's Angular module context. Standalone components go in imports, not declarations. See L03.

applicationConfig, An Angular specific decorator for application root level providers, the modern functions like provideAnimationsAsync or provideHttpClient. Can be set at meta level and merged with additional providers at story level via a render function. See L03.

componentWrapperDecorator, An Angular specific decorator that wraps a rendered story in surrounding markup (a template string callback) or inside a host component that contains. See L03.

argsToTemplate, A helper used inside a custom render function that turns an args object into Angular property bindings in a template string, keeping them reactive (bound to template variables) rather than inlined as static literals. See L03.

Compodoc, The static analysis tool Angular's renderer uses (in place of React's react docgen) to read your JSDoc comments and infer prop tables / control types for Controls and docs. Enabled via in angular.json's Storybook builder config. Without it, argTypes inference is thin. See L03 and L04.

Signal based inputs (input, model, output), Angular's newer reactive primitive alternative to decorator based /. Current (2026) behavior of Compodoc/Controls inference against signal inputs is unverified, do not assume it "just works." Flagged in L03.

Documentation layer.

Autodocs, Storybook's mechanism for auto generating a documentation page per component from its stories and inferred prop tables, turned on via. Core subject of L06.

MDX, A Markdown plus JSX file format Storybook supports for hand authored documentation pages that can embed live stories alongside prose. Covered in L06., The separately installed addon that powers docs pages and autodocs generation. As of Storybook 9+, docs are no longer bundled by default, this addon must be explicitly added. See L06.

Docs page, The rendered documentation view for a component: description, prop/argTypes table, and embedded story canvases. What "autodocs" produces. See L06.

Accessibility layer., The accessibility addon; runs axe core checks against the rendered story and surfaces violations in a dedicated panel. Entire subject of L07.

axe core, The underlying open source accessibility rules engine that both and Chromatic's accessibility tests are built on. See L07.

a11y context parameter, The Storybook 9+ mechanism (replacing the removed element parameter and manual flag) for scoping which DOM the axe core Context API checks, plus the new globals.a11y.manual global for toggling manual run mode. See L07.

Violation, An axe core finding that an element fails a specific accessibility rule (e.g. insufficient color contrast, missing label). What the a11y panel lists per story. See L07.

Testing layer.

Play function, A function attached to a story that runs after render, driving the component programmatically (click, type, hover) to test interaction behavior directly inside Storybook's own runtime. Core subject of L08., The current import path (replacing the frozen package) for testing utilities used inside play functions: expect, userEvent, fn, within. See L08.

Interaction test, A test built on a play function that simulates user interaction and asserts on the result; one of the three pillars of Storybook Test (alongside visual and accessibility tests). See L08.

Test runner, A CLI tool (0.24.4) that executes every story's play function headlessly, outside the browser UI, typically in CI. Officially superseded by the Vitest addon for any Vite powered framework, mentioned in L08 as the tool this guide's rung is really about, alongside the direction Storybook is moving., The addon (renamed and stabilized from ) that runs Storybook's interaction/visual/a11y tests through Vitest directly, as the modern replacement path for the standalone test runner. Supports Vitest 4 as of Storybook 10. See L08.

Storybook Test, The umbrella name (introduced in v9) for the unified, Vitest powered testing story spanning interaction, accessibility, and visual (Chromatic) testing, plus the Test Widget UI (watch mode, coverage, story generation). See L08.

method (experimental), A Storybook 10 feature for attaching a test directly to a story via a new method; syntax and status are not yet fully documented/verified. Noted in L08 as an emerging pattern to watch, not to teach as settled.

Module automocking / sb.mock, A Storybook 10 feature (modeled on Vitest's vi.mock) that lets stories automatically mock imported modules, working in both Vite and Webpack, in dev and static builds. Exact API surface is still thin in the docs. Mentioned in L08.

Visual regression & review (Chromatic).

Chromatic, The hosted visual testing/review service built by the Storybook team; builds your Storybook in the cloud, renders every story, and diffs it against history. The CLI package is chromatic (18.1.0). Backbone of L09 and L10.

Snapshot, One captured render of one story, in one browser, at one viewport, under one mode. The unit Chromatic bills and diffs. See L10.

Baseline, The last snapshot for a given story (and mode) that a human explicitly accepted. New snapshots are diffed against it. Tracked per branch and reconciled via Git ancestry. See L10.

Accept / Deny, The two responses to a visual diff in Chromatic: accept makes the new render the baseline; deny flags it as a regression. See L10.

UI Tests, Chromatic's automated regression guard workflow: compares the current build to the stored baseline to catch unintentional changes (visual, interaction, accessibility). Distinct from UI Review. See L10.

UI Review, Chromatic's human collaboration workflow for intentional changes: diffs the latest PR branch commit against the merge base, assigns reviewers, tracks change requests, and requires reviewer approval. Meant to be adopted once UI Tests are already green. See L10.

Merge base, The shared git ancestor commit of a PR branch and its target branch; what UI Review diffs the PR's latest commit against. See L10.

TurboSnap, A Chromatic optimization  that uses Git history plus the bundler's dependency graph to snapshot only stories actually affected by a commit, copying the rest from baseline at a fraction of the cost. Falls back to a full rebuild on config changes, lockfile mismatches, preview.js imported file changes, and a few other triggers. See L09 and L10.

/, TurboSnap related flags: excludes files from dependency tracing (reduces over invalidation); declares assets that aren't part of the bundle graph but should still trigger a rebuild if changed. See L10.

Mode, A named global configuration (theme, viewport, locale, etc.) that a story can be snapshotted under, built on Storybook globals plus decorators. Each mode gets independent baselines and approvals keyed on its name. Defined conventionally in, applied via. See L10.

SteadySnap, A Chromatic flake reduction feature (stabilizes rendering, freezes dynamic content, uses burst capture); exact configuration/GA status unverified. Mentioned in L10 as a name to recognize, not a mechanism to teach in depth.

CHROMATIC PROJECT TOKEN, The secret used to authenticate CLI/CI calls to a specific Chromatic project. See L10.

chromatic.config.json, An alternative to CLI flags for Chromatic configuration, using camelCase keys where flags are kebab case. See L10.

Drift, migration & governance.

Drift, The gap that accumulates between a Storybook install's config/addons/story patterns and current best practice when nobody actively maintains it, stale addon essentials imports, CJS era config, orphaned baselines. The problem L09 is about diagnosing and fixing.

ESM only, The sole breaking change in Storybook 10.0: CommonJS support was removed entirely, requiring and all configs to be valid ES modules. Central migration concern in L09.

(dismantled), The former bundle addon (actions, controls, interactions, viewport, backgrounds, measure, outline, toolbars, highlight) that has been broken apart; those features are now core, and docs/a11y/vitest/themes must be installed separately. A key thing to detect and fix when inheriting an old project. See L09.

Import path moves, The renamed in 9/10 import surfaces every drifted codebase tends to still use the old form of: becomes, becomes, becomes, becomes, becomes. See L09.

Governed product, The framing of L10: treating Storybook not as a dev toy but as an owned, CI gated system with branch protection, blocking status checks, and clear ownership of baselines and review policy.

Status check (GitHub), A PR level pass/fail signal Chromatic posts automatically on a linked repo ("UI Tests", "Storybook Publish", "UI Review"), which can be made blocking via branch protection rules. See L10., A Chromatic CLI flag that prevents CI from failing merely because visual diffs exist (as opposed to a Chromatic side infrastructure failure), diffs still need human accept/deny, but they don't red X the build. See L10., A Chromatic CLI flag that auto approves diffs on a given branch (typically main), used to keep a trunk branch's baselines current without manual review. See L10.
