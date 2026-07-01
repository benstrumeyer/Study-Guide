# Server Components by Default
> **The defining shift**: In the App Router, every component is a Server Component unless you explicitly opt out — and understanding that boundary is the foundation of everything else.

**Tier:** Novice  ·  **Lesson handle:** Build a page with a Server Component that fetches and renders data, and a small `"use client"` island nested inside it. Articulate why the fetch stays on the server and why the interactive piece needs the directive — and what error you get if you mix them wrong.

---

## Intuition

Picture a restaurant kitchen and a dining room.

The **kitchen** (server) is where the real work happens: retrieving ingredients from the walk-in fridge (your database), cooking them into dishes, and plating them. Customers never walk into the kitchen. They can't. There are no seats in there.

The **dining room** (client/browser) is where guests sit, talk, and interact. They can call the waiter, pick up a fork, or wave to get attention. But they can't cook — and they don't have a walk-in fridge.

In the App Router, React components run in the kitchen by default. They have full access to the fridge (databases, secrets, file system) and zero latency to reach them. When a component needs interactivity — a button that toggles, a form that tracks keystrokes — you move it out to the dining room by writing `"use client"` at the top of the file.

The key insight is that you're not choosing "server rendering vs. client rendering." You're choosing **where each component's logic executes at runtime**. The HTML still goes to the browser either way. What changes is whether that component's JavaScript ships to the browser at all.

---

## What's actually happening

### The React Server Components model

React Server Components (RSC) is a React architecture, not a Next.js invention. Next.js is currently the most mature framework built on top of it, and the App Router embraces it as the default.

In this model:
- **Server Components** run only on the server (Node.js runtime or edge). They can be `async`. They can `await` database calls directly. Their code never appears in the browser bundle.
- **Client Components** run on both: they render to HTML on the server during the initial request (so you get a fast first paint), and then React "hydrates" them in the browser to attach event handlers and restore state.

The phrase "Client Component" is slightly misleading because of that server-side initial render. A better mental model: **Client Component = component whose JavaScript is shipped to the browser**. Server Component = component whose JavaScript stays on the server permanently.

### The `"use client"` directive

`"use client"` is a module-level string literal placed at the very top of a file, before any imports:

```tsx
"use client"

import { useState } from "react"
// ...
```

This tells the bundler: "treat this file as a client boundary." Everything imported into this file is also treated as a Client Component — the directive cascades down the import tree, not up. If `ParentButton` imports `ChildIcon`, and `ParentButton` has `"use client"`, then `ChildIcon` is also a Client Component, even without its own directive.

There is no `"use server"` directive for components. (`"use server"` exists but marks **Server Actions** — functions callable from the client that run on the server. That's Lesson 5 territory.)

### What lives where

| Capability | Server Component | Client Component |
|---|---|---|
| `async`/`await` in component body | Yes | No |
| Direct database / filesystem access | Yes | No |
| Access to `process.env` secrets | Yes | No (only public vars) |
| `useState`, `useReducer` | No | Yes |
| `useEffect`, `useLayoutEffect` | No | Yes |
| `useRef`, `useContext` | No | Yes |
| Event handlers (`onClick`, `onChange`) | No | Yes |
| Browser APIs (`window`, `document`, `localStorage`) | No | Yes |
| App Router client hooks (`useRouter`, `usePathname`, `useSearchParams`) | No | Yes |

The error Next.js throws when you misplace something is usually clear:

```
You're importing a component that needs `useState`. It only works in a Client
Component but none of its parents are marked with "use client", so they're
Server Components by default.
```

Or, if you try to pass a non-serializable value (like a function or class instance) across the boundary as a prop:

```
Error: Functions cannot be passed directly to Client Components unless you
explicitly expose it by marking it with "use server".
```

### The serialization constraint

The server renders its output and hands it to the client via a wire protocol (think: structured JSON describing the component tree). Anything passed as a **prop** from a Server Component to a Client Component must survive that serialization. This means:

- Primitives (strings, numbers, booleans) — fine
- Plain objects and arrays — fine
- `null` and `undefined` — fine
- Functions — **not allowed** as props across the boundary
- Class instances — **not allowed**
- Promises — special case (React supports passing `Promise` props with Suspense, but direct resolution must happen in the Client Component)
- Circular references — not allowed

The workaround for functions: define them as **Server Actions** (using `"use server"`) or move them entirely into the Client Component.

### The composition trick: children as a bridge

You can nest a Server Component *inside* a Client Component using the `children` prop (or any prop that accepts React nodes). This works because the Server Component is rendered on the server first, producing its serialized output, which is then passed into the Client Component as already-rendered content — not as a live component reference.

```tsx
// This works: Server Component passed as children to a Client Component
<ClientShell>
  <ServerDataList />   {/* rendered server-side first */}
</ClientShell>
```

This is the "islands" pattern. Keep Client Components at the leaves of your tree — or wrap them in Server Components that supply them with pre-rendered content.

### Why it matters for bundle size

Every Client Component ships its JavaScript to the browser. Every Server Component does not. A data-heavy page that reads from a database, formats dates, processes markdown, and renders 500 rows of structured HTML — if that all lives in Server Components, the browser downloads exactly zero kilobytes of the logic that produced it. The HTML arrives, rendered. Only the interactive fragments (a "like" button, a live search input) add to the client bundle.

This is the architectural payoff: you get the rich data access of server-rendered apps and the interactivity of client-rendered apps, with an explicit boundary you draw at the component level.

---

## The workflow (copy this)

1. **Start with everything as a Server Component.** Write your page. Fetch your data directly in the component body using `async`/`await`. Don't add `"use client"` to anything yet.

2. **Identify which pieces need interactivity.** Ask: does this component need `useState`, `useEffect`, an event handler, or a browser API? If yes, it must be a Client Component.

3. **Push that piece to a leaf.** Extract the interactive element into its own small file. Add `"use client"` as the first line.

4. **Import and compose.** Import your Client Component into the Server Component. Pass only serializable props across the boundary (strings, numbers, plain objects).

5. **Verify the split.** Open the Network tab in DevTools. Look at the page's JavaScript bundles. The Client Component's module should appear; the Server Component's data-fetching logic should not.

6. **Observe errors deliberately.** Try adding `useState` to a Server Component — read the error message carefully. Try passing a function as a prop — read that error too. Understanding the error messages makes debugging 10× faster.

---

## Produce the artifact

Build a product listing page. A Server Component fetches a list of products (or fakes one with a delay). A `"use client"` counter tracks how many items the user has "added to cart" locally. The counter is a sibling or child, not the parent.

**File structure:**

```
app/
  products/
    page.tsx          ← Server Component (the main page)
    AddToCartButton.tsx  ← Client Component
```

**`app/products/AddToCartButton.tsx`** — the client island:

```tsx
"use client"

import { useState } from "react"

export default function AddToCartButton({ productName }: { productName: string }) {
  const [count, setCount] = useState(0)

  return (
    <button
      onClick={() => setCount(c => c + 1)}
      className="rounded bg-blue-600 px-3 py-1 text-white"
    >
      {count === 0 ? "Add to cart" : `In cart: ${count}`} — {productName}
    </button>
  )
}
```

**`app/products/page.tsx`** — the Server Component host:

```tsx
// No "use client" — this is a Server Component by default

import AddToCartButton from "./AddToCartButton"

// Simulate a database call with a small artificial delay
async function getProducts() {
  await new Promise(resolve => setTimeout(resolve, 200))
  return [
    { id: 1, name: "Mechanical Keyboard", price: 149 },
    { id: 2, name: "Curved Monitor", price: 449 },
    { id: 3, name: "Desk Mat XL", price: 35 },
  ]
}

export default async function ProductsPage() {
  const products = await getProducts()   // runs on the server, never in the browser

  return (
    <main className="p-8">
      <h1 className="mb-6 text-2xl font-bold">Products</h1>
      <ul className="space-y-4">
        {products.map(product => (
          <li key={product.id} className="flex items-center justify-between rounded border p-4">
            <div>
              <p className="font-semibold">{product.name}</p>
              <p className="text-gray-500">${product.price}</p>
            </div>
            {/* Client Component island — receives serializable props (strings) only */}
            <AddToCartButton productName={product.name} />
          </li>
        ))}
      </ul>
    </main>
  )
}
```

**What to observe:**

- `getProducts` is `await`-ed directly in the component body. There is no `useEffect`, no `fetch` with loading spinners at the page level. The data is ready when the HTML renders.
- `AddToCartButton` has `useState` and `onClick`. It needs `"use client"`. The prop it receives (`productName`) is a string — serializable.
- If you remove `"use client"` from `AddToCartButton.tsx` and save, Next.js will immediately throw an error about `useState` being used in a Server Component.
- If you try to pass `onClick={() => console.log("clicked")}` from `ProductsPage` to `AddToCartButton`, Next.js will throw an error about passing functions as props across the boundary.

---

## Pitfalls

### Pitfall 1: Adding `"use client"` to the page to "fix" an error

When you see the `useState` error, the reflex is to add `"use client"` to the page file. Resist this. It works, but it turns the entire page — including your data fetching logic — into a Client Component. Now your `getProducts` function runs in the browser, your data-fetching secret keys would be exposed if they were env vars, and you've shipped all that logic in the JS bundle.

**Fix:** Extract only the interactive piece into a new file with `"use client"`. Keep the page as a Server Component.

### Pitfall 2: Passing a function as a prop across the boundary

```tsx
// In a Server Component:
<AddToCartButton onAdd={() => console.log("added")} />
// Error: Functions cannot be passed directly to Client Components
```

Functions are not serializable and cannot cross the server/client boundary as props.

**Fix:** Move the handler logic into the Client Component itself, or convert it to a Server Action if it needs to touch the server.

### Pitfall 3: Importing a Server-only module into a Client Component

If `AddToCartButton.tsx` imports a module that uses `fs`, `crypto` (Node's version), or calls `headers()` from `next/headers`, Next.js will throw a build or runtime error because those are unavailable in the browser.

**Fix:** Keep server-only imports in Server Components only. The `server-only` npm package (add `import "server-only"` to a module) gives you an explicit build-time error if you accidentally import it from a Client Component — a useful guardrail.

### Pitfall 4: Thinking `"use client"` disables server-side rendering

Client Components still render on the server during the initial request. They produce HTML, just like Server Components. The difference is that their JavaScript module is also sent to the browser so React can hydrate them.

**Fix:** Understand that "client" means "JavaScript ships to the browser," not "does not render on the server." SSR still happens for Client Components.

### Pitfall 5: Wrapping everything in a single `"use client"` file

Some developers add `"use client"` to a layout or wrapper component early in the project to make errors go away. This effectively opts everything under that layout into the client bundle, eliminating the performance benefit of Server Components entirely.

**Fix:** Push `"use client"` as far down the tree as possible. The ideal: only leaf components that directly handle user interaction carry the directive.

### Pitfall 6: Forgetting `"use client"` must be the very first line

If you place `"use client"` after any import, a comment, or a blank line, it will silently fail to act as a directive — Next.js will treat the file as a Server Component and you'll get confusing hook errors.

**Fix:** `"use client"` must be the first statement in the file, before any imports.

```tsx
// Wrong — comment before directive
"use client"    // <-- this is NOT the first line

// Correct
"use client"

import { useState } from "react"
```

---

## Terms used

**Server Component**
A React component that runs exclusively on the server. It can be `async`, access databases and secrets directly, and produces HTML without shipping any of its own JavaScript to the browser.

**Client Component**
A React component whose JavaScript module is sent to the browser and hydrated by React. It can use hooks, event handlers, and browser APIs. It still renders to HTML on the server for the initial page load.

**`"use client"` directive**
A module-level string literal that marks a file as a client boundary. All components in the file, and all components imported by the file, become Client Components. Must appear as the first line of the file, before any imports.

**Client boundary**
The dividing line in the component tree where execution shifts from server-only to server-and-browser. Defined by `"use client"`. Props crossing this line must be serializable.

**Serializable props**
Values that can be converted to and from a JSON-like wire format. Includes primitives, plain objects, and arrays. Does not include functions, class instances, or circular references.

**Hydration**
The process by which React attaches event listeners and restores interactive state in the browser after receiving the server-rendered HTML. Only Client Components are hydrated.

**Islands architecture**
The pattern of embedding small Client Component "islands" of interactivity inside a sea of Server Components. Keeps the JS bundle small by limiting client code to only the pieces that genuinely need it.

**`server-only` package**
An npm package that, when imported, throws a build-time error if the importing module is used in a Client Component. Used to guard server-only utilities (database clients, secret-accessing helpers) from accidentally ending up in the browser bundle.

**RSC (React Server Components)**
The underlying React architecture that enables the server/client split at the component level. Next.js App Router is built on RSC; the `"use client"` directive is part of the RSC spec, not specific to Next.js.

---

## Going deeper

**Verify the bundle split hands-on.** Run `next build` and look at the `.next/server/` and `.next/static/chunks/` directories. Server Component code appears only in the server directory. Client Component code appears in both — because it's used server-side for SSR and shipped to the browser for hydration. Seeing this in files makes the concept concrete.

**Study the composition patterns.** The Next.js documentation covers the "interleaving" section of the Server and Client Components page. The most common architectural question is "can I use a Server Component inside a Client Component?" — the answer is yes, via `children` or rendered-node props, and understanding why (the child is rendered first) unlocks a lot of design flexibility.

**Read the `server-only` and `client-only` packages.** Both are short reads and both are practically useful: `server-only` prevents accidental client bundling of secrets, `client-only` prevents Server Components from importing browser-only code.

**Next rung — Lesson 3: Fetching Data and Streaming UI.** Now that you know data fetching belongs in Server Components, Lesson 3 goes deeper: what happens when that fetch is slow, how to stream partial UI with React Suspense so users see something immediately, and how to diagnose and fix the request waterfalls that make pages feel sluggish.
