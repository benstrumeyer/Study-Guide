# Data Flow and Server State

> **The core mental move**: data that lives on a server is a different *kind* of state — asynchronous, cacheable, and able to be stale. Treating it like a local toggle is the source of much frontend complexity; separate the server cache from genuine client state.

**Tier:** Intermediate  ·  **Lesson handle:** For one screen that loads remote data, enumerate every state beyond "has data": loading, empty, error, refetching, stale-while-revalidate. Sketch what the UI shows in each. Then identify which state is genuinely *server cache* vs *client* state, and why mixing them would hurt.

---

## Intuition

Up to now, the state behind `f(state)` (Rung 4) has been local and instantly available: a counter, a filter, which menu is open. You set it, it's there. But most real applications are *windows onto data that lives somewhere else* — a database behind an API, across a network. That changes the nature of the problem in three ways that local state never has to deal with:

1. **It's asynchronous.** You don't *have* the data; you *request* it, and it arrives later (or fails to). So at any moment the UI might be waiting, not just "has it" or "doesn't."
2. **It can be stale.** The data you fetched is a *copy*. The real thing, on the server, can change — another user edits it, a background job updates it — and your copy silently becomes wrong. (This is single-source-of-truth from Rung 4, except now the source is *remote* and you hold a cache of it.)
3. **It's shared and authoritative elsewhere.** You don't own it. You read it, you request changes to it, but the server is the source of truth, and your job is to keep a useful local *cache* in sync.

The big mistake — and it's epidemic — is treating server data exactly like local state: fetch it once, dump it in a variable (or a global store) as if it were a toggle, and move on. That ignores all three realities. You get apps with no loading states (blank then pop-in), no error handling (eternal spinners), stale data that never refreshes, and tangled code that conflates "is this dropdown open" (pure client state) with "the user's profile from the server" (a remote cache). The mature model names server data for what it is — a **cache of remote state** — and handles it with the discipline that implies.

---

## What's Actually Happening

### Server state vs client state are different beasts

Draw the line clearly:
- **Client state** is owned by the client and ephemeral: is the menu open, the current tab, a form's draft text, the selected rows (Rung 4). It's synchronous, authoritative locally, and disappears on refresh (unless you persist it deliberately). You *own* it.
- **Server state** is owned by the server and merely *cached* on the client: the user's profile, the list of orders, search results. It's asynchronous to obtain, can be stale, is shared with other clients, and the server is its source of truth. You *borrow* it.

These need different machinery. Client state needs the source-of-truth discipline of Rung 4. Server state needs *caching* machinery: fetching, loading/error tracking, cache storage, staleness/invalidation, refetching, and reconciliation with local edits. Trying to manage server state with plain client-state tools (a `useState` + a `useEffect` that fetches, or a global store you manually populate) is the classic source of buggy, boilerplate-heavy data code — you end up reimplementing a cache badly. This realization is why dedicated server-cache libraries (React Query/TanStack Query, SWR, RTK Query, Apollo) exist and dominate: they *are* the caching machinery, so you stop hand-rolling it.

### Every async read has many states, not two

The single biggest practical upgrade is to stop thinking "loading or loaded" and enumerate the *full* state space of a fetch:
- **Idle / not yet requested** — before anything starts.
- **Loading (first load)** — requested, nothing to show yet → skeleton/spinner.
- **Success with data** — the happy path.
- **Success but empty** — the request worked, the result is legitimately empty (zero orders) → an *empty state*, which is **not** an error and **not** a loading state, and is the most-forgotten case.
- **Error** — the request failed (network, 500, 404) → an error state with (ideally) a retry.
- **Refetching / background update** — you already have data and are fetching fresh data → show the old data, maybe with a subtle "updating" hint, *not* a full-screen spinner that throws away what you have.
- **Stale-while-revalidate** — a specific, powerful refetch pattern: show cached (possibly stale) data *instantly* while quietly revalidating in the background, then swap in fresh data. The user gets instant content and eventual freshness.
- **Mutating / optimistic** — the user is changing the data; you may show the change immediately (optimistically) before the server confirms.

Designing the UI for *each* of these — instead of just "spinner then data" — is most of what separates a polished data-driven UI from a frustrating one. Each maps to something the user sees.

```mermaid
stateDiagram-v2
    [*] --> Loading
    Loading --> SuccessData: data returned
    Loading --> SuccessEmpty: empty result
    Loading --> Error: request fails
    SuccessData --> Refetching: refetch triggered
    Refetching --> SuccessData: fresh data arrives
    SuccessData --> Mutating: user mutates
    Mutating --> SuccessData: confirmed or rolled back
    Error --> Loading: retry
```

*A fetch is never just "loading or loaded" — it's a state machine with empty, error, refetching, and mutating branches.*

### Caching brings the hard problems with it

The moment you cache server data, you inherit caching's famous hard problems (SE-fundamentals Rung 2's leaky abstraction, in UI form):
- **Invalidation:** when is the cached copy out of date, and what triggers a refetch? After a mutation? After a time-to-live (TTL)? On window refocus? On reconnect?
- **Consistency across views:** if the same server entity (the user's profile) is shown in two places, both should reflect the same cached value and update together — which means the cache must be keyed and shared, not duplicated per component (Rung 4 drift, at the cache level).
- **Coordinating mutations:** when the user edits data, you change it on the server *and* must update the cache so the UI reflects it — either by refetching (simple, a round-trip slower) or by updating the cache locally (faster, more complex).

Good server-cache libraries handle these with cache keys, automatic invalidation, deduplication of identical in-flight requests, and shared cache entries. Knowing the *problems* is what lets you use those tools well (and recognize when a hand-rolled fetch is quietly getting them wrong).

### Optimistic updates: trading certainty for perceived speed

When the user takes an action (likes a post, renames a file), you can either *wait* for the server to confirm before updating the UI (pessimistic — correct but feels laggy) or update the UI *immediately* as if it succeeded and reconcile when the server responds (optimistic — feels instant). Optimistic updates are a perceived-performance lever (Rung 8): the like turns red the instant you tap it. The cost is complexity: you must handle the case where the server *rejects* the change and roll the UI back, and you must avoid showing data you don't actually have confirmed. The judgment is which actions are safe to be optimistic about (low-stakes, rarely-failing, easily-reversible) versus which must wait (a payment).

```mermaid
sequenceDiagram
    participant User
    participant UI
    participant Server

    User->>UI: taps action, e.g. like
    UI->>UI: apply change immediately (optimistic)
    UI->>Server: send mutation request
    alt server confirms
        Server-->>UI: success
        UI->>UI: keep optimistic state
    else server rejects
        Server-->>UI: error
        UI->>UI: roll back to previous state
        UI->>User: show toast, change failed
    end
```

*The UI commits to the change before the server has spoken, and must know how to take it back.*

### This is a small distributed-systems problem

Stepping back: a frontend talking to a server is two computers, separated by an unreliable network, each holding state that must be kept consistent. That's a distributed-systems problem in miniature (the full-stack guide's territory). The frontend half is: hold a cache, keep it fresh enough, handle the network failing, and reconcile local intentions with remote truth. Framing it this way — rather than "just fetch the data" — is what makes the loading/error/stale/optimistic complexity feel *necessary* rather than incidental.

---

## The Workflow (copy this)

When building any screen backed by remote data:

**Step 1: Classify each piece of state.** Server cache (borrowed from a server, can be stale) or client state (owned locally, ephemeral)? Manage each with its proper tooling; don't put server data in plain local/global state by hand.

```mermaid
flowchart TD
    Q1{"Does the server own this data?"}
    Q1 -->|Yes| Server["Server cache<br/>(borrowed, can be stale, shared)"]
    Q1 -->|No| Client["Client state<br/>(owned locally, ephemeral)"]
    Server --> ServerTool["Manage with a server-cache layer<br/>(fetch, invalidate, refetch)"]
    Client --> ClientTool["Manage with local/component state"]
```

*The first question for any piece of state is who owns it — that answer picks its tooling.*

**Step 2: Enumerate the full async state space.** For each fetch: idle, loading-first-time, success-with-data, success-empty, error, refetching, stale-while-revalidate. Decide what the UI shows in *each*. Don't skip empty and error.

**Step 3: Choose the freshness policy.** When does cached data become stale and refetch? On mount, on window focus, on reconnect, after a TTL, after a related mutation? Make it deliberate, not accidental.

**Step 4: Key the cache, share it.** Give each server resource a stable cache key so the same entity shown in multiple places reads one shared cached value and updates everywhere at once (avoid per-component duplication — Rung 4 drift).

**Step 5: Decide mutation strategy per action.** After a write: refetch (simple) or update the cache (optimistic, instant). For optimistic updates, design the rollback for server rejection.

**Step 6: Reach for a server-cache library.** Unless the app is trivial, use a dedicated tool (TanStack Query/SWR/etc.) rather than hand-rolling fetch-in-effect; it provides the caching, dedup, invalidation, and state-tracking machinery correctly.

---

## Produce the Artifact

The artifact is a **full state enumeration + cache/client classification** for one screen. Worked example: an "Orders" page listing the logged-in user's orders, with a refresh and a "mark as received" button.

**Every state the orders data can be in (with UI):**

| State | What the user sees |
|-------|--------------------|
| Loading (first visit) | A skeleton list (rows shaped like orders), not a bare spinner — conveys structure and feels faster (Rung 8). |
| Success with data | The list of orders. |
| Success but **empty** | "You haven't placed any orders yet" with a CTA — a designed empty state, *not* a spinner or error. (Most-forgotten case.) |
| Error | "Couldn't load your orders" + a **Retry** button; keep any previously shown data if we had it. |
| Refetching (has data) | The existing list stays visible with a subtle top "updating…" indicator — we do **not** blank the screen back to a spinner. |
| Stale-while-revalidate | On revisit, show the cached orders instantly, revalidate in the background, swap in any changes. |
| Mutating ("mark received") | The order's status flips to "Received" **immediately** (optimistic); if the server rejects, it rolls back with a toast. |

**Server-cache vs client-state classification:**

- **Server cache:** the orders list itself, each order's details, the user's profile. *Borrowed* from the server, can be stale, shared across screens (the orders count in the navbar should read the same cache), needs fetching/invalidation/refetch. Lives in the server-cache layer (e.g., a query keyed `['orders', userId]`).
- **Client state:** which order row is expanded, the sort dropdown's current value, whether the "confirm received?" modal is open, the search box text. *Owned* locally, ephemeral, synchronous, gone on refresh. Lives in component/local state (Rung 4).

**Why mixing them hurts (the deliverable's key point):** Suppose you stuff the fetched orders into the same global store as the UI's "expanded row" and "modal open" flags, hand-managed. Now: (1) you've lost the cache's automatic staleness/refetch — the orders never refresh unless you wire it by hand, so a second tab's new order never appears; (2) the same orders shown in the navbar count and the list can drift, because nothing keys them to one shared cache entry; (3) your "mark received" must manually find and mutate the array in the store *and* you have no built-in rollback for failure; (4) loading/error/refetching states aren't tracked, so you reinvent them per screen, inconsistently. By contrast, putting orders in a proper server-cache layer gives staleness, dedup, shared keys, and state-tracking for free, and leaves the client store holding only the genuinely-local UI flags it's good at. The two kinds of state want two kinds of homes.

---

## Pitfalls

### Pitfall 1: Only "loading" and "loaded"

Ignoring empty, error, and refetching states yields eternal spinners, pop-in, and no recovery. The fix: enumerate and design the full async state space, especially empty and error.

### Pitfall 2: Treating server data as local state

Fetch-into-`useState`/global-store-by-hand reimplements a cache badly — no staleness, dedup, or sharing. The fix: use a server-cache layer; reserve local/global state for genuinely client state.

### Pitfall 3: Blanking the screen on every refetch

Throwing data away and showing a full spinner on background refetch is jarring. The fix: keep showing existing data while revalidating; indicate updating subtly (stale-while-revalidate).

### Pitfall 4: Duplicating the same server entity

Fetching the user's profile independently in five components creates five copies that drift and five redundant requests. The fix: one keyed, shared cache entry read everywhere.

### Pitfall 5: Optimistic updates without rollback

Showing a change as done before the server confirms, with no handling for rejection, leaves the UI lying when the write fails. The fix: pair every optimistic update with a rollback path; reserve optimism for safe, reversible actions.

### Pitfall 6: Never invalidating

Fetching once and caching forever shows users stale data indefinitely. The fix: a deliberate freshness policy (on focus, on mutation, TTL).

---

## Terms Used

- **Server state / server cache** — data owned by a server, cached on the client; asynchronous, stale-able, shared.
- **Client state** — client-owned ephemeral UI state (open/closed, drafts, selections); synchronous, locally authoritative.
- **Loading / empty / error states** — the non-happy UI states of an async read; empty ≠ error ≠ loading.
- **Refetching / background update** — fetching fresh data while showing existing data, without blanking the screen.
- **Stale-while-revalidate** — show cached data instantly, revalidate in the background, then update.
- **Invalidation** — marking cached data out of date to trigger a refetch (after a mutation, TTL, focus, reconnect).
- **Cache key** — a stable identifier for a server resource so the same entity is shared (not duplicated) across views.
- **Optimistic update** — reflecting a mutation in the UI immediately, with a rollback if the server rejects it.
- **TTL (time to live)** — how long cached data is considered fresh before it's stale.

---

## Going Deeper

**What to read next:**

- TanStack Query docs, "Overview" and "Important Defaults" — the best articulation anywhere of *why* server state is its own problem and what caching machinery solves it (concepts transfer to SWR/RTK Query/Apollo).
- The original HTTP `stale-while-revalidate` (RFC 5861) and Vercel's SWR explanation — the pattern at the protocol and library level.
- Search "server state vs client state" (Tanner Linsley / TkDodo's React Query blog) — TkDodo's series is the deepest practical writing on this rung.

**Practice:**

Take a screen you've built that fetches data and audit it against the seven states in the artifact. Count how many it actually handles. Most hand-rolled fetches handle two or three; adding empty, error-with-retry, and non-blanking refetch is usually the highest-leverage polish you can ship.

**Bridge to Rung 7:**

You now know what kinds of state exist and how they flow; the next question is how to *structure the components* that hold and display them — which parts own state and orchestrate, which just render, and how to compose them so the codebase stays changeable. That's component design, where coupling and cohesion (SE-fundamentals Rung 3) come to the frontend.
