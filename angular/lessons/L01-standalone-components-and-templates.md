# L01 — Standalone Components and the Template Language

> Read and write any modern Angular component file: standalone by default, the @Component decorator's load-bearing parts, and the v17 control flow blocks.

**Tier:** Beginner  ·  **Lesson handle:** Open any `.ts` file with an `@Component` decorator and correctly explain what every field does, then write a template using `@if`, `@for`, and `@switch` instead of the old structural directives.

---

## Intuition

Picture a component file as a shipping manifest for a single crate. The crate itself — the actual HTML that ends up on the page — is the template. But a crate that just shows up at a warehouse with no manifest is useless: nobody knows what's inside, what tools you need to open it, or what other crates it depends on. The `@Component` decorator is that manifest. It sits directly above the class and declares, in one place, everything the framework needs to know before it will even attempt to render this piece of UI: what custom tag name in the DOM should trigger it (`selector`), what other pieces of vocabulary the template inside is allowed to use (`imports`), what the actual markup looks like (`template` or a linked file), and how it should look (`styles`).

Here's the part that trips people up coming from a mental model of "just import stuff at the top of the file and use it anywhere." In most JavaScript-flavored frameworks, if you `import` a component into a file, you can drop it into JSX or a template and it just works — the import statement itself is the permission slip. Angular's template is not plain HTML that gets interpreted loosely at runtime. It is *compiled* — turned into a set of highly optimized instructions ahead of time, the same way a script gets compiled before a play is performed. And a compiler needs to resolve every tag and attribute in that template to something real *before* the show starts. A regular TypeScript `import` at the top of the file tells the *TypeScript compiler* that a symbol exists so you can reference it in code — it says nothing to the *Angular template compiler* about what's allowed to appear inside `<div>...</div>`. The `imports` array inside `@Component` is a second, separate permission slip, written specifically for the template compiler. Forget it, and the template compiler doesn't error at you — it just doesn't recognize the tag or the structural block, and silently renders nothing in that slot. No crash. No red squiggle in some setups. Just an empty hole where your date picker or your `@if` block should have been.

Now, a second piece of intuition, this one about *when* you write the word "standalone" at all. Imagine a city that spent decades organizing every business into chartered guilds — you couldn't open a bakery without first being registered under the Bakers' Guild, and the Bakers' Guild itself had to be registered with the city. That guild system is the NgModule world: every component had to be declared inside an `@NgModule`, and modules had to import each other to share components. Then the city passed a reform: starting from a certain year, any new business is independent by default — no guild required unless you explicitly ask to join one. That's what happened in Angular starting with version 19.0.0. Standalone became the default posture for every component, directive, and pipe. You don't write `standalone: true` anymore — that would be like a new bakery hanging a sign that says "NOT part of a guild," when *not* being in a guild is now simply the assumed condition. The only time the word "standalone" shows up in a component's metadata today is when a component is old-guild — still living inside an `@NgModule` — in which case it explicitly writes `standalone: false` to say "no, I actually am chartered under a guild, don't treat me as independent." Seeing `standalone: false` in a file is your signal: this is legacy-shaped code, written for (or migrated from) the NgModule era.

---

## What's actually happening

### The `@Component` decorator, field by field

A minimal, real, standalone-by-default component looks like this:

```typescript
import { Component } from '@angular/core';
import { UserBadgeComponent } from './user-badge.component';

@Component({
  selector: 'app-profile-card',
  imports: [UserBadgeComponent],
  templateUrl: './profile-card.component.html',
  styleUrl: './profile-card.component.css',
})
export class ProfileCardComponent {
  name = 'Ada';
}
```

Walking through each field:

**`selector`** — the custom HTML tag name that, when it appears anywhere in a parent's template, tells Angular "instantiate this component here." `'app-profile-card'` means somewhere else in the app, a template can write `<app-profile-card></app-profile-card>` and this class takes over that spot in the DOM. Selectors can also target attributes or classes, but the tag-name form is what you'll see constantly. Think of the selector as the component's public name tag — it's the only thing the outside world needs to know to summon it.

**`imports`** — the array of every other standalone component, directive, or pipe that this component's *template* is allowed to reference. This is not optional bookkeeping; it is the actual dependency list the template compiler consults. If `UserBadgeComponent` weren't in this array, writing `<app-user-badge></app-user-badge>` inside `profile-card.component.html` would resolve to nothing — Angular would treat it as an unknown element and render an empty gap, not throw a compile error you'd immediately notice. The same is true for built-in directives you might reach for out of muscle memory — a template that uses the legacy structural directives needs `CommonModule` (or the individual directive) present in `imports`, and a template that uses a custom pipe needs that pipe class present too. This is why `imports` is described as load-bearing: remove one entry, and a specific, silent hole opens up in the rendered output. It's the single most common "why isn't anything happening" bug for anyone new to standalone components.

**`template`** (inline) or **`templateUrl`** (linked file) — the actual markup. Inline `template` is a backtick string right inside the decorator, handy for tiny components. `templateUrl` points at a separate `.html` file, which is the more common choice once a template grows past a few lines, because your editor gets full HTML tooling (formatting, syntax highlighting) that a giant template literal usually doesn't.

**`styles`** (inline array/string) or **`styleUrl`** (single file) / **`styleUrls`** (multiple files) — CSS scoped to this component. By default, Angular applies view encapsulation, meaning the selectors you write in this stylesheet won't leak out and accidentally restyle some unrelated component elsewhere in the app, and outside stylesheets won't leak in either. Each component effectively gets its own bubble.

There are other fields you'll meet in later lessons — `changeDetection`, `providers`, `host` — but selector, imports, template, and styles are the four that define "what is this thing, what can it use, what does it look like."

### Why `imports` being wrong fails silently

It's worth sitting with this failure mode a little longer, because it is genuinely unlike most errors you're used to. In a typical statically-typed language, referencing an undefined symbol is a compile error — the build refuses to proceed. Angular's template compiler treats an unrecognized custom element differently: an element tag that isn't a known HTML element and isn't resolvable through `imports` is, from the compiler's point of view, ambiguous. It might be a genuinely unknown custom element (which some configurations allow deliberately, for interop with non-Angular web components), so by default the compiler doesn't hard-fail the build over it in every configuration — the practical result most people hit is: the tag is emitted as an inert, unstyled DOM element (or, for a structural block that failed to resolve for other reasons, nothing renders at all), no console scream, no obvious signal. You look at the page, the section is just missing, and you spend ten minutes checking your data before you think to check the `imports` array. The fix, once you know to look, is always the same: open the component that owns the template, find the `imports` array, confirm the thing you're using is actually listed there.

### Interpolation and bindings

Once a template can see what it's allowed to see, the next layer is getting data into and out of the DOM.

**Interpolation** — double curly braces — drops a computed value into text content:

```html
<h2>{{ name }}</h2>
<p>{{ 2 + 2 }} apples</p>
```

Anything between `{{` and `}}` is a template expression evaluated against the component instance. It's read-only from the template's side — you're displaying a value, not setting one.

**Property binding** — square brackets — sets a DOM property (or an `@Input` on a child component) from the component:

```html
<img [src]="avatarUrl" [alt]="name">
<app-user-badge [user]="currentUser"></app-user-badge>
```

The distinction that matters here: `[src]="avatarUrl"` sets the *property* `src`, not the *attribute* `src`. For most practical purposes that distinction stays invisible, but it's why property binding can pass entire objects, arrays, or component instances — not just strings — where a plain HTML attribute could only ever hold text.

**Event binding** — parentheses — wires a DOM event (or a custom `@Output`) to a method call:

```html
<button (click)="save()">Save</button>
<app-user-badge (selected)="onUserSelected($event)"></app-user-badge>
```

`$event` is the payload of whatever fired — the native DOM event object for a native element, or whatever value the child component emitted for a custom output.

The shape is consistent everywhere in Angular templates: `{{ }}` for reading a value into text, `[ ]` for pushing a value into the DOM, `( )` for pulling an event out of the DOM. Once that pattern is internalized, most templates read themselves.

### Built-in control flow: `@if`, `@else`, `@for`, `@empty`, `@switch`

Since Angular 17, conditional and repeated rendering has a dedicated block syntax that lives directly in the template, rather than being expressed as an attribute on an element.

**`@if` / `@else`**

```html
@if (user.isLoggedIn) {
  <p>Welcome back, {{ user.name }}.</p>
} @else if (user.isGuest) {
  <p>Browsing as a guest.</p>
} @else {
  <p>Please sign in.</p>
}
```

This reads top to bottom exactly like a chain of `if`/`else if`/`else` in ordinary code, because that's exactly what it is — no wrapping `<ng-container>`, no separate `*ngIf`/`else` template reference juggling.

**`@for` and the mandatory `track` expression**

```html
@for (item of items; track item.id) {
  <li>{{ item.name }}</li>
} @empty {
  <li>No items yet.</li>
}
```

`@for` **requires** a `track` expression — the template will not compile without one. This is not a style preference; it's enforced. The `track` expression tells Angular how to recognize "this is the same logical row as last time" across re-renders, even if its position in the array shifted. `track item.id` says: match rows by their stable identifier. When the underlying array changes — an item is added, removed, or reordered — Angular diffs the new list against the old one *by that identity*, and only creates, destroys, or moves the DOM nodes that actually need it. A row whose identity survives keeps its DOM element, its component instance, its internal state (scroll position, focus, an open dropdown, an in-progress CSS transition) — all of it stays alive and simply gets moved or updated in place.

Track by something that isn't a stable identity — the classic mistake being `track $index` — and you lose that. Position-based tracking means Angular's diff sees "row 3 now holds different data" instead of "row 3's item moved to position 5." If your rows are more than plain text — an image that's mid-load, an input the user is actively typing into, a component with local state — tracking by index makes Angular treat every shifted row as a brand-new one: it tears down and rebuilds DOM nodes it didn't need to, discarding whatever state they were holding. `@empty` is the block rendered when the iterable is empty — no separate conditional needed to handle the zero-items case.

**`@switch`**

```html
@switch (status) {
  @case ('loading') {
    <spinner />
  }
  @case ('error') {
    <p>Something went wrong.</p>
  }
  @default {
    <p>{{ status }}</p>
  }
}
```

Straightforward multi-branch matching on a single expression, with `@default` as the fallback.

### The deprecation of `*ngIf`, `*ngFor`, and `NgSwitch` — stated plainly

`NgIf`, `NgFor` / `NgForOf`, and `NgSwitch` are officially marked deprecated in the Angular API reference. The documentation carries a verbatim notice on each of them: *"Use the `@if` block instead"* (and correspondingly `@for`, `@switch`), with the phrase *"Intent to remove in a future major release."* That phrasing is precise and worth reading carefully — it is a stated intent, not a scheduled removal. No version number has been announced for when these directives will actually be removed from the framework, and this guide will not name one, because doing so would be a fabrication. What can be said with confidence: for new code, reach for the block syntax. If you're reading or maintaining code that uses `*ngIf="condition"`, `*ngFor="let x of items"`, or `[ngSwitch]`, recognize it as legacy-shaped — it still works, it is not broken, but it is not where new template code should be written, and a template using it needs `CommonModule` (or the specific directive) present in `imports` for those directives to resolve at all — one more place the `imports` array quietly gates what a template can do.

---

## The workflow (copy this)

1. **Write the class first, decorator second.** Sketch what the component needs to hold — inputs, state, methods — before worrying about markup.
2. **Fill in `selector`.** Pick a name that's specific enough not to collide with anything else in the app; a common convention is a short prefix (`app-`, or a feature prefix) followed by a descriptive name.
3. **Decide `template` vs `templateUrl`.** A handful of lines: inline is fine. Anything substantial: a linked file, for editor tooling.
4. **Write the template using the control flow blocks** — `@if`/`@else`, `@for` with `track`, `@switch` — not the legacy structural directives, unless you're deliberately matching the style of surrounding legacy code.
5. **Before saving, walk the `imports` array against every custom tag in the template.** For each non-native element or block your template references, confirm it's listed. This is the step people skip and then lose ten minutes to later.
6. **Wire data in with `[property]` bindings, data out with `(event)` bindings**, and use `{{ }}` only for text content, never for setting a DOM property or attribute.
7. **Run it. If a section renders empty with no console error, the first suspect is `imports`, not your data.**

---

## Produce the artifact

Build a small standalone component that exercises every piece of this lesson: a parent component rendering a list of items with a loading state, an empty state, and a status badge per item.

```typescript
// item-list.component.ts
import { Component } from '@angular/core';
import { StatusBadgeComponent } from './status-badge.component';

interface Item {
  id: number;
  name: string;
  status: 'active' | 'archived';
}

@Component({
  selector: 'app-item-list',
  imports: [StatusBadgeComponent],
  templateUrl: './item-list.component.html',
})
export class ItemListComponent {
  loading = false;
  items: Item[] = [
    { id: 1, name: 'Draft proposal', status: 'active' },
    { id: 2, name: 'Old ticket', status: 'archived' },
  ];
}
```

```html
<!-- item-list.component.html -->
@if (loading) {
  <p>Loading…</p>
} @else {
  @for (item of items; track item.id) {
    <div class="row">
      <span>{{ item.name }}</span>
      <app-status-badge [status]="item.status" />
    </div>
  } @empty {
    <p>No items yet.</p>
  }
}
```

Verify it by breaking it on purpose, in order:

1. **Remove `StatusBadgeComponent` from `imports`** and reload. Confirm the badge slot goes silently empty while everything else keeps rendering — this is the exact failure mode described above, reproduced on your own screen so you recognize it instantly next time.
2. **Restore the import**, confirm the badge comes back.
3. **Set `loading = true`**, confirm the `@if` branch shows the loading text and the list disappears.
4. **Set `items = []`** with `loading` false, confirm `@empty` fires.
5. **Change `track item.id` to `track $index`**, then reorder the `items` array (swap the two entries) without changing their identities. If your `StatusBadgeComponent` holds any local state (even something as simple as a `console.log` in its constructor), watch it re-construct on reorder with index-tracking versus stay alive with id-tracking.

If all five checks behave as described, you've internalized both the `imports` contract and the `track` contract.

---

## Pitfalls

**1. Forgetting an entry in `imports` and getting a silent gap instead of an error.**
This is the headline pitfall of this whole lesson. A custom element or a pipe used in the template but missing from `imports` does not reliably fail loud.
*Fix:* Make it a reflex — every time you add a new tag to a template, immediately go add its component to `imports` in the same edit. Don't treat it as a separate step you'll "get to."

**2. Writing `standalone: true` out of habit, or being confused by its absence.**
Since v19.0.0, standalone is the default — `standalone: true` is simply not written anymore. If you see `standalone: true` explicitly in newer code, it's redundant, not wrong. If you see `standalone: false`, that's the real signal: this component is declared inside an `@NgModule` and is intentionally not treated as independent.
*Fix:* Read the *absence* of the `standalone` field as "standalone, obviously." Read `standalone: false` as "this one is different, go look for the `@NgModule` that declares it."

**3. Using `*ngIf` / `*ngFor` in new code out of muscle memory.**
They still work, and they are not broken — but they are deprecated in the API reference, carry an "intent to remove" notice, and every tutorial and template you write from here forward should default to `@if`/`@for`/`@switch`.
*Fix:* If your editor autocompletes `*ngIf`, delete it and reach for `@if` instead. Reserve the structural directives for reading/maintaining older code.

**4. Writing `@for` without a `track` expression, or copy-pasting `track $index` without thinking about it.**
The block won't even compile without some `track` expression, so you can't skip it entirely — but a lazy `track $index` compiles fine while quietly discarding the entire benefit: on a reorder, insert, or delete in the middle of the list, index-tracking treats every shifted row as new data for an existing (or a fresh) DOM node, tearing down and rebuilding state that had no reason to die.
*Fix:* Track by a stable, unique identity — usually an `id` field from your data. Reach for `track $index` only when you're certain the list is never reordered, filtered, or spliced, and you understand you're giving up state-preservation across renders if it ever is.

**5. Assuming `[property]="value"` and `{{ value }}` are interchangeable.**
Interpolation only ever produces text content. Trying to interpolate a whole object into an attribute position, or forgetting brackets and passing a literal string where a bound expression was intended, are both common early mistakes.
*Fix:* Ask "am I displaying text, or setting a property/attribute?" Text → `{{ }}`. Anything else, including strings you want evaluated as an expression rather than taken literally → `[ ]`.

**6. Expecting `@NgModule` code to be an error or a sign of a broken/outdated project.**
`@NgModule` is not marked deprecated in the API reference and remains officially supported with its own guide. Plenty of real, current codebases still use it, particularly larger applications that haven't fully migrated.
*Fix:* Treat NgModule-based code you encounter as legacy-shaped, not broken. No official removal timeline has been announced for NgModules — don't repeat a claim you may see elsewhere that they're "deprecated" or scheduled for removal in some specific version; the source of truth doesn't say that.

---

## Terms used

- **`@Component` decorator** — metadata attached directly above a component class that declares its selector, template, styles, and (for standalone components) its template's dependency list.
- **`selector`** — the custom HTML tag (or attribute/class) name a parent template uses to instantiate this component.
- **`imports`** (component metadata) — the list of standalone components, directives, and pipes that this component's own template is permitted to reference. Distinct from a TypeScript `import` statement, which only makes a symbol available to the `.ts` file's code, not to the template compiler.
- **`template` / `templateUrl`** — the component's markup, either inline or in a linked `.html` file.
- **`styles` / `styleUrl` / `styleUrls`** — CSS scoped to the component via view encapsulation.
- **Standalone component/directive/pipe** — one that does not require an enclosing `@NgModule`; the default posture for everything since Angular 19.0.0.
- **`standalone: false`** — explicit metadata marking a component/directive/pipe as belonging to the older `@NgModule`-based declaration style.
- **`@NgModule`** — the pre-v19-default way of grouping declarations, imports, and providers. Still supported and documented; not marked deprecated.
- **Interpolation** — `{{ expression }}` syntax that renders a computed value as text content.
- **Property binding** — `[property]="expression"` syntax that sets a DOM property (or a child component's input) from the component class.
- **Event binding** — `(event)="handler($event)"` syntax that calls a method in response to a DOM event or a component output.
- **`@if` / `@else` / `@else if`** — the built-in conditional-rendering control flow block, introduced in v17.
- **`@for` / `track` / `@empty`** — the built-in loop control flow block. `track` is a required expression identifying row identity across re-renders; `@empty` renders when the iterable has no items.
- **`@switch` / `@case` / `@default`** — the built-in multi-branch control flow block.
- **`*ngIf`, `*ngFor` / `NgForOf`, `NgSwitch`** — the legacy structural directives. Officially deprecated in the API reference with an "intent to remove in a future major release" notice and no announced removal version.
- **View encapsulation** — Angular's default mechanism for scoping a component's CSS so it doesn't leak in or out of other components.

---

## Going deeper

- **Read one component file end to end and narrate it out loud** — selector, then every entry in `imports` cross-checked against every tag used in the template, then the bindings, then the control flow. Do this for a real file in any Angular project you can find, not just a toy example.

- **Deliberately break the `imports` array on a real project** and observe exactly how the failure presents in your tooling — some editors and dev servers surface a warning, others don't. Knowing what it looks like in your specific setup will save you real debugging time later.

- **Convert a small block of `*ngIf`/`*ngFor` template code into `@if`/`@for`** by hand, including choosing a sensible `track` expression, to build the translation reflex.

- **v22 added several template-syntax capabilities worth knowing about even before you use them regularly**: comments can now appear inside element definitions; spread and rest syntax work inside object literals, array literals, and calls in templates; arrow functions with implicit returns are usable in template expressions; `instanceof` is available as a template operator; `@switch` supports multiple `@case` values falling through to the same block; and an exhaustiveness check exists via `@default never` (or a `never(<expr>)` form) for `@switch` blocks that are meant to cover every possible case. Also as of v22, the optional-chaining operator `?.` in templates follows standard JavaScript semantics, with a `$null()` wrapper available for code that needs the older, non-standard legacy behavior. These are recent additions — encountering them in unfamiliar code is a good moment to look up the current behavior rather than assume.

- **Build the same small "list with loading/empty states" component twice** — once with `@if`/`@for`, once with `*ngIf`/`*ngFor` and `CommonModule` — to feel concretely why the block syntax is now the recommended default: no extra module import, no `<ng-template>`/`<ng-container>` juggling for the else-branch, and a `track` expression the compiler forces you to think about.

---

## Diagrams

**How a template compiles — and what happens when a tag isn't in `imports`.**

```mermaid
flowchart TD
    A["Source template (.html)"] --> B["Template compiler scans tags & blocks"]
    B --> C{"Tag/pipe found in<br/>this component's imports?"}
    C -->|"Yes"| D["Resolve to the real component/directive/pipe"]
    D --> E["Emit update instructions"]
    E --> F["DOM nodes created/updated"]
    C -->|"No"| G["Not resolved to anything real"]
    G --> H["Silent no-render: empty slot, no thrown error"]
```

**Choosing @if vs @for vs @switch vs @defer.**

```mermaid
flowchart TD
    Start{"What does this template<br/>need to do?"}
    Start -->|"Show/hide one section<br/>based on a condition"| IfQ{"Two or three<br/>mutually exclusive branches?"}
    IfQ -->|"Yes"| IfBlock["Use @if / @else if / @else"]
    IfQ -->|"Many discrete values<br/>of one expression"| SwitchBlock["Use @switch / @case / @default"]
    Start -->|"Repeat markup once<br/>per item in a collection"| ForBlock["Use @for (x of items; track x.id)<br/>with @empty for the zero-items case"]
    Start -->|"Defer loading a chunk<br/>of the template until later<br/>(idle, viewport, interaction)"| DeferBlock["Use @defer"]
    Start -->|"Maintaining/reading<br/>pre-existing legacy code"| Legacy["*ngIf / *ngFor / NgSwitch<br/>(deprecated, legacy-only,<br/>no removal version announced)"]
```

**A `@for` row's lifecycle across a re-render: good track expression vs index-like track.**

```mermaid
stateDiagram-v2
    [*] --> Rendered: "initial @for pass creates row"

    state "track item.id" as GoodTrack {
        Rendered --> Rendered: "list reorders,<br/>same id survives<br/>-> DOM node moved, state kept"
        Rendered --> Updated: "item's fields change,<br/>same id -> node updated in place"
    }

    state "track $index" as IndexTrack {
        Rendered2: Rendered
        Rendered2 --> Destroyed: "list reorders,<br/>index now holds<br/>different data"
        Destroyed --> Recreated: "new node created<br/>for this index"
        Recreated --> [*]: "local state<br/>(focus, scroll, input) lost"
    }
```

---

You now know how to read the manifest on any modern Angular component — what its `@Component` decorator promises, why `imports` is the quiet gatekeeper of every custom tag in its template, and how to write conditional and repeated markup with the current block syntax instead of the deprecated structural directives. Every lesson from here forward assumes you can look at a `.ts`/`.html` pair and immediately see what's wired to what.

The next rung takes the static template you just built and asks: how does data actually get *into* this component from its parent, and how does it get information back *out*? That's **L02 — Component API: Signal Inputs, Outputs, and Projection** — the mechanics of `input()`, `output()`, and content projection that turn an isolated component into one that composes with the rest of your app.
