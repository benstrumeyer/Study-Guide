# Component API: Signal Inputs, Outputs, and Projection

> Design a component's public surface with input(), input.required(), output(), model(), viewChild() and content projection — and read the older decorator dialect too.

**Tier:** Beginner
**Lesson handle:** L02-component-api-inputs-outputs-projection

## Intuition

Think of a component the way you'd think of a vending machine. It has a front panel with clearly labeled slots: a coin slot (things you put in), a dispensing tray (things it hands back out), and maybe a glass window where you can see what's stocked inside (a place other things get displayed through it). Nobody opens the machine and rewires it to get a soda. They interact with the panel.

A component's "public surface" is that panel. In modern Angular, the panel is built out of a small vocabulary: `input()` for things a parent hands in, `output()` for events a component announces outward, `model()` for a value that flows both ways like a shared dial two people can turn, `viewChild()` for reaching into your own template to grab a handle on something you rendered, and content projection (`<ng-content>`) for a window that lets the parent's own markup show through the middle of yours.

The single biggest beginner trap in this lesson is one habit from plain JavaScript that doesn't transfer: with the modern API, an input is not a plain property anymore, it is a signal — a small reactive container. You don't read `this.title`, you call it: `this.title()`. Forget the parentheses and you don't get an error that screams at you; you get the signal *function itself* treated as a value, which prints as `[Function]` or silently breaks a comparison or an `*ngIf`-style condition. It's the equivalent of trying to drink from the vending machine's coin slot because it's shaped like a cup. It looks plausible. It is not what it looks like.

## What's actually happening

### `input()` and `input.required()` — the coin slot

A component declares an input like this:

```ts
title = input('Untitled');           // optional, has a default
count = input.required<number>();    // required, no default — caller must provide it
```

Both `title` and `count` are not values — they are *signals*. A signal is a reactive box: calling it with `()` reads the current value and, crucially, tells anything reading it (a template expression, a `computed()`, an `effect()`) to re-run automatically when the box's contents change. So in the template you write `{{ title() }}`, and in TypeScript code inside the class you write `this.title()`. Every single read needs the parentheses. There is no such thing as reading a signal input "by property access" — that idiom belongs to the older decorator dialect covered below, and mixing the two mental models on the same property is exactly how confusion starts (more on that in Pitfalls).

The difference between `input()` and `input.required()` is not just "has a default vs. doesn't." It's contract strength. `input.required<T>()` tells Angular's template type-checker that any parent using this component *must* bind that input, or the parent's template fails to compile. `input()` with a default is opt-in: the parent can ignore it entirely and the component falls back gracefully. Choosing between them is a design decision about what your component can't function without versus what it merely accepts customization on.

### `output()` — the dispensing tray

Where an input flows data *into* a component, an `output()` flows an event *out* of it:

```ts
selected = output<string>();
```

The component calls `this.selected.emit('some-id')` when something noteworthy happens — a click, a validation pass, a timer firing. The parent listens with the familiar template event-binding syntax, `(selected)="onSelected($event)"`. Conceptually this replaces the older `EventEmitter`-based `@Output()` you'll see in the decorator section below. The mental model is the same either way — a component doesn't reach up and call a method on its parent directly, it announces "this happened" and lets whoever's listening decide what to do about it — but `output()` is the modern spelling of that announcement, expressed as a function call rather than a decorated class field.

Note the asymmetry with inputs: an output is not itself a signal you read. You don't do `this.selected()`. You call `.emit(value)` on it. Inputs are things you *read*; outputs are things you *fire*.

### `model()` — the shared dial

Some data doesn't cleanly belong to "parent owns it, child just displays it" or "child owns it, parent just reacts to it." A volume slider, a toggle, a text field inside a custom wrapper component — these are genuinely shared: the parent can set the value, and the child can change it, and both sides need to see the same current truth. That's what `model()` is for:

```ts
value = model(0);
```

A `model()` input reads like a signal (`this.value()`) but also gives you a way to write to it (`this.value.set(newValue)`), and writing to it from inside the component automatically notifies the parent through Angular's two-way binding syntax, `[(value)]="parentValue"`. Under the hood this is sugar over "a normal input, plus a matching output that fires when the value changes" — but you don't have to wire that pairing by hand. This is Angular's modern answer to what older Angular did with the `[(ngModel)]`-style banana-in-a-box convention, generalized so any component can offer that same two-way ergonomic on any property it chooses to expose that way, not just form controls.

The design question `model()` answers is: "does the child ever need to change this value on its own initiative, in a way the parent should hear about?" If yes, that's a `model()`. If the child only ever displays what it's given and never mutates it, that's a plain `input()`, and if the child only ever announces things happening without owning shared state, that's an `output()`.

### `viewChild()` — reaching into your own template

Sometimes a component needs a handle on something *it itself* rendered — a canvas element it needs to draw on, a child component instance whose method it wants to call directly, a video element it needs to `.play()`. That's not data flowing from a parent; it's the component reaching into its own template after Angular has built it:

```ts
canvas = viewChild<ElementRef<HTMLCanvasElement>>('myCanvas');
```

paired with a template reference variable, `<canvas #myCanvas></canvas>`. Like inputs, `viewChild()` returns a signal, so you read it with `this.canvas()`. Its value starts out `undefined` before the view has been created and becomes populated once Angular has rendered the template, which is part of why it's a signal rather than a plain property — reading it reactively lets code correctly notice the moment it becomes available instead of racing against Angular's render timing.

### Content projection — the glass window

Everything above is about primitive values and event announcements crossing the component boundary. Content projection is different: it lets the *parent's own markup* — arbitrary HTML, other components, whatever the parent writes between the opening and closing tags of yours — show up rendered inside your template, as if it were a window rather than a mail slot. This is Angular's answer to the "wrap arbitrary children" pattern you'd recognize from other component models as a `children` prop: a card component that doesn't know or care what's inside it, a modal shell that just provides the frame and lets the caller supply the content.

The basic form is a single unnamed slot:

```html
<!-- card.component.html -->
<div class="card">
  <ng-content></ng-content>
</div>
```

```html
<!-- usage -->
<app-card>
  <p>Whatever the parent puts here lands inside the card.</p>
</app-card>
```

Real components usually need more than one hole to plug things into — a header area, a body, a footer — and content projection supports that with *named slots*, selected by CSS selector:

```html
<!-- card.component.html -->
<div class="card">
  <div class="card-header"><ng-content select="[card-header]"></ng-content></div>
  <div class="card-body"><ng-content></ng-content></div>
</div>
```

```html
<!-- usage -->
<app-card>
  <h2 card-header>Title</h2>
  <p>Body content goes to the unnamed, catch-all slot.</p>
</app-card>
```

Angular looks at each top-level element the parent puts inside `<app-card>`, checks it against each `<ng-content select="...">`'s selector, and routes it to the matching slot. Anything left over falls into the plain `<ng-content>` with no `select` attribute, which acts as the catch-all. This is a structural decision, made once when you design the component's template, not something a signal or a function call configures — it lives entirely in HTML.

### Host bindings — the alternative to reaching outside yourself

There's a temptation, especially coming from imperative DOM habits, to grab the component's own host element and start setting classes or attributes on it by hand — something like reaching for `ElementRef` and calling `.nativeElement.classList.add(...)`. Angular provides a declarative alternative for exactly this case: host bindings let a component declare, as part of its own metadata, that a class, attribute, or style on its *own host element* (the tag the component is placed on in the parent's template, like `<app-card>` itself) should track a property or respond to an event on the component:

```ts
@Component({
  selector: 'app-card',
  host: {
    '[class.expanded]': 'isExpanded()',
    '[attr.aria-expanded]': 'isExpanded()',
  },
})
export class CardComponent {
  isExpanded = signal(false);
}
```

The point is the same discipline as everything else in this lesson: prefer telling Angular what should be true declaratively, and let the framework keep the DOM in sync, rather than writing to the DOM by hand and hoping you remembered every place that needs updating.

### Lifecycle hooks that still matter

Component classes can still implement the interfaces you're likely used to seeing — most importantly `ngOnInit` for one-time setup once inputs have their initial values, and `ngOnDestroy` for cleanup when a component is torn down (unsubscribing from things that don't clean up after themselves, clearing timers). These are not replaced by signals; a signal-shaped input doesn't need an `ngOnChanges`-style hook to notice when its value changes, because anything reading the signal already reacts automatically — that's the whole point of it being a signal. But "when does this component get created" and "when does this component go away" are still real moments in an object's life that signals don't answer for you, so those two hooks remain the ones worth knowing well even once most of a component's internal state is signal-shaped.

## The workflow (copy this)

1. **Decide what direction each piece of data moves**, before writing any code. Ask: does the parent hand this in and the child only reads it? → `input()` or `input.required()`. Does the child announce something happened, with no shared ongoing value? → `output()`. Does the value need to be readable by the child *and* writable by the child in a way the parent should observe? → `model()`. Does the component need a handle on something inside its own template? → `viewChild()`. Does the parent need to inject its own arbitrary markup into the middle of this component's layout? → content projection.
2. **Write the input/output/model declarations as class fields** at the top of the component class, giving each an explicit type parameter when the value isn't obviously inferred from a default (`input.required<number>()`, `output<string>()`).
3. **Read every signal-based property with parentheses**, everywhere — template interpolation, `*ngIf`/`@if` conditions, method bodies. Make this a reflex before writing the rest of the logic.
4. **Wire the template**: bind inputs with square brackets (`[title]="parentValue"`), listen to outputs with parens (`(selected)="onSelected($event)"`), and bind a model both ways at once with the banana-in-a-box syntax (`[(value)]="parentValue"`).
5. **Add content projection slots** in the child's template if the component needs to accept caller-supplied markup, using a bare `<ng-content>` for a single catch-all slot or `<ng-content select="...">` for multiple named regions.
6. **Reach for host bindings**, not manual DOM writes on `ElementRef`, when the component needs to affect its own host element's classes, attributes, or styles based on internal state.
7. **Only add `ngOnInit`/`ngOnDestroy`** if there's genuine one-time setup or teardown to do — don't reach for lifecycle hooks to react to a signal changing; that's what reading the signal in a template or a `computed()` already does for you.

## Produce the artifact

A small `DataPanel` component that exercises every piece of the surface at once — a required input, an optional input, a model, an output, and a named content slot:

```ts
import { Component, input, output, model, viewChild, ElementRef } from '@angular/core';

@Component({
  selector: 'app-data-panel',
  template: `
    <section class="panel" [class.expanded]="expanded()">
      <header>
        <ng-content select="[panel-title]"></ng-content>
      </header>

      <p>{{ label() }}: {{ value() }}</p>

      <input
        #valueInput
        type="number"
        [value]="value()"
        (input)="onInput($event)"
      />

      <button (click)="refresh.emit()">Refresh</button>

      <ng-content></ng-content>
    </section>
  `,
  host: {
    '[class.expanded]': 'expanded()',
  },
})
export class DataPanelComponent {
  // Required — caller must bind this or the template fails to compile.
  label = input.required<string>();

  // Optional — falls back to a default if the caller doesn't bind it.
  expanded = input(false);

  // Two-way — child can change it, parent observes via [(value)].
  value = model(0);

  // Fire-and-forget announcement, no shared state.
  refresh = output<void>();

  // Handle on the number input rendered in this component's own template.
  valueInput = viewChild<ElementRef<HTMLInputElement>>('valueInput');

  onInput(event: Event) {
    const next = Number((event.target as HTMLInputElement).value);
    this.value.set(next);
  }
}
```

Used from a parent:

```html
<app-data-panel [label]="'Signal count'" [(value)]="count" (refresh)="reload()">
  <span panel-title>Live Metrics</span>
  <p>Extra projected content in the catch-all slot.</p>
</app-data-panel>
```

Walk through why each declaration is what it is: `label` is required because a panel with no label doesn't make sense — there's no reasonable default. `expanded` is optional because a panel that's collapsed by default is a perfectly fine starting state. `value` is a `model()` because typing in the input changes it from inside the component, and the parent's bound `count` needs to see that change. `refresh` is an `output()`, not a `model()`, because a button click is a momentary event with no value to carry back and forth — there's nothing to keep in sync, just a "this happened, you decide what to do" signal. The `panel-title` named slot lets the parent supply arbitrary header markup instead of the panel hardcoding a plain string title.

### The same component in the legacy decorator dialect

You'll run into this style constantly in any codebase that predates the signal-based API, so it's worth being able to read it fluently even if you write the modern form going forward:

```ts
import { Component, Input, Output, EventEmitter, ViewChild, ElementRef, HostBinding } from '@angular/core';

@Component({
  selector: 'app-data-panel',
  template: `
    <section class="panel">
      <header>
        <ng-content select="[panel-title]"></ng-content>
      </header>

      <p>{{ label }}: {{ value }}</p>

      <input
        #valueInput
        type="number"
        [value]="value"
        (input)="onInput($event)"
      />

      <button (click)="refresh.emit()">Refresh</button>

      <ng-content></ng-content>
    </section>
  `,
  standalone: false,
})
export class DataPanelComponent {
  @Input({ required: true }) label!: string;
  @Input() expanded = false;

  @Input() value = 0;
  @Output() valueChange = new EventEmitter<number>();

  @Output() refresh = new EventEmitter<void>();

  @ViewChild('valueInput') valueInput?: ElementRef<HTMLInputElement>;

  @HostBinding('class.expanded')
  get expandedClass() {
    return this.expanded;
  }

  onInput(event: Event) {
    const next = Number((event.target as HTMLInputElement).value);
    this.value = next;
    this.valueChange.emit(next);
  }
}
```

Notice the shape of the differences, because they're the shape of what trips people up:

- `label` is read as a plain property, `this.label` and `{{ label }}` — no parentheses, because it's not a signal, it's just a class field that Angular assigns to from outside.
- The two-way binding that `model()` gives you for free has to be built by hand here: a plain `@Input() value` paired with a separately-declared `@Output() valueChange` whose name is the input's name plus the literal suffix `Change`. Angular's `[(value)]` template syntax on the *parent* side recognizes that naming convention and wires the two together — but as the component author, you're the one responsible for keeping `value` and `valueChange.emit(...)` in sync by hand, in every place `value` changes.
- `@Output() refresh = new EventEmitter<void>()` is the direct ancestor of `output<void>()`. The call site, `this.refresh.emit()`, is identical in both dialects — only the declaration differs.
- `@ViewChild` returns `undefined` until the view initializes too, same as `viewChild()`, but it's a plain property, not a signal, so nothing re-runs automatically when it becomes populated — you typically read it inside `ngAfterViewInit`, a lifecycle hook that exists specifically because there was no other reliable way to know the view was ready.
- `@HostBinding` is the decorator-era equivalent of the `host: {...}` metadata object, tying a class getter to a host-element class.

### Where mixing dialects goes wrong

The rule that keeps this safe is: pick one dialect per property, and don't cross the streams on a single piece of state. The failure mode isn't usually "I wrote `@Input()` in one component and `input()` in another" — components with different authorship dates naturally differ, and that's fine, they interoperate through the same template binding syntax either way. The failure mode is reaching into a component built with `@Input() value` and trying to read it as `this.value()` because you were just working in a signal-based file and your fingers typed the parentheses out of habit — or the reverse, treating a genuine `input()` signal as a plain property and being confused why comparisons against it always evaluate against a function reference instead of the value you expected. The dialect is a property of the *declaration*, and every read of that property has to match how it was declared. When you open an unfamiliar component file, the first thing worth checking is whether its inputs are declared with `input(...)` or `@Input()`, because that answers, once, how every read of that property needs to look for the rest of the file.

## Pitfalls

- **Reading a signal input without calling it.** `this.title` is the signal itself (a function); `this.title()` is the current value. The former is truthy in a boolean check even when the "value" would have been falsy, and it prints as a function reference instead of your data. This is the single most common mistake for anyone new to the signal-based API, precisely because it fails silently rather than throwing.
- **Treating `model()` like a plain input.** If you only ever read `this.value()` and never call `this.value.set(...)` from inside the component, you didn't need a `model()` — a plain `input()` would have been simpler and clearer about intent. Reach for `model()` specifically when the child genuinely needs to write back.
- **Confusing `output()` with a signal.** You never call an output like `this.refresh()`. You call `.emit(...)` on it. It looks similar to a signal at the declaration site but behaves completely differently at the use site.
- **Forgetting a required input has no fallback.** `input.required()` isn't a suggestion — a template that instantiates the component without binding it fails to compile. That's a feature (it catches the mistake early), but it means you can't sprinkle `input.required()` on things "just in case they're needed later" without breaking every existing usage that didn't provide them.
- **Mixing decorator and signal syntax on the same property.** Illustrated above — pick the dialect the file already uses and stay consistent within that file's own components.
- **Assuming `viewChild()` is populated immediately.** It starts `undefined` and only resolves once the view has been created. Code that reads it needs to account for that, whether by checking for `undefined`, using an `effect()` that reacts once it becomes available, or (in the decorator dialect) waiting for `ngAfterViewInit`.
- **Putting projected content in the wrong slot by accident.** Content projection selectors match against the actual elements the parent writes. An element with no matching `select` attribute and no matching named slot silently falls through to the plain `<ng-content>` catch-all — which can look like content "went missing" from a named slot when really it just wasn't tagged with the attribute the selector was looking for.
- **Reaching for `ElementRef` and manual DOM writes when a host binding would do.** It works, but it bypasses the declarative model the rest of the component relies on, and it's easy to forget to update the DOM in every code path that changes the underlying state. A host binding only has to be declared once.

## Terms used

- **Signal** — a reactive container holding a value; reading it (by calling it, `mySignal()`) both returns the current value and registers that read so dependent computations re-run automatically when the value changes.
- **`input()`** — declares an optional component input as a signal, with a default value provided in the call.
- **`input.required()`** — declares a component input as a signal with no default; the template type-checker requires callers to bind it.
- **`output()`** — declares an event a component can emit outward; called with `.emit(value)`.
- **`model()`** — declares a two-way-bindable signal: readable like an input, writable from inside the component, with writes automatically surfaced to a parent using `[(...)]` syntax.
- **`viewChild()`** — a signal-returning query for a single element or component instance inside the component's own template, located via a template reference variable.
- **Content projection** — rendering markup supplied by the parent inside a child component's own template, via `<ng-content>`.
- **Named slot** — a specific `<ng-content select="...">` that only accepts parent-supplied elements matching its CSS selector; unmatched elements fall to the unnamed catch-all `<ng-content>`.
- **Host binding** — a declarative binding (via `host: {...}` metadata, or the `@HostBinding` decorator) between a component's own state and a class, attribute, or style on its own host element.
- **`@Input()` / `@Output()`** — the legacy decorator-based way of declaring plain-property inputs and `EventEmitter`-based outputs; still supported, still common in existing code, not signal-based.
- **`EventEmitter`** — the class the decorator-era `@Output()` uses to emit events; the direct ancestor of what `output()` gives you.
- **`ngOnInit` / `ngOnDestroy`** — lifecycle hooks for one-time setup once initial inputs are available, and cleanup when a component instance is destroyed; still relevant even when a component's state is otherwise signal-shaped.
- **`ngAfterViewInit`** — a lifecycle hook, mainly relevant to the decorator-era `@ViewChild`, marking the point where the component's own view (and any `@ViewChild` queries into it) is guaranteed to be initialized.

## Going deeper

```mermaid
classDiagram
    class DataPanel {
        <<Component>>
        +label: InputSignal~string~ "required"
        +expanded: InputSignal~boolean~ "optional, default false"
        +value: ModelSignal~number~ "two-way"
        +refresh: OutputEmitterRef~void~
        +valueInput: Signal~ElementRef~
        +onInput(event) void
    }
    class Parent {
        +count: number
        +reload() void
    }
    Parent --> DataPanel : "binds [label], [(value)], (refresh)"
    DataPanel --> Parent : "emits refresh, updates value"

    class ProjectedContent {
        <<parent-supplied markup>>
        +panel-title slot content
        +default slot content
    }
    Parent --> ProjectedContent : "authors"
    ProjectedContent --> DataPanel : "projected via ng-content"
```

```mermaid
sequenceDiagram
    participant Parent
    participant Template as "Parent Template<br/>[(value)]=count"
    participant Child as "DataPanel (child)"

    Parent->>Template: "set count = 5"
    Template->>Child: "bind value input, initial 5"
    Child->>Child: "render value() as 5"
    Note over Child: "user types 9 into the input"
    Child->>Child: "value.set(9)"
    Child->>Template: "emit valueChange(9) implicitly"
    Template->>Parent: "count updated to 9"
    Parent->>Parent: "reads count, sees 9"
```

```mermaid
flowchart TD
    Start["What is this piece of<br/>component API for?"] --> Q1{"Does the parent<br/>hand in a value the<br/>child only reads?"}
    Q1 -- Yes --> Q1a{"Can the component<br/>function without it?"}
    Q1a -- "No, it's essential" --> ReqInput["input.required()"]
    Q1a -- "Yes, has a sane default" --> OptInput["input()"]
    Q1 -- No --> Q2{"Does the child need<br/>to change the value,<br/>with the parent<br/>observing the change?"}
    Q2 -- Yes --> Model["model()"]
    Q2 -- No --> Q3{"Does the child just<br/>announce something<br/>happened, no shared value?"}
    Q3 -- Yes --> Output["output()"]
    Q3 -- No --> Q4{"Does the parent need to<br/>inject its own arbitrary<br/>markup into the child's layout?"}
    Q4 -- Yes --> Projection["content projection<br/>(ng-content, named slots)"]
    Q4 -- No --> Q5{"Does the component need<br/>a handle on something<br/>inside its own template?"}
    Q5 -- Yes --> ViewChild["viewChild()"]
    Q5 -- No --> Q6{"Does the component need to<br/>affect its own host element's<br/>classes/attrs/styles?"}
    Q6 -- Yes --> Host["host bindings"]
    Q6 -- No --> Rethink["Reconsider the design —<br/>this data probably belongs<br/>to internal signal state instead"]
```

Reading further beyond this lesson: L01 covers standalone components and the template language these bindings live inside, and L03 goes deeper on signals themselves — `computed()`, `effect()`, and how the reactivity underneath `input()`/`model()` actually propagates changes. If you want to see how a component's inputs interact with dependency injection rather than parent bindings, that's L04.
