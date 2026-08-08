# Mutations with Server Actions
> **Forms that work everywhere, trust nothing**: build full read/write apps without an API layer — but treat every action like a public endpoint.

**Tier:** Intermediate  ·  **Lesson handle:** Build a create-and-list feature (add a todo) backed entirely by a Server Action: the form works without client JS, shows a pending state, surfaces validation errors, and applies an optimistic update. Then name the authorization checks the action needs and why.

---

## Intuition

Picture a restaurant. The dining room is your browser — it's where customers sit, look at menus, and place orders. The kitchen is your server — it's where the actual work happens: ingredients are checked, food is cooked, plates go out.

Before Server Actions, the only way to send an order from dining room to kitchen was to write a full waiter's script: define an API route, give it a URL, wire up a `fetch` call on the client, handle loading states, handle errors, update local state. Every mutation needed the same boilerplate skeleton.

Server Actions collapse that. You write a function that lives in the kitchen, mark it `"use server"`, and the framework handles the delivery mechanism — the function call on the client becomes an HTTP POST under the hood, but you never see the wire. You just call `addTodo(formData)` and trust the plumbing.

The catch: the kitchen is still the kitchen. Anyone with a network scanner can figure out what dishes are on the menu and try to order off-menu. Your Server Actions are publicly reachable POST endpoints — the framework creates stable IDs for them and exposes those IDs to the client. If your action updates a database row, a malicious user can call it directly with crafted inputs. Authentication checks, authorization checks, and input validation are not optional decoration. They are the lock on the kitchen door.

---

## What's actually happening

### The "use server" directive

`"use server"` is a build-time hint to the Next.js compiler. When the compiler sees it, it:

1. Removes the function body from the client bundle entirely.
2. Generates a stable (but non-deterministic and non-guessable) ID for the function — Next.js 15 recalculates these IDs between builds to make enumeration harder.
3. Replaces any client-side reference to the function with a stub that sends an HTTP POST to Next.js's internal action endpoint, passing the ID and the serialized arguments.

The directive can be placed at the **top of a file** (making every export in that file a Server Action) or at the **top of an async function body** (making just that one function a Server Action, valid only inside a Server Component file).

```mermaid
sequenceDiagram
    participant Browser
    participant Next as Next.js Action Endpoint
    participant Action as addTodo Server Action
    participant DB

    Browser->>Next: POST form data, action ID plus FormData
    Next->>Action: invoke addTodo(prevState, formData)
    Action->>Action: auth check, then input validation
    Action->>DB: insert todo row scoped to session user
    DB-->>Action: row created
    Action->>Next: revalidatePath, then return new state
    Next-->>Browser: stream updated state and refreshed UI
```
*The function call you write is a real HTTP POST under the hood — the compiler hides the wire, not the risk.*

```ts
// actions/todos.ts  — file-level directive
"use server";

export async function addTodo(prevState: State, formData: FormData) { ... }
```

```tsx
// app/page.tsx — inline directive inside a Server Component
export default function Page() {
  async function deleteTodo(id: string) {
    "use server";
    // ...
  }
  return <button formAction={deleteTodo}>Delete</button>;
}
```

### The action prop and progressive enhancement

HTML `<form>` has always had an `action` attribute that points to a URL. React 19 extended the `action` prop to accept a function. Next.js piggybacks on this: when you pass a Server Action as `action`, the form works via a real HTTP POST even before JavaScript loads — that's progressive enhancement. Once JS hydrates, React takes over and handles the submission without a full page reload.

```tsx
<form action={addTodo}>
  <input name="text" />
  <button type="submit">Add</button>
</form>
```

No `onSubmit`. No `fetch`. No state for the value. The form is functional the moment HTML renders.

### useActionState — the state manager

`useActionState` (imported from `react`) is the hook that connects a Server Action to React state. It wraps the action so that:

- The action receives `(prevState, formData)` instead of just `(formData)`.
- After each invocation, the returned state is updated with whatever the action returned.
- A third return value gives you an inline `isPending` boolean.

```ts
const [state, formAction, isPending] = useActionState(addTodo, initialState);
```

`state` starts as `initialState`. After each form submission, it becomes the return value of `addTodo`. Your action returns structured data — errors, messages, updated records — and `state` makes them available to render.

Because `useActionState` is a hook, you must call it in a Client Component (`"use client"`). The Server Action itself stays on the server. This is the standard split: a thin client wrapper handles UI state; the heavy logic stays server-side.

### useFormStatus — the pending indicator

`useFormStatus` (imported from `react-dom`) reads the pending state of the nearest ancestor `<form>`. It must live in a component that is a **child** of the form — not in the same component that renders the form.

```tsx
// SubmitButton.tsx
"use client";
import { useFormStatus } from "react-dom";

export function SubmitButton() {
  const { pending } = useFormStatus();
  return (
    <button type="submit" disabled={pending}>
      {pending ? "Adding…" : "Add Todo"}
    </button>
  );
}
```

The reason for the child constraint: `useFormStatus` hooks into React's form context, which is only available below the `<form>` element in the tree.

### useOptimistic — instant feedback

`useOptimistic` (imported from `react`) lets you show a speculative UI update immediately, before the server responds. If the server action fails, React automatically rolls back to the real state.

```ts
const [optimisticTodos, addOptimisticTodo] = useOptimistic(
  todos,
  (currentTodos, newText: string) => [
    ...currentTodos,
    { id: "optimistic", text: newText, pending: true },
  ]
);
```

You call `addOptimisticTodo("Buy milk")` inside a `startTransition` wrapper — that signals to React that this is a non-urgent update that can be interrupted — and your list immediately shows the new item with a "pending" marker while the real request is in flight.

### The security model: actions are POST endpoints

This is the most important mental model in the lesson. No matter how the action is invoked — through a form, a button click, or a direct `fetch` — it is a publicly reachable HTTP POST endpoint. The client-side ID that React uses to route to your action is embedded in the JavaScript bundle. Anyone can extract it and call it directly with arbitrary payloads.

The practical consequences:

- **Never trust `formData` values without validation.** A user can submit any field with any value.
- **Never skip auth checks.** Just because the form is only shown to logged-in users doesn't mean only logged-in users can hit the action.
- **Never assume the caller owns the resource.** If the action edits `todoId`, verify that the authenticated user owns that todo before touching the database.
- **Always validate on the server, even if you validate on the client too.** Client-side validation is UX; server-side validation is security.

Next.js 15 made unused action IDs harder to enumerate (non-deterministic, recalculated between builds), but this is defense-in-depth, not a replacement for proper auth.

---

## The workflow (copy this)

The following steps build a complete create-and-list todo feature from scratch.

**1. Create an actions file with the "use server" directive.**

This file is the server boundary. It holds all mutating logic for this feature.

**2. Define the action with the correct signature for useActionState.**

The signature is `async function action(prevState: State, formData: FormData): Promise<State>`. The `prevState` parameter is required even if you don't use it — `useActionState` always passes it.

**3. Validate inputs inside the action.**

Parse `formData`, run validation (Zod is the standard choice), and return an error state if validation fails. Do not throw; return.

**4. Run auth and authorization checks.**

Call your session/auth helper. If not authenticated, return an error state or throw a redirect. If the operation is resource-scoped, verify ownership.

**5. Perform the mutation.**

Insert into DB, call an external API, write a file — whatever the operation requires.

**6. Revalidate the cache.**

Call `revalidatePath` or `revalidateTag` so that the next render of the list shows fresh data. (Cache revalidation is covered fully in L07–L08; for now, treat `revalidatePath("/")` as the "refresh the page" knob.)

**7. Return a success state.**

The return value becomes `state` in `useActionState`. Return structured data: `{ error: null, message: "Added!" }`.

**8. Build the Client Component wrapper.**

Mark it `"use client"`. Call `useActionState(addTodo, initialState)`. Pass `formAction` as the form's `action` prop.

**9. Render errors and messages from state.**

`state.error` and `state.message` are available after each submission.

**10. Extract a SubmitButton child component using useFormStatus.**

Keep pending logic out of the main form component.

**11. Add useOptimistic for instant list updates (optional but professional).**

Wrap the list in a `startTransition` + `addOptimisticTodo` call inside the form's submit handler.

---

## Produce the artifact

The following is a complete, working implementation. Read it in order — each section builds on the last.

### File structure

```
app/
  todos/
    page.tsx          ← Server Component: fetches list, renders form
actions/
  todos.ts            ← Server Actions file
components/
  todo-form.tsx       ← Client Component: useActionState, useOptimistic
  submit-button.tsx   ← Client Component: useFormStatus
```

---

### `actions/todos.ts`

```ts
"use server";

import { revalidatePath } from "next/cache";
import { z } from "zod";
import { auth } from "@/lib/auth"; // your auth helper
import { db } from "@/lib/db";    // your DB client

// The shape of state flowing between server and client
export type TodoActionState = {
  error: string | null;
  message: string | null;
};

const AddTodoSchema = z.object({
  text: z.string().min(1, "Todo text is required").max(200, "Too long"),
});

export async function addTodo(
  prevState: TodoActionState,
  formData: FormData
): Promise<TodoActionState> {
  // 1. Auth check — always first
  const session = await auth();
  if (!session?.user?.id) {
    return { error: "You must be signed in to add todos.", message: null };
  }

  // 2. Validate inputs
  const raw = { text: formData.get("text") };
  const parsed = AddTodoSchema.safeParse(raw);
  if (!parsed.success) {
    return {
      error: parsed.error.errors[0].message,
      message: null,
    };
  }

  // 3. Perform the mutation — scoped to the authenticated user
  try {
    await db.todo.create({
      data: {
        text: parsed.data.text,
        userId: session.user.id, // always scope writes to the owner
      },
    });
  } catch (e) {
    return { error: "Failed to save todo. Please try again.", message: null };
  }

  // 4. Revalidate so the list re-renders with fresh data
  revalidatePath("/todos");

  return { error: null, message: "Todo added!" };
}
```

**Why is auth first?** If you validate inputs before checking auth, you're doing work — and potentially logging or touching infrastructure — for unauthenticated callers. Auth first short-circuits immediately.

**Why return instead of throw on error?** `useActionState` is designed around return values. Throwing causes an unhandled error boundary unless you explicitly handle it. For expected error conditions (validation failures, auth failures), return a structured error state.

---

### `components/submit-button.tsx`

```tsx
"use client";

import { useFormStatus } from "react-dom";

export function SubmitButton() {
  const { pending } = useFormStatus();

  return (
    <button
      type="submit"
      disabled={pending}
      aria-busy={pending}
      className="px-4 py-2 bg-blue-600 text-white rounded disabled:opacity-50"
    >
      {pending ? "Adding…" : "Add Todo"}
    </button>
  );
}
```

This component is tiny on purpose. `useFormStatus` only reports the state of the nearest ancestor form, so this component must be rendered *inside* the `<form>` tag — which it will be when used from `TodoForm`.

---

### `components/todo-form.tsx`

```tsx
"use client";

import { useActionState, useOptimistic, startTransition } from "react";
import { addTodo, type TodoActionState } from "@/actions/todos";
import { SubmitButton } from "./submit-button";

type Todo = { id: string; text: string };

const initialState: TodoActionState = { error: null, message: null };

export function TodoForm({ initialTodos }: { initialTodos: Todo[] }) {
  const [state, formAction] = useActionState(addTodo, initialState);

  // useOptimistic: shows speculative additions before the server confirms
  const [optimisticTodos, addOptimisticTodo] = useOptimistic(
    initialTodos,
    (current: Todo[], newText: string) => [
      ...current,
      { id: `optimistic-${Date.now()}`, text: newText },
    ]
  );

  function handleAction(formData: FormData) {
    const text = formData.get("text") as string;
    if (text?.trim()) {
      // Wrap in startTransition so React treats the optimistic update
      // as non-urgent and can interrupt it if needed
      startTransition(() => {
        addOptimisticTodo(text);
      });
    }
    // Kick off the real server action
    formAction(formData);
  }

  return (
    <div>
      {/* The todo list — shows optimistic items immediately */}
      <ul className="mb-4 space-y-1">
        {optimisticTodos.map((todo) => (
          <li key={todo.id} className="text-gray-800">
            {todo.text}
          </li>
        ))}
      </ul>

      {/* The form — works without JS via the action prop */}
      <form action={handleAction} className="flex gap-2">
        <input
          name="text"
          type="text"
          placeholder="What needs doing?"
          required
          className="border rounded px-3 py-2 flex-1"
        />
        <SubmitButton />
      </form>

      {/* Error and success feedback from the server */}
      {state.error && (
        <p role="alert" className="mt-2 text-red-600 text-sm">
          {state.error}
        </p>
      )}
      {state.message && (
        <p role="status" className="mt-2 text-green-600 text-sm">
          {state.message}
        </p>
      )}
    </div>
  );
}
```

Note the `action={handleAction}` pattern. When you need both optimistic updates and the server action, you define a wrapper function that fires the optimistic update and then delegates to `formAction`. This keeps progressive enhancement: without JS, the `<form>` falls back to a real POST because Next.js wraps the action in a URL-backed handler.

---

### `app/todos/page.tsx`

```tsx
import { db } from "@/lib/db";
import { auth } from "@/lib/auth";
import { redirect } from "next/navigation";
import { TodoForm } from "@/components/todo-form";

export default async function TodosPage() {
  const session = await auth();
  if (!session?.user?.id) redirect("/login");

  const todos = await db.todo.findMany({
    where: { userId: session.user.id },
    orderBy: { createdAt: "desc" },
  });

  return (
    <main className="max-w-lg mx-auto p-8">
      <h1 className="text-2xl font-bold mb-6">My Todos</h1>
      <TodoForm initialTodos={todos} />
    </main>
  );
}
```

The page is a Server Component. It fetches data, checks auth at the page level (good for UX — bounce early), and passes the data down to the Client Component as a prop. The Client Component renders the list optimistically and handles the form.

---

### The authorization checklist (name these and know why)

Every Server Action that touches user data should pass this checklist:

| Check | Why it matters |
|---|---|
| **Is the caller authenticated?** | Unauthenticated callers can hit the action endpoint directly. |
| **Does the caller own the resource?** | An authenticated user can submit `todoId=abc123` even if `abc123` belongs to another user. Always filter DB queries by `userId: session.user.id`. |
| **Is the input in bounds?** | Without length limits, a caller can send a 10 MB string. Validate with schema, not just `if (!text)`. |
| **Is the operation rate-limited?** | Actions are POST endpoints — they can be hammered in a loop. Consider rate limiting at the edge or middleware layer. |
| **Is the action idempotent or does it matter?** | Double-submitting a form creates two todos. If that's a problem, add deduplication (a unique key, a nonce). |

---

## Pitfalls

### Pitfall 1: Forgetting the prevState parameter

`useActionState` always calls your action with `(prevState, formData)`. If you define the action as `(formData: FormData)`, the `formData` parameter will actually receive `prevState`, and the real `FormData` will be silently ignored.

**Fix:** Always define the action signature as `async function action(prevState: State, formData: FormData)`. Even if you don't use `prevState`, the parameter must be there.

---

### Pitfall 2: Using useFormStatus in the same component as the form

```tsx
// WRONG — useFormStatus is called in the same component that renders <form>
function MyForm() {
  const { pending } = useFormStatus(); // always returns { pending: false }
  return (
    <form action={myAction}>
      <button disabled={pending}>Submit</button>
    </form>
  );
}
```

`useFormStatus` reads context from an ancestor form. The component that *renders* the form is not inside the form's context.

**Fix:** Extract the button into a child component (`<SubmitButton>`) and call `useFormStatus` there.

---

### Pitfall 3: Throwing instead of returning on expected errors

```ts
// RISKY — throws bypass the useActionState state flow
if (!parsed.success) {
  throw new Error("Validation failed");
}
```

Throwing in a Server Action triggers the nearest error boundary. For user-facing validation errors, that's a full error UI — not a friendly inline message.

**Fix:** Return a structured error state: `return { error: "Validation failed", message: null }`. Reserve throwing for truly unexpected errors (infrastructure failures) that you want to trigger an error boundary.

---

### Pitfall 4: Forgetting revalidatePath / revalidateTag

You add a todo, the action succeeds, but the list doesn't update. The page still shows cached data.

**Fix:** Call `revalidatePath("/todos")` (or the appropriate path/tag) before returning from the action. This tells Next.js to purge the cached render for that path so the next request fetches fresh data. L07–L08 cover the full cache model; for now, always revalidate after a successful mutation.

---

### Pitfall 5: Trusting the client for authorization

```ts
// DANGEROUS — the client told us which user this belongs to
const userId = formData.get("userId"); // attacker can set this to anything
await db.todo.create({ data: { text, userId } });
```

**Fix:** Always derive the user identity from the server-side session, never from `formData`:

```ts
const session = await auth();
await db.todo.create({ data: { text, userId: session.user.id } });
```

---

### Pitfall 6: Skipping auth because the form is "only shown to logged-in users"

The form being hidden is a UI-layer concern. The action endpoint exists regardless of whether the form is rendered. A logged-out attacker can call the action directly.

**Fix:** Always run `await auth()` as the first line of any mutating action. Every action is a public API endpoint and must defend itself.

---

### Pitfall 7: Calling useOptimistic outside startTransition

```tsx
// WRONG — calling the setter outside a transition causes a React warning
addOptimisticTodo(text);
formAction(formData);
```

`useOptimistic` updates are inherently concurrent — they're meant to be interruped and rolled back. React requires them inside a `startTransition`.

**Fix:**

```tsx
startTransition(() => {
  addOptimisticTodo(text);
});
formAction(formData);
```

---

### Pitfall 8: Using the old useFormState import

`useFormState` from `react-dom` was the React 18-era predecessor to `useActionState`. It still exists in some codebases and tutorials. In React 19 (which Next.js 15 ships with), the correct hook is `useActionState` imported from `react`.

**Fix:** Import `useActionState` from `"react"`, not from `"react-dom"`. The API is nearly identical but `useActionState` also returns `isPending` as the third element of the tuple, making `useFormStatus` optional for simple cases.

---

## Terms used

**Server Action**
An async function marked with the `"use server"` directive. The compiler removes it from the client bundle and replaces client references with a stub that sends an HTTP POST. It is a real network endpoint — not a magic in-process call.

**"use server" directive**
A string literal at the top of a file or function body that tells the Next.js compiler this code runs exclusively on the server. For files, it marks all exports as Server Actions. For functions, it marks just that function (valid only inside Server Components).

**Progressive enhancement**
A form works via native HTML form submission (a full page POST) even before JavaScript loads. Once JS hydrates, React intercepts submissions and handles them without a page reload. Passing a Server Action as a form's `action` prop achieves this automatically.

**useActionState**
A React hook (`import { useActionState } from "react"`) that wraps a Server Action, threads state between invocations (`prevState`), and returns the current state plus a `formAction` function to bind to a form. Also returns an `isPending` boolean as the third element.

**useFormStatus**
A React DOM hook (`import { useFormStatus } from "react-dom"`) that reads the pending state of the nearest ancestor `<form>`. Must be called in a component that is a *child* of the form, not the component that renders the form.

**useOptimistic**
A React hook (`import { useOptimistic } from "react"`) that lets you show speculative UI updates immediately, before the server confirms them. Automatically rolls back to real state if the action fails. Must be called inside `startTransition`.

**startTransition**
A React API that marks a state update as non-urgent (interruptible). Required when calling `useOptimistic`'s setter. Tells React: "this update can be abandoned if something more important comes in."

**revalidatePath / revalidateTag**
Next.js cache invalidation functions called from Server Actions. `revalidatePath("/todos")` purges the cached render for that path. `revalidateTag("todos")` purges all cached fetches tagged with `"todos"`. Without one of these, mutations won't be reflected in the UI until the cache naturally expires.

**prevState**
The first parameter that `useActionState` injects into a wrapped Server Action. It holds the return value of the previous invocation (or the initial state on the first call). Your action must declare it even if unused, because `useActionState` always passes it.

**Authorization**
Checking that the authenticated caller is *allowed* to perform the specific operation on the specific resource. Distinct from authentication (checking that the caller is who they claim to be). Both are required in every mutating Server Action.

---

## Going deeper

The lesson you just completed gives you a complete mental model for App Router mutations: actions are POST endpoints, state flows through `useActionState`, pending UI lives in a child component via `useFormStatus`, and instant feedback comes from `useOptimistic`. The authorization checklist is not optional decoration — internalize it as a reflex.

**To solidify this rung:**
- Add a delete action. Notice it needs the same auth + ownership checks as the create action.
- Try submitting the form with JavaScript disabled in DevTools. Verify it still works.
- Add Zod with a multi-field schema (text + priority + due date). Practice returning field-level errors from the action and rendering them next to the correct input.
- Read the Next.js docs on [Server Actions security](https://nextjs.org/docs/app/building-your-application/data-fetching/server-actions-and-mutations#security) — specifically the sections on closures, allowed origins, and CSRF protection.

**The next rung — L06: Route Handlers and the Proxy Boundary** — covers what to do when you need something that isn't a page and isn't a Server Action: webhooks, third-party API proxying, streaming binary responses, and request-level gating. You'll learn the runtime tradeoffs (Node.js vs Edge) and where to draw the line between middleware-style logic and application logic. The security instinct you built here carries directly forward: Route Handlers are also public endpoints, and the same auth/validation discipline applies.
