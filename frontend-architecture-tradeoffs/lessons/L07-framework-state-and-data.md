# Framework, State, and Data Boundaries
> **Three decisions, one system**: Framework choice, state placement, and data fetching are a coupled system — evaluate them together or regret them separately.

**Tier:** Advanced  ·  **Lesson handle:** A state-and-data architecture diagram for a non-trivial feature: every piece of state mapped to its justified home, a fetching/caching strategy with explicit invalidation rules, and a stated performance budget the framework choice must respect.

---

## Intuition

Imagine you are renovating a kitchen. You pick cabinets first because you like the style. Then you pick appliances, but the refrigerator is too wide for the cabinet run you already committed to. Then you hire an electrician and discover the appliance layout requires moving a load-bearing wall. Each decision felt reasonable in isolation. Together they produced a kitchen you can barely cook in.

Frontend architecture does this constantly. A team picks React because everyone knows it. Three months later they add Redux because props are getting messy. Six months after that they add React Query because the Redux thunks handling server data have become unmaintainable. A year in, they have three state systems that barely know about each other, a bundle that takes four seconds to parse on a mid-tier phone, and a hiring requirement that reads "must know React + Redux + React Query + TypeScript" — a stack assembled by accident.

The right mental model: **framework, state placement, and data fetching are a single coupled system, not three independent choices.** The framework constrains the state primitives available to you. Your state placement decisions determine which data needs to cross network boundaries and how often. Your data-fetching strategy determines whether your state layer is managing server data (a trap) or just UI state (its actual job). Your performance budget — how much JavaScript you can afford to ship — constrains all three.

Evaluate them together, in that order: performance budget first, framework second, state and data strategy third.

---

## What's Actually Happening

### The coupling mechanism

The three decisions are coupled through four concrete mechanisms:

**1. State primitives are framework-specific.** React gives you `useState`, `useReducer`, context, and (via concurrent features) `useDeferredValue` and `useTransition`. Svelte gives you reactive assignments and stores. Vue gives you `ref`, `reactive`, and Pinia. Solid gives you fine-grained signals. If you need optimistic updates with rollback, you need to know whether your framework's state primitive supports that pattern before committing to a data-fetching strategy. If you decide to use Svelte stores but then realize you need React Server Components for your rendering strategy (from L06), you have a conflict at the foundation.

**2. Server state in client state doubles your consistency problem.** When you fetch a list of orders and put it in a Redux slice, you now have two sources of truth: the database and your Redux store. You have to write code to keep them in sync. Every mutation must update both. Every cache invalidation must be explicit. Most teams underestimate how much code this is — it is typically 30–50% of their state management code — and overestimate how well they will do it. The right answer is: server state lives in a server-state library (TanStack Query, SWR, Apollo) and is not modeled as client state at all. This is not a library preference; it is a recognition that the problem is different.

**3. Bundle size is a forcing function.** A 200 KB JavaScript budget (compressed) does not accommodate React (45 KB) + React Router (25 KB) + Redux Toolkit (15 KB) + React Query (13 KB) + your application code. Something has to give. If you set the budget *after* choosing the stack, you have already failed. The budget is a constraint that belongs at the top of the evaluation, not the bottom. For a content-heavy site targeting users in Southeast Asia or sub-Saharan Africa, this budget may be 80 KB total. For a SaaS dashboard behind a login used on corporate laptops, it may be 600 KB. Neither number is wrong — but they imply entirely different framework choices.

**4. Code-splitting boundaries are seams, not free.** Every dynamic `import()` is a waterfall: the browser must fetch the bundle, parse it, execute it, then render. A route-split boundary on a slow network is a 1–3 second blank screen. If your feature is large enough that you need to code-split it, you must account for that latency in your UX design, your loading states, and your prefetch strategy. These decisions feed back into your framework choice: React's `Suspense` is designed for this; a vanilla JS module graph handles it differently.

### The state placement spectrum

State placement is not a binary (local vs global). It is a spectrum with at least five distinct positions:

| Position | Mechanism | Right for |
|---|---|---|
| **Local** | `useState`, component field | UI toggle, form input value, hover state |
| **Lifted** | Prop drilling to common ancestor | Sibling coordination, small trees |
| **Context** | React context, Svelte context | Theme, locale, auth identity — stable, infrequently updated |
| **Client store** | Zustand, Jotai, Pinia, Redux | Shared UI state that is truly client-owned: wizard step, selected items, optimistic mutations |
| **Server state** | TanStack Query, SWR, Apollo | Anything that was fetched from a server and will go stale |

The most common mistake is using a client store for server state. This leads to the consistency problem described above. The second most common mistake is lifting state too high too early — putting everything in a global store because "we might need it later." Global state has a real cost: it makes components harder to test, harder to reuse, and harder to reason about because their behavior depends on ambient global shape.

The right rule: **state lives at the lowest point in the tree where all its consumers can reach it.** When that point is a server, server-state tooling handles it. When that point is a single component, `useState` handles it. Global stores are for a small category of genuinely global client-owned state.

### The server state trap in detail

Consider an order management feature. You fetch a list of orders. A user cancels one. What has to happen?

Without a server-state library:
1. Call the cancel API.
2. If it succeeds, find the order in your Redux slice and update its status field.
3. Handle optimistic update if you want snappy UX: update the store *before* the API call, then roll back if it fails.
4. If another tab or user cancels a different order, your store does not know — it will show stale data until the next full refetch, which you probably do not have scheduled.
5. If the component unmounts and remounts, you have to decide: refetch from scratch, or trust the store? If you trust the store, you show stale data. If you refetch, you have a loading flash.

With TanStack Query:
1. Call the cancel mutation. The mutation's `onSuccess` callback calls `queryClient.invalidateQueries(['orders'])`.
2. TanStack Query refetches the orders list automatically.
3. Optimistic updates are a first-class feature with built-in rollback.
4. Stale-while-revalidate is configurable per query: you control how long data is "fresh" before a background refetch fires.
5. Deduplication is automatic: two components mounting simultaneously that both want the orders list result in one network request.

The library did not save you from complexity. It identified the correct complexity — cache invalidation, deduplication, background revalidation — and gave it a home where the solutions are reusable.

```javascript
const cancelOrder = useMutation({
  mutationFn: (orderId) => api.cancelOrder(orderId),
  onMutate: async (orderId) => {
    await queryClient.cancelQueries({ queryKey: ['orders'] });
    const previous = queryClient.getQueryData(['orders']);
    queryClient.setQueryData(['orders'], (old) =>
      old.map((o) => (o.id === orderId ? { ...o, status: 'cancelling' } : o))
    );
    return { previous }; // snapshot for rollback
  },
  onError: (err, orderId, context) => {
    queryClient.setQueryData(['orders'], context.previous);
  },
  onSettled: () => queryClient.invalidateQueries({ queryKey: ['orders'] }),
});
```
*The `onMutate` snapshot and `onError` rollback are the two halves of an optimistic update — write both or write neither.*

### Performance budgets as forcing functions

A **performance budget** is a measurable ceiling: "Time to Interactive must be under 3 seconds on a Moto G4 on a 4G connection" or "First Contentful Paint must be under 1.5 seconds." The budget is derived from your audience (L06 was the right place to start thinking about this) and from your business goals (a 100ms delay in page load is correlated with a roughly 1% drop in conversion — the actual number varies, but the direction is consistent).

Translating a performance budget to a framework constraint:

- **TTI < 3s on mid-tier mobile, 4G:** Total JavaScript parse + execute time must stay under roughly 2s (leaving room for HTML, CSS, and network). On a Moto G4-class CPU (roughly 4x slower than a MacBook), that is about 500 KB of uncompressed JS you can afford to execute. This rules out heavy framework + router + state library combinations unless you are aggressive about code-splitting and tree-shaking.
- **TTI < 1.5s on mid-tier mobile:** You are likely looking at a zero-JS or minimal-JS rendering approach (Astro, server-side rendering with minimal hydration), or a framework with extremely small runtime (Solid at ~7 KB, Svelte at near-zero runtime).
- **No strict performance budget, internal tool:** You have more latitude. React + Redux Toolkit + TanStack Query on a corporate laptop is fine.

The budget is not a preference. It is a constraint. Frame it as: "The framework choice must fit within this budget when code-split to the feature boundary." If it does not fit, you do not relax the budget — you choose a different framework or a heavier code-splitting strategy.

---

## The Workflow (Copy This)

This is the procedure for evaluating framework, state, and data as a coupled system. Run it once per major feature surface or application. Do not run it per component.

### Step 1: Anchor the performance budget (30 minutes)

Write down three numbers:
- **Target device:** e.g., "Moto G4-class CPU, 4G connection" or "MacBook Pro, broadband."
- **Target metric:** e.g., "Time to Interactive < 3s" or "Largest Contentful Paint < 2s."
- **JavaScript budget (KB, uncompressed):** Derive this from WebPageTest or Lighthouse on a representative competitor or your existing app. A common heuristic: if TTI must be under 3s on mid-tier mobile, your total JS budget is around 300–500 KB *parsed and executed*, not just transferred.

This number is your hard ceiling. Everything downstream must fit inside it.

### Step 2: Inventory the state in your feature (45 minutes)

Take a concrete feature — not "the app," but a specific feature like "the checkout flow" or "the order management screen." List every piece of state the feature needs. For each, answer four questions:

1. **What is it?** (e.g., "the list of orders," "the selected filter value," "whether the cancel modal is open")
2. **Who owns it?** (A single component? Multiple siblings? The whole app?)
3. **Does it originate from a server?** (If yes, it is server state by definition.)
4. **How often does it change, and what triggers the change?** (User action? Timer? Server push?)

Do not place it yet. Just inventory.

### Step 3: Place each piece of state on the spectrum

For each item in your inventory, assign a home using this decision tree:

```
Does it originate from a server, or will it be persisted to one?
  YES → Server state library (TanStack Query / SWR / Apollo)
  NO  → Is it consumed by more than one component tree?
           YES → Is it stable, rarely-changing, and "ambient" (theme, auth)?
                    YES → Context
                    NO  → Client store (Zustand / Jotai / Pinia)
           NO  → Is it shared between siblings in a small subtree?
                    YES → Lift to parent (prop drilling)
                    NO  → Local state (useState / component field)
```

Write this as a table. Every row must have a justified home. "We might need it later" is not a justification.

### Step 4: Design the fetching and caching strategy

For each piece of server state, answer:

- **What query key identifies it?** (e.g., `['orders', { status: 'active', page: 1 }]`)
- **What is the stale time?** (How long after a fetch is the data considered fresh? Zero means "always refetch on mount." 60s means "use cached data for 60 seconds before considering a background refetch." For a financial dashboard, this might be 0. For a product catalog, it might be 5 minutes.)
- **What mutations invalidate it?** (When the user cancels an order, which query keys need to be invalidated?)
- **Do you need optimistic updates?** (If yes, write the rollback path explicitly — not just "it rolls back on error." What does the rollback actually do?)
- **Is there a background refetch interval?** (For live data, yes. For historical data, no.)

Write this as a cache contract. One row per query key.

### Step 5: Map code-split boundaries

For your feature, identify:
- Which routes or views can be loaded lazily (after the initial paint)?
- Which dependencies are shared across split boundaries (and must therefore live in a shared chunk)?
- What is the load-on-demand latency you are willing to tolerate? (For a route transition, 500ms is usually acceptable. For a hover tooltip, it is not.)

Draw the boundary in your diagram. Annotate each chunk with its estimated size. If a chunk exceeds your JavaScript budget, flag it now.

### Step 6: Select the framework against the budget

Now — not before — compare framework options against your budget. For each candidate:

- **Runtime size:** React core is ~45 KB (gzipped). Svelte is near-zero (it compiles away). Solid is ~7 KB. Vue 3 is ~22 KB. Angular is ~65 KB+ depending on configuration.
- **Ecosystem tax:** If you need routing, add the router. If you need a state library, add it. If you need a server-state library, add it. What does the stack weigh fully assembled?
- **Does the assembled stack fit inside the budget?**
- **Hiring and longevity:** How many engineers in your city or target hiring market know this framework? How long has it been maintained? This is a real cost — not a vibe.

Choose the framework that fits the budget and the team. Document the choice as a decision record (the format is in L04).

### Step 7: Validate coherence

Read back your decisions as a system:

- Does the framework support the state primitives your placement decisions need? (e.g., if you are using React, does your server-state library integrate with React's Suspense model the way you expect?)
- Do your code-split boundaries respect your stale-time choices? (If you lazy-load a route that contains a query with a 0-second stale time, users will see a loading flash every navigation — is that acceptable?)
- Does the assembled stack fit in the budget?
- Is there any state you placed in a client store that is actually server state? If yes, move it.

If any answer is "no," iterate from the relevant step — not from the beginning.

---

## Produce the Artifact

The artifact for this rung is a **state-and-data architecture document** for a concrete feature. Use this skeleton and fill it in for your own feature. The example uses an "Order Management" screen from a B2B SaaS app.

---

### Example: Order Management Screen — State & Data Architecture

**Feature scope:** An order management screen with a filterable, paginated list of orders; per-order detail drawer; and ability to cancel or re-route an order.

**Performance budget:**
- Device: Corporate laptop, broadband (permissive budget — this is an internal tool)
- Target metric: Time to Interactive < 2s on first load; route transition < 500ms
- JS budget: 600 KB uncompressed for the full authenticated app shell + this feature

---

#### State inventory and placement

| State | Description | Home | Justification |
|---|---|---|---|
| `orders` list | Paginated list of orders from API | TanStack Query `['orders', filters]` | Server-originated; has stale/fresh lifecycle; needs invalidation on mutation |
| `orderDetail` | Single order expanded in drawer | TanStack Query `['order', orderId]` | Server-originated; fetched on demand when drawer opens |
| `activeFilters` | Status filter, date range, search term | Zustand store (URL-synced) | Client-owned; must survive navigation; should be shareable via URL |
| `selectedOrderIds` | Checkbox selection for bulk actions | Local state in the table component | Ephemeral UI state; only used in the table; cleared on filter change |
| `isDrawerOpen` | Whether the detail drawer is visible | Local state in the layout component | Single-consumer toggle; no reason to lift |
| `cancelModalState` | `{ open: boolean, orderId: string \| null }` | Local state in the cancel modal trigger | Single-consumer; ephemeral; child of the table row |
| `currentUser` | Auth identity (name, role, permissions) | React context at app root | Stable; rarely changes; needed by many components; not server-state in the cache sense |
| `toastQueue` | Success/error notifications | Zustand store (small singleton) | App-wide; multiple producers; ephemeral; no server origin |

---

#### Cache contracts

| Query key | Stale time | Invalidated by | Optimistic update? | Background refetch |
|---|---|---|---|---|
| `['orders', filters]` | 30s | `cancelOrder` mutation, `rerouteOrder` mutation | Yes (status field update before API resolves) | No (data does not change server-side without user action) |
| `['order', orderId]` | 0s (always fresh on open) | `cancelOrder` mutation for this orderId | No | No |
| `['currentUser']` | Infinity (until logout) | Logout action | No | No |

**Invalidation rules:**
- `cancelOrder` on order `X`: invalidate `['orders', *]` (all filter combinations) and `['order', X]`.
- `rerouteOrder` on order `X`: same as above.
- Rationale: invalidating all orders filter combinations is safe here because the list is paginated and shallow (first page only). If the list had hundreds of variants cached, we would be more surgical. At current scale, broad invalidation is simpler and correct.

**Optimistic update for cancel:**
1. On mutation start: find the order in the `['orders', filters]` cache and set `status: 'cancelling'`.
2. On mutation error: roll back via the `onError` context snapshot TanStack Query provides (the library captures the previous state at mutation start and passes it to `onError`).
3. On mutation settle: invalidate the query to get the authoritative server state.

---

#### Code-split boundaries

```
App shell (always loaded)
  ├── /auth/* — lazy (split at route)
  ├── /dashboard — lazy (split at route)
  └── /orders — lazy (split at route)
        ├── OrdersPage (eagerly loaded within this chunk)
        ├── OrderDetailDrawer (lazily loaded within this route chunk, on first open)
        └── CancelModal (lazily loaded within this route chunk, on first open)
```

**Estimated chunk sizes (uncompressed):**
- App shell (React + React Router + TanStack Query + Zustand + auth context): ~180 KB
- `/orders` route chunk (table, filters, shared types): ~95 KB
- `OrderDetailDrawer`: ~40 KB (loaded on first drawer open; Suspense boundary wraps it)
- `CancelModal`: ~15 KB (loaded on first cancel attempt)
- Total for authenticated orders flow: ~330 KB — within 600 KB budget.

---

#### Framework selection rationale

**Chosen:** React 18 + TanStack Query v5 + Zustand + React Router v6

**Budget fit:** ~330 KB for the orders feature, within the 600 KB budget for the full authenticated app. The permissive budget (corporate laptop, broadband) makes React's 45 KB runtime acceptable.

**State primitive fit:** React's `Suspense` + TanStack Query's suspense mode is used for `OrderDetailDrawer` — the drawer renders a `<Suspense fallback>` that shows a skeleton while the order detail query resolves. This requires React 18+ concurrent features, which is why React 17 was not chosen.

**Hiring fit:** Engineering team of 8; 7 know React. Switching to Svelte or Solid would require retraining and is not justified for an internal tool with this budget.

**Longevity:** React is maintained by Meta with a large ecosystem. TanStack Query is actively maintained and framework-agnostic if we migrate later. Zustand is small and replaceable. These are defensible choices at this scale.

**What was rejected and why:**
- Redux Toolkit: would have required modeling server state as client state (the order list in a Redux slice). Rejected because it creates the consistency problem described above.
- Apollo Client: correct for the server-state problem, but we have a REST API, not GraphQL. Apollo's normalized cache is powerful but overkill for REST; TanStack Query fits the REST mental model better.
- Jotai instead of Zustand: both are valid. Zustand chosen because `activeFilters` needs to be accessed outside the React tree (for URL sync logic), and Zustand's store is importable without hooks.

---

### Blank template (fill this in for your own feature)

```markdown
## [Feature Name] — State & Data Architecture

**Performance budget:**
- Device:
- Target metric:
- JS budget (KB, uncompressed):

### State inventory and placement

| State | Description | Home | Justification |
|---|---|---|---|
| | | | |

### Cache contracts

| Query key | Stale time | Invalidated by | Optimistic update? | Background refetch |
|---|---|---|---|---|
| | | | | |

**Invalidation rules:**
- [Mutation] → [query keys invalidated] — [rationale]

### Code-split boundaries

[Diagram or nested list]

**Estimated chunk sizes:**
- App shell:
- [Route chunk]:
- [Lazy sub-component]:
- Total:

### Framework selection rationale

**Chosen:** [framework + libraries]
**Budget fit:** [numbers]
**State primitive fit:** [why the framework supports your placement decisions]
**Hiring fit:** [team knowledge, market availability]
**Longevity:** [maintenance status, ecosystem]
**What was rejected and why:**
```

---

## Pitfalls

### Pitfall 1: Deciding the framework before the budget

**What it looks like:** "We always use React, so we will use React here." The budget is computed after the fact and discovered to be over.

**The fix:** State the budget first. Let it constrain the framework choice. If the team has only React experience, that is a legitimate input to the decision — but it does not override a hard performance ceiling. If React genuinely exceeds the budget, the right answer is either to invest in aggressive code-splitting, to use a lighter framework, or to escalate the constraint (maybe the budget was wrong). It is not to ignore the budget.

---

### Pitfall 2: Modeling server state as client state

**What it looks like:** A Redux slice called `ordersSlice` with fields like `items`, `loading`, `error`, and reducers like `FETCH_ORDERS_SUCCESS`, `CANCEL_ORDER_OPTIMISTIC`, `CANCEL_ORDER_ROLLBACK`. The slice is manually kept in sync with the server.

**The fix:** Ask of every piece of state: "Did this originate from a server, or will it be persisted to one?" If yes, it belongs in a server-state library. The line is clear. Slice-based patterns were correct for an era before server-state libraries matured. They are the wrong tool for the job in 2025.

---

### Pitfall 3: Global store for everything

**What it looks like:** Every piece of state — including `isModalOpen`, `hoveredRowId`, and `localSearchText` — is in a Zustand or Redux store "for consistency."

**The fix:** Use the placement decision tree honestly. Local state has no overhead, is trivial to reason about, and does not affect any other component. Putting it in a global store adds indirection without benefit. Reserve global stores for state with multiple producers, multiple consumers, or persistence requirements.

---

### Pitfall 4: Cache invalidation by intuition

**What it looks like:** "We invalidate the orders list after a mutation — I think." Nobody has written down which mutations invalidate which query keys. A new engineer adds a `bulkExport` mutation and forgets to invalidate the list. The UI shows stale data for 30 seconds until the stale time expires.

**The fix:** Write the cache contract as a table, as shown in the artifact. Every mutation has an explicit list of query keys it invalidates. This is reviewed in code review. It is not implicit knowledge.

---

### Pitfall 5: Code-splitting at the wrong granularity

**What it looks like:** Either (a) no code-splitting at all — the entire app ships in one 800 KB bundle — or (b) every component is lazily loaded, producing dozens of waterfall requests on page load.

**The fix:** Split at route boundaries first. That is almost always enough. Then identify large sub-components that are not shown on initial render (drawers, modals, rich editors) and lazy-load those. Do not split smaller than ~30–50 KB chunks; the network round-trip overhead is not worth it for small chunks on a fast connection, and on a slow connection you want fewer round-trips, not more.

---

### Pitfall 6: Optimistic updates without explicit rollback

**What it looks like:** The code does `queryClient.setQueryData` to apply an optimistic update but does not handle the error case. The mutation fails silently; the UI shows the optimistic state permanently.

**The fix:** Every optimistic update must have an `onError` handler that restores the previous state. TanStack Query's mutation API passes the snapshot of the previous state to `onError` via the context object — you capture it in `onMutate` and restore it in `onError`. Write this pattern completely or do not write it at all.

---

### Pitfall 7: Ignoring framework lock-in at scale

**What it looks like:** Five years in, the team wants to adopt React Server Components, but they chose a version of React and a routing library that predate RSC and cannot be migrated without rewriting half the app.

**The fix:** When selecting a framework, identify the one-way-door decisions within the framework ecosystem, not just between frameworks. The router choice is a one-way door: changing it later means rewriting every route. The rendering model choice (client-only SPA vs SSR vs RSC) is a one-way door. Document these as nested decision records. Set a calendar reminder to revisit when the framework major version changes.

---

## Terms Used

- **Performance budget:** A measurable ceiling for a runtime performance metric (e.g., TTI, LCP, JS parse time) derived from audience device and network characteristics and used as a hard constraint on architectural choices.

- **Time to Interactive (TTI):** The point at which the page is both visually rendered and responsive to user input; blocked primarily by JavaScript parse and execution time.

- **Server state:** Any data that originates from a remote server and has a lifecycle involving staleness, background revalidation, and consistency with other clients. Distinct from client state in that it is not fully owned by the client.

- **Client state:** Data that is fully owned and originated by the client — UI toggles, selection state, wizard step, user preferences not yet persisted.

- **Stale time:** A cache configuration value specifying how long after a fetch a piece of server state is considered "fresh." During the fresh window, no background refetch is triggered on component mount or window focus.

- **Cache invalidation:** The act of marking a cached query as stale (or removing it) so that the next consumer triggers a fresh network request. Triggered explicitly by mutations.

- **Optimistic update:** Applying an anticipated mutation result to the local cache before the server confirms it, for the purpose of snappy UI. Requires an explicit rollback path.

- **Query key:** A serializable identifier (typically an array) that uniquely addresses a cached query in a server-state library. Determines deduplication and invalidation targeting.

- **Code splitting:** Dividing a JavaScript application into separate chunks loaded on demand rather than all upfront. Implemented via dynamic `import()` and a bundler (Webpack, Vite, etc.).

- **Bundle:** The output file(s) of a JavaScript build process. Size is measured before and after compression (gzip/brotli); runtime performance is governed by uncompressed parse and execution cost.

- **Hydration:** The process of attaching JavaScript event handlers to server-rendered HTML, making it interactive. A cost paid on the client after the initial HTML is rendered.

- **State lifting:** Moving state to a common ancestor component so that multiple children can read and write it. Appropriate for small trees; becomes unwieldy at large depths.

- **Context (React):** A mechanism for passing data through a component tree without explicit prop drilling. Best for stable, infrequently-changing ambient values. Re-renders all consumers on every change — a real cost for high-frequency state.

- **Conway's Law:** The observation that systems tend to mirror the communication structure of the organizations that build them. Relevant to framework and state decisions when multiple teams share a frontend.

- **Waterfall (loading):** A sequence of dependent network requests where each cannot start until the previous completes. A common consequence of aggressive code-splitting or deeply nested lazy loads.

---

## Going Deeper

**Practice:** Take a feature you have already shipped. Reconstruct its state inventory after the fact. Identify every piece of server state that ended up in a client store. Count the number of reducers or effects that exist solely to keep that client store in sync with the server. That number is the cost of the mistake — and the case you bring to your next architecture conversation.

**Read:**
- Dominik Dorfmeister ("TkDodo") — his blog series "Practical React Query" is the canonical explanation of why server state and client state are different problems. Start with "React Query as a State Manager."
- The Zustand README's section on "Flux-inspired practice" explains when you do and do not need a global store.
- The Chrome DevTools performance profiler's "Bottom-Up" view, filtered to "Scripting," shows you how much of your TTI budget JavaScript is consuming. Run it on a throttled CPU before you commit to a stack.
- Addy Osmani's "JavaScript Start-Up Performance" (2017) is dated on specifics but the CPU cost model for parse/compile/execute is still accurate.

**Next rung — L08: Styling and Design System: Build vs Buy.** Now that you have the framework and state decisions locked, you face a quieter but equally costly decision: how to style the components those decisions produce. L08 applies the same evaluation method to runtime vs zero-runtime CSS-in-JS, utility classes, and the build-vs-buy decision for a design system. The question is not "which CSS approach is best" — it is "what is the total cost of ownership of each, given the team size, design system maturity, and performance constraints you have just documented."
