# Suspense and the TanStack Router Foundation
> **Declarative over imperative**: when data is guaranteed present at the type level, your components stop managing loading state entirely.

**Tier:** Intermediate  ·  **Lesson handle:** Set up TanStack Router with file-based routing and nested layouts, then render a route's data through `useSuspenseQuery` wrapped in `Suspense` and an error boundary, with a sibling `usePrefetchQuery` preventing a fetch waterfall.

---

## Intuition

Picture a restaurant with two very different ordering systems.

In the **old system**, you walk up to the counter and ask for a burger. The cashier hands you a pager and says "come back when it buzzes." While you wait, you have to manage the pager yourself — check if it's gone off, decide what to show your kids in the meantime, handle the awkward case where the kitchen closed before your order finished. That is `useQuery` with its `isLoading / isError / data` triple-state juggle.

In the **new system**, you sit down at a table. A host says "we'll seat you once your table is ready." When you actually sit down, your food is already there. You never saw the kitchen. You never held a pager. That is `useSuspenseQuery` inside a `Suspense` boundary.

The `<Suspense>` component is the host stand. While the data is in flight, React literally does not render your component — it renders the `fallback` prop instead. When the data resolves, React tries your component again, and this time `useSuspenseQuery` returns immediately because the promise is settled. TypeScript reflects this guarantee at the type level: `data` is typed as `T`, never `T | undefined`. You do not need optional chaining, you do not need an early return, and you cannot accidentally render a half-baked UI.

TanStack Router is the front-of-house system that brings your diners (users navigating URLs) to the right table (the right layout and component tree). Unlike React Router, it was designed from day one around TypeScript: your file names become your route types, and the router generates a `routeTree.gen.ts` file that makes `<Link to="/posts/$postId" params={{ postId: "42" }} />` a compile-time-checked operation. If the route does not exist or the param is missing, the build fails — not the browser.

Together, these two features let you write route components that read like synchronous code. No conditional rendering of spinners. No `if (!data) return null`. Just props and JSX.

---

## What's actually happening

### The Suspense protocol

React's Suspense mechanism is built on a protocol: any library can signal "I'm not ready yet" by **throwing a Promise**. React catches it, mounts the nearest `<Suspense>` boundary's `fallback`, and subscribes to the promise. When the promise settles, React re-renders that subtree from scratch.

`useSuspenseQuery` implements this protocol on top of TanStack Query's cache. On the first render:

1. The hook checks the cache for the query key.
2. If the cache entry is missing or stale (depending on `staleTime`), Query starts a fetch and throws a Promise tied to that fetch.
3. React catches the thrown Promise, shows the `fallback`.
4. When the fetch resolves, Query populates the cache and settles the promise.
5. React re-renders the subtree. This time the cache hit is fresh, so `useSuspenseQuery` returns `{ data, status: 'success' }` and does **not** throw.

Because the component only finishes mounting after data is present, TypeScript can narrow `data` to `T` with no union of `undefined`. This is the mechanical reason the type guarantee holds — the component literally cannot execute past the hook call when data is absent.

```mermaid
sequenceDiagram
  participant Component
  participant Hook as useSuspenseQuery
  participant Cache as Query Cache
  participant Boundary as Suspense Boundary

  Component->>Hook: render, call hook
  Hook->>Cache: check cache for key
  Cache-->>Hook: entry missing or stale
  Hook->>Boundary: throw Promise
  Boundary-->>Component: render fallback
  Hook->>Cache: fetch resolves, cache populated
  Boundary->>Component: retry render
  Component->>Hook: render, call hook again
  Hook->>Cache: check cache for key
  Cache-->>Hook: fresh data present
  Hook-->>Component: return data, never undefined
```

*`useSuspenseQuery` throws a Promise on the first pass; React catches it at the boundary and retries the subtree once the fetch settles.*

### Error boundaries

Errors follow the same throw-and-catch protocol. When a query's `queryFn` rejects, `useSuspenseQuery` **throws the error** instead of throwing a Promise. React catches it at the nearest `<ErrorBoundary>` and renders that boundary's fallback UI. This is why `useSuspenseQuery` has no `enabled` option: the contract is "either you have data, or you have an error, or you are loading — pick the boundary type that handles each."

A class-based `ErrorBoundary` is the traditional approach (React does not ship a hook for this yet). Libraries like `react-error-boundary` provide a clean functional wrapper. The error boundary should sit **outside** the `Suspense` boundary so it catches both thrown errors and any errors that escape after data loads.

```
<ErrorBoundary fallback={<ErrorPage />}>
  <Suspense fallback={<Spinner />}>
    <PostDetail />   {/* useSuspenseQuery lives here */}
  </Suspense>
</ErrorBoundary>
```

### usePrefetchQuery and the waterfall problem

A fetch waterfall happens when component A must mount before it can trigger the fetch for component B, which must mount before it triggers the fetch for C, and so on. Suspense actually makes this **worse** without deliberate prefetching: because a suspended component does not mount at all, any child fetches it would have triggered are deferred until the parent resolves.

`usePrefetchQuery` is the escape hatch. It is called in a **parent component** (or sibling that renders first) before the `<Suspense>` boundary. It fires the fetch immediately — it does not suspend, does not return data, and does not affect the component's render. By the time React tries the suspended component and the `useSuspenseQuery` hook checks the cache, the data is already in flight (or already resolved). The waterfall is eliminated.

```tsx
// Parent renders first, fires the prefetch
usePrefetchQuery({ queryKey: ['post', postId], queryFn: fetchPost });

// Then renders the boundary; by the time PostDetail checks the cache,
// the fetch is already in flight
return (
  <Suspense fallback={<Spinner />}>
    <PostDetail postId={postId} />
  </Suspense>
);
```

Note that `usePrefetchQuery` is a React Query v5 hook that calls `queryClient.prefetchQuery` under the hood. It respects `staleTime` — if the data is already fresh in the cache, it does nothing.

### TanStack Router: the generated route tree

TanStack Router's file-based routing works like this:

1. You create route files under `src/routes/` with a specific naming convention.
2. The `@tanstack/router-plugin/vite` Vite plugin watches those files during development (and during build).
3. It auto-generates `src/routeTree.gen.ts`, which is a TypeScript file containing the full route tree as a typed data structure.
4. You import that generated tree, create a router instance from it, and pass it to `<RouterProvider>`.

The naming convention maps directly to URL segments:

| File path | URL matched |
|---|---|
| `src/routes/__root.tsx` | Layout wrapping every route |
| `src/routes/index.tsx` | `/` |
| `src/routes/posts/index.tsx` | `/posts` |
| `src/routes/posts/$postId.tsx` | `/posts/:postId` |
| `src/routes/posts/_layout.tsx` | Layout wrapping `/posts/**` without adding a URL segment |

The `$` prefix marks a dynamic segment. The underscore prefix (`_layout`) creates a **pathless layout route** — it contributes a layout component to the render tree but does not appear in the URL.

### createFileRoute and the type narrowing trick

Each route file exports a `Route` constant:

```ts
import { createFileRoute } from '@tanstack/react-router'

export const Route = createFileRoute('/posts/$postId')({
  component: PostDetail,
})
```

The string literal `'/posts/$postId'` is what gives the router its type information. When the Vite plugin generates `routeTree.gen.ts`, it assembles all of those type-level strings into a union that powers the `<Link>` component's autocomplete and the `Route.useParams()` hook's return type.

`Route.useParams()` is how you read dynamic segments inside a file-route component. It returns `{ postId: string }` with no possibility of `undefined` or a wrong key name — the type is derived from the route path string you passed to `createFileRoute`.

### Nested layouts and Outlet

A layout route wraps child routes by rendering `<Outlet />` wherever it wants child content to appear:

```tsx
// src/routes/posts/_layout.tsx
import { createFileRoute, Outlet } from '@tanstack/react-router'

export const Route = createFileRoute('/posts/_layout')({
  component: PostsLayout,
})

function PostsLayout() {
  return (
    <div className="posts-shell">
      <PostsSidebar />
      <main>
        <Outlet />   {/* child route renders here */}
      </main>
    </div>
  )
}
```

Child routes nested under the layout file automatically render inside that `<Outlet />`. The root layout (`__root.tsx`) is the outermost shell — typically where you put nav, `<Outlet />` for the entire app, and any providers.

---

## The workflow (copy this)

1. **Install packages.**
   ```bash
   npm install @tanstack/react-router @tanstack/router-plugin
   npm install @tanstack/react-query react-error-boundary
   ```

2. **Wire the Vite plugin** (`vite.config.ts`). The router plugin must come before the React plugin.
   ```ts
   import { defineConfig } from 'vite'
   import react from '@vitejs/plugin-react'
   import { TanStackRouterVite } from '@tanstack/router-plugin/vite'

   export default defineConfig({
     plugins: [
       TanStackRouterVite(),   // generates src/routeTree.gen.ts
       react(),
     ],
   })
   ```

3. **Create the root route** (`src/routes/__root.tsx`). This is the outermost layout — add global nav, providers, and an `<Outlet />`.
   ```tsx
   import { createRootRouteWithContext, Link, Outlet } from '@tanstack/react-router'
   import type { QueryClient } from '@tanstack/react-query'

   interface RouterContext {
     queryClient: QueryClient
   }

   export const Route = createRootRouteWithContext<RouterContext>()({
     component: Root,
   })

   function Root() {
     return (
       <>
         <nav>
           <Link to="/">Home</Link>
           <Link to="/posts">Posts</Link>
         </nav>
         <Outlet />
       </>
     )
   }
   ```
   Using `createRootRouteWithContext` lets you inject a `QueryClient` into every route's loader context — you'll use this in L08.

4. **Create the index route** (`src/routes/index.tsx`).
   ```tsx
   import { createFileRoute } from '@tanstack/react-router'

   export const Route = createFileRoute('/')({
     component: () => <h1>Home</h1>,
   })
   ```

5. **Create a posts list route** (`src/routes/posts/index.tsx`).
   ```tsx
   import { createFileRoute, Link } from '@tanstack/react-router'
   import { usePrefetchQuery, useSuspenseQuery } from '@tanstack/react-query'
   import { Suspense } from 'react'
   import { ErrorBoundary } from 'react-error-boundary'
   import { fetchPosts, postsQueryOptions } from '../queries/posts'

   export const Route = createFileRoute('/posts/')({
     component: PostsPage,
   })

   // PostsPage renders in the already-mounted layout.
   // usePrefetchQuery fires before the Suspense boundary.
   function PostsPage() {
     usePrefetchQuery(postsQueryOptions())

     return (
       <ErrorBoundary fallback={<p>Failed to load posts.</p>}>
         <Suspense fallback={<p>Loading posts…</p>}>
           <PostsList />
         </Suspense>
       </ErrorBoundary>
     )
   }

   function PostsList() {
     const { data: posts } = useSuspenseQuery(postsQueryOptions())
     // data is Post[], never undefined — no optional chaining needed
     return (
       <ul>
         {posts.map(post => (
           <li key={post.id}>
             <Link to="/posts/$postId" params={{ postId: String(post.id) }}>
               {post.title}
             </Link>
           </li>
         ))}
       </ul>
     )
   }
   ```

6. **Create a post detail route** (`src/routes/posts/$postId.tsx`).
   ```tsx
   import { createFileRoute } from '@tanstack/react-router'
   import { useSuspenseQuery } from '@tanstack/react-query'
   import { Suspense } from 'react'
   import { ErrorBoundary } from 'react-error-boundary'
   import { postQueryOptions } from '../queries/posts'

   export const Route = createFileRoute('/posts/$postId')({
     component: PostDetailPage,
   })

   function PostDetailPage() {
     const { postId } = Route.useParams()   // typed: { postId: string }

     return (
       <ErrorBoundary fallback={<p>Post not found or failed to load.</p>}>
         <Suspense fallback={<p>Loading post…</p>}>
           <PostDetail postId={postId} />
         </Suspense>
       </ErrorBoundary>
     )
   }

   function PostDetail({ postId }: { postId: string }) {
     const { data: post } = useSuspenseQuery(postQueryOptions(postId))
     // post is Post, never undefined
     return (
       <article>
         <h1>{post.title}</h1>
         <p>{post.body}</p>
       </article>
     )
   }
   ```

7. **Define query option factories** (`src/queries/posts.ts`). Centralizing these lets both routes and loaders share identical cache keys.
   ```ts
   import { queryOptions } from '@tanstack/react-query'

   export interface Post {
     id: number
     title: string
     body: string
   }

   export const postsQueryOptions = () =>
     queryOptions({
       queryKey: ['posts'],
       queryFn: () =>
         fetch('https://jsonplaceholder.typicode.com/posts')
           .then(r => r.json()) as Promise<Post[]>,
       staleTime: 60_000,
     })

   export const postQueryOptions = (postId: string) =>
     queryOptions({
       queryKey: ['posts', postId],
       queryFn: () =>
         fetch(`https://jsonplaceholder.typicode.com/posts/${postId}`)
           .then(r => r.json()) as Promise<Post>,
       staleTime: 60_000,
     })
   ```

8. **Bootstrap the router** (`src/main.tsx`).
   ```tsx
   import { StrictMode } from 'react'
   import { createRoot } from 'react-dom/client'
   import { RouterProvider, createRouter } from '@tanstack/react-router'
   import { QueryClient, QueryClientProvider } from '@tanstack/react-query'
   import { routeTree } from './routeTree.gen'   // auto-generated

   const queryClient = new QueryClient()

   const router = createRouter({
     routeTree,
     context: { queryClient },   // injected into every route's context
   })

   // Register the router for type safety across the whole app
   declare module '@tanstack/react-router' {
     interface Register {
       router: typeof router
     }
   }

   createRoot(document.getElementById('root')!).render(
     <StrictMode>
       <QueryClientProvider client={queryClient}>
         <RouterProvider router={router} />
       </QueryClientProvider>
     </StrictMode>
   )
   ```

9. **Run the dev server** (`npm run dev`). The Vite plugin regenerates `routeTree.gen.ts` every time you add or rename a route file. You should not need to restart the server.

10. **Verify in the browser.** Navigate to `/posts`. You should see the `Loading posts…` fallback for a fraction of a second (or not at all if the cache is already warm), then the list. Navigate to a detail page. Navigate back — the list should appear instantly because the cache is still fresh.

---

## Produce the artifact

Build a mini blog reader with this exact structure:

```
src/
  queries/
    posts.ts          ← queryOptions factories (step 7)
  routes/
    __root.tsx        ← createRootRouteWithContext, nav, Outlet
    index.tsx         ← home splash
    posts/
      index.tsx       ← PostsPage: usePrefetchQuery + Suspense + PostsList
      $postId.tsx     ← PostDetailPage: Route.useParams + Suspense + PostDetail
  routeTree.gen.ts    ← generated; do not edit
  main.tsx            ← createRouter, QueryClientProvider, RouterProvider
vite.config.ts        ← TanStackRouterVite() before react()
```

The deliverable passes these manual checks:

- `<Link to="/posts/$postId" params={{ postId: "999" }} />` compiles. Changing `postId` to a key that does not exist on the params object causes a TypeScript error.
- `post.title` in `PostDetail` compiles without `?.`. TypeScript does not see `Post | undefined`.
- Navigating to `/posts/nonexistent` (a 404 from the API) shows the error boundary fallback instead of a blank screen.
- Opening React Query Devtools shows the `['posts']` and `['posts', postId]` cache entries populating as you navigate.

---

## Pitfalls

### Pitfall 1: Putting useSuspenseQuery outside a Suspense boundary

**Symptom:** `Error: useSuspenseQuery is not wrapped in a Suspense boundary.` (React development warning), or the entire page goes blank.

**Why:** `useSuspenseQuery` throws a Promise. If no `<Suspense>` is above it in the tree, React has nowhere to catch the throw and the render crashes.

**Fix:** Always wrap the component that calls `useSuspenseQuery` with `<Suspense fallback={...}>`. A convenient rule: the component that calls the hook should **not** be the same component that owns the `<Suspense>` tag. Split them (as the examples above do with `PostsPage` / `PostsList`).

### Pitfall 2: Missing ErrorBoundary — errors crash the whole app

**Symptom:** A failed network request produces an unhandled error and a white screen.

**Why:** `useSuspenseQuery` throws errors, not just Promises. Without an `<ErrorBoundary>`, nothing catches the thrown error.

**Fix:** Wrap every `<Suspense>` in an `<ErrorBoundary>` that sits **outside** the Suspense tag. The `react-error-boundary` package's `<ErrorBoundary fallback={...}>` is the simplest option.

### Pitfall 3: Forgetting to declare the module for type-safe Link

**Symptom:** `<Link to="/posts" />` compiles fine, but so does `<Link to="/doesnt-exist" />` — no error.

**Why:** Without the `declare module '@tanstack/react-router' { interface Register { router: typeof router } }` block in `main.tsx`, the router types are not globally registered and the `Link` component falls back to accepting any string.

**Fix:** Add the module declaration exactly as shown in step 8. It only needs to appear once in your app.

### Pitfall 4: routeTree.gen.ts out of date

**Symptom:** TypeScript errors about unknown route paths even though the file exists, or a newly created route file is not recognized.

**Why:** The Vite plugin regenerates the route tree on file saves during `npm run dev`, but if you created the file before starting the dev server, or if the watcher missed a save, the tree may be stale.

**Fix:** Save any route file while the dev server is running, or run `npx tsr generate` manually to force a regeneration.

### Pitfall 5: usePrefetchQuery placed inside the Suspense boundary

**Symptom:** The prefetch fires, but the waterfall still occurs — or the prefetch fires after the boundary has already suspended.

**Why:** If `usePrefetchQuery` is called inside a component that is already inside `<Suspense>`, it will not run until its parent's suspension resolves. The whole point is to fire it **before** React reaches the boundary.

**Fix:** Call `usePrefetchQuery` in the component that **owns** the `<Suspense>` tag, not inside it. In the example above, `usePrefetchQuery` is in `PostsPage` and `useSuspenseQuery` is in `PostsList` — `PostsPage` renders first, fires the fetch, and then renders `<Suspense><PostsList /></Suspense>`.

### Pitfall 6: Dynamic segment name mismatch

**Symptom:** `Route.useParams()` returns an object whose key does not match what you expected, or TypeScript complains about an unknown property.

**Why:** The param name comes from the file name. `$postId.tsx` produces `{ postId: string }`. If you rename the file to `$id.tsx`, the key becomes `id`. Using the old name `postId` is a TypeScript error.

**Fix:** Keep your file names and your code in sync. Let TypeScript guide you — if `Route.useParams().postId` errors, check the file name.

### Pitfall 7: Nesting Suspense boundaries without intending to

**Symptom:** The outer spinner never shows; only the inner spinner fires. Or you have more Suspense boundaries than you intended.

**Why:** React resolves Suspense at the **nearest** boundary. If you have `<Suspense>` inside a layout that already has `<Suspense>`, only the inner one catches the throw.

**Fix:** Audit your layout hierarchy. Generally, you want one coarse boundary per page (the page fallback) and optionally fine-grained inner boundaries for independent panels. Do not place boundaries by accident.

---

## Terms used

**`useSuspenseQuery`**
A TanStack Query v5 hook that uses React's Suspense protocol. It throws a Promise while data is loading (causing React to render the Suspense fallback) and throws an error if the fetch fails (causing the nearest ErrorBoundary to render). When it returns, `data` is typed as `T` — never `T | undefined`. Replaces the older `useQuery` + `suspense: true` option, which is deprecated in v5.

**`usePrefetchQuery`**
A TanStack Query v5 hook that fires a query fetch immediately on render without suspending or returning data. Used in a parent component before a `<Suspense>` boundary to ensure the cache is warm (or the fetch is in-flight) before the suspended component checks for it. Internally calls `queryClient.prefetchQuery`.

**Suspense boundary**
A `<React.Suspense fallback={...}>` element in the component tree. React renders the `fallback` while any descendant component is suspended (throwing a Promise), and resumes rendering the children once all promises settle.

**Error boundary**
A React component (typically class-based, or a library wrapper like `react-error-boundary`) that catches thrown errors from its descendant tree and renders a fallback UI instead of crashing. Required alongside Suspense when using `useSuspenseQuery`.

**File-based routing**
A routing convention where the folder/file structure under `src/routes/` directly maps to URL segments. TanStack Router's Vite plugin reads these files and generates a typed route tree automatically.

**`routeTree.gen.ts`**
The auto-generated TypeScript file that encodes your entire route structure as types. It is the source of truth for `Link` type-checking and `Route.useParams()` return types. You should not edit it manually — the Vite plugin owns it.

**`createFileRoute`**
A TanStack Router function called at the top of a route file. Its string argument (e.g., `'/posts/$postId'`) is the route path, and it returns a builder whose return value must be exported as `Route`. The string literal is what makes the type system aware of this route's params.

**`createRootRouteWithContext`**
A variant of `createRootRoute` that lets you inject a typed context object (e.g., `{ queryClient }`) into every loader and route in the tree. Prefer this over `createRootRoute` as soon as you need shared context.

**`<Outlet />`**
A TanStack Router component that marks where child routes should render inside a layout route. Analogous to `<Outlet />` in React Router.

**Dynamic segment**
A URL segment prefixed with `$` in a file name (e.g., `$postId.tsx`). TanStack Router maps this to a named parameter at runtime and types it via `Route.useParams()`.

**Pathless layout route**
A route file prefixed with `_` (e.g., `_layout.tsx`) that contributes a layout component to its child routes without adding a segment to the URL. Useful for grouping routes that share a visual shell without changing the URL structure.

**`queryOptions`**
A TanStack Query v5 utility that bundles `queryKey` + `queryFn` + options into a single object you can share between `useSuspenseQuery`, `usePrefetchQuery`, `queryClient.prefetchQuery`, and router loaders. Using it prevents query key drift between callers.

---

## Going deeper

This lesson established two pillars: declarative data presence via `useSuspenseQuery` and compile-time route safety via the generated route tree. The natural next step is to connect them more tightly.

Right now, data fetching begins when a component mounts. With TanStack Router's **loader** API, you can move the fetch trigger to **navigation time** — the router fires `queryClient.ensureQueryData` before the component even exists, so by the time the component mounts, the cache is already populated and `useSuspenseQuery` returns synchronously without ever suspending. This eliminates the spinner entirely on fast connections.

L08 — *Router Loaders and Search Params as Application State* — covers exactly this pattern: how to wire a router loader to the Query cache so data loads in parallel with code-splitting, and how to store filterable/sortable/pageable view state in URL search params instead of component state, making every view shareable and bookmarkable by default.
