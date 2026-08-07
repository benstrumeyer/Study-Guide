# Inheriting and Upgrading a Drifted Storybook
> The load-bearing rung: audit an unfamiliar `.storybook/` before touching it, then modernize the addon list, run the import migrations, sequence the major-version jumps, and untangle whatever convention drift grew up alongside the config.

**Tier:** Advanced  |  **Lesson handle:** inheriting-a-drifted-storybook

## Intuition

Every other lesson in this guide assumed you were building a Storybook. This one assumes you just inherited someone else's — a repo you didn't write, a `.storybook/` folder nobody has opened in eighteen months, and a Slack message that says "can you get Storybook working again, it's been red on CI for a while."

Think of it like buying a house that's been rental property for a decade. The wiring mostly works. Some of it was upgraded properly by a previous owner, some of it was "temporarily" patched in 2019 and never revisited, and there's a breaker box with three breakers labeled in handwriting you don't recognize. You do not start this job by ripping out the wiring you don't understand. You start by walking the house room to room with a clipboard, writing down what's there, and only *then* deciding what to fix, what to leave, and what order to do it in.

Storybook drift is exactly this. The framework moves fast — three major versions in the last two years, an addon ecosystem that got substantially rebuilt (`@storybook/addon-essentials` doesn't exist as an installable thing anymore), and import paths that changed shape entirely (`@storybook/test` became `storybook/test`). A `.storybook/` folder that was correct when someone set it up in 2023 is now built from packages that are frozen, deprecated, or renamed, wired together with APIs that may or may not still work. Your job is triage first, surgery second.

## What's actually happening

There are really four different kinds of "drift," and conflating them is how upgrades go wrong:

1. **Version drift** — the installed Storybook version is behind current. This is the most visible kind (CI badge, `npm outdated`) and the one people jump to fix first, which is often a mistake because you haven't yet audited what depends on the old behavior.
2. **Addon drift** — the addon list references packages that were merged into core, renamed, or discontinued. `@storybook/addon-essentials` is the marquee example: it used to bundle actions, controls, backgrounds, viewport, and more as one install; as of the current major line those capabilities are **built into Storybook core**, and `addon-essentials` itself is frozen at version 8.6.14 — it will never receive another release. A `.storybook/main.ts` that still lists it isn't necessarily *broken*, but it's telling you the person who wrote it hasn't looked at this file since before the split.
3. **Import-path drift** — code that imports from package names that have been renamed. `@storybook/test` → `storybook/test` is the one that bites hardest because it's used in nearly every interaction test.
4. **Convention drift** — nothing to do with packages at all. This is the human layer: three different people wrote mocking strategies because nobody agreed on one, stories that only render because of a decorator someone added globally and forgot about, sidebar titles that no longer describe what's actually in the folder. This is the drift that upgrade tooling cannot see or fix, because it isn't a version mismatch — it's an accumulated lack of shared convention.

The mistake most people make is treating all four as one problem ("upgrade Storybook") and doing it in one giant commit. The workflow below treats them as four sequential passes, each independently verifiable, each landing green.

```mermaid
flowchart TD
    A[Audit: read everything, change nothing] --> B[Addon-list reconciliation]
    B --> C[Import-path migrations]
    C --> D[Major version upgrade -- 9.0 surface]
    D --> E[Major version upgrade -- 10.0 surface]
    E --> F[Convention-drift cleanup]
    F --> G[Write the findings + rationale doc]
```
*Each stage should leave Storybook running and green before you move to the next.*

### The audit, in detail

Before you change a single line, produce a written findings list. Not a mental note — an actual document (even a scratch markdown file) that answers:

- **Framework package and builder.** Is this `@storybook/angular` (Webpack 5) or `@storybook/angular-vite`? What does `framework.options` say? Is there a stray `webpackFinal` or `viteFinal` override, and does it still do anything useful or is it working around a bug that's since been fixed upstream?
- **Stories globs.** What does `stories` in `main.ts` actually match? Inherited configs frequently have globs that no longer match anything (components got moved, folders got renamed) or that accidentally sweep up test fixtures.
- **The addon list, line by line.** For each entry: is it still a real, separately-installed package, or was its functionality absorbed into core? Is the version pinned to something ancient?
- **Everything in `preview.ts`.** Global decorators, global parameters, `globalTypes`, `initialGlobals`, `tags`. This file has outsized blast radius — a global decorator here silently changes every story in the project, and it's the single most common place convention drift hides.
- **Anything patched, vendored, or forked.** `patch-package` entries, a copy-pasted node_modules file with a comment like `// TEMP FIX, remove after upgrade`, a forked addon living in `.storybook/addons/`. These are landmines: they were written against a specific old version's internals and will silently stop working (or silently keep "working" while doing nothing) after an upgrade.

Write all of this down as a findings list before changing anything. You want a document you can hand to a teammate that says "here is what's here, here is what's stale, here is what I don't yet understand." This also gives you a rollback map — if something breaks three steps later, you know what the *original* state was.

> **Common misconception:** "The addon list is fine, it's just missing a few new ones." In practice the more common failure is the opposite — the addon list has entries for packages whose functionality has been folded into core, so the config is carrying dead weight (and occasionally genuine conflicts, if a core feature and a stale addon both try to register the same UI panel).

### Mapping the addon list against reality

This is the single highest-leverage piece of drift-detection, because it's almost purely mechanical once you know the mapping. The following capabilities used to require separate addon installs and are now **built into Storybook core**: actions, controls, interactions, viewport, backgrounds, measure, outline, toolbars, and highlight. If any of these appear as explicit entries in an inherited `main.ts` addons array, they're very likely leftover — the config predates the consolidation and nobody cleaned it up when the addon started being a no-op (or, in older transitional versions, a compatibility shim).

`@storybook/addon-essentials` — the bundle that used to pull in most of the above in one install — is not being iterated on anymore; the last version it will ever have is 8.6.14. If you see it in a dependency list on a project that's meant to be current, that's a strong signal the whole `.storybook/` setup hasn't been touched since before that consolidation happened.

What's still genuinely a separate install, and should stay in your dependency list if you use it: `@storybook/addon-a11y`, `@storybook/addon-docs`, `@storybook/addon-vitest`, and `@storybook/addon-themes`. Notably, docs are **not** bundled by default anymore — if the project relies on autodocs and you don't see `@storybook/addon-docs` explicitly installed, that's a gap, not drift; you need to add it.

A worked example of what you're likely to find, and what it should become:

```ts
// BEFORE — inherited main.ts, addons array
export default {
  addons: [
    '@storybook/addon-essentials',   // dismantled — remove
    '@storybook/addon-actions',      // now core — remove
    '@storybook/addon-viewport',     // now core — remove
    '@storybook/addon-a11y',         // still separate — keep
    '@storybook/addon-storysource',  // removed entirely in 9 — remove
  ],
};

// AFTER
export default {
  addons: [
    '@storybook/addon-a11y',
    '@storybook/addon-docs',   // add explicitly — no longer bundled
  ],
};
```

## The workflow (copy this)

This is the sequence, staged so Storybook stays green (or at least, staged so you know exactly which commit broke it if it doesn't):

**1. Audit — write findings, change nothing.**
Read `main.ts`/`main.js`, `preview.ts`, every addon in `package.json`, and grep the repo for anything importing from `@storybook/*`. Note the framework/builder pair, the stories globs, and anything patched or forked. Commit nothing yet; produce the findings doc.

**2. Reconcile the addon list.**
Remove anything that's now core (actions, controls, interactions, viewport, backgrounds, measure, outline, toolbars, highlight). Remove `@storybook/addon-essentials`. Confirm `@storybook/addon-docs` is present if autodocs is used anywhere (`tags: ['autodocs']`). Confirm `@storybook/addon-a11y`, `@storybook/addon-vitest`, `@storybook/addon-themes` are present if the project actually uses them, and removed if it doesn't. Run Storybook. It should still boot — this stage is subtraction, not a version bump.

**3. Run the import migrations, mechanically.**
This is a find-and-replace pass across the codebase, not a design decision:

| Old import | New import |
|---|---|
| `@storybook/test` | `storybook/test` |
| `@storybook/addon-actions` | `storybook/actions` |
| `@storybook/addon-viewport` | `storybook/viewport` |
| `@storybook/addon-highlight` | `storybook/highlight` |
| `@storybook/manager-api` | `storybook/manager-api` |
| `@storybook/preview-api` | `storybook/preview-api` |
| `@storybook/theming` | `storybook/theming` |
| (Storybook internals) | `storybook/internal/*` |

And delete outright — these packages were removed, not renamed, so there is no replacement import to swap in:

- `@storybook/addon-storysource`
- `@storybook/addon-mdx-gfm`

If any story or test file uses these, the removal is the whole fix — go find what the story was leaning on the addon for (usually source-code display or GFM rendering in MDX) and decide whether the project still needs that capability at all, rather than hunting for a drop-in replacement that doesn't exist.

Run Storybook and your test suite again. Everything up to this point should be pure mechanical translation with no new capability and no behavior change.

**4. Sequence the 9.0 breaking surface.**
If the inherited project is on 8.x or earlier, this is the first real major-version jump, and it's the bigger of the two breaks you'll face — bigger than 10.0's, which is a surprise to people who assume the newest jump is always the scariest. Before touching the version number, confirm the environment can actually support it:

- Node 20+
- TypeScript 4.9+
- npm v10+ / yarn v4+ / pnpm v9+

Then the file-level changes:

- `.storybook/main.*` must be valid **ESM**. CJS globals — `require`, `__dirname`, `__filename` — are gone. If the inherited `main.js` has a `require()` call in it (common for reading a `tsconfig.json` path or a webpack alias), that line has to be rewritten in ESM terms before the upgrade will even boot.
- Relative imports need **explicit file extensions**. `import { x } from './helpers'` becomes `import { x } from './helpers.js'` (or `.ts`, matching your module resolution setup).
- Framework version floors were raised: **Angular 18+** (15–17 dropped), Svelte 5+, Next.js 14+, Lit 3+.
- `@storybook/svelte-webpack5` was dropped entirely — if the project used it, there's no direct upgrade path for that specific package; it needs to move to a different builder pairing.

```ts
// BEFORE — main.js, CJS-flavored, will not survive the 9.0 jump
const path = require('path');
module.exports = {
  stories: ['../src/**/*.stories.@(ts|tsx)'],
  // ...
};

// AFTER — main.ts, valid ESM
import path from 'node:path';
export default {
  stories: ['../src/**/*.stories.@(ts|tsx)'],
  // ...
};
```

**5. Sequence the 10.0 breaking surface.**
This is a narrower jump — by design, the Storybook team scoped 10.0 to a single breaking change: Storybook is now **ESM-only**, meaning CommonJS support was removed. If the project already made it through step 4 cleanly (its `main.ts` is real ESM, no stray `require`), the remaining checklist is short:

- `tsconfig.json` needs a `moduleResolution` that supports the `"types"` condition — `bundler`, `node16`, or `nodenext`. If the inherited tsconfig has `moduleResolution: "node"` or is missing the field, that's the fix.
- Any **local addon paths** and `core.builder` setting must be fully resolved using `import.meta.resolve()` rather than a bare relative string — this is a change in how Storybook expects those to be specified, not optional stylistic cleanup.
- **Flag the Node version floor rather than asserting one.** Different official sources give different numbers for the minimum Node version on 10.x, and I do not have a single number I can stand behind here. Write down in your findings doc that this needs verification against whatever Storybook is telling you at upgrade time (the CLI itself will refuse to run and tell you if Node is too old), rather than hard-coding a number into your team's docs.

**6. Diagnose and address convention drift.**
This is the pass that has no automated tooling, because it isn't a version problem. Walk the stories folder by folder looking for:

- **Duplicated wrapper components** — two or three near-identical `<StoryWrapper>`/`<TestHost>` components that do the same job, because nobody realized one already existed.
- **Competing mock strategies** — one set of stories mocks a service with `moduleMetadata` providers, another set has a hand-rolled fake class, a third imports a `jest.mock`-style stub that doesn't even run under Storybook's renderer. Pick one, document it, and treat the others as a backlog, not a today problem.
- **Stories that only render because of a global decorator.** Check `preview.ts` for a decorator that, say, wraps every story in a router or a theme provider. Some stories only work because that global exists — if you ever remove or change it, they'll break with no local indication of why. Worth a comment at minimum; worth an explicit per-story decorator if you have time.
- **Titles that no longer match the intended sidebar taxonomy.** `title: 'Old/Nested/Path'` in a `meta` object where the component moved folders eighteen months ago and nobody updated the string.
- **Dead stories for deleted components.** A `.stories.tsx` file sitting next to a component that no longer exists (or was merged into another one), still passing CI because it doesn't actually import anything broken — just testing nothing useful.
- **Mixed typing idioms across files.** Some files using `satisfies Meta<typeof Component>`, others using the older `Meta<Component>` annotation form, with no consistency. On Angular specifically, remember the convention genuinely differs from React — Angular's docs consistently use `Meta<Component>` / `StoryObj<Component>` over the component class, not `satisfies Meta<typeof meta>` — so don't "fix" Angular files to match a React idiom you saw elsewhere; that's not drift, that's the documented Angular pattern.

None of this is required for Storybook to run. All of it is required for the next person who touches this repo to trust what they're looking at.

## Produce the artifact

The artifact for this lesson is the audit-and-upgrade findings document itself — the thing you write in step 1 and keep updating through step 6. A good one looks like this:

```markdown
# Storybook audit — <repo name> — <date>

## Starting state
- Storybook: 8.4.2, framework: @storybook/angular (Webpack 5)
- Node in CI: 18.x (needs bump before any upgrade)
- Addons installed: addon-essentials, addon-a11y, addon-viewport, addon-storysource

## Findings
- addon-essentials: dismantled upstream, remove; core now covers actions/controls/viewport
- addon-storysource: removed in v9, no replacement, 4 stories reference `source` param — drop the param
- preview.ts has a global `moduleMetadata` decorator injecting a fake AuthService — three
  component stories only pass because of this; not documented anywhere else
- 6 dead story files for `LegacyBanner`, `LegacyBanner2` (component deleted 2024-11)

## Plan (staged commits)
1. Addon reconciliation (this commit)
2. Import migrations (@storybook/test -> storybook/test, etc.)
3. Node bump to 20 in CI + local, then 9.0 upgrade
4. 10.0 upgrade (tsconfig moduleResolution -> bundler)
5. Convention cleanup: consolidate mock strategy, delete dead stories, retitle 12 files

## Deliberately deleted, not repaired
- LegacyBanner.stories.tsx, LegacyBanner2.stories.tsx — component removed 2024-11, no
  successor component exists, confirmed with #design-systems channel before deleting

## Node version note
- 10.x Node floor is stated differently across two official sources; go with whatever
  the Storybook CLI reports at upgrade time, re-verify before writing final docs
```

Keep this file in the repo (or wherever your team keeps upgrade notes) rather than only in your own head or a closed PR description — it's the rationale the next maintainer needs when they wonder why a story got deleted instead of fixed.

## Pitfalls

- **Upgrading the version number before auditing.** You'll immediately conflate "this broke because of the new major version" with "this was already broken and the old version just didn't complain."
- **Treating `@storybook/addon-essentials` as still-installable for new setups.** It's frozen at 8.6.14. If you see a fresh `package.json` pinning it, that's not a preference, it's staleness.
- **Assuming CSF Factories (`defineMain`/`definePreview`) are ready to adopt on Angular.** As of the current major line, CSF Factories are Preview-status and React-only at the outset, with other renderers expected later in the 10.x line. Do not migrate an Angular project's story files to that pattern based on something you saw in a `next`-branch doc snippet — treat CSF3 as the canonical Angular form for now.
- **Deleting a stale addon without checking what actually depended on it.** `addon-storysource`'s removal, for instance, means any `parameters.storySource` usage in your stories is now inert — grep for it before you assume the addon removal was a no-op.
- **Silently "fixing" Angular's `Meta<Component>` typing style to match React's `satisfies Meta<typeof meta>`.** That's not drift, it's a documented difference between renderers.
- **Panicking over manager-UI component renames** (`IconButton` → `Button variant="ghost"`, the `Tabs` family → `TabsView`, Modal's close API, `WithTooltip`'s reimplementation). These only matter if your team **builds or maintains a custom addon**. If nobody on the team writes addon UI code, note it in your findings and move on — don't refactor story files over it.
- **Doing the convention-drift cleanup and the version upgrade in the same commit.** Keep them separate; if something regresses, you want to know instantly which category it came from.
- **Asserting a single precise Node floor for the 10.x line in team docs.** The available official sources disagree; state it as "verify against the Storybook CLI's own check" rather than picking one number to memorize.

## Terms used

- **Drift** — the gap between what a config file assumes about the world and what's actually true anymore (a renamed package, a moved component, a convention nobody wrote down).
- **Addon consolidation** — the process by which capabilities that used to require a separate addon install (actions, controls, viewport, etc.) were folded into Storybook core.
- **Import-path migration** — a mechanical rename of an import specifier (e.g. `@storybook/test` → `storybook/test`) with no behavior change, distinct from a breaking API change.
- **Breaking surface** — the specific, enumerable set of things a major version bump actually changes, as opposed to "everything might be different."
- **CSF Factories** — the newer, factory-function-based story authoring API (`defineMain`, `definePreview`, `meta.story(...)`), Preview-status and React-first as of the current major line.
- **Convention drift** — inconsistency in how a team writes stories (mocking strategy, wrapper components, titles, typing idioms) that accumulates independent of any package version.

## Going deeper

- [args, controls, and designing the story API](./L04-args-controls-and-story-api.md) — useful context for why the args/controls capability moving into core changes nothing about how you write stories, only how you install the project.
- [documentation designers and PMs actually read](./L06-documentation-autodocs-and-mdx.md) — relevant since `@storybook/addon-docs` is no longer bundled and autodocs setups are one of the most common upgrade casualties.
- [the accessibility addon](./L07-the-accessibility-addon.md) — `@storybook/addon-a11y` is one of the packages that stayed a separate install; worth confirming it's still wired correctly post-upgrade.
- [running Storybook as a governed product](./L10-storybook-as-a-governed-product.md) — the natural next step once the drift is cleared: how to keep a Storybook from drifting again.
- [reading unfamiliar codebases](../../reading-codebases/_index.md) — the audit-first mindset in this lesson is a specific application of general codebase-orientation practice.

## Check yourself

<details>
<summary>Try to answer before expanding</summary>

1. Why does the audit step come before any version bump, even though it feels slower?
2. Name three capabilities that used to be separate addons and are now built into Storybook core.
3. What happened to `@storybook/addon-essentials` — is it still receiving updates?
4. What's the mechanical replacement for `@storybook/test` imports? Is there a replacement for `@storybook/addon-storysource`?
5. What are the three environment floors (Node, TypeScript, package manager) required before attempting the 9.0 upgrade?
6. What is the *sole* breaking change in the 10.0 major version, per the official announcement?
7. Under 10.0, what specifically needs to change about how local addon paths and `core.builder` are specified?
8. Give two concrete examples of convention drift that no amount of `npm install` will fix.
9. When should you migrate an Angular project's stories to CSF Factories, based on what's actually verified about their status?
10. Who should care about the manager-UI component renames (`IconButton`, `TabsView`, etc.), and who can safely ignore them?

</details>

## TL;DR

Inheriting a drifted Storybook is a four-layer problem — version drift, addon drift, import-path drift, and convention drift — and they need four separate passes, not one big rewrite. Audit everything in writing before changing anything. Reconcile the addon list against what actually moved into core (actions, controls, interactions, viewport, backgrounds, measure, outline, toolbars, highlight) and note that `@storybook/addon-essentials` is frozen for good; `addon-a11y`, `addon-docs`, `addon-vitest`, and `addon-themes` remain real separate installs. Run the import migrations mechanically (`@storybook/test` → `storybook/test`, etc.) and delete the two packages that were removed outright rather than renamed. Sequence 9.0's real breaking surface (Node/TS/package-manager floors, ESM-only `main.ts`, explicit import extensions, raised framework floors) before 10.0's narrower one (ESM-only end to end, `tsconfig` `moduleResolution`, resolved addon/builder paths) — and flag rather than assert the exact 10.x Node floor, since official sources disagree. Decide Angular's package question (`@storybook/angular` vs. `angular-vite`) based on the project's actual Angular version, not habit. Then, separately, hunt convention drift — duplicated wrappers, competing mock strategies, decorator-dependent stories, stale titles, dead stories, mixed typing idioms — because no upgrade tool will find that for you. Stage every stage as its own green commit, and write down what you deleted and why for whoever inherits this from you next.
