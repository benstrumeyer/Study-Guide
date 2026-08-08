# JSX and the Component Model

> **React is not a template engine**: A React UI is a tree of plain functions returning descriptions of what the screen should look like — not instructions for manipulating the DOM.

**Tier:** Beginner  ·  **Lesson handle:** Build a static profile-card page from three nested components (header, body, footer) using conditional rendering and a mapped list — then explain, line by line, what each piece of JSX compiles to.

---

## Intuition

Imagine you are an architect handing blueprints to a construction crew, not swinging a hammer yourself. Every time a client asks for a change, you produce a new, complete set of blueprints — the crew figures out the minimum work to make the building match the new plans.

That is exactly what React does. You write functions that return **descriptions** of what the UI should look like. React hands those descriptions to a highly optimized engine that figures out the minimum set of actual DOM operations needed to match your description. You are the architect. React is the crew.

The contrast with the old way of thinking is stark. With vanilla JavaScript or jQuery, you wrote imperative commands:

```js
// The old way: telling the browser what to do, step by step
const h1 = document.createElement('h1');
h1.textContent = 'Alice';
h1.className = 'profile-name';
document.getElementById('header').appendChild(h1);
```

With React you write what you want the output to look like, and trust the framework to figure out how:

```jsx
// The React way: describing the desired output
function ProfileHeader() {
  return <h1 className="profile-name">Alice</h1>;
}
```

Both produce the same `<h1>` on screen. But only one of them — the React way — scales to thousands of UI states without turning into spaghetti.

---

## What's Actually Happening

### JSX is syntactic sugar, not HTML

JSX looks like HTML, but it is not. It is a syntax extension that your build toolchain (Babel, TypeScript's compiler, or the SWC-based tooling inside Vite/Next.js) transforms into plain JavaScript function calls **before** your code ever reaches the browser.

Since React 17, the transformation uses the **automatic JSX runtime** — meaning you no longer need `import React from 'react'` at the top of every file. The compiler inserts the necessary imports itself from `react/jsx-runtime`. The two key functions it calls are:

- `jsx(type, props)` — for elements with a single child or no children
- `jsxs(type, props)` — for elements with multiple children (the `s` stands for "static children")

So this JSX:

```jsx
function Greeting() {
  return (
    <div className="greeting">
      <h1>Hello</h1>
      <p>Welcome to React.</p>
    </div>
  );
}
```

compiles to something like this (you can verify at [babelrepl.io](https://babelrepl.io) or the [TypeScript Playground](https://www.typescriptlang.org/play)):

```js
import { jsxs as _jsxs, jsx as _jsx } from "react/jsx-runtime";

function Greeting() {
  return _jsxs("div", {
    className: "greeting",
    children: [
      _jsx("h1", { children: "Hello" }),
      _jsx("p", { children: "Welcome to React." })
    ]
  });
}
```

**Why does this matter?** Because once you see the compiled output, every "magical" thing about JSX becomes obvious:

1. JSX is not a string. It is not injected into the DOM as HTML. It is a **function call** that returns a plain JavaScript object called a **React element**.
2. A React element is just a description — a lightweight object with a `type` (string like `"div"`, or a component function), a `props` object, and some internal bookkeeping fields. It has no DOM node attached to it yet.
3. React's renderer (react-dom for the browser) reads those element objects and decides what real DOM operations to perform.

```mermaid
flowchart TD
    A["JSX source"] --> B["Build tool<br/>(Babel / SWC)"]
    B --> C["jsx() / jsxs() call"]
    C --> D["React element object<br/>(type, props, no DOM attached)"]
    D --> E["react-dom renderer"]
    E --> F["Real DOM nodes"]
```

*JSX never touches the DOM directly — it's a function call that produces a description, which react-dom later turns into real nodes.*

### Components are just functions

A React component is a JavaScript function that:

- Accepts a single object argument called **props** (you can destructure it however you like)
- Returns a React element — or `null` if it should render nothing

That is the entire contract. No class required (though class components still work). No special registration. Just a plain function with one rule: **its name must start with a capital letter** so JSX can distinguish it from a built-in HTML tag.

```jsx
// This is a component — capital P, returns JSX
function ProfileCard() {
  return <div className="card">Hello</div>;
}

// JSX uses it by name — React knows to call the function
<ProfileCard />
// compiles to: jsx(ProfileCard, {})

// vs. a built-in tag — lowercase, treated as an HTML string
<div />
// compiles to: jsx("div", {})
```

The capital/lowercase distinction is the only way the JSX compiler decides whether `type` should be the string `"div"` or the actual function reference `ProfileCard`. Get it wrong, and React either looks for a nonexistent HTML tag or complains at runtime.

### The element tree

When React renders your app, it starts at a root component (typically `<App />`), calls that function, gets back a React element, then calls the functions for any nested components in that element, and so on — building a **tree of elements** in memory. This in-memory description is sometimes called the **virtual DOM** (though React's team prefers "React element tree" to avoid confusion).

React then compares this tree to what is currently on screen and applies the minimum necessary changes to the real DOM. You will dive much deeper into this mechanism in Lesson 7 (Reconciliation). For now, just know: your functions return descriptions; React handles the rest.

```mermaid
flowchart TD
    Root["App()"] --> H["ProfileHeader()"]
    Root --> Bo["ProfileBody()"]
    Root --> F["ProfileFooter()"]
```

*Rendering starts at the root and calls each nested component's function, building the element tree top-down.*

### Expressions in braces `{}`

Anywhere inside JSX, curly braces switch from "JSX mode" back to "JavaScript expression mode". You can put any expression that produces a value:

```jsx
const name = 'Alice';
const age = 30;

function Bio() {
  return (
    <p>
      {name} is {age} years old and has been a member for {age - 25} years.
    </p>
  );
}
```

Expressions, not statements. `{if (x) ...}` is not valid. Ternaries, logical operators, and function calls are all fine.

### The single-root rule and Fragments

Every component must return **exactly one root element**. This is not arbitrary — it falls directly out of the function call model. A function can only return one value.

```jsx
// WRONG — two siblings at the top level
function Bad() {
  return (
    <h1>Title</h1>
    <p>Subtitle</p>
  );
}
```

The naive fix is to wrap in a `<div>`, but that adds a spurious DOM node that may break CSS layouts (especially flex/grid containers). The correct fix is a **Fragment**: a special built-in component that renders its children without adding any DOM node.

Two syntaxes — identical behavior:

```jsx
import { Fragment } from 'react';

// Long form — required when you need the key prop (covered in Lesson 7)
function Good() {
  return (
    <Fragment>
      <h1>Title</h1>
      <p>Subtitle</p>
    </Fragment>
  );
}

// Short form — cleaner, but cannot carry props
function AlsoGood() {
  return (
    <>
      <h1>Title</h1>
      <p>Subtitle</p>
    </>
  );
}
```

The shorthand `<>...</>` compiles to `jsx(Fragment, { children: [...] })` — no DOM trace.

### Conditional rendering

Because JSX is just JavaScript, you use JavaScript's own conditional tools. Three patterns you will see constantly:

**Ternary — choose between two things:**

```jsx
function StatusBadge({ isOnline }) {
  return (
    <span className={isOnline ? 'badge-green' : 'badge-grey'}>
      {isOnline ? 'Online' : 'Offline'}
    </span>
  );
}
```

**Logical AND (`&&`) — show something or nothing:**

```jsx
function ProfileCard({ isPremium }) {
  return (
    <div>
      <h2>Alice</h2>
      {isPremium && <span className="badge">Premium Member</span>}
    </div>
  );
}
```

One pitfall: if `isPremium` is the number `0`, React will render `0` on screen (because `0` is a falsy *value*, not `false`). When in doubt, coerce to boolean: `{!!count && <Thing />}` or use a ternary.

**Early return — complex branching:**

```jsx
function ProfileCard({ user }) {
  if (!user) {
    return <p>No user found.</p>;
  }
  return (
    <div>
      <h2>{user.name}</h2>
    </div>
  );
}
```

```mermaid
flowchart TD
    Q{"What kind of branching<br/>do you need?"}
    Q -->|"choose between two things"| T["Ternary<br/>cond ? a : b"]
    Q -->|"show something or nothing"| L["Logical AND<br/>cond && element"]
    Q -->|"complex, multi-condition logic"| E["Early return"]
```

*Which conditional tool to reach for depends on how many branches you actually have.*

### List rendering

To render a list, you map an array of data to an array of elements. React can render arrays — it just iterates them and renders each element in order.

```jsx
const skills = ['TypeScript', 'React', 'Node.js', 'SQL'];

function SkillList() {
  return (
    <ul>
      {skills.map((skill) => (
        <li key={skill}>{skill}</li>
      ))}
    </ul>
  );
}
```

The `key` prop is **required** on the outermost element of each item when rendering a list. It must be a stable, unique string or number that identifies the item — an ID from your database is ideal, and the array index is a last resort (using the index causes bugs when the list reorders). The `key` prop is not passed to your component; it is consumed by React's reconciler. You will understand exactly why in Lesson 7.

---

## The Workflow (Copy This)

Use this checklist every time you build a new component from scratch.

1. **Name the function with a capital letter.** If it is a component, the name must start with an uppercase character.

2. **Decide what it returns.** Sketch the HTML structure you want. Write it as JSX, making sure there is exactly one root element (use `<>...</>` if you need multiple siblings).

3. **Identify dynamic data.** Find every place where the output could differ based on data. Replace those spots with `{expression}`.

4. **Add conditional rendering.** Use a ternary for two-branch conditions, `&&` for optional content, and an early `return` for complex branch logic.

5. **Render lists with `.map()`.** Every mapped item must have a `key` prop. Pick stable, unique identifiers — not array indices unless the list is guaranteed never to reorder.

6. **Compose smaller components.** If part of the component's JSX is logically distinct, extract it into its own named function. Use it by name in JSX just like an HTML tag.

7. **Read the compiled output.** Paste your JSX into the [Babel REPL](https://babeljs.io/repl) (enable the "react" preset) and read what comes out. Every lesson concept will click faster once you have seen the underlying function calls.

---

## Produce the Artifact

Build a static profile-card page. No props, no state — just structure, conditional rendering, and a list. Complete the skeleton below and make it run in your local Vite project (`npm create vite@latest my-app -- --template react`, then replace `src/App.jsx`).

```jsx
// src/App.jsx

// The top-level page — composes the three sub-components
export default function App() {
  return (
    <div className="profile-page">
      <ProfileHeader />
      <ProfileBody />
      <ProfileFooter />
    </div>
  );
}

// ── Sub-component 1: Header ───────────────────────────────────────────────────
// Shows the user's name and avatar.
// Hard-code the name and a placeholder avatar URL for now.
function ProfileHeader() {
  const name = 'Alice Nguyen';
  const avatarUrl = 'https://i.pravatar.cc/150?img=47';

  return (
    <header className="profile-header">
      <img src={avatarUrl} alt={`${name}'s avatar`} />
      <h1>{name}</h1>
    </header>
  );
}

// ── Sub-component 2: Body ─────────────────────────────────────────────────────
// Shows a bio and a list of skills.
// Use conditional rendering: if there is no bio, show a fallback message.
// Map the skills array to a <li> for each skill.
function ProfileBody() {
  const bio = 'Full-stack engineer who loves clean abstractions and strong coffee.';
  // Try setting bio = '' and see the conditional kick in.

  const skills = ['TypeScript', 'React', 'Node.js', 'PostgreSQL', 'Docker'];

  return (
    <section className="profile-body">
      {/* YOUR TASK: render bio if it exists, otherwise render a fallback <p> */}
      {bio ? <p className="bio">{bio}</p> : <p className="bio-empty">No bio yet.</p>}

      <h2>Skills</h2>
      <ul className="skill-list">
        {/* YOUR TASK: map `skills` to <li> elements — don't forget the key prop */}
        {skills.map((skill) => (
          <li key={skill}>{skill}</li>
        ))}
      </ul>
    </section>
  );
}

// ── Sub-component 3: Footer ───────────────────────────────────────────────────
// Shows a "member since" year.
// Use conditional rendering: if the year is the current year, show "New member!".
function ProfileFooter() {
  const memberSince = 2019;
  const currentYear = new Date().getFullYear();
  const isNewMember = memberSince === currentYear;

  return (
    <footer className="profile-footer">
      {isNewMember
        ? <p>Welcome! New member as of {currentYear}.</p>
        : <p>Member since {memberSince}.</p>
      }
    </footer>
  );
}
```

**Verify your understanding line by line:**

1. Open the [Babel REPL](https://babeljs.io/repl) and paste `ProfileHeader`. Read the output. What is the `type` argument for `<img>`? What is the `type` for `<ProfileHeader />`?
2. What happens if you rename `ProfileHeader` to `profileHeader` (lowercase)? Try it and read the error.
3. Change `ProfileBody`'s `skills` array to an empty array `[]`. What renders? Why?
4. Remove the `key` prop from the `<li>` inside `.map()`. What warning does React print in the console?
5. In `ProfileFooter`, wrap `<p>Welcome!...</p>` and `<p>Member since...</p>` in a `<div>` — then rewrite it without the `<div>` using a Fragment. Confirm neither version changes the DOM output relative to the other (inspect in DevTools).

---

## Pitfalls

### 1. Lowercase component name → treated as HTML tag

```jsx
// BUG: React sees <profilecard /> as an unknown HTML element
function profilecard() { return <div>Alice</div>; }
<profilecard /> // renders <profilecard> in DOM, nothing inside works

// FIX: capitalize
function ProfileCard() { return <div>Alice</div>; }
<ProfileCard />
```

### 2. Returning multiple root elements without a wrapper

```jsx
// BUG: syntax error — a function cannot return two values
function Bad() {
  return (
    <h1>Hello</h1>
    <p>World</p>
  );
}

// FIX: Fragment (no extra DOM node) or <div> (if you need a real wrapper)
function Good() {
  return (
    <>
      <h1>Hello</h1>
      <p>World</p>
    </>
  );
}
```

### 3. Statements inside JSX braces

```jsx
// BUG: if is a statement, not an expression — cannot go inside {}
function Bad({ show }) {
  return <div>{if (show) <p>Visible</p>}</div>; // syntax error
}

// FIX: use a ternary or move logic outside the JSX
function Good({ show }) {
  return <div>{show ? <p>Visible</p> : null}</div>;
}
```

### 4. The `0` gotcha with `&&`

```jsx
// BUG: if count is 0, React renders "0" on screen
function Bad({ count }) {
  return <div>{count && <Badge count={count} />}</div>;
}

// FIX: coerce to boolean before the &&
function Good({ count }) {
  return <div>{count > 0 && <Badge count={count} />}</div>;
}
```

### 5. Missing or unstable `key` props in lists

```jsx
// BUG 1: no key — React warns and degrades reconciliation quality
{items.map((item) => <li>{item.name}</li>)}

// BUG 2: array index as key when the list can reorder — causes state bugs (Lesson 7)
{items.map((item, i) => <li key={i}>{item.name}</li>)}

// FIX: use a stable, unique identifier from your data
{items.map((item) => <li key={item.id}>{item.name}</li>)}
```

### 6. `className` not `class`, `htmlFor` not `for`

JSX is compiled to JavaScript, and `class` and `for` are reserved keywords in JavaScript. React maps `className` → `class` and `htmlFor` → `for` in the final HTML.

```jsx
// BUG: 'class' is a JS reserved word
<div class="card">...</div> // warning; may not apply the class

// FIX:
<div className="card">...</div>

// BUG:
<label for="email">Email</label>

// FIX:
<label htmlFor="email">Email</label>
```

### 7. Forgetting to import Fragment (long-form only)

The shorthand `<>...</>` requires no import. But if you need the long form with a `key` prop (for lists of fragments), you must import it:

```jsx
import { Fragment } from 'react'; // required for <Fragment key={...}>

{items.map((item) => (
  <Fragment key={item.id}>
    <dt>{item.term}</dt>
    <dd>{item.definition}</dd>
  </Fragment>
))}
```

---

## Terms Used

**JSX** — A syntax extension to JavaScript that lets you write HTML-like markup inside `.jsx` / `.tsx` files. Not HTML; compiled to `jsx()` / `jsxs()` function calls by your build tool.

**React element** — A plain JavaScript object (the return value of `jsx()`) that describes a single node in the UI tree. Has a `type`, `props`, and internal fields. Has no DOM attachment.

**Component** — A JavaScript function whose name starts with a capital letter, that accepts a `props` object and returns a React element (or `null`).

**Automatic JSX runtime** — The compilation mode (default since React 17) where the build tool automatically imports `jsx` / `jsxs` from `react/jsx-runtime`, so you no longer need `import React from 'react'` in every file.

**`jsx()` / `jsxs()`** — The factory functions from `react/jsx-runtime` that JSX compiles to. They create React element objects. `jsxs` is used when the children array is static (multiple inline children); `jsx` for single or dynamic children.

**Fragment** — A built-in React component (`<Fragment>` or `<>`) that renders its children without adding any DOM node. Used to satisfy the single-root rule without polluting the DOM.

**Conditional rendering** — Producing different JSX output based on a condition, using JavaScript's ternary operator, `&&`, or an early `return`.

**List rendering** — Transforming an array of data into an array of React elements using `.map()`. Each item must have a stable, unique `key` prop.

**`key` prop** — A special prop (not passed to your component) that React's reconciler uses to identify which list item corresponds to which element across renders. Must be stable and unique within the list.

**`className`** — The JSX attribute that maps to HTML's `class` attribute. Required because `class` is a reserved word in JavaScript.

**`htmlFor`** — The JSX attribute that maps to HTML's `for` attribute on `<label>` elements.

**Virtual DOM / React element tree** — The in-memory tree of React element objects that React builds by calling your component functions. React compares this to the current DOM to determine the minimum set of real DOM changes needed.

---

## Going Deeper

- **React docs — Describing the UI:** [react.dev/learn/describing-the-ui](https://react.dev/learn/describing-the-ui) — the official walkthrough of the concepts in this lesson, with live sandboxes.
- **Babel REPL:** [babeljs.io/repl](https://babeljs.io/repl) — paste any JSX with the "react" preset enabled and read the compiled output. Build the habit of reading compiled JSX early; it will save you hours of confusion later.
- **Introducing the New JSX Transform (React blog):** [reactjs.org/blog/2020/09/22/introducing-the-new-jsx-transform.html](https://legacy.reactjs.org/blog/2020/09/22/introducing-the-new-jsx-transform.html) — the authoritative explanation of why `import React` is no longer required and what the automatic runtime actually does.

**Bridge to Lesson 2 (Props and Composition):** Right now your three profile-card components are hard-coded — `name`, `bio`, and `skills` are defined inside the functions themselves. That means you can only ever render one fixed card. In the next lesson, you will learn to pass data into components via **props**, turning each component into a reusable template that can render any profile. You will also see how nesting components together — composition — lets you build complex UIs from small, focused pieces without ever copy-pasting markup.
