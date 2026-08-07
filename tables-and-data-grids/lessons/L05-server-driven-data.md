# Server-Driven Data
> Stop loading the dataset to display a page of it — send sort, filter, and pagination to the server, and defend the UI against the answers arriving out of order.

**Tier:** 5/10 - Server-Driven Data | **Lesson handle:** `server-driven-data`

## Intuition

Rung 4 established the ceiling: you cannot put 100k rows in the DOM. But windowing alone doesn't solve the harder problem underneath it — you also cannot put 100k rows in *memory* on the client just so you can sort and filter them locally. If your table shows 100k orders, "client-side sort/filter/paginate" from rung 3 means downloading all 100k orders (and every field of every one) before the user sees a single row, then re-running that sort in the browser every time they click a column header. That's not a table anymore, it's a database export with a UI stapled on.

The fix is the same move databases have made forever: push the work to where the data already lives. The server holds the full dataset, an index, and a query planner. The client's job shrinks to one thing — describe what page of what sorted, filtered slice it currently wants, in a compact request, and render whatever comes back. The table becomes a thin remote control for a query, not a local copy of the warehouse.

This sounds simple until you notice what breaks: every sort click, filter keystroke, and page turn is now a network round trip, so you need to decide *when* to fire the request (debouncing), *how* to page through data that might be mutating underneath you (offset vs. cursor), and — the part almost every implementation gets wrong on the first try — what happens when request #2 for "page 3" comes back *before* request #1 for "page 2, but then the user typed a filter" finishes. Without discipline there, your grid intermittently flashes stale data over correct data, and nobody can tell you why.

## What's actually happening

Client-side table state — sort column, sort direction, active filters, current page, page size — used to be purely a rendering instruction: "given this array I already have, show me this slice of it." Server-driven data promotes that same state into a **request contract**: a shape both client and server agree on, where the client's state literally *is* the query.

```
{ sort: [{ field: "createdAt", dir: "desc" }],
  filters: { status: ["open", "pending"], assignee: "me" },
  page: { after: "cursor_abc123", limit: 50 } }
```

The server takes that contract, translates it into a real query (SQL `ORDER BY`/`WHERE`/`LIMIT`, an Elasticsearch query, whatever), runs it against an index — not a full scan — and returns a page of rows plus enough metadata to know if there's more. Two design decisions in that contract deserve their own weight class:

**Offset vs. cursor pagination.** Offset pagination (`page: 3, pageSize: 50` → `OFFSET 100 LIMIT 50`) is simple, lets users jump to an arbitrary page number, and is fine for stable, moderately-sized result sets. It breaks in two ways at scale: `OFFSET 50000` still makes the database walk past 50,000 rows to discard them (slow, and it gets slower the deeper you page), and if rows are inserted or deleted while the user is paging, the offset math shifts under them — they see a duplicate row or skip one entirely. Cursor pagination (`after: <opaque token derived from the last row's sort key>` → `WHERE (created_at, id) < (?, ?) LIMIT 50`) fixes both: the database can seek directly to the cursor using the index instead of scanning past discarded rows, and because the cursor is anchored to a real row's value rather than a row *count*, inserts/deletes elsewhere in the set don't corrupt your position. The cost is you give up "jump to page 40" and "show total page count" — cursors are strictly next/previous, not addressable by number, and computing a true total often means a separate (expensive) `COUNT(*)` query you may choose to skip or approximate.

**Deciding between them isn't a coin flip.**

| Signal | Offset | Cursor |
|---|---|---|
| Users need to jump to an arbitrary page number | ✓ natural fit | ✗ not directly supported |
| Dataset is large (100k+) and/or deep pages are common | degrades — OFFSET cost grows with depth | ✓ constant-ish cost via index seek |
| Underlying data mutates while users page (live feed, queue) | rows can shift/duplicate/skip | ✓ stable — anchored to a real value |
| Need an exact total row count shown in the UI | ✓ cheap if you already scan | often skipped or approximated |
| Sort key isn't unique (ties) | fine | needs a tiebreaker column (e.g. `id`) appended to the cursor |

Most enterprise grids default to offset because it's what people know and the "jump to page 12" affordance feels expected — then quietly hit the deep-page slowdown or the duplicate-row bug once a table crosses tens of thousands of rows or the underlying data is live. If you don't yet know which one you need, that's a legitimate reason to start with offset and swap later; just don't bake "page number" into the URL contract so deeply that switching means a breaking change (rung 6 covers URL sync).

**Debouncing the request.** A sort click or page-size change should fire immediately — the user took one discrete action and expects one response. A filter *text* input is different: every keystroke is not a distinct intent, it's a human still typing. Firing a request per keystroke means the server does five times the work for one search, and — worse — those five responses can arrive in any order. The standard fix is debouncing: wait until the user pauses (a few hundred milliseconds of no new keystrokes) before firing the request. This is a UX judgment call, not just a performance one — too long and the grid feels laggy, too short and you're back to a request storm.

**Stale-response protection.** This is the part that actually determines whether server-driven data works in production. Debouncing reduces *how many* requests fire, but it does not guarantee they *resolve* in the order they were sent — network latency is not FIFO. If the user filters to "status: open" and then, half a second later, changes it to "status: closed" before the first response lands, you now have two in-flight requests and no guarantee which `fetch` resolves first. If the "open" response happens to arrive after the "closed" response, naively doing `setRows(response.data)` in a `.then()` callback will overwrite the correct "closed" results with the stale "open" ones — and the UI shows results for a filter that's no longer even selected, with no error, no warning, nothing to tell you it happened.

```mermaid
sequenceDiagram
    participant U as User
    participant C as Client
    participant S as Server

    U->>C: filter = "open" (request A, id=1)
    C->>S: GET rows?status=open&reqId=1
    U->>C: filter = "closed" (request B, id=2)
    C->>S: GET rows?status=closed&reqId=2
    Note over C: latestRequestId = 2
    S-->>C: response B arrives (reqId=2)
    C->>C: reqId 2 == latestRequestId → render
    S-->>C: response A arrives (reqId=1), late
    C->>C: reqId 1 != latestRequestId → discard
```
**The fix is not "requests always resolve in order" — it's "the client only renders the response matching its most recent request, and silently drops the rest."**

The mechanism is small: tag every outgoing request with a monotonically increasing id (or just the request object itself), track "what's the latest id I sent," and when a response comes back, compare its id to the latest before touching state. If they don't match, the response is stale — discard it, don't render it, don't even show an error. This single check is the difference between a server-driven table that feels solid and one that "randomly glitches" in a way that's brutal to reproduce in a bug report, because it only shows up under real network jitter, never in a fast local dev environment where every response lands in order anyway.

`AbortController` is the sharper tool for the same job: instead of just ignoring the stale response, cancel the in-flight request outright when a new one supersedes it. This saves the wasted bandwidth/server work too, not just the wasted render. Either approach (id-check or abort) solves the correctness bug; abort additionally solves the efficiency one.

## The workflow (copy this)

1. **Design the request contract first, on paper, before any code.** Sort as an array (supports multi-column sort later without a breaking change), filters as a structured object keyed by field (not a raw SQL string — never let the client send a query fragment), and pagination as either `{ page, pageSize }` or `{ cursor, limit }`. Write down the response shape too: rows, plus `hasMore`/`nextCursor` or `totalCount`, plus a request-id echo if you're not handling that purely client-side.
2. **Pick offset or cursor deliberately**, using the table above — write one sentence justifying the choice (dataset size, mutation frequency, whether "jump to page N" is a real requirement) so the next engineer doesn't have to reverse-engineer it.
3. **Centralize table state** (sort, filters, page) in one place client-side — a reducer, a query-params object, whatever your stack idiomatically uses. This state *is* the contract payload; don't let it drift into separate ad hoc variables that get assembled into the request differently in three places.
4. **Wire state changes to request-firing with the right cadence per input type.** Sort/page changes fire immediately. Text filter changes debounce. Every fired request captures/increments a request id.
5. **On response, check staleness before touching render state.** `if (response.requestId !== latestRequestId) return;` — or wire an `AbortController` per request and let superseded requests cancel themselves, treating an abort as a silent no-op, not an error.
6. **Handle the loading state per-request, not globally**, so the grid shows "loading" reactively to the *current* request, not to whichever request happens to still be pending.
7. **Verify by simulating real latency, not fast local responses.** Throttle the network (browser devtools network throttling, or an artificial `setTimeout` in a mock) and rapid-fire filter changes; confirm the final rendered rows always match the *last* filter the user set, never an earlier one.

## Produce the artifact

Build a minimal server-driven table for a fake "orders" dataset (client-side mock is fine — the point is the client-side contract and staleness handling, not a real backend):

- A mock "server" function `fetchOrders({ sort, filters, cursor, limit })` that simulates network latency with a *randomized* delay (e.g. 100–800ms) so responses can arrive out of order, and returns `{ rows, nextCursor, requestId }`.
- A request contract object type/shape documented at the top of the file.
- Client state (sort, filters, cursor) centralized in one reducer or state object.
- A text filter input that debounces (roughly 300ms) before firing.
- Sort-header clicks and "next page" that fire immediately.
- A `latestRequestId` (or `AbortController`) guard so a slow, superseded response never overwrites newer results — prove it by rapid-firing filter changes and confirming the rendered rows always match the last filter typed, even with randomized latency working against you.
- A visible per-request loading indicator that reflects the *current* request, not a stuck "loading" from an earlier one that resolved out of band.

## Pitfalls

- **Building the whole client-side sort/filter/paginate pipeline from rung 3, then just swapping the data source to a fetched array.** That's not server-driven data — that's fetching the whole dataset once and doing everything client-side afterward. The point is the server does the sorting/filtering/paging; the client sends parameters and renders what comes back, nothing more.
- **No staleness protection at all.** This is the single most common bug in server-driven tables and the hardest to catch in casual testing, because on localhost every response resolves in order. It only surfaces under real-world network jitter — often first reported by a user, not by QA.
- **Debouncing sort and pagination the same way you debounce a text filter.** A user clicking a column header expects instant feedback for *that specific* discrete action; delaying it to match a text-input debounce window just makes the grid feel unresponsive for no benefit — debouncing exists to smooth *continuous* input, not to be applied uniformly.
- **Letting the client send raw filter logic (a SQL fragment, an arbitrary expression string) instead of structured, validated parameters.** Beyond the obvious injection risk, it also means the server can never safely cache, index, or optimize for the shapes of query it receives, and you cannot support cursor pagination against an oracle you don't control.
- **Computing an exact `totalCount` on every single request "just in case the UI wants it."** If you've chosen cursor pagination specifically to avoid the cost of counting/scanning, don't undo that savings by running a full count query anyway every page load — decide upfront if you need a total at all, and if you do, consider computing it less frequently or approximating it.
- **Treating an aborted request as an error.** If you use `AbortController` for staleness handling, an aborted fetch will throw — catch that specific case and no-op it; don't let it flash an "error loading data" toast for something that isn't an error, it's the mechanism working correctly.
- **Forgetting the cursor needs a tiebreaker when the sort field isn't unique.** Sorting by `createdAt` alone, where multiple rows share a timestamp, means a naive cursor (`WHERE created_at < ?`) can skip or repeat rows at the boundary. Append a unique column (usually `id`) to both the sort and the cursor comparison.

## Terms used

- **Request contract** — the agreed-upon shape of the parameters the client sends (sort, filters, pagination) and the shape of what the server returns; the client's local table state and this contract should be the same object, not two things kept in sync by hand.
- **Offset pagination** — paging by row count (`OFFSET 100 LIMIT 50`); simple and addressable by page number, but slows down on deep pages and is fragile if rows are inserted/deleted mid-session.
- **Cursor pagination** — paging by anchoring to a value from the last row seen (`WHERE (sortKey, id) < (?, ?)`); scales better and stays stable under concurrent mutation, at the cost of "jump to page N" and cheap total counts.
- **Debouncing** — delaying an action (here, firing a request) until a burst of triggering events (keystrokes) has paused, so one logical intent produces one request instead of one per keystroke.
- **Stale response** — a network response that arrives after a newer request has already superseded it; rendering it would show outdated data as if it were current.
- **Request id / race guard** — a monotonically increasing tag on each outgoing request, compared against the latest sent id when a response arrives, so superseded responses can be identified and dropped.
- **AbortController** — a browser API for cancelling an in-flight `fetch`; used here to actively cancel superseded requests rather than merely ignoring their eventual response.
- **Index seek** — a database operation that jumps directly to a location using an index, in contrast to a scan that walks rows sequentially; cursor pagination is fast because it maps onto a seek, offset pagination at depth maps onto a scan-and-discard.

## Going deeper

- Look up how your specific database (Postgres, MySQL, whatever backs your grid) implements keyset/cursor pagination — the exact SQL pattern (`WHERE (col1, col2) < (?, ?)`) and how it uses composite indexes matters for whether you actually get the seek performance you're expecting.
- If your API layer is GraphQL, read about the **Relay cursor connection spec** (`edges`, `node`, `pageInfo.hasNextPage`, `cursor`) — it's a widely-adopted, pre-designed version of exactly this request contract, useful as a reference shape even if you're not using GraphQL.
- Read up on **AbortController** and `AbortSignal` browser APIs directly — most fetch libraries (native `fetch`, many HTTP clients) support passing a signal, and this is the cleanest way to implement the "cancel superseded request" half of stale-response protection.
- Rung 6 ("State That Survives") picks up directly where this lesson's request contract leaves off — once sort/filter/page live in one client-side state object, syncing it to the URL and layering a stale-while-revalidate cache on top is a natural next step, not a rebuild.

## Check yourself

<details>
<summary>1. Why does 100k-row client-side sort/filter/paginate fail even after you've solved the DOM-row ceiling with windowing?</summary>

Windowing solves *rendering* 100k rows (only visible ones hit the DOM), but the client still has to download and hold all 100k rows in memory to sort/filter them locally, and re-sort that whole array in the browser on every interaction. The two problems are independent — windowing fixes the DOM, server-driven data fixes the network/memory footprint.
</details>

<details>
<summary>2. A user is on page 40 of an offset-paginated table sorted by "date created," and five new rows get inserted while they're browsing. What goes wrong, and how does cursor pagination avoid it?</summary>

The OFFSET math shifts: rows they've already seen get pushed later in the result set, so paging forward can re-show a row they already saw or skip one they haven't. Cursor pagination anchors to the actual value of the last row seen (e.g., its `createdAt` + `id`), so inserts elsewhere in the set don't change where "next page" starts.
</details>

<details>
<summary>3. Why is debouncing alone not sufficient to prevent stale data from appearing in the grid?</summary>

Debouncing controls how many requests get sent, not the order in which their responses arrive. Even with debouncing, if two requests are in flight, network latency can deliver them out of order — the response to an earlier, now-superseded request can still arrive after the response to the latest one, unless there's an explicit staleness guard (request-id check or abort) on the client.
</details>

<details>
<summary>4. What's the mechanism for stale-response protection, concretely?</summary>

Tag every outgoing request with an increasing id (or hold a reference to it), track the latest id sent. When a response arrives, compare its id against the latest — if it doesn't match, discard the response without rendering it. Alternatively, use `AbortController` to actively cancel the previous in-flight request the moment a new one is fired, and treat the resulting abort as a silent no-op rather than an error.
</details>

<details>
<summary>5. Why shouldn't the client ever send a raw filter expression (like a SQL fragment) to the server?</summary>

It's an injection risk, but it also removes the server's ability to reason about, index, cache, or optimize for the query shapes it receives — a structured, validated filter object (field + operator + value) lets the server map filters onto known indexes and safely combine them with cursor pagination; an arbitrary expression is an opaque black box the server can't optimize around.
</details>

## TL;DR

- Server-driven data means the client sends a **request contract** (sort, filters, pagination) and renders whatever the server returns — it never holds or locally re-sorts the full dataset.
- **Offset pagination** (`OFFSET`/`LIMIT`) is simple and page-addressable but slows down on deep pages and breaks under concurrent inserts/deletes; **cursor pagination** (anchored to the last row's value) scales and stays stable but gives up "jump to page N" and cheap totals.
- Debounce continuous input (text filters); fire immediately on discrete actions (sort clicks, page turns, applied dropdown filters).
- The critical, easy-to-skip piece is **stale-response protection**: tag requests with an id (or use `AbortController`), and only ever render the response matching the latest request — discard or cancel the rest.
- This bug is invisible on a fast local network and only appears under real latency/jitter — test with artificial delay, not just happy-path localhost.
- Never let the client send raw query logic (SQL fragments); send structured, validated parameters the server can index against.
- Cursors need a unique tiebreaker column appended when the sort field itself isn't unique, or you'll skip/repeat rows at page boundaries.
- This lesson's centralized request-contract state is exactly what rung 6 syncs to the URL and layers a cache on top of next.
