# Props and Composition
> **Data flows down, structure flows in**: Pass data from parents, compose structure with children — never mutate either.

**Tier:** Beginner  ·  **Lesson handle:** Refactor the rung-1 page into a generic, reusable `Card` component that accepts a `title`, body content via `children`, and an optional `badge` prop — then render three different cards from one component definition. Nothing hardcoded; everything configurable comes through props.

---

## Intuition

Picture a rubber stamp. The stamp itself is the template — the shape, the border, the ink-pad mechanism. What you press it onto changes; the stamp does not. A React component with props works the same way. The component is the stamp; props are the ink color, the paper, the phrase you carve into it. You define the stamp once and press it as many times as you need, each time with different input, getting a different but structurally consistent output.

Now extend the analogy. Imagine the stamp has a window cut out in the middle — a hole where you can stick any extra design you want before pressing. That window is the `children` prop. The stamp's outer structure is yours to define; the interior content is the caller's business.

This is **composition**: building complex UIs by nesting well-shaped pieces, rather than by creating slightly-different copies of the same component with increasingly elaborate `type="this-flavour"` flags. The word matters. React's own documentation calls it out: prefer composition over configuration. A component that accepts `children` and a few targeted props is almost always more useful than one that accepts a `variant` string and a long list of internal flags.

One more thing to anchor before the mechanics: data in React flows in one direction — from parent to child, always. A parent decides what a child sees. The child cannot push data back up through props. It cannot change its own props. It receives them, uses them to build its description of the UI, and that is the end of its role. This is not a limitation; it is the feature. One-way flow is what makes React apps easy to reason about. When you see a bug, you trace *up* the tree to find who owns the data. There is no ambient mutation to hunt for.

```mermaid
flowchart TD
    A["Parent component<br/>(owns the data)"] -->|"props flow down"| B["Child component"]
    B -.->|"❌ no direct write-back"| A
```

*Props travel one way; a child that wants to affect its parent must be handed a callback instead of writing back.*

---

## What's actually happening

### Props are a plain JavaScript object

When React calls your component function, it passes a single argument: an object whose keys are the attribute names you wrote in JSX. Given this JSX at the call site:

```jsx
<Card title="Hello" badge="New" />
```

React constructs `{ title: "Hello", badge: "New" }` and passes it to `Card`. Inside `Card`, you can receive it as:

```jsx
function Card(props) {
  return <h2>{props.title}</h2>;
}
```

Or, far more commonly, destructure it immediately in the parameter list:

```jsx
function Card({ title, badge }) {
  return <h2>{title}</h2>;
}
```

Destructuring is not React magic — it is plain ES2015 JavaScript. React does not care which form you use. Destructuring wins in practice because it makes the component's "interface" visible at a glance: every name in the destructure list is something this component expects the caller to provide.

```mermaid
sequenceDiagram
    participant J as JSX call site
    participant R as React
    participant C as Card component
    J->>R: Card element with title=Hello, badge=New
    R->>R: build the props object
    R->>C: call Card with that object
    C->>C: destructure title and badge
```

*React does the object-building; destructuring in the parameter list just names what you expect to find inside it.*

### Default values live in the destructure

You can give any prop a default value using JavaScript's own default parameter syntax:

```jsx
function Card({ title, badge = null, variant = "default" }) { ... }
```

If the caller does not supply `badge`, it will be `null`. If they supply `badge={undefined}`, it will also be `null` — default values apply for both missing and explicitly-`undefined` props. If they supply `badge={false}` or `badge=""`, the default does *not* apply; those are real values.

> **React 19 note:** The old `Component.defaultProps` static property is deprecated in React 19 and has been removed in the newer documentation as a recommended pattern. Use ES6 default parameters in your destructure instead. Check the [official docs](https://react.dev/learn/passing-props-to-a-component) for the current canonical guidance.

### `children` is just a prop

When you write:

```jsx
<Card title="Hello">
  <p>Some body text here.</p>
</Card>
```

React automatically places whatever appears between the opening and closing tags into a prop called `children`. Inside `Card`, you access it exactly like any other prop:

```jsx
function Card({ title, children }) {
  return (
    <div className="card">
      <h2>{title}</h2>
      <div className="card-body">{children}</div>
    </div>
  );
}
```

`children` can be a single React element, a string, a number, an array of elements, or `null`/`undefined` (if nothing is passed between the tags). React renders all valid node types. You do not need to import anything special or opt in — the prop name `children` is the convention React uses automatically.

### Props are read-only — and here is why that matters

React requires that components treat their props as immutable. If your component receives `{ count: 5 }`, you may not do `props.count = 6`. This is not enforced by a JavaScript getter/setter in all cases — React trusts you. But violating it produces the class of bugs that drove people away from AngularJS 1.x: unpredictable mutations that make it impossible to trace where a value changed.

The reason immutability buys you something: React's rendering model is built on the assumption that a component with the same props produces the same output. If a component could mutate its props, that assumption collapses. Memoization breaks. The reconciler cannot reason about what to skip. Tests become unreliable. One-way, immutable data flow is what keeps the model predictable.

If a component needs to communicate back to its parent, it does so through a *callback function passed as a prop* — a pattern you will study in rung 3 (State, Events, and useState).

### The spread operator and "prop drilling" preview

You can forward all props to a child element with the spread operator:

```jsx
function FancyButton({ className, ...rest }) {
  return <button className={`fancy ${className}`} {...rest} />;
}
```

`...rest` collects every prop you did not explicitly destructure. The spread then forwards all of them onto `<button>`. This is occasionally useful for wrapper components but can make the interface opaque — use it sparingly.

---

## The workflow (copy this)

Follow these steps every time you extract a reusable component from repeated markup.

1. **Find the repetition.** Look for two or more JSX blocks that are structurally identical but differ only in values (text, images, classes). That is a sign a component wants to exist.

2. **Name what varies.** List every piece that differs between instances. Those become your props.

3. **Decide: data or structure?** If the variation is a *value* (a string, a number, a URL), it is a prop. If the variation is *nested JSX* (a paragraph, a list, a whole sub-tree), it belongs in `children` — or as a named element prop if you need multiple slots.

```mermaid
flowchart TD
    V["What varies between instances?"] --> D{"Is it a value?<br/>(string, number, URL)"}
    D -->|Yes| P["Make it a prop"]
    D -->|"No, it's nested JSX"| Q{"One slot or multiple?"}
    Q -->|One| CH["Use children"]
    Q -->|Multiple| EL["Use named element props"]
```

*The same question — value or structure? — routes every prop decision in the workflow.*

4. **Write the component signature.** Put all your identified props in the destructure. Give sensible defaults to optional ones. Put `children` last if you use it.

5. **Write the component body.** Reference props by name. Render `{children}` wherever nested content should appear.

6. **Replace the original copies.** Each repeated block becomes a single component call with different prop values.

7. **Verify at a glance.** Read the JSX call site. Ask: does the component's interface (its prop names) describe *what* the caller wants, not *how* the component achieves it? If the answer is yes, the abstraction is right-sized.

---

## Produce the artifact

Below is the starting point from rung 1 — a page with three hardcoded card-like blocks. Your job is to extract a single `Card` component and replace all three blocks.

### Before (rung-1 style — too much repetition)

```jsx
// App.jsx — before refactor
export default function App() {
  return (
    <main>
      <div className="card">
        <span className="badge">New</span>
        <h2>Getting Started</h2>
        <p>Everything you need to know to hit the ground running with our platform.</p>
      </div>

      <div className="card">
        <h2>Advanced Patterns</h2>
        <p>Deep dives into composition, context, and performance optimisation.</p>
      </div>

      <div className="card">
        <span className="badge">Hot</span>
        <h2>Community Resources</h2>
        <ul>
          <li>Discord server</li>
          <li>Monthly office hours</li>
          <li>Contribution guide</li>
        </ul>
      </div>
    </main>
  );
}
```

Notice the pain: three `div.card` blocks, the badge logic duplicated (present/absent), and the body content structured differently in each. Adding a fourth card means copy-pasting the whole block. Changing the card's border radius means editing three places.

### Step 1 — Extract the `Card` component

Create `Card.jsx` in the same folder (or define it above `App` in the same file for now):

```jsx
// Card.jsx
export default function Card({ title, badge = null, children }) {
  return (
    <div className="card">
      {badge && <span className="badge">{badge}</span>}
      <h2>{title}</h2>
      {children}
    </div>
  );
}
```

Line-by-line breakdown:

- `{ title, badge = null, children }` — destructured props. `badge` defaults to `null` so the caller can omit it without passing `badge={null}` explicitly.
- `{badge && <span>…</span>}` — conditional rendering. When `badge` is `null` (or any falsy value), React renders nothing. When it is a non-empty string, React renders the badge element.
- `{children}` — whatever the caller placed between `<Card>` and `</Card>` appears here.

### Step 2 — Rewrite `App.jsx`

```jsx
// App.jsx — after refactor
import Card from "./Card";

export default function App() {
  return (
    <main>
      <Card title="Getting Started" badge="New">
        <p>Everything you need to know to hit the ground running with our platform.</p>
      </Card>

      <Card title="Advanced Patterns">
        <p>Deep dives into composition, context, and performance optimisation.</p>
      </Card>

      <Card title="Community Resources" badge="Hot">
        <ul>
          <li>Discord server</li>
          <li>Monthly office hours</li>
          <li>Contribution guide</li>
        </ul>
      </Card>
    </main>
  );
}
```

The page renders identically to before, but now:

- The card structure lives in exactly one place.
- Changing the card layout means editing one file.
- Adding a fourth card is one `<Card>` call.
- The second card has no `badge` prop at all — the default `null` suppresses the badge element silently.
- The third card passes a `<ul>` as children — `Card` does not know or care that it is a list versus a paragraph.

### Step 3 — Stretch: named element props for multiple slots

Sometimes one `children` slot is not enough. Suppose your card needs a header area *and* a footer area. You can pass JSX as an explicit named prop:

```jsx
function Card({ title, badge = null, children, footer = null }) {
  return (
    <div className="card">
      {badge && <span className="badge">{badge}</span>}
      <h2>{title}</h2>
      <div className="card-body">{children}</div>
      {footer && <div className="card-footer">{footer}</div>}
    </div>
  );
}

// Call site
<Card
  title="Community Resources"
  badge="Hot"
  footer={<button>Join Now</button>}
>
  <ul>
    <li>Discord server</li>
    <li>Monthly office hours</li>
  </ul>
</Card>
```

This pattern is called **slot props** or **element props**. You are passing JSX as data — a completely valid thing to do. `children` is the implicit version; named element props are the explicit version when you need more than one slot.

---

## Pitfalls

### Pitfall 1: Mutating props

```jsx
// WRONG
function Badge({ count }) {
  count += 1; // ← mutates the prop
  return <span>{count}</span>;
}
```

Fix: derive a new value; never reassign the prop variable.

```jsx
// RIGHT
function Badge({ count }) {
  const displayCount = count + 1;
  return <span>{displayCount}</span>;
}
```

The prop `count` is owned by the parent. Your component is a guest that reads, not a host that edits.

---

### Pitfall 2: Forgetting that falsy values other than `null`/`undefined` render

```jsx
// DANGEROUS: renders "0" on screen when count is 0
{count && <Badge count={count} />}
```

When `count` is `0`, JavaScript short-circuits to `0`, and React renders the number `0` as text. Use an explicit boolean comparison instead:

```jsx
// SAFE
{count > 0 && <Badge count={count} />}
// or
{count !== 0 && <Badge count={count} />}
// or
{Boolean(count) && <Badge count={count} />}
```

This trips up nearly every React developer at least once. Commit it to memory now.

---

### Pitfall 3: Using `defaultProps` on function components (React 19+)

```jsx
// DEPRECATED in React 19
function Card({ title, badge }) { ... }
Card.defaultProps = { badge: null }; // ← avoid this
```

In React 19, `defaultProps` on function components is deprecated and will emit a warning. Use ES6 default parameters in your destructure:

```jsx
// CORRECT
function Card({ title, badge = null }) { ... }
```

Class component `defaultProps` still works for now, but function components should use the destructure form. Check the [official React docs](https://react.dev/learn/passing-props-to-a-component) for the current guidance.

---

### Pitfall 4: Deeply nested prop passing (prop drilling)

If you find yourself passing the same prop through three, four, five levels of components that do not use it themselves — only the deepest child uses it — that is "prop drilling." It is not wrong in small doses, but it signals that you may eventually want Context (rung 8) or a co-location refactor. For now, just know the term; the solution comes later.

---

### Pitfall 5: Treating `children` as always being a single element

```jsx
function Layout({ children }) {
  console.log(children.type); // ← blows up when children is an array
}
```

`children` can be a single element, an array, a string, or nothing. If you need to introspect or iterate over children, use the `React.Children` utility API — but that is an advanced pattern. For the vast majority of components, just render `{children}` and trust React to handle whatever is passed.

---

### Pitfall 6: Over-configuring when composition would be cleaner

```jsx
// Smell: growing configuration object
<Card
  variant="dark"
  headerType="image"
  footerType="cta"
  bodyType="list"
  iconPosition="right"
/>
```

When the prop list grows to describe structure rather than data, it is a sign the caller should compose children instead:

```jsx
// Better: caller owns the structure
<Card title="Community" variant="dark">
  <ResourceList items={items} />
  <CallToAction href="/join" />
</Card>
```

Props should configure *what* a component is, not *how it lays itself out* in every possible variation.

---

## Terms used

**Props** — The plain JavaScript object a parent passes to a child component. Short for "properties." Read-only from the child's perspective.

**Children prop** — A special prop, automatically populated by React, containing whatever JSX appears between a component's opening and closing tags (`<Card>…here…</Card>`).

**Destructuring** — A JavaScript syntax for extracting named keys from an object into local variables: `function Card({ title, badge }) {}`. Standard ES2015, not React-specific.

**Default prop value** — A fallback value assigned in the destructure when a caller omits a prop or passes `undefined`: `{ badge = null }`.

**One-way data flow** — The rule that data in React moves only from parent to child via props, never the reverse. Child components cannot modify their own props.

**Composition** — Building UI by nesting components that each do one thing well, rather than creating a single component that handles every variant through configuration.

**Slot prop / Element prop** — A named prop whose value is JSX (a React element), giving callers the ability to inject structure into specific named regions of a component. `children` is the implicit, unnamed slot.

**Prop drilling** — The pattern of passing a prop through multiple intermediate components that do not use it, only to reach a deeply nested descendant that does. A signal (not yet a problem) that state architecture might eventually need revisiting.

**Conditional rendering** — Rendering a piece of JSX only when a condition is true. Common idioms: `{condition && <Element />}` and `{condition ? <A /> : <B />}`.

---

## Going deeper

The full React documentation page [Passing Props to a Component](https://react.dev/learn/passing-props-to-a-component) is short, precise, and worth reading cover-to-cover. Pay special attention to the "Forwarding props with the JSX spread syntax" section and the note on why props are immutable.

For a deeper look at composition patterns, the React docs page [Thinking in React](https://react.dev/learn/thinking-in-react) walks through the process of breaking a UI into a component hierarchy from scratch — good reinforcement of the "find the repetition" workflow above.

**Bridge to rung 3:** Right now your `Card` is stateless — it always renders the same output for the same props. But what happens when a user *clicks* the badge and you want to dismiss it, or expand the card? That requires local mutable memory that persists across renders: **state**. Rung 3 introduces `useState`, the reactive loop that triggers re-renders, and the single most common category of beginner bugs — mutating state directly instead of replacing it.
