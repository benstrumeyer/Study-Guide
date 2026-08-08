# Server Components and Full-App Architecture

> **The architect's rung**: Own the entire rendering model — from server-only trees and mutations through streaming, concurrency, and the client boundary — and justify every seam.

**Tier:** Master  ·  **Lesson handle:** Design and document the architecture for a real feature on an RSC-capable framework: decide server vs. client for each component, implement one mutation as a Server Action with optimistic UI via `useOptimistic`, stream the page with Suspense, and write behavior-focused tests for both a Client Component and the action. Produce an architecture decision record explaining every boundary.

---

## Intuition

Imagine a newspaper printing plant. The composing room (server) does the heavy work: pulling stories from archives, typesetting text, laying out pages. By the time the bundle hits your doorstep, most of the labor is already done — you receive the finished artifact, not the machinery that produced it.

React Server Components (RSC) work exactly like this. The "composing room" is your server: it can reach databases directly, read secrets from environment variables, and produce a complete description of the UI. What arrives in the browser is the *output* — a serialized tree of component descriptions — not the JavaScript that produced it. Client Components are the interactive inserts: letters to the editor, crossword puzzles, pull-out coupons — pieces that need to respond to the reader in real time.

The key insight that unlocks the whole model: **Server Components and Client Components are not competing; they compose.** A Server Component is the outer shell that fetches and structures data; a Client Component is the inner leaf that handles interaction. The server renders everything it can, draws a boundary at `'use client'`, and ships only the interactive parts as JavaScript bundles.

The second insight: **the 'use client' directive marks a boundary, not a component type.** Every file that imports it, and every file that imports *those* files, becomes client territory. It is a module-system fence, not a per-component flag.

---

## What's Actually Happening

### The RSC Protocol

When a browser requests a page, the framework (Next.js, or any RSC-capable router) runs the Server Component tree on the server. This produces a special wire format — sometimes called the RSC payload — that describes the UI as a serialized tree of elements. It is *not* HTML (though the framework also renders HTML from it for the initial response) and it is *not* JavaScript source. It is React's internal representation of what the tree looks like, ready to be reconciled on the client.

Client Components appear in this payload as *placeholders* with their props. The browser receives the payload, bootstraps the client runtime, and hydrates — filling in the placeholders with the JavaScript bundles for those Client Components. The Server Component tree itself never ships as JavaScript. That is why RSCs have zero bundle cost: their code is erased from the client payload at build time.

```mermaid
sequenceDiagram
    participant Browser
    participant Server
    participant Tree as Server Component Tree

    Browser->>Server: Request page
    Server->>Tree: Render tree
    Tree-->>Server: RSC payload (serialized tree, Client Component placeholders)
    Server-->>Browser: HTML + RSC payload
    Browser->>Browser: Bootstrap client runtime
    Browser->>Browser: Hydrate, fill placeholders with Client Component JS
```
*The Server Component tree's code never ships, only its rendered output and the placeholders for Client Components survive the trip.*

### The Component Taxonomy

| | Server Component | Client Component |
|---|---|---|
| Runs on | Server only (never in browser) | Browser (after hydration), also SSR'd on server |
| Can use | `async/await`, DB, secrets, `fs` | State, effects, event handlers, browser APIs |
| Bundle cost | Zero | Yes — ships as JS |
| Default in Next.js App Router | Yes | No — requires `'use client'` |
| Can render children that are... | Server or Client Components | Client Components only (or server-created slots passed as props) |

The last row deserves emphasis. A Server Component *can* render a Client Component — the framework handles the boundary. But a Client Component *cannot* import a Server Component. It can, however, receive a Server Component as a prop (a React element, already rendered). This is the "slot" pattern and it is how you keep large server-rendered subtrees inside an interactive client shell.

### Server Actions

A Server Action is an `async` function annotated with the `'use server'` directive (either at the top of a `'use server'` file, or inline). When called from the client, the framework serializes the arguments, sends them to the server over a built-in RPC channel, runs the function there, and returns the result. You write it like a plain function call; the network round-trip is invisible.

```ts
// app/actions/posts.ts
'use server';

import { revalidatePath } from 'next/cache';
import { db } from '@/lib/db';

export async function createPost(prevState: unknown, formData: FormData) {
  const title = formData.get('title') as string;
  if (!title || title.trim().length === 0) {
    return { error: 'Title is required' };
  }
  await db.post.create({ data: { title: title.trim() } });
  revalidatePath('/posts');
  return { error: null };
}
```

Several things to note:
- The function signature is `(prevState, formData)` when used with `useActionState`. `prevState` is whatever state value you last returned; `formData` is the browser's native `FormData` object.
- `revalidatePath` tells Next.js to invalidate the cache for a route, so the next render picks up the new data.
- The function lives in its own `'use server'` file, which prevents the implementation from being bundled into client code even if the file is accidentally imported.

### The Action Hooks (React 19)

**`useActionState`** is the primary form-state hook. It replaces the old `useState + loading boolean + onSubmit` ceremony.

```ts
const [state, formAction, isPending] = useActionState(createPost, { error: null });
```

- `state` — the last value returned by your action (or the initial value you pass as second argument).
- `formAction` — a function you pass to `<form action={formAction}>`. React wires the submission plumbing for you.
- `isPending` — `true` while the action is in flight.

**`useFormStatus`** gives any component *inside* a form access to the form's pending state without prop drilling. It must be called in a component that is a descendant of a `<form>` element whose `action` is a server action.

```ts
function SubmitButton() {
  const { pending } = useFormStatus();
  return <button disabled={pending}>{pending ? 'Saving…' : 'Save'}</button>;
}
```

**`useOptimistic`** lets you apply a temporary, speculative UI update immediately and roll it back if the server action fails.

```ts
const [optimisticPosts, addOptimisticPost] = useOptimistic(
  posts,                          // the real server-sourced list
  (currentPosts, newPost) => [newPost, ...currentPosts]  // reducer
);
```

You call `addOptimisticPost(newPost)` immediately on submission. The UI shows the new item instantly. When the server action resolves and the component re-renders with real data, `optimisticPosts` snaps to the confirmed list. If the action throws, the optimistic update evaporates automatically.

```mermaid
sequenceDiagram
    participant User
    participant Form as NewPostForm (Client)
    participant Action as createPost (Server Action)

    User->>Form: submit
    Form->>Form: addOptimisticPost(draft), UI shows draft now
    Form->>Action: formAction(formData)
    alt action succeeds
        Action-->>Form: confirmed data
        Form->>Form: optimisticPosts snaps to real list
    else action throws
        Action-->>Form: error
        Form->>Form: optimistic update evaporates
    end
```
*The draft appears before the server has confirmed anything, and quietly disappears if the action fails.*

### Streaming and Suspense on the Server

In an RSC framework, Suspense boundaries on the server trigger *streaming*: the framework flushes the initial HTML shell immediately, then streams chunks of HTML as each suspended subtree resolves. This means time-to-first-byte is immediate; slow data fetches do not block the entire page.

```tsx
// app/posts/page.tsx  (Server Component)
import { Suspense } from 'react';
import { PostList } from './PostList';
import { PostListSkeleton } from './PostListSkeleton';

export default function PostsPage() {
  return (
    <main>
      <h1>Posts</h1>
      <Suspense fallback={<PostListSkeleton />}>
        <PostList />   {/* async Server Component — triggers streaming */}
      </Suspense>
    </main>
  );
}
```

`PostList` is an `async` Server Component that `await`s a database query. The outer page HTML is sent to the browser immediately. When the query resolves, React streams the `<PostList>` HTML as an inline `<script>` that splices into the DOM. The user sees the skeleton, then the real content — without a client-side loading state or a `useEffect` fetch.

### The Rendering Spectrum

Modern React apps do not pick one rendering mode for everything. They compose:

| Mode | When to use |
|---|---|
| **Static** (build-time) | Marketing pages, docs — content that never changes per-request |
| **Server-rendered (dynamic)** | Personalized pages, auth-gated content, data that changes per-request |
| **Streaming** | Pages with slow data dependencies; show shell immediately, fill in later |
| **Client** | Highly interactive widgets that cannot be described statically |

Next.js routes are dynamic by default when they use dynamic APIs (cookies, headers, searchParams) and static otherwise. You can opt in to Partial Prerendering (PPR — check current Next.js docs for its stability status) which lets a single route have a static shell and streaming dynamic holes.

---

## The Workflow (Copy This)

This is the procedure for architecting any new feature in an RSC-capable framework.

**1. Map the data and interaction requirements.**
   For each piece of UI, ask two questions:
   - Does this component need to *react to user input* or read *browser-only APIs* (localStorage, window, event handlers)?
   - Does this component need to *fetch data* or access *server-only resources* (DB, secrets)?
   - Verify: nothing that answers yes to both questions exists. If it seems to, split it into a server fetcher + a client presenter.

```mermaid
flowchart TD
    Q1{"Needs user input or<br/>browser-only APIs?"}
    Q2{"Also needs to fetch data or<br/>access server-only resources?"}
    SC["Server Component"]
    CC["Client Component"]
    Split["Split it, server fetcher + client presenter"]

    Q1 -->|No| SC
    Q1 -->|Yes| Q2
    Q2 -->|No| CC
    Q2 -->|Yes| Split
```
*Answering yes to both questions is the one outcome the model does not allow, so the component gets split instead.*

**2. Draw the component tree with boundaries annotated.**
   Use a simple diagram or bulleted tree. Mark each node SC (Server Component) or CC (Client Component). Mark the `'use client'` fence explicitly — it propagates down through all imports.

**3. Identify mutations and design Server Actions.**
   For each user action that writes data:
   - Write the action in a `'use server'` file.
   - Signature: `(prevState, formData) => newState`.
   - Decide what to `revalidatePath`/`revalidateTag` after success.

**4. Add optimistic updates where latency matters.**
   Wrap the relevant list or value in `useOptimistic`. Call the optimistic update *before* `await`ing the action. The pattern:
   ```
   startTransition(() => {
     addOptimisticPost(draft);
     formAction(formData);
   });
   ```

**5. Place Suspense boundaries strategically.**
   Wrap each async Server Component in a `<Suspense fallback={<Skeleton />}>`. Coarse boundaries (one per page) ship faster but show less content. Fine-grained boundaries (one per widget) show more content faster but add complexity. Start coarse; refine when you have real performance data.

**6. Write an Architecture Decision Record (ADR).**
   For each `'use client'` boundary and each Server Action, document: *Why is this here? What would break if we moved it?* This is the deliverable that proves mastery.

**7. Write behavior-focused tests.**
   - For Client Components: React Testing Library, test what the user sees and does.
   - For Server Actions: unit-test the function directly (it is just an async function).
   - For integration: use Playwright or a framework-specific test harness to test the full round-trip.

---

## Produce the Artifact

Below is a complete, working architecture for a "Post Feed with Add Post" feature. Study the structure before filling in your own domain.

### Directory layout

```
app/
  posts/
    page.tsx            ← Server Component (route entry)
    PostList.tsx        ← async Server Component (fetches posts)
    PostListSkeleton.tsx← pure presentational, no data
    NewPostForm.tsx     ← 'use client' (handles form interaction)
    SubmitButton.tsx    ← 'use client' (reads useFormStatus)
  actions/
    posts.ts            ← 'use server' (createPost action)
lib/
  db.ts                 ← database client (never imported by client files)
__tests__/
  NewPostForm.test.tsx  ← RTL behavior tests
  posts.action.test.ts  ← unit tests for the action
```

### `app/actions/posts.ts` — Server Action

```ts
'use server';

import { revalidatePath } from 'next/cache';
import { db } from '@/lib/db';

export type PostActionState = {
  error: string | null;
};

export async function createPost(
  prevState: PostActionState,
  formData: FormData
): Promise<PostActionState> {
  const title = (formData.get('title') as string)?.trim();

  if (!title) {
    return { error: 'Title cannot be empty.' };
  }
  if (title.length > 200) {
    return { error: 'Title must be 200 characters or fewer.' };
  }

  await db.post.create({ data: { title, createdAt: new Date() } });
  revalidatePath('/posts');
  return { error: null };
}
```

### `app/posts/page.tsx` — Route Entry (Server Component)

```tsx
import { Suspense } from 'react';
import { PostList } from './PostList';
import { PostListSkeleton } from './PostListSkeleton';
import { NewPostForm } from './NewPostForm';

export default function PostsPage() {
  return (
    <main className="max-w-2xl mx-auto p-6">
      <h1 className="text-2xl font-bold mb-4">Posts</h1>
      <NewPostForm />
      <Suspense fallback={<PostListSkeleton />}>
        <PostList />
      </Suspense>
    </main>
  );
}
```

### `app/posts/PostList.tsx` — Async Server Component

```tsx
import { db } from '@/lib/db';

export async function PostList() {
  // This await happens on the server. The browser never sees this code.
  const posts = await db.post.findMany({
    orderBy: { createdAt: 'desc' },
    take: 50,
  });

  if (posts.length === 0) {
    return <p className="text-gray-500">No posts yet. Add one above.</p>;
  }

  return (
    <ul className="mt-4 space-y-2">
      {posts.map((post) => (
        <li key={post.id} className="border rounded p-3">
          {post.title}
        </li>
      ))}
    </ul>
  );
}
```

### `app/posts/NewPostForm.tsx` — Client Component with Optimistic UI

```tsx
'use client';

import { useActionState, useOptimistic, startTransition, useRef } from 'react';
import { createPost, type PostActionState } from '@/app/actions/posts';
import { SubmitButton } from './SubmitButton';

// A local shape for optimistic items (no DB id yet)
type OptimisticPost = { id: string; title: string; pending: boolean };

const initialState: PostActionState = { error: null };

export function NewPostForm() {
  const [state, formAction, isPending] = useActionState(createPost, initialState);
  const [optimisticPosts, addOptimisticPost] = useOptimistic<
    OptimisticPost[],
    string
  >([], (current, title) => [
    ...current,
    { id: crypto.randomUUID(), title, pending: true },
  ]);
  const formRef = useRef<HTMLFormElement>(null);

  function handleSubmit(formData: FormData) {
    const title = (formData.get('title') as string)?.trim();
    if (!title) return;

    startTransition(() => {
      addOptimisticPost(title);
      formAction(formData);
      formRef.current?.reset();
    });
  }

  return (
    <div>
      <form ref={formRef} action={handleSubmit} className="flex gap-2 mb-4">
        <input
          name="title"
          type="text"
          placeholder="Post title…"
          className="flex-1 border rounded px-3 py-2"
          aria-label="Post title"
        />
        <SubmitButton />
      </form>

      {state.error && (
        <p role="alert" className="text-red-600 text-sm mb-2">
          {state.error}
        </p>
      )}

      {/* Optimistic list — shown while the action is in flight */}
      {optimisticPosts.length > 0 && (
        <ul className="mt-2 space-y-1">
          {optimisticPosts.map((post) => (
            <li
              key={post.id}
              className="border rounded p-3 opacity-60 italic"
              aria-label={`Saving: ${post.title}`}
            >
              {post.title}
            </li>
          ))}
        </ul>
      )}
    </div>
  );
}
```

### `app/posts/SubmitButton.tsx` — Client Component

```tsx
'use client';

import { useFormStatus } from 'react-dom';

export function SubmitButton() {
  const { pending } = useFormStatus();
  return (
    <button
      type="submit"
      disabled={pending}
      className="bg-blue-600 text-white px-4 py-2 rounded disabled:opacity-50"
    >
      {pending ? 'Adding…' : 'Add Post'}
    </button>
  );
}
```

Note: `useFormStatus` is imported from `react-dom`, not `react`. This is intentional — check the current React docs for the exact import path.

### `__tests__/NewPostForm.test.tsx` — Behavior-Focused Tests

```tsx
import { render, screen, waitFor } from '@testing-library/react';
import userEvent from '@testing-library/user-event';
import { NewPostForm } from '@/app/posts/NewPostForm';

// Mock the server action
jest.mock('@/app/actions/posts', () => ({
  createPost: jest.fn(),
}));
import { createPost } from '@/app/actions/posts';

describe('NewPostForm', () => {
  beforeEach(() => {
    (createPost as jest.Mock).mockResolvedValue({ error: null });
  });

  it('renders the input and submit button', () => {
    render(<NewPostForm />);
    expect(screen.getByLabelText(/post title/i)).toBeInTheDocument();
    expect(screen.getByRole('button', { name: /add post/i })).toBeInTheDocument();
  });

  it('shows an optimistic item immediately on submit', async () => {
    const user = userEvent.setup();
    render(<NewPostForm />);

    await user.type(screen.getByLabelText(/post title/i), 'Hello RSC');
    await user.click(screen.getByRole('button', { name: /add post/i }));

    // The optimistic item appears before the server responds
    expect(await screen.findByText('Hello RSC')).toBeInTheDocument();
  });

  it('shows an error message when the action returns one', async () => {
    (createPost as jest.Mock).mockResolvedValue({ error: 'Title cannot be empty.' });
    const user = userEvent.setup();
    render(<NewPostForm />);

    // Submit with empty title (browser validation bypassed in tests)
    await user.click(screen.getByRole('button', { name: /add post/i }));

    expect(await screen.findByRole('alert')).toHaveTextContent('Title cannot be empty.');
  });
});
```

### `__tests__/posts.action.test.ts` — Server Action Unit Tests

```ts
import { createPost } from '@/app/actions/posts';

// Mock the DB and revalidatePath
jest.mock('@/lib/db', () => ({
  db: { post: { create: jest.fn() } },
}));
jest.mock('next/cache', () => ({ revalidatePath: jest.fn() }));

import { db } from '@/lib/db';
import { revalidatePath } from 'next/cache';

describe('createPost action', () => {
  function makeFormData(title: string) {
    const fd = new FormData();
    fd.append('title', title);
    return fd;
  }

  it('returns an error for an empty title', async () => {
    const result = await createPost({ error: null }, makeFormData(''));
    expect(result.error).toMatch(/cannot be empty/i);
    expect(db.post.create).not.toHaveBeenCalled();
  });

  it('creates a post and revalidates for a valid title', async () => {
    (db.post.create as jest.Mock).mockResolvedValue({});
    const result = await createPost({ error: null }, makeFormData('Hello'));
    expect(result.error).toBeNull();
    expect(db.post.create).toHaveBeenCalledWith(
      expect.objectContaining({ data: expect.objectContaining({ title: 'Hello' }) })
    );
    expect(revalidatePath).toHaveBeenCalledWith('/posts');
  });
});
```

### Architecture Decision Record (ADR)

```markdown
# ADR-001: Post Feed Server/Client Boundary

## Status: Accepted

## Context
We are building a Post Feed feature: a list of posts fetched from a database,
plus a form to add new posts. We must decide which components run on the server
and which require client JavaScript.

## Decisions

### PostList → Server Component
**Rationale**: PostList only needs to read data and render HTML.
It accesses the database directly, avoiding a REST round-trip and keeping
the DB client out of the browser bundle.
**Consequence**: PostList cannot hold local state or use effects. That is acceptable
because it has none of those requirements.

### NewPostForm → Client Component ('use client')
**Rationale**: The form needs useActionState, useOptimistic, and useRef —
all hooks that require client-side React state machinery. The 'use client'
boundary is placed here, not higher, to keep the maximum possible tree on the server.
**Consequence**: NewPostForm and its imports (SubmitButton) are bundled as JS.
PostList, which is imported by the Server Component page, is NOT affected.

### SubmitButton → Client Component
**Rationale**: useFormStatus requires the component to be a descendant of a form
with a server action, and it is a client-only hook.
**Consequence**: This is a tiny component (~10 lines); the bundle cost is negligible.

### createPost → Server Action ('use server' file)
**Rationale**: The mutation writes to the database and must invalidate the Next.js
cache (revalidatePath). Both operations are server-only. Putting it in a 'use server'
file ensures the DB client and any secrets are never included in client bundles.
**Consequence**: The action is called via RPC from the client. Network latency applies;
we mitigate it with useOptimistic.

### Suspense boundary around PostList
**Rationale**: PostList awaits a DB query. Without a Suspense boundary, the entire
page would block until the query resolves. With it, the shell (h1 + NewPostForm)
streams immediately; PostList streams in when the query finishes.
**Consequence**: Users see actionable UI (the form) instantly, even on slow queries.

## Alternatives Rejected
- **All client**: PostList could fetch via useEffect/SWR. Rejected because it adds
  a client round-trip, exposes the DB URL or requires an extra API route, and ships
  more JS.
- **All server, no optimistic UI**: Simpler, but the form submission would feel
  laggy on slow connections. Rejected for UX reasons on a mutation-heavy feature.
```

---

## Pitfalls

**Pitfall 1: Importing a Server Component inside a Client Component.**
This is a module-system violation. The bundler will either error or silently pull the server code into the client bundle (potentially leaking secrets). The fix: pass server-rendered content as a `children` or named prop — a React element created by the server.

```tsx
// WRONG — imports a Server Component inside a 'use client' file
import { PostList } from './PostList'; // PostList is a Server Component
export function Shell() { return <div><PostList /></div>; }

// RIGHT — PostList is created on the server, passed as a slot
// In the Server Component:
<Shell><PostList /></Shell>
// In the Client Component:
export function Shell({ children }) { return <div>{children}</div>; }
```

**Pitfall 2: Putting `'use server'` directly inside a Client Component file.**
Inline `'use server'` in a `.tsx` file that also has `'use client'` does not work as you expect. Create a separate `actions/` file that starts with `'use server'` at the top level.

**Pitfall 3: Using `useFormStatus` outside a `<form>` with a server action.**
`useFormStatus` reads the status of the *nearest ancestor form*. If that form's `action` is a plain JS function (not a server action), the `pending` flag never changes. Verify the wiring: form `action` must be the `formAction` from `useActionState` or a direct server action reference.

**Pitfall 4: Forgetting `revalidatePath` / `revalidateTag` after a mutation.**
Server Actions complete without error, but the UI shows stale data. The fix is to call `revalidatePath('/the/route')` or `revalidateTag('posts')` at the end of a successful action. In Next.js, this tells the cache to discard the cached render for that route so the next request gets fresh data.

**Pitfall 5: Overly coarse Suspense boundaries.**
Wrapping the entire page in a single Suspense boundary means the fallback covers everything, and the user sees a skeleton for the full page until the slowest query resolves. Instead, place Suspense around each data-dependent component independently, so fast sections appear immediately while slow ones load.

**Pitfall 6: Calling `useOptimistic` without `startTransition`.**
Optimistic updates are a *concurrent* feature. If you call `addOptimisticPost` outside a transition, React may not schedule it correctly relative to the pending action. Always wrap the pair — `addOptimisticPost(...)` and the `formAction(...)` call — inside `startTransition`.

**Pitfall 7: Testing Server Components with React Testing Library.**
RTL renders in a jsdom environment, which does not support the RSC protocol or the `async` Server Component model. Do not attempt to render async Server Components in RTL. Instead:
- Test the *data-fetching logic* (your DB calls) as plain async unit tests.
- Test *Client Components* (the interactive parts) with RTL, mocking the server action.
- Test *full pages* end-to-end with Playwright or a similar tool.

**Pitfall 8: Assuming `useOptimistic` replaces server state.**
`useOptimistic` produces a *temporary overlay*. Once the action completes and the component re-renders with fresh data from `revalidatePath`, the optimistic state is discarded. If the action fails, the overlay also disappears — but the error state from `useActionState` will be populated. Design your UI to handle both paths.

---

## Terms Used

**React Server Component (RSC)** — A React component that runs exclusively on the server. It can `await` data directly, access secrets and the file system, and has zero JavaScript bundle cost on the client.

**Client Component** — A React component that runs in the browser (and is also SSR'd on the first request). Marked by `'use client'` at the top of the file. Can use hooks, event handlers, and browser APIs.

**`'use client'` directive** — A module-system boundary marker. Any file with this directive at the top, and any file that imports from it, becomes client territory — bundled as JavaScript and shipped to the browser.

**`'use server'` directive** — Marks a file (or individual async function) as containing Server Actions. The implementation is never bundled into client code. Functions exported from `'use server'` files are callable from the client via RPC.

**Server Action** — An async function marked with `'use server'` that runs on the server and is invocable from client code. Used for mutations: creating, updating, or deleting data.

**RSC Payload** — The serialized wire format produced by React's server renderer. Describes the component tree as data, not JavaScript. Sent to the browser for hydration.

**`useActionState`** — A React 19 hook that manages form state for an action. Returns `[state, formAction, isPending]`. The action receives `(prevState, formData)`.

**`useFormStatus`** — A hook (imported from `react-dom`) that returns the `pending` state of the nearest ancestor form whose `action` is a Server Action. Must be called in a component *inside* the form.

**`useOptimistic`** — A React 19 hook that applies a temporary speculative update to a piece of state while an action is in flight. Returns `[optimisticValue, addOptimistic]`.

**`revalidatePath`** — A Next.js cache-invalidation function called inside Server Actions. Tells Next.js to discard the cached render for a given path so the next request fetches fresh data.

**Suspense boundary (server)** — A `<Suspense>` element that, on the server, triggers streaming: the fallback is sent immediately, and the resolved content is streamed as a subsequent HTML chunk.

**Streaming** — The HTTP technique (chunked transfer) used by RSC frameworks to send the initial HTML shell immediately, then flush additional content as async components resolve.

**Partial Prerendering (PPR)** — A Next.js experimental feature (check current docs for stability) that allows a single route to have a static shell and dynamic streaming holes, combining build-time performance with runtime personalization.

**Architecture Decision Record (ADR)** — A short document that records a significant architectural choice: what was decided, why, what alternatives were rejected, and what consequences follow.

**Hydration** — The process by which the client React runtime takes over a server-rendered HTML page, attaching event handlers and restoring interactive state. After hydration, the page behaves as a standard client-side React app.

---

## Going Deeper

**What to study next:**

- **Partial Prerendering** — Check the Next.js documentation for its current stability status; when stable, it unifies static and streaming rendering into a single mental model.
- **React's `use` hook** — Lets you read a Promise or Context inside any component, including conditionally, unlocking more flexible data-access patterns than `useEffect`.
- **Caching layers in Next.js** — `fetch` caching, Data Cache, `unstable_cache`, and `revalidateTag` form a layered cache system. Understanding it prevents stale-data bugs and unlocks aggressive performance optimizations.
- **Playwright for full-stack tests** — Once you have RSC pages, end-to-end tests are the most reliable way to verify streaming, optimistic updates, and server/client composition together.
- **The `'use cache'` directive** — An emerging Next.js API (verify current status in docs) for fine-grained memoization of server-side work, more powerful than `fetch` caching alone.

**Bridge to what comes after this curriculum:**
You have now traversed the full React stack from JSX (L1) to full-app architecture (L10). The remaining frontier is the *ecosystem* layer: how RSC integrates with query libraries (TanStack Query's server-prefetch patterns), ORMs, auth systems, and deployment platforms. Each of those is a domain unto itself — but every one of them assumes exactly the mental model you built across these ten lessons. You know how React works. Now you can evaluate any tool by asking: where does it sit in the render pipeline, and does it respect the boundaries?

---

*Factual note: React 19 is the version that stabilized `useActionState`, `useFormStatus`, `useOptimistic`, and first-class Server Actions support. Next.js 15 is the primary reference implementation of the App Router with these features. Always consult [react.dev](https://react.dev) and [nextjs.org/docs](https://nextjs.org/docs) for the current API surface — this space moves quickly.*
