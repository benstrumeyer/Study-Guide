# Documentation designers and PMs actually read
> Autodocs as the free floor and MDX as the real deliverable — docs that answer the questions non-engineers actually arrive with.

**Tier:** Intermediate  |  **Lesson handle:** documentation-autodocs-and-mdx

## Intuition

Picture your Storybook as a building. Autodocs is the concrete foundation slab — it gets poured automatically the moment you tell it to, and it's structurally fine, but nobody wants to hang out on a foundation slab. It's a table of `@Input()` names, types, and default values, generated for free from whatever your components already expose. It's useful. It's also not what a designer or a PM came looking for.

Here's the thing nobody tells junior Storybook writers: engineers and non-engineers arrive at your docs asking completely different questions. An engineer wants to know the prop signature so they can wire up a binding — autodocs answers that instantly. But a designer opens the same page asking **"which of these three button variants do I use, and when?"** A PM opens it asking **"what can this component actually do — does it support a loading state, can it be disabled, does it handle errors?"** Neither of those is a row in a props table. A props table lists `variant: 'primary' | 'secondary' | 'tertiary'` — it does not tell anyone that secondary is for de-emphasized actions inside a modal footer, or that tertiary should never appear twice in the same view. That distinction is what the actual humans reading your docs are there for, and it only exists if you write it down.

This is the gap MDX closes. Autodocs is the floor everyone gets automatically. MDX is the deliverable you build on top of it — a real page where prose sits next to live, running examples, where "when to use this" gets its own section with the same seriousness as "how to configure this," and where your do/don't guidance is enforced by actual rendered stories instead of a paragraph someone will eventually stop believing.

## What's actually happening

### Autodocs: the mechanism, precisely

Autodocs is controlled entirely by the `tags` array, and it can be switched on at three different scopes:

**Per component**, on the `meta` object in a story file:
```ts
import { Meta, StoryObj } from '@storybook/angular';
import { AlertComponent } from './alert.component';

const meta: Meta<AlertComponent> = {
  component: AlertComponent,
  tags: ['autodocs'],
};
export default meta;
```

**On an individual story**, when you want a docs page generated even though the component itself isn't tagged:
```ts
export const Danger: StoryObj<AlertComponent> = {
  args: { severity: 'danger' },
  tags: ['autodocs'],
};
```

**Globally**, in `.storybook/preview.ts`, so every component gets a docs page unless it opts out:
```ts
// .storybook/preview.ts
export default {
  tags: ['autodocs'],
};
```

And the escape hatch — a specific component opting **out** of a global default:
```ts
const meta: Meta<InternalDebugPanelComponent> = {
  component: InternalDebugPanelComponent,
  tags: ['!autodocs'],
};
```

Think of `tags` as a set that gets unioned across scopes — global adds `autodocs` to everything, and a component-level `!autodocs` subtracts it back out for just that one file. That's the entire control surface: three places to turn it on, one tag to turn it back off.

> **Common misconception:** "Storybook comes with docs built in — I just need `tags: ['autodocs']` and I'm done." Not anymore. As of Storybook 9+, `@storybook/addon-essentials` was dismantled and docs are **no longer bundled**. If you scaffold a fresh Storybook and add `tags: ['autodocs']` without the docs addon installed, nothing renders — there's no docs UI to render it. You must explicitly run:
> ```
> npx storybook add @storybook/addon-docs
> ```
> first. This trips people upgrading from older Storybook installs the most, because their muscle memory says "autodocs just works" — it did, in the version they last touched.

### The packages that no longer exist

Two addons you may remember, or may find referenced in stale tutorials, were **removed in v9** and will not install:

- `@storybook/addon-storysource` — used to show a raw source-code panel alongside a story.
- `@storybook/addon-mdx-gfm` — used to add GitHub-flavored Markdown support (tables, strikethrough, task lists) inside MDX.

If a blog post or an old internal wiki page tells you to install either, that instruction is stale. Don't reach for them — there is no drop-in replacement bundled by default; if you need GFM-style tables in your MDX prose, you write standard Markdown tables (which MDX already supports at the CommonMark level) rather than reaching for the removed addon.

### MDX: prose that runs your stories, not prose that describes them

An `.mdx` file is Markdown with JSX embedded in it, and — critically for docs that don't rot — it can import and render your **actual story objects**, not a hand-typed copy of your component's usage.

The failure mode MDX exists to prevent: someone writes a docs page with a fenced code block showing "here's how you use the Alert component," and six weeks later the component's API changes and nobody remembers to update the fenced block. Now your docs actively lie. A live story embedded in MDX can't drift like that — if the component's API changes and the story doesn't get updated to match, the story itself breaks in Storybook's UI, which is a loud, visible failure instead of a silent, embarrassing one.

A minimal MDX docs page:
```mdx
import { Meta, Story, Canvas } from '@storybook/addon-docs/blocks';
import * as AlertStories from './alert.stories';

<Meta of={AlertStories} />

# Alert

Alerts interrupt the user to communicate something they need to act on
or be aware of right now. They are not for passive status information —
use a Badge or a Toast for that instead.

## When to use which variant

- **Danger** — the user's last action failed or will cause data loss.
  Use this sparingly; if every alert is red, none of them are.
- **Warning** — something needs attention but nothing has broken yet.
- **Info** — background context the user didn't ask for but should see.

<Canvas>
  <Story of={AlertStories.Danger} />
</Canvas>

<Canvas>
  <Story of={AlertStories.Warning} />
</Canvas>
```

Notice what's doing the real work here: the prose under "When to use which variant" is answering the designer's actual question — not "what props exist" but "which one, when." The `<Story of={...} />` references are pulling in stories you already wrote and already keep passing — so the examples in the doc are provably current, because they're the same code Storybook renders everywhere else.

### Where descriptions actually come from, for Angular

This is the piece that trips people coming from React tutorials. In React, autodocs infers prop descriptions via `react-docgen`, reading TypeScript types and adjacent comments. Angular does not use that tool. As covered in depth in [L04](./L04-args-controls-and-story-api.md), Angular's docs and Controls inference runs through **Compodoc**, which performs static analysis of your component source and specifically reads **JSDoc comments** on your `@Input()` and `@Output()` properties:

```ts
export class AlertComponent {
  /**
   * Controls the visual severity and icon of the alert.
   * Use 'danger' only for actions the user cannot undo.
   */
  @Input() severity: 'info' | 'warning' | 'danger' = 'info';
}
```

Compodoc must be enabled in `angular.json` on the Storybook builder for any of this to reach the docs page:
```json
"compodoc": true,
"compodocArgs": ["-e", "json", "-d", "."]
```

If you skip this, autodocs will still render — it'll show the input name and its type — but the description column stays blank, and Controls will offer a bare text field instead of a proper dropdown for a union type. The JSDoc comment isn't decoration; it's the actual data source. Skip it and your "free" autodocs floor is a table with no descriptions at all — which brings you right back to the "props table doesn't answer their question" problem, just faster.

### Making usage guidance first-class, and keeping it honest with stories

The single highest-leverage thing you can do in an MDX docs page is give "when to use this" and "do/don't" the same structural weight as "how to configure this" — and then back every claim with a story, so a reviewer (or a future you) can catch drift.

```mdx
## Do and don't

<Canvas>
  <Story of={AlertStories.DoUseForBlockingActions} />
</Canvas>

Use an Alert when the user must acknowledge something before continuing —
a failed save, a destructive confirmation, a required field.

<Canvas>
  <Story of={AlertStories.DontUseForPassiveStatus} />
</Canvas>

Don't use an Alert for passive status ("Saved") — that's a Toast. An Alert
that appears and disappears on its own trains users to ignore all Alerts.
```

And the stories backing that — ordinary CSF3, nothing exotic:
```ts
export const DoUseForBlockingActions: Story = {
  args: { severity: 'danger', message: 'This will delete 12 records permanently.' },
};

export const DontUseForPassiveStatus: Story = {
  args: { severity: 'info', message: 'Saved.' },
  parameters: {
    docs: { description: { story: 'Anti-pattern — use a Toast instead.' } },
  },
};
```

Because `DontUseForPassiveStatus` is a real story, it renders in Storybook's own story list and can be exercised by [interaction tests](./L08-play-functions-and-interaction-tests.md) or visual regression tooling exactly like any other story. Your "don't" example can't quietly stop compiling the way a fenced code block can — if the component's API changes underneath it, the story breaks visibly instead of leaving stale prose that no longer matches reality.

### Composition examples belong here too

The other question designers and PMs ask that a props table can never answer: "does this work combined with that other component?" Show it as a story, embed it in the MDX page:

```ts
export const InsideAModalFooter: Story = {
  render: () => ({
    template: `
      <demo-modal>
        <demo-alert severity="warning">Unsaved changes will be lost.</demo-alert>
        <demo-button-row>
          <demo-button variant="tertiary">Cancel</demo-button>
          <demo-button variant="primary">Discard</demo-button>
        </demo-button-row>
      </demo-modal>
    `,
  }),
};
```

```mermaid
flowchart LR
    A["Component source + JSDoc"] --> B["Compodoc static analysis"]
    B --> C["Autodocs props table (free floor)"]
    D["MDX file"] --> E["Prose: when/why, do/don't"]
    D --> F["Live Story references"]
    C --> G["Full docs page"]
    E --> G
    F --> G
    G --> H["Designer: which one, when?"]
    G --> I["PM: what can it do?"]
```
*Autodocs supplies the floor; MDX prose and live stories supply the answer to the question non-engineers actually asked.*

### Shipping the docs, not just writing them

A docs page nobody can reach is a docs page that doesn't exist. The practical endpoint of all of this is a **static build**:
```
npm run build-storybook
```
(wired via the Angular CLI builder as covered in [L03](./L03-the-angular-renderer.md) — commonly `ng run <project>:build-storybook`). That static output — HTML, JS, and your MDX-rendered docs pages baked in — gets hosted somewhere durable and linked from wherever your team actually looks: a README, an internal wiki, a Slack channel topic. Once you publish that URL, it stops being "docs you wrote" and starts being **your design system's public surface** — the thing designers bookmark, the thing PMs link in a spec, the thing a new engineer opens before they ask a question in Slack. Treat the published URL with the same seriousness you'd treat a public API: don't let it 404, don't let it drift months behind main, and don't bury it three folders deep where nobody finds it twice.

## The workflow (copy this)

1. Install the docs addon if it isn't already present — remember, it's not bundled:
   ```
   npx storybook add @storybook/addon-docs
   ```
2. Decide your autodocs default. For most component libraries, turn it on globally in `preview.ts` and opt specific components out, rather than opting every component in one at a time:
   ```ts
   // .storybook/preview.ts
   export default { tags: ['autodocs'] };
   ```
3. For each `@Input()`/`@Output()` you want documented, write a JSDoc comment above the property describing *what it does and when to reach for non-default values* — not just repeating the type.
4. Confirm Compodoc is enabled in `angular.json` (`"compodoc": true`) so those comments actually surface in the docs page and in Controls.
5. For any component that's more than a trivial wrapper, write a companion `ComponentName.mdx` file next to `ComponentName.stories.ts`. Structure it as:
   - a short "what this is" paragraph
   - a "when to use which variant" section aimed squarely at the designer's question
   - live `<Story of={...} />` embeds for the primary variants
   - a "do / don't" section backed by real stories, not prose alone
   - a composition example showing the component alongside its most common neighbor
6. Build the static Storybook and check the docs page renders as expected before treating it as shippable:
   ```
   npm run build-storybook
   ```
7. Publish the static build somewhere durable and link it from your project's README or wiki. That link is now the design system's front door — keep it current.

## Produce the artifact

Take one component in your own Storybook and give it a full documentation pass:

- Add JSDoc comments to its `@Input()`/`@Output()` properties describing intent, not just type.
- Confirm `tags: ['autodocs']` is reaching it (globally or per-component) and that its autodocs page shows populated descriptions — if it doesn't, check Compodoc is enabled before assuming autodocs is broken.
- Write a `ComponentName.mdx` file with: an intro paragraph, a "when to use which variant" section, at least one live `<Story>` embed, and a do/don't pair backed by two real stories (one "do," one "don't").
- Add one composition story showing the component nested inside another component from your library.
- Run `build-storybook` and confirm the MDX page renders with working live examples, not broken imports.

## Pitfalls

- **Assuming autodocs ships out of the box.** In v9+, it doesn't — install `@storybook/addon-docs` explicitly or `tags: ['autodocs']` does nothing visible.
- **Writing usage guidance as prose only, with no story backing it.** A "don't do this" sentence with no matching story is a claim nobody can verify and nobody will maintain. Six months later it's either wrong or ignored.
- **Duplicating code into fenced Markdown blocks instead of embedding real stories.** The moment the component's API changes, the fenced block silently lies. A live `<Story of={...} />` breaks loudly instead.
- **Forgetting Compodoc.** Without `"compodoc": true` in `angular.json`, your carefully written JSDoc comments never make it into the docs page or Controls — you'll wonder why descriptions are blank.
- **Reaching for `@storybook/addon-storysource` or `@storybook/addon-mdx-gfm`.** Both were removed in v9. Stale tutorials still reference them; installing them will fail or do nothing useful.
- **Treating the props table as the whole documentation job.** It answers "what's the API," which is an engineer's question. It doesn't answer "which one do I use" or "what can this do" — those need dedicated prose sections, written on purpose.
- **Building a static Storybook once and never re-publishing it.** A stale published docs URL erodes trust fast — once a PM catches it showing a variant that no longer exists, they stop trusting the link and go back to asking in Slack.

## Terms used

- **Autodocs** — the `tags: ['autodocs']` mechanism that auto-generates a docs page (props table, description, live canvas) for a component, at meta, story, or global scope.
- **`@storybook/addon-docs`** — the addon package that must be explicitly installed in v9+ to get any docs UI at all; no longer bundled via `@storybook/addon-essentials`.
- **MDX** — Markdown with embedded JSX, used to author a docs page that mixes prose with live, running Storybook stories rather than static code snippets.
- **Compodoc** — the static-analysis tool Angular's Storybook integration uses to extract prop types and JSDoc descriptions for autodocs and Controls, in place of React's `react-docgen`.
- **`<Story of={...} />` / `<Canvas>`** — MDX blocks (from `@storybook/addon-docs/blocks`) that render a real, referenced story inline in a docs page.
- **Do/don't stories** — ordinary stories authored specifically to demonstrate correct and incorrect usage, embedded in MDX so the guidance can't silently drift from the component's real behavior.

## Going deeper

- [L04 — args, controls, and designing the story API](./L04-args-controls-and-story-api.md) for how Compodoc-driven inference feeds Controls.
- [L03 — the Angular renderer specifically](./L03-the-angular-renderer.md) for the `build-storybook` CLI builder wiring this lesson's distribution step relies on.
- [L08 — play functions, interaction tests, and the test runner](./L08-play-functions-and-interaction-tests.md) for exercising the same do/don't stories with automated interaction assertions.
- [L10 — running Storybook as a governed product](./L10-storybook-as-a-governed-product.md) for treating the published docs URL as a maintained product surface rather than a one-time export.
- [design-systems](../../design-systems/_index.md) for the broader practice of documenting a shared component library for cross-functional audiences.

## Check yourself

<details>
<summary>Try to answer before expanding</summary>

1. Name the three places `tags: ['autodocs']` can be set, and the tag that opts a single component back out of a global default.
2. What must be explicitly installed in Storybook 9+ before autodocs will render anything, and why?
3. For an Angular component, where do prop descriptions in the docs page actually come from, and what tool reads them?
4. Why is embedding a live `<Story of={...} />` in an MDX page more reliable long-term than pasting a fenced code-block example?
5. Name the two addons removed in v9 that older tutorials might still tell you to install.
6. A designer opens your docs and asks "which of these three variants do I use?" What section of your MDX page is supposed to answer that, and why doesn't the autodocs props table already answer it?
7. What's the practical last step that turns "docs I wrote" into "the design system's public surface"?

</details>

## TL;DR

Autodocs (`tags: ['autodocs']`, set at meta/story/global scope, opt out with `!autodocs`) is the free props-table floor — but in v9+ you must explicitly install `@storybook/addon-docs` to get it at all, and `@storybook/addon-storysource`/`@storybook/addon-mdx-gfm` no longer exist. For Angular, descriptions come from JSDoc comments parsed by Compodoc, not from types alone — enable `"compodoc": true` in `angular.json` or the table stays blank. The real deliverable is an MDX page that composes prose with live, referenced stories: a "when to use which variant" section answering the designer's question, a "what can this do" narrative answering the PM's, and do/don't and composition guidance backed by actual stories so it can't silently drift out of date. Ship it by building a static Storybook and publishing the docs URL as your design system's real public surface.
